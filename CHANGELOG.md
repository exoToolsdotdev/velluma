# Changelog

Changes to this repository's contents, by Velluma version. The format follows Keep a Changelog 1.1.0. Versions follow
Semantic Versioning 2.0.0; the command schema keeps its own major version in its path (`schema/command/v0`).

## [Unreleased]

## [0.1.0-rc.13] - 2026-12-29

### Added

- A closed section says which value is which: Fill names Text and Background, each with its colour. Press a name and the
  section opens on that field.

### Changed

- Pull the lower edge of a section and the number that holds it changes: its own height, its room, or the distance to
  the next one. It used to write a height in pixels.
- Where the parts of a short form cannot be told apart, for example behind a variable that holds two lengths, the change
  is refused with its line. A second place for the same value used to be added.
- A file named like a key, for example `id_rsa`, `server.pem` or `google-services.json`, never leaves with an export or
  an upload, linked or not, and the plan names it. When a build puts one into its output, the export stops before it
  replaces anything. Archives named as a backup stay behind unless a page uses them.
- The browser inside Velluma is Chromium 158.0.8127.108.
- At its start the browser inside asks no Google address any more, and a free build no longer reads the computer's ID.
- Commands and agents that save to one site at the same time wait for each other. One that has waited 30 seconds behind
  the same program gives up and names it.

### Fixed

- One damaged record in Velluma's own data no longer stops every other site.
- `velluma recover --release` deletes nothing when it cannot read the record of a site; it names the file.
- A page of a development server opens at the address that server uses. On an Astro site with `trailingSlash` every page
  but one used to answer 404.
- A colour field takes a variable the page knows, also one with a fallback.
- Long file paths in Pages keep one line each and are cut from the start, so the file's name stays in sight.
- "Applies to" names a class once, though the file holds it twice for its weight.
- The closed picture section says Fit instead of Fill.
- Undo pressed right behind a change that is still being saved takes back that change, and never an older one. When
  nothing was changed, it says so.
- Two values set quickly one after the other, for example Blur and then Brightness, both stay.
- Closing the window saves everything you pressed or typed before, also on a slow page. With nothing left to save it
  closes at once.
- A part of a short form is changed where it stands: `padding: 10px 20px` with a new top becomes `padding: 12px 20px
  10px`, from a command and from an agent too. A colour goes into a `background` that holds a gradient.
- `rgba(255, 0, 0)`, without a fourth number, shows as red.

### Known limits

- The values a grade replaced are kept on this computer. A copy of the site on another one cannot take the grade off.
- On a page the renderer cannot measure, a grade is saved without the check of its contrast, and Velluma says so.
- A stylesheet loaded from a public server is not read.
- When several programs save to one site at the same moment, a command waits. One that has waited 30 seconds behind the
  same program gives up, saves nothing and names it.
- A publish that signs in through the host's own command-line program asks for that sign-in again when it is retried.
- In the preview, a service worker does not notice a change that is only in a script it imports. Change the worker's own
  file too.
- A project's own dev server (Vite, Nuxt) still answers other programs on this computer.
- After Velluma closes, a preview left open in the browser shows the browser's own error.
- A picture with a fixed width and a fixed height cannot be pulled by its corner on a Tailwind site.
- On a box less than 32 px high the handles at its edges are hidden.
- On a Tailwind site, room that only `gap-` or `space-y-` makes cannot be pulled; a line says that no number holds it.
  The same goes for the lower edge of a box that only `bottom` places, on any site.
- An Undo that had already removed folders cannot take itself back when another program crosses it; the message names
  them.
- Redirects that a Next, Astro or Nuxt config builds with code are not read. On such a site Velluma does not report
  links that lead nowhere.
- On a Next site, a page's canonical address in the metadata is listed when the page is renamed, not rewritten.
- After a change from strict to lighter rules for AI crawlers, the blocks of the strict set stay in robots.txt. Remove
  them by hand.
- A whole page sent as text is checked for its styles only; its links and structure go in as sent.
- With "keep" or "refuse" chosen for class names, or with CSS of your own, names are not compared with a library on a
  public server.
- Extra tags that other programs put on a file, as Dropbox does, can stop a save of that file. Velluma names the file
  and changes nothing.
- On a site with much CSS, Grade shows grey rows for up to half a second when it is first opened, and an Undo pressed
  right then waits up to about two seconds.
