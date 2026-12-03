<div align="center">

# 🎨 Living ASCII

**Turn any photo into a living, breathing ASCII portrait on an HTML5 `<canvas>` — no libraries, no build step, 100% client-side.**

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=000)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=fff)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Dependencies](https://img.shields.io/badge/Dependencies-0-brightgreen)](#-tech-stack)
[![License](https://img.shields.io/badge/License-MIT%20(TODO%3A%20add%20LICENSE%20file)-blue)](#-license)

</div>

---

## ✨ Features

- 🎬 **Camera Pull-Back Reveal** — Starts zoomed on the eyes and pulls back while scrambled characters settle radially from the face outward.
- ✂️ **Automatic Background Removal** — Border-seeded flood fill removes transparent and near-white backdrops, with a ~60px edge feathering falloff.
- 🌬️ **Swaying Hair & Flyaway Strands** — Detects thin flyaway strands at `4×4` sub-cell resolution and animates wind-driven hair gusts and flutter.
- 👀 **Cursor Eye Tracking & Blinking** — Pupils follow the pointer (or wander when idle) with periodic single and double blinks.
- 🫁 **Chest Breathing & Shoulder Sway** — Lower-body cells subtly rise, widen, and sway with each breath.
- 🌊 **Interactive Spotlight & Ripples** — Soft spotlight under the cursor, radial wave displacement, expanding click shockwaves, and random character twinkling.
- 🌫️ **Atmospheric Backdrop & Post-Processing** — Drifting ASCII fog with a diagonal light beam, 90 floating dust motes, dark-mode bloom, radial vignette, and `overlay` film grain.
- 🎨 **Dark & Paper Themes + PNG Export** — Toggle themes (`T`, persisted in `localStorage`) and export the current frame as `animated-ascii-portrait.png` (`S`).
- 🎯 **3-Click Calibration** — Press `C` and click left eye, right eye, and chin to generate `PORTRAIT_SETTINGS` and copy it to the clipboard.
- 🔒 **100% Local Processing** — Uses `FileReader` in the browser; photos are never uploaded.
- ♿ **Reduced Motion Support** — Scales motion down when `prefers-reduced-motion: reduce` is active.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5 `<canvas>`, Vanilla JavaScript (ES6+), CSS3
- **Optional CLI Tooling:** Node.js (`fs`, `path` built-ins only — used by `tools/embed-photo.js`)

---

## 📂 Project Structure

```text
Living-ascii/
├── index.html          # Main HTML page with canvas, file picker welcome screen, and toast UI
├── style.css           # Full-viewport layout, Dark/Paper theme styles, and overlays
├── animated-ascii.js   # Image-to-ASCII pipeline, segmentation, animation loop, and controls
├── portrait.js         # Default window.PORTRAIT_SETTINGS and window.PORTRAIT_SRC config
├── .gitignore          # Ignores .DS_Store and personal my-portrait.js
└── tools/
    └── embed-photo.js  # Node CLI script to base64-embed a photo into my-portrait.js
```

---

## ⚙️ Installation & Usage

### Clone the Repository

```bash
git clone https://github.com/pabitralenka07/Living-ascii.git
cd Living-ascii
```

No `npm install` or build step is required.

### Run in Browser

Open `index.html` directly in a browser, or serve the directory with any static file server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`, click **Choose a photo** (or drag and drop an image onto the page), and press `C` to calibrate the eyes and chin.

### Embed a Default Photo Locally (Optional)

Bake a photo into `my-portrait.js` (gitignored so your photo stays private) while preserving existing `PORTRAIT_SETTINGS`:

```bash
node tools/embed-photo.js path/to/your-photo.jpg
```

### Controls

| Input | Action |
| :--- | :--- |
| **Mouse Move** | Controls eye gaze, cursor spotlight, and radial wave displacement |
| **Click** | Launches an expanding ripple across the portrait |
| `C` | Start 3-click calibration (left eye → right eye → chin) |
| `D` | Toggle debug overlay (photo + `face`, `eyes`, `body`, `fingers`, `hand` shapes) |
| `T` | Toggle between `dark` and `paper` themes |
| `S` | Save current frame as `animated-ascii-portrait.png` |
| `R` | Replay the intro reveal animation |
| `Esc` | Cancel calibration mode |

---

## 🔑 Environment Variables

| Variable | Description | Example |
| :--- | :--- | :--- |
| *None* | This project runs entirely client-side and does not use environment variables. | — |

---

## 📄 License

TODO: Add a `LICENSE` file to the repository root.
