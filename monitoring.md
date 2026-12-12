# Logs & monitoring

The service page's Logs & monitoring tab shows a Grafana dashboard in an iframe. The service header and tab bar stay put, and the frame fills the rest of the page. Its console URL is `/ns/$ns/services/$service/monitoring`. Grafana runs on the monitoring host behind Caddy. The console opens the iframe with a signed dashboard URL, and Caddy authenticates it as the namespace's Grafana user.

## Pieces

- **Grafana** on `127.0.0.1:4000`, served by Caddy on separate embed and operator hosts. Operators sign in with OIDC on `angelmonitor.example.com`. The tenant iframe uses `angelbase-monitor.example.com`. `[auth.basic]` is for the backend. `[auth.proxy]` trusts `Remote-User` from `127.0.0.1`.
- **VictoriaMetrics** on `127.0.0.1:8428`, reachable only from the monitoring host.
- **A reference dashboard** in Grafana's main org (org 1). Its panels pick their datasource through a `datasource` variable and their service through `service_id`.
- **The backend**, which sets up Grafana per namespace, issues signed dashboard URLs to namespace readers, and verifies the JWT on embedded Grafana requests.

## Tenancy

Each namespace gets its own Grafana org, named `angelcloud-ns-<namespace id>`. The org holds:

- **A datasource** named `VictoriaMetrics` (type `prometheus`, URL `monitoring.datasource_url`) with the custom query parameter `extra_label=namespace_id=<namespace id>`. VictoriaMetrics adds that label filter to every query, so the org only sees its namespace's series. The backend finds it by name on every visit and updates it, or creates it if it's missing. Its uid isn't stored: the dashboard's `datasource` variable falls back to the org's only Prometheus datasource.
- **A datasource** named `VictoriaLogs` (type `victoriametrics-logs-datasource`, URL `logs.victorialogs_url`) with `multitenancyHeaders` `AccountID` set to the namespace's `logs_account_id` and `ProjectID` `0`. Both values are strings. The plugin adds those headers to every query, so the org only sees its tenant. It is not the default datasource. It is skipped when logging isn't configured, or when the namespace has no account yet. Tenant 0 is never attached. Grafana needs the VictoriaLogs plugin installed. Lines carry the stream field `source`. Edge access logs are `http`. A cell's stdout and stderr are `app`. A service's build output is `build`, in the same tenant, and the deployment card reads it back through the backend. Runtime template builds also use `source` `build`, but in account 0, which this org does not see.
- **A copy of the reference dashboard**, under the same uid.
- **One user**, `angelcloud-ns-<namespace id>`, a Viewer with this org as its default. Its password is random and thrown away. The login comes from the namespace id, so it isn't stored.

The org's id is kept in the namespace's `grafana_org_id`. Isolation comes from the datasource, not the dashboard.

## Flow

1. The console shows the tab when `GET /api/platform/info` returns a `monitoring_url`. When the tab opens, the console calls `GET /api/monitoring/services/{id}?theme=<theme>` with its normal PocketBase authorization header.
2. The backend checks that the user can read the service's namespace, then uses Grafana's admin API to ensure the org, datasources, dashboard copy and Viewer account are ready. It returns a direct dashboard URL with the user's time zone, selected service, theme, kiosk options and `token=<JWT>`. The console uses that URL as the iframe's `src`. Changing the theme or renewing the URL reloads the iframe.
3. Caddy sends the original request URI as `X-Angelcloud-Grafana-Url` and the browser's `Referer` as `X-Angelcloud-Grafana-Referrer` to `GET /api/monitoring/verify`. The backend takes the JWT from the request URL first. If that URL has no `token` parameter, it looks for the JWT in the same-origin referrer. A valid JWT for an existing Grafana namespace returns 200 with `Remote-User: angelcloud-ns-<namespace id>`. Verification failures return 401.
4. The JWT carries only the namespace ID and its expiry. It is valid for one hour, and the console renews it after 55 minutes while the tab is active. Namespace membership is checked on issuance. A URL issued before an individual loses access can still be used until it expires. Deleting the namespace invalidates its URLs immediately and starts cleanup of its Grafana org and user.

