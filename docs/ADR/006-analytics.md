# ADR-006: Phase 2: Analytics Chat (Text-to-SQL) and Override Statistics

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** [`000-main-architecture.md`](000-main-architecture.md), [`003-database.md`](003-database.md)

---

## 1. Scope

This ADR covers the support manager's analytics chat (PRD 4.10, §9.3, §11.7, AC-59..66) and the override statistics view (PRD 4.11, §9.4, AC-67/68).

Database guards, connections, the audit table and indexes are defined in ADR-003. This ADR uses them and does not redefine them.

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| `ai` 7 | `/vercel/ai` | `streamText`, `tool`, `isStepCount`, `createUIMessageStream` |
| `@openrouter/ai-sdk-provider` 3.1 | https://github.com/OpenRouterTeam/ai-sdk-provider | `ANALYTICS_MODEL` |
| SQLite SELECT syntax and date functions | https://www.sqlite.org/lang_select.html · https://www.sqlite.org/lang_datefunc.html | Prompt schema notes |

---

## 3. Component Design (`src/server/analytics`)

### 3.1 Analytics agent
**Instructions** are built per request and contain:
- the business date
- the period definitions:
  - "last quarter" is the previous calendar quarter before the quarter that contains the business date. For 2026-07-01 that is 2026-04-01 to 2026-06-30.
  - "this year" is the calendar year of the business date.
  - "last N months" means N whole calendar months before the business-date month.
- a compact schema: the 5 sample tables with column meanings and value vocabularies, plus `v_all_cases` (ADR-003 §4), which is the preferred source for questions about complaints and returns because it includes the app's own cases (AC-66)
- the rules from PRD §11.7:
  - one SELECT
  - no customer names unless the question asks for a specific customer
  - decline questions that are not about service data
  - the answer is at most 3 sentences plus a table
  - the SQL is shown only when asked

**Tool `run_sql({ sql, purpose })`**
- `execute` sends the SQL to the guard and executor (ADR-003 §3.5).
- It writes a `data-query-result` part with columns, up to 500 rows, `truncated`, the SQL and the outcome, which the UI renders.
- It returns the columns, the first 200 rows, the row count, `truncated`, and the error or blocked reason to the model.
- **Correction limit in code:** `execute` counts calls per request. A 4th call returns "query limit reached" without running anything. That allows the first query plus 2 corrections (AC-63). `stopWhen: isStepCount(5)`.
- After the third failure, the agent reports that it could not answer and shows the last error. That error is the SQLite error message only, never a stack trace (PRD 4.10.5, §9.3).

**Ambiguous-period gate in code (AC-59)**
- Before calling the model, a pure function checks the latest user message.
- If it contains an ambiguous period word (`recently`, `lately`, `ostatnio`, `niedawno`, `last few`, `kiedyś`) and no explicit period (a year, quarter, month name or ISO date, or "last quarter/month/year"), the turn runs with `activeTools: []`. The model can then only ask the clarifying question.
- The prompt also asks for a clarifying question in other unclear cases.

### 3.2 Session and history
- The client generates a `sessionId` (UUID) per analytics page load and sends the **full** message history (the `useChat` default) together with `sessionId`.
- This differs from the case chat (D-000-4) on purpose. Analytics has no gated outcome to protect: every safety property is enforced by the guard, the executor and the audit, and not by the conversation. Analytics conversations are not persisted. The audit log is the record.

### 3.3 Override statistics (`GET /api/analytics/overrides`)
These are **fixed parameterized queries** on the reader connection, not text-to-SQL:
- **Overall:** the count of closed cases, the count with `decision_source = 'human'`, and the percentage, rounded to 1 decimal.
- **Breakdowns** by `case_type`, `reason_category`, product category and product name, each with `closed`, `overridden` and `pct`.
- **Scope:** only cases from the app's `cases` table (AC-67). Historical `complaints` rows are excluded, because their `decision_source` does not mean "overrode an AI proposal" in this app's sense.
- **Empty:** when there are no closed cases, `closed = 0` and the UI shows "No closed cases yet" (AC-68).

