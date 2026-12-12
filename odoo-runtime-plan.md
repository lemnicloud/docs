# Odoo 20 runtime

Status: implemented in the runtime catalog and user docs.
Reference implementation: [WordPress](wordpress-plan.md)
and [`runtimes/catalog/wordpress`](https://github.com/lemnicloud/runtimes/tree/master/catalog/wordpress).

Odoo 20 Community on FreeBSD 15.1, with an external PostgreSQL service and the
pinned `wkhtmltopdf` 0.12.6 build. The runtime is deployable from **Runtimes**:
a service supplies a git repository for custom addons, runs the fixed
`angelbase-odoo` entrypoint, and attaches the `.odoo` data volume. The runtime
never installs, creates or initializes PostgreSQL databases. Odoo's own
database manager performs database creation, administrator creation and restore.
The runtime supplies the PostgreSQL connection and the database-manager
password, then gets out of the way.

## User journey

1. Create a PostgreSQL service (at least 1024 MB of memory for Odoo) and set
   its administrator password with its existing post-install action. Prefer a
   PostgreSQL service dedicated to this Odoo instance (see **Database
   isolation**). Odoo also needs at least 1024 MB; its runtime minimum enforces
   that.
2. In PostgreSQL Actions, create a dedicated PostgreSQL account for Odoo with
   `CREATEDB`. Odoo 20 refuses to start as the `postgres` database user, so it
   cannot be the Odoo account. Odoo's database manager creates the database.
   The PostgreSQL `user.create` action creates a non-admin account; grant the
   privilege with `service exec` and
   `psql -U postgres -c 'ALTER ROLE <user> CREATEDB;'`, then
   save the account password. No application database needs to be created
   first.
3. Create a service from **Runtimes → Odoo 20**. Choose the service's git
   repository (custom addons committed at its root are loaded from `/srv`),
   set the entrypoint to `angelbase-odoo`, use port `8069`, and attach a volume
   at `.odoo` on the same private network.
4. Deploy. The runtime waits without a listener until both the database
   connection and the manager password are saved.
5. **Connect database**: select the PostgreSQL service, enter the database
   username and database password. The action checks the connection and saves
   private configuration.
6. **Set database manager password**: enter or generate the password Odoo's
   database manager will use, and save it.
7. **Open database manager**: the message links to `/web/database/manager`.
   Enter the saved database-manager password, then create the database and the
   first Odoo administrator in Odoo's own form, or restore a backup.
8. **Ready**. Odoo redirects to `/odoo` after database creation. The database
   manager is also available in Actions for later backups, restores and
   password changes.

The runtime does not collect a database name, an Odoo administrator email or an
Odoo administrator password. Odoo's database manager owns all of that. The
runtime only needs the four connection/manager fields above.

## How a runtime is defined

This is the same pattern as WordPress:

- `runtime.json` describes the runtime: `application: false`, parent base,
  port, packages, persistent mount, private-network requirements, entrypoint,
  RPC executable and smoke tests. Child runtimes inherit only from a base, never
  from another application.
- `setup/` runs as root while the template is built. It downloads and verifies
  build artifacts, installs the application into `/usr/local`, and fails the
  build on a broken result. Packages belong in `runtime.packages`.
- `rootfs/` holds the entrypoint, RPC launcher, descriptor and helper files.
  Only files referenced by `runtime.json.files` are installed.
- The entrypoint runs as UID 1000 in the cell. It must not write the jail root,
  `/usr/local`, `/var/db`, `/var/log` or `/etc`; `/srv/.odoo` and `/tmp` are the
  writable places. It waits for setup and then `exec`s the application.
- RPC runs as UID 1000 in a separate RPC cell (also while the app cell is
  starting). The Lua launcher uses `angelbase.rpc` and `angelbase.process`; the
  descriptor declares forms and message links; the helper validates inputs and
  performs application work. Reads and `inspect` are side-effect free.
- `post_install: true` adds an operation to the full-page setup timeline. The
  operation remains in Actions afterward.

## Runtime layout

```text
runtimes/catalog/odoo-20/
  runtime.json
  README.md
  setup/000.sh
  rootfs/
    usr/local/bin/angelbase-odoo
    usr/local/libexec/angelbase-svc-rpc
    usr/local/libexec/angelbase-odoo-rpc.py
    usr/local/share/angelbase/odoo/descriptor.json
  icon.webp
```

Application files live under `/usr/local/odoo-20`:

```text
/usr/local/odoo-20/src/odoo/        Odoo git checkout
/usr/local/odoo-20/venv/            Python 3.12 venv
/usr/local/odoo-20/CORE_COMMIT           exact built commit, one 40-character SHA
/usr/local/odoo-20/CORE_VERSION          20.0
```

`runtime.json` highlights:

| Field | Value |
|---|---|
| `application` | `false` (selected under **Runtimes**) |
| `name` | `odoo-20` |
| `display_name` | `Odoo 20` |
| `version` | `20.0` |
| `parent` | `base-15-1-r9` |
| `default_port` | `8069` |
| `default_additional_ports` | `[{ "port": 8072, "label": "websocket", "routes": [{ "path": "/websocket" }] }]` |
| `required_mount_path` | `.odoo` |
| `service_user` | `odoo` (the UID 1000 login; do not install `py312-odoo`) |
| `ondemand` | `false` (cron/websocket workload) |
| `private` | `false` (public web application) |
| `requirements.private_network` | `true` |
| `requirements.services` | `[{ "runtime": "postgresql" }]` |
| `rpc` | `/usr/local/libexec/angelbase-svc-rpc` |
| `min_cpu` | `0.5` |
| `min_memory_mb` | `1024` |

Do **not** install `py312-odoo` (Odoo 19). It installs an `odoo` package and
addons into the Python namespace and shadows the Odoo 20 source. This was
observed during the VM trial and is a hard constraint.

## Build and source identity

The source is the latest commit of `odoo/odoo` branch `20.0` at build time, not
a nightly archive and not a manifest-pinned commit. The runtime is listed in
`weekly-rebuilds.json`, so the weekly catalog workflow queues a fresh build
without changing its definition; the build then picks up the current `20.0`
head.

`setup/000.sh`:

1. Clones the current `20.0` branch head with
   `git clone --depth 1 --single-branch --branch 20.0
   https://github.com/odoo/odoo.git /usr/local/odoo-20/src/odoo`.
   The `.git` directory is retained, so the runtime is a real Odoo git
   checkout.
2. Records `git rev-parse HEAD` and validates it as a 40-character lowercase
   SHA.
3. Applies the narrow FreeBSD timezone patch.
4. Writes the exact identity into the image:
   - `/usr/local/odoo-20/CORE_COMMIT` — the 40-character commit, newline-terminated
   - `/usr/local/odoo-20/CORE_VERSION` — `20.0`

   The `CORE_` prefix marks Odoo core-source identity, separate from the
   runtime's own files and configuration.
5. Prints the commit to the build log.

The commit file is the build record. It lets an operator identify the exact
source in a running image (`cat /usr/local/odoo-20/CORE_COMMIT`) and inspect the
checkout with `git -C /usr/local/odoo-20/src/odoo log`. The platform
runtime-version record still identifies the build; the file is the in-image
source identity. A rebuild is required to pick up a newer commit; the weekly
rebuild queues one even though the definition hash is unchanged.

A setup smoke test requires `CORE_COMMIT` to match `^[0-9a-f]{40}$`.

### Packages and Python environment

`pkg` supplies the FreeBSD runtime libraries and C toolchain. Python packages
are installed by pip inside an isolated venv without `--system-site-packages`.
Rust nightly comes from rustup during the build only.

- Python: `python312`
- Node: `node24`, `npm-node24`; setup installs global `rtlcss` and `less@3.0.4`
- Build toolchain: the FreeBSD base `FreeBSD-clang`, `FreeBSD-clang-dev`,
  `FreeBSD-clibs-dev`, `FreeBSD-runtime-dev`, `FreeBSD-toolchain`,
  `FreeBSD-audit-dev`, `FreeBSD-libexecinfo-dev`, `FreeBSD-utilities-dev`,
  `FreeBSD-openssl-dev`, `FreeBSD-zlib-dev`, `FreeBSD-bzip2-dev`, plus
  `pkgconf` and `uv`
- Rust: official `nightly` toolchain from rustup, installed under the
  temporary build directory and removed with it; nothing Rust is installed
  through `pkg`
- Native libraries: `libxml2`, `libxslt`, `openldap26-client`, `libffi`,
  `libmaxminddb`, `jpeg-turbo`, `png`, `freetype2`, `fontconfig`, `webfonts`,
  `libX11`, `libXext`, `libXrender`
- Database client and backup tools: `postgresql18-client` (already in the base)
- PDF: `wkhtmltopdf` 0.12.6 amd64 tarball from
  `lemnicloud/wkhtmltopdf-freebsd-build`
- Other: `ca_root_nss`, `zstd`
- `git` (base `git-lite`) for branch-head resolution. The entrypoint is
  `/bin/sh`; bash is not used.

The venv at `/usr/local/odoo-20/venv` is isolated. Setup builds a wheelhouse
with pip from a pinned requirements set (including `cryptography==42.0.8`,
`pyOpenSSL==24.1.0`, `cffi`, `psutil`, `gevent`, `greenlet`, `lxml`, `Pillow`,
`psycopg2`, `python-ldap`, `reportlab`, `libsass`, `PyPDF2` and `geoip2`), then
installs those wheels offline with `uv pip install`. It then builds and installs
the Odoo source itself into the venv with `uv pip install --no-deps
--no-build-isolation`, so `venv/bin/odoo` is the application entrypoint. The
source checkout remains in place for the community addons; the installed base
addons live under `venv/lib/python3.12/site-packages/odoo/addons`. Build
environment flags point pip/uv at `/usr/local/include`, `/usr/local/lib`, the
base OpenSSL, and the temporary rustup nightly toolchain. `gevent` links the
FreeBSD `libev`, `c-ares` and `libuv` packages instead of its bundled copies; the
bundled libev does not compile on FreeBSD.

The Rust-backed packages build with rustup nightly; the FreeBSD `rust` package
is stable and cryptography's Rust build is more reliable on nightly in this
template. Pip and uv run with stdin on `/dev/null`. The build verifies every
Odoo requirement imports before succeeding. No Python package is installed
through `pkg`.

One narrow source patch is applied after extraction: Odoo's base model builds a
timezone selection from `zoneinfo.available_timezones()`, which includes
FreeBSD's invalid `Factory` entry. Odoo's monkeypatched `ZoneInfo` raises
`ValueError` instead of the `LookupError` its guard expects. The build widens
that one guard to suppress `ValueError` too, excluding the invalid zone.

The `wkhtmltopdf` tarball is pinned and verified. Install `bin/`, `lib/` and
`share/licenses/` under `/usr/local`, run `ldconfig -m /usr/local/lib` and
`fc-cache -f`, then verify `wkhtmltopdf --version` and an HTML-to-PDF render.
The entrypoint exports `LD_LIBRARY_PATH=/usr/local/lib`; `wkhtmltopdf` must be
on `PATH` for Odoo reports.

## Persistent configuration and entrypoint

The volume holds Odoo's data and a private configuration file:

```text
/srv/.odoo/odoo.conf                    mode 0600, persistent runtime config
/srv/.odoo/.angelbase-odoo.json         mode 0600, initial setup record
/srv/.odoo/filestore/<database_name>/   Odoo attachments
/srv/.odoo/sessions/                    persistent sessions
```

`/srv/.odoo/odoo.conf` is authoritative at runtime. It contains the PostgreSQL
connection, `admin_passwd` hash, data/addons paths and HTTP settings. Odoo's
database manager can update `admin_passwd` in this file (its official
`change_password` route saves the config), so a manager-password change made in
Odoo survives a restart. The runtime must not blindly regenerate this file and
lose that update.

`/srv` is the service's read-only release repository and is included in
`addons_path`, so custom Odoo modules committed to the service repository are
loaded. Do not place data there; data belongs on `/srv/.odoo`.

`.angelbase-odoo.json` stores the initial setup record:

```json
{
  "format": 1,
  "database": "postgres.default.internal:5432",
  "database_user": "odoo_acme",
  "database_password": "...",
  "manager_password_hash": "$pbkdf2-sha512$600000$..."
}
```

- The manager password is hashed with Odoo's own passlib context
  (`pbkdf2_sha512`, 600,000 rounds). The plaintext is never stored.
- The first start writes `odoo.conf` from this JSON. On later starts, existing
  `admin_passwd` in `odoo.conf` wins; a connection action that supplies a new
  manager password may replace it. Odoo's own manager password change also wins.
- The database password is in both files. Both are mode 0600 and must be
  included in backups. Do not put secrets in environment variables or argv.
- No database name, Odoo administrator credentials or install marker are
  stored; Odoo's database manager owns them.

`/usr/local/bin/angelbase-odoo`:

1. Reject an absent, symlinked, non-writable or non-separate `/srv/.odoo`.
2. Create `/tmp/odoo` with mode `0700` for transient files.
3. Wait for a complete `.angelbase-odoo.json`; print one controlled waiting
   message. No browser installer or half-configured server is exposed before
   the connection is saved.
4. Generate `/srv/.odoo/odoo.conf` if absent (or update connection fields while
   preserving an existing `admin_passwd`) with:
   - `addons_path`: `/srv,/usr/local/odoo-20/src/odoo/addons,/usr/local/odoo-20/venv/lib/python3.12/site-packages/odoo/addons`
   - `data_dir = /srv/.odoo`
   - `db_host`, `db_port`, `db_user`, `db_password`
   - `admin_passwd = <hash>`
   - `http_interface = 0.0.0.0`, `http_port = $PORT`
   - `proxy_mode = True`
   - `limit_time_cpu = 86400`; `limit_time_real` from **Server settings** (seconds,
     default `120`, minimum `30`); `limit_time_real_cron = 86400`. Odoo kills an
     HTTP worker once a request runs `limit_time_real` seconds and treats `0` as
     an immediate timeout, so a saved value below `30` (such as an earlier `0`)
     is written as `30`
   - `workers = max(1, min(⌊ANGEL_CPU × 2⌋, ⌊ANGEL_MEMORY ÷ 325⌋ − others,
     16 − others))`, where `others = 1 + gevent_workers` (the cron worker and the
     gevent worker) and `ANGEL_MEMORY` is the cell's reservation in MiB. 325 MB is
     Odoo's deployment-guide estimate per worker process (80% light requests near
     150 MB, 20% heavy near 1 GB). `16 − others` keeps every pool at two or more
     connections within the 32-connection budget. When `ANGEL_CPU` or
     `ANGEL_MEMORY` is missing or invalid, `workers = 1`; the host's CPU count is
     never used. `max_cron_threads = 1`
   - `limit_memory_soft` and `limit_memory_hard` keep Odoo's defaults. Odoo
     compares them with a worker's virtual size, not its resident memory, so a
     cell-sized share would recycle workers after nearly every request; the
     worker count above is what keeps the processes within the cell
   - `gevent_workers = 1` and `gevent_port = <ADDITIONAL_PORT_1>` when slot 1 is
     configured; otherwise `gevent_workers = 0`
   - `db_maxconn = max(2, min(8, 32 ÷ (workers + gevent_workers + 1)))`, keeping
     one Odoo instance under about 32 PostgreSQL connections
   - `list_db = True`; **no `db_name` and no `dbfilter`** so Odoo's database
     manager can create the first database
   - no `logfile`; logs go to stderr for the runner
