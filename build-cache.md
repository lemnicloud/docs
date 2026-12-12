# Build cache

Status: built. Backend, runner and console, November 2026.

A cache that survives between builds, so package managers and compilers don't start from nothing on every deploy. Every service has its own, and a [branch](branches.md) shares its parent's, the same way it already shares its parent's Git store. Everything is stored under the namespace's repository dataset and counts against its repository quota. The runner creates and mounts the cache for every build.

## Before persistent build caches

Every build started cold:

- **The checkout is cleaned.** A release's checkout is a ZFS clone of the previous release's, then `git checkout --force` and `git clean -ffdx` (see [architecture.md](architecture.md#builds) and `checkout` in the runner's `repos.go`). The clean removes everything git doesn't track, ignored files included, so `node_modules/`, `target/`, `.venv/` and `.next/` from the last build are gone. Only volume mount points are kept. This is deliberate: build output from one release must not leak into the next, and a build runs untrusted code with the checkout writable.
- **The build's home is thrown away.** The build jail's root is a writable clone of the runtime template, destroyed when the build ends (`builds.go`). Package managers keep their downloads under `$HOME` (`~/.npm`, `~/.cargo/registry`, `~/.cache/pip`, `~/go/pkg/mod`), so those go with it.
- **A branch's first build is cold too.** A branch already fetches into its parent's Git store, so its first fetch is incremental (see [branches.md](branches.md#shared-git-store)), but its build starts with nothing cached.

So `npm ci` downloads every package on every deploy, `cargo build` fetches and compiles every crate, and `pip install` fetches every wheel. Deploys are slower than they need to be, and the same bytes cross the network again and again.

## Goals

- Later builds of a service, and of its branches, reuse what earlier builds of that family downloaded or compiled.
- A new branch's first build is warm: it uses its parent's cache.
- Nothing changes about what a release contains: the checkout is still cleaned, and cells see only the checkout.
- No new trust between families: a family's cache is written and read only by that family's builds.
- The cache is visible and costs what it stores, like the rest of repository storage, and the user can clear it.
- Everything is counted once, against the namespace's repository quota, and nothing is stored outside `repos/<namespace>`.
- Existing build scripts keep working unchanged and get faster without edits.

## Non-goals

- Sharing a cache between families, namespaces or runners.
- Caching `node_modules` or other output inside the checkout. Package-manager caches make reinstalling fast enough, and keeping output in the tree is exactly what the clean prevents.
- Layer caching of the whole build, or skipping the build when nothing changed.

## Design

### Storage

A **family** is a service and its branches. A service without branches is a family of one. Each family has one Git store and one build cache on each runner it builds on, both under the family's parent:

```
repos/<namespace>                 quota and encryption key: the namespace's repository quota
├── <parent>
│   ├── git                       Git store: the family's (built, see branches.md)
│   ├── cache                     build cache: the family's (new)
│   └── <release>                 the parent's release trees
├── <branch>
│   └── <release>                 the branch's release trees. No git, no cache of its own
└── <other service>
    ├── git
    ├── cache
    └── <release>
```

- **Found like the Git store.** A release's builds use the cache of the service its Git store belongs to: `GitStoreService()` in the runner, which is the parent for a branch and the service itself otherwise. No new protocol field names it. An editor-source service has no branches, so its cache is its own.
- **Created on first use,** by the runner, just before the family's first build on that runner. Owned by `svc`, mode `0700`.
- **Encrypted like the rest of the namespace's repositories,** since it inherits from `repos/<namespace>` (see [encryption.md](encryption.md)). A locked namespace can't build anyway.
- **Counted in the repository quota.** The `zfs quota` on `repos/<namespace>` counts every dataset under it, so the cache is limited and billed as repository storage with no new mechanism. One cache per family means a family's dependencies are stored once, not once per branch.
- **Per runner.** A family that builds on two runners has a cache on each, like its Git store. A branch placed on another runner than its parent starts cold there. Branches with copied volumes run on their parent's volume runner, so in practice they usually share one.
- **Lifetime.** A parent can't be deleted while it has branches, so the cache is never removed under a branch. Deleting a branch leaves it. Deleting the parent, once it has no branches, removes it with the rest of `repos/<namespace>/<parent>` in the repository sweep (see [architecture.md](architecture.md#repository-sweep)).

### Mounting

The build jail gets one more fstab line, after the checkout's:

```
<cache mountpoint>  <jail root>/var/cache/angel  nullfs  rw  0 0
```

- **Read-write, with exec.** Compilers run what they build from the cache (Cargo build scripts, for one), so `noexec` would break them. Only the family's own builds ever see it (see [Security](#security)).
- **Only in build jails.** Cells never mount the cache. Their `/srv` stays the read-only release tree, and their jail root stays read-only.
- **Fixed path.** `/var/cache/angel` exists in no runtime template today. The runner creates the mount point in the build jail's writable clone before mounting, and checks that no component of the path is a symlink, as it already does for volume mounts.
- **One checkout or build at a time per family.** Package managers differ in how well they handle two processes writing one cache, so the runner picks up only one release of a family at a time, from checkout through build. A branch's release waits while its parent checks out or builds on the same runner, and the other way round. When the waiting release has a build script, its build log says so: "Waiting for `api` to finish. It shares this service's build cache." Releases of different families still run side by side.

### Environment

The runner always sets one variable in the build's environment: `ANGEL_BUILD_CACHE=/var/cache/angel`, for build scripts that want to cache something themselves. Which tools are pointed at the cache, and where, is the operator's: a new optional `platform_config` key, `runner.build_cache_envs`, holds the variables. Nothing about a specific package manager is hardcoded in the runner, as nothing about a specific runtime is.

- **Value:** a JSON object of variable names to plain string values, no templating, like a runtime's `envs`. Its `schema` requires names that are valid environment variable names and string values:

  ```json
  {
    "type": "object",
    "propertyNames": {"pattern": "^[A-Za-z_][A-Za-z0-9_]*$"},
    "additionalProperties": {"type": "string"}
  }
  ```

  The pattern is the runner's `envKeyRe` (`host.go`), which already drops any other name from a jail's environment.
- **Reaches runners like any key:** platform config is in every runner's snapshot, so a change applies from the next build, with no deploy.
- **Unset or `{}`:** only `ANGEL_BUILD_CACHE` is set. Tools keep their defaults under `$HOME`, which is thrown away, so nothing is cached unless a build script uses `$ANGEL_BUILD_CACHE` itself. There is no built-in list.
- **Builds only, never cells.** The variables are added to the build's environment in the runner. Cells don't get them, and they don't mount the cache.

**Precedence**, weakest first:

1. `ANGEL_BUILD_CACHE`
2. `runner.build_cache_envs`
3. The runtime's `envs`
4. The service's run and build variables
5. `HOME`, `USER`, `LOGNAME` and `SHELL` (`accountEnv` in the runner's `host.go`)

The runner preserves an explicitly supplied `PATH`, including one from runtime `envs`. When absent, it defaults to `/usr/local/bin:/usr/bin:/bin`. Values are literal: use a complete path list rather than `$PATH`.

So a runtime or a service that sets one of these itself keeps its choice. Setting one to an empty value doesn't disable the tool's cache directly: it falls back to the tool's own default under `$HOME`, which is discarded after the build, so in effect nothing is cached for that tool.

**A complete value.** The operator writes what fits their runtimes. This one covers the common package managers and compilers, one directory per tool:

```json
{
  "XDG_CACHE_HOME": "/var/cache/angel/xdg",

  "npm_config_cache": "/var/cache/angel/npm",
  "YARN_CACHE_FOLDER": "/var/cache/angel/yarn",
  "YARN_GLOBAL_FOLDER": "/var/cache/angel/yarn-berry",
  "npm_config_store_dir": "/var/cache/angel/pnpm-store",
  "BUN_INSTALL_CACHE_DIR": "/var/cache/angel/bun",
  "COREPACK_HOME": "/var/cache/angel/corepack",
  "DENO_DIR": "/var/cache/angel/deno",

  "PIP_CACHE_DIR": "/var/cache/angel/pip",
  "UV_CACHE_DIR": "/var/cache/angel/uv",
  "POETRY_CACHE_DIR": "/var/cache/angel/poetry",
  "PIPENV_CACHE_DIR": "/var/cache/angel/pipenv",
  "PDM_CACHE_DIR": "/var/cache/angel/pdm",

  "CARGO_HOME": "/var/cache/angel/cargo",
  "GOMODCACHE": "/var/cache/angel/go/mod",
  "GOCACHE": "/var/cache/angel/go/build",
  "ZIG_GLOBAL_CACHE_DIR": "/var/cache/angel/zig",
  "CCACHE_DIR": "/var/cache/angel/ccache",
  "SCCACHE_DIR": "/var/cache/angel/sccache",

  "BUNDLE_USER_CACHE": "/var/cache/angel/bundler",
  "COMPOSER_CACHE_DIR": "/var/cache/angel/composer",

  "GRADLE_USER_HOME": "/var/cache/angel/gradle",
  "COURSIER_CACHE": "/var/cache/angel/coursier",
  "NUGET_PACKAGES": "/var/cache/angel/nuget",

  "HEX_HOME": "/var/cache/angel/hex",
  "REBAR_CACHE_DIR": "/var/cache/angel/rebar3",
  "PUB_CACHE": "/var/cache/angel/pub",
  "CABAL_DIR": "/var/cache/angel/cabal",
  "STACK_ROOT": "/var/cache/angel/stack"
}
```

JSON has no comments, and the blank lines only group the entries here. The stored value is the same object.

| Group | Variables | Notes |
|---|---|---|
| Catch-all | `XDG_CACHE_HOME` | Covers tools that follow XDG and have no variable of their own here, such as node-gyp's headers and pre-commit |
| JavaScript | `npm_config_cache` (npm, npx), `YARN_CACHE_FOLDER` (Yarn 1), `YARN_GLOBAL_FOLDER` (Yarn 2+ global cache), `npm_config_store_dir` (pnpm store), `BUN_INSTALL_CACHE_DIR`, `COREPACK_HOME` (package-manager binaries Corepack downloads), `DENO_DIR` | pnpm reads `npm_config_*` settings from the environment. Check on the development VM that the store moves |
| Python | `PIP_CACHE_DIR`, `UV_CACHE_DIR`, `POETRY_CACHE_DIR`, `PIPENV_CACHE_DIR`, `PDM_CACHE_DIR` | Download and wheel caches only. Packages still install into the checkout's virtualenv |
| Rust, Go, C | `CARGO_HOME`, `GOMODCACHE`, `GOCACHE`, `ZIG_GLOBAL_CACHE_DIR`, `CCACHE_DIR`, `SCCACHE_DIR` | `CCACHE_DIR` and `SCCACHE_DIR` only matter when a build uses ccache or sccache |
| Ruby, PHP | `BUNDLE_USER_CACHE`, `COMPOSER_CACHE_DIR` | Bundler's download cache. Gems still install where `BUNDLE_PATH` says |
| JVM, .NET | `GRADLE_USER_HOME`, `COURSIER_CACHE` (sbt, Mill, Scala CLI), `NUGET_PACKAGES` | |
| Others | `HEX_HOME` (Elixir packages), `REBAR_CACHE_DIR` (Erlang), `PUB_CACHE` (Dart), `CABAL_DIR`, `STACK_ROOT` (Haskell) | `STACK_ROOT` also holds the GHC versions Stack installs, so it can get large |

**Left out on purpose:**

- **`XDG_DATA_HOME`, `XDG_CONFIG_HOME`.** Data and settings, not caches. Moving them would make tools' settings persist between builds.
- **`RUSTUP_HOME`, `GOPATH`, `GEM_HOME`, `MIX_HOME`.** They hold toolchains or installed tools a runtime may have put in the template. Pointing them at the cache would hide those in builds.
- **`MAVEN_OPTS` with `-Dmaven.repo.local=…`.** It's the only way to move Maven's repository from the environment, and it would be replaced whenever a service sets its own `MAVEN_OPTS`, for memory say, which is common. A Maven service can add `-Dmaven.repo.local=$ANGEL_BUILD_CACHE/m2` to its build script instead.
- **`JULIA_DEPOT_PATH`, `BUNDLE_PATH`, `CARGO_TARGET_DIR`.** These move what the app needs at run time out of the checkout (see below).
- **`DENO_DIR` and run time.** Deno keeps downloaded modules in `DENO_DIR`, and cells don't mount the cache. A Deno app has to vendor its modules into the tree either way, because the build's home is thrown away today. Moving `DENO_DIR` only speeds the build up.

A value outside `/var/cache/angel` is allowed but isn't cached: it lands in the build's throwaway root.

- **Build output stays in the checkout.** None of these move what the cells run. In particular `CARGO_TARGET_DIR` is **not** set: Cargo would then write the binary outside `/srv`, and existing scripts that run `./target/release/app` would break. A service that wants incremental Rust builds can set `CARGO_TARGET_DIR=$ANGEL_BUILD_CACHE/target` itself and copy the binary into the tree.
- **Hard links across mounts don't work.** pnpm, Yarn and Bun link packages from their store into `node_modules` when they can. The store is on another filesystem, so they fall back to copying. Installs are still much faster than downloading, but use more space in the checkout than a same-filesystem store would.
- **Framework caches in the tree** (`.next/cache`, `node_modules/.cache`) are still cleaned. A build script can keep one by copying it in and out of `$ANGEL_BUILD_CACHE`. The console can suggest this in the build-script help.

### Limits and clearing

- **The namespace quota applies.** A full repository cap fails checkouts and builds today; a cache adds to what counts. Users see the cache's size and can clear it (below), so they can always get back under the cap.
- **No cache limit.** A cache has no quota of its own. Only the namespace's repository quota bounds it.
- **Only the user clears it.** Nothing in the backend or the runner clears a cache on its own: not for its size, not when a build fails, and not when the quota is full. A cache goes away only when a namespace writer clears it, or with its family when the parent service is deleted.
- **Clearing.** `POST /api/services/{id}/build-cache/clear`, for namespace writers, increments `services.build_cache_generation` on the family's parent, whichever family member it's called on. The snapshot carries that value on every repository entry for the family. On reconcile the runner compares it with the ZFS user property `angelcloud:generation` on the cache dataset. When they differ, and no build is using the cache, the runner destroys the cache and creates an empty one at the new generation. That frees the space before the next checkout, including when the repository quota is already full. A build that is already running keeps the cache until it finishes. The build checks the generation again before it starts.
- **Clearing is for the whole family.** Clearing from a branch clears its parent's cache too, since it's the same one. The console says so before it clears.
- **A failing build doesn't clear the cache.** A broken cache is rare and the user can clear it. Clearing automatically on failure would make every legitimate failure slow to retry.

### Repository quota

Everything here lives under `repos/<namespace>`, whose `zfs quota` is the namespace's repository quota (`reconcileQuotas` in `repos.go`):

```
repos/<namespace>
├── <parent>
│   ├── git                       Git store, shared by the family
│   ├── cache                     build cache, shared by the family
│   └── <release>                 release trees
└── <branch>
    └── <release>                 release trees
```

- **Counted once.** The family's Git store and cache are single datasets, stored once, however many branches use them.
- **Nothing outside it.** Caches are inside the namespace's dataset, so no cache space escapes the quota.
- **A full quota fails the build, as today.** The build cache adds to what counts. The checkout's quota message suggests clearing a build cache. A write inside the build jail that hits the quota fails with the build's own output, so the console doesn't tie **Clear build cache** to a failure message. The Storage page and the service's build settings always offer it.
- **Per service.** A parent's usage in `repo_usage` includes the family's Git store and cache, as its Git store is counted today. A branch's usage is its release trees.

### Reporting

- **Size.** The runner reports each service's `zfs used` in `repo_usage.services`, and each family's cache `used` in `repo_usage.caches`, a map from the parent service id to bytes. The usage API keeps `used.repos` as each service's bytes without its cache, and adds `used.build_caches` for the caches. The two add up to the service datasets. `used.repo_mb` stays the namespace dataset's `used`, which already includes the caches.
- **Console.** Storage lists build caches between repositories and volumes. Each row is the parent service, who uses it, and the disk used, largest first. The service's build card shows the size, or "Empty", and **Clear**. A parent with branches, and a branch, says the cache is shared, and Clear says the whole family is cleared. The namespace meter reads the same repository total, labeled "Repository & build cache".
- **Build log.** The first line says whether the runner created, reused, or reset the cache at `/var/cache/angel`.

### Runner protocol

- `Release` in the snapshot gains `build_cache_generation`: the family parent's current value when the snapshot is assembled. It only matters for releases that build. The cache is found from the existing `git_store`, so no field names it.
- `Repo` gains `git_store_service_id`, set on a branch to its parent, so a runner can find the cache when the parent has nothing else on that runner.
- `RepoDisk` gains `caches`, the map described above.
- Older runners ignore the new fields and build without a cache, as today. Older backends send no generation. A runner treats a missing one as generation 0.

## Security

- **Trust boundary: one family.** Build code is untrusted, so everything it writes to the cache is untrusted. Only later builds of the same family read it. A family builds from one repository, its members are in one namespace, and the same people can change every member's build script.
- **A branch can affect its parent's builds.** A branch builds code from a Git branch that may never be merged, possibly pushed by someone who can't push to the parent's Git branch. Whatever that build writes to the cache, the parent's next production build reads. This is accepted: it's the cost of sharing one cache, and a family that can't accept it shouldn't use branches for untrusted Git branches. Clearing the cache removes anything planted.
- **Never in cells.** Cells don't mount the cache, so nothing a build plants there runs in production unless the build itself copies it into the checkout, which it could already do.
- **Never read by root.** The runner only creates, measures, destroys and mounts the dataset. It never reads or follows files inside it, so a planted symlink or file can't reach the host. Git metadata stays in `git`, never in the cache.
- **Same isolation as today.** The build jail keeps the cells' network isolation and the service's tier limits. The cache adds disk space, not reach.

## Alternatives considered

- **Keep `node_modules` and `target/` in the checkout** by skipping `git clean` for them. Rejected: build output would leak between releases, cells would see stale dependencies, and the clean is the defense against a build planting files for the next checkout.
- **A cache per service, a branch's seeded as a ZFS clone of its parent's.** The branch could never write what the parent reads. Rejected for complexity: a parent's cache couldn't be destroyed while a branch's clone depended on it, so clearing would need renamed, deferred-destroy datasets, and each branch would drift from the parent and grow its own copy.
- **Starting a branch's first checkout from a ZFS clone of its parent's tree.** Would store the files the two Git branches share once instead of twice. Not done: the clone ties the parent's and the branch's release datasets together, so promoting either one can leave the other unable to destroy its old releases. That's a lot of risk to save one working tree per branch, usually small next to dependencies and build output.
- **Seeding a branch by copying files** (`copy_file_range`, as branch volumes are copied). No dependency between datasets, but ZFS charges cloned blocks to each dataset that references them, so it would count twice against the quota.
- **One cache per namespace.** Fewer cold starts across a namespace's services, but services with different runtimes and toolchains would share files and could break each other, and one service's build could poison another's. Per family matches the family's shared Git store.
- **A shared cache per runtime or per runner.** The largest hit rate, and the worst trust model: any tenant's build could poison any other's. Rejected.
- **A remote cache** (an S3 bucket or the backend). Survives moving runners, but every build moves the whole cache over the network and the backend becomes part of every build. Not worth it while builds mostly stay on one runner.

## Rollout

After upgrading the runner, existing services and branches get a family cache on their next build. The runner ignores legacy `build_cache` values in its bootstrap configuration.

## Testing

- **Runner unit tests:** the environment (the precedence above, `runner.build_cache_envs` unset or invalid), the cache a branch's build resolves to, the generation check, the fstab line.
- **Host test** (build tag `zfshost`, on a throwaway pool like the encryption test): the dataset is created encrypted under the namespace root, mounted read-write only in the build jail, kept across two builds, recreated on a new generation, counted in the namespace quota, and destroyed by the repository sweep.
- **Host test, branches:** a branch's build mounts its parent's cache and creates none of its own; a branch build waits for a parent build on the same runner; deleting the branch leaves the cache.
- **On the development VM:** deploy a Node app, a Rust app and a Python app twice each, and record build time and bytes fetched cold and warm. Then create a branch of each and record its first build against the parent's warm one.

## Open questions

- **Checking the value on the development VM.** Each variable is the tool's documented setting, but whether a tool honors it under FreeBSD, and in the versions the runtimes ship, needs a build per runtime. pnpm's store and Bundler's cache are the two most worth checking.
- **Turning it off per family.** Clearing covers a bad cache. An off switch would save the space for a family that doesn't benefit, or keep branch builds away from a parent's cache; unclear whether it's worth the extra setting.
