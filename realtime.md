# Realtime console

Implemented for the service page (including its branch list), the namespace overview,
pages, volumes, snapshots, scheduled jobs and custom domains. Activity, monitoring, webhooks
and the remaining custom endpoints still poll. This document is the plan and the current
design.

## Goal

The console polls record-backed status at 2–10 seconds: a service's record, its cells
and its deployments. PocketBase can push those changes over one SSE connection instead,
so a page refetches only when something changed. Polling stays for data that isn't a
record (build logs, operations, activity, monitoring) and as a slow fallback for missed
events.

## What PocketBase provides

- **One SSE connection per client** at `/api/realtime`. The JS SDK (`pocketbase` 0.28.1)
  opens it on the first `subscribe` and reconnects automatically.
- **Record events**: `{ action: "create" | "update" | "delete", record }` for a collection's
  records. The SDK API is:

  ```ts
  const off = await pb.collection("services").subscribe("*", (event) => { ... });
  // later: off()
  ```

- **Topics and access rules**:
  - `collection/*` uses the collection's **ListRule**.
  - `collection/<record id>` uses its **ViewRule**.
  - The server evaluates the rule for every record and every subscriber. A subscriber
    only receives records it could read through the normal records API.
- **Enrichment and expand**: realtime runs the same `OnRecordEnrich` hooks as the records
  API, so custom fields such as `url`, `runtime_name` and `region_name` are present.
  `subscribe(..., { query: { expand: "release" } })` adds expands, but each distinct
  options string is a separate topic; for invalidation we don't need expands.
- **Enrichment cost.** The `services` enrich hooks decrypt `repo_url` and `source_code`
  (up to 512 KB) and look up runtime, tier, region and public URL for every record they
  serve. **Every subscription passes a minimal `fields` list** (see Design), and the
  services hooks skip that work when a realtime subscription doesn't ask for the field:
  `sealedFieldRequested` in `sealed_fields.go` and `realtimeWantsServiceLabels` in
  `service_labels.go`. The payload picker also trims the event.
- **Reconnects**: the SDK resubscribes after a dropped connection. The server closes idle
  connections after 5 minutes and every connection after 30 minutes; this is invisible
  apart from a short reconnect.

PocketBase 0.42 supports a per-subscription server-side `filter`, evaluated against the
collection rule for every record. The console does not use it yet: it filters events by
`record.namespace` or `record.service` on the client, or subscribes to individual record
IDs when the set is known. The server-side filter is the likely answer if wildcard event
volume on busy hosts becomes a problem (see Risks).

## Realtime through kproxy

`kproxy/src/proxy.rs` already treats `text/event-stream` specially: it disables response
compression and does not buffer the stream. A manual `curl -N` against
`https://angelbase.ai.id/api/realtime` stayed connected for 75 seconds and received
`PB_CONNECT`, so the edge passes SSE today. Keep a reconnect-safe client regardless.

## Current polling

| Page / query | Before | Now |
|---|---|---|
| Service record | 10 s idle, 2 s waking | 60 s fallback + `services/<id>` |
| Service cells | 2 s while changing, 10 s idle | 60 s fallback + `cells/*` (2 s debounce) |
| Service deployments | 2 s while deploying, 10 s idle | 60 s fallback + `deployments/*` (250 ms debounce) |
| Service branches | 5 s | 60 s fallback + `services/*` children |
| Overview services | 5 s | 60 s fallback + `services/*` |
| Overview cells / latest deployments | 5 s | 60 s fallback + `cells/*`, `deployments/*` |
| Volumes | 3 s | 60 s fallback + `volumes/*` |
| Volume snapshots | 3 s | 60 s fallback + `volume_snapshots/*` |
| Scheduled jobs | 5 s | 60 s fallback + `scheduled_jobs/*`, `scheduled_job_runs/*` |
| Service domains | 5 s | 60 s fallback + `domains/*` |
| Build log | 2 s while building | keep polling (custom endpoint) |
| Running operation | 1 s while active | keep polling (custom endpoint) |
| Activity, monitoring, webhooks | 10–15 s | unchanged |

The service page and overview were the first target because they account for most status
requests. The other record-backed pages follow in phase 4.

## Design

### One bridge, debounced invalidations

`frontend/src/hooks/use-realtime.ts` implements the subscription bridge:

- Components declare subscriptions with a collection, topic, event filter, query keys
  and an optional debounce window.
