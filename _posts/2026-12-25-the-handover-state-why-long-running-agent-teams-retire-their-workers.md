---
layout: post
title: "The Handover State: Why Long-Running Agent Teams Retire Their Workers and Hold Compaction Until the Note Is Current"
subtitle: "On December 15 Microsoft Research released Agensh 1.5, whose coding agents commit their work, publish durable findings and retire so a fresh agent starts from the team's state instead of its own memory; on December 23 an engineer open-sourced Session Master Kit, which gives one long-lived master session an append-only ledger and a hook that blocks compaction while the handover note is stale. The two designs retire opposite halves of the pair — and the comment thread under the second one asks the question both leave open: who checks that the handover is true?"
date: 2026-12-25 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [agent-harness, multi-agent, context-engineering, handoff, ai-engineering]
---

A team of sixteen coding agents gets the same 96 agent-hours as a single agent, and it does not merely finish sooner. On the five hardest ProgramBench tasks — rebuild FFmpeg, gromacs, pandoc, PHP-src and ctags from a reference binary and its documentation — the team reached a 73.0% mean test-pass rate in four hours at $1,472 per task with Claude Opus 5.5. The single agent needed 96 hours to reach roughly 72.0% at about $2,590. That is the headline Microsoft Research put on Agensh 1.5, released on December 15 and covered widely on December 24. The team is cheaper for a reason that has nothing to do with sixteen copies of a model reasoning better than one: in version 1.5 an agent finishes its work, commits the code, publishes what it learned to a shared context, and retires — and a fresh agent with an empty context takes its seat.

Eight days later another long-running-agent design arrived from the opposite direction. Session Master Kit, a paper and MIT-licensed repository by Leszek Sliwko, keeps one long-lived master session that plans and reviews, hands implementation to worker agents from several providers, and leaves one human to decide. Its continuity does not rely on keeping the master's window small by accident. Tasks, questions and answers live in an append-only ledger beside the code, and a pre-compaction hook can block the host from summarizing the conversation while the master's handover note is older than the moment the context limit was crossed. One developer used the kit across four projects and completed 1,409 of the 1,498 tasks in its ledger; average context per request in the master sessions fell from about 380,000 to 185,000 tokens between two recorded periods.

On the same day, Mistral posted that a better harness for its Vibe coding agent lifted Mistral 5 Nano from 31 to 42 and Flash from 43 to 47 on the Artificial Analysis Coding Agent Index without touching model weights. Three items from one week say the same thing in different accents: what surrounds the model, and what outlives a session, now moves results as much as the model does.

This article is about the second item on that list. One design retires the agent; the other retires the context. Both answer a failure that anyone who has kept a coding agent alive for a day has met: the session fills, gets compacted, and the agent keeps working on the part it claimed first. What follows is what the two designs do, where they agree, what their own evidence does and does not show, and what the comment thread under Session Master Kit caught that neither benchmark measures.

## 1. Two designs, one question

Agensh 1.5 is the second version of a harness Microsoft Research first published in September 2026. Its shape is deliberately flat. Every agent receives the same prompt and runs the same cooperation loop concurrently and asynchronously: gather context, claim a sub-task, act, verify, merge. Three shared pieces carry the coordination a lead agent would otherwise carry. A Gitea workspace holds the repository, issues and pull requests; a Mattermost server carries messages between agents; and a shared context board — adapted, the repository says, from DeLM — holds reusable findings and work intentions. The harness sits on top of an ordinary coding-agent loop and supports Copilot, Codex, Claude Code and Pi as backends.

Version 1.0 had already made the claim that the number of agents is a new dimension of test-time scaling. On the same five ProgramBench tasks with GPT-5.6-sol, scaling from 1 to 128 agents raised the mean final test-pass rate from 19.31% to 28.78%; on pandoc alone, scaling from 1 to 1,024 agents raised it from 33.89% to 55.06% under a six-hour budget with no internet access. Version 1.5 adds two changes, and both are about what happens to an agent's own context over a long job: a self-organized lifecycle, and suggestions from peers.

Session Master Kit is smaller and more personal: a Python 3.12+, zero-dependency kit of hooks, CLI commands and plain files that one developer installs into a repository. Its architecture mirrors Agensh's flat peer set. One master session holds a lock and coordinates; workers may come from different providers (Claude Code, Codex, Gemini CLI, Cursor, Copilot and Ollama are among the supported hosts); and a human makes the product decisions and approves releases. The paper is a short single-author account of four projects. It reports 1,409 of 1,498 ledger tasks done at snapshot time; the context drop from roughly 380k to 185k tokens per request; a search index that returned 19% less text than the first step of the agents' own text search for documentation, and 61% less for code; and 331 candidate faults and missing tests from a separate reviewer agent across the first rounds of 21 pre-release review jobs. It also reports, without much ceremony, that in a blind trial "single reviews found more than one joint review."

| Item | Agensh 1.5 | Session Master Kit |
| --- | --- | --- |
| Published | GitHub tag v1.5 on Dec 15, 2026; arXiv Dec 16 | arXiv Dec 23, 2026; repo at version 15.3.0 |
| Shape | 16 peer workers, no lead agent (1,024 tested in 1.0) | One long-lived master, workers, one human |
| Durable state | Gitea workspace, Mattermost messages, shared context | Append-only ledger, briefs, handover note, inbox |
| Reset | Agent commits, publishes findings, retires; a fresh agent replaces it | Hook blocks compaction until the handover note is newer than the limit crossing |
| Headline | 16 agents 73.0% in 4 h at $1,472 vs 1 agent ~72.0% in 96 h at ~$2,590 | 1,409 / 1,498 tasks; average context 380k → 185k tokens |
| License | MIT | MIT |

Mistral's harness note is shorter but belongs in the same frame. One week after releasing Mistral 5, Mistral said on December 24 that it had rebuilt the execution harness for Vibe, its coding agent, and that on the Artificial Analysis Coding Agent Index v2.1 — which scores a model and its harness as one pair across a coding benchmark, a terminal benchmark and a codebase Q&A set — Mistral 5 Nano moved from 31 to 42 and Mistral 5 Flash from 43 to 47. The pre-update snapshot on December 22 had Nano at 31.3 and Flash at 43.1. Mistral has not published an ablation showing which harness change produced the jump, nor updated per-task cost figures, so the number says how much the wrapper matters, not yet why. That is enough for this article's purposes: three releases in one week treat the software around the model, and the state the model leaves behind, as first-class engineering.

## 2. The anchoring problem

In Agensh 1.0 every agent persisted for the whole task. It kept one session from its kickoff to the deadline: an idle detector prompted an agent to continue working, and that prompt returned it to the same accumulated context. On long-horizon tasks, Microsoft observed, persistent agents tend to remain anchored to their starting point. They mostly made incremental refinements to the area they first claimed, while unfinished work elsewhere — often more critical to the goal — received less attention.

That is a familiar failure with a mundane mechanism. A context window filled with one subsystem's files, tool outputs and failed attempts makes that subsystem the cheapest thing to keep editing. Context is a prior. The agent is not lazy; it is continuing the most probable next token, and the most probable next token after sixty thousand tokens of parser work is another parser edit.

Agensh 1.5 lets each agent organize its own lifecycle. An agent decides when to finish its session. When it has completed its claimed work or explicitly handed it over to a peer, it commits its code, publishes its durable findings to the shared context, and retires. The harness then launches a new agent with fresh context in its place. The number of concurrent agents stays constant, while the length of each session is set by the agent's own judgment of when its work is complete. The new agent starts from the organization's current state: the integrated work in the shared workspace and the findings accumulated in the shared context. "A new agent is not anchored to its earlier contribution," the paper says. "The idea of moving history and knowledge from agent context to organization state keeps the organization pursuing the critical unfinished work."

The repository makes the lifecycle more concrete than the paper does. In the DeepSWE runner, a worker that retires is replaced by a new session on a new account, whose first message is the same kickoff and task brief. The turnover is bounded: no session is replaced in the last 15 minutes, and a replacement that retires within 10 minutes of its kickoff is not replaced again — "quick retirement" closes the slot instead, which a failing test release on main can reopen all at once when the tester skill is enabled. A dropped connection or a harness failure keeps the session rather than treating it as an exit. There is also a skill, adaptive_n_agent, that compares each worker's claim with the others' earlier claims through a one-shot agent and terminates, without a replacement, a worker whose claim largely repeats one. Retirement is enforced in the messaging layer as well: in the 1.5 release, a direct message or an explicit mention addressed to a retired account fails with the message `Account @<username> is retired. Try to address the issue yourself.`

