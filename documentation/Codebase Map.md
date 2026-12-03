# KahfStudio — Codebase Map & Knowledge Graph

> **Purpose:** Self-contained codebase context and knowledge graph. An AI or developer reading **only this document** (without opening the source repository) should be able to understand every module, symbol, API contract, data flow, browser event, DB dependency, and known bug/hazard in order to diagnose bugs, design features, or refactor safely.

---

## 1. Visual System Knowledge Graph

```mermaid
flowchart LR
    %% Clients & Entry Surfaces
    subgraph UI ["Frontend Pages (Next.js App Router)"]
        P_Home["/ (page.tsx)"]
        P_Detail["/news/[id] (page.tsx)"]
        P_Daily["/news/daily-summary"]
        P_Archive["/archive"]
        P_Media["/media"]
        P_Models["/models"]
        P_Pricing["/pricing, /checkout, /pricing/*"]
        P_Auth["/login, /register"]
        P_Profile["/profile, /scraping, /library, /preferences"]
        P_Admin["/admin, /users, /users/[id], /scraping, /library"]
    end

    %% Hooks, Components & Client Events
    subgraph ClientCore ["Client Hooks, Components & Bus"]
        Hook_News["useNews / useWeather (hooks/useNews.ts)"]
        Hook_Auth["useSession / signIn / signOut (lib/auth-client.ts)"]
        Comp_Audio["AudioPlayer + AudioSettingsModal"]
        Comp_Video["HlsVideoPlayer (hls.js + YT iframe)"]
        Comp_Feed["HeadlineSlider + MainFeed + LiveRssFeed + NewsCard"]
        Comp_Nav["Navbar + GoogleTranslateLoader"]
        EventBus(("window CustomEvents + localStorage + cookies"))
    end

    %% Next.js API Layer
    subgraph API ["Next.js Route Handlers (src/app/api/*)"]
        A_News["/api/news, /api/news/[id]"]
        A_Kahf["/api/kahfnews"]
        A_Ingest["/api/ingest/trigger-rss (SSE), /api/ingest/direct"]
        A_Inngest["/api/inngest"]
        A_Cron["/api/cron/pipeline"]
        A_Podcast["/api/podcast/generate"]
        A_Weather["/api/weather (+ dup /weather/weather)"]
        A_TTS["/api/audio/tts"]
        A_IPTV["/api/iptv, /api/yt-stream"]
        A_Bookmarks["/api/bookmarks"]
        A_Settings["/api/settings, /api/sources"]
        A_Checkout["/api/checkout/*, /api/subscriptions/*"]
        A_Admin["/api/admin/*, /api/setup-admin"]
    end

    %% Server Libraries & Decoupled Engines
    subgraph Engines ["Core Libraries & Background Workers"]
        L_Extract["scraper/{universal-extractor, rss-discovery, cleaner}"]
        L_TTS["audio/{gemini-tts, audio-helper} + cloudinary.ts"]
        L_AI["lib/ai.ts + lib/personalize.ts + lib/admin-auth.ts"]
        L_Inngest["inngest/functions/{scrape-rss, scrape-ddg, process-article}"]
        L_Browser["kahf-browser-news/{sources, filters, crawler, pipeline, scheduler, feed}"]
        Py_FastAPI["kahf-news-fastapi/ (Python 3.12 FastAPI + feedparser + httpx)"]
    end

    %% External & Persistence
    subgraph Infra ["Data Stores & External APIs"]
        DB[("Supabase PostgreSQL + Auth")]
        CDN[("Cloudinary CDN (news_audios/, podcasts/)")]
        Gemini["Google Gemini Flash & 3.1 TTS"]
        Jina["Jina AI Reader (r.jina.ai)"]
        OWM["OpenWeatherMap"]
        Pay["Stripe & SSLCommerz PGW"]
    end

    UI --> ClientCore
    ClientCore <--> EventBus
    P_Home --> Hook_News
    P_Home --> Comp_Feed
    P_Media --> Comp_Video
    ClientCore --> API
    A_News --> L_Extract
    A_Kahf --> L_Browser
    A_Ingest --> L_Extract
    A_Ingest --> L_TTS
    A_Ingest --> Gemini
    A_Podcast --> L_TTS
    A_Podcast --> OWM
    A_Cron --> A_Ingest
    A_Cron --> A_Podcast
    A_Inngest --> L_Inngest
    L_Inngest --> L_Extract
    L_Inngest --> L_TTS
    L_Extract --> Jina
    L_TTS --> Gemini
    L_TTS --> CDN
    A_Checkout --> Pay
    API --> DB
    L_Browser --> DB
    Py_FastAPI --> DB
```

---

