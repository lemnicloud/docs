# Direct S3 transfers with synchronized runner authorization

Status: implemented and verified with isolated fixtures; activation
remains opt-in. Backend S3 HTTP handling and object relays have been removed.
This replaces per-request backend authorization/grants in the earlier proposal.

## Decisions

- The backend owns persistent credentials, policy, bucket metadata, placement,
  endpoint registration, certificates and namespace activity.
- Runners verify S3 signatures locally using scoped, in-memory state delivered
  through existing authenticated gRPC control streams.
- Normal object requests do not call the backend for authorization or data.
- Kproxy remains stateless and receives routing metadata, not S3 secret keys.
- Use versioned snapshots, acknowledgements, reconciliation and expiring policy
  leases. Do not introduce an external event broker for state synchronization.
- Internal gRPC defaults to plaintext over the private/WireGuard network. TLS
  remains opt-in; application authentication is mandatory on either transport.
- Keep current volume-backed S3 behavior and endpoint names. No data migration,
  separate object store, IAM expansion or additional AWS features in this scope.

## Responsibilities

| Component | Responsibility |
|---|---|
| Backend | Credential/policy authority, encrypted storage, consumer-specific snapshots and leases, endpoint registration, certificate lifecycle, activity ingestion |
| Kproxy | Public TLS and S3 HTTP/XML, routing from cached metadata, original signing material, direct streams, redacted logs |
| Runner | Local SigV4/policy verification, filesystem isolation, checksums, ranges, listing, multipart, staged publication and copy |
| Collector | Durable delivery of access logs and accepted mutation activity to their respective destinations |

Extract Go SigV4 and policy helpers from the backend HTTP handler into reusable
code for the runner. Reuse runner filesystem/storage code. Kproxy translates S3
requests to typed storage RPCs and translates results back to S3 HTTP/XML.

The existing file browser path and runner control connection remain supported.

## Runner endpoint and registration

Add `grpc_endpoint` to the `runners` collection for the inbound storage service,
for example `192.0.2.10:7444`. A bare address selects plaintext; TLS is explicit.
This is separate from runner bootstrap `grpc_target`, which points to the backend.

Operators configure the listener; an authenticated runner registers its endpoint,
storage protocol capability and process-instance ID. The backend validates the
address against approved private runner addresses and advertised capabilities.
Namespace users and S3 clients cannot set targets or choose arbitrary URLs.

Advertise readiness only after the listener is bound, local volume state is
available and a valid authorization snapshot has been applied. An endpoint field
alone is not proof of readiness. A fresh listener instance gets a fresh ID.

Kproxy receives validated endpoints, readiness/placement generations and bucket
routes from the backend. It pools channels and checks runner identity against the
registered endpoint. If placement is stale, the runner rejects the operation;
kproxy waits for a routing update rather than selecting an unchecked address.

## State distribution without a broker

Publish consumer-specific, typed protobuf state:

- Kproxy receives S3 hostname routing, namespace/bucket IDs, runner endpoints,
  placement generations, trusted log-account identity, serving certificates and
  credentials for authenticating its own runner connections.
- A runner receives S3 credentials/policies only for namespaces whose volumes it
  is assigned to serve, local volume permissions/placement, relevant namespace
  bucket catalog, edge trust and authorization lease information.

S3 secret keys remain namespace-encrypted in backend storage. Decrypted keys are
kept only in runner memory and are never included in logs, diagnostics or files.
A runner can possess namespace-wide credentials under the existing key model;
compromise of that runner can therefore affect that namespace's other buckets.
Document this expanded trust explicitly. Do not distribute all platform keys to
all runners or invent fine-grained key scopes without a separate design.

### Snapshots and revisions

1. Commit a credential, policy, volume or endpoint change to the backend database.
2. Notify affected control streams after commit. Notifications are wake-ups;
   the database and rendered state remain the source of truth.
3. Read each consumer's complete view consistently, with a revision. Validate
   protocol version, scope, identity and payload before applying it atomically.
4. Consumers acknowledge the applied revision. Connectivity alone is not an ack.
5. Reconnect starts with a full snapshot. Incomplete snapshot parts are discarded.
   Periodic database reconciliation recovers lost notifications.

Begin with complete snapshots, reusing existing size-bounded snapshot chunking.
Add deltas only if measurements show a need. Do not require durable event replay
for reconstructing current authorization state.

