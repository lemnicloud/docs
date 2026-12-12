# Landing demo

Status: built, November 2026. Backend (`internal/platform/demo.go`, migration `1763550000_landing_demo.go`) and console (`src/landing-editor.ts`, `src/lib/demo-draft.ts`, `NewService.tsx`). The backend only renders the demo: it adds no routes, sets no cookie and keeps no draft.

The landing page's hero shows a code editor with a runnable Bun app and its build script, both filled in. The visitor can edit them and press Deploy. After signing in or signing up, they land on the new-service form with everything filled in up to Compute & scale, pick a size, and deploy.

It replaces the illustrative deployment card (the heaven gate and the sample hosts) in the hero. The rest of the page stays as it is.

## Flow

1. `GET /` renders the demo form on the server: the code in a `<textarea>`, the build script in a second `<textarea>`, the start command as text, and a Deploy button.
2. The editor script loads with the page and turns the code textarea into a CodeMirror editor. There's no button to start it.
3. Deploy keeps the draft in the visitor's browser (`sessionStorage`) and opens `/app/` in the same tab. The landing page and the console are on the same site, so the console can read it. Nothing is sent to the backend.
4. `/app/` needs a signed-in user. A visitor who isn't signed in goes through sign-in or sign-up as usual, which returns to `/app/` through `?next=`.
5. `/app/` opens the new-service form in the personal namespace, filled in from the draft, at Compute & scale. This holds for any signed-in account, approved or not.
6. The user picks a size and cells, and deploys. An account that isn't approved yet sees the usual approval notice, and Create & deploy is refused with the backend's "Verify your email…" message until it is.

Without JavaScript, the textarea is still the editor, but nothing can keep the draft: Deploy only opens the console. The textareas have no `name`, so the code never ends up in a URL.

## Configuration

The demo is set in `platform_config`, scope `global`. Each key holds a JSON string.

| Key | Value | Limit |
|---|---|---|
| `services.demo.source_filename` | File name, for example `"server.ts"` | Same rule as a service's editor file name |
| `services.demo.source_code` | The file's contents | 512,000 characters, as `services.source_code` |
| `services.demo.build_script` | Build script, for example `"bun add elysia@rc"` | 20,000 characters, as `runtimes.example_build_script` |
| `services.demo.entrypoint` | Start command, for example `"bun server.ts"` | 200 characters |

- **The runtime is always Bun.** The backend looks up the runtime with slug `bun`. There is no key to choose another one.
- **The build script is always pre-filled**, on the landing page and in the form. There is no switch.
- **When the demo is shown:** `source_filename`, `source_code` and `entrypoint` are set, and the `bun` runtime exists, is enabled, and is offered by at least one enabled model with a public tier. `build_script` may be empty. Otherwise the hero keeps the illustrative deployment card.
- **Checked on save**, like the `namespaces.*` keys: types, the limits above, and the file name rule.
- **Not sent to runners.** Like `monitoring.*`, `services.demo.*` keys are left out of the runner snapshot, and changing one doesn't bump the revision.
- **Separate keys.** Changing the code and the build script takes two saves, and a visitor in between can see one new and one old. This is accepted.

Setting a multi-line value by hand in the `/_/` JSON field is awkward. The operator docs give a `jq` one-liner that turns a file into a JSON string:

```sh
jq -Rs . < server.ts
```

### Seeded demo: Elysia

Migration `1763550000_landing_demo.go` in the backend sets the four keys, each only when an operator hasn't already set it. Rolling it back removes only the values it wrote and nobody has changed since.

```ts
import { Elysia, t } from "elysia";

const port = Number(process.env.PORT) || 3000;

new Elysia()
  .get("/", () => "Hello from Elysia on angelcloud")
  .get("/hello/:name", ({ params }) => `Hello, ${params.name}`)
  .post(
    "/echo",
    { body: t.Object({ message: t.String() }) },
    ({ body }) => body,
  )
  .listen(port);

console.log(`Listening on port ${port}`);
```

Build script `bun add elysia@rc`, start command `bun server.ts`, file name `server.ts`.

- **Tested** with Bun 1.4.4 and Elysia 2.0.0-rc.6: `/` and `/hello/:name` answer, and `/echo` returns its body or `422` when `message` is missing.
- **Elysia 2 takes the hook before the handler:** `.post(path, hook, handler)`. The 1.x order, `.post(path, handler, hook)`, throws at start.
- **`@rc` follows the release candidate tag**, so every build installs whichever release candidate is current. A later one can change the API and break the demo. Pin a version in `services.demo.build_script` if that happens.
- **`PORT` is always set**, to the service's listener (`backend/internal/platform/env.go`).
- **The build downloads from npm.** Production's Bun services already build with `bun install`, so build jails reach the npm registry.
- **Code-editor builds keep their output.** The file is written into the same checkout dataset a Git source uses (`runner/internal/agent/repos.go`), so `node_modules` from the build ships with the release.

## Landing page

### Server-rendered form

The form is a wide editor window in the site's colors, following the page's light or dark theme:

