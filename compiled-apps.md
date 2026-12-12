# Compiled services

Status: built. Backend, runner and console, November 2026.

A service can publish one file instead of its whole source tree. The build still sees the full checkout. The cells do not.

Unchecked, nothing changes. The release dataset stays the checkout, build output included, and cells mount that dataset read-only at `/srv`.

Checked, the runner compiles (or finds) one file, copies it into a new empty dataset, and that dataset replaces the release tree. Cells mount the file. The rest of the checkout is destroyed before the release is `ready`.

## Fields

### `runtimes`

Presentation only. They are not part of `definition_hash`, so changing them does not queue a runtime build. A base cannot set them, same as `example_build_script`.

| Field | Type | Meaning |
|---|---|---|
| `compiled_default` | bool | This runtime can publish one file. The form shows Compiled, checked, when it is set. When it is off, the option is hidden and the API refuses `compiled`. |
| `target_binary_example` | text | Placeholder for the binary path when the source is a repository. Not saved unless the user types a path. |
| `target_binary_example_editor` | text | Value copied into the binary path when Code editor is selected. Same role as `example_entrypoint_editor`. |

`GET /api/platform/models` returns all three on each runtime. In repository mode the path starts empty and `target_binary_example` is the placeholder. In code editor mode `target_binary_example_editor` is written into the field, and that value is what deploy saves if the user leaves it.

A runtime such as `none`, Go, or Rust sets `compiled_default`. Node and the other interpreted runtimes leave it off, and those services cannot publish one file.

### `services`

| Field | Type | Meaning |
|---|---|---|
| `compiled` | bool | Publish one file. Default false, including every service that already exists. |
| `target_binary` | text | Path of that file, relative to the working directory (`root_dir`). |

`compiled` is saved with the deployment workflow, next to the build script and the entrypoint. Saving does not deploy. The next deploy uses the saved values.

When `compiled` is false, a save clears `target_binary`. When it is true, `target_binary` is required and the runtime must have `compiled_default` set. Otherwise the save is refused.

An application forces both empty. It has no checkout.

A branch copies both from its parent at creation, along with `entrypoint` and `build_script`. The branch can change them afterwards.

### `releases`

| Field | Type | Meaning |
|---|---|---|
| `compiled` | bool | Copied from the service when the deploy release is created. |
| `target_binary` | text | Copied the same way. |

The runner reads these off the release, not the live service. A workflow save during a checkout cannot change the file that checkout publishes.

An environment release copies them from the release it reuses, the same way it copies `build_script`. It does not publish again.

## What the user enters

`target_binary` is relative to the working directory. The build runs in `/srv/<root_dir>`, and the cell starts in that same directory, so the entrypoint does not change.

A service with working directory `/` and binary `bin/server` is started with `./bin/server`. A service with working directory `api` and binary `target/release/api` is started with `./target/release/api`. The published tree contains that one file at `/srv/<root_dir>/<target_binary>`, plus the empty parent directories.

The backend rejects a path that:

