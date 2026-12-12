# Collections

The PocketBase collections in the backend, with their fields, relations and access rules. [architecture.md](architecture.md#collections) explains what each one is for; this doc is the schema reference.

Conventions:

- **(auth)** marks a PocketBase auth collection; everything else is a base collection.
- `→ x` is a relation to collection `x`; `→ x (many)` is a multi-relation.
- Every collection also has PocketBase's own `id`, `created` and `updated`.
- **v0** marks collections needed for the first version; the rest come later.
- Platform config collections are **empty at install**. Operators create every pool, tier and runtime.

## Identities

### `users` (auth) · v0

| Field | Type | Notes |
|---|---|---|
| `email`, `password` | auth | PocketBase built-ins |
| `verified` | bool | PocketBase built-in. Confirming the verification email sets it. Password reset and an email change can set it too. For an account that is not approved yet, that is cleared, so only the verification link grants access. Leave OTP and OAuth2 off. They can set this without granting access |
| `approved` | bool | Creating and changing things. Confirming the verification email sets it true. Operators set it false in PocketBase at `/_/` to disable an account, and leave `verified` true so a later confirmation does not turn access back on. Users can read it and can't set it |
| `name` | text, required | Full name, at most 255 characters. Accounts that had none were set to their handle |
| `avatar` | file | Profile picture. JPEG, PNG, SVG, GIF or WebP, up to 5 MB. One file |
| `handle` | text, unique | DNS label of at most 24 characters, with no `--`; also the slug of the user's personal namespace |
| `timezone` | text | The time zone monitoring opens in, as an IANA name. Empty means UTC. Set by the user in their profile |
| `pending_code` | text | A gift card typed at sign-up. Applied when the verification email is confirmed, then cleared. The user can set it only on create |
| `namespace_creator` | bool, hidden | Operator grant. While `namespaces.user_creation` is off, this user may still create shared namespaces. Users cannot set it. See [namespaces.md](namespaces.md#creating-shared-namespaces) |

Hooks: on create, creates the user's personal namespace and owner membership in the same transaction. Only PocketBase superusers can delete accounts, subject to the existing namespace ownership and resource safeguards.

### `runners` (auth) · v0

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | |
| `pool` | → runner_pools | Set from the join token at registration |
| `status` | select | `registering`, `ready`, `draining`, `dead` |
| `machine_arch` | text | Reported (`uname -p`); must match the pool's other runners |
| `osversion` | number | Reported kernel version (`uname -K`) |
| `cpu_count`, `memory_bytes` | number | Reported |
| `allocatable_cpu`, `allocatable_memory` | number | The runner's reported CPUs and memory times the pool's overcommit ratios |
| `jail_subnet` | text | Its /24 from `100.96.0.0/11`, split into a /31 per cell |
| `private_address` | text | Address on the private network |
| `grpc_endpoint` | text | Inbound direct storage RPC endpoint; validated against the registered private address |
| `storage_instance` | text | Fresh process instance fencing stale storage routes |
| `storage_revision` | text | Last acknowledged direct storage policy digest |
| `storage_session` | hidden text | Backend control session fencing superseded watches |
| `storage_last_contact` | date | Last acknowledged policy lease refresh |
| `last_heartbeat` | date | |
| `applied_revision` | number | The config revision the runner last applied, from its heartbeat |
| `repo_usage` | json | Per namespace id: `{"used": <bytes>, "services": {"<service id>": <bytes>}, "datasets": ["<service id>"], "volume_root": true}`. `datasets` is every service dataset the runner holds, and `volume_root` says it holds `volumes/<namespace>`. `used` is `repos/<namespace>` plus a checkout still at the old `repos/<service>` path. Each service figure is `repos/<namespace>/<service>`, including its git store and release trees. A plain number is an older report of the namespace total only. Sent with the heartbeat. Ignored by the config revision |
| `repo_orphans` | json, hidden | Per `<namespace id>/<service id>`, or `<namespace id>` for the roots of a namespace that's deleted or has nothing left on that runner, when that dataset was first seen with no service. Set by the repository sweep. See [architecture.md](architecture.md#repository-sweep) |
| `repo_drops` | json, hidden | The same keys the runner is told to destroy. A namespace root waits until it has no service datasets |
| `wg_public_key`, `wg_endpoint`, `node_address` | text | Later, with WireGuard |

### `edges` · v0

Edge registrations. Kproxy authenticates its control stream with a protected bearer credential; the backend stores only its hash. The current schema contains only kproxy settings; legacy admin fields are removed by migration.

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | |
| `region` | → regions, required, indexed | The region it serves: only that region's web services, pages, custom domains and S3 buckets, on that region's domains. An edge created before regions has none until an operator sets it, and gets no snapshot until then. See [regions.md](regions.md#edges) |
| `token_hash` | hidden text | SHA-256 digest of the kproxy credential |
| `applied_config` | text | Last accepted kproxy snapshot digest |
| `trusted_proxy_cidrs`, `client_ip_headers` | json | Trusted ingress ranges and ordered client-IP headers |
| `last_contact`, `last_error` | date / text | |
| `private_address` | text | |
| `certificate_file`, `private_key_file` | text | Optional backend certificate import paths; serving material is encrypted in backend assets |
| `dns_provider` | select | `cloudflare`, needed for every platform certificate (DNS-01 only). Empty: only custom domains get certificates, with HTTP-01 |
| `dns_token_env` | text | Backend environment variable containing the DNS API token; credentials stay outside the database |
| `acme_email` | email | Contact for the ACME account |
| `wg_public_key`, `wg_endpoint`, `node_address` | text | Later, with WireGuard |

### `edge_configs`

Operator-owned public service traffic profiles. See [Service public traffic](service-traffic.md).
Signed-in users can view the catalog; operators manage profile definitions.

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | Display label |
| `description` | text | Display description, up to 280 characters |
| `icon` | text | Optional Lucide icon name |
| `kind` | select | `crowdsec_ip`, `appsec`, or `legacy`; historical empty values are legacy |
| `default_enabled` | bool | Native defaults attach to new public services; newly created defaults fill unselected capabilities on existing public services |
| `hidden` | bool | Omit card from Public Traffic; preserve selected IDs |
| `config` | json, required | Validated native options; legacy Caddy objects remain inert. Never contains credentials |

`services.edge_configs` is the relation namespace writers update. The service
catalog endpoint returns safe metadata and edge capability availability. Only
one profile of each native kind may be selected; unavailable/legacy profiles
cannot be newly enabled. Existing legacy selections can be retained or removed.
`edges.traffic_capabilities` is backend-recorded JSON from authenticated edge
Watch requests; credentials/endpoints stay in the edge environment.

## Platform config

Writable by platform operators only.

### `platform_config` · v0

| Field | Type | Notes |
|---|---|---|
| `key` | text | Unique per scope |
| `scope` | text | `global` or `runner:<id>` |
| `value` | json | Validated against `schema` before saving |
| `schema` | json | JSON Schema for `value` |
| `version` | number | Bumped on every change. A new revision is sent to runners |

The keys the backend reads, all with scope `global`. Values are JSON: a string, a number, `true`/`false`, or an object. A key that isn't set takes the default in the last column.

| Key | Value | What it does | Unset |
|---|---|---|---|
| `console.host` | string, for example `"console.apps.example.com"` | Console hostname metadata; hosting is separate from kproxy | No console route |
| `storage.direct_namespaces` | JSON array of namespace IDs | Enables direct kproxy-to-runner S3 only for these namespaces; requires fresh runner policy and private endpoint | Disabled |
| `edge.tls_ask_url` | string, for example the backend's base URL | Legacy guard: the API refuses new custom domains and automatic HTTPS until it is non-empty. The backend does not serve this path; certificates arrive in the edge snapshot | Custom domains refused |
| `namespaces.user_creation` | `true` or `false` | Whether every user can create shared namespaces. A user with `namespace_creator` can still create one when this is `false`. See [namespaces.md](namespaces.md#creating-shared-namespaces) | `true` |
| `services.stay_current_required` | `true` or `false` | Enables Stay Current on every existing service and prevents disabling that service flag through the API or console. Global scope only. Turning this off leaves saved flags on and allows opting out again. See [stay-current.md](stay-current.md) | `false` |
| `repos.sweep_enabled` | `true` or `false` | Whether the repository sweep may drop leftover service datasets. Absent means on. Turn it off before restoring an older database |
| `auth.turnstile` | object `{"site_key": "…", "secret_key": "…"}` | Cloudflare Turnstile on sign-in, sign-up, password reset and verification email requests. Global only, never sent to runners. See [captcha.md](captcha.md) | No captcha |
| `namespaces.limit_cpu` | number of vCPU | Default CPU limit of every namespace; see [namespaces.md](namespaces.md#limits) | No limit |
| `namespaces.limit_memory_mb` | whole number of MB | Default memory limit | No limit |
| `namespaces.limit_storage_mb` | whole number of MB | Default total volume size | No limit |
| `namespaces.limit_networks` | whole number | Default number of private networks a namespace may have | No limit |
| `namespaces.limit_pages` | whole number | Default number of pages a namespace may have | No limit |
| `namespaces.limit_repo_mb` | whole number of MB | Default cap on a namespace's repository datasets (`repos/<namespace>`) | No cap |
| `ondemand.idle_timeout_sec` | whole seconds from 1 to 4294967295, global | Idle time before requesting sleep | `300` |
| `ondemand.wake_timeout_sec` | whole seconds from 1 to 99, global | Maximum time to hold a request for a waking cell | `60` |
| `namespaces.limit_build_seconds` | whole number of seconds | Default longest wall time of one build. `0` allows no builds | `300` (set by a migration), then no limit if removed |
| `namespaces.limit_build_mb` | whole number of MB | Default ZFS quota of a build's writable clone. `0` allows no builds | `1024` (set by a migration), then no quota if removed |
| `namespaces.monthly_allowance_credit` | whole number, 0 or more | Global default monthly grant per namespace, in billionths of a dollar. See [credits.md](credits.md#monthly-allowance) | `0` |
| `storage.disk_per_mb_hour` | number, 0 or more | Price of one MB for an hour, in billionths of a dollar, for repositories and volumes with S3 off. Their bytes are added, then rounded up to the next MB. See [credits.md](credits.md#charging) | Free |
| `storage.s3_per_mb_hour` | number, 0 or more | The same, for volumes with S3 on, private or public | Free |
| `storage.export_per_mb` | number, 0 or more | Price of one MB of uncompressed file data a volume export archives, in billionths of a dollar. Charged once per run, rounded up to the next MB. See [credits.md](credits.md#volume-exports) | Free |
| `storage.file_upload_chunk_mb` | number, MB | The file browser sends a larger file in parts of this size, each its own request, for a proxy that caps one request's body (Cloudflare's is 100 MB on its smaller plans). Raised to 5 (every part but the last must be at least 5 MiB) and capped at 5120. Returned to the console as `file_upload_chunk_mb` in `GET /api/platform/info`. See [volume-files.md](volume-files.md) | Each file in one request |
| `monitoring.grafana_url`, `monitoring.grafana_user`, `monitoring.grafana_password`, `monitoring.datasource_url`, `monitoring.dashboard_uid` | strings | Grafana's admin API and what each namespace's org gets. See [monitoring.md](monitoring.md#configuration) | No monitoring |
| `monitoring.public_url` | string, for example `"https://angelbase-monitor.example.com"` | The monitoring embed host. Shows the console's Logs & monitoring tab | No tab |
| `monitoring.jwt_secret` | string of at least 32 bytes, generated with `openssl rand -hex 32` | Backend signing key for namespace dashboard URLs | No signed dashboard URLs |
| `logs.victorialogs_url` | HTTP(S) base URL, for example `"http://127.0.0.1:9428"` | Runner ingestion and the Grafana VictoriaLogs datasource. Query strings, fragments, credentials and runner scopes are rejected | No service log storage |
| `services.demo.source_filename`, `services.demo.source_code`, `services.demo.build_script`, `services.demo.entrypoint` | JSON strings | The landing page's demo on the `bun` runtime. Global only, checked on save, never sent to runners. Seeded with an Elysia app by a migration. See [landing-demo.md](landing-demo.md) | No demo; the hero keeps its illustration |
| `runner.build_cache_envs` | object of environment variable names to strings | Variables a build gets after `ANGEL_BUILD_CACHE` and before the release's own variables, so tools can keep downloads in the family build cache. An empty object is allowed. Names must be environment variable names and values must be strings. Checked on save even when `schema` is empty. See [build-cache.md](build-cache.md) | Only `ANGEL_BUILD_CACHE` is set |

The services and S3 domains are not here: each region has its own, in `regions.services_domain` and `regions.s3_domain`. The regions migration deletes the old global `services.domain` and `storage.domain` keys.

The `namespaces.*` values, the VictoriaLogs URL and `runner.build_cache_envs` are checked on save. Runners receive every `global` and `runner:<id>` value in their snapshot; the logging URL is the first live global setting consumed by the runner. The exception is `monitoring.*`: runners never get those, and changing one doesn't bump the revision.

### `regions`

Where services run. A region has runner pools, edges and networks, and its own services and S3 domains. Superusers only; users read enabled regions with tiers on offer through `GET /api/platform/regions`. See [regions.md](regions.md).

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique, required | DNS label, for example `sgp1`. Fixed once created |
| `display_name` | text, required | Shown to users, for example `Singapore` |
| `country` | text, required | ISO 3166-1 alpha-2 code, uppercase, for example `SG`. Shown as a flag |
| `services_domain` | text, unique, required | Lowercase hostname. Web services in the region are served at `<name>.<namespace slug>.<services_domain>` |
| `s3_domain` | text, unique | Lowercase hostname. The region's S3 endpoint parent: `https://<namespace slug>.<s3_domain>`. Empty: no S3 in the region. See [s3.md](s3.md) |
| `pages_domain` | text, unique | Lowercase hostname. Page hosts are `<page>.<namespace slug>.<pages_domain>`. Empty: no Pages in the region. See [pages.md](pages.md) |
| `sort_order` | number | Order in selectors, the models list and the landing page |
| `enabled` | bool | Disabled regions aren't offered for new services, volumes or networks |

A domain belongs to one region, and no region domain may equal or nest with another at a label boundary (`a.example` and `pages.a.example` conflict; `a.example` and `ba.example` don't). That covers the region's own `services_domain`, `s3_domain` and `pages_domain` and every other region's.

### `runner_pools` · v0

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | Never shown to users; they see the pool's tier groups |
| `region` | → regions, required, indexed | The pool's region, and so of its tiers, runners and volumes. A pool created before regions has none until an operator sets it; a pool without a region, or in a disabled region, offers no tiers |
| `cpu_overcommit` | number | |
| `memory_overcommit` | number | Above `1.0` oversells memory: cells' caps can exceed the runner's RAM, and the host may swap cell memory out under pressure |

### `pool_join_tokens` · v0

| Field | Type | Notes |
|---|---|---|
| `pool` | → runner_pools | |
| `token_hash` | text | The token itself is shown once, at creation |
| `expires_at` | date | |
| `used_by` | → runners | Set when a runner registers with it |
| `note` | text | The operator's own reminder of what the token is for |

### `tier_groups`

A runner pool has tier groups, and a tier group has tiers. Users pick a group, then one of its tiers.

| Field | Type | Notes |
|---|---|---|
| `name` | text | DNS label, unique per region (checked by a hook, since an index can't follow the pool's region); shown when `display_name` is empty |
| `display_name` | text | Shown to users on the group's card |
| `description` | text | One line under the name |
| `pool` | → runner_pools, required | The pool its tiers run on. Can't change while the group has tiers |
| `sort_order` | number | Order of groups in the console |

### `tiers` · v0

| Field | Type | Notes |
|---|---|---|
| `name` | text | Unique per region, checked by a hook, so each region can have its own `x1` |
| `group` | → tier_groups, required | The tier runs on its group's pool |
| `cpu` | number | CPUs as a decimal |
| `memory_mb` | number | Disk is not part of a tier; see `volumes`. Scratch is not part of it |
| `tmpfs_mb` | number | Scratch (`/tmp` and `/var/tmp`) per cell, in MB. Empty means a quarter of `memory_mb`, capped at 256, and at least 1 MB when the tier has memory. A set value replaces that, including past 256. Operators only |
| `max_processes`, `max_open_files` | number | |
| `disk_read_mbps`, `disk_write_mbps` | number | Disk read and write throttles per cell, in MiB/s. Empty means no limit. Reads count only when they go to disk |
| `net_up_mbps`, `net_down_mbps` | number | Network caps per cell, in Mbit/s, for the internet and the load balancer. Private networks aren't capped. Empty means no limit |
| `envs` | json | Variables for a running service, keyed by runtime name. `{"go": {"GOMEMLIMIT": "128MiB", "GOGC": "20"}}`. A service receives only the entry for its runtime, so bun does not receive go's variables. Operators only |
| `build_envs` | json | The same shape, for the build jail only. `{"go": {"GOFLAGS": "-p=1"}}`. A build does not receive `envs`. Operators only |
| `public` | bool | Non-public tiers must be granted to a namespace (later) |
| `sort_order` | number | |
| `enabled` | bool | |
| `credits_per_hour` | number | Charged per cell-hour, in billionths of a dollar (`60000000` shows as $0.06, `60000` as $0.00006). `0` is free. Operators only |

Users can read enabled tiers they are allowed to use. Fixed runtime build and run environment defaults are visible only to PocketBase superusers.

### `runtimes` · v0

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | |
| `display_name` | text | Shown to users on the runtime card; falls back to `name` |
| `description` | text | One line under it |
| `icon` | file | SVG, PNG or WebP, up to 256 KB; the console shows a neutral icon without one |
| `sort_order` | number | Order of the runtime cards |
| `example_entrypoint` | text | A typical command, for example `bun server.ts`; the Entrypoint input's placeholder when this runtime is selected |
| `example_source_filename` | text | Initial filename for the single-file editor; the editor is unavailable unless this and `example_source_code` are set |
| `example_source_code` | text | Initial contents for the single-file editor |
| `example_build_script` | text | Placeholder for the optional build script on service creation and settings |
| `example_build_script_prefill` | bool | When set, the new-service form copies `example_build_script` into the build script. Otherwise that text is only the placeholder |
| `example_entrypoint_editor` | text | Command copied into the Entrypoint input when Code editor is selected |
| `compiled_default` | bool | This runtime can publish one file. The form shows Compiled, checked, when it is set. When it is off, the option is hidden and the API refuses `compiled` |
| `target_binary_example` | text | Placeholder for the binary path when the source is a repository |
| `target_binary_example_editor` | text | Value copied into the binary path when Code editor is selected |
| `shell` | text | The program a console shell runs, an absolute path such as `/bin/sh`. Empty means services on this runtime have no shell and the console hides the tab |
| `application` | bool | A ready-to-use application: services on it have no repository and run its `entrypoint` |
| `entrypoint` | text | An application's command; services can't override it |
| `default_port` | number | An application's default port |
| `private` | bool | An application's port is reachable only from the service's network: the service's type is `private` |
| `required_mount_path` | text | The volume path under `/srv` for services on the runtime, for example `data` for an application or `.wrangler` for workerd. When set, that path is filled in at service creation and can't be changed. Empty means the user chooses |
| `env_reference` | url | A link to the runtime's own documentation of its environment variables, such as an application's configuration page. Shown as **Variable reference** beside the variables |
| `ondemand` | bool | Whether public web services on this runtime can enable On-demand |
| `client_ip_header` | text | A header kproxy sets to the client address on every request to this runtime's services, overwriting the client's own, besides `X-Real-IP` and `X-Forwarded-For`: `CF-Connecting-IP` for workerd. Empty sets none. A valid header name other than `Host`, `Content-Length`, `Transfer-Encoding`, `Connection`, `Upgrade`, `Cookie`, `Forwarded` and `X-Angel-*`. Not allowed on a base. Changing it refreshes edge routes, not the template |
| `min_cpu` | number | Smallest tier CPU (a decimal, as on a tier). Zero means no minimum |
| `min_memory_mb` | number | Smallest tier memory, in MB. Zero means no minimum |
| `base_packages` | json | pkgbase packages from `FreeBSD-base`. Required and non-empty unless the runtime has a `parent` |
| `base` | bool | A FreeBSD base. Hidden from users and not selectable as a service runtime. Fixed at creation |
| `parent` | → runtimes | The base this runtime is cloned from. Empty means it is a base or it still builds from the host |
| `freebsd_release` | text | Required on a base, for example `15.1`. Empty on everything else |
| `service_user` | text | Login for UID 1000. Empty means `svc` |
| `packages` | json | Packages from `FreeBSD-ports`. A base may set these. A child inherits the installed packages from the clone and can add its own |
| `files` | json | Path, contents, mode, and optional owner (UID or user[:group]); see [runtime file ownership](runtime-files.md). A base may set these. A child inherits them from the clone and can add its own |
| `setup_commands` | json | Run in a chroot after packages are installed |
| `envs` | json | Fixed key/value pairs, no templating |
| `required_envs` | json | Variables a service must set before it deploys: `{"POSTGRES_USER": {"default": "postgres", "description": "Database role"}, "POSTGRES_PASSWORD": {"secret": true, "immutable": true, "description": "Used on first start"}}`. `secret` means the value has to be stored as a secret. `immutable` means the value is set when the service is created and cannot be changed afterwards. `description` is optional. `default` is an optional starting value the console fills in when the service is created. The user can change it before the first save. It is visible to users, so it is not a place for a real secret |
| `requirements` | json | Advisory needs for the new-service form: `{"private_network": true, "services": [{"runtime": "mariadb"}]}`. `private_network` asks for a private network. `services` names runtimes that network should already contain, in the same namespace. The console can ignore them for that creation. The API does not enforce them. At most 8 services. A service entry needs `private_network`. Empty means no requirement |
| `smoke_tests` | json | Commands that must pass before a version is published |
| `pools` | → runner_pools (many) | Pools to build it for |
| `enabled` | bool | |
| `definition_hash` | text | Computed by a hook over the fields that affect the template |
| `rebuild` | bool | An operator switch, hidden and excluded from the catalog. Setting it to true queues a fresh version of the current definition even when a ready version already matches, then the save stores it as false. A version of the same definition already queued or building is not repeated |

Raw runtime records are available only to PocketBase superusers. Signed-in users get selectable runtimes through `GET /api/platform/models`, which returns catalog and onboarding fields with boolean `shell` and `rpc` capabilities. The catalog omits build inputs, fixed environment defaults, and shell and RPC executable paths. `display_name`, `description`, `icon`, `sort_order`, `example_entrypoint`, `example_source_filename`, `example_source_code`, `example_build_script`, `example_build_script_prefill`, `example_entrypoint_editor`, `compiled_default`, `target_binary_example`, `target_binary_example_editor`, `shell`, `required_envs`, `requirements`, `required_mount_path`, `env_reference`, `ondemand`, `client_ip_header`, `min_cpu` and `min_memory_mb` are not part of the template: changing them never queues a build.

### `runtime_versions` · v0

| Field | Type | Notes |
|---|---|---|
| `runtime` | → runtimes | |
| `pool` | → runner_pools | |
| `version` | number | Increases per (runtime, pool) |
| `definition_hash` | text | The definition it was built from |
| `status` | select | `queued`, `building`, `ready`, `failed`, `retired` |
| `snapshot` | text | `zroot/angelcloud/templates/<runtime>/v<n>@ready` |
| `freebsd_version` | text | For example `15.1-RELEASE-p6` |
| `osversion` | number | Must not exceed a runner's kernel to run there |
| `packages` | json | Exact installed versions |
| `size_bytes` | number | `zfs used`, what this version stores beyond its parent |
| `total_bytes` | number | `zfs referenced`, the whole userland |
| `parent_version` | → runtime_versions | The version this one was cloned from. Set when the build starts |
| `runtime_version` | text | The runtime's own version it was built with, such as Bun's `1.4.5`, copied from the runtime's `version` when queued. Empty when the runtime has none |
| `audit` | json | `pkg audit` result |
| `built_by` | → runners | |
| `built_at` | date | |

Written only by the runner building it; read by operators.

## Tenancy

See [namespaces.md](namespaces.md) for the model.

### `namespaces` · v0

| Field | Type | Notes |
|---|---|---|
| `slug` | text, unique | DNS label of at most 24 characters, with no `--`; reserved slugs refused |
| `avatar` | file | Picture for a shared namespace. JPEG, PNG, SVG, GIF or WebP, up to 5 MB. Only a shared namespace keeps a new picture. A personal namespace shows its user's picture. A system namespace shows an initial |
| `kind` | select | `personal`, `shared`, `system`. A system namespace is for resources the platform runs for itself. Operators set it. It is not billed and has no resource limits. See [namespaces.md](namespaces.md#kinds-of-namespace) |
| `personal_for` | → users, unique | Set only for personal namespaces |
| `limit_cpu` | number | This namespace's vCPU limit. `0` uses the platform default, `-1` allows none, above `0` is its own limit. Operators only; ignored when users send it. See [namespaces.md](namespaces.md#limits) |
| `limit_memory_mb` | number | The same, for memory in MB |
| `limit_storage_mb` | number | The same, for total volume size in MB |
| `limit_networks` | number | The same, for how many private networks the namespace may have. The platform default is `namespaces.limit_networks` |
| `limit_pages` | number | The same, for how many pages the namespace may have. The platform default is `namespaces.limit_pages` |
| `limit_repo_mb` | number | Cap on this namespace's repository datasets, in MB. `0` uses the platform default `namespaces.limit_repo_mb`, `-1` allows none, above `0` is its own cap. The runner sets it as the ZFS `quota` of `repos/<namespace>`. Operators only |
| `limit_build_seconds` | number | Longest wall time of one build, in seconds. `0` uses the platform default `namespaces.limit_build_seconds`, `-1` allows no builds, above `0` is its own limit. Operators only |
| `limit_build_mb` | number | ZFS quota of a build's writable clone, in MB. `0` uses the platform default `namespaces.limit_build_mb`, `-1` allows no builds, above `0` is its own quota. Operators only |
| `credits` | number | Non-expiring balance in billionths of a dollar, including gift-code credits. A negative value is debt. Operators can set it. The available balance is `credits + allowance_credit` |
| `allowance_credit` | number | Remaining monthly grant, spent before `credits`. Backend-managed |
| `monthly_allowance_credit` | whole number | Operator override for the monthly grant. `0` inherits the platform default, `-1` disables it, and a positive value sets the amount |
| `credits_hour` | text, hidden | The UTC hour this namespace was last charged (`2026-11-04T18`). Stops the same hour from being charged twice |
| `credits_minute` | number, hidden | UTC minute when this namespace is charged. One of 0, 5, 10, ..., 55. Chosen once on create and never changed |
| `charge_credits` | bool, hidden | Operator switch. Setting it charges this namespace now, ignoring its minute and whether this hour was already charged. The save stores it as false again. Members cannot set it, and only superusers see it in API responses |
| `readers`, `writers`, `admins` | → users (many) | Maintained by a hook from `namespace_members`; used by access rules |
| `grafana_org_id` | number, hidden | The namespace's Grafana org. Set by the backend on the first Monitoring visit. See [monitoring.md](monitoring.md#tenancy) |
| `encryption_key` | text, hidden | The namespace's key, wrapped with the platform key. Set on create and never changed. See [encryption.md](encryption.md#namespace-key) |
| `logs_account_id` | number, hidden | VictoriaLogs AccountID for this namespace's logs. Assigned once, on create, and never changed. `0` is unused. ProjectID is always `0` |
| `egress_ip` | text | Later: optional static outbound IP |

### `namespace_members` · v0

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | |
| `user` | → users | |
| `role` | select | `owner`, `admin`, `developer`, `viewer` |

Unique on (`namespace`, `user`). Personal namespaces accept only their own user as owner. A shared namespace must keep at least one owner.

`GET /api/namespaces/{id}/members` returns each membership's id, role, name and handle to anyone who can read the namespace. It does not return email. The users collection stays private, so expanding `user` on a membership still cannot load another account.

## Services and deploys

### `services` · v0

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | |
| `name` | text | DNS label, unique per namespace, fixed once created: 3 to 50 characters, or up to 63 for a branch. The field allows 63; a hook holds other services to 50. A web service's hostname is `<name>.<namespace slug>.<services domain of its region>`. A branch's starts with its parent's name and a hyphen |
| `type` | select | `web` (public HTTPS on its port), `private` (an application's port, reachable only from its network), `worker` (no port) |
| `repo_url` | text, encrypted | Stored in the hidden `repo_url_sealed`, and returned by the API as `repo_url`. See [encryption.md](encryption.md#stored-fields). `https://`, `ssh://` or scp-like `user@host:path`, with a public host and a repository path, and no credentials; checked by a hook; required except for application services, which have none. On a GitHub service the backend derives it (`https://github.com/<owner>/<repo>.git`) and ignores a client's value. See [github.md](github.md) |
| `git_secret` | relation → `secrets`, optional | The Git secret checkouts sign in with: `git_https` for an https URL, `git_ssh` (required) for an SSH URL. Same namespace; cleared when the secret is deleted, or when the service has no repository. Always empty on a GitHub service, which clones with a minted installation token. See [secrets.md](secrets.md#services) |
| `git_provider` | select | `git` (default) or `github`. A standalone service may switch between them on update (refused for a branch, a parent with branches, or during an active deploy); a family always shares one provider. See [github.md](github.md) |
| `git_installation` | text | GitHub App installation ID, as a decimal string. Required with `git_repo_id` on a GitHub service; cleared on a Git service |
| `git_repo_id` | text | GitHub repository ID, as a decimal string, stable across renames. Required with `git_installation` on a GitHub service; cleared on a Git service |
| `git_repo` | text | `owner/name` as GitHub last reported it. Backend-only (maintained from GitHub); empty on Git services |
| `git_default_branch` | text | The GitHub repository's default branch as last reported. Empty `ref` follows it on a GitHub service. Backend-only; empty on Git services |
| `auto_deploy` | bool | Deploy on a push (or tag push) to `ref` through the GitHub App webhook. Default true on a created GitHub service, forced on when switching to GitHub unless the request supplies it; always false on Git services |
| `ref` | text | Default `master` on a Git service. On a GitHub service it may be empty, meaning follow `git_default_branch`. Unique within a family (compared by effective ref): a parent and its branches never deploy the same ref |
| `parent` | → services, optional | Set on a [branch](branches.md) when it's created, by `POST /api/services/{id}/branches` only, and never changed. One level: a parent has no parent. A parent can't be deleted while it has branches. Backend-only |
| `ref_missing_since` | date | When a fetch, a webhook or a checkout found the service's Git branch gone from its repository; cleared when one finds it again. Display only: it doesn't wake runners. Backend-only |
| `build_cache_generation` | number | Incremented when a namespace writer clears the family's build cache (`POST /api/services/{id}/build-cache/clear`). Stored on the parent. A branch clears the same field. The next build recreates the cache. Backend-only |
| `git_generation` | number | Incremented when a namespace writer resets the family's Git store (`POST /api/services/{id}/repo/reset`). Stored on the parent. A branch resets the same store. Each runner deletes its own store and downloads the family's current branches again. Backend-only |
| `git_cloned_generation` | number | Unused. Left in place so older rows still load. Per-runner progress is `git_runner_generations`. Backend-only |
| `git_runner_generations` | json | Map of runner id to the generation that runner has finished fetching. A snapshot includes the repository URL and Git secret for a runner until its entry catches `git_generation`. Backend-only |
| `git_reset_error` | text | The last reason a runner's reset fetch failed. Empty after a successful fetch, and cleared when a writer asks for a new reset. Backend-only |
| `root_dir` | text | Default `/` |
| `runtime` | → runtimes | Enabled, not a base, and built for the tier's pool. A service can move to another runtime: neither the current one nor the new one may be an application, and a volume it has must already be at the new runtime's required mount path. Saved changes apply on the next deploy. See [runtime-change-plan.md](runtime-change-plan.md) |
| `entrypoint` | text | Required; runs exactly as given, for example `./bin/server` |
| `stay_current` | bool | Stay Current: redeploy the currently deployed commit or editor snapshot when a newer version of its runtime is ready in its pool. Defaults to on in service creation; the migration enables existing services. A branch inherits its parent's setting. Platform enforcement prevents opting out. See [stay-current.md](stay-current.md) |
| `runtime_update_attempt` | text, hidden | Backend-only last attempted deployed-release/target-runtime pair. Prevents repeated failed automatic builds even after deployment history is pruned |
| `build_script` | text | Optional; run after each checkout in a build jail (see architecture.md, Builds) |
| `compiled` | bool | Publish one file instead of the checkout. Refused when the runtime's `compiled_default` is off. Cleared, with `target_binary`, on an application |
| `target_binary` | text | Path of that file, relative to the working directory. Required when `compiled` is set, and cleared when it is not |
| `port` | number | Primary listener, exposed as `PORT`. Namespace admins can configure it. The default is `3000` for a web service or the application’s default. Changes apply on the next deploy |
| `additional_ports` | json | Namespace admins configure up to nine `{slot, port, label?}` entries for web services. Stable slots 1–9; unique port numbers in 1–65535, distinct from primary; optional labels up to 64 characters. A referenced slot cannot be removed |
| `tier` | → tiers | Also sets the service's region: tier → group → pool → region. Services have no region field; records are enriched with `region_name`. A new service, or a tier change, needs the tier's region enabled |
| `network` | → networks | The private network it's in, if any; see [networks.md](networks.md) |
| `edge_configs` | → edge_configs | Typed HTTP profiles on a public web service. Writers update it; native defaults apply as described above |
| `desired_state` | select | `running`, `stopped`; set by the user. A stopped service runs no cells and takes nothing from its namespace's limits |
| `cell_count` | number | Configured replicas (0–100), default 1. On-demand requires 1 |
| `ondemand` | bool | An eligible web service reserves capacity for one cell and releases the cell after an idle window. A manual stop preserves this setting |
| `waking_since` | date | Backend-owned start of an outstanding wake, including a deployment's wake. Empty after readiness, retirement, or wake failure |
| `release` | → releases | The release its cells should run; written by the backend only |
| `env_version` | number | Bumped on every change to its variables; written by the backend only |

### `cells` · v0

A cell is the smallest unit of deployment: one jail running one release of a service. Cells are created and retired by the backend and never change: a new release or new variables mean new cells. Users can only read them.

| Field | Type | Notes |
|---|---|---|
| `service` | → services | Cascade delete |
| `namespace` | → namespaces | Copied, for access rules |
| `release` | → releases | What the cell runs |
| `runner` | → runners | Where it runs |
| `slot` | number | `0` to `cell_count - 1`; during a rollout a slot briefly has an old and a new cell |
| `tier` | → tiers | |
| `placed_resources` | json | CPU, memory, scratch (`tmpfs_mb`) and limits from the tier at creation |
| `network`, `network_address` | → networks, text | The service's network and the cell's address in it, at creation |
| `mounts` | json | The volumes mounted at creation, as `[{"volume": "<id>", "path": "<under /srv>"}]` |
| `desired_state` | select | `running`, `stopped` (retired; deleted once its runner reports it stopped) |
| `actual_state` | select | `pending`, `starting`, `running`, `stopping`, `stopped`, `failed`; reported by the runner |
| `ip` | text | The cell's address on its /31 |
| `ready_at` | date | Set when the runner's health check first passes |
| `restarts` | number | |
| `last_exit_reason` | text | For example `memory_limit` |

Status reports touch only the runner-reported fields, so they don't bump the config revision.

### `env_vars` · v0

A service can have up to 200 variables and 256 KB of them. A namespace's variables, counted once per cell, can take up to 4 MB: they go to the runner in a snapshot shared with other tenants. Names starting with `LD_` are refused.

A service's environment variables, encrypted at rest and backend-only. Read through `GET /api/services/{id}/env`, which namespace readers can call and which never returns a secret's value. Written only through `PUT /api/services/{id}/env`, which replaces the whole set and makes one release.

| Field | Type | Notes |
|---|---|---|
| `service` | → services | Cascade delete |
| `namespace` | → namespaces | Copied, for access rules |
| `key` | text | `^[A-Za-z_][A-Za-z0-9_]*$`; unique per service; not `PORT`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `PATH` or `ANGEL_*` |
| `secret` | bool | Write-only: the value can never be read back |
| `immutable` | bool | Set from the runtime's `required_envs` when the variable is first saved. The value cannot be changed afterwards, and the flag is never cleared. The variable can be removed once the runtime no longer requires it |
| `stage` | select | `run` or `build`. A run variable reaches the service and its builds. A build variable reaches builds only, and changing one doesn't roll the cells |
| `ciphertext` | text, hidden | The value, AES-256-GCM with the namespace's environment key. See [encryption.md](encryption.md#environment-variables) |

### `service_routes`

A path on a service's addresses, sent to its own primary/additional ports or another web service's primary port in its namespace. Readable by the namespace. Written only through `POST` and `DELETE /api/services/{id}/routes`, by namespace admins. See [architecture.md](architecture.md#service-routes).

| Field | Type | Notes |
|---|---|---|
| `service` | → services | The service whose addresses it applies on. Cascade delete |
| `namespace` | → namespaces | Copied, for access rules |
| `path` | text | Like `/api`, with no trailing slash. Unique per service and `exact`, without regard to case |
| `target` | → services | This service or a web service in the same namespace. Cascade delete |
| `target_port` | number | Destination slot: 0 is primary (default for existing routes), 1–9 is an additional port of the source service only |
| `strip_path` | bool | Removes the path before the request reaches the target. On a prefix route, the path alone redirects to it with a slash |
| `exact` | bool | Matches the path alone; a prefix route also matches everything under it |

### `releases` · v0

A record of one deploy. Git contents live in that release's checkout (`zroot/angelcloud/repos/<namespace>/<service>/<release>`). An editor release keeps its single-file source snapshot so the runner can materialize it and the console can compare the active release with edits. An environment release has no checkout of its own.

| Field | Type | Notes |
|---|---|---|
| `service` | → services | |
| `namespace` | → namespaces | Copied |
| `version` | number | Increases per service |
| `ref` | text | As requested. For a pinned release, the full commit SHA |
| `pinned` | bool | Checked out at exactly `ref`, a commit, or failed. Set by webhook deploys of a pushed commit; copied to environment releases. See [webhooks.md](webhooks.md#pinned-commits) |
| `commit_sha` | text | Resolved at deploy time |
| `runtime_version` | → runtime_versions | Pinned template. Cleared when that version row is deleted |
| `runtime` | → runtimes | Runtime this release was built for. Copied from the version so it remains after that row is deleted |
| `pool` | → runner_pools | Pool that version was built in. Copied the same way |
| `runtime_version_number` | number | That version's number. `0` means it was not recorded |
| `runtime_version_string` | text | That version's `runtime_version`, such as `1.4.5`, shown on the service page. Empty when unknown |
| `entrypoint`, `port` | text / number | As they were at deploy time |
| `additional_ports` | json | Deployed port slots copied from the service. Environment releases and automatic runtime upgrades copy the previous release’s slots |
| `build_script` | text | The service's build script at deploy time (copied to environment-only releases) |
| `compiled` | bool | Whether this release published one file. Copied from the service for a deploy, and from the previous release for an environment release |
| `target_binary` | text | The file that release published, relative to the working directory |
| `root_dir` | text | Working directory at deploy time. `/` is the service root. Empty means the release was stored before this field, so the next deploy builds again |
| `source_filename`, `source_code` | text | Editor source at deploy time. `source_code` is stored encrypted in the hidden `source_code_sealed`. `source_code` is hidden from collection responses and is returned only for the active release by the authorized `GET /api/services/{id}/deployed-source` comparison endpoint |
| `env_version` | number | The set of variables this release runs with |
| `reason` | select | `deploy` (new code) or `env` (same commit, new variables) |
| `status` | select | `queued`, `checking_out`, `building`, `ready`, `failed` |
| `runner` | → runners | The runner that checked it out |
| `error` | text | |
| `checked_out_at` | date | |
| `tree` | text | The release whose checkout dataset cells of this release mount. A deploy release points at itself. A deploy that reuses the running build points at that tree and has dataset `none`. An environment release points at the release it was copied from |
| `dataset` | select | `keep` (the runner holds this release's dataset), `drop` (destroy it), `gone` (destroyed), `none` (this release has no dataset of its own). Written by the backend |

### `deployments` · v0

| Field | Type | Notes |
|---|---|---|
| `service` | → services | |
| `namespace` | → namespaces | Copied, for access rules |
| `release` | → releases | Target |
| `from_release` | → releases | Previous, if any |
| `kind` | select | `deploy`, `env_change`, `upgrade`, `tier_change` |
| `status` | select | `pending`, `checking_out`, `building`, `rolling_out`, `succeeded`, `failed` |
| `events` | json | Timeline shown in the console |
| `created_by` | → users | Empty for a webhook deploy |
| `webhook` | → webhooks, optional | The webhook that started it |
| `github_check_run_id` | text, hidden | The GitHub check run following this deployment, on a GitHub service's deploy. Backend-only |
| `github_check_state` | text, hidden | Last check state sent to GitHub: `in_progress`, `success`, `failure` or `cancelled`. Backend-only |
| `superseded` | bool | Set when this deployment was ended because a newer release took over, so its check run concludes `cancelled` rather than `failure`. Backend-only |

### `github_connections` and `github_deliveries`

A namespace's GitHub App authorizations and the App webhook's delivery log. No collection API rules: everything goes through the routes in [github.md](github.md). Both are closed to namespace API keys at the record level (`keyClosedCollections`); a key reaches repositories only through the writer-level picker routes.

`github_connections`: `namespace` (relation, cascade delete), `account_id` (required; unique per namespace with `namespace`), `account_login`, `account_type`, `avatar_url`, hidden `access_token_sealed`/`refresh_token_sealed` (encrypted OAuth tokens), `expires_at`, `refresh_expires_at`, `revoked_at`. A connection belongs to the namespace, not to the member who authorized it.

`github_deliveries`: `delivery_id`, `event` (`push`/`check_run`), `installation`, `repo_id`, `branch`, `commit`, `service` (relation, empty when nothing matched), `outcome` (`pending`, `deployed`, `ignored`, `rejected`), `message`, `deployment` (relation). Unique per `(delivery_id, service)`; pruned after 30 days. A push commit deployed before and since superseded is ignored rather than redeployed, so a replayed signed payload cannot roll a service back.

### `webhooks`

A service's webhooks, any number of them. No collection API rules: everything goes through `/api/services/{id}/webhooks`. See [webhooks.md](webhooks.md).

| Field | Type | Notes |
|---|---|---|
| `service` | → services | Deleted with the service |
| `name` | text | Optional, up to 64 characters, to tell a service's webhooks apart |
| `namespace` | → namespaces | Copied, for the data key |
| `kind` | select | `github`, `gitlab`, `gitea`, `generic` |
| `secret_sealed` | text, hidden | The secret, encrypted. See [encryption.md](encryption.md#stored-fields) |
| `created_by` | → users | |
| `last_delivery_at`, `last_delivery_id` | date / text | The latest authenticated delivery |

### `webhook_deliveries`

Authenticated deliveries, for replay protection and the console. Each webhook keeps its latest 100, none older than 30 days.

| Field | Type | Notes |
|---|---|---|
| `webhook` | → webhooks | Deleted with the webhook |
| `delivery_id` | text | The sender's delivery ID, unique per webhook when set |
| `event`, `branch`, `commit` | text | As read from the delivery |
| `outcome` | select | `deployed`, `ignored`, `rejected` |
| `message` | text | Why, as shown in the console |
| `deployment` | → deployments, optional | The deploy it started |

## Later

### `domains`

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | Must match the owner's namespace |
| `service` | → services | The service owner, or empty for a page domain. Exactly one of `service` and `page` is set |
| `page` | → pages | The page owner, or empty for a service domain |
| `hostname` | text, unique | |
| `apex` | bool | A root domain, like `example.com`. Set when the domain is added. Always verified with TXT |
| `verified_target` | text | Service hostname that passed CNAME verification |
| `verified_at` | date | Last successful verification; empty when inactive |
| `last_checked_at` | date | DNS check time and cooldown |
| `dns_failed_since` | date | Start of the 24-hour DNS failure grace period |
| `https_checked_at` | date | Last HTTPS readiness probe |
| `expires_at` | date | Seven-day expiry for never-verified claims; cleared after verification |
| `last_error` | text | User-facing DNS or HTTPS status |
| `status` | select | `pending`, `configuring`, `ready`, `attention` |
| `verification_method` | select | `cname` or `txt`. Always `txt` for a root domain |
| `verification_token` | text | Value expected at `_angelbase.<hostname>` for TXT verification |
| `certificate_mode` | select | `automatic` or `uploaded` |
| `certificate_pem` | text, hidden | Uploaded PEM chain, leaf first |
| `certificate_key_encrypted` | text, hidden | Private key, AES-256-GCM with a key derived from `platform.key` |
| `certificate_fingerprint` | text | SHA-256 of the uploaded leaf, pinned by the readiness probe |
| `certificate_issuer`, `certificate_names`, `certificate_expires_at` | text, json, date | Uploaded certificate details shown in the console |
| `redirect_default` | bool | The service hostname redirects (308) here while this domain is verified. At most one per service |

Users read their namespaces' bindings, but all writes use the custom-domain endpoints. See [custom-domains.md](custom-domains.md).

### `domain_targets`

Backend-only hostname reservations. `hostname` is globally unique; `service_id` and `page_id` are plain text, deliberately not relations, so reservations survive service or page deletion and prevent stale CNAMEs from authorizing a different owner. Exactly one of the two is set.

### `volumes`

Persistent storage a namespace owns. See [architecture.md](architecture.md#volumes).

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | Fixed once created |
| `name` | text | Letters, digits, hyphens and underscores; unique per namespace. Not a hostname |
| `pool` | → runner_pools | Fixed. Only services whose tier's group is on this pool can attach it. The volume's region is this pool's; records are enriched with `region`, `region_name` and the region's `s3_domain` |
| `size_mb` | number | The dataset's `refquota` (a cap, not a reservation). Users can grow it. Only operators can shrink it, in PocketBase at `/_/`, while it's `ready` and down to what it stores plus 16 MB |
| `service` | → services | The service it's attached to, if any; a service with a volume runs at most one cell |
| `mount_path` | text | Where, relative to `/srv`, for example `uploads`; normalized by a hook |
| `runner` | → runners | Set by the backend when created; the volume never moves |
| `desired_state` | select | `present`, `deleted`; set by the backend (a delete request marks it `deleted`) |
| `status` | select | `pending`, `ready`, `failed`; reported by the runner |
| `used_bytes` | number | Reported by the runner |
| `logical_bytes` | number | ZFS `logicalreferenced`: uncompressed live data, without snapshots. Reported by the runner. Estimates what a volume export archives. A report of 0 keeps the last value |
| `last_error` | text | Reported by the runner |
| `s3` | bool | Volume is an S3 bucket when true, ready, and not deleted. Default false. Writers set it. See [s3.md](s3.md) |
| `public` | bool | Anonymous HeadObject and GetObject while `s3` is true. Default false. Has no effect while `s3` is false |
| `copy_from` | text | A branch's volume made as a copy: the volume, on the same runner, whose files it starts with. Its service's cells wait until it's `ready`. Backend-only |

Readers can list and view. Writers create, attach, detach, resize and delete. A volume's name cannot change through the records API. `runner`, `desired_state`, `status`, `used_bytes`, `logical_bytes` and `last_error` are written only by the backend and runners. The record is removed once the runner reports the dataset destroyed.

`cells.mounts` records the volumes a cell was created with (`[{volume, path}]`); a service whose attachments differ gets new cells.

### `secrets`

A namespace's credentials for the platform to use on its behalf: Git over HTTPS or SSH, and S3 keys. Values are encrypted and never returned, apart from an S3 key's secret once, when it's created. There are no collection API rules. Everything goes through `/api/namespaces/{id}/secrets`. See [secrets.md](secrets.md).

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | Deleted with the namespace |
| `name` | text | Up to 64 characters. Unique in the namespace, without regard to case |
| `kind` | select | `git_https`, `git_ssh` or `s3` |
| `username` | text | `git_https`: the username, when set |
| `public_key`, `fingerprint` | text | `git_ssh`: the public key, in `authorized_keys` form, and its SHA256 fingerprint |
| `access_key_id` | text | `s3`: `ac` plus 18 random hex characters, unique |
| `password_sealed`, `private_key_sealed`, `passphrase_sealed`, `secret_sealed` | text, hidden | The values, encrypted. See [encryption.md](encryption.md#stored-fields) |
| `created_by` | → users | Who created it |

### `networks`

A private network in a namespace. See [networks.md](networks.md).

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | |
| `name` | text | DNS label, unique per namespace, fixed once created; part of `<service>.<network>.internal` |
| `region` | → regions, required, indexed | Must be an enabled region on create; fixed afterwards. A network created before regions takes the region of the first service saved in it. Records are enriched with `region_name` |
| `ip_range` | text | CIDR in RFC 1918, prefix `/8` to `/28`, written as its network address; must not overlap the namespace's other networks; fixed once created |
| `vxlan_id` | number, hidden | The VNI, assigned by the backend, unique |

A network can't be deleted while a service is in it. Services join one through `services.network`; cells record theirs:

| Collection | Field | Notes |
|---|---|---|
| `services` | `network` → networks | Optional, same namespace and same region as the service's tier; changing it rolls the cells |
| `cells` | `network` → networks | The network the cell was created in |
| `cells` | `network_address` | Assigned by the backend; unique per network |

### `pages`

A static site served from a public S3 volume. See [pages.md](pages.md).

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | Fixed once created; deleted with the namespace |
| `name` | text | DNS label, 3 to 50 characters, unique per namespace, not one of the reserved service names; fixed once created. Part of `<name>.<namespace slug>.<pages_domain>` |
| `region` | → regions, required | An enabled region with a `pages_domain`; fixed once created. Records are enriched with `region_name`, `volume_name`, `host`, `url`, `status` and `status_reason` |
| `volume` | → volumes | Optional. Must be a public S3 volume in the page's region, attached to a service or not. Several pages may share one, usually each with its own `root` |
| `spa` | bool | Serve `index.html` for extensionless paths that match no object. Default off |
| `root` | text | The folder in the volume to serve, stored with one leading slash and none at the end: `/static`, or `/` for the top level |
| `enabled` | bool | Default on. Off answers 503 |
| `status` | computed | `ready`, `disabled`, `needs_direct_s3`, `unconfigured`, `volume_unavailable`, `volume_wrong_region`, `needs_s3`, `needs_public` or `namespace_restricted` |
| `status_reason` | computed | A sentence for people when the page is not ready |

Readers can list and view. Writers create, connect or disconnect a volume, change `spa` and `enabled`, and delete. A page's name and region cannot change through the records API. A volume pages serve can't be deleted until every page disconnects it.

### `credit_codes`

Gift cards. No collection API. Operators create them in PocketBase at `/_/`. See [credits.md](credits.md#codes).

| Field | Type | Notes |
|---|---|---|
| `code` | text, unique | 4 to 32 letters, digits, or dashes. Stored in capitals |
| `credits` | number | Added to the redeemer's personal namespace, in billionths of a dollar. At least 1 |
| `max_uses` | number | How many accounts can use it. Left empty, it is saved as 1 |
| `uses` | number, hidden | How many times it has been used |
| `active` | bool | Has to be on, or the code is refused |
| `note` | text | Up to 280 characters, for the operator |

### `credit_redemptions`

One row per account per code. No collection API.

| Field | Type | Notes |
|---|---|---|
| `user` | → users | Deleted with the user |
| `code` | text | The code that was used |
| `credits` | number | What this account's personal namespace received |

## Access rules

| Collections | Read | Write |
|---|---|---|
| Tenant data: `services`, `cells`, `releases`, `deployments`, `domains`, `volumes`, `networks` | `namespace.readers.id ?= @request.auth.id` | `namespace.writers.id ?= @request.auth.id`; `domains` and members need `namespace.admins` |
| `env_vars` | No records API. Readers through `GET /api/services/{id}/env` (secret values never) | Writers, only through `PUT /api/services/{id}/env` |
| `namespaces`, `namespace_members` | Members of the namespace | Admins (owners for owner changes) |
| `tier_groups`, `tiers`, `runtimes` | Any signed-in user (enabled, public tiers; enabled runtimes) | Platform operators |
| `edge_configs` | Any signed-in user | Platform operators. Namespace writers turn one on or off through `services.edge_configs` |
| `platform_config`, `regions`, `runner_pools`, `pool_join_tokens`, `runtime_versions` | Platform operators. Users see enabled regions through `GET /api/platform/regions` | Platform operators; `runtime_versions` by the building runner |
| `secrets` | No collection API | Readers list through `/api/namespaces/{id}/secrets`, without values. Writers create, replace and delete. An S3 secret is returned only on create |
| `credit_codes`, `credit_redemptions` | No collection API | An approved user redeems through `POST /api/credits/redeem` |
| `webhooks`, `webhook_deliveries` | No collection API | Readers through `GET /api/services/{id}/webhooks` and `…/{webhook}/deliveries`, never the secret. Writers create, change, rotate and delete. The secret is returned only on create and rotate |
| Runner-owned fields on `releases`, `cells`, `runtime_versions` | | The assigned runner only (`runner = @request.auth.id`) |

Every user write above also needs an approved account. Confirming the verification email sets `approved`. A hook refuses an unapproved user's create, update or delete on `namespaces`, `namespace_members`, `services`, `networks` and `volumes` with 403. `POST /api/services/{id}/deploy`, `PUT /api/services/{id}/env` and `POST /api/credits/redeem` do the same. Reads are unaffected, and the backend still creates an unapproved user's personal namespace at sign-up. Signing up sends the verification email. A code saved on `pending_code` is applied when that email is confirmed.

Logs and metrics are not stored in PocketBase; they go to VictoriaLogs and VictoriaMetrics.


### `activity_events`

Namespace activity, written only by the backend. All public record API rules are
locked; reads go through `GET /api/namespaces/{id}/activity` with namespace reader
access, including namespace superadmins. There is no history backfill.

| Field | Type | Meaning |
| --- | --- | --- |
| `namespace` | relation | Required owning namespace; cascade on namespace deletion |
| `sequence` | integer | Globally increasing transactionally allocated cursor key |
| `request_id`, `operation_key` | text | Backend correlation and logical operation identity |
| `action`, `source` | text | Registered action; api, webhook, s3, runtime_upgrade or schedule |
| `actor_kind`, `actor_id`, `actor_label` | text | Captured user/operator/webhook/key/system/schedule identity, independent of target deletion |
| `resource_type`, `resource_id`, `resource_name` | text | Primary resource and captured display name |
| `result` | text | succeeded, accepted, failed, skipped, pending or unknown |
| `http_method`, `route`, `http_status` | text/integer | API method, route template and status; empty/zero for automation |
| `details` | JSON, 8 KiB | Allowlisted metadata; oversized details become a truncation marker |
| `error_code` | text | Sanitized stable error category, not an exception or response body |
| `created`, `updated` | timestamps | UTC event creation and update |

Unique indexes: `sequence`, and `(namespace, source, operation_key)`. Lookup
indexes: `(namespace, sequence)` and `(namespace, action, sequence)`. A private
`_angelcloud_activity_sequence` table holds the durable counter; it has no public
records API. Retention prunes records older than 90 days in bounded daily batches.
Pending external writes from a previous backend process become unknown on startup.
See [Namespace activity](namespace-activity.md) for coverage and event semantics.
