# Volume export transfer plan

Status: implemented. Price `storage.export_per_mb` = 10000 (about $0.01 per GB of file data).

## Goal

Exports are free today, so a namespace with a small balance can export a volume every hour at no cost. This plan bills each export and measures it:

- **Billing.** Each run is charged for the file data it archives, and a namespace at or below zero can't start one.
- **History.** Run history shows the billed size per run.
- **Monitoring.** Runner Prometheus counters for archived data and actual egress, in the same style as the S3 payload counters.

## Billed unit: archived file data

A run is billed for the **uncompressed file content** it reads from the snapshot into the archive: the sum of the regular files' sizes, as `backup.Archive` copies them (`io.CopyN(tarWriter, file, info.Size())`).

- **Predictable.** It depends only on the snapshot's contents, not on how well they compress. The same data costs the same every time, and the console can estimate a run before it starts.
- **Not counted:** tar headers, directories, symbolic links, excluded entries (`.zfs`, `._angelcloud*`, devices, sockets, FIFOs), compression output, and HTTP or TLS overhead.
- **Sparse files** count at their logical size, because the archive reads them in full.

The compressed bytes sent to the destination are still measured for monitoring (actual egress), but they are not billed.

## What exists today

`volume_backups.bytes` is the compressed archive size Google Drive reports at the end (`backend/backup/googledrive/drive.go:200`, stored at `backend/internal/platform/scheduled_backups.go:158`). It is 0 for a failed run, and the uncompressed size isn't recorded anywhere. `bytes` keeps its meaning (the remote file size). The billed figure is a new field.

## Counting point

`backup.Run` and `backup.Archive` take an optional `observe func(n int64)`. `Archive` calls it with each regular file's bytes as they are copied into the tar writer. The provider (Google Drive) is not involved, so another destination is billed the same way.

A `Find` hit (the file already exists after a restart) reads nothing and reports nothing new.

## Attempts

A runner restart starts the archive over from the same snapshot. A restart is the platform's fault, so the member pays for the snapshot's data once, not once per attempt:

- **Billed bytes for a run = the most any single attempt archived**, not the sum.
- A successful run is billed exactly its snapshot's file data.
- A failed run is billed for how far its furthest attempt got, which never exceeds the snapshot's file data.

## Per-run record

New `volume_backups` fields:

| Field | Type | Meaning |
|---|---|---|
| `archived_bytes` | number | Billed bytes: the furthest attempt's archived file data. Shown to members |
| `charged` | bool, hidden | Set once the run has been charged |

The runner reports progress in `VolumeBackupStatus` on every reconcile, not only at the end:

```proto
message VolumeBackupStatus {
  // existing: status, file_id, bytes, error
  int64 archived = 5;  // uncompressed file bytes archived by the current attempt, monotonic
}
```

`applyBackupStatus` sets `archived_bytes = max(archived_bytes, reported)`. Because a report states a total rather than a delta, duplicate, reordered, or restarted reports can't double-count, and no attempt identity is needed. A report after the run is `succeeded` or `failed` is ignored, as today. A `failed` result must also carry `archived`. Today's runner zeroes everything on failure.

If a failed run's last report arrives before its final bytes, the run is billed slightly less. Successful runs report the full figure with their result.

## Billing

- **Price:** a new operator-defined key, `storage.export_per_mb`, in billionths of a dollar per MB (1024² bytes) of archived data, read the same way as `storage.disk_per_mb_hour`. 0 or unset is free. No default value is shipped.
- **When:** at the run's end, in the same transaction as `applyBackupStatus` moving it to `succeeded` or `failed`. It rounds `archived_bytes` up to the next MB, subtracts the cost from the namespace balance, and sets `charged`. The terminal transition happens once, and `charged` guards against a second charge. It is not left to the hourly tick, because a namespace could otherwise keep starting exports for up to an hour after its balance ran out.
- **Exempt:** system namespaces, as today.

Billing reads the record, not VictoriaMetrics, so it doesn't depend on scrape coverage or runner uptime.

## Balance gate

- A new export, scheduled or **Run now**, needs a balance above zero, like creating a volume. A system namespace is not checked.
- The scheduler records a refused scheduled occurrence as a failed run with a member-facing message ("Not enough credits to run this export."), takes no snapshot, and moves on to the next occurrence. **Run now** returns the same message.
- An export already running when the balance drops below zero finishes and is charged. The balance can go below zero by at most that run's cost, the same as hourly charges.
- With the gate and the charge at completion, an hourly export from a small balance runs until the balance is gone and then stops until a top-up. Export frequency needs no separate limit for billing purposes.

## Estimate

