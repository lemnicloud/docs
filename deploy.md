# Deploy

How to update a host that is already running angelbase. First-time setup is [install.md](install.md).

The examples use `edge.example.com` for the managed host. Each component lives under `/data/srv/apps` and has its own Ansible playbook in that component's repository:

| Component | App directory | What a new build does |
|---|---|---|
| Backend and console | `/data/srv/apps/angelcloud-backend.service` | A new binary restarts `angelcloud_backend`. Migrations run on start. A new console does not restart anything. |
| Access log collector | `/data/srv/apps/kproxy-logs-ingest.service` | A new binary or config restarts `kproxy_logs_ingest`. It only reads the access log. |
| Runner | `/data/srv/apps/angelcloud-runner.service` | A new binary restarts `angelcloud_runner`. Cells that are already running keep running. |
| kproxy | `/data/srv/apps/kproxy.service` | A new binary restarts `kproxy`; the backend supplies routes and certificates over gRPC. |

Build on a machine with Go and Node. The host is amd64, so `GOARCH=amd64`. An arm64 host needs `GOARCH=arm64`. `CGO_ENABLED=0`.

Copy files in over SSH, then run the playbook on the host as root, from the app directory. Take a backup first, under `data/backup-<UTC time>/` in that app directory.

The Go component Makefiles cross-compile, copy files over SSH, back up the previous build, and run the per-service playbook with passwordless `sudo`. Override `HOST`, `GOARCH` or `APP` as needed. Build kproxy on a separate FreeBSD builder or cross-compile it using a matching FreeBSD sysroot and LLVM; production only needs the resulting binary and its base OpenSSL runtime. Do not install build toolchains on production. The runner's resource-view kernel is built by a GitHub workflow and installed from a package. The runner's first install needs `join-token` placed by hand.

A backend restart means no new deploys for a few seconds. Services that are already running stay up, because the runner and kproxy keep their last state.

## Console

The console is the frontend build, served from `www/console` under the backend app. PocketBase reads those files from disk, so replacing the directory is enough. Do not restart the backend for a console-only change.

On the build machine, from `frontend/`:

```sh
bun install --frozen-lockfile
bun run build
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
curl -fsS https://angelbase.example/app/ | grep -o 'assets/main-[^"]*\.js'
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
install -m 0755 -o root -g wheel /path/to/angelcloud-backend "$A/bin/angelcloud-backend"
```

Run the playbook from the app directory. It restarts the service when the binary or optional root-only `env` checksum changes:

```sh
cd "$A"
ansible-playbook ansible.yaml
```

Then:

```sh
service angelcloud_backend status
fetch -qo - http://127.0.0.1:3000/api/health
```

`data/platform.key` decrypts the stored certificate keys. Backups leave it out on purpose, so restoring a database also needs your off-host copy of this file. If it's missing while stored keys exist, the backend refuses to start. See [encryption.md](encryption.md#platform-key).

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

### Resource-view kernel

A host with `acr_resource_view: true` in `host.yaml` boots `KKERNEL`: `GENERIC` with `runner/kmod/freebsd/resource-view-<release>.patch` and the resource-view `mac_angelcloud` built into its modules. It comes as the package `FreeBSD-kernel-kkernel`, which installs to `/boot/kernel.KKERNEL`. The stock kernel stays in `/boot/kernel`, updated by `pkg` as usual, with no MAC policy of ours. The playbook:

- installs `FreeBSD-kernel-kkernel` from the `kkernel` repository and sets `kernel="kernel.KKERNEL"` in `/boot/loader.conf`;
- removes `/boot/modules/mac_angelcloud.ko` and skips the stock-kernel module build.

The runner follows the kernel it boots. On `KKERNEL` jails get the resource view. On the stock kernel they run with neither the view nor hiding, and the runner logs a warning.

The `kkernel` GitHub workflow in `runner/` builds the package. It runs on pushes that change `kmod/`, every six hours, and by hand. It takes the newest `releng/<release>` commit, applies the patch, builds in a FreeBSD VM, and publishes the package and its catalog to the `angelbase` R2 bucket under `kkernel/`. A scheduled run skips the build when neither FreeBSD nor `kmod/` has changed since the last published `source` stamp. The last three builds stay in the repository. Packages are unsigned, so the repository relies on HTTPS and on the R2 write key, which only the workflow holds. Its settings are the repository variables `R2_URL`, `R2_BUCKET` and `R2_ACCESS_KEY` and the secret `R2_SECRET_KEY`.

