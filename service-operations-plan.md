# Runtime-provided service operations

Status: design history. The current UI uses Actions and a full-page connected
Deploy → one step per flagged operation → Ready flow, replacing the original Manage/popup proposal.
`password_random` with a `password_charset` alphabet and `random_length` is supported; see the current
implementation guide for generation and secret-handling behavior.

The implementation is described in [service-operations.md](service-operations.md).
See [Service operations](service-operations.md) for the implemented behavior,
rollout order, tested scope and differences from this proposal.
The current PocketBase adapter uses native `superuser create`, keyed as
`superuser.create`, from a Lua executable under `/usr/local/libexec/`. The upsert
examples below remain historical design examples, not the shipped adapter.

## Purpose and agreed behavior

A runtime can provide application-specific management operations through
`/usr/local/bin/angelcloud-svc-rpc`. Examples include creating or updating a
PocketBase superuser and running a WordPress installation. angelbase renders
their inputs, authorizes execution, selects a cell, and presents results.

These operations are separate from environment variables. Environment variables
remain service configuration. Do not turn operation inputs into environment
variables or automatically redeploy a service when an operation is invoked.
Operations can change application data and perform workflows beyond configuration.

Agreed UI and descriptor rules:

- Every declared operation appears in the service's **Manage** tab.
- `post_install: true` additionally includes an operation in a popup after service
  creation. Omission defaults to false. There is no `available_in` property.
- Completing or dismissing that popup never removes operations from Manage.
- Operations are keyed objects, not arrays with redundant `id` properties.
  Fields are also keyed objects.
- The popup and Manage use the same forms, validation, execution and results UI.
- Application state and current values come from the RPC. The console does not
  contain PocketBase- or WordPress-specific business logic.
- Preserve a separate `read` command for prefilling existing application values.
  Descriptor placeholders are hints, not a data-fetching mechanism.

## Implementation language

The selected implementation is interpreted Lua 5.4 with the shared
`angelcloud.rpc` and `angelcloud.process` libraries installed in base r3 under
`/usr/local/share/angelcloud/lua`. FreeBSD packages supply Lua and POSIX bindings;
dkjson is vendored. No extra Python/Node/Go toolchain is installed in cells.
All commands must run as UID 1000. The runner fails closed if it cannot resolve
that account, and the library separately checks its effective UID.

The process helper uses argument arrays and stdin pipes rather than shell command
interpolation. Credentials never appear on argv. Go remains the backend/runner
language for authorization, timeouts, dispatch and activity.

The sections below preserve the original planning scope. Implemented discovery
uses a live, version-pinned describe command instead of build-time descriptor
publication, and execution progress is read by polling instead of a new stream
endpoint. WordPress and daemon-log forwarding remain deferred. See the operational
document for the current contract rather than treating every proposed item below
as shipped.

## CLI contract

The executable is short-lived and accepts one of four fixed subcommands:

| Command | Input on stdin | Output on stdout | Side effects |
| --- | --- | --- | --- |
| `describe` | None | One JSON descriptor | None; independent of live application state |
| `inspect` | None | One JSON application/availability response | None |
| `read` | Operation key | One JSON current-values response | None |
| `invoke` | Operation key, execution/request ID and values | Newline-delimited JSON execution events | Application-specific mutations |

The protocol version is 1. Command selection is in argv; operation values and
secrets are exclusively on stdin. Read stdin to EOF, parse one bounded JSON
object, and reject trailing documents, duplicate keys and unknown input fields.
Stdout is protocol data; stderr is diagnostics. Neither channel may echo inputs
or secrets. Child command output must be captured and translated into safe
messages, not blindly forwarded as trusted protocol or logs.

Successful commands exit zero. Validation/application failures return a structured
error and exit nonzero. For invoke, exactly one final `result` or `error` event is
required. A success event followed by a nonzero exit, multiple final events,
malformed output or exit without a final event is a protocol failure. Losing the
process/runner after dispatch can leave the application outcome unknown.

### Descriptor

