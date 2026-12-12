# Read-only Actions tables: PostgreSQL first

Status: implemented across backend, runner, frontend and runtime assets. PostgreSQL 18 / Lua-posix integration checks pass in a disposable
Linux container. FreeBSD package/jail validation remains a rollout check.

## Intended experience

Actions shows the existing **Set admin password** form and a **Database users**
table. Every table cell is read-only. **Create user** appears in the table header.
Each eligible row offers **Change password** and **Delete user**. These actions
open the shared operation form in a dialog, with the target user shown as fixed
context. No separate create/change/delete forms appear elsewhere in Actions.

The existing `admin.password` operation remains standalone and post-install.
It manages the fixed `postgres` administrator. Table user management is available
after the database starts; it does not add extra post-install steps.

Start with PostgreSQL. Build the table contract generically so MariaDB can adopt
it later. Editable cells, bulk operations, grants editors, arbitrary SQL, and
nested tables are outside this first pass.

## Descriptor contract

Tables are a top-level keyed collection alongside `operations`, rather than an
input field type. Operation and table IDs remain object keys containing JSON
configuration, following the current descriptor convention.

Illustrative descriptor (existing `admin.password` omitted for brevity):

```json
{
  "protocol": 1,
  "operations": {
    "user.create": {
      "title": "Create user",
      "hidden": true,
      "fields": {
        "username": {"type": "text", "label": "Username", "required": true, "max_length": 63},
        "password": {
          "type": "password_random", "label": "Password", "required": true,
          "min_length": 8, "max_length": 1024, "random_length": 20,
          "password_charset": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*()-_=+[]{}:,.?"
        },
        "create_database": {"type":"boolean","label":"Create matching database","default":true}
      },
      "field_order": ["username", "password", "create_database"],
      "submit_label": "Create user"
    },
    "password.change": {
      "title": "Change password",
      "hidden": true,
      "fields": {
        "username": {"type": "text", "label": "Username", "required": true},
        "password": {
          "type": "password_random", "label": "New password", "required": true,
          "min_length": 8, "max_length": 1024, "random_length": 20,
          "password_charset": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*()-_=+[]{}:,.?"
        }
      },
      "field_order": ["username", "password"],
      "submit_label": "Save password"
    },
    "user.delete": {
      "title": "Delete user",
      "hidden": true,
      "destructive": true,
      "fields": {
        "username": {"type": "text", "label": "Username", "required": true}
      },
      "submit_label": "Delete user"
    }
  },
  "tables": {
    "users": {
      "title": "Database users",
      "row_key": "id",
      "columns": {
        "username": {"label": "Username", "type": "text"},
        "superuser": {"label": "Administrator", "type": "boolean"}
      },
      "column_order": ["username", "superuser"],
      "actions": {
        "user.create": {"label": "Create user"}
      },
      "row_actions": {
        "password.change": {"label": "Change password", "bind": {"username": "username"}},
        "user.delete": {"label": "Delete user", "bind": {"username": "username"}}
      }
    }
  },
  "table_order": ["users"]
}
```

Decisions:

- `hidden` defaults to false. True hides the operation from standalone Actions
  forms and requires a valid table invocation context at every execution boundary.
- `hidden` plus `post_install: true` or operation prefill `read: true` is invalid
  in this first version. Existing
  post-install operations remain a subset of the standalone Actions operations.
- Every hidden operation must be referenced by a declared table action or row
  action. Missing operation/column/binding references reject the descriptor.
- `bind` maps operation input name to row property. Bound inputs are immutable
  target context in the form, not editable controls. Password inputs cannot be bound.
- A row has a required opaque `id`, separate from visible columns. PostgreSQL uses
  the role OID encoded as a string, avoiding name-based retargeting after recreation.
  It also has a deterministic `revision` derived from its identity and relevant
  public role metadata, so a rename before submission can be detected.
- Initial column types: text, boolean, integer, number. No password, password hash,
  HTML, input controls, or arbitrary nested objects in table rows.
- `destructive` defaults to false and selects the existing destructive button style
  plus a confirmation presentation showing the exact target.
- Start with at most 16 tables per descriptor, 16 columns per table, 32 action
  references per table, 50 rows per page by default and 100 maximum. Retain the
  current 256 KiB RPC document bound, field size limits and duplicate-key rejection.

## Fetching and typed transport

