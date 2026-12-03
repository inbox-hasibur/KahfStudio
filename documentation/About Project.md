# KahfStudio (Khobor AI & Media) — About Project, Tech Stack & Architecture

## 1. Origin of the Idea (Why & How KahfStudio Came About)

In Bangladesh and across busy urban communities, staying informed daily is surprisingly difficult:
- **Screen-Locked Consumption:** Commuters walking to offices, riding buses, or stuck in Dhaka traffic cannot safely or comfortably read long web news articles on mobile screens.
- **Information Overload & Noise:** Traditional news portals clutter stories with ads, clickbait headlines, popups, navigation noise, and sensationalized or inappropriate celebrity gossip.
- **Critical Utility Blindspots:** Missing a sudden roadblock, transport disruption, rainstorm, or holiday alert can derail an entire workday.
- **Unethical / Non-Halal Media Friction:** Faith-conscious users struggle to find news and video platforms free from vulgar gossip or background instrumental music.
- **Startpage Ingestion Fragility:** For **Kahf Browser**'s startpage/new-tab news widget, direct site crawling frequently breaks due to Cloudflare/WAF datacenter blocks, malformed RSS XML, HTML entities, and missing OpenGraph thumbnails.

**KahfStudio** started as **KahfNews**—an audio-first, AI "Editor-in-Chief" built specifically for busy Bangladeshi commuters—and evolved into a multi-region (`BD`, `GLOBAL`, `UK`, `SA`), multilingual (`bn`, `en`, `ar`) news intelligence, daily AI podcast, live IPTV media streaming, and decoupled Kahf Browser news-engine platform.

---

## 2. Core Problems & How KahfStudio Solves Them

| Core Problem | KahfStudio Solution |
| :--- | :--- |
| **Unsafe / tiring reading while commuting** | **Audio-First Briefings & Daily AI Podcast:** Every top Bengali story gets a pre-synthesized 24 kHz neural audio summary (`Gemini 3.1 Flash TTS` -> WAV on Cloudinary CDN), while global/live-stream articles play instantly via Device Native WebSpeech + Google TTS fallback (`/api/audio/tts`). |
| **Clickbait, clutter & non-halal content** | **Two-Pass AI Halal Gatekeeper & Local Noise Sanitizer:** Algorithmic regex filtering strips menus/affiliate spam with 0 tokens, Gemini evaluates candidate titles for importance and Halal/family-friendly suitability, and `cleaner.ts` strips ads, related-news blocks, and HTML/RSS noise. |
| **Scraper failures behind Cloudflare/WAF** | **Jina-First 3-Tier Universal Extractor:** `universal-extractor.ts` prioritizes Jina AI Reader Proxy (`r.jina.ai`), falling back to Schema.org JSON-LD (`NewsArticle`) and Cheerio DOM extraction, plus smart `<head>` RSS auto-discovery and 768 KB streamed `og:image` enrichment. |
| **Missing weather/commute context** | **Ambient Daily Podcast Pipeline (`/api/podcast/generate` & `/api/weather`):** Combines OpenWeatherMap data, dynamic umbrella advisories (rain/drizzle/heat >= 33°C), Gemini Search Grounding traffic context, and top daily stories into regional audio bulletins. |
| **Fragmented news feed for Kahf Browser** | **Decoupled Startpage Engine & FastAPI Microservice:** `src/kahf-browser-news/` (exposed via `/api/kahfnews`) and standalone Python `kahf-news-fastapi/` deliver zero-token, schema-compatible `cards` JSON feeds with smart freshness-decay ranking. |
| **Live TV & Halal media consumption** | **Unified IPTV & Video Player (`/media`) + Halal Mode Research:** Streams live BD & international news channels via HLS (`.m3u8`) and YouTube Live (`HlsVideoPlayer.tsx`), alongside `Natsep` open-source speech-separation datasets and a Chrome extension package (`/models`). |

---

## 3. Technology Stack

