# kproxy

The angelbase edge is a stateless Rust process. The backend owns desired state,
certificate issuance and renewal, ACME accounts and challenges, and encrypted TLS
storage. The proxy holds its current configuration, keys, connection pools and
upstream health only in memory. The console and its edge configuration controls
use typed service traffic profiles; legacy Caddy `edge_configs` payloads stay inert. See [Service public traffic](service-traffic.md).

## Control connection

The typed `angelcloud.edge.v1.Edge` gRPC service shares the existing backend gRPC
listener with runners. It has independent edge credentials: an operator provisions
at least 32 random bytes in `KPROXY_TOKEN`, and saves the SHA-256 hex digest in the
edge's hidden `token_hash`. Any edge record whose `token_hash` matches the bearer
token authenticates; the removed `driver` field is not checked.
A runner credential cannot access the edge service. Plaintext is the default: a bare `host:port` or `http://` selects plaintext gRPC,
including private/WireGuard addresses, and `https://` opts into verified TLS. The
backend address defaults to `http://127.0.0.1:7443`. SSH tunnels can be used for tests.

Each edge belongs to one region (`edges.region`) and its snapshot holds only that
region's web services, cells, custom domains, service routes, S3 buckets and
page sites, on the region's services, S3 and pages domains. An edge without a region gets no snapshot
("the edge has no region"). See [regions.md](regions.md#edges).

`Watch` sends a complete snapshot with a content-derived SHA-256 revision. The
revision includes routes, trust policy and certificate material. No private
material is included in status reports or errors. The backend rechecks
credentials throughout the watch and sends a heartbeat snapshot at least every 30
seconds. The client doubles the reconnect interval from one second up to 30 seconds.
Each attempt waits between 75% and 100% of that interval to spread reconnects
across edges. Applying a valid snapshot resets the interval to one second.

The edge asks for a protocol version in `WatchRequest`:

- **Protocol 2** (current kproxy): each certificate in the snapshot is its names
  and a hex SHA-256 of the certificate PEM, a NUL byte and the key PEM. kproxy keeps
  parsed certificates by that hash and asks `GetCertificates` for the ones it
  doesn't hold, at most 64 per call. The backend serves only hashes in that edge's
  current snapshot. An unchanged certificate is sent and parsed once, so the
  snapshot stays small however many certificates exist.
- **Protocol 1**: each certificate's PEM and key are in every snapshot. The backend
  still serves it, so it can be deployed before kproxy.

The proxy validates addresses, route structure, tenant identity and storage routes
before atomically replacing its current snapshot. Each request retains its
original snapshot while in flight. A rejected update leaves the last valid
configuration active. A certificate that can't be fetched, can't be loaded, or
doesn't cover its names is skipped on its own, and the rest of the snapshot
applies. `Report` acknowledges the revision and lists skipped certificate names,
or reports a sanitized rejection. The backend compares the revision with the one
that edge's watch stream last sent, without rendering again.
`edges.applied_config`, `last_contact` and `last_error` expose that state to
operators. Skipped certificates appear in `last_error` as "Certificates not
loaded: ...".

kproxy looks up routes and certificates in maps built when a snapshot applies: one
by exact host and one by the suffix a one-label wildcard covers, both ignoring
case. The first matching route in snapshot order wins, as before.

A running proxy continues serving during a backend outage. A restarted process
has no configuration to recover locally and stays unready until the backend
supplies a snapshot. Bootstrap settings and its authentication credential are
operator-managed environment values, not runtime state written by the proxy.

## Routing and protocols

`edges.console_upstream` is removed by migration. kproxy does not proxy
console/API or S3 requests to the backend. Console/API hosting stays separate. Opted-in S3 namespaces use the dedicated direct-runner
path described in [s3.md](s3.md); it does not restore backend HTTP proxying.

TCP listeners provide HTTP/1.1 and HTTPS with HTTP/2. UDP provides HTTP/3 using
Quinn and h3. Since Pingora does not directly accept HTTP/3 streams, that transport
streams through a separate loopback-only Pingora listener. A random per-process
credential authenticates the bridge; the public listener ignores all bridge
metadata. The bridge preserves the original peer address, HTTP version and TLS
metadata for policies and logs. The bridge reads upload frames from the QUIC
stream as its HTTP client requests them, including trailers. Finishing a response
early cancels the remaining upload. HTTP/3 early data is disabled. Ordinary WebSockets use HTTP/1.1 upgrade;
gRPC uses HTTP/2. Extended CONNECT/WebSockets over HTTP/3 are not implemented.

Request `Cookie` fields are coalesced in order using the exact `; ` delimiter
before forwarding to HTTP/1 upstreams and before the HTTP/3 bridge makes its
HTTP/1 request. Cookie values are not decoded, parsed or deduplicated. This is
required by [RFC 9113 §8.2.3](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.2.3)
and [RFC 9114 §4.2.1](https://www.rfc-editor.org/rfc/rfc9114.html#section-4.2.1).
Forwarding split fields separately caused PHP/WordPress to see only the first
cookie field and reject login when its test cookie appeared later. Response
`Set-Cookie` fields must remain separate; request coalescing never changes them.
Credential/cookie log redaction applies before and after normalization.

Regression checks cover HTTP/1.1, HTTP/2 and HTTP/3 against a real proxy process,
multiple response cookies and log redaction. The former proxy binary fails the
single-field assertion; the fixed binary must pass it on all transports. This
change requires rebuilding/deploying kproxy and restarting the edge service,
without an application/runtime/base or runner update.

### Key exchange

Every listener prefers the hybrid post-quantum group `X25519MLKEM768` and falls
back to classical groups. Only key exchange is post-quantum; certificates and
signatures are unchanged. See the [plan](kproxy-post-quantum-plan.md) for the
reasoning.

- **TCP** uses base OpenSSL with the group list
  `X25519MLKEM768:SecP256r1MLKEM768 / X25519:secp256r1:secp384r1`, set in code so
  `openssl.cnf` can't change it. The server picks in its own order: a client that
  supports a hybrid group but sent only a classical key share is asked to retry
  with the hybrid one. kproxy refuses to start if OpenSSL rejects the list, which
  happens before OpenSSL 3.5 or without ML-KEM. TLS 1.2 uses the classical groups;
  with an ECDSA certificate, its curve must be among the client's groups.
- **HTTP/3** and outbound rustls clients (control connection, CrowdSec) use the
  `aws-lc-rs` provider. The HTTP/3 server follows the client's preference order,
  so browsers that list `X25519MLKEM768` first get it, and classical clients get
  `X25519` without a retry.

TCP access logs record the group as `request.tls.key_exchange_group`. HTTP/3
records don't include it, because Quinn does not expose it. `aws-lc-rs` also signs
with P-256, P-384, P-521, RSA and Ed25519 certificate keys; a key type it can't
use, such as Ed448, is skipped like any other certificate kproxy can't load (see Control connection).

`Alt-Svc` is advertised only after the QUIC listener starts. It uses the configured
QUIC port, which must be reachable by clients (UDP 443 in production). The bridge
adds a loopback hop; this is an explicit initial tradeoff, not a claim of native
Pingora HTTP/3 support or a demonstrated performance improvement over Caddy.

Host/path routes retain current exact/prefix, strip-path and redirect semantics.
Prefix matching respects path segment boundaries. On a strip-path prefix route,
the bare path (`/api`) answers 308 to `/api/`, keeping the query, and the target
receives `/`. Domain ownership probes precede
application path routes. Private services are excluded. Additional ports may
belong only to the source service; other services expose their primary port.
Upstream ports come from deployed releases, not the service's latest desired
configuration. Old and new ready cells can serve together during a rollout.

Each snapshot resolves routes to pools of parsed upstream addresses. Pools share
active counts and connection health by address across refreshes. The edge picks
a cell with the fewest active requests and rotates the starting point to break
ties. S3 lookups use indexes by namespace slug and bucket name, namespace ID
and bucket name for copies, and volume ID for Pages.

Upstreams use a two-second connection timeout, bounded
connection-establishment failover and a ten-second passive-failure cooldown after
three connection failures. A request is never automatically replayed after it has
been sent upstream. Read/write timeouts are 60 seconds; idle upstream connections
expire after 90 seconds. Graceful shutdown has a finite drain deadline.

### Probes through the edge

The backend checks services through the edge of the service's region, the way a
visitor reaches them: the service probe, the favicon fetch, and the HTTPS
readiness checks of custom domains and uploaded certificates. Each dials
`<private_address>:443` of an edge in that region, falling back to `127.0.0.1:443`
when no edge there has a private address.

## Built-in behavior

* Overwrite `X-Real-IP` and `X-Forwarded-For` with the resolved client IP, and set
  `X-Forwarded-Proto`, `X-Forwarded-Host` and trusted service identity headers.
  Incoming client headers cannot override routing/log identity.
* Trust forwarded client IPs only from configured CIDRs. Walk forwarding chains
  from right to left and stop at the first untrusted address. Trust configuration
  is stored on `edges.trusted_proxy_cidrs` and `client_ip_headers`. Production
  lists Cloudflare's published ranges there by hand, with `CF-Connecting-IP`.
* Set `Forwarded: for=<client>;proto=<scheme>;host="<host>"`, matching the
  `X-Forwarded-*` headers. From a peer outside `trusted_proxy_cidrs`, remove the
  other headers a client could use to claim an address: `True-Client-IP`,
  `CF-Connecting-IP`, `CF-Connecting-IPv6`, `CF-IPCountry`, `CF-Visitor`, `CF-Ray`,
  `X-Client-IP`, `X-Cluster-Client-IP`, `Fastly-Client-IP`,
  `X-Original-Forwarded-For`, `X-Forwarded-Prefix`, `X-Forwarded-Port` and
  `X-Forwarded-Server`. From a trusted peer, keep Cloudflare's headers so apps
  behind Cloudflare keep working, with `CF-Connecting-IP` set to the resolved
  client IP, and remove the rest.
* On a route with a `client_ip_header` (the service's runtime's
  `runtimes.client_ip_header`, for example `CF-Connecting-IP` for apps written
  for Cloudflare such as workerd), also set that header to the resolved client
  IP from any peer, overwriting what the client sent. Empty sets none, leaving
  `X-Real-IP` and `X-Forwarded-For`; a name that isn't a valid header is
  ignored.
* Keep access log lines bounded: each header value is cut at 2 KiB and the URI at
  8 KiB, at most 64 headers are logged each way, and a record still over 256 KiB
  is written without headers and with `"truncated": true`.
* A dedicated thread writes access logs to stdout in batches. The queue holds up
  to 4096 records and 16 MiB of serialized payload. If either limit is reached,
  the edge drops the incoming log record and increments `kproxy_log_dropped_total`.
  A failed batch write or flush increments `kproxy_log_write_errors_total`.
  Shutdown allows two seconds for the writer to finish after request workers
  stop. S3 mutation activity uses the separate collector socket.
* Refuse S3 `?delete` and multipart-complete requests without a SigV4
  `Authorization` header or presigned query before reading their body (403), and
  without a `Content-Length` (411). Their bodies, at most 8 MiB, are counted twice
  against a 64 MiB budget shared by all such requests; a request that can't get
  its share within a second gets 503 SlowDown.
* Set `Server: angelcloud`, `X-Powered-By: internet`, and
  `X-Content-Type-Options: nosniff`; remove response `Via`.
* On HTTPS, set `Strict-Transport-Security: max-age=15768000; preload`.
* Negotiate compression using client quality values, breaking ties in order
  Zstandard, Brotli, gzip. Respect explicit exclusions and `no-transform`.
  Existing encodings, partial responses, event streams and unknown-length
  streaming responses are passed through rather than buffered/recompressed.
* On served hosts, answer the exact `/.well-known/secret.txt` path with the supplied
  text artwork, status 200 and UTF-8 plain text.

`kproxy/html/4xx.html`, `403.html`, and `5xx.html` are normal editable HTML files embedded at
build time. Unknown hosts return the 404 page; a host under a pages domain with no
page returns `html/page-missing.html`, and page path misses use `html/page-404.html`. Missing upstreams and proxy-generated
502/503/504 errors use the unavailable page. Service CrowdSec/AppSec denials use
the branded 403 page with `Cache-Control: no-store`. An application's own error response
passes through unchanged. The text artwork is `html/secret.txt`. Existing backend
legacy edge-page HTML settings are retained for reference only and are not consumed by kproxy.

## Certificates

The backend uses CertMagic as a library, with a database-backed storage interface;
no Caddy process manages certificates for kproxy. All ACME storage values,
including certificates, private keys, accounts and challenge state, are encrypted
in the operator-only `kproxy_assets` collection.

A namespace's TLS cipher is derived from its wrapped namespace key using a separate
HKDF purpose (`angelcloud/certificates/v1`). Authenticated encryption binds each
asset to its namespace and storage path. Platform-owned assets use a separate key
derived from the platform key. Namespace keys never leave the backend. Proxies
receive only the certificate/key pairs assigned to their snapshot, over the
protected control connection, and keep them in memory.

Uploaded certificates must use a key kproxy can load: RSA of 2048 to 8192 bits,
ECDSA on P-256 or P-384, or Ed25519. Other keys, such as P-521, are refused at
upload. A stored upload from before that check, with such a key, is left out of
snapshots and its domain needs attention. Decrypted uploads are cached by domain
and update time, so a render doesn't decrypt them again. Only certificate files in
`kproxy_assets` (`.crt` and `.key`, paired S3 certificates and imported ones)
wake edges. ACME accounts, locks and challenge entries don't.

Uploaded domain chains and private keys migrate transactionally from the old
platform encryption to namespace encryption. The `ns1:` marker distinguishes the
new format. A corrupt legacy value aborts the migration. Read paths support legacy
values for migration fixtures, but new writes use namespace encryption. Expiry,
fingerprint, issuer and covered-name metadata remain queryable without decryption.

### Which certificates are issued

The backend works out each edge's certificates from what exists in the database
in the edge's region (`certificateNeeds` in `certificate_needs.go`). An edge without
a region needs none. Running cells, runner contact and
the rendered snapshot don't change the list. Issuing, delivery to kproxy, HTTP-01
answers and `edge-configure-kproxy` all read the same list.

| Certificate | Issued when | Names | Challenge |
| --- | --- | --- | --- |
| Services | The namespace has at least one `web` service in the edge's region | `*.<slug>.<services_domain>` of the region | DNS-01 |
| S3 | The namespace has at least one volume in the edge's region with `s3` on, not being deleted, and is in `storage.direct_namespaces` | `<slug>.<s3_domain>` and `*.<slug>.<s3_domain>` of the region, one certificate | DNS-01 |
| Pages | The namespace has at least one page in the edge's region and the region has a `pages_domain` | `*.<slug>.<pages_domain>` of the region | DNS-01 |
| Custom domain | The domain is active, its service or page is in the edge's region, and its certificate isn't uploaded | The hostname | HTTP-01 |

A new namespace has no certificate. Worker services and volumes without S3 need
none.

Platform names (under a region's `services_domain`, `s3_domain` or `pages_domain`) are
DNS-01 only and never fall back to HTTP-01. An edge without `dns_provider` gets none, and the
backend logs this once. `GetACMEChallenge` answers only for custom domains of
services and pages.

DNS-01 uses the Cloudflare provider and the JSON string in global
`platform_config` key `edge.cloudflare_api_token`. There is one token for the
whole platform: it must be able to edit DNS in the zones that hold every region's
services and S3 domains. The old
`dns_token_env` edge field is ignored. An upgrade imports an existing
`CLOUDFLARE_API_TOKEN` once if the global key is unset, without replacing an
operator-supplied token. Tokens never enter runner configuration or proxy
snapshots. Custom domains use a separate HTTP-01 issuer in the same encrypted
storage scope, and need no credentials for the customer's DNS zone.

### When the worker runs

The worker checks the list every 5 seconds. A change runs a pass right away. A
change is a new web service or S3 volume, a domain setting, or an edge's DNS
provider. Otherwise a pass runs once a minute and renews what is due. Four
certificates are issued at a time. A failing name waits 5 minutes before its
next try, doubling up to a day, and this wait resets on restart.

To move a region to new domains, change its `services_domain` or `s3_domain` in
`regions`. A restart isn't required, but one also works. The first pass
issues every certificate under the new domains. Storing one wakes the edges, and
kproxy fetches it with the next snapshot. Names under the old domains are no longer served, so
plan the switch for when the new certificates can be issued.

Renewal stops for certificates no longer on the list, and obsolete issuer
configurations are discarded. Once a day, stored certificates that no edge needs
and that have expired are deleted. One still valid is kept, so a namespace that
gets a web service again soon reuses it. ACME accounts are kept.

### HTTP-01 and the CA

HTTP-01 is answered by kproxy before application routing using an authenticated
`GetACMEChallenge` gRPC lookup. The backend validates the edge, the hostname
against the edge's HTTP-01 list, the token and an active HTTP-01 challenge, then
returns only the key authorization. No backend HTTP upstream or public backend
challenge endpoint is involved. Responses are not cached. A missing or expired
challenge returns 404, and a lookup failure returns 503, with a three-second
deadline. Set `edge.acme_ca` in global platform config for a staging or private
ACME server. Otherwise CertMagic's public CA default applies. Public-CA issuance is
not attempted for internal subjects.

Existing platform certificate/key file settings are imported once into encrypted
backend storage when a kproxy edge first renders. They no longer become file paths
on the proxy. Keeping those file paths set does not stop issuance for service and
custom hostnames. Uploaded domain certificates retain per-host selection even if a
certificate covers additional names.

The initial certificate manager assumes one backend process per database. Its
issuance locks are process-local; multiple independently active backend processes
would require distributed locking before being supported. Certificate management
is a backend background activity and does not create namespace activity entries.
The existing user certificate API keeps its activity semantics and redaction.

## Logs and operations

The stdout stream follows Caddy's JSON access-log shape and units: timestamp,
request object, header arrays, response headers, duration in seconds, response
size, status and TLS metadata. Sensitive credential/cookie headers are redacted.
HTTP/3 records identify their original protocol and peer, not the loopback hop.
Trusted top-level namespace/service fields and the canonical string
`logs_account_id` preserve existing VictoriaLogs tenant routing. Unknown-host and
unmatched traffic uses tenant `"0"`.

The FreeBSD supervisor redirects stdout to `kproxy-access.log` and stderr to
`kproxy.log`. `kproxy-logs-ingest` tails the former; its durable spool is
outside the proxy. The proxy itself has no durable log queue. Collection and log
retention are operator responsibilities.

Loopback admin endpoints are `/healthz`, `/readyz`, and `/metrics`. Readiness needs
a valid snapshot and an operational QUIC listener. Status shows the current
revision. Prometheus metrics use the `kproxy_` prefix and fixed series without
host, path, tenant or bucket labels.

* `requests_total`, `responses_total` by status class, `active_requests` and the
  `request_duration_seconds` histogram cover the request pipeline.
* `active_upstream_connections` counts busy service connections, excluding idle
  pooled sockets. `active_http3_connections` counts open HTTP/3 sessions.
  `upstream_connect_failures_total` and `upstream_retries_total` track failover.
* `ready`, `http3_ready`, `storage_ready`, `control_connected` and
  `snapshot_age_seconds` distinguish listener health from control and S3 state.
  Snapshot age appears after the first accepted snapshot.
* `s3_request_body_bytes_total` and `s3_response_body_bytes_total` measure HTTP
  body bytes on S3 routes, including XML and errors. Use runner counters for
  object payload totals.
* Compare `log_queue_records` and `log_queue_bytes` with `log_queue_capacity_records`
  and `log_queue_capacity_bytes`. Watch both log error counters described above.

## Cutover

1. Back up the backend database and platform key. Apply backend migrations and
   configure edge credentials.
2. Build kproxy on a separate builder or cross-compile for the target FreeBSD architecture, and test on alternate TCP/UDP
   ports. The HTML files are compiled assets; changing them requires rebuilding.
3. Configure backend certificate management and verify certificate delivery,
   routing, logs, streaming and control-plane outage behavior.
4. Start kproxy on TCP 80/443 and UDP 443, register the edge in its region, and
   point the collector at its access log. No UI flags or banners change.
5. Rollback is redeploying the previous kproxy binary. The Caddy driver and
   renderer no longer exist; uploaded certificates were migrated into
   namespace-encrypted backend storage, and the backend can decrypt them.

The supplied playbook validates the existing `angelcloud edge` PF block and keeps
TCP 80/443 and UDP 443 open. It does not load PF or alter SSH/VPN policy. No
production cutover is performed by tests.

## Verification record

Local and FreeBSD 15.1 ARM64 checks cover protocol authentication and revocation,
release-port rendering, ignored edge configurations, encrypted storage, TLS asset
migration/rollback, scope retirement, and a real proxy process serving HTTP/1.1,
HTTP/2, HTTP/3, WebSockets, streaming, compression, live route changes, unavailable
pages, redacted access logs and continued traffic during a backend outage.
A private in-process Pebble CA exercises an actual ACME order, encrypted account
and certificate persistence, and certificate recovery from database storage.
The test CA accepts validation without public DNS; public CA/DNS-01 validation
still belongs in the pre-cutover staging checks.

Rust formatting, Clippy, unit tests, Go vet and the Ansible syntax check pass.
The broad backend suite retains the two failures reproduced on the unchanged
backend revision: `TestBranchCopiesCompiled` and `TestCompiledService`. The tests do not perform a cutover or change service configuration.

## Reference deployment

kproxy was deployed to a FreeBSD amd64 host. Database migrations and TLS import were rehearsed against a protected database copy with its matching platform key. Namespace wildcard certificates and ACME accounts were imported into encrypted backend storage, and uploaded custom-domain certificates were migrated to namespace encryption. The Cloudflare credential is read from `edge.cloudflare_api_token` in global platform configuration.

Checks covered public HTTPS/HTTP2, HTTP/3, IPv4/IPv6 listeners, redirects with paths and queries, headers, and the embedded response. The collector was renamed, the old access log reached its checkpoint before stopping, and the durable queue moved intact. A marked request was confirmed in the correct VictoriaLogs tenant.
