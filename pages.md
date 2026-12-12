# Pages

Status: implemented.

A **page** is a public static website backed by a public S3 volume. It has no runtime, no cells, and no deploy: kproxy serves the volume's objects on a page hostname, adding `index.html`, clean URLs, an optional SPA fallback, and a `404.html`. Uploads stay on the existing S3 API, so any S3 client works.

Pages are separate from services and from volumes. A page owns a hostname and a serving policy; a volume owns the files and the S3 endpoint. Connecting the two is the product operation.

This document has two halves. **Design** says what Pages does. **Implementation guide** says, repository by repository, which files to change and how, in the order to do it. Read both before starting; the guide assumes the design.

---

# Design

## Model

```
namespace
  └─ page          hostname + SPA policy + status
       └─ volume   public S3 bucket with the files
```

### `pages` collection

| Field | Meaning |
|---|---|
| `namespace` | Required relation. The page belongs to this namespace. Immutable. |
| `name` | Required DNS label, 3 to 50 characters, unique per namespace. Immutable. Reserved names are the service list (`reservedServiceNames`: `www`, `api`, `admin`, `app`, `status`, `console`), plus `new`, which is the console's creation address (`/ns/<ns>/pages/new`). |
| `region` | Required relation. Chosen at creation and immutable. It fixes the pages domain and limits which volumes can be connected. |
| `volume` | Optional relation. Several pages may share a volume, each serving its own `root` folder (since `1764600000_pages_share_volumes.go`; v1 allowed one page per volume). |
| `spa` | Boolean, default off. When on, an extensionless path that matches no object serves `/index.html` with status 200. |
| `enabled` | Boolean, default on. A disabled page answers 503. |
| `root` | Text, at most 200 characters, default empty. The folder in the volume the page serves, stored with one leading slash and no trailing or doubled ones (`build//site/` becomes `/build/site`, and empty becomes `/`, the top level). `.` and `..` segments, backslashes and control characters are refused. The snapshot sends the folder without slashes (`PageSite.root = 12`, `build/site`), and the edge prefixes every key it looks up, including `index.html`, the SPA fallback and `404.html`, with `<root>/`. Added after v1 (`1764500000_page_root.go`; `1764700000_page_root_slash.go` added the leading slash). |
| `created`, `updated` | PocketBase timestamps. |

A page cannot be renamed or moved; create another page instead. Volume names are already immutable, so the volume's S3 host is stable too.

`volume` can be empty. The page still exists and owns its hostname; it answers a branded 503 until a volume is connected. A volume can be disconnected from one page and connected to another, as long as it passes the same checks.

### Connecting a volume

A volume can be connected when all of these hold. Each failure has its own message (see the guide, step B3).

- Same namespace as the page.
- Its pool is in the page's region (`volumeRegionID(app, vol) == page.region`).
- `desired_state` is not `deleted`.
- `s3` is on and `public` is on.

The volume may also be attached to a service, and several pages may share it; each page serves its own `root` folder. Connecting checks `status = ready` loosely: a `pending` volume may be connected, and the page shows `volume_unavailable` until it is ready.

### Status

`status` and `status_reason` are computed when a page is returned; they are not stored. The first matching row wins.

| Status | Meaning | `available` in the snapshot |
|---|---|---|
| `disabled` | `enabled` is off. | false |
| `needs_direct_s3` | Direct S3 was turned off for the namespace (`storage.direct_namespaces`) after the page was created. The backend then sends no bucket for its volumes. | false |
| `unconfigured` | No volume is connected. | false |
| `volume_unavailable` | The volume is missing, being deleted, not `ready`, or has no runner. | false |
| `volume_wrong_region` | The volume's pool is no longer in the page's region. | false |
| `needs_s3` | The volume's `s3` is off. | false |
| `needs_public` | The volume's `public` is off. | false |
| `namespace_restricted` | The namespace is overdrawn (`namespaceOverdrawn`). | **true** (see below) |
| `ready` | None of the above. | true |

`namespace_restricted` is shown in the console and API only. The page snapshot keeps `available` true; the runner refuses reads from an overdrawn namespace (`s3auth.AllowedWhileRestricted` allows `stat` but not `download`), so kproxy sees a 403 on `GET` and answers 503. A `HEAD` is still answered 200, because the runner allows `stat`; only `download` is refused. It recovers on its own when credits are added.

A non-ready page still has a certificate and a hostname. Kproxy returns a branded 503 for it, not a 404, so a misconfigured page is distinguishable from a missing one. An unknown hostname is 404. The 503 page never says why; the reason is only in the console and API.

### Volume rules

- The only requirement on a page's volume is that it is a public S3 volume in the page's region. It may be attached to a service: a public volume is readable over its S3 address anyway, so a page exposes nothing new. An application can write the files a page serves. (v1 required a standalone volume and had a `volume_in_use` status; both were removed.)
- A connected volume cannot be deleted. Every page serving it must be disconnected first; the refusal names them all.
- Several pages may serve one volume. Each normally sets its own `root`, such as `blog` and `docs`, so they serve different folders; nothing stops two pages from serving the same folder.
- Turning `public` or `s3` off is allowed; the page becomes `needs_public` or `needs_s3` and serves 503. Turning it back on restores the page.
- Deleting a page does not delete or modify its volume. The volume stays public, because that is its own setting. The console warns that the S3 URL remains readable and links to the volume.
- Deleting a namespace deletes its pages. Because a namespace's volumes must be deleted before the namespace, and a connected volume can't be deleted, its pages are already disconnected by then.

## Domains and TLS

Add `regions.pages_domain`, for example `angelpages.example`.

