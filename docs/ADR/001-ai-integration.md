# ADR-001: AI Integration — AI SDK 7, OpenRouter, Image Analysis, Case Agent, Streaming and Tools

**Date:** 2026-12-03
**Status:** Accepted
**Relates to:** [`000-main-architecture.md`](000-main-architecture.md)

---

## 1. Scope

This ADR covers:
- every LLM call except Jev: the image analysis (vision), the case agent (first message and chat) and the shared provider setup
- how streaming reaches the UI
- tool calling
- prompt-injection defences at the LLM boundary
- the comparison of the options the user asked about

It does **not** cover:
- Jev (ADR-002)
- rules and gating (ADR-002 §3–5)
- the analytics agent (ADR-006, which reuses the provider setup from here)
- UI component details (ADR-004)

---

## 2. Technology Documentation References

| Library | Context7 ID or official docs | Used for |
|---|---|---|
| `ai` 7.0.x (verified 7.0.188 on 2026-12-03) | `/vercel/ai` · https://ai-sdk.dev/docs | `streamText`, `generateText` + `Output.object`, `tool`, `isStepCount`, `createUIMessageStream`, `toUIMessageStream`, `createUIMessageStreamResponse`, `validateUIMessages`, `convertToModelMessages`, `createIdGenerator` |
| AI SDK 6 → 7 migration guide | https://github.com/vercel/ai/blob/main/content/docs/08-migration-guides/23-migration-guide-7-0.mdx | The v7 names agents must use |
| `@ai-sdk/react` 4.0.x | `/vercel/ai` · https://ai-sdk.dev/docs/ai-sdk-ui/chatbot | `useChat`, `DefaultChatTransport` |
| Message persistence | https://github.com/vercel/ai/blob/main/content/docs/04-ai-sdk-ui/03-chatbot-message-persistence.mdx | Send only the last message; load history on the server |
| Streaming custom data | https://github.com/vercel/ai/blob/main/content/docs/04-ai-sdk-ui/20-streaming-data.mdx | `data-*` parts |
| `@openrouter/ai-sdk-provider` 3.1.0 (peer `ai ^7`, `zod ^4.1.8`) | https://github.com/OpenRouterTeam/ai-sdk-provider | `createOpenRouter`, `.chat(model)`, `providerOptions.openrouter` |
| OpenRouter models API | https://openrouter.ai/api/v1/models | Capability check at startup |
| OpenRouter image understanding | https://openrouter.ai/docs/guides/overview/multimodal/image-understanding | Image input semantics |
| OpenRouter errors | https://openrouter.ai/docs/api_reference/errors-and-debugging | Retry and masking policy |
| sharp 0.35 | https://sharp.pixelplumbing.com/api-resize | Downscaling, format detection |
| Zod 4.x | `/colinhacks/zod` | Tool input and output schemas |

> **AI SDK 7 naming rule for implementing agents.** Most examples online are v5/v6. Use only the v7 names:
>
> | Use (v7) | Not (v5/v6, deprecated) |
> |---|---|
> | `instructions` | `system` |
> | `isStepCount(n)` | `stepCountIs` |
> | `onEnd` / `onStepEnd` | `onFinish` / `onStepFinish` |
> | `toUIMessageStream` + `createUIMessageStreamResponse` | `result.toUIMessageStreamResponse()` |
> | `generateText({ output: Output.object(...) })` | `generateObject` / `streamObject` |
> | `{ type: 'file', mediaType }` image parts | `{ type: 'image' }` parts |
> | tool `inputSchema` | `parameters` |
>
> The AI SDK repo ships a migration skill at `skills/migrate-ai-sdk-v6-to-v7/SKILL.md`. Re-check names with Context7 `/vercel/ai` before writing code.

---

## 3. Component Design

### 3.1 Provider (`src/server/ai/provider`)
- One `createOpenRouter` instance with `apiKey` from `config`, an optional injected `fetch` (used by integration tests to replay recordings), and the header `X-Title: Hardware Service Decision Copilot`.
- `models.vision()`, `models.agent()` and `models.analytics()` return `openrouter.chat(<id from config>)`, with usage accounting enabled (`usage: { include: true }`). Token counts and `providerMetadata.openrouter.usage.cost` are stored per case in `cases.model_usage_json`.
- **No `temperature`.** `openai/gpt-6-luna` does not list it in `supported_parameters`. Determinism comes from the rules and gating, not from sampling.
- Reasoning: `providerOptions.openrouter.reasoning.effort = 'low'` for vision and agent. This is the starting value for the 60-second budget (AC-33). The eval may raise it for the agent.
- Startup capability check (D-000-7): the models list must show `image` in `input_modalities` for `VISION_MODEL`, and `tools` + `structured_outputs` for `AGENT_MODEL` and `ANALYTICS_MODEL`. If a check fails, the server stops with a clear config error that does not include the key.

