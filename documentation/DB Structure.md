# KahfStudio — DB Structure & Schema Documentation

This document describes the Supabase PostgreSQL database architecture used across KahfStudio (Next.js app, Inngest background workers, Kahf Browser news engine, and Python FastAPI microservice).

---

## Part 1: Entity Relationship Overview

```text
+-------------------+           +-----------------------+           +----------------------+
|     profiles      | 1 ----- N |     news_articles     | 1 ----- N |   podcast_archives   |
| (Users & Admins)  |           | (News & AI Summaries) |           +----------------------+
+-------------------+           +-----------------------+
   |             |                          |
   | 1           | 1                        | 1
   |             |                          |
   v N           v N                        v N
+-------------+ +------------------+     +------------------+
|subscriptions| | payment_invoices |     |  saved_articles  |
+-------------+ +------------------+     +------------------+

Standalone Operational & Media Tables:
- system_settings   : Runtime flags, prompts, schedules, and global Gemini API key pools
- scraping_sources  : RSS/Atom and DDG target feeds partitioned by country (BD, GLOBAL, UK, SA)
- scraping_logs     : Execution/traceback logs for background scraping jobs
- media_channels    : Live IPTV (.m3u8) channels and YouTube news video catalogue
- vod_library       : Curated VOD entries reserved for Halal Mode background music removal
```

---

## Part 2: Detailed Table Specifications

### 1. `profiles`
Linked 1:1 to Supabase Auth (`auth.users`).
- **PK:** `id` (`uuid`, FK -> `auth.users.id`)
- **Columns:** `full_name` (`text`), `avatar_url` (`text`), `role` (`text`, default `'user'`), `tier` (`text`, default `'free'`), `interests` (`ARRAY`), `gemini_api_key` (`text`, BYOK key), `created_at` (`timestamptz`, required).

### 2. `news_articles`
Core news storage for both Track 1 AI-synthesized stories and Track 2 Live RSS Stream articles.
- **PK:** `id` (`uuid`, default `gen_random_uuid()`)
- **FKs:** `admin_id` -> `profiles(id)`, `user_id` -> `profiles(id)`
- **Columns:** `headline` (`text`, required), `raw_content` (`text`, required), `ai_summary` (`text`), `status` (`text`, default `'draft'` — `'draft' | 'published' | 'archived'`), `original_url` (`text`), `source` (`text`), `published_at` (`timestamptz`, required), `created_at` (`timestamptz`, default `now()`), `image_url` (`text`), `category` (`text`, default `'General'`), `audio_bn_summary` (`text`), `audio_bn_full` (`text`), `audio_en_summary` (`text`), `audio_en_full` (`text`), `importance_score` (`integer`, default `50`), `country` (`text`, default `'BD'`), `is_personalized` (`boolean`, default `false`).

### 3. `scraping_sources`
Managed RSS/Atom and DDG scraping registry.
- **PK:** `id` (`uuid`), **FK:** `user_id` -> `profiles(id)`
- **Columns:** `name` (`text`), `url` (`text`), `category` (`text`), `is_active` (`boolean`, default `true`), `country` (`text`, default `'BD'`), `created_at` (`timestamptz`).

### 4. `system_settings`
Key-value store for automation toggles, schedule configs, prompts, and Gemini key rotation pools.
- **PK:** `id` (`uuid`), **Unique:** `setting_key` (`text`)
- **Columns:** `setting_key` (`text`), `setting_value` (`text`), `description` (`text`), `updated_at` (`timestamptz`).
- **Known Keys Used in Code:** `auto_approve_news`, `global_gemini_api_keys`, `evaluator_prompt`, `synthesizer_prompt`, `automation_default_limit`, `automation_default_category`, `automation_default_country`, `scraping_schedule_enabled`, `scraping_frequency`, `scraping_daily_count`, `scraping_times`, `scraping_weekly_days`, `podcast_schedule_enabled`, `podcast_frequency`, `podcast_daily_count`, `podcast_times`, `podcast_weekly_days`.

### 5. `podcast_archives`
Stores generated regional Daily AI Podcast bulletins.
- **PK:** `id` (`uuid`), **FKs:** `user_id` -> `profiles(id)`, `news_id` -> `news_articles(id)`
- **Columns:** `archive_type` (`text` — e.g. `daily_bulletin_bd`, `daily_bulletin_global`, `daily_bulletin_uk`, `daily_bulletin_sa`), `title` (`text`), `audio_url` (`text`), `duration` (`integer`, seconds), `created_at` (`timestamptz`).

