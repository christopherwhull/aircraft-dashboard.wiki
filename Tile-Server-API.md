# Tile Server API

The **GeoTIFF Tile Server** (`geotiff-server.js`) serves FAA aviation sectional charts as XYZ map tiles for use in Leaflet and other mapping libraries.

## Overview

The tile server runs on port **3003** (configurable) and provides on-the-fly tile generation from high-resolution GeoTIFF sectional charts. It includes caching, reprojection, and W3C logging.

## Architecture

```
┌──────────────────┐
│  FAA GeoTIFF     │
│  Sectional Charts│
│  • Chicago SEC   │
│  • Detroit SEC   │
│  • Green Bay SEC │
└────────┬─────────┘
         │ File System
         ↓
┌──────────────────────┐
│  GeoTIFF Tile Server │
│  (Port 3003)         │
├──────────────────────┤
│ • Tile generation    │
│ • Reprojection       │
│ • Caching (5GB)      │
│ • Sharp processing   │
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
http://localhost:3003
```

## Endpoints

### 1. Get Tile
**GET** `/tiles/:chart/:z/:x/:y.png`

Returns a 256×256 PNG tile for the specified chart and coordinates.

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
User=airsquawk
WorkingDirectory=/opt/airsquawk
ExecStart=/usr/bin/node /opt/airsquawk/geotiff-server.js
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