5. `exec` the venv's `odoo` console script with `-c /srv/.odoo/odoo.conf`.

Connection or manager-password changes made in Actions require a
redeploy/restart. Database-manager changes are written by Odoo to the
persistent config and survive restarts.

## Agent skill

`catalog/odoo-20/SKILL.md` is served by hosted MCP as `use-runtime-odoo-20`.
It follows the WordPress skill convention: it chooses defaults for a
non-technical user, asks only for the addons repository, and becomes explicit
when the user shows technical skill. It walks create, connect database, set
the manager password, open the database manager, server settings, and the
websocket defaults. The skill is metadata; changing it never queues a template
build.

The backend applies `default_additional_ports` and their routes when a create
request omits `additional_ports`; an explicit list, including `[]` from
`--no-additional-ports`, keeps the service without them. The console sends its
prefilled lists, so its edits always win.

## RPC descriptor and helper

The Lua launcher calls `/usr/local/libexec/angelbase-odoo-rpc.py` with JSON on
stdin and reads bounded JSON from stdout. The helper runs as UID 1000, checks
its effective UID, takes a non-blocking volume lock, validates all inputs and
never returns raw Odoo/PostgreSQL output or secrets.

### `database.configure`

Post-install and Actions; `read: true`.

| Field | Type | Notes |
|---|---|---|
| `database` | `service` (`runtime: postgresql`) | Label **Database host**. Advanced custom endpoint remains available. |
| `database_user` | `text` | PostgreSQL account supplied by the user. It needs `CREATEDB` and cannot be `postgres`; Odoo 20 rejects that user. |
| `database_password` | `password` | Existing user's password; never returned. |

