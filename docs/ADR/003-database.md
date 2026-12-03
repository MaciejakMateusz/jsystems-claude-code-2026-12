# ADR-003: Database: SQLite Driver, Seeding, Schema, Migrations, Read-only Access and Indexes

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** [`000-main-architecture.md`](000-main-architecture.md)

---

## 1. Scope

This ADR covers:
- choosing the SQLite driver
- how the provided sample data is seeded
- the schema of the app's own tables, and how migrations run
- the three connection types and how read-only access is enforced in code
- the SQL guard used by Phase 2 analytics: single SELECT, row limit, timeout and audit log
- the indexes, with query plans
- the text-to-SQL recommendation, which is detailed in ADR-006

Out of scope: the content of analytics answers (ADR-006) and product cards (ADR-005).

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| Node.js `node:sqlite` (Node 24.22.1 on the VMs, SQLite 3.53.4) | https://nodejs.org/api/sqlite.html | `DatabaseSync`, `readOnly`, `setAuthorizer`, `StatementSync.iterate`, `columns` |
| SQLite authorizer action codes | https://www.sqlite.org/c3ref/c_alter_table.html | Allow-list of actions |
| SQLite query planner | https://www.sqlite.org/eqp.html | `EXPLAIN QUERY PLAN` |
| SQLite FTS5 | https://www.sqlite.org/fts5.html | Available (compile option `ENABLE_FTS5`), not used now (ADR-005) |
| Node `child_process.fork` | https://nodejs.org/api/child_process.html | Analytics executor with a hard timeout |
| Exercise data | `course-materials/exercise-data/README.md`, `schema.sql`, `load-sqlite.mjs` | Seed |

---

## 3. Component Design

### 3.1 Files
- `app/data/app.db` is the single database file (user decision). It is git-ignored (`*.db` is already in `.gitignore`, and `app/data/` is added).
- `app/data/tmp/lab.db` is a temporary output of the provided loader. It is deleted after the seed.
- `app/db/migrations/NNN_description.sql` holds the app tables, views and their indexes. Files are applied in order exactly once.
- `app/db/sample-indexes.sql` holds the indexes on the sample tables. It is re-applied after every reseed.

### 3.2 Seed (`npm run db:seed`, from `app/`)
1. Run the **unmodified** loader `node ../course-materials/exercise-data/load-sqlite.mjs` with `cwd = app/data/tmp`. It creates `lab.db` there from `schema.sql` and the CSVs. Measured on this machine: 60 / 800 / 5,042 / 6,880 / 435 rows.
2. Open `app.db` with the writer connection.
3. `ATTACH` `lab.db`.
4. In one transaction:
   - drop the five sample tables in `app.db` if they exist (app tables are untouched)
   - recreate them by running `schema.sql`
   - `INSERT … SELECT` from the attached database
5. `DETACH`, delete `tmp/lab.db`, apply `sample-indexes.sql`, then run `ANALYZE`.
6. Run the migrations (§3.3), so a fresh checkout needs only `npm run db:seed`.

A reseed never touches `cases*`, `analytics_audit_log` or `schema_migrations` (TAC-07). The app never inserts generated orders, customers or products (AC-58).

### 3.3 Migrations (`npm run db:migrate`)
- A plain Node script (`scripts/db-migrate.mjs`), with no ORM.
- It creates the table `schema_migrations(version TEXT PRIMARY KEY, applied_at TEXT)`.
- It applies each pending `NNN_*.sql` in its own transaction and records the version.
- `next dev` and `next start` do **not** migrate automatically. Instead the server checks at startup that the latest migration version is applied, and stops with "Run npm run db:migrate" if it is not.

### 3.4 Connections (`src/server/db/connections`)

| Connection | Opened as | Used by | Enforcement |
|---|---|---|---|
| **Writer** | `DatabaseSync(path)` with `PRAGMA journal_mode=WAL`, `foreign_keys=ON`, `busy_timeout=5000` | **only** `repositories/cases` and the seed/migrate scripts | Lint rule: the module `db/writer` may be imported only by `repositories/cases` |
| **Reader** | `DatabaseSync(path, { readOnly: true })` + `PRAGMA query_only=1` + `setAuthorizer` (allow-list) | `repositories/sample`, agent tools, `/api/orders`, override stats | Engine-level: "attempt to write a readonly database" / "not authorized" |
| **Analytics executor** | A long-lived child process (`child_process.fork`) that opens its own read-only connection with the same PRAGMA and authorizer | Phase 2 analytics only | Read-only connection, authorizer, SQL guard, row limit, **hard timeout by killing the process** |

