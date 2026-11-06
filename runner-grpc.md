# Backend–runner gRPC migration plan

Status: the runner reaches the backend over gRPC. `GET /internal/tls/ask` stays for Caddy.
Browser HTTP and the console WebSocket stay. This document is the design the code follows.

## 1. Objective and scope

Replace the runner's internal HTTP requests, long polls, and WebSocket callbacks
with authenticated gRPC communication. The backend remains the authority for
desired state and tenant permissions; runners reconcile host resources and
execute authorized operations. Runners initiate all network connections. No
public runner listener or inbound runner firewall rule is required.

This is a transport and coordination redesign, not an HTTP tunnel. Use explicit
protobuf messages and typed operations. Do not introduce a generic `Call(path,
body)` RPC, arbitrary command execution, JSON wrapped in protobuf bytes, simulated
HTTP request events, or WebSocket framing carried inside gRPC.

Keep the public browser APIs, browser shell WebSocket, filesystem safety rules,
deployment semantics, and ZFS resource ownership intact. Browser clients do not
need gRPC. Log ingestion and Prometheus scraping retain their existing dedicated
paths; they are not runner control-plane traffic.

## 2. Current implementation to migrate

| Current channel | Consumers / implementation | Replacement |
|---|---|---|
| `POST /internal/runners/register` | First-boot join-token registration | Unary `Enroll` |
| Runner collection password authentication | `runner/internal/agent/client.go` | Unary `Authenticate`, then bearer metadata |
| `GET /internal/watch?since=...` | Desired-state snapshot and revision | Persistent `Connect` stream |
| `POST /internal/heartbeat` | Liveness, applied revision, repository usage | `Heartbeat` control message |
| Cell/release/runtime-version/volume status POSTs | Backend assignment validation and reconciliation | Typed `StatusReport` messages and acknowledgments |
| `GET /internal/file-operations` | Pending file offers and capability freshness | Backend `FileOperation` message on `Connect` |
| File-operation WebSocket attachment | Upload/download and metadata framing | `Transfer` bidirectional RPC |
| `GET /internal/shells` | Waiting shell sessions | Backend `OpenShell` message on `Connect` |
| Runner shell WebSocket attachment | PTY input/output, resize, errors | `Shell` bidirectional RPC |

Primary code to inspect and change:

- `backend/api/watch.go`, `backend/api/volume_files.go`: existing domain contracts.
- `backend/internal/platform/platform.go`: route and lifecycle registration.
- `backend/internal/platform/runners.go`, `watch.go`, `volumes.go`: registration,
  snapshots, heartbeat and report application.
- `backend/internal/platform/volume_files.go`, `shell.go`: authorization, pending
  operations, stream bridging, cancellation and browser endpoints.
- `runner/internal/agent/client.go`, `agent.go`, `config.go`: transport,
  authentication, reconnects and reconciliation.
- `runner/internal/agent/volume_files.go`, `volume_file_fs.go`, `shell.go`:
  transfer/PTY orchestration and filesystem operations.
- Backend and runner Makefiles, rc scripts, and deployment playbooks; Caddy's
  control-plane ingress configuration.

## 3. Connection topology

```text
Browser HTTP / shell WebSocket
             |
             v
       Backend public API ---- tenant authorization
             |
       Runner session broker
             |
       Backend gRPC listener
             ^
             | TLS / HTTP/2; connections initiated by runner
             |
       Runner gRPC clients
         |             |
     control        interactive data
         |             |
   reconciliation   volume filesystem / PTYs
```

Use one long-lived bidirectional control RPC per runner. Use a separate gRPC
client connection for interactive data streams so bulk transfer backpressure
cannot consume the control connection's HTTP/2 flow-control window. Each file
transfer and shell is an independent RPC. This is one protocol with two traffic
classes, not one application-multiplexed byte stream.

The backend owns the gRPC server; an operation addressed to a runner travels
down that runner's established control stream. gRPC does not reverse the server
and client roles: the runner opens data RPCs when instructed.

Initially run one backend instance, matching the current deployment. The session
broker is process-local. Do not claim multi-backend support: splitting control
and data RPCs across backend instances requires sticky routing or a shared
session-routing layer and is a separate project.

## 4. Protocol and generated code

Create a versioned protobuf package, proposed as
`angelcloud.runner.v1`, under `backend/api/runner/v1/`. Keep the shared protocol
in the backend repository initially, matching the runner's existing adjacent
backend module dependency. Pin protobuf/gRPC generator versions, commit generated
Go files, provide a generation target, and make CI verify a clean regeneration.

Proposed RPCs:

