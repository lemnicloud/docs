# Namespace activity

Status: implemented. Backend and console.

## Goal and scope

Replace the namespace's deployment-only Activity page with a history of mutating
API operations plus automatic runtime upgrades and scheduled actions initiated
by the backend. A reader should be able to answer who initiated a change, what
was requested, when, and whether the backend succeeded, accepted work, skipped
an occurrence, or rejected the operation.

API activity remains the baseline, with two explicit backend automation sources:
automatic runtime upgrades and scheduled actions. There are **no runner changes**,
protocol changes, runner events, or execution-completion tracking in this project.
Hourly charging, background DNS checks, operator CLI commands, and ordinary
reconciliation saves stay outside the feed. Instrument the named automation
decisions explicitly rather than logging every background record change.

Discard the current namespace Activity presentation. Do not backfill, translate,
or merge historical deployments into the new feed. The new collection starts
empty. Keep deployment records and the service-level Deployments tab: services
still need those for deployment progress and build logs.

Buffered request bodies are read before reserving the database writer. Service
record creates/updates and branch creation perform Git checks before the short
activity transaction. Commit rechecks namespace authority and rejects a service
or parent that changed during preflight, so stale requests cannot overwrite newer
state or use revoked access.

Manual DNS checks perform DNS I/O before the transaction. They check the cooldown
before lookup and claim it atomically at commit, so concurrent lookups cannot both
commit. Verification results, cooldown updates, and the activity event commit
together; stale verification methods/tokens/targets are ignored. Database work
inside the commit phase must use its transaction app handle.

Shell opens and service commands pick their cell before the transaction, and a
command also runs to completion there. Waking a sleeping On-demand service commits
on its own, as an edge wake does: the runner can only start a cell it can read, and
a wait of up to 20 seconds, or a command of up to 600, must not hold the writer.
Only the reply and the `service.shell` or `service.exec` event commit together. A
request that fails, including a wake that times out, records a failed event; the
wake itself expires as an unused edge wake does. External streams and
application RPC invocations retain their separate activity paths.

## Event semantics

One logical API operation or automation dispatch produces one event, not one
event per database row.
Creating a branch may create a service, volumes, variables, and a deployment, but
produces one `service.branch_created` event. Cascading deletes and internal saves
must not create duplicate events.

Use stable action identifiers and structured details. The console renders the
description; the backend does not store HTML or a complete serialized record.

| Result | Meaning |
| --- | --- |
| `succeeded` | The API completed its synchronous operation successfully. |
| `accepted` | The API committed or handed off a request for asynchronous work. This does not mean the work completed. |
| `failed` | The API returned an error for an attributable, authorized namespace operation, or the backend failed an in-scope automation dispatch. |
| `skipped` | A due schedule occurrence was explicitly skipped by the dispatcher. |
| `pending` / `unknown` | A streamed API write is in progress, or its outcome cannot be established; see recording rules below. |

Results describe the semantic operation, not just the HTTP status. A manual
scheduled run may return 202 with a run already marked failed or skipped; use
the result already known to the API. A webhook acknowledged but ignored produces
no activity event. A no-op settings save produces no event.

Deployment status reconciliation, including closing superseded manual and
environment-change deployments before the Stay Current eligibility check, is
ordinary housekeeping and emits no separate activity event.

There are no later runner-driven updates to an accepted event. For example,
“Requested snapshot of uploads” stays a request event. Deployment, snapshot, and
schedule pages remain responsible for showing their existing execution state.

## Coverage

Implement an explicit operation registry. Classify operations by behavior rather
than treating every POST as a mutation. Inventory the current route bindings in
`platform.go`, `volume_files.go`, `volume_uploads.go`, `volume_snapshots.go`,
`scheduled_job_routes.go`, `secrets.go`, `webhooks.go`, and `storage_activity.go`, plus public
PocketBase record mutation endpoints. Also inventory automatic dispatch decisions
in `runtime_updates.go` and `scheduled_jobs.go`. Make the inventory a reviewed checklist
before calling the feature complete.

