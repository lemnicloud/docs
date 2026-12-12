# Webhooks

A service can have webhooks that redeploy it when its branch is pushed, as Render's deploy hooks and Git-integrated PaaS deploys do. A webhook redeploys only a service that builds from a Git repository. Editor-source services and applications can't have one.

A service can have as many as it needs, of any kinds: one per repository host when it's mirrored, or a GitHub webhook alongside a generic one for a CI pipeline. Each has its own URL, secret, rate limit and deliveries, and an optional name to tell them apart. A commit already running or being deployed isn't deployed again, whichever webhook sends it, so a push that reaches the service through two mirrors deploys once.

## Kinds

| Kind | Authentication | Deploys |
|---|---|---|
| `github` | `X-Hub-Signature-256: sha256=<hex>`, the HMAC-SHA256 of the raw body with the secret | Exactly the payload's `after` |
| `gitlab` | `X-Gitlab-Token: <secret>` | Exactly `checkout_sha`, or `after` when that's unset |
| `gitea` | `X-Hub-Signature-256`, as GitHub. `X-Gitea-Signature` is never read, so Forgejo and other forks work too | Exactly `after` |
| `generic` | `Authorization: Bearer <secret>` | The tip of the service's branch (`services.ref`), like the Deploy button. The body is ignored |

The GitHub, GitLab and Gitea kinds **pin** the deploy to the pushed commit. The release is checked out at that commit or the deploy fails. It never falls back to the branch's tip, so a later push can't slip into an earlier push's deploy. The generic kind has no payload to trust, so it deploys what the branch points at when the runner fetches.

Signatures and tokens are compared in constant time. Tokens are hashed before comparing, so the time taken doesn't reveal their length either. The secret is never accepted in the query string.

## Endpoint

`POST /api/webhooks/{id}`, where `{id}` is the webhook's random record id. It isn't the secret or the service id, so the URL doesn't expose either. The endpoint takes no user auth and bodies up to 5 MB.

The handler reads the raw body before anything parses it, and the HMAC covers those exact bytes. A JSON body (`application/json`) is read as is. A form body (`application/x-www-form-urlencoded`, which GitHub can send) is read from its `payload` field, and the signature still covers the whole form.

### What deploys

After authentication:

- **GitHub `ping`** answers 200 `{"ok": true}`.
- **Events other than a push** are acknowledged and ignored. The event header is `X-GitHub-Event`, `X-Gitlab-Event` (`Push Hook`, or `System Hook` with `object_kind: push`), or for Gitea and its forks the first of `X-Gitea-Event`, `X-Forgejo-Event` and `X-Gogs-Event`. With no event header, a payload with `ref` and `after` counts as a push.
- **Tag pushes** and **pushes to other branches** are ignored. The service's branch is `services.ref`, matched as `refs/heads/<ref>`.
- **Branch deletes** are ignored: GitHub's `deleted: true`, or an all-zero commit.
- **The commit** must be a full lower-case SHA-1 (40 hex characters) or SHA-256 (64). Anything else is a 400.

### Responses

| Code | When | Body |
|---|---|---|
| 202 | A deploy started | `{"deployment": id, "commit": sha}` (no `commit` for generic) |
| 200 | Ping, ignored event, other branch, delete, duplicate delivery, commit already deployed | `{"ignored": reason}` |
| 400 | Authenticated, but the payload or commit can't be read | message |
| 401 | Missing or wrong signature or token | `Unauthorized.` for every case |
| 404 | No such webhook | |
| 413 | Body over 5 MB | |
| 422 | The service can't deploy as configured: a required variable is unset, or it no longer builds from Git | message |
| 429 | Rate limited | `Retry-After` in seconds |
| 503 | No runner or runtime is available now. A redelivery later deploys | message |

Ignored deliveries answer 2xx, so the Git host doesn't show them as failures.

## Replays and duplicates

A push payload carries no timestamp, so its signature alone doesn't stop someone who captured a delivery from sending it again. Replaying an old push would roll the service back. So every delivery after authentication is recorded in `webhook_deliveries`, keyed by its delivery ID: GitHub `X-GitHub-Delivery`, GitLab `X-Gitlab-Event-UUID`, Gitea `X-Gitea-Delivery`, `X-Forgejo-Delivery`, `X-Gogs-Delivery` or `X-GitHub-Delivery`.

