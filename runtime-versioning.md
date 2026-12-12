# Runtime configuration in local files

Status: implemented in `runtimes/runtime.py`.

The full editable configuration lives in `runtimes/catalog/<runtime>/`.
PocketBase remains the operational store used by runners and services. This is
an operator pull/plan/apply/sync workflow, not a server startup reconciler or a new
runtime database schema.

## Representation

`runtime.json` is a versioned format (currently `format: 1`). Its `runtime` object
contains the runtime's editable scalar/JSON fields. `parent` and `pools` refer to
names instead of instance-specific record IDs. `files` is an ordered list of
`{path, source, mode?, owner?}` entries. Contents live under `rootfs/`;
`setup_commands` is an ordered list of script sources under `setup/`. `text` maps
example source/build-script fields to files under `examples/`. `icon` references
an SVG/PNG/WebP file, or is null to represent no icon.

Arrays retain their original order; null and empty arrays remain distinct.
Scripts and text retain exact UTF-8 bytes, including CRLF and trailing newlines.
This matters because the existing template definition hash includes JSON array
order and script/file contents. All file permissions and ownership come from
explicit metadata, independent of the checkout's filesystem permissions.

The manifest is authoritative: only referenced assets are included. Absolute
sources, traversal paths and symlinks are rejected. Duplicate JSON keys, duplicate
template paths, unknown fields and target schema mismatches fail validation.
The existing backend remains responsible for full runtime semantic validation.

## Workflow and boundaries

`runtime.py pull <new-directory>` reads all runtimes as a superuser, including
hidden and disabled bases, fetches icons, and publishes the local directory only
after a complete successful export. Existing destinations are never overwritten.
It does not fetch services, service secrets, build logs or historical versions.

`validate`, `plan`, and `apply` accept either a catalog directory or a single
runtime directory containing `runtime.json`. A single-directory operation loads
only that runtime; its parent must already exist on the target.

`validate` loads local definitions without network access. `plan` reads the target
and prints create/update actions with changed field names. `apply --write` makes
those changes using the existing PocketBase record API; it resolves references
and preserves existing IDs by matching runtime names. `sync --write` applies in
dependency order and waits for each runtime template build to become ready.
`rebase <catalog> <base>` moves every local non-base runtime's `parent` to the
named base; `--dry-run` previews the changes without writing. Renaming a runtime
requires an explicit database migration; renaming a directory alone is
insufficient. Missing local records do not cause deletion.

New/enabled/expanded bases apply before children; disabling or shrinking bases
happens after child changes. Pools must already exist. Writes are sequential,
not atomic across multiple runtimes. Backend validation or network errors may
leave earlier operations applied; a new plan shows what remains. Plan/apply is
not an optimistic concurrency protocol: coordinate operator edits during apply.

The backend's existing hooks own definition hashes and new version queueing.
Hashes, IDs, timestamps, runtime_versions, snapshots, build results and release
references are deliberately not source configuration. Git rollback restores
configuration and may queue another build; it does not rewind deployed services.
No automatic refresh, deployment, or apply runs when these files change.

## Export verification

Before the first apply, export the catalog from the target deployment and run a
read-only comparison against it. A clean comparison should report zero changes;
only then apply. No runtime records are written by `pull` or `plan`.

The schema includes `compiled_default`, `target_binary_example` and
`target_binary_example_editor`, and may omit `audit_policy` on older targets. The
tool handles these known variants but requires each catalog to match its
target's actual field set. Unknown future fields block export/apply so
configuration cannot be silently lost.

Tests cover exact round trips, null arrays, ownership, icons, no-op plans,
changed-field updates, parent resolution/order, schema drift, unsafe sources,
duplicate keys/paths and destination overwrite protection. Applying to a
deployment is an operator action and is not exercised by the test suite.
