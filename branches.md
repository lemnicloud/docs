# Branches

Status: built. Backend, runner and console, November 2026.

A **branch** is a service that deploys another Git branch of its parent's repository, like Netlify's branch deploys. `api` deploys `master`, and its branch `api-staging` deploys `staging`. A branch is a full service with its own cells, variables, hostname and bill. What ties it to its parent is the repository: a parent and its branches always build from the same one.

Branches aren't previews. They don't expire and aren't tied to a pull request.

## Model

`services.parent` is an optional relation to another service in the same namespace.

- It's set only when the branch is created, and never changes.
- **One level.** A branch can't have branches, so a parent is never itself a branch.
- **Only Git services have branches.** A code-editor service or an application has no repository to branch.
- **One service per Git branch in a family.** No two services in a family, the parent included, have the same `ref`, so two services never deploy the same code by accident.

## Same repository

`repo_url` and `git_secret` are copied from the parent when the branch is created.

- **On a branch, both are locked.** Neither can be changed, ever.
- **On a parent with branches,** `repo_url` is locked. `git_secret` can still be switched to another secret, and the branches follow: a branch's checkouts always sign in with its parent's current Git secret. A secret's value rotated in place applies to the whole family the same way.

A branch can change its `ref`, `root_dir`, `build_script` and everything else a service has. A new `ref` must still be unique in the family.

## Names

The user names the branch when creating it. The name input shows the parent's name and a hyphen as a fixed prefix, `api-`, and the user types the rest, `staging`, to make `api-staging`. Nothing is suggested from the Git branch. The whole name is a DNS label of up to 63 characters, unique in the namespace, and the input shows how many are left after the prefix. Other services are named with at most 50, so a parent always leaves a branch at least 12 characters after its prefix. (The limit was 37 for every service while hostnames were `<name>--<slug>`, a single label.)

**Services can't be renamed.** A service's name is fixed when it's created, branch or not. This keeps hostnames stable and keeps every branch's name starting with its parent's. The console never offered renaming, and the backend now refuses it.

## Creating a branch

`POST /api/services/{id}/branches`, by a namespace writer, creates the branch and deploys it:

```json
{
  "name": "api-staging",
  "ref": "staging",
  "tier": "<tier id>",
  "env": [...],
  "volumes": {"<parent volume id>": {"data": "copy", "size_mb": 2048}},
  "join_network": false
}
```

`name` must start with the parent's name and a hyphen, with at least one character after it. `tier`, `env`, `volumes` and `join_network` are optional, as described below.

| Copied from the parent | Not copied |
|---|---|
| Repository and Git secret, as above | Custom domains |
| Runtime, `entrypoint`, `root_dir`, `build_script`, `compiled`, `target_binary`, `port`, `type` | Path routes |
| Edge configs | The parent's volumes themselves: the branch gets its own (see below) |
| Environment variables, edited at creation (see below) | Webhooks (each has its own URL and secret) |
| Network membership, only when chosen (see below) | |

`tier` chooses the branch's size. Without it the branch uses the parent's tier. When the parent has volumes, the branch can only use a tier on the same machines, because its volumes are created there. A branch starts with one cell and `desired_state: running`, whatever the parent runs. It counts against the namespace's limits and is charged like any service.

### Environment variables

A branch usually needs some different values, like another database, so its variables are set as it's created, starting from the parent's.

- **In the console,** the New branch dialog lists the parent's variables, run and build, ready to edit. Each can be changed, removed, or kept, and new ones added, before the branch is created. A secret variable shows no value: it's kept as the parent's unless a new value is entered.
- **In the API,** `env` is the branch's whole set, in the same shape `PUT /api/services/{id}/env` takes. A secret entry with no value keeps the parent's value. A key the parent doesn't have is new. Without `env`, the branch gets the parent's variables unchanged.
- A kept value, a secret's included, is decrypted in the backend only to be sealed again for the branch: a variable's ciphertext is bound to its service, so it can't be copied as it is. The value is never returned or shown.
- `immutable` flags come with the variables they belong to. An immutable variable can't be changed in the dialog either, though it can be removed when the runtime no longer requires it.
- The usual limits and checks apply: 200 variables, 256 KB, reserved names, and the runtime's required variables.

After that the two sets are independent. Changing the parent's variables doesn't release its branches, and changing a branch's doesn't touch the parent.

### Network

When the parent is in a private [network](networks.md), the dialog offers **Join `<network>`**, off by default. Joined, the branch can reach every service on that network, which can include the parent's database, so the option says so. Off, the branch is in no network, and can join one later like any service. In the API, `join_network: true` joins the parent's network; it's refused when the parent has none.

### Volumes