### 6. `subscriptions` & `payment_invoices`
Subscription lifecycle and transaction records for Stripe, SSLCommerz, 7-day trials, and manual admin overrides.
- **`subscriptions`:** `id` (`uuid`), `user_id` (`uuid` FK -> `profiles(id)`), `plan_type` (`text`), `status` (`text` — `'active' | 'trialing' | 'cancelled' | 'expired'`), `valid_until` (`timestamptz`), `created_at` (`timestamptz`).
- **`payment_invoices`:** `id` (`uuid`), `user_id` (`uuid` FK -> `profiles(id)`), `subscription_id` (`uuid` FK -> `subscriptions(id)`), `transaction_id` (`text`), `amount` (`double precision`), `status` (`text`), `payment_provider` (`text`), `created_at` (`timestamptz`).

### 7. `media_channels`
IPTV and YouTube video news catalog for `/media`.
- **PK:** `id` (`uuid`)
- **Columns:** `title`, `url`, `thumbnail`, `category`, `duration`, `description`, `type` (`'iptv' | 'video'`), `stream_type` (`'youtube' | 'hls' | 'iptv'`), `country` (`'BD' | 'GLOBAL' | ...`), `is_active` (`boolean`), `created_at` (`timestamptz`).

### 8. `vod_library`
Reserved table for Halal Mode music-removed VOD assets.
- **PK:** `id` (`uuid`), **FK:** `admin_id` -> `profiles(id)`
- **Columns:** `title`, `original_video_url`, `clean_audio_url`, `processing_status` (`'pending' | 'completed' | 'failed'`), `created_at`.

### 9. `saved_articles`
User bookmark join table.
- **PK:** `id` (`uuid`), **FKs:** `user_id` -> `profiles(id)`, `news_id` -> `news_articles(id)`, `created_at`.

### 10. `scraping_logs`
System log storage (`id`, `message`, `created_at`).

---

## Part 3: Authoritative Supabase PostgreSQL DDL

```sql
-- WARNING: This schema is for context/reference and reflects the live Supabase DDL snapshot.

CREATE TABLE public.profiles (
  id uuid NOT NULL,
  full_name text,
  role text DEFAULT 'user'::text,
  tier text DEFAULT 'free'::text,
  interests ARRAY,
  gemini_api_key text,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  avatar_url text,
  CONSTRAINT profiles_pkey PRIMARY KEY (id),
  CONSTRAINT profiles_id_fkey FOREIGN KEY (id) REFERENCES auth.users(id)
);

CREATE TABLE public.subscriptions (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL,
  plan_type text NOT NULL,
  status text NOT NULL,
  valid_until timestamp with time zone NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT subscriptions_pkey PRIMARY KEY (id),
  CONSTRAINT subscriptions_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.profiles(id)
);

CREATE TABLE public.payment_invoices (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL,
  subscription_id uuid,
  transaction_id text NOT NULL,
  amount double precision NOT NULL,
  status text NOT NULL,
  payment_provider text NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT payment_invoices_pkey PRIMARY KEY (id),
  CONSTRAINT payment_invoices_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.profiles(id),
  CONSTRAINT payment_invoices_subscription_id_fkey FOREIGN KEY (subscription_id) REFERENCES public.subscriptions(id)
);

CREATE TABLE public.news_articles (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  admin_id uuid,
  headline text NOT NULL,
  raw_content text NOT NULL,
  ai_summary text,
  status text NOT NULL DEFAULT 'draft'::text,
  original_url text,
  source text,
  published_at timestamp with time zone NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  user_id uuid,
  is_personalized boolean DEFAULT false,
  image_url text,
  category text DEFAULT 'General'::text,
  audio_en_full text,
  audio_en_summary text,
  audio_bn_full text,
  audio_bn_summary text,
  importance_score integer DEFAULT 50,
  country text DEFAULT 'BD'::text,
  CONSTRAINT news_articles_pkey PRIMARY KEY (id),
  CONSTRAINT news_articles_admin_id_fkey FOREIGN KEY (admin_id) REFERENCES public.profiles(id),
  CONSTRAINT news_articles_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.profiles(id)
);

CREATE TABLE public.podcast_archives (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL,
  news_id uuid,
  archive_type text NOT NULL,
  title text NOT NULL,
  audio_url text NOT NULL,
  duration integer NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT podcast_archives_pkey PRIMARY KEY (id),
  CONSTRAINT podcast_archives_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.profiles(id),
  CONSTRAINT podcast_archives_news_id_fkey FOREIGN KEY (news_id) REFERENCES public.news_articles(id)
);

CREATE TABLE public.vod_library (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  admin_id uuid,
  title text NOT NULL,
  original_video_url text NOT NULL,
  clean_audio_url text,
  processing_status text NOT NULL DEFAULT 'pending'::text,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT vod_library_pkey PRIMARY KEY (id),
  CONSTRAINT vod_library_admin_id_fkey FOREIGN KEY (admin_id) REFERENCES public.profiles(id)
);

CREATE TABLE public.scraping_sources (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  name text NOT NULL,
  url text NOT NULL,
  category text,
  is_active boolean DEFAULT true,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  user_id uuid,
  country text DEFAULT 'BD'::text,
  CONSTRAINT scraping_sources_pkey PRIMARY KEY (id),
  CONSTRAINT scraping_sources_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.profiles(id)
);

CREATE TABLE public.system_settings (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  setting_key text NOT NULL UNIQUE,
  setting_value text NOT NULL,
  description text,
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT system_settings_pkey PRIMARY KEY (id)
);

CREATE TABLE public.media_channels (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  title text NOT NULL,
  url text NOT NULL,
  thumbnail text NOT NULL,
  category text,
  duration text,
  description text,
  created_at timestamp with time zone DEFAULT now(),
  type text DEFAULT 'iptv'::text,
  stream_type text DEFAULT 'youtube'::text,
  country text DEFAULT 'BD'::text,
  is_active boolean DEFAULT true,
  CONSTRAINT media_channels_pkey PRIMARY KEY (id)
);

CREATE TABLE public.scraping_logs (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  message text NOT NULL,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT scraping_logs_pkey PRIMARY KEY (id)
);

CREATE TABLE public.saved_articles (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL,
  news_id uuid NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT saved_articles_pkey PRIMARY KEY (id),
  CONSTRAINT saved_articles_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.profiles(id),
  CONSTRAINT saved_articles_news_id_fkey FOREIGN KEY (news_id) REFERENCES public.news_articles(id)
);
```

