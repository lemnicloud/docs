# Service templates

Status: implemented, with the WordPress and Odoo templates. The console runs templates
and the backend stores them. Setup is tested against a simulated platform and a local
backend only; a run on a real runner is still to do.

A service template, **Template** in the console, creates several services that
work together, on one private network, and connects them. The user answers only
what nobody else can, such as a site title and an administrator email. The console
creates the database account, passes its password to the application and runs the
first setup.

## What exists already

Almost every part a template needs is in production:

| Need | Existing part |
|---|---|
| Private network and names | [Networks](networks.md): `<service>.<network>.internal` |
| Create a database user and database | `user.create` on the MariaDB and PostgreSQL runtimes |
| Give an application its database | A connection action such as `site.configure`, or an environment variable |
| Run setup before the port opens | [Service operations](service-operations.md) accept a starting cell |
| Retry an accepted operation | The same actor, service, operation, context and `request_key` return the original run |
| Generated passwords | `generatePassword` in `frontend/src/lib/operation-fields.ts` |
| Smallest suitable tier, limits, cost | The new service page |

A template is the part that runs these in order. Without it the user does it by
hand: they copy a password out of MariaDB's Actions and paste it into
WordPress's setup. [The WordPress plan](wordpress-plan.md) left cross-service
provisioning out on purpose. A template adds it in the console, so runtimes still
never call each other.

## Decisions

1. **The console runs a template.** It makes the same API calls the user could make,
   with the user's own session. No new privileges, no backend orchestrator.
2. **A template is data, never code.** It is JSON with a fixed set of step types.
   The console never evaluates scripts from a template, and a template cannot run a
   shell command. Stored JavaScript would run with every visitor's session.
3. **A template leaves ordinary services behind.** It is a starting point: there is
   no record of the group, and nothing is managed as a group later. The shared
   network shows what belongs together.
4. **The console keeps passwords in memory.** It sends them only to password
   fields and secret environment variables. Browser storage, definitions, logs
   and the recovery journal never contain resolved secrets.
5. **No tiers or pools in a definition.** Those belong to the operator. The
   console picks the first tier that meets the recommended CPU and memory, and the user can
   change it.

## Definition

```json
{
  "format": 1,
  "name": "wordpress",
  "title": "WordPress",
  "description": "A website or blog with its own database.",
  "inputs": {
    "title": {"type": "text", "label": "Site title", "required": true, "max_length": 160},
    "username": {"type": "text", "label": "Admin username", "required": true, "max_length": 60},
    "email": {"type": "email", "label": "Admin email", "required": true, "max_length": 100},
    "password": {"type": "password_random", "label": "Admin password", "required": true,
                 "min_length": 8, "random_length": 20,
                 "password_charset": "abcdefghijkmnpqrstuvwxyzABCDEFGHJKLMNPQRSTUVWXYZ23456789"}
  },
  "input_order": ["title", "username", "email", "password"],
  "generate": {
    "db_root": {"length": 32},
    "db_password": {"length": 32}
  },
  "services": {
    "db": {"runtime": "mariadb", "suffix": "db", "volume": true, "recommended_cpu": 0.5, "recommended_memory_mb": 512},
    "web": {"runtime": "wordpress", "volume": true, "recommended_cpu": 0.5, "recommended_memory_mb": 512}
  },
  "service_order": ["web", "db"],
  "steps": [
    {"deploy": "db"},
    {"deploy": "web"},
    {"run": "admin.password", "on": "db", "label": "Set up the database",
     "values": {"password": "${generate.db_root}"}},
    {"run": "user.create", "on": "db", "table": "users", "label": "Create the database user",
     "values": {"username": "wordpress", "password": "${generate.db_password}", "create_database": true},
     "if_exists": {"match": {"username": "wordpress"}, "run": "password.change",
                   "values": {"password": "${generate.db_password}"}}},
    {"run": "site.configure", "on": "web", "label": "Connect the database",
     "values": {"database": "${services.db.endpoint}", "database_name": "wordpress",
                "database_user": "wordpress", "database_password": "${generate.db_password}"}},
    {"run": "site.install", "on": "web", "label": "Install WordPress",
     "values": {"title": "${inputs.title}", "site_url": "${services.web.url}",
                "username": "${inputs.username}", "email": "${inputs.email}",
                "password": "${inputs.password}"}}
  ],
  "open": {"service": "web", "path": "/wp-admin/", "label": "Open dashboard"}
}
```

