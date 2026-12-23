# MCP tools

Generated from the tool catalog; do not edit by hand.

This table is every tool, the default `--tools all`. With `--tools agent`, tools/list shows `brief`, `directions`, `direction`, `guide`, `site_map`, `look`, `render`, `check`, `autofix`, `page_new`, `write`, `inspect`, `text`, `attr`, `style`, `css_rules`, `apply`, `insert`, `move`, `delete`, `tokens`, `fonts`, `font_add`, `asset_add`, `asset_crop`, `asset_resize`, `asset_responsive`, `grade`, `undo`, `redo`, `history`, `logs` and `more`; `more` lists the rest by name and runs any of them by name with its arguments. Every tool here still answers tools/call under either profile.

| Tool | Takes | Does |
| --- | --- | --- |
| `info` |  | Open a site and list its HTML and CSS files with their digests. |
| `pages` |  | List every page with route, file, format, title and links. |
| `site_map` |  | Map page titles, headings, linked stylesheets, confirmed class owners and gaps in coverage. |
| `links` | `broken?`, `file?` | List the links of one file, or of every page; with broken, the addresses that lead nowhere. Gives the element numbers link_set takes. |
| `repeated` |  | List the shared fragments of the plain HTML pages, with the pages that hold each. Gives the element numbers repeated_edit takes. |
| `repeated_edit` | `digest`, `element`, `file`, `name?`, `source?`, `text?`, `value?` | Rewrite one shared fragment on every page that holds it, with source, text, or name and value. Takes the fragment from repeated and the page digest from info or find_elements; plans unless dry_run is false. |
| `page_new` | `contents?`, `file?`, `format?`, `nav?`, `replace?`, `route?`, `title?` | Make a new page: a route in the site's own format, or a file with its contents, an .html page or a .css stylesheet. Use `site_map` to see the existing pages. A route can also add a nav link. |
| `page_copy` | `from`, `to` | Copy a page to a new route and adjust its relative links, from one route to another. |
| `page_rename` | `from`, `to` | Move a page to a new route and rewrite every link to it. Plans unless dry_run is false. |
| `page_delete` | `retarget?`, `route` | Remove a page and retarget the links that point to it. Plans unless dry_run is false. |
| `link_set` | `attr?`, `digest`, `element`, `file`, `to` | Point one link at a new address. Takes the element number from links, the page digest from info or find_elements, and the new address in to. |
| `component_extract` | `digest`, `element`, `file`, `name` | Move one element of a component file into a new component and import it; on a plain HTML page, name the element a component and link its copies. Takes the page digest from info or find_elements. Plans unless dry_run is false. |
| `component_use` | `digest`, `element`, `file`, `name`, `placement` | Place a copy of a plain HTML component against an element of a page with the first copy's values. Takes the component name from find_components and the page digest from info or find_elements; plans unless dry_run is false. |
| `component_slot_add` | `digest?`, `element?`, `file`, `name`, `slot?` | Add a named slot to an HTML component's copies, with element and the page digest from info or find_elements. With slot, write one into a code component's definition in file, with neither. Plans unless dry_run is false. |
| `component_slot_set` | `digest`, `element`, `file`, `name`, `source` | Set the inner markup of one copy's slot of a plain HTML component, or the children of one component use in a code file. The source must be well-formed HTML. Takes the page digest from info or find_elements. Plans unless dry_run is false. |
| `component_reset` | `digest`, `element`, `file`, `name` | Put one copy's parameter or slot of a plain HTML component back to the first copy's value, or drop a prop from one code use. Takes the page digest from info or find_elements. Plans unless dry_run is false. |
| `component_where_used` | `name` | List every use of a component across the site with file and line, for plain HTML copies and code components alike. |
| `new` | `confirm?`, `name`, `parent`, `starter?` | Write a new site into a missing or empty folder beside a served site; plans unless dry_run is false. The folder is outside the site; undo skips it; the answer lists what to remove. |
| `write` | `drops?`, `files`, `look?` | Write files in one undoable change: contents whole, or edits (exact old to new; all:true for every match). look: up to 3 pages to see after. Example: write {"site":".","files":[{"path":"a.css","edits":[{"old":"red","new":"blue"}]}]}. |
| `find_elements` | `after?`, `file`, `kind?`, `limit?`, `select?`, `text?` | List an HTML, JSX, TSX, Astro, Vue, Svelte or Markdown file's elements with their numbers and its digest; call it first. Takes kind, select, text, limit, after, and answers total, returned and next; Markdown takes none of them. |
| `find_text` | `after?`, `file`, `limit?` | List the editable text of one HTML file with element numbers and its digest. Read it, then call text with the digest and a number. Answers total and next; default page is 100 rows, and next goes in after for the following page. |
| `find_css` | `after?`, `file`, `limit?`, `property?`, `selector?` | List the CSS declarations of one stylesheet with selector, property, value, occurrence and digest; style takes the digest. Answers total and next. Default page budget is 40 rules and 9,000 bytes of rows. |
| `find_similar` | `element`, `file` | List the elements like one component element: the same component or class set, in every markup file. Takes an element number from find_elements. |
| `find_components` |  | List every component the project defines, with props and uses, and every use the editor cannot prove. |
| `component_of` | `component?`, `element?`, `file` | Find a component's definition from one of its instances (file and element), or its instances from the definition (file and component). |
| `find_keyframes` |  | List every @keyframes block with its stops, use counts and the files that did not parse. |
| `token_coverage` | `file` | Report whether one stylesheet has complete CSS variable coverage. |
| `text` | `block?`, `definition_instances?`, `digest?`, `element?`, `expected_text?`, `file`, `select?`, `text_node?`, `to` | Change the words on a page. Take the number and digest from `look` or its element listing. Send element for HTML, text_node for components, or block for Markdown. HTML also accepts select alone. |
| `frontmatter` | `digest`, `file`, `key`, `to` | Change one frontmatter value of a Markdown or MDX page, such as its title. Takes the file digest from info, the key and the new value. |
| `attr` | `definition_instances?`, `digest?`, `element?`, `file`, `name`, `select?`, `to` | Change an attribute on a page: any one the element takes (class, src, alt, href, id, lang, rel, aria-*, data-*), in HTML or component files. Use the digest and number from `look` or its element listing, or send select for HTML. |
| `insert` | `alt?`, `css?`, `digest?`, `element?`, `file`, `href?`, `kind?`, `level?`, `on_conflict?`, `placement`, `select?`, `src?`, `text?`, `tree?` | Add a paragraph, link, image, section or heading (level 1-6), or a tree of elements with its CSS, to a page. Digest and number come from `look`; pass kind or tree. In HTML, select can replace element and digest. |
| `duplicate` | `digest`, `element`, `file` | Copy one element of an HTML, JSX, TSX, Astro, Vue or Svelte file next to itself. Use the digest and number from `look` or its element listing. |
| `delete` | `digest?`, `element?`, `file`, `select?` | Remove one element and what it holds from a page. Use the digest and number from `look` or its element listing. |
| `move` | `anchor`, `digest?`, `element?`, `file`, `placement`, `select?` | Move one element before or after another, or inside a container, in the same file. Use the element listing in `look` for the digest and both numbers. |
| `group` | `digest`, `elements`, `file`, `tag` | Wrap adjacent sibling elements of one file in a container. Use the element listing in `look` for the digest and numbers, and pass the numbers in elements with a tag. |
| `ungroup` | `digest`, `element`, `file` | Remove a container and keep what is inside it. Use the digest and number from `look` or its element listing. The container may have only class and title attributes. |
| `batch` | `action`, `anchor?`, `placement?`, `targets` | Duplicate, delete or move several component elements, across files, as one change with one Undo. Use the element listing in `look` for each digest and number. Plans unless dry_run is false. |
| `style` | `block?`, `changes?`, `conditions?`, `digest?`, `edits?`, `element?`, `file?`, `if_absent?`, `inventory?`, `new_class?`, `occurrence?`, `property?`, `rules?`, `select?`, `selector?`, `state?`, `style_element?`, `to?`, `width?` | Change how the site looks. Start with look for the applied declaration and its source digest. Use its revision handles for more rules or elements. Pass one target and the property to change. |
| `css_rules` | `digest`, `file`, `rules` | Write many rules of one stylesheet in one plan and one Undo. Each rule sets the declarations it holds and adds the rest; a rule the sheet lacks is created after the others. |
| `apply` | `ops` | Many edits in one call and one Undo. Ops run in order, each seeing the ones before; an insert's `as` names its root as $name for a later `target`. One refusal writes nothing and names the op. Plans unless dry_run is false. |
| `layout` | `align?`, `areas?`, `axis?`, `class?`, `column_gap?`, `digest?`, `element?`, `file`, `gap?`, `justify?`, `kind`, `padding?`, `row_gap?`, `select?`, `state?`, `tracks?`, `width?`, `wrap?` | Make an element a stack, grid or block container: direction, wrap, gap, padding, alignment, tracks, areas. Writes the fewest declarations and keeps clamp() and var() as authored. Plans unless dry_run is false. |
| `size` | `axis`, `class?`, `digest?`, `element?`, `file`, `max?`, `min?`, `mode`, `select?`, `state?`, `value?`, `width?` | Size a child along width or height as fixed, hug or fill for its parent's layout. Refuses with a reason when the parent's layout cannot be proven or cannot honour it. Plans unless dry_run is false. |
| `intent` | `element`, `file` | Read an element as a layout kind, direction, wrap, gap, padding, alignment and tracks, plus each child's sizing mode, as authored with a certainty per field. |
| `colors` |  | List every literal color in the site's CSS and where it is used. |
| `recolor` | `from`, `to` | Replace one color everywhere the CSS uses it. Plans unless dry_run is false. |
| `tokens` |  | List every design token with type, value, alias target, base value through its alias chain, value per mode, file, uses and the locators style changes takes. |
| `conditions` |  | List the site's condition axis: viewport, container, scheme and motion queries with width and rule count, the direction (mobile-first, desktop-first or mixed), and Tailwind screens. |
| `token_new` | `tokens` | Create several design tokens, such as a type or spacing scale, in one change. A row gives a value, or an alias naming a declared token, written as var(--x). Plans unless dry_run is false. |
| `token_mode` | `condition?`, `name`, `selector?`, `tokens` | Redefine declared tokens in one block, under a selector such as [data-theme=dark] or a condition such as @media (prefers-color-scheme: dark), as one change. Plans unless dry_run is false. |
| `token_scale` | `base`, `down?`, `fluid?`, `kind`, `max_ratio?`, `max_width?`, `min_width?`, `names?`, `ratio?`, `steps?`, `up?` | Write a type or space scale as tokens in one change. Type: base px and ratio, steps down and up, optionally fluid with clamp(). Space: base px and a list of multiples. Plans unless dry_run is false. |
| `grade` | `axis`, `base?`, `brand?`, `contrast?`, `corner?`, `density?`, `display?`, `distance?`, `easing?`, `edge?`, `from?`, `ground?`, `grouping?`, `hue?`, `radius?`, `radius_px?`, `ratio?`, `role?`, `saturation?`, `scope?`, `seat?`, `shadow?`, `speed?`, `temperature?`, `tempo?`, `text?`, `tint?` | Grade the whole site. show reads its design system; adopt makes literals tokens, no visible change (on a client's site only when asked); colour, type, space, shape and motion move every value of a kind. Plans unless dry_run is false. |
| `hardcoded` |  | List repeated literal colors, fonts, sizes and spacings in CSS, with counts; design literal-promote makes one a token. |
| `fonts` |  | List the font families the site uses, with its @font-face rules and font links. |
| `text_styles` |  | List named text styles: classes that hold font family, size, weight, line height and letter spacing. |
| `font_add` | `family`, `file?`, `source`, `stylesheet?`, `weights?` | Add a font to the site: google writes an @import, local an @font-face for a project file, bundled copies one of Velluma's open-licence families into fonts/. Plans unless dry_run is false. |
| `design` | `action`, `conditions?`, `create?`, `fallback?`, `family?`, `file?`, `kind?`, `literal?`, `map?`, `name?`, `selector?`, `styles?`, `to?`, `token?`, `value?` | Change the design system in one change: token-save, -create, -rename, font-assign, literal-promote, text-style-save, -create, -rename, palette-grade, rule-remove or import-remove. Plans unless dry_run is false. |
| `keyframe_edit` | `action`, `name`, `new_name?`, `path?`, `percent?`, `property?`, `stops?`, `to_percent?`, `value?` | Edit a CSS keyframes block. To create several stops together, pass path and stops. Plans unless dry_run is false. |
| `props` | `action`, `component?`, `default?`, `element?`, `expected_sha256?`, `file`, `kind?`, `name`, `new_name?`, `type?`, `value?`, `values?` | Edit component props. To set or remove a prop on one source use, pass its file, element and expected_sha256 from find_components or component_of. Plans unless dry_run is false. |
| `scene_add` | `angle?`, `aspect?`, `background?`, `colour?`, `distance?`, `label?`, `light?`, `max_height?`, `metalness?`, `motion?`, `name`, `object`, `page`, `place?`, `roughness?`, `shading?`, `where`, `wireframe?` | Experimental. Put real 3D on a page: a lit, animated object in a canvas, drawn by three.js copied into the site's own assets (no CDN). One change, one undo. Plans unless dry_run is false. |
| `scene_set` | `action?`, `angle?`, `aspect?`, `at?`, `background?`, `colour?`, `distance?`, `duration?`, `easing?`, `file?`, `intensity?`, `key?`, `label?`, `light?`, `loop?`, `max_height?`, `metalness?`, `motion?`, `name`, `node?`, `node_name?`, `page?`, `place?`, `poster?`, `rig?`, `rotation?`, `roughness?`, `scale?`, `shading?`, `shape?`, `surface?`, `translation?`, `trigger?`, `where?`, `wireframe?` | Experimental. Change a 3D scene by name: a module scene's parameters (the rest keep their values), or with action one edit of a glTF scene in scenes/<name>.gltf, staged first. Plans unless dry_run is false. |
| `scene_remove` | `name`, `page` | Experimental. Remove a 3D scene by name: its canvas, script and module, and the three.js copy when it was the last scene. Undo restores them. Plans unless dry_run is false. |
| `timeline_add` | `name`, `page`, `stylesheet`, `tracks` | Choreograph a sequence of animations across several elements, with triggers and stagger, as plain CSS in the site's stylesheet. One change, one undo. Plans unless dry_run is false. |
| `timeline_set` | `name`, `page`, `stylesheet`, `tracks` | Replace the tracks of a timeline by name. Plans unless dry_run is false. |
| `timeline_remove` | `name`, `page?`, `stylesheet` | Remove a timeline by name: its block and, when it was the last to need it, its script. Undo restores them. Plans unless dry_run is false. |
| `blocks` |  | List the blocks add and compose take, each with its group, its copy slots and its link slots (links, when it has any). |
| `looks` |  | List the looks look_apply and compose take, each with its suits, fonts and tokens. |
| `add` | `block`, `copy?`, `file?`, `into?`, `src?` | Add one block by name as the last child of the page's main, or of the element given by into. Creates and links a stylesheet when the page has none; a Tailwind site gets utility classes. |
| `look_apply` | `name` | Write a look's tokens and fonts in one change, setting tokens that exist and adding the rest. Plans unless dry_run is false. |
| `compose` | `brief`, `file?` | Compose a page from a brief with one Undo: look, head, and sections with copy and links by slot. Reports unlinked links and not_set head fields. Plans unless dry_run is false. |
| `motion_list` |  | List the site's motion: each animating or transitioning rule with trigger, keyframes and reduced-motion coverage, plus every @keyframes block. |
| `motion_transition` | `delay?`, `digest`, `duration`, `easing?`, `element`, `file`, `property`, `state?`, `width?` | Add a transition to an element's rule, with a prefers-reduced-motion rule that turns it off. State or width scopes it. Plans unless dry_run is false. |
| `motion_enter` | `delay?`, `digest`, `duration?`, `effect`, `element`, `file`, `stagger?` | Animate an element in as it scrolls into view with scroll-driven CSS inside @supports, a shared @keyframes block and a reduced-motion rule. Stagger puts it on each child. Plans unless dry_run is false. |
| `motion_scroll` | `digest`, `element`, `file`, `from`, `property`, `timeline?`, `to` | Link transform or opacity to scroll for parallax and progress, on a view() or scroll() timeline inside @supports, with a reduced-motion rule. Plans unless dry_run is false. |
| `motion_hover` | `digest`, `element`, `file`, `lift?`, `scale?`, `tint?` | Give an element a lift, scale or tint on :hover and :focus-visible, with the transition that eases it and a reduced-motion rule. Plans unless dry_run is false. |
| `motion_toggle` | `digest`, `file`, `target`, `trigger` | Make a button open and close an element with popovertarget and popover. The target needs an id; a trigger that is not a button is refused. Plans unless dry_run is false. |
| `motion_record` | `at?`, `delay?`, `digest`, `duration?`, `easing?`, `element`, `file`, `on`, `property`, `source?`, `stagger?`, `to` | Record one keyframe: the element takes property: to at the playhead, in its own @keyframes block for that trigger, with the rule that drives it and a reduced-motion rule. Plans unless dry_run is false. |
| `style_object_list` |  | List every class as a style object: rules per condition and state, variants, where it is used, and the site's variant naming convention. A Tailwind site returns its repeated utility groups, read-only. |
| `style_object_create` | `declarations`, `file?`, `name` | Create a class with declarations in a stylesheet. Refuses a name the site already uses, and a Tailwind site, where `layout` and `style` apply. |
| `style_object_apply` | `digest`, `elements`, `file`, `name` | Add a class to elements of one file, in HTML, JSX, Astro, Vue or Svelte (`class` or `className`). Plans unless dry_run is false. |
| `style_object_fork` | `declarations?`, `digest?`, `elements?`, `file?`, `from`, `name` | Make a variant of a class in the site's convention (`.card--featured` or `.card.is-featured`), applied to any named elements. Without declarations it starts as a copy of the base. Plans unless dry_run is false. |
| `style_object_detach` | `digest`, `element`, `file`, `name` | Move one element's inline style and the rules matching only it into a new class, keeping its computed style. Refuses, naming the winning rules, when the result would change. One Undo. Plans unless dry_run is false. |
| `style_object_merge` | `from`, `into` | Rewrite every use of one class to another across files and remove the first class's rules, when their declarations are compatible. Refuses with the list of conflicts when they differ. One Undo across files. Plans unless dry_run is false. |
| `style_object_state` | `declarations`, `name`, `state` | Write a state of a class as a selector: `.card:hover`, `.card:focus-visible`, `.card[aria-expanded="true"]`. The rule goes in the site's order, hover before active. One Undo. Plans unless dry_run is false. |
| `seo_check` | `file?` | Read each page's head fields, robots directives, alternates, JSON-LD, social image and headings, whether each is editable and why not, values pages share, robots.txt, sitemap.xml, llms.txt and search findings. `file` narrows to one page. |
| `seo_set` | `digest?`, `fields?`, `file?`, `pages?` | Set or remove head fields on one page (`file`, `digest`, `fields`) or several (`pages`) as one undoable change; null removes. Refuses read-only heads and computed or doubled fields. Plans unless dry_run is false. |
| `seo_jsonld` | `digest`, `edit`, `file` | Add, replace or remove one JSON-LD block in a page head, from a preset such as Organization, Event or BreadcrumbList, or raw JSON. Refuses JSON that is not strict and a body holding `</script` or `<!--`. Plans unless dry_run is false. |
| `seo_links` | `digest`, `feeds?`, `file`, `hreflang?` | Replace a page's hreflang alternates, its feed links, or both, as one undoable change; kept rows keep their bytes. Refuses a language Google does not read, a relative address and a head a component writes to. Plans unless dry_run is false. |
| `seo_robots` | `digest?`, `groups?`, `preset?`, `sitemap?`, `sitemaps?`, `text?` | Write robots.txt in the served root: a crawler preset or crawler groups (leading comments and Sitemap: lines kept), the Sitemap: lines, or the whole text. Omit digest when there is no robots.txt. Plans unless dry_run is false. |
| `seo_sitemap` | `digest?`, `origin` | Regenerate sitemap.xml in the served root from the site's pages, leaving out noindex, canonical-elsewhere and dynamic routes; the plan lists URLs added, dropped and skipped. Plans unless dry_run is false. |
| `seo_llms` | `digest?`, `origin?`, `text?` | Write llms.txt in the served root: from the site at `origin` (its name, home description and every page sitemap.xml would list), or the whole `text`. Omit digest when there is none. Plans unless dry_run is false. |
| `surfaces` | `file?` | List the sections of plain HTML pages in source order: element number, tag, label, surface (ground, alternate, inverse or accent) and line. Sections are the children of main plus a body-level header and footer, else the children of body. |
| `surface` | `colour?`, `digest`, `element`, `file`, `to?` | Set a surface role with to, or set one HTML section's inline background with colour. Both take the page digest surfaces returned with the element. Each save has one Undo. Plans unless dry_run is false. |
| `composition` | `by?`, `digest`, `element`, `file`, `form?`, `ink?`, `move`, `off?`, `words?` | One composition move on an element: bleed (surface to the viewport edges), two-tone (last words in a second ink), overlap (into the next section) or form (hero columns swapped or stacked). Kept if it holds at 360, 768, 1440 px. One Undo. |
| `place` | `columns`, `digest`, `element`, `file`, `layer?`, `new?`, `rows`, `span?`, `width?` | Put an element on cells of its parent's grid stage, or with new draw a box or text on cells inside element, the stage. Columns and rows count from 1 as A or A-B. One Undo. Plans unless dry_run is false. |
| `direction` | `base?`, `corner?`, `density?`, `digest?`, `easing?`, `edge?`, `ground?`, `grouping?`, `mode?`, `ratio?`, `seat?`, `seed?`, `stylesheet?`, `tempo?`, `tint?` | Give the site a direction: ground (seed, tint) re-derives colours; ratio, density, corner, edge and tempo move axes; mode accept_authored keeps a first stylesheet as written. One Undo. Plans unless dry_run is false. |
| `look_stack` | `add?`, `entries?`, `flatten?`, `layer?`, `on?`, `refresh?`, `remove?`, `rename?`, `scope?`, `sheet?`, `strength?`, `to?` | List the look stack's layers, or change one: add entries, switch it, set its strength or its part of the site, move, rename or remove it. The site's own rules stay as written; each change is one Undo. Plans unless dry_run is false. |
| `distance` | `file?`, `mark?` | How far a page's look is from its mark, as a number from 0 with three parts (tokens, surfaces, layout), read from the render at 360, 768 and 1440 px. mark saves the page's look as the new mark. Informs; refuses nothing. |
| `references` | `action`, `folder?`, `name?` | Up to five trusted pages kept as references, each measured into its system (type scale, pairing, grid, density, colour). add renders a frozen folder outside the site and runs its scripts there; distance then sets the page against each. |
| `assets` |  | List every image with its uses and whether it is used, unsure or unused, plus broken addresses. |
| `asset_add` | `alt?`, `attr?`, `digest?`, `element?`, `file?`, `name`, `source` | Copy an image into the site's asset folder under a safe name. To set it on a page element, use the file, digest and number from `look` or its element listing. Limit 8 MiB. |
| `asset_replace` | `confirm?`, `path`, `source` | Swap an image's bytes so every use follows. An image with unsure uses is refused unless confirm is true. |
| `asset_optimize` | `confirm?`, `max_width?`, `path`, `to?` | Make a PNG or JPEG smaller, at most max_width pixels wide, or convert it with to webp. Unsure uses need confirm. |
| `asset_crop` | `alt?`, `attr?`, `confirm?`, `element?`, `every?`, `file?`, `height`, `path`, `to?`, `width`, `x`, `y` | Save a cropped copy of an image beside it: the frame x, y, width and height in the source image's pixels. Plans unless dry_run is false. |
| `asset_resize` | `alt?`, `attr?`, `confirm?`, `element?`, `every?`, `file?`, `path`, `to?`, `width` | Save a resized copy of an image beside it, scaled to width with its proportions kept. Plans unless dry_run is false. |
| `asset_responsive` | `digest`, `element`, `file`, `path`, `sizes?` | Make an image responsive with a srcset of resized copies on one element. Use the page digest and number from `look` or its element listing. Plans unless dry_run is false. |
| `asset_remove` | `confirm?`, `path` | Remove an image that no page uses. A proven use refuses, unsure uses need confirm. Plans unless dry_run is false. |
| `undo` | `last?`, `receipt_id?`, `since?` | Take back a saved change by its receipt id, or the newest with last: true; give exactly one. Read history for the ids. |
| `redo` | `last?`, `receipt_id?` | Bring back an undone change by the receipt id of its undo, or the newest with last: true; give exactly one. Refuses when the file changed since. |
| `status` |  | Report the state of one operation by id, or the project and recent history. Call it to learn whether a retried change landed. |
| `history` | `receipt?` | List the recorded receipts, newest first. Read it for the ids undo and redo take; with receipt, only that one. |
| `recover` | `yes?` | Report what the site's save history held unfinished; with yes true, settle it. Call it after a crash, before any other edit. |
| `snapshots` |  | List the site's named snapshots with file counts and sizes. Read it before snapshot_compare, snapshot_restore or snapshot_delete. |
| `snapshot_save` | `name` | Save the site's source and asset files as a named snapshot. Call it before a risky change; credential files and files over 8 MiB are left out. |
| `snapshot_compare` | `name`, `with?` | Compare a snapshot with a second one, or with the current site: added, removed and changed files. Read snapshots first. |
| `snapshot_restore` | `name` | Restore the site's files to a snapshot as one change that undo reverses. Read snapshot_compare first; plans unless dry_run is false. |
| `snapshot_delete` | `name` | Delete a snapshot. Read snapshots first; names what would go unless dry_run is false. |
| `render` | `baseline?`, `dev_url?`, `full_page?`, `height?`, `page?`, `pages?`, `states?`, `width?`, `widths?` | Look at pages after each round of changes, at a phone and a desktop width, and judge them as the client would: render a page of a static site, or of dev_url; returns the image, path and six proofs. Send all pages and widths in one call. |
| `explain` | `context?`, `element`, `file`, `property`, `state?`, `width?` | Why a property has its value on an element, read from source: matching rules in cascade order with file, line and condition, the winner, set here or inherited, what it overrides. Read find_elements for the element. |
| `observe` | `element?`, `file?`, `height?`, `page?`, `selector?`, `widths?` | See the page as rendered: boxes and computed properties per element at each width, from the headless renderer. Narrow it with selector, or with file and element. Plain HTML sites only. |
| `check` | `baseline?`, `codes?`, `dev_url?`, `page?`, `states?`, `widths?` | Check a page after a change: typed findings such as OVERFLOW_X, TEXT_CONTRAST, TAP_TARGET and OFF_SCALE, with element, line, numbers and next action; 5 rows per code, counts has every total. Findings are not errors. |
| `autofix` | `codes?`, `page?`, `widths?` | Fix a page's measured findings as CSS: plan TEXT_CONTRAST, TAP_TARGET and OVERFLOW_X from `check`, write them as one plan and one Undo, then re-check the same widths. Omitted or true dry_run plans, like style_element; false writes. |
| `inspect` | `crop?`, `element?`, `file?`, `page?`, `properties?`, `select?`, `set?`, `state?`, `widths?` | One element in one call: source line, box and container per width, overflow, the winning rule per property with file and line, its token and reach, and an optional crop. Use the element number from `look` or its element listing. |
| `look` | `arguments?`, `compare_to?`, `file?`, `offset?`, `properties?`, `request?`, `revision?`, `routes?`, `value?`, `view?` | Phone and desktop crops of a selected element, with its hierarchy, style owners, failed checks and preserve targets in site_data. Gives the element number and page sha256 that edits take. A revision pages through the evidence. |
| `publish_targets` |  | List where the site can be published, with each tool's install state and limits. |
| `publish_plan` | `branch?`, `netlify_site?`, `output?`, `project?`, `remote?`, `target`, `to?` | Show what publishing would do, with the checks, the commands and a confirm token that publish_run takes. |
| `publish_run` | `branch?`, `confirm?`, `netlify_site?`, `output?`, `project?`, `remote?`, `save_settings?`, `target`, `to?` | Publish the site: build, check, and send it through the target's own tool. Needs the confirm token from publish_plan; a dry run needs none. |
| `publish_history` | `limit?` | List earlier publishes, newest first, with target, URL and result. |
| `plugin_list` |  | List the installed plugins with the capabilities each was granted. |
| `plugin_run` | `action`, `args?`, `id` | Run one action of an installed plugin on the site. The plugin proposes; the proposal is planned like any change, bound to the file digests it read, and written as one change with one Undo. Plans unless dry_run is false. |
| `guide` | `kind?` | Optional reference notes for a kind of site: composition, images, type and what visitors expect. With no kind, lists the kinds. Read-only; takes no site. |
| `brief` | `add?`, `carries?`, `drop?`, `replace?`, `set?`, `source?` | The site's brief: name, purpose, audience, register, voice, direction, constraints, decisions and exceptions, each with who wrote it. Fields the person wrote stay theirs unless replace is true. |
| `directions` | `candidates` | Render three candidate first screens: one image each, 1440 beside 390, site images copied in, nothing written to the site. Reports colour and structure distances between them. |
| `logs` | `level?`, `lines?`, `since?` | Read Velluma's own log, the rows `velluma logs` prints, newest last. Use it when a refusal says a window or a write stopped without saying why: level "error" first. At most 200 rows and 16000 bytes; read-only; one log for every site. |

## Look packet

The initial Look response holds `cuts`, `routes` in `site_data`. A cut's `route_index` is zero-based. `check_counts.omitted` counts findings left out of a route. A used-value row can carry `also_at_widths` when its value and owner evidence match at those widths.

| Object | Fields |
| --- | --- |
| Route | `ancestors`, `check_counts`, `check_uncertainty`, `children`, `failed_checks`, `page`, `preserve`, `selected`, `selector`, `sha256`, `used`, `widths` |
| Check counts | `EMPTY_LINK`, `OVERFLOW_X`, `TEXT_CONTRAST`, `TEXT_OVERLAP`, `omitted` |
| Used value | `also_at_widths`, `computed`, `owner`, `source_status`, `uncertainty`, `width` |
| Cut | `key`, `n`, `route`, `route_index` |

## Look drill-down

Pass the Look `revision` with a `view`. Each result holds its revision and these fields in `site_data`. The `checks` view takes a route file and pages its captured findings.

| View | Fields in `site_data` |
| --- | --- |
| `source` | `bytes`, `digest`, `file`, `next`, `offset`, `text` |
| `find_css` | `digest`, `file`, `next`, `returned`, `rows`, `total` |
| `find_elements` | `columns`, `digest`, `file`, `next`, `response`, `returned`, `rows`, `total` |
| `coverage` | `files`, `next`, `routes`, `total` |
| `value` | `bytes`, `encoding`, `next`, `offset`, `text` |
| `diff` | `before`, `file`, `inserted`, `removed`, `replace`, `revision` |
| `checks` | `counts`, `findings`, `next`, `offset`, `page`, `total`, `unknown` |

## Studio profile

`--tools studio` lists these twelve tools and no others. Every tool takes `site`.

| Tool | Takes | Does |
| --- | --- | --- |
| `site_overview` | `detail?`, `page?` | Read the design: pages, sections, palette, faces, scale, template devices. Start here. Examples: site_overview {"site":"."}; site_overview {"site":".","page":"index.html","detail":"full"}. |
| `source_find` | `detail?`, `file?`, `page?`, `selector?`, `text?` | Matching CSS or HTML as source text with element ids. Examples: source_find {"site":".","file":"styles.css","selector":".hero"}; source_find {"site":".","page":"index.html","text":"Book now"}. |
| `site_write` | `drops?`, `files`, `look?` | Write files in one undoable change: each whole as contents, or as edits (exact old text replaced by new, all:true for every match; no earlier read). look shows up to 3 pages after. Examples: site_write {"site":".","files":[{"path":"a.html","edits":[{"old":"Hi","new":"Yo"}]}]}; site_write {"site":".","files":[{"path":"b.html","contents":"<h1>New</h1>"}],"look":["b.html"]}. |
| `element_edit` | `action`, `element?`, `file`, `html?`, `name?`, `position?`, `select?`, `to?`, `value?` | One small typed change to an element, by id or selector. Examples: element_edit {"site":".","file":"index.html","element":"e12","action":"text","value":"Book now"}; element_edit {"site":".","file":"index.html","select":"h1","action":"delete"}. |
| `style_edit` | `declarations?`, `file`, `selector?`, `token?`, `value?` | Change CSS rules or tokens. Examples: style_edit {"site":".","file":"styles.css","selector":".hero","declarations":{"padding":"4rem 0"}}; style_edit {"site":".","file":"styles.css","token":"--brand","value":"#1a5"}. |
| `page_render` | `compare?`, `pages?`, `region?`, `widths?` | Screenshots plus defects; one or two pages show whole, else first screens. compare start shows the change since the session began. Examples: page_render {"site":".","pages":["index.html"],"region":"full"} (whole pages, 4 images at most); page_render {"site":".","widths":[390,1280],"compare":"start"}. |
| `site_check` | `codes?`, `pages?` | Measured defects, broken links and anchors. Examples: site_check {"site":"."}; site_check {"site":".","pages":["index.html"],"codes":["contrast"]}. |
| `design_seed` | `first_idea?` | A starting point outside your habits: structure, palette, type and an outside source to borrow from. Give first_idea, the image you would build around, and it is kept off the page. Examples: design_seed {"site":"."}; design_seed {"site":"./cafe","first_idea":"an arch over the headline"}. |
| `design_brief` | `add?`, `set?` | Read or record the site's purpose, audience and decisions. Examples: design_brief {"site":"."}; design_brief {"site":".","set":{"direction":"calm harbour menu in deep blue"}}; a direction of 5+ words unlocks new :root colour and font tokens. |
| `design_grade` | `axis`, `base?`, `brand?`, `contrast?`, `corner?`, `density?`, `display?`, `distance?`, `dry_run?`, `easing?`, `edge?`, `grouping?`, `hue?`, `operation_id?`, `radius?`, `radius_px?`, `ratio?`, `role?`, `saturation?`, `seat?`, `shadow?`, `speed?`, `temperature?`, `tempo?`, `text?` | The design-system grade: show it, or move one axis (adopt, colour, type, space, shape, motion). Examples: design_grade {"site":".","axis":"show"}; design_grade {"site":".","axis":"colour","contrast":0.2,"dry_run":false}. |
| `asset_edit` | `action`, `digest?`, `dry_run?`, `element?`, `file?`, `height?`, `name?`, `operation_id?`, `path?`, `source?`, `width?`, `x?`, `y?` | Images: add, crop, resize or make responsive. Examples: asset_edit {"site":".","action":"add","name":"photo.jpg","source":"/abs/photo.jpg"}; asset_edit {"site":".","action":"resize","path":"img/photo.jpg","width":800}. |
| `history_undo` | `last?`, `receipt?` | Take a saved change back, by receipt or the newest. Examples: history_undo {"site":".","last":true}; history_undo {"site":".","receipt":"r-0007"}. |

## Direct profile

`--tools direct` lists these five tools and no others; `view` runs the reads `search` names and `edit` the changes. Every tool but `search` takes `site`, which a server with one site fills in.

| Tool | Takes | Does |
| --- | --- | --- |
| `search` | `cursor?`, `detail?`, `query?`, `tools?` | List view/edit tool names, effects and examples; no site scan. |
| `view` | `arguments?`, `codes?`, `cursor?`, `detail?`, `handle?`, `pages?`, `properties?`, `select?`, `states?`, `tool?`, `want?`, `widths?` | Read or render site. Pass pages (full-page composite + design-critic, auto-diffed), select (computed or 1:1 crop with image), tool+arguments, or handle+cursor. |
| `edit` | `arguments`, `operation_id?`, `preview?`, `tool` | Run one typed edit from search in one Undo. |
| `write` | `after?`, `contents?`, `drops?`, `files?`, `look?`, `operation_id?`, `path?`, `preview?` | Write one file with path and contents or use files for whole files and exact edits in one Undo. On a new site send only index.html and its styles; the other pages open after you see and rework that draft. HTML rewrites guard links, assets, contacts, prices and hours. Optional after shows the result. If it fails, the write still stands. |
| `undo` | `expected_head?`, `last?`, `operation_id?`, `receipt_id?` | Reverse one agent change by receipt_id or last: true. |