A branch never shares a volume with its parent: a volume is attached to one service, and a staging branch writing to production's data is the accident branches exist to avoid. Instead, each of the parent's volumes gets a volume of the branch's own, and for each one the New branch dialog offers:

| Choice | The branch's volume |
|---|---|
| **Empty data** (default) | A new, empty volume |
| **Copy data** | A new volume holding a copy of the parent volume's files |

Either way the new volume has the parent volume's mount path, is named `<volume>-<what follows the prefix>` (for example `uploads-staging`, editable in the dialog), and starts with S3 and public access off.

**Size.** The dialog offers each volume's size, starting at the parent volume's, and it can be set smaller or larger. A staging branch often needs less room than production. The usual volume size rules apply, and the namespace's volume limits count the sizes chosen. With **Copy data**, the size must be at least what the parent volume stores now plus 16 MB, the same floor as shrinking a volume. If the parent grows during the copy and the files no longer fit, the copy fails and says so.

In the API, `volumes` maps each parent volume's id to `{"data": "empty" | "copy", "size_mb": n}`. `data` defaults to `"empty"`, `size_mb` to the parent volume's size, and a volume left out is empty at the parent's size.

**Copying** is a plain file copy, done by the volume's runner, not a ZFS snapshot or clone, so the two volumes share nothing afterwards: either can be deleted, resized or rewritten without affecting the other. The runner copies the files with ownership, modes and modification times, as the file manager's copy between volumes does, using `copy_file_range`, which is metadata only where the pool has block cloning on. Each volume is billed for what it stores, like any volume.

The copy is taken while the parent keeps running, file by file. Files that change during the copy can be caught partway, so a database's files may not be consistent with each other. The dialog says so next to **Copy data**, and suggests stopping the parent first for a clean copy of a database.

- **Placement.** A volume never moves off its runner, so the branch's volumes are created on the parent volume's runner, and the branch runs there. A branch fails to place when that runner is full, as any service with a volume does.
- **Order.** The branch's cells wait until its copied volumes are `ready`; its checkout and build go ahead meanwhile. The copy's state is kept on the dataset (`angelcloud:copy`), so a runner restart starts it over rather than reporting a half-copied volume ready. Only runners that say they can copy (`CAPABILITY_VOLUME_COPY`) are asked to. A copy that fails marks the volume `failed` with the reason. The branch stays, and its volume can be deleted and replaced with an empty one.
- **Limits.** The new volumes count against the namespace's volume limits. Creating the branch is refused if they don't fit, before anything is created.

## Shared Git store

Today every service keeps its own Git object store on each runner it's checked out on, at `repos/<namespace>/<service>/git`. A fetch downloads the ref being checked out. A new store takes one commit of it, and lists the other branches and tags without downloading them. A family shares one store instead: the parent's.

- **Where.** A branch's checkouts on a runner use `repos/<namespace>/<parent>/git` on that runner. The branch never gets a `git` dataset of its own. Its release checkouts stay under its own `repos/<namespace>/<branch>/`, so cells still mount only their own service's trees.
- **Faster first deploys.** A new branch checked out where its parent already has been downloads that branch's tip. It does not download the rest of the repository. A family placed on several runners has one store per runner.
- **One checkout at a time per family.** A checkout updates the store's refs, `HEAD` and index, so the runner holds a lock per store across fetch and checkout. Checkouts of different families still run side by side, up to the runner's checkout slots.
- **Credentials.** Every fetch in the family signs in with the parent's Git secret, so the shared store never holds anything a family member couldn't fetch itself.
- **Usage.** The store counts toward the parent's repository usage, and the namespace's repository limit as before, once instead of once per branch.
- **Lifetime.** The parent can't be deleted while it has branches, so the store is never removed under a branch. Deleting a branch leaves the store. Deleting the parent, once it has no branches, removes it as today.
- **Reset.** `POST /api/services/{id}/repo/reset`, for a namespace writer, empties the shared store and downloads one commit of each ref the family deploys. A branch resets the parent's store. Each runner that holds the family does this for its own store. One runner finishing does not stop the others. A fetch that fails leaves that runner's store as it was, and the runner tries again later. The reason is saved on the parent as `git_reset_error`. Running cells keep their checkouts. This drops objects a force push left behind.

Services without branches keep their own store as now, and become the shared store when they get their first branch.

## Shared build cache

A branch uses its parent's build cache, the same way it uses its parent's Git store. The cache is `repos/<namespace>/<parent>/cache` on each runner, mounted only into build jails. A branch never gets a cache of its own. Clearing it from either the parent or a branch clears it for the whole family. See [build-cache.md](build-cache.md).

## When the Git branch is gone

A branch's Git branch can be deleted upstream while the service keeps running. The service isn't stopped or changed: its page and its row in the service list show **Git branch no longer exists**, and a deploy fails until the branch is back or the service's `ref` is changed.

