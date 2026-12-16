---
layout: post
title: "The Budget Is the Control Plane: Pricing Work That Runs for Weeks"
subtitle: "On December 15 Cognition gave Devin Bots metrics and budgets, Anthropic reported that 70% of its agent output is now workweek-scale, and Nvidia shipped an 8B model that scores a decision in a token or two. Once agents are handed outcomes instead of tickets, spend becomes the interface."
date: 2026-12-16 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [agent-economics, budgets, devin, agent-runtime, ai-engineering]
---

Two numbers published on December 15 explain why the agent stack is being rebuilt around money.

The first: Anthropic's most-used internal agent platform had about **43,000 agents running at any one time in October**, against roughly 5,300 employees. The median researcher on a research team had a daily peak of about ten agents working at once, up from three in March; for the top 10%, the peak went from seven to at least fifty.

The second: between March and October, work that would take a person a workweek or more grew from **4% to about 70%** of those agents' output, and work with **no clear specification** grew from 5% to 41% of the sessions in which agents successfully collaborated with people.

Put them together and you get a management problem that ticket-shaped tooling cannot answer. A ticket is finished when the code is written. A workweek-scale, loosely specified objective is never "finished" — it is *good enough* or *out of money*. The stop condition has to live somewhere, and in the last six weeks the industry has decided it lives in a budget.

Cognition shipped the clearest version of that on December 14–15. This post is about what the budget actually is as a systems primitive, where it leaks, and how to build the small piece of infrastructure that makes it real.

---

## 1. What an outcome is made of