| Area | Included operations | Safe details |
| --- | --- | --- |
| Namespaces | Shared namespace create/update; API changes to limits or balance by an authorized operator | Changed field names; allowlisted numeric limits and balances |
| Membership | Add/remove a member; change role | User ID/handle and old/new role |
| Services | Create/delete; public traffic profile selection (`edge_configs`, including Anubis); workflow, source, runtime, tier, scale, desired state, network, and mount changes; create branch | Changed field names, including `port` and `additional_ports`; old/new tier, cell count, On-demand setting, runtime, attachment IDs; no source contents or port-label contents |
| Application operations | Explicit service RPC invoke requests | Operation key, execution ID and runtime version; never inputs or output |
| Deployment requests | Manual deploy and environment release | Deployment ID; ref/commit when supplied and safe |
| Repository maintenance | Clear build cache; reset repository | Service identity, action only |
| Service commands | Run a command (`service.exec`); open an interactive shell (`service.shell`) | Command text (first 512 characters) and timeout for `service.exec`; service identity only for `service.shell`; never output or keystrokes |
| Environment | Add/update/remove variables | Keys and stage; never values, including variables not marked secret |
| Credentials | Create/rename/replace/delete Git or S3 credentials | Credential name/kind; changed field names |
| Domains and routes | Add/remove domain, change verification/redirect/certificate, request a DNS check; add/remove route | Hostname, route path/target and destination slot (`target_port`, 0–9), setting names; never verification tokens or certificate/private-key contents |
| Networks | Create/delete, membership changes through service API | Network identity and allowlisted settings |
| Volumes | Create/resize/attach/detach/delete; change S3/public access | Capacity, access mode, service and mount path |
| Pages | Create/delete; connect or disconnect a volume; change SPA and enabled | Page name, region and volume; SPA and enabled values |
| Snapshots | API create/delete/restore requests | Snapshot identity; restored volume identity; requested capacity |
| Scheduled jobs | Create/edit/pause/resume/delete; manual run request | Kind, target, schedule, retention, returned run ID |
| Automatic runtime upgrades | A backend attempt to queue a Stay Current deployment | System actor, service, deployed release, old/new runtime version, deployment ID |
| Automatic scheduled actions | Due dispatch accepted/failed/skipped; retention deletion requests actually queued | Schedule actor, occurrence/run ID, target, action kind, scheduled time; bounded retention counts/IDs |
| Webhook management | Create/edit/rotate/delete | Webhook ID/name/kind; never secret or secret-bearing URL |
| Incoming webhooks | A valid delivery that actually starts a deployment | Webhook actor, deployment ID, branch/commit; no raw payload |
| Credits | Redeem a code through the API | Credited amount and target namespace; never the code |
| Console files | Create/write/upload/rename/move/copy/delete/mkdir | Volume ID, normalized relative paths, operation and byte count when known; no file contents |
| S3 writes | Put/copy/delete; completed multipart upload; explicit multipart abort | Credential identity, volume ID, object key, byte/count summary; no signatures, bodies, presigned URLs, or authorization headers |

The existing record actions cover admin port changes. A denied port change or
volume rename uses the same sanitized failure handling as other record updates.
Account deletion is a PocketBase superuser operation outside namespace activity.

Multipart initiation and individual upload parts are transport steps, not separate
feed entries. Record the completed upload or explicit abort. For a bulk delete,
emit one summary with counts and a bounded sample of object keys rather than one
event per key. Apply the same aggregation to console chunked uploads.

