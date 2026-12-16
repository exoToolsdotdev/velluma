---
name: website-edit
description: Edit an existing website's content or structure with Velluma while keeping its design.
---

# Edit a website

Use `write` with `edits: [{old, new, all?}]` for targeted changes (no full-file re-echoing) and `contents` for new pages. Use `view` (`pages` for full-page composites, `select` for computed values or `+ want: ["image"]` for 1:1 crop zoom) and `edit` for typed changes from `search`.

Example:
```json
{"files": [{"path": "index.html", "edits": [{"old": "<h2>Hours</h2>", "new": "<h2>Opening hours</h2>"}]}],
 "after": {"pages": ["index.html"], "widths": [390, 1280], "want": ["image", "check"]}}
```
Text-only fixes need no `after`. `undo` reverses any receipt.