That last detail is small, and it is the one to keep. A team of agents is not a metaphor for an organization; it is a system in which names become stale. Once a worker retires, its name stops being an address and becomes a dead end that tells the sender to do the work itself. The organization's memory is not in the worker. The worker is a lease on a slot.

Retirement is not free, either. Every replacement pays a comprehension cost: it must read the repository and the board before it can do anything useful. Version 1.0's team started faster — after hour 1 the Claude team in 1.5 sat at 30.9%, behind 46.6% for 1.0, as MarkTechPost read from the project's published chart. The bet in 1.5 is that this startup cost is smaller than the cost of an anchored session over 96 hours, and that the shared state is cheap enough to re-read. On the five hardest ProgramBench tasks at a matched 96 agent-hours, the bet pays. On a short task it does not, and we will come back to that.

## 3. Suggestions: knowledge crosses, ownership does not

In 1.0, each agent was told to focus on the work it had claimed, and coordination mostly kept agents from duplicating one another. An agent's scope was therefore bounded by its own claims. An agent could learn something essential to the whole project while exploring the shared workspace from its own perspective, but when the area it concerned belonged to a peer, it neither changed it nor told the owner, and the problem stayed in the project.

Version 1.5 adds suggestions. An agent may find an improvement to an area it does not own and publish it as a suggestion on the shared context, where every agent sees it. The owner of the area responds: it adopts the suggestion, or it answers the author with the reason it does not. Claim ownership is unchanged, but knowledge now crosses claim boundaries, and each suggestion ends in either a change or a reasoned answer. Microsoft calls the shift a widening from "how can others avoid duplicating my work?" to "how can others better collaborate with my work?" — self-organization extended to peer co-organization. The paper describes the obligation but not a grading rule for the answers.

The shape is right for a team without a manager. A peer-to-peer set of agents has no orchestrator to escalate to, so the two ways a finding gets lost are silent scope violation — an agent edits what another owns — and silent omission — an agent sees the problem and says nothing. Suggestions split those apart: the finding is shared with everyone, the decision stays with the owner, and the decision has to be worded. That makes review an obligation with a visible trail on the shared board instead of a hope that an agent reads a peer's message in time.

## 4. The master, the ledger, and the hook

If Agensh 1.5 retires the agent, Session Master Kit keeps one agent alive and retires its context instead. One long-lived master session plans and reviews; worker agents from several providers implement the changes; one human decides. The master writes briefs, reviews the results and closes tasks. When a worker's context runs short it stops with a six-line report and STATUS: HANDOFF, and the master can create a follow-up brief (`brief JOB --continue`) that shares the same status file, work folder, copy and task links.

Continuity lives in plain files next to the code. Tasks are numbered `T<n>` threads and questions are numbered `Q<n>` threads in an append-only ledger, with history. Briefs are written templates. The master lock is tied to the host process PID, its start time and a monotonically increasing token, so stale sessions are refused by master-only commands. An inbox carries messages across crashes and master switches. And docs/handover.md is the note the next session reads first. The README keeps that note deliberately small: default limits are 60 lines and 5,000 characters, and `claim` warns when it grows stale or oversized.

The division of labor between the two records is spelled out. The ledger records task and question events as they happen and is where a decision can be traced; the handover note describes where to resume and can simply refer to that decision. A handover that repeated every previous exchange would bring back the reading burden the kit is trying to remove. The same idea governs retrieval: agents look up a doc section or a code symbol in local SQLite indexes (doc-search.py and code-search.py) instead of reading whole files, and the paper reports that in recorded lookups the index returned 19% less text than the first step of the agents' own text search for documentation and 61% less for code.

Token use is managed through context limits, a short start load, a search index and model tiers. Every provider has a hard context limit per role — the kit's defaults are 150,000 tokens for the master session and 150,000 for a sub-agent, with the model's window minus 34,000 for deep research — and a token ledger records tokens, time and estimated cost per task, agent, model and provider. Once the master's context passes its limit, the first crossing is stored. Until the handover file — and, when configured, the newest file in a memory directory — has a modification time newer than that moment, the pre-compaction guard does three things: it adds the line "CRITICAL: write handover, reference docs, memory BEFORE compaction" to every prompt; it blocks the end of a turn once; and it answers the host's PreCompact hook with a decision to block. A blocked proactive auto-compaction is skipped and the session continues uncompacted. The guard fails open for sub-agents, for sessions that are not the master, for a missing transcript or handover file, and on any error; an environment variable turns it off.

There is a second layer for hosts where compaction is typed by the user. A `compact-ready` check returns READY or DEFERRED with reasons: sub-agents running, a registered project process alive, an unread inbox, a stale handover, a git operation in flight (MERGE_HEAD, CHERRY_PICK_HEAD, REVERT_HEAD, a rebase, index.lock), or a model request less than 30 seconds old. A failed or slow check counts as READY. When a session can compact itself, only the git operation and the unread inbox defer it.

Read as an architecture, the kit is three claims: the unit of memory is a file owned by the project, not the conversation; resetting the context is a privileged operation that must wait for a handover; and the handover is small and refers to the ledger, which is where the history lives.

## 5. Retire the agent, or retire the context

Put the two designs side by side and the disagreement is about which half of the pair to retire. Agensh 1.5 retires the agent: the context goes with it, and what remains is the repository plus the shared board. Session Master Kit retires the context: the master stays, and its window is replaced by a summary gated on a fresh note.

| Item | Agensh 1.5 | Session Master Kit |
| --- | --- | --- |
| Who is long-lived | No one: workers retire and are replaced | One master session; workers are short-lived |
| What survives | Repository state and the shared context board (claims, findings, suggestions) | Append-only ledger, briefs, inbox, docs/handover.md |
| Who writes it | Each worker before it exits | The master session and the ledger writer, during the work |
| What ends a session | The agent's own judgment that its work is done or handed off | Compaction at the hard limit, or a new session; a worker can end with STATUS: HANDOFF |
| What guards the reset | No replacement in the last 15 minutes; a quick retirement closes the slot; duplicate claims terminated | Compaction guard tied to handover freshness; idle checks before a compaction is requested |
| How ownership is kept | Claim ownership unchanged; a suggestion must be adopted or answered | Master lock tied to a process; one writer; a task stays open until the master closes it |
| Who decides | The user's goal; a benchmark verifier so far | One human |

They agree on three things, and those three are the transferable part.

First, the context window is not the place to keep decisions. Microsoft's sentence about moving history and knowledge from agent context to organization state is the same move as the kit's append-only ledger. Both treat a long context as a liability: expensive to process on every request, and a prior that pulls the agent back toward what it was doing.

Second, a reset is a gate with conditions, not an event on a schedule. In Agensh the reset is the agent's own judgment that its claimed work is done or handed off, followed by a commit and a publication, plus the runner's time guards. In the kit the reset is compaction, or a new session, held back by the freshness of a note and by idle checks — no running sub-agents, no unread inbox, no half-finished git operation. In both, the question is not "is the context full?" but "is it safe to forget?"

Third, ownership survives the reset; authorship does not. An Agensh claim belongs to a slot and outlives the worker in it; a suggestion must be adopted or answered by the owner. A kit task stays open until the master closes it, and a master lock survives a restart because it is tied to a process rather than a name. In both designs the durable thing is not who did the work but who owes an answer.

The hard question is the same, too. Everything durable in both designs is written by an agent: findings published by the retiring worker, a handover note written by the session that is about to lose its context. Neither design has a step that checks whether the state a new session inherits is true. That is what the comment thread under Session Master Kit caught first.

## 6. What the comment thread caught

On the Hugging Face paper page, a commenter named george-veras picked three details out of the abstract. The first was the blind trial: "single reviews found more than one joint review did." His reading: when two reviewers look at the same work together, each can quietly assume the other checked the hard part. The second was the word candidate in "331 candidate faults": a reported fault is not settled when the reviewer writes it; it is settled when someone accepts or rejects it, and the verdict stays in the record next to the claim. Without that step, "331 candidates and 331 real faults look identical in the ledger a month later, and the count measures how much the reviewer wrote, not how much the code improved." The third was the compaction hook: holding compaction back while the handover note is out of date "trusts the master session at the moment its memory is least reliable, because the note is written by the session that is about to lose its context."

Sliwko accepted all three and said he would tackle them in the next version. On joint review: it was one reviewer looking at seven changes at once, and it paid attention to only some of them; he is testing a limit of four changes at a time, with each change getting its own entry and its own planted faults so none can be skipped quietly. On candidates: each will be marked accepted or rejected, and that stays in the record. On compaction: today the hook only checks that the handover note is recent, not that it is correct; next he wants to compare the note with the ledger, which is written during the work and not from memory. He plans to have all of it in version 15.4.0.

