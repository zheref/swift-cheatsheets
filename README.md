# Swift Reference Sheets

47 Swift sheets — SwiftUI, UIKit, styling and design tokens, MVVM, TCA, Swift
concurrency, Combine, RxSwift, timing operators, collections, strings, serialization, SOLID,
functional Swift, Clean Code, engineering practices, iOS architecture, modularization,
testing, UI testing, security, accessibility, localization, networking (REST, SOAP, gRPC,
GraphQL), HLS video streaming, algorithms and complexity, streaming/time-series patterns,
AI-assisted workflows, atomic file I/O, Core Bluetooth, and iOS release engineering — including seventeen
hand-laid-out SVG infographics.

Designed to be opened on a second screen (iPad, phone, laptop) and skimmed while you code:
sidebar navigation, instant full-text search, syntax-highlighted snippets, dark/light
themes, and a responsive layout that collapses to one column on small screens.

A **language selector** in the top bar lists Swift, TypeScript, Kotlin, C#, PowerShell, Windows Batch and macOS Shell. Switching
keeps you on the same concept where the other language has it, and says so plainly where it
does not. The TypeScript, Kotlin and C# catalogs keep shared concepts, language topics and
platform material (Node.js and the browser, the JVM and Android, .NET) in separate groups;
every example states its setup, platform and versions, sources, the result it produces and
how far it was validated — and each catalog ends with a coverage matrix against the Swift
topics (zheref/swift-cheatsheets#3).

Open the [PowerShell (.ps1)](offline/powershell.html), [Windows Batch (.bat and .cmd)](offline/batch.html) or [macOS Shell (.sh)](offline/shell.html) catalog directly from disk. Each covers arguments, pipes, errors, paths and process control alongside its equivalents in the programming catalogs. The macOS examples use `/bin/sh`; the launch sheet also covers Bash, zsh and Finder `.command` files.

The site is built with **Gatsby 5 + TypeScript + Chakra UI 3** from a **content catalog
kept as data** (YAML), so another language is a new catalog folder, not a new page.

- **No build step required to read it** — `index.html` is committed: one self-contained
  file (no CDN, no fonts, no network) that works opened from disk, AirDropped, or in Files.
- **A build step to change it** — edit `content/`, then `npm run build` regenerates the
  Gatsby site (`public/`) and the offline `index.html`.

## Project Bluebird

Practice an APOD-style iOS list and detail with a synthetic offline fixture or a live
range request. [Open Project Bluebird](index.html#project-bluebird), under **Projects** at the end
of the sidebar. Topic cards open the main example, with more references available on expansion.
Use the project return link above the page to resume browsing.

### [60-second scan](index.html#project-bluebird--60-second-scan)

- Inject the session, check HTTP status, then decode. [Reference](index.html#project-bluebird--apod-client)
- Use the date as the row ID and expect unfamiliar media. [Reference](index.html#project-bluebird--apod-model)
- Drive the list and detail from explicit load state. [Reference](index.html#project-bluebird--apod-list)
- Show images inline and route video by URL type. [Reference](index.html#project-bluebird--apod-detail)
- Bound the image cache and keep HTTP cache policy on the session. [Reference](index.html#networking--image-data-cache)
- Page by date and bound retry to transient reads. [Reference](index.html#project-bluebird--pagination)
- Cancel on exit and isolate UI writes to the main actor. [Reference](index.html#project-bluebird--cancellation)
- Stub the injected session and keep an offline fixture. [Reference](index.html#project-bluebird--testing)
- Use Keychain for secrets and LocalAuthentication for a screen gate. [Reference](index.html#project-bluebird--face-id)
- Validate incoming routes and treat silent pushes as best-effort refreshes. [Reference](index.html#project-bluebird--deep-links)

### Follow-up references

- [Networking](index.html#project-bluebird--networking) — [APOD range client](index.html#project-bluebird--apod-client), [Typed GET and POST](index.html#networking--typed-get-and-post), [API client and typed errors](index.html#networking--api-client-and-typed-errors), [Timeouts and cancellation](index.html#networking--timeouts-and-cancellation).
- [Models and Codable](index.html#project-bluebird--models) — [APOD model and fixture](index.html#project-bluebird--apod-model), [Codable round trip](index.html#serialization--codable-round-trip), [Dates](index.html#serialization--dates), [Enums](index.html#serialization--enums), [Decoding errors with a path](index.html#serialization--decoding-errors-with-a-path).
- [SwiftUI list and detail](index.html#project-bluebird--swiftui) — [APOD list and load states](index.html#project-bluebird--apod-list), [APOD detail by media kind](index.html#project-bluebird--apod-detail), [Lists and collections](index.html#swiftui-views--lists-collections), [SwiftUI navigation](index.html#swiftui-views--navigation-vanilla-swiftui).
- [UIKit equivalent](index.html#project-bluebird--uikit) — [List screen both ways](index.html#swiftui-uikit--a-list-screen-both-ways), [Diffable list and row selection](index.html#uikit-programmatic--the-list-screen), [Loading and applying a snapshot](index.html#uikit-programmatic--loading-the-list), [Programmatic detail controller](index.html#uikit-programmatic--target-action-vs-uiaction), [Navigation coordinator](index.html#uikit-programmatic--navigation-coordinator), [Same view model in UIKit](index.html#mvvm-state--same-view-model-in-uikit).
- [Loading and errors](index.html#project-bluebird--loading) — [APOD list and load states](index.html#project-bluebird--apod-list), [Synthetic fixture](index.html#project-bluebird--apod-model), [Rendering each load state](index.html#mvvm-state--rendering-each-load-state).
- [Image and video](index.html#project-bluebird--media) — [APOD detail by media kind](index.html#project-bluebird--apod-detail), [HLS in SwiftUI](index.html#video-streaming--play-hls-in-swiftui).
- [Image cache](index.html#project-bluebird--image-cache) — [Image data cache](index.html#networking--image-data-cache), [HTTP cache policies and ETags](index.html#networking--caching-etag-and-policies).
- [Pagination](index.html#project-bluebird--pagination) — [APOD range client](index.html#project-bluebird--apod-client), [Cursor pagination for APIs with cursors](index.html#networking--cursor-pagination-asyncsequence).
- [Retry](index.html#project-bluebird--retry) — [Backoff, jitter and Retry-After](index.html#networking--retry-with-backoff), [Manual retry in the list](index.html#project-bluebird--apod-list).
- [Task cancellation when leaving the screen](index.html#project-bluebird--cancellation) — [View-owned task](index.html#project-bluebird--apod-list), [Async work in a view](index.html#swiftui-state--async-work-in-a-view), [Cooperative cancellation](index.html#conc-core--cancellation), [Model-owned cancellation](index.html#mvvm-state--cancellation-owned-by-the-model).
- [Inject URLSession and stub it with XCTest](index.html#project-bluebird--testing) — [Injected APOD session](index.html#project-bluebird--apod-client), [Inject the test seam](index.html#testing--design-for-testability-inject-the-seam), [Deterministic URLProtocol stubs](index.html#testing--deterministic-networking-with-urlprotocol).
- [MainActor and actors](index.html#project-bluebird--isolation) — [MainActor hop](index.html#conc-core--mainactor-hop), [Actor isolation](index.html#conc-actors--actor-reference-type-with-a-serial-executor), [Isolation decisions](index.html#conc-actors--isolation-quick-decisions).
- [Keychain](index.html#project-bluebird--keychain) — [Keychain wrapper](index.html#security--a-small-keychain-wrapper), [Biometric item access](index.html#security--biometrics-bound-to-a-keychain-item).
- [Face ID](index.html#project-bluebird--face-id) — [Face ID screen gate](index.html#security--face-id-screen-gate), [Biometric item access](index.html#security--biometrics-bound-to-a-keychain-item).
- [APNs and push](index.html#project-bluebird--push) — [Push registration and delivery](index.html#project-bluebird--push-basics).
- [Deep links and universal links](index.html#project-bluebird--deep-links) — [Link routing and associated domains](index.html#project-bluebird--link-routing).
- [MVVM sample](index.html#project-bluebird--mvvm) — [Standard view model](index.html#mvvm-state--a-standard-view-model), [Same view model in UIKit](index.html#mvvm-state--same-view-model-in-uikit).
- [TCA sample](index.html#project-bluebird--tca) — [Minimal feature](index.html#tca-core--minimal-feature), [Dependency client](index.html#tca-compose--dependency-client), [TestStore](index.html#tca-compose--teststore-exhaustive-testing), [Stack-based navigation](index.html#tca-nav--stack-based-navigation).
- [ARC and retain cycles](index.html#project-bluebird--arc) — [ARC and capture lists](index.html#lang--memory-arc).

---

## Project Osprey

Practice releasing Shop Demo, a synthetic retail iOS app, from a candidate build through checkout recovery. [Open Project Osprey](index.html#project-osprey) under **Projects**. Use the [whiteboard frame](index.html#project-osprey--whiteboard-pipeline) to sketch the pipeline, then rehearse the [hotfix drill](index.html#project-osprey--hotfix-drill).

### [60-second scan](index.html#project-osprey--60-second-scan)

- Cut the train and defer missed changes. [Reference](index.html#release-engineering--branching-and-trains)
- Resolve checkout flags at startup. [Reference](index.html#release-engineering--feature-flags-with-safe-defaults)
- Pause automatic delivery. [Reference](index.html#release-engineering--phased-release-and-pause)
- Compare the candidate with its baseline. [Reference](index.html#release-engineering--rollout-gate)
- Contain checkout failures before rebuilding. [Reference](index.html#release-engineering--hotfix-flow)
- Budget for beta and store review. [Reference](index.html#release-engineering--app-review-and-testflight)
- Give each pipeline lane a decision. [Reference](index.html#ci-cd--four-lanes)
- Promote the tested build. [Reference](index.html#ci-cd--fastfile-lanes)
- Keep signing credentials on trusted jobs. [Reference](index.html#ci-cd--signing-at-scale)
- Measure the build critical path. [Reference](index.html#ci-cd--build-time-measure-then-cut)

### Follow-up references

- [Release strategy](index.html#project-osprey--release-strategy) — [Train choices](index.html#release-engineering--branching-and-trains), [Owners and gates](index.html#release-engineering--release-flow-at-a-glance), [Peak readiness](index.html#release-engineering--peak-readiness), [Release pitfalls](index.html#release-engineering--pitfalls).
- [Versioning](index.html#project-osprey--versioning) — [Version and CI build stamp](index.html#release-engineering--versioning-and-build-numbers), [Minimum supported version](index.html#release-engineering--minimum-version-gate).
- [Feature flags](index.html#project-osprey--feature-flags) — [Resolve flags at the root](index.html#release-engineering--feature-flags-with-safe-defaults), [Flag ownership and cleanup](index.html#release-engineering--flag-hygiene), [Configuration and secrets](index.html#best-practices--configuration-secrets-feature-flags).
- [Phased rollout and gates](index.html#project-osprey--phased-rollout-and-gates) — [Store controls](index.html#release-engineering--phased-release-and-pause), [Rollout evaluator](index.html#release-engineering--rollout-gate).
- [Hotfix](index.html#project-osprey--hotfix) — [Contain and roll forward](index.html#release-engineering--hotfix-flow), [Spoken incident drill](index.html#project-osprey--hotfix-drill).
- [App Review and TestFlight](index.html#project-osprey--app-review-and-testflight) — [Groups, reviews and manual release](index.html#release-engineering--app-review-and-testflight), [Candidate handoffs](index.html#release-engineering--release-flow-at-a-glance).
- [Pipeline design](index.html#project-osprey--pipeline-design) — [PR through release](index.html#ci-cd--four-lanes), [CI platforms](index.html#ci-cd--platforms-compared), [PR and release workflows](index.html#ci-cd--github-actions-workflow), [Cloud build hooks](index.html#ci-cd--xcode-cloud-ci-scripts), [Delivery metrics](index.html#ci-cd--pipeline-metrics), [Pipeline pitfalls](index.html#ci-cd--pitfalls), [Whiteboard frame](index.html#project-osprey--whiteboard-pipeline).
- [Fastlane](index.html#project-osprey--fastlane) — [Fastfile lanes](index.html#ci-cd--fastfile-lanes), [Release approval and secrets](index.html#ci-cd--github-actions-workflow).
- [Signing](index.html#project-osprey--signing) — [Signing authority](index.html#ci-cd--signing-at-scale), [Identity by lane](index.html#ci-cd--signing-by-lane), [Secret placement](index.html#security--where-does-this-secret-go).
- [Caching and build time](index.html#project-osprey--caching-and-build-time) — [Measure and cut](index.html#ci-cd--build-time-measure-then-cut), [Cache policy](index.html#ci-cd--caching-that-helps), [Module graph](index.html#modularization--a-module-graph-that-scales).
- [Modularization](index.html#project-osprey--modularization) — [Module graph](index.html#modularization--a-module-graph-that-scales), [Interface choices](index.html#modularization--interface-modules-strategy-comparison), [Feature package manifest](index.html#modularization--package-swift-for-a-feature-module), [Interface composition root](index.html#modularization--interface-module-composition-root).
- [Test pyramid](index.html#project-osprey--test-pyramid) — [CI smoke and quarantine](index.html#ci-cd--test-pyramid-in-ci), [iOS test pyramid](index.html#testing--the-pyramid-ios-edition), [Parallel plans and retries](index.html#ui-testing--test-plans-parallel-runs-and-retries-in-ci), [Flake checklist](index.html#ui-testing--flake-checklist), [Performance tests](index.html#ui-testing--performance-tests-with-xctmetric).
- [Configuration](index.html#project-osprey--configuration) — [Schemes and configurations](index.html#build-configuration--schemes-and-configurations), [Layered xcconfig](index.html#build-configuration--xcconfig-layering), [Configuration and flags](index.html#best-practices--configuration-secrets-feature-flags), [Archive failure checklist](index.html#build-configuration--archive-fails-debug-runs), [Export options](index.html#build-configuration--export-options), [dSYM handoff](index.html#build-configuration--dsym-handoff).

---

## Quick start

```bash
npm ci                 # Node 22.22+ or 24.15+ (see .nvmrc)

open index.html        # just read it — the committed offline file

nen shu run --repo . --target local-browser  # open the macOS Shell catalog in Safari

./serve.command        # or build and serve the site to every device on your Wi-Fi
```

`serve.command` prints both URLs it is listening on:

```
  This Mac : http://localhost:8000/
  iPad etc : http://192.168.1.42:8000/
```

Open the second URL on your iPad, phone or other laptop. **Type the `http://` prefix
explicitly** — modern browsers upgrade bare addresses to HTTPS, which a plain HTTP server
cannot answer.

---

## Serving over the local network

### Option A — plain HTTP (simplest)

```bash
./serve.command          # port 8000
./serve.command 8080     # custom port
```

Requirements:

- Both devices on the **same Wi-Fi network** (not a guest network, and no VPN active on
  either device — a VPN routes traffic away from the LAN).
- macOS may ask to allow **node** to accept incoming connections the first time.
  Approve it, or the other device will simply time out.
- If macOS Firewall is on: *System Settings → Network → Firewall → Options* and allow
  incoming connections for node.

### Option B — HTTPS (when the browser refuses HTTP)

Some browsers force every address to HTTPS and will not fall back. The symptom is
`ERR_SSL_PROTOCOL_ERROR` on the client.

```bash
./serve-https.command        # port 8443
./serve-https.command 9443   # custom port
```

This generates a throwaway self-signed certificate in `.localcert/` (git-ignored) with the
correct `subjectAltName=IP:<your-ip>`, which Safari requires, and regenerates it
automatically if your Mac's IP changes. The first visit shows a certificate warning:

- **Safari** → *Show Details* → *visit this website* → *Visit Website*
- **Chrome / Edge** → *Advanced* → *Proceed to … (unsafe)*

### Option C — no server at all (offline)

`index.html` at the repository root is the **offline artifact**: the Swift catalog
server-rendered into one file with its styles, data and a small script inlined; the other
catalogs sit beside it in `offline/<id>.html`, and the selector links between them. AirDrop it
to the iPad and open it from **Files**, or double-click it. Navigation, search, snippets,
diagrams and the theme toggle all work with no network — and it reads fully even with
JavaScript off. It is regenerated by `npm run build` (or just `npm run build:offline`),
and CI fails if the committed copy is stale.

### Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `ERR_SSL_PROTOCOL_ERROR` | browser forced HTTPS on a plain HTTP server | type `http://…` explicitly, or use `./serve-https.command` |
| Connection times out | firewall, different subnet, or an active VPN | approve the macOS firewall prompt; disable VPN; confirm both devices are on the same SSID |
| `EADDRINUSE` | a previous server is still running | `lsof -ti :8000 \| xargs kill`, or pick another port |
| `public/index.html is missing` | the site was never built | `npm run build` |
| Browser keeps redirecting to HTTPS | cached HTTPS-upgrade for that host:port | use a different port, an incognito window, or turn off Chrome's *Always use secure connections* |

---

## Editing the content

Everything on the page comes from `content/` — there is no HTML to hand-edit.

```bash
npm run develop   # live-reloading dev server on http://localhost:8000
npm run build     # Gatsby site into public/, offline file into index.html
npm run verify    # structural checks on both built pages
npm run examples  # compile and run the TypeScript, Kotlin and C# examples (see below)
npm test          # parity, rendering, hydration and offline tests
npm run check     # what CI runs, except its examples step and its offline-files staleness check
```

The `Makefile` keeps the familiar shortcuts (`make`, `make build`, `make verify`,
`make serve`, `make serve-https`).

### Adding a card

Open the sheet's YAML file in `content/languages/swift/sheets/` and add an entry under
`cards:`. Six kinds exist:

| `kind` | Renders | Fields |
| --- | --- | --- |
| `code` | one syntax-highlighted snippet | `code`, optional `expected` |
| `compare` | side-by-side columns | `columns: [{label, tone, code}]`, optional `expected` |
| `rules` | a colour-coded bullet list | `items: [{tone, text}]` |
| `table` | a comparison table | `headers`, `rows` |
| `diagram` | a full-width SVG infographic | `svg`: a file in the catalog's `diagrams/` |
| `navigation` | compact topic links or an overview grid | `links: [{label, href, icon?}]`, optional `icon` and `layout: overview` |

Every card has an `id` (stable, kebab-case, unique in its sheet), a `title` and a `note`,
and may carry `concept`, `applies` (platforms, runtime, requirements, versions) and
`sources`. `tone` is `good`, `bad`, `modern`, `legacy` or `neutral`. Rule and table text
supports `` `inline code` `` and `**bold**`.

```yaml
  - id: derived-binding
    kind: code
    title: Derived binding
    note: Wrap get/set when the view needs a different shape than the model.
    code: |-
      let upper = Binding(
        get: { name.uppercased() },
        set: { name = $0.lowercased() }
      )
```

Use a literal block (`|-`) for code so Swift backslashes and generics survive verbatim;
React escapes everything at render time. Quote YAML scalars that would otherwise parse as
booleans or null (`"true"`, `"null"`) — the schema refuses them with the file and field.

### Adding a sheet

1. Create `content/languages/swift/sheets/<id>.yaml` with `id`, `concept`, `scope`,
   `title`, `group`, `subtitle` and `cards`.
2. Add `<id>` to `sheets:` in `content/languages/swift/language.yaml` — that order controls
   both the sidebar and the scroll order. Sheets sharing a `group` must be adjacent.
3. `npm run build && npm run verify`.

For a project, set `project: true`, use its project name as the title and `Projects` as the group,
and list it after the topic sheets. A navigation card uses a local fragment such as
`href: "#networking--typed-get-and-post"`. The build checks that each destination exists.

**A sheet's `id` is its page anchor** (`index.html#<id>`). Never rename one: saved links
depend on it.

### Adding a diagram

Diagrams are plain SVG files in `content/languages/<lang>/diagrams/`, 940 units wide
(`viewBox="0 0 940 H"`, `class="dg"`), coloured only through the theme's CSS custom
properties (`fill="var(--modern)"`, `stroke="var(--good)"`…) so they follow light and dark
mode. Diagrams are injected as raw markup, so the loader checks them against an
**allowlist**: plain drawing elements (`svg g defs marker path rect line polyline polygon
circle ellipse text tspan title desc`), presentation attributes only, double-quoted values,
no `style`, no `href`, no numeric entities, and `url(#id)` as the only reference. Anything
else — a script, a handler, an external reference, a non-numeric `font-size`, a different
width — fails the build with the file named.

### Adding a language

```bash
node scripts/new-language.mts rust Rust --prefix rs
```

scaffolds `content/languages/rust/`: a draft `language.yaml`, a coverage sheet, and one stub
sheet for every part of every **required aspect** — the twenty topics each published catalog
covers, listed with their checklists in [`content/aspects.yaml`](content/aspects.yaml) (UI
layers, styling, state management, concurrency, async flows, timers, networking, video
streaming, security, accessibility, localization, serialization, collections and strings,
testing, architecture, clean code, SOLID, functional programming, modularization). A test
fails a published catalog that lacks one without a reasoned waiver.
[`templates/new-language/`](templates/new-language/) is that command's committed output.

[docs/ADDING-A-LANGUAGE.md](docs/ADDING-A-LANGUAGE.md) walks through the rest;
[docs/CONTENT-MODEL.md](docs/CONTENT-MODEL.md) is the reference. Give sheets the same
`concept` as their equivalents in other languages so switching lands on them, and list the
language in `content/registry.yaml`. No page template, component or route code changes.

### Running the examples

Run the terminal catalogs with `npm run examples -- --lang <id> --require-all`. Use `powershell` with PowerShell 7 on PATH, `batch` on Windows or `shell` on macOS. The macOS catalog uses Apple system utilities and the batch catalog uses native `cmd.exe`.

`npm run examples` compiles every TypeScript, Kotlin and C# example whose `validation` says
`ran` or `compiled`, runs the `ran` ones and compares their output with the card's `expected`
result. The snippet on the page is the program — nothing is wrapped around it. It needs the
real toolchains, and skips (never passes) a language whose toolchain it cannot find:

| Language | Needs | Found through |
| --- | --- | --- |
| TypeScript | Node 22.18+, this repository's `typescript`, and the libraries the examples import | `npm ci`, then `npm run examples:install` (the pinned, example-only `examples/package.json`) |
| Kotlin | `kotlinc` 2.x, a JDK 21+ to run them all (most cards need only 17; each states its minimum), and the jars the examples import | `PATH` or `KOTLINC`; the jars pinned in `examples/kotlin/jars.txt`, fetched and digest-checked by `npm run examples:install` — or your own in `KOTLIN_CLASSPATH` (colon-separated) |
| C# | the .NET 9 SDK or later (an example is built for the SDK's own framework; each card states the minimum it needs) | `PATH`, `DOTNET`, or `~/.dotnet/dotnet`; an example naming a package pinned in `examples/csharp/packages.json` restores it from nuget.org, and every package the restore resolves must match its SHA-512 in `examples/csharp/packages.lock.json` (`npm run examples -- --lang csharp --write-nuget-lock` after changing the list) |

The libraries are **example-only**: the site's own `package.json` does not list them, so
nothing an example imports reaches the built pages. `examples/kotlin/lib/` and
`examples/node_modules/` are git-ignored.

Running it **executes every `ran` card as a program on your machine**, so review a content
change that adds or edits one as you would code. Each snippet runs with a scratch `HOME` and
`TMPDIR` and a restricted environment. Windows terminal examples also receive the system directory and command interpreter, with a scratch user profile and temp directory. C# builds ignore MSBuild and
NuGet files above their work folder.

`--lang kotlin,csharp` limits the run, and `--sheets ts-rxjs,ts-timers` limits it to the named
sheets (read from their files, so a sheet still being written need not be listed yet);
`--content <dir>` reads a draft content root kept outside `content/`; `--require-all` fails
the run when a toolchain is missing;
`--json <file>` writes the report. CI runs the TypeScript and C# examples on every pull
request; the Kotlin ones run wherever `kotlinc` and their jars are installed.

### Project layout

```
swift-cheatsheets/
├── index.html                 generated — the offline artifact (committed), one self-contained file
├── content/registry.yaml      the languages the selector offers, in order
├── content/aspects.yaml       the aspects every published catalog covers, with their checklists
├── content/languages/swift/   the Swift catalog: language.yaml, sheets/*.yaml, diagrams/*.svg
├── content/languages/<id>/   the other catalogs, each ending in a coverage matrix
├── offline/<id>.html          generated — the other catalogs' offline files (committed)
├── src/
│   ├── content/               renderer-independent: schema, loader, highlighter, inline markup, search
│   ├── bankai/                the Bankai candidate primitives: tokens, behaviour hooks, Chakra layout,
│   │                          selector, search, code block (docs/BANKAI-PRIMITIVES.md)
│   ├── ui/                    framework-neutral React + Chakra: the page, cards, theme, hooks
│   ├── adapters/gatsby/       the Gatsby page template (thin)
│   ├── adapters/offline/      the offline renderer and its browser entry (thin)
│   └── pages/404.tsx
├── gatsby-node.ts             one page per published catalog, at its declared route
├── gatsby-ssr.tsx / gatsby-browser.tsx   provider wrap and the pre-paint theme script
├── examples/                  the pinned, example-only libraries the catalogs' examples import
├── templates/new-language/    generated — the scaffold for a new language, one stub per required aspect
├── scripts/                   build-offline.mts, verify.mts, serve.mts, run-examples.mts, new-language.mts,
│                              fetch-example-jars.mts (+ Hatsu CI scripts)
├── test/                      vitest suite and fixtures (legacy inventory, a four-language fixture site)
├── serve.command              HTTP server for LAN access
└── serve-https.command        HTTPS server (self-signed) for TLS-forcing browsers
```

`npm run verify` checks both built pages: one section per listed sheet in order, every
sidebar link resolves, groups are adjacent, no raw markup leaked into a code block, diagram
font sizes are numeric, no serialisation artefacts, the language selector lists the registry
in order with this language current and every language link landing on a built page, and
the offline file references no external resource at all.

---

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `/` | focus the search box (it searches the current language only) |
| `Esc` | clear the search, close the drawer, unfocus — or, inside the language list, close it |
| Language button | open the language list; `Tab` through it, `Enter` to switch |
| Theme button (a sun on the dark page, a moon on the light one) | toggle dark / light (remembered per browser) |
| Menu button (three bars) | show the sidebar on narrow screens |

---

## Requirements

- **Node.js 22.22+ or 24.15+** (`.nvmrc` says 24; Gatsby 5.16 supports up to 25, jsdom 31 needs
  22.22+/24.15+) and npm. Dependencies are pinned exactly in
  `package-lock.json`: Gatsby 5.16.1, React 19.2.9, Chakra UI 3.38.0.
  The overrides in `package.json` and the two build-time advisories still accepted are recorded,
  with their reachability, in [`docs/DEPENDENCY-ADVISORIES.md`](docs/DEPENDENCY-ADVISORIES.md).
- **openssl** — preinstalled on macOS; only used by `serve-https.command`.
- Any modern browser. Rendering uses `color-mix()` and CSS cascade layers —
  Safari 16.4+, Chrome 111+.