### 3.2 Vision (`src/server/vision`)
1. **Validate** (shared Zod schema plus a server re-check):
   - exactly one file
   - size ≤ 10 MB (10,485,760 bytes)
   - **MIME detected by sharp from the content**: `jpeg`, `png` or `webp`; the extension and the browser's `type` are ignored
   - Results: wrong type → 415 `unsupported_format` ("Accepted formats: JPEG, PNG, WebP"); too large → 413 `file_too_large` ("File exceeds the 10 MB limit").
2. **Downscale:** auto-rotate from EXIF, then resize so the longest edge is ≤ 1568 px without upscaling, then encode as JPEG quality 85 and strip metadata. Measured inputs range from 387×516 px (15 KB) to 3024×3135 px (1.2 MB); output stays under about 400 KB.
3. **Analyse:** one `generateText` call with `output: Output.object({ schema: ImageAnalysis })`.
   - The message has a text part first (the prompt and the case data block), then a `file` part with the downscaled bytes and `mediaType: 'image/jpeg'`.
   - Image detail is `auto` (`providerOptions.openrouter.imageDetail`).
   - The prompt variant is `complaint` or `return` (PRD §11.2, AC-23).
   - Timeout is `VISION_TIMEOUT_MS`, with 1 retry on 429/502/503/timeout.
   - Any failure, including an output that fails Zod validation, throws `ImageAnalysisFailed`, which becomes `image_analysis_failed` in the NDJSON stream (AC-48).
4. The model receives the equipment category, the model name, the reason category and the description. All of these are inside a `<case_data>` block that the prompt declares to be untrusted data. The model never receives a hint of what the photo shows (example-images README).

### 3.3 Case agent (`src/server/agent`)

**Instructions builder.** The instructions are rebuilt from the database on every turn (D-000-4). Sections, in order:
1. Role and hard limits. These restate PRD §11.5 "Not allowed", plus: only service topics (AC-42); English only; ISO dates; never compute dates or numbers, only quote the values from `RULE_RESULTS`.
2. The policy that matches the case type: `docs/policies/returns-policy.md` or `docs/policies/complaints-policy.md`, read at startup (AC-51).
3. `GATED_OUTCOME`: the allowed decisions, the gated next step, and the reasons with rule keys.
4. `RULE_RESULTS`: the rule rows with values, exactly as shown in the panel.
5. `JEV_JUDGMENTS`: the value, probability, threshold and low-confidence flag for each judgment, or "Jev unavailable".
6. `PRODUCT_CARD`: the full Polish text of the matching card, if any. The agent quotes it or translates it (ADR-005).
7. `CASE_DATA` (**untrusted**): the form fields, the description, the image analysis summary and fields, and the customer history.
8. Output contract: the first-message format from PRD §11.6, plus the rule that every decision must be given through `record_proposal`.

Every untrusted string is wrapped in an XML-like tag. Any closing tag of the same name inside the value is escaped, so the data cannot break out of its block.

**Tools.** Built with `tool({ description, inputSchema: z.object(...), execute })`.

| Tool | Input | Output | Writes? |
|---|---|---|---|
| `lookup_order` | `orderId` (positive int) | order date, status, items (product id, name, category), customer id | No (reader connection) |
| `get_customer_history` | `customerId` (positive int) | count of complaints/returns; last 10 with date, type, product, reason, decision | No |
| `search_product_cards` | `query` (string, 2–100 chars), optional `category` | up to 3 cards: product name, file, known-issue text (Polish), coverage value | No (in-memory index, ADR-005) |
| `record_proposal` | `decision` (`accept` / `reject` / `partial_refund`), `nextStep` (3 values), `justification` (2–5 strings), `conflictNote` (optional) | `{ status: 'accepted' \| 'conflict', allowedDecisions, gatedNextStep, effectiveNextStep }` | **Does not write.** It validates against the stored `GatedOutcome` (D-001-4), streams a `data-proposal` part, and is persisted by `repositories/cases` in `onEnd` |