- The bridge filters events by namespace or service and schedules invalidations: 250 ms
  for service and deployment events, 2 s for the noisier cell and volume events. The
  window is not a trailing reset — events inside it coalesce into one refetch at its end,
  so a steady stream still refreshes regularly instead of starving.
- Becoming ready is a resync point: when a subscription lands, and on every reconnect
  (`PB_CONNECT`), the bridge invalidates the rule's queries, because missed events are
  never replayed. A failed subscribe retries with backoff. The SDK keeps the failed
  attempt's listener and returns no unsubscribe function, so the bridge finds that
  listener (by diffing the SDK's private listener map around the call) and removes
  exactly it with `unsubscribeByTopicAndListener`, never by topic, which would drop
  other components' listeners. Removing it changes the submitted topic set, so the retry
  posts the topic to the server again instead of only adding a second local listener.
  If the SDK's internals change shape, the failed listener stays registered but ignores
  events. `PB_CONNECT` is subscribed the same way.
- It cancels timers and unsubscribes on unmount. `subscribe` is async, so cleanup handles
  a pending unsubscribe, and every callback ignores events once its effect is cleaned up.
- It only subscribes when a user and namespace are known. `pb.authStore.onChange` updates
  the user, so a logout tears the subscriptions down and a new login starts them again;
  the server only permits guest→auth upgrades on an existing client.

Every subscription asks only for the fields the filter needs:

| Collection | `query.fields` |
|---|---|
| `services` | `id,namespace,parent` |
| `cells` | `id,service,namespace` |
| `deployments` | `id,service,namespace` |
| `domains` | `id,service,namespace` |
| `volumes` | `id,namespace` |
| `volume_snapshots` | `id,volume,namespace` |
| `scheduled_jobs` | `id,namespace` |
| `scheduled_job_runs` | `id,job,namespace` |

Invalidation is deliberately used instead of writing events into query data. It reuses
the existing queries, their enrich hooks and their expand options, and avoids a second
data-shape implementation. A burst of cell/deployment saves becomes one refetch per query
key.

### Page wiring

**Service page**

- `services/<service id>` (ViewRule), plus `services/*` filtered to children for the
  branch list.
- `cells/*` and `deployments/*`, ignoring events whose `service` is not this service.
- Invalidate `["service", ns, name]`, `["cells", "service", id]`,
  `["deployments", "service", id]` and the branch store query.
- A `delete` event for the service invalidates the service query; the page shows its
  not-found state with a link back to the service list.

**Overview**

- `services/*`, `cells/*`, `deployments/*`, ignoring events outside the current
  namespace.
- Invalidate `["services", nsId]`, `["cells", nsId]`, and
  `["deployments", nsId, "latest", ...]`. The latest-deployments data comes from the custom
  `/api/namespaces/{id}/latest-deployments` endpoint, not the records API; invalidating its
  key on `deployments/*` events still refetches it correctly.

**Fallback**

Keep a slow interval (60 s) and the existing refetch-on-focus behaviour. Realtime is
best-effort; a missed event, a raw SQL update or a reconnect gap must not leave the page
stale forever. Build logs and operations keep their conditional short polling; those
responses are not records.

## Backend and edge notes

- **No new routes.** PocketBase's realtime API is already served by the backend and
  respects the collection rules. `services`, `cells` and `deployments` share the tenant
  reader rule (`namespace.readers.id ?= @request.auth.id`, with API-key clauses added for
  some collections).
- **Status writes must use record saves.** Realtime broadcasts from PocketBase's record
  save hooks. Cells, deployments and services are saved with `app.Save`/`tx.Save`, so
  their events are broadcast. `SaveNoValidate` (used for `ref_missing_since`, git
  generations and similar) only skips validation and still broadcasts. Raw SQL updates bypass realtime: activity event results,
  `domains.last_checked_at`, hidden GitHub check fields, bulk `stay_current` and runner
  storage fields. Those pages keep polling unless the writes move to record saves.
- **Collection rules are the security boundary.** A wildcard subscription is only as
  broad as ListRule. Test with two namespaces and two users before shipping; the server
  must never send the other namespace's records.
- **Connection lifetime.** The defaults are 5 minutes idle and 30 minutes maximum. The
  SDK reconnects. If churn matters, raise them with an `OnRealtimeConnectRequest` hook,
  but do not make connections immortal.
- **Cell event volume.** `applyCellStatus` in `runners.go` saves the cell on every runner
  status report, and each save is checked against the ListRule for every subscriber. The
  2 s cell debounce caps refetches while a host reports frequently; measure the event
  rate on a busy host in production before removing the fallback.
- **Releases aren't subscribed.** Deploy progress reaches the page through `deployments`
  and the service's `release` field. Verify in production that nothing on the service
  page depends only on a `releases` record change.
- **Multiple tabs** open one SSE connection each. That is acceptable for a console; a
  custom namespace-filtered stream would only be needed at much larger scale.

## Status and phases

1. **Spike.** Folded into the implementation: minimal `fields` lists, the enrich-hook
   skips, backend tests for field selection, and the SSE-through-kproxy check. Production
   event-rate measurement remains.
2. **Service page — done.** The bridge, `services/<id>`, `cells/*` and `deployments/*`,
   the 60 s fallback and the existing not-found page. Verify deploy, scale, crash, delete
   and branch-store updates in production.
3. **Overview — done.** Namespace-filtered `services/*`, `cells/*` and `deployments/*`,
   with the custom latest-deployments query invalidated by deployment events.
4. **Other record pages — mostly done.** Volumes, snapshots, scheduled jobs and custom
   domains use realtime. Routes and networks have no short polling; webhooks, activity and
   monitoring stay on their custom APIs.
5. **Cleanup — partial.** Auth changes are handled; tab visibility, timeout tuning and
   removing any fallback interval are pending.

## Implementation

- `frontend/src/hooks/use-realtime.ts`: subscription bridge and debounced invalidation.
- `frontend/src/pages/Service.tsx`: service, branch, cell, deployment and domain
  subscriptions; 60 s fallback.
- `frontend/src/pages/NamespaceOverview.tsx`: namespace overview subscriptions; 60 s fallback.
- `frontend/src/pages/Overview.tsx`: services list subscriptions; 60 s fallback.
- `frontend/src/hooks/use-namespace-services.ts`: services list fallback interval.
- `frontend/src/pages/Pages.tsx`, `Page.tsx`: page and page-domain subscriptions; 60 s fallback.
- `frontend/src/pages/Volumes.tsx`, `Volume.tsx`, `VolumeSnapshots.tsx`: volume and
  snapshot subscriptions; 60 s fallback.
- `frontend/src/lib/scheduled-jobs.ts`, `CronJobs.tsx`, `ScheduleEditor.tsx`: schedule and
  run subscriptions; 60 s fallback.
- `frontend/src/components/service-domains.tsx`: domain rows refresh from the service
  page's `domains/*` subscription; 60 s fallback.
- `backend/internal/platform/sealed_fields.go`: skip decrypting unrequested sealed fields
  for a realtime subscription.
- `backend/internal/platform/service_labels.go`: skip runtime/tier/region/URL lookups for
  a realtime subscription that asks only for matcher fields.
- Tests: `TestSealedFieldRequestedForRealtime`,
  `TestRealtimeEnrichSkipsUnrequestedSealedFields`, `TestRealtimeServiceLabelsNeedFields`.
  Frontend coverage is typecheck and build; there is no JS test runner in the console yet.

## Tests

- Unit: every subscription sends its `fields` list; topic/filter matching, debounce coalescing, unsubscribe on unmount, auth change.
- Integration: two users in two namespaces receive only their records; a deleted service
  event redirects the page; a cell update refreshes exactly one service query.
- Manual: deploy, scale, crash, sleep/wake, branch create/delete, volume snapshot,
  reconnect after 5 and 30 minutes, and a background tab returning to the foreground.
- Load: a deployment that updates many cells should produce one refetch per query key,
  not one per event.
- Measure console requests before and after on the service page and overview.

## Risks and open decisions

- **Event volume.** Wildcard cell/deployment subscriptions send events for every readable
  namespace; the client filters. If a user belongs to many busy namespaces, add a compact
  namespace-filtered SSE endpoint later.
- **Raw SQL.** Keep polling on pages whose status is written with raw SQL, or move those
  writes to record saves with a deliberate broadcast.
- **Fallback interval.** 60 s is the proposed safety net; 30 s is possible if reconnects
  prove slow.
- **Scope.** Decided: the service page and overview first; other record pages follow in
  phase 4 as they need it.
- **Connection timeouts.** Leave PocketBase's defaults initially; raise them only if
  reconnect logs show churn.
