---
layout: post
title: "The Stateless Turn: Moving Agent State Out of the Connection"
subtitle: "MCP's 2026-07-28 revision deleted the session, two December papers moved state into the runtime, and LangSmith, ADK Kotlin 2.0, Omega and the OpenAI Agents SDK shipped durability instead of connection affinity."
date: 2026-12-15 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [mcp, agent-runtime, durable-execution, stateless, ai-engineering]
---

For two years, the cheapest way to build an agent was to keep everything in one place: one process, one open connection, one growing transcript. The model loop, the tool client, the retry counter and the conversation history all lived in the same address space, so "state" was whatever the process had not yet forgotten.

Three unrelated things happened in the first half of December 2026, and they all point away from that design.

On December 3, a paper from NTU, Nanjing, UT Dallas, SUFE and Tsinghua argued that a harness should stop treating state as text the model re-reads, and keep it as runtime state instead. On December 9, LangChain launched LangSmith Managed Agents around durable threads, crash recovery and mid-run steering; the same day Google shipped ADK for Kotlin 2.0 with per-node retries and pausable nodes. On December 14, Future AGI released Omega, an Apache-2.0 runtime whose selling point is crash-resumable workers under one shared budget. And underneath all of them sits MCP revision 2026-07-28 — the largest revision of the protocol since launch — which removed protocol sessions entirely.

None of these teams coordinated. They converged because the connection was never a good place to keep state.

---

## 1. What MCP's 2026-07-28 revision actually deleted

The current MCP specification as of December 2026 is 2026-07-28. Its overview now describes the base protocol as "stateless, self-contained requests" with "per-request capability negotiation"; the previous revision, 2025-11-25, said "stateful connections." That sentence is the whole change in miniature.

| Change in 2026-07-28 | What it replaces | SEP |
| --- | --- | --- |
| No protocol sessions; list results don't vary per connection; cross-call state uses server-minted handles passed as tool arguments | `Mcp-Session-Id` on Streamable HTTP | 2567 |
| Protocol version and client capabilities travel in every request's `_meta`; mismatches return `UnsupportedProtocolVersionError` (`-32022`) | `initialize` / `notifications/initialized` | 2575 |
| `server/discover`, which every server MUST implement | — (new) | 2575 |
| `subscriptions/listen`, one opt-in stream for change notifications | HTTP GET endpoint, `resources/subscribe` / `resources/unsubscribe` | 2575 |
| `ping`, `logging/setLevel` and `notifications/roots/list_changed` removed; log level set per request | Those three methods | 2575 |
| Tasks become the `io.modelcontextprotocol/tasks` extension, polled with `tasks/get` | Experimental tasks in core, `tasks/result`, `tasks/list` | 2663 |
| `InputRequiredResult`, answered by retrying the original request with `inputResponses` | Server-sent `roots/list`, `sampling/createMessage`, `elicitation/create` | 2322 |
| Required `resultType` on every result: `"complete"` or `"input_required"` | — (clients treat a missing field as `"complete"`) | 2322 |
| A broken response stream loses the request; the client MUST re-issue it with a new ID | SSE resumability, `Last-Event-ID`, SSE event IDs | 2575 |

Read the table as a list of things that used to be free and now cost you something.

**Server-to-client requests are gone.** A server can no longer push `sampling/createMessage` or `roots/list` at the client mid-call, because there is no session to push it on. Instead `tools/call`, `resources/read` and `prompts/get` may return an `InputRequiredResult` carrying `inputRequests`, and the client retries the original request with the answers in `inputResponses`. An optional `requestState` string lets the server avoid storing anything between rounds — and the spec is explicit that servers MUST treat it as attacker-controlled and protect its integrity when it affects authorization or business logic. That is a signed continuation token, whether or not your implementation calls it one.

**Resumability moved up a layer.** SSE resumption allowed a client to reconnect with `Last-Event-ID` and pick up a stream where it broke. In 2026-07-28 that is gone: if the stream breaks, the request is lost and the client re-issues it with a new ID. The protocol stopped pretending that a TCP connection is a transaction — which means the thing that decides whether re-issuing is safe cannot be the transport. It has to be the runtime, plus the idempotency of whatever the tool actually did.

**Caching became part of the contract.** `server/discover`, the three list methods, `resources/read` and `resources/templates/list` must carry `ttlMs` and `cacheScope`, and `tools/list` SHOULD return tools in a deterministic order "for client caching and prompt cache hits." This is not decoration. A stateless protocol multiplies requests — every turn re-negotiates version and capabilities, and a client that re-lists tools on every step is paying for the design in latency and tokens. Caching is what makes statelessness affordable.

**The old surface is on a clock.** Roots, Sampling, Logging and Dynamic Client Registration are deprecated in 2026-07-28, with migration paths (pass directories via tool parameters; call provider APIs directly; log to `stderr` or OpenTelemetry; use Client ID Metadata Documents) and an earliest removal in the first revision released on or after 2027-07-28. The new feature lifecycle policy sets a minimum twelve-month window, and removal is still a Core Maintainer decision.

