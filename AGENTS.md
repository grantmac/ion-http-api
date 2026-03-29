# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **ion-http-api**, a serverless Node.js API that wraps the ChargePlace Scotland EV charging network API. It uses AWS Lambda + API Gateway via the Serverless Framework, with `serverless-offline` for local development.

### Tech stack

- **Runtime**: Node.js 18 (Lambda target is `nodejs14.x`, but Node 18 is needed for Serverless Framework v3 CLI compatibility)
- **Framework**: Serverless Framework v3 (`sls` CLI installed globally)
- **Package manager**: Yarn (lockfile: `yarn.lock`)
- **Local dev**: `serverless-offline` plugin emulates API Gateway + Lambda locally

### Running the dev server

```bash
sls offline
# or with auto-reload:
yarn dev   # uses nodemon + sls offline
```

Server starts at `http://localhost:3000`. Endpoints:
- `GET  /v1/token` — OAuth token from ChargePlace Scotland
- `POST /v1/startCharge` — Start a charging session
- `POST /v1/stopCharge` — Stop a charging session
- `POST /v1/status` — Check charge status
- `GET  /v1/locateCharger?lat=...&lng=...` — Geo-search chargers (Algolia)

### Important caveats

- **No linter or test framework configured.** There is no ESLint, Prettier, or test runner in the project. The `test/` directory contains standalone scripts, not automated tests.
- **External API credentials are hardcoded and expired.** The ChargePlace Scotland OAuth credentials and Algolia API keys in the source code are no longer valid. All endpoints will return errors from the external APIs, but the Lambda handlers themselves execute correctly.
- **Node version mismatch**: The `serverless.yml` declares `nodejs14.x` runtime (for AWS Lambda), but the Serverless Framework v3 CLI requires Node >= 16. Use Node 18 locally — the application code is compatible.
- **`serverless-offline` is listed under `dependencies`** (not `devDependencies`), along with being in `plugins` in `serverless.yml`.
- Configuration warnings about `cors` on `httpApi` events are expected and harmless.