Exclude list/read/stat/download operations, download-ticket creation, monitoring
dashboard URL issuance, authentication, platform model, runtime, and info reads,
and service probes.
MCP transport messages and command discovery do not produce activity events. A
command sent through MCP uses the existing API route, which records its usual
activity event once with the namespace API key as the actor.
Saved editor source range reads and regex searches are read-only. A saved
source replacement emits `service.source_replaced` with the service identity
and outcome. The replacement and its success event commit together. Identical
replacements emit no event. Source text, search patterns and revision tokens
stay out of activity details.
OAuth client registration and protocol requests, including consent, token exchange,
refresh, and revocation, are account or issuer operations outside namespace activity.
Managed service RPC invocation is registered as `service.operation_requested`;
its run and accepted event commit together before dispatch. Describe, inspect,
read, execution-status and history routes are explicitly excluded, including
read-only POSTs. This explicitly includes operation-tables/{table}/read and
internal row-resolution reads during context validation, including failed reads.
Message-operation viewing, public setup-link navigation and local post-install
acknowledgement are also excluded: they do not invoke RPC or create runs. Invalid
API attempts to invoke a message are rejected under existing failure semantics.
The GET namespace latest-deployments summary is read-only and emits no activity.
The GET namespace service-options selector, selected-choice lookups and endpoint
eligibility checks are read-only exclusions. They neither create credentials nor
invoke a selected service. Service-field values/addresses stay out of activity
details; existing environment events retain keys/stage only. WordPress install,
settings, user actions and manual database.upgrade use the same accepted RPC
pipeline. WordPress status/prefill/table reads and dashboard navigation remain
read-only exclusions.
PostgreSQL and MariaDB user/database table actions use the existing
service.operation_requested acceptance pipeline. Database listing/row resolution
are read-only exclusions; database names, row values and SQL stay out of details.
Table actions reuse the accepted invocation event; table/row context and bound
values are excluded from activity details. Actions and Shell can target starting cells of the current
release before port readiness; this does not change activity classification.
PostgreSQL and MariaDB administrator password actions use the same accepted
invocation event and never record submitted credentials or password hashes. Completion only updates the execution record. See
[Service operations](service-operations.md) for the route inventory and tests.

Command output and interactive session contents are never recorded; a command's
text is, so commands must not carry credentials. Account profile
changes are not namespace mutations. Platform-wide runtime/edge configuration has
no single owning namespace and is out of scope.

Namespace deletion is a lifecycle boundary: remove its activity with the
namespace. There is no surviving global namespace-deletion audit trail in this
feature, and no attempt to insert an event referring to an already-deleted
namespace.

## Backend automation

### Runtime upgrades

Instrument the upgrade decision in `runtime_updates.go` where the backend creates
an automatic deployment. Emit `service.runtime_upgrade_requested` with result
`accepted` in the same transaction as the deployment. Record actor kind `system`,
actor ID `runtime_upgrader`, label “Automatic runtime upgrade”, and source
`runtime_upgrade`. Keep the previous and target runtime versions and the
resulting deployment ID as safe details.

An actual dispatch attempt that fails before acceptance may emit `failed` with a
sanitized code. Merely considering a service, waiting for capacity, finding no new
runtime, or observing an already-active deployment creates no event. Deduplicate
by service, deployed release, and target runtime version so repeated scans do not
create repeated attempts for the same persisted decision. A manual retry is a
separate API operation. Do not emit an eventual “upgrade completed” event from
release or cell reconciliation.

### Scheduled actions

Instrument `dispatchScheduledJob` in `scheduled_jobs.go`. Each durable automatic
run/occurrence produces one `scheduled_job.dispatched` event: `accepted` when
work is queued, `failed` when dispatch fails, or `skipped` when the dispatcher
records an actual skipped occurrence. The event and the durable occurrence must
commit together. Failure events use the same occurrence identity when the failed
attempt is recorded after rolling back action effects.

Use actor kind `schedule`, the job ID, and a captured schedule name, with source
`schedule`. Record the saved execution account (`run_as`) separately in details;
the schedule is the initiator and must not be presented as a person clicking Run
now. Continue the scheduler's existing approval and permission checks. A revoked
execution account can produce a failed occurrence event in the owning namespace;
it does not permit the action to execute.

Use the durable job ID and occurrence/run key as the unique operation identity,
not the scanner tick time. Restart recovery, retries, and missed-occurrence
coalescing must not duplicate the event. Normal waiting and polling passes create
no events. A manual Run now request is attributed to its authenticated user and
produces only its API event, not an additional automatic-dispatch event.

Record the dispatch, not both the generic schedule dispatch and the nested
snapshot creation. Store the handler kind, target, run ID, and queued output ID
in the one event. Existing schedule history remains responsible for completion.
Do not consume handler `Poll` results to generate activity completion events.

If snapshot retention actually queues deletions, record a separate aggregated
`scheduled_job.retention_requested` event with the schedule actor, bounded IDs,
and count. Write it transactionally with the new deletion requests, and suppress
repeated events for snapshots already queued for deletion. Empty scans, repeated
blocked cleanup, and retention checks do not produce activity entries.

## Storage

Create a new `activity_events` collection with ordinary timestamps and these
fields:

| Field | Meaning |
| --- | --- |
| `namespace` | Required namespace relation; cascade when the namespace is deleted |
| `request_id` | Backend-generated API correlation ID; empty for automatic actions |
| `source` | `api`, `webhook`, `s3`, `runtime_upgrade`, or `schedule` |
| `operation_key` | Backend-generated logical operation identity; stable across retries of an automatic occurrence |
| `action` | Registered action identifier |
| `actor_kind` | `user`, `operator`, `api_key`, `webhook`, `s3_key`, `system`, or `schedule` |
| `actor_id` | Text identifier; not a required relation to a record that may be deleted |
| `actor_label` | Safe display name/handle captured at request time |
| `resource_type` / `resource_id` / `resource_name` | Primary target, with name snapshot surviving target deletion |
| `result` | `succeeded`, `accepted`, `failed`, `skipped`, `pending`, or `unknown` |
| `http_method` / `route` / `http_status` | Optional API-only fields: method, route template, and status; empty for automation; no raw query string |
| `details` | Allowlisted JSON specific to the action, limited to 8 KiB |
| `error_code` | Optional stable, sanitized error code; no raw exception or response body |

Record receipt time in UTC with sufficient precision for stable ordering. Add a
monotonic internal sequence, unique and indexed with namespace, for cursor
pagination; do not rely on random record IDs to order same-timestamp events.
Index `(namespace, sequence)` and `(namespace, action, sequence)`. Make an event's
deduplication key unique within namespace, source, and operation key. API keys
identify a request and logical operation, not cross-request idempotency. Automatic
keys identify a durable occurrence or upgrade decision and survive backend restarts.

Events cannot be created, edited, or deleted through the public records API.
Initially expose them only through the dedicated read endpoint. Treat the feed as
append-only to namespace members, not as a tamper-proof compliance archive:
database operators and the retention task can remove data.

Keep events for 90 days and prune in bounded daily batches. Enforce the JSON size
limit and truncate long names/path samples consistently. Do not retain IP
addresses or user-agent strings in this first implementation.

## Recording and authorization

Add a backend activity helper with a typed per-request context and action-specific
detail builders. Derive namespace ownership from loaded, authorized resources,
never merely from a namespace ID in the request body. Capture target and actor
labels before deletion or credential replacement. Do not use a process-global
“current user” or unrestricted model hooks: concurrent requests and background
saves must not inherit another request's identity.

There are three recording paths:

1. **PocketBase record API.** Cover supported namespace-owned collections through
   request-scoped create/update/delete hooks. Capture allowed before/after changes
   and ensure the operation and its event commit in one transaction. Reuse the
   existing validation and permission rules.
2. **Custom API handlers.** Emit an explicit semantic event where the handler has
   validated ownership and knows what it accepted. Pass the request activity
   context explicitly into helpers and transactions. Mark the logical operation
   as handled so its nested record mutations do not emit duplicate events.
3. **Explicit backend automation.** Pass a typed system/schedule context into the
   runtime upgrade and scheduler decision transactions described above. Do not
   simulate an HTTP request or reuse a request's actor. Nested saves use the same
   operation key and do not generate additional events.

Verify hook ordering and transaction behavior against the pinned PocketBase
version before adopting a wrapper. Do not implement success logging as an
unconditional save after `e.Next()`: the mutation may already have committed or
the response may already have been written. The transactional path must insert
the event before commit and before sending success. If its event insert fails,
roll back the database mutation and return a server error.

For console file writes, external side effects cannot be made atomic with the
activity database. Reserve a small internal pending event after authorization and
before forwarding a write, without buffering or inspecting its body. Finalize it
from the API's own observed result, not from a new runner report. If the API
disconnects or crashes after forwarding, retain an `unknown` outcome rather than
inventing success or failure. Unfinished streamed-write events become `unknown` on backend
restart. Expose “Outcome unknown” clearly in Activity. A failure to finalize is
logged internally; do not claim that an externally completed write was rolled
back. This remains entirely backend work using current API behavior.

Failed operations enter the feed only after the backend can establish the
requester's authority in the owning namespace. Do not publish unauthenticated
requests, failed signatures, or denied cross-namespace probes to a tenant feed.
Retain existing operational/access logs for those requests. After a database
transaction rolls back, write the sanitized failure event separately; a failure
to write that event must not replace the original API error.

