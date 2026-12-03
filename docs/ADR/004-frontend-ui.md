# ADR-004: Frontend: Project Initialization, UI Components, Pages and Streaming UI

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** [`000-main-architecture.md`](000-main-architecture.md)

---

## 1. Scope

This ADR covers:
- how the agent initializes the empty `app/` project
- the UI component choice for streaming chat
- pages and components
- how each step of the decision flow maps to endpoints and components
- client state
- the styling sources

It does not cover the server-side AI calls (ADR-001) or the database (ADR-003).

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| Next.js 16.5 (`create-next-app` 16.5.0) | `/vercel/next.js` · https://nextjs.org/docs/app/api-reference/cli/create-next-app | Init, App Router, route handlers |
| `@ai-sdk/react` 4.x (`useChat`, `DefaultChatTransport`) | `/vercel/ai` · https://ai-sdk.dev/docs/ai-sdk-ui/chatbot | Streaming chat state |
| shadcn/ui CLI 4.24 | https://ui.shadcn.com/docs/installation/next | UI primitives |
| AI Elements patterns (now in the shadcn registry) | https://ui.shadcn.com/docs/ai-elements | Chat, Message, Prompt Input, Tool and Code Block patterns |
| assistant-ui | https://www.assistant-ui.com/docs/runtimes/ai-sdk/use-chat | Compared, not used |
| Tailwind CSS 4.3 | https://tailwindcss.com/docs/theme | `@theme` tokens |
| React Hook Form + `@hookform/resolvers` (zod) | https://react-hook-form.com/docs · https://ui.shadcn.com/docs/forms | Form state and validation |
| Design system | `docs/design-guidelines.md`, `assets/design-tokens.json`, `assets/homepage.png` | Brand |

---

## 3. Component Design

### 3.1 Pages (App Router, `app/src/app/`)

| Route | Kind | Content |
|---|---|---|
| `layout.tsx` | Server | Header: logo (`assets/logo.svg`, copied to `public/`), product name, nav (**New case**, and in Phase 2 **Analytics** and **Override statistics**), and "Business date: YYYY-MM-DD" read from `config` on the server (AC-57). Favicon from `assets/favicon.png`. |
| `/` | Server page + client `NewCaseForm` | PRD §9.1 |
| `/cases/[id]` | Server page that loads the case view model through the repository (no internal HTTP), then client `CaseWorkspace` | PRD §9.2 |
| `/analytics` | Client `AnalyticsChat` | PRD §9.3 (Phase 2) |
| `/overrides` | Server page + client sortable tables | PRD §9.4 (Phase 2) |

### 3.2 Components

**New case form (`components/case-form/`)**

| Component | Responsibility |
|---|---|
| `NewCaseForm` | React Hook Form with the **shared** Zod schema from `src/lib/schemas/case-form.ts`. The server re-validates with the same schema. Fields follow the PRD §9.1 order. On submit, the first invalid field gets focus. |
| `CaseTypeRadio` | Complaint / Return, nothing selected by default (AC-01). |
| `OrderNumberField` + `OrderSummaryCard` | On blur: `GET /api/orders/:id` with a spinner. Shows status, date, products, a status warning (AC-13) and an expandable customer history with up to 5 entries (AC-15). |
| `ProductPicker` | A radio list for orders with 2–3 products. Nothing is filled in until a product is picked (AC-11). |
| `MismatchHint` | "Order says: X" plus a **Use order value** link, shown under each field that differs (AC-14). |
| `DescriptionField` | Label "(required)" or "(optional)" depending on the case type, `maxLength` 2,000, and a counter (AC-04/05). |
| `PhotoDropzone` | One file. Shows a thumbnail through an object URL, the file name and size, and **Remove**. A new selection replaces the old one. The client pre-checks the type and the 10 MB limit; the server check is authoritative (AC-07..09). |
| `PipelineProgress` | Reads the NDJSON stream from `POST /api/cases` with `fetch` and a `ReadableStream` reader, and marks each step as running, done or failed. On `image_analysis_failed` it shows "Image analysis failed. Try again." and **Retry** above the form. All form state and the `File` object stay in memory (AC-48). On `case_created` it calls `router.push('/cases/' + id)`. |

