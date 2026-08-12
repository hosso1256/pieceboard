
## V4.2 real-photo loading hotfix

If an older PieceBoard process is already using ports 3001/3002, the old dev setup could leave the new web app talking to a stale backend and built-in puzzles could fail to open. V4.2 fixes this with a coordinated dynamic-port launcher plus engine/UI fallbacks.

Run `pnpm dev` and open the exact Web URL it prints. See `docs/HOTFIX_V4_2.md`.

# PieceBoard Ultimate V4.1 — Real Photos Edition

PieceBoard is a full-stack browser jigsaw platform built around a dedicated TypeScript/PixiJS puzzle engine. V4.1 keeps the V4 game ecosystem and replaces the built-in procedural artwork catalog with a real-photography pipeline backed by Wikimedia Commons, deterministic puzzle-to-photo mapping, local server caching and per-photo attribution.

## What is included

### Puzzle engine

- Real deterministic interlocking Bézier pieces — not square image tiles.
- Piece-to-piece snapping anywhere in world space.
- Connected cluster dragging, rotation and iterative cluster merging.
- 24 → 5,000-piece configurations on capable hardware.
- Worker pool for large procedural generation jobs.
- Progressive renderer initialization, viewport culling and zoom-based LOD/effect shedding.
- Mouse, Pointer Events, touch drag, two-finger pinch/pan and quarter-turn rotation.
- IndexedDB autosave plus versioned serializable state suitable for cloud sync.
- Trays, smart color sorting, edge/corner/interior/loose/connected/unmoved filters.
- Four-level hint system, minimap, fit loose/selected/all, preview and camera controls.
- Replay recorder and personal/global ghost racing.
- Double-sided pieces and piece flipping.
- Borderless cuts, mixed cut personalities and variable piece sizes.
- Board silhouettes: rectangle, circle, heart, hex, diamond, star, crescent and cloud.

### Game ecosystem

- Classic, Zen, Speedrun, Rotation Challenge, Mystery, No Hints, Hardcore, Escape, Double-sided, Borderless and Community Mega modes.
- Daily challenge with deterministic shared seed and rules.
- Daily calendar, streaks and one limited streak-freeze flow.
- Seasons, seasonal XP tiers, daily quests, unlockable/equippable titles.
- Year in Puzzles recap and personalized recommendations.
- Weekly global Mega Puzzle with persistent contribution totals.
- Individual and mutual-friend leaderboard views.

### Multiplayer and competition

- Realtime WebSocket co-op rooms with presence, chat, reactions, pings and piece leases.
- Solo → multiplayer conversion from the current puzzle snapshot.
- Spectator role and spectator-safe permissions.
- Optional WebRTC voice room with mute and real signaling over PieceBoard WebSockets.
- Persistent friend Parties with reusable invite codes and active room linking.
- Race / team tournament events.
- 8 / 16 / 32-player seeded brackets, registration, match progression and spectator links.
- Server-recorded competitive sessions and verified leaderboard eligibility.

### Creator Studio Pro

- Files, drag/drop, clipboard paste, phone camera and safe remote-image import.
- Crop/reposition/zoom editor.
- Real jigsaw cut preview drawn from the same generator used by the game.
- Creator rule templates plus a save/load custom template on the current device.
- 4K creator output for standard users and up to ~8K-class source processing for an active Premium account, subject to configured server upload/pixel limits.
- Piece style, board silhouette, mixed cuts, borderless, double-sided and variable-size defaults persist with published puzzles.
- Allowed piece counts, rotation/mystery controls, public/unlisted/private, password and mutual-friend access.
- Completion message / secret code / action link / next-puzzle actions.
- Image credits, source URL, tags, creator analytics, embeds and share links.

### Smart Puzzle Studio

- Local browser image analysis: detail density, visual entropy, color variation, palette, tags, warnings and recommended piece count.
- Deterministic local procedural prompt-art generator that works with no external service.
- Optional real AI image generation when the deployment owner configures `OPENAI_API_KEY`.
- AI generation is opt-in per click; the local photo analyzer remains browser-side.
- Generated/analyzed art can be played locally or opened directly in Creator Studio.

