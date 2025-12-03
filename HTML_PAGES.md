# HTML Pages Documentation

This document summarizes the main HTML pages in the project and includes screenshots for reference.

## Heatmap - `public/heatmap-leaflet.html`

Purpose: Interactive Leaflet-based 1nm grid heatmap showing live aircraft positions, hover tooltips, long/persistent tracks, and controls for time window, color, and overlays.

Key features:
- Hover tooltips show registration, airline, squawk, altitude, speed, and track/time information.
- Per-flight 1 Hz polling while hovered for near-real-time updates.
- Batch enrichment of visible and persisted hexes via `/api/flights/batch`.
- Long tracks polling for visible hexes (toggleable) and persistent track storage on click.
- Dark mode and UI controls for track window and live toggle.

Screenshot:

![Heatmap Leaflet Page](screenshots/heatmap-leaflet.png)

Notes:
- To capture an updated screenshot, run `node tools/screenshot-heatmap.js` (requires Playwright and Chromium installed).
- The page expects the server to be available at `http://localhost:3002` by default; override with `DASHBOARD_URL` env var.
