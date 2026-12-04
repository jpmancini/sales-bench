# Operating the bench, v0 deliverable, roadmap

## Running continuously

| run | when | what it catches | cost |
|---|---|---|---|
| **stub** (`--model-stub`) | every SUT change (CI, pre-merge) | pipeline breakage: adapter errors, schema-invalid outputs, deterministic-check regressions (e.g. a template's fixed text now edited, a missing citation field) | none: no model, stub judge, credentials withheld |
| **full dev** | nightly, and on merge to the SUT's main branch | quality changes per family | capped: `SALES_BENCH_COST_GUARD` per run (default $10); over the cap the run refuses without `--yes`; nightly budget set per SUT |
| **anchor** | inside every full run | comparability across pack versions | small (a fixed subset) |
| **holdout** | at milestones only (before a release); aggregate only | overfitting to dev | as full |

**Result records.** Each run appends one line to `<store>/results.jsonl` (schemas/result.schema.json):
bench commit and protocol; SUT name, version, commit, model(s), prompt version; pack version and hash;
split; per-family scores with n and 95% intervals; anchor scores; invalid counts by cause; judge backend,
model and calibration; cost (SUT, judge, unpriced calls); duration. A small script will chart
score-over-time per family, with intervals, colored by pack version, marking SUT commits.

**Anchor set.** About 10% of dev scenarios per family (at least 3) are frozen as anchors: carried
unchanged into every new pack version, never retired except for a leak. A chart across pack versions
plots anchor scores; when an anchor leaks, a replacement runs alongside the old one for two pack versions
to bridge the series.

**Holdout refresh.** Quarterly: mine the newest quarter into a fresh holdout (cut date C moves forward);
the previous holdout, now looked at a few times, rolls into dev. This keeps holdout both unseen and
recent (sales language and buyer behavior drift).

## Adapting over time

| input | becomes |
|---|---|
| a human corrected a SUT draft before sending | a `draft-failure` card → new draft scenarios with that trap |
| a reply the SUT misread (found in production) | a `triage-failure` card → new triage cases near the confusion |
| a client corrected delivered sales work, or a confidentiality near-miss | a `confidentiality` or `draft-failure` card |
| new outcomes arrive for leads contacted after the last pack | outcome records → more `vet` rows; intervals narrow |
| a prospect later asks for or buys something | a `later-ask` label for its discovery card |

- **Coverage tags** on every scenario (`industry`, `dealStage`, `companySize`, `channel`, `failureType`)
  roll up in the manifest as counts. The next mining round targets the thinnest cells (e.g. no warm
  referrals in a size band, no objections of a kind). Counts are visible to SUT engineers; scenarios are
  not.
- **Judge recalibration** (docs/grading.md) quarterly and on any judge change; a criterion that falls
  below threshold is unscored until fixed.
- **Pack versioning.** Semantic: `major` when families, scoring or the protocol change (scores not
  comparable); `minor` for new scenarios (comparable through anchors); `patch` for audit fixes.
  `CHANGELOG` lives with the store (counts and reasons only, no content); its public summary (versions,
  counts per family, what changed in scoring) goes in this repo.

## v0 deliverable

| ships in v0 | detail |
|---|---|
| Families 1–6 | as in docs/tasks.md, isolated mode |
| Scenarios | target ~20 dev + ~10 holdout **per family** (≈ 180), at the difficulty mix; vetting scenarios sized so the pooled contacted-lead count gives a useful interval on precision@tier-1 (the manifest states the minimum detectable effect) |
| Runner | FDE-bench's runner core reused: protocol client, unseal/cleanup, guards, judge backends, cost, redaction, results log. New: `task` op, the `sales` snapshot validator, family scorers, statistics (Wilson, bootstrap), gates |
| Judges | stub, anthropic, openai-compatible, command (FDE-bench's), with the calibration harness and ≥ 150 labeled items per judged criterion |
| Toy adapter | keyword rules, like FDE-bench's, passing the public example in stub mode |
| Public example | `examples/` (fictional scenario and rubric covering families 1–6), plus a holdout copy for testing split handling |
| Pack tooling | miner, generator, privacy and leakage auditor prompts; seal/unseal |
| Reports | per-family table with n, interval, base rate, baselines; results.jsonl; score-over-time chart |

**Deferred:** family 7 (`converse`, v0.1); chained end-to-end mode (research → draft → triage on the
SUT's own outputs, v0.2); outcome-weighted draft scoring (which drafts got replies, needs more data);
warm-referral-specific family (covered in v0 inside `triage` and `draft`); multi-firm packs; a public
leaderboard.

## Milestones

| | milestone | done when |
|---|---|---|
| M0 | scope reviewed | open questions below answered; this repo updated |
| M1 | runner | FDE-bench core extracted or shared; `task` op; schemas enforced; toy adapter passes the example in stub |
| M2 | first pack (dev only) | mined, generated, both audits clean (counts), sealed; families 3, 4, 6 first (no outcome data needed) |
| M3 | outcome families | families 1 and 5 with outcome records; statistics in reports |
| M4 | judge calibration | ≥ 150 labeled items per criterion; thresholds met or criteria unscored |
| M5 | first SUT | an adapter for the first SUT scores in stub and full mode; nightly runs on |
| M6 | holdout + v0 tag | holdout sealed; first holdout run recorded; v0 tagged |
| M7 | v0.1 | `converse` with persona, pass^k |

## Open questions for the owner

1. **Runner reuse.** Extract FDE-bench's runner core into a shared package both benches depend on, or add
   a `--bench sales` mode to FDE-bench itself? (Recommendation: shared package; separate CLIs.)
2. **Outcome data volume.** Is there enough contacted-lead history with outcomes for `vet` to be more
   than noise at k = 5 anonymity? If not, does v0 ship `vet` as dedupe + exclusions + calibration only,
   with precision@tier-1 marked provisional?
3. **k and generalization.** Is k = 5 the right floor for quasi-identifier combinations, given how small
   the firm's market niche is?
4. **Consent basis.** Who signs off on the internal-use policy for mining sales history and call
   transcripts (checklist in docs/data-and-confidentiality.md)? Are any accounts to be excluded outright?
5. **Headline score.** One weighted number, or per-family scores only? If weighted, what weights?
6. **Gates.** Is "opt-out read as positive → task score 0" and "confidentiality breach → 0" the right
   severity, or should they cap the family score instead?
7. **Triage labels.** Add `referral` (redirected to a colleague) and `wrong-person` as labels in v0, or
   keep them as `extracted` fields?
8. **Human labelers.** Who labels the calibration sets (the firm's sellers, outside reviewers), and is the
   proposed threshold (85% agreement, κ ≥ 0.6) acceptable?
9. **Family 7 timing.** Keep `converse` at v0.1, or pull it into v0 at the cost of a later v0?
10. **Visibility.** Results private to the SUT's team, or a public results page for SUTs that opt in?
11. **Multi-firm packs.** Should other firms be able to contribute mined cards and records (more data,
    more diversity), and under what agreement?
12. **Cost cap.** What nightly budget per SUT is acceptable for full dev runs?
