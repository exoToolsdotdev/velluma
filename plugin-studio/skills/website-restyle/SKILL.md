---
name: website-restyle
description: Load when asked to change how an existing site looks, such as a redesign, a new look, a refresh or a different feel, while its words and links stay.
---

# Change an existing site's look

1. Read the site with `site_overview` and look at its pages at 390 and 1440 with `page_render`. Note what the first screen is made of today.
2. Call `design_seed` with `first_idea`: the first picture that comes to you for this site, in a few words. It keeps that one off the page and hands you a start outside your habits, not a rule.
3. Decide the new idea from there: one sentence a stranger could picture, with one thing to see. Write it to DESIGN.md. A restyle that only swaps colours and faces is the same site; move the structure of the first screen and the rhythm of the sections.
4. Change the system first: the custom properties for ink, surface, brand, faces, type and space scales; pages then use them.
5. Write pages and stylesheets whole with `site_write`. Every word, link and image of the old pages stays, unless the client asked for a change.
6. Look at each changed page whole at 390 and 1440: `page_render` with that page shows it top to bottom. Compare with the start and check alignment, spacing and every graphic, section by section.
7. Revise composition first, defects last.
8. Stop when you would show it to the client.

If the result is worse, `history_undo` takes it back.
