# Runner control

The runner dials the backend over gRPC. The backend owns the listen socket. The runner opens every connection. There is no control port on the runner.

Browsers use the public HTTP API. The console shell uses a WebSocket. Log ingest and Prometheus stay on their own ports.

The protobuf package is `angelcloud.runner.v1`, in `backend/api/runner/v1/`. Generated Go is committed. The runner imports that package from the backend module.

## Connections

```text
Browser HTTP / shell WebSocket
             |
             v
       Backend public API
             |
       Runner session broker
             |
       Backend gRPC listener
             ^
             | HTTP/2, opened by the runner
             |
       Runner
         |             |
     control        data
         |             |
   reconciliation   files and shells
```

`Connect` is one long-lived stream per runner. `Transfer` and `Shell` use a second connection, so a large copy cannot stall heartbeats or snapshots. Each file transfer and each shell is its own RPC.

The backend listens on `127.0.0.1:7443` unless `--grpcListen` is set. An empty value turns the listener off. TLS is optional: supplying both `--grpcCert` and `--grpcKey` enables it; omitting both selects plaintext. The runner requires `grpc_target` and defaults to plaintext, including private/WireGuard targets. Set `grpc_plaintext: false` to select verified TLS. When TLS is selected, the client checks the server certificate and never silently falls back to plaintext. Deploy the updated runner binary together with its playbook: older binaries interpret an omitted `grpc_plaintext` as TLS.

One backend process holds the sessions. A runner's control stream and its data RPCs stay on that process.

## Service

| RPC | Shape | Purpose |
|---|---|---|
| `Enroll` | Unary | Trade a one-use join token for a runner name and secret |
| `Authenticate` | Unary | Trade that name and secret for an access token |
| `Connect` | Bidirectional stream | Hello, snapshots, heartbeats, reports, file and shell dispatch, cancellation |
| `Transfer` | Bidirectional stream | One upload or one download |
| `Shell` | Bidirectional stream | One interactive shell |

`Enroll` and `Authenticate` are the only calls that run without a runner token. Every other call sends the token as bearer metadata. A user token is rejected. The runner id comes from the authenticated record, never from the payload.

The access token lasts one hour. It has no refresh grant. The runner calls `Authenticate` again when it needs a new one.

`Enroll` checks the join token, architecture, and name, assigns the pool and jail subnet, and returns the runner id, name, secret, and pool id. The secret is the password on the runners collection. `Authenticate` checks that password and returns the token, runner id, and expiry.

Both bootstrap calls are rate limited.

## Session

The runner speaks first. `Hello` carries protocol versions, capabilities, build version, boot id, and the last applied revision. Protocol version 1 is the only accepted version. A mismatch ends the session before any work is dispatched.

`Welcome` carries the negotiated version, a new session id, a generation, a 10 second heartbeat interval, a limit of 64 file operations, the server instance, and the capabilities `DESIRED_STATE`, `FILES`, `SHELL`, and `SERVICE_RPC`.

One control session is current for a runner. A new session fences the previous generation. Reports and attachments from a stale generation are rejected. Work already committed on disk is not undone by fencing.

