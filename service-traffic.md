# Service public traffic

Public Traffic is an operator-defined catalog of typed HTTP profiles. Namespace
writers select profiles for each public web service; selections apply through
edge snapshots without a service redeploy. The first native capabilities are
CrowdSec IP reputation and CrowdSec AppSec allow/block inspection.

## Catalog and selection

The migration creates **CrowdSec IP protection** and **CrowdSec AppSec**, both off
by default. Operators can create additional profiles in PocketBase's
`edge_configs` collection. Profiles retain names, descriptions, Lucide icons,
`default_enabled`, and `hidden`. Secrets and endpoint URLs are not profile options.

`kind` is `crowdsec_ip`, `appsec`, `anubis`, or `legacy` (an empty historical value also
means legacy). `config` is a strict options object. CrowdSec profiles use:

```json
{
  "failure_action": "allow",
  "body_limit_bytes": 65536,
  "timeout_ms": 200,
  "oversize_action": "reject"
}
```

CrowdSec defaults are shown above. Body limits are 1–65536 bytes; inspection timeouts are
10–5000 milliseconds. Failure actions are `allow` and `block`; oversized-body
actions are `reject` and `headers_only`. Body/timeout options affect AppSec only.
When both CrowdSec profiles are selected, the stricter failure action wins.
Anubis uses `{"mode":"forward_auth"}` and always fails closed, independently
of the CrowdSec fallback.

Only one profile per capability can be selected. Choosing another profile of the
same kind replaces that selection in the UI. Defaults attach to new public web
services. A newly created default attaches to existing public web services that
have no profile of that kind; explicit choices are preserved. Changing the
default flag later does not change existing selections. Legacy defaults do not
attach to new services. Native defaults require support on all configured edges.

`GET /api/services/{id}/traffic-configs` authorizes namespace readers and returns
`items`, all selected IDs, and `can_write`. Items contain only ID, name,
description, icon, kind, hidden, selected, available, and reason. Hidden metadata
allows the UI to preserve selections and replace a same-kind hidden profile;
hidden profiles are not rendered as cards. Unsupported unselected legacy
references are omitted. Selected legacy references are shown as unavailable and
can be removed, but cannot be newly enabled. The raw operator payload is never
returned by this endpoint.

Service selection remains `PATCH /api/collections/services/records/{id}` with
`edge_configs`. Existing namespace writer/approval checks and the atomic
`service.updated` activity event apply. Unknown options, incompatible selections,
and missing edge capabilities are rejected. The catalog GET emits no activity.

## Edge setup and rollout

Configure protected kproxy environment variables:

```text
KPROXY_CROWDSEC_LAPI=http://127.0.0.1:8080
KPROXY_CROWDSEC_APPSEC=http://127.0.0.1:7422/
KPROXY_CROWDSEC_KEY=<operator-provisioned bouncer API key>
KPROXY_CROWDSEC_POLL_SECONDS=10
KPROXY_APPSEC_CONCURRENCY=64
```

The key is the bouncer key accepted by CrowdSec LAPI and AppSec. It stays in the
root-owned edge environment; it never enters the backend database, snapshots,
catalog, application requests, or access logs. Either endpoint can be omitted
to disable that capability. Endpoints accept HTTP or verified HTTPS, have no URL
credentials/query/fragment, and never follow redirects. Poll periods are 1–300
seconds; concurrent inspections are bounded to 1–1024.

