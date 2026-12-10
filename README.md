# Rack Management Controller: 3D walkthrough

A narrated, video-style 3D walkthrough of a Rack Management Controller (RMC) built on an i.MX95 SoC and a MachXO5 FPGA. It plays straight away on load, with an AI voice-over, and covers:

- Data center hall
- One rack and its zones
- Inside the RMC and inside a server tray
- Buses and timestamping
- Leak response, with per-tray sensors and valves
- Power capping
- Thermal heat map
- Security
- Incident replay
- Energy savings

This is a static site: no build step and no server code.

## Folder contents

| Path | What it is |
| --- | --- |
| `index.html` | The whole page (HTML, CSS and JavaScript) |
| `audio/` | Voice-over clips, one per chapter (Microsoft neural voice, generated with edge-tts) |
| `vendor/three.min.js` | three.js r128 (MIT licence), kept locally so the page does not depend on a CDN |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Run locally

Browsers block audio and some features on `file://` pages, so serve the folder:

```
cd rmc-site
python -m http.server 8000
```

Then open http://localhost:8000.

## Host on GitHub Pages

1. Push this folder's contents to a repository (either as the repository root or in a `docs/` folder).
2. In the repository, open **Settings > Pages**.
3. Under "Build and deployment", choose **Deploy from a branch**.
4. Pick the branch, then the folder (`/root` or `/docs`), and save.
5. The site is published at `https://<user>.github.io/<repo>/`. Use this address for the QR code.

## Notes

- **Sound:** browsers allow sound only after the viewer taps or clicks once. If sound is blocked, the page shows "Tap anywhere to turn on the voice-over".
- **Fonts:** IBM Plex is loaded from Google Fonts. Without internet access, the page falls back to system fonts.
- **Figures:** all values are illustrative, and timing figures are design targets, not measurements.
- **Board layouts:** these are schematic.
- **Standards reference:** OCP Rack Management Controller v1 Specification, rev 1.2.
