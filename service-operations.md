# Service operations

Status: implemented. PocketBase is the first adapter.
The [original plan](service-operations-plan.md) records the design discussion.
The implemented PostgreSQL-first table extension is specified in
[Read-only Actions tables](service-operation-tables-plan.md).

## Runtime contract

A runtime's `rpc` field is an optional absolute executable path, for example
`/usr/local/libexec/angelbase-svc-rpc`. Empty means no management capability. The
backend validates the path, includes nonempty values in the template definition
hash, and snapshots the path onto each newly queued runtime version. Existing
versions retain an empty path and need a new runtime build/deployment to opt in.
Bases have no RPC of their own.

All four commands run as **UID 1000 inside the selected jail**, including describe,
inspect and read. Actions and Shell may target a starting cell of the current release so setup can
run before an application opens its port. Running cells take precedence; stopped
and superseded cells are excluded. This does not mark the application ready or
bypass its normal port health check. The runner resolves UID 1000 from the jailed passwd database,
uses that account with jexec, and refuses missing/invalid accounts. There is no
root fallback. The Lua library independently refuses any effective UID other
than 1000. Service environment loading happens only after dropping privileges;
service variables never reach host-root commands.

Each child runtime owns its interpreted Lua executable and descriptor. Shared
support is installed by `base-15-1-r9` for standalone operations, tables and
contextual actions. Every runtime in the local catalog now uses this base:

```text
/usr/local/bin/lua54
/usr/local/share/angelbase/lua/
  angelbase/rpc.lua
  angelbase/process.lua
  vendor/dkjson.lua
```

The shared r9 base includes `password_random` validation and
FreeBSD packages `lua54` and `lua54-posix`. dkjson
2.11 is vendored with its license and source checksum. The process helper uses
POSIX fork/exec with an argument array and a stdin pipe; it never evaluates a
shell command constructed from operation values. Child application output is
suppressed; handlers emit controlled JSON progress/errors. The base retains table support and uses the `hidden` visibility flag. It includes strict
duplicate-key validation, contextual table bindings and bounded
`process.capture(argv, stdin, max_bytes)` (256 KiB maximum). The runner bounds
execution time and discards arbitrary stderr. No Python or Go
runtime/toolchain is installed in application templates for this feature.

Runtime executable example:

```lua
#!/usr/local/bin/lua54
package.path = '/usr/local/share/angelbase/lua/?.lua;' .. package.path
local rpc = require('angelbase.rpc')
rpc.main({
    descriptor = '/usr/local/share/myapp/descriptor.json',
    invoke = {
        ['example.action'] = function(values)
            rpc.progress('Performing operation')
            -- Application-specific implementation. Inputs are data, never shell source.
            return rpc.success('Operation completed')
        end
    }
})
```

## Protocol and form data

The CLI has four fixed subcommands:

| Command | Purpose | Input/output |
| --- | --- | --- |
| `describe` | Keyed operation/field definitions | No input; one descriptor JSON object |
| `inspect` | Application readiness and operation availability | No input; one JSON object |
| `read` | Prefill operation values or fetch a read-only table page | One JSON request on stdin; one response |
| `invoke` | Execute a named operation | One JSON request on stdin; JSONL progress plus one final result/error |

All non-describe responses that declare a protocol use version 1. Mutations only
happen through invoke. RPC requests and credentials arrive on stdin. The PocketBase native CLI is an
explicit child-process exception: its create command requires positional email
and password arguments, passed as literal argv without shell interpolation. The
runner validates single-document JSON and duplicate keys before interpreting
output; the backend validates invocation values against the descriptor and the
runner repeats validation. Unknown fields and unsupported field types fail.

The eleven field types are text, textarea, password, password_random, email, url,
integer, number, boolean, select, and multiselect. Descriptor keys are stable identifiers.
`field_order` and `operation_order` optionally specify UI order; otherwise keys
sort deterministically. Fields can have labels, descriptions, required/default,
length/range bounds, `placeholder` hints and keyed select choices. Non-secret defaults
prefill the form and replace omitted or empty-string UI submissions; explicit
false, zero and null values are preserved. Runtime handlers must also apply any
fallbacks they support for direct CLI callers. Password defaults are forbidden for both password types.

`password_random` is a regular editable password field with Generate, Show/Hide,
and Copy controls. Its required `password_charset` string is the alphabet used
for generation, not a restriction on passwords entered by hand. The alphabet must
contain 2–256 distinct valid Unicode characters and no NUL. Duplicate characters
are deduplicated before sampling. PocketBase uses lowercase and uppercase ASCII
letters, digits, and symbols.