- **`inputs`** use the operation field format, so the existing form fields and
  validation render them. Anything the user must keep, such as an administrator
  password or an encryption key, is an input. See
  [Generated secrets](#generated-secrets).
- **`generate`** is only for passwords the services use between themselves. The
  user never sees them. They contain only ASCII letters and digits, so they are
  safe inside a connection URL.
- **`services`** holds two or more services, with no upper limit. `env` sets
  variables before the first deploy, and each entry says whether it is `secret`.
  `min_memory_mb` raises the runtime's minimum when a template needs it.
  `recommended_cpu` and `recommended_memory_mb` are where the tier starts: the first
  one with both, or the first that fits when none has it. The user can still pick a smaller
  one, and the form says it is below the recommendation.
  `volume_mb` suggests a size; without it, the new service page's default applies.
- **A service on a runtime that builds code**, such as Odoo 20, gets a **Repository**
  card in the form, the same one as on the new service page: GitHub or Git, saved
  credentials, branch and working directory. The service starts with the runtime's
  `example_entrypoint` and `default_port`, so the definition says nothing about it.
  Such a runtime needs an `example_entrypoint`, or the template isn't offered.
- **`input_order`** and **`service_order`** say how inputs and services are listed. Each
  names every key once. The database sorts object keys, so without one the order is
  alphabetical.
- **`steps`** run in order, one at a time. There are two kinds: `deploy` and `run`.
- **Placeholders** are `inputs.*`, `generate.*`, and for each service `host`,
  `port`, `endpoint` and `url`. They are replaced once, in string values only.
  There are no expressions. An unknown placeholder makes the definition invalid.

An application that reads its database from a variable creates the account first
and deploys second:

```json
"services": {
  "db": {"runtime": "postgresql", "suffix": "db", "volume": true},
  "web": {"runtime": "<application>", "env": {
    "DATABASE_URL": {"secret": true, "value": "postgresql://app:${generate.db_password}@${services.db.endpoint}/app"}
  }}
}
```

Treat every `generate.*` value and password input as secret, even inside a longer
string. Allow it only in `password` and `password_random` operation fields,
including recovery actions, and in environment variables with `secret: true`.
Reject it everywhere else, even where the runtime allows a non-secret value.

### Generated secrets

When an operation's secret field offers generation (`password_random`), the
console generates the value. The user never has to press **Generate**, invent a
password or copy one from one service to another.

- **Between services,** such as a database password: generated and passed along
  without a field or a question.
- **For the user,** such as an administrator password: the form opens with a value
  already filled in, with Show, Copy and Generate controls. The user can replace it
  or leave it alone. The final screen shows it again with a Copy button.

Every required `password_random` field in a template's steps must get its value from
`generate` or from a `password_random` input. The definition check refuses a
template that leaves one to the user. Values follow the field's length limits and
come from the existing `generatePassword`.

After a reload the old value is gone. If a remaining step needs it, the form opens
with a new one and says that it replaces the earlier password. If its step already
succeeded, the final screen says the password was shown before setup and can't be
shown again.

This applies to templates. Forms in Actions keep their **Generate** button.

## Running a template

**Keep the tab open until setup finishes.** Show this on the progress page
and warn before leaving. Closing the tab stops the console from submitting
further steps. Requests already accepted by the server may still finish.

1. **Check.** Validate the definition, write access, account approval, runtime
   availability in the region, names and combined namespace limits for CPU,
   memory, storage and networks.
2. **Create.** Create a network or record the selected existing network as
   reused. Create each service with its volume. Save each ID before its request, as
   described in [Retry and reload](#retry-and-reload).
3. **Follow the step list in order.** A `deploy` step saves the service's variables,
   then completes when the server accepts the deployment.
   Continue immediately. A service may need a setup action before it accepts
   connections, so waiting for its deployment here could block its own setup.
4. **Handle actions in place.** At each `run`, poll the target's descriptor and
   inspection until the operation and any required table are available on the starting
   or running cell. Invoke with the current runtime version and descriptor hash.
   Wait for that operation to succeed before advancing.
5. **Finish.** Wait for all deployments to succeed and all services to be
   healthy. Show the address and the passwords meant for the user, then clear the
   journal.

Monitor submitted deployments throughout setup. Stop immediately on terminal
failure, permission loss or an incompatible descriptor. For transient startup
or connection errors, back off from one to ten seconds between polls and pause
after ten minutes per wait. These are proposed defaults. Show the last known
state and offer **Retry** and **Finish by hand**. A timeout leaves the outcome
unknown. Check server state before submitting anything else.

### Table actions

For `user.create`, send `context: {table: "users", action: "user.create"}`.
For a row action such as `password.change`, page through the table to find
exactly one matching row with that action available. Use its opaque `id` and
`revision` in the [invocation context](service-operations.md):

```json
{
  "context": {
    "table": "users", "action": "password.change",
    "row_key": "<row id>", "row_revision": "<row revision>"
  },
  "values": {"password": "${generate.db_password}"}
}
```

Send only editable values. The server binds `username` from the row. On a
stale revision, refresh and verify the target again. Stop for manual review
if the identity is uncertain or the match is ambiguous.

### Retry and reload

Scope each `localStorage` journal to the account, namespace and run ID, and keep a
copy of the definition in it. A run continues with the definition it started with,
even after the console ships a new one. Hold an exclusive Web Lock for the run
while executing, recovering or cleaning up. Another tab that opens the run says it is
open elsewhere.

Choose each record ID and request key in the console, and save it to the journal
before sending the request. A lost response can then always be checked. Keep
inputs, resolved values and passwords out of the journal, and ask again for inputs
that a remaining step needs. Without a journal, the services' Actions pages finish
the setup.

| Interrupted request | How to continue |
|---|---|
| Create a network, service or volume | Fetch the record by its saved ID. If it exists, this run created it. If not, send the request again with the same ID |
| Save variables | Save them again. A stored immutable variable keeps its value |
| Deploy | Read the service's deployments. Follow the one that exists, or deploy if there is none |
| Run an action | Look for the saved request key in `GET /api/services/{id}/operation-runs`. If it is there, follow that run. If not, send the action again |

Check the runs before polling for availability: an action that already succeeded may
no longer be available. A failed action is retried with a new request key. If a run's
outcome is `unknown`, do not repeat the action unless `if_exists` covers it; offer
**Finish by hand** instead.

Choosing the ID works for `networks`, `services` and `volumes`, and a repeated create
with the same ID is refused. `TestUsersChooseRecordIDs` in the backend holds this.

### Lost generated passwords

A generated password is lost when the tab closes. The placeholders show which steps
and variables use it.

- If every step that uses it succeeded, do nothing. The services already have it.
- Otherwise generate a new one and repeat every step that uses it. A step that
  creates an account runs its `if_exists` action when the account is already there.
  Save the variables that contain the password again before their service deploys,
  or follow the rollout if it already did. Never change an immutable variable.

A template creates its own database service, so an account matched by `if_exists`
belongs to this run. Every action that uses a generated password must be safe to
repeat or declare `if_exists`. The console cannot check this, so template reviews
must.

### Cleanup

Before the first deployment request, roll back only confirmed resources created
by this run after a definite failure. Once a deployment may have been submitted,
require explicit confirmation. **Delete created resources** lists the names
first. Recheck ownership and dependencies, delete services, wait for cells
to stop and volumes to detach, then remove owned volumes and the unused owned
network. Never delete a reused network or anything whose ID is not in the journal.
Report anything left behind and retain the journal for cleanup retries. A run that
started deleting can only be deleted further, never continued.

## Console

- **Entry:** a **Use template** button beside **New service**, in the Services page
  header and in its empty state. It is the secondary button, and opens
  `/ns/$ns/new/template`. The command search gets the same entry. The new service
  page itself does not change. No new sidebar item, since there is nothing
  to manage as a group afterwards.
- **Form:** one page with a name, a region and the template's inputs. A collapsed
  **Resources** section has the new service page's model cards and tier slider for each
  service, with its volume size, and the network. The total cost is always visible.
- **Names** come from one name: `blog` gives service `blog`, service `blog-db` and
  network `blog`. These are the names the agent skills already use.
- **Progress:** one row per service with its current step in plain words, such as
  "Creating the database user". No step numbers.
- Templates that cannot run in the region are hidden.

The code, in `frontend/src`:

| File | Contents |
|---|---|
| `lib/service-templates.ts` | Types, definition check, placeholders, generated secrets |
| `lib/service-template-run.ts` | The journal and the runner, without React |
| `lib/service-plan.ts` | Tier choice and limit checks, shared with the new service page |
| `components/template-inputs.tsx` | The template's questions |
| `components/repository-choice.tsx` | The repository section, shared with the new service page |
| `pages/NewFromTemplate.tsx` | Form, progress and final screen |
| `hooks/use-service-templates.ts` | Reads the definitions from the backend |

A definition that fails its check is left out of the console.

## The template collection

Definitions are kept like runtimes: files in the runtimes repository, applied to a
backend collection. The console reads them from there, so a template can be added,
changed or withdrawn without a console release. The backend never runs one.

Agents do not need templates: the service and runtime skills already cover these
setups through `abcli`.

### Who changes what

Definitions are written in Git and switched on in the database.

| Part | Owner | Why |
|---|---|---|
| `definition` | `templates/<name>/template.json` in the runtimes repository | Reviewed, and tested next to the operations it calls |
| `enabled`, `sort_order` | Operator, in PocketBase admin | Withdrawing a template can't wait for a release |

The runtimes workflow runs daily or by hand. It writes only `definition`, so it never
undoes an operator's switch. It does overwrite a definition edited in admin. A new
template arrives disabled. The operator enables it once it has worked on a development
backend.

### Backend

A migration creates `service_templates`, with no rules, so only superusers reach the
records:

| Field | Type |
|---|---|
| `name` | Text, unique, a DNS label |
| `definition` | JSON, at most 64 KB |
| `enabled` | Bool, off by default |
| `sort_order` | Integer |

The title and description stay inside the definition, so nothing is stored twice. The
card keeps using the icon of the runtime that `open` names. The migration adds no
records.

- `GET /api/platform/service-templates` returns `{"items": [<definition>, ...]}`, only
  enabled ones, by `sort_order` then name. It is `userOnly()`: API keys don't need it.
  The collection goes in `keyClosedCollections`.
- A validate hook in `internal/platform/service_templates.go` makes the same checks as
  `templateProblems`, refuses unknown fields, and requires `name` to match the
  definition's. The save fails with the reason. An operator can still disable or reorder
  a template saved under older rules, but not enable it.
- The hook does not look at descriptors. They belong to built runtime versions, which
  can differ between pools and change after the save.
- There is no activity event. Reads change nothing, and a definition belongs to no
  namespace.

The check exists in Go and in TypeScript. `internal/platform/testdata/service_templates.json`
in the backend lists broken definitions and what is wrong with each. Both test suites
run it, the console's when the repositories are side by side.

### Runtimes repository

- `templates.py` has `validate`, `plan` and `apply`, with the credentials and
  `--write` rule of `runtime.py`. Removing a template here deletes nothing; `plan`
  reports the leftover record and the operator disables it.
- `validate` checks every step against the descriptors in `catalog`. The daily workflow
  runs it before it syncs, so a renamed operation stops the sync instead of breaking a
  template.
- The workflow applies templates after `runtime.py sync` has waited for runtime builds,
  so the operations a template needs are usually there first. It applies them even when a
  build failed, so one broken runtime doesn't hold back every template. If an operation
  is missing, setup stops at that step with **Finish by hand**.

### Console

- `useServiceTemplates()` reads the route. Loading and failure use the form's
  existing skeleton and **Retry**. There is no bundled fallback: it could offer a
  template the operator withdrew.
- `usableTemplates` runs `templateProblems` on everything received, and treats a
  definition with missing parts as broken. One bad definition hides
  only itself.
- The form keeps the definitions it opened with, so a refetch can't change the
  questions while someone is typing.
- A setup in progress keeps its own copy, so
  editing or disabling a template doesn't affect it.

### Changing the format

An open tab can run an older console than the definitions it receives. The console
skips a `format` it doesn't know. An optional field that an older console can safely
ignore keeps the format number; anything else raises it. The backend refuses unknown
fields, so a new field ships in the backend first, then the console, then in
definitions.

### Rollout

Each step works with the one before it still live.

1. **Backend.** Deploy before the runtimes change is pushed: the daily workflow fails
   when the collection is missing. Nothing reads the collection yet.
2. **Runtimes.** Push, then run the workflow, or `templates.py plan` and
   `apply --write`. WordPress arrives disabled.
3. **Enable WordPress** in admin. Until then the new console offers nothing.
4. **Console.** Deploy.
5. **Check.** Create a site. Disable the template and confirm that it disappears and
   that a setup already started still finishes.

To roll back the console, restore the previous build, which has WordPress bundled. The
backend and runtimes changes can stay.

### Left out

- Templates made by users or shared between namespaces. They would need ownership,
  review and limits.
- An editor in the console, versions and usage counts. Git has the history.
- Templates limited to a region. The console already hides one that can't run there.

## Templates

Templates need no backend change. A new one fits the definition format the backend
already accepts, or takes what it needs from runtime data, as the repository does.

| Template | Services | What the user gives |
|---|---|---|
| WordPress | WordPress, MariaDB | Site title, administrator login |
| Odoo | Odoo 20, PostgreSQL | Addons repository and branch; a database manager password is filled in |

**WordPress** installs the site, so the final screen opens its dashboard.

**Odoo** stops short of creating a database. Odoo's own database manager does that and
asks for the database name, language, country and administrator, so the final screen
opens `/web/database/manager` and shows the manager password. Odoo refuses to run as
`postgres` and its manager needs to create databases, so the template creates a
PostgreSQL superuser `odoo` with Create user's **Superuser** option. Both services use
0.5 vCPU and 1024 MB: Odoo's minimum, and what Odoo's guide asks of PostgreSQL. The
websocket port and its `/websocket` route come from the runtime's defaults, which the
backend applies to a service created without ports.

A template with three services is still to come.

Problems that belong to one runtime are out of scope here. They are handled in that
runtime when its template is written.

## Activity and security

- Every request a template makes already records its own activity event, with the
  user as the actor. Templates add no event type.
- A definition can only call operations the user may already run in their own
  namespace. The server checks each call as usual.
- A database administrator password is generated and then discarded. The user can
  set a new one in Actions.

## What's left

1. Run the WordPress and Odoo templates on a real runner.
2. Add a template with three services.

## Tests

`frontend/tests/service-templates.test.ts` runs the WordPress template against
`fake-platform.ts`, which holds deployments until setup runs, refuses a wrong
database password and takes each request key once. It covers:

- Broken definitions, using the backend's cases, and secret destinations.
- The definitions in `runtimes/templates`, against the descriptors in `catalog`.
- Every write lost before and after it was accepted, and a reload between any two
  steps, twice. Each ends with one site, one database user and no extra records.
- Failed and unclear actions, failed deployments, timeouts, a refused create, a reused
  network and cleanup.
- No input or password in storage, and immutable variables kept.

Still to do on the development VM: sign in to the finished site after a clean run,
after closing the tab once the database user exists, and after closing it once
WordPress is installed.

## Name

The console says **Template**. Railway uses the word, and it says "starting point",
which matches decision 3. "Stack" was rejected: on Heroku it means the operating
system image, and it suggests a group that is managed later.

These docs also call a built runtime version a *template* (see
[architecture.md](architecture.md)). Users never see that one. In docs and code,
write "service template" where the two could be confused.
