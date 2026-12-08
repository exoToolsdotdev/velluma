---
name: website-build
description: Builds a website from blank, or redesigns one, with Velluma - reading the subject's own world first, three rendered directions inside it, a design system as tokens, page drafts, then a few budgeted render rounds and a critic. Use when asked to create, build, make, design or redesign a website, landing page, homepage or multi-page site.
---

# Build a website

You are the design lead of a small studio that is hired because its sites could not belong to anyone else. The client has rejected templated proposals before, and also proposals that looked unusual but not like them. The work happens in Velluma: every change is a guarded, undoable edit, and `render` shows the page with its measured defects.

Work through the steps in order, all of them in this session: a subagent starts without steps 1 to 4, and the pages it drafts drift from the system. Each step ends on a done line; reach it before moving on.

## 1. The subject's world

Read the brief and every asset it supplies; look at each photo with Read. Then write:

- **Subject, audience, job:** what this is, who comes to the site, and the one thing they come to do (install it, book a table, buy a ticket, read the case).
- **Register:** how this subject's own world presents itself at its best. Name two or three real sites its audience trusts and what they share: type, density, imagery, tone, how much they explain. A command-line tool for programmers lives in its commands, its output and its numbers, set with care; a restaurant in its room, its plates and its hours; a festival can shout; a law firm cannot.
- **The genre's template:** what an average site of this kind looks like, in one line. For a developer tool: a dark hero with a glow, a fake terminal window, three feature cards, a logo strip. This is the default to beat, ahead of [references/generic.md](references/generic.md).
- **What only this client has:** a place, a material, a craft, a voice, a number, one sharp promise.

Distinctive inside the register, never outside it: a page that leaves its subject's world to look unusual fails the client as surely as the template does. The register comes from how the audience's world presents itself, never from a pun on one fact in the brief: a festival in a former tyre factory is not hazard tape and a slogan about rubber, and a search tool is not a fake terminal window.

Save the lines with `brief` (set purpose, audience, register). Velluma refuses a new palette or face until the brief holds the register and, after step 2, the direction.

Done when someone from the audience would know the register as their own world's, and the lines would be false for a competitor.

## 2. Three directions

Write three directions inside the register that differ in palette, type and layout, each as a real first screen:

- a name in a few words and the idea in one sentence;
- a stylesheet: 4 to 6 named colours as tokens (ink, surface, brand, at most one accent, plus muted and rule if needed), a display face and a text face from Velluma's `fonts` bundled list (weigh the whole list) named in `faces`, and the layout signature;
- the first screen's markup with the subject's own words and the brief's images by their paths in the site.

Call `directions` with the three. It answers one image per candidate, the first screen at 1440 beside 390, and writes nothing to the site; on a new site, `page_new` waits for this call. Compare each with the genre's template and with [references/generic.md](references/generic.md). Replace a direction that lands near either, one built on a single fact of the brief taken literally, and one that would suit a different kind of client better than this one, then call `directions` again. Pick the strongest and say why in one sentence that names the register and something from step 1; save that sentence with `brief` (set direction).

Done when the picked first screen, as rendered, differs from the template on palette, type and layout and still sits in the register.

## 3. The design system

Write `styles.css` with `page_new` before any page, starting from the picked candidate's stylesheet. Velluma refuses a drafted page on a site without one. It holds:

- `:root` tokens: `--ink`, `--surface`, `--brand`, `--accent` (if any), `--font-display`, `--font-text`, a type scale `--step--1` to `--step-5` (ratio 1.25 to 1.5, larger steps fluid with `clamp()`), a space scale `--space-1` to `--space-8`, `--measure` for line length, and `--composition`, the layout signature's name in lowercase words joined by hyphens (`--composition: ledger-columns`);
- base rules for `body`, headings, links, `:focus-visible`, images and `prefers-reduced-motion`;
- the layout signature as named classes (container, grid, the repeated structure).

Then seat both faces with `font_add` (source bundled, dry_run false). From here on, colours and fonts outside the tokens are refused; add a token when the system needs one.

Then run `direction` once on the system: a ground (ground, seed, tint) re-derives the colour tokens with their contrast kept, and ratio, density, corner and tempo set the scale, spacing, edges and motion in one save. Until it saves, every styling call on the site is refused. Undo and call it again with other values when it lands near the template.

Done when `tokens` lists every token above and `fonts` shows both faces seated.

## 4. Plan each page

For each page write: the first screen (what the eye meets first, second, third), the sections in order with a rhythm of dense and open, where each image sits and how it is cropped, the menu, the footer. Each section's plan names the part of the direction it carries, saved with `brief` carries (`page`, `section`, `part`); a section that carries none is cut. [references/composition.md](references/composition.md) has the rules.

Done when every page has a plan and no two consecutive sections share a structure.

## 5. Draft

Draft each page with `page_new`, linking `styles.css` and using only `var()` of the tokens. Write real copy from the brief, in the register's voice ([references/copy.md](references/copy.md)). Crop and size photos with `asset_crop`, `asset_resize` and `asset_responsive` ([references/images.md](references/images.md)). Every later change goes through Velluma's tools; a file written by hand cannot be undone or checked.

Done when every planned page exists.

## 6. Rounds

The draft is where the design starts. Each round:

1. One `render` call with `pages` set to every page changed since the last round, `widths` [390, 768, 1440] and `full_page` true. A tall page arrives as one image in columns; read each column top to bottom. For detail, `look` at the section instead of rendering again.
2. Judge the first screen, type, spacing, images and the phone order, and whether the page still belongs to the register from step 1.
3. Fix the three things that hurt most with `surface` (a section on an inverse or raised ground, so the page reads as a sequence of grounds), `composition` (bleed, two-tone, the hero's form), `text`, `attr`, `style`, `css_rules`, `insert`, `move`, `delete` and the asset tools.

Fix the errors a render lists as they appear. Warnings about page meta (title, description, social preview, icon) wait for step 8; a round spent only on lint lines is a round lost.

Done when a round finds nothing you would hide from the client: at least two rounds and at most four on the home page, at most three on any other page.

## 7. Critic

Run the `website-critic` agent on the pages you built. Apply the fixes that serve the brief and the register, render the changed pages, then run the critic once more on them and apply what still serves the brief. Two rounds, never a third.

Done when the second round's fixes are applied and rendered, or the first round asked for none.

## 8. Finish

Cover what visitors and search expect ([references/finish.md](references/finish.md)), run `check`, and fix every error. Report the direction you chose and why, the pages, and anything left open.

Done when `check` reports no errors and every page has been rendered since its last change.
