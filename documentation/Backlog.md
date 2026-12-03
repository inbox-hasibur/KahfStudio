# KahfStudio — Product Backlog (SRS & Modular Sprint Tracker)

This document combines the **Software Requirements Specification (SRS)**, **Technical Debt & Refactoring Backlog**, and **Product Roadmap** into a unified backlog, followed by a **Modular Sprint Plan (Sprints 1–4)** with live `[x]` (implemented in codebase) and `[ ]` (pending / incomplete) tracking.

---

## Part 1: Software Requirements Specification (SRS) as Product Backlog

### 1.1 Executive Product Scope
KahfStudio (Khobor AI & Media) is an audio-first, AI-driven news aggregator, daily AI podcast generator, live IPTV/video streaming platform, and decoupled Kahf Browser news API ecosystem built for Bangladesh (`BD`), Global (`GLOBAL`), UK (`UK`), and Saudi Arabia (`SA`) audiences.

### 1.2 Functional Requirements Backlog

#### FR-1: Data Ingestion & Source Management
- **FR-1.1 Multi-Trigger RSS & Search Ingestion** `[x]` — Automated scheduled cron (`/api/cron/pipeline` via Vercel Cron & GitHub Actions), Inngest background workers (`scrape-rss`, `scrape-ddg`), and streaming SSE manual trigger (`/api/ingest/trigger-rss`).
- **FR-1.2 Direct Single-URL Ingestion** `[x]` — Admin/premium URL submission via `/api/ingest/direct` dispatching `app/process-article` to Inngest.
- **FR-1.3 Regional Source Management & RLS Bypass** `[x]` — CRUD and country-specific default seeding (`BD`, `GLOBAL`, `UK`, `SA`) in `scraping_sources` via `/api/sources` using `SUPABASE_SERVICE_ROLE_KEY`.
- **FR-1.4 Smart RSS Auto-Discovery & OG Enrichment** `[x]` — `<head>` `<link rel="alternate">` probing and 768 KB streamed `og:image` enrichment (`rss-discovery.ts`).

#### FR-2: Pre-AI Article Extraction & Cleaning
- **FR-2.1 Multi-Tier Universal Extractor** `[x]` — Jina AI Reader Proxy (`r.jina.ai`) primary extraction with Schema.org JSON-LD and Cheerio DOM fallbacks (`universal-extractor.ts`). *(Note: `@mozilla/readability` is installed in `package.json`, though `universal-extractor.ts` currently uses Jina + JSON-LD + Cheerio.)*
- **FR-2.2 Cover Image Scraping** `[x]` — Markdown image, OpenGraph (`og:image`), Twitter card, and JSON-LD image extraction prior to AI processing.
- **FR-2.3 Pre-AI Local Noise Cleaner** `[x]` — Multi-pass HTML entity decoding, metadata stripping, boundary cutoff (`SECTION_CUTOFF_PATTERNS`), and portal navbar cleanup (`cleaner.ts`).

#### FR-3: AI News Processing, Filtering & Scoring
- **FR-3.1 AI Title & Halal Gatekeeper (Pass 1)** `[x]` — Batch candidate title evaluation in Gemini Flash selecting top breaking stories and filtering out non-halal / junk content.
- **FR-3.2 Unified Single-Prompt Synthesis (Pass 2)** `[x]` — Generates clean headline, unabridged body, 4–5 sentence summary, importance score (1–100), auto-category, and Halal compliance check with BD/SA script protection.
- **FR-3.3 Auto-Approve Gate & Library Moderation** `[x]` — Saves `published` vs `draft` in `news_articles` based on `system_settings.auto_approve_news`, with manual approve/edit/delete in `/admin/library` and `/profile/library`.

#### FR-4: Audio TTS Engine & CDN Hosting
- **FR-4.1 Chunked Gemini 3.1 Flash TTS Engine** `[x]` — Sentence chunking (`gemini-tts.ts`), multi-key rotation, 24 kHz 16-bit mono PCM stitching (`pcmToWav`), and fallback to `gemini-2.5-flash-preview-tts`.
- **FR-4.2 Cloudinary Audio Hosting** `[x]` — Uploads summary & podcast WAV buffers to Cloudinary `news_audios/` and `podcasts/` folders. *(Security cleanup still needed for hardcoded fallback credentials.)*
- **FR-4.3 Dual-Engine Frontend Audio Player** `[x]` — Floating `AudioPlayer.tsx` with Cloudinary audio playback, Device Native WebSpeech chunked synthesis, `/api/audio/tts` Google-TTS MP3 fallback, seek, speed control, playlist navigation, `MediaSession` controls, and `AudioSettingsModal.tsx`.