| Layer / Domain | Technologies & Libraries | Responsibility |
| :--- | :--- | :--- |
| **Frontend Framework** | Next.js `16.1.6` (App Router), React `19.2.3`, TypeScript `5` | SSR/Client hybrid web app, REST API routes, SSE streaming logs |
| **Styling & UI** | Tailwind CSS `4`, `tw-animate-css`, Radix UI (`radix-ui`), Lucide Icons, Framer Motion `11`, `next-themes` | Warm Silk light / Forest Charcoal dark theme, Bento Admin UI, glassmorphic dock, responsive players |
| **Forms & Validation** | `react-hook-form`, `zod`, `@hookform/resolvers` | Login & registration schema validation |
| **Database & Auth** | Supabase (`@supabase/supabase-js`, `@supabase/ssr`), PostgreSQL | Auth sessions, `profiles`, `news_articles`, `scraping_sources`, `system_settings`, `podcast_archives`, `media_channels`, `saved_articles`, `subscriptions`, `payment_invoices`, `vod_library`, `scraping_logs` |
| **Background Jobs & Scheduling** | Inngest `4.13`, Vercel Cron (`vercel.json`), GitHub Actions (`.github/workflows/scheduled-pipeline.yml`) | Multi-region scheduled ingestion & podcast generation (`01:00`, `07:00`, `14:00` UTC), async URL ingestion (`app/process-article`) |
| **Scraping & Extraction** | Jina AI Reader (`r.jina.ai`), `axios`, `cheerio`, `rss-parser`, `duck-duck-scrape`, `@mozilla/readability`, `jsdom`, `puppeteer` | RSS/Atom XML parsing, smart feed discovery, 768 KB `<head>` truncation, JSON-LD & DOM extraction, local markdown sanitization |
| **AI News Engine** | Google Gemini (`@google/generative-ai` — `gemini-3.6-flash`, `gemini-2.5-flash`, `gemini-2.5-flash-lite`) | Pass 1 batch headline gatekeeper & scoring; Pass 2 single-prompt Bengali/English/Arabic translation, full body preservation, summary, category & Halal check; key rotation |
| **TTS Audio Engine** | Gemini 3.1 Flash TTS (`gemini-3.1-flash-tts-preview` / `gemini-2.5-flash-preview-tts`), Web Speech API (`speechSynthesis`), `google-tts-api`, `howler` | 18-40 word chunked 24 kHz 16-bit mono PCM -> 44-byte WAV stitching (`pcmToWav`), instant browser TTS, Google Translate TTS stream fallback |
| **Audio CDN Storage** | Cloudinary (`cloudinary`, `streamifier`) | Persistent HTTPS hosting for `news_audios/` and `podcasts/` WAV files |
| **Media & IPTV Streaming** | `hls.js`, YouTube IFrame API, custom `HlsVideoPlayer` | HLS `.m3u8` adaptive playback + YouTube Live/VOD unified controls |
| **Weather & Traffic** | OpenWeatherMap API, Gemini `googleSearchRetrieval` | City temperature/conditions, umbrella advisory, Dhaka traffic grounding |
| **Payments & Billing** | Stripe (`stripe`, `@stripe/stripe-js`), SSLCommerz PGW | USD global checkout, BDT local checkout (weekly/monthly/yearly), 7-day trial, recurring cancel/reactivate, printable invoices |
| **Browser API Microservice** | Python `3.12`, FastAPI `>=0.110`, Uvicorn, `feedparser`, `httpx`, `supabase`, `pydantic`, Docker | Standalone lightweight RSS crawler & `/api/kahfnews` feed service (`kahf-news-fastapi/`) |

---

## 4. System Architecture

### 4.1 High-Level Platform Architecture

