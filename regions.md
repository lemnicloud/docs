# Regions

A **region** is where a service runs: a place, such as Singapore, with its own runner pools, edges, networks, and its own services and S3 domains. Users choose a region when they create a service, a volume or a network; operators define regions and put every pool and edge in one.

## Model

```
region 1 ── * runner_pools 1 ── * tier_groups 1 ── * tiers
       1 ── * edges
       1 ── * networks
```

- **Regions are operator-defined,** like pools and tiers. angelbase ships with none; an operator creates them in PocketBase at `/_/`.
- **Every pool is in exactly one region** (`runner_pools.region`, required). A region can have many pools, for example an amd64 pool and an arm64 pool in the same place.
- **Every edge is in exactly one region** (`edges.region`, required). It serves only that region's traffic. See [Edges](#edges).
- **A service's region is its tier's,** through the tier's group and that group's pool: tier → tier group → pool → region. Services have no region field of their own, so a service can never disagree with its tier.
- **A volume's region is its pool's,** and a runner's is its pool's. Volumes already belong to one pool and never move, so they stay in their region.
- **A network belongs to one region** (`networks.region`), fixed once created. Only services in that region can join it. Private networks are VXLAN between runners; keeping them inside a region keeps that traffic local and its latency predictable.

## Collection

### `regions`

| Field | Type | Notes |
|---|---|---|
| `name` | text, unique, required | DNS label, for example `sgp1`. What the CLI and API take. Fixed once created |
| `display_name` | text, required | Shown to users, for example `Singapore` |
| `country` | text, required | ISO 3166-1 alpha-2 code, uppercase, for example `SG`. The console and landing page show it as a flag next to the name |
| `services_domain` | text, unique, required | Lowercase hostname, for example `apps.example.com`. Web services in the region are served under it |
| `s3_domain` | text, unique | Lowercase hostname, for example `s3.example.com`. The region's S3 endpoint parent. Empty: no S3 in the region |
| `pages_domain` | text, unique | Lowercase hostname, for example `pages.example.com`. Page hosts are `<page>.<namespace slug>.<pages_domain>`. Empty: no Pages in the region |
| `sort_order` | number | Order in selectors, in `GET /api/platform/models`, and on the landing page |
| `enabled` | bool | Disabled regions are hidden from users and can't be chosen for new services, volumes or networks. What already runs there keeps running |

Only PocketBase superusers create or change regions; the collection has no user rules, and API keys can't read it directly. Users read regions through `GET /api/platform/regions`. A region can't be deleted while a pool, edge or network refers to it.

A domain belongs to one region, and no region domain may equal or sit inside another at a label boundary: `a.example` and `pages.a.example` conflict, `a.example` and `ba.example` don't. That covers a region's own services, S3 and pages domains and every other region's (a hook checks on save, since unique indexes only cover one field each). kproxy picks a handler by domain suffix, so nested domains would send hosts to the wrong one.

### Changed fields

| Collection | Field | Notes |
|---|---|---|
| `runner_pools` | `region` → regions, required, indexed | The pool's region. Pools that existed before regions have none until an operator sets it; their tiers aren't offered to users until then |
| `edges` | `region` → regions, required, indexed | The edge's region. An edge that existed before regions gets no snapshot until an operator sets it ("the edge has no region") |
| `networks` | `region` → regions, required, indexed | Must be an enabled region on create, fixed afterwards. A network created before regions takes the region of the first service saved in it |
| `tiers`, `tier_groups` | `name` | Unique per region, not platform-wide. The unique indexes became plain indexes, and a hook checks names within the region, so each region can have its own `x1` |
| `platform_config` | `services.domain`, `storage.domain` | Removed. The migration deletes both global keys; each region's `services_domain` and `s3_domain` replace them |

Records carry their region's name for display: services and networks have `region_name`; volumes have `region`, `region_name` and the region's `s3_domain`. These are computed on read, not stored.

## Domains

Each region has its own domains:

- **Services:** `<service>.<namespace slug>.<services_domain of the service's region>`. Each region needs a wildcard DNS record per namespace, `*.<namespace slug>.<services_domain>`, pointing at that region's edge.
- **S3:** `https://<namespace slug>.<s3_domain>`, with virtual-host buckets at `<bucket>.<namespace slug>.<s3_domain>`. Each region with S3 needs DNS for those names pointing at its edge. See [s3.md](s3.md).
- **Pages:** `<page>.<namespace slug>.<pages_domain>`, one wildcard DNS record and one wildcard certificate per namespace. See [pages.md](pages.md).

