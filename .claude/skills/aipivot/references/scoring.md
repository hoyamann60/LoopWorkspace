# Scoring rubric — AI Strategy vs. AI Execution

Two independent axes, 0–25 each. Score each signal from linked, dated evidence. Sum, cap at 25.
If a signal is absent, it scores 0 — absence is information, not a reason to skip the axis.

Sources older than 18 months score at **half weight** (round down).

---

## Axis 1 — AI Strategy Strength (0–25)

How committed, specific, and senior is the stated intent?

| # | Signal | Points | Passes when | Does NOT pass |
|---|--------|--------|-------------|---------------|
| S1 | **CEO/board public commitment** | 0–6 | CEO says the company is becoming an AI company, on the record, with a horizon | A marketing page that says "powered by AI" |
| S2 | **AI in financial guidance** | 0–5 | AI named in earnings guidance, investor deck, or a lender/sponsor memo as a growth driver | AI mentioned once in Q&A |
| S3 | **Named AI executive** | 0–4 | A Chief AI Officer, SVP AI, or GM of an AI P&L exists and is named | "AI" bolted onto an existing CTO title with no change in scope |
| S4 | **Capital earmarked** | 0–4 | A stated dollar or headcount commitment to AI | "Investing heavily in AI" with no number |
| S5 | **AI acquisition or major partnership** | 0–3 | Bought an AI company or signed a named frontier-model partnership | A vendor logo on a slide |
| S6 | **Published roadmap or AI-themed event** | 0–3 | A dated public roadmap, AI-first product launch event, or category re-positioning | A blog post |

**Read:** 16+ = a real, senior, funded mandate. 8–15 = intent without teeth. <8 = no mandate.

---

## Axis 2 — AI Execution Maturity (0–25)

How much of the business has actually changed?

| # | Signal | Points | Passes when | Does NOT pass |
|---|--------|--------|-------------|---------------|
| E1 | **AI in packaging and pricing** | 0–6 | AI is a priced SKU, tier, or credit pack on the public pricing page | AI features included "free" in all tiers with no pricing change |
| E2 | **Business model shift** | 0–5 | Consumption, usage, or outcome-based pricing is live alongside seats | Seat pricing unchanged since before the AI announcement |
| E3 | **AI in the core workflow** | 0–5 | AI is embedded in the primary job-to-be-done, per docs/changelog | A chat sidebar or "Ask AI" button beside the unchanged product |
| E4 | **Named customer outcomes** | 0–4 | Case studies with named customers and quantified AI results | Anonymous "a Fortune 500 customer" claims |
| E5 | **Technical depth in hiring** | 0–3 | Shipping ML/eval/inference/platform roles filled, not just posted | Only AI *strategy* and *marketing* roles open |
| E6 | **AI trust posture** | 0–2 | Published AI security, data-handling, or model documentation an enterprise buyer would accept | A one-paragraph AI ethics statement |

**Read:** 16+ = transformed. 13–15 = in motion. <=12 = stalled, whatever the strategy says.

---

## Stall indicators (do not add points — they confirm the diagnosis)

Log every one that applies. Three or more on a high-Strategy company is a **strong** Tier A.

- AI or product leadership departure within the last 12 months
- An AI-mandate req open **> 90 days**, or reposted with a changed title
- Two or more re-orgs of the product or AI org in 24 months
- NRR flat or declining across the period of the AI push
- Analyst or press coverage using "AI-washing", "bolt-on", or "catching up"
- G2/TrustRadius/Reddit reviews describing the AI features as thin, gimmicky, or unused
- Changelog gap: AI announced at an event, nothing shipped in the following two quarters
- AI pricing announced then withdrawn, or repeatedly "coming soon"
- Layoffs concurrent with AI investment claims
- A competitor in the same category shipping visibly faster on the same use case

---

## Gap and tiering

```
Gap = Strategy - Execution
```

| Gap | Meaning |
|-----|---------|
| >= 10 | Severe stall. Board-level pressure is near certain. Highest priority. |
| 6–9 | Clear stall. Tier A. |
| 3–5 | Early or mild. Tier B — watch for a promotion trigger. |
| 0–2 | Aligned. Not a target on this thesis. |
| < 0 | Executing ahead of the story — Accidental AI. Different pitch: they need narrative, not strategy. |

**Tier A requires all of:** Strategy >= 16, Execution <= 12, Gap >= 6, ARR gate cleared at rung 1–3.

## Worked example (format only — not a real company)

**Acme Workflow** — ARR ~$180m (rung 2: CEO quote, Mar 2026)

- **Strategy 20/25** — S1 6 (CEO shareholder letter, "AI-native by FY27"); S2 5 (AI named in FY26
  guidance); S3 4 (SVP AI hired Jan 2026); S4 3 ("$40M over two years"); S5 2 (acqui-hire); S6 0.
- **Execution 8/25** — E1 0 (AI included in all tiers, no SKU); E2 0 (seat pricing unchanged); E3 3
  ("Ask Acme" sidebar, core workflow untouched); E4 2 (two unnamed case studies); E5 3 (eval and
  inference roles filled); E6 0.
- **Gap 12 — severe stall.** Stall indicators: SVP AI is the second in 18 months; VP PMM req open 118
  days; analyst note calls the assistant "a bolt-on".
- **The gap in one sentence:** They committed publicly to an AI-native FY27 but have not changed
  packaging, pricing, or the core workflow, so the strategy has no commercial expression.
