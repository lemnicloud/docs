# Off-host volume exports

Google Drive is the first destination for the `volume.export` scheduled job.
Users see **Volume export**, **Google Drive account**, and **Connect Google Drive**.
No transfer-tool configuration, tokens, or OAuth client credentials appear in the
console. This implementation uses Google's API directly; it has no rclone runtime
or shared-library dependency.

## Provider boundary

- `backend/backup` owns stable-snapshot archiving and the small `Destination`
  interface: find an existing export, upload an archive, and prune owned exports.
- `backend/backup/googledrive` implements Google's resumable upload protocol,
  app-private ownership markers, and retention. It accepts no filesystem paths.
- `backend/internal/platform/backup_connections.go` owns Google's OAuth flow and
  the control-plane provider registry. Each provider builds its typed destination
  credentials from an encrypted namespace connection.
- `runner/internal/agent/volume_backups.go` binds a destination to a captured
  snapshot. Its adapter is the only runner code selecting a provider.
- `frontend/src/components/backup-providers/google-drive.tsx` contains Google's
  account management UI for Settings → Integrations, the schedule selector, and
  the OAuth callback. The schedule form stores a connection ID.

Another provider needs its own destination implementation, connection setup UI/API,
provider registration (including its safe file URL builder), and typed destination
message. Snapshot capture, archives,
scheduled-job dispatch, completion tracking, and history stay shared. Arbitrary
remote configurations or user-controlled commands are not accepted.

## Operator setup

Create a Google Cloud **Web application** OAuth client, enable the Google Drive
API, and register this exact authorized redirect URI for the deployment:

`https://angelbase.example/app/google-drive/callback`

In the operator PocketBase dashboard at `/_/`, create one `platform_config`
record with `key = storage.export.google_drive`, `scope = global`, and this JSON `value`:

```json
{
  "client_id": "YOUR_GOOGLE_CLIENT_ID",
  "client_secret": "YOUR_GOOGLE_CLIENT_SECRET",
  "redirect_url": "https://angelbase.example/app/google-drive/callback"
}
```

These settings are read on each connection/backup request; saving changes takes
effect without a backend restart. The record is operator-only and never enters
general runner configuration. Only an assigned export receives its destination
credentials. Deleting this record disables new Google Drive connections/exports.

Publish the OAuth consent
screen for production use; Google's external Testing mode can issue short-lived
refresh grants. The requested scope is `https://www.googleapis.com/auth/drive.file`.
No full-Drive access is requested. See Google's [scope guidance](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)
and [upload protocol](https://developers.google.com/workspace/drive/api/guides/manage-uploads). Every connection creates an `angelbase exports`
folder; this avoids requiring a broad Drive listing permission or Google Picker.

The operator client credentials remain platform secrets. They are sent only to
the assigned runner along with the namespace connection's refresh token for an
active backup. The runner never passes them into a tenant jail or command line.

## User flow

1. Open namespace **Settings → Integrations** and connect a named Google Drive
   account in the authorization popup. Writers can connect/disconnect; readers
   can see account labels and open their folders. If the browser separates the
   popup's opener, close it after confirmation and select **Refresh accounts**.
2. Open **Scheduled jobs**, create a schedule, and choose **Volume export** with
   its source volume.
3. Select an existing connected account. **Manage integrations** opens Settings
   in a new tab to preserve the unsaved schedule. The account selector refreshes
   when returning to the schedule tab.
4. Choose a UTC schedule and keep-all or keep-latest retention.
5. Save; **Run now** can test the schedule. Successful runs link to their exported
   file in Drive. A retained history entry's file may later expire under retention.

New connections create `angelbase exports`. Existing connection
IDs, remote folder names, files, and schedules are preserved; no migration or
remote folder rename runs.

Disconnect removes the saved credential and stops future exports using it. It
leaves files in the user's Drive. An upload already running can finish. To
reconnect, create a connection and update the schedule's selected destination.

## Lifecycle and ownership

The scheduler queues an export record and a temporary native snapshot in one
transaction, with the existing actor/namespace checks and overlap prevention.
Temporary snapshots are excluded from the customer snapshot list. Their deletion
is blocked while an export is active. The runner takes the existing snapshot read
lock for the upload, so reconciliation cannot destroy it midway. At most two
exports run concurrently per runner.

The captured snapshot is archived as `.tar.zst` using streaming Zstandard
compression, without following symlinks or reading the live volume. File contents, ordinary mode bits, timestamps,
directories and symbolic links are preserved. Internal `._angelcloud*` storage,
`.zfs`, device nodes, sockets and FIFOs are excluded. ACLs and extended attributes
are not exported. Memory is bounded by the archive buffers and an 8 MiB upload
chunk plus the bounded Zstandard encoder buffers (one compression worker, 1 MiB
window); no volume-sized staging file is created.

The archiver and uploader must both succeed. Complete Drive files have app-private
backup, namespace and schedule IDs. A retry/restarted runner first looks up a
completed file for the same backup ID. Incomplete uploads are never reported as
successful. A lost runner process restarts the archive from the same captured
snapshot; byte-level upload-session state is not persisted across process restarts.
A transfer failure is visible in run history; a new manual run captures a new
recovery point. Google upload sessions which never complete are left to expire.

Retention runs after a successful export and affects only files created by the
same schedule, in the selected connection's folder and namespace. It never
mirrors deletions from the source volume. A retention failure preserves the new
backup and is shown as a warning. Deleting a schedule keeps its existing exports.

On success or failure, the backend queues temporary-snapshot deletion. Run
completion is persisted separately from snapshot cleanup. Backend reconnects do
not interrupt healthy uploads. A missing previously captured snapshot fails the
export rather than silently creating a different recovery point.

## Billing

Each run is charged for the uncompressed file data it archives, at `storage.export_per_mb`, when it finishes. A new run needs a balance above zero. Run history shows **Data exported** per run, and the schedule editor shows the estimated cost per export. See [credits.md](credits.md#volume-exports) and the [plan](volume-export-transfer-plan.md).

## Deployment

Zstandard exports require the runner's `CAPABILITY_VOLUME_BACKUPS_ZSTD`
capability. Deploy updated runners before the backend to avoid skipped schedule
occurrences. Only `.tar.zst` export requests are accepted by the runner.

## Recovery and limits

An export is a full file archive, not a ZFS send stream or an incremental backup.
Native ZFS encryption is not carried into the archive; anyone with access to the
exported file in Google Drive can read it. New files use Drive's default private
permissions; users control subsequent sharing.
Google Drive capacity and API quotas apply. Each connection's token is encrypted
with its namespace key and is never returned by the API or included in job
configuration/history/activity. OAuth state is random, one-use, user/namespace
bound, expires after ten minutes, and uses PKCE. A backend restart invalidates
pending authorization windows; users can reconnect.

Archives can be downloaded from Drive and restored by an operator into a new
volume. Extract new exports with a Zstandard-capable tar tool, such as
`tar --zstd -xf export.tar.zst` (GNU tar).
Automated console import is not included. Filesystem snapshots are
crash-consistent; database-native backup hooks are not included. Protecting all
angelbase metadata and recovering the platform itself still requires a separate
backend database backup and a separately secured copy of `platform.key`.