#### FR-5: Weather, Traffic & Daily AI Podcast Generator
- **FR-5.1 Live Weather & Umbrella Advisory** `[x]` — `/api/weather` OpenWeatherMap integration with rain/drizzle/thunderstorm and extreme heat (`>=33°C`) umbrella advice + Gemini `googleSearchRetrieval` traffic summary.
- **FR-5.2 Country-Aware Daily Podcast Pipeline** `[x]` — `/api/podcast/generate` compiles date, weather, and top 4 regional stories in BN/EN/AR, synthesizes audio via Gemini TTS (with `/api/audio/tts` fallback), and stores episodes in `podcast_archives`.

#### FR-6: Smart Feed, Archive, User Accounts & Monetization
- **FR-6.1 Smart News Ranking & Edition Switching** `[x]` — `/api/news` (`sort=smart`) balancing AI importance score, freshness decay (`-2.5/hr`), user interests (`+25`), and edition auto-detection (`BD`, `GLOBAL`, `UK`, `SA`) with Google Translate UI switching.
- **FR-6.2 Archive Explorer & Bookmarks** `[x]` — `/archive` filtering by tab (General / Personalized / Saved), country, category, source, date range, and search, backed by `/api/bookmarks` (`saved_articles`).
- **FR-6.3 Authentication, Profiles & Subscriptions** `[x]` — Supabase Auth (`/login`, `/register`), `/profile`, `/profile/preferences`, `/pricing`, `/checkout`, Stripe (`/api/checkout`, `/api/checkout/verify`), SSLCommerz (`/api/checkout/sslcommerz`, callback), 7-day free trial (`/api/checkout/trial`), cancel/reactivate APIs, and printable `/pricing/invoice`.
- **FR-6.4 Bento Admin Panel** `[x]` — `/admin`, `/admin/users`, `/admin/users/[id]`, `/admin/scraping`, `/admin/library`, `/api/admin/stats`, `/api/admin/reports`, and CSV export (`/api/admin/export-csv`).

#### FR-7: Kahf Media, IPTV & Halal Mode
- **FR-7.1 Live IPTV & Video Player** `[x]` — `/media` featuring `HlsVideoPlayer.tsx` (HLS `.m3u8` + YouTube IFrame unified controls), `/api/iptv`, `/api/yt-stream`, and admin CRUD via `/api/admin/media-channels`.
- **FR-7.2 Halal Mode (Real-Time Music Removal & VOD Library)** `[ ]` — `models/page.tsx` showcases Natsep datasets and gates a Chrome extension zip download, and `vod_library` exists in DB schema, **but** `public/downloads/kahf-halal-mode-extension/content.js` is currently only a stub `console.log` and no FastAPI/ONNX/U-DiT background music removal backend or `vod_library` processor is implemented yet.

#### FR-8: Kahf Browser Ecosystem API & Microservice
- **FR-8.1 Decoupled Browser Feed Engine** `[x]` — `src/kahf-browser-news/` + `GET /api/kahfnews` formatted for Kahf Browser `cards` schema.
- **FR-8.2 Standalone Python FastAPI Service** `[x]` — `kahf-news-fastapi/` with Swagger `/docs`, async `httpx`/`feedparser` scraper, zero-token validator, and Docker setup.

