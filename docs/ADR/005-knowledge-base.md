# ADR-005: Knowledge Base: Product Cards for Rules and the Agent

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** [`000-main-architecture.md`](000-main-architecture.md)

---

## 1. Scope

This ADR covers how the 12 product cards in `course-materials/exercise-data/kb/*.md` are used:
- by the rules layer, which needs a deterministic coverage and batch condition (AC-20/21)
- by the agent's instructions, which carry the matching card
- by the chat tool `search_product_cards` (AC-39)

It also compares full-context injection, SQLite FTS5 and local embeddings with vector search, as the brief asks.

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| Product cards | `course-materials/exercise-data/kb/*.md` (Polish, 12 files, 9,066 bytes total) | Source data |
| SQLite FTS5 | https://www.sqlite.org/fts5.html (compiled into Node's SQLite; verified `ENABLE_FTS5`) | Next option, not used now |
| sqlite-vec | https://github.com/asg017/sqlite-vec | Vector option, not used |
| `node:sqlite` `loadExtension` | https://nodejs.org/api/sqlite.html | Needed only for the vector option |

---

## 3. Component Design (`src/server/kb`)

**Card loader**
- Reads the 12 Markdown files once at server start, from the path set in config (default `../course-materials/exercise-data/kb`).
- Parses the header bullet `ID w bazie` (the product ID), the title and the `## Znane problemy` section. It does not copy them anywhere.
- Fails fast if a file named in the index is missing.

**Card index (`card-index.json`, committed, authored once from the cards)**
- One entry per card: `productId`, `file`, `coverage` (`covered` / `excluded` / `no_known_issue`), `batchCondition` (`null` or `{ field: 'order_date', op: '>=' | '<=', date }`), and an English `issueLabel` for the panel.
- Values are listed in ADR-002 §3.2.
- The PRD (§8, AC-20/21) already fixes these values. Storing them as data means the rules never parse Polish prose.
- This is policy configuration, not generated sample data (PRD §7). It sits alongside `docs/policies/*.md`.

**Lookup used by the rules: `getCard(productId)`**
- Returns the card, or `null`, which shows as `no product card`.
- The known-issue text in the rule row is the verbatim Polish section text from the file (AC-20).

**Agent context**
- When a card matches, its **full text** (about 750 bytes on average) goes into the `PRODUCT_CARD` section of the instructions (ADR-001 §3.3).
- The agent quotes the card or translates it into English (PRD §8 Language).

**`search_product_cards({ query, category? })` (chat tool)**
- Runs in memory over the 12 cards. Scoring: an exact product-name match ranks first. After that, cards rank by the number of query terms found in the card text. Both the query and the card text are lower-cased and stripped of diacritics before matching; the cards are written without Polish diacritics.
- An optional `category` filter narrows the results.
- Returns at most 3 cards, each with product name, file, the full "Znane problemy" text and the coverage value.
- The tool description tells the agent to search by product name or category, and to use Polish keywords for symptoms (for example "bateria", "ekran", "szklo"), because the cards are in Polish.

---

## 4. Data Structures

- **`ProductCard`:** `productId`, `name`, `category`, `file`, `fullText`, `knownIssueText`, `coverage`, `batchCondition`, `issueLabel`.
- **`CardSearchResult`:** `productId`, `name`, `file`, `knownIssueText`, `coverage`, `score`.

---

## 5. Interface Contracts

| Function | Input | Output | Errors |
|---|---|---|---|
| `getCard(productId)` | int | `ProductCard` or `null` | — |
| `searchCards(query, category?)` | 2–100 chars | ≤ 3 `CardSearchResult` | empty array when nothing matches |
| `loadCards()` (startup) | config path | in-memory index | `KbIndexInvalid` (missing file, ID mismatch) stops the server |

---

## 6. Technical Decisions

### D-005-1 Full-context injection of the matching card, plus in-memory search, for 12 cards
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Three options were requested for comparison. The knowledge base is 12 cards with 9,066 bytes in total, which is about 3,000 tokens. The rules need an exact card per product ID, not a search result. The agent needs the matching card, and sometimes another card in chat, for example "is the X15 Creator also affected?".