S3 attribution is to the credential, not a guessed individual using it. Attribute
incoming valid webhook calls to that webhook. Operator actions use the actual
operator identity and remain subject to the same namespace and detail rules.

Namespace API keys use actor kind `api_key`, the key's ID, and `API key <name>`
as the label. A key acts as itself, so its requests emit the same actions as
the console with the key as actor. Fields that record a user, such as
`deployments.created_by`, stay empty for a key request. A key request that
names a resource outside its namespace is rejected before activity is recorded
and logs nothing in either namespace. Read requests emit no activity.
Creating, changing, and revoking keys record `api_key.created`,
`api_key.updated`, and `api_key.revoked` with the key's name and level. The
one-time token and its digest never enter activity.

User API keys use the same actor kind and ID, with `API key <name> of <user>`
as the label, and are rejected the same way in a namespace they don't reach.
Creating, changing, and revoking a user key on the Profile page is an account
change and records no namespace activity.

Each custom route declares its activity action where it is registered, with
`logs(...)` on its access declaration in `access.go`. The activity middleware
reads the action from that registry, so a new route and its action are one
line.

The details builder must start from an allowlist, not serialize and redact a full
record. Explicitly test plaintext and sealed secrets, tokens, Git credential URLs,
certificate keys, redeem codes, file bodies, source code, and upload metadata for
accidental disclosure. Never log raw request/response bodies or headers.

## Read API and console

Add `GET /api/namespaces/{id}/activity` with current namespace reader authorization,
including the existing namespace-superadmin behavior. Unapproved accounts can
read to the extent their existing namespace membership permits. Recheck access
on every page request; old membership does not grant continued visibility.

Return newest first, default 50 and maximum 100 events, with an opaque cursor
based on the monotonic sequence. Bind cursors to namespace and active filters;
validate them rather than accepting arbitrary query expressions. Support action,
source, actor, resource type/ID, result, and time-range filters. Use a parameterized query
and a strict field allowlist. No arbitrary collection expansion is needed.

Replace `ActivityPage` in `frontend/src/pages/Namespace.tsx` and its deployment-only
query, failed-retry grouping, and deployment table. Keep the current Activity URL
and sidebar entry. Show When, Actor, Action, Resource, and Result, with a compact
detail view for safe changes. Use existing theme components and timezone display.
Show absolute time on hover and provide Load more. Newer refreshes must not reset
the cursor or duplicate rows already loaded.

Link to an existing service, volume, schedule, or deployment when possible. Use
the captured name as plain text if the resource has been deleted. API-accepted
requests should say “Requested”, not “Deployed”, “Restored”, or “Deleted” when the
external operation has only been queued. Do not poll execution state for events.

The initial empty state says that changes and automatic actions will appear here
as they happen. It must not imply that historical activity was imported. Do not add a
fallback query that silently brings the old deployment feed back.

## Implementation notes

The migration `1763400000_activity_events.go` creates the locked event collection
and a private SQLite sequence counter. The counter is transactional and never
resets during retention, so old cursors cannot collide with reused sequence
numbers. No deployment records are imported or removed.

`activity.go` owns the writer, read endpoint, cursor validation, startup recovery
of interrupted streamed requests, and bounded daily pruning. `activity_requests.go`
contains the explicit custom-route action registry and record-API collection
registry. A request middleware resolves authorized ownership, buffers ordinary
JSON responses, executes the handler and event insert in the same transaction,
and only sends success after commit. Record request hooks capture the primary
resource; they do not independently emit events for nested/background saves.
An operator's monthly allowance override is captured by `namespace.updated`.
The monthly grant itself is a background billing save.

Console file writes use the external-write path, preserving the original request
and response streams. Multipart parts and initiations are excluded;
completion/abort produce the event. Unexpected interruptions/server errors are
unknown rather than claimed rollbacks. Details over 8 KiB reduce to a truncation
marker so metadata size cannot invalidate an otherwise valid operation.
Direct S3 uses durable accepted admission as described below; the backend no
longer handles S3 object HTTP requests or records their completion.

Automatic upgrade events and durable scheduled occurrences are written at their
existing backend decision boundaries. Retention requests are grouped and deduped;
manual scheduled runs use their API actor and transaction. Eligibility checks,
waiting, completion polling, and unrelated background saves do not emit events.
Failed upgrade decisions are deduped separately from a later accepted dispatch.