And for the transition, the spec defines two eras — "modern" and "legacy." A dual-era client SHOULD probe with `server/discover` on stdio and fall back to `initialize` on a non-modern error or timeout; on HTTP it sends a modern request and inspects the body of a `400` before falling back. The TypeScript SDK v2 does this from one `Client` with `versionNegotiation: { mode: 'auto' }`, at the cost of one extra round trip against a legacy server.

---

## 2. If the connection can't hold state, the runtime must

The MCP change tells you where state is *not* allowed to live. The interesting question is where it should go instead, and that is what Perdura (arXiv:2612.05288, December 3) answers.

The paper's framing is sharp: today's harnesses share one architecture, a **loop over a transcript**. Each action and its result are appended as text, and the next context is built from that text. But a transcript records what happened; the *state* of a task is what holds now — the outcomes of its calls, the values it computed, the work it has left unfinished. A transcript is for a reader. So the model re-derives the state at every step: re-reading a page to get the same number, re-checking whether a report was sent, polling for a condition it already observed.

Perdura's proposal is a division of labor: **the model decides; the runtime keeps state.** When every action is a piece of code — CodeAct-style — the state that code creates is the state of a running program, and no one has to hand-design a state schema per task. The runtime keeps an execution ledger (`L`) of calls, with a namespace (`N`) of values and a work lifecycle (`W`) on top, and shows the model a projection (`Π`) of it.

The results are the kind that change architecture decisions:

- Against four widely used harnesses, Perdura sits on the score–cost Pareto frontier in **seven of eight** model–benchmark settings.
- Remove the state mechanisms and a strong model holds its score — within run-to-run variation — at **11–38% higher cost**. The state was never about accuracy. It was about the model paying tokens every step to reconstruct facts it already had.
- In 15 fault injections (18 trials including three without a kill), no kill point repeated an effect or replayed a step. When a transfer had been applied but the reply was withheld, the ledger settled the call as **uncertain** in all three trials, and the agent reported the uncertainty instead of retrying a money movement. When pages could be read only once, pages delivered before the kill were not requested again, and the totals were still correct.

That "uncertain" state is the detail worth stealing. A runtime that can only say "success" or "failure" forces the model to guess which of the two hidden histories it is in. A runtime that can say "this call was in flight, the effect may have committed" gives the model something it can act on.

---

## 3. The ambiguity test: which layer must hold the guarantee?

The companion argument comes from *Safe Continuation in LLM Agents* (arXiv:2612.02524, December 1). It formalizes the problem as **operational ambiguity**: two execution histories that require incompatible safe continuations but produce the same agent-visible observation. A timeout where one history committed the effect and the other did not is the canonical case. Retrying duplicates an irreversible action in one history; refusing leaves the other unfinished. The agent cannot tell them apart, because the distinction was erased below it.

The paper's contribution is to ask *where* the guarantee belongs — model policy, runtime, or tool contract — and then measure it with matched failures, fixing task, backend, controller and model while varying only the operational semantics exposed at the agent-facing boundary. In a frozen three-model pooled analysis:

| Mechanism | Effect on its matched failure |
| --- | --- |
| Selective discovery | ~**4,013 fewer** tokens of exposed tool context, with recall non-inferior |
| Resumable invocation and durable state | **+1.00** recovery each, on their matched failures |
| Effect-aware interfaces | **−0.569** duplicate effects, **−0.500** unsafe commits |
| Postcondition verification | **−0.278** incorrect terminal claims |

Mechanism-by-fault negative controls show these are failure-specific rather than a generic "richer interface is better" effect. And the split matters: continuity mechanisms held stable across models, while effect safety and terminal truth were policy-sensitive — a stronger model helps with the second but not the first.

The design principle is the sentence I would put above every agent runtime diagram: *model policy can exploit operational semantics, but it cannot reliably reconstruct distinctions that the stack has erased; safe continuation depends on preserving or enforcing the right distinction at the layer that owns it.*

---

## 4. What the frameworks shipped in December

Once you read the releases through that lens, the month stops looking like a grab bag.

| Date | Release | Primitive that matters |
| --- | --- | --- |
| Dec 3 | Spring AI Agent (incubating) | "An agent is a model plus a harness"; durability and A2A interoperability, planned for Spring AI 3.0 in May 2027 |
| Dec 7 | Vercel `eve` 1.10.0 | Tool schemas cached in memory and durable session state; MCP clients and sandboxes pooled per session; sandboxes and OAuth tokens pre-warmed when a tool call starts streaming |
| Dec 8 | Pydantic AI 2.80.0 | Four security advisories fixed (1 high, 3 medium) in browser tools, tool-argument rendering and file references |
| Dec 9 | Google ADK for Kotlin 2.0 | Graph workflows: `LlmAgent` is a `Node`, a `Workflow` is a `Node`; typed `node<In, Out>`; per-node timeouts and exponential backoff via `NodeConfig`; `requestInput(...)` pause points |
| Dec 9 | OpenAI Agents SDK v1.0.0-alpha.6 / v0.27.0 | The default 10-model-call cap is removed in the v1 alpha (`max_turns=10` restores it); Guardian now reviews every MCP tool call, including read-only ones |
| Dec 9 | Mastra core 1.88.0 | `AnthropicCacheProcessor` places prompt cache marks; `drain: 'step'` lets a shutting-down instance finish running steps without a second instance re-running them |
| Dec 9 | LangSmith Managed Agents | Deep Agents harness on Agent Server: durable threads with human interrupts, async subagents, crash recovery, mid-run steering, idle scale-down, per-user and per-agent memory, model and tool gateways, egress controls, kill switches, audit logs, agent registry |
| Dec 9 | Google ADK for Python 2.16.1 | mTLS certificates and service account tokens reloaded automatically after a 401 |
| Dec 14 | OpenAI Agents SDK v1.0.0-alpha.7 | Approval covers a single attempt, and a retry with broader permissions gets a new approval ID; duplicate call IDs and uncertain continuations are rejected; MCP output results validated against declared schemas and size limits |
| Dec 14 | Omega 1.0.1 | Crash-resumable background workers with schedules and webhooks; parallel goal trees with verification gates under one shared USD budget; on-demand MCP routing so only relevant tool schemas enter a turn; hash-chained audit logs |