```json
{
  "protocol": 1,
  "operations": {
    "superuser.upsert": {
      "title": "Create or update administrator",
      "description": "Create an administrator or change its password.",
      "post_install": true,
      "read": false,
      "fields": {
        "email": {
          "type": "email",
          "label": "Email",
          "required": true
        },
        "password": {
          "type": "password",
          "label": "Password",
          "required": true,
          "min_length": 12
        }
      },
      "submit_label": "Save administrator"
    }
  }
}
```

`read` defaults to false. Setting it to true makes the console fetch values when
opening the form. It does not affect whether the operation appears in Manage.
Descriptor labels and messages are plain text, never arbitrary HTML or JavaScript.

Use an optional `field_order` array for presentation order; JSON object ordering
must not define a cross-language protocol guarantee. Validate that any such list
contains each declared field exactly once. Otherwise use a deterministic key order.
The same rule applies to an optional top-level `operation_order` list.

### Field vocabulary

| Type | JSON value | UI |
| --- | --- | --- |
| `text` | string | Single-line input |
| `textarea` | string | Multiline input |
| `password` | string | Masked input with reveal control |
| `email` | string | Email input |
| `url` | string | URL input |
| `integer` | integer | Whole-number input |
| `number` | finite number | Decimal input |
| `boolean` | boolean | Checkbox or switch |
| `select` | string | One choice |
| `multiselect` | array of unique strings | Multiple choices |

Shared properties: `label`, `description`, `required`, `default`.
String constraints: `min_length`, `max_length`; numeric constraints: `minimum`,
`maximum`. Select choices use an `options` object mapping value keys to labels.
Boolean false and numeric zero are values, not missing input. Required strings
must be nonempty; preserve meaningful whitespace rather than silently trimming
passwords or all text. Define email/URL validation consistently across layers.

Password fields cannot have descriptor defaults and cannot be returned by read.
Do not persist submitted passwords in browser storage or execution records. Omit
an optional password to preserve it; do not conflate omission, null and clearing.
Add explicit credential-clearing semantics only when an operation needs them.
`required_on_create` was discussed but is not required for the first release:
PocketBase upsert requires a password on every invocation. Resolve conditional
requirements with a concrete adapter before adding them to the shared schema.

Defer file uploads, nested/repeatable fields, dynamic options and custom widgets.
Both backend and runtime validate types, constraints and unknown keys; frontend
validation is for usability and is not authority.

### Inspect and availability

```json
{
  "protocol": 1,
  "status": "ready",
  "operations": {
    "superuser.upsert": {"available": true}
  }
}
```

Application status can be `starting`, `ready`, or `unavailable`. Unavailable
operations include a safe reason code and user-facing explanation. They stay
visible in Manage with execution disabled. An unavailable cell/runner is a
platform transport condition, distinct from an application's inspection result.

Do not use a permanent platform "setup complete" flag as application truth.
Inspect the actual application, including after volume restoration or external
administrative changes. WordPress can disable install when already installed;
PocketBase upsert remains available after the first account is created.

### Read and prefill

Request and response for an example WordPress operation:

```json
{"protocol": 1, "operation": "wordpress.settings"}
```

```json
{
  "protocol": 1,
  "values": {
    "site_url": "https://blog.example.com",
    "site_title": "My blog"
  },
  "fields": {
    "admin_password": {"is_set": true}
  }
}
```

The operation descriptor must declare all returned field keys. A returned value
wins over `default`; an absent key falls back to that default, and explicit null
means empty. Null is permitted only where the field permits an empty value.
Password fields remain blank; `is_set` can convey presence without exposing it.

Fetch on opening the form, show loading and retry states, and never silently
replace a failed read with an empty writable form. Do not overwrite dirty fields
with a refresh. Read again after successful invocation when the form supports it.
For new installations, adapters may return empty values/defaults without errors
when the application has not yet been installed. Other failures remain errors.

### Invoke and events

```json
{
  "protocol": 1,
  "operation": "superuser.upsert",
  "request_id": "execution-id-assigned-by-angelbase",
  "values": {
    "email": "owner@example.com",
    "password": "<submitted password>"
  }
}
```