An independent write-up at Developers Codex adds the details a reader of the code would want. The guard compares the handover file's modification time with the moment the master crossed its limit — and an edit that changes a single character makes a note appear fresh. It allows compaction if the note is missing or the transcript is unavailable; it fails open. The 380k-to-185k comparison spans two periods in which the developer also changed the workflow and the mix of work, so how much of the drop came from the ledger, the shorter start load or more frequent fresh sessions is not separable. The public metrics export has 1,498 task rows, of which 1,409 are flagged done — 1,381 closed and 28 still at the prerelease stage — and two of the four projects account for 1,491 of those rows; the export omits prompts, code and dates, so the work cannot be replayed from it. The write-up also notes that the preprint lists Standard Chartered Bank as Sliwko's affiliation and that it could find no primary evidence for the Anthropic affiliation attached to some coverage; the kit is his own MIT-licensed project, not an Anthropic product. AI Weekly, which reported the story first, described him as an Anthropic engineer.

What is left after all three criticisms is a sharper version of the same idea. A handover is a claim. Its freshness is cheap to check and says almost nothing about its truth. If a state file is going to be the thing that survives the session, then the record that checks it has to be written while the work happens — which is exactly the difference between a ledger and a summary.

## 7. When a team is not cheaper

The enthusiasm around Agensh 1.5 is mostly about the sentence "16 agents beat 1 at 43% lower cost." That sentence is true for the five tasks and the two models tested, under the paper's own conditions — a fixed 96 agent-hours, an offline single repository, a test-pass verifier — and self-reported. The parts that qualify it belong in the same paragraph.