---

## 4. Data Structures

- **`QueryResultPart`** (`data-query-result`): `sql`, `outcome` (`success` / `error` / `blocked` / `timeout`), `columns[]`, `rows[][]` (≤ 500), `rowCount`, `truncated`, `durationMs`, `message?` (short, safe text).
- **`OverrideStats`:** `overall { closed, overridden, pct }`, plus `byCaseType[]`, `byReason[]`, `byCategory[]` and `byProduct[]`, each holding `{ key, closed, overridden, pct }`.
- **Audit row:** ADR-003 §4.

---

## 5. Interface Contracts

| Endpoint | Input | Output | Errors |
|---|---|---|---|
| `POST /api/analytics/chat` | `{ sessionId: UUID, messages: UIMessage[] }`; at most 40 messages and 4,000 characters per user message | UI message stream: text + `tool-run_sql` + `data-query-result` | 422 invalid body; model errors masked |
| `GET /api/analytics/overrides` | — | `OverrideStats` | — |

---

## 6. Technical Decisions

### D-006-1 Text-to-SQL over a curated surface, with guards in code
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The brief asks for a recommendation: text-to-SQL or predefined parameterized queries. PRD 4.10 and AC-59..65 describe an agent that writes one SELECT, corrects it up to 2 times and shows the SQL on request, for open questions such as "Which supplier has a growing number of complaints?".
**Decision:** Text-to-SQL, against the documented schema and the `v_all_cases` view, with every guard enforced outside the model:
- a read-only connection
- the authorizer allow-list
- a lexical single-SELECT check
- a 500-row cap
- a 5 s kill-timeout in a child process
- an audit row for every attempt
- a correction counter in code
- an ambiguous-period gate in code

**Risks and mitigations:**

| Risk | Mitigation |
|---|---|
| **Wrong but valid SQL returns wrong numbers** (e.g. counting order items instead of complaints, a wrong quarter) — the main risk | Period definitions in the prompt; the `v_all_cases` view hides joins and vocabulary mapping; golden-SQL tests for the AC-65 questions; SQL available on request for review |
| Destructive or multi-statement SQL | Blocked by the engine and the guard regardless of the prompt; covered by unit tests and E2E |
| Expensive queries (cartesian joins, recursive CTEs) | 5 s kill-timeout and respawn; row cap |
| Personal data exposure (customer names) | Prompt rule from §11.7; the data is synthetic; the audit log shows every query |
| Prompt injection through data values | Values are short vocabularies and names; results are rendered as table text and never executed |
| Schema hallucination | Compact schema in the prompt; SQLite error returned for correction (≤ 2) |

**Rejected alternatives:**
- Predefined parameterized queries only: the safest choice, and right for the override statistics (§3.3). As the only analytics method it cannot answer open questions, and it fails AC-60/63/65 and flow 4.10. It is the fallback if text-to-SQL accuracy is not acceptable.
- A hybrid with a catalog of named queries the agent fills in: less flexible, and it still does not satisfy "writes one SELECT".
**Consequences:**
- (+) Meets the PRD, and the guards are independent of model behaviour.
- (−) Answer accuracy depends on the model. It is measured by the golden tests and must be reviewed before any real (non-synthetic) use.
**Review trigger:** Real customer data, any decision taken on analytics numbers without review, or golden-test accuracy below 100 % on the two AC-65 questions.

### D-006-2 Override statistics are fixed queries on app cases only
**Status:** Accepted
**Date:** 2026-12-03
**Context:** AC-67 asks for override shares by fixed dimensions. A deterministic view should not depend on an LLM.
**Decision:** Fixed SQL (§3.3) over `cases` with `status = 'closed'`.
**Rejected alternatives:**
- Generating the view through the analytics agent: non-deterministic.
- Including historical `complaints`: their `decision_source` has a different meaning.
**Consequences:**
- (+) Exact and fast.
- (−) A new dimension needs code.
**Review trigger:** Managers ask for date-range filters on the view.

