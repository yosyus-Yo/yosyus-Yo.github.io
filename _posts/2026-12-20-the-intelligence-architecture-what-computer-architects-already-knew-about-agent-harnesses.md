---
layout: post
title: "The Intelligence Architecture: What Computer Architects Already Knew About Agent Harnesses"
subtitle: "On December 17 Perplexity Frontier Research published a rebuild of the harness behind Computer, Teammates and a new coding CLI: a core toolset cut from 42 tools to about a dozen, Code Mode reducing input tokens by 21–29 percent, asynchronous compaction cutting blocking time from 39 seconds to 2.2, and prefix-cache hit rates rising from 90.9 to 94.8 percent on Claude. Its thesis goes further than any of the numbers: the architecture of an intelligent system is itself a determinant of its intelligence."
date: 2026-12-20 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [agent-harness, intelligence-architecture, code-mode, context-engineering, ai-engineering]
---

An agent starts a test suite. The command takes seven minutes. The model provider expires its cached prompt after five minutes of idle time, so when the result comes back the next inference call rebuilds the whole prefix from scratch. Multiply by three commands and a twenty-minute job has paid for the same context three times. The model made no mistake. The timer did.

Timers are not what most teams think about when they design an agent. Neither is the cache-line-like alignment of prompt prefixes, the replacement policy for a context window, or the question of which events deserve a frontier model's attention at all. Those are questions of computer architecture, moved up a layer, and on December 17 Perplexity Frontier Research published an essay arguing that they are now the questions of agent engineering. It is called "The emerging computer architecture of intelligence." It shipped alongside Perplexity for Engineering and a ground-up rebuild of the Perplexity Harness that now runs Perplexity Computer, Teammates and the company's local inference products.

The essay's thesis is one sentence, and it is bigger than the harness: **the architecture of an intelligent system is itself a determinant of its intelligence.** A CPU optimization has to preserve the program's output; a harness change need not. Give an agent a different set of tools, or a different view of its own state, and it may arrive at a different answer — or solve a problem that previously eluded it. That is why Perplexity borrows the word *architecture*, and why the borrow is worth taking seriously.

## 1. What Perplexity shipped, and what it claims

Perplexity describes the harness as the layer that orchestrates models and infrastructure across everything it ships, from Computer and Teammates to local inference. Instead of a different scaffold per product, it now runs one harness everywhere, and coding becomes just another surface on it. The rebuild took several months; the company's summary is that converting raw reasoning into durable economic value is ultimately a systems engineering problem, not a model problem.

Here is what changed, in the numbers Perplexity reports:

| What changed | Before | After |
| --- | --- | --- |
| Core toolset in Code Mode | 42 tools | about 12 (Perplexity puts Claude Code at 54) |
| Median session's built-in skill catalog | 41 skills | 15 skills |
| Always-present "evergreen" context | — | over 10,000 tokens less across model families |
| Code Mode A/B | previous harness | average input tokens −21–29%, session cost −8–12%, task satisfaction up |
| Composition | — | 67% of Code Mode tool executions come from steps that dispatch ten or more calls |
| Prefix-cache hit rate, Claude | 90.9% | 94.8% |
| Prefix-cache hit rate, GPT | 89.3% | 93.8% |
| Blocking time at each compaction threshold | 39 s | 2.2 s |
| Cost per turn | — | −4.4% |
| Average cost of one compaction, Claude Opus | 42¢ | 8¢ |

Two benchmark results carry the headline. On the Artificial Analysis Coding Agent Index v2.1, Perplexity's coding CLI scored **60.2**, first on the chart the company published, with Gemini 4 Carbon at high reasoning effort as the actor and Claude Opus 5.5 at max as a critic that reviews the code. The index averages three benchmarks across 322 tasks — FrontierCode-AA 2.0 (46.3), Terminal-Bench 4.1 (67.7) and SWE-Atlas-QnA-AA (66.7). GitHub Copilot's Copilot Fusion sits at 60.1 on the same chart.

The cleaner experiment holds the model fixed. On Terminal-Bench 4.1, Claude Opus 5.5 in Perplexity Computer passes 31, 52 and 56 percent of tasks at low, medium and high effort, against 28, 50 and 55 percent in Claude Code. At high effort the same model costs $3.04 per task inside Computer and $4.31 inside Claude Code at list API prices; across all of the Claude runs Perplexity puts the saving at 28 percent. GPT-6.2 Astra and Gemini 4 Neon landed within two points of their first-party harnesses. The company's reading is that one general-purpose, multi-model harness can compete with harnesses tuned for one model and one domain.

The rest of the essay explains those numbers in the vocabulary of a processor: an instruction set, a memory hierarchy, locality, and a scheduler. Taking that structure seriously is the most useful thing in it.

## 2. The instruction set: RISC, resurgent

In 1980 David Patterson and David Ditzel published "The Case for the Reduced Instruction Set Computer." Their observation was about clientele. As programming moved from machine code to higher-level languages, the compiler — not the human — was deciding which instructions a processor would run. Elaborate instructions designed for hand-written programs were spending silicon on a user who no longer existed. Keep the instruction set small and simple, they argued, and let the compiler combine instructions into whatever the program needs. The decades since went RISC's way.

An agent's instruction set is its tool list, and the clientele has changed there too: the model chooses which tools to run. Early harnesses were CISC by necessity and by habit. Models could not reliably string three simple tools together, so engineers wrote composite tools that performed an entire workflow end to end. Every tool call was also a full round trip through model inference, with results carried forward in scarce, expensive context. The crutch was rational. It aged badly. Perplexity's verdict is blunt: "presenting a bunch of tools to a model is a tried-and-true path to degraded performance."

The second problem was solved by letting models write and execute code themselves. In the new harness most tool calls are dispatched by JavaScript programs the model writes, running in an isolated runtime: conditionals, loops, concurrency primitives and joins are the model's to use. This is the same pattern Cloudflare shipped as Code Mode — two tools, `search()` and `execute()`, covering a 2,500-endpoint API in about 1,000 tokens, against 1.17 million tokens for exposing one tool per endpoint — and that Anthropic ships as programmatic tool calling. Anthropic's numbers are a useful cross-check: on complex research tasks average usage fell from 43,588 to 27,297 tokens (37 percent); on a 75-tool project-management benchmark billed input tokens dropped roughly 38 percent with no change in accuracy; on agentic search benchmarks performance rose 11 percent while using 24 percent fewer input tokens.

Two worked examples show what composition changes. Finding the first failing build among 4,096 candidates takes twelve tests. A composite "find the first failing build" tool has the model dispatch each test and read each result: 24 model–runtime handoffs. A model with three thin primitives — checkout, compile, run tests — and a code runtime writes the bisection as one program: 36 tool calls, two handoffs. The second example is scoping a package migration: which services import the old package (58), which declare it in a manifest (61), and which would still pull it in through another dependency (100 dependency trees). One approach returns 219 raw rows for the model to join in its context. The other runs three queries in parallel, joins them in runtime memory and returns a handful of lines — for instance, that a single logging library is dragging the old version into dozens of services. A sketch of the shape, not Perplexity's code:

```js
// One model turn. The join happens in runtime memory, not in the context window.
const [imports, manifests, graph] = await Promise.all([
  grep("http-kit"),
  readManifests("http-kit"),
  depGraph("http-kit"),
]);
// group indirect dependents by their immediate parent;
// return a summary, not 219 rows
```

Code Mode alone was not enough. Adding a code runtime on top of the old tool set produced only modest gains — in Perplexity's words, "adding code atop bloated agent tool sets does not actually liberate AI models to execute optimally." So the company deleted tools one at a time, testing for performance and functional regressions after each removal, until it reached a core of about a dozen in Code Mode. In A/B tests the result was 21–29 percent fewer average input tokens, 8–12 percent lower session cost and higher task satisfaction. Composition was doing the work: 67 percent of Code Mode's tool executions came from steps that dispatched ten or more calls.