An export's estimated cost is the volume's current file data times the price, rounded up to the next MB like the charge. ZFS `logicalreferenced` of the volume dataset is close to the archived size: it is uncompressed and excludes snapshots.

- **Source:** runners add `logicalreferenced` to the volume space they already read (`zfs get used,usedbysnapshots,usedbydataset,…`) and report it in `VolumeStatus` as `logical_bytes`, next to `used_bytes`, `snapshot_used_bytes` and `live_used_bytes`. The backend stores it on the volume record (`volumes.logical_bytes`, a backend-owned field like the others). Until a runner reports it, the estimate falls back to `live_used_bytes`.
- **Calculated in the console.** The backend supplies the price (`export_per_mb` in `GET /api/platform/info`) and sizes (`volumes.logical_bytes`). The console parses cron with the same rules as the backend (`frontend/src/lib/cron.ts`), which also replaces the backend's former schedule preview endpoint.
- **Per run:** the schedule editor's Export cost card shows the data per export and the cost per export.
- **Per month:** the same card shows the runs in the next 30 days and their cost. Settings → Billing adds up every enabled export schedule in the namespace the same way. Disabled schedules and an unset or 0 price give 0.
- **Landing:** the volume slider prices one export of the data selected, from `data-export-per-mb` on the volume block.
- The console labels both as estimates, because files and schedules change.

## Monitoring counters

Runner `/metrics`:

```text
# TYPE angelcloud_volume_export_archived_bytes_total counter
angelcloud_volume_export_archived_bytes_total{namespace_id="…",volume_id="…",destination="google_drive"} 123
# TYPE angelcloud_volume_export_transmit_bytes_total counter
angelcloud_volume_export_transmit_bytes_total{namespace_id="…",volume_id="…",destination="google_drive"} 45
```

- **Archived** counts uncompressed file bytes on every attempt, restarts included, so it shows the work runners actually do.
- **Transmit** counts compressed bytes the destination acknowledged, which is actual egress. The Drive upload loop reports a chunk after the 308 that acknowledges it or after the final 200/201.
- **Labels:** `namespace_id` is needed for the Grafana `extra_label` tenant filter. `volume_id` gives per-volume panels. `destination` identifies the provider. There are no schedule, run, file, or account labels.
- **State:** atomics in a `sync.Map`, next to `storageServer.counters`. A volume that leaves the snapshot drops its series.
- **Resets:** process-local, reset on runner restart. Queries use `increase` and `rate`, summed across runners. These counters are not used for billing.

## Console

Namespace **Settings → Billing** today shows **Hourly cost** and **Estimated monthly cost**, both split into compute and storage. They become:

| Card | Value | Breakdown |
|---|---|---|
| **Estimated compute hourly cost** | `credits_per_hour` | Compute, Storage |
| **Estimated monthly cost** | `credits_per_hour × 720` plus scheduled exports over 30 days, added up in the console | Compute, Storage, Exports |

- The monthly card covers 30 days from now: compute and storage at current usage, plus every scheduled export expected in that period at current volume sizes.
- The footnote reads: "Monthly estimate covers the next 30 days at current usage, including scheduled volume exports at current volume sizes. Manual exports are billed when they run."
- The balance runway ("About 3 days at current usage") and the top-bar tooltip keep using the hourly rate of compute and storage, as charged. Exports are charged per run and aren't spread into it.

Elsewhere:

- **Run history:** shows **Data exported** (the billed `archived_bytes`) and the archive size.
- **Schedule editor:** shows the estimated cost per run.
- **Refused runs:** show "Not enough credits to run this export."
- Copy describes data and cost only, never runner or attempt internals.

## Rollout

1. Runner: report `archived` and the volume's `logical_bytes`, and expose the two counters. Older backends ignore the new proto fields.
2. Backend: migration for the fields (`volume_backups.archived_bytes`, `charged`, `volumes.logical_bytes`), the max fold, the price key, the charge at run completion, the balance gate in the scheduler and **Run now**, and the export rate in platform info and on the landing volume block.
3. Console: the billing cards, run-history field, per-run estimate, refused-run message.
4. Docs: `volume-backups.md`, `monitoring.md` (queries), `architecture.md` (runner exporter table), `credits.md` (price key and charge), `collections.md`.

Runs from runners that don't report `archived` stay at 0 and cost nothing, so runners must be updated before the price is set.

## Open questions

- The runner has two export slots shared by every namespace (`runner/internal/agent/volume_backups.go:34`). Several frequent schedules from one namespace can delay others' exports. That is fairness, not billing, and is left for a separate change.
- Whether `Find` hits after a restart should be distinguished in history ("already uploaded").
- Whether S3 egress should eventually be billed. Its counters are monitoring-only today.
