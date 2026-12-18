---
layout: post
title: "The Definition Layer: Why Agents Need a Reviewed Vocabulary, Not More Context"
subtitle: "On December 16 Databricks open-sourced Unity Ontology and Anthropic and Arm pushed a device standard, on December 17 NVIDIA shipped Auto-Ontology, and Google's OKF with Apache Ossie turned a metric into a hash-pinned contract with an approved list of dimensions. The unit of agent context is becoming a definition that is reviewed, versioned and permission-bound."
date: 2026-12-18 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [agent-context, ontology, semantic-layer, mcp, ai-engineering]
---

An agent writes valid SQL, the query runs in 40 milliseconds, the number is wrong. Not wrong because a join was missing — wrong because the agent answered a different business question than the one it was asked, using a definition of "revenue" that nobody in finance would sign.

That is the failure mode this week's releases are aimed at, and the thing worth noticing is how similar the fixes look across four companies that normally compete: Databricks, NVIDIA, Google with the Apache Foundation, and Anthropic with Arm. All four moved business meaning — and, in Arm's case, physical capability — out of prompts and into an artifact that a human reviews, a system versions, and permissions govern.

## 1. Four things landed in two days

**Databricks, December 16.** Genie Ontology became [Unity Ontology](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai), built into Unity Catalog and open-sourced there, with Ontology Manager reaching general availability and a Unity Ontology MCP server that lets any compatible agent retrieve governed context and *contribute back what it learns*.