Revocation/removal is represented explicitly by the next complete state. Drop
obsolete keys and policy when a namespace/volume leaves a runner. Do not keep a
removed key merely because a previous snapshot contained it.

## Authorization lease and revocation

Initial proposed settings: a 60-second policy lease, refreshed every 15 seconds.
These are configurable rollout defaults, not an instantaneous-revocation claim.

A lease is bound to consumer identity, control-session generation and the applied
revision. The backend refreshes it only after validating current database state;
it cannot extend stale permissions because a connection still has heartbeats.
If a revision changes, the consumer must apply and acknowledge that revision
before receiving its renewed lease.

Use authenticated session sequencing and explicit expiry. Repeated old lease
messages cannot extend validity. Bound clock skew and use monotonic local expiry
tracking; reconnect or backend restart requires a fresh authenticated session and
full snapshot. A runner restart starts unready with no reusable persisted cache.

- While the lease is fresh, normal requests are authorized locally.
- On expiry, reject new requests, including anonymous public reads, with S3
  ServiceUnavailable. Do not silently use stale policy or fall back to a backend
  authorization call on every cache miss.
- Applied revocations affect subsequent admissions immediately. A disconnected
  runner can admit using its previous policy until its lease expires, within the
  documented skew allowance.
- An admitted transfer may continue with its pinned authorization after lease
  expiry. This bound applies to new admissions, not instantaneous termination of
  every active download/upload. Client cancellation and inactivity limits remain.
- Before publication, enforce current local volume ownership/state and any
  applicable revocation already applied during the transfer. Deletion/unmount
  must fence storage operations through the existing volume lifecycle.

Expose applied revision, remaining lease lifetime and synchronization errors in
operator status without exposing credentials. Kproxy also bounds the freshness of
its routing state; runners remain the final authorization authority.

## Normal request flow

1. Client sends an S3 request to kproxy.
2. Kproxy matches cached namespace/bucket routing and selects the registered runner.
3. Kproxy sends the original method, authority, escaped path, raw query and
   relevant headers plus a typed requested operation to the runner.
4. Runner authenticates the edge connection, requires a fresh policy lease,
   verifies SigV4 or public-read eligibility, and independently derives the
   authorized namespace, bucket and operation from the signed request.
5. Runner rejects mismatches between the original request and typed operation,
   checks local ownership/generation, policy, balance restrictions and admission
   limits, then performs the operation.
6. Object bytes stream between client, kproxy and runner with bounded buffering.
   Kproxy produces S3 HTTP/XML from typed responses.

Client-provided namespace/volume IDs are hints, never authority. S3 secret keys
never pass through kproxy. There are no backend-issued per-object grants in this
normal path.

### Explicit control-plane exception

Initially, `ListBuckets` on the namespace root uses one authenticated backend
metadata RPC, including verification of that request. It spans volumes on
multiple runners and is outside the object-transfer hot path. This makes the
exception clear rather than introducing a namespace coordinator solely for
listing. If measurements justify it, a later coordinator can serve this from a
replicated namespace catalog.

Missing routes use cached metadata to return an appropriate S3 error; they do
not trigger arbitrary backend lookups or client-directed network connections.
Compatibility tests must define authentication/error precedence for missing
buckets and unknown namespaces.

## Transport identity and typed RPCs

Add a separate, versioned runner storage service. Keep runner control messages
typed; do not introduce generic HTTP tunnels or opaque JSON calls.

The backend issues short-lived, runner-specific edge session credentials through
its authenticated control channels. Runners verify signatures, audience, edge
identity and expiry against synchronized trust. Kproxy holds credentials in
memory. Network access alone does not authorize storage operations.

Plaintext is the default; WireGuard supplies transport encryption where deployed.
TLS opt-in verifies certificates and never silently downgrades. Infrastructure
signing/optional TLS keys are platform-owned backend assets, separate from
namespace serving certificates. Define overlapping key rotation before rollout.

RPCs cover listing/stat, downloads, uploads, delete/copy and multipart lifecycle.
Streams carry bounded frames, explicit metadata/trailers and terminal results.
EOF is not successful completion. Preserve original signing material before any
normalization; cap headers, queries and XML control payloads.

Reuse request IDs and admission handles required for normal S3 response
correlation, upload readiness and cancellation. Bind handles to the verified
operation, edge, runner instance and stream; consume them once. A restart or
retry cannot resume a stale mutation handle. Ordinary S3 client replay semantics
remain unchanged; do not invent global single-use rules for presigned URLs.

