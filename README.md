# Ghezy Pramudinata Briliantama | 3D Portfolio

An interactive, single-file 3D space-themed portfolio built with vanilla HTML, CSS, JavaScript, and Three.js.

Live site: [webprofileghezy.vercel.app](https://webprofileghezy.vercel.app)

## Overview

Information Systems student at Universitas Andalas (Padang, Indonesia) focusing on full-stack web, mobile apps, database design, AI prototyping, and system analysis.

The entire site runs inside a single `index.html` with no build step, no bundler, and no external 3D models or texture files. Every planet, meteor trail, nebula wisp, cosmic hand, and black hole is generated procedurally using Three.js geometry, `CanvasTexture`, and custom GLSL shaders.

## Sections & 3D Scenes

| Section | 3D Scene | Highlights |
| --- | --- | --- |
| **Home** | Procedural Planet | GLSL shader planet with atmosphere, wireframe shell, satellite, and clickable orbital navigation cards |
| **About** | Three Fiery Meteors | Displaced rocky basalt geometry with glowing fissures, multi-layer flame trails, and sparking embers |
| **Stack** | Interactive Word Globe | 30 tools across 6 categories with depth-based fading and hover/click category filtering |
| **Projects** | Cosmic Hand & Summons | Sculpted procedural hand casting 1 of 5 random space-magic animations (shuffle-bag, no repeats until all 5 play) to materialize the selected project card before opening the detail modal |
| **Journey** | Chronological Flight Path | 5 experiences ordered from oldest to newest (2025 to 2026) along a dashed orbital path with a flying ship and tooltips |
| **Contact** | 3D Black Hole | Event horizon, Fresnel photon ring, swirling accretion disk, gravitational lensing halo, infalling dust, and link-hover energy boost |

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript
- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) (WebGL + custom GLSL shaders)
- Google Fonts (`Space Grotesk` and `Archivo`)
- Responsive layout with `prefers-reduced-motion` support and a static fallback when WebGL is unavailable

## Project Structure

```text
.
├── index.html       # Complete site (styles, data, UI logic, Three.js scenes, shaders)
├── muka-gwej.png    # Profile photo used in the About section
├── .gitignore
└── README.md
```

## Running Locally

No installation or build step is needed. Open `index.html` directly in a modern browser, or serve the folder with any static server:

```bash
# Example using Python
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Updating Content

All portfolio copy, tools, projects, journey items, and links live in the `DATA` object near the top of the `<script>` tag in `index.html`. Edit it directly to add new projects, skills, or milestones.

## Contact

- LinkedIn: [linkedin.com/in/ghezypb](https://linkedin.com/in/ghezypb)
- Email: [ghezy123@gmail.com](mailto:ghezy123@gmail.com)
- GitHub: [github.com/Ghezy123](https://github.com/Ghezy123)
