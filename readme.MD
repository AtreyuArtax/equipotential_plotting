# Equipotential Lines Visualizer

A lightweight, browser-based tool for creating **2D equipotential maps** and **3D surface plots** from CSV/Excel-like data. Everything runs client-side in your browser—no installs or servers required.

## What It Does
- Turns a grid of values (e.g., voltages) into:
  - **2D contour maps** with labeled equipotential lines
  - **3D surface plots** with optional z-contours
- Provides clean, export-ready visuals for teaching, research, or reports
- Exports directly to **high-resolution PNG** or **landscape PDF**

## How It Works
1. **Input Data**
   - Paste CSV/TSV-style data into the text area
   - Or upload a `.csv` file
   - Optionally mark the **first row/column as axis labels**
   - Data is parsed into `X`, `Y`, and `Z` arrays for plotting

2. **Customize the Plot**
   - Choose plot type: *2D equipotentials* or *3D surface*
   - Pick from multiple **color gradients** (Viridis, Plasma, Jet, etc.)
   - Adjust the **number of contour lines** (2–50)
   - Resize the plot interactively with the **height slider**
   - In 2D mode, aspect ratio is locked 1:1 for accuracy

3. **Interact**
   - Plots update live when you change data or settings
   - Responsive layout that resizes with your browser
   - 3D mode supports zoom, rotate, and pan with the mouse

4. **Export**
   - Save plots as:
     - **PNG** (1200×900 px, high-resolution)
     - **PDF** (US Letter, landscape, centered)
   - File names auto-reflect mode (`equipotential_map` or `3d_surface_map`)

## Key Features
- **Two visualization modes**: 2D labeled contour maps, 3D interactive surfaces
- **Flexible input**: paste data or upload CSV
- **Customizable look**: color scales, contour density, adjustable plot height
- **Export-ready**: clean PNGs and PDFs, landscape format
- **Client-side only**: secure, no data leaves your computer
- **Single file app**: just open `index.html` in your browser