**Case workspace (`components/case/`)**

| Component | Responsibility |
|---|---|
| `CaseHeader` | Type, product, order number or "No order", status, and the next-step badge (Ready to confirm / Needs human review / Needs more information). |
| `CaseChat` | `useChat<CaseUIMessage>({ id: caseId, messages: initialMessages, transport })`. Renders message parts with AI Elements patterns. |
| `DecisionPanel` | Current proposal, rule rows (`RuleList`), Jev rows (`JevJudgmentList`, with "Low confidence" and "Jev unavailable"), `PhotoPanel` (thumbnail from `/api/cases/:id/image`, a dialog to enlarge it, a collapsible description) and `CaseActions`. |
| `CaseActions` | **Confirm** (primary) and **Override** (inline: radio of the other decisions, reason with a ≥ 10 character counter, **Save decision** / **Cancel**). Both call `POST /api/cases/:id/decision`, then `router.refresh()`. When the case is closed, shows the closed banner and **New case** (AC-45). |

**`CaseChat` transport and state**
- `DefaultChatTransport({ api: '/api/cases/' + id + '/chat', prepareSendMessagesRequest })` maps each call to a request body:
  - a user message → `{ kind: 'message', message: last }`
  - the automatic first-message trigger and the error **Retry** → `{ kind: 'first_message' | 'retry' }`, with no message
- **First message:** on mount, if the case is not closed and there is no assistant message, the client triggers the first-message request once. A ref guards against React Strict Mode running the effect twice, and the server also returns 409 `first_message_exists`.
- **Verify in the first spike:** the exact v7 call that starts a request without a new user message. The candidates are `sendMessage()` with no message and per-call `body`, or `regenerate()`. Check against Context7 `/vercel/ai` before coding.
- **Panel updates:** `onData` receives `data-proposal` parts and updates the "Current proposal" in `DecisionPanel` in place (AC-41). A conflict shows a highlighted block in the bubble and does not replace the proposal.
- **Input state:** the input is disabled while `status` is `submitted` or `streaming`, with a typing indicator. It is enabled again on `ready` or `error` (AC-37).
- **Errors:** `error` shows an error bubble with **Retry** (AC-49).
- **Tool parts:** each `tool-<name>` part renders as a collapsed line, for example "Looked up order 1234" built from `part.input`, which expands to show `part.output` (AC-39, PRD §9.2).

**Analytics (Phase 2, `components/analytics/`)**
- `AnalyticsChat`: `useChat` with a client-generated `sessionId` (UUID). The full history is sent (stateless analytics; ADR-006 explains why that is acceptable there).
- Example question chips are shown while the chat is empty.
- `QueryResultTable` renders `data-query-result` parts: a scrollable table with a "truncated" note and a **Show SQL** toggle.

**Override statistics (Phase 2):** `OverrideStats` shows the overall figure and four sortable tables, or "No closed cases yet" (AC-67/68).

### 3.3 Flow → endpoint → component mapping (formularz → analiza zdjęcia → reguły → Jev → decyzja LLM → czat)

| Flow step | Client component | Endpoint | Server module | Streamed? |
|---|---|---|---|---|
| Form + order lookup | `NewCaseForm`, `OrderNumberField`, `ProductPicker`, `MismatchHint` | `GET /api/config`, `GET /api/orders/:id` | `repositories/sample` | no |
| Submit, validate, store the original image | `PipelineProgress` | `POST /api/cases` (multipart) | `pipeline` → `vision.validate` | NDJSON step events |
| Photo analysis (analiza zdjęcia) | `PipelineProgress` "Analysing photo" | same request | `vision.analyseImage` (VISION_MODEL) | NDJSON step events |
| Rules (reguły) | "Applying rules" | same request | `domain/rules` | NDJSON step events |
| Jev | "Jev judgments" | same request | `jev.callJev` → `domain/gating` | NDJSON step events |
| Case saved | redirect to `/cases/:id` | same request (`case_created`) | `repositories/cases.create` | — |
| LLM decision (decyzja LLM) = first message | `CaseChat` (auto trigger), `DecisionPanel` | `POST /api/cases/:id/chat` `kind=first_message` | `agent.runFirstMessage` (AGENT_MODEL, `record_proposal`) | UI message stream (`tool-*`, `data-proposal`, text) |
| Chat (czat) | `CaseChat` | `POST /api/cases/:id/chat` `kind=message` | `agent.runChatTurn` with read-only tools | UI message stream |
| Confirm / Override | `CaseActions` | `POST /api/cases/:id/decision` | `repositories/cases.close` | no |

