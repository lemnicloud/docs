# Custom domains

Web services have a **Custom Domains** tab. Namespace readers can view bindings; verified namespace admins can add, check, and remove them. The default service URL stays available. Workers and private services do not expose this tab.

## Connect a subdomain

1. Add an exact hostname such as `app.example.com` in the service's Custom Domains tab.
2. Set its CNAME to the service hostname shown in the console, for example `hello.acme.angelapps.example`. Some DNS providers expect just `app` in the Name field.
3. Choose how ownership is verified (see below). With the default CNAME verification, disable proxying and CNAME flattening for this record. A/AAAA records pointing to the edge do not establish ownership. Apex domains and wildcard domains are not supported.
4. Click **Check DNS**. Checks are limited to one per binding per 30 seconds. The backend also checks pending bindings periodically.
5. After verification, Caddy receives the route and obtains a public certificate, or serves the uploaded one. The status becomes **Ready** only after the backend validates the certificate and reads the binding's marker from the local edge over HTTPS.

## Verification methods

Ownership verification and HTTPS are separate settings. The CNAME is always the routing target.

- **CNAME** (default): the CNAME must resolve directly to the service hostname. A DNS proxy hides the CNAME, so this method needs DNS-only mode.
- **TXT**: set `_angelcloud.app.example.com TXT "<token>"`. The console shows the token, which is unique per binding. Use this when a proxy such as Cloudflare sits in front of the domain: verify with TXT, then turn proxying on. Periodic checks look at the TXT record, so a hidden CNAME does not disable the domain. Keep the TXT record in place.

Switching methods clears verification. The domain stops routing until the new record is checked. A TXT-verified domain stays verified when the service is renamed, because the token proves ownership on its own. Requests still route by Host header to this service.

## HTTPS certificates

- **Automatic** (default): Caddy obtains and renews a public certificate on demand. DNS must point directly to the edge.
- **Uploaded**: upload a PEM certificate (leaf first, then any intermediates) and its unencrypted PEM private key. It can come from anywhere, for example a commercial CA, an externally managed Let's Encrypt certificate, or a Cloudflare Origin certificate.

The certificate must cover the domain's hostname, directly or with a wildcard. It may list other names, but no IP addresses. The private key must match the certificate, because Caddy refuses the whole edge config over a mismatched pair. Nothing else is checked: trust, chain and validity dates are up to the user. Uploading a certificate is never proof of ownership: the domain still needs its DNS verification.

Caddy serves a loaded certificate for any hostname it lists, unless that hostname has its own policy. So no listed name (DNS names, and the common name, which Caddy also indexes) may cover a platform hostname (the services domain or the console host) or a hostname another service has verified. The upload is refused if it does. The check runs again on every edge update: if another service later verifies a hostname that an uploaded wildcard covers, the upload stops loading and its domain shows **Needs attention** until it is replaced with a narrower certificate. Other names of the same service are allowed.

Each uploaded hostname also gets a TLS connection policy that selects only its own certificate, by a per-domain tag. When a domain is removed or its certificate replaced, Caddy drops the old certificate from memory on the next config load.

Uploaded certificates are not renewed. The console shows issuer, name and expiry, and warns from 30 days before expiry. **Replace certificate** uploads a new pair. **Switch to automatic HTTPS** deletes the stored pair.

Readiness for an uploaded certificate pins its SHA-256 fingerprint: the edge must serve exactly that leaf for the hostname, along with the binding's marker. Trust and dates are not checked.

### Key storage

The private key is encrypted with AES-256-GCM before it is saved. The domain ID is bound as additional data. The certificate and encrypted key are hidden fields that no API response returns. The wrapping key is `domain-certificate.key` in the backend's data directory (mode 0600), created on first upload. It is not stored in the database, so a database copy alone does not expose private keys. **Back up this file with the data directory.** Without it, stored keys cannot be decrypted and every uploaded certificate must be uploaded again.

