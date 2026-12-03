# Meteor Blast

A deep-space noir arcade shooter built with Next.js, React, and a public leaderboard backed by Neon Postgres.

Live: https://meteor-blast.vercel.app

## Features

- HTML5 canvas space shooter (850x450), `requestAnimationFrame` game loop
- Keyboard controls (arrows, SPACE, P/ESC pause, Q quit, 1 special) plus touch joystick/fire
- Six sub-weapons, power-ups, emergency shield, special charge meter
- **Public scoreboard ("TOP PILOTS")**: every player's finished game is saved to a shared database; top 10 scores are shown to everyone; auto-refreshes every 3s (plus immediate refresh after your game)
- Players pick a nickname (max 20 chars); empty names default to `PILOT`

## Tech stack

- Next.js 14 (App Router), React 18, TypeScript
- `@neondatabase/serverless` (`neon()` HTTP driver) for Postgres queries
- Neon Postgres (Lakebase Postgres) database
- `@neon/config` (`neon.ts`) Neon integration; `@neon/env`
- Deployed on Vercel; shared production database

## Getting started

```bash
npm install
cp .env.example .env        # then paste your connection string into DATABASE_URL
npm run dev                 # http://localhost:3000
```

Create the schema once (Neon SQL editor, `psql`, or Neon CLI). Use a direct (non-pooled) connection for schema changes:

```bash
psql "$DATABASE_URL_UNPOOLED" -f sql/schema.sql
```

## Environment variables

| Variable | Where | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `.env` (local), Vercel env (production) | Neon Postgres connection string, `postgres://user:pass@host/db?sslmode=require`. Pooled (`-pooler`) recommended for the app. Server-only; never exposed to the browser. |
| `DATABASE_URL_UNPOOLED` | `.env` | Direct connection for schema migrations / `psql`. Not required by app code. |
| `NEON_BRANCH`, `NEON_BRANCH_ID`, `NEON_FUNCTION_HOST_SUFFIX` | `.env` | Neon CLI / integration metadata. Not required by app code. |

`.env`, `.env.local`, `.neon`, `.vercel` are gitignored. `.env.example` is the committed template.

## Database schema

`sql/schema.sql`:

```sql
CREATE TABLE IF NOT EXISTS scores (
  id SERIAL PRIMARY KEY,
  name VARCHAR(20) NOT NULL,
  score INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_score ON scores(score DESC);
```

## HTTP API

`app/api/scores/route.ts`, route `/api/scores`, no authentication, `export const dynamic = 'force-dynamic'` (never cached).

### `GET /api/scores`

Returns top 10:

```json
[{ "name": "PILOT", "score": 1234 }]
```

SQL: `SELECT name, score FROM scores ORDER BY score DESC LIMIT 10`. On any error returns `[]`.

### `POST /api/scores`

Body: `{ "name": "string", "score": number }`.

- `name` trimmed, max 20 chars (DB `VARCHAR(20)`)
- `score` coerced with `parseInt(score, 10)`
- `400 { "error": "Missing name or score" }` / `400 { "error": "Invalid name or score" }`
- `500 { "error": "Failed to save score" }`
- success: `200 { "success": true }`

SQL: `INSERT INTO scores (name, score) VALUES ($1, $2)` (parameterized via the `neon` template tag; safe from SQL injection).

## Scripts

```bash
npm run dev      # next dev
npm run build    # next build (also lints + typechecks)
npm run start    # next start
npm run lint     # next lint
npx tsc --noEmit # typecheck only
```

## Project structure

```
app/
  page.tsx               # entire game (client component) + TOP PILOTS UI
  layout.tsx             # root layout, fonts, metadata
  globals.css
  api/scores/route.ts    # public GET/POST leaderboard API
types/gameObjects.ts     # game + Score types
sql/schema.sql           # database schema
neon.ts                  # Neon project config (auth off, branch policy)
public/                  # static assets (MBlast.png)
.env.example             # env template
next.config.js
tsconfig.json
```

## Deployment

Push to `main` on GitHub; Vercel project `meteor-blast` auto-deploys. Production needs `DATABASE_URL` set in Vercel (server-side secret). Public production alias: https://meteor-blast.vercel.app. The scoreboard is public and shared across all players because everyone reads/writes the same production `scores` table.