The console replacement is `frontend/src/pages/Activity.tsx`. It supports action,
source, result, resource-type and actor filters; the API additionally supports
resource ID and RFC3339 time bounds. Resource links resolve against current
namespace resources and otherwise retain their captured names. The feed refreshes
and supports cursor-based Load more without mixing in historical deployments.

## Implementation order

Contributor requirements live in `backend/AGENTS.md`, with `backend/CLAUDE.md`
pointing to the same instructions. Keep them current when this design ships.
Every new or changed API or in-scope automation handler must classify its activity
behavior, update its registered action and safe detail builder when applicable,
and cover that choice in tests. The infrastructure now exists; new mutations
must include activity coverage in the same change.

1. Inventory route and record mutations; assign actions, detail schemas, outcomes,
   and explicit exclusions. Validate PocketBase transaction/hook integration with
   a focused rollback test.
2. Add the collection migration, ordering/indexes, typed request context, event
   writer, safe detail builders, read endpoint, and retention task. Register them
   in `backend/internal/platform/platform.go`.
3. Cover record API operations and custom control-plane handlers. Prove actor
   attribution, deletion snapshots, transaction rollback, and event deduplication
   before expanding coverage.
4. Cover console file and S3 mutations at the API boundary, including multipart
   aggregation, streamed request preservation, and interrupted-request outcomes.
   Do not add runner endpoints, fields, capabilities, or callbacks.
5. Instrument the runtime upgrade and scheduler decision paths, including failure
   and skipped occurrences, stable deduplication, and retention requests. Keep
   polling/reconciliation excluded.
6. Replace the namespace Activity UI; add frontend event types and paginated API
   queries. Do not remove the service deployment UI or deployment collections.
7. Update `collections.md`, `frontend.md`, and the user guide's console-tour page
   with the implemented behavior and retention. Deploy the backend before the
   console. The old console can continue querying deployments during rollout;
   the new console requires the new endpoint. No activity history migration runs.

Suggested new files: `backend/internal/platform/activity.go`,
`activity_routes.go`, `activity_test.go`, a migration under
`backend/internal/migrations/`, and frontend activity types/components as needed.
Instrument the existing operation owners rather than building a second mutation
API. No files under `runner/` or generated runner protocol files should change.

## Verification and acceptance

- Every inventoried mutation has a coverage test or an explicit reason for
  exclusion. Include both record API and custom route calls.
- Cross-namespace requests cannot read events or place events in another tenant.
  Revoke membership between cursor requests and verify access is lost.
- User, operator, webhook, and S3 credential attribution is correct under
  concurrent requests. Automation uses system/schedule actors and never inherits
  request identity. Unrelated background saves create no events.
- Database changes and success events commit or roll back together. A branch
  operation and an environment release each create one semantic event.
- Authorized failures are sanitized; unauthorized failures do not leak resource
  existence. Secret canaries never appear in stored events or read responses.
- Deleted targets and actors retain useful labels. Namespace deletion removes
  its events without leaving dangling required relations.
- Accepted deploys/snapshots do not claim execution completed. No runner outcome
  updates arrive. Read-only POSTs and no-op saves create no events.
- File and S3 writes retain streaming behavior. Multipart parts do not flood the
  feed. Interruptions remain unknown, and the event system cannot convert an
  already-applied external write into a claimed rollback.
- Automatic upgrades emit once per persisted decision. Scheduled dispatch emits
  once per durable occurrence, including failures and skips. Restarts, coalescing,
  manual Run now, nested snapshot creation, and repeated retention scans do not
  duplicate events. Completion polling creates no activity.
- Cursor paging stays stable across same-timestamp events, concurrent inserts,
  pruning, and filter changes. Payload bounds and 90-day retention are enforced.
- The Activity page starts empty after rollout; old deployment records stay
  available on service pages. Deleted resource links degrade to plain text.
- Run affected backend tests, the complete backend suite, and the frontend
  production build. Inspect the final diff to confirm there are no runner or
  protocol changes and no historical backfill.

## kproxy exclusions

