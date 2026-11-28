# Background Remover

A single-file tool that turns a white or black background into transparency. It runs entirely in your browser: no install, no server, and images are never uploaded.

**Use it:** download `index.html` and open it in Chrome, Edge or Firefox. (To use it online, turn on GitHub Pages in the repo settings.)

## Features (latest version)
- Removes white or black backgrounds, auto-detected or chosen manually
- Solid mode for objects and Glow mode for smoke, glow and shadows
- Inside areas: remove all enclosed white/black, or click to pick which areas to remove or keep (for example, keep eye whites)
- Edge cleanup: loose specks, colored edge fringe, shrink edge, faint edge pixels, trim
- Batch work with an image tray: add images, switch between them, close them
- Export PNG, WebP or JPG (flattened on a chosen backdrop color); several images export as a ZIP
- Zoom and pan, hold to compare with the original, view on transparent, white, black, magenta or any color

## Versions
| File | What changed |
|---|---|
| `versions/v1-original-wip.html` | Original tool: outside background removal, tolerance, softness, shrink, trim |
| `versions/v2-inside-areas.html` | Inside areas: remove all or pick by clicking, highlight overlay |
| `versions/v3-edge-cleanup-dark.html` | Edge cleanup (specks, fringe fix, faint pixels) and a dark theme |
| `versions/v4-studio-ui.html` | Pro-studio redesign: tabbed inspector, floating toolbar, empty and processing states, export formats |
| `versions/v5-image-tray.html` | Image tray: keep several images open, switch and close them, choose export scope |

`index.html` is always a copy of the newest version.
