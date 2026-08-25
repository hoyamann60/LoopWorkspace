---
name: aipivot
description: >
  Job search agent for the "stalled AI pivot" target — B2B SaaS companies at $25M+ ARR that have a
  strong, publicly stated AI strategy but are struggling to actually transform from a seat-based SaaS
  business into an AI-native one. Sources candidate companies, scores the strategy-vs-execution gap,
  finds open roles and the leadership vacuum behind them, and produces a ranked target list with entry
  points. TRIGGER on "$aipivot", "find me AI transformation companies", "who is stuck on their AI
  pivot", "build my target company list", "run the job search", or when Steve wants companies to
  pursue rather than a single posting decoded. For a blind posting → employer, use $execthread first.
---

# $aipivot — target companies stuck between SaaS and AI

**Invoke:** `$aipivot`

**Thesis.** The best job for Steve is not at a company that has already become AI-native, and not at one
with no AI ambition. It is at a company whose **board and CEO have committed publicly to an AI strategy**
and whose **execution has visibly stalled**. That gap is the job. This agent finds and ranks that gap.

**Companions**
- `$execthread` — blind/confidential posting → employer identity + official JD. Run **first** if the
  starting point is an anonymized listing; come back here to source more like it.
- `$decode-job` — fast go/no-go fit on a single named role.
- `$rocketmail` — business emails for the entry points this agent surfaces.
- `$cos` — drafting and sending any outreach. **This agent never contacts anyone.**

---

## Progress checklist

Copy and track:

```
- [ ] Phase 0 — Load config, confirm run scope
- [ ] Phase 1 — Source candidate companies (4 lanes, run in parallel)
- [ ] Phase 2 — Hard-gate qualification (B2B / SaaS / ARR >= $25M)
- [ ] Phase 3 — Score the pivot gap (Strategy 0-25 vs Execution 0-25)
- [ ] Phase 4 — Role hunt at Tier A + Tier B companies
- [ ] Phase 5 — Entry points and leadership vacuum
- [ ] Phase 6 — Ranked deliverable + tracker update
```

Do not skip Phase 2. Sourcing without the hard gate produces a list of AI startups, which is the
opposite of the target.

---

## Phase 0 — Load config

Read `config.yaml` in this skill directory. It holds target titles, geography, comp floor, ARR band,
and exclusions. If a field is marked `CONFIRM:`, ask Steve once before the run and then write his
answer into the file so the next run does not ask again.

State the run scope in one line before searching, e.g.
`Scope: 15 companies, US remote/hybrid, $25M-$500M ARR, VP/CMO product marketing + GTM, excludes prior employers.`

---

## Phase 1 — Source candidates (four lanes)

Run all four lanes. Each lane surfaces a different slice; any single lane produces a biased list.
Use the query library in `references/queries.md` — do not improvise queries until those are exhausted.

| Lane | What it finds | Primary sources |
|------|---------------|-----------------|
| **A. Declared pivot** | Companies whose CEO/board said "AI-first" out loud | Earnings calls, shareholder letters, keynote coverage, funding announcements |
| **B. Hiring signal** | Companies opening AI-transformation roles | LinkedIn Jobs, Greenhouse, Lever, Ashby, Built In |
| **C. Distress signal** | Companies where the pivot is publicly wobbling | Layoff trackers, exec-departure news, analyst downgrades, G2/TrustRadius review drift |
| **D. Adjacency** | Peers of anything already on the list | Competitor sets, same PE sponsor portfolio, same category on G2 |

**Lane C is the highest-signal lane and the most often skipped.** A company that announced an AI
strategy and then lost its Chief AI/Product Officer 14 months later is the single strongest match in
this entire model.

Output of Phase 1 is a raw list of 30–60 names with a one-line "why surfaced" and the lane letter.
Do not score yet.

---

## Phase 2 — Hard gates

Every candidate must clear all four. One failure = drop, with the reason recorded.

| Gate | Pass condition | How to verify |
|------|----------------|---------------|
| **B2B** | Sells primarily to businesses | Pricing page has "Contact sales" / seats / enterprise tier |
| **SaaS** | Recurring software revenue, not services or hardware | Product is subscription software; services < ~30% of revenue |
| **ARR >= $25M** | See estimation ladder below | Filings > press claim > research estimate > headcount proxy |
| **Not excluded** | Not on the `exclusions` list in config | config.yaml |

**ARR estimation ladder** — use the highest-confidence rung available and always label which rung:

1. **Filed** — 10-K/10-Q subscription revenue, or S-1. Confidence: Confirmed.
2. **Claimed** — company press release or exec quote ("crossed $100M ARR"). Confidence: High. Note the date; ARR claims age badly.
3. **Estimated** — Sacra, GetLatka, The Information, Bessemer/Meritech comps. Confidence: Medium.
4. **Proxy** — headcount x $150K–$250K revenue/employee for B2B SaaS. Confidence: Low. Use only to
   decide whether a company is *plausibly* over the bar, never to report a number as fact.

Funding stage as a coarse floor: Series B is usually $8–25M ARR (often fails the gate), Series C+ and
PE-backed/take-private are usually $30M+ (usually passes). Never report stage as ARR.

Record ARR as `~$Xm (rung, source, date)`. Never state a bare number.

---

## Phase 3 — Score the pivot gap

This is the core of the agent. Two independent axes, each 0–25. Full rubric and point values are in
`references/scoring.md` — read it before scoring, and score from evidence with links, not impression.

