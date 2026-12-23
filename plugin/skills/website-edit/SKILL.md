---
name: website-edit
description: Edit an existing website's content or structure with Velluma while keeping its design.
---

# Edit a website

Use `view` before editing to see the affected area at desktop and phone widths. Keep the site's visual language. Use `write` for file changes or `edit` for a typed change from `search`. Inspect the result with `after` or use `view` with `select` and `want: ["image"]` for a close crop.

Example:
```json
{"files": [{"path": "index.html", "edits": [{"old": "<h2>Hours</h2>", "new": "<h2>Opening hours</h2>"}]}],
 "after": {"pages": ["index.html"], "widths": [390, 1280], "want": ["image", "check"]}}
```
Text-only fixes need no `after`. `undo` reverses any receipt.