Keep the four CLI verbs: describe, inspect, read, invoke. Extend read with an
explicit table target; operation prefill retains its existing operation target.
Reject requests containing both targets. Mutations still happen only via invoke.

Example CLI table read request:

```json
{"protocol":1,"table":"users","query":{"limit":50}}
```

Example response:

```json
{
  "protocol": 1,
  "rows": [
    {"id":"16384","revision":"opaque-row-revision","values":{"username":"app","superuser":false},
     "actions":{"password.change":{"available":true},"user.delete":{"available":true}}}
  ],
  "next_cursor": null
}
```

Use `POST /api/services/{service}/operation-tables/{table}/read` for bounded query
input, with runtime version and descriptor hash supplied and checked. It requires
namespace write access, following current Actions discovery. It returns no-store
responses and emits no activity event, including when it fails.

Add dedicated protobuf messages for table definitions, columns, references, rows,
queries, results and invocation contexts. Add a distinct TABLE_READ transport
method mapping to CLI read with a table target. Keep cell values scalar; do not
turn the generic operation value into an unrestricted recursive JSON container.
The table-capability flag lets the backend explain outdated runners before
dispatching table reads or contextual actions. An older runner rejecting a table
descriptor returns the existing sanitized rebuild/restart diagnostic. Preserve hashes for older descriptors by
omitting absent table metadata and false new flags in canonical JSON.

Extend inspect with table availability alongside operation availability. During
initial PostgreSQL setup, admin.password can be available while the users table
is not. A table fetch failure must not block that standalone setup form. Row-level
action availability and fixed reasons come from the table reader; invocation
rechecks them rather than trusting the displayed flags.

Use PostgreSQL keyset pagination ordered by role name plus OID. Cursors encode
only validated pagination position, have a strict size/type bound and carry no
credentials. They are not authorization tokens. No arbitrary client SQL, sort
expressions or column selection is accepted. Fetch one extra row to determine
whether another page exists. Table responses and unknown columns are validated
by both runner and backend before reaching the browser.

The Lua process helper currently suppresses stdout. Introduce a bounded capture
helper for trusted read-only commands, retaining stdin input, literal argv, UID
1000, deadlines and discarded arbitrary stderr. Table queries may return only
allowlisted catalog fields, never pg_authid passwords or arbitrary query output.

## Hidden execution and bindings

Reuse the current invocation endpoint and durable run/activity pipeline. Extend
its request with a typed context:

```json
{
  "context": {"table":"users","action":"password.change","row_key":"16384","row_revision":"opaque-row-revision"},
  "values": {"password":"..."}
}
```

Runtime version, descriptor hash and request key remain required as today.
The outer operation ID must match the context action. Table header actions omit
row_key; row actions require it. A hidden operation without context, with the
wrong table, wrong action placement, or an undeclared reference is rejected.
A context cannot bypass the existing approved-account, namespace, cell-count,
per-service mutation lock or idempotency rules.

Persist a hash of the validated context (no editable values or passwords) on the
internal run record for retry comparison. Add a nullable/default-empty context_hash
field in a migration. Reusing a request key for a different table/row context
returns 409; an identical accepted retry returns the original run without needing
that row to still exist. No context fingerprint is added to activity details.

Never trust a browser-supplied row object or bound username. The browser submits
only its row key/revision and editable values. The backend resolves the row through the
runtime's table reader and compares its revision; the runner repeats resolution
and revision validation immediately
before invocation. Direct row lookup uses the same reader with a mutually
exclusive `row_key` query, rather than searching the first paginated page.
The runtime receives the typed context and resolved target. Supplied values for
bound fields are rejected, not silently allowed to override target identity.

Each layer validates a merged view of editable values plus its freshly resolved
bindings. The wire/CLI `values` object still contains only editable values. The
Lua SDK resolves context itself before merging and validating required bound
inputs, then passes that merged view to the operation handler. Thus direct CLI
callers cannot disguise a client-supplied username as a trusted binding.

Before SQL mutation, PostgreSQL rechecks the role OID and expected name and the
operation's protection rules. Deleted, renamed or recreated targets fail with
`stale_row`; a newly created same-named role is not silently substituted. Race
handling, including catalog locking between the final check and role DDL, must
be verified with real PostgreSQL 18 tests before the implementation is accepted.
Do not rely on separate unlocked lookup and mutation connections. Idempotent retry recognition
still returns an already accepted run before resolving current application state.
A new request key reruns all target checks.

