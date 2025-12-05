# Aircraft Tracker

The **Aircraft Tracker** (`aircraft_tracker.py`) is a Python service that monitors aircraft positions from PiAware, enriches the data, and uploads it to S3 storage for long-term analysis.

## Overview

The tracker is the bridge between your PiAware receiver and the AirSquawk dashboard. It continuously polls PiAware's JSON feed, processes aircraft data, and stores it in MinIO/S3 for historical analysis.

## Key Features

- **Real-time Monitoring**: Polls PiAware JSON feed every second
- **Data Enrichment**: Adds registration, airline, and aircraft type information
- **S3 Upload**: Stores position data in S3 buckets organized by date/hour
- **Flight Tracking**: Maintains active flight records with first/last seen times
- **CSV Logging**: Creates local CSV logs for backup
- **3D Visualization**: Optional matplotlib-based 3D position plotting
- **Cross-platform**: Works on Linux, Windows, and macOS

## Architecture

```
┌─────────────┐
│   PiAware   │ ← SDR (1090MHz ADS-B signals)
│  dump1090   │
└──────┬──────┘
       │ HTTP (JSON)
       │ http://piaware:8080/data/aircraft.json
       ↓
┌─────────────────────┐
│ Aircraft Tracker    │
│ (aircraft_tracker.py)│
├─────────────────────┤
│ • Poll PiAware      │
│ • Enrich data       │
│ • Track flights     │
│ • Upload to S3      │
└──────┬──────────────┘
       │ S3 API
       │ (MinIO/AWS S3)
       ↓
┌─────────────────────┐
│  S3 Buckets         │
│  • piaware-history/ │
│  • active-flights/  │
└─────────────────────┘
```

## Configuration

The tracker reads configuration from `config.js` via the `config_reader.py` module:

```bash
# Command line (overrides config.js)
python aircraft_tracker.py --piaware-url http://piaware.local:8080 \
    --s3-bucket piaware-history \
    --upload-interval 300
```

### Key Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--piaware-url` | `http://192.168.1.104:8080` | PiAware JSON feed URL |
| `--s3-bucket` | `piaware-history` | S3 bucket for position data |
| `--upload-interval` | 300 seconds | How often to upload to S3 |
| `--poll-interval` | 1 second | PiAware polling frequency |
| `--csv-output` | `aircraft_log.csv` | Local CSV backup file |
| `--enable-3d` | false | Enable 3D matplotlib visualization |

## Data Flow

### 1. Position Acquisition
```python
# Polls PiAware every second
response = requests.get(f"{piaware_url}/data/aircraft.json", timeout=5)
data = response.json()
```

### 2. Data Enrichment
For each aircraft:
- **Registration**: Lookup from ICAO hex (e.g., `a0a644` → `N12345`)
- **Airline**: Extract from callsign (e.g., `UAL123` → United Airlines)
- **Aircraft Type**: Lookup from OpenSky database (e.g., `B738` → Boeing 737-800)

### 3. Flight Tracking
```python
aircraft_tracking[hex] = {
    'hex': hex,
    'callsign': callsign,
    'first_seen': timestamp,
    'last_seen': timestamp,
    'positions': [...],
    'registration': registration,
    'airline': airline,
    'type': aircraft_type
}
```

### 4. S3 Upload
Every 5 minutes (configurable), positions are uploaded to S3:
```
s3://piaware-history/positions/YYYY/MM/DD/HH/positions_HHMMSS.json
```

Example S3 path:
```
positions/2025/12/04/15/positions_150000.json
positions/2025/12/04/15/positions_150500.json
positions/2025/12/04/15/positions_151000.json
```

## Data Format

### Position Record
```json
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
```

### Flight Record
Uploaded to `active-flights/` bucket:
```json
{
  "hex": "a0a644",
  "callsign": "UAL123",
  "first_seen": 1733328000000,
  "last_seen": 1733330000000,
  "duration_seconds": 2000,
  "position_count": 400,
  "max_altitude": 38000,
  "registration": "N12345",
  "airline": "United Airlines"
}
```