**Axis 1 — AI Strategy Strength (0–25).** How real and how committed is the stated strategy?
Signals: CEO/board public commitment, AI named in earnings guidance or investor deck, a named AI
executive, capital explicitly earmarked, an AI-specific acquisition, a published roadmap.

**Axis 2 — AI Execution Maturity (0–25).** How far have they actually gotten?
Signals: AI in packaging and pricing (not just a feature), consumption or outcome pricing live,
shipped AI in the core workflow (not a sidecar chat panel), customer-named outcomes, eval/ML
infrastructure hiring, AI trust/security documentation, NRR moving.

**The score that matters is the gap.**

```
Gap = Strategy - Execution
```

| Quadrant | Strategy | Execution | Read | Action |
|----------|----------|-----------|------|--------|
| **Stalled Pivot** | >= 16 | <= 12 | Committed out loud, cannot land it. **This is the target.** | Tier A |
| Already Transformed | >= 16 | >= 16 | The work is done; less need, harder entry | Tier C, watchlist |
| Accidental AI | <= 12 | >= 13 | Shipping without a story — a narrative vacuum | Tier B, different pitch |
| Not Yet | <= 12 | <= 12 | No mandate exists to hire against | Drop |

**Tiering**

- **Tier A** — Stalled Pivot quadrant, Gap >= 6, ARR gate passed at rung 1–3.
- **Tier B** — Gap 3–5, or Tier A profile on a rung-4 ARR proxy, or Accidental AI with a strong role open.
- **Tier C** — everything else worth watching. Note the trigger that would promote it.

A company with a huge gap and no open role is still Tier A. Open reqs follow the gap; that is the
entire point of sourcing this way.

---

## Phase 4 — Role hunt (Tier A and Tier B only)

For each company, search open roles against the titles in `config.yaml` plus the adjacent titles below.

| Title pattern | Why it matters |
|---------------|----------------|
| Configured target titles | The direct fit |
| Head of AI Strategy / AI Transformation / VP AI Products | The mandate itself is open |
| VP/Head of Product Marketing + "AI" in the JD | Positioning the pivot is the job |
| Chief Product Officer / GM of a product line | The pivot often sits under one P&L |
| Any req open **> 90 days** | Strongest single distress signal in the whole model |

Record per company:

| Company | Role | Level | Posted | Days open | Location / model | Comp if listed | Link |
|---------|------|-------|--------|-----------|------------------|----------------|------|

**No open role is not a rejection.** For Tier A with no req, mark `no req — direct approach` and carry
it into Phase 5. Half the value of this agent is finding the company before the posting exists.

---

## Phase 5 — Entry points and leadership vacuum

For each Tier A company, identify who the mandate actually sits with.

| Person | Title | Why them | Tenure | Signal |
|--------|-------|----------|--------|--------|

Look specifically for the **vacuum**: a role that exists on the org chart but has no incumbent, an
interim title, a leader in the seat under 6 months, or a departure in the last 12 months. Name the
vacuum explicitly — it is the sharpest thing to open a conversation with.

Then write **one sentence** per Tier A company: the specific gap Steve would be hired to close. Not a
pitch, not a cover letter. One sentence, concrete, tied to evidence found in Phase 3.

Hand names to `$rocketmail` for addresses. Hand the angle to `$cos` for drafting. **Send nothing.**

---

## Phase 6 — Deliverable

```markdown
## AI-pivot target list — [date]

**Scope:** [one line from Phase 0]
**Screened:** [N] sourced → [N] passed gates → [N] scored → [N] Tier A

### Tier A — Stalled Pivot
| # | Company | ARR (rung) | Strat | Exec | Gap | Open role | Entry point |
|---|---------|-----------|-------|------|-----|-----------|-------------|

### Tier B — Watch closely
| Company | ARR (rung) | Gap | Why B, not A | Promotion trigger |

### Scorecards — Tier A
[One block per company:]
**[Company]** — ARR ~$Xm (rung, source, date)
- **Strategy [n]/25:** [2-3 bullets, each with a link]
- **Execution [n]/25:** [2-3 bullets, each with a link]
- **The gap in one sentence:** […]
- **Roles:** [table rows or "no req — direct approach"]
- **Entry points:** [names + titles + the vacuum]
- **Risk / disqualifier watch:** [what would drop this to C]

### Dropped at the gate
| Company | Gate failed | Note |

### Next actions
1. […]
```

Append Tier A rows to the tracker named in `config.yaml`. If no tracker is configured, say so and
offer to create one — do not invent a file path.

---

## Evidence rules

- Every score point traces to a **dated, linked source**. A claim with no link does not score.
- Distinguish **official** (filings, careers site, company blog) from **mirror** (aggregators, news
  summaries) and label which is which.
- Sources older than **18 months** score at half weight; AI strategy from 2023 is not current state.
- Never state an ARR figure without its rung. Never convert a funding round into an ARR number.
- If evidence is thin, the company is Tier C with a note — not a Tier A with a guess.

## Anti-patterns

- **Sourcing AI-native startups.** They passed the transition; there is no gap to hire against.
- **Scoring the press release.** A splashy "AI-first" announcement raises Strategy only. It says
  nothing about Execution, and treating it as both is how this model breaks.
- **Treating an AI chat sidebar as execution maturity.** A bolted-on assistant with no pricing change
  is the definitive symptom of the stall, not evidence against it. Score it as such.
- **Filtering to companies with open reqs.** That is a job-board search, which Steve can already do.
- **Contacting anyone.** This agent researches. `$cos` communicates, on Steve's explicit approval.
- **Reporting a company as Tier A on a headcount proxy alone.** That is Tier B until a better rung.