## 2. Complete Annotated Directory Tree

```text
KahfStudio/
├── AGENTS.md                                  # Mandatory AI workflow & 2-5 word natural commit rules
├── .env / .env.example                        # Runtime secrets template (14 vars across Supabase, Gemini, Cloudinary, Pay)
├── .github/workflows/scheduled-pipeline.yml   # GitHub Actions cron (01:00, 07:00, 14:00 UTC) -> POST /api/cron/pipeline
├── vercel.json                                # Vercel Cron schedule matching GitHub Actions (01, 07, 14 UTC)
├── package.json                               # Next 16.1.6, React 19.2.3, Tailwind 4, Supabase, Gemini, Inngest, Stripe, hls.js
├── next.config.ts / tsconfig.json / eslint.config.mjs / components.json
├── README.md / KAHF_BROWSER_API_DOC.md
├── documentation/
│   ├── About Project.md                       # Problem, origin, solution, merged tech stack & architecture
│   ├── Backlog.md                             # SRS-as-backlog + Sprints 1-4 [x]/[ ] tracker
│   ├── ChangeLog.MD                           # Chronological changelog + env/deploy replication guide
│   ├── DB Structure.md                        # ER summary, 10 table specs, raw DDL & schema-vs-code audit
│   ├── Codebase Map.md                        # THIS FILE (complete AI context graph)
│   ├── SRS.md                                 # Legacy SRS source document
│   └── kahf-browser-api.md                    # Kahf Browser integration guide
├── kahf-news-fastapi/                         # Standalone Python 3.12 FastAPI + Docker news microservice
│   ├── main.py                                # FastAPI app (GET /, /health, /api/kahfnews; POST /api/scrape; Swagger /docs)
│   ├── scraper.py                             # Async httpx + feedparser crawler, 50-chunk DB dedup, 25-chunk insert
│   ├── sources.py                             # Supabase scraping_sources loader with DEFAULT_SOURCES fallback
│   ├── validator.py                           # Pure-Python zero-token headline/URL junk & ad filter
│   ├── database.py                            # Loads .env / ../.env.local -> supabase.create_client
│   ├── Dockerfile / requirements.txt / vercel.json / README.md
├── public/downloads/kahf-halal-mode-extension/
│   ├── manifest.json / popup.html / popup.js  # MV3 Chrome extension UI toggle (chrome.storage.local.enabled)
│   ├── content.js / README.txt                # NOTE: content.js is currently a console.log stub!
│   └── ../kahf-halal-mode-extension.zip       # Built archive served from /models
├── scripts/
│   ├── build-extension.js                     # Writes extension files & zips via powershell Compress-Archive
│   ├── seed.sql / seed.ts                     # Seeds 28 RSS sources (BD/GLOBAL/UK/SA) & 4 system_settings keys
│   ├── seed_users.ts                          # Seeds 4 Supabase Auth test accounts (requires .env.local)
│   ├── clean_db_articles.ts                   # Batch-cleans RisingBD/portal nav junk in news_articles.raw_content
│   └── generate_gemini_summary_audio.ts       # Backfills BN & EN Gemini TTS WAVs to Cloudinary for existing articles
└── src/
    ├── actions/newsActions.ts                 # Server Actions: fetchLatestNews (mock fallback), getNewsFromDB, getNewsById, searchNews
    ├── hooks/useNews.ts                       # Client hooks: useNews(options) & useWeather(city, country)
    ├── utils/supabase/
    │   ├── client.ts                          # Browser SSR client (ANON_KEY)
    │   ├── server.ts                          # Next cookies() server client (ANON_KEY)
    │   ├── background.ts                      # Service-role background client for Inngest
    │   └── middleware.ts                      # updateSession() protecting /admin & /profile (UNWIRED: no src/middleware.ts!)
    ├── lib/
    │   ├── ai.ts                              # Legacy/helper Gemini calls (summarizeNews, summarizeWithGemini, classifyNews)
    │   ├── personalize.ts                     # Client local filtering & truncation helpers (filterByInterest, localSummarize)
    │   ├── auth-client.ts                     # Client useSession(), signIn(), signOut() syncing Supabase Auth + profiles + trial expiry
    │   ├── admin-auth.ts                      # checkAdminAuth() / verifyAdminAuth() (HAZARD: returns isAdmin:true when no userId!)
    │   ├── cloudinary.ts                      # uploadAudioToCloudinary() -> MP3 upload (HAZARD: hardcoded credentials!)
    │   ├── utils.ts                           # cn() Tailwind class merge helper
    │   ├── audio/
    │   │   ├── audio-helper.ts                # detectNewsLanguage(), getLanguageTtsMeta()
    │   │   └── gemini-tts.ts                  # pcmToWav(), splitTextIntoSafeChunks(), generateSeamlessGeminiAudio(), uploadAudioToCloudinary() -> WAV
    │   ├── scraper/
    │   │   ├── universal-extractor.ts         # extractArticleContent() (Tier 1: Jina AI -> Tier 2: JSON-LD / Cheerio -> Tier 3: fallback)
    │   │   ├── rss-discovery.ts               # fetchTruncatedText(768KB), fetchArticleOgMeta(), discoverRssFeed(), enrichRssItemsWithOgImage()
    │   │   └── cleaner.ts                     # decodeHtmlEntities(), cleanJinaMarkdown(), cleanTextForSpeech()
    │   └── inngest/
    │       ├── client.ts                      # new Inngest({ id: "khobor-ai" })
    │       └── functions/
    │           ├── scrape-rss.ts              # Cron ("0 * * * *") + event ("app/trigger-rss-scrape") -> dispatches app/process-article
    │           ├── scrape-ddg.ts              # Cron ("0 0 * * *") DuckDuckGo query for category='ddg' -> dispatches app/process-article
    │           └── process-article.ts         # Event ("app/process-article") -> extract -> Gemini unified JSON -> TTS -> DB insert
    ├── kahf-browser-news/                     # Zero-UI decoupled news engine for Kahf Browser Startpage
    │   ├── index.ts                           # Barrel exports
    │   ├── sources/regional-sources-registry.ts
    │   ├── filters/news-candidate-validator.ts
    │   ├── crawler/rss-feed-crawler.ts
    │   ├── pipeline/news-ingestion-pipeline.ts
    │   ├── scheduler/news-cron-scheduler.ts
    │   └── feed/browser-news-feed-service.ts
    ├── components/
    │   ├── Navbar.tsx                         # Top floating dock, theme, BN/EN/AR Google Translate switcher, Cmd+K modal, auth menu
    │   ├── Footer.tsx                         # Hidden on /admin* and /profile*
    │   ├── theme-provider.tsx                 # next-themes wrapper
    │   ├── GoogleTranslateLoader.tsx          # Injects Google Translate script post-hydration (pageLanguage: 'bn')
    │   ├── BreakingNewsTicker.tsx             # Marquee ticker (BUG: links to `/news/${index}` instead of article UUID!)
    │   ├── HeadlineSlider.tsx / HeadlineCard.tsx
    │   ├── MainFeed.tsx / NewsCard.tsx        # Category-filtered grid + bookmarks + admin delete
    │   ├── LiveRssFeed.tsx                    # Uncut stream view (`sort=date`, limit 100), WebSpeech TTS trigger, source/cat/search filters
    │   ├── LiveFeedSidebar.tsx                # Timeline sidebar component (currently unused by Home page; links to non-existent /alerts)
    │   ├── AudioPlayer.tsx / AudioSettingsModal.tsx
    │   ├── media/HlsVideoPlayer.tsx           # Unified YouTube IFrame postMessage API + hls.js player
    │   └── ui/{badge,button,card,dialog,input,label,sliding-toggle,switch}.tsx
    └── app/
        ├── layout.tsx / globals.css / page.tsx
        ├── news/[id]/page.tsx                 # Detail page (Summary/Full toggle, on-the-fly enrichment, bookmarks, sticky audio dock)
        ├── news/daily-summary/page.tsx        # Regional Daily AI Podcast & top 5 digest page
        ├── archive/page.tsx                   # Auth-gated explorer (General / Personalized / Saved tabs + 4 dropdown filters)
        ├── media/page.tsx                     # Live TV channels (14 defaults + DB) & YouTube video clips player
        ├── models/page.tsx                    # Natsep 20k/Part-01 datasets + Premium-gated Chrome extension zip
        ├── login/page.tsx & register/page.tsx # User/Admin role toggle login & Supabase signup
        ├── pricing/{page,success,cancel,invoice}/page.tsx & checkout/page.tsx
        ├── profile/{layout,page,scraping,library,preferences}/page.tsx
        ├── admin/{layout,page,scraping,library,users/page,users/[id]/page}.tsx
        └── api/...                            # 26 Route Handler files (see Section 4)
```