- In the preview, a service worker registered from a `srcdoc` frame is refused, and a page's worker script can be read
  by a program that sends the browser's two service worker headers.
- With "Open in browser", the site's web manifest is refused; the page shows normally.
- Another account on this computer can see the address of "Open in browser", listen there on another port and take the
  cookie of a visit it draws to itself.
- When a save was cut off halfway and the disk damaged the history as well, saving waits and Velluma names the files. If
  the damage took every record of that save, Velluma cannot see it; look at the pages after a power cut.
- An accent you name yourself is set even where words on it become hard to read; the answer says which words.
- On a page of 6,000 elements the boxes in the window appear after about two seconds.
- Now and then (seen once in about 700 runs) Grade gives up after 30 seconds. Try it again.
- An agent that has not read a file by name changes it as it is now. With the window open, a whole new file is the
  exception: the agent is shown the text first. History takes each change back.
- After an update from 0.1.0-rc.11 or older, restart Velluma if its window is still open: until then agents cannot
  write.
- After a person undoes or changes something in a page or stylesheet that an agent has read, the agent has to read it
  again before its next change there, whatever that change is. When it gives the whole file, the refusal shows it the
  new text.
- When you set a value and, before the page shows it, switch to another width or to another source of a motion, the
  value can go along to the new place. Undo takes it back.
- An agent cannot rewrite a file over 24,000 bytes as a whole when the window is open, or when somebody else changed the
  file since the agent last had all of it. A file it has just written whole itself is the exception. The refusal names
  the way: an edit of the part.
- When a save of an agent is cut off after its last file, the next start finishes it. The agent cannot undo that one;
  the person can.
- What an agent has read is remembered for each file, not for each element: after it asked for one element of a page,
  its edit of another element there is not held back by a change you made before that read.
- An agent started with `--tools batch` cannot undo its own change while the window is open. Undo it in the window.
- An export reads the `.gitignore` files inside the site's folder. One in a folder above it, or Git's own list for this
  computer, is not read.
- When you type words, press Undo and close the window all within a moment, the words are saved and the Undo is not
  done.
- A stylesheet that only a script loads is not counted as one of the page's when Velluma chooses where a value goes.
- Where a stronger rule sets `inline-size` or `block-size`, a change of `width` or `height` is saved though the page
  does not show it.
- Taking a grade off also removes a value you typed yourself when it is exactly the grade's, and a rule that was empty
  before.
- On a page without a written `<html>`, or one made of components, merging or detaching a class is refused when a rule
  nested in another one sets the same property.
- `velluma grade motion --seat` is refused on a site that already has a reduced-motion rule for the same link.
- On a site with a Google Fonts link, or with some kinds of script, a recolour can leave a colour that is held in a
  variable, and does not always name it.
- The browser inside Velluma is Chromium 158.0.8127.108. Fixes that Google made for Chrome 159 are not in it. Open only
  sites you trust in the preview.
- Where a rule sets the same property in more than one place, for example outside and inside `@media`, an agent's
  `style` changes the one outside, or the first, and does not ask.
- A public key or certificate that a visitor may have, named like a private one (`security.asc`, `ca.pem`), stays behind
  in an export too. The plan names it; upload it by hand.
- A file with a key inside and an ordinary name is not recognised. Read the list of an export before you upload it.
- Enter in the hex field of a half-transparent colour makes it solid.
- In Source values, pages whose paths end alike look the same in a narrow list; the title of a row shows the whole path.
- When another program changes the field you are changing, and your change is refused, a button can show the old state
  until the page is read again.

## [0.1.0-rc.12] - 2026-12-26

### Added

- Pull the corner of a title or a picture and the number its author wrote changes, in the rule it stands in. A title or
  picture without a number gets one of its own.
- Pull a text up or down to change the room above it; pull its lower edge for the room below.
- When a number is shared with other pages, Velluma names those pages. "Only here" keeps the change to this one element.
- Press and drag in one go. A card is shown in its new place before you let go.
- Take a grade off again: the Original tile in Grade, or `velluma grade <axis> --off`. A value you changed by hand since
  then stays, and is named.
- Before an agent's first change, the site is kept as a version named "Before agent changes". Several agents can work on
  one site.
