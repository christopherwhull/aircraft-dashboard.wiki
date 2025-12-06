# Screenshots & Visual Guide

Visual tour of the AirSquawk with screenshots of all major features and tabs.

## Taking Screenshots

To contribute screenshots to this wiki:

### 1. Capture the Screenshot
```bash
# Windows: Win + Shift + S (Snipping Tool)
# Mac: Cmd + Shift + 4
# Linux: gnome-screenshot -a
```

### 2. Save to Screenshots Directory
```bash
# Create screenshots directory if it doesn't exist
mkdir -p aircraft-dashboard.wiki/screenshots
```

### 3. Upload to Wiki
```bash
# Add to git
git add aircraft-dashboard.wiki/screenshots/your-screenshot.png
git commit -m "docs: add screenshot for [feature name]"
git push
```

### 4. Reference in Wiki
```markdown
![Screenshot Description](screenshots/your-screenshot.png)
```

## Dashboard Overview

### Main Dashboard (index.html)

The main dashboard provides live aircraft tracking with real-time updates via WebSocket.

**Key Features:**
- AirSquawk header with logo
- Live aircraft list with details
- Active flight count
- Server status indicators
- Real-time WebSocket updates

**Screenshot placeholder:**
```
![Main Dashboard](screenshots/main-dashboard.png)
```

**To capture:** Navigate to `http://localhost:3002/` with several active flights.

---

## Tab-by-Tab Visual Guide

### 1. Live View Tab

**Features:**
- Real-time aircraft positions on Leaflet map
- Aircraft markers with rotation based on heading
- Interactive popups with flight details
- Live position updates every second

**Screenshot placeholder:**
```
![Live View Tab](screenshots/live-view-tab.png)
```

**Elements to capture:**
- Multiple aircraft markers on map
- At least one popup open showing aircraft details
- Map controls (zoom, layers)

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Live" tab
3. Wait for aircraft to appear
4. Click on an aircraft marker to show popup
5. Capture full browser window

---

### 2. Heatmap Tab

**Features:**
- Historical position density heatmap
- FAA sectional chart overlay
- Time range selector (6h, 12h, 24h, 48h, 7d, 30d)
- Manufacturer filter (Boeing, Airbus, etc.)
- Altitude filter
- Speed filter
- Toggle controls for enrichment

**Screenshot placeholder:**
```
![Heatmap Tab](screenshots/heatmap-tab.png)
```

**Elements to capture:**
- Heatmap overlay showing traffic patterns
- Sectional chart background (if enabled)
- Control panel with filters visible
- Legend showing color gradient

**To capture:**
1. Open `http://localhost:3002/heatmap-leaflet.html`
2. Select 24-hour time range
3. Enable sectional chart overlay
4. Wait for heatmap to load
5. Adjust view to show interesting traffic patterns
6. Capture full browser window

**Additional screenshots:**

**Heatmap Controls:**
```
![Heatmap Controls](screenshots/heatmap-controls.png)
```
Close-up of the control panel showing all filter options.

**Sectional Chart Overlay:**
```
![Sectional Chart](screenshots/sectional-chart.png)
```
Sectional chart without heatmap to show chart clarity.

**LaPorte Indiana Aviation Charts:**
Demonstration of FAA aviation chart layers over LaPorte, Indiana (41.6114°N, 86.7228°W).

**VFR Terminal Chart:**
```
![LaPorte VFR Terminal](screenshots/laporte-faa-vfr-terminal.png)
```
VFR Terminal area chart showing airport layouts and airspace boundaries.

**VFR Sectional Chart:**
```
![LaPorte VFR Sectional](screenshots/laporte-faa-vfr-sectional.png)
```
VFR Sectional chart showing broader navigation aids and landmarks.

**IFR Area Low Chart:**
```
![LaPorte IFR Area Low](screenshots/laporte-faa-ifr-area-low.png)
```
IFR Area chart for low altitude operations with airways and fixes.

**IFR Enroute High Chart:**
```
![LaPorte IFR Enroute High](screenshots/laporte-faa-ifr-enroute-high.png)
```
IFR Enroute chart for high altitude operations with jet routes.

**ARTCC Boundaries:**
```
![LaPorte ARTCC Boundaries](screenshots/laporte-artcc-boundaries.png)
```
Air Route Traffic Control Center boundaries showing regional airspace divisions.

**Cherry Point Weather Radar:**
```
![LaPorte Cherry Point Weather](screenshots/laporte-cherry-point-weather.png)
```
Weather radar overlay at Cherry Point, North Carolina showing precipitation patterns.

