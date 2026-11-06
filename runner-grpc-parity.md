# Runner control-plane parity checklist

Status: inventory for step 1 of [runner-grpc.md](runner-grpc.md). Production still uses these HTTP and WebSocket channels. A gRPC snapshot or report is not ready until every row here is carried and checked.

The shared work now lives in transport-neutral functions. HTTP handlers bind the body, pass the request context and the authenticated runner, and write the same status codes as before.

| Channel | Function |
|---|---|
| `POST /internal/runners/register` | `enrollRunner` |
| `POST /internal/heartbeat` | `applyHeartbeat` |
| `GET /internal/watch` | `watchDesired`, then `snapshot` |
| `POST /internal/cells/{id}/status` | `recordOwnedBy`, `applyCellStatus` |
| `POST /internal/releases/{id}/status` | `recordOwnedBy`, `applyReleaseStatus` |
| `POST /internal/runtime-versions/{id}/status` | `loadPoolRuntimeVersion`, `applyRuntimeVersionStatus` |
| `POST /internal/volumes/{id}/status` | `recordOwnedBy`, `applyVolumeStatus` |
| `GET /internal/file-operations` | `nextFileOffer` |
| `GET /internal/file-operations/{id}` | `takeFileAttach`, then the existing WebSocket bridge |
| Browser file routes | `stageFileOp`, then the existing HTTP and WebSocket bridge |
| `POST /api/services/{id}/shell` | `openShellTicket` |
| `GET /internal/shells` | `nextShell` |
| `GET /internal/shells/{id}` | `claimShell`, then the existing WebSocket bridge |

`snapshot` is unchanged and is what tests call directly. Browser download tickets and the browser shell WebSocket stay on HTTP.

## Authentication and ownership

Register is unauthenticated. The one-use join token is the credential. Every other runner route uses the runners collection password token from `POST /api/collections/runners/auth-with-password`. That login route is PocketBase. It is not one of the handlers above. User tokens are rejected by `RequireAuth("runners")`.

Ownership is checked before the body is parsed, so a foreign or missing id is 404 even when the body is garbage.

| Resource | Rule | Failure |
|---|---|---|
| Cell, release, volume | `runner` field equals the authenticated runner id | 404 `Not found.` |
| Runtime version | `pool` equals the runner's pool | 404 `Not found.` |
| Runtime version | `built_by` is empty or this runner | 403 `Another runner is building this version.` |
| File attach | operation belongs to this runner, is claimed, and is not yet attached | 404 `Operation not found.` |
| File attach | volume is still writable by the original user and still on this runner | 404 `Operation no longer authorized.` The operation stays attached. |
| Shell attach | session is claimed, the console is connected, and the runner matches | 404 `Shell not found.` |

The runner id always comes from the authenticated record. Payloads do not name the runner.

There is no backend deduplication of status reports. A second report overwrites the record. A second `destroyed` or stopped-cell report after the record was deleted is 404, because the record is gone. The runner suppresses unchanged cell and volume reports locally. Release reports are sent on each transition.

A caller whose context is already cancelled does not start the write. A request that is still live behaves as before, including a disconnect after the write has started.

## Watch response

`GET /internal/watch?since=` waits up to 55 seconds. A newer revision returns 200 and a full `WatchResponse`. The same revision returns 204. Context cancellation returns 503 `Shutting down.` and never an empty 200. `since` is parsed as a base-10 int64. A bad value is treated as 0.

`snapshot` reads the revision and the records in one transaction. Cells whose service or release record is missing are skipped. A missing service on a release or runtime record fails the snapshot.

### Top level

| Field | Source |
|---|---|
| `revision` | current platform revision inside the snapshot transaction |
| `runner.id`, `runner.name`, `runner.pool_id`, `runner.jail_subnet` | the runner and its pool |
| `config` | `platform_config` for scopes `global` and `runner:{id}`. Keys prefixed `monitoring.` are omitted. Empty values are JSON `null`. Runner scope overrides global for the same key. |
| `runtimes` | runtime versions in this pool with status `queued`, `building`, `ready`, or `retired` |
| `releases` | releases assigned to this runner with status `queued`, `checking_out`, or `building` |
| `cells` | every cell assigned to this runner |
| `networks` | one entry per private network used by those cells |
| `volumes` | every volume assigned to this runner, attached or not |
| `quotas` | one repository cap per namespace that has a repo on this runner. Omitted when empty. |
| `repos` | services whose checkouts live here. Omitted when empty. |
| `drops` | release datasets marked `drop`. Omitted when empty. |

