# CyberCircuit 3D

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=flat-square)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=flat-square)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black&style=flat-square)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-https%3A//enesbinmalik.github.io/CyberCircuit-3D-0f766e?style=flat-square)](https://enesbinmalik.github.io/CyberCircuit-3D/)

> **Browser‑based 3D racer** built with vanilla HTML5 Canvas, CSS3, and ES2022 JavaScript. No external libraries, no build step, playable instantly on GitHub Pages.

| Category | Detail |
|---|---|
| **Engine** | HTML5 Canvas 2D with mathematical perspective projection (vanishing point, Z‑axis scaling) |
| **Physics** | Delta‑time fixed‑feel loop, gravity, jump, compress/slide, progressive speed scaling |
| **Audio** | Web Audio API — triangle/sawtooth/sine oscillators, noise bursts, real‑time synthesis |
| **Graphics** | 60+ on‑screen entities: obstacles, collectibles, particles, floating text, trail, speed lines |
| **Controls** | Keyboard (A/D or Arrow keys, Space/W for jump, S/A‑down for compress), Touch swipe, Pause (P/ESC) |
| **Persistence** | localStorage for high‑score (best) and mute preference, versioned envelope |
| **Responsive** | 320 px–1600 px seamless, prefers‑reduced‑motion support, vertical‑only orientation on mobile |
| **Accessibility** | `aria‑label`, `focus‑visible`, `prefers‑reduced‑motion`, semantic heading order |

## Live Demo

Play the game instantly — no install, no download:

**https://enesbinmalik.github.io/CyberCircuit-3D/**

> **[Open in GitHub Pages →](https://enesbinmalik.github.io/CyberCircuit-3D/)**

The demo loads the same `index.html` from the `main` branch. First‑time load may take ~2 seconds while the Web Audio context resumes; thereafter it runs at 60 fps with zero dependencies.

## Screenshots

![Gameplay](docs/ekran-1.png)

![Paused](docs/ekran-2.png)

## Project Summary

**CyberCircuit 3D** is a browser‑based endless racer rendered entirely on an HTML5 `<canvas>`. The world is projected using a custom perspective math model (no Three.js, no WebGL): each entity’s screen coordinates are computed from its 3D position `(x, y, z)` via a vanishing‑point formula, giving a convincing 3D sensation with minimal code. The visual style is cyber‑punk fiber‑optic themed, with neon accents, particle bursts, and a HUD displaying score, best core count, and real‑time Gbps speedometer.

Core gameplay loops:

1. **Lane navigation** — shift left/right between three lanes, dodge obstacles.
2. **Jump / Compress** — time your leap over low firewall obstacles or slide under high laser gates.
3. **Core collection** — collect glowing CPU cores to maintain combo multiplier and boost peak Gbps.
4. **Progressive difficulty** — speed scales with √score; obstacle density and “corrupted” / “laser” tier increase as you progress.
5. **Local persistence** — high score and mute preference survive browser restarts.

The entire game is ~76 KB of HTML + CSS + JS, runs on any modern browser, and requires **no build step** or external dependencies. It’s ideal for portfolio or “no‑dependency” showcase contexts.

## Gameplay & Controls

| Action | Key / Control |
|---|---|
| **Shift lane** | `A` / `D` or `←` / `→` |
| **Jump** | `W` / `Space` / `↑` |
| **Compress / Slide** | `S` / `↓` |
| **Pause / Resume** | `P` / `Esc` |
| **Mute / Unmute** | `M` |
| **Touch Swipe** | Swipe left/right → lane change; swipe up → jump; swipe down → compress |

**Goal:** Travel the farthest distance without crashing, collect as many CPU cores as possible, and maintain the highest combo multiplier. The game ends when an obstacle collides with the player’s hitbox (swept 3D AABB test).

## Installation & Local Running

No build toolchain required. Follow these steps to run locally:

1. **Clone the repo** (or download the `.zip`):
   ```bash
   git clone https://github.com/EnesBinMalik/CyberCircuit-3D.git
   cd CyberCircuit-3D
   ```

2. **Serve the files** (or open `index.html` directly) — the game is a single self-contained HTML file. For the best experience (especially Web Audio), serve from a local HTTP server (VS Code **Live Server**, `python -m http.server`, `npx serve`, etc.):
   ```bash
   # Using Python
   python -m http.server 4173
   # then open http://localhost:4173

   # Using Node (if npx serve is available)
   npx serve . -l 4173
   ```

3. **Open `http://localhost:4173`** in a Chromium‑based browser (Chrome, Edge, Brave, Firefox). The canvas will auto‑resize to window dimensions.

4. **Optional — Play in standalone mode**: drag the `index.html` into your browser if you prefer file‑protocol, though some features (Web Audio context resume) work best via `http://` or `https://`.

## Developer Signature

<div align="center">

**Developed &amp; Engineered by Enes Öztürk**

</div>

> *No artificial‑intelligence generators, no scaffold leftovers, no external assets. 100 % vanilla web technologies.*

---

**Issues / Feedback?** Open an issue on GitHub or contact via the portfolio link.

<!--
## Development Notes (for contributors)

- All math is pure 2D Canvas projection — no Three.js, no WebGL.
- Delta‑time (`dt`) based updates ensure consistent feel across refresh rates.
- Web Audio `resume()` is called on first user interaction (browser policy).
- localStorage keys: `cybercircuit3d_best_score_v1`, `cybercircuit3d_muted_v1`.
- obstacle & core wave generator is deterministic given the same seed; replay‑able if seed is logged.
-->