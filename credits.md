# Credits running out

Not built. This is the direction from the discussion, so it can be picked up later. What the platform does today is under [Current behavior](#current-behavior).

Stored credits are ten-thousandths. The console divides by 10,000, so a stored `60` shows as 0.0060. Thresholds below are on the stored balance.

## Current behavior

Every five minutes the backend charges the namespaces whose fixed minute is now. That minute is chosen once, from 0, 5, 10, and so on through 55. One namespace might be charged at :15 and another at :50. The charge covers the past hour. VictoriaMetrics returns the average `angelcloud_service_cells` over that hour, one sample a minute, and only for the namespaces due now. The backend subtracts `cells × credits_per_hour`. A namespace is not charged twice in the same UTC hour. A tier priced `0`, a system namespace, and a tick with no `monitoring.datasource_url` are skipped. The query looks backward, so the hour that crosses zero has already been used. A tick the backend misses is not made up. That namespace waits until its minute next hour, and the missed hour is not billed.

The balance is allowed to go below zero. Nothing stops. Services, volumes and domains keep running. The console turns the balance amber when it would run out within 24 hours at the current rate, and red at or below zero, and tells the member to ask an administrator for more credits.

`cell_count` is the user's scale. Cells follow that count. Setting it to 0 stops the service and forgets how many cells they wanted. A new namespace starts at 0 credits.

## Direction

Stop the cells, and leave `cell_count` as the user set it. A namespace flag tells the cell reconcile to run zero cells while the stored balance is at or below zero. Runners already stop a cell whose desired state is stopped. The public hostname returns its usual 503. Volumes, releases, domains and environment stay. A database stops with its cell and comes back with its data.

The stop happens in that namespace's charge, after that hour is billed. If the job runs on time, later hours do not accrue, because stopped cells are recorded as 0. The debt is then at most about one hour of spend. A failed usage query must not skip the stop. The decision uses the stored balance, which is already known.

Adding credits starts them again. When the balance goes above zero, the flag clears and the cells reconcile back to the saved counts. That happens when the operator saves the balance, not at the next hour. If the grant is smaller than an hour of everything that was running, they run until the next charge and stop again.

While the balance is at or below zero, starting a service, raising the cell count, or creating one on a paid tier is refused. Scaling down, deleting, and editing settings still work. A tier priced `0` keeps running, so a free tier still works with an empty balance. A build may finish, and its cells wait for a positive balance. System namespaces are never charged and never stopped.

Enforcement stops every paid service in a namespace whose balance is still 0. Grant credits before turning it on.

## Still open

- Stop at or below zero, after the hour that crossed it, or stop earlier when the balance cannot cover the next hour. The earlier stop leaves a remainder that is too small to buy an hour.
- Whether a top-up should start every saved service on its own, which is the direction above, or wait for the member to start them.
- Whether a broke namespace may still build, or only edit and delete.
- How the console says a service was stopped for credits, so it does not look like the member scaled it to zero.
