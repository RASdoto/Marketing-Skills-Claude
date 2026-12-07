# Tonality Builder

A Claude skill that captures how a specific author writes, stores it as a reusable **voice profile**, and uses that profile to (a) write new content in the author's voice and (b) identify which author wrote a given piece.

It is built for multi-author blogs (currently FluentCart and Fluent Support), where the house style guide makes everyone sound alike and the goal is to keep each writer recognisable — including writers whose style is plain, informal or "weak". The skill records the author as they are; it never upgrades them.

**Success metric: identification accuracy.** A profile is only good if (1) the author's own unseen writing is matched back to them, and (2) content generated from the profile, on any model, is matched back to the same author and to no one else.

---

## What it does

| Mode | Trigger | Output |
|---|---|---|
| **BUILD** | Sample posts from a new author | A voice profile, saved as a skill after your review |
| **UPDATE** | New samples for an existing author | A revised profile with a dated changelog |
| **APPLY** | A content skill (e.g. `/fc-blog-content`, `/fs-blog-content`) is asked to write as a named author | A writing brief, the draft, then a voice check on the draft |
| **IDENTIFY** | "Who wrote this?" / "Does this sound like X?" | A ranked attribution with scores, evidence and a verdict |
| **VALIDATE** | You want to measure accuracy | Holdout, cross-model and swap tests with a confusion matrix |

Example prompts:

```
Build a voice profile for Rasel from these three posts.
Write a FluentCart comparison blog on Stripe vs PayPal in Ariful's voice.
Who wrote these passages? (attach a file)
Here's new writing from Rasel — update his profile.
```

---

## Core ideas

### Three layers
Every sample is split into three layers. Only the third identifies an author.

1. **Craft baseline** — what any competent writer or default LLM does (short paragraphs, descriptive H2s, answer-first intros). Recorded, never scored.
2. **House layer** — what the publication's style guide or generation skill imposes (TL;DR blocks, citation rules, banned words, CTA formats). Excluded from the fingerprint.
3. **Signature layer** — the author's own choices. This is the profile.

### Sentences as equations
A sentence is modelled as:

```
surface sentence = f(intent, position, reader state, stakes, subject polarity) + idiolect
```

So the profile doesn't store "uses short sentences"; it stores **move rules** — what the author does *when* making a claim, conceding, arguing against something, revealing hidden information, building a value proposition, or closing:

```
WHEN     the situation (e.g. a caveat needs flagging)
DOES     the move the author makes
SHAPE    the template, with variables
EVIDENCE quotes from the samples
STRENGTH always / usually / sometimes
NEVER    what this author avoids here
```

### AI-generation gate
Before building, the samples are screened for heavy AI generation. A profile built on AI output captures the model, not the author, and different authors' profiles then converge. If samples look AI-heavy, the skill asks before going further. Phrases that come from an author's own AI voice prompt are kept as a separately marked **prompt layer**, verified against their non-AI writing.

### Anti-overlap
Each profile carries **angle defaults** (thesis tendency, what it leads with, structure preference, example sourcing). Two authors given the same brief should produce different angles and structures, not just different wording, so the drafts don't compete for the same SEO footprint or trip plagiarism checks.

---

## Profile structure

Each profile is a standalone `SKILL.md` (`voice-<slug>`) with these sections:

1. **Who is talking** — a short portrait of the writer and their reader.
2. **Invariants** — traits present in every sample.
3. **Move rules** — the WHEN/DOES/SHAPE rules for 12 rhetorical moves.
4. **Mechanics** — rhythm, punctuation, person.
5. **Lexicon** — signature words, never-words, syntactic quirks to preserve.
6. **Context translation** — how the voice flexes for marketing, technical, review, opinion, how-to, announcement and social content (marked *observed* or *inferred*).
7. **Angle defaults** — the anti-overlap layer.
8. **Craft baseline and house layer** — what to ignore.
9. **Fingerprint** — 8–17 weighted discriminators (weight 3/2/1, each marked *robust* or *fragile* across models), anti-markers, and a JSON baseline of stylometric numbers including a function-word vector.
10. **Generation brief** — a paste-ready instruction block with voice anchors.

Profiles also carry **era notes** when an author's style drifts over time (for example, one author's "not X, it's Y" rate went from near zero in 2023 to 2–3 per 1,000 words in 2026). Eras are noted separately rather than averaged together.

---

## Identification procedure

IDENTIFY is deliberately conservative: a wrong attribution is worse than "none".

