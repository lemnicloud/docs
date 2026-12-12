# abcli redesign plan

Status: implemented. See [abcli and hosted MCP](abcli.md) for the shipped command reference.

Rework `abcli` into a human-first CLI with one consistent structure. The hosted
MCP server keeps running the same commands, so agents get the same structure.

## Problem

`abcli` is generated from the OpenAPI spec: every command is one API
operation, named after the collection or route it calls. That makes it
complete, but hard to use:

- **No structure.** Commands follow the API's shape, not tasks. Collection
  names leak through (`namespace-members`, `service-routes`), and related
  steps live under different resources: a service's logs are under
  `services`, its builds under `releases`, its deployment status under
  `deployments`, its setup under `operations` and `operation-runs`.
- **API mechanics show through.** Record IDs, `--data` JSON bodies,
  `descriptor_hash`, `runtime_version`, and replace-everything semantics such as
  `services set-env`.
- **Flags only where the schema allows them.** String, number, and boolean
  body fields become flags; arrays and objects need `--data`, which agents
  must escape inside an argument list.
- **Inconsistent references.** Some commands take a name, some only an ID, some
  a namespace path segment.

## Decisions

These replace the decisions in [abcli.md](abcli.md):

- Every command is `abcli <noun> <verb> [name] [arguments] [flags]`. There are
  no top-level verbs except `login`, `logout`, `whoami`, `update`, and `api`.
- Commands are written by hand around tasks. A command may call several API
  operations, such as fetching an action's descriptor before running it.
- `abcli api <METHOD> <path>` sends a raw API request, like `gh api`. It keeps
  every API operation reachable without a command of its own.
- Every resource is referred to by its name. IDs still work.
- The CLI never infers the service. Every service command names it. Only the
  namespace is remembered.
- Every input has a flag. `--data` remains on create and update commands for
  scripts that already hold a JSON body, and flags override its fields.
- The OpenAPI spec documents the HTTP API only. `x-cli`, `x-cli-intents`, and
  `x-cli-wait` move to the command definitions.

## Grammar

```
abcli <noun> <verb> [name] [arguments] [flags]
```

- **Nouns are singular**: `service`, `env`, `volume`. The plural is accepted as
  an alias, so `abcli services list` still works.
- **Standard verbs** mean the same thing everywhere: `list`, `show`, `create`,
  `update`, `delete`. Other verbs are added only where a task needs one, such as
  `service deploy` or `env set`.
- **The resource's own name is the first positional argument.** A resource that
  belongs to a service takes the service first: `abcli env set wordpress
  LOG_LEVEL=debug`, `abcli action run wordpress site.install`.
- **Flags are kebab case and named after what they set**, not after the API
  field when the two differ: `--repo`, not `--repo-url`.
- **Repeatable flags** take a list: `--edge-config a --edge-config b`.
- **`KEY=VALUE` arguments** take a map. The value is everything after the first
  `=`, so it needs no quoting beyond the shell's.

## Namespace

One namespace at a time, chosen by the first that applies:

1. `--namespace <slug>` or `-n <slug>` on the command.
2. `ANGELBASE_NAMESPACE`.
3. The saved namespace, set with `abcli namespace use <slug>`. It is stored with
   the login in the CLI's config directory, not in a project.
4. The login's only namespace.

Otherwise the command fails and asks for `--namespace` or `ANGELBASE_NAMESPACE`.
`abcli namespace show` prints the current namespace and where it came from.

## Names

| Resource | Name | Unique within |
| --- | --- | --- |
| Namespace | slug | platform |
| Service | name | namespace |
| Volume | name | namespace |
| Network | name | namespace |
| Secret | name, case-insensitive | namespace |
| Domain | hostname | platform |
| Member | user handle | platform |
| Env variable | key | service |
| Route | path | service |
| Runtime, tier | name | platform |
| Release | version, such as `v12` | service |
| Scheduled job | name | namespace (new constraint) |
| Snapshot | name | volume (new constraint) |
| Webhook | name | service (new constraint) |
| Deployment, action run | `latest`, a release version, or ID | service |

A value is matched against names first, then IDs, so a name that looks like an
ID still works.

The backend resolves names, not the CLI, through one route:
`GET /api/namespaces/{id}/resolve?kind=<kind>&ref=<name or ID>`, with
`service=` or `volume=` for records named within one. The existing routes keep
taking IDs, so nothing else changes; the CLI and MCP look a name up first, and
scripts can do the same. Changing every route to accept names would have meant
touching about 60 handlers for the same result.

A migration adds the new unique constraints, including backup connections by name within their namespace. Existing duplicates are
renamed with a numeric suffix (`nightly`, `nightly-2`) before the index is
created.

## Commands

Arguments in `<>` are required, `[]` optional.

### Account and context

| Command | Does |
| --- | --- |
| `login`, `logout`, `whoami` | Sign in, sign out, show the account and current namespace |
| `update` | Replace the CLI with the latest release |
| `namespace list` | Namespaces the login reaches |
| `namespace show [ns]` | One namespace, its limits, and where the current selection came from |
| `namespace use <ns>` | Save the current namespace |
| `namespace update <ns>` | Name |
| `namespace usage [ns]` | Credit and resource usage |
| `namespace activity [ns]` | Activity log |

### Services

| Command | Does |
| --- | --- |
| `service list` | Services with type, state, runtime, tier, and URL |
| `service show <svc>` | Settings, state, URL, current release, cells, and a health check of a web service |
| `service create <name>` | Create from `--repo`, `--source-file` (with `--source-code`/`--source-filename`), or an application runtime; prompts in a terminal |
| `service update <svc>` | Change settings with flags |
| `service delete <svc>` | Delete, after confirmation |
| `service deploy <svc>` | Deploy and follow it until it finishes; `--ref`, `--detach` |
| `service start` / `stop <svc>` | Change the running state |
| `service scale <svc> <cells>` | Set the cell count |
| `service logs <svc>` | App logs; `-f` follows, `--since`, `--http` for HTTP logs |
| `service metrics <svc>` | CPU, memory, and traffic |
| `service check <svc>` | One request to the service, with the response; `--path` |
| `service branch <svc> <name>` | Create a branch service; `--ref`, `--env`, `--tier` |
| `service clear-cache <svc>` | Clear the build cache |
| `service reset-repo <svc>` | Reset the platform's repository copy |
| `service observe <svc>` | One-call health summary: state, errors, latency, CPU, memory, last deploy |
| `service traffic <svc>` | Traffic protection settings |

### Source

| Command | Does |
| --- | --- |
| `source show <svc>` | A Code editor service's saved source, with line numbers and its revision |
| `source deployed <svc>` | The source the running release was built from |
| `source grep <svc> <pattern>` | Search the source |
| `source replace <svc> --revision --old --new` | Replace text that occurs once |

### Environment

| Command | Does |
| --- | --- |
| `env list <svc>` | Variables; secret values hidden |
| `env set <svc> KEY=VALUE...` | Add or change only these; `--secret KEY`, `--build KEY` |
| `env unset <svc> KEY...` | Remove these |
| `env import <svc> <file>` | Replace every variable from a `.env` file, after confirmation |

`env set` and `env unset` need a new merge endpoint, so a change is still one
release and one deployment. `env import` uses the existing replace.

### Releases and deployments

| Command | Does |
| --- | --- |
| `release list <svc>` | Releases with version, commit, and status |
| `release show <svc> <version>` | One release |
| `release log <svc> [version]` | Build output; latest release by default |
| `deployment list <svc>` | Deployments |
| `deployment show <svc> [deployment]` | One deployment, `latest` by default; `--wait` follows it |

### Actions

Actions are a service's management operations (the console's Actions tab).

| Command | Does |
| --- | --- |
| `action list <svc>` | Actions, their availability, and setup steps still due |
| `action show <svc> <action>` | Fields, current values, and why it is unavailable |
| `action run <svc> <action>` | Run it with a flag per field and follow it; `--detach`, `--yes` |
| `action runs <svc>` | Recent runs |
| `action result <svc> [run]` | One run, `latest` by default; `--wait` follows it |
| `action table <svc> <table>` | Rows of an action table; `--limit`, `--cursor`, `--row` |

`action run` fetches the descriptor, adds a flag for each field, and sends the
`descriptor_hash` and `runtime_version` it just read, so the stale-descriptor
check still applies but the user never sees it. Field flags take strings; the
backend converts them to the field's declared type (`true`, `5`, `a,b` for a
multiselect). Generated passwords are created by the CLI when the field asks
for one and the flag is omitted, and printed once. Table actions take
`--table`, `--row`, and the row's revision is read by the CLI.

### Domains and routes

| Command | Does |
| --- | --- |
| `domain list [svc]` | Custom domains and their status |
| `domain add <svc> <hostname>` | Add a domain; prints the DNS records to create |
| `domain check <hostname>` | Check DNS and the certificate |
| `domain remove <hostname>` | Remove, after confirmation |
| `domain redirect <hostname>` | Redirect the service's or page's default address here; `--off` turns it off |
| `domain verify <hostname> --method <cname\|txt>` | Change the verification method |
| `domain cert-upload <hostname>` / `cert-remove <hostname>` | Bring or remove a certificate |
| `route list <svc>` | Path routes |
| `route add <svc> <path> --to <svc>` | Route a path to a service; `--port-slot <n>` for an additional port, `--strip`, `--exact` |
| `route remove <svc> <path>` | Remove a route |

### Storage and networking