- A photo straight from a phone can be shrunk, turned upright and used.
- A window left open says when an update was installed.
- The same pulls on Tailwind, React, Vue, Svelte and Astro. On a Tailwind site the class that decides at this width
  changes and keeps its prefix: `md:text-5xl` becomes `md:text-6xl`, `w-1/2` becomes `w-2/3`. Where no step is near, the
  size itself is written: `text-[3.4rem]`.

### Changed

- An export leaves out drafts, databases, backups, hidden files and what `.gitignore` lists, and names every file it
  left out.
- A recolour, a grade, a detach and a merge of two classes change all of a design, or say which file and line stays and
  why.
- A style is saved only where the page will show it. Where another rule wins, Velluma names that rule.
- The preview answers only Velluma's window. Other programs on the computer that find its address get nothing.
- An agent's change lands as it makes it, on every site. "Preview first" is gone; Pause, Take over and History's Undo
  turn stay. A change left waiting by an earlier version is still offered in the window.
- Undo pressed on a message says "Saving" until it has ended, and a message no longer stays behind.
- An agent and `velluma group` can wrap elements in the same tags as the window: `section`, `article`, `aside`, `nav`,
  `header` and `footer` beside `div` and `span`.

### Fixed

- An edit is set into the page in place. The page no longer loads again after each one.
- A click, a double-click and the letters typed after them go to the element you pressed, also while a save is running.
- A full disk stops one save and no longer blocks the ones after it.
- A save cut off halfway is finished or taken back before anything else is done with the history.
- An export made while something is being saved holds one state of the site, never half of each.
- A damaged line in the save history costs that save alone.
- When another program saves a page at the same moment, its words stay, nothing is left half saved, and Velluma names
  every file.
- On the phone canvas a pulled title changes on the phone. A large size used to be written for 768 px and wider, and
  nothing moved.
- Copies made quickly one after the other all land, also when the page answers late.
- A click on an element that the page's own script has just moved is no longer refused.
- The bar under the page in Grade ends where the panel begins; Mark no longer lies under Compare.
- When saving is blocked, the note stays inside the window with many files and its button can be reached.
- A card pulled under an open card in Layers goes after it.
- A block added to a page that loads a public library brings class names of its own.
- A grade keeps every text readable that was readable before.
- A new block takes the colours of the site it is added to.
- A movement keeps the place an element already has.
- A renamed page takes its canonical link and `og:url` along. A redirect no longer hides other dead links.
- A Nuxt site opens.
- Pages with lists of thousands can be edited on the canvas.
- File names from a site are quoted in every command Velluma suggests, and cannot pass for one.
- A project that is part of a workspace runs only tools that lie in that workspace.
- On a page with a tracking snippet such as Google Tag Manager's, a change to a link or picture by its number reaches
  the right one.
- A picture used through a computed `srcSet` counts as used and is not removed without a question.
- An address with `&` set in a React, Astro or Svelte expression stays as it is.
- A block goes into a style sheet the page loads, not into one that is commented out, and finds the ones in SvelteKit's
  `static/`.
- Merging or detaching a class keeps the rules nested in it, and stops when another rule would no longer reach its
  element.
- A `font` line with a percentage for the width of the letters stays valid when its size or family is changed.
- Recolour reaches variables that hold an `oklch` colour.
- An agent that writes a page again as a whole can no longer take away what you or another program changed in it
  meanwhile. It is refused and shown the page as it is now.
- A click on Undo right after a Redo, a restore or an undone turn is no longer lost.

### Known limits

- The values a grade replaced are kept on this computer. A copy of the site on another one cannot take the grade off.
- On a page the renderer cannot measure, a grade is saved without the check of its contrast, and Velluma says so.
- A stylesheet loaded from a public server is not read.
- When several programs save to one site at the same moment, a command can give up after about two seconds. It saves
  nothing and says so.
- A publish that signs in through the host's own command-line program asks for that sign-in again when it is retried.
- In the preview, a service worker does not notice a change that is only in a script it imports. Change the worker's own
  file too.
- A project's own dev server (Vite, Nuxt) still answers other programs on this computer.
- After Velluma closes, a preview left open in the browser shows the browser's own error.
- A picture with a fixed width and a fixed height cannot be pulled by its corner on a Tailwind site.
- On a box less than 32 px high the handles at its edges are hidden.
- On a Tailwind site, room that only `gap-` or `space-y-` makes cannot be pulled; a line says that no number holds it.
- An Undo that had already removed folders cannot take itself back when another program crosses it; the message names
  them.
