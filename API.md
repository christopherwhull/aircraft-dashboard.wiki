# AirSquawk API Documentation

Complete API reference for the AirSquawk Node.js server. This page documents all HTTP endpoints, WebSocket events, and data formats.

## Overview

**Base URL:** `http://localhost:3002/api`

**Server:** Express.js on port 3002 (configurable)

**Authentication:** None (local network deployment)

**Rate Limiting:** None (configurable in production)

## Quick Reference

This page documents the most commonly used server API endpoints and their basic request/response shapes. Use these examples when calling endpoints directly, writing tests, or asking the AI to modify behavior.

## Key endpoints

- `GET /api/heatmap-data?hours=<n>`
  - Returns a 1nm grid heatmap for the requested past `<n>` hours.
  - Response: `{ grid: [ { lat_min, lat_max, lon_min, lon_max, count }, ... ] }`.

- `GET /api/positions?hours=<n>`
  - Returns recent aircraft positions. The UI uses this for live markers; prefer small `hours` for live UX.

- `GET /api/position-timeseries-live?minutes=<n>&resolution=<m>`
  - Returns time-bucketed position counts and per-bucket aircraft lists for recent minutes.

- `GET /api/track?hex=<hex>&minutes=<n>`
  - Returns recent track points for an aircraft hex (short-tail drawing).
  - Response: `{ track: [ { lat, lon, alt, timestamp }, ... ] }`.

- `GET /api/flights` and `POST /api/flights/batch`
  - `GET /api/flights` lists flights; fields may include `aircraft_model`, `manufacturer`, and `bodyType` when available.
  - `POST /api/flights/batch` accepts `{ icao24: [...] }` and returns a lightweight batch of flight/enriched data (used to avoid many per-marker calls in the UI).

- `POST /api/aircraft/batch` and `GET /api/aircraft/:icao24`
  - Batch and per-aircraft metadata endpoints for registration, model, and other lookup fields.

- `GET /api/squawk-transitions`
  - Aggregated squawk transition data; returned records are enriched when type data is available.

- `GET /api/airlines`, `GET /api/aircraft-types`, `GET /api/airline-database`
  - Return reference lists used by the UI and enrichment flows.

- `GET /api/v1logos/:airlineCode` and `GET /api/v2logos/:airlineCode`
  - Logo image endpoints used by the UI (calls return image content or 404).

- `GET /api/health`, `GET /api/server-status`, `GET /api/cache-status`
  - Health and runtime status endpoints; useful for automated checks and headless captures.

- `GET /cache/tile-metadata?layer=...&z=...&x=...&y=...` (tile proxy admin)
  - Returns the cached tile metadata JSON (if present) or basic file information for a specific cached tile. Use this to inspect `sourceUrl`, `upstreamService` and other provenance fields when debugging the tile cache.

- `POST /api/restart`
  - Controlled restart endpoint for CI/ops. Requires `RESTART_API_TOKEN` environment variable to be set on the server.

## Enrichment fields (when present)

Many endpoints return enriched aircraft fields when the types database or the OpenSky aircraft DB contains that information. Common fields:

- `manufacturer` — e.g. `"Boeing"`
- `bodyType` — e.g. `"Narrow Body"`, `"Regional Jet"`
- `aircraft_model` — e.g. `"Boeing 737-800"`

These appear on flight records, squawk records, and some position-timeseries responses where enrichment is merged.

## WebSocket Events

**Connection:** `ws://localhost:3002`

**Protocol:** Socket.io

### Client → Server Events
None currently implemented (unidirectional server → client)

### Server → Client Events

#### `live-update`
Broadcast every 1 second with current aircraft data.

**Payload:**
```json
{
  "aircraft": [
    {
      "hex": "a0a644",
      "flight": "UAL123",
      "lat": 41.8781,
      "lon": -87.6298,
      "alt": 35000,
      "gs": 450,
      "track": 270,
      "squawk": "1200",
      "timestamp": 1733328000000
    }
  ],
  "timestamp": 1733328000000
}
```

#### `new-flight`
Emitted when a new aircraft is first detected.

**Payload:**
```json
{
  "hex": "a0a644",
  "callsign": "UAL123",
  "firstSeen": 1733328000000
}
```

#### `flight-ended`
Emitted when an aircraft is no longer visible (5 minute timeout).

**Payload:**
```json
{
  "hex": "a0a644",
  "callsign": "UAL123",
  "duration": 1800000,
  "lastSeen": 1733329800000
}
```

## Notes for developers

- Prefer the batch endpoints (`/api/flights/batch`, `/api/aircraft/batch`) for UI enrichment to avoid S3 scans or per-marker requests.
- Use `/api/track` and `positionCache` for short-tail drawing in the client; the endpoint is optimized to read from in-memory cache rather than heavy S3 operations.
- When adding/changing endpoints, update `lib/api-routes.js`, then update this page and `docs/AI_HELPER.md` so the AI assistant and the wiki stay in sync.

## Example Requests

### curl Examples

**Get current positions:**
```bash
curl "http://localhost:3002/api/positions?hours=1" | jq
```

**Get aircraft track:**
```bash
curl "http://localhost:3002/api/track?hex=a0a644&minutes=15" | jq
```

**Get heatmap data:**
```bash
curl "http://localhost:3002/api/heatmap-data?hours=24" | jq
```

**Batch aircraft lookup:**
```bash
curl -X POST http://localhost:3002/api/aircraft/batch \
  -H "Content-Type: application/json" \
  -d '{"icao24":["a0a644","abc123"]}' | jq
```

### JavaScript Examples

**Fetch positions:**
```javascript
const response = await fetch('/api/positions?hours=1');
const positions = await response.json();
console.log(`Found ${positions.length} aircraft`);
```

**WebSocket connection:**
```javascript
const socket = io('http://localhost:3002');

socket.on('live-update', (data) => {
    console.log(`Received ${data.aircraft.length} aircraft`);
    updateMap(data.aircraft);
});

socket.on('new-flight', (flight) => {
    console.log(`New flight: ${flight.callsign} (${flight.hex})`);
});
```

## See Also

- [Data Flow Architecture](Data-Flow-Architecture) - Complete system data flow
- [Aircraft Tracker](Aircraft-Tracker) - Data source feeding the API
- [Tile Server API](Tile-Server-API) - Separate GeoTIFF tile server API
- [Cache Status](Cache_Status) - Understanding cache behavior
- [Heatmap Guide](Heatmap) - Heatmap endpoint usage
- [Positions](Positions) - Position data details