If the model is the compiler, the interface should fit the compiler. GPT models, which write freeform tool calls with error rates in the low single digits, emit JavaScript directly instead of escaping a program as a JSON string. Work runs the other way too: stock GLM 5.3 failed 78 percent of calls to `exec_wait`, the operation that collects a long-running Code Mode result; a post-trained checkpoint cut that to 7.1 percent. Perplexity's conclusion is that "RISC is the dominant architectural pattern for current and future agents," while allowing that specialized CISC-like operations still have a place — as plugins, and increasingly as code the model writes on the fly and persists for reuse, a self-evolving harness. "Build flexible runtimes, provide straightforward interfaces to the world, and trust the model to handle the rest."

## 3. The memory wall, one layer up

In 1995 Wulf and McKee named the gap between fast processors and slow memory the *memory wall*. Agent systems have their own version. Making information available to an agent is cheap; making the model read or write it is extraordinarily expensive.

An agent has two memory layers. The context window sits beside the model: fixed maximum size, every write costing at least one inference round trip, every read paid for through key-value caching. The environment — sandbox files, databases, search indexes, APIs and MCP servers, the runtime's own memory, the full transcript — is effectively unbounded and one or several hops away. (The KV cache sits beside the context window and reuses unchanged prefixes; it is not a third layer.) Perplexity's three rules follow: **defer loading information into the context window; maximize computational and temporal locality; treat context as a mutable view of state.**

The first rule shows up in the skill catalog. The old harness presented every skill to the model on equal terms, and the built-in names and descriptions alone could exceed 20,000 tokens in a session — most of it never used. The new harness makes hierarchical skills a first-class primitive. The median session's catalog went from 41 built-in skills to 15. Eight skills for working with the Perplexity platform took over 1,000 always-loaded tokens and were invoked in fewer than 1 percent of sessions; they are now one `perplexity-catalog` group whose capabilities load recursively when a task needs them. The image generation and editing skills were reorganized the same way. Code Mode adds a second saving: tool schemas no longer sit in context for the whole session, because the model inspects the runtime by reflection, the way a programmer pokes around in a REPL, and looks up details only as needed. Together, always-present context fell by more than 10,000 tokens across every model family. Perplexity's diagram of one task uses illustrative token counts — 36,020 tokens of context under the old harness against 19,950 under the new one, with loaded-but-unused falling from 23,220 to 7,350 — and the post labels them illustrative.

Anthropic arrived at the same lever from the other side with its tool search tool: a five-server MCP setup (GitHub, Slack, Sentry, Grafana, Splunk) can consume about 55,000 tokens of definitions before work begins, and on-demand tool loading cuts that by more than 85 percent, keeping only the three to five tools a request needs. Anthropic's docs also note that tool selection starts to degrade past 30 to 50 available tools. Tools and skills are two layers of the same hierarchy, and they want the same treatment: an index at the top, the body on demand.

The second rule is to move the compute to the data. Every dispatch to Code Mode is work delegated from the model to a deterministic JavaScript runtime that sits next to the sandbox files. Access to sandbox data takes microseconds, to remote data milliseconds, against time-to-first-token measured in seconds; intermediate values pass through RAM instead of the context window. The counterintuitive part was undoing an optimization. The old harness enforced strict per-tool output length limits and added retrieval tools to page raw output back in — sensible when every byte lands in context. Under Code Mode it chopped data the runtime could have handled perfectly well, producing parse errors and extra round trips to correct them. Now outputs are stored whole in runtime memory, and a length limit applies only when the model reads a value into context. Truncation is a context-boundary policy, not a storage policy — a distinction that is easy to miss when one layer does both jobs.

## 4. Locality on the wire: the prefix cache

As a program tends to reuse the same data, an agent tends to reuse its own prompt: the input to one inference call is usually the prefix of the next. Providers cache the computation of that prefix and discount cached input tokens by 10× to 40× on list prices. Perplexity says its own deployments show more — on the order of ten trillion floating-point operations saved per megabyte served from a prefix cache with leading open-weight architectures. Then comes the uncomfortable observation: violations of prefix stability are commonplace even in the most widely used agent harnesses, and are usually waved off as cosmetic because they do not change what the model can do.

They are not cosmetic. Amdahl's law gives the cache's efficiency for hit rate `h` and per-hit saving factor `s`:

```
E = 1 / ((1 - h) + h / s)
```

For large `s`, `E` is roughly `1 / (1 - h)`, and the curve is steepest near the top. Holding `s` fixed at 20×, Perplexity's measured hit-rate improvements convert as follows:

| Model | Hit rate before → after | Efficiency at 20× cache | Gain |
| --- | --- | --- | --- |
| Claude | 90.9% → 94.8% | 7.33× → 10.06× | +37.3% |
| GPT | 89.3% → 93.8% | 6.59× → 9.18× | +39.3% |

Across model families the company reports the efficiency benefit of caching up by more than 35 percent, and hit rates in the high 90s for long-lived sessions and Teammates.

Three fixes got it there:

- **Treat prefix stability as an API contract.** Perplexity went through its request logs and removed every source of prefix change it could find.
- **Append; do not edit in place.** Removing stale text from a system or user prompt looks tidy, but rewriting an early token invalidates everything after it. Today's models are good enough at temporal reasoning that appending a correction — this was true then, this is true now — beats an edit.
- **Set timers against the cache lifetime.** The harness's `poll_command` defaults to 240 seconds, so polls land just under five minutes: inside Claude's five-minute cache lifetime, GPT's thirty-minute one, and Perplexity's own in-house cache. Perplexity's illustrative 20-minute trace has three commands finishing at minutes 7, 14 and 20. A harness that waits for each command misses on all three; one that polls at minutes 4, 11 and 18 refreshes the prefix and hits on all three. The company notes, pointedly, that Claude Code's polling does not account for cache considerations and misses when an individual command runs past five minutes.

The mechanism is easy to confirm even without Perplexity's fleet. JP Caparas at Sulat ran two small tests on Claude Haiku 5.5 through the Messages API. Across six agent steps that each appended a roughly 5,000-token tool output, a context that only grew at the end read 74 percent of its input from cache (10,664 tokens at step two, 31,393 at step six). A second run rewrote the first tool output at every step — the way a harness does when it refreshes a timestamp or a status line near the top — and kept only the 5,549-token system prompt cached every step, rewriting up to 30,984 tokens at step six: 24 percent cache reads. In the clock test, a 6,633-token prompt called again after four minutes was read entirely from cache; called six minutes later, it was rebuilt from zero. That is synthetic text on one model and it confirms the mechanism, not Perplexity's hit rates. The direction is not in doubt.

## 5. Context is a view of state, not a log

Append forever and the fixed context window still arrives. Perplexity asks how to make the context keep up and answers: "we can't and we shouldn't." The context is a mutable view of the agent's state; the state — including full transcripts — lives in the environment. Compaction is just one opinionated way to mutate the view, and the harness has latitude over when and how to rebuild it.

In the new harness, preparing a view and injecting it are decoupled. At 70 percent of the compaction threshold, the harness snapshots the trajectory and starts a background summarizer. There is no bespoke compaction system prompt: compaction instructions are appended to a copy of the existing context so the summarizer reuses the cached prefix. The agent keeps working in the foreground. As soon as the summary is ready, the next model call switches to the summary plus the messages added since the snapshot; the agent waits only if it reaches the threshold before the summary is ready.

The reported live numbers: blocking time at each compaction threshold fell from 39 seconds to 2.2 seconds, cost per turn fell 4.4 percent, and on Claude Opus the average cost of a single compaction fell from 42 cents to 8 cents. For a task that crosses the threshold several times, that is the difference between a stall you notice and a line item you barely do.

Perplexity calls asynchronous compaction a stopgap and expects models eventually to manage their own context the way a program manages memory, pointing to recursive language models as an early proof of feasibility. That may be right, and it does not shrink the harness's job. As long as providers price a prefix cache, whoever composes the request has to keep the prefix stable.

## 6. The most expensive instruction is a thought

Asking a frontier model what to do next can cost far more than doing it. Perplexity separates a task's *action complexity* — how many operations it takes — from its *decision complexity* — how many real choices it involves — and observes that early agent architectures tied the consumption of intelligence to action complexity. Every tool call, every result, every event was a round trip to the model, as if a programmer had to personally handle every event that passed through the program they wrote. Now that models routinely program computers, the company wants model compute to scale with decisions instead.