| Command | Does |
| --- | --- |
| `volume list` / `show <vol>` | Volumes |
| `volume create <name>` | `--service`, `--size`, `--mount` |
| `volume update <vol>` | Size, mount, service, public, S3 |
| `volume delete <vol>` | After confirmation |
| `snapshot list <vol>` | Snapshots |
| `snapshot create <vol> [name]` | Take a snapshot |
| `snapshot restore <vol> <snapshot> --name <new>` | Restore into a new volume |
| `snapshot delete <vol> <snapshot>` | After confirmation |
| `network list` / `show <net>` | Private networks |
| `network create <name>` / `delete <net>` | |
| `network services <net>` | Services on the network and the private endpoint each answers on |
| `backup list` / `delete <connection>` | Backup connections |

### Namespace resources

| Command | Does |
| --- | --- |
| `secret list` / `create <name>` / `update <name>` / `delete <name>` | Git credentials and other secrets |
| `job list` / `show <job>` / `create <name>` / `update <job>` / `delete <job>` | Scheduled jobs |
| `job run <job>` / `job runs <job>` | Run now, and recent runs |
| `webhook list <svc>` / `create <svc> <name>` / `update` / `rotate` / `delete` | Deploy webhooks |
| `webhook deliveries <svc> <name>` | Recent deliveries |
| `member list` / `add <handle> --role` / `update <handle> --role` / `remove <handle>` | Members |

### Platform

| Command | Does |
| --- | --- |
| `runtime list` / `show <runtime>` | Runtimes, their minimum size and smallest tier, their skill |
| `tier list` | Tiers by model |
| `platform info` | Platform settings a client needs |
| `api <METHOD> <path>` | Raw request; `--data`, `--field key=value`, `--format` |

## Behavior

- **Output.** Human output by default: tables with the columns that matter,
  and aligned fields for one record. `--format json|yaml|toon` for machines.
  MCP defaults to TOON.
- **Waiting.** `service deploy` and `action run` follow progress until the
  work finishes, printing each step. Ctrl-C stops following, not the work.
  `--detach` returns at once. `deployment show --wait` and `action result
  --wait` pick up following later. Under MCP a wait stops after 40 seconds and
  returns `finished: false`, the status, a message, and `next` (the arguments
  that keep following), not an error, so the agent calls again.
- **Prompts.** In a terminal, missing required input is asked for. Without a
  terminal the command fails, naming the missing flags and showing an example.
- **Confirmation.** Deleting, restoring over data, replacing every variable,
  and actions marked destructive ask first in a terminal. Without one they
  need `--yes`.
- **Errors** say what was wrong and the next command to run. An unknown flag
  or missing input prints the command's usage.
- **Health in `service show`.** For a running web service, `service show`
  sends one request to `/` and shows the status and time taken. Checks are
  rate-limited per service, so when one ran moments ago it says so instead of
  sending another. `--no-check` skips it.

## Implementation

- **Command definitions** are Go values: noun, verb, arguments, flags with
  types and help, the access level, examples, and a run function. `--help`,
  discovery, shell completion, and the user docs' command reference are built
  from them.
- **Tests.** Every command has a summary and an example whose flags exist;
  every skill names only real commands and flags; and an end-to-end test runs
  the commands against the real API by name.
- **Backend.** The resolve route; unique names for scheduled jobs, snapshots,
  webhooks, and backup connections, and their migration; the env merge
  endpoint; string conversion for action field values; a `service` filter on
  API keys' record lists; and `GET /api/whoami`.
- **MCP.** Three run tools, one per API key level, each taking `args`:

  | Tool | Runs | Hints |
  | --- | --- | --- |
  | `run_abcli_read_command` | Read-level commands | read-only |
  | `run_abcli_write_command` | Write-level commands | not read-only |
  | `run_abcli_delete_command` | Delete-level commands | destructive |

  A host can then run reads without asking, confirm changes, and always ask
  before deleting. A command sent to the wrong tool fails, naming the right
  one. `run_abcli_write_command` replaces `run_abcli_command`. Discovery
  searches the command definitions instead of the OpenAPI spec and returns
  their flags, examples, and tool. The skills are rewritten for the new
  commands in the same change.

## Rollout

Everything ships at once: backend support, the new commands, MCP tools, and
rewritten skills. The old generated command names are not kept; their API
operations stay reachable through `abcli api`.

## Additional ports

A web service has one flag per additional port slot, `--additional-port-1`
through `--additional-port-9`, on `service create` and `service update`. Each
takes `PORT[:LABEL]`:

```sh
abcli service update wordpress --additional-port-1 8443:admin --additional-port-2 9100
abcli service update wordpress --no-additional-port-2
abcli service update wordpress --no-additional-ports
```

The slot is stable and decides the app's `ADDITIONAL_PORT_<slot>` variable.
`service update` changes only the slots it names. `--no-additional-port-<n>`
removes one slot, and `--no-additional-ports` removes them all. A slot that a
route uses can't be removed. A route names the slot with `--port-slot`:
`abcli route add wordpress /admin --to wordpress --port-slot 1`. `service show`
lists each slot with its port, label, and variable.
