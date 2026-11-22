# Finish

Once the design stands, every page has:

- `lang` on `<html>`, a `<title>` that names the page and the client, and a `<meta name="description">`;
- Open Graph title, description and image (`og:title`, `og:description`, `og:image`);
- a favicon;
- one `h1`, headings in order with no skipped level;
- the current page marked in the menu, the same header and footer as every other page;
- visible keyboard focus, colour contrast at AA, motion that stops under `prefers-reduced-motion`;
- links that resolve, anchors that exist, images with alt text and sized files.

`check` reports most of these. Render every changed page once more after the last fix.
