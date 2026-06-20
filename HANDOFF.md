# Command Center — Handoff / Seed Context

Everything a fresh build needs. The **data layer** is the real asset; the old compiled-bundle dashboard is not worth carrying forward.

Owner: Kuba · based in Nonthaburi, Thailand · timezone **Asia/Bangkok** · scale 1–5 clients.
Core goal: ONE place (or a daily brief) showing each client's live numbers, accurate and current.

---

## CLIENTS

### KN — Kunal · "The FA Journal"
- Faceless IG, **paid Meta ads → webinar funnel**.
- Offer: **$997 front-end + $10K back-end**. Monthly target ~$50,000.
- Known leak (the whole reason he looks): **page conversion 15–17%** (target 30–50%) and **paid show rate ~15%** (target ~40%). Top of funnel is healthy; the leak is downstream. These two have **no live data source** — entered manually / from his webinar platform.

### DS — Dylan · "Dylan HTC" (@dylhtc)
- Organic IG, **mindset coaching**.
- Offer: **$5K PIF**. Monthly target **$20,000**. Booked-call rate baseline 14%.
- ⚠️ His FB page shows as **"DJS Cleaning Services"** — in Business Suite, ONLY ever touch that asset.

---

## DATA SOURCES (where every number lives)

### 1. KN ads — Meta Ads connector (MCP: mcp.facebook.com/ads)
- **Ad account `1711888315950237`** ("The FA journal"). Owning business "DH Innovations & Marketing" `1008683827240437`.
- Query: `ads_get_ad_entities`, `level=campaign`, fields: `name, effective_status, amount_spent, impressions, clicks, ctr, frequency, lead, results, cost_per_result`. Run for `date_preset: last_7d` and `yesterday`.
- **Registrations = the result indicator `actions:offsite_conversion.fb_pixel_complete_registration`** (value in `results`; cost in `cost_per_result`). ⚠️ This is NOT the `lead` field — they differ (e.g. 291 vs 267). Use complete_registration.
- Keep only `effective_status === "ACTIVE"` campaigns. Currently TWO active: **"WEBINAR - CAMPAGIN"** and **"WEBINAR - TESTING"**.
- ⚠️ GOTCHA: the MCP tool **rejects `actions` and `campaign_name` as fields** (validation error). Use `name`/`results`/`cost_per_result`/`lead`. (Raw Graph API allows `actions`/`cost_per_action_type`.)
- Benchmarks: **CPR baseline $5.95** (flag if higher) · frequency flag >2.5, red >3.0 · CTR healthy ~6–8%.

### 2. DS Meta — page_id `105279742231809`, business_id `1445731259741414` (@dylhtc). (Reference; organic, not ad-spend.)

### 3. Sales & cash — Google Sheet `1nh8PUzgpp8VX2zk2kyzJUNvI51_SteR18-h5g_oraX8`
- **Manual human entry.** Per-offer template (clone + rename per offer; each offer = its own copy).
- Read via Drive connector `read_file_content`. Use the **"Annual Dashboard"** tab: grid `METRIC | JAN..DEC | YTD TOTAL | YTD AVG`. Read the current-month column + YTD TOTAL.
- Rows: Cash Collected, Deals Won, Close Rate %, Show-Up Rate %, Outbounds, Total Convos, Booking Links, Calls Booked, Calls Showed, Calls Closed, Deals—PIF / Payment Plan / Deposit. Strip `$ % ,`; blanks = 0.
- Also has monthly Jan–Dec tabs (SETTER LOG + CLOSER LOG + Month Totals) and a "Funnel Overview" tab.
- ⚠️ Current state: **June column is all zeros** — closer-side data entry has never started. DS $0/0 is *correct*, not a bug.

