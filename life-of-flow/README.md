# Life of Flow — Guest Database System

Operating system for the **Life of Flow** podcast guest-sourcing pipeline. Built from
the *Life of Flow Guest Database Metaprompt*. The goal is a living database of *potential*
guests that supports a deliberate **laddering strategy**: each booking should help the show
reach progressively larger, higher-quality guests over time.

## System of record

**Notion** is the source of truth: **`LoF Guest Pipeline`** database, located under
`Life of Flow Podcast → Guests`.
Data source: `collection://48c2a8f9-ed7c-47de-ae7a-745c0a846d4b`.

Notion holds both the **structured fields** (for sorting/scoring) and the **rich profile
notes** in one place, and exposes an API/MCP both Claude and Hermes can write to. If ranking
math ever gets heavy, push a read-only mirror to Google Sheets — but never edit guests there.

## Operator inputs (locked)

| Input | Value |
|---|---|
| System of record | Notion (primary); optional Sheets mirror for math |
| Topical scope | Vascular · Endovascular · MedTech/devices/startups · MedEd · Medical entrepreneurship · Adjacent (longevity/performance/health-tech, **needs a clear medical hook**) |
| Ranking weights | Audience Fit **25** · Engagement **30** · Reach **45** (reach-first) |
| Priority platforms | LinkedIn · X · YouTube · Substack |
| Who can write | Claude + Hermes agent |
| Ladder benchmark | Derived from the recorded-guest roster (see `04_baseline_ranking.md`). **James Sexton is excluded as an anomaly** — off-topic mainstream reach, no medical hook. |

## Files

- `01_schema.md` — the Notion database schema (Part A).
- `02_command_intake_enrichment.md` — **Command 1: Guest Intake & Enrichment**. Trigger: `Enrich: [name + where I found them]`.
- `03_command_rank_recommend.md` — **Command 2: Rank & Recommend**. Trigger: `Rank guests and recommend the next 10.`
- `04_baseline_ranking.md` — baseline ranking of the existing recorded-guest roster, used to set the ladder rung.

## Scoring rubrics (quick reference)

**Fit (1–5)** — relevance to scope. 5 = vascular/endovascular leaders or top-tier medtech
founders; 4 = medtech/devices/startups or medical entrepreneurship; 3 = adjacent crossover
*with a clear medical hook*; 2 = weak/forced hook; 1 = off-topic.

**Engagement (1–5)** — audience activity, not size. 5 = consistently high comments/shares
vs. follower count + recent viral; 4 = healthy regular engagement; 3 = moderate; 2 = large
but passive (vanity reach); 1 = dormant.
