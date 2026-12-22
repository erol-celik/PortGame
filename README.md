# Port Simulation

**English** · [Türkçe](README.tr.md)

A browser-based 2D port/container-yard driving simulation built with vanilla HTML5 Canvas and JavaScript. The player operates a vehicle inside a simulated container terminal, picking up and delivering containers while following safety rules (speed limits, horn usage near workers) under a shift timer and efficiency scoring system.

![A truck driving through the container terminal, with the task and score panels](docs/driving.png)

## Features

- Top-down 2D world rendered on HTML5 Canvas (zones, buildings, ship, parked trucks, pedestrians, cones, seagulls)
- Task system: pick up an assigned container and deliver it to the drop zone
- Safety rules tracking: speed limit compliance and horn usage near workers, with a live violation counter
- Efficiency score and shift clock UI overlay
- Mini-map (TOS-style) panel
- Vehicle status panel (speed, load, fuel)
- Horn and reverse-alarm audio feedback

## Tech Stack

- Plain HTML5, CSS3, and JavaScript (no frameworks, no build step, no external dependencies)
- Runs entirely in the browser via the Canvas 2D API

## Project Structure

```
index.html      Page shell and UI overlay markup
style.css       Styling for the UI overlay and canvas layout
game.js         Game logic, rendering, and simulation loop
sources/        Image and audio assets (sprites, sound effects)
```

## Getting Started

No build tools or package manager are required. To run the game locally, serve the project folder with any static file server (opening `index.html` directly via `file://` may block asset loading in some browsers due to CORS restrictions).

Using Node.js (if installed):

```bash
git clone https://github.com/erol-celik/PortGame.git
cd PortGame
npx serve .
```

Or using Python:

```bash
python -m http.server 8000
```

Then open the printed local URL (e.g. `http://localhost:8000`) in your browser.

## Usage / Controls

- `W` / `A` / `S` / `D`: drive
- `Space`: pick up or drop off a container
- `E`: horn (required near workers)
- Double-tap `Space` after the shift ends: restart

Complete the operation order (pick up and deliver the assigned container) before the shift clock runs out while maintaining a clean safety record to maximize your efficiency score.

## License

All rights reserved.
