# launching-the-gcr

**What it is:** a June 2026 cut of the Gulf Coast Radar public front end. It has four static pages (home, restaurants, things to do, business profile), about 80 page scripts and 25 stylesheets, prepared for Vercel.
**What it does:**
- It loads live business data from the `gcr-api-clean` API (`https://gcr-api-clean.vercel.app/api/gcr/*`) and maps it to the shape the older pages expect (`js/master-data-loader.js`).
- It renders a directory and travel guide for Orange Beach and Gulf Shores: search, a Leaflet map with a heatmap, weather and beach-flag widgets, favorites, reservations and calendar export, reviews, and an in-page AI assistant.

**Status:** a partial snapshot. Several data files that the pages load are missing (see Gaps and risks). It is superseded by [`gcr-unified`](https://github.com/CultureReset/gcr-unified), and nothing runs from it.

## Where it fits

Gulf Coast Radar (GCR) is the public visitor guide in A NEXT GENT. This repo is one of several GCR front-end generations. It takes the older "launching-GCR" page code and rewires it to the `gcr-api-clean` API (commit "wire all pages to GCR API live data", 2026-06-01). The current public site is `gcr-unified`.

## How it works

1. Each page loads a fixed list of scripts (see the `<script>` tags):
   - `index.html` loads Leaflet, the search, AI, weather, beach flag, notifications and recommendations scripts.
   - `restaurants.html` and `things-to-do.html` load `master-data-loader.js`, `business-hours.js`, `distance-service.js`, `favorites-manager.js`, the page script and the AI scripts.
   - `profile.html` also loads `cybercheck-integration.js`, `calendar.js`, `lead-manager.js`, `reviews-manager.js`, `business-concierge.js` and `photo-reviews.js`.
2. `js/master-data-loader.js` fetches entities from `gcr-api-clean` and builds `allBusinesses` and `businessesById`. `js/profile.js` fetches one entity from `/api/gcr/entity/:id`.
3. The AI assistant (`js/ai-config.js`, `ai-backend.js`, `ai-multi-agent.js`, `ai-assistant.js`, `tts-voice-manager.js`) is designed to call OpenAI from the browser. Since 2026-11-17 `ai-config.js` has an empty `apiKey`, so external AI is off until a server-side proxy exists.
4. The other scripts are feature modules from the older app. They are present, but not all are loaded by these four pages: AR hunt, blockchain, encryption, POS/Square/reservation integrations, rewards, phone auth, payments, social feed.

## What's inside

| Path | What it is |
| --- | --- |
| `index.html` | Home / directory page with map, search and widgets. |
| `restaurants.html`, `things-to-do.html` | Category listings fed by `master-data-loader.js`. |
| `profile.html` | Business profile page (entity from the API, calendar, reviews, leads, concierge). |
| `js/` (82 files) | Page logic and feature modules: data loading (`master-data-loader.js`, `data-loader.js`, `business-loader.js`, `sheet-loader.js`, `event-loader.js`), search, AI (`ai-*.js`), maps/distance, favorites, reservations, calendar, reviews, notifications, rewards, AR hunt, integrations (Square, POS, CyberCheck), plus test/sample data (`test_data.js`, `test_gcr_import.js`, `ar-hunt-sample-data.js`, `data_temp.js`) and `ai-config.example.js`. |
| `css/` (25 files) | Page and widget styles. |
| `data/restaurants-with-specials.json` | The only data file committed. |
| `.vscode/settings.json` | Editor settings. |
| `.gitignore` | Ignores `.DS_Store`. |

## Run / deploy

Serve the folder with any static server (for example `npx serve .` or `python3 -m http.server`). It is intended for Vercel as a static site, but there is no `vercel.json`. No build step and no env vars. The API base URL is hard-coded in `js/master-data-loader.js` and `js/profile.js`.

## Last month

- 2026-11-11: two docs commits wrote the README.
- 2026-11-17: "Remove hardcoded OpenAI API key from client AI config (#1)". `js/ai-config.js` now ships an empty key with a note to use a server-side proxy.
- Other remote branches: `chore/redact-leaked-credentials` and `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- **Committed secret in history:** an OpenAI API key was in `js/ai-config.js` before commit `4ddfa65` and is still in git history. Make sure it has been revoked.
- **Missing data files:** the pages load files that aren't in the repo, so those pages will throw 404s for them:
  - `data/data.js`
  - `data/services-and-attractions.js`
  - `data/beach-conditions.js`
  - `data/calendar-data.js`
  - `data/social-feed-data.js`
  - `data/business-ai-config.js`
- **AI disabled.** The AI assistant is off with no key, and the design (a browser-side OpenAI call) needs a server proxy that doesn't exist here.
- **Dead code.** Many scripts are unused leftovers from the larger app.
- **Superseded.** It is replaced by `gcr-unified` and overlaps with `launching-GCR` and `launching-gcr-json-load`.