---

## 3. Core Module & Symbol Reference

### 3.1 Extraction & Sanitization (`src/lib/scraper/`)
- **`universal-extractor.ts`**:
  - `extractArticleContent(url, fallbackTitle?) => Promise<ExtractedArticle>` (`{ title, bodyText, ogImage, author, publishedTime, extractionMethod }`)
  - **Tier 1 (`jina-ai`):** `GET https://r.jina.ai/${url}` (8s timeout, `X-No-Cache: true`, `X-Remove-Selector` strips header/nav/footer/ads). Extracts title, author, date, first non-icon/logo/avatar markdown image; if no image, issues a `Range: bytes=0-131072` (2.5s) fetch for `og:image`/`twitter:image`; cleans via `cleanJinaMarkdown()`.
  - **Tier 2 (`json-ld` / `cheerio`):** `axios.get(url)` (4s timeout). Parses `<script type="application/ld+json">` (`NewsArticle`, `Article`, `BlogPosting`, `ReportageNewsArticle`) then falls back to Cheerio paragraph selectors (`article p`, `.story-element-text p`, `.jw_article_body p`, etc.).
  - **Tier 3 (`fallback`):** Returns `{ title: fallbackTitle, bodyText: fallbackTitle, ogImage: null }`.
- **`rss-discovery.ts`**:
  - `fetchTruncatedText(url, maxBytes=786432, timeoutMs=5000)`: Streams `response.body.getReader()` and calls `reader.cancel()` once `maxBytes` is reached.
  - `fetchArticleOgMeta(url, timeoutMs=4000)`: Extracts `og:image`/`twitter:image`, `og:title`, `og:description`.
  - `discoverRssFeed(rawUrl)`: Direct `rss-parser` -> `<head>` `<link rel="alternate" type="application/rss+xml|atom+xml">` -> probes `/feed`, `/rss`, `/rss.xml`, `/news/rss.xml`, `/feed.xml`.
  - `enrichRssItemsWithOgImage(items, maxConcurrent=5)`: Concurrent worker pool (80ms delay) populating missing `imageUrl`/`description`.
