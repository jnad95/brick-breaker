# Brick Breaker

A standalone HTML5 Canvas Brick Breaker game built with zero external dependencies (single HTML file: HTML + CSS + JavaScript), plus a comprehensive iframe-based browser test suite.

**Live Demo (GitHub Pages):** https://jnad95.github.io/brick-breaker/

## Features

- Classic 8×10 brick grid with an 8-color gradient (red → purple) and 1 HP per brick
- Row-scaled scoring (50 pts top row down to 10 pts bottom row) with floating score popups
- Angle-based paddle bouncing (center = upward, edges = sharper angle)
- Progressive ball speed increase on each brick hit
- Ball trail effect (last 5 positions) and particle bursts (6–8 squares per brick)
- 3 lives displayed as hearts (`♥ ♥ ♥`), level indicator (`Level 1`), pause overlay, game over and win screens
- State machine: `ready`, `playing`, `paused`, `gameover`, `won`
- `requestAnimationFrame` loop with clamped delta time
- Built-in 44-test harness (`test.html`) verifying state machine, paddle, ball physics, bricks, score/lives, visuals, and edge cases

## Requirements

- Any modern web browser (Chrome, Firefox, Safari, Edge)
- Optional for running `test.html` locally without `file://` iframe origin restrictions: Python 3 or any static HTTP server

## Run Locally

### Play the game

Open `index.html` directly in your browser, or serve the folder over HTTP:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

### Run the test suite

Serve the folder over HTTP (recommended so iframe access works in Chromium-based browsers):

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/test.html`. All 44 tests run automatically on load, and you can click **Re-run all** to re-execute them.

## Controls

| Input | Action |
| --- | --- |
| `Left` / `Right` Arrow keys | Move paddle |
| Mouse movement | Move paddle horizontally |
| `Space` | Launch ball (when ready) / Restart (from Game Over) |
| `P` | Pause / Resume during play |
| `R` | Restart game at any time |

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       ├── ci.yml       # Validates HTML/JS syntax and runs test.html in headless Chromium
│       └── pages.yml    # Deploys static site to GitHub Pages
├── .gitignore
├── README.md
├── index.html           # Complete Brick Breaker game (HTML + CSS + JS)
└── test.html            # Automated iframe test harness (44 tests)
```

## Deployment

This project is a static site deployed automatically to **GitHub Pages** via `.github/workflows/pages.yml` on pushes to `main` (or manually via `workflow_dispatch`).

- Production URL: https://jnad95.github.io/brick-breaker/
- Test harness URL: https://jnad95.github.io/brick-breaker/test.html
