# Runtime file ownership

The `runtimes.files` JSON array accepts an optional `owner` on each file:

```json
[
  {"path": "/home/svc/config", "contents": "example", "mode": "0600", "owner": "svc:svc"},
  {"path": "/home/svc/data", "contents": "", "mode": "0600", "owner": 1000},
  {"path": "/home/svc/settings", "contents": "example", "mode": "0640", "owner": "1000:1000"},
  {"path": "/usr/local/bin/start", "contents": "#!/bin/sh\nexec /usr/local/bin/app\n", "mode": "0755", "owner": "root"}
]
```

`owner` can be a JSON integer UID, a numeric string, a username, or a
`user:group` string. Each side of the pair may be a numeric ID or account name:
`svc:svc`, `1000:1000`, `svc:1000`, and `1000:svc` all work. IDs must be
nonnegative integers up to 2147483647. Negative IDs, fractions, empty components,
and malformed names are rejected when the runtime is saved.

As with ordinary `chown`, a user without `:group` changes only the UID and
preserves the existing group. Use `svc:svc` or `1000:1000` when both should be
1000. An omitted or null `owner` leaves ownership unchanged; new files retain
normal runner-process ownership (root). Parent directories are not chowned.

Names are looked up in the template's `etc/passwd` and `etc/group`, never the
runner host. Files are installed after base/ports packages and the built-in svc
user are created, but before `setup_commands`. Users/groups added only by
`setup_commands` are therefore not available for this field. An unknown account
fails the runtime build with an explicit error. No host account lookup or shell
interpolation is used to apply ownership.

Contents are written, ownership applied to the open file descriptor, and then
mode applied. Template-relative filesystem access confines file installation
inside the template root; symlinks escaping it are rejected.

The files field already participates in the runtime definition hash, so changing
an owner queues the normal template rebuild. No collection migration is required.
Deploy the updated runner before using owner fields: older runners do not know
how to apply them. Existing services retain their current release/template until
they move to the rebuilt runtime version through the normal upgrade workflow.

## Runtime build logs

Runtime template builds stream progress to the existing operator build-log stream
(VictoriaLogs account 0), tagged with runtime ID, runtime-version ID, and runner ID.
Each build logs its dataset/snapshot, overall elapsed time, and 12 numbered stages:

1. Decode and summarize the definition.
2. Prepare the ZFS dataset and resolve its mountpoint.
3. Detect package ABI and host OS version.
4. Install package signature trust keys.
5. Install FreeBSD base packages.
6. Install ports packages (explicitly skipped when empty).
7. Create svc, directories, and resolver configuration.
8. Install files and apply ownership/modes.
9. Run numbered setup commands.
10. Refresh linker hints and check shared-library dependencies.
11. Run numbered smoke tests.
12. Clean optional package caches, snapshot, and make the dataset read-only.

Stage lines use a distinct angelcloud prefix, separate from pkg's `[number/number]`
output:

```text
==> angelcloud :: Stage 05 of 12 :: Install FreeBSD base packages :: START
[1/42] Installing example-package...
==> angelcloud :: Stage 05 of 12 :: Install FreeBSD base packages :: DONE in 8.2s
```

Stages log START and DONE with duration, or FAILED with the exact stage and error.
The final summary reports BUILD READY or BUILD FAILED with total duration. Native
commands also log their executable, arguments, elapsed time, and exit failure, while
stdout/stderr continue streaming before the command exits. Setup/smoke command
indices identify their position in the corresponding JSON array.

File messages identify the file index/path, byte count, effective mode, resolved
UID/GID (or unchanged ownership/group), and completion. Errors identify whether
account resolution, directory creation, content writing, ownership, or mode failed.
File contents, environment values, and shell script payloads are not included in
these new summaries. Child commands' own stdout/stderr remain visible as before.
Service deployment build logging retains its existing output behavior.

For example, a file ownership failure identifies Stage 08 of 12 and the affected
file, rather than ending with only a generic runtime-build failure. Empty setup,
ports-package, file, and smoke-test lists produce explicit skip messages.