- Redirects that a Next, Astro or Nuxt config builds with code are not read. On such a site Velluma does not report
  links that lead nowhere.
- On a Next site, a page's canonical address in the metadata is listed when the page is renamed, not rewritten.
- After a change from strict to lighter rules for AI crawlers, the blocks of the strict set stay in robots.txt. Remove
  them by hand.
- A whole page sent as text is checked for its styles only; its links and structure go in as sent.
- With "keep" or "refuse" chosen for class names, or with CSS of your own, names are not compared with a library on a
  public server.
- Extra tags that other programs put on a file, as Dropbox does, can stop a save of that file. Velluma names the file
  and changes nothing.
- On a site with much CSS, Grade shows grey rows for up to half a second when it is first opened, and an Undo pressed
  right then waits up to about two seconds.
- In the preview, a service worker registered from a `srcdoc` frame is refused, and a page's worker script can be read
  by a program that sends the browser's two service worker headers.
- With "Open in browser", the site's web manifest is refused; the page shows normally.
- Another account on this computer can see the address of "Open in browser", listen there on another port and take the
  cookie of a visit it draws to itself.
- When a save was cut off halfway and the disk damaged the history as well, saving waits and Velluma names the files. If
  the damage took every record of that save, Velluma cannot see it; look at the pages after a power cut.
- An accent you name yourself is set even where words on it become hard to read; the answer says which words.
- On a page of 6,000 elements the boxes in the window appear after about two seconds.
- Now and then (seen once in about 700 runs) Grade gives up after 30 seconds. Try it again.
- An agent that has not read a file by name changes it as it is now. With the window open, a whole new file is the
  exception: the agent is shown the text first. History takes each change back.
- After this update, restart Velluma if its window is still open: until then agents cannot write.
- After a person undoes or changes something in a page or stylesheet that an agent has read, the agent has to read it
  again before its next change there, whatever that change is. When it gives the whole file, the refusal shows it the
  new text.
- An Undo pressed while changes are still being saved can take back an older change, when the newest one was refused or
  is a value that waits behind a copy. Redo brings it back until something else is changed.
- An agent cannot rewrite a file over 24,000 bytes as a whole when the window is open, or when somebody else changed the
  file since the agent last had all of it. A file it has just written whole itself is the exception. The refusal names
  the way: an edit of the part.
- When a save of an agent is cut off after its last file, the next start finishes it. The agent cannot undo that one;
  the person can.
- What an agent has read is remembered for each file, not for each element: after it asked for one element of a page,
  its edit of another element there is not held back by a change you made before that read.
- An agent started with `--tools batch` cannot undo its own change while the window is open. Undo it in the window.
- An export reads the `.gitignore` files inside the site's folder. One in a folder above it, or Git's own list for this
  computer, is not read.
- An Undo pressed in the moment after an element is moved on the canvas can take back the change before it. Redo brings
  that back.
- A stylesheet that only a script loads is not counted as one of the page's when Velluma chooses where a value goes.
- Where a stronger rule sets `inline-size` or `block-size`, a change of `width` or `height` is saved though the page
  does not show it.
- Taking a grade off also removes a value you typed yourself when it is exactly the grade's, and a rule that was empty
  before.
- On a page without a written `<html>`, or one made of components, merging or detaching a class is refused when a rule
  nested in another one sets the same property.
- `velluma grade motion --seat` is refused on a site that already has a reduced-motion rule for the same link.
- On a site with a Google Fonts link, or with some kinds of script, a recolour can leave a colour that is held in a
  variable, and does not always name it.
- The browser inside Velluma is Chromium 156.0.8078.100, as in rc.11. What Google has mended since then comes with the
  next release. Open only sites you trust in the preview.
- Where a rule sets the same property in more than one place, for example outside and inside `@media`, an agent's
  `style` changes the one outside, or the first, and does not ask.

## [0.1.0-rc.11] - 2026-12-24

### Security

- The browser inside Velluma is Chromium 156.0.8078.100. It closes CVE-2026-125350, which attackers use. After the
  update, start open windows again and reconnect your agents: what was open before keeps running the old version.

### Removed

- `velluma autofix` no longer writes, and without `--dry-run` it is refused. It measured one page, and the rule it
  changed could style others: grey text mended on a white page went dark on a black one. `--dry-run` still shows the
  changes. Run `velluma check`, then set the value with `velluma style`.
