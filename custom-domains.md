# Custom domains

A domain belongs to one owner: a web service or a page. Web services have a **Custom Domains** tab. Namespace readers can view bindings; approved namespace admins can add, check, and remove them. The default service URL stays available. Workers and private services do not expose this tab. Pages have the same tab, with the page's own address as the CNAME target; see [pages.md](pages.md#custom-domains).

## Connect a subdomain

1. Add an exact hostname such as `app.example.com` in the service's Custom Domains tab.
2. Set its CNAME to the service hostname shown in the console, for example `hello.acme.angelapps.example`. The target is the service's hostname in its region, under that region's services domain (see [regions.md](regions.md#domains)). Some DNS providers expect just `app` in the Name field.
3. Choose how ownership is verified (see below). With the default CNAME verification, disable proxying and CNAME flattening for this record. A/AAAA records pointing to the edge do not establish ownership. Wildcard domains are not supported. For a root domain, see below.
4. Click **Check DNS**. Checks are limited to one per binding per 30 seconds. The backend also checks pending bindings periodically.
5. After verification, the region's edge receives the route and the backend obtains a public certificate through it, or serves the uploaded one. The status becomes **Ready** only after the backend validates the certificate and reads the binding's marker from the edge of the service's region over HTTPS.

## Connect a root domain

A root domain (apex), such as `example.com`, works too. The backend treats a hostname as a root domain when it is the registrable domain under a public suffix (`example.com`, `example.co.uk`). A public suffix itself, like `co.uk` or `github.io`, is refused.

A root domain can't hold a CNAME, because a CNAME can't sit beside the SOA and NS records every zone has at its root. So:

1. Add `example.com` in the service's Custom Domains tab.
2. Point it at the service hostname with **CNAME flattening**: Cloudflare flattens a CNAME at the root automatically, and other providers offer an **ALIAS** or **ANAME** record that does the same. The provider looks up the service hostname and answers queries for `example.com` with its addresses. The console labels this record **CNAME / ALIAS**.
3. Add `_angelbase.example.com TXT "<token>"`. A root domain is always verified with TXT: flattening hides the CNAME, so DNS never shows it to the backend. CNAME verification can't be chosen for one, and the API refuses a switch to it.
4. Click **Check DNS**. The rest is the same as for a subdomain: the route, the certificate and the readiness check.

Automatic HTTPS needs the flattened record to answer with the edge's own addresses, so keep any proxy off for it. Behind a proxy, use an uploaded certificate, as for a subdomain. A provider without flattening, ALIAS or ANAME can't point a root domain here: point `www.example.com` here instead, and redirect the root to it at the provider.

## Verification methods

Ownership verification and HTTPS are separate settings. The CNAME is always the routing target.

- **CNAME** (default): the CNAME must resolve directly to the service hostname. A DNS proxy hides the CNAME, so this method needs DNS-only mode.
- **TXT**: set `_angelbase.app.example.com TXT "<token>"`. The console shows the token, which is unique per binding. Use this when a proxy such as Cloudflare sits in front of the domain: verify with TXT, then turn proxying on. Periodic checks look at the TXT record, so a hidden CNAME does not disable the domain. Keep the TXT record in place.

Switching methods clears verification. The domain stops routing until the new record is checked. A TXT-verified domain stays verified when the service is renamed, because the token proves ownership on its own. Requests still route by Host header to this service.

## HTTPS certificates

- **Automatic** (default): the backend obtains and renews a public certificate over HTTP-01 through the region's edge. DNS must point directly to the edge.
- **Uploaded**: upload a PEM certificate (leaf first, then any intermediates) and its unencrypted PEM private key. It can come from anywhere, for example a commercial CA, an externally managed Let's Encrypt certificate, or a Cloudflare Origin certificate.

The certificate must cover the domain's hostname, directly or with a wildcard. It may list other names, but no IP addresses. The private key must match the certificate; the upload is refused otherwise. Nothing else is checked: trust, chain and validity dates are up to the user. Uploading a certificate is never proof of ownership: the domain still needs its DNS verification.

An uploaded certificate is served only for its own domain's hostname. Its other listed names still matter for conflicts: no listed name (DNS names, and the common name) may cover a platform hostname (any region's services, S3 or pages domain, the console host or the monitoring host) or an active hostname of another service or page. The upload is refused if it does. The check runs again on every edge update: if another owner later verifies a hostname that an uploaded wildcard covers, the upload stops loading and its domain shows **Needs attention** until it is replaced with a narrower certificate. Other names of the same owner are allowed.

The snapshot entry for an uploaded pair lists only the domain's hostname, so the edge selects it only for that host. When a domain is removed or its certificate replaced, the next snapshot no longer includes the old pair, and kproxy drops it from memory.

Uploaded certificates are not renewed. The console shows issuer, name and expiry, and warns from 30 days before expiry. **Replace certificate** uploads a new pair. **Switch to automatic HTTPS** deletes the stored pair.

Readiness for an uploaded certificate pins its SHA-256 fingerprint: the edge must serve exactly that leaf for the hostname, along with the binding's marker. Trust and dates are not checked.

### Key storage

The private key is encrypted with AES-256-GCM before it is saved. The domain ID is bound as additional data. The certificate and encrypted key are hidden fields that no API response returns. The encryption key is derived with HKDF-SHA256 from `platform.key`, which sits beside the backend's data directory (mode 0600). It is not stored in the database or in deploy backups, so a database copy alone does not expose private keys. **Keep a copy of this file off the host.** Without it, stored keys cannot be decrypted, and the backend refuses to start until the file is restored. See [encryption.md](encryption.md#platform-key).

The backend sends the decrypted pair in the edge snapshot, restricted to the domain's hostname. kproxy holds it in memory with the rest of the snapshot and never writes it to disk; it is gone after a restart until the next snapshot arrives. Uploaded hostnames are skipped by automatic issuance, so no certificate is requested for them.

Statuses are **Waiting for DNS**, **Configuring HTTPS**, **Ready**, and **Needs attention**. Readiness refers to the domain route and HTTPS, not application health: a stopped service still returns its usual 503 on the custom domain.

A service can have up to 20 bindings. A newly added, never-verified binding expires after seven days. A previously verified binding remains assigned until explicitly removed, including after DNS failures or service renames.

## Redirect the service hostname

A verified domain has the option **Redirect the service hostname to this domain**. It is off by default. When a verified admin turns it on, the edge answers every request to the default service hostname with a `308 Permanent Redirect` to `https://<custom domain>` plus the original path and query. The redirect applies on ports 80 and 443. The service's other custom domains keep serving the application.

Only one domain per service can be the redirect target. Turning it on for one domain turns it off for the others. The domain must be verified when the option is turned on. If the domain later loses verification (for example after the 24-hour DNS grace period), the edge stops redirecting and the service hostname serves the application again until the domain verifies. Removing the domain removes the redirect.

Browsers cache permanent redirects. Turning the option off takes effect on the edge at once, but visitors who already followed the redirect may keep going to the custom domain until their cache expires.

## Edge setup

Each region has its own kproxy edge, and the public DNS points directly to the edge of the service's region. With automatic HTTPS, customer DNS needs to reach that edge on ports 80 and 443 for HTTP-01 validation. A domain with an uploaded certificate can sit behind a proxy instead. No customer DNS-provider credentials are required.

With regions, each custom domain is served only by the edges of its service's region, and its CNAME target resolves to that region's edge. When a tier change moves the service to another region, the route moves to the new region's edge at once: a CNAME-verified domain goes back to pending, and a TXT-verified one stays verified but needs its CNAME updated before traffic reaches the new edge.

Set global `platform_config` key `edge.tls_ask_url` to a non-empty value, for example the backend's base URL. The API refuses new domain bindings and automatic HTTPS until it is configured. It is a legacy guard: the backend does not serve that path, and edge certificates arrive in the snapshot instead.

The backend obtains and renews automatic certificates with CertMagic over HTTP-01, through the region's edge. kproxy answers `/.well-known/acme-challenge/<token>` by asking the backend for the key authorization; the backend returns it only for a current verified binding using automatic HTTPS (or an existing platform service hostname). Removing a binding stops future issuance and removes its route; it does not revoke or erase previously issued certificates.

The backend probes the edge of the service's region at `<edges.private_address>:443`, or `127.0.0.1:443` when no edge in that region has a private address, using the custom hostname for SNI and the Host header, and requires a trusted certificate (or the pinned uploaded certificate) plus the binding's exact response at `/.well-known/angelbase/domain`. This reserved path is served by kproxy, not the application. The probe does not follow redirects or connect to arbitrary customer-controlled addresses. All matched requests, including the readiness path, retain the service's access-log identity. Application requests retain the same upstreams and health checks.

## Lifecycle and ownership

The CNAME must resolve canonically to the displayed service hostname. Use a platform service hostname that resolves to A/AAAA records rather than another CNAME; chained aliases that resolve beyond the service hostname cannot pass this check.

The backend retains a private `domain_targets` tombstone mapping each service hostname used for domain claims to the service record ID. Tombstones survive deletion. A different service cannot reuse that hostname for custom-domain verification; rename the new service to get a fresh target. This prevents a recreated service from inheriting ownership via dangling customer CNAMEs. Removing a custom-domain binding does not release the target reservation.

A service name or namespace slug change, a tier change that moves the service to another region, or a change to its region's `services_domain` invalidates CNAME verification: the domain goes back to pending with "The service hostname changed. Update the CNAME and check DNS again." Update the CNAME to the new target and check again. TXT verification is kept. Changes away from the web service type also invalidate bindings. Service deletion cascades to its domain bindings.

Pending DNS is checked approximately every five minutes; verified DNS hourly. Failed checks show **Needs attention**. Existing routes survive DNS failures for up to 24 hours from the first failed check, then are disabled until DNS verifies again. HTTPS readiness is checked approximately every minute while configuring and every five minutes while ready. Checks are sequential and bounded by timeouts, so intervals can be longer with many domains. Edge updates use the existing reconciler independently of these probes.

## API

| Endpoint | Permission | Behavior |
|---|---|---|
| `GET /api/collections/domains/records?filter=...` | Namespace reader | List bindings using the PocketBase API |
| `POST /api/services/{id}/domains` | Approved namespace admin | Add `{ "hostname": "app.example.com" }` |
| `POST /api/services/{id}/domains/{domain}/check` | Approved namespace admin | Check the CNAME or TXT record, then return the current binding |
| `PUT /api/services/{id}/domains/{domain}/verification` | Approved namespace admin | `{ "method": "cname" }` or `{ "method": "txt" }`. Clears verification when the method changes |
| `PUT /api/services/{id}/domains/{domain}/redirect` | Approved namespace admin | `{ "enabled": true }` redirects the service hostname to this verified domain and turns it off for the service's other domains. `{ "enabled": false }` turns it off |
| `PUT /api/services/{id}/domains/{domain}/certificate` | Approved namespace admin | Upload `{ "certificate": "<PEM chain>", "private_key": "<PEM>" }`, at most 32 KiB each. A namespace can have 10 uploaded certificates and 100 custom domains |
| `DELETE /api/services/{id}/domains/{domain}/certificate` | Approved namespace admin | Delete the uploaded pair and switch to automatic HTTPS |
| `DELETE /api/services/{id}/domains/{domain}` | Approved namespace admin | Remove a binding |

The records API does not permit user mutations. Hostnames are normalized to lowercase IDNA ASCII and globally unique; verification, status, timestamps and target reservations are backend-controlled.

## Validation and rollout

Backend tests cover authorization, namespace isolation, hostname normalization, CNAME matching, DNS grace/recovery, stale verification results, renames, target reuse, expiration, removal, HTTPS readiness validation, TXT verification, certificate name coverage, overlapping-certificate refusal, and key encryption. kproxy's tests cover the snapshot, certificate selection, the readiness probe and ACME challenge handling. Deploy the backend and console together using `deploy.md`; the migration runs on backend startup. Before going live, test a controlled real DNS subdomain through CNAME propagation and public ACME issuance. Local automated tests do not prove DNS reachability or live certificate issuance. Also test an uploaded certificate and a TXT-verified domain behind a proxy. Wildcard customer hostnames require additional work. Test a root domain with a provider that flattens CNAMEs, too.
