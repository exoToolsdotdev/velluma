# CLI and MCP surface

Both are adapters over the five host calls (query, plan, stage, commit, undo). Neither holds editing
logic. Schemas and JSON shapes are generated from the engine; this file fixes names, flow and exit codes only.

## Targets across invocations

A CLI call is one process, so a ref dies with it (a ref cannot survive a new snapshot,
because offsets are reused). The CLI addresses a CSS declaration by file, selector and property, and resolves it on every
call:

- `--file <path>` relative to the site root, `--selector '<exact authored spelling>'`, `--property <exact spelling>`;
- `--digest <sha256>` of that document, taken from the `find` output; a changed document refuses with
  `READ_DEPENDENCY_CHANGED` before any rebinding and names the file;
  `surface`, `composition`, `place`, `props` and `component` take the revision (`--digest`, or `--expect` on the last two) whenever
  they write to an element by number, and refuse without it; a `--dry-run` preview may go without;
- `--occurrence <k>`, one-based in source order, only when several declarations match. Without it, two or more matches
  refuse and list the candidates; resolution never picks the first. Zero is a usage error.
HTML text is addressed by path, exact source digest and element ordinal. Text edits may add an expected-text
guard. `find text` and `text --element` resolve through the engine. Insertion has a separate command and
MCP tool. JSX, Astro, Vue and Svelte expose their own supported facts and guarded text operations.
The MCP server is one long-lived process, so it may return host-issued refs that stay valid until the snapshot changes;
a stale ref refuses the same way.

A retry with the same `--operation-id` returns the stored result before any source guard or rebinding, so a retry
after a lost reply never refuses `READ_DEPENDENCY_CHANGED` on the change it already made.

## Commands

