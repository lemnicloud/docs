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
