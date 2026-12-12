# Namespaces

Every resource in angelbase belongs to a **namespace**. No resource ever references a user as its owner, including resources a user creates for themselves. Users get access through namespace membership or an operator-managed `superadmin` flag.

This keeps ownership in one place: moving a service between people or teams is a namespace change, removing a person never orphans resources, and quotas, billing, logs and metrics all scope the same way.

## Kinds of namespace

| Kind | Created by | Members | Purpose |
|---|---|---|---|
| `personal` | The backend, automatically, when a user signs up | Exactly one: that user, as `owner` | The user's own resources |
| `shared` | Any user, unless operators turn that off; operators always can | Any number, with roles | Teams, projects, organizations |
| `system` | An operator, in PocketBase at `/_/` | Platform operators | Resources the platform runs for itself |

Nothing creates a system namespace on its own. An operator sets `kind` to `system` on a namespace that holds platform services, such as something the platform itself depends on. It is not a user's personal namespace, and the reserved slug `system` is only a name nobody else can take. A system namespace is not billed, has no resource limits, and its paid cells are not stopped when the balance is below zero. The `charge_credits` switch does not charge it either.

A personal namespace is internal to its user:

- It is created in the same transaction as the user, so a user always has one.
- Other members cannot be added, and it cannot be renamed to look like a shared namespace or deleted while the user exists.
- When the user is deleted, its resources must first be moved to another namespace or deleted. The backend refuses to delete a user whose personal namespace still holds resources.
- Sharing personal resources means moving them to a shared namespace, not adding people to the personal one.

## Naming

- Namespace slugs are unique DNS labels of at most 24 characters, with no `--`: `^[a-z0-9]+(-[a-z0-9]+)*$`. User handles have the same rules, because a personal namespace's slug is its user's handle.
- Handles and shared namespace slugs share one name space, so a team cannot take a slug that looks like someone's personal namespace, and vice versa.
- A handle can't change after sign-up, because it is the personal namespace's slug. Reserved slugs: `system`, `admin`, `api`, `app`, `www`, `root`. A handle or slug may start with `angel`.
- Service names are unique within a namespace. A web service's hostname is `<name>.<namespace slug>.<services domain>` (see [architecture.md](architecture.md#domains)). The namespace owns the service. The name itself is not prefixed. The old `<name>--<slug>` host is not served.

## Pictures

A personal namespace shows its user's profile picture. Changing the picture on the account page updates it. A shared namespace has its own picture, which an owner or admin sets on Settings. A system namespace has no picture. With no picture, the console shows an initial.

## Roles

| Role | Can |
|---|---|
| `owner` | Everything, including deleting the namespace and managing owners |
| `admin` | Manage members (except owners), domains, routes and service ports |
| `developer` | Create, deploy and scale services, set their environment variables (including secrets), read logs and metrics |
| `viewer` | Read services, deployments, logs and metrics. No secret values. |

A shared namespace must always have at least one owner. Platform operators can manage any namespace's members, owners included, but never leave a namespace without an owner.

Operators can set `superadmin` on a user in PocketBase at `/_/`. It defaults to false and users cannot change it, including during sign-up. A superadmin can list and manage every namespace (personal, shared and system), including resources and shared namespace owners, without a membership. The console shows the same controls as for an owner. Revoking the flag removes that access on subsequent API requests; any actual memberships still apply. This grants namespace access, not PocketBase superuser access: operator-only account grants, platform configuration, namespace limits and balances remain operator-managed. Personal namespace restrictions, the final-owner requirement, deletion safeguards, resource limits and billing still apply. Superadmins can create shared namespaces even when ordinary user creation is off.

Roles apply to approved users only. A new account is approved when its email is confirmed. Until then, and after an operator sets `approved` false in PocketBase at `/_/`, the user can read whatever their roles allow but can't create, change or delete anything or deploy, in any namespace, their personal one included. Leave `verified` true when disabling an account. Clearing it lets the next confirmation turn access back on.

## Deleting shared namespaces

An owner (or a platform operator) deletes a shared namespace from its Settings page, confirming by typing its slug. Its services and volumes have to be deleted first, each with its own confirmation, because a volume's data can't be recovered; the backend refuses with "Delete this namespace's services first" or "…volumes first", and while a deleted volume's data is still being destroyed, "…still being deleted. Try again in a minute." Its networks hold nothing, so they're deleted with it, in the same transaction, as are its memberships. A personal namespace can't be deleted this way; it goes when its user does.

## Creating shared namespaces

`platform_config` `namespaces.user_creation` (scope `global`, `true` or `false`) is an on/off switch for users creating shared namespaces. Unset means on. When it's off, the API refuses a user's create with 403 and the console hides "Create namespace". Operators still create shared namespaces in PocketBase at `/_/`.

