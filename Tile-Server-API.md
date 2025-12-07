# Tile Proxy Server API

The **Tile Proxy Server** (`tile-proxy-server.js`) serves map tiles from various providers with local caching for improved performance. Supports FAA aviation charts via ArcGIS, OpenStreetMap, and other base map providers.

## Overview

The tile proxy server runs on port **3004** (configurable) and provides on-the-fly tile caching from remote map services. It includes disk caching, request throttling, and support for multiple tile formats.

## Architecture

```
┌──────────────────┐
│  Remote Tile     │
│  Providers       │
│  • ArcGIS FAA    │
│  • OpenStreetMap │
│  • CartoDB       │
└────────┬─────────┘
         │ HTTP
         ↓
┌──────────────────────┐
│  Tile Proxy Server   │
│  (Port 3004)         │
├──────────────────────┤
│ • Request routing    │
│ • Disk caching       │
│ • Rate limiting      │
│ • Error handling     │
└────────┬─────────────┘
         │ HTTP
         ↓
┌──────────────────────┐
│  Leaflet Map         │
│  (heatmap-leaflet.html)│
│  L.tileLayer(...)    │
└──────────────────────┘
```

## Base URL

```
http://localhost:3004/tile/
```

## Supported Tile Layers

### FAA Aviation Charts (ArcGIS)

#### VFR Terminal Area
**URL:** `/tile/vfr-terminal/{z}/{x}/{y}`
- **Source:** ArcGIS FAA VFR Terminal MapServer
- **Coverage:** Airport approach and departure areas
- **Max Zoom:** 12
- **Format:** PNG
- **Usage:**
```javascript
L.tileLayer('http://localhost:3004/tile/vfr-terminal/{z}/{x}/{y}', {
    maxZoom: 12,
    attribution: 'FAA VFR Terminal'
}).addTo(map);
```

#### VFR Sectional
**URL:** `/tile/vfr-sectional/{z}/{x}/{y}`
- **Source:** ArcGIS FAA VFR Sectional MapServer
- **Coverage:** En-route navigation charts
- **Max Zoom:** 12
- **Format:** PNG

#### IFR Area Low
**URL:** `/tile/ifr-arealow/{z}/{x}/{y}`
- **Source:** ArcGIS FAA IFR Area Low MapServer
- **Coverage:** Low altitude instrument procedures
- **Max Zoom:** 12
- **Format:** PNG

#### IFR Enroute High
**URL:** `/tile/ifr-enroute-high/{z}/{x}/{y}`
- **Source:** ArcGIS FAA IFR High MapServer
- **Coverage:** High altitude airways
- **Max Zoom:** 12
- **Format:** PNG

### General Base Maps

#### OpenStreetMap
**URL:** `/tile/osm/{z}/{x}/{y}.png`
- **Source:** OpenStreetMap tile server
- **Coverage:** Worldwide
- **Max Zoom:** 19
- **Format:** PNG

#### Carto Voyager
**URL:** `/tile/carto/{z}/{x}/{y}{r}.png`
- **Source:** CartoDB Voyager tiles
- **Coverage:** Worldwide
- **Max Zoom:** 20
- **Format:** PNG
- **Retina:** Supports {r} for retina tiles

#### OpenTopoMap
**URL:** `/tile/opentopo/{z}/{x}/{y}.png`
- **Source:** OpenTopoMap
- **Coverage:** Worldwide topographic
- **Max Zoom:** 17
- **Format:** PNG

### ArcGIS Base Maps

#### World Imagery
**URL:** `/tile/arcgis-imagery/{z}/{y}/{x}`
- **Source:** ArcGIS World Imagery
- **Coverage:** Worldwide satellite/aerial
- **Max Zoom:** 23
- **Format:** JPEG/PNG
- **Note:** Uses {y}/{x} coordinate order (TMS)

#### World Street Map
**URL:** `/tile/arcgis-street/{z}/{y}/{x}`
- **Source:** ArcGIS World Street Map
- **Coverage:** Worldwide streets
- **Max Zoom:** 23
- **Format:** PNG
- **Note:** Uses {y}/{x} coordinate order (TMS)

#### World Topo Map
**URL:** `/tile/arcgis-topo/{z}/{y}/{x}`
- **Source:** ArcGIS World Topographic
- **Coverage:** Worldwide topographic
- **Max Zoom:** 23
- **Format:** PNG
- **Note:** Uses {y}/{x} coordinate order (TMS)

## Caching System

### Disk Cache
- **Location:** `./tile_cache/` directory
- **Structure:** `{layer}/{z}/{x}/{y}.png`
- **Max Size:** 5GB (configurable via `TILE_CACHE_MAX_BYTES`)
- **Pruning:** Automatic cleanup every hour
- **Metadata:** Stores source URL and timestamp