The host defines the repository itself, disabled like `FreeBSD-base`, so a plain `pkg upgrade` never touches the system or the kernel. On edge, `/data/ansible.yaml` writes `/usr/local/etc/pkg/repos/kkernel.conf`:

```
kkernel: {
  url: "https://packages.angelbase.ai.id/kkernel/${ABI}",
  enabled: no
}
```

Update the host with `/data/bin/angelupdate` (`-n` for a dry run). It always upgrades ports packages. A system update, meaning all of `FreeBSD-base` at a new patch level or the next minor release once it is final, happens only together with the `KKERNEL` build of exactly that version. Until the workflow publishes it, the whole system update is postponed. The script also installs a newer `KKERNEL` build of the current version. It never reboots, and it ends by saying whether a reboot is needed. Its log is `/var/log/angelupdate.log`.

Reboot in a maintenance window when it asks. Every cell restarts. If the patch stops applying to a new patch level, the workflow fails and nothing is published. Hosts keep the last `KKERNEL`, which runs fine on a newer userland of the same release, and the patch needs updating. A new FreeBSD release needs a ported `resource-view-<release>.patch` and the workflow's `RELEASE` and `ABI` updated.

If `KKERNEL` fails to boot, pick the stock kernel at the loader prompt (`boot kernel`). For a lasting rollback, set `acr_resource_view: false`, remove the `kernel=` line from `/boot/loader.conf` and reboot. Then run the playbook, which builds the stock-kernel module again.

## Access log collector

`kproxy-logs-ingest` tails `kproxy-access.log` and posts each line to VictoriaLogs. The playbook is `kproxy-logs-ingest/deploy/kproxy-logs-ingest.service/ansible.yaml`.

From `kproxy-logs-ingest/`:

```sh
GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0 go build -o kproxy-logs-ingest ./cmd/kproxy-logs-ingest
```

On the host, `V` is `/data/srv/apps/kproxy-logs-ingest.service`. Copy the playbook there, install the binary as `bin/kproxy-logs-ingest` (`0755`, owner `root:wheel`), then run `ansible-playbook ansible.yaml` from `$V`. The playbook writes `conf/kproxy-logs-ingest.yaml` and the rc script, and restarts `kproxy_logs_ingest` when the binary checksum or the config changed.

```sh
service kproxy_logs_ingest status
```

The process log is `/data/log/angelcloud/kproxy-logs-ingest.log`. The queue is `$V/data`. A restart does not lose a line that was already `fsync`ed there. It replays that queue, then continues the access log at the checkpoint.

## kproxy

From `kproxy/`, run `make deploy`. It builds the latest source locally for
`x86_64-unknown-freebsd` and deploys to `HOST`. On macOS,
install LLVM/lld, CMake and protobuf locally and add the Rust FreeBSD target; the
build helper fetches a SHA-256-verified FreeBSD 15.1 release sysroot once and caches
its headers/libraries. `make build-freebsd` builds without deploying. Production
receives only the executable, playbook and rc script.

Override `HOST`, `APP`, `TARGET`, `FREEBSD_RELEASE` and `SYSROOT` as needed. Use
`make deploy-prebuilt BINARY=/absolute/path/to/kproxy` to deploy an existing
FreeBSD executable without a rebuild. The helper rejects the wrong ELF OS or
architecture before connecting and verifies the host architecture before install.

Deployment stages uploads in a private, unique remote directory, backs up the
current binary/playbook/rc script under the app's `data/backup-<UTC>.<suffix>`,
atomically replaces the executable, and runs Ansible with the selected app path.
It preserves the existing protected `env`. The playbook handles checksum-based
restart and readiness; the helper also checks `service kproxy status` and
`/readyz`. Failures propagate and staging is cleaned. No build tools are installed
on production, no edge credentials are copied and no PF rules are loaded.

