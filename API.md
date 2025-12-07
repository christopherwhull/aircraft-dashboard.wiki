# AirSquawk API Documentation

Complete API reference for the AirSquawk Node.js server. This page documents all HTTP endpoints, WebSocket events, and data formats.

## Overview

**Base URL:** `http://localhost:3002/api/`

**Server:** Express.js on port 3002 (configurable)

**Authentication:** None (local network deployment)

**Rate Limiting:** None (configurable in production)

---

## Core Data Endpoints

### GET `/api/positions`
Returns live aircraft positions within a specified time window.

**Parameters:**
- `hours` (number, optional): Hours to look back (default: 24)

**Response:**
```json
{
  "aircraftCount": 42,
  "positions": [
    {
      "hex": "A1B2C3",
      "lat": 40.7128,
      "lon": -74.0060,
      "altitude": 35000,
      "speed": 500,
      "heading": 90,
      "squawk": "1234",
      "timestamp": 1700000000000,
      "manufacturer": "Boeing",
      "aircraft_model": "737-800",
      "operator": "American Airlines"
    }
  ]
}
```

### GET `/api/heatmap-data`
Returns aircraft position density aggregated into a 1 nautical mile grid.

**Parameters:**
- `hours` (number, optional): Hours to look back (default: 24)

**Response:**
```json
{
  "grid": [
    {
      "lat_min": 40.0,
      "lat_max": 41.0,
      "lon_min": -75.0,
      "lon_max": -74.0,
      "count": 15
    }
  ],
  "totalPositions": 1250,
  "gridResolution": 1.0
}
```

### GET `/api/aircraft/:icao24`
Returns detailed information for a specific aircraft.

**Parameters:**
- `icao24` (string, required): ICAO 24-bit hex identifier

**Response:**
```json
{
  "icao24": "A1B2C3",
  "registration": "N123AA",
  "manufacturer": "Boeing",
  "model": "737-800",
  "typecode": "B738",
  "operator": "American Airlines",
  "operator_icao": "AAL"
}
```

### POST `/api/aircraft/batch`
Returns batch aircraft information for multiple ICAO identifiers.

**Request Body:**
```json
{
  "icao24": ["A1B2C3", "B2C3D4", "C3D4E5"]
}
```

**Response:**
```json
{
  "aircraft": [
    {
      "icao24": "A1B2C3",
      "registration": "N123AA",
      "manufacturer": "Boeing",
      "model": "737-800",
      "operator": "American Airlines"
    }
  ]
}
```

---

## Airline & Logo Endpoints

### GET `/api/airlines`
Returns the complete airline database with code mappings.

**Response:**
```json
{
  "AAL": {
    "name": "American Airlines",
    "icao": "AAL",
    "iata": "AA",
    "country": "United States"
  }
}
```

### GET `/api/v2logos/:code`
Returns airline or manufacturer logo image.

**Parameters:**
- `code` (string, required): Airline code (IATA/ICAO) or manufacturer name

**Response:** PNG/SVG image or 404 if not found

---

## Flight Tracking Endpoints

### GET `/api/flights`
Returns current active flights.

**Response:**
```json
{
  "flights": [
    {
      "hex": "A1B2C3",
      "callsign": "UAL123",
      "altitude": 35000,
      "speed": 450,
      "heading": 270,
      "squawk": "1200",
      "manufacturer": "Boeing",
      "model": "737-800"
    }
  ]
}
```

### POST `/api/flights/batch`
Returns batch flight information for multiple aircraft.

**Request Body:**
```json
{
  "icao24": ["A1B2C3", "B2C3D4"]
}
```

**Response:**
```json
{
  "flights": [
    {
      "hex": "A1B2C3",
      "callsign": "UAL123",
      "manufacturer": "Boeing",
      "model": "737-800"
    }
  ]
}
```

### GET `/api/track`
Returns historical track points for an aircraft.

**Parameters:**
- `hex` (string, required): Aircraft hex identifier
- `minutes` (number, optional): Minutes to look back (default: 15)

**Response:**
```json
{
  "track": [
    {
      "lat": 40.7128,
      "lon": -74.0060,
      "alt": 35000,
      "timestamp": 1700000000000
    }
  ]
}
```

---

## Analytics Endpoints

### GET `/api/airline-stats`
Returns airline activity statistics.

**Response:**
```json
{
  "totalFlights": 1250,
  "airlines": [
    {
      "code": "AAL",
      "name": "American Airlines",
      "count": 45,
      "percentage": 3.6
    }
  ]
}
```

### GET `/api/squawk-transitions`
Returns squawk code transition data.

**Response:**
```json
{
  "transitions": [
    {
      "hex": "A1B2C3",
      "from": "1200",
      "to": "7500",
      "timestamp": 1700000000000,
      "manufacturer": "Boeing"
    }
  ]
}
```

### GET `/api/reception-range`
Returns reception range analysis data.

**Response:**
```json
{
  "range": {
    "maxDistance": 250.5,
    "avgDistance": 45.2,
    "totalAircraft": 1250
  }
}
```

---

## System Status Endpoints

### GET `/api/health`
Returns basic system health status.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": 1700000000000,
  "uptime": 3600
}
```

### GET `/api/server-status`
Returns detailed server performance metrics.

**Response:**
```json
{
  "memory": {
    "used": 150000000,
    "total": 500000000,
    "percentage": 30
  },
  "cpu": {
    "usage": 15.5
  },
  "cache": {
    "hits": 1250,
    "misses": 45
  }
}
```

### GET `/api/cache-status`
Returns cache statistics and status.

**Response:**
```json
{
  "positionCache": {
    "entries": 1250,
    "size": "2.5MB",
    "oldest": 1700000000000
  },
  "aircraftCache": {
    "entries": 500,
    "hits": 9500,
    "misses": 250
  }
}
```

### GET `/api/config`
Returns current UI configuration.

**Response:**
```json
{
  "mapCenter": [40.7128, -74.0060],
  "defaultZoom": 8,
  "tileLayer": "arcgis-street",
  "heatmapOpacity": 0.7
}
```

---

## WebSocket Events

**Connection:** `ws://localhost:3002`

**Protocol:** Socket.io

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

---

## Notes for Developers

- Prefer batch endpoints (`/api/flights/batch`, `/api/aircraft/batch`) for UI enrichment to avoid excessive API calls
- Use `/api/track` for aircraft trail drawing - optimized for in-memory cache access
- Grid layout uses 1 nautical mile resolution for heatmap density calculations
- Logo endpoints support both airline codes and manufacturer names for fallback

## See Also

- [Data Flow Architecture](Data-Flow-Architecture) - Complete system data flow
- [Aircraft Tracker](Aircraft-Tracker) - Data source feeding the API
- [Tile Server API](Tile-Server-API) - Aviation chart tile serving
- [Cache Status](Cache_Status) - Understanding cache behavior
- [Heatmap Guide](Heatmap) - Heatmap endpoint usage