### Cache Statistics
- **Endpoint:** `GET /cache/stats`
- **Returns:** Cache hit/miss ratios, size, file counts

### Cache Management
- **Clear Cache:** `POST /cache/clear`
- **Clear Layer:** `POST /cache/clear/{layer}`

## Configuration

### Environment Variables
```bash
PORT=3004                                    # Server port
TILE_CACHE_DIR=./tile_cache                  # Cache directory
TILE_CACHE_MAX_BYTES=5368709120             # 5GB max cache
CACHE_PRUNE_INTERVAL_MS=3600000             # 1 hour prune interval
REQUEST_TIMEOUT_MS=10000                    # 10 second timeout
MAX_CONCURRENT_REQUESTS=10                  # Request throttling
```

### Layer Configuration
Each tile layer is configured in the server code with:
- Upstream URL pattern
- Coordinate system (XYZ vs TMS)
- File extension
- Request headers
- Error handling

## Usage in Leaflet

### Basic Setup
```javascript
// FAA VFR Sectional with aviation charts
const aviationLayer = L.tileLayer('http://localhost:3004/tile/vfr-sectional/{z}/{x}/{y}', {
    maxZoom: 12,
    attribution: 'FAA Aviation Charts'
});

// OpenStreetMap base layer
const osmLayer = L.tileLayer('http://localhost:3004/tile/osm/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: 'OpenStreetMap contributors'
});

// Layer control
const baseLayers = {
    "OpenStreetMap": osmLayer,
    "FAA VFR Sectional": aviationLayer
};

L.control.layers(baseLayers).addTo(map);
```

### Layer Groups
```javascript
// Aviation overlay on street map
const streetMap = L.tileLayer('http://localhost:3004/tile/arcgis-street/{z}/{y}/{x}');
const aviationCharts = L.tileLayer('http://localhost:3004/tile/vfr-terminal/{z}/{x}/{y}', {
    opacity: 0.7
});

streetMap.addTo(map);
aviationCharts.addTo(map);
```

## Performance Features

### Request Optimization
- **Concurrent Requests:** Limited to prevent overwhelming upstream servers
- **Timeout Handling:** 10-second timeout with retry logic
- **Error Recovery:** Fallback to cached tiles on upstream failure

### Cache Efficiency
- **Hit Rate Monitoring:** Tracks cache performance
- **LRU Pruning:** Removes least recently used tiles
- **Size Limits:** Prevents disk space exhaustion

### Monitoring
- **Health Check:** `GET /health`
- **Cache Stats:** `GET /cache/stats`
- **Request Logs:** W3C formatted access logs

## Troubleshooting

### Common Issues

#### Tiles Not Loading
1. Check server is running: `curl http://localhost:3004/health`
2. Verify cache directory exists and is writable
3. Check upstream service availability

#### Cache Issues
1. Clear cache: `curl -X POST http://localhost:3004/cache/clear`
2. Check disk space: `df -h`
3. Monitor cache stats: `curl http://localhost:3004/cache/stats`

#### Coordinate System Problems
- ArcGIS layers use TMS coordinates ({z}/{y}/{x})
- OSM/Carto use XYZ coordinates ({z}/{x}/{y})
- Verify correct coordinate order in Leaflet configuration

## Development

### Adding New Layers
1. Add layer configuration to `tile-proxy-server.js`
2. Test tile URLs manually
3. Update documentation
4. Test in Leaflet application

### Cache Debugging
- Use `/cache/tile-metadata/{layer}/{z}/{x}/{y}` to inspect cached tile info
- Check server logs for upstream request failures
- Monitor cache hit/miss ratios

## See Also

- [Data Flow Architecture](Data-Flow-Architecture) - System overview
- [API](API) - Main API endpoints
- [Heatmap](Heatmap) - Heatmap usage guide

**Parameters:**
- `chart` (string): Chart identifier (`chicago`, `detroit`, `greenbay`)
- `z` (number): Zoom level (0-20)
- `x` (number): Tile X coordinate
- `y` (number): Tile Y coordinate

**Example:**
```bash
curl http://localhost:3003/tiles/chicago/8/65/95.png -o tile.png
```

**Response:**
- **200 OK**: PNG image (Content-Type: `image/png`)
- **404 Not Found**: Chart not found or tile out of bounds
- **500 Internal Server Error**: Tile generation failed

**Caching:**
Tiles are cached in `tile_cache/` directory up to 5GB. Cache is pruned hourly using LRU strategy.

### 2. List Available Charts
**GET** `/charts`