The backend sets `services.ref_missing_since` when:

- a fetch into the family's store, by any family member on any runner, no longer has the branch. The runner lists the remote's branches and tags and reports which of the family's refs are missing.
- a GitHub, GitLab or Gitea [webhook](webhooks.md) on the service delivers a delete of its branch. The delivery still deploys nothing.
- a checkout fails because the ref doesn't exist.

It's cleared when a later fetch or push finds the branch again. The flag is only as fresh as the family's last fetch: a branch nobody in its family has deployed for weeks may be gone without showing it yet. This works for any Git service, not only branches.

## Checking the repository

Today nothing checks a service's repository when it's created: a wrong URL, missing credentials or a misspelled branch only show up when the first deploy's checkout fails. Creating a service, from New service or as a branch, now checks first, and so does changing a service's `repo_url`, `ref` or `git_secret`.

- **Who checks.** The backend never contacts repository hosts itself. It asks a fresh runner in the pool of the service's tier, the pool its checkouts will run in, to run `git ls-remote` against the URL with the service's Git secret, the same way a checkout signs in.
- **What's checked.** That the repository can be reached and read, and that `ref` is one of its branches or tags. A `ref` that's a full commit SHA can't be checked without fetching, so only the repository is checked for it. The checkout still finds a missing commit.
- **Same messages as a checkout.** A failure is refused with the checkout's own reasons, so the user sees one set of messages: "Repository not found. Check the URL, and add credentials if the repository is private.", "Authentication failed. Check the repository's credentials.", "No branch or tag named `staging` in the repository.", and the rest.
- **SSH host keys.** The check uses the runner's known hosts for the namespace, so a host's key is first trusted at creation, as a first checkout would trust it. A changed key is refused with the checkout's message.
- **Time.** The check waits up to 15 seconds. A repository that takes longer is refused: "The repository host couldn't be reached."
- **No runner.** When no runner in the pool is connected, the service can't deploy either, so creating it is refused: "Repository checks are unavailable right now. Try again shortly." Nothing is created.
- **Older runners.** A runner says in its hello whether it can check repositories (`CAPABILITY_GIT_PROBE`). While runners are connected but none can, the check is skipped and the first checkout reports any problem, so an upgrade can roll out runner by runner.
- **Rate.** At most 20 checks per namespace per minute, so they can't be used to probe hosts in a loop.

The check is advice at a moment in time: a repository can change between creation and the first deploy, and the checkout's own errors still apply.

## Deleting

- A **parent can't be deleted while it has branches**. The message asks for the branches to be deleted first.
- Deleting a **branch** works as for any service.
- A namespace already can't be deleted while it has services, so a family is always deleted branch by branch first.

## Console

- **Service list:** a parent with branches shows a fold control, and its branches are listed indented under it with their Git branch and status. Folded, the parent says how many are hidden. A search or filter that matches a branch shows it under its parent, so a branch never appears at the top level.
- **Parent's page:** a Branches section lists the branches, with a **New branch** button. The dialog asks for the name (after the fixed prefix), the Git branch, the variables prefilled from the parent's, each volume's data and size, and whether to join the parent's network.
- **Branch's page:** shows "Branch of `api`", linked to the parent. The repository and Git secret are read-only.

## Errors

| When | Message |
|---|---|
| Creating a branch of a branch | A branch can't have branches. |
| The parent has no repository | Only services built from a repository can have branches. |
| The name doesn't start with the parent's name and a hyphen | A branch's name starts with `<parent>-`. |
| The Git branch is already deployed in the family | This Git branch is already deployed by `<service>`. |
| The repository can't be read, or `ref` isn't a branch or tag in it | The checkout's message (see [Checking the repository](#checking-the-repository)) |
| The name is taken or too long | The usual service name errors |
| Joining a network when the parent has none | This service isn't in a network, so its branch can't join one. |
| Copy data below what the parent volume stores, plus 16 MB | A copy of `<volume>` needs at least N MB: it stores M MB. |
| Copy data when the volume's runner can't copy right now | The data in `<volume>` can't be copied right now. Try again shortly. |
| Changing `repo_url` or `git_secret` on a branch, or `repo_url` on a parent with branches | A service and its branches build from the same repository. |
| Renaming any service | A service's name can't be changed. |
| Deleting a parent with branches | Delete this service's branches first. |

## Later

- **Detaching** a branch into a normal service.

## Not planned

- **One repository webhook for the family.** Generic webhooks carry no branch, so webhooks stay per service.
- **Creating branches on push.** A push to a new Git branch doesn't create a service. Branches cost money, so each is created by hand.
- **Stopping idle branches.** A branch runs until it's stopped or deleted, like any service.