Three patterns run through the table.

**Durability replaced affinity.** Every serious runtime now advertises resumption: durable threads, checkpoint replay, crash recovery, `drain: 'step'`. None of them advertise "keep the WebSocket open." LangSmith's list is the most explicit — idle scale-down *and* crash recovery in the same product means the team has accepted that the process holding the run will die, and designed for it.

**Cost and limits became explicit.** The OpenAI alpha's most consequential line is a deletion: no default cap on model calls, with the release notes saying plainly that a tool or handoff loop can now keep running and adding to costs. That is not a regression; it is the framework admitting that the budget belongs to the operator, not to a default. Omega puts one USD ledger across every surface, Mastra places cache marks so instructions and memory are read from cache each step, and `eve` stops re-listing tools on servers that haven't changed. Statelessness multiplies the number of round trips; these are the amortizations that keep it viable.

**Deterministic shapes wrapped around a probabilistic core.** ADK Kotlin 2.0's `ClassifierNode` turns free-form routing into a declared `Choice` or thresholded `Binary`; `joinTo` gives you a fan-out/fan-in barrier; a route can loop back for re-assessment but the loop is written down. That is the same instinct as MCP's `resultType` and `InputRequiredResult`: make the interesting state a value in the protocol, not a mood in the transcript.

---

## 5. A migration checklist

If you are moving an agent from a session-shaped design to this one, the order matters.

1. **Own the run identity.** Mint your own run ID and pass it everywhere — tool arguments, headers, logs, ledger. `Mcp-Session-Id` is gone; the thing that survives a process death has to be something you named.
2. **Write the intent before the effect.** Commit the request, then execute, then commit the outcome only once it is known. This is what lets a restart distinguish a finished call from an interrupted one, instead of guessing.
3. **Settle ambiguous calls as uncertain, not failed.** A retry on an unknown outcome is how you send the same email twice. Give the model a third state and a way to verify.
4. **Make effects identifiable.** Logical effect IDs, idempotency keys, version guards and authority preconditions are what "effect-aware interface" means in practice — the paper measured a 0.569 reduction in duplicate effects from exactly this layer.
5. **Treat the tool catalog as a cache, not a constant.** Honor `ttlMs` and `cacheScope`, keep `tools/list` ordering deterministic, and do not re-list on every step. The roadmap's progressive discovery work will push this further: clients learn tools as they need them instead of ingesting the whole catalog up front.
6. **Make a pause a result.** `InputRequiredResult` on the protocol side, `requestInput(...)` in ADK, human interrupts in LangSmith. If your pause depends on a live socket, it is not a pause, it is a gamble.
7. **Put budgets and turn limits in code.** A default that can vanish between versions is not a control. `max_turns`, spend caps and approval boundaries belong in your source, and approvals should be scoped to a single attempt — a retry with wider permissions is a new decision, and the 2026-12-14 alpha treats it that way with a new approval ID.
8. **Scope caches, memory and approvals per tenant.** `cacheScope` exists because a shared cache across authorization boundaries is a data leak with extra steps. The same logic applies to per-user memory and to any continuation token you accept.

---

## 6. What is still missing

The MCP roadmap, last updated November 16, targets the next specification release for **March 30, 2027**, replacing the earlier December 2026 target — it is the first release on a six-month cycle. Its priority areas describe the rest of this transition:

- **Agentic messaging primitives.** Tasks, `subscriptions/listen` and progress notifications are three partial answers to "the server isn't done yet," and the maintainers want them to share a lifecycle, a cancellation model and an error surface. Server-initiated events, including webhooks, are the missing piece; polling `tasks/get` is the interim shape.
- **HTTP-native transport unification.** Streamable HTTP as the single binding, spoken over stdin/stdout for local servers via HTTP/2 over stdio; ETags on caching so tool-call results can be versioned.
- **Agent identity.** MCP authorization assumes a person with a browser at consent time, but the caller is increasingly a cloud workload acting for an absent user, or a sub-agent that should hold narrower authority than its parent. DPoP, Workload Identity Federation (SEP-1933), the Identity Assertion JWT Authorization Grant used by Enterprise-Managed Authorization, and RFC 8693 token exchange are the named work items.
- **Primitive shapes.** `tools/call` returning both `content` and `structuredContent` confused server and client authors alike; progressive discovery and review of primitive annotations follow.

