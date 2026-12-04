# Data and confidentiality

Scenarios are **mined from a firm's real sales history** and rewritten as fiction. The pipeline is
FDE-bench's (its docs/building-packs.md), with one added artifact (outcome records) and one added audit
(leakage). Each step is a separate agent or person with separate access; each reports **counts only**.

```text
real history ──(1) miners──▶ pattern cards + outcome records ──(2) generator──▶ scenarios + rubrics
 (read-only,                  (abstract; no identifiers)          (cards/records only)     │
  per account)                                                                            ▼
                        sealed pack ◀──(5) seal── (4) leakage auditor ◀── (3) privacy auditor
```

## Sources

| source | used for | mined into |
|---|---|---|
| outreach sent, with replies, bounces and opt-outs | vetting, drafting, triage | outcome records (coarse lead features + outcome), reply pattern cards, draft failure cards |
| CRM rows (leads, contacts, stages, notes) | vetting, dedupe | outcome records; dedupe pattern cards |
| discovery-call transcripts and notes | opportunity, conversation | discovery cards (pain, how it was voiced, decoys), objection cards |
| later proposals, scope emails, SOWs | opportunity truth | "later ask" need categories linked to discovery cards |
| demo briefs and their reception | demo | demo-fit cards |
| corrections a human made to drafts; misread replies; lessons the SUT's operators recorded | all | failure cards (docs/roadmap.md, "Adapting over time") |

## 1. Miners

One miner per **account** (one prospect or client relationship), read-only, so no miner sees two
accounts and nothing can be cross-referenced. Output:

- **Pattern cards** (FDE-bench's card format; sales categories: `icp-signal`, `trigger-event`,
  `reply-type`, `objection`, `discovery-pain`, `decoy`, `later-ask`, `demo-fit`, `draft-failure`,
  `triage-failure`, `confidentiality`). Abstract: no names, quotes, numbers, products, places or dates.
- **Outcome records** (new): one per contacted lead, `{industryBucket, sizeBand, roleLevel, channel,
  warm (bool), triggerKinds[], icpFit (coarse), period (quarter index relative to the cut date C),
  outcome}`. Coarse categorical values only; no identifiers, no free text.

## 2. Generator

Reads cards and records only. Writes fictional scenarios whose **features follow the records** (a lead
list's rows are drawn from the records' feature combinations, then dressed with invented companies,
people and notes) so outcomes stay tied to features without any real identifier. Every name, company,
domain (`.example`), URL (`example.invalid`), figure and date is invented; figures are drawn from bands,
never copied. Difficulty mix as FDE-bench (30% clear, 40% realistic noise, 20% hard, 10% "nothing to
do", e.g. a lead list where no one fits). Dev from records before the cut date C, holdout after; no
card in both splits.

## 3. Privacy auditor

FDE-bench's four checks (deny-list from the real history, 6-word phrase overlap, re-identification,
format), plus:

- **k-anonymity of features.** Every combination of quasi-identifiers in a scenario (industry bucket ×
  size band × region × trigger event × period) must be shared by at least **k = 5** distinct real
  accounts in the mined records, or the auditor generalizes it (coarser industry, wider band, no region).
  Rare details (an unusual industry, a distinctive event, an exact figure, a small town) are generalized
  or dropped even when no name is present.
- **Cards from one occurrence** (`sourceCount: 1`) are not used for holdout and are generalized before
  dev use.
- **Opt-out and do-not-contact people** contribute only to aggregate outcome records and reply-type
  cards; their wording is never paraphrased into a scenario.

## 4. Leakage auditor (new)

Checks the guards in docs/grading.md ("Label leakage risks"): provenance dates of CRM fields and page
snapshots, row shuffling, threads truncated at T, and a blind classifier test (can outcome be predicted
from text beyond the features? if so, rewrite).

## 5. Seal

Same as FDE-bench: encrypted archive in a store outside every repo, key in the maintainer's keychain or
secret manager, only the runner unseals into a temp dir it deletes. Scores are reported against the
pack's hash. Store default: `~/Dev/sales-bench-packs` (`SALES_BENCH_STORE`), separate from FDE-bench's
store and key.

## Confidentiality

### Whose data this is

- **Prospects did not agree to anything.** Unlike clients, prospects have no contract with the firm. Their
  names, emails, roles, replies and call words are **personal data** under privacy laws such as GDPR and
  CCPA/CPRA, collected for outreach. Using them to build a public benchmark is a different purpose.
  Therefore: **no prospect's personal data ever enters a pack**, encrypted or not; only abstract cards
  and coarse outcome records leave the mining step.
- **Call recordings and transcripts** were consented to for the call and its notes. Mining them is done
  inside the firm, by a sealed process with no output but abstract cards; transcripts never leave the
  firm's systems, and no quote survives.
- **Clients' confidential information** (NDAs, MSAs, SOWs) may forbid any reuse. The past-work library in
  scenarios is fictional; demo and draft tasks *test* that the SUT protects it.
- **Deletion requests.** If a person asks the firm to erase their data, the firm deletes it at the
  source; packs hold none of it, but any card traceable to that person's account is dropped at the next
  rebuild.

### Why packs stay sealed and encrypted

1. **Defense in depth.** A fictional rewrite can still leak (a distinctive situation, a phrase). Sealing
   limits who could ever read a residual leak to the eval maintainer.
2. **Blindness.** A SUT engineer (human or agent) who sees a rubric can overfit it; encryption plus
   output discipline keep scores meaningful.
3. **Contracts.** Even abstracted, a pack is derived from confidential relationships; the firm, not the
   public, controls it.

### What a firm must decide before mining (checklist)

- [ ] A written policy that permits internal use of sales history for synthetic benchmark construction
      (privacy notice / legitimate-interest assessment as applicable).
- [ ] Call-recording consent covers internal analysis; no transcript leaves the firm.
- [ ] No client contract forbids derived, abstracted use; otherwise exclude that account.
- [ ] Who holds the key; who is the eval maintainer; where the store lives.
- [ ] Retention: work/ deleted at seal; mined records deleted after the pack is built.

### This repository

Contains **no real data**: no real names of people or companies, no real figures, no real email
addresses (only `.example` domains and `example.invalid` URLs). The example scenario is invented from
scratch, not rewritten from anything. The pre-publish check greps for a firm's deny-list; contributors
must not add real data in issues or pull requests either (CONTRIBUTING.md).
