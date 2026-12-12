# Runtime name migration: angelcloud to angelbase

Status: implemented on 2026-12-07. The runtime catalog uses `angelbase` everywhere.
`base-15-1-r9` is the only base; `base-15-1-r7` and `base-15-1-r8` were removed. No code
reads an old name, and no on-volume state is migrated. The backend change is limited to
test paths that read the catalog.

The console already shipped as "angelbase" (title, sidebar, logo, `angelbase.ai.id`, MCP
URL, `_angelbase.` TXT record). Everything a service runs still carried `angelcloud`:
executable names, helper paths, the Lua SDK namespace, a reserved database prefix, a few
state files, and the pins the catalog tooling reads. This change removes the old name from
the runtime layer. Control-plane identifiers (Go module paths, metric names,
`_angelcloud_activity_sequence`, the FreeBSD log path, `mac_angelcloud`) are untouched.

## Naming map

| Before | After |
| --- | --- |
| `/usr/local/bin/angelcloud-<name>` | `/usr/local/bin/angelbase-<name>` |
| `/usr/local/libexec/angelcloud-<name>` | `/usr/local/libexec/angelbase-<name>` |
| `/usr/local/share/angelcloud/` | `/usr/local/share/angelbase/` |
| `require('angelcloud.rpc')`, `require('angelcloud.process')` | `require('angelbase.rpc')`, `require('angelbase.process')` |
| `package.path=.../angelcloud/lua/?.lua` | `package.path=.../angelbase/lua/?.lua` |
| `ANGELCLOUD_TOKEN`, `ANGELCLOUD_URL` | `ANGELBASE_TOKEN`, `ANGELBASE_URL` |
| `ANGELCLOUD_*` test env (`*_IMAGE`, `*_ARTIFACTS`) | `ANGELBASE_*` |
| `angelcloud_drop_` reserved database prefix | `angelbase_drop_` |
| `# angelcloud runtime pin` setup preamble | `# angelbase runtime pin` |
| `# BEGIN/END angelcloud local administrator` (pg_hba, pg_ident) | `# BEGIN/END angelbase local administrator` |
| `map=angelcloud_service` | `map=angelbase_service` |
| PostgreSQL settings `angelcloud.delete_result`, `angelcloud.database_result` | `angelbase.delete_result`, `angelbase.database_result` |
| `${PGDATA}.angelcloud-init.XXXXXX`, `${datadir}.angelcloud-init.XXXXXX` | `.angelbase-init.XXXXXX` |
| `.angelcloud-auth.*` (PostgreSQL temp file in `$PGDATA`) | `.angelbase-auth.*` |
| MariaDB `@angelcloud_*`, `angelcloud_local_admin`, `PREPARE angelcloud_password` | `@angelbase_*`, `angelbase_local_admin`, `angelbase_password` |
| `.angelcloud-wordpress.json`, `.angelcloud.lock`, `.angelcloud-seeded`, `.angelcloud-seeding` | `.angelbase-*` |
| `/tmp/.angelcloud-php-apache`, `/tmp/.angelcloud-php-lighttpd` | `/tmp/.angelbase-php-*` |
| `/tmp/angelcloud-workerd`, `/tmp/angelcloud-<name>-build.*` | `/tmp/angelbase-*` |
| `.profile`: `angelcloud-xdg-<uid>`, greeting `angelcloud shell` | `angelbase-xdg-<uid>`, `angelbase shell` |
| Docker tags `angelcloud-*-test`, test user `angelcloud` | `angelbase-*-test`, `angelbase` |
| User-Agent `angelcloud-runtime-*` | `angelbase-runtime-*` |
| Test fixture "Angelcloud Fixture", probe `/angelcloud-maintenance.html` | "Angelbase Fixture", `/angelbase-maintenance.html` |

Not renamed: the WordPress PHP `AC_` constants and `ac_` functions (`AC_SETTINGS`,
`ac_salt_names`), and the `ANGEL_PHP_WORKDIR` / `ANGEL_SERVICE_NAME` variables. None of them
contain the old name.

## What changed

### Catalog

- `catalog/base-15-1-r7` and `catalog/base-15-1-r8` deleted. `catalog/base-15-1-r9` is a
  copy of r8 with every shared path, executable and module renamed, and is now the only base.
- Every child's `parent` is `base-15-1-r9` (`runtime.py rebase`), and each manifest has its
  `shell`, `rpc`, `files[]`, `entrypoint`, `example_entrypoint` and `smoke_tests` values on
  the new names.
