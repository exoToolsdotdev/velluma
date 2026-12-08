# Changelog

Changes to this repository's contents, by Velluma version. The format follows Keep a Changelog 1.1.0. Versions follow
Semantic Versioning 2.0.0; the command schema keeps its own major version in its path (`schema/command/v0`).

## [Unreleased]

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
