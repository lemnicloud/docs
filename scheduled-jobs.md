# Scheduled jobs

The PaaS has a namespace-scoped scheduler for recurring platform actions. Its first
handler is `volume.snapshot`. Cron parsing, persistence, dispatch, authorization,
overlap prevention and run history belong to the scheduler; snapshot creation,
completion and retention belong to the snapshot handler. This is separate from a
service that executes arbitrary commands on a schedule, which is not implemented.

## Console

**Scheduled jobs** in the namespace sidebar lists all schedules. A volume's **Snapshots**
tab embeds the same management component filtered to that volume. Namespace readers
can view schedules and history. Approved owners, admins and developers can create,
edit, pause, resume, run now and delete schedules.

Creation, editing, and run history have dedicated pages:

- `/app/ns/<namespace>/cron/new` creates a schedule. An optional `volume` query
  parameter preselects the volume when starting from its Snapshots tab.
- `/app/ns/<namespace>/cron/<job>` shows status, upcoming run, retention, the target,
  execution controls, and the latest run history.
- `/app/ns/<namespace>/cron/<job>/edit` edits an existing schedule.

The full-page editor follows service creation's collapsible steps: Task, Schedule,
Retention, and Review. One section is open at a time; completed sections show compact
summaries and can be reopened. Back/Next controls validate each section. Creation
and saving are available only on Review.

Hourly, daily, and weekly choices expose minute/time/day controls; custom cron is
available for advanced schedules. Upcoming runs appear alongside Schedule and Review.
The console works them out with `frontend/src/lib/cron.ts`, which follows the backend's
parser rules; the backend still validates the expression on save. A volume export also
shows its estimated cost per export and per month. Review also shows the configuration summary and
save controls. The layout reserves the same sidebar space as service creation and
stacks on smaller screens. Paused schedules label their preview accordingly.
Navigation warns before discarding unsaved changes. Deletion uses a confirmation
dialog; creation, editing, and history use dedicated pages.

Scheduling is UTC-only. The console has no timezone selector; time inputs, upcoming
runs, and run history are labeled UTC. The API defaults an omitted timezone to UTC
and rejects non-UTC values. Expressions use standard day-of-month OR
day-of-week behavior when both fields are restricted. Weekdays are 0–6 (Sunday is 0),
and named months/weekdays are supported. Seconds, `@every`, `@reboot` and inline
`TZ=`/`CRON_TZ=` are refused. The supported calendar macros are hourly, daily,
weekly, monthly and yearly (with midnight/annually aliases).

Pausing stops automatic dispatch and retention. Run now works while paused and does
not move the next automatic occurrence. Editing a schedule recomputes its next run
from the save time and makes the saving user its execution account. Changing the
action or target requires a new schedule. Deleting a schedule removes its history
but keeps snapshots and does not undo work already queued.

## Storage and execution

`scheduled_jobs` stores namespace, execution account (`run_as` and the API key that saved it in `run_as_key`), name, kind, target
id, cron expression, timezone, action configuration, enabled state, next run and
last-attempt summary. `scheduled_job_runs` stores the scheduled occurrence, start
and finish times, status, a copy of the action configuration, durable output id and
message. Both collections are readable through namespace tenant rules and locked
against ordinary record mutations; custom routes own writes.

PocketBase invokes one dispatcher every minute. It first observes running work,
then dispatches up to 100 due schedules in next-run order, then runs maintenance
for enabled schedules. Due work beyond that batch waits for the next minute. An
in-process mutex prevents overlapping scanner passes; SQLite transactions serialize
dispatch with job edits, manual runs, and other dispatchers.

A scheduled occurrence has a unique `(job, run_key)` key, based on its UTC due time.
The dispatcher reloads the job inside its transaction, checks that it is still
due and enabled, rechecks the execution account's approval and namespace write
access, and refuses overlapping active runs of that job. It commits the action's
queued effect, run record and next due time together. A job that is already active
gets a skipped occurrence. Manually started runs have their own random occurrence
keys and the same overlap rule.

After downtime, overdue intervals coalesce into one attempt, with the original due
time recorded; the next run is calculated after the current time. Missed intervals
are not replayed in a burst. UTC scheduling is unaffected by daylight-saving changes.

If action dispatch fails, its transaction rolls back its effects. A second
transaction records the failure and advances that same due slot, provided another
dispatcher has not already advanced or paused it. A runner unavailable at dispatch
is recorded as skipped. Other validation/authorization failures are failed runs.
The next scheduled occurrence remains eligible; there is no automatic replay of a
failed occurrence. An already queued snapshot continues through native runner
reconciliation, even if its original client or backend process disconnects.

Run status is `running`, `succeeded`, `failed` or `skipped`. Acceptance by the backend
is not completion. Polling follows the handler's durable output after restart.
Run ids, rather than timestamps, decide whether an older completion can update the
job's last-attempt summary. This avoids overwriting a newer attempt in the same
millisecond. Completed run history is retained for 30 days and pruned daily;
active runs are not expired automatically. Scheduler shutdown stops new scanner
passes and waits for the current pass before the database is closed.

