# CSS Lab

A small, growing collection of self-contained front-end experiments — modern CSS layout,
container queries, motion, fluid typography, and a little vanilla-JS canvas demo. Each file
is a single, dependency-free HTML page you can open directly in a browser.

I keep this as a place to try ideas, document what I learn, and care about the details of the craft.

## Experiments

| Demo | What it explores |
|------|------------------|
| [index.html](index.html) | Landing page linking every experiment |
| [grid-gallery.html](grid-gallery.html) | CSS Grid auto-placement, `dense` packing, aspect-ratio tiles |
| [container-queries.html](container-queries.html) | A card that restyles itself based on its container, not the viewport |
| [motion.html](motion.html) | Staggered entrance animations with a reduced-motion fallback |
| [fluid-type.html](fluid-type.html) | Fluid typography with `clamp()` — no breakpoints needed |
| [signal-visualizer.html](signal-visualizer.html) | Vanilla-JS Canvas demo: an animated waveform / spectrum |

## Principles

- **No build step.** Every demo is one file; open it and it works.
- **Accessible by default.** Keyboard focus, semantic markup, and `prefers-reduced-motion` respected.
- **Readable CSS.** Custom properties, logical properties, and small, well-named rules.

## Running locally

Just open any `.html` file in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## License

MIT