- The `autofix` tool has left the `all` and `agent` lists (132 and 31 tools). An agent that still calls it is told to
  use `check` and `style`.
- Grade has no "Fix contrast" button. Its checks still show which text is too pale.

## [0.1.0-rc.10] - 2026-12-22

### Added

- History says what each change did: the rule or element, the value before and after, the file and the line. When a
  row cannot tell all of it, it says "and more".
- "Undo this change" takes back one older change and keeps the later ones.
- Velluma for Windows 10 (1809) or later, 64-bit. One PowerShell line installs it for your user, without administrator
  rights. The program is not signed yet.
- Sections inside a layout component or a Vue slot can be moved, copied and removed in Astro, Vue and Svelte, and a
  new block can go beside them.
- Text beside `{value}`, `{' '}`, a block tag or a comment can be edited in Astro, Vue and Svelte.
- Astro elements inside `{ok && …}` or `.map(…)` are listed, and their class, attributes and children can be edited.
- A class or link already written on a component can be changed. Nuxt 4's `app/components` is found.
- An agent can look at a page at 2560 px, one screen at a time, and at the places where two sections meet. One or two
  pages come at full size.
- Page checks give advice on layout: an empty half beside a text, one fact repeated in many places, a sentence said
  twice, an inner page that opens like the home page.
- `clamp()` and `var()` show as they are written. While you type a number over one, a note compares the size at 390,
  768 and 1280 px.
- `.scss` files written as plain CSS can be edited. Files that use Sass features are refused with the file and the
  line.

### Changed

- The window shows values and selectors as your files write them. This turns on once for everybody; "Friendly values"
  brings the old wording back and stays.
- A value you type goes into the rule that sets it today, on Tailwind sites too. A rule for a whole kind of element,
  such as `p`, stays as it is, and the element gets a class of its own. `velluma style` and an agent's style edits do
  the same, and `velluma style` asks for `--yes` before it changes a rule that other elements share.
- An edit whose place the sources do not prove is refused, with the file and the line in the way.
- A button in the panel, or a drag or an arrow key on the canvas, leaves a shared rule alone and gives the element a
  class of its own. When it can take none, the window says how many other elements the shared rule changes and writes
  it when you press again.
- With `velluma mcp --tools direct`, an agent that starts a new site writes the home page first, looks at it on a
  phone and a desktop and reworks it before it adds other pages. Existing sites work as before.
- A refused edit in an Astro, Vue, Svelte or JSX file names the element, its line, the cause and the next step.
- A page check warns when a date, an amount or a unit is split across two lines and when one long word stands alone at
  the end of a heading. A strict check can fail on a page that passed before.
- "Changed files", "Open in editor" and "Open in browser" work on a plain folder. "Changed files" also works in a site
  inside a larger repository, a worktree or a submodule.

### Fixed

- Letters typed right after a click or an Undo go into the text.
- Words typed after a bold word or a link stay in that part of the paragraph, also when the page is read again while
  you type. Before, they could replace the words in front of it.
- Heavy pages no longer stall Velluma: many elements under many rules, long selectors, deep nesting, long chains of
  variables, very large photographs.
- A comment in an Astro or Svelte file no longer blocks the elements after it.
- `velluma grade` names a read-only file and fails instead of reporting success.
- When the open folder disappears, the panels empty and the message says what to do. Everything comes back with the
  folder.
- Moving or removing a section keeps the blank lines between sections.
- When an agent cannot be connected, the reason no longer covers the Copy button of the command to run by hand.
- "Saved" no longer hides an edit without an effect: the window says that the old value still shows and which rule
  wins.
- Turning one button gray no longer turns the whole page gray.
- A click on a repeated link, such as one in the footer that the header has too, no longer selects the other one.
- After a refused click nothing stays selected, so the next value cannot go to the element chosen before.
- On a page that moves by itself, the panel stays open and what you type is kept.
- A site served under a base path opens on its page instead of a 404.
- The canvas shows a changed file at once instead of keeping the old page.
- Dragging a card drawn by a loop no longer stacks every copy on the same cells.
- An empty box with an id gets a frame, handles and its style sections, and the right-click menu opens on a box
  without words.
- Resize handles follow the edge that moves on boxes held on the right or at the bottom.
- The corner handle works on an element that shares its rule with others, such as the title of one card.
- Every Ctrl+D counts, also several in a row on a busy computer. Before, a lost copy made a later Ctrl+Z take back an
  older change.