Example newline-delimited output (one object per line):

```jsonl
{"type":"progress","message":"Saving administrator"}
{"type":"result","success":true,"message":"Administrator saved"}
```

Example final error:

```json
{
  "type": "error",
  "code": "validation_failed",
  "message": "Check the submitted values.",
  "fields": {"email": "Enter a valid email address."}
}
```

Version 1 results support a message and optional platform-resolved link target,
such as a relative application admin path. Do not render arbitrary links from
stdout without validation. Detailed structured tables/downloads can be added
later; they are not required for PocketBase upsert.

## Descriptor ownership and versioning

Keep the descriptor in the runtime catalog as a template file beside the
executable. `describe` reads that same descriptor, avoiding two editable copies.
Describe must work during template build with no application data, user secrets,
running application or network dependency.

At runtime template build, execute describe as the service account, validate it,
and publish an immutable descriptor/digest with the built runtime version. Add
dedicated typed build-report fields for this metadata. Failed descriptor
validation fails the runtime build instead of publishing an unusable UI.

The frontend uses the descriptor for the service's deployed runtime version,
not the current mutable runtime record. Backend and runner compare the version
and descriptor digest before executing. During rolling deployments with mixed
versions, select one matching cell and pin the execution to it. Reject stale
forms after a version change and ask the user to reopen them.

Before a first release exists, show the creation popup with a deployment-waiting
state. A candidate descriptor from a ready runtime can show upcoming steps, but
invocation waits for an actual running cell and its pinned descriptor.

Runtimes without this capability have no Manage operations. Bases do not need an
RPC executable. Preserve the existing runtime export/import round trip when
adding any runtime-version metadata or catalog representation.

## Service UI flow

1. Service creation succeeds and navigates to its service page.
2. If flagged operations are known, open the post-install popup. While the first
   deployment is pending, show a waiting state; bind the popup to this newly
   created service so later descriptor arrival can open it once.
3. Once a cell is available, inspect the application and render flagged operations
   with the same component used in Manage. Read values only for operations that
   support read.
4. The user explicitly invokes an operation. Post-install never means automatic
   execution. Disable duplicate submission and show operation progress.
5. Show the result, clear secret inputs and refresh relevant inspection/read data.
6. Dismissal or completion closes the popup. All operations remain in Manage.
   If no operation has the flag, do not show the popup. Do not repeatedly open it
   on ordinary service-page visits or make it block service availability.

Distinguish service running state from application setup readiness. A running
PocketBase service does not imply that an administrator account has been created.
The current UI intentionally omits recent execution history from Manage. Each
submitted form shows its own progress and result; accepted requests remain in
Activity. Backend execution records remain available independently of the form.

## Execution, authorization and runner transport

Expose dedicated backend routes, proposed as:

| Route | Purpose |
| --- | --- |
| `GET /api/services/{id}/operations` | Pinned descriptor and capability |
| `POST /api/services/{id}/operations/inspect` | Read-only application inspection |
| `POST /api/services/{id}/operations/{operation}/read` | Read-only prefill |
| `POST /api/services/{id}/operations/{operation}/invoke` | Accept execution |
| `GET /api/services/{id}/operation-runs/{run}` | Execution state/result |
| `GET /api/services/{id}/operation-runs/{run}/events` | Authorized progress subscription |

Require existing namespace write authority and approved-account rules for invoke,
and at least that authority for application-state/read data in the first release.
These forms can reveal administrative information; namespace read access alone
must not imply application administration. Validate authority before accepting
inputs or exposing existence/results. Derive namespace and actor from authorized
service records. Never trust actor, runner, executable path or namespace supplied
by the browser. Read-only names are contracts, not a sandbox against a malicious
operator-authored runtime.

