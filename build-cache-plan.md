# Build cache implementation plan

This plan records the original opt-in rollout. See [Build cache](build-cache.md)
for current runner behavior.

How to build [build-cache.md](build-cache.md): one build cache per service, shared with its branches, inside the namespace's repository quota. The design is settled in that doc. This plan is the order of work, the files it touches, and what "done" means for each step.

The dataset layout only gains a child: `repos/<namespace>/<service>/cache`, beside `git`. Nothing existing moves, so there is no migration. Existing services and branches get their cache at their next build.

## Step 1: family build cache

### Protocol (`backend/api/runner/v1/runner.proto`, `backend/api/watch.go`)

- `Release`: add `int64 build_cache_generation = 23`. It's the family parent's `services.build_cache_generation` when the release was created. A missing value means 0.
- `RepoDisk`: add `map<string, int64> caches = 5`: the `used` of each family's `cache` dataset, keyed by the service that holds it (the parent). `services` keeps meaning the service dataset's whole `used`, which already includes the cache.
- `Repo` (the snapshot's per-service repository entries): add `string git_store_service_id`: the service whose Git store and build cache this service uses. It's empty when that's the service itself. The runner needs it to find a parent's cache on a runner where the parent itself has no cells or releases. Today only an active release carries `git_store`, and once a branch's build finishes, nothing in the snapshot names its parent.
- Mirror all three in `api.Release` / `api.RepoDisk` / `api.Repo` and in `grpc_convert.go`, then regenerate `runner.pb.go`.

> build-cache.md says `repo_usage` becomes `{"<service id>": {"bytes": …, "cache_bytes": …}}`. That would change the type of an existing map field. A separate `caches` map is compatible with older runners and backends, so the plan uses it, and the design doc is updated to match in step 2.

### Backend (`backend/`)

- **Migration** `internal/migrations/<ts>_build_cache.go`: add `services.build_cache_generation` (number, integer, min 0).
- **Backend-owned** (`internal/platform/services.go`): add `build_cache_generation` to `backendFields`. That hook clears the field on a create request and puts the stored value back on an update request, so writers can't set it through the collection API. Services don't use an `:isset = false` update rule; namespaces do.
- **Platform config**: document and validate one optional global key with a schema: `runner.build_cache_envs`, an object of env-name keys to string values. It reaches runners through the existing snapshot config (`runnerConfigKey` lets every key but `monitoring.*` through).
- **Snapshot** (`internal/platform/watch.go`):
  - In `withBuild`, set `release.BuildCacheGeneration` from the family parent (the service itself when it has no parent).
  - In `fillRepoState`, set `GitStore` on each branch's `Repo` entry to its parent. A parent with no cells or releases on that runner gets no entry of its own. The runner reads its `cache` through the branch.
- **Clear endpoint**: `POST /api/services/{id}/build-cache/clear`, namespace writers only, beside the other service endpoints. It increments `build_cache_generation` on the family parent, whichever family member it's called on, and bumps the revision so runners see it. It returns `204`.
- **Usage** (`runners.go` stores heartbeats, `limits.go` serves the namespace usage):
  - Keep `caches` from each runner beside `services`.
  - In the namespace usage response, add `used.build_caches: [{service_id, bytes}]`. There's one entry per family cache, keyed by the parent, and it's summed across runners like `repos`.
  - Each `used.repos[].bytes` becomes the service's `used` minus that service's entry in `caches`. Only parents have one. The two lists then add up to `repo_mb` without counting the cache twice. `repo_mb` itself doesn't change, because it's what the quota measures.

### Runner (`runner/internal/agent/`)

- **Dataset** (`repos.go`): `cacheDataset(namespaceID, serviceID)` = `serviceDataset(…) + "/cache"`, and `ensureCacheDataset`, modelled on `ensureGitDataset`: `zfs create`, owner `1000:1000`, mode `0700`. The service is `rel.GitStoreService()`.
- **Generation**, before each build:
  - Read the user property `angelcloud:generation`. A dataset without the property counts as generation 0. ZFS reports an unset user property as `-`, so a new dataset, or one created before this property existed, isn't wiped on its first build.
  - Only when the property's value differs from `rel.BuildCacheGeneration`: run `zfs destroy -r`, recreate the dataset, and set the property. Set it on every create, so later compares are exact.
  - Record whether the cache was kept or cleared, for the build-log line.
  - The cache has no quota of its own. Only the namespace's repository quota bounds it.
- **One checkout or build per family** (`repos.go`, `reconcileReleases`): the wait goes where releases are picked up, not in `startBuild`. `runCheckout` removes the release from `a.building` before it calls `startBuild`, so a release `startBuild` returned from without building would be checked out again on the next pass.
  - **Only with the flag on.** With `build_cache` off, `busy` stays keyed by `rel.ServiceID`, exactly as today. Git fetches are already one at a time per store through `gitStoreLock`. Changing scheduling for every family the moment the binary is installed would break the promise that the flag-off binary behaves as before.
  - **With the flag on,** key the `busy` set by store service. For each release already in `a.building`, look it up in `snap.Releases` and take `GitStoreService()`. For each candidate release, check `busy[rel.GitStoreService()]`. `busy` is also set while a release is checking out, so a branch waits while its parent is still fetching, and the other way round.
  - **`a.building` keeps the release's own service.** Its values stay `rel.ServiceID`, in `reconcileReleases` and in `startBuild`, because `reconcileServiceDrops` treats every value as a service dataset in use. Storing the store service there would mark the parent in use and leave a building branch unmarked, so the branch's dataset could be dropped mid-build.
  - **The waiting line.** It's written to the release's build log once, keyed by release ID, from `reconcileReleases`, and only for a release with a build script. A release without one has no build log. It names the sibling the release is waiting on and doesn't say "build", because the sibling may still be checking out: "Waiting for `<service>` to finish. It shares this service's build cache."
- **Mount** (`builds.go`, the fstab at line ~149): add `<cache mountpoint>\t<root>/var/cache/angel\tnullfs\trw\t0\t0`. First create `/var/cache/angel` in the build clone, refusing a symlink in any path component, as the volume mount code does.
- **Environment** (`builds.go` around `accountEnv`): build the map in this order, weakest first:
  1. `ANGEL_BUILD_CACHE=/var/cache/angel`
  2. `runner.build_cache_envs` from the snapshot config
  3. `rel.BuildEnv`, which already holds the runtime's `envs` and the service's variables
  4. `accountEnv`'s `HOME`, `USER`, `LOGNAME`, `SHELL` and `PATH`

  Only the build gets this map. Nothing changes for cells.
- **Build log**: the first line says `warm`, `empty`, or `cleared on request`.
- **Usage** (`measureRepoUsage`): its `zfsSpace(root, 2, "used")` stops at `repos/<namespace>/<service>`, and the cache is one level below that. So `caches` needs its own read.
  - **Which caches:** the store service of every entry in `snap.Repos` (`GitStore`, or the service itself) and of every release in `snap.Releases` (`GitStoreService()`). Deduplicate them, then read `used` of `repos/<namespace>/<store>/cache` for each, skipping caches that don't exist.
  - **The parent's own usage:** a store service may not be in `snap.Repos` on this runner, because the parent has no cells or releases here. Then its service dataset's `used` is missing from `services`, though it holds the family's Git store and cache. Read it and add it to `services` too. Otherwise `used.repos` plus `used.build_caches` falls short of `repo_mb`, which the namespace's `used` still measures in full.
- **Flag**: a runner config option, `build_cache` (default off). When it's off, nothing is created or mounted, so step 1 can be tried on the development VM first.

### Console

Ships with the rest of step 1. Nothing else clears the cache, and a full repository quota fails the next checkout, so the console is how a user gets the space back.

**Storage page** (`frontend/src/pages/Storage.tsx`, `frontend/src/pages/Repositories.tsx`):

- The first usage card's label becomes **Repository & build cache storage**, and its description "Source files, Git checkouts and build caches". The number and the limit don't change: `repo_mb` against `limit_repo_mb`, the namespace's repository quota.
- A new **Build caches** section, `BuildCachesSection`, sits between Repositories and Volumes, and is styled like the Repositories list (same frame, header row and narrow-screen stacking):
  - **Columns:** Build cache (the parent service's name and icon, linked to the service), Used by ("This service" or "`api` and 2 branches"), Disk used.
  - **Sorting:** largest first, then by name.
  - **Data:** `used.build_caches` from the namespace usage, joined with the services the page already loads, so no new request is needed. Branch counts come from `services.parent`.
  - **Row menu:** **Clear build cache**, which asks first. On a family it says the cache is shared: "This clears the build cache for `api` and its branches. Their next builds download and compile everything again."
  - **Empty state:** "No build caches yet", and "A build cache appears here after a service's first build."
- The Repositories list's Disk used now excludes the cache (see Usage above). Its description stays "Source files used to build your services."
- `frontend/src/lib/pb.ts`: add `build_caches?: { service_id: string; bytes: number }[]` to the usage type, documented like `repos`.

**Service page** (`frontend/src/pages/Service.tsx`, `BuildCard`):

- A **Build cache** row with the size, or "Empty", and a **Clear build cache** button. The button asks before clearing: "The next build downloads and compiles everything again."
- On a parent with branches, and on a branch, the row also says "Shared with `<parent>` and its branches", and clearing it says the whole family's cache is cleared.
- No Clear button tied to failure messages. The quota-full sentence (`repoStorageFull`: "This namespace has run out of repository storage…") is only what a checkout returns. A write inside the build jail that hits the same quota comes back as the build's own output, so matching that sentence would miss those failures. The Build cache row and the Storage page offer Clear on their own, whatever failed.
- `repoStorageFull` in the runner (`repos.go`) mentions the cache, so the checkout's message points at it: "This namespace has run out of repository storage. Clear a build cache, make the repository smaller, or ask your administrator for a higher limit."
- A line in the build-script help about `$ANGEL_BUILD_CACHE`.
- Copy follows the console style: no system details. Say "build cache", not dataset names or variables.

**Namespace page** (`frontend/src/pages/Namespace.tsx`): the **Repository** meter already counts every dataset under `repos/<namespace>`, caches included, because it reads `repo_mb`. Its label becomes **Repository & build cache**, to match the Storage page.

### Tests

- **Runner unit tests:**
  - Environment precedence, with `runner.build_cache_envs` unset, empty and set.
  - A branch build resolves to the parent's cache.
  - A missing `angelcloud:generation` (`-`) counts as 0: a new cache with generation 0 is kept, not wiped.
  - A real generation mismatch triggers a recreate.
  - The fstab line.
  - Flag on: `reconcileReleases` doesn't pick up a branch's release while its parent is checking out or building, and the other way round. Releases of other families still start.
  - Flag off: scheduling is exactly today's, keyed by service.
  - `a.building` holds the release's own service in both cases, so `reconcileServiceDrops` never drops a branch that's checking out or building.
  - The waiting line is written once, names the sibling, and isn't written for a release without a build script.
  - Usage: a branch on a runner where its parent has no cells or releases reports the parent's cache in `caches` and the parent's dataset in `services`. This holds while the branch builds and after its build finishes.
- **Backend tests:**
  - The clear endpoint: writer only, and it increments the parent's generation from a branch.
  - `used.build_caches` is summed across runners, and `used.repos` excludes the cache, so the two add up to `repo_mb`.
  - The generation reaches the snapshot.
  - `fillRepoState` sets `GitStore` on a branch's `Repo` entry, also when its parent has nothing on that runner.
  - `build_cache_generation` can't be set through the collection API, on create or on update (`backendFields`).
  - The config schema rejects bad values.
- **Host test** (`zfshost` tag, throwaway pool):
  - The cache is created encrypted under the namespace root, mounted read-write only in the build jail, and kept across two builds.
  - It's recreated on a new generation, and has no quota of its own.
  - It's counted in the namespace quota and destroyed by the repository sweep.
  - A branch build mounts the parent's cache and creates none of its own.
  - `caches` reports the cache's `used`, and the parent's service `used` includes it.
- **Development VM:** build a Node, a Rust and a Python app twice each, recording cold and warm build time. Then build a branch of one and confirm its first build is warm.
- **Console:** on the Storage page, the build cache list shows each family once with its branches counted. The repository and cache rows add up to the card's total, also with a branch on a runner its parent isn't on. Clearing from the list empties the cache on the runner's next reconcile.

**Done when:** the flag is on on the development VM, warm builds are measurably faster, a branch's first build is warm, clearing works from the Storage page, the parent and the branch, and the Storage page lists the caches inside the repository & build cache total.

## Step 2: docs

- Move the outcome into [architecture.md](architecture.md#builds) (storage tree, mounting, environment, clearing). Remove "build caches" from its known limits.
- Update [branches.md](branches.md): the shared cache next to the shared Git store.
- [collections.md](collections.md): `services.build_cache_generation`, and `runner.build_cache_envs` in the platform config keys table.
- [build-cache.md](build-cache.md): the `caches` map in place of the nested usage object, and the Storage page's build cache list under Reporting. Then mark it built.

## Order and size

| Step | Repositories | Size |
|---|---|---|
| 1. Family build cache, with its console | backend, runner, frontend | medium |
| 2. Docs | docs | small |

Land each step as its own change in its repository. The runner flag keeps step 1 inert until it is tested on a development VM.
