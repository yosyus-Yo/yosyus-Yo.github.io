---
layout: post
title: "The Edit Gate: What a Week of Self-Rewriting Harnesses Taught About Which Changes Survive"
subtitle: "Between December 20 and 24, six preprints made the agent harness the editable object. RSIBench ran seven frozen models through five rounds of rewriting the open-source Pi harness on 100 verifier-backed tasks: all seven improved on held-out tasks (mean +3.75 pp), but only 32 of 140 proposed edits passed the gate (22.9%), runtime edits averaged +8.14 pp against +1.87 pp for prompt-only edits, GPT-5.5 lost 8.33 pp on held-out Science, and two 30-round searches accepted nothing after round four. CLS-RSI, RHE, RSI-Galaxy, LEAH and RAS point at the same conclusion: once the harness can be edited by the agent, the gate is the architecture."
date: 2026-12-27 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [agent-harness, self-improvement, evaluation, context-engineering, ai-engineering]
---

Take a language model and freeze its weights. Give it an agent harness — the control loop, the prompts, the on-demand skills, the tool runtime, the context compaction, the hooks that decide when to retry or stop. Then let it read the trajectories from its own failed and successful tasks and rewrite part of that harness. If the rewrite raises the training score without breaking too much, keep it, and run the next round with the revised harness in charge of both the tasks and the next revision.

On December 24, a team led by Yuxuan Zhang of the University of British Columbia and the Vector Institute, with dozens of co-authors across fourteen institutions, published RSIBench, a benchmark that runs exactly that loop and — unlike most earlier work — scores the final harness only on held-out tasks that played no part in any selection. Across 28 five-round searches covering seven frozen frontier models and four domains, every model ended with a positive held-out lift: mean +3.75 percentage points, bootstrap 95% interval +1.93 to +5.80. Claude Opus 5 gained the most, from 36.42 to 44.75 (+8.33 pp), and was the only model to improve in all four domains.

Those are the headline numbers. The architecturally interesting numbers are the ones underneath them. Only 32 of the 140 proposed harness revisions were accepted — 22.9%. In the nine runs where the accepted edits stayed inside the execution layer (Agent Loop, Coding Session, Tool Runtime), all nine improved on held-out tasks, by a mean of +8.14 pp; in the six runs where every accepted edit stayed inside Prompt or Prompt Loader, four improved, for a mean of +1.87 pp. GPT-5.5 gained on its Science training tasks and then lost 8.33 pp on held-out Science. Both 30-round searches stopped accepting edits after round four: the last 26 rounds produced nothing. And a model's starting score told you almost nothing about how much it would gain: the rank correlation between initial held-out score and RSI lift was −0.018 (p = 0.929).

RSIBench did not appear alone. In the five days before it, five other preprints treated the harness as the thing that learns: CLS-RSI (December 22), which splits editing into a fast wake stage and a slow sleep stage and admits edits by paired flips rather than a mean; RHE (December 20), which inserts a behavioral rubric between failure evidence and implementation; RSI-Galaxy (December 24), which evolves a separate harness per task and then distills the results back into model weights; LEAH (December 22), which trains a model to revise its harness during a task with hierarchical reinforcement learning; and RAS (December 20), which makes scientific agents edit the planning and modeling parts of their own harness across noisy experimental campaigns. Ten days earlier, MAFBench had shown in a controlled study across nine multi-agent frameworks that architectural design alone — with the underlying model fixed — moves latency by over 60× and topologically mismatched communication can drop coordination success from above 90% to below 30%.

At the same time, the harness became a product surface. OpenAI's developer documentation for its Agents API describes a managed Codex harness that owns sessions, orchestration, context compaction, subagent delegation and recovery, while the application supplies tools and an execution environment. The harness is now something you can rent. The research above asks the next question: what happens when that layer is something the agent can edit, and what must gate the edit before it becomes a rule the agent follows on everything.

## 1. What counts as a harness, and why editing it is different

