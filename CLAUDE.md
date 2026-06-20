# CLAUDE.md — Client Command Center

## What this project is
An autonomous co-pilot ("Command Center") for Kuba's high-ticket client-services business (coaching/consulting). It pulls each client's live numbers, categorizes organic content, tracks sales/cash, and delivers a daily brief — so Kuba opens ONE place and sees everything, accurate and current, ready to analyze.

Owner: Kuba. Based in Thailand (Nonthaburi), timezone Asia/Bangkok. Scale: 1–5 active clients.

## How to work on this project (operating principles)
- First principles: question every requirement, delete parts, simplify. Do NOT add infrastructure for scale we don't have yet.
- Verify before automating. Test on real data before trusting a pipeline.
- Outputs: structured, concise, scannable. No fluff.
- Honesty over confident-but-wrong. Flag uncertainty; never assert a guess as fact.
- Sheets hold genuinely-manual data ONLY. Pulled/computed data is never routed through a sheet.

## Clients
- KN — Kunal / "The FA Journal": faceless IG, PAID Meta ads → webinar funnel. Known leak: page conversion 15–17% (target 30–50%), paid show rate ~15% (target ~40%). Top of funnel is healthy; the leak is downstream.
- DS — Dylan / "Dylan HTC" (@dylhtc): organic IG, mindset coaching. FB page shows as "DJS Cleaning Services". In Business Suite, ONLY ever touch this asset.

## Architecture (current, after first-principles cleanup)
- KN ad data: pulled live from Meta via the Meta Ads connector (MCP). No token, no bridge.
- DS organic content: exported from Meta Business Suite (Content → Export → last 30 days, posts + stories) into the Drive folder; the agent reads the export and classifies each post/story TOF/MOF/BOF.
- Sales / cash / setter+closer numbers: entered by humans into the Sales & Cash Tracker (per-offer template).
- Apps Script bridge: RETIRED. Do NOT call any script.google URL.
- Daily brief: assembled by the agent (~09:00 Asia/Bangkok).

## Key IDs & assets
- Sales & Cash Tracker — PER-OFFER TEMPLATE (clone + rename per offer; each offer = its own copy): Google Sheet 1nh8PUzgpp8VX2zk2kyzJUNvI51_SteR18-h5g_oraX8
- DS content classification guide: Google Doc 1INso4iuuUiIleXSj91geS7p2CriBv5ocqdg1zwlL964
- DS content export folder (Drive): 1ZWm19w0hGqX0wEMp4uVUH6hEewYP8Lzg
- Meta — KN ad account: 1711888315950237 ("The FA journal"); owning business "DH Innovations & Marketing" 1008683827240437
- Meta — DS: page_id 105279742231809, business_id 1445731259741414 (@dylhtc)
- Dashboard (Netlify): knverisoncmdcenter.netlify.app (ad/content view; role under review vs the tracker's own dashboard tab)

## Benchmarks
- DS: month target $20,000; PIF offer $5,000; booked-call rate baseline 14%.
- KN: page conversion target 30–50% (now ~15–17%); show rate target 40% (now ~15%); CPR baseline $5.95.

## Content classification (TOF/MOF/BOF)
Classify by the strongest ASK, not the topic. No ask + broad = TOF; teaching/proof/soft-ask = MOF; direct offer/urgency = BOF.
Stories: video = MOF by default; BOF = an actual offer/CTA in the copy; REPLIES are the main BOF signal (Dylan's CTAs are reply-driven). Full rubric in the classification-guide doc above.

## Sales & Cash Tracker structure (per offer)
Monthly tabs Jan–Dec. Each month: SETTER LOG (Hours Worked, Outbounds, Inbound/Outbound/Total Convos, Booking Links, Calls Booked/On-Cal/Showed/Closed, Cash Collected, Followers Gained, Quality of Follower) + CLOSER LOG (Calls on Cal Today, Calls Went Live, Outcome [WON/LOST], Type of Close [PIF/Payment Plan/Deposit], Cash Collected, Total Contract Value, Notes) + Month Totals. Plus an Annual Dashboard tab and a Funnel Overview tab, both auto-calc.

## The agent (daily brief) — job
1. KN ads (Meta connector, acct 1711888315950237): per active campaign, last 7 days + yesterday — spend, regs, CPR, CTR, frequency. Flag freq > 2.5 or CPR > $5.95. If paused, say so.
2. DS content: read latest export from the Drive folder; classify every post/story TOF/MOF/BOF per the guide; summarize the mix, flag gaps.
3. Sales & cash: read the Sales & Cash Tracker — month totals (setter + closer) + YTD cash collected + close rate.
4. Brief: short, scannable, <250 words, lead with what changed; one line per client; max 3 "needs attention"; max 3 "today's actions".
(Full prompt lives in Cowork, not this repo.)

## MCP connectors to enable in Claude Code
Google Drive, Meta Ads (mcp.facebook.com/ads), Netlify. (Plus any others in use: Gmail, Calendar.)

## Open / next
- Decide whether the Sales & Cash Tracker's own dashboard tab is the command center for sales, with the Netlify dashboard for ad/content — or unify.
- Wire the daily brief to read the Sales & Cash Tracker (read-only).
- Replicate the tracker per offer (clone + rename — human task).
