# Nuclear Fleet Monitor v2

Opportunity-intelligence dashboard tracking nuclear reactor licensing,
construction, the SMR pipeline, fabrication facilities, and refueling outages —
oriented around commercial opportunities for EnergySolutions and the sector.

Built with Vite + React + Tailwind. Deploys to Vercel as a static site with a
daily rebuild cron job.

---

## Quick start (local)

Requires Node.js 18 or newer.

```bash
npm install
npm run dev      # http://localhost:5173
```

Build and preview the production bundle:

```bash
npm run build    # validates data, then builds to dist/
npm run preview
```

---

## Deploying to Vercel

### Option A — CLI

```bash
npm i -g vercel
vercel           # first run: links/creates the project
vercel --prod    # production deploy
```

### Option B — Dashboard

1. Push this folder to a Git repo (GitHub/GitLab/Bitbucket).
2. In Vercel, "Add New Project" and import the repo.
3. Vercel auto-detects Vite. Framework preset: **Vite**. Build command:
   `npm run build`. Output directory: `dist`. Leave the rest default.
4. Deploy.

---

## How the "daily update" actually works — read this

This is a **static site**. Visitors load a pre-built page. A visitor opening
the site twice in one afternoon sees identical data. The page does **not**
fetch anything fresh on each load.

What updates daily is the *build*. Here is the chain:

```
Vercel Cron (vercel.json, 11:00 UTC)
        |
        v
GET /api/refresh   (api/refresh.js)
        |  POSTs to your Deploy Hook
        v
Vercel rebuilds the project
        |  npm run build runs:
        |    scripts/merge-data.js   (validates data, fails build if broken)
        |    vite build
        v
New deployment goes live
```

### The honest caveat

A deploy hook on its own just **rebuilds with the same committed data**. For
the rebuild to contain genuinely new content, `src/data/feed.json` has to
actually change. Right now `feed.json` is hand-seeded with current (May 2026)
data and `scripts/fetch-feeds.js` has **stubbed parsers** — see below.

So as shipped: the cron guarantees a daily rebuild, but the data only changes
when a human edits `feed.json` or `curated.json`. That is still a useful
state — it means the moment you update data and push, it is live — but it is
not yet "self-updating."

---

## The two data files

| File | Who writes it | Contains |
|------|---------------|----------|
| `src/data/curated.json` | **Humans only.** Never touched by automation. | Opportunity tiers, dollar estimates, reasoning, reactor descriptions, fleet stats, map points. |
| `src/data/feed.json` | **Machine** (`fetch-feeds.js`), seeded by hand for now. | Alerts feed, NRC timeline, outage table, ticker. |

This split is deliberate. Scraped facts (a docket was filed) can be automated.
Judgment calls (this is a $6B Tier-1 opportunity) should not be — an
auto-generated dollar figure would be untrustworthy. The build imports both
and the app merges them in `src/data/index.js`.

To update content today: edit the relevant JSON file, commit, push. Vercel
rebuilds automatically.

---

## Wiring real data (making it truly self-updating)

`scripts/fetch-feeds.js` already has the real source URLs (NRC ADAMS, EIA
outages, CNSC RSS, World Nuclear News RSS) and a safe fallback: if a parser
isn't written yet, it keeps the existing seeded data and only bumps the
timestamp. The parsers themselves are stubbed with `TODO` markers.

To go fully automated, two clean options:

**Option 1 — fetch during the build (simplest).**
Change the build script in `package.json` to:

```json
"build": "node scripts/fetch-feeds.js && node scripts/merge-data.js && vite build"
```

Now every rebuild (including the daily cron-triggered one) re-fetches sources
first. No commit needed. Downside: a slow/broken source slows the build, but
the fallback keeps it from breaking.

**Option 2 — fetch on a schedule and commit.**
Run `fetch-feeds.js` in a GitHub Action on a cron, commit the updated
`feed.json`, which triggers a Vercel deploy. Keeps an audit trail of what
changed each day.

Either way you must first fill in the parsers in `fetch-feeds.js`
(`parseEiaOutages`, `parseNrcAdams`, `parseRss`). Each is a focused task —
the comments in that file describe the expected output shape and, for ADAMS,
the recommended search terms.

---

## Cron setup (one-time, in Vercel)

1. Project Settings -> Git -> **Deploy Hooks** -> create one (any name,
   branch `main`). Copy the URL.
2. Project Settings -> Environment Variables -> add `DEPLOY_HOOK_URL` with
   that URL.
3. (Recommended) add `CRON_SECRET` with any random string. Vercel sends it as
   a Bearer token; `/api/refresh` rejects calls without it.
4. The schedule lives in `vercel.json` (`0 11 * * *` = 11:00 UTC daily).
   Adjust if you want a different time. Note: Vercel's Hobby plan allows a
   limited number of cron invocations — daily is fine; a Pro plan removes the
   limit.

Test the endpoint manually after deploy:

```bash
curl -H "Authorization: Bearer YOUR_CRON_SECRET" https://YOUR-SITE.vercel.app/api/refresh
```

---

## Project structure

```
nuclear-dashboard/
  index.html              Vite entry
  vercel.json             cron schedule
  package.json
  vite.config.js
  tailwind.config.js
  postcss.config.js
  api/
    refresh.js            serverless fn — cron hits this daily
  scripts/
    fetch-feeds.js        regenerates feed.json from public sources (stubs)
    merge-data.js         validates data at build time; fails build if broken
  src/
    main.jsx
    App.jsx
    index.css
    data/
      curated.json        human-authored analysis
      feed.json           machine-generated feed (seeded)
      index.js            merges the two for the app
    components/
      primitives.jsx      Card, Tag, StatusStrip, SectionHead
      Header.jsx          header + ticker + freshness label
      Nav.jsx             hero stats + sticky section nav
      OpportunitySection.jsx
      Charts.jsx
      ProjectMap.jsx
      Sections.jsx        alerts, card grids, factories, timeline, outages, footer
```

---

## Data accuracy notes

- Opportunity **dollar values are top-down estimates** from public capital-cost
  guidance × unit count. They are planning-grade, not bid-grade.
- The **refueling outage table** beyond Grand Gulf (which is confirmed) uses
  indicative dates based on historical 18–24 month cycles. Confirm against
  operator status reports before any mobilization decision.
- The **COD timeline chart** is a stylized projection, not an NRC forecast.
- Everything else is sourced from NRC/EIA/CNSC/operator releases current as of
  the dates shown. The header and footer display the real feed-refresh date so
  freshness is never overstated.
