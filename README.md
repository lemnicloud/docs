# angelcloud docs

Design documents for angelcloud.

- [install.md](install.md): set up angelcloud on a single host from scratch
- [deploy.md](deploy.md): update a host that is already running
- [log-ingest.md](log-ingest.md): tail the edge access log into VictoriaLogs
- [architecture.md](architecture.md): components, data flow, configuration, observability, MVP order
- [namespaces.md](namespaces.md): resource ownership and access control
- [credits.md](credits.md): charging, the one-hour forecast, and stopping when the balance is below zero
- [collections.md](collections.md): PocketBase collection schemas and access rules
- [networks.md](networks.md): private networks between a namespace's services
- [monitoring.md](monitoring.md): the console's Logs & monitoring tab, Grafana per namespace
- [frontend.md](frontend.md): console stack, design system, and the public landing page

- [Volume file manager](volume-files.md): browser, transfers, editor, and runner protocol.
- [S3 API](s3.md): volume buckets, storage keys, and the namespace endpoint.
- [Runner control](runner-grpc.md): the gRPC session between the backend and a runner, including snapshots, files, and shells.
