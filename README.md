# Spikeplot

Add diffraction spikes to the stars **you** choose in an astrophoto, right in the browser.

- Click a star to give it spikes. The marker snaps to the star's centre and picks up its size and colour.
- **Find biggest stars** auto-places spikes on the N largest stars (e.g. 7 for the Pleiades). Rank by *Light* (brightness × size, the default, which works even on stars darkened in processing), *Size* (widest discs) or *Peak* (brightest centres).
- Global optics: 4 / 6 / 8 spikes or JWST (6+2), rotation, length, thickness, brightness, glow, banding, colour fringe, star colour, core halo.
- Per-star length, thickness and brightness. Drag markers to move, Delete to remove.
- Undo/redo, before/after compare, full-resolution PNG/JPEG export.
- 100% client-side: images never leave your computer. A single static `index.html`, with no build step and no dependencies.

## Keyboard

| Key | Action |
| --- | --- |
| Click | Add spikes to a star (snaps to centre) |
| ⌥ / Alt + click | Place spikes exactly where you click, without snapping |
| Drag marker | Move a star |
| Drag sky | Pan |
| Scroll / pinch | Zoom |
| ⌫ / Delete | Delete selected star |
| Arrow keys | Nudge selected star (Shift = 10 px) |
| ⌘Z / ⇧⌘Z | Undo / redo |
| Hold B | Show the original |
| H | Toggle markers |
| F | Fit to window |

## Run locally

Open `index.html` in a browser. Or serve the folder:

```sh
npx serve .
```

## Supported input

JPEG, PNG and WebP. Convert TIFF or FITS to one of these first.