There is a circularity: how do you know whether a matter deserves the model's attention without bringing it to the model first? Perplexity's answer is to ask the model one invocation earlier. Conditional logic is a promise about values you do not have yet, and in deciding when to loop, when to branch and when to return, the model is specifying the circumstances under which it wants control back. That makes control flow a wake-up contract. A loop returns early on the first failing check; the passing results before it never leave the runtime.

Why stop at the lifetime of a JavaScript program? A persistent agent can write its own event handlers — arranged to be invoked by a particular combination of events, or by the conspicuous absence of an event it expected. Perplexity says a growing share of Teammate execution results from precisely these triggers, and that Teammates can evolve those decision boundaries over time.

When the condition is easier to state in English than in code, the decision goes to a Decider model. Perplexity exposes decision models that read text and images and return typed, probabilistic answers instead of prose — the probability of yes for a statement, a distribution over choices, a score on a rubric, or matched spans. The harness code does the branching, and the frontier model never sees the loop unless the answer says it should. (Perplexity's public decider models are a 27B model at $0.02 per million input tokens and a 4B flash variant at $0.01.) The illustrated case: a loop over checks returns control at the first failing check — check four — and the three passing results before it never left the runtime, sparing three frontier calls.

Locality applies to decisions too: handing a decision to the agent that already holds the context, the tools and the accumulated state is usually cheaper than bringing another agent up to speed. In Perplexity's Hydra experiment, an agent was asked to divide work among peers; as teams grew, peers began coordinating smaller groups of peers and discovered that dividing up the work was itself a task that could be divided up.

"We suspect that deciding when, where, and how to expend intelligence will itself be among the most intellectually demanding tasks we delegate to models." If that is right, the frontier model's role in an agent is less like a worker and more like an interrupt handler: it runs when something has happened that only it can judge, then hands the machine back to the loop.

## 7. What the numbers do not prove

- **They are the vendor's own.** Every pass rate, cost, token and hit-rate figure above is Perplexity's measurement of Perplexity's harness, several published on launch day. The same-model Terminal-Bench comparison was run and published by Perplexity; it has not been independently reproduced. Sulat's cache test confirms the mechanism, not the magnitude.
- **The headline score is a tie, and it is expensive and slow.** Artificial Analysis rounds Perplexity CLI to 60 and calls it a tie with GitHub Copilot Fusion at 60: on Perplexity's own chart the gap is 0.1 point, 60.2 against 60.1. The same analysis measures $10.92 per task and 58.7 minutes per task for Perplexity CLI, against a median of $5.41 and 38.5 minutes; Copilot Fusion reaches the same score at $4.13 per task. Artificial Analysis calls Perplexity CLI notably slow, and the Claude Opus 5.5 critic alone accounts for about $2.79 of the $10.92. It also reminds readers that many people reach these agents through subscriptions rather than per-token pricing, which changes what cost per task means.
- **The score is a pair, not a harness.** The 60.2 comes from Gemini 4 Carbon writing code and Claude Opus 5.5 reviewing it; in their makers' own harnesses those models score 58 and 55. The index also averages three benchmarks of 322 tasks in all, and similar composites hide different shapes: Perplexity's FrontierCode-AA 2.0 score of 46.3 trails Claude Fable 5.2 in Claude Code (48.7), and its Terminal-Bench 4.1 score of 67.7 trails Copilot Fusion (71.2) on the official board.
- **Averages without a full baseline.** "Code Mode cut input tokens 21–29 percent and session cost 8–12 percent" is an A/B against a prior harness whose exact configuration is not described in detail. The gap between the token saving and the smaller cost saving is itself informative: fewer tokens do not turn into proportionally fewer dollars when the cached-versus-uncached mix and the model mix shift.
- **Some of the numbers are illustrations.** The 36,020-versus-19,950 token diagram labels its counts illustrative. The 37.3 and 39.3 percent efficiency gains assume a fixed 20× saving on cached input; other discount rates move the result.
- **Code Mode is not universally cheaper.** Anthropic's own evaluation found programmatic tool calling cost roughly 8 percent more on τ²-bench, where each turn makes one or two sequential calls, with no score change. The gains belong to fan-out, parallel lookups, large intermediate results and agentic search. "RISC is dominant" is a thesis about where frontier models are heading; it is not a measured law for every workload.
- **Cache discipline is provider-specific.** A 240-second poll is tuned to Claude's five-minute cache window; GPT's is thirty minutes; Perplexity runs its own cache. Prefix-stability rules harden a dependency on how each provider implements and prices caching. That contract can change.
- **A company with a product is selling a point of view.** Perplexity sells Perplexity for Engineering on Pro and Max plans in its Mac app and CLI. The essay is a real technical contribution and also positioning. Read the architecture; re-run the numbers.

## 8. What I would do on Monday

- **Instrument first, tune second.** Per model, track prefix-cache hit rate, tokens by category (evergreen prompt, tool schemas, skill catalog, tool results, compaction summaries), blocking time at each compaction, and the distribution of tool calls per model turn. A hit rate of 89 against 94 percent looks small and is worth about 37 to 39 percent of cache efficiency.
- **Delete the chainer tools.** If a tool exists only to call three other tools in sequence, remove it and give the model a code runtime over the primitives. Keep the remaining tools simple; persist generated operations as reusable code instead of growing the permanent tool list.
- **Store whole, show a slice.** Keep full tool outputs in the runtime; apply length limits at the context boundary, not at the storage boundary.
- **Index, don't list.** Put skills and tool definitions behind a small index and load a group only when a task needs it. A flat catalog is a tax paid every turn.
- **Append, never edit.** Never rewrite a timestamp or status line near the top of the prompt; post a correction later. Poll inside the provider's cache window and check every timer against its TTL.
- **Compact in the background at 70 percent, reusing the cached prefix.** Keep the full transcript in the environment; treat context as a view that can be rebuilt.
- **Make wake-ups contracts.** Return control on the condition the model wrote rather than on every event; register event handlers for persistent agents, including the event that failed to arrive; route fuzzy branches to a small decider model; keep decisions with the agent that has the context. Code first, small model second, frontier model last.
- **Evaluate like an adult.** Score per benchmark, report cost and wall-clock beside it, compare at the same model and effort, and reproduce vendor claims on your own workload before restructuring a harness around them.

## The takeaway

A processor optimization has to leave the output of the program unchanged. An intelligence architecture has no such obligation: change the tools an agent is offered or the state it can see, and you change the answer it reaches. That is the uncomfortable and useful part of Perplexity's essay. It takes the analogy with computing seriously enough to ask the four questions a machine designer would ask — what instructions, what memory hierarchy, what locality, what schedule — and then admits the objective function is ambiguous and there is no instructions-per-cycle to hill-climb.

The answers will not all survive the next model generation. Tool counts will change; compaction may move inside the model; the 240-second timer is a detail of this year's caching. The questions will survive. A harness is no longer glue between a model and an API. It is a machine, with an instruction set, a cache policy, a replacement policy and an interrupt contract — and, as Perplexity puts it, the architecture of an intelligent system is itself a determinant of its intelligence.

---

*Sources: [Perplexity Frontier Research, The emerging computer architecture of intelligence, Dec 17, 2026](https://www.perplexity.ai/hub/blog/intelligence-architecture) · [Perplexity, Introducing Perplexity for Engineering, Dec 17, 2026](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering) · [Artificial Analysis, Perplexity CLI ties GitHub Copilot Fusion to lead the Artificial Analysis Coding Agent Index at 60, by pairing Gemini 4 Carbon with a Claude Opus 5.5 "critic", Dec 17, 2026](https://artificialanalysis.ai/articles/perplexity-cli-ties-github-copilot-fusion-to-lead-the-coding-agent-index) · [Artificial Analysis, Perplexity CLI: Coding Agent Index Score, Performance & Price](https://artificialanalysis.ai/agents/coding-agents/perplexity-cli) · [Futurum, Perplexity's RISC-Inspired Harness Targets Enterprise Agentic Orchestration, Dec 19, 2026](https://futurumgroup.com/insights/perplexitys-risc-inspired-harness-targets-enterprise-agentic-orchestration/) · [Aman Anand, Perplexity Rebuilt Its Agent Harness Like a CPU. Here's the Architecture., DEV Community, Dec 18, 2026](https://dev.to/amananandrai/perplexity-rebuilt-its-agent-harness-like-a-cpu-heres-the-architecture-3h8d) · [JP Caparas, Inside Perplexity's new agent harness, Sulat, Dec 18, 2026](https://news.sulat.com/2026/12/18/perplexity-harness/) · [Cloudflare, Code Mode: give agents an entire API in 1,000 tokens, Feb 20, 2026](https://blog.cloudflare.com/code-mode-mcp/) · [Cloudflare Agents docs, Code Mode](https://developers.cloudflare.com/agents/tools/codemode/) · [Anthropic, Introducing advanced tool use for Claude, Nov 24, 2025](https://www.anthropic.com/research/advanced-tool-use) · [Anthropic docs, Programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) · [Anthropic docs, Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) · [Perplexity docs, Decisions](https://docs.perplexity.ai/docs/decisions/decisions) · [Patterson & Ditzel, The Case for the Reduced Instruction Set Computer (1980)](https://www.cs.utexas.edu/~fussell/courses/cs352h/papers/risc.pdf) · [Wulf & McKee, Hitting the Memory Wall: Implications of the Obvious (1995)](https://dl.acm.org/doi/10.1145/216585.216588) · [Terminal-Bench 4.1 leaderboard](https://www.tbench.ai/?version=4.1) · [OnlySOTA, Artificial Analysis Coding Agents snapshot, Dec 19, 2026](https://onlysota.ai/leaderboards/artificial-analysis-coding-agents)*

<!-- lang:ko -->

에이전트가 테스트 스위트를 시작한다. 명령 하나에 7분이 걸린다. 모델 제공자의 프롬프트 캐시는 5분 동안 아무 요청이 없으면 만료되므로, 결과가 돌아왔을 때 다음 추론 호출은 접두사 전체를 처음부터 다시 계산한다. 명령이 세 개라면 20분짜리 작업 하나가 같은 컨텍스트 값을 세 번 치른 셈이다. 모델은 실수하지 않았다. 타이머가 틀렸다.

대부분의 팀이 에이전트를 설계할 때 타이머를 생각하지는 않는다. 프롬프트 접두사의 캐시 라인 같은 정렬도, 컨텍스트 창의 교체 정책도, 어떤 이벤트가 과연 프런티어 모델의 주의를 받을 자격이 있는지도 생각하지 않는다. 그것은 컴퓨터 아키텍처의 질문이 한 계층 위로 올라온 것이고, 12월 17일 Perplexity Frontier Research는 바로 그 질문들이 이제 에이전트 엔지니어링의 질문이라고 주장하는 글을 냈다. 제목은 "The emerging computer architecture of intelligence"다. Perplexity for Engineering, 그리고 이제 Perplexity Computer·Teammates·자사 로컬 추론 제품을 돌리는, 바닥부터 다시 만든 Perplexity Harness와 같은 날 나왔다.

이 글의 명제는 한 문장이고, 하네스보다 크다. **지능 시스템의 아키텍처는 그 자체로 그 시스템의 지능을 결정하는 요인이다.** CPU 최적화는 프로그램의 출력을 보존해야 하지만, 하네스 변경은 그럴 필요가 없다. 에이전트에게 다른 도구 집합을 주거나 자기 상태에 대한 다른 시야를 주면, 다른 답에 도달할 수 있고, 이전에는 풀지 못했던 문제를 풀 수도 있다. Perplexity가 *아키텍처*라는 단어를 빌려 온 이유이고, 그 차용을 진지하게 볼 이유다.

## 1. Perplexity가 내놓은 것, 그리고 주장하는 것

Perplexity는 하네스를 Computer와 Teammates에서 로컬 추론까지 자사가 내놓는 모든 제품의 모델과 인프라를 조율하는 계층으로 설명한다. 제품마다 다른 발판을 두는 대신 이제 모든 곳에서 하나의 하네스를 돌리고, 코딩은 그 위의 하나의 표면이 된다. 재설계에는 여러 달이 걸렸다. 회사의 요약은 이렇다. 날것의 추론을 지속 가능한 경제적 가치로 바꾸는 일은 결국 모델 문제가 아니라 시스템 엔지니어링 문제다.

Perplexity가 보고한 숫자로 달라진 것은 다음과 같다.

| 달라진 것 | 이전 | 이후 |
| --- | --- | --- |
| Code Mode의 핵심 도구 집합 | 도구 42개 | 약 12개(Perplexity는 Claude Code를 54개로 본다) |
| 세션당 내장 스킬 카탈로그 중앙값 | 스킬 41개 | 스킬 15개 |
| 항상 상주하는 "상시" 컨텍스트 | — | 모든 모델 계열에서 10,000토큰 이상 감소 |
| Code Mode A/B | 이전 하네스 | 평균 입력 토큰 −21~29%, 세션 비용 −8~12%, 작업 만족도 상승 |
| 합성 | — | Code Mode 도구 실행의 67%가 한 단계에서 10개 이상 호출을 보낸 스텝에서 나옴 |
| 접두사 캐시 적중률, Claude | 90.9% | 94.8% |
| 접두사 캐시 적중률, GPT | 89.3% | 93.8% |
| 압축 임계값에 닿을 때마다의 차단 시간 | 39초 | 2.2초 |
| 턴당 비용 | — | −4.4% |
| Claude Opus 압축 1회 평균 비용 | 42센트 | 8센트 |

두 개의 벤치마크 결과가 대표 얼굴을 맡는다. Artificial Analysis의 Coding Agent Index v2.1에서 Perplexity의 코딩 CLI는 **60.2점**으로, 회사가 공개한 차트에서 1위에 올랐다. 추론 강도 high의 Gemini 4 Carbon이 코드를 쓰고 max의 Claude Opus 5.5가 비평가(critic)로서 코드를 검토하는 구성이다. 이 지수는 322개 과제에 걸친 세 벤치마크 — FrontierCode-AA 2.0(46.3), Terminal-Bench 4.1(67.7), SWE-Atlas-QnA-AA(66.7) — 를 평균한다. 같은 차트에서 GitHub Copilot의 Copilot Fusion은 60.1이다.

더 깔끔한 실험은 모델을 고정한다. Terminal-Bench 4.1에서 Perplexity Computer 안의 Claude Opus 5.5는 추론 강도 low·medium·high에서 각각 31%, 52%, 56%의 과제를 통과했고, Claude Code 안에서는 28%, 50%, 55%였다. high 추론에서 같은 모델의 과제당 비용은 정가 API 기준 Computer 안에서 3.04달러, Claude Code 안에서 4.31달러다. Claude로 돌린 전체 실행에서 Perplexity는 절감률을 28%로 잡는다. GPT-6.2 Astra와 Gemini 4 Neon은 각자의 자사 하네스와 2점 이내에 들었다. 회사의 해석은 이렇다. 하나의 범용 멀티모델 하네스가 한 모델, 한 영역에 맞춘 하네스와 겨룰 수 있다.

글의 나머지는 그 숫자들을 프로세서의 어휘로 설명한다. 명령어 집합, 메모리 계층, 지역성, 그리고 스케줄러다. 그 구조를 진지하게 읽는 것이 이 글에서 가장 쓸모 있는 부분이다.

## 2. 명령어 집합: RISC, 다시 돌아오다

1980년 David Patterson과 David Ditzel은 "The Case for the Reduced Instruction Set Computer"를 냈다. 그들의 관찰은 고객이 누구인가에 관한 것이었다. 프로그래밍이 기계어에서 고수준 언어로 옮겨 가면서, 프로세서가 어떤 명령어를 실행할지를 정하는 것은 사람이 아니라 컴파일러가 되었다. 손으로 쓴 프로그램을 위해 설계한 정교한 명령어는 더 이상 존재하지 않는 사용자를 위해 실리콘을 쓰는 일이었다. 명령어 집합은 작고 단순하게 두고, 컴파일러가 프로그램에 필요한 대로 명령어를 조합하게 두라고 그들은 주장했다. 그 후 수십 년은 RISC 쪽으로 흘렀다.

에이전트의 명령어 집합은 도구 목록이고, 거기서도 고객이 바뀌었다. 어떤 도구를 실행할지 정하는 것은 모델이다. 초기 하네스는 필요에 따라서, 그리고 관성에 따라서 CISC였다. 모델이 단순한 도구 세 개를 안정적으로 잇지 못했기에 엔지니어들은 워크플로 전체를 끝까지 수행하는 합성 도구를 썼다. 도구 호출 하나하나가 모델 추론을 거치는 왕복이었고, 결과는 값비싸고 한정된 컨텍스트에 실려 다음으로 넘어갔다. 목발은 합리적이었다. 그러나 낡았다. Perplexity의 평은 직설적이다. "모델에게 도구를 잔뜩 보여 주는 것은 성능을 떨어뜨리는 지름길인 경우가 많다."

두 번째 문제는 모델이 직접 코드를 쓰고 실행하게 하면서 풀렸다. 새 하네스에서는 대부분의 도구 호출이 모델이 작성한 JavaScript 프로그램이 고립된 런타임에서 실행되며 이뤄진다. 조건문, 반복문, 동시성 기본연산, 결합(join)을 모델이 쓴다. Cloudflare가 Code Mode라는 이름으로 내놓은 것 — 도구 두 개, `search()`와 `execute()`로 2,500개 엔드포인트짜리 API를 약 1,000토큰에 덮는 것, 엔드포인트마다 도구를 하나씩 노출할 때의 117만 토큰과 대비되는 것 — 과 같은 패턴이고, Anthropic이 programmatic tool calling으로 내놓은 것과도 같다. Anthropic의 숫자는 유용한 교차 검증이 된다. 복잡한 리서치 과제에서 평균 사용량은 43,588토큰에서 27,297토큰(37%)으로 줄었다. 도구 75개짜리 프로젝트 관리 벤치마크에서는 정확도 변화 없이 청구 입력 토큰이 약 38% 줄었다. 에이전틱 검색 벤치마크에서는 입력 토큰을 24% 덜 쓰면서 성능이 평균 11% 올랐다.

합성이 무엇을 바꾸는지 보여 주는 두 가지 예가 있다. 4,096개 후보 중 첫 번째 실패 빌드를 찾는 데는 테스트가 열두 번 필요하다. "첫 번째 실패 빌드를 찾아라"라는 합성 도구는 모델이 테스트를 하나씩 보내고 결과를 하나씩 읽어야 한다. 모델-런타임 핸드오프가 24번이다. 얇은 기본 연산 세 개 — 체크아웃, 컴파일, 테스트 실행 — 와 코드 런타임을 가진 모델은 이분 탐색을 프로그램 한 개로 쓴다. 도구 호출은 36번, 핸드오프는 2번이다. 두 번째 예는 패키지 마이그레이션 범위 정하기다. 옛 패키지를 import하는 서비스(58개), 매니페스트에 선언한 서비스(61개), 다른 의존성을 통해 여전히 끌어올 서비스(의존성 트리 100개). 한 방식은 날것의 219행을 모델 컨텍스트로 돌려보내 모델이 직접 결합하게 한다. 다른 방식은 세 질의를 병렬로 실행해 런타임 메모리에서 결합하고 몇 줄만 돌려준다. 이를테면 로깅 라이브러리 하나가 수십 개 서비스에 옛 버전을 끌어들이고 있다는 식이다. 모양만 본 스케치이고, Perplexity의 코드는 아니다.

```js
// 모델 턴 하나. 결합은 컨텍스트 창이 아니라 런타임 메모리에서 일어난다.
const [imports, manifests, graph] = await Promise.all([
  grep("http-kit"),
  readManifests("http-kit"),
  depGraph("http-kit"),
]);
// 간접 의존자는 직속 부모별로 묶고,
// 219행이 아니라 요약을 돌려준다
```

Code Mode만으로는 부족했다. 옛 도구 집합 위에 코드 런타임을 얹는 것만으로는 개선이 미미했다. Perplexity의 표현으로 "비대한 에이전트 도구 집합 위에 코드를 얹는다고 해서 AI 모델이 최적으로 실행되도록 해방되는 것은 아니다." 그래서 회사는 도구를 하나씩 삭제하며 매번 성능과 기능 회귀를 시험했고, Code Mode 안의 약 12개 핵심까지 줄였다. A/B 시험에서 평균 입력 토큰은 21~29% 줄고 세션 비용은 8~12% 낮아졌으며 작업 만족도는 올랐다. 합성이 일을 한 것이다. Code Mode 도구 실행의 67%가 한 단계에서 10개 이상의 호출을 보낸 스텝에서 나왔다.

모델이 컴파일러라면 인터페이스는 컴파일러에 맞아야 한다. 자유 형식 도구 호출에서 오류율이 한 자릿수 낮은 수준인 GPT 모델들은 프로그램 전체를 JSON 문자열로 이스케이프하지 않고 JavaScript를 그대로 낸다. 반대 방향도 있다. 일반 GLM 5.3은 장시간 실행되는 Code Mode 결과를 받아 오는 연산 `exec_wait` 호출의 78%를 실패했는데, 사후 학습을 거친 체크포인트는 그 실패율을 7.1%로 낮췄다. Perplexity의 결론은 "RISC가 현재와 미래 에이전트의 지배적 아키텍처 패턴"이라는 것이고, 다만 특화된 CISC류 연산도 플러그인으로, 그리고 점점 더 모델이 즉석에서 쓰고 재사용하도록 저장하는 코드로 자리를 지킨다고 덧붙인다. 스스로 진화하는 하네스다. "유연한 런타임을 만들고, 세상에 단순한 인터페이스를 제공하고, 나머지는 모델에게 맡겨라."

## 3. 메모리 장벽, 한 계층 위에서

1995년 Wulf와 McKee는 빠른 프로세서와 느린 메모리 사이의 간극을 *메모리 장벽*이라 불렀다. 에이전트 시스템에도 자기 버전의 장벽이 있다. 에이전트가 정보를 접근할 수 있게 만드는 일은 싸고, 모델이 그것을 읽거나 쓰게 하는 일은 엄청나게 비싸다.

에이전트에는 메모리 계층이 둘이다. 컨텍스트 창은 모델 옆에 있다. 최대 크기가 고정돼 있고, 쓸 때마다 최소 한 번의 추론 왕복이 들고, 읽을 때마다 키-값 캐싱을 거쳐 값을 치른다. 환경 — 샌드박스 파일, 데이터베이스, 검색 인덱스, API와 MCP 서버, 런타임 자체 메모리, 전체 대화 기록 — 은 사실상 무한하고 한 홉에서 여러 홉 떨어져 있다. (KV 캐시는 컨텍스트 창 옆에서 바뀌지 않은 접두사를 재사용할 뿐, 세 번째 계층이 아니다.) Perplexity의 세 원칙이 따라온다. **컨텍스트 창으로의 정보 로딩을 미뤄라. 계산적·시간적 지역성을 극대화하라. 컨텍스트를 상태의 가변적인 뷰로 다뤄라.**

첫째 원칙은 스킬 카탈로그에서 드러난다. 옛 하네스는 모든 스킬을 모델에게 동등하게 보여 줬고, 내장 스킬 이름과 설명만으로 한 세션에서 20,000토큰을 넘을 수 있었다. 대부분은 그 세션에서 한 번도 쓰이지 않았다. 새 하네스는 계층적 스킬을 일급 기본요소로 만든다. 세션당 카탈로그 중앙값은 내장 스킬 41개에서 15개로 줄었다. Perplexity 플랫폼을 다루는 스킬 여덟 개는 매번 1,000토큰 넘게 상주했고 호출되는 세션은 1%가 안 됐는데, 이제 하나의 `perplexity-catalog` 그룹으로 묶여 필요할 때만 각 기능이 재귀적으로 로드된다. 이미지 생성·편집 스킬도 같은 방식으로 재구성됐다. Code Mode가 두 번째 절감을 보탠다. 도구 스키마가 세션 내내 컨텍스트에 앉아 있지 않고, 모델이 프로그래머가 REPL을 더듬듯 런타임을 살펴보고 필요한 만큼만 세부를 찾아본다. 합쳐서 모든 모델 계열에서 항상 상주하는 컨텍스트가 10,000토큰 넘게 줄었다. Perplexity 한 과제의 도식은 예시용 토큰 수로 옛 하네스 36,020토큰, 새 하네스 19,950토큰을 제시하고, 로드됐지만 안 쓰인 토큰은 23,220에서 7,350으로 줄었다고 보여 준다. 글은 그 숫자들을 예시용이라고 밝혀 둔다.

Anthropic은 도구 검색 도구(tool search tool)로 같은 지레를 반대편에서 당겼다. MCP 서버 다섯 개(GitHub, Slack, Sentry, Grafana, Splunk)를 붙이면 일을 시작하기도 전에 도구 정의만 약 55,000토큰을 쓸 수 있는데, 요청에 필요한 도구 3~5개만 불러오는 온디맨드 방식은 정의 토큰을 85% 넘게 줄인다. Anthropic 문서는 또한 쓸 수 있는 도구가 30~50개를 넘으면 도구 선택 정확도가 떨어지기 시작한다고 적는다. 도구와 스킬은 같은 계층의 두 층이고, 같은 처방을 원한다. 맨 위에는 인덱스, 본문은 필요할 때.

둘째 원칙은 데이터 가까이로 계산을 옮기는 것이다. Code Mode로의 디스패치 하나하나는 모델에서 샌드박스 파일 옆에 앉은 결정적 JavaScript 런타임으로 위임하는 일이다. 샌드박스 데이터 접근은 마이크로초, 원격 데이터는 밀리초 단위이고, 이는 초 단위 시간 대비다. 중간값은 컨텍스트 창 대신 RAM을 지난다. 직관에 어긋나는 부분은 최적화를 되돌린 일이었다. 옛 하네스는 도구 출력마다 엄격한 길이 제한을 걸고 날것의 출력을 다시 불러오는 검색 도구를 덧붙였다. 모든 바이트가 컨텍스트에 들어갔을 때는 합리적인 선택이었다. Code Mode에서는 런타임이 충분히 다룰 수 있는 데이터를 잘라 버려 파싱 오류와 이를 고치는 추가 왕복을 불렀다. 이제 출력은 런타임 메모리에 통째로 저장되고, 길이 제한은 모델이 값을 컨텍스트로 읽어 들일 때만 적용된다. 절단은 저장 정책이 아니라 컨텍스트 경계 정책이다. 한 계층이 두 일을 하면 놓치기 쉬운 구분이다.

## 4. 전선 위의 지역성: 접두사 캐시

프로그램이 같은 데이터를 자주 다시 쓰듯, 에이전트는 자기 프롬프트를 다시 쓴다. 한 추론 호출의 입력은 보통 다음 호출 입력의 접두사다. 제공자는 그 접두사의 계산을 캐시하고 캐시된 입력 토큰을 정가에서 10배에서 40배까지 할인한다. Perplexity는 자사 배포에서 그보다 더 나온다고 말한다. 선도적인 오픈 가중치 아키텍처에서 접두사 캐시로 1메가바이트를 가져오면 약 10조 번의 부동소수점 연산을 아끼는 셈이라고 한다. 그리고 불편한 관찰이 뒤따른다. 접두사 안정성 위반은 가장 널리 쓰이는 에이전트 하네스에서도 흔하고, 모델의 능력을 바꾸지 않으니 대개 사소한 결함으로 넘긴다.

사소하지 않다. 적중률 `h`와 적중 1회당 절감 배수 `s`에 대한 암달의 법칙은 이렇다.

```
E = 1 / ((1 - h) + h / s)
```

`s`가 크면 `E`는 거의 `1 / (1 - h)`이고, 곡선은 위쪽에서 가장 가파르다. `s`를 20배로 고정하면 Perplexity가 측정한 적중률 개선은 이렇게 환산된다.

| 모델 | 적중률 이전 → 이후 | 20배 캐시 기준 효율 | 증가 |
| --- | --- | --- | --- |
| Claude | 90.9% → 94.8% | 7.33배 → 10.06배 | +37.3% |
| GPT | 89.3% → 93.8% | 6.59배 → 9.18배 | +39.3% |

회사는 전 모델 계열에서 캐싱의 효율 이득이 35% 넘게 올랐고, 장기 세션과 Teammates는 적중률이 90%대 후반에 이른다고 보고한다.

여기까지 오게 한 수정은 셋이다.

- **접두사 안정성을 API 계약으로 다룬다.** Perplexity는 요청 로그를 훑어 접두사를 바꾸는 원인을 찾을 수 있는 대로 모두 없앴다.
- **덧붙이고, 제자리에서 고치지 않는다.** 시스템 프롬프트나 사용자 프롬프트에서 낡은 문장을 지우면 깔끔해 보이지만, 앞쪽 토큰 하나를 고치면 그 뒤 전부가 무효가 된다. 오늘의 모델은 시간 추론을 잘해서, "그때는 참이었고 지금은 이것이 참이다"라는 정정을 뒤에 덧붙이는 쪽이 편집보다 낫다.
- **타이머를 캐시 수명에 맞춘다.** 하네스의 `poll_command`는 기본 240초라서, 폴링 요청이 5분을 살짝 밑돌 때 들어간다. Claude의 5분 캐시 수명, GPT의 30분 수명, Perplexity 자체 캐시 안이다. Perplexity의 예시용 20분 타임라인에서 명령 셋은 7분, 14분, 20분에 끝난다. 각 명령이 끝날 때까지 기다리는 하네스는 세 번 모두 캐시를 놓치고, 4분, 11분, 18분에 폴링하는 하네스는 접두사를 갱신해 세 번 모두 적중한다. 회사는 Claude Code의 폴링이 캐시를 고려하지 않아 명령 하나가 5분을 넘기면 놓친다고, 꽤 직접적으로 지적한다.

기제 자체는 Perplexity의 함대 없이도 확인하기 쉽다. Sulat의 JP Caparas는 Claude Haiku 5.5를 Messages API로 두 가지 작은 시험에 넣었다. 약 5,000토큰짜리 도구 출력을 단계마다 덧붙이는 여섯 스텝에서, 뒤에만 자라는 컨텍스트는 입력의 74%를 캐시에서 읽었다(2단계 10,664토큰, 6단계 31,393토큰). 매 단계 첫 번째 도구 출력을 다시 쓰는 실행 — 하네스가 맨 위의 타임스탬프나 상태 줄을 갱신할 때처럼 — 은 매번 5,549토큰짜리 시스템 프롬프트만 캐시에 남기고 6단계에서 30,984토큰까지 다시 썼다. 캐시 읽기는 24%였다. 시계 시험에서는 6,633토큰 프롬프트를 4분 뒤에 다시 부르면 전부 캐시에서 읽었고, 6분 뒤에 부르면 하나도 읽지 못하고 6,633토큰을 다시 썼다. 한 모델에 합성 텍스트를 쓴 시험이고 Perplexity의 적중률을 재현한 것은 아니지만, 기제는 확인해 준다. 방향은 의심할 여지가 없다.

## 5. 컨텍스트는 로그가 아니라 상태의 뷰다

계속 덧붙이다 보면 고정 크기 컨텍스트 창이라는 벽에 결국 닿는다. Perplexity는 컨텍스트가 따라잡도록 어떻게 하느냐는 질문에 "그럴 수 없고, 그래서도 안 된다"고 답한다. 컨텍스트는 에이전트 상태의 가변적인 뷰이고, 상태 — 전체 대화 기록을 포함해 — 는 환경에 산다. 압축은 그 뷰를 바꾸는 여러 독단적 방법 중 하나일 뿐이고, 하네스는 언제 어떻게 뷰를 다시 세울지에 폭넓은 재량을 가진다.

새 하네스는 뷰를 준비하는 일과 들이는 일을 분리한다. 압축 임계값의 70%에 도달하면 하네스는 궤적을 스냅숏하고 백그라운드 요약기를 띄운다. 압축 전용 시스템 프롬프트는 쓰지 않는다. 기존 컨텍스트의 사본 끝에 압축 지시를 덧붙여, 요약기가 캐시된 접두사를 재사용하게 한다. 그동안 에이전트는 포그라운드에서 계속 일한다. 요약이 준비되는 대로 다음 모델 호출이 요약본과 스냅숏 이후 추가된 메시지로 갈아탄다. 요약이 준비되기 전에 임계값에 먼저 닿을 때만 에이전트가 기다린다.

보고된 실측 숫자는 이렇다. 압축 임계값에 닿을 때의 차단 시간이 39초에서 2.2초로 줄었고, 턴당 비용이 4.4% 줄었고, Claude Opus에서는 압축 1회 평균 비용이 42센트에서 8센트로 줄었다. 임계값을 여러 번 넘는 작업에서는 눈에 띄는 멈춤과 거의 못 느끼는 비용 항목의 차이다.

Perplexity는 비동기 압축을 임시방편이라 부르며, 머지않아 모델이 프로그램이 메모리를 다루듯 자기 컨텍스트를 직접 다루게 될 것으로 보고 재귀 언어 모델(recursive language model)을 초기 실증으로 든다. 맞을 수 있다. 그래도 하네스의 일이 줄지는 않는다. 제공자가 접두사 캐시 값을 매기는 한, 요청을 조립하는 쪽이 누구든 접두사는 안정적으로 유지돼야 한다.

## 6. 가장 비싼 명령어는 생각이다

다음에 무엇을 할지 프런티어 모델에게 묻는 일은 실제로 하는 일보다 훨씬 비쌀 수 있다. Perplexity는 과제의 *행동 복잡도*(연산이 몇 개 필요한가)와 *결정 복잡도*(진짜 선택이 몇 개인가)를 나누고, 초기 에이전트 아키텍처가 지능의 소비를 행동 복잡도에 묶어 놓았다고 지적한다. 도구 호출 하나하나, 결과 하나하나, 이벤트 하나하나가 모델 왕복이었다. 마치 프로그래머가 자기가 쓴 프로그램을 지나가는 모든 이벤트를 직접 처리해야 하는 것처럼. 모델이 컴퓨터를 프로그래밍하는 것이 당연해진 지금, 회사는 모델 계산이 행동이 아니라 결정에 비례하기를 원한다.

순환 논리가 있다. 모델에게 가져가기 전에 그것이 모델의 주의를 받을 일인지 어떻게 아는가. Perplexity의 답은 모델에게 한 번 더 이르게 묻는 것이다. 조건 논리는 아직 모르는 값에 대한 약속이고, 모델은 언제 반복하고 언제 분기하고 언제 반환할지 정하면서 자신이 언제 계산의 제어권을 되찾고 싶은지의 조건을 명시하고 있다. 제어 흐름은 깨우기 계약이 된다. 반복문은 첫 번째 실패 검사에서 일찍 반환하고, 그 전까지 통과한 결과들은 런타임을 떠나지 않는다.

왜 JavaScript 프로그램의 수명에서 멈추겠는가. 지속형 에이전트는 자기 이벤트 핸들러를 쓸 수 있다. 특정한 이벤트 조합으로 불리게 하거나, 기대했던 이벤트가 눈에 띄게 일어나지 않았을 때 불리게 할 수 있다. Perplexity는 Teammate 실행 중 점점 더 많은 비중이 바로 이런 트리거에서 나오며, Teammates가 그 결정 경계를 시간에 따라 진화시킬 수 있다고 말한다.

조건이 코드보다 영어로 표현하기 쉬울 때는 결정이 Decider 모델로 간다. Perplexity는 텍스트와 이미지를 읽고 산문 대신 형식화된 확률적 답을 돌려주는 결정 모델을 쓴다. 명제에 대한 '예'의 확률, 선택지에 대한 분포, 루브릭의 점수, 일치하는 구절의 위치 같은 것들이다. 분기는 하네스 코드가 하고, 답이 그리라고 할 때가 아니면 프런티어 모델은 루프를 보지 못한다. (Perplexity의 공개 결정 모델은 백만 입력 토큰당 0.02달러의 27B 모델과 0.01달러의 4B 플래시 변형이다.) 예시로 든 경우는 이렇다. 검사들을 도는 반복문이 네 번째, 첫 실패에서 제어를 돌려주고, 그 전의 통과 결과 세 개는 런타임을 떠나지 않아 프런티어 호출 세 번을 아낀다.

지역성은 결정에도 적용된다. 컨텍스트, 도구, 쌓아 온 상태를 이미 가진 에이전트에게 결정을 맡기는 편이 다른 에이전트에게 상황을 설명하는 것보다 대개 싸다. Perplexity의 Hydra 실험에서 한 에이전트에게 동료들 사이로 일을 나누라고 했더니, 팀이 커지자 동료들이 더 작은 동료 그룹을 조율하기 시작했고, 일을 나누는 일 자체가 나눌 수 있는 과제라는 것을 발견했다.

"우리는 언제, 어디에, 어떻게 지능을 쓰는지 정하는 일 자체가 모델에게 위임하는 가장 지적으로 까다로운 과제 중 하나가 될 것으로 본다." 그 말이 맞다면, 에이전트 안에서 프런티어 모델의 역할은 일꾼이라기보다 인터럽트 핸들러에 가깝다. 그것만이 판단할 수 있는 일이 일어났을 때 실행되고, 그다음에는 기계를 루프에 돌려준다.

## 7. 숫자가 증명하지 않는 것

- **모두 벤더 자신의 측정이다.** 위의 통과율, 비용, 토큰, 적중률은 전부 Perplexity가 Perplexity의 하네스를 잰 것이고, 여럿은 출시일에 나왔다. 같은 모델 Terminal-Bench 비교도 Perplexity가 돌려 공개한 것이며, 아직 독립적으로 재현되지 않았다. Sulat의 캐시 시험은 기제를 확인했을 뿐 규모를 확인한 것은 아니다.
- **대표 점수는 동률이고, 비싸고 느리다.** Artificial Analysis는 Perplexity CLI를 60으로 반올림해 GitHub Copilot Fusion과 60 동률이라고 부른다. Perplexity 자체 차트에서 차이는 0.1점, 60.2 대 60.1이다. 같은 분석에서 Perplexity CLI는 과제당 10.92달러, 과제당 58.7분으로, 중앙값 5.41달러와 38.5분을 넘는다. Copilot Fusion은 같은 점수를 과제당 4.13달러에 낸다. Artificial Analysis는 Perplexity CLI를 눈에 띄게 느리다고 평하고, Claude Opus 5.5 비평가가 10.92달러 중 약 2.79달러를 차지한다고 적는다. 또 많은 사람이 이런 에이전트를 토큰당 가격이 아니라 구독으로 쓴다는 점도 덧붙이는데, 그러면 '과제당 비용'의 의미가 달라진다.
- **점수는 하네스 하나가 아니라 한 쌍의 것이다.** 60.2는 Gemini 4 Carbon이 코드를 쓰고 Claude Opus 5.5가 검토한 결과다. 각자 제작사의 하네스에서 그 모델들의 점수는 58과 55다. 지수는 또한 322개 과제에 걸친 세 벤치마크를 평균하는데, 비슷한 합계는 서로 다른 모양을 감춘다. Perplexity의 FrontierCode-AA 2.0 점수 46.3은 Claude Code의 Claude Fable 5.2(48.7)에 뒤지고, Terminal-Bench 4.1 점수 67.7은 공식 보드에서 Copilot Fusion(71.2)에 뒤진다.
- **전체 기준선이 없는 평균.** "Code Mode가 입력 토큰을 21~29%, 세션 비용을 8~12% 줄였다"는 이전 하네스와의 A/B인데, 그 이전 구성이 자세히 설명되지는 않았다. 토큰 절감 폭과 더 작은 비용 절감 폭 사이의 간격 자체가 정보를 준다. 캐시된 입력과 캐시되지 않은 입력의 비중, 모델 구성이 달라지면 토큰이 줄어든 만큼 비례해 달러가 줄지는 않는다.
- **숫자 일부는 예시다.** 36,020 대 19,950 토큰 도식은 숫자가 예시용이라고 밝혀 둔다. 37.3%, 39.3% 효율 증가는 캐시 입력 할인을 20배로 고정한 가정이다. 할인율이 다르면 결과도 움직인다.
- **Code Mode가 항상 싼 것은 아니다.** Anthropic 자체 평가에서는 programmatic tool calling이 τ²-bench에서 약 8% 더 비쌌다. 매 턴 한두 개의 순차 호출을 하는 과제이고 점수 변화는 없었다. 이득은 팬아웃, 병렬 조회, 큰 중간 결과, 에이전틱 검색에 속한다. "RISC가 지배적"이라는 것은 프런티어 모델이 가는 방향에 대한 주장이지, 모든 워크로드에 대해 측정된 법칙이 아니다.
- **캐시 규율은 제공자 의존적이다.** 240초 폴링은 Claude의 5분 캐시 창에 맞춘 것이다. GPT는 30분이고, Perplexity는 자체 캐시를 쓴다. 접두사 안정성 규칙은 제공자가 캐시를 구현하고 가격을 매기는 방식에 대한 의존을 굳힌다. 그 계약은 바뀔 수 있다.
- **제품을 팔 회사는 관점을 판다.** Perplexity는 Perplexity for Engineering을 Pro·Max 요금제의 Mac 앱과 CLI로 판다. 이 글은 실제 기술 기여이자 포지셔닝이다. 아키텍처를 읽고, 숫자는 직접 다시 돌려 보라.

## 8. 월요일에 내가 할 일

- **먼저 계측하고, 나중에 조율한다.** 모델별로 접두사 캐시 적중률, 범주별 토큰(상시 프롬프트, 도구 스키마, 스킬 카탈로그, 도구 결과, 압축 요약), 압축 때의 차단 시간, 모델 턴당 도구 호출 수 분포를 기록한다. 적중률 89%와 94%는 작아 보이지만 캐시 효율의 약 37~39%에 해당한다.
- **연결 도구를 지운다.** 다른 도구 셋을 순서대로 부르기만 하는 도구가 있으면 없애고, 기본 연산 위에 코드 런타임을 모델에게 준다. 남은 도구는 단순하게 유지하고, 생성된 연산은 상시 도구 목록을 늘리는 대신 재사용 가능한 코드로 저장한다.
- **통째로 저장하고, 조각만 보여 준다.** 전체 도구 출력은 런타임에 두고, 길이 제한은 저장 경계가 아니라 컨텍스트 경계에 건다.
- **나열하지 말고 인덱스를 만든다.** 스킬과 도구 정의를 작은 인덱스 뒤에 두고, 과제가 필요로 할 때만 그룹을 불러온다. 평평한 카탈로그는 매 턴 내는 세금이다.
- **덧붙이고, 절대 고치지 않는다.** 프롬프트 맨 위의 타임스탬프나 상태 줄을 다시 쓰지 말고 정정을 뒤에 단다. 제공자의 캐시 창 안에서 폴링하고, 모든 타이머를 TTL에 맞춰 점검한다.
- **70%에서 백그라운드로 압축하고, 캐시된 접두사를 재사용한다.** 전체 기록은 환경에 두고, 컨텍스트는 다시 세울 수 있는 뷰로 다룬다.
- **깨우기를 계약으로 만든다.** 모든 이벤트가 아니라 모델이 쓴 조건에서 제어를 돌려주고, 지속형 에이전트에는 이벤트 핸들러를 등록하며(일어나지 않은 이벤트까지), 애매한 분기는 작은 결정 모델로 보내고, 결정은 컨텍스트를 가진 에이전트 곁에 둔다. 코드 먼저, 작은 모델 다음, 프런티어 모델은 마지막.
- **어른처럼 평가한다.** 벤치마크별로 점수를 내고 비용과 소요 시간을 옆에 적고, 같은 모델·같은 추론 강도에서 비교하고, 벤더의 주장을 자기 워크로드에서 재현한 뒤에 하네스를 바꾼다.

## 정리

프로세서 최적화는 프로그램의 출력을 바꾸지 않아야 한다. 지능 아키텍처에는 그런 의무가 없다. 에이전트에게 주는 도구나 에이전트가 볼 수 있는 상태를 바꾸면, 에이전트가 도달하는 답이 바뀐다. 그것이 Perplexity 글의 불편하고 유용한 지점이다. 이 글은 컴퓨팅과의 유추를 충분히 진지하게 받아들여, 기계 설계자가 물었을 네 가지 질문 — 어떤 명령어인가, 어떤 메모리 계층인가, 어떤 지역성인가, 어떤 스케줄인가 — 을 던지고, 그다음에는 목적 함수가 모호하고 올라탈 instructions-per-cycle 같은 지표도 없다고 인정한다.

답이 모두 다음 모델 세대에서 살아남지는 않을 것이다. 도구 수는 바뀔 것이고, 압축은 모델 안으로 들어갈 수 있고, 240초 타이머는 올해 캐싱의 세부 사항이다. 질문은 살아남는다. 하네스는 더 이상 모델과 API 사이의 접착제가 아니다. 명령어 집합, 캐시 정책, 교체 정책, 인터럽트 계약을 가진 기계다. 그리고 Perplexity가 말했듯, 지능 시스템의 아키텍처는 그 자체로 그 시스템의 지능을 결정하는 요인이다.

---

*출처: [Perplexity Frontier Research, The emerging computer architecture of intelligence, 12월 17일](https://www.perplexity.ai/hub/blog/intelligence-architecture) · [Perplexity, Introducing Perplexity for Engineering, 12월 17일](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering) · [Artificial Analysis, Perplexity CLI ties GitHub Copilot Fusion to lead the Artificial Analysis Coding Agent Index at 60, by pairing Gemini 4 Carbon with a Claude Opus 5.5 "critic", 12월 17일](https://artificialanalysis.ai/articles/perplexity-cli-ties-github-copilot-fusion-to-lead-the-coding-agent-index) · [Artificial Analysis, Perplexity CLI: Coding Agent Index Score, Performance & Price](https://artificialanalysis.ai/agents/coding-agents/perplexity-cli) · [Futurum, Perplexity's RISC-Inspired Harness Targets Enterprise Agentic Orchestration, 12월 19일](https://futurumgroup.com/insights/perplexitys-risc-inspired-harness-targets-enterprise-agentic-orchestration/) · [Aman Anand, Perplexity Rebuilt Its Agent Harness Like a CPU. Here's the Architecture., DEV Community, 12월 18일](https://dev.to/amananandrai/perplexity-rebuilt-its-agent-harness-like-a-cpu-heres-the-architecture-3h8d) · [JP Caparas, Inside Perplexity's new agent harness, Sulat, 12월 18일](https://news.sulat.com/2026/12/18/perplexity-harness/) · [Cloudflare, Code Mode: give agents an entire API in 1,000 tokens, 2월 20일](https://blog.cloudflare.com/code-mode-mcp/) · [Cloudflare Agents 문서, Code Mode](https://developers.cloudflare.com/agents/tools/codemode/) · [Anthropic, Introducing advanced tool use for Claude, 2025년 11월 24일](https://www.anthropic.com/research/advanced-tool-use) · [Anthropic 문서, Programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) · [Anthropic 문서, Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) · [Perplexity 문서, Decisions](https://docs.perplexity.ai/docs/decisions/decisions) · [Patterson & Ditzel, The Case for the Reduced Instruction Set Computer (1980)](https://www.cs.utexas.edu/~fussell/courses/cs352h/papers/risc.pdf) · [Wulf & McKee, Hitting the Memory Wall: Implications of the Obvious (1995)](https://dl.acm.org/doi/10.1145/216585.216588) · [Terminal-Bench 4.1 리더보드](https://www.tbench.ai/?version=4.1) · [OnlySOTA, Artificial Analysis Coding Agents 스냅숏, 12월 19일](https://onlysota.ai/leaderboards/artificial-analysis-coding-agents)*