Use the existing authenticated backend-to-runner connection with a new capability
and dedicated typed operation messages. The runner proto explicitly prohibits a
generic call RPC or JSON request bodies: model operation names, typed parameter
values, descriptor fields, progress, errors and results in protobuf. JSON exists
only at the in-jail executable boundary and public HTTP API, not as a generic
execution tunnel inside runner messages. Regenerate shared code for backend and
runner together.

Run a fixed template-provided executable, never caller-supplied command text.
Invoke it without a PTY as UID 1000/the runtime service account, with the service
workdir and properly isolated jail environment. Reuse the account/environment
handling in the runner; service variables must not reach host-root processes.
The root filesystem remains read-only. Adapters can use their application's
supported interfaces and writable mounted data, not alter runtime template files.

First release scope: one selected running cell per execution and one mutating
operation at a time per service. Do not broadcast a WordPress installation across
replicas. Require a single-cell service for the initial stateful adapters; broaden
this only after defining data ownership for replicas. Do not silently reroute an
already-dispatched execution when a cell is replaced.

Start with bounded limits (proposed defaults: 256 KiB descriptor/request, 64 KiB
per event, 1 MiB retained progress per run, 30-second read/inspect, 10-minute
invoke). Enforce bounded field counts/nesting and terminate the entire child
process group on timeout. Limits must be shared constants, not arbitrary UI
controls. Mark a timed-out mutation outcome unknown unless the adapter can
establish its result; timeout does not roll back external changes.

## Execution records, retries and secrets

Add an internal `service_operation_runs` collection: namespace, service, operation
key, descriptor digest, runtime version, selected cell/generation, actor, request
key, timestamps, execution state and sanitized final error/result. Allow reads only
through service-authorized routes. Public record writes are disabled.

States: `queued`, `running`, `succeeded`, `failed`, `unknown`. A browser idempotency
key maps repeated submission to one execution. Record and lock acceptance
transactionally; use the execution ID as the runner's deduplication key. Duplicate
run IDs must never start another process, including after reconnect. On recovery
without a provable execution outcome, mark unknown and do not redispatch.
This is at-most-once dispatch with uncertain outcomes, not a claim of exactly-once
application effects. Adapters should also be retry-safe where possible.

Do not persist raw inputs or use a general durable queue containing plaintext
passwords. For the first release, dispatch only to a connected eligible runner;
secrets travel through the authenticated transport and an stdin pipe. Backend
restart or disconnect can leave a recorded run unknown and require explicit user
resubmission. A future durable secret-bearing queue requires a separate encrypted
payload/expiry design. Never automatically replay an unknown mutation.

Propose seven-day bounded retention for sanitized execution results/progress;
activity keeps its existing retention. Losing execution details must not remove
the durable activity request. Subscriptions recheck authority on reconnect. Stop
showing data after membership revocation.

## Activity and logs

Reuse the existing backend activity registry, typed event writer and safe-detail
builders described in [namespace-activity.md](namespace-activity.md). Register
invoke as a mutation, and explicitly exclude descriptor/inspect/read/run-status
and event-subscription routes as read-only. POST alone does not imply mutation.

One accepted invocation creates `service.operation_requested` with result
`accepted`. Actor and namespace come from the authenticated request. Allowlist
service identity, operation key, execution ID and runtime-version ID only. Do not
store values, passwords, account emails, raw argv, arbitrary messages or output.
Commit execution acceptance and activity together before dispatch. If the event
cannot be recorded, do not execute. If dispatch fails after acceptance, update the
execution state; the activity remains an accurate record of an accepted request.
Record attributable pre-acceptance failures using sanitized failure semantics,
without duplicate events for retries of the same accepted execution.

Runner completion updates the dedicated execution record, never rewrites the
accepted activity event or creates a new runner-driven activity source. Do not
expand the existing activity project into a general completion-event system.
Runtime scripts receive no activity credentials and cannot supply their actor.
Manual invocation through an interactive shell remains outside managed activity.