The backend sends the decrypted pair to Caddy inline (`tls.certificates.load_pem`) over the loopback admin API, tagged `angelcloud-domain-<id>`. A TLS connection policy per hostname selects only that tag. Caddy keeps the pair in memory and in its autosaved config (`autosave.json` in Caddy's config directory), next to its own ACME keys. Protect that directory like Caddy's certificate storage. Caddy's automatic HTTPS skips uploaded hostnames, and the permission endpoint refuses them, so Caddy never issues a certificate for them.

Statuses are **Waiting for DNS**, **Configuring HTTPS**, **Ready**, and **Needs attention**. Readiness refers to the domain route and HTTPS, not application health: a stopped service still returns its usual 503 on the custom domain.

A service can have up to 20 bindings. A newly added, never-verified binding expires after seven days. A previously verified binding remains assigned until explicitly removed, including after DNS failures or service renames.

## Redirect the service hostname

A verified domain has the option **Redirect the service hostname to this domain**. It is off by default. When a verified admin turns it on, the edge answers every request to the default service hostname with a `308 Permanent Redirect` to `https://<custom domain>` plus the original path and query. The redirect applies on ports 80 and 443. The service's other custom domains keep serving the application.

Only one domain per service can be the redirect target. Turning it on for one domain turns it off for the others. The domain must be verified when the option is turned on. If the domain later loses verification (for example after the 24-hour DNS grace period), the edge stops redirecting and the service hostname serves the application again until the domain verifies. Removing the domain removes the redirect.

Browsers cache permanent redirects. Turning the option off takes effect on the edge at once, but visitors who already followed the redirect may keep going to the custom domain until their cache expires.

## Edge setup

The current implementation assumes the existing single-host topology: the backend and Caddy share a host, Caddy listens on 443, and the public DNS points directly to that edge. With automatic HTTPS, customer DNS needs to reach the edge on ports 80 and 443 for ACME validation. A domain with an uploaded certificate can sit behind a proxy instead. No customer DNS-provider credentials are required.

Set global `platform_config` key `edge.tls_ask_url` to the backend's reachable permission endpoint, for example `http://127.0.0.1:3000/internal/tls/ask`. This is required even when the edge uses wildcard DNS certificates or certificate files for platform hostnames. The API refuses new domain bindings until it is configured.

Custom hostnames have their own public ACME on-demand policy. It is composed with the platform wildcard policy, loaded certificate files, or development internal-CA policy; it never inherits platform DNS credentials or the internal issuer. Caddy handles certificate renewal. Its permission endpoint accepts only current verified web-service bindings using automatic HTTPS (and existing platform service hostnames). Removing a binding denies future issuance and removes its route; it does not revoke or erase previously issued certificates.

The backend probes `127.0.0.1:443`, using the custom hostname for SNI and the Host header, and requires a trusted certificate (or the pinned uploaded certificate) plus the binding's exact response at `/.well-known/angelcloud-domain`. This reserved path is served by Caddy, not the application. The probe does not follow redirects or connect to arbitrary customer-controlled addresses. All matched requests, including the readiness path, retain the service's access-log identity. Application requests retain the same upstreams and health checks.

## Lifecycle and ownership

The CNAME must resolve canonically to the displayed service hostname. Use a platform service hostname that resolves to A/AAAA records rather than another CNAME; chained aliases that resolve beyond the service hostname cannot pass this check.

The backend retains a private `domain_targets` tombstone mapping each service hostname used for domain claims to the service record ID. Tombstones survive deletion. A different service cannot reuse that hostname for custom-domain verification; rename the new service to get a fresh target. This prevents a recreated service from inheriting ownership via dangling customer CNAMEs. Removing a custom-domain binding does not release the target reservation.

A service name, namespace slug, or services-domain change invalidates CNAME verification. Update the CNAME to the new target and check again. TXT verification is kept. Changes away from the web service type also invalidate bindings. Service deletion cascades to its domain bindings.

Pending DNS is checked approximately every five minutes; verified DNS hourly. Failed checks show **Needs attention**. Existing routes survive DNS failures for up to 24 hours from the first failed check, then are disabled until DNS verifies again. HTTPS readiness is checked approximately every minute while configuring and every five minutes while ready. Checks are sequential and bounded by timeouts, so intervals can be longer with many domains. Edge updates use the existing reconciler independently of these probes.

## API

| Endpoint | Permission | Behavior |
|---|---|---|
| `GET /api/collections/domains/records?filter=...` | Namespace reader | List bindings using the PocketBase API |
| `POST /api/services/{id}/domains` | Verified namespace admin | Add `{ "hostname": "app.example.com" }` |
| `POST /api/services/{id}/domains/{domain}/check` | Verified namespace admin | Check the CNAME or TXT record, then return the current binding |
| `PUT /api/services/{id}/domains/{domain}/verification` | Verified namespace admin | `{ "method": "cname" }` or `{ "method": "txt" }`. Clears verification when the method changes |
| `PUT /api/services/{id}/domains/{domain}/redirect` | Verified namespace admin | `{ "enabled": true }` redirects the service hostname to this verified domain and turns it off for the service's other domains. `{ "enabled": false }` turns it off |
| `PUT /api/services/{id}/domains/{domain}/certificate` | Approved namespace admin | Upload `{ "certificate": "<PEM chain>", "private_key": "<PEM>" }`, at most 32 KiB each. A namespace can have 10 uploaded certificates and 100 custom domains |
| `DELETE /api/services/{id}/domains/{domain}/certificate` | Verified namespace admin | Delete the uploaded pair and switch to automatic HTTPS |
| `DELETE /api/services/{id}/domains/{domain}` | Verified namespace admin | Remove a binding |

The records API does not permit user mutations. Hostnames are normalized to lowercase IDNA ASCII and globally unique; verification, status, timestamps and target reservations are backend-controlled.

## Validation and rollout

Backend tests cover authorization, namespace isolation, hostname normalization, CNAME matching, DNS grace/recovery, stale verification results, renames, target reuse, expiration, removal, mixed TLS policies, HTTPS readiness validation, TXT verification, certificate name coverage, overlapping-certificate refusal, key encryption, and the rendered uploaded-certificate config. To also validate generated configurations with a local Caddy binary (mixed TLS policies, and an uploaded certificate loaded with its per-hostname selection policy):

```sh
ANGEL_CADDY_TEST_BINARY=/absolute/path/to/caddy go test ./internal/platform -run TestDomainCaddyValidation
```

Deploy the backend and console together using `deploy.md`; the migration runs on backend startup. Before production use, test a controlled real DNS subdomain through CNAME propagation and public ACME issuance. Local automated tests do not prove DNS reachability or live certificate issuance. Also test an uploaded certificate and a TXT-verified domain behind a proxy. Multi-host edge probing, apex domains, and wildcard customer hostnames require additional work.
