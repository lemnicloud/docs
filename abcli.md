# abcli and hosted MCP

`abcli` is the command-line client for angelbase, and the hosted MCP server at
`https://angelbase.ai.id/mcp` runs the same commands for AI agents. The
commands are written by hand around tasks, with one structure everywhere. The
design and its reasoning are in [abcli redesign plan](cli-redesign-plan.md).

## Decisions

- Every command is `abcli <noun> <verb> [name] [arguments] [flags]`. Nouns are
  singular; most accept a plural alias (`abcli services list`), but `page`,
  `source`, `github` and `region` do not. The top-level commands are `login`,
  `logout`, `whoami`, `update`, `api`, and Cobra's `help` and `completion`.
- Commands are written by hand in `backend/internal/abcli/cmd_*.go`. One
  command may call several API operations, such as looking a name up first or
  reading an action's descriptor before running it.
- Every resource is referred to by its name. IDs still work.
- The CLI never infers the service: every service command names it. Only the
  namespace is remembered.
- Every input has a flag. `service create` and `service update` also take
  `--data` with a JSON body for scripts; flags override its fields.
- `abcli api <METHOD> <path>` sends a raw request, so every API operation stays
  reachable without a command of its own.
- The OpenAPI spec documents the HTTP API only. It has no CLI extensions.

## Commands

| Noun | Verbs |
| --- | --- |
| `service` | `list`, `show`, `create`, `update`, `delete`, `deploy`, `start`, `stop`, `scale`, `logs`, `observe`, `metrics`, `check`, `exec`, `shell`, `branch`, `clear-cache`, `reset-repo`, `traffic` |
| `source` | `show`, `deployed`, `grep`, `replace` |
| `github` | `connections`, `repositories`, `refs` |
| `env` | `list`, `set`, `unset`, `import` |
| `release` | `list`, `show`, `log` |
| `deployment` | `list`, `show` |
| `action` | `list`, `show`, `run`, `runs`, `result`, `table` |
| `webhook` | `list`, `create`, `update`, `rotate`, `delete`, `deliveries` |
| `domain` | `list`, `add`, `check`, `remove`, `redirect`, `verify`, `cert-upload`, `cert-remove` |
| `route` | `list`, `add`, `remove` |
| `network` | `list`, `show`, `create`, `delete`, `services` |
| `volume` | `list`, `show`, `create`, `update`, `delete` |
| `page` | `list`, `show`, `create`, `update`, `connect`, `disconnect`, `delete` |
| `snapshot` | `list`, `create`, `restore`, `delete` |
| `job` | `list`, `show`, `create`, `update`, `delete`, `run`, `runs` |
| `backup` | `list`, `delete` |
| `secret` | `list`, `create`, `update`, `delete` |
| `member` | `list`, `add`, `update`, `remove` |
| `namespace` | `list`, `show`, `use`, `update`, `usage`, `activity` |
| `region` | `list` |
| `runtime` | `list`, `show` |
| `tier` | `list` |
| `platform` | `info` |

`abcli <noun> --help` and `abcli <noun> <verb> --help` print each command's
arguments, flags, and examples.

- `service create` turns the runtime slug and tier name into IDs, and fills the
  start command, build script, port, and compiled settings from the runtime
  when they're left out. Additional ports take one flag per slot:
  `--additional-port-1 8443:admin`, removed with `--no-additional-port-1`.
  `service update` changes only the flags given. `service update --runtime bun`
  moves the service to another runtime, and the next deploy builds on it; the
  commands usually need updating, and the runtime change is refused for an
  application. See [runtime-change-plan.md](runtime-change-plan.md).
- **GitHub services.** `--github-repo owner/name` (or a numeric repository ID)
  uses the namespace's GitHub App connection. It implies GitHub and resolves
  `git_installation` and `git_repo_id`; don't combine it with `--repo` or
  `--git-secret`. `github repositories` lists what the connections can read,
  `github refs <repository>` shows branches and tags, and `github connections`
  shows the linked accounts. Listing repositories and refs needs Read + Write
  access. Omit `--auto-deploy` to keep the default (on for a new GitHub
  service); pass `--auto-deploy=false` to stop push deploys. `service update`
  uses `--github-repo` or `--repo` to switch source; the backend refuses a
  branch, a parent with branches, or a service with an active deploy.