| RPC | Shape | Purpose |
|---|---|---|
| `Enroll` | Unary | Exchange a one-use join token for runner credentials |
| `Authenticate` | Unary | Exchange runner credentials for a short-lived access token |
| `Connect` | Bidirectional stream | Session negotiation, snapshots, heartbeats, reports, operation dispatch and cancellation |
| `Transfer` | Bidirectional stream | Attach one authorized file upload/download |
| `Shell` | Bidirectional stream | Attach one authorized interactive shell |

Define `oneof` messages for each control direction. Include typed enums for
operation kinds, resource states, error reasons, and capabilities. Use explicit
resource IDs, timestamps, sizes, revisions, and limits. Reserve deleted field
numbers and names; never reuse enum values. Unset/unknown values must fail safely.
Use protobuf `bytes` for file data and genuinely opaque source/package payloads,
not entire serialized request objects. Runtime configuration fields that are
intentionally user-defined JSON may retain an explicit JSON representation.

Convert between protobuf and internal Go domain types at the boundary. Extract
business operations from HTTP handlers into context-aware functions shared by
the old and new transports during rollout. Preserve existing validation and
database transactions. No transport should invoke another transport's handlers.

## 5. Authentication and authorization

1. `Enroll` validates the existing one-use join token, architecture and runner
   name inside the existing transaction, assigns the pool/subnet, and returns
   credentials. Store credentials with the current restrictive file permissions.
2. `Authenticate` validates the runner credential and issues a bounded-lifetime
   runner token. Preserve the existing identity model initially; do not invent a
   separate runner identity database. Apply rate limits to both bootstrap RPCs.
3. Every non-bootstrap RPC requires TLS and bearer metadata. Validate the token
   type, runner collection, current record and runner eligibility. User tokens
   must never authenticate a runner RPC.
4. Bind runner identity to the authenticated context; never trust a payload's
   claimed runner ID. Validate resource ownership on every report and request.
5. Reauthenticate before token expiry. Bound each control session by its token's
   remaining validity and establish a replacement session after refresh. Revoke
   active sessions when the runner is disabled/deleted or its credentials rotate.
6. For browser-originated work, validate namespace role, verified-email policy,
   volume/service state and assignment both when dispatching and immediately
   before authorizing execution/transfer attachment. The runner independently
   checks assignment and allowed resource scope.

Existing single-use browser download tickets remain HTTP-side credentials. They
must not become runner credentials or be included in runner logs. Never log
tokens, environment secrets, source contents, file bytes or shell input/output.

## 6. Session lifecycle and reconnects

The first runner message is `Hello`: supported protocol versions, capabilities,
build version, process boot ID and last applied revision. The backend responds
with `Welcome`: negotiated version, a fresh session ID/generation, heartbeat
interval, operation limits and server instance identity. Reject incompatible
versions with an actionable error before dispatching work.

Maintain at most one current control session for a runner. A replacement fences
the previous generation. Reports, acknowledgments and data attachments from a
stale generation are rejected. Already committed filesystem work cannot be
undone by fencing; its completion may require outcome reconciliation.

On every new session send a full, transactionally consistent desired-state
snapshot, even when revisions appear equal. Do not carry an old `since` value
across a backend restore. Reject foreign, incomplete or invalid snapshots before
replacing the runner's current desired state. Keep the last valid state and
running cells during a connection outage.

Reconnect with exponential backoff and jitter, with a bounded maximum delay.
Reset backoff after a stable connection. Distinguish authentication rejection,
incompatible version, service shutdown and transient network failure. No silent
fallback to HTTP after a gRPC mutation might have executed.

The control receiver must remain responsive while builds/reconciliation run.
Use bounded queues and a separate reconciliation worker; coalesce desired state
to the newest complete snapshot, but never drop command acknowledgments or
mutation results silently. Serialize sends through one writer per stream.

## 7. Desired state and observed state

Carry all existing watch information: runner identity/pool, runtime builds,
releases and build environments, cells and resource limits, networks/DNS,
volumes, repositories, quotas, dataset drops and scoped platform configuration.
Create a field-by-field parity checklist before switching a runner.

Retain backend revision notification. On change, build the next complete
snapshot and send it; snapshots remain level-triggered desired state, not an
imperative replay log. Coalesce intermediate revisions for a slow consumer.
If snapshots exceed the configured gRPC message limit, send bounded snapshot
parts carrying a snapshot ID, revision and part count. Validate and assemble
the complete snapshot before applying anything; discard partial snapshots on
disconnect. Bound total assembly memory and part count.

Send heartbeat messages independently of reconciliation, initially at the
existing ten-second cadence. Report applied revision and existing usage fields.
Transport connectivity alone does not mean the runner has applied configuration.