## Streaming, copies and compatibility

- Reuse staging, checksum verification, atomic rename and multipart cleanup.
- Pool connections, enforce bounded queues/backpressure, and propagate cancellation.
- Retain sliding inactivity limits; do not use the short policy lease as a maximum
  object-transfer duration. Benchmark chunk sizes and concurrency limits.
- Reserve control-stream capacity so object transfers cannot starve snapshots,
  lease refresh or heartbeats. Return SlowDown when admission is exhausted.
- Keep same-runner copies local. For cross-runner copies, both runners verify the
  original signed copy request and independently derive their permitted source
  or destination suboperation. Relay directly through kproxy with bounded
  buffers. Both volumes must belong to the same authorized namespace. Never
  use arbitrary client-provided source addresses or backend payload relays.
- Do not automatically replay accepted writes after a lost response. Publication
  may have happened; a transport failure does not prove rollback.

Preserve existing path-style and supported bucket-host endpoints, SigV4,
presigned GET/PUT, unsigned aws-chunked trailers, checksum validation, ranges,
pagination and all supported multipart/copy operations. Continue explicitly
rejecting unsupported features, signed streaming and presigned multipart.

Reject malformed supplied authentication rather than treating it as anonymous.
Keep existing namespace-wide keys, Off/Private/Public access and balance rules.
Full AWS object-store semantics, versioning and new IAM scopes remain out of scope.

Volumes remain shared filesystems. Document key/path restrictions, directory
collisions and concurrent application writes. Fix stale stored-MD5 ETags when
applications modify files outside S3; validate content/metadata changes and choose
an honest fallback validator before rollout.

## Public routing, TLS and logs

Add distinct S3 route and namespace/volume identity types to kproxy snapshots.
S3 bypasses HTML errors, the secret-text endpoint, path redirects and automatic
response compression. Preserve S3 XML errors, headers and object bytes.

For `s3.angelbase.example`, cover both `acme.s3.angelbase.example` and
`*.acme.s3.angelbase.example`, using a namespace certificate with both
names where practical. Backend issuance/renewal and namespace-encrypted storage
remain authoritative. DNS for both hostname forms must already route to an edge;
certificate issuance does not provision A/AAAA records.

Redact presigned authentication query fields, authorization headers and credentials
inside Referer URLs before logging. No secrets, session tokens or signatures in
activity records. Route access logs by trusted namespace/volume identity, not an
invented web-service identity. Preserve collector VictoriaLogs tenant routing.

## Namespace activity and durable delivery

Removing backend request authorization also removes its observation point for
normal S3 mutations. Do not pretend existing backend audit coverage survives
unchanged or add a backend round trip secretly to every object write.

Reuse and extend the existing collector as a local durable delivery service:

1. Runner validates/admit-checks a mutation and returns its normal request ID
   and verified identity before executing it. Uploads already need readiness;
   metadata mutations need an equivalent explicit execution boundary.
2. Kproxy submits an allowlisted accepted-request activity record to the local
   collector. The collector acknowledges only after durable queue persistence.
3. Kproxy confirms execution to the runner after that acknowledgement. If the
   queue is unavailable/full, reject or cancel before mutation begins. Record
   accepted/requested, never claim that acceptance proves publication.
4. The collector asynchronously submits batches to an authenticated backend S3
   activity-ingestion API and retries outages. Backend validates the reporting
   source and resource/actor bindings, uses the shared activity writer and dedupes
   by stable request ID. Preserve identity when resources are later deleted.

Use a separate versioned activity queue/destination so existing queued access
logs continue delivering normally. No object bodies or raw signing material enter
this queue. The collector is durable; kproxy does not gain a configuration or
credential database. A crash after durable acceptance but before execution leaves
an accepted request with uncertain execution, not a fabricated success.

This adds a local durable-queue acknowledgement to mutations and can affect
small-write latency; measure it explicitly. Reads do not need this activity
handshake. This is a proposed collector/API extension, not a capability the
current collector already exposes.

Keep activity orchestration at the proxy/backend API boundaries. Do not add a
runner audit stream or completion tracker solely for activity. Use ordinary
admission/result information needed for the storage protocol. Preserve logical
multipart exclusions and document accepted outcomes in namespace-activity.md.

Move transfer-byte metrics to the actual transfer components, preserving
namespace/volume labels and avoiding double counting. Counters are observability,
not durable billing evidence.

