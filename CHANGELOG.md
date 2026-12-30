# Changelog

## 0.4.0 — 2026-12-30
- Knowunity design: **its own app icon with Pavi**, the new mascot of the Studio AI (a round blue glow ball with big eyes,
  a waving arm and a star on its antenna) on the lilac tile, with the app's letters as a white badge — in the Dock /
  taskbar; in the window Pavi peeks out of the big logo tile (applogo.js, the same in every app).

## 0.3.0 — 2026-12-12
- New: **the layouts are now really built differently**, not just other corners: **Modern** has one bar for menu and
  options and the tools as a dock below the work area; **CLI** puts the menu as a status line at the bottom (like tmux)
  and starts the options bar with a prompt; **Focus** has one slim bar and the tool rail waits at the left edge until you
  point at it; **Mirrored** has the options bar below the work area; **Proton** shows the menus as a list in a sidebar on
  the left, with the big action button on top. **Custom** combines all of it (menu bar top / bottom / sidebar / pill, one
  or two bars, options bar top / bottom, tool rail left / right / bottom / floating, corners „Pill“). The previews in the
  layout picker show the new structure.
- New: **Knowunity** theme and layout, in the style of the Knowunity app: dark night blue with its lilac accent (dark
  letters on lilac), pill buttons standing on a ledge, the menus as a floating pill tab bar at the bottom, the work area
  and panels as big rounded cards, heavy headings. The app logo follows the theme.

## 0.2.1 — 2026-11-30
- Fixed: with many open tabs the right panel / dock no longer gets pushed out of the window (layouts with the panels beside the work area, e.g. Focus, Proton, Custom).

## 0.2.0 — 2026-11-17
- New: theme **Proton** — dark violet-grey with a violet accent, and the app logo in the violet fade of the Proton apps (menu bar, start page, Dock / taskbar).
- New: layout **Proton** — one calm frame: menu, tool bar, rail and side panels share the frame color without lines, the panels sit on the left, the work area is a rounded sheet inside the frame; roomy, no status bar. Works with every theme.

## 0.1.0 — 2026-11-14
**First version** — Video Studio, the video editor of the Studio family (Pre-Alpha).
- Projects (`.vstudio`) with frame size and frame rate; the last project comes back at start.
- Import videos, sound and pictures; timeline with several video and audio tracks: move, trim, split (also with the razor),
  delete and close the gap, copy / paste, snapping, zoom, hide / mute tracks, undo / redo.
- Titles; opacity, volume and fades per clip; preview with frame by frame and jumping between cuts.
- Export as MP4 (macOS, Windows) or WebM (Linux), or sound only (M4A / WAV), with the bundled LGPL FFmpeg.
- MCP server (`--mcp`): list_folder, media_info, read_project.
- All Studio themes and layouts, German / English, customizable shortcuts.
