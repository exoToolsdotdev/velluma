---
name: website-ship
description: Gets a Velluma website ready to go live and publishes it - page metadata and social previews, image weight, accessibility, links, then a preview and publish. Use when asked to publish, deploy, ship, launch, go live or prepare a site for release.
---

# Ship a website

## 1. Complete every page

Work through [../website-build/references/finish.md](../website-build/references/finish.md) for every page: title, description, Open Graph, favicon, headings, focus, contrast, reduced motion, alt text.

Done when each item holds on every page.

## 2. Weight

Every photo is sized for its slot and served responsive (`asset_resize`, `asset_responsive`); fonts are the two seated faces and nothing else.

Done when no image is larger than twice its displayed width.

## 3. Check

Run `check` and fix every error. Render every page at 390, 768 and 1440 one last time and look at each.

Done when `check` reports no errors and every page has been rendered after its last change.

## 4. Publish

Use `more` to reach the publish tools: plan the release, build the preview, look at it, then publish. Publishing is the owner's decision; stop at the preview and ask unless they asked you to publish.

Done when the preview is built, or published when the owner asked for it.
