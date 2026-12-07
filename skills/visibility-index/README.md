# Search Visibility Index

A weighted search visibility index built from your own Google Search Console data — with the measurement traps that make most homegrown visibility scores quietly wrong already closed.

Ships as an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) so an AI agent can run the whole thing, and as plain Python you can run yourself.

---

## The problem

Commercial visibility scores track a frozen list of keywords. If a keyword falls out of the top 100, it counts as zero and your score drops.

Search Console doesn't work that way. It only reports queries that earned impressions, so a keyword that collapses **disappears from the dataset entirely**. Build the obvious index on top of that and you lose the keyword from the numerator *and* the denominator at the same time — the ratio holds steady while your visibility genuinely falls.

That's one of four traps. The others:

- **Circular weighting.** Weight by impressions and a keyword that drops from position 4 to 25 loses impressions, down-weights itself, and hides its own decline.
- **Average position is an aggregate.** Impression-weighted across devices, countries and days, reflecting your best-ranking URL. A query at 3 on desktop and 15 on mobile reports as something describing neither.
- **Branded queries drown the signal.** They sit at position 1 with 40–60% CTR and dominate any weighted index.

This repo is the method with all four closed, plus a second index for branded terms where position measurement doesn't work at all.

---

## What you get

Two series. They measure different things and are never blended.

**Non-branded** — a position-weighted index over a frozen basket, calibrated to your own CTR curve.

```
week_mon     window_end       index   matched  pos_stat
2026-06-29   2026-07-05      22.86%    175/180    median
2026-09-21   2026-09-27      24.33%    143/180    median

22.86 -> 24.33 over 13 weeks (+1.47 points)

DO NOT REPORT THIS YET. Run 'explain' to find out how much of
the move is a single query, then work the verification checklist.
```

That last line matters. Run `explain`:

```
CONCENTRATION
  largest single query  : +2.35 of +1.48 net (159%)

  The move is majority one keyword. Report the headline
  ONLY with that named beside it.
```

One keyword contributed *more than the entire net gain* — meaning the rest of the basket declined. The headline alone would have read as broad progress.

**Branded** — a capture index, because position measurement is useless on terms you already own.

```
week_mon      capture      nav   demand     ctr    pos
2026-06-29     112.5%  115.06%   99.35%   53.5%   1.02
2026-08-03      90.8%   89.02%  102.48%   43.6%   1.07
2026-09-21     115.4%  118.71%   80.05%   55.0%   1.04
```

A 24-point collapse and recovery — while median position never left 1.0 and a position-based index reported 87.7 → 85.0 → 84.8. The main brand term lost 18 points of CTR **at constant position 1**, with impressions *rising* into the trough. Something on the SERP was taking the clicks. Only a capture metric can see that.

---

## Install

```bash
git clone https://github.com/<you>/search-visibility-index.git
cd search-visibility-index
cp search-visibility-index/config.example.json config.json
```

Python 3.7+. The analysis half (`visibility.py`) is **standard library only** — no installs needed to score, freeze or explain. Only the exporters need Google's clients:

```bash
pip install google-api-python-client google-auth google-auth-oauthlib   # Search Console
pip install google-analytics-data                                       # GA4, optional
```

Edit `config.json`: set `property`, and set `brand_terms` to every spelling, spacing variant and misspelling of your brand.

**Credentials.** A service-account key or OAuth client secrets. A service-account key is *not* access on its own — its `client_email` must be added as a user on the property in Search Console.

---

## Quick start

```bash
S=search-visibility-index/scripts

# 0. Prove access before anything long-running
python3 $S/gsc_export.py --config config.json --check

# 1. Confirm the brand split — the one input that can't be derived
python3 $S/visibility.py --config config.json audit-brand \
    --baseline data/baseline_query.csv

# 2. Export: 90-day baseline, then a rolling window per ISO week
python3 $S/gsc_export.py --config config.json \
    --start 2026-05-13 --end 2026-08-10 \
    --out-prefix data/baseline --dimensions query
python3 $S/gsc_export.py --config config.json \
    --windows 2026-06-29:2026-09-27 --out-dir data/windows

# 3. Freeze the basket, weights and curve
python3 $S/visibility.py --config config.json freeze \
    --baseline data/baseline_query.csv --label 2026-Q3
python3 $S/visibility.py --config config.json freeze-branded \
    --baseline data/baseline_query.csv --label 2026-Q3

# 4. Score
python3 $S/visibility.py --config config.json series  --dir data/windows --out series.csv
python3 $S/visibility.py --config config.json branded --dir data/windows --out branded.csv

# 5. Find out what actually moved — not optional
python3 $S/visibility.py --config config.json explain --dir data/windows
```

---

## How it works

```
Visibility = Σ(wᵢ × CTR(pᵢ)) / ((Σ wᵢ) × CTR(1)) × 100
```

Three things are frozen at baseline and never recomputed, each closing one way the index could report a loss as stability:

| Frozen | Closes |
|---|---|
| **Basket** | The shrinking denominator. A collapsed query stays in the denominator, where its absence costs the score |
| **Weights** | Circularity. A weight anchored outside the measured period can't shrink as the query falls |
| **CTR curve** | The moving ruler. Recompute it and a real CTR gain gets absorbed into the instrument instead of measured by it |

Only position varies. An index is interpretable only when exactly one input moves.

The curve is derived from your own data — bucket query rows by rounded position, pool clicks and impressions, divide — so it reflects your SERPs and your snippets rather than a published average.