```text
+-----------------------------------------------------------------------------------+
|                                  CLIENTS & CONSUMERS                              |
|  Next.js Web App (/, /media, /archive, /news/[id], /models, /profile, /admin)     |
|  Kahf Browser Startpage (GET /api/kahfnews)   |   Chrome Extension (Halal Mode)    |
+-----------------------------------------------------------------------------------+
                 |                                      |
                 v                                      v
+-----------------------------------+    +------------------------------------------+
|     Next.js 16 App & API Layer    |    |  Standalone FastAPI Service (Optional)   |
|  - /api/news, /api/news/[id]      |    |  kahf-news-fastapi/ (Port 8000 / Docker) |
|  - /api/ingest/trigger-rss (SSE)  |    |  - GET /api/kahfnews                     |
|  - /api/ingest/direct -> Inngest  |    |  - POST /api/scrape (feedparser + httpx) |
|  - /api/podcast/generate          |    +------------------------------------------+
|  - /api/audio/tts, /api/weather   |                   |
|  - /api/iptv, /api/yt-stream      |                   |
|  - /api/checkout/*, /api/admin/*  |                   |
|  - /api/kahfnews (Browser Feed)   |                   |
+-----------------------------------+                   |
                 |                                      |
                 +------------------+-------------------+
                                    |
                                    v
+-----------------------------------------------------------------------------------+
|                        PERSISTENCE, AI & EXTERNAL SERVICES                        |
|  Supabase PostgreSQL + Auth   |   Google Gemini Flash & 3.1 TTS   |  Cloudinary   |
|  Jina AI Reader Proxy         |   OpenWeatherMap                  |  Stripe / SSL |
+-----------------------------------------------------------------------------------+
```

### 4.2 End-to-End News & Audio Pipeline

```mermaid
flowchart TD
    classDef triggerStyle fill:#1F2937,stroke:#374151,stroke-width:2px,color:#F9FAFB;
    classDef sourceStyle fill:#0F5132,stroke:#0A3622,stroke-width:2px,color:#FFFFFF;
    classDef ingestStyle fill:#0D3B66,stroke:#09233A,stroke-width:2px,color:#FFFFFF;
    classDef dedupStyle fill:#3D5A80,stroke:#293241,stroke-width:2px,color:#FFFFFF;
    classDef aiGateStyle fill:#6A0572,stroke:#400247,stroke-width:2px,color:#FFFFFF;
    classDef dropStyle fill:#9D0208,stroke:#6A040F,stroke-width:2px,color:#FFFFFF;
    classDef scrapStyle fill:#0077B6,stroke:#023E8A,stroke-width:2px,color:#FFFFFF;
    classDef aiSynthStyle fill:#5A189A,stroke:#3C096C,stroke-width:2px,color:#FFFFFF;
    classDef dbStyle fill:#144552,stroke:#0B252C,stroke-width:2px,color:#FFFFFF;
    classDef ttsStyle fill:#B5179E,stroke:#7209B7,stroke-width:2px,color:#FFFFFF;
    classDef cdnStyle fill:#E76F51,stroke:#D62828,stroke-width:2px,color:#FFFFFF;
    classDef clientStyle fill:#2B9348,stroke:#007F5F,stroke-width:2px,color:#FFFFFF;

    subgraph L1 [" Layer 1: Triggers & Multi-Source Discovery "]
        Cron["Scheduled Cron<br/>(Vercel / GitHub Actions / Inngest)"]:::triggerStyle
        AdminManual["Admin Batch Trigger<br/>(/admin/scraping SSE)"]:::triggerStyle
        AdminDirect["Direct URL Ingestion<br/>(/api/ingest/direct)"]:::triggerStyle
        AdminDB[("Supabase scraping_sources<br/>(BD, GLOBAL, UK, SA)")]:::sourceStyle
        RSS["RSS / Atom Parser + Smart Discovery"]:::ingestStyle
        JinaLinks["Jina / Cheerio HTML Link Discovery"]:::ingestStyle
        DDG["DuckDuckGo Search ('site:')"]:::ingestStyle
    end

    Cron --> AdminDB
    AdminManual --> AdminDB
    AdminDB --> RSS
    RSS -->|Fallback| JinaLinks
    AdminDB --> DDG

    Aggregator["Candidate Validator & 14-Day URL/Headline Dedup"]:::dedupStyle
    RSS --> Aggregator
    JinaLinks --> Aggregator
    DDG --> Aggregator
    AdminDirect -->|Bypass Discovery| JinaScraper

    subgraph L2 [" Layer 2: Two-Track Gatekeeper "]
        GeminiGate{"Gemini Flash Pass 1<br/>(Halal & Importance Rank)"}:::aiGateStyle
        Drop["Drop Junk / Non-Halal"]:::dropStyle
        Track2["Track 2: Live Stream Bulk Insert<br/>(Zero AI Tokens + 768KB og:image)"]:::dedupStyle
    end

    Aggregator --> GeminiGate
    GeminiGate -->|Rejected| Drop
    GeminiGate -->|Remaining Approved| Track2

    subgraph L3 [" Layer 3: Universal Deep Extraction "]
        JinaScraper["Tier 1: Jina AI Proxy (r.jina.ai)<br/>Tier 2: JSON-LD / Cheerio"]:::scrapStyle
        Cleaner["Local Noise Sanitizer (cleaner.ts)"]:::scrapStyle
    end

    GeminiGate -->|Top N Selected| JinaScraper
    JinaScraper --> Cleaner

    subgraph L4 [" Layer 4: Unified AI Synthesis & DB Save "]
        GeminiSynth["Gemini Flash Pass 2<br/>(Headline, Unabridged Body, 4-5 Line Summary, Score, Halal)"]:::aiSynthStyle
        SupabaseDB[("Supabase news_articles<br/>(published / draft)")]:::dbStyle
    end

    Cleaner --> GeminiSynth
    GeminiSynth -->|Early DB Save| SupabaseDB
    Track2 --> SupabaseDB

    subgraph L5 [" Layer 5: Chunked TTS & CDN "]
        Chunker["Sentence Chunker (<=40 words/chunk)"]:::ttsStyle
        GeminiTTS["Gemini 3.1 Flash TTS (24kHz PCM)"]:::ttsStyle
        WavStitch["pcmToWav (44-byte WAV Header)"]:::ttsStyle
        CloudinaryCDN["Cloudinary CDN (news_audios/ & podcasts/)"]:::cdnStyle
    end

    GeminiSynth -->|BD Articles Only| Chunker
    Chunker --> GeminiTTS
    GeminiTTS --> WavStitch
    WavStitch --> CloudinaryCDN
    CloudinaryCDN -->|Update audio_bn_summary| SupabaseDB

    subgraph L6 [" Layer 6: Client Delivery "]
        Frontend["Next.js Web App + AudioPlayer<br/>(Smart Rank + WebSpeech Fallback)"]:::clientStyle
        DailyPodcast["Daily AI Podcast (/api/podcast/generate)<br/>(OpenWeather + Top 4 Stories)"]:::clientStyle
        BrowserAPI["Kahf Browser Feed (/api/kahfnews)"]:::clientStyle
    end

    SupabaseDB --> Frontend
    CloudinaryCDN -.-> Frontend
    SupabaseDB --> DailyPodcast
    CloudinaryCDN -.-> DailyPodcast
    SupabaseDB --> BrowserAPI
```

---

## 5. Detailed Pipeline & Subsystem Mechanics

### Phase 1: Multi-Trigger Ingestion & Smart Discovery
1. **Scheduled Cron (`/api/cron/pipeline`):** Triggered 3x daily (`0 1 * * *`, `0 7 * * *`, `0 14 * * *` UTC via Vercel Cron and GitHub Actions). Reads automation defaults and schedule toggles from `system_settings`, then fans out to `/api/ingest/trigger-rss` and `/api/podcast/generate` per configured region (`BD`, `GLOBAL`, `UK`, `SA`).
2. **Admin/Premium Streaming Trigger (`/api/ingest/trigger-rss`):** Streams real-time Server-Sent Events (SSE) progress logs in 2-article chunks to respect Vercel's 60-second execution limit.
3. **Direct Single-URL & DDG Workers (`/api/ingest/direct` + `/api/inngest`):** Enqueues `app/process-article` in Inngest alongside scheduled `scrape-rss` (hourly) and `scrape-ddg` (daily midnight) background functions.
4. **Resilient Feed Discovery & Deduplication:** Attempts `rss-parser` -> raw XML entity repair -> `<head>` `<link rel="alternate">` / common path discovery (`rss-discovery.ts`) -> Jina/Cheerio link scraping. Validates headlines via `isValidArticleCandidate` and deduplicates against the last 14 days of normalized URLs (stripping UTM/tracking params) and normalized headlines.