**Authorizer allow-list:** `SQLITE_SELECT`, `SQLITE_READ`, `SQLITE_FUNCTION` and `SQLITE_RECURSIVE`. Every other action returns `SQLITE_DENY`, which blocks INSERT, UPDATE, DELETE, every CREATE/DROP/ALTER, PRAGMA, ATTACH, DETACH and transactions.

Experiment on this machine with the read-only connection and the authorizer:
- `DROP TABLE orders` → "not authorized"
- `PRAGMA table_info(orders)` → "not authorized"
- `ATTACH 'x.db'` → "not authorized"
- a `WITH … SELECT` statement runs normally

### 3.5 SQL guard and executor (Phase 2, `src/server/analytics/sql`)
This is the order of checks. Each step logs its outcome to the audit log.

1. **Lexical guard (pure, unit-tested).** It strips comments and string literals and trims a trailing `;`.
   - Any remaining `;` → `blocked: multiple_statements`.
   - The first keyword must be `SELECT` or `WITH`, otherwise `blocked: not_select`.
   - Any of the keywords `INSERT`, `UPDATE`, `DELETE`, `REPLACE`, `CREATE`, `DROP`, `ALTER`, `ATTACH`, `DETACH`, `PRAGMA`, `VACUUM`, `REINDEX`, `ANALYZE`, `BEGIN`, `COMMIT` or `ROLLBACK` outside literals → `blocked: forbidden_keyword`.
   - SQL longer than 5,000 characters → `blocked: too_long`.
   - **Why the guard is required:** `node:sqlite` `prepare("select 1; select 2")` **succeeds silently**, compiling only the first statement (measured). Without this check, a multi-statement input would not be detected.
2. **Prepare** in the executor. Errors from the authorizer → `blocked: not_authorized`. Other SQL errors → `error`, with the SQLite message passed back to the agent for correction (at most 2 corrections, AC-63).
3. **Execute with a row limit.** `stmt.iterate()` stops after `ANALYTICS_ROW_LIMIT + 1` rows. The extra row only sets `truncated = true`, and the result keeps 500 rows (AC-61). No SQL rewriting is done, because adding `LIMIT` to the end of arbitrary SQL breaks some queries.
4. **Timeout.** The parent process kills the child after `ANALYTICS_TIMEOUT_MS` (5,000 ms) and starts a new one. The result is `outcome = timeout`.
   - **Why a process and not a worker:** a measured run on this machine showed that `worker.terminate()` does **not** interrupt a running synchronous SQLite step. The worker exited only after the query finished, 27.8 s later.
   - In the same test, killing a forked child stopped the query **31 ms** after the kill.
   - `node:sqlite` exposes no `sqlite3_interrupt` or progress handler.