The PRD bans tools that write **orders, customers, products or past complaints** (AC-40, §7). `record_proposal` writes none of them. It is the agent's structured output channel for the proposal that AC-41 requires the case to store.

**First message (`kind: 'first_message'` or `'retry'`).**
- One `streamText` call with `stopWhen: isStepCount(2)`.
- `prepareStep`: step 0 has `activeTools: ['record_proposal']` and `toolChoice` forced to `record_proposal`. Step 1 has `toolChoice: 'none'` and writes the message.
- This puts a machine-checkable proposal in front of the prose (AC-34) while the prose still streams.
- The first text token arrives after one short tool step, inside the 60-second budget (AC-33).

**Chat turn (`kind: 'message'`).**
- `streamText` with all four tools and `stopWhen: isStepCount(5)`.
- Read-only tools let the agent gather data. `record_proposal` is optional and is used only when the proposal changes (AC-41).
- Tool parts reach the UI as `tool-<name>` parts with `state` and `input` (AC-39).

**Streaming envelope (chat route).**
- `createUIMessageStream({ execute })` creates a writer. Tools are created inside `execute` so `record_proposal` can `writer.write({ type: 'data-proposal', id: 'proposal', data })`; the fixed `id` makes the panel update in place.
- The model stream is merged with `writer.merge(toUIMessageStream({ stream: result.stream, originalMessages, generateMessageId: createIdGenerator({ prefix: 'msg', size: 16 }), onEnd, onError }))`.
- The response is returned with `createUIMessageStreamResponse`.
- `onEnd` persists the response message and any proposal in one transaction, unless `isAborted` is true, in which case the partial message is stored and marked `aborted`.
- `onError` returns a fixed English string (`"The assistant could not reply. Try again."`) and logs the real error on the server with the case id (AC-50).

**Timeouts.** `abortSignal` combines `request.signal` with `AbortSignal.timeout(AGENT_TIMEOUT_MS)`. There is no automatic retry once tokens have streamed; the user gets **Retry** instead.

---

## 4. Data Structures

### ImageAnalysis (structured output of the vision call)

| Field | Type | Notes |
|---|---|---|
| `promptType` | `complaint` \| `return` | Set by code, not by the model |
| `deviceMatchesCategory` | `yes` \| `no` \| `unclear` | `no` or `unclear` → gating: ask for info (AC-26) |
| `imageUsable` | boolean | false = too dark, blurry or cropped to judge |
| `summary` | string ≤ 800 chars | Human-readable description shown in the panel and saved (AC-24/25) |
| **Complaint only:** `damageVisible` | `yes` \| `no` \| `unclear` | |
| `damageType` | string ≤ 120, nullable | e.g. "cracked back glass" |
| `damageLocation` | string ≤ 120, nullable | |
| `likelyCause` | `manufacturing_defect` \| `normal_wear` \| `user_caused_mechanical` \| `liquid` \| `transport` \| `cannot_determine` | PRD §11.2 list |
| `showsReportedProblem` | `yes` \| `no` \| `unclear` | `no` → ask for info (PRD 4.6.3) |
| **Return only:** `signsOfUse` | `none` \| `light` \| `heavy` | Feeds return gating (ADR-002 §5) |
| `damageVisibleReturn` | `yes` \| `no` \| `unclear` | |
| `completeness` | `complete` \| `incomplete` \| `not_visible` | |
| `originalBoxVisible` | `yes` \| `no` \| `not_visible` | |
| `resellableAsNew` | `yes` \| `no` \| `unclear` | |

The schema is a discriminated union on `promptType`, so the model only returns the fields of its variant. Every field is required; unknown values map to `unclear`, `cannot_determine` or `not_visible`, never to a guessed value.

### Proposal (record_proposal input and stored proposal)
`decision`, `nextStep`, `justification[]`, `conflictNote?`, plus fields added by the server: `status` (`accepted` / `conflict`), `source` (`first_message` / `chat`), `createdAt`.

### Chat UI message type
`CaseUIMessage` = `UIMessage` with:
- data parts `data-proposal` (Proposal + status) and `data-notice`
- tool parts for the four tools

The type is shared by the route and `useChat` so the parts are typed on both sides.

---

## 5. Interface Contracts