Two gaps are not on anyone's roadmap yet, and they are where I would expect the next round of incidents. First, **who owns the ledger when the tool is remote** — MCP now pushes cross-call state into server-minted handles and `requestState`, while runtimes like Perdura and Omega keep their own ledger inside the process boundary. Reconciling those two ledgers, especially across a retry, is unsolved. Second, **evaluating resumption**: the benchmarks still do not interrupt execution. Both December papers had to inject faults to measure recovery at all, and Perdura's kill points were a hand-built local service. A public benchmark that fails runs mid-flight, the way production does, would do more for this field than another harness leaderboard.

---

## The takeaway

The session was a convenience that turned into a dependency. December 2026 removed it from the protocol, replaced it with durable state in the runtime, and made the interesting distinctions — committed or in flight, cached or stale, approved for this attempt or the last one — into values that survive a process.

Design accordingly: **state is not memory, and a session is not a run.** Keep the run in a ledger you own, keep the transcript as a view, and let the connection be as disposable as it always was.

<!-- lang:ko -->

2년 동안 에이전트를 가장 싸게 만드는 방법은 모든 것을 한곳에 두는 것이었다. 하나의 프로세스, 하나의 열린 연결, 계속 길어지는 하나의 트랜스크립트. 모델 루프와 도구 클라이언트, 재시도 카운터, 대화 기록이 모두 같은 주소 공간에 있었으므로 "상태"란 그 프로세스가 아직 잊지 않은 것 전부였다.

2026년 12월 전반에 서로 무관한 세 가지 일이 벌어졌고, 셋 다 그 설계에서 멀어진다.

12월 3일, NTU·난징대·UT Dallas·상하이재경대·칭화대 연구진의 논문은 하네스가 상태를 모델이 다시 읽는 텍스트로 다루는 것을 그만두고 런타임 상태로 보관해야 한다고 주장했다. 12월 9일 랭체인은 durable 스레드와 크래시 복구, 실행 중 조향을 앞세운 LangSmith Managed Agents를 출시했고, 같은 날 구글은 노드별 재시도와 일시정지 지점을 갖춘 ADK for Kotlin 2.0을 내놨다. 12월 14일 Future AGI는 하나의 공유 예산 아래 크래시에서 이어지는 워커를 내세운 Apache-2.0 런타임 Omega를 공개했다. 그리고 그 아래에는 프로토콜 세션을 아예 없앤 MCP 리비전 2026-07-28 — 출시 이후 최대 규모의 개정 — 이 깔려 있다.

이 팀들은 서로 상의하지 않았다. 연결이란 애초에 상태를 두기 좋은 자리가 아니었기 때문에 같은 곳으로 수렴한 것이다.

---

## 1. MCP 2026-07-28 리비전이 실제로 지운 것

2026년 12월 기준 현행 MCP 명세는 2026-07-28이다. 개요는 이제 기본 프로토콜을 "상태 없는, 자기완결적 요청"과 "요청별 역량 협상"으로 설명한다. 직전 리비전인 2025-11-25는 "상태를 가진 연결"이라고 적었다. 그 한 문장이 이번 변경의 축소판이다.

| 2026-07-28의 변경 | 무엇을 대체하는가 | SEP |
| --- | --- | --- |
| 프로토콜 세션 없음. 목록 결과가 연결별로 달라지지 않음. 호출 간 상태는 도구 인자로 전달되는 서버 발급 핸들 사용 | Streamable HTTP의 `Mcp-Session-Id` | 2567 |
| 프로토콜 버전과 클라이언트 역량이 모든 요청의 `_meta`에 실림. 불일치는 `UnsupportedProtocolVersionError`(`-32022`) 반환 | `initialize` / `notifications/initialized` | 2575 |
| 모든 서버가 반드시 구현해야 하는 `server/discover` | — (신규) | 2575 |
| 변경 알림을 위한 단일 옵트인 스트림 `subscriptions/listen` | HTTP GET 엔드포인트, `resources/subscribe` / `resources/unsubscribe` | 2575 |
| `ping`, `logging/setLevel`, `notifications/roots/list_changed` 제거. 로그 레벨은 요청별 설정 | 위 세 메서드 | 2575 |
| Tasks가 `io.modelcontextprotocol/tasks` 확장으로 이동, `tasks/get`으로 폴링 | 코어의 실험적 tasks, `tasks/result`, `tasks/list` | 2663 |
| 원 요청을 `inputResponses`와 함께 재시도해 응답하는 `InputRequiredResult` | 서버발 `roots/list`, `sampling/createMessage`, `elicitation/create` | 2322 |
| 모든 결과에 필수 `resultType`: `"complete"` 또는 `"input_required"` | — (필드가 없으면 클라이언트는 `"complete"`로 간주) | 2322 |
| 응답 스트림이 끊기면 요청은 소실. 클라이언트가 **새 ID로 재발행해야** 함 | SSE 재개, `Last-Event-ID`, SSE 이벤트 ID | 2575 |

이 표는 "예전엔 공짜였는데 이제는 비용을 치러야 하는 것들의 목록"으로 읽어야 한다.

