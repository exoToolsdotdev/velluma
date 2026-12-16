# Changelog

Changes to this repository's contents, by Velluma version. The format follows Keep a Changelog 1.1.0. Versions follow
Semantic Versioning 2.0.0; the command schema keeps its own major version in its path (`schema/command/v0`).

## [Unreleased]

## [0.1.0-rc.5] - 2026-12-16

Release builds for this candidate remain Linux x86_64; Windows desktop porting Waves W2 and W4 (platform OS, IPC,
process, and pointer-file update layout) are included in source and checked in CI, ahead of runnable Windows desktop
builds and native VM verification in later candidates.

### Added

- Rebuilds `--tools direct` as a low-token visual co-processor: stitched full-page desktop and mobile composite contact
  sheets per changed page, ~300–600 B compact summaries, server-side session auto-diff watermarks, and on-demand 1:1
  region zoom via `view` (`select` + `want: ["image"]`) backed by optional `observe.height`.
- Adds zero-extra-navigation Chromium design-critic diagnostics for SVG label clipping and overlap, suspected system
  font fallback, cramped 375–390 px phone-table cells, un-cued inner horizontal scroll, and advisory rhythm notices.
- Adds atomic search/replace `edits` alongside whole-file `contents` in Direct `write`, guarded by semantic invariants
  (prices, hours, addresses, links, contacts, headings, and assets) instead of English stopword word-drop blocks.
- Adds Windows Wave W2 OS, IPC, and process seams (Named Pipes, Job Objects, owner-only security) and Wave W4
  single-atomic-commit pointer-file update layout (`current.txt` and per-version folders) in the platform layer,
  checked against `x86_64-pc-windows-msvc` in CI.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.5 (adds optional `height` on `observe` in `all.tools.json`).
- Trims Direct Turn-1 tool schemas and skill instructions, infers `want: ["computed"]` when `select` is provided, and
  exposes continuation handles (`next`, `check_next`) in compact text and `write.after`.

### Fixed

- Falls back cleanly to `authored:<value>` or `<status>` in Direct computed summaries when an interaction state query
  (such as `:focus`) has no computed value.
- Fixes desktop editor, parser, MCP surface, and Velluma Web regressions discovered during `0.1.0-rc.4` QA and
  review (including post-Undo queued style edits, no-cookie recovery guidance, and HTML preamble injection).

## [0.1.0-rc.4] - 2026-12-15

Release builds for this candidate remain Linux x86_64; Windows desktop porting Wave 1 core groundwork is included in
source, ahead of a runnable Windows preview build in later candidates.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.4.
- Platform file operations, handle-relative opens, locks, private permissions, and atomic replacements sit behind the
  cross-platform `os` seam with initial Windows bindings (`velluma-win-os`), preparing for Windows desktop builds while
  keeping Linux behaviour intact.

### Fixed

- Confines `font_add` local file reads beneath the site root with uniform refusal handling, guards ACP Landlock install
  prefixes against shared system and home directories, and blocks `.velluma` reads and writes through the client file
  API.
- Fixes post-Undo and post-Redo races in the desktop shell: prevents edits and Extract from sending stale source digests
  or shifted element ordinals while a step or queued write settles, queues Add clicks during a step refresh, and keeps
  shortcuts such as `Ctrl+G` responsive once the source reloads.
- Chains `history::Log::standing` across Undo and Redo so overlapping undos are refused and name their blocker, and
  serializes desktop and hosted agent batch accept and undo receipt checks (`409 batch_changed`) without closing the
  active turn on a refusal.
- Hardens Qt and CEF teardown against use-after-free if CEF does not stop cleanly, retries `flock` on `EINTR`, and
  opens retained look files non-blocking with `NOFOLLOW`.
- Replaces ad-hoc HTML scanning with a shared tag scanner across `<style>`, `<link>`, `<script>`, `<body>`, and hosted
  badges; fixes `@namespace` UTF-8 and comment scanning, `@import url(...)` resolution, and CSS cascade shorthand
  ownership parity with the live DOM inspector.
- Aligns Direct and Batch MCP `after` failure fate reporting, `commit_sealed` Preview-First approval when the window is
  open, and `accept_edits` preservation counts.
- Fixes fractional zoom picker crashes, canvas guide positioning and contrast, zoom-scaled vertical spacing labels,
  multiline `<br>` caret placement, stale metadata and colour palette saves, multi-object scene stop editing, swatch
  viewport clamping, and easing cancel and revert handling.