The internal edge configuration watch, acknowledgement and ACME challenge lookup RPCs,
ACME HTTP challenge reads, background certificate issuance/renewal and encrypted asset
storage are control-plane operations outside the namespace activity feed. They
must not emit an event per snapshot, heartbeat or storage write. Existing user
certificate upload/reset endpoints retain their registered activity behavior;
certificate chains, keys and ACME account/challenge contents never enter events.

## Direct S3 admission

Direct S3 is served by kproxy and runners. The legacy backend S3 HTTP handler,
object relay and synchronous activity builder have been removed.
Runner authorization and operation readiness are part of storage execution, not
activity completion reporting. For the allowlisted logical mutations in
`storageActions`, kproxy durably journals accepted metadata with the local
collector before confirming execution. The collector posts
`POST /internal/storage/activity` using the protected edge credential. The backend
resolves namespace and credential/volume identity from live resources or retained
deleted-resource bindings, checks namespace agreement, and uses `writeActivity`.
Stable edge/request operation keys suppress replay duplicates. Namespace deletion
removes retained bindings; queued records for a deleted namespace are acknowledged
without recreating its activity.

These events have result `accepted`; no runner outcome stream or reconciliation
completion is added. Multipart initiation and part writes, reads, metadata lists,
policy synchronization/ACKs, lease refreshes and metrics remain excluded. The
allowlist stores only object key and accepted time, never body, headers, URLs,
signatures or secrets. Tests cover source authentication, attribution, namespace
isolation, redaction, deleted resources and duplicate delivery. The backend no
longer accepts S3 object bodies or emits S3 pending/completion events. Console file writes retain their separate streamed activity behavior.


The service traffic catalog GET is read-only and emits no activity. Public Traffic
selection uses the existing service record mutation and records the allowlisted
`edge_configs` field change atomically with that mutation. Operator profile
payloads, bouncer credentials, AppSec bodies, enforcement decisions, and edge
capability reports do not enter namespace activity.

## Google Drive backup connections and exports

`POST /api/namespaces/{id}/backup-connections/google-drive` creates temporary OAuth
state only and is a read-only authorization exclusion. Listing connections is
also read-only. The OAuth completion handler authorizes its one-use, user-bound
state and rechecks namespace writer approval at commit, then explicitly writes
`backup.connection_connected` with credential storage in the same transaction.
Its failures are recorded only after namespace authority is established. The
DELETE connection handler explicitly writes `backup.connection_disconnected` in
the deletion transaction; authorized failures use sanitized failure events. An
activity-write failure rolls back credential storage/deletion. These explicit actions are registered in
`activity_requests.go`; codes, state, verifier, tokens and operator credentials
never enter event details.

`volume.export` uses the existing scheduled-job creation/update/dispatch actions.
Safe job configuration contains a connection ID and retention count only. Export
completion, temporary snapshot cleanup, Drive upload/retention, and run-history
polling are asynchronous housekeeping and emit no additional activity events.

## GitHub App connections and push deploys

`POST /api/namespaces/{id}/github/connections` creates temporary OAuth state only
and is a read-only authorization exclusion, like the Drive start route. Listing
connections, repositories and refs is also read-only. The completion handler
authorizes its one-use, user-bound state, rechecks namespace writer approval at
commit, and explicitly writes `github.connection_connected` with credential
storage in the same transaction; failures are recorded only after namespace
authority is established. The DELETE connection handler explicitly writes
`github.connection_disconnected` in the deletion transaction. These explicit
actions are registered in `activity_requests.go`; codes, state, verifiers,
access/refresh tokens and App credentials never enter event details — the
connection event carries only the account login.

Service creates and updates record the GitHub source fields through the records
API safe-field list: `git_provider` and `auto_deploy` carry values, while
`git_installation`, `git_repo_id`, `git_repo` and `git_default_branch` are
recorded as changed field names only. A provider switch therefore always leaves
an activity trail, including when the clone URL string is unchanged.

A push or check-run re-run that starts a deployment writes
`deployment.requested` with source `github`, actor kind `webhook`, in the deploy
transaction; details carry only the deployment ID, commit and branch. Ignored,
superseded and rejected deliveries are recorded in the `github_deliveries`
table instead of namespace activity, including a push rate limited after it
matched a service (the installation limit counts only matching pushes).
Webhook signature failures emit no activity event, since no namespace
authority is established. Resolving whether a service's ref is a branch or a
tag only fills the backend-owned `git_resolved_ref` and emits no event.