### Runtime version

`id`, `runtime` (runtime name), `version`, `status`, `definition_hash`, `snapshot`, `base_packages`, `packages`, `files`, `setup_commands`, `smoke_tests`, `built_by`. Package and file fields are raw JSON, or `null` when empty.

### Release

`id`, `service_id`, `service_name`, `namespace_id`, `log_account_id` (namespace `logs_account_id`, else 0), `repo_url`, `ref`, `source_filename`, `source_code`, `status`, `keep_paths` (volume mount paths).

When the release has a build script, also `build_script`, `root_dir`, `runtime_version_id`, `build_env`, `build_resources` (the service tier). `build_env` is `serviceEnv` for that service and release.

`clone_from` is set when the service's current release has a tree id, that tree is not this release, and this release is not that current release.

### Cell

`id`, `service_id`, `service_name`, `namespace_id`, `log_account_id`, `slot`, `desired_state`, `release_id`, `commit_sha`, `runtime_version_id`, `root_dir`, `entrypoint`, `port`, `health_path`, `placed_resources` (raw JSON or `null`), `network`, `volumes`, `application`, `tree_id`, `env`.

`tree_id` is the release dataset id, and is empty for an application runtime. `application` is the runtime's application flag.

`network` is set when the cell has a network with a parseable prefix. Fields are `id`, `name`, `vxlan_id`, `bits`, `address` (the cell's `network_address`).

`volumes` come from the cell's stored mounts. Each entry is `id`, `namespace_id` (the cell's namespace), `path`.

`env` is the runtime variables, then the service's env vars (secret values included), then platform variables, which win. Platform keys are `PORT` when the release port is greater than 0, `ANGEL_SERVICE_ID`, `ANGEL_SERVICE_NAME`, `ANGEL_RELEASE_VERSION`, `ANGEL_GIT_COMMIT`, `ANGEL_CELL_ID`, `ANGEL_CELL_SLOT`. A networked cell also gets `ANGEL_NETWORK` and `ANGEL_PRIVATE_IP`.

### Network DNS

`id`, `name`, `records`. Records map a service name to the addresses of its cells that are desired running, actual running, have `ready_at` set, and have a network address. Addresses are sorted. The same network is listed once per snapshot.

### Volume, repo, quota, drop

Volume: `id`, `namespace_id`, `size_mb`, `service_id`, `desired_state` (`present` or `deleted`).

Repo: `namespace_id`, `service_id`, `tree_id`, `application`. A repo is noted for each cell, for a `drop` release, for a queued, checking out, or building release, and for a ready release that is the service's current release. An application runtime clears `tree_id` and sets `application`.

Quota: `namespace_id`, `bytes`. One per distinct namespace among those repos. `bytes` comes from the namespace repo quota. A nil `bytes` means no cap. 0 means nothing is allowed.

Drop: `id` (release id), `namespace_id`, `service_id`, for releases on this runner whose dataset is `drop`.

## Reports

### Heartbeat

Body is `applied_revision` and optional `repo_usage` (namespace id to `{used, services}`).

Writes `last_heartbeat`, `applied_revision`, and `repo_usage` when the map is present. An omitted map does not clear a stored value. Status `registering` or `dead` becomes `ready`. Other statuses stay. Response is 200 `{"revision": <current>}`. A bad body is 400 `Invalid body.`

### Cell status

Body is `actual_state`, `ip`, `ready`, `restarts`, `last_exit_reason`. `actual_state` must be `pending`, `starting`, `running`, `stopping`, `stopped`, or `failed`. Otherwise 400 `Invalid status.`

Writes those fields. `ready` true sets `ready_at` once, when it was empty. `ready` false clears `ready_at`. Success is 204.

