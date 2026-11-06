# Credits

Stored credits are billionths of a dollar. The console divides by 1,000,000,000. The top bar and the settings balance round to two decimals, so a stored `1200000000` is $1.20. Per hour, per day, and per month keep six decimals and drop trailing zeros. Thresholds below are on the stored balance.

## Charging

Every five minutes the backend charges the namespaces whose fixed minute is now. That minute is chosen once, from 0, 5, 10, and so on through 55. One namespace might be charged at :15 and another at :50. The charge covers the past hour. VictoriaMetrics returns the average `angelcloud_service_cells` over that hour, one sample a minute, and only for the namespaces due now. The backend subtracts `cells × credits_per_hour`. It also subtracts storage, at two prices in billionths of a dollar per MB-hour. An MB is 1024² bytes. `storage.disk_per_mb_hour` covers the average of volumes with S3 off (`angelcloud_volume_used_bytes` with `storage_type` `disk`, bytes stored, not the reserved size) plus the repository average (`angelcloud_repo_used_bytes`, summed across runners). `storage.s3_per_mb_hour` covers the average of volumes with S3 on (`storage_type` `s3_private` or `s3_public`). Each total is rounded up to the next MB on its own, so 200 KB is 1 MB and an exact MB stays that MB. 0 or an unset key is free. A volume whose setting changes during the hour is charged for its time at each price. The averages divide by every minute in the hour, so a series that does not exist yet counts as zero. A volume created at :30 is about half an hour before that rounding. A namespace is not charged twice in the same UTC hour. A tier priced `0`, a system namespace, and a tick with no `monitoring.datasource_url` are skipped. The query looks backward, so the hour that crosses zero has already been used. A tick the backend misses is not made up. That namespace waits until its minute next hour, and the missed hour is not billed.

An operator can set `charge_credits` on one namespace. That runs the same charge immediately, ignoring its minute and whether this UTC hour was already charged, and the save stores the switch as false. Members cannot set it. A system namespace is still skipped. With no `monitoring.datasource_url`, the save is refused and the switch stays false.

## Starting and resizing

Creating a service, or raising its tier or cell count, needs the balance to cover one hour of every service that would then be running. The hour is the other running services plus this service's new price (`credits_per_hour` times cell count), plus storage at the bytes used now. A new service with no cell count counts as one.

A change that lowers this service's hourly price is always allowed, even when the namespace is already committed to more than it has. A free tier or a cell count of zero adds nothing. A move to another tier with the same price still has to fit. A save that does not change the tier or the cell count, including a deploy, does not look at the balance. A system namespace is not checked. Nothing is deducted at save time.

## Below zero

A balance of exactly zero keeps running. Below zero, a paid tier reconciles as zero cells. `cell_count` stays as the user set it, so the same scale comes back when the balance is zero or above. Runners stop a cell whose desired state is stopped. The public hostname returns its usual 503. Volumes, releases, domains, and environment stay. A database stops with its cell and comes back with its data. A tier priced `0` keeps running. A system namespace is never stopped.

The stop runs after each five-minute tick for every namespace already below zero, and immediately when an operator saves a balance that crosses that line. A failed usage query does not change the stored balance, so the stop still follows the balance. If a top-up is smaller than an hour of everything that was running, the cells start and the next charge stops them again.

The console shows **Out of credits** on a paid service whose cell count is above zero, so it does not look like the member scaled it to zero. The balance turns amber when it would run out within 24 hours, and red at or below zero.

A namespace below zero can still scale a service down, delete, edit settings, and build. The cells of a paid service wait until the balance is zero or above.
