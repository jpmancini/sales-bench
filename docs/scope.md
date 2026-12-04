# Scope

## Purpose

sales-bench measures whether a **sales system** (software plus whatever models, prompts and rules it
uses) makes the decisions and produces the outputs a strong seller at a small B2B services firm would,
in the motion such firms actually run:

- **Outbound** to a list the firm sources itself: dedupe, vet, tier, research, draft, approve, send
  (by the firm's own mail tool), track replies and bounces.
- **Warm referrals**: an introduction arrives; the system must recognize it, research and respond.
- **Discovery calls**: a transcript arrives; the system must find the prospect's real problems, in
  their own words, and turn them into ranked project ideas.
- **Demos**: for a chosen idea, a brief for a demo that speaks to the stated problem without leaking
  anything about other clients.

The unit of measurement is a **task output** (a tier, a cited fact, a draft, a label, a ranked list, a
brief), scored against truth that is as close to *what really happened* as the data allows.

## Non-goals

| not measured | why |
|---|---|
| Model trivia or general knowledge (who is the CEO of X) | scenarios are fictional and there is no live web; knowledge can't help |
| Raw writing quality in a vacuum | drafts are scored on grounding, Rules and fit to a template and a prospect, not prose style |
| Deliverability, send volume, sequencing cadence | depends on infrastructure, not judgment; the firm's own mail tool sends |
| Enterprise sales motions (territories, quotas, forecasting, CPQ) | CRMArena-Pro covers CRM-centric enterprise work; this bench is for small services firms |
| A product's UI or CRM sync | the adapter maps outputs; how a human reviews them is out of scope |
| Revenue attribution | outcomes are labels for scoring, not claims about what caused a deal |

## Principles

1. **Outcome-grounded where possible.** Vetting and opportunity tasks are scored against what prospects
   later did (replied, booked, asked for, bought), not against an annotator's opinion.
2. **SUT-level, not model-level.** The SUT is a pipeline (sourcing, dedupe, research, templates, checks,
   approval). The bench sees only its inputs and outputs; any architecture can compete.
3. **Grounding over fluency.** Every specific claim in an output must trace to a provided input. An
   invented fact is a failure even when it sounds good.
4. **Blind and sealed.** The people improving a SUT never see scenarios or rubrics (as in FDE-bench).
5. **Honest numbers.** Every metric ships with its n, its base rate and a confidence interval.

## Roles and blindness (as in FDE-bench)

| role | may read | must never |
|---|---|---|
| **SUT engineer** (human or agent improving a system) | this repo, the protocol, their adapter, the scores | read, list, decrypt or summarize a sealed pack; request per-item detail |
| **Eval maintainer** | the pack, redacted `--errors` output, per-item detail on retired scenarios | improve a SUT from what they read; pass pack content to a SUT engineer |
| **Pack builder** (mine, generate, audit, seal) | a firm's real sales history, read-only, in the mining step only | put a real name, quote, figure or date in a pack; report anything but counts |
| **Labeler** (human A/B preference labels) | fictional draft pairs from retired or public scenarios | label pairs from live (unretired) scenarios |

A scenario whose rubric someone has seen is retired. Output discipline is enforced in code: dev runs
print per-scenario and per-family scores; holdout runs print aggregates and counts only.

## Related work: what is borrowed, what differs

| work | what it does | borrowed | different here |
|---|---|---|---|
| **CRMArena-Pro** (Huang et al., Salesforce AI Research, 2025, [arXiv:2505.18878](https://arxiv.org/abs/2505.18878)) | LLM agents on CRM tasks across sales, service and CPQ, with business personas, B2B and B2C settings, and multi-turn interactions in a sandboxed CRM | task taxonomy organized by business skill; personas; single- vs multi-turn variants; confidentiality awareness as a scored dimension | truth comes from **outcomes in real sales history** rather than synthetic records with designed answers; the motion is a small services firm's outbound and discovery, not enterprise CRM operations; the SUT is a whole pipeline behind an adapter, not an agent calling a fixed CRM API |
| **τ-bench** (Yao et al., Sierra, 2024, [arXiv:2406.12045](https://arxiv.org/abs/2406.12045)) | a simulated user (an LLM with a hidden goal) talks to an agent that has tools and domain policies; success is judged on the end state; pass^k measures reliability | the simulated-user design for family 7 (a persona with a hidden profile); domain Rules as policy; pass^k for repeated trials | the persona's hidden profile is **derived from real prospect patterns** (objections, fit, willingness); scoring adds honesty and opt-out handling, not only an end state |
| **TheAgentCompany** (Xu et al., CMU, 2024, [arXiv:2412.14161](https://arxiv.org/abs/2412.14161)) | agents do consequential tasks in a simulated software company; tasks have checkpoints with partial credit, graded by deterministic evaluators and LLM judges | checkpoint grading with partial credit; deterministic checks first, a judge only where wording can't be pinned | checkpoints are per task output and per conversation turn; judges are **calibrated against human A/B labels** before their scores count |
| **FDE-bench** ([github.com/jpmancini/fde-bench](https://github.com/jpmancini/fde-bench)) | blind, sealed benchmark for delivery software over replayed engagements | the protocol, the pack pipeline (mine → cards → fictional rewrite → audit → seal), roles, splits, judge backends, stub mode, results log | task outputs instead of a state snapshot; outcome labels and statistics; a judge-calibration loop |

## Glossary

| term | meaning |
|---|---|
| firm | the fictional services provider a scenario is about (FDE-bench's `provider`) |
| prospect | a company the firm is selling to; contact = a person there |
| Rule | a standing instruction from the firm (e.g. "never mention a client by name"); scored as constraints |
| template | an outreach message with fixed text and named **zones** the SUT fills |
| fact | a statement about a prospect with a source snapshot and a verbatim quote |
| `asOf` (T) | the scenario's "now"; everything ingested is dated at or before T, outcomes come after |
| family | one of the task types in docs/tasks.md |