- The Tailwind field offers classes once you type. Before, a list stood open under the empty field and its rows did
  nothing.
- `VISUAL` or `EDITOR` can name a quoted path with spaces.

### Security

- Updated the script engine of `velluma mcp --tools code`, `lean` and `batch` past several memory faults
  (RUSTSEC-2026-0709).
- An agent's scripts no longer run on Windows, where nothing keeps them from your files and the network. The three
  profiles name `--tools direct` instead.
- On Linux, even a fault in the script engine no longer lets an agent's script empty, delete, rename or link a file,
  change its permissions, or signal another program.
- Links, attributes, styles, SEO fields, structured data and new blocks refuse `//host` addresses and unsafe schemes
  such as `javascript:`. An address that is already in your file is left alone.
- Velluma reads a git repository without the repository's own configuration, so a site's filters, hooks and monitors
  never run.

## [0.1.0-rc.9] - 2026-12-21

### Added

- Added colour layers for one surface or CSS selector. The CLI accepts `--scope` and the MCP tools `grade` and
  `look_stack` accept `scope`.
- Added folder imports and starter sites to Velluma Web. The dashboard shows the account's site limit.
- Made the seven search tools available to hosted agents.
- Direct MCP accepts `path` and `contents` for one file. Use `files` for several files or exact replacements.
- Direct compares the first screen across widths. When a saved HTML page is missing from the requested images,
  the reply includes a `view` call for the missing widths.

### Fixed

- Direct accepts a valid JSON array sent as text in `files`. A malformed array reports its line and column and
  leaves every file untouched.
- Plus aliases of the same mailbox share one Velluma Web account and one site limit.
- Importing a framework source ZIP prompts you to upload the built folder.
- Web error messages omit server folder paths and command-line instructions.
- Sign-in emails put the code first in the subject and show it large. They no longer print a raw timestamp.
- The preview can serve a replacement static site folder without reopening the site.
- Undo now follows each Duplicate in keypress order, even while the editor is still making copies.
- A custom zoom stays in the Settings field when the folder list arrives. Out-of-range values show one message.
- Published HTML now revalidates after a rollback.
- Search checks now flag unsafe addresses in JSON-LD, including nested image URLs.
- The editor recognises a read-only site folder on open. Agent style edits check the target page before staging.
- A second launch can offer the same folder again after Messages is cleared.
- Clicking the same text twice opens it for editing even when the first click is still waiting for the page.
- Keys pressed while a text is opening go into that text in order, including Backspace and Delete.

## [0.1.0-rc.8] - 2026-12-20

Release builds for this candidate ship Linux x86_64 first. Fixes the `0.1.0-rc.7` test pass: page switches, read-only
files, unsafe addresses in search fields, Undo after fast duplicates and a second launch with another folder.

### Added

- Adds a Choose list of the site's images to the social image fields, a typed zoom percentage in the zoom list and a
  custom default zoom in Settings (10 to 400 %).
- Adds a drop zone and a staged, checked ZIP import to Velluma Web.
- Adds `unread` to `seo check` answers and `json_ld_refusal` to each page's `head`.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.8.
- Counts Velluma Web seats by mailbox, so plus-aliases of one address share a seat.
- Opens a JSON-LD block with the file's own numbers and key order.

### Fixed

- Opening a page switches the canvas and every inspector tab in one step; a read-only page binds the Page tab
  read-only instead of leaving it on the previous page.
- `seo check` checks read-only pages; every MCP write tool refuses read-only files and folders before staging.
- Refuses non-web addresses in canonical, `og:url` and social image fields (`UNSAFE_URL`).
- Keeps one duplicate per `Ctrl+D` in a fast burst and holds `Ctrl+Z` behind them.
- Hands a second `velluma <folder>` to the open window, which offers Open folder.
- Shows a new sitemap's lines in its review, says when a review is dropped, ends a colour pick on Escape, and keeps
  `light-dark()` colours and unsaved SEO list drafts.
- Names a file once in CLI refusals, describes read-only folders in words, and keeps `direct` `undo` refusals one JSON
  object.

## [0.1.0-rc.7] - 2026-12-19

