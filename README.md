# GeoPulse

GeoPulse is a source-aware geological visualization dashboard. Its operational event feed displays preliminary earthquakes retrieved by the server from the USGS magnitude 2.5+ daily GeoJSON feed. Plate boundaries and Earth-layer graphics are educational context, not live event records.

## What it does

- Retrieves earthquake observations through a server-side USGS data route.
- Preserves source identifiers, event URLs, retrieval/update timestamps, magnitude type, and review status.
- Rejects incomplete upstream features instead of filling missing values with invented data.
- Caches successful USGS responses and marks the last successful snapshot as stale if a later refresh fails.
- Keeps built-in educational and simulated events separate from the operational event feed.
- Offers optional Gemini-powered MantleMind chat; generated responses are interpretations, not official observations.

## Run locally

**Prerequisites:** Node.js and npm.

```bash
git clone https://github.com/nachikethjo-jpg/GEOpulse.git
cd GEOpulse
npm install
cp .env.example .env
npm run dev
```

Open http://localhost:3000. A Gemini API key is optional for the dashboard and required only for MantleMind chat. Keep credentials in local environment files or deployment secrets; never commit them.

## Development commands

```bash
npm run lint       # Type-check
npm test           # Test USGS normalization and validation
npm run build      # Build the Vite client and ESM Express server
npm start          # Serve the production build
```

## Data integrity and limitations

- Earthquake observations are preliminary and may be delayed or revised by USGS.
- A stale cached response must not be mistaken for a current feed.
- Gemini output is not an earthquake prediction, emergency alert, or official geological assessment.
- GeoPulse is not a replacement for alerts or instructions from emergency authorities.

## Contributing

Bug reports and pull requests are welcome. Include reproducible steps, expected and actual behavior, and test output where applicable. Changes to ingestion, normalization, caching, or event freshness should include tests.

## Project status

GeoPulse is a prototype for transparent geological data visualization. Useful contributions include improved test coverage, accessibility, source attribution, resilience to upstream data changes, and clear stale-data indicators.

## License

No license is currently specified. Unless a license is added, standard copyright applies and reuse permissions are not granted by default.
