# Blobstack

A generative shape maker. Stack rounded segments, merge them with a metaball blend, and colour them with animated grainy gradients.

**Live:** https://blobstack.vercel.app

![Blobstack](docs/screenshot.jpg)

## Features

- **Shapes:** stacked rounded segments, plus rosette, ogee, lotus, star, paisley, arches, dome, shikhara, gopuram, stupa and chhatri.
- **Randomize:** shuffle segment count, heights, corner radii, overlap and more. Lock what you want to keep. Undo steps back.
- **Style:** 18 gradient presets, grain, glow, softness, echo rings and a clean flat style.
- **Text:** headline, supporting line and brand name, with Card, Stat and Cover templates.
- **Export:** save a PNG or a looping video, or copy the shape as SVG.

Shortcuts: `R` randomize, `Z` undo.

## Run locally

It is a single static file with no build step. Open `index.html` in a browser (it uses WebGL).

## Deploy

```bash
npx vercel --prod
```

## License

[MIT](LICENSE)
