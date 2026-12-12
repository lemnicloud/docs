# On-demand cells

Status: built. Backend, runner and kproxy, December 2026.

On-demand is a scale setting, not a separate toggle. In the cell stepper it is the step between `0` and `1`:

`0` ↔ **On-demand** ↔ `1` ↔ `2` ↔ …

The stepper still starts at `1`. Plus moves to `2`. Minus from `1` shows **On-demand**. Minus again is `0`, which stays a manual scale-to-zero.

A service set to On-demand keeps `desired_state` `running` and `cell_count` `1`. The platform destroys its cell after a global idle timeout and creates it again when the first public HTTP request arrives or a new deployment activates a release. Compute is billed only while a cell is allocated. Storage is billed as today.

This is the v1 design. It is written against the current code in `backend/`, `kproxy/`, `runner/`, `frontend/`, `runtimes/`, and `user-docs/`.

## Goals

- Public web services whose runtime has `ondemand` set can be scaled to On-demand.
- Sleep uses the existing stop path: the cell is destroyed, `/tmp` is not preserved, volumes and releases stay.
- A public HTTP request wakes the service at the edge (`kproxy`). A new deployment, Console Shell, or service operation also wakes it. Concurrent requests for the same service share one wake.
- The first request is held until the cell is ready or a global wake timeout expires.
- Compute billing follows allocated cells, including short wakes, and does not charge a sleeping service as if it were always on.
- Manual stop (`desired_state` `stopped`), scale-to-zero (`cell_count` `0`), and a namespace below zero stay hard stops and are not wakeable.

## Non-goals

v1 does not include:

- On-demand for `worker` or `private` services. There is no public route to intercept, and private DNS already drops cells whose `desired_state` is not `running` (`runner/internal/agent/networks.go`).
- More than one on-demand cell. The stepper places On-demand only between `0` and `1`.
- RAM suspend or bhyve-style freeze. Recreate is the cell lifecycle that already exists.
- Per-service idle or wake timeouts. Timeouts are global `platform_config` keys.
- A TCP or `.internal` wake proxy.
- Changing storage billing, volume export billing, or the five-minute credit tick.

## Data model

### `runtimes.ondemand`

Add a bool field `ondemand` to the `runtimes` collection, default `false`. It is a catalog and onboarding field, not part of the template: `definitionHash` in `backend/internal/platform/runtimes.go` only hashes `base_packages`, `packages`, `files`, and `setup_commands`, so flipping it does not queue a runtime build.

Add `ondemand` to:

- `runtimes/runtime.py` `FIELDS` (alongside `min_cpu`, `private`, `required_mount_path`)
- each catalog `runtime.json` under the `runtime` object
- `GET /api/platform/models` (`backend/internal/platform/models.go` `ModelRuntime`)
- `docs/collections.md` on `runtimes`, in the list of fields that do not affect the template

A base runtime must leave it unset or false, like the other service-facing fields in `baseExtraField`.

Catalog values for the current runtimes:

| Runtime | `ondemand` | Reason |
| --- | --- | --- |
| `bun`, `go`, `node-24`, `php-8`, `php-8-apache`, `python-3` | `true` | Language runtimes used for public web services |
| `pocketbase`, `pocketid`, `vaultwarden`, `wordpress` | `true` | Public HTTP applications (`application` true, `private` false) |
| `mariadb`, `postgresql` | `false` | Private applications (`private` true, service `type` is forced to `private`) |
| `none` | `false` | Blank jail, not a web runtime |
| `base-15-1-r9` | `false` | Base, not selectable |

Capability on the runtime is not enough to show or accept On-demand. The service must also be `type` `web`. A Node worker (`type` `worker`) skips the On-demand step even though `node-24.ondemand` is true. An application's `type` is already forced from `runtime.application` and `runtime.private` in `backend/internal/platform/services.go`.

`runtimes.ondemand` only gates turning On-demand on. If an operator later turns it off, services already set to On-demand keep sleeping and waking. Neither `Wake` nor `wakeable` re-checks the runtime.

### `platform_config`

Add two global numeric keys, read with the existing `configNumber` helper in `backend/internal/platform/limits.go`. Unset means the default in the last column. Values must be whole numbers of seconds, greater than zero. Scope is `global` only, validated on save in `backend/internal/platform/config.go`. They are not sent to runners (`runnerConfigKey` should exclude the `ondemand.` prefix, like `auth.` and `monitoring.`). They are sent to `kproxy` in the edge snapshot (add them to `edgePlatformConfigKeys` in `backend/internal/platform/edges.go`, and to `Snapshot` in `kproxy/proto/edge.proto` / `backend/api/edge/v1/edge.proto`, for example `ondemand_idle_timeout_sec` and `ondemand_wake_timeout_sec`). Changing either key bumps the edge snapshot so every edge picks up the new values.

