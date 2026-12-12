# S3 transfer metrics plan

Historical plan: the backend S3 relay and its payload metrics have been removed.
The metric names and labels now come from direct runner storage; see [s3.md](s3.md).
The backend-specific implementation details below describe the retired path.

## Goal

Expose two Prometheus counters for object payload bytes transferred through angelbase's S3-compatible endpoint: receive for client-to-volume traffic and transmit for volume-to-client traffic. The counters must support per-namespace and per-volume dashboards, work for single-part and multipart requests, and measure bytes at the backend boundary where S3 HTTP traffic is translated to the runner transfer protocol.

This work measures traffic. It does not change S3 behavior, storage charging, quotas, the runner protocol, or the existing `angelcloud_volume_used_bytes` storage gauge.

## Metric

Add two counter families to the backend's `/metrics` response. Receive and transmit are separate metrics rather than values of a `direction` label:

```text
# HELP angelcloud_s3_receive_bytes_total S3 object payload bytes received from clients by volumes.
# TYPE angelcloud_s3_receive_bytes_total counter
angelcloud_s3_receive_bytes_total{namespace_id="...",volume_id="...",volume="files"} 123
# HELP angelcloud_s3_transmit_bytes_total S3 object payload bytes transmitted from volumes to clients.
# TYPE angelcloud_s3_transmit_bytes_total counter
angelcloud_s3_transmit_bytes_total{namespace_id="...",volume_id="...",volume="files"} 456
```

Labels:

| Label | Meaning |
|---|---|
| `namespace_id` | Owning namespace. Required for the VictoriaMetrics `extra_label` tenant filter. |
| `volume_id` | Stable volume identity. Use this for joins and aggregation across renames. |
| `volume` | Human-readable volume name for dashboards. A rename starts a new labeled series. |

There is no `direction` label. `receive` always means client to S3 volume, and `transmit` always means S3 volume to client. Metric identity distinguishes the directions and prevents accidentally combining them through label aggregation.

Do not add object keys, access-key IDs, users, request IDs, status codes, or multipart upload IDs as labels. They would create unbounded or sensitive cardinality.

The counters are process-local and reset when the backend restarts, as normal Prometheus counters do. If several backend instances serve S3, VictoriaMetrics queries must sum across their scrape instances.

## Exact semantics

The counters measure decoded object payload bytes, not wire bytes.

Included:

- `PutObject` body bytes successfully forwarded by the backend to the runner transfer stream.
- `UploadPart` body bytes successfully forwarded by the backend to the runner transfer stream.
- Full `GetObject` bytes successfully written by the backend to the HTTP response writer.
- Ranged `GetObject` bytes successfully written by the backend to the HTTP response writer.
- Signed, presigned, and anonymous public object transfers.
- Bytes transferred before a request is cancelled or later fails. Those bytes still crossed the measured boundary and consumed capacity.

Excluded:

- HTTP headers, TLS overhead, XML request and response bodies, and Caddy-to-backend protocol overhead.
- AWS chunk framing and trailers. Uploads are counted after `aws-chunked` decoding.
- `ListBuckets`, `ListObjects`, `HeadBucket`, `HeadObject`, deletes, and other metadata operations.
- `CopyObject` and `UploadPartCopy`, because their object bytes do not come from or go to the S3 client.
- Multipart completion assembly, because part bytes were already counted when uploaded.
- File-browser uploads and downloads through `/api/volumes/...`; these counters are S3-only.
- Application access to the same mounted volume and internal ZFS I/O.

The metrics describe payload traffic handled by the S3 endpoint. They are not proof that the client persisted or consumed the complete object, and they are not billing-grade counts of Internet egress.

## Why the backend is the measurement point

The request path is:

```text
S3 client -> Caddy -> backend S3 handler -> gRPC Transfer -> runner -> ZFS
S3 client <- Caddy <- backend S3 handler <- gRPC Transfer <- runner <- ZFS
```

The backend is the only component that can identify all of these at once:

- the request is S3 rather than the console file browser;
- the namespace and volume;
- the transfer direction;
- the decoded upload payload;
- the number of download bytes accepted by the HTTP response writer.

Runner ZFS counters cannot isolate S3 from application and file-browser I/O. Caddy access logs can describe HTTP responses but do not have the stable volume identity or decoded upload stream, and response sizes do not reliably represent interrupted transfers.

## Backend state

Add a small concurrency-safe accumulator owned by `Platform`.

Suggested types:

```go
type s3TransferSeries struct {
	namespaceID string
	volumeID    string
	volume      string
}

type s3TransferMetrics struct {
	mu       sync.Mutex
	receive  map[s3TransferSeries]uint64
	transmit map[s3TransferSeries]uint64
}
```

Add methods with narrow responsibilities:

```go
func (m *s3TransferMetrics) addReceive(volume *core.Record, n int)
func (m *s3TransferMetrics) addTransmit(volume *core.Record, n int)
func (m *s3TransferMetrics) snapshot() (receive, transmit map[s3TransferSeries]uint64)
```