A backend cannot prove that an HTTP request originated from a particular button.
"Only executable in table" means enforceable declared context and target binding,
not browser-origin proof. An authorized API caller may execute the same valid
context. The Lua CLI rejects context-free hidden invokes too; the service
account's direct SQL authority remains unchanged.

## PostgreSQL behavior

The users table lists login roles from pg_roles, including postgres with protected
row actions. Display username and administrator status. Select
only the required public role metadata; never read or expose password verifiers.

- `user.create`: require username and password. Create a LOGIN role with no
  superuser, createdb, createrole, replication or bypass-RLS privilege. Reject
  duplicate names, postgres, reserved pg_ names, NUL/line breaks and identifiers
  longer than PostgreSQL's 63-byte limit. Do not upsert. The `create_database`
  boolean defaults true: create a same-named database owned by the new role. False
  creates only the user. An existing database is never adopted or overwritten.
- `password.change`: target an existing, eligible login role by OID and expected
  name. Accept only a new password; do not fetch or require its previous password.
- `user.delete`: require explicit confirmation for the selected user. Reject
  postgres, reserved roles, the executing/session role and roles with active
  sessions. Dependency failures remain failures with actionable fixed messages;
  do not drop owned objects, reassign ownership, cascade or terminate sessions.
- Protected rows show disabled actions with a reason. Runtime checks enforce the
  same protection regardless of displayed availability. The standalone
  admin.password action continues to handle postgres.

Use the existing private /tmp/postgres socket and peer identity mapping, always
as UID 1000. Role names remain data, using correct SQL identifier quoting and
psql meta-command quoting where relevant; never interpolate them into shell code.
Use psql password handling so plaintext passwords do not become logged SQL.
User-only creation, password assignment and enabling LOGIN share one transaction
and connection, rolling back together. With a matching database, create the role
as NOLOGIN and set its password transactionally, then CREATE DATABASE outside the
transaction (PostgreSQL requires this), and enable LOGIN under an OID/name guard.
A database-creation failure removes only the new, still-NOLOGIN role under a
catalog lock; a dependency or identity change makes cleanup fail safely with an
unknown outcome. If the database was created but enabling LOGIN fails, retain
both resources and report execution_unknown for inspection. Do not DROP DATABASE
by name after an unlocked identity check: another administrator could replace it.
This explicit partial-state outcome preserves data rather than claiming rollback.
Real PostgreSQL 18 tests verify the transaction, cleanup and catalog-lock behavior.

## Frontend

Render standalone operations excluding `hidden`, followed by ordered table
cards. PostgreSQL initially has its admin password card plus Database users.

Each table has loading, empty, unavailable and error states, Refresh and bounded
pagination. Create user lives in its header; row actions use a compact menu.
Render cell text with normal escaping and booleans with the current badge style.
On narrow screens, retain read-only row identity and a reachable action menu.

Reuse OperationForm through a dialog wrapper. It receives a validated invocation
context and fixed bound-field display. Preserve required fields, password
Generate/Show/Copy controls, progress/results, safe field errors and request-key
retry behavior. Disable duplicate submission and conflicting table actions while
that service has an active run. Do not add a recent-operations panel.

On confirmed success, close the dialog, show a concise result message and refresh
the owning table. Preserve query/page where possible; back up one page if deleting
the last row empties it. Failure keeps the form open. Unknown execution outcomes
remain visible and are not automatically retried. Secrets are cleared after the
terminal result or dialog disposal and never stored in table/query cache.
Background refresh never replaces dirty form input; row changes are caught by
invocation checks. Post-install retains the existing admin-password step.

## Activity and credential handling

All three mutations use the existing accepted service.operation_requested event,
committed with their durable run before dispatch. Keep metadata restricted to
operation key, execution ID and runtime version; do not add usernames, row data,
passwords, password hashes, table payloads or SQL to events. Runner completion
updates only the run, never the activity event.

Declare table reads and row-resolution reads explicitly excluded from activity.
Extend redaction tests to context/bound values as well as editable values: the
current flat submitted-string redaction must not accidentally persist resolved
usernames in execution messages. Table cells are returned only to authorized
read callers and are not copied into run records.

## Implementation order

1. Backend API model/protobuf: tables, flags, references, contexts, queries and
   scalar row types; descriptor validation, canonical hashes and roundtrip tests.