| Key | Meaning | Default |
| --- | --- | --- |
| `ondemand.idle_timeout_sec` | With no in-flight requests or WebSockets, `kproxy` asks the backend to sleep the service | `300` (5 minutes) |
| `ondemand.wake_timeout_sec` | How long `kproxy` holds the first request waiting for an upstream | `60` |

`ondemand.wake_timeout_sec` must stay under Cloudflare's default 100-second origin timeout. 60 seconds leaves time to proxy the held request after the cell becomes ready. Seed the two keys with a migration, the same way `namespaces.limit_build_seconds` and the storage prices are seeded.

The shortest billed awake window is not a config key. It is a backend constant, set to one minute to match the one-minute step already hardcoded in the charge query (`[1h:1m]` in `backend/internal/platform/credits.go`). Put it beside `serviceCellZeroFor` in `backend/internal/platform/service_cells.go`, and reuse it in the metric hold and its tests:

```go
// How long a series stays at 0 after its cells are gone. avg_over_time ignores
// gaps, so a series that disappears is still billed at its last value.
const serviceCellZeroFor = time.Hour

// onDemandMinBillWindow is the shortest billed awake window for an on-demand
// service. It matches the one-minute step in the credits query.
const onDemandMinBillWindow = time.Minute
```

These defaults are recorded under [Decisions](#decisions).

### `services`: how `0` ↔ On-demand ↔ `1` is stored

Do not use a sentinel `cell_count` such as `-1`, and do not overload `cell_count` `0`.

`cell_count` is a number field, 0 to 100, default 1 (`backend/internal/migrations/1762100000_cells.go`). On create, a missing or zero `cell_count` is rewritten to `1` (`backend/internal/platform/services.go`). `0` already means scale to zero. Limits, credit checks, Stay Current, and the console all treat `cell_count >= 0` as the configured replica count. A sentinel would break those paths and the OpenAPI schema.

Add one user field, `ondemand`, next to the existing ones:

| Field | Who writes it | Meaning |
| --- | --- | --- |
| `cell_count` | User | How many cells to run when the service is always on, or `0` to scale to zero. Always `1` when `ondemand` is true |
| `ondemand` | User | Bool, default `false`. The On-demand step |
| `desired_state` | User | Unchanged: `running` or `stopped`. A stopped service is not wakeable, but keeps `ondemand` |

Mapping from the stepper:

| Stepper | `ondemand` | `cell_count` | `desired_state` |
| --- | --- | --- | --- |
| `0` | `false` | `0` | `running` (unchanged; this is already scale-to-zero) |
| **On-demand** | `true` | `1` | `running` |
| `1` | `false` | `1` | `running` |
| `2` or more | `false` | that number | `running` |

Validation on `services` (`OnRecordValidate`):

- `ondemand` may be true only when the service `type` is `web` and `cell_count` is `1`.
- Turning `ondemand` from false to true also requires the runtime to have `ondemand`. Later saves do not re-check the runtime (see [`runtimes.ondemand`](#runtimesondemand)).
- Setting `ondemand` true with `cell_count` other than `1` is rejected on `cell_count`. The console stepper clears `ondemand` itself when it moves to `2` or `0`, so it never sends that combination.
- `desired_state` `stopped` keeps `ondemand`, the same way a stop keeps `cell_count`. A stopped service is not wakeable. Starting it again returns it to On-demand, sleeping until the next request or deployment, not to an always-on cell.
- A volume still caps `cell_count` at 1. On-demand is allowed on a one-cell volume service.

`checkServiceCredits` and `checkServiceLimits` must treat a new service that omits `cell_count` as one cell, as they do today, and must see `ondemand` as a change that can require a one-hour credit check.

### Runtime state: sleeping, waking, awake

Do not extend `desired_state`. That field is the user's intent. Sleeping is still `running`.

Do not store `last_request_at` on the service. Traffic must not write SQLite. The idle timer lives in `kproxy` memory. The backend writes a service row only on a real state change: enabling or disabling On-demand, activating a release, accepting a wake, or accepting a sleep.

Add one backend-only field on `services`, hidden from record create and update requests (the same pattern as `release` and `env_version` in `backendFields`):

| Field | Type | Meaning |
| --- | --- | --- |
| `waking_since` | date | Set when a wake is accepted, including by activating a new release. Cleared when a cell reaches `ready_at`, or when the wake fails or passes its deadline (see [Failed wakes](#failed-wakes)) |

The console and API derive status the same way `serviceHealth` in `frontend/src/components/status.tsx` already derives Ready, Stopped, and Below zero. Rows are checked in order and the first match wins:

| Condition | Status |
| --- | --- |
| Namespace below zero, paid tier, `cell_count > 0` | Below zero (unchanged) |
| `desired_state` `stopped` or `cell_count` `0` | Stopped (unchanged) |
| A healthy cell with `ready_at` | Ready (awake). This includes an awake service in the middle of a rollout, whose new cell is still `pending` |
| `ondemand`, and `waking_since` set or a cell is `starting` / `pending` | **Waking** |
| `ondemand`, no allocated cell, `waking_since` empty | **Sleeping** |

No new `cells.actual_state` value is needed. A sleeping service has no cell row, because `applyCellStatus` already deletes a cell once the runner reports `desired_state` `stopped` and `actual_state` `stopped`.

## Lifecycle

### Create or switch to On-demand

1. The console or API writes `ondemand: true` and `cell_count: 1`.
2. Hooks reject the save unless the runtime and service type allow it, the namespace limits have room for one cell of this tier, and the balance covers one hour of this cell plus the namespace's other always-on compute and storage (`checkServiceCredits` / `checkServiceLimits`).
3. On-demand reserves one cell of CPU and memory against namespace limits even while sleeping, so a later wake cannot overshoot the cap. It does not add a 24/7 compute line to the estimated hourly spend. See [Billing](#angelcloud_service_cells-and-billing).
4. If the service already has a running cell (switching from `1` to On-demand), keep that cell. The next edge snapshot marks the route `wakeable` and still has an upstream, and `kproxy` starts a fresh idle timer for that service. If there is no cell yet (a new service that has not deployed, or a deploy that finished while stopped), leave it sleeping: `reconcileCells` must not create a cell until a wake, a new deployment, or a Console Shell wake.

`reconcileCells` in `backend/internal/platform/deploy.go` today sets `count` from `cell_count`, then forces `count` to `0` when `desired_state` is not `running`, the namespace is overdrawn on a paid tier, or a volume copy is still running. For an on-demand service, `count` is `1` while `waking_since` is set **or** the service still has a cell with `desired_state` `running` (it is awake), and `0` otherwise. The hard-stop rules above still force `0` after that. The second condition keeps rollouts working on an awake service: `waking_since` was cleared when the cell became ready, so a deploy, env, tier, network, or mount change must still see `count` `1`. Only then can it create the replacement cell instead of retiring the running one under `slot >= count`.

`reconcileCells` never puts an on-demand service to sleep on its own. Sleep is a direct retire write (`desired_state` `stopped` on the service's running cells), made by an accepted `ReportIdle` or by [failed-wake cleanup](#failed-wakes). After that write the service has no running cell and no `waking_since`, so the next `reconcileCells` sees `count` `0` and creates nothing.

`OnRecordAfterUpdateSuccess("services")` already calls `reconcileCells`. That path must honour the new rule, or switching to On-demand on a sleeping new service would immediately start a cell.

### Sleep after idle

`kproxy` owns the idle timer. There is no periodic activity flush and no backend cron that polls SQLite for stale request timestamps.

1. For each awake on-demand service (`wakeable` with at least one upstream), `kproxy` keeps an in-memory record: a count of in-flight HTTP requests and upgraded connections (WebSockets), and a timer. The count goes up when a request that passed Anubis and CrowdSec/AppSec is sent upstream, or when a wake hold starts, and down when that request or connection finishes. Health of the edge itself is not activity. Domain probe routes (`response_status != 0`) and HTTP-to-HTTPS redirects do not count, and they already return before the empty-upstream branch in `kproxy/src/proxy.rs`.
2. The timer uses `ondemand_idle_timeout_sec` from the current snapshot. It starts or resets when the in-flight count returns to zero. A new snapshot that first shows an upstream on a `wakeable` route (switching from `1` to On-demand, a completed wake, or an edge restart) also starts a fresh timer, so a just-woken or just-converted service is not slept immediately.
3. When the timer fires with the count still at zero, `kproxy` calls a unary `ReportIdle` RPC with that `edge_id` and `service_id`. It is not piggybacked on `Report`, which only runs after a snapshot apply.
4. While that `ReportIdle` call is outstanding, `kproxy` holds new requests for the service instead of proxying them, because the cell may be about to stop. On `ignored` it proxies the held requests as usual and resets the idle timer. On `accepted` it removes the route's upstreams from its own state at once, without waiting for the next snapshot, and handles the held requests and any later ones as a [wake](#wake-on-the-first-request). No request is sent to a jail that is shutting down.
5. The backend `ReportIdle` handler is a guard, not a second timer. It ignores the sleep, with no cell change, when: the service is no longer on-demand or no longer running; `waking_since` is set; a Console Shell session is open for the service (`shellHub` is already in memory); a service operation is running on the service; or a cell became ready within a short in-memory grace (a few seconds is enough) so a stale idle report cannot race a just-finished wake. On `ignored`, `kproxy` resets its idle timer and will try again after another idle window.
6. On accept, the backend sets `desired_state` `stopped` on the service's running cells, the same retire write `reconcileCells` uses. The runner stops the jail in the background. `applyCellStatus` deletes the row when the runner reports stopped. `/tmp` is gone. Volumes, the release, env, and domains stay. This is a state-transition write, not a traffic write.
7. The next edge snapshot keeps the service's routes and certificates, with empty `upstreams` and `wakeable` true, as long as the service remains eligible. Today `renderKproxySnapshot` in `backend/internal/platform/kproxy.go` already emits a route for every `type` `web` service, including stopped ones, so sleeping services stay reachable at the edge. `kproxy` drops the in-memory timer once the route has no upstreams.
8. `angelcloud_service_cells` drops to 0 once the cell is no longer `desired_state` `running`. See [Billing](#angelcloud_service_cells-and-billing) for the minimum charge.

If `kproxy` restarts, it starts fresh idle timers for currently ready on-demand routes in the snapshot it receives. Those services get a full idle window after the restart, and are not slept just because the edge process came back.

v1 has a single edge per region: the backend accepts a sleep only when exactly one authenticated edge serves the service's region, and a region offers On-demand (`ondemand_available` in `GET /api/platform/regions`) only then. Edges in other regions don't count, since they never serve the service. See [regions.md](regions.md#on-demand). If more `kproxy` instances are added to a region later, the backend keeps an in-memory map of which connected edges have reported idle for a service (zero SQLite writes). It sleeps only once every connected edge that serves that service has reported idle. An edge that sees a new request after reporting idle clears its flag with a small unary call (still no SQLite). A disconnected edge is dropped from the map so it cannot block sleep.

A wake that arrives while the previous jail is still stopping creates the new cell at once when the service has no volume. With a volume it waits: `reconcileCells` already skips a new exclusive-volume cell while an old cell still holds the mounts, and the runner refuses to start a cell whose previous jail is still `Stopping`. A VNET jail that ignores `SIGTERM` can linger as "dying" for about a minute (`runner/internal/agent/cells.go`). That delay is part of a cold start after a tight sleep/wake bounce.

### Wake on the first request

The interesting path is in `kproxy` `request_filter`, after Anubis and `protect_service`, where empty `upstreams` currently return the unavailable page (`503`).

1. If the route has empty `upstreams` and is not `wakeable`, keep today's `503` unavailable page (manual stop, scale-to-zero, below zero, never deployed).
2. If it is `wakeable`, start or join a per-`service_id` singleflight. Call a new backend RPC `Wake`.
3. The backend `Wake` handler:
   - Rejects unless the service is `type` `web`, `ondemand`, `desired_state` `running`, `cell_count` `1`, and has a current ready release. It does not re-check the runtime's `ondemand`.
   - Uses the same balance rule as an always-on cell, not a one-hour credit check: a paid tier is rejected only while the namespace is below zero (`namespaceOverdrawn`), and a free tier or system namespace always wakes. The one-hour cover applies when On-demand is turned on, not on every wake, so a low but positive balance does not take an on-demand service down before an always-on one.
   - Sets `waking_since` if empty (idempotent if a wake is already in flight).
   - Calls `reconcileCells`, which creates slot `0` for the current release, tier, network, and mounts, `desired_state` `running`, `actual_state` `pending`.
   - Returns `accepted` (or `ready` if a cell already has `ready_at`).
4. The runner starts the jail. Starts are still one at a time per reconcile pass. Health today waits 5 seconds (`waitHealthy(..., 5*time.Second)` in `runner/internal/agent/cells.go`); if the process is not listening yet, the next check waits for `resyncEvery` (15 seconds) in `runner/internal/agent/agent.go`. Tighten this for wake latency: keep polling a just-started web cell in the background and report `ready_at` as soon as the port accepts a connection, without waiting for the 15-second resync.
5. `applyCellStatus` sets `ready_at`. `edgeConfigFields` already watches `cells.ready_at`, so `Watch` pushes a snapshot with the new upstream. `edgeConfigFields["services"]` currently omits the fields `wakeable` depends on. Add `ondemand`, `desired_state`, `cell_count`, and `release`, because a sleeping service may have no cell row to change when it becomes or stops being wakeable. A namespace bumps the snapshot only when it crosses into or out of overdrawn, not on every `credits` change: the five-minute charge rewrites `credits` for every billed namespace. `Watch` already re-renders at least every 30 seconds, which bounds the delay.
6. `kproxy` holds the original request until the applied snapshot has an upstream for that route, or `ondemand.wake_timeout_sec` elapses. Then it proxies as usual (least-connections, 2-second connect timeout, 60-second read/write). On timeout it returns `503` with `Retry-After` and the unavailable page. The backend cleans up the wake on its own (see [Failed wakes](#failed-wakes)).
7. If `Wake` returns `rejected`, `kproxy` returns `503` with the unavailable page and a `Retry-After` taken from `retry_after_ms`. It remembers the rejection for that long and answers later requests for the service the same way without calling `Wake` again.
8. Once the request is proxied, it is an in-flight request on the `kproxy` idle timer. The timer starts only when that request, and any other in-flight or WebSocket connections for the service, have finished.

`Wake` is a unary RPC on the existing `Edge` service in `kproxy/proto/edge.proto` and `backend/api/edge/v1/edge.proto`:

```
rpc Wake(WakeRequest) returns (WakeResponse);
message WakeRequest {
  string edge_id = 1;
  string service_id = 2;
}
message WakeResponse {
  // "ready", "accepted", or "rejected"
  string status = 1;
  string reason = 2;
  uint32 retry_after_ms = 3;
}
```

Add `bool wakeable = 13` on `Route`. Proto3 defaults it to false, so an older `kproxy` ignores it and keeps returning `503` for empty upstreams. Do not mark routes wakeable until the edge has advertised a wake capability on `WatchRequest.traffic_capabilities` (or a protocol bump).

`ReportIdle` is a second unary RPC on the same `Edge` service:

```
rpc ReportIdle(IdleRequest) returns (IdleResponse);
message IdleRequest {
  string edge_id = 1;
  string service_id = 2;
}
message IdleResponse {
  // "accepted" or "ignored"
  string status = 1;
  string reason = 2;
}
```

`accepted` means this edge is idle (and, when every connected edge is idle, the backend has started sleep). `ignored` means the backend refused the sleep (shell open, wake in flight, grace window, or the service is no longer eligible); `kproxy` resets its timer.

### Wake on a new deployment

A deploy, env change, or Stay Current activation does not leave a sleeping on-demand service asleep. When `setRelease` makes a different release current, it sets `waking_since` before `reconcileCells`, so the normal wake rules create a cell for the new release. The deployment stays `rolling_out` until `rollout` sees that cell ready, so the first request after the deployment is served without a cold start. The service sleeps again after the usual idle timeout.

Only a release change wakes. An awake service rolls as today, because `setRelease` does not set `waking_since` when the service still has a running cell: a failed replacement must not retire the healthy cell. A repeated runner report for the release already current does not wake the service either.

A stopped service (`desired_state` `stopped`), a service scaled to `0`, and a paid namespace below zero are still hard stops: `configuredOnDemand` is false or `reconcileCells` clears the wake, so the deployment activates the release without starting a cell. Like every wake, a deployment wake does not re-check the runtime's `ondemand` flag.

If the new cell fails to start, `rollout` fails the deployment with the cell's exit reason. If the wake passes its deadline, `expireOnDemandWakes` retires the cell and fails the deployment. Either way the service is Sleeping again and the release stays current for the next request.

### Failed wakes

`kproxy` gives up on a held request after `ondemand.wake_timeout_sec`, but it does not tell the backend. The backend ends a wake that does not finish on its own, at whichever of these comes first:

- **The cell fails.** `applyCellStatus` sees the waking cell reach `actual_state` `failed`.
- **The deadline passes.** `waking_since` is older than `ondemand.wake_timeout_sec` plus a fixed margin (30 seconds) and no cell has `ready_at`. A one-minute `expireOnDemandWakes` cron checks this, alongside `runtimeUpdates`. It only queries services with `waking_since` set, and writes only when it ends a wake.

Ending a wake clears `waking_since` and sets `desired_state` `stopped` on the waking cell in one transaction, so the service is Sleeping again. The cell no longer counts in `angelcloud_service_cells`. Without this, a crashing app would keep an allocated, billed cell with no traffic, and `ReportIdle` would ignore it forever because `waking_since` is set. The next request starts a fresh wake. The failed cell still bills the [minimum window](#billing-implementation), like any allocated cell. A deployment waiting on that wake does not report a sleeping success: `rollout` fails when the release has a failed cell, and `expireOnDemandWakes` marks the service's open `rolling_out` deployments failed when the deadline passes.

### Deploy, env, tier, Stay Current, Console Shell, operations, stop, and below zero

| Event while On-demand | Behaviour |
| --- | --- |
| Deploy, env change, or compiled-binary change, service is awake | Today's rollout: new cell, old cell retires once the new one is healthy. `reconcileCells` keeps `count` `1` because the service has a running cell. `rollout` in `deploy.go` already waits until `ready >= cell_count`. |
| Tier, network, or mount change, awake | Same as a deploy: the replacement cell starts and the old one retires once it is healthy. |
| Deploy, env change, or compiled-binary change, service is sleeping | `setRelease` activates the release and starts a wake in the same write: it sets `waking_since` before `reconcileCells`, so a cell is created for the new release. `rollout` waits until it is healthy, and the deployment succeeds only then. A failed or timed-out wake fails the deployment instead of reporting a sleeping success. |
| Tier, network, or mount change, sleeping | Stored on the service. Applied when the next cell is created. |
| Stay Current | Today's filter is `stay_current = true && desired_state = 'running' && cell_count > 0` (`runtime_updates.go`). On-demand keeps `cell_count` `1`, so upgrades still run. Activating the new runtime follows the deploy path above and wakes a sleeping service. |
| Console Shell | Today `openShellTicket` returns "Waiting for a starting or running cell on the current release." Opening a shell should start a wake (same checks as `Wake`) and then attach once a starting or running cell exists, with the existing attach timeout. Shell traffic does not flow through `kproxy`, so the edge timer cannot see it. The backend rejects `ReportIdle` while a shell session is open in `shellHub`. `kproxy` resets its timer on `ignored` and retries after another idle window, including after the shell has closed. |
| Service operations | Same as Console Shell. Today the operation start in `service_operations.go` returns "Waiting for a starting or running cell on the current release." On a sleeping service it should start a wake (same checks as `Wake`) and run once a starting or running cell exists. The backend ignores `ReportIdle` while an operation is running on the service. |
| Manual stop (`desired_state` `stopped`) | `ondemand` stays set. Existing stop path. Not wakeable while stopped, and the status is Stopped. Starting the service again returns it to On-demand, sleeping until the next request. |
| Scale to `0` | `ondemand` false, `cell_count` `0`. Not wakeable. |
| Scale from On-demand to `1` or more | `ondemand` false. `reconcileCells` starts the configured cells immediately. |
| Namespace below zero, paid tier | `reconcileCells` already forces `count` to 0 for a paid tier without changing `cell_count`. Wake is rejected. The route is not `wakeable`. The status stays **Below zero**, not Sleeping. A later top-up does not auto-wake; the service stays sleeping until a request or a shell arrives, unless it was always-on. |
| Namespace below zero, free tier or system namespace | No change, as for an always-on free cell: the service keeps sleeping and waking. |
| Runtime `ondemand` turned off by an operator | No change. The service keeps sleeping and waking. Only turning On-demand on again after turning it off checks the runtime. |

## `angelcloud_service_cells` and billing

### What the metric does today

`GET /metrics` is implemented in `backend/internal/platform/service_cells.go`. The HELP text says "Cells wanted running, by service and tier," but the value is not `services.cell_count`. It is the number of `cells` rows with `desired_state` `running`, grouped by the cell's placed tier, with a `0` series for every service's current tier so a scale-down is visible.

`retainServiceCells` keeps a series that just disappeared at `0` for one hour (`serviceCellZeroFor`). That exists because `avg_over_time` ignores gaps, and a vanished series would otherwise be billed at its last positive value.

The hourly charge in `backend/internal/platform/credits.go` is:

```
sum_over_time(angelcloud_service_cells{namespace_id=~"..."}[1h:1m])
  / scalar(count_over_time(vector(1)[1h:1m]))
```

times each tier's `credits_per_hour`. A paid cell that exists for 15 minutes in an hour costs a quarter of its hourly rate. Storage uses the same one-minute averaging and is unchanged.

If on-demand sleep only set a flag and left a `desired_state` `running` cell in place, the gauge would stay at 1 and the service would be billed 24/7. Sleep must retire the cell, as in the lifecycle above. Once that is true, a sleeping service already bills as zero compute.

### Billing implementation

Three gaps had to be closed.

1. **Short wakes.** vmagent scrapes once a minute. A 20-second wake can miss the scrape and be charged nothing. After a cell is retired, keep the series at `1` until `onDemandMinBillWindow` (`time.Minute`) has elapsed since that wake's first allocation, then drop to `0` and start the existing one-hour zero retention (`serviceCellZeroFor`). The hold applies to every allocated cell, including one from a wake that failed or timed out. With the default idle timeout, a successful wake already lasts at least five minutes, so in practice the hold mostly catches fast failures.
2. **Estimated spend.** `namespaceUsage` leaves every on-demand service out of its 24/7 `credits_per_hour` sum, sleeping or awake, and adds `ondemand_estimated_credits_per_hour`: one cell of each running on-demand service at its tier's rate times 0.25 (`ondemandAwakeShare`). The CPU and memory sums keep the service's reservation. The balance runway, the low-balance warning, the top-bar tooltip, the new-service review and Compute & scale use the same estimate, shown as "up to" the tier's hourly and monthly rate at 25%. Turning On-demand on still requires a balance that covers one hour of this cell plus always-on compute and storage (and any on-demand services that currently have an allocated cell). Waking does not; see [Wake on the first request](#wake-on-the-first-request).
3. **HELP text and tests.** The HELP line says "Allocated cells, by service and tier." The name `angelcloud_service_cells` stays on one series with the charge query and `TestServiceCellMetric`. Tests cover a sleeping service (export `0`, then retain `0`) and the minimum-bill hold.

Do not add a second billing metric in v1. Do not bill `actual_state` `running` only: start time uses CPU and should be charged, and `ready_at` can lag.

Storage, including volumes, snapshots, repositories, and the build cache, keeps billing while the service is asleep. Below-zero behavior is unchanged: paid cells stay down until the balance is zero or above; S3 uploads and downloads stay blocked; listing and deletion stay allowed.

## Edge and runner

`kproxy` changes, in `kproxy/src/proxy.rs`, `kproxy/src/state.rs`, `kproxy/src/control.rs`, and the proto files:

- `Route.wakeable`.
- `ondemand_idle_timeout_sec` and `ondemand_wake_timeout_sec` on `Snapshot`.
- `Wake` and `ReportIdle` RPCs (and a later `ReportBusy` only if more than one edge is in play).
- An in-memory per-service idle timer and in-flight/WebSocket count, started from the snapshot for ready on-demand routes.
- Hold new requests while a `ReportIdle` call is outstanding. On `accepted`, drop the upstreams locally and treat requests as wakes.
- Singleflight per `service_id`.
- Remember a `rejected` wake for `retry_after_ms` and answer with `503` and `Retry-After` without calling `Wake` again.
- Hold the original request until the snapshot carries an upstream or the wake timeout hits, staying inside Pingora so Cloudflare's origin timeout is the only hard ceiling.
- Evaluate Anubis and CrowdSec/AppSec before waking, in the current `request_filter` order, so a blocked or challenged client does not start a cell.
- Advertise `ondemand_wake` in `WatchRequest.traffic_capabilities` so the backend does not mark routes wakeable for an older edge. This differs from the existing `checkTrafficCapabilities` in `service_traffic.go`, which refuses the whole snapshot when a route needs a missing capability. An older edge keeps working: its routes just stay non-wakeable and return `503` as today.

`renderKproxySnapshot` sets `wakeable` on a web service's application routes (not domain probes, not static responses) when `ondemand` is true, `desired_state` is `running`, `cell_count` is `1`, a current release exists, the namespace is not overdrawn on a paid tier, and the connected edge supports wake. It does not check the runtime's `ondemand`. Custom domain hosts on that service are included, as they are today.

Runner changes, in `runner/internal/agent/cells.go` and `agent.go`:

- Report `ready_at` as soon as a just-started web cell accepts its port, instead of waiting for the 15-second resync after the 5-second `waitHealthy` window.
- Keep serialized starts as the default, so one slow start does not block health checks for other tenants. A wake still waits its turn on a busy runner. Revisit concurrent starts only if measured wake time requires it.
- No new cell state, no ram suspend, no change to the destroy path.

## Frontend, CLI, MCP, and user-docs

### Console

`CellStepper` in `frontend/src/components/service-controls.tsx` is currently `0…max` with a numeric label. Extend it:

- Props: `value`, `onChange`, `max` (today 20, or 1 when the service has a volume), and `allowOndemand`.
- When `allowOndemand` is true, the sequence is `0`, `"ondemand"`, then `1…max`. The minus button from `1` selects On-demand, not `0`.
- When it is false (runtime `ondemand` is false, or the service is `worker` or `private`), the sequence stays `0`, `1`, … `max`, as today.
- The centre label is the word **On-demand** or the number. The control needs a wider centre than the current `w-12`.
- `allowOndemand` is also true on the new-service form when the selected runtime has `ondemand` and the service will be `type` `web`.

`frontend/src/pages/Service.tsx` Compute & scale currently saves `{ tier, cell_count }`. It must also write `ondemand` and treat a change of that flag as dirty. The Compute card, the Cells card ("N running · M configured"), and Overview's `running/cell_count` line should say **On-demand** when that flag is set, and **Sleeping** / **Waking** when those states apply.

`serviceHealth` in `frontend/src/components/status.tsx` gains `sleeping` and `waking` (labels **Sleeping** and **Waking**). **Below zero** still wins over Sleeping when the namespace is overdrawn and `cell_count > 0`.

Cost copy on the new-service review: for On-demand, estimate one cell at 25% of the tier's hourly and monthly rate. Compute & scale does not repeat that price. Storage stays in the namespace estimate. The namespace hourly and monthly estimates count on-demand services under Compute at the same 25%, with no separate line: the usage response's `ondemand_estimated_credits_per_hour` is one cell of each running on-demand service at its tier's rate, times 0.25 (`ondemandAwakeShare`). The balance runway, the low-balance warning, and the top-bar tooltip use the same rate, so they include the estimate too.

Types live in `frontend/src/lib/pb.ts` (`Service.ondemand`, `Model` runtime `ondemand`).

### CLI, API, and MCP

`abcli` (in `backend/internal/abcli`) and MCP change it with service flags:

```
abcli service update web --ondemand --cells 1
abcli service update web --ondemand=false --cells 1
abcli service scale web 0
```
 `backend/api/openapi.yaml` and the service create/deploy skills under `backend/internal/skills/` should describe On-demand, and should not tell an agent to set `cell_count` `0` when the user asked for on-demand.

### User docs

Update `user-docs/docs/services/scaling.md`: the stepper, the difference between `0`, On-demand, and `1`, cold starts, idle and wake timeouts as platform-wide values, that storage still bills while asleep, that workers and private databases cannot use On-demand, that a stopped service stays On-demand when started again, and that a deploy, env change, or Stay Current activation wakes a sleeping service. Credits docs should note that on-demand compute is billed for allocated time (with the minimum window), not 24/7.

## Rollout

This was the order the feature shipped in, each step as its own change so a half-landed edge could not wake a service the billing path did not understand. All five steps are live.

1. **Backend and runtimes.** Migrations for `runtimes.ondemand`, `services.ondemand`, `services.waking_since`, and the two `platform_config` timeout keys. Add `onDemandMinBillWindow` next to `serviceCellZeroFor`. Validation (stop keeps `ondemand`; the runtime is checked only when turning it on), `reconcileCells` (`count` `1` while `waking_since` is set or a cell is running; sleep only through the retire write), failed-wake cleanup and the `expireOnDemandWakes` cron, `rollout` while sleeping, Stay Current and deploys waking on activation, wake for service operations, credit and limit behaviour, `GET /api/platform/models`, catalog flags in `runtimes/`, and collection docs. At that step the feature was still inert: nothing set `waking_since` except tests, and no route was `wakeable`.
2. **Runner.** Background health polling so `ready_at` is reported as soon as the port is open.
3. **Billing.** Minimum-bill hold on `angelcloud_service_cells`, HELP text, tests, and the estimated-spend treatment for on-demand services. This landed before any route could be woken.
4. **kproxy and edge snapshot.** Timeouts on `Snapshot`, `wakeable`, `Wake`, `ReportIdle`, in-memory idle timers, the singleflight hold, the hold while `ReportIdle` is outstanding, the rejected-wake backoff, the `ondemand_wake` capability gate, and the extra snapshot triggers (`ondemand`, `desired_state`, `cell_count`, `release`, a namespace crossing into or out of overdrawn, and the two timeout keys).
5. **Frontend, CLI/OpenAPI/MCP skills, and `user-docs`.** The stepper and badges shipped once wake and billing were live.

## Decisions

All v1 choices are finalized. Changing one later is a new revision of this document.

| Question | Decision |
| --- | --- |
| Minimum billing window | A shared backend constant, `onDemandMinBillWindow = time.Minute` in `backend/internal/platform/service_cells.go`, reused by the metric hold and its tests. Not a `platform_config` key. It matches the one-minute step in the credits query (`[1h:1m]`) |
| Global timeouts | `ondemand.idle_timeout_sec` is `300` and `ondemand.wake_timeout_sec` is `60`, shipped to `kproxy` in the edge snapshot. The wake hold stays under Cloudflare's 100-second origin timeout. Activity is not flushed on a timer, so there is no activity-flush config key |
| Idle tracking | `kproxy` owns the per-service idle timer in memory, including in-flight requests and WebSockets, and sends a single `ReportIdle` when it expires. The backend does not poll SQLite and does not store `last_request_at`. It writes a service or cell row only on a state transition (wake, sleep, enable or disable On-demand). It ignores `ReportIdle` while a Console Shell is open, a service operation is running, a wake is in flight, or a just-finished wake is still in a short grace window. While a `ReportIdle` call is outstanding, `kproxy` holds new requests; on `accepted` it drops the upstreams locally and treats them as wakes, so no request reaches a stopping jail. After a `kproxy` restart, fresh timers start from ready on-demand routes in the snapshot. Multiple edges, when they exist, are tracked in an in-memory per-edge map; the service sleeps only when every connected edge has reported idle |
| Work while sleeping | Deploys, env changes, and Stay Current activate the new release and wake the service, so the deployment finishes with a ready cell. Console Shell and service operations wake the service too. The backend rejects `ReportIdle` while either is active; `kproxy` retries after another idle window |
| Awake rollouts | `reconcileCells` keeps `count` `1` for an on-demand service while `waking_since` is set or a cell is running, so deploys and tier, network, or mount changes roll an awake service as usual. A release change only sets `waking_since` when the service has no running cell, so a failed replacement cannot retire a healthy one. Sleep is a direct retire write, never a `reconcileCells` decision |
| Stop and start | A stop keeps `ondemand`. Starting again returns the service to On-demand, sleeping, never to an always-on cell |
| Wake balance | Same rule as an always-on cell: a paid tier wakes unless the namespace is below zero, and a free tier or system namespace always wakes. One hour of cover is required only to turn On-demand on. A rejected wake is answered with `503` and `Retry-After`, and `kproxy` does not call `Wake` again until `retry_after_ms` has passed |
| Failed wakes | The backend ends a wake when the waking cell fails or `waking_since` passes `ondemand.wake_timeout_sec` plus 30 seconds, whichever comes first. It clears `waking_since` and retires the cell. A deployment waiting on that wake is marked failed. The failed cell still bills the minimum window |
| Runtime flag turned off | `runtimes.ondemand` only gates turning On-demand on. Existing On-demand services keep sleeping and waking |
| Rollout order | Billing ships before `kproxy` wake, so no route can be woken before the minimum-bill hold and the spend estimate are live |
| Switching from `1` to On-demand | Keep the current cell. `kproxy` starts a fresh idle timer when the snapshot shows the route is `wakeable` and still has an upstream |

