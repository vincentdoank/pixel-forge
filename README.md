# Pixel Forge

A lightweight, browser-based pixel art and sprite animation editor. Pixel Forge runs as a static web app, so you can host it on **GitHub Pages** without a backend or build process.

## Features

### Pixel art editor
- Create transparent canvases with custom width and height (8–256 px).
- Draw with Pencil, Eraser, Fill Bucket, Eyedropper, Line, Rectangle, and Ellipse tools.
- Adjust brush size from 1–16 px, with a live brush-size indicator on the canvas.
- Choose colors with the color picker or HEX input.
- Use the built-in palette, add custom colors, or reset the palette.
- Toggle pixel grid lines and canvas preview; adjust zoom or fit the canvas.
- Undo and redo edits.
- Import an image and scale it onto the current canvas.
- Export artwork as a crisp PNG without editor grid lines.

### Layers
- Each animation frame owns its own independent layer stack.
- New frames start with one empty layer.
- Duplicate frames copy their layers and artwork.
- Add, duplicate, delete, rename, hide/show, and reorder layers.
- Adjust layer opacity.
- Hidden layers are excluded from the rendered result and exports.

### Animation
- Create, duplicate, and delete frames.
- Switch between frames in the timeline.
- Preview the animation with adjustable playback FPS.
- Use the previous-frame onion-skin shadow while drawing.
- Export frames as a PNG sprite sheet and choose the number of columns.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a modern desktop browser.
3. Click **New** to create a canvas, or start drawing on the default 32 × 32 canvas.
4. Import an image if you want to use existing artwork as a starting point.
5. Use the timeline and layer panel to create sprite animations.

No installation, account, or server is required for local use.

## Deploy with GitHub Pages

1. Create a GitHub repository (for example, `pixel-forge`).
2. Put the app file in the repository root and name it **`index.html`**.
3. Commit and push the file to the `main` branch.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **`main`** and folder **`/ (root)`**, then save.
7. Wait for GitHub Pages to publish the site. Your app will be available at the URL shown in the Pages settings.

Because Pixel Forge is a static client-side app, no backend or environment variables are needed.

## Keyboard shortcuts

| Shortcut | Tool / action |
|---|---|
| `B` | Pencil |
| `E` | Eraser |
| `G` | Fill Bucket |
| `I` | Eyedropper |
| `L` | Line |
| `U` | Rectangle |
| `O` | Ellipse |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |

## Notes

- Artwork is processed in your browser. The app does not upload your drawings to a server.
- Export your work before closing or refreshing the page. The current version does not provide project-file saving or automatic cloud storage.
- The PNG sprite sheet export combines the visible layers of each frame.
- For the best editing experience, use a modern desktop browser.

## License

No license has been specified yet. Add a `LICENSE` file if you want to grant others explicit permission to use, modify, and distribute this project.

---

**PIXEL FORGE · PIXEL ART & SPRITE EDITOR**  
Designed & developed by Vincent
