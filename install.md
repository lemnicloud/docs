# Install from scratch

How to set up angelbase on a single FreeBSD host, with the backend, kproxy and a runner on one machine, as on the development VM, in one [region](regions.md). Multiple hosts in a region need WireGuard between them, which isn't built yet; another region on its own host is covered in [Remote regions](#remote-regions).

This guide was put together from the repositories and the development VM's configuration; it hasn't been run end to end on a fresh host yet.

## Requirements

- FreeBSD 15 with ZFS (`zroot`).
- DNS pointing at the host for service URLs, one record per namespace: `*.<namespace slug>.<services domain>`, where the services domain is the region's `services_domain`, for example `*.acme.apps.example.com`. With S3, also `<namespace slug>.<s3 domain>` and `*.<namespace slug>.<s3 domain>`. With Pages, also `*.<namespace slug>.<pages domain>`. A single `*.apps.example.com` record does not answer service names. For testing, sslip.io works without any DNS setup (`<name>.<namespace slug>.192-168-64-10.sslip.io`).
- On the build machine: Rust/Cargo, CMake, pkgconf, OpenSSL development files, Go and Bun 1.4.4 or newer, with the `backend` and `runner` repositories side by side (the runner imports the backend's API package).

On a host managed with per-service Ansible playbooks under `/data/srv/apps`, each component has one: `backend/deploy/angelcloud-backend.service/`, `kproxy/deploy/kproxy.service/`, `runner/deploy/angelcloud-runner.service/` and `kproxy-logs-ingest/deploy/kproxy-logs-ingest.service/`. They replace steps 2 to 4 and 6. Their READMEs say what each needs in its folder first. Run them in this order: backend, kproxy, runner, then the access log collector.

## 1. Build

On the build machine. Use `GOARCH=amd64` for x86 hosts and `arm64` for ARM.

```sh
(cd backend && GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o angelcloud-backend .)
(cd runner && GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o angelcloud-runner .)
(cd kproxy-logs-ingest && GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o kproxy-logs-ingest ./cmd/kproxy-logs-ingest)
(cd frontend && bun install --frozen-lockfile && bun run build)
```

Copy the binaries, `frontend/dist/`, and the `backend`, `runner`, `kproxy` and `kproxy-logs-ingest` repositories to the host.

## 2. Prepare the host

```sh
pkg install git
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
angelcloud-backend superuser upsert admin@example.com '<a strong password>' --dir /var/db/angelcloud/pb
```

The landing page is at `http://<host>:3000/`. The console is at `http://<host>:3000/app/`. PocketBase is at `http://<host>:3000/_/`.

The backend listens on plain HTTP on all interfaces by default (`angelcloud_backend_http="0.0.0.0:3000"`). Restrict it, or put it behind TLS, before using it for anything real.

## 4. kproxy and access logs

Build kproxy on a separate FreeBSD builder matching the target architecture, or cross-compile with a matching FreeBSD sysroot and LLVM. Production only receives the binary; do not install compiler toolchains there. Install `kproxy/deploy/kproxy.service/ansible.yaml`, `kproxy/rc.d/kproxy`, and the prebuilt binary under `/data/srv/apps/kproxy.service` as described in [deploy.md](deploy.md).

Create the region first (step 5), then an `edges` record with its `region` set. An edge without a region gets no snapshot. Generate a random edge credential, save only its SHA-256 digest as `token_hash`, and write the credential to the proxy's root-only `env` with `KPROXY_EDGE_ID` and `KPROXY_TOKEN`. Set `KPROXY_BACKEND` only to override the local plaintext default. The backend gRPC listener is `127.0.0.1:7443` by default; TLS is optional and selected explicitly by the client. Keep the HTTP backend reachable only through your private network or a separately managed console endpoint. kproxy does not expose the console/API. Direct S3 is separately enabled per namespace after runner and collector setup; see [s3.md](s3.md).

Set `dns_provider` to `cloudflare` and configure `acme_email` on the edge for DNS-01 namespace wildcard certificates. Store the Cloudflare API token as a JSON string in global `platform_config` key `edge.cloudflare_api_token`. It's one token for every region, so it must be able to edit DNS in every region's services, S3 and pages zones. Custom domains use backend-managed certificates or uploaded chains. `edges.trusted_proxy_cidrs` and `client_ip_headers` configure forwarded client address trust when behind Cloudflare; `caddy_apps` is ignored.

Run the playbook to enable `kproxy`, which opens dual-stack TCP 80/443 and UDP 443. Its PF block is syntax checked without loading the firewall. Confirm `http://127.0.0.1:9090/readyz`, service HTTPS and HTTP/3.

Install the collector from `kproxy-logs-ingest/deploy/kproxy-logs-ingest.service/`. Copy a FreeBSD `kproxy-logs-ingest` binary into its app's `bin/` first. The playbook tails `/data/log/angelcloud/kproxy-access.log` and starts `kproxy_logs_ingest`. See [deploy.md](deploy.md), [log-ingest.md](log-ingest.md) and [kproxy.md](kproxy.md).

## 5. Platform settings

In the dashboard, as the superuser:

| Collection | Create |
|---|---|
| `regions` | One region: `name` (a DNS label such as `sgp1`, fixed once created), `display_name`, `country` (ISO code such as `SG`), `services_domain` = `apps.example.com`, optional `s3_domain` = `s3.example.com`, optional `pages_domain` = `pages.example.com`, `enabled`. See [regions.md](regions.md) |
| `platform_config` | `edge.tls_ask_url` set to any non-empty URL, for example the backend's base URL, with scope `global` (a legacy guard; the backend does not serve that path); values are JSON strings. The services, S3 and pages domains are on the region, not here. Set `logs.victorialogs_url` to the VictoriaLogs HTTP base URL, for example `"http://127.0.0.1:9428"`, to enable runner ingestion and the Grafana logs datasource. Optional: `namespaces.user_creation` (`false` to stop users creating shared namespaces, then `namespace_creator` on a user who still may) and `namespaces.limit_cpu`, `namespaces.limit_memory_mb`, `namespaces.limit_storage_mb`, `namespaces.limit_networks`, `namespaces.limit_pages`, `namespaces.limit_repo_mb`, `namespaces.limit_build_seconds` and `namespaces.limit_build_mb`, the default limits of every namespace (plain numbers, for example `2`, `4096`, `10240`, `1`, `3`, `10240`, `300` and `1024`; the two build keys start at `300` and `1024`); see [namespaces.md](namespaces.md) |
| `edges` | A name and the `region` (see step 4) |
| `runner_pools` | `name`, the `region`, and overcommit ratios (above 1 oversells; for memory that means cells can end up in swap). A pool without a region offers no tiers |
| `tier_groups` | At least one per pool: `name` (unique within the region), the pool, and the `display_name` and `description` users see on its card |
| `tiers` | The tiers for each group: a `name` (unique within the region, so each region can have its own `x1`), its `group`, CPU, memory, process and open-file limits, optional disk throttles (`disk_read_mbps`, `disk_write_mbps`) and network caps (`net_up_mbps`, `net_down_mbps`, in Mbit/s; empty means unlimited; private networks aren't capped), `public`, `enabled`, `sort_order` |
| `runtimes` | `none`: `base_packages` = `["FreeBSD-set-minimal-jail"]`, the pool in `pools`, `enabled` |
| `pool_join_tokens` | The pool, and `token_hash` = the SHA-256 of a random token |

GitHub services use a GitHub App; follow the operator setup table in [github.md](github.md#operator-setup) end to end. In short: create the App installable **on any account**, with the user authorization callback URL `https://<console>/app/github/callback`, the setup URL `https://<console>/app/github/setup`, the webhook URL `https://<console>/api/github/webhook`, a webhook secret of at least 16 characters, **Contents: Read**, **Metadata: Read** and **Checks: Read & write**, and the **Push**, **Check run** and **Repository** events. Generate the private key on the App settings page (downloadable once) and copy the App ID and client ID/secret from there. Save its settings as one global `platform_config` record with key `github.app` and a JSON value containing `app_id`, `slug`, `client_id`, `client_secret`, `private_key`, `webhook_secret` and `redirect_url` (the callback URL). The private key and secrets never reach a runner or an edge.

Gift cards are records in `credit_codes`. See [credits.md](credits.md#codes).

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

1. In PocketBase at `/_/`, open Settings. Set the application URL to the public site, with no path on the end, so a verification link opens the console. Turn on SMTP and set a sender name and address.
2. Sign up in the console at `/app/`. A personal namespace is created. Open the verification email. The link is `/app/confirm-verification`. Confirming it sets `verified` and `approved`, which allows creating and deploying. To disable an account later, set `approved` false and leave `verified` true.
3. **New service**, with an `https://` git repository that contains a statically linked binary for the pool's architecture. Build it for the pool, commit the binary, and push it to an HTTPS git host.
4. Set the entrypoint to that binary, keep port 3000, pick a tier group and tier, and deploy.

The service is at `http://<name>.<namespace slug>.<services domain>/`, under its region's services domain. The previous `<name>--<slug>` host is not served.

## Remote regions

Another region runs on its own host, with its own runner, kproxy and access log collector, all talking to the backend in the first region over the network. A region is one host for now: its edge and runner must share the host. See [regions.md](regions.md#limits).

1. **Backend:** make its gRPC listener reachable from the new host with TLS: `--grpcListen` on an address the host can reach, with `--grpcCert` and `--grpcKey`. Make the backend's HTTP API reachable over HTTPS too, for the runner's `backend_url` and the collector.
2. **Region:** in PocketBase, create the region with its own `services_domain` and, for S3, `s3_domain`, and, for Pages, `pages_domain`. No region domain may equal or sit inside another region domain.
3. **Pool and tiers:** create a pool with that `region`, its tier groups and tiers (names unique within the region), a join token, and add the pool to the runtimes' `pools`.
4. **Host:** prepare it as in steps 2 and 6. In `runner.json`, set `backend_url` to the backend's HTTPS URL, `grpc_target` to its gRPC address, and `grpc_plaintext: false` (with `grpc_ca_file` or `grpc_server_name` when needed).
5. **Edge:** install kproxy as in step 4, with an `edges` record in the new region. Set its `private_address` to an address where the backend reaches the host on port 443: the backend probes services and custom domains through it, and falls back to `127.0.0.1:443` without one. Set `KPROXY_BACKEND` to `https://<backend gRPC address>`. Set the collector's `activity.backend_url` to the backend's HTTPS URL, and point it at a reachable VictoriaLogs.
6. **DNS:** for the region's namespaces, `*.<namespace slug>.<services_domain>`, and for S3 `<namespace slug>.<s3_domain>` and `*.<namespace slug>.<s3_domain>`, and for Pages `*.<namespace slug>.<pages_domain>`, pointing at the new host. Check that `edge.cloudflare_api_token` covers the new zones.

## Pages domains

`pages_domain` is where a region's page hostnames live: `<page>.<namespace slug>.<pages domain>`. Use a registrable domain that hosts nothing else, and preferably list it on the Public Suffix List. Never put it under the console's domain: a page serves HTML its uploader wrote, and it can set a cookie for the whole pages domain that every other namespace's pages receive. The backend can't check the Public Suffix List, so this is guidance, not validation.

The namespace wildcard `*.<namespace slug>.<pages domain>` is also the certificate subject, and a wildcard certificate can only be issued with DNS-01. Pages therefore needs the same `dns_provider` and `edge.cloudflare_api_token` setup as services.

## Known gaps

- **TLS:** platform certificates (services, S3 and Pages) are DNS-01 only and require backend DNS-01 credentials; there is no HTTP-01 fallback. HTTP-01 validation for custom domains requires public port 80 to reach kproxy. Internal subjects need explicitly provisioned certificates; kproxy does not create an internal CA.
- **One host per region:** a region's edge must run on the same host as its runner, since edge-to-cell traffic across hosts needs WireGuard. A second runner in a region also needs WireGuard between hosts, and networks need VXLAN across them.
- **Operator tasks** (pools, tiers, runtimes, join tokens, edges) are done in the PocketBase dashboard; there's no operator UI or CLI yet.
