# Frontend

The console is a **client-rendered single-page app** served under `/app` on the console host. It should feel like a professional PaaS dashboard (Vercel, Render, Fly): a sidebar, cards, quiet chrome, and guided flows instead of raw forms.

- **Not server-rendered.** The console build is plain HTML, JS and CSS files. There is no frontend server process. The backend fills two things when it serves a page: the sizes block on `/`, and the sample host on `/` and in the console document (see [Landing](#landing)).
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
    pages/                        Login, Account, Overview, NewService, Service, Namespace (activity, members, settings), Landing
    styles/theme.css              tokens below
  landing.html                    public page shell, including the sizes marker and a copy of the mark
  public/favicon.svg              the same mark, for the browser tab
```

## Layout

- **Sidebar** (shadcn `Sidebar`, collapsible to icons):
  - **Namespace switcher** at the top: a dropdown of the user's namespaces (personal and shared) with "Create namespace", hidden when `GET /api/platform/info` says `namespace_creation` is off for this user. Each namespace shows its picture, or an initial. A personal namespace uses the account picture. A shared namespace uses the picture from its Settings page.
  - **Navigation** for the current namespace: Services, Storage, Networks, Activity, Members, Settings. A personal namespace leaves Members out. On the profile page the header is a back button to the namespace that was open, or to the personal namespace, and the navigation is Profile.
  - **Approval notice** under the header while the user's account isn't approved: they can look around, and creating or deploying waits for an administrator. While it shows, the console re-reads the account every 30 seconds, so it goes away on its own once an operator approves them. Refused writes show the backend's message in a toast.
- **Top bar:** sidebar toggle, breadcrumbs (`namespace / service`), and on the right the namespace's **credit balance** and the **account menu**. The balance shows on every page of a namespace as dollars, rounded to two decimals (a stored `1200000000` shows as $1.20). Stored credits are billionths, so the console divides by 1,000,000,000. Settings uses the same two decimals. Per hour, per day, and per month still show up to six decimals and drop trailing zeros. It turns amber when it would run out within 24 hours at the current rate and red below zero. Its tooltip gives the hourly spend and how long the balance lasts, and it links to Settings. The balance and the rate are re-read every minute. The account menu is an avatar (the profile picture, or two initials) that opens a popover with the name, handle and email, Profile, the personal namespace, a theme submenu (light, dark, system) that opens beside it, and sign out. Profile opens the account page, where the name and picture can be changed. Email and handle stay as they are.
- **Width:** console pages use the full width beside the sidebar, with the page padding. Flex panels may shrink to the viewport instead of inheriting the minimum width of wide content. On a narrow screen, long repository names truncate, long domains wrap, and the service tab bar scrolls inside its own row so the document never scrolls sideways. Service content uses 16px side padding on a phone and 24px from the `sm` breakpoint. The landing page keeps its centered column.

## Landing

The public page is `/`, built in this repository (`landing.html`, `src/landing.tsx`, `src/pages/Landing.tsx`) with the same theme as the console. It is for people deploying an app. It talks about git, a public URL, environment variables, private networks, disks, sizes, and FreeBSD as the host. Unfinished work is listed in [architecture.md](architecture.md#mvp-order). The header link Console goes to `/app`. Get started, in the header, the hero and the closing card, goes to `/app/login#signup`, which opens the sign-in page in sign-up mode. A link under the form switches between signing in and signing up, and keeps `#signup` in the URL in step. The hero shows a static preview of a namespace's services next to the headline. How a deploy works is three short cards: Check out, Build, and Roll out. Check out is a git repo at the branch or tag you name. Then come the features, the FreeBSD section, the sizes, and a closing card that asks the reader to deploy a first service.

Two parts are server-rendered, both by replacing markers in the HTML. There is no client fetch and no public API for either.

The sizes block: `landing.html` leaves `<!-- angel-sizes -->` between the two React roots. On each `GET /` the backend replaces that marker with HTML from the same tier groups the console lists for a signed-in user. Each group is its own heading (its display name, or its name) and, when it has one, its description, then a grid with one card per tier: its name, then CPU and memory side by side at the same size, then its price (the monthly price in large type, "$3.60/month", with the hourly price small and muted beside it, "$0.005/hour", or "Free" when the tier's `credits_per_hour` is 0), then, when the tier sets them, its disk and network limits as muted label and value rows of the same weight under a rule (Disk "Up to 50 MB/s read · 20 MB/s write", Network "Up to 40 Mbit/s out · 100 Mbit/s in"). Groups follow `sort_order`, then name. Tiers inside a group follow `sort_order`, then memory. A group appears only when it has an enabled public tier and an enabled runtime for its pool. A month is 30 days. Prices divide stored billionths by 1,000,000,000, keep at least 2 decimals, and drop trailing zeros past that, up to 6. Under the sizes, Volumes says the disks are backed by ZFS and that you pay for the bytes stored. Its price is one GB: the monthly price in large type and the hourly price small and muted beside it, from `storage.disk_per_mb_hour` times 1024 MB, for an hour and for 30 days. Unset or 0 says Free. A different `storage.s3_per_mb_hour` adds a line with its monthly price. With nothing to show, the block says "No sizes are offered yet."

The sample host: the page shows `my-app.angel` followed by `<!-- angel-domain -->`. The backend replaces that marker with a dot and the global `platform_config` value `services.domain`. An unset domain leaves the name with no suffix. On the landing page that host is a link to `https://` plus the same name, both under the headline and in the service preview. The hero columns are `min-w-0`, and the headline host uses `wrap-anywhere`, so a long domain wraps inside the screen. The same marker is in the console document, inside the sign-in page's service list, as plain text. The response uses `Cache-Control: no-cache`. The Vite dev server does not fill either marker. Only the backend does. The rest of the page stays the static build.

Class names that appear only in that HTML are repeated in a hidden `template` in `landing.html`, so the stylesheet includes them.

## Routes

URLs carry the namespace (see [namespaces.md](namespaces.md#console-and-cli)). The landing page is the site root, outside this table.

| URL | Screen |
|---|---|
| `/app/` | Redirect to the personal namespace |
| `/app/login` | Sign in and sign up, with a brand panel. Sign up asks for a full name, then email, handle and password. A new account starts unverified. See the verification notice below |
| `/app/account` | Profile. Name and picture can be changed. Email and handle are shown and stay as they are. The picture is also the personal namespace picture. The sidebar header is Back, to the namespace that was open or to the personal namespace, and the navigation is Profile |
| `/app/ns/{ns}` | Services overview: search and service cards |
| `/app/ns/{ns}/storage` | Repository checkouts and volumes. The Volumes heading has a **Manage credentials** link for owners and admins. `/repositories` and `/volumes` redirect here |
| `/app/ns/{ns}/new` | New service flow |
| `/app/ns/{ns}/services/{service}` | Service: Overview, Deployments, Environment, Settings tabs |
| `/app/ns/{ns}/activity` | Every deploy and env change in the namespace |
| `/app/ns/{ns}/members` | Members and roles for a shared or system namespace. Each row shows the member's name and handle. Owners and admins add existing accounts by exact handle, change the roles they are allowed to manage, and remove members with confirmation. A personal namespace has no Members page, and this URL returns to the namespace overview |
| `/app/ns/{ns}/settings` | Sections with the heading on the left and a card on the right (stacked on narrow screens). **Billing:** the balance in large type, with its fractional part smaller and muted. The balance is two decimals. The spend per hour, per day (24 hours), and per month (30 days) includes the running cells and storage at its size now (volume bytes used plus repository bytes, rounded up to the next MB). Each of the three shows the total, then Cells and Storage on their own. Those amounts drop trailing zeros, so $0.060000 shows as $0.06. A warning shows when the balance is low or below zero. **General:** picture, name, slug and ID (slug and ID are copyable), kind, and when it was created. Owners and admins of a shared namespace can change its picture. A personal namespace shows the account picture and links to Profile. A system namespace shows an initial. **Limits:** CPU, memory, volume space, repository storage and private networks against each limit (a bar per limit, or "No limit"), two per row. The Volumes bar is a light purple for the reserved sizes and a solid purple inside it for the bytes stored. Its label leads with the bytes stored, then the reserved size of the limit, such as "120 MB used · 5.13 GB of 20 GB". Storage is the measured size of the namespace's checkouts against `limit_repo_mb`. **Danger zone**, for owners of a shared namespace: a **Delete namespace** card that lists what's still in the namespace (services, volumes) with links, keeps Delete disabled until those are gone, and asks for the slug to confirm |

## Screens

### Services overview

A grid of cards, one per service, refreshed every few seconds:

- Name, an icon for web or worker, and the public URL (web) or "Worker · no public URL".
- Status as a colored dot plus a label: Ready, Deploying, Degraded, Failed, Stopped, Not deployed, Below zero. It's derived from the service's cells and its latest deployment. Below zero shows when the namespace balance is below zero, the tier has a price, and the cell count is above zero. The cell count itself is unchanged.
- The latest deployment (short source identifier, Git ref or editor filename, time ago), the source, and `running/total cells` with the tier.
- A search box and a **New service** button. An empty namespace shows a call to action instead.

### New service flow

One page of titled sections on the left (no numbered steps, no checklist) and a sticky summary on the right showing what will be created. The heading is New service. The line under it says "Deploy a new service to" the namespace.

- **Name.** A DNS label of 3 to 37 characters. In repository mode it follows the repository name until the user edits it; the future URL appears under it for web services.
- **Runtime / Application.** A **Runtime | Application** switch. Runtime shows a grid of cards, one per runtime any tier group offers, in the operator's `sort_order`: the runtime's icon (a neutral one if none was uploaded), its display name and description. The first is preselected. The grid fits as many columns as the section's width allows. Application lists the runtimes marked `application` (for example PostgreSQL) the same way. Picking an application hides **Repository**, shows its command read-only, prefills its default port, and, for a private application, explains that it's reachable only inside its network (with its `<service>.<network>.internal:<port>` name once a network is picked).
- **Source.** A choice between **Repository** and **Code editor**. Repository accepts an `https://` Git URL, branch or tag, and working directory; a private URL may embed an access token, which the console never displays. Code editor starts with the selected runtime's real `example_source_filename` and `example_source_code`, with no placeholder code, and copies `example_entrypoint_editor` into the command input when selected. It uses a lazy-loaded CodeMirror editor with filename-based language support, line numbers, folding, bracket matching, search, multiple selections and autocomplete; changing the filename changes the language. Its non-fullscreen height is vertically adjustable from the bottom edge. Its toolbar toggles fullscreen (also F11 while focused), and its status bar shows language, cursor position, and UTF-8 bytes against the 512 KB limit. `Cmd/Ctrl+Enter` deploys from the editor. Navigation and page close warn after the source is edited. The editor option is disabled when the runtime has no template. Both source modes may use an optional build script whose placeholder comes from the runtime's `example_build_script`; editor contents are copied into the release when Deploy is clicked.
- **Entrypoint.** The command, whose placeholder is the selected runtime's `example_entrypoint` (or `./start.sh`), and a **port**. A runtime service starts with a random port from 1025 to 9999, skipping well-known service ports such as 3306 and 5432. An application starts with its own port, because that is the port it listens on. For an application the command is disabled, since it brings its own; only the port is set. Leaving the port empty makes the service a **worker**, and a panel says which one it is. There is no separate "type" choice.
- **Tier.** First a **Model** picker (one card per tier group: its name and description, from `GET /api/platform/models`), then a **slider over that group's tiers** showing CPU and memory per cell, and under them, when the tier limits them, small muted rows aligned to the right, under the CPU and memory: Disk "50 MB/s read · 20 MB/s write" and Network "100 Mbit/s in · 40 Mbit/s out" (in is what a cell receives, out is what it sends, the same order as read then write; hovering the network row says private networks aren't capped), then a **cell stepper** (−/+). Only models that offer the chosen runtime and have a tier meeting its `min_cpu` and `min_memory_mb` can be picked; the others are disabled with a note saying which. Choosing a runtime the current model doesn't suit switches to the first model that does. Changing the model resets the tier to that model's first tier that meets the runtime's `min_cpu` and `min_memory_mb`. Tiers below that minimum are disabled, and the slider says what the runtime needs.
- **Limits.** With namespace limits, the Tier section says how much CPU and memory the namespace has left for running services, and the volume size hint how much volume space. Deploy stays disabled while the service's tier × cells or the new volume wouldn't fit, and says what's left.
- **Volume** (optional): **None**, **New volume** (name and size; the name follows `<service>-data` until edited), or **Existing volume** (an unattached volume on the chosen group's runner pool). A mount path under `/srv/`, default `data`. When the application has `required_mount_path`, that path is filled in and the field is disabled. Attaching a volume later uses the same fixed path. With a volume the service can run zero or one cell. The volume is created or attached before the first deploy; if that fails, the new service is removed. An application starts on **New volume**.
- **Environment variables.** Key/value rows with a secret switch, and **Paste .env** to import a whole file. If the runtime has `required_envs`, those rows come first: the name can't be changed or removed, a required secret stays a secret, and its description is shown under the row. A `default` is filled in as the value, and the user can change it before deploy. Choosing another runtime replaces the list with that runtime's variables. One marked `immutable` can be typed in while creating the service. On the service's Environment tab the value is disabled, and the API refuses a later change. The row can be removed once the runtime no longer requires it. The section is optional only when the runtime requires nothing. The same rows appear on the service's Environment tab.

The summary lists source, branch, URL, tier group, tier and the total (cells × tier). Under the Deploy button it says what's still missing, one thing at a time.

**Deploy** creates the service, saves its variables, starts the first deploy, and opens the service page, where the deployment is visible as it rolls out.

### Storage

`/ns/$ns/storage`, in the sidebar after Services. `/repositories` and `/volumes` redirect here. Two sections, each with the same card grid as the service cards. A volume's actions menu has **S3 access**: Off, Private or Public, saved from a dialog. A row shows its S3 state only when it's on, and a public volume stands out. **Manage credentials** goes to **S3 credentials** in Settings, which shows the endpoint and lists access keys. A new key shows its `.env` lines once, in a dialog that a click outside doesn't close. Revoking a key asks first.

**Repositories.** A summary card shows repository disk used, how much of `limit_repo_mb` is left, and the cap as a bar (or "No limit"). Under it, one card per git or editor service, largest first. A card shows the service name (linking to the service), Git or Editor, the repository as a link to its host or the editor file name, the branch or tag on its own, when it was last deployed, and that service's disk as used of the cap, such as 48 MB of 1 GB. With no cap, the card shows only the size. Applications such as PostgreSQL are left out. The size is its git store plus every release tree still kept. A service the runner has not measured yet shows 0 MB.

**Volumes.** One card per volume: name, used space of its size, status (Preparing, Ready, Failed, Deleting) and the service it's attached to, at which path. **Create volume** asks for a name, a size (MB or GB) and, when the tier groups are on more than one runner pool, a tier group (the volume goes on its pool; groups on the same pool are interchangeable here). Each card can **Resize** (grow only), **Attach** (a service on the volume's runner pool, and a path under `/srv/`) or **Detach** (asks first; the service restarts and the data stays on the volume), and **Delete** (disabled while attached; asks for the volume's name).

On a service's **Settings** tab, a **Volumes** card lists its attached volumes with their paths and usage, detaches them after confirmation, and attaches an unattached volume on the same runner pool. With a volume, the Scale card limits the cell stepper to zero or one; zero stops the cell without deleting the volume.

### Networks

`/ns/$ns/networks`, in the sidebar between Services and Activity. The cards use the same grid as the service cards. One card per network: name, IP range, and its services with their private names (`<service>.<network>.internal`). **Create network** opens a dialog with the name and an IP range prefilled with a `/16` that doesn't overlap the namespace's other networks. The console checks the range with the backend's rules as you type. Create stays disabled once the namespace is at its private-network limit, and the page says how many it can have. Delete is disabled while a network has services. See [networks.md](networks.md).

### Service page

- **Header:** name, status, Git repository or editor filename, and type; **Visit** (web) and **Deploy**. Git services also get a split-button menu for another branch, tag or commit.
- **Overview tab:** a **Details** card, tier, the cells table, and the latest deployment. Editor-backed services also show their filename and the same CodeMirror source editor here, with separate **Save** and **Save & deploy** actions; saving alone does not change the running release. `Cmd/Ctrl+S` saves and `Cmd/Ctrl+Enter` saves and deploys. Unsaved source is kept as a local browser draft and offered for restoration after a reload. **Compare with deployed release** opens a read-only inline diff against the active release snapshot.
- **Logs & monitoring body:** the frame has no side padding. It runs to the edges and fills the rest of the page. The header and the tab bar keep the page padding.
- **Logs & monitoring:** the service's Grafana dashboard in a frame, in the console's theme (light or dark). Shown when `GET /api/platform/info` returns a `monitoring_url`. It loads only while the tab is open, and loads again when the theme changes. See [monitoring.md](monitoring.md).
- **Tab links:** each tab has its own URL. Overview is `/ns/$ns/services/$service`. The others add `/monitoring`, `/deployments`, `/environment`, `/shell` or `/settings`. Only the open tab is the current link. An unknown tab, or one the service doesn't offer, returns to the overview URL.
- **Tab bar:** the selected tab is a flat mark in the bar, with no shadow. On a narrow screen the row scrolls horizontally inside the service header; it does not set the page's minimum width or move the whole console off screen. The window keeps a vertical scrollbar on a short tab too, so opening a longer one does not shift the page sideways. A dialog or popover does not add a second gap for that bar.
- **Deployments tab:** every deploy and env change, newest first; the latest shows its timeline.
- **Environment tab:** the env editor with **Save and roll**, plus the variables the platform sets.
- **Shell tab:** a dark terminal for namespace writers, shown when the runtime's `shell` is set. It fills the space under the page header. It connects only while the tab is open, and leaving the tab closes it. A service has one session, on its lowest-numbered running cell, and the session ends after 10 minutes with no typing. When it ends, the terminal says so and can be opened again. It is a shell in the service's working directory, with the service's variables in the environment.
- **Settings tab:** **Build and run** for Git and editor services (source identity, optional build script with the runtime's dynamic placeholder, and entrypoint; saving doesn't deploy). Applications don't get it because they bring their own command. Then **Scale**, **Volumes**, **Private network**, **HTTP**, and the **Delete** danger zone. The HTTP card is only on a web service, and only when at least one edge config exists. One card per config that is not hidden, in a grid (one column on a phone, two on a tablet, three on a wide screen). A card has a checkbox, the name, the description, and the config's Lucide icon when it names a real one. An enabled card has a primary border. Ticking a card turns that handler on or off immediately. Hidden configs stay off this card. New service creation does not show the switches.

## Data and auth

- Auth uses the PocketBase SDK's auth store. The shell route sends users without a valid token to `/app/login`.
- The current namespace comes from the URL (`$ns`), so links and browser history always say where you are.
- Status refreshes by polling (2–3 seconds) in v0; PocketBase realtime subscriptions later.
- Mutations go through TanStack Query; results and errors are reported with toasts.
- The browser never reaches VictoriaLogs or VictoriaMetrics. Metrics and logs are in the Logs & monitoring frame.
- The console host sends a strict CSP: `default-src 'self'; connect-src 'self'; img-src 'self' data:; style-src 'self'; font-src 'self'; frame-ancestors 'none'`. Self-hosted fonts and same-origin API calls keep this possible.

## Voice

The console speaks about services, not machines. User-facing text never mentions the operating system, jails, ZFS, IP addresses, runner names or other infrastructure; operators see those in PocketBase at `/_/` and in the logs. The landing page is the exception: it names FreeBSD. The console still does not. Copy is short and direct, in the tone of a professional product, not a tutorial: no numbered steps, no explaining what the platform does internally. Errors say what went wrong and what to do about it.

## Design system

**shadcn/ui's regular look, with square corners.** No thick borders, offset shadows or other decoration: the default neutral palette, thin borders, subtle hover states.

- **Square corners:** `--radius: 0` and every `--radius-*` token set to `0px` in `@theme`, so every box is square with shadcn's own borders and rings. Buttons alone have a 4px square cut from each corner: the `Button` component, a link styled as a button (`pixel-corners`, on the landing page), and a joined pair of buttons such as the split Deploy button or the cell stepper (`pixel-join`, cut once on the outside). The shell terminal's frame keeps the cut too. The rule is in `theme.css`, so the console and the landing page share it. A bordered button keeps its own background and makes its CSS border transparent; an `::after` layer clipped to a 1px ring (`--pixel-ring`) draws the edge along the cut, in `--pixel-stroke`. The layer sits at `inset: -1px`, over the transparent border: at `inset: 0` it would fill the padding box, and the box's own background would show as a second line outside the stroke (plain on the dark shell frame). Keyboard focus on a button is an inset 2px outline in the ring color, so the clip doesn't cut it off.
- **Colors:** shadcn's neutral palette. **Purple** is the primary color (primary buttons, the selected sidebar item, checked controls, the slider). **Turquoise** is the focus ring and the halo on the mark. Namespace initials, avatars and empty-state tiles use a purple-to-turquoise gradient (`.brand-gradient`). Success (green), warning (amber) and destructive (red) are for status.
- **Status is never color alone:** every status shows a dot and a label.
- **Fonts:** Geist Sans for body text and headings. Geist Mono for names, IDs, hosts, commits, commands, and the shell.
- **Dark mode:** class-based (`.dark` on `<html>`), driven by `next-themes`; the default follows the system.
- **Motion:** in the console, only state changes (the deploying pulse, spinners). The landing and sign-in pages also have entrance motion: content rises in on load (`.rise`, staggered with `.rise-1` to `.rise-5`), landing sections rise as they scroll into view (`data-reveal`, set from script only for boxes that start off screen), the hero glow drifts, and the preview's status dots breathe. None of it runs when `prefers-reduced-motion` is set.

Tokens live in `src/styles/theme.css` with shadcn's variable names, so components added with the CLI pick them up unchanged.

### Mark

The product mark is a puffy pixel cloud with a halo, on a 20 by 13 grid. It is drawn with `shape-rendering: crispEdges`, so the squares stay sharp at any size. The halo uses `--brand-turquoise`. The outline is `#7a62d6`, the cloud is `#c4b5ff`, the highlight is `#efeaff`, the eyes and mouth are `#3b2a6b`, and the cheeks are `#f27fae`.

The word `angelcloud` sits beside it, in Geist Sans semibold, on the landing page and the sign-in page. The favicon is the same cloud and halo in a 16 by 16 tile, with the eyes only. A favicon cannot see the theme, so its halo is the fixed color `#3fd0b9`.

Three copies have to match: `src/components/logo.tsx`, the inline SVG in `landing.html`, and `public/favicon.svg`. The FreeBSD logo in the FreeBSD section is a separate credit, and it is not part of this mark.

## Serving

- `npm run build` writes `dist/`, including `index.html` (the console) and `landing.html` (the public page).
- **v0:** the backend serves both: `angelcloud-backend serve --consoleDir <dist>` registers `/app/*` (built files as static, SPA fallback and `index.html` filled per request) and serves `landing.html` at `/`, filling the sizes block and the sample host on each request, next to `/api/*` and `/_/*`, on port 3000. `/` and the console document are sent with `Cache-Control: no-cache`. A build without `landing.html` still redirects `/` to `/app/`.
- **Later, through the edge:** a release copies `dist/` to each edge host and the backend renders a static Caddy route for the console host. `/` and `index.html` stay backend responses so the sizes block and the sample host stay current. Hashed files under `/app/assets/` get `Cache-Control: public, max-age=31536000, immutable`, plus the CSP header above. `/api/*` and `/_/*` go to the backend, so API calls stay same-origin and need no CORS.
