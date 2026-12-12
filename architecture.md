# Architecture

angelbase is a fly.io/Heroku-style PaaS. Users point a service at a git repository or paste a single source file, then give it an entrypoint. The runner materializes that source in ZFS and runs it in FreeBSD jails on a runtime the operator defines. A kproxy edge routes each web service's subdomain to its jail, and a PocketBase control plane holds the desired state of everything.

Related docs:

- [namespaces.md](namespaces.md): resource ownership and access control
- [frontend.md](frontend.md): console UI and design system

## Principles

1. **Control plane and data plane are separate.** The backend (PocketBase) is the source of truth for what should run. The load balancer and runners keep serving with their last known state when the backend is down. A backend outage means "no deploys", never "services offline".
2. **Level-triggered reconciliation.** Every agent converges toward the latest full desired state. A new revision makes the next reconcile happen sooner.
3. **Dynamic platform configuration.** The platform's own configuration lives in the backend and is watched, validated and applied live; its components get only a small bootstrap file. Services, like on any major PaaS, are configured with environment variables (see [Services: environment variables](#services-environment-variables)).
4. **Nothing belongs to a user.** Every resource belongs to a namespace. Users get access through namespace membership. See [namespaces.md](namespaces.md).
5. **Admins install, the backend coordinates.** The backend never installs or provisions anything. Admins install every component (backend, runners, kproxy, the access log collector, VictoriaLogs, VictoriaMetrics) and register it with the backend: runners join with a pool token, and edges and other services are registered with the URL the backend should talk to.

## Vocabulary

```
namespace          who owns it
└─ service         git or one editor file, plus how to run it (type: web | worker)
   ├─ release      one immutable source snapshot and environment, on one runtime version
   ├─ deployment   rolling the service's cells onto a new release (a deploy or a variable change)
   └─ cell         the smallest unit of deployment: one jail running one release of the service
runtime            an operator-defined jail base, from a minimal FreeBSD userland (`none`) to one with a language runtime (for example node24)
region             where services run, for example sgp1 (Singapore): runner pools, edges, networks, and its own services, S3 and pages domains
runner pool        a group of runners with the same specification in one region, for example all amd64 hosts
tier               a named cell size (CPU, memory, limits) tied to one runner pool, for example x1; unique per region
```

- **Service types:** `web` services get a subdomain and receive HTTP traffic. `worker` services run continuously with no route.
- **Cells.** A service runs as `cell_count` identical cells, each one jail. Scaling means more cells (or a bigger tier). A cell never changes: a new release or new variables mean new cells, rolled in slot by slot, with the old cell in a slot stopped only once its replacement is healthy. On the development VM, rolling 3 cells took 2–4s with no failed requests under load.
- **"service" means an angelbase service** in user-facing text. In runner code, which also deals with rc.d services and `service(8)`, use "workload" for what a service runs inside a jail.

## Overview

```text
                   service HTTP/HTTPS/HTTP3
       Internet ───────────────────────────► kproxy ──────────► service cells
                                                ▲                   ▲
                                                │ gRPC snapshots    │
                                                │ routes + TLS      │
    separately hosted console/API ──────────► backend ◄──────────► runners
                                             PocketBase         FreeBSD hosts
                                             encrypted TLS      jails + ZFS

    kproxy access log ──► kproxy-logs-ingest ──► VictoriaLogs
    runner application logs ──────────────────► VictoriaLogs
    vmagent ──────────────────────────────────► VictoriaMetrics
```

## Repositories

| Repository | Language | Contents |
|---|---|---|
| `docs` | Markdown | Design docs (this repository) |
| `backend` | Go | PocketBase as a framework: collections, hooks, scheduler, the runner gRPC service, log and metrics query proxies |
| `frontend` | TypeScript | Client-rendered SPA console served under `/app`, and the public landing page at `/`. The backend fills that page's sizes block and its sample host. Not a PWA (see [frontend.md](frontend.md)) |
| `runner` | Go | Per-host agent: runtime builds, service builds, jails, ZFS, networking, config injection, log capture, metrics |
| `kproxy` | Rust | Stateless HTTP/1.1, HTTP/2 and HTTP/3 edge; backend supplies routes and certificates over gRPC. See [kproxy.md](kproxy.md) |
| `kproxy-logs-ingest` | Go | Tails `kproxy-access.log` and posts each line to its VictoriaLogs tenant. See [log-ingest.md](log-ingest.md) |

Shared types live in the backend's `api` package (`angelcloud/backend/api`), which the runner imports. The runner protocol is [runner-grpc.md](runner-grpc.md). It can move to its own repository later if that gets awkward.

## Domains

- **Console:** `angelbase.example`. `/` is the public landing page. The backend reads `landing.html` and, on each request, fills the sizes block (a table of tiers per tier group, with a region switch when several regions have tiers) and the sample host from the services domain of the first enabled region. It fills that same host into the console's `index.html`. `/app/*` serves the console's static files, `/api/*` and `/_/*` go to PocketBase. With a certificate browsers trust (a DNS provider, certificate files, or ACME), plain HTTP on the console and S3 hostnames redirects to HTTPS and the console sends HSTS. Without one, for example on the development VM with Caddy's internal CA, plain HTTP keeps serving them.
- **Services:** `<service>.<namespace slug>.<services domain>`, where the services domain is that of the service's [region](regions.md) (`regions.services_domain`), for example `odoo.acme.apps.example` when the region's services domain is `apps.example`. Each is a separate parent from the console, so services cannot set cookies on the console domain. Add each parent to the Public Suffix List later so services cannot set cookies for each other. There is no platform-wide services domain: each region has its own, and a service's region is its tier's. Each region's edge serves only that region's services. Only `web` services get a hostname and routes. `worker` services have none. The service name and the namespace slug are separate labels. `my-app` in `acme` is `my-app.acme`, and `web` in `app-acme` is `web.app-acme`. The old one-label form `<name>--<slug>` is not served.
- Service names are unique within a namespace, not across the platform. They are DNS labels of 3 to 50 characters (`^[a-z0-9][a-z0-9-]{1,48}[a-z0-9]$`), and a [branch](branches.md)'s name can take the whole 63-character label. Slugs are at most 24 characters and cannot contain `--`. A few names are reserved (`www`, `api`, `admin`, `app`, `status`, ...).
- **Pages:** `<page>.<namespace slug>.<pages domain>`, where the pages domain is the page's region's `regions.pages_domain`. A page is a static site served from its own root folder of a public S3 volume, which may also be attached to a service: kproxy serves the volume's objects with `index.html`, clean URLs, an optional SPA fallback and a `404.html`, sets content types from each file's extension, and compresses text. Uploads stay on the volume's S3 endpoint. A page can also serve on custom domains. See [pages.md](pages.md) and [custom-domains.md](custom-domains.md).
- Custom domains are optional, verified by a CNAME to the service hostname, and served with backend-managed ACME TLS. Web services have a Custom Domains tab. See [custom-domains.md](custom-domains.md) for permissions, lifecycle and edge setup.

## Load balancer

kproxy serves public web-service traffic and opted-in direct S3 namespaces on TCP 80/443 and UDP 443. The backend owns all persistent edge state: routes, credentials, certificate issuance/renewal, and namespace-encrypted certificate storage. The authenticated edge gRPC service supplies complete snapshots; kproxy validates and swaps them in memory. A running process keeps its last valid snapshot during a backend outage. A restarted process waits for the backend.

- **Deployment:** build on a separate builder or cross-compile for the target FreeBSD architecture. Production needs the binary and base OpenSSL libraries. `kproxy` supervises it; its protected environment supplies the backend URL, edge ID and credential.
- **Pages:** a page host is matched before routes and served from a public volume's objects; an unavailable page answers a branded 503, and an unknown host answers 404.
- **Routing:** only public web services get hosts. Primary/additional ports resolve against each cell's deployed release. A service may route to its own additional ports or another web service's primary port. Ready cells can overlap during rollouts; kproxy balances by active requests with bounded connection failover.
- **Certificates:** the backend uses CertMagic with encrypted database storage. Namespace TLS assets derive a separate cipher from the namespace key; keys never leave the backend. Proxies receive only the serving certificate/key pairs over gRPC and retain them in memory. ACME HTTP-01 lookups ask the backend directly through gRPC; DNS-01 credentials are resolved in the backend environment.
- **Defaults:** forwarding headers, identity headers, security headers, compression, and editable baked-in error pages live in the proxy codebase. The `edge_configs` collection and UI remain present but are ignored. Console/API and S3 hosts are not proxied to the backend. Enabled S3 namespaces use authenticated direct runner streams; ListBuckets is a backend metadata RPC.
- **Access logs:** stdout uses the Caddy JSON shape with trusted tenant/service fields. The launcher appends to `kproxy-access.log`; `kproxy-logs-ingest` tails it through a durable queue into VictoriaLogs. stderr goes to `kproxy.log`. Unknown-host traffic uses tenant `"0"`. Log retention is operator-managed.
- **Trust:** `edges.trusted_proxy_cidrs` and `client_ip_headers` determine which peers may supply client addresses. Legacy Caddy `caddy_apps` settings are not applied by kproxy.
- **Health:** loopback `/healthz`, `/readyz` and `/metrics` report liveness, snapshot revision and HTTP/3 readiness without revealing credentials or certificates.

The Caddy renderer and the `driver` field have been removed; rollback is redeploying the previous kproxy binary. Active edges authenticate with their `token_hash`, and the backend no longer reconciles a Caddy admin endpoint. See [kproxy.md](kproxy.md) for protocol details, limitations, and certificate migration; [deploy.md](deploy.md) covers deployment and the collector rename.

## Backend

PocketBase used as a Go framework, so hooks, cron jobs and custom endpoints live in the same binary.

### Collections

Field-level schemas and access rules: [collections.md](collections.md).