Deploy the backend/console and updated kproxy before enabling profiles. Kproxy
advertises locally configured capabilities in authenticated Watch requests.
For a service, availability requires support on every configured authenticated
edge in the service's region; for default profiles, which attach to services in
any region, on every edge platform-wide. See [regions.md](regions.md#on-demand). Backend
and proxy reject snapshots that require unsupported capabilities, so downgrading
the proxy cannot silently ignore enabled security policy. Older proxies continue
to work when no native policy is selected.

Availability means implementation/operator configuration, not live upstream
health. Runtime errors use the selected fallback; kproxy's loopback status
includes configured capabilities and security block/error counters.

## Enforcement and limits

Only service HTTP routes are protected, including path routes, additional ports,
and custom domains. Policy belongs to the public ingress service even when a
path routes to another service. S3, backend/control connections, ACME challenges,
and generated domain probes are outside this integration. HTTP/3 crosses the
existing authenticated bridge and uses the same enforcement pipeline.

IP decisions are polled with an initial full sync followed by deltas. Independent
IDs and expirations are retained, including overlapping bans. IPv4/IPv6 address
and CIDR lookups use immutable in-memory indexes without expanding ranges.
Expired bans do not match. An unexpired cached ban is enforced during an outage;
a missing/stale decision cache uses the failure action after three poll periods.
Only ban decisions are enforced; LAPI captcha/custom decisions are outside scope.

AppSec receives trusted client IP, original host/method/URI/HTTP version,
headers, and inspected body using CrowdSec's HTTP protocol. Client-supplied
CrowdSec metadata is overwritten for inspection and stripped before application
forwarding. Authentication headers/cookies are available to the trusted
inspection service but remain redacted in access logs.

Known-length bodies within the configured limit are buffered before upstream
contact, inspected, and replayed unchanged using Pingora's bounded retry buffer.
This is intentionally capped at its 64 KiB capacity. Body reads have a five-second
deadline. Oversized or unknown-length bodies return 413 with `reject`; with
`headers_only`, body bytes remain streaming and only headers/metadata are
inspected. This choice must be deliberate for large/chunked uploads. Responses
continue streaming. WebSockets are inspected at the HTTP handshake only.

IP bans and AppSec denial return 403 with the branded forbidden page from
`kproxy/html/403.html` and `Cache-Control: no-store`. Edit that file and rebuild
kproxy to customize the page. HEAD requests return its headers without a body;
application-generated 403 responses pass through unchanged.
Captcha/bot challenge verdicts are also blocked;
interactive challenge pages are not implemented. AppSec authentication/server
errors, malformed success responses, timeout, and inspection-capacity exhaustion use
`failure_action`: allow forwarding or return 503. No global lock or backend
database transaction is held while inspecting a request. Logs add a safe
`security` outcome, never request bodies, keys, or AppSec response payloads.

## Validation

Backend tests cover catalog isolation/redaction, capability validation, legacy
removal, profile conflicts, defaults, activity, and compiled route policy.
The real proxy integration covers dynamic enable/disable, IP decisions,
AppSec allow/block/errors, exact body replay through HTTP/1, HTTP/2, and HTTP/3,
oversized upload policies, ACME exemption, and credential/body log redaction.
Rust tests additionally cover overlapping IPv4/IPv6 bans, expiration, and delta
deletion. No production rules or profiles are automatically enabled.

## Anubis bot protection

Anubis uses an `edge_configs` profile with kind `anubis`, config `{"mode":"forward_auth"}` and
`default_enabled: false`. It is listed and selected through the existing generic
Public Traffic catalog and cards; no Anubis-specific frontend code is needed.
There is no service `anubis_enabled` setting. The migration transfers any enabled
legacy booleans into profile selections before removing the field.
The backend compiles the selection onto all non-platform routes for the source
service, including its default hostname, active custom domains and path routes.
Branches copy the existing `edge_configs` relation. Service record mutations use
existing transactional activity coverage and record `edge_configs` as a changed
field; no challenge cookies, request bodies or authentication subrequests enter
namespace activity. The Anubis profile has no fail-open option.

The shared instance is configured on kproxy with `KPROXY_ANUBIS_ADDRESS`, default
`127.0.0.1:8923`. Use Anubis subrequest mode (`-target=`, no `PUBLIC_URL`) with
`CHALLENGE: 200` and `DENY: 403`. See the [ingress configuration and request
contract](https://github.com/lemnicloud/kproxy/blob/master/README.md#anubis-forward-authentication). Anubis is independent
of CrowdSec: a successful check continues through the existing protections.
Platform routes precede protection and S3 remains excluded.