Generation uses browser `crypto.getRandomValues` with rejection sampling to avoid
modulo bias. `random_length` sets the exact generated length (an integer from 1 to 1024),
and must fit `min_length`/`max_length`. If omitted, generation defaults to 20
characters adjusted to those bounds. It does not restrict manually typed passwords. No Math.random fallback
is used. Values are not automatically generated or persisted in browser storage.
Users should copy/save them before invoking an action: password inputs are cleared
after execution. Neither password type can be hydrated by read, given a descriptor
default, or retained in activity/execution metadata.

Example operation descriptor:

```json
{
  "protocol": 1,
  "operations": {
    "superuser.create": {
      "title": "Create administrator",
      "post_install": true,
      "fields": {
        "email": {"type": "email", "label": "Email", "required": true},
        "password": {"type": "password_random", "random_length": 20, "password_charset": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*()-_=+[]{}:,.?", "label": "Password", "required": true, "min_length": 12}
      },
      "field_order": ["email", "password"],
      "submit_label": "Create administrator"
    }
  }
}
```

`read: true` opts a form into current-value fetching. Read returns `values` keyed
by field name and optional `fields.<password-key>.is_set`. Password values are
forbidden. Returned values override defaults; missing keys retain defaults and
explicit null means empty for an optional field. The UI waits for reads, exposes
retry on failure and does not refresh over dirty input. Optional blank passwords
are omitted, leaving application-specific preservation behavior to the handler.
Every returned value is validated against its field schema. Omit unset required
fields rather than returning empty strings or null; a fresh form can return
`{"protocol":1,"values":{}}` even when its submitted form has required inputs.
Keep `values` an object, including when empty. Read omission does not relax the
required-field checks on invocation.

`{url}` in a `text`, `textarea` or `url` field default/read value resolves in the
console to the service's full platform-generated public HTTPS origin, without a
trailing slash. For example, `{"type":"url","label":"Site address","default":"{url}"}`
prefills `https://wordpress.personal.apps.example`. `{url}/setup` also works.
The resolver reuses the public hostname calculation used by message-operation
links. A saved read value takes precedence over its default, and user edits are
preserved if public-address metadata arrives later. Unknown tokens are not
evaluated. Passwords, service selections and bound row identities remain literal.

Only defaults and read values permit URL templates; submitted URL values must be
real URLs and still pass ordinary field/application validation. The console
resolves defaults again when applying an empty-input fallback before submission.
An unavailable public address leaves a blank input with a manual-entry message,
never a literal token. This changes neither environment records nor activity
details: prefill remains read-only and invokes retain existing accepted events.

Deploy the updated backend, rebuild/restart the runner (descriptor/read template
validation), and deploy the frontend before applying a runtime that uses these
templates. No protobuf or shared base SDK change is required.
The PocketBase create operation requires a password and intentionally
does not read/select existing administrator identities.

## Discovery and deployed version consistency

Discovery runs describe in a starting or running cell of the current release,
not during template build.
This avoids a second mutable schema store. No form is shown until a matching
cell exists. The backend selects the service's current release and its pinned
runtime version/path, obtains a validated descriptor and canonical digest, and
passes both runtime-version identity and descriptor digest through dedicated
runner messages. The runner checks its current snapshot, executable path and
cell generation, then describes the installed executable again before read or
invoke. Stale schemas/generations fail instead of executing another operation.
Describe/inspect/read failures return a fixed explanation and an allowlisted
`data.code` such as `invalid_descriptor`, `stale_cell`, `cell_unavailable`,
`missing_service_account` or `rpc_timeout`. Unrecognized codes become `rpc_failed`;
raw runner/application messages and transport errors are never exposed. These
read-only diagnostics do not create activity events.

The control transport uses dedicated typed protobuf messages, including typed
values, descriptors, availability and events. It is not a generic JSON or shell
execution tunnel. JSON is used at the executable boundary and public HTTP API.
Describe-at-build and offline UI discovery remain potential future work, not
requirements of this implementation.

## UI and execution

The service tab is **Actions**, at `/actions`; old `/manage` links redirect there.
It lists every operation, including post-install actions, without recent execution
history. Each form still shows its own progress, errors, and final result.

`post_install: true` additionally selects an action for a full-page setup phase
after service creation. It never removes an action from Actions after success.
Omitted flags are false. The setup page and Actions share the same form renderer,
validation and execution APIs. No action runs automatically.

The page uses the normal console shell, typography, cards, buttons, and status
colors. Both the deployment wait and action-form stages use the heading
"Configuring application"; the final stage keeps its completion heading. A horizontal connected timeline gives **every flagged operation its own numbered
step**, with Deploy and Ready as bookends. For example: **1 Deploy → 2 Create
administrator → 3 Configure email → 4 Ready**. The total is the number of flagged
operations plus two; no generic Set up step groups several forms. Until the
deployed descriptor arrives, the timeline shows Deploy and an unnumbered
"Loading setup steps…" placeholder instead of inventing a numbered Ready step.
The real operation titles and final Ready step replace it once discovered.