- **`cleaner.ts`**:
  - `decodeHtmlEntities(text)`: 3-pass decoder for hex (`&#x...;`), decimal (`&#...;`), and named entities.
  - `cleanJinaMarkdown(rawContent, articleTitle?)`: Strips Jina metadata, jumps to first `# H1` if present, strips HTML/scripts/navs, truncates at `SECTION_CUTOFF_PATTERNS` once `>=2` clean paragraphs exist, skips `INLINE_PROMO_PATTERNS` and `NOISE_PATTERNS` (including Bengali Hijri calendar banners & RisingBD navbar strings), strips markdown formatting, deduplicates paragraphs.
  - `cleanTextForSpeech(text)`: Removes markdown punctuation and URLs prior to TTS.

### 3.2 Audio & Language Engine (`src/lib/audio/` & `src/lib/cloudinary.ts`)
- **`audio-helper.ts`**:
  - `detectNewsLanguage(item?, fallbackCountry='BD') => 'BN' | 'EN' | 'AR'`: Checks Unicode script first (`\u0600-\u06FF` Arabic, `\u0980-\u09FF` Bengali in first 400 chars), then `country` (`SA`->`AR`, `UK|GLOBAL|US|GB`->`EN`, `BD`->`BN`), then Latin regex.
- **`gemini-tts.ts`**:
  - `pcmToWav(pcmBuffer, sampleRate=24000, numChannels=1, bitsPerSample=16)`: Prepends 44-byte RIFF/WAVE header.
  - `splitTextIntoSafeChunks(text, maxWordsPerChunk=20)`: Splits on `[।?!.\n؟]`, then `[,;،؛]`, then word count.
  - `generateSeamlessGeminiAudio(fullText, lang='bn', apiKeys=[], onLog?)`: Single call if `<=40` words, else chunks at 40 words. Tries `gemini-3.1-flash-tts-preview` then `gemini-2.5-flash-preview-tts`, rotating across keys (remembering `currentWorkingKeyIndex`, 14s `AbortController` timeout per request, voice `'Puck'` for `bn`/`en`, `'Aoede'` for `ar`). Concatenates PCM chunks into WAV.
  - `uploadAudioToCloudinary(buffer, publicId, folder='news_audios')`: Streams WAV (`format: 'wav'`, `resource_type: 'auto'`). **Note:** Lines 7–9 contain hardcoded fallback Cloudinary credentials!
- **`src/lib/cloudinary.ts`**:
  - Duplicate `uploadAudioToCloudinary(buffer, filename, folder='news_audios')` uploading `format: 'mp3'` with **fully hardcoded credentials** (does not even read `process.env`).

### 3.3 Auth, Session & Admin Guard (`src/lib/auth-client.ts`, `src/lib/admin-auth.ts`, `src/utils/supabase/`)
- **`auth-client.ts`**:
  - `useSession()`: Calls `supabase.auth.getSession()` + subscribes to `onAuthStateChange`. Fetches `profiles(tier, role)` to override JWT metadata; if `tier === 'premium'`, checks `subscriptions` (`status = 'trialing'`) and triggers `POST /api/checkout/trial/expire` if `now > valid_until`, otherwise injects `trial_days_left`.
  - `signIn('credentials', { email, password, role })`: Uses `signInWithPassword`, queries `profiles(role, tier)`, signs out and returns error if `options.role === 'admin'` and `actualRole !== 'admin'`.