**서버→클라이언트 요청이 사라졌다.** 이제 서버는 호출 도중 `sampling/createMessage`나 `roots/list`를 클라이언트로 밀어 넣을 수 없다. 밀어 넣을 세션이 없기 때문이다. 대신 `tools/call`, `resources/read`, `prompts/get`이 `inputRequests`를 담은 `InputRequiredResult`를 반환할 수 있고, 클라이언트는 답을 `inputResponses`에 담아 원 요청을 재시도한다. 선택적 `requestState` 문자열은 서버가 라운드 사이에 아무것도 저장하지 않아도 되게 해주며, 명세는 서버가 이를 **공격자가 제어하는 값으로 취급**하고 권한이나 비즈니스 로직에 영향을 준다면 무결성을 보호해야 한다고 못박는다. 이름을 붙이든 붙이지 않든 그것은 서명된 연속 토큰이다.

**재개 가능성은 한 계층 위로 올라갔다.** SSE 재개는 클라이언트가 `Last-Event-ID`로 다시 접속해 끊긴 지점부터 스트림을 이어받게 해줬다. 2026-07-28에서는 사라졌다. 스트림이 끊기면 요청은 소실되고, 클라이언트는 새 ID로 다시 발행한다. 프로토콜이 TCP 연결을 트랜잭션인 척하기를 그만둔 것이다. 그렇다면 재발행이 안전한지 판단하는 주체는 전송 계층이 될 수 없다. 런타임과, 도구가 실제로 무엇을 했는지에 대한 멱등성이 그 판단을 맡아야 한다.

**캐싱이 계약의 일부가 되었다.** `server/discover`, 세 가지 목록 메서드, `resources/read`, `resources/templates/list`는 `ttlMs`와 `cacheScope`를 반드시 실어야 하고, `tools/list`는 "클라이언트 캐싱과 프롬프트 캐시 적중을 위해" 도구를 결정적 순서로 반환하는 것이 권장된다. 장식이 아니다. 상태 없는 프로토콜은 요청 수를 늘린다. 매 턴 버전과 역량을 다시 협상하고, 매 단계 도구 목록을 다시 받는 클라이언트는 그 설계값을 지연시간과 토큰으로 치른다. 캐싱은 상태 없음을 감당 가능하게 만드는 장치다.

**옛 표면에는 시한이 붙었다.** Roots, Sampling, Logging, Dynamic Client Registration은 2026-07-28에서 폐기(deprecated)되었고, 각각의 이전 경로(도구 인자로 디렉터리 전달, 제공자 API 직접 호출, `stderr` 또는 OpenTelemetry로 로깅, Client ID Metadata Document 사용)와 함께 2027-07-28 이후에 나오는 첫 리비전에서 제거될 수 있다. 새 기능 수명주기 정책은 최소 12개월의 유예를 두며, 실제 제거는 여전히 코어 메인테이너의 결정이다.

전환기를 위해 명세는 두 시대 — "모던"과 "레거시" — 를 정의한다. 겸용 클라이언트는 stdio에서 `server/discover`로 탐색하고 모던이 아닌 오류나 타임아웃에서 `initialize`로 폴백하는 것이 권장되며, HTTP에서는 모던 요청을 보내고 `400`의 본문을 확인한 뒤 폴백한다. TypeScript SDK v2는 하나의 `Client`에서 `versionNegotiation: { mode: 'auto' }`로 이를 처리하며, 레거시 서버를 만나면 왕복 한 번을 더 치른다.

---

## 2. 연결이 상태를 담을 수 없다면, 런타임이 담아야 한다

MCP의 변경은 상태가 **어디에 살면 안 되는지**를 알려준다. 흥미로운 질문은 그럼 어디에 두어야 하는가이고, 그 답을 Perdura(arXiv:2612.05288, 12월 3일)가 내놓는다.

논문의 프레이밍이 날카롭다. 오늘날 하네스는 하나의 구조를 공유한다. **트랜스크립트 위의 루프**다. 각 행동과 결과가 텍스트로 덧붙여지고, 다음 컨텍스트가 그 텍스트로 만들어진다. 그러나 트랜스크립트는 무슨 일이 있었는지를 기록한다. 작업의 *상태*는 지금 무엇이 성립하는가 — 호출의 결과, 계산된 값, 아직 끝나지 않은 일 — 이다. 트랜스크립트는 독자를 위한 것이다. 그래서 모델은 매 단계 상태를 다시 유도한다. 같은 숫자를 얻으려 페이지를 다시 읽고, 보고서가 전송됐는지 다시 확인하고, 이미 관찰한 조건을 다시 폴링한다.

Perdura의 제안은 분업이다. **모델은 결정하고, 런타임은 상태를 보관한다.** 모든 행동이 코드 조각일 때 — CodeAct 방식 — 그 코드가 만드는 상태는 실행 중인 프로그램의 상태이고, 과제마다 상태 스키마를 손으로 설계할 필요가 없다. 런타임은 호출의 실행 원장(`L`)을 유지하고 그 위에 값의 네임스페이스(`N`)와 작업 수명주기(`W`)를 얹은 뒤, 모델에게 그 투영(`Π`)을 보여준다.

