# Baseline Ranking — Setting the Ladder Rung

**Date:** 2026-06-03 · **Database:** `LoF Guest Pipeline` (Notion) · **Records:** ~120 past/booked guests
(LOF #49–121 + En Español + early episodes), reconstructed from the show's sitemap, Notion
calendar/archive, and platform feeds.

## Why we built the baseline from the whole roster (not one guest)

The operator flagged **James Sexton** (divorce lawyer, Feb 2024) as an **anomaly** and asked us
*not* to anchor the ladder on him. Correct call: Sexton has mainstream/viral reach (IG 521k,
TikTok 209.8k, multiple multi-million-view interviews) but **Fit = 1** (no medical hook). Anchoring
on him would set a fantasy rung. Instead we ranked the full recorded roster and let the rung emerge.

## Scoring method (reach-first)

`Composite = 0.25·Fit + 0.30·Engagement + 0.45·Reach`, each sub-score normalized to 0–100:

- **Fit / Engagement:** `(score / 5) · 100`
- **Reach tier → points:** Micro `<10k` = 15 · Mid `10–100k` = 40 · Macro `100k–1M` = 70 · Mega `1M+` = 95
  (tier-based, because raw follower counts aren't comparable across platforms — per the Rank command's normalization rule).

## ⚠️ The dominant data gap

**Reach is 45% of the score, and personal social reach is UNMEASURED for ~110 of ~120 guests.**
The roster is overwhelmingly expert clinicians (vascular surgeons, interventionalists, IR) whose
*professional* authority is high (Fit 5) but whose *personal* social footprint we have not yet
pulled. Computing composites on estimated reach would be garbage-in — so only guests with **real
measured reach** get a composite. The rest are tagged `Stat Confidence = Low` / "Reach unmeasured;
enrich." This is the single biggest thing to fix before the next Rank & Recommend run.

## Ranked baseline — guests with measured reach

| Rank | Guest | Composite | Reach Tier | Fit | Eng | Domain | Note |
|---|---|---|---|---|---|---|---|
| — | **James Sexton** | **67** | Macro | 1 | 5 | Off-topic | ⚠️ ANOMALY — excluded from rung-setting |
| 1 | Courtney Johnson | 72 | Macro (500k+) | 2 | 5 | Adjacent | Off-core; reach outlier |
| 2 | Leigh Erin Connealy, MD | 65 | Macro (IG 555k) | 3 | 3 | Adjacent | Integrative MD; clinical-ish hook |
| 3 | Dutch Rojas | 62 | Mid (60k Substack) | 4 | 4 | MedTech/Entrep. | **Highest-reach on-topic guest** |
| 4 | Amy Sandler | 46 | Mid (est.) | 2 | 3 | Adjacent | Reach via brand; personal unverified |

## The rung (conclusion)

1. **The show has strong topical authority but has NOT yet laddered into high personal reach
   *within its core domain.*** Core-fit guests (vascular/endovascular/medtech, Fit 4–5) sit at
   **Micro reach**; every **Macro** guest so far is off-/adjacent-topic (Sexton, Courtney, Connealy)
   or a finance creator (Hankwitz).
2. **Current benchmark rung = "Mid reach, on-topic."** The highest-reach genuinely on-topic guest
   recorded is **Dutch Rojas** (~60k, Fit 4) — he is effectively *at current*.
3. **"One rung up" = a core-fit (Fit 4–5) guest at Macro (100k–1M) reach.** That is the next target:
   credibility the audience already wants *plus* a reach step-up.

## Priority enrichment (likely already "one rung up" — measure these first)

These recorded guests are plausibly Macro/Mid *and* on-topic — pulling their real numbers could
reveal the show has already hosted "one-rung-up" guests (warm paths!):

- **Dr. David G. Armstrong (DPM PhD)** — global limb-preservation leader, very active publicly.
- **Dr. Sabeen Dhand** — IR with large Instagram / BackTable presence.
- **Dr. Eric Secemsky** — prominent on "vascular Twitter"/X.
- **Dr. Anahita Dua** — high-visibility MGH/Harvard vascular surgeon.
- **Dr. William "Billy" Cohn** — BiVACOR artificial-heart inventor, TED-level visibility.
- **Jill Sommerset (RVT)** — vascular-ultrasound educator with engaged niche following.
- **Scott Nelson (FastWave/Medsider)** — medtech-media operator; cross-promo value.
- **Austin Hankwitz** — large finance-creator reach, but off-topic (a second Sexton-style outlier).

## Next actions
1. Run **Command 1 (Enrich)** on the priority list above → real follower/engagement numbers.
2. Re-run **Command 2 (Rank & Recommend)** once reach is measured; the on-topic Macro guests will
   surface as the true "at/one-rung-up" anchors and warm paths for the stretch asks.
3. Resolve the 3 unresolved records: Jeffrey Dikis, Eric Smuclovisky, Andrew Sponsler (not matched
   to episodes by the roster sweep), plus LOF #107 & #115 (missing from sitemap).
