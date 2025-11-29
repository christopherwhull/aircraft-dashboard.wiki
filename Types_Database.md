# Types Database

The repository includes a curated aircraft types database (`aircraft_types.json`) mapping ICAO type codes to manufacturer, model, and body type. Use this database to enrich flight and aircraft data shown in the UI and included in API responses.

## What is included
- manufacturer: e.g., Boeing, Airbus
- model: Full model string (e.g. "Boeing 737-800")
- bodyType: e.g., Narrow Body, Wide Body, Regional Jet, Turboprop

## How the server uses the types DB
- Live aircraft (`/api/live`) are enriched with `manufacturer`, `bodyType`, and `aircraft_model` from the types DB.
- Flight records saved to S3 and returned by `/api/flights` include `manufacturer`, `bodyType`, and `aircraft_model` fields.
- Airline stats are computed using the types DB to determine `topManufacturer` and `topType`.

## Build & Upload
You can locally re-build the types DB (curated mapping) using the included build script.

```bash
# Build output: writes aircraft_types.json and optionally uploads to S3 if configured
node build_aircraft_types_db.js
# optional upload script
node upload-types.js
```

## Example Usage
```javascript
const aircraftTypesDB = require('../lib/aircraft-types-db');
const info = aircraftTypesDB.lookup('B738');
console.log(info); // { manufacturer: 'Boeing', model: 'Boeing 737-800', bodyType: 'Narrow Body' }
```