결과는 아키텍처 결정을 바꾸는 종류다.

- 널리 쓰이는 네 가지 하네스와 비교해, Perdura는 **여덟 개 모델–벤치마크 조합 중 일곱 개**에서 점수–비용 파레토 최전선에 놓인다.
- 상태 장치를 제거하면 강한 모델도 점수를 실행 간 변동 범위 안에서 유지하지만 비용은 **11~38% 더** 든다. 상태는 정확도 문제가 아니었다. 모델이 이미 가진 사실을 매 단계 토큰을 써서 재구성하는 문제였다.
- 15번의 장애 주입(중단 없는 3회 포함 18회 시행)에서 어떤 중단 지점도 효과를 중복시키거나 단계를 재실행하지 않았다. 이체가 적용됐지만 응답이 억제된 경우, 원장은 세 시행 모두 호출을 **불확실(uncertain)** 로 정산했고 에이전트는 돈의 이동을 재시도하는 대신 불확실성을 보고했다. 한 번만 읽을 수 있는 페이지의 경우, 중단 전에 받은 페이지를 다시 요청하지 않았고 합계도 정확했다.

훔쳐야 할 디테일은 그 "불확실" 상태다. "성공"과 "실패"만 말할 수 있는 런타임은 모델에게 두 개의 숨은 이력 중 어느 쪽인지 추측하게 만든다. "이 호출은 실행 중이었고, 효과가 반영됐을 수 있다"고 말할 수 있는 런타임은 모델이 행동할 수 있는 무언가를 준다.

---

## 3. 모호성 테스트: 보장은 어느 계층에 있어야 하는가

짝을 이루는 논증은 *Safe Continuation in LLM Agents*(arXiv:2612.02524, 12월 1일)에서 나온다. 이 논문은 문제를 **운영적 모호성**으로 형식화한다. 안전한 연속 동작이 서로 양립할 수 없는 두 실행 이력이, 에이전트가 보는 관찰은 동일하게 만드는 경우다. 한 이력에서는 효과가 커밋됐고 다른 이력에서는 커밋되지 않은 타임아웃이 전형이다. 재시도하면 한쪽 이력에서는 되돌릴 수 없는 행동이 중복되고, 멈추면 다른 쪽은 미완으로 남는다. 구별이 에이전트 아래 계층에서 지워졌기 때문에 에이전트는 둘을 구별할 수 없다.

이 논문의 기여는 그 보장이 *어디에* 속하는지 — 모델 정책, 런타임, 도구 계약 — 를 묻고, 과제·백엔드·컨트롤러·모델을 고정한 채 에이전트 경계에서 노출되는 운영적 의미만 바꾸는 짝지은 실패(matched failure)로 측정한다는 점이다. 세 모델을 고정해 합산한 분석에서:

| 장치 | 짝지은 실패에서의 효과 |
| --- | --- |
| 선택적 탐색(selective discovery) | 노출되는 도구 컨텍스트 약 **4,013토큰 감소**, 재현율 비열등 기준 충족 |
| 재개 가능한 호출과 durable 상태 | 각자의 짝지은 실패에서 복구율 **+1.00** |
| 효과 인지 인터페이스 | 중복 효과 **−0.569**, 불안전 커밋 **−0.500** |
| 사후조건 검증 | 잘못된 종료 주장 **−0.278** |

장치별–장애별 음성 대조는 이것이 "인터페이스가 풍부하면 다 좋아진다"는 일반 효과가 아니라 실패 특이적 효과임을 보인다. 그리고 이 분할이 중요하다. 연속성 장치는 모델 전반에서 안정적이었지만, 효과 안전성과 종료의 진실성은 정책에 민감했다. 더 강한 모델은 후자에 도움이 되고 전자에는 그렇지 않다.

설계 원칙은 모든 에이전트 런타임 다이어그램 위에 붙여야 할 문장이다. *모델 정책은 운영적 의미를 활용할 수 있지만, 스택이 지워버린 구별을 안정적으로 복원할 수는 없다. 안전한 연속은 그 구별을 소유한 계층에서 보존하거나 강제하는 데 달려 있다.*

---

## 4. 12월에 프레임워크들이 내놓은 것

이 렌즈로 릴리스를 읽으면, 이번 달은 잡화점이 아니게 된다.

