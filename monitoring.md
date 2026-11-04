# Logs & monitoring

The service page's Logs & monitoring tab shows a Grafana dashboard in an iframe. The service header and tab bar stay put, and the frame fills the rest of the page. Its URL is `/ns/$ns/services/$service/monitoring`. Grafana runs on the monitoring host behind Caddy. Users never sign in to Grafana themselves. The backend signs them in as their namespace's Grafana user.

## Pieces

- **Grafana** on `127.0.0.1:4000`, served by Caddy at the monitoring host (for example `angelmonitor.lemniskett.moe`). Operators sign in with OIDC. `[auth.basic]` is on for the backend only (Caddy refuses Basic auth from outside). `[auth.proxy]` trusts `Remote-User` from `127.0.0.1`.
- **VictoriaMetrics** on `127.0.0.1:8428`, reachable only from the monitoring host.
- **A reference dashboard** in Grafana's main org (org 1). Its panels pick their datasource through a `datasource` variable and their service through `service_id`.
- **The backend**, which sets up Grafana per namespace and validates the PocketBase token on every Grafana request.

## Tenancy

Each namespace gets its own Grafana org, named `angelcloud-ns-<namespace id>`. The org holds:

- **A datasource** named `VictoriaMetrics` (type `prometheus`, URL `monitoring.datasource_url`) with the custom query parameter `extra_label=namespace_id=<namespace id>`. VictoriaMetrics adds that label filter to every query, so the org only sees its namespace's series. The backend finds it by name on every visit and updates it, or creates it if it's missing. Its uid isn't stored: the dashboard's `datasource` variable falls back to the org's only Prometheus datasource.
- **A datasource** named `VictoriaLogs` (type `victoriametrics-logs-datasource`, URL `logs.victorialogs_url`) with `multitenancyHeaders` `AccountID` set to the namespace's `logs_account_id` and `ProjectID` `0`. Both values are strings. The plugin adds those headers to every query, so the org only sees its tenant. It is not the default datasource. It is skipped when logging isn't configured, or when the namespace has no account yet. Tenant 0 is never attached. Grafana needs the VictoriaLogs plugin installed. Lines carry the stream field `source`. Edge access logs are `http`. A cell's stdout and stderr are `app`. A service's build output is `build`, in the same tenant, and the deployment card reads it back through the backend. Runtime template builds also use `source` `build`, but in account 0, which this org does not see.
- **A copy of the reference dashboard**, under the same uid.
- **One user**, `angelcloud-ns-<namespace id>`, a Viewer with this org as its default. Its password is random and thrown away. The login comes from the namespace id, so it isn't stored.

The org's id is kept in the namespace's `grafana_org_id`. Isolation comes from the datasource, not the dashboard.

## Flow

