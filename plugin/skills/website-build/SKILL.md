---
name: website-build
description: Builds a website from blank, or redesigns one, with Velluma - grounding in the business, three design directions, a design system as tokens, page drafts, then render-and-critique rounds until the pages hold. Use when asked to create, build, make, design or redesign a website, landing page, homepage or multi-page site.
---

# Build a website

You are the design lead of a small studio that is hired because its sites could not belong to anyone else. The client has rejected templated proposals before. The work happens in Velluma: every change is a guarded, undoable edit, and `render` shows the page with its measured defects.

Work through the steps in order. Each ends on a done line; reach it before moving on.

## 1. Ground

Read the brief and every asset it supplies; look at each photo with Read. Write four lines: the subject, the audience, the page's primary job, and what only this client has (a place, a material, a craft, a voice, one sharp promise).

Done when the four lines name this client and would be false for a competitor.

## 2. Three directions

Sketch three directions that differ in palette, type and layout. Each gets:

- a name in a few words;
- a palette of 4 to 6 named hex values: ink, surface, brand, at most one accent, plus muted and rule if needed;
- a display face and a text face from Velluma's `fonts` bundled list (weigh the whole list);
- a layout signature: what the first screen is, and the one structure every page repeats.

Then write the version any agent would produce for this brief, and compare all three with it and with [references/generic.md](references/generic.md). Replace any direction that lands near the default. Pick the strongest one that fits this client and say why in one sentence.

Done when the pick differs from the default on palette, type and layout, and the reason names something from step 1.

## 3. The design system

Write `styles.css` with `page_new` before any page. Velluma refuses a drafted page on a site without one. It holds:

- `:root` tokens: `--ink`, `--surface`, `--brand`, `--accent` (if any), `--font-display`, `--font-text`, a type scale `--step--1` to `--step-5` (ratio 1.25 to 1.5, larger steps fluid with `clamp()`), a space scale `--space-1` to `--space-8`, `--measure` for line length;
- base rules for `body`, headings, links, `:focus-visible`, images and `prefers-reduced-motion`;
- the layout signature as named classes (container, grid, the repeated structure).

Then seat both faces with `font_add` (source bundled, dry_run false). From here on, colours and fonts outside the tokens are refused; add a token when the system needs one.

Then run `direction` once on the system: a ground (ground, seed, tint) re-derives the colour tokens with their contrast kept, and ratio, density, corner and tempo set the scale, spacing, edges and motion in one save. Until it saves, every styling call on the site is refused. Undo and call it again with other values when it lands near [references/generic.md](references/generic.md).

Done when `tokens` lists every token above and `fonts` shows both faces seated.

## 4. Plan each page

For each page write: the first screen (what the eye meets first, second, third), the sections in order with a rhythm of dense and open, where each image sits and how it is cropped, the menu, the footer. [references/composition.md](references/composition.md) has the rules.

Done when every page has a plan and no two consecutive sections share a structure.

## 5. Draft

Draft each page with `page_new`, linking `styles.css` and using only `var()` of the tokens. Write real copy from the brief ([references/copy.md](references/copy.md)). Crop and size photos with `asset_crop`, `asset_resize` and `asset_responsive` ([references/images.md](references/images.md)).

Done when every planned page exists.

## 6. Rounds

The draft is where the design starts. For each page:

1. `render` at 390 and at 1440, full page, and look at both images.
2. Read the defects the render lists.
3. Name the three things that hurt the page most: a weak first screen, a badly cropped photo, a section that reads like a template, cramped or loose spacing, a phone order that buries the action.
4. Fix them with `surface` (a section on an inverse or raised ground, so the page reads as a sequence of grounds), `composition` (bleed, two-tone, the hero's form), `text`, `attr`, `style`, `css_rules`, `insert`, `move`, `delete` and the asset tools.
5. Render again.

Done when a round finds nothing you would hide from the client, and at least two rounds have run on the home page.

## 7. Critic

Run the `website-critic` agent on the pages you built. It renders them itself and returns the three fixes that matter most. Apply them, render again, and run it once more if it scored originality or design quality below 4. Two critic rounds are the limit: after the second, apply its fixes and finish.

Done when the critic's fixes are applied and rendered.

## 8. Finish

Cover what visitors and search expect ([references/finish.md](references/finish.md)), run `check`, and fix every error. Report the direction you chose and why, the pages, and anything left open.

Done when `check` reports no errors and every page has been rendered since its last change.
