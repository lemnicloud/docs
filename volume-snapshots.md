# Volume snapshots

Each volume has a **Snapshots** tab at
`/app/ns/<namespace>/storage/<volume-name>/snapshots`. Namespace readers can see
snapshot metadata. Approved namespace writers can create, restore, and delete
snapshots. These operations do not require S3 access. Creating and restoring
require a connected runner advertising `VOLUME_SNAPSHOTS`; deletion can queue
while a runner is offline. New work is refused for an overdrawn namespace;
metadata and deletion remain available. Restores follow the ordinary new-volume
positive-credit requirement as well.

## Capacity and billing

`limit_storage_mb` continues to limit the sum of configured volume capacities.
Volumes pending deletion keep their allocation until their runner confirms dataset
destruction. This prevents reusing capacity while the old data still occupies it.

On each runner, `volumes/<namespace>` has a ZFS `quota` equal to the sum of that
namespace's local configured volume capacities, including volumes pending deletion.
That parent quota counts live data, snapshots, and dataset metadata. Each volume's
`refquota` still caps its live dataset. The local allocations across runners add up
to the namespace allocation; free space on another runner cannot satisfy a local
write. Nothing is reserved physically up front.

The runner applies the parent quota before creating, resizing, or snapshotting
volumes. A failure is reported on the affected volumes, and new storage operations
are withheld until the quota can be applied. Snapshot deletions and volume
destruction can still make progress. Existing application writes are governed by
whatever quota ZFS last successfully applied. Lowering an operator limit does not
revoke existing allocations, matching other namespace limits.

Snapshots retain old blocks when live files are overwritten or deleted. Existing
snapshots can grow without a new snapshot request. At the parent quota, writes
needing more space fail; users can delete snapshots or grow a volume within the
namespace allocation. Manual snapshots are not automatically expired or deleted. Optional scheduled snapshot retention is described in [Scheduled jobs](scheduled-jobs.md).

The console's namespace and Storage meters show solid purple for live data,
striped purple for snapshot-retained storage, faint purple for unused allocated
capacity, and gray for unallocated namespace capacity. The tooltip gives the byte
breakdown and available allocated capacity. Usage is reported periodically, not
synchronously with every file write. The display sums per-volume usage; the parent
quota also includes its own filesystem metadata.

The runner exposes gauges with the existing namespace, service, volume, and storage
type labels:

| Metric | ZFS property |
|---|---|
| `angelcloud_volume_used_bytes` | `used`: total allocated volume storage |
| `angelcloud_volume_live_used_bytes` | `usedbydataset` |
| `angelcloud_volume_snapshot_used_bytes` | `usedbysnapshots` |

Billing continues to average `angelcloud_volume_used_bytes` over the hour at the
existing disk/S3 rate. Do not add snapshot bytes to that metric: they are already
included. Snapshot estimates in the console are a breakdown of the same charge,
based on current usage and a 720-hour month. Namespace usage responses include
`volume_snapshot_used_bytes`.

`usedbysnapshots` counts blocks retained collectively by all snapshots. Individual
snapshot `used` reports only space exclusive to that snapshot; those values cannot
be summed to calculate the snapshot bill. The deletion dialog describes that value
as currently exclusive space, which can change before deletion.

## Automatic snapshots

The Snapshots tab includes scheduling controls backed by the namespace’s general-purpose [scheduled jobs](scheduled-jobs.md) engine. Schedules support UTC cron expressions, pause/resume, manual runs, history, and optional retention. Keeping all snapshots is the default. Retention only removes completed snapshots owned by that schedule, and respects unfinished restores.

## Lifecycle and API

- `GET /api/volumes/{id}/snapshots` returns `items`, runner support, live and snapshot
  usage, and the current snapshot monthly cost estimate in USD.
- `POST /api/volumes/{id}/snapshots` accepts `{name}` (optional, at most 100
  characters) and returns the queued record with HTTP 202.
- `DELETE /api/volumes/{id}/snapshots/{snapshot}` queues destruction with HTTP 202.
- `POST /api/volumes/{id}/snapshots/{snapshot}/restore` accepts `{name, size_mb}`
  and returns a new pending volume with HTTP 202. Its size must be at least the
  source volume's configured capacity when the snapshot was requested.

The backend persists `volume_snapshots` records. Desired snapshots travel inside
each volume's runner state; their results and usage travel in volume status reports.
Regular users cannot mutate snapshot records or backend-owned volume fields through
the records API. Status reports are applied transactionally and checked against the
volume and runner assignment.

ZFS names are `volumes/<namespace>/<volume>@angelcloud-<snapshot-id>`; user-facing
names never form command arguments or filesystem paths. Creation and deletion are
idempotent across retries. Previously captured snapshots that disappear from disk
are reported failed instead of being recreated as a different recovery point.
Unknown on-disk snapshots are never deleted automatically.

Restore creates an independent file copy on the same runner and model, using the
existing restart-safe volume-copy state on the destination dataset. It starts from
the immutable snapshot, preserves filesystem metadata under the existing copy rules,
and excludes internal transfer files and `.zfs`. The new volume is not ready until
the copy completes. It has S3 off and no service attachment initially. A failed or
interrupted copy remains unavailable; a restart resumes a pending copy from scratch.

An unfinished restore blocks deletion of its source snapshot. The runner also locks
the source snapshot during a copy, without blocking writes to the live source
volume. Ready restored volumes have no ZFS clone dependency on the snapshot.
Deleting a source volume requires deleting all its snapshots first. Snapshots stay
on the same runner and pool; they do not provide off-machine replication.

The virtual `.zfs` directory is refused and omitted by the file browser and S3
filesystem operations, so historical files are not exposed as public objects.

## Validation

Run `go test ./...` in backend and runner, and `bun run build` in frontend.
The portable tests cover API permissions and lifecycle, capability gating, allocation
limits, restore/deletion dependencies, idempotent snapshot reconciliation, metrics,
namespace quota calculation, and reserved snapshot paths.

Actual quota enforcement, snapshot space, automount access, and independent restore
are tested by the opt-in `TestVolumeSnapshotsOnHost` in the runner. Use only a
throwaway ZFS pool as described in `encryptionhost_test.go`:

```sh
GOOS=freebsd GOARCH=amd64 go test -c -tags zfshost -o /tmp/agent.test ./internal/agent
# On the FreeBSD test host, as root:
ZFSHOST_POOL=actest ZFSHOST_IMAGE=/var/tmp/actest.img /tmp/agent.test -test.run '^TestVolumeSnapshotsOnHost$' -test.v
```

Upgrade the backend and runners together. Older runners do not advertise snapshot
support, so the backend refuses new create/restore requests until they reconnect
with the new runner binary. Existing volume behavior remains compatible.
