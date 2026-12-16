# angelbase documentation

[![License: BSD-3-Clause](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE)

Design and implementation documents for angelbase, a PaaS that builds, deploys
and runs every service in its own FreeBSD jail. They explain how the components
fit together, why the platform behaves the way it does, and what is built.

> **Naming.** angelbase is the product. `angelcloud` is the project's internal
> code name and still appears in binary names, service scripts, ZFS datasets,
> sysctls, API fields and paths. Those operational names are kept as they are.

## Repositories

This documentation lives in its own repository. The platform is split across
the repositories in the [lemnicloud](https://github.com/lemnicloud)
organization:

| Repository | Role |
|---|---|
| **docs** (this repository) | Design and implementation documents |
| [backend](https://github.com/lemnicloud/backend) | Control plane, API, MCP server and `abcli` |
| [frontend](https://github.com/lemnicloud/frontend) | Console SPA served under `/app`, and the landing page |
| [runner](https://github.com/lemnicloud/runner) | Per-host agent that builds and runs services in jails |
| [runtimes](https://github.com/lemnicloud/runtimes) | Runtime catalog: languages and applications services run on |
| [kproxy](https://github.com/lemnicloud/kproxy) | Stateless Rust edge proxy |
| [kproxy-logs-ingest](https://github.com/lemnicloud/kproxy-logs-ingest) | Collector for kproxy access logs |
| [user-docs](https://github.com/lemnicloud/user-docs) | User documentation published at <https://angelbase.ai.id/docs/> |

## Start here

- [Architecture](architecture.md): components, data flow, configuration, observability and rollout order.
- [Install](install.md): set up angelbase on a single FreeBSD host.
- [Deploy](deploy.md): update a host that is already running.
- [Collections](collections.md): PocketBase collection schemas and access rules.
- [abcli and hosted MCP](abcli.md): the command-line client and the MCP server that runs the same commands for agents.
- [API keys](api-keys.md): namespace and user keys, access levels, and endpoint permissions.
- [GitHub](github.md): the GitHub App, repository picker, push deploys and check runs.

## Platform

- [Namespaces](namespaces.md): resource ownership, limits and access control.
- [Credits](credits.md): charging, the hourly forecast, stopping below zero, and gift cards.
- [Regions](regions.md): pools, edges, networks and domains per region.
- [Networks](networks.md): private networks between a namespace's services.
- [IPv6](ipv6.md): outbound IPv6 for cells through NAT66.
- [OAuth and OpenID Connect](oauth-design.md): the authorization server, Sign in with angelbase, and connection keys.
- [Captcha](captcha.md): Cloudflare Turnstile on sign-in, sign-up, password reset and verification email.
- [Frontend](frontend.md): console stack, design system and the public landing page.
- [Landing demo](landing-demo.md): the editable Bun demo that deploys through sign-up into a pre-filled service form.
- [Mascot](mascot.md): Basu-chan's design sheet, palettes, assets and reproduction rules.
- [Logs and monitoring](monitoring.md): the console's Logs & monitoring tab and per-namespace Grafana.
- [Realtime console](realtime.md): PocketBase SSE subscriptions with a slow polling fallback.
- [Webhooks](webhooks.md): push-triggered redeploys pinned to the pushed commit.
- [Custom domains](custom-domains.md): DNS verification, certificates and redirects for services and pages.
- [Service traffic](service-traffic.md): Public Traffic profiles and CrowdSec/AppSec enforcement.
- [Namespace activity](namespace-activity.md): the API mutation and automation history.
- [Permissions plan](permissions-plan.md): the access declaration model behind routes and collections.

## Services and runtimes

- [Branches](branches.md): services that deploy another branch of their parent's repository.
- [Changing a service's runtime](runtime-change-plan.md): the save rule, rebuild behavior and console dialog.
- [Runtime inheritance](runtime-inheritance.md): runtimes built as ZFS clones of a shared FreeBSD base.
- [Runtime configuration in local files](runtime-versioning.md): pull, plan, apply and sync `runtimes/catalog`, including rebasing.
- [Runtime files](runtime-files.md): writing files into a runtime template, their formats and ownership.
- [Compiled services](compiled-apps.md): publish one file from a build instead of mounting the source tree.
- [Build cache](build-cache.md): package downloads and compiles kept between builds, shared by a service family.
- [Build cache plan](build-cache-plan.md): implementation order, files and tests for the build cache.
- [Stay Current](stay-current.md): automatic runtime upgrades of deployed code and platform enforcement.
- [On-demand cells](on-demand-cells.md): scale-to-zero, idle sleep, wake on request, and billing for allocated cells only.
- [Service operations](service-operations.md): the Lua management RPC, Actions and the post-install UI.
- [Service operations plan](service-operations-plan.md): the original runtime-provided operations design.
- [Service selector field plan](service-field-plan.md): ID-plus-resolved-object choices in operation forms.
- [Read-only Actions tables plan](service-operation-tables-plan.md): PostgreSQL-first table capture and rendering.
- [Jail resource spoofing](jail-resource-spoofing.md): per-jail RAM, CPU, swap, uptime and load through `mac_angelcloud`.
- [Odoo 20 runtime](odoo-runtime-plan.md): the Odoo Community runtime, its PostgreSQL service, volume and actions.
- [WordPress runtime](wordpress-plan.md): the PHP, Apache and MariaDB application runtime.
- [Service templates](service-templates.md): several connected services created together on one private network.

## Storage and data

- [Pages](pages.md): public static sites over S3 volumes, with root folders, SPA fallback and custom domains.
- [S3 API](s3.md): volume buckets, storage keys and the namespace endpoint.
- [Direct S3 runner plan](s3-direct-runner-plan.md): runner-local authorization and direct object transfers without an external broker.
- [S3 transfer metrics plan](s3-transfer-metrics-plan.md): the retired backend S3 relay's payload metrics.
- [Volume snapshots](volume-snapshots.md): recovery points, storage budgets, restores and metrics.
- [Volume file manager](volume-files.md): browser, transfers, editor and runner protocol.
- [Off-host volume exports](volume-backups.md): scheduled Google Drive archives of a volume snapshot.
- [Volume export transfer plan](volume-export-transfer-plan.md): implementation of volume exports and billing.
- [Scheduled jobs](scheduled-jobs.md): cron scheduling, run history and snapshot retention.
- [Secrets](secrets.md): Git over HTTPS or SSH, and S3 credentials.
- [Namespace encryption](encryption.md): per-namespace keys over variables, volumes and repositories.

## Edge and operations

- [kproxy](kproxy.md): the stateless edge, backend snapshot protocol and certificate delivery.
- [kproxy post-quantum plan](kproxy-post-quantum-plan.md): hybrid `X25519MLKEM768` key exchange on every listener.
- [Log ingest](log-ingest.md): `kproxy-logs-ingest` delivers access logs to VictoriaLogs.
- [Runner control](runner-grpc.md): the gRPC session between the backend and a runner, including snapshots, files and shells.
- [GitHub in abcli and agent skills](github-cli-skills.md): the GitHub noun, repository flags, source switching and the agent skill.
- [abcli redesign plan](cli-redesign-plan.md): the human-first CLI structure and its reasoning.
- [API reference plan](api-reference-plan.md): the public OpenAPI reference at `/api`.
- [Runtime name migration](runtime-name-migration.md): the rename from `angelcloud` to `angelbase` on `base-15-1-r9`.

## Contributing

This project does not accept external contributions at this time. Bug reports
with a clear reproduction are welcome as issues; security reports should go
through [SECURITY.md](SECURITY.md). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

Please report vulnerabilities privately. See [SECURITY.md](SECURITY.md).

## License

BSD-3-Clause. See [LICENSE](LICENSE).