5. **Audit.** The writer connection (through `repositories/cases`' audit method) inserts one `analytics_audit_log` row for every executed **or** blocked query (AC-62).

---

## 4. Data Structures: app tables (migration `001_app_tables.sql`)

All IDs are TEXT UUIDs. Timestamps are ISO-8601 UTC strings. JSON columns are TEXT checked with `json_valid`.

**`cases`**

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT PK | UUID v4 |
| `case_type` | TEXT NOT NULL | CHECK in (`complaint`, `return`) |
| `status` | TEXT NOT NULL | CHECK in (`open`, `waiting_for_information`, `closed`) (AC-47) |
| `order_id`, `product_id`, `customer_id` | INTEGER NULL | Reference the sample tables. **No FK constraint**, so a reseed can drop and recreate the sample tables. Integrity is checked when the case is created. |
| `equipment_category`, `model`, `purchase_date`, `reason_category`, `description` | TEXT | The form values as submitted |
| `form_json` | TEXT NOT NULL | The full submitted form, including mismatch choices |
| `business_date` | TEXT NOT NULL | The date in effect (AC-46) |
| `image_path`, `image_sha256`, `image_mime`, `image_bytes` | TEXT/TEXT/TEXT/INTEGER | The original image (D-000-6) |
| `image_prompt_type` | TEXT NOT NULL | `complaint` / `return` (AC-23) |
| `image_analysis_json` | TEXT NOT NULL | `ImageAnalysis` |
| `jev_available` | INTEGER NOT NULL | 0/1 |
| `jev_model_snapshot` | TEXT NULL | e.g. `typesafe/jev-1.13-20260917` |
| `thresholds_json` | TEXT NOT NULL | |
| `gated_outcome_json` | TEXT NOT NULL | |
| `next_step` | TEXT NOT NULL | The effective next step, after the agent check |
| `current_proposal_seq` | INTEGER NULL | Points to `case_proposals` |
| `final_decision` | TEXT NULL | CHECK in (`accept`, `reject`, `partial_refund`) |
| `decision_source` | TEXT NULL | CHECK in (`ai`, `human`) |
| `override_reason` | TEXT NULL | CHECK: NULL, or length ≥ 10 when `decision_source = 'human'` |
| `vision_model`, `agent_model` | TEXT NOT NULL | Model IDs used |
| `model_usage_json` | TEXT | Tokens and cost per call |
| `created_at`, `updated_at`, `closed_at` | TEXT | A CHECK requires `closed_at`, `final_decision` and `decision_source` to be set together, and only when `status = 'closed'` |

**`case_rule_results`:** `case_id` (FK → cases ON DELETE CASCADE), `rule_key`, `status`, `label`, `value`, `hard` (0/1), `detail_json`. PK (`case_id`, `rule_key`).

**`case_jev_judgments`:** `case_id` (FK), `judgment_key`, `answer`, `probability` (REAL, 0–1), `threshold` (REAL), `low_confidence` (0/1), `raw_json`. PK (`case_id`, `judgment_key`).

**`case_proposals`:**

| Column | Notes |
|---|---|
| `case_id` | FK → cases |
| `seq` | INTEGER |
| `source` | `first_message` / `chat` |
| `decision` | |
| `next_step` | |
| `justification_json` | |
| `status` | `accepted` / `conflict` |
| `conflict_json` | |
| `message_id` | |
| `created_at` | |

PK (`case_id`, `seq`). The first proposal is `seq = 1`; the latest accepted proposal is `cases.current_proposal_seq` (AC-41, AC-46).

**`case_messages`:** `id` (the AI SDK message ID, PK), `case_id` (FK), `seq`, `role` (`user` / `assistant`), `parts_json` (the `UIMessage.parts`), `aborted` (0/1), `created_at`. UNIQUE (`case_id`, `seq`).

**`analytics_audit_log`:** `id` INTEGER PK, `session_id` TEXT NOT NULL, `created_at`, `sql_text`, `outcome` CHECK in (`success`, `error`, `blocked`, `timeout`), `block_reason` NULL, `row_count` NULL, `truncated` (0/1), `duration_ms`, `error_code` NULL.

**View `v_all_cases`** (migration `002_views.sql`, used by analytics, AC-66) is a `UNION ALL` of two parts:
- **Historical part:** rows of `complaints` joined to `orders` and `products`.
  - Source = `history`.
  - Decision vocabulary mapped `accepted → accept`, `rejected → reject`, `partial refund → partial_refund`.
- **App part:** rows of `cases` that are closed, plus open ones with a NULL decision.
  - Source = `app`.

Common columns:
- `source`
- `case_type`
- `reason_category`
- `created_at` (date)
- `order_id`, `customer_id`, `product_id`
- `product_name`, `product_category`, `supplier`
- `decision`
- `decision_source`
- `status`

**Statuses and transitions** (enforced in `repositories/cases`; any other update → `409`):

```mermaid
stateDiagram-v2
  [*] --> open: case created (next step decide/human)
  [*] --> waiting_for_information: case created (next step ask)
  waiting_for_information --> open: revised proposal with next step decide/human
  open --> waiting_for_information: revised proposal with next step ask
  open --> closed: Confirm / Override
  waiting_for_information --> closed: Override
  closed --> [*]
```

---

## 5. Indexes and query plans

`schema.sql` has no indexes on purpose. The following indexes go into `db/sample-indexes.sql` (sample tables) and migrations (app tables):

| Index | Serves |
|---|---|
| `ix_order_items_order (order_id)` | Order lookup: products on an order (form, `lookup_order`) |
| `ix_orders_customer (customer_id)` | Customer history (form card, `get_customer_history`) |
| `ix_complaints_order (order_id)` | Customer history join |
| `ix_complaints_product_type_created (product_id, type, created_at)` | "How many Nexon X15 returns last quarter" (AC-65) |
| `ix_complaints_type_created (type, created_at)` | "Which supplier has a growing number of complaints" (AC-65) |
| `ix_products_name (name)` | Product by name in analytics |
| `ix_cases_status_closed (status, closed_at)`, `ix_cases_product (product_id)`, `ix_case_messages_case (case_id, seq)`, `ix_audit_session (session_id, created_at)` | Override stats, chat history, audit |

**Measured plans** (on this machine, 2026-12-03, `EXPLAIN QUERY PLAN` on the seeded data; timings are the mean of 200 runs):

| Query | Before | After |
|---|---|---|
| Q1 items of order 1234 | `SCAN oi` → `SEARCH p USING INTEGER PRIMARY KEY` — 0.92 ms | `SEARCH oi USING INDEX ix_order_items_order (order_id=?)` — 0.36 ms |
| Q2 last 5 cases of customer 681 | `SCAN c` → PK lookups → `USE TEMP B-TREE FOR ORDER BY` — 0.50 ms | `SEARCH o USING COVERING INDEX ix_orders_customer (customer_id=?)` → `SEARCH c USING INDEX ix_complaints_order (order_id=?)` — 0.44 ms |
| Q3 complaints per supplier per month since date | `SCAN c` → `USE TEMP B-TREE FOR GROUP BY` — 0.74 ms | `SEARCH c USING INDEX ix_complaints_type_created (type=? AND created_at>?)` — 1.23 ms |
| Q4 Nexon X15 returns in a quarter | `SCAN c` — 0.39 ms | `SEARCH p USING COVERING INDEX ix_products_name (name=?)` → `SEARCH c USING INDEX ix_complaints_product_type_created (product_id=? AND type=? AND created_at>? AND created_at<?)` — 1.15 ms |

How to read these numbers:
- At 435 complaints, a full scan is already sub-millisecond, and the index range scans for Q3 and Q4 are not faster yet.
- The indexes are chosen for the **plan shape**: every lookup becomes a `SEARCH` and no lookup is a `SCAN`. That keeps lookups O(log n) as the saved app cases grow.
- Q1 and Q2 already gain on order lookup, because those queries run on every form blur and every agent tool call.
- TAC-003-04 checks the plan shape, not the timing.

---

## 6. Interface Contracts

| Function | Input | Output | Errors |
|---|---|---|---|
| `sample.getOrder(orderId)` | int | order, items, customer id, or null | — |
| `sample.getCustomerHistory(customerId, limit)` | int, ≤ 10 | counts + rows (from `v_all_cases`, so app cases also count) | — |
| `sample.getEnums()` | — | distinct categories and reasons (AC-02/03) | — |
| `cases.create(snapshot)` | the full pipeline result | case id. Inserts into `cases`, `case_rule_results` and `case_jev_judgments` in one transaction, after the image file is written. If the insert fails, the file is deleted. | `DbWriteFailed` |
| `cases.appendTurn(caseId, messages, proposal?)` | messages and an optional proposal | — | 409 if the case is closed |
| `cases.close(caseId, action)` | confirm or override | closed summary | 409, 422 |
| `cases.audit(entry)` | audit row | — | — |
| `analytics.execute(sql, sessionId)` | SQL text | `{ outcome, columns, rows, truncated, durationMs, error? }` | never throws to the caller |

---

## 7. Technical Decisions

### D-003-1 `node:sqlite` instead of `better-sqlite3`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Next.js runs on Windows Server VMs without Visual Studio Build Tools. Node is v24.22.1 (checked with `node --version`).
**Decision:** Use the built-in `node:sqlite`. On Node 24.22.1 it loads without an experimental warning, ships SQLite 3.53.4 with FTS5 and math functions, and exposes the `readOnly` option, `setAuthorizer`, `iterate()`, `columns()` and `enableLoadExtension`, all verified here. Being a `node:` builtin, it needs no `serverExternalPackages` entry.

**Risks to check in the first spike:**
- Confirm that a Route Handler importing `node:sqlite` works under both `next dev` and `next build` / `next start`.
- Do not enable `cacheComponents`. Next.js issue #86379 reported SQLite routes being treated as static under Cache Components.

**Rejected alternatives:**
- `better-sqlite3`: a native module. Prebuilt binaries usually exist for win32-x64, but a Node ABI mismatch falls back to `node-gyp`, which needs build tools that the VMs do not have. It also needs `serverExternalPackages`, and it adds nothing we use: its `timeout` is only a busy timeout, and it cannot interrupt a query either.
- An ORM (Drizzle or Prisma): more setup than a PoC with about 7 tables needs. Prisma's engine is another native binary.

**Consequences:**
- (+) Zero install friction, the same driver as the provided loader, and an authorizer for defence in depth.
- (−) The API is synchronous. That is fine for one user. The query timeout needs a child process (§3.5).

**Review trigger:** Concurrent users block each other's requests, or the app moves off Node 24.

### D-003-2 One database file, sample tables reseeded through ATTACH
**Status:** Accepted (user decision)
**Date:** 2026-12-03
**Context:** Phase 2 analytics must join app cases with the sample data (AC-66). The provided loader deletes and recreates its output file.
**Decision:** Use a single `app.db`. The seed runs the **existing** loader into a temporary file, then copies the five tables in through ATTACH (§3.2). App tables reference sample IDs without FK constraints.
**Rejected alternatives:**
- Two files ATTACHed at query time: the user rejected this. It would also need ATTACH to be allowed on the analytics connection, which the authorizer forbids.
- Modifying the loader: it is shared course material.
**Consequences:**
- (+) Analytics is a single-file query, and the authorizer can forbid ATTACH.
- (−) No FK protection between cases and orders. Integrity is checked when the case is created, and the sample data never changes.
**Review trigger:** The sample data starts being edited in place.

### D-003-3 Read-only enforced by engine and process, not by prompts
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The brief and AC-40/60/61 require the agent tools and analytics to be read-only, with a single SELECT, a row limit, a timeout and an audit log, all enforced in code.
**Decision:** Use the three layers in §3.4–3.5:
- a read-only connection
- the authorizer allow-list
- a lexical single-SELECT guard

Add to that the `iterate`-based row cap, kill-based timeouts in a child process, and an audit row for every attempt. Agent tools never accept SQL: they call fixed, parameterized repository functions.
**Rejected alternatives:**
- Prompt-only restrictions: they can be bypassed.
- `worker_threads` for the timeout: measured not to interrupt SQLite.
- Wrapping user SQL in `SELECT * FROM (…) LIMIT 501`: it breaks `WITH` and `ORDER BY`, and still needs the other guards.
**Consequences:**
- (+) A model that writes `DROP TABLE` cannot change data, even if the guard has a bug.
- (−) One extra Node process (about 40 MB) and a respawn cost of about 100 ms after a timeout.
**Review trigger:** Several analytics users at the same time (use a pool of executors).

### D-003-4 Text-to-SQL for the support manager (detailed in ADR-006)
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The brief asks for a recommendation between text-to-SQL and predefined parameterized queries.
**Decision:** Use text-to-SQL over a curated surface: the `v_all_cases` view plus the sample tables, with a schema description in the prompt and the guards above. Predefined queries cannot meet AC-59..65: those ACs cover open questions, an agent that writes one SELECT, correction retries and the SQL shown on request. The risks and their mitigations are in ADR-006 §6.
**Rejected alternatives:**
- Only predefined parameterized queries: the safest option, but it fails AC-65's open questions ("which supplier…") and the PRD flow 4.10.
**Consequences:**
- (+) Meets the PRD.
- (−) Numbers can be wrong without any error. This is mitigated by golden-SQL tests for the AC-65 questions.
**Review trigger:** A real (non-synthetic) database, or numbers used for business decisions without review.

---

## 8. Diagrams

### Component diagram

```mermaid
flowchart LR
  subgraph scripts
    SEED[db-seed.mjs] --> LOADER[exercise-data/load-sqlite.mjs - unmodified]
    SEED --> IDX[sample-indexes.sql]
    MIG[db-migrate.mjs] --> MF[migrations/NNN_*.sql]
  end
  subgraph server
    W[writer connection] --> CR[repositories/cases]
    RD[reader: readOnly + query_only + authorizer] --> SR[repositories/sample]
    SR --> TOOLS[agent tools] & ORD[/api/orders/] & OV[override stats]
    G[SQL lexical guard] --> EXP[executor parent: timeout + respawn]
    EXP -- fork --> EXC[[child: readOnly + authorizer + iterate cap]]
    EXP --> CR
  end
  LOADER --> TMP[(data/tmp/lab.db)] -- ATTACH copy --> DB[(data/app.db)]
  W --> DB
  RD --> DB
  EXC --> DB
```

### Sequence: analytics query through the guard

```mermaid
sequenceDiagram
  participant A as analytics agent tool run_sql
  participant G as lexical guard
  participant P as executor parent
  participant C as child (read-only)
  participant L as audit (writer)
  A->>G: sql
  alt multiple statements / not SELECT / forbidden keyword
    G-->>A: blocked(reason)
    G->>L: outcome=blocked
  else ok
    G->>P: sql
    P->>C: run (timer 5 s)
    alt finishes
      C-->>P: columns, ≤501 rows
      P->>P: truncate to 500, truncated flag
      P->>L: outcome=success/error, row_count, duration
      P-->>A: result
    else timer fires
      P->>C: kill, then respawn
      P->>L: outcome=timeout
      P-->>A: timeout
    end
  end
```

### Sequence: seed

```mermaid
sequenceDiagram
  participant S as db-seed
  participant L as load-sqlite.mjs
  participant DB as app.db
  S->>L: node load-sqlite.mjs (cwd=data/tmp)
  L-->>S: tmp/lab.db (60/800/5042/6880/435)
  S->>DB: ATTACH tmp/lab.db, BEGIN
  S->>DB: DROP 5 sample tables, run schema.sql, INSERT…SELECT
  S->>DB: COMMIT, DETACH
  S->>DB: sample-indexes.sql, ANALYZE
  S->>DB: run pending migrations
```

---

## 9. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Seed counts | Integration | clean `data/` | 60/800/5,042/6,880/435 rows | reseed keeps an existing `cases` row |
| Migrations | Integration | empty DB; already-migrated DB | all versions applied once; second run is a no-op | a failing migration rolls back its transaction |
| Reader cannot write | Integration | INSERT/UPDATE/DELETE/DROP/ATTACH/PRAGMA on the reader | `attempt to write a readonly database` or `not authorized` | `PRAGMA query_only=0` → not authorized |
| Lexical guard | Unit (table-driven) | `SELECT 1`, `select 1;`, `SELECT 1; DROP TABLE orders`, `/* x */ DROP TABLE orders`, `WITH x AS (…) SELECT`, `SELECT ';' AS s`, `SELECT "drop" FROM t`, `PRAGMA table_info(x)`, 5,001-char SQL | pass, pass, blocked, blocked, pass, pass, pass, blocked, blocked | keywords inside string literals and quoted identifiers do not trigger a block |
| Row limit | Integration | `SELECT * FROM order_items` | 500 rows, `truncated = true`, audit `row_count = 500` | exactly 500 rows → `truncated = false` |
| Timeout | Integration | the recursive CTE from the experiment (50M rows) | `timeout` at ≤ 5.5 s; the next query succeeds on the respawned child | — |
| Audit | Integration | one success, one error, one blocked, one timeout | 4 rows with the right outcome and session ID | — |
| Case transaction | Integration | the insert fails after the image is written | no rows and no image file left | — |
| Close rules | Integration | double close; override with a 9-char reason; override with the same decision | 409; 422; 422 | — |
| Query plans | Integration | Q1–Q4 from §5 | the plan contains `SEARCH … USING INDEX` / `COVERING INDEX` and no `SCAN` of complaints, orders or order_items | — |
| `v_all_cases` | Integration | one closed app case + the history | historical vocabulary mapped; the app case is visible with `decision_source` | — |

### Technical acceptance criteria
- **TAC-003-01** `app/data/` and every `*.db` file are git-ignored. `git status` after seeding shows no database files.
- **TAC-003-02** Only `src/server/repositories/cases.ts` and `scripts/` import the writer module. This is enforced by an ESLint `no-restricted-imports` override.
- **TAC-003-03** Every analytics attempt, including a blocked one, produces exactly one audit row (AC-62).
- **TAC-003-04** The query-plan test passes on a freshly seeded DB.
- **TAC-003-05** A process killed on timeout leaves no locked database: a write on the writer connection succeeds within 1 s afterwards.