| Collection | Purpose |
|---|---|
| `users` (auth) | People. Own nothing directly. |
| `namespaces`, `namespace_members` | Ownership and access. See [namespaces.md](namespaces.md). |
| `services` | Name, namespace, `type`, either `repo_url` + `ref` or `source_filename` + `source_code`, `root_dir`, `runtime`, `entrypoint`, `port`, health path, `tier`, `cell_count`, `desired_state` (running/stopped), plus `release` (what its cells should run) and `env_version`, both written by the backend |
| `cells` | One jail running one release of a service: release, runner, slot, tier, placed resources, `desired_state`, plus `actual_state`, ip, `ready_at`, restarts and last exit reason reported by its runner |
| `env_vars` | A service's environment variables: key, encrypted value, secret flag and an `immutable` flag. Read and written only through `/api/services/{id}/env`. |
| `runtimes` | Operator-managed runtime definitions: packages, files, setup commands, envs, smoke tests, pools. See [Runtimes](#runtimes). |
| `runtime_versions` | Built runtime versions per pool, written by runners: version, definition hash, status, snapshot, FreeBSD version, packages, audit |
| `regions` | Platform-managed: name, display name, country, services domain, S3 domain, pages domain, order, enabled. Pools, edges and networks belong to one. See [regions.md](regions.md). |
| `runner_pools` | Platform-managed: name, region, overcommit ratios, labels, join tokens. See [Runner pools and tiers](#runner-pools-and-tiers). |
| `tiers` | Platform-managed: name, pool, CPU, memory, process and file limits, public flag, order, enabled. Disk is not part of a tier. |
| `releases` | Service, Git `ref` or the snapshotted editor filename and code, content-derived `commit_sha`, runtime version, entrypoint and port at deploy time, `status` (`queued` / `checking_out` / `building` / `ready` / `failed`), runner, version number, `env_version`, `reason` (`deploy` / `env`) |
| `runners` (auth) | Hosts, which log in as records: pool, reported arch, CPU and memory, allocatable capacity, labels, heartbeat, private address, WireGuard public key and node address, jail subnet |
| `edges` | kproxy edges registered by the admin: region, private address, hidden token hash, DNS and certificate files, trusted proxy ranges and client-IP headers, traffic capabilities, last applied revision, status |
| `pool_join_tokens` | One-time tokens that assign a registering runner to a pool |
| `networks` | Namespace-defined private networks: namespace, name, region, IP range, VXLAN ID. Services join one through `services.network`; cells record their address. See [networks.md](networks.md). |
| `volumes` | Persistent ZFS datasets mounted at a directory under `/srv`, pinned to the runner the service runs on. See [Volumes](#volumes). |
| `pages` | Namespace-defined static sites: namespace, name, region, an optional public volume and root folder, SPA and enabled flags, plus custom domains. See [pages.md](pages.md). |
| `domains` | Custom domains and verification status |
| `deployments` | Source preparation and rollout records with status events |
| `platform_config` | Platform settings, scoped `global` or `runner:<id>`, with a JSON schema per key |

Runners being an auth collection means API rules like `runner = @request.auth.id` limit each runner to its own releases and services.

### Custom logic

- **Deploy:** `POST /api/services/{id}/deploy` (optionally with a Git `ref`) snapshots the service's Git or editor settings into a queued release and assigns source preparation to a runner in the service tier's pool. Git push webhooks call the same path.
- **Placement:** a service's first deploy places it on a runner in its tier's pool. Later deploys keep its cells on that runner, where its source tree and volumes live. v0 puts all of a service's cells on one runner.
- **Rollout:** once a release is `ready`, the backend points the service at it and creates a new cell for every slot. When a slot's new cell is running and healthy, its old cell is set to stopped; the runner stops it and the cell record is deleted. The deployment succeeds when every slot has a healthy cell of the new release.
- **Reaper:** marks runners dead after missed heartbeats and moves services without volumes to another runner.
- **Personal namespaces:** a user-creation hook creates the user's personal namespace (see [namespaces.md](namespaces.md)).
- **Shell:** `POST /api/services/{id}/shell` gives a namespace writer, or an API key with Read + Write, a one-time ticket valid for 30 seconds. The console's Shell tab or `abcli service shell` opens `GET /api/shells/{ticket}`. The runner that hosts the cell receives `OpenShell` on its gRPC session and attaches on the Shell stream. The session is a pty running the runtime's `shell` as given, as `svc` on a cell of the current release (a running one first, then a starting one, lowest slot first), in the service's working directory, with that service's variables in the environment. An empty `shell` refuses the session. Bytes are copied and not stored. It ends when the console disconnects, or after 10 minutes without input. One shell per service.
- **Exec:** `POST /api/services/{id}/exec` runs one command without a pty, for `abcli service exec` and agents. It uses the same `OpenShell` path with a `command`: the runner runs the runtime's `shell` with `-c <command>` over pipes, sends stdin until EOF, streams stdout and stderr back separately, then the exit code. The backend returns them in one response, with output capped at 1 MB and a timeout of 1 to 600 seconds, after which the stream is closed and the runner kills the command. Up to four commands per service run at once, apart from the one interactive shell. Each is recorded as `service.exec` in the namespace activity log with its command text; output is not stored.

### Internal API

- Log and metrics query proxies for the console and CLI (see [Observability](#observability)).

Runners receive desired state, status, file operations, and shells on their gRPC session.

Logs and metrics never go into PocketBase's SQLite. Back up the database with Litestream or ZFS snapshots and `zfs send`.

## Deploying source

Services are deployed from Git or the console's single-file editor, not from container images. Both become a working source tree in a ZFS dataset on the runner, one dataset per release. An editor release snapshots its filename and contents into that dataset and uses a SHA-256 content identifier as its commit. Every cell of a release mounts that release's tree read-only at `/srv`. A new checkout writes a new dataset, so cells still running the previous release keep the files they started with.

**A service can have a build script** (`services.build_script`), run after its Git checkout or editor file is prepared in a throwaway jail of its runtime (see [Builds](#builds)). Without one, the source tree must already contain what the entrypoint runs.

### Runtimes

A **runtime** is the userland a service runs on: a minimal FreeBSD userland plus a language runtime, such as Node.js 24. Runtimes are defined as records in the `runtimes` collection, so operators create and change them live, like tiers and pools. Nothing about a specific runtime is hardcoded in the runner, and angelbase ships with no runtimes defined. The first one on the development VM is `none`: `FreeBSD-set-minimal-jail` only, no packages, for services whose repository contains a statically linked binary. `node24` below is an example of a fuller runtime.

Inside the runner, a built runtime version is a read-only ZFS dataset called a *template*. Users only ever see "runtime".

#### Definition (`runtimes`)

| Field | Example (`node24`) | Meaning |
|---|---|---|
| `name` | `node24` | Unique; what services select |
| `base_packages` | `FreeBSD-set-minimal-jail`, `FreeBSD-libexecinfo` | pkgbase packages from `FreeBSD-base`. Required and non-empty unless the runtime has a `parent` |
| `parent` | (none) | Base runtime this one is cloned from. Part of the definition hash |
| `base` | no | A FreeBSD base. Runners build it. Users never see it, and a service can't select it |
| `freebsd_release` | `15.1` on a base | Release the base installs. A child leaves this empty and uses its parent's. Part of the definition hash |
| `service_user` | (empty, meaning `svc`) | Login for UID 1000. Empty and `svc` do not change the definition hash |
| `packages` | `node24`, `npm-node24` | Packages from `FreeBSD-ports` |
| `files` | (none) | Extra files written into the template: path, contents, mode |
| `setup_commands` | (none) | Commands run in a chroot of the template after packages are installed. Operator-only. |
| `envs` | (none) | Fixed environment variables set for every entrypoint on this runtime, as plain key/value pairs with no templating. Set by the operator, not by users. |
| `required_envs` | `{"POSTGRES_USER": {"default": "postgres"}, "POSTGRES_PASSWORD": {"secret": true, "immutable": true, "description": "Used on first start"}}` | Variables the user must set before a service on this runtime deploys. `secret` forces the value to be stored as a secret. `immutable` locks the value after it is first saved. The flag is never cleared. The variable can be removed once it is no longer required. `default` is a starting value the console fills in on service creation. The user can change it before the first save. It is visible to users. Not part of the definition hash |
| `requirements` | `{"private_network": true, "services": [{"runtime": "mariadb"}]}` | Advisory needs for the new-service form. `private_network` asks for a private network. `services` lists runtimes that network should already contain, in the same namespace. The console can ignore them for this creation. The API does not enforce them. Not part of the definition hash |
| `min_cpu`, `min_memory_mb` | `0.5`, `512` | Smallest tier a service on this runtime may use. Zero means no minimum. Not part of the definition hash |
| `smoke_tests` | `node --version`, `node -e "require('node:https')"` | Must pass in a throwaway jail before a version is published |
| `pools` | `aarch64` | Runner pools to build it for |
| `enabled` | yes | Disabled runtimes can't be chosen for new services; existing releases keep running |
| `display_name`, `description`, `icon`, `sort_order` | `Node.js 24`, `Node.js 24 LTS with npm`, an SVG | What users see on the runtime card when they create a service. Presentation only: not part of the definition hash |
| `example_entrypoint` | `node server.js` | The Entrypoint input's placeholder when this runtime is selected. Presentation only |
| `example_source_filename`, `example_source_code` | `server.js`, a runnable Node HTTP server | The real initial contents of the single-file editor. The editor option is unavailable when either is empty. Presentation only; there is no fallback placeholder code. |
| `example_build_script` | `npm install` | The optional build-script input's placeholder on service creation and settings. Presentation only; it is not saved unless the user enters a script. |
| `example_build_script_prefill` | no | When set, the new-service form copies `example_build_script` into the build script. Otherwise that text is only the placeholder. Presentation only. Changing runtime replaces the field. |
| `example_entrypoint_editor` | `node server.js` | The command copied into Entrypoint when the user selects the single-file editor. Presentation only. |
| `compiled_default` | no | This runtime can publish one file. The new-service form shows Compiled, checked, when it is set. When it is off, the option is hidden and a service cannot set `compiled`. Presentation only. |
| `target_binary_example` | `bin/server` | Placeholder for the binary path when the source is a repository. Presentation only. |
| `target_binary_example_editor` | `server` | Value copied into the binary path when Code editor is selected. Presentation only. |
| `shell` | `/bin/sh` | The program a console shell runs. Empty means the runtime has no shell, and the console hides the tab. Not part of the definition hash |
| `application`, `entrypoint`, `default_port`, `private` | PostgreSQL: yes, `/usr/local/bin/angel-postgres`, `5432`, yes | Marks a ready-to-use application (see [Applications](#applications)). Not part of the definition hash |
| `required_mount_path` | `data` | The volume path under `/srv` for services on the runtime, such as an application's `data` or workerd's `.wrangler`. When set, service creation fills it in and the path can't be changed. Empty means the user chooses. Not part of the definition hash |
| `default_additional_ports` | `[{"port": 8072, "label": "websocket", "routes": [{"path": "/websocket"}]}]` | Extra listeners and path routes a new service starts with. A listener's position in the array is its slot (1–9), and its `routes` point at that slot on the new service. The console prefills them; users can change or remove them before creating. Presentation only; not part of the definition hash |

Every runtime gets the same platform invariants: UID 1000 with home `/home/svc` (login `svc`, or the runtime's `service_user`), the repository at `/srv`, the `/var/run` mount point with its syslog socket, `/tmp` and `/var/tmp` for scratch, `/etc/resolv.conf` pointing at `100.96.0.53`, and baked-in ldconfig hints.

A hook validates records before they are saved (package name syntax, env names, known pools) and computes a `definition_hash` over the fields that affect the template.

#### Built versions (`runtime_versions`)

| Field | Meaning |
|---|---|
| `runtime`, `pool`, `version` | Version numbers increase per (runtime, pool) |
| `definition_hash` | Which definition this version was built from |
| `status` | `queued` / `building` / `ready` / `failed` / `retired` |
| `snapshot` | `zroot/angelcloud/templates/<runtime>/v<version>@ready` |
| `freebsd_version`, `osversion` | For example `15.1-RELEASE-p6`, `1501000` |
| `packages` | Exact installed package versions |
| `size_bytes`, `total_bytes`, `audit` | `size_bytes` is `zfs used` (what this version added). `total_bytes` is `referenced` (the whole userland). `audit` is the `pkg audit` result. The build output is in VictoriaLogs account 0 |
| `parent_version` | The base version a child was cloned from | Empty for a base and for a runtime with no parent |
| `built_by`, `built_at` | Runner and time |

Runners write these records; operators read them.

#### Building a version

Builds are level-triggered like everything else: for each enabled runtime and each of its pools, the desired state is "a `ready` version whose `definition_hash` matches the current definition". Saving a changed definition therefore queues a new version; it never touches existing versions or running releases. A daily cron (`retireRuntimeVersions`, 00:00 UTC) only retires versions nothing uses. It does not queue a build. Running releases stay on the version they were deployed with. Package updates are an operator action: create a new base and point runtimes at it, or change the definition.

One runner in the pool builds. The build runs in the background, one version at a time. Heartbeats, cells, and service deploys keep running while packages install.

1. **Dataset:** `zroot/angelcloud/templates/<runtime>/v<n>`. A base or a runtime with no parent is an empty dataset. A child is a clone of its parent's ready snapshot on the same runner, and it waits while that snapshot is not there. Published versions are never modified.
2. **Packages:** copy the repository signing keys into the root, then `pkg --rootdir <root> install` the `base_packages` from `FreeBSD-base` and the `packages` from `FreeBSD-ports`. A base uses `ABI=FreeBSD:<major>:<arch>` and `OSVERSION` from `freebsd_release` (`15.1` is `1501000`), and the build fails when that is newer than the host kernel (`uname -K`). A child uses its parent's release. A runtime with neither still uses the host. A child can skip `base_packages`.
3. **Platform invariants, `files`, `setup_commands`.** UID 1000 is created or renamed to `service_user`. A clone already has the directories and `resolv.conf`. Files are written after the rename.
4. **ldconfig hints:** the same directories `/etc/rc.d/ldconfig` would use: `/lib`, `/usr/lib`, `/usr/local/lib`, and every directory a package listed under `/usr/local/libdata/ldconfig`. Jails never run `/etc/rc`. A cell mounts its own `/var/run` over the template, so it runs that again at start and the hints file lands in the private directory.
5. **Clean up:** remove the package cache and repository catalogues; keep the pkg database for auditing.
6. **Validate:**
   - `ldd` on every ELF file under `/usr/local`; any missing library fails the build. Ports assume a full base system: `node24` needs `libexecinfo.so.1`, which the minimal jail set lacks, and package dependencies don't say so.
   - The `smoke_tests` in a throwaway jail with no network.
   - `pkg --rootdir <root> audit -F`, recorded on the version's `audit`. Advisories are recorded, and the version still publishes. The fetched vulnerability file is removed before the snapshot. The package database stays.
7. **Publish:** snapshot `@ready`, `readonly=on`, and mark the `runtime_versions` record `ready` with its package list, size and audit result.

On the development VM, a child version's `size_bytes` counts only its additions on top of the base; `total_bytes` is the whole userland it sees (npm pulls in Python for node-gyp).

#### Rules

- **Never newer than the kernel.** A runtime version's `osversion` must not exceed the runner's kernel (`uname -K`): an older userland on a newer kernel works, the reverse breaks. The scheduler enforces this. When hosts move to a new FreeBSD release, existing versions keep running and new versions are built for the new release.
- **Build once per pool, then copy.** Package repositories change (quarterly updates), so building the same definition on two runners can give different bytes. Other runners in the pool receive the version with `zfs send … | zfs recv` over WireGuard, so every runner in a pool has identical templates.
- **Releases pin a version.** A release records the exact `runtime_versions` record it runs on. New versions never change running releases.
- **Moving services forward:** the console flags services on outdated versions, or versions with known vulnerabilities from a daily `pkg audit` of every version in use. "Upgrade" redeploys the current commit on the newest version; operators can trigger it across the fleet. An upgrade builds again rather than reusing the old build, because native modules may need recompiling.
- **Retention:** a version is kept while a service's current release, a cell, or a checkout or build still uses it, while a child version that is not retired lists it as `parent_version`, and while it is the newest ready version of an enabled runtime on that pool (so the next deploy has a template). A disabled base does not keep its newest ready version. The newest finished version is kept when it failed, so its build log stays until a newer build of that runtime finishes. Everything else that is `ready` or `failed` is marked `retired` when a new version becomes ready, and again by the daily job. The runner then destroys that ZFS dataset, children before the base they clone. The record is removed only after the dataset is. When the runner that built it is deleted or marked `dead`, no one will report the dataset gone, so the backend removes the retired record itself. Old releases lose the relation and keep the copied runtime, pool, and version number. Running services are not moved onto the new version by retention. Stay Current does that from the copy.

### Service code settings

| Field | Default | Meaning |
|---|---|---|
| `repo_url` | one source option | An `https://` or SSH (`ssh://` or scp-style) Git URL, without credentials. Mutually exclusive with editor source. |
| `git_secret` | optional | The Git secret a private repository's checkouts sign in with; required for SSH. See [secrets.md](secrets.md#services). |
| `ref` | `master` | Branch or tag to deploy. Resolved to a commit SHA at deploy time. |
| `source_filename`, `source_code` | one source option | A single safe filename and up to 512 KB of text, snapshotted into each release. Mutually exclusive with `repo_url`. |
| `root_dir` | `/` | The working directory, for monorepos ("Working directory" in the console); the entrypoint runs in `/srv/<root_dir>`. |
| `runtime` | (operator default, if set) | Which runtime to run on, for example `none`. |
| `entrypoint` | (required) | The command that starts the service, for example `./bin/server`. Runs exactly as given. |
| `compiled` | no | Publish one file instead of the checkout. Saved with the workflow. The next deploy uses it. Refused when the runtime's `compiled_default` is off. |
| `target_binary` | required when compiled | Path of that file, relative to the working directory. The published tree is that file, its parent directories, and an empty directory for each volume mount. |
| `port` | `3000` | The port a `web` service listens on. Every jail has its own IP, so all services can use the same port. |

### Release flow

```
release queued
  → runner (on the host), source tree repos/<namespace>/<service>/<release>:
      Git: fetch into repos/<namespace>/<service>/git, checkout --force, clean (excluding volume paths)
      editor: write the snapshotted file, identify it by SHA-256(filename + contents)
      when that commit and the build inputs match the running release, and that tree is still on the runner:
          discard this checkout and mark the release ready on the existing tree
      otherwise:
          with a build script: release = building, run it in a build jail (see Builds)
          compiled: copy target_binary into an empty dataset and swap it in for the checkout
          release = ready
    failure (unreachable repository, bad token, unknown ref, a failing build): the new dataset is destroyed, release = failed,
      with a plain-language reason. The full error goes to the runner's log
  → new cells on that runner roll in, slot by slot, mounting that release's tree
```

- **`/srv` is that release's source tree.** Cells of one release mount `repos/<namespace>/<service>/<release>` read-only at `/srv` with nullfs. An environment release has no dataset of its own. Its cells mount the release it was copied from (`releases.tree`). For Git sources, metadata lives in `repos/<namespace>/<service>/git` and the runner runs Git with hooks and fsmonitor disabled. `root_dir` is relative to this tree.
- **A deploy does not change the files under running cells.** Those cells keep mounting the previous release's dataset until the rollout replaces them. A cell that crashes and restarts comes back on its own release's tree. The new checkout is a clone of a snapshot of that previous dataset, taken from the files it has now. The snapshot remains while the previous dataset exists. Once that dataset is destroyed, the runner deletes the snapshot, so a finished rollout keeps only the tree its cells mount. A snapshot named `@next` left by an older runner is deleted on the next reconcile when nothing is cloned from it.
- **No rollback control yet.** The previous dataset is destroyed once nothing mounts it and it is not the service's current tree. The runner's next snapshot marks those checkouts, including ones left behind when their cell was removed. To go back, users restore the previous Git revision or editor contents and deploy again.
- **The binary must match the pool.** A statically linked binary only runs on the architecture it was built for, so a service's tier (and so its pool) decides which binary its repository must contain.
- **Code and runtime are separate datasets.** Moving a service to a new runtime version only rolls its cells; nothing is checked out again.
- **Checkouts run in the background,** four at a time, with a 15-minute deadline and a 60-second stall limit, so a slow repository host never holds up the runner. Anything called `.git` in a checkout is deleted and never read: a build can write there, and git runs as root. A repository URL can't name an IP address or localhost, but a name that resolves to a private address still gets through.
- **Git runs on the host, not in the jail,** so credentials never enter tenant jails and runtimes don't need git installed. A new store downloads one commit of the branch or tag being deployed. The names of the other branches and tags are listed and not downloaded. Later deploys fetch that same ref. A store that already has history keeps it. A namespace writer can reset the store with `POST /api/services/{id}/repo/reset`. Each runner that holds the family fetches the current branches into a new dataset and swaps it in only after the fetch succeeds. One runner finishing does not finish it for the others. A failed fetch leaves that runner's store as it was, waits, and tries again. The reason is saved on the service. Cells keep the checkout they are running.
- **HTTPS or SSH, and credentials never stored in the checkout.** The checkout has no remote configured: the runner passes the URL to each `git fetch`, and the service's Git secret through the environment, so nothing lands in `.git/config`, which every cell can read at `/srv`. See [secrets.md](secrets.md#checkouts).
- **Failures are explained, not dumped.** A failed checkout reports a reason the service's owner can act on (authentication failed, repository not found, host unreachable, no such branch). Commands, paths and host names stay in the runner's log.
- **Multiple hosts, later:** each runner that hosts a Git service checks out the same commit SHA; editor releases carry their exact filename and contents.

### Applications

An **application** is a runtime marked `application`: ready-to-use software such as PostgreSQL, defined by the operator like any runtime (its packages, files and setup commands), plus:

- **`entrypoint`:** its command. Services can't override it; the backend copies it into the service on every save.
- **`default_port`:** the port a new service gets; users may change it, or clear it to run it as a worker.
- **`private`:** whether that port is private. A private service is reachable only from its network, at `<service>.<network>.internal`, and never gets a public URL or an edge route. Only applications can run private services. Otherwise a port means a public web service, as for any service.
- **`required_mount_path`:** the directory under `/srv` where a service's volume is mounted, for example an application's `data` or workerd's `.wrangler`. When it is set, the console fills that path in and leaves it disabled, and the API refuses any other path. Empty means the user chooses.

An application service has **no repository**: no checkout, no build, no ref. Its `/srv` is the empty dataset `repos/<namespace>/<service>`, there for its volumes, and a deploy creates a release that's ready at once and rolls the cells. Its data belongs in a volume. The application's command decides where (PostgreSQL's below uses `/srv/data`).

Cells get their own System V IPC namespace (`sysvshm`, `sysvsem` and `sysvmsg` set to `new`), since PostgreSQL keeps a small System V shared memory segment even with mmap'd shared buffers. Each jail's IPC objects are invisible to every other jail and to the host.

PostgreSQL as an application, as on the development VM: `packages` `["postgresql18-server"]`, `files` with a start script at `/usr/local/bin/angel-postgres` (mode `0755`), `entrypoint` that path, `default_port` `5432`, `private` on, `required_mount_path` `data`, and `required_envs` `{"POSTGRES_PASSWORD": {"secret": true, "immutable": true, "description": "Superuser password. Used only the first time the database is created."}}`. The script refuses to start without a volume at `/srv/data`, runs `initdb` there on first start from that secret (SCRAM authentication, connections allowed from the network), and runs `postgres` with no Unix socket (the jail root is read-only) and System V dynamic shared memory.

### Builds

A service's **build script** (`npm ci && npm run build`, a compiler, anything) runs after its source is prepared, and its output is what the cells run:

- **Where:** a throwaway jail (`b<release>`) whose root is a writable clone of the release's runtime template, with the checkout mounted read-write at `/srv` and the script mounted read-only. It runs in `/srv/<root_dir>`, as `svc` (the checkout is handed to `svc` first), with `sh -e`, so the first failing command fails the build.
- **Isolation:** the cells' network setup (a routed /31, egress only, nothing private reachable, the cell resolver for DNS) and the service's tier limits (CPU, memory, processes, open files).
- **Environment:** the service's variables, secrets included, as the process sees them at run time (Heroku-style). They're passed through the process environment, never on a command line other users on the host could see.
- **Build cache.** Each service family shares `repos/<namespace>/<parent>/cache`. Build jails mount it read-write at `/var/cache/angel`. The build environment sets `ANGEL_BUILD_CACHE` to that path, then the variables in `runner.build_cache_envs`, then the release's own variables. A namespace writer clears the cache with `POST /api/services/{id}/build-cache/clear`. The next build recreates the cache. See [build-cache.md](build-cache.md).
- **Limits:** the namespace's `limit_build_seconds` is the longest a build may run, and `limit_build_mb` is the ZFS quota of the build clone (`zfs clone -o quota=`). With no limit, a build has no timeout and no quota. A limit of `0` fails the build at once with "Builds aren't allowed in this namespace." At the time limit, and when the runner context ends, the runner removes the jail so every process in it dies, and `cmd.WaitDelay` (10 seconds) keeps a background process that holds the output pipe from blocking the build. The failure says which limit was hit. Output is sent to VictoriaLogs as it is written, with `source` `build`, into the namespace's account. The deployment card shows the end of that log (the last 256 KB). The release row keeps the short error, not the output.
- **Results:** success makes the release `ready` and the cells roll as usual. A failure (or timeout) fails the release and the deployment with the exit status; the cells keep running the previous release. The jail, its clone and its files are always removed.
- **Compiled:** when the release has `compiled` set, the host copies `target_binary` into a new empty dataset after the jail is gone (or after checkout, when there is no script) and swaps that dataset into the release's name. Cells mount that one file. A missing file, a symlink, or a path on a volume fails the release and leaves the previous cells running. An environment change and a runtime upgrade still reuse the tree. See [compiled-apps.md](compiled-apps.md).
- **Not blocking:** builds run in the background, one at a time per service (they share its checkout); other services keep deploying. A build cut off by a runner restart is cleaned up and run again.
- **Not rebuilt for environment changes:** a new release for changed variables reuses the commit and its build output, as on Heroku.
- **Same source:** a deploy whose commit, build script, working directory, runtime version, and compiled file match the running release reuses that tree. Git still fetches so the commit is known, then the new checkout is discarded. An unchanged editor file does not check out. The deployment says the existing build was used. A release stored before working directories were copied onto the release builds once more.
- **Known limits:** a runtime split into a slim template plus a toolchain mounted only into build jails.


## Service routes

A route sends a path to another web service in the same namespace, for example `/api` to `backend`. Namespace admins manage routes in a service's Configure tab, and readers can see them. The target's port comes from its service definition.

- **Where it applies.** On the service's platform hostname and all its custom domains, ahead of the service itself. If the platform hostname redirects to a custom domain, the redirect comes first.
- **What the edge does.** `/api` and everything under it go to the target. By default the path is unchanged, so the target receives `/api` and `/api/users` and has to serve those paths. With **Strip path** on, `/api` redirects (308) to `/api/`, keeping the query string and the client's case, so relative links in the target's pages resolve under `/api/` rather than the site root; the target receives `/` for `/api/` and `/users` for `/api/users`, keeping the query string. Without Strip path, `/api` is proxied as is, since the target sees the full path.
- **Exact routes.** An exact route answers its path alone, like `/health`: not `/health/` or anything under it. Use it where the paths below the route must not be delivered, such as a webhook endpoint. With **Strip path** on, the target receives `/`, keeping the query string. A path can have an exact route and a prefix route, to different services: `/api` goes to the exact route's target and `/api/...` to the other one.
- **Order.** A longer path wins, so `/api/v2` isn't hidden by `/api`. For the same path, the exact route comes first.
- **What the target applies.** The request runs the target's own edge configs and appears in the target's access logs. If the target has no running cells, the path answers 503.
- **Limits.** Up to 20 routes per service. Only web services can be targets, so a private service stays private. A service can route to its own primary or additional ports. A route to another service can select only that service's primary port. `target_port` is slot 0 (primary) or 1–9 (additional), with 0 as the backwards-compatible default. `/.well-known/angelbase` and `/.well-known/acme-challenge` are reserved, along with any prefix route that covers them, like `/.well-known`. An exact route for `/.well-known` covers nothing else, so it's allowed. The rest of `/.well-known` can be routed, for files such as Apple Pay's domain association. Paths match without regard to case, so `/API` and `/api` are one route of each kind. Deleting either service deletes its routes.

## Repository sweep

Deleting a service deletes its records, but not its datasets on the runner. Every hour, at 17 minutes past, the backend compares the service datasets each runner reports in `repo_usage` with the `services` collection.

- **Orphans:** a dataset with no service in that namespace is recorded in `repo_orphans` with when it was first seen.
- **Dropped on that sweep:** it moves to `repo_drops`, at most 10 per runner per sweep, and the snapshot tells the runner to destroy it. The backend checks again that the service is missing as it builds each snapshot.
- **Skipped:** runners that aren't `ready`, or haven't sent a heartbeat in 5 minutes.
- **On the runner:** it destroys only `repos/<namespace>/<service>` for valid record ids, and refuses a service with a cell, a build, a release, a repository or a volume in its snapshot or state. No key is needed.
- **Volumes are never swept.** They hold the only copy of someone's data. The runner logs a volume dataset the backend doesn't list, and an operator decides.
- **Restoring an older database:** it wouldn't know services created since the backup, so set `repos.sweep_enabled` to `false` first. That also stops drops already decided, at the next snapshot.
- **Namespace roots:** the `repos/<namespace>` and `volumes/<namespace>` roots of a deleted namespace go through the same steps, once the runner reports no service datasets left there. So do the roots of a namespace that still exists but has no services and no volume on that runner. The snapshot sends no key for such a namespace, so after a reboot its root would stay locked, and the runner would warn about it on every reconcile. The backend also checks, as it builds each snapshot, that the namespace still qualifies and that the snapshot carries no key or volume for it, not even a volume being destroyed. The runner destroys a root without `-r`, and leaves it if it has children or files. A locked root can't be checked for files, and the backend sends no key for a namespace it drops, so it's destroyed if it has no child datasets. If the namespace later needs the runner again, the runner creates new roots.

## Runner pools and tiers

A **runner pool** is a group of runners with the same specification, most importantly the same CPU architecture, in one [region](regions.md). A **tier** is a named cell size that belongs to exactly one pool. A service picks a tier, and the tier decides how big each of its cells is, which pool they run in, and so which region.

Both are platform configuration: records in PocketBase that platform operators define and edit live, never constants in code. angelbase ships with **no pools and no tiers**; the operator creates every one of them.

### Example

An operator could map tiers to pools like this (the `x` sizes are the operator's; the `ax` sizes are whatever the operator sets for that pool):

```
runner pools      runners' architecture
  x86_64          amd64
  aarch64         aarch64

tiers   pool      cpu    memory
  x1    x86_64    0.25   256 MB
  x2    x86_64    0.5    512 MB
  x4    x86_64    1      1 GB
  ax1   aarch64   (operator-defined)
  ax2   aarch64   (operator-defined)
  ax4   aarch64   (operator-defined)
```

### Runner pools

| Field | Meaning |
|---|---|
| `name` | Unique, for example `x86_64`. Users never see it, the architecture or capacity: they see the pool's tier groups |
| `cpu_overcommit`, `memory_overcommit` | How far the scheduler may oversell a runner's CPU and memory. At `1.0` or below, cells' memory caps fit in RAM; above it, memory is oversold and cells can end up in swap (see [Tiers](#tiers)). |

- **Joining a pool:** each pool has join tokens. A new runner registers with a token and is assigned to that token's pool, so the runner's bootstrap file still holds only the backend URL, node ID and credential.
- **One architecture per pool, set by its runners:** a service's binary has to run on every runner its cells can land on. Operators don't enter it: each runner reports its `machine_arch` (`uname -p`), CPU count and memory when it registers, the first runner sets the pool's architecture, and the backend refuses a runner whose architecture differs from the pool's other runners.
- **Allocatable capacity** of a runner is its reported CPU and memory multiplied by the pool's overcommit ratios. Runners are dedicated machines: nothing is held back for other software. CPU can be oversold freely (cells share time and slow down); memory can't, see below.

**Tier groups.** A runner pool has **tier groups**, and a tier group has tiers. Users choose where a service runs in two steps: a group (by its display name and description), then a tier within it. Several groups can share a pool, for example general-purpose tiers and storage-dedicated tiers with higher disk limits on the same machines, so a group's tiers don't have to fit one slider with another group's. `GET /api/platform/models` lists the groups that have at least one enabled public tier and one enabled runtime built for their pool, each with its tiers (by `sort_order`, then memory), those runtimes, and the pool's id (volumes live on a pool), in the groups' `sort_order`. Only groups whose pool is in an enabled region are listed; each carries its region, and the list is ordered by region first. Tier and tier group names are unique per region, not platform-wide. Signed-in users can also read `tier_groups` and public `tiers` directly; `runner_pools` stay operator-only. A service can move to a tier in another group on the same pool; a service with volumes can't leave its pool.

### Tiers

| Field | Meaning |
|---|---|
| `name` | Unique across the platform, for example `x1`, `ax2` |
| `group` | Its tier group; the tier runs on the group's runner pool |
| `cpu` | CPUs as a decimal (`0.25` = a quarter of one core) |
| `memory_mb` | Memory limit. Scratch is not part of it |
| `tmpfs_mb` | Scratch (`/tmp` and `/var/tmp`) per cell, in MB. Empty means a quarter of `memory_mb`, capped at 256, and at least 1 MB when the tier has memory. A set value replaces that, including past 256 |
| `max_processes`, `max_open_files` | Process and file descriptor limits |
| `disk_read_mbps`, `disk_write_mbps` | Disk read and write throttles per cell, in MiB/s. Empty means no limit |
| `net_up_mbps`, `net_down_mbps` | Network caps per cell, in Mbit/s: up is what the cell sends, down is what it receives. They cover the internet and the load balancer, not private networks. Empty means no limit. See Network below |
| `envs` | Variables for a running service, keyed by the runtime's name. `{"go": {"GOMEMLIMIT": "128MiB", "GOGC": "20"}}`. Only that runtime receives them |
| `build_envs` | The same shape, for the build jail only. `{"go": {"GOFLAGS": "-p=1"}}`. A build does not receive `envs` |
| `public` | Whether every namespace can use it; non-public tiers must be granted per namespace |
| `sort_order`, `enabled` | Display order; disabled tiers can't be chosen for new deploys |

**Enforcement with rctl.** The runner turns the tier into rules for each cell's jail:

```
jail:<jail>:pcpu:deny=25              # cpu 0.25 → 25% of one core
jail:<jail>:memoryuse:sigkill=256M    # hard memory cap: kill the process that crosses it
jail:<jail>:memoryuse:devctl=230M     # early warning at 90%, reported to the backend
jail:<jail>:coredumpsize:deny=0       # crashing processes never write cores into the jail
jail:<jail>:maxproc:deny=<max_processes>
jail:<jail>:openfiles:deny=<max_open_files>
jail:<jail>:readbps:throttle=<disk_read_mbps>m
jail:<jail>:writebps:throttle=<disk_write_mbps>m
```

**Disk I/O.** rctl can only throttle disk I/O, never deny it: a jail over its rate is put to sleep for a moment (between one tick and `kern.racct.rctl.throttle_max` ticks, 2 s at the default `kern.hz=100`), so short bursts get through and the rate evens out around the limit. Builds get the same throttles. Measured on the development VM (FreeBSD 15.1, ZFS), inside a cell writing to and reading from a volume:

- **`writebps`** counts writes as the process makes them, before ZFS writes them out. A 10 MiB/s limit held a 60 MB write at 10.2 MiB/s; on a plain dataset, a 10 MiB/s limit gave 6.9 MiB/s, and a 50 MiB/s one 55 MiB/s over a short run (the first burst gets through).
- **`writeiops`** isn't offered either. It counts `write()` calls, not disk operations: ZFS batches writes before they reach the disk, and a cell's log output is written inside its jail, one call per line, so a limit mostly stalled services that log a lot. (It did hold: a limit of 200 kept 4 KiB writes at about 206 per second.) `writebps` covers bulk writes.
- **`readbps`** counts only reads that go to disk. Reads ZFS serves from the ARC are free, so the limit protects the disk, not the cache. A 512 KiB/s limit held a cold read at 512 KiB/s, directly and through a nullfs mount; a cached 60 MB read wasn't slowed at all.
- **`readiops`** isn't offered: it didn't hold back reads on ZFS, cached or not.

The rctl man page says the IOPS counters are approximations, and that write counters measure writes to the filesystem cache, not the device.

**Network.** rctl has no network resources, so the caps are dummynet pipes that pf sends a cell's traffic through. They are hard caps: a cell never goes faster than its tier, even when the uplink is idle.

- **What's capped:** everything on the cell's platform `epair`, which is traffic to and from the internet (through NAT) and to and from the load balancer. Up counts what the cell sends: uploads to the internet, and the responses it serves through the load balancer. Down counts what it receives: downloads, and requests coming in from the load balancer.
- **What isn't capped:** private networks. That traffic crosses the network's bridge, which pf doesn't filter (group `angelnet`), so a service talking to its own database is never slowed. DNS to the cell resolver isn't capped either.
- **Pipes:** two per cell, numbered from the cell's `epair` index, which is unique on the runner: `2n+1` for up and `2n+2` for down. The runner configures them when it brings the platform link up, before the jail starts, so they exist when pf loads the anchor, and deletes them when the cell stops, where it flushes the anchor. A queue sized in bytes rather than dummynet's default 50 slots keeps fast links from dropping packets early:

  ```
  dnctl pipe <2n+1> config bw <net_up_mbps>Mbit/s queue 256KB
  dnctl pipe <2n+2> config bw <net_down_mbps>Mbit/s queue 256KB
  ```

- **Rules:** the two rules in the cell's `angel/<jail>` anchor gain `dnpipe`. With state, the first pipe takes packets in the rule's direction and the second takes the replies, so the order differs between the two rules:

  ```
  pass in quick on <ep>a inet to any keep state dnpipe (<up>, <down>)                          # the cell's own connections
  pass out quick on <ep>a inet proto tcp from <host> to <jail> port <port> dnpipe (<down>, <up>)  # the load balancer to the service
  ```

  A tier with neither field set gets no pipes and no `dnpipe`. With only one set, both pipes still exist and the other is configured with `bw 0`, which dummynet treats as unlimited, so the rules keep one shape.
- **Host setup:** `dummynet_load="YES"` in `loader.conf`, next to `kern.racct.enable=1`, so the module is there after a reboot. The runner's Ansible playbook writes that line and loads dummynet immediately, so applying it needs no reboot. The runner also loads the module itself the first time a capped cell starts. `pf.conf` doesn't change.
- **`io_fast`:** the runner sets `net.inet.ip.dummynet.io_fast=1` whenever it makes sure dummynet is loaded, so a packet whose pipe has no backlog goes straight through instead of waiting for the next clock tick. Without it, a cell capped in both directions falls well short of its caps: the ACKs for one direction wait a tick each in the other direction's pipe, and at `kern.hz=100` (the development VM and the edge host) that held caps of 50 up and 50 down to 25 and 18 Mbit/s, and 100/100 to 39 and 34.
- **Builds** get the same caps, as they get the same disk throttles: a build runs in its own jail on its own `epair`, with the service's tier (`build_resources`), so its outbound rule takes the same two pipes. That also slows dependency downloads on small tiers.

Measured on the development VM (FreeBSD 15.1, arm64, `kern.hz=100`), with a throwaway jail linked by the runner's own code (`go test -tags nethost` in the runner repository, run as root on the host):

- **Through the load balancer**, both directions capped at once, every pair held at 94 to 97% of its caps: 20/50 gave 19.3 and 48.4 Mbit/s, 50/50 gave 47.4 and 48.4, 100/100 gave 94.2 and 95.0. Uncapped, the same path ran at 5 to 13 Gbit/s.
- **One direction capped:** an up cap of 1 Mbit/s left downloads at 47.9 of their 50, and with up capped at 20 and down unset, uploads into the cell ran at about 1 Gbit/s, so `bw 0` is unlimited.
- **Through the internet**, each packet passes its pipe once even with NAT on the way out: a 1 Mbit/s down cap gave 0.8 and 0.9, and 2 gave 1.6 (passing twice would halve them). The VM's own link (about 2 to 8 Mbit/s down and 1.6 up, varying from run to run) was too slow and unsteady to measure caps near its speed.
- **Teardown** left no pipes, interfaces, jails or anchor rules, and the runner loaded dummynet on a host where it wasn't loaded.
- **Not measured:** private networks, which by construction never reach the platform `epair`.

**Swap and overselling.** FreeBSD has no per-jail "never swap" switch (nothing like Linux's `memory.swap.max=0`). Whether cells' memory stays in RAM therefore depends on the pool: with `memory_overcommit` at `1.0` or below, nothing gives the kernel a reason to page jail memory out; above it, the operator oversells memory, and when enough cells are busy at once the host pages some of their memory out to swap (or, without swap, the kernel kills processes). Each cell's own cap holds either way:

- **No `memoryuse:deny`.** When a jail exceeds a denied `memoryuse` limit, the kernel shrinks its resident set by paging it out, which on a host with swap means into swap.
- **The hard cap is `memoryuse:sigkill`.** When the jail's resident memory crosses the tier's memory, the kernel sends SIGKILL to the process that pushed it over, like an OOM killer scoped to the jail. Nothing is paged out. Tested on the development VM: a process allocating past the cap was killed, the service's own process kept serving, and swap stayed at 0.
- **Not `swapuse` or `vmemoryuse`.** Both count reserved address space, not memory in use. V8 reserves about 800 MB of address space per Node process, so an idle Express app charged 1.7 GB of `swapuse` while using 238 MB of RAM, and a 256 MB `swapuse` cap stopped Node from starting at all ("Failed to reserve virtual memory for CodeRange").
- **Overselling is the operator's call.** With `memory_overcommit` at `1.0` or below, the caps of all jails on a runner add up to at most its physical memory. Above `1.0` they don't: most cells use far less than their cap, so selling more works until it doesn't. The host's own needs (the OS, the runner, its resolver) are small on a dedicated machine, and the ZFS ARC gives memory back under pressure; capping it (`vfs.zfs.arc.max`) makes that predictable.
- **Swap is never counted as capacity.** The scheduler only counts RAM times the pool's overcommit; swap is where an oversold runner overflows to, not something it plans for.
- **Watched.** The runner exports the host's swap-out rate (`vm.stats.vm.v_swappgsout`). On a pool that doesn't oversell memory, any swap-out is an alert; on one that does, a sustained rate means the runner is oversold too far.
- **When a jail hits its cap,** the killed process exits, `daemon(8)` restarts the entrypoint if it was the one killed, and the runner records the restart with reason `memory_limit` (from the devctl notification and the kill) so the console can suggest a bigger tier.
- **The cap is per jail, not per process.** Every process in the jail shares it, including helpers like `npm`.

**Runtime specifics** (shown for Node.js, see [Runtimes](#runtimes)):

- Node does not see rctl limits and sizes its heap from host memory, so a busy service can grow into the jail's cap and be killed instead of collecting garbage sooner. The operator sets that budget on the tier, under the runtime's name. A 256 MB tier can give `go` `GOMEMLIMIT=128MiB` and `GOGC=20` in `envs`, and `GOFLAGS=-p=1` in `build_envs`. A runtime's own `envs` stay the same on every tier.
- **`npm run start` costs a whole extra Node process.** npm stays resident as the parent of the real server: on the development VM, about 100 MB of RSS for npm next to 75 MB for the server, so 177 MB of a 256 MB cap was gone before any request. Entrypoints always come from the service and run exactly as given; runtimes don't define or rewrite them. **Open:** how to steer users away from npm wrappers (for example a console hint suggesting `node server.js`).

### How tiers flow through the platform

- **Disk is separate from tiers.** A tier sets CPU, memory and process limits only. A service's disk is the volumes it creates, each with its own size, so a small tier can have a large volume.

- **Services** choose a `tier`. There's no platform default: every service picks one explicitly.
- **Placement:** a service's cells go only to ready runners in the tier's pool, within each runner's allocatable CPU and memory. Scratch is extra host RAM on top of `memory_mb`. Namespace limits do not count it.
- **Changing tier within a pool** (`x1` → `x4`) reuses the existing release: it's a rollout with new limits.
- **Changing tier across pools** (`x2` → `ax2`) changes the architecture, so the repository must contain a binary for the new one.
- **Editing a tier** doesn't change running cells. Each cell stores the CPU, memory and limits it was placed with, so the scheduler's accounting stays correct. New values apply on the next rollout, and operators get a "roll out tier change" action to apply them to every service on that tier.
- **Runtimes** are built per pool (see [Runtimes](#runtimes)), so every pool has versions for its own architecture.
- **Namespaces** can use all public tiers. Limits cap a namespace's total CPU and memory across its running services, its total volume size, and how many private networks it may have (see [namespaces.md](namespaces.md#limits)).

## Runner

A Go agent on every FreeBSD host.

```
on each gRPC snapshot, and again every 15s from the last one:
  actual := jls + zfs list + local state
  diff → check out queued releases, create / start / stop / destroy jails, rewrite config files
  report release status, actual_state, ip, and ready
```

- **Isolation and limits:**

| Concern | Mechanism |
|---|---|
| Network | VNET jails: one routed `epair` (a /31) for the platform network (edge in, NAT out, no jail-to-jail), plus one on its network's IP-less bridge if the service is in a network. See [Networking](#networking). |
| CPU, memory, processes, files, disk I/O | `rctl` rules derived from the service's tier (`kern.racct.enable=1` in loader.conf). Disk I/O is throttled, not capped; see [Tiers](#tiers) |
| Network speed | dummynet pipes on the platform `epair`, hard caps from the tier (`dummynet_load="YES"` in loader.conf). Private networks aren't capped. See [Tiers](#tiers) |
| Swap | Hosts may have swap. Cells stay out of it unless the pool oversells memory (see [Tiers](#tiers)) |
| Disk space | Not part of the tier. Jail roots are read-only, so the only disk a service writes is its volumes, each sized on its own (`refquota`). Repository datasets have a platform limit. |
| Hardening | `enforce_statfs=2`, `children.max=0`, no `allow.raw_sockets`, minimal devfs ruleset, `securelevel=2`, no core dumps |

- **Lifecycle:** the jail starts `daemon(8)`, which runs the entrypoint as `svc` with `sh -c '<entrypoint>'` in `/srv/<root_dir>`, restarts it if it crashes, and sends combined stdout and stderr to `/var/run/log`. The runner owns that Unix datagram socket on the host. On the development VM a new jail answered HTTP in under a second, and stop plus destroy took about a second.
- **Readiness:** a TCP check on `port`, or an HTTP check on the health path for `web` services.
- **Jails share the host kernel.** For untrusted tenants, add a bhyve driver later behind the same create/start/stop/destroy interface.

### Jail driver

**Decision:** the runner drives `jail(8)`, `zfs(8)`, `ifconfig`, `rctl` and `pfctl` directly. It does not use a jail manager such as Bastille or pot at runtime.

The runner renders one `jail.conf` file per cell, the same pattern the backend uses to render an edge snapshot:

```
# /var/db/angel/jails/<cell>.conf   (generated by the runner)
c<cell>g<n> {                                       # jail name: cell ID plus start generation
  path = "/zroot/angelcloud/jails/<cell>-g<n>";
  host.hostname = "<service name>";
  persist;
  vnet; vnet.interface = "aj12b";
  mount.devfs; devfs_ruleset = 10;
  mount.fstab = "/var/db/angel/jails/<cell>.fstab";       # nullfs: /srv (ro); /var/run (rw, root-owned); /tmp and /var/tmp (rw scratch)
  enforce_statfs = 2; children.max = 0; securelevel = 2;
  allow.raw_sockets = 0; allow.mount = 0; allow.chflags = 0; allow.mlock = 0; ...
  exec.clean;
  exec.created    = "/bin/sh /var/db/angel/jails/<cell>.rctl";     # host side, before exec.start
  exec.start      = "/bin/sh /var/run/start.sh";      # network setup, daemon(8) runs a shell as svc that loads the env file and execs the entrypoint
  exec.stop       = "/bin/sh /var/run/stop.sh";       # SIGTERM to daemon(8), which forwards it
  stop.timeout    = 30;
  exec.poststop   = "/sbin/ifconfig aj12a destroy";   # host side
}
```

Everything else is a small set of commands: `zfs clone/snapshot/destroy/set`, `ifconfig epair create`, `jail -f <file> -c/-r`, `rctl -a`, and `pfctl -a angel/<jail> -f -`. All of it sits behind the driver interface, with a fake driver for tests. `runner/spike/` has working shell versions of every step.

**Read-only root.** A jail's root is a clone of its runtime template with `readonly=on`, and its `/srv` is that cell's release tree, mounted read-only with nullfs (see [Storage](#storage)). Writable places inside the jail are only mounts from the host:

| Path in jail | Source on host | Mode | For |
|---|---|---|---|
| `/srv` | `repos/<namespace>/<service>/<release>` | ro | That cell's release. An application mounts the empty `repos/<namespace>/<service>` |
| `/srv/<path>` | the volume's dataset | rw, owned by `svc` | Service data |
| `/var/run` | `/var/run/angel/<cell>` (tmpfs) | rw, root-owned and searchable by the service user; regular files root-only, except the env file, which only the service user reads | Start/stop scripts, the env file, linker hints, `daemon(8)` pid files, and the mode `0666` `/var/run/log` socket |
| `/tmp`, `/var/tmp` | `/var/run/angel-tmp/<cell>-g<n>` (one tmpfs, nullfs at both paths) | rw, mode `1777`, nosuid | Scratch. `/var/tmp` is included when the template has that directory. Wiped with the jail generation |

Scratch size is the tier's `tmpfs_mb`, stored on the cell with its other placed resources. Empty means a quarter of `memory_mb`, capped at 256 MB, and at least 1 MB when the tier has memory. A set value replaces that number. The jail's `memoryuse` cap stays `memory_mb`. tmpfs pages are not charged to the jail, so `size=` on the mount is what stops a cell from filling host RAM. A full scratch area returns `ENOSPC`. Namespace memory limits count `memory_mb` only. A file the process maps also counts toward `memoryuse`.

The mount is per jail generation, on its own tmpfs, not on `/var/run/angel` (that one holds secrets). A dying jail keeps its scratch until the jail is gone. The next generation gets a new tmpfs. The runner refuses the mount when `/tmp` or `/var/tmp` in the template is a symlink or a file, because fstab follows links on the host. `mac_angelcloud` allows `statfs` on these two mounts so a program can see free space. Build jails keep a writable clone and do not get this mount.

Driver rules learned from the spike:

- **Always use a conf file, for every jail.** `jail -r` only unmounts what the conf file it's given declares; a jail created from command-line parameters leaves devfs mounted and the dataset busy.
- **`exec.created` runs before `exec.start`**, so rctl limits are in place before the entrypoint's first instruction.
- **Only set parameters the kernel knows.** `allow.vmm` doesn't exist on arm64 without the vmm module, and `jail` refuses unknown parameters. The runner checks `sysctl security.jail.param` before rendering.
- **Restarts never wait for the old jail.** A removed VNET jail stays "dying" while its TCP connections time out (about a minute on the development VM), and keeps its dataset busy until then. Each start of a cell's jail is a new generation with its own jail name and dataset (`<cell>-g<n>`); the old dataset is destroyed on a later pass once the old jail is gone. Waiting instead cost a minute of downtime per redeploy on the development VM.
- **Flush anchors with `pfctl -a <anchor> -F rules`.** `-F all` exits non-zero on an anchor.

Why not Bastille (or pot):

- **A second source of truth.** Bastille keeps its own state under `/usr/local/bastille/jails/<name>/`. The runner would have to reconcile against that as well as the backend, and handle drift between them.
- **A different jail model.** Our jails are clones of a runtime template with the service's checkout mounted at `/srv`. Bastille creates thin or thick jails from a FreeBSD release; fitting our model means empty jails plus our own dataset, mount and network handling, leaving Bastille as a thin wrapper around `jail -c`.
- **Shell-script interface.** The runner would parse text output that can change between versions, and concurrent starts are not guaranteed safe.
- **Two owners of pf.** Bastille's `rdr` manages its own pf anchors, which would conflict with our per-jail anchors and namespace isolation.
- **It doesn't cover the hard parts.** Entrypoint supervision, log capture, readiness, and config mounts are ours to write either way.

What we take from Bastille:

- **The shape of a runtime definition.** The `runtimes` fields (packages, files, setup commands) mirror a Bastillefile's `PKG`, `CP` and `CMD` steps, stored as a PocketBase record instead of a file.

## Storage

Everything a runner stores lives in ZFS under one prefix, **`zroot/angelcloud`** by default (the pool and prefix come from the runner's bootstrap file, since pools aren't always called `zroot`). Datasets are named by record ID, never by name, so renaming a service or namespace never touches ZFS.

```
zroot/angelcloud                                   compression=zstd, atime=off, setuid=off (inherited)
├── templates/<runtime>/v<n>@ready                 runtime versions: the jail root userland, read-only
├── repos/<namespace>                              quota is the namespace's repository cap (namespaces.limit_repo_mb)
│   └── <service>
│       ├── git                                    git object store, not mounted in any cell
│       ├── cache                                  the family's build cache, mounted only in build jails
│       └── <release>                              that release's tree, nullfs-mounted read-only at /srv
├── jails/<cell>-g<n>                              clone of templates/<runtime>/v<n>@ready, readonly=on: a cell's jail root (one per start)
└── volumes/<namespace>/<volume>                   a volume, mounted read-write at /srv/<path>
```

A checkout from before this layout is still `repos/<service>`, with its git metadata in `gitdirs/<service>`. Cells keep mounting it until that service's next deploy. The runner then moves the git metadata under `repos/<namespace>/<service>/git` and removes the old checkout once no jail mounts it.

- **Jails cost nothing to create.** A jail's root is a clone, so it takes no space until something writes, and nothing can write because it is read-only. Its `/srv` is a nullfs mount of one release's checkout, not a copy.
- **Who writes what:** the runner writes `templates` and `repos`. Services write their `volumes`, and scratch under `/tmp`, which is memory and disappears with the jail.
- **Repository cap:** `zfs quota` on `repos/<namespace>` counts that dataset and every checkout under it. `namespaces.limit_repo_mb` on the namespace sets it. Build clones have their own quota, `namespaces.limit_build_mb`, and builds their own time limit, `namespaces.limit_build_seconds`; both reach the runner in the same per-namespace quota row. `0` uses the platform default of the same name. `-1` allows none. A positive number is that namespace's cap in MB. Unset in both places means no cap (`quota=none`). A system namespace has none. `used` on the namespace dataset is what `angelcloud_repo_used_bytes` reports for this runner. Editor input itself is capped at 512 KB.
- **Volumes:** each volume’s `refquota` is its live-data ceiling. The parent `volumes/<namespace>` has a `quota` equal to that namespace’s local allocated volume capacities, shared by live data and snapshots. Nothing is reserved up front. See [Volume snapshots](volume-snapshots.md).
- **Open decisions for volumes:** per-volume `recordsize`, off-machine snapshot replication, and whether deleted volumes wait out a grace period before being destroyed.

## Volumes

**The jail root is mounted read-only**, and so is `/srv`, that cell's release tree. Persistent writes go to volumes. Scratch under `/tmp` is wiped with the cell. A **volume** is persistent storage attached at a path inside that tree (for example `uploads` → `/srv/uploads`) and can outlive the service.

- **Storage:** a ZFS dataset `zroot/angelcloud/volumes/<namespace>/<volume>` on one runner, owned by `svc`, with `exec=off` and `setuid=off` (files written at run time are data, never programs). The cell's nullfs mount of it says `noexec,nosuid` again: a nullfs mount doesn't inherit the dataset's `exec=off`, and on the development VM a script in a volume still ran until it did. It is **thinly provisioned**: the size is a `refquota`, a cap, and space is used as data is written, so sizes can add up to more than the disk (overselling, like CPU and memory).
- **Placement:** a volume belongs to a runner pool and is placed on one of its runners when it's created (the fresh runner with the fewest volumes). It never moves. A service with volumes always runs on their runner, so all of a service's volumes share one.
- **At most one cell, one attachment.** A volume is attached to at most one service, and a service with any volume runs zero or one cell: scaling past one is refused, and attaching a volume to a service with more cells is refused until it's scaled down. Scaling to zero stops the cell but preserves the volume. Two cells never mount the same volume.
- **Rollouts stop before they start.** A new cell needs the old cell's volumes, so for a service with volumes the old cell is stopped first, and the new one is created once its runner reports the old one gone: a short gap instead of the usual overlap. A volume that just moved from another service also waits until that service's old cell has let go of it. Attaching or detaching a volume rolls the cell the same way.
- **Mounting:** the runner adds a read-write nullfs line after the read-only `/srv` line. Mount points are kept during both Git cleaning and editor-source replacement. If Git tracks files at that path, the volume hides them.
- **Path rules:** relative to `/srv`, normalized, letters, digits, dots, dashes and underscores only, no `.` or `..` segments, not `.git`, and no volume nested in or overlapping another of the same service.
- **No symlinks on the path.** fstab mounts are resolved on the host. If the repository contained `uploads -> /etc`, mounting at `<jail root>/srv/uploads` would follow the link on the host and mount over the host's `/etc`. Before mounting, the runner checks every component of the path with `lstat` and refuses to start the cell if one is a symlink or a file, with a message the service's owner can act on.
- **Size:** users can grow a volume, and only operators can shrink one. The runner updates the `refquota` in place, without a restart. If a shrink no longer fits the data, ZFS refuses it and the volume keeps working at its old size, with the reason in `last_error`. The runner reports each volume's used space.
- **Deleting** is refused while a volume is attached. Once detached, deleting marks it `deleted`; its runner destroys the dataset and reports back, and only then is the record removed. A volume missing from a runner's desired state is never destroyed, so a bug or an incomplete snapshot can't wipe data.
- **S3:** a ready volume can be turned into a bucket on `{namespace}.{s3_domain}`, the S3 domain of the volume's region. See [s3.md](s3.md).
- **Recovery and off-host copies:** every volume has snapshots, and a scheduled export can archive one to Google Drive. See [Volume snapshots](volume-snapshots.md) and [Off-host volume exports](volume-backups.md).
- **Not yet:** moving a volume to another runner, and a per-namespace limit on the number of volumes. (A namespace's total volume size is limited; see [namespaces.md](namespaces.md#limits).)

## Configuration

### Platform components

- Each daemon gets a local config file: the runner reads `runner.json` (backend URL, its name and first-time join token, and local paths such as the ZFS prefix and generated jail configuration; see the runner's README). It holds nothing the backend decides.
- What a runner should do comes from the backend as a gRPC snapshot of its desired state whenever the config revision moves. `platform_config` holds platform-wide settings; a record can carry a JSON Schema its value is checked against on save. The snapshot carries `global` and `runner:<id>` values. The runner consumes the global `logs.victorialogs_url`; runner-scoped values for that key are rejected. See [collections.md](collections.md#platform_config--v0) for the keys.
- **Encryption at rest:** tenant data is encrypted with per-namespace keys wrapped by the platform key: environment variables, repository URLs, editor source, Git and S3 secrets, uploaded certificate keys, volumes and repositories. See [Namespace encryption](encryption.md). PocketBase's own settings are not encrypted with `--encryptionEnv`.

### Services: environment variables

Services are configured the way Heroku, Fly and Render do it: with **environment variables**, read by the app at startup (`os.Getenv`, `process.env`).

- **Run or build.** Each variable has a stage. A `run` variable reaches the service and its builds, as config vars do on other platforms. A `build` variable reaches builds only, so a token only a build needs never reaches the running service. Changing a build variable makes no release and takes effect on the next deploy. A variable a runtime requires must be a `run` variable. A key has one stage, so it can't have different values at build and run.
- **One set per service,** stored in the `env_vars` collection and edited as a whole: `PUT /api/services/{id}/env` replaces the set at once, and `PATCH` sets and unsets only the named variables, so several changes are one change.
- **Secrets are variables too.** A variable marked secret is write-only: its value lives in a hidden field, the API never returns it, and the console shows `••••`. Every value is encrypted at rest with the namespace key; see [encryption.md](encryption.md#environment-variables).
- **Every change is a release.** Like `heroku config:set`, changing the variables makes a new release of the running code (same commit, `reason: env`) and rolls the cells onto it without downtime. There is no reload-in-place: a process sees its environment once, at start.
- **The platform's variables always win:** `PORT`, `ANGEL_SERVICE_ID`, `ANGEL_SERVICE_NAME`, `ANGEL_RELEASE_VERSION`, `ANGEL_GIT_COMMIT`, `ANGEL_CELL_ID`, `ANGEL_CELL_SLOT`, the cell's tier name and reservation (`ANGEL_TIER`, `ANGEL_CPU` in CPUs, which may be fractional, and `ANGEL_MEMORY` in MiB, each set only when known), and the account basics (`HOME`, `USER`, `LOGNAME`, `SHELL`). `PATH` is also refused for service and tier variables, but runtime `envs` can override it for services, builds, and console shells. The runner defaults it to `/usr/local/bin:/usr/bin:/bin` only when absent; values are literal and do not expand `$PATH`. Names starting with `ANGEL_`, and the account/platform variables, are refused for user variables and for a tier's variables. Precedence for a running service: runtime `envs` < the tier's `envs` for that runtime < user variables < platform variables. A build uses the tier's `build_envs` for that runtime instead of its `envs`. Other runtimes' entries are left out.
- **A runtime can require variables** (`required_envs`). A deploy, and any save of the service's variables, is refused until each one is set and non-empty. One marked `secret` has to be stored as a secret. One marked `immutable` is stored with that flag on its `env_vars` row. The first save sets the value. A later save cannot change it, and the flag is never cleared. The variable can be removed once the runtime no longer requires it. A name the runtime already sets in `envs` can't also be required. `default` is a starting value the console fills in when the service is created. The user can change it. The backend still requires the variable to be saved. A default is visible to users.
- **Delivery into the jail:** the runner writes the complete environment to an env file in the cell's private directory on host tmpfs (never ZFS), mounted at `/var/run` inside the jail. The directory is searchable by the service user so it can read the linker hints; the env file is owned by `svc` with mode `0400`. The jail's start script runs as root and never loads it: `daemon(8)` runs a shell as `svc`, and that shell loads the file before starting the entrypoint. Root must never run a program with a service's variables set, because `LD_PRELOAD` would load the service's code as root. Builds and console shells get the same variables on a pipe, read by a shell inside the jail, and `jexec` on the host gets none of them.

## Networking

### WireGuard between hosts

- Every host (backend, edge, runners) runs in-kernel `wg(4)` as `wg0`, over the private network (UDP 51820). All traffic between hosts goes through it: edge to jails, runners to the backend, live log tails, `zfs send` of releases, and network traffic between hosts (VXLAN).
- **Keys stay on their host.** Each node generates its WireGuard private key locally on first start and publishes only the public key, endpoint and node address on its `runners` (or edge/backend) record.
- **Peers come from the snapshot.** Each node receives the current peer list in its desired state and applies changes live with `wg set`, so adding or removing a host needs no manual config.
- **Routing is WireGuard's own.** A peer's `AllowedIPs` are its node address plus, for runners, its jail subnet. That gives every host a route to every jail with no static routes.
- pf accepts UDP 51820 only from known peers' private addresses. Runner-to-backend traffic stays HTTPS with each node's credential, even inside the tunnel.
- In v0 there is a single host, so `wg0` has no peers and is optional.

### Address plan

The platform network uses **`100.64.0.0/10`** (shared address space), so tenants can use all of RFC 1918 for their own networks.

| Range | Use |
|---|---|
| `100.64.0.0/16` | Node addresses on `wg0`, one per host |
| `100.96.0.0/11` | Jail subnets: one /24 per runner, stored on its `runners` record, split into one /31 per jail (126 jails per /24) |
| `100.96.0.53/32` | The jail DNS resolver, on `lo1`, the same address on every runner |
| `fd00:b1e5:5ed::/48` | IPv6 for cells' egress through NAT66: one /64 per runner, one /127 per jail, derived from the IPv4 ones. See [ipv6.md](ipv6.md) |

Tenants may not create networks inside `100.64.0.0/10`.

### Platform network (every jail)

Each jail gets a **routed point-to-point link**: an `epair` whose host side and jail side share a /31 from the runner's platform subnet (for example host `100.96.1.22`, jail `100.96.1.23`). The host side is the jail's default gateway. There is no bridge on the platform network.

Why routed and not bridged: on a bridge, traffic the host routes (to the host itself, to the private network, to the internet) arrives on the bridge interface, not on the jail's own member interface. Per-jail pf rules then only ever see jail-to-jail frames, and the spike showed jails reaching the host's SSH and the LAN despite the rules. With one routed link per jail, every packet a jail sends arrives "in on" that jail's own interface.

- **Ingress:** only the edge, to the service's port.
- **Egress through NAT** on the host's external interface, so services can reach the internet (package registries, external APIs).
- **No private destinations:** RFC 1918, link-local, `100.64.0.0/10` (other jails, other hosts, the backend) and the host itself are blocked by pf. The only exception is DNS to the resolver at `100.96.0.53`, which `local_unbound` serves on every runner.
- **Jails never talk to each other on the platform network,** whether they belong to the same namespace or not.
- **Anti-spoofing with `urpf-failed`.** A packet whose source address doesn't route back out the interface it arrived on is dropped. Root inside a jail can add another jail's address to its interface, but that traffic goes nowhere.
- **Optional static egress IP per namespace:** one pf NAT rule maps a namespace's jails to a dedicated public address.
- **IPv6 egress (opt-in per runner):** each jail also gets a ULA /127 on the same link, translated to the host's IPv6 address by NAT66, with the same pf policy and the same bandwidth caps. See [ipv6.md](ipv6.md).

pf layout. Shared policy lives in the main ruleset, because tables defined there are not visible from inside anchors (the spike's first version referenced `<private>` from per-jail anchors and blocked nothing):

```
nat on $ext_if from 100.96.0.0/11 to any -> ($ext_if)  # every runner's cell range, so the file is the same on every host
pass all                                              # host traffic
block log on angel                                    # default deny on every jail's interface (group "angel")
block in quick log on angel from urpf-failed          # anti-spoofing
pass  in quick on angel proto { udp tcp } to 100.96.0.53 port 53
block in quick log on angel to ($ext_if)              # the host's address, which <private> misses when it's public
block in quick log on angel to <private>
anchor "angel/*"                                      # per-jail: allow egress, allow the edge to the service port
```

The per-jail rules are also where the tier's network caps attach, as `dnpipe` on those two rules (see [Tiers](#tiers)); the main ruleset stays the same.

**`pf.conf` is installed once per host and never changes.** Its only host-specific value is the outbound interface. The backend never touches pf; the runner loads each cell's rules into its own `angel/<jail>` anchor when the cell starts and flushes them when it stops, and those anchors survive a reload of `pf.conf`. Network bridges and their interfaces are in a separate group, `angelnet`, which the `angel` rules don't touch. The install steps and the file itself are in the runner repository (`README.md`, `etc/pf.conf`).

All of these checks passed on the development VM: edge to service, DNS, internet through NAT, and blocked traffic to another jail, the jail's own gateway, the host's external address, the LAN, and from a spoofed source.

### Networks (namespace-defined)

A namespace can create private **networks** for its services: one name and one RFC 1918 IP range each, overlapping other namespaces' ranges freely. A service joins at most one network; its cells get an extra interface on a host-only bridge (no host IP, so tenant ranges never enter the host's routing table) and reach each other by `<service>.<network>.internal`, answered per network by the jail resolver. Across hosts, VXLAN over WireGuard joins the bridges. Full design: [networks.md](networks.md).

## Observability

### Logs: VictoriaLogs

```
jail stdout/stderr → daemon(8) syslog → per-cell Unix datagram socket
  → runner (adds trusted namespace/service/release/cell labels) → VictoriaLogs
```

- The runner binds `<privateDir>/log` before the jail starts. It parses RFC 5424 with an RFC 3164 fallback, uses receipt time, replaces identity fields with the desired-state snapshot, truncates messages above 16 KiB, and sends NDJSON batches. `stdout` and `stderr` are intentionally combined in v1.
- Each namespace has a `logs_account_id`, assigned once when the namespace is created. The runner sends that namespace's lines with the `AccountID` header set to it and `ProjectID: 0`. One request is one tenant, so a batch never mixes namespaces. `namespace_id` stays on the line as a field. Stream fields are `service_id`, `stream`, and `source`. Cell logs set `source` to `app`. A service build sets `source` to `build` and uses that namespace's account. A runtime template build sets `source` to `build` and `AccountID` 0. Its lines are queued as the command writes them. Edge access logs set `source` to `http`. Cell logs with no account are dropped. They are not written to account 0.
- Delivery is best effort and fileless. A runner keeps at most 10,000 entries or 16 MiB in memory, preserves one failed batch for retry, and drops the oldest queued entries under pressure. A batch VictoriaLogs refuses with a 4xx (other than 408 and 429) is dropped, so it can't hold back the logs behind it. A missing configuration drains and discards socket traffic. There is no disk spool and workloads never wait for VictoriaLogs.
- Lines a cell writes while its runner is stopped or restarting are lost. Nothing reads the socket then, and the runner binds a fresh one when it comes back. The workload itself keeps running.
- `logs.victorialogs_url` is one global `platform_config` HTTP(S) base URL. The backend never exposes it to users. Retention, storage, backups, and VictoriaLogs authentication are operator-managed. The console has no Logs tab. A namespace reads its logs through the VictoriaLogs datasource in its Grafana org. See [monitoring.md](monitoring.md). Tenant 0 holds edge lines with no service, and runtime template build logs. Namespace Grafana orgs are not attached to it, so those lines are for an operator querying VictoriaLogs directly. A failed runtime build is recorded as `failed`. The output is the log.

### Metrics: VictoriaMetrics

```
each node: vmagent ── remote_write ──► VictoriaMetrics (single-node)
  scrapes: node_exporter, runner /metrics (cells, volumes, S3 payload, exports),
           kproxy /metrics (process health), backend /metrics (service cells),
           service /metrics (optional, declared per service)
```

**The runner's exporter.** With `metrics_listen` set in `runner.json` (off by default, for example `127.0.0.1:9101`), the runner serves Prometheus text at `GET /metrics`:

| Series | Type | Source |
|---|---|---|
| `angelcloud_cell_cpu_percent` | gauge | rctl `pcpu`, percent of one core, the unit of the tier's CPU |
| `angelcloud_cell_memory_bytes` | gauge | rctl `memoryuse`, the counter the tier's memory cap uses |
| `angelcloud_cell_disk_read_bytes_total` | counter | ZFS kstat `nread`, one series per dataset the cell has to itself: its jail root (`dataset="root"`) and each of its volumes (`dataset="volume"`, `volume_id`) |
| `angelcloud_cell_disk_write_bytes_total` | counter | ZFS kstat `nwritten`, same datasets. In practice only volumes grow: the root is read-only |
| `angelcloud_repo_used_bytes` | gauge | `zfs used` of `repos/<namespace>`, labeled `namespace_id`. One runner's share |
| `angelcloud_repo_quota_bytes` | gauge | `zfs quota` of that dataset. Left out when the value is 0, because ZFS reports `quota=none` as 0 |
| `angelcloud_cell_network_receive_bytes_total` | counter | the cell's epair, with `iface` set to `platform` or `private` |
| `angelcloud_cell_network_transmit_bytes_total` | counter | same |
| `angelcloud_volume_used_bytes` | gauge | `zfs used`, labeled `storage_type`: `disk`, `s3_private` or `s3_public`. Changing a volume's S3 access starts a new series |
| `angelcloud_volume_live_used_bytes` | gauge | `zfs usedbydataset`, live dataset storage, with the volume labels |
| `angelcloud_volume_snapshot_used_bytes` | gauge | `zfs usedbysnapshots`, storage retained collectively by all snapshots, with the volume labels |
| `angelcloud_volume_quota_bytes` | gauge | `zfs refquota`, the volume's size, labeled `storage_type` |
| `angelcloud_log_queue_entries`, `angelcloud_log_queue_bytes` | gauge | in-memory VictoriaLogs delivery queue |
| `angelcloud_log_entries_dropped_total`, `angelcloud_log_entries_truncated_total`, `angelcloud_log_delivery_errors_total` | counter | best-effort log delivery health |
| `angelcloud_s3_receive_bytes_total`, `angelcloud_s3_transmit_bytes_total` | counter | S3 object payload per volume, see **S3 payload** below. Only when direct storage is enabled |
| `angelcloud_volume_export_archived_bytes_total` | counter | uncompressed file bytes volume exports archived, every attempt, labeled `namespace_id`, `volume_id`, `destination` |
| `angelcloud_volume_export_transmit_bytes_total` | counter | compressed archive bytes the export destination acknowledged, same labels |

- **Labels:** cells carry `namespace_id`, `service_id`, `service`, `cell_id` and `slot`. Repository gauges carry `namespace_id`. Volumes carry `namespace_id`, `service_id` (the attached service, `(none)` when detached, from the snapshot's `volumes[].service_id`), `volume_id` and `storage_type`. Attaching or detaching changes the label, so the volume continues in a new series. Build jails aren't reported.
- **No commands on a scrape for cells.** Jail usage is the `rctl_get_racct` system call (what `rctl -u` uses), one per cell. Network bytes are one read of the kernel's interface list (`NET_RT_IFLIST`, what `netstat -ib` uses). Disk IO is one `__sysctlbyname` call per counter. Volume space and repository space are one `zfs get` each per scrape.
- **Network bytes** are read on the host side of each epair and swapped to the cell's point of view.
- **Scrapes never wait for a reconcile.** Each reconcile saves the cells and volumes it ended with, and a scrape reports on those. A cell whose jail died since then reads as zero until the next pass restarts it.
- **Not yet:** checkout durations, and the endpoint vmagent would use to discover services' own `/metrics`.

**Service cells.** The backend serves `angelcloud_service_cells` at `GET /metrics` on its HTTP port (3000, not open to the internet). It is a gauge of cells wanted running. Labels are `namespace_id`, `service_id`, `service` (the name) and `tier` (the tier's name). The value is how many of that service's cells on that tier have `desired_state` `running`, including cells that are still starting. A rollout that briefly has two cells in one slot counts both. Each service's current tier is always present, so a stopped service is 0 rather than a missing series. A tier or name that just lost its cells stays at 0 for one hour. `avg_over_time` ignores gaps, and a series that disappeared would still be billed at its last value. vmagent scrapes this endpoint alongside the runner's `/metrics`.

**S3 payload.** Only the runner's `/metrics` response exposes `angelcloud_s3_receive_bytes_total` and `angelcloud_s3_transmit_bytes_total`. They count decoded object bytes for S3 uploads and downloads, labeled `namespace_id`, `volume_id`, and `volume`. Uploads are counted as the runner consumes decoded object bytes. Downloads are counted as the runner sends object bytes over the direct RPC. These values do not prove client receipt. Partial transfers, and transfers that fail afterwards, keep those bytes. Copies, metadata, the file browser, and protocol overhead are not included. The counters are process-local and reset on restart. `rate` and `increase` handle that reset.

**Disk IO comes from ZFS, not rctl.** rctl adds each I/O's bytes to `readbps` and `writebps` and once a second sets them back to zero (or, for a cell over its tier's throttle, takes one second's limit off). A scrape would only see a partial second, and the bytes can't be totaled. OpenZFS keeps running totals for every dataset instead, as sysctls under `kstat.zfs.<pool>.dataset.objset-0x<objsetid>` (`nread`, `nwritten`).

- **What they count.** Bytes read and written through the filesystem, ARC hits included. That is what the service asked for, not what reached the disk. A write counts when the service makes it, before ZFS flushes it.
- **Who it belongs to.** Counters are per dataset, not per process. A cell's jail root and volumes are its own. Its `/srv` checkout is shared by every cell of the service, so those reads are a service series. Cell logs go through a tmpfs socket and aren't counted as dataset writes.
- **One series per dataset, never a sum.** The root's counter starts over at every jail start, the volumes' don't. Added together in one series, a root reset would look to `rate()` like the volumes' whole history arriving at once. Kept apart, a cell's IO is `sum by (cell_id) (rate(...))`. A volume's series moves to a new `cell_id` when a new cell mounts it, so per-volume IO is `sum by (volume_id) (rate(...))`.
- **Finding a dataset's kstats.** The name needs the dataset's `objsetid`, which never changes for a dataset. The reconcile looks it up with `zfs get -Hp objsetid` the first time it sees the dataset and keeps it in memory (after a restart, once more per dataset). Listing the whole `kstat.zfs` tree is avoided: on the edge host it took minutes. The pool is the first component of `zfs_prefix`.
- **Resets.** Each start of a cell's jail is a new root dataset, so the cell's `dataset="root"` series starts over from zero. `rate()` and `increase()` treat the drop as a reset.
- **Checked on the edge host** (FreeBSD 15.1): the kstats exist for jail roots, volumes and checkouts, and grow with use.

- vmagent discovers jails through `http_sd_configs` pointed at the local runner, so deploys never rewrite scrape config.
- Tenant isolation: users see metrics in Grafana, embedded in the service page's Logs & monitoring tab. Each namespace has its own Grafana org. Its VictoriaMetrics datasource adds `extra_label=namespace_id=<id>` to every query, and its VictoriaLogs datasource sends `AccountID` for that namespace's tenant. See [monitoring.md](monitoring.md).
- Later: vmalert, with user-defined alert rules stored in PocketBase.

## Deploy flow

1. The user clicks Deploy in the console (or calls `POST /api/services/{id}/deploy`). The backend creates a `queued` release and a deployment.
2. The runner prepares `repos/<namespace>/<service>/<release>`: it either fetches and checks out the Git ref, or writes the release's snapshotted editor file. A compiled release then replaces that tree with the one file named by `target_binary`. Cells already running keep the previous release's dataset.
3. With the release `ready`, the backend points the service at it and creates a new cell for every slot.
4. For each new cell, the runner clones the runtime template, mounts the checkout at `/srv`, writes the env file, creates the VNET jail, applies rctl and pf, and starts the entrypoint under `daemon(8)`.
5. The health check passes and the runner reports the cell `running` and ready.
6. The backend stops the old cell in that slot, and its edge reconciler loads the new set of upstreams into each kproxy (kproxy retries another cell if one stops first).
7. The deployment succeeds once every slot has a healthy cell of the new release.

Changing environment variables follows the same path from step 3, with a release of the same commit.

## MVP order

Status as of December 2026, in the order planned:

1. **Done.** One host: backend, operator-defined tiers and runtimes, Git and single-file editor sources, build scripts, configuration injection, the watch endpoint, and releases becoming running jails. Runs on arm64 and amd64 hosts.
2. **Done.** kproxy: stateless edge with backend gRPC snapshots, encrypted certificates, HTTP/3, and Caddy-compatible access logs.
3. **Done.** frontend: sign in and sign up, namespaces (create, limits, delete and role-based member management), services (deploy, cells and scaling, environment variables, volumes, networks), tier groups.
4. **Done.** Observability: runners send logs to VictoriaLogs, and the Logs & monitoring tab's Grafana org has a VictoriaLogs datasource and a VictoriaMetrics datasource. The console has no native logs tab; see [monitoring.md](monitoring.md).
5. **Done.** Private repository credentials and Git secrets, the GitHub App with push webhooks and check runs, and `abcli` with the hosted MCP server. See [secrets.md](secrets.md), [github.md](github.md), and [abcli.md](abcli.md).
6. **Not started**, beyond runner heartbeats. Multiple hosts and pools: WireGuard between hosts, a scheduler across runners, `zfs send` of releases, rescheduling.
7. **Single host done.** Networks; VXLAN over WireGuard across hosts is next (see [networks.md](networks.md)).
8. **Done, with limits:** application runtimes (PostgreSQL, MariaDB, Odoo and WordPress), volumes with snapshots and off-host exports, custom domains, scheduled namespace jobs, On-demand cells (scale-to-zero, see [On-demand cells](on-demand-cells.md)), and runtime inheritance. Not yet: a slim runtime/toolchain split for build jails, wildcard custom domains, per-network firewall rules, a bhyve tier, and a service that executes arbitrary commands on a schedule.

These pieces are planned and kept here:

- **Usage charts.** The console shows usage as meters; time-series metrics are in Grafana's Logs & monitoring dashboard (item 4).
- **More than one machine.** A service runs on one machine, and so does any disk attached to it (item 6).

Also built along the way: namespace limits and the switch for namespace creation, approved-only writes, per-tier disk throttles and network caps, runtime minimum tiers and required environment variables, and the operator rebuild switch on runtimes.

## Open decisions

- IPv6 for networks and for the edge-to-cell path (IPv4 only for now). Cells' outbound IPv6 is designed in [ipv6.md](ipv6.md).
- Tenant trust level: jails only, or bhyve from the start.
