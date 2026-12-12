# Public API reference at `/api`

Status: implemented. The spec has since moved to the backend, which embeds and
serves it; the console's page loads it at runtime. See [abcli](abcli.md#where-the-spec-lives).

## Deliverable

Publish a static angelbase API reference at `https://angelbase.ai.id/api/` and its OpenAPI 3.1 document at `/api/openapi.json`. The reference covers the current namespace-scoped API key contract. It helps a user pick a collection or operation, find its fields and identifiers, and make a request with the right key permission.

Use Redoc CE to render the checked-in spec. Include the exact PocketBase collection name in each schema heading and show one short JavaScript SDK example that maps a collection name to `pb.collection(...)`. Put the setup, schema reference, and custom endpoints on the same page. Keep the reference read-only. Console session APIs, operator APIs, runner and edge APIs, S3, SDK tutorials, and new key permissions are outside this release.

## Access and request examples

Explain how to create a key under **Profile → API keys** and pass it as `Authorization: Bearer <key>`. The key covers one namespace and depends on the owner's current approval and access. Read + Write adds deployment requests and requires namespace write access. Use placeholders and synthetic records throughout. Any SDK example that uses a personal key reads it from an environment variable in a server-side script.

Describe PocketBase collection pagination once. Lists accept `page`, `perPage`, and `skipTotal`, and the server applies the namespace filter and ID sort. Document the actual list envelope and the totals returned with `skipTotal`. Single-record reads accept no query parameters. Explain that `filter`, `sort`, and `expand` are unavailable to API keys. The activity endpoint has its own filters and cursor pagination.

Give users a short workflow to discover IDs. List services, use the `namespace` and `id` fields for usage and deployment requests, and follow a deployment's `release` ID for build logs. Link to the published [user guide for API keys](https://github.com/lemnicloud/user-docs/blob/master/docs/api-keys.md) for credential lifecycle and the upstream [PocketBase Records API](https://pocketbase.io/docs/api-records/) for general SDK method signatures.

## Collection schemas

Document these collection names as literal OpenAPI paths. This makes the allowed collections easy to find and lets each operation link to its own response schema.

| PocketBase collection | Documented operations | What the schema helps users find |
| --- | --- | --- |
| `namespaces` | `GET /api/collections/namespaces/records` and `GET /api/collections/namespaces/records/{id}` | Namespace ID, name, and other returned fields relevant to API consumers |
| `services` | `GET /api/collections/services/records` and `GET /api/collections/services/records/{id}` | Service ID, namespace, configured ref, and the relationships used by deployment operations |
| `releases` | `GET /api/collections/releases/records` and `GET /api/collections/releases/records/{id}` | Release and service IDs, source revision, and build-related fields |
| `deployments` | `GET /api/collections/deployments/records` and `GET /api/collections/deployments/records/{id}` | Deployment ID, status, service, release, and progress fields |

Use [collections.md](collections.md) and migration definitions to identify field types and meaning. Capture list and get responses from the backend with fixture API keys to confirm which properties are serialized. For each collection, document the client-facing fields, types, enum values, units where relevant, relationship IDs and cardinality, and one example record. Verify PocketBase metadata fields, timestamp formats, and the actual representation of unset values. Include fields only after checking visibility under key auth. Keep internal or hidden field names, access rule expressions, and real resource values out of the published spec. Treat fields that vary by record or access as optional where the response warrants it.

## Custom endpoints

| Operation | Key permission | Details to document |
| --- | --- | --- |
| `GET /api/namespaces/{id}/usage` | Read | `limits` and `used` objects, units, and how to interpret limit values |
| `GET /api/namespaces/{id}/activity` | Read | `items` and `next_cursor`, the default limit of 50 and maximum of 100, supported filters, RFC 3339 input for `since` and `until`, and reuse of the cursor with the same namespace and filters |
| `GET /api/namespaces/{id}/latest-deployments` | Read | One row per service with a matching deployment, the effect of `source_only=true`, `commit_sha`, and the empty array response |
| `GET /api/services/{id}/releases/{release}/build-log` | Read | Service and release relationship, `{ "log": "…" }`, the build log tail, and the distinction between empty output and a log service failure |
| `POST /api/services/{id}/deploy` | Read + Write | Optional JSON `ref`, the configured service ref as the default, and the HTTP 200 deployment record used to track progress |

For each operation, define parameters, request body where applicable, success schema, and example. Use the backend's status codes and error envelope for authentication, validation, permissions, and missing resources. Check which errors apply to each route. In particular, preserve the distinction between a deployment rejected for insufficient key permission and a resource lookup that returns 404. Document deployment completion through the deployment record, since a 200 response means the deployment was requested.

## Implementation

1. **Inventory the contract in `backend/`.** Review `internal/platform/api_keys.go`, `api_keys_test.go`, the collection migrations and record request hooks, and the handlers for the five custom routes. Exercise representative requests with both key permissions and a second namespace. Use those results to settle the published field list and error semantics.
2. **Author one spec in `frontend/`.** Keep the OpenAPI source under `frontend/api-reference/`. Define reusable components for bearer auth, record pagination and errors, plus the collection and response schemas. Put the brief setup and SDK mapping in the spec description so they render in the reference. Use the same source for the standalone JSON and Redoc output. Maintain the spec by hand initially.
3. **Build and package the assets.** Pin the Redoc tooling in the frontend lockfile and add spec validation and rendering to `bun run build`. Emit explicit files at `dist/api-reference/index.html` and `dist/api-reference/openapi.json` after Vite writes `dist`. Bundle the renderer and serve required assets from the same origin, with telemetry disabled. Ship these files through the existing console archive. Give the rendered page a descriptive title and a visible link to `/api/openapi.json`.
4. **Serve the files from `backend/main.go`.** Reuse the `consoleDir` convention and register exact GET handlers for `/api` and `/api/openapi.json`. Redirect the exact `/api/` URL to `/api`. Serve HTML and JSON with the appropriate content types and a revalidation policy. Missing assets should return 404 so the backend can still start with an older console build. Keep the rest of `/api/*` routed by PocketBase and the existing platform handlers.
5. **Add discovery and maintenance links.** Link the user-facing API key guide to `/api`. Add a short note to the internal [API key contract](api-keys.md) pointing to the spec and asking contributors to update it when documented routes, fields, or permissions change.

## Verification and release

- Validate the OpenAPI spec and its examples on build. Check that the frontend archive contains both outputs and that the published JSON has usable same-origin server URLs.
- Compare the four collection schemas against authenticated fixture responses and verify representative custom response examples. Cover list pagination, single-record reads, a deployment with a Read + Write key, denial with a Read key, and namespace isolation. Reuse existing API key tests where they already establish that behavior.
- Verify unauthenticated `GET /api` and `GET /api/openapi.json`, the exact `/api/` redirect, missing-file behavior, and correct content types. Smoke-test `/api/health`, a collection route, and a custom route with the docs handlers installed. Check that the rendered reference has navigable collection and endpoint sections and a visible spec link.
- Build and stage the console archive first, then deploy the backend route bindings using [the existing deploy steps](deploy.md). Verify both public docs URLs and `/api/health`. Use fixture or staging credentials for protected calls and deployment tests. If a docs asset needs to be reverted, restore the previous console archive. If the route bindings need to be reverted, use the backend binary backup and the normal backend rollback procedure.

Done when a user can open `/api`, find the schema and PocketBase name of each supported collection, understand which key a request requires, and download the same contract as OpenAPI JSON.