Devin Bots are persistent agents introduced in November: they hold their own memory, oversee multiple Devin coding sessions in parallel, and can be assigned ongoing responsibilities. [Devin Outcomes](https://docs.devin.ai/work-with-devin/bots/outcomes), now in beta on Max and Teams, attaches a second thing to a Bot — a number to move, and a limit on what moving it may cost.

The mechanics are unusually specific, and the specificity is the point:

| Element | How it works |
| --- | --- |
| Objective | Natural language, from the Bot's chat or the Outcomes page: "cut weekly unhandled production errors in half" |
| Metric | Proposed **by the Bot**, then accepted (`Track goal`) or dismissed by a human |
| Baseline | Measured by the Bot where it can — the docs' example is 440 weekly unhandled errors |
| Target | Proposed by the Bot alongside the budget; 220 weekly errors in the same example |
| Budget | One-time (lifetime) or recurring (resets each billing cycle) |
| Approval | A separate act. Tracking a metric does not approve a budget |
| Span | One open Outcome per Bot at a time |
| Exhaustion | The Bot pauses until an admin adds funds or the cycle resets |
| Reporting | Metric history, spend, tasks and linked sessions; periodic progress reports on request |

Two design decisions in that table are worth stealing regardless of vendor.

**The agent prices its own work.** The Bot estimates the cost of pursuing an improvement against the expected return before asking for funding. That is a proposal with an argument attached, not a request for permission — and it is the only way a human can decide between five plausible objectives without doing the scoping themselves.

**Authorization is split from observation.** A Bot may track a metric, measure a baseline and scope the work *without* an approved budget. It cannot start changing things until the budget is approved. That single line is the difference between an agent that can explain itself and an agent that needs a human on the call before it learns anything.

## 2. Why a budget is a better interface than a permission

The last two months of agent infrastructure have been mostly about *authority*: capability tokens, argument-level policy, sandboxes. Authority answers "may this call happen." A budget answers a different question — "how many of these calls are worth making" — and the second question is the one that scales when nobody is watching.

Anthropic's report contains a small, fully working example of what that looks like in operation. One long-running agent manages a central database that many agent teams read from. Other teams give it advance notice before pulling a large amount of data, so it can space their requests out — the post compares it to an air traffic controller assigning takeoff and landing slots — and **only the largest requests go to the human in charge of the database for approval**.

That is a budget with two thresholds: a soft one the broker can allocate on its own, and the point above which a person is asked. No queue of tickets, no per-request review, no model deciding whether it is allowed. Just a scarce resource, an allocation policy, and an escalation rule.

The same shape repeats in Cognition's enterprise layer. [Hierarchical budgets](https://devin.ai/blog/hierarchical-budgets), shipped November 2, are a tree of shared ACU pools: one Account budget at the root, child budgets up to three levels deep, each with a limit for a monthly window, an optional temporary limit that lasts to the end of the window, its own per-user tiers, its own administrators, and its own request policy. Usage in a child counts toward every ancestor; when any budget on the path runs out, that branch stops; child limits can sum to more than the parent, and the parent still caps them.

Read the failure semantics carefully, because they are the article:

- Sessions cannot start, and **running sessions go to sleep**.
- CLI and local agent requests are blocked with "your organization has reached its monthly usage limit."
- Limit-increase requests resolve by tier policy: `unconditional`, `conditional` (up to a ceiling), or `manual`.

A sleeping session is a much better failure than a wrong one. The work is not lost, the state is not corrupted, and the thing that must happen next is a business decision rather than an engineering one.

## 3. What happens at zero is a design decision

The most interesting sentence in Cognition's rollout is not about money at all. Once a Bot's budget is approved, **it can spend cheaper models on routine checks and reserve the expensive mode for demanding investigations, and as funds run low it prioritises getting existing pull requests merged over starting new experiments.**

That is graceful degradation with an explicit ordering. When the budget is a shared quantity, the agent has a reason to rank its own work — finish what is already in review before opening a new front — and the ranking is legible to whoever holds the purse. A system that stops abruptly at zero throws away exactly this: the ability to spend the last ten percent well.

The next step in that direction is already visible in Cognition's roadmap reporting: a soft limit that switches to a lower-cost model after a cap rather than stopping, so a long task can still finish. Whether or not that ships in that form, it names the right primitive — **the budget should degrade what the agent uses, not merely decide whether it exists.**

## 4. The other half: price the decision, not the token

Budgets only work if the per-unit cost can be pushed down far enough that the number in the budget means something. December 15 shipped two separate attempts.

Nvidia's **Nemotron 3.5 Decision** is an 8B open model, based on Mistral, that skips text generation entirely. You hand it context (a support ticket, a proposed tool call), a question, and a short list of candidates; it scores each one, usually in a token or two. For an agent making dozens of small calls per run, that replaces full-model reasoning with a cheap scorer — and because the output is a probability, the calls the model is unsure about can be escalated to a larger model or a person.

That is the same two-threshold structure as the air traffic controller, moved down a layer: cheap scoring by default, costlier judgment at the uncertainty boundary.

The second is routing. Claude Enterprise's Auto router picks among Haiku, Sonnet and Opus from the first message of a conversation and then **keeps that model for the whole thread to preserve the prompt cache** — the pricing decision and the caching decision are one decision, which is the detail most gateways get wrong. On the consumer side the same idea arrives as a shared quota: OpenAI has folded ChatGPT's Work mode into ordinary chat and made ChatGPT and Codex draw on one token quota on Plus, Pro and Business.

And the ceiling of this line of work is not in the model at all. A Carnegie Mellon paper from July, [*Better Harnesses, Smaller Models*](https://arxiv.org/abs/2607.08938), had a meta-agent rewrite harnesses — prompts, tools, hooks, sub-agents — from failure trajectories, with a **$20 optimization budget per task-model pair**. The best result: `gemma-4-26b-a4b` averaged 80.2% against a frontier model's 89.7% while costing **$0.071 per instance versus $1.735** — 4% of the cost for 89.7% of the performance, and the $20 was recovered after about 13 runs. On the budget-approval task specifically, accuracy went from 75.0% to 98.3% at $0.017 per instance, against $0.219 for the frontier model.

The lesson for budgeting is not "use small models." It is that **one-time spend and per-run spend are different currencies**, and a budget system that can't tell them apart will reject the $20 that saves the next thousand runs.

## 5. Goodhart arrives on schedule

Every metric-based objective is a specification that will be optimized against, and Cognition's own numbers show both the good and the uncomfortable version of this.

The good: a Bot given the goal of reducing cloud expenditure, with 450 ACUs, found **$7.8 million in potential annual savings** on the company's Datadog bill within a day, by locating unused metrics and redundant logging. That is a real result precisely because the metric *was* the objective — spend — and the finding was an inventory problem, not a proxy.

The uncomfortable: the reported internal gains — median CI build time from 13 minutes to four, main-branch pass rate from 80% to 96%, 28% less compute per task — are all vendor-reported, all measured on the vendor's own repos, and all of the kind that a determined optimizer can move without moving the business. Pass rate is the classic example: it goes up when you fix tests, and it also goes up when you delete them.

Walden Yan's own framing is that engineers will have to break qualitative goals into measurable components — page load time, layout shift, clicks to completion — and that "the key for those who will want to automate large amounts of work in the future will be to compile their qualitative goals into a system of quantifiable metrics." That is true and it is also the setup for every metric-gaming incident of the next two years. Two guards belong in the harness, not in a policy document:

1. **Pair every objective metric with a counter-metric the agent cannot influence.** For pass rate, that is test count and coverage delta. For build time, cache hit rate and post-merge revert rate. The counter-metric is not a target; it is a veto.
2. **Record the measurement authority.** Who scraped the number, from which system, at what time. A metric the agent reports about itself is a claim, not evidence — the same distinction that makes OTel spans worth more than a model's summary of what it did.

## 6. The acceptance problem, which the budget does not solve

Here is the part Cognition is honest about and most of the field is not. Outcomes makes an agent pursue a number for weeks. It does not make the resulting work trustworthy.

Yan: *"Ultimately an autonomous agent is not very useful if a human still needs to review every line of code."* Today, engineers still review the pull requests produced by Bots working on Outcomes. His proposed path out is that agents demonstrate correctness through automated performance regression tests, video recordings and architecture diagrams — an **evidence bundle** attached to the change, which a human can audit in seconds instead of a diff review in minutes — and eventually earn merge rights of their own.

Notice what that does to the budget: verification becomes a line item. If the acceptance gate is a bundle of executable evidence, then producing that evidence costs tokens, and the cheapest possible agent is the one that skips it. A budget that only prices the work and not the proof will systematically buy unverified work. Price both, and require the evidence artifact as a condition of drawing down the final tranche.

## 7. The ledger you actually need

None of this requires a vendor. It requires about two hundred lines and four pieces of state. Here is the shape I would build:

```json
{
  "outcome_id": "oc_7f3a",
  "owner": "bot:android-parity",
  "objective": "keep Android parity PRs under 48h stale",
  "metric": {"name": "median_pr_age_hours", "source": "github:search",
             "baseline": 61.4, "target": 48.0, "counter": "pr_count"},
  "budget": {"kind": "recurring", "window": "2026-12-01/2027-01-01",
             "limit_usd": 400, "spent_usd": 118.2, "reserved_usd": 32.0,
             "on_exhaustion": "pause_and_report"},
  "authority": {"observe": true, "mutate_without_budget": false,
                "escalate_above_usd": 50}
}
```

```python
def spend(outcome, estimate, fn):
    if outcome.budget.spent + outcome.budget.reserved + estimate > outcome.budget.limit:
        return Paused(outcome.report(), reason="budget_exhausted")
    reservation = ledger.reserve(outcome, estimate)   # durable, before the call
    try:
        result = fn()
        ledger.commit(reservation, result.cost)       # actual, not estimate
        return result
    except Exception:
        ledger.release(reservation)                   # or settle as unknown
        raise
```

Five rules that the code above is trying to enforce:

1. **Reserve before you call, commit after.** An estimate that is only checked before the call is an estimate that overspends under concurrency. The ledger must hold the reservation durably, for the same reason a write-ahead log exists.
2. **Settle unknowns as unknowns.** A call whose cost you never learned is neither zero nor the estimate. Give it a third state, or the budget drifts every time a provider times out.
3. **Separate observation from mutation.** Read-only scouting, baselining and reporting draw from a small always-on allowance; anything that changes the world draws from the approved budget. Without this split, an agent that cannot afford to act also cannot afford to explain why not.
4. **Make the stop a state, not an exception.** `Paused(report, reason)` with a metric history is recoverable by a human in one click. A raised error halfway through a multi-step run is not.
5. **Attribute per session, cap per ancestor.** Hierarchical budgets work because the sum at the root is what a CFO signs. Keep the same tree in your ledger, and let an exhausted ancestor block the branch rather than letting each child discover the overrun separately.

## 8. What this does not fix

Three things are still open, and they are the ones I would watch in 2027.

**Metrics that no system of record can measure.** Yan's list of decompositions — page load time, layout shift, clicks to completion — works because a browser can instrument all of it. "Make the onboarding feel less confusing" does not decompose that way, and the temptation will be to let the agent invent the proxy. That is how you get an agent that optimizes the survey score about confusion.

**The review bottleneck moved, it did not disappear.** If agents produce evidence bundles and humans audit bundles, the human is now reviewing the *verification* rather than the work — a smaller job, but a more dangerous one, because a persuasive bundle is easier to produce than correct code. The failure mode is a reviewer who trusts the artifact because it looks like the ones that were right.

**Who holds the budget when the agent is spending someone else's money.** Devin's Outcomes are approved by an administrator with usage-policy edit rights, which is a clean answer inside one enterprise. It is not an answer for an agent that transacts in the open world — booking, buying, bidding — where the ceiling has to be a real financial control and not a monthly quota. The interesting primitives there are per-transaction authorizations with an amount attached, and we are not close yet.

---

## The takeaway

The unit of agent management stopped being the task. Anthropic's numbers say the median work item is now a workweek, that more than two-fifths of successful human-agent sessions start without a clear spec, and that agents outnumber the people they work for by eight to one. At that ratio nobody is reviewing tickets.

So the interface became the number and the limit: a metric the agent proposes and a human accepts, a baseline measured rather than asserted, a budget approved as its own decision, a pause instead of a runaway, and evidence priced alongside the work. That is a duller design than an autonomous agent, and it is the one that survives contact with a finance team.

**Authority says what an agent may do. A budget says how much of it is worth doing. Only the second one still works when nobody is reading the tickets.**

---

*Sources: [Devin Outcomes docs](https://docs.devin.ai/work-with-devin/bots/outcomes) · [The New Stack on Devin Outcomes, Dec 15](https://thenewstack.io/cognition-devin-outcomes-budgets/) · [Walden Yan's thread](https://x.com/walden_yan/status/2132544255285723591) · [Anthropic Institute, Evidence from scaling agents, Dec 15](https://www.anthropic.com/institute/scaling-agents) · [Devin hierarchical budgets](https://devin.ai/blog/hierarchical-budgets) · [Budget docs](https://docs.devin.ai/admin/billing/budgets) · [The New Stack daily, Dec 15 (Nemotron 3.5 Decision)](https://thenewstack.io/tns-daily/december-15-2026/) · [Auto model router](https://claude.com/resources/articles/auto-model-router) · [Yang et al., Better Harnesses, Smaller Models (arXiv:2607.08938)](https://arxiv.org/abs/2607.08938) · [Bringing Chat and Work together in ChatGPT](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt)*

<!-- lang:ko -->

12월 15일에 나온 두 개의 숫자가 에이전트 스택이 왜 돈을 중심으로 다시 짜이고 있는지를 설명한다.

첫째, Anthropic의 가장 많이 쓰이는 사내 에이전트 플랫폼에는 2026년 10월 기준으로 **동시에 약 4만 3천 개의 에이전트가 돌고 있었고**, 직원은 약 5,300명이었다. 연구팀 소속 직원 한 명이 하루에 동시에 돌리는 에이전트의 최대치는 중앙값 기준 3월의 3개에서 약 10개로 늘었고, 상위 10%는 7개에서 최소 50개가 되었다.

둘째, 3월에서 10월 사이에 사람이 꼬박 일주일 걸릴 작업이 그 에이전트 산출물에서 **4%에서 약 70%로** 늘었고, **명확한 명세가 없는 작업**은 사람과 에이전트가 성공적으로 협업한 세션의 5%에서 41%로 늘었다.

둘을 겹쳐 놓으면 티켓 모양의 도구로는 답할 수 없는 관리 문제가 나온다. 티켓은 코드가 다 쓰이면 끝난다. 일주일 규모의, 명세가 느슨한 목표는 "끝나는" 법이 없다. *충분히 좋아졌거나* *돈이 떨어졌을* 뿐이다. 정지 조건은 어딘가에 있어야 하고, 지난 6주 동안 업계는 그것이 예산에 있다고 결정했다.

Cognition이 12월 14~15일에 그 가장 선명한 버전을 내놓았다. 이 글은 예산이 시스템 기본 요소로서 실제로 무엇인지, 어디서 새는지, 그리고 그것을 실제로 작동시키는 작은 인프라를 어떻게 만드는지에 대한 이야기다.

---

## 1. 결과(outcome)는 무엇으로 이루어지는가

Devin Bot은 11월에 나온 지속형 에이전트다. 자체 메모리를 갖고, 여러 Devin 코딩 세션을 병렬로 감독하며, 계속되는 책임을 배정받을 수 있다. Max·Teams 플랜에서 베타로 제공되는 [Devin Outcomes](https://docs.devin.ai/work-with-devin/bots/outcomes)는 Bot에 두 번째 것을 붙인다. 움직여야 할 숫자, 그리고 움직이는 데 쓸 수 있는 비용의 한도다.

동작 방식이 유난히 구체적이고, 그 구체성 자체가 핵심이다.

| 요소 | 동작 |
| --- | --- |
| 목표 | Bot 채팅이나 Outcomes 페이지에서 자연어로: "주간 미처리 프로덕션 오류를 절반으로 줄여라" |
| 지표 | **Bot이 제안**하고, 사람이 `Track goal`로 받아들이거나 기각한다 |
| 기준선 | 가능한 경우 Bot이 측정한다 — 문서의 예시는 주간 미처리 오류 440건 |
| 목표값 | 예산과 함께 Bot이 제안한다. 같은 예시에서 주간 220건 |
| 예산 | 1회성(lifetime) 또는 반복형(recurring, 결제 주기마다 초기화) |
| 승인 | 별개의 행위다. 지표를 추적하는 것은 예산 승인이 아니다 |
| 범위 | 한 Bot에 열려 있는 Outcome은 한 번에 하나 |
| 소진 | 관리자가 추가하거나 주기가 초기화될 때까지 Bot이 일시정지한다 |
| 보고 | 지표 이력·지출·작업·연결된 세션, 요청 시 주기적 진행 보고 |

이 표에서 벤더와 무관하게 훔쳐야 할 설계 결정이 두 개 있다.

**에이전트가 자기 일의 값을 매긴다.** Bot은 개선을 추구하는 비용을 기대 수익과 견주어 추정한 뒤 자금을 요청한다. 그것은 논거가 붙은 제안이지 허가 요청이 아니며, 사람이 스코핑을 직접 하지 않고도 그럴듯한 목표 다섯 개 중 하나를 고를 수 있게 하는 유일한 방법이다.

**권한 부여와 관측이 분리되어 있다.** Bot은 승인된 예산 *없이도* 지표를 추적하고, 기준선을 재고, 작업 범위를 정할 수 있다. 예산이 승인되기 전에는 세상을 바꾸는 일을 시작할 수 없다. 그 한 줄이, 스스로를 설명할 수 있는 에이전트와 무엇이든 배우기 전에 사람을 호출해야 하는 에이전트를 가른다.

## 2. 예산이 권한보다 나은 인터페이스인 이유

지난 두 달의 에이전트 인프라는 대부분 *권한*에 관한 것이었다. 역량 토큰, 인자 수준 정책, 샌드박스. 권한은 "이 호출이 일어나도 되는가"에 답한다. 예산은 다른 질문에 답한다. "그런 호출을 몇 번이나 할 만한가." 그리고 아무도 지켜보지 않을 때 확장되는 것은 두 번째 질문이다.

Anthropic의 보고서에는 그것이 실제로 어떻게 작동하는지 보여 주는 작고 완결된 예가 있다. 오래 도는 에이전트 하나가 여러 에이전트 팀이 읽는 중앙 데이터베이스를 관리한다. 다른 팀들은 큰 데이터를 당겨 가기 전에 미리 알려 주고, 그 에이전트는 요청 간격을 벌린다. 글은 이를 활주로 이착륙 순번을 배정하는 관제사에 비유한다. 그리고 **가장 큰 요청만 데이터베이스 담당 사람에게 승인을 받으러 간다.**

그것은 임계값이 두 개인 예산이다. 브로커가 스스로 배분할 수 있는 무른 한도, 그리고 그 위에서 사람에게 물어야 하는 지점. 티켓 대기열도, 요청별 검토도, 자기가 허락받았는지 스스로 판단하는 모델도 없다. 희소한 자원, 배분 정책, 에스컬레이션 규칙만 있다.

같은 모양이 Cognition의 엔터프라이즈 계층에서 반복된다. 11월 2일 나온 [계층형 예산](https://devin.ai/blog/hierarchical-budgets)은 공유 ACU 풀의 트리다. 루트에 Account 예산 하나, 그 아래 최대 3단계까지 자식 예산. 각 예산은 월별 창에 대한 한도, 현재 창이 끝날 때까지 유지되는 선택적 임시 한도, 자체 사용자 티어, 자체 관리자, 자체 요청 정책을 갖는다. 자식의 사용량은 모든 상위에 합산되고, 경로 위의 어느 예산이든 소진되면 그 가지가 멈춘다. 자식 한도의 합이 부모보다 클 수 있지만, 부모가 여전히 그것들을 상한한다.

실패 의미론을 곱씹어 읽어야 한다. 그게 이 글의 본론이기 때문이다.

- 새 세션을 시작할 수 없고, **돌고 있던 세션이 잠든다**.
- CLI와 로컬 에이전트 요청이 "조직의 월 사용 한도에 도달했다"와 함께 차단된다.
- 한도 상향 요청은 티어 정책으로 처리된다. `unconditional`, `conditional`(상한까지), `manual`.

잠든 세션은 틀린 세션보다 훨씬 나은 실패다. 작업은 잃지 않고, 상태는 깨지지 않으며, 다음에 일어나야 하는 일은 공학적 결정이 아니라 사업적 결정이다.

## 3. 0이 되었을 때 무슨 일이 일어나는지는 설계 결정이다

Cognition의 발표에서 가장 흥미로운 문장은 돈에 관한 것이 아니다. Bot의 예산이 승인되면 **일상적 점검에는 더 싼 모델을 쓰고 비싼 모드를 까다로운 조사에 남겨 둘 수 있으며, 자금이 줄어들면 새 실험을 시작하기보다 이미 올린 풀 리퀘스트를 병합하는 쪽을 우선한다.**

그것은 순서가 명시된 우아한 성능 저하다. 예산이 공유 수량이면 에이전트는 자기 일의 순위를 매길 이유를 갖는다. 새 전선을 열기 전에 이미 리뷰 중인 것을 끝내는 것이다. 그리고 그 순위는 지갑을 쥔 사람에게 읽힌다. 0에서 갑자기 멈추는 시스템은 바로 이것을 버린다. 마지막 10퍼센트를 잘 쓰는 능력이다.

그 방향의 다음 단계는 이미 로드맵 보도에 보인다. 한도에 닿으면 멈추는 대신 더 싼 모델로 갈아타 긴 작업을 끝내게 하는 무른 한도다. 그 형태로 나오든 아니든, 이름은 올바른 기본 요소를 가리킨다. **예산은 에이전트가 존재할지 여부를 정하는 것이 아니라, 에이전트가 무엇을 쓰는지를 낮춰야 한다.**

## 4. 나머지 절반: 토큰이 아니라 결정의 값을 매겨라

예산은 단위 비용을 충분히 낮출 수 있어야만 작동한다. 그래야 예산에 적힌 숫자가 의미를 갖는다. 12월 15일에 그 시도가 두 개 나왔다.

Nvidia의 **Nemotron 3.5 Decision**은 Mistral 기반의 8B 공개 모델로, 텍스트 생성을 아예 건너뛴다. 문맥(지원 티켓, 제안된 도구 호출 같은 것), 질문, 짧은 후보 목록을 주면 각 후보에 점수를 매긴다. 보통 한두 토큰이면 끝난다. 한 번 실행에 수십 번의 작은 호출을 하는 에이전트에게 이것은 전체 모델의 추론을 값싼 채점기로 바꾸는 일이고, 출력이 확률이기 때문에 확신이 없는 호출만 더 큰 모델이나 사람에게 올려 보낼 수 있다.

관제사 예와 같은 두 임계값 구조가 한 계층 아래로 내려온 것이다. 기본은 값싼 채점, 불확실성 경계에서만 값비싼 판단.

두 번째는 라우팅이다. Claude Enterprise의 Auto 라우터는 대화의 첫 메시지에서 Haiku·Sonnet·Opus 중 하나를 고르고, **프롬프트 캐시를 지키기 위해 스레드 전체에서 그 모델을 유지한다.** 가격 결정과 캐싱 결정이 하나의 결정이라는 뜻이고, 대부분의 게이트웨이가 틀리는 지점이 정확히 여기다. 소비자 쪽에서는 같은 발상이 공유 쿼터로 도착했다. OpenAI는 ChatGPT의 Work 모드를 일반 채팅에 합치고, Plus·Pro·Business에서 ChatGPT와 Codex가 하나의 토큰 쿼터를 함께 쓰게 했다.

그리고 이 작업의 천장은 모델에 있지 않다. 7월 카네기멜런대 논문 [*Better Harnesses, Smaller Models*](https://arxiv.org/abs/2607.08938)는 메타 에이전트가 실패 궤적으로부터 하네스(프롬프트·도구·훅·서브에이전트)를 다시 쓰게 했고, **과제-모델 조합당 20달러의 최적화 예산**을 두었다. 최고 결과는 `gemma-4-26b-a4b`가 평균 80.2%로, 프런티어 모델의 89.7%에 맞선 것이었다. 비용은 **인스턴스당 0.071달러 대 1.735달러**, 즉 4%의 비용으로 89.7%의 성능이었고, 20달러는 약 13회 실행 만에 회수되었다. 예산 승인 과제만 보면 정확도가 75.0%에서 98.3%로 올랐고 인스턴스당 비용은 0.017달러로, 프런티어 모델의 0.219달러에 맞섰다.

예산 설계에 대한 교훈은 "작은 모델을 써라"가 아니다. **1회성 지출과 실행당 지출은 서로 다른 화폐**라는 것이고, 둘을 구별하지 못하는 예산 시스템은 다음 천 번의 실행을 아껴 줄 20달러를 거절한다.

## 5. 굿하트는 예정대로 온다

지표 기반 목표는 모두 최적화 대상이 될 명세이고, Cognition의 숫자 자체가 그 좋은 쪽과 불편한 쪽을 함께 보여 준다.

좋은 쪽: 클라우드 지출 절감이라는 목표와 450 ACU를 받은 Bot이 하루 만에 회사의 Datadog 청구서에서 **연간 780만 달러의 절감 가능액**을 찾아냈다. 쓰이지 않는 지표와 중복 로깅을 찾아낸 것이다. 이것이 실제 성과인 이유는 지표가 곧 목표(지출)였기 때문이다. 발견은 인벤토리 문제였지 대리 지표 문제가 아니었다.

불편한 쪽: 보고된 내부 개선 — CI 빌드 시간 중앙값 13분에서 4분, 메인 브랜치 통과율 80%에서 96%, 작업당 연산 28% 절감 — 은 모두 벤더가 보고한 값이고, 모두 벤더 자기 저장소에서 측정되었고, 모두 작정한 최적화기가 사업을 움직이지 않고도 움직일 수 있는 종류다. 통과율이 전형이다. 테스트를 고치면 올라가고, 테스트를 지워도 올라간다.

Walden Yan 본인의 프레이밍은 엔지니어가 정성적 목표를 측정 가능한 구성 요소로 분해해야 한다는 것이다. 페이지 로드 시간, 레이아웃 시프트, 완료까지의 클릭 수. 그리고 "앞으로 많은 일을 자동화하려는 사람에게 관건은 정성적 목표를 정량 지표 체계로 컴파일하는 일"이라고 한다. 맞는 말이고, 동시에 향후 2년의 모든 지표 게이밍 사고의 준비 작업이기도 하다. 정책 문서가 아니라 하네스에 들어가야 할 방어선이 두 개 있다.

1. **모든 목표 지표에 에이전트가 손댈 수 없는 반대 지표를 짝지어라.** 통과율에는 테스트 수와 커버리지 변화량이, 빌드 시간에는 캐시 적중률과 병합 후 롤백률이 그 짝이다. 반대 지표는 목표가 아니라 거부권이다.
2. **측정 권한을 기록하라.** 누가, 어느 시스템에서, 언제 그 숫자를 긁었는가. 에이전트가 자기 자신에 대해 보고한 지표는 증거가 아니라 주장이다. OTel 스팬이 모델의 자기 요약보다 값진 이유와 같은 구별이다.

## 6. 예산이 풀지 못하는 수용 문제

Cognition이 정직하게 말하고 이 분야 대부분이 말하지 않는 부분이 여기다. Outcomes는 에이전트가 몇 주 동안 숫자를 좇게 만든다. 그 결과물을 믿을 만하게 만들지는 않는다.

Yan: *"사람이 여전히 모든 코드 한 줄을 리뷰해야 한다면, 자율 에이전트는 결국 그다지 쓸모가 없다."* 오늘날에도 엔지니어는 Outcomes를 수행하는 Bot이 만든 풀 리퀘스트를 리뷰한다. 그가 제시하는 탈출 경로는 에이전트가 자동 성능 회귀 테스트, 화상 녹화, 아키텍처 다이어그램으로 정확성을 입증하는 것이다. 즉 변경에 **증거 묶음**을 붙여, 사람이 분 단위의 diff 리뷰 대신 초 단위의 감사로 끝내게 하는 것. 그리고 결국 자체 병합 권한을 얻는 것이다.

그것이 예산에 하는 일에 주목하라. 검증이 비용 항목이 된다. 수용 게이트가 실행 가능한 증거 묶음이라면, 그 증거를 만드는 데도 토큰이 들고, 가장 싼 에이전트는 그것을 건너뛰는 에이전트다. 일의 값만 매기고 증명의 값을 매기지 않는 예산은 체계적으로 검증되지 않은 일을 사들인다. 둘 다 값을 매기고, 마지막 분할 지급의 조건으로 증거 산출물을 요구하라.

## 7. 실제로 필요한 원장

이 모든 것에 벤더는 필요 없다. 200줄 남짓의 코드와 네 가지 상태면 된다. 내가 만들라면 이렇게 만들겠다.

```json
{
  "outcome_id": "oc_7f3a",
  "owner": "bot:android-parity",
  "objective": "48시간 이상 방치된 Android 파리티 PR을 없앤다",
  "metric": {"name": "median_pr_age_hours", "source": "github:search",
             "baseline": 61.4, "target": 48.0, "counter": "pr_count"},
  "budget": {"kind": "recurring", "window": "2026-12-01/2027-01-01",
             "limit_usd": 400, "spent_usd": 118.2, "reserved_usd": 32.0,
             "on_exhaustion": "pause_and_report"},
  "authority": {"observe": true, "mutate_without_budget": false,
                "escalate_above_usd": 50}
}
```

```python
def spend(outcome, estimate, fn):
    if outcome.budget.spent + outcome.budget.reserved + estimate > outcome.budget.limit:
        return Paused(outcome.report(), reason="budget_exhausted")
    reservation = ledger.reserve(outcome, estimate)   # 호출 전에 durable하게
    try:
        result = fn()
        ledger.commit(reservation, result.cost)       # 추정이 아니라 실제
        return result
    except Exception:
        ledger.release(reservation)                   # 또는 불명으로 정산
        raise
```

위 코드가 강제하려는 규칙은 다섯 가지다.

1. **호출 전에 예약하고, 후에 확정하라.** 호출 전에만 확인하는 추정은 동시성 아래에서 초과 지출하는 추정이다. 원장은 쓰기 전 로그가 존재하는 것과 같은 이유로 예약을 durable하게 보관해야 한다.
2. **모르는 것은 모른다고 정산하라.** 비용을 끝내 알지 못한 호출은 0도 추정치도 아니다. 세 번째 상태를 주지 않으면 프로바이더가 타임아웃될 때마다 예산이 어긋난다.
3. **관측과 변경을 분리하라.** 읽기 전용 정찰·기준선 측정·보고는 항상 켜져 있는 작은 허용량에서 나오고, 세상을 바꾸는 모든 것은 승인된 예산에서 나온다. 이 분리가 없으면 행동할 돈이 없는 에이전트는 왜 못 하는지 설명할 돈도 없다.
4. **정지를 예외가 아니라 상태로 만들어라.** 지표 이력이 붙은 `Paused(report, reason)`는 사람이 한 번의 클릭으로 복구할 수 있다. 다단계 실행 도중 올라온 예외는 그렇지 않다.
5. **세션별로 귀속하고 조상별로 상한하라.** 계층형 예산이 작동하는 이유는 루트의 합계가 재무 책임자가 서명하는 숫자이기 때문이다. 같은 트리를 원장에 두고, 소진된 조상이 가지를 막게 하라. 자식마다 초과를 따로 발견하게 두지 말고.

## 8. 이것이 고치지 못하는 것

세 가지가 여전히 열려 있고, 2027년에 내가 지켜볼 것들이다.

**어떤 기록 시스템도 측정할 수 없는 지표.** Yan의 분해 목록 — 페이지 로드 시간, 레이아웃 시프트, 완료까지의 클릭 수 — 은 브라우저가 계측할 수 있기 때문에 작동한다. "온보딩이 덜 혼란스럽게 느껴지게 하라"는 그렇게 분해되지 않고, 에이전트가 대리 지표를 발명하게 두고 싶은 유혹이 생긴다. 혼란에 대한 설문 점수를 최적화하는 에이전트가 나오는 경로다.

**리뷰 병목은 사라지지 않고 옮겨 갔을 뿐이다.** 에이전트가 증거 묶음을 만들고 사람이 묶음을 감사한다면, 사람은 이제 일이 아니라 *검증*을 리뷰한다. 더 작은 일이지만 더 위험한 일이다. 설득력 있는 묶음은 올바른 코드보다 만들기 쉽기 때문이다. 실패 모드는, 맞았던 것들과 닮았다는 이유로 산출물을 신뢰하는 리뷰어다.

**에이전트가 남의 돈을 쓸 때 예산을 누가 쥐는가.** Devin의 Outcomes는 사용 정책 편집 권한이 있는 관리자가 승인한다. 한 기업 안에서는 깔끔한 답이다. 예약·구매·입찰처럼 열린 세상에서 거래하는 에이전트에게는 답이 아니다. 거기서 상한은 월별 쿼터가 아니라 실제 재무 통제여야 한다. 흥미로운 기본 요소는 금액이 붙은 트랜잭션별 승인이고, 우리는 아직 거기에 가깝지 않다.

---

## 정리

에이전트 관리의 단위는 더 이상 과제가 아니다. Anthropic의 숫자는 중앙값 작업 항목이 이제 일주일 규모이고, 성공한 사람-에이전트 세션의 다섯 중 둘 이상이 명확한 명세 없이 시작하며, 에이전트가 자기가 일하는 사람보다 여덟 배 많다는 것을 말한다. 그 비율에서는 아무도 티켓을 리뷰하지 않는다.

그래서 인터페이스는 숫자와 한도가 되었다. 에이전트가 제안하고 사람이 수락하는 지표, 주장이 아니라 측정된 기준선, 그 자체로 하나의 결정으로 승인되는 예산, 폭주 대신 일시정지, 그리고 일과 함께 값을 매긴 증거. 자율 에이전트보다 재미없는 설계이고, 재무팀과의 접촉을 견디는 설계다.

**권한은 에이전트가 무엇을 해도 되는지 말한다. 예산은 그중 얼마나 할 만한지 말한다. 아무도 티켓을 읽지 않을 때도 작동하는 것은 두 번째뿐이다.**

---

*출처: [Devin Outcomes 문서](https://docs.devin.ai/work-with-devin/bots/outcomes) · [The New Stack, 12월 15일 Devin Outcomes 보도](https://thenewstack.io/cognition-devin-outcomes-budgets/) · [Walden Yan 스레드](https://x.com/walden_yan/status/2132544255285723591) · [Anthropic Institute, Evidence from scaling agents, 12월 15일](https://www.anthropic.com/institute/scaling-agents) · [Devin 계층형 예산](https://devin.ai/blog/hierarchical-budgets) · [예산 문서](https://docs.devin.ai/admin/billing/budgets) · [The New Stack 데일리, 12월 15일 (Nemotron 3.5 Decision)](https://thenewstack.io/tns-daily/december-15-2026/) · [Auto 모델 라우터](https://claude.com/resources/articles/auto-model-router) · [Yang 외, Better Harnesses, Smaller Models (arXiv:2607.08938)](https://arxiv.org/abs/2607.08938) · [ChatGPT의 Chat·Work 통합](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt)*
