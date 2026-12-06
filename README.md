# Poser

https://github.com/user-attachments/assets/1582b812-e429-464a-a0ce-68858dad4da0

A minimal, self-contained pose-composition tool for figures. Intended to build composition references for image and video generation in ComfyUI (or similar pipelines): arrange one or more stylized figures in a scene, set camera, background, aspect ratio and resolution — then export a reference image (PNG) or a scene file (JSON).

Standalone single-file app — no build, no dependencies beyond a local browser and the Three.js CDN.

Try it: https://domg73.github.io/poser

## What it is

- 3D preview of stylized figures on a grid
- Pose each figure (stand / supine / prone, joint poses, rotation, height, vertical position)
- Pose presets: built-in presets plus your own saved poses (localStorage)
- Per-joint pose sliders (bend / twist), synced with direct 3D dragging
- Add cuboid blocks (color, width, length, height, rotation, vertical position, label) as composition placeholders
- Compose multiple figures side by side; duplicate or mirror a figure
- Control the camera (azimuth / elevation / distance / field of view, presets Front / Top / default)
- Set the scene (background, grid, spin); undo / redo any scene change
- Overlay a semi-transparent reference image (viewport only) to match poses from a photo
- Export a reference image (PNG) at a chosen aspect ratio and megapixel level — in color, depth or normal map for ControlNet —
  or export / import the scene (figures with poses, blocks) as JSON

## HUD

Sections are collapsible (state persisted); every control carries a hover tooltip. On desktop the export controls live in a toolbar centered at the top of the viewport; on narrow screens they move into the HUD's Export section (see below).

### Person
- **Chips** — quick switch between figures (active figure highlighted).
- **+ Person** — add a figure to the scene.
- **Duplicate** — clone the active figure.
- **Mirror** — mirror the active figure to the opposite side.
- **Delete** — remove the active figure (kept minimum: one).
- **Pose preset** — apply a built-in preset, or save / delete the current pose as your own.

### Orientation
- **Stand / Supine / Prone** — switch the active figure between standing upright and lying supine/prone.
- **↺ Reset pose** — reset the active figure's pose (joints, rotation, height, vertical position).
- **Invert motion** — reverse drag / slider directions (arm up vs down, leg up vs down).
- **Rotation** — yaw of the active figure (−180…180°).
- **Height** — height of the active figure (0.5…1.8).
- **Vertical position** — lift/position of the active figure (−1.5…1.5).

Direct manipulation in the viewport: drag the body to move the figure, drag a body ring to move it in the depth plane, drag a limb/joint hoop to pose it, and camera orbit via the scene.

### Joint
- **Joint** — pick the joint to pose (Torso, neck, shoulders, elbows, wrists, hips, knees, ankles…).
- **Bend / Twist** — rotate the selected joint in degrees; synced with dragging the joint hoop in the viewport.

### Blocks
- **Chips** — quick switch between blocks (active block highlighted).
- **+ Block / Delete block** — add a block / remove the active block.
- **Color** — red / blue / green / yellow / white.
- **Rotation / Width / Length / Height** — yaw and block dimensions.
- **Vertical position** — lift the block (−1.5…1.5).
- **Label** — optional name (e.g. "red car").

Direct manipulation in the viewport: drag the block body to move it across the floor, drag the yellow ring to rotate it, drag the yellow handle to raise/lower it.

### Camera
- **Azimuth** / **Elevation** / **Distance** — orbit parameters of the active camera.
- **Field of view** — focal length of the camera (20°–75°), saved with the scene.

### Scene
- **Background** — dark / light / transparent.
- **Grid** — toggle the floor grid.
- **Spin** — toggle auto-rotation of the camera.
- **Front / Top** — camera view presets (front view, top-down view).
- **↺ Reset camera / ↺ Reset scene** — reset camera (including default FOV) or everything (figures, camera, background, grid, spin).
- **↶ Undo / ↷ Redo** — step through scene changes (also Ctrl+Z / Ctrl+Shift+Z / Ctrl+Y).
- **Clear saved scene** — delete the scene auto-saved in this browser and reset the figures to their initial state (saved pose presets are kept).

### Reference image
- **Load image… / Remove** — overlay a semi-transparent backdrop image to match poses from a photo.
- **Opacity** — strength of the overlay. Viewport only: not saved with the scene, not included in exports.

### Export
On desktop these controls sit in the toolbar at the top of the viewport; on narrow screens the same controls appear in the HUD.

- **Aspect ratio** — 1:1, 2:3, 3:2, 3:4, 4:3, 9:16, 16:9, 21:9.
- **MP** — output resolution in megapixels (0.5…24).
- **Map type** — color (RGB), depth or normal map for ControlNet pipelines.
- **Export PNG** — download a reference image of the scene (transparent background included).
- **Export JSON** — download the scene (figures with poses and transforms, blocks) as JSON.
- **Import JSON** — restore a scene file (validated and clamped on load).

## Controls in the viewport

- Drag the figure body to move it across the floor.
- Drag the body ring/feet marker to move it into the back/front plane.
- Drag a joint hoop to pose (rotate) the corresponding limb.
- Drag a figure ring to rotate it; drag a block body to move it, a yellow ring to rotate it, a yellow handle to raise/lower it.
- Wheel / right-mouse / two-finger — camera orbit, pan and zoom (standard OrbitControls).

Keyboard:

- **Arrow keys** — nudge the active figure / block (Shift = bigger step).
- **Tab** — cycle the active figure.
- **G** — toggle the grid.
- **Delete / Backspace** — remove the active figure.
- **Ctrl/Cmd+Z / Ctrl+Shift+Z / Ctrl+Y** — undo / redo.
- **Escape** — close the license overlay.

## Notes

- Figures are stylized markers, not photoreal geometry — use the export as a composition reference.
- The tool does not generate imagery itself; it produces references that downstream tools (e.g. ComfyUI) can consume.
- The scene is automatically saved to localStorage and restored on reload; after a new version is published, pick it up with a manual hard reload (Ctrl+F5)
- **Disclaimer:** This is an independent open-source utility and is not affiliated with, endorsed by, or associated with Poser or Bondware, Inc. (`posersoftware.com`).

## Copyright

© 2026 Domenico Giuffrida (domg73)

## License

MIT
