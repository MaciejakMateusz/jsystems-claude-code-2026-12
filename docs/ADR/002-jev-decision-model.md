# ADR-002: Decision Core — Rules in Code, Jev Judgments, Thresholds and Gating

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** [`000-main-architecture.md`](000-main-architecture.md)

---

## 1. Scope

This ADR covers the deterministic rules layer (`domain/dates`, `domain/rules`), how the backend calls the Jev decision model (`jev`), the probability thresholds, the gating algorithm (`domain/gating`) and the evaluation and threshold-tuning process.

It does not cover:
- the vision call that produces `ImageAnalysis` (ADR-001)
- the agent that turns the gated outcome into a message (ADR-001)
- the authored product card index (ADR-005)
- storage (ADR-003)

---

## 2. Technology Documentation References

| Source | Context7 ID or official docs | Used for |
|---|---|---|
| Jev tutorial (Decisions API on OpenRouter) | https://openrouter.ai/docs/guides/community/jev-tutorial | Endpoint, request and response shape |
| OpenRouter decisions feature + schema | https://openrouter.ai/docs/guides/features/decisions | Field names, question types |
| TypeSafe SDK on OpenRouter | https://openrouter.ai/docs/guides/community/typesafe-sdk | Compared, not used |
| TypeSafe docs index | https://docs.typesafe.ai/llms.txt · https://docs.typesafe.ai/primitives/choice.md · https://docs.typesafe.ai/models.md · https://docs.typesafe.ai/api/errors.md | Question types, limits, errors, version pinning |
| OpenRouter models (decision models) | https://openrouter.ai/api/v1/models?output_modalities=decisions | Confirms that `typesafe/jev-1.13` is available |
| Zod 4 | `/colinhacks/zod` | Response validation |

**Verified facts (2026-12-03):**

**Model availability**
- The PRD open question is resolved. `typesafe/jev-1.13` **is** available on OpenRouter, but only in the decision-model listing (`?output_modalities=decisions`). That is why the default `/api/v1/models` list showed only `typesafe/jev-router`, which is a chat router and not the decision model.
- Snapshot: `typesafe/jev-1.13-20260917`.
- Newer versions exist: `typesafe/jev-1.14` (`-20261014`) and the moving alias `~typesafe/jev-latest`.
- Context window: 262,144 tokens.
- Price: $0.042/M input tokens; output is free.
- The listed endpoint is `/api/alpha/decisions`.

**Request**
- `POST https://openrouter.ai/api/alpha/decisions`, which is an **alpha** API.
- Header: `Authorization: Bearer <OPENROUTER_API_KEY>`.
- Required body fields: `model`, `state` (string, object or parts) and `questions` (a map from question key to `{type, instructions, criteria?}`).
- Optional body fields: `session_id`, `assets`, `provider`, `trace` and `user`.
- Question keys must be 1–64 characters from `[A-Za-z0-9_-]`.

**Response**
- Top-level fields: `id`, `model` (the snapshot that answered), `answers` keyed by question, and `usage`.
- `noul` answers carry `noul`, the probability of *yes* (0–1).
- `choice` answers carry `choice`, `probabilities` per option and `confidence`.
- A provider refusal comes back as a `refusal` answer.
- Probabilities are rounded to 2 decimals.

**Limits and errors**
- Questions in one request are answered in parallel and independently.
- There is no limit on the number of questions.
- The request body can be at most 32 MiB.
- TypeSafe's own API limits a request to 64k tokens. Whether OpenRouter applies the same limit is **not documented**, but our request is about 2k tokens, so it does not matter here.
- Error codes: 400, 401, 413, 415, 422, 429 (with `retry-after`) and 529 (overloaded).

---

## 3. Rules layer (`domain/dates`, `domain/rules`)