- **`admin-auth.ts`**:
  - `checkAdminAuth(req)`: Reads `x-user-id` header or `Authorization: Bearer <token>`. **CRITICAL HAZARD:** If neither is provided (`!userId`), lines 23–30 return `{ isAdmin: true, response: null, userId: "admin" }`!
- **`utils/supabase/middleware.ts`**:
  - `updateSession(request)` refreshes cookies and redirects unauthenticated `/admin*` and `/profile*` requests to `/login`. **CRITICAL HAZARD:** There is NO `src/middleware.ts` or root `middleware.ts` invoking it!

### 3.4 Decoupled Kahf Browser Engine (`src/kahf-browser-news/`) & FastAPI (`kahf-news-fastapi/`)
- **TypeScript Engine (`src/kahf-browser-news/`):**
  - `regional-sources-registry.ts`: 23 default RSS feeds (`BD`: 7, `UK`: 5, `SA`: 5, `GLOBAL`: 6).
  - `news-candidate-validator.ts`: `isValidNewsCandidate(title, url)` — zero-token filter (`len >= 20`, `words >= 4`, rejects UI/icon/menu tags, credit card/cashback ads unless bank/fraud news, non-article URL paths).
  - `rss-feed-crawler.ts`: `crawlSource()`, `crawlBatchSources(sources, batchSize=4)` (8s timeout).
  - `news-ingestion-pipeline.ts`: `runNewsIngestionPipeline(region='ALL')` -> DB `scraping_sources` (fallback defaults) -> `crawlBatchSources` -> 50-URL batch dedup -> script-guards country (`BD` without Bengali or `SA` without Arabic -> `GLOBAL`) -> inserts batches of 25 (`status: 'published'`, `importance_score: 50`, `admin_id: 'kahf_browser_engine'`).
  - `scheduler/news-cron-scheduler.ts`: `executeScheduledNewsIngestion()` loops sequentially over `['BD', 'UK', 'SA', 'GLOBAL']`.
  - `feed/browser-news-feed-service.ts`: `fetchBrowserNewsFeed(options)` -> queries `news_articles` (`status='published'`), maps to `KahfBrowserCard` (`language`, `type: 'ARTICLE'`, `title`, `summary`, `thumbnail_url`, `source_url`, `published_at`, `category`, `location`, `source`, `audio_url`, `importance`, `has_audio`), filters by inferred/requested language, and sorts (`sort='smart'` uses `(importance + (has_audio ? 10 : 0)) - (ageHours * 2.5)`).
- **Python FastAPI Service (`kahf-news-fastapi/`):**
  - Exact Python mirror using `fastapi`, `httpx` (`verify=False`), `feedparser`, `supabase`. Exposes `GET /`, `GET /health`, `GET /api/kahfnews`, `POST /api/scrape` (sync or `BackgroundTasks`), Swagger UI at `/docs`.

---

## 4. Complete API Route Contract Matrix

