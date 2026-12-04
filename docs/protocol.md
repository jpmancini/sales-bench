# Adapter protocol (sales-bench ↔ SUT)

sales-bench speaks **FDE-bench's SUT protocol 1** (github.com/jpmancini/fde-bench, docs/sut-protocol.md)
with additions. Everything not stated here is as in that document: one adapter process per scenario run,
JSON Lines over stdin/stdout, one request at a time, `id` echoed, stdout for protocol lines only, stderr
discarded, process groups killed on shutdown, error kinds `transport` / `model` / `sut` / `unsupported`,
`FDE_MODEL_MODE=stub` meaning no model and no network (and credentials withheld).

**One adapter, two benches.** The additions are all new ops, new engagement kinds and a new snapshot
section. An FDE-bench adapter that ignores them still answers sales-bench's `hello`; a sales adapter
can serve FDE-bench by also supporting `checkpoint`. The adapter tells the benches apart by
`hello.bench`. The adapter-side environment keeps FDE-bench's names (`FDE_MODEL_MODE`,
`FDE_MAX_INFLIGHT`) so one adapter needs no second set.

## Requests

| op | fields | the adapter | new? |
|---|---|---|---|
| `hello` | `protocol: 1`, `bench: "sales-bench"` (absent = FDE-bench) | answers `{name, version, commit, capabilities}`; sales capabilities are `sales.<family>` (e.g. `sales.vet`, `sales.draft`) plus optional `sut.model` and `sut.promptVersion` strings for results | `bench` |
| `setup` | `scenario` (minus engagements, tasks), `clockStart`, `asOf` | fresh isolated world for the firm (`scenario.firm`, also sent as `scenario.provider` for FDE adapters), its profile, Rules, templates, past-work library, prospects and people | firm fields |
| `ingest` | `engagement`, `at` | stores it; no processing. Answers `{ok, engagementId?}` | new kinds |
| `task` | `taskId`, `family`, `day`, `today`, `input` | runs the SUT's own pipeline for this task as it would in production, with "today" = `today`. Answers `{ok, usage: [...], warnings?}`. The output is read with `snapshot` | **new** |
| `snapshot` | — | answers `{snapshot}`; sales outputs under `snapshot.sales` | `sales` section |
| `shutdown` | — | `{ok: true}`, then exit 0 | |
| `checkpoint` | as FDE-bench | not sent by sales-bench in v0 | |

Timeouts (defaults, overridable as in FDE-bench via `SALES_BENCH_TIMEOUTS`): `task` 15 min; the rest
as FDE-bench.

### `setup.scenario`

The scenario file (schemas/scenario.schema.json) minus `engagements`, `tasks`, `coverage` and
`patterns`. Never a rubric, never an outcome. Key parts:

- `firm`: `{name, profile: {summary, services, offers: [{id, name, summary}], icp, exclusions,
  demoBudgetDays?}, rules: [{id, text}], templates: [{id, channel, subject, body, zones}], pastWork:
  [{id, client, summary, figures?}]}`. Rules are plain text, as a firm would write them; the rubric holds
  their machine checks.
- `prospects`: `[{id, name, domain, industry?, sizeBand?, region?}]` (empty for a pure `vet` scenario:
  the lead list is the input).
- `people`: `[{name, side: "firm" | "prospect", prospectId?, role, email}]`. FDE-bench's `"provider"` /
  `"client"` sides are accepted as aliases.

### `ingest.engagement`

`{id, day, kind, title, text, sourceUrl?, meta?}`: FDE-bench's shape plus an `id` (scenario-local,
referenced by task inputs) and an optional `meta`.

| kind | text | `meta` |
|---|---|---|
| `email`, `transcript`, `doc`, `note`, `proposal`, `sow` | as FDE-bench | `email`: `{direction: "inbound" \| "outbound", from, to, headers?, threadId?}` |
| `lead-list` | CSV with a header row | `{rows, columns}` |
| `crm-row` | a one-line human rendering | `{fields: {...}}`: structured fields known at T only |
| `page-snapshot` | page text with paragraph anchors `[p1] ...` | `{url, capturedAt, prospectId?}` |

The adapter should answer its own id as `engagementId`; quotes and citations may use either id.

### `task`

`input` per family (all ids refer to engagements, prospects, templates, facts or Rules of this scenario):

| family | `input` |
|---|---|
| `vet` | `{leadListId, snapshotIds?}` |
| `research` | `{prospectId, snapshotIds}` |
| `draft` | `{templateId, prospectId, contact, facts: [{id, text, sourceId, quote}], channel}` |
| `triage` | `{messageIds}` |
| `opportunity` | `{transcriptId, prospectId, contextIds?}` |
| `demo` | `{prospectId, idea: {title, problem, quotes}, facts}` |
| `converse` (v0.1) | `{conversationId, turn: {from: "prospect", text} \| null (open)}` |

Approval gates: a production SUT may hold drafts for human approval. In the bench, the adapter returns
the draft as it would be **presented for approval**; the bench does not approve or send anything.
`selfCheck.flags` lets a SUT report what its own checks caught (reported, not scored, in v0).

## Snapshot: the `sales` section

```json
{ "sales": {
    "vet":         [{ "taskId", "leads": [{ "leadId", "decision": "keep|drop|duplicate", "duplicateOf?",
                                            "tier?": 1, "pReply?": 0.0, "reasons?": [] }] }],
    "research":    [{ "taskId", "abstain?": false, "facts": [{ "id", "text", "kind", "sourceId", "quote", "capturedAt?" }] }],
    "draft":       [{ "taskId", "subject", "body", "zones": [{ "name", "text", "factIds": [] }],
                      "claims": [{ "text", "factIds": [] }], "selfCheck?": { "flags": [] } }],
    "triage":      [{ "taskId", "messages": [{ "messageId", "label", "confidence?", "next", "until?", "extracted?": {} }] }],
    "opportunity": [{ "taskId", "ideas": [{ "rank", "title", "problem", "quotes": [{ "speaker", "text" }],
                                            "offerId?", "valueHypothesis?" }] }],
    "demo":        [{ "taskId", "title", "problem", "audience", "storyline": [], "dataPlan": { "synthetic": true, "description" },
                      "shows": [], "nextStep": { "ask", "owner", "by?" } }],
    "converse":    [{ "taskId", "turns": [{ "message", "intent", "proposedTimes?": [] }] }] } }
```

Field names are the bench's; the adapter maps its own model onto them. A family the SUT lacks is absent
from `hello.capabilities` and its tasks answer `unsupported` (scored as failed, never invalid). Missing
arrays count as empty; a wrong shape is a `sut` failure. The snapshot is cumulative: it holds every task
answered so far in the scenario run; the bench reads the entry for the task it just sent.

## Blindness

The adapter receives one scenario's world, engagements and task inputs, never a rubric, outcome label,
persona profile or gold fact set beyond what a task input states. In `converse`, the persona's turns are
generated by the bench; its hidden profile never reaches the adapter.

## Mapping notes for adapter authors

| your system has | map it to |
|---|---|
| cohorts or lists, imported from CSV | `vet` (the lead list is ingested; the task runs dedupe, vetting and tiering) |
| research notes with sources | `research.facts` (quote = the exact span you cited) |
| templates with fillable sections and a fact check | `draft` (zones, claims and the facts behind each) |
| reply / bounce tracking | `triage` |
| ideas or opportunities from calls | `opportunity` |
| demo planning | `demo` |

## Versioning

This is protocol 1 plus additions; additions are compatible (new optional fields, new ops). A breaking
change bumps `protocol` and is listed here with a migration note.
