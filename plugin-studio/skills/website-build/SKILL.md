---
name: website-build
description: Load when asked to build a new website or new pages from a brief, on an empty or nearly empty folder. Covers deciding the visual idea and writing the pages.
---

# Build a new site

1. Call `design_seed` with `first_idea`: the first picture that comes to you for this brief, in a few words. It keeps that one off the page and hands you a start outside your habits, not a rule.
2. Decide the idea from there: one sentence a stranger could picture, with one thing to see on the first screen (an object, a number, a shape; the seed's outside source is a good place to look). Write it to DESIGN.md.
3. Set the system before any page: the stylesheet declares ink, surface, brand, the display and text faces, a type scale and a space scale as custom properties, and pages use them.
4. Write each page and the stylesheet whole with `site_write`, so the files agree with each other.
5. Look at each page whole at 390 and 1440: `page_render` with that page shows it top to bottom. Check alignment, spacing and every graphic against its data, section by section.
6. Revise composition first: what the first screen shows, the rhythm of the sections, the phone order. Fix listed defects last.
7. Stop when you would show it to the client.

The copy is the client's own words and facts: names, hours, prices, addresses. Where you lack one, leave it off the page and name it in your reply; a page never shows a placeholder or a note to the client.