A new session always gets a full snapshot, assembled through the concurrent pool with the revision checked before and after (see [Snapshot](#snapshot)). Later snapshots go out when the revision changes. The runner keeps the last good snapshot and keeps running cells while the connection is down. It reconciles that snapshot every 15 seconds. A snapshot that does not fit in one message is sent as parts. The runner applies it only after every part arrives. A disconnect throws the partial snapshot away.

Heartbeats carry the applied revision and, when the runner has measured it, repository disk use. Connectivity is not the same thing as an applied revision.

Each status report has a report id, the session generation, and one cell, release, runtime, volume, or Git body. The backend checks assignment and acks only after the write commits. The runner retries a report until that ack. `Send` returning is not delivery.

Reconnect uses backoff with jitter. Authentication failure, a bad protocol version, shutdown, and a dropped connection are different outcomes.

Reconciliation runs off the read loop. A slow build does not block heartbeats. The newest complete snapshot replaces older ones waiting to be applied. Acks and file results are not dropped to make room for a snapshot.

On shutdown the backend stops taking new work, cancels streams, and finishes workers before the database closes.

## Authentication rules

| Resource | Rule | Rejection |
|---|---|---|
| Cell, release, volume | `runner` equals this runner | not found |
| Runtime version | `pool` equals this runner's pool | not found |
| Runtime version | `built_by` is empty or this runner | another runner is building this version |
| File attach | the operation is this runner's, claimed, and not yet attached | operation not found |
| File attach | the volume is still writable by the original user and still on this runner | operation no longer authorized |
| Shell attach | the console is connected, the session matches, and the runner matches | shell not found |

A cancelled caller does not start the write.

There is no backend deduplication of status reports. A second report overwrites the record. A second destroy, or a stopped-cell report after the record is gone, is not found. The runner skips unchanged cell and volume reports. Release reports go out on each transition.

## Snapshot

`snapshot` reads records through the concurrent pool, checking the desired-state revision before and after assembly. It retries a changed revision up to three times; if state keeps changing, the runner retains its last snapshot until reconciliation succeeds. Cells whose service or release record is missing are skipped. A missing service on a release or runtime record fails the snapshot.

### Top level

| Field | Source |
|---|---|
| `revision` | stable platform revision checked before and after snapshot assembly |
| `runner.id`, `runner.name`, `runner.pool_id`, `runner.jail_subnet` | the runner and its pool |
| `config` | `platform_config` for scopes `global` and `runner:{id}`. Keys prefixed `monitoring.`, `ondemand.`, `storage.export.`, `auth.`, `github.` or `services.demo.` are omitted, as are `edge.cloudflare_api_token` and `namespaces.monthly_allowance_credit`. Empty values are JSON `null`. Runner scope overrides global for the same key. |
| `runtimes` | runtime versions in this pool with status `queued`, `building`, `ready`, or `retired` |
| `releases` | releases assigned to this runner with status `queued`, `checking_out`, or `building` |
| `cells` | every cell assigned to this runner |
| `networks` | one entry per private network used by those cells |
| `volumes` | every volume assigned to this runner, attached or not |
| `quotas` | one repository cap per namespace that has a repo on this runner. Omitted when empty. |
| `repos` | services whose checkouts live here. Omitted when empty. |
| `drops` | release datasets marked `drop`. Omitted when empty. |

### Runtime version

`id`, `runtime` (runtime name), `version`, `status`, `definition_hash`, `snapshot`, `base_packages`, `packages`, `files`, `setup_commands`, `smoke_tests`, `built_by`, `freebsd_release`, `has_parent`, `parent_version`, `parent_snapshot`, `service_user`. Package and file fields are raw JSON, or `null` when empty. `has_parent` marks a child. `parent_snapshot` is empty until the parent's newest ready version on this pool exists, or until the build has recorded `parent_version`. `service_user` is empty when the login is `svc`. A runtime report can include `parent_version` and `total_bytes` (`zfs referenced`).

### Release

`id`, `service_id`, `service_name`, `namespace_id`, `log_account_id` (namespace `logs_account_id`, else 0), `repo_url`, `ref`, `commit` (set for a pinned release: the exact commit to check out, equal to `ref`, never resolved as a branch or tag; see [webhooks.md](webhooks.md#pinned-commits)), `source_filename`, `source_code`, `status`, `keep_paths` (volume mount paths), `root_dir`, `compiled`, `target_binary`. `compiled` and `target_binary` are copied onto the release when the deploy is created. `target_binary` is relative to `root_dir`.

`git_username` and `git_password` (a `git_https` secret), or `git_ssh_key` (a `git_ssh` secret, without its passphrase), when the service has a Git secret. See [secrets.md](secrets.md#checkouts).

When the release has a build script, also `build_script`, `runtime_version_id`, `build_env`, `build_resources` (the service tier). `build_env` is `serviceEnv` for that service and release, including the tier's `build_envs` for the service's runtime. `root_dir` is always set, including when there is no build script.

`clone_from` is set when the service's current release has a tree id, that tree is not this release, and this release is not that current release.

### Cell

`id`, `service_id`, `service_name`, `namespace_id`, `log_account_id`, `slot`, `desired_state`, `release_id`, `commit_sha`, `runtime_version_id`, `root_dir`, `entrypoint`, `port`, `placed_resources` (raw JSON or `null`), `network`, `volumes`, `application`, `tree_id`, `env`. `env` includes the tier's `envs` for the cell's runtime.

`tree_id` is the release dataset id, and is empty for an application runtime. `application` is the runtime's application flag.

`network` is set when the cell has a network with a parseable prefix. Fields are `id`, `name`, `vxlan_id`, `bits`, `address` (the cell's `network_address`).

`volumes` come from the cell's stored mounts. Each entry is `id`, `namespace_id` (the cell's namespace), `path`.

`env` is the runtime variables, then the service's env vars (secret values included), then platform variables, which win. Platform keys are `PORT` when the release port is greater than 0, `ANGEL_SERVICE_ID`, `ANGEL_SERVICE_NAME`, `ANGEL_RELEASE_VERSION`, `ANGEL_GIT_COMMIT`, `ANGEL_CELL_ID`, `ANGEL_CELL_SLOT`, `ANGEL_TIER`, and `ANGEL_CPU`/`ANGEL_MEMORY` when the placed resources are known, plus `ADDITIONAL_PORT_<slot>` for each additional listener. A networked cell also gets `ANGEL_NETWORK` and `ANGEL_PRIVATE_IP`.

### Network DNS

`id`, `name`, `records`. Records map a service name to the addresses of its cells that are desired running, actual running, have `ready_at` set, and have a network address. Addresses are sorted. The same network is listed once per snapshot.

### Volume, repo, quota, drop

Volumes also carry `copy_from`, `restore_snapshot`, and desired `snapshots` (`id`, `desired_state`, `status`). `VOLUME_SNAPSHOTS` advertises native snapshots, independent restoration, and parent namespace volume quotas. See [Volume snapshots](volume-snapshots.md).

Volume: `id`, `namespace_id`, `size_mb`, `service_id`, `desired_state` (`present` or `deleted`), `s3`, `public`. The runner only reports `s3` and `public`, as the `storage_type` metric label.

Repo: `namespace_id`, `service_id`, `tree_id`, `application`, `git_store_service_id`, `git_generation`, `build_cache_generation`, and, only while a Git reset still needs fetching on this runner, `repo_url`, `git_username`/`git_password` or `git_ssh_key`, and `fetch_refs`. A repo is noted for each cell, for a `drop` release, for a queued, checking out, or building release, and for a ready release that is the service's current release. An application runtime clears `tree_id` and sets `application`. `git_store_service_id` is empty when the service is the family root; a branch names its parent. `git_generation` 0 means the store has never been reset, and `build_cache_generation` is the family parent's current cache generation.

Quota: `namespace_id`, `bytes`, `build_seconds`, `build_bytes`. One per distinct namespace among those repos. `bytes` comes from the namespace repo quota. A nil `bytes` means no cap. 0 means nothing is allowed. `build_seconds` is the longest one build may run and `build_bytes` is the build clone's quota; nil means no limit, and 0 refuses builds.

Drop: `id` (release id), `namespace_id`, `service_id`, for releases on this runner whose dataset is `drop`.

## Reports

### Heartbeat

`applied_revision`, and `repo_usage` when the runner has measured disk (namespace id to used bytes and per-service bytes).

Writes `last_heartbeat` and `applied_revision`. A present usage map replaces the stored value, even when the map is empty. An absent map leaves the stored value. Status `registering` or `dead` becomes `ready`.

### Cell

`actual_state`, `ip`, `ready`, `restarts`, `last_exit_reason`. `actual_state` is `pending`, `starting`, `running`, `stopping`, `stopped`, or `failed`. Anything else is rejected.

`ready` true sets `ready_at` once, when it was empty. `ready` false clears `ready_at`.

When desired state is `stopped` and actual state is `stopped`, the cell record is deleted and its service's release datasets are retired.

### Release

`status`, `commit_sha`, `error`, `dataset_gone`.

`dataset_gone` with an empty status sets `dataset` to `gone` and leaves `status` unchanged.

Otherwise `status` is `checking_out`, `building`, `ready`, or `failed`. The report writes `status`, `error`, `commit_sha` when non-empty, `checked_out_at` when ready, and `dataset` `gone` when `dataset_gone` is set.

`failed` retires the release datasets. The first transition into `building` records checkout on deployments of this release that are still `checking_out`. `ready` points the service at the release so cells roll forward.

### Git

`service_id`, `generation`, and `error`. A runner reports the family root after it has fetched a Git-reset generation, which stops the URL and credentials being sent to that runner. An error means the fetch failed and the store is unchanged; the reset is tried again.

### Runtime version

`status`, `freebsd_version`, `osversion`, `packages`, `size_bytes`, `audit`, `destroyed`.

`destroyed` deletes the record only when the version is `retired`. A destroy of any other status is rejected.

Otherwise `status` is `building`, `ready`, or `failed`. The report writes `built_by` and `status`. `ready` also writes `freebsd_version`, `osversion`, `packages`, `size_bytes`, `audit`, and `built_at`, then retires unused versions in the pool.

### Volume

`status`, `used_bytes`, `live_used_bytes`, `snapshot_used_bytes`, `logical_bytes`, `error`, `destroyed`, and snapshot results (`id`, `status`, `error`, `referenced_bytes`, `unique_bytes`, and an optional `backup` with `status`, `file_id`, `bytes`, `archived` and `error`). Snapshot results are scoped to the assigned volume and runner.

`destroyed` deletes the record only when `desired_state` is `deleted`. Otherwise it is rejected.

Any other report requires `status` `ready` or `failed`. It writes `status`, `used_bytes`, and `last_error`.

## Files

Browser routes:

- `POST /api/volumes/{id}/files`
- `PUT /api/volumes/{id}/files/upload`
- `POST /api/volumes/{id}/files/download`
- `GET /api/volume-files/download/{ticket}`

The backend authorizes the caller, then sends `FileOperation` on the volume's runner session. The runner checks the snapshot, runs the operation under the per-volume lock, and returns `FileResult`. If the browser disconnects, the backend sends `CancelOperation`.

Dispatch needs a fresh heartbeat, a session seen within 75 seconds, and fewer than 64 operations for that runner. An unavailable runner, a stale session, or shutdown is 503. The cap is 429.

Metadata ops are `list`, `read`, `write`, `mkdir`, `create`, `rename`, `move`, `copy`, and `delete`. Text reads and writes are at most 2 MiB. Directory pages are 200 entries.

`upload` and `download` carry metadata on `Connect`, then bytes on `Transfer`. The runner's first message binds the request id, session generation, direction, and a one-use nonce. The backend checks the volume assignment and the original user's access again, consumes the nonce, and only then moves bytes. Replay, the wrong direction, and a second attach are rejected.

Uploads forward the browser body to the runner. Downloads forward the runner's header, chunks, and end to the HTTP response. The header carries `size`, the bytes this transfer sends (what is left after the offset, capped by the length), and optionally `total`, the whole file's size. `total` is informational: direct S3 ranged responses use the storage result's own `TotalSize`. Chunks are 1 MiB. Idle is 90 seconds, separate from HTTP/2 keepalive. A transfer may run longer than five minutes while bytes are moving. Each `FileOperation` carries `deadline_unix_ms`, 90 seconds after it was sent. For an upload or download the runner treats it as the time to attach and start: after that, every chunk moved pushes the end out another 90 seconds, so the transfer ends only after 90 seconds with nothing moving. Other operations end at the deadline. A failed send or a client disconnect cancels the other side.

The runner journals mutation request ids. The same id with different arguments is rejected. A crash after the file is published and before the journal is finished is an unknown outcome. The runner does not run that mutation again from a half-written journal. Reads can be tried again. A partial upload or download is not resumed.

Filesystem rules (`openat`, `O_NOFOLLOW`, symlink and special-file refusal, svc ownership, atomic replace, quota errors) are in [volume-files.md](volume-files.md).

## Shells

`POST /api/services/{id}/shell` returns `{"ticket": ...}`, or 404, 400, or 409.

The caller is a namespace writer, or an API key with Read + Write. The runtime shell is an absolute path of at most 200 characters, with no `..`, using only letters, digits, and `/._-+`. The cell belongs to the current service release and is desired `running`; prefer actual `running`, then `starting`, choosing the lowest slot within either state. Workdir is `/srv` or `/srv/<root_dir>`. A second open shell for the service is 409 `A shell is already open for this service.` A ticket the console never uses expires after 30 seconds. The console has 20 seconds for the runner to attach. User input idle is 10 minutes. Output does not reset that idle timer.

The console opens `GET /api/shells/{ticket}`. The backend then sends `OpenShell` on `Connect` with the cell, workdir, shell, and a one-use nonce. The runner checks that the selected jail exists and attaches on `Shell`; a starting jail can be used before its application port is ready. Bytes are copied and not stored. The PTY is reaped when the browser, the RPC, or the session ends. A start failure is returned on the console socket. Sessions are not replayed.

`POST /api/services/{id}/exec` uses the same cell choice and `OpenShell`, with `command` set. The runner runs `<shell> -c <command>` with pipes instead of a PTY. The backend sends `ShellStdin` chunks of 32 KiB, the last with `eof`, and the runner closes the command's stdin. The runner returns `ShellStdout` and `ShellStderr` separately, then `ShellExit`. When the request's timeout passes, the backend ends the stream and the runner kills the command. Commands don't count against the one interactive shell; up to four run per service, and a fifth is 409.

## Direct S3 control and inbound storage

`angelcloud.storage.v1.StorageControl/Watch` shares the authenticated backend gRPC
listener. A runner advertises its private `storage_endpoint` and fresh process
instance, atomically applies namespace-scoped policy, and acknowledges its digest.
Only an acknowledged policy gets a 60-second admission lease, refreshed every 15
seconds. Reconnects use a new control session; process restarts use a new storage
instance. Expiry denies new admissions without consulting backend HTTP.

`angelcloud.storage.v1.Storage/Execute` runs on that runner endpoint. Kproxy sends
the original signing metadata, not an authoritative namespace/volume path. The
runner derives and verifies the operation, checks scoped edge and S3 credentials,
and returns readiness before mutation execution. Streaming uses bounded frames
and idle deadlines. Cross-runner copies use independently authorized source and
destination streams. Logical writes additionally await kproxy's durable collector
admission before execution; no runner activity-completion stream is added.

See [direct S3](s3.md) and [the design and verification record](s3-direct-runner-plan.md).