Returns metadata for all available sectional charts.

**Example:**
```bash
curl http://localhost:3003/charts | jq
```

**Response:**
```json
{
  "chicago": {
    "name": "Chicago Sectional",
    "bounds": {
      "north": 44.0,
      "south": 40.0,
      "east": -85.0,
      "west": -91.0
    },
    "available": true
  },
  "detroit": {
    "name": "Detroit Sectional",
    "bounds": {
      "north": 44.5,
      "south": 40.5,
      "east": -80.0,
      "west": -86.0
    },
    "available": true
  },
  "greenbay": {
    "name": "Green Bay Sectional",
    "bounds": {
      "north": 46.0,
      "south": 42.0,
      "east": -85.0,
      "west": -92.0
    },
    "available": true
  }
}
```

### 3. Chart Bounds
**GET** `/bounds/:chart`

Returns the geographic bounding box for a specific chart.

**Example:**
```bash
curl http://localhost:3003/bounds/chicago
```

**Response:**
```json
{
  "chart": "chicago",
  "name": "Chicago Sectional",
  "bounds": {
    "north": 44.0,
    "south": 40.0,
    "east": -85.0,
    "west": -91.0
  }
}
```

### 4. Health Check
**GET** `/health`

Returns server health status.

**Example:**
```bash
curl http://localhost:3003/health
```

**Response:**
```json
{
  "status": "ok",
  "uptime": 3600,
  "charts_loaded": 3,
  "cache_size_mb": 450.5,
  "cache_entries": 1250
}
```

### 5. Clear Cache
**POST** `/clear-cache`

Clears the tile cache (requires authentication in production).

**Example:**
```bash
curl -X POST http://localhost:3003/clear-cache
```

**Response:**
```json
{
  "status": "ok",
  "cleared": 1250,
  "freed_mb": 450.5
}
```

## Configuration

Configure in `config.js`:

```javascript
module.exports = {
  server: {
    geotiffPort: 3003,  // Tile server port
  },
  tileCache: {
    directory: './tile_cache',
    maxSizeBytes: 5 * 1024 * 1024 * 1024,  // 5 GB
    pruneIntervalSeconds: 3600  // 1 hour
  }
};
```

## Chart Configuration

Charts are defined in `geotiff-server.js`:

```javascript
const chartConfigs = {
    'chicago': { 
        path: 'C:\\Users\\chris\\Chicago SEC.tif', 
        name: 'Chicago Sectional',
        bounds: null // Loaded automatically
    },
    'detroit': { 
        path: 'C:\\Users\\chris\\Detroit SEC.tif', 
        name: 'Detroit Sectional',
        bounds: null
    },
    'greenbay': { 
        path: 'C:\\Users\\chris\\Green Bay SEC.tif', 
        name: 'Green Bay Sectional',
        bounds: null
    }
};
```

## Leaflet Integration

### Basic Usage
```javascript
// Add Chicago sectional as base layer
const chicagoChart = L.tileLayer('http://localhost:3003/tiles/chicago/{z}/{x}/{y}.png', {
    maxZoom: 14,
    minZoom: 6,
    attribution: 'FAA Sectional Charts',
    opacity: 0.6
});

// Add to map
chicagoChart.addTo(map);
```

### Layer Control
```javascript
const baseMaps = {
    "Street Map": L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png'),
    "Chicago Sectional": L.tileLayer('http://localhost:3003/tiles/chicago/{z}/{x}/{y}.png'),
    "Detroit Sectional": L.tileLayer('http://localhost:3003/tiles/detroit/{z}/{x}/{y}.png'),
    "Green Bay Sectional": L.tileLayer('http://localhost:3003/tiles/greenbay/{z}/{x}/{y}.png')
};

L.control.layers(baseMaps).addTo(map);
```

### With Heatmap Overlay
```javascript
// Base map
const baseLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png');

// Sectional chart overlay
const chartLayer = L.tileLayer('http://localhost:3003/tiles/chicago/{z}/{x}/{y}.png', {
    opacity: 0.4
});

// Heatmap overlay
const heatmapLayer = L.heatLayer(heatmapData, {
    radius: 25,
    blur: 15,
    maxZoom: 13
});

// Add all to map
baseLayer.addTo(map);
chartLayer.addTo(map);
heatmapLayer.addTo(map);
```

## Technical Details

### Tile Generation Pipeline

1. **Coordinate Conversion**
   ```javascript
   // Convert tile coordinates to lat/lon bounds
   const bounds = tileToBounds(z, x, y);
   ```

