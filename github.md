# GitHub integration

Status: implemented. Decisions recorded 2026-12-09; the implementation sections below were the plan and now describe the shipped design (the Tests and Work plan sections are kept as the original plan).

A service can be created from a GitHub repository without pasting a URL, creating a deploy key or configuring a webhook. The platform registers one **GitHub App** per deployment; the backend mints installation access tokens to clone, and the App's `push` webhook deploys the pushed commit. Each deployment reports back to GitHub as a check run on its commit. The console's repository source gets **GitHub** and **Git** choices.

A plain Git URL stays. It serves public repositories, other hosts, GitHub Enterprise, and GitHub repositories where the App isn't installed. GitLab and Codeberg will add provider values later without changing the service fields.

## Decisions

- **Connections belong to a namespace.** Like the Google Drive integration: a writer connects a GitHub account in Settings → Integrations, and every member who can create a service can use its installations. Several members may connect different accounts; the picker shows the union of installations. Deployments don't depend on the connecting user: installation tokens are minted from the App's private key.
- **Pushes deploy automatically.** A GitHub service has `auto_deploy` on by default. The App-level `push` webhook deploys each matching service at the pushed commit, branch or tag. The service's Settings tab, in its **Automatic deploys** card beside Stay Current and Webhooks, has the switch.
- **App credentials live in `platform_config`.** One global key, `github.app`, set by the operator in the PocketBase dashboard, plaintext like `storage.export.google_drive` and `auth.turnstile`. The key is excluded from runner and edge snapshots.
- **A namespace only reaches repositories its connected accounts can read.** GitHub sign-in is always a person. A repository is offered and accepted only when it is in an App installation **and** a live connection's user can read it on GitHub, so access to one repository in an organization doesn't expose the rest of that installation. The connection then belongs to the namespace, not to that person.
- **Deploys report to GitHub.** A backend-owned check run follows each deployment from in progress to success or failure, as a status on the deployed commit.

Not in this version: GitLab, Codeberg, GitHub Enterprise Server, pull-request previews, README status badges, GitHub's Deployments/Environments API, creating repositories, and uninstalling the App from the console.

## Console flow

The Source step's **Repository** tab begins with a provider switch:

```
Repository        [ GitHub | Git ]
```

- **GitHub** is the default when `available` is true and the namespace has a live connection; otherwise **Git** is.
- **Git** is today's form unchanged: URL (HTTPS or SSH is still detected from the URL by `parseRepo`), credentials, branch, working directory. Its submit still sends `ref: ref.trim() || "master"`.
- The **Code editor** tab and the **Application** kind don't change. Neither sends any GitHub field, so the service is a Git service by default.

In `frontend/src/pages/NewService.tsx` the provider switch sits inside the existing `<TabsContent value="repository">`. Keep a `provider` state (`"github" | "git"`); the GitHub pane is a new component, `frontend/src/components/github-source.tsx`, that reports the selection up with `onChange({installation, repoId, fullName, defaultBranch, ref})`. The submit payload (around the `repo_url: repoUrl.trim(), git_secret: gitSecret, ref: …` line) becomes, for GitHub:

```ts
{ git_provider: "github", git_installation, git_repo_id, ref,  // "" means the default branch
  auto_deploy: true, root_dir, build_script, entrypoint, compiled, target_binary }
```

Don't send `repo_url`, `git_secret` or `git_repo`; the backend sets them. Validation (the `return "…"` checks around `sourceMode === "repository"`) adds: GitHub selected with no repository → "Choose a repository."

The GitHub pane is a state machine:

1. **Not configured.** GitHub isn't available on this deployment; use Git. The tab is still shown so the choice is discoverable.
2. **No connection in this namespace.** The pane links to Settings → Integrations, where a writer connects GitHub. Readers see a note to ask a writer.
3. **Connected, app not installed.** The pane links to Settings → Integrations, where the App is installed. Setup is deliberately not a second flow inside the New service form.
4. **Repository shelf.** Repositories the namespace's connected accounts can read, grouped by installation (user or organization), as a multi-column grid of bordered cards: repository name, private lock and default branch. Search narrows the shelf; **Refresh** re-reads GitHub. Each account header pins to the top of the shelf while its repositories scroll, so the account stays visible in a long list. The shelf adds no outer panel or divider bands of its own: it sits directly in the Source card, and only the repository cards keep a border.
5. **Selected repository.** A highlighted source card shows the installation avatar, `owner/name`, visibility and default branch with **Change repository**. The branch/tag choice is a select fed by the refs endpoint, with "Follow default branch (<default>)" first; following submits `ref: ""`. There is no free-text ref entry in the console (the select lists what the API returns, plus the service's current ref when editing and it is unlisted); the API and abcli still accept any branch, tag or full SHA. The service name follows the repository name until edited, as Git does.

Each state uses the console's panel language: shadcn components, square boxes, pixel-cut icon tiles only where they carry meaning, short professional copy, no step numbers. Loading uses `Skeleton`; errors use a single notice panel with **Retry**.

Query hooks go in `frontend/src/lib/github.ts`, written like `lib/scheduled-jobs.ts`: `useGitHubConnections(nsId)` (`["github-connections", nsId]`), `useGitHubRepositories(nsId)` (`["github-repositories", nsId]`, `staleTime: 60_000`, refetched by **Refresh** and when the install popup closes), and `useGitHubRefs(nsId, repoId)`. Call the backend with `pb.send`.

**Service page.** In `pages/Service.tsx`, the Repository card (the one titled "Repository" that already shows `s.ref || "Default branch"`) shows `git_repo` with a GitHub mark and links to `https://github.com/<git_repo>` for GitHub services. The Build settings tab gets the same **GitHub | Git** source cards as creation for a standalone service, reusing the creation pickers: GitHub lists the App's repositories, Git takes a URL and credentials. Changing the source resets the checkout and build cache and applies on the next deploy; it is refused while a deploy is in progress or while the service has branches. A Git parent with branches can still change its shared credentials. The Settings tab's separate **Automatic deploys** card (beside Stay Current and Webhooks) has the switch bound to `auto_deploy`, with the line "Deploy every push to <branch>." It isn't shown for Git services.

Settings → Integrations (`pages/Integrations.tsx`, which renders `GoogleDriveIntegration` today) gets a `GitHubIntegration` card from `frontend/src/components/github-integration.tsx`, listed above Google Drive. It is the one setup place: **Connect GitHub** authorizes the account, and if the App is not installed the same flow continues to GitHub's install page. Afterwards the card lists the accounts, each name linking to the App's install/configure page, with **Disconnect** in the account's menu for writers. The disconnect confirmation says that existing services keep deploying while the App stays installed. Service creation then only picks repositories.

The OAuth popup lands on `/app/github/callback`: add `githubCallbackRoute` in `frontend/src/main.tsx` next to `driveCallbackRoute` (`path: "/github/callback"`), rendering a `GitHubCallback` component copied from `GoogleDriveCallback` in `components/backup-providers/google-drive.tsx` that posts to `/api/github/connections/complete`. When the response says `needs_install`, the popup continues to the App's install URL; GitHub then returns to the App's Setup URL, `/app/github/setup`, which posts `angelcloud-github-installed` to the Settings dialog and closes.

`frontend/src/lib/pb.ts` `Service` gains `git_provider?: "git" | "github" | ""`, `git_installation?: string`, `git_repo_id?: string`, `git_repo?: string`, `git_default_branch?: string`, `auto_deploy?: boolean`.

## Operator setup

Create a GitHub App in the organization that owns the platform:

| Setting | Value |
|---|---|
| Homepage URL | The console origin |
| Where can this App be installed? | **On any account** (so other users and organizations can install it, not only the platform's) |
| User authorization callback URL | `https://<console>/app/github/callback` |
| Setup URL | `https://<console>/app/github/setup` |
| Request user authorization during installation | Off: the console starts the flow |
| Webhook URL | `https://<console>/api/github/webhook` |
| Webhook secret | A random secret of at least 16 characters, stored in `github.app` |
| Repository permissions | **Contents: Read**, **Metadata: Read**, **Checks: Read & write** |
| Events | **Push**, **Check run**, **Repository** (`installation`, `installation_repositories` and `github_app_authorization` are delivered without subscribing) |

Generate a private key on the App settings page (it can be downloaded only once) and copy the App ID and client ID/secret from the same page. The slug is the URL slug GitHub assigns; the webhook secret is the random value from the table above. The App ID, client ID, client secret, private key, webhook secret, slug and callback URL go into one global `platform_config` record:

```json
{
  "app_id": 123456,
  "slug": "angelbase",
  "client_id": "Iv23li...",
  "client_secret": "...",
  "private_key": "-----BEGIN RSA PRIVATE KEY-----\n...",
  "webhook_secret": "...",
  "redirect_url": "https://console.example/app/github/callback"
}
```

`platform_config` validation refuses a record that doesn't parse, lacks a field, has a private key that isn't RSA, or has a `redirect_url` that isn't an `https://` URL without query or fragment. Put it in `bindPlatformConfig` in `backend/internal/platform/config.go`, next to `validateVictoriaLogsURL`: when the key is `github.app`, call `parseGitHubApp(raw) (githubAppConfig, error)` and return its error as a `validation.NewError`. Use the same parser at runtime (`githubApp(app core.App)`, reading `configRaw(app, "github.app")`), the way `parseGoogleBackupOAuth` and `googleBackupOAuth` work in `backup_connections.go`. Parse the key with `jwt.ParseRSAPrivateKeyFromPEM`, which accepts both the PKCS#1 key GitHub downloads and PKCS#8.

Add `!strings.HasPrefix(key, "github.")` to `runnerConfigKey` in `config.go`, so the private key and secrets never reach a runner. Edges only receive their allowlisted keys, so it never reaches an edge either. Add a test that a `github.app` record isn't in a runner snapshot.

Expiring user tokens are recommended (GitHub's default). The platform handles both expiring and non-expiring tokens.

## Data model

### `services`

| Field | Type | Meaning |
|---|---|---|
| `git_provider` | select `git`, `github` | The migration backfills existing rows to `git`; the create hook defaults it to `git` |
| `git_installation` | text | GitHub App installation ID |
| `git_repo_id` | text | GitHub repository ID, stable across renames and transfers |
| `git_repo` | text | `owner/name`, as GitHub reports it |
| `repo_url` | text (existing, sealed) | Canonical clone URL, derived by the backend |
| `auto_deploy` | bool | Deploy on a push to `ref`; default true for GitHub services |
| `git_default_branch` | text | The repository's default branch as GitHub last reported it; read when `ref` is empty |
| `git_resolved_ref` | text, hidden | The full ref (`refs/heads/<ref>` or `refs/tags/<ref>`) the backend found for `ref`; trusted only while its short name still equals `ref`. Empty for an empty `ref`, a commit, a Git service, or a service not resolved yet |

For `github`:

- `git_installation`, `git_repo_id` and `git_repo` are required (stored as decimal strings for the two IDs), and `repo_url` is set by the backend to `https://github.com/<full_name>.git`. A client's `repo_url` is ignored.
- `git_secret` is cleared; credentials are minted.
- `ref` may be empty, which means the repository's default branch at deploy time: changing the default branch on GitHub moves the service. Otherwise the backend accepts any branch or tag the installation can see, or a full commit SHA.
- **A branch and a tag can share a name**, so the backend records which one `ref` is in `git_resolved_ref` and a push matches only that kind (see the webhook's match step). Without it, someone allowed to push tags but not to a protected branch could push a tag named `main` and deploy an unreviewed commit to a service that follows `main`. `git_resolved_ref` is a backend field (`backendFields`), written when the source is checked, when a branch service is created (best effort), and for services saved before it existed (see **Ref kinds of existing services**).

`git_default_branch` is written only by the backend: on every source save (from the repository payload), on every push (`repository.default_branch`), and on `repository` events with `action: renamed`, `transferred` or `edited`. A client's value is ignored. Empty `ref` resolves through this stored value at deploy time, not a live GitHub read.

For `git`, the GitHub fields (`git_installation`, `git_repo_id`, `git_repo`, `git_default_branch`) are cleared and `auto_deploy` is set false by `checkServiceSource` on the Git path, before its existing early returns, and today's rules are otherwise unchanged, including the `master` default for an empty `ref`.

**Empty `ref` today means `master` in several places.** `services.go` sets `ref` to `master` on create (`setDefault(e.Record, "ref", "master")`), and `branches.go` uses `cmp.Or(ref, "master")` in the family branch uniqueness check, `watchRefs`, `checkServiceSource` and `noteFamilyRefs`. Add one helper and use it in every one of those places, and in `startDeploy` where it falls back to `svc.GetString("ref")`:

```go
// serviceRef is the branch, tag or commit a service builds from.
func serviceRef(svc *core.Record) string {
    if ref := svc.GetString("ref"); ref != "" {
        return ref
    }
    if svc.GetString("git_provider") == "github" {
        return cmp.Or(svc.GetString("git_default_branch"), "master")
    }
    return "master"
}
```

The create hook keeps `setDefault(e.Record, "ref", "master")` for Git services only; a GitHub service keeps an empty `ref`. A non-pinned release stores the resolved branch (`serviceRef(svc)`), so the deploy log and runner see a real name; a pinned release stores the pushed commit.

A non-unique index on `(git_provider, git_repo_id)` finds the services a push affects.

**Branches copy the provider fields** with `repo_url`: add `git_provider`, `git_installation`, `git_repo_id`, `git_repo`, `git_default_branch` and `auto_deploy` to `branchCopiedFields` in `branches.go`. A branch has its own `ref` and its own `auto_deploy` switch after creation, and the family rules extend: a parent and its branches must have the same provider, installation and repository ID. `git_repo` and `git_default_branch` are display and resolution data refreshed from GitHub; they aren't compared, but whenever the backend refreshes them for one member it writes the same values to every family member in the same transaction. The repository's name and default branch can change on GitHub and are refreshed.

**Changing the source.** A standalone service, one with no branches, may switch between GitHub and Git on update. A branch inherits its parent's source and can't switch. A parent with branches keeps its source until they are deleted; a Git parent can still change the credentials its branches share. A source switch is also refused while a deployment is `pending`, `checking_out`, `building` or `rolling_out`, so an in-progress check can't be pointed at the new repository. The switch bumps `git_generation` and `build_cache_generation` and clears `git_reset_error` and `ref_missing_since`, so the next deploy checks out the new repository and builds without the old cache. Switching to GitHub turns `auto_deploy` on (unless the request supplies `auto_deploy` itself) and clears `git_secret`; switching to Git clears the GitHub installation, repository ID, display name and default branch. The Build settings tab's Save applies the change; the running cells keep serving their current release until the next deploy.

There is deliberately no repository collection. Branches already copy `repo_url` and `git_secret` per service, and sealed values are bound to the record they belong to. Copying these fields is cheaper than a new join in every deploy and branch path. A push matches services by `(git_provider, git_repo_id)`, so branches are included without a relation walk.

### `github_connections`

A namespace's authorization to act for a GitHub account.

| Field | Type |
|---|---|
| `namespace` | relation, required, cascade delete |
| `account_id` | required text, the stable GitHub account ID |
| `account_login`, `account_type`, `avatar_url` | GitHub account identity |
| `access_token_sealed`, `refresh_token_sealed` | hidden text columns (`Hidden: true`, `Max: 16384`), like `token_sealed` on `backup_connections`. Code reads and writes them as `access_token` and `refresh_token` through `sealedValue` and the sealed-field hooks, never by the `_sealed` name |
| `expires_at`, `refresh_expires_at` | date fields |
| `revoked_at` | date; set when GitHub reports the authorization revoked |

One connection per `(namespace, account_id)` (unique index); reconnecting the same GitHub account updates that row and clears `revoked_at`. A namespace may hold connections for several GitHub accounts.

**A live connection** is one where `revoked_at` is empty and the access token is present. It belongs to the namespace, not to the member who authorized it; that member leaving or being demoted doesn't change the row. `liveGitHubConnections(app, nsID) []*core.Record` is the one helper; the picker, the source check and the connections list use it.

**Member changes** only recompute `readers`/`writers`/`admins` in `syncRoles` from `OnRecordDeleteExecute("namespace_members")`; they don't revoke GitHub connections. `github_connections` is added to the sealed-fields map and to `keyClosedCollections`, with no collection API rules.

### `github_deliveries`

Replay protection and deploy outcomes for the App webhook.

| Field | Type |
|---|---|
| `delivery_id` | GitHub `X-GitHub-Delivery` |
| `event` | `push` or `check_run` |
| `installation`, `repo_id`, `branch`, `commit` | what the delivery was for (`branch` is the short name of the pushed branch or tag) |
| `ref_kind` | `branch` or `tag` for a push; empty for a re-run |
| `service` | relation, empty when no service matched |
| `outcome` | `pending`, `deployed`, `ignored`, `rejected` |
| `message` | why |
| `deployment` | relation when one started |

Unique `(delivery_id, service)`. A redelivery retries only rows whose outcome was `rejected` (the deploy couldn't start: no runner, a required variable unset, rate limited). A deploy that started is never redeployed by a redelivery, even if its build failed. **This differs on purpose from `retryableDelivery` in `webhooks.go`**, which also retries a failed deploy for per-service webhooks; don't reuse that function.

For `push` rows, a redelivered `rejected` row is retried only if it is still the newest `push` row for its service (compare `created`). A `check_run` row follows its own rule: a redelivered `rejected` re-run resets to `pending` unconditionally, since a re-run deploys the commit someone asked for regardless of pushes. An older push replayed after a newer one would roll the service back; the per-service webhook guards the same way with `last_delivery_id`. An older row is answered as ignored: "A newer push has arrived since." Push payloads carry no timestamp and the delivery ID is not signed, so the deploy job additionally ignores a push commit that was deployed before and has since been superseded by a different commit ("This commit was superseded by a newer deploy") — a captured signed payload replayed under a fresh delivery ID cannot roll a service back; rolling back is a manual deploy. A pending delivery whose repository or branch no longer matches the service's current source is likewise ignored. Rows are pruned after 30 days by an hourly cron, like `webhook_deliveries`.

`deployments` gains three fields:

- `github_check_run_id` text, hidden, so later updates PATCH the same check run instead of creating another. It is empty for Git services and for deployments GitHub never acknowledged.
- `github_check_state` text, hidden: the last state sent to GitHub (`in_progress`, `success`, `failure`, `cancelled`), so the reconciler skips repeats.
- `superseded` bool. Today `updateDeployments` in `deploy.go` ends a superseded deployment as `failed` with the message "Deployment superseded by a newer active release" (and an automatic upgrade with "Automatic runtime upgrade superseded by another deployment"). Set `superseded` true at those two call sites before `finishDeployment`, so the check can say `cancelled` instead of `failure` without matching message text.

`github_connections` and `github_deliveries` go in `keyClosedCollections` in `collection_access.go`, with no collection API rules (nil list/view/create/update/delete), like `backup_connections` and `webhook_deliveries`. The sealed token fields go in `sealedFields` in `sealed_fields.go`: `"github_connections": {"access_token", "refresh_token"}`.

## Connecting GitHub

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET` | `/api/namespaces/{id}/github/connections` | Readers (Read key) | Connections, `available`, `install_url`, `write` |
| `POST` | `/api/namespaces/{id}/github/connections` | Writers, approved, signed-in users only | Start OAuth; returns `{url}` |
| `POST` | `/api/github/connections/complete` | Signed-in approved users only; writer to the pending namespace re-checked | Exchange the code, store the connection |
| `DELETE` | `/api/namespaces/{id}/github/connections/{connection}` | Delete level (Read+Write+Delete key, or a signed-in writer) | Forget the connection |

**Copy the Google Drive backup connection, don't invent a new pattern.** It lives in `backend/internal/platform/backup_connections.go` (`bindBackupConnections`, `startGoogleBackupConnection`, `completeGoogleBackupConnection`, `deleteBackupConnection`, the in-memory `driveAuthorizations` map) and `frontend/src/components/backup-providers/google-drive.tsx` (`GoogleDriveCallback`). Register the routes the same way in a new `bindGitHub(se)`, called from `platform.go` next to `bindBackupConnections`:

```go
r := newRoutes(se)
r.GET("/api/namespaces/{id}/github/connections", p.listGitHubConnections, readAccess(namespacePath("id")))
r.POST("/api/namespaces/{id}/github/connections", requireApproved(p.startGitHubConnection), userOnly()).Bind(apis.BodyLimit(4096))
r.POST("/api/github/connections/complete", requireApproved(p.completeGitHubConnection), userOnly()).Bind(apis.BodyLimit(16384))
r.DELETE("/api/namespaces/{id}/github/connections/{connection}", requireApproved(p.deleteGitHubConnection), deleteAccess(namespacePath("id")))
r.GET("/api/namespaces/{id}/github/repositories", p.listGitHubRepositories, writeAccess(namespacePath("id")))
r.GET("/api/namespaces/{id}/github/repositories/{repoId}/refs", p.listGitHubRefs, writeAccess(namespacePath("id")))
r.POST("/api/github/webhook", p.receiveGitHubWebhook, publicAccess()).
    Unbind(apis.DefaultRejectUnknownTokenMiddlewareId).
    Bind(apis.BodyLimit(5 << 20))
```

- Inside each namespace handler, load the namespace with `secretNamespace(e, "readers")` or `secretNamespace(e, "writers")` as the backup handlers do, and use `principalUserID`, never `e.Auth.Id`.
- The picker routes are `writeAccess()` because they read the namespace's live connections; a namespace API key with write access can browse the same repositories as a signed-in writer. Connecting and installing remain `userOnly()` because they are browser OAuth flows.
- Add activity actions to `activityExplicitActions` in `activity_requests.go`, named like the backup ones: `"POST github/connections/complete": "github.connection_connected"` and `"DELETE namespaces/{id}/github/connections/{connection}": "github.connection_disconnected"`. Write the connect event in `completeGitHubConnection` exactly as `completeGoogleBackupConnection` does. Update `docs/namespace-activity.md` and the activity coverage tests in the same change, as `backend/AGENTS.md` requires.
- Add the readable routes to `backend/api/openapi.yaml` with `x-access-level` and run `make api-lint`.

**List response** (`GET .../github/connections`):

```json
{
  "available": true,
  "install_url": "https://github.com/apps/angelbase/installations/new",
  "items": [
    {"id": "…", "account_login": "octocat", "account_type": "User", "avatar_url": "…",
     "live": true, "revoked": false}
  ]
}
```

`available` is false when `github.app` is missing or invalid, and then `install_url` is empty. Never return tokens or expiry times.

The start route mirrors Google Drive: a 32-byte random state (hex) that is single-use and bound to the user and namespace, a PKCE verifier kept in memory with a 10-minute expiry, at most 10 pending flows per user (1,000 overall), and a refusal when `github.app` is unset. The authorize URL carries `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method=S256`, and `allow_signup=false`. It responds `{"url": "<authorize URL>"}`; the console opens it with `window.open` in a popup.

The completion body is `{"code": "...", "state": "..."}`. Refuse with 400 "This GitHub sign-in expired. Try again." when the state is unknown, expired, or belongs to another user. Delete the state before exchanging, so a replay fails even if the exchange errors.

GitHub redirects the popup to `/app/github/callback`, a console route like `/app/google-drive/callback`. The page posts `{code, state}` to the completion route; the backend exchanges the code with the client secret and verifier, reads `GET /user` for `id`, `login`, `type` and `avatar_url`, upserts the namespace's `(namespace, account_id)` row with the access token, refresh token and both expiry times (from `expires_in` and `refresh_token_expires_in`; leave the dates empty when GitHub returns no expiry), and reports back to the opener with `postMessage`. The popup closes.

User tokens expire after 8 hours by default and refresh tokens after 6 months. Before a user-token call, refresh when `expires_at` is less than 5 minutes away. Refresh is `POST https://github.com/login/oauth/access_token` with `grant_type=refresh_token`, `client_id`, `client_secret` and `refresh_token`, and `Accept: application/json`; GitHub answers 200 with an `error` field on failure, so check that field, not only the status. Store both new tokens: the refresh token rotates. Serialize refreshes per connection with a mutex keyed by connection ID, so two requests don't both spend the old refresh token. On a `401` from a user-token call, the backend refreshes once and updates the sealed tokens. Mark the connection `revoked_at` only when GitHub rejects the refresh (`error` is `bad_refresh_token`, or the call after a successful refresh still gets 401); then the console asks to reconnect. A network error, timeout or 5xx during refresh leaves the connection as it is and fails only the current request with "GitHub is unreachable right now. Try again shortly." The `github_app_authorization` webhook (`action: revoked`) marks every connection for that account revoked without waiting for a 401.

Disconnecting deletes the local connection and its tokens. **It doesn't uninstall the App and doesn't change existing services**: installation tokens come from the App key, not the connection.

## Repository picker

| Method | Path | Access | Returns |
|---|---|---|---|
| `GET` | `/api/namespaces/{id}/github/repositories` | Writers, users and keys | Repositories across the namespace's live connections |
| `GET` | `/api/namespaces/{id}/github/repositories/{repoId}/refs` | Writers, users and keys | Branches and tags, and the default branch |

- Installations come from `GET /user/installations` with each live connection's user token, deduplicated by installation ID.
- Repositories come from `GET /user/installations/{id}/repositories` with the same user token, so each person only contributes repositories they can read; the union across connections is deduplicated by repository ID. 100 per page. The endpoint reads up to 10 pages per installation (1,000 repositories) and sets `truncated` when there are more. The console filters the returned list by name; the picker shows the warning and a GitHub link when truncated.
- Refs come from `GET /repos/{owner}/{repo}/branches` and `/tags`, likewise paged with a cap, using the user token of the connection whose repository list contained it. The console picker offers them in a select (plus the service's current ref when editing); there is no free-text ref entry in the console, although the records API and abcli accept any branch, tag or full SHA.
- The default branch comes from the repository payload, so the console shows "Default branch (main)" rather than assuming `master`.
- Refs for `{repoId}` are only served when `repoId` appears in the caller's namespace repository list (the same access rule as a save); otherwise 404 "Repository not found.".

**Repositories response:**

```json
{
  "installations": [
    {"id": "12345", "account_login": "acme-org", "account_type": "Organization", "avatar_url": "…",
     "truncated": false,
     "repositories": [
       {"id": "67890", "full_name": "acme-org/web", "private": true, "default_branch": "main"}
     ]}
  ]
}
```

IDs are strings so JavaScript never rounds them. **Refs response:** `{"default_branch": "main", "branches": ["main", "dev"], "tags": ["v1.2.0"], "truncated": false}`, each list capped at 1,000 (10 pages of 100).

A connection whose user token gets a 401 after one refresh is marked revoked and skipped; the rest of the list still returns. When no connection is live the response is `{"installations": []}` and the console points to Settings → Integrations.

**Installation tokens** are minted with `POST /app/installations/{id}/access_tokens` and a short-lived App JWT (RS256, `iat` 60 seconds in the past, `exp` 9 minutes, `iss` the App ID as a string). Sign with `github.com/golang-jwt/jwt/v5` (already in `go.mod`); don't add a GitHub SDK. Caching, scoping and who mints are under **Token cache** below.

GitHub App rate limits (5,000 requests/hour per installation and for user tokens) are far above normal console use. Requests time out after 5 seconds and never follow redirects to another host.

**Access is checked on every save that changes the source, not just in the picker.** A service is accepted only when its installation is visible to a live connection in the service's namespace **and** the repository appears in that installation's list for that user (`GET /user/installations/{installation}/repositories`, matching the repository ID). This stops one tenant from pointing a service at another tenant's installation, and stops a member with access to one repository in an organization from deploying the others, even though the App key could mint a token for any of them. The repository ID is then resolved with a clone token scoped to that repository; its `full_name` becomes `git_repo`, and a non-empty branch or tag `ref` must exist.

## Service creation and credentials

### Saving a service

`checkServiceSource` in `branches.go` runs from the services create and update request hooks. It already returns early for an application runtime, so put the GitHub branch **after that early return and before `sealedValue(app, r, "repo_url")`**:

```go
if r.GetString("git_provider") == "github" {
    return p.checkGitHubSource(ctx, app, r, orig)
}
```

`checkGitHubSource` does, in order:

1. **Skip when nothing relevant changed.** On update (`orig != nil`), when `git_provider`, `git_installation`, `git_repo_id` and `ref` are all unchanged, restore the backend-owned fields from `orig` (`git_repo`, `git_default_branch`; `repo_url` = `https://github.com/<orig.git_repo>.git`; `git_secret` = "") and return nil. Returning early without that restoration would let a records-API update forge them.
2. **Allow a source switch.** `checkServiceSource` runs before this function. A provider, installation, repository ID or Git URL change is refused for a branch or a parent with branches, and while a deployment is active. Otherwise it bumps `git_generation` and `build_cache_generation`, clears the reset/ref flags, and turns `auto_deploy` on when the new provider is GitHub unless the request supplied `auto_deploy` itself. The access and ref checks below then validate the new source.
3. **Check access.** Load `liveGitHubConnections(app, namespace)`. Accept when at least one connection's user token can see the installation (`GET /user/installations`, matching `id`) **and** the repository appears in `GET /user/installations/{id}/repositories` for that same connection, matching `git_repo_id`. Otherwise return 400 "This repository isn't available to this namespace. Connect a GitHub account that can read it." Never say whether the installation or repository exists.
4. **Resolve through the installation.** Mint the `clone` token for `(git_installation, git_repo_id)` and use it for this step and steps 6–7: `GET /repositories/{git_repo_id}`. A mint failure maps to the messages under **Token cache**. A 404 means the App can't read it: 400 "The GitHub App installation can't read this repository. Reinstall the App or reconnect GitHub."
5. **Set server-owned fields** from that response, ignoring whatever the client sent: `git_repo` = `full_name`, `git_default_branch` = `default_branch`, `repo_url` = `https://github.com/<full_name>.git`, `git_secret` = "". If they changed and the service has a family, write the same `git_repo`, `repo_url` and `git_default_branch` to the other members in an `OnRecordAfterUpdateSuccess("services")` hook (or with `syncGitHubRepository`), so the family stays consistent.
6. **Check the ref.** When `ref` is empty, skip. When it's 40 or 64 hex characters, accept it as a commit. Otherwise it must be a branch or tag: `GET /repos/{full_name}/branches/{url.PathEscape(ref)}` or `GET /repos/{full_name}/git/ref/tags/{url.PathEscape(ref)}` with the same clone token. Neither found: 400 "Branch or tag \"<ref>\" wasn't found in <full_name>." Store which one was found in `git_resolved_ref` (`refs/heads/<ref>` or `refs/tags/<ref>`; empty for an empty `ref` or a commit). A branch wins when both exist. The skip path in step 1 restores the stored value.
7. **Probe like a deploy.** The clone token minted in step 4 is now in the cache; `checkRepository` calls `gitCredentials`, which only reads the cache and never calls GitHub. Then call the existing `p.checkRepository(ctx, app, r, repoURL, probeRef(serviceRef(r)))`, so the runner-side `git ls-remote` proves the exact fetch a deploy makes.

The new service fields go in `serviceUpdateFields` in `collection_access.go`: `git_provider`, `git_installation`, `git_repo_id`, `auto_deploy`. `git_repo` and `git_default_branch` go in `backendFields` (`services.go`), which clears them on a create request and restores the stored values on an update, because the backend writes them. `repo_url` and `git_secret` stay user-writable for Git services, so `checkGitHubSource` re-asserts them on every GitHub save, including the skip path above. A namespace API key can then create or switch a GitHub service through the records API; step 3 still requires a live connection in that namespace. Update `api/openapi.yaml` for the service schema.

### Clone credentials

`gitCredentials` in `git_source.go` gains a GitHub path after `svc = familyRoot(app, svc)` and before the secret lookup:

```go
if svc.GetString("git_provider") == "github" {
    token, ok := githubTokens.cachedClone(svc.GetString("git_installation"), svc.GetString("git_repo_id"))
    if !ok {
        go warmGitHubCloneToken(app, installation, repository)
        return nil // no credentials this time; see "Cold cache" below
    }
    release.GitUsername, release.GitPassword = "x-access-token", token
    return nil
}
```

GitHub's documented HTTPS clone form is `https://x-access-token:<token>@github.com/owner/repo.git`, which is exactly what the runner's askpass helper sends. **No runner change is needed**: the release snapshot already carries a username and password, and the token is only another password.

**`gitCredentials` must never call GitHub.** It runs inside database transactions: `watch.go` calls it while building runner snapshots (`gitCredentials(tx, svc, &release)` and `gitCredentials(tx, root, &release)`), and a network call there would hold SQLite's write lock for up to the request timeout. It only reads the in-memory cache.

### Token cache

One process-wide cache in `internal/platform/github_tokens.go`:

- Key `installation|repo|purpose`, where purpose is `clone` (`permissions: {contents: "read"}`, `repository_ids: [repo]`) or `checks` (`permissions: {checks: "write"}`, `repository_ids: [repo]`). There is no installation-wide token: every call the backend makes with an installation token concerns one repository.
- Store the token and GitHub's `expires_at`. A token is **fresh** until `expires_at - 5m` and **usable** until `expires_at - 30s`.
- `mint(ctx, conf, installation, repo, purpose, permissions)` returns a fresh cached token or mints a new one. When minting fails and the cached token is still usable, it returns that one. Concurrent callers for the same key wait on a per-key lock for one mint. Expired entries are pruned on mint.
- `cachedClone` returns a usable token without network.

**Who mints clone tokens, always outside a transaction:**

- Deploy callers mint before calling `startDeploy`: the manual deploy handler in `deploy.go`, the GitHub push job, the check-run re-run, and the per-service webhook in `webhooks.go` (before `deliverWebhook`'s transaction). A mint failure stops the deploy with the messages below.
- `checkGitHubSource` mints before the probe (step 7).
- `resetRepository` in `branches.go` mints before resetting the family store.
- Tier changes and automatic runtime upgrades (`runtime_updates.go`) mint before their transactions too; so does any other code that calls `newRecord(tx, "releases", …)` for a release a runner checks out (grep for it). They must not rely on the warmer: after a backend restart, a deploy can't be the thing that discovers the cache is cold.
- **Environment changes don't mint.** `envRelease` (`env.go`) makes a `ready` release with `dataset: none` that reuses the current checkout, and snapshots send clone credentials only with `queued`, `checking_out` and `building` releases and Git-store resets. By then `saveEnv` has committed the variables and bumped `env_version`, so failing on GitHub would leave the change saved but never rolled out, and resending the same values would answer `changed: false`. An environment change therefore never depends on GitHub.
- A **warmer** goroutine, started in `platform.go` next to `runDomainChecks`, runs at startup and every 10 minutes. It lists `(git_installation, git_repo_id)` pairs from GitHub services that have a current release and re-mints any clone token that isn't fresh.

**Cold cache.** The cache is cold only just after a restart, for a snapshot or Git-store reset that isn't part of a deploy. `gitCredentials` then leaves the credentials empty and calls `warmGitHubCloneToken`, which mints in a goroutine and calls `bumpRevision(app)` (`revision.go`) so runners get a new snapshot with the token. That's enough for a family Git-store reset too: `applyGitGeneration` doesn't count a runner whose reset failed, so the family's `git_generation` stays ahead of that runner and the next snapshot (`watch.go`) sends the repository credentials again. A runner fetch in that window can still fail; every deploy path mints first, so a cold cache never fails a deploy.

Installation tokens last one hour and runners get a current one in every snapshot, so a runner that reconnects or fetches again later gets a valid token rather than the one from the original deploy.

Failures have their own messages: "The GitHub App installation can't read this repository. Reinstall the App or reconnect GitHub." for a 403/404 from GitHub, and "GitHub is unreachable right now. Try again shortly." for a network error or a 5xx. A removed installation surfaces on the next deploy.

### Branches

Branches copy the provider fields from their parent (see Data model). `validateFamily` in `branches.go` today compares `repo_url` and `git_secret` between a branch and its parent (the `sameRepositoryMessage` checks), and refuses a `repo_url` change on a parent that has branches. **`validateFamily` runs on every save of every member**, so a rename or a refreshed `full_name` saved to one member first would fail those `repo_url` checks against members not yet updated, even inside one transaction. Branch on the provider:

- **Git services:** unchanged. Compare `repo_url` and `git_secret`, and refuse a `repo_url` change on a parent with branches.
- **GitHub services:** don't compare `repo_url`, `git_repo` or `git_default_branch`; they're derived from GitHub and refreshed member by member. `git_secret` is always empty. Compare `git_provider`, `git_installation` and `git_repo_id` with the parent instead, and refuse a change to `git_installation` or `git_repo_id` on a parent that has branches ("A service and its branches build from the same repository.").

Provider switches are standalone-only (see **Changing the source** above), and a family always shares one provider, installation and repository, so the two rules never mix inside a family.

## Deploy on push

### The webhook handler

`POST /api/github/webhook` in `internal/platform/github_webhook.go` is public and authenticates itself, like `receiveWebhook` in `webhooks.go`. Follow that function's order exactly:

1. **Failed-auth limit.** Key `"github|" + e.RealIP()` in a new `p.githubFailures` token bucket (`newTokenBuckets`, same settings as `p.webhookFailures`). If it's waiting, answer 429 with `Retry-After` via `tooManyWebhooks`.
2. **Read the raw body** with `io.ReadAll` before any parsing. `*http.MaxBytesError` is 413 "The payload is too large."
3. **Load `github.app`.** Missing or invalid: 503 "GitHub isn't configured." Don't count it as a failure.
4. **Verify the signature.** `X-Hub-Signature-256` must be `sha256=` followed by the hex HMAC-SHA256 of the raw body keyed with `webhook_secret` (the header is lowercased before comparison); compare with `hmac.Equal`. Missing or wrong: take a failure token and answer 401 "Unauthorized."
5. **Read headers.** `X-GitHub-Event` names the event; `X-GitHub-Delivery` is the delivery ID and is required for `push` and `check_run` (400 "Missing delivery ID." without it).
6. **Dispatch by event:**

| Event | Handling |
|---|---|
| `ping` | 200 `{"ok": true}` |
| `push` | Below |
| `check_run` | Re-run, under **Check runs** |
| `repository` | `renamed`, `transferred`, `edited`: `syncGitHubRepository`. Other actions: 200, ignored |
| `github_app_authorization` | `revoked`: set `revoked_at` and clear both tokens on every connection whose `account_id` is `sender.id` |
| `installation`, `installation_repositories` | Log at info level and answer 200. Nothing else changes; a removed installation fails the next deploy with the installation message |
| Anything else | 200 `{"ignored": "Event not handled."}` |

Decode only the fields you need into small structs. GitHub IDs are 64-bit integers: decode into `int64` and store with `strconv.FormatInt(id, 10)`.

### Push

```go
type githubPush struct {
    Ref        string `json:"ref"`
    After      string `json:"after"`
    Deleted    bool   `json:"deleted"`
    Repository struct {
        ID            int64  `json:"id"`
        FullName      string `json:"full_name"`
        DefaultBranch string `json:"default_branch"`
    } `json:"repository"`
    Installation struct {
        ID int64 `json:"id"`
    } `json:"installation"`
}
```

1. **Ignore** with 200 and no rows when `ref` starts with neither `refs/heads/` nor `refs/tags/` ("Not a branch or tag push."), `deleted` is true, or `after` isn't 40 or 64 hex characters (SHA-1 or SHA-256) or is all zeros. The push's kind is `branch` for `refs/heads/` and `tag` for `refs/tags/`; it is stored on each row as `ref_kind`.
2. **Duplicates.** Look up rows with this `delivery_id`. If there are any and none are `rejected`, answer 200 `{"ignored": "Duplicate delivery."}`. If per-service rows exist, this is a redelivery of rows that couldn't start: take a token from the installation limit (step 5); over it, write nothing and answer 429 with `Retry-After` (those rows already record the delivery). Otherwise delete any empty-service row, reset each `rejected` row for a service to `pending` when it's still the newest `push` row for that service (a `check_run` row resets regardless; see the data model; a reset `push` row takes this push's `ref_kind`), and mark an older one `ignored` with "A newer push has arrived since."; then answer 202 with the reset service IDs (or 200 ignored when none were reset), wake the job, and **stop**. Don't run the steps below for a delivery that already has per-service rows: inserting them again would collide with the unique `(delivery_id, service)` index. When the **only** row is a `rejected` one with an empty `service` (the whole delivery was rate limited after matching), continue as if new; step 6 replaces that row.
3. **Refresh repository fields.** Call `syncGitHubRepository(app, installationID, repository)`: in one transaction, every service with this `git_repo_id` **and** `git_installation` gets `git_repo`, `repo_url` and `git_default_branch` updated when they differ. These backend-owned values come from GitHub itself, so the save skips validation (`SaveNoValidate`); sealing still applies through the sealed-field hooks.
4. **Match.** Load services with `git_provider = 'github' && git_repo_id = {:repo} && git_installation = {:inst} && auto_deploy = true`, then keep those where `serviceRef(svc)` equals the pushed name **and** the service follows that kind of ref: an empty `ref` follows a branch (the default branch), a commit `ref` never matches, and otherwise `git_resolved_ref` must be `refs/heads/<ref>` for a branch push or `refs/tags/<ref>` for a tag push. A service whose ref isn't resolved yet matches by name for either kind; the deploy job resolves it before deploying. Matching on the installation too means a repository transferred to another account's installation stops deploying until someone saves the service again, which re-runs the access check.
5. **Installation limit.** Only when at least one service matched, take a token from `p.githubLimits` (30 per minute per installation ID). Pushes no service deploys, such as a Dependabot burst, never use it up, so they can't push a real deploy over the limit (GitHub doesn't redeliver on its own). Over the limit: upsert one `rejected` row for `(delivery_id, service = "")` with message "Rate limited." (a redelivery that's limited again updates that row instead of inserting a second one) and answer 429 with `Retry-After`.
6. **Record.** In one transaction, re-read this delivery's rows: any row other than a rate-limited empty-service one means a concurrent delivery won, so answer "Duplicate delivery."; otherwise delete that row. Then write a `pending` row per matched service (`event` `push`, `installation`, `repo_id`, `branch` (the short name), `ref_kind`, `commit` = `after`). With no match, write one `ignored` row with "No service deploys this branch."
7. **Answer** 202 `{"services": [ids]}`, or 200 `{"ignored": "No service deploys this branch."}`. Then send to the job's wake channel (non-blocking: `select { case p.githubWake <- struct{}{}: default: }`).

**The handler never deploys inside the request**, so it always answers well within GitHub's 10-second timeout.

### The deploy job

One goroutine, started in `platform.go` next to `runDomainChecks` and stopped on terminate the same way. It processes `pending` rows when woken, every 30 seconds, and once at startup (rows left by a restart). For each row, oldest first:

1. For a `push` row, if **any** newer `push` row for the same service exists, including a `rejected` one, mark this one `ignored`: "A newer push has arrived since." Deploying an older commit after a newer push was rejected would roll the service back. A `check_run` row is exempt: a re-run deploys the requested commit even when a newer push exists.
2. If the service is gone, isn't `github` any more, or (for `push`) has `auto_deploy` off, mark `ignored` with the reason. For a `push` row whose service follows that name but hasn't resolved its ref kind, resolve it now, outside any transaction: with a clone token, check the branch and then the tag, as step 6 of the source check does, and store the result in `git_resolved_ref` with a targeted `UPDATE … WHERE id = … AND ref = …`. Neither found: `ignored` "The service's branch or tag wasn't found on GitHub."; a GitHub failure: `rejected` with the GitHub failure message.
3. **Mint the clone token outside any transaction.** On failure, mark `rejected` with the GitHub failure message.
4. In one transaction: first verify the delivery still matches the service — installation, repository ID and (for `push`) branch name and `ref_kind` (an empty `ref_kind` counts as `branch`) must equal the service's current source, or the row is `ignored` ("The service's source changed since this delivery."). For a `push` row whose commit was deployed before and superseded by a different running commit, mark `ignored` ("This commit was superseded by a newer deploy. Deploy it manually to roll back.") — this is the replay guard for captured signed payloads redelivered under a fresh delivery ID. Then, for a `push` row, if `commitDeployed(tx, svc, commit)`, mark `ignored`: "This commit is already deployed." A `check_run` row skips the last two checks, because pressing **Re-run** on the commit the service runs is exactly how someone asks for a fresh deploy of it. Then call `startDeploy(tx, svc, deployOptions{Ref: commit, Pinned: true, Message: "Deploying <short sha> from a push to <branch>"})` (for a re-run: "from a GitHub re-run"). Map errors exactly like `webhookDeploy` in `webhooks.go`: `*unmetEnvError` → `rejected` with its message; `errNoRuntime` → `rejected` "The service's runtime isn't ready yet. Try again later."; `errNoRunnerInPool` → `rejected` "No capacity is available for this service right now. Try again later."; any other error → leave `pending` and log, so the next pass retries.
5. On success, set `deployment` and `outcome = deployed`, and write activity in the same transaction, copying `deliverWebhook`'s `writeActivity` call with `Source: "github"`, `ActorKind: "webhook"`, `ActorID` = the delivery row ID, `ActorLabel: "GitHub"`, `Route: "/api/github/webhook"`, `Action: "deployment.requested"`, `Result: "accepted"`, `HTTPStatus: 202`, and details `deployment_id`, `commit`, `branch`.
6. A row still `pending` after one hour becomes `rejected`: "Timed out waiting to deploy."

One row failing never stops the others.

### Ref kinds of existing services

Services saved before `git_resolved_ref` existed, and branch services whose ref couldn't be resolved when they were created, start unresolved. Treating them as branches would stop a service that follows a tag from deploying, and matching them by name alone would keep the same-name problem, so they are resolved on GitHub:

- The token warmer (startup and every 10 minutes) resolves every unresolved GitHub service with automatic deploys and a non-empty, non-commit `ref`, before a same-named ref is likely to appear.
- A push that matches an unresolved service by name is recorded with its kind, and the deploy job resolves the service before deploying (step 2 below), then deploys only if the kinds agree.

When both a branch and a tag already carry the name at resolution time, the branch wins, as it always has when a source is saved. Saving the service's `ref` again resolves it afresh.

### Repository changes

`syncGitHubRepository` is shared by `push` and `repository` events. For `repository` with `action: renamed`, `transferred` or `edited`, it applies the payload's `repository.full_name` and `default_branch` to every service with that repository ID and installation, in one transaction, so a family is never half-renamed. A transfer to an account that doesn't have the App installed arrives with a different or missing installation; those services keep their old fields and the next deploy fails with the installation message.

### Other rules

- `commitDeployed` still prevents two pushes from deploying the same commit at once.
- The existing per-service `github` webhook kind stays. A service with both a per-service webhook and the App can receive two deliveries for one push; the pinned commit and `commitDeployed` make the second a no-op.
- Rate limits: 30 deliveries per installation per minute that match a service (or redeliver rows that couldn't start), plus the failed-authentication bucket per client address. Because GitHub never retries on its own, a signed delivery over the installation limit is still recorded as `rejected`, so redelivering it from GitHub deploys as usual. Requests over the address limit get 429 and aren't recorded.
- Prune rows older than 30 days in a `pruneGitHubDeliveries` cron registered next to `pruneWebhookDeliveries` in `webhooks.go` (`p.app.Cron().MustAdd`, hourly at a different minute).

## Check runs

The Checks API puts a run on the commit and in the pull request's **Checks** tab, exactly where Actions appears: a yellow dot while the deploy runs, a green check when it succeeds, a red cross when it fails. It reports the deploy of a commit on the service's branch; it isn't meant to gate pull requests, whose commits aren't deployed in this version.

### Which deployments get one

A deployment gets a check run when all of these hold:

- The service's `git_provider` is `github`.
- The deployment's `kind` is `deploy`. `env_change` (an environment change), `upgrade` (an automatic runtime upgrade) and `tier_change` don't.
- Its release's `reason` is `deploy`; an environment change (`reason = env`) doesn't add a check.
- The commit is known: `pinnedCommit(rel)` for a pinned release (a push or a re-run), otherwise `rel.commit_sha`, which `runners.go` sets when the runner reports its checkout. Until then there's nothing to attach the check to.

### Status mapping

| Deployment | Check run |
|---|---|
| `pending`, `checking_out`, `building`, `rolling_out` | `status: in_progress` (yellow) |
| `succeeded` | `status: completed`, `conclusion: success` (green) |
| `failed` with `superseded` true | `status: completed`, `conclusion: cancelled` (gray) |
| `failed` | `status: completed`, `conclusion: failure` (red) |
| service deleted while in progress | `status: completed`, `conclusion: cancelled` (gray) |

### The reconciler

`internal/platform/github_checks.go`. Check runs are best-effort, so **nothing here runs inside a hook's transaction or can fail a deploy.**

- **Triggers.** Bind `OnRecordAfterCreateSuccess("deployments")`, `OnRecordAfterUpdateSuccess("deployments")` (only when `status` or `superseded` changed, never for `github_check_run_id` or `github_check_state`, which would loop), and `OnRecordAfterUpdateSuccess("releases")` when `commit_sha` went from empty to set (enqueue that release's deployments). Each trigger only sends the deployment ID to a buffered channel (size 256, non-blocking; drop when full; the sweep catches up). PocketBase runs `AfterSuccess` hooks after the transaction commits, so the worker sees committed data.
- **Worker.** One goroutine reads IDs and calls `reconcileCheck(id)`:
  1. Load the deployment, release and service; return if it doesn't qualify (above) or the commit isn't known.
  2. Compute the wanted state from the mapping: `in_progress`, `success`, `failure` or `cancelled`.
  3. If `github_check_state` already equals it, return.
  4. Mint a `checks` token for the service's installation and repository.
  5. No `github_check_run_id`: `POST /repos/{git_repo}/check-runs` with `name`, `head_sha`, `status`, `external_id` (deployment ID), `details_url`, `started_at` (deployment `created`) and `output`; for a deployment that's already finished, send `status: completed`, `conclusion` and `completed_at` in the same request. Otherwise `PATCH /repos/{git_repo}/check-runs/{id}` with the new `status`/`conclusion`/`completed_at` and `output`.
  6. Save **only** `github_check_run_id` and `github_check_state` with a targeted `UPDATE deployments SET ... WHERE id = ...` (or reload inside a transaction). Never `SaveNoValidate` the loaded record: a concurrent `finishDeployment` can change `status` between the load and the save, and the whole-record save would revert it. On a PATCH `404`, clear both `github_check_run_id` and `github_check_state`, so the next reconcile doesn't stop at step 3 and creates a new check instead of PATCHing a dead id forever. On any other GitHub error, log at warn level with the deployment ID and HTTP status, and return.
- **Service deletion.** Deleting a service cascades into its deployments, which would leave an in-progress check yellow forever because nothing is left to reconcile. `OnRecordDelete("services")` captures the service's in-progress run IDs (no GitHub call), and `OnRecordAfterDeleteSuccess("services")` marks them completed/cancelled with a "Service deleted" title after the delete commits, in a background goroutine so a slow GitHub never holds up the delete request (shutdown waits for it). A failed delete discards the capture. The branch guard runs first, so a blocked delete doesn't cancel anything. A run the worker creates while the delete is in flight isn't in the capture, so after creating an `in_progress` run and saving its state the worker loads the deployment again and, when it's gone, cancels the new run the same way.
- **Sweep.** Every 5 minutes, the worker reconciles deployments of GitHub services with `kind = deploy` created in the last 24 hours (paged 200 at a time, up to 2,000), calling the reconciler directly and stopping when the worker's context is cancelled. It must not send them to the channel: the sweep runs on the goroutine that drains it, so all but the buffer's 256 would be dropped. The reconciler returns without a GitHub call when the commit isn't known or `github_check_state` already matches. Before creating a check with no recorded run ID, the reconciler looks for an existing check carrying this deployment's external ID and adopts it, so a lost state save doesn't duplicate the check. A deployment that finished without ever knowing its commit (it failed before checkout) never gets a check and is skipped. That's the retry for GitHub outages and dropped triggers. After 24 hours a check is left as it is.
- Add `github_check_state` (text, hidden) next to `github_check_run_id` on `deployments`.

### Request fields

- `name`: `angelbase/<service name>`. A branch service has its own name, so each gets its own check.
- `details_url`: the console's service page, `<origin>/app/ns/<namespace slug>/services/<service name>`. The origin is the scheme and host of `github.app`'s `redirect_url`; the background worker has no request to take it from.
- `external_id`: the deployment ID.
- `output.title`: "Deploying <service>" while in progress, "Deployed <service>", "Deploy failed" or "Superseded by a newer deploy".
- `output.summary`: one or two plain sentences: the short commit, the branch, and on a failure only a **fixed** sentence ("The deploy failed. Build logs are in the console."). Never copy the deployment's event messages or `last_exit_reason` into it: a cell's exit reason is runner output and can contain environment values. Keep it under 1,000 characters and never include logs.

### Re-run

GitHub's **Re-run** button sends `check_run` with `action: rerequested`. Handle it in the webhook handler:

1. Ignore any other action with 200.
2. Require `check_run.app.id` to equal the configured `app_id`; otherwise 200, ignored.
3. Load the deployment from `check_run.external_id` and its service. The service must still be `github` with the same `git_repo_id` (`repository.id`) and `git_installation` (`installation.id`); otherwise 200 ignored "The service no longer builds from this repository."
4. Apply the installation limit and the duplicate rules as for a push, with the `check_run` reset rule (a rejected re-run is retried regardless of newer pushes), then write a `pending` row with `event` `check_run`, `commit` = `check_run.head_sha`, and `branch` = the service's `serviceRef`. The deploy job does the rest. Re-runs deploy even when `auto_deploy` is off, when the commit is already the current release, and when a newer push exists, since someone asked for them.

Anyone with write access to the repository can press **Re-run**, and it redeploys that commit even when it's older than the service's current release. **Re-run all checks** sends `check_suite: rerequested`, which is ignored in this version.

The App needs **Checks: Read & write**. Check tokens are minted separately from clone tokens with `permissions: {checks: "write"}` and never sent to a runner.

## Console API summary

| Method | Path | Who |
|---|---|---|
| `GET` | `/api/namespaces/{id}/github/connections` | Readers (Read key) |
| `POST` | `/api/namespaces/{id}/github/connections` | Signed-in approved writers (no key) |
| `POST` | `/api/github/connections/complete` | Signed-in approved users; writer to the pending namespace |
| `DELETE` | `/api/namespaces/{id}/github/connections/{connection}` | Delete level (signed-in writer, or Read+Write+Delete key) |
| `GET` | `/api/namespaces/{id}/github/repositories` | Writers (Write key) |
| `GET` | `/api/namespaces/{id}/github/repositories/{repoId}/refs` | Writers (Write key) |
| `POST` | `/api/github/webhook` | Public, signed |

Activity records `github.connection_connected`, `github.connection_disconnected`, and push and re-run deploys as `deployment.requested` with source `github`. Service creates and updates already log through the records API; add the new service fields to the safe-field list for service activity. API keys gain the new service fields in `serviceUpdateFields`, so a key can create or switch a GitHub service when the namespace has a live connection.

## CLI and agent skills

`abcli` exposes the namespace's GitHub App connection through a `github` noun that only reads:

| Command | Access | Returns |
|---|---|---|
| `github connections` | Read | The connected accounts, whether each is live, and whether GitHub is configured |
| `github repositories` | Read + Write | One row per repository across the live connections, with account, installation, ID, full name, privacy, default branch and truncation |
| `github refs <repository>` | Read + Write | The repository's default branch, branches and tags |

`service create` and `service update` take `--github-repo owner/name` or a numeric repository ID. It implies GitHub and resolves the installation and repository IDs through the same listing; the backend checks the source again on save. Do not combine it with `--repo` or `--git-secret`. `--auto-deploy=false` turns push deploys off; omitted keeps the backend default (on for a new GitHub service). Passing `--repo` switches a GitHub service back to Git.

The hosted MCP server includes a `github` skill. It tells an agent to check the connection, list repositories and refs, create or switch the source, and follow push deploys and check runs. The `service-create` and `service-deploy` skills point to it. See [GitHub in abcli and agent skills](github-cli-skills.md).

## Security

- Tokens and private key never reach the browser, a runner except as a release snapshot's Git password, or an edge. Sealed columns use the namespace key; `github.app` is excluded from runner config.
- The App key can mint a token for any installation of the App, so installation ownership is always checked against the namespace's connections before a save.
- Repository access follows the namespace's connections, checked in the picker and on every source save. A member leaving doesn't revoke a connection; the namespace keeps it.
- Clone tokens are scoped to one repository with `contents: read`. No installation-wide token is ever minted. Check tokens carry only `checks: write` and never leave the backend.
- OAuth state is single-use, user- and namespace-bound, expires in 10 minutes, and uses PKCE S256. The callback checks the signed-in user.
- Webhook signatures are constant-time HMACs over the raw body, with replay protection and rate limits.
- **Re-run** on a check lets anyone with write access to the repository deploy that check's commit, even one older than the service's current release.
- The GitHub API client uses a timeout, no redirects, and pinned API version/headers. The API host is fixed (`api.github.com`, `github.com`), so no user input chooses where credentials go.

## Files

Backend (`backend/`):

| File | Change |
|---|---|
| `internal/migrations/<timestamp>_github.go` | New. Service fields, `github_connections` (unique `(namespace, account_id)`), `github_deliveries` (unique `(delivery_id, service)`, index `(service, created)`), deployment fields, index `(git_provider, git_repo_id)` on services. Down migration removes them. |
| `internal/github/` | New package with no PocketBase imports: App JWT, installation token minting, OAuth exchange and refresh, user/installation/repository/ref calls, check-run create/update/lookup, payload structs. `APIBase` and `WebBase` are package vars (`https://api.github.com`, `https://github.com`) so tests can point them at `httptest`. Every request sets `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`, a 5-second timeout, and a `CheckRedirect` that refuses redirects. |
| `internal/platform/github.go` | New. `bindGitHub`, `parseGitHubApp`/`githubApp`, OAuth state, connection routes, `liveGitHubConnections`, per-connection refresh locks. |
| `internal/platform/github_sources.go` | New. Picker routes (repositories/refs), `githubRepoAccess`, `checkGitHubSource`. |
| `internal/platform/github_tokens.go` | New. Purpose-keyed token cache, `mint`, `cachedClone`, `warmGitHubCloneToken`, warmer goroutine. |
| `internal/platform/github_webhook.go` | New. Webhook handler (signature check), push and repository handling, `syncGitHubRepository`, deploy job. `pruneGitHubDeliveries` is registered as a cron in `bindGitHub`. |
| `internal/platform/github_checks.go` | New. Hooks, reconciler worker, sweep, re-run. |
| `internal/platform/platform.go` | Call `bindGitHub`; start and stop the warmer, deploy job and check worker next to `runDomainChecks`. |
| `internal/platform/config.go` | `github.app` validation; `github.` in `runnerConfigKey`. |
| `internal/platform/git_source.go` | GitHub path in `gitCredentials`. |
| `internal/platform/branches.go` | `checkServiceSource` GitHub branch; `serviceRef` replaces `cmp.Or(ref, "master")`; `branchCopiedFields`; `validateFamily`; mint in `resetRepository`. |
| `internal/platform/services.go` | `master` default only for Git services; `git_repo` and `git_default_branch` in `backendFields`. |
| `internal/platform/deploy.go` | `serviceRef` in `startDeploy`; `superseded` at the two supersede sites in `updateDeployments`; mint before the manual deploy. |
| `internal/platform/webhooks.go` | Mint before the per-service webhook deploy. |
| `internal/platform/namespaces.go` | Recompute roles on membership changes; GitHub connections stay with the namespace. |
| `internal/platform/collection_access.go` | `serviceUpdateFields`; `keyClosedCollections`. |
| `internal/platform/sealed_fields.go` | `github_connections` tokens. |
| `internal/platform/activity_requests.go` | The two connection actions. |
| `api/openapi.yaml` | New readable routes and service fields; run `make api-lint`. |
| `internal/abcli/cmd_github.go` | New. `github connections`, `github repositories`, `github refs`, and the repository resolver used by service create/update. |
| `internal/abcli/cmd_service.go` | `--github-repo`, `--auto-deploy`, and source-switch handling. |
| `internal/skills/github/SKILL.md` | New. Connection check, repository/ref choice, create and source switch, push deploys. |
| `internal/skills/service-create/SKILL.md` | GitHub repository path and the auto-deploy default. |
| `internal/skills/service-deploy/SKILL.md` | Push deploys and check runs. |

Tests sit beside each file and use a fake GitHub API (`httptest.Server`) that serves the endpoints above with canned JSON and records requests.

Console (`frontend/src/`):

| File | Change |
|---|---|
| `components/github-source.tsx` | New. Provider pane states, repository shelf and filters, branch picker. |
| `components/github-mark.tsx` | New. Inline GitHub mark used by the shelf and provider switch. |
| `components/github-integration.tsx` | New. `GitHubIntegration` card, callback and setup pages. |
| `lib/github.ts` | New. Query hooks and DTO types. |
| `pages/NewService.tsx` | Provider switch, payload, validation. |
| `pages/Integrations.tsx` | Render `GitHubIntegration`. |
| `pages/Service.tsx` | Repository card link, **Automatic deploys** switch. |
| `lib/pb.ts` | `Service` fields. |
| `main.tsx` | `githubCallbackRoute` and `githubSetupRoute` (`/github/setup`). |

Docs (`docs/`): this file, `README.md` index, `collections.md`, `install.md` (operator setup), `webhooks.md`, `secrets.md`, `namespace-activity.md`, and the user docs' create-service page.

## Rules for implementers

- Follow `backend/AGENTS.md`: route access declarations, `principalUserID`, activity coverage, `api/openapi.yaml` and `make api-lint`.
- Never call GitHub inside a database transaction. Request hooks (`checkGitHubSource`) and deploy callers may call it before opening one; check runs run in their own worker.
- Never change the runner or its protocol. GitHub tokens travel as the existing Git username and password.
- Use `serviceRef(svc)` wherever code needs a service's branch; never write `cmp.Or(ref, "master")` again.
- Don't reuse `retryableDelivery`; GitHub deliveries retry only `rejected` rows.
- Don't log tokens, the private key, the webhook secret, payload bodies or OAuth codes.
- Leave existing Git services working exactly as before.
- Each step ends with `go test ./...` and `make api-lint` in `backend/`, and `bun run typecheck` in `frontend/`. Commit each step on `master` in the repository it changes.

## Work plan

1. **Schema and config.** Migration, sealed fields, collection policies, `github.app` validation and runner/edge exclusion, a minimal App client with JWT and installation tokens, fake-API tests.
   Done when an existing database starts, the operator can save a valid `github.app`, no GitHub secret is in a runner or edge snapshot, and token/JWT tests pass.
2. **Connection flow and settings UI.** OAuth start/complete, refresh, revocation, connections routes and the Integrations card.
   Done when a staging member can connect a GitHub account, see it listed, reconnect after revocation, and disconnect without breaking existing services.
3. **Source picker and deploys.** Repo/refs endpoints, provider switch, service fields and validation, credentials, branches, Service page, Git flow untouched.
   Done when a service from a private repository deploys successfully, a wrong branch or an invisible repository is refused at creation, and a branch deploys from the same repository.
4. **Push deploys.** App webhook, delivery table, background deploy job, matching including the default branch, `auto_deploy` switch, `repository` rename handling.
   Done when a push deploys the parent and every matching branch exactly at the pushed commit, duplicate deliveries don't redeploy, a delivery with no runner or over the rate limit can be retried, and a rename updates the service.
5. **Check runs.** Check-run lifecycle and the re-run event.
   Done when a deploy shows a yellow in-progress check that turns into a green check or red cross, and **Re-run** starts a new deploy of the same commit.
6. **Docs and polish.** Operator and user docs, activity labels, empty and failure states, `truncated` picker handling.
   Done when the docs describe the shipped behavior and a new operator can register the App from them alone.

## Tests

Each line is one test (or one table case). Names are suggestions; put them in the `_test.go` file beside the code.

**`internal/github`**

- JWT: RS256, `iss` is the App ID string, `iat` is 60 s in the past, `exp` is 9 minutes ahead; PKCS#1 and PKCS#8 keys both parse.
- Installation token request body carries `repository_ids` and `permissions` per purpose.
- Webhook signature: correct, wrong, missing `sha256=` prefix, uppercase hex, empty header.
- Every client request has the API version header and refuses a redirect.

**Config**

- `github.app` with a missing field, a non-RSA key, an `http://` or query-carrying `redirect_url` is refused; a valid one saves.
- A runner snapshot never contains a `github.*` key.

**Connections**

- Start: state is single-use, bound to user and namespace, expires after 10 minutes, at most 10 pending per user (1,000 overall), 503 when unconfigured, refused for readers.
- Complete: unknown, expired or other user's state → 400; success stores sealed tokens and writes `github.connection_connected`.
- Refresh: near-expiry token refreshes before a call; `bad_refresh_token` marks the connection revoked; a timeout or 5xx during refresh leaves it live; two concurrent calls refresh once.
- The migration creates `access_token_sealed` and `refresh_token_sealed`, and the stored values are ciphertext.
- `github_app_authorization` revoked marks every connection for that account.
- A connection belongs to the namespace: removing or demoting the member who authorized it leaves it live and keeps its tokens.
- Disconnect deletes the row, writes `github.connection_disconnected`, and an existing service still deploys.

**Picker**

- Lists only repositories from `/user/installations/{id}/repositories` (the fake serves a repository in the installation that the user list omits; it must not appear).
- Dedupe across two connections seeing the same installation; pagination; `truncated` at 10 pages; one revoked connection doesn't hide the others; a read-only API key is refused (403) while a Read+Write key can list repositories and refs.
- Refs for a repository outside the caller's list → 404.

**Service save**

- GitHub create sets `git_repo`, `git_default_branch`, `repo_url`, clears `git_secret`, and ignores client values for them.
- Refused: installation not visible to any live connection; installation visible but the repository isn't in that installation's list for any connected user; provider switch on update; unknown branch or tag.
- Accepted: empty `ref`, a 40- or 64-hex commit, a tag.
- Unchanged source fields skip every GitHub call but still restore `git_repo`, `git_default_branch`, `repo_url` and `git_secret` from the stored record, so a forged body changes none of them.
- An API key can create a GitHub service when the namespace has a live connection, and can't without one.
- Git services: `ref` still defaults to `master`; all existing Git URL, secret and probe tests pass unchanged.

**Credentials and tokens**

- `gitCredentials` for a GitHub service returns `x-access-token` and the cached clone token, makes no HTTP request (the fake fails the test if called), and uses the family root's fields for a branch.
- `checkGitHubSource` mints the clone token before calling `checkRepository`; the probe's `gitCredentials` makes no HTTP request.
- Cold cache: empty credentials, then a background mint and a revision bump.
- No installation-wide token is ever requested (the fake fails a mint without `repository_ids`).
- Cache: fresh reuse, re-mint after the fresh window, stale-but-usable fallback when GitHub is down, failure after `expires_at - 30s`, single mint under concurrency.
- 403/404 and network errors map to the two user messages.

**Branches**

- A branch copies the provider fields; `validateFamily` refuses a differing provider, installation or repository ID; a parent with branches can't change repository.
- A parent save that refreshes `git_repo`, `repo_url` and `git_default_branch` from GitHub succeeds and writes the new values to its branches.
- A `repository` rename saved member by member through `syncGitHubRepository` succeeds for a parent with two branches.
- Changing `git_repo_id` or `git_installation` on a GitHub parent with branches is refused; Git families keep the existing `repo_url`/`git_secret` rules.
- `serviceRef` is used for family branch uniqueness: a branch with `ref: "main"` and a parent with empty `ref` on a `main`-default repository conflict.

**Webhook and job**

- 401 on a bad signature and the failure bucket throttles; 413 over 5 MB; 503 when unconfigured; `ping` 200.
- Push ignores: `deleted`, all-zero `after`, branch with no matching service.
- Ref kinds: a tag push named like a branch service's branch doesn't deploy it, and a branch push named like a tag service's tag doesn't deploy it; normal branch and tag pushes deploy; an empty-`ref` service deploys only branch pushes of the default branch; an unresolved service is resolved by the job (branch wins when both exist) and a same-name tag push is then ignored; saving a ref records `git_resolved_ref`, which a client can't set.
- A push to `main` deploys the parent (`ref: ""`, default `main`) and a branch service with `ref: "main"`, both pinned to `after`, and not a service with `auto_deploy` off or a different installation.
- The handler returns before any deploy starts (the job is paused in the test).
- Duplicate delivery → ignored; redelivery of a `rejected` row deploys; redelivery of an older `rejected` row after a newer push is ignored; a deployed-then-failed row is not retried.
- Rate limit: the 31st matching delivery in a minute is recorded `rejected` with an empty `service` and answered 429; a redelivery still over the limit updates that row (no unique-index error); one under the limit deletes it and deploys. Pushes no service deploys don't use the limit.
- Redelivery of a two-service delivery where one deployed and one was rejected resets only the rejected row and inserts nothing.
- A delivery with per-service rows that is redelivered over the limit writes no empty-service row; a later redelivery under the limit resets only its rejected per-service rows and inserts nothing.
- A newer `rejected` push still blocks an older `pending` push; a `check_run` row is not blocked by either the newer-push guard or `commitDeployed`.
- Job: no runner → `rejected` with the capacity message; unknown error stays `pending`; one-hour-old `pending` → `rejected`; activity event written with source `github` in the deploy's transaction.
- `repository` renamed updates `git_repo` and `repo_url` on the whole family; `edited` with a new default branch updates `git_default_branch` and the next push to the new default deploys an empty-`ref` service.

**Checks**

- Pinned deploy creates the check at once with `in_progress`; a manual branch deploy creates it only after the release reports `commit_sha`.
- `succeeded` → `success`, `failed` → `failure`, superseded → `cancelled`; repeated saves don't PATCH twice.
- No check for `env_change`, `upgrade`, `tier_change`, or a Git service.
- GitHub 500 on create: the deploy still succeeds, and the sweep creates the check later.
- A deployment that failed before checkout never gets a check from the sweep.
- The sweep creates checks for more deployments than the channel buffer holds, and lists no Git service's deployments.
- A check run created while its service is being deleted is cancelled.
- The worker updates only `github_check_run_id` and `github_check_state`; a concurrent status change is preserved; a PATCH 404 clears the id and the state, and the next sweep creates a new check.
- A rejected re-run, redelivered after a newer push, resets to `pending` and deploys its `head_sha`.
- Re-run: valid `rerequested` deploys `head_sha` even with `auto_deploy` off, when the commit is already the current release, and when a newer push exists; another App's check, a moved service and a non-`rerequested` action are ignored; `check_suite` is ignored.

**Source changes**

- A standalone GitHub service switches to Git and back through the records API: provider fields, `repo_url`, `git_secret`, `auto_deploy`, `git_generation` and `build_cache_generation` all follow the rules above.
- A branch and a parent with branches refuse a provider switch; a Git parent with branches still accepts a new shared secret.
- An active deployment (`pending`, `checking_out`, `building` or `rolling_out`) refuses the switch.

**Environment changes**

- With GitHub unavailable (no App configured), an environment change on a deployed GitHub service still creates the `env` release and rolls it out.

**Existing behavior**

- All existing Git URL, secret, branch, webhook and deploy tests pass unchanged.
