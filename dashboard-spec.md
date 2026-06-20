# Command Center Dashboard — Build Spec (v1)

## Goal
One screen Kuba opens daily to see BOTH clients' real numbers at a glance: are the ads healthy, where is the funnel leaking, is content balanced, how much cash is in. Real live data — not mockups. Fast, scannable, honest. Read-only.

## Clients shown
- KN — Kunal / "The FA Journal": faceless IG, PAID Meta ads → webinar funnel.
- DS — Dylan / "Dylan HTC" (@dylhtc): organic IG, mindset coaching.

Hardcode these two. No template, no per-client config abstraction (v1).

## Layout (top to bottom)
1. Header: title + a "Last updated: <time>" stamp (Asia/Bangkok).
2. KN panel.
3. DS panel.
Each client is its own clearly separated block. One screen on laptop; scrolls fine on phone.

---

## KN PANEL

### A. Ad performance — live from Meta (ad account 1711888315950237)
For each ACTIVE campaign, show two windows side by side — **Last 7 days | Yesterday**:
- Spend
- Leads / registrations
- CPR (cost per registration)
- CTR
- Frequency

Row color flags:
- CPR ≤ $5.95 (baseline) → green; CPR > $5.95 → red
- Frequency > 2.5 → amber; > 3.0 → red

Account roll-up row for each window: total spend, total regs, blended CPR.

### B. Funnel & leak (KN's known problem — make it obvious)
Stages: registrations → page conversion → show rate → calls booked → closes.
- Page conversion: actual vs target band **30–50%**. Currently ~15–17% → red.
- Paid show rate: actual vs **40%** target. Currently ~15% → red.
Visually highlight these two leak points — this is the whole reason KN looks at the board.
Show next webinar date if available.

---

## DS PANEL

### A. Content mix — last 30 days (from classified export)
- TOF / MOF / BOF counts + % split (bar or donut).
- Flag if a stage is starved (e.g., zero BOF in the last 7 days).
- (Optional) top posts by views.
Source: the sheet the Cowork agent writes classified posts/stories to — **[CONFIRM SHEET ID]**.

### B. Sales & cash — from the Sales & Cash Tracker (Google Sheet 1nh8PUzgpp8VX2zk2kyzJUNvI51_SteR18-h5g_oraX8)
- This month: cash collected, deals won, close rate, show-up rate.
- Setter activity this month: outbounds, total convos, booking links, calls booked / showed / closed.
- Deal breakdown: PIF / Payment Plan / Deposit.
- Progress: cash collected vs the **$20,000** month target (progress bar).
- YTD: cash collected, close rate.

---

## Data sources (every number mapped)
- KN ads → Meta Ads connector, account 1711888315950237 (active campaigns only).
- DS content → classified-content sheet **[CONFIRM SHEET ID]**.
- Sales & cash → Sales & Cash Tracker 1nh8PUzgpp8VX2zk2kyzJUNvI51_SteR18-h5g_oraX8 (current-month tab + "2026 Annual Dashboard" tab).
- How the live site reads Sheets: a small Netlify serverless function using a Google service-account key, stored as a Netlify env var. Meta data via the connector / Graph through that function.

## Color rules (one place, tune later)
- Green = at/above target or healthy.
- Amber = drifting (freq 2.5–3.0; page conv 18–29%).
- Red = breached (CPR > $5.95; freq > 3.0; page conv < 18%; show rate < 30%).

## Look & feel
- Clean and dense — built to glance at, not to explore.
- Big numbers, small labels; color used ONLY to signal status, never decoration.
- Readable on laptop and phone.
- Visible "last updated" time so the numbers are trusted as live.
- No login for v1 (or a simple Netlify password — Kuba's call).

## Definition of done (v1)
Open the Netlify URL and see, pulling live:
- KN's real active-campaign numbers (7d + yesterday) with the CPR/frequency flags,
- KN's funnel leak vs the page-conversion and show-rate targets,
- DS's content TOF/MOF/BOF mix,
- DS's sales/cash this month + vs the $20k target + YTD,
- a correct "last updated" timestamp.
Deployed to existing Netlify site e2649f51-f35a-468e-99cd-55ab9eefbd91.

## Out of scope for v1 (so it actually ships)
- Multi-client templating / config abstraction (hardcode KN + DS).
- Historical charts beyond what's listed above.
- Editing data from the dashboard (read-only).