Every status report has a report ID, session generation, resource ID and typed
payload. The backend validates assignment and acknowledges only after its
transaction succeeds. Preserve deduplication/idempotence for replayed reports,
including release completion, retired runtime cleanup and deleted volumes.
The runner retries unacknowledged reports within bounded storage; never mark a
report delivered merely because `Send` returned. Rebuild observed state from
local reality after restart where possible. Define terminal-report recovery
before removing the old status endpoints.

## 8. File operations and transfer flow

### 8.1 Metadata operations

For list/read/create/write/mkdir/rename/move/copy/delete:

1. Browser calls the existing public HTTP endpoint.
2. Backend authorizes and creates an operation with a request ID, runner/session,
   volume/namespace IDs, typed arguments, deadline and authenticated actor.
3. Session broker sends `FileOperation` to the assigned runner. No offer poll.
4. Runner verifies scope, capacity and cancellation, then returns `Accepted` or
   a typed rejection. Acceptance does not mean success.
5. Runner executes through the existing per-volume lock and filesystem layer.
6. Runner sends `Completed` with a typed result or domain error; backend answers
   the original browser request. If the browser disconnects, send cancellation.

Bound text reads/writes to the current 2 MiB limit and directory pages to the
current 200 entries. Preserve sorting, cursor behavior, revisions, collision
prompts and verified-email requirements. Long copy/delete operations stay
cancellable even while waiting for the volume lock.

### 8.2 Upload/download

The control command carries metadata only. Once authorized, runner opens a
`Transfer` RPC whose first message binds request ID, current session generation,
direction and a short-lived one-use attachment nonce. Backend verifies assignment
and current authorization, consumes the nonce, and acknowledges attachment before
either party transfers bytes. Reject replay, wrong direction and duplicate attach.

For uploads, backend forwards browser body chunks to the runner. For downloads,
runner sends metadata and chunks that backend writes to the HTTP response.
Use typed header/chunk/end/result messages, initially 32 KiB chunks. Validate
ordering, byte counts and final completion; premature EOF is failure. Preserve
streaming without a total application file-size cap, bounded buffers and no
control-plane temporary file copies. A failed gRPC send or client disconnect
cancels the opposite side and joins its forwarding goroutines.

Keep a sliding inactivity deadline, initially 90 seconds, separately from
transport keepalive. Progress messages may extend an operation lease during
scanning/copying; HTTP/2 pings alone must not keep stalled work alive forever.
Transfers can exceed five minutes while making progress. Public HTTP handler
deadlines and upload body behavior still need the existing explicit handling.

Preserve `openat`/`O_NOFOLLOW` traversal protections, symlink/special-file rules,
svc ownership, mode preservation, atomic file replacement, staging cleanup,
revision conflicts, quota errors and reconciliation lock coordination. Transport
replacement is not permission to weaken the filesystem layer.

## 9. Mutation delivery and unknown outcomes

gRPC does not supply exactly-once filesystem mutation semantics. Disable automatic
retry/hedging for mutations. Use an operation state machine:

`pending → accepted → executing → succeeded | failed | cancelled | unknown`

Cancellation is a request, not proof that a mutation was prevented. Once published,
a file change remains committed. If the connection fails after execution but
before the response arrives, report an unknown outcome and require refresh.

Maintain a bounded runner-side result journal for mutation request IDs, scoped to
runner, actor/resource and request fingerprint. Reusing an ID with different
arguments is rejected. Persist execution intent before side effects and terminal
results afterward. A crash between publication and journal completion remains
unknown; never blindly re-execute an incomplete journal entry. Offer a typed
operation-status query through the control stream. Set and document retention,
disk limits and recovery rules; journal storage must exclude file contents and
secrets. Only terminal known-safe results can be returned as deduplicated success.

Read-only requests may be retried with a fresh authorization check and deadline;
their answers may differ on a live filesystem. Do not transparently resume a
partially delivered download or upload in the first release.

## 10. Shell flow

Keep browser ticket issuance and browser WebSocket behavior. Once the browser is
attached, backend dispatches typed `OpenShell` with cell identity, generation,
workdir and configured shell. Runner checks that the cell is still running and
opens the authorized PTY as svc. It attaches a dedicated `Shell` RPC using the
same session-bound one-use nonce scheme as transfers.

Use `oneof` shell messages for stdin, stdout, resize, start error and exit status.
Validate resize bounds; do not use JSON resize messages internally. Preserve one
shell per service and the ten-minute user inactivity limit. Output and heartbeat
traffic must not reset user-input inactivity. Close the PTY and reap the process
when the browser, RPC, session or backend terminates. Return start failures through
the browser's existing error flow. Shell sessions do not replay after reconnect.