---

### 3. Flights Tab

**Features:**
- Complete list of all tracked flights
- Columns: ICAO Hex, Callsign, First Seen, Last Seen, Duration
- Aircraft enrichment data (registration, type, airline)
- Sortable columns
- Search/filter capability

**Screenshot placeholder:**
```
![Flights Tab](screenshots/flights-tab.png)
```

**Elements to capture:**
- Multiple flights in the list
- Various airlines visible
- Duration times
- Aircraft types and registrations

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Flights" tab
3. Wait for several flights to be tracked
4. Scroll to show variety of flights
5. Capture full browser window

---

### 4. Positions Tab

**Features:**
- Raw position data table
- Columns: Timestamp, ICAO Hex, Callsign, Lat/Lon, Altitude, Speed
- Real-time updates
- Scrollable history

**Screenshot placeholder:**
```
![Positions Tab](screenshots/positions-tab.png)
```

**Elements to capture:**
- Multiple position records
- Variety of altitudes and speeds
- Timestamps showing recent activity

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Positions" tab
3. Wait for position data to accumulate
4. Capture full browser window

---

### 5. Airlines Tab

**Features:**
- Airline statistics chart
- Top airlines by flight count
- Logo display for recognized airlines
- Bar chart visualization
- Airline codes and names

**Screenshot placeholder:**
```
![Airlines Tab](screenshots/airlines-tab.png)
```

**Elements to capture:**
- Bar chart with multiple airlines
- Airline logos visible
- Flight counts displayed

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Airlines" tab
3. Wait for airline data to aggregate
4. Capture full browser window showing chart

---

### 6. Types Database Tab

**Features:**
- Aircraft type lookup interface
- Search by ICAO hex or type code
- Detailed aircraft information display
- Manufacturer, model, and type data

**Screenshot placeholder:**
```
![Types Database Tab](screenshots/types-database-tab.png)
```

**Elements to capture:**
- Search interface
- Example aircraft type details
- Database information

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Types Database" tab
3. Search for an aircraft (e.g., "B738")
4. Capture results
5. Capture full browser window

---

### 7. Squawk Tab

**Features:**
- Squawk code transitions tracker
- Emergency codes highlighted (7500, 7600, 7700)
- Timestamp and aircraft details for each transition
- Historical squawk change log

**Screenshot placeholder:**
```
![Squawk Tab](screenshots/squawk-tab.png)
```

**Elements to capture:**
- List of squawk transitions
- Any emergency codes if available
- Aircraft callsigns and timestamps

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Squawk" tab
3. Wait for squawk transitions to be recorded
4. Capture full browser window

---

### 8. Reception Tab

**Features:**
- Receiver coverage map
- Maximum reception range visualization
- KML import capability
- Reception statistics

**Screenshot placeholder:**
```
![Reception Tab](screenshots/reception-tab.png)
```

**Elements to capture:**
- Coverage overlay on map
- Range circles or polygons
- Receiver location marker

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Reception" tab
3. Wait for reception data to load
4. Zoom to show coverage area
5. Capture full browser window

---

### 9. Cache Status Tab

**Features:**
- S3 cache statistics
- Position count in cache
- Memory usage
- Cache hit/miss rates
- Last update timestamps

**Screenshot placeholder:**
```
![Cache Status Tab](screenshots/cache-status-tab.png)
```

**Elements to capture:**
- All cache statistics
- S3 operation counts
- Memory metrics

**To capture:**
1. Open `http://localhost:3002/`
2. Click "Cache Status" tab
3. Wait for statistics to load
4. Capture full browser window

---

### 10. S3 Diagnostics Tab

**Features:**
- S3 bucket health checks
- Connectivity status
- Bucket list with sizes
- Error diagnostics
- Recent S3 operations

**Screenshot placeholder:**
```
![S3 Diagnostics Tab](screenshots/s3-diagnostics-tab.png)
```

**Elements to capture:**
- Bucket list with statuses
- Connection health indicators
- Any error messages (if applicable)

**To capture:**
1. Open `http://localhost:3002/`
2. Click "S3 Diagnostics" tab
3. Wait for diagnostics to complete
4. Capture full browser window

---

## Mobile Responsive Views

### Mobile Live View
```
![Mobile Live View](screenshots/mobile-live-view.png)
```

### Mobile Heatmap
```
![Mobile Heatmap](screenshots/mobile-heatmap.png)
```

**To capture:** Resize browser to mobile dimensions (375×667) or use browser DevTools device emulation.