| Route | Methods | Auth Check | Purpose & Key Logic | DB / External Services |
| :--- | :--- | :--- | :--- | :--- |
| `/api/news` | `GET`, `POST`, `DELETE` | **None** | `GET`: Published feed with `category`, `country`, `source`, `stream_only`, `sort=smart\|date`, `interests` (`+25` boost), BD/SA script filters. `POST`: direct insert. `DELETE ?id=`: cascades `saved_articles` then deletes article. | `news_articles`, `saved_articles` |
| `/api/news/[id]` | `GET`, `DELETE` | **None** | `GET`: Special-cases `daily-summary`/`daily-podcast` -> `podcast_archives`; else loads article and runs on-the-fly `extractArticleContent` + Gemini translation if `raw_content.length < 250`. | `news_articles`, `podcast_archives`, `system_settings`, Jina, Gemini |
| `/api/kahfnews` | `GET`, `OPTIONS` | Public (CORS `*`) | Wraps `fetchBrowserNewsFeed()` with 60s CDN cache (`s-maxage=60`). | `news_articles` |
| `/api/ingest/trigger-rss` | `GET` | **None** | SSE stream. Reads `system_settings`, fetches `scraping_sources` for `country`/`category`, discovers candidates (RSS -> XML repair -> `discoverRssFeed` -> Jina/Cheerio HTML), 14-day normalized URL+headline dedup, round-robin balances countries, Pass 1 Gemini Halal/priority filter (up to 70), Pass 2 unified synthesis + emergency translation for `targetLimit` Track 1 articles, Bengali Gemini TTS -> Cloudinary, then Track 2 bulk inserts remaining approved items with 768 KB `og:image` enrichment. | `scraping_sources`, `system_settings`, `news_articles`, Gemini, Jina, Cloudinary |
| `/api/ingest/direct` | `POST` | **None** | Dispatches `app/process-article` to Inngest for `{ url, category }`. | Inngest |
| `/api/inngest` | `GET`, `POST`, `PUT` | Inngest serve | Hosts `scrapeRssFeeds`, `scrapeDDG`, `processArticle` (`maxDuration = 300`). | Supabase, Gemini, DDG, Cloudinary |
| `/api/cron/pipeline` | `GET`, `POST` | `x-vercel-cron` or `CRON_SECRET` *(allows if unset!)* | Reads `system_settings` schedule/defaults, fans out `/api/ingest/trigger-rss` + `/api/podcast/generate` across `['BD','GLOBAL','UK','SA']`. | `system_settings`, internal API fetch |
| `/api/podcast/generate` | `POST`, `GET` | **None** | `POST`: Fetches OpenWeather + top 4 regional stories -> builds BN/EN/AR script -> Gemini 3.1 TTS -> Cloudinary `podcasts/` (fallback `/api/audio/tts`) -> inserts `podcast_archives`. `GET`: latest episode by `country`. | `system_settings`, `news_articles`, `podcast_archives`, OpenWeather, Gemini, Cloudinary |
| `/api/weather` | `GET` | **None** | OpenWeather (`?city=&country=`) + umbrella logic (rain/storm or `>=33°C`) + Gemini `googleSearchRetrieval` traffic text. | OpenWeather, Gemini REST |
| `/api/weather/weather` | `GET` | **None** | **Duplicate legacy route** hardcoded to `Dhaka,BD`. | OpenWeather, Gemini REST |
| `/api/audio/tts` | `GET` | Public | Cleans up to 1200 chars -> `google-tts-api` chunks -> concatenates `audio/mpeg` MP3 stream (`max-age=31536000`). | Google Translate TTS |
| `/api/bookmarks` | `GET`, `POST`, `DELETE` | **None** (trusts `userId`) | Manages `saved_articles` bookmarks. `POST` uses `onConflict: 'user_id,news_id'`. | `saved_articles`, `news_articles` |
| `/api/iptv` | `GET` | Public | Returns DB `media_channels` split into `channels` (`type!='video'`) & `videos` (`type='video'`), or resolves 14 hardcoded channels via YouTube `/live` HTML + YT RSS with 5-min in-memory cache. | `media_channels`, YouTube |
| `/api/yt-stream` | `GET` | Public | Extracts `hlsManifestUrl` or MP4 format from `youtube.com/watch?v=` HTML, falling back to `youtube-nocookie.com/embed/`. | YouTube |
| `/api/sources` | `GET`, `POST` | **None** | `GET`: lists `scraping_sources`. `POST`: `ADD`, `DELETE`, `TOGGLE`, `SEED` (28 defaults across BD/GLOBAL/UK/SA; deletes obsolete URLs). | `scraping_sources` |
| `/api/settings` | `GET`, `POST` | **None** | Reads/upserts `system_settings` (`auto_approve_news`, `global_gemini_api_keys`, schedules, defaults). | `system_settings` |
| `/api/checkout` | `POST` | **None** (trusts `userId`) | Creates Stripe Checkout session (`$1/mo` or `$10/yr` USD, `mode: 'payment'`, invoice enabled). | Stripe |
| `/api/checkout/verify` | `POST` | **None** | Verifies Stripe `session_id` (`payment_status === 'paid'`), sets `tier='premium'` on Auth + `profiles`, inserts `subscriptions` & `payment_invoices`. | Stripe, Supabase |
| `/api/checkout/sslcommerz` | `POST` | **None** (trusts `userId`) | Initiates SSLCommerz BDT session (`weekly: 30`, `monthly: 100`, `yearly: 1000`). Uses placeholder `cus_*` info. | SSLCommerz v4 API |
| `/api/checkout/sslcommerz/callback` | `GET`, `POST` | **Unverified** (no SSLCommerz validation API check!) | On `statusParam/status` success/VALID, upgrades user to `premium`, inserts `subscriptions` & `payment_invoices`, redirects `303` to `/pricing/success`. | Supabase |
| `/api/checkout/trial` & `/trial/expire` | `POST` | **None** (trusts `userId`) | Grants 1-time 7-day `trialing` subscription (`tier='premium'`); `expire` reverts to `free` / `expired`. | `subscriptions`, `profiles`, Auth |
| `/api/subscriptions/{cancel,reactivate}` | `POST` | **None** (trusts `userId`) | Cancels (`status='cancelled'`, immediately sets `tier='free'`) or reactivates (+1 month `active`, `tier='premium'`). | `subscriptions`, `profiles`, Auth |
| `/api/admin/stats`, `/reports`, `/export-csv` | `GET` | `checkAdminAuth` *(bypassable!)* | Dashboard counts, MRR/ARR (`premiumUsers * 499` BDT) & category analytics, UTF-8 BOM CSV export. | `profiles`, `subscriptions`, `news_articles`, `podcast_archives`, `scraping_sources`, `system_settings` |
| `/api/admin/users`, `/users/[id]` | `GET`, `PATCH` | `checkAdminAuth` *(bypassable!)* | Lists profiles; fetches/updates user tier & role (`PATCH` inserts manual `subscriptions` + `100` BDT invoice). | `profiles`, `subscriptions`, `payment_invoices` |
| `/api/admin/articles` | `GET`, `PATCH`, `DELETE` | **None** | Lists all or personalized articles; approves/edits/deletes `news_articles` (cascades `saved_articles`). | `news_articles`, `saved_articles` |
| `/api/admin/media-channels` | `GET`, `POST`, `PATCH`, `DELETE` | **None** | Full CRUD for `media_channels` with auto YouTube thumbnail extraction and legacy schema fallback. | `media_channels` |
| `/api/setup-admin` & `/api/admin/setup-admin` | `GET`, `POST` | Hardcoded `"KahfAdmin123"` / **None** | Creates/resets admin accounts (`admin@gmail.com` / `admin123456` or `admin998877`). **CRITICAL SECURITY HAZARD!** | Supabase Auth + `profiles` |

