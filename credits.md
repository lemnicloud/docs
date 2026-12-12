# Credits

Stored credits are billionths of a dollar. The console divides by 1,000,000,000. The top bar and the settings balance round to two decimals, so a stored `1200000000` is $1.20. Per hour, per day, and per month keep six decimals and drop trailing zeros. Thresholds below are on the stored balance.

## Monthly allowance

Set the global `platform_config` key `namespaces.monthly_allowance_credit` to a whole number of billionths of a dollar, for example `1000000000` for $1 per namespace per month. It starts at 0. A namespace's `monthly_allowance_credit` of 0 inherits the global setting, -1 disables the grant, and a positive number sets its own amount. Only operators can set the override. System namespaces are exempt.

The default applies to personal and shared namespaces, including shared namespaces created by members. The existing `namespaces.user_creation` setting controls whether members can create shared namespaces.

The `resetMonthlyAllowances` cron runs at midnight UTC on the first day of each month (`0 0 1 * *`). Every run replaces the remaining allowance with the configured grant. To reset allowances early, click **Run** next to the job under **Settings → Crons** in PocketBase. New namespaces and changes to the configured amount take effect the next time the job runs.

Charges use `allowance_credit` first, then `credits`. The grant pays outstanding debt first, and its remainder becomes the new monthly balance. The console and the spending checks use the combined balance. Gift codes add to the non-expiring `credits` balance.

## Charging

Every five minutes the backend charges the namespaces whose fixed minute is now. That minute is chosen once, from 0, 5, 10, and so on through 55. One namespace might be charged at :15 and another at :50. The charge covers the past hour. VictoriaMetrics returns the average `angelcloud_service_cells` over that hour, one sample a minute, and only for the namespaces due now. The backend subtracts `cells × credits_per_hour`. It also subtracts storage, at two prices in billionths of a dollar per MB-hour. An MB is 1024² bytes. `storage.disk_per_mb_hour` covers the average of volumes with S3 off (`angelcloud_volume_used_bytes` with `storage_type` `disk`, bytes stored, not the reserved size) plus the repository average (`angelcloud_repo_used_bytes`, summed across runners). `storage.s3_per_mb_hour` covers the average of volumes with S3 on (`storage_type` `s3_private` or `s3_public`). Each total is rounded up to the next MB on its own, so 200 KB is 1 MB and an exact MB stays that MB. 0 or an unset key is free. A volume whose setting changes during the hour is charged for its time at each price. The averages divide by every minute in the hour, so a series that does not exist yet counts as zero. A volume created at :30 is about half an hour before that rounding. A namespace is not charged twice in the same UTC hour. A tier priced `0`, a system namespace, and a tick with no `monitoring.datasource_url` are skipped. The query looks backward, so the hour that crosses zero has already been used. A tick the backend misses is not made up. That namespace waits until its minute next hour, and the missed hour is not billed.

An operator can set `charge_credits` on one namespace. That runs the same charge immediately, ignoring its minute and whether this UTC hour was already charged, and the save stores the switch as false. Members cannot set it. A system namespace is still skipped. With no `monitoring.datasource_url`, the save is refused and the switch stays false.

## Volume exports

A volume export is charged when its run finishes, not in the hourly charge. The cost is the run's uncompressed file data, `volume_backups.archived_bytes`, rounded up to the next MB, times `storage.export_per_mb`. 0 or an unset key is free. The cost is subtracted in the same transaction that marks the run `succeeded` or `failed`, and `charged` keeps it from being subtracted twice.

- **What counts:** regular-file content the archive reads from the snapshot. Tar headers, directories, links, compression, and transfer overhead don't. A sparse file counts at its logical size.
- **Restarts:** a runner restart starts the archive over. The run pays for the most any attempt archived, not the sum, so a restart is not charged twice.
- **Failed runs** pay for what they archived before failing.
- **Starting:** a new export, scheduled or **Run now**, needs a balance above zero. A refused run is recorded as failed with "Not enough credits to run this export." A run already going finishes and is charged, so the balance can go below zero by that run's cost. The five-minute tick then stops paid cells as usual.
- A system namespace is not charged or checked.

## Estimates

Namespace settings show:

