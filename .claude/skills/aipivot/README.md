# $aipivot

A job search agent that hunts for one specific company profile:

> A **B2B SaaS** company at **$25M+ ARR** with a **strong, publicly committed AI strategy** that is
> **struggling to actually transform** from a seat-based SaaS business into an AI-native one.

The premise is that the gap between what the company has promised about AI and what it has shipped
*is the job*. So the agent measures that gap directly rather than searching job boards for keywords.

## How it works

| Phase | What happens |
|-------|--------------|
| 0 | Load `config.yaml` — titles, geo, ARR band, exclusions |
| 1 | Source 30–60 companies across four lanes (declared pivot, hiring signal, distress signal, adjacency) |
| 2 | Hard-gate on B2B / SaaS / ARR >= $25M, with a labeled confidence rung on every ARR figure |
| 3 | Score **AI Strategy (0–25)** and **AI Execution (0–25)** independently; the target is a large positive gap |
| 4 | Find open roles at qualified companies — including reqs open > 90 days, itself a stall signal |
| 5 | Identify the leadership vacuum and entry points |
| 6 | Ranked Tier A / B / C deliverable with per-company scorecards |

The quadrant that matters:

| | Execution low | Execution high |
|---|---|---|
| **Strategy high** | **Stalled Pivot — target** | Already transformed |
| **Strategy low** | Not yet | Accidental AI |

Companies with **no open req still qualify as Tier A**. Finding the company before the posting exists
is most of the value.

## Files

```
aipivot/
├── SKILL.md                  # the agent — 6 phases, deliverable template, anti-patterns
├── config.yaml               # run config; fields marked CONFIRM need Steve's input once
└── references/
    ├── scoring.md            # full 0–25 rubric per axis, stall indicators, worked example
    └── queries.md            # search query library per lane and per scoring axis
```

## Install

This skill was authored inside the `LoopWorkspace` repo because that is where the session ran. It has
no dependency on that codebase. To use it anywhere:

```sh
cp -r .claude/skills/aipivot ~/.claude/skills/aipivot
```

Then invoke `$aipivot` in any session.

## Before the first run

Open `config.yaml` and fill in the three `CONFIRM` blocks — target titles, geography, and comp floor.
The agent will ask once and write the answers back, but setting them up front makes run one useful.

## Boundaries

The agent researches and ranks. It does not contact anyone. Email lookup hands off to `$rocketmail`,
outreach drafting to `$cos`, and any send requires Steve's explicit approval per the `$cos` rules.
