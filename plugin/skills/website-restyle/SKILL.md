---
name: website-restyle
description: Examples for changing the look of an existing website with Velluma while keeping its pages, words and links. Use for a rebrand, new colours or faces, spacing changes or a visual polish.
---

# Restyle a website

Changes made through Velluma stay in the site's own files and the client can undo each one. Existing pages take exact replacements; new pages take whole files.

## Reading the current design

`look` with the request and the page and selector of each section in scope returns phone and desktop crops, the hierarchy, computed values and the source that owns each value. A revision handle reaches a source range or another rule. The packet's preserve targets list the words, links, anchors and imagery a restyle usually keeps.

## Making the change

A direction taken from the client's own world and the site's current look serves better than a house style. The parts that carry a look are type pairing and scale (`font_add` seats a bundled face), colour and contrast, surface and spacing, composition, and motion that respects `prefers-reduced-motion`. A change can be large, such as a new ground, a new hero form or another typeface, when the request asks for one. Shared tokens move shared uses together; literals can be adopted into tokens when the request is a token migration.

Stylesheet changes go through Velluma's `style`, `css_rules`, `font_add` or an exact `write`. Changes made with Bash, Write and Edit sit outside Velluma's undo and history.

`look` after the change shows how it reads at phone and desktop widths, and `check` measures overflow, contrast and links.
