# Standalone drawing avatar

Open `standalone-drawing-avatar.html` in a browser to use the drawing tools from PuruPuru PNGTuber without running the main app. If your browser blocks scripts or CSS when opened directly via `file://`, serve the files from any local HTTP server instead.

## Files

- `standalone-drawing-avatar.html`: Page to open in your browser
- `standalone-drawing-avatar.css`: Page styles
- `standalone-drawing-avatar.js`: Drawing, layer management, and PNG export

## Features

- Draw on the face base, eyes, mouth, front hair, back hair, and item layers. Back hair appears beneath front hair.
- Use the Brush, Fill, and Eraser tools. Adjust brush size, softness, and stroke smoothing. Turn on **Pressure** to vary stroke width with a tablet pen.
- Scroll to zoom, or drag with Space held down or with the middle mouse button to pan. Use **−**, **＋**, or **Fit** in the toolbar to adjust the view.
- A circular cursor shows the current brush size.
- Preview six expressions live at the top of the right panel. Click an expression to show its eyes and mouth on the drawing canvas.
- The layer list groups layers under **Base**, **Eyes**, **Mouth**, **Hair**, and **Items**.
- Color swatches show their colors without text. Changing the color replaces the selected swatch.
- Import PNGs up to 3 MB each, with up to 16 images per layer. You can adjust the position and scale of each imported PNG.
- Keep editing after generating the final PNGs.
- Save and load project JSON files up to 64 MB. The editor checks that it can reopen the file before saving. If the file exceeds the limit, the editor warns you and leaves the project unsaved.
- Undo history stores up to 30 changes to the drawing canvas and imported PNGs. It does not track interface changes such as layer selection or visibility. History is capped at 96 MB, so older steps are dropped first; in practice, expect to undo a dozen or so steps.

## Keyboard shortcuts

- `B`: Brush / `G`: Fill / `E`: Eraser
- `[` / `]`: Decrease or increase brush size
- `Ctrl+Z`: Undo / `Ctrl+Y`: Redo
- `+` / `-`: Zoom / `0`: Fit canvas / `Space` + drag: Pan

## Export

Select **Generate PNGs** to produce these files:

- `eyes-open-mouth-closed.png`
- `eyes-open-mouth-half.png`
- `eyes-open-mouth-open.png`
- `eyes-closed-mouth-closed.png`
- `eyes-closed-mouth-half.png`
- `eyes-closed-mouth-open.png`
- `front-hair.png`
- `back-hair.png`
- `item-*.png`

## Compatibility

The standalone editor consists of independent HTML, CSS, and JavaScript files so you can modify it on another computer without the main app. It cannot save directly to PuruPuru PNGTuber or create `.purupuru` files.
