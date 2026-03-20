# Booth Creation Exhibition Simulator

This is a static HTML booth layout and display simulator project with 3D scene, furniture placement, object editing, import/export, and screenshot features.

## Project Overview

- File: `index.html`
- Features:
  - 3D view with floor, walls, and signage
  - Add tables, chairs, TV, display tables, posters, etc.
  - Drag-move/rotate/scale objects (TransformControls)
  - Auto-layout and batch Excel/HTML import
  - JSON save/load
  - 2D/3D camera perspectives (top, front, isometric)
  - Auto-generated signage, dragon-wall, chip cabinets, display walls
  - One-click screenshot (multi-view composite)

## Requirements

- Modern browser support (Chrome, Edge, Firefox, Safari)
- Recommended to use local HTTP server (avoid file:// restrictions)

## How to use: online or offline

### 1. Direct open (offline)
1. Download or clone the project folder.
2. Open `index.html` in file explorer.
3. The page will open in your browser and you can begin.

### 2. Local HTTP server (recommended)
1. Open PowerShell / terminal in project folder:
   - `cd C:\Users\mmcv\Desktop\booth-creation`
2. If Python is installed:
   - `python -m http.server 8000`
3. Open browser:
   - `http://localhost:8000`
4. Refresh after edits to update view.

## Main steps (based on index.html)

1. Set booth dimensions: width/depth, wall style, booth name on left panel.
2. Generate structure automatically: click "Update structure" or the scene updates automatically.
3. Add objects:
   - Table, chair, TV, display table, exhibit, poster, lighting
   - Select an object and choose move/rotate/scale mode.
4. Object list: select, delete, or modify from the list.
5. Import files:
   - "Import JSON" load saved design
   - "Import Excel/HTML" batch load company data
6. Export:
   - "Export JSON" download current layout
   - "Screenshot" generate composite image
7. Camera views:
   - "Top", "Front", "Isometric"

## GitHub link

- https://github.com/11409390-afk/booth-creation

## Suggested improvements

- Split CSS/JS into separate files
- Add UI tips and multilingual support
- Use stable `three.js` module paths
- Add save history (undo/redo)