### Phase 2: Dual-Track AI Pre-Filter & Halal Gatekeeper
- Candidate pool (round-robin interleaved across regions when `country=All`) is sent in batch (up to 70 titles) to Gemini Flash (`gemini-3.6-flash` -> `gemini-2.5-flash` -> `gemini-2.5-flash-lite`).
- **Track 1 (Top `targetLimit` stories):** Undergo deep extraction, full-body AI synthesis/translation, and Bengali Gemini TTS generation.
- **Track 2 (Remaining approved candidates):** Enriched with lightweight 768 KB `<head>` `og:image` fetches (`enrichRssItemsWithOgImage`) and bulk-inserted into `news_articles` using **zero Gemini synthesis tokens** to power the Live RSS Stream.

### Phase 3: Universal Extraction & Local Noise Sanitizer
- **Tier 1 (`universal-extractor.ts`):** `https://r.jina.ai/<url>` renders JS-heavy or WAF-protected portals into markdown and extracts lead non-logo images (falling back to a 128 KB `Range` request for `og:image`).
- **Tier 2:** Direct HTML download parsed via Schema.org JSON-LD (`NewsArticle`, `Article`, `BlogPosting`, `ReportageNewsArticle`) and Cheerio article selectors.
- **Local Sanitizer (`cleaner.ts`):** Decodes multi-pass HTML entities (`decodeHtmlEntities`), strips Jina metadata headers, cuts off comments/footer/related-news boundaries (`SECTION_CUTOFF_PATTERNS`), and removes BD portal navbar fragments.

### Phase 4: Unified AI Synthesis & Language Protection
- A single structured JSON Gemini call generates `clean_headline`, unabridged `clean_content`, 4–5 sentence `ai_summary`, `importance_score` (1–100), `detected_category`, and `is_halal_and_family_friendly`.
- **Script Protection:** Verifies Bengali (`\u0980-\u09FF`) or Arabic (`\u0600-\u06FF`) presence for `BD`/`SA` targets, triggering an emergency Gemini translation pass if needed so foreign text never leaks into regional feeds.
- **Instant DB Persistence:** Saves `published` (when `auto_approve_news === 'true'`) or `draft` before audio upload finishes. On-demand enrichment in `/api/news/[id]` also expands short RSS snippets when opened.

### Phase 5: Chunked Gemini 3.1 Flash TTS & Client Audio Routing
- **Server TTS (`gemini-tts.ts`):** Splits text into safe chunks (`<=40` words in `generateSeamlessGeminiAudio`), rotates across admin Gemini keys with a 14s abort timeout per key (`gemini-3.1-flash-tts-preview` -> `gemini-2.5-flash-preview-tts`), stitches raw 24 kHz 16-bit mono PCM chunks with a 44-byte RIFF/WAV header (`pcmToWav`), and streams to Cloudinary (`news_audios/` or `podcasts/`).
- **Client Audio (`AudioPlayer.tsx`):** Plays Cloudinary WAV/MP3 for Daily Podcasts or when selected in `AudioSettingsModal`, uses zero-latency chunked browser `window.speechSynthesis` (with `MediaSession` lockscreen/earbud controls) for instant playback, and seamlessly falls back to `/api/audio/tts` (`google-tts-api` MP3 proxy) if the user's device lacks a voice for `bn`/`ar`/`en`.

### Phase 6: Decoupled Kahf Browser Engine & FastAPI Microservice
- **`src/kahf-browser-news/`:** Self-contained TypeScript module (`sources`, `filters`, `crawler`, `pipeline`, `scheduler`, `feed`) powering `GET /api/kahfnews` with Kahf Browser PostgreSQL `cards`-compatible responses and smart freshness-decay ranking: `rank = (importance + audioBonus) - (ageHours * 2.5)`.
- **`kahf-news-fastapi/`:** Drop-in Python 3.12 FastAPI + Docker microservice mirroring the same zero-token validator, async `httpx`/`feedparser` scraper, and Supabase `cards` endpoint with Swagger UI at `/docs`.