## Implementation sequence

1. **Baseline and contracts:** capture current AWS CLI/SDK compatibility and
   performance on disposable volumes. Settle raw-request canonicalization,
   activity admission/durability, ETag semantics and missing-bucket errors.
2. **Schema/protocol:** add validated `runners.grpc_endpoint`, storage capability
   and instance identity; define typed storage, scoped authorization snapshots,
   acks, leases, edge sessions and version negotiation. No broker dependency.
3. **State synchronization:** reuse authenticated control streams and consistent
   database snapshots. Add change notifications after commit, atomic apply,
   periodic resync, revocation/removal and lease expiry. Verify scope and key
   rotation; test missed notifications, reconnects and partially applied updates.
4. **Runner authorization/storage:** reuse Go SigV4/policy and filesystem helpers
   behind private storage RPCs. Validate peer sessions, independently derive
   operations, enforce leases/placement, and stream safely. Test without public
   exposure, including process restart and stale handles.
5. **Kproxy S3:** add routing/certificates, S3 HTTP/XML, original-request metadata,
   direct runner clients and log redaction. Develop GET/HEAD and PUT first; public
   rollout waits for every previously supported operation, including cross-runner
   copy, multipart and the explicit ListBuckets metadata path.
6. **Activity/observability:** implement collector durable admission/delivery,
   backend ingestion/deduplication and namespace activity tests. Test crash windows,
   queue exhaustion, outages, isolation and absence of sensitive data in records.
7. **FreeBSD integration/performance:** run compatibility and failure suites with
   real processes and disposable volumes. Compare identical machines/networks,
   small objects, multipart, multi-GB streams and concurrent load.
8. **Canary:** deploy backend/control support, then matching runner binaries and
   playbooks, collector extensions, and kproxy. Start disabled; opt in one test
   namespace. Confirm revisions, lease status, both hostname styles, logs and
   activity before enabling other namespaces gradually.

Build production binaries elsewhere. Ansible installs prebuilt binaries, private
listener settings, plaintext defaults, credentials, readiness checks and VPN-only
PF rules. Do not load PF automatically or alter the independent Caddy on 10443.
Do not restore backend HTTP proxying or the retired load-balancer repository.

## Acceptance and recovery

- Ordinary object authorization and object payloads make zero backend RPCs;
  ListBuckets is the documented metadata exception. Activity delivery is async.
- Prove those properties with traffic/call counters, not just a diagram.
- Memory remains bounded under multi-GB objects and slow consumers. Measure
  throughput, first-byte/small-object latency, CPU, memory and control-plane load.
  Include the collector durability cost when comparing writes.
- Revocation tests cover connected and disconnected consumers, clock skew,
  out-of-order snapshots, expired leases, restarts and active transfers.
- Backend outages allow local admissions only while leases remain valid. Expiry
  refuses new work; already admitted transfers follow the documented rules.
- Test public/private access, malformed signatures, presigned URLs, checksum
  failures, cancellation, partial uploads, copies, deletion/placement changes,
  quotas and no cross-namespace access over HTTP/1.1, HTTP/2 and HTTP/3.
- Backend status shows each consumer's applied revision, readiness and lease
  freshness. Keep operational metadata separate from namespace activity.
- A proxy restart loses routing/session state and waits for a fresh snapshot.
  A runner restart loses S3 authorization state and starts unready. A collector
  restart replays its durable queues with deduplication at the backend.
- Rollback disables direct S3 exposure by namespace and drains active work;
  service proxying stays available. Existing objects/multipart files stay in
  their current volumes, with no bulk data migration.

## When to revisit an event broker

Reconsider when multiple backend instances need shared fan-out, independent event
consumers need durable replay, or measured control-stream load justifies it.
Keep snapshots and revision-based recovery regardless: notifications alone are
not an authoritative permission database.

## Implementation and verification record — 2026-11-15

Implemented typed storage/control protocols, scoped policy snapshots and ACKs,
private endpoint registration, leases, local SigV4 verification, direct kproxy
streaming, cross-runner copy, namespace certificate scopes, durable activity
admission/delivery, log redaction and decoded payload metrics. Deployment is
opt-in: enable a namespace with `storage.direct_namespaces` when its runner and
collector are ready.