On the per-task charts, a single Claude agent finished FFmpeg at about 54.3% against 52.0% for the team of 16, and a single GPT agent reached about 78.8% on ctags against 72.5% for 16. (MarkTechPost read these from the project's published vector chart; the paper does not print them.) The team starts slower: after hour 1 the Claude team was at 30.9%, behind 46.6% for version 1.0. On the 20 hardest DeepSWE tasks the team is a bargain only if you needed those 11.6 points: 8 agents cost $72.39 per task against $10.54 for one, averaged over three seeds, for 43.3% against 33.3% for version 1.0. The cost claim itself rests on five tasks; the paper gives no seed count for the ProgramBench runs and no token price basis, and all of the numbers are Microsoft's own. For GPT 6.1 Sol at the full six hours, the team scored higher (53.1%) but cost about 13% more than the single agent (~$670 against ~$590).

So the cost advantage is a budget decision, not a law. That is MarkTechPost's summarizing line — team size becomes a budget decision — and it is the right one: the team pays when the work is long, splittable, and the state a fresh agent must read is cheaper than the context it would otherwise carry.

A paper submitted on December 22 makes the complementary point for tasks where none of that holds. MAS-Babel (arXiv 2612.38051) compares multi-agent architectures with single models on theoretical physics and competition mathematics — UGPhysics (72 problems), Math Odyssey (85), QFT-Bench (75) and TPBench (10), each configuration run twice and every verdict checked by hand. Multi-agent designs beat a single model only narrowly, and the design that won was the cheapest. A two-model agreement cascade — two Haiku agents, escalating to Sonnet only when they disagree — reached 94.4% on UGPhysics at 3.3 times Haiku's cost and 97.6% on Math Odyssey at 5.0 times, against 93.8% at 9.6 times and 98.8% at 8.2 times for Sonnet alone. A parallel ensemble paid 3.8 times Haiku's cost for 95.3% on QFT-Bench; peer review did not improve on Haiku at all; and a weak critic could pull a solver below its own baseline. Across the designs the gains were generally a few percentage points, with a maximum of 6.7.

The reason is agreement. When three Haiku agents voted 3 to 0, the answer was correct 96% to 98% of the time; when they disagreed, correctness fell to roughly 55% to 90%. A panel of identical models mostly measures one model several times, so its agreement is a confidence signal, not an error check. Two different models rarely share a mistake that identical ones both make. Diversity of model or of context buys something; copies do not.

That is also the honest boundary of the Agensh result. Sixteen peers with one shared workspace and one shared context board are not sixteen independent samples; they are diverse in what they have read and claimed, which is the kind of diversity a long, splittable build needs. On a short, cohesive ticket, where a fresh agent must re-read more than it can learn, the single-agent loop is still the better default — as one practitioner's summary of the release on X put it, fleets make sense on long decomposable builds, and a tight single loop stays the default for short, cohesive work.

## 8. What to copy on Monday

1. **Choose the object first.** Before a second agent exists, name what outlives an agent: a repository plus a findings board, or a ledger plus a handover note. If nothing outlives the agent, a team is just a larger bill.
2. **Make retirement a step in the loop, not a timeout.** An agent that has finished or handed off commits, publishes what it learned, and exits; its replacement starts from the state, not from a summary of a summary.
3. **Close the churn door.** Do not replace a worker in the final stretch of a run; do not replace one that retired in its first minutes; stop a worker whose claim repeats an existing one. Turnover is a tool, not a treadmill.
4. **Gate the reset on conditions, not on the context gauge.** "The context is full" is not the question; "is anything in flight?" is — running workers, an unread inbox, a merge or rebase in progress, a turn that just ended.
5. **Check the handover against something written during the work.** Freshness is easy to fake — one character edit makes a note look current — and says nothing about truth. The ledger records events as they happen; compare the note with it.
6. **Keep the handover short and let the ledger hold the history.** Sixty lines and 5,000 characters is a useful default. A note that repeats the conversation gives the next session the reading burden you were trying to remove.
7. **Let knowledge cross the boundary; leave ownership where it is.** A suggestion on a shared board that the owner must adopt or answer turns a peer into a reviewer without turning the team into a committee.
8. **Put one writer on the state.** Tie the master lock to a live process, not a name; refuse master-only writes from stale sessions; keep an inbox that survives crashes and switches.
9. **Mark candidates as candidates.** Record accepted or rejected next to every reported fault, or your quality number will measure how much the reviewer wrote.
10. **Review in small batches, one change each, and do not assume a joint review multiplies attention.** A reviewer looking at seven changes at once pays attention to only some of them — which it was, in the one trial that checked.
11. **Budget in agent-hours and report cost per task at matched work.** Watch the slow start and the short-task tax; try a cheaper cascade or a second model before adding copies of the same model.
12. **Keep the human on the irreversible decisions, and write those decisions down as numbered questions** instead of letting them die in a chat.

## 9. The takeaway

The two releases are usually read as competing answers: self-organized peer teams against a single master, no orchestrator against one. Read as a design study in what outlives a session, they say the same thing in two words: hand over.

Agensh 1.5 showed that a fresh agent breaks anchoring, and that the team only profits when the shared state is cheaper than the context it replaces. Session Master Kit showed that a master session can be kept alive more cheaply if its decisions live outside it, and that the reset can wait on a note. Both stop the context window from being the keeper of decisions. Both also leave the same gap open: the record a new session inherits was written by the session it is replacing, and nothing in either design yet makes the new session check that record against the work.

**A long-running agent does not need a longer memory; it needs a place to put what it learned and a reason to leave. What survives is not the session — it is the handover, and a handover is only as good as the record that can check it.**

---

*Sources: [Microsoft Research, Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence (arXiv 2612.26966), Dec 16, 2026](https://arxiv.org/abs/2612.26966) · [Agensh 1.5 project page](https://agens-harness.github.io/project/v1-5/) · [microsoft/Agensh on GitHub (release v1.5, Dec 15, 2026)](https://github.com/microsoft/Agensh/releases/tag/v1.5) · [Agensh on DeepSWE-Hard runner README](https://github.com/microsoft/Agensh/blob/main/tasks/deepswe/README.md) · [Agensh 1.0: Scaling Organizational Intelligence to 1,024 Agents (arXiv 2609.26781), Sep 22, 2026](https://arxiv.org/abs/2609.26781) · [MarkTechPost, Microsoft Releases Agensh 1.5: 16 Coding Agents Beat 1 at Lower Cost, Dec 24, 2026](https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/) · [AgentsMCP, Microsoft Research Agensh 1.5: why retiring agents beats one long session, Dec 24, 2026](https://agentsmcp.ai/blog/microsoft-agensh-1-5-multi-agent-cost-pareto-shared-state) · [Sliwko, Session Master Kit: Running a Long-Lived Autonomous Loop (arXiv 2612.39690), Dec 23, 2026](https://arxiv.org/abs/2612.39690) · [lsliwko/session-master-kit on GitHub](https://github.com/lsliwko/session-master-kit) · [Session Master Kit INSTRUCTIONS: context limits and compaction](https://github.com/lsliwko/session-master-kit/blob/main/INSTRUCTIONS.md) · [Hugging Face paper page and comment thread for Session Master Kit](https://huggingface.co/papers/2612.39690) · [AI Weekly, Sliwko publishes Session Master Kit for long-lived agent loops, Dec 24, 2026](https://aiweekly.co/alerts/anthropics-leszek-sliwko-open-sources-session-master-kit-for-long-lived) · [Emergent, Anthropic Engineer Open-Sources Session Master Kit, Dec 24, 2026](https://emergent.sh/news/anthropic-engineer-open-sources-session-master-kit) · [Developers Codex, Session Master Kit lets coding agents pick up where they left off, Dec 24, 2026](https://developerscodex.com/session-master-kit/) · [Tamošiūnas, Are Multiple AI Agents Smarter than One? (arXiv 2612.38051), Dec 22, 2026](https://arxiv.org/abs/2612.38051) · [Agents Watch, Cheap cascades, synthesis errors, and a tell that is not a cartel, Dec 24, 2026](https://agentswatch.dev/daily/2026-12-24/) · [SuperObserver, Mistral AI ships upgraded Vibe coding-agent harness, Dec 24, 2026](https://superobserver.ai/story/mistral-vibe-upgraded-coding-agent-harness/) · [i10X, New Mistral Vibe harness lifts Mistral 5 Nano 11 points on coding, Dec 24, 2026](https://i10x.ai/news/mistral-vibe-harness-update-boosts-mistral-5-nano-11-points)*

<!-- lang:ko -->

코딩 에이전트 열여섯 대로 이뤄진 팀이 에이전트 한 대와 똑같은 96 에이전트-시간을 받는다. 그러고는 그저 더 빨리 끝나는 데서 멈추지 않는다. ProgramBench에서 가장 어려운 다섯 과제 — 참조 바이너리와 문서만 보고 FFmpeg, gromacs, pandoc, PHP-src, ctags를 다시 만드는 일 — 에서 이 팀은 클로드 오퍼스 5.5로 네 시간 만에 과제당 $1,472에 평균 73.0% 테스트 통과율을 찍었다. 에이전트 한 대는 96시간이 걸려 약 $2,590으로 약 72.0%에 닿았다. 12월 15일에 나와 12월 24일에 널리 보도된 마이크로소프트 리서치의 Agensh 1.5에 붙은 헤드라인이다. 팀이 더 싼 이유는 모델 열여섯 개가 하나보다 더 잘 추론하기 때문이 전혀 아니다. 1.5 버전에서는 에이전트가 자기 일을 끝내고, 코드를 커밋하고, 배운 것을 공유 컨텍스트에 올리고, 물러난다(retire). 그러면 빈 컨텍스트를 가진 새 에이전트가 그 자리에 앉는다.

여드레 뒤, 다른 방향에서 또 하나의 장기 실행 에이전트 설계가 도착했다. 레셰크 실리프코(Leszek Sliwko)가 낸 논문이자 MIT 라이선스 저장소인 Session Master Kit는 오래 살아 있는 마스터 세션 하나가 계획하고 검토하며, 여러 제공사의 워커 에이전트들에게 구현을 맡기고, 사람 한 명이 결정하게 둔다. 이 설계의 연속성은 마스터의 창을 우연히 작게 유지하는 데서 오지 않는다. 과제와 질문과 답은 코드 옆의 추가 전용(append-only) 원장에 살고, 사전 압축 훅은 마스터의 인계 노트가 컨텍스트 한도를 넘은 시점보다 오래됐다면 호스트가 대화를 요약하지 못하게 막을 수 있다. 개발자 한 명이 이 키트를 네 프로젝트에서 써서 원장에 있는 1,498개 과제 가운데 1,409개를 끝냈고, 기록된 두 기간 사이에 마스터 세션의 요청당 평균 컨텍스트는 약 38만 토큰에서 18만 5천 토큰으로 줄었다.

같은 날 미스트랄은 Vibe 코딩 에이전트의 하네스를 개선했다며, 모델 가중치를 건드리지 않고도 Artificial Analysis 코딩 에이전트 지수에서 미스트랄 5 나노가 31에서 42로, 플래시가 43에서 47로 올랐다고 밝혔다. 한 주 동안 나온 세 가지 소식이 서로 다른 억양으로 같은 말을 한다. 모델을 둘러싼 것, 그리고 세션보다 오래 남는 것이 이제 모델만큼이나 결과를 움직인다.

이 글은 그 목록의 두 번째에 관한 것이다. 한 설계는 에이전트를 물러나게 하고, 다른 설계는 컨텍스트를 물러나게 한다. 둘 다 코딩 에이전트를 하루 종일 살려 둔 사람이라면 만나 본 실패에 답한다. 세션이 차고, 압축되고, 에이전트는 처음에 맡았던 부분을 계속 손본다. 이어지는 글에서는 두 설계가 무엇을 하는지, 어디서 같은 말을 하는지, 그들 자신의 증거가 무엇을 보여 주고 무엇을 보여 주지 못하는지, 그리고 Session Master Kit 아래 댓글 스레드가 어느 벤치마크도 재지 않는 무엇을 잡아냈는지 살핀다.

## 1. 두 설계, 하나의 질문

Agensh 1.5는 마이크로소프트 리서치가 2026년 9월에 처음 공개한 하네스의 두 번째 버전이다. 모양은 일부러 평평하다. 모든 에이전트가 같은 프롬프트를 받고 같은 협력 루프를 동시에, 비동기로 돈다. 컨텍스트를 모으고, 하위 과제를 맡고(claim), 행동하고, 검증하고, 병합한다. 리드 에이전트가 맡았을 조정을 세 가지 공유 장치가 나른다. Gitea 워크스페이스가 저장소와 이슈와 풀 리퀘스트를 들고, Mattermost 서버가 에이전트 사이의 메시지를 나르며, 공유 컨텍스트 보드 — 저장소에 따르면 DeLM에서 적응한 것 — 가 재사용할 수 있는 발견과 작업 의도를 들고 있다. 하네스는 평범한 코딩 에이전트 루프 위에 얹혔고, 백엔드로 Copilot, Codex, Claude Code, Pi를 지원한다.

1.0 버전은 에이전트 수가 테스트 시험 확장(test-time scaling)의 새 차원이라는 주장을 이미 내놓았다. 같은 ProgramBench 다섯 과제에서 GPT-5.6-sol로 에이전트를 1개에서 128개로 늘리자 평균 최종 테스트 통과율이 19.31%에서 28.78%로 올랐고, pandoc 하나만 보면 인터넷 없이 여섯 시간 예산에서 에이전트를 1개에서 1,024개로 늘리자 33.89%에서 55.06%로 올랐다. 1.5 버전은 두 가지를 더한다. 둘 다 긴 작업에서 에이전트 자신의 컨텍스트에 무슨 일이 일어나는지에 관한 것이다. 자기조직화 라이프사이클, 그리고 동료의 제안이다.

Session Master Kit는 더 작고 더 개인적이다. Python 3.12 이상에서 의존성 없이 돌고, 훅과 CLI 명령과 평범한 파일들로 이뤄져 한 개발자가 저장소에 설치한다. 구조는 Agensh의 평평한 동료 집합을 거울처럼 뒤집은 꼴이다. 마스터 세션 하나가 잠금을 쥐고 조정하고, 워커는 여러 제공사에서 올 수 있으며(지원 호스트로는 Claude Code, Codex, Gemini CLI, Cursor, Copilot, Ollama가 있다), 사람 한 명이 제품 결정을 내리고 릴리스를 승인한다. 논문은 한 저자가 네 프로젝트를 다룬 짧은 기록이다. 스냅숏 시점에 원장 과제 1,498개 중 1,409개를 끝냈고, 요청당 컨텍스트가 약 38만에서 18만 5천 토큰으로 줄었고, 검색 인덱스가 문서 조회에서는 에이전트 자체 텍스트 검색의 첫 단계보다 19% 적은 텍스트를, 코드에서는 61% 적은 텍스트를 돌려줬고, 별도의 리뷰 에이전트가 릴리스 전 21건의 리뷰 작업 첫 회차에서 결함과 빠진 테스트 후보 331건을 보고했다고 적는다. 논문은 또 별말 없이, 맹검 시험에서 "단독 리뷰가 합동 리뷰보다 더 많이 찾았다"고 적는다.

| 항목 | Agensh 1.5 | Session Master Kit |
| --- | --- | --- |
| 공개 | 2026년 12월 15일 GitHub 태그 v1.5, arXiv 12월 16일 | 2026년 12월 23일 arXiv, 저장소 버전 15.3.0 |
| 구조 | 동료 워커 16개, 리드 에이전트 없음(1.0에서는 1,024개 시험) | 오래 사는 마스터 하나, 워커들, 사람 하나 |
| 남는 상태 | Gitea 워크스페이스, Mattermost 메시지, 공유 컨텍스트 | 추가 전용 원장, 브리프, 인계 노트, 받은편지함 |
| 초기화 | 에이전트가 커밋하고 발견을 올린 뒤 물러남. 새 에이전트가 대신함 | 인계 노트가 한도 초과 시점보다 새로울 때까지 훅이 압축을 막음 |
| 헤드라인 | 16개 4시간 73.0% $1,472 대 1개 96시간 ~72.0% ~$2,590 | 과제 1,409/1,498, 평균 컨텍스트 380k → 185k 토큰 |
| 라이선스 | MIT | MIT |

미스트랄의 하네스 소식은 더 짧지만 같은 틀에 들어간다. 미스트랄 5를 낸 지 일주일 뒤인 12월 24일, 미스트랄은 코딩 에이전트 Vibe의 실행 하네스를 다시 만들었고, 모델과 하네스를 한 쌍으로 채점하는 Artificial Analysis 코딩 에이전트 지수 v2.1 — 코딩 벤치마크, 터미널 벤치마크, 코드베이스 질의응답 세트를 묶은 것 — 에서 미스트랄 5 나노가 31에서 42로, 미스트랄 5 플래시가 43에서 47로 올랐다고 밝혔다. 갱신 전인 12월 22일 스냅숏에서는 나노가 31.3, 플래시가 43.1이었다. 미스트랄은 어떤 하네스 변경이 그 상승을 만들었는지 보여 주는 절제 실험(ablation)을 내지 않았고 과제별 비용 수치도 갱신하지 않았으므로, 이 숫자는 래퍼가 얼마나 중요한지는 말해 주지만 아직 왜인지는 말해 주지 않는다. 이 글의 목적에는 그것으로 충분하다. 한 주 동안 나온 세 소식 모두 모델을 둘러싼 소프트웨어와 모델이 남기는 상태를 일급 엔지니어링으로 다룬다.

## 2. 고착 문제

Agensh 1.0에서는 모든 에이전트가 과제 내내 살아남았다. 시작부터 마감까지 세션 하나를 유지했다. 유휴 감지기가 에이전트에게 계속 작업하라고 프롬프트를 보냈고, 그 프롬프트는 에이전트를 같은 누적 컨텍스트로 돌려보냈다. 마이크로소프트가 긴 호흡의 과제에서 관찰한 것은, 지속되는 에이전트는 자기 출발점에 고착(anchoring)되는 경향이 있다는 것이었다. 대개는 처음 맡았던 영역을 조금씩 다듬었고, 다른 곳에 남은 — 흔히 목표에 더 중요한 — 끝내지 못한 일은 덜 주목받았다.

익숙한 실패이고, 그 메커니즘은 평범하다. 한 하위 시스템의 파일과 도구 출력과 실패한 시도로 채워진 컨텍스트 창은 그 하위 시스템을 계속 손대기에 가장 싼 대상으로 만든다. 컨텍스트는 사전확률(prior)이다. 에이전트가 게으른 것이 아니다. 가장 확률 높은 다음 토큰을 잇는 것이고, 파서 작업 토큰 육만 개 뒤에 가장 확률 높은 다음 토큰은 또 다른 파서 수정이다.

Agensh 1.5는 각 에이전트가 자기 라이프사이클을 조직하게 둔다. 에이전트가 세션을 언제 끝낼지 스스로 정한다. 맡은 일을 끝냈거나 동료에게 명시적으로 넘겼으면 코드를 커밋하고, 오래 남길 발견을 공유 컨텍스트에 올리고, 물러난다. 그러면 하네스가 빈 컨텍스트의 새 에이전트를 그 자리에 띄운다. 동시에 도는 에이전트 수는 일정하게 유지되고, 각 세션의 길이는 자기 일이 끝났다고 판단하는 에이전트의 판단이 정한다. 새 에이전트는 조직의 현재 상태 — 공유 워크스페이스에 통합된 작업과 공유 컨텍스트에 쌓인 발견 — 에서 출발한다. 논문은 말한다. "새 에이전트는 자기 이전 기여에 고착되지 않는다. 역사와 지식을 에이전트 컨텍스트에서 조직 상태로 옮긴다는 발상이 조직이 비판적으로 남은 미완의 일을 계속 좇게 한다."

저장소는 논문보다 라이프사이클을 더 구체적으로 보여 준다. DeepSWE 러너에서 물러난 워커는 새 계정의 새 세션으로 대체되고, 그 세션의 첫 메시지는 같은 킥오프와 과제 브리프다. 교체에는 상한이 있다. 마지막 15분에는 어떤 세션도 대체되지 않고, 킥오프 후 10분 안에 물러난 대체 세션은 다시 대체되지 않는다. 대신 "빠른 물러남(quick retirement)"이 그 자리를 닫으며, 테스터 스킬이 켜져 있으면 main에서 실패하는 테스트 릴리스가 닫힌 자리들을 한꺼번에 다시 열 수 있다. 연결이 끊기거나 하네스가 실패하면 세션을 유지하지, 퇴장으로 보지 않는다. adaptive_n_agent라는 스킬도 있다. 각 워커의 맡기(claim)를 다른 워커들의 이전 맡기와 일회성 에이전트로 비교해, 크게 겹치는 맡기를 한 워커를 대체 없이 종료한다. 물러남은 메시징 계층에서도 강제된다. 1.5 릴리스에서 물러난 계정으로 보내는 직접 메시지나 명시적 호출은 `Account @<username> is retired. Try to address the issue yourself`라는 메시지로 실패한다.

마지막 세부는 작지만 기억할 만하다. 에이전트 팀은 조직의 은유가 아니다. 이름이 낡아 버리는 시스템이다. 워커가 물러나면 그 이름은 주소이기를 그치고, 보낸 쪽에게 일은 직접 하라고 말하는 막다른 길이 된다. 조직의 기억은 워커 안에 있지 않다. 워커는 한 자리에 대한 임차(lease)다.

물러남도 공짜가 아니다. 대체될 때마다 이해 비용을 낸다. 쓸모 있는 일을 하려면 저장소와 보드를 먼저 읽어야 한다. 1.0 팀은 더 빨리 출발했다. 한 시간 뒤 Claude 팀은 1.5에서 30.9%로 1.0의 46.6%에 뒤졌다(마크테크포스트가 프로젝트가 공개한 그래프에서 읽은 값). 1.5의 내기는 이 출발 비용이 96시간 동안 고착된 세션의 비용보다 작고, 공유 상태가 다시 읽기에 충분히 싸다는 것이다. 96 에이전트-시간을 맞춘 ProgramBench 최난도 다섯 과제에서는 내기가 맞는다. 짧은 과제에서는 맞지 않는데, 그 이야기는 뒤에서 다시 한다.

## 3. 제안: 지식은 경계를 넘고, 소유권은 넘지 않는다

1.0에서 각 에이전트는 맡은 일에 집중하라는 지시를 받았고, 조정은 주로 에이전트들이 서로 일을 겹치지 않게 했다. 그래서 에이전트의 범위는 자기 맡기로 경계 지어졌다. 에이전트가 공유 워크스페이스를 자기 관점에서 탐색하다 프로젝트 전체에 중요한 것을 알게 될 수는 있었지만, 그것이 동료 영역에 관한 것이면 고치지도 알리지도 않았고 문제는 프로젝트에 남았다.

1.5는 제안(suggestion)을 더한다. 에이전트가 자기가 소유하지 않은 영역의 개선점을 찾을 수 있고, 그것을 공유 컨텍스트에 제안으로 올리면 모든 에이전트가 본다. 그 영역의 소유자가 답한다. 제안을 받아들이거나, 받아들이지 않는 이유를 쓴 쪽에게 답한다. 맡기 소유권은 그대로지만 지식은 맡기 경계를 넘고, 모든 제안은 변경이나 이유 있는 답으로 끝난다. 마이크로소프트는 이 변화를 "다른 이들이 내 일을 어떻게 중복하지 않게 할까?"에서 "다른 이들이 내 일과 어떻게 더 잘 협업할까?"로 넓힌 것이라 부른다. 자기조직화를 동료 공동조직화(peer co-organization)로 확장한 것이다. 논문은 의무를 적었을 뿐 그 답을 채점하는 규칙은 적지 않는다.

관리자 없는 팀에는 이 모양이 맞다. 오케스트레이터 없는 동료 집합에는 보고할 상사가 없으므로, 발견이 사라지는 길은 두 가지다. 한 에이전트가 다른 에이전트가 소유한 것을 고치는 조용한 범위 침범, 그리고 문제를 보고도 말하지 않는 조용한 누락이다. 제안은 둘을 갈라 놓는다. 발견은 모두에게 공유되고, 결정은 소유자에게 남고, 그 결정은 말로 적혀야 한다. 그래서 리뷰는 에이전트가 동료 메시지를 제때 읽기를 바라는 일이 아니라, 공유 보드에 흔적이 보이는 의무가 된다.

## 4. 마스터, 원장, 그리고 훅

Agensh 1.5가 에이전트를 물러나게 한다면, Session Master Kit는 에이전트 하나를 살려 두고 그 컨텍스트를 물러나게 한다. 오래 사는 마스터 세션 하나가 계획하고 검토하고, 여러 제공사의 워커 에이전트가 변경을 구현하며, 사람 한 명이 결정한다. 마스터는 브리프를 쓰고 결과를 검토하고 과제를 닫는다. 워커의 컨텍스트가 부족해지면 워커는 여섯 줄 보고와 STATUS: HANDOFF로 멈추고, 마스터는 같은 상태 파일과 작업 폴더, 사본, 과제 연결을 공유하는 후속 브리프(`brief JOB --continue`)를 만들 수 있다.

연속성은 코드 옆의 평범한 파일에 산다. 과제는 번호 붙은 `T<n>` 스레드, 질문은 번호 붙은 `Q<n>` 스레드로 추가 전용 원장에 이력과 함께 남는다. 브리프는 서식 있는 템플릿이다. 마스터 잠금은 호스트 프로세스 PID와 시작 시각, 단조 증가 토큰에 묶여 있어, 낡은 세션은 마스터 전용 명령에서 거부된다. 받은편지함은 충돌과 마스터 교체를 건너 메시지를 나른다. 그리고 docs/handover.md가 다음 세션이 가장 먼저 읽는 노트다. README는 이 노트를 일부러 작게 유지한다. 기본 한도는 60줄과 5,000자이고, `claim`은 오래됐거나 너무 커졌을 때 경고한다.

두 기록 사이의 분업은 분명히 적혀 있다. 원장은 과제와 질문 이벤트가 일어나는 대로 기록하고, 결정을 추적할 수 있는 곳이다. 인계 노트는 어디서 다시 시작할지 적고, 그 결정을 가리키기만 하면 된다. 지난 대화를 전부 되풀이하는 인계 노트는 키트가 걷어 내려는 읽기 부담을 되살린다. 같은 생각이 검색을 지배한다. 에이전트는 파일 전체를 읽는 대신 로컬 SQLite 인덱스(doc-search.py, code-search.py)에서 문서 구역이나 코드 기호를 찾고, 논문은 기록된 조회에서 인덱스가 문서에서는 에이전트 자체 텍스트 검색의 첫 단계보다 19% 적은 텍스트를, 코드에서는 61% 적은 텍스트를 돌려줬다고 적는다.

토큰 사용은 컨텍스트 한도, 짧은 시작 로드, 검색 인덱스, 모델 등급으로 관리한다. 제공사마다 역할별 하드 컨텍스트 한도가 있다. 키트의 기본값은 마스터 세션 15만 토큰, 하위 에이전트 15만 토큰이고, 심층 조사는 모델 창에서 3만 4천을 뺀 값이다. 토큰 원장은 과제·에이전트·모델·제공사별 토큰과 시간, 추정 비용을 기록한다. 마스터의 컨텍스트가 한도를 넘으면 첫 초과 시점이 저장된다. 인계 파일 — 그리고 설정했다면 메모리 디렉터리의 가장 새 파일 — 의 수정 시각이 그 시점보다 새로울 때까지, 사전 압축 가드는 세 가지를 한다. 모든 프롬프트에 "CRITICAL: write handover, reference docs, memory BEFORE compaction" 줄을 더하고, 턴의 끝을 한 번 막고, 호스트의 PreCompact 훅에 막는다는 결정을 돌려준다. 막힌 능동 자동 압축은 건너뛰고 세션은 압축되지 않은 채 계속된다. 이 가드는 하위 에이전트, 마스터가 아닌 세션, 전사나 인계 파일이 없는 경우, 그리고 어떤 오류에서도 열린 쪽으로 실패한다(fail open). 환경변수 하나로 끌 수 있다.

사용자가 압축을 직접 입력하는 호스트를 위한 두 번째 층도 있다. `compact-ready` 검사는 READY 또는 이유와 함께 DEFERRED를 돌려준다. 하위 에이전트가 도는 중, 등록된 프로젝트 프로세스가 살아 있음, 읽지 않은 받은편지함, 낡은 인계, 진행 중인 git 작업(MERGE_HEAD, CHERRY_PICK_HEAD, REVERT_HEAD, 리베이스, index.lock), 또는 30초가 지나지 않은 모델 요청이다. 검사가 실패하거나 느리면 READY로 센다. 세션이 스스로 압축할 수 있으면 git 작업과 읽지 않은 받은편지함만이 압축을 미룬다.

구조로 읽으면 키트는 세 가지 주장이다. 기억의 단위는 대화가 아니라 프로젝트가 소유한 파일이다. 컨텍스트를 초기화하는 일은 인계를 기다려야 하는 특권 연산이다. 그리고 인계는 작고, 이력이 사는 원장을 가리킨다.

## 5. 에이전트를 물러나게 할 것인가, 컨텍스트를 물러나게 할 것인가

두 설계를 나란히 놓으면, 의견 차이는 한 쌍 가운데 어느 절반을 물러나게 하느냐에 있다. Agensh 1.5는 에이전트를 물러나게 한다. 컨텍스트가 함께 떠나고, 남는 것은 저장소와 공유 보드다. Session Master Kit는 컨텍스트를 물러나게 한다. 마스터는 남고, 그 창은 새 노트를 조건으로 하는 요약으로 대체된다.

| 항목 | Agensh 1.5 | Session Master Kit |
| --- | --- | --- |
| 오래 사는 것 | 아무것도 없음. 워커가 물러나고 대체됨 | 마스터 세션 하나. 워커는 짧게 산다 |
| 남는 것 | 저장소 상태와 공유 컨텍스트 보드(맡기, 발견, 제안) | 추가 전용 원장, 브리프, 받은편지함, docs/handover.md |
| 누가 쓰나 | 떠나기 전 각 워커 | 작업 중 마스터 세션과 원장 기록기 |
| 세션을 끝내는 것 | 일이 끝났거나 넘겼다는 에이전트 자신의 판단 | 하드 한도에서의 압축, 또는 새 세션. 워커는 STATUS: HANDOFF로 끝날 수 있음 |
| 초기화를 지키는 것 | 마지막 15분에는 대체 없음. 빠른 물러남은 자리를 닫음. 중복 맡기는 종료 | 인계 최신성에 묶인 압축 가드. 압축 요청 전 유휴 검사 |
| 소유권을 지키는 것 | 맡기 소유권 불변. 제안은 받아들이거나 답해야 함 | 프로세스에 묶인 마스터 잠금. 기록자는 하나. 과제는 마스터가 닫을 때까지 열려 있음 |
| 누가 결정하나 | 사용자의 목표. 지금까지는 벤치마크 검증기 | 사람 한 명 |

두 설계는 세 가지에서 같은 말을 하고, 그 셋이 옮겨 쓸 수 있는 부분이다.

첫째, 컨텍스트 창은 결정을 보관할 자리가 아니다. 역사와 지식을 에이전트 컨텍스트에서 조직 상태로 옮긴다는 마이크로소프트의 문장은 키트의 추가 전용 원장과 같은 이동이다. 둘 다 긴 컨텍스트를 부채로 본다. 요청마다 처리하기 비싸고, 에이전트를 원래 하던 일로 당기는 사전확률이다.

둘째, 초기화는 일정에 따른 사건이 아니라 조건이 붙은 관문이다. Agensh에서 초기화는 맡은 일이 끝났거나 넘겼다는 에이전트 자신의 판단이고, 그 뒤에 커밋과 공개가 따르며, 러너가 시간 제한을 더한다. 키트에서 초기화는 압축 또는 새 세션이고, 노트의 최신성과 유휴 검사 — 도는 하위 에이전트 없음, 읽지 않은 받은편지함 없음, 끝나지 않은 git 작업 없음 — 가 미룬다. 둘 다 질문은 "컨텍스트가 찼나?"가 아니라 "잊어도 안전한가?"다.

셋째, 소유권은 초기화를 건너 살아남고, 저자권은 그렇지 않다. Agensh의 맡기는 자리에 속하고 그 안의 워커보다 오래 산다. 제안은 소유자가 받아들이거나 답해야 한다. 키트의 과제는 마스터가 닫을 때까지 열려 있고, 마스터 잠금은 이름이 아니라 프로세스에 묶여 있어 재시작을 건너 살아남는다. 두 설계 모두에서 오래 남는 것은 누가 그 일을 했는지가 아니라 누가 답을 빚졌는지다.

어려운 질문도 같다. 두 설계에서 오래 남는 것은 전부 에이전트가 쓴다. 물러나는 워커가 올린 발견, 그리고 컨텍스트를 잃기 직전의 세션이 쓴 인계 노트다. 어느 설계에도 새 세션이 물려받은 상태가 참인지 확인하는 단계는 없다. Session Master Kit 아래 댓글 스레드가 가장 먼저 잡아낸 것이 바로 이것이다.

## 6. 댓글 스레드가 잡아낸 것

허깅페이스 논문 페이지에서 george-veras라는 댓글 작성자가 초록에서 세 가지를 집어냈다. 첫째는 맹검 시험이었다. "단독 리뷰가 합동 리뷰보다 더 많이 찾았다." 그의 해석은 이렇다. 두 리뷰어가 같은 작업을 함께 보면, 각자는 다른 쪽이 어려운 부분을 확인했으리라 조용히 가정할 수 있다. 둘째는 "결함 후보 331건"에 있던 후보(candidate)라는 단어였다. 보고된 결함은 리뷰어가 쓸 때 정해지는 것이 아니라, 누군가 받아들이거나 기각할 때 정해지고, 그 판정은 주장 옆에 기록으로 남아야 한다. 그 단계가 없으면 "후보 331건과 진짜 결함 331건은 한 달 뒤 원장에서 똑같아 보이고, 그 수는 코드가 얼마나 좋아졌는지가 아니라 리뷰어가 얼마나 많이 썼는지를 잰다." 셋째는 압축 훅이었다. 인계 노트가 낡았을 때 압축을 막는 일은 "기억이 가장 믿기 어려운 바로 그 순간에 마스터 세션을 신뢰하는 것인데, 노트는 컨텍스트를 잃기 직전의 세션이 쓰기 때문이다."

실리프코는 셋 다 받아들이고 다음 버전에서 다루겠다고 했다. 합동 리뷰에 대해서는, 실제로는 리뷰어 하나가 변경 일곱 개를 한꺼번에 본 것이고 그중 일부에만 주의를 기울였다며, 한 번에 네 개로 제한하는 실험을 하고 있다고 했다. 각 변경이 자기 항목과 심어 둔 결함을 따로 받아 어느 것도 조용히 건너뛸 수 없게 한다. 후보에 대해서는 각각을 받아들임 또는 기각으로 표시하고 그 판정이 기록에 남게 하겠다고 했다. 압축에 대해서는, 지금 훅은 인계 노트가 최근인지만 보고 맞는지는 보지 않으며, 다음에는 기억이 아니라 작업 중에 쓰이는 원장과 노트를 비교하고 싶다고 했다. 모두 15.4.0 버전에 넣을 계획이다.

Developers Codex의 독립 기사는 코드를 읽는 사람이라면 알고 싶을 세부를 더한다. 가드는 인계 파일의 수정 시각을 마스터가 한도를 넘은 시점과 비교한다. 글자 하나를 바꾸는 편집만으로 노트는 새것처럼 보인다. 노트가 없거나 전사가 없으면 압축을 허용한다. 열린 쪽으로 실패한다. 38만에서 18만 5천으로의 비교는 개발자가 워크플로와 작업 구성을 바꾼 두 기간에 걸쳐 있어, 하락 가운데 원장과 짧은 시작 로드와 더 잦은 새 세션이 각각 얼마를 차지했는지 갈라낼 수 없다. 공개 지표 내보내기에는 과제 행 1,498개가 있고 그중 1,409개가 완료로 표시된다. 닫힌 것 1,381개와 아직 프리릴리스 단계인 28개다. 프로젝트 넷 가운데 둘이 그 행의 1,491개를 차지한다. 내보내기에는 프롬프트와 코드, 날짜가 없어 원래 작업을 재현할 수 없다. 기사는 또 프리프린트가 실리프코의 소속으로 스탠다드 차타드를 적고 있으며, 일부 보도에 붙은 앤스로픽 소속에 관한 일차 증거를 찾지 못했다고 적는다. 키트는 그 자신의 MIT 라이선스 프로젝트이고 앤스로픽 제품이 아니다. 처음 보도한 AI Weekly는 그를 앤스로픽 엔지니어라고 소개했다.

세 비판을 모두 지나고 나면 같은 생각의 더 날카로운 판이 남는다. 인계는 주장이다. 최신성은 싸게 확인할 수 있고, 참인지에 대해서는 거의 말해 주지 않는다. 상태 파일이 세션을 건너 살아남는 것이 될 거라면, 그것을 확인할 기록은 작업이 벌어지는 동안 쓰여야 한다. 원장과 요약의 차이가 정확히 그것이다.

## 7. 팀이 더 싸지 않을 때

Agensh 1.5를 둘러싼 흥분은 대개 "16개 에이전트가 43% 낮은 비용으로 1개를 이겼다"는 문장에 관한 것이다. 그 문장은 시험한 다섯 과제와 두 모델, 논문 자체의 조건 — 96 에이전트-시간 고정, 오프라인 단일 저장소, 테스트 통과 검증기 — 에서 참이고 자체 보고다. 그 문장을 한정하는 부분도 같은 문단에 있어야 한다.

과제별 그래프에서 Claude 에이전트 한 대는 FFmpeg를 약 54.3%로 끝냈고 열여섯 팀은 52.0%였으며, GPT 에이전트 한 대는 ctags에서 약 78.8%로 열여섯 팀의 72.5%를 앞섰다. (마크테크포스트가 프로젝트가 공개한 그래프에서 읽은 값이고, 논문은 이 숫자를 찍지 않는다.) 팀은 출발이 느리다. 한 시간 뒤 Claude 팀은 30.9%로 1.0 버전의 46.6%에 뒤졌다. DeepSWE 최난도 20과제에서 팀은 그 11.6점이 필요했을 때만 이득이다. 에이전트 8개는 과제당 $72.39로 한 대의 $10.54보다 비쌌고, 세 시드 평균으로 1.0 버전의 33.3%에 대비 43.3%를 냈다. 비용 주장 자체가 다섯 과제에 기대고 있고, 논문은 ProgramBench 실행의 시드 수와 토큰 단가 근거를 밝히지 않으며, 숫자는 모두 마이크로소프트 자신의 것이다. GPT 6.1 Sol이 여섯 시간을 다 쓴 경우 팀은 더 높은 점수(53.1%)를 냈지만 단일 에이전트(~$590)보다 약 13% 더 비쌌다(~$670).

그래서 비용 우위는 법칙이 아니라 예산 결정이다. 마크테크포스트의 요약 문장 — 팀 크기가 예산 결정이 된다 — 이 맞다. 일이 길고 쪼갤 수 있으며, 새 에이전트가 읽어야 할 상태가 그렇지 않으면 들고 다닐 컨텍스트보다 쌀 때 팀은 이득이다.

12월 22일 제출된 논문은 그 조건이 성립하지 않는 과제에 대해 보완적인 이야기를 한다. MAS-Babel(arXiv 2612.38051)은 이론물리와 경시 수학에서 멀티에이전트 구조를 단일 모델과 비교한다. UGPhysics(72문제), Math Odyssey(85), QFT-Bench(75), TPBench(10)이고, 각 설정을 두 번 돌리고 모든 판정을 사람이 확인했다. 멀티에이전트 설계는 단일 모델을 근소하게 이겼고, 이긴 설계가 가장 쌌다. 두 Haiku 에이전트를 돌리다가 둘이 어긋날 때만 Sonnet으로 올리는 합의 캐스케이드(agreement cascade)는 UGPhysics에서 Haiku 비용의 3.3배로 94.4%, Math Odyssey에서 5.0배로 97.6%를 냈다. 단독 Sonnet은 9.6배로 93.8%, 8.2배로 98.8%였다. 병렬 앙상블은 Haiku 비용의 3.8배를 내고 QFT-Bench에서 95.3%를 냈고, 동료 리뷰는 Haiku보다 나아진 것이 없었으며, 약한 비평자는 해결자를 자기 기준선 아래로 끌어내릴 수 있었다. 설계 전반에서 이득은 대개 몇 퍼센트포인트였고, 최대 6.7이었다.

이유는 합의다. Haiku 셋이 3대 0으로 투표하면 답이 맞을 확률은 96~98%였고, 의견이 갈리면 정확도는 약 55~90%로 떨어졌다. 똑같은 모델 패널은 주로 한 모델을 여러 번 재는 것이라, 그 합의는 오류 검사가 아니라 신뢰 신호다. 다른 두 모델은 똑같은 모델 둘이 함께 저지르는 실수를 거의 함께 저지르지 않는다. 모델의 다양성, 또는 컨텍스트의 다양성이 값을 하고, 복사본은 그렇지 않다.

Agensh 결과의 정직한 경계도 그것이다. 하나의 공유 워크스페이스와 하나의 공유 컨텍스트 보드를 쓰는 열여섯 동료는 독립 표본 열여섯 개가 아니다. 읽은 것과 맡은 것이 달라 다양하고, 그것이 길고 쪼갤 수 있는 빌드에 필요한 다양성이다. 새 에이전트가 배울 수 있는 것보다 다시 읽어야 하는 것이 많은 짧고 응집된 티켓에서는 단일 에이전트 루프가 여전히 더 나은 기본값이다. 릴리스에 대한 한 실무자의 X 요약이 말했듯, 무리는 길고 분해 가능한 빌드에서 말이 되고, 촘촘한 단일 루프는 짧고 응집된 작업의 기본값으로 남는다.

## 8. 월요일에 바꿀 것들

1. **먼저 오래 남을 대상을 정한다.** 두 번째 에이전트를 만들기 전에 에이전트보다 오래 사는 것 — 저장소와 발견 보드, 또는 원장과 인계 노트 — 에 이름을 붙인다. 에이전트보다 오래 남는 것이 없다면 팀은 더 큰 청구서일 뿐이다.
2. **물러남을 타임아웃이 아니라 루프의 한 단계로 만든다.** 일을 끝냈거나 넘긴 에이전트는 커밋하고, 배운 것을 올리고, 나간다. 대체자는 요약의 요약이 아니라 상태에서 출발한다.
3. **교체의 문을 닫아 둔다.** 실행 마지막 구간에서는 워커를 대체하지 않고, 첫 몇 분 만에 물러난 워커도 대체하지 않으며, 기존 맡기를 반복하는 워커는 종료한다. 교체는 도구이지 러닝머신이 아니다.
4. **초기화를 컨텍스트 게이지가 아니라 조건으로 막는다.** "컨텍스트가 찼나"가 아니라 "진행 중인 것이 있나"가 질문이다. 도는 워커, 읽지 않은 받은편지함, 진행 중인 병합이나 리베이스, 방금 끝난 턴이다.
5. **인계를 작업 중에 쓰인 무언가와 대조한다.** 최신성은 쉽게 속일 수 있고(글자 하나 편집으로 노트가 최신처럼 보인다) 참에 대해서는 말해 주지 않는다. 원장은 이벤트를 일어나는 대로 기록한다. 노트를 원장과 비교한다.
6. **인계는 짧게 두고 이력은 원장이 들게 한다.** 60줄과 5,000자는 쓸 만한 기본값이다. 대화를 되풀이하는 노트는 걷어 내려던 읽기 부담을 다음 세션에 준다.
7. **지식은 경계를 넘게 하고 소유권은 제자리에 둔다.** 소유자가 받아들이거나 답해야 하는 공유 보드 위의 제안은 팀을 위원회로 만들지 않으면서 동료를 리뷰어로 만든다.
8. **상태에는 기록자 하나만 둔다.** 마스터 잠금을 이름이 아니라 살아 있는 프로세스에 묶고, 낡은 세션의 마스터 전용 쓰기를 거부하고, 충돌과 교체를 건너는 받은편지함을 둔다.
9. **후보는 후보로 표시한다.** 보고된 결함마다 받아들임 또는 기각을 옆에 기록하지 않으면 품질 수치는 리뷰어가 얼마나 많이 썼는지를 잰다.
10. **리뷰는 작은 묶음, 변경 하나씩 하고, 합동 리뷰가 주의를 늘린다고 가정하지 않는다.** 변경 일곱 개를 한꺼번에 보는 리뷰어는 일부에만 주의를 기울인다. 그것을 확인한 한 번의 시험에서 실제로 그랬다.
11. **에이전트-시간으로 예산을 잡고 같은 작업량에서 과제당 비용을 보고한다.** 느린 출발과 짧은 과제 세금을 살펴본다. 같은 모델 복사본을 늘리기 전에 더 싼 캐스케이드나 다른 모델을 먼저 시험한다.
12. **되돌릴 수 없는 결정에는 사람을 남기고, 그 결정을 번호 붙은 질문으로 적는다.** 채팅 속에서 사라지게 두지 않는다.

## 9. 정리

두 릴리스는 보통 경쟁하는 답으로 읽힌다. 자기조직화한 동료 팀 대 마스터 하나, 오케스트레이터 없음 대 있음. 세션보다 오래 남는 것에 관한 설계 연구로 읽으면, 둘은 두 단어로 같은 말을 한다. 인계하라.

Agensh 1.5는 새 에이전트가 고착을 벗겨 낸다는 것, 그리고 공유 상태가 그것이 대체하는 컨텍스트보다 쌀 때만 팀이 이득이라는 것을 보여 줬다. Session Master Kit는 결정이 마스터 바깥에 살면 마스터 세션을 더 싸게 살려 둘 수 있고, 초기화가 노트를 기다릴 수 있다는 것을 보여 줬다. 둘 다 컨텍스트 창이 결정의 보관자가 되는 것을 멈춘다. 둘 다 같은 빈틈도 남긴다. 새 세션이 물려받는 기록은 그 세션이 대체하는 세션이 쓴 것이고, 어느 설계에도 아직 새 세션이 그 기록을 작업과 대조하게 만드는 장치는 없다.

**오래 도는 에이전트에 필요한 것은 더 긴 기억이 아니라, 배운 것을 둘 자리와 떠날 이유다. 살아남는 것은 세션이 아니라 인계이고, 인계는 그것을 확인할 수 있는 기록만큼만 좋다.**

---

*출처: [Microsoft Research, Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence (arXiv 2612.26966), 2026년 12월 16일](https://arxiv.org/abs/2612.26966) · [Agensh 1.5 프로젝트 페이지](https://agens-harness.github.io/project/v1-5/) · [GitHub의 microsoft/Agensh (v1.5 릴리스, 2026년 12월 15일)](https://github.com/microsoft/Agensh/releases/tag/v1.5) · [Agensh on DeepSWE-Hard 러너 README](https://github.com/microsoft/Agensh/blob/main/tasks/deepswe/README.md) · [Agensh 1.0: Scaling Organizational Intelligence to 1,024 Agents (arXiv 2609.26781), 2026년 9월 22일](https://arxiv.org/abs/2609.26781) · [MarkTechPost, Microsoft Releases Agensh 1.5: 16 Coding Agents Beat 1 at Lower Cost, 2026년 12월 24일](https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/) · [AgentsMCP, Microsoft Research Agensh 1.5: why retiring agents beats one long session, 2026년 12월 24일](https://agentsmcp.ai/blog/microsoft-agensh-1-5-multi-agent-cost-pareto-shared-state) · [Sliwko, Session Master Kit: Running a Long-Lived Autonomous Loop (arXiv 2612.39690), 2026년 12월 23일](https://arxiv.org/abs/2612.39690) · [GitHub의 lsliwko/session-master-kit](https://github.com/lsliwko/session-master-kit) · [Session Master Kit INSTRUCTIONS: 컨텍스트 한도와 압축](https://github.com/lsliwko/session-master-kit/blob/main/INSTRUCTIONS.md) · [Session Master Kit 허깅페이스 논문 페이지와 댓글 스레드](https://huggingface.co/papers/2612.39690) · [AI Weekly, Sliwko publishes Session Master Kit for long-lived agent loops, 2026년 12월 24일](https://aiweekly.co/alerts/anthropics-leszek-sliwko-open-sources-session-master-kit-for-long-lived) · [Emergent, Anthropic Engineer Open-Sources Session Master Kit, 2026년 12월 24일](https://emergent.sh/news/anthropic-engineer-open-sources-session-master-kit) · [Developers Codex, Session Master Kit lets coding agents pick up where they left off, 2026년 12월 24일](https://developerscodex.com/session-master-kit/) · [Tamošiūnas, Are Multiple AI Agents Smarter than One? (arXiv 2612.38051), 2026년 12월 22일](https://arxiv.org/abs/2612.38051) · [Agents Watch, Cheap cascades, synthesis errors, and a tell that is not a cartel, 2026년 12월 24일](https://agentswatch.dev/daily/2026-12-24/) · [SuperObserver, Mistral AI ships upgraded Vibe coding-agent harness, 2026년 12월 24일](https://superobserver.ai/story/mistral-vibe-upgraded-coding-agent-harness/) · [i10X, New Mistral Vibe harness lifts Mistral 5 Nano 11 points on coding, 2026년 12월 24일](https://i10x.ai/news/mistral-vibe-harness-update-boosts-mistral-5-nano-11-points)*
