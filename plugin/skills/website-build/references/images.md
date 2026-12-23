# Images

Photographs carry most sites.

- Open every photo before you design. A file name does not say what it shows, where the subject sits or which part is calm enough for text.
- Choose. One opens the site at full size, some serve a section, some stay out. Take ground and accent colours from the ones you keep.
- Crop from the original with `asset_crop`, to the subject. Keep a small set of aspect ratios so the site holds together; a full-bleed photo, a cutout or a tight detail can break the set when the layout wants it.
- Look at the phone width by itself. A wide photo loses its subject at 390 px: set `object-position` on the subject, or crop a tall version and serve it from a `<picture>` with a `media` source.
- Treat images by the layout signature: framed, full-bleed, cut out, or layered with product or interface shots.
- Serve sizes with `asset_responsive`, so the phone never loads the desktop file. It needs the element's number and digest from `look`.
- `asset_optimize` comes last: it puts a smaller file in place of the original, and a later crop is taken from that one.
- Every image has alt text that says what it shows for this client. A credit the client asks for stands on every page that shows the photo.
- Text over a photo needs an opaque or strongly tinted layer behind it, or a part of the photo that is calm already; `check` measures that contrast.

With no photographs, make the picture from what the client gave you and give it the first screen at full size. Three ways that hold up:

- **A number set to scale.** A ferry that stops when the river passes 2.4 m gets a page that is the river gauge: the staff at the side, the water up to the line, the line across the whole width.
- **The timetable, prices, distances or years plotted.** One mark for each crossing, one bar for each fare, all to the same scale.
- **The material of the trade.** Water, felt, brass or wire rope across the full width, from an SVG filter (`feTurbulence` with `feDiffuseLighting`) or a canvas a script draws once. Keep it calm where text sits on it. WebGL shows nothing on a machine without it, so leave a picture behind it.

Motion can carry the same idea: the water rises to the line, then the rule appears. Stop it under `prefers-reduced-motion`.

Skip drawings of objects, people and places: put together from simple shapes, they look crude beside real type. Blobs, glows and filler icons say nothing.