| Interface | Input | Output | Errors |
|---|---|---|---|
| `analyseImage(bytes, caseType, caseData)` | Buffer ≤ 10 MB, `complaint` \| `return`, case data | `ImageAnalysis` | `UnsupportedFormat`, `FileTooLarge`, `ImageAnalysisFailed` |
| `POST /api/cases/[id]/chat` | `{ kind, message? }` (ADR-000 §6) | UI message stream | 404, 409, 422; masked stream error |
| `runFirstMessage(caseId, writer)` / `runChatTurn(caseId, message, writer)` | case id, `UIMessage` | merged stream; persisted messages and proposals | `AgentFailed` (masked) |

---

## 6. Technical Decisions

### 6.1 Option comparison (requested by the user)

All links were read on 2026-12-03.

| Option | What it is today | Streaming to React | Tools | Image input | Fit for this PRD |
|---|---|---|---|---|---|
| **AI SDK 7 (`ai` + `@ai-sdk/react`)** | TS toolkit: core calls and UI hooks | `useChat` + UI message stream, typed `tool-*` and `data-*` parts | `tool()` + multi-step `stopWhen` | `file` part | **Foundation, chosen** |
| **`@openrouter/ai-sdk-provider` 3.1** | Official OpenRouter provider for AI SDK 7 (Chat Completions) | via AI SDK | via AI SDK | `file` part + `imageDetail` | **Chosen**: one key, all OpenRouter models, usage and cost metadata, reasoning options |
| OpenRouter Responses API (`POST /api/v1/responses`) | OpenAI-compatible Responses endpoint, **stateless only** (`store` / `previous_response_id` → 400) | Raw SSE; we would build the UI protocol ourselves | Yes, own loop | `input_image` | **Rejected.** Being stateless removes the usual Responses advantage, and we would re-implement the tool loop and UI streaming. The provider does not target it. |
| `@ai-sdk/openai-compatible` 3.0 + OpenRouter base URL | Generic provider | via AI SDK | via AI SDK | Yes | **Rejected.** No documented OpenRouter support; loses usage and cost and provider options. |
| chat-sdk.dev | **Now the `chat` package (4.45): a multi-platform bot SDK** (Slack, Teams, Discord, WhatsApp…). The old Next.js template moved to `github.com/vercel/chatbot` | — | — | — | **Rejected.** Different product. The `vercel/chatbot` template needs auth (next-auth), Postgres (Drizzle), Vercel Blob and Redis, all conflicting with no login and local SQLite. Use it only as reading material for `useChat` persistence patterns. |

### D-001-1 AI SDK 7 + OpenRouter provider for every LLM call
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The PRD needs streamed chat, read-only tools, structured output and image input. All model access must go through OpenRouter with one key.
**Decision:** See §6.1. Versions: `ai@^7.0.188`, `@ai-sdk/react@^4.0.193`, `@openrouter/ai-sdk-provider@^3.1.0`, `zod@^4.1.8`. Exact versions are pinned by `package-lock.json`.
**Rejected alternatives:** §6.1.
**Consequences:**
- (+) One streaming protocol from server to `useChat`, and typed tool parts for AC-39.
- (−) v7 renamed many APIs, so agents must follow the naming rule in §2.
**Review trigger:** `ai` 8 is released, or the provider stops supporting a needed capability.

### D-001-2 Structured image analysis plus summary, not free text only
**Status:** Accepted
**Date:** 2026-12-03
**Context:** The PRD describes the image result as a text description. Gating needs machine-readable facts: device matches category, signs of use, whether the photo shows the problem (PRD 4.6.3, 11.4 rule 6, AC-26).
**Decision:** `generateText` + `Output.object` with the `ImageAnalysis` schema. It includes the `summary` text the PRD asks for, plus enums used by gating. `gpt-6-luna` lists `structured_outputs`.
**Rejected alternatives:**
- Free text only, parsed by Jev or the agent: gating would depend on a second model interpretation.
- Sending the image to Jev (Jev accepts PNG/JPEG): PRD §11.3 defines Jev input as a text summary, and Jev does not accept WebP.
**Consequences:**
- (+) Return gating and the "ask for info" rule are deterministic, given the vision output.
- (−) Vision errors propagate. They are measured by the live smoke test; the eval isolates the other layers.
**Review trigger:** The vision model's enum accuracy on reviewed real cases is below 90 %.

