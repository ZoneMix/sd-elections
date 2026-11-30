# Architecture and Data Pipeline (Agent Reference)

## Components

- `src/`: Next.js static export (`output: "export"` to `./out`), React 19, Tailwind CSS v4.
- `src/lib/`: Pure shared TypeScript modules used by both browser and Worker (`sdapi.ts`, `normalize.ts`, `party.ts`, `ballot.ts`, `format.ts`, `types.ts`).
- `worker/index.ts`: Cloudflare Worker serving `./out` via `ASSETS` and proxying/caching South Dakota `ResultsAjax.svc` endpoints under `/api/*` (`CACHE_VERSION` busts cache on schema change; `src/data/ballot-refs.json` allowlists contest IDs).
- `src/data/`: Committed ZIP-to-district (`sd-zips.json`), contest allowlist (`ballot-refs.json`), and county GeoJSON (`sd-counties.geo.json`).

## Rebuilding Election or Map Data

```bash
npm run geo                           # Rebuild county GeoJSON and assert 66/66 county name join
node scripts/check-ballot-data.mjs    # Cross-check ZIP table and ballot contest references
```