1. Deploy waits for a starting or running cell and a ready RPC inspection. Errors
   remain visible with a retry button; there is no simulated deployment progress.
2. Each flagged action is a separate step, labeled with its operation title and
   presented one at a time in descriptor order. A confirmed successful run marks
   the action complete and automatically advances to the next action, or Ready
   after the last action. Failed or unknown results stay on the current form.
   The action's submit button sits beside Skip for now in the navigation footer,
   linked to the form so normal browser validation and Enter submission still apply.
   Users can explicitly Skip for now; Next/Finish remains available when revisiting
   a completed action. Navigation between actions is disabled while a run is active.
   Completed actions are not executed again automatically when going Back. Skipped
   actions have a distinct indicator rather than a success checkmark. Short
   timelines fit the page; longer ones scroll horizontally on narrow screens.
3. The final Ready step summarizes completed and deferred actions and offers Go to service.
   Skipping does not imply an application mutation succeeded.

A per-service session-storage pending marker triggers the page only for a new
creation. It contains no inputs or passwords. I'll do this later exits the flow,
clears the marker and shows the normal service page. Normal visits do not reopen
setup. If a ready descriptor contains no flagged actions, the page goes directly
to Ready. Actions is always the recovery path when browser storage is unavailable
or the creation session is lost. Runtime-version/descriptor changes reset stale
setup state and clear the old form rather than submitting against another version.

The backend requires namespace write authority and approved accounts for invoke.
Application-state/read/history endpoints also require write authority. The runner
must advertise the service-RPC capability. First-release execution requires a
single-cell service and allows one active mutation per service. No operation is
broadcast to all replicas. A queued request never silently moves to another cell.

The API commits an internal execution record and accepted activity event together
before dispatch. Inputs live only in the short-lived dispatch goroutine and stdin
pipe; they are never saved in execution records. Repeated request keys return the
existing execution. Exclusive runner markers prevent dispatching the same request
twice on a cell. There is no automatic replay after an uncertain outcome.

Execution states: queued, running, succeeded, failed, unknown. Backend restart
marks interrupted queued/running records unknown. Disconnection or a missing/invalid
final process result also yields unknown, not invented success. The runner kills
the process group at timeout. A final success is withheld until process exit is
verified; an error event with nonzero exit is a normal application failure.

Limits: 256 KiB request/descriptor, 64 KiB event, 1 MiB retained progress, 30 seconds
for describe/inspect/read, 10 minutes for invoke. Progress may be dropped under
backpressure; final results are preserved. Execution output/history is retained
for seven days. Each submitted form polls its execution-status endpoint and shows
its own progress and result. There is no recent-operations list or history polling
in Actions. Navigating away does not cancel backend execution; automatic UI
reattachment after navigation is not implemented. There is no separate event
subscription endpoint yet.

## Message operations and setup links

