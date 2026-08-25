# Query library

Substitute `[co]` = company name, `[title]` = a target title from `config.yaml`, `[cat]` = software
category (e.g. "revenue intelligence", "field service management"). Run lanes in parallel.

---

## Lane A — Declared pivot (sourcing)

```
"becoming an AI company" B2B SaaS CEO 2026
"AI-first" OR "AI-native" transformation "shareholder letter" software
SaaS CEO "we are rebuilding" "around AI" earnings call
"our AI strategy" site:investors.* software subscription revenue
"pivot to AI" B2B software company "$100M ARR" OR "$50M ARR"
[cat] vendor "AI transformation" keynote 2026
```

Earnings-call transcripts are the densest Lane A source. Search the transcript text, not the headline:

```
[co] earnings call transcript "AI" "monetization" OR "attach rate" OR "pricing"
[co] Q3 2026 earnings "AI" analyst question "when will"
```

## Lane B — Hiring signal (sourcing)

```
site:linkedin.com/jobs "Head of AI Transformation" OR "VP AI Strategy" B2B SaaS
site:boards.greenhouse.io "AI transformation" [title]
site:jobs.lever.co "AI-first" product marketing
site:jobs.ashbyhq.com "AI" "go-to-market" VP
site:builtin.com "[title]" "AI" SaaS
"[title]" "AI" jobs "Series C" OR "PE-backed" SaaS
```

Reposted or long-open reqs are the point. Check the posted date on every hit and flag anything
over 90 days.

## Lane C — Distress signal (highest value)

```
[cat] SaaS "Chief AI Officer" departs OR "steps down" OR "leaves"
"AI-washing" B2B SaaS 2026
[co] "AI" analyst note "behind" OR "catching up" OR "bolt-on"
SaaS company layoffs "while investing in AI" 2026
[co] site:g2.com reviews "AI" "not useful" OR "gimmick" OR "doesn't work"
[co] site:reddit.com "AI features" disappointing
[co] "AI" pricing "delayed" OR "postponed" OR "still coming"
[cat] "losing to" AI-native competitor
```

## Lane D — Adjacency (sourcing)

```
[co] competitors alternatives [cat]
"[PE sponsor]" portfolio software companies
site:g2.com [cat] grid leaders
[co] "vs" [competitor] AI features comparison
```

---

## Qualification (Phase 2)

```
[co] ARR "crossed" OR "surpassed" OR "reached" million
[co] site:sacra.com OR site:getlatka.com revenue estimate
[co] 10-K "subscription revenue" fiscal 2026
[co] "Series C" OR "Series D" funding round valuation TechCrunch
[co] linkedin company employees headcount
[co] pricing page enterprise "contact sales"
```

## Strategy scoring (Axis 1)

```
[co] CEO "AI" vision letter OR memo OR blog 2026
[co] investor presentation "AI" strategy pdf
[co] "Chief AI Officer" OR "SVP, AI" OR "Head of AI" leadership team
[co] acquires AI startup
[co] "partnership" Anthropic OR OpenAI OR "frontier model"
[co] roadmap AI announcement event keynote
```

## Execution scoring (Axis 2)

```
[co] pricing AI credits OR "AI tier" OR "AI add-on" OR consumption pricing
[co] changelog OR release notes AI [last two quarters]
[co] docs "AI" agent workflow site:docs.[co].com
[co] case study "AI" results customer named percent
[co] jobs "machine learning engineer" OR "ML platform" OR "evaluation" OR "inference"
[co] "AI" security OR trust OR data processing documentation
[co] NRR "net revenue retention" latest quarter
```

The pricing page and the changelog are the two highest-signal Execution artifacts. Fetch both
directly rather than relying on search snippets — marketing copy and shipped reality diverge here,
and that divergence is exactly what is being measured.

## Entry points (Phase 5)

```
[co] leadership team executives site:[co].com/about
[co] "interim" OR "acting" chief product OR marketing officer
"[co]" "VP Product Marketing" OR "CMO" linkedin
[co] CMO OR CPO hired OR appointed OR named 2025 2026
[co] "reports to" [exec name]
```

---

## Search discipline

- Quote unusual multi-word phrases; unquoted queries return category pages, not evidence.
- Prefer the primary artifact (filing, pricing page, changelog, careers site) over coverage of it.
- Date-bound anything about current state: add the year, or check the timestamp before scoring.
- When a search returns nothing, that is a finding. "No AI pricing page found" is an E1 score of 0,
  not a gap in the research.
