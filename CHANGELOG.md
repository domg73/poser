# Changelog

All notable changes to Poser, relative to the previous single-file release.

## [1.1.1] - 2026-12-05

### Removed

- **Auto-update** (silent self-reload when the published module hash changes): unreliable in the field — repeated reloads were observed even when the loaded page was already current, and the root cause could not be confirmed. Updating is now fully manual: hard reload (Ctrl+F5) after a new publish.
- Scene auto-save to localStorage and the CDN watchdog are unaffected: after a manual reload the scene is restored exactly as before

## [1.1.0] - 2026-12-05

### Added

- **Pose presets**: built-in presets plus user-saved poses (localStorage), with a full-row selector and "— Pose preset —" placeholder
- **Per-joint sliders** (Bend / Twist in degrees, limits from the joint map, synced with 3D dragging), default joint = Torso
- **Duplicate / Mirror** for puppets
- **Undo / Redo**: HUD buttons plus Ctrl+Z / Ctrl+Shift+Z / Ctrl+Y, scene snapshots, grouped undo for nudge shortcuts
- **ControlNet export modes**: depth and normal maps, via a map-type selector in the export toolbar
- **Camera FOV slider** (20°–75°), persisted in the scene JSON
- **Reference image**: semi-transparent backdrop image (load / remove + opacity slider); viewport only — not saved, not exported
- **Export toolbar outside the HUD** (`#topbar`), centered at the top on desktop; on mobile (≤640px) the same controls move into the HUD's Export section (one single DOM copy, re-placed on breakpoint change)
- **"Clear saved scene"** moved into the HUD's SCENE section (full width), with an explanatory tooltip
- **Collapsible HUD sections** (state persisted) and themed scrollbar
- **Unified themed hover tooltips** replacing native `title` on every control (instant show, viewport-clamped placement, hidden on scroll/resize)
- **Keyboard shortcuts**: arrows = nudge (Shift = bigger step), Tab = cycle puppets, G = toggle grid, Delete/Backspace = remove puppet, Escape = close license
- **Auto-update**: silent reload when the published module hash changes, plus scene auto-save to localStorage (zero loss across reloads)
- **CDN watchdog**: error overlay instead of a blank page when the Three.js CDN is unreachable
- **Defensive JSON import validation**: field clamping, caps of 24 puppets / 40 blocks, sanitized orientation/poses
- **Reset camera** now also restores the default FOV (Front/Top views leave it untouched)

### Fixed

- Empty/invalid snapshots could enter the history, making undo throw `invalid scene json` and leave the UI half-updated — `pushHistory` now rejects them
- Geometry leak when removing puppets/blocks
- Puppet hit-testing now distance-aware (clicks no longer pick the wrong figure)
- `preserveDrawingBuffer` so PNG / depth / normal exports capture the frame correctly
- Auto-update could reload in a loop when a stale copy was served from cache: remote extraction now uses the same parser as the live DOM, the reload navigation is cache-busted, and reloads are capped (3 per 15 min) as a loop breaker