- An empty value disables Pages in that region.
- It must be unique across regions. More strictly: across every region, no `services_domain`, `s3_domain` or `pages_domain` may equal another or be a suffix of another at a label boundary (`a.example` and `pages.a.example` conflict; `a.example` and `ba.example` don't). Kproxy picks a handler by domain suffix, so nested domains would send hosts to the wrong one. This also tightens the existing check, which only refuses equal values.
- `regionDomains()` includes `pages_domain`, so no custom domain can claim a page hostname.
- A page's host is `<page>.<namespace slug>.<pages_domain>`.
- DNS needs one record per namespace, `*.<namespace slug>.<pages_domain>`, pointing at the region's edge, as `install.md` already asks for services. A wildcard matches only one label, so the record and the certificate are both per namespace.
- `certificateNeeds()` adds `*.<slug>.<pages_domain>` for every namespace with at least one page in the edge's region. A wildcard can only be issued through DNS-01, so Pages needs the same DNS provider setup as services (`edge.cloudflare_api_token`). The need disappears with the namespace's last page there, so issuance and retirement follow the existing reconciliation.
- One certificate covers every page hostname in that namespace.
- Plain HTTP on a page host redirects with 308 to HTTPS, except `/.well-known/acme-challenge/`.

### Domain isolation

Every page serves HTML its uploader wrote, and all pages share `pages_domain` as a parent. A page can set a cookie for `.<pages_domain>` that every other namespace's pages receive. Operators should therefore:

- use a registrable domain for Pages that hosts nothing else, and preferably list it on the Public Suffix List;
- never put `pages_domain` under the console's domain, so no page can set or read console cookies.

The install guide states this. The backend cannot check the Public Suffix List, so it is guidance, not validation.

Page-level authentication is out of scope for v1. Custom domains are built and described in [Custom domains](#custom-domains) below.

## Serving

The page host is not the volume's S3 host. The same objects are visible at two addresses with different semantics:

```
S3:      https://<volume>.<namespace slug>.<s3_domain>/...
Website: https://<page>.<namespace slug>.<pages_domain>/
```

The S3 host keeps S3 behavior: `GET /` is a listing, object paths are exact, anonymous reads require the volume to be public, and every object is `application/octet-stream` with `nosniff`, so HTML there downloads rather than renders. The page host is a website: `/` is `index.html`, there is no listing, files have real content types, and missing paths can fall back to SPA or the 404 document.

### Path normalization

Before resolution, kproxy:

1. takes the raw path from the request URI (never the query);
2. percent-decodes it once. Invalid UTF-8, an encoded `/` (`%2F` or `%2f`), an encoded backslash, or a NUL answers 400;
3. collapses repeated `/`;
4. refuses `.` and `..` segments with 400;
5. refuses a path longer than 1024 bytes with 414.

An object key is the normalized path without its leading `/`. The *extension* of a path is the part after the last `.` in its last segment, when that segment has a `.` that is not its first character and the part after it has a letter. So `/v1.2/notes` and `/.well-known/x` are extensionless; `/app.js` and `/a/b.min.css` are not. A dotted name such as `v1.2` is a name, not an extension, so `/docs/v1.2` tries `docs/v1.2.html`.

### Resolution

For a normalized path `p`:

1. `p == "/"`: try `index.html`.
2. `p` ends with `/`: try `<p>index.html`.
3. Otherwise try the exact key.
4. `p` extensionless, not ending with `/`: try `<p>.html`.
5. `p` extensionless, not ending with `/`: try `<p>/index.html`. When it exists, redirect with 308 to `<p>/`, keeping the client's query string. The `Location` is the normalized path re-encoded per segment, the same way keys are encoded (see **Storage read path**), plus `/`, plus `?` and the client's raw query when it has one. So `/my%20dir` redirects to `/my%20dir/`.
6. With SPA on and `p` extensionless (including paths ending with `/`): serve `index.html` with status 200.
7. Serve `404.html` with status 404 when it exists, otherwise the branded 404.

Worked examples, with SPA off:

| Request | Objects present | Result |
|---|---|---|
| `/` | `index.html` | 200 `index.html` |
| `/about` | `about.html` | 200 `about.html` |
| `/about` | `about/index.html` | 308 to `/about/` |
| `/about/` | `about/index.html` | 200 `about/index.html` |
| `/about/` | `about.html` only | 404 (`404.html` if present) |
| `/app.css` | none | 404 |
| `/docs/v1.2` | `docs/v1.2.html` | 200 |

With SPA on:

| Request | Objects present | Result |
|---|---|---|
| `/settings/profile` | `index.html` | 200 `index.html` |
| `/settings/` | `index.html` | 200 `index.html` |
| `/missing.css` | `index.html` | 404 |
| `/about` | `about` (an object named `about`) | 200 `about` |
| `/about` | `about.html`, `index.html` | 200 `about.html` |
| `/docs` | `docs/index.html`, `index.html` | 308 to `/docs/` |

SPA mode only adds the fallback: real files, including clean URLs, are always served first, as on other static hosts.

A candidate that the runner answers 404 moves on to the next one. So does a 400: on a `GET` the runner answers 400 for a key that is a directory or sits under a file, and normalization has already refused unsafe paths, so a 400 means "not this candidate". A 400 isn't cached as a miss, because the next upload can turn that key into a file. Any other runner answer ends resolution:

| Runner answer | Page answer |
|---|---|
| 200 / 206 | Served |
| 404 | Next candidate |
| 400 (directory, or a key under a file) | Next candidate, not cached |
| 403 | 503, branded 5xx page (status changed, or namespace overdrawn) |
| 404 before admission (`NoSuchBucket`: the runner's policy lags the snapshot) | 503, branded 5xx page, not cached |
| 416 | 416 with `Content-Range: bytes */<size>` |
| other, or a stream error | 502, branded 5xx page |

Only `GET` and `HEAD` are served. Any other method gets `405` with `Allow: GET, HEAD`. There is no directory listing and no WebDAV.

### Probe budget

Each candidate is a separate storage stream to the runner, so a missing extensionless path costs four streams: exact, `.html`, `/index.html`, then `404.html` (or the SPA `index.html`). A page with SPA on and no `index.html` costs five on its first miss, because the SPA fallback misses and `404.html` follows; after that the cached `404.html` miss keeps it at four. To keep random URLs from multiplying runner load:

- At most five candidates are tried per request. Four is the normal maximum; the fifth is `404.html` when a page with SPA on has no `index.html`, so the SPA fallback misses too. The order above never needs more.
- Each object candidate is sent straight as the client's method: `OP_GET` for a `GET`, `OP_HEAD` for a `HEAD`. A 404 costs the same either way, and a hit is served from that same stream, so there is never a separate probe. The one exception is step 5's directory check, which uses `OP_HEAD` because a hit becomes a redirect, not a body.
- Kproxy keeps a per-process cache of misses, keyed by `(page_id, key)`, holding entries for 10 seconds and at most 10,000 entries (evict oldest). A cached miss skips the probe. An upload therefore appears at a previously missing path within 10 seconds. Hits are never cached.
- Pages have no edge configs in v1: no Anubis, CrowdSec or AppSec, and `PageSite` carries no traffic policy. Kproxy has no per-client rate limit today; if probe load becomes a problem, that is the next control, not a Pages-specific one.

### Storage read path

Kproxy does not get a new runner service. It uses the existing storage stream (`Transfer::open` in `kproxy/src/s3.rs`) and the runner's anonymous public read.

For each candidate, kproxy builds a **new** `SignedRequest` rather than forwarding the client's. The runner parses namespace, bucket and key from the request's host and path against the region's S3 domain (`s3auth.Parse(req, policy.state.StorageDomain, …)`), and it treats any `Authorization` header or `X-Amz-*` query value as a signed request. So the request is exactly:

| Field | Value |
|---|---|
| `method` | `GET` or `HEAD` |
| `authority` | `<volume name>.<namespace slug>.<storage_domain>` |
| `escaped_path` | `/` + the key, percent-encoded per segment (encode everything except unreserved characters and `/`) |
| `raw_query` | empty |
| `headers` | `range`, only when the client sent exactly one valid range (below), the method is `GET`, and there is no `If-Range`. Nothing else. |

A valid range is what the runner accepts (`s3auth.Parse`): `bytes=N-M` with `M >= N`, `bytes=N-`, or `bytes=-N` with `N > 0`, all plain decimal digits that fit a signed 64-bit integer, with `M` below its maximum. The runner answers any other single range with 400, so kproxy drops a `Range` it can't validate instead of forwarding it. A `Range` containing `,` (multi-range) is dropped too.

The `Begin` carries the bucket's `runner_id` and `instance_id`, the operation (`OP_GET` or `OP_HEAD`) and empty `control_xml`, as `s3::begin` does. The bucket's edge token authenticates the stream. No S3 keys reach the edge. The `Admission` must match the bucket's namespace, volume and log account, as in `s3::serve`; a mismatch is 502. Reads never send `Execute`.

The response streams back through kproxy. Object bytes never cross the backend.

The page answers 503 (branded) without contacting a runner when:

- the page is not in the snapshot as `available`;
- the snapshot's storage section has expired (`storage_expires_unix_ms <= now`), as S3 does;
- there is no `StorageBucket` with the page's `volume_id`. The backend leaves a bucket out while its runner has not reported for a minute, even when the page is `available`;
- the runner stream cannot be opened (also 503).

### Headers and caching

- **Content type.** The runner stores no content type, and the type an S3 client sends on upload is discarded. Kproxy sets `Content-Type` from a built-in table keyed by lowercase extension; see the guide, step K4. Unknown extensions are `application/octet-stream`. The edge's `X-Content-Type-Options: nosniff` stays. For an SPA fallback or `404.html`, the type is the served file's (`text/html`).
- **Validators.** `ETag` and `Last-Modified` come from the runner's `Result`. The runner does not evaluate conditional headers. Its `Result` arrives before any data, so kproxy evaluates `If-None-Match` (weak comparison, `*` matches, every header line counted) and, only when that header is absent, `If-Modified-Since` (whether or not a `Range` was sent), answers 304 with `ETag`, `Last-Modified` and `Cache-Control`, and drops the stream. The site's `404.html` is never answered with 304.
- **Ranges.** A single valid `Range` on a `GET` is passed to the runner and answered with 206 or 416, as on the S3 host. Kproxy drops `Range`, and answers with the whole object and 200, when it is multi-range, invalid, on a `HEAD`, or sent with `If-Range`. The runner doesn't implement `If-Range`, so forwarding both could return part of a newer file to a client resuming an older one. A full 200 is always correct.
- **Cache-Control.** `text/html` responses get `no-cache`. Everything else gets `public, max-age=60, must-revalidate`. 404 responses get `no-cache`. 503 and 502 get `no-store`. Uploads are live immediately and there are no versions, so a long cache would serve stale files that are not renamed per build. A 304 is cheap. `_headers` overrides and long caching of hashed assets are later work.
- **Compression.** The S3 host turns pingora's response compression off. Page hosts turn it on, the same way the proxied path does, so full 200 responses of compressible types are compressed when the client accepts it. Pingora's module then adds `Vary: Accept-Encoding`, weakens the ETag to `W/"<etag>"`, and removes `Content-Length` and `Accept-Ranges`. `If-None-Match` must match either the strong or the weak form. A 206 is never compressed: compression is switched off for that response before its header is written. 304 and `HEAD` responses have no body, so the module leaves them alone.
- `Content-Length`, `Content-Range` and `Accept-Ranges: bytes` match the object and range exactly for uncompressed responses.
- The edge's usual headers (`proxy::defaults`) apply, including HSTS on TLS.

### Access logs

The page host adds identity to the access log record in `Proxy::logging`: `namespace_id`, `page_id`, `page_name`, `volume_id`, `volume_name`, and `logs_account_id` from the page site. The logs ingest copies unknown fields through, so it needs no code change; see the guide, step L1. Runner byte counters already count the traffic as S3 egress.

### Snapshot

Add to the edge snapshot (field numbers 13 and 14 are free; 7 is reserved):

```proto
message PageSite {
  string page_id = 1;
  string page_name = 2;
  string namespace_id = 3;
  string namespace_slug = 4;
  string volume_id = 5;
  string volume_name = 6;
  bool spa = 7;
  bool available = 8;
  string logs_account_id = 9;
}

message Snapshot {
  // ... existing fields 1-12 ...
  repeated PageSite page_sites = 13;
  string pages_domain = 14;
}
```

The hostname is `<page_name>.<namespace_slug>.<pages_domain>`. `available` is true for `ready` and `namespace_restricted`. The `StorageBucket` with the same `volume_id` supplies the runner endpoint, instance and edge token. A page that is not available is still included, so kproxy can answer 503 instead of 404. A region without a `pages_domain` sends no page sites.

Kproxy validates page sites in `State::apply` the way it validates routes and buckets: an invalid entry rejects the whole snapshot and the edge keeps the previous one. Page hosts cannot collide with service or S3 hosts once the domain-nesting rule holds, but kproxy still checks it. The fields are additive, so an older kproxy ignores them and does not serve page hosts until it is upgraded; no protocol bump is needed.

## Upload

Uploads are ordinary S3 writes and require a namespace S3 key, whether or not the bucket is public. Public only affects anonymous reads.

```bash
aws s3 sync ./dist s3://<volume> \
  --endpoint-url https://<namespace slug>.<s3_domain>
```

Files are live immediately. There are no versions, no promote, and no rollback. A sync that is interrupted leaves a partially updated site; re-running the sync fixes it. `--delete` removes files that are no longer in the directory. Content types set by the client are ignored; the page host derives them from the extension. The console shows the endpoint and the command on the page's detail screen, and warns that everything in the volume is public, including files such as `.env` or `.git/` synced by mistake.

A page can connect only a public volume. Choosing a volume opens a confirmation that says every file in the volume becomes publicly readable at the page's address, and that the volume's S3 address is public too. Public volumes are created on the Storage screen, which the creation page links to: never silently turn on `public` when connecting an existing volume.

## Permissions and activity

- Namespace readers can list and read pages. Writers can create, update, connect, disconnect and delete them.
- API keys: Read lists and reads, Read+Write creates and updates, Read+Write+Delete deletes, as for networks and volumes.
- Activity records `page.created`, `page.updated` and `page.deleted` through the records API activity path, with the page name, region, volume, `spa` and `enabled`. Connect and disconnect are `page.updated` with `volume` among the changed fields. It never records file contents.
- S3 uploads keep their existing activity behavior; Pages adds no upload action.

## Limits

- Pages consume no storage of their own; the volume's quota and the namespace storage limit apply.
- A page does not count against CPU, memory or cell limits.
- **Direct S3.** A namespace can create pages only if the page's region has a `pages_domain` and direct S3 is enabled for the namespace (`storage.direct_namespaces`). Creation is refused otherwise. Page creation never changes that setting.
- **Count.** A new namespace limit, `pages`, works exactly like `networks`: platform default `namespaces.limit_pages`, per-namespace override `limit_pages` (0 uses the default, -1 allows none, above 0 is its own limit), no limit when neither is set, none for system namespaces. The operator sets the values; the code ships no default.
- A volume can serve several pages, each with its own `root` (v1 allowed one page per volume).

## Console

- A **Pages** item in the sidebar, after Services and before Storage.
- List: name, URL, connected volume, status, SPA, updated. An empty state explains what a page is and has a **New page** button.
- Creation page at `/ns/<ns>/pages/new`, in the same step layout as service and schedule creation: **Address** (name with a live address preview, region), **Files** (use a public volume or connect later; eligible volumes are cards, and the region's other volumes are listed with why they can't serve, linking to their S3 tab when making them public would fix it), **Routing** (static site or single-page app, with how `/about` resolves under each), and **Review** (what happens after creating). The side column shows a small browser frame with the address and what it will serve, and a summary; the last step adds Create. Changing the region clears the chosen volume. A server error opens the step with the failing field and shows it under that field. Viewers, a namespace at its page limit, and a platform with no Pages region get an explanation instead of the form.
- Detail, laid out like a service: a back link to Pages, a header with the name, status, region, routing mode and a **Visit** button once ready, and **Overview**, **Domains** and **Settings** tabs (`/ns/<ns>/pages/<page>`, `/domains` and `/settings`). Overview shows a notice with the reason and a link to the fix when the page isn't ready, two cards (Address, and Files with the volume's stored size and capacity), and **Publish an update** with the endpoint, the `aws s3 sync` command and its `--delete` variant. Settings has the volume picker with **Disconnect**, the SPA switch, a **Disable page** card in warning colours (**Enable page** while disabled), and the danger zone.
- Volume detail: "Connected to page `<name>`" with a link; delete is disabled while connected; attaching the volume to a service shows the backend's refusal.
- Copy follows the console style: plain and professional, no internal component names (no "kproxy", "runner", "snapshot").

## CLI and API

There are no custom routes. Pages use the PocketBase records API, like networks and volumes:

| Route | Access | Purpose |
|---|---|---|
| `GET /api/collections/pages/records?filter=namespace="<id>"` | read | List, with computed fields |
| `GET /api/collections/pages/records/{id}` | read | One page, with computed fields |
| `POST /api/collections/pages/records` | write | Create: `namespace`, `name`, `region`, optional `volume`, `root`, `spa`, `enabled` |
| `PATCH /api/collections/pages/records/{id}` | write | Change `volume` (empty string disconnects), `root`, `spa`, `enabled` |
| `DELETE /api/collections/pages/records/{id}` | delete | Delete; the volume stays |

Every returned page carries computed fields: `host`, `url`, `region_name`, `volume_name`, `status`, `status_reason`.

CLI (`page` noun, in the `storage` group):

```
abcli page list
abcli page show blog
abcli page create blog --region sgp1 [--volume blog-data] [--root /static] [--spa]
abcli page update blog [--root /static] [--spa=true|false] [--enabled=true|false]
abcli page connect blog --volume other-data
abcli page disconnect blog
abcli page delete blog --yes
```

`abcli page sync` is not part of v1; `page show` prints the `aws s3 sync` command.

---

# Implementation guide

## Ground rules

- **Read the repository instructions first.** `backend/AGENTS.md` is mandatory: access declarations, collection policies, activity coverage, OpenAPI with `x-access-level`, `make api-lint`. Its tests (`access_test.go`, the activity coverage tests) fail if a rule is missed.
- **Keep each repository buildable on its own.** Run Git inside the repository you are changing.
- **Order:** backend (B1-B9), then kproxy (K1-K8), then logs (L1), then frontend (F1-F4), then docs (D1). Each repository's change must build and pass its tests on its own. Land each step or group of steps separately with a clear message.
- **Copy, don't invent.** Every backend step names an existing feature to copy. Networks (`networks.go`, `1762300000_networks.go`, `cmd_storage.go`, `Networks.tsx`) is the closest model for a small namespaced record with a region. Match its style: naming, error messages in full sentences, `validation.Errors` with `validation_*` codes.
- **Don't add what the design doesn't ask for.** No default page cap, no runner changes, no new protocol version, no new dependencies in kproxy.
- **If the code disagrees with this document, stop and ask** rather than guessing. Line numbers below are hints and may have moved; search for the names.

## Backend

Run from `backend/`. Test with `go test ./...`, and `make api-lint` after touching `api/openapi.yaml`, and `make proto` then `make proto-check` after touching protos.

### B1. Migration

Create `internal/migrations/1764300000_pages.go` (any timestamp after the newest existing migration). Model it on `1762300000_networks.go`. In `Up`:

1. **Regions.** Find `regions`, add `&core.TextField{Name: "pages_domain", Max: 253, Pattern: HostnamePattern}`, and add a unique partial index: `regions.AddIndex("idx_regions_pages_domain", true, "pages_domain", "pages_domain != ''")`, as `1763711000_regions.go` does for `s3_domain`.
2. **Namespaces.** Add `&core.NumberField{Name: "limit_pages", OnlyInt: true}`, matching how `limit_networks` is defined (search the migrations for `limit_networks` and copy its field options exactly).
3. **Pages collection.**
   ```go
   pages := core.NewBaseCollection("pages")
   tenantRules(pages, true)
   pages.Fields.Add(
       &core.RelationField{Name: "namespace", CollectionId: namespaces.Id, Required: true, MaxSelect: 1},
       &core.TextField{Name: "name", Required: true, Min: 3, Max: 50, Pattern: DNSLabel},
       &core.RelationField{Name: "region", CollectionId: regions.Id, Required: true, MaxSelect: 1},
       &core.RelationField{Name: "volume", CollectionId: volumes.Id, MaxSelect: 1},
       &core.BoolField{Name: "spa"},
       &core.BoolField{Name: "enabled"},
   )
   addTimestamps(pages)
   pages.AddIndex("idx_pages_namespace_name", true, "namespace, name", "")
   pages.AddIndex("idx_pages_volume", true, "volume", "volume != ''")
   ```
   The unique `volume` index enforces one page per volume even under concurrent saves.

`Down` removes the collection, the index and the two fields, in reverse order.

`enabled` defaults to on: in the create request hook (B3), set `enabled = true` when the request body doesn't include it. PocketBase bool fields default to false.

Add a migration test beside the others (see `edge_pages_test.go` for the shape): the collection exists, the fields exist, a duplicate `(namespace, name)` and a duplicate non-empty `volume` are refused, two pages with an empty volume are allowed.

### B2. Access and activity registration

- `internal/platform/collection_access.go`: add to `collectionPolicies`:
  ```go
  "pages": {namespaceField: "namespace", read: true,
      create: []string{"namespace", "name", "region", "volume", "spa", "enabled"},
      update: []string{"volume", "spa", "enabled"}, delete: true,
      expand: map[string]string{"volume": "name"}},
  ```
- `internal/platform/activity_requests.go`: add `"pages": "page"` to `activityCollections`. That makes records API mutations emit `page.created`, `page.updated`, `page.deleted`.
- `internal/platform/activity.go`: add `spa`, `volume` and `region` to `activityFields`, and `spa`, `volume`, `region` to `activityValueFields` (`enabled` and `name` are already there). Check how `network` (a relation ID) is listed and treat `volume` and `region` the same way.
- Update the activity coverage tests that enumerate collections and actions in the same commit; run `go test ./internal/platform -run Activity` and `-run Access` to find which ones.

### B3. Page hooks

Create `internal/platform/pages.go` with `func (p *Platform) bindPages()`, and call it from `platform.go` next to `p.bindNetworks()`.

Hooks, modeled on `bindNetworks` and `bindVolumes`:

- `OnRecordCreateRequest("pages")`: if the request body has no `enabled`, set it true. (Use `e.RequestInfo()` and check `info.Body["enabled"]`.)
- `OnRecordValidate("pages")` calls `validatePage(e.App, e.Record)`:
  - **Updates:** `namespace`, `name`, `region` must not change. Message: `"A page's name and region can't change. Create a new page instead."` with code `validation_immutable`.
  - **Creates only:**
    - `name` not in `reservedServiceNames` (`names.go`). Code `validation_reserved`, message `"This name is reserved."`.
    - The region exists and is enabled (`findRegion`, `GetBool("enabled")`), else `"Choose an available region."` on `region`, as networks do. Then `pages_domain` is non-empty, else `"Pages aren't available in this region."` on `region`.
    - `directS3Enabled(app, namespace)` is true, else `"Static sites aren't enabled for this namespace. Contact the platform operator."` on `namespace`.
    - `checkPageLimits(app, r)` (B4).
  - **Creates and updates, when `volume` is non-empty:** load the volume and check, in this order, with these messages on the `volume` field:
    1. not found or other namespace: `"Choose a volume in this namespace."`
    2. `volumeRegionID(app, vol) != page.region`: `"Choose a volume in the page's region."`
    3. `desired_state == "deleted"`: `"This volume is being deleted."`
    4. `service != ""`: `"This volume is attached to a service. Use a standalone volume."`
    5. `!s3`: `"Turn on S3 for this volume first."`
    6. `!public`: `"Make this volume public first."`
    7. another page has it (query `pages` where `volume = {:v} && id != {:id}`): `"This volume is already connected to page <name>."` The unique index is the real guard; this gives the friendly message.
- `OnRecordEnrich("pages")`: `e.Record.WithCustomData(true)` and set raw `host`, `url`, `region_name`, `volume_name`, `status`, `status_reason` (B5). Copy the shape of the `volumes` enrich hook in `service_labels.go`.

Volume side, in `volumes.go`:

- In `validateVolume`, when `service` is being set (non-empty) and a page has this volume: return `validation.Errors{"service": validation.NewError("validation_page", "This volume is connected to page <name>. Disconnect it first.")}`.
- In the `OnRecordDeleteRequest("volumes")` transaction, beside the "Detach this volume" check: if a page has it, `apis.NewBadRequestError("Disconnect this volume from page <name> first.", nil)`.
- Do **not** refuse turning `s3` or `public` off.

Namespace side, in `namespaces.go`, `OnRecordDeleteRequest("namespaces")`: inside the transaction that deletes networks, delete the namespace's pages first, the same way.

Tests in `internal/platform/pages_test.go`. Copy helpers from `volume_test_helpers_test.go` and the networks tests. Cover every message above, both immutability rules, one-page-per-volume, the enabled default, the volume hooks, and namespace deletion. Test through the records API with a user and with API keys of each level, as other `*_test.go` files do.

### B4. Page limit

In `internal/platform/limits.go`, copy every `networks` piece for `pages`:

- `Pages *int` on `Limits` (`json:"pages,omitempty"`), `Pages int` on `Usage` (`json:"pages"`).
- `limitPagesKey = "namespaces.limit_pages"`, its `case` in the key switch, its read in `namespaceLimits` from config and from `ns.GetInt("limit_pages")`.
- `"limit_pages"` in `namespaceLimitFields`.
- Count pages into `Usage.Pages` where networks are counted.
- `checkPageLimits(app, page)`, a copy of `checkNetworkLimits` with messages `"This namespace can't have a page."` and the same "limit of N" wording networks use.
- Add `limit_pages` to `activityFields` and `activityValueFields` beside `limit_networks`.

Extend `limits_test.go` the way networks are tested.

### B5. Status

In `pages.go`:

```go
// pageStatus computes a page's status and a reason for people. available reports whether the
// edge should try to serve it; it is true for ready and namespace_restricted.
func pageStatus(app core.App, page *core.Record) (status, reason string, available bool)
```

Follow the table in **Status** exactly, top to bottom. Reasons, for the console:

| Status | Reason |
|---|---|
| `disabled` | `This page is turned off.` |
| `needs_direct_s3` | `Static sites aren't enabled for this namespace. Contact the platform operator.` |
| `unconfigured` | `Connect a volume to publish this page.` |
| `volume_unavailable` | `The connected volume isn't available right now.` |
| `volume_wrong_region` | `The connected volume is in another region.` |
| `volume_in_use` | `The connected volume is attached to a service.` |
| `needs_s3` | `Turn on S3 for the connected volume.` |
| `needs_public` | `Make the connected volume public.` |
| `namespace_restricted` | `Add credits to this namespace to serve this page.` |
| `ready` | empty |

`needs_direct_s3` is `!directS3Enabled(app, page.namespace)`.

`volume_unavailable` covers: the volume record is missing, `desired_state == "deleted"`, `status != "ready"`, or `runner == ""`.

Also add:

```go
func pagesDomain(app core.App, regionID string) string   // in regions.go, beside storageDomain
func pageHost(app core.App, page *core.Record) string    // "<name>.<slug>.<pages_domain>", "" when any part is missing
```

Unit-test `pageStatus` with one case per row, including precedence (a disabled page with no volume is `disabled`).

### B6. Regions

In `internal/platform/regions.go`:

- Region validation hook (near line 26): replace the equality checks with a nesting check over all three fields of this region and of every other region:
  ```go
  // nested reports whether a equals b or one is a subdomain of the other.
  func nested(a, b string) bool {
      return a == b || strings.HasSuffix(a, "."+b) || strings.HasSuffix(b, "."+a)
  }
  ```
  Check this region's fields against each other, then against every field of every other region. Message on the field being saved: `"This domain overlaps <other domain>. Use a domain that isn't inside another region domain."`. Existing data may already violate this for services and S3 domains; the hook only runs on save, so that's acceptable, but say so in the commit message.
- `regionDomains()`: add `pages_domain` to the field list.
- `RegionInfo`: add `PagesDomain string `json:"pages_domain,omitempty"`` and fill it.
- `edgeConfigFields["regions"]` in `edges.go`: add `pages_domain`.
- abcli `region list` output: add a `pages_domain` column (search `cmd_*.go` for the region list command).

Tests in `regions_test.go`: equal, nested in both directions, across regions, a label-boundary non-match (`a.example` vs `ba.example`), empty values ignored, and a custom domain under a pages domain refused (`domains_test.go` has the pattern).

### B7. Certificates

In `internal/platform/certificate_needs.go`, `certificateNeeds()`, after the S3 block:

```go
if domain := region.GetString("pages_domain"); domain != "" {
    pages, err := app.FindRecordsByFilter("pages", "region = {:r}", "id", 0, 0, dbx.Params{"r": region.Id})
    if err != nil {
        return nil, err
    }
    for _, pg := range pages {
        ns := pg.GetString("namespace")
        if slug := slugs[ns]; slug != "" {
            add(certificateNeed{subject: "*." + slug + "." + domain, scope: ns, dns: true})
        }
    }
}
```

Include every page, available or not; a misconfigured page still answers 503 over TLS. Extend `certificate_needs_test.go`: a region with pages gets the wildcard, a region without `pages_domain` doesn't, deleting the last page drops it.

### B8. Edge snapshot

1. **Proto.** Add `PageSite`, `page_sites = 13` and `pages_domain = 14` to `backend/api/edge/v1/edge.proto` exactly as in **Snapshot**. Run `make proto`. Copy the file byte for byte to `kproxy/proto/edge.proto` in K1.
2. **Render.** In `storage_control.go`, add `appendPageSites(app, edge, snap)` and call it from `renderKproxySnapshot` in `kproxy.go` right after `appendStorageRoutes`:
   - `snap.PagesDomain = pagesDomain(app, edge.GetString("region"))`; return when empty.
   - For each page with `region = <edge region>`: compute `pageStatus`; look up namespace slug and `logs_account_id` (`fmt.Sprint(ns.GetInt("logs_account_id"))`, as buckets do) and the volume name; append a `PageSite` with `Available` from `pageStatus`.
   - Sort by `page_id` so the snapshot revision is stable.
   - Pages are included even when the storage section is empty; kproxy then answers 503.
3. **Wake-ups.** In `edges.go`:
   - add `"pages"` to the `collections` list in `bindEdges`;
   - add `"pages": {"namespace", "name", "region", "volume", "spa", "enabled"}` to `edgeConfigFields`;
   - in `edgeRecordAffectsConfig`, return true for `"pages"`;
   - volumes already wake the edge when `s3` is or was on, and their `public` and `status` are in `edgeConfigFields`, which covers every volume change that affects `available`. Don't add namespace credits.
4. **Tests.** Extend the snapshot tests (`kproxy_test.go` or `storage_control_test.go`, wherever `appendStorageRoutes` is tested): an available page, each unavailable status (including `needs_direct_s3`, and `available` flipping when the namespace leaves `storage.direct_namespaces`), a page in another region excluded, no `pages_domain` means no sites, revision changes when `spa` flips, and does not change when only credits change.

### B9. OpenAPI, abcli, resolve

- `api/openapi.yaml`: add a `pages` tag and `/api/collections/pages/records` and `/api/collections/pages/records/{id}` with the same structure and `x-access-level` values as the `networks` entries (around `/api/collections/networks/records`). Document the computed fields in the schema. Run `make api-lint`.
- `internal/platform/resolve.go`: add `"page": {collection: "pages", field: "name"}` and `"page"` to the sorted kinds list.
- `internal/abcli/cmd_pages.go`: a new file, modeled on the `network` commands in `cmd_storage.go`. Register `addNoun(noun{Name: "page", Short: "Publish static sites from volumes", Group: "storage"})` and the commands listed in **CLI and API**:
  - `list`: columns `name`, `region_name`, `volume_name`, `status`, `spa`, `url`.
  - `show`: the page, plus the upload command built from the volume name, namespace slug and the region's `s3_domain`.
  - `create`: `--region` required (resolve like `network create`), `--volume` optional (`x.resolve("volume", ...)`), `--spa`. `Level: LevelWrite`.
  - `update`: `--spa`, `--enabled`. `connect`: `--volume` required. `disconnect`: sets `volume` to `""`. All `LevelWrite`.
  - `delete`: `yesFlag`, `Level: LevelDelete`.
  - Every command has `Examples`. No new abcli test file is needed: `TestCommandDefinitions` in `cli_test.go` walks every registered command (summary, `Run`, examples, level, `--yes` on deletes, and skill-command examples), so the page commands are covered. Run `go test ./internal/abcli`.
- Skills under `internal/skills`: no existing skill names page commands, so none need updating.

## Kproxy

Run from `kproxy/`. Test with `make test` and `make proto-check`. Don't add crates; the dependency set is vendored.

### K1. Proto

Copy `backend/api/edge/v1/edge.proto` to `kproxy/proto/edge.proto`. `make proto-check` must pass. `build.rs` regenerates the Rust types.

### K2. Snapshot validation and indexes

In `src/state.rs`:

- In `State::apply`, after the bucket checks: if `pages_domain` is empty and `page_sites` is not, `bail!`. If `pages_domain` is non-empty, `validate_host` it. For each page site: `page_name` and `namespace_slug` are DNS labels, `validate_host("<page>.<slug>.<pages_domain>")`, `page_id`, `namespace_id` and `volume_id` non-empty, `logs_account_id` canonical decimal (copy the route check), no duplicate host. `bail!` on any failure, like routes.
- Refuse a snapshot where `pages_domain` equals, or is nested with, `storage_domain` (same `nested` rule as B6), or where a page host equals any route host.
- In `Config::new`, build `pages: HashMap<String, PageSite>` keyed by full lowercase host, and `buckets_by_volume: HashMap<String, StorageBucket>` keyed by `volume_id`.
- Add `pub fn page(&self, host: &str) -> Option<&PageSite>` and `pub fn bucket_for_volume(&self, id: &str) -> Option<&StorageBucket>`.
- Tests beside `storage_routes_validate_private_endpoints_and_identity`: valid sites load; a bad name, bad log account, duplicate host, nested domain and route collision each keep the last snapshot.

### K3. Dispatch

In `src/proxy.rs` `request_filter`, directly after the S3 block (the `if let Some(config) = ctx.config.clone() && crate::s3::is_host(...)`), add:

```rust
if let Some(config) = ctx.config.clone()
    && let Some(site) = config.page(&host).cloned()
    && (ctx.tls || !s.req_header().uri.path().starts_with("/.well-known/acme-challenge/"))
{
    ctx.page = Some(site.clone());
    if !ctx.tls {
        // 308 to https://<host><path and query>: proxy::defaults, Location, Content-Length 0,
        // end_of_stream. A 308 is cacheable by default, which is fine here.
    }
    // Compression: copy the proxied path just below the S3 block. Call
    // crate::compression::choose, answer 406 on Err exactly as it does, normalize
    // Accept-Encoding, then set ResponseCompressionCtx::new(4, false, false) and call
    // request_filter(&normalized). pages::serve turns it off again for a 206.
    return crate::pages::serve(&self.state, &config, s, &site, ctx.tls).await;
}
```

Plain-HTTP ACME challenges on a page host fall through to the normal path, as they do for the S3 host.

Add `page: Option<crate::proto::PageSite>` to `Context`. Keep the ACME exception identical to the S3 block's.

In `Proxy::logging`, after the storage block: when `ctx.page` is set, write `namespace_id`, `page_id`, `page_name`, `volume_id`, `volume_name` and `logs_account_id` from the site.

### K4. `src/pages.rs`

Create the module and declare it in `main.rs`. Keep it self-contained; reuse from `s3.rs` by making `Transfer`, `Transfer::open`, `begin` and `channel` `pub(crate)` rather than copying them.

Structure:

```rust
pub async fn serve(state, config, session, site, tls) -> Result<bool>
fn normalize(raw_path: &str) -> Result<String, u16>          // Path normalization; Err(400|414)
fn extensionless(path: &str) -> bool
fn candidates(path: &str, spa: bool) -> Vec<Candidate>        // Resolution steps 1-6
enum Candidate { Object(String), RedirectIfExists(String /*key*/, String /*location*/), SpaIndex }
fn storage_request(bucket, site, key, method, client_headers) -> sp::SignedRequest
async fn open(state, bucket, request) -> Opened               // Begin, Admission, first Result
async fn stream(session, opened, key, ...) -> Result<bool>      // writes headers and body
fn content_type(key: &str) -> &'static str
fn cache_control(content_type: &str, status: u16) -> &'static str
```

`serve` flow:

1. Method not `GET`/`HEAD`: 405, `Allow: GET, HEAD`, branded 4xx page. Write this response in `pages.rs`; `proxy::reply` hard-codes `Allow: GET` for its own 405s, which must not change.
2. `!site.available`, storage expired, or no bucket for `site.volume_id`: branded 503 (`crate::proxy::unavailable()`), `Cache-Control: no-store`.
3. `normalize` the path. Error: branded 4xx with that status.
4. Walk `candidates`. For each key, skip it if the miss cache has `(page_id, key)`. Open a stream with the client's method (`OP_HEAD` for `RedirectIfExists`). On 404, record the miss and continue. On any other error, map it per the table in **Resolution** and stop; a 416 is written like `s3::serve`'s (`Content-Range: bytes */<size>`, `Content-Length: 0`, `proxy::defaults`, no body). On a hit, stream the response from that same stream (200/206; 200 for `SpaIndex`), or send the 308 for `RedirectIfExists`.
5. No candidate hit: try `404.html` (also via the miss cache) and stream it with status 404; otherwise the branded 4xx page with 404.

`candidates` must produce exactly the order in **Resolution**. Write it as a pure function and unit-test it with the two example tables plus edge cases (`/`, `//a`, a trailing-slash path with SPA on, a dotted directory).

`storage_request` builds the request in **Storage read path**. Percent-encode each key segment with `percent_encoding::utf8_percent_encode` and a set that keeps only unreserved characters (`A-Z a-z 0-9 - . _ ~`). Unit-test that `Authorization`, `Cookie`, `X-Amz-*` and the query never appear; that a valid `Range` on a `GET` does; and that `Range` is dropped for `HEAD`, with `If-Range`, for multi-range, and for each invalid form (`bytes=`, `bytes=a-`, `bytes=5-3`, `bytes=-0`, `items=0-1`). Unit-test the 308 `Location` encoding for a path with a space, `%`, a non-ASCII character and a query.

When streaming a `GET`, follow the `op == OpGet` branch of `s3::serve` (headers, the `left` byte accounting, timeouts), with these differences:

- `Content-Type` from `content_type(key)`, not octet-stream.
- `Cache-Control` from `cache_control`.
- Conditional check before writing anything: if `If-None-Match` matches `result.etag` (strip `W/` and quotes on both sides; `*` matches), or `If-None-Match` is absent and `If-Modified-Since` is not earlier than `result.modified_unix_ms` (compare at second precision), write 304 with `ETag`, `Last-Modified` and `Cache-Control` and return; dropping the `Transfer` closes the stream.
- Compression comes from pingora's module, enabled in K3. Write the header as for an uncompressed response, with `Content-Length`, strong `ETag` and `Accept-Ranges`; the module rewrites them when it compresses. Before writing a 206, call `adjust_level(0)` on the session's `ResponseCompression` so a partial body is never compressed. Don't compress by hand, and don't add a compression crate.
- `HEAD` sends the same headers as a `GET` without a `Range` and no body; it uses `OP_HEAD` for the final object too. A `Range` on a `HEAD` is dropped, so it reports the full `Content-Length` and status 200.

`content_type` table (lowercase extension → type). Text types get `; charset=utf-8`:

| Extensions | Type |
|---|---|
| `html`, `htm` | `text/html; charset=utf-8` |
| `css` | `text/css; charset=utf-8` |
| `js`, `mjs`, `cjs` | `text/javascript; charset=utf-8` |
| `json`, `map` | `application/json; charset=utf-8` |
| `webmanifest` | `application/manifest+json; charset=utf-8` |
| `xml` | `application/xml; charset=utf-8` |
| `txt` | `text/plain; charset=utf-8` |
| `md` | `text/markdown; charset=utf-8` |
| `csv` | `text/csv; charset=utf-8` |
| `svg` | `image/svg+xml` |
| `png`, `jpg`/`jpeg`, `gif`, `webp`, `avif`, `ico` | `image/png`, `image/jpeg`, `image/gif`, `image/webp`, `image/avif`, `image/x-icon` |
| `woff`, `woff2`, `ttf`, `otf` | `font/woff`, `font/woff2`, `font/ttf`, `font/otf` |
| `wasm` | `application/wasm` |
| `pdf` | `application/pdf` |
| `mp4`, `webm`, `mp3`, `ogg`, `wav` | `video/mp4`, `video/webm`, `audio/mpeg`, `audio/ogg`, `audio/wav` |
| `zip`, `gz` | `application/zip`, `application/gzip` |
| anything else | `application/octet-stream` |

### K5. Miss cache

A `Mutex<HashMap<(String, String), Instant>>` (plus an insertion-order `VecDeque` for eviction) on `State`, or a small struct in `pages.rs` held in a `OnceLock`. 10-second TTL, 10,000 entries. Insert only on a runner 404. Never insert on errors. Test expiry and eviction with an injectable clock or by testing the struct directly.

### K6. Error pages

Use `crate::proxy::not_found()` (`html/4xx.html`) for 400/404/405/414 and `crate::proxy::unavailable()` (`html/5xx.html`) for 502/503, with `Content-Type: text/html; charset=utf-8`. Don't use `proxy::reply` for these: it sets `Cache-Control` only for 403, 303 and ACME paths, and `Allow: GET` for 405. Write a small `pages::error(state, session, tls, status, body, cache_control)` that calls `proxy::defaults`, then sets `Content-Type`, `Content-Length`, the given `Cache-Control` (`no-cache` for 4xx, `no-store` for 5xx) and, for 405, `Allow: GET, HEAD`. Like `reply`, it passes `end_of_stream` true and writes no body when the request is `HEAD`; a `HEAD` can reach 400, 414 and 503. Don't add new HTML files.

### K7. Tests

Unit tests in `pages.rs` for `normalize`, `extensionless`, `candidates`, `storage_request`, `content_type`, the conditional check and the cache. For the streaming paths, follow whatever harness the S3 tests use; if there is none for end-to-end streaming, cover it in the end-to-end check (V below) and say so in the commit message.

### K8. Docs in the repository

If `kproxy/README.md` lists what the proxy serves, add page hosts in one line.

## Logs

### L1. Ingest

`kproxy-logs-ingest` copies every top-level field through to VictoriaLogs (`internal/parse/parse.go` `Prepare`), so the new fields arrive without code changes. Do not change its default `stream_fields`. Verify by running its tests and, on the development VM, checking a page request's record has `page_id`. No commit is needed unless something has to change.

In the backend, the service log query (`observability.go`) filters by `service_id`. Page logs in the console are out of scope for v1; don't add a query.

## Frontend

Run from `frontend/`. Check with `bun run typecheck` and `bun run build`. Follow the console style: shadcn components, square corners, plain professional copy, no numbered steps, no internal component names.

### F1. Types and data

In `src/lib/pb.ts`, add:

```ts
export type PageStatus = "ready" | "disabled" | "needs_direct_s3" | "unconfigured" | "volume_unavailable" | "volume_wrong_region" | "volume_in_use" | "needs_s3" | "needs_public" | "namespace_restricted";
export interface Page extends RecordModel {
  namespace: string; name: string; region: string; volume: string; spa: boolean; enabled: boolean;
  host: string; url: string; region_name: string; volume_name: string; status: PageStatus; status_reason: string;
}
```

Add `pages_domain?: string` to the region type the console uses for the region picker.

Data access goes through `pb.collection("pages")`, filtered by namespace, as `Networks.tsx` does for networks.

### F2. Routes and sidebar

- `src/main.tsx`: `pagesRoute` at `/ns/$ns/pages` and `pageRoute` at `/ns/$ns/pages/$page`, both children of `shellRoute`, added to `addChildren`.
- `src/components/app-sidebar.tsx`: a **Pages** entry after Services and before Storage, icon `Globe` from `lucide-react`, matching `/pages` and `/pages/…` like the others.

### F3. Screens

- `src/pages/Pages.tsx`: list table (name linking to detail, URL as an external link only when `status === "ready"`, volume, status badge, SPA, updated), an empty state, and a **New page** dialog (name, region filtered to regions with `pages_domain`, optional volume picker filtered to eligible volumes in that region, SPA switch). Show backend validation messages next to their fields.
- `src/pages/Page.tsx`: detail with the URL, a status badge and `status_reason`, volume picker with **Disconnect**, SPA and enabled switches, an **Upload files** card (endpoint `https://<slug>.<s3_domain>`, the `aws s3 sync` command with a copy button, and the warning that everything in the volume is public), and **Delete page** with a confirmation that says the volume and its public S3 access stay.
- Reuse the status and list components the volume screens use.

### F4. Volume screen

In `src/pages/Volume.tsx`, query the page connected to this volume (`pb.collection("pages").getFirstListItem('volume = "<id>"')`, treating 404 as none). When there is one, show "Connected to page `<name>`" linking to it, and disable **Delete** with a tooltip that says to disconnect the page first.

## Docs

### D1. Documentation

In `docs/`:

- `architecture.md`: one paragraph on page hosts in the edge section, and `pages_domain` beside the other region domains.
- `install.md`: the pages domain, its DNS wildcard, and the **Domain isolation** guidance.
- `namespace-activity.md`: the `page.*` actions and their fields, in the coverage list.
- Set this file's status to "implemented" and note anything that changed during implementation.
- User-facing docs and the API reference: a Pages page with the upload command, SPA, 404 and caching behavior.

## Verification and release

Deploy backend first, then kproxy, then the console. No runner restart is needed. On the development VM, with a region `pages_domain` set and direct S3 enabled for the test namespace:

- Create a page with no volume: the host answers 503 and the console says "Connect a volume to publish this page."
- Create a public S3 volume and upload `index.html`, `about.html`, `docs/index.html`, `app.css`, `logo.svg` and `404.html`. Connect it.
- `/` renders, with `Content-Type: text/html; charset=utf-8` and `Cache-Control: no-cache`.
- `/about` is 200; `/docs` is 308 to `/docs/`; `/docs/` is 200; `/nope` is 404 with `404.html`.
- `app.css` is `text/css` with `max-age=60`; a repeat with `If-None-Match` is 304; with `Accept-Encoding: gzip` it is compressed with a weak ETag and `Vary`, and sending that weak ETag back in `If-None-Match` is 304.
- `curl -r 0-9` on `logo.svg` is 206 with the right `Content-Range`; `-r 0-1,4-5` is a full 200.
- `POST /` is 405 with `Allow: GET, HEAD`.
- A `Range` with a stale `If-Range` is a full 200. `Range: bytes=5-3` is a full 200, not 400. `HEAD` with `Range` is a 200 with the full `Content-Length`.
- Upload `my dir/index.html`: `/my%20dir` redirects to `/my%20dir/`.
- A request with `Authorization: Basic eA==` and `?X-Amz-Signature=x` is served normally.
- `/%2e%2e/x`, `/a%2Fb` and `/a/../b` are 400.
- Turn SPA on: `/dashboard/settings` serves `index.html` with 200; `/missing.css` is 404; `/about` still serves `about.html`.
- Remove the namespace from `storage.direct_namespaces`: the page answers 503 and the console shows `needs_direct_s3`.
- Turn `public` off: the page answers 503 within a few seconds and the S3 URL is 403. Turn it back on: the page recovers.
- Turn `s3` off: 503. Turn the page's `enabled` off: 503.
- Overdraw the namespace: `GET` is 503, a `HEAD` is 200, and the console shows `namespace_restricted`. Add credits: it recovers.
- Try to delete the volume: refused. Try to attach it to a service: refused.
- Delete the page: the host is 404 and the volume is still public.
- Save a region whose pages domain is inside another region domain: refused.
- The volume's S3 host still lists and serves `application/octet-stream`, and does not serve `index.html` for `/`.
- The access log record for a page request has `page_id`, `page_name`, `volume_id` and the namespace's `logs_account_id`.

## Implementation notes

Built as planned, with these details settled while implementing and reviewing:

- An extension needs a letter after its dot, so the worked example `/docs/v1.2` serves `docs/v1.2.html`. The definition in **Path normalization** was updated to match.
- The pages collection's records API rules carry the superadmin and API key clauses the earlier migrations add to every tenant collection. Their membership predicate sits in its own parentheses so the superadmin migration's rollback and reapply leave the rules unchanged.
- A runner `GET` on a directory answers 400, not 404, so kproxy treats a candidate's 400 as a miss that isn't cached (see **Resolution**).
- Updating a page re-checks its volume only when the volume changes. A connected volume that later turns private or loses S3 leaves the page in `needs_public` or `needs_s3`, and the page can still be edited or disabled.
- Pages count as a user-writable collection, so an account that isn't approved can't create or change them.
- The console disables page controls for viewers, and keeps page status current with realtime updates on pages and volumes.
- Pages answer with their own error documents, which say "site" rather than "service": `html/page-404.html` for a path with no file (with a link home), `html/page-5xx.html` when the site can't serve, and `html/page-missing.html` for a pages-domain host with no page. Services keep `4xx.html` and `5xx.html`.
- Later changes: pages may share a volume (`1764600000_pages_share_volumes.go`), and a page may serve a volume attached to a service, so the standalone check, its refusal when attaching a served volume, and the `volume_in_use` status are gone. The implementation guide still describes v1.

## Later

- Page-level authentication.
- `_headers` and `_redirects`, and long caching for hashed assets.
- A runner operation that resolves a page path in one call.
- Storing upload content types.
- Page logs in the console.
- Versions, previews and rollback.
- A Git repository and build step.
- `abcli page sync` and console drag-and-drop uploads.


# Custom domains

Status: built.

A page can serve on the customer's own hostnames, such as `docs.example.com` or `example.com`, exactly like a web service. The same `domains` records, DNS verification, automatic and uploaded certificates, HTTPS readiness checks, 20-per-owner cap and namespace limits apply. [custom-domains.md](custom-domains.md) describes the service behaviour this reuses; this section only lists what differs for pages and how to build it.

## Design

### Model

- A domain belongs to exactly one owner: a service or a page. `domains.service` becomes optional and `domains.page` is added, a relation to `pages` with cascade delete. A record with both set, or neither, is refused.
- `domains.namespace` stays required and must equal the owner's namespace.
- Hostnames stay globally unique (`idx_domains_hostname`), so a hostname can't be bound to a service and a page at once.
- The per-owner cap is 20 domains per page, counted on `page`. The namespace limit stays one pool: `maxNamespaceDomains` (100) counts service and page domains together, as do the 10 uploaded certificates per namespace.

### CNAME target

A page domain's CNAME target is the page's own host, `<page>.<namespace slug>.<pages_domain>`. That host already resolves to the region's edge through the namespace's `*.<slug>.<pages_domain>` record. A page has a target only while its region has a `pages_domain`. The page's status (volume connected, public, enabled) doesn't affect verification: a domain can verify before files are uploaded, and serves whatever the page serves, including its 503.

### Target tombstones

`domain_targets` keeps each hostname ever used as a CNAME target so a recreated owner can't inherit a customer's dangling CNAME. Pages need this more than services, because a page's host is fixed by its name: deleting `docs` and creating another `docs` yields the same target. Add `page_id` beside `service_id`, make `service_id` optional, and require exactly one. A claim belongs to an owner when its matching id equals the owner's id. A new page whose host was claimed by a deleted page can't add or verify CNAME domains. The message says to create the page under another name, since pages can't be renamed. TXT verification is unaffected, as for services.

### Invalidation

A page's name and region are immutable, so its target changes only when:

- the namespace slug changes. The `namespaces` case already covers page domains, because it selects domains by `namespace`;
- the region's `pages_domain` changes.

As for services, only CNAME-verified domains reset to pending. An active TXT-verified domain stays verified, because TXT proves ownership on its own, but its CNAME now points at the old page address, so traffic stops reaching the page until the customer updates the CNAME. The console's DNS records show the new target. The reset message for pages is "The page address changed. Update the CNAME and check DNS again."

### Edge behaviour

- `PageSite` gains `repeated PageDomain domains = 10` (`hostname`, `domain_id`) with only the page's active domains, and `string redirect_host = 11`.
- The edge indexes every custom hostname to the same page as its default host. The backend keeps custom hostnames off platform domains, route hosts and other owners' hostnames; the edge can't see the console or monitoring hosts, so its own check is narrower: no hostname may appear twice across default and custom page hostnames, or equal a route host. A collision makes the snapshot invalid, like any other host collision.
- On a custom hostname, `GET /.well-known/angelbase/domain` answers `200` with the binding's `domain_id` as `text/plain`, before any other page handling and regardless of `available`. This is the HTTPS readiness probe services get as a route. It also sends `Cache-Control: no-store`, which the service probe route doesn't: an intentional improvement, not parity. The default page host doesn't answer it.
- `redirect_host`: when set, a request to the default page host answers `308` to `https://<redirect_host><path and query>`, on plain HTTP and HTTPS alike, in one hop as services do. ACME HTTP-01 on plain HTTP still passes through. Custom hostnames never redirect.
- Plain HTTP on a custom hostname redirects to HTTPS on that hostname, except ACME HTTP-01, exactly like the default host. This is already what `proxy.rs` does once `config.page(host)` matches.
- Access logs carry the page identity for custom hostnames too.

### Certificates

- Automatic: `certificateNeeds()` adds each active page domain without an uploaded certificate, scoped to the namespace, for edges in the page's region. Issuance is HTTP-01, as for service domains.
- Uploaded: the snapshot includes the pair restricted to the domain's hostname, as for services.
- `uploadedConflict` and `certificateConflict` compare owners, not services: a certificate may not cover an active hostname of a different owner (service or page).

### Redirecting the default address

`PUT .../domains/{domain}/redirect` works for pages: one domain per page can be the target, turning it on clears the page's others, and the domain must be verified. While it is set and the domain stays active, the default page address redirects; otherwise it serves the site.

### API

The same operations under `/api/pages/{id}/domains`:

| Endpoint | Access | Activity |
|---|---|---|
| `POST /api/pages/{id}/domains` | write | `domain.created` |
| `POST /api/pages/{id}/domains/{domain}/check` | write | `domain.check_requested` |
| `PUT /api/pages/{id}/domains/{domain}/verification` | write | `domain.verification_updated` |
| `PUT /api/pages/{id}/domains/{domain}/redirect` | write | `domain.redirect_updated` |
| `PUT /api/pages/{id}/domains/{domain}/certificate` | write | `domain.certificate_updated` |
| `DELETE /api/pages/{id}/domains/{domain}/certificate` | delete | `domain.certificate_removed` |
| `DELETE /api/pages/{id}/domains/{domain}` | delete | `domain.deleted` |

Like the service routes, every handler also requires an approved namespace admin. A domain id that belongs to another owner is `404`. Listing stays on the records API (`domains` filtered by `page`).

### Console

- The page screen gets a **Domains** tab (`/ns/<ns>/pages/<page>/domains`), the same screen services have: default address with its redirect choice, the domain list, add domain, DNS records, certificate dialog. Copy says "page" where the service screen says "service".
- The Overview tab's **Address** card (in `Page.tsx`) lists the page's custom domains under the default address, as a service's Connectivity card does.
- The Pages list shows the redirect target in place of the default host when one is set, and otherwise the default host.

## Implementation notes

Built as designed, with these details settled during implementation:

- `domainForAdmin` returns the owner and the domain, so every handler shares the same ownership check; the service handlers keep thin wrappers and every existing service-domain test is unchanged.
- The `domains` validate hook checks exactly one owner and that the domain's namespace matches the owner's, so a direct `app.Save` can't create an orphan.
- `appendPageSites` reads all page domains once and groups them by page; the certificate helper is shared with the service loop.
- The console's Domains tab is a component parameterised by owner, with `ServiceDomains` kept as a wrapper.

## Implementation guide

Keep every existing service-domain test passing unchanged: they are the regression suite for this refactor. Add the page tests beside them.

### C1. Migration (backend)

New migration `internal/migrations/<next>_page_domains.go`:

- `domains`: make `service` optional, add `page` (relation to `pages`, `MaxSelect: 1`, `CascadeDelete: true`).
- `domain_targets`: make `service_id` optional, add `page_id` (text).
- Down migration: delete page domains and page claims, then restore `service` and `service_id` as required and drop the new fields.
- "Exactly one owner" has no records-API path to guard, because users can't create or update `domains` through it. Enforce it in an `OnRecordValidate("domains")` hook (both set, or neither, is a validation error), so every backend write path is covered, and test it with a direct `app.Save`.
- `collection_access.go`: the `domains` entry's `expand` gains `"page": "name"`. The collection's list rule is `usersOnly && readerRule`, so API keys can't list domains; there is no key field allowlist to update.
- `edges.go`: `edgeConfigFields["domains"]` gains `page`, so a change of owner wakes the edges like a change of `service` does.

### C2. Owner abstraction (backend)

In `domains.go`, replace the service-only helpers with an owner:

```go
type domainOwner struct {
    kind      string       // "service" or "page"
    record    *core.Record
    namespace string
}
func (o domainOwner) field() string  // "service" or "page": the domains field and claim prefix
func (o domainOwner) claimField() string  // "service_id" or "page_id"
func (o domainOwner) noun() string  // "service" or "page", for messages
```

- `domainOwnerOf(app, d)` reads `d.service` or `d.page`.
- Keep the package-level helpers the service tests call: `domainTarget(app, svc)` builds a service owner and returns its target, and `domainActive(app, d)` resolves the owner from the domain. Then `domains_test.go`, `domain_certificates_test.go`, `domain_check_activity_test.go` and `kproxy_anubis_test.go` compile and pass untouched.
- `domainLookup.target(owner)`: a service keeps today's rule; a page is `pageHost(...)` when its region has a `pages_domain`, else `""`.
- `domainLookup.active(d)`: resolve the owner instead of the service; the namespace check compares the owner's namespace with `d.namespace`.
- `domainOwnerFromRequest(e, kind, role)` replaces `domainService`: it reads `services` or `pages` by `{id}`, checks access, and returns a `domainOwner`. Not found and no access are both `404 "<Noun> not found."`.
- `domainForAdmin`, `createDomain`, `deleteDomain`, `checkDomain`, `setDomainVerification`, `putDomainCertificate`, `automaticDomainCertificate`, `setDomainRedirect`: take the owner from the request and compare `d.<owner field>` with its id. The per-owner count and the redirect "others" query filter on the owner field.
- `createDomain`: the target check message for pages is "Custom domains need the region to offer Pages." The tombstone check and insert use `claimField()`.
- Messages that name the owner come from the owner, and the page variants never say "rename", because a page can't be renamed:

  | Where | Service (unchanged) | Page |
  |---|---|---|
  | Claimed target, `createDomain` and `saveDomainVerification` | "This service hostname was previously used for custom domains by another service. Rename this service before adding domains." | "This page address was previously used for custom domains by a deleted page. Create the page under another name to add domains." |
  | Per-owner cap | "A service can have up to 20 custom domains." | "A page can have up to 20 custom domains." |
  | Redirect needs verification, `setDomainRedirect` | "Verify this domain before redirecting the service hostname to it." | "Verify this domain before redirecting the page address to it." |
  | Not found | "Service not found." | "Page not found." |
- `lookupDomain` and `saveDomainVerification`: resolve the owner from the domain, and use its claim field.
- `domainCertificateCipher`: read the namespace from `d.namespace`; don't load the service. The key and AAD don't change, because a service domain's `namespace` equals its service's.
- `certificateConflict`: compare owners (`domainOwnerOf(other)` kind and id), and say "another service or page".
- `checkDomainHTTPS`: the edge address comes from the owner's region: `serviceRegionID` for a service, the page's `region` for a page.
- `bindDomains`: the `regions` case must know which field changed. A `services_domain` change resets only service domains in that region, with the service message; a `pages_domain` change resets only page domains whose page is in that region, with the page message. One combined `changed` flag would reset each kind on the other's change, with the wrong message. The `namespaces` case resets both kinds and picks the message per domain.
- `activity_requests.go:79`: `activityOperation` only recognizes the path prefixes `services`, `namespaces` and `volumes`, so the page domain routes would record nothing despite their `.logs(...)`. Add `"pages"` to that branch. The existing `childCollections["domain"]` handling then picks up the domain and its id, and the namespace comes from the page record. The C4 activity test depends on this.

Register the page routes in `platform.go` next to the service ones, with `pg := recordPath("pages", "id")` as the scope and the access levels and activity actions in the API table. Each handler gets the owner kind from a thin wrapper (`p.createPageDomain = func(e) { return p.createDomainFor(e, "page") }`), so the service handlers keep their signatures.

### C3. Snapshot and certificates (backend)

- `appendPageSites`: read the domains once (filter `page != ""`) and group them by page, rather than querying per page. For each page, add its active domains (sorted by hostname) to `PageSite.domains`, and set `redirect_host` when an active domain has `redirect_default`. Uploaded certificates without a conflict go into `snap.Certificates` restricted to the hostname, the same code as the service loop: move it into a helper both call.
- `certificateNeeds`: add active automatic page domains for pages in the edge's region.
- Edge wake-ups: `domains` is already a watched collection; confirm a page domain change bumps the snapshot revision with a test.

### C4. Tests (backend)

Mirror the service domain tests for a page: create, duplicate hostname across a service and a page, per-page cap, shared namespace limit, CNAME and TXT verification (fake resolver, as the service tests do), tombstone after delete-and-recreate of the same page name, namespace slug change resets CNAME and keeps TXT, `pages_domain` change resets, redirect toggling, uploaded certificate conflict between a page and a service, snapshot contents (`domains`, `redirect_host`, certificates), certificate needs, and activity (attribution and isolation, as `AGENTS.md` requires). Add the page endpoints to the route registry test and OpenAPI with `x-access-level`.

### C5. Proto and edge (kproxy)

- `proto/edge.proto`: `message PageDomain { string hostname = 1; string domain_id = 2; }`, and on `PageSite` `repeated PageDomain domains = 10; string redirect_host = 11;`. Copy the proto to the backend as the existing pages work did, and regenerate both.
- `state.rs`: validate each custom hostname with `validate_host` (no wildcard), require a non-empty `domain_id`, and refuse collisions with route hosts, other page hosts and the S3 domain. `redirect_host` must be one of the page's own custom hostnames. Index each custom hostname in `pages` to the same site, and keep a `HashMap<String, String>` from custom hostname to `domain_id`.
- `state.rs`: add `Config::page_domain(&self, host) -> Option<&str>`, the `domain_id` of a custom hostname, and nothing for a default host.
- `proxy.rs`: custom hostnames already match through `config.page(host)`. Two changes:
  - pass `&host` into `pages::serve`, whose signature (`serve(state, config, session, site, tls)`) has no host today;
  - in the plain-HTTP branch, when the host is the default page host and `redirect_host` is set, answer the `308` to `https://<redirect_host><path and query>` directly instead of the same-host HTTPS redirect, so it is one hop as for services. ACME HTTP-01 keeps passing through.
- `pages.rs`, at the top of `serve`, before the method check and before `available`:
  - if `config.page_domain(host)` is `Some(id)` and the path is exactly `/.well-known/angelbase/domain`, answer the probe;
  - if `redirect_host` is set and the host is the default page host (`<page_name>.<namespace_slug>.<pages_domain>`, compared lowercase), answer `308` to the redirect host with the original raw path and query.
- Tests: snapshot validation (collisions, redirect target not owned, empty id), probe answered only on custom hosts and even while unavailable, redirect only on the default host, a custom host serving the same files.

### C6. Console (frontend)

- `pb.ts`: `CustomDomain` gains `page?: string`.
- `components/service-domains.tsx` becomes owner-generic: `DomainsPanel({ owner: { kind: "service" | "page"; id: string; noun: string }, namespace, host })`. Build the API base as `/api/${kind === "service" ? "services" : "pages"}/${id}/domains`, filter the list on the owner field, and use `noun` in copy. Keep `ServiceDomains` as a wrapper so service callers don't change. `CustomDomainLinks` takes the owner too.
- `Page.tsx`: add `"domains"` to `pageTabs` with its label and icon, and a `TabsContent` for it. The route `/ns/$ns/pages/$page/$tab` already exists. The Overview tab's **Address** card renders `CustomDomainLinks` under the default address.
- `Pages.tsx`: the row address shows the redirect target when set. Load the namespace's page domains once for the list, filtered `namespace = {:ns} && page != ""`. The namespace filter is required: the list rule spans every namespace the user can read.

### C7. Docs

- `custom-domains.md`: say domains belong to a service or a page, and link here.
- `collections.md`: the new fields on `domains` and `domain_targets`.
- `pages.md`: move this section's status to built and note deviations, as the v1 notes do.
- User guide: a "Custom domains" section on the Pages guide, reusing the service guide's DNS steps.

### Verification and release

1. Backend, kproxy and console checks pass, with every existing service-domain test unchanged.
2. Deploy backend and kproxy together: an old edge ignores the new `PageSite` fields, so custom hostnames on pages just don't serve until the new edge is live, and nothing else changes.
3. On a deployment, add a domain to a test page with a CNAME, confirm it reaches **Ready**, serves the page's files over HTTPS, answers the probe, and that turning on the redirect sends the default page address there. Then try an uploaded certificate and a root domain with TXT.