---

## Part 4: Schema vs. Codebase Audit Notes (Observed Discrepancies)

The following mismatches were observed when comparing the DDL above with active TypeScript/Python source files:

1. **`podcast_archives`:**
   - `/api/podcast/generate` attempts to insert `country` and `script` columns (and omits `user_id`, even though DDL marks `user_id uuid NOT NULL`), and `/api/news/[id]` reads `podcast.script` and `podcast.summary`.
   - `src/app/profile/page.tsx` queries `podcast_archives` using `generated_at` (`select('title, generated_at')`), while the DDL defines `created_at`.
2. **`news_articles`:**
   - `src/kahf-browser-news/pipeline/news-ingestion-pipeline.ts` sets `admin_id: 'kahf_browser_engine'` and `kahf-news-fastapi/scraper.py` sets `admin_id: 'fastapi_engine'`, which conflict with DDL `admin_id uuid REFERENCES public.profiles(id)` unless `admin_id` is nullable and omitted or converted to a valid UUID.
   - `src/app/api/admin/reports/route.ts` counts non-null `audio_url` on `news_articles`, whereas the DDL columns are `audio_bn_summary`, `audio_bn_full`, `audio_en_summary`, `audio_en_full`.
   - `src/app/api/news/route.ts` supports `stream_only=true` filtering `admin_id = 'rss_stream'`, whereas `trigger-rss` inserts Track 2 stream items with `admin_id: null`.
   - Frontend components reference `audio_ar_summary` / `audio_ar_full` for Arabic audio, which do not yet exist in `news_articles` DDL.
3. **`subscriptions` & `profiles`:**
   - `src/app/api/admin/reports/route.ts` and `export-csv/route.ts` read `sub.provider`, `sub.amount`, `sub.tier` on `subscriptions`, whereas `subscriptions` DDL only has `plan_type`, `status`, `valid_until`, and `payment_provider`/`amount` live on `payment_invoices`.
   - `src/app/api/bookmarks/route.ts` uses `upsert(..., { onConflict: 'user_id,news_id' })`, which requires a composite `UNIQUE (user_id, news_id)` constraint on `saved_articles` (absent in DDL).
   - `src/app/admin/users/[id]/page.tsx` reads `profile.email` and `src/app/profile/page.tsx` checks `subscription?.auto_renew`, neither of which are defined in the DDL.
   - `src/app/api/admin/setup-admin/route.ts` relies on `profiles` having an auth trigger or explicit upsert, while `src/app/api/setup-admin/route.ts` only creates the `auth.users` record without upserting `profiles`.
