---
name: website-restyle
description: Changes the look of an existing website with Velluma - a rebrand, new colours or typefaces, tighter spacing, a fresher feel - while keeping its pages, words and links. Use when asked to restyle, rebrand, recolour, change fonts, modernise or polish a site that already has a design.
---

# Restyle a website

The site and its words are the client's; this job changes how they look. Every change is a guarded, undoable Velluma edit. Site files are written with Velluma's `write` (exact replacements for edits, whole files for new pages), which checks the design system and is one Undo. The stylesheets change only through Velluma's tools (`write`, `grade`, `direction`, `surface`, `composition`, `css_rules`, `font_add`), never through Bash, Write or Edit, so each one is measured and the client can undo it. A find-and-replace over hex values is the restyle any agent would do; this job starts from a direction.

## 1. Read the design

Run `grade` with axis show, then `tokens` and `fonts`. Render the home page and one inner page at 390 and 1440 and look at them. Write down the palette, the faces, the scale and the layout signature as they are.

Done when you can name what the restyle keeps and what it changes.

## 2. Bring literals into tokens

When colours, fonts or sizes are written as literals, run `grade` with axis adopt (dry_run false). It makes them tokens with no visible change, so the restyle moves every use at once.

Done when `grade` show reports no literals left to adopt, or the remaining ones are deliberate.

## 3. Set a direction, then compose

Run `distance` with mark true on the home page first, so the restyle can be measured against where it started.

Choose the direction before any value: a ground (`direction` ground, seed and tint) re-derives every colour token with its contrast kept, and the same call sets the scale (ratio), density, edge (corner), grouping and tempo. Pick it against the brief and [../website-build/references/generic.md](../website-build/references/generic.md), never the default the site already has. A direction is one save; when it reads wrong, undo and call `direction` again with other values rather than patching tokens.

Then compose the sections: `surface` puts a section on another surface (an inverse band, a raised panel) so the page reads as a sequence of grounds instead of one; `composition` moves the hero and the strongest sections (bleed to the edges, two-tone headline, form split-reverse or stack). Use `font_add` for a face the direction calls for.

Write your own rules as a design, not a patch list: everything a pass adds to one stylesheet goes in one `css_rules` call (up to 256 rules, one Undo). Render, judge the whole, then write the next pass the same way.

Done when `distance` reads the home page far from its mark on tokens, surfaces and layout alike, and the brief's identity is in the tokens.

## 4. Rounds

Render every page at 390 and 1440. Look for what the new identity broke: contrast, a face that sets too wide for its box, spacing that no longer fits, images that clash with the new palette. Fix through Velluma and render again.

Done when every page has been rendered after its last change and you would show each one to the client.

## 5. Keep what was promised

Words, pages, links and anchors stay as they were unless the brief changes them. `check` finds broken links and anchors; fix every error it reports.

Done when `check` reports no errors.
