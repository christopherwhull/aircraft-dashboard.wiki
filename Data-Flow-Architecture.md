# Data Flow Architecture

Complete data flow diagram showing how aircraft data moves from SDR through PiAware, Tracker, S3, to the Node.js server and GUI.

## System Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         AirSquawk Architecture                           │
└──────────────────────────────────────────────────────────────────────────┘

   ┌─────────────┐
   │   Aircraft  │  Transmitting ADS-B on 1090 MHz
   │   in Sky    │  (Position, Speed, Altitude, Callsign)
   └──────┬──────┘
          │ 1090 MHz RF
          ↓
   ┌─────────────┐
   │  RTL-SDR    │  Software Defined Radio
   │  Dongle     │  Receives 1090 MHz signals
   └──────┬──────┘
          │ USB
          ↓
   ┌─────────────────────┐
   │  PiAware / dump1090 │  Decodes ADS-B messages
   │  Raspberry Pi       │  Provides JSON feed
   │  Port 8080          │  http://piaware:8080/data/aircraft.json
   └──────┬──────────────┘
          │ HTTP JSON (every 1s)
          ↓
   ┌─────────────────────────────┐
   │  Aircraft Tracker (Python)  │  Enriches & Uploads
   │  aircraft_tracker.py        │
   ├─────────────────────────────┤
   │ • Polls PiAware (1s)        │
   │ • Enriches data             │
   │   - Registration lookup     │
   │   - Airline lookup          │
   │   - Aircraft type lookup    │
   │ • Tracks active flights     │
   │ • Uploads to S3 (5min)      │
   └──────┬──────────────────────┘
          │ S3 API (MinIO/AWS)
          ↓
   ┌─────────────────────────────┐
   │  S3 Storage (MinIO)         │  Object Storage
   │  Port 9000                  │
   ├─────────────────────────────┤
   │ Buckets:                    │
   │ • piaware-history/          │
   │   └─ positions/YYYY/MM/DD/  │
   │      └─ HH/positions_*.json │
   │ • active-flights/           │
   │ • airline-logos/            │
   │ • media-pack/               │
   └──────┬──────────────────────┘
          │ S3 API
          ↓
   ┌─────────────────────────────┐
   │  Node.js Server (Express)   │  API & WebSocket Server
   │  server.js - Port 3002      │
   ├─────────────────────────────┤
   │ • Position Cache (7 days)   │
   │ • Active flight tracking    │
   │ • Heatmap generation        │
   │ • API endpoints             │
   │ • WebSocket live updates    │
   │ • Data enrichment           │
   └──────┬──────────────────────┘
          │ HTTP/WebSocket
          ↓
   ┌─────────────────────────────┐
   │  Web Browser (GUI)          │  User Interface
   ├─────────────────────────────┤
   │ • index.html (Live view)    │
   │ • heatmap-leaflet.html      │
   │ • Leaflet maps              │
   │ • Real-time updates         │
   │ • Interactive charts        │
   └─────────────────────────────┘

   ┌─────────────────────────────┐
   │  Tile Proxy Server          │  Aviation Charts & Base Maps
   │  tile-proxy-server.js       │
   │  Port 3004                  │  ArcGIS, OSM, FAA Charts
   └─────────────────────────────┘