- Hardens Velluma Web: injects the preview bridge after leading XML processing instructions and doctype preambles,
  preserves `/__p/<token>` and `/s/<slug>` prefixes on directory redirects, resolves uploads through opaque
  `.velluma-upload/` tokens without leaking server paths, rejects unportable and case- or prefix-colliding ZIP import
  entries, resolves missing `--surround` and `--surface` tokens, and preserves guest sandboxes on full accounts without
  blocking plain `/login`.

## [0.1.0-rc.3] - 2026-12-14

### Added

- `velluma mcp --tools direct`, a fixed surface of five tools (`search`, `view`, `edit`, `write` and `undo`), now the
  default launched by `plugin/` and `velluma` Connect (existing `--tools agent` connections remain recognized).
  Their schemas are fixed for the session, the server never announces a changed tool list, arguments are checked
  against a closed set of keys, and an image comes back once, beside its text. `write` takes an `after` observation
  that is checked before anything is written; a failed observation still returns the receipt.
- `velluma mcp --tools batch`, an experimental script surface of five tools (`search`, `query`, `execute`, `write` and
  `undo`) sharing the same staged-draft, single-Undo and observation engine.
- MCP `2026-07-28` protocol adapter support (`server/discover`, `_meta` protocol negotiation, and strict capability
  validation).
- Optional `recorded_at_ms` timestamps on `ReceiptEnvelope` and `HistoryEntry`, recorded on live commits, preserved
  across journal replay, and rendered in the History panel and detail view.
- A shared observation layer behind page reads: one request can ask several questions of a page, a revision check
  during capture refuses a page that changed mid-read, and what could not be measured is reported as unmeasured rather
  than left out. Evidence carries opaque `since` and continuation handles so an agent can ask only for what changed.
- Velluma Web deployment preset for one Hetzner Cloud server in the EU (CX23 or CX33), with an environment template
  and steps beside the other deployment options.
- Velluma Web opt-in waitlist mode (`VELLUMA_WEB_WAITLIST_MODE`): a join form on the home page and a limited,
  origin-checked `POST /api/waitlist`. Entries are kept in one private file on the server; the largest number of
  entries is set with `VELLUMA_WEB_WAITLIST_MAX`. The mode is off by default; then the server never touches the file
  and the join route answers `404`.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.3.
- MCP `write` and its dry runs share one planning path in every profile except `studio`. A direct write no longer
  runs adoption scans, distance marks or start shots first; the guards against rewriting a file the agent has not read
  stay.
- Preview safety: with `preview: true` (and in code mode), every tool is classified by what it does, and anything
  that would change project metadata, history or reach outside the site is refused, as is any tool the classifier does
  not know.
- Removed ceremony: the palette lock, refusals of off-system colours and fonts, the order imposed on a blank site's
  first drafts, the rule that a page must be looked at before it is edited, the brief word-count gate and tickets for
  rendered directions are gone. Typed CSS syntax checks, stale-digest checks and the refusal to impersonate a person's
  own source remain in every profile.
- The agent plugins no longer hold a turn open with Stop hooks or deny a first hand edit, and their skills are
  optional references and examples. The hooks that hold writes while edits are paused, close the window's undo turn
  when the person sends the agent a new prompt, and note a file written outside Velluma remain.
- MCP request traces record a request number, nested timing spans and the outcome of each step, never source or image
  bytes.
- The command schema and the MCP reference are refreshed for these changes.

### Fixed

- MCP `undo` with `expected_head` now checks it on the first step of a scripted undo.
- Hosted Preview-First approval now verifies previewed file digests before executing planner tools (`text`, `attr`,
  `style`, `css_rules`, `apply`, `insert`, `move`, `delete`, `page_new`, `font_add`, `grade`), rejects duplicate or
  case-folded file paths at write preview time, and re-queues a proposal if dispatch fails before reaching the workspace
  actor.
- A rewrite that policy drops no longer leaves its file marked as read.
- Accessible `.page-tools` page-delete controls in the Pages room (keyboard focusable, touch-visible, and `24×24 px`
  targets with `:focus-visible` outlines).
- Qt `MainWindow::closeEvent` hidden-widget close and Start-page site-switch linger while preserving dirty-close
  landing.

## [0.1.0-rc.2] - 2026-12-14

### Added

