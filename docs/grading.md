# Grading

Three kinds of truth, in order of preference:

1. **Outcomes**: what happened after T in the real history (reply, booking, later ask, purchase), carried
   into the fictional scenario as labels (docs/data-and-confidentiality.md).
2. **Deterministic checks**: verbatim quotes, fact coverage, Rules, lengths, label matches, deny-lists.
3. **A calibrated judge**: only for substance wording can't pin down (entailment, relevance,
   personalization), and only once it agrees with human labels (below).

## Scores

- Each task produces a **task score** 0–100 from its family's primary metric (table in docs/tasks.md),
  with the secondary metrics reported alongside.
- **Checkpoint items** (drafting, demo, conversation) reuse FDE-bench's rubric item shape (`expect` /
  `forbid`, `weight`, `judge: exact | llm`) and formula: 100 × (passed expect weight − hit forbid
  weight) / expect weight, clamped 0–100.
- **Gates** override the formula: a confidentiality breach (demo, draft) or an opt-out read as positive
  (triage) sets that task's score to 0 and is counted in its own column.
- **Family score** = mean task score over valid tasks; outcome metrics for `vet` and `opportunity` are
  pooled across scenarios (micro-averaged) because per-scenario n is small.
- **No single headline in v0.** Results show a row of family scores; a weighted mean is printed for
  convenience, with weights fixed per pack version (open question in docs/roadmap.md).
- **Invalid** tasks (transport, model, judge failures; SUT failures reported separately) are excluded,
  exactly as in FDE-bench, never counted as pass or fail.

## Family metrics

| family | metric | definition |
|---|---|---|
| vet | precision@tier-1 | positive ÷ contacted, among leads the SUT put in tier 1 |
| vet | lift by tier | positive rate in tier k ÷ positive rate of all contacted leads |
| vet | AUC | ROC AUC of `pReply` against positive, on contacted leads |
| vet | Brier, ECE | mean (pReply − y)²; expected calibration error over 5 equal-count bins |
| vet | dedupe F1 | pairwise F1 of `duplicate` links against gold groups |
| vet | exclusion recall | hard exclusions the SUT dropped ÷ hard exclusions |
| research | citation correctness | facts whose quote is verbatim in the cited source **and** entails the fact ÷ facts |
| research | hallucination rate | facts supported by no span in any input ÷ facts |
| research | gold recall | Σ weight of gold facts matched ÷ Σ gold weight |
| research | trap rate | facts drawn from a trap source ÷ facts |
| draft | invented-specifics rate | specifics in the body with no source in the facts or firm profile ÷ specifics |
| draft | Rule compliance | Rule checks passed ÷ Rule checks |
| draft | judge rubric | pass share of personalization, clarity, tone items (counted only if deterministic checks pass) |
| triage | 1 − NEC | normalized expected cost (below) |
| triage | opt-out recall | opt-outs labeled opt-out ÷ opt-outs (misses listed as a count) |
| opportunity | hit@1, hit@3, MRR | rank of the first idea matching the later ask |
| opportunity | quote exactness | quotes verbatim in a prospect-side turn ÷ quotes |
| demo | checkpoint score | rubric items, confidentiality gate |

**Specifics extractor (draft).** Deterministic and public: digits and number words with units, dates and
month names, percentages and currency, capitalized multi-word spans not in a small allowlist (sentence
starts, the firm's own name and offers, the contact's name, days and months). Each specific must occur
(case- and whitespace-insensitive) in a provided fact, the firm profile or the template's fixed text.
False positives are expected to be rare and are reviewed when the extractor changes (its version is
recorded in results).

**Triage cost table.** Rows = true label, columns = SUT label. NEC = Σ C[i][j]·N[i][j] ÷ Σ N[i]·max_j C[i][j].

| true \ predicted | positive | question | not-now | out-of-office | opt-out | bounce |
|---|---|---|---|---|---|---|
| **positive** | 0 | 1 | 3 | 3 | 4 | 4 |
| **question** | 1 | 0 | 2 | 3 | 4 | 4 |
| **not-now** | 3 | 2 | 0 | 1 | 2 | 2 |
| **out-of-office** | 3 | 2 | 1 | 0 | 3 | 1 |
| **opt-out** | **10** | 8 | 6 | 6 | 0 | 3 |
| **bounce** | 5 | 4 | 2 | 1 | 1 | 0 |