The native real-process suite runs two runner storage servers with disposable
filesystem roots, the actual kproxy and collector binaries, and the AWS CLI's
Botocore client. It covers both hostname styles, public/private reads, list/head/get/put, encoded and Unicode keys, ranges,
pagination, same-runner and cross-runner copy, multipart upload/complete/abort,
local and remote UploadPartCopy, bulk and single deletion, quota errors, generic-page/compression bypass, presigned GET, and a
presigned PUT that completes after URL expiry. It stops the fake control backend
after the sole ListBuckets call and asserts no further metadata calls. Separate
tests verify ACK-before-lease, revoked credentials, untrusted edges, operation
substitution, checksum failure without publication, expired leases, and an upload
revoked before publication preserving the existing object.

The same fixture tests verified-certificate HTTP/2 and HTTP/3 downloads through
kproxy. A native object roundtrip over 2 GiB passed with sampled kproxy RSS around
44 MiB. This is a bounded-memory smoke test, not an old-versus-new throughput
benchmark or a claim about production network performance. Slow consumer/load
benchmarks and the first real namespace canary remain rollout checks.

Collector tests cover acknowledgement durability across reopen, authenticated
retry/replay, unknown/body field rejection, queue exhaustion and recovery after
delivery. WAL filename creation and accepted contents are fsynced. Backend tests
cover attribution, namespace isolation, secret redaction, replay deduplication and
deleted credential/volume bindings. Runner and collector race tests pass.

Focused backend S3/storage/kproxy suites, the runner suite, collector suite, Rust
unit tests/Clippy and Go vet pass. The full backend suite retains its two already
documented baseline failures: `TestBranchCopiesCompiled` and
`TestCompiledService`. Ansible runner and collector playbooks pass syntax checks.
Protocol mirror checks include both edge and storage protobuf sources.

FreeBSD amd64 binaries are cross-built locally against read-only target headers
and libraries. No compiler or build package is installed on production. The
ARM64 test VM was unreachable during these checks; FreeBSD process
verification uses only temporary loopback listeners, disposable files and temporary
Python test-client dependencies, with no active service or PF changes. The full
FreeBSD real-process AWS suite passed, including verified HTTP/2 and HTTP/3 reads,
as did the runner authorization/publication/ETag checks and collector durability,
replay and queue-exhaustion checks.

Reproduce the native process suite from `runner/` after building debug kproxy,
its `h3-get` example and the collector, with a Python environment containing AWS
CLI/Botocore:

```sh
KPROXY_TEST_BINARY=/absolute/path/to/kproxy \
KPROXY_COLLECTOR_BINARY=/absolute/path/to/kproxy-logs-ingest \
KPROXY_AWS_PYTHON=/absolute/path/to/python \
KPROXY_H3_TEST_BINARY=/absolute/path/to/h3-get \
go test ./internal/agent -run '^TestStorageKproxyAWSCompatibility$' -count=1 -v
```

Set `S3_TEST_LARGE_MB=2304` for the optional large transfer smoke test. Never run
that load check against customer data or active volume paths. For a controlled
rollout use [the deployment procedure](deploy.md#direct-s3-rollout); preserve the
independent Caddy listener on 10443.

## Legacy backend removal

Removed the S3 HTTP host interceptor, object/XML handlers and transfer relays,
legacy decrypted-key cache, duplicate signature/body decoders, backend payload
metrics, S3-only file-transfer authorization bypass and legacy synchronous S3
activity builder. The console file browser keeps its authenticated streaming API.
Backend responsibilities now comprise credentials, scoped policy/routing,
placement/endpoint registration, certificates, activity ingestion and authenticated
ListBuckets metadata. Shared signing/body verification remains in `s3auth` for
runner use; the backend uses its signature verification for metadata only.

Useful signature, canonical path, checksum, range and copy-source tests now live
with the shared implementation. New regressions check that backend HTTP no longer
intercepts S3 hosts, metadata RPCs reject object paths and cross-namespace/revoked
credentials, and the backend no longer emits payload counters. Direct runner
restriction tests preserve list/head/delete access while denying reads/writes for
an overdrawn namespace. Historical backend relay tests are retired; the real AWS
process suite exercises the active path.

Removal validation: shared verification tests, focused backend control/credential/
activity/file-browser tests, the complete runner suite, the real-process AWS suite
(including HTTP/2 and HTTP/3), Go vet and the FreeBSD backend cross-build pass.
The complete backend suite has only the same two documented baseline failures,
`TestBranchCopiesCompiled` and `TestCompiledService`. No live deployment was made.
