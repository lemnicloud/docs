# Frontend

The console is a **client-rendered single-page app** served under `/app` on the console host. It should feel like a professional PaaS dashboard (Vercel, Render, Fly): a sidebar, cards, quiet chrome, and guided flows instead of raw forms.

- **Not server-rendered.** The console build is plain HTML, JS and CSS files. There is no frontend server process. The backend fills four things when it serves a page: the runtime list, sizes block and demo on `/`, and the sample host on `/` and in the console document (see [Landing](#landing)).
- **SPA.** One `index.html` and a client-side router.
- **Not a PWA.** No service worker, no web app manifest, no install prompt, no offline mode. A new deploy takes effect on the next page load.
- The console talks to the backend's PocketBase API directly.

## Stack

| Concern | Choice |
|---|---|
| Build | Vite, `base: "/app/"`, no PWA plugin |
| UI | React + TypeScript |
| Routing | TanStack Router, code-based routes with typed params |
| Server state | TanStack Query on top of the PocketBase SDK |
| Components | shadcn/ui (Radix base, `radix-nova` style), added with the shadcn CLI into `src/components/ui` |
| Styling | Tailwind CSS v4 with shadcn's CSS variable tokens |
| Theme switching | `next-themes`: light, dark or system, chosen in the account menu |
| Toasts | `sonner` |
| Icons | lucide-react |
| Fonts | Geist Sans and Geist Mono, self-hosted via `@fontsource/geist-sans` and `@fontsource/geist-mono` |

### Repository layout

```
frontend/
  components.json                 shadcn CLI config
  src/
    main.tsx                      providers (theme, query, tooltips, toasts) and routes
    components/ui/                shadcn components, as generated (update with the CLI, don't hand-edit)
    components/app-sidebar.tsx    sidebar: namespace switcher, navigation, footer links
    components/site-header.tsx    top bar: sidebar toggle, breadcrumbs, credit balance, account menu
    components/credits.tsx        credit balance, hourly spend and runway
    components/service-controls.tsx  tier group picker, tier slider, cell stepper, runtime picker, env editor
    components/status.tsx         service, cell and deployment status (dot + label)
    components/logo.tsx           the pixel mark (keep in step with landing.html and the favicon)
    components/mark.tsx           square picture, or initials on the brand gradient
    lib/pb.ts                     PocketBase client and record types
    lib/format.ts                 time ago, sizes, repo parsing, .env parsing
    landing.tsx                   public page entry (two React roots around the sizes block)
    pages/                        Screens: namespace overview, services and deployment, pages, storage and volumes, networks, secrets, schedules, activity, members, settings, login and account, landing
    styles/theme.css              tokens below
  landing.html                    public page shell, including the sizes marker and a copy of the mark
  privacy.html, tos.html          static Privacy Policy and Terms of Service, served by the backend at /privacy and /tos
    (src/legal.tsx adds only the stylesheet and theme toggle)
  public/favicon.svg              the same mark, for the browser tab
```

## Layout

- **Sidebar** (shadcn `Sidebar`, collapsible to icons):
  - **Mark** at the very top: the pixel cloud and the word angelbase, linking to `/` (the personal namespace). Collapsed, the cloud alone.
  - **On a phone** the sidebar is a sheet over the page, and it closes as soon as something in it is picked: a link (even to the page already open) or a namespace from the switcher.
  - **Namespace switcher** at the top: a dropdown of the user's namespaces (personal and shared) with "Create namespace", hidden when `GET /api/platform/info` says `namespace_creation` is off for this user. Each namespace shows its picture, or an initial. A personal namespace uses the account picture. A shared namespace uses the picture from its Settings page.
  - **Navigation** for the current namespace: Overview, Services, Pages, Storage, Scheduled jobs, Networks, Secrets, Activity, Members, Settings. A personal namespace leaves Members out. On the profile page the header is a back button to the namespace that was open, or to the personal namespace, and the navigation is Profile. Collapsed, the back button is just its arrow, with a Back tooltip.
  - **Access notice** under the header while the account can't create anything. Before the email is confirmed, it says to check the inbox and can send the email again. After an administrator disables the account, it says access is off. While it shows, the console re-reads the account every 30 seconds, so it goes away once access is on. Refused writes show the backend's message in a toast.
- **Top bar:** sidebar toggle, breadcrumbs (`namespace / service`), and on the right the namespace's **credit balance**, a theme toggle, and the **account menu**. The balance shows on every page of a namespace except the overview, which has its own balance tile, as dollars, rounded to two decimals (a stored `1200000000` shows as $1.20). Stored credits are billionths, so the console divides by 1,000,000,000. Settings uses the same two decimals. Per hour, per day, and per month still show up to six decimals and drop trailing zeros. It turns amber when it would run out within 24 hours at the current rate and red below zero. Its tooltip gives the hourly spend and how long the balance lasts, and it links to Settings. The balance and the rate are re-read every minute. The account menu is an avatar (the profile picture, or two initials) that opens a popover with the name, handle and email, Profile, the personal namespace, and sign out. The theme toggle beside it cycles light, dark and system. Profile opens the account page, where the name and picture can be changed. Email and handle stay as they are.
- **Icon contrast:** in dark mode, runtime icons and service icons (a site's favicon, or an application's runtime icon) are measured against the color behind them once they load, and again when the theme changes (`src/lib/icon-contrast.ts`). Only visible pixels count, weighted by opacity. When most of an icon has too little contrast to read (under 1.6:1), and inverting would make less of it hard to read, it is shown greyscaled and inverted, so a black logo turns white. Multi-colored logos with a few dark parts are left as they are. Light mode shows every icon as uploaded: logos are made for light backgrounds, and a pale one (such as Bun's cream bun) would otherwise turn black. Results are cached per icon and background.
- **Lists:** Services, Storage's Repositories and Volumes, and Activity share one look from `src/components/list.ts`: a bordered frame on the card background, and a muted bar of small column names above the rows, with the bar and the rows padded alike so columns line up. Each list shows the bar only at the width where its row columns appear (Services at `xl`, Volumes at `lg`, Repositories at `sm`); narrower rows stack and label themselves.
- **Width:** console pages use the full width beside the sidebar, with the page padding. Flex panels may shrink to the viewport instead of inheriting the minimum width of wide content. On a narrow screen, long repository names truncate, long domains wrap, and the service tab bar scrolls inside its own row so the document never scrolls sideways. Service content uses 16px side padding on a phone and 24px from the `sm` breakpoint. The landing page keeps its centered column.

## Landing

The public page is `/`, built in this repository (`landing.html`, `src/landing.tsx`, `src/pages/Landing.tsx`) with the same theme as the console. It is for people deploying an app. It talks about git, a public URL, environment variables, private networks, disks, sizes, FreeBSD as the host, and running AI agents through MCP. Unfinished work is listed in [architecture.md](architecture.md#mvp-order). The header has a theme button and a Console link to `/app`. The button shows a sun in light mode and a moon in dark mode, and switches between the two. Deploy your first service, in the hero, and Start building, in the closing card, go to `/app/login#signup`, which opens the sign-in page in sign-up mode. A link under the form switches between signing in and signing up, and keeps `#signup` in the URL in step. The hero has the headline, a short paragraph and two buttons, with a card below them: the illustrative heaven gate and its deployment stages (Push, Check out, Build, Roll out, Live), or the editable demo when one is set. Below the hero come the feature grid, On-demand, AI agents and MCP, Logs & Monitoring, Domains & routes, the deployment flow and Cloudflare Workers, then the server-rendered runtime list and sizes, the FreeBSD section, and the closing card that asks the reader to deploy a first service. The Logs & monitoring section shows a live, made-up dashboard (`src/components/live-monitoring.tsx`) modelled on the console's tab: Overview tiles, Traffic & logs and Resources rows. A few charts scroll a new point every 1.4 seconds and keep the last 30; the log list keeps the last seven lines. Every so often a burst of traffic brings a few 502s: request bars turn ember at the top, error lines appear in the logs, CPU and network out jump, and the mascot panics until it passes. The source chips (Application, HTTP, Build) and the search box filter the example logs, the time-range pills rescale the charts, and hovering the logs pauses them ("paused while you read"). The data comes from a seeded random generator in the browser, so it looks the same on every visit, and nothing is fetched. A dashed "Illustrative" chip replaces the pulsing "Live" chip; it runs only while the section is on screen and the tab is visible. With reduced motion it holds one moment, in the middle of a burst.

When the landing demo is set, the hero card is a code editor with a Bun app and its build script, and a Deploy button, instead of the illustrative heaven gate. See [landing-demo.md](landing-demo.md).

Four parts are server-rendered, all by replacing markers in the HTML. There is no client fetch and no public API for any of them: the runtime list (`<!-- angel-runtimes -->`) and sizes block (`<!-- angel-sizes -->`), the sample host (`<!-- angel-domain -->`), and the demo between `<!-- angel-demo -->` and `<!-- /angel-demo -->`, described in [landing-demo.md](landing-demo.md).

The sizes block: `landing.html` leaves `<!-- angel-sizes -->` between the two React roots. On each `GET /` the backend replaces that marker with HTML from the same tier groups the console lists for a signed-in user. It is one table: a header row with Name, vCPU, Memory, Disk read/write, Network out/in, $/hour and $/month, then one rowgroup per tier group with its display name (or its name) and description, then one row per tier. Groups follow `sort_order`, then name; tiers inside a group follow `sort_order`, then memory. A group appears only when it has an enabled public tier and an enabled runtime for its pool. A month is 30 days. Prices divide stored billionths by 1,000,000,000, keep at least 2 decimals, and drop trailing zeros past that, up to 6. Under the sizes, Volumes says the disks are backed by ZFS and that you pay for the bytes stored; its price is `$X/GB/month` and `$Y/GB/hour` from `storage.disk_per_mb_hour` times 1024 MB, with a line for a different `storage.s3_per_mb_hour`. Unset or 0 says Free. With nothing to show, the block says "No sizes are offered yet." When more than one region has tier groups, a region switch (each region's flag and display name) sits above the sizes; it shows the first region's groups at first, the others' are rendered hidden, and `src/landing.tsx` shows the chosen region's. See [regions.md](regions.md#landing-page).

The sample host: the page shows `my-app.angel` followed by `<!-- angel-domain -->`. The backend replaces that marker with a dot and the services domain of the first enabled region (by `sort_order`, then name). With no region, the name has no suffix. On the landing page the illustrative card holds two markers. `data-host` is `my-app.angel` and `data-dev-host` is `my-app-dev.angel`. The card shows both. Where a marker is left unfilled (the Vite dev server), the card uses `angelbase.ipv64.net`, so the dev host is `my-app-dev.angel.angelbase.ipv64.net`. The hero card is `min-w-0`, and each host wraps inside it. The same marker is in the console document's unused sign-in rack template, as plain text. The response uses `Cache-Control: no-cache`. The Vite dev server does not fill either marker. Only the backend does. When the marker is still in the page, the card's script supplies the stand-in domain. The rest of the page stays the static build.

Class names that appear only in that HTML are repeated in a hidden `template` in `landing.html`, so the stylesheet includes them.

## Routes

URLs carry the namespace (see [namespaces.md](namespaces.md#console-and-cli)). The landing page is the site root, outside this table.

| URL | Screen |
|---|---|
| `/app/` | Redirect to the personal namespace, or to its new-service form, filled in, when this tab holds a landing demo draft (see [landing-demo.md](landing-demo.md)) |
| `/app/login` | Sign in and sign up, in a centered card over the calm heaven sky. Sign up asks for a full name, then email, handle and password, and an optional gift card. `?code=` fills that card in and opens sign-up. The account is created, a verification email is sent, and the user is signed in. The access notice stays until the email is confirmed. The card is applied then |
| `/app/confirm-verification?token=` | Confirms the link in the verification email. It works signed in or signed out. A signed-in account is re-read, so the access notice goes away |
| `/app/account` | Profile. Name and picture can be changed. Email and handle are shown and stay as they are. The picture is also the personal namespace picture. A gift card can be redeemed here, and the credit is added to the personal namespace. A card typed at sign-up is applied when the email is confirmed. The sidebar header is Back, to the namespace that was open or to the personal namespace, and the navigation is Profile |
| `/app/ns/{ns}` | Namespace overview, where the console lands. Tiles for services (running, sleeping, needing attention), pages (serving), storage (stored, volumes, limit) and balance (runway), each opening its screen. A **Needs attention** list appears only when something does: a low or negative balance, unhealthy or unpaid services, pages that aren't serving (disabled ones are intentional and left out), volumes at 90% or more, and failing schedules, each with a link to the fix. Then latest deployments and recent activity, beside estimated monthly cost, compact limits (CPU, memory, volumes, pages, networks and repository & build cache) and the next scheduled runs. An empty namespace shows three ways in instead: deploy a service, publish a static site, create a volume. No greeting and no coloured status dots |
| `/app/ns/{ns}/services` | Services: search and a list of services. A whole row opens its service; the service's address link in the row still opens the site |
| `/app/ns/{ns}/pages` | Pages: name, address, connected volume, status, SPA and updated. A whole row opens its page, and **New page** opens creation |
| `/app/ns/{ns}/pages/new` | Page creation in four steps: Address, Files, Routing and Review, with the address preview and a summary beside it |
| `/app/ns/{ns}/pages/{page}` | Page Overview, Domains and Settings tabs. Overview shows the address, the files volume, a **Publish an update** card with the `aws s3 sync` commands, and the page's custom domains. Settings has the volume picker, SPA routing, root folder, disable and delete. Domains is the same tab services have; see [custom-domains.md](custom-domains.md) |
| `/app/ns/{ns}/storage` | Repository checkouts, build caches and volumes. The Volumes heading has a **Manage credentials** link for owners and admins. `/repositories` and `/volumes` redirect here |
| `/app/ns/{ns}/new` | New service flow |
| `/app/ns/{ns}/new/template` | Creates several connected services from a template. See [service-templates.md](service-templates.md) |
| `/app/ns/{ns}/services/{service}` | Service: Overview, Deployments, Environment, Actions, Shell (when the runtime has one), Logs & Monitoring, Custom Domains and Traffic (web services), Settings tabs |
| `/app/ns/{ns}/cron` | Scheduled jobs, with a run history per job |
| `/app/ns/{ns}/cron/new` | New scheduled job, optionally for a volume passed in `?volume=` |
| `/app/ns/{ns}/cron/{job}` | One scheduled job's runs and details; `/edit` edits it |
| `/app/ns/{ns}/secrets` | Git and S3 credentials; `?kind=s3` opens on S3 keys |
| `/app/ns/{ns}/settings/integrations` | GitHub and Google Drive connections |
| `/app/ns/{ns}/activity` | Namespace API changes, automatic runtime upgrade requests, and scheduled dispatches; 90-day history, filters, and cursor pagination |
| `/app/ns/{ns}/members` | Members and roles for a shared or system namespace. Each row shows the member's name and handle. Owners and admins add existing accounts by exact handle, change the roles they are allowed to manage, and remove members with confirmation. A personal namespace has no Members entry, and this URL explains that members aren't used on personal accounts |
| `/app/consent/{handle}` | OAuth consent for a client and its requested scopes |
| `/app/github/callback`, `/app/github/setup` | The GitHub App install and callback screens |
| `/app/google-drive/callback` | The Google Drive connection callback |
| `/app/ns/{ns}/settings` | Stacked sections with a General and Integrations subnav. **Billing:** the balance in large type, with its fractional part smaller and muted. The balance is two decimals. The spend per hour, per day (24 hours), and per month (30 days) includes the running cells and storage at its size now (volume bytes used plus repository bytes, rounded up to the next MB). Each of the three shows the total, then Cells and Storage on their own. Those amounts drop trailing zeros, so $0.060000 shows as $0.06. A warning shows when the balance is low or below zero. **General:** picture, name, slug and ID (slug and ID are copyable), kind, and when it was created. Owners and admins of a shared namespace can change its picture. A personal namespace shows the account picture. A system namespace shows an initial. **Limits:** CPU, memory, volume space, pages, repository storage and private networks against each limit (a bar per limit, or "No limit"), two per row. The Volumes bar is a light purple for the reserved sizes and a solid purple inside it for the bytes stored. Its label leads with the bytes stored, then the reserved size of the limit, such as "120 MB used · 5.13 GB of 20 GB". Storage is the measured size of the namespace's checkouts against `limit_repo_mb`. **Danger zone**, for owners of a shared namespace: a **Delete namespace** card that lists what's still in the namespace (services, volumes) with links, keeps Delete disabled until those are gone, and asks for the slug to confirm |

## Screens

### Services

A bordered list under six count/filter tiles, refreshed by realtime with a 60-second fallback:

- **All services, Ready, Sleeping, Deploying, Needs attention, Inactive.** Each tile filters the list; Needs attention covers degraded, failed and unpaid services, and Inactive covers stopped and undeployed ones.
- A search box over name, repository and runtime, a type filter (All types, Web services, Private services, Workers), and how many services are shown.
- Columns: Service, Status, Source / runtime, Cells / tier, Region and Latest activity. A whole row opens the service; its address link still opens the site. A service with branches has a toggle, and the branches sit under it as a tree.
- Status is a colored dot plus a label: Ready, Waking, Deploying, Degraded, Failed, Stopped, Not deployed, Below zero. It is derived from the service's cells and its latest deployment. Below zero shows when the namespace balance is below zero, the tier has a price, and the cell count is above zero.
- **New service** and **Use template** buttons. An empty namespace shows them in a call to action too.

### New service flow

A step wizard with the steps **Service**, **Source**, **Traffic** (web services), **Resources** and **Compute**, one open at a time. Each step's header shows its filled-in summary once complete; **Next** checks the open step and moves on, and **Edit** reopens a completed one. The heading is **Create a service**. The line under it says "Deploy a new service to" the namespace. The cost and launch column appears on the last step only.

- **Name.** A DNS label of 3 to 50 characters. In repository mode it follows the repository name until the user edits it; the future URL appears under it for web services, under the chosen region's services domain.
- **Region.** Under the name, a picker of the regions with tier groups on offer (`GET /api/platform/regions`), each with its country's flag and display name; the first is preselected, and a region without the chosen runtime can't be picked. With one region it's a static label. The models, the URL, On-demand availability and the networks offered follow the chosen region. See [regions.md](regions.md).
- **Runtime / Application.** A **Runtime | Application** switch. Runtime shows a grid of cards, one per runtime any tier group offers, in the operator's `sort_order`: the runtime's icon (a neutral one if none was uploaded), its display name, the version a deploy would run (its newest ready build for the group's pool) and its description. The first is preselected. The grid fits as many columns as the section's width allows. Application lists the runtimes marked `application` (for example PostgreSQL) the same way. Picking an application hides **Repository**, shows its command read-only, prefills its default port, and, for a private application, explains that it's reachable only inside its network (with its `<service>.<network>.internal:<port>` name once a network is picked).
- **Source.** A choice between **Repository** and **Code editor**. Repository accepts an `https://` or SSH Git URL, with an HTTPS / SSH switch that rewrites it to the other form, plus branch or tag and working directory. **Credentials** below it picks a Git secret of the matching kind, and its **New** button adds one in place; an SSH URL needs one. A URL with a username or password is refused. Configure's Deployment workflow uses the same repository and credentials fields, so a service's URL, transport and secret can change later. Code editor starts with the selected runtime's real `example_source_filename` and `example_source_code`, with no placeholder code, and copies `example_entrypoint_editor` into the command input when selected. It uses a lazy-loaded CodeMirror editor with filename-based language support, line numbers, folding, bracket matching, search, multiple selections and autocomplete; changing the filename changes the language. Its non-fullscreen height is vertically adjustable from the bottom edge. Its toolbar toggles fullscreen (also F11 while focused), and its status bar shows language, cursor position, and UTF-8 bytes against the 512 KB limit. `Cmd/Ctrl+Enter` deploys from the editor. Navigation and page close warn after the source is edited. The editor option is disabled when the runtime has no template. Both source modes may use an optional build script. `example_build_script` is its placeholder, unless `example_build_script_prefill` is set, in which case choosing that runtime copies the text into the field. Choosing another runtime replaces it. Editor contents are copied into the release when Deploy is clicked. Under the build script, Compiled is shown and checked only when the runtime's `compiled_default` is set. A runtime without it hides the option, and the API refuses `compiled`. The binary path is required while it is checked. A repository leaves the path empty and shows `target_binary_example` as the placeholder. Choosing Code editor copies `target_binary_example_editor` into the path, and choosing Repository clears it. Changing runtime while Code editor is selected copies the new runtime's value. The launch summary lists the path when Compiled is on. The service's Deployment workflow has the same checkbox and shows the path already saved. The overview shows that path when the service is compiled.
- **Entrypoint.** The command, whose placeholder is the selected runtime's `example_entrypoint` (or `./start.sh`), and a **port**. For namespace owners and admins, a runtime service starts with a random primary port from 1025 to 9999 that skips well-known listeners (3000, 3306, 5432, 8080 and the like); everyone else gets 3000, the backend’s default. Public packaged applications start with their runtime’s default port. Namespace owners and admins can change the primary port and configure up to nine stable slots with optional labels under **Additional ports**. Developers use the default listener. Private applications hide traffic controls and keep their internal port. For an application the command is disabled, since it brings its own; only the port is set. Turning off Public HTTP in Traffic makes the service a **worker**, and a panel says which one it is. There is no separate "type" choice.
- **Tier.** First a **Model** picker (one card per tier group in the chosen region: its name and description, from `GET /api/platform/models`), then a **slider over that group's tiers** showing CPU and memory per cell, and under them, when the tier limits them, small muted rows aligned to the right, under the CPU and memory: Disk "50 MB/s read · 20 MB/s write" and Network "100 Mbit/s in · 40 Mbit/s out" (in is what a cell receives, out is what it sends, the same order as read then write; hovering the network row says private networks aren't capped), then a **cell stepper** (−/+). Only models that offer the chosen runtime and have a tier meeting its `min_cpu` and `min_memory_mb` can be picked; the others are disabled with a note saying which. Choosing a runtime the current model doesn't suit switches to the first model that does. Changing the model resets the tier to that model's first tier that meets the runtime's `min_cpu` and `min_memory_mb`. Tiers below that minimum are disabled, and the slider says what the runtime needs.
- **Limits.** With namespace limits, the Tier section says how much CPU and memory the namespace has left for running services, and the volume size hint how much volume space. Deploy stays disabled while the service's tier × cells or the new volume wouldn't fit, and says what's left.
- **Volume** (optional): **None**, **New volume** (name and size; the name follows `<service>-data` until edited), or **Existing volume** (an unattached volume on the chosen group's runner pool). A mount path under `/srv/`, default `data`. When the runtime has `required_mount_path`, that path is filled in and the field is disabled. Attaching a volume later uses the same fixed path. With a volume the service can run zero or one cell. The volume is created or attached before the first deploy; if that fails, the new service is removed. An application starts on **New volume**.
- **Private network.** Pick one of the namespace's networks in the chosen region, or none. A runtime can set `requirements`. The form then asks for a private network that already contains each named runtime, for example MariaDB. The missing requirement is shown in the same warning panel used elsewhere: a warning border, tinted background, and triangle icon. **Ignore requirements** continues this creation anyway. The API still accepts the service. The choice applies only to this form.
- **Environment variables.** Key/value rows with a secret switch, and **Paste .env** to import a whole file. If the runtime has `required_envs`, those rows come first: the name can't be changed or removed, a required secret stays a secret, and its description is shown under the row. A `default` is filled in as the value, and the user can change it before deploy. Choosing another runtime replaces the list with that runtime's variables. One marked `immutable` can be typed in while creating the service. On the service's Environment tab the value is disabled, and the API refuses a later change. The row can be removed once the runtime no longer requires it. The section is optional only when the runtime requires nothing. The same rows appear on the service's Environment tab.

The last step's launch card lists source, branch, URL, network, runtime, region, model, tier, volume and total beside the estimated monthly and hourly cost. Its **Create & deploy** button says what's still missing, one thing at a time. Deploying creates the service, saves its variables, starts the first deploy, and opens the service page, where the deployment is visible as it rolls out.

### Secrets

`/ns/$ns/secrets`, in the sidebar after Networks. One card per secret, with what stays visible: a username, an SSH key's fingerprint and public key, or an S3 access key. Chips filter by kind, and `?kind=s3` opens on S3 keys, which is where the Storage page's **Manage credentials** goes. **New secret** opens a side panel that starts from the kind. Git over SSH can generate a key, then shows its public key to add to a repository. An S3 key's secret is shown once, as `.env` lines. The S3 kind shows the namespace's endpoint in each region with an S3 domain; with several, the `.env` lines leave out `AWS_ENDPOINT_URL` and the endpoints are listed by region. Writers create, replace and delete. Readers only see. See [secrets.md](secrets.md).

### Storage

`/ns/$ns/storage`, in the sidebar after Services. `/repositories` and `/volumes` redirect here. Three sections, each a bordered list: Repositories, Build caches and Volumes. From the `sm` breakpoint the Repositories list has a header (Repository, Source, Last activity from `lg`, Disk used). A whole repository row opens its service; the repository's own link in the row still opens it on its Git host. A volume's row has no buttons: the whole row opens the volume's page, and its attached service still links to the service. On wide screens the list has a header (Volume, Status, Usage, Attached to, Region, S3 access) and S3 access has its own column, Off included, so it reads down the list. On narrow screens it sits under the name and shows only when on. A public volume stands out either way.

`/ns/$ns/storage/$volume` is a volume's page, with **Files**, **Snapshots**, **S3** and **Settings** tabs. The bare address redirects to **Files** (`/files?path=`), the file browser. With S3 off, Files explains that browsing needs S3 and links to the S3 tab. **Snapshots** (`/snapshots`) lists recovery points, schedules, restores and deletion; see [volume-snapshots.md](volume-snapshots.md). **S3** (`/s3`, shown only when the volume's region has an S3 domain, which the volume record carries as `s3_domain`) chooses Off, Private or Public in place and saves with a button that says what it will do. Once S3 is on it shows the endpoint (on the volume's region's S3 domain), bucket, S3 region (`auto`, labelled **S3 region** so it isn't taken for the volume's region), path-style addressing for names that aren't DNS labels, the public link pattern for a public volume, how many S3 keys the namespace has with a link to Secrets (keys are created only there), and AWS CLI shell variables and commands. **Settings** (`/settings`) has size with Resize, attachment with Attach or Detach, and deletion, which returns to Storage. **Manage credentials** goes to **S3 credentials** in Settings, which shows the endpoint and lists access keys. A new key shows its `.env` lines once, in a dialog that a click outside doesn't close. Revoking a key asks first.

**Repositories.** A summary card shows repository disk used, how much of `limit_repo_mb` is left, and the cap as a bar (or "No limit"). Under it, one card per git or editor service, largest first. A card shows the service name (linking to the service), Git or Editor, the repository as a link to its host or the editor file name, the branch or tag on its own, when it was last deployed, and that service's disk as used of the cap, such as 48 MB of 1 GB. With no cap, the card shows only the size. Applications such as PostgreSQL are left out. The size is its git store plus every release tree still kept. A service the runner has not measured yet shows 0 MB.

**Build caches.** One row per service family (a parent and its branches), largest first: the parent service, who uses it, and the disk used, or "Empty". **Clear** empties the family's cache; on a shared cache it says the whole family is cleared. The service's build card shows the same size and Clear. See [build-cache.md](build-cache.md).

**Volumes.** One card per volume: name, used space of its size, status (Preparing, Ready, Failed, Deleting) and the service it's attached to, at which path. Volumes show their region. **Create volume** asks for a name, a region, a size (MB or GB) and, when the region's tier groups are on more than one runner pool, a tier group (the volume goes on its pool; groups on the same pool are interchangeable here). Each card can **Resize** (grow only), **Attach** (a service on the volume's runner pool, and a path under `/srv/`) or **Detach** (asks first; the service restarts and the data stays on the volume), and **Delete** (disabled while attached; asks for the volume's name).

On a service's **Settings** tab, a **Volumes** card lists its attached volumes with their paths and usage, detaches them after confirmation, and attaches an unattached volume on the same runner pool. With a volume, the Scale card limits the cell stepper to zero or one; zero stops the cell without deleting the volume.

### Networks

`/ns/$ns/networks`, in the sidebar between Services and Activity. The cards use the same grid as the service cards. One card per network: name, region, IP range, and its services with their private names (`<service>.<network>.internal`). **Create network** opens a dialog with the name, a region (only services there can join), and an IP range prefilled with a `/16` that doesn't overlap the namespace's other networks. The console checks the range with the backend's rules as you type. Create stays disabled once the namespace is at its private-network limit, and the page says how many it can have. Delete is disabled while a network has services. See [networks.md](networks.md).

### Service page

- **Header:** name, status, Git repository or editor filename, and type; **Visit** (web) and **Deploy**. Git services also get a split-button menu for another branch, tag or commit.
- **Overview tab:** a **Details** card, tier, the cells table, and the latest deployment. The source card's **Runtime** field shows the runtime the current release runs, with its version; a saved change that isn't deployed yet follows it ("Bun 1.4.5 → Node.js 24.22.3 on next deploy") with a **Deploy** link. Editor-backed services also show their filename and the same CodeMirror source editor here, with separate **Save** and **Save & deploy** actions; saving alone does not change the running release. `Cmd/Ctrl+S` saves and `Cmd/Ctrl+Enter` saves and deploys. Unsaved source is kept as a local browser draft and offered for restoration after a reload. **Compare with deployed release** opens a read-only inline diff against the active release snapshot.
- **Logs & monitoring body:** the frame has no side padding. It runs to the edges and fills the rest of the page. The header and the tab bar keep the page padding.
- **Logs & monitoring:** the service's Grafana dashboard in a frame, in the console's theme (light or dark). Shown when `GET /api/platform/info` returns a `monitoring_url`. It loads only while the tab is open, and loads again when the theme changes. See [monitoring.md](monitoring.md).
- **Tab links:** each tab has its own URL. Overview is `/ns/$ns/services/$service`. The others add `/monitoring`, `/deployments`, `/environment`, `/actions`, `/shell`, `/domains`, `/traffic` or `/settings`. Only the open tab is the current link. An unknown tab, or one the service doesn't offer, returns to the overview URL.
- **Tab bar:** the selected tab is a flat mark in the bar, with no shadow. On a narrow screen the row scrolls horizontally inside the service header; it does not set the page's minimum width or move the whole console off screen. The window keeps a vertical scrollbar on a short tab too, so opening a longer one does not shift the page sideways. A dialog or popover does not add a second gap for that bar.
- **Deployments tab:** every deploy and env change, newest first; the latest shows its timeline.
- **Environment tab:** the env editor with **Save and roll**, plus the variables the platform sets.
- **Shell tab:** a dark terminal for namespace writers, shown when the runtime's `shell` is set. It fills the space under the page header. It connects only while the tab is open, and leaving the tab closes it. A service has one session, on a cell of its current release (prefer running, then starting, with the lowest slot in either state), and the session ends after 10 minutes with no typing. When it ends, the terminal says so and can be opened again. It is a shell in the service's working directory, with the service's variables in the environment.
- **Settings tab:** **Build and run** for Git and editor services (source identity, optional build script with the runtime's dynamic placeholder, and entrypoint; saving doesn't deploy). Applications don't get it because they bring their own command. The **Deployment workflow** card's ⋯ menu has **Reset repository** for a repository and **Change runtime…** for every service on a runtime. **Change runtime** shows the runtime cards from the creation page: a grid of the runtimes the service can move to (enabled, not applications, in the service's region and its tier's group), each with its icon, name and the version a deploy would run. The current one and the ones the tier is too small for, or that lack On-demand for an On-demand service, are disabled, and those reasons are listed under the grid; the chosen one follows in the full card. The start command and the build command (a text area) start at the service's own, with the new runtime's example as the placeholder; Compiled and its path appear only when the new runtime publishes a binary, and a runtime that doesn't turns Compiled off with a note. A line says the build cache keeps the old runtime's files, with a **Clear cache** link to the **Build caches** section on Storage. The dialog's title carries its docs link. **Change and deploy** (the default) saves and deploys; **Change only** saves. A refused deploy leaves the change saved and says why. Then **Scale**, **Volumes**, **Private network**, and the **Delete** danger zone. Routes and Public traffic live in the dedicated Traffic tab. The Public traffic card is only on a web service. It loads the service-scoped traffic catalog, including loading, error/retry, and empty states. One card per config that is not hidden, in a grid (one column on a phone, two on a tablet, three on a wide screen). A card has a checkbox, the name, the description, and the config's Lucide icon when it names a real one. An enabled card has a primary border. Ticking a card turns that handler on or off immediately. Hidden configs stay off this card. New service creation does not show the switches.

## Data and auth

- Auth uses the PocketBase SDK's auth store. The shell route sends users without a valid token to `/app/login`.
- The current namespace comes from the URL (`$ns`), so links and browser history always say where you are.
- Record-backed screens refresh through PocketBase realtime subscriptions, with a 60-second poll as a fallback. See [realtime.md](realtime.md). Live deploy progress and the shell still stream over their own connections.
- Mutations go through TanStack Query; results and errors are reported with toasts.
- The browser never reaches VictoriaLogs or VictoriaMetrics. Metrics and logs are in the Logs & monitoring frame.
- The console host sends a strict CSP: `default-src 'self'; connect-src 'self'; img-src 'self' data:; style-src 'self'; font-src 'self'; frame-ancestors 'none'`. Self-hosted fonts and same-origin API calls keep this possible.

## Voice

The console speaks about services, not machines. User-facing text never mentions the operating system, jails, ZFS, IP addresses, runner names or other infrastructure; operators see those in PocketBase at `/_/` and in the logs. The landing page is the exception: it names FreeBSD. The console still does not. Copy is short and direct, in the tone of a professional product, not a tutorial: no numbered steps, no explaining what the platform does internally. Errors say what went wrong and what to do about it.

## Design system

**shadcn/ui's regular look, with square corners.** No thick borders, offset shadows or other decoration: the default neutral palette, thin borders, subtle hover states.

- **Square corners:** `--radius: 0` and every `--radius-*` token set to `0px` in `@theme`, so every box is square with shadcn's own borders and rings. Buttons, pictures and icon tiles have a 4px square cut from each corner: the `Button` component, a link styled as a button (`pixel-corners`, on the landing page), a joined pair of buttons such as the split Deploy button or the cell stepper (`pixel-join`, cut once on the outside), namespace and account pictures (`Mark`), service icons, the icon tiles in list rows and empty states, and the landing page's feature icon tiles. A 20px picture (the namespace switcher's list) cuts 2px instead (`pixel-corners-sm`). The shell terminal's frame keeps the cut too. The rule is in `theme.css`, so the console and the landing page share it. A bordered button keeps its own background and makes its CSS border transparent; an `::after` layer clipped to a 1px ring (`--pixel-ring`) draws the edge along the cut, in `--pixel-stroke`. The layer sits at `inset: -1px`, over the transparent border: at `inset: 0` it would fill the padding box, and the box's own background would show as a second line outside the stroke (plain on the dark shell frame). Keyboard focus on a button is an inset 2px outline in the ring color, so the clip doesn't cut it off.
- **Colors:** shadcn's neutral palette. **Purple** is the primary color (primary buttons, the selected sidebar item, checked controls, the slider). **Turquoise** is the focus ring and the halo on the mark. Namespace initials, avatars and empty-state tiles use a purple-to-turquoise gradient (`.brand-gradient`). Success (green), warning (amber) and destructive (red) are for status.
- **Status is never color alone:** every status shows a dot and a label.
- **Fonts:** Geist Sans for body text and headings. Geist Mono for names, IDs, hosts, commits, commands, and the shell.
- **Dark mode:** class-based (`.dark` on `<html>`), driven by `next-themes`; the default follows the system.
- **Motion:** in the console, only state changes (the deploying pulse, spinners). The landing and sign-in pages also have entrance motion: content rises in on load (`.rise`, staggered with `.rise-1` to `.rise-5`), landing sections rise as they scroll into view (`data-reveal`, set from script only for boxes that start off screen), the hero sky moves (see [Landing](#landing)), and the preview's status dots breathe. The pixel scene moves in whole pixels with stepped timing (see [Pixel art](mascot.md#pixel-art)). None of it runs when `prefers-reduced-motion` is set.

Tokens live in `src/styles/theme.css` with shadcn's variable names, so components added with the CLI pick them up unchanged.

### Mark

The product mark is a puffy pixel cloud with a halo, on a 20 by 13 grid. It is drawn with `shape-rendering: crispEdges`, so the squares stay sharp at any size. The halo uses `--brand-turquoise`. The outline is `#7a62d6`, the cloud is `#c4b5ff`, the highlight is `#efeaff`, the eyes and mouth are `#3b2a6b`, and the cheeks are `#f27fae`.

The word `angelbase` sits beside it, in Geist Sans semibold, on the landing page and the sign-in page. The favicon is the same cloud and halo in a 16 by 16 tile, with the eyes only. A favicon cannot see the theme, so its halo is the fixed color `#3fd0b9`.

Three copies have to match: `src/components/logo.tsx` (its `MARK` map, which `Logo` draws from), the inline SVG in `landing.html`, and `public/favicon.svg`.

### Mascot

The mascot is Basu-chan, the girl in [mascot.md](mascot.md), not the mark's cloud: `MARK` is only the logo. On the landing page she also appears as WebP art peeking over the demo window, and as a full-body illustration in the closing beam; those assets, palettes, and drawing rules are in that sheet. Around the rest of the page she is pixel art drawn by a script, `dev/mascot/draw.ts`, which builds her from shapes (ellipses, polygons and curves), part by part, back to front, each part with a one-pixel dark outline, then hand-placed details (eyes, mouth, bow). `bun dev/mascot/draw.ts` writes `src/components/mascot-art.ts`; `--preview DIR` also writes an image of every pose and frame. Change her in the script, never in the generated file.

A pose is her eyes, her mouth, where her arms are, and props. Its animations are channels of two frames, and the generated file keeps the pixels every frame shares once, then only the pixels each frame changes, each under a class that `theme.css` swaps: `px-blink-*` (her eyes shut for a moment every few seconds), `px-toggle-*` (a steady swap) and `px-flap-*` (her wings). Props that move on their own carry their own class: rain (`pixel-drip`), Zs (`pixel-zz`), a sparkle (`pixel-twinkle`). With `prefers-reduced-motion` every pose holds its first frame.

| Pose | What she does |
| --- | --- |
| `plain` | Sits on her cloud and blinks. |
| `wave` | Waves her daemon-side hand over the bat wing. |
| `branch` | Holds up a git branch like a wand; a sparkle twinkles by it. |
| `hardhat` | A hard hat on, her halo floating over it and her horn through it; swings a hammer. |
| `rain` | Arms up and happy; her cloud rains drops. |
| `lock` | Winks with a finger to her lips, by a padlock: a secret. |
| `scale` | Two small copies of her stand on her cloud and wave. |
| `drive` | Hugs a drive in her lap. |
| `network` | A tin-can phone at her ear, its string over to a little house. |
| `sleep` | Asleep, Zs rising, while a gear turns beside her. |
| `database` | A present with a database on it; its lid pops open. |
| `trident` | Holds Beastie's trident, with a cat smile. |
| `angel` | Arms up and happy, wings flapping. |

`src/components/pixel-scene.tsx` draws her. `PixelMascot` draws a pose; `hop` makes her jump while her `group` ancestor is hovered, or while an ancestor marked `hop-on-link` holds a hovered link, and `shake` shakes her head once. `poseHeight` gives a pose's height in her pixels, so pages size her in whole multiples and she stays crisp. Props make poses different sizes, so `poseAnchor` gives where to put a pose for her cloud's bottom middle to land on a spot: her body stays still when the pose changes. For small spots there is her head alone, 16 by 13 and drawn by hand (`PixelMiniMascot`; `panic` squeezes her eyes shut, with a wail and a sweat drop), and her standing, 16 by 21, which is the smith in a hard hat at the hero's forge (`SmithPixels`).

Where she appears:

- **Hero:** on a wide screen she peeks over the top-right of the demo window (`DemoPerch`, the WebP art in `src/assets/hero/{peek,duck,pop}.webp` with its `@2x` copies; `dev/hero/export.py` prints the pose sizes and offsets). She watches the code; while the visitor types she ducks to read along; with the pointer or focus on Deploy she pops up with a wink and a peace sign; left alone for 30 seconds she ducks down, and comes back when they do. Poses swap instantly. Without the demo, she is the smith at the heaven gate's forge (`SmithPixels`).
- **Features:** each card shows the pose for its feature in the top right (environment variables `lock`, scale `scale`, volumes `drive`, private networks `network`, workers `sleep`, ready-made apps `database`), and she hops while the card is hovered.
- **Logs & Monitoring:** her head sits by the HTTP requests chart, and panics while a burst of 502s lasts.
- **Deployment flow:** she moves across the three step cards while they move up the screen, from where they first show (85% down the screen, or wherever they sit at the top of the page) to 20% down, with at least 80px of scrolling per card, so on a short or tall screen she always starts on Check out and every step plays while the cards are in view: `branch` over Check out, `hardhat` over Build, `rain` over Roll out. The card under her gets a border. On a narrow screen the cards stack and each shows its pose in its corner.
- **FreeBSD section:** each service tile is a house (`PeekingHouse`). The highlighted tile moves from one service to the next, and her head pops up over that tile's roof and ducks behind the others, in step with it. The database's volume card shows her hugging a drive.
- **Volumes slider:** beside the drive filling up, she keeps it secret (`lock`), next to its Encrypted label.
- **Down the side:** she rides the depth gauge (`Companion`): `wave` in heaven, `trident` in the underworld, `angel` in the closing card.
- **Closing call to action:** she rises up the beam as the full-body illustration in `src/assets/hero/ascend.webp` (`AscendBeam`). The rail and corner companion still use the pixel `angel` pose once the closing card is reached.
- **Section labels:** a small pixel cloud before each (`PixelPuff`).

## Serving

- `bun run build` writes `dist/`, including `index.html` (the console) and `landing.html` (the public page).
- **v0:** the backend serves both: `angelcloud-backend serve --consoleDir <dist>` registers `/app/*` (built files as static, SPA fallback and `index.html` filled per request) and serves `landing.html` at `/`, filling the sizes block and the sample host on each request, next to `/api/*` and `/_/*`, on port 3000. `/` and the console document are sent with `Cache-Control: no-cache`. A build without `landing.html` still redirects `/` to `/app/`.
- **Later, on the console host:** a release copies `dist/` to each console host and a static route serves it, separately from the service edge. `/` and `index.html` stay backend responses so the sizes block and the sample host stay current. Hashed files under `/app/assets/` get `Cache-Control: public, max-age=31536000, immutable`, plus the CSP header above. `/api/*` and `/_/*` go to the backend, so API calls stay same-origin and need no CORS.


## Namespace activity

The Activity page reads `GET /api/namespaces/{id}/activity` rather than querying
deployments. It shows actor, action, captured resource name, time, API/dispatch
outcome, and safe details. Filters cover action, source, result, resource type and
actor ID. Load more uses a namespace/filter-bound cursor; refreshes preserve the
loaded history and deduplicate by event ID. Deleted resources remain visible as
plain labels. Accepted events describe requested work, not execution completion.
Service-level deployment history is unchanged. See [Namespace activity](namespace-activity.md).

### Service Traffic tab

Public web services have a dedicated **Traffic** tab, with **Ports**, **Routes**, and **Public traffic** (including supported service HTTP profiles). Routes and Public traffic have moved out of Settings. Private applications and workers have no Traffic tab; direct navigation to it returns to Overview. Saving port changes requires a redeploy and shows a pending hint when saved port numbers differ from the current release. Routes can select this service’s primary or additional slots and other web services’ primary slots only, within the same namespace. Existing routes default to primary. Route changes notify the edge reconciler immediately. During service creation, namespace owners and admins can customize the default listener and use the Additional ports and Routes editors. It offers own primary/additional slots and other web services’ primary ports, exact/prefix matching, and optional path stripping. Draft routes are validated and saved before resources and the first deployment; a route setup failure removes the new service so it can be retried. The frontend treats null and omitted port lists on historical services/releases as empty lists.


### Creation Traffic step

Public service creation follows Service → Source (Startup for applications) → Traffic → Resources → Compute. Private applications and packaged workers skip Traffic. The source step contains only source/build settings and the start command. Traffic contains the primary listener, a default-destination panel showing the service address and primary port, and the collapsed Additional ports/routes editor. Runtime services can switch Public HTTP off to create a worker; the listener value is retained so switching back restores it. Traffic has its own validation and collapsed summary, and Resources/Compute navigation shifts with its visibility. Route destination controls are shared between creation and the Traffic tab: another service locks the port selector to primary, greys it out, and shows a lock icon plus “Only the primary port can be reached on another service.” Own-service ports remain editable.


### Compact traffic editor

The default route pairs the public address and primary listener in one panel. Additional ports use numbered compact rows with a name, port, and stable environment key. Creation path rules connect a path match to a service/port destination, with prefix/exact controls and a live stripped-path hint in the footer. Layout follows the editor container width. New route choices offer only this service’s additional ports, while other public services offer their primary port only. Own primary remains the fallback route and is excluded from both creation and Traffic-tab selectors; pre-existing primary routes remain readable. No own additional ports means the service is absent from new route targets. Both service pickers share a namespace-scoped loader that excludes private services and runtimes marked private.


The service Traffic tab now uses the same `RouteRuleCard` as creation for saved path rules and the add-rule form. Cards are numbered in match order, with path → service → port sections, exact/prefix and strip-path summaries, and the resulting path preview. Saved rules are read-only with the existing remove action; the add form shares creation’s controls. A solid `bg-primary/5` default-route panel shows the public address and primary destination above the cards. Route loading, empty, and error states are explicit. Existing route links retain exact-vs-prefix trailing-slash behavior.


Public Traffic lists operator-defined typed profiles from
`GET /api/services/{id}/traffic-configs`, using service-scoped query caching.
Native CrowdSec IP protection and AppSec profiles retain names, descriptions,
icons, hidden/default behavior, and immediate snapshot application without
redeploy. Viewers cannot toggle. Unavailable selected profiles can be removed;
unavailable unselected profiles cannot be enabled. Choosing another profile of
the same capability replaces the prior choice, including a hidden selection.
The frontend never interprets raw edge/inspection options or handles credentials.
See [Service public traffic](service-traffic.md).