### 3.4 Styling
- Tailwind v4 `@theme` in `src/app/globals.css` maps the tokens from `assets/design-tokens.json`:
  - brand primary `#800000`
  - hover `#A00000`
  - success, warning and link colours
  - fonts, radii, spacing and shadows, as described in `docs/design-guidelines.md`
- shadcn CSS variables (`--primary` and the others) are set from the same tokens, so the primitives match the brand.
- The logo red and grey are used for the logo only (design guidelines).
- Desktop layout only (PRD §7). The case screen uses two columns: the chat at about 2/3 width and the panel at about 1/3, with the panel sticky.
- Manual QA compares screenshots with `assets/homepage.png`, following AGENTS.md.

---

## 4. Data Structures (client)

- **`CaseFormValues`:** inferred from the shared Zod schema. Fields: `caseType`, `orderId?`, `selectedProductId?`, `equipmentCategory`, `model`, `purchaseDate`, `reasonCategory`, `description`, `useOrderValue` flags. The image is held separately as a `File`.
- **`PipelineEvent`:** one of:
  - `{ type: 'step', step, status }`
  - `{ type: 'case_created', caseId }`
  - `{ type: 'error', code, message, retryable }`
- **`CaseViewModel`:** the `GET /api/cases/:id` shape from ADR-000 §6, serialized from the server page to client components.
- **`CaseUIMessage`:** shared with the server (ADR-001 §4).

---

## 5. Interface Contracts

The client consumes the endpoints listed in ADR-000 §6. Client components never import `src/server/**`. ESLint `no-restricted-imports` enforces this, and server modules import `server-only`.

---

## 6. Project initialization (for the implementing agent)

Run from the repository root in PowerShell 7. Each step is a separate command, and its result is verified before the next step.

