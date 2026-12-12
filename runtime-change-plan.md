# Changing a service's runtime

Status: implemented. The save rule, kproxy's client IP header, the shell, the console dialog
and its pending line, `abcli service update --runtime`, and the user docs are in place.

A user can move a service from one runtime to another, for example Node.js 24 to Bun, without
deleting it and losing its name, address, domains, variables, volumes and history.
Applications can't change: a service that is an application stays that application, and a
service on a runtime can't become an application.

## Rule

A runtime change is allowed when all of these hold:

- Neither the current runtime nor the new one is an application (`runtimes.application`).
- The new runtime is enabled, not a base, and built for the pool of the service's tier
  (already checked on every save, `services.go`).
- The service's tier meets the new runtime's minimum (`belowRuntimeMinimum`, already checked).
- If the service is On-demand, the new runtime supports On-demand. Today this is only checked
  when On-demand is turned on; a runtime change must check it too (`none` doesn't support it).
- If the service is compiled, the new runtime deploys a compiled binary (`applyCompiled`,
  already checked). See [Fields that follow the runtime](#fields-that-follow-the-runtime).
- Neither runtime keeps its data on a volume at a fixed path (`required_mount_path`, such as
  `workerd`'s `.wrangler`). Such a runtime is chosen with its volume when the service is
  created, so a service can't move to it or away from it. The console greys out
  **Change runtime…** for a service on one, and leaves such runtimes out of the dialog.

Anything else, such as changing between two applications, is refused with
`validation_immutable`, as today.

Who may change it: anyone who can change the service's build settings (Write). It isn't a
namespace-admin setting like ports.

## When it applies

A runtime change is a build setting, so it follows the Build card's rule: **saved changes apply
on the next deploy**. Saving changes `services.runtime` only; the running release keeps the old
runtime until the user deploys.

This is what Build settings already do (start command, build command, root directory,
compiled), so the runtime doesn't need its own model. The console's dialog deploys by default
(see [Console](#console)), since a new runtime is rarely worth saving without deploying.

Between saving and deploying:

- **The service page** shows both the running runtime (with its version, from the release) and
  the saved one, with a link to deploy.
- **Stay Current** leaves the service alone: it already skips a service whose current release
  is on another runtime (`runtime_updates.go`), so it never upgrades the old runtime or deploys
  the new one by itself.
- **Environment changes** make an environment-only release that copies the current release,
  old runtime included (`env.go`). This is right: the new runtime needs a build.
- **The deploy** picks the newest ready version of the new runtime for the pool
  (`latestReadyRuntimeVersion`) and builds from scratch, since a different runtime version is
  never the same build (`sameBuildInputs`).

## Fields that follow the runtime

| Field | On a runtime change |
|---|---|
| `entrypoint`, `build_script` | Kept unless the user edits them. A Bun command won't run on Node, but only the user knows the right one, so the console's dialog puts both in front of them with the new runtime's example. |
| `compiled`, `target_binary` | Kept when the new runtime deploys a compiled binary. Otherwise the change is refused until compiled is turned off; the console turns it off with the change and says so. |
| `source_filename`, `source_code` (editor source) | Kept. The console warns that the file may need rewriting for the new runtime. |
| Tier variables for the runtime | Follow automatically: a release reads the runtime's block of the tier's variables. |
| Runtime `envs`, `required_envs` | Follow automatically at deploy. No runtime that can be changed to requires variables today; if one does, the deploy's existing required-variable check refuses until they are set. |
| `port`, `additional_ports`, routes, domains, network, volumes, variables | Unchanged. Every runtime runs as UID 1000 with `/home/svc` as its home, and the runner renames that account to the new runtime's `service_user` (`planServiceAccount`), so volume files keep working. Runtimes that need a volume at a fixed path can't be changed to or from; see [Rule](#rule). |
| Client IP header | Follows the deployed release, not the saved runtime. Today kproxy reads it from `services.runtime` (`kproxy.go`), which would switch it before the new runtime is running; it changes to read the current release's `runtime`, falling back to the service's when the release has none. |

The client IP header isn't the only thing read from the saved runtime while the old cells are
still running: a shell or `service.exec` checked the runtime's `shell` the same way
(`shell.go`, `openShellSession`). Both read the current release's `runtime` now, falling back
to the service's when the release has none, as `deployedRuntime` already does for Stay Current
(`runtime_updates.go`). The service selector keeps the saved runtime's name and its
`runtime.name` filter (`service_options.go`); that only labels a choice in an RPC form.

## Build cache

A runtime change leaves the build cache alone. The cache belongs to the service's family (a
service and its branches share one, `familyRoot`), and the operator's cache variables put each
tool in its own directory, so a new runtime mostly fills directories of its own. What the old
runtime left, such as `node_modules` built by Bun, stays until the user clears it.

The dialog says so, with a link to **Clear cache**: the old runtime's cached files are kept,
and clearing the cache helps if the first build on the new runtime misbehaves. Clearing it also
clears it for the family's branches, as it does today. The Git store is kept as well.

## Branches

Each branch has its own runtime and changes it on its own, from the same menu. A branch copies
`runtime` from its parent when it's created, like the tier and commands, and is independent
after that (`branchCopiedFields`): a parent's change doesn't reach its branches, and a branch's
change doesn't reach its parent. A family keeps sharing one Git store (and one build cache)
whatever its members run.

This is also the safe way to try a runtime: make a branch, change its runtime, deploy, then
change the parent.

## API and activity

- `services.runtime` joins `serviceUpdateFields` (`collection_access.go`). It's already in
  the create list.
- `runtime` is already an activity field and an activity value field, so the change is logged
  on `service.updated` with the old and new runtime record IDs, as `tier`, `network` and
  `service` changes are logged today. No new action.
- `requireServicePortAdmin` is unaffected: the port doesn't change.

## Console

**Entry point.** **Change runtime…** in the three-dot menu of the **Deployment workflow** card
(Settings), beside **Reset repository**. It's an action on the workflow, like resetting the
repository, not a field to edit among the commands. Today the menu only exists for repository
services; it now shows for every service on a runtime (repository or editor source), with
**Reset repository** still only for repositories. Applications don't get the item: their
runtime stays read-only, as today.

**The dialog.** The item opens a **Change runtime** dialog:

- The runtime cards from the creation page: the same grid of inline cards, each with its icon,
  name and version, the same full card for the chosen one below. `GET /api/platform/models`
  carries each runtime's `version`: the newest ready `runtime_versions.runtime_version` for that
  model's pool. Only runtimes the service can move to are offered: enabled, not applications,
  in the service's region and its tier's pool. The current one, the runtimes the tier is too
  small for, and the ones that lack On-demand for an On-demand service are disabled and greyed
  out, with no reason shown.
- The start command and the build command, a text area like the one in Build and run, prefilled
  with the service's own and editable here, with the new runtime's example command as a hint, so
  the user fixes them in the same step. Compiled and target binary appear when the new runtime
  deploys a compiled binary; moving to one that doesn't turns compiled off, and the dialog says
  so.
- A heads-up that the build cache still holds the old runtime's files, with a **Clear cache**
  link to the **Build caches** section on the namespace's Storage page. It only goes there; it
  doesn't clear anything itself. The dialog's title carries its docs link.
- **Change and deploy** (the default) saves and deploys. **Change only** saves, and the change
  applies on the next deploy.

Runtime, commands and compiled go in one save, since the backend validates them together. If
the deploy after it is refused (credits, a required variable), the dialog says the runtime is
saved and why the deploy didn't start, and closes into the pending state below.

**Between saving and deploying**, the Runtime field of the overview's source card (Repository,
Editor source) shows the running runtime and the saved one ("Bun 1.4.5 → Node.js 24.22.3 on
next deploy") with a **Deploy** link, so a saved but undeployed change isn't missed. Both the
running runtime's name and its version come from the current release (`runtime`,
`runtime_version_string`); the saved runtime's version is the newest ready build for its pool.
The field used to mix the two (`Service.tsx`): the name from the service, the version from the
release, which read "Node.js 1.4.5". The page header names the runtime only for
applications, which can't change.

## abcli and skills

- `abcli service update <svc> --runtime <name>`. `serviceBody` resolves the tier and its
  runtime-specific defaults from the new runtime. An application is refused by the backend, with
  its message.
- The service-operations skill gains a short "Changing the runtime" section: what is kept,
  that the commands usually need updating, that the change applies on the next deploy, and to
  try it on a branch first when the service matters. Agents ask before changing a runtime.

## Docs

- `collections.md`: `runtime` is updatable for non-application services, with the rule and the
  next-deploy timing.
- `frontend.md`: the Change runtime dialog, its cards and versions, the workflow card's menu,
  and the pending runtime line.
- `abcli.md`: `service update --runtime`.
- `api/openapi.yaml`: `runtime` in `ServiceUpdate`.
- User docs: [Changing the runtime](https://github.com/lemnicloud/user-docs/blob/master/docs/services/changing-the-runtime.md), and a
  line in the runtimes index that a service can move later.

## Tests

- Changing between two runtimes is accepted; to or from an application is refused.
- Refused when the new runtime isn't in the tier's pool, the tier is below its minimum, the
  service is On-demand and the runtime isn't, the service is compiled and the runtime isn't, or
  either runtime keeps its data on a volume (`workerd`).
- After a change, Stay Current doesn't deploy, an environment change keeps the old runtime,
  and a deploy builds on the new runtime with its version recorded.
- The build cache is untouched by a change.
- kproxy keeps the old runtime's client IP header, and a shell keeps its `shell`, until the new
  runtime is deployed.
- A branch keeps its runtime when the parent's changes.
- A Read API key can't change it; a Write key can. The change is logged with both record IDs.
- The models list offers each runtime's newest ready version for the pool, and none while it
  has no ready build (`TestModelsListRuntimeVersions`).
- Changing a runtime in the console saves the runtime, the commands and compiled in one update,
  and offers only the runtimes the service can move to.

## Out of scope

- Changing an application, or between application and runtime.
- Moving a service to another region or pool with the runtime (the tier decides those).
- Rewriting commands or source for the new runtime.