- is empty while `compiled` is set
- is absolute, or starts with `/`
- contains `..`, a NUL, a newline, or a backslash
- is longer than 1024 characters
- is only `.` or points at a directory the service already uses as a volume mount (the first path component, or any prefix, matches an attached volume's path)

The file does not have to exist at save time. The build produces it.

A build script is not required. A repository can already contain the file. `compiled` still drops everything else.

## Publish

This runs on the host, as root, after the build jail is gone. The jail is not trusted to delete its own leftovers. It still needs the full tree in order to compile.

1. Resolve `target_binary` against the checkout's `/srv/<root_dir>`. The cleaned path has to stay inside the checkout.
2. `Lstat` the file. It has to be a regular file. A symlink, a directory, or a missing path fails the release. The link is not followed.
3. Create an empty dataset next to the checkout, named `repos/<namespace>/<service>/<release>-bin`.
4. Copy the bytes there at the same relative path. Parent directories are `0755` and owned by UID 1000. The file keeps its mode with setuid, setgid, and sticky cleared, and is owned by UID 1000. A file the build wrote as `svc` stays readable by the cell. A script is allowed. This does not have to be an ELF.
5. Create an empty directory for each volume mount's first path component, owned by UID 1000, so the volume can mount on top. The same directories an editor checkout keeps.
6. If the binary's path is inside a volume path, or a volume path is inside the binary's path, fail. The mount would hide the file, or the file would hide the mount.
7. `zfs rename` the checkout to `repos/<namespace>/<service>/<release>-full`.
8. `zfs rename` the new dataset to `repos/<namespace>/<service>/<release>`.
9. `zfs destroy -r` the renamed checkout.

Cells, `releases.tree`, and environment releases already name the release id. They do not learn a second dataset.

The copy and the swap finish before the runner reports `ready`, and before it clears the release out of `a.building`. The next checkout of that family must not clone the dataset mid-swap.

A failure at any step destroys `release-bin` and, if the checkout was already renamed, renames `release-full` back. The release is `failed`, the new datasets are removed, and the previous cells keep running. The message is one the owner can act on:

- missing, or not a regular file: `The build didn't produce <path>.`
- path escapes the working directory: `The binary path is outside the working directory.`
- path is on a volume: `The binary path is on a volume, so the running service wouldn't see it.`
- quota or a full disk: the existing repository-storage message

No host path, dataset name, or command goes in that message. Those stay in the runner log. The build log, when there is one, gets a single line: `publishing <path> (<bytes> bytes)`.

On the next start, a leftover `release-bin` or `release-full` for a release that is not `ready` is removed or renamed back before that release is checked out again. A restart after a successful swap but before the `ready` report checks the release out again. `createReleaseDataset` sees the slim dataset, git or the editor writes the source over it, and the build publishes again.

### Checkout after a slim tree

The next deploy still clones the previous release's dataset. For a compiled service that dataset is the one file. Git objects stay in `repos/<namespace>/<service>/git`, so `git checkout --force` writes the source back, and `git clean -ffdx` drops the old file when it is untracked. An editor release still wipes the clone and writes its file. The clone no longer saves space on unchanged source. When the commit and the build inputs match the running release, that clone is discarded and cells keep the published file. The published tree is small, which is the point. The namespace repository quota counts the slim dataset.

The build cache is untouched. Cells never mount it, and publish does not copy it.

## What stays the same

- **Environment change.** `envRelease` points the new release at the existing tree (`dataset: none`) and rolls cells with the new variables. It does not copy the file again.
- **Runtime upgrade.** New cells, same tree. The binary is not rebuilt. A new deploy rebuilds when the commit or the build inputs changed. The same commit keeps the published file.
- **Build jail.** Writable clone of the runtime template, checkout read-write at `/srv`, script read-only, tier `rctl`, egress-only network, UID 1000, `sh -e`, the namespace's build time limit, variables on the pipe. Publish happens after that jail is destroyed, so a slow copy is outside the time limit. It is one file, on the build goroutine, so it still holds the family's turn.
- **No build script.** Checkout or the editor write, then publish, then `ready`. An unchanged editor file skips that and keeps the published file. The four-at-a-time checkout cap is unchanged.
- **Failure.** The new dataset is destroyed. Previous cells keep the previous tree.
- **Applications.** No repository, no build, no compiled flag.
- **Shell.** A console shell is a cell. On a compiled service it sees the file and the volume mounts, not the source.
- **Editor source.** `source_code` stays on the release record for the console diff. It is not on the dataset cells mount.
- **Secrets.** Environment variables still arrive through the env file. A secret compiled into the file is in the file. A `.env` left in the repository is not on the cell.

Libraries the runtime template already has still load. A `.so` the build wrote beside the file is not copied. A program that opens a sibling file will not find it. Those services leave Compiled off and ship the whole tree.

## Console

**New service.** Under the build script, a Compiled checkbox, only when the selected runtime has `compiled_default`. It starts checked, and it follows the runtime when the user picks another one. A runtime without the flag hides the checkbox and the binary path. While it is checked, Binary path is required and Deploy stays disabled until it is filled. Repository mode leaves the path empty and uses `target_binary_example` as the placeholder. Choosing Code editor copies `target_binary_example_editor` into the path, and choosing Repository again clears that copy. Changing runtime while Code editor is selected copies the new runtime's value, the same way the editor entrypoint and the starter file are replaced. The user can edit the path before deploy. An empty example leaves the path empty. The line under the field says the running service gets this file and not the rest of the source. The summary lists Compiled when it is on. Applications do not show it.

**Deployment workflow.** The same checkbox and path, only when the runtime has `compiled_default`, showing the path already saved on the service. It does not copy `target_binary_example_editor` over that. An editor service with an empty path uses `target_binary_example_editor` as the placeholder. A repository service uses `target_binary_example`. Save keeps today's toast: the next deploy uses it. The service page shows the binary path beside the build command when the service is compiled.

Operators set the three runtime fields in the admin UI. There is no runtime editor in the console.

## Implementation

Docs to update in the same change: `architecture.md` (Deploying source, Builds, the deploy flow), `collections.md`, `frontend.md`, `branches.md`, `runner-grpc.md`.

1. **Migration.** `runtimes.compiled_default` (bool), `runtimes.target_binary_example` (text), `runtimes.target_binary_example_editor` (text), `services.compiled` (bool), `services.target_binary` (text), `releases.compiled` (bool), `releases.target_binary` (text). All empty or false. No dataset migration.
2. **Validation** (`services.go`, `runtimes.go`). The path rules above. Applications clear both service fields. Bases cannot set the three runtime fields. `definitionHash` does not gain them.
3. **Models** (`models.go`). Return the three runtime fields.
4. **Deploys.** `startDeploy` copies `compiled` and `target_binary` onto the release. `envRelease` copies them from the current release. `branchCopiedFields` gains both.
5. **Snapshot.** `Release` in `runner.proto` gains `bool compiled = 24` and `string target_binary = 25`. Mirror them through `watch.go`, `api.Release`, and `grpc_convert.go`. Cells do not need them.
6. **Runner.** After a successful build, or after checkout when there is no script, run the publish steps above when `compiled` is set. Hold `a.building` across the swap. Clean a leftover `release-bin` or `release-full` before reusing the release. Quota failures use `repoStorageFull`.
7. **Console.** Checkbox and path on new service and on the workflow card. Code editor mode on the new-service form copies `target_binary_example_editor` into the path. Types in `pb.ts`.

Tests cover: path rejected at save, application fields cleared, branch copy, env release keeps the old path and does not set a dataset, a compiled release's snapshot carries the path, publish keeps one regular file and the volume directory, a symlink fails, a missing file fails and the previous dataset remains, an unchecked release is still the full tree.