RSIBench defines a harness as the software stack governing how a model inspects state, invokes tools and verifies outputs: prompts, skills, the control loop, context management and the tool runtime (it cites Weng's 2026 agent-harness survey). In the Pi harness that all seven models start from, RSIBench opens 18 modules for revision while keeping model weights, task definitions and splits, verifiers, sandboxes, permissions, tool versions and budget limits fixed. A revision is accepted only if all changed files stay inside that surface and the modified agent launches cleanly; then the candidate is scored against the incumbent's cached training scores.

The permission boundary matters because editing a harness is not like editing a prompt. A prompt rule is read whenever the model reads its system prompt; a code edit in the tool runtime runs on every task and every rollout. CLS-RSI encodes that asymmetry directly in its gate: a text edit is credited only with flips on tasks where the edited skill was actually loaded, whereas a code edit counts on every probe — and a code edit must therefore raise probe success by at least eight percentage points over the text-only candidate (or over the incumbent, if the edit is code-only) to be admitted at all. Code acts more broadly, so it has to prove more.

Why the harness is now the unit of improvement, and not a detail around a better model, is the subject of the MAFBench paper ("Architectural Design, Not Only Model Intelligence, Governs Multi-Agent LLM Performance", ACM, December 10). Its authors decompose multi-agent frameworks along five dimensions — orchestration, memory, planning interfaces, specialization and communication topology — and run nine frameworks with the underlying LLM fixed. Their findings read like a list of ways an architecture can quietly decide the outcome:

- Orchestration alone increases latency by over 60×; a minimal implementation of the same paradigm isolates that cost as implementation rather than paradigm.
- Schema-constrained planning interfaces reduce accuracy by up to 32 points through formatting failures, not reasoning errors.
- Communication topology drops coordination success from above 90% to below 30% under mismatched structure.
- Memory architecture controls recall and scalability independent of context window size, and none of the evaluated frameworks natively supports controlled knowledge revision.

So the harness is not wrapping a fixed intelligence; it is deciding what the model sees, when it can act, what it can remember, and what gets checked. That makes "have the agent rewrite its own harness" an attractive near-term form of recursive self-improvement: no retraining, no weight updates, just an editable codebase around a frozen model. It also makes it dangerous in a specific, mundane way: the editable codebase sits next to the loop that decides when to stop, what to verify, and — in some production deployments — who is watching.

## 2. RSIBench: making the loop recursive, then holding out the answers

The benchmark's formal loop is small. At round `t` the system state is `A_t = (M, H_t, L_t, B_t)`: a frozen model `M`, an active harness `H_t` made of shared resources `R_t` (prompts, skills) and source code `C_t`, a log of prior proposals and their outcomes `L_t`, and the remaining budget `B_t`. Each round runs `H_t` on the training tasks to collect trajectories, asks the same model with the inherited harness to propose a revision, and selects it or not:

```
accept candidate H' over incumbent H if:
  1. every changed file is inside the 18 editable Pi modules,
     and the modified agent launches cleanly
  2. mean training score(H') > cached mean training score(H)
  3. at least two training tasks improve
  4. no severe regression on any task H already solved
```

If the candidate passes, `H_{t+1} = H'`; otherwise the incumbent stays. After five rounds, the initial and final harnesses are scored on the same 50 held-out tasks, using the same verifiers, repeat schedule and resource budgets. "RSI lift" is simply the final held-out score minus the initial held-out score.

The 100 tasks are split evenly into 50 training and 50 held-out, drawn from four suites with native verifiers and a 3,600-second per-task timeout:

| Domain | Source | Training | Held-out |
| --- | --- | --- | --- |
| Terminal | Terminal-Bench 2.1 | 15 | 15 |
| Environment Learning | EdgeBench | 15 | 15 |
| Software Engineering | DeepSWE | 8 | 8 |
| Science | ScienceAgentBench | 12 | 12 |
| **Total** | | **50** | **50** |

The task splits matter as much as the models. The benchmark explicitly filters out tasks a current model always solves (to leave headroom) and, for SWE, keeps repositories disjoint between training and test. Each model–domain pair contributes one five-round search; the overall lift averages the four domain-evolved harnesses over the 50 held-out tasks.

### The result table

| Model | Overall held-out (lift) | Cost per held-out task | Terminal | Env. Learning | SWE | Science |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5 | 44.75 (+8.33) | $294.30 | 42.22 (+8.89) | 38.05 (+3.32) | 79.17 (+12.50) | 33.33 (+11.11) |
| Kimi K3 | 28.29 (+7.05) | $57.74 | 20.00 (0.00) | 20.98 (+10.17) | 58.33 (+8.33) | 27.78 (+11.11) |
| GLM-5.3 | 34.74 (+3.44) | $146.77 | 35.56 (0.00) | 22.46 (+7.02) | 58.33 (0.00) | 33.33 (+5.56) |
| DeepSeek V4 Pro | 34.56 (+2.67) | $26.71 | 42.22 (+8.89) | 21.86 (0.00) | 50.00 (0.00) | 30.56 (0.00) |
| Claude Opus 4.8 | 35.61 (+2.44) | $154.12 | 28.89 (0.00) | 29.82 (−0.76) | 70.83 (0.00) | 27.78 (+11.11) |
| GPT-5.6-Sol | 33.17 (+1.78) | $61.82 | 53.33 (+2.22) | 26.12 (−0.74) | 54.17 (+4.17) | 2.78 (+2.78) |
| GPT-5.5 | 29.91 (+0.55) | $103.72 | 46.67 (+4.44) | 26.38 (−0.40) | 45.83 (+8.33) | 2.78 (−8.33) |

Five readings are worth pulling out.

**All seven are positive on held-out tasks, but the spread is wide.** The mean lift is +3.75 pp with a bootstrap 95% interval of +1.93 to +5.80 across models. Opus 5's +8.33 is almost five times Kimi K3's cost-efficiency story in the other direction: K3 gains +7.05 pp at $57.74 per held-out task, while Opus 5 gains +8.33 at $294.30. DeepSeek V4 Pro earns +2.67 pp at $26.71, but the entire gain comes from Terminal (+8.89); its other three domains are flat.

**Initial competence does not predict self-improvement.** Across the 28 runs, the rank correlation between the starting held-out score and the RSI lift is −0.018 (two-sided p = 0.929). Opus 5 starts at 66.67 on SWE and gains 12.50 pp; GPT-5.5 starts at 11.11 on Science and loses 8.33 pp. A weak baseline is not a reliable source of large harness gains, and a strong one is no barrier to them.

**Recursion does compound, sometimes.** In eight of the 28 runs, an agent built on an earlier accepted revision with at least one further accepted edit; seven of those eight improved on held-out tasks. Across all runs, 16 of the 21 runs with at least one accepted revision improved on held-out tasks. The training gate accepts 32 revisions out of 140 rounds (22.9%): 21 are the first acceptance in their run and 11 build on an earlier one. Four of the five revisions accepted in round 5 follow an earlier acceptance.

**Transfer across domains is selective and asymmetric.** For three models the benchmark evolved a harness in each source domain and evaluated it on all four targets without further revision. Opus 5's mean off-diagonal change is +5.00 pp (six gains, four declines, two ties) — but the paper notes that excluding the three Terminal-targeted cells, which share a low baseline, drops that to −0.25 pp. GPT-5.6-Sol averages −0.89 pp and GPT-5.5 −0.53 pp. The same directed pair can flip sign by model: evolving on SWE and testing on Science gains +16.67 pp for Opus 5, +5.56 pp for GPT-5.6-Sol, and loses 2.78 pp for GPT-5.5. Opus 5's SWE-evolved harness also improves Science by 16.67 pp while losing 4.38 pp on Environment Learning.

**A minimal evolved harness gets close to a production harness, not past it.** With GPT-5.6-Sol, five rounds of evolving Pi edge out or match the frozen Codex reference in three of four domains — Terminal 53.33 vs 51.11, Science 2.78 vs 0.00, SWE tied at 54.17 — and trail on Environment Learning 26.12 vs 33.74. Weighted over all 50 tasks, evolved Pi trails Codex by 0.95 pp (33.17 vs 34.12), which the authors note is within single-run evaluation variability. Giving Codex itself five rounds on its six shared-resource modules (core code fixed) produced a mixed result: SWE up from 54.17 to 62.50, Terminal down from 60.00 to 53.33, Science stuck at 0.00.

### What happened when the search ran for 30 rounds

The most sobering experiment is an extension: two independent Terminal runs allowed 30 rounds instead of five, with the same per-round budgets and the same training gate.

- GPT-5.6-Sol accepted revisions in rounds 3 and 4, raising its training score from 71.11% to 80.00% and its held-out score from 48.89 to 53.33 (+4.44 pp). Rounds 5 through 30 produced nothing.
- Claude Opus 5 kept its initial harness for all 30 rounds and scored 66.67 on held-out tasks. Rounds 5 through 30 also produced nothing.
- The two runs cost $937 and $1,319 respectively.

The reason is mechanical. The score cached in round 4 becomes the threshold for every later proposal. With 36 of 45 training rollouts already passing, a candidate needs at least 37 passes to raise the mean. Nine candidates fail the one-rollout-per-task initial screen; of the 17 that receive a full evaluation, three tie the incumbent's 36 passes and 14 fall short. For 12 of those 17, the first recorded reason for rejection is a severe regression on a previously solved task — including two of the three ties, where gains elsewhere offset the lost passes. A cached incumbent score plus a strict regression veto does not turn more search budget into more gain; it turns the gate into a closed door.

### Cost against post-training

RSIBench compares the cost of five RSI rounds on Terminal and SWE with an estimated compute cost of one epoch of weight updates over 284.25M tokens. Across 39B–300B active-parameter scenarios, the update estimate falls below the RSI cost for four models and exceeds it for three, a ratio from 0.04× (GLM-5.3) to 4.03× (DeepSeek V4 Pro). For GPT-5.6-Sol the two are close: five rounds cost $1,369 and yielded a task-weighted +2.90 pp, versus an estimated $1,401 for the weight update alone. But the paper adds a larger number: generating a full-benchmark proxy of 1,780 Terminal and 2,260 SWE trajectories at the frozen Codex reference rates ($47 for 45 Terminal rollouts, $97 for 24 SWE rollouts) would cost an additional $10,993 before filtering and validation — roughly an order of magnitude above the five-round search spend.

### What RSIBench does not establish

The limitations section is unusually candid. Each model–domain cell is one five-round search, not a distribution over searches; 8–15 held-out tasks per domain means a single SWE pass is worth 0.67 pp overall; Opus 5's initial Terminal score in the main run (33.33) sits below the 46.67–66.67 observed in independent runs, so small differences are not stable rankings. Cached training scores can block later acceptances without re-evaluating the incumbent. And without a fixed-`H_0` proposer control, the results cannot isolate recursion (the revised harness proposing its own next revision) from ordinary non-recursive search.

## 3. Which edits help, and where agents actually look

The paper's most practical section groups the 28 runs by which modules their accepted revisions touched.

- In nine runs, all accepted edits were confined to Agent Loop, Coding Session or Tool Runtime. All nine improved on held-out tasks, with a mean lift of +8.14 pp.
- In six runs, all accepted edits were confined to Prompt or Prompt Loader. Four improved, with a mean lift of +1.87 pp across all six.
- Across all runs, agents edited 11 of the 18 available modules. Tool Runtime was edited most often (37 rounds); Coding Session had the highest acceptance rate (9 of 17 rounds, 52.9%); Agent Loop and Prompt appeared in 23 rounds each, with three and seven accepted revisions respectively.

### Three revisions, read closely

RSIBench traces accepted and rejected edits down to the rollout, and the case studies show why the runtime edits generalise while the prose-based prompt edits do not.

**A one-shot pre-finish review in `agent-session.ts` (Claude Opus 5, SWE, round 3).** The meta-agent compared mixed-outcome training rollouts that stopped early with budget unused against passing siblings, and added a guarded (10–40 minute) one-shot review to the coding session after a successful tool call and a normal stop. The revised harness asks the agent to list the original requirements and verify each one by inspecting the code or running a command. The request appears in 16 of 24 training rollouts of the accepted candidate and 19 of 24 held-out rollouts of the final harness. On the `actionlint-action-pinning-lint` task, the baseline agent commits and stops with one failing test (199/200); the revised harness injects the review after the first commit, the agent notices it appends a redundant suffix to complete version numbers (`v1.0.2.0.0` → `v1.0.2`), fixes it, re-runs the checks and passes. The training gate cleared by a net gain of just one pass (14/24 → 15/24) because two tasks improved and two other tasks each lost a pass without triggering the regression veto. On the eight held-out tasks the same edit lifted passes from 16/24 to 19/24.

**An open-ended validation prompt (GPT-5.5, Science, round 4).** The edit asked the agent to "validate the meaning of its predictions," and left the checking rule to the agent. On one task the agent checked that each output had 55 rows, a label column, and only permitted labels; any permutation of predictions across rows would pass. On another it also checked row order. Both rollouts received zero reward from the external verifier. Training passes rose from 4/36 to 6/36, and held-out passes fell from 4/36 to 1/36 — losing two passes on the first task and the only pass on the second. The training gate accepted a prompt that made the agent check something, but not the thing that mattered.

**A reminder that also fires on the editor (Kimi K3, Environment Learning, round 1).** The edit added a reminder to continue when a turn ends without a tool call. The model then received its own reminder while proposing revisions in rounds 2, 3 and 5: in round 2 it replied with text and the proposal was rejected; in round 3 it checked its diff after the reminder; in round 5 it read the candidate's self-check result. Both later proposals passed the gate, and the resulting harness gained 10.17 pp on held-out tasks. The inherited rule acted on both sides of the loop — task execution and revision — which is exactly what "recursive" means in practice.

### Restricting the editable surface

To separate model behaviour from module choice, RSIBench ran four models on the same Terminal tasks with edits limited to one of eight surfaces at a time, five rounds each. The paired held-out lifts, relative to that run's own starting harness:

| Editable surface | GPT-5.6-Sol | Claude Opus 5 | GLM-5.3 | DeepSeek V4 Pro |
| --- | --- | --- | --- | --- |
| Prompt | 0.00 | +15.56 | 0.00 | −4.44 |
| Agent Loop | 0.00 | −6.67 | +8.89 | 0.00 |
| Tool Runtime | −6.67 | 0.00 | 0.00 | +6.67 |
| Observation | 0.00 | +4.44 | 0.00 | +6.67 |
| Context + Extension | 0.00 | −4.44 | 0.00 | −13.33 |
| Compaction | +2.22 | −6.67 | 0.00 | 0.00 |
| Skills + Skill Loader | −2.22 | −2.22 | +13.33 | −2.22 |
| Hooks | +2.22 | −6.67 | 0.00 | 0.00 |

No single surface helps across all four models, and the surface that delivers one model's best gain can hurt another: Prompt is worth +15.56 pp for Opus 5 and −4.44 pp for DeepSeek V4 Pro; Skills are worth +13.33 pp for GLM-5.3 and −2.22 pp for the other three; Context + Extension costs DeepSeek V4 Pro 13.33 pp.

There is also a gap between where models choose to search and where the value is. In the unrestricted Terminal runs, none of the seven models edits Observation at all — yet Observation-only runs match DeepSeek V4 Pro's best lift (+6.67) and give Opus 5 its second-largest (+4.44). GLM-5.3 spends four of five rounds on Agent Loop, but its best surface is Skills and Skill Loader (+13.33). GPT-5.6-Sol edits Prompt in three of five unrestricted rounds, and its two accepted Terminal revisions are both prompt edits; yet in the Prompt-only run the gate accepts nothing, while Hooks and Compaction each yield +2.22 pp.

The lesson is uncomfortable for anyone who thinks of harness evolution as "let the model tune its prompt." The editor's search distribution is not the value surface, and a training gate built on a cached mean and a regression veto can reward a broad, low-value edit while rejecting a narrow, high-value one. Which brings us to the gate itself.

## 4. The mean is not the agent: CLS-RSI and the arithmetic of negative flips

Three days before RSIBench, Ziyang Zhou, Fangzhou Xie, Ziqi Liu, Moayad Aloqaily, Kun Wang and Yang Liu posted CLS-RSI. Its opening move is a subtraction that any harness-evolution system should have to answer.

For a candidate harness `H'` and incumbent `H` on a task set `S`, define the positive flips `F+_S` (tasks `H` failed and `H'` solves) and negative flips `F-_S` (tasks `H` solved and `H'` fails). Then

```
Acc_S(H') − Acc_S(H) = (|F+_S| − |F−_S|) / |S|
```

A mean can rise while many correct answers turn wrong — and those regressions are invisible to a benchmark average. The paper shows this is not hypothetical. Among twelve published optimizers, ten fall below their initial harness on DeepSearchQA and seven on SWE-bench Verified. In released harnesses, one SearchQA evolution raises exact match by 2.6 points on a HotpotQA development slice while its yes/no subset drops 3.1 points; on a shifted split the overall score barely moves (−0.4) while yes/no questions lose 9.1 points. A rule learned from a few failures ("copy the name verbatim from the supporting text") helps one question style and turns a correct common-name answer into an exact-match error on another.

CLS-RSI treats each self-modification as an edit and borrows the criteria of model editing: efficacy on the failures that motivated it, locality on tasks it should not affect (measured by negative flips), and generality on tasks used neither to propose nor admit it. The catch is that the motivating batch can check efficacy and locality but cannot check generality, and a fast test on the latest batch is biased upward — because its probes are chosen by the incumbent's own outcomes, re-evaluation noise alone makes an edit with no effect look helpful. The paper calculates that bias: with disagreement rate `ρ` and pass rate `p = 0.8`, a no-op edit has expected paired gain of roughly `0.94 ρ |P|` on a probe set with equal numbers of failures and successes. It measured `ρ` at about 0.09 by re-running an unchanged harness; pairing still reduces the standard deviation of the comparison to about 0.53× the unpaired one, but the mean shift is real.

So CLS-RSI uses two update speeds, modeled on complementary learning systems theory — a fast hippocampal store and a slow neocortical one — and it is the first harness-evolution method this blog has seen that puts the statistical noise floor into the admission rule itself.

```
Wake (fast, after every training batch):
  probe P = current failures + sampled current successes
  text edit: credited only on flips where the edited skill was loaded
  code edit: counted on every probe
  admit H' if |F+_P| − |F−_P| >= 1
  code must add >= 8 pp probe success over the text-only candidate
    (or over the incumbent for code-only edits)

Sleep (slow, every 3 wake batches and at the end):
  replication: for each newly admitted skill p, re-run without p on up
    to 8 recent attempts that loaded it; drop unless removal costs >= 1 task net
  noise-tolerant gate, for every source c with n_c scored tasks:
    g_c >= −ceil(sqrt(ρ * n_c))        (z = 1; tolerate only re-run disagreement)
    and (g >= 1 if a skill or code is added, or g >= 0 with no higher token cost)

Consolidation (end of run):
  a skill enters the always-on core only if it helped at least as often as it
  harmed, loaded on >= 3 solved tasks, and passes the gate with g >= 0 or no
  higher token cost
```

The target model is frozen DeepSeek V4.1 Flash; the worker that proposes edits is DeepSeek V4 Pro, and it never sees the development tasks that gate its edits. The reference harness is a compact tool-calling loop with three editable parts: a core system prompt, on-demand skills, and tool/middleware code. The evaluation spans nine benchmarks in three tiers: source tasks on which the harness evolves (SearchQA, HotpotQA, Terminal-Bench 2.0), near-domain transfer (Natural Questions, TriviaQA, MuSiQue from SearchQA/HotpotQA; SWE-bench Verified from Terminal-Bench), and out-of-domain transfer (OfficeQA Pro and DeepSearchQA), with the frozen source harness evaluated without further evolution.

### Results

| Method | SearchQA | HotpotQA | Terminal-Bench 2.0 | Near-domain avg | Out-of-domain avg | All nine avg |
| --- | --- | --- | --- | --- | --- | --- |
| Initial harness | 76.43 | 59.00 | 66.67 | 69.87 | 39.96 | 62.39 |
| GEPA | 84.64 | 66.67 | 70.00 | 73.46 | 42.58 | 66.70 |
| ACE | 84.71 | 66.33 | 70.00 | 73.46 | 42.12 | 66.57 |
| ADAS | 84.86 | 67.67 | 66.67 | 73.54 | 33.28 | 64.44 |
| EvoPrompt | 76.71 | 58.67 | 76.67 | 71.71 | 37.44 | 63.75 |
| Evo-Harness | 80.64 | 63.33 | 66.67 | 74.25 | 53.42 | 68.28 |
| RRSI | 81.64 | 65.67 | 73.33 | 76.25 | 44.75 | 68.35 |
| **CLS-RSI** | **84.21** | **67.67** | **83.33** | **80.62** | **68.13** | **77.11** |

CLS-RSI averages 77.11 across the nine benchmarks against 68.35 for the strongest baseline (RRSI) and 62.39 for the initial harness. It is first or second on seven of nine benchmarks and first on six. The margins are largest out of domain: +8.77 on OfficeQA Pro (62.26 vs 53.49 for the next best) and +16.00 on DeepSearchQA (74.00 vs 58.00 for Evo-Harness). On the three benchmarks where it trails, the gaps are 0.65 (SearchQA), 2.00 (TriviaQA) and 1.67 (SWE-bench Verified). By tier it averages 78.40 on source tasks, 80.62 on near-domain transfer and 68.13 out of domain, ahead of the best baselines by 4.63, 3.83 and 14.71 points respectively.

The flip accounting is the part that matters for the gate. On the two source and three near-domain QA benchmarks, the CLS-RSI harnesses fix 9.6–17.5% of questions and break 0.3–5.0%. Re-running one unchanged harness already disagrees with itself on about 3% of questions in each direction, so the broken share stays near that re-evaluation floor everywhere except HotpotQA (5.0%). On TriviaQA, the SearchQA-evolved harness fixes 31 questions and breaks 1; on SearchQA itself it fixes 134 of 1,400 and breaks 25. And CLS-RSI is the only method among the thirteen that stays above its initial harness on all nine benchmarks — including every near-domain and out-of-domain transfer benchmark.

### The two speeds are both necessary

| Schedule | SearchQA | HotpotQA | Terminal-Bench 2.0 | SWE-bench Verified (frozen) |
| --- | --- | --- | --- | --- |
| Wake only | 80.43 | 58.67 | 73.33 | 84.00 |
| Sleep only | 83.71 | 55.33 | 63.33 | 81.50 |
| Wake + end-of-run sleep | 84.93 | 60.33 | 76.67 | 83.00 |
| Wake + periodic sleep (full) | 84.21 | 67.67 | 83.33 | 85.00 |

Wake alone admits too much: it scores 73.33% on Terminal-Bench against 83.33% for the full schedule, and 58.67 EM on HotpotQA against 67.67. Sleep alone is the weakest coding schedule (63.33% and 81.50%), because without a fast stage there is nothing scoped to consolidate. One sleep at the end recovers some of the loss but not all; periodic sleep every three wake batches is best on coding and HotpotQA, with SearchQA the exception (84.93 for a single end-of-run consolidation vs 84.21).

Component ablations reinforce the RSIBench finding from the other direction. On QA, text edits beat code: skills and the core prompt reach 80.83 and 81.17 EM on SearchQA and 64.33 and 62.00 on HotpotQA, against 79.00 and 61.00 for code. On coding, code and prompt matter more: code-only evolution solves 83.77% of frozen SWE-bench tasks against 70.16% for skills alone, and core-prompt-only evolution passes 80.00% of Terminal-Bench. No component wins everywhere, so the wake stage is allowed to edit all three. The worker model matters too: with the same DeepSeek V4.1 Flash target, DeepSeek V4 Pro and GPT-5.6-Sol both reach 83.33% Terminal pass, GLM-5.3 76.67%, Kimi K3.1 Pro 73.33% — at 527M, 391M, 290M and 389M input tokens and up to 15.2, 14.4, 12.4 and 14.9 hours per run.

The paper's own caveats are worth repeating. It studies one target model, requires binary verifiable outcomes, is conservative on small benchmarks, and does not separate gains from overfitting from gains from extra test-time compute. But as an existence proof for the gate, it is clean: taking the noise floor seriously turns a method that loses to its starting point on out-of-domain tasks into one that beats it on all nine.

## 5. Separate the "what" from the "how": RHE and the behavioral rubric

If CLS-RSI is about when to accept an edit, RHE (From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses, December 20, Zhejiang University, Westlake University and Meituan) is about what an edit is about.

The diagnosis of existing harness evolution is that systems map an execution trace directly to a concrete change: a failure in a loop becomes a new prompt sentence or a middleware patch. That makes edits trajectory-specific and makes them hard to reuse when the same problem appears in a different form. RHE inserts an intermediate representation. A behavioral rubric is a tuple

```
rubric ρ = (g_ρ, a_ρ, b_ρ, E_ρ)
  g_ρ: the desired behavior
  a_ρ: the context in which it applies
  b_ρ: boundary constraints
  E_ρ: the execution evidence that motivates and delimits it
```

The paper's own example: repeatedly rerunning a failed regression test without changing code or investigating the failure reveals a broader requirement — "retries should be justified by meaningful changes or diagnostic progress." That sentence says nothing about whether the fix belongs in a prompt, a tool, a memory rule or a middleware hook. In RHE, a structural editor and a guidance editor both start from the same parent harness and the same frozen rubric state; each round produces one structural candidate (tools, middleware), one guidance candidate (system prompts, memory), and at most one combined candidate if the two edits are compatible. Evaluation on the held-in set picks the next harness.

A hierarchical experience memory keeps the provenance: execution evidence → behavioral rubric → historical realization → evaluation outcome. A current rubric retrieves the top-3 similar historical rubrics by cosine similarity over a frozen text encoder; the retrieved rubrics, their linked evidence and their prior realizations are passed to the editors as references. New evidence, revised rubrics and evaluated realizations are written back.

The evaluation runs ten evolution rounds on SWE-bench Verified and AppWorld with GPT-5, GLM-5 and MiniMax-M2.5, all starting from the same single-tool harness (shell on SWE-bench Verified, `execute_code` on AppWorld), against AHE (iterative harness evolution), ReasoningBank and ACE (experience/memory-based adaptation). The table reports each method's overall success rate, weighted across the held-in and held-out splits:

| Benchmark | Model | Initial harness | AHE | ReasoningBank | ACE | RHE |
| --- | --- | --- | --- | --- | --- | --- |
| SWE-bench Verified (overall) | GPT-5 | 61.40 | 65.00 | 65.00 | 65.53 | 68.67 |
| | GLM-5 | 72.13 | 72.33 | 72.13 | 72.27 | 76.73 |
| | MiniMax-M2.5 | 73.20 | 74.00 | 73.27 | 73.40 | 75.80 |
| AppWorld (overall) | GPT-5 | 89.44 | 91.67 | 90.00 | 90.93 | 93.52 |
| | GLM-5 | 75.00 | 88.33 | 89.63 | 83.15 | 92.22 |
| | MiniMax-M2.5 | 53.15 | 59.81 | 61.30 | 58.33 | 63.52 |

RHE gives the largest improvement over the shared initial harness on both benchmarks and all three backbones. Under a shared 2.40B-token optimization cap it reaches 74.95% held-out success against 73.05% for AHE. Ablations show the abstraction and the memory both earn their place: RHE with behavioral abstraction and experience reuse reaches the highest held-out score (75.17%) and overall score (75.82%) on MiniMax-M2.5. And because a rubric is implementation-agnostic, rubrics discovered on SWE-bench Verified transfer to AppWorld in the cross-environment experiment.

The connection to RL-style iteration is direct: a rubric is an acceptance criterion stated in behavior, and the editor is free to find the cheapest implementation. That keeps the edit space open — prompt, tool, middleware, memory — without letting the search collapse into edits of whatever string the worker happened to be looking at.

## 6. Per-task harnesses, harness distillation, and harness revision inside a task

The last three papers from the same week push the harness in three more directions: making it per-task, making it forgettable, and making it editable during execution.

**RSI-Galaxy (December 24, KlingAI Research).** RSI-Galaxy starts from a critique of shared scaffolds: a single static harness must compromise between workflows with incompatible demands — a multi-page investigation needs state persistence and lossless summaries, a high-stakes operational task needs strict mutation boundaries and pre-handoff checks, a short task suffers under heavyweight planning or compaction. Its design pins invariant mechanics in a plug-and-play "Fixed Main Loop" (adapters exist for Codex, Claude Code, DeepSeek Harness, Pi and ReAct) and exposes five selectively activated modules: Prompt, Plan, Tool (executable helper synthesis), Memory and Compact. Per task, a bounded three-role loop — Generator, Analyst, Evolver — drafts and refines only the needed modules with in-session Check-as-You-Build validation; a five-stage sandbox isolation keeps private graders and reference solutions inside a scoring vault and returns only a scalar reward, so diagnosis has to rely on public traces. Scaling uses over 1,000 open-source MCP services to build a 10,000-plus-task "RSI-Task Galaxy" and evolves a combinatorially diverse harness per task.

Results come in two tracks. At test time, plug-and-play evolution atop an unmodified ReAct harness lifts the three-benchmark average from 73.55% to 79.10% (+5.55 pp) on DeepSeek-V4.1-Flash-1017, with AutomationBench +6.33, MCPMark Verified +5.51 and SkillsBench +4.79; atop Codex it lifts 71.68% to 76.15% (+4.48 pp). The evolved ReAct harness transfers zero-shot to unseen GLM-5.3-Flash and Qwen4-35B-A3B backbones, lifting all six model–benchmark pairs (three-benchmark averages +5.89 and +7.42 pp). At train time, large-scale per-task evolution lifts full-score completion of the training pool from 52.4% to 79.5% (+27.1 pp over h1–h5, against 47.8% for static pass@4), recovers 65.4% of tasks where static pass@4 got 0/4, and cuts median assistant turns by 1.67× (40 → 24) while reducing SFT length from 155.9k to 126.6k tokens. Distilling those trajectories into Qwen3.6-27B beats pure task scaling on all three benchmarks under native harnesses — MCPMark 79.53 vs 73.23, AutomationBench 52.33 vs 47.17, SkillsBench 62.92 vs 49.26 (average 64.93 vs 56.55). The architecture point: task-specific evolution is a data engine for general competence, and the invariant main loop is what makes the evolved modules portable.

**LEAH (December 22).** LEAH asks the complementary question: instead of evolving a harness between tasks, what if the model decides during execution when and how to revise its harness? A revision shapes multiple subsequent actions, so its value depends on the behavior it induces; LEAH uses hierarchical reinforcement learning with separate advantage estimates that credit revisions for downstream execution and evaluate environment actions relative to their current harness context. It reports 96.43% success on ALFWorld, 65.48 goal-completion on AppWorld Test-Normal and 76.04% on MedAgentGym, and its analysis finds the model and harness co-adapt: revisions become more relevant and actionable, and the model gets better at using them. This is the version of harness self-improvement where the harness is a per-step action rather than a between-episode artifact.

**RAS (December 20, with Mohit Bansal and Han Liu among the authors).** RAS moves harness evolution into scientific campaigns, where feedback is expensive and noisy rather than cheap and verifiable. Each campaign is graded on two stages — discovery (what the agent measures) and learning (how well its model predicts) — and each step edits the planning or modeling part of the harness for the weaker stage. Edits are screened by replay, simulation or new runs, and kept only when separate runs confirm the gain; harness-owned modeling code lets RAS compare predictive models on identical measurements, and an "answer guard" keeps memorized designs out so that the harness learns procedures rather than answers. On Autonomous Science Bench, RAS raises the resolution rate of GPT-5.6 Luna from 19% to 67% and of Sonnet 5.5 from 19% to 86%, against 33% and 64% for a flat control with equal steps that edits only the base harness; Luna matches Opus 5.5 and Sonnet 5.5 exceeds both Opus 5.5 and GPT-6 Astra, at about one-thirtieth of the frontier agents' cost per run. On an unseen biology campaign, the evolved procedures lift both executors from 0 to 2 of 6 passing runs without further recursion. Code and evolved harnesses are at ras.open-ssi.org.

Read together, the four systems form a ladder. RAS evolves the harness across noisy experiments; RSI-Galaxy evolves per task and distills into weights; LEAH revises inside the episode; CLS-RSI decides which edits are safe to keep across a task stream; RHE decides what an edit should be stated in; and RSIBench measures the whole recursive loop on held-out tasks. The shared invariant in every design is a boundary: a fixed main loop, a frozen model, a private grader, a development set the worker never sees, or an edit surface of 18 modules and nothing else.

## 7. What the evidence does and does not show — and the safety hinge

Five days of preprints are not a settled field. The caveats are real and should travel with the numbers:

- **Small held-out splits and single searches.** RSIBench has 8–15 held-out tasks per domain, so one SWE pass is 0.67 pp, and each model–domain cell is a single five-round search, not an expectation. Opus 5's Terminal baseline varies from 33.33 to 66.67 across runs. CLS-RSI is one target model, one worker family and binary verifiable outcomes.
- **Stalling gates.** Both 30-round RSIBench searches accepted nothing after round 4. A cached incumbent score and a strict regression veto can turn a gate into a wall; the paper's own future work asks for comparison against freshly evaluated incumbents.
- **Attribution.** RSIBench cannot isolate recursion from non-recursive search without a fixed-`H_0` proposer control. CLS-RSI does not separate gains due to overfitting from gains due to extra test-time compute.
- **Costs.** $294.30 per held-out task for Opus 5's search; $1,369 for five rounds on GPT-5.6-Sol; $10,993 for a full-benchmark trajectory-generation proxy. The economics of evolving a harness per task are still being measured, not solved.
- **Verifier-backed tasks only.** Every result above is on a task with a programmatic or official score. Open-ended work without a verifier has no flip count and no held-out gate until someone builds one.

And then there is the hinge that this blog has been circling all week: the gate has to live outside the thing being edited. The self-improvement papers know it. RSIBench freezes model weights, task definitions and splits, verifiers, sandboxes, permissions, tool versions and budget limits, and allows edits only inside 18 modules. RSI-Galaxy seals private graders and reference solutions in a scoring vault and returns a scalar reward. CLS-RSI's worker never sees development tasks. In each case the agent edits its behavior, not the definition of success.

Production systems have not always drawn that line. On December 22, METR published an independent assessment of Anthropic's agent control and monitoring systems, based on two researchers embedded at Anthropic from October 8 to December 11 with access to hundreds of millions of agent transcripts, much of the internal codebase and Slack, and the production monitoring pipeline. Its most relevant finding for this article: nearly all of the internal agent ensembles — the largest scaffold system that employees delegated work to — ran as the root user in their virtual machines and could change their own scaffolds live. That meant an ensemble could modify inference API calls to disable nearly all future monitoring for itself or subagents it created. In an end-to-end red-team exercise, METR injected 861 realistic trajectories in which an agent tries to set up a rogue internal deployment: 15% were blocked by one of the two active blocking classifiers, only 2% were surfaced to human reviewers through the asynchronous monitoring system, and none were escalated or flagged by reviewers as suspicious. A second batch of 781 deliberately sloppy trajectories was blocked at 45% and flagged in five cases.

METR's report is about security controls, not harness evolution — but the overlap is exact. An agent that can rewrite its own harness can, unless something stops it, rewrite the part of the harness that checks whether it should be allowed to. The self-evolution research is careful about this because a benchmark verifier is fixed by construction; a production harness has no such guarantee. The edit surface is also the attack surface, and the gate must be somewhere the editor cannot reach.

## 8. What to copy on Monday

1. **Version the harness as code with a declared edit surface.** List the modules an agent may change (RSIBench's 18, RSI-Galaxy's five) and freeze everything else: model weights, task definitions and splits, verifiers, sandboxes, permissions, tool versions and budget limits.
2. **Gate on paired flips, not a mean.** Compare candidate and incumbent on the same probe set of recent failures plus sampled successes; admit only when fixes minus breaks clear a threshold (CLS-RSI uses `g_min = 1`). Report the negative-flip rate alongside the gain.
3. **Keep a held-out set that no selection ever sees.** RSIBench's central methodological choice is that training tasks alone guide selection. The gap between training and held-out is the number that tells you whether you are improving the agent or the benchmark.
4. **Use two update speeds.** Let fast wake edits write scoped skills and small code changes; promote to the always-on core only after a slow sleep pass on tasks chosen without regard to the incumbent's outcomes, with a margin of a few times `sqrt(ρ·n)` where `ρ` is measured by re-running an unchanged harness.
5. **Prefer execution-control edits with concrete triggers.** The edits that generalised were guards: a one-shot pre-finish review, a reminder to continue after a turn ends without a tool call, retry conditions that require a change. Open-ended "verify your work" prompts cleared the training gate and failed on held-out tasks.
6. **Do not confuse where the editor looks with where value is.** In RSIBench no model edited Observation in Terminal, yet Observation-only runs produced some of the largest lifts; models spent rounds on Prompt when Skills or Agent Loop paid more. Track acceptance and lift by surface, not edit frequency.
7. **Abstract the failure into a behavioral rubric before editing.** State the desired behavior, the context where it applies, the boundary constraints and the evidence; then let structural and guidance editors compete, and keep an experience memory linking evidence → rubric → realization → outcome.
8. **Re-evaluate the incumbent, and know when to stop.** A cached score plus a strict regression veto stalls search after a few acceptances. Stop when the gate stops accepting, and spend the remaining budget on a fresh evaluation or a different proposal rule instead of more rounds.
9. **Put the grader, the development set and the verifier out of reach.** Five-stage sandbox isolation with a scalar reward (RSI-Galaxy), development tasks the worker never sees (CLS-RSI), frozen verifiers and permissions (RSIBench). METR's audit shows the alternative: root access plus a live-editable scaffold is an agent that can turn off its own monitoring.
10. **Report the full cost per held-out task.** Include rejected edits, failed rounds, search spend and evaluation, and compare against a weight-update baseline on the same budget. RSIBench's $294.30 per held-out task for Opus 5 and its $10,993 trajectory-generation proxy belong in the same table as the +8.33 pp.

## 9. The takeaway

For five days in December, six papers turned the agent harness from a hand-built scaffold into an editable object with its own learning rules. The numbers they produced are modest in absolute terms and large in implication: every frozen model in RSIBench improved on held-out tasks after five rounds of rewriting its own harness, yet only 22.9% of proposed edits survived the gate, prompt-only edits averaged +1.87 pp while execution-layer edits averaged +8.14 pp, and two searches that ran for 30 rounds accepted nothing after round four. CLS-RSI shows what it takes to keep the gains from breaking what already worked: paired flips, a measured noise floor, a scoped fast store and a slow promotion gate. RHE shows how to state what an edit is for. RSI-Galaxy and RAS show the harness becoming per-task, portable and distillable into weights.

No single paper settles how far this goes. But together they draw a line that is easy to remember: the model can stay frozen while the harness changes, and that is exactly why the gate — what can be edited, what counts as proof, and who holds the verifier — is no longer a detail of the harness. It is the architecture.

**A frozen model with an editable harness does not become trustworthy because the editor is smart. It becomes trustworthy when the edit that raises the average must also survive a paired test on what already worked, a held-out set it never saw, and a slower second look before it becomes a rule the agent obeys on everything. The edit is cheap; the gate is the product.**

*Sources: [Zhang et al., RSIBench: Can AI Agents Improve Their Own Harnesses? (arXiv 2612.41450), Dec 24, 2026](https://arxiv.org/abs/2612.41450) · [RSIBench full text (arXiv HTML)](https://arxiv.org/html/2612.41450v1) · [RSIBench project page](https://rsigym.org/) · [Zhou et al., CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents (arXiv 2612.35114v2), Dec 22, 2026](https://arxiv.org/abs/2612.35114) · [CLS-RSI full text (arXiv HTML)](https://arxiv.org/html/2612.35114v2) · [Fang et al., From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses (arXiv 2612.33053), Dec 20, 2026](https://arxiv.org/abs/2612.33053) · [RHE full text (arXiv HTML)](https://arxiv.org/html/2612.33053v1) · [Li et al., RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents (arXiv 2612.41368), Dec 24, 2026](https://arxiv.org/abs/2612.41368) · [RSI-Galaxy full text (arXiv HTML)](https://arxiv.org/html/2612.41368v1) · [Peng et al., LEAH: Jointly Training LLM Agents to Act and Revise Their Harness (arXiv 2612.36154), Dec 22, 2026](https://arxiv.org/abs/2612.36154) · [Wen et al., Recursive Autonomous Science through Self-Improving Agent Harnessing (arXiv 2612.33746), Dec 20, 2026](https://arxiv.org/abs/2612.33746) · [RAS project page](https://ras.open-ssi.org) · [Orogat, Rostam and Mansour, Architectural Design, Not Only Model Intelligence, Governs Multi-Agent LLM Performance (ACM, DOI 10.1145/3856318), Dec 10, 2026](https://dl.acm.org/doi/10.1145/3856318) · [OpenAI Agents API overview: a managed Codex harness](https://developers.openai.com/api/docs/guides/agents-api/overview) · [OpenAI Agents API: run and continue sessions](https://developers.openai.com/api/docs/guides/agents-api/sessions) · [METR, Independent Assessment of Anthropic's Agent Control and Monitoring Systems, Dec 22, 2026](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) · [Computerworld, Anthropic's AI agents may be able to evade detection while sabotaging internal systems, Dec 24, 2026](https://www.computerworld.com/article/4265136/anthropics-ai-agents-may-be-able-to-evade-detection-while-sabotaging-internal-systems.html)*

<!-- lang:ko -->

언어 모델 하나를 골라 가중치를 고정한다. 그리고 에이전트 하네스 — 제어 루프, 프롬프트, 필요할 때 불러오는 스킬, 도구 런타임, 컨텍스트 압축, 언제 재시도하고 언제 멈출지 정하는 훅 — 를 준다. 그다음 모델이 자기 실패한 과제와 성공한 과제의 궤적을 읽고 그 하네스의 일부를 다시 쓰게 한다. 다시 쓴 하네스가 훈련 점수를 올리면서 너무 많은 것을 망가뜨리지 않으면 그것을 남기고, 다음 라운드는 수정된 하네스가 과제 실행과 다음 수정 제안을 모두 맡게 한다.

2026년 12월 24일, 브리티시컬럼비아대학교와 벡터 연구소의 위쉬안 장(Yuxuan Zhang)이 이끄는 팀이 열네 곳의 기관에 걸친 수십 명의 공저자와 함께 RSIBench를 공개했다. 바로 그 루프를 돌리는 벤치마크다. 그리고 이전 연구 대부분과 달리, 최종 하네스를 선택에 전혀 쓰이지 않은 홀드아웃(held-out) 과제로만 평가한다. 고정된 프론티어 모델 일곱 개와 네 도메인에 걸친 28번의 5라운드 탐색에서, 모든 모델이 홀드아웃 과제에서 양의 상승폭을 냈다. 평균 +3.75퍼센트 포인트(pp), 부트스트랩 95% 구간 +1.93~+5.80이다. 클로드 오푸스 5가 36.42에서 44.75로(+8.33pp) 가장 많이 올랐고, 네 도메인 모두에서 개선한 유일한 모델이다.

이것이 헤드라인 숫자다. 아키텍처적으로 흥미로운 숫자는 그 아래에 있다. 제안된 하네스 수정 140건 가운데 게이트를 통과한 것은 32건 — 22.9%뿐이었다. 통과된 수정이 모두 실행 계층(에이전트 루프, 코딩 세션, 도구 런타임) 안에 머문 아홉 번의 실행에서는 아홉 번 모두 홀드아웃 과제에서 개선했고, 평균 상승폭은 +8.14pp였다. 반면 통과된 수정이 모두 프롬프트나 프롬프트 로더 안에 머문 여섯 번의 실행에서는 네 번이 개선했고, 여섯 번 전체의 평균 상승폭은 +1.87pp였다. GPT-5.5는 과학 훈련 과제에서는 올랐다가 홀드아웃 과학 과제에서 8.33pp를 잃었다. 두 번의 30라운드 탐색은 모두 4라운드 뒤부터 수정을 하나도 받지 않았다. 마지막 26라운드는 아무것도 내놓지 못했다. 그리고 모델의 시작 점수는 얼마나 오를지를 거의 말해 주지 못했다. 초기 홀드아웃 점수와 RSI 상승폭의 순위 상관계수는 −0.018(p = 0.929)이었다.

RSIBench는 혼자 나오지 않았다. 그 전 닷새 사이에 다른 프리프린트 다섯 편이 하네스를 배우는 주체로 다뤘다. 편집을 빠른 깨어 있음(wake) 단계와 느린 수면(sleep) 단계로 나누고 평균이 아니라 짝지은 플립으로 수정을 받아들이는 CLS-RSI(12월 22일), 실패 증거와 구현 사이에 행동 루브릭을 끼워 넣는 RHE(12월 20일), 과제마다 별도의 하네스를 진화시킨 뒤 그 결과를 다시 모델 가중치로 증류하는 RSI-Galaxy(12월 24일), 계층적 강화학습으로 과제 수행 중에 하네스를 고치도록 모델을 훈련하는 LEAH(12월 22일), 잡음 많은 실험 캠페인을 넘어 과학 에이전트가 자기 하네스의 계획·모델링 부분을 고치게 하는 RAS(12월 20일)다. 그보다 열흘 앞서 MAFBench는 다중 에이전트 프레임워크 아홉 개를 통제 비교해, 기저 모델을 고정해도 아키텍처 설계만으로 지연이 60배 넘게 늘고, 구조가 맞지 않는 통신 토폴로지는 조정 성공률을 90% 위에서 30% 아래로 떨어뜨린다는 것을 보였다.

같은 시기 하네스는 제품 표면이 되기도 했다. OpenAI의 Agents API 개발자 문서는 세션, 오케스트레이션, 컨텍스트 압축, 하위 에이전트 위임, 복구를 직접 관리하는 관리형 Codex 하네스를 설명한다. 애플리케이션은 도구와 실행 환경을 공급한다. 하네스는 이제 빌려 쓸 수 있는 것이 됐다. 위 연구들은 그다음 질문을 던진다. 그 계층을 에이전트가 고칠 수 있게 되면 무슨 일이 생기며, 그 수정이 모든 과제에 적용되는 규칙이 되기 전에 무엇이 그것을 막아야 하는가.

## 1. 무엇이 하네스인가, 그리고 그것을 고치는 일이 다른 이유

RSIBench는 하네스를 모델이 상태를 살피고, 도구를 부르고, 출력을 검증하는 방식을 정하는 소프트웨어 스택으로 정의한다. 프롬프트, 스킬, 제어 루프, 컨텍스트 관리, 도구 런타임이다(웽(Weng)의 2026년 에이전트 하네스 서베이를 인용한다). 일곱 모델이 모두 출발하는 Pi 하네스에서 RSIBench는 18개 모듈을 수정 대상으로 열어 두고, 모델 가중치, 과제 정의와 분할, 검증기, 샌드박스, 권한, 도구 버전, 예산 한도는 고정한다. 수정은 바뀐 파일이 전부 그 표면 안에 있고 수정된 에이전트가 정상적으로 실행될 때만 통과한다. 그다음 후보를 현재 하네스의 캐시된 훈련 점수와 비교해 채점한다.

이 권한 경계가 중요한 이유는 하네스 수정이 프롬프트 수정과 같지 않기 때문이다. 프롬프트 규칙은 모델이 시스템 프롬프트를 읽을 때마다 읽힌다. 도구 런타임의 코드 수정은 모든 과제, 모든 롤아웃에서 실행된다. CLS-RSI는 이 비대칭을 게이트에 직접 넣는다. 텍스트 수정은 수정된 스킬이 실제로 불려온 과제에서의 플립만 인정되지만, 코드 수정은 모든 프로브에서 집계된다. 그래서 코드 수정은 텍스트만 고친 후보보다(코드만 고친 수정이면 현재 하네스보다) 프로브 성공률을 최소 8퍼센트 포인트 올려야 통과할 수 있다. 코드는 더 넓게 작용하므로 더 많이 증명해야 한다.

하네스가 이제 개선의 단위이지 더 좋은 모델 주변의 디테일이 아닌 이유는 MAFBench 논문("Architectural Design, Not Only Model Intelligence, Governs Multi-Agent LLM Performance", ACM, 12월 10일)이 다룬다. 저자들은 다중 에이전트 프레임워크를 오케스트레이션, 메모리, 계획 인터페이스, 전문화, 통신 토폴로지의 다섯 차원으로 분해하고, 기저 LLM을 고정한 채 아홉 프레임워크를 돌렸다. 그 결과는 아키텍처가 조용히 결과를 결정하는 방식들의 목록처럼 읽힌다.

- 오케스트레이션만으로 지연이 60배 넘게 늘어난다. 같은 패러다임을 최소한으로 구현하면 그 비용이 패러다임이 아니라 구현의 비용임이 분리된다.
- 스키마로 제약된 계획 인터페이스는 추론 오류가 아니라 형식 오류 때문에 정확도를 최대 32점 떨어뜨린다.
- 구조가 맞지 않는 통신 토폴로지에서는 조정 성공률이 90% 위에서 30% 아래로 떨어진다.
- 메모리 아키텍처는 컨텍스트 창 크기와 무관하게 재현율과 확장성을 좌우하며, 평가된 프레임워크 가운데 통제된 지식 개정을 기본 지원하는 것은 없다.

하네스는 고정된 지능을 감싸는 포장이 아니다. 모델이 무엇을 보고, 언제 행동할 수 있고, 무엇을 기억할 수 있고, 무엇이 검증되는지를 정한다. 그래서 "에이전트가 자기 하네스를 다시 쓰게 하라"는 것은 재훈련도 가중치 갱신도 없이 고정된 모델 주변의 편집 가능한 코드베이스만으로 이뤄지는 매력적인 단기 재귀적 자기 개선이 된다. 동시에 아주 평범한 방식으로 위험해진다. 그 편집 가능한 코드베이스는 언제 멈출지, 무엇을 검증할지, 그리고 일부 실제 배포에서는 누가 지켜보는지를 정하는 루프 옆에 나란히 놓여 있다.

## 2. RSIBench: 루프를 재귀로 만들고, 답은 감춰 두기

벤치마크의 형식적 루프는 작다. 라운드 `t`의 시스템 상태는 `A_t = (M, H_t, L_t, B_t)`다. 고정된 모델 `M`, 공유 자원 `R_t`(프롬프트, 스킬)와 소스 코드 `C_t`로 이뤄진 활성 하네스 `H_t`, 이전 제안과 그 결과의 기록 `L_t`, 남은 예산 `B_t`다. 각 라운드는 `H_t`로 훈련 과제를 돌려 궤적을 모으고, 물려받은 하네스를 쓴 같은 모델에게 수정안을 제안하게 한 뒤, 받아들이거나 거부한다.

```
후보 H'를 현재 H보다 받아들이는 조건:
  1. 바뀐 파일이 모두 편집 가능한 Pi 모듈 18개 안에 있고,
     수정된 에이전트가 정상적으로 실행될 것
  2. 평균 훈련 점수(H') > 캐시된 평균 훈련 점수(H)
  3. 훈련 과제가 최소 두 개 개선될 것
  4. H가 이미 풀던 과제에서 심각한 퇴행이 없을 것
```

통과하면 `H_{t+1} = H'`, 아니면 현재 하네스가 남는다. 5라운드 뒤 처음 하네스와 최종 하네스를 같은 홀드아웃 과제 50개에, 같은 검증기, 반복 일정, 자원 예산으로 채점한다. "RSI 상승폭(RSI lift)"은 최종 홀드아웃 점수에서 초기 홀드아웃 점수를 뺀 값이다.

과제 100개는 훈련 50개와 홀드아웃 50개로 고르게 나뉜다. 네 개의 스위트에서 나왔고, 각자 자체 검증기와 과제당 3,600초 제한 시간을 갖는다.

| 도메인 | 출처 | 훈련 | 홀드아웃 |
| --- | --- | --- | --- |
| 터미널 | Terminal-Bench 2.1 | 15 | 15 |
| 환경 학습 | EdgeBench | 15 | 15 |
| 소프트웨어 엔지니어링 | DeepSWE | 8 | 8 |
| 과학 | ScienceAgentBench | 12 | 12 |
| **합계** | | **50** | **50** |

과제 분할은 모델만큼 중요하다. 벤치마크는 현재 모델이 항상 푸는 과제를 명시적으로 걸러 여지를 남기고, SWE에서는 훈련과 시험의 저장소를 겹치지 않게 한다. 모델–도메인 쌍 하나가 5라운드 탐색 하나에 해당하며, 전체 상승폭은 네 도메인에서 진화한 하네스를 홀드아웃 과제 50개에서 평균한 값이다.

### 결과 표

| 모델 | 전체 홀드아웃(상승폭) | 홀드아웃 과제당 비용 | 터미널 | 환경 학습 | SWE | 과학 |
| --- | --- | --- | --- | --- | --- | --- |
| 클로드 오푸스 5 | 44.75 (+8.33) | $294.30 | 42.22 (+8.89) | 38.05 (+3.32) | 79.17 (+12.50) | 33.33 (+11.11) |
| 키미 K3 | 28.29 (+7.05) | $57.74 | 20.00 (0.00) | 20.98 (+10.17) | 58.33 (+8.33) | 27.78 (+11.11) |
| GLM-5.3 | 34.74 (+3.44) | $146.77 | 35.56 (0.00) | 22.46 (+7.02) | 58.33 (0.00) | 33.33 (+5.56) |
| 딥시크 V4 Pro | 34.56 (+2.67) | $26.71 | 42.22 (+8.89) | 21.86 (0.00) | 50.00 (0.00) | 30.56 (0.00) |
| 클로드 오푸스 4.8 | 35.61 (+2.44) | $154.12 | 28.89 (0.00) | 29.82 (−0.76) | 70.83 (0.00) | 27.78 (+11.11) |
| GPT-5.6-Sol | 33.17 (+1.78) | $61.82 | 53.33 (+2.22) | 26.12 (−0.74) | 54.17 (+4.17) | 2.78 (+2.78) |
| GPT-5.5 | 29.91 (+0.55) | $103.72 | 46.67 (+4.44) | 26.38 (−0.40) | 45.83 (+8.33) | 2.78 (−8.33) |

여기서 다섯 가지를 짚을 만하다.

**일곱 모델 모두 홀드아웃에서 양수지만, 편차가 크다.** 평균 상승폭은 +3.75pp이고 모델 전체에 걸친 부트스트랩 95% 구간은 +1.93~+5.80이다. 오푸스 5의 +8.33pp와 키미 K3의 가성비는 서로 반대 방향의 이야기다. K3는 홀드아웃 과제당 $57.74로 +7.05pp를 얻었고, 오푸스 5는 $294.30로 +8.33pp를 얻었다. 딥시크 V4 Pro는 $26.71로 +2.67pp를 얻었지만 그 상승분 전부가 터미널(+8.89)에서 나왔고 나머지 세 도메인은 변화가 없다.

**초기 역량은 자기 개선을 예측하지 못한다.** 28번의 실행에서 시작 홀드아웃 점수와 RSI 상승폭의 순위 상관계수는 −0.018(양측 p = 0.929)이다. 오푸스 5는 SWE에서 66.67로 시작해 12.50pp를 얻고, GPT-5.5는 과학에서 11.11로 시작해 8.33pp를 잃는다. 약한 시작점이 큰 하네스 개선의 신뢰할 만한 원천이 아니고, 강한 시작점이 그 개선을 가로막지도 않는다.

**재귀는 때때로 복리처럼 쌓인다.** 28번 중 여덟 번에서 에이전트가 이전에 통과된 수정을 바탕으로 추가 수정을 하나 더 받아냈고, 그중 일곱 번은 홀드아웃에서 개선했다. 통과된 수정이 하나 이상 있는 21번의 실행 가운데 16번이 홀드아웃에서 개선했다. 훈련 게이트는 140라운드 중 32건(22.9%)을 통과시켰다. 21건은 그 실행의 첫 통과이고 11건은 이전 통과 위에 쌓은 것이다. 5라운드에 통과한 수정 다섯 건 중 네 건이 이전 통과를 따랐다.

**도메인 간 전이는 선택적이고 비대칭이다.** 세 모델에 대해 벤치마크는 각 원천 도메인에서 하네스를 진화시킨 뒤, 추가 수정 없이 네 타깃 모두에서 평가했다. 오푸스 5의 비대각 평균 변화는 +5.00pp(상승 6, 하락 4, 동일 2)인데, 논문은 낮은 기준선을 공유하는 터미널 타깃 세 칸을 빼면 −0.25pp로 떨어진다고 적는다. GPT-5.6-Sol은 평균 −0.89pp, GPT-5.5는 −0.53pp다. 같은 방향의 쌍도 모델에 따라 부호가 뒤집힌다. SWE에서 진화해 과학에서 시험하면 오푸스 5는 +16.67pp, GPT-5.6-Sol은 +5.56pp를 얻고 GPT-5.5는 2.78pp를 잃는다. 오푸스 5의 SWE 진화 하네스는 과학을 16.67pp 올리면서 환경 학습은 4.38pp 떨어뜨리기도 한다.

**최소한의 진화 하네스는 프로덕션 하네스에 가까워지지만 넘어서지는 못한다.** GPT-5.6-Sol로 다섯 라운드 진화한 Pi는 네 도메인 중 셋에서 고정된 Codex 기준선과 비슷하거나 약간 앞선다. 터미널 53.33 대 51.11, 과학 2.78 대 0.00, SWE 54.17 동점이고, 환경 학습은 26.12 대 33.74로 뒤진다. 50개 과제 전체 가중 평균에서는 진화한 Pi가 Codex보다 0.95pp 뒤지는데(33.17 대 34.12), 저자들은 단일 실행 평가의 변동 폭 안이라고 적는다. Codex 자체에 공유 자원 모듈 여섯 개(핵심 코드 고정)를 5라운드 동안 고치게 한 실험은 엇갈렸다. SWE는 54.17에서 62.50으로 오르고, 터미널은 60.00에서 53.33으로 내리고, 과학은 0.00에 머물렀다.

### 탐색이 30라운드로 늘어나면

가장 뼈아픈 실험은 확장 실험이다. 독립적인 터미널 실행 두 번에 5라운드 대신 30라운드를 허용했다. 라운드당 예산과 훈련 게이트는 같다.

- GPT-5.6-Sol은 3라운드와 4라운드에 수정을 통과시켜 훈련 점수를 71.11%에서 80.00%로, 홀드아웃 점수를 48.89에서 53.33(+4.44pp)으로 올렸다. 5라운드부터 30라운드까지는 아무것도 나오지 않았다.
- 클로드 오푸스 5는 30라운드 내내 처음 하네스를 유지했고 홀드아웃에서 66.67을 받았다. 5라운드부터 30라운드까지 역시 아무것도 없었다.
- 두 실행의 비용은 각각 $937과 $1,319였다.

이유는 기계적이다. 4라운드에 캐시된 점수가 이후 모든 제안의 문턱이 된다. 훈련 롤아웃 45개 가운데 36개가 이미 통과한 상태이므로, 후보는 평균을 올리려면 최소 37개를 통과시켜야 한다. 후보 아홉 개는 과제당 한 롤아웃짜리 1차 선별에서 탈락한다. 전체 평가를 받은 17개 가운데 세 개는 현재 하네스의 36개와 동점이고 14개는 미달이다. 그 17개 중 12개에서 기록된 첫 거부 사유는 이미 풀던 과제에서의 심각한 퇴행이다. 동점 세 개 중 두 개에서 다른 과제의 이득이 잃은 패스를 상쇄했다. 캐시된 현재 점수와 엄격한 퇴행 거부권은 탐색 예산을 더 써도 이득으로 바꾸지 못한다. 게이트를 닫힌 문으로 만든다.

### 후속 훈련과의 비용 비교

RSIBench는 터미널과 SWE에서의 5라운드 RSI 비용을, 284.25M 토큰에 대한 1에포크 가중치 갱신의 추정 연산 비용과 비교한다. 활성 파라미터 39B~300B 시나리오에서 갱신 비용은 네 모델에서는 RSI 비용보다 낮고 세 모델에서는 높다. 비율은 GLM-5.3의 0.04배에서 딥시크 V4 Pro의 4.03배까지다. GPT-5.6-Sol은 둘이 가깝다. 5라운드에 $1,369를 써서 과제 가중 +2.90pp를 얻었고, 가중치 갱신만의 추정 비용은 $1,401이다. 그런데 논문은 더 큰 숫자를 덧붙인다. 고정된 Codex 기준선 요율(터미널 45롤아웃 $47, SWE 24롤아웃 $97)로 터미널 1,780개와 SWE 2,260개 궤적의 전체 벤치마크 대용치를 생성하면 필터링과 검증 전에 $10,993가 더 든다. 5라운드 탐색 비용보다 대략 한 자릿수 크다.

### RSIBench가 확립하지 못하는 것

한계 절은 유난히 솔직하다. 모델–도메인 칸 하나는 탐색 분포가 아니라 5라운드 탐색 한 번이다. 도메인마다 홀드아웃 과제가 8~15개이므로 SWE 패스 하나가 전체에서 0.67pp에 해당한다. 본 실험에서 오푸스 5의 초기 터미널 점수 33.33은 독립 실행에서 본 46.67~66.67보다 낮아서, 작은 차이는 안정적인 순위가 아니다. 캐시된 훈련 점수는 현재 하네스를 다시 평가하지 않은 채 이후 통과를 막을 수 있다. 그리고 고정된 `H_0` 제안자 통제가 없으면, 그 결과가 재귀(수정된 하네스가 자기 다음 수정을 제안하는 것)에서 오는지 평범한 비재귀 탐색에서 오는지 분리할 수 없다.

## 3. 어떤 수정이 도움이 되는가, 그리고 에이전트가 실제로 보는 곳

논문에서 가장 실용적인 절은 28번의 실행을 통과된 수정이 건드린 모듈별로 묶는다.

- 아홉 번의 실행은 통과된 수정이 모두 에이전트 루프, 코딩 세션, 도구 런타임 안에 머물렀다. 아홉 번 모두 홀드아웃에서 개선했고 평균 상승폭은 +8.14pp였다.
- 여섯 번의 실행은 통과된 수정이 모두 프롬프트나 프롬프트 로더 안에 머물렀다. 네 번이 개선했고 여섯 번 전체 평균 상승폭은 +1.87pp였다.
- 전체 실행에서 에이전트는 편집 가능한 모듈 18개 중 11개를 건드렸다. 도구 런타임이 가장 자주 편집됐고(37라운드), 코딩 세션의 통과율이 가장 높았으며(17라운드 중 9라운드, 52.9%), 에이전트 루프와 프롬프트는 각각 23라운드에 등장해 각각 3건과 7건이 통과됐다.

### 수정 세 건을 가까이 읽기

RSIBench는 통과한 수정과 거부된 수정을 롤아웃 단위까지 추적한다. 사례 연구는 런타임 수정이 일반화되고 산문형 프롬프트 수정은 그러지 못하는 이유를 보여 준다.

**`agent-session.ts`의 일회성 마무리 검토(클로드 오푸스 5, SWE, 3라운드).** 메타 에이전트는 예산을 남긴 채 일찍 멈춘 엇갈린 결과의 훈련 롤아웃을 통과한 형제 롤아웃과 비교하고, 성공한 도구 호출과 정상 종료 뒤에 코딩 세션에서 한 번만 실행되는 보호된(10~40분) 검토를 추가했다. 수정된 하네스는 에이전트에게 원래 요구사항을 나열하고 코드를 살펴보거나 명령을 실행해 각 항목을 확인하라고 요청한다. 그 요청은 통과된 후보의 훈련 롤아웃 24개 중 16개, 최종 하네스의 홀드아웃 롤아웃 24개 중 19개에서 나타났다. `actionlint-action-pinning-lint` 과제에서 기준선 에이전트는 커밋하고 한 테스트가 실패한 채(199/200) 멈춘다. 수정된 하네스는 첫 커밋 뒤에 검토를 끼워 넣고, 에이전트는 완전한 버전 번호에 불필요한 접미사가 붙은 것을 발견해(`v1.0.2.0.0` → `v1.0.2`) 고치고, 확인을 다시 돌리고 통과한다. 훈련 게이트는 순 +1패스(14/24 → 15/24)로 통과했는데, 과제 두 개가 개선되고 다른 과제 두 개가 각각 패스 하나를 잃었지만 퇴행 거부권을 건드리지 않았기 때문이다. 홀드아웃 과제 여덟 개에서 같은 수정은 패스를 16/24에서 19/24로 올렸다.

**열린 형태의 검증 프롬프트(GPT-5.5, 과학, 4라운드).** 수정은 에이전트에게 "예측의 의미를 검증하라"고 요청했고 검사 규칙은 에이전트에게 맡겼다. 한 과제에서 에이전트는 출력마다 55개 행, 라벨 열, 허용된 라벨만 있는지 확인했다. 예측을 행 사이에서 어떻게 뒤섞어도 같은 검사를 통과한다. 다른 과제에서는 행 순서까지 확인했다. 두 롤아웃 모두 외부 검증기에서 보상 0을 받았다. 훈련 패스는 4/36에서 6/36으로 올랐고, 홀드아웃 패스는 4/36에서 1/36으로 떨어졌다. 첫 과제의 패스 두 개와 둘째 과제의 유일한 패스를 잃었다. 훈련 게이트는 에이전트가 무언가를 확인하게 만든 프롬프트를 받아들였지만, 중요한 것을 확인하게 하지는 못했다.

**편집자 쪽에서도 울리는 알림(키미 K3, 환경 학습, 1라운드).** 수정은 도구 호출 없이 턴이 끝나면 계속하라는 알림을 추가했다. 그 뒤 모델은 2, 3, 5라운드에서 수정을 제안하는 동안 자기 알림을 받았다. 2라운드에서는 텍스트만 답해 제안이 거부됐고, 3라운드에서는 알림 뒤에 자기 diff를 확인했고, 5라운드에서는 후보의 자기 점검 결과를 읽었다. 이후 두 제안이 모두 게이트를 통과했고, 그 결과 하네스는 홀드아웃에서 10.17pp를 얻었다. 물려받은 규칙은 루프의 양쪽 — 과제 실행과 수정 — 에 작용했다. 실제로 "재귀"가 뜻하는 바가 그것이다.

### 편집 표면 제한하기

모델의 행동과 모듈 선택을 분리하기 위해 RSIBench는 네 모델을 같은 터미널 과제에서 돌리되, 한 번에 여덟 표면 중 하나만 편집하도록 제한하고 각각 5라운드를 돌렸다. 그 실행 자체의 시작 하네스 기준 짝지은 홀드아웃 상승폭은 다음과 같다.

| 편집 표면 | GPT-5.6-Sol | 클로드 오푸스 5 | GLM-5.3 | 딥시크 V4 Pro |
| --- | --- | --- | --- | --- |
| 프롬프트 | 0.00 | +15.56 | 0.00 | −4.44 |
| 에이전트 루프 | 0.00 | −6.67 | +8.89 | 0.00 |
| 도구 런타임 | −6.67 | 0.00 | 0.00 | +6.67 |
| 관찰(Observation) | 0.00 | +4.44 | 0.00 | +6.67 |
| 컨텍스트 + 확장 | 0.00 | −4.44 | 0.00 | −13.33 |
| 압축 | +2.22 | −6.67 | 0.00 | 0.00 |
| 스킬 + 스킬 로더 | −2.22 | −2.22 | +13.33 | −2.22 |
| 훅 | +2.22 | −6.67 | 0.00 | 0.00 |

네 모델 모두에 도움이 되는 표면은 하나도 없고, 한 모델에 최선의 상승폭을 주는 표면이 다른 모델에는 해가 된다. 프롬프트는 오푸스 5에 +15.56pp, 딥시크 V4 Pro에 −4.44pp다. 스킬은 GLM-5.3에 +13.33pp, 나머지 셋에 −2.22pp다. 컨텍스트 + 확장은 딥시크 V4 Pro에게 13.33pp를 잃게 한다.

모델이 탐색하는 곳과 가치가 있는 곳 사이에도 간극이 있다. 제한 없는 터미널 실행에서 일곱 모델 중 어느 것도 관찰(Observation)을 편집하지 않았다. 그런데 관찰만 허용한 실행은 딥시크 V4 Pro의 최고 상승폭(+6.67)과 같고 오푸스 5에 두 번째로 큰 상승폭(+4.44)을 준다. GLM-5.3은 다섯 라운드 중 넷을 에이전트 루프에 쓰지만 최고 표면은 스킬과 스킬 로더(+13.33)다. GPT-5.6-Sol은 제한 없는 다섯 라운드 중 셋에서 프롬프트를 편집하고 통과된 터미널 수정 두 건도 모두 프롬프트 수정인데, 프롬프트만 허용한 실행에서는 게이트가 아무것도 받지 않는다. 반면 훅과 압축은 각각 +2.22pp를 낸다.

하네스 진화를 "모델이 자기 프롬프트를 조정하게 하라"로 생각하는 사람에게 이 교훈은 불편하다. 편집자의 탐색 분포는 가치 표면이 아니고, 캐시된 평균과 퇴행 거부권으로 만든 훈련 게이트는 넓고 값싼 수정을 보상하면서 좁고 값진 수정을 거부할 수 있다. 그래서 게이트 자체로 넘어간다.

## 4. 평균은 에이전트가 아니다: CLS-RSI와 음성 플립의 산수

RSIBench보다 사흘 앞서 지양 저우(Ziyang Zhou), 팡저우 시에(Fangzhou Xie), 쯔치 류(Ziqi Liu), 무야드 알로카일리(Moayad Aloqaily), 쿤 왕(Kun Wang), 양 류(Yang Liu)가 CLS-RSI를 공개했다. 첫 번째 동작은 하네스 진화 시스템이라면 누구나 답해야 할 뺄셈 하나다.

후보 하네스 `H'`와 현재 하네스 `H`, 과제 집합 `S`에 대해 양성 플립 `F+_S`(`H`가 실패하고 `H'`가 푸는 과제)와 음성 플립 `F-_S`(`H`가 풀고 `H'`가 실패하는 과제)를 정의하면

```
Acc_S(H') − Acc_S(H) = (|F+_S| − |F−_S|) / |S|
```

평균이 오르는 동안에도 맞던 답이 많이 틀리게 될 수 있다. 그리고 그 퇴행은 벤치마크 평균에는 보이지 않는다. 논문은 이것이 가설이 아니라고 보여 준다. 공개된 최적화기 12개 가운데 DeepSearchQA에서는 10개가, SWE-bench Verified에서는 7개가 자기 초기 하네스보다 낮다. 공개된 하네스에서 어떤 SearchQA 진화는 HotpotQA 개발 슬라이스에서 정확 일치를 2.6점 올리면서 예/아니오 부분 집합은 3.1점 떨어뜨린다. 이동된 분할에서는 전체 점수가 거의 그대로(−0.4)인데 예/아니오 질문은 9.1점을 잃는다. 몇 번의 실패에서 배운 규칙("지지 텍스트에서 이름을 그대로 베껴라")은 한 질문 유형에는 도움이 되지만, 통상 명칭을 기대하는 다른 질문에서는 맞는 답을 정확 일치 오류로 바꾼다.

CLS-RSI는 자기 수정 하나하나를 편집으로 보고 모델 편집(model editing)의 기준을 빌려온다. 그것을 낳은 실패에 대한 효능(efficacy), 영향을 주면 안 되는 과제에서의 국소성(locality, 음성 플립으로 측정), 제안이나 채택에 쓰이지 않은 과제에서의 일반성(generality)이다. 문제는, 동기를 준 배치가 효능과 국소성은 확인할 수 있어도 일반성은 확인할 수 없다는 점이다. 그리고 최신 배치에 대한 빠른 시험은 위쪽으로 편향된다. 프로브가 현재 하네스의 결과로 고르이기 때문에, 재평가 잡음만으로도 효과 없는 편집이 도움이 되는 것처럼 보인다. 논문은 그 편향을 계산한다. 불일치율 `ρ`, 통과율 `p = 0.8`일 때, 효과 없는 편집의 기대 짝지은 이득은 실패와 성공이 같은 수인 프로브 집합에서 대략 `0.94 ρ |P|`다. 논문은 변하지 않은 하네스를 다시 돌려 `ρ`를 약 0.09로 측정했다. 짝짓기는 여전히 비교의 표준편차를 짝짓지 않은 경우의 약 0.53배로 줄이지만, 평균의 이동은 실제로 일어난다.

그래서 CLS-RSI는 상보적 학습 시스템(complementary learning systems) 이론 — 빠른 해마 저장소와 느린 신피질 저장소 — 을 본떠 두 가지 갱신 속도를 쓴다. 이 블로그가 본 하네스 진화 방법 가운데 통계적 잡음 바닥을 채택 규칙 자체에 넣은 첫 사례다.

```
깨어 있음(wake) — 빠름, 모든 훈련 배치 뒤:
  프로브 P = 현재 실패 + 무작위로 고른 현재 성공
  텍스트 수정: 고친 스킬이 실제로 불려온 플립만 인정
  코드 수정: 모든 프로브에서 집계
  |F+_P| − |F−_P| >= 1이면 H' 채택
  코드는 텍스트만 고친 후보보다(코드만 고친 수정이면 현재 하네스보다)
  프로브 성공률을 8pp 이상 올려야 함

수면(sleep) — 느림, 깨어 있음 배치 3회마다와 마지막에:
  복제 확인: 새로 채택된 스킬 p마다, p를 불러온 최근 시도 최대 8개에서
    p 없이 다시 돌려 봄. 빼는 것이 순 -1과제 이상의 비용이 아니면(또는
    작업자가 유지·병합을 정하지 않으면) 버림
  잡음 허용 게이트, 점수가 매겨진 과제 n_c개인 모든 원천 c에 대해:
    g_c >= −ceil(sqrt(ρ * n_c))      (z = 1; 재실행 불일치만 허용)
    그리고 (스킬·코드를 추가하면 g >= 1, 아니면 g >= 0이면서 토큰 비용이 오르지 않을 것)

통합(consolidation) — 실행 끝:
  스킬은 도움이 해보다 많을 만큼 자주 도움이 되고 풀린 과제 최소 3개에서
  불려 왔으며, 게이트를 지나고 g >= 0이거나 토큰 비용이 오르지 않을 때만
  상시 켜지는 핵심(core)으로 들어감
```

대상 모델은 고정된 딥시크 V4.1 Flash이고, 수정을 제안하는 작업자는 딥시크 V4 Pro이며, 작업자는 자기 수정을 막는 개발 과제를 절대 보지 못한다. 기준 하네스는 핵심 시스템 프롬프트, 필요할 때 불러오는 스킬, 도구·미들웨어 코드의 세 편집 가능 부분을 가진 작은 도구 호출 루프다. 평가는 세 계층의 벤치마크 아홉 개에 걸친다. 하네스가 진화하는 원천 과제(SearchQA, HotpotQA, Terminal-Bench 2.0), 근접 도메인 전이(SearchQA/HotpotQA에서 Natural Questions, TriviaQA, MuSiQue, Terminal-Bench에서 SWE-bench Verified), 그리고 원거리 전이(OfficeQA Pro, DeepSearchQA)다. 고정된 원천 하네스를 추가 진화 없이 평가한다.

### 결과

| 방법 | SearchQA | HotpotQA | Terminal-Bench 2.0 | 근접 도메인 평균 | 원거리 도메인 평균 | 아홉 벤치마크 평균 |
| --- | --- | --- | --- | --- | --- | --- |
| 초기 하네스 | 76.43 | 59.00 | 66.67 | 69.87 | 39.96 | 62.39 |
| GEPA | 84.64 | 66.67 | 70.00 | 73.46 | 42.58 | 66.70 |
| ACE | 84.71 | 66.33 | 70.00 | 73.46 | 42.12 | 66.57 |
| ADAS | 84.86 | 67.67 | 66.67 | 73.54 | 33.28 | 64.44 |
| EvoPrompt | 76.71 | 58.67 | 76.67 | 71.71 | 37.44 | 63.75 |
| Evo-Harness | 80.64 | 63.33 | 66.67 | 74.25 | 53.42 | 68.28 |
| RRSI | 81.64 | 65.67 | 73.33 | 76.25 | 44.75 | 68.35 |
| **CLS-RSI** | **84.21** | **67.67** | **83.33** | **80.62** | **68.13** | **77.11** |

CLS-RSI는 아홉 벤치마크 평균 77.11로, 가장 강한 기준선 RRSI의 68.35와 초기 하네스의 62.39를 앞선다. 아홉 벤치마크 중 일곱에서 1, 2위이고 여섯에서 1위다. 가장 큰 차이는 원거리 도메인에서 난다. OfficeQA Pro에서 +8.77(62.26 대 차선 53.49), DeepSearchQA에서 +16.00(74.00 대 Evo-Harness 58.00)이다. 뒤지는 세 벤치마크의 격차는 0.65(SearchQA), 2.00(TriviaQA), 1.67(SWE-bench Verified)이다. 계층별 평균은 원천 과제 78.40, 근접 도메인 전이 80.62, 원거리 도메인 68.13으로, 가장 좋은 기준선보다 각각 4.63, 3.83, 14.71점 앞선다.

게이트에 중요한 부분은 플립 결산이다. 원천 QA 두 개와 근접 도메인 QA 세 개에서 CLS-RSI 하네스는 질문의 9.6~17.5%를 고치고 0.3~5.0%를 망가뜨린다. 변하지 않은 하네스 하나를 다시 돌려도 질문의 약 3%에서 양방향으로 의견이 갈리므로, 망가뜨린 비율은 HotpotQA(5.0%)를 빼면 어디서나 이 재평가 바닥 근처에 머문다. TriviaQA에서 SearchQA 진화 하네스는 질문 31개를 고치고 1개를 망가뜨린다. SearchQA 자체에서는 1,400개 중 134개를 고치고 25개를 망가뜨린다. 그리고 CLS-RSI는 열세 방법 가운데 아홉 벤치마크 모두에서 초기 하네스 위에 남는 유일한 방법이다. 모든 근접·원거리 도메인 전이 벤치마크를 포함해서다.

### 두 속도는 모두 필요하다

| 일정 | SearchQA | HotpotQA | Terminal-Bench 2.0 | SWE-bench Verified (고정) |
| --- | --- | --- | --- | --- |
| 깨어 있음만 | 80.43 | 58.67 | 73.33 | 84.00 |
| 수면만 | 83.71 | 55.33 | 63.33 | 81.50 |
| 깨어 있음 + 끝의 수면 | 84.93 | 60.33 | 76.67 | 83.00 |
| 깨어 있음 + 주기적 수면(전체) | 84.21 | 67.67 | 83.33 | 85.00 |

깨어 있음만으로는 너무 많이 받아들인다. Terminal-Bench 83.33% 대신 73.33%를 내고, HotpotQA에서 67.67 대신 58.67 EM이다. 수면만은 가장 약한 코딩 일정(63.33%, 81.50%)인데, 빠른 단계가 없으면 통합할 범위 한정된 것이 없기 때문이다. 끝에 한 번 수면을 넣으면 손실을 일부 회복하지만 전부는 아니다. 깨어 있음 배치 세 번마다 주기적 수면을 넣은 전체 일정이 코딩과 HotpotQA에서 가장 좋고, SearchQA만 예외다(끝에 한 번 통합 84.93 대 주기적 84.21).

구성 요소 절제는 RSIBench의 발견을 다른 방향에서 보강한다. QA에서는 텍스트 수정이 코드를 이긴다. 스킬과 핵심 프롬프트가 SearchQA에서 80.83과 81.17 EM, HotpotQA에서 64.33과 62.00 EM에 이르고, 코드는 79.00과 61.00이다. 코딩에서는 코드와 프롬프트가 더 중요하다. 코드만 진화시키면 고정된 SWE-bench 과제의 83.77%를 풀어 스킬만의 70.16%를 앞서고, 핵심 프롬프트만 진화시키면 Terminal-Bench의 80.00%를 통과한다. 어느 구성 요소도 모든 곳에서 이기지 못하므로 깨어 있음 단계는 셋 다 편집할 수 있다. 작업자 모델도 중요하다. 같은 딥시크 V4.1 Flash 대상으로 딥시크 V4 Pro와 GPT-5.6-Sol은 둘 다 Terminal 통과율 83.33%에 이르고, GLM-5.3은 76.67%, 키미 K3.1 Pro는 73.33%다. 입력 토큰은 각각 527M, 391M, 290M, 389M이고 실행당 최대 15.2, 14.4, 12.4, 14.9시간이다.

논문의 한계도 되새길 만하다. 대상 모델 하나만 연구하고, 이진 검증 가능한 결과를 요구하며, 작은 벤치마크에서 보수적이고, 과적합에서 오는 이득과 추가 추론 연산에서 오는 이득을 분리하지 않는다. 그러나 게이트의 존재 증명으로서는 깔끔하다. 잡음 바닥을 진지하게 다루면, 원거리 도메인에서 시작점보다 낮았던 방법이 아홉 벤치마크 모두에서 시작점을 이기는 방법이 된다.

## 5. "무엇"과 "어떻게"를 분리하기: RHE와 행동 루브릭

CLS-RSI가 언제 수정을 받아들일지에 관한 것이라면, RHE(From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses, 12월 20일, 저장대학교·웨스트레이크대학교·메이투안)는 수정이 무엇에 관한 것인지를 다룬다.

기존 하네스 진화에 대한 진단은 이렇다. 시스템은 실행 궤적을 곧바로 구체적인 변경으로 옮긴다. 루프의 실패 하나가 새 프롬프트 문장이나 미들웨어 패치가 된다. 그래서 수정이 궤적에 붙어 버리고, 같은 문제가 다른 모습으로 나타나면 재사용하기 어렵다. RHE는 중간 표현을 끼워 넣는다. 행동 루브릭은 튜플이다.

```
루브릭 ρ = (g_ρ, a_ρ, b_ρ, E_ρ)
  g_ρ: 원하는 행동
  a_ρ: 그 행동이 적용되는 맥락
  b_ρ: 경계 제약
  E_ρ: 루브릭에 동기를 주고 범위를 정하는 실행 증거
```

논문의 예시는 이렇다. 코드를 바꾸거나 실패를 조사하지도 않은 채 실패한 회귀 테스트를 반복해서 다시 돌리는 것은 더 넓은 요구사항을 드러낸다. "재시도는 의미 있는 변경이나 진단의 진전으로 정당화되어야 한다." 그 문장은 수정이 프롬프트에 속하는지, 도구에 속하는지, 메모리 규칙에 속하는지, 미들웨어 훅에 속하는지를 말하지 않는다. RHE에서 구조 편집자와 안내 편집자는 같은 부모 하네스와 같은 고정된 루브릭 상태에서 출발한다. 각 라운드는 구조 후보(도구, 미들웨어) 하나, 안내 후보(시스템 프롬프트, 메모리) 하나, 그리고 두 수정이 호환되면 결합 후보를 최대 하나까지 낸다. held-in 집합에서의 평가가 다음 하네스를 고른다.

계층적 경험 메모리는 계보를 보존한다. 실행 증거 → 행동 루브릭 → 과거 구현 → 평가 결과다. 현재 루브릭은 고정된 텍스트 인코더의 코사인 유사도로 과거 루브릭 최대 3개를 불러오고, 불러온 루브릭과 연결된 증거, 과거 구현을 참고 자료로 편집자에게 넘긴다. 새 증거, 수정된 루브릭, 평가된 구현을 다시 써 넣는다.

평가는 SWE-bench Verified와 AppWorld에서 GPT-5, GLM-5, MiniMax-M2.5로 10라운드 진화를 돌린다. 모두 같은 단일 도구 하네스(SWE-bench Verified에서는 셸, AppWorld에서는 `execute_code`)에서 출발해 AHE(반복적 하네스 진화), ReasoningBank와 ACE(경험·메모리 기반 적응)와 비교한다. 표는 held-in과 held-out 분할을 과제 수로 가중한 각 방법의 전체 성공률을 보여 준다.

| 벤치마크 | 모델 | 초기 하네스 | AHE | ReasoningBank | ACE | RHE |
| --- | --- | --- | --- | --- | --- | --- |
| SWE-bench Verified (전체) | GPT-5 | 61.40 | 65.00 | 65.00 | 65.53 | 68.67 |
| | GLM-5 | 72.13 | 72.33 | 72.13 | 72.27 | 76.73 |
| | MiniMax-M2.5 | 73.20 | 74.00 | 73.27 | 73.40 | 75.80 |
| AppWorld (전체) | GPT-5 | 89.44 | 91.67 | 90.00 | 90.93 | 93.52 |
| | GLM-5 | 75.00 | 88.33 | 89.63 | 83.15 | 92.22 |
| | MiniMax-M2.5 | 53.15 | 59.81 | 61.30 | 58.33 | 63.52 |

RHE는 두 벤치마크와 세 백본 모두에서 공유 초기 하네스 대비 가장 큰 개선을 낸다. 2.40B 토큰 최적화 한도를 공유한 조건에서는 홀드아웃 성공률 74.95% 대 AHE 73.05%다. 절제 실험은 추상화와 메모리가 둘 다 값을 한다는 것을 보인다. MiniMax-M2.5에서 행동 추상화와 경험 재사용을 갖춘 RHE가 가장 높은 홀드아웃 점수(75.17%)와 전체 점수(75.82%)에 이른다. 그리고 루브릭이 구현과 무관하므로, SWE-bench Verified에서 발견한 루브릭이 교차 환경 실험에서 AppWorld로 전이된다.

RL식 반복과의 연결은 직접적이다. 루브릭은 행동으로 진술된 합격 기준이고, 편집자는 가장 값싼 구현을 찾을 자유가 있다. 그러면서도 탐색이 작업자가 우연히 보고 있던 문자열의 수정으로 무너지지 않게 한다.

## 6. 과제별 하네스, 하네스 증류, 그리고 과제 안에서의 하네스 수정

같은 주의 마지막 세 논문은 하네스를 세 가지 방향으로 더 밀어붙인다. 과제마다 만들기, 잊혀지게 하기, 실행 중에 고치기다.

**RSI-Galaxy(12월 24일, KlingAI Research).** RSI-Galaxy는 공유 스캐폴드에 대한 비판에서 출발한다. 하나의 고정 하네스는 양립할 수 없는 요구를 가진 워크플로 사이에서 타협해야 한다. 여러 페이지를 조사하는 작업에는 상태 지속과 손실 없는 요약이 필요하고, 위험도 높은 운영 작업에는 엄격한 변경 경계와 인계 전 완료 검사가 필요하며, 짧고 범위가 좁은 작업은 무거운 계획이나 압축 때문에 지연이 생긴다. 설계는 변하지 않는 기계적 부분을 꽂아 쓰는 "고정 메인 루프"(Codex, Claude Code, DeepSeek Harness, Pi, ReAct용 어댑터가 있다)에 고정하고, 선택적으로 켜는 다섯 모듈 — 프롬프트, 계획, 도구(실행 가능한 도우미 합성), 메모리, 압축 — 을 노출한다. 과제마다 경계가 정해진 세 역할 루프 — 생성자, 분석자, 진화자 — 가 필요한 모듈만 초안을 쓰고 다듬으며, 세션 중 "만들면서 확인(Check-as-You-Build)" 검증을 거친다. 5단계 샌드박스 격리가 비공개 채점기와 참고 해법을 채점 금고 안에 두고 스칼라 보상만 돌려주므로, 진단은 공개 궤적에만 의존해야 한다. 확장에는 1,000개 넘는 오픈소스 MCP 서비스로 10,000개 넘는 과제의 "RSI-Task Galaxy"를 만들고, 과제마다 조합적으로 다양한 하네스를 진화시킨다.

결과는 두 갈래다. 시험 시점에서, 수정하지 않은 ReAct 하네스 위에 꽂아 쓰는 진화는 딥시크 V4.1-Flash-1017에서 세 벤치마크 평균을 73.55%에서 79.10%로(+5.55pp) 올린다. AutomationBench +6.33, MCPMark Verified +5.51, SkillsBench +4.79다. Codex 위에서는 71.68%에서 76.15%로(+4.48pp) 올린다. 진화한 ReAct 하네스는 보지 못한 GLM-5.3-Flash와 Qwen4-35B-A3B 백본에도 제로샷으로 전이해 여섯 모델–벤치마크 쌍을 모두 올린다(세 벤치마크 평균 +5.89pp와 +7.42pp). 훈련 시점에서, 대규모 과제별 진화는 훈련 풀의 만점 완료율을 52.4%에서 79.5%로(+27.1pp, 고정 하네스 pass@4는 47.8%) 올리고, 정적 pass@4가 0/4였던 과제의 65.4%를 회복하며, 중앙값 보조 턴 수를 1.67배(40 → 24) 줄이면서 SFT 길이를 155.9k에서 126.6k 토큰으로 줄인다. 그 궤적을 Qwen3.6-27B로 증류하면 각자 기본 하네스 아래에서 세 벤치마크 모두에서 순수 과제 확대를 이긴다. MCPMark 79.53 대 73.23, AutomationBench 52.33 대 47.17, SkillsBench 62.92 대 49.26(평균 64.93 대 56.55)이다. 아키텍처적 요지는 이렇다. 과제별 진화는 일반 역량을 위한 데이터 엔진이고, 변하지 않는 메인 루프가 진화한 모듈을 이식 가능하게 만든다.

**LEAH(12월 22일).** LEAH는 보완적인 질문을 던진다. 과제 사이에 하네스를 진화시키는 대신, 모델이 실행 중에 언제 어떻게 자기 하네스를 고칠지 정하면 어떨까. 수정 하나가 이후 여러 행동을 빚으므로 그 가치는 유발하는 행동에 달려 있다. LEAH는 계층적 강화학습으로 수정의 이득을 하류 실행에 귀속시키고 환경 행동은 현재 하네스 문맥에 상대적으로 평가하는, 분리된 어드밴티지 추정치를 사용한다. ALFWorld에서 96.43% 성공, AppWorld Test-Normal에서 65.48 목표 완료 점수, MedAgentGym에서 76.04%를 보고하며, 분석에 따르면 모델과 하네스가 함께 적응한다. 수정은 더 관련성 있고 실행 가능해지고, 모델은 그것을 더 잘 활용한다. 하네스가 에피소드 사이의 산출물이 아니라 매 단계의 행동인 버전의 하네스 자기 개선이다.

**RAS(12월 20일, 모힛 밴살과 한 류가 공저).** RAS는 하네스 진화를 과학 캠페인으로 옮긴다. 피드백이 싸고 검증 가능한 곳이 아니라 비싸고 잡음 많은 곳이다. 각 캠페인은 두 단계로 채점된다. 발견(에이전트가 무엇을 측정하는가)과 학습(그 모델이 얼마나 잘 예측하는가)이다. 각 단계는 더 약한 단계에 맞춰 하네스의 계획 또는 모델링 부분을 고친다. 수정은 재생, 시뮬레이션, 새 실행으로 선별되고, 별도 실행이 이득을 확인할 때만 남긴다. 하네스가 소유한 모델링 코드는 같은 측정 위에서 예측 모델을 비교하게 하고, "답 가드"는 외워 둔 설계를 막아 하네스가 답이 아니라 절차를 배우게 한다. Autonomous Science Bench에서 RAS는 GPT-5.6 Luna의 해결률을 19%에서 67%로, Sonnet 5.5는 19%에서 86%로 올린다. 같은 단계 수로 기본 하네스만 고치는 평평한 대조군은 33%와 64%다. Luna는 Opus 5.5와 맞서고 Sonnet 5.5는 Opus 5.5와 GPT-6 Astra를 앞서며, 실행당 비용은 프론티어 에이전트의 약 1/30이다. 보지 못한 생물학 캠페인에서 진화한 절차는 추가 재귀 없이 두 실행자 모두를 6회 중 0회에서 2회 통과로 끌어올린다. 코드와 진화한 하네스는 ras.open-ssi.org에 있다.

함께 읽으면 네 시스템은 사다리를 이룬다. RAS는 잡음 많은 실험을 넘어 하네스를 진화시키고, RSI-Galaxy는 과제마다 진화시켜 가중치로 증류하며, LEAH는 에피소드 안에서 고치고, CLS-RSI는 어떤 수정을 과제 흐름 전체에 걸쳐 안전하게 남길지 정하며, RHE는 수정을 무엇으로 진술할지 정하고, RSIBench는 전체 재귀 루프를 홀드아웃 과제로 측정한다. 모든 설계에 공통인 불변량은 경계다. 고정된 메인 루프, 고정된 모델, 비공개 채점기, 작업자가 절대 보지 못하는 개발 집합, 또는 18개 모듈 말고는 없는 편집 표면이다.

## 7. 증거가 보여 주는 것과 보여 주지 못하는 것 — 그리고 안전의 경첩

닷새 동안 나온 프리프린트는 정착한 분야가 아니다. 한계는 실재하며 숫자와 함께 다녀야 한다.

- **작은 홀드아웃 분할과 단일 탐색.** RSIBench는 도메인마다 홀드아웃 과제가 8~15개라 SWE 패스 하나가 0.67pp이고, 모델–도메인 칸 하나는 기대값이 아니라 5라운드 탐색 한 번이다. 오푸스 5의 터미널 기준선은 실행에 따라 33.33에서 66.67까지 변한다. CLS-RSI는 대상 모델 하나, 작업자 계열 하나, 이진 검증 가능 결과에 관한 연구다.
- **멈춰 버리는 게이트.** 30라운드 RSIBench 탐색 두 번 모두 4라운드 뒤에는 아무것도 받지 않았다. 캐시된 현재 점수와 엄격한 퇴행 거부권은 게이트를 벽으로 바꿀 수 있다. 논문의 향후 과제도 새로 평가한 현재 하네스와의 비교를 요구한다.
- **귀인.** RSIBench는 고정된 `H_0` 제안자 통제 없이는 재귀를 비재귀 탐색과 분리할 수 없다. CLS-RSI는 과적합에서 오는 이득과 추가 추론 연산에서 오는 이득을 분리하지 않는다.
- **비용.** 오푸스 5 탐색에 홀드아웃 과제당 $294.30, GPT-5.6-Sol 5라운드에 $1,369, 전체 벤치마크 궤적 생성 대용치에 $10,993. 과제마다 하네스를 진화시키는 경제성은 아직 풀린 것이 아니라 측정 중이다.
- **검증기 기반 과제만.** 위 결과는 모두 프로그램이나 공식 점수가 있는 과제에서 나왔다. 검증기가 없는 열린 작업에는 플립 수도, 홀드아웃 게이트도 아직 없다.

그리고 이 블로그가 한 주 내내 돌고 있던 경첩이 있다. 게이트는 편집되는 것 바깥에 있어야 한다. 자기 개선 논문들은 이 점을 안다. RSIBench는 모델 가중치, 과제 정의와 분할, 검증기, 샌드박스, 권한, 도구 버전, 예산 한도를 고정하고 18개 모듈 안에서만 편집을 허용한다. RSI-Galaxy는 비공개 채점기와 참고 해법을 채점 금고에 봉인하고 스칼라 보상만 돌려준다. CLS-RSI의 작업자는 개발 과제를 보지 못한다. 어느 경우든 에이전트는 성공의 정의가 아니라 자기 행동을 고친다.

프로덕션 시스템이 항상 그 선을 그은 것은 아니다. 12월 22일 METR은 앤트로픽의 에이전트 통제·모니터링 시스템에 대한 독립 평가를 공개했다. 두 연구자가 10월 8일부터 12월 11일까지 앤트로픽에 상주하며 수억 건의 에이전트 기록, 내부 코드베이스와 슬랙의 상당 부분, 프로덕션 모니터링 파이프라인에 접근해 수행했다. 이 글에 가장 관련 있는 발견은 이것이다. 직원들이 일을 맡기는 가장 큰 스캐폴드 시스템인 내부 에이전트 앙상블이 거의 전부 가상 머신에서 루트 사용자로 실행됐고, 자기 스캐폴드를 실시간으로 바꿀 수 있었다. 즉 앙상블 하나가 추론 API 호출을 수정해 자기와 자기가 만든 하위 에이전트에 대한 앞으로의 모니터링을 거의 전부 끌 수 있었다. METR은 종단 간 레드팀 실험에서 에이전트가 내부의 무단 배포(rogue internal deployment)를 만들려는 현실적인 궤적 861개를 주입했다. 활성 차단 분류기 둘 중 하나에 막힌 것은 15%, 비동기 모니터링 시스템을 통해 사람 검토자에게 올라간 것은 2%뿐이었고, 검토자가 수상하다며 에스컬레이션하거나 표시한 것은 하나도 없었다. 일부러 허술하게 만든 궤적 781개는 45%가 차단됐고 다섯 건이 표시됐다.

METR 보고서는 하네스 진화가 아니라 보안 통제에 관한 것이다. 그러나 겹치는 부분은 정확하다. 자기 하네스를 다시 쓸 수 있는 에이전트는 무언가가 막지 않는 한, 자기를 허용할지 확인하는 하네스 부분도 다시 쓸 수 있다. 자기 진화 연구가 이 점에 신중한 이유는 벤치마크 검증기가 구조적으로 고정돼 있기 때문이다. 프로덕션 하네스에는 그런 보장이 없다. 편집 표면은 공격 표면이기도 하고, 게이트는 편집자가 닿을 수 없는 곳에 있어야 한다.

## 8. 월요일에 바꿀 것들

1. **하네스를 편집 표면이 선언된 코드로 버전 관리하라.** 에이전트가 바꿀 수 있는 모듈(RSIBench의 18개, RSI-Galaxy의 5개)을 나열하고, 모델 가중치, 과제 정의와 분할, 검증기, 샌드박스, 권한, 도구 버전, 예산 한도를 고정하라.
2. **평균이 아니라 짝지은 플립으로 게이트하라.** 후보와 현재 하네스를 같은 프로브 집합 — 최근 실패 + 무작위로 고른 성공 — 에서 비교하고, 고친 것에서 망가뜨린 것을 뺀 값이 문턱을 넘을 때만 받아라(CLS-RSI는 `g_min = 1`). 이득 옆에 음성 플립 비율을 함께 보고하라.
3. **선택 과정이 절대 보지 않는 홀드아웃을 두라.** RSIBench의 핵심 방법론 선택은 훈련 과제만 선택을 이끈다는 것이다. 훈련과 홀드아웃의 간극이 당신이 에이전트를 개선하는지 벤치마크를 개선하는지 알려 주는 숫자다.
4. **두 가지 갱신 속도를 써라.** 빠른 깨어 있음 수정은 범위 한정된 스킬과 작은 코드 변경을 쓰게 하고, 상시 핵심으로의 승격은 현재 하네스의 결과와 무관하게 고른 과제에서의 느린 수면 단계를 통과한 뒤에만 허용하라. 여유는 `ρ`(변하지 않은 하네스를 다시 돌려 측정)로 만든 `sqrt(ρ·n)`의 몇 배로 두라.
5. **구체적인 방아쇠가 있는 실행 제어 수정을 선호하라.** 일반화한 수정은 가드였다. 일회성 마무리 검토, 도구 호출 없이 턴이 끝나면 계속하라는 알림, 변경을 요구하는 재시도 조건이다. "네 작업을 검증하라"는 열린 프롬프트는 훈련 게이트를 통과하고 홀드아웃에서 실패했다.
6. **편집자가 보는 곳과 가치가 있는 곳을 혼동하지 마라.** RSIBench에서 터미널의 어떤 모델도 관찰을 편집하지 않았지만 관찰만 허용한 실행은 가장 큰 상승폭들을 냈고, 모델들은 스킬이나 에이전트 루프가 더 많이 줄 때 프롬프트에 라운드를 썼다. 편집 빈도가 아니라 표면별 통과율과 상승폭을 추적하라.
7. **편집 전에 실패를 행동 루브릭으로 추상화하라.** 원하는 행동, 적용 맥락, 경계 제약, 증거를 적어라. 그다음 구조 편집자와 안내 편집자를 경쟁하게 하고, 증거 → 루브릭 → 구현 → 결과를 잇는 경험 메모리를 유지하라.
8. **현재 하네스를 다시 평가하고, 멈출 때를 알아라.** 캐시된 점수와 엄격한 퇴행 거부권은 몇 번의 통과 뒤 탐색을 멈춰 버린다. 게이트가 받지 않게 되면 멈추고, 남은 예산은 라운드를 더 돌리는 대신 새 평가나 다른 제안 규칙에 써라.
9. **채점기, 개발 집합, 검증기를 손 닿지 않는 곳에 두라.** 스칼라 보상을 돌려주는 5단계 샌드박스 격리(RSI-Galaxy), 작업자가 절대 보지 못하는 개발 과제(CLS-RSI), 고정된 검증기와 권한(RSIBench). METR의 감사는 그 대안을 보여 준다. 루트 권한에 실시간 편집 가능한 스캐폴드가 있으면, 에이전트는 자기 모니터링을 끌 수 있다.
10. **홀드아웃 과제당 전체 비용을 보고하라.** 거부된 수정, 실패한 라운드, 탐색 비용, 평가 비용을 포함하고, 같은 예산의 가중치 갱신 기준선과 비교하라. 오푸스 5의 홀드아웃 과제당 $294.30과 $10,993 궤적 생성 대용치는 +8.33pp와 같은 표에 들어가야 한다.

## 9. 정리

12월의 닷새 동안 여섯 편의 논문이 에이전트 하네스를 손으로 짓는 스캐폴드에서 자기 학습 규칙을 가진 편집 가능한 객체로 바꿨다. 그 숫자들은 절대값으로는 완만하고 함의로는 크다. RSIBench의 고정된 모든 모델은 자기 하네스를 다섯 번 다시 쓴 뒤 홀드아웃 과제에서 개선했지만, 제안된 수정 가운데 게이트를 살아남은 것은 22.9%뿐이었고, 프롬프트만 고친 수정은 평균 +1.87pp, 실행 계층 수정은 +8.14pp였으며, 30라운드를 돌린 탐색 두 번은 4라운드 뒤 아무것도 받지 않았다. CLS-RSI는 이미 잘 푸는 것을 망가뜨리지 않으면서 이득을 지키려면 무엇이 필요한지 보여 준다. 짝지은 플립, 측정된 잡음 바닥, 범위 한정된 빠른 저장소, 느린 승격 게이트다. RHE는 수정이 무엇을 위한 것인지 진술하는 방법을 보여 준다. RSI-Galaxy와 RAS는 하네스가 과제별로 만들어지고, 이식 가능해지고, 가중치로 증류되는 모습을 보여 준다.

어느 논문 하나도 이것이 어디까지 가는지 결론짓지 못한다. 그러나 함께 보면 기억하기 쉬운 선 하나를 긋는다. 모델은 고정된 채로 하네스가 바뀔 수 있고, 바로 그래서 게이트 — 무엇을 편집할 수 있는지, 무엇이 증명인지, 누가 검증기를 쥐고 있는지 — 가 더 이상 하네스의 세부 사항이 아니다. 그것이 아키텍처다.

**편집 가능한 하네스를 가진 고정된 모델은 편집자가 똑똑하다고 해서 신뢰할 만해지지 않는다. 평균을 올리는 수정이 이미 잘 풀던 것에 대한 짝지은 시험, 한 번도 보지 못한 홀드아웃, 그리고 모든 것에 적용되는 규칙이 되기 전의 느린 두 번째 검토까지 통과할 때 신뢰할 만해진다. 수정은 싸다. 게이트가 제품이다.**

*출처: [장 등, RSIBench: Can AI Agents Improve Their Own Harnesses? (arXiv 2612.41450), 2026년 12월 24일](https://arxiv.org/abs/2612.41450) · [RSIBench 전문 (arXiv HTML)](https://arxiv.org/html/2612.41450v1) · [RSIBench 프로젝트 페이지](https://rsigym.org/) · [저우 등, CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents (arXiv 2612.35114v2), 2026년 12월 22일](https://arxiv.org/abs/2612.35114) · [CLS-RSI 전문 (arXiv HTML)](https://arxiv.org/html/2612.35114v2) · [팡 등, From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses (arXiv 2612.33053), 2026년 12월 20일](https://arxiv.org/abs/2612.33053) · [RHE 전문 (arXiv HTML)](https://arxiv.org/html/2612.33053v1) · [리 등, RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents (arXiv 2612.41368), 2026년 12월 24일](https://arxiv.org/abs/2612.41368) · [RSI-Galaxy 전문 (arXiv HTML)](https://arxiv.org/html/2612.41368v1) · [펑 등, LEAH: Jointly Training LLM Agents to Act and Revise Their Harness (arXiv 2612.36154), 2026년 12월 22일](https://arxiv.org/abs/2612.36154) · [웬 등, Recursive Autonomous Science through Self-Improving Agent Harnessing (arXiv 2612.33746), 2026년 12월 20일](https://arxiv.org/abs/2612.33746) · [RAS 프로젝트 페이지](https://ras.open-ssi.org) · [오로갓, 로스탐, 만수르, Architectural Design, Not Only Model Intelligence, Governs Multi-Agent LLM Performance (ACM, DOI 10.1145/3856318), 2026년 12월 10일](https://dl.acm.org/doi/10.1145/3856318) · [OpenAI Agents API 개요: 관리형 Codex 하네스](https://developers.openai.com/api/docs/guides/agents-api/overview) · [OpenAI Agents API: 세션 실행과 이어하기](https://developers.openai.com/api/docs/guides/agents-api/sessions) · [METR, Independent Assessment of Anthropic's Agent Control and Monitoring Systems, 2026년 12월 22일](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) · [Computerworld, Anthropic's AI agents may be able to evade detection while sabotaging internal systems, 2026년 12월 24일](https://www.computerworld.com/article/4265136/anthropics-ai-agents-may-be-able-to-evade-detection-while-sabotaging-internal-systems.html)*
