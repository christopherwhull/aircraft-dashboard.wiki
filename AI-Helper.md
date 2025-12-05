# AI Helper (GitHub Copilot – GPT-5)

Use the AI to accelerate development while keeping changes safe and reviewable.

## How to Ask
- Be specific: goal, files, APIs, acceptance criteria.
- Prefer small patches; request a plan for multi-step work.
- Ask the AI to run tests and share results.

## Handy Commands (PowerShell)
```powershell
npm start
npm test
python tools/test_all.py
python tools/test_s3_structure.py --dates-only
python tools/test_s3_structure.py --gaps-only
```

### Aviation Charts & Tile Proxy

Start and pre-cache aviation chart tiles for offline or low-latency use:

```powershell
# Start the local tile proxy (listens on port 3003)
npm run proxy:tiles

# Pre-cache tiles (proxy must be running in a separate terminal)
npm run precache:tiles
```

If chart tiles show as blank or grey:
- Confirm the proxy is running and reachable at `http://localhost:3003`.
- Inspect `tile_cache/` for cached files and check their timestamps.
- Review `AVIATION_CHARTS_WIKI.md` for deeper debugging steps.

## Patterns
- Endpoint fixes: specify route, input/output, and a sample curl.
- Data checks: point to buckets, prefixes, and time windows.
- Releases: request version bump, CHANGELOG update, commit/tag/push.

See `docs/AI_HELPER.md` for the full guide.

## Dependencies
- @aws-sdk/client-s3: ^3.937.0
- acorn: ^8.15.0
- archiver: ^7.0.1
- aws-sdk: ^2.814.0
- axios: ^1.13.2
- body-parser: ^2.2.0
- express: ^4.17.1
- geotiff: ^2.1.4-beta.1
- morgan: ^1.10.0
- node-fetch: ^2.7.0
- proj4: ^2.20.2
- puppeteer: ^24.31.0
- sharp: ^0.34.5
- socket.io: ^4.0.1
- winston: ^3.13.1
- winston-daily-rotate-file: ^5.0.0
- winston: ^3.13.1
- winston-daily-rotate-file: ^5.0.0