| Option | How | Meets the PRD for 12 cards? | Cost | Becomes worth it when |
|---|---|---|---|---|
| **A. Full-context of the relevant card + in-memory search (chosen)** | Card by product ID into the instructions; a tool over 12 cards held in memory | Yes: an exact lookup for the rules, the full card in context, and a working search tool | ~0 (no index, no dependency) | — |
| B. SQLite FTS5 | A `kb_fts` virtual table (unicode61, `remove_diacritics 2`) built by the seed, BM25 ranking, one row per card section | Yes, but the extra ranking adds nothing at 12 cards | A seed step and a sync with files; Polish stemming is weak (no Polish stemmer in FTS5) | More than about **100 cards or about 30k tokens** of card text. At that size whole cards or categories no longer fit in a tool result, and ranked section retrieval is needed. |
| C. Local embedding model + vector search in SQLite (sqlite-vec) | Chunks embedded locally (e.g. a multilingual MiniLM via ONNX), vectors in `vec0`, kNN | Yes, and it would handle English queries against Polish text | A ~100+ MB model download, ONNX runtime and sqlite-vec native binaries on Windows (`enableLoadExtension`), re-embedding on change, and evaluation of the retrieval itself | More than about **1,000 chunks**, *or* earlier if the eval shows that FTS5 recall on paraphrased or cross-language queries is below 90 % on a labelled query set |

**Decision:** Option A. The rules never search (they use the authored index). The agent always has the case's card in context, and the tool covers the rare lookup of another card.
**Rejected alternatives:**
- B (FTS5): ranking machinery for a set the model can read in full; Polish morphology lowers recall without a stemmer.
- C (vectors): native dependencies and a model download on Windows Server with no build tools, for no measurable gain at this size.
**Consequences:**
- (+) Zero dependencies, deterministic coverage, and the simplest possible tests.
- (−) The search tool is lexical, so English symptom words may miss Polish text. This is mitigated by the tool description and by the card already being in context.
**Review trigger:** The card count passes 100, card text passes about 30k tokens, cards are edited often by non-developers, or the eval shows the agent missing a relevant card.

### D-005-2 Coverage and batch conditions are authored data, verified against the cards
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Deciding "covered" or "excluded" from Polish prose with a model would break AC-22 and the "hard rules win" principle.
**Decision:** `card-index.json` holds coverage and batch per product. A unit test checks that every entry's file exists, the `ID w bazie` matches `productId`, the product exists in `products` with the same name, and every card file has an entry.
**Rejected alternatives:**
- Asking Jev or the agent to classify coverage: non-deterministic.
- Regex parsing of the Polish text: brittle (for example "NIE jest objety" on X15 Creator).
**Consequences:**
- (+) Exact and reviewable.
- (−) A new card needs one index entry, which the test catches if it is missing.
**Review trigger:** Cards change more often than releases.

---

## 7. Diagrams

```mermaid
flowchart LR
  F[kb/*.md - 12 Polish cards] --> L[loadCards at startup]
  I[card-index.json: coverage, batch] --> L
  L --> M[(in-memory card map)]
  M --> R[domain/rules: getCard by productId]
  M --> IB[agent instructions: PRODUCT_CARD full text]
  M --> T[search_product_cards tool]
```

```mermaid
sequenceDiagram
  participant A as agent (chat)
  participant T as search_product_cards
  participant M as in-memory cards
  A->>T: {query: "Nexon X15 Creator bateria"}
  T->>M: normalise, score name match + term hits
  M-->>T: X15 Creator (no known issue), X15 (covered, batch ≥ 2025-10-01)
  T-->>A: ≤3 results with known-issue text
```

---

## 8. Testing Strategy

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Index integrity | Unit | `card-index.json` + kb files + seeded `products` | 12 entries; IDs match `ID w bazie`; names match the products table | an extra file without an entry fails |
| Coverage values | Unit | every product ID | the values from ADR-002 §3.2 | product 13 → `null` (no card) |
| Known-issue text | Unit | product 1 | verbatim section text starting "Znany problem: w partiach produkcyjnych 2025-Q4" | card with "Brak znanych wad seryjnych." → `no known issue` |
| Search | Unit | "velar watch", "bateria", "ekran migotanie", "xyz" | Velar Watch 2 first; X15 and X15 Creator; ProBook 14; empty | query in mixed case or with Polish diacritics |
| Agent uses card | Eval | covered, excluded and batch-not-met cases | justification names the product card and issue (AC-32) | — |

### Technical acceptance criteria
- **TAC-005-01** Starting the server with a missing or mismatched card file fails with `KbIndexInvalid`, and with no stack trace in the UI.
- **TAC-005-02** `searchCards` answers in under 5 ms for any query (12 cards in memory).