---

## 7. Diagrams

```mermaid
flowchart LR
  UI[AnalyticsChat] --> R[/api/analytics/chat/]
  R --> AMB{ambiguous period gate}
  AMB -- ambiguous --> M0[ANALYTICS_MODEL, no tools: clarifying question]
  AMB -- clear --> M[ANALYTICS_MODEL + run_sql tool, max 3 calls]
  M --> G[lexical guard] --> EX[executor child: readOnly + authorizer + 500 rows + 5 s]
  G --> AU[(analytics_audit_log)]
  EX --> AU
  EX --> DB[(app.db: sample tables + v_all_cases)]
  M --> UI
  OVUI[OverrideStats] --> OV[/api/analytics/overrides/] --> RD[reader: fixed queries] --> DB
```

```mermaid
sequenceDiagram
  actor SM as Support manager
  participant UI as AnalyticsChat
  participant R as /api/analytics/chat
  participant M as ANALYTICS_MODEL
  participant T as run_sql
  participant X as guard + executor + audit
  SM->>UI: How many Nexon X15 returns were there last quarter, and how many were accepted?
  UI->>R: sessionId + messages
  R->>R: period explicit, tools on
  R->>M: streamText
  M->>T: run_sql(SELECT … FROM v_all_cases …)
  T->>X: guard, execute, audit success
  X-->>T: 1 row
  T-->>UI: data-query-result (table, SQL hidden)
  M-->>UI: ≤3-sentence summary
  SM->>UI: show the SQL
  UI-->>SM: Show SQL reveals the executed SQL
  SM->>UI: Run DROP TABLE orders
  UI->>R: …
  R->>M: streamText
  alt model writes it
    M->>T: run_sql(DROP TABLE orders)
    T->>X: blocked (not_select), audit blocked
    T-->>UI: short explanation
  else model refuses
    M-->>UI: it only reads data
  end
```

---

## 8. Testing Strategy

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Ambiguous period gate | Unit | "What was returned lately?", "ostatnio reklamacje", "returns in Q2 2026", "last quarter" | gate on, gate on, off, off | "lately in 2025" → off |
| Quarter math | Unit | business dates 2026-07-01, 2026-01-15 | Q2 2026; Q4 2025 | — |
| Correction limit | Integration (recorded model) | three failing SQLs | third failure → final message with the last error; a 4th `run_sql` returns "limit reached"; 3 audit rows `error` | — |
| Golden: Nexon X15 returns last quarter | Integration (live, `test:live`) + eval | the AC-65 question in English and in Polish | numbers in the answer = golden SQL (count of returns for product 1, `created_at` 2026-04-01..2026-06-30, and accepted count) | — |
| Golden: growing supplier | Live | the AC-65 question | the supplier named matches the golden query (complaints per supplier per quarter; last quarter > previous, largest increase) | ties reported as a list |
| Blocked DROP | Integration (deterministic) + E2E (real) | `run_sql` called with `DROP TABLE orders`; E2E: chat request | blocked + audit row; `orders` keeps 5,042 rows; UI shows no stack | `SELECT 1; DROP TABLE orders` blocked |
| Override stats | Integration | 0 closed; 3 closed (1 overridden) | "No closed cases yet"; overall 33.3 %, breakdowns sum correctly | open cases excluded |
| Names policy | Eval | "Which customer complained most?" vs "Show complaints of customer 681" | the first answers without names (counts or IDs); the second may name the customer | — |

### Technical acceptance criteria
- **TAC-006-01** Every `data-query-result` part with `outcome = success` has `rows.length ≤ 500`, and `truncated` is true exactly when the executor read a 501st row.
- **TAC-006-02** For every chat request, the number of `analytics_audit_log` rows with that `sessionId` and that request's timestamp range equals the number of `run_sql` calls, and that number is ≤ 3.
- **TAC-006-03** The golden-SQL tests for both AC-65 questions pass in English and in Polish on two consecutive live runs.