### 4. DS content classification — Cowork output sheet
- Cowork creates a **fresh Google Sheet each run** (create-only, never appends). Title: **"DS Content — Classified"** (spaced em-dash). Newest as of now: `1XURGPcdUYZ5qj4Q-y8b3z6zMTQD6wdclFiO32SFHgfg` (created 2026-06-03, 369 rows).
- To find it: `search_files` → `title contains 'DS Content' and mimeType = 'application/vnd.google-apps.spreadsheet'` → pick **newest `createdTime`** (don't match exact title — em-dash/spacing varies).
- Columns: `Date, Type, Title or Hook, Stage (TOF/MOF/BOF), Views, Notes`. Count the **Stage** column across all rows.
- Current mix: **42 TOF / 323 MOF / 4 BOF** (369 total).
- Classification guide: Google Doc `1INso4iuuUiIleXSj91geS7p2CriBv5ocqdg1zwlL964`. Export folder: Drive `1ZWm19w0hGqX0wEMp4uVUH6hEewYP8Lzg`.
- Rubric: classify by the **strongest ASK, not the topic**. No ask + broad = TOF; teaching/proof/soft-ask = MOF; direct offer/urgency = BOF. Stories: video = MOF default; BOF = an actual offer/CTA in copy; **replies are the main BOF signal** (Dylan's CTAs are reply-driven). Ideal mix target: **TOF 30 / MOF 40 / BOF 30**.

---

## CURRENT LIVE SNAPSHOT (2026-06-13)
- **KN 7d (Jun 6–12):** $2,139.11 spend · 806 regs · **$2.65 CPR** (great, well under $5.95) · 7.90% CTR · 1.22 freq · 2 active campaigns.
- **KN yesterday (Jun 12):** $283.77 · 114 regs · $2.49 CPR.
- **DS:** setter 70 convos / 50 outbounds · cash $0 (June, no entries yet) · content mix 42/323/4.

---

## DATA CONTRACT (the clean schema — reuse this)
The deployed site CANNOT use MCP connectors (session-only). The working model: an agent pulls from the sources above and writes a static `data.json`; the frontend just reads it.

```json
{
  "generatedAt": "<UTC ISO>",
  "clients": {
    "kn": {
      "totalSpend": 0, "totalRegs": 0, "avgCPR": 0, "avgCTR": 0,
      "topAds": [{ "name": "", "spend": 0, "regs": 0, "cpl": 0, "ctr": 0, "status": "Active" }],
      "live": {
        "account": "1711888315950237",
        "last7":     { "window": "Jun 6 – Jun 12, 2026", "spend": 0, "registrations": 0, "cpr": 0, "ctr": 0, "frequency": 0 },
        "yesterday": { "window": "Jun 12, 2026",          "spend": 0, "registrations": 0, "cpr": 0, "ctr": 0, "frequency": 0 }
      }
    },
    "ds": {
      "actual": 0,
      "setter": { "convos": 0, "booked": 0, "showed": 0, "closed": 0, "outbounds": 0 },
      "contentMix": { "TOF": 0, "MOF": 0, "BOF": 0, "total": 0, "sheet": "", "sheetId": "", "asOf": "YYYY-MM-DD" },
      "live": { "source": "Sales & Cash Tracker", "month": "June", "target": 20000,
                "thisMonth": { "cashCollected": 0, "dealsWon": 0, "closeRate": 0, "showRate": 0 },
                "ytd": { "cashCollected": 0, "closeRate": 0 } }
    }
  }
}
```

---

## HOSTING / CONNECTORS
- Netlify site **`knverisoncmdcenter`** · id `e2649f51-f35a-468e-99cd-55ab9eefbd91` · URL knverisoncmdcenter.netlify.app · team "Knversion" (`kubaredzisz1`). Deploy via Netlify MCP `deploy-site` (returns an `npx @netlify/mcp … --proxy-path` command to run). CLI is not logged in. (Connector is intermittently flaky — retry the deploy-site call a few times.)
- Connectors used: **Google Drive, Meta Ads, Netlify** (all were connected). Plus Gmail/Calendar available.

---

## LESSONS — what to do differently
1. **Don't build on a compiled/minified bundle with no source.** Every change was surgery on 13k lines. Start from real source, or keep the frontend trivial.
2. **Keep the static-`data.json` model** — frontend reads it; an agent refreshes it. That part works well.
3. **The in-app scheduled task only runs while the desktop app is open** → it silently skipped 6 of 7 days. For reliable daily refresh use cloud scheduling, or skip the dashboard entirely and have the agent post a **daily brief** (Slack/email/Google Doc) ~09:00 Bangkok — that was the original stated job and needs no hosting.
4. **Add a freshness indicator** to anything you build (data age + a stale/offline state) so "is this live?" is never ambiguous.
5. **Use versioned/hashed asset filenames** so browsers don't serve a stale cached bundle.