`make -n deploy` is a local command preview. `make test-deploy` verifies the
orchestration against mock SSH/SCP, including upload name collisions, quoting,
foreign-binary rejection, failure cleanup and build-before-upload ordering under
parallel Make. See [the kproxy README](https://github.com/lemnicloud/kproxy/blob/master/README.md#deploy-an-existing-edge)
for local tool prerequisites and all options.

Install a prebuilt FreeBSD binary as `/data/srv/apps/kproxy.service/bin/kproxy`, copy `kproxy/rc.d/kproxy` into the app's `rc.d/`, and install its playbook as `ansible.yaml`. A root-only `env` supplies `KPROXY_EDGE_ID` and `KPROXY_TOKEN`; optional `KPROXY_BACKEND` overrides the local plaintext default. The backend stores the token's SHA-256 digest in the edge record's hidden `token_hash`. Run the playbook only after the old proxy has released TCP 80/443 and UDP 443.

For migration, `angelcloud-backend edge-configure-kproxy <edge-id> --dir <pb-dir> --caddy-storage <old-caddy-storage> --env-file <new-kproxy-env>` imports the existing required certificates and ACME accounts into namespace-encrypted backend storage, generates a protected edge credential, and stores its digest on the edge record. Stop the backend while running this operator command. Rehearse on a database copy with its matching platform key first. The backend launcher sources its own root-only `env` for service settings. Cloudflare DNS credentials belong in the global `platform_config` key `edge.cloudflare_api_token` (a JSON string). The upgrade imports an existing `CLOUDFLARE_API_TOKEN` once without replacing an operator-supplied value; after verifying the imported setting, remove the environment entry. The playbook protects this file and detects credential changes on the next run without printing them.

The kproxy playbook creates installation directories, tracks binary and environment checksums, and waits for `/readyz`. It never builds on the target host. Its service starts after `LOGIN` so the app filesystem is available. The collector starts after kproxy. The runner playbook respects `acr_grpc_plaintext` when writing its gRPC configuration.

Run kproxy temporarily on alternate ports using `KPROXY_HTTP`, `KPROXY_HTTPS`, and `KPROXY_QUIC` before cutover. Verify `http://127.0.0.1:9090/readyz`, service HTTPS, and HTTP/3. Public listeners are dual-stack; bridge 9088 and admin 9090 are loopback-only. The existing PF block remains TCP 80/443 and UDP 443; the playbook validates it without loading PF.

During the collector rename, stop the old Caddy writer, let its checkpoint reach EOF, stop the collector, and move its entire app directory to `kproxy-logs-ingest.service`. Preserve `data/`, including queue and checkpoint. Install the renamed binary and playbook, which points at `kproxy-access.log` with `start_at: beginning`, then start `kproxy_logs_ingest`. Queued Caddy records retain their tenant and replay normally; the new source starts at offset zero. See [kproxy.md](kproxy.md) for behavior and recovery.

## Direct S3 rollout

Build backend, runner, kproxy and collector binaries for FreeBSD elsewhere. Keep
`storage.direct_namespaces` unset while installing support. The storage endpoint
is independent of the runner's outbound `grpc_target` and the backend HTTP URL.

For each runner, add to its existing protected `host.yaml`:

```yaml
acr_storage_endpoint: 192.0.2.10:7444
```

Use that runner's actual registered VPN/private address. Bare endpoints use
plaintext gRPC with application authentication. Optional HTTPS endpoints need
`acr_storage_cert`/`acr_storage_key` and a certificate trusted by kproxy. Existing
VPN-only PF access can carry this listener; do not publish its port or reload PF
without reviewing the host's rules. Preserve all other host overrides.

For the collector's `host.yaml`:

```yaml
kli_activity_enabled: true
kli_backend_url: http://127.0.0.1:3000
kli_edge_env: /data/srv/apps/kproxy.service/env
```

The collector launcher sources the root-only edge environment without copying its
values into YAML. Its separate `data/activity-v1` journal survives restarts and
keeps the access-log queue intact. The default root-only socket is
`/var/run/kproxy-activity.sock`; a custom socket also needs matching
`KPROXY_ACTIVITY_SOCKET` in kproxy's environment. For the standalone rc script,
set `kproxy_logs_ingest_env` to the protected edge environment.

After matching binaries/configurations are installed, opt in a disposable test
namespace by saving global `storage.direct_namespaces` as a JSON array of its
namespace ID. The backend issues namespace-encrypted storage certificates and
advertises only runners with acknowledged, recently contacted storage state.
Check `runners.grpc_endpoint`, `storage_instance`, `storage_revision`,
`storage_last_contact`, and kproxy's `/readyz` storage lease/route fields. Test both
hostname styles, uploads/reads, multipart/copy, namespace logs and activity before
adding other namespaces. Remove IDs from the array to stop new direct requests;
ordinary service proxying and stored volume data remain available.

The implementation tests do not enable a direct S3 namespace.
