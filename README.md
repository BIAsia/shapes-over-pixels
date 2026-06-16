# Shapes Over Pixels

A real-time, in-browser video effect that re-draws any video as a matrix of
geometric shapes. Each cell of a grid is sized by the underlying pixel's
**brightness** and coloured by its original RGB, then composited back over the
source clip with a selectable blend mode.

Single file, zero build, no framework — just `<canvas>` and ~250 lines of
vanilla JS. Open `index.html` and it runs.

## Features

- **14 shape primitives** (circle, polygons, star, ring, cross, …) chosen by a
  coordinate-stable hash so the pattern doesn't flicker frame to frame.
- **Minimal control panel** — video opacity, contrast, base colour, shape
  opacity, blend mode (13 Canvas composite ops), grid size, scale, and a
  min/max brightness window.
- **Bring your own video** — drag a file onto the page or use *Upload*.
- **Keyboard** — `Space` play/pause, `H` toggle panel.

## Performance notes

The render pipeline is tuned so the expensive part (reading pixels back from the
GPU) stays cheap:

1. **Downsampled analysis** — the offscreen analysis canvas is shrunk to one
   pixel per grid cell, so `getImageData` reads ~`res²` fewer bytes and the GPU
   area-averages each cell for free.
2. **Frame-gated analysis** — pixels are only re-read when the `<video>`
   actually decodes a new frame (`requestVideoFrameCallback`), not every rAF.
3. **Idle skip** — if neither the video frame nor any parameter changed, the
   whole frame is skipped.

## Run locally

It's a static file. Any static server works:

```bash
npx serve .
# or
python3 -m http.server 4599
```

## Deploy

Static site, zero config — Vercel/Netlify/GitHub Pages serve `index.html` as-is.

## Credit

Reimplemented from scratch as a study of the original
[*Shapes Over Pixels* CodePen by sabosugi](https://codepen.io/sabosugi/full/BypLMMN).
The default demo video is hosted by the original author; upload your own for a
self-contained copy.