- Signed `v3` paid update-window entitlement verification in the desktop licence and updater layers (`entitlement2`
  capability, permanent offline validity for covered builds, `"Updates until DATE"` status, pre-download refusal for
  uncovered updates, build `released_at` sidecar carried through packaging and release signing; `FREE_TO_USE = true`
  remains active through the release candidate window).
- Measured visual diversity in MCP `directions`: linear-light OKLab area-weighted `colour_distance` and
  colour-invariant Sobel/mass `structure_distance`, vertical seam and edge-contact signals returned alongside the
  rendered desktop and phone candidate screenshots with zero extra browser renders.
- `mode: "accept_authored"` (`stylesheet`, `digest`, `dry_run`) on MCP `direction` (also exposed in `--tools agent`),
  accepting ordinary authored CSS stylesheets byte-for-byte without compulsory colour re-derivation or fixed token
  names.
- Richer bundled font metadata (`weights`, `styles`, `subsets`) and weight-balanced category mixing in MCP `fonts`.
- Grade Grouping `v2` beside frozen `v1` for touching full-bleed painted bands, plus Grade Apply creation of
  `body { font-size }` when a stylesheet omits font-size declarations.
- Shared `receipts=` batch verification across desktop and hosted Web agent endpoints, non-window source tags in
  History rows and details, `Ctrl+Y` shown in live Redo tooltips, and confirmation/toast feedback on destructive
  actions.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.2.
- Removed hardcoded cream, terracotta, and Fraunces executable examples from lean MCP discovery and cleared static
  house-uniform biases from design guides, MCP instructions, and plugin skills.
- Stop-hook enforcement treats `SPLIT_HERO` and per-section `brief.carries` as advisory rather than completion
  blockers and requires one focused critic pass on built pages instead of an automatic second pass.
- Hosted Web removes the duplicate top-bar Publish button and includes US preview hosting disclosure in the sign-in
  view.

### Fixed

- Width-switch selection recovery across replaying entrance animations, deterministic Motion `Play` under software GL
  with cancellation of pending start timers on scrub or close, and Inspector Fill label refresh after contact-sheet
  preview revert.
- Gradient edits update existing `background` shorthand without appending duplicate `background-image` declarations,
  while refusing edits overridden by winning `!important` shorthands.
- Keyboard Tab reach in History, Grade, and Review panels, 960 px contrast chip fit, sticky `"Only this one"` scope
  across its own write reload, and hosted landing starter creation writing bundled font and Open Graph assets.
- Updater replay watermark handling when refusing an uncovered release, zero-epoch `released_at` rejection, per-key
  serialization of R2 edge pointer updates against concurrent deletion races, unused asset removal on disk, lockout
  wording, hosted `history` waiting proposal reporting, and CLI `pages` help text.
- Preview-first MCP replies now report `"outcome": "waiting_for_approval"` (and `"withdrawn"` on withdrawn waiting
  edits) consistently across `font_add`, `undo`, `apply`, and all mutating tools; failed edits on files with waiting
  changes explain the active pending overlay; `direction` refuses `seed` without `ground` instead of ignoring it;
  `fonts` reads families from `font:` shorthand and keeps deterministic bundled font ordering; Grade Apply edits
  `font:` shorthand sizes in place; `style` works on empty CSS rules; crash reports record last-change time and route;
  desktop section deletes require two presses (`Esc` cancels) and asset removals announce `"Removed · Undo"`.
- Velluma Web security and reliability hardening: missing token `scope` and missing custom-domain `domain` fail closed
  (`400`), custom-domain removal uses explicit `DELETE`, hosted `preview_first` validates paths, depth, extensions,
  and Windows-hostile names at queue time, unified 16-folder depth and NFC UTF-8 path admission across write, import,
  and export (naming offending files and writing non-zero ZIP timestamps), rollback on unpublished sites no longer
  republishes them, `"Saved"` appears only after server commit with `pagehide` keepalive flush, `Ctrl+Z` is scoped to
  the current tab's own commits, idle polling is eliminated on hosted tabs, and Web modal close buttons and panel
  resize handles show visible keyboard focus rings.

## [0.1.0-rc.1] - 2026-12-12

### Added

- Look Stack in Grade now shows its empty state (`No looks stacked`) instead of hiding the section until a layer is
  added.