A service's URL changes when its tier moves it to another region, or when its region's `services_domain` changes. The service's URL, its favicon fetch, its probe and its custom domains' CNAME target all follow its region. Custom domains verified by CNAME go back to pending in both cases; see [custom-domains.md](custom-domains.md).

Reserved hosts no user may claim as a custom domain or cover with an uploaded certificate are every region's services and S3 domains, the console host and the monitoring host.

The landing page and console fill their sample host (`my-app.angel.<domain>`) and the landing demo's address from the services domain of the first enabled region, by `sort_order`, then name.

## Rules

- **Tiers are offered by region.** `GET /api/platform/models` lists only groups whose pool is in an enabled region, and each group carries its region. A group whose pool has no region, or whose region is disabled, isn't offered, and its pool can't take new volumes.
- **A service needs an enabled region.** Creating a service, or changing its tier, fails with "This tier's region isn't available." when the tier's region is missing or disabled. A running service in a region later disabled keeps running and can still be saved without a tier change.
- **A service's network must be in the service's region.** Saving a service with a network in another region fails with a message naming both regions ("Network backend is in Singapore, and this service runs in Frankfurt. Pick a network in the service's region."). Changing a service's tier to one in another region fails the same way while it's in a network.
- **A network's region is fixed.** Changing it fails; create a new network instead.
- **A standalone volume is created in a region.** Users pick a region, and the volume goes on a pool in it; with a service, the volume takes the service's pool, as before.
- **Snapshots restore and branches copy within their pool,** so they stay in their region.

## Edges

An edge serves exactly one region. Its snapshot (`renderKproxySnapshot`) holds only:

- the region's web services, their cells, custom domains and service routes, under the region's `services_domain`;
- the S3 buckets on volumes in the region, under the region's `s3_domain` (`appendStorageRoutes`);
- the region's pages and their serving policy, under the region's `pages_domain` (`appendPageSites`).

Its certificate needs (`certificateNeeds`) are only its region's:

| Certificate | Issued when | Names |
|---|---|---|
| Services | The namespace has a `web` service in the region | `*.<slug>.<services_domain>` |
| S3 | The namespace has a direct S3 volume in the region | `<slug>.<s3_domain>` and `*.<slug>.<s3_domain>` |
| Custom domain | An active domain of a service in the region without an uploaded certificate | The hostname |

An edge with no region gets no snapshot and no certificates.

On the runner side, a runner's S3 storage policy uses its region's S3 domain, lists only the buckets in its region, and trusts only its region's edges. `ListStorageBuckets` lists only buckets in the calling edge's region.

Changes to `regions` (`services_domain`, `s3_domain`), `runner_pools.region`, `tiers.group` and `tier_groups.pool` wake the edges, since any of them can move a service between regions. Changes to `regions.s3_domain`, `runner_pools.region`, `edges.region` and `runners.pool` bump runners' storage policy.

## Probes

The backend reaches services through the edge, as a visitor would. Four probes used to dial `127.0.0.1:443`:

- the service probe (`service check`, `GET /api/services/{id}/probe`);
- the favicon fetch;
- a custom domain's HTTPS readiness check;
- an uploaded certificate's readiness check.

They now dial the edge of the service's region at `<edges.private_address>:443`, the first edge by name in that region with a private address. When no edge in the region has one, they fall back to `127.0.0.1:443`, the edge on the backend's own host.

## On-demand

On-demand sleep and wake need exactly one edge in the service's region, which owns the idle timer (it was exactly one edge platform-wide). The sleep path counts the region's authenticated edges, and `ondemand_available` in `GET /api/platform/regions` is true for a region when its single edge reports `ondemand_wake`. See [on-demand-cells.md](on-demand-cells.md).

Traffic capability availability (`crowdsec_ip`, `appsec`, `anubis`, `ondemand_wake`) is computed per region for a service: every authenticated edge in its region must report the capability. For default traffic profiles (`edge_configs.default_enabled`), which apply to new services in any region, it's computed over every edge on the platform. See [service-traffic.md](service-traffic.md).

## API

- `GET /api/platform/regions` returns `{"items": [{id, name, display_name, country, services_domain, s3_domain, ondemand_available}]}`: the enabled regions with tiers on offer, by `sort_order`, then name. `s3_domain` is left out when empty.
- `GET /api/platform/models`: each model (tier group) has `region: {id, name, display_name, country, services_domain}`, and models are sorted by region order, then the groups' own order.
- `GET /api/platform/runtimes`: each runtime's models include `region`, the region's name.
- `GET /api/platform/info` no longer returns `services_domain`, `storage_domain` or `ondemand_available`; each is per region in `GET /api/platform/regions`.
- Service records gain `region_name`; network records `region_name`; volume records `region`, `region_name` and `s3_domain`.
- Network create takes `region` (an ID), also through API keys.
- Creating an S3 key is refused with "S3 isn't set up on this platform." only when no region has an S3 domain.

## CLI and MCP

- `region list` shows `name`, `display_name`, `country`, `services_domain`, `s3_domain` and `ondemand_available`.
- `service create --region` and `service update --region` pick the tier in that region. `--region` is needed only when several regions have a tier of that name; otherwise the CLI fails with "several regions have tier "x1": …. Pass --region". On update, a new tier stays in the service's current region unless `--region` is given, and `--region` alone moves the service to the tier of the same name there.
- `service branch --region` picks the region of `--tier`, defaulting to the parent's region.
- `tier list --region` shows one region's tiers. Every row has a `region` column.
- `network create --region` defaults to the only region when there's one, and is required with several.
- `volume create --region` is for a volume without `--service`. It defaults to the only region and uses the pool of the region's first tier group. With `--service`, `--region` is refused: the volume is in the service's region.
- `service list`, `network list` and `volume list` show `region_name`.

The `service-create` skill picks the first region, or the one nearest the user's visitors, and names the region to technical users before creating, since a service with a volume can't move to another region.

## Console

- **New service:** the region is chosen first, as **Region** cards under the name in **Service identity**. It shows the regions with tier groups on offer, and none is disabled. With one region it's a single selected card. The runtime and application lists follow the chosen region (runtimes are built per region, so they come from its tier groups), as do the tier groups, the service's address preview, On-demand availability and the network picker: only networks in that region are offered.
- **Volumes and networks:** the create dialogs pick a region. A volume created for a service is in the service's region.
- **Service, page, volume and network pages** show the region, as a flag and its display name.
- **Secrets:** S3 shows one endpoint per region that has an S3 domain. With several, a new key's `.env` lines leave out `AWS_ENDPOINT_URL` and list each region's endpoint instead.
- **Volume S3 tab:** the connection row for the SigV4 region (`auto`) is labelled **S3 region**, so it isn't confused with the volume's region. The tab shows only when the volume's region has an S3 domain.

## Landing page

When more than one region has tiers on offer, the pricing table gets a region switch (flag and display name) above it. It shows the first region's tier groups at first; the others' rows are rendered hidden and the switch shows them. With one region there's no switch.

## Limits

These are current limits, not part of the design.

- **A region is one host for now.** A region's edge must run on the same host as its runner: edge-to-cell traffic across hosts needs WireGuard, which isn't built. So each region is one host running an edge (kproxy, with kproxy-logs-ingest) and a runner.
- **Remote regions connect over the network.** The backend runs in one place. A remote region's runner, kproxy and kproxy-logs-ingest reach it with their own backend address settings: the runner's `backend_url` and `grpc_target` (with `grpc_plaintext: false` for TLS), kproxy's `KPROXY_BACKEND` (`https://…` for TLS), and kproxy-logs-ingest's `activity.backend_url`, the backend's HTTP API. The backend serves gRPC on `--grpcListen`, with TLS from `--grpcCert` and `--grpcKey`. See [install.md](install.md#remote-regions).
- **One DNS token.** DNS-01 issuance uses one global Cloudflare token, `edge.cloudflare_api_token`. It must be able to edit DNS in every region's services and S3 zones.
- **DNS per region.** Each region needs `*.<namespace slug>.<services_domain>` records for its namespaces, and its S3 names, pointing at its edge.
- **No moving volumes between regions.** A service with a volume can't change to a tier in another region, because a volume can't leave its pool.

## Rollout

1. Deploy the backend. The migration creates `regions`, adds `region` to `runner_pools`, `edges` and `networks`, makes tier and tier group names unique per region, and deletes the global `services.domain` and `storage.domain` keys.
2. Right away, create a region whose `services_domain` and `s3_domain` are the old values, and set it on every pool and edge. Until an edge has a region it gets no new snapshot (a running kproxy keeps serving its last one), and until a pool has one its tiers aren't offered for new services, and its services have no URL and can't be saved.
3. Existing networks take their region from their services as they're saved.
4. Add more regions later: a pool, an edge and a runner on a new host, DNS for the region's domains, and the backend's gRPC listener reachable from that host over TLS.

A typical first region is `sgp1` (Singapore, `SG`) with the domains the platform already used, so existing URLs do not change.