Requirements:

- Ignore zero and negative increments.
- Copy data while holding the mutex, then release it before formatting the Prometheus response.
- Never hold the metrics mutex during request-body reads, response writes, gRPC sends, database calls, or filesystem operations.
- Use `uint64` counters and format them as base-10 integers.
- Initialize the map lazily or in `Register`; zero-value behavior should remain safe for tests that construct `&Platform{}` directly.
- Sort snapshots deterministically before rendering so `/metrics` output and tests remain stable.

The implementation does not need the Prometheus Go client library. The backend already emits Prometheus text format directly, so the new counters can follow the same approach without adding a dependency.

## Upload instrumentation

The S3 upload body currently flows through:

```text
s3Upload
  -> decodeS3Body
  -> callVolume
  -> copyUpload
  -> TransferChunk
  -> runner
```

Instrument the successful `TransferChunk` handoff in `copyUpload`, not `Content-Length` and not the initial HTTP read.

Change `copyUpload` to accept an optional observation callback, for example:

```go
func copyUpload(ctx context.Context, op *fileOperation, body io.Reader, observe func(int)) error
```

After `sendToRunner` succeeds for a chunk, invoke `observe(n)`. The S3 call site passes a closure that increments:

```text
namespace_id = volume.namespace
volume_id    = volume.id
volume       = volume.name
metric       = angelcloud_s3_receive_bytes_total
```

The file-browser call site passes `nil`, keeping its transfers out of the S3 metric.

Why count after `sendToRunner`:

- A successful increment means the decoded payload crossed from the S3 backend path into the runner transfer channel.
- A body read followed by an immediate gRPC send failure should not be reported as forwarded S3 payload.
- If the runner later rejects, loses, or fails to publish the upload, the already-forwarded bytes remain counted because they consumed transfer capacity.

`decodeS3Body` stays ahead of the counter, so an AWS-encoded request containing framing and trailers reports the object bytes rather than its encoded HTTP-body size. If a content hash or CRC fails only at end-of-stream, bytes already forwarded remain counted; the metric measures traffic, not committed objects.

## Download instrumentation

The S3 download body currently flows through:

```text
runner file
  -> TransferChunk
  -> backend s3Download
  -> e.Response.Write
  -> Caddy
  -> client
```

In `s3Download`, retain the byte count returned by the response writer:

```go
n, err := e.Response.Write(chunk.GetData())
metrics.addTransmit(volume, n)
if err != nil {
	return err
}
```

Increment by `n`, not `len(chunk.Data)`. A response writer may accept a partial write before returning an error. This makes client disconnects and proxy failures count only bytes accepted at the backend HTTP boundary.

Count after the S3 response header is established. Error XML written before a download starts is not object payload and must not be counted.

Range requests require no special counter path. The runner already sends only the requested range, and the backend increments by the actual chunks written.

## Prometheus endpoint

The backend's current `/metrics` handler is named `serviceCellsMetric` and emits only `angelcloud_service_cells`. Expand it into the platform metrics handler.

Implementation options:

1. Rename it to `platformMetrics` and have it render both the existing service-cell gauge and the S3 counter. Update the route binding and tests.
2. Keep the current function name and append the S3 counter output.

Prefer the first option because the endpoint will no longer be service-cell-specific.

Rendering rules:

- Preserve the existing `angelcloud_service_cells` output and retention behavior unchanged.
- Always emit both S3 metrics' `HELP` and `TYPE` lines, even when there are no samples.
- Emit one sample per nonzero series.
- Escape label values using the same Prometheus-compatible quoting rules used by the existing metric code.
- Sort each counter family by namespace ID, volume ID, and volume name.
- Keep `/metrics` on the backend's private scrape path; do not expose it through the public storage host.

## PromQL

Total received payload during a selected interval:

```promql
sum by (volume_id, volume) (
  increase(angelcloud_s3_receive_bytes_total[$__range])
)
```

Total transmitted payload during a selected interval:

```promql
sum by (volume_id, volume) (
  increase(angelcloud_s3_transmit_bytes_total[$__range])
)
```

Current receive bytes per second:

```promql
sum by (volume_id, volume) (
  rate(angelcloud_s3_receive_bytes_total[5m])
)
```

Current transmit bytes per second:

```promql
sum by (volume_id, volume) (
  rate(angelcloud_s3_transmit_bytes_total[5m])
)
```

Combined S3 object payload in both directions during the last 24 hours:

```promql
sum(increase(angelcloud_s3_receive_bytes_total[24h]))
+
sum(increase(angelcloud_s3_transmit_bytes_total[24h]))
```

Receive and transmit bits per second for separate Grafana series:

```promql
8 * sum(rate(angelcloud_s3_receive_bytes_total[5m]))
```

```promql
8 * sum(rate(angelcloud_s3_transmit_bytes_total[5m]))
```

The namespace Grafana datasource already forces `extra_label=namespace_id=<namespace id>`, so tenant dashboards cannot query another namespace's S3 series.