When desired state is `stopped` and actual state is `stopped`, the cell is deleted and `retireReleaseDatasets` runs for its service. `reconcileCells` always runs. `updateDeployments` errors are logged and still return 204.

### Release status

Body is `status`, `commit_sha`, `error`, `dataset_gone`.

`dataset_gone` with an empty status sets `dataset` to `gone` and leaves `status` unchanged. Success is 204.

Otherwise `status` must be `checking_out`, `building`, `ready`, or `failed`. Writes `status`, `error`, `commit_sha` when non-empty, `checked_out_at` when ready, and `dataset` `gone` when `dataset_gone` is set.

`failed` runs `retireReleaseDatasets`. The first transition into `building` adds the event "Checked out" plus the short commit, then "building", on deployments of this release that are still `checking_out`. `ready` calls `setRelease` so cells roll forward. `updateDeployments` errors are logged and still return 204.

### Runtime version status

Body is `status`, `freebsd_version`, `osversion`, `packages`, `size_bytes`, `audit`, `destroyed`. The runner sends a map, not a shared Go type. The backend type is `RuntimeVersionStatus` in the platform package.

`destroyed` is allowed only when the version is `retired`, and then the record is deleted. A destroy of any other status is 400 `This runtime version wasn't retired.`

Otherwise `status` must be `building`, `ready`, or `failed`. Writes `built_by` and `status`. `ready` also writes `freebsd_version`, `osversion`, `packages`, `size_bytes`, `audit`, and `built_at`, then `retireUnusedRuntimeVersions` runs. Success is 204.

### Volume status

Body is `status`, `used_bytes`, `error`, `destroyed`.

`destroyed` true is valid even when `status` is empty. It deletes the record only when `desired_state` is `deleted`. Otherwise 400 `This volume wasn't deleted.`

Any other report requires `status` `ready` or `failed`. Writes `status`, `used_bytes`, and `last_error`. Success is 204.

## File operations

Browser routes are unchanged: `POST /api/volumes/{id}/files`, `PUT /api/volumes/{id}/files/upload`, `POST /api/volumes/{id}/files/download`, `GET /api/volume-files/download/{ticket}`.

Dispatch still requires a runner heartbeat newer than the freshness window, a runner poll seen within 75 seconds, and fewer than 16 operations for that runner. Failures stay 503 for an unavailable runner, a stale poll, or shutdown, and 429 when the runner is at the cap.

The runner poll waits 50 seconds, stamps `seen`, and returns one unclaimed `FileOffer` (`id`, `volume`, `namespace`, `request`) or 204. Shutdown during the poll is 204, not an error. Client disconnect returns the context error.

`request` carries `op`, `path`, `destination`, `replace`, `revision`, `content`, `sort`, `desc`, `page`, `cursor`. Metadata ops are `list`, `read`, `write`, `mkdir`, `create`, `rename`, `move`, `copy`, `delete`. `upload` and `download` use the same offer and then the binary WebSocket. Text reads and writes stay at 2 MiB. Directory pages stay at 200 entries. Chunks stay at 32 KiB. Idle stays at 90 seconds.

The attach route rechecks authorization before handing the socket to the waiting browser request. The WebSocket framing is still `FileWire`.

## Shells

`POST /api/services/{id}/shell` still returns `{"ticket": ...}` or 404, 400, or 409.

The caller must be a namespace writer. The runtime shell must be an absolute path of at most 200 characters, with no `..`, using only letters, digits, and `/._-+`. The cell is the lowest slot that is desired and actual `running`. Workdir is `/srv` or `/srv/<root_dir>`. A second open shell for the service is 409 `A shell is already open for this service.` A ticket the console never uses expires after 30 seconds. The console has 20 seconds for the runner to attach. User input idle is 10 minutes. Output and heartbeats do not reset that idle timer.

The runner poll waits 50 seconds and returns `{id, cell, workdir, shell}` once the console is connected, or 204. A cancelled poll is 503 `Shutting down.`

The runner attach is still a raw WebSocket. Bytes are copied and not stored. One shell per service. Sessions are not replayed.
