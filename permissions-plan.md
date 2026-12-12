# Permissions plan

Replace the hand-written API key allowlists with one access declaration per
collection and per custom Go route. API keys become namespace credentials,
managed on the Secrets page, with one of three access levels.

## Problem

API key access is enforced in `internal/platform/api_keys.go` and
`api_key_resources.go` with `switch` statements over route pattern strings and
per-collection field maps. This has four problems:

- Every custom route is written twice: once at registration, once in the
  allowlist. The activity registry in `activity_requests.go` is a third copy.
- Field allowlists repeat the collection schema.
- Only API keys use it. A future MCP service or other credential would need a
  copy.
- Keys belong to a user. A CI key stops working when the person who made it
  leaves the namespace or changes their password, and the key's access shifts
  with that person's role.

New routes stay closed to keys by default, which is safe, but nothing reminds
the author to decide.

## Levels

Every operation has one level:

| Level | Covers |
| --- | --- |
| Read | Viewing what a `viewer` can view: resources, logs, and activity |
| Write | Creating and updating resources, and actions such as deploying, running a schedule, or rotating a webhook secret |
| Delete | Deleting resources |

An API key holds one of three access levels. Each includes the ones above it:

- **Read**
- **Read + Write**
- **Read + Write + Delete**

Some operations are **user only** and never accept a key, whatever its level.

## Principals

Every authenticated request has one principal:

- **User.** A console session. Access follows the user's namespace role, as it
  does today.
- **API key.** A namespace credential with an access level. It has no user and
  no role.

Each operation declares its level. Users keep the role checks in the handlers;
the Role column below records them. A key needs only the level.

Handlers ask the principal instead of the user ID, through
`canAccess(app, e.Auth, ns, field)` in `principal.go`. For a user it checks the
role list as before. For a key it checks the key's namespace and maps
`readers` to Read and `writers` and `admins` to Read + Write. The handler still
runs its own validation and invariants, such as "only an owner can add an
owner" and "a namespace keeps one owner".

Before this change, 77 handler call sites read `e.Auth.Id` for access checks
or to record who made a change. Each one now:

- Calls `canAccess` for an access check.
- Attribution fields such as `deployments.created_by` and
  `volume_snapshots.created_by` stay user relations. They are left empty for a
  key request, as they are for automated requests, and activity records the
  key as the actor.
- Rules that compare roles require a user. A key can add members and change
  roles up to `admin`, and never grants, changes, or removes the `owner` role.

### Record rules

Collection rules use `@request.auth.id` against the namespace role lists. For
a key request, the authenticated record is the `api_keys` record, and each
tenant collection rule gains one clause:

```text
@request.auth.collectionName = "api_keys" && @request.auth.namespace = namespace
```

The clause sits next to the superadmin clause, inside the group that grants
access, so conditions after the group, such as `namespace.kind = "shared"`,
still apply to keys. Create and update clauses add
`@request.auth.level != "read"`, and delete clauses add
`@request.auth.level = "delete"`. Namespaces never get create or delete
clauses. The collection declarations decide the operations and fields. Custom routes stop using
`apis.RequireAuth("users")` and use the route wrapper instead, which accepts
either principal.

### Namespace scope

Every declaration names how to find the namespace of the target:

- `namespacePath("id")`: the path parameter is a namespace ID.
- `servicePath("id")`, `volumePath("id")`: load the record and use its
  `namespace`.
- A collection declaration's `namespaceField`: for records, read the field on
  the stored record and, for creates and updates, on the submitted record too.
- `globalRead()`: no namespace, such as the platform model catalog.

A key whose namespace differs from the resolved one gets 404, before the
handler runs and before activity is recorded.

## Collection policies

Each collection has one entry in `collectionPolicies` in
`collection_access.go`, or is listed in `keyClosedCollections`:

```go
"services": {namespaceField: "namespace", read: true, create: serviceCreateFields, update: serviceUpdateFields, delete: true},
```

- `create` and `update` list the fields a key may submit, and both need Read +
  Write. Fields not listed are server-owned, such as `release`,
  `git_generation`, and `vxlan_id`. Fields only in `create`, such as
  `namespace` and `name`, can't change on update. `nil` refuses the operation.
- The key middleware checks the level, the namespace, and query parameters
  before PocketBase runs. A record request hook checks the submitted fields,
  including multipart file fields and `+`/`-` modifiers, and the namespace of
  the loaded record.