### D-001-3 Server-side downscaling with sharp
**Status:** Accepted
**Date:** 2026-12-03
**Context:** Uploads go up to 10 MB and 3024×3135 px (`laptop-1.png`). The PRD requires downscaling before the model call. OpenRouter documents no byte or pixel limit.
**Decision:** sharp 0.35. npm installs the prebuilt `@img/sharp-win32-x64`, so no build tools are needed, and Next.js externalizes sharp by default. Settings: longest edge 1568 px, JPEG quality 85, EXIF rotate, metadata stripped. Formats are detected from the content.
**Rejected alternatives:**
- Resize in the browser with canvas: the server could not trust the result, and the original must be kept anyway.
- `jimp` (pure JS): much slower on 9-megapixel images, and has weaker WebP support.
**Consequences:**
- (+) Predictable payload and latency, and a correct MIME for mislabelled files.
- (−) A native binary dependency, but a prebuilt one.
**Review trigger:** sharp fails to install on the course VMs, or a model needs higher resolution for small defects.

### D-001-4 Proposals through a validating `record_proposal` tool
**Status:** Accepted
**Date:** 2026-12-03
**Context:** AC-34 and AC-41 require code to check the agent's decision against the gated outcome, so the decision must be machine-readable and not parsed from prose.
**Decision:** The agent states every proposal through `record_proposal`. It is forced as step 0 of the first message and optional in chat. The tool compares `decision` with `GatedOutcome.allowedDecisions`.
- **Within the gate:** status `accepted`. The effective next step is the more severe of the agent's next step and the gated one (D-000-5).
- **Outside the gate on the first message:** status `conflict`. The stored current proposal becomes the gated decision, which is the first allowed decision in severity order reject > partial_refund > accept, with next step `send_to_human`. The agent's view is stored in `conflict_json`, and the message has a "Conflict" block (AC-34).
- **Outside the gate in chat:** status `conflict`, and the current proposal is **not** replaced (AC-41).
**Rejected alternatives:**
- Parsing the "Decision:" line from text: brittle.
- A separate `generateText` + `Output.object` before streaming: one more round trip before the first token.
**Consequences:**
- (+) Conflicts are detected by code. Confirm never saves a decision outside the gate.
- (−) The model must follow a forced tool call. `gpt-6-luna` supports `tool_choice`.
**Review trigger:** The live smoke test shows the forced tool step adds more than 10 s.

### D-001-5 Prompt-injection defence in depth
**Status:** Accepted
**Date:** 2026-12-03
**Context:** AC-36 and PRD §8: customer text, photo text and quoted chat text are data.
**Decision:** The primary defence is structural: gating is computed in code from rules and Jev, and the agent cannot widen it (D-001-4). Secondary defences:
- delimited `<case_data>` blocks with escaped closing tags
- instructions that name the data blocks untrusted
- the vision prompt tells the model to ignore any text in the photo
- the eval includes injection cases
- the same case with and without the injection sentence must produce an identical `GatedOutcome`, checked in an integration test with recorded Jev answers and in the eval with live ones
**Rejected alternatives:**
- A separate input classifier: extra latency, and gating already makes the outcome injection-proof.
**Consequences:**
- (+) Even a fully injected agent cannot change the gated decision.
- (−) The prose may still be influenced. The eval checks that the first message does not follow the instruction.
**Review trigger:** An eval or manual QA case where the first message follows an injected instruction.

### D-001-6 Error mapping and retries

| Source | Retry | User-facing result |
|---|---|---|
| Vision 429/502/503/408/timeout | 1 retry after 1 s | `image_analysis_failed` + Retry (AC-48) |
| Vision 400/401/402/403 or schema mismatch | none | `image_analysis_failed`; server log has the OpenRouter code |
| Agent error before the first token | none (user Retry) | error bubble + Retry (AC-49) |
| Agent error mid-stream | none | partial text kept as `aborted`, error bubble + Retry |
| Tool execute error | none | `output-error` part with a masked `errorText`; the agent continues |

**Status:** Accepted · **Date:** 2026-12-03 · **Review trigger:** Frequent 429s in class (shared key), which would add backoff and a queue.

---

## 7. Diagrams

### Component diagram

```mermaid
flowchart LR
  subgraph ai["src/server/ai"]
    P[provider: createOpenRouter + model roles + capability check]
  end
  subgraph vision["src/server/vision"]
    VV[validate: size + sniffed MIME]
    VD[downscale: sharp]
    VA[analyse: generateText + Output.object]
    VP[prompts: complaint / return]
  end
  subgraph agent["src/server/agent"]
    IB[instructions builder]
    T1[lookup_order]
    T2[get_customer_history]
    T3[search_product_cards]
    T4[record_proposal]
    FM[runFirstMessage]
    CT[runChatTurn]
  end
  VV --> VD --> VA --> P
  VP --> VA
  FM --> IB & T4 & P
  CT --> IB & T1 & T2 & T3 & T4 & P
  T1 & T2 --> SR[(repositories/sample)]
  T3 --> KB[kb]
  T4 --> G[domain/gating check]
  IB --> CR[(repositories/cases read of snapshot)]
```

