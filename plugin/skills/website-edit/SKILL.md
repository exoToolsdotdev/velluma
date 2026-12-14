---
name: website-edit
description: Examples for changing an existing website's content and structure with Velluma - pages and sections, text and images, navigation, moved pages - in the site's own design. Use when asked to add, remove, move, rename or rewrite pages, sections, menu items, posts or content on a site.
---

# Edit a website

New and changed content wears the site's existing design. Each Velluma change is guarded and one Undo; `write` takes exact replacements for edits and whole files for new pages.

Tools that fit common changes:

- Find the target: `look` on a page and section gives crops, hierarchy, computed values and the source that owns them. For a new section, the closest existing one is a model for its structure and classes.
- Text: `text`. Attributes, links, alt: `attr`. Styles: `style` or `css_rules`, with the site's tokens.
- New sections: `insert`, reusing the model section's classes. New pages: `page_new`, with the same head, header and footer as the others.
- Reorganising: `move` for sections, `page_new` with a route for pages. A moved page can keep its old address working: the old file leads to the new one and old anchors still land on their content.
- Navigation: the same menu in the same order on every page, the current page marked.

`look` shows how a change sits at phone and desktop widths, and `check` reports broken links, missing anchors, overflow and contrast when you want them measured.