```

## Data Sources

### 1. Live Aircraft Positions (`/api/positions`)
- **Source**: Real-time position cache from aircraft tracker
- **Data**: Live aircraft positions with lat/lon coordinates, altitude, speed, heading
- **Update Frequency**: Continuous (via aircraft tracker polling PiAware)
- **Time Window**: Configurable (default 24 hours, supports custom hours)
- **Format**: JSON array of position objects with aircraft metadata

### 2. Historical Heatmap Data (`/api/heatmap-data`)
- **Source**: Position cache aggregated into grid cells
- **Data**: Aircraft position density aggregated into 1nm × 1nm grid cells
- **Grid Size**: 1 nautical mile squares (~0.0167° × ~0.0167°)
- **Purpose**: Visual density heatmap showing flight patterns
- **Format**: JSON with grid cell boundaries and position counts

### 3. Aircraft Enrichment Data (`/api/aircraft/batch`, `/api/aircraft/:icao24`)
- **Source**: S3-stored aircraft database (236K+ aircraft records)
- **Data**: Aircraft type, registration, manufacturer, operator/airline
- **Purpose**: Provides aircraft metadata for icons and tooltips
- **Cache**: Client-side TTL cache (60 seconds) to reduce API calls

### 4. Airline Database (`/api/airlines`)
- **Source**: Static airline code mapping database
- **Data**: Airline name ↔ IATA/ICAO code mappings (e.g., "American Airlines" → "AAL")
- **Purpose**: Logo lookup and airline identification
- **Format**: JSON object with airline codes as keys

### 5. Logo Assets (`/api/v2logos/:code`)
- **Source**: S3-stored manufacturer and airline logos
- **Data**: PNG/SVG logo files keyed by airline codes or manufacturer names
- **Purpose**: Aircraft icon display on heatmap
- **Fallback**: Generic aircraft SVG if logo not found

### 6. Flight Tracking (`/api/flight`, `/api/flights/batch`)
- **Source**: Position history analysis
- **Data**: Individual flight paths, squawk codes, altitude profiles
- **Purpose**: Detailed aircraft tracking and flight history
- **Features**: Bearing/distance calculations, altitude tracking

### 7. Squawk Code Lookup (`/api/squawk`)
- **Source**: Recent position data analysis
- **Data**: Current transponder codes for active aircraft
- **Purpose**: Emergency/safety monitoring (1200=emergency, 7500=hijack, etc.)
- **Format**: JSON with squawk codes per aircraft

## Tile Proxy Server Architecture

### Server Details
- **File**: `tile-proxy-server.js`
- **Port**: 3004 (configurable via PORT env var)
- **Purpose**: Local caching proxy for map tiles to reduce bandwidth and improve performance

### Supported Tile Sources

#### Aviation Charts (FAA via ArcGIS)
- **VFR Terminal Area**: `http://localhost:3004/tile/vfr-terminal/{z}/{x}/{y}`
  - Source: ArcGIS FAA VFR Terminal MapServer
  - Coverage: Airport approach/departure areas
  - Max Zoom: 12

- **VFR Sectional**: `http://localhost:3004/tile/vfr-sectional/{z}/{x}/{y}`
  - Source: ArcGIS FAA VFR Sectional MapServer
  - Coverage: En-route navigation charts
  - Max Zoom: 12

- **IFR Area Low**: `http://localhost:3004/tile/ifr-arealow/{z}/{x}/{y}`
  - Source: ArcGIS FAA IFR Area Low MapServer
  - Coverage: Low altitude instrument procedures
  - Max Zoom: 12

- **IFR Enroute High**: `http://localhost:3004/tile/ifr-enroute-high/{z}/{x}/{y}`
  - Source: ArcGIS FAA IFR High MapServer
  - Coverage: High altitude airways
  - Max Zoom: 12

#### General Base Maps
- **OpenStreetMap**: `http://localhost:3004/tile/osm/{z}/{x}/{y}.png`
- **Carto Voyager**: `http://localhost:3004/tile/carto/{z}/{x}/{y}{r}.png`
- **OpenTopoMap**: `http://localhost:3004/tile/opentopo/{z}/{x}/{y}.png`

#### ArcGIS Base Maps
- **World Imagery**: `http://localhost:3004/tile/arcgis-imagery/{z}/{x}/{y}`
- **World Street Map**: `http://localhost:3004/tile/arcgis-street/{z}/{x}/{y}`
- **World Topo Map**: `http://localhost:3004/tile/arcgis-topo/{z}/{x}/{y}`

### Caching System
- **Cache Location**: `./tile_cache/` directory (configurable)
- **Cache Size**: 5GB default (configurable via TILE_CACHE_MAX_BYTES)
- **Pruning**: Automatic cleanup every hour (configurable)
- **Format**: Disk-backed with file path structure: `{layer}/{z}/{x}/{y}.png`

### Configuration
- **Environment Variables**:
  - `PORT`: Server port (default: 3004)
  - `TILE_CACHE_DIR`: Cache directory (default: './tile_cache')
  - `TILE_CACHE_MAX_BYTES`: Max cache size in bytes (default: 5GB)
  - `CACHE_PRUNE_INTERVAL_MS`: Prune interval (default: 1 hour)

## Grid Layout System

### 1 Nautical Mile Grid
The heatmap system uses a **1 nautical mile (1nm) grid** for aggregating aircraft position density:

- **Grid Cell Size**: 1nm × 1nm squares
- **Coordinate Conversion**: 1° latitude ≈ 60 nautical miles
- **Longitude Adjustment**: Cosine of latitude for accurate sizing
- **Resolution**: ~0.0167° × ~0.0167° at mid-latitudes

