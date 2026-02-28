# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Rádio Tribo FM is a Next.js 14 full-stack web application (TypeScript + Tailwind CSS) for a Brazilian FM radio station. It uses MongoDB (Mongoose) as its database for all features: chat, songs ranking, news, banners, promotions, team, and admin auth (JWT).

### Services

| Service | Command | Port | Notes |
|---|---|---|---|
| Next.js dev server | `npm run dev` | 3000 | Frontend + API routes |
| MongoDB | `mongod --fork --logpath /tmp/mongod.log --dbpath /data/db` | 27017 | Must be running before the dev server |

### Startup sequence

1. Start MongoDB: `mongod --fork --logpath /tmp/mongod.log --dbpath /data/db`
2. Start dev server: `npm run dev` (runs on port 3000)
3. Optionally seed sample songs: `npm run seed`

### Environment variables

Copy `.env.example` to `.env.local`. Key variables:
- `MONGODB_URI` — defaults to `mongodb://localhost:27017/radio-tribo-fm`
- `JWT_SECRET` — any string for JWT signing
- `ADMIN_PASSWORD` — admin login password (default: `admin123`)

### Admin panel

Access at `/admin`. Default credentials: `admin` / `admin123`.

### Linting

`npm run lint` — runs `next lint`. The codebase has pre-existing ESLint errors (missing `@typescript-eslint` plugin, undefined icon imports in admin page, unescaped entities). These are not caused by agent changes.

### Testing

No automated test framework is configured. There are no test files or testing dependencies. Validation is done via manual testing (browser + API calls).

### Non-obvious caveats

- MongoDB must be installed and running before `npm run dev` — there is no Docker setup.
- The `mongod` process needs `--fork` to run as a daemon; use `--dbpath /data/db` (create with `mkdir -p /data/db` if needed).
- The build step (`npm run build`) auto-creates the admin user in MongoDB during static page generation.
- The radio audio stream URL is external and optional; the player gracefully shows "PARADO" (stopped) if unreachable.
- The RSS news feed has a mock fallback if the external feed is unreachable.
