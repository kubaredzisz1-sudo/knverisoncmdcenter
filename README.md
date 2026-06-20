# Command Center Dashboard

One screen Kuba opens daily to see KN and DS real numbers at a glance. Read-only.
See [dashboard-spec.md](dashboard-spec.md) for the full spec and [CLAUDE.md](CLAUDE.md) for project context.

## Architecture — static, no secrets

The dashboard is a pure static site. All numbers live in **`public/data.json`**, which the
Cowork agent regenerates by pulling from the connectors it already has:

- **KN ads** → Meta Ads connector (acct 1711888315950237), active campaigns, 7d + yesterday.
- **DS sales & cash** → Drive connector reads the Sales & Cash Tracker's Annual Dashboard tab.

No Netlify functions, no Meta token, no Google service account, no token rotation. The browser
just fetches `data.json` and renders it.

## What's live vs stubbed

| Panel | Source | Status |
|-------|--------|--------|
| KN — Ad performance | `data.json` (Meta connector) | **Live snapshot** |
| KN — Funnel & leak | Manual (`KN_FUNNEL_MANUAL` in `public/app.js`) | Manual — no live source for page-conv / show-rate |
| DS — Content mix | — | **Stub** — awaiting classified-content sheet ID |
| DS — Sales & cash | `data.json` (Drive connector) | **Live snapshot** (all 2026 cells currently 0) |

The "Last updated" stamp shows `data.generatedAt` — i.e. when the data was actually pulled,
not when the page was opened.

## Refreshing the data

Ask the Cowork agent: *"refresh the dashboard data."* It re-pulls KN ads + the sales tracker,
rewrites `public/data.json`, and redeploys. (This can later be put on a daily schedule.)

## Local preview

```bash
npm run dev      # serves public/ at http://localhost:3000
```

## Deploy

Static publish of `public/` to Netlify site `knverisoncmdcenter`
(`e2649f51-f35a-468e-99cd-55ab9eefbd91`).

```bash
npx netlify deploy --prod --dir public
```

## Tuning

Color thresholds and the manual KN funnel values are at the top of `public/app.js`:
CPR baseline $5.95, frequency amber >2.5 / red >3.0, page-conversion target 30–50%,
show-rate target 40%.
