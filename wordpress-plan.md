# WordPress application runtime

Status: implemented. Paired with [Service selector field](service-field-plan.md).
Native PHP 8.5/FPM, Apache, WordPress 7.1.4 and separate MariaDB 11.8 checks pass;
FreeBSD jail mount/promotion acceptance remains a rollout check.
The latest scope uses manual database credentials and a simple service selector;
cross-service RPC/provisioning is excluded. Database upgrades are explicit manual
RPC actions. Rollback and plugin/theme updates retain existing behavior, with
no new maintenance, recovery or update automation. The runtime-local database
upgrade gate is implemented; real runner deployment acceptance remains pending.

## User journey

1. Create a separate private MariaDB service and set its administrator password
   through its existing post-install action.
2. In MariaDB Actions, create a dedicated user with **Create matching database**
   enabled. Accounts always use wildcard host `%` (MariaDB's equivalent of `*`).
   Save the generated password; the platform cannot recover it afterward.
3. Create WordPress on the same private network and attach its required content
   volume. No required WordPress environment variables are shown.
4. Deploy. WordPress validates/seeds content and waits for its post-install
   Actions. It never starts a database server or exposes the browser installer.
5. The connected setup page shows **Deploy → Connect database → Install
   WordPress → Open dashboard → Ready**. Connect database asks for the MariaDB
   service and database name/user/password. It checks the connection, generates
   keys/salts and saves private configuration.
6. Install WordPress asks for the title, canonical public HTTPS URL and
   administrator username/email/password. Installation checks that the configured database is empty and advances only
   on success. The dashboard links to `/wp-admin/`; Continue acknowledges it.
7. Later Actions reuses the same connection/install forms, messages and user
   table. The dashboard manages plugins, themes, media and their updates on the
   content volume. Redeployment retains that volume and the separate database.

Users create and rotate MariaDB credentials themselves. Selecting a service only
supplies its private address; it neither reads passwords nor creates accounts.

## Runtime and filesystem

Create `runtimes/catalog/wordpress` from `php-8-apache`, with
`application: true`, parent `base-15-1-r6`, port 8080 and required mount path
`wp-content`. Only bases can be parents: WordPress cannot inherit directly from
the PHP runtime. Copy its PHP packages, UID 1000 service-account convention and
launcher. Keep the copied `angelbase-php-apache` byte-for-byte identical to the
source; test that equality rather than forking its supervisor behavior. Its
existing `ANGEL_APACHE_INCLUDE` hook loads the WordPress-specific Apache rules.
The new base is for the service-aware shared SDK; PHP behavior stays the same.

The image contains Apache/PHP, PHP MySQL support, WP-CLI, WordPress core and its
configuration/helpers. **No MariaDB/MySQL server is installed, initialized or
started in this image.** Use PHP mysqli for connection/empty-database checks to
avoid requiring database client executables just for those checks.

Fetch a pinned WordPress archive and pinned WP-CLI artifact during the template
build, with verified digests. Install core under `/usr/local/share/wordpress`,
configuration in its read-only `wp-config.php`, and the default content seed
outside DocumentRoot under `/usr/local/share/wordpress-seed`. Replace core's
`wp-content` with an absolute symlink to `/srv/wp-content`.

Use a small WordPress launcher for volume verification, idempotent initial
seeding, private temporary directories, installation readiness and invocation of
the copied PHP/Apache launcher. All workload and RPC processes run as UID 1000.
The runner already verifies the backing ZFS dataset before creating the writable
nullfs mount. The launcher must additionally reject an absent/non-mounted or
unwritable content path, rather than treating a directory's existence as proof.
Confirm the unprivileged mount check in a real FreeBSD jail.

The content volume intentionally contains administrator-managed PHP plugins and
themes. Document this exception to the current data-only volume guidance. The
volume stays `noexec,nosuid`; PHP reads interpreted source files, and no native
program or RPC executable is installed or launched from the volume.

Create standard content directories before serving. Seed a compatible default
theme on fresh content volumes without overwriting existing files; use a lock,
staging and a completion marker so interrupted seeding resumes safely. A completed
existing site must not have deleted defaults restored on every boot. Migration
and restore workflows must be able to preserve their supplied content as-is.

## Configuration and database

Use the shared service selector in the post-install `site.configure` operation:

```json
{
  "database": {
    "type": "service",
    "runtime": "mariadb",
    "label": "MariaDB service",
    "required": true
  }
}
```

The connection action accepts database name and database username/password.
The public site address is collected at installation and subsequently managed
in Site settings. Backend invocation validation enforces the same namespace,
private network and MariaDB runtime filter. The endpoint is still a scalar private
`hostname:port`, with no persistent service-ID binding or dependency orchestration.
Endpoint changes require reselection in Actions.

Persist the connection, URL, table prefix and all eight keys/salts as mode-0600
JSON at `/srv/wp-content/.angelbase-wordpress.json`. Validate connectivity and
existing database state before atomic replacement; failed changes preserve the
previous working configuration. Read-only image code reads JSON as data, never
includes a volume-hosted PHP configuration. Apache denies direct access to all
hidden configuration and temporary files. Content backups must retain this file.
No required WordPress environment inputs remain; the table prefix keeps its
runtime default. Connection changes do not create environment releases.

Generate keys/salts during the connection action using the official WordPress
secret-key service with a short timeout and bounded response. Parse its fixed
constant definitions as data, never eval them. On network/format failure use
independent local cryptographic random values. Save once and preserve on repeated
setup, connection changes, restarts and upgrades. Read/inspect never generate
salts. A complete legacy environment-based configuration is imported during
preparation without rotating its secrets; persisted JSON then takes precedence.

The connection form prefills its non-secret values through operation read support;
never return database passwords or salts. Initial site title and WordPress
administrator details and initial public address are collected in the following
install Action. Site settings later reads and updates title, tagline and address
without requiring database credentials. Connection edits preserve the saved URL.
The saved HTTPS URL
is the single canonical origin for WordPress and installation. The dashboard
message resolves the platform public hostname and WordPress can redirect to the
saved canonical origin. Changes do not rewrite existing content links.

The public URL field declares `default: "{url}"`; the frontend substitutes the
full public service HTTPS origin. A saved custom URL returned by read takes
precedence. Users can edit the prefilled address before connecting the site.

Keep MariaDB separate and private, using the existing required `data` volume and
`/srv/data/mysql` datadir. Do not introduce `/data/mysql` for this app. Its existing
Actions flow creates a dedicated wildcard-host (`%`, equivalent to `*`) user and
matching database. WordPress receives only that site's credentials, never MariaDB
root credentials. Users copy their own site password from MariaDB Actions into
WordPress's connection Action. There are no calls from WordPress RPC to
MariaDB RPC, no platform credentials in the jail, no automatically generated
cross-service credentials and no database creation from the WordPress image.

## Post-install and Actions

Use the existing Lua SDK and `/usr/local/libexec/angelbase-svc-rpc`:

| Operation | Placement and behavior |
| --- | --- |
| `site.configure` | Post-install and Actions; MariaDB selector and database name/user/password; non-secret prefill; atomic private volume configuration |
| `site.install` | Post-install and Actions; site title, public URL with `{url}` default, admin username/email and `password_random` password |
| `dashboard.open` | Post-install and Actions message, linking to `/wp-admin/` |
| `site.settings` | Actions form with non-secret prefill for site title/tagline/public URL; updates the address without database credentials |
| `database.upgrade` | Actions-only manual database schema upgrade; no input fields, one submit button |
| User table | Read-only WordPress users; header create, hidden row password-change/delete forms |

Installation uses the existing starting-cell RPC support, not a new provisioning
job API. The launcher waits before starting Apache for an uninstalled site. This
prevents public browser installation without needing a new routing gate. Inspect
must expose installation availability while the cell is starting, distinguishing
missing configuration, unreachable database, fresh database, installed site and
partial installation. Keep fast inspection bounded; only invoke performs bounded
connection retries within the runner's ten-minute invocation deadline.

Serialize setup per site. Test database connectivity and verify that the selected
database has no tables before first installation. Never infer an empty database
from a failed `wp core is-installed`. Invoke WP-CLI with a literal argument array
and supply `--prompt=admin_password` input through the process helper's stdin
pipe. A credential file, `/dev/stdin`, `/dev/fd` or a TTY is unnecessary. Suppress
child output and return controlled progress/failure codes.

After interruption, verify installation, configured URL and expected initial
administrator before accepting a retry as successful. Existing partial tables
must produce a recovery-required result without reinitialization or deletion.
After completion, disable install with an explanation; later password changes
use a separate operation. A successful install advances its post-install step.
Opening the dashboard link uses the existing message/Continue behavior. Skipping
the install action leaves a fresh site waiting and explains how to return to
Actions; it never exposes browser installation as a fallback. Inspect/read must
not change WordPress state or mark provisioning complete.

### Manual database upgrade RPC

The chosen database-upgrade mechanism is an explicit `database.upgrade` RPC action
that runs the new core image's WP-CLI database upgrade procedure. It is available
in Actions when the installed site's schema needs upgrading, outside the initial
post-install sequence. Do not run it automatically on boot or add a button field
type: existing form operations accept an empty fields object and already render
their submit button.

```json
{
  "database.upgrade": {
    "title": "Upgrade database",
    "description": "Upgrade the database for this WordPress release. Save a matching database backup and content snapshot first.",
    "fields": {},
    "submit_label": "Upgrade database"
  }
}
```

Inspect compares the installed database schema version to the pinned core's
expected version without migrating anything. An equal version disables the action
with an already-current explanation. A database from newer core disables it with
an incompatible-image explanation; never attempt a schema downgrade. An
uninstalled, partial or unreachable database produces a controlled diagnostic
rather than being treated as needing an upgrade.

Invoke checks state again, serializes mutations, executes `wp core update-db`
through literal argv, checks the resulting schema, and reports controlled progress
and success only after verification. Concurrent or repeated calls must be safe;
request-key retries reuse the existing run. A fresh request after an already
completed migration can report already current. A failure or uncertain outcome
preserves data and keeps normal WordPress traffic gated; no automatic restore,
rollback or hidden migration retry is attempted. Backup creation remains manual.

The action must be reachable on the release containing the new core. Existing
Actions target the current release, not an arbitrary candidate. Implemented
runtime-local approach: for an installed site needing migration, start Apache in
a static maintenance-only mode so its port can become ready and the new release
can become current; gate all WordPress PHP requests until the explicit upgrade
passes. The maintenance response should be HTTP 503, while the current runner's
readiness probe is TCP-based. Keep the upgrade operation available in this state,
with SDK inspection status ready for actions even while site traffic is gated.
After success, remove the gate and verify the real site without changing the
shared PHP supervisor. Validate the complete deployment/promotion flow and
old/new cell overlap before relying on this approach. Fresh uninstalled sites
retain their separate starting-cell post-install flow.

This app-local upgrade gate does not implement WordPress's native `.maintenance`
file or promise maintenance protection for dashboard plugin/theme updates.

### WordPress user table

Reuse read-only tables and hidden table actions. List stable user ID with a
revision from public account metadata; display username, email and role without
password hashes. Use a paged read and a direct row lookup. The table header opens
user.create with username/email/password_random and a supported built-in role;
row menus open password.change and destructive user.delete. Forms use the shared
modal and existing focus cleanup, without duplicate headings or custom styling.

Re-resolve and recheck user identity before mutation and serialize adapter calls.
Deletion protects the final administrator and refuses to delete accounts that
own content; do not silently delete or reassign posts. Explain the dependency so
users can handle reassignment in wp-admin first. Do not add bulk operations,
multisite support or plugin/theme management tables in this first pass.

Use the existing browser password generator and copy flow. `--skip-email` only
suppresses WordPress's installation email: angelbase does not currently deliver
initial credentials. Users must save the generated password before submission.
General WordPress email delivery requires separately configured outbound mail.

Invokes automatically use the accepted operation-run/activity pipeline; discovery,
prefill, table reads and message navigation remain read-only exclusions. Keep
credentials, salts, SQL and WordPress user records out of activity details.

## Apache and WordPress behavior

Retain the existing FPM socket, process supervision, environment inheritance,
FIFO logging, PHP settings and OPcache defaults. Add WordPress-specific rules
through `ANGEL_APACHE_INCLUDE`, including filesystem authorization for both core
and the real `/srv/wp-content` target. Override `AllowOverride All` with
`AllowOverride None` on both paths. Add permalink rules, preserve authorization,
deny update/rollback staging directories, deny direct access to configuration,
and deny script requests under uploads without disabling plugin/theme PHP.
Validate the generated configuration with the actual `httpd -f ... -t` invocation
and test URL/path-info and filesystem authorization on the real server.

Keep `FS_METHOD=direct`, `DISALLOW_FILE_EDIT=true`, `WP_AUTO_UPDATE_CORE=false`,
and `WP_TEMP_DIR=/tmp/wordpress`. Do not set `DISALLOW_FILE_MODS` or globally disable
the automatic updater: these would interfere with extension management. kproxy
already overwrites `X-Forwarded-Proto`; the PHP configuration must respect the
trusted ingress boundary when translating it to HTTPS state. Confirm redirects,
secure admin cookies, and loopback/WP-Cron requests through the real proxy.

## Updating WordPress: agreed behavior

- Core files are pinned to a runtime image; core updates require a new image and
  deployment. Do not offer `wp core update` against the read-only document root.
- Database upgrades use the explicit database.upgrade RPC described above, with
  no input fields. Boot detects schema state and gates normal WordPress traffic;
  it never automatically migrates the database.
- Plugins/themes retain normal WordPress dashboard install/update behavior on
  the content volume, including normal scheduling and opt-in auto-update behavior.
  Add no custom update workflow, hooks, traffic pause, maintenance routing,
  automatic snapshots or FPM restart/cache-reset behavior for extension updates.
- Preserve the existing 120-second OPcache timestamp-check default and WordPress's
  own invalidation behavior. Test dashboard updates without adding a replacement
  cache-management mechanism.
- WordPress's native `.maintenance` marker cannot be written beside read-only
  core. Document that existing limitation; no workaround for plugin/theme updates
  is part of this feature. The database-upgrade gate is a separate narrow runtime
  requirement, not a general platform maintenance feature.
- Keep existing deployment rollback behavior. Reverting an image does not restore
  the database or content volume. Add no automatic restore, compatibility rollback
  controller, backup prerequisite enforcement or new rollback UI.
- Add no new Stay current policy or platform rollback behavior in this feature.
  Document schema compatibility and the explicit database-upgrade action so users
  understand what deploying or reverting a core image changes.
- Validate the proposed database-upgrade maintenance-only promotion flow. Actions
  must reach the new core image before schema migration; tests exercise release
  targeting, gated traffic, failure recovery and old/new cell overlap.
- Existing backup/restore tools remain available manually. Explain that content
  snapshots and database backups must match for site recovery; this feature adds
  no coordinated cross-service backup or restore mechanism.

## Implementation sequence

1. Implement the [service field plan](service-field-plan.md): scalar endpoint
   contract, private-network eligibility, typed required configuration, shared UI,
   transport and new r6 SDK compatibility. This is independently reviewable.
2. Add the WordPress runtime on r6: unchanged PHP launcher copy, pinned build
   assets, read-only config/core, content symlink/seed, Apache include and wrapper.
3. Add the Lua descriptor/helpers and PHP/WP-CLI bridge for state inspection,
   installation, manual database upgrade, prefills and user-table operations. Use absolute argv and stdin;
   install executable helpers in libexec, never on the content volume.
4. Add contract/fixture tests plus a real PHP/Apache/WordPress/MariaDB integration
   suite using separate application/database processes and persistent test storage.
   Keep Linux integration separate from required FreeBSD jail acceptance.
5. Update runtime authoring instructions and implementation/activity docs to
   describe the actual shipped behavior and required rebuilds. Do not mark this
   planning document as implemented until those steps pass.
6. Deploy backend, rebuilt runner and frontend; apply/build r6 ready, then
   WordPress, then create a test site. Do not sync/build/deploy during planning.
   Existing PHP and MariaDB runtime definitions and existing r5 children remain
   unchanged by this feature.

Automatic core-file/schema upgrades, automatic database provisioning, new plugin/
theme update or rollback behavior, coordinated site backups and general proxy
maintenance are excluded from initial implementation. Existing
backup tools can be used manually, with the matching-set limitations documented.

## Acceptance and rollout

Test fresh installation, double-submit serialization, disconnected/nonempty/partial
databases, password redaction, and idempotent seeding. Verify manual MariaDB user
creation plus endpoint selection on a shared network, rejection across networks,
missing/stale configuration, wrong credentials and safe retries without modifying
existing database objects. Assert that the WordPress package manifest contains no
MariaDB/MySQL server and that its PHP launcher matches the source exactly.
Verify admin login, permalink requests, plugin/theme install and update, uploads/thumbnails, static upload rules,
private staging directories and read-only core. Redeploy with the same content
and database and verify persistence. Test the no-field upgrade action, equal/newer
schema checks, maintenance-only promotion, failed/unknown upgrade behavior and
opening normal traffic only after verified success. Restore a matched backup
into an isolated site.

Use a pinned WordPress version compatible with the copied PHP 8.5 package set;
validate the exact FreeBSD package/jail combination. Existing tables, messages,
activity and starting-cell support cover the application operations. The service
field itself still requires backend, runner/protobuf, frontend and SDK changes,
including a runner rebuild and the new base described in the paired plan.

## References

- [WordPress PHP compatibility](https://make.wordpress.org/core/handbook/references/php-compatibility-and-wordpress-versions/)
- [WP-CLI install](https://developer.wordpress.org/cli/commands/core/install/)
- [WP-CLI installation detection](https://developer.wordpress.org/cli/commands/core/is-installed/)
- [WP-CLI database upgrade](https://developer.wordpress.org/cli/commands/core/update-db/)
- [WordPress maintenance mode source](https://developer.wordpress.org/reference/classes/wp_upgrader/maintenance_mode/)
- [Automatic updater controls](https://developer.wordpress.org/reference/classes/wp_automatic_updater/is_disabled/)
- [HTTPS proxy configuration](https://developer.wordpress.org/advanced-administration/security/https/#using-a-reverse-proxy)
- [Apache configuration sections](https://httpd.apache.org/docs/2.4/sections.html)
- [WordPress opcode invalidation](https://developer.wordpress.org/reference/functions/wp_opcache_invalidate/)

## Implemented verification

The implementation uses the complete php-8-apache package list and its exact
launcher bytes. WordPress-specific rules extend the existing Apache include hook.
There is no MariaDB/MySQL server package in the WordPress manifest. Core and
WP-CLI downloads are version-pinned and SHA-256 checked at template build time.

The native suite verifies manual credentials, unrelated-database preservation,
installation retries, WordPress user actions and final-admin protection,
prefilled settings, read-only core, persistent content, administrator login,
pretty permalinks, upload/staging/config access denials, media thumbnails, native
FPM plugin/theme installation and updates, manual schema upgrade/gating, refusal
to downgrade newer schemas and absence of plaintext passwords from query logs.
Canonical URL configuration is allowed to override saved WordPress options;
install retry verification still checks the expected original site/user metadata.
Connection-action URL changes do not rewrite existing content links.

See [the operational guide](https://github.com/lemnicloud/runtimes/blob/master/catalog/wordpress/README.md) for
configuration, limitations, native test commands and rollout order.
