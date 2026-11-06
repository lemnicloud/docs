# Volume file manager

The Storage volume list offers **Browse files** to namespace writers (owners,
admins, and developers). The console route is
`/app/ns/<namespace>/storage/<volume-name>/files?path=<relative-directory>`.
Viewers cannot list, read, download, or mutate volume contents. The browser is
full width and includes hidden files, folders-first sorting, 200-entry pages,
multi-selection, and a text editor. Archives, directory downloads, permission
editing, cross-volume operations, and resumable transfers are not included.

## Public API

All paths are relative to the selected volume; empty path denotes its root.
Authentication uses the existing user Authorization header, except redeemed
single-use download tickets. Authorization is checked against the volume's
namespace `writers`, not a client-supplied namespace or Unix identity. Files are
owned by the existing `svc` UID/GID 1000. Changes require an approved account, matching
other console mutations. Reads and downloads do not require verification.

- `POST /api/volumes/{id}/files`: JSON operation. `op` is `list`, `read`, `write`,
  `create`, `mkdir`, `rename`, `move`, `copy`, or `delete`. Common fields: `path`,
  `destination` (complete target path for copy/move/rename), and `replace`.
  Mutations are single-item; the UI executes batches sequentially and reports
  each completion, failure, or skip. It never retries mutations automatically.
- `list` accepts `sort` (`name`, `size`, `modified`), `desc`, and a one-based
  `page`. Subsequent requests include the previous response’s `next` cursor
  as `cursor`; absence of `next` marks the final page. Response contains `entries`
  and `total`; entries contain `name`,
  `type`, `size` in bytes, and UTC `modified`. Directories always sort first.
  The runner scans the directory but retains only 200 candidate entries in memory.
  A live directory can change between pages; refresh before relying on a listing.
- `read` returns UTF-8 `content` and a SHA-256 `revision`, limited to 2 MiB.
  Binary files (invalid UTF-8 or NUL-containing) and larger files are download-only.
  `write` requires `content` and the revision from the last read. A stale revision
  returns 409; a successful save returns the new revision. The revision is checked
  before staging and immediately before publication. This detects changes but is
  not a transaction with an application writing to the same file.
- `PUT /api/volumes/{id}/files/upload?path=...&replace=true|false`: raw binary
  body, streamed with no application size cap. This route disables PocketBase's
  ordinary body-size limit only for uploads. The JSON operation route allows
  16 MiB to accommodate JSON escaping of a 2 MiB text file; ordinary API routes
  retain their existing limits. File operations override PocketBase’s absolute
  five-minute HTTP read/write deadlines with sliding inactivity limits on these
  routes only. Uploads enable HTTP full-duplex responses so an early failure does
  not require consuming the entire request body. Uploads unwrap PocketBase’s
  replayable request reader so contents are never copied into the control plane’s
  temporary files; the upload goroutine is stopped and joined before the handler returns.
- `POST /api/volumes/{id}/files/download`: JSON `{path}` returns `{url}`. The URL
  contains a random, single-use ticket valid for 60 seconds. Redemption at
  `GET /api/volume-files/download/{ticket}` rechecks that the user still exists,
  has writer access, and the volume is ready. No account token appears in the URL.
  Download responses use attachment disposition, a fixed content length,
  `application/octet-stream`, `nosniff`, and `no-store`. A changing file can yield
  an inconsistent download; a shorter stream is reported as an interrupted transfer
  by the browser. This is not a database backup facility.

Error responses use the existing API error envelope: 409 for a collision/stale
revision, 413 for oversized editor content, 415 for non-text content, 507 for
quota/disk exhaustion, and 503 for an unavailable/unready runner. Filesystem
paths on the runner are not exposed in error messages. After a disconnect, refresh
before retrying a change: its final status may be unknown.

## Runner bridge