- **Estimated compute hourly cost:** `credits_per_hour + ondemand_estimated_credits_per_hour`, split into compute (`credits_per_hour - storage_credits_per_hour + ondemand_estimated_credits_per_hour`) and storage (`storage_credits_per_hour`). `credits_per_hour` leaves out on-demand services. `ondemand_estimated_credits_per_hour` estimates each running on-demand service as one cell awake 25% of the time, the same share the new-service review uses, and is counted under compute. Billing still charges the minutes a cell is awake.
- **Estimated monthly cost:** the hourly estimate × 720 (compute, including on-demand, and storage for 30 days) plus scheduled exports. The console adds up every enabled `volume.export` schedule's runs in the next 30 days, from its cron expression, times its volume's cost per export at its current `logical_bytes` (or `live_used_bytes` before the runner reports it) and `export_per_mb` from `GET /api/platform/info`. Manual exports aren't in it.

Export estimates are worked out in the console, which parses cron the same way as the backend (`frontend/src/lib/cron.ts`). The backend supplies only the rate and sizes. Where exports are priced:

- **Schedule editor:** choosing **Volume export** shows an Export cost card with the data per export, the cost per export, the runs in the next 30 days, and the cost per month. A paused schedule counts no runs.
- **Landing page:** the volume slider shows the cost of one export of the data selected. The backend writes the rate on the volume block as `data-export-per-mb`.

The balance runway, the low-balance warning, and the top-bar tooltip use the same hourly estimate: `credits_per_hour + ondemand_estimated_credits_per_hour`. Exports are charged per run and are not spread into it.

## Starting and resizing

Creating a volume needs a balance above zero. A system namespace is not checked. Growing or attaching a volume does not look at the balance. A branch that makes new volumes follows the same rule.

Creating a service, or raising its tier or cell count, needs the balance to cover one hour of every service that would then be running. The hour is the other running services plus this service's new price (`credits_per_hour` times cell count), plus storage at the bytes used now. A new service with no cell count counts as one.

A change that lowers this service's hourly price is always allowed, even when the namespace is already committed to more than it has. A free tier or a cell count of zero adds nothing. A move to another tier with the same price still has to fit. A save that does not change the tier or the cell count, including a deploy, does not look at the balance. A system namespace is not checked. Nothing is deducted at save time.

## Below zero

A balance of exactly zero keeps running. Below zero, a paid tier reconciles as zero cells. `cell_count` stays as the user set it, so the same scale comes back when the balance is zero or above. Runners stop a cell whose desired state is stopped. The public hostname returns its usual 503. Volume records, releases, domains, and environment stay. A cell that is still running can still use a mounted volume. S3 and the console file manager still allow listing, metadata checks, and deletion. Uploads and downloads require a balance of zero or above. A database stops with its cell and comes back with its data. A tier priced `0` keeps running. A system namespace is never stopped, and its S3 and file manager stay open.

The stop runs after each five-minute tick for every namespace already below zero, and immediately when an operator saves a balance that crosses that line. A failed usage query does not change the stored balance, so the stop still follows the balance. If a top-up is smaller than an hour of everything that was running, the cells start and the next charge stops them again.

The console shows **Out of credits** on a paid service whose cell count is above zero, so it does not look like the member scaled it to zero. The balance turns amber when it would run out within 24 hours, and red at or below zero.

A namespace below zero can still scale a service down, delete, edit settings, and build. The cells of a paid service wait until the balance is zero or above.

## Codes

A gift card is a row in `credit_codes`. An operator creates it in PocketBase at `/_/`. `code` is 4 to 32 letters, digits, or dashes, and it is stored in capitals. `credits` is the amount added, in billionths of a dollar. `max_uses` is how many accounts can use it. Left empty, it is saved as 1. `active` has to be on. The same account can use a code once.

Redeeming adds the credit to the personal namespace. A shared namespace is not topped up. The console does this from Profile, and sign-up has an optional gift card. A link such as `/app/login?code=CODE#signup` opens sign-up with that code filled in. A code entered at sign-up is kept on `pending_code` and applied when the verification email is confirmed. A bad code does not stop confirmation. After that, Profile can redeem another gift card. An account that is not approved cannot redeem yet.

`POST /api/credits/redeem` with `{"code":"..."}` does the same for an approved user.
