# Log ingest

`log-ingest/` is a separate program, `caddy-vlogs`. It tails the edge access log and posts each JSON line to VictoriaLogs.

Cell stdout and stderr do not go through it. The runner still pushes those, one namespace per request. This program exists because Caddy only appends `caddy-access.log`. Nothing else was reading that file.

## Invariants

- The tenant is the top-level string `logs_account_id`, parsed as a canonical base-10 integer that fits in 32 bits. It is sent as the VictoriaLogs `AccountID` header. `ProjectID` is the configured value, 0 unless changed.
- `"0"` is a real tenant. It is the edge's own requests. A bad or missing account is not rewritten to 0.
- One HTTP body contains one tenant.
- The source checkpoint moves only after the line is in the local queue and that write has been `fsync`ed.
- Delivery is at least once. A retried request can duplicate a line that VictoriaLogs already stored.
- The queue has a maximum size. Past that, reading waits. Records are not dropped to make room.
- The original object is kept, including nested headers. `_time` is added from `ts` as UTC RFC3339Nano. `ts` is left in place.

The program, the example config, the FreeBSD rc script, and the failure table are in `log-ingest/README.md`.

## Where it runs

On the edge host, next to Caddy. It only needs to read `/data/log/angelcloud/caddy-access.log` and to reach `logs.victorialogs_url`. The backend does not install it and does not watch it.

The managed host uses `log-ingest/deploy/angelcloud-caddy-vlogs.service/ansible.yaml`, installed at `/data/srv/apps/angelcloud-caddy-vlogs.service`. Copy the FreeBSD binary to `bin/caddy-vlogs` and run that playbook. See [deploy.md](deploy.md).