- Renamed files: the base shell and Lua SDK, the MariaDB launcher/password helper/RPC and
  management module, the PHP launchers, the PocketBase/Pocket ID launchers and RPC, the
  PostgreSQL launcher/initializer/RPC and Lua modules, the Vaultwarden launcher, and the
  WordPress launcher/RPC and `share` tree.
- Identifiers inside scripts follow: MariaDB prepared statements and `@` variables,
  PostgreSQL's peer map, temp prefixes and `set_config` keys, WordPress state filenames, the
  shell `PROG=` values, and the workerd state directory.
- `databases.lua` computes the protected prefix from `#prefix` instead of a hardcoded
  length, because `angelbase_drop_` is one character shorter than `angelcloud_drop_`.
- WordPress `common.php`, `wp-config.php`, the RPC helper and the lighttpd routes resolve
  `/usr/local/share/angelbase/wordpress/`.
- `angelbase-workerd` writes `/usr/local/libexec/angelbase-workerd/workerd.json` and
  `/tmp/angelbase-workerd/wrangler.json`.

### Tooling and tests

- `runtime.py`: the `# angelbase runtime pin` renderer and parser, `ANGELBASE_TOKEN` and
  `ANGELBASE_URL`, the `angelbase-runtime-config/1` User-Agent, the multipart boundary, the
  docstring and the default URL.
- `update_versions.py`: the `angelbase-runtime-updates` User-Agent.
- `.github/workflows/runtime-updates.yml`: `ANGELBASE_TOKEN` secret, `ANGELBASE_URL`
  variable, guards and the `sync` call.
- All `test_*.py` files, test Dockerfiles and `runtime_test_support.py` use the new paths,
  `require` names, env vars, image tags and expected strings.

### Backend

An application's command belongs to its runtime, but releases snapshot it, and Stay Current
copied that snapshot forward. After the catalog sync, application releases still said
`angelcloud-*`, so cells failed with `exec: angelcloud-*: not found`. The fix:

- `releaseEntrypoint` returns the runtime's `entrypoint` for an application and the
  configured value for every other service.
- Release creation uses it in `deploy.go` (deploy), `env.go` (environment change) and
  `runtime_updates.go` (Stay Current). The Stay Current path also treats a changed
  application entrypoint as an upgrade even when the runtime version number is unchanged, so
  a refresh creates a new release, new cells and a normal rollout. A repeated refresh is
  prevented by the deployed release already carrying the new command.
- `TestStayCurrentRefreshesApplicationEntrypoint` covers the version-unchanged case.

Catalog-reading tests also changed, because they load runtime files from disk:

- `api/service_rpc_wordpress_test.go` reads `../../runtimes/catalog/.../angelbase/...` and
  loads the SDK from `base-15-1-r9`.
- `api/service_rpc_test.go`, `service_rpc_message_test.go` and `service_rpc_tables_test.go`
  now read `../../runtimes/catalog/...` instead of the nonexistent `runtime-assets/`
  directory, with `angelbase` paths.
- `internal/platform/service_operations_test.go` and `service_operation_tables_test.go` use
  `/usr/local/libexec/angelbase-svc-rpc`.

The interactive shell path also comes from the runtime record (`shell.go`), which now names
`/usr/local/bin/angelbase-shell`, so `service shell` and `abcli service exec` fail on cells
that have not been redeployed yet. RPC actions keep working because they read the executable
from the release's runtime version, which still names `angelcloud-svc-rpc`. That shell window
is accepted as part of the no-compatibility decision.

## Verification

- `python3 runtime.py validate catalog`: 15 runtime definitions valid.
- `python3 -m unittest discover` in `runtimes/`: every test passes except
  `PostgreSQLLifecycleTest`, which requires the FreeBSD 18 PostgreSQL toolchain and fails the
  same way on the commit before this change (host has Homebrew PostgreSQL 15).
- `go build ./...` and `go test ./api ./internal/platform` in `backend/`.
- `grep -ri angelcloud` over `runtimes/` returns nothing.

## Follow-ups outside the repositories

- Rename the GitHub repository secret and variable to `ANGELBASE_TOKEN` and `ANGELBASE_URL`;
  the workflow fails its guard until they exist.
- `docs/` and `user-docs/` prose, the frontend's `angelcloud:*` storage keys and postMessage
  type, Go module paths, Prometheus metric names, `_angelcloud_activity_sequence`, the
  `/data/log/angelcloud` host path, and `mac_angelcloud` remain unchanged by design.
