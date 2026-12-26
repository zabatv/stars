# Home Galaxy / Stars

An interactive, procedural galaxy visualization built with a single HTML file, vanilla JavaScript and Canvas 2D.

## Demo

![Home Galaxy screenshot](docs/screenshot.png)

![Actual animated galaxy demo](docs/demo.gif)

## Features

- Procedural distribution and color of stars, with continuously animated orbital movement.
- Drag the canvas to rotate the view; use the mouse wheel to zoom.
- Adjustable star count from 500 to 15,000; default 4,000.
- Responsive canvas and pointer/touch input.

## Run locally

Open `index.html` in a modern browser, or serve this directory with `python -m http.server 8000` and open `http://localhost:8000`.

No build step or JavaScript dependencies. An optional Google Fonts stylesheet supplies Space Mono; the browser falls back to local fonts when offline.

## Project structure

- `index.html` — styles, procedural star generation, projection, animation, and controls.
- `docs/` — screenshots or recordings captured from the actual app.

## Status

Local interactive visualization. No server or account is required.