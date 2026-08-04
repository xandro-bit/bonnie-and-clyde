# Bonnie and Clyde

A single painting in a dark room. Scroll, and the lily opens — then closes.

The page is a scroll-scrubbed frame sequence: 92 stills lifted from a 15-second video of
the work, redrawn to a `<canvas>` as you scroll. No video element, no autoplay, no controls —
scroll position *is* the playhead, so the viewer sets the pace the way they would walking
up to a canvas and standing there.

## Structure

```
index.html        the whole thing — markup, styles, and scrubber in one file
frames/           f-001.webp … f-092.webp, 820×1017, ~6.1 MB total
.nojekyll         serve frames/ untouched on GitHub Pages
```

## How it works

- `.stage` is 660vh tall; the `.pane` inside it is `position: sticky`, so the painting holds
  still while the page scrolls past it.
- Scroll progress through that section maps to a frame index, with a short hold at either end
  (`LEAD_IN` / `LEAD_OUT`) so the first and last states get a beat to themselves.
- Frames preload in two passes — every 4th frame first, so scrubbing is usable almost
  immediately, then the gaps fill in. Until a given frame arrives, the nearest loaded one is
  drawn instead, so the sequence never shows a blank.
- A `ResizeObserver` on the artwork sizes the canvas backing store. This matters: the first
  layout can legitimately be zero-height (bfcache restore, background tab), and measuring only
  once at startup leaves the canvas stuck at its 300×150 default.
- `prefers-reduced-motion` collapses the tall scroll section and hangs the painting as a single
  still image.

## Editing the wall label

The signature on the canvas isn't legible at source resolution, so nothing is asserted about
authorship. The label in `index.html` reads:

```html
<span>Artist unknown</span><i>·</i><span>n.d.</span>
<span>Oil on canvas, framed</span>
```

Replace those with real credits when you have them.

## Local preview

```bash
python -m http.server 5177 --directory .
```

## Deploy

GitHub Pages, served from the default branch root.