## 11. Limits, errors, lifecycle and observability

- Initially retain at most 16 pending/active file operations per runner and
  per-volume serialization. Bound control queues, stream count, message sizes,
  snapshot assembly, result journal and upload buffers explicitly.
- Map gRPC transport errors to public HTTP behavior: authentication/permission,
  conflict, unavailable, exhausted capacity, deadline and cancellation. Use typed
  domain error details to distinguish disk quota (HTTP 507), text limit (413),
  unsupported content (415), stale revision/collision (409), and busy/offline.
- Do not expose runner absolute paths or internal database errors to users.
- Bind RPC lifetimes to backend shutdown. Stop accepting work, announce draining,
  wait a bounded grace period, cancel active streams, force-stop remaining RPCs,
  and join workers before PocketBase closes database handles. Unbounded
  `GracefulStop` is unsuitable for long-lived streams.
- Record connection state, negotiated version, reconnect count, last heartbeat,
  desired/applied revision, queue depth, active streams, transfer bytes, operation
  latency/errors/cancellations and unknown outcomes. Keep IDs in structured logs;
  avoid unbounded per-request metric labels. Redact secrets and stream contents.

## 12. Listener, TLS and configuration

Add an explicit backend gRPC listen setting and runner `grpc_target`, CA trust and
TLS server-name settings. Use authenticated TLS with server certificate validation.
Do not ship `InsecureSkipVerify` or silently infer insecure transport from a URL.
Permit plaintext only for explicitly configured loopback development/test access.

For the current single-host topology, prefer a dedicated loopback gRPC listener
behind a dedicated Caddy runner-control hostname. Caddy must proxy native HTTP/2
gRPC to the listener, preserve trailers and support long-lived streams. TLS
terminates at Caddy; plaintext upstream is restricted to loopback. If direct
backend TLS is chosen instead, document certificate ownership and renewal.

Before deployment, resolve the actual hostname, DNS, certificate issuance,
firewall exposure, proxy stream timeouts, request limits and HTTP/2 settings.
Verify an actual streaming RPC through the deployed proxy; an HTTP health response
is insufficient. Match keepalive settings on clients, server and proxy to avoid
reconnect loops. Do not enable automatic mutating retries in proxy configuration.

Configuration changes must cover backend/runner rc scripts and playbooks, bootstrap
credentials, certificate trust and backups. A runner with `grpc_target` configured
must fail visibly on invalid TLS or incompatible protocol rather than downgrade.

## 13. Implementation sequence and acceptance gates

### Step 1 — Inventory and domain extraction

- Enumerate every runner HTTP call and WebSocket use, including report helpers
  outside `agent.go`. Record payload/response/error and ownership checks.
- Extract registration, heartbeat/report processing, snapshots, file dispatch and
  shell orchestration into transport-neutral functions accepting `context.Context`.
- Keep old handlers as thin adapters and run existing suites. This step must not
  change deployed behavior or alter browser routes.

Gate: existing tests pass and [runner-grpc-parity.md](runner-grpc-parity.md) covers every watch field and report.

### Step 2 — Protocol and test transport

- Add protobuf contracts, generated code, pinned generation tools and CI checks.
- Implement converters, typed errors, protocol negotiation and capabilities.
- Add in-memory gRPC tests with `bufconn`, then real TLS/HTTP/2 integration tests.

Gate: invalid versions, wrong identities and malformed messages fail safely;
generated code is reproducible and no generic HTTP/JSON tunnel exists.

### Step 3 — Backend session service

- Implement TLS listener lifecycle, bootstrap authentication and interceptors.
- Implement session broker, generation fencing, draining, bounded queues and
  heartbeat freshness. Add protocol/capability visibility for operators.
- Add full desired-state streaming and acknowledged report processing.

Gate: reconnect/restore sends a complete snapshot; stale sessions and foreign
reports cannot change records; shutdown joins workers before database close.

### Step 4 — Runner control client

- Add configuration, credential reuse, token refresh, reconnect/backoff and two
  connection classes. Keep explicit transport selection during rollout.
- Replace watch/heartbeat/report HTTP paths with typed stream messages.
- Keep reconciliation separate from stream I/O and recover unacknowledged reports.

Gate: builds and slow reconciliation do not block liveness; backend restarts and
network loss do not destroy running cells or apply partial snapshots.

### Step 5 — File metadata operations

- Replace offer polling with broker dispatch and typed completion/cancellation.
- Add per-operation state, mutation journal and safe unknown-outcome behavior.
- Retain filesystem execution and public HTTP contract.

