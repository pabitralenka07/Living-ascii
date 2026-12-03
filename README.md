<div align="center">

# 🎨 Living ASCII

**Turn any photo into a living, breathing ASCII portrait on an HTML5 `<canvas>` — no libraries, no build step, 100% client-side.**

[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6+-F7DF1E?logo=javascript&logoColor=000)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=fff)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Dependencies](https://img.shields.io/badge/Dependencies-0-brightgreen)](#%EF%B8%8F-tech-stack)
[![License](https://img.shields.io/badge/License-MIT%20(TODO%3A%20add%20LICENSE%20file)-blue)](#-license)

<!-- TODO: Add a live demo link below once deployed (e.g., GitHub Pages / Vercel) -->
<!-- [Live Demo](https://your-demo-url.example) -->

</div>

---

## 📑 Table of Contents

- [📖 About the Project](#-about-the-project)
- [✨ Features](#-features)
- [🛠️ Tech Stack](#%EF%B8%8F-tech-stack)
- [📸 Screenshots / Demo](#-screenshots--demo)
- [📂 Project Structure](#-project-structure)
- [⚙️ Getting Started](#%EF%B8%8F-getting-started)
- [📡 Usage & Configuration](#-usage--configuration)
- [🗺️ Roadmap](#%EF%B8%8F-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [👤 Author & Acknowledgments](#-author--acknowledgments)

---

## 📖 About the Project

**Living ASCII** transforms a regular portrait photograph into an interactive, cinematic ASCII art scene directly in your browser.

Most ASCII art generators produce static text blocks. Living ASCII goes further by analyzing local contrast, hair strands, facial geometry, and edges to bring the portrait to life with subtle breathing, wind-swept hair, blinking eyes that follow your cursor, and atmospheric lighting — all without uploading your photo to any server.

---

## ✨ Features

- 🎬 **Cinematic Intro Reveal** — Starts zoomed in on the eyes and pulls back while scrambled characters settle radially into place.
- ✂️ **Automatic Background Removal** — Flood-fills transparent and near-white backdrops from the photo border and feathers edges smoothly into the scene.
- 🌬️ **Swaying Hair & Flyaways** — Detects thin flyaway strands at `4×4` sub-cell resolution and animates hair gusts along a configurable wind vector.
- 👀 **Eye Tracking & Blinking** — Pupils follow your cursor (or wander naturally when idle) with periodic single and double blinks.
- 🫁 **Subtle Breathing Motion** — Lower body and shoulders gently rise, widen, and sway at a natural breathing rhythm.
- 🌊 **Interactive Cursor & Click Ripples** — Soft cursor spotlight, rolling wave displacement around the pointer, expanding click shockwaves, and twinkling characters.
- 🌫️ **Atmospheric Backdrop & Post-Processing** — Drifting ASCII fog with a diagonal light beam, floating dust motes, dark-mode bloom, vignette, and film grain.
- 🎨 **Themes & PNG Export** — Switch between **Dark** and **Paper** themes (`T`) and save the current frame as a PNG (`S`).
- 🎯 **3-Click Calibration** — Press `C` and click left eye, right eye, and chin to generate ready-to-paste `PORTRAIT_SETTINGS`.
- 🔒 **Privacy-First** — Photos are read locally with `FileReader`; nothing ever leaves your machine.
- ♿ **Reduced Motion Support** — Respects `prefers-reduced-motion: reduce` by toning down camera and motion intensity.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5 `<canvas>`, Vanilla JavaScript (ES6+), CSS3 |
| **Tools (Optional)** | Node.js (used only by `tools/embed-photo.js` to embed a local photo) |

---

## 📸 Screenshots / Demo

> **TODO:** Add screenshots or a short GIF recording of the app in action.
> Place your images in an `assets/` folder (e.g., `assets/demo-dark.png`, `assets/demo-paper.png`) and uncomment the lines below:

```markdown
<!-- ![Dark Theme Demo](assets/demo-dark.png) -->
<!-- ![Paper Theme Demo](assets/demo-paper.png) -->
```

---

## 📂 Project Structure

```text
Living-ascii/
├── index.html          # Entry HTML page with canvas, file picker welcome overlay, and toast UI
├── style.css           # Full-viewport layout, Dark/Paper theme styles, and UI overlays
├── animated-ascii.js   # Core ASCII conversion, segmentation, animation loop, and interaction logic
├── portrait.js         # Default PORTRAIT_SETTINGS (eyes, face, wind, body, hand, fingers)
├── .gitignore          # Keeps .DS_Store and personal my-portrait.js out of version control
└── tools/              # Helper CLI scripts
    └── embed-photo.js  # Node script to base64-embed a photo into my-portrait.js
```

---

## ⚙️ Getting Started

### ✅ Prerequisites

- Any modern web browser (Chrome, Firefox, Safari, Edge).
- **Optional:** [Node.js](https://nodejs.org/) (only needed if you want to bake a default photo into `my-portrait.js` using `tools/embed-photo.js`).

### 📥 Installation

```bash
git clone https://github.com/pabitralenka07/Living-ascii.git
cd Living-ascii
```

No `npm install` or build step is required.

### ▶️ Running the Project

#### Option 1: Open directly in the browser
Open `index.html` in your browser (or serve the folder with any static server):

```bash
# Example using Python's built-in static server
python3 -m http.server 8080
```

Then visit `http://localhost:8080`, click **Choose a photo** (or drag and drop an image anywhere on the page), and press `C` to calibrate the eyes and chin.

#### Option 2: Pre-load a default photo locally
Use the helper script to embed a photo into `my-portrait.js` (which is gitignored so your photo stays private):

```bash
node tools/embed-photo.js path/to/your-photo.jpg
```

Re-running the command with a new photo preserves your existing `PORTRAIT_SETTINGS` in `my-portrait.js`.

---

## 📡 Usage & Configuration

### Keyboard & Mouse Controls

| Input | Action |
| :--- | :--- |
| **Mouse Move** | Controls eye gaze, cursor spotlight, and subtle ripple displacement |
| **Click** | Triggers an expanding ripple shockwave across the characters |
| `C` | Enter 3-step calibration (click left eye → right eye → chin) |
| `D` | Toggle debug overlay (shows original photo + green face/eye/body/hand shapes) |
| `T` | Toggle between **Dark** and **Paper** themes (saved in `localStorage`) |
| `S` | Download the current frame as `animated-ascii-portrait.png` |
| `R` | Replay the camera pull-back and character scramble reveal |
| `Esc` | Cancel calibration mode |

<details>
<summary>⚙️ Portrait Settings Reference (<code>portrait.js</code> / <code>my-portrait.js</code>)</summary>

All coordinates are normalized fractions of the image (`0.0` to `1.0` from top-left):

```js
window.PORTRAIT_SETTINGS = {
  // Eye centres and radii used for blinking & cursor tracking
  eyes: [
    { x: 0.40, y: 0.36, w: 0.07, h: 0.04 },
    { x: 0.56, y: 0.36, w: 0.07, h: 0.04 }
  ],
  // Face ellipse; dark pixels outside this oval are treated as hair
  face: { x: 0.48, y: 0.45, w: 0.16, h: 0.28 },
  // Wind direction vector for hair sway
  wind: { x: 1, y: -0.2 },
  // Optional polygons for dark clothing so it breathes instead of swaying like hair
  body: [],
  // Optional hand polygon & finger polylines (knuckle → tip) for glint highlights
  hand: [],
  fingers: []
};
```

</details>

---

## 🗺️ Roadmap

- [ ] Add a `LICENSE` file to the repository
- [ ] Add live demo deployment (GitHub Pages) and preview GIFs/screenshots
- [ ] TODO: Add custom character ramp / font size controls in the UI
- [ ] TODO: Add video / GIF export alongside PNG snapshot (`S`)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feat/your-feature`)
5. Open a Pull Request

---

## 📄 License

> **TODO:** Add a `LICENSE` file to the root of the repository (the project is intended to be MIT licensed).

---

## 👤 Author & Acknowledgments

**Pabitra Lenka**
- GitHub: [@pabitralenka07](https://github.com/pabitralenka07)
- Email: `TODO: Add preferred contact email or social links`

Built with plain JavaScript and the HTML5 Canvas 2D API.