Operations may declare `type: "message"` with a `link` object containing `label`
and a service-relative `path`. Omitted type retains form behavior; `form` is also
accepted. A message is visible in Actions and, with `post_install: true`, in the
post-install timeline. It has no fields or execution handler. Hidden/read/
destructive settings, form metadata and table references are rejected for messages.
See the concrete [Pocket ID descriptor](https://github.com/lemnicloud/runtimes/blob/master/catalog/pocketid/rootfs/usr/local/share/angelbase/pocketid/descriptor.json)
and [authoring instructions](https://github.com/lemnicloud/runtimes/blob/master/RPC.md#message-operations-and-application-setup-links).

The frontend uses the existing `serviceHost()` resolver and forces HTTPS on that
origin. It rejects absolute URLs, protocol-relative paths, backslashes, control
characters and encoded unsafe forms. Public address availability and RPC inspect
availability gate the link. Missing/private addresses get an explanation rather
than a placeholder URL. The link opens a new tab with noopener/noreferrer.

Post-install Continue acknowledges instructions locally, advances the step and
shows Acknowledged in the summary; it does not claim the external setup completed.
Opening the link alone does not advance. Skip for now remains available, and the
card remains in Actions afterward. Discovery/inspection, message viewing, link
navigation and acknowledgement create no operation run or mutation activity.
Backend and runner reject invoke/read on messages, and Pocket ID defines neither
handler. Unauthorized or invalid invocation attempts retain existing API failure
logging semantics; normal message interaction never submits an invoke request.

Pocket ID uses a local HTTP probe before enabling its `/setup` message. Deploy
the updated backend/runner/frontend before publishing the new child descriptor,
then build/redeploy Pocket ID. There is no shared-base or database-schema change
for this feature. Typed message/link metadata uses new protobuf fields while
older form descriptors retain their canonical hashes.

## Backend routes and activity coverage

| Route | Classification |
| --- | --- |
| `GET /api/services/{id}/operations` | Read-only deployed descriptor |
| `POST /api/services/{id}/operations/inspect` | Read-only application inspection |
| `POST /api/services/{id}/operations/{operation}/read` | Read-only current values |
| `POST /api/services/{id}/operation-tables/{table}/read` | Read-only page/direct row resolution; no activity even on failure |
| `POST /api/services/{id}/operations/{operation}/invoke` | Activity-producing mutation request |
| `GET /api/services/{id}/operation-runs` | Read-only recent executions |
| `GET /api/services/{id}/operation-runs/{run}` | Read-only execution status |

Invoke is registered as `service.operation_requested`. The existing activity
writer records the actual actor, authorized namespace/service, operation key,
execution ID and runtime-version ID with result accepted. Acceptance and activity
commit together; activity failure prevents dispatch. Authorized rejection records
use sanitized failure semantics. Cross-namespace probes and all reads are excluded.
Accepted retries do not produce duplicate activity events.

Completion updates the execution record only; it does not rewrite accepted
activity or add runner completion events to the feed. Runtime scripts have no
activity credentials. Interactive-shell invocations are outside this API activity
path. Progress is currently stored in bounded execution records and rendered in
Actions; forwarding it to the general daemon/VictoriaLogs stream is deferred.
The runner discards arbitrary stderr and never logs submitted JSON. The backend
also removes literal submitted strings from retained messages, but this is defense
in depth: runtime authors must not intentionally expose inputs in output.

## PocketBase adapter

The catalog uses r9 and sets
`rpc: /usr/local/libexec/angelbase-svc-rpc`. The Lua executable exposes
`superuser.create` in Actions and the post-install page. It directly invokes the
bundled PocketBase `superuser create` command against `/srv/data/pb_data`. There
is no custom JavaScript bridge or additional application HTTP endpoint.

The command is create-only: existing emails fail without changing their password.
Management uses isolated hooks/migrations directories, leaving application hooks
out of this command process. All commands still execute as UID 1000.

Native PocketBase requires email and password as positional arguments. The RPC
request itself arrives on stdin, but the child CLI temporarily exposes these
values to permitted process inspection. This is an explicit exception to the
original plan's stdin-only child-credential preference. The handler uses safe
argv-based exec rather than a shell, suppresses child output, and keeps inputs
out of execution/activity records. Do not claim that native CLI credentials are
absent from process arguments.

`test_pocketbase_rpc.py` tests the exact Lua handler's argument construction and
success/failure mapping, plus the installed native CLI against temporary data
while a local PocketBase server is running. It verifies account creation,
duplicate rejection and successful authentication with the original password,
including quotes, shell metacharacters and a trailing newline. The native CLI
test skips if PocketBase is not installed. No Go/JSVM integration module is needed.
A real FreeBSD jail/package check remains part of rollout. WordPress is a future
adapter; no new WordPress runtime is included here.

## Deployment order

1. Deploy the backend first. Migration `1763460000_service_operations` adds
   `runtimes.rpc`, immutable runtime-version path snapshots and the internal
   execution collection. Existing services remain unaffected.
2. Deploy updated runners with the new typed protocol/capability. Runners without
   it refuse operations cleanly; do not enable the PocketBase RPC on them.
3. From runtimes, review and apply the new base only:

   ```sh
   python3 runtime.py plan catalog/base-15-1-r9
   python3 runtime.py apply catalog/base-15-1-r9 --write
   ```

4. Wait for r9 to build ready on the target pool, then review/apply PocketBase:

   ```sh
   python3 runtime.py plan catalog/pocketbase
   python3 runtime.py apply catalog/pocketbase --write
   ```

5. Wait for the new PocketBase template to become ready. Deploy the frontend and
   redeploy a PocketBase service onto that version; Actions will then work. The
   setup page appears for newly created services, not retroactively on every visit.
6. In a single-cell test service with a mounted data volume, verify creation,
   authentication, password update, retries and UID 1000. Existing releases using
   r1 keep their old templates until upgraded. Stay Current services follow their
   already-configured upgrade policy when new runtime versions become ready.

The runtime CLI uses the operator's email address and prompts for the password.
Credentials are not saved.

## Validation

- Backend API/protobuf tests cover JSON ambiguity, types/defaults, version/path
  pinning, authorization, accepted-request deduplication, safe activity, rollback
  when activity fails, read exclusions, redaction and progress backpressure.
- Runner tests cover event finalization, malformed/duplicate results and command
  allowlisting. Backend and runner cross-compile for FreeBSD amd64.
- Lua tests exercise descriptor/inspect behavior, UID rejection, special password
  characters and invalid requests. Local tests stub the POSIX UID lookup; they
  do not replace the required real-jail execution check.
- Native PocketBase integration tests create an account with a running server,
  reject a duplicate without changing its password, and authenticate afterward.
  A Lua adapter test verifies literal argument handling and generic failure output.
- Frontend tests verify that Actions includes all actions, post-install filters a
  subset and prefill preserves false/zero/null/default behavior. Tests also cover connected setup stages, waiting for deployment, masked generated
  passwords, allowed-character sampling and length bounds. Type checking and a production build validate integration; browser behavior is
  covered by the frontend tests.

Updating to `password_random` requires the new backend and runner binaries before
publishing the updated descriptor. Apply the base and wait for its new template
before applying PocketBase: the shared Lua validator and the descriptor changed.
No database migration beyond the existing service-operation migration is needed.

## Troubleshooting generated-password validation failures

Older Lua SDK snapshots predate `password_random`. If a newer PocketBase
runtime clones an older ready snapshot, its UI can describe that field while
the old Lua validator rejects it with "Check the submitted fields." This happens
before the PocketBase CLI is called. The original-library failure was reproduced
locally with valid generated-password inputs; the current library accepts them.

The PocketBase adapter now probes SDK support before invoke and returns
`rpc_sdk_outdated` with rebuild instructions instead of a generic field error.
Its child-runtime smoke test also exercises `password_random` validation and
fails the build if the cloned base cannot support the descriptor.

The catalog pins PocketBase to `base-15-1-r9`, which contains
the current Lua validator. Apply r9 and wait for its build to be ready before
applying PocketBase. The parent change queues a new child template; wait for that
build too, then redeploy the service. Existing child templates and releases are
immutable: changing a base alone does not update them. Older failed executions
keep their original messages; test with a new invocation after redeployment.

`random_length` is carried in the typed runner descriptor, so deploy the updated
backend, runner and frontend before publishing descriptors that use it.


## PostgreSQL administrator password

PostgreSQL uses r9 and exposes `admin.password` in post-install and Actions, titled
**Set admin password**, with description "Set or change the password for the
postgres administrator account." The only field is a required `password_random`
with `random_length: 20` and the lowercase/uppercase/digit/symbol alphabet used
by PocketBase. The administrator is always `postgres`; username customization
is removed. The action stays available on an initialized, reachable cluster.

A fresh service waits in its entrypoint without a listener. The first password
submission initializes a staged cluster with the fixed `postgres` role, publishes
it by rename, then waits for server readiness and local administrator access.
On subsequent invocations, psql's `\password postgres` changes the role password
without reinitializing or restarting the cluster. It encrypts the password before
sending the role change, keeping plaintext out of statement logs. Submitted
passwords use stdin; initial setup bridges to initdb through a private FIFO.
There is no plaintext credential file, credential argv or saved password env.

The private `/tmp/postgres` socket uses peer authentication for `postgres`, with
an identity map restricted to the service account (UID 1000). Startup prepends a
managed local rule/map to `pg_hba.conf` and `pg_ident.conf`, preserving existing
TCP and other local/identity rules. The same account already owns the database
files. New TCP connections still use SCRAM passwords. The shell defaults to
`PGHOST=/tmp/postgres`, `PGUSER=postgres`, `PGDATABASE=postgres`; no password is
needed for the service account's local connection or for password rotation.

Existing database contents and roles are preserved. An older cluster with only
a custom-named administrator needs a `postgres` role created by its administrator;
this runtime does not implicitly rename roles or replace data. Configuration
variables such as `PGDATA` and `PORT` stay independent of submitted credentials.
Skipping first setup leaves a fresh service waiting. Existing runtime versions
and already-open forms retain their old descriptor until redeployed/refreshed.

Apply/build the PostgreSQL runtime and redeploy the service to install the new
action and peer authentication rules. The table extension below requires the
updated backend, runner, frontend and r9 base. Native lifecycle tests cover first setup, repeated
password changes, old/new TCP credentials, passwordless peer socket access,
plaintext absence from SQL logs, and existing data/rule preservation on restart.
Lifecycle tests use the installed PostgreSQL major version. The opt-in table
suite uses PostgreSQL 18 and real Lua-posix in a disposable Linux container;
FreeBSD PostgreSQL 18 jail checks remain a rollout step.

## Read-only Actions tables and PostgreSQL users

`tables` is a top-level keyed descriptor collection, separate from input fields.
Each table declares title, `row_key: "id"`, ordered scalar `columns`, header
`actions` and `row_actions`. References name existing operation keys; row bindings
map operation field to column. Initial cell types are text, boolean, integer and
number. Passwords, hashes, HTML and arbitrary nested objects are forbidden.
The [table design](service-operation-tables-plan.md) contains the full contract.

Operations declaring `hidden: true` appear only as table controls. They cannot
be post-install or prefill forms in this version. `destructive: true` uses the
confirmation/dialog style and destructive submit button. Existing standalone
operations and descriptor hashes are preserved when the new metadata is absent.
The flag is named `hidden` in JSON, Lua and the typed runner transport. Changes
to its name require updating backend/runner/frontend and rebuilding the base and
PostgreSQL together; deployed snapshots retain their previous descriptor schema.

PostgreSQL retains **Set admin password** for postgres and adds **Database users**:
Create user in its header; Change password and Delete user in eligible row menus.
The table displays Username and Administrator only. Action dialogs use a wider,
flat form with one title, no header icon, a fixed-target summary and Cancel/submit
footer. Boolean inputs sit beside their labels. Row menus size to their labels,
use regular-weight text and show no option descriptions; protected actions remain disabled.
Create user includes Username, Password (`password_random`) and **Create matching
database**, a boolean enabled by default. The optional database matches the user
name and is owned by that user. Unchecking it creates only the LOGIN role, with
no superuser, createdb, createrole, replication or bypass-RLS privilege. Existing
users/databases are never adopted. Protected postgres rows use the standalone
admin action. User deletion refuses active sessions and ownership/dependency failures;
it never removes data, cascades, reassigns ownership or terminates sessions.
Deletion returns fixed, specific errors for owned databases (including matching
databases created with a user), dependent objects/grants, active sessions and
stale/protected targets. Database ownership must be transferred, or the database explicitly deleted,
before deleting its owner. These checks and DROP ROLE share the guarded transaction; arbitrary
PostgreSQL error text is discarded. An interrupted command reports an unknown
outcome rather than claiming deletion failed.

Read request (plus runtime_version and descriptor_hash at the HTTP boundary):

```json
{"protocol":1,"table":"users","query":{"limit":50}}
```

Pages default to 50 rows, maximum 100, with a bounded opaque `next_cursor`.
Direct lookup uses `query: {"row_key":"123"}` exclusively. Rows contain opaque
`id`, deterministic `revision`, scalar `values` and keyed action availability.
Inspection returns `tables` availability, allowing admin setup before the users
table is ready. Table errors do not block the standalone administrator form.

Table invokes submit typed `context` plus editable values only:

```json
{"protocol":1,"operation":"password.change","context":{"table":"users","action":"password.change","row_key":"123","row_revision":"revision"},"values":{"password":"..."}}
```

The backend, runner and Lua SDK re-resolve the row, verify the revision and
availability, then merge immutable bindings. Caller-supplied bound fields are
rejected. PostgreSQL locks and rechecks the role OID/name in the same connection
as role DDL. Context-free, stale or spoofed hidden requests fail. Accepted
retries return the original run even if the row was removed; a different context
with the same request key returns 409. Only an internal context hash is stored;
row contents and credentials never enter activity or execution metadata.

For user-only creation, role/password/LOGIN commit transactionally. With a matching
database, PostgreSQL requires CREATE DATABASE outside a transaction: create a
NOLOGIN role/password, create the database, then enable LOGIN. Database-creation
failure cleans up the new NOLOGIN role under identity checks. Unsafe cleanup or
a late LOGIN failure returns execution_unknown, preserving data for inspection.
No unlocked, name-based database deletion is attempted as compensation.

Deploy backend/migration and **rebuild and restart the runner** with
CAPABILITY_SERVICE_RPC_TABLES, then frontend. Apply/build r9 ready, apply/build
PostgreSQL, then redeploy. The child smoke test rejects an SDK without capture or
table support. Existing services keep their deployed runtime until redeployment.
MariaDB also uses these table operations with application-specific identity and
privilege handling, described below.

## PostgreSQL database list and lifecycle actions

PostgreSQL also exposes a read-only `databases` table displaying Database name and
Owner, after Database users. Its header action references hidden `database.create`;
its row action references hidden/destructive `database.delete`, binding the
immutable database name to the selected OID/revision. Neither operation appears
as a standalone form or post-install step. Existing table dialogs and refresh logic
render these without new frontend or transport changes.

Create database accepts a name and an existing owner role (default postgres).
It does not create a user, adopt a duplicate or overwrite a database. Delete
requires an explicit boolean data-loss acknowledgement, initially false, and
permanently removes only the selected database; the owner role remains. The
postgres maintenance database, built-in templates, custom template databases and
reserved pending-deletion names are protected. Active connections/prepared
transactions produce a fixed failure; there is no FORCE/session termination.

The adapter rechecks the database OID/name/revision under a catalog row lock and
transactionally moves it to a random `angelbase_drop_` name. Since DROP DATABASE
cannot run in that transaction, top-level DROP targets the reserved name. A new
database created under the original name is preserved. On failure, restoration
uses the same captured OID and expected reserved name. Conflicting replacements
or interrupted/unsafe restoration return execution_unknown and leave data for
inspection, rather than risking another database. Reserved-name creation is
rejected and unresolved staged databases have disabled delete actions.

The private socket and fixed administrator routing are supplied explicitly under
an isolated client environment. Only fixed status/SQLSTATE codes are captured;
arbitrary server errors, database names and SQL are not added to namespace events.
Reads and row resolution remain excluded; mutations reuse service.operation_requested.
The [runtime guide](https://github.com/lemnicloud/runtimes/blob/master/catalog/postgresql/README.md#database-management)
and native PostgreSQL 18 tests cover restoration, replacement races, active
connections, identifier quoting and deletion of an owned database before its user.

Apply/build PostgreSQL and redeploy to install the updated descriptor and helper.
No new base/backend/runner/frontend change is needed beyond existing table support.

## MariaDB administrator password

MariaDB now uses r9 and the same `admin.password` action, titled **Set admin
password**, with a single `password_random` field for the fixed `root` account.
It appears in post-install and remains available in Actions. The descriptor
uses the existing password field protocol and 20-character generation alphabet;
no new shared library, frontend field or base revision is needed.

A fresh entrypoint waits without a database listener. The first invocation
initializes a private staged data directory, starts a socket-only bootstrap
server, sets the root native-password hashes, stops that server cleanly, and
publishes the completed directory by rename. The main server then starts with
TCP enabled and a private `/tmp/mariadb/mariadb.sock` socket. The action reports
success only after local root access works. Skipping setup leaves it waiting.

For subsequent changes, UID 1000 authenticates locally through MariaDB 11.8's
`unix_socket` identity mapping and changes the password without the old password
or a server restart. The helper uses stdin and OpenSSL to derive the native
password verifier; only validated hashes enter SQL. All existing root host
accounts are updated together by an ALTER USER statement, and a root network
account is created if needed. Plaintext credentials never enter SQL or logs.
An intermediate binary digest uses a private FIFO, not a credential file or
`/dev/stdin`. Native AIO remains disabled and logs go to stderr.

At startup, a generated init file adds socket authentication to local root while
preserving its existing native-password hash. Empty-password legacy root host
accounts inherit that same hash to prevent passwordless network access. Other
non-empty root hashes are preserved until a password action is requested. Tables
and non-root accounts remain intact. Custom local root authentication plugins
need manual migration to the supported native-password/socket configuration.
The old required `MARIADB_ROOT_PASSWORD` is removed, and the shell no longer
creates a password-bearing defaults file. Client defaults select root and the
private socket; `MYSQL_UNIX_PORT` and `MYSQL_TCP_PORT` configure ordinary clients.

Runtime and backend descriptor tests validate the shipped manifest and schema.
An opt-in MariaDB 11.8 container test runs as UID 1000 and covers initial setup,
local and remote authentication, rotation without restart, old-password rejection,
legacy root-auth upgrades, plaintext absence from query logs and preservation
of existing data. The temporary container is removed after the test. Ordinary
tests do not start a container engine or download images. FreeBSD jail execution
remains a rollout check. Apply/build MariaDB and redeploy to install the change.

The runner imports shared descriptor types from the sibling backend Go module.
A descriptor/protobuf change may require a runner rebuild even when no files in
`runner/` changed and there is no separate runner Git commit. Deploy both binaries
from the same workspace revision. An older runner rejects newly introduced JSON
fields such as `random_length` or `placeholder` during describe; updating only the
backend or the runtime files cannot resolve that failure.


Minimal service jails can expose only `/dev/null`, `/dev/zero` and random devices.
The PostgreSQL initializer therefore uses a private mode-0600 FIFO for initdb's
password input, without relying on `/dev/stdin` or `/dev/fd`. It cleans up the FIFO
and writer on normal failure as well as success. A local regression rejects any
non-FIFO password source and exercises initdb failure before opening the pipe.
A non-secret phase marker enables fixed, allowlisted diagnostics; raw application
output and marker contents outside the phase allowlist are never returned.

Only r9 remains in the local catalog, and every child runtime uses it. Older
local base definitions were removed; remote base records and deployed snapshots
are retained by apply. Build r9 ready before rebuilding the child runtimes. The
action modal focus fix is frontend-only: closing explicitly blurs its focused
field and restores focus to the opener, falling back to the table if needed.

## MariaDB users and databases

MariaDB uses the existing base table/context contract with no backend, runner or
frontend additions. Its `users` table displays Username and exposes hidden
`user.create` in its header plus `password.change`/`user.delete` on eligible rows.
Its `databases` table displays Database name, with hidden `database.create` and
confirmed/destructive `database.delete`. The standalone/post-install
`admin.password` action remains available for root.

Host is fixed to MariaDB's `%` wildcard (equivalent to `*`), never an editable
input or visible column. The users table lists only wildcard-host accounts.
Create user offers a generated password and a **Create matching database** boolean
(default true). A matching database grants that account privileges only on its
literal name; wildcard characters in names are escaped for GRANT. Creating a
separate database optionally grants an existing wildcard-host username access.
Accounts receive no global privilege or GRANT OPTION. MariaDB has no database
owner field. Deleting users retains databases/data; deleting databases retains
accounts and MariaDB's native stored database grants.

Root, global administrators, system schemas and unsupported authentication
plugins are protected. Existing objects without adapter identity markers are
listed read-only. New user identities use a unique, privilege-free private
`ac_rpc_<random>` role; new schema identities use an `ac_rpc=<random>` comment.
Opaque row IDs and revisions come from these markers and public metadata, never
password hashes. Bound names are resolved by the SDK and markers/revisions are
checked again immediately before DDL. A dropped/recreated same-name unmarked
object cannot pass a stale context. Marker roles/comments must not be copied or
removed during normal management.

An advisory lock serializes adapter mutations. MariaDB DDL implicitly commits:
independent superuser DDL must not race Actions, because external clients do not
participate in that lock. New accounts stay locked until requested schema/grants
are ready. Failures before schema creation clean up only the proven new account
and marker. A later partial creation preserves data and returns execution_unknown
for inspection. No active sessions are terminated; live connections block deletes.
Password verifiers are computed locally through stdin with OpenSSL, and only
hashes enter SQL. Child output and native SQL errors remain suppressed; controlled
error codes distinguish stale rows, duplicates, missing accounts, active sessions
and uncertain outcomes.

Table reads/row resolution remain activity exclusions. Invocations use the
existing accepted `service.operation_requested` event with no row values,
credentials, hashes or SQL in activity details. Native MariaDB 11.8 tests execute
the actual Lua-posix adapter as UID 1000, including wildcard-host login, literal
grants, password changes, protected/stale rows, pagination, active sessions and
injected DDL failures. Linux integration does not replace the FreeBSD jail rollout
check. Apply/build only MariaDB and redeploy; existing table-capable services
need no platform or base update. See the
[MariaDB guide](https://github.com/lemnicloud/runtimes/blob/master/catalog/mariadb/README.md#users-and-databases).

## Service selector fields and WordPress

The service field accepts an optional runtime-name restriction for dropdown choices
and carries a scalar hostname:port. Dropdown choices come from the authorized
namespace and the same private network. The final dropdown option,
**Advanced - Use custom endpoint**, replaces the selector with a reversible text
input. Custom endpoints accept hostnames, IPv4 and bracketed IPv6 plus a port,
even without a private network. The runtime filter applies only to discovered
choices; submitted endpoints are syntax-checked rather than inventory-bound.
Selected endpoints remain visible outside the current choices page/search.
There are no persistent service bindings, cross-service RPCs or credential
retrieval/provisioning. The same selector is available in typed required
environment configuration, with endpoint validation on saves, branches and deploys.
See [the implementation contract](service-field-plan.md).

WordPress copies the full PHP/Apache package set and unchanged supervisor. Its
image contains pinned read-only core and configuration plus WP-CLI, with no
MariaDB server; the complete wp-content tree is a persistent volume. Users select
MariaDB and supply their own database credentials in a connection post-install
Action. Installation collects the public URL with the title and administrator
details. Site settings later reads/updates the URL without database credentials.
The adapter generates keys/salts once and persists private JSON on the content
volume; WordPress requires no setup environment variables. Its Lua RPC
runs as UID 1000 and provides connection, installation and dashboard setup steps,
prefilled site settings, a users table with hidden row operations, and a no-field
manual database.upgrade operation. Native FPM plugin/theme update behavior,
OPcache settings and deployment rollback stay unchanged. Only the app-local
schema-upgrade gate is added; no generic proxy maintenance/restore system is added.

These mutations use the existing accepted operation activity event with no input
values, usernames, emails, credentials, SQL or endpoint details. Service choice
GETs, lookups, inspection/prefill/table reads and dashboard messages/navigation are
activity exclusions. Required configuration changes use existing key-only events.

Deploy the updated backend, **rebuild/restart the runner** with service-field
metadata/capability support and deploy the frontend. Build r9 ready before the
WordPress child. Existing PHP and MariaDB definitions stay unchanged.
The implementation has not been synced or deployed. See the
[WordPress runtime guide](https://github.com/lemnicloud/runtimes/blob/master/catalog/wordpress/README.md) and
[design/verification record](wordpress-plan.md) for tests and FreeBSD rollout checks.
