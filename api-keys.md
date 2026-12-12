# API keys and CLI

The public [API reference](https://angelbase.ai.id/api/) is built from the
[OpenAPI spec](https://github.com/lemnicloud/backend/blob/master/api/openapi.yaml). Each operation a key
can call lists its level as `x-access-level`. A backend test checks the spec
against the route declarations, so update the spec in the same change as a
route.

How routes and collections declare access is described in the
[permissions plan](permissions-plan.md).

## Keys

There are two kinds of API key. Both hold one access level:

| Level | Stored as | Covers |
| --- | --- | --- |
| Read | `read` | Viewing what a `viewer` can view: resources, logs, usage, and activity |
| Read + Write | `write` | Also creating and changing resources, and actions such as deploying |
| Read + Write + Delete | `delete` | Also deleting resources |

- A **namespace key** is a namespace credential, for CI and shared scripts.
  It belongs to its namespace, not to the person who created it.
- A **user key** belongs to a user, for their own CLI and scripts. It reaches
  every namespace the user belongs to, including ones they join later, or a
  chosen set of them.

Both kinds live in the `api_keys` collection. A namespace key sets
`namespace`. A user key sets `user`, and either `all_namespaces` or the
`namespaces` it was given.

### Namespace keys

A key has no user and no role. Where a handler checks a role list, a key
counts as `readers` at Read and as `writers` and `admins` at Read + Write.
Delete is enforced by the route's declared level and by the collection rules.
Ownership needs a user: no key grants, changes, or removes the `owner` role.

### User keys

In each namespace, a user key acts with the lower of its level and the user's
current role. The user's membership must allow the operation, as it would in
the console, and the key's level must cover it. A `viewer` therefore gets
Read with any key, and a `developer` can't manage members whatever the key's
level. Role changes apply to the next request. A user key never carries
`superadmin` access: it reaches only the user's memberships.

Collection rules give user keys their own clause, next to each namespace key
clause. It requires that the key covers the namespace, that the user is in the
role list the rule asks of users, and that the key's level covers the operation:

```text
@request.auth.collectionName = "api_keys" && @request.auth.user != "" &&
(@request.auth.all_namespaces = true || @request.auth.namespaces.id ?= namespace) &&
namespace.writers.id ?= @request.auth.user && @request.auth.level != "read"
```

Custom routes check the same through `canAccess`.

No key can create or delete a namespace, use the volume file
explorer, connect Google Drive, open the monitoring dashboard, redeem credit
codes, or manage API keys. These routes are declared user only.

A Read + Write key can open an interactive shell
(`POST /api/services/{id}/shell`) and run a command in a service
(`POST /api/services/{id}/exec`), as `abcli service shell` and
`abcli service exec` do. Both are Write routes and record activity.

## Authentication

`Authorization: Bearer ac_key_<id>.<secret>`. The backend looks up the key by
ID and compares an HMAC-SHA256 digest of the token, keyed by a key derived
from the platform key (`platformkey.APIKeyHashKey`, label
`angelcloud/api-key/v1`). A copied database without the platform key can't
check or forge a token.

A key stops working when it is revoked or its namespace is deleted. Keys of a
personal namespace also stop while the account it belongs to is not approved.
Member and password changes don't affect a namespace key.

A user key stops while its user is not approved, and is deleted with the user.
It loses a namespace when the user leaves it. A deleted namespace drops out of
the key's chosen set, and the key stays.

`api_keys` is a PocketBase auth collection so a valid key can be a request's
auth record and collection rules can name it. Password, OTP, OAuth2, and MFA
sign-in are off, and its records API is closed to everyone but superusers.
`last_used_at` is written at most once a minute per key, without hooks.

## Requests

For a key request, the backend checks the route before the handler runs:

1. Find the route's declaration. A route that isn't declared for keys returns
   403.
2. Compare the key's level with the route's. A lower level returns 403.
3. Resolve the namespace the request targets. A namespace the key can't read
   returns 404. A user key needs the user to be a member.

Records API requests are checked against the collection's declaration instead.
Lists accept only `page`, `perPage`, `skipTotal`, `fields`, `expand`,
`namespace`, and `service=<id>` on collections with a `service` field. A
namespace key's list is filtered to its namespace. A user key's list covers
all of its namespaces, bounded by the collection rules, or the one named by
`namespace`. A key may expand only a collection's declared relations, and an
expanded record shows only its ID and its label field (`name`, `version`, and
so on). Writes accept only the declared fields, including uploaded
files, and no query parameters. A new record must name the key's namespace.
Each tenant collection rule also includes the key clause, bounding the key to
its namespace and level.

## Management

Owners and admins manage a namespace's keys on its **Secrets** page. The routes
are user only, and never list user keys.

| Method and path | Behavior |
| --- | --- |
| `GET /api/namespaces/{id}/api-keys` | List key metadata: name, level, masked preview, creator, creation and last use |
| `POST /api/namespaces/{id}/api-keys` | Accept `name` and `level`. Return metadata and the one-time `token` with HTTP 201 |
| `PATCH /api/namespaces/{id}/api-keys/{key}` | Change `name` or `level`. The token stays the same |
| `DELETE /api/namespaces/{id}/api-keys/{key}` | Revoke the key and return HTTP 204 |

Only owners and admins manage keys, because a Read + Write key can manage
members, custom domains, and routes, which are admin operations. Creating,
changing, and revoking a key record `api_key.created`, `api_key.updated`, and
`api_key.revoked` with its name and level, never the token.

Users manage their own keys under **API keys** on the **Profile** page. These
routes are also user only, and change only the signed-in user's keys.

| Method and path | Behavior |
| --- | --- |
| `GET /api/account/api-keys` | List the user's keys: name, level, `all_namespaces` or `namespaces`, masked preview, creation and last use |
| `POST /api/account/api-keys` | Accept `name`, `level`, and `all_namespaces` or `namespaces`. Return metadata and the one-time `token` with HTTP 201 |
| `PATCH /api/account/api-keys/{key}` | Change `name`, `level`, `all_namespaces`, or `namespaces` |
| `DELETE /api/account/api-keys/{key}` | Revoke the key and return HTTP 204. Allowed while the account is not approved |

Each chosen namespace must be one the user is a member of, up to 100. Creating
and changing a key needs an approved account. These are account changes, so
they record no namespace activity. Activity from a user key names the key and
its user: `actor_kind` is `api_key`, and the label is
`API key <name> of <user>`.

## Webhooks and schedules

Webhooks and schedules act as whoever created or last saved them. A key that
creates a webhook is stored in `webhooks.created_by_key`, and a key that saves
a schedule in `scheduled_jobs.run_as_key`. Deliveries and runs stop when that
key is revoked or drops below Read + Write. A schedule deletes old snapshots
for retention only when its key has Read + Write + Delete.

## CLI and MCP

Build `abcli` from `cmd/abcli` in the backend repository. Set
`ANGELBASE_API_KEY` and optionally `ANGELBASE_URL`. By default, the CLI uses
`https://angelbase.ai.id`. With a user key, choose a namespace with
`--namespace <slug or ID>` or `ANGELBASE_NAMESPACE`. A key that reaches only
one namespace needs neither. Commands use the same route and collection policies
as scripts and the hosted MCP endpoint at `https://angelbase.ai.id/mcp`.

See the [abcli and MCP design](abcli.md) for command mappings and packaging.
