---
name: website-restyle
description: Visual refresh or rebrand of an existing website with Velluma while preserving real facts, links, assets, prices and hours.
---

# Restyle a website

Edit through Velluma's `write` (never Bash, Write and Edit). You may restructure HTML freely with `write` (`contents`) or patch CSS/HTML with `edits: [{old, new, all?}]`. Direct preserves links, images, contacts, addresses, prices and hours (not prose stopwords), so do not box refreshes into CSS-only reskins when layout or visual hierarchy needs real HTML upgrades.

Example:
```json
{"files": [{"path": "style.css", "edits": [{"old": "--ground: #fff", "new": "--ground: #f3ede2"}]}],
 "after": {"pages": ["index.html"], "widths": [390, 1280], "want": ["image", "check"]}}
```
`after` returns one full-page composite per changed page plus design-critic alerts; unchanged frames auto-skip (pass `detail: "full"` to re-send). Use `view` with `select` + `want: ["image"]` for 1:1 zoom on any flagged SVG or phone table.
