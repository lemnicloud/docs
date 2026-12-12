# Runtime inheritance

Status: built. Backend and runner, November 2026. See [architecture.md](architecture.md#runtimes)
for the shipped behavior.

Runtimes built on a shared FreeBSD base, so each runtime version is a ZFS clone of a base template plus its own packages instead of a whole FreeBSD userland of its own.

## Before runtime inheritance

Every runtime version is a full, independent userland (see [architecture.md](architecture.md#building-a-version) and `buildTemplate` in the runner's `runtimes.go`):

- **Each build starts from an empty dataset.** `zfs create templates/<runtime>/v<n>`, then `pkg --rootdir` installs the runtime's `base_packages` from `FreeBSD-base`, usually `FreeBSD-set-minimal-jail` and a few libraries. `node24`, `python313` and `postgres17` each carry their own copy of the same base system, and so does every version of each of them that retention keeps.
- **The FreeBSD release is whatever the building runner runs.** ABI and `OSVERSION` come from `pkg config abi` and `uname -U` on the host. No runtime says which release it targets.
- **Every build reinstalls the base.** Fetching and extracting the base set happens again on every build of every runtime, and again when the weekly `rebuildRuntimes` cron rebuilds them all.

Cells and build jails already clone a template snapshot, so the duplication is only between runtimes and between versions, not between cells.

## Goals

- One copy of a FreeBSD base on each runner, shared by every runtime built on it.
- A runtime build only installs what the runtime adds: its packages, files and setup commands.
- The FreeBSD release a runtime targets is explicit in its definition, not taken from the host.
- Moving runtimes to a patched or newer base is a deliberate operator action: point them at a new base runtime.
- Bases are operator building blocks. Users never see or pick one. A minimal runtime for static binaries, such as `none`, is a child of a base with little or nothing added.
- A service stays on the runtime it was created with.

## Non-goals

- **Chains deeper than one level.** A runtime with a parent can't be a parent. Bases are FreeBSD and nothing else, runtimes sit directly on a base, and there is no stacking of layers.
- **Rebuilding children when a base changes.** A new base is a new runtime. Runtimes move to it when the operator changes their `parent`.
- **Copying templates between runners with `zfs send`.** This design keeps that possible (see [Later](#later)), but is not changed by it.
- **Enforcing a naming scheme.** `base-<release>-<build date>` is the operator's convention. The backend doesn't check names.

## Design

### Two kinds of runtime

A **base runtime** has `base` set, no parent, and a `freebsd_release`. Its definition is the FreeBSD part: `base_packages`, usually `FreeBSD-set-minimal-jail`, ports `packages`, and any `files` that should be in every runtime cloned from it. It is built from an empty dataset, as every runtime is today, and gets the platform invariants: UID 1000 (login `svc`, or `service_user` when set, home `/home/svc`), `/srv`, `/var/run`, `/tmp`, `/var/tmp` and `/etc/resolv.conf`. Files are written after that account exists.

A **child runtime** has a `parent`, which must be a base runtime. Its template is a clone of the parent's template with its own additions on top. It inherits the parent's FreeBSD release and platform invariants, and doesn't set `freebsd_release` itself.

Both are records in `runtimes`. A base is built by runners like any runtime, but it isn't visible to anyone except operators: it's never listed to users, never offered on the runtime cards, and can't be the runtime of a service, whether or not it's enabled.

On a base, `enabled` means "ready to build on". A disabled base is a draft, or a retired base nothing uses any more: it builds no new versions, no runtime can be pointed at it, and a base can't be disabled while a runtime has it as its `parent`.

`none` becomes a child like any other: for example `parent` `base-15.1-261109`, no packages, and perhaps a file or two. Its template costs almost nothing beyond the base.

A runtime that is neither a base nor has a `parent` builds exactly as it does today, on the building runner's release. This keeps existing runtimes working until the operator moves them onto a base.

### Operator workflow

1. FreeBSD 15.1 is released. The operator creates `base-15.1-261101` with `base` set, `freebsd_release` `15.1`, `base_packages` `["FreeBSD-set-minimal-jail"]` and the pools it should be built for.
2. The operator sets `parent` on `node24`, `python313` and so on to `base-15.1-261101`. Because `parent` is part of the definition hash, each of them queues a new version, built as a clone of the base.
3. A security advisory patches base. The operator creates `base-15.1-261109` and repoints the runtimes' `parent` at it. Each queues a new version on the new base. Running releases stay on the version they were deployed with.
4. Once nothing uses `base-15.1-261101` (no child points at it and retention has retired all versions cloned from it), the operator disables or deletes it.

### `runtimes` fields

| Field | Type | Notes |
|---|---|---|
| `parent` | → runtimes (single), optional | The base this runtime is built on. Part of the definition hash, so changing it queues a new version. |
| `base` | bool | A base runtime: built by runners, visible only to operators, and only usable as a `parent`. |
| `freebsd_release` | text | Required on a base, empty otherwise: the FreeBSD release it installs, `<major>.<minor>`, for example `15.1`. Part of the definition hash. |
| `service_user` | text | Login for UID 1000. Empty means `svc`. Allowed on a base, a child, and a runtime with neither. Part of the definition hash, except empty and `svc`, which hash the same as before the field existed. |

`base_packages` stays, with a different meaning by kind:

- **Base:** required and non-empty, as today.
- **Child:** optional. Base packages the runtime needs beyond its parent's, such as `FreeBSD-libexecinfo` for `node24`. They are installed on top of the cloned base, from the parent's release.
- **Neither:** required and non-empty, as today. To build without base packages, set a `parent`; a standalone build still needs its own FreeBSD userland packages.

### Validation

The `runtimes` validate hook refuses a record when:

- `parent` isn't a base. Only bases can be parents, and a base can't have a parent, so chains stay one level deep.
- `parent` is a disabled base: "This base is disabled. Enable it before building runtimes on it."
- `base` is set together with `parent`, `application`, or any of the user-facing fields (`entrypoint`, `default_port`, `required_envs` and so on). `files` and `packages` are allowed. A base is the FreeBSD userland, those files, its ports packages, and the service account.
- `base` is set without `freebsd_release`, or `freebsd_release` is set without `base`. A child takes its release from its parent.
- `freebsd_release` isn't `<major>.<minor>`.
- `base` changes on an existing runtime. A runtime is a base from creation or never.
- A base is disabled while a runtime has it as its `parent`.
- `service_user` is set and is not a login name, or it is `root`. A login name is at most 32 characters, starts with a letter or underscore, and then uses letters, digits, underscore, or hyphen.
- One of the record's `pools` isn't one of the parent's `pools`. A child is built from the parent's template on the same runner, so the parent must be built there too.
- A base's `pools` change to drop a pool a child still lists.

A delete hook refuses to delete a base while a runtime has it as its `parent`. It also refuses to delete any runtime while a `runtime_versions` row remains. A missing runtime fails the runner's whole snapshot. The relation is not cascading. Disabling a base that nothing points at lets retention drop its versions, including the newest ready one. After the runner destroys those datasets and the records are gone, the delete succeeds.

Because `base` is fixed at creation, an existing runtime that services use can't turn into a base. Existing runtimes become children, not bases.

### Bases are hidden from users

- The `runtimes` `ListRule` and `ViewRule` add `base = false`, so users can't read a base through list, view, realtime or `expand`. Operators use the dashboard as superusers, which bypasses the rules.
- `models` skips bases, so a base never appears on the runtime cards.
- The `services` validate hook refuses a base as a service's runtime: "This runtime isn't available.", the same message as a disabled one.

### A service's runtime

A service can move to another runtime when both are ordinary runtimes and the service meets the new runtime's requirements. Neither runtime may be an application, and a runtime with a `required_mount_path` can't be entered or left. See [Changing a service's runtime](runtime-change-plan.md) for the full rule and when the change applies.

Moving to newer versions of the same runtime needs no change: each deploy takes the runtime's newest ready version, so when the operator repoints `node24` at a new base, services on `node24` move onto it at their next deploy.

### `runtime_versions` fields

| Field | Type | Notes |
|---|---|---|
| `parent_version` | → runtime_versions (single), optional | The parent version this version was cloned from. Set when the build starts. Empty for a base and for a runtime without a parent. |
| `total_bytes` | number | The template's whole userland (`zfs get referenced`). `size_bytes` stays what the version itself stores (`used`), which for a child excludes its parent. |

### Definition hash

`definitionHash` gains `parent`, `freebsd_release`, and `service_user` as plain strings. They are not run through the JSON decoder that `templateFields` uses. `parent` and `freebsd_release` are left out when empty. `service_user` is left out when empty or `svc`. (`base` can't change, so it doesn't need to be hashed.) An existing runtime therefore keeps its hash until an operator sets a parent or a login other than `svc`. The hash covers the parent's record ID, not the parent version. A new version of the same base (after the operator edits its definition) doesn't change a child's hash, and a child picks it up the next time its own definition changes. Changing `parent` to another base changes the hash, so the child gets a new version, as in the workflow above.

### Building

Queueing is unchanged: one version per enabled runtime and pool whose definition hash has no current version.

The watch snapshot already sends every runtime version a pool should build or keep. For a child version, it also sends its parent:

| `api.RuntimeVersion` field | Meaning |
|---|---|
| `freebsd_release` | A base's release, or the parent's for a child. Empty for a runtime that is neither. |
| `has_parent` | Set for a child. A base also has a release and no parent snapshot, so this is how the runner tells a waiting child from a base. |
| `parent_version` | The `runtime_versions` ID to clone. For a queued child, this is the parent's newest `ready` version on this pool. Once building, it's the version recorded on the record. |
| `parent_snapshot` | That version's snapshot. |
| `service_user` | The login to give UID 1000. Empty means `svc`. |

A queued child whose parent has no `ready` version on this pool is sent with `has_parent` and without `parent_version`, and the runner leaves it queued. It builds on a later pass, once the parent snapshot is on that machine. Another runner that does not have the snapshot does not start the clone. A parent build that fails leaves its children queued. Its build log says why.

A **base** builds as today, except for the release:

- `ABI` is `FreeBSD:<major>:<pool arch>` and `OSVERSION` is `<major>` × 100000 + `<minor>` × 1000, for example `1501000`. These come from `freebsd_release`, not the host.
- The runner refuses to build a release newer than its own kernel (`uname -K`), and fails the version with that reason.
- `osversion` and `freebsd_version` on the finished version are read from the template (`freebsd-version -u` in the chroot, and the target `OSVERSION`), not from the host.

A **child** builds from its parent:

1. **Clone:** `zfs clone <parent_snapshot> templates/<runtime>/v<n>`, then report `building` with `parent_version`. The clone starts writable: the parent's `readonly=on` is set on the parent's dataset and isn't inherited by a clone.
2. **Packages:** the same `pkg --rootdir` call, with `ABI` and `OSVERSION` from the parent's release. First the child's own `base_packages` from `FreeBSD-base`, if any, then its `packages` from `FreeBSD-ports`. The parent's pkg database is in the clone, so pkg sees the base as installed and only adds what's missing.
3. **Account:** UID 1000 is created when it is missing, with home `/home/svc`. When that UID already exists under another name, `pw usermod -l` renames it to `service_user` (empty means `svc`), and GID 1000 is renamed when it still has the old login. The build fails if the wanted name belongs to some other UID or GID. The shared directories and `resolv.conf` are skipped, because the clone already has them.
4. **`files`, `setup_commands`, ldconfig hints, the shared-library scan, `smoke_tests`, cleanup and publish:** unchanged. Files run after the rename, so an owner name sees the new login.

A failed build is marked `failed` and is not built again. The runner removes its dataset, and tries that removal again later if the dataset is still busy. A snapshot that still says `building` does not start the build over. Cells, builds, and shells read UID 1000's login from that jail's `/etc/passwd`, so a cell keeps the name baked into the version it is running. Pid files stay `/var/run/svc.pid`.

Cleanup removes the package cache and repository catalogues again: the parent removed its own, and the child's install fetched new ones.

`size_bytes` on a child version is `zfs get used`, which counts only what the clone added beyond its parent. That's the storage the version costs. The runner also reports `referenced` as `total_bytes`, so the operator sees the full size of the userland.

### Retention

A parent version can't be destroyed while a clone of it exists: `zfs destroy` fails. Today's retirement would mark it `retired`, and the runner would retry the destroy on every pass and log an error each time.

`runtimeVersionsInUse` therefore also counts every version that is the `parent_version` of a version that isn't `retired`. A base version stays while any child version cloned from it is kept. An enabled runtime still keeps its newest ready version. A disabled base does not, so once nothing points at it and no child version still clones it, disabling the base lets every leftover ready version retire. The runner destroys retired datasets only after retired clones that name them as `parent_version` are gone.

This makes the destroy order follow the clone order, which is what ZFS needs: cells and build jails before child versions, and child versions before their base.

### No scheduled rebuilds

The weekly `rebuildRuntimes` cron is gone. A runtime gets a new version only when its definition hash changes, which includes changing its `parent`. A base's name carries its build date, and a scheduled rebuild would quietly make it something else. Patching a base means creating a new one, and moving runtimes onto it rebuilds them, which also brings in current ports packages.

Scheduled rebuilds are the operator's own automation, outside angelbase. It works through the PocketBase API with a superuser token, the same records the dashboard edits: create the new base, wait for its versions to be `ready`, then update each child's `parent`. Saving a record is what queues builds, so nothing else is needed.

The cron also ran a retirement pass. Retirement still runs whenever a version becomes ready, but that misses versions that only became unused later: a service was deleted, or moved to another release, after the newest version of its runtime was built. A daily `retireRuntimeVersions` cron keeps that pass, and queues nothing.

### Console

Nothing changes for users: bases never reach the console, and the runtime was already read-only on the service page. Operators edit `base`, `parent` and `freebsd_release` in the PocketBase dashboard, like the rest of a runtime's definition.

## Storage

A base set is paid for once per base version on each runner, instead of once per version of every runtime. With N runtimes on one base and k kept versions each, the base set is stored once instead of N × k times. The template space a child version costs is only its packages and files.

## Migration

- Add `base`, `parent`, `freebsd_release` and `service_user` to `runtimes`, and `parent_version` and `total_bytes` to `runtime_versions`, all empty. Existing runtimes have neither field set and keep building as today, except that they're no longer rebuilt weekly. Empty `parent`, empty `freebsd_release`, and a blank or `svc` `service_user` do not change a stored definition hash.
- Update [architecture.md](architecture.md#runtimes) and [collections.md](collections.md) to match: the new fields, child builds, retention, and the removed weekly rebuild.
- The operator creates the first base and repoints runtimes at it. On the development VM, the operator creates `base-15.1-<date>` and sets it as the `parent` of `none`, `node24` and the rest. Each queues a new version on the base, and services move onto it at their next deploy.

## Later

- **Copying templates between runners.** A child version can be sent incrementally from its parent: `zfs send -i <parent>@ready <child>@ready`. The receiving runner needs the parent version first, so copying follows the same order as building.
- **Kernel-aware scheduling.** [architecture.md](architecture.md#rules) says the scheduler keeps a runtime version's `osversion` at or below the runner's kernel. The backend doesn't check this today. With releases explicit on bases, the scheduler can compare `osversion` with the runner's recorded `osversion` when it places cells.