### The curve trap

Build that curve from *all* queries and you build a **brand curve**, then use it to score non-branded terms. Brand terms sit at position 1 with click rates many times the non-branded rate, so CTR(1) becomes a ceiling no ordinary query can reach, every index value compresses toward zero, and anything crossing into the top two is credited with a jump it never earned.

On one property the all-queries curve read 8.98% / 8.14% / 0.97% for positions 1–3 — an apparent cliff between 2 and 3. Non-branded only, it read 4.92% / 4.26% / 2.90%: a smooth decline, no cliff. The cliff *was* the brand terms. Under the contaminated curve a single keyword appeared to drive 92% of a quarter's gain; under the correct one its contribution exceeded the whole net move, because everything else had declined. Same data, opposite conclusion about the basket's health.

`freeze` builds the curve from non-branded rows and validates it. If the curve doesn't fall with position it tightens the phantom filter and retries, then refuses with a diagnosis rather than emitting a number that means nothing.

### The phantom filter

Queries whose clicks fall far below what their position predicts aren't visibility — they're impressions you can never convert. On one property these held **90% of all impressions and produced 18% of clicks**: coupon and deal pages ranking first and earning nothing. On a clean B2B property there may be none, and absence isn't an error.

### Why branded needs a different metric

A property that owns its brand sits at position 1 every week — one quarter ran median 1.00 in all thirteen weeks. There's no ranking movement to measure.

```
Capture = Σ(wᵢ × CTRᵢ) / Σ(wᵢ × CTR_baselineᵢ) × 100
```

100 means performing exactly at baseline. Demand sits **beside** capture, never inside it: a campaign should move demand without moving capture, and a title regression should do the reverse. Blended, both disappear.

Position is kept only as a tripwire. Above ~2.0, something structural broke — deindexing, a migration fault, a penalty. A flat reading is the correct reading.

---

## Limitations

Stated up front, because they don't go away with better implementation.

- **Anonymized queries.** Low-volume queries are withheld, so query rows cover ~35–45% of clicks. The basket skews to head terms. Measure the gap and publish it.
- **The basket ages.** New terms never enter. Rebuild once or twice a year; a rebuild starts a **new series** that isn't continuous with the old.
- **Markets need separate everything.** CTR differs across markets by multiples at the same position — one property showed 1.07% in Bangladesh against 0.44% in Germany at near-identical average position, and 10× between US and Bangladesh. One complete set of artifacts per market. Never share a curve. A multi-market deployment costs N× the setup.
- **Generic brand names.** Word-boundary matching plus exclusions handles most cases, but a brand called *Cart* or *Shift* needs careful exclusions. Run `audit-brand` and read the near-misses.
- **Small properties.** The curve needs roughly 1,000 impressions per position bucket. Below that, widen into bands or accept a published curve and say so.
- **Not a vendor score.** Different keyword universe, different click model, different scale. Call it *a weighted search visibility index, fixed basket*.

---

## Running it with an AI agent

`SKILL.md` carries the operating instructions — the sequence, the guard rails, and the refusals.

The rule that matters most: **never page bulk query data through a model's context.** One 28-day window is 25,000–50,000 query rows and the query+date export is up to 28× that. At ~35 tokens a row, a single window costs about a million tokens; a quarter is unreadable. The scripts write CSVs to disk and print short summaries — the agent reads the summary.

The skill defines three modes:

| Mode | Situation | Behaviour |
|---|---|---|
| **A** | Shell with network | Run the scripts, read only the summaries |
| **B** | Shell, no network (most sandboxes block `oauth2.googleapis.com`) | Hand the user exact commands, then score offline — the analysis is stdlib-only |
| **C** | API/MCP tools only, no shell | **Refuse the method.** A 1,000-row limit finds 60–75% of the basket and the missing queries score as zero, indistinguishable from a collapse. Offer a labelled watchlist instead |

Mode C is the important one. The failure mode isn't an error message — it's a plausible-looking line that moves on truncation instead of rankings.

---

## Repo layout

```
.
├── README.md
└── search-visibility-index/        the skill
    ├── SKILL.md                    agent instructions and guard rails
    ├── config.example.json         annotated config template
    ├── references/
    │   ├── method.md               full method, worked cases, limitations
    │   └── verification.md         checklist before reporting anything
    └── scripts/
        ├── visibility.py           freeze / score / explain  (stdlib only)
        ├── gsc_export.py           Search Console exporter
        └── ga4_export.py           GA4 sessions exporter
```

### Commands

| Command | Does |
|---|---|
| `audit-brand` | Shows what the brand terms catch, and the near-misses. Run before freezing |
| `freeze` | Phantom filter, CTR curve, non-branded basket and weights |
| `freeze-branded` | Branded basket, baseline CTRs, segments, zero-click watchlist |
| `series` | Non-branded index, one row per window |
| `branded` | Capture, demand and segment series |
| `explain` | Per-query decomposition, concentration, reliability flags |
| `pages` | Page-level cross-check — no anonymisation gap |

---

## Verification

`references/verification.md` is the checklist. Two checks can't be automated: the page-level cross-check needs a `page` export, and **somebody has to search the top mover manually and look at the real SERP**.

That isn't ceremony. On one property a 27-point "branded visibility collapse" survived several layers of analysis and died in thirty seconds when someone searched the terms and saw the site ranking first. The data was correct; the statistic was misleading.

---

## License

MIT. See [LICENSE](LICENSE).