Use `increase` and `rate`, not subtraction of raw samples, so backend restarts and counter resets are handled correctly.

## Tests

### Accumulator unit tests

Add focused tests covering:

- zero-value initialization;
- receive and transmit maps remain separate;
- multiple increments accumulate;
- two volumes remain separate;
- concurrent increments pass the race detector;
- zero or negative increments are ignored;
- snapshots do not expose the mutable internal map.

### Metrics endpoint tests

Extend the backend metrics tests to verify:

- existing `angelcloud_service_cells` output is unchanged;
- S3 `HELP` and `TYPE` lines are present with no transfers;
- receive and transmit samples contain all three labels and no `direction` label;
- output order is deterministic;
- names requiring escaping produce valid label output;
- tenant-critical `namespace_id` is always present.

### S3 integration tests

Exercise the real HTTP-to-gRPC path and compare counter snapshots before and after each request:

1. A successful five-byte `PutObject` increases only `angelcloud_s3_receive_bytes_total` by five.
2. A multipart upload counts each part once and completion adds zero.
3. A normal `GetObject` increases only `angelcloud_s3_transmit_bytes_total` by its body length.
4. A two-byte range download increases download by two, not by the full object size.
5. An anonymous public download is counted under the volume's namespace.
6. `HeadObject`, list, delete, and error XML do not increase either direction.
7. `CopyObject` and `UploadPartCopy` do not increase receive or transmit counters.
8. A deliberately interrupted download counts the number of bytes the response writer accepted before failure.
9. A failed upload after some chunks were forwarded retains those byte increments and does not double count retries.
10. An `aws-chunked` upload reports decoded object bytes rather than encoded body length.

Run the backend test suite and race detector for the affected package:

```bash
go test ./internal/platform
go test -race ./internal/platform
```

## Documentation updates

After implementation:

- Add both metrics and their semantics to `s3.md`.
- Add it to `monitoring.md` with the example PromQL queries.
- State explicitly that it measures object payload, includes partial or subsequently failed transfers, and excludes server-side copies and protocol overhead.
- If the reference Grafana dashboard gains S3 panels, ensure they use its datasource variable and rely on the namespace datasource filter.

## Rollout and verification

1. Deploy the backend with the new metrics.
2. Confirm the private `/metrics` scrape contains both counters' `HELP` and `TYPE` lines.
3. Upload a known-size object with the AWS CLI and verify the receive counter delta equals its object size.
4. Download the whole object and verify the transmit counter delta.
5. Download a known range and verify only the range length is added.
6. Confirm vmagent scrapes the series and VictoriaMetrics retains the `namespace_id` label.
7. Query through a tenant Grafana datasource and verify only that namespace's series are returned.
8. Restart the backend and confirm `increase` and `rate` handle the reset without producing a false traffic spike.
9. Watch series count and scrape size after rollout. It should be bounded by roughly two series per volume name per backend instance.

## Operational considerations

- A volume rename leaves the old `volume`-labeled series in VictoriaMetrics until retention expires and creates a new one. Aggregating by `volume_id` gives continuity.
- A deleted volume's in-memory series remains until backend restart. This is small and keeps counter continuity during transient record changes. If churn later becomes material, add an explicit bounded-retention policy without deleting active series during a process lifetime.
- Counter values are not durable across backend restarts. Prometheus counter-reset handling is the intended durability model.
- The metrics should not be used alone for charging Internet egress. They exclude Caddy/client wire overhead and count at the backend response-writer boundary.
- Receive and transmit counters can differ from ZFS read/write counters because caching, staging, multipart assembly, copies, failed requests, and application access occur below the S3 boundary.

## Future metrics, outside this change

Keep the initial change limited to payload byte counters. Possible later additions are:

```text
angelcloud_s3_requests_total{namespace_id,volume_id,volume,operation,outcome}
angelcloud_s3_request_duration_seconds{namespace_id,volume_id,operation}
angelcloud_s3_inflight_uploads{namespace_id,volume_id}
angelcloud_s3_inflight_downloads{namespace_id,volume_id}
angelcloud_s3_internal_copy_bytes_total{namespace_id,source_volume_id,destination_volume_id}
```

Before adding them, define bounded operation and outcome label sets. Never attach object keys, request IDs, or access credentials.

## Completion criteria

The work is complete when:

- `/metrics` exposes `angelcloud_s3_receive_bytes_total` and `angelcloud_s3_transmit_bytes_total` as Prometheus counters;
- uploads and downloads are separated and attributed to namespace and volume;
- only decoded S3 object payload is counted;
- partial transfers count actual bytes moved at the selected boundary;
- multipart parts count once and completion does not count again;
- metadata, file-browser traffic, and server-side copies are excluded;
- existing metrics remain unchanged;
- integration tests cover raw, ranged, multipart, interrupted, and encoded transfers;
- VictoriaMetrics and namespace-filtered Grafana queries return the expected results;
- the documented PromQL handles backend restarts through `rate` or `increase`.