A single user can be allowed while that switch is off. Operators set `namespace_creator` on the user in PocketBase at `/_/`. The user cannot set it. The account still has to be approved. `GET /api/platform/info` then reports `namespace_creation` true for that user, and the console shows "Create namespace" to them.

An operator who creates a namespace doesn't become a member. They add its owners as `namespace_members` with role `owner`. Personal namespaces are unaffected: every user still gets one.

## Limits

A namespace's limits cap what it can be allocated, never what it actually uses at a given moment:

| Limit | Counts |
|---|---|
| `cpu` | Tier CPU × cells, over services whose `desired_state` is `running` |
| `memory_mb` | Tier memory × cells, over the same services. Scratch (`tmpfs_mb`) is not included |
| `storage_mb` | The sizes of its volumes (not deleted ones). Volumes are thin, so this is how much may be written, not how much has been |
| `networks` | How many private networks the namespace has |
| `pages` | How many pages the namespace has; the platform default is `namespaces.limit_pages` |
| `limit_repo_mb` | The ZFS quota of `repos/<namespace>`, in MB. `used.repo_mb` is the measured `zfs used` of those datasets, summed across runners that are not dead and rounded up to the next MB |
| `limit_build_seconds` | The longest one build may run, in seconds. The runner stops a build that takes longer and fails the release. `0` allows no builds |
| `limit_build_mb` | The ZFS quota of a build's writable clone, in MB. It covers what a build writes outside `/srv` and the build cache, such as `/tmp` and `$HOME`. `0` allows no builds |

Stopped services and builds don't count. A private network counts as soon as it exists. The two build limits are not checked when a service is saved. The runner applies them to each build, and a namespace whose resolved limit is `0` fails every build at once with "Builds aren't allowed in this namespace."

- **Where they come from:** operators set one default for every namespace, personal and shared alike, in `platform_config` (scope `global`), one key per limit with a plain number as its value: `namespaces.limit_cpu` (vCPU, for example `2`), `namespaces.limit_memory_mb` (for example `4096`), `namespaces.limit_storage_mb` (for example `10240`), `namespaces.limit_networks` (private networks, for example `1`), `namespaces.limit_pages` (pages, for example `3`), `namespaces.limit_repo_mb` (repository cap in MB, for example `10240`), `namespaces.limit_build_seconds` (build time, for example `300`) and `namespaces.limit_build_mb` (build disk in MB, for example `1024`). A key that isn't set is no default limit. The migration that adds the two build keys sets them to `300` and `1024` unless they already exist. `0` is a limit of none. Anything that isn't a number of 0 or more (or a whole number, for memory, storage, networks, pages, the repository cap and the build limits) is refused. A namespace's own fields `limit_cpu`, `limit_memory_mb`, `limit_storage_mb`, `limit_networks`, `limit_pages`, `limit_repo_mb`, `limit_build_seconds` and `limit_build_mb` override the default one by one. `0` uses the default, `-1` allows none, and anything above `0` is that namespace's limit. A limit set in neither place is no limit. System namespaces have none.
- **Who sets them:** operators only, in PocketBase at `/_/`. The backend ignores the limit fields in a user's create or update, so members can read their limits but not change them.
- **When they're checked:** only on a change that adds to the namespace's allocation: creating a service, adding cells, a bigger tier, starting a stopped service, creating a volume, growing one, creating a private network, or creating a page. The change is refused when the namespace's total would go over a limit. Anything that doesn't add (an unchanged save, a release switch, scaling down, an env change, deleting a network) always goes through, so lowering a limit never breaks what's already running. The namespace just can't grow until it's back under.
- **Seeing them:** `GET /api/namespaces/{id}/usage` returns `{"limits": {...}, "used": {"cpu", "memory_mb", "storage_mb", "networks", "pages", "credits_per_hour", "repo_mb"}}` to the namespace's members. `credits_per_hour` is what an hour costs at the current rate, so the console can show the spend and how long the balance lasts. That is the running cells at their tiers' prices, plus storage: the volume bytes used and the repository bytes added together and rounded up to the next MB, times `storage.disk_per_mb_hour` and `storage.s3_per_mb_hour`. The hourly charge itself uses the measured hour, not this number.

## Data model

```
users ──< namespace_members >── namespaces ──< services ──< releases
                                     │           ├──< cells
                                     │           └──< env_vars
                                     ├──< volumes
                                     ├──< networks
                                     └──< domains
```

