# GitHub in abcli and agent skills

Plan for exposing GitHub sources, source switching and push deploys to `abcli` and
the hosted MCP agent skills.

Status: implemented. The backend and console are live; this change adds the CLI,
skills and documentation.

## What already works

- A service can use a GitHub repository through the namespace's GitHub App
  connection: `git_provider=github`, `git_installation`, `git_repo_id`,
  backend-owned `git_repo`/`git_default_branch`, and no Git secret.
- Connections belong to the namespace. Removing or demoting the member who
  authorized one does not revoke it.
- `GET /api/namespaces/{id}/github/connections` is readable with namespace read
  access.
- `GET /api/namespaces/{id}/github/repositories` and
  `GET /api/namespaces/{id}/github/repositories/{repoId}/refs` use namespace
  **write** access, so namespace API keys with write access can list
  repositories and refs. They never return tokens.
- A standalone service can switch between GitHub and Git with `service update`.
  The backend refuses a branch, a parent with branches, and a service with an
  active deployment, then bumps the checkout and build-cache generations.
  Switching to GitHub turns `auto_deploy` on; switching to Git clears the GitHub
  fields.
- GitHub services deploy on every push by default and create a GitHub check run.
  A GitHub **Re-run** deploys that commit again.

## What was missing

| Area | Today | Gap |
| --- | --- | --- |
| Create from GitHub | `service create` only has `--repo` and `--git-secret` | No flag for `git_provider`, `git_installation` or `git_repo_id`; `--data` is the only escape |
| List repositories | No `github` noun | An agent cannot discover the namespace's installations and repositories |
| List refs | No command | An agent cannot list branches and tags for a repository |
| Check connection | No command | An agent cannot tell whether GitHub is connected or the App is installed |
| Switch source | `service update` cannot set the provider fields without `--data` | No first-class Git ↔ GitHub switch |
| Auto-deploy | No flag | `auto_deploy` can only be changed in the console |
| Skills | `service-create` only describes Git URLs | No GitHub path, no source-switch guidance, no push-deploy/check-run guidance |
| Docs | `docs/github.md` said the CLI and MCP were unchanged | `docs/abcli.md` and `user-docs/docs/mcp.md` lacked the commands and skill |

`--root-dir` already exists and needs no new flag. Google Drive photos, realtime
status, card layout and other console work are out of scope.

## Decisions

1. **New `github` noun with three read commands.** `github connections`,
   `github repositories`, `github refs <repository>`. No connect or disconnect
   command: connecting and installing are browser OAuth flows in Settings →
   Integrations.
2. **The repository flag selects the provider.** `--github-repo` means GitHub;
   `--repo` means Git. There is no redundant `--git-provider` flag and no raw
   installation/repository ID flags:
   - The backend validates a GitHub source through the same live-connection
     listing the CLI uses, so raw IDs cannot bypass visibility.
   - A separate provider flag would only add conflicting combinations.
   - `--data` remains the escape hatch for scripts that already hold raw IDs.
3. **One new `github` skill.** It covers checking the connection, choosing a
   repository and ref, creating a GitHub service, switching source, and push
   deploys. `service-create` points to it. `service-deploy` gains a short
   GitHub push/check-run section. The other three skills stay unchanged.
4. **Source switching stays on `service update`.** `--github-repo` switches to
   GitHub and `--repo` switches to Git. The backend remains the source of truth
   for branches, families and active deploys.
5. **`--auto-deploy` is GitHub-only.** Omitted sends nothing: on for a new
   GitHub service, on when `service update` switches a service to GitHub,
   otherwise unchanged. `--auto-deploy=false` opts out.
6. **Repository listing needs Read + Write.** `github connections` is read;
   `github repositories` and `github refs` are write-level because the backend
   routes require write access. This is documented in the commands, skill and
   docs.

## CLI design

### New noun

Group it with services:

```text
abcli github connections
abcli github repositories
abcli github refs <repository>
```

| Command | API | Level | Output |
| --- | --- | --- | --- |
| `github connections` | `GET /api/namespaces/{id}/github/connections` | Read | `id`, `account_login`, `account_type`, `live`, `revoked`. When GitHub is not configured or no account is connected, a human-readable hint to connect it in Settings → Integrations |
| `github repositories` | `GET /api/namespaces/{id}/github/repositories` | Write | One row per repository: `account`, `installation`, `id`, `full_name`, `private`, `default_branch`, `truncated` |
| `github refs <repository>` | Resolve through `github repositories`, then `GET .../repositories/{id}/refs` | Write | `default_branch`, `branches`, `tags`, `truncated` |

`<repository>` is a full name (`acme/web`) or a numeric repository ID. Matching
ignores case for a full name. A numeric value is matched against repository IDs.

The implementation lives in a new `backend/internal/abcli/cmd_github.go`. It
adds the noun and the three commands, plus a shared resolver used by
`service create` and `service update`. `discover_abcli_commands` picks the new
noun and commands up automatically.

### Service flags

Add two flags to the shared `serviceFlags` in `cmd_service.go`:

| Flag | Field | Behavior |
| --- | --- | --- |
| `--github-repo` | resolves to `git_installation`, `git_repo_id` | GitHub repository as `owner/name` or numeric ID. Implies `git_provider=github` |
| `--auto-deploy` | `auto_deploy` | GitHub only. `--auto-deploy=false` turns push deploys off. Omitted keeps the backend default |

`--repo`, `--ref`, `--root-dir` and `--git-secret` keep their current meaning.
`--ref` also works for GitHub branches, tags and commit SHAs. `--root-dir` is the
monorepo path.

### Rules in `serviceBody`

`serviceBody` already merges `--data`, direct flags and update-time lookups. Add
GitHub handling there so create and update share it:

- **`--github-repo` given:**
  - Refuse `--repo` and `--git-secret` in the same command.
  - Set `git_provider=github`.
  - Resolve the repository through `github repositories`; set
    `git_installation` and `git_repo_id` from the match.
  - If nothing matches, fail with: the repository is not available to this
    namespace; run `abcli github repositories`, or install the GitHub App on the
    repository.
- **`--repo` given:**
  - Refuse `--github-repo`.
  - Set `git_provider=git`.
  - If this changes an existing GitHub service, require the new URL; the
    backend clears the GitHub installation, repository and default branch.
- **`--auto-deploy` given:**
  - Allowed only when the resulting provider is GitHub (from the flag, the
    current service, or a `--data` body).
  - A Git service or a create without a GitHub source fails with a usage error.
- **Neither repository flag, update:** leave the provider and repository fields
  alone. `service update web --auto-deploy=false` changes only the switch.
- **Create:** `--github-repo` creates a GitHub service; `--repo` creates a Git
  service; neither keeps the current editor/application behavior.
- **Omitted `--auto-deploy`:** do not send the field, so a new GitHub service
  gets the backend's `true` default, and switching a Git service to GitHub
  turns it on; otherwise an existing service keeps its value.

`--data` is applied first. If it already sets a complete GitHub source, the CLI
does not resolve anything unless `--github-repo` is also passed; an explicit flag
overrides the body.

### Examples

```text
abcli github connections
abcli github repositories
abcli github refs acme/web

abcli service create web --runtime node-24 --tier x1 --github-repo acme/web
abcli service create web --runtime node-24 --tier x1 --github-repo acme/web --ref main --root-dir apps/web
abcli service create web --runtime node-24 --tier x1 --github-repo acme/web --auto-deploy=false

abcli service update web --github-repo acme/other
abcli service update web --repo https://git.example.com/acme/web.git
abcli service update web --auto-deploy=false
```

## Skill design

### New `github` skill

Path: `backend/internal/skills/github/SKILL.md`.

Description: “Use when creating or switching a service to a GitHub repository,
or checking the namespace's GitHub connection, repositories, branches, or tags.”

Content:

1. **Check the connection.** Run `github connections`. If GitHub is not
   configured, stop and tell the user the operator must finish the App setup. If
   no connection is live, ask the user to connect in Settings → Integrations and
   install the App on the repository's account. Never ask for a token, never
   use `--git-secret` for GitHub, and never paste credentials into a URL.
2. **Choose the repository and ref.** Run `github repositories` and pick by
   `full_name`. Run `github refs <repository>` when the user names a branch or
   tag. A user-supplied `https://github.com/acme/web` becomes `acme/web`. Use
   `--root-dir` for a monorepo. Say that listing needs Read + Write access.
3. **Create.** Load `service-create` for runtime, tier, region, volumes,
   variables and deploy steps. Pass `--github-repo owner/name`, `--ref` when
   chosen, and `--root-dir` when needed. Do not pass `--repo` or `--git-secret`.
   Omitting `--ref` follows the repository's default branch.
4. **Switch an existing service.** Run `service show <service>` first to see
   its current provider, repository, ref and `auto_deploy`. Then
   `service update <service> --github-repo owner/name` goes Git → GitHub, and
   `service update <service> --repo <url>` goes GitHub → Git. Ask first: the
   switch resets the checkout and build cache and applies on the next deploy;
   running cells keep the current release until then. The backend refuses a
   branch, a parent with branches, or an active deployment, so report that
   instead of retrying.
5. **Automatic deploys.** On by default for GitHub. Every push deploys the
   pushed commit and creates a GitHub check run without `service deploy`.
   `--auto-deploy=false` turns it off. A GitHub **Re-run** deploys that commit
   again. A failed check is a failed deployment: use `service-deploy` to read
   the release log.
6. **Branches.** `service branch` inherits the GitHub source; a GitHub branch
   needs no repository flags. A branch cannot switch source. A parent with
   branches keeps its source until they are deleted.
7. **Never guess.** Don't invent repository names or installation IDs. Don't
   switch a service the user didn't ask to switch. Don't print tokens.

### `service-create` changes

- Description: change “repo” to “repository or GitHub repository” so GitHub
  tasks also surface it.