**Anthropic and Arm, December 16.** The [Model Hardware Standard](https://www.anthropic.com/news/model-hardware-standard-arm) moved from single lab instruments to fleets of industrial devices, with Arm contributing networking and a Device Connect layer that declares which agents may connect and which commands they may issue.

**NVIDIA, December 17.** [Auto-Ontology](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/), part of the Agent Knowledge Foundation, shipped as four portable toolkits: build an ontology from database metadata, answer questions through it over MCP or REST, evaluate whether it actually helps, and exchange definitions with other platforms.

**Google and Apache, earlier in the month but newly relevant.** The Open Knowledge Format reached v0.3, and Google published the first OKF use case: pairing it with [Apache Ossie](https://ossie.apache.org/) so a metric definition becomes a versioned computation that an agent may only query along an approved surface.

Layered underneath is a preview that has been quietly building since autumn: Microsoft's Fabric IQ ontology, where entity types, relationships, natural-language rules and DAX-backed metrics are bound to lakehouses, eventhouses and Power BI models, with a natural-language-to-ontology layer in front. Denodo's 9.6 release on December 17 put agent skills and metric views in the same marketplace, exposed over MCP, with ownership and quality ratings attached as properties.

Six vendors, one shape. That is usually the signal that a category has formed.

## 2. The problem is not a lack of context

Databricks states the diagnosis plainly, and its own numbers make it credible: according to its AI Index, **75% of enterprises already run two or more models or agent harnesses, and 50% run three or more**. Business context is therefore accumulating in agent instructions, skills, memories, semantic models and point-to-point MCP integrations, each maintained by whoever built that integration.

The result is what the company calls context silos, and the example is familiar to anyone who has sat in a planning meeting: a term like "active customer" ends up defined differently depending on which agent you ask, and a correction made in one place never reaches the others. Tokens get spent relearning what the business already knows, tasks run longer, and — the part that gets a security team's attention — context that describes sensitive data leaks with the same business consequence as the data.

Notice what is *not* on that list. It is not that models are too weak to read documentation. The failure is that documentation is not an interface. A wiki page saying "active customer means a paying account with activity in the last 30 days" is a sentence a model can read and a system cannot check. So each agent re-derives it from prose, and each agent re-derives it slightly differently.

## 3. What a definition has to be, if it is going to be infrastructure

Reading the four announcements side by side, the interesting thing is that they independently converged on the same five properties. A definition that agents can actually be held to is all five at once, and most "context" products deliver one or two.

**It is a computation, not a description.** In Ossie, a semantic model holds datasets, fields, relationships and metrics, each metric carrying an expression with portable SQL in a defined dialect and optional vendor dialects marked non-portable. In Fabric, metrics originate as DAX measures and keep their link to the source model. In NVIDIA's Wide World Importers example, asking for the revenue of one product in one state in June 2015 returns **$588.80 from three invoice lines**, along with the SQL and the steps — a number you can re-run, not a number you have to trust.

**It has an approved surface of operations.** This is the most underrated idea in the batch. Google's OKF guide lets a metric concept declare an *approved query surface*: an exhaustive list of the dimensions an agent may group, filter or sort by. Net revenue retention can be broken out by fiscal quarter and not by fiscal month, because monthly slices of a cohort ratio are noisy and averaging monthly percentages does not equal the quarterly figure. The same concept can refuse `employee.full_name` as a grouping key under a named privacy policy, and the refusal comes back with the reason attached. Annual recurring revenue, a different concept in the same model, is allowed monthly breakdowns because month-end ARR is a valid snapshot.

That is a different kind of guardrail from the ones we discussed [yesterday](https://yosyus-yo.github.io/posts/the-evidence-gate-guardrails-that-ask-for-proof/). The evidence gate checks an action before it runs. A query surface removes a class of wrong actions from the space of possible actions, and explains the removal. Fewer decisions to review later.

**It has provenance and an authority ranking.** Unity Ontology distinguishes *learned* knowledge, inferred from SQL history, dashboards, documents and agent usage, from *governed* knowledge that a domain expert has certified. Its OntoRank scores the authority of both and prefers governed definitions when selecting context for a question. NVIDIA's build toolkit generates a first draft from schemas, keys and query history, and marks each term for an expert to test, refine and **certify**. In both cases the artifact carries who said it and how much weight it has.

**It is a permission object.** Unity Ontology is built inside Unity Catalog so that the Finance domain organizing tables and dashboards is the same domain organizing Finance's pages and snippets. Learned snippets inherit the permissions of the assets they were derived from, and every request is evaluated against the *calling user's* access rights: if a person loses access to a table, their agents stop seeing context derived from it, immediately. This is the property most standalone semantic tools cannot copy, because it requires the context to live where the data lives. Databricks is explicit that this drove the design — govern once, not twice, and not with a drift risk between the two copies.

**It accepts feedback, through a gate.** The Unity Ontology MCP server exposes `ontology_search`, `ontology_submit_feedback` and `ontology_create_page`. In the documented example, a finance analyst's agent looks up the approved definition of net revenue retention, reports which knowledge it used, and when the analyst introduces a new rule — exclude the divested Benelux entity from comparisons after Q2 — creates a **draft** page for the Finance steward to review and publish. Learning accumulates in the ontology instead of in one agent's memory, and nothing becomes truth without a person signing it.

## 4. Three ways to get an ontology, three different bills

The announcements also reveal a genuine architectural fork, and choosing a side has consequences.

**Learn it from behavior (Databricks).** Most knowledge is inferred automatically from queries people and agents run, artifacts they create, and the documents and applications that capture how the business operates. Coverage is enormous and freshness is high, because the source is what people actually do. The bill: usage is not the same as intent. A team may routinely compute a metric the wrong way, and usage-derived knowledge will faithfully record the mistake. That is exactly why governed pages outrank learned snippets — the auto-learned layer is a candidate pool, not an authority.

**Model it explicitly (Microsoft Fabric).** Entity types with properties, identifiers, metrics and rules; relationships with cardinality; namespaces for multi-domain ownership; bindings that map each definition to live source data so the data stays where it is. Correctness and explainability are high, and the model can express operational structure — a machine belongs to a production line — that query history will never reveal. The bill: someone has to build and maintain it, and every unmodeled corner is a place where agents go back to guessing. Microsoft's own timeline says the previous ontology experience retires on January 31, 2027, which is a reminder of how young this is.

**Draft it, then certify it (NVIDIA).** Generate from schemas, keys, metadata and query history, hand the draft to a domain expert for review, certification and lineage. This splits the difference and matches how the OKF-and-Ossie pairing works in practice: the format carries both the machine-readable computation and the human-readable "why", with the two linked by a hash.

The honest summary: auto-learning buys coverage and costs authority, explicit modeling buys authority and costs coverage, and drafting buys both only if a review queue exists with a named owner. Every organization that adopts one of these is really adopting a staffing decision about who reviews definitions.

## 5. The numbers, and what they do not prove

Vendor benchmarks deserve the same treatment we gave Anthropic's self-reported agent scaling numbers earlier this week: useful, directionally interesting, not independent.

Databricks reports that Genie, powered by the ontology, answered **91% of business questions correctly** in an enterprise benchmark built with Turing, against **45% and 58%** for two leading frontier agents, using **less than half the tokens**. NVIDIA reports that Auto-Ontology with Claude Opus 5.5 ranked **second on BIRD-Interact at 24.9% success** and **first on BEAVER at 14.1% execution accuracy**.

Read the second sentence again. First place, at fourteen percent. BIRD-Interact's own leaderboard has the frontier around the low twenties on its hardest setting, where a task counts only if the agent resolves the ambiguity, delivers correct SQL and then handles a follow-up. So the strongest available reading of this week's releases is: **a reviewed definition moves the number, and the number is still terrible.** Three of four interactive data tasks fail even with certified business context.

That is not an argument against the work. It is an argument for reading the delta correctly and for copying the *method* rather than the headline. NVIDIA's evaluation toolkit does the thing that makes a claim checkable: it asks one model the same questions twice, once with only the database schema and once grounded in the ontology, and runs both generated queries against the verified reference query. Any team can run that comparison on its own questions in an afternoon. Almost nobody does, which is why ontology projects die with a demo instead of a measurement.

## 6. The write path is the new attack surface

Here is the design decision that should keep security teams awake, and it follows directly from property five.

The moment an agent can contribute knowledge, the ontology becomes a channel through which untrusted text can become trusted context. An agent reads a vendor's web page, a supplier's PDF, an email. If it can call `ontology_create_page`, the sentence "returns are counted net of shipping for this product family" can travel from an attacker-controlled page into a draft that a busy steward approves in a review queue of forty items. It then becomes governed knowledge, with authority ranking above the learned fragments, and every agent in the company inherits it.

The mitigations in these releases are all correct and all human-dependent: drafts by default, steward review by domain, provenance preserved so a reviewer can inspect the source, learned knowledge subordinate to governed, access inheritance so a permission mistake in the catalog cannot leak downward. Note that the last one cuts both ways and is the strongest argument for putting context inside the catalog instead of beside it — the same mechanism that stops an agent from seeing a table stops it from seeing the definition of a metric computed from that table.

If you build on this, treat ontology contributions like pull requests from an untrusted contributor: mandatory review, small diffs, a named approver, and a way to see what changed and who approved it. The analogy is not decorative. Databricks' Ontology Management API is explicitly designed so definitions live in source control, get reviewed through pull requests and deploy through existing pipelines. A definition that can break a dashboard should not be able to reach production through a chat window.

There is also a subtler risk: **the ontology becomes a single point of semantic failure**. One wrong certified definition, propagated everywhere, is more consistent and more wrong than ten agents each guessing badly in different directions. Consistency is not correctness. It just makes the error legible.

## 7. When the thing being described is a robot arm

Arm and Anthropic's Model Hardware Standard is the same pattern applied where the cost of being wrong is physical.

MHS, in research preview, lets an agent operate devices from a single interface, with safety limits set per device. Arm's contribution has been scale and reach: from single instruments to fleets, so an authorized agent can coordinate robots and cameras from different manufacturers on one factory floor, and down to devices with limited memory and power, so the standard runs on the chip inside a temperature sensor and an agent takes readings without a separate computer relaying them.

The part that rhymes with the ontology work is the description layer. According to [The Decoder](https://the-decoder.com/arm-and-anthropic-want-one-standard-for-ai-agents-in-robotics-and-industry/), natural-language descriptions of a device generate a reference file telling an agent what an unfamiliar device can and cannot do, which replaces a custom integration per device. Device Connect then lets operators declare which agents may connect and which commands they are allowed to issue, and the safety limits are enforced **on the device**, not in the model's judgment.

That last clause is the whole argument of this week in one sentence. The model proposes; the described world disposes. Infineon is making chips compatible, NXP is exploring, Universal Robots has used MHS to let agents program its arms with each robot's own limits in place, AWS is adding support to Strands Agents, and Oracle is exploring data centers and automated labs. The standard is slated to be open-sourced, with more detail promised in the first half of 2027.

## 8. Where this breaks

Four places, and I would bet on all four.

**The described-metric trap.** Google's guide names it precisely. Business knowledge has three levels of rigor: context (no number), a described metric (a number that is not defined precisely enough to compute), and a modeled metric (a number with a definition a machine can evaluate). Agents struggle most with the middle one, *because the description sounds computable* — so the agent invents the joins and thresholds the prose left out, and the answer looks right and cannot be checked. If you only write prose into an ontology, you have automated the invention of unverifiable numbers at scale.

**The review queue becomes the bottleneck.** Every one of these designs terminates in a human approval. That is correct, and it is also a capacity problem. Anthropic's own scaling report this week included a team that made **61,435 permission requests in a single day** and recruited eleven more agents to process the paperwork. Substitute "definition contributions" for "permission requests" and you have the next twelve months of platform teams.

**Drift between the definition and the code.** The fix here is quiet and good: OKF concepts pin the exact semantic model version they were reviewed against by SHA-256 hash, so a consumer can tell that the model changed after the definition was approved. Most organizations today have nothing equivalent — a dashboard and a metric view disagree, and no artifact records which one was reviewed.

**Portability is still a negotiation.** Ossie's spec is at a 0.3.0 development version with 0.1.1 as the latest release, and Databricks lists Ossie export as coming soon while shipping RDF, OWL and OKF today. Formats converging is real progress; the fact that one of the four vendors describes its own ontology as pages and metric views in a catalog — governed, searchable, permissioned, but not a full description-logic reasoner — tells you the ambition is shared context for agents, not the semantic web. That is a reasonable trade. Just do not buy an ontology expecting inference you did not model.

And one critique worth repeating from practitioners on X this week, because it will be right for a while: *persistent agents need verbs, not just definitions.* Knowing what "active customer" means does not tell an agent what it is allowed to *do* about it. That is where the query surface and the device command list come in — a definition without an allowed action set is a dictionary in a room with no doors.

## 9. What I would do on Monday

- **Pick the term two teams already disagree about.** Not the whole enterprise vocabulary. One metric, ideally the one that appears in a bonus calculation.
- **Write it down three ways**: the computation, the reasons and caveats, the approved dimensions. Link the first and second by hash.
- **Restrict the surface for the top three metrics** before you add a fourth metric. A refusal with a reason attached is the cheapest guardrail in this stack.
- **Make learned knowledge non-authoritative by default**, and instrument which definitions agents actually cite. The citations tell you where to spend expert time; everything else is guessing which gaps matter.
- **Treat the ontology as code**: pull requests, named approvers, deploy pipelines, and a diff you can read.
- **Measure it the way NVIDIA's toolkit does** — same model, same questions, schema-only versus grounded. If you cannot reproduce the improvement on your own questions, the ontology is decoration.

## The takeaway

Prompt engineering was about how to ask. Context engineering was about what to put in the window. What shipped this week is a third thing: **definition engineering** — deciding which statements about the business are authoritative, who certified them, what operations they permit, and which version an answer is bound to.

The reason it arrived now is not that models got worse at reading. It is that agents stopped being demos and started being infrastructure, and infrastructure is not allowed to guess. The failures that matter no longer look like a model that cannot write SQL. They look like a model that writes excellent SQL against a definition of "customer" that a human never approved, and reports the number with perfect confidence to someone who will put it in a board deck.

The model was never the thing guessing. The organization was.

---

*Sources: [Databricks, Introducing Unity Ontology, Dec 16](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai) · [NVIDIA, Ground Agents in Business Context with Auto-Ontology, Dec 17](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/) · [Google Cloud, Using OKF with Apache Ossie to model business metrics, Dec 10](https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics) · [Apache Ossie specification overview](https://github.com/apache/ossie/blob/main/docs/index.md) · [DataHub, OKF vs Apache Ossie](https://docs.datahub.com/docs/standards/okf-vs-apache-ossie) · [Anthropic, Advancing the Model Hardware Standard with Arm, Dec 16](https://www.anthropic.com/news/model-hardware-standard-arm) · [The Decoder on MHS and Device Connect, Dec 17](https://the-decoder.com/arm-and-anthropic-want-one-standard-for-ai-agents-in-robotics-and-industry/) · [Microsoft Learn, Ontology in Fabric IQ (preview)](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview) · [Microsoft Learn, Agent integration options for ontology](https://learn.microsoft.com/en-us/fabric/iq/ontology/concepts-agent-integration) · [Solutions Review, AI news for the week of December 18 (Denodo 9.6)](https://solutionsreview.com/ai-news-for-the-week-of-december-18-updates-from-denodo-gartner-the-linux-foundation-more/) · [BIRD-Interact benchmark](https://bird-interact.github.io/) · [NVIDIA auto-ontology repository](https://github.com/NVIDIA/auto-ontology) · [Unity Catalog OSS ontology branch](https://github.com/unitycatalog/unitycatalog/tree/ontology)*

<!-- lang:ko -->

에이전트가 유효한 SQL을 쓴다. 쿼리가 40밀리초 만에 돈다. 숫자가 틀렸다. 조인이 빠져서 틀린 게 아니다. 재무팀 누구도 서명하지 않을 "매출"의 정의를 써서, 물어본 것과 다른 비즈니스 질문에 답한 것이다.

이번 주에 쏟아진 발표들이 겨냥하는 실패가 바로 이것이고, 눈여겨볼 점은 평소 경쟁하는 네 회사의 해법이 놀랍도록 비슷하다는 것이다. 데이터브릭스, 엔비디아, 구글과 아파치 재단, 그리고 앤트로픽과 Arm. 네 곳 모두 비즈니스의 의미를 — Arm의 경우에는 물리적 수행 능력까지 — 프롬프트 밖으로 꺼내, 사람이 검토하고 시스템이 버전을 매기고 권한이 통제하는 산출물로 옮겼다.

## 1. 이틀 사이에 네 가지가 나왔다

**데이터브릭스, 12월 16일.** Genie Ontology가 [Unity Ontology](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)가 되어 Unity Catalog 안에 들어갔고 그곳에서 오픈소스로 공개됐다. Ontology Manager는 정식 출시(GA)가 됐고, Unity Ontology MCP 서버는 호환되는 어떤 에이전트든 통제된 컨텍스트를 가져가고 *자기가 배운 것을 다시 기여할 수 있게* 한다.

**앤트로픽과 Arm, 12월 16일.** [모델 하드웨어 표준(MHS)](https://www.anthropic.com/news/model-hardware-standard-arm)이 실험실 기기 한 대에서 산업용 장비 무리로 확장됐다. Arm이 네트워킹과 Device Connect 계층을 더했는데, 이 계층은 어떤 에이전트가 접속할 수 있고 어떤 명령을 내릴 수 있는지 선언한다.

**엔비디아, 12월 17일.** 에이전트 지식 기반(Agent Knowledge Foundation)의 일부인 [Auto-Ontology](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)가 네 개의 이식 가능한 툴킷으로 나왔다. 데이터베이스 메타데이터에서 온톨로지를 만들고, MCP나 REST로 그것을 통해 답하고, 그것이 실제로 도움이 되는지 평가하고, 다른 플랫폼과 정의를 교환한다.

**구글과 아파치, 이달 초지만 이제 막 중요해진 것.** 오픈 날리지 포맷(OKF)이 v0.3이 됐고, 구글이 첫 OKF 활용 사례를 공개했다. [아파치 오시(Apache Ossie)](https://ossie.apache.org/)와 짝지어, 지표 정의를 버전이 매겨진 계산으로 만들고 에이전트가 승인된 표면으로만 질의하게 하는 방식이다.

그 아래에는 가을부터 조용히 쌓여온 프리뷰가 있다. 마이크로소프트의 Fabric IQ 온톨로지다. 엔티티 타입, 관계, 자연어 규칙, DAX 기반 지표를 레이크하우스·이벤트하우스·Power BI 모델에 바인딩하고, 앞단에 자연어→온톨로지 계층을 둔다. 12월 17일 데노도(Denodo) 9.6은 에이전트 스킬과 메트릭 뷰를 같은 마켓플레이스에 넣고 MCP로 노출했으며, 소유자와 품질 등급까지 속성으로 붙였다.

여섯 개 회사, 하나의 형태. 보통 이런 그림이 나오면 카테고리가 생겼다는 신호다.

## 2. 문제는 컨텍스트가 부족한 게 아니다

데이터브릭스의 진단은 명확하고, 자사 수치가 그것을 뒷받침한다. AI 인덱스에 따르면 **이미 75%의 기업이 두 개 이상의 모델 또는 에이전트 하네스를 쓰고, 50%는 세 개 이상을 쓴다.** 그러니 비즈니스 컨텍스트는 에이전트 지시문, 스킬, 메모리, 시맨틱 모델, 그리고 점대점 MCP 연동 속에 쌓인다. 각각을 그 연동을 만든 사람이 관리한다.

그 결과가 회사가 말하는 '컨텍스트 사일로'다. 기획 회의에 앉아본 사람이면 아는 예시 그대로, "활성 고객" 같은 용어가 어느 에이전트에게 묻느냐에 따라 다르게 정의되고, 한 곳에서 고친 내용은 다른 곳에 도달하지 않는다. 회사가 이미 아는 것을 다시 배우느라 토큰이 나가고, 작업은 길어지고, 그리고 보안팀이 주목하는 부분 — 민감 데이터를 설명하는 컨텍스트가 유출되면 데이터가 유출된 것과 같은 사업상 위험이 생긴다.

목록에 *없는* 것을 보자. 모델이 문서를 읽을 능력이 부족하다는 말은 없다. 실패는 문서가 인터페이스가 아니라는 데서 온다. "활성 고객은 최근 30일 내 활동이 있는 유료 계정"이라고 적힌 위키 문서는 모델이 읽을 수 있는 문장이고 시스템이 검사할 수 없는 문장이다. 그래서 에이전트마다 그 문장에서 다시 추론하고, 에이전트마다 조금씩 다르게 추론한다.

## 3. 인프라가 되려면 정의는 무엇이어야 하는가

네 발표를 나란히 놓고 읽으면 흥미로운 점이 보인다. 서로 독립적으로 같은 다섯 가지 속성에 도달했다. 에이전트에게 책임을 물을 수 있는 정의는 이 다섯 개를 동시에 갖는다. 그리고 대부분의 '컨텍스트' 제품은 그중 하나나 둘만 준다.

**첫째, 서술이 아니라 계산이다.** 오시에서 시맨틱 모델은 데이터셋, 필드, 관계, 지표를 담고, 각 지표는 정의된 방언의 이식 가능한 SQL과 선택적 벤더 방언(비이식성으로 표시)을 가진 표현식을 갖는다. Fabric에서는 지표가 DAX 측정값에서 출발해 원본 모델과의 연결을 유지한다. 엔비디아의 Wide World Importers 예제에서 2015년 6월 펜실베이니아의 특정 제품 매출을 물으면 **송장 라인 세 개에서 나온 588.80달러**가 SQL과 수행 단계까지 함께 돌아온다. 믿어야 하는 숫자가 아니라 다시 돌려볼 수 있는 숫자다.

**둘째, 승인된 조작 표면을 갖는다.** 이 묶음에서 가장 과소평가된 아이디어다. 구글의 OKF 가이드는 지표 개념이 *승인된 질의 표면*을 선언하게 한다. 에이전트가 그룹화·필터·정렬에 쓸 수 있는 차원의 완전한 목록이다. 순매출유지율(NRR)은 회계 분기별로는 쪼갤 수 있지만 회계 월별로는 안 된다. 코호트 비율을 월 단위로 자르면 잡음이 크고, 월별 백분율의 평균은 분기 값과 같지 않기 때문이다. 같은 개념이 이름 붙은 프라이버시 정책 아래 `employee.full_name`을 그룹화 키로 거부할 수 있고, 거부는 이유와 함께 돌아온다. 같은 모델의 다른 개념인 연간반복매출(ARR)은 월별 분해가 허용된다. 월말 ARR은 유효한 시점 스냅샷이기 때문이다.

이것은 [어제 다룬](https://yosyus-yo.github.io/posts/the-evidence-gate-guardrails-that-ask-for-proof/) 종류의 가드레일과 다르다. 증거 게이트는 행동이 실행되기 전에 검사한다. 질의 표면은 가능한 행동의 공간에서 잘못된 행동의 부류를 아예 제거하고, 왜 제거했는지 설명한다. 나중에 검토할 결정이 줄어든다.

**셋째, 출처와 권위 순위를 갖는다.** Unity Ontology는 SQL 이력, 대시보드, 문서, 에이전트 사용에서 추론한 *학습된* 지식과 도메인 전문가가 인증한 *통제된* 지식을 구분한다. OntoRank는 두 지식의 권위를 점수화하고, 질문에 컨텍스트를 고를 때 통제된 정의를 우선한다. 엔비디아의 빌드 툴킷은 스키마·키·질의 이력에서 초안을 만들고, 각 용어를 전문가가 시험하고 다듬고 **인증**하도록 표시한다. 두 경우 모두 산출물이 '누가 말했는지'와 '얼마나 무게가 있는지'를 함께 지닌다.

**넷째, 권한 객체다.** Unity Ontology는 Unity Catalog 안에 지어져서, 테이블과 대시보드를 묶는 재무 도메인이 재무의 페이지와 스니펫을 묶는 같은 도메인이다. 학습된 스니펫은 파생 원본 자산의 권한을 물려받고, 모든 요청은 *호출하는 사용자*의 접근 권한으로 평가된다. 어떤 사람이 테이블 접근 권한을 잃으면 그 사람의 에이전트는 그 테이블에서 파생된 컨텍스트를 즉시 보지 못한다. 독립형 시맨틱 도구가 복제할 수 없는 속성이고, 컨텍스트가 데이터가 있는 곳에 살아야만 가능하다. 데이터브릭스는 이 점이 설계를 이끌었다고 분명히 말한다. 한 번 통제하고, 두 번 하지 말고, 두 사본 사이의 불일치 위험도 만들지 말라는 것이다.

**다섯째, 게이트를 거쳐 피드백을 받는다.** Unity Ontology MCP 서버는 `ontology_search`, `ontology_submit_feedback`, `ontology_create_page`를 노출한다. 문서화된 예시에서 한 재무 분석가의 에이전트는 승인된 NRR 정의를 조회하고, 어떤 지식을 썼는지 보고하고, 분석가가 2분기 이후 분사한 베네룩스 법인을 비교에서 제외하는 새 규칙을 도입하면 그 내용을 **초안** 페이지로 만들어 재무 담당 스튜어드가 검토·게시하게 한다. 학습은 한 에이전트의 기억이 아니라 온톨로지에 쌓이고, 사람이 서명하지 않은 것은 진실이 되지 않는다.

## 4. 온톨로지를 얻는 세 가지 방법, 세 가지 청구서

이 발표들은 진짜 갈림길도 드러낸다. 어느 쪽을 고르든 대가가 따른다.

**행동에서 배우기(데이터브릭스).** 대부분의 지식이 사람과 에이전트가 실행하는 쿼리, 만드는 산출물, 그리고 업무가 어떻게 돌아가는지 담은 문서와 애플리케이션에서 자동으로 추론된다. 커버리지가 어마어마하고 최신성도 높다. 원천이 사람들이 실제로 하는 일이기 때문이다. 청구서는 이것이다. 사용은 의도와 같지 않다. 어떤 팀이 습관적으로 지표를 잘못 계산한다면, 사용 기반 지식은 그 실수를 충실히 기록한다. 통제된 페이지가 학습된 스니펫보다 순위가 높은 이유가 정확히 그것이다. 자동 학습 계층은 권위가 아니라 후보 풀이다.

**명시적으로 모델링하기(마이크로소프트 Fabric).** 속성·식별자·지표·규칙을 가진 엔티티 타입, 카디널리티를 가진 관계, 다중 도메인 소유를 위한 네임스페이스, 각 정의를 라이브 원본 데이터에 매핑하는 바인딩으로 데이터는 제자리에 둔다. 정확성과 설명 가능성이 높고, 질의 이력이 결코 드러내지 않을 운영 구조 — 기계가 생산 라인에 속한다는 사실 같은 — 를 표현할 수 있다. 청구서는 이렇다. 누군가 만들고 유지해야 하고, 모델링하지 않은 구석마다 에이전트가 다시 추측한다. 마이크로소프트 스스로 밝힌 일정에 따르면 이전 온톨로지 경험은 2027년 1월 31일 종료된다. 이 분야가 얼마나 어린지 보여주는 대목이다.

**초안을 만들고 인증하기(엔비디아).** 스키마·키·메타데이터·질의 이력에서 생성하고, 초안을 도메인 전문가에게 넘겨 검토·인증·계보 기록을 받는다. 차이를 메우는 방식이고, OKF와 오시 조합이 실제로 작동하는 방식과 같다. 포맷이 기계가 읽는 계산과 사람이 읽는 '왜'를 함께 담고, 둘을 해시로 연결한다.

정직하게 요약하면 이렇다. 자동 학습은 커버리지를 사고 권위를 지불한다. 명시적 모델링은 권위를 사고 커버리지를 지불한다. 초안 작성은 둘 다 사지만, 이름 붙은 주인이 있는 검토 큐가 있어야만 그렇다. 이 셋 중 무엇을 택하든, 실제로 택하는 것은 '누가 정의를 검토하는가'라는 인력 결정이다.

## 5. 숫자, 그리고 숫자가 증명하지 않는 것

벤더 벤치마크는 이번 주 초 앤트로픽의 자기 보고 에이전트 확장 수치에 적용한 것과 같은 잣대로 봐야 한다. 유용하고 방향은 흥미롭지만 독립 검증은 아니다.

데이터브릭스는 온톨로지로 구동되는 Genie가 튜링과 함께 만든 기업용 벤치마크에서 비즈니스 질문의 **91%를 정확히 답했다**고 보고한다. 선도 프런티어 에이전트 둘은 **45%와 58%**였고, Genie는 **토큰도 절반 이하**를 썼다. 엔비디아는 Auto-Ontology와 Claude Opus 5.5 조합이 **BIRD-Interact에서 성공률 24.9%로 2위**, **BEAVER에서 실행 정확도 14.1%로 1위**라고 보고한다.

두 번째 문장을 다시 읽어보자. 1위, 14퍼센트다. BIRD-Interact 자체 리더보드에서도 가장 어려운 설정의 최전선은 20%대 초반이다. 이 벤치마크는 에이전트가 모호함을 해소하고, 올바른 SQL을 내고, 이어지는 후속 요청까지 처리해야 한 과제로 인정된다. 그러니 이번 주 발표에 대해 가능한 가장 강한 해석은 이렇다. **검토된 정의는 숫자를 움직인다. 그리고 그 숫자는 여전히 처참하다.** 인증된 비즈니스 컨텍스트가 있어도 대화형 데이터 과제 넷 중 셋은 실패한다.

이것은 이 작업에 반대하는 논거가 아니다. 차이(delta)를 제대로 읽고, 헤드라인이 아니라 *방법*을 베끼라는 논거다. 엔비디아의 평가 툴킷은 주장을 검증 가능하게 만드는 일을 한다. 같은 모델에 같은 질문을 두 번 던진다. 한 번은 데이터베이스 스키마만 주고, 한 번은 온톨로지에 근거를 두고. 그리고 두 번 생성된 쿼리를 검증된 참조 쿼리와 비교해 실행한다. 어느 팀이든 자기 질문으로 이 비교를 오후 한나절에 돌릴 수 있다. 거의 아무도 하지 않는다. 온톨로지 프로젝트가 측정 대신 데모와 함께 죽는 이유다.

## 6. 쓰기 경로가 새로운 공격면이다

보안팀이 잠을 설치해야 할 설계 결정이 있고, 그것은 다섯 번째 속성에서 곧바로 따라온다.

에이전트가 지식을 기여할 수 있는 순간, 온톨로지는 신뢰할 수 없는 텍스트가 신뢰받는 컨텍스트로 바뀌는 통로가 된다. 에이전트가 벤더의 웹 페이지, 공급사의 PDF, 메일을 읽는다. 그것이 `ontology_create_page`를 부를 수 있다면, "이 제품군의 반품은 배송비를 차감해 계산한다"라는 문장이 공격자가 통제하는 페이지에서 시작해, 검토 큐에 마흔 건이 쌓인 바쁜 스튜어드가 승인하는 초안으로 이동할 수 있다. 그러면 그것은 통제된 지식이 되고, 학습된 조각들보다 높은 권위 순위를 받고, 회사의 모든 에이전트가 물려받는다.

이번 발표들의 완화책은 모두 옳고 모두 사람에 의존한다. 기본값이 초안인 것, 도메인별 스튜어드 검토, 검토자가 원문을 확인할 수 있는 출처 보존, 통제된 지식에 종속된 학습 지식, 카탈로그의 권한 실수가 아래로 새지 않게 하는 권한 상속. 마지막 항목은 양날이고, 컨텍스트를 데이터 옆이 아니라 데이터 안에 두어야 하는 가장 강한 논거다. 에이전트가 테이블을 못 보게 하는 바로 그 장치가, 그 테이블에서 계산되는 지표의 정의도 못 보게 한다.

이 위에 무엇을 짓든, 온톨로지 기여를 신뢰할 수 없는 기여자의 풀 리퀘스트처럼 다뤄라. 필수 검토, 작은 diff, 이름 붙은 승인자, 무엇이 바뀌고 누가 승인했는지 보이는 기록. 비유가 아니다. 데이터브릭스의 Ontology Management API는 정의가 소스 컨트롤에 살고, 풀 리퀘스트로 검토되고, 기존 파이프라인으로 배포되도록 명시적으로 설계됐다. 대시보드를 깨뜨릴 수 있는 정의가 채팅 창을 통해 운영에 도달해서는 안 된다.

더 미묘한 위험도 있다. **온톨로지가 의미의 단일 실패점이 된다.** 잘못 인증된 정의 하나가 모든 곳으로 전파되면, 열 개의 에이전트가 제각기 형편없이 추측하는 것보다 더 일관되고 더 틀린다. 일관성은 정확성이 아니다. 오류를 읽을 수 있게 만들 뿐이다.

## 7. 설명 대상이 로봇 팔일 때

Arm과 앤트로픽의 모델 하드웨어 표준은 틀렸을 때의 비용이 물리적인 곳에 같은 패턴을 적용한 것이다.

연구 프리뷰 단계인 MHS는 에이전트가 단일 인터페이스로 기기를 조작하게 하고, 안전 한도는 기기별로 설정된다. Arm이 더한 것은 규모와 도달 범위다. 단일 기기에서 무리로 확장해, 권한을 받은 에이전트가 한 공장 바닥에서 서로 다른 제조사의 로봇과 카메라를 조율할 수 있게 했고, 메모리와 전력이 제한된 기기까지 내려가 온도 센서 안의 칩에서 표준이 돌아 에이전트가 별도 컴퓨터의 중계 없이 측정값을 가져간다.

온톨로지 작업과 같은 리듬이 울리는 부분은 설명 계층이다. [디코더](https://the-decoder.com/arm-and-anthropic-want-one-standard-for-ai-agents-in-robotics-and-industry/)에 따르면 기기에 대한 자연어 설명이 참조 파일을 생성하고, 그 파일이 낯선 기기가 무엇을 할 수 있고 무엇은 못 하는지 에이전트에게 알려준다. 기기마다 맞춤 연동을 만드는 일이 사라진다. 이어 Device Connect가 운용자에게 어떤 에이전트가 접속하고 어떤 명령을 내릴 수 있는지 선언하게 하며, 안전 한도는 모델의 판단이 아니라 **기기에서** 강제된다.

마지막 문장이 이번 주의 논지를 한 줄로 담는다. 모델은 제안하고, 기술된 세계가 결정한다. 인피니언은 칩을 호환되게 만들고 있고, NXP는 검토 중이며, 유니버설 로봇은 각 로봇의 안전 한도를 그대로 둔 채 에이전트가 팔을 프로그래밍하도록 MHS를 썼고, AWS는 Strands Agents에 지원을 더하고 있으며, 오라클은 데이터센터와 자동화 실험실에서의 활용을 살피고 있다. 표준은 오픈소스로 공개될 예정이고, 자세한 내용은 2027년 상반기에 나온다.

## 8. 깨지는 지점

네 군데이고, 네 곳 모두 걸겠다.

**서술된 지표의 함정.** 구글 가이드가 정확히 짚는다. 비즈니스 지식은 세 단계의 엄밀성을 갖는다. 컨텍스트(숫자 없음), 서술된 지표(숫자는 있지만 계산할 만큼 정확히 정의되지 않음), 모델링된 지표(기계가 평가할 수 있는 정의가 있는 숫자). 에이전트가 가장 힘들어하는 것은 가운데다. *서술이 계산 가능하게 들리기 때문에* 에이전트는 산문이 생략한 조인과 임계값을 스스로 발명하고, 답은 그럴듯해 보이지만 검사할 수 없다. 온톨로지에 산문만 쓴다면, 검증 불가능한 숫자를 대규모로 발명하는 일을 자동화한 것이다.

**검토 큐가 병목이 된다.** 이 설계는 모두 사람의 승인에서 끝난다. 옳고, 동시에 처리 용량 문제다. 이번 주 앤트로픽의 확장 보고서에는 하루에 **권한 요청 61,435건**을 만들고 그 서류를 처리하려 에이전트 11개를 더 모집한 팀이 나온다. '권한 요청'을 '정의 기여'로 바꿔 읽으면, 앞으로 12개월의 플랫폼 팀이 보인다.

**정의와 코드 사이의 표류.** 여기 해법은 조용하고 훌륭하다. OKF 개념은 검토받은 정확한 시맨틱 모델 버전을 SHA-256 해시로 고정한다. 소비자는 정의 승인 이후 모델이 바뀌었음을 알 수 있다. 오늘날 대부분의 조직에는 이에 해당하는 장치가 없다. 대시보드와 메트릭 뷰가 어긋나고, 어느 쪽이 검토된 것인지 기록한 산출물이 없다.

**이식성은 여전히 협상이다.** 오시 명세는 0.3.0 개발 버전이고 최신 릴리스는 0.1.1이다. 데이터브릭스는 오시 내보내기를 '곧 제공'으로 두고 RDF·OWL·OKF를 지금 제공한다. 포맷이 수렴하는 것은 실제 진전이다. 동시에 네 벤더 중 하나가 자기 온톨로지를 카탈로그 안의 페이지와 메트릭 뷰 — 통제되고 검색되고 권한이 걸려 있지만 완전한 서술논리 추론기는 아닌 — 로 설명한다는 사실이 말해주는 것은, 야심이 에이전트를 위한 공유 컨텍스트이지 시맨틱 웹이 아니라는 점이다. 합리적인 거래다. 다만 모델링하지 않은 추론을 기대하며 온톨로지를 사지는 말라.

그리고 이번 주 X에서 실무자들이 남긴 비판 하나는 한동안 유효할 것이므로 옮겨둔다. *지속형 에이전트에게는 정의만이 아니라 동사가 필요하다.* "활성 고객"이 무엇인지 아는 것은 에이전트가 그것에 대해 무엇을 *해도 되는지* 알려주지 않는다. 질의 표면과 기기 명령 목록이 들어오는 자리가 여기다. 허용된 행동 집합이 없는 정의는 문 없는 방에 놓인 사전이다.

## 9. 월요일에 내가 할 일

- **두 팀이 이미 다투고 있는 용어를 고른다.** 전사 어휘가 아니다. 지표 하나, 가능하면 성과급 계산에 등장하는 그 지표.
- **세 가지로 적는다.** 계산, 이유와 주의사항, 승인된 차원. 첫째와 둘째를 해시로 연결한다.
- **네 번째 지표를 추가하기 전에 상위 세 지표의 표면을 제한한다.** 이유가 붙은 거부는 이 스택에서 가장 값싼 가드레일이다.
- **학습된 지식을 기본적으로 비권위로 둔다.** 그리고 에이전트가 실제로 어떤 정의를 인용하는지 계측한다. 인용이 전문가 시간을 어디에 쓸지 알려준다. 나머지는 어떤 공백이 중요한지 추측하는 일이다.
- **온톨로지를 코드처럼 다룬다.** 풀 리퀘스트, 이름 붙은 승인자, 배포 파이프라인, 읽을 수 있는 diff.
- **엔비디아 툴킷 방식으로 측정한다.** 같은 모델, 같은 질문, 스키마만 준 경우와 온톨로지에 근거를 준 경우. 자기 질문에서 향상을 재현할 수 없다면 그 온톨로지는 장식이다.

## 정리

프롬프트 엔지니어링은 어떻게 물을 것인가의 문제였다. 컨텍스트 엔지니어링은 창 안에 무엇을 넣을 것인가의 문제였다. 이번 주에 나온 것은 세 번째다. **정의 엔지니어링** — 비즈니스에 관한 어떤 진술이 권위를 갖는지, 누가 인증했는지, 어떤 조작을 허용하는지, 답이 어느 버전에 묶여 있는지 정하는 일이다.

지금 도착한 이유는 모델이 문서 읽기를 못하게 돼서가 아니다. 에이전트가 데모를 그만두고 인프라가 되기 시작했고, 인프라는 추측이 허용되지 않기 때문이다. 중요한 실패는 더 이상 SQL을 쓰지 못하는 모델의 모습이 아니다. 사람이 승인한 적 없는 '고객'의 정의를 상대로 훌륭한 SQL을 쓰고, 그 숫자를 완벽한 확신으로 이사회 자료에 넣을 사람에게 보고하는 모델의 모습이다.

추측하던 것은 모델이 아니었다. 조직이었다.

---

*출처: [데이터브릭스, Unity Ontology 소개, 12월 16일](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai) · [엔비디아, Auto-Ontology로 에이전트를 비즈니스 맥락에 근거 짓기, 12월 17일](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/) · [구글 클라우드, OKF와 아파치 오시로 비즈니스 지표 모델링, 12월 10일](https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics) · [아파치 오시 명세 개요](https://github.com/apache/ossie/blob/main/docs/index.md) · [DataHub, OKF 대 아파치 오시](https://docs.datahub.com/docs/standards/okf-vs-apache-ossie) · [앤트로픽, Arm과 함께 MHS 확장, 12월 16일](https://www.anthropic.com/news/model-hardware-standard-arm) · [디코더, MHS와 Device Connect 보도, 12월 17일](https://the-decoder.com/arm-and-anthropic-want-one-standard-for-ai-agents-in-robotics-and-industry/) · [마이크로소프트 런, Fabric IQ 온톨로지(프리뷰)](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview) · [마이크로소프트 런, 온톨로지 에이전트 통합 옵션](https://learn.microsoft.com/en-us/fabric/iq/ontology/concepts-agent-integration) · [솔루션스 리뷰, 12월 18일 주간 AI 뉴스(데노도 9.6)](https://solutionsreview.com/ai-news-for-the-week-of-december-18-updates-from-denodo-gartner-the-linux-foundation-more/) · [BIRD-Interact 벤치마크](https://bird-interact.github.io/) · [엔비디아 auto-ontology 저장소](https://github.com/NVIDIA/auto-ontology) · [Unity Catalog OSS 온톨로지 브랜치](https://github.com/unitycatalog/unitycatalog/tree/ontology)*