---

## 5. Frontend State, Events & Audio/Media Flows

### 5.1 Browser State & CustomEvent Bus
- **`localStorage` Keys:** `kahf_user_country` (`BD|GLOBAL|UK|SA`), `kahf-language` (`BN|EN|AR`), `kahf_manual_lang`, `kahf-tts-settings` (`TTSSettings`), `kahf-interests` (`UserInterest`), `kahf_auto_approve`, `kahf_scrape_logs`.
- **Cookies:** `googtrans` (`/bn/ar`, `/bn/en`, cleared for `BN`) driving `GoogleTranslateLoader.tsx`.
- **Global `window` CustomEvents:**
  - `play-audio` -> caught by `AudioPlayer.tsx` (`detail: { id, title, summary, raw_content, imageUrl, source, country, preferredLang, preferredType, audioUrls }`)
  - `open-audio-settings` / `toggle-audio-player` / `audio-settings-changed` -> `AudioPlayer` & `AudioSettingsModal`
  - `bookmarks-changed` -> synchronizes saved heart/bookmark state across `Home`, `MainFeed`, `LiveRssFeed`, `HeadlineCard`, `Archive`
  - `article-deleted` -> optimistically removes deleted cards across `useNews`, `LiveRssFeed`, `AdminLibraryPage`, `ProfileLibraryPage`
  - `kahf-country-changed` / `country-changed` -> syncs region changes (`Note`: `Home` calls `window.location.reload()`, `Archive` & `Scraping` dispatch `kahf-country-changed`, while `AudioPlayer` listens for `country-changed` — **event name mismatch!**)

### 5.2 Audio Playback Decision Tree (`AudioPlayer.tsx`)
1. Track triggered via `play-audio` event -> `detectNewsLanguage()` picks `bn`/`en`/`ar` mode (`*_summary` or `*_full`).
2. **Engine Choice:** If `modeAudioUrl` exists **AND** (`isPodcast === true` OR `ttsSettings.model !== 'browser-native'`), runs `startGeminiAudio(modeAudioUrl)` via HTML5 `<audio>` with a **5-second start timeout** and `onerror` fallback to `startWebSpeech()`.
3. Otherwise runs `startWebSpeech()` -> splits text into `<=100`-char sentence chunks (bypassing browser 15s speech freeze) and checks `speechSynthesis.getVoices()` for target language prefix.
4. If browser has **0 voices** for `bn`/`ar`/`en` (or `speak()` errors), automatically falls back to `/api/audio/tts?text=...&lang=...` (`google-tts-api` MP3 stream).

### 5.3 Live Media Player (`HlsVideoPlayer.tsx` on `/media`)
- Resolves YouTube ID -> renders `youtube.com/embed/${youtubeId}?enablejsapi=1&controls=0` controlled via `postMessage` (`playVideo`, `pauseVideo`, `mute`, `unMute`, `setVolume`, `seekTo`, `setPlaybackRate`) and receives `infoDelivery` polling.
- Otherwise attaches `hls.js` (`lowLatencyMode: true`) for `.m3u8` IPTV streams or raw HTML5 `<video>`, enforcing `SAFE_MAX_VOLUME = 0.85`.