The action:

- validates the endpoint syntax and connects with a short timeout;
- checks a supported PostgreSQL version;
- deliberately does not inspect roles, database ownership or `CREATEDB`; the
  runtime does not manage database privileges. Odoo's database manager reports
  privilege problems when the user creates or restores a database;
- writes the connection state atomically only after the checks pass; failed
  changes keep the previous working configuration;
- rewrites `odoo.conf` only when a database-manager password is already saved;
  otherwise the entrypoint keeps waiting for **Set database manager password**;
- returns non-secret prefill for `database` and `database_user`; the password
  field returns only `is_set`.

No database name is asked for and no database is created.

### `manager.password`

Post-install and Actions; `read: true`.

| Field | Type | Notes |
|---|---|---|
| `manager_password` | `password_random` | Odoo database-manager password; hashed before saving. The read returns only `is_set`. |

Requires a saved database connection. It hashes the password, updates the
private JSON, and rewrites `odoo.conf` with the new `admin_passwd`. During first
setup the entrypoint is still waiting, so Odoo starts with the password already
in place. Rotating it on a running service requires a restart or redeploy to
take effect.

### `server.configure`

Actions only; `read: true`. Edits the persistent runtime settings without
touching the database connection.

| Field | Type | Notes |
|---|---|---|
| `limit_time_real` | `integer` | Label **Request timeout (seconds)**. Default `120`, minimum `30`; Odoo has no way to turn the HTTP request limit off. Stored in the private JSON and written to `odoo.conf` as `limit_time_real`. `limit_time_cpu` and `limit_time_real_cron` are fixed at `86400`. |