- List requests from keys get a server-added namespace filter, and arbitrary
  `filter` and `sort` stay disabled for keys. A key may `expand` only the
  relations in the collection's `expand` map, one level deep. The server
  rewrites `fields` so an expanded record carries only its `id` and the label
  field the map names, and PocketBase applies the related collection's view
  rule. Runtimes, tiers, edge configs, and secrets have view rules for keys for
  this, but stay closed to keys in the records API.
- A collection with no declaration is closed to keys. A test fails when a
  collection is in neither list.

| Collection | Read | Write | Delete |
| --- | --- | --- | --- |
| `namespaces` | yes | `avatar` only, `admin` for users | user only |
| `services` | yes | yes | yes |
| `releases`, `deployments` | yes | no | no |
| `networks` | yes | yes | yes |
| `volumes` | yes | yes | yes |
| `namespace_members` | yes | role only, `admin` for users | yes, `admin` for users |
| `domains`, `service_routes` | yes | through their routes | through their routes |
| `api_keys` | user only | user only | user only |

PocketBase routes other than record CRUD (`/api/batch`, realtime, auth, files,
settings) stay closed to keys.

## Route policies

Custom routes are registered through a small wrapper that requires a policy:

```go
r, svc := newRoutes(se), servicePath("id")
r.POST("/api/services/{id}/routes", requireApproved(p.createServiceRoute), writeAccess(svc).logs("route.created"))
r.GET("/api/platform/models", p.models, globalRead())
r.POST("/api/credits/redeem", requireApproved(p.redeemCreditCodeRequest), userOnly())
r.POST("/api/webhooks/{id}", p.receiveWebhook, publicAccess())
```

The wrapper in `access.go` stores the declaration in a registry keyed by the
route pattern and binds PocketBase's auth requirement: users and keys,
users only, or nothing for public routes. The API key middleware checks every
key request against the registry before the handler runs. The activity action
is part of the same declaration and replaces the `activityServiceActions`,
`activityNamespaceActions`, and `activityVolumeActions` maps.

### Classification

Levels follow what a route does, not its HTTP method. Role is the lowest role
for users; a key needs only the level.

**Namespace routes**

