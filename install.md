# Install from scratch

How to set up angelcloud on a single FreeBSD host, with the backend, Caddy and a runner on one machine, as on the dev VM. Multiple hosts need WireGuard between them, which isn't built yet.

This guide was put together from the repositories and the dev VM's configuration; it hasn't been run end to end on a fresh host yet.

## Requirements

- FreeBSD 15 with ZFS (`zroot`).
- DNS pointing at the host for service URLs, one record per namespace: `*.<namespace slug>.<services domain>`, for example `*.acme.apps.example.com`. A single `*.apps.example.com` record does not answer service names. For testing, sslip.io works without any DNS setup (`<name>.<namespace slug>.192-168-64-10.sslip.io`).
- On the build machine: Go and Node, with the `backend` and `runner` repositories side by side (the runner imports the backend's API package).

On a host managed with per-service Ansible playbooks under `/data/srv/apps`, each component has one: `backend/deploy/angelcloud-backend.service/`, `load-balancer/deploy/angelcloud-caddy.service/`, `runner/deploy/angelcloud-runner.service/` and `log-ingest/deploy/angelcloud-caddy-vlogs.service/`. They replace steps 2 to 4 and 6. Their READMEs say what each needs in its folder first. Run them in this order: backend, Caddy, runner, then the access log collector.

## 1. Build

On the build machine. Use `GOARCH=amd64` for x86 hosts and `arm64` for ARM.

```sh
(cd backend && GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o angelcloud-backend .)
(cd runner && GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o angelcloud-runner .)
(cd log-ingest && GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o caddy-vlogs ./cmd/caddy-vlogs)
(cd frontend && npm ci && npm run build)
```

Copy the binaries, `frontend/dist/`, and the `backend`, `runner`, `load-balancer` and `log-ingest` repositories to the host.

## 2. Prepare the host

```sh
pkg install git caddy
```

Then follow steps 1 to 4 of the runner's README (`runner/README.md`): kernel and sysctls, networking and pf (set `ext_if` in `pf.conf`), the cell DNS resolver, and storage. Reboot.

## 3. Backend and console

```sh
install -m 0755 angelcloud-backend /usr/local/bin/
install -m 0555 backend/rc.d/angelcloud_backend /usr/local/etc/rc.d/
install -d /usr/local/www/angelcloud/console
cp -R frontend/dist/ /usr/local/www/angelcloud/console/
sysrc angelcloud_backend_enable=YES
service angelcloud_backend start
angelcloud-backend superuser upsert angelkawaii@example.com '<a strong password>' --dir /var/db/angelcloud/pb
```

The landing page is at `http://<host>:3000/`. The console is at `http://<host>:3000/app/`. PocketBase is at `http://<host>:3000/_/`.

The backend listens on plain HTTP on all interfaces by default (`angelcloud_backend_http="0.0.0.0:3000"`). Restrict it, or put it behind TLS, before using it for anything real.

## 4. Caddy

```sh
install -m 0555 load-balancer/rc.d/angelcloud_caddy /usr/local/etc/rc.d/
install -d /usr/local/etc/angelcloud
install -m 0644 load-balancer/etc/caddy-bootstrap.json /usr/local/etc/angelcloud/
sysrc angelcloud_caddy_enable=YES
service angelcloud_caddy start
```

Leave the package's own `caddy_enable` off. Caddy's admin API listens on `127.0.0.1:2019` only; the backend pushes its whole config there.

On a host managed with per-service Ansible playbooks under `/data/srv/apps`, use `load-balancer/deploy/angelcloud-caddy.service/` instead: copy the folder there and run its `ansible.yaml`. It builds Caddy with `xcaddy` into the folder, installs the same rc.d service, and logs to `/data/log/angelcloud/`.

After Caddy is writing `caddy-access.log`, install the collector the same way from `log-ingest/deploy/angelcloud-caddy-vlogs.service/`. Copy a FreeBSD `caddy-vlogs` binary into that folder's `bin/` first. The playbook writes the config and starts `angelcloud_caddy_vlogs`. See [deploy.md](deploy.md) and [log-ingest.md](log-ingest.md).

### Certificates

For real certificates, see the load-balancer README ("Certificates"): a wildcard through your DNS provider (`tls_dns_provider`) when clients reach the edge directly, or certificate files behind a proxy.

### Behind Cloudflare's proxy

When Cloudflare proxies the services domain (and the edge only accepts Cloudflare's addresses), set on the edge record:

- `tls_certificate`, `tls_key`: a Cloudflare origin certificate listing each `*.<namespace slug>.<services domain>` in use, plus the console hostname, saved on the host. `*.<services domain>` does not cover service hostnames.
- `trusted_proxies`: Cloudflare's IPv4 and IPv6 ranges; `client_ip_header`: `CF-Connecting-IP`.
- `console_upstream`: `127.0.0.1:3000`, plus `console.host` in `platform_config` (for example `"console.<services domain>"`), so the console is served through the edge.

Then restrict the backend to loopback (`angelcloud_backend_http="127.0.0.1:3000"`).

## 5. Platform settings

In the dashboard, as the superuser:

| Collection | Create |
|---|---|
| `platform_config` | `services.domain` = `"apps.example.com"` and `edge.tls_ask_url` = `"http://127.0.0.1:3000/internal/tls/ask"`, both with scope `global`; values are JSON strings. Set `logs.victorialogs_url` to the VictoriaLogs HTTP base URL, for example `"http://127.0.0.1:9428"`, to enable runner ingestion and the Grafana logs datasource. Optional: `namespaces.user_creation` (`false` to stop users creating shared namespaces, then `namespace_creator` on a user who still may) and `namespaces.limit_cpu`, `namespaces.limit_memory_mb`, `namespaces.limit_storage_mb`, `namespaces.limit_networks` and `namespaces.limit_repo_mb`, the default limits of every namespace (plain numbers, for example `2`, `4096`, `10240`, `1` and `10240`); see [namespaces.md](namespaces.md) |
| `edges` | A name and `admin_url` = `http://127.0.0.1:2019` |
| `runner_pools` | `name` and overcommit ratios (above 1 oversells; for memory that means cells can end up in swap) |
| `tier_groups` | At least one per pool: `name`, the pool, and the `display_name` and `description` users see on its card |
| `tiers` | The tiers for each group: its `group`, CPU, memory, process and open-file limits, optional disk throttles (`disk_read_mbps`, `disk_write_mbps`) and network caps (`net_up_mbps`, `net_down_mbps`, in Mbit/s; empty means unlimited; private networks aren't capped), `public`, `enabled`, `sort_order` |
| `runtimes` | `none`: `base_packages` = `["FreeBSD-set-minimal-jail"]`, the pool in `pools`, `enabled` |
| `pool_join_tokens` | The pool, and `token_hash` = the SHA-256 of a random token |

Make a join token and its hash:

```sh
t=$(openssl rand -hex 24); echo "token: $t"; printf %s "$t" | sha256
```

Paste the hash into the dashboard and keep the token for the runner. It's shown only here.

## 6. Runner

Follow step 5 of the runner's README. In `/usr/local/etc/angelcloud/runner.json`, set:

- `backend_url`: `http://127.0.0.1:3000`
- `name`: unique per runner
- `join_token`: the token from step 5
- `private_address`: the host's private address

When it starts, the runner registers, stores its credentials, gets its cell subnet and builds the `none` runtime. It can run cells once that runtime's `runtime_versions` record is `ready`.

## 7. First deploy

1. Sign up in the console at `/app/`. A personal namespace is created for you. In PocketBase at `/_/`, set `verified` on your user: unverified users can look around but not create anything. Do the same for each user you let in.
2. **New service**, with an `https://` git repository that contains a statically linked binary for the pool's architecture. `runner/spike/hello-static` is a minimal example: build it for the pool, commit the binary, and push it to an HTTPS git host.
3. Set the entrypoint to that binary, keep port 3000, pick a tier group and tier, and deploy.

The service is at `http://<name>.<namespace slug>.<services domain>/`. The previous `<name>--<slug>` host is not served.

## Known gaps

- **TLS:** without a DNS provider or certificate files on the edge, services get certificates from Caddy's internal CA, which browsers don't trust (see step 4). Custom domains require `edge.tls_ask_url` and direct-to-edge CNAME records; see [custom-domains.md](custom-domains.md).
- **One host:** a second runner also needs WireGuard between hosts, and networks need VXLAN across them.
- **Operator tasks** (pools, tiers, runtimes, join tokens, edges) are done in the PocketBase dashboard; there's no operator UI or CLI yet.
