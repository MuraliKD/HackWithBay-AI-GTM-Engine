# 4WeekStartup GTM

Describe your product in a paragraph. The engine finds who should buy it, proves why with sources, and books the meeting, with you approving every word.

Main folder (PRD, architecture PDF, notes) is Google Drive `01,Mm-MiniMe/mm_Events_Hackathons/2026-11-24 HackWithBay 4.0`; this repo holds code only.

Built for HackWithBay: an AI GTM engine covering five modules:

1. **Product intake & ICP**: plain-language intake, structured ICP with field-level confidence (0.00–1.00), expansion segments you accept or dismiss.
2. **Buyer & competitor discovery**: accounts with mandatory inline source citations, negative-signal filtering, competitor positioning map.
3. **Knowledge graph**: Company / Person / Product / Competitor / Signal nodes; multi-hop warm-intro paths.
4. **Enrichment & outreach**: verified email + LinkedIn, signal-personalized drafts, mandatory human-in-the-loop approval gate.
5. **Pipeline dashboard**: Kanban (Matched → Contacted → Replied → Meeting Booked → Closed/Lost), AI vs rep attribution, audit log, variant analytics.

Bonus: Band-style multi-agent rail (Planner, Builder, Reviewer, Security) and Flexprice usage metering with a credit gate.

## Status

| Piece | State |
| --- | --- |
| UI for all 5 modules | Done |
| ICP inference (M1) | **Live**: Claude (`claude-opus-5-5`, structured output) + Tavily evidence for expansion segments |
| Discovery + competitors (M2) | **Live**: Tavily search → Claude extraction; every citation re-checked against the source text server-side |
| Knowledge graph (M3) | Built from live accounts/competitors; the founder→advisor link is demo data (would come from a network import) |
| Enrichment (M4) | **Live**: Hunter.io domain search, one technical + one economic buyer per account, with verification status |
| Drafting + review (M4) | **Live**: Claude writes signal-cited drafts (Builder), a second Claude pass fact-checks them against sources (Reviewer) |
| HITL gate (M4) | Enforced in-app: Send is locked until a human approves; sending is simulated (no email leaves the app) |
| Flexprice (bonus) | Each metered event is forwarded to Flexprice `/events` when `FLEXPRICE_API_KEY` is set; the credit gate is enforced in-app |
| Pipeline (M5) | Live in-app state; "Check inbox" simulates an inbound reply webhook |

If a key is missing or a live call fails, the app falls back to the cached demo data (fictional companies) and says so in the Agent Thinking panel. The top-bar badges show which modules ran live. Live results are cached in `.cache/` so a recorded demo replays the same run instantly; delete that folder for a fresh run.

## Run locally

```bash
npm install
cp .env.example .env.local   # add keys (optional for the mock prototype)
npm run dev                  # http://localhost:3000
```

Demo path: **Infer my ICP → Accept/Dismiss expansions → Approve & run discovery → Open graph → Enrich Tier A → Enrich Tier B & C (credit gate) → Compose outreach → fix flagged draft → Approve all unflagged → Send → Check inbox → drag a card to Meeting Booked.** The reset icon in the top bar restarts the demo.

## Structure

- `lib/store.tsx`: pipeline state and engine actions (simulated; each becomes an `/api` call)
- `lib/mock.ts`: golden-path mock data
- `components/views/*`: one screen per pipeline step
- `components/AgentRail.tsx`: Agent Thinking panel + Flexprice usage ledger
