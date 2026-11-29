# Changelog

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