### Full-stack platform

- Node.js 22 server with SQLite persistence for V1/V4 deployment.
- Accounts, secure sessions, CSRF protection, password reset/magic-link email when SMTP is configured.
- Cloud progress, favorites, likes, comments, collections, following, mutual-friend access, blocking, notifications and reporting.
- Admin dashboard, moderation, audit log and daily-challenge scheduling.
- Education classrooms, assignments, questions, clues and completion codes.
- Business campaigns, completion actions, analytics and secure iframe embeds.
- Optional Stripe Checkout / Billing Portal integration.
- Optional local or S3-compatible creator asset storage.
- English + Arabic/RTL, PWA, sitemap, robots and server-renderable metadata endpoints.
- Docker / Compose / Nginx deployment assets and backup tooling.

## Built-in real-photo puzzle library

The catalog contains **1,080 real-photo puzzle slots across 36 categories** (30 per category), including Egypt, Japan, Italy, Cats, Dogs, Supercars, Castles, Underwater, Night Cities, Macro, Mountains, Desert, Tropical, Aurora, Gardens and Birds.

Built-in puzzle image URLs now use `/api/real-photo/<puzzle-id>`. On first use the server searches Wikimedia Commons for a category-relevant image, filters to public-domain / CC0 / CC BY material, deterministically pins a specific file to that puzzle ID, and caches 800 / 1600 / 2800px variants on disk. The puzzle detail page loads the actual photographer/creator, license and Commons source link. Existing local SVG artwork remains only as an outage/offline fallback.

This deliberately does **not** scrape or copy Jigsaw Explorer's image library. For a public commercial deployment, review the attribution and any non-copyright restrictions for the specific files you choose to keep.

Useful optional warm-up commands:

```bash
pnpm photos:prewarm          # first 30 card-size real photos
pnpm photos:prewarm:all      # all 1080 and all cached sizes; network/storage heavy
```

See `docs/REAL_PHOTOS.md` for the implementation and licensing workflow.

## Run locally

Requirements:

- Node.js 22.5+
- pnpm 9+

```bash
corepack enable
pnpm install
pnpm dev
```

Web app:

```text
http://localhost:3001
```

API health:

```text
http://localhost:3002/api/health
```

Engine Lab:

```text
http://localhost:3001/engine-lab.html
```

## QA commands

```bash
pnpm typecheck
pnpm test
pnpm build
pnpm qa:catalog
pnpm qa:smoke
pnpm qa:load
```

The delivery audit in `docs/QA_RESULTS_V4.md` records what was actually verified in the build environment. The final Vite/Vitest browser bundle should be run after a **fresh OS-local `pnpm install`**; never copy `node_modules` between Windows/Linux/macOS because Rollup/native optional packages are platform-specific.

## Optional production services

Copy `.env.example` to `.env` and configure only what you use. The app does not fake unavailable providers.

- SMTP for magic links and password reset email.
- Stripe for paid subscriptions.
- S3-compatible object storage for creator uploads.
- OpenAI API key for optional real image generation in Smart Studio.
- TURN or an SFU is strongly recommended for reliable production voice across strict NAT/firewall networks and for larger voice groups.

## Key docs

- `docs/ULTIMATE_V4.md`
- `docs/QA_RESULTS_V4.md`
- `docs/PUZZLE_ENGINE.md`
- `docs/MULTIPLAYER.md`
- `docs/API.md`
- `docs/SECURITY.md`
- `docs/DEPLOYMENT.md`
- `docs/PUZZLE_LIBRARY.md`

## Status

V4 is a real source implementation, not a claim of a fully operated production service. Production launch still requires your own domain/TLS, provider credentials, licensed editorial content where desired, backups/monitoring, and browser + physical-device acceptance testing on the deployment hardware.