- **A delivery ID seen before** deploys again only if it's the webhook's latest delivery and it didn't deploy: it was rejected (422, 503), or its deploy failed. A Git host's Redeliver button keeps working after a failure. An older delivery replayed answers `Duplicate delivery.`
- **A commit already running, or being deployed,** answers `This commit is already deployed.` This also covers senders without delivery IDs.
- **A revert** is a new push with a new delivery ID, so it deploys.
- **Generic** calls have nothing to replay but a redeploy of the branch. The rate limit bounds them, and a newer deploy takes over from an open one as usual.

Deliveries are pruned hourly: each webhook keeps its latest 100, none older than 30 days.

## Rate limits

Two in-process token buckets, reset when the backend restarts:

- **Per webhook**, counted after authentication: a burst of 5, then one every 12 seconds.
- **Per client address**, counted on failures (unknown webhook, bad secret): 20, then one every 3 seconds. Once an address is out of tokens, everything it sends answers 429 until it has one again.

## Pinned commits

A pinned release has `pinned = true` and its `ref` is the full commit SHA. The runner gets it as `Release.commit` in the snapshot (see [runner-grpc.md](runner-grpc.md)).

- **Runner:** with `commit` set, it doesn't resolve the ref as a branch or tag. After the usual fetch of every branch, it looks the commit up directly. If no branch has it any more, it fetches it by hash once: GitHub, GitLab and Gitea serve reachable commits by hash. If the commit still isn't there, the checkout fails with "Commit <sha> isn't in the repository." The resolved commit must equal `commit` exactly.
- **Backend:** a pinned release reported with any other `commit_sha` is marked failed ("The checked-out commit doesn't match the pushed commit.") and never rolled out. This also covers a runner from before `commit`, which resolves the SHA from `ref`.
- **Environment changes** copy `ref`, `commit_sha` and `pinned`, so a variable change keeps running the same commit.

Deployments a webhook starts have `webhook` set and no `created_by`. Their first event reads "Deploying <short sha> from a push to <branch>", or for generic, "Deploying the latest commit on <branch> from a webhook".

## Secret

The secret is 64 random hex characters, generated by the platform and returned only when the webhook is created or rotated. It's sealed with the namespace's key in `webhooks.secret_sealed`, with `<namespace id>/webhooks/<webhook id>/secret` as additional data (see [encryption.md](encryption.md#stored-fields)). The signed kinds need the plain secret back to compute an HMAC, so it's encrypted, not hashed.

It's per service, not a [namespace secret](secrets.md). Those are credentials the platform uses outbound, and one can serve several services. A webhook secret authenticates inbound calls for one service, so a leaked secret can only redeploy that service, and rotating it touches nothing else.

## Console API

| Method | Path | Who | Body | Returns |
|---|---|---|---|---|
| `GET` | `/api/services/{id}/webhooks` | Readers | | The service's webhooks, oldest first: `{id, name, kind, url, path, created_by, created, updated, last_delivery_at}` |
| `POST` | `/api/services/{id}/webhooks` | Writers | `{kind, name?}` | Adds a webhook and returns it with its `secret`, the one time it's shown |
| `PATCH` | `/api/services/{id}/webhooks/{webhook}` | Writers | `{kind?, name?}` | Changes the kind or name. The secret stays |
| `POST` | `/api/services/{id}/webhooks/{webhook}/rotate` | Writers | | A new `secret`, once. The old one stops working at once, because a Git host holds only one |
| `DELETE` | `/api/services/{id}/webhooks/{webhook}` | Writers | | 204 |
| `GET` | `/api/services/{id}/webhooks/{webhook}/deliveries` | Readers | | The webhook's latest 50 deliveries: `delivery_id`, `event`, `branch`, `commit`, `outcome` (`deployed`, `ignored`, `rejected`), `message`, `deployment`, `created` |

A name is up to 64 characters, and optional. A webhook of another service answers 404 through this service's paths.

`url` is built from the origin the console called the API on, which honors `X-Forwarded-Proto`. Writers need an approved account. Neither collection has API rules, so the records API can't read or write them.

## Collections

See [collections.md](collections.md#webhooks): `webhooks`, `webhook_deliveries`, `releases.pinned` and `deployments.webhook`.