2. **GeoTIFF Window Selection**
   ```javascript
   // Select pixels from GeoTIFF within bounds
   const window = [left, top, right, bottom];
   const rasters = await image.readRasters({ window });
   ```

3. **Reprojection**
   ```javascript
   // Convert from GeoTIFF CRS to Web Mercator (EPSG:3857)
   proj4.defs('EPSG:32616', '+proj=utm +zone=16 +datum=WGS84');
   const [x, y] = proj4('EPSG:32616', 'EPSG:4326', [easting, northing]);
   ```

4. **Image Processing**
   ```javascript
   // Resize and compress with Sharp
   const pngBuffer = await sharp(rgbBuffer, {
       raw: { width, height, channels: 3 }
   })
   .resize(256, 256)
   .png({ quality: 90 })
   .toBuffer();
   ```

5. **Caching**
   ```javascript
   // Cache to disk
   const cacheKey = `${chart}_${z}_${x}_${y}.png`;
   fs.writeFileSync(path.join(TILE_CACHE_DIR, cacheKey), pngBuffer);
   ```

### Cache Management

**LRU Pruning:**
Every hour, the cache is checked. If over 5GB, oldest files are deleted:

```javascript
function pruneTileCache() {
    const files = fs.readdirSync(TILE_CACHE_DIR)
        .map(f => ({
            name: f,
            path: path.join(TILE_CACHE_DIR, f),
            atime: fs.statSync(path.join(TILE_CACHE_DIR, f)).atimeMs
        }))
        .sort((a, b) => a.atime - b.atime); // Oldest first

    let totalSize = files.reduce((sum, f) => sum + fs.statSync(f.path).size, 0);
    
    while (totalSize > TILE_CACHE_MAX_BYTES && files.length > 0) {
        const oldest = files.shift();
        fs.unlinkSync(oldest.path);
        totalSize -= fs.statSync(oldest.path).size;
    }
}
```

### Performance

- **Initial Tile Generation**: ~200-500ms (uncached)
- **Cached Tile Serving**: ~5-10ms
- **Memory Usage**: ~200-300 MB
- **Cache Hit Rate**: 95%+ typical

## Logging

W3C-format logs are written to `runtime/geotiff-server-YYYY-MM-DD.log`:

```
#Software: GeoTIFF Tile Server
#Version: 1.0
#Date: 2025-12-04T15:00:00.000Z
#Fields: date time c-ip cs-method cs-uri-stem cs-uri-query sc-status time-taken
2025-12-04 15:00:01 ::1 GET /tiles/chicago/8/65/95.png - 200 250
2025-12-04 15:00:02 ::1 GET /tiles/chicago/8/65/96.png - 200 12
2025-12-04 15:00:03 ::1 GET /charts - 200 5
```

## Running the Server

### Standalone
```bash
node geotiff-server.js
```

### With PM2
```bash
pm2 start geotiff-server.js --name "geotiff-server"
pm2 save
pm2 startup
```

### systemd Service
```ini
[Unit]
Description=GeoTIFF Tile Server
After=network.target

[Service]
Type=simple
User=aircraft-dashboard
WorkingDirectory=/opt/aircraft-dashboard
ExecStart=/usr/bin/node /opt/aircraft-dashboard/tile-proxy-server.js
Restart=always
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

## Troubleshooting

### Tiles Not Loading
```bash
# Check if server is running
curl http://localhost:3003/health

# Check chart availability
curl http://localhost:3003/charts

# Check logs
tail -f runtime/geotiff-server-*.log
```

### Poor Performance
```bash
# Increase cache size in config.js
maxSizeBytes: 10 * 1024 * 1024 * 1024  // 10 GB

# Check cache hit rate
curl http://localhost:3003/health | jq '.cache_hit_rate'
```

### Chart Not Found
```bash
# Verify GeoTIFF file exists
ls -lh "C:\Users\chris\Chicago SEC.tif"

# Check server logs for initialization errors
grep "ERROR" runtime/geotiff-debug-*.log
```

## Adding New Charts

1. **Download GeoTIFF** from FAA website
2. **Add to chartConfigs**:
   ```javascript
   'milwaukee': { 
       path: 'C:\\Users\\chris\\Milwaukee SEC.tif', 
       name: 'Milwaukee Sectional',
       bounds: null
   }
   ```
3. **Restart server**
4. **Test**: `curl http://localhost:3003/bounds/milwaukee`

## See Also

- [Heatmap Guide](Heatmap) - Using sectionals with heatmaps
- [Data Flow Architecture](Data-Flow-Architecture) - Complete system overview
- [Configuration Guide](https://github.com/christopherwhull/aircraft-dashboard/blob/feature/manage-minio-safety/CONFIGURATION.md) - Full server config