### Grid Calculation Algorithm
```javascript
// Convert lat/lon to grid coordinates
function latLonToGrid(lat, lon) {
  const nmPerDegreeLat = 60; // 1° lat = 60 nm
  const nmPerDegreeLon = 60 * Math.cos(lat * Math.PI / 180); // Adjust for latitude

  const gridLat = Math.floor(lat * nmPerDegreeLat);
  const gridLon = Math.floor(lon * nmPerDegreeLon);

  return { gridLat, gridLon };
}

// Grid cell boundaries
function getGridBounds(gridLat, gridLon) {
  const lat_min = gridLat / 60;
  const lat_max = (gridLat + 1) / 60;
  const lon_min = gridLon / (60 * Math.cos((gridLat / 60) * Math.PI / 180));
  const lon_max = (gridLon + 1) / (60 * Math.cos((gridLat / 60) * Math.PI / 180));

  return { lat_min, lat_max, lon_min, lon_max };
}
```

### Database Architecture

#### S3 Object Storage
- **Primary Storage**: MinIO S3-compatible server (port 9000)
- **Buckets**:
  - `piaware-history/`: Historical position data
  - `active-flights/`: Current flight tracking
  - `airline-logos/`: Logo assets for aircraft icons
  - `media-pack/`: Static assets and documentation

#### Aircraft Database
- **Source**: OpenSky Network aircraft database
- **Size**: 236,000+ aircraft records
- **Fields**: ICAO hex, registration, manufacturer, model, operator
- **Update Frequency**: Monthly updates
- **Storage**: JSON files in S3

#### Position History
- **Structure**: `positions/YYYY/MM/DD/HH/positions_*.json`
- **Retention**: 7 days in memory cache, indefinite in S3
- **Compression**: Gzip for storage efficiency
- **Indexing**: Time-based partitioning for fast queries

## Remote Data Sources

### FAA Aviation Charts (via ArcGIS)
- **Provider**: Federal Aviation Administration
- **Service**: ArcGIS REST API MapServers
- **Charts Available**:
  - VFR Terminal Area Charts
  - VFR Sectional Charts
  - IFR Area Charts (Low/High)
- **Update Frequency**: As published by FAA
- **Access**: Public API (no authentication required)

### OpenSky Network
- **Aircraft Database**: Free aircraft registration database
- **Coverage**: Global aircraft registry
- **Update Frequency**: Monthly
- **License**: Open data license

### Base Map Providers
- **OpenStreetMap**: Open-source world map
- **CartoDB**: Styled base maps (Voyager)
- **OpenTopoMap**: Topographic mapping
- **ArcGIS**: Esri's world imagery and street maps

## Performance Optimizations

### Caching Strategy
- **Tile Cache**: 5GB disk cache for map tiles
- **Position Cache**: 7-day in-memory position history
- **Aircraft Cache**: TTL-based enrichment caching
- **Logo Cache**: Browser-side logo caching

### Data Processing
- **Batch Operations**: Prefer batch API calls over individual requests
- **Compression**: Gzip compression for JSON responses
- **Pagination**: Limit result sets for large datasets
- **Async Processing**: Non-blocking I/O operations

## Configuration Files

### Server Configuration
- `config.js`: Main server settings
- Environment variables for ports, cache sizes, S3 endpoints
- Database connection strings and API keys

### Client Configuration
- `public/config.js`: UI settings and defaults
- Map center coordinates and zoom levels
- Tile layer preferences and opacity settings

## Detailed Data Flow

### 1. Signal Reception (RF → Digital)

**Hardware: RTL-SDR Dongle**
- Frequency: 1090 MHz (ADS-B)
- Sample Rate: 2.4 MSPS
- Gain: Auto or ~40 dB

**Software: dump1090**
- Decodes Mode S ADS-B messages
- Extracts position, velocity, identification
- Maintains aircraft list in memory

**Data Format (Raw ADS-B):**
```
DF=17 (ADS-B Extended Squitter)
ICAO: a0a644
Message: Position (lat/lon/alt)
```

### 2. PiAware JSON Feed (Digital → Structured)

**Endpoint:** `http://piaware:8080/data/aircraft.json`

**Update Frequency:** ~1 second