## Running the Tracker

### As a systemd Service (Linux)
```bash
# Install service
sudo cp aircraft-tracker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable aircraft-tracker
sudo systemctl start aircraft-tracker

# Check status
sudo systemctl status aircraft-tracker
journalctl -u aircraft-tracker -f
```

### Manual Execution
```bash
# Basic usage
python aircraft_tracker.py

# With custom parameters
python aircraft_tracker.py \
    --piaware-url http://piaware.local:8080 \
    --s3-bucket piaware-history \
    --upload-interval 300 \
    --csv-output /var/log/aircraft.csv
```

### Docker
```bash
docker run -d \
    --name aircraft-tracker \
    --restart unless-stopped \
    -e PIAWARE_URL=http://piaware.local:8080 \
    -e S3_BUCKET=piaware-history \
    -v /var/log/aircraft:/logs \
    airsquawk/tracker:latest
```

## Monitoring

### CSV Output
Local CSV file for backup/debugging:
```csv
hex,callsign,lat,lon,alt,gs,timestamp,rssi,registration,airline
a0a644,UAL123,41.8781,-87.6298,35000,450,1733328000000,-12.5,N12345,United Airlines
```

### 3D Visualization (Optional)
When enabled with `--enable-3d`, generates 3D scatter plots:
```python
python aircraft_tracker.py --enable-3d --output-3d aircraft_3d.png
```

### Log Output
```
[2025-12-04 15:00:00] INFO: Tracker started
[2025-12-04 15:00:01] INFO: Polling PiAware: http://192.168.1.104:8080
[2025-12-04 15:00:01] INFO: Found 12 aircraft
[2025-12-04 15:00:01] INFO: New aircraft: a0a644 (UAL123)
[2025-12-04 15:05:00] INFO: Uploading 60 positions to S3
[2025-12-04 15:05:01] INFO: S3 upload successful: positions/2025/12/04/15/positions_150500.json
```

## Performance

- **Memory**: ~50-100 MB typical
- **CPU**: <5% on modern hardware
- **Network**: ~1-5 KB/s from PiAware, ~10-50 KB/s to S3 (bursts)
- **Storage**: ~100-500 MB/day depending on traffic

## Troubleshooting

### No Data from PiAware
```bash
# Test PiAware connection
curl http://piaware.local:8080/data/aircraft.json

# Check tracker logs
journalctl -u aircraft-tracker -n 100
```

### S3 Upload Failures
```bash
# Test S3 connection
aws --endpoint-url http://minio.local:9000 s3 ls s3://piaware-history/

# Check credentials in config.js
```

### High Memory Usage
```bash
# Reduce upload interval to flush more frequently
python aircraft_tracker.py --upload-interval 60
```

## Advanced Features

### Custom Enrichment
Edit `registration_lookup.py` and `airline_lookup.py` to add custom data sources.

### Multiple Receivers
Run multiple tracker instances with different buckets:
```bash
# Receiver 1
python aircraft_tracker.py --s3-bucket piaware-receiver1

# Receiver 2
python aircraft_tracker.py --s3-bucket piaware-receiver2 \
    --piaware-url http://piaware2.local:8080
```

### Data Retention
S3 lifecycle policies can archive old data:
```bash
# Archive data older than 30 days to Glacier
aws s3api put-bucket-lifecycle-configuration \
    --bucket piaware-history \
    --lifecycle-configuration file://lifecycle.json
```

## See Also

- [Data Flow Architecture](Data-Flow-Architecture) - Complete system diagram
- [S3 Storage Strategy](S3-Storage-Strategy) - Why S3 and bucket organization
- [API Documentation](API) - Server endpoints that consume tracker data
- [Configuration Guide](https://github.com/christopherwhull/aircraft-dashboard/blob/feature/manage-minio-safety/CONFIGURATION.md) - Full config.js reference