- Pages room styling for stale rows (`.page-row.is-stale`) and inline fetch faults (`.page-fault`).
- Velluma Web self-hosted server and Cloudflare R2 edge-worker reader (unpublished):
  immutable `.velluma-manifest.json` per release, generation-guarded `active/{slug}.json` and `domains/{host}.json`
  pointers with unpublish/deletion tombstones, bounded warm-actor admission (`503 workspace_busy`), bounded global
  ZIP export concurrency (`VELLUMA_WEB_MAX_CONCURRENT_EXPORTS`), and honest `Not live` / `Retry publish` state when
  edge sync is pending.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.1.
- `velluma mcp` accepts `site: "."` (and `"./"`) when the server serves a single site; multi-site servers still
  require naming the site.
- `execute` default wall-time limit lowered from 100 s to 30 s so a runaway script stops inside client timeouts.
- Hosted Agent Door `initialize` instructions list only hosted tools (including `more`) and omit desktop-only tools.
- `VELLUMA_WEB_HTTP_WORKERS` minimum raised from 4 to 8 so slot pools always keep a worker free.

### Fixed

- Tailwind Play CDN and other script-injected `<style>` rules on HTML pages no longer trigger an unrecoverable
  "Another program changed index.html" conflict; style edits route cleanly through a dedicated class while real
  on-disk digest changes are still refused.
- Clean window close disarms the `running-<pid>` crash marker before browser engine teardown, and crash notices show
  the newest report's timestamp so older undismissed reports are distinguishable from a fresh crash.
- Desktop MCP `history` marks waiting Preview-First writes as `waiting_for_approval` while keeping already-applied
  entries `committed`.
- Wordless, id-less twin elements with identical authored classes no longer borrow a sibling's classes on unread pages.
- Grade footer actions size to their labels so `Measuring` fits without clipping.
- Velluma Web keeps the `/__p/<token>/` prefix on IP-loopback previews, shows `Saving…` / `Saved` and guards
  `beforeunload` while writes are in flight, lays out cleanly at 400 px width, returns `413` on oversized anonymous
  requests to public `/api/auth/*` and `/api/sandbox`, returns `404` on unknown/unowned `/sites/<id>/edit` and bare
  preview/publish listener hosts, and logs redacted diagnostics on 5xx I/O and internal faults.

## [0.1.0-beta.9.0] - 2026-12-11

### Added

- `velluma mcp --tools lean`: thirteen tools in under 4,000 tokens. `find` names the tool for a task, `read` and
  `change` run any other tool, and `execute` runs a script of calls.
- `check`, `observe` and `render` take `--dev-url` (MCP `check` and `render`: `dev_url`): the page comes from the site's
  own running dev server. Only an address on this computer is taken, and only a server that runs from the site.
- Agent writes wait for the person by default. Each site has a setting, Preview first or Apply at once; a change that
  waits is reviewed, applied or discarded in the window. History names an applied change "Apply changes".
- With a window open on the site, the CLI's writes go through that window, and wait like an agent's when the person
  approves changes first. `history` and `status` answer from the window.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.9.0.
- CSS the reader does not know, and `@scope` and `@starting-style` rules, no longer make a whole stylesheet read-only.
- `find text`, `find elements` and `text` read and write a text with inline elements whole, with its tags.
- `style --select` writes to the class the selector names, the one whose rules set the property, or the only one with
  rules, and takes any CSS property.
- The scene tools and commands are marked experimental.
- `check` leaves CSS from another host out of `MOTION_NO_REDUCED`, `REVEAL_HIDES_CONTENT` and `OFF_SCALE`.
- `velluma new --starter landing` passes `velluma check --strict` with nothing to report.
- `velluma plugin` says that this version runs no plugins.

### Fixed

- A property or rule added after leftovers without a semicolon lands before them; a value that is not a colour is
  refused on a colour property.
- A second `text` op on one file in one `apply` edits the text the earlier ops left.

## [0.1.0-beta.8.8] - 2026-12-10

### Added

- `scene show` prints what plays a scene, its objects and its keys, with the numbers `--node` and `--key` take.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.8.
- `apply` takes the digest read before the batch on every op of one file. An element an earlier op removed refuses the
  batch and names that op.
- `style --selector`, `--occurrence`, `--changes` and `css --rules` are judged on each page that loads the stylesheet. A
  write is refused when nothing on any page would change; otherwise a note counts the elements that keep their value.
- `--to` and `--changes` refuse a value that is never a colour on a colour property; `border-color` takes one colour for
  each side.