### 1.3 Non-Functional Requirements Backlog
- **NFR-1 Performance** `[x]` — Batched DB deduplication, 768 KB `<head>` stream truncation, 5-minute IPTV channel cache, and SSE chunked ingestion within 60s serverless timeouts.
- **NFR-2 Security & Authorization** `[ ]` — **Incomplete:** `src/utils/supabase/middleware.ts` is not wired into a root `src/middleware.ts`; `src/lib/admin-auth.ts` auto-approves requests missing `userId` as a dev fallback; several admin/mutation endpoints (`/api/admin/articles`, `/api/admin/media-channels`, `/api/settings`, `/api/sources`, `/api/news` POST/DELETE, `/api/bookmarks`, `/api/checkout/*`, `/api/setup-admin`) lack strict session/role validation; Cloudinary and admin setup secrets are hardcoded in source.
- **NFR-3 Code Quality, Type Safety & Verification** `[ ]` — Needs shared TypeScript interfaces (`src/types/news.ts` instead of `any[]`), cleanup of duplicate/dead code (e.g., `/api/weather/weather`, `/api/setup-admin` duplicate, `vercel.json` / `admin/reports` vs schema field alignment), automated tests, and verified `npm run build` + `npm run lint`.

---

## Part 2: Future Product Expansion Backlog (From Vision Roadmap)

- [ ] **Halal Mode DSP / ONNX Engine & Functional Extension:** Wire real vocal-isolation / music-suppression Web Audio or ONNX/U-DiT pipeline into Chrome extension and `vod_library` VOD workflow.
- [ ] **Conversational News ("Talk to Your News"):** Interactive Q&A drawer on `/news/[id]` backed by Gemini context over `raw_content`.
- [ ] **AI Fact-Check & Bias Analyzer:** Cross-source verification badge and bias indicator on articles.
- [ ] **Real-Time Crowdsourced Traffic & Emergency Hub:** Live commuter traffic validation and local emergency community feed.
- [ ] **Smart Morning Alarms:** Weather/traffic-aware early wake alerts for commuters.
- [ ] **Smart Deals Aggregator & Halal Product Scanner:** Offers feed and vision-based ingredient/halal compliance scanner.

---

## Part 3: Modular Sprint Plan & Implementation Tracker

### Sprint 1 — Core Ingestion, Extraction, AI Synthesis & Smart Feed
**Goal:** Establish automated multi-source news harvesting, sanitization, Gemini AI enrichment, and the core multi-region reading experience.

- [x] Supabase PostgreSQL schema & core tables (`news_articles`, `scraping_sources`, `system_settings`, `scraping_logs`, `saved_articles`)
- [x] Regional RSS sources seeding (`scripts/seed.ts`, `scripts/seed.sql`, `/api/sources`) for `BD`, `GLOBAL`, `UK`, `SA`
- [x] Jina-first + JSON-LD + Cheerio universal article extractor (`src/lib/scraper/universal-extractor.ts`)
- [x] Smart RSS discovery & 768 KB `<head>` `og:image` worker pool (`src/lib/scraper/rss-discovery.ts`)
- [x] Pre-AI noise cleaner & multi-pass HTML entity decoder (`src/lib/scraper/cleaner.ts`)
- [x] Streaming SSE two-track RSS pipeline (`/api/ingest/trigger-rss`) with Gemini Halal gatekeeper & unified synthesis
- [x] Inngest async workers (`scrape-rss`, `scrape-ddg`, `process-article`) & direct URL trigger (`/api/ingest/direct`)
- [x] Scheduled multi-region pipeline (`/api/cron/pipeline`, `vercel.json`, `.github/workflows/scheduled-pipeline.yml`)
- [x] Smart ranked news feed (`GET /api/news?sort=smart`), country auto-detection (`src/app/page.tsx`), `MainFeed`, `HeadlineSlider`, `BreakingNewsTicker`, `LiveRssFeed`
- [x] Full article detail view (`/news/[id]`, `/api/news/[id]`) with Summary/Full toggle & on-the-fly full-body enrichment
- [x] Archive explorer (`/archive`) and user bookmarks (`/api/bookmarks`)
- [ ] Wire Navbar `Cmd+K` search overlay (`Navbar.tsx`) to execute live search via `searchNews` / `/archive`

### Sprint 2 — Audio TTS, Daily AI Podcast, Media IPTV, Auth & Monetization
**Goal:** Deliver the hands-free audio experience, live TV streaming, user accounts, and recurring subscription billing.