- **Title bar:** three pixel dots (the mascot's pink, the brand purple and turquoise), `my-app / server.ts`, and Deploy with a pixel play icon.
- **Editor** on the left: the file's tab, with the brand gradient along its top, the code with line numbers, and the line-number gutter.
- **Panel** on the right:
  - **Routes:** what the code declares, such as `.get("/")` (first eight, method colored: GET turquoise, POST purple, DELETE pink). The backend's `DemoRoutes` and the editor's `demoRoutes` use the same expression, and the editor redraws the list 150 ms after the code changes.
  - **Live at:** `demo.you.<services domain>`, using the services domain of the first enabled region, left out when there's no region.
  - **Build:** the build script, editable.
  - **Start:** the start command, greyed out (muted box and text) since it can't be edited here. It can be changed in the console's form after Deploy.
- **Status bar** in the brand purple: the runtime, the cursor position, the language and UTF-8.

### Hero layout

On screens 1024px and wider, a page with the demo keeps the hero a left-aligned article column (`.hero-grid:has(#demo)` in `theme.css`): the headline, copy, and the editor window below at up to 80rem wide. The hero's Deploy your first service button is hidden there, since the editor has its own Deploy; the dashed secondary button stays. Below 1024px the demo is hidden (`hidden lg:flex`) and the editor's code isn't loaded, so the hero is the headline and its buttons, with the illustration card below. If the window grows past 1024px, the editor loads then. Without the demo, the hero is the headline and buttons with the illustrative gate card below.

```html
<form id="demo" action="/app/" data-runtime="…" data-filename="server.ts" data-entrypoint="bun server.ts" class="…">
  <div class="…">server.ts · Bun</div>
  <textarea id="demo-code" class="demo-code" data-filename="server.ts">…code…</textarea>
  <label for="demo-build">Build script</label>
  <textarea id="demo-build" class="…">bun add elysia@rc</textarea>
  <p>Start command <code>bun server.ts</code></p>
  <button type="submit">Deploy →</button>
</form>
```

- **What the form carries.** `action="/app/"`, and the Bun runtime's id, the file name and the start command as `data-runtime`, `data-filename` and `data-entrypoint`. The textareas have no `name`.
- **A newline follows each `<textarea>` tag.** The HTML parser drops it, so code that starts with a blank line keeps that line.
- **The rendered fragment is cached in memory.** It's cleared when a `platform_config` key under `services.demo.` is saved, or when a `runtimes`, `tier_groups` or `tiers` record is saved. The cache lives in the app's store (`app.Store()`). The page itself keeps `Cache-Control: no-cache`.
- **Repeated class names.** Classes used only in the fragment are repeated in the hidden `template` in `landing.html`, as for the sizes block.
- **The build script textarea stays plain.** It's monospace with no highlighting, since it's shell.

### Editor

- **Its own chunk.** `src/landing-editor.ts` is loaded with a dynamic `import()` on the first line of `landing.tsx` that runs, before any React root renders, and only when the page has `#demo-code`. Vite preloads its dependencies at that moment. Until it arrives, the textarea is the editor.
- **JavaScript only.** It imports `@codemirror/state`, `@codemirror/view`, `@codemirror/commands`, `@codemirror/language` and `@codemirror/lang-javascript` (`commands` and `lang-javascript` are direct dependencies). It doesn't import `@codemirror/language-data` or the shared `code-editor.tsx`.
- **Language from the file extension:**
  - `.ts`, `.mts` and `.cts`: TypeScript;
  - `.tsx`: TypeScript with JSX;
  - `.jsx`: JSX;
  - anything else: JavaScript.
- **Taking over from the textarea:**
  - the editor starts from the textarea's current value, so anything typed before it loaded is kept;
  - if the textarea had focus, the editor takes it, with the same selection;
  - the textarea is then hidden but stays in the form;
  - each change is copied back into the textarea, and the form's `submit` handler copies once more.
- **No jump on load.** The textarea and the editor share font, size, line height, padding and height. The server writes line numbers for the first 200 lines in a gutter as wide as CodeMirror's (41px of numbers and the 16px fold gutter), and the editor removes it when it mounts its own. Checked by rendering the page with scripts off and on: the numbers and code sit in the same place.
- **Cursor position.** The editor writes `Ln, Col` into the status bar (`#demo-cursor`) on every change of selection.
- **Theme.** Colours come from `code-theme.ts`, whose colours are CSS variables, so they follow light and dark by themselves. A `MutationObserver` on the `<html>` class reconfigures CodeMirror's own dark defaults when the theme button is pressed.
- **Size.** About 165 KB gzip in the November 2026 build, almost all of it CodeMirror: `@codemirror/view` is the largest part, then the JavaScript and TypeScript grammar (`@lezer/javascript`).
- **Height:** the editor is 40rem tall, about 28 lines: the seeded demo's 16 and plenty of room for more. The editor and panel columns are as tall as the editor and its tab. The rules are at the end of `theme.css`.

### Dev server

The dev server's landing fixture (`dev/landing-fixture`) fills the demo block the way it fills the sizes: `fixture.json` holds a `demo` object, `bun run landing-fixture` renders `demo.html` with the backend's `platform.RenderDemoForm`, and the Vite plugin puts it between the markers. Deploy doesn't work there.

### Copy and design

Follows the console style: shadcn components, square corners, quiet chrome, and professional copy that names no internals (no "draft", "cookie" or "runtime slug").

## Draft

The draft lives only in the visitor's browser, under `sessionStorage` key `angelbase.demo-draft` (`src/lib/demo-draft.ts`):

```json
{"runtime": "<bun runtime id>", "source_filename": "server.ts", "source_code": "…", "build_script": "bun add elysia@rc", "entrypoint": "bun server.ts"}
```

- **Written** by the landing page's submit handler (`src/landing.tsx`), from the form's data attributes and the two textareas. The editor keeps the code textarea up to date on every change. A second Deploy replaces the draft.
- **Taken** by the console's `/` route. For an approved account it's read and removed, so it fills in one form only. For an account that isn't approved yet it's read and kept, because that account can't create the service yet: after verifying the email, opening the console brings the form back. Creating the service removes it. The router's history state (`HistoryState.demoDraft`) carries it into the form, so a reload keeps it.
- **No expiry.** The draft lasts as long as the tab. One that isn't a whole draft is dropped when read.
- **Same tab only.** sessionStorage belongs to the tab, so the draft goes when the tab is closed. Signing in, signing up or verifying the email in the same tab keeps it. A verification link opened in a new tab or on another device leaves it behind, and the console then opens as usual.
- **Storage blocked** (some private windows): Deploy still opens the console, with no draft.
- **No backend involvement.** The backend sees the code only when the user creates the service, where it's checked and sealed as usual. There's no route, cookie, collection, rate limit or sweep for drafts, and no activity to record.

## Console

### `/app/`

The existing index route, under the signed-in shell, so the guard sends a visitor who isn't signed in to `/login?next=%2F`, and sign-in or sign-up comes back here.

1. With a draft, it opens `/ns/<personal namespace slug>/new` with it in history state. Every user has exactly one personal namespace (see [namespaces.md](namespaces.md)). An approved account takes the draft; an account that isn't approved yet keeps it until the service is created (see [Draft](#draft)).
2. With no draft, it opens the overview as before.

### Pre-filling the form

`NewService.tsx` takes an optional draft from history state. With one, it starts with:

| Field | Value |
|---|---|
| Kind | Runtime, not application |
| Runtime | The draft's runtime |
| Source | Code editor, with the draft's file name and code |
| Build script | The draft's build script |
| Start command | The draft's start command |
| Compiled | Off |
| Name | The first free name in the namespace from `demo`, `demo-2`, `demo-3`, … |
| Traffic | Public HTTP on, listener `3000` |
| Volume | None |
| Private network | None |
| Environment | The runtime's required variables with their defaults |

- **The runtime-change effects don't overwrite these.** Choosing a runtime resets the file name, code, build script, start command, compiled flag, ports and volume. The form starts with the draft's runtime, and the effect that applies the draft is declared after those resets, so in the same commit it runs last and wins. It waits for the models, the regions and the namespace's service names. The effect that picks the first runtime waits for the models and the regions — separate queries that resolve in either order — and leaves a pending draft's runtime alone while it is still offered somewhere. The draft is judged only once the region has switched to the first region offering its runtime: until that commit renders, the runtime is absent from the default region's list without being gone, and the one-shot draft effect must not treat that as the runtime missing.
- **When the runtime is gone.** If the draft's runtime isn't offered by any model any more, the form shows a toast and starts empty.
- **Opening at Compute & scale.** The form opens at Compute & scale with every earlier step marked as reached. If an earlier step is invalid, it opens at the first invalid one instead. For example, a required variable with no default, or the runtime is no longer enabled.
- **Draft code counts as edited**, so leaving the form asks before discarding it, as with typed code.
- **The size is the form's usual default:** the first tier that fits the runtime. The namespace's remaining CPU and memory show as they do today.

## Tests

- **Backend** (`internal/platform/demo_test.go`, `internal/migrations/landing_demo_test.go`):
  - the form with and without the `bun` runtime, and after it's disabled (which also checks the cache is cleared);
  - the form's data attributes, and no named field;
  - HTML escaping of code containing `</textarea>`;
  - config checks, and `services.demo.*` left out of what runners receive;
  - the migration seeds, keeps operator values, and rolls back only its own.
- **Frontend** (`tests/landing-demo.test.ts`): saving and taking the draft once, dropping a broken draft, the generated name, and the language for each extension. The console has no DOM test setup, so the textarea takeover and the form pre-fill were checked in headless Chrome against a local backend: edit on the landing page, Deploy, sign in, the form at Compute & scale with the edited code, and the draft gone from the browser. Also for an account that isn't approved: the form opens, the draft stays, Create & deploy is refused with the verify message, and after approval the console opens the form again and creates the service.
- **By hand on the development VM:**
  - sign up from the landing Deploy, verify, and deploy the Elysia example;
  - the service answers at its public host.

## Open questions

- Is `demo` the right base for the generated service name?
- Since the verification link usually opens a new tab, should verification return the visitor to the tab that holds the draft?