## Automatic snapshots and retention

The snapshot handler calls the same queue function as manual snapshots. It checks
volume ownership, readiness, runner capability and namespace balance; S3 is not
required. Existing namespace quotas and total-byte storage billing apply without
new runner protocol changes.

Scheduled snapshots store text ownership markers `schedule_id` and `scheduled_run`.
They survive schedule/history deletion. An additional unique index on the nonempty
run marker prevents multiple snapshots belonging to one run. Names include the
schedule name and request time; ZFS dataset names still use generated snapshot ids.

The default configuration is `{ "keep_last": 0 }`: keep all snapshots. A positive
`keep_last` (up to 10000) keeps that many completed snapshots **from this schedule**.
Retention considers only ready snapshots that are not already being deleted,
ordered newest first. Manual snapshots, other schedules' snapshots, and pending or
failed captures are not removed. New captures do not displace a good recovery point
until they are ready. Space must therefore be available for a new capture before
retention can reclaim the oldest one.

Retention uses the same deletion guard as manual deletion. Older snapshots needed
by unfinished restores remain present; eligible older snapshots can still be
removed, and blocked deletion is retried on later enabled scans. The job's separate
`maintenance_error` surfaces that condition. Disabling a schedule or revoking its
execution account's permission stops retention as well as new automatic captures.
Keeping all snapshots imposes no automatic deletion policy.

A queued snapshot keeps its run active until it is ready. Transient runner errors
remain visible on that active run while the runner retries; later occurrences are
skipped rather than creating overlapping recovery points. Deleting the pending
snapshot resolves its run as failed on the next scan. Enabled snapshot schedules
must be paused or deleted before their source volume can be deleted; existing
snapshots must also be removed as described in [volume snapshots](volume-snapshots.md).

## API

The routes use namespace access levels, so a user session or API key can read or manage them. Write and delete require an approved principal. A schedule saved by a key stores that key as its execution principal.

- `GET /api/namespaces/{id}/scheduled-jobs`: list schedules.
- `GET /api/namespaces/{id}/scheduled-jobs/{job}`: fetch one schedule.
- `POST /api/namespaces/{id}/scheduled-jobs`: create a schedule.
- `PUT /api/namespaces/{id}/scheduled-jobs/{job}`: replace editable settings.
- `DELETE /api/namespaces/{id}/scheduled-jobs/{job}`: delete schedule and history.
- `POST /api/namespaces/{id}/scheduled-jobs/{job}/run`: attempt a manual run; HTTP 202
  returns the run record, which may already be failed or skipped.
- `GET /api/namespaces/{id}/scheduled-jobs/{job}/runs`: newest 50 runs.

Create/update body:

```json
{
  "name": "Nightly data snapshot",
  "kind": "volume.snapshot",
  "target_id": "<volume-id>",
  "expression": "0 0 * * *",
  "timezone": "UTC",
  "enabled": true,
  "config": { "keep_last": 0 }
}
```

Each route checks namespace access; targets must belong to that namespace. The
server owns execution account, scheduling timestamps, occurrence keys and result
fields. Writers cannot forge these through the records API. A manual run rechecks
its requester inside the dispatch transaction, and every dispatch also rechecks the
saved execution account. Saving a schedule as another approved writer transfers
future execution authority to that writer.

## Adding a job type

Implement `scheduledJobHandler` in a separate action file. The scheduler calls validation on save and again inside each dispatch transaction:

- `Validate(app, job)` checks target ownership and typed action configuration.
- `Start(app, job, run, now)` creates durable work and returns its output id. It runs
  inside the dispatch transaction: **no network calls or long-running execution**.
- `Poll(app, run)` observes that durable output and returns actual progress.

An optional `scheduledJobMaintainer` implements `Maintain(app, job)` for recurring
cleanup. Maintenance must respect the job's scope and should be idempotent. Return
database errors so its transaction rolls back; expected blocked cleanup can be
stored as `maintenance_error` while other safe cleanup commits.

Register the handler by kind in `Platform.scheduledHandlers`. No scheduling loop,
cron logic, run-history schema or runner protocol change is required for another
backend action. A handler needing a new kind of runner execution must provide its
own durable task representation and typed runner protocol; it must not execute the
work inside `Start`. Store references to secrets, not plaintext credentials, in
job configuration and history. Add the action's target/configuration controls in
the console editor. The generic list, run controls and history can be reused.

## Validation

`scheduled_jobs_test.go` covers a second test-only handler, concurrent slot claims,
restart recovery, rollback after a queued effect, missed intervals, UTC execution and rejection of non-UTC zones, actual snapshot completion, overlap prevention, revoked execution authority,
retention ownership, restore guards, pause behavior, API access and target isolation.
The detail tests also verify reader access and namespace isolation.
Existing snapshot lifecycle tests exercise the shared manual/scheduled helpers.

Run backend tests and the frontend production build. UTC execution does not require
host timezone data.
Only the backend and console change; snapshot execution continues through the
existing runner reconciliation and quota enforcement.