1. **Make `app/` empty.** `app/` currently holds only `README.md`. Move it to `app.README.course.md` at the repo root, so `create-next-app` does not refuse a non-empty folder. After step 2, merge its checklist into the generated `app/README.md` and delete the moved file.
2. **Scaffold:** `npx create-next-app@16.5.0 app --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm --disable-git --no-agent-feedback --yes`
   - `--disable-git`: the repository already exists.
   - There is no `--turbopack` flag in 16.5, because Turbopack is the default bundler.
   - Do **not** pass `--cache-components`: SQLite routes must stay dynamic (Next.js issue #86379).
   - Keep the AGENTS.md that `--agents-md` generates by default as the **nested `app/AGENTS.md`**, and extend it with stack rules:
     - the AI SDK v7 naming rule (ADR-001 §2)
     - the `server-only` import rule and the rule that only the repository writes
     - `npm` scripts: `dev`, `build`, `typecheck`, `lint`, `test`, `test:e2e`, `test:live`, `eval`, `db:seed`, `db:migrate`
     - English UI text
3. **TypeScript:** in `tsconfig.json`, confirm `"strict": true` and add `"noUncheckedIndexedAccess": true` and `"noImplicitOverride": true`.
4. **Runtime dependencies:** `npm install ai@^7 @ai-sdk/react@^4 @openrouter/ai-sdk-provider@^3.1 zod@^4 sharp@^0.35 server-only react-hook-form @hookform/resolvers`
5. **Development dependencies:** `npm install -D vitest @vitest/coverage-v8 @vitejs/plugin-react jsdom @testing-library/react @testing-library/user-event @playwright/test eslint-plugin-import`, then `npx playwright install chromium`.
6. **shadcn/ui:** `npx shadcn@latest init`, choosing the default style, Tailwind v4 and CSS variables. Then `npx shadcn@latest add button card input textarea label radio-group select badge collapsible dialog separator scroll-area table sonner`.
7. **AI Elements:** add the patterns from https://ui.shadcn.com/docs/ai-elements. Their pages give the exact `npx shadcn@latest add …` names; for example, the Tool pattern is added with `npx shadcn@latest add trace code-block`.
   - Add Chat, Message, Prompt Input, Tool and Code Block.
   - **Do not** use the `npx ai-elements@latest` CLI. It prints that it moves to shadcn and is deprecated at the end of November 2026.
8. **Spike before features:**
   - A route handler that imports `node:sqlite` and returns `SELECT sqlite_version()`, checked under `npm run dev` and `npm run build` + `npm run start`.
   - A 10 MB multipart upload to a route handler, to confirm that no body-size limit applies. If one does, set the documented option and record it in this ADR.
9. Add `app/.env.example` (ADR-000 §7), the `app/data/` gitignore entry, and the `db:*`, `eval` and `test:*` scripts.

---

## 7. Technical Decisions

### D-004-1 AI Elements patterns (shadcn registry) on top of `useChat`
**Status:** Accepted
**Date:** 2026-12-03
**Context:** We need ready-made streaming chat components that render AI SDK 7 `UIMessage` parts, including `tool-*` parts with states, and that fit the JSystems brand.

| | AI Elements (shadcn patterns) | assistant-ui | Hand-written |
|---|---|---|---|
| Integration | Renders `useChat` `messages[].parts` directly | Own runtime: `useChatRuntime` / `useAISDKRuntime`. The v7 adapter is `@assistant-ui/ai-sdk` 0.0.20 | — |
| Tool UI | Tool pattern (Trace + Code Block) keyed on `part.state` | Tool UI registry | own |
| Ownership | Copied into `src/components`, so fully editable for the brand | npm dependency, `@assistant-ui/react` 0.15 (pre-1.0) | full |
| Fit for a custom case panel and `data-proposal` | Direct: the same `useChat` instance gives `onData` | Through runtime abstractions | direct |

**Decision:** Use AI Elements patterns from the shadcn registry, with `useChat` used directly.
**Rejected alternatives:**
- assistant-ui: a heavier runtime layer with thread and branching features the PRD does not need. The v7 adapter package is very new (0.0.x).
- Chat SDK / `vercel/chatbot`: ADR-001 §6.1.
- Fully hand-written: re-implements markdown streaming, auto-scroll and tool lines.
**Consequences:**
- (+) Brand control and no runtime lock-in.
- (−) The patterns moved into shadcn in November 2026, so the docs are young and pattern names must be checked on the shadcn pages.
**Review trigger:** The shadcn AI Elements patterns break with `@ai-sdk/react` 4, or several chat threads per case are required.

### D-004-2 NDJSON progress for the submission pipeline
**Status:** Accepted
**Date:** 2026-12-03
**Context:** PRD §9.1 requires a live step list (Checking order → Analysing photo → Applying rules → Jev judgments → Preparing proposal), and the whole form must be kept on failure.
**Decision:** `POST /api/cases` streams NDJSON events, and the client reads them with a `ReadableStream` reader. "Preparing proposal" is shown as running from `case_created` until the first chat text arrives on the case page.
**Rejected alternatives:**
- An AI SDK UI message stream for the pipeline: it is not a chat, and it would need a second `useChat` instance for a form.
- Polling a job table: needs background jobs, which a single-process PoC does not have.
- Server Actions: a 10 MB file plus streamed progress is awkward with them, and route handlers are easier to test.
**Consequences:**
- (+) Real progress, and one request per attempt.
- (−) A small custom stream parser, which is unit-tested.
**Review trigger:** The pipeline must continue after the browser disconnects.

### D-004-3 Shared Zod schemas between form and API
**Status:** Accepted
**Date:** 2026-12-03
**Context:** AC-01..08 validation messages must match on the client and the server.
**Decision:** `src/lib/schemas/case-form.ts` holds one schema and the exact PRD message strings. It is used by React Hook Form (`zodResolver`) and by `POST /api/cases`. The business date is injected as a parameter, never read from the browser clock.
**Rejected alternatives:**
- Separate client and server validation: the messages would drift apart.
**Consequences:**
- (+) One source of truth for validation.
- (−) The schema must avoid server-only imports.
**Review trigger:** The form gains server-only validation, such as order lookup at submit time; that check stays on the server.

---

## 8. Diagrams

### Component diagram

```mermaid
flowchart TD
  L[layout: Header + business date] --> P1[/ page/]
  L --> P2[/cases/:id page/]
  L --> P3[/analytics/]
  L --> P4[/overrides/]
  P1 --> F[NewCaseForm]
  F --> CT[CaseTypeRadio] & ON[OrderNumberField + OrderSummaryCard] & PP[ProductPicker] & MH[MismatchHint] & DF[DescriptionField] & PD[PhotoDropzone] & PG[PipelineProgress]
  P2 --> CW[CaseWorkspace]
  CW --> CH[CaseHeader]
  CW --> CC[CaseChat: useChat + AI Elements Chat/Message/Tool/PromptInput]
  CW --> DP[DecisionPanel]
  DP --> RL[RuleList] & JL[JevJudgmentList] & PH[PhotoPanel] & CA[CaseActions]
  CC -- onData data-proposal --> DP
  P3 --> AC[AnalyticsChat + QueryResultTable]
  P4 --> OS[OverrideStats]
```

### Sequence: client view of the whole decision flow

```mermaid
sequenceDiagram
  actor U as Support agent
  participant F as NewCaseForm
  participant PG as PipelineProgress
  participant API as /api/cases
  participant CW as CaseWorkspace
  participant CH as CaseChat (useChat)
  participant DP as DecisionPanel
  U->>F: fill + Submit
  F->>F: zod validate (focus first error)
  F->>PG: start(form, file)
  PG->>API: fetch multipart
  loop NDJSON lines
    API-->>PG: step events
    PG-->>U: step list updates
  end
  API-->>PG: case_created
  PG->>CW: router.push /cases/:id
  CW->>DP: render rules + Jev + photo (server data)
  CH->>CH: no assistant message, trigger first_message once
  CH-->>DP: onData data-proposal
  CH-->>U: streamed first message
  U->>CH: follow-up (input disabled while streaming)
  U->>DP: Confirm
  DP->>DP: POST decision, router.refresh, closed state
```

---

## 9. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| Form schema messages | Unit | empty type; whitespace description (complaint); date after the business date; no image | exact PRD messages (AC-01/04/06/07) | return with an empty description is valid |
| Description limit | Component (Testing Library) | type 2,001 chars | value stays 2,000; counter "2000 / 2000" | paste of 3,000 chars |
| Product picker | Component | order with 3 items | no fields filled until one is picked | single-item order fills immediately |
| Mismatch | Component | form date ≠ order date | hint "Order says: 2026-05-02"; click fills the field | — |
| NDJSON parser | Unit | chunked lines split mid-JSON | events in order | trailing line without a newline |
| Pipeline failure | Component (mock fetch) | `error image_analysis_failed` | message + Retry; values and file kept | — |
| Chat input disabled | Component (mocked transport) | streaming status | input disabled, then enabled after `ready` or `error` | — |
| Tool line | Component | `tool-lookup_order` part with `output-available` | "Looked up order 1234", expandable | `output-error` shows the masked text |
| Closed state | E2E | Confirm | read-only, banner "Final decision: … — confirmed (AI) — date time", New case | — |
| Brand | Manual QA | screenshots of form, case, closed case | colours and typography match the tokens and `homepage.png` | — |

### Technical acceptance criteria
- **TAC-004-01** No file under `src/components` or `src/app/**/page.tsx` imports from `src/server/**` except through server components in `page.tsx`. Client components (`'use client'`) import nothing from `src/server/**`, enforced by lint.
- **TAC-004-02** All UI strings are English (AC-56). A test scans the rendered pages of the E2E run for common Polish diacritics in UI chrome, excluding quoted card text.
- **TAC-004-03** Every page in the E2E run has zero console errors (Playwright `page.on('console')`).
- **TAC-004-04** `npm run build` produces no "Dynamic server usage" warnings for `/cases/[id]` and the API routes. All of them are `force-dynamic`.
