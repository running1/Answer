# Lightweight Charts Demo

## File

- `lightweight-charts-architecture.html`

## What it demonstrates

- Two-pane page architecture:
  - Main pane: multi-line time series (left + right price scales)
  - Sub pane: area + histogram as secondary panel
- Custom drawing layer:
  - Canvas overlay rendered on top of the main pane
  - Draw segment with two clicks (start/end)
  - Drag segment endpoints to edit
  - Persist all segments in `localStorage`

## Quick start

Open `lightweight-charts-architecture.html` directly in browser.

## Minimal interaction flow

1. Click `Draw Segment: OFF` to enable draw mode.
2. Click first point in the main chart (segment start).
3. Click second point (segment end), segment is saved immediately.
4. Drag either endpoint handle to edit.
5. Reload page to verify persistence from `localStorage`.