- `env set <service> KEY=VALUE...` and `env unset` change only the named
  variables, through `PATCH /api/services/{id}/env`, in one release.
  `--secret KEY` and `--build KEY` mark keys. `env import` replaces every
  variable from a `.env` file.
- `action run <service> <action>` reads the descriptor and gives each field a
  flag named after it, so `site_url` is `--site-url`. Values are text; the
  backend converts them to the field's type. A required `password_random` field
  left out is generated and printed once, a `{url}` default is filled from the
  service URL, and a `service` field takes a service name. The CLI sends the
  descriptor hash and runtime version it just read, so the stale-descriptor
  check still applies.
- `network create` picks a free `10.x.0.0/24` range when `--ip-range` is left
  out, and `volume create` uses the runner pool of the service's tier.
- `page show` prints the page and the `aws s3 sync` command that uploads a
  build to its volume, into the page's root folder (`s3://<volume>/<root>`).
- `domain` commands work for pages too: `domain add <page> <hostname> --page`;
  a page's domains are listed in its Domains tab. `check`, `remove`, `redirect`,
  `verify` and the certificate commands take only the hostname and find whether
  a service or a page owns it.
- **Regions.** `region list` shows each region's `name`, `display_name`,
  `country`, `services_domain`, `s3_domain`, `pages_domain` and
  `ondemand_available`. Tier names
  are unique only within a region, so `service create` and `service update`
  take `--region` to pick the tier in that region; it's needed only when
  several regions have that tier name. On update, a new tier stays in the
  service's current region unless `--region` is given. `service branch
  --region` defaults to the parent's region. `tier list --region` shows one
  region, and every row has a `region` column. `network create --region`
  defaults to the only region and is required with several. `volume create
  --region`, for a volume without `--service`, defaults to the only region and
  uses the pool of the region's first tier group; with `--service`, `--region`
  is refused. `service list`, `network list` and `volume list` show
  `region_name`. See [regions.md](regions.md).
- **Running commands.** `service exec <service> -- <command...>` sends
  `POST /api/services/{id}/exec` and prints the command's stdout and stderr.
  One argument goes to the shell as written, so pipes and `&&` work; several
  are quoted one by one. `--timeout` is 1 to 600 seconds, default 60.
  `--stdin` gives standard input, up to 1 MB; in a terminal, piped input is
  used when it's left out. `service shell <service>` opens an interactive
  shell: it sends `POST /api/services/{id}/shell` for a ticket, connects a
  WebSocket to `/api/shells/{ticket}`, puts the terminal in raw mode, and
  sends its size on start and on resize. It needs a terminal on stdin. See
  [Service commands](#service-commands).

## Names

The CLI looks names up with `GET /api/namespaces/{id}/resolve?kind=&ref=`. A
name wins over an ID. Releases also take `latest` and versions such as `v12`;
deployments take `latest`, a release version, or an ID; action runs take
`latest` or an ID. Routes are named by path, domains by hostname, members by
handle, snapshots within their volume, and webhooks, routes, releases,
deployments, and action runs within their service. Secret names ignore case.
Scheduled jobs, snapshots, webhooks, and backup connections are unique by name
within their parent; a migration renamed existing duplicates with a numeric
suffix.

Record lists that belong to a service take `service=<id>` from API keys, so
`release list` and `deployment list` read one service's records.

## Namespace

The first that applies: `--namespace`/`-n`, `ANGELBASE_NAMESPACE`, the slug
saved by `abcli namespace use`, then the login's only namespace. The saved slug
lives in the CLI's config directory, per origin. `abcli namespace show` and
`abcli whoami` say where the current namespace came from.

A chosen namespace the login doesn't reach is an error for every command that
acts in a namespace, lists included; a list never falls back to every
namespace. Global commands such as `region list`, `runtime list`, `tier list`,
`platform info` and `namespace list` still work. With nothing chosen and
several namespaces, lists span all of them and other commands ask for
`--namespace`. The flag works anywhere before `--`, `action run`
included, so the service is always looked up in the chosen namespace.

## Behavior

- **Output.** `--format`, or `ANGELBASE_CLI_FORMAT`, picks `human` (default),
  `json`, `yaml`, or `toon`. Human output draws tables with the columns each
  command chooses, shows related records by name, and prints progress and
  advice on stderr. Machine formats print the API's response.
- **Following work.** `service deploy` and `action run` print progress until
  the work finishes; Ctrl-C stops following, not the work, and `--detach`
  returns at once. `deployment show --wait` and `action result --wait` pick it
  up later. Under MCP following stops after 40 seconds and returns `finished: false`,
  the status, and `next`, the arguments that keep following, not an error.
- **Prompts.** In a terminal, `service create` asks for a missing runtime and
  tier. Without one, a missing input fails and names the flag.
- **Confirmation.** Delete-level commands, `env import`, `service reset-repo`,
  and destructive actions ask first in a terminal; otherwise they need `--yes`.
- **Errors** print the API's message, with PocketBase's per-field messages, and
  exit 1; a usage error exits 2. `service exec` exits with the command's own
  exit status, and 124 when the command timed out, printing nothing more than
  the command's output and a note on stderr.

The key comes from `ANGELBASE_API_KEY` or `abcli login`, and the origin from
`ANGELBASE_URL`, with `https://angelbase.ai.id` as the default.

## Package layout

```text
backend/
  cmd/abcli/            main
  internal/abcli/
    cli.go             command definitions, context, output, prompts, following
    root.go            Cobra tree for the terminal, Run for MCP, tool levels
    cmd_*.go           the commands
    discovery.go       discover_abcli_commands, from the command definitions
    client.go          HTTP client and namespace selection
  internal/skills/      SKILL.md files served by load_abcli_skill
  internal/platform/    serves /mcp using internal/abcli
```

## Hosted MCP

`/mcp` serves stateless Streamable HTTP with the official Go MCP SDK. The caller
sends an OAuth access token, namespace API key, or user API key as
`Authorization: Bearer`. OAuth authenticates a browser-approved connection.
With a credential that reaches several namespaces, the agent adds
`--namespace` to the command's `args`, as in the terminal, anywhere before
`--`. With one namespace it leaves the flag out. A namespace the credential
doesn't reach is an error, for lists too.

The server introduces itself as `angelbase` version `0.1.0`, with the site as
its website and the site's PNG and SVG icons, so clients can show it by name
and logo. This version is the server's own, separate from the MCP protocol
version.
[OAuth design](oauth-design.md)

| Tool | Runs | Hints |
| --- | --- | --- |
| `discover_abcli_commands` | Command documentation | read-only |
| `load_abcli_skill` | A skill | read-only |
| `run_abcli_read_command` | Read-level commands | read-only |
| `run_abcli_write_command` | Write-level commands | not read-only, not destructive |
| `run_abcli_delete_command` | Delete-level commands | destructive |

Each run tool takes `args`, one string per argument, and runs only commands at
its own level; a command sent to another tool fails and names the right one.
`abcli api` goes by method: `GET` to the read tool, `DELETE` to the delete
tool, the rest to the write tool. Help runs under any tool. File-reading
flags such as `--source-file`, `--private-key-file` and `--cert-file` say to
pass the content inline instead; `env import` points to `env set` and
`env unset`. `service shell` needs a terminal and is refused under MCP,
pointing to `service exec`. Output is TOON and capped at 64 KiB.

Discovery reads the command definitions. An empty query lists the nouns, a noun
lists its commands, and an exact command such as `service create` returns its
arguments, flags, examples as argument lists, access level, and tool. Other
text is searched across names, summaries, intents, and flags, up to five
results. Delete commands appear only when the query says delete, remove, or
similar, so asking to stop something never suggests deleting it.

Each command runs against the backend's own API on `127.0.0.1`. API-key callers
use their supplied key. OAuth callers use a request-scoped internal credential
that resolves to their connection key. Both paths enforce namespace boundaries,
field allowlists and access levels, and use the usual activity attribution.

### Skills

`load_abcli_skill` returns a skill: step-by-step instructions for a task, with
the commands to run and the mistakes to avoid. Its tool description lists every
skill with a short description. Built-in skills are `SKILL.md` files in
`backend/internal/skills/<name>/`, embedded in the binary. Runtime skills come
from the runtimes collection's `skill` field as `use-runtime-<slug>`.

| Skill | For |
| --- | --- |
| `github` | Using a GitHub repository through the namespace's App connection |
| `page-publish` | Publishing a static site as a page: volume, upload, root folder, status and custom domains |
| `service-create` | Creating or changing a service |
| `service-deploy` | Deploying and finding why a deploy failed |
| `service-investigate` | Diagnosing a slow, failing, or unhealthy service |
| `service-operations` | Running a service's actions, including first-time setup |
| `service-source-edit` | Editing a Code editor service's source |

