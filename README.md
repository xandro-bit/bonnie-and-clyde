# Bonnie and Clyde

A single painting in a dark room. Scroll, and the lily opens — then closes.

The page is a scroll-scrubbed frame sequence: 150 stills lifted from a 15-second video of
the work, redrawn to a `<canvas>` as you scroll. No video element, no autoplay, no controls —
scroll position *is* the playhead, so the viewer sets the pace the way they would walking
up to a canvas and standing there.

## Structure

```
index.html        the whole thing — markup, styles, and scrubber in one file
frames/           f-001.webp … f-150.webp, 660×819, ~7.1 MB total
.nojekyll         serve frames/ untouched on GitHub Pages
```

## How it works

- `.stage` is 760vh tall; the `.pane` inside it is `position: sticky`, so the painting holds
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

## Notes on smoothness

Three things govern how the scrub feels, and only one of them is paint cost:

- **Sampling density.** 460 source frames sampled down to 150 gives ~10 fps of motion. An
  earlier cut used 92 frames (~6 fps) and read as steppy — the sequence simply didn't have
  enough intermediate states, no matter how fast it drew.
- **Easing.** A mouse-wheel notch moves the page ~100px, which is roughly 3 frames at once.
  Drawing the scroll position directly makes the bloom lurch once per notch, so the shown
  frame eases toward the target instead (`shown += (target - shown) * 0.22`). One notch then
  plays out over ~10 animation frames instead of snapping.
- **Paint cost.** Measured at ~6 ms/frame, so it was never the bottleneck — but two things were
  charging rent for nothing. A `drop-shadow()` filter on the artwork is recomputed from the
  element's pixels on every canvas redraw, so the shadow moved to `box-shadow` on the canvas
  box, which comes off the border-box and stays cached. And the grain overlay's
  `mix-blend-mode: overlay` forced a full-viewport re-blend per frame; it is now a plain
  low-opacity layer. The four static overlays are promoted with `translateZ(0)` so a canvas
  repaint never re-rasterises them.

Frame budget is bounded by decoded bitmap, not download size — every frame stays resident as an
`Image`. At 660×819 that is ~2.2 MB each, ~309 MB for the sequence.

## Local preview

```bash
python -m http.server 5177 --directory .
```

## Deploy

GitHub Pages, served from the default branch root.