The browser routes stay HTTP. The backend sends each operation to the volume's runner on the open gRPC session. Metadata results come back on that session. Uploads and downloads use the Transfer stream, in 1 MiB chunks, with a 90 second idle limit. The control plane does not store the bytes.

Dispatch needs a fresh runner heartbeat, a gRPC session seen within 75 seconds, and fewer than 64 operations for that runner. An unavailable runner, a session outside that window, or shutdown is 503. The cap is 429. Transfer checks the volume assignment and the original user's access again before bytes move. The runner checks its latest snapshot before it opens the volume. List, stat, and download share the volume lock. Writes, deletes, copies, and the console file browser take it exclusively. A browser disconnect cancels the operation. Cancellation cannot undo work already committed. Completed batch items stay completed. Reconciliation uses the same per-volume lock without waiting while holding its global mutex. It retries dataset resize and destruction on a later pass. S3 access is described in [s3.md](s3.md).

## Filesystem behavior

The runner opens the ZFS dataset mountpoint, then accesses each path component
through directory descriptors using `openat` and `O_NOFOLLOW`. Absolute paths,
parent traversal, root mutation, and any path component whose name starts with `._angelcloud` are rejected. Symlinks
are listed but never followed or copied. Rename/delete operate on the link itself.
Special files cannot be opened, copied, moved, or deleted through this API.

Uploads and text saves stage under `._angelcloud-storage/upload` in the destination directory,
assign svc ownership, preserve an overwritten regular file's mode, sync, and publish.
New regular files use hard-link publication to avoid overwriting a destination
created concurrently. Copies stage their complete tree before publication;
recursive copy rejects symlinks and special files. Renames/moves reject a target
inside the source subtree. Existing targets require explicit replacement. Replacing
a directory replaces its entire contents rather than merging them. Directory
publication reserves the target first; populated concurrent destinations are not
implicitly removed. These operations serialize file-manager requests, but do not
lock out a live application's own filesystem changes.

Temporary staging is removed on ordinary error/cancellation. Regular file replacements use atomic rename. Directory replacements
move the old target aside until the new target is published, then remove it. A process crash
can leave a file under `._angelcloud-storage/upload`. Those names are omitted from listings and refused by stat, read, write, delete, rename, and copy. A failed
cleanup must not be mistaken for an application-consistent rollback.

Attached volumes remain writable in the manager. The UI explicitly notes that
live writes can disrupt an application. No restart, detach, archive, or database
backup is performed implicitly. Replacing large files can temporarily require
space for both versions; quota exhaustion leaves the existing file intact when
it occurs during staging.

## Validation

The backend and runner share API definitions from the backend repository.
See [runner-grpc.md](runner-grpc.md) for the runner session.

Backend tests cover the browser file routes, gRPC transfer, a 35 MiB upload,
downloads, ticket expiry and replay, authorization, and runner identity.
Runner filesystem tests cover operations, folder paging/sorting, revisions, modes,
interrupted writes, quota-error mapping, traversal, symlink swapping, and FIFOs.
Compile the runner tests for FreeBSD, and run them on the target host:

```sh
# backend repository
go test ./...
# runner repository
go test ./...
GOOS=freebsd GOARCH=amd64 go test -c -o /tmp/volume-file-tests ./internal/agent
# On a FreeBSD host, run /tmp/volume-file-tests -test.run '^TestVolumeFile'
```

On the target host also verify actual ZFS quota exhaustion, svc ownership, upload
cancellation, and dataset deletion while a transfer is active. The portable tests
inject quota failures; they do not create a ZFS pool. Browser acceptance includes
mobile layout, breadcrumbs/refresh, role gating, multi-upload progress/cancel,
conflict prompts, dirty editor navigation, and interruption without losing edits.

Operation logs contain user, volume, action, result, and duration, without file
contents or download tickets. The download handler redacts its ticket path before
the standard request logger runs. Configure reverse-proxy access logs to redact
`/api/volume-files/download/*` as well; those logs are outside the application.
