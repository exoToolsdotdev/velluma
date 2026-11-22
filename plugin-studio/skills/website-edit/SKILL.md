---
name: website-edit
description: Load when asked to change content or structure on an existing site: add, remove, move or reword pages, sections, menu items or text, in the look the site already has.
---

# Edit an existing site

The site has a design; new and changed content wears it.

1. Read the site with `site_overview` and look at the pages you will touch at 390 and 1440 with `page_render`. Find the closest existing section and take its structure and classes.
2. Small changes (a sentence, a link, one value) go through `element_edit` and `style_edit`. A new page, or a section that changes the layout around it, is written whole with `site_write`.
3. Keep every address that works today. A moved page leaves the old one leading to the new, and the menu stays the same on every page.
4. Look at every changed page at 390 and 1440 with `page_render`, after its last change. The new content sits in the grid, nothing overflows, the phone order makes sense.
5. Revise composition first, defects last.
6. Stop when you would show it to the client.

`history_undo` takes back any step.
