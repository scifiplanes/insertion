# Insertion

The start-mode screen for the transition sequence. The player picks how to go into the simulation: **Alone**, **Strangers** or **Join code** (join participants who shared a code).

It is a single static page: the Menu stage's galaxy vortex, dithered, with a reticle on one insertion point and the three modes beside it. Hovering a mode previews it on the map.

## Files
| File | |
|---|---|
| `index.html` | The whole screen: markup, styles and script |
| `fmap.js` | Frontier map points and gate links (ef-map coordinates). They place the insertion point and the contacts on real systems; the star field itself is not drawn |
| `fonts.css` | Disket Mono, embedded |

## Run locally
Open `index.html` directly, or serve the folder:
```bash
python3 -m http.server 8000
```

## Deploy (Vercel)
Import the repo with Framework preset **Other**, no build command, and the repo root as the output directory. Vercel serves `index.html` as is.

## Debug panel
Open it with the **DBG** button (bottom right), the **D** key, or `?debug`.

- **Dither:** algorithm (Floyd–Steinberg, Atkinson, Bayer 4×4/8×8), pixel size, levels, strength
- **Tone:** gain, contrast, black point, noise and its speed
- **Palette:** warm ramp, amber, ivory, custom three-stop ramp, or RGB per channel
- **Grade:** post-dither exposure, contrast, saturation, hue, tint, opacity
- **Grid:** square grid, dot grid and circle overlay, each with its own opacity, plus rows, margin, dot spacing and circle size and position
- **Pixels / Animation / Reveal / Overlay:** pixel gap, pulse, coarse-to-fine reveal, line opacity, list placement and backing

The panel's **Cost** line shows the time each dither pass takes.

## Settings
- Changes in the panel are saved in the browser (`localStorage`), so they persist between visits on that machine only.
- **Copy** puts the current settings on the clipboard as JSON.
- `?cfg=<json>` opens the page with those settings, which is a way to share a look by link.
- To make a look the default for everyone, paste its values into `DEFAULTS` near the top of the script in `index.html`. **Reset** returns to `DEFAULTS`.

## URL options
| | |
|---|---|
| `?debug` | Opens the debug panel |
| `?t=1` | Skips the build-in and the dither reveal |
| `?cfg={...}` | Loads settings from JSON |