| Collection | Fields |
|---|---|
| `namespaces` | `slug`, `avatar`, `kind` (`personal` / `shared` / `system`), `personal_for` (unique relation to `users`, set only for personal), `limit_cpu`, `limit_memory_mb`, `limit_storage_mb`, `limit_networks`, `limit_pages`, `limit_repo_mb`, `limit_build_seconds`, `limit_build_mb` (see [Limits](#limits)), plus denormalized `readers`, `writers`, `admins` (multi-relations to `users`) |
| `namespace_members` | `namespace`, `user`, `role`; unique on (`namespace`, `user`) |
| every resource | required `namespace` relation; no relation to `users` |

### API rules

`namespace_members` is the source of truth for membership. The `users.superadmin` flag grants access independently and is never copied into membership or denormalized role fields. A hook keeps the denormalized `readers`, `writers` and `admins` fields on `namespaces` in sync whenever a membership changes. Each membership predicate also accepts an authenticated user whose `superadmin` flag is true. Other rule constraints still apply, and locked collections stay locked. The membership predicates are:

```
services list/view:            namespace.readers.id ?= @request.auth.id
services create/update/delete: namespace.writers.id ?= @request.auth.id
env_vars read:                 GET /api/services/{id}/env, namespace readers (secret values never)
domains  create/delete:        namespace.admins  ?= @request.auth.id
```

In PocketBase (v0.40), a multi-relation field must be matched through its `.id` (`readers.id ?= @request.auth.id`); `readers ?= @request.auth.id` silently matches nothing.

Why denormalize: checking membership and role through two separate `@collection.namespace_members` conditions can match two different membership rows (one for the namespace, another for the user), which would leak access. A single field per role on the namespace avoids that.

## How namespaces flow through the platform

- **Limits:** total CPU and memory of running services, total volume size, pages and networks, as above. Later: allowed tiers (all public tiers by default, plus non-public tiers granted to the namespace). Custom domains are available on web services and pages, capped at 100 per namespace across both. See [architecture.md](architecture.md#runner-pools-and-tiers).
- **Networking:** pf denies all traffic between jails on the platform network, including jails in the same namespace. A namespace can create its own networks (overlapping other namespaces' ranges is fine), and only services in the same network can talk. See [networks.md](networks.md).
- **Egress IP:** a namespace can optionally get a static outbound public IP.
- **Logs:** each namespace has a `logs_account_id`. The runner writes that namespace's lines with VictoriaLogs `AccountID` set to it and `ProjectID` 0, and still records `namespace_id` as a plain field. The namespace's Grafana datasource sends the same headers. kproxy writes all edge access records to one `kproxy-access.log`; matched requests carry the namespace's `logs_account_id` together with `namespace_id`, `service_id` and `service_name`. Those lines are labeled `source` `http`. Cell lines are labeled `source` `app`. Console, unknown-host and other edge-level records use `logs_account_id: "0"` without service identity. VictoriaLogs tenant 0 is not read and only holds logs from before tenants.
- **Metrics:** every series carries `namespace_id`; the backend's metrics proxy forces it with `extra_label`.
- **Billing:** usage is attributed to namespaces, never to users. Each tier has `credits_per_hour`, the price of one cell for an hour. Every five minutes the backend charges the namespaces whose fixed minute is now (0, 5, 10, and so on through 55, chosen once). It asks VictoriaMetrics for the average `angelcloud_service_cells` over the past hour, only for those namespaces, and subtracts `cells × credits_per_hour`. The same hour is not charged twice. A tier priced `0`, a system namespace, and a tick with no `monitoring.datasource_url` are skipped. A tick the backend misses is not made up. An operator can set `charge_credits` to run that namespace's charge immediately. The save stores the switch as false. A monthly allowance renews each UTC month when configured, and charges spend it before the non-expiring balance. Creating a service, or raising its tier or cell count, requires the balance to cover one hour of every service that would then be running. A change that lowers that service's hourly price is always allowed. When the balance goes below zero, paid cells stop and the saved cell count stays. A balance of exactly zero keeps running. S3 and the console file manager block uploads and downloads while the balance is below zero. System namespaces are exempt. A gift card adds credit to the user's personal namespace. See [credits.md](credits.md).
- **Moving resources:** a service can't change namespace. To move one, create it again in the other namespace and delete the old service.

## Console and CLI

- The console shows a current namespace in the sidebar. The profile page shows Back and Profile instead. The user's personal namespace is the default.
- URLs include the namespace: `/app/ns/<slug>/services/<service>`.
- A shared namespace's Members page lists each member by name and handle, adds existing accounts by exact handle, changes roles and removes members. Email is not shown. Owners can grant and revoke ownership. Admins can manage admins, developers and viewers but cannot change owners. The final owner cannot be demoted or removed. A personal namespace has no Members page, because it always has exactly one member.
- The CLI takes `--namespace` / `-n`, falling back to the namespace set with `angel ns use <slug>`, then the personal namespace.