| 날짜 | 릴리스 | 중요한 기본 요소 |
| --- | --- | --- |
| 12/3 | Spring AI Agent (인큐베이팅) | "에이전트는 모델 + 하네스". durability와 A2A 상호운용, 2027년 5월 Spring AI 3.0에 합류 예정 |
| 12/7 | Vercel `eve` 1.10.0 | 도구 스키마를 메모리와 durable 세션 상태에 캐싱. MCP 클라이언트·샌드박스를 세션 단위로 풀링. 도구 호출 스트리밍 시작 시 샌드박스와 OAuth 토큰 예열 |
| 12/8 | Pydantic AI 2.80.0 | 브라우저 도구·도구 인자 렌더링·파일 참조 관련 보안 권고 4건 수정(높음 1, 중간 3) |
| 12/9 | Google ADK for Kotlin 2.0 | 그래프 워크플로: `LlmAgent`가 `Node`, `Workflow`도 `Node`. 타입 있는 `node<In, Out>`. `NodeConfig`로 노드별 타임아웃·지수 백오프. `requestInput(...)` 일시정지 지점 |
| 12/9 | OpenAI Agents SDK v1.0.0-alpha.6 / v0.27.0 | v1 알파에서 기본 모델 호출 10회 상한 제거(`max_turns=10`으로 복원). Guardian이 읽기 전용 포함 모든 MCP 도구 호출 검토 |
| 12/9 | Mastra core 1.88.0 | `AnthropicCacheProcessor`가 프롬프트 캐시 마크 배치. `drain: 'step'`으로 종료 중 인스턴스가 실행 중 단계를 마치고 다른 인스턴스가 다음 단계부터 이어감 |
| 12/9 | LangSmith Managed Agents | Agent Server 위 Deep Agents 하네스: 휴먼 인터럽트가 있는 durable 스레드, 비동기 서브에이전트, 크래시 복구, 실행 중 조향, 유휴 스케일다운, 사용자·에이전트 단위 메모리, 모델·도구 게이트웨이, 이그레스 통제, 킬 스위치, 감사 로그, 에이전트 레지스트리 |
| 12/9 | Google ADK for Python 2.16.1 | 401 이후 mTLS 인증서와 서비스 계정 토큰 자동 재적재 |
| 12/14 | OpenAI Agents SDK v1.0.0-alpha.7 | 승인은 단일 시도에만 적용, 권한을 넓힌 재시도는 새 승인 ID 발급. 중복 호출 ID와 불확실한 연속 거부. MCP 출력 결과를 선언된 스키마와 크기 한도로 검증 |
| 12/14 | Omega 1.0.1 | 스케줄·웹훅을 가진 크래시 복구형 백그라운드 워커. 하나의 공유 USD 예산 아래 검증 게이트를 둔 병렬 목표 트리. 관련 도구 스키마만 턴에 들어가게 하는 온디맨드 MCP 라우팅. 해시 체인 감사 로그 |

표를 관통하는 세 가지 패턴이 있다.

**durability가 affinity를 대체했다.** 진지한 런타임은 이제 모두 재개를 내세운다. durable 스레드, 체크포인트 재생, 크래시 복구, `drain: 'step'`. 어느 것도 "WebSocket을 열어 두세요"라고 말하지 않는다. LangSmith의 목록이 가장 명시적이다. 같은 제품에 유휴 스케일다운과 크래시 복구가 함께 있다는 것은, 실행을 들고 있던 프로세스가 죽는다는 사실을 받아들이고 그에 맞춰 설계했다는 뜻이다.

**비용과 한도가 명시적이 되었다.** OpenAI 알파에서 가장 중요한 줄은 삭제다. 모델 호출 기본 상한이 없어졌고, 릴리스 노트는 도구나 핸드오프 루프가 계속 돌며 비용을 더할 수 있다고 분명히 말한다. 퇴행이 아니라, 예산이 기본값이 아니라 운영자의 것임을 프레임워크가 인정한 것이다. Omega는 모든 표면에 하나의 USD 원장을 두고, Mastra는 매 단계 지시문과 메모리를 캐시에서 읽도록 마크를 배치하며, `eve`는 변하지 않은 서버의 도구를 다시 나열하지 않는다. 상태 없음은 왕복 횟수를 늘린다. 이것들은 그 비용을 상각하는 장치다.

**확률적 코어를 결정론적 형상으로 감쌌다.** ADK Kotlin 2.0의 `ClassifierNode`는 자유 형식 라우팅을 선언된 `Choice`나 임계값이 있는 `Binary`로 바꾼다. `joinTo`는 팬아웃/팬인 배리어를 준다. 경로는 재평가를 위해 되돌아갈 수 있지만 그 루프는 문서에 적혀 있다. MCP의 `resultType`과 `InputRequiredResult`도 같은 본능이다. 관심 있는 상태를 트랜스크립트의 분위기가 아니라 프로토콜의 값으로 만드는 것.

---

## 5. 이전 체크리스트

세션형 설계에서 이쪽으로 옮긴다면 순서가 중요하다.