0. **Check format, genre, house template and era.** Flattened text makes rhythm unknown; announcements shift person and register; template output is scored on its residue only; recent text is scored against the right era.
1. **Neutralise topic.** Subject matter isn't authorship.
2. **Score blind.** Mark each discriminator present / absent / contradicted / unknown, with quoted evidence. Exact phrases count in full, generic versions count for half, and a pattern is credited to the author who *opens* it, not to one whose phrase it happens to echo. Anti-markers fire only on their exact form.
3. **Compute scores** — present weights minus contradicted weights, minus 2 per anti-marker, over total possible weight.
4. **Add the numbers** — `stats` against each baseline, and `delta` (function-word distance). On intact passages over 1,000 words, the `delta` winner gets a small bonus if it already has a specific hit; numbers never attribute on their own.
5. **Verdict** — **Attributed** (top ≥ 0.40, margin ≥ 0.10, at least one specific weight-3 hit), **Probable** (leads but misses a condition), or **None of the stored profiles**.
6. **Retire test passages** — once the answer is known, passages are logged and folded into training data so they're never reused as blind tests.

---

## Tooling: `voiceprint.py`

A dependency-free Python 3 script, embedded in the skill's `SKILL.md` (Appendix) and written to `/tmp/voiceprint.py` at run time.

```bash
python3 voiceprint.py stats   FILE...                              # rhythm, MATTR, punctuation/pronoun rates, openers, AI tells, function words
python3 voiceprint.py stats   --no-fw FILE...                      # same, without the function-word vector
python3 voiceprint.py screen  FILE...                              # AI-generation heuristics + phrases recurring across samples
python3 voiceprint.py delta   --profiles A.json B.json --text FILE # function-word distance to each profile baseline
python3 voiceprint.py overlap DRAFT_A DRAFT_B                      # 5-gram Jaccard + identical sentences (anti-plagiarism / SEO)
```

Targets for `overlap` between two authors' drafts on the same topic: 5-gram Jaccard under 0.02 and no identical sentences.

The numbers are evidence, not verdicts. Surface statistics are the weakest signal across models; rhetorical moves transfer much better.

---

## Repository layout

```
.
├── README.md                     ← this file (not part of any skill)
├── tonality-builder/
│   └── SKILL.md                  ← the builder: modes, procedures, profile template, index, embedded script
├── voice-rasel-siddiqe/
│   └── SKILL.md                  ← author profile
├── voice-author-2/
│   └── SKILL.md                  ← author profile (name pending)
└── voice-ariful-basher/
    └── SKILL.md                  ← author profile
```

Each folder is an independent skill. `tonality-builder` holds a **profile index** listing every author, their slug, where the profile lives and its version; IDENTIFY uses the index to know which profiles exist. A profile can also live inside `tonality-builder` itself (between the `## Author profiles` heading and the `<!-- PROFILES-END -->` anchor) — useful for a small roster.

## Installing

1. Copy each skill folder into your skills directory (or upload it via Claude's skill settings).
2. Install `tonality-builder` plus whichever `voice-*` profiles you need.
3. Content skills such as `fc-blog-content` and `fs-blog-content` pick up a profile automatically when a brief names an author.

In Claude, changes are saved through the skill-review card rather than by editing files on disk. When changes are made there, re-export the updated `SKILL.md` files to this repo to keep it in sync.

---

## Adding a new author

1. Gather **at least 3 samples and about 3,000 words**, ideally across 2+ content types. Note each sample's date.
2. Hold back one sample you don't show Claude — it becomes the validation test.
3. Ask Claude to build the profile. Confirm the AI-screen result, and choose whether the profile lives in `tonality-builder` or as its own `voice-<slug>` skill.
4. Save the proposed skill(s), then add the new folder to this repo.
5. Run IDENTIFY on the held-back sample.

## How APPLY resolves conflicts

When a content skill writes in an author's voice, rules are prioritised:

1. Facts, product claims, legal and brand compliance (calling skill) — always win.
2. Hard structural requirements (required sections, keyword placement, CTA targets) — win.
3. **Author voice** — beats the calling skill's generic style preferences, unless a rule is marked non-negotiable. Conflicts are noted in the output.
4. Craft baseline fills the rest.

After drafting, the draft is run through IDENTIFY; the target author must rank first with a clear margin and no anti-markers, or the draft is revised (up to two passes).

---

## Validation status

| Date | Test | Result | Main causes of misses |
|---|---|---|---|
| 2026-11-26 | Blind sets 1 + 2 | 2 / 6 | Genre-blind anti-markers on an announcement; missing unedited-draft markers; house-template output |
| 2026-11-26 | Blind test 2 | 3 / 7 | Author style drift (2023 vs 2026); template output treated as unattributable; an echoed phrase credited to the wrong author |

Both tests ran **before** the fixes they prompted (era notes, the format/genre/template step, specific-over-generic scoring, the three-tier verdict, and a corrected contrast-frame counter). Every passage used so far has since been folded into the profiles, so **current accuracy is unmeasured** — the next step is a fresh blind set of unseen passages, including cross-model generations.

## Known limitations

- **House-template posts** carry little author signal; verdicts on them rest on a small residue and are usually *Probable* at best.
- **Short passages** (under ~800 words) skip `delta` and lean entirely on move rules.
- **Fragile features** (punctuation rates, sentence-length stats) are halved when the text is suspected to come from a different model.
- **Era drift** requires recent samples; a profile built only on old posts will under-recognise an author's current writing.
- Random typos are recorded for identification but are not reproduced in generated content.
