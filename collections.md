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
| `verified` | bool | PocketBase built-in. PocketBase's email and sign-in flows can set it, so it grants nothing here |
| `approved` | bool | Only approved users create or change anything. Operators set it in PocketBase at `/_/`. Users can read it and can't set it |
| `name` | text, required | Full name, at most 255 characters. Accounts that had none were set to their handle |
| `avatar` | file | Profile picture. JPEG, PNG, SVG, GIF or WebP, up to 5 MB. One file |
| `handle` | text, unique | DNS label of at most 24 characters, with no `--`; also the slug of the user's personal namespace |
| `namespace_creator` | bool, hidden | Operator grant. While `namespaces.user_creation` is off, this user may still create shared namespaces. Users cannot set it. See [namespaces.md](namespaces.md#creating-shared-namespaces) |

Hooks: on create, creates the user's personal namespace and owner membership in the same transaction. Deleting a user is refused while their personal namespace holds resources.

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
| `last_heartbeat` | date | |
| `applied_revision` | number | The config revision the runner last applied, from its heartbeat |
| `repo_usage` | json | Per namespace id: `{"used": <bytes>, "services": {"<service id>": <bytes>}}`. `used` is `repos/<namespace>` plus a checkout still at the old `repos/<service>` path. Each service figure is `repos/<namespace>/<service>`, including its git store and release trees. A plain number is an older report of the namespace total only. Sent with the heartbeat. Ignored by the config revision |
| `wg_public_key`, `wg_endpoint`, `node_address` | text | Later, with WireGuard |

### `edges` · v0

Caddy servers the admin installed and registered. Not an auth collection: nothing runs on the edge host to log in; the backend connects out to Caddy.

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | |
| `admin_url` | url | Caddy's remote admin endpoint, on a private address |
| `admin_block` | json | The edge's own `admin` config, re-sent in every load so remote admin stays on |
| `applied_revision` | number | Last config revision Caddy accepted |
| `last_contact`, `last_error` | date / text | |
| `private_address` | text | |
| `tls_certificate`, `tls_key` | text | Paths on the edge host. When both are set, Caddy serves angelcloud's hostnames with these files instead of on-demand certificates |
| `tls_dns_provider` | json | A Caddy DNS provider config (for example `{"name": "cloudflare", "api_token": "{env.CLOUDFLARE_API_TOKEN}"}`): one wildcard certificate per namespace that has a web service, `*.<slug>.<services domain>`, through the DNS challenge. Secret-looking values must be `{env.…}` placeholders |
| `acme_email` | email | Contact for the ACME account |
| `trusted_proxies` | json | CIDRs of a proxy in front of the edge (for example Cloudflare's ranges) |
| `client_ip_header` | text | The header those proxies put the client's address in, for example `CF-Connecting-IP` |
| `console_upstream` | text | `host:port` of the backend as the edge reaches it; the edge routes `console.host` there |
| `caddy_apps` | json | Extra Caddy apps, merged into `apps` on every load. `http` and `tls` are refused. CrowdSec is `{"crowdsec":{"api_url":"http://127.0.0.1:8080","api_key":"...","appsec_url":"http://127.0.0.1:7422","enable_caddy_error":true}}` |
| `wg_public_key`, `wg_endpoint`, `node_address` | text | Later, with WireGuard |

### `edge_configs`

Extra Caddy handlers an operator can put on a web service's public route. Signed-in users can list and view them. Only an operator can create, update, or delete them, from PocketBase at `/_/`.

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | The label on the HTTP card, when the config is shown. Handlers run in name order |
| `description` | text | Up to 280 characters. Shown under the name on the HTTP card |
| `icon` | text | Optional [Lucide](https://lucide.dev/icons) icon name, like `shield-check`. Lowercase letters, digits and dashes. An unknown name shows no icon |
| `default_enabled` | bool | Starting state only. A new service attaches every config that has this on. A new config with this on is attached to existing services once. Changing it later does not add or remove it |
| `hidden` | bool | Not shown on the HTTP card. The service relation still decides whether the config is merged |
| `config` | json, required | A handler object, a list of handlers, or other fields. A handler is inserted before the proxy. Other fields are merged onto the proxy |

`services.edge_configs` is the multi relation a namespace writer updates. That relation is what Caddy uses.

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

The keys the backend reads, all with scope `global`. Values are JSON: a string, a number or `true`/`false`. A key that isn't set takes the default in the last column.

| Key | Value | What it does | Unset |
|---|---|---|---|
| `services.domain` | string, for example `"apps.example.com"` | Web services are served at `<name>.<namespace slug>.<services.domain>`. The old `<name>--<slug>` host is not served | Required for the edge |
| `console.host` | string, for example `"console.apps.example.com"` | The console's hostname on the edge (with the edge's `console_upstream`) | No console route |
| `storage.domain` | string, for example `"s3.example.com"` | S3 endpoint parent. Clients use `https://<namespace slug>.<storage.domain>`. See [s3.md](s3.md) | Endpoint off |
| `edge.tls_ask_url` | string, for example `"http://127.0.0.1:3000/internal/tls/ask"` | On-demand certificates, gated by this URL, when the edge has neither a DNS provider nor certificate files | No on-demand certificates |
| `edge.tls_issuer` | `"acme"` | Who issues on-demand certificates | Caddy's internal CA |
| `namespaces.user_creation` | `true` or `false` | Whether every user can create shared namespaces. A user with `namespace_creator` can still create one when this is `false`. See [namespaces.md](namespaces.md#creating-shared-namespaces) | `true` |
| `namespaces.limit_cpu` | number of vCPU | Default CPU limit of every namespace; see [namespaces.md](namespaces.md#limits) | No limit |
| `namespaces.limit_memory_mb` | whole number of MB | Default memory limit | No limit |
| `namespaces.limit_storage_mb` | whole number of MB | Default total volume size | No limit |
| `namespaces.limit_networks` | whole number | Default number of private networks a namespace may have | No limit |
| `namespaces.limit_repo_mb` | whole number of MB | Default cap on a namespace's repository datasets (`repos/<namespace>`) | No cap |
| `storage.disk_per_mb_hour` | number, 0 or more | Price of one MB for an hour, in billionths of a dollar, for repositories and volumes with S3 off. Their bytes are added, then rounded up to the next MB. See [credits.md](credits.md#charging) | Free |
| `storage.s3_per_mb_hour` | number, 0 or more | The same, for volumes with S3 on, private or public | Free |
| `monitoring.grafana_url`, `monitoring.grafana_user`, `monitoring.grafana_password`, `monitoring.datasource_url`, `monitoring.dashboard_uid` | strings | Grafana's admin API and what each namespace's org gets. See [monitoring.md](monitoring.md#configuration) | No monitoring |
| `monitoring.public_url` | string, for example `"https://angelmonitor.lemniskett.moe"` | The monitoring host. Shows the console's Logs & monitoring tab | No tab |
| `logs.victorialogs_url` | HTTP(S) base URL, for example `"http://127.0.0.1:9428"` | Runner ingestion and the Grafana VictoriaLogs datasource. Query strings, fragments, credentials and runner scopes are rejected | No service log storage |

The `namespaces.*` values and the VictoriaLogs URL are checked on save. Runners receive every `global` and `runner:<id>` value in their snapshot; the logging URL is the first live global setting consumed by the runner. The exception is `monitoring.*`: runners never get those, and changing one doesn't bump the revision.

### `runner_pools` · v0

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | Never shown to users; they see the pool's tier groups |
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
| `name` | text, unique | DNS label; shown when `display_name` is empty |
| `display_name` | text | Shown to users on the group's card |
| `description` | text | One line under the name |
| `pool` | → runner_pools, required | The pool its tiers run on. Can't change while the group has tiers |
| `sort_order` | number | Order of groups in the console |

### `tiers` · v0

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique | |
| `group` | → tier_groups, required | The tier runs on its group's pool |
| `cpu` | number | CPUs as a decimal |
| `memory_mb` | number | Disk is not part of a tier; see `volumes` |
| `max_processes`, `max_open_files` | number | |
| `disk_read_mbps`, `disk_write_mbps` | number | Disk read and write throttles per cell, in MiB/s. Empty means no limit. Reads count only when they go to disk |
| `net_up_mbps`, `net_down_mbps` | number | Network caps per cell, in Mbit/s, for the internet and the load balancer. Private networks aren't capped. Empty means no limit |
| `public` | bool | Non-public tiers must be granted to a namespace (later) |
| `sort_order` | number | |
| `enabled` | bool | |
| `credits_per_hour` | number | Charged per cell-hour, in billionths of a dollar (`60000000` shows as $0.06, `60000` as $0.00006). `0` is free. Operators only |

Users can read enabled tiers they are allowed to use.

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
| `example_entrypoint_editor` | text | Command copied into the Entrypoint input when Code editor is selected |
| `shell` | text | The program a console shell runs, an absolute path such as `/bin/sh`. Empty means services on this runtime have no shell and the console hides the tab |
| `application` | bool | A ready-to-use application: services on it have no repository and run its `entrypoint` |
| `entrypoint` | text | An application's command; services can't override it |
| `default_port` | number | An application's default port |
| `private` | bool | An application's port is reachable only from the service's network: the service's type is `private` |
| `required_mount_path` | text | An application's volume path under `/srv`, for example `data`. When set, that path is filled in at service creation and can't be changed. Empty means the user chooses. Only an application can set it |
| `min_cpu` | number | Smallest tier CPU (a decimal, as on a tier). Zero means no minimum |
| `min_memory_mb` | number | Smallest tier memory, in MB. Zero means no minimum |
| `base_packages` | json | pkgbase packages from `FreeBSD-base` |
| `packages` | json | Packages from `FreeBSD-ports` |
| `files` | json | Path, contents, mode, and optional owner (UID or user[:group]); see [runtime file ownership](runtime-files.md) |
| `setup_commands` | json | Run in a chroot after packages are installed |
| `envs` | json | Fixed key/value pairs, no templating |
| `required_envs` | json | Variables a service must set before it deploys: `{"POSTGRES_USER": {"default": "postgres", "description": "Database role"}, "POSTGRES_PASSWORD": {"secret": true, "immutable": true, "description": "Used on first start"}}`. `secret` means the value has to be stored as a secret. `immutable` means the value is set when the service is created and cannot be changed afterwards. `description` is optional. `default` is an optional starting value the console fills in when the service is created. The user can change it before the first save. It is visible to users, so it is not a place for a real secret |
| `smoke_tests` | json | Commands that must pass before a version is published |
| `pools` | → runner_pools (many) | Pools to build it for |
| `enabled` | bool | |
| `definition_hash` | text | Computed by a hook over the fields that affect the template |

Users can read enabled runtimes. `display_name`, `description`, `icon`, `sort_order`, `example_entrypoint`, `example_source_filename`, `example_source_code`, `example_build_script`, `example_entrypoint_editor`, `shell`, `required_envs`, `required_mount_path`, `min_cpu` and `min_memory_mb` are not part of the template: changing them never queues a build.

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
| `size_bytes` | number | |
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
| `display_name` | text | |
| `avatar` | file | Picture for a shared namespace. JPEG, PNG, SVG, GIF or WebP, up to 5 MB. Only a shared namespace keeps a new picture. A personal namespace shows its user's picture. A system namespace shows an initial |
| `kind` | select | `personal`, `shared`, `system`. A system namespace is for resources the platform runs for itself. Operators set it. It is not billed and has no resource limits. See [namespaces.md](namespaces.md#kinds-of-namespace) |
| `personal_for` | → users, unique | Set only for personal namespaces |
| `limit_cpu` | number | This namespace's vCPU limit. `0` uses the platform default, `-1` allows none, above `0` is its own limit. Operators only; ignored when users send it. See [namespaces.md](namespaces.md#limits) |
| `limit_memory_mb` | number | The same, for memory in MB |
| `limit_storage_mb` | number | The same, for total volume size in MB |
| `limit_networks` | number | The same, for how many private networks the namespace may have. The platform default is `namespaces.limit_networks` |
| `limit_repo_mb` | number | Cap on this namespace's repository datasets, in MB. `0` uses the platform default `namespaces.limit_repo_mb`, `-1` allows none, above `0` is its own cap. The runner sets it as the ZFS `quota` of `repos/<namespace>`. Operators only |
| `credits` | number | Balance, in billionths of a dollar. The top bar and Settings round to two decimals, so `1200000000` is $1.20. Per hour, per day, and per month keep up to six decimals and drop trailing zeros. `0` is an empty balance. A negative number is debt, not a sentinel. Operators set it. Every five minutes the job subtracts cell-hours, priced by each tier's `credits_per_hour`, plus storage, from the namespaces due that minute. Below zero, paid cells stop until the balance is zero or above. Members can read it and cannot change it |
| `credits_hour` | text, hidden | The UTC hour this namespace was last charged (`2026-11-04T18`). Stops the same hour from being charged twice |
| `credits_minute` | number, hidden | UTC minute when this namespace is charged. One of 0, 5, 10, ..., 55. Chosen once on create and never changed |
| `charge_credits` | bool | Operator switch. Setting it charges this namespace now, ignoring its minute and whether this hour was already charged. The save stores it as false again. Members cannot set it |
| `readers`, `writers`, `admins` | → users (many) | Maintained by a hook from `namespace_members`; used by access rules |
| `grafana_org_id` | number, hidden | The namespace's Grafana org. Set by the backend on the first Monitoring visit. See [monitoring.md](monitoring.md#tenancy) |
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
| `name` | text | DNS label of 3 to 37 characters, unique per namespace. A web service's hostname is `<name>.<namespace slug>.<services domain>` |
| `type` | select | `web` (public HTTPS on its port), `private` (an application's port, reachable only from its network), `worker` (no port) |
| `repo_url` | text | `https://` only, with a host and a repository path, optionally `user:token@`; checked by a hook; required except for application services, which have none |
| `ref` | text | Default `master` |
| `root_dir` | text | Default `/` |
| `runtime` | → runtimes | |
| `entrypoint` | text | Required; runs exactly as given, for example `./bin/server` |
| `build_script` | text | Optional; run after each checkout in a build jail (see architecture.md, Builds) |
| `port` | number | Default `3000` |
| `tier` | → tiers | |
| `network` | → networks | The private network it's in, if any; see [networks.md](networks.md) |
| `edge_configs` | → edge_configs | Handlers on a web service's public route. Writers update it. A new service starts with every config that has `default_enabled` |
| `desired_state` | select | `running`, `stopped`; set by the user. A stopped service runs no cells and takes nothing from its namespace's limits |
| `cell_count` | number | How many cells to run (0–100); default 1 |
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
| `placed_resources` | json | CPU, memory and limits from the tier at creation |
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

A service's environment variables. Readable by the namespace; written only through `PUT /api/services/{id}/env`, which replaces the whole set and makes one release.

| Field | Type | Notes |
|---|---|---|
| `service` | → services | Cascade delete |
| `namespace` | → namespaces | Copied, for access rules |
| `key` | text | `^[A-Za-z_][A-Za-z0-9_]*$`; unique per service; not `PORT`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `PATH` or `ANGEL_*` |
| `value` | text | Empty for secrets |
| `secret` | bool | Write-only: the value can never be read back |
| `immutable` | bool | Set from the runtime's `required_envs` when the variable is first saved. The value cannot be changed afterwards, and the flag is never cleared. The variable can be removed once the runtime no longer requires it |
| `secret_value` | text, hidden | A secret's value; never returned by the API. Encryption at rest comes later. |

### `releases` · v0

A record of one deploy. Git contents live in that release's checkout (`zroot/angelcloud/repos/<namespace>/<service>/<release>`). An editor release keeps its single-file source snapshot so the runner can materialize it and the console can compare the active release with edits. An environment release has no checkout of its own.

| Field | Type | Notes |
|---|---|---|
| `service` | → services | |
| `namespace` | → namespaces | Copied |
| `version` | number | Increases per service |
| `ref` | text | As requested |
| `commit_sha` | text | Resolved at deploy time |
| `runtime_version` | → runtime_versions | Pinned |
| `entrypoint`, `port` | text / number | As they were at deploy time |
| `build_script` | text | The service's build script at deploy time (copied to environment-only releases) |
| `source_filename`, `source_code` | text | Editor source at deploy time. `source_code` is hidden from collection responses and is returned only for the active release by the authorized `GET /api/services/{id}/deployed-source` comparison endpoint |
| `env_version` | number | The set of variables this release runs with |
| `reason` | select | `deploy` (new code) or `env` (same commit, new variables) |
| `status` | select | `queued`, `checking_out`, `building`, `ready`, `failed` |
| `runner` | → runners | The runner that checked it out |
| `error` | text | |
| `checked_out_at` | date | |
| `tree` | text | The release whose checkout dataset cells of this release mount. A deploy release points at itself. An environment release points at the release it was copied from |
| `dataset` | select | `keep` (the runner holds this release's dataset), `drop` (destroy it), `gone` (destroyed), `none` (this release has no dataset of its own). Written by the backend |

### `deployments` · v0

| Field | Type | Notes |
|---|---|---|
| `service` | → services | |
| `namespace` | → namespaces | Copied, for access rules |
| `release` | → releases | Target |
| `from_release` | → releases | Previous, if any |
| `kind` | select | `deploy`, `env_change`, `upgrade`, `tier_change` |
| `status` | select | `pending`, `checking_out`, `rolling_out`, `succeeded`, `failed` |
| `events` | json | Timeline shown in the console |
| `created_by` | → users | |

## Later

### `domains`

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | |
| `service` | → services | |
| `hostname` | text, unique | |
| `verified_target` | text | Service hostname that passed CNAME verification |
| `verified_at` | date | Last successful verification; empty when inactive |
| `last_checked_at` | date | DNS check time and cooldown |
| `dns_failed_since` | date | Start of the 24-hour DNS failure grace period |
| `https_checked_at` | date | Last HTTPS readiness probe |
| `expires_at` | date | Seven-day expiry for never-verified claims; cleared after verification |
| `last_error` | text | User-facing DNS or HTTPS status |
| `status` | select | `pending`, `configuring`, `ready`, `attention` |
| `verification_method` | select | `cname` or `txt` |
| `verification_token` | text | Value expected at `_angelcloud.<hostname>` for TXT verification |
| `certificate_mode` | select | `automatic` or `uploaded` |
| `certificate_pem` | text, hidden | Uploaded PEM chain, leaf first |
| `certificate_key_encrypted` | text, hidden | Private key, AES-256-GCM with the data directory's `domain-certificate.key` |
| `certificate_fingerprint` | text | SHA-256 of the uploaded leaf, pinned by the readiness probe |
| `certificate_issuer`, `certificate_names`, `certificate_expires_at` | text, json, date | Uploaded certificate details shown in the console |
| `redirect_default` | bool | The service hostname redirects (308) here while this domain is verified. At most one per service |

Users read their namespaces' bindings, but all writes use the custom-domain endpoints. See [custom-domains.md](custom-domains.md).

### `domain_targets`

Backend-only hostname reservations. `hostname` is globally unique; `service_id` is plain text, deliberately not a relation, so reservations survive service deletion and prevent stale CNAMEs from authorizing a different service.

### `volumes`

Persistent storage a namespace owns. See [architecture.md](architecture.md#volumes).

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | Fixed once created |
| `name` | text | Letters, digits, hyphens and underscores; unique per namespace. Not a hostname |
| `pool` | → runner_pools | Fixed. Only services whose tier's group is on this pool can attach it |
| `size_mb` | number | The dataset's `refquota` (a cap, not a reservation); can grow, never shrink |
| `service` | → services | The service it's attached to, if any; a service with a volume runs at most one cell |
| `mount_path` | text | Where, relative to `/srv`, for example `uploads`; normalized by a hook |
| `runner` | → runners | Set by the backend when created; the volume never moves |
| `desired_state` | select | `present`, `deleted`; set by the backend (a delete request marks it `deleted`) |
| `status` | select | `pending`, `ready`, `failed`; reported by the runner |
| `used_bytes` | number | Reported by the runner |
| `last_error` | text | Reported by the runner |
| `s3` | bool | Volume is an S3 bucket when true, ready, and not deleted. Default false. Writers set it. See [s3.md](s3.md) |
| `public` | bool | Anonymous HeadObject and GetObject while `s3` is true. Default false. Has no effect while `s3` is false |

Readers can list and view; writers create, attach, detach, resize and delete. `runner`, `desired_state`, `status`, `used_bytes` and `last_error` are written only by the backend and runners. The record is removed once the runner reports the dataset destroyed.

`cells.mounts` records the volumes a cell was created with (`[{volume, path}]`); a service whose attachments differ gets new cells.

### `storage_keys`

A namespace admin's S3 credential. The secret is a hidden field, returned only by the create route, because SigV4 needs the raw secret. There are no collection API rules. Create, list, and revoke go through `/api/namespaces/{id}/storage-keys`.

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | Deleted with the namespace |
| `name` | text | Up to 64 characters, chosen by the admin |
| `access_key_id` | text | `ac` plus 18 random hex characters, unique |
| `secret` | text, hidden | Returned only on create |
| `created_by` | → users | The admin who created it |

One key can read and write every S3-enabled ready volume in that namespace. See [s3.md](s3.md).

### `networks`

A private network in a namespace. See [networks.md](networks.md).

| Field | Type | Notes |
|---|---|---|
| `namespace` | → namespaces | |
| `name` | text | DNS label, unique per namespace, fixed once created; part of `<service>.<network>.internal` |
| `ip_range` | text | CIDR in RFC 1918, prefix `/8` to `/28`, written as its network address; must not overlap the namespace's other networks; fixed once created |
| `vxlan_id` | number, hidden | The VNI, assigned by the backend, unique |

A network can't be deleted while a service is in it. Services join one through `services.network`; cells record theirs:

| Collection | Field | Notes |
|---|---|---|
| `services` | `network` → networks | Optional, same namespace; changing it rolls the cells |
| `cells` | `network` → networks | The network the cell was created in |
| `cells` | `network_address` | Assigned by the backend; unique per network |

## Access rules

| Collections | Read | Write |
|---|---|---|
| Tenant data: `services`, `cells`, `env_vars`, `releases`, `deployments`, `domains`, `volumes`, `networks` | `namespace.readers.id ?= @request.auth.id` | `namespace.writers.id ?= @request.auth.id`; `domains` and members need `namespace.admins` |
| `env_vars` | Readers (secret values never) | Writers, only through `PUT /api/services/{id}/env` |
| `namespaces`, `namespace_members` | Members of the namespace | Admins (owners for owner changes) |
| `tier_groups`, `tiers`, `runtimes` | Any signed-in user (enabled, public tiers; enabled runtimes) | Platform operators |
| `edge_configs` | Any signed-in user | Platform operators. Namespace writers turn one on or off through `services.edge_configs` |
| `platform_config`, `runner_pools`, `pool_join_tokens`, `runtime_versions` | Platform operators | Platform operators; `runtime_versions` by the building runner |
| `storage_keys` | No collection API | Namespace admins through `/api/namespaces/{id}/storage-keys`. The secret is returned only on create |
| Runner-owned fields on `releases`, `cells`, `runtime_versions` | | The assigned runner only (`runner = @request.auth.id`) |

Every user write above also needs an approved account: a hook refuses an unapproved user's create, update or delete on `namespaces`, `namespace_members`, `services`, `networks` and `volumes` with 403, and so do `POST /api/services/{id}/deploy` and `PUT /api/services/{id}/env`. Reads are unaffected, and the backend still creates an unapproved user's personal namespace at sign-up.

Logs and metrics are not stored in PocketBase; they go to VictoriaLogs and VictoriaMetrics.