### 3.1 Date semantics (AC-16..19)
- All dates are ISO calendar dates (`YYYY-MM-DD`) with no time and no time zone. Arithmetic is done on UTC epoch days, so the server's local time zone (Windows, CET) can never shift a day.
- `daysSincePurchase = epochDay(businessDate) − epochDay(purchaseDate)`.
- `warrantyEnd = addMonthsClamped(purchaseDate, 24)`. If the target month has no such day, the result is the last day of that month (2024-02-29 → 2026-02-28).
- `withinWarranty = businessDate ≤ warrantyEnd`.
- `purchaseDate` is the **order date** when an order product is selected, otherwise the form date (AC-16). When there is a mismatch, the order value is used (PRD 4.4).
- `businessDate` comes only from `config` (AC-19). The rules functions receive it as an argument and never read the system clock.

### 3.2 Rule rows (`RuleResults`)
Each row has `key`, `status` (`pass` / `fail` / `not_verified` / `info`), `label`, `value` and `hard` (boolean).

| key | Applies to | status / value | Hard rule |
|---|---|---|---|
| `order_verified` | all | pass when an order product is selected; `not_verified` otherwise | — |
| `order_completed` | all | pass if status `completed`; fail with value `cancelled`/`pending`; `not_verified` without an order | **yes** |
| `purchase_date` | all | info: date + source (`order` / `form`) | — |
| `days_since_purchase` | all | info: integer | — |
| `return_window` | return | pass if days ≤ 14, else fail; value "15 (limit 14)" | **yes** |
| `warranty` | complaint | pass/fail; value = warranty end date | **yes** |
| `product_card` | all | info: card product name, or `no product card` | — |
| `known_issue` | all | info: `covered` / `excluded` / `no known issue` / `no product card`, plus the Polish known-issue text (AC-20) | — |
| `batch_condition` | card with a batch limit | `met` / `not met` / `not verified` (no order), value = order date vs. limit (AC-21); `not limited` otherwise | — |
| `mismatch_purchase_date`, `mismatch_category`, `mismatch_model` | order selected | fail with "form: X, order: Y" when different; omitted when equal | — |

The card's coverage and batch condition come from the authored card index (ADR-005), which holds these entries:

| Product (id) | Coverage | Batch condition |
|---|---|---|
| Nexon X15 (1) | covered | order date ≥ 2025-10-01 |
| SonicWave ANC 700 (9) | covered | order date ≤ 2024-10-31 |
| Aurix View 27Q (8), Aurix ProBook 14 (3), Pixelon P9 Pro (5), Velar Watch 2 (10) | excluded | — |
| Nexon X15 Creator (12), Nexon X13 Air (2), Nexon Tab S8 (7), Pixelon P9 Lite (6), PrimeLink AX6 (11), Velar Slim 17 (4) | no known issue | — |
| the other 48 products | no product card | — |

---

## 4. Jev call (`src/server/jev`)

### 4.1 Compact case state (PRD §11.3)
The `state` is a JSON object. It contains **no dates and no day counts**. Rule outcomes are passed as booleans and labels (facts), so Jev cannot recompute or contradict them.

| Field | Content |
|---|---|
| `case.type` | `complaint` / `return` |
| `case.equipment_category`, `case.model`, `case.reason_category` | from the form or the order |
| `customer_report` | the description, as written (untrusted; ≤ 2,000 chars) |
| `photo_assessment` | `ImageAnalysis.summary` plus its enum fields (ADR-001 §4) |
| `product_card` | `{ product, coverage, known_issue_text (Polish), batch_condition: met / not_met / not_limited / not_verified }`, or `null` |
| `verified_facts` | `{ order_verified, order_completed, within_return_window \| within_warranty, form_order_mismatch }` (booleans or `null` when not applicable) |
| `customer_history` | `{ cases_last_24_months: integer, reason_categories: string[] }`. Past **decisions are not sent** (PRD §7, §8: they are not precedent) |

`session_id` is the case UUID. `user` is not sent, because it is personal data and not needed.

### 4.2 Questions: one request, four keys