---

## Special Features

### WebSocket Live Updates

**Animation showing:**
- New aircraft appearing on map
- Position updates in real-time
- Flight list automatically updating

**Capture method:** Use screen recording tool, then extract key frames.

### Heatmap Loading

**Animation showing:**
- Time range selector change
- Heatmap data loading
- Heatmap rendering on map

### Filter Interactions

**Screenshot showing:**
- Manufacturer dropdown open
- Selected filters active
- Resulting filtered heatmap

```
![Heatmap Filters Active](screenshots/heatmap-filters-active.png)
```

---

## Admin/Developer Views

### Server Logs
```bash
# Capture log output
tail -f runtime/server-*.log
```

```
![Server Logs](screenshots/server-logs.png)
```

### MinIO Console
```
![MinIO Console](screenshots/minio-console.png)
```

Navigate to `http://localhost:9001` to capture MinIO web interface.

### Bucket Browser
```
![S3 Bucket Browser](screenshots/s3-bucket-browser.png)
```

Show structure of `piaware-history` bucket with position files.

---

## Screenshot Guidelines

### Quality Standards
- **Resolution:** 1920×1080 minimum
- **Format:** PNG for UI screenshots, JPEG for photos
- **File Size:** Optimize to <500 KB using tools like TinyPNG
- **Naming:** Use descriptive kebab-case names (e.g., `heatmap-with-filters.png`)

### What to Include
✅ **Good:**
- Active data visible (aircraft, flights, positions)
- Clear UI elements and labels
- Representative data (variety of aircraft, airlines)
- Interesting patterns (traffic flows, hotspots)

❌ **Avoid:**
- Empty/loading states
- Personal information (if applicable)
- Test/dummy data that looks unrealistic
- Cluttered or confusing compositions

### Annotation
Use annotation tools to add:
- **Arrows** pointing to important features
- **Numbers** for step-by-step guides
- **Highlights** for key information
- **Labels** for UI elements

**Tools:**
- Windows: Paint 3D, Snip & Sketch
- Mac: Preview, Skitch
- Linux: GIMP, Ksnip
- Online: Photopea, Figma

---

## Screenshot Upload Workflow

### 1. Prepare Screenshot
```bash
# Resize to 1920px width (maintain aspect ratio)
convert original.png -resize 1920x original-resized.png

# Optimize
pngquant original-resized.png --output optimized.png
```

### 2. Add to Wiki Repository
```bash
cd aircraft-dashboard.wiki
git pull
mkdir -p screenshots
cp /path/to/optimized.png screenshots/feature-name.png
git add screenshots/feature-name.png
git commit -m "docs: add screenshot for [feature name]"
git push
```

### 3. Update Wiki Page
```markdown
## Feature Name

Description of the feature...

![Feature Name](screenshots/feature-name.png)

*Caption describing what the screenshot shows.*
```

### 4. Verify
Navigate to wiki page and confirm image displays correctly.

---

## Requested Screenshots Checklist

- [ ] Main dashboard with AirSquawk logo
- [ ] Live view tab with multiple aircraft
- [ ] Heatmap tab with 24-hour data
- [ ] Heatmap with sectional chart overlay
- [ ] Heatmap control panel close-up
- [ ] Flights tab with enriched data
- [ ] Positions tab with real-time data
- [ ] Airlines tab with chart
- [ ] Types database tab with search results
- [ ] Squawk tab with transitions
- [ ] Reception tab with coverage map
- [ ] Cache status tab with statistics
- [ ] S3 diagnostics tab with bucket health
- [ ] Mobile responsive views
- [ ] MinIO console
- [ ] Server logs

---

## Video Captures

For dynamic features, consider video captures:

### Tools
- **Windows:** Xbox Game Bar (Win + G)
- **Mac:** QuickTime Player
- **Linux:** SimpleScreenRecorder, Kazam
- **Cross-platform:** OBS Studio

### Recommendations
- **Duration:** 15-30 seconds per feature
- **Format:** MP4 (H.264)
- **Resolution:** 1920×1080
- **Frame Rate:** 30 fps
- **File Size:** Optimize to <10 MB

### Upload
Upload videos to:
- GitHub Releases
- YouTube (unlisted)
- Link in wiki with thumbnail

---

## See Also

- [TABS.md](TABS) - Detailed tab descriptions
- [Heatmap Guide](Heatmap) - Heatmap feature details
- [Live View](Live) - Live tracking features
- [API Documentation](API) - API powering the UI
