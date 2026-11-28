# HTML5 Sprite Demos

Two small, framework-free teaching examples for anyone learning how 2D games render sprites in a browser.

1. **Sprite-sheet animation** — load one image, crop a frame with Canvas drawImage, animate independently of display refresh, pause, step and vary frame rate.
2. **Movement and collision detection** — share an image across four objects with independent positions and animation phases, move with keyboard or touch, detect axis-aligned bounding-box intersections and highlight overlaps. Detection is deliberately separate from physical collision response.

## Run locally

Open index.html in a modern browser, keeping the files together, or run a local server:

    python3 -m http.server 8000

Then visit http://localhost:8000. No installation, frameworks or build process.

## Anatomy of a sprite

The original robot-sheet.png contains four 32 x 32 frames in a single horizontal row. The demos enlarge the sprite without smoothing. JavaScript supplies the source and destination rectangles to Canvas:

    ctx.drawImage(sheet, frame * 32, 0, 32, 32, x, y, 64, 64);

requestAnimationFrame schedules drawing; elapsed time controls movement and animation speed. Each sprite maintains its own state, even when sharing a single image.

The original artwork is created for these demos. No commercial game assets or dependencies are included.
