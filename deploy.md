# Deploy

How to update a host that is already running angelcloud. First-time setup is [install.md](install.md).

The managed host is `edge.lemniskett.moe`. Each component lives under `/data/srv/apps` and has its own Ansible playbook in that component's repository:

| Component | App directory | What a new build does |
|---|---|---|
| Backend and console | `/data/srv/apps/angelcloud-backend.service` | A new binary restarts `angelcloud_backend`. Migrations run on start. A new console does not restart anything. |
| Access log collector | `/data/srv/apps/angelcloud-caddy-vlogs.service` | A new binary or config restarts `angelcloud_caddy_vlogs`. It only reads the access log. |
| Runner | `/data/srv/apps/angelcloud-runner.service` | A new binary restarts `angelcloud_runner`. Cells that are already running keep running. |
| Caddy | `/data/srv/apps/angelcloud-caddy.service` | See the load-balancer repository. This page does not cover it. |

Build on a machine with Go and Node. The host is amd64, so `GOARCH=amd64`. An arm64 host needs `GOARCH=arm64`. `CGO_ENABLED=0`.

Copy files in over SSH, then run the playbook on the host as root, from the app directory. Take a backup first, under `data/backup-<UTC time>/` in that app directory.

Each component repository (`backend`, `frontend`, `runner`, `log-ingest`, `load-balancer`) has a Makefile that runs the steps below. `make` builds for the host. `make deploy` builds, copies the files over SSH, backs up under `data/backup-<UTC time>/`, installs the binary and the repository's playbook, and runs the playbook with `sudo`. It needs SSH access with passwordless `sudo` on the host. Override `HOST`, `GOARCH` or `APP` on the command line, for example `make deploy GOARCH=arm64`. The load balancer's `make` builds nothing: its playbook builds Caddy on the host. The runner's first install still needs `join-token` placed by hand.

A backend restart means no new deploys for a few seconds. Services that are already running stay up, because the runner and Caddy keep their last state.

## Console

The console is the frontend build, served from `www/console` under the backend app. PocketBase reads those files from disk, so replacing the directory is enough. Do not restart the backend for a console-only change.

On the build machine, from `frontend/`:

```sh
npm run build
```

Pack `dist/` without macOS file metadata. A tar from `tar` on macOS stores `com.apple.provenance`, and FreeBSD `tar` then exits with an error after extracting. Build the archive with Python instead:

```sh
python3 - <<'PY'
import os, tarfile
root, out = "dist", "/tmp/angelcloud-console.tgz"
def clean(info):
    info.pax_headers = {}
    return info
with tarfile.open(out, "w:gz", format=tarfile.GNU_FORMAT) as tar:
    for dirpath, dirnames, filenames in os.walk(root):
        dirnames.sort()
        for name in sorted(filenames):
            path = os.path.join(dirpath, name)
            tar.add(path, arcname=os.path.relpath(path, root), filter=clean)
PY
```

Copy `/tmp/angelcloud-console.tgz` to the host. On the host, with `A` set to the backend app directory:

```sh
K=$A/data/backup-$(date -u +%Y%m%dT%H%M%SZ)
mkdir -m 0700 "$K"
tar -czf "$K/console.previous.tgz" -C "$A/www/console" .
N=$A/www/console.new
rm -rf "$N"
mkdir -m 0755 "$N"
tar -xzf /path/to/angelcloud-console.tgz -C "$N"
chown -R root:wheel "$N"
rm -rf "$A/www/console.old"
mv "$A/www/console" "$A/www/console.old"
mv "$N" "$A/www/console"
rm -rf "$A/www/console.old"
```

Check that `www/console/assets/` contains the `main-*.js` from this build. Then, from anywhere:

```sh
curl -fsS https://angelcloud.lemniskett.moe/app/ | grep -o 'assets/main-[^"]*\.js'
```

The name must match `frontend/dist/assets/main-*.js`. The new console is used on the next page load.

## Backend

From `backend/`:

```sh
GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o angelcloud-backend .
```

On the host, back up the running binary and the database, then install the new binary over `bin/angelcloud-backend` (`0755`, owner `root:wheel`):

```sh
K=$A/data/backup-$(date -u +%Y%m%dT%H%M%SZ)
mkdir -m 0700 "$K"
cp -p "$A/bin/angelcloud-backend" "$K/angelcloud-backend.previous"
sqlite3 "$A/data/pb/data.db" ".backup '$K/data.db'"
[ -f "$A/data/pb/domain-certificate.key" ] && cp -p "$A/data/pb/domain-certificate.key" "$K/"
install -m 0755 -o root -g wheel /path/to/angelcloud-backend "$A/bin/angelcloud-backend"
```

Run the playbook from the app directory. It restarts the service when the binary checksum changed:

```sh
cd "$A"
ansible-playbook ansible.yaml
```

Then:

```sh
service angelcloud_backend status
fetch -qo - http://127.0.0.1:3000/api/health
```

`domain-certificate.key` exists once a custom domain has an uploaded certificate. It decrypts the stored private keys, so keep it with the database backup. See [custom-domains.md](custom-domains.md).

A healthy process prints `angelcloud_backend is running` and the health URL returns `{"message":"API is healthy.","code":200,"data":{}}`.

If the same change also includes a console build, copy `www/console` as above before or after the playbook. The playbook does not install the console.

## Runner

From `runner/`:

```sh
GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o angelcloud-runner .
```

On the host, `R` is `/data/srv/apps/angelcloud-runner.service`. Back up `bin/angelcloud-runner`, install the new binary the same way as the backend, then run `ansible-playbook ansible.yaml` from `$R`. The handler restarts `angelcloud_runner`.

```sh
service angelcloud_runner status
```

Cells that were running stay running. The playbook may change pf rules and then stop. It checks them with `pfctl -n` and does not load them. Loading pf is a separate step, described in the playbook output and in `runner/README.md`, because a reload also resets tables defined in `pf.conf`.

## Access log collector

`caddy-vlogs` tails `caddy-access.log` and posts each line to VictoriaLogs. The playbook is `log-ingest/deploy/angelcloud-caddy-vlogs.service/ansible.yaml`.

From `log-ingest/`:

```sh
GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o caddy-vlogs ./cmd/caddy-vlogs
```

On the host, `V` is `/data/srv/apps/angelcloud-caddy-vlogs.service`. Copy the playbook there, install the binary as `bin/caddy-vlogs` (`0755`, owner `root:wheel`), then run `ansible-playbook ansible.yaml` from `$V`. The playbook writes `conf/caddy-vlogs.yaml` and the rc script, and restarts `angelcloud_caddy_vlogs` when the binary checksum or the config changed.

```sh
service angelcloud_caddy_vlogs status
```

The process log is `/data/log/angelcloud/caddy-vlogs.log`. The queue is `$V/data`. A restart does not lose a line that was already `fsync`ed there. It replays that queue, then continues the access log at the checkpoint.