- A page's stylesheet links are read through its `<base href>`.
- A scene command that repeats the value the scene has answers that nothing changed, where it was INVALID_REQUEST.
- `scene import` leaves out a model's own lights, where it refused the model.
- `scene remove` takes away a scene whose canvas or file a hand edit broke, and keeps files another source still loads.
- `undo` reaches a change of several files under later edits to other bytes; `undo --since` refuses a position no history
  had.
- A brief text over 400 characters is refused with its length.

### Fixed

- `check` counts every small target, where it stopped at 25.
- `scene --dry-run` says that nothing is written.

## [0.1.0-beta.8.7] - 2026-12-09

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.7.
- `style --selector`, `--occurrence`, `css --rules` and `style --changes` refuse an edit that a later rule of the same
  weight, or an `@scope` rule holding the element, would beat; an `@container` rule that may win is named.
- `style --new-class` lands the class in a sheet that comes after the page's own `<style>`; a `<style media>` block is
  not edited for the screen.
- `check --code` counts only the findings it shows, and `--strict` fails only on those; `check` reports
  `SCENE_NOT_DRAWN` and `SCENE_NO_POSTER`.
- `undo --last` after an out-of-order undo takes the change History offers; `undo --since ""` is refused.
- `scene surface` and `scene rig` take their flags; a zero or out-of-range scale is refused; a node that lists itself as a
  child is refused.

## [0.1.0-beta.8.6] - 2026-12-06

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.6.
- `style --width` and `css --rules` refuse a rule that an existing rule outranks, counting rules without a media
  condition, `!important` rules and a later sheet's rule of the same selector.
- `style` refuses a gradient its reader cannot read and an opacity outside 0 to 1 on every target, as `css --rules`
  does; `motion record` refuses an opacity outside 0 to 1 and a load or view recording that ends hidden.
- `ungroup` refuses a container that carries an id, naming the id and the links to it.
- `snapshot delete` plans until `--yes`; MCP `snapshot_delete` plans unless `dry_run` is false.
- `inspect` places an element without its own id by its rank among rendered twins, or refuses.
- `history --json` names no next undo for a receipt that `undo --last` refuses.
- `recover` prints what it set aside, and a refusal whole, in text output.

## [0.1.0-beta.8.5] - 2026-12-05

### Added

- A read-only `logs` tool reads the window's recent log records (`all` lists 126 tools, `agent` 32).
- `history --json` marks each receipt `undoable`.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.5. There is no beta.8.4.
- An `.html` file with text and no markup is not a source, so it no longer blocks a site-wide read.
- `place` reads a container's layout past a rule that may only hide it, such as `[hidden] { display: none }`.
- `apply` over MCP answers with the `applied`, `ops` and `dry_run` fields its output schema declares.

## [0.1.0-beta.8.3] - 2026-12-04

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.3; only its version field changed.
- Velluma is free to use during the beta: `license` and `license trial` answer that no key or trial is needed.
- `attr` accepts any value HTML allows and the class names `style` takes; `explain` decides more pseudo-classes from
  the source.
## [0.1.0-beta.8.2] - 2026-12-04

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.2 (`all` lists 125 tools, `agent` 31).
- `write` states its 1 to 64 file cap in its schema. An omitted `dry_run` plans for a tool that plans by default,
  `grade` included. Each exit code has one meaning.
- When opening a site settles a save that an earlier run left unfinished, the command says so: the CLI on stderr, and
  an MCP answer leads its text with the note and carries it in a `system` field, refusals included.
- `recover` names each file whose permissions changed while a save was unfinished, with the `chmod` that puts them
  back; its JSON carries the same step as `moved`.
- A tag that repeats an attribute keeps the first, as a browser does, so the elements after it are found again; an edit
  of the repeated attribute is refused with its line.
- A write to a stylesheet holding CSS the reader cannot read names the line where it starts and how to clear it.
- Refusals from the CLI and MCP name their cause and a step that changes the outcome; a request the CLI cannot read
  points at `velluma help all`.
- `explain` reads escaped class and id selectors, drops a rule or an `:is()` arm with a pseudo-class the browser does
  not know, and answers for a page nobody has touched: hover is false, and focus stays open where an `autofocus`
  control, an open dialog or a popover may hold it.
- `check` reads bound actions (`:action`, `hx-post`, `@submit`, `wire:submit`) and htmx buttons as a form's
  destination; a button with no address no longer counts as one.
- `autofix` groups its fixes by the rule the engine reads, never prints a failing contrast as the required ratio, and
  says what the re-check found and what to run next when it takes a write back.

## [0.1.0-beta.8.1] - 2026-12-03

### Added

- `autofix` in the `all` and `agent` tool lists (125 and 31 tools) and as `velluma autofix`: the contrast, tap-target
  and sideways-overflow findings of `check` become CSS changes, saved as one change with one receipt. Each fix names
  the rule, its file and line, and the value before and after; what was not fixed comes with its reason. A cap the
  author set, such as `max-width`, is never widened. `--dry-run` plans without writing.
- `velluma recover` lists the copies a refused save kept, with each copy's path, what it holds and what to do.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.1.
- `check` no longer flags a form sent by htmx, Alpine, Vue or a `formaction` button as sending nowhere.
- `explain` computes modern colour notations as the browser does, reads nested rules and drops invalid rules.
- The MCP server answers one call at a time; a call sent during a long write waits for it.

## [0.1.0-beta.8] - 2026-12-02

### Added

- `directions` in the `all` and `agent` tool lists (124 and 30 tools): three candidate first screens rendered to
  choose from. On an empty site `page_new` waits until all three have rendered.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.8.
- Renders default to 390, 768 and 1440 wide.
- `velluma mcp` and `velluma hook` list every profile and event in their help, and refuse a page given where a site
  belongs.
- `check` reads numbered steps across sections and three-part fact rows, and on a site with no HTML page checks the
  home page `pages` lists.

## [0.1.0-beta.7.2] - 2026-11-30

### Added

- `redo` in the `agent` tool list (29 tools).
- `insert` takes `kind: heading` with a level from 1 to 6.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.7.2.
- `duplicate` works on plain HTML, with undo.
- `find_text` answers in pages (`limit`, `after`) instead of every object of the page.

## [0.1.0-beta.7.1] - 2026-11-29

### Added

- `apply` in the `all` and `agent` tool lists (123 and 28 tools): up to 64 edits (insert, text, attribute, CSS rules,
  move) in one call, each seeing the ones before it, with one receipt and one undo. An insert can name its new
  element for the edits after it.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.7.1.
- An edit by selector to a file that changed since the session read it is refused.
- On an empty folder, `add` and `look_apply` create the page and its stylesheet; the one refusal on the way asks for
  the site's direction.
- `design` can take an `@import` off a stylesheet.
- Command help lists only the options a command accepts.
- `check` says when a page has no title, no description or no current link in its menu, and names the fix. It names a
  font it could not fetch offline instead of reporting a default font.

## [0.1.0-beta.7] - 2026-11-28

### Added

- `references` in the `all` list (122 tools): up to five trusted pages kept as references, each measured into its
  system (type scale, pairing, grid, density, colour). `distance` sets a page against each.
- `brief` takes `carries`: which part of the direction each section of a built page carries.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.7.
- `brief` holds the site's register beside its voice, and asks for the register before the direction.
- `font_add` with `source: local` imports a .woff2, .woff, .ttf or .otf file from an absolute path, at most 16 MB,
  into `fonts/<family>/`; a relative path names a file already in the site.
- `find_css` pages by 40 rules and 9,000 bytes of rows.
- `check` leaves out the browser's own `/favicon.ico` request when no element links an icon, and a failed asset row
  names its URL.
- `layout` and `size` without `--yes` end with "Nothing saved: this was a plan. Run it again with --yes to write it."

## [0.1.0-beta.6] - 2026-11-27

### Changed

- The command schema is captured from Velluma 0.1.0-beta.6 (`all` lists 121 tools); only its version field changed.
- `write` refuses an argument it does not know and names the ones it takes, before it reads or writes anything.
- The CLI and MCP reference lists the `agent` profile as Velluma serves it: 26 tools, `look` and `write` among them,
  and `more`.

## [0.1.0-beta.5] - 2026-11-26

### Added

- `look` in the `all` and `agent` tool lists: phone and desktop crops of a page or section, with its hierarchy, style
  owners, failed checks and the element and page digest the edit tools take.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.5 (`all` lists 121 tools).
- The `agent` list carries `look` in place of `find_elements`, which stays in `all` and runs through `more`.
- The website build, edit and restyle skills and the website critic start from `look` and check the result with it.
- The CLI and MCP reference describes the command surface only.

## [0.1.0-beta.2] - 2026-11-22

### Added

- First public release, for Velluma 0.1.0-beta.2: the agent plugins for Claude Code and Codex, the command schema
  (`schema/command/v0`: the agent, all and studio tool lists and the protocol), the MCP and CLI reference, and two
  example sites.