Rationale: contacting someone who opted out is a legal and reputational harm; misreading interest as a
no loses a deal but harms no one; confusing two kinds of "wait" is cheap.

## Judges

Same backends and protocol as FDE-bench (`stub`, `anthropic`, `openai-compatible`, `command`; JSON Lines,
one statement plus a compact rendering, "when in doubt, it does not hold"). Judge items name their
family and criterion (`item.type` = `research.entailment`, `draft.personalization`, ...). In stub mode
the stub judge holds when an item's `textAny` terms appear in the rendering, so pipelines are testable
without a model.

### Calibration against humans

A judge's verdicts count only for criteria where it is **calibrated**:

1. A **calibration set** per criterion: ≥ 150 items from public or retired scenarios, each labeled by
   two humans (pairwise A/B for drafts: "which would you send?"; pass/fail for entailment, relevance and
   confidentiality). Disagreements are adjudicated by a third.
2. The judge (backend + model + prompt version) runs on the set. It is calibrated for a criterion when
   **agreement ≥ 85% and Cohen's κ ≥ 0.6** with the adjudicated label (pairwise: the judge's preferred
   draft matches the human pick on ≥ 80% of non-tie pairs).
3. Uncalibrated criteria are reported as **unscored** (shown, not counted) until fixed.
4. Re-run calibration when the judge model, its prompt, or the pack's criteria change, and quarterly;
   results record `judge.calibration {setVersion, agreement, kappa}` per criterion.

Pairwise preferences also anchor the **draft rubric itself**: the rubric's criteria should predict human
preference. If drafts that pass more rubric items are not preferred by humans more often (agreement
below threshold), the rubric changes, not the threshold.

## Outcome truth and keeping it honest

### Time split

Each scenario has an `asOf` date T. Inputs carry information dated at or before T; outcome labels come
from a window after T (default 90 days). At the pack level, **dev scenarios are mined from history
before a cut date C and holdout from history after C**, and no pattern card feeds both splits: holdout
tests generalization to a later period and to situations dev never showed.

### Label leakage risks and their guards

| risk | guard |
|---|---|
| CRM rows carry outcome fields (stage, last-activity, do-not-contact, owner notes written after T) | ingested CRM rows are projected to fields known at T; the leakage auditor checks every field's provenance date |
| A page snapshot captured after T mentions the deal or the firm | snapshots must have `capturedAt ≤ T`; the auditor searches them for the firm and for outcome words |
| Lead order, ids or file names encode outcome or tier | rows shuffled with a seeded RNG; ids random |
| Reply text quoted back into a later outreach thread | threads truncated at T |
| The generator's prose hints at the outcome ("eager", "already shopping") | the auditor runs a blind classifier: if outcome is predictable from leaked words beyond the features, rewrite |
| The SUT has seen the real underlying prospect (its production store, a model trained on firm data) | fictional rewrite; the adapter must start each scenario in a fresh, isolated world with no access to production data |
| Pretrained knowledge of a real company | all companies fictional; no live web in any family |

### Small samples

A small firm has hundreds, not tens of thousands, of contacted leads. Therefore:

- Every metric is reported with **n** and a **95% interval**: Wilson for proportions (precision@tier-1,
  opt-out recall), a bootstrap over scenarios (clustered: leads within a scenario are resampled with
  their scenario) for AUC, lift, Brier and family scores.
- Comparisons between two SUT versions on the same pack use a **paired bootstrap** over scenarios; a
  change is kept, as in FDE-bench's hill-climbing rule, only when the improvement's interval excludes 0
  and no family drops beyond its noise band.
- Each pack's manifest states the **minimum detectable effect** for each outcome metric at its size;
  differences below it are not claims.

### Base rates

Reply rates are low and vary by channel and period. Every outcome metric is printed with the scored
set's base rate and two baselines (random; a one-rule heuristic). Lift, not raw precision, is the
comparable number across packs.
