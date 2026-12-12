# Stay Current

Stay Current redeploys a service's currently deployed code when a newer version of its runtime is ready in its runner pool. The creation form shows the switch in **Runtime or application**, shared by both choices. Service settings show it under **Automatic deploys**, alongside repository webhooks where applicable.

The description is: “Redeploy when runtime update is available.”

## Defaults and platform enforcement

New services created through the records API default `stay_current` to `true` when the field is omitted. The console starts the switch on. The migration enables it for existing services, and newly created branches inherit the parent's choice.

An operator can require it through a `platform_config` record:

```json
{
  "key": "services.stay_current_required",
  "scope": "global",
  "value": true,
  "schema": { "type": "boolean" }
}
```

Absent or `false` means users may choose. Saving `true` enables the flag on every existing service in the same transaction as the policy save. This updates only `stay_current`, without validating or modifying other service settings. API requests attempting to save `stay_current: false` then receive a field validation error. Other service settings remain editable.

`GET /api/platform/info` exposes `stay_current_required`. The console shows the switch checked and disabled while enforcement is on, with “Required by your platform administrator.” It refreshes platform info every 30 seconds. The API always checks current policy regardless of the client's cached value.

Disabling or deleting the policy permits opting out again; it does not reverse the saved service flags.

## Upgrade behavior

The backend reconciles when a runtime version becomes ready, and again once per minute, including after restarts. It considers running services with at least one cell and an existing ready release. Services stopped or scaled to zero remain that way. Services whose saved runtime or pool differs from the deployed release wait for an explicit deploy.

The release stores the runtime, pool, and version number it was built with, and Stay Current uses that copy. If the copy is empty and the runtime version row is still there, it uses the row. If both are empty, the release counts as version 0 of the service's current runtime in its current pool. An empty copied pool does not count as a pool change.

The target is the highest ready version of that same runtime in that same pool. A queued, building or failed runtime build does not trigger an upgrade. Multiple new versions coalesce to the latest ready one. Disabled runtimes and unavailable runners wait.

There are at most four automatic upgrades in flight across the platform. A service with an ongoing deployment waits until it finishes, then is re-evaluated against its resulting release. Service creation and manual deployment remain independent of that automatic limit.

Before checking service eligibility or the global concurrency limit, reconciliation
refreshes open deployment statuses. A deployment of any kind (manual, environment
change or automatic upgrade) is closed as failed with a superseded explanation
when a newer release is already active. Legitimate newer pending builds stay open.
This housekeeping emits no activity event and recovers missed runner reports.

A manual deploy started while an automatic build is running takes precedence. The automatic build cannot activate afterward. Opting out or stopping the service during that build also prevents it from activating.

For Git services, the new release pins the deployed commit, rather than following the current branch head. For editor services, it copies the deployed source snapshot, including when the active release is an environment-only release pointing at an earlier tree. It preserves deployed build settings, working directory, entrypoint and port. Changing the runtime forces a fresh build instead of reusing the old compiled result. Applications skip checkout and build and roll directly to the ready runtime template.

Deployment history records kind `upgrade` and the event “Stay Current: upgrading runtime vN → vM”. The normal cell rollout handles the result, including stopping before starting for services with volumes.

A failed checkout or build leaves the old release active. The service persists the attempted release/version pair, so reconciliation does not retry the same failed upgrade every minute. A newer runtime or a newly deployed release permits another automatic attempt. A manual deploy can retry immediately. Rollout failures retain the existing deployment behavior; Stay Current does not implement application-data rollback.