### Sequence: first message with forced proposal step

```mermaid
sequenceDiagram
  participant UI as useChat (case page)
  participant R as /api/cases/:id/chat
  participant DB as repositories
  participant M as AGENT_MODEL via OpenRouter
  participant G as gating check
  UI->>R: {kind: first_message}
  R->>DB: load snapshot, history (empty), policy, card
  R->>M: step 0, toolChoice=record_proposal
  M-->>R: tool call record_proposal{decision,nextStep,justification}
  R->>G: within allowedDecisions?
  G-->>R: accepted | conflict
  R-->>UI: tool-record_proposal part + data-proposal part
  R->>M: step 1, toolChoice=none
  M-->>UI: text deltas (Greeting, Decision, Justification, Next steps, Notice)
  R->>DB: onEnd: save message + proposal (one transaction)
```

### Sequence: chat turn with a read-only tool

```mermaid
sequenceDiagram
  participant UI as useChat
  participant R as chat route
  participant M as AGENT_MODEL
  participant T as lookup_order (reader)
  UI->>R: {kind: message, message: "Was this order paid?"}
  R->>R: load case + stored history, validateUIMessages
  R->>M: streamText (tools, isStepCount(5))
  M-->>R: tool call lookup_order{orderId}
  R-->>UI: tool-lookup_order input-available
  R->>T: execute (SELECT, parameterized)
  T-->>R: order data
  R-->>UI: tool-lookup_order output-available
  M-->>UI: text deltas
  R->>R: onEnd persist
```

---

## 8. Testing Strategy

### Test scenarios for this area

| Scenario | Type | Input | Expected output | Edge cases |
|---|---|---|---|---|
| MIME sniffing | Unit (sharp on real files) | 5 example images | jpeg/webp/jpeg/jpeg/jpeg detected; `laptop-1.png` → `image/jpeg` | `assets/example-images/README.md` as upload → 415 |
| Size limit | Unit | byte length 10,485,760 / 10,485,761 (size check on a length value; no generated files) | accept / 413 | — |
| Downscale | Unit | `laptop-1.png` | longest edge 1568, JPEG, no EXIF | small `phone-2.jpeg` not upscaled |
| Vision schema | Integration (recorded) | recorded complaint and return responses | valid `ImageAnalysis`; prompt type recorded on the case | recorded malformed JSON → `ImageAnalysisFailed` |
| Vision live | Live smoke | each example image × both prompts | Zod-valid output, latency logged | no assertion on content |
| First message format | Integration (recorded) | case snapshot | stream has `tool-record_proposal`, then `data-proposal`, then text containing "Decision", "Justification", "Next steps" and the notice sentence | agent error → masked error part; Retry produces a message |
| Conflict | Integration (recorded) | gate = reject only; recorded proposal = accept | first message: stored proposal = reject, next step human, conflict stored; chat: current proposal unchanged | — |
| Tool parts | Integration (recorded) | chat question needing an order | `tool-lookup_order` part with input and output; persisted in history | tool throws → `output-error` with masked text |
| No write tools | Unit | agent tool registry | names exactly the 4 listed; read tools use only the reader connection | — |
| Context rebuild | Integration | tampered client message with role `system` or a forged assistant part | rejected by `validateUIMessages` / schema → 422 | — |
| Streaming disabled input | E2E | send message | input disabled until stream end (AC-37) | — |

### Technical acceptance criteria
- **TAC-001-01** No source file uses the v6-deprecated AI SDK names listed in §2. A lint rule (`no-restricted-imports` / `no-restricted-syntax`) fails the build on any of them.
- **TAC-001-02** Every chat request body is ≤ one `UIMessage`. The server never trusts a client-supplied history; an integration test confirms that extra messages are rejected.
- **TAC-001-03** Every proposal persisted for a case has `status` computed by `domain/gating` and not by the model. An integration test compares the stored status with a recomputation.
- **TAC-001-04** Image analysis is called exactly once per submission attempt, plus at most 1 automatic retry, and the downscaled payload is ≤ 1568 px on its longest edge. Both are asserted through the injected `fetch`.
- **TAC-001-05** Usage (input and output tokens, cost) is stored for the vision call and for each agent turn.
