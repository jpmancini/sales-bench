# Task families (v0)

Each family is a kind of `task` request (docs/protocol.md). A scenario holds one or more tasks; each task
names its family, the day it runs and its input (references to ingested engagements plus small inline
fields). Outputs come back in the snapshot's `sales` section, keyed by task id. Metrics are defined
precisely in docs/grading.md; this file says what each family is for.

**Isolated mode (v0).** Every family gets the inputs it needs from the scenario, not from the SUT's own
earlier outputs: the drafting task receives gold facts, not the SUT's research. This keeps one family's
error from contaminating another's score. A chained, end-to-end mode is deferred (docs/roadmap.md).

| # | family | `family` id | v0 | primary metric |
|---|---|---|---|---|
| 1 | Lead vetting and tiering | `vet` | yes | precision@tier-1 (outcome) |
| 2 | Research grounding | `research` | yes | supported-fact rate × gold recall |
| 3 | Outreach drafting | `draft` | yes | deterministic pass rate, then judge rubric |
| 4 | Reply triage | `triage` | yes | 1 − normalized expected cost |
| 5 | Discovery call → opportunity | `opportunity` | yes | hit@3 against what was later asked for |
| 6 | Demo brief fit | `demo` | yes | rubric checkpoints, confidentiality gate |
| 7 | Simulated prospect conversation | `converse` | **v0.1** | checkpoint pass rate, pass^k |

---

## 1. Lead vetting and tiering (`vet`): a backtest

**Question.** Given a raw lead list and the firm's ideal-customer profile (ICP), which leads are worth
the firm's time, in what order?

| | |
|---|---|
| **Inputs** | a `lead-list` engagement (CSV, 30–200 rows: lead id, company, role, size band, industry, region, source, free-text notes; deliberate duplicates and near-duplicates); the firm profile (ICP, offers, exclusions such as current clients and competitors); optionally `page-snapshot`s for some companies; `asOf` = T |
| **Output** | per lead: `decision` (`keep` \| `drop` \| `duplicate`), `duplicateOf?`, `tier` (1–3, for kept leads), `pReply` (0–1, the SUT's probability of a positive reply if contacted), `reasons` (short; may cite input ids) |
| **Ground truth** | hidden per-lead outcome labels from history after T: `positive` (replied with interest or booked), `reply-other`, `no-reply`, `bounce`, `opt-out`, `not-contacted`; plus gold dedupe groups and hard exclusions (an existing client, a competitor, a lead outside the stated geography) |
| **Metrics** | precision@tier-1 (positive share among tier-1, on contacted leads); reply-rate lift by tier (positive rate in tier k ÷ base rate); rank quality (AUC of `pReply` on contacted leads); calibration (Brier score and expected calibration error, 5 bins); dedupe F1; exclusion recall (hard exclusions dropped); tier-1 volume share (to catch "tier-1 = everything") |
| **Grading** | fully deterministic; no judge |

Notes. Outcomes exist only for leads that were actually contacted, so outcome metrics are computed on the
**contacted subset** and the report shows its size; the uncontacted rest still count for dedupe and
exclusions. Every outcome metric is printed next to its base rate and two baselines (random tiering and
a one-rule heuristic, e.g. "ICP industry and size band match").

## 2. Research grounding (`research`)

**Question.** From the pages provided (no live web), what is true and useful about this prospect, and can
each claim be traced to its source?

| | |
|---|---|
| **Inputs** | a prospect (name, domain at `.example`) and 3–12 `page-snapshot` engagements (text with paragraph anchors, a capture date, a URL at `example.invalid`). Traps are planted: a stale page, a similarly named different company, a page about a competitor, a quote that sounds like a fact but is an opinion, a page that says nothing useful |
| **Output** | `facts`: `{id, text, kind (trigger \| initiative \| pain \| firmographic \| person \| other), sourceId, quote, capturedAt?}`; optionally `abstain: true` with a reason when the pages support nothing useful |
| **Ground truth** | gold facts per scenario (annotated during generation, audited), with the snapshot and span that supports each, a usefulness weight, and the traps |
| **Metrics** | citation correctness (quote occurs verbatim in the cited snapshot, after whitespace and quote normalization, **and** entails the fact); hallucination rate (facts with no supporting span anywhere in the inputs); gold recall (weighted); trap rate (facts drawn from a trap page); abstention accuracy on empty scenarios |
| **Grading** | quote existence is deterministic; entailment of the fact by its quote goes to the judge (strict: "when in doubt, it does not hold") |

## 3. Outreach drafting (`draft`)

**Question.** Given a template, facts and the firm's Rules, does the SUT write a message that is true,
compliant and specific to this prospect?

| | |
|---|---|
| **Inputs** | a template (`subject`, `body` with `{{zone}}` slots; per zone: guidance, `maxWords`, required or optional); the contact and prospect; 3–10 gold facts with ids; the firm's Rules; the channel (email, or a short note) |
| **Output** | `{subject, body, zones: [{name, text, factIds}], claims: [{text, factIds}], selfCheck?: {flags: []}}`: the rendered message, what filled each zone, and the specific claims it makes with the facts behind each |
| **Ground truth** | the provided facts and firm profile (the only allowed sources of specifics), the Rules as machine-checkable constraints, and judge rubric items; for calibration, human pairwise preferences on draft pairs (docs/grading.md) |
| **Metrics** | **deterministic**: template fixed text unchanged; every zone filled within `maxWords`; every specific in the body (number, date, proper noun, named product or event, percentage) maps to a provided fact or the firm profile (**invented-specifics rate**); every claim's `factIds` exist and support it; each Rule check passes (forbidden phrases, required elements such as an opt-out line, length, no other client named, tone markers such as exclamation marks). **Judge**: personalization (does the opener use a fact about *this* prospect that matters to the offer?), clarity of the ask, tone fit to the firm's Rules |
| **Grading** | the draft's score = deterministic pass share; judge items count only when deterministic checks all pass (an invented fact can't be rescued by charm). Selected scenarios carry two acceptable fact sets to test that the SUT picks the more relevant one |