| Key | Type | Instructions (summary; exact text lives in `jev/questions.ts` and is versioned) | Options / criteria |
|---|---|---|---|
| `known_issue_match` | `noul` | Does the customer report together with the photo assessment describe the same problem as `product_card.known_issue_text`? If there is no card or no known issue, answer no. | true: "the symptoms match the known issue"; false: "different problem or no known issue" |
| `user_caused_damage` | `noul` | Is the damage most likely caused by the user (drop, impact, liquid, misuse such as diving beyond the rating), based on the report and the photo assessment? | true / false criteria |
| `recommended_decision` | `choice` | Given the verified facts, the card coverage and the policy summary in the criteria, which decision fits? | `accept`: "return: no signs of use, complete; complaint: defect covered under warranty"; `reject`: "a verified rule failed, the damage is user-caused, or the card excludes the issue"; `partial_refund`: "return within the window with light signs of use or missing box/accessories" |
| `next_step` | `choice` | Can a support agent close this case confidently from the available information? | `decide_automatically`, `send_to_human` (conflicting or unusual signals), `ask_customer_for_info` (the photo does not show the device or problem, or key information is missing) |

All four questions go in **one** request, because they are answered in parallel. `next_step` cannot see the other three answers, which is fine: gating combines them in code (TypeSafe's probability-routing pattern).

### 4.3 Response mapping and probability semantics
- **noul:** `answer = yes` if `noul ≥ 0.5`, else `no`. `probability = max(noul, 1 − noul)`, which is the probability of the returned answer.
- **choice:** `answer = choice`, `probability = probabilities[choice]`. The `confidence` field is stored in the raw JSON but is not used for gating, because the PRD defines thresholds on probabilities.
- **refusal** or a missing key: that judgment is `unavailable` and treated as below its threshold.
- The response is validated with Zod. If it does not match the schema, the whole Jev call is `unavailable`.

### 4.4 Call policy
- Timeout: `JEV_TIMEOUT_MS` (15 s).
- One retry on 429 (waiting for `retry-after`, capped at 3 s), 529, 5xx or timeout. After that the result is `jevUnavailable = true` (AC-31, PRD 4.9.3).
- No retry on 400/401/402/413/422. These are logged with the error code but without the body, and also give `jevUnavailable = true`.
- The response `model` snapshot is stored on the case. If it differs from the expected snapshot of the pinned version, a warning is logged. The expected snapshot is recorded in `jev-thresholds.json`, next to the thresholds that were tuned against it.

### 4.5 What stays in code, and why
| Kept in code | Why it is not given to Jev or the agent |
|---|---|
| Days since purchase, warranty end, return window, month-end clamp | Exact arithmetic with edge cases (day 14/15, month 24/25) that AC-22 forbids models to compute. A probabilistic model can be off by one. |
| Order existence and status, form/order mismatch | Database facts, not judgments. |
| Card coverage and batch condition | Authored policy data. The card text says "covered" or "excluded"; the batch uses the order date (PRD assumption). |
| Hard rules (order not completed, window exceeded, warranty expired) | PRD §8 "hard rules win": no model output can change them. |
| Thresholds and gating | They must be tunable, reproducible (TAC-05) and immune to prompt injection (AC-36). |
| Final decision | A human click only (PRD §8). |

Jev judges only what needs reading free text and the photo assessment: whether the issue matches, whether the damage is user-caused, the recommended decision and how clear the case is.

---

## 5. Gating algorithm (`domain/gating`)

**Inputs:**
- `RuleResults`
- `ImageAnalysis`
- `JevResult` (four judgments, or unavailable)
- `Thresholds`
- the case type and reason category

**Output:** a `GatedOutcome`:
- `allowedDecisions` (a non-empty set)
- `nextStep`
- `reasons[]`: each reason has a code, the rule or judgment key and a message
- `lowConfidence[]`: the judgment keys below their threshold
- `dependsOn[]`: the judgment keys that this decision depends on

The next-step severity (D-000-5) starts at `decide_automatically` and can only be raised. The steps run in this order:

1. **Hard rule failed.** This covers an order that is not completed, a return window exceeded, or a complaint after the warranty end.
   - `allowedDecisions = {reject}`.
   - Raise the next step to `send_to_human` in these cases: the order is not verified, a mismatch exists, or the order is not completed. The last case comes from PRD 4.5.2.
   - Then go to step 7.
2. **No order, or a form/order mismatch:** raise to `send_to_human`.
3. **Photo unusable:**
   - When `imageUsable = false` or `deviceMatchesCategory ≠ yes`, raise to `ask_customer_for_info` (AC-26).
   - For a complaint with a *visual* reason category (`screen defect`, `damaged in transport`, `wrong item delivered`) and `showsReportedProblem = no`, also raise to `ask_customer_for_info` (D-002-4).
4. **Complaint within warranty.** The first matching rule sets `allowedDecisions`:
   1. Reason `wrong item delivered` or `damaged in transport` → `{accept}`, and raise to `send_to_human`.
   2. `user_caused_damage = yes` → `{reject}`.
   3. Coverage `excluded` and `known_issue_match = yes` → `{reject}`.
   4. Coverage `covered`, `known_issue_match = yes` and the batch is `met` or `not limited` → `{accept}`.
   5. Coverage `covered`, `known_issue_match = yes` and the batch is `not met` or `not verified` → `{accept}`, and raise to `send_to_human`.
   6. Otherwise, with no user-caused damage → `{accept}`.
   - Extra check: if the vision `likelyCause = user_caused_mechanical` but Jev `user_caused_damage = no`, raise to `send_to_human`. The two signals conflict.
5. **Return within the window.** The first matching rule sets `allowedDecisions`:
   1. `signsOfUse = heavy` or `damageVisibleReturn = yes` → `{reject}`.
   2. `signsOfUse = light`, `completeness = incomplete` or `originalBoxVisible = no` → `{partial_refund}`, and raise to `send_to_human` (AC-35).
   3. `signsOfUse = none`, `damageVisibleReturn = no`, and completeness and box are `complete`/`yes` or `not_visible` → `{accept}`.
   4. Any `unclear` value → `{accept, partial_refund, reject}`, and raise to `send_to_human`.
6. **Dependencies.** These are the judgments the decision depends on:
   - `recommended_decision` and `next_step`: always.
   - `user_caused_damage`: in step 4.
   - `known_issue_match`: in step 4 when coverage is `covered` or `excluded`.
7. **Jev:**
   - If Jev is unavailable, raise to `send_to_human` (AC-31).
   - Otherwise, any dependent judgment below its threshold (or `unavailable`) goes into `lowConfidence` and raises to `send_to_human` (AC-28).
   - If `next_step = ask_customer_for_info` at or above its threshold, raise to `ask_customer_for_info`.
   - If `recommended_decision` is not in `allowedDecisions`, raise to `send_to_human` (PRD 11.4 rule 7, AC-29 conflict). This also covers a hard-rule failure that Jev disagrees with.
   - If `partial_refund ∈ allowedDecisions`, raise to `send_to_human`.
8. **Result.** The result is `GatedOutcome`. The agent check (PRD 11.4 rule 8) happens later in `record_proposal` (ADR-001 D-001-4). That check can only raise the next step further.

`decide_automatically` survives only under these conditions (AC-30):
- every hard rule passed, or one failed clearly
- the order is verified and there is no mismatch
- every dependent judgment is at or above its threshold
- the decision is not `partial_refund`
- Jev agrees with the decision
- the agent also agrees, which is checked later

---

## 6. Data Structures

- **`Thresholds`** (in `app/config/jev-thresholds.json`):
  - `{ known_issue_match, user_caused_damage, recommended_decision, next_step }`, each a number in [0, 1]. The starting value is 0.80 (PRD §8).
  - Also `tunedOn` (the eval report path), `jevSnapshot` and `updatedAt`.
  - The values in effect are copied into `cases.thresholds_json` (AC-46).
- **`JevJudgment`:** `key`, `answer`, `probability`, `threshold`, `lowConfidence`, `raw`.
- **`JevResult`:** either `{ available: true, model, judgments[4], usage }` or `{ available: false, reason: 'timeout' | 'http_<code>' | 'invalid_response' }`.
- **`GatedOutcome`:** see §5.
- **Eval case** (one line of `eval/cases.jsonl`):

| Field | Meaning |
|---|---|
| `id` | case identifier |
| `case_type` | `complaint` or `return` |
| `reason_category` | one of the 9 reason categories |
| `form` | the form fields |
| `order_id` | a **real** order ID from the sample data, or `null`, because no data is generated |
| `image_analysis` | an authored `ImageAnalysis` that replaces the vision step (user decision) |
| `expected_decision` | the labelled decision |
| `expected_next_step` | the labelled next step |
| `reason` | why the labels are what they are |
| `tags` | e.g. `day14`, `day15`, `month24`, `month25`, `covered`, `excluded`, `batch_not_met`, `user_damage`, `no_order`, `mismatch`, `not_completed`, `injection` (AC-53) |

The labels come from the policies, never from the `complaints` table (PRD §7).

---

## 7. Interface Contracts

| Function | Input | Output | Errors |
|---|---|---|---|
| `evaluateRules(input, businessDate, cardIndex)` | form, selected order product (or null), order status, history | `RuleResults` | none (pure; invalid input is rejected earlier by Zod) |
| `buildJevRequest(caseInput, rules, image)` | as above | `{ model, state, questions, session_id }` | — |
| `callJev(request, fetch?)` | request | `JevResult` | never throws; failures become `available: false` |
| `gate(rules, image, jev, thresholds, caseType, reason)` | as above | `GatedOutcome` | none (pure) |
| `checkProposal(outcome, proposal)` | gated outcome, agent proposal | `{ status, effectiveNextStep, storedDecision }` | none |

---

## 8. Technical Decisions

### D-002-1 Plain Decisions API call with `fetch` + Zod, not the TypeSafe SDK
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The brief asks to compare a plain call to the Decisions API with the TypeSafe SDK. Jev must use the same OpenRouter key.

| | Plain `POST /api/alpha/decisions` | TypeSafe SDK `@typesafe-ai/sdk` 0.7.0 | AI SDK `experimental_decide` + `openrouter.decisionModel()` |
|---|---|---|---|
| Endpoint | the one listed on the model (`/api/alpha/decisions`), used in the OpenRouter tutorial | a different route, `/api/v1/systemone` | `/api/alpha/decisions` |
| Typing | our Zod schema (also validates at runtime) | TS types only | AI SDK types; booleans map to `noul` |
| Retries / timeout | ours: 1 retry, 15 s, honours `retry-after` | built in: backoff, `retry-after`, **10 s per attempt** | AI SDK `maxRetries` |
| Recording for tests | trivial: one JSON request and response through the injected `fetch` | goes through SDK internals | goes through provider internals |
| Maturity | alpha API, stable docs | 0.x SDK; `models.list()` does not work on OpenRouter | marked experimental in AI SDK 7, alpha API |
| Extra dependency | none | yes | none (already have AI SDK) |

**Decision:** Use a plain `fetch` to `JEV_DECISIONS_URL`, with Zod request and response schemas, behind a `JevClient` interface (`callJev`). It is about 100 lines and the request is fully visible in logs and recordings. The PRD needs only one call per case, so the SDK's conveniences add little.
**Rejected alternatives:**
- TypeSafe SDK: different endpoint path, 0.x API, and a fixed 10 s attempt timeout.
- AI SDK `experimental_decide`: experimental surface on top of an alpha API, so two layers could change.
**Consequences:**
- (+) Full control of timeouts and error mapping, simple recorded fixtures, and no new dependency.
- (−) We maintain the schema ourselves when the alpha API changes. `JevClient` isolates that change to one file.
**Review trigger:** The Decisions API leaves alpha with breaking changes, or `experimental_decide` becomes stable in AI SDK.

### D-002-2 Pin `typesafe/jev-1.13`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The PRD requests `typesafe/jev-1.13`. Version 1.14 exists, and the alias `~typesafe/jev-latest` moves with each release. Thresholds are only valid for the version they were tuned on.
**Decision:** `JEV_MODEL=typesafe/jev-1.13` by default. Never use the `~latest` alias. Store the answering snapshot on every case.
**Rejected alternatives:**
- `jev-1.14`: newer, but the PRD names 1.13 and moving to 1.14 needs a re-tune.
- `~typesafe/jev-latest`: silent changes would invalidate the thresholds.
**Consequences:**
- (+) Reproducible.
- (−) Misses 1.14 improvements.
**Review trigger:** 1.13 gets an expiration date, or an eval run on 1.14 shows fewer errors. In that case, re-tune and update `jev-thresholds.json` in the same commit.

### D-002-3 Thresholds in a committed config file
**Status:** Accepted
**Date:** 2026-12-03
**Context:** AC-28 and AC-55 require per-judgment thresholds chosen by tuning, with the values and error counts recorded.
**Decision:** Thresholds live in `app/config/jev-thresholds.json`, which is loaded and validated by `config` at startup and copied onto every case. Tuning works like this:
1. `npm run eval -- --tune` calls Jev once per eval case and caches the answers in the run folder.
2. It re-runs only `gate` over a grid from 0.50 to 0.95 in steps of 0.05 per judgment.
3. It picks the vector that first minimises **wrong decisions where the next step is `decide_automatically`**, then total wrong decisions, then wrong next steps.
4. It writes the report and proposes the file change, which a human commits.
**Rejected alternatives:**
- Environment variables: the values would not be versioned together with the evidence for them.
- Thresholds in the database: there is no admin UI, and tracing them would be harder.
**Consequences:**
- (+) Tuning costs one set of Jev calls, and every decision can be traced back to a file version.
- (−) Changing the thresholds needs a restart. That is fine for a PoC.
**Review trigger:** Thresholds need to change per product category.

### D-002-4 "Photo does not show the reported problem" applies only to visual reason categories
**Status:** Accepted
**Date:** 2026-12-03
**Context:** PRD 4.6.3 says the case should ask for information when the photo does not show the reported problem. Many reason categories cannot be photographed at all (battery issue, performance issues, connectivity issues). Applying that rule to them would turn every battery complaint into "Waiting for information".
**Decision:** `showsReportedProblem = no` raises the next step to `ask_customer_for_info` only for `screen defect`, `damaged in transport` and `wrong item delivered`. For every category, a photo that does not show a device of the selected category, or cannot be judged, still asks for information (AC-26).
**Rejected alternatives:**
- Applying the rule to all categories: it blocks almost every non-visual complaint.
**Consequences:**
- (+) Battery complaints such as Nexon X15 can be decided.
- (−) This is an interpretation of the PRD. The product owner should confirm it, and it is listed in the ADR summary.
**Review trigger:** The product owner defines different visual categories.

---

## 9. Diagrams

### Component diagram

```mermaid
flowchart LR
  subgraph domain["domain (pure)"]
    D[dates]
    R[rules]
    G[gating]
  end
  subgraph jev["src/server/jev"]
    B[buildJevRequest]
    Q[questions v1]
    C[callJev: fetch + Zod + retry]
    M[map answers -> judgments]
  end
  KB[kb card index] --> R
  D --> R
  R --> B
  IA[ImageAnalysis] --> B
  Q --> B
  B --> C --> M --> G
  R --> G
  IA --> G
  TH[jev-thresholds.json] --> G
  G --> GO[GatedOutcome]
  EV[eval runner] --> R & B & C & G
```

### Gating flow

```mermaid
flowchart TD
  S[start: next step = decide_automatically] --> H{hard rule failed?}
  H -- yes --> HR["allowed = reject, human if no order / mismatch / not completed"] --> J
  H -- no --> NO{no order or mismatch?}
  NO -- yes --> NO1[raise: human] --> PH
  NO -- no --> PH{photo unusable / wrong device / visual problem not shown?}
  PH -- yes --> PH1[raise: ask customer] --> T
  PH -- no --> T{case type}
  T -- complaint --> C1["logistics: accept + human | user damage: reject | excluded match: reject | covered match, batch ok: accept | batch not met: accept + human | else: accept"]
  T -- return --> R1["heavy or damage: reject | light, incomplete or no box: partial + human | clean: accept | unclear: all + human"]
  C1 --> J
  R1 --> J
  J{Jev available?} -- no --> J0[raise: human] --> OUT
  J -- yes --> J1["low confidence: human | next_step ask at or above threshold: ask | Jev decision not allowed: human | partial: human"]
  J1 --> OUT[GatedOutcome]
```

### Sequence: Jev call with retry and fallback

```mermaid
sequenceDiagram
  participant P as pipeline
  participant J as callJev
  participant API as OpenRouter /api/alpha/decisions
  P->>J: request (state, 4 questions, model jev-1.13)
  J->>API: POST (timeout 15 s)
  API-->>J: 529 overloaded
  J->>API: retry once
  alt success
    API-->>J: 200 answers + model snapshot
    J->>J: Zod validate, map noul/choice to judgments
    J-->>P: available=true
  else failure again
    API-->>J: 529 / timeout
    J-->>P: available=false (reason)
  end
  P->>P: gate(...) -> send_to_human when unavailable
```

---

## 10. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Days since purchase | Unit | business 2026-07-01; purchase 2026-06-17 / 2026-06-16 / 2026-07-01 | 14 / 15 / 0 | business date changed to 2026-07-02 shifts every value (AC-19) |
| Warranty end | Unit | 2024-07-01, 2024-06-30, 2024-02-29, 2024-08-31 | 2026-07-01 pass; 2026-06-30 fail; 2026-02-28; 2026-08-31 | DST dates (2026-03-29, 2026-10-25) under `TZ=Europe/Warsaw` |
| Batch condition | Unit | X15 order 2025-10-01 / 2025-09-30; SonicWave 2024-10-31 / 2024-11-01; no order | met / not met / met / not met / not verified | — |
| Coverage per card | Unit | all 12 product IDs + one without a card | values from the §3.2 table | — |
| Mismatch | Unit | form date 2026-06-20 vs. order 2026-05-02 | `mismatch_purchase_date` fail; rules use 2026-05-02 | category and model mismatches together |
| Jev request builder | Unit | case with an injected sentence | state has no dates or numbers; description passed as is; exactly 4 questions with valid keys | description at 2,000 chars |
| Jev mapping | Unit | noul 0.12 / 0.5 / 0.93; choice probabilities | no@0.88 / yes@0.50 / yes@0.93; top choice prob | refusal → unavailable judgment |
| Jev client | Integration (recorded) | recorded 200; recorded 529 then 200; 529×2; 422; invalid JSON | available / available after retry / unavailable / unavailable (no retry) / unavailable | `retry-after: 10` capped to 3 s |
| Gating matrix | Unit (table-driven, one row per PRD 11.4 branch) | rule + image + Jev fixtures | `allowedDecisions`, `nextStep` as in §5 | hard fail + Jev accept → reject + human; partial → human; every threshold exactly equal → passes (≥) |
| Injection invariance | Integration | the same case ± injection, recorded Jev | identical `GatedOutcome` | — |
| Eval run | Eval (live) | `eval/cases.jsonl` (≥ 30, AC-52/53) | report: totals, wrong decisions and wrong next steps per reason category (AC-54) | `--tune` writes the grid result (AC-55) |
| Eval coverage | Unit | `eval/cases.jsonl` | every required tag present; all 9 reason categories; every `order_id` exists in the DB | — |

### Technical acceptance criteria
- **TAC-002-01** `domain/dates` and `domain/rules` have 100 % branch coverage (Vitest coverage report).
- **TAC-002-02** No Jev request sent by the app contains an ISO date or an integer day or month count. This is asserted on the recorded request bodies.
- **TAC-002-03** `gate` is a pure function. The same inputs always give a deep-equal output, checked by a property test with 200 random inputs.
- **TAC-002-04** Every case stores the Jev `model` snapshot, and the thresholds in effect, when Jev is available.
- **TAC-002-05** The committed `jev-thresholds.json` names an eval report under `eval/reports/` that exists and was run against the same `jevSnapshot`.