Release builds for this candidate ship Linux x86_64 first. Adds the full `seo` search-details family across core, CLI,
MCP, the desktop window, and Velluma Web, refines shell motion primitives with full reduced-motion support, retires the
legacy `page-metadata` routes, and fixes Direct stroke-overlap, canvas colour, and early MCP refusal bugs from `0.1.0-rc.6`.

### Added

- Adds the `seo` command family (`seo check`, `seo set`, `seo links`, `seo jsonld`, `seo robots`, `seo sitemap`,
  `seo llms`) and matching `seo_*` MCP tools covering 33 head fields, robots directives, `hreflang` and feed alternates,
  11 JSON-LD presets plus strict raw JSON-LD editing, `robots.txt` crawler groups and presets, `sitemap.xml`, and
  `llms.txt`.
- Adds a Page tab in the right inspector and a docked SEO sheet sharing one store and one `op?family=seo` route across
  the desktop window and Velluma Web, with live desktop/mobile SERP width gauges, social previews, heading outlines,
  all-pages overview, and pre-apply sitemap review.
- Adds search findings for broken links, missing business structured data, invalid or missing self `hreflang` entries,
  and `noindex` pages listed in `sitemap.xml`.
- Adds paint-only shell motion primitives: gliding inspector segmented controls, anchor- and pointer-origin menus, and
  a 400 ms `aria-busy` progress indicator on long-running buttons.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.7 (133 tools in `all.tools.json`).
- Retires the legacy `page-metadata` and `page-metadata-propose` routes and `#page-metadata` fields in favor of
  `op?family=seo` while keeping legacy page-metadata replay intact for existing journals.
- Moves section slides onto the shell's `--t-enter` and `--ease` tokens and stops all endless shell animations under
  both `prefers-reduced-motion: reduce` and the Settings `Reduce interface motion` switch.

### Fixed

- Reports thick SVG strokes through labels and the axis a crop misses in Direct checks.
- Accepts every CSS colour syntax a colour control can write in canvas style updates.
- Refuses MCP writes that the site cannot accept before holding them for approval.
- Cleans up temporary test folders on pass or failure in the web and agent suites, and removes unused source files.

## [0.1.0-rc.6] - 2026-12-18

Release builds for this candidate ship Linux x86_64 first; Windows 11 x86_64 desktop parity and packaging are
qualified in source and tested on Windows 11 ahead of published Windows archives. Adds Checkpoints in the window and
Direct tools, Direct visual-check improvements, hosted Direct tools and readiness checks in Velluma Web, and a
`wasmtime` security update.

### Added

- Runs the Windows preview inside Chromium's sandbox via CEF's `bootstrap.exe` launcher, with strict activation checks
  and ignored browser command-line switches.
- Adds `velluma private` and conditional `--restore` on Windows, with an in-window prompt when a site folder allows
  changes by other accounts (`node_modules` is skipped and named in the output).
- Adds Windows packaging for `.tar.gz` updater archives, `.zip` installer archives, dual-digest release signing, an
  Inno Setup 6 per-user installer, and WinGet manifest generation (executables remain unsigned in this candidate).
- Adds Checkpoints to the window top bar and Direct MCP tools to list, compare, and save checkpoints.
- Adds SVG label stroke-overlap checks and defects-first ordering in Direct checks.
- Serves Direct MCP tools on hosted Velluma Web sites and adds a lock-free `/readyz` readiness endpoint.

### Changed

- The command schema is captured from Velluma 0.1.0-rc.6.
- Updates `wasmtime` to `50.0.5` for `RUSTSEC-2026-0691`, `RUSTSEC-2026-0692`, and `RUSTSEC-2026-0693`.
- Improves read-only messages on network and non-NTFS paths that do not report file identity, sharing one root reader
  across pages and assets.

### Fixed

- Completes Windows NTFS saving, undo, recovery, and interrupted-replace handling across elevated, unelevated desktop,
  and standard accounts, along with PowerShell command quoting.
- Keeps data folders created during elevated Windows runs owned by the current user with inheritable access, and keeps
  elevated window, render, and observation launches in place with `--do-not-de-elevate` so arguments and environment are
  preserved.
- Disables implicit Vulkan layers (and pins software rendering to SwiftShader) on Windows so third-party overlays and
  recorders do not load into the GPU process.
- Keeps pending unpublish state until the domain is down and improves narrow hosted menu readability in Velluma Web.
- Enforces the sending agent's write guard on MCP writes and reports read-only files clearly when saving.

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
