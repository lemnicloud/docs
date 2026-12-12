# Log ingest

`kproxy-logs-ingest/` is a separate program, `kproxy-logs-ingest`. It tails the edge access log and posts each JSON line to VictoriaLogs.

Cell stdout and stderr do not go through it. The runner still pushes those, one namespace per request. This program exists because kproxy only appends `kproxy-access.log`. Nothing else was reading that file.

## Invariants

- The tenant is the top-level string `logs_account_id`, parsed as a canonical base-10 integer that fits in 32 bits. It is sent as the VictoriaLogs `AccountID` header. `ProjectID` is the configured value, 0 unless changed.
- `"0"` is a real tenant. It is the edge's own requests. A bad or missing account is not rewritten to 0.
- One HTTP body contains one tenant.
- Every line has the stream label `source` set to `http`. Cell logs from the runner use `source` `app`.
- The source checkpoint moves only after the line is in the local queue and that write has been `fsync`ed. Lines are synced in groups, at most 1,000 lines or 200 ms at a time.
- Delivery is at least once. A retried request can duplicate a line that VictoriaLogs already stored.
- The queue has a maximum size. Past that, reading waits. Records are not dropped to make room.
- The original object is kept, including nested `tls` and the other request fields. The top-level `msg` is an Apache combined line with the duration added at the end (`127.0.0.1 - - "GET /path HTTP/1.1" 200 2326 "https://example/" "Mozilla/5.0" 14ms`), because Caddy's own message is the constant `handled request` and that is what VictoriaLogs shows as `_msg`. The time stays in `_time`. The host is not included. The path is Caddy's `uri`, including the query string. A missing user, referrer, user agent, or response size is `-`. Each name in `request.headers` and `resp_headers` becomes one string. A repeated name is joined with a newline instead of staying a JSON array. `_time` is added from `ts` as UTC RFC3339Nano. `ts` is left in place.

The program, the example config, the FreeBSD rc script, and the failure table are in `kproxy-logs-ingest/README.md`.

## Where it runs

On the edge host, next to kproxy. It only needs to read `/data/log/angelcloud/kproxy-access.log` and to reach `logs.victorialogs_url`. The backend does not install it and does not watch it.

The managed host uses `kproxy-logs-ingest/deploy/kproxy-logs-ingest.service/ansible.yaml`, installed at `/data/srv/apps/kproxy-logs-ingest.service`. Copy the FreeBSD binary to `bin/kproxy-logs-ingest` and run that playbook. See [deploy.md](deploy.md).

## Direct S3 activity admission

With `activity.enabled`, the collector additionally serves a root-only Unix HTTP
socket. It accepts bounded allowlisted metadata at `/accepted`, appends to a
separate durable WAL and returns 204 once the record is fsynced. Kproxy waits for
that acknowledgement before confirming a logical S3 mutation to its runner. A full
or unavailable queue refuses admission; it never silently discards activity or
accepts file data. This queue is independent from access-log batching and
quarantine.

Admissions share fsyncs: one admission syncs at a time, and its sync covers every
record appended before it started, so the others waiting return without syncing
again. Each still answers only after its own record is durable.

Delivery remembers how far it has read the journal instead of reading the backlog
again, and wakes when a record arrives. It posts up to 100 records at a time to
the backend's authenticated `/internal/storage/activity/batch` endpoint, which
stores them in one transaction and answers each with 204, or 400 or 403 for a
record that will never be accepted. Those are acknowledged with one journal write
per batch. A 503, a network error or any other answer leaves the batch to be sent
again with backoff; each record's stable operation key (`direct-s3:<edge>:<request
id>`) deduplicates replay. If the backend doesn't have the batch endpoint yet
(404 or 405), records go one per request to `/internal/storage/activity`.

The socket defaults to `/var/run/kproxy-activity.sock`, its journal to
`<storage.path>/activity-v1`, and its bound to 64 MiB. The backend base URL is
configured separately from VictoriaLogs. Edge credentials come from the protected
environment (`KPROXY_EDGE_ID` and `KPROXY_TOKEN`), never collector YAML. Access logs
retain trusted namespace/volume identity and presigned-URL redaction; add
`volume_id` to VictoriaLogs stream fields when migrating the collector.
