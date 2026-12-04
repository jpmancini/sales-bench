# sales-bench

> **Status: scope for review, not runnable yet.** This repo holds the v0 design: docs, JSON schemas and
> one fully fictional example scenario. There is no runner yet; v0 reuses FDE-bench's.

A blind benchmark for **AI sales systems** in a small B2B services sales motion: outbound to a vetted
list, warm referrals, discovery calls and demos. It scores a *system under test* (SUT) on the decisions
and outputs a good seller would make (which leads to work, what is true about a prospect, what to write,
what a reply means, what a call revealed, what to demo) against **truth from what actually happened** in
real sales history, mined, anonymized and rewritten as fictional scenarios that stay sealed.

sales-bench is the sales counterpart of [FDE-bench](https://github.com/jpmancini/fde-bench) (which scores
delivery software on client engagements). It keeps FDE-bench's conventions so **one adapter can serve
both**: JSON Lines over stdin/stdout, `hello` / `setup` / `ingest` / `snapshot` / `shutdown`, sealed
packs, dev/holdout splits, pluggable judges, a stub mode with no model, and scores-only output.

## What it is, in one table

| | |
|---|---|
| Measures | a sales **system's** outputs per task: vetting/tiering, research grounding, drafting, reply triage, call-to-opportunity, demo briefs (and, from v0.1, a simulated multi-turn prospect) |
| Ground truth | outcomes from real history (who replied, what the prospect later asked for or bought), gold annotations, firm Rules, and calibrated judges |
| Does not measure | model trivia, raw writing talent, deliverability, send volume, a CRM's UI |
| SUT coupling | none: a small adapter speaks the protocol (docs/protocol.md); the bench never imports a SUT |
| Data | fictional scenarios built from anonymized patterns; real data never enters a pack; packs are encrypted |
| Honesty | time-split backtests, leakage audits, confidence intervals and base rates on every metric |

## Quick links

| doc | what's in it |
|---|---|
| [docs/scope.md](docs/scope.md) | purpose, non-goals, roles and blindness, related work (CRMArena-Pro, τ-bench, TheAgentCompany) |
| [docs/tasks.md](docs/tasks.md) | the seven task families: inputs, output shape, ground truth, metrics |
| [docs/grading.md](docs/grading.md) | deterministic checks, judges and their calibration, metrics, outcome truth, statistics |
| [docs/protocol.md](docs/protocol.md) | the adapter protocol (FDE-bench protocol 1 plus sales ops) |
| [docs/data-and-confidentiality.md](docs/data-and-confidentiality.md) | sourcing, anonymization, sealing, consent, k-anonymity |
| [docs/roadmap.md](docs/roadmap.md) | running continuously, adapting over time, v0 deliverable, milestones, open questions |
| [schemas/](schemas/) | JSON Schemas: `scenario`, `rubric`, `result` |
| [examples/](examples/) | `fictional-scenario.json` (+ its rubric): an invented firm and invented prospects |

## Shape of a run (planned)

```text
sealed pack ──unseal (runner only)──▶ scenario ──setup/ingest/task──▶ adapter ──▶ SUT
                                        │                                          │
                                        └── rubric (hidden) ◀── snapshot ◀─────────┘
                                                 │
                         deterministic checks + outcome metrics + calibrated judge
                                                 │
                                   scores only ──▶ results.jsonl (score over time)
```

## Example adapters

The first SUT will be an open-source client hub with an outreach engine (Oldo); its adapter will live in
that SUT's repo, as FDE-bench adapters do. Nothing in the spec depends on it.

## License

MIT (LICENSE). Contributions: CONTRIBUTING.md.
