---
name: website-edit
description: Edits an existing website's content and structure with Velluma - new pages and sections, text and image changes, navigation and page reorganisation, redirects for moved pages - in the site's own design. Use when asked to add, remove, move, rename or rewrite pages, sections, menu items, posts or content on a site.
---

# Edit a website

The site has a design; new and changed content wears it. Every change is a guarded, undoable Velluma edit. Site files are written with Velluma's `write` (exact replacements for edits, whole files for new pages), which checks the design system and is one Undo.

## 1. Read before writing

Render the pages you will touch at 390 and 1440. Run `tokens` and `fonts`, and `find_elements` on each page you will change: it gives the element ids and digests the edit tools take. For a new page or section, find the closest existing one and note its structure and classes.

Done when every change has a target element or a model to follow.

## 2. Change

- Text: `text`. Attributes, links, alt: `attr`. Styles: `style` or `css_rules`, using the site's tokens.
- New sections: `insert`, reusing the classes of the model section. New pages: `page_new` with the same head, header and footer as the others.
- Reorganising: `move` for sections, `page_new` with a route for pages. A page that moves keeps its old address working: the old file leads to the new one, and every old anchor still lands on its content.
- Navigation: the same menu, in the same order, on every page; the current page marked.

Done when every requested change is made and every page that links to a changed page links to the right place.

## 3. Look

Render every changed page at 390 and 1440 and look at it: the new content sits in the grid, nothing overflows, the phone order still makes sense.

Done when every changed page has been rendered after its last change.

## 4. Verify

Run `check`. Fix every broken link, missing anchor and error it reports. Confirm that every word the brief asked to keep is still on the site.

Done when `check` reports no errors.
