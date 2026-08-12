# Delivery Manifest — PieceBoard Ultimate V4

## Main applications

- `apps/web` — browser UI, player, Creator Studio, Smart Studio, replay/ghost, voice and PWA assets.
- `apps/server` — Node.js API, SQLite persistence, WebSocket realtime, auth, moderation, competitions, classrooms, campaigns, billing and optional AI provider bridge.

## Core packages

- `packages/shared` — serializable game/domain types and command schema.
- `packages/puzzle-generator` — deterministic Bézier generator, mixed/variable cuts and silhouette masks.
- `packages/puzzle-engine` — logical state, renderer, input, workers, snapping, trays, hints and persistence.

## Catalog

- `apps/web/public/puzzles` — 1,080 procedural SVG puzzle assets.
- `apps/web/src/catalog.ts` — web catalog.
- `apps/server/builtin-puzzles.mjs` — server catalog seed.

## V4-specific source

- `apps/web/src/replay.ts`
- `apps/web/src/voice.ts`
- `apps/web/src/smart-studio.ts`
- V4 tables/migrations in `apps/server/db.mjs`
- V4 APIs in `apps/server/server.mjs`
- V4 realtime roles/signaling in `apps/server/websocket.mjs`

## Documentation

- `README.md`
- `docs/ULTIMATE_V4.md`
- `docs/QA_RESULTS_V4.md`
- `docs/PUZZLE_ENGINE.md`
- `docs/MULTIPLAYER.md`
- `docs/API.md`
- `docs/SECURITY.md`
- `docs/DEPLOYMENT.md`
- `docs/PUZZLE_LIBRARY.md`

Runtime databases, uploaded user content, secrets, build output and `node_modules` are intentionally excluded from the source delivery archive.