The action rewrites `odoo.conf` from the saved connection and settings and
returns the current seconds value. The generated file starts with a comment that
it is overwritten; manual edits do not survive a restart or an Actions save.

### `database.manager.open`

Message operation, `post_install: true`, link `/web/database/manager`.
Description explains: enter the saved database-manager password, then create
the database and administrator, or restore a backup. Opening the link does not
claim setup succeeded; Continue acknowledges it.

### Later Actions

- `database.configure` remains available for connection and manager-password
  changes; it requires a restart.
- `database.upgrade`: see **Source updates and database upgrade**.
- Odoo users, groups and apps remain managed in Odoo. No users table is planned:
  Odoo's ACL model is not the simple WordPress user model.

## Database isolation

This flow deliberately starts Odoo with `list_db = True` and no `db_name` or
`dbfilter`, because the first database does not exist yet and must be created
through Odoo's manager. Odoo's database manager therefore lists every database
the supplied PostgreSQL account can see.

Depending on the supplied account's privileges, the database manager may see
and manage other databases on that PostgreSQL service. This is the main security
consequence of keeping database setup in Odoo:

- **Use a PostgreSQL service dedicated to this Odoo instance.** It may contain
  the Odoo database(s) and nothing else.
- Do not share one PostgreSQL service between unrelated Odoo services or other
  applications when using the database manager.
