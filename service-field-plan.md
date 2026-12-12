# Service selector field

Status: implemented. Paired with [WordPress runtime](wordpress-plan.md).
Backend API/eligibility tests, frontend selector/form tests, runner checks and r6
Lua scalar checks pass. The choices response also resolves the selected endpoint
independently of the current page/search.

## Custom endpoint extension

The selector now includes **Advanced - Use custom endpoint** as its final option.
Selecting it replaces the dropdown with a text input; **Choose a service instead**
restores selection. Both modes submit the same address string. Hostnames, IPv4
and bracketed IPv6 with ports 1–65535 are accepted. URLs, credentials, paths,
whitespace, missing ports and IPv6 zone identifiers are rejected. Custom entry
works without a private network. No descriptor flag or transport field is added.

This supersedes the inventory-only submission rules below: namespace/network and
runtime checks constrain dropdown discovery. RPC invokes and environment saves
validate endpoint syntax, since a scalar carries no selection-mode identity.
The runtime filter remains a dropdown filter. Credentials remain separate.
Backend activity attribution and redaction remain unchanged; choice reads remain
excluded, configuration events record keys only, and operation events omit inputs.
Rebuild the backend and runner and the r6 runtime base/affected children, and
publish the frontend to roll out the broader endpoint contract.

## Scope and value contract

The implementation adds `type: "service"` to RPC input fields, with an optional `runtime` filter by
runtime name. The selector can also be used in required environment metadata
for runtimes that need it. WordPress uses the selector in its post-install RPC.

Keep the first version a dynamic select whose value is a **private endpoint
string**, for example `mariadb.default.internal:3306`. This replaces the earlier
ID-plus-resolved-object proposal. UI choices carry service IDs as internal keys,
but the selected/submitted/stored value and the RPC handler value are the same
string. Existing scalar RPC/protobuf values and environment storage remain useful;
no resolved-service object, persistent relation or dependency binding is added.

```json
{
  "database": {
    "type": "service",
    "label": "MariaDB service",
    "runtime": "mariadb",
    "required": true
  }
}
```

An example handler sees:

```json
{
  "database": "mariadb.default.internal:3306"
}
```

Omit `runtime` to allow eligible services on any runtime. The singular string
filter matches the configured runtime's `name`, not display name, runtime version
or parent base. Multiple-runtime filters and alternate-port selection are deferred.
Only primary listener ports are used. The value contains no database name,
username, password or URL scheme.

This is address selection. It neither provisions credentials nor invokes the
selected service. It also does not keep an ID binding that follows renames or
port changes automatically. A renamed/reconfigured/deleted target makes an old
selection stale; the user reselects it and redeploys configuration as appropriate.
Reusing a DNS name has the ordinary address-based semantics of manual host
configuration; this field is not a cryptographic server-identity guarantee.

## Eligibility and authorization

An eligible choice must:

- Belong to the same namespace as the source service.
- Belong to the same nonempty private network as the source service. Private DNS
  is network-scoped, so namespace membership alone is insufficient.
- Have a primary listener port in 1–65535 and be a web/private listener rather
  than a worker.
- Match the declared runtime filter when present.
- Be different from the source service when it already exists.

For creation, the source namespace/network are the user's proposed configuration;
for an existing RPC form they come from the authorized source service record.
Verify network ownership and namespace writer access on the backend. Changing a
client query or submitting a hand-crafted endpoint cannot bypass the field's
server-side runtime/network checks.

Stopped and starting services remain selectable; show their desired state where
available without promising connectivity. Selection must not start or configure
a service. A missing network produces a helpful prompt to choose one, not an
empty unexplained dropdown. Network membership makes a connection eligible;
application readiness and credentials are tested by the invoking adapter.

## Choices API and frontend

Add one read-only, authenticated, paginated namespace choices API, conceptually:

```text
GET /api/namespaces/{namespace}/service-options?network={id}&runtime=mariadb
```

Optional source exclusion and bounded name search can be supported. Return only
choice metadata: service ID, name, runtime label/name, canonical private endpoint
and desired state. Derive the hostname using the same service/network naming
rules as the runner's `<service>.<network>.internal` DNS records. Never return
source code, environments, credentials, database users or arbitrary record expands.

The API runtime query filters the list; it is not the authority for submission.
On invoke/save/deploy, derive the required runtime restriction from the actual
RPC descriptor or runtime configuration metadata and recheck eligibility.

Use the existing selector/combobox visual language with normal font weights.
Display the service name with the private endpoint as secondary information.
Support loading, retry, empty results, optional clearing, required validation,
and a selected value that became unavailable. Keep stale values visible with
an explanation; never silently replace them with the first eligible service.
Revalidate the selection when the source network changes and require explicit
reselection for a stale value.