- [x] Chunked Gemini 3.1 Flash TTS + 24 kHz PCM-to-WAV stitching (`src/lib/audio/gemini-tts.ts`)
- [x] Cloudinary audio hosting (`src/lib/cloudinary.ts`, `gemini-tts.ts`) and Google-TTS proxy (`/api/audio/tts`)
- [x] Floating `AudioPlayer` + `AudioSettingsModal` + script/country language helper (`src/lib/audio/audio-helper.ts`)
- [x] Weather, umbrella advisory & Gemini Search traffic grounding (`/api/weather`)
- [x] Country-specific Daily AI Podcast generator (`/api/podcast/generate`, `/news/daily-summary`, `podcast_archives`)
- [x] Live IPTV & news video player (`/media`, `HlsVideoPlayer.tsx`, `/api/iptv`, `/api/yt-stream`, `/api/admin/media-channels`)
- [x] Supabase Auth (`/login`, `/register`, `src/lib/auth-client.ts`) and User Profile dashboard (`/profile`, `/profile/scraping`, `/profile/library`, `/profile/preferences`)
- [x] Stripe checkout & verification (`/api/checkout`, `/api/checkout/verify`), SSLCommerz checkout & callback (`/api/checkout/sslcommerz/*`), 7-day trial & expiration, cancel/reactivate APIs, and `/pricing/invoice`
- [x] Admin Bento dashboard (`/admin`, `/admin/users`, `/admin/users/[id]`, `/admin/scraping`, `/admin/library`, `/api/admin/*`, CSV export)
- [ ] Persist notification/Halal Mode toggles and implement real Delete Account workflow on `/profile/preferences`
- [ ] Fix duplicate weather/setup-admin routes (`/api/weather/weather`, `/api/setup-admin` vs `/api/admin/setup-admin`) and `podcast_archives` column mismatch (`generated_at` vs `created_at` in `/profile`)

### Sprint 3 — Kahf Browser Engine, FastAPI Microservice, Security & Code Quality
**Goal:** Support external Kahf Browser ingestion, harden auth/secrets/database consistency, and enforce type safety & verification.

- [x] Decoupled TypeScript browser feed & crawler module (`src/kahf-browser-news/*`) and `GET /api/kahfnews`
- [x] Standalone Python FastAPI microservice (`kahf-news-fastapi/*`) with Swagger `/docs` & Dockerfile
- [x] Project environment template (`.env`, `.env.example`), AI agent rules (`AGENTS.md`), and unified docs (`About Project.md`, `Backlog.md`, `ChangeLog.MD`, `DB Structure.md`, `Codebase Map.md`)
- [ ] Wire Next.js `src/middleware.ts` to invoke `updateSession` from `src/utils/supabase/middleware.ts`
- [ ] Remove dev bypass in `src/lib/admin-auth.ts` and enforce auth/ownership guards on all admin, source, settings, bookmark, and checkout endpoints
- [ ] Remove hardcoded Cloudinary credentials (`src/lib/cloudinary.ts`, `src/lib/audio/gemini-tts.ts`) and hardcoded admin setup passwords/secrets
- [ ] Align database schema & queries (`podcast_archives.country`/`script`, `subscriptions.provider`/`amount`, `news_articles.admin_id` UUID vs `'kahf_browser_engine'` string)
- [ ] Create `src/types/news.ts` interfaces to replace `any[]` across `useNews.ts`, `MainFeed.tsx`, `NewsCard.tsx`, and pages
- [ ] Add automated unit/API tests and ensure clean `npm run lint` and `npm run build`

### Sprint 4 — Halal Mode DSP Engine & Next-Gen AI Features
**Goal:** Ship real-time background music removal and conversational/community AI capabilities.

- [ ] Implement real audio-stream separation / vocal-isolation filtering in `kahf-halal-mode-extension` (replacing stub `content.js`)
- [ ] Build `vod_library` background music removal processing pipeline (MDX-Net ONNX / U-DiT service + UI in `/media` or `/models`)
- [ ] Conversational News ("Talk to your news") Q&A assistant on `/news/[id]`
- [ ] AI Fact-Check & Cross-Source Bias Analyzer
- [ ] Crowdsourced Traffic Validation & Emergency Community Hub
- [ ] Commute Smart Alarms, Smart Deals Aggregator, and Halal Product Scanner
