---
name: website-restyle
description: Visual refresh or rebrand of an existing website with Velluma while preserving real facts, links, assets, prices and hours.
---

# Restyle a website

Use `view` before editing to see what the visitor meets first on desktop and phone. Compare it with the most telling example of the client's work elsewhere on the page. Try moving that example up if it makes the offer clearer.

Make every change through Velluma's `write`. Never use Bash, Write and Edit to change files. They bypass Velluma's undo history. Use `contents` for whole files or `edits` for patches. Preserve the client's facts, links, images, prices and hours.

Example:
```json
{"files": [{"path": "style.css", "edits": [{"old": "--ground: #fff", "new": "--ground: #f3ede2"}]}],
 "after": {"pages": ["index.html"], "widths": [390, 1280], "want": ["image", "check"]}}
```
Compare the changed page at both widths. Use `view` with `select` and `want: ["image"]` for a closer look. Ask for `detail: "full"` to see skipped frames again.