Use one reusable control in Actions, full-page post-install, table-action dialogs,
new service configuration and later environment editing. Cache keys include
namespace, source network, runtime filter, source ID and search/page parameters.
One selector's refresh must not refresh unrelated operation tables or overwrite
form inputs.

## RPC schema, transport and validation

Extend `api.RPCField`, protobuf `RPCField` and the frontend field model with
`runtime`. Include it in descriptor transport and hashing; regenerate protobuf
code through the backend's pinned generator workflow.

Accept `service` as a new field type in Go and Lua. The value is a bounded,
canonical private hostname plus primary port string. Required fields reject
omitted/null/empty values; optional fields may be omitted/null/empty. Reject
objects, arrays, URLs, malformed ports and client-supplied arbitrary addresses.
Actual existence, namespace, network and runtime checks happen in the backend,
where the service inventory is available; Lua/runner do structural validation.
Direct shell invocation does not perform control-plane authorization or inventory
checks and is documented accordingly.

Permit `runtime` only for service fields, validate its type/name bound, and reject
static options and nonempty descriptor defaults for this dynamic field. Existing
`read` can prefill the scalar endpoint; the frontend then checks it against live
choices. Unknown/deleted values stay stale instead of turning into valid choices.
Service fields are ordinary input fields, not a new table column type. They can
appear as editable fields in existing hidden table actions; existing immutable
row-binding rules remain unchanged.

Before accepting an RPC invocation, validate every service value after normal
field/context merging. Recheck near dispatch so queued invocations fail with a
controlled stale-selection error if eligibility changed. Preserve accepted-request
idempotency: a repeated request key returns the original run without re-executing
or revalidating it against new target state. Preserve existing event redaction;
selected addresses and other values must not enter activity/run metadata.

No new RPC verb, child invocation event, credentials exchange, callback channel,
service-reference protobuf value or orchestration state machine is required.

## WordPress setup and optional environment integration

WordPress uses `type: "service", runtime: "mariadb"` in its post-install
`site.configure` RPC. The same form accepts the database name and user/password. The public address
is collected during installation and later edited in Site settings. Connection
configuration is written as private JSON on the WordPress
volume after a successful connection check. Keys/salts are generated once by the
adapter, not requested from the user as environment variables. Later reads
prefill the connection without returning passwords or salts. See
[the WordPress runtime contract](wordpress-plan.md#configuration-and-database).

The shared selector also supports existing `required_envs` metadata through
optional `type: "service"` and `runtime` properties for other runtimes. Omitted
type retains the existing text/secret behavior. Such selected endpoints are plain
non-secret run-stage environment values and use the existing save/branch/deploy
validation and key-only activity records. RPC invokes do not rewrite environment
records or trigger releases.

When network/target changes invalidate a saved service endpoint, the caller must
reselect it. There are no persistent bindings, automatic account creation,
credential retrieval or remote RPC calls. Service deletion and routing retain
existing behavior.

## Compatibility and rollout

1. Implement and test Go descriptor/runtime metadata validation, choices API,
   eligibility helpers and environment/invocation checks. Review every relevant
   mutation path's activity behavior while doing this.
2. Add protobuf field metadata and a service-field runner capability. Old runners
   fail with a useful rebuild/restart explanation; they must not drop the filter.
3. Add Lua validation in a new base revision, `base-15-1-r6`, retaining r5
   unchanged. The endpoint string fits existing RPC values; the new field type
   still needs an SDK that recognizes it.
4. Add the shared frontend selector and use it in RPC forms and required envs.
5. Deploy backend, rebuilt runner and frontend together. Apply/build r6 ready,
   then the WordPress child. Existing r5 children need no automatic reparenting.
   (r5 has since been removed from the catalog; children now use `base-15-1-r9`.)

There is no persistent schema migration solely for selector values: they remain
strings and the new configuration attributes live in existing JSON metadata.
Update SDK/descriptor smoke checks and runtime authoring docs before rollout.

## Activity and verification

Choices and eligibility/row-resolution reads are explicit activity exclusions.
Invokes retain the existing accepted operation event; environment and service
changes retain their existing events with keys/changed-field metadata only.
Failed authorized mutation requests remain sanitized. No credentials or selected
endpoints are added to activity details, and no target-service operation is logged
because none is invoked.

Tests must cover descriptor/hash/protobuf round trips; Go/Lua scalar parity;
optional/required/invalid values; runtime filter enforcement; cross-namespace and
cross-network rejection; missing networks; private MariaDB eligibility; stopped
services; deletion/rename/port-change staleness; direct API bypass attempts;
prefill and hidden-action forms; request-key replay; event redaction; choices
read exclusions; environment create/update/branch/deploy paths; and preservation
of existing field types. Frontend checks include all shared form placements,
loading/retry/empty/stale states, network changes and form-value preservation.

The WordPress acceptance flow is specified in [the paired plan](wordpress-plan.md).