**Sample Response:**
```json
{
  "now": 1733328000.5,
  "messages": 125486,
  "aircraft": [
    {
      "hex": "a0a644",
      "flight": "UAL123  ",
      "lat": 41.8781,
      "lon": -87.6298,
      "altitude": 35000,
      "vert_rate": 0,
      "track": 270,
      "speed": 450,
      "squawk": "1200",
      "rssi": -12.5,
      "seen": 0.2,
      "seen_pos": 0.5
    }
  ]
}
```

**Key Fields:**
- `hex`: ICAO 24-bit address (unique aircraft ID)
- `flight`: Callsign (8 characters, space-padded)
- `lat/lon`: Position in degrees
- `altitude`: Altitude in feet
- `speed`: Ground speed in knots
- `track`: Heading in degrees
- `squawk`: Transponder code
- `rssi`: Signal strength in dBFS

### 3. Tracker Processing (Structured → Enriched)

**Python Service:** `aircraft_tracker.py`

**Processing Steps:**

#### A. Data Acquisition
```python
response = requests.get(f"{piaware_url}/data/aircraft.json", timeout=5)
data = response.json()
aircraft_list = data.get('aircraft', [])
```

#### B. Enrichment
```python
# 1. Registration Lookup (ICAO hex → N-number)
registration = registration_from_hexid(hex)
# a0a644 → N12345

# 2. Airline Lookup (Callsign → Airline)
airline = get_airline_from_callsign(callsign)
# UAL123 → United Airlines

# 3. Aircraft Type Lookup (OpenSky DB)
aircraft_type = lookup_aircraft_type(hex)
# a0a644 → Boeing 737-800
```

#### C. Flight Tracking
```python
# Create/update flight record
if hex not in aircraft_tracking:
    aircraft_tracking[hex] = {
        'hex': hex,
        'callsign': callsign.strip(),
        'first_seen': timestamp,
        'positions': []
    }

# Add position
aircraft_tracking[hex]['positions'].append({
    'lat': lat,
    'lon': lon,
    'alt': alt,
    'timestamp': timestamp
})
```

#### D. Timeout Detection
```python
# Remove aircraft not seen in 5 minutes
timeout = time.time() - 300  # 5 minutes
for hex in list(aircraft_tracking.keys()):
    last_seen = aircraft_tracking[hex]['last_seen']
    if last_seen < timeout:
        # Upload flight to S3
        upload_flight(aircraft_tracking[hex])
        # Remove from tracking
        del aircraft_tracking[hex]
```

### 4. S3 Storage (Enriched → Persistent)

**Upload Frequency:** Every 5 minutes (configurable)

**Bucket Structure:**
```
piaware-history/
├── positions/
│   └── 2025/
│       └── 12/
│           └── 04/
│               ├── 00/
│               │   ├── positions_000000.json
│               │   ├── positions_000500.json
│               │   └── positions_001000.json
│               ├── 01/
│               ├── 02/
│               └── ...
└── flights/
    └── 2025/
        └── 12/
            └── 04/
                ├── flight_a0a644_153000.json
                └── flight_abc123_154500.json
```

**Position File Format:**
```json
{
  "timestamp": 1733328000000,
  "positions": [
    {
      "hex": "a0a644",
      "callsign": "UAL123",
      "lat": 41.8781,
      "lon": -87.6298,
      "alt": 35000,
      "gs": 450,
      "track": 270,
      "timestamp": 1733328000000,
      "rssi": -12.5,
      "squawk": "1200",
      "registration": "N12345",
      "airline": "United Airlines",
      "aircraft_type": "Boeing 737-800"
    }
  ]
}
```

**Flight File Format:**
```json
{
  "hex": "a0a644",
  "callsign": "UAL123",
  "registration": "N12345",
  "airline": "United Airlines",
  "aircraft_type": "Boeing 737-800",
  "first_seen": 1733328000000,
  "last_seen": 1733330000000,
  "duration_seconds": 2000,
  "positions": 400,
  "max_altitude": 38000,
  "min_altitude": 2500,
  "max_speed": 480,
  "distance_nm": 250
}
```

### 5. Node.js Server (Persistent → API)

**Server:** `server.js` (Express + Socket.io)