`velluma` with no words opens the app on its start screen; `velluma <folder>` opens it on that folder, like `code .`. A
command name always wins, so `velluma pages` is the command and `velluma ./pages` opens a folder. The prompt returns at
once: the app runs detached and its output goes to `$XDG_STATE_HOME/velluma/app.log` (default: the user's state folder).
When that file cannot be written the command says so in one line, with the path and the reason, and the app opens without
a log. When an app fails within 800 ms, the command prints the last five lines it wrote, with the path of the log it
keeps, and exits 1. Starting the app needs `DISPLAY` or `WAYLAND_DISPLAY`.

A command is one word (`pages`) or a noun and a verb (`page new`), as `gh pr create` reads. A command never names a file
format: `text`, `attr`, `insert`, `duplicate`, `delete`, `move`, `group`, `ungroup` and `find elements` read the format
from the `--file` extension, and a format with no such operation answers with a line naming the file and the next action.
`style` picks its edit by which target flag is present (`--selector`, `--element`, `--block`, `--rules`, `--changes` or
`--edits`) and refuses two at once. The `<site>` of every command is optional and defaults to the current folder, so
`cd mysite; velluma pages` works; a positional still names a site, as in `velluma pages ../mysite`. `velluma <noun>`
alone, or with an unknown verb, lists that noun's verbs and exits 3; `velluma <noun> --help` lists them and exits 0. A
mistyped command names the nearest real one. `velluma --help` is the short page, under Start, Build by intent, See and
More; `velluma help all` lists every command under Open, Pages, Text, Style, Elements, Assets, Design, Publish, History
and Other; `velluma <command> --help` shows that command only.

MCP rule: a tool that writes across many files or removes a file plans unless `dry_run` is false; a tool that writes one element in one file keeps its own default. `write` is the exception: it takes 1 to 64 files, writes them as one change at once, and `undo` takes that change back. The CLI commits unless `--dry-run`, as the table shows.

MCP answers are smaller than the engine's. `find_elements` on an HTML, JSX, TSX, Astro, Vue or Svelte file answers a header line (`file`, `digest`, `total`, `returned`, `next` and `undecided` when they apply) and one tab-separated line per element: number, tag with `#id` and `.classes`, a short label, source line. A component file's row also names its `text_node` numbers, which `text` takes; a Markdown file answers its blocks as the engine gives them, without filters. It takes `kind` (heading, text, link, image, section, button, form), `select` (a CSS selector, matched as `--select` is), `text` (case-insensitive substring), `limit` and `after` (the `next` handle, with the same filters); a cut is never silent, and element numbers stay the file's own. A committed write answers `receipt_id`, `operation_id`, `result`, `commit_status` (`applied` or `unchanged`), `files` (each changed file with its new digest), `inverse_available`, `effect` and any `warnings` or `not_changed`; the read set, patches and context stay in the journal. `effect` is `not_checked`, `unchanged` for a valid no-op, or `no_intended_consumers` when a token write changed tokens that the site's source never reads (named in `unread_tokens`; claimed only when the scan covered every source file). Grade and direction writes add `axes`, the changes per axis, and `no_change`, the axes that changed nothing. `history` takes an optional `receipt` id and answers that entry alone. Setting `VELLUMA_MCP_TRACE` to a file path appends one row per call (tool, profile, byte sizes, image sizes, milliseconds, error, repeated call) and never an argument value.

Copy style and paste style (Ctrl+Alt+C and Ctrl+Alt+V in the window) have no CLI or MCP command yet. A `style-copy` read and a `style-paste` write need one typed multi-declaration element edit in the engine contract, and paste must carry the media and state scope of what was copied; until that contract lands, the window is the only route.

Planned by default over many files: page rename and delete, fragment edit, asset remove, batch style, recolor, grade adopt, token create, edit design, font add (a font file and its stylesheet), apply CSS edits, edit values, batch JSX, edit keyframes, edit component prop, look apply, compose, and the style object writes (create, apply, fork, detach, merge and state). The MCP style object tools plan unless `dry_run` is false.

Keep their own default, because each writes one file: create page, page duplicate, link retarget, create style rule, insert declaration, set declaration, set rule declaration, set HTML attribute, edit (CSS), edit text, delete, move, ungroup, group and insert element, insert block, insert JSX element, the JSX, Astro, Vue and Svelte text and attribute edits, duplicate, delete, move, wrap and unwrap JSX elements.

| Command | Host calls | Result |
| --- | --- | --- |
| `velluma info` | platform admission, query | project id, root, writer profile, capabilities (what this platform can save) |
| `velluma new <dir> [--starter blank\|landing\|vite-react]` | none; writes the folder directly. MCP `new` plans unless `dry_run` is false | the new folder and its files, or a refusal naming the path and the next action |
| `velluma find css --file F [--selector S] [--property P]` | query | declarations with locator, line, value, document digest |
| `velluma find text --file F` | query | plain-text leaf elements with locator and digest; mixed markup is listed as refused. In beta.2, Astro listing numbers include text containing an expression. Re-run find before reusing a beta.1 listing number. Saved static-text locators keep their meaning |
| `velluma find elements --file F` | query | the elements of one file with their ordinals, locators, id, class, first text words and the file digest; `--json` answers one `{"file":F,"digest":D,"elements":[...]}` line, the digest once and not on the rows; the engine is chosen from the extension (HTML, JSX and TSX, Astro, Vue, Svelte) |
| `velluma find token-coverage --file F` | query | whether one source has complete CSS variable-consumer coverage |
| `velluma find keyframes` | query | the `@keyframes` blocks of the project |
| `velluma find similar --file F --element N` | query | elements like one element, in every markup file |
| `velluma find components` | query | the components, their props and their uses, and the plain HTML components with the values that differ between copies |
| `velluma find component-of --file F (--element N \| --component NAME)` | query | the component an element belongs to, or a component's uses |
| `velluma text --file F (--element N \| --select CSS \| --text-node N \| --block N) --digest D --to TEXT [--expect-text OLD]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest; `--select` names an HTML element by a CSS selector that must match exactly one element; the target flag is the one the file's format uses (`--element` or `--select` HTML, `--text-node` JSX, Astro, Vue, Svelte, `--block` Markdown); `--json` answers `"digests":{"<file>":"<digest>"}` for each changed file |
| `velluma frontmatter --file F --key K --digest D --to TEXT` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma attr --file F --element N --digest D --name A --to VALUE` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest; HTML takes `src`, `alt`, `href`, `id` or `content`; JSX, Astro, Vue and Svelte take `href` or `alt` |
| `velluma style --file F --selector S --digest D --property P --to V [--occurrence K]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma style --file F --selector S --rule [--conditions JSON] --digest D --property P --to V` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma style --file F --element N --digest D --property P --to V [--width PX \| --state S]` | plan only; stage and commit with `--yes`; the value goes to the rule that sets it now, or to a class of the element (a utility on a Tailwind site); with `--width`, a rule that begins at that width or ends at a wider one (`@media (max-width: 768px)` for 390) takes it where it stands, and any other keeps its value below that width; a rule that would still win is a refusal that names it; a rule that styles several elements refuses without `--yes` | the plan, or the receipt id and new digest; with `--yes`, how many elements and files a shared rule reaches |
| `velluma style --file F --element N --digest D --new-class NAME --property P --to V` | plan, stage, commit unless `--dry-run`; the rule goes to the last `.css` the page links, or to a `<style>` of the page when it links none; a rule that would still win is a refusal that names it | the plan, or the receipt id and new digest |
| `velluma style --file F --block N [--style-element N] --digest D --property P --to V [--add]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma style --rules JSON --property P --to V` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma style --changes JSON` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma style --edits JSON --inventory JSON` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma layout --file F --element N --digest D --kind stack\|grid\|block [--axis row\|column] [--wrap] [--gap V] [--row-gap V] [--column-gap V] [--padding V] [--justify J] [--align A] [--tracks T] [--areas T] [--class NAME] [--width PX \| --state S]` | plan only; stage and commit with `--yes`; a no-op says so and writes nothing; a classless element is named from its heading, text or id (`three-reasons`, `three-reasons-grid`) unless `--class` gives a kebab-case name | the plan, or the receipt id and new digest |
| `velluma size --file F --element N --digest D --axis width\|height --mode fixed\|hug\|fill [--value V] [--min V] [--max V] [--class NAME] [--width PX \| --state S]` | plan only; stage and commit with `--yes`; names a classless element the way `layout` does; refuses with a reason when the parent's layout cannot be proven or cannot honour the mode | the plan, or the receipt id and new digest |
| `velluma intent --file F --element N` | read only | JSON: layout kind, axis, wrap, gap, padding, alignment and tracks as authored with a certainty per field, and each direct child's sizing |
| `velluma insert --file F --element N --digest D --placement P (--kind K \| --tree JSON [--css JSON])` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma duplicate --file F --element N --digest D` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma delete --file F --element N --digest D` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma move --file F --element N --digest D (--before N \| --after N \| --into N [--at-start] \| --inside-first N \| --inside-last N)` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma group --file F --elements N,N --digest D (--container TAG \| --tag TAG)` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma ungroup --file F --element N --digest D` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma batch --action duplicate \| delete \| move --targets FILE:DIGEST:N,...` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma props --action ACTION --name PROP --file F [--element N --expect D] [--to V [--kind string\|number\|boolean]] [--type text\|bool\|number\|enum --default V --values a,b]` | plan, stage, commit unless `--dry-run` | with `--element`, `--expect` is the revision `find elements` (HTML) or `find component-of` printed, and a write without it is refused; `set` and `set_all` write `--to` as a string literal unless `--kind` names another form; on a plain HTML page only `--action set --element N --expect D --name P --to V`, which sets one parameter of one copy, and `--name variant --to CLASS` with `--action set` or `remove`, which adds or removes a class token after the base class on the root of one copy; the plan, or the receipt id and new digest |
| `velluma undo <receipt-id> \| --last` | query, undo | the undo receipt |
| `velluma redo <receipt-id> \| --last [--dry-run] [--yes]` | query, undo | the redo receipt; the receipt is an Undo of odd depth (a change or a Redo is refused, naming `velluma undo`), and a later edit or a changed file refuses |
| `velluma status [<operation-id>]` | query (OperationOutcome) | NotRecorded, Staged, InProgress, RecoveryNeeded or the terminal result; pending recovery |
| `velluma recover [--yes]` | canvas `recovery`, then `recovery-run` with `--yes`; MCP `recover` with `yes` | each unfinished operation of the save history with its state and what opening does; with `--yes` the writer opens the history and the rows say how each ended; exit 2 when it stays blocked. `kept` lists each refused save that kept copies, one row per page: `operation`, `pages`, `document` (the page's index in a multi-page operation, else null), `refusal` (its code), `copies` (each `path` and what it `holds`: `original`, `intended`, `other`, `removed` or `unreadable`; a copy a removal took out of the site also carries `from`, the name it came from, `site`, and `cause`, `mode`, `size` or `other` when it holds `unreadable`, else null) and `next`; `[]` when none. Listing them writes nothing |
| `velluma private [--restore] [--yes]` | none; the CLI and the window's refusal, never MCP | the site's folders that other members of their group can change, with their bits before and after; with `--yes` the group's write bit is taken from each and the old bits are kept in the site's state folder; `--restore --yes` gives them back. On Windows, the site's files and folders that other accounts can change, each account with what it can do before and after (`change`, `read` or `nothing`), and the folders above the site that other accounts could replace, `.git` included; what belongs to another account, a file with a second name and `node_modules` are named and left as they are; with `--yes` each account's write is taken and what it can read stays, the owner keeps the write it had through a group in an entry of its own, the site folder stops inheriting only when the write came from the folder above, and the old permissions are kept in the site's state folder before any changes, and a record Velluma cannot use is kept beside it under another name; `--restore --yes` gives back each file and folder still as the change left it, and keeps the rest in the record |
| `velluma make-site <folder> [--yes]` | none; the CLI, and the window's "Make … the site" button, never MCP | the registered sites that overlap the folder, one holding it or held by it; with `--yes` the folder becomes the site and their save histories are set aside, never deleted |
| `velluma recover --release <site\|pool-id> [--yes]` | none; the CLI only | the recovery storage of a site no longer edited: its folder, its site and whether an operation is unfinished; with `--yes` it is deleted with the site's undo history, unless it is open in a window or holds an unfinished operation |
| `velluma history` | query | committed receipts, newest first; then a `Kept copies:` line for each refused save that kept copies, as `recover` lists them |
| `velluma render [--page index.html] [--dev-url URL] [--width 1440] [--height 900] [--full-page] [--controls LIST] --out FILE.png` | none; runs `velluma-app --render`, writes only the PNG | the PNG path and its size; says when a full page was cut at 12000 px. `--controls` names the determinism switches (`fonts`, `animation`, `network`, `software`, `all` or `none`); with none named, fonts are loaded and every animation is held at one time, and `--controls none` renders as before that default |
| `velluma explain --file F --element N --property P [--width W] [--state S] [--context JSON]` | engine facts: the file's element projection and CSS declarations, MCP `explain` | one JSON line: the matching rules in cascade order with file, line and condition, the winner, set here, inherited or unset, what it overrides, and what could not be matched (`partial`) |
| `velluma observe [--page P] [--dev-url URL] [--widths 390,768,1280] [--selector S \| --file F --element N]` | none; runs `velluma-app --observe` with a fixed read-only extraction, MCP `observe` | one JSON line: per width the viewport, the document's scroll size, and per element a box and a named set of computed properties, with the source element and line when matched |
| `velluma check [--page P] [--dev-url URL] [--widths 390,768,1280] [--strict] [--code C,...]` | engine facts for the source codes, then the same window for the measured ones, MCP `check` | one JSON line of typed findings (code, element, file, line, measured numbers, next action); exit 0 with findings, nonzero only when it cannot run, or with `--strict` and an error or warning or a check not measured |
| `velluma autofix --dry-run [--page P] [--width 390,768,1440] [--code C,...]` | the same window as `check`, for the measure; no MCP tool | one JSON line: each change it would make (code, element, the rule's file and line, value before and after), what has no fix and why, what would still fail, and in `not_written` why nothing is saved. Without `--dry-run` it is refused: it measures one page, and the rule it changes can style others |
| `velluma snapshots` | canvas `snapshots` | snapshots oldest first with file count and bytes; damaged manifests |
| `velluma project export [site] --out FILE` | local host | write the site's History, snapshots and publish settings to a progress bundle |
| `velluma project import FILE [--to site] [--replace]` | local host | bring progress into an existing site folder; `--replace` keeps the previous progress aside |
| `velluma snapshot save <name>` | canvas `snapshot-create` | the saved name, file count, bytes; skipped paths with their reason |
| `velluma snapshot compare <name> [--with <other>]` | canvas `snapshot-compare` | added, removed and changed files; changed text as `+added -removed` |
| `velluma snapshot restore <name> [--dry-run] [--yes]` | canvas `snapshot-restore-propose`, then `proposal-apply` | the files a restore changes; with `--yes`, one History entry that Undo reverses |
| `velluma snapshot delete <name> [--dry-run] [--yes]` | canvas `snapshot-delete` | without `--yes`, the plan: the name and file count, nothing deleted; with `--yes`, the deleted name and file count; a damaged manifest of that name is deleted too |
| `velluma page new --route R [--format F] [--title T] [--nav FILE#N]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma page new --file F --contents HTML` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma page copy --from R --to R` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma page rename --from R --to R` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma page delete --route R [--retarget R]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma pages` | query | every page with route, file, format and title |
| `velluma links [--broken] [--file F]` | query | static links in and out of each page |
| `velluma link set --file F --element N [--digest D] [--attr A] --to ADDRESS` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma repeated` | query | shared fragments of the plain HTML pages, with the pages that hold each one |
| `velluma repeated edit --file F --element N (--source HTML \| --to T \| --name N --value V)` | plan, stage, commit unless `--dry-run` | the plan with its `edited` and `skipped` copies, or the receipt id and new digest |
| `velluma component extract --file F --element N --name C` | plan; stage and commit with `--yes` | in a component file, the plan with the new file and the source edit; on a plain HTML page, the plan that writes `data-component` on every copy of the structure, with the `parameters` that differ; the receipt id and new digest with `--yes` |
| `velluma component use --name C --file F --element N --expect D --placement before\|after\|first-child\|last-child` | plan, stage, commit unless `--dry-run` | a copy of a plain HTML component placed against the element, or the receipt id and new digest |
| `velluma component slot-add --file F --element N --expect D --name S` | plan, stage, commit unless `--dry-run` | marks the element `data-slot` on every copy of the component; each copy keeps its own inner markup |
| `velluma component slot-set --file F --element N --expect D --name S --source HTML` | plan, stage, commit unless `--dry-run` | the inner markup of one copy's slot, checked as well-formed HTML |
| `velluma component reset --file F --element N --expect D --name P` | plan, stage, commit unless `--dry-run` | one copy's parameter or slot put back to the first copy's value |
| `velluma component where-used --name C` | query | every use with file and line: the copies of a plain HTML component and the uses of a code component of that name |
| `velluma assets` | query | the project's assets |
| `velluma asset add --name N --source PATH` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma asset replace --path P --source PATH --yes` | plans; with `--yes`, plan, stage, commit | the plan, or the receipt id and new digest |
| `velluma asset optimize --path P` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma asset crop --path P --x N --y N --width N --height N [--file F --element N --digest D]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma asset resize --path P --width N [--file F --element N --digest D]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma asset responsive --path P --file F --element N [--digest D] [--sizes VALUE]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma asset remove --path P` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma colors` | query | the colors the project uses |
| `velluma recolor --from COLOR --to COLOR` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma tokens` | query | the design tokens |
| `velluma token new --tokens JSON` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest; one receipt for a scale |
| `velluma token mode --name N (--selector S \| --condition C) --tokens JSON` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id; declared tokens redefined in one block |
| `velluma blocks` | none; reads the catalogue the window reads | every block with its group and the named copy slots it fills |
| `velluma looks` | none; reads the catalogue the window reads | every look with its fonts and tokens |
| `velluma guide` | none; reads the guides built into Velluma | the kinds of site it has a guide for, or with a kind the direction, conventions and quality bar to follow before the first file |
| `velluma add --block ID [--file F] [--into N] [--src PATH] [--copy JSON]` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; the block is the last child of `--into`, else of the page's `main`, as `insert --tree` writes it. A page with no stylesheet gets the root `styles.css`, linked, in the same receipt; a Tailwind site gets utility classes. An unknown block lists the valid names |
| `velluma grade adopt [--apply]` | query, plan, stage, commit with `--apply` | the report line (tokens created and reused, uses replaced per kind, what was left and why, coverage), then the plan or the receipt id; every literal that a token already holds exactly, or a new token can hold, becomes `var(--token)`, an alpha colour becomes `rgb(from var(--token) r g b / A)`; all in one receipt. Left in place: `hsl()`, `oklch()` and fractional `rgb()` colours, values with `var()`, `!important` declarations, and files not proven to load the token's stylesheet |
| `velluma grade show [--scope S]` | query | With a scope, the report includes the matching element and HTML page counts. It describes the site's design system including palette colours with their roles, type sizes and the estimated scale, spacing, radii, shadows, durations and easings, and how much of it is held in tokens |
| `velluma grade colour\|type\|space\|shape\|motion [--<setting> V]... [--apply]` | query, plan, stage, commit with `--apply` | the report line, then the plan or the receipt id; every value of that kind moves together in one receipt. colour: `--hue --temperature --saturation --contrast --brand --role`; type: `--base --ratio --display --text`; space: `--density`; shape: `--radius --radius-px --shadow`; motion: `--speed --easing --distance`. MCP: one `grade` tool with `axis` |
| `velluma grade colour\|type\|space\|shape\|motion --off [--apply]` | query, plan, stage, commit with `--apply` | brings back the values from before the grades of that kind, one receipt; a value changed after the grade stays and is named. The earlier values are kept on the computer that made the grade. MCP: `grade` with `axis` and `off` |
| `velluma grade colour --scope S [--ground HEX] [--tint N] [--<setting> V]... [--apply]` | plan, commit with `--apply` | Use `surface:inverse` for sections on that surface or `selector:#hero` for a part. The plan reports contrast for text inside matching HTML elements. With no matches it can still save the layer, with no measured pairs. Apply adds one Grade layer. The MCP `grade` tool takes `scope` on `show` and `colour`. |
| `velluma look apply --name ID` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; the look's tokens set where they are declared and added to `:root` otherwise, its fonts imported once, all in one receipt |
| `velluma compose --brief JSON [--file F]` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id. The brief is `{"name","purpose","look","sections":[{"block","copy":{SLOT:TEXT},"links":{SLOT:ADDRESS},"id"}],"description","lang"}`; the look, the title, description and `lang` of the head and every section are one receipt with one Undo, a stylesheet created for a page with none included. A slot left out gets neutral words from `name` and `purpose`; the caller's own model writes the copy. A `#anchor` link names a section `id`; a call to action with no address links to the next section that has an id, and every other link still at `#` is listed in `unlinked`. A description meta the page already has is updated in the same receipt. HTML, JSX, Astro, Vue and Svelte pages take the sections and the look; a page without a head lists the fields it could not set in `not_set`. An unknown block, look or slot is refused before anything is written, with the valid names listed |
| `velluma motion list` | none | the site's motion: each moving rule with its trigger (`load`, `view`, `scroll`, `state:hover`, `change`), keyframes and whether a reduced-motion rule covers it, every `@keyframes` block, and how many animations have no reduced-motion rule |
| `velluma motion transition --file F --element N --digest D --property P[,P] --duration T [--easing E] [--delay T] [--width PX \| --state S]` | query, plan, stage, commit with `--yes` | the plan, or the receipt id; `transition-*` declarations on the element's class rule (a class is added when it has none), merged into any list the rule already has so earlier properties keep their durations (a `transition` shorthand on the rule refuses with its line), scoped to a screen or a state like `style`, and a `prefers-reduced-motion: reduce` rule with `transition: none` |
| `velluma motion enter --file F --element N --digest D --effect fade\|rise\|scale\|slide-left\|slide-right [--duration T] [--delay T] [--stagger T]` | query, plan, stage, commit with `--yes` | the plan, or the receipt id; an on-scroll entrance from scroll-driven CSS only: `animation-timeline: view()` and `animation-range: entry A% entry B%` inside `@supports (animation-timeline: view())`, one shared `@keyframes velluma-<effect>` created once, and a reduced-motion rule with `animation: none`. Outside `@supports` nothing is hidden. Time maps to the entry range at one millisecond per tenth of a percent. `--stagger` puts the effect on each child of the element with its start moved by that step. The receipt is one file transaction when the keyframes block is new |
| `velluma motion scroll --file F --element N --digest D --property transform\|opacity --from V --to V [--timeline view\|scroll]` | query, plan, stage, commit with `--yes` | the plan, or the receipt id; parallax and progress on the same mechanism, with a block named by its values so equal effects share it |
| `velluma motion hover --file F --element N --digest D (--lift \| --scale V \| --tint V)` | query, plan, stage, commit with `--yes` | the plan, or the receipt id; `:hover` and `:focus-visible` rules, the transition that eases them on the base rule, and a reduced-motion rule |
| `velluma motion toggle --file F --digest D --trigger N --target N` | query, plan, stage, commit with `--yes` | the plan, or the receipt id; `popovertarget` on a `<button>` and `popover` on the target, which must already have an id. A `<details>` is refused as already native, and so is a trigger that is not a button or an input. HTML pages only |
| `velluma motion record --file F --element N --digest D --on load\|view\|scroll\|hover\|click\|cursor --at PERCENT --property P --to V` | query, plan, stage, commit with `--yes` | the plan, or the receipt id; one keyframe stop at the playhead in the element's own `@keyframes` block for that trigger, the rule that drives it and a reduced-motion rule. `--source N` names the ancestor whose view, hover or click drives it; `--stagger T` puts it on the children |
| `velluma token scale --kind type\|space --base N ... [--names match\|up-down]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id; a type or space scale as tokens, one receipt. When the site already has a ladder of size names (`--type-sm`, `--type-base`, `--type-lg` ...) the values go to those names in size order and only the steps with no name are added in the same naming; the report lists the mapping. `--names up-down` forces `--type-up-1` style names |
| `velluma css --rules JSON --file F --digest D` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; many rules in one Undo. Each item is `{"selector","declarations":{PROPERTY:VALUE},"conditions":[...]}`. A rule that exists under the same conditions has its declarations set or added; a new rule is added after its base |
| `velluma seo check [--file F]` | query | JSON: every page's search and social fields (title, description, canonical, robots and the `googlebot` and `bingbot` metas, language, author, keywords, theme colour, referrer, rating, Open Graph with its site name, locale and image alt and size, Twitter card with its site, creator and image alt, and the Google, Bing, Yandex and Pinterest verification metas), each with its value and state (`literal`, `absent`, `unknown`, `dynamic` or `duplicate`) and line; the robots directives each robots meta states, read into `index`, `follow`, the flags, the snippet and preview limits and `unavailable_after`; the `hreflang` alternates and RSS or Atom feeds, each list with its rows, lines and state; whether the head is editable, or why not with the file, line and the layout or call detected; JSON-LD blocks with their text and status; the social image with its file and format; titles, descriptions and canonicals pages share; `robots.txt` with its groups and `Sitemap` lines when it can be rewritten, `sitemap.xml` and `llms.txt`, each with path, digest, content and the origin the site's files prove; each page's heading outline (level, text and line, and whether components may add headings); and the search findings, the heading ones included |
| `velluma seo set --file F --digest D --fields JSON` or `--pages JSON` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; head fields set or removed (`null`) on one page or several as one transaction with one Undo, as minimal guarded edits. Refused for a head that a layout, a metadata export or a run-time call writes, and for a field that is computed, doubled or may come from a component in the head |
| `velluma seo jsonld --file F --digest D --edit JSON` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; one `<script type="application/ld+json">` block added, replaced or removed, from a preset (`Organization`, `LocalBusiness`, `Article`, `Product`, `WebSite`, `WebPage`, `BreadcrumbList`, `FAQPage`, `Event`, `Person`, `SoftwareApplication`; list presets take `items`) or raw JSON. A preset missing what Google requires of it is refused with the property to add. Raw JSON that is not strict, that is not an object or an array, or that holds `</script`, `<script` or `<!--`, is refused with its line and column; JSON-LD is written in HTML and Astro heads |
| `velluma seo links --file F --digest D [--hreflang JSON] [--feeds JSON]` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; the page's `hreflang` alternates (`x-default` included) or its RSS and Atom feed links, each list given whole: rows kept are edited in place, rows left out are removed, new rows follow the last. Refused for a language tag Google does not read, an `hreflang` named twice, and a list a component or an expression may write |
| `velluma seo robots [--digest D] --preset P`, `--groups JSON`, `--sitemaps JSON`, `--sitemap URL` or `--text T` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; `robots.txt` in the served root (the site root, `public/` or `static/`), created when absent. Presets: `open`, `search_not_training`, `strict_ai_opt_out`, `block_all`. `--preset` allows or refuses the crawlers it names and keeps every rule for a path and every other crawler; `--groups` (agents, allow and disallow rules, `Crawl-delay`) replaces the crawler groups. Both keep the comments above the first group and the `Sitemap` lines; both are refused, with the line, for a file whose groups hold a comment, a line Velluma does not read or a second `Crawl-delay`. `--sitemap` and `--sitemaps` change only `Sitemap` lines, and `--text` replaces the whole file. An absent file is never created empty |
| `velluma seo sitemap --origin URL [--digest D]` | query, plan, stage, commit unless `--dry-run` | the plan with the URLs it adds, drops and skips, or the receipt id; `sitemap.xml` in the served root from the site's proved static pages, leaving out pages that `robots`, `googlebot` or `bingbot` mark `noindex` and pages whose canonical names another URL |
| `velluma seo llms [--digest D] --origin URL` or `--text T` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; `llms.txt` in the served root, written from the site's name, home description and indexable pages, or replaced with the text given. A file that exists needs its digest; a file a build step writes is refused, and so is an empty new file. Pages that `robots`, `googlebot` or `bingbot` mark `noindex` are left out |
| `velluma style-object list` | query | JSON: every class with its declarations, rules per condition and per state, variants (`.card.is-featured` or `.card--featured` as a variant of `.card`), the elements that use it in every file, and the convention the site names variants in (`bem`, `modifier` or `compound`; `modifier` when the site shows none). Rules in stylesheets and in `<style>` blocks of HTML, Vue, Astro and Svelte files are read; a class has `scopedTo` (the files its rules are confined to, empty when they reach the site) and each use has `styled`. A scoped block (Vue `scoped`, Astro and Svelte by default) and any `<style>` of an HTML page reach only their own file. On a Tailwind site it reads class lists only and names the utility groups that repeat |
| `velluma style-object create --name N --declarations JSON [--file F]` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; a class rule in the stylesheet, or with `--file` in the one existing `<style>` block of that page or component (the engine adds rules to a block, it does not create one); refused when the name is taken, when no sheet reaches every page and `--file` is missing, and for a block it cannot write (a preprocessor, CSS modules). `apply`, `fork`, `merge` and `detach` refuse with file, line and next action when a move would cross a scoped block |
| `velluma style-object apply --name N --file F --element N[,N...] --digest D` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; the class added to the elements' `class` or `className`, in HTML, JSX, Astro, Vue and Svelte |
| `velluma style-object fork --from N --name N [--declarations JSON] [--file F --element N[,N...] --digest D]` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; a variant in the detected convention (`.card--featured`, `.card.is-featured` or `.card.featured`), taken by the named elements together with the base class. Without `--declarations` the variant starts as a copy of the base's |
| `velluma style-object detach --name N --file F --element N --digest D` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; the element's inline style and the rules that match only it move into a new class, one file transaction with one Undo. Refused, with the rules that would win instead, when the move would change the computed style |
| `velluma style-object merge --from N --into N` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; every use of the first class rewritten and its rules removed, across files as one Undo. Refused with the list of conflicts when the declarations differ, a selector uses the class in context, or a class list is set by code |
| `velluma style-object state --name N --state S --declarations JSON` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; `S` is hover, focus, focus-visible, focus-within, active, disabled, checked, `aria-NAME=VALUE` or `data-NAME=VALUE`, written as `.card:hover` or `.card[aria-expanded="true"]` and placed in the site's order, hover before active |
| `velluma surfaces [--file F]` | query | the sections of each plain HTML page in source order (the children of `main` plus a body-level `header` and `footer`, else the children of `body`): element number, tag, label (id, the first heading's text, or the first class), surface (`ground` when unmarked, else `alternate`, `inverse` or `accent`) and line. Tab-separated rows behind one `FILE<tab>digest D` line, or JSON with `--json` |
| `velluma surface --file F --element N --digest D --to ground\|alternate\|inverse\|accent` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; writes `data-surface` on the section (removes it for `ground`) and, when the stylesheet has no rule `[data-surface="NAME"]`, adds one that re-declares every colour token for the subtree, each solved in OKLCH lightness to keep the contrast it had against the ground, and sets the section's background and text colour; a second, zero-specificity rule returns elements that paint their own opaque background to the site's values, except one whose fill would vanish on the surface and whose text colour is a token. The plan prints the contrast of each token read as text. An existing rule is left as written. One history entry, one Undo. Refused when the element is not one of the page's sections (the numbers are listed), the page is not plain HTML, the site has no ground or ink token (run `velluma grade adopt` first), the site is Tailwind or has no stylesheet to hold the rule, or neither the ground nor the ink reaches 4.5:1 on the accent |
| `velluma direction --ground HEX [--seed HEX] [--tint N]` | query, plan, stage, commit unless `--dry-run` | the plan, or the receipt id; gives the site a new colour character: ground tokens take `--ground`; every other colour token keeps the contrast it had against what it sits on (the ground, or the fill a rule paints behind it as `var(--fill)`), solved in OKLCH lightness; with `--seed` chromatic tokens within 60 degrees of the main accent's hue move to the seed's hue and chroma, keeping their distance from it, while a colour farther away and the status colours keep their hue; `--tint` (0 to 1, default 0) gives neutrals the seed's hue (the ground's without a seed) at chroma `tint * 0.04`. Prints one row per changed token with its backdrop and contrast before and after. The values the site's `[data-surface]` rules hold are rewritten in the same plan, a rule that no longer matches what `surface` writes is left as written and named. One history entry, one Undo. Refused, with the pairings, when one cannot keep its contrast on the ground, or when any `color`, `background` or `background-color` is still one opaque colour literal (run `velluma grade adopt --apply` first, so text and fills are tokens the direction can solve); also when the site has no ground or ink token (run `velluma grade adopt` first), is Tailwind or has no stylesheet |
| `velluma composition --file F --element N --digest D --move bleed\|two-tone\|overlap\|form [--ink accent\|muted] [--words W] [--by PX] [--form split\|split-reverse\|stack] [--off]` | query, plan, stage, commit unless `--dry-run`, then measure | the plan, or the receipt id; one typed move on one element: `bleed` paints a section's surface to both viewport edges, `two-tone` gives a heading's existing inline child or its last words a second ink (`data-ink`), `overlap` lets an element cross into the next section by `--by` CSS pixels at 1440 px, `form` gives a two-column hero (a grid of two tracks or a flex row) the form `--form`: `split-reverse` swaps its columns where the site shows two and keeps the site's order where it stacks, `stack` puts the columns one above the other with the media no wider than the text; `split` or `--off` takes the move back off. After the save the page is measured at 360, 768 and 1440 px; a move that does not hold (a new failing finding, horizontal overflow, an unreadable ink or a crossing under 8 px) is taken back by an exact undo and refused with the width and the reason. One history entry, one Undo. Refused when the element cannot take the move, the page is not plain HTML or the site has no tokens (run `velluma grade adopt` first) |
| `velluma place --file F --element N --digest D --columns A[-B] --rows A[-B] [--layer Z] [--new box\|text] [--width W [--span up\|down]]` | query, plan, stage, commit unless `--dry-run` | puts element N on cells of its parent's grid stage, or with `--new` draws a box or text inside element N, the stage, on those cells; `--columns` and `--rows` are the first and last track counted from 1 (a single number is one track; columns 1 to 48, rows 1 to 24); `--layer` is the stacking order, -99 to 99; `--width` writes for that viewport width and up, or with `--span down` for that width and below. A parent that is not a grid becomes a 12-column stage. One history entry, one Undo |
| `velluma distance [--file F] [--mark] [--from DIR]` | query, render | how far the page's look is from its mark, or from the same page in `DIR` with `--from`: a number from 0 with three parts (tokens, surfaces, layout) read from the render at 360, 768 and 1440 px; `--mark` saves the page's look as its mark beside the project's state, never in the site's files. Informs only: nothing refuses or ranks on it |
| `velluma stack [--add NAME --entries JSON [--kind K] [--scope S] \| --layer ID --scope S\|--on\|--off\|--strength N\|--to N\|--name NAME\|--remove \| --flatten \| --refresh \| --lift BATCH [--name NAME]] [--sheet F]` | query; a change plans, stages and commits unless `--dry-run` | Use `--scope` on add or on a layer to choose `site` (default), `surface:NAME` or `selector:CSS`. A `:root` entry targets the part itself. Other selectors target its descendants. MCP `look_stack` takes the same `scope`. Without a change, the layers of the look stack top first (id, name, kind, on or off, strength, entries); with one, the layer id and the receipt id. The stack is one block at the end of the stylesheet, `@supports (--velluma-look: 1) { /* velluma:look record */ rules }`: the record names the layers and the rules are compiled from them, so the site's own rules stay as written. Each change rewrites the block as one guarded edit: one history entry, one Undo that gives back the sheet's exact bytes. `--entries` is a JSON array of `{"selector","property","value","conditions"?}`; `--strength` is 0 to 1. `--flatten` writes every enabled layer's value over the site's own declaration of that key (a key the sheet never declares becomes a rule at its end) and keeps only the switched-off layers in the block; the page looks the same before and after. A part-strength layer holds values mixed from the site's own; after an edit to those, the listing reads stale and `--refresh` compiles the block again as one change. `--lift BATCH` takes an agent turn from History into a layer: the sheet's own rules go back to their bytes from before the turn and a new agent layer on top holds what the turn set, one change whose Undo gives back the turn's bytes; it refuses a turn that is undone, that changed more than one stylesheet, or that a later change to the sheet followed, and with no `--sheet` it takes the stylesheet the turn changed. The sheet is the one that already holds a block, else the only one, else the only one declaring custom properties; otherwise `--sheet` names it |
| `velluma conditions` | query | the condition axis: viewport, container, scheme and motion queries, direction, Tailwind screens |
| `velluma hardcoded` | query | literal values not yet held by a token |
| `velluma fonts` | query | the fonts the project uses |
| `velluma text-styles` | query | the text styles |
| `velluma font add --family NAME --source google \| local \| bundled` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest; `bundled` copies one of the 19 open-licence families listed by `velluma fonts` into `fonts/<id>/` with its licence and adds its `@font-face` rules, as one file transaction |
| `velluma scene add --page F --where SELECTOR --name N --object O` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; a lit, animated three.js object in a canvas on an HTML page, with the vendored module copied once and a module generated from the parameters (`--colour`, `--metalness`, `--roughness`, `--wireframe`, `--shading`, `--light`, `--distance`, `--angle`, `--motion`, `--aspect`, `--max-height`, `--background`, `--label`), as one file transaction |
| `velluma scene set --page F --name N` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; changes the parameters named, the others keep their values |
| `velluma scene remove --page F --name N` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; takes out the canvas, script and module, and the vendored module when it was the last scene |
| `velluma scene show --name N` | query | experimental: what plays the scene, its objects and its keys, with the numbers the other scene verbs take as `--node` and `--key`; a scene made with `scene add --object` shows its settings |
| `velluma scene stage --name N --page F --where SELECTOR` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; a glTF scene in `scenes/<name>.gltf` with its geometry beside it in `scenes/<name>.<8 hex>.bin`, a canvas on the page and Velluma's scene runtime copied once (`--shape`, `--label`, `--place`); MCP `scene_set` with `action` `stage` |
| `velluma scene import --name N --file F` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; a `.glb` or `.gltf` checked by Velluma's validator and merged into the scene as a node, its geometry in its own `.bin` (`--node-name`, `--translation`, `--scale`); with no `--scale` the model is fitted to the stage beside what it holds and the receipt names the scale; a model over the 8 MiB site read limit is refused before anything is written; a camera still on its automatic framing follows the new node in the same change |
| `velluma scene shape --name N --shape S` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; a primitive node (box, sphere, plane or torus) |
| `velluma scene place --name N --node I` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; moves, turns (a quaternion) or scales one node |
| `velluma scene trigger --name N --trigger T` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; when the scene's timeline plays: on scroll, load, view or hover (`--duration`, `--loop`) |
| `velluma scene poster --name N --poster F` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; the still shown with reduced motion or no WebGL |
| `velluma scene ambient --name N` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; the ambient light's colour and intensity |
| `velluma scene frame --name N --node I` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; points the camera at a node and frames it |
| `velluma scene key-add --name N --at PERCENT` | plan, stage, commit unless `--dry-run` | experimental: the plan, or the receipt id; a timeline key with node values; `key-move`, `key-remove`, `key-set` and `key-easing` change one key by its index |
| `velluma timeline add --stylesheet F --page F --name N --tracks JSON` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id; a named sequence of animations across several elements, with triggers (load, view, scroll, hover, focus) and stagger, written as plain CSS in the stylesheet with a reduced-motion rule, and a small fallback script in the page when a track follows scroll or view; one effect on one element stays `motion enter`, `motion scroll`, `motion hover` or `motion record` |
| `velluma timeline set --stylesheet F --page F --name N --tracks JSON` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id; replaces the tracks of the named timeline |
| `velluma timeline remove --stylesheet F --name N [--page F]` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id; takes out the block and, when it was the last to need it, the script |
| `velluma design --action ACTION [--value V]` | plan, stage, commit unless `--dry-run` | token, font, literal, text-style and palette-grade edits; `text-style-rename --name OLD --to NEW` renames a class in every stylesheet, style block and class attribute as one receipt; `token-create-many` takes the same rows as `token new`; `rule-remove --file F --selector S [--conditions JSON]` takes one rule out of a stylesheet, with the block it leaves empty; `import-remove --value URL [--file F]` takes one `@import` of that address off the top of the stylesheet that holds it |
| `velluma keyframe edit --action ACTION --name NAME` | plan, stage, commit unless `--dry-run` | the plan, or the receipt id and new digest |
| `velluma publish targets` | query | the delivery targets, whether each tool is installed, and its limits |
| `velluma publish plan --target T` | query | the delivery plan for one target. For a site with no build, `sends` lists the files that go out and `left_out` gives the reason for each omission. Files named like keys or passwords stay behind even when a page links to them. Hidden files stay behind too, except for `.well-known/` and `.nojekyll`. A page can bring back files ignored by Git, files in folders such as `drafts`, `tmp` or `backup`, databases and backup copies, including archives such as `backup.zip` |
| `velluma publish run --target T` | run (see `--dry-run`) | the delivery result |
| `velluma publish history [--limit N]` | query | past deliveries, newest first |
| `velluma license status`, `activate`, `check`, `deactivate` | query or license change | the license state; `deactivate --local` asks for `--yes` unless stdin is a terminal |
| `velluma license trial [--yes]` | kept for older scripts | during the free beta, that no key or trial is needed |
| `velluma logs` | local diagnostics | recent events and their operation IDs; MCP `logs` reads the same rows (`level`, `since`, `lines`; at most 200 rows and 16000 bytes), read-only |
| `velluma update check` or `velluma update install` | query or install | the update check, or the install result; with `--json` one line with `installed`, `latest` and `update_available` |
| `velluma plugin install PATH [--yes]` | no release runs plugins yet: it needs the plugin host of a source build. Install into the app's data folder by hash; without `--yes` it only lists the capabilities asked for, each in plain words with its reason | the manifest and its capabilities (no MCP tool: granting a plugin is a person's act) |
| `velluma plugin list` | query | the installed plugins and their capabilities (MCP `plugin_list`) |
| `velluma plugin remove ID` | delete the plugin's install folder only | the removed id (no MCP tool) |
| `velluma plugin run [site] ID ACTION [--args JSON]` | plan, stage, commit unless `--dry-run`; without `--yes` and without a terminal it only plans | the plugin's answer, then the plan of its proposal and the receipt (MCP `plugin_run`; the plugin runs in a restricted host process and proposes, it never writes) |
| `velluma mcp [--assets-from DIR] [--tools agent\|all\|studio\|code\|lean\|direct\|batch] <site>...` | all | stdio MCP server for the named site folders only; `code`, `lean` and `batch` run scripts an agent writes, and Windows refuses them; discover current operations and their argument schemas with `tools/list`. `--tools agent` lists the tools that read, build, edit and look, named in [mcp-tools.md](mcp-tools.md), and `more`, which lists or runs every other tool; `--tools studio` lists the 12 studio tools; `--tools code` lists seven tools: `search` and `execute`, which reach every tool, and `write`, `undo`, `history`, `render` and `directions` directly. `--assets-from DIR` names one folder outside the sites that `asset_add` and `asset_replace` may import from; with a window open, images come from inside the site |
| `velluma hook session-start\|post-tool\|subagent-stop\|stop\|pre-tool\|prompt` | read; the stop event runs the site check | run by an agent's hooks: reads JSON (`{"cwd":...,"tool_name":...,"tool_input":...}`) on standard input and answers on standard output; the plugin's `hooks.json` wires each event. `pre-tool` holds direct writes and shell commands only while a Velluma window pauses agent edits; otherwise it exits 0 silently and `post-tool` notes outside edits |

The generated contract supplies each tool's typed input definitions. The catalogue includes creation, HTML structure, grouped CSS edits and supported
framework operations alongside query, status and Undo. Read the live catalogue with `tools/list`;
this command summary is not an exhaustive operation list.

`site_map` sets `truncated` when file or stylesheet coverage has a gap. Each `skipped` entry
gives the site-relative file or unresolved stylesheet href and a `reason`, such as `invalid_utf8`,
`too_large`, `page_limit`, `unresolved_stylesheet`, `attribute_too_large`, `unindexed_import`, `unindexed_rule` or `label_too_large`.
The map reports remote and unresolved links as unreadable. It reads local stylesheets and inline CSS.
CSS imports are reported as coverage gaps.
Inline owners name the HTML file and the line containing the rule. Known rules appear under `classes`.
When coverage is incomplete, the page sets `class_ownership_complete` to false and lists classes with
no confirmed owner in `unknown_classes`. With complete coverage they appear in `unowned_classes`.
An oversized class attribute or label that needs entity decoding leaves the page's other facts available.

Global flags: `--json` (every host response as one JSON line, in order; the last line is the result; schema-versioned from the generated types), `--operation-id <id>` (retry with
the same id after a timeout; never a new mutation), `-q`. a write command without `--dry-run` asks for confirmation on a
terminal unless `--yes`; an MCP client confirms through its own approval.

## Where an agent's changes go

An agent's change is saved as the agent makes it, on every site. Each write is one History entry, and the entries of one
turn stand together there: **Undo turn** takes them back at once. In the window the person sees the agent at work, and
**Pause** stops it before its next write. Nothing an agent writes is published by being saved: `publish_run` is a step of
its own.

A change that names a page or a stylesheet the agent read is refused when that file changed since, so the person's version
stands; an Undo by the person counts as such a change. It makes no difference which tool it is, or whether the call points
into the file by selector, by element number or with a digest. The refusal names the file, and the agent reads it again with
`find_elements` or `find_css` and repeats the change. Only a read of the file counts: `look`, a dry run and the agent's own
writes do not. The agent's own changes in a row need no new read.

A whole file, given with `write` or with `page_new` and `replace`, is refused with the text the file has now and a `base`; the
call that gives it again carries that `base` beside the contents. Reading a part of the file in between does not open it. A
file over 24,000 bytes is changed with `edits` instead, old text and new. With a window open the same holds for a file the
agent has only changed in part.

What a change reaches without naming it is not held: the links a rename corrects, a stylesheet a page edit writes to, the
files of a site-wide change such as `recolor`. A file the agent has not read by its name in this session works as it is, and
so does one that is gone. A script, a data file or any other text is changed by `write` alone: a whole one is held in the
same way, an edits row to its old text.

An earlier version could hold changes back until the person applied them. What such a version left waiting is offered in
the window when the site is opened, with the page before and after and the changed lines: **Apply** lands it as one
History entry, **Discard** drops it. It does not stop an agent or a command, and nothing lands with it. If a file moved
since, Apply refuses and names it.

An export into another site this server serves is refused, only the person deletes a snapshot, and `new` writes a folder
outside every served site.

An agent undoes and redoes only what an agent made, with a window open or without one: any other change is refused with
the place it was made. It neither restores a snapshot nor settles a save with `recover` and `yes`; both plan or report for
it, and the person runs them. `history_undo` with `last` never picks a file edited outside Velluma, which the agent has to
name.

### With a window open

On the command line, when a window has the site open, `history` and `status` answer from the window, and `undo` and
`redo` run in it, where they leave the changes the person made or kept there. A command that changes the site has the
window save it as one History entry. One command changes a site at a time; another is refused until it ends. With no
window open, commands write directly.

These are refused while a window has the site open: `snapshot delete --yes`, `publish run` of another site into it, and
`new` inside it.

### Pages from a dev server

`check`, `observe` and `render` take `--dev-url URL` (MCP `check` and `render`: `dev_url`): the page comes from the
site's own running dev server instead of the folder, which a framework site needs. The address is one on this computer,
`http://127.0.0.1:PORT/`, `http://[::1]:PORT/` or `http://localhost:PORT/`; anything else is refused. The server has to
run from the site's folder or the workspace that holds it, and another program's server is refused. The address at which
Velluma itself shows a plain HTML site answers only its own window, so it is refused too: leave `dev_url` out. When the command
line cannot tell whose server it is, it says so and goes on; an agent's call is refused. `--page` is then a path such as
`/about`, or a page file. A finding names its source line only where one element in the components can have rendered it.

## Snapshots

A snapshot is a named copy of the site's source and asset files, kept in the site's private state folder. The CLI, the
MCP tools (`snapshots`, `snapshot_save`, `snapshot_compare`, `snapshot_restore`,
`snapshot_delete`) and the window's History panel call the same canvas routes, so each refusal reads the same
in all three.

- Dotfiles are left out except `.well-known`. Credential names (`.env*`, `*.env`, `*.pem`, `*.key`, `*.p12`, `*.pfx`,
  `id_rsa*`, `id_ed25519*`, `credentials*`, `service-account*.json`, `wp-config.php`, `.npmrc`) are never stored and are
  listed as skipped. Symbolic links and files over 8 MiB are listed as skipped; a site holds at most 20,000 files.
- A snapshot name is 1 to 64 bytes.
- A site keeps at most 20 saved snapshots; a damaged manifest does not count and is deleted by its file name.
- A restore writes files of up to 8 MiB, the same bound a snapshot stores. A restore that would add, change or remove more
  than 256 MiB is refused from file sizes before any changed file is read. A larger file is refused by name before
  anything is written, and a file that changes after the plan is refused by the writer at apply time.
- A restore plans first. `snapshot restore` lists the files it adds, changes and removes; `--yes` applies that plan. The
  MCP tool plans unless `dry_run` is `false`, so a write needs `dry_run: false` in the call. `snapshot_delete`
  names what a delete would remove and never deletes: the snapshots are the person's way back.
- Before an agent's first change since the person last changed something, Velluma keeps the site as a version named
  `Before agent changes N`. The newest three stay; they take none of the 20 places of the snapshots a person saves.
- A restore is one History entry, so `velluma undo --last` returns the exact prior bytes, also after a restart.
- A damaged manifest blocks collection until it is deleted. `velluma snapshots` and the snapshot route carry one
  `held_bytes` for the damaged group: the stored bytes no readable snapshot lists, the most a delete can free.
- A manifest written in a later format is listed as made by a newer Velluma. It is not damaged: it has no restore or
  compare, and its objects are kept until the History panel deletes it after a confirm (`snapshot-delete?file=F&newer=true`).

## Exit codes

0 done or unchanged; 1 refused (the code and the next action on stderr); 2 recovery needed (no further write is
admitted until `status` shows it resolved); 3 usage; 4 failed inside Velluma: an internal error, or a render window that failed or timed out. Every refusal names the file, the line where one
applies, and the next action. When the engine knows more, the refusal carries an optional `detail`
(wire field, absent when empty): the element and line, the attribute or tag, or the id it found, and why. The CLI prints
it under the reason and MCP returns it in the text and in `structured.detail`.

An `id` is checked against the literal values the file holds (quoted, unquoted, character references decoded). An id
computed at run time (`id={x ? "hero" : "b"}`, `:id`, a spread, `setAttribute`) is not seen, so such a file can still
end up with two equal ids.

## Host

Each CLI invocation runs the host in-process; the project writer lock and the durable ledger give continuity between
invocations, and `velluma mcp` runs the same host for its lifetime. There is no broker: two invocations on one project
contend for the writer lock, and a restart never grants a second writer. Every real edit is durably staged, even
within one process. `--dry-run` only plans: it binds no operation id and stages nothing, and a plan id never outlives
its process, so the same write after a dry run plans again against the guarded revision.

## Explain, observe and check

`explain` reads source only, through the engine: the file's elements (HTML, JSX, Astro, Vue and Svelte, numbered as
`find elements` numbers them) and its CSS declarations, matched with the host's one selector matcher.
A page takes its own `<style>` blocks and the local stylesheets it links, in document
order; a component file takes its own style blocks and every stylesheet of the site. It evaluates `min-width`,
`max-width` and range media conditions at `--width`, and orders the cascade by importance, inline style, layer,
specificity and source order. What it cannot decide lands in `partial`: unread selectors and at-rules, undecided
pseudo-classes, attributes a component file does not list, conditions other than width, remote stylesheets, Tailwind
utilities and page scripts.

`observe` and `check` measure with `velluma-app --observe`, which runs one fixed script
per width in the render window's request context. The script only reads layout
and computed style; the caller supplies a CSS selector as data and never code. `check` reads the source findings
(`MISSING_ALT`, `MISSING_TITLE`, `MISSING_DESCRIPTION`, `MISSING_LANG`, `EMPTY_LINK`, `EMPTY_SLOT`, `OFF_SCALE`,
`MISSING_SOCIAL_PREVIEW`, `MISSING_ICON`, `PHONE_NOT_LINKED`, `ADDRESS_NOT_LINKED`, `NO_CURRENT_PAGE`, `COUNT_MISMATCH`, `REVEAL_HIDES_CONTENT`, `FORM_NO_DESTINATION`, `IMPORT_IGNORED`) without the
browser and adds `OVERFLOW_X`, `TEXT_CONTRAST`, `TAP_TARGET`, `SPLIT_TOKEN` (a phone number, time, price, date,
house number or quantity parted from its unit by the end of a line), `ORPHAN_WORD` (one word alone on the last line of a
heading, or, as advice at 1000 px and wider, of a text; a line ended by a `br` does not count), `REPEATED_SENTENCE`
(advice, from 1000 px up: a text of six words or more that stands whole in two parts of the page), `TEXT_OVERLAP` (a
positioned decoration drawn over text), `NAV_HIDDEN` (navigation with no visible link or menu control), `DEFAULT_FONT` (no
heading, paragraph or list text drawn in a face the page loaded itself; one row per page) and `TIGHT_LEADING` (the ink of
one line of a wrapped heading, or text of 24 px or more, reaching the next line) when a window
is available; `not_measured` names them otherwise. A text background that is an image is reported as an unmeasured `TEXT_CONTRAST` row of severity `info`.
`OFF_SCALE` applies when the page's `:root` declares at least three distinct length custom properties.

The convention codes read only the page's text and markup, one row per page except `PHONE_NOT_LINKED`, which names its
first number. `PHONE_NOT_LINKED` (warn) is a run of at least eight digits outside a `tel:` link and not the digits of any `tel:` link on the page (script, style, noscript and template text is skipped); an ISO date such as
`2026-11-07` and a span of years such as `2019-2024` are not phone numbers. `MISSING_SOCIAL_PREVIEW` (warn) lists each of `og:title`, `og:description` and `og:image` that
is missing or empty in `<head>`. `FORM_NO_DESTINATION` (warn) is a `<form method="post">` on an HTML page whose `action` is missing, empty or `#`, so
sending it reloads the page; a form handed to a script or library (`onsubmit`, htmx, Alpine, Vue, Livewire), to the
host (`netlify`) or to a button's `formaction` is left out. `IMPORT_IGNORED` (warn) names an `@import` that
follows a style rule, which browsers skip. `MISSING_ICON` (info) finds no `<link>` in `<head>` whose `rel` contains `icon`.
`ADDRESS_NOT_LINKED` (info) names the first text with a house number beside a street word and a 4 or 5 digit postcode
after it, outside an `<a>`. `NO_CURRENT_PAGE` (info) needs a `nav` of two or more links with none marked
`aria-current="page"`, and one link naming this page by its path, file name or folder. `COUNT_MISMATCH` (warn) has one row
per heading or paragraph that states a count (two to twelve, as a word or digits) before a plural noun, when the first
list after it in the same parent has a different number of items. That list is a `ul` or `ol` of two or more items, or
three or more consecutive siblings sharing a tag and class; the search stops at the next heading. Measures, prices,
times and numbers with symbols are not counts.

`check` also reports the page's search findings. `NO_H1`, `MULTIPLE_H1` and `HEADING_SKIP` (info) read the page's own
headings and skip a file whose headings a component or an expression may write. The rest are read from the whole site,
as `seo check` reads it:

- `DUPLICATE_TITLE`, `DUPLICATE_DESCRIPTION` and `DUPLICATE_CANONICAL` (warn): another page states the same literal
  value.
- `JSONLD_INVALID` (warn): a JSON-LD block that is not strict JSON, at its line and column, or that holds `</script` or
  `<!--`.
- `SOCIAL_IMAGE_FORMAT` (warn): the social image is WebP, AVIF or SVG.
- `BROKEN_LINK` (warn): a link to a page or file the site does not have, at its line.
- `NOINDEX_IN_SITEMAP` (info): `sitemap.xml` lists a `noindex` page.
- `HREFLANG_INVALID` (warn): an `hreflang` alternate whose language tag Google does not read, or whose address is not
  absolute, at its line.
- `HREFLANG_NO_SELF` (info): the page's absolute canonical is missing from its own `hreflang` alternates.
- `UNSAFE_URL` (error): the canonical, `og:url`, `og:image` or `twitter:image` holds an address with a scheme other
  than `https:` or `http:`, such as `javascript:` or `data:`, at its line. `seo set` refuses such a value: canonical
  and `og:url` take a full `https://` or `http://` address, and the two images take one or a path in the site. A
  `url`, `logo` or `image` inside a JSON-LD block is read the same way, and `seo jsonld` refuses an unsafe one.
- `MISSING_BUSINESS_DATA` (info), on the home page only: the page shows a phone number or a street address, its head is
  its own and holds no component, it has no JSON-LD outside its head, and no page head states the business in JSON-LD
  (an `Organization`, a `LocalBusiness`, or any item with an address or a telephone).

`MISSING_ROBOTS` and `MISSING_SITEMAP` (info) concern the site, so only `seo check` reports them. A fixable row's
`measured.fix` names the `seo` action that changes it. `MISSING_TITLE` and `MISSING_DESCRIPTION` name `seo set` with
the field, `"needs": "value"` (the text is the person's to write) and the tag it creates.

## Render

`velluma render` and the MCP tool `render` let an agent see a page it built. The CLI cannot link the browser, so it
runs the `velluma-app` binary beside the current executable with `--render`: windowless,
no shell, the page opened through the site origin the canvas uses. The window makes lazy images eager, scrolls the page
once so scroll-reveal sections fire, then waits for image decode, `document.fonts.ready` and two frames (6 s in all), and
captures Chromium's own screenshot of the page.

- The page's own requests are filtered: the site's origin and public http, https, ws and wss hosts load; loopback,
  private, link-local and CGNAT addresses, local names (`localhost`, mDNS and internal suffixes, single-label hosts), `file:`
  and every other scheme are refused, redirects included. A name is resolved first and loads only when every address it
  resolves to is public; a name that does not resolve is refused, so `127.0.0.1.nip.io` fails. One window stays open:
  Chromium resolves the name again when it connects, so a rebinding domain can still answer differently the second time;
  `host-resolver-rules` cannot pin it because names are only known as the page asks for them.
- The filter sits on the browser's request context as well as the page, so a worker's or service worker's request, which has
  no frame, is judged the same way. A render also starts Chromium with `force-webrtc-ip-handling-policy=disable_non_proxied_udp`
  and `dns-prefetch-disable`. No switch known to this Chromium stops `<link rel=preconnect>`, so a preconnect is not
  proved blocked; `measure/render/hostile.sh` checks it.
- The window runs in its own process group with its own cache folder, both removed when it ends or the limit hits. The
  window writes a private file that replaces `--out` only once it is a PNG, so an older image at `--out` never counts.
  The cache folder and the private file carry random names and are created new, never through a link; the window
  refuses a `--cache` that already exists and removes nothing it did not create. The command waits half a second at
  most for the window's output once its process group is ended.
- A renderer that crashes ends the render at once with `the page's renderer crashed`.

- Plain static sites only. A project that needs a dev server is refused with the next action; no process of the project
  runs, and the window serves the folder itself.
- `--out` must end in `.png` and name a file in an existing folder. The MCP tool never takes a path: it writes
  `<page>-<width>x<height>.png` (the page's path with `/` written as `~`; `full` in place of the height for a full page) under `render/` in Velluma's state folder for the site, never inside the project,
  and returns the path, the size and an image content block. An image over 8 MiB stays on disk and the text says so. The
  folder keeps the latest four renders of each page. A reply over 64 MiB is refused with the next action.
- `--page` is a relative `.html` path inside the site (default `index.html`). `--width` is 320 to 3840 (default 1440),
  `--height` 200 to 12000 (default 900). `--full-page` sets the viewport to the document height, up to 12000 px; the
  answer says `capped at 12000 px; the page is N px tall` when it cut the page. `document_height` is the page's real
  height in every render, and a viewport render of a taller page says `more below`. `unloaded_images` and `settle_limited`
  say how many images showed blank and whether the 6 s wait ran out.
- A render stops after 30 s with a named error. A missing `velluma-app` binary is an error naming its path.
- A refused argument or project exits 1; a window that failed or timed out exits 4, as [Exit codes](#exit-codes) says.