- The database-manager password is the boundary. Generate a long random value,
  save it, and do not reuse it.
- After the first database exists, an optional later enhancement can restart
  Odoo with `db_name`/`dbfilter` to lock the manager to that database. That
  would disable creating additional databases and is not part of this flow.

If shared PostgreSQL is required, the design needs a database-name field and a
`dbfilter` (or a first-database-only setup mode followed by a restart). That is
a deliberate trade-off to revisit before rollout.

## Source updates and database upgrade

The source moves to the latest `20.0` commit on every build. Odoo schema and
module changes can require an explicit module update; starting the new image
against an old database is not guaranteed to be safe.

Add an Actions-only `database.upgrade` operation:

- Discover the Odoo database from `/srv/.odoo/filestore/*`. One database per
  service is the supported shape; zero or multiple databases make the action
  unavailable with a clear message.
- Warn that a database backup and volume snapshot are required.
- Run `/usr/local/odoo-20/venv/bin/odoo server -c /srv/.odoo/odoo.conf -d <database> -u all
  --stop-after-init --no-http` as UID 1000, with bounded output and a fixed
  success/failure message.
- Record the current `/usr/local/odoo-20/CORE_COMMIT` in `.angelbase-odoo.json` as
  `last_upgrade_commit` after success.
- Re-check that the database is reachable and its base module is installed.