- In “3. Create or update it”, split the repository bullet:
  - **GitHub repository:** load the `github` skill and pass `--github-repo`;
    no `--repo`, no `--git-secret`.
  - **Git repository:** keep the existing `--repo`/`--git-secret` instructions.
- Add one GitHub example to the JSON examples.
- Add one line to the Stay Current/defaults paragraph: GitHub services also
  deploy on every push by default; pass `--auto-deploy=false` to opt out.
- Keep the existing Git and editor paths unchanged.

### `service-deploy` changes

Add a short “GitHub pushes” subsection after “2. Deploy”:

- With automatic deploys on, a push starts a deployment and a check run; there
  is nothing to run manually.
- Follow the push deployment with `deployment list`/`deployment show`; a failed
  check is a failed deployment, so use the existing release-log steps.
- A GitHub **Re-run** starts another deployment for that commit.
- `service deploy` is still the manual path after settings changes or for a ref
  that hasn't been pushed.

### No changes

- `service-investigate`: deployment and release records already cover GitHub
  check failures; the `service-deploy` skill owns the failure flow.
- `service-operations`: unchanged.
- `service-source-edit`: repository services are already excluded.

## Documentation

| File | Change |
| --- | --- |
| `docs/abcli.md` | Add the `github` noun and verbs, the two service flags, GitHub examples, the source-switch notes, and the `github` skill row |
| `docs/github.md` | Replace “MCP and the CLI are unchanged” with the command/skill behavior; document that listing needs write access and that source switching applies on the next deploy |
| `docs/github-cli-skills.md` | This plan |
| `user-docs/docs/mcp.md` | Add `github` to the built-in skills table and add GitHub example prompts |
| `user-docs/docs/api-keys.md` | Add a GitHub create example; note that repository listing needs Read + Write and that connecting GitHub needs a signed-in user |
| `user-docs/docs/services/create-service.md` | No change: it already describes the GitHub console path |

No OpenAPI change: the repository and refs routes are already documented, and
adding CLI commands does not add HTTP routes.

## Tests

| Test | What it covers |
| --- | --- |
| `internal/abcli/cli_test.go` or new `cmd_github_test.go` | Fake `github/connections`, `github/repositories` and `refs` responses; output columns and empty states |
| Same | `service create --github-repo` and `service update --github-repo` request bodies: provider, installation, repository ID, `root_dir`, `ref`, `auto_deploy` |
| Same | Conflicting flags (`--repo` + `--github-repo`, `--git-secret` with GitHub, `--auto-deploy` on Git) |
| Same | Unknown/unavailable repository and no-live-connection errors |
| `internal/skills/skills_test.go` | Expected skill names include `github` |
| `internal/abcli/skills_test.go` | Existing checker validates every command and flag named by the new and updated skills |
| `internal/platform` | Existing GitHub tests already cover route access for namespace keys and source switching; no new backend route |

Run `go test ./...`, `make api-lint`, and the frontend is untouched (no build
needed for this change).

## Implementation order

1. **CLI read commands.** Add `cmd_github.go`, the `github` noun, the three
   commands and the shared resolver; tests.
2. **CLI service flags.** Add `--github-repo` and `--auto-deploy`, the
   `serviceBody` rules, and create/update tests.
3. **Skills.** Add `github/SKILL.md`; update `service-create` and
   `service-deploy`; update `skills_test.go`; run the skill command checker.
4. **Docs.** Update `docs/abcli.md`, `docs/github.md`, `user-docs/docs/mcp.md`
   and `user-docs/docs/api-keys.md`; commit the plan status.
5. **Ship.** Deploy the backend (hosted MCP commands and skills), then publish
   the `abcli` binaries with the normal CLI release path.
6. **Verify.** Create a GitHub service with a user login; list repositories and
   create one with a namespace key; push to deploy and read the check run;
   switch Git ↔ GitHub on a standalone service; confirm a branch/active deploy
   is refused.

## Out of scope

- `github connect`/`github disconnect` commands: browser OAuth.
- Raw installation/repository ID flags: `--data` covers scripts, and the backend
  validates through the same listing.
- Re-running checks from the CLI: GitHub owns that button.
- Any console, Google Drive, realtime or layout work.

## Risks and edge cases

- **Provider inference.** Passing `--repo` to a GitHub service switches it to
  Git. The skill warns about the switch and asks first; the CLI help says the
  same. `--data` remains available for advanced scripts.
- **Listing permissions.** A read-only key can check connections but cannot list
  repositories or create a service. The command descriptions and skill say
  “Read + Write”.
- **Truncated listings.** The API caps an installation at 1,000 repositories
  and sets `truncated`; the CLI exposes the field so an agent can tell the user
  to narrow the App's access.
- **Active deploy.** A source switch during `pending`, `checking_out`, `building`
  or `rolling_out` is refused by the backend. The CLI reports the message; the
  skill says to wait and retry after the deploy.
- **Namespace ownership.** Connections are namespace-owned, so a namespace key
  with write access can use them without a user session. Connecting a new GitHub
  account still needs a signed-in user.
