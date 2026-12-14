---
name: website-ship
description: Gets a Velluma website ready to go live and publishes it - page metadata and social previews, image weight, accessibility, links, then a preview and publish. Use only when asked to publish, deploy, ship, launch, go live or prepare a site for release.
---

# Ship a website

Publishing is a separate step from editing, taken when the person asks for it.

What a release usually covers:

- Page basics: [../website-build/references/finish.md](../website-build/references/finish.md) lists title, description, Open Graph, favicon, headings, focus, contrast, reduced motion and alt text.
- Weight: photos sized for their slot and served responsive with `asset_resize` and `asset_responsive`; only the fonts the pages use.
- Measured defects: `check` reports broken links, contrast, overflow and missing metadata.
- Publish: `more` reaches the publish tools, which plan the release, build a preview and publish it. Publishing is the owner's decision: stop at the preview and ask, unless they asked you to publish.