Because builds may move the commit automatically, disable automatic
Stay Current promotion for Odoo until an entrypoint gate exists, or require the
upgrade action after each promotion. A later enhancement can compare
`last_upgrade_commit` with `/usr/local/odoo-20/CORE_COMMIT`, refuse to start Odoo
when a database exists and the image is newer, and expose the upgrade action
from the waiting state. That gate is recommended before enabling automatic
updates; it is not required to prove the initial runtime.

`database.upgrade` also covers an existing database after a manual image
update. It does not drop or recreate data and never changes the database name.

## Security

- Database password and manager hash live only in mode-0600 files on the
  volume; never in environment variables, argv, activity events or logs.
- Odoo's database-manager password change saves the hash to
  `/srv/.odoo/odoo.conf`, so it persists. The runtime preserves it on restart.
- Error responses use fixed codes and short controlled messages; raw child
  output, SQL and credentials are not returned.
- `list_db = True` and no `dbfilter` are required for first-database setup and
  are safe only with a dedicated PostgreSQL service and a strong manager
  password. Document this prominently.
- `proxy_mode` is enabled because the service is behind the platform proxy.
- Backups must pair the Odoo database dump (database manager backup) with
  `/srv/.odoo/filestore/<database>` and the two private configuration files.

## Validation and rollout

Local checks:

```sh
python3 runtime.py validate catalog
python3 -m unittest -v test_service_field test_odoo
```

Unit tests cover descriptor/RPC contract, endpoint validation, secret omission,
atomic writes, existing-config preservation, manager-password hashing and
controlled failure messages. A setup smoke test validates
`/usr/local/odoo-20/CORE_COMMIT`, `wkhtmltopdf --version` and
`/usr/local/odoo-20/venv/bin/odoo --version`.

FreeBSD runner acceptance:

1. Create a dedicated PostgreSQL 18 service, set its admin password, create a
   dedicated account `odoo_test` with the privileges your test intends to use,
   and save its password.
2. Apply/build `odoo-20`; create a service on the same private network with a
   `data` volume.
3. Complete **Connect database**. Verify the cell starts Odoo and the database
   manager is reachable.
4. Open the database manager, create a database and administrator there, and
   verify the redirect to `/odoo` and login.
5. Install one Odoo app, print a PDF report, and verify fonts and
   `wkhtmltopdf`.
6. Restart and redeploy; verify the database, filestore and manager password
   survive, and no setup step reruns.
7. Change the manager password in Odoo's database manager, restart, and verify
   the new password persists.
8. Test wrong credentials, an account that Odoo reports as lacking privileges,
   a missing volume and a failed `database.upgrade`; verify no plaintext secrets
   appear in logs or activity metadata.
9. Rebuild with a newer commit, verify `/usr/local/odoo-20/CORE_COMMIT` changed, then
   run `database.upgrade` and verify the service starts cleanly.

No backend, runner or frontend change is expected: the service selector,
post-install timeline and `is_set` password prefill already exist from the
WordPress work. Confirm the deployed binaries support them before applying the
runtime.

## Confirmed choices

- Database setup, database creation and the Odoo administrator are handled in
  Odoo's database manager. The runtime does not create databases or install
  Odoo modules during post-install.
- Post-install collects exactly: database host (PostgreSQL service), database
  user, database password, database-manager password.
- Python dependencies run from an isolated venv. `pkg` supplies FreeBSD
  libraries, the C compiler, native dependencies, and the `uv` binary; the
  build installs an official Rust nightly through rustup, and pip/uv install
  all Python packages inside the venv.
- The database-manager password is set by the runtime but can be changed by the
  user in Odoo's own database manager; the change persists in
  `/srv/.odoo/odoo.conf`.
- The build clones the latest `odoo/odoo` `20.0` commit as a git checkout and
  records it in `/usr/local/odoo-20/CORE_COMMIT`.
- The data volume is `/srv/.odoo`; `/srv` itself is included in Odoo's addons
  path for custom modules committed to the service repository.
- A dedicated PostgreSQL service is strongly recommended because the manager
  may list and manage all databases visible to the supplied account.
