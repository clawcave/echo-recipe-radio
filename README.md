# Echo Recipe Radio

A playful recipe organizer presented like a retro radio: users add recipes as “tracks” with ingredients, steps, tags, and a prep/cook timer, then queue them into a cooking “playlist” that advances step-by-step. The app includes a built-in ingredient scaler, a smart checklist that highlights the current step, and a minimalist “Now Cooking” view for hands-free mode (big buttons + optional sound cues). Everything is client-side with localStorage, and the UI splits cleanly into components like Library, Recipe Editor, Playlist Queue, Now Cooking, and Settings.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