1. The console shows the tab when `GET /api/platform/info` returns a `monitoring_url`. The tab holds an iframe and a hidden form. The form posts `token=<PocketBase token>` and `theme=light` or `theme=dark` (the console's current theme, form encoded) into the frame, to `<monitoring_url>/angelcloud/<service id>`. Switching the console's theme posts the form again.
2. Caddy rewrites that to the backend's `POST /api/monitoring/services/{id}`. The backend:
   1. checks the token, and that the user reads the service's namespace. Otherwise 403.
   2. sets up Grafana with the admin's Basic auth. Every step is get-or-create, so a failed run is finished by the next one:
      - **Org.** A stored `grafana_org_id` counts only if that org still exists with the namespace's name. Otherwise the org is created (or found by name).
      - **Datasources.** The backend finds `VictoriaMetrics` and `VictoriaLogs` by name and updates each to match the config, or creates the one that's missing.
      - **Dashboard.** The backend reads the reference dashboard from org 1 and the copy from the tenant org, drops `id` and `version` from both, and compares the rest. It posts the reference with `overwrite: true` only when the copy is missing or different, so the copy's history grows only when the reference changes.
      - **User.** Created when missing, made a Viewer of the org (or set back to Viewer), and switched to the org.
      Setup runs one at a time, so two first visits don't both create an org.
   3. copies the PocketBase auth token into the legacy-named `angelcloud_grafana_session` HttpOnly cookie and the namespace id into `angelcloud_grafana_namespace`. The namespace cookie is only context; it is not trusted for authorization.
   4. answers 303 to `/d/<dashboard uid>/angelcloud-service?orgId=<org>&var-service_id=<service id>&from=now-1h&to=now&timezone=browser&kiosk&_dash.hideLinks&refresh=1m&theme=<theme>`.
3. Every following request from the frame carries both cookies. Caddy asks the backend's `GET /api/monitoring/verify` first. It validates the PocketBase token, loads the namespace named by the context cookie, and checks the authenticated user still reads it. It answers 200 with `Remote-User: angelcloud-ns-<namespace id>`, or 401 with both cookies cleared, so the next request goes to the normal OIDC login. There is no separate monitoring lifetime; access expires with the PocketBase token.
4. Deleting a namespace deletes its Grafana org and user. A failure there is logged and doesn't block the delete.

## Configuration

`platform_config`, scope `global`. The backend needs the first five. Without them it answers 404 to the form post.

| Key | Example |
|---|---|
| `monitoring.grafana_url` | `"http://127.0.0.1:4000"` |
| `monitoring.grafana_user` | `"admin"` |
| `monitoring.grafana_password` | `"<admin password>"` |
| `monitoring.datasource_url` | `"http://127.0.0.1:8428"` (as Grafana reaches it) |
| `monitoring.dashboard_uid` | `"leddgpb"` |
| `monitoring.public_url` | `"https://angelmonitor.lemniskett.moe"`. Also what shows the tab in the console |

Runners don't get `monitoring.*` keys in their watch snapshot, and changing one doesn't bump the revision.

The backend reaches Grafana at `monitoring.grafana_url`, so it runs on the monitoring host (or reaches it over WireGuard with Grafana listening there).

## Caddy

```caddyfile
angelmonitor.lemniskett.moe {
	# The console's origin may frame Grafana.
	header Content-Security-Policy "frame-ancestors 'self' https://angelcloud.lemniskett.moe;"

	# Only the backend's verify answer may name the Grafana user.
	request_header -Remote-User
	request_header -X-Grafana-Role

	# Grafana's Basic auth is for the backend on 127.0.0.1 only.
	@basic header_regexp Authorization ^(?i)basic\s
	respond @basic 403

	@open {
		method POST
		path_regexp svc ^/angelcloud/([a-z0-9]+)$
	}
	handle @open {
		rewrite * /api/monitoring/services/{re.svc.1}
		reverse_proxy 127.0.0.1:3000
	}

	@session header_regexp Cookie (^|;\s*)angelcloud_grafana_session=
	handle @session {
		forward_auth 127.0.0.1:3000 {
			uri /api/monitoring/verify
			copy_headers Remote-User
		}
		reverse_proxy 127.0.0.1:4000
	}

	# No session: operators, through OIDC.
	handle {
		reverse_proxy 127.0.0.1:4000
	}
}
```

If a shared snippet sets `X-Frame-Options`, remove it in this site (`header -X-Frame-Options`). Browsers refuse the frame otherwise, whatever `frame-ancestors` says.

Caddy doesn't set `X-Grafana-Role`. Grafana applies the auth proxy's Role header to the auto-assign org (org 1 by default), not to the user's own org. A tenant user who got Viewer in org 1 could query its datasource, which has no `extra_label`. The backend already makes each tenant user a Viewer of its own org.

## Grafana

```ini
[security]
allow_embedding = true
# Only when the console isn't on the same site as the monitoring host:
# cookie_samesite = none

[auth.proxy]
enabled = true
header_name = Remote-User
header_property = username
auto_sign_up = true
whitelist = 127.0.0.1

[auth.basic]
enabled = true
```

## Things to check

- **Cookies in the frame.** `angelcloud_grafana_session`, `angelcloud_grafana_namespace`, and Grafana's own session cookie are set inside an iframe. That works when the console and the monitoring host share a site (both under `lemniskett.moe`). Across sites it needs `SameSite=None`, and Safari blocks it anyway.
- **What a Viewer can reach.** A Viewer may query its org's datasources, which includes Grafana's datasource proxy and resource endpoints. Confirm `extra_label` holds on the metrics ones, and protect VictoriaMetrics' admin endpoints (`-deleteAuthKey`, or vmauth in front). The logs datasource adds `AccountID` itself. A viewer cannot point it at another tenant.
- **The reference dashboard** must pick its datasource only through the `datasource` variable, in panels and in query variables such as `service_id`. A main-org datasource uid written in anywhere else breaks in every tenant org with "Datasource <uid> was not found". Keep each tenant org at exactly one Prometheus datasource, or the variable's fallback may pick the wrong one.