Reuse the service logging delivery path for validated progress/diagnostics where
practical, tagging service, cell, operation key and execution ID. Separately
launched RPC processes do not automatically inherit workload daemon logging;
the runner must explicitly capture/forward output. Keep stdout machine-readable
for the JSON parser. Do not blindly forward child stdout/stderr, protocol inputs
or results into general service logs. Runtime authors must emit safe progress;
pattern redaction alone cannot guarantee that arbitrary diagnostics are safe.

Activity answers who requested what. Execution state answers what happened.
Logs explain progress. None of these imply external application mutations can be
rolled back with a PocketBase transaction.

## First adapters

### PocketBase

Implement `superuser.upsert`, marked post-install. Email/password are blank on
opening; do not auto-select an existing account or list administrator identities.
The operation remains available afterward for additional accounts/password changes.

Before choosing the adapter implementation, verify the installed PocketBase
version's supported superuser management mechanism against a running application
and its mounted database. Prove concurrency/locking behavior and UID permissions
with an integration test. Do not assume that an offline CLI database mutation is
safe alongside the running server. Capture/sanitize all child output.

### WordPress

Use `wordpress.install` as the second adapter, marked post-install, collecting
site URL/title and administrator credentials. Inspect detects an existing
installation and disables repeated installation with an explanation. Invoke uses
the supported WordPress CLI, with inputs kept off argv wherever credentials are
involved. Verify its exact input and configuration requirements before implementation.
A later `wordpress.settings` operation exercises read/prefill on installed sites.
WordPress is a new pilot runtime, not assumed to exist in the current catalog.

## Implementation sequence and acceptance checks

1. **Protocol and fixtures.** Finalize descriptor/event schemas, ordering,
   constraints, error codes, limits and examples. Add valid/invalid fixtures for
   all ten field types, missing/default/null behavior and stream finalization.
2. **Runtime capability and versioned descriptors.** Add template executable and
   descriptor discovery, validated build reports, immutable descriptor metadata,
   capability negotiation and matching catalog/export support. Prove old runners
   and runtimes without operations remain usable; unsupported runners fail cleanly.
3. **Runner execution.** Add dedicated typed messages and service-user execution,
   stdin transport, bounded parsing, timeout/process cleanup and deduplication.
   Test host-environment isolation, stale cell generations, disconnects, unknown
   outcomes and no duplicate mutation on reconnect.
4. **Backend API and activity.** Add hand-written migrations, execution records,
   authorization, service lock/idempotency, pinned selection and progress access.
   Add invoke to the activity registry and coverage tests; update the coverage doc
   in the same implementation change. Test cross-namespace denial, actor identity,
   transaction rollback when activity fails, input/output secrecy and read exclusions.
5. **PocketBase vertical slice.** Ship a tested superuser adapter and exercise
   first creation, existing-account update, invalid inputs, app-not-ready, concurrent
   operations and interrupted execution on a real FreeBSD cell with mounted data.
6. **Shared UI and post-install popup.** Build the form renderer, Manage tab,
   creation-only popup, prefill/loading/retry behavior and execution subscriptions.
   Test popup subset semantics, no hidden Manage actions after success, dirty-form
   preservation, secrets cleared after execution and runtime-version changes.
7. **WordPress/read pilot.** Prove install detection, safe install/retry behavior,
   current-value prefill and backend/runtime validation without special frontend
   application code.
8. **Rollout.** Deploy backend migration/capability support, then capable runners,
   then runtime templates/adapters and frontend exposure behind a feature flag.
   Enable only on ready versions with validated descriptors. Older services can
   continue without Manage until upgraded. Reverting UI exposure does not undo
   application changes or remove activity/execution history.

## Decisions to resolve before implementation

- Confirm first-release namespace writer authority versus an administrator-only
  policy for all operations; runtime descriptors must not grant extra authority.
- Confirm execution/result retention and proposed limits against expected installs.
- Verify app-specific management commands and data/locking behavior for each pilot.
- Confirm whether any first-release operation needs a destructive-action
  confirmation; do not add a general approvals framework without a concrete use.

The core protocol, keyed descriptors, Manage/post-install relationship and
separation from environment configuration are agreed. The items above are
implementation decisions and do not change those product requirements.
