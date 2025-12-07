# AirSquawk Wiki

Welcome to the AirSquawk project wiki. This system provides real-time aircraft tracking with FAA aviation charts, 1nm grid-based heatmaps, and comprehensive flight data.

## System Overview

The AirSquawk consists of:
- **ADS-B Reception**: RTL-SDR dongle with PiAware/dump1090
- **Data Processing**: Python tracker with aircraft enrichment
- **Storage**: S3-compatible object storage (MinIO)
- **API Server**: Node.js Express server (port 3002)
- **Tile Proxy**: Aviation chart caching server (port 3004)
- **Web Interface**: Leaflet-based maps with real-time updates

## Quick Start Links
- [Live View](Live) — Real-time aircraft tracking
- [Heatmap](Heatmap) — 1nm grid density visualization
- [API Documentation](API) — Complete endpoint reference
- [Data Flow Architecture](Data-Flow-Architecture) — System architecture
- [Tile Server API](Tile-Server-API) — Aviation charts & base maps

## Key Features

### Aviation Charts Integration
- **FAA Charts via ArcGIS**: VFR Terminal, Sectional, IFR Area charts
- **Local Caching**: 5GB tile cache for improved performance
- **Multiple Providers**: OpenStreetMap, Carto, ArcGIS base maps

### Grid-Based Heatmaps
- **1 Nautical Mile Resolution**: Precise density aggregation
- **Real-time Updates**: Live position data aggregation
- **Performance Optimized**: Efficient spatial indexing

### Comprehensive Data
- **236K+ Aircraft Database**: Registration, manufacturer, operator data
- **Airline Integration**: Logo display with code mapping
- **Flight Tracking**: Historical paths and squawk monitoring
 
## All Pages
A full list of wiki pages for quick navigation:

- [Home](Home)
- [Live](Live)
- [Heatmap](Heatmap)
- [Flights](Flights)
- [Airlines](Airlines)
- [Positions](Positions)
- [Squawk](Squawk)
- [Reception](Reception)
- [Cache Status](Cache-Status)
- [HTML Pages](HTML_PAGES)
- [TABS Index](TABS)
- [AI Helper](AI-Helper)
- [S3 Diagnostics](S3-Diagnostics)
- [Release Process](Release-Process)

 
## All Pages
A full list of wiki pages for quick navigation:

- [Home](Home)
- [Live](Live)
- [Heatmap](Heatmap)
- [Flights](Flights)
- [Airlines](Airlines)
- [Positions](Positions)
- [Squawk](Squawk)
- [Reception](Reception)
- [Cache Status](Cache-Status)
- [HTML Pages](HTML_PAGES)
- [TABS Index](TABS)
- [AI Helper](AI-Helper)
- [S3 Diagnostics](S3-Diagnostics)
- [Release Process](Release-Process)

- Getting Started: see README.md (install, configure, run)
- Configuration: `CONFIGURATION.md` and `MINIO_SETUP.md`
- Linux production: `LINUX_SETUP.md` and `aircraft-dashboard.service`
- AI Helper: AI collaboration guide (see AI-Helper page)
- S3 Diagnostics: How to validate bucket structure, freshness, and gaps
- Release Process: Versioning, changelog, and tagging

## Key Components

### Core Files
- **Server**: `server.js`, `lib/api-routes.js`
- **Tile Proxy**: `tile-proxy-server.js`
- **Tracker**: `aircraft_tracker.py`
- **Config**: `config.js`

### Data Storage
- **Buckets**: `piaware-history/`, `active-flights/`, `airline-logos/`
- **Aircraft DB**: 236K+ records with enrichment data
- **Position History**: Time-partitioned JSON files

## Recent Updates

- **ArcGIS Integration**: FAA aviation charts via tile proxy
- **Grid Layout System**: 1nm resolution heatmap aggregation
- **Comprehensive API**: Complete endpoint documentation
- **Enhanced Caching**: 5GB tile cache with automatic pruning
- **Real-time Updates**: WebSocket live aircraft tracking
