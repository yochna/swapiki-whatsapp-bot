# Swapiki

Swapiki is a free, India-focused hiring platform in public pilot.

Candidates can publish real projects plus a short recorded voice walkthrough. Recruiters and hiring teams read that proof themselves. The jobs board is public: every listing has its own page and can be read without an account.

## What Swapiki is — and is not

- **Public:** job listings, job pages, city hubs, role hubs and `/jobs/hubs` are readable without sign-in.
- **Gated:** candidate search, filters and match scoring unlock at 80% profile completion.
- **Free:** the pilot is free, with no card required.
- **No AI screening:** no AI scoring, ranking, auto-reject, or ATS/resume screening.
- **Voice clip:** a liveness check only. It is not a "verified" badge, identity check, background check, score, or transcription.

## Main pages

| Path | Purpose |
| --- | --- |
| `/` | Homepage and candidate proof flow |
| `/jobs` | Public jobs board |
| `/jobs/hubs` | Crawlable directory of city and role hubs |
| `/jobs/in/<city>` | City hub, only when there are enough live listings |
| `/jobs/role/<role>` | Role hub, only when there are enough live listings |
| `/jobs/<slug>` | Individual public job page with employer apply link |
| `/how-it-works`, `/for-recruiters`, `/about` | Static explainer pages |

Sitemaps: `/sitemap.xml` and `/sitemap-priority.xml`.

## Stack

- Static HTML/CSS/JS frontend
- Cloudflare Pages Functions for SSR pages, feeds, sitemaps and APIs
- Supabase/PostgREST for data
- Cloudflare Worker for email digest/nudge jobs
- Tailwind CSS + esbuild for asset builds

## Local development

```powershell
npm install
npm test
npm run build
```

`npm run build` rebuilds `dist/js/` and `dist/output.css` from `src/` and `js/`.

## Deployment

Deployment is done by the project owner from their own machine. The deploy script bumps a fresh UTC asset version before deploying so browsers pick up new files.

Secrets belong in the Cloudflare dashboard / Worker secrets. **Never commit `.env`, Wrangler account-cache files, tokens, or keys to this repository.** Use variable names only in documentation and code.

## Configuration docs

- `AUTH_SETUP.md` — sign-in setup
- `EMAIL_DIGEST_SETUP.md` — email digest configuration
- `STATS_SETUP.md` — stats configuration
- `TEST_ENV_SETUP.md` — test environment
- `supabase/JOBS_INGEST.md` — jobs ingest notes

## Tests

```powershell
npm test
```

The suite covers jobs board rendering, search/filter gating, hub thresholds, sitemap entries, SEO metadata, feed output, asset budgets, UX/trust behaviour and related Functions.

## Principles

1. Listings stay public.
2. Do not claim verification, AI screening, ranking, or transcription.
3. Do not promise traffic, rankings or capacity that has not been measured.
4. Treat runtime-dependent behaviour as unvalidated until observed with bounded evidence.
5. Keep secret values out of the repository.