## CLI and MCP investigation

`abcli service observe <service>` starts an investigation using a 30-minute
window. It reads recent service deployments, CPU and memory summaries,
HTTP 5xx counts and examples, and recent app logs. Each upstream section
reports its own status, so a log-store outage does not hide metrics or turn
a failed request into an empty result. It never probes or wakes the service.

Use `abcli service logs <service>` or `abcli service metrics <service>` to
narrow the time window. Services are named directly within the selected
namespace. The API lives under `/api/namespaces/{id}/services/{service}`
and accepts namespace Read access, including MCP/OAuth. Agents run the same
commands through `run_abcli_read_command`, and `service-investigate` gives
them the workflow.

The backend queries VictoriaMetrics and VictoriaLogs directly using the same
configured URLs. It applies the namespace and service scope itself, never
accepts a raw query, and bounds time, response size, and concurrency. HTTP
samples expose method, path (no query string), and status, not IPs or headers.
This read-only API does not generate namespace activity events or replace the
Grafana embed.

## Configuration

Set these keys in `platform_config` with scope `global`.

| Key | Example |
|---|---|
| `monitoring.grafana_url` | `"http://127.0.0.1:4000"` |
| `monitoring.grafana_user` | `"admin"` |
| `monitoring.grafana_password` | `"<admin password>"` |
| `monitoring.datasource_url` | `"http://127.0.0.1:8428"` (as Grafana reaches it) |
| `monitoring.dashboard_uid` | `"leddgpb"` |
| `monitoring.public_url` | `"https://angelbase-monitor.example.com"`. Also what shows the tab in the console |
| `monitoring.jwt_secret` | Generate a dedicated key with `openssl rand -hex 32` and save the result as a JSON string. Rotating it invalidates all issued URLs |

Runners don't get `monitoring.*` keys in their snapshot, and changing one doesn't bump the revision.

The backend reaches Grafana at `monitoring.grafana_url`, so it runs on the monitoring host (or reaches it over WireGuard with Grafana listening there).

## Caddy

```caddyfile
angelbase-monitor.example.com {
	header {
		>Content-Security-Policy "frame-ancestors https://angelbase.example;"
		>Referrer-Policy same-origin
	}

	log {
		format filter {
			request>uri query {
				delete token
			}
			request>headers>Referer delete
			request>headers>X-Angelcloud-Grafana-Url delete
			request>headers>X-Angelcloud-Grafana-Referrer delete
		}
	}

	# Only the backend's verify answer may name the Grafana user.
	request_header -Remote-User
	request_header -X-Grafana-Role

	@protected not {
		method GET HEAD
		path /public/*
	}
	route {
		header @protected >Cache-Control no-store
		forward_auth @protected 127.0.0.1:3000 {
			uri /api/monitoring/verify
			header_up X-Angelcloud-Grafana-Url {orig_uri}
			header_up X-Angelcloud-Grafana-Referrer {header.Referer}
			copy_headers Remote-User
		}
		uri query -token
		reverse_proxy 127.0.0.1:4000 {
			header_up -Referer
			header_up -Cookie
			header_up -Authorization
			header_up -X-Grafana-Org-Id
			header_up -X-Angelcloud-Grafana-Url
			header_up -X-Angelcloud-Grafana-Referrer
			header_up -X-Forwarded-Uri
			header_down -Set-Cookie
		}
	}
}
```

If a shared snippet sets `X-Frame-Options`, remove it in this site (`header -X-Frame-Options`). Browsers refuse the frame otherwise, whatever `frame-ancestors` says.

Caddy strips client-supplied identity and role headers. The backend makes each tenant user a Viewer of its own org. Grafana's public assets under `/public/` may load without the dashboard referrer, so only GET and HEAD requests there bypass verification. All other embed traffic requires a valid JWT.

## Grafana

```ini
[security]
allow_embedding = true

[auth.proxy]
enabled = true
header_name = Remote-User
header_property = username
auto_sign_up = true
whitelist = 127.0.0.1
enable_login_token = false

[auth.basic]
enabled = true
```

## S3 object payload

Each runner's `/metrics` scrape exposes `angelcloud_s3_receive_bytes_total` and `angelcloud_s3_transmit_bytes_total`. The backend's `/metrics` serves only `angelcloud_service_cells`. Receive is decoded object bytes forwarded from the client to a volume. Transmit is decoded object bytes written from a volume to the client. Labels are `namespace_id`, `volume_id`, and `volume`. Partial transfers, and transfers that fail afterwards, stay counted. Server-side copies, metadata calls, the file browser, and protocol overhead do not.

A namespace datasource already adds `extra_label=namespace_id=<namespace id>`, so a tenant query only sees that namespace. Sum the S3 payload counters across runner instances. Use `increase` and `rate` so a runner restart does not look like a traffic spike.

Received payload during the selected interval:

```promql
sum by (volume_id, volume) (
  increase(angelcloud_s3_receive_bytes_total[$__range])
)
```

Transmitted payload during the selected interval:

```promql
sum by (volume_id, volume) (
  increase(angelcloud_s3_transmit_bytes_total[$__range])
)
```

Current receive and transmit bytes per second:

```promql
sum by (volume_id, volume) (
  rate(angelcloud_s3_receive_bytes_total[5m])
)
```

```promql
sum by (volume_id, volume) (
  rate(angelcloud_s3_transmit_bytes_total[5m])
)
```

Combined object payload in both directions during the last 24 hours:

```promql
sum(increase(angelcloud_s3_receive_bytes_total[24h]))
+
sum(increase(angelcloud_s3_transmit_bytes_total[24h]))
```

Receive and transmit bits per second, as separate Grafana series:

```promql
8 * sum(rate(angelcloud_s3_receive_bytes_total[5m]))
```

```promql
8 * sum(rate(angelcloud_s3_transmit_bytes_total[5m]))
```

## Volume export traffic

Runners expose two counters per volume, labeled `namespace_id`, `volume_id`, and `destination` (`google_drive`):

- `angelcloud_volume_export_archived_bytes_total`: uncompressed file bytes archived, every attempt included.
- `angelcloud_volume_export_transmit_bytes_total`: compressed archive bytes the destination acknowledged, the actual egress.

They are process-local and not used for billing; billing reads `volume_backups.archived_bytes`. Egress during the selected interval:

```promql
sum by (volume_id) (
  increase(angelcloud_volume_export_transmit_bytes_total[$__range])
)
```

## Things to check

- **Browser referrers.** Grafana HTTP calls that omit `token` depend on the browser keeping the dashboard URL in its same-origin `Referer`. Changes to the dashboard URL or features that omit the referrer can break authentication for those requests.
- **URL handling.** Treat the dashboard URL and its referrer as bearer credentials until expiry. Caddy filters the JWT out of logs and strips it before proxying to Grafana. Apply equivalent redaction to any other logging layer in front of Caddy.
- **What a Viewer can reach.** A Viewer may query its org's datasources, which includes Grafana's datasource proxy and resource endpoints. Confirm `extra_label` holds on the metrics ones, and protect VictoriaMetrics' admin endpoints (`-deleteAuthKey`, or vmauth in front). The logs datasource adds `AccountID` itself. A viewer cannot point it at another tenant.
- **The reference dashboard** must pick its datasource only through the `datasource` variable, in panels and in query variables such as `service_id`. A main-org datasource uid written in anywhere else breaks in every tenant org with "Datasource <uid> was not found". Keep each tenant org at exactly one Prometheus datasource, or the variable's fallback may pick the wrong one.