#### A. Startup Sequence
```javascript
// 1. Initialize S3 client
const s3 = new S3Client({ endpoint: 'http://minio:9000', ... });

// 2. Load position cache (last 7 days)
const positionCache = new PositionCache(s3, buckets);
await positionCache.loadHistoricalData();
// Loads ~1-7 days of positions into memory

// 3. Load databases
await aircraftDB.loadDatabase();      // OpenSky aircraft DB
await aircraftTypesDB.loadDatabase(); // Aircraft types

// 4. Start PiAware polling (every 1 second)
setInterval(pollPiAware, 1000);

// 5. Start WebSocket server
io.on('connection', handleWebSocketConnection);

// 6. Start HTTP server
server.listen(3002);
```

#### B. Live Data Polling
```javascript
async function pollPiAware() {
    // Get current aircraft from PiAware
    const response = await axios.get(`${PIAWARE_URL}/data/aircraft.json`);
    const aircraft = response.data.aircraft || [];
    
    // Update live tracking
    for (const ac of aircraft) {
        // Add to position cache
        positionCache.addPosition({
            hex: ac.hex,
            lat: ac.lat,
            lon: ac.lon,
            timestamp: Date.now()
        });
        
        // Update active flights
        if (!activeFlights[ac.hex]) {
            activeFlights[ac.hex] = {
                hex: ac.hex,
                callsign: ac.flight.trim(),
                firstSeen: Date.now(),
                positions: []
            };
        }
        activeFlights[ac.hex].lastSeen = Date.now();
    }
    
    // Broadcast to WebSocket clients
    io.emit('live-update', {
        aircraft: aircraft,
        timestamp: Date.now()
    });
}
```

#### C. Position Cache
**In-Memory Cache:** Last 7 days of positions

**Structure:**
```javascript
{
  positions: [
    { hex, lat, lon, alt, timestamp, ... },
    { hex, lat, lon, alt, timestamp, ... },
    ...
  ],
  byHex: {
    'a0a644': [position1, position2, ...],
    'abc123': [position1, position2, ...]
  },
  byHour: {
    '2025-12-04-15': [position1, position2, ...],
    '2025-12-04-16': [position1, position2, ...]
  }
}
```

**Queries:**
```javascript
// Get positions for specific aircraft
const track = positionCache.getPositionsByHex('a0a644', minutes=15);

// Get positions for time range
const positions = positionCache.getPositionsInRange(startTime, endTime);

// Get heatmap data
const heatmap = positionCache.getHeatmapGrid(hours=24);
```

### 6. API Endpoints (API → HTTP)

**Base URL:** `http://localhost:3002/api`

#### Live Data
```javascript
// Current aircraft
GET /api/positions?hours=1
Response: [{ hex, callsign, lat, lon, alt, ... }]

// Live flights
GET /api/flights
Response: [{ hex, callsign, firstSeen, lastSeen, ... }]

// Single aircraft track
GET /api/track?hex=a0a644&minutes=15
Response: { track: [{ lat, lon, alt, timestamp }, ...] }
```

#### Historical Data
```javascript
// Heatmap
GET /api/heatmap-data?hours=24
Response: { grid: [{ lat_min, lat_max, lon_min, lon_max, count }, ...] }

// Position timeseries
GET /api/position-timeseries-live?minutes=60&resolution=5
Response: { buckets: [{ time, count, aircraft: [...] }, ...] }

// Historical stats
GET /api/historical-stats
Response: { totalFlights, totalPositions, byDay: {...} }
```

#### Enrichment
```javascript
// Batch aircraft data
POST /api/aircraft/batch
Body: { icao24: ['a0a644', 'abc123'] }
Response: [{ hex, registration, model, airline, ... }]

// Single aircraft
GET /api/aircraft/a0a644
Response: { hex, registration, model, airline, ... }
```

### 7. WebSocket Real-time (API → WebSocket)

**Protocol:** Socket.io

**Client Connection:**
```javascript
const socket = io('http://localhost:3002');

// Subscribe to live updates
socket.on('live-update', (data) => {
    // data.aircraft = current aircraft list
    // data.timestamp = update time
    updateMap(data.aircraft);
});

// Subscribe to new flights
socket.on('new-flight', (flight) => {
    addFlightToList(flight);
});

// Subscribe to flight ended
socket.on('flight-ended', (flight) => {
    removeFlightFromList(flight);
});
```

**Server Broadcast:**
```javascript
// Every second
io.emit('live-update', {
    aircraft: currentAircraft,
    timestamp: Date.now()
});

// When new flight detected
io.emit('new-flight', {
    hex: 'a0a644',
    callsign: 'UAL123',
    firstSeen: Date.now()
});
```

