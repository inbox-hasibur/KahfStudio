# KahfStudio — ChangeLog

All notable changes, architecture milestones, and deployment configuration notes for **KahfStudio (Khobor AI & Media)** are documented here.

---

## [2026-12-03] — Project Initialization, Documentation Unification & Agent Rules
- Initialized Node.js workspace dependencies (`npm install`), created `kahf-news-fastapi/.venv` with Python microservice dependencies, and added `.env` / `.env.example` templates covering Supabase, Gemini, OpenWeatherMap, Cloudinary, Stripe, SSLCommerz, and Cron secrets.
- Created `documentation/About Project.md` merging problem statement, project origin, solution design, verified tech stack, and system architecture (replacing `documentation/Architecture.md`).
- Updated `documentation/Backlog.md` to incorporate the full SRS as backlog plus modular Sprints 1–4 with `[x]`/`[ ]` implementation tracking verified against live source code.
- Converted `documentation/recent.md` into `documentation/ChangeLog.MD` and `documentation/database.md` into `documentation/DB Structure.md` (adding code-vs-schema audit findings).
- Created `documentation/Codebase Map.md` as a self-contained knowledge graph and module/API reference for AI-assisted debugging and planning.
- Added root `AGENTS.md` enforcing automatic doc + codebase map updates and natural 2–5 word commit messages on push.

## [2026-10-04] — Kahf Browser Engine & Standalone FastAPI Microservice
- Extracted `src/kahf-browser-news/` into a decoupled, zero-dependency news crawling, local regex validation, scheduling, and smart-ranking feed engine powering `GET /api/kahfnews` (`d53b570`, `e0b7142`, `5c3c07a`).
- Added `kahf-news-fastapi/` standalone Python 3.12 FastAPI + `feedparser` + `httpx` microservice with Swagger UI (`/docs`), `Dockerfile`, and `vercel.json` (`97ea2d6`, `b7ba650`).

## [2026-09-17 to 2026-10-01] — Multi-Region Feed, Bookmarks, Dedup & Payments
- Added location-based filtering (`BD`, `GLOBAL`, `UK`, `SA`) and dynamic source seeding across Next.js feed and `/api/kahfnews`.
- Improved bookmark synchronization across `NewsCard`, `HeadlineCard`, `LiveRssFeed`, `MainFeed`, and `/archive`, plus URL/headline deduplication and SSLCommerz weekly plan (`৳30/wk`) support (`7740881`, `f8bdd7f`, `f2d4378`).

## [2026-09-10 to 2026-09-15] — Unified Media Player, AI Audio Pipeline & Admin Control
- Added `HlsVideoPlayer.tsx` unifying HLS (`.m3u8`) IPTV channels and YouTube Live/VOD controls alongside `media_channels` database CRUD (`/api/admin/media-channels`, `/api/iptv`, `/api/yt-stream`).
- Implemented Jina-first 3-tier article extraction (`universal-extractor.ts`), local markdown sanitizer (`cleaner.ts`), two-pass Gemini Flash evaluation/synthesis, and chunked Gemini 3.1 Flash TTS PCM-to-WAV upload to Cloudinary (`gemini-tts.ts`).
- Built Daily AI Podcast generation (`/api/podcast/generate`) with OpenWeatherMap umbrella advisories and `/api/weather` Gemini Search traffic grounding.
- Added Bento Admin Dashboard (`/admin`), CSV export (`/api/admin/export-csv`), and Stripe/SSLCommerz/7-day trial billing workflows.

---

## Environment & Deployment Replication Reference

To deploy or run KahfStudio in a new environment:

1. **Database:** Provision Supabase PostgreSQL using the schema in [DB Structure.md](./DB%20Structure.md) and seed defaults via `scripts/seed.sql` or `scripts/seed.ts`.
2. **Environment Variables (`.env`):**
   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://[YOUR_PROJECT].supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   SUPABASE_SERVICE_ROLE_KEY=...
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   CRON_SECRET=...
   GEMINI_API_KEY=...
   OPENWEATHER_API_KEY=...
   CLOUDINARY_CLOUD_NAME=...
   CLOUDINARY_API_KEY=...
   CLOUDINARY_API_SECRET=...
   STRIPE_SECRET_KEY=...
   SSLCOMMERZ_STORE_ID=...
   SSLCOMMERZ_STORE_PASSWORD=...
   SSLCOMMERZ_IS_LIVE=false
   ```
   *(Note: helper scripts in `scripts/*.ts` currently read `.env.local` explicitly via `dotenv.config`, while Next.js and `kahf-news-fastapi/database.py` read `.env`.)*
3. **Automation & Cron:** Set `NEXT_PUBLIC_APP_URL` and `CRON_SECRET` in Vercel and GitHub Actions secrets for `.github/workflows/scheduled-pipeline.yml`.
4. **Optional FastAPI Microservice:** Run `uvicorn main:app --reload --port 8000` inside `kahf-news-fastapi/` or build its Docker image (`docker build -t kahf-news-fastapi .`).