1. **실행 식별자를 직접 소유하라.** 자체 run ID를 발급해 도구 인자, 헤더, 로그, 원장 어디에나 전달하라. `Mcp-Session-Id`는 없다. 프로세스 사망을 견디는 것은 당신이 이름 붙인 것이어야 한다.
2. **효과보다 의도를 먼저 기록하라.** 요청을 커밋하고, 실행하고, 결과는 알게 된 뒤에만 커밋하라. 재시작이 끝난 호출과 중단된 호출을 추측 없이 구별하게 해주는 것이 이것이다.
3. **모호한 호출은 실패가 아니라 불확실로 정산하라.** 결과를 모르는 상태의 재시도가 같은 메일을 두 번 보내는 경로다. 모델에게 세 번째 상태와 검증 수단을 줘라.
4. **효과를 식별 가능하게 만들어라.** 논리적 효과 ID, 멱등 키, 버전 가드, 권한 사전조건이 실무에서 "효과 인지 인터페이스"의 의미다. 논문이 중복 효과 0.569 감소를 측정한 지점이 정확히 이 계층이다.
5. **도구 목록을 상수가 아니라 캐시로 다뤄라.** `ttlMs`와 `cacheScope`를 존중하고, `tools/list` 순서를 결정적으로 유지하고, 매 단계 다시 나열하지 마라. 로드맵의 점진적 탐색(progressive discovery)은 이를 더 밀어붙일 것이다. 클라이언트가 카탈로그 전체를 미리 삼키지 않고 필요할 때 도구를 배우는 방향이다.
6. **일시정지를 결과로 만들어라.** 프로토콜 쪽의 `InputRequiredResult`, ADK의 `requestInput(...)`, LangSmith의 휴먼 인터럽트. 일시정지가 살아 있는 소켓에 의존한다면 그것은 일시정지가 아니라 도박이다.
7. **예산과 턴 한도를 코드에 두라.** 버전 사이에 사라질 수 있는 기본값은 통제가 아니다. `max_turns`, 지출 상한, 승인 경계는 소스에 있어야 하고, 승인은 단일 시도에 묶여야 한다. 권한을 넓힌 재시도는 새로운 결정이며, 12월 14일 알파는 새 승인 ID로 그렇게 취급한다.
8. **캐시·메모리·승인을 테넌트 단위로 격리하라.** `cacheScope`가 있는 이유는 권한 경계를 넘는 공유 캐시가 한 단계만 더 거친 데이터 유출이기 때문이다. 같은 논리가 사용자별 메모리와, 당신이 받아들이는 모든 연속 토큰에 적용된다.

---

## 6. 아직 남은 것

11월 16일 마지막 갱신된 MCP 로드맵은 다음 명세 릴리스를 **2027년 3월 30일**로 잡는다. 앞서 잡았던 2026년 12월 목표를 대체한 것이며, 6개월 주기의 첫 릴리스다. 우선순위 영역이 이 전환의 나머지를 보여준다.

- **에이전틱 메시징 기본 요소.** Tasks, `subscriptions/listen`, 진행 알림은 "서버가 아직 안 끝났다"에 대한 세 가지 부분 답이며, 메인테이너들은 이들이 수명주기·취소 모델·오류 표면을 공유하기를 원한다. 웹훅을 포함한 서버발 이벤트가 빠진 조각이고, `tasks/get` 폴링이 그 사이의 형태다.
- **HTTP 네이티브 전송 통합.** Streamable HTTP를 단일 바인딩으로 삼아 로컬 서버에서는 HTTP/2 over stdio로 stdin/stdout 위에서 말하게 하는 것, 그리고 도구 호출 결과의 버전 관리가 가능하도록 ETag 기반 캐싱을 확장하는 것.
- **에이전트 아이덴티티.** MCP 권한 부여는 동의 시점에 브라우저를 가진 사람을 가정한다. 그러나 호출자는 점점 자체 아이덴티티를 가진 클라우드 워크로드이거나, 자리 없는 사용자를 대신하거나, 부모보다 좁은 권한을 가져야 할 서브에이전트다. DPoP, Workload Identity Federation(SEP-1933), Enterprise-Managed Authorization이 쓰는 Identity Assertion JWT Authorization Grant, RFC 8693 토큰 교환이 이름 붙은 작업 항목이다.
- **기본 요소의 형태.** `tools/call`이 `content`와 `structuredContent`를 동시에 반환하는 것이 서버·클라이언트 작성자 모두를 혼란스럽게 했다. 점진적 탐색과 기본 요소 어노테이션 검토가 뒤따른다.

아직 어느 로드맵에도 없는 두 구멍이 있고, 다음 사고가 날 자리는 그곳이라고 본다. 첫째, **도구가 원격일 때 원장을 누가 소유하는가.** MCP는 이제 호출 간 상태를 서버 발급 핸들과 `requestState`로 밀어내는 반면, Perdura나 Omega 같은 런타임은 프로세스 경계 안에 자기 원장을 둔다. 특히 재시도를 가로지르며 이 두 원장을 화해시키는 일은 미해결이다. 둘째, **재개의 평가.** 벤치마크는 여전히 실행을 중단하지 않는다. 12월의 두 논문 모두 복구를 측정하려고 장애를 주입해야 했고, Perdura의 중단 지점은 손으로 만든 로컬 서비스였다. 프로덕션처럼 실행 도중에 실패하는 공개 벤치마크가 또 하나의 하네스 리더보드보다 이 분야에 더 큰 도움이 될 것이다.

---

## 정리

세션은 편의였는데 의존이 되어버렸다. 2026년 12월은 그것을 프로토콜에서 걷어냈고, 런타임의 durable 상태로 대체했으며, 흥미로운 구별 — 커밋됐는지 실행 중인지, 캐시된 것인지 낡은 것인지, 이번 시도에 승인됐는지 지난 시도에 승인됐는지 — 을 프로세스를 견디는 값으로 만들었다.

그에 맞춰 설계하라. **상태는 메모리가 아니고, 세션은 실행이 아니다.** 실행은 당신이 소유한 원장에 두고, 트랜스크립트는 뷰로 두고, 연결은 원래 그랬던 것처럼 버려도 되는 것으로 두라.