### 8. GUI Rendering (HTTP/WebSocket → Visual)

**Frontend:** Leaflet + JavaScript

#### A. Map Initialization
```javascript
// Base map
const map = L.map('map').setView([41.8781, -87.6298], 8);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);

// Optional: Aviation chart overlay
L.tileLayer('http://localhost:3003/tiles/chicago/{z}/{x}/{y}.png', {
    opacity: 0.4
}).addTo(map);
```

#### B. Live Aircraft Markers
```javascript
const aircraftMarkers = {};

function updateAircraft(aircraft) {
    for (const ac of aircraft) {
        if (!aircraftMarkers[ac.hex]) {
            // Create new marker
            const icon = L.divIcon({
                html: `<div class="aircraft-marker" style="transform: rotate(${ac.track}deg)">✈</div>`,
                className: 'aircraft-icon'
            });
            aircraftMarkers[ac.hex] = L.marker([ac.lat, ac.lon], { icon })
                .addTo(map)
                .bindPopup(`${ac.flight} - ${ac.altitude}ft`);
        } else {
            // Update existing marker
            aircraftMarkers[ac.hex].setLatLng([ac.lat, ac.lon]);
            aircraftMarkers[ac.hex].setRotationAngle(ac.track);
        }
    }
}

// Connect to WebSocket
socket.on('live-update', (data) => {
    updateAircraft(data.aircraft);
});
```

#### C. Heatmap Layer
```javascript
// Fetch heatmap data
fetch('/api/heatmap-data?hours=24')
    .then(r => r.json())
    .then(data => {
        // Convert grid to points
        const heatmapData = data.grid.map(cell => [
            (cell.lat_min + cell.lat_max) / 2,
            (cell.lon_min + cell.lon_max) / 2,
            cell.count
        ]);
        
        // Create heatmap layer
        const heatLayer = L.heatLayer(heatmapData, {
            radius: 25,
            blur: 15,
            maxZoom: 13,
            max: 1.0,
            gradient: {
                0.0: 'blue',
                0.5: 'yellow',
                1.0: 'red'
            }
        }).addTo(map);
    });
```

#### D. Track Polylines
```javascript
// Fetch track for specific aircraft
fetch(`/api/track?hex=a0a644&minutes=15`)
    .then(r => r.json())
    .then(data => {
        // Create polyline
        const coords = data.track.map(p => [p.lat, p.lon]);
        const polyline = L.polyline(coords, {
            color: 'blue',
            weight: 2,
            opacity: 0.7
        }).addTo(map);
        
        // Fit map to track
        map.fitBounds(polyline.getBounds());
    });
```

## Performance Characteristics

### Latency
- **RF to PiAware:** <100ms
- **PiAware to Tracker:** 1-2 seconds
- **Tracker to S3:** 5 minutes (batch)
- **S3 to Server Cache:** On startup + incremental
- **Server to GUI:** <100ms (WebSocket)

**Total Live Latency:** ~1-2 seconds

### Throughput
- **PiAware → Tracker:** ~50-200 aircraft updates/second
- **Tracker → S3:** ~100-500 positions every 5 minutes
- **Server → GUI:** ~50-200 aircraft updates/second (WebSocket)
- **API Requests:** ~100-1000 req/min typical

### Storage
- **S3 Position Data:** ~100-500 MB/day
- **Server Memory Cache:** ~500 MB - 2 GB (7 days)
- **Tile Cache:** Up to 5 GB (configurable)

## Data Retention

### Real-time (In-Memory)
- **Active Aircraft:** Current + 5 minutes
- **Position Cache:** 7 days
- **Active Flights:** Current + 1 hour

### Historical (S3)
- **Positions:** Indefinite (or lifecycle policy)
- **Flights:** Indefinite
- **Aggregated Stats:** Indefinite

### Logs
- **Server Logs:** 14 days (compressed after 1 day)
- **Tracker Logs:** 30 days
- **Access Logs:** 90 days

## See Also

- [Aircraft Tracker](Aircraft-Tracker) - Python tracker details
- [Tile Server API](Tile-Server-API) - GeoTIFF tile serving
- [S3 Storage Strategy](S3-Storage-Strategy) - Why S3 and bucket organization
- [API Documentation](API) - Complete API reference
- [Configuration Guide](https://github.com/christopherwhull/aircraft-dashboard/blob/feature/manage-minio-safety/CONFIGURATION.md) - config.js reference