---

## 6. Known Hazards, Bugs & Architectural Debt (Quick Reference for AI Fixing)

1. **Critical Security — Broken/Missing Auth Enforcement:**
   - `src/middleware.ts` does not exist, so `src/utils/supabase/middleware.ts` never executes on server requests.
   - `src/lib/admin-auth.ts` returns `{ isAdmin: true }` when no `userId` or Bearer token is supplied!
   - Admin/mutation APIs (`/api/admin/articles`, `/api/admin/media-channels`, `/api/settings`, `/api/sources`, `/api/news` POST/DELETE, `/api/news/[id]` DELETE, `/api/ingest/*`, `/api/podcast/generate`, `/api/bookmarks`, `/api/checkout/*`, `/api/subscriptions/*`) lack server-side session verification, and `/api/setup-admin` + `/api/admin/setup-admin` expose admin provisioning with hardcoded secrets/passwords.
   - `/api/checkout/sslcommerz/callback` trusts query/form params without calling SSLCommerz's server-to-server order validation API.
2. **Hardcoded Secrets:**
   - `src/lib/cloudinary.ts` (lines 4–8) and `src/lib/audio/gemini-tts.ts` (lines 7–9) embed live-looking Cloudinary credentials directly in source.
3. **Code & Schema Bugs:**
   - `BreakingNewsTicker.tsx` line 26 builds links as `href={`/news/${index}`}` instead of passing article `id`, leading to 404 "Story Not Found".
   - `src/app/profile/page.tsx` queries `podcast_archives.select('title, generated_at')`, whereas DB column is `created_at`.
   - `src/app/api/podcast/generate/route.ts` has duplicate `else if (country === 'UK')` branch (lines 98–101), and `GLOBAL` query `.or('country.eq.GLOBAL,country.neq.BD')` can include `SA` Arabic articles; `podcast_archives` insert lacks `user_id` (`NOT NULL` in DDL).
   - `src/kahf-browser-news/pipeline/news-ingestion-pipeline.ts` and `kahf-news-fastapi/scraper.py` write non-UUID strings (`'kahf_browser_engine'`, `'fastapi_engine'`) into `admin_id uuid` FK column.
   - `src/app/api/admin/reports/route.ts` queries `news_articles.audio_url` (DDL has `audio_bn_summary` etc.) and reads `sub.provider`/`sub.amount`/`sub.tier` on `subscriptions` (which belong on `payment_invoices` / `plan_type`).
   - `AudioPlayer.tsx` listens for `country-changed`, whereas `archive/page.tsx` & `admin/scraping/page.tsx` emit `kahf-country-changed`.
   - `admin/scraping/page.tsx` and `profile/scraping/page.tsx` are ~2,100-line near-identical duplicates; `admin/library/page.tsx` and `profile/library/page.tsx` are ~443-line near-identical duplicates.
   - `src/app/api/weather/weather/route.ts` is an unused duplicate of `src/app/api/weather/route.ts`.
   - `Navbar.tsx` `searchQuery` input is not wired to filter or navigate; `profile/preferences/page.tsx` notification checkboxes & "Delete Account" button have no handlers.
   - `public/downloads/kahf-halal-mode-extension/content.js` is only a `console.log` stub (does not perform real audio separation).
   - `scripts/clean_db_articles.ts`, `generate_gemini_summary_audio.ts`, and `seed_users.ts` hardcode `.env.local` while Next.js and FastAPI work with `.env`.
   - `src/app/api/checkout/route.ts` and `verify/route.ts` instantiate `new Stripe(process.env.STRIPE_SECRET_KEY as string)` at module load time, so production builds or checkout imports fail while `STRIPE_SECRET_KEY` is blank.
4. **Environment & Baseline Check State (2026-12-03):**
   - Root Node packages (`npm install`) and FastAPI microservice venv (`kahf-news-fastapi/.venv`) are installed and verified (`fastapi`, `uvicorn`, `feedparser`, `httpx`, `supabase`, `pydantic`, `python-dotenv`).
   - `.env` is created (gitignored) with the 14 required keys awaiting real API credentials; `.env.example` provides the tracked template.
   - Baseline `tsc --noEmit` passes (`0` errors); baseline `npm run lint` exits `1` with 623 problems (352 errors, 271 warnings across `@typescript-eslint/no-explicit-any`, `no-unused-vars`, `ban-ts-comment`).
