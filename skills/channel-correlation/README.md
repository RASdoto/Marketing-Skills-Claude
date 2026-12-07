# marketing-correlation-analysis

**Did that marketing activity actually move anything?**

A Claude skill, plus a standalone Python engine, for testing whether marketing effort measurably moved an outcome — and refusing to say yes when it didn't.

Most correlation analysis of marketing time series is wrong in a way that is invisible from the output. This repo exists because of one number: on series as autocorrelated as real marketing data, **the standard approach — scan the lags, take the strongest correlation, read off the p-value — declares a confident finding on 96–100% of pairs that have no relationship at all.** Measured on real marketing series with a circular-shift null, it still fires on about a quarter.

The engine here comes in at 2–8% on the same test, and ships with the test so you can verify that claim yourself in under a minute.

---

## Contents

- [What this does](#what-this-does)
- [What it does not do](#what-it-does-not-do)
- [Install](#install)
- [Verify before you trust it](#verify-before-you-trust-it)
- [Quick start](#quick-start)
- [Input format](#input-format)
- [The method](#the-method)
- [Reading the results](#reading-the-results)
- [Repository layout](#repository-layout)
- [API reference](#api-reference)
- [Requirements](#requirements)
- [Why a skill and not just a library](#why-a-skill-and-not-just-a-library)
- [Provenance](#provenance)

---

## What this does

Answers one question, defensibly: **did this activity measurably move this outcome, and with what delay?**

The output is a **matrix of verdicts**, not of correlation coefficients. Each cell carries a lag, a coefficient, a sample size, an empirical p-value, an FDR-adjusted p-value, and a verdict stating whether the result may be acted on:

```
Q5 - BRAND DEMAND -> SALES   (n up to 193)
============================================================================
     input outcome  best_lag   rho   n  p_emp  p_adj      verdict
  bvG_impr  orders        24 0.290 188 0.0012 0.0120    CONFIRMED
  bvG_impr revenue        24 0.289 188 0.0025 0.0125    CONFIRMED
  bvC_impr  orders        23 0.281 189 0.0112 0.0280    CONFIRMED
  bvC_impr revenue        23 0.275 189 0.0087 0.0280    CONFIRMED
   bvC_pos  orders        19 0.206 193 0.1498 0.2996 INSUFFICIENT
bvC_clicks revenue        23 0.195 189 0.2871 0.4709 INSUFFICIENT
...
  10 tests - expected by chance at the 0.10 threshold: ~1.0; observed SUGGESTIVE: 0
```

Typical questions it handles:

- Does social / content / email effort drive sales, installs or signups?
- Does brand visibility correlate with revenue?
- What are the predictors of sales in this data?
- Which channel actually translated into outcomes?
- Does effort change the time to each milestone?

## What it does not do

- **Not attribution.** It cannot say a post caused a purchase or assign revenue to a touchpoint. It establishes whether two series move together with a consistent delay, after removing everything that makes unrelated series appear to.
- **Not forecasting.** A confirmed leading indicator and a useful forecasting variable are different things, and this method regularly finds the first without the second.
- **Not a rescue for thin data.** On most real datasets the primary output is a defensible null.

That last point is the design intent, not a disclaimer. **A null is a deliverable.** The failure mode this exists to prevent is the one where the analysis gets loosened until something passes, and then gets presented.

---

## Install

### As a Claude skill

Download `marketing-correlation-analysis.skill` from this repo and save it to your Claude profile, or place the unpacked `marketing-correlation-analysis/` directory in your skills folder:

```bash
# Claude Code / Cowork
unzip marketing-correlation-analysis.skill -d ~/.claude/skills/
```

The skill triggers on correlation, channel-effect, brand-measurement and sales-predictor questions. It can also be invoked by name.

### As a plain Python library

The engine has no dependency on Claude and is useful on its own:

```bash
git clone <your-org>/marketing-correlation-analysis
cd marketing-correlation-analysis
pip install numpy pandas scipy
python3 marketing-correlation-analysis/scripts/engine.py --selftest
```

---

## Verify before you trust it

```bash
python3 scripts/engine.py --selftest --trials 100 --surrogates 200
```

```
Null calibration - 100 pairs, no true relationship, AR(1) phi=0.9, n=200, lags 0-28
  naive  (best-lag parametric p, uncorrected) : 98.0%  <- unusable
  engine (Sidak + phase-randomised null)      : 2.0%

  PASS - engine false-confirm rate within tolerance.
```

The self-test generates pairs of series with **no relationship built in**, matched to the autocorrelation of real marketing data. Every "finding" is false by construction. Run this once per environment. If the engine rate is not in single digits, something is broken and no result from it should be reported.

This is the whole argument for the repo. Everything else is bookkeeping around it.

---

## Quick start

```python
import sys
sys.path.insert(0, "marketing-correlation-analysis/scripts")

import pandas as pd
from engine import noise_ceiling, trend_audit, prep, run_block

panel = pd.read_csv("daily_panel.csv", parse_dates=["date"])
panel["dow"] = panel.date.dt.dayofweek

# 1. Is the outcome measurable at all?
print(noise_ceiling(panel.orders))
# {'mean': 2.06, 'var': 3.19, 'noise_share': 0.646, 'max_r2': 0.354, 'note': ''}
#  -> 65% of daily variance is arrival noise. Nothing can explain it.
#     Aggregate to weekly, or treat daily nulls as inconclusive.

# 2. What was trending? Print this before any result.
COLS = ["soc_impr", "soc_posts", "blog_clicks", "brand_impr", "orders", "installs_added"]
print(trend_audit(panel, COLS))

# 3. Condition every series the same way: strip weekday means, then detrend.
frame = prep(panel, COLS)

# 4. Run a block. Pre-register the lag window from a mechanism.
res = run_block(
    "Q1", "Channel effort/performance -> SALES", frame,
    [(c, "orders", 0, 28) for c in ["soc_impr", "soc_posts", "blog_clicks"]],
)

res.to_csv("correlation-results.csv", index=False)
```

`run_block` handles the lag scan, the Šidák correction for having scanned, the 800-surrogate phase-randomised null, the Benjamini-Hochberg correction at q=0.10, and verdict assignment. Keep questions as separate named blocks — FDR is applied per block, and it is what makes the output readable.

---

## Input format

One row per day, no gaps, with a `dow` column:

| date | dow | soc_posts | soc_impr | blog_clicks | brand_impr | orders | revenue | installs_added |
|---|---|---|---|---|---|---|---|---|
| 2026-01-01 | 3 | 2 | 418 | 209 | 103 | 3 | 891.0 | 24 |
| 2026-01-02 | 4 | 0 | 112 | 187 | 105 | 5 | 1485.0 | 19 |
| 2026-01-03 | 5 | 0 | 64 | 141 | 109 | 0 | 0.0 | 31 |

Three rules on building it:

1. **Zero-activity days are zeros, not missing.** A default `how="left"` join that leaves them as `NaN` removes exactly the low-activity days. This is the single most consequential silent bug in the method — it has moved both a coefficient and its lag by a factor of three. Fill explicitly, then assert `len(panel) == window_days`.
2. **One window every source covers.** Truncate everything to it and report coverage per series.
3. **Exclude launch and anomaly periods.** A launch makes every series rise together for unrelated reasons and manufactures confirmations wholesale.

---

## The method

| Step | What | Why it is there |
|---|---|---|
| 0 | Coverage map, common window, steady state only | Catches more problems than any statistical technique |
| 1 | Noise ceiling, `1 - mean/var` | Decides whether the question is answerable, and what a null means |
| 2 | Trend audit, then linear detrend | Two series drifting together correlate above 0.9 on nothing |
| 3 | Strip per-weekday means | Working-week shape alone correlates any two business metrics |
| 4 | Lag scan over a **pre-registered** window | Never widened because nothing appeared inside it |
| 5 | Šidák over `n_lags/3` effective lags | Scanning 29 lags and keeping the best is 29 chances to be wrong |
| 6 | 800 phase-randomised Fourier surrogates | The fix that takes the false-confirm rate from ~98% to ~2% |
| 7 | Benjamini-Hochberg FDR at q=0.10, per block | Testing 27 pairs and highlighting the best is the same error one level up |
| 8 | Verdict tiers | Separates what may be acted on from what may not |
| 9 | Negative Binomial GLM, scored out-of-sample | Single-pair tests cannot tell you whether inputs add anything jointly |

### Why phase randomisation

A parametric p-value asks: *how unlikely is this correlation if every observation were independent?* Marketing series are smooth — today's impressions resemble yesterday's — so the premise is false and the answer is meaningless.

Phase randomisation asks the question that actually matters: *how often does a series that looks exactly like this one — same power spectrum, same autocorrelation — but is unrelated to the outcome, produce a correlation this strong?* Scramble the Fourier phases, keep the amplitudes, re-run the whole scan, and count.

### Verdict tiers

| Verdict | Rule | Act on it? |
|---|---|---|
| **CONFIRMED** | survives FDR, positive ρ | Yes |
| **CONTRADICTED** | survives FDR, negative ρ | Yes — investigate the mechanism first |
| **SUGGESTIVE** | `p_emp ≤ 0.10`, fails FDR | **No.** Re-test target only |
| **INSUFFICIENT** | neither | No |

`run_block` prints the expected-by-chance count beside the observed Suggestive count, because at a 10% threshold across K tests roughly `0.1·K` are expected from chance alone. **Suggestive is not a soft yes.**

---

## Reading the results

The full guide is in `references/interpretation.md`. The part that governs everything else:

| Outcome noise share | A null result means |
|---|---|
| Under 10% | **A real finding.** Not moving this outcome at current volume |
| 10–40% | Probably a null; aggregate and re-test |
| Over 50% | **Inconclusive, not a null.** You cannot tell — fix resolution first |

"Social does not move installs" is a finding when installs carry 2% noise. "Social does not move daily orders" is not a finding when daily orders carry 65% noise; it is an admission that daily orders cannot answer the question. The two need different sentences in a report.

A few of the cell readings:

- **Brand demand → revenue confirmed** — demand creation is the live lever; the lag is a leading-indicator window.
- **Nothing → brand demand** — an instrumentation gap, not a null. The work is happening somewhere unmeasured: installed base, directory presence, third-party mentions, word of mouth.
- **Capture falls, demand flat** — not a marketing problem. Route to SEO.
- **Outcome B leads A at a short lag while A → B fails** — the two are not a pipeline. Separate funnels, separate populations.
- **A coefficient significant only when a collinear partner enters the model** — specification artifact. Check it alone; if it shows nothing there, it is not a finding.

### Brand measurement

Demand and capture are different variables and blending them loses both:

| Quantity | Measured by |
|---|---|
| **Demand** | Branded search **impressions** |
| **Capture** | Branded **CTR** vs a frozen per-query baseline |
| **Position** | Volume-weighted **median** daily position — tripwire only, never a KPI |

**Use impressions for brand demand, never clicks.** When an AI Overview or knowledge panel answers the query, the demand exists and the click does not. Clicks measure the SERP's layout; impressions measure the intent underneath.

---

## Repository layout

```
.
├── README.md                                 (this file)
├── marketing-correlation-analysis.skill      packaged for install
└── marketing-correlation-analysis/
    ├── SKILL.md                              method, inputs, workflow
    ├── scripts/
    │   └── engine.py                         the whole pipeline + self-test
    └── references/
        ├── interpretation.md                 what each result means operationally
        ├── traps.md                           19 traps, each with its cost and fix
        └── reporting.md                       document structure and reporting rules
```

`references/traps.md` is worth reading even if you never run the skill. Every entry has silently changed a published number in practice, and each carries the symptom, the numeric cost and the fix.

---

## API reference

All in `scripts/engine.py`.

### Conditioning

| Function | Returns |
|---|---|
| `strip_dow(s, dow)` | Series with per-weekday means removed |
| `detrend(v)` | Array with a linear trend removed |
| `prep(df, cols, dow_col="dow", do_detrend=True)` | Frame with every column conditioned identically |
| `noise_ceiling(s)` | `{mean, var, noise_share, max_r2, note}` |
| `trend_audit(df, cols)` | DataFrame of ρ vs time, p, n per series |

### Testing

| Function | Returns |
|---|---|
| `scan(x, y, lo, hi, min_n=25)` | `(best_lag, rho, p_scan_corrected, n)` |
| `phase_surrogate(x, rng)` | One surrogate preserving spectrum and autocorrelation |
| `empirical_p(x, y, lo, hi, r_obs, n_sur=800)` | Surrogate-based p-value |
| `bh(p)` | Benjamini-Hochberg adjusted p-values |
| `verdicts(t, q=0.10)` | Table with `p_adj` and `verdict`, sorted |
| `run_block(name, question, frame, pairs, n_sur=800, q=0.10)` | Full block as a DataFrame |
| `selftest(n_trials=100, ...)` | `{trials, naive_rate, engine_rate}` |

`pairs` is a list of `(input_col, outcome_col, lag_lo, lag_hi)`.

### Performance

`empirical_p` pre-ranks the input once and reuses it across surrogates, which takes an 800-surrogate block from minutes to seconds. A 10-pair block at 800 surrogates runs in a few seconds on a laptop; the self-test at 100 trials takes about a minute.

---

## Requirements

- Python 3.9+
- `numpy`, `pandas`, `scipy`
- `statsmodels` — only for the multivariate GLM step (step 9), not needed for the correlation engine

---

## Why a skill and not just a library

The statistics are the easy half. The failures that actually reach published numbers are procedural: a join that drops zero days, a lag window widened after the fact, a launch month left in, a brand query set missing the spaced form, a coefficient that is only significant in company, a suggestive result quoted as a finding.

A library cannot stop any of those. The skill format carries the procedure alongside the code — the pre-registration discipline, the trap checklist, the reporting rules, the instruction to run the self-test before trusting output — which is where most of the value is. The engine is the part you can verify; the procedure is the part that keeps you honest.

Use the engine standalone if you prefer. Read `references/traps.md` either way.

---

## Provenance

Built from a real engagement: 212 days of daily data across five channels and four outcomes, 83 lag-scanned tests, four confirmed findings. The trap list is not hypothetical — every entry is a bug that was found, measured and fixed during that work, and several of them had already changed a number that had been reported.

The method's own summary of that engagement is a reasonable advertisement for what it is for: **four confirmed results out of 83 tests, zero of them from the 67 channel-input tests, one well-supported instrumentation recommendation, and a defence of a team whose primary metric had collapsed for reasons outside their control.** A less careful method would have produced a longer document and a worse one.

---

## License

<!-- Add your license here. MIT is a reasonable default for this kind of utility. -->
