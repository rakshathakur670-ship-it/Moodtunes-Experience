# MoodTunes

AI-powered mood-based music recommender that detects your emotional state from text and curates personalized playlists.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/moodtunes run dev` — run the frontend (port from $PORT)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind v4, shadcn/ui, TanStack Query
- Auth: Clerk (`@clerk/react` + `@clerk/express`)
- API: Express 5
- DB: PostgreSQL + Drizzle ORM (tables: songs, playlists, playlist_songs, favorites, recently_played, users)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- AI: OpenAI via Replit AI Integration (`AI_INTEGRATIONS_OPENAI_BASE_URL` + `AI_INTEGRATIONS_OPENAI_API_KEY`)

## Where things live

- `lib/api-spec/openapi.yaml` — source-of-truth API contract
- `lib/api-zod/src/generated/` — generated Zod schemas (don't edit)
- `lib/api-client-react/src/generated/` — generated React Query hooks (don't edit)
- `lib/db/src/schema/` — Drizzle ORM table definitions
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/moodtunes/src/pages/` — React page components
- `artifacts/moodtunes/src/components/` — Shared UI components

## Architecture decisions

- Contract-first API: OpenAPI spec → Zod schemas + React Query hooks via Orval codegen
- Clerk proxy via Express middleware so auth works in both dev and prod
- AI mood detection uses OpenAI gpt-4o-mini via Replit AI Integration proxy with local keyword fallback
- Music player is purely simulated (no audio) — increments play count in DB on play
- Dark-mode-only glassmorphism design with purple primary color

## Product

- Landing page for unauthenticated users with sign-in/sign-up
- 9 mood categories: happy, sad, chill, focus, romantic, workout, angry, sleepy, party
- AI mood detection: type how you feel → GPT detects mood → returns matched songs
- Home page: mood grid, featured tracks, trending section
- Full sidebar navigation: Home, Search, Trending, Favorites, Playlists, Dashboard, Profile
- Bottom music player bar (simulated playback)
- Dashboard with bar/pie charts (genre + mood distribution, top songs)
- Profile page with editable name/bio/favorite mood
- Favorites and playlist management

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Always run `pnpm --filter @workspace/api-spec run codegen` after changing `lib/api-spec/openapi.yaml`
- `@clerk/themes/shadcn.css` must be imported AFTER `@layer` declaration in index.css (Tailwind v4 ordering)
- Vite: `tailwindcss({ optimize: false })` required to prevent Clerk theme CSS reordering in prod
- Backend `app.ts` must mount `clerkProxyMiddleware` BEFORE `express.json()` (proxy streams raw bytes)
- Do NOT add auth token handling in frontend API calls — Clerk uses cookies for web

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