2. Backend/runner: capability negotiation, table reads, the internal context-hash
   migration, validated contextual
   invocations, server-side bindings and existing activity/idempotency integration.
3. Lua SDK: strict table-target reads and invocation contexts, bound-target
   validation and bounded read capture. Package these shared-library changes in
   a new base revision (base-15-1-r5), retaining existing deployed snapshots.
4. Frontend: table cards, pagination, contextual dialogs and standalone filtering;
   keep the existing post-install behavior and visual language.
5. PostgreSQL adapter: descriptor, catalog queries, protected-row rules and the
   three native operations. Point only PostgreSQL at the new base for this pass.
6. Complete native tests, docs and FreeBSD smoke/jail checks; roll out backend and
   rebuilt runner together, then frontend, then build r5 ready, build PostgreSQL
   ready and redeploy. Do not publish the descriptor to older binaries.

## Acceptance checks

- Existing PocketBase/MariaDB/standalone descriptors still validate, hash and render
  identically when they have no table metadata. Outdated runners fail clearly.
- Table definitions reject unknown references, invalid bindings, secrets as cells,
  duplicate row IDs, malformed scalars, oversized pages and invalid cursors.
- Actions renders no standalone user.create/password.change/user.delete forms.
  Header/row controls open the correct shared form with immutable context.
- Context-free and spoofed-context invokes fail in backend, runner and CLI. Bound
  field overrides, wrong table/action placement and protected targets fail too.
- Identical accepted retries return the same run even if the row was later removed;
  reusing that request key for a different context returns 409.
- A target beyond page one resolves correctly. Drop/recreate, rename, stale cell,
  runtime change and descriptor change cannot retarget an accepted operation.
- Native PostgreSQL tests cover quoted/Unicode identifiers, duplicates, missing
  roles, reserved roles, ownership dependencies and active sessions. New roles
  have only intended privileges. New credentials authenticate, old ones fail,
  existing data remains intact, user-only create failures roll back, matching-database
  failures clean up the staged role where safe, and late partial outcomes preserve data.
- SQL statement logs contain no plaintext passwords (psql may log encrypted
  verifiers). Execution/activity metadata contains no credentials, password hashes
  or bound identity values. Passwords never hydrate from row reads.
- Read-only requests produce zero activity events; accepted mutations produce
  exactly one with correct actor/namespace attribution and rollback/dedup checks.
- Pagination, refresh, dirty forms, errors, unknown outcomes, mobile layout and
  password clearing work; the admin-password post-install flow remains intact.

Implementation references: current guide [Service operations](service-operations.md),
[PostgreSQL role metadata](https://www.postgresql.org/docs/18/view-pg-roles.html),
[psql password and transaction options](https://www.postgresql.org/docs/18/app-psql.html),
[DROP ROLE dependency behavior](https://www.postgresql.org/docs/18/sql-droprole.html).


## Local validation and rollout

- Backend API tests cover legacy canonical JSON/hash compatibility, typed wire
  roundtrips, strict descriptors, bounded scalar rows and immutable bindings.
- Backend integration tests cover read-only activity exclusions, namespace
  isolation, context enforcement, stale rows, redaction of bound/editable values,
  accepted retry suppression and a capability upgrade diagnostic. Existing
  operation tests cover acceptance/activity rollback before dispatch.
- Runner tests cover typed table CLI reads, duplicate JSON, unknown/secret columns,
  direct-lookup identity and malformed/oversized queries; existing event/UID tests remain.
- Frontend tests cover standalone filtering, escaped table cells, read-only target
  rendering, excluded bound defaults and the database checkbox's default/false values.
- Direct Lua tests reject missing/spoofed contexts, stale revisions, duplicate keys
  (including escaped keys), mixed read targets and operation prefill on table actions.
- Native tests in `runtimes/tests/test_postgresql_tables.py` cover PostgreSQL 18
  catalogs and real Lua-posix capture. Opt in with the Docker image described in
  runtimes/README.md; the suite owns its disposable container/database.

Roll out backend/migration and a rebuilt/restarted table-capable runner first,
then frontend. Build base-15-1-r5 ready before applying/building PostgreSQL and
redeploying services. Older deployed snapshots retain their original SDK. r5 has since been removed from the local catalog; children now use base-15-1-r9. Verify the child SDK
smoke check and actual UID 1000 jail execution on FreeBSD before production use.