| Route | Level | Role |
| --- | --- | --- |
| `GET /api/namespaces/{id}/usage` | Read | viewer |
| `GET /api/namespaces/{id}/activity` | Read | viewer |
| `GET /api/namespaces/{id}/latest-deployments` | Read | viewer |
| `GET /api/namespaces/{id}/service-options` | Read | viewer |
| `GET /api/namespaces/{id}/resolve` | Read | viewer |
| `GET /api/namespaces/{id}/members` | Read | viewer |
| `POST /api/namespaces/{id}/members` | Write | admin |
| `GET /api/namespaces/{id}/secrets` | Read | viewer |
| `POST /api/namespaces/{id}/secrets` | Write | developer |
| `PATCH /api/namespaces/{id}/secrets/{secret}` | Write | developer |
| `DELETE /api/namespaces/{id}/secrets/{secret}` | Delete | developer |
| `GET /api/namespaces/{id}/scheduled-jobs` | Read | viewer |
| `GET /api/namespaces/{id}/scheduled-jobs/{job}` | Read | viewer |
| `GET /api/namespaces/{id}/scheduled-jobs/{job}/runs` | Read | viewer |
| `POST /api/namespaces/{id}/scheduled-jobs` | Write | developer |
| `PUT /api/namespaces/{id}/scheduled-jobs/{job}` | Write | developer |
| `POST /api/namespaces/{id}/scheduled-jobs/{job}/run` | Write | developer |
| `DELETE /api/namespaces/{id}/scheduled-jobs/{job}` | Delete | developer |
| `GET /api/namespaces/{id}/backup-connections` | Read | viewer |
| `POST /api/namespaces/{id}/backup-connections/google-drive` | user only | developer |
| `POST /api/backup-connections/google-drive/complete` | user only | developer |
| `DELETE /api/namespaces/{id}/backup-connections/{connection}` | Delete | developer |
| `GET`, `POST`, `PATCH`, `DELETE /api/namespaces/{id}/api-keys…` | user only | see [API keys](#api-keys) |

**Service routes**

| Route | Level | Role |
| --- | --- | --- |
| `POST /api/services/{id}/deploy` | Write | developer |
| `POST /api/services/{id}/branches` | Write | developer |
| `GET /api/services/{id}/releases/{release}/build-log` | Read | viewer |
| `GET /api/services/{id}/source` | Read | viewer |
| `POST /api/services/{id}/source/search` | Read | viewer |
| `PATCH /api/services/{id}/source` | Write | developer |
| `GET /api/services/{id}/deployed-source` | Read | viewer |
| `GET /api/services/{id}/favicon` | Read | viewer |
| `GET /api/services/{id}/env` | Read | viewer |
| `PUT /api/services/{id}/env` | Write | developer |
| `PATCH /api/services/{id}/env` | Write | developer |
| `POST /api/services/{id}/build-cache/clear` | Write | developer |
| `POST /api/services/{id}/repo/reset` | Write | developer |
| `GET /api/services/{id}/traffic-configs` | Read | viewer |
| `GET /api/services/{id}/operations` | Read | viewer |
| `POST /api/services/{id}/operations/inspect` | Read | viewer |
| `POST /api/services/{id}/operations/{operation}/read` | Read | viewer |
| `POST /api/services/{id}/operation-tables/{table}/read` | Read | viewer |
| `POST /api/services/{id}/operations/{operation}/invoke` | Write | developer |
| `GET /api/services/{id}/operation-runs` | Read | viewer |
| `GET /api/services/{id}/operation-runs/{run}` | Read | viewer |
| `POST /api/services/{id}/domains` | Write | admin |
| `PUT /api/services/{id}/domains/{domain}/verification` | Write | admin |
| `PUT /api/services/{id}/domains/{domain}/redirect` | Write | admin |
| `PUT /api/services/{id}/domains/{domain}/certificate` | Write | admin |
| `POST /api/services/{id}/domains/{domain}/check` | Write | admin |
| `DELETE /api/services/{id}/domains/{domain}/certificate` | Delete | admin |
| `DELETE /api/services/{id}/domains/{domain}` | Delete | admin |
| `POST /api/services/{id}/routes` | Write | admin |
| `DELETE /api/services/{id}/routes/{route}` | Delete | admin |
| `GET /api/services/{id}/webhooks` | Read | viewer |
| `GET /api/services/{id}/webhooks/{webhook}/deliveries` | Read | viewer |
| `POST /api/services/{id}/webhooks` | Write | developer |
| `PATCH /api/services/{id}/webhooks/{webhook}` | Write | developer |
| `POST /api/services/{id}/webhooks/{webhook}/rotate` | Write | developer |
| `DELETE /api/services/{id}/webhooks/{webhook}` | Delete | developer |
| `POST /api/services/{id}/shell` | user only | developer |
| `GET /api/monitoring/services/{id}` | user only | viewer |

**Volume routes**

| Route | Level | Role |
| --- | --- | --- |
| `GET /api/volumes/{id}/snapshots` | Read | viewer |
| `POST /api/volumes/{id}/snapshots` | Write | developer |
| `POST /api/volumes/{id}/snapshots/{snapshot}/restore` | Write | developer |
| `DELETE /api/volumes/{id}/snapshots/{snapshot}` | Delete | developer |
| `POST /api/volumes/{id}/files` and every other `/api/volumes/{id}/files…` route | user only | as today |

**Platform and account routes**

| Route | Level | Role |
| --- | --- | --- |
| `GET /api/platform/info` | Read, global | any approved user |
| `GET /api/whoami` | Read, global | any approved user |
| `GET /api/platform/models` | Read, global | any approved user |
| `POST /api/credits/redeem` | user only | any approved user |

**Self-authenticated routes** (`Public()`): `GET /api/auth/captcha`,
`GET /api/monitoring/verify`, `GET /api/shells/{ticket}`,
`GET /api/volume-files/download/{ticket}`, `POST /api/webhooks/{id}`,
`POST /internal/storage/activity`, `POST /internal/storage/activity/batch`,
and `GET /metrics`. Each keeps its own authentication.

Notes on the calls that are not obvious:

- A key level never reaches further than the matching role. Read matches
  `viewer`, so a route that only developers can use is at least Write, even if
  it changes nothing.
- Reading service operations is Read: listing, inspecting, and reading them,
  their tables, and their runs changes nothing, so viewers and Read keys can,
  as they can read logs. This shows the app's own data, such as a database's
  users.
- Clearing a build cache and resetting a repository are Write. They discard
  data the platform rebuilds, not user data.
- Invoking a service operation is Write. An operation can change the app's own
  data, so a Read key must not run it.
- Removing an uploaded certificate is Delete, since it deletes stored key
  material.
- The shell, the volume file explorer, Google Drive connection setup, and the
  monitoring dashboard link are user only. The shell and file explorer give
  direct access to code and data. Drive setup and the dashboard link need a
  browser session.
- Service choices are Read: listing a network's services and their endpoints
  changes nothing.
- The roles in these tables are the handler checks, confirmed against the code
  when the routes moved to the registry.

## Coverage tests

These tests make forgetting a decision fail the build:

- Every route on the built router has a policy, except PocketBase built-ins,
  which are listed explicitly. Registering a route directly on `se.Router`
  fails the test.
- Every collection has a collection policy or `Internal()`.
- Every key-accessible operation in `backend/api/openapi.yaml`
  carries an `x-access-level` value that matches the registry, and every
  key-accessible route appears in the spec.
- Activity coverage tests read actions from the registry instead of the maps.
- For each route, a key one level below the route's level gets 403, and a key
  at the level passes the access check. User-only routes refuse every key.

## API keys

Keys move from **Profile** to the namespace **Secrets** page and belong to the
namespace. There are no keys in use, so the existing `api_keys` records and the
Profile section are removed rather than migrated.

- `api_keys` has `namespace`, `name`, `level` (`read`, `write`, or `delete`),
  `token_hash`, `preview`, `created_by` (a user relation kept for the record,
  not for access), and `last_used_at`.
- The token digest is an HMAC keyed by a key derived from the platform key
  (`platformkey`, label `angelcloud/api-key/v1`). Password and member changes
  do not affect a key. A key stops working when it is revoked, its namespace is
  deleted, or, for a personal namespace, its owner's account is not approved.
- A key's level can be changed after creation without changing the token.

### Managing keys

| Method and path | Behavior |
| --- | --- |
| `GET /api/namespaces/{id}/api-keys` | List keys |
| `POST /api/namespaces/{id}/api-keys` | Create a key and return its token once |
| `PATCH /api/namespaces/{id}/api-keys/{key}` | Change its name or level |
| `DELETE /api/namespaces/{id}/api-keys/{key}` | Revoke it |

These routes are user only, so a key cannot create or widen keys. Only
namespace owners and admins can list, create, change, or revoke keys. A Read +
Write key can manage members, domains, and routes, which are admin operations,
so allowing developers to create keys would let them escalate. Developers and
viewers see that the Secrets page has API keys but not the list.

Creating, changing, and revoking keys record namespace activity
(`api_key.created`, `api_key.updated`, `api_key.revoked`) with the key's name
and level, never the token. Activity from a key request uses actor kind
`api_key`, the key's ID, and the key's name as its label.

### Console

The Secrets page lists API keys alongside the other secret kinds, with name,
level, masked preview, and last use. The create dialog asks for a name and one
of the three levels. The full token is shown once. The **API keys** section is
removed from Profile.

## Adding a route or collection

- Register the route with `newRoutes(se)` and an access declaration:
  `readAccess`, `writeAccess`, or `deleteAccess` with a namespace scope,
  `globalRead()`, `userOnly()`, or `publicAccess()`. Choose the level from what
  the route does and the lowest role its handler accepts.
- Add `.logs("<action>")` when the route records namespace activity.
- In the handler, check access with `canAccess(e.App, e.Auth, ns, field)` and
  record users with `principalUserID(e.Auth)`, never `e.Auth.Id`.
- Document a route that accepts keys in the API reference with its
  `x-access-level`.
- Add a new collection to `collectionPolicies` or `keyClosedCollections`.

`access_test.go` fails when a route is registered without a declaration, a
collection is in neither list, a key below a route's level isn't refused, or
the API reference and the declarations disagree.

## Status

All three phases are implemented: the registry and principals, the coverage
tests, and namespace keys on the Secrets page.

## Out of scope

- Per-resource permissions. Access is one of three levels.
- Custom namespace roles.
- Restricting a key to specific services or volumes.
- Key expiry.
- Operator and superadmin access, which stays as it is.