Gate: all existing file semantics pass; permission revocation, concurrent browser
disconnect and mutation-response loss have deterministic documented outcomes.

### Step 6 — File transfer RPCs

- Implement single-use attachment binding and typed transfer messages.
- Replace internal `FileWire`/WebSocket bridging with bounded gRPC forwarding.
- Preserve cancellation, idle limits, quota mapping and final-result handling.

Gate: large/slow uploads and downloads use bounded memory, never spool on backend,
and do not delay heartbeats or desired-state delivery.

### Step 7 — Shell RPCs

- Dispatch sessions through `Connect`, implement typed PTY streaming and resize.
- Remove runner WebSocket attachment while retaining the browser WebSocket.

Gate: shell startup errors, idle expiry, resize, concurrent transfer and shutdown
all close/reap correctly without leaking credentials or terminal data.

### Step 8 — Deployment and canary

- Deploy a backend supporting both transports and the secured gRPC ingress first.
- Deploy a dual-capable runner with explicit selection; switch one canary runner
  to gRPC. Never run both command consumers simultaneously for one runner.
- Test enrollment separately from upgrading existing credentials.
- Exercise deploy/build/rollout, env changes, volume lifecycle, files, shells,
  concurrent traffic, backend restart and runner reconnect through real ingress.
- Observe a defined soak window, at least 24 hours, including a forced token
  refresh and restart. Compare error rates, memory, goroutine counts and latency
  to the HTTP baseline before switching the remaining fleet.

Gate: no missing reports, duplicate mutations, stalled liveness or stream leaks;
operators can identify every runner's active protocol and capabilities.

### Step 9 — Remove legacy runner transport

- Runner register, heartbeat, watch, status, file, and shell HTTP routes are removed.
  `GET /internal/tls/ask` stays for Caddy. Browser routes stay.
- Retire collection-based runner password login only when bootstrap and administrative
  usage is accounted for. gRPC `Authenticate` still checks that password.
- Remove obsolete framing/dependencies only when no remaining consumer needs them.
- Update architecture, installation, deployment, runner README, file-manager and
  shell documentation to describe implemented behavior rather than this proposal.

Gate: source search and integration tests find no production runner HTTP fallback;
every internal runner channel in the inventory uses gRPC.

## 14. Verification matrix

| Area | Required scenarios |
|---|---|
| Authentication | One-use enrollment, invalid credential/token, user token rejected, expiry/rotation/revocation, revoked live session |
| State | New session/full snapshot, partial snapshot disconnect, stale generation, backend restore/revision reset, large snapshot, malformed scope |
| Reports | Lost acknowledgment, duplicate terminal report, wrong runner, deleted resource, backend/runner restart |
| Files | Existing filesystem suite, revision conflicts, traversal/symlink races, locks versus resize/deletion, permission revocation |
| Mutations | Disconnect before acceptance/during execution/after commit, cancellation race, journal replay/fingerprint mismatch, crash recovery |
| Transfers | Files over 35 MiB and over five minutes, slow consumers, early quota failure, cancellation, truncated stream, malformed ordering, duplicate attach |
| Shells | Wrong cell generation, start failure, resize bounds, input idle expiry, browser close, backend/runner restart, PTY reap |
| Concurrency | Bulk transfer plus deploy/heartbeat/shell, saturated limits, bounded queues/memory, slow reconciliation |
| Operations | Real Caddy TLS HTTP/2 path, certificate renewal/trust failure, graceful/forced shutdown, canary rollback |

Run backend and runner Go suites and race tests for broker/stream coordination;
cross-compile the FreeBSD runner and execute its filesystem/PTY tests on FreeBSD.
Verify actual ZFS quota behavior and svc ownership on a test dataset. Use generated
clients and real registered gRPC services in integration tests. Browser acceptance
must confirm existing progress, cancellation, conflicts and dirty-editor behavior.

## 15. Rollback and completion

During the compatibility window, stop dispatching new work to the canary, drain
or cancel its interactive operations, record ambiguous mutation outcomes, stop its
gRPC consumer, and explicitly select legacy transport before restarting it. Do
not retry an uncertain mutation through the other transport. Keep existing cells
running and preserve credentials/state files. Backend rollback remains possible
while legacy routes and compatible database records are retained; journal/session
schema changes must be additive until that window closes.

Complete this migration only when all inventoried runner channels use gRPC,
authentication and assignment checks are enforced, reconnect/report recovery is
tested, mutation ambiguity is surfaced, real ingress and FreeBSD tests pass,
legacy consumers are removed, and deployment/rollback instructions are current.
