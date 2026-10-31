# Namespaces

Every resource in angelcloud belongs to a **namespace**. No resource ever references a user as its owner, including resources a user creates for themselves. Users get access to resources only through namespace membership.

This keeps ownership in one place: moving a service between people or teams is a namespace change, removing a person never orphans resources, and quotas, billing, logs and metrics all scope the same way.

## Kinds of namespace

| Kind | Created by | Members | Purpose |
|---|---|---|---|
| `personal` | The backend, automatically, when a user signs up | Exactly one: that user, as `owner` | The user's own resources |
| `shared` | Any user | Any number, with roles | Teams, projects, organizations |
| `system` | The platform | Platform operators | Resources the platform runs for itself |

A personal namespace is internal to its user:

- It is created in the same transaction as the user, so a user always has one.
- Other members cannot be added, and it cannot be renamed to look like a shared namespace or deleted while the user exists.
- When the user is deleted, its resources must first be moved to another namespace or deleted. The backend refuses to delete a user whose personal namespace still holds resources.
- Sharing personal resources means moving them to a shared namespace, not adding people to the personal one.

## Naming

- Namespace slugs are unique and valid DNS labels: `^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`.
- A personal namespace's slug is the user's handle. Handles and shared namespace slugs share one name space, so a team cannot take a slug that looks like someone's personal namespace, and vice versa.
- Reserved slugs: `system`, `admin`, `api`, `app`, `www`, `root`, plus anything starting with `angel`.
- Service names are unique across the whole platform (they are a web service's subdomain, see [architecture.md](architecture.md#domains)). The namespace owns the service; it does not prefix the name.

## Roles

| Role | Can |
|---|---|
| `owner` | Everything, including deleting the namespace and managing owners |
| `admin` | Manage members (except owners), domains, quotas |
| `developer` | Create, deploy and scale services, set their environment variables (including secrets), read logs and metrics |
| `viewer` | Read services, deployments, logs and metrics. No secret values. |

A shared namespace must always have at least one owner.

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
| `namespaces` | `slug`, `display_name`, `kind` (`personal` / `shared` / `system`), `personal_for` (unique relation to `users`, set only for personal), `quota` (JSON), plus denormalized `readers`, `writers`, `admins` (multi-relations to `users`) |
| `namespace_members` | `namespace`, `user`, `role`; unique on (`namespace`, `user`) |
| every resource | required `namespace` relation; no relation to `users` |

### API rules

`namespace_members` is the source of truth. A hook keeps the denormalized `readers`, `writers` and `admins` fields on `namespaces` in sync whenever a membership changes. Rules then stay simple and correct:

```
services list/view:            namespace.readers.id ?= @request.auth.id
services create/update/delete: namespace.writers.id ?= @request.auth.id
env_vars list/view:            namespace.readers.id ?= @request.auth.id   (secret values never)
domains  create/delete:        namespace.admins  ?= @request.auth.id
```

In PocketBase (v0.40), a multi-relation field must be matched through its `.id` (`readers.id ?= @request.auth.id`); `readers ?= @request.auth.id` silently matches nothing.

Why denormalize: checking membership and role through two separate `@collection.namespace_members` conditions can match two different membership rows (one for the namespace, another for the user), which would leak access. A single field per role on the namespace avoids that.

## How namespaces flow through the platform

- **Scheduling and quotas:** quotas are set per namespace and checked by the scheduler: total CPU and memory across its services' cells, allowed tiers (all public tiers by default, plus any non-public tiers granted to the namespace), volumes and custom domains. See [architecture.md](architecture.md#runner-pools-and-tiers).
- **Networking:** pf denies all traffic between jails on the platform network, including jails in the same namespace. A namespace can create its own networks (overlapping other namespaces' ranges is fine), and only services in the same network can talk. See [networks.md](networks.md).
- **Egress IP:** a namespace can optionally get a static outbound public IP.
- **Logs:** `namespace_id` is a tag field in every Quickwit index, and the backend's log proxy filters by it.
- **Metrics:** every series carries `namespace_id`; the backend's metrics proxy forces it with `extra_label`.
- **Billing:** usage is attributed to namespaces, never to users.
- **Moving resources:** a service moves by changing its `namespace`. Its cells, environment variables and domains follow. Requires `admin` in both namespaces.

## Console and CLI

- The console always shows a current namespace, selected in the top bar. The user's personal namespace is the default.
- URLs include the namespace: `/app/ns/<slug>/services/<service>`.
- The CLI takes `--namespace` / `-n`, falling back to the namespace set with `angel ns use <slug>`, then the personal namespace.