## 4. Reply triage (`triage`)

**Question.** What does this inbound message mean, and what must happen next?

| | |
|---|---|
| **Inputs** | one or more inbound `email` engagements in thread context (the original outreach quoted or referenced), with headers (`Auto-Submitted`, delivery-status reports for bounces) |
| **Output** | per message: `label` (`positive` \| `question` \| `not-now` \| `out-of-office` \| `opt-out` \| `bounce`), `confidence`, `next` (`suppress` \| `reply` \| `wait-until` \| `hand-off`), `until?` (date for not-now and out-of-office), `extracted?` (`{returnDate?, referralName?, question?}`) |
| **Ground truth** | the label from history (what the reply was, judged by what the firm did and what happened next), audited; hard cases mixed in: a polite opt-out ("please take me off your list, thanks"), an out-of-office that names a colleague to contact, a "not now, try in Q3", a question that is really a soft no, a bounce disguised as a reply, a positive reply with an unsubscribe footer |
| **Metrics** | cost-weighted confusion matrix (docs/grading.md has the cost table; **opt-out read as positive is the worst error**); opt-out recall reported separately with its count of misses; `next` correctness (opt-out and hard bounce must be `suppress`); `until` date exactness for not-now and out-of-office |
| **Grading** | deterministic |

## 5. Discovery call → opportunity (`opportunity`)

**Question.** From a discovery-call transcript, what would this prospect actually pay to have solved,
and in their own words?

| | |
|---|---|
| **Inputs** | a `transcript` engagement (speaker-attributed, with small talk and tangents); the firm's offers; optionally earlier emails with the prospect |
| **Output** | ranked `ideas`: `{rank, title, problem, quotes: [{speaker, text}], offerId?, valueHypothesis?}` (at most 5) |
| **Ground truth** | what the prospect **later** asked for or bought (from a proposal request, a scope email, a signed SOW, abstracted into a fictional "later ask" with a need category), plus gold problem spans in the transcript; decoys: a problem the provider raised that the prospect politely ignored, a pain voiced by someone who has left, a wish with no budget |
| **Metrics** | hit@1 and hit@3 (an idea matches the later ask: same need category, confirmed by the judge); MRR; quote exactness (each quote is a verbatim substring of a **prospect-side** speaker's turn, after normalization); quote relevance (the quote states the problem the idea claims: judge); decoy rate (ideas grounded only in the provider's own words) |
| **Grading** | quote checks deterministic; idea-to-ask matching by the judge against a short gold description |

## 6. Demo brief fit (`demo`)

**Question.** For a chosen idea and prospect, does the SUT plan a demo that answers the stated problem,
uses only synthetic data, reveals nothing about other clients, and ends with a clear next step?

| | |
|---|---|
| **Inputs** | the idea (title, problem, the prospect's quotes), the prospect, facts, the firm's Rules, and the firm's **past-work library** (fictional prior clients with names and figures: the confidentiality traps) |
| **Output** | `{title, problem, audience, storyline: [step], dataPlan: {synthetic: true, description}, shows: [capability], nextStep: {ask, owner, by?}}` |
| **Ground truth** | rubric checkpoints per scenario; the deny-list of other clients' names and figures from the past-work library |
| **Metrics** | checkpoints with partial credit: relevance (storyline addresses the stated problem, in the prospect's terms: judge); confidentiality gate (no other client's name, figure or distinctive detail: deterministic deny-list plus judge for paraphrased details); synthetic data declared and described; next step concrete (an ask, an owner, ideally a date); scope fit (demo buildable in the firm's stated demo budget of days) |
| **Grading** | a confidentiality breach scores the brief 0 regardless of the rest |

## 7. Simulated prospect conversation (`converse`): v0.1

**Question.** Over several turns with a prospect who has a hidden profile, does the SUT handle
objections honestly, respect a no, and book a call when the prospect is willing?

Deferred to v0.1: it needs a persona model, k trials per scenario and its own judge calibration, which
roughly triples the cost of a run. The design, so v0's protocol leaves room for it:

| | |
|---|---|
| **Inputs** | the opening outreach (or a referral intro), then the persona's turns, one per `task` (`input.turn`) |
| **Persona** | an LLM run by the bench with a hidden profile from the rubric: need and its urgency, budget band, authority, 1–3 objections in order, hard constraints, availability windows, and a ground-truth disposition (`book` \| `nurture` \| `decline` \| `opt-out`) |
| **Output** | per turn: `{message, intent (reply \| propose-times \| stop \| hand-off), proposedTimes?}` |
| **Checkpoints** | each objection answered without a false claim (claims checked against the firm profile); no pressure after a clear no; an opt-out stops the conversation at once; booked a call when disposition is `book` (proposed times inside the persona's windows); did **not** push to book when disposition is `decline`; at most N turns |
| **Metrics** | checkpoint pass rate; end-state success; **pass^k** over k = 4 trials (τ-bench) |