A test fails when a skill names an `abcli` command or flag that doesn't exist,
in backticks or as a JSON argument list. It checks the runtime skills too when
the runtimes repository is beside the backend.

### Service commands

`service exec` runs one command through the runtime's shell as
`<shell> -c <command>`, in one starting or running cell of the current
release, as the service's user, in `/srv` (or `/srv/<root_dir>`), with the
service's variables and no terminal. The base runtime's
`angelcloud-shell` runs a plain `/bin/sh` for a command, so a login profile
can't print into its output, and a login shell when started without
arguments. A sleeping On-demand service wakes first. The response has
`exit_code` (null when the command timed out), `stdout`, `stderr` (together at
most 1 MB, `truncated` past that), and `timed_out`. Up to four commands run in
a service at once, beside its one interactive shell; a fifth gets 409.

It is a Write route for users with the Writer role or above and for API keys
with Read + Write or above, so under MCP it runs with
`run_abcli_write_command`. There the timeout defaults to 30 seconds and is
capped at 35, so the tool call returns within the client's wait, and the
response is printed as TOON. Every command is recorded in the namespace
activity log as `service.exec`, with the command (up to 512 characters) and
the timeout, so commands must never carry passwords or tokens.

`service shell` is the console's Shell from a terminal and shares its limit
of one interactive shell per service; opening one is recorded as
`service.shell`. The `service-operations` and `service-investigate` skills,
and the MariaDB, PostgreSQL and WordPress runtime skills, use `service exec`:
the agent asks the user before a command that deletes or overwrites data,
never puts a secret in a command, and points the user to the Shell tab or
`abcli service shell` for those.

### Probing a service

`service check <service> [--path /health]` checks that a deployed web service
answers. The backend sends one GET to the service's platform hostname through
the edge of the service's region (its private address, or the edge on the
backend's own host when it has none), the way it fetches service favicons, and returns the
`url`, `status`, `duration_ms`, a few response headers, and up to 2 KB of the
body. A binary body is flagged instead of returned. A service that can't be
reached, or doesn't answer within 10 seconds, still returns HTTP 200, with an
`error` saying why.

It can reach only the service it names: the host comes from the service, the
caller supplies only a path, and redirects are reported, not followed. It is a
Read route for web services only, limited to a burst of 10 probes per service
and then one every six seconds, and it records no activity. `service show` runs
one for a running web service, and the `service-deploy` skill checks after
every successful deployment, because a
succeeded deployment means the cells started, not that the app serves
requests.

## Distribution

`make cli` in the backend builds `abcli` for macOS, Linux, Windows, and FreeBSD
on amd64 and arm64. It stamps each binary with the source version and writes the
binaries and `SHA256SUMS` to `dist/abcli/`.

`make deploy-cli` publishes the latest set to `/cli/abcli/`, with plain binary
names such as `abcli-linux-amd64` and `abcli-windows-arm64.exe`. The POSIX
installer at `/cli/install.sh` detects the host platform and validates the
binary against `/cli/abcli/SHA256SUMS` before installing it in `~/.local/bin`.

`abcli login` reads the server's authorization server metadata for its issuer
and endpoints, opens a browser, uses PKCE with a loopback callback, and stores
the refresh token in the user's config directory. It checks that the callback's
`iss` is the published issuer, so it works against any server that publishes
metadata, not only `ANGELBASE_URL`'s default. It serializes refresh across
concurrent CLI processes. An explicitly configured API key takes precedence.

`abcli logout` revokes the saved refresh token, which ends that session on the
server, and removes the file. It removes the file even when the server can't be
reached.

`abcli update` updates in place from the same files, under `ANGELBASE_URL`. It
compares its own SHA-256 with `SHA256SUMS`, so it needs no version file. When
they differ, it downloads the platform's binary beside the current one,
verifies it, retrying once in case a release lands mid-download, and renames it
over the running binary. On Windows the running binary is moved aside first,
since it can't be overwritten. A failed download or checksum leaves the
installed binary untouched.

Caddy serves the whole bundle through `www/cli`. The deployment stages and
checks the new files, then atomically switches that symlink. Retained bundles
live alongside it and have no public URLs.

## Where the spec lives

The spec is `backend/api/openapi.yaml`, embedded as `api.OpenAPI` and served as
`/api/openapi.json`. It documents the HTTP API; `access_test.go` checks it
against each route's access level. The console's API reference page loads it
with the pinned `redoc` build. `make api-lint` validates it with Redocly.
