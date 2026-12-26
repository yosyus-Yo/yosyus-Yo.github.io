---
layout: post
title: "The Claim Tree: How a Multi-Agent Research System Closed a 40-Year-Old Geometry Problem by Handing Its Record to a Program Without a Model"
subtitle: "On December 24, three researchers at USTC posted Ramulus (arXiv 2612.41435), which proved the exact worst-case stretch factor of planar Delaunay triangulations — 1.5934986…, after seven papers narrowed it between 1.5932 and 1.5949 since 1987 — in two independent proofs whose numerical steps are verified by interval arithmetic. The design is the point: the agents never write the research tree, a language-model-free engine is its only writer and enforces 510 rules, every task goes to a fresh agent, and the same GPT-6.3 Astra that stalled at an upper bound of 1.8 alone reached the exact value across 44 nodes and 137 tasks."
date: 2026-12-26 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [agent-harness, multi-agent, research-agents, context-engineering, ai-engineering]
---

On 24 December 2026, three researchers at the University of Science and Technology of China — Guanlin Mo, Kangke Cheng and Hu Ding — posted a 28-page preprint on arXiv titled "Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure." It reports that the worst-case stretch factor of planar Delaunay triangulations is exactly `1.5934986…`, a constant the paper calls U★, and that the value was established in two independent proofs by a system called Ramulus. The best bounds before the paper were 1.5932 from below and 1.5949 from above. Since 1987, four upper-bound proofs and three lower-bound constructions had narrowed that interval, and seven papers had contributed to the narrowing.

The number is the headline. The method is what this blog is about.

The paper also reports a control experiment that is hard to read as anything but a statement about architecture. The same model — GPT-6.3 Astra, at the same reasoning effort — was given the same two problem statements and the same accepted sources, alone. In the ChatGPT web interface it reported the lower bound and an upper bound of 7/4. As a single agent in the Codex client, which like the campaign's agents could not search the web, it reported the lower bound and an upper bound of 1.8. Both answers said the exact value remained open. Inside the Ramulus campaigns the upper bound came down to U★ and the lower bound came up to meet it. None of the four solo answers proved the upper bound. All four got the lower bound.

Read together with the two papers this blog covered yesterday — Microsoft Research's Agensh 1.5, which retires coding agents after they commit and publish their findings, and Session Master Kit, which holds compaction until a handover note is fresh — the Ramulus paper is the third design in a week to treat what outlives a session as the real system. It is also the one that answers the question that comment thread left open. Yesterday's article ended on that gap: the record a new session inherits is written by the session it replaces, and nothing in either design checks that it is true. In Ramulus the agents do not write the record. A plain program does, from reports it has tested, and the steps a computer can check are checked by a program that is run again during review.

What follows is what the system is, what its two proofs cost in nodes and tokens, what the same model did without it, what the paper's checks do and do not cover, and what a team building agents for long work can take from it.

## 1. A forty-year interval

A Delaunay triangulation joins a finite set of points in the plane into triangles whose circumcircles contain no other point of the set. It is one of the most used structures in computational geometry, and many constructions of geometric networks are built on it and inherit its guarantees. Its stretch factor is a single number: over all pairs of points, the largest ratio between the length of the shortest path along the triangulation's edges and the straight-line distance between the two points. The worst-case stretch factor, C_D, is the supremum of that ratio over all Delaunay triangulations of all finite point sets in the plane.

For almost four decades the number was squeezed from both sides without being pinned down. In 1987 Dobkin, Friedman and Supowit showed it is at most 5.08. Keil and Gutwin brought the upper bound to 2.42 in 1989, the same year Chew's construction gave a lower bound of π/2 ≈ 1.5708 — a value, the Ramulus paper notes, that was widely believed to be the answer for twenty years. Xia proved an upper bound of 1.998 in 2011 by passing from triangulations to chains of disks, the sequence of overlapping circumdisks that the segment between two points crosses. Xia and Zhang raised the lower bound to 1.5932 the same year, and Bose and colleagues had reached 1.5846 (1.5810 in convex position). In September 2026, Mo, Cheng and Ding — the same three authors — lowered the upper bound to 1.5949, leaving `1.5932 ≤ C_D ≤ 1.5949`.

Their September paper, "The Stretch Factor of Planar Delaunay Triangulations Is Nearly Determined" (arXiv 2609.07979), left an open question that is the hinge of this story. The upper bounds since Xia had all been proved through chains of disks, a larger class of objects than triangulations. The paper said that because of the passage from triangulations to chains, "the framework can only overestimate the stretch factor," and named the open question: "The main open question is the disk-chain gap: whether the passage from triangulations to the larger class of disk chains loses anything." If the passage loses something, the best bound for chains is larger than the stretch factor of Delaunay triangulations, and no proof through chains can reach the exact value.

Theorem 1 of the new paper closes that. Every Delaunay triangulation of every finite planar point set has stretch factor at most U★, where U★ is the first coordinate of the unique solution of a system of five equations in five unknowns, and `1.59349860184618 < U★ < 1.59349860184619`. For every ε > 0 there is an explicit finite point set whose Delaunay triangulation has stretch factor greater than U★ − ε, and such sets exist in general position, with no three points on a line and no four on a circle. No finite point set attains the value. The equations combine elementary functions, the solution D of `cos D = D`, and the solution of one ordinary differential equation; the existence and uniqueness of the solution in a small box are established by validated integration of the differential equation and a Krawczyk test.

The value is also corroborated from a different direction. On 21 December, Yutong Ai posted a Lean 4 formalization of the same exact value on Zenodo (version 4.1). Its abstract reports that the exported proof passed local Lean kernel replay and lists 584 local comparisons. That provenance is murkier than it looks, and we will come back to it. First, the system.

## 2. A tree of claims, not a longer context

The paper's opening sentence states the mismatch it was built for: "Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed." A single LLM agent covers only a short part of such a line. Its judgment degrades over a long session, and its work ends with the session.

The paper assembles the evidence for that, and it is worth reading as a list of failure modes for agent memory. The authors of Kosmos, a system that runs for up to 12 hours, write that all such agents are limited in the number of actions they can take before they lose coherence. An evaluation on research tasks derived from 30 papers found that agents' critical judgment and their detection of anomalies degrade during long interactions. In more than 25,000 runs of scientific agents, evidence was ignored in 68% of the traces, and beliefs were revised after a refutation in only 26%. And in an instrumented multi-agent proof search, 24 of the 93 lemmas in the shared library (26%) had been extracted from arguments that the system's own reviewers had rejected. Passing results from one agent to the next is not enough, the paper says, because the results that are passed on must be correct.

Ramulus answers with two parts. For continuity, it stores a line of research in a research tree. For a beginning, it poses research questions itself and assesses each one after a first attempt to answer it.

The research tree is a directory of files. The root holds the problem, which has three parts: the question, the condition under which the question counts as closed (the closure condition), and the list of sources the campaign accepts as proved (the accepted sources). Every other node holds one claim: the proof or refutation an agent wrote for it, and the report of its check. Two labels record the state of a claim: whether it was proved, refuted or left unresolved, and whether that outcome passed its check. A claim is established when it was proved and its proof passed the check.

The edges of the tree record which claim builds on which. A new node attaches below the node whose claim it builds on, so any path through the tree is a chain of claims in which each builds on the one before it. The paper calls such a path a route. A claim may also use established claims of other routes, and its node records each such use. One rule matters more than the rest of the data model: an established claim is never edited. If later work finds an error in it, the correction becomes a new node. The history of a mistake is part of the record, not something that gets overwritten.

Agents explore the question on this tree, and one such exploration is a campaign. Every task of a campaign goes to a new agent, which reads the part of the tree its task needs, submits a report and ends. The agents never write to the tree. They submit their reports to an ordinary program, which contains no language model and is the only writer. The paper calls this program the engine.

Because the tree and the rules live outside the agents, the research does not depend on how long one agent can work, and a new campaign can start from claims an earlier campaign established. Both proofs of the exact value were obtained this way: the campaign that completed the first proof started from three claims of an earlier campaign, and the campaign of the second proof started from one claim of the first.

## 3. The engine, and the 211 rules that are only sentences

A node goes through a cycle. First a selector reads the tree and proposes the next claim, together with the criteria by which the claim would count as proved or as refuted. Second, a prover writes the task down in exact terms and submits a proof, a refutation, or a report of what blocked it. Third, a checker tries to refute the proof and recommends whether to accept it. A proof the checker does not accept goes to a new agent for repair: the new agent writes a revision next to the old proof, states which objection each change answers, and is checked by an agent that has seen no earlier revision of that node. After two failed repairs, or if an objection cannot be met without changing the claim, a fresh agent writes down the strongest statement that the existing work does establish — a weaker statement with a stated use, an obstruction or a counterexample — and it is checked the same way.

Once a node has passed its check, a new selector takes exactly one decision on its route: extend the route by one node, return to an earlier node and open a different route there, or end the route. A node stays open until that decision is recorded, and several routes run through the cycle at once within limits the user sets (the repository's defaults are six active child agents and ten open frontier nodes). One further agent, the root agent, schedules the work: it tells the engine to process finished tasks, replaces agents that fail, and may ask for a further route when the open routes are few or too similar. It writes no claims and takes no decisions on routes.

Four rules keep a long campaign pointed at its question. They are the most transferable part of the paper.

1. **A claim arrives with its use.** A selector may propose a claim only with a report that names the steps still remaining between that claim and the closure condition, and supports it with evidence that can be checked, such as a preliminary derivation or a computation.
2. **Every route is reviewed at every third node.** The selector at that node reads the whole route, names the main obstacle the route faced three nodes earlier, and states what the established claims now say about it. It then compares continuing, returning to an earlier node, and starting an independent route at the root. If the review finds the route stalled, the selector may extend it by one node only under a condition it writes down; the engine passes that condition unchanged to the next selector, and the route continues only if the new node meets it.
3. **A route ends for one of three reasons only.** Its claim was refuted; another node already establishes what the route could still contribute; or no supported continuation remains — and on the third ground the selector must list the continuations it considered and name the step that is missing. Difficulty and repeated failure are not accepted as grounds.
4. **The closure condition is protected.** It is part of the problem and no agent can change it. A campaign runs until an established claim meets it or the user stops it; when no node is open, the engine requests a new route from the root.

The engine is a transactional program. Every change to the tree is one transition: the engine tests the preconditions, writes the change, and validates the whole tree; if validation fails, the change is undone. An accepted proof or report becomes read-only, and every transition is appended to a journal in which each entry is linked to the previous line's SHA-256 hash. A content ledger hashes fixed inputs, frozen evidence and control files; out-of-band edits are restored on the next transition. Every task gets a fresh agent identity that is never reused, running in an isolated process, and the runner kills any child that tries to spawn another agent.

The rule book is instructive about what an agent harness can actually enforce. The protocol of a campaign is kept as a ledger of 510 rules. Of them, 264 are enforced by the engine's code and 35 by permissions — the tools each kind of agent may call and the files it may write — for the 299 the paper describes as enforced "in its code or through the permissions of the agents." The other 211 are instructions in the prompts of the agents. A report that would be rejected comes back to its agent with the field, file or line of each violation, and the agent may correct it and resubmit.

Two more rules show the same philosophy. Sources: an agent may use an accepted source as it is stated, and may cite a result from outside only from a peer-reviewed paper or a standard textbook; the checker verifies both that the source qualifies and that the cited statement matches it. The repository's `fetch_source` tool downloads a cited file, records its URL and SHA-256 digest, and freezes the copy. Computation: a computation counts as part of a proof only if it states its proposition and its domain, covers the whole domain, uses exact or outward-rounded arithmetic, and stores its code and data. Sampling and ordinary floating-point experiments count as exploration only.

The second part of Ramulus is the question loop. From one paragraph describing a topic, three agents survey the literature independently (from practice, from theory, and from outside the field) and a fourth compiles a map of directions and records where the surveys disagree. Parallel loops then pass a candidate through the same boxes: one agent lists candidate questions and another ranks them; a third writes one out in full as a goal, a first step that can be attempted now, and a conjecture about the answer; a fourth searches the literature for an existing answer; a first attempt follows, made by one agent and, for a theoretical question, also by a short campaign; up to two further agents check any claimed answer, the second without seeing the first's report; and four judges score the question together with the record of its attempt. One judge scores importance, impact and fit (weights 0.4, 0.4 and 0.2, combined as a weighted geometric mean so a high value in one cannot cover a low value in another); a second scores novelty and precision; a third feasibility; a fourth is a referee that can declare a fatal flaw, and must name a source, a number, a false statement or a step of a proof. Novelty, feasibility and precision each have a threshold and do not enter the score. And one sentence in the rubric is the design in miniature: no criterion lowers the value of a question because the question is hard or would take long to answer.

From one paragraph on using Delaunay structures to analyze the representations of large models, Ramulus posed ten questions, with scores between 4.9 and 7.8 out of 10. Four were answered in their first attempt, three met every threshold and were recommended, and the lowest-scored one had a fatal flaw declared by the referee. Then each of the eight theoretical questions got its first step attempted twice — once by a single agent and once by a short Ramulus campaign of 17 or 18 tasks, same model, same reasoning effort. On five questions neither attempt claimed an answer. On the other three, both attempts claimed an answer, and the outcome was lopsided: the short campaigns' answers passed both independent checks on all three questions, and the single agents' answers passed on none. One single-agent answer was rejected for leaving out a comparison the question required; the other two had a part that relied on proofs and programs that were missing from the answer, which the check could not verify. A campaign stores the proof of every claim in the tree together with its programs, and the checks ran those programs again.

## 4. The two proofs in numbers

The exact value was reached twice, by two different routes and — in the paper's own words — in two different ways.

### 4.1 Proof through chains of disks

The first proof built on the authors' September paper and the chain-of-disks framework that has been followed since 2011. It took two campaigns. The earlier campaign, run with GPT-6 Astra, found a chain of 37 disks with a ratio above 1.59344, then a family of chains with k changes of side in each half whose ratio grows with k (the k = 5 chain has 285 disks and a ratio above 1.593478), then a better parameter choice with the same 285 disks and a ratio above 1.593497. Finally it let the number of disks between two changes tend to infinity and wrote down the conditions under which no variation of the chain increases its ratio: five equations in five unknowns. Their solution gave U★ and chains whose ratios approach it from below. That fixed a candidate value — but only for chains. There was no triangulation and no upper bound. The lower-bound part of that tree had ten nodes, and three of its claims passed to the next campaign: existence and uniqueness of the solution, the chains Q_n with `|P_n / L_n − U★| < 12 · 20^(−n)`, and `P_n < U★ · L_n` for every n.

The later campaign got 26 nodes, 9 routes and 73 agent tasks: 27 of selectors, 25 of provers and 21 of checkers, with 21 checks and 5 route reviews. The lower bound was settled at node 1: for each chain Q_n it places points on the arcs, fills the outside with a hexagonal grid, chooses the diagonals among cocircular points so that no distance from the start gets shorter, and shows that the stretch factors of these triangulations converge to U★. The selector then judged that refining the construction could not exceed U★, returned to the root and opened a route on the upper bound.

Six of the nine routes worked on the upper bound, studying five different questions (the shape of chains with the largest ratio, local maxima, a potential function near the Q_n, how many disks a violation would need, and prices at gate crossings), and none alone reached U★. The upper bound came from a route opened for a different reason. Five routes were open and none was looking for a lower bound above U★, so the root agent requested another route, and a selector proposed node 15: whether chains outside the family Q_n give stretch factors above U★. Node 15 studied chains obtained by inserting disks into the Q_n, proved that Delaunay triangulations approach the ratio of every such chain, and expressed the gain of an insertion as a price at each point where the segment between the ends crosses a gate. The sign of the gains remained open. Node 21 turned the price into the upper bound in three steps: if a chain with at most m disks violated the bound, then a chain of a special form would attain the largest ratio among such chains; local comparisons in a few real variables show that on such a chain the prices pay for the whole path, so the ratio stays below U★; and the earlier paper's reduction carries the bound from chains to all Delaunay triangulations. No insertion has a positive gain, so the upper bound equals the lower bound. The disk-chain gap is answered: the passage from triangulations to chains loses nothing. The campaign made three returns, and the engine closed it when node 21 was established.

Two observations from this campaign are worth keeping. First, no route contained the proof: the closing claim used claims from three other routes, directly or through the node before it, each proved by a different agent that ended when its task ended. Second, the proof of the upper bound came out of an attempt to exceed the bound.

### 4.2 The direct proof

The second proof was posed as a fresh problem: prove both bounds directly on finite Delaunay triangulations, without chains of disks, and show that no finite point set attains the value. Its accepted sources were the claim that defines U★ and the two published lower-bound papers. The problem also suggested a direction for the upper bound: follow the segment between two points from triangle to triangle, assign each point of an edge a "reading" computed from the endpoint labels, the point's position on the edge and an angle, and prove one inequality per triangle crossed. The Delaunay property enters only through the fact that the two angles opposite a shared edge satisfy `α + α′ ≤ π`.

The campaign ran 137 agent tasks in a tree of 44 nodes, 10 routes and 42 checks, with 10 route reviews. On its first route, node 1 proved the bound 1.782 with one explicit reading, and nodes 4 and 8 proved 1.625 and 1.5975 with other readings, each verified in exact arithmetic. The next four claims stopped looking for a better reading and determined what readings can prove at all: a bound V can be proved in this way exactly when a function of an angle and a position satisfies two conditions, a differential inequality and a comparison between matched angles. The last claim of that route, at node 37, gave such a function for V = U★, built from the solution of the differential equation that defines U★, using claims from another route. For the lower bound, node 2 built point sets from straight segments and moved the points slightly into general position; nodes 39 and 42 proved that every Delaunay triangulation of n points has stretch factor at most U★ − δ_n for an explicit δ_n > 0, which is why no finite point set attains the value. Four nodes were still open when the engine closed the campaign at node 37.

| Metric | Proof through chains (later campaign) | Direct proof |
| --- | --- | --- |
| Accepted sources | 4 | 3 |
| Nodes of the research tree | 26 | 44 |
| Routes opened | 9 | 10 |
| Agent tasks | 73 (27 selectors, 25 provers, 21 checkers) | 137 |
| Checks | 21 | 42 |
| Route reviews | 5 | 10 |
| Input tokens | 486.9M (470.4M cached) | 889.5M (861.5M cached) |
| Output tokens | 2.04M | 3.83M |

### 4.3 What the checkers ran

Both proofs contain steps that a computer verifies, and both kinds of check are in the repository as runnable programs. In the proof through chains, the programs of nodes 1 and 21 use the Arb library's ball arithmetic at 192-bit precision; one program verifies the local comparisons of the upper bound and its largest test covers 3,543 boxes, and another of 3,072 steps and 89 checks verifies the numerical inequalities on the lower-bound chains. In the direct proof, the tests of nodes 1, 4 and 8 are polynomial inequalities verified in exact rational arithmetic, and the program of node 37 verifies the two conditions on its function with Arb at 224 bits, its largest test covering 32,672 cells. Each program stores its results; the checkers ran the programs again and reproduced the stored results. The repository lists the two proof documents at 101 and 115 pages, and the paper says the pair exceeds 300 pages and is not included in the preprint. Its own sentence about responsibility is plain: "We have checked both proofs, and we take responsibility for their correctness."

All of this ran on GPT-6.3 Astra at maximum reasoning effort through the Codex command-line client, with no web search. In the two campaigns that proved the value, selectors, provers and checkers had no network access at all.

### 4.4 The same model without the tree

The control was run on the same two problem statements with the same accepted sources. In the ChatGPT web interface, GPT-6.3 Astra Pro reported the lower bound U★ and an upper bound just below 1.5949 on the chains problem, and 7/4 on the direct problem; both answers stated that the exact value was not established. As a single Codex agent, GPT-6.3 Astra reported U★ and just below 1.5949 on the chains problem, and U★ and 1.8 on the direct problem; both answers stated the exact value remained open. The single agent ended its session by itself, after 223 commands on the chains problem and 174 on the direct problem.

| Problem | Setting | Lower bound | Upper bound |
| --- | --- | --- | --- |
| Proof through chains | ChatGPT web interface | U★ | < 1.5949 |
| | Single Codex agent | U★ | < 1.5949 |
| | Ramulus campaign | U★ | U★ |
| Direct proof | ChatGPT web interface | U★ | 7/4 |
| | Single Codex agent | U★ | 1.8 |
| | Ramulus campaign | U★ | U★ |

Both settings show the same shape as the campaigns: the lower bound fell in a single claim at node 1 (chains) or node 2 (direct), while the upper bound needed a route of several claims plus claims from other routes. On the direct proof, the solo answers ended where the campaign's early route had already been: the first claim of the closing route proved 1.782, and seven further claims lowered it to U★.

One qualification belongs here rather than in a footnote. This is not an equal-budget comparison. The campaigns spent hundreds of millions of input tokens across two proofs and an earlier campaign; the single agent stopped itself after a few hundred commands. What the comparison shows is not that a fleet out-reasons one agent on the same bill. It is that a system with a persistent tree, a checking loop and fresh agents reached what a single session did not — and that the difference was in the system around the model, since the model was the same.

## 5. The study that grew from a posed question

The paper's third result is the one that shows the whole loop, from a posed question to a complete study. It concerns dense retrieval. A dense retrieval index stores one vector per document and returns the documents whose vectors score highest against a query vector. The question is which sets of documents a given index can return at all, whatever the query vector: for unit vectors, the query vectors that return a given set of k documents as their top k form one cell of the order-k Voronoi diagram of the document vectors, the dual of the order-k Delaunay structure. Compressing the index can empty that cell.

The question started from a topic paragraph about how the Delaunay structure of a set of representations changes when the representations are compressed. It compared two ways to spend 64 bytes per document: 32 coordinates in half precision, or 128 coordinates of four bits each. On 512 queries of the QUEST benchmark, the first attempt found the narrower index loses the cell on 406 of them. The campaign then generalized the question into a decision procedure, CapCert: given a query's answer set, a depth L and a target t, it either returns a query vector that places at least t answers among the top L documents, or a certificate that none exists — in the basic case, a point that lies both in the convex hull of the answers and in the convex hull of other documents, so that every query vector gives it one score and no vector can rank all answers above all those documents. A certificate needs at most d + 2 documents in dimension d and is verified in exact rational arithmetic.

The findings, across 1,670 QUEST queries with 2 to 20 answers, 325,427 documents per index, and three encoders with 1,024 coordinates (Qwen3-Embedding-0.6B, Jina-v3 and BGE-M3):

- On the full index of each encoder, every one of the 1,670 queries has some query vector that retrieves its whole answer set, while the original query encoders achieve this for 11, 3 and 4 queries. The index permits the result; the query encoder does not find it.
- At 64 bytes per document, the index itself becomes the limit, and how the bits are spent decides how badly. With 32 half-precision coordinates, the whole answer set is retrievable for only 23–26% of the 1,670 queries. With 128 four-bit coordinates the figure exceeds 97%, and with 256 two-bit or 512 one-bit coordinates it is 100% for all three encoders.
- One query asks for debut novels published in 1976 and has 11 answers. On the 32-coordinate index of the first encoder, CapCert found a query vector that places six of them in the top 11 and proved with 1,650 certificates that no query vector places seven. On the 512 one-bit index, one vector places all 11 in the top 11. The original query finds none of the 11 in its top 100 on either index.
- A longer candidate list does not repair the narrow index: for 548 of the 1,670 queries, no query vector brings all answers into the top 100 of the 32-coordinate index, whereas the 512-coordinate index of the same size admits all of them within the top k.
- Where the loss begins depends on the task. Reducing from 256 to 64 full-precision coordinates leaves all 1,000 queries of the LIMIT benchmark retrievable and makes 41.5–45.6% of QUEST queries unretrievable. Answer sets whose vectors point in many directions fail first: in a controlled experiment with 12 answers per set, sets drawn from three topics needed 1.77 times as many coordinates as sets drawn from one topic (95% interval 1.56 to 1.95).
- The certificates can rule out a training target before any training. On the 32-coordinate index, certificates for full retrieval and for retrieval with one miss show that no choice of query vectors exceeds a macro-averaged recall of 87.2% at depth k, so a 90% target is out of reach for any change to the query encoder alone.

The paper describes this as a study in the middle of a line of research: Ramulus posed the question and gave the first evidence that it was worth pursuing, and a campaign developed it into a method with experiments on public benchmarks.

## 6. What the evidence does and does not show

The result is a preprint. Neither the Ramulus paper nor Ai's Lean formalization has been peer reviewed, and the value should be read as what the authors report. Within that boundary the paper is unusually careful about what was checked and by what.

**What Ramulus itself checks is the numerical steps.** The interval-arithmetic programs certify local comparisons and numerical inequalities; the prose of the proofs is read by the authors. The whole-theorem machine check is a separate effort: Yutong Ai's Lean 4 development. Its abstract says the exported proof of the main theorem passed local Lean kernel replay (Lean 4.38.0-rc1, exit code 0) and that the only axiom declarations in the export are propext, Classical.choice and Quot.sound. That is a strong check of the theorem as stated, but its provenance is not clean: Ai's abstract says OpenAI Codex and Google Gemini "contributed substantially to mathematical derivations, formal proofs, software, figures and writing," and that Codex developed the additional argument added in version 4.1; the relationship between that work and Ramulus's two proofs is not explained in either text. The Ramulus paper says its agents could not search the web and that neither proof draws on Ai's proof. A problem-tracker page (Left to Solve) calls the Zenodo deposit unreviewed and not independently checked.

**The cost is incomplete.** The paper reports tokens (486.9M and 889.5M input, 470.4M and 861.5M of it cached, plus 2.04M and 3.83M output for the two closing campaigns) but no dollar cost, no wall-clock time, and no count of campaigns that failed. The figures in the project's repository — about $240 for a two-loop outer run and about $920 for the default nine-loop run — are estimates for the question-posing loop, not for the proof campaigns. An independent write-up at Richland Technology made the same point. A system that closed one problem and does not report what each attempt cost is a research result, not yet an economics.

**One problem is not a rate.** The authors' own limitation sentence is: "Ramulus has closed one long-open problem, and one problem does not show how often such campaigns succeed. The three results also lie on different questions." Their stated next test is a single line that Ramulus carries from a question of its own to closure.

**211 of the 510 rules are words.** The engine enforces 299 rules in code and permissions; the other 211 are prompt instructions. The distinction between a rule that a program refuses and a rule a model is asked to obey is the same one that the budget and permission papers covered here have drawn. Ramulus's design is honest about the split, and the engine's permission layer is real — role-gated tools, fresh identities, no nested spawning, read-only accepted claims — but the harness does not become a referee for the parts of the protocol written as prompts.

**Where no program exists, the check is another model.** The prover's refutation, the checker's objection and the judge's score are all agent outputs. The paper is aware of what happens when such checks fail: the 25,000-run study it cites found that the base model, not the scaffold, was the primary determinant of both performance and behavior (41.4% of explained variance against 1.5% for the scaffold), that evidence was ignored in 68% of traces and beliefs revised after refutation in 26%, and concluded that "scaffold engineering alone cannot repair" these failures. Ramulus does not try to make the model epistemically better. It moves memory out of the model and puts a program between the agent and the record, so that a rejected proof cannot quietly become a lemma. That closes the Viva la Vida failure — a verifier ensemble with fail-closed unanimity that made acceptance arithmetically impossible in 10 of 12 verification events, and an extractor that mined rejected reviews so 24 of 93 lemmas came from arguments their own reviewers had rejected. It does not close the judgment problem on questions where no program can say yes or no; there the check is still an agent reading a proof.

**What stands on its own is the result.** Two proofs by different methods, two hundred-plus pages in the repository, runnable checks, and an independent Lean proof of the same constant. Even if one discounts the architecture, the value `1.5934986…` is now supported from three directions, and the disk-chain gap of the September paper is answered.

## 7. What to copy on Monday

1. **Write the question and its closure condition down before launch, and make them read-only.** An open-ended goal drifts; a closure condition that no agent can edit gives every agent the same definition of done.
2. **Make one plain program the only writer of state.** Agents submit reports; code validates and commits. A rejected report returns with its field, file and line.
3. **Never edit an established claim.** If a later task finds an error, the correction is a new node. Provenance is the graph, and a mistake's history is part of it.
4. **Give every task a fresh agent with a narrow role and a fixed tool set.** Selector, prover, checker and route decider are different agents; none of them writes what the next one will read.
5. **Make the proof and its computation travel together.** A computation counts only if it states its proposition and domain, covers the whole domain, uses exact or outward-rounded arithmetic, and ships its code and data. The checker runs the program again.
6. **Cap repair, then salvage.** Two failed revisions mean the claim was wrong. The next agent writes the strongest statement that is actually established — not a softer version of the original claim.
7. **Review the whole route every third node.** Name the obstacle from three nodes back and say what the new claims say about it. Pre-declare what would let a stalled route continue by one node.
8. **Limit the grounds for abandoning a route.** Refuted, already established elsewhere, or no supported continuation left — with the missing step named. Difficulty and repeated failure do not count.
9. **Keep the closure condition and the accepted sources fixed.** A campaign that can redefine done is a campaign that can finish anything.
10. **Freeze every citation and check it.** Accepted sources are used as stated; anything else must come from a peer-reviewed paper or standard textbook, with the file hash recorded.
11. **Make the journal tamper-evident and the state versioned.** Hash-chained transitions, a content ledger, transactions that roll back on failed validation; no agent identity reused.
12. **Report what your campaigns cost — and what you did not report.** Tokens per campaign are a start; hours, dollars and failed attempts are the rest. And when the answer cannot be checked by a program, say so, rather than letting a model's approval stand in for a proof.

## 8. The takeaway

The last three days of agent architecture papers have all been about the same object seen from three sides. Agensh 1.5 retires the worker so a fresh agent starts from the team's state; Session Master Kit holds compaction until a handover note is fresh; Ramulus makes a claim tree the only thing that survives, and gives its pen to a program that contains no model.

The result is striking because the problem is real and the number is exact: 1.5934986…, after seven papers and nearly four decades, proved two ways, with a third checker in Lean. But the paper's own evidence for its architecture is quieter than the theorem. The same GPT-6.3 Astra that in a single session stopped at an upper bound of 1.8 crossed 137 tasks, 42 checks and ten route reviews and came out with U★, because it never had to remember the line — it only had to read the part of the tree its task needed, prove one claim, and end.

**A line of research does not need an agent with a longer memory. It needs a record that no agent can rewrite, a program that is the only one allowed to write it, and a reason for each new agent to go back to the tree. Agents forget; a claim that is never edited does not.**

---

*Sources: [Mo, Cheng and Ding, Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure (arXiv 2612.41435), Dec 24, 2026](https://arxiv.org/abs/2612.41435) · [Ramulus full text (arXiv HTML)](https://arxiv.org/html/2612.41435) · [MoGuanlin/Ramulus on GitHub (Apache-2.0)](https://github.com/MoGuanlin/Ramulus) · [Ramulus engine README (ramulus-v6)](https://github.com/MoGuanlin/Ramulus/blob/main/engine/ramulus-v6/README.md) · [delaunay-stretch-factor: proofs, problem statements and verification programs](https://github.com/MoGuanlin/Ramulus/tree/main/delaunay-stretch-factor) · [Statement of the direct-proof problem](https://github.com/MoGuanlin/Ramulus/blob/main/delaunay-stretch-factor/problems/problem_direct.md) · [Mo, Cheng and Ding, The Stretch Factor of Planar Delaunay Triangulations Is Nearly Determined (arXiv 2609.07979)](https://arxiv.org/abs/2609.07979) · [Ai, The exact stretch factor of planar Delaunay triangulations (Zenodo v4.1, Dec 21, 2026)](https://doi.org/10.5281/zenodo.25481249) · [PostPrint record of Ai's Lean 4 proof](https://postprint.net/sources/01a29848-1d93-77dd-816e-32185adb9610) · [Left to Solve: Sharp stretch factor of planar Euclidean Delaunay triangulations](https://lefttosolve.com/p/sharp-planar-delaunay-stretch-factor) · [Aivio News, Agents settle a 40-year-old geometry question, Dec 25, 2026](https://aivio.news/news/ramulus-multi-agent-system-closes-delaunay-stretch-factor/) · [Richland Technology, Ramulus holds a research line in a tree an ordinary program owns, Dec 25, 2026](https://richland.au/blog/ramulus-holds-a-research-line-in-a-tree-an-ordinary-program-owns-and-closes-a-40-year-old-delaunay-bound-at-15934986) · [Soon, Ramulus system proves exact stretch factor for Delaunay triangulations, Dec 25, 2026](https://soon.tech/stories/1379015-ramulus-system-solves-a-40-year-old-geometry-problem) · [Xu, Zheng and Han, Viva La Vida: Verification and Accumulation Failures in Multi-Agent Proof Search (arXiv 2610.04829)](https://arxiv.org/abs/2610.04829) · [Ríos-García et al., AI scientists produce results without reasoning scientifically (arXiv 2604.18805)](https://arxiv.org/abs/2604.18805) · [Pith machine review of the September 2026 Delaunay paper (2609.07979)](https://pith.science/paper/2609.07979) · [Thoai Dispatch, Ramulus Closes a 40-Year Geometry Problem With Claim Trees, Not a Deployable Agent, Dec 25, 2026](https://vokythoai.dev/blog/)*

<!-- lang:ko -->

2026년 12월 24일, 중국과학기술대학교(USTC)의 연구자 세 명 — 모관린(Guanlin Mo), 청캉커(Kangke Cheng), 딩후(Hu Ding) — 이 arXiv에 28쪽짜리 프리프린트를 올렸다. 제목은 "Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure"다. 이 논문은 평면 들로네 삼각분할의 최악 신축률(worst-case stretch factor)이 정확히 `1.5934986…`, 논문이 U★라 부르는 상수이며, 그 값이 Ramulus라는 시스템에 의해 두 가지 독립적인 증명으로 확립되었다고 보고한다. 논문 이전의 최선 경계는 아래에서 1.5932, 위에서 1.5949였다. 1987년 이후 상계 증명 네 건과 하계 구성 세 건이 그 간격을 좁혀 왔고, 일곱 편의 논문이 그 좁히기에 기여했다.

숫자가 헤드라인이다. 방법이 이 블로그가 다루는 것이다.

논문은 또한 아키텍처에 관한 말로밖에 읽히지 않는 대조 실험을 보고한다. 같은 모델 — 같은 추론 노력도의 GPT-6.3 Astra — 에게 같은 두 문제 진술과 같은 인정 출처를 혼자 주었다. ChatGPT 웹 인터페이스에서는 하계와 7/4라는 상계를 보고했다. 캠페인의 에이전트들처럼 웹 검색을 할 수 없었던 Codex 클라이언트의 단일 에이전트로는 하계와 1.8이라는 상계를 보고했다. 두 답 모두 정확한 값은 아직 열려 있다고 적었다. Ramulus 캠페인 안에서는 상계가 U★까지 내려왔고 하계가 올라와 그것을 만났다. 네 번의 단독 답 가운데 상계를 증명한 것은 하나도 없었다. 네 번 모두 하계는 얻었다.

어제 이 블로그가 다룬 두 논문 — 커밋하고 발견을 공개한 뒤 코딩 에이전트를 물러나게 하는 마이크로소프트 리서치의 Agensh 1.5, 그리고 인계 노트가 새로워질 때까지 압축을 붙잡아 두는 Session Master Kit — 과 나란히 읽으면, Ramulus 논문은 세션보다 오래 남는 것을 진짜 시스템으로 다루는 한 주 사이의 세 번째 설계다. 그것은 또한 그 댓글 스레드가 남긴 질문에 답하는 설계이기도 하다. 어제 글은 그 빈틈에서 끝났다. 새 세션이 물려받는 기록은 그 세션이 대체하는 세션이 쓰고, 어느 설계에도 그것이 참인지 확인하는 단계는 없다는 것이었다. Ramulus에서는 에이전트가 기록을 쓰지 않는다. 평범한 프로그램이, 자기가 시험해 본 보고로부터 쓴다. 그리고 컴퓨터가 확인할 수 있는 단계는 검토 과정에서 다시 실행되는 프로그램이 확인한다.

이어지는 글에서는 이 시스템이 무엇인지, 두 증명이 노드와 토큰으로 무엇을 썼는지, 같은 모델이 그것 없이 무엇을 했는지, 논문의 확인이 무엇을 덮고 무엇을 덮지 않는지, 그리고 긴 작업을 위한 에이전트를 만드는 팀이 여기서 무엇을 가져갈 수 있는지 살핀다.

## 1. 40년의 간격

들로네 삼각분할은 평면 위의 유한한 점 집합을, 외접원 안에 다른 점이 하나도 없는 삼각형들로 이어 붙인 것이다. 계산기하학에서 가장 많이 쓰이는 구조 가운데 하나이고, 많은 기하 네트워크 구성이 그 위에 세워져 그 보장을 물려받는다. 신축률(stretch factor)은 숫자 하나다. 모든 점의 쌍에 대해, 삼각분할의 변을 따라가는 최단 경로의 길이와 두 점 사이의 직선거리 사이의 비 가운데 가장 큰 값이다. 최악 신축률 C_D는 평면 위 모든 유한 점 집합의 모든 들로네 삼각분할에 걸친 그 비의 상한(supremum)이다.

거의 40년 동안 이 숫자는 양쪽에서 좁혀지기만 하고 고정되지 못했다. 1987년 도브킨(Dobkin), 프리드먼(Friedman), 수포위트(Supowit)는 상계가 5.08임을 보였다. 1989년 카일(Keil)과 거트윈(Gutwin)이 상계를 2.42로 내렸고, 같은 해 츄(Chew)의 구성이 π/2 ≈ 1.5708이라는 하계를 냈다. Ramulus 논문은 그 값이 20년 동안 정답으로 널리 믿어졌다고 적는다. 2011년 시아(Xia)는 두 점을 잇는 선분이 지나는 겹치는 외접원들의 열, 즉 원판 사슬(chains of disks)로 넘어가는 방법으로 상계 1.998을 증명했다. 같은 해 시아와 장(Zhang)이 하계를 1.5932로 올렸고, 보즈(Bose)와 동료들은 1.5846(볼록 위치에서는 1.5810)에 도달했다. 2026년 9월, 같은 세 저자 모관린·청캉커·딩후가 상계를 1.5949로 내려 `1.5932 ≤ C_D ≤ 1.5949`를 남겼다.

그 9월 논문 "The Stretch Factor of Planar Delaunay Triangulations Is Nearly Determined"(arXiv 2609.07979)는 이 이야기의 경첩이 되는 열린 문제를 남겼다. 시아 이후의 상계는 모두 삼각분할보다 더 큰 객체 부류인 원판 사슬을 거쳐 증명되었다. 논문은 삼각분할에서 사슬로 넘어가는 때문에 "그 틀은 신축률을 과대평가할 수만 있다"고 적었고, 열린 문제를 이렇게 썼다. "주요 열린 문제는 원판 사슬 간격(disk-chain gap)이다. 삼각분할에서 더 큰 부류인 원판 사슬로의 이행이 무언가를 잃는가?" 이행이 무언가를 잃는다면 사슬의 최선 경계는 들로네 삼각분할의 신축률보다 크고, 어떤 사슬 경유 증명도 정확한 값에 닿을 수 없다.

새 논문의 정리 1이 그것을 닫는다. 평면 위 모든 유한 점 집합의 모든 들로네 삼각분할은 신축률이 U★ 이하이며, U★는 다섯 개의 미지수에 대한 다섯 방정식 계의 유일한 해의 첫 번째 좌표이고 `1.59349860184618 < U★ < 1.59349860184619`다. 모든 ε > 0에 대해 신축률이 U★ − ε보다 큰 명시적인 유한 점 집합이 있고, 그런 집합은 일반 위치(세 점이 한 직선에 없고 네 점이 한 원에 없음)에서도 존재한다. 어떤 유한 점 집합도 그 값에 도달하지 못한다. 방정식들은 초등함수, `cos D = D`의 해 D, 그리고 하나의 상미분방정식의 해를 결합한다. 작은 상자 안에서 해의 존재와 유일성은 미분방정식의 검증된 수치 적분과 크라프치크(Krawczyk) 검정으로 세워진다.

그 값은 다른 방향에서도 보강된다. 12월 21일, 아이위퉁(Yutong Ai)이 같은 정확한 값의 Lean 4 형식화를 젠오도(Zenodo)에 올렸다(버전 4.1). 초록은 내보낸 증명이 로컬 Lean 커널 재실행을 통과했다고 보고하며 584개의 국소 비교를 적는다. 그 출처는 보이는 것보다 불투명하고, 뒤에 다시 돌아온다. 먼저 시스템이다.

## 2. 더 긴 컨텍스트가 아니라 진술의 나무

논문의 첫 문장은 이 시스템이 무엇을 위해 만들어졌는지 말한다. "어려운 연구 문제는 장기간에 걸쳐 풀린다. 질문이 제기되고, 부분 결과가 수년간 쌓이며, 연구의 선은 질문이 닫힐 때만 끝난다." 단일 LLM 에이전트는 그런 선의 짧은 한 부분만 덮는다. 오랜 세션에서 판단이 나빠지고, 그 일은 세션과 함께 끝난다.

논문은 그 근거를 모은다. 에이전트 기억의 실패 모드 목록으로 읽을 만하다. 최대 12시간 도는 시스템 Kosmos의 저자들은 그런 에이전트들이 모두 일관성을 잃기 전까지 취할 수 있는 행동의 수에 한계가 있다고 쓴다. 논문 30편에서 뽑은 연구 과제 평가에서는 긴 상호작용 동안 에이전트의 비판적 판단과 이상 탐지가 나빠졌다. 과학 에이전트 25,000회 이상의 실행에서 추적의 68%에서 증거가 무시되었고, 반증 뒤 믿음이 수정된 경우는 26%뿐이었다. 그리고 계측된 멀티에이전트 증명 탐색에서는 공유 라이브러리의 보조정리 93개 가운데 24개(26%)가 시스템 자신의 리뷰어가 거부한 논증에서 추출된 것이었다. 논문은 말한다. 결과를 한 에이전트에서 다음 에이전트로 넘기는 것만으로는 부족하다. 넘겨받는 결과가 옳아야 하기 때문이다.

Ramulus는 두 부분으로 답한다. 연속성을 위해 연구의 선을 연구 나무(research tree)에 저장한다. 시작을 위해 스스로 연구 질문을 제기하고, 첫 시도가 끝난 뒤 각 질문을 평가한다.

연구 나무는 파일들의 디렉터리다. 뿌리는 문제를 들고 있고, 문제는 세 부분이다. 질문, 질문이 닫힌 것으로 세는 조건(폐쇄 조건, closure condition), 그리고 캠페인이 이미 증명된 것으로 받아들이는 출처들의 목록(인정 출처, accepted sources). 그 밖의 모든 노드는 진술(claim) 하나를 들고 있다. 에이전트가 쓴 증명 또는 반증, 그리고 그 검증 보고서다. 두 개의 표지가 진술의 상태를 기록한다. 증명되었는지, 반증되었는지, 미해결인지, 그리고 그 결과가 검증을 통과했는지. 진술은 증명되었고 그 증명이 검증을 통과했을 때 확립(established)된 것으로 본다.

나무의 간선은 어느 진술이 어느 진술 위에 세워졌는지 기록한다. 새 노드는 자기가 기대는 진술의 노드 아래에 붙는다. 그래서 나무를 가로지르는 어떤 경로든 각 진술이 그 앞의 진술 위에 세워지는 진술의 연쇄다. 논문은 그런 경로를 경로(route)라 부른다. 진술은 다른 경로의 확립된 진술을 쓸 수도 있고, 그 노드는 그런 사용을 하나하나 기록한다. 데이터 모델의 나머지보다 중요한 규칙이 하나 있다. 확립된 진술은 절대 편집되지 않는다. 나중 작업이 그 안의 오류를 찾으면, 수정은 새 노드가 된다. 실수의 역사도 기록의 일부이고, 덮어쓰이는 것이 아니다.

에이전트는 이 나무 위에서 질문을 탐구하고, 그런 탐구 하나를 캠페인이라 부른다. 캠페인의 모든 과제는 새 에이전트에게 가고, 그 에이전트는 자기 과제가 필요로 하는 나무의 부분만 읽고 보고를 제출한 뒤 끝난다. 에이전트는 나무에 쓰지 않는다. 보고는 언어 모델을 전혀 포함하지 않으며 유일한 기록자인 평범한 프로그램에 제출한다. 논문은 이 프로그램을 엔진(engine)이라 부른다.

나무와 규칙이 에이전트 바깥에 있기 때문에, 연구는 한 에이전트가 얼마나 오래 일할 수 있는지에 달려 있지 않고, 새 캠페인은 이전 캠페인이 확립한 진술에서 출발할 수 있다. 정확한 값의 두 증명이 모두 이렇게 얻어졌다. 첫 번째 증명을 끝낸 캠페인은 앞선 캠페인의 진술 세 개에서 출발했고, 두 번째 증명의 캠페인은 첫 번째 증명의 진술 하나에서 출발했다.

## 3. 엔진, 그리고 문장에 불과한 규칙 211개

노드는 한 주기를 돈다. 먼저 선택자(selector)가 나무를 읽고 다음 진술을, 그 진술이 증명되었다거나 반증되었다고 셀 기준과 함께 제안한다. 둘째, 증명자(prover)가 과제를 정확한 용어로 적고 증명, 반증, 또는 무엇이 막았는지에 대한 보고를 제출한다. 셋째, 검증자(checker)가 증명을 반박하려 시도하고 받아들일지 권고한다. 검증자가 받아들이지 않은 증명은 새 에이전트에게 수리(repair)로 간다. 새 에이전트는 옛 증명 옆에 수정본을 쓰고 각 변경이 어느 이의에 답하는지 밝히며, 그 노드의 이전 수정본을 본 적 없는 에이전트가 그것을 검증한다. 수리가 두 번 실패하거나, 진술을 바꾸지 않고는 이의에 답할 수 없으면, 새 에이전트가 기존 작업이 실제로 확립하는 가장 강한 진술 — 용도가 적힌 더 약한 진술, 장애물, 또는 반례 — 을 적고 같은 방식으로 검증받는다.

노드가 검증을 통과하면 새 선택자가 자기 경로에 대해 정확히 하나의 결정을 내린다. 경로를 노드 하나만큼 연장하거나, 앞선 노드로 돌아가 다른 경로를 열거나, 경로를 끝내는 것이다. 노드는 그 결정이 기록될 때까지 열려 있고, 여러 경로가 사용자가 정한 한도 안에서 동시에 이 주기를 돈다(저장소 기본값은 활성 자식 에이전트 6개, 열린 전선 노드 10개다). 또 하나의 에이전트인 루트 에이전트가 작업을 일정에 올린다. 끝난 과제를 엔진이 처리하게 하고, 실패한 에이전트를 대체하며, 열린 경로가 적거나 서로 너무 비슷할 때 경로를 하나 더 요청할 수 있다. 그것은 진술을 쓰지 않고 경로에 대한 결정도 내리지 않는다.

긴 캠페인을 질문에 붙잡아 두는 규칙이 넷이다. 논문에서 가장 옮겨 쓰기 좋은 부분이다.

1. **진술은 용도와 함께 온다.** 선택자는 진술과 함께, 그 진술과 폐쇄 조건 사이에 아직 남은 단계들을 적고, 예비 유도나 계산처럼 확인할 수 있는 증거로 그것을 뒷받침하는 보고를 내야만 진술을 제안할 수 있다.
2. **모든 경로는 세 노드마다 검토된다.** 그 노드의 선택자는 경로 전체를 읽고, 세 노드 전에 그 경로가 맞닥뜨린 주요 장애물을 적으며, 확립된 진술들이 이제 그 장애물에 대해 무엇을 말하는지 밝힌다. 그다음 연장, 앞선 노드로의 회귀, 뿌리에서의 독립 경로 시작을 비교한다. 검토가 경로가 정체했다고 판단하면, 선택자는 자기가 적어 둔 조건 아래에서만 경로를 한 노드 연장할 수 있다. 엔진은 그 조건을 다음 선택자에게 그대로 넘기고, 새 노드가 그 조건을 만족할 때만 경로가 계속된다.
3. **경로는 세 가지 이유로만 끝난다.** 그 진술이 반증되었다. 다른 노드가 그 경로가 기여할 수 있었던 것을 이미 확립했다. 지지할 수 있는 연속이 남아 있지 않다 — 그리고 세 번째 이유에서는 선택자가 고려한 연속들을 나열하고 빠진 단계를 적어야 한다. 어려움과 반복된 실패는 이유로 인정되지 않는다.
4. **폐쇄 조건은 보호된다.** 그것은 문제의 일부이고 어떤 에이전트도 바꿀 수 없다. 캠페인은 확립된 진술이 그것을 만족하거나 사용자가 멈출 때까지 돈다. 열린 노드가 없으면 엔진이 뿌리에서 새 경로를 요청한다.

엔진은 트랜잭션 프로그램이다. 나무의 모든 변경은 전이(transition) 하나다. 엔진은 전제 조건을 시험하고, 변경을 쓰고, 나무 전체를 검증한다. 검증이 실패하면 변경은 되돌려진다. 받아들여진 증명이나 보고는 읽기 전용이 되고, 모든 전이는 각 항목이 바로 앞 줄의 SHA-256 해시에 연결된 저널에 덧붙는다. 내용 원장(content ledger)은 고정 입력, 동결된 증거, 제어 파일을 해시한다. 대역 밖 편집은 다음 전이에서 복원된다. 모든 과제는 다시 쓰이지 않는 새 에이전트 신원을 받아 고립된 프로세스에서 돌고, 다른 에이전트를 낳으려는 자식은 실행기가 종료한다.

규칙집은 에이전트 하네스가 실제로 무엇을 강제할 수 있는지 잘 보여 준다. 캠페인의 프로토콜은 규칙 510개를 원장에 유지한다. 그 가운데 264개는 엔진 코드가, 35개는 권한이 — 각 종류의 에이전트가 부를 수 있는 도구와 쓸 수 있는 파일로 — 강제한다. 논문이 "코드 또는 에이전트의 권한으로" 강제된다고 적는 299개다. 나머지 211개는 에이전트 프롬프트 안의 지시다. 거부될 보고는 각 위반의 필드, 파일 또는 줄과 함께 에이전트에게 돌아가고, 에이전트는 고쳐 다시 제출할 수 있다.

규칙 둘이 같은 철학을 더 보여 준다. 출처: 에이전트는 인정 출처를 적힌 그대로 쓸 수 있고, 그 밖의 결과는 동료심사를 거친 논문이나 표준 교과서에서만 인용할 수 있다. 검증자는 그 출처가 자격을 갖췄는지와 인용된 진술이 원문과 일치하는지를 확인한다. 저장소의 `fetch_source` 도구는 인용 파일을 내려받아 URL과 SHA-256 다이제스트를 기록하고 사본을 동결한다. 계산: 계산은 명제와 정의역을 밝히고, 정의역 전체를 덮고, 정확 또는 외향 반올림 산술을 쓰고, 코드와 데이터를 저장할 때만 증명의 일부로 센다. 샘플링과 보통의 부동소수점 실험은 탐구로만 센다.

Ramulus의 두 번째 부분은 질문 루프다. 주제를 설명하는 문단 하나에서, 에이전트 세 개가 문헌을 독립적으로(실무에서, 이론에서, 분야 밖에서) 조사하고 네 번째가 방향 지도를 편집해 조사들이 어긋나는 곳을 기록한다. 이어 병렬 루프들이 후보를 같은 상자들에 통과시킨다. 한 에이전트가 후보 질문을 나열하고 다른 하나가 순위를 매긴다. 세 번째가 한 후보를 목표, 지금 시도할 수 있는 첫 단계, 그 답에 대한 추측으로 끝까지 쓴다. 네 번째가 문헌에서 이미 있는 답을 찾는다. 첫 시도가 이어지고, 이론적 질문이면 짧은 캠페인으로도 한다. 답을 주장하면 최대 두 에이전트가 더 확인하고, 두 번째는 첫 번째의 보고를 보지 않는다. 그리고 심사자 네 명이 시도 기록과 함께 질문을 채점한다. 한 심사자는 중요성·영향·주제 적합도(가중치 0.4, 0.4, 0.2, 가중 기하평균이라 한 값이 높아도 다른 값이 낮은 것을 가릴 수 없다)를, 둘째는 새로움과 정밀도를, 셋째는 실현 가능성을, 넷째는 치명적 결함을 선언할 수 있는 심판(referee)으로서 여섯 기준을 모두 채점한다. 치명적 결함을 선언하려면 출처, 숫자, 거짓 문장, 또는 증명의 단계 하나를 지목해야 한다. 새로움, 실현 가능성, 정밀도는 각각 문턱이 있고 점수에는 들어가지 않는다. 그리고 채점표의 문장 하나가 이 설계를 축소해 보여 준다. 질문이 어렵거나 오래 걸린다는 이유로 어떤 기준도 질문의 값을 낮추지 않는다.

대규모 모델의 표현을 분석하는 데 들로네 구조를 쓴다는 주제의 문단 하나에서, Ramulus는 질문 열 개를 제기했고 점수는 10점 만점에 4.9에서 7.8 사이였다. 네 개는 첫 시도에서 답이 나왔고, 세 개는 모든 문턱을 넘어 추천되었으며, 가장 낮은 점수의 질문에는 심판이 치명적 결함을 선언했다. 이어 여덟 개의 이론적 질문 각각에 대해 첫 단계를 두 번 시도했다. 한 번은 단일 에이전트가, 한 번은 17~18개 과제의 짧은 Ramulus 캠페인이, 같은 모델과 같은 추론 노력도로. 다섯 질문에서는 두 시도 모두 답을 주장하지 않았다. 나머지 셋에서는 두 시도 모두 답을 주장했고, 결과는 한쪽으로 기울었다. 짧은 캠페인의 답이 세 질문 모두에서 독립 검증 둘을 다 통과했고, 단일 에이전트의 답은 하나도 통과하지 못했다. 단일 에이전트 답 하나는 질문이 요구한 비교를 빠뜨려 거부되었고, 다른 둘은 답에 없는 증명과 프로그램에 의존하는 부분이 있어 검증이 확인할 수 없었다. 캠페인은 모든 진술의 증명을 프로그램과 함께 나무에 저장하고, 검증은 그 프로그램을 다시 돌린다.

## 4. 숫자로 본 두 증명

정확한 값에는 두 번, 서로 다른 경로로 — 논문 자신의 말로 서로 다른 방식으로 — 도달했다.

### 4.1 원판 사슬을 통한 증명

첫 증명은 저자들의 9월 논문과 2011년 이후 이어져 온 원판 사슬 틀 위에 세워졌다. 캠페인 두 번이 걸렸다. GPT-6 Astra로 돌린 앞선 캠페인은 비율이 1.59344를 넘는 원판 37개짜리 사슬을 찾았고, 이어 각 절반에서 더 먼 쪽이 변이 바뀌는 횟수 k를 가진 사슬 가족을 만들어 비율이 k와 함께 커짐을 보였다(k = 5인 사슬은 원판 285개이고 비율이 1.593478을 넘는다). 그다음 같은 원판 285개로 더 나은 매개변수를 골라 비율 1.593497을 넘겼다. 마지막으로 두 변화 사이의 원판 수를 무한대로 보내고, 사슬을 어떻게 변형해도 비율이 커지지 않는 조건을 적었다. 다섯 미지수에 대한 다섯 방정식이다. 그 해가 U★와, 비율이 아래에서 U★에 다가가는 사슬들을 냈다. 후보값을 고정한 것이다 — 그러나 사슬에 대해서만. 삼각분할도, 상계도 없었다. 그 나무에서 하계 부분은 노드 열 개였고, 그중 진술 셋이 다음 캠페인으로 넘어갔다. 해의 존재와 유일성, `|P_n / L_n − U★| < 12 · 20^(−n)`인 사슬 Q_n, 그리고 모든 n에 대해 `P_n < U★ · L_n`이라는 진술이다.

뒤 캠페인은 노드 26개, 경로 9개, 에이전트 과제 73개 — 선택자 27, 증명자 25, 검증자 21 — 를 썼고, 검증 21회와 경로 검토 5회를 했다. 하계는 노드 1에서 정해졌다. 각 사슬 Q_n에 대해 호 위에 점을 놓고, 바깥을 육각 격자로 채우고, 같은 원 위의 점들 사이 대각선을 시작점으로부터의 거리가 짧아지지 않게 고르고, 이 삼각분할들의 신축률이 U★로 수렴함을 보인다. 선택자는 그 구성으로는 U★를 넘을 수 없다고 판단하고 뿌리로 돌아가 상계 경로를 열었다.

경로 아홉 개 가운데 여섯 개가 상계를 다뤘고 다섯 가지 질문을 연구했다 — 비율이 가장 큰 사슬의 형태, 국소 극대, Q_n 근처의 포텐셜 함수, 위반에 필요한 원판 수, 관문 통과 가격 — 어느 것도 혼자서는 U★에 닿지 못했다. 상계는 다른 이유로 열린 경로에서 나왔다. 열린 경로 다섯 개 어느 것도 U★보다 큰 하계를 찾고 있지 않았으므로, 루트 에이전트가 경로 하나를 더 요청했고, 선택자가 노드 15를 제안했다. Q_n 가족 밖의 사슬이 U★보다 큰 신축률을 주는가라는 질문이다. 노드 15는 Q_n에 원판을 끼워 넣어 얻은 사슬들을 연구해, 모든 그런 사슬의 비율에 들로네 삼각분할이 다가감을 증명하고, 끼워 넣기의 이득을 양 끝을 잇는 선분이 관문을 지나는 각 점에서의 가격으로 표현했다. 이득의 부호는 열려 있었다. 노드 21이 그 가격을 세 단계로 상계로 바꿨다. 원판이 m개 이하인 사슬이 경계를 위반한다면, 특별한 형태의 사슬이 그런 사슬 가운데 가장 큰 비율을 얻는다. 몇 개의 실변수로 된 국소 비교가 그런 사슬에서는 가격들이 경로 전체의 값을 치른다는 것, 그래서 비율이 U★ 아래에 머문다는 것을 보인다. 그리고 앞선 논문의 환원이 그 경계를 사슬에서 모든 들로네 삼각분할로 옮긴다. 어떤 끼워 넣기도 양의 이득이 없으므로 상계는 하계와 같아진다. 원판 사슬 간격이 답해진다. 삼각분할에서 사슬로의 이행은 아무것도 잃지 않는다. 캠페인은 세 번 회귀했고, 엔진은 노드 21이 확립되었을 때 캠페인을 닫았다.

이 캠페인에서 기억할 관찰이 둘이다. 첫째, 어떤 경로도 증명을 온전히 담지 않았다. 닫는 진술은 다른 경로 세 개의 진술을 직접 또는 앞 노드를 통해 썼고, 각각 다른 에이전트가 증명하고 자기 과제가 끝나면 끝났다. 둘째, 상계의 증명은 경계를 넘어서려는 시도에서 나왔다.

### 4.2 직접 증명

두 번째 증명은 새 문제로 제기되었다. 두 경계를 원판 사슬 없이 유한 들로네 삼각분할 위에서 직접 증명하고, 어떤 유한 점 집합도 그 값에 도달하지 못함을 보이라는 것이다. 첫 증명에서 인정한 출처는 U★를 정의하는 진술 하나와, 발표된 하계 논문 두 편과 앞선 스칼라 노트뿐이었다. 문제는 상계의 방향도 제안했다. 두 점을 잇는 선분을 삼각형에서 삼각형으로 따라가며, 변 위의 각 점에 끝점들의 라벨(label), 변 위에서의 위치, 각도로 계산되는 "리딩(reading)"을 붙이고, 지나는 삼각형마다 부등식 하나를 증명하라는 것이다. 들로네 성질은 공유 변 마주 보는 두 각이 `α + α′ ≤ π`를 만족한다는 사실을 통해서만 들어온다.

캠페인은 노드 44개의 나무에서 에이전트 과제 137개, 경로 10개, 검증 42회, 경로 검토 10회를 돌렸다. 첫 경로에서 노드 1이 명시적 리딩 하나로 경계 1.782를 증명했고, 노드 4와 8이 다른 리딩으로 1.625와 1.5975를 증명했으며, 각각 정확 산술로 검증되었다. 그다음 진술 넷은 더 나은 리딩을 찾기를 멈추고 리딩이 애초에 무엇을 증명할 수 있는지 정했다. 경계 V는 각도와 위치의 함수가 두 조건, 미분 부등식과 맞물린 각도 사이의 비교를 만족할 때 정확히 이런 방식으로 증명될 수 있다. 그 경로의 마지막 진술인 노드 37이 V = U★에 대한 그런 함수를 내놓았다. U★를 정의하는 미분방정식의 해로 만들어졌고, 다른 경로의 진술들을 쓴다. 하계는 노드 2가 직선 선분으로 점 집합을 만들고 점들을 조금 움직여 일반 위치로 옮겼으며, 노드 39와 42가 n개 점의 모든 들로네 삼각분할이 명시적인 δ_n > 0에 대해 신축률 U★ − δ_n 이하임을 증명했다. 어떤 유한 점 집합도 그 값에 도달하지 못하는 이유다. 엔진이 노드 37에서 캠페인을 닫았을 때 노드 넷이 아직 열려 있었다.

| 항목 | 원판 사슬을 통한 증명(뒤 캠페인) | 직접 증명 |
| --- | --- | --- |
| 인정 출처 | 4 | 3 |
| 연구 나무의 노드 | 26 | 44 |
| 연 경로 | 9 | 10 |
| 에이전트 과제 | 73(선택자 27, 증명자 25, 검증자 21) | 137 |
| 검증 | 21 | 42 |
| 경로 검토 | 5 | 10 |
| 입력 토큰 | 486.9M(캐시 470.4M) | 889.5M(캐시 861.5M) |
| 출력 토큰 | 2.04M | 3.83M |

### 4.3 검증자들이 돌린 것

두 증명 모두 컴퓨터가 확인하는 단계를 담고 있고, 두 종류의 확인이 모두 저장소에 실행 가능한 프로그램으로 있다. 원판 사슬 증명에서는 노드 1과 21의 프로그램이 Arb 라이브러리의 볼 산술(ball arithmetic)을 192비트 정밀도로 쓴다. 한 프로그램은 상계의 국소 비교를 검증하고 가장 큰 시험이 상자 3,543개를 덮으며, 단계 3,072개와 확인 89개로 된 다른 프로그램이 하계 사슬의 수치 부등식을 검증한다. 직접 증명에서는 노드 1, 4, 8의 시험이 다항식 부등식이라 정확 유리수 산술로 검증되고, 노드 37의 프로그램은 Arb를 224비트로 써서 자기 함수의 두 조건을 검증하며 가장 큰 시험이 세포 32,672개를 덮는다. 각 프로그램은 결과를 저장하고, 검증자들은 그 프로그램을 다시 돌려 저장된 결과를 재현했다. 저장소는 두 증명 문서를 101쪽과 115쪽으로 적고, 논문은 둘을 합쳐 300쪽이 넘어 프리프린트에 싣지 않았다고 말한다. 책임에 대한 논문 자신의 문장은 담백하다. "우리는 두 증명을 확인했고, 그 정확성에 책임을 진다."

이 모든 것은 최대 추론 노력도의 GPT-6.3 Astra를 Codex 명령줄 클라이언트로 돌렸고, 웹 검색은 없었다. 값을 증명한 두 캠페인에서 선택자, 증명자, 검증자에게는 네트워크 접근이 전혀 없었다.

### 4.4 나무 없는 같은 모델

대조는 같은 두 문제 진술과 같은 인정 출처로 돌렸다. ChatGPT 웹 인터페이스에서 GPT-6.3 Astra Pro는 사슬 문제에서 하계 U★와 1.5949 바로 아래의 상계를, 직접 문제에서 7/4의 상계를 보고했고, 두 답 모두 정확한 값은 확립되지 않았다고 적었다. Codex 단일 에이전트로 GPT-6.3 Astra는 사슬 문제에서 U★와 1.5949 바로 아래를, 직접 문제에서 U★와 1.8을 보고했고, 두 답 모두 정확한 값은 열려 있다고 적었다. 단일 에이전트는 사슬 문제에서 223개 명령, 직접 문제에서 174개 명령을 쓴 뒤 스스로 세션을 끝냈다.

| 문제 | 설정 | 하계 | 상계 |
| --- | --- | --- | --- |
| 원판 사슬 증명 | ChatGPT 웹 인터페이스 | U★ | < 1.5949 |
| | Codex 단일 에이전트 | U★ | < 1.5949 |
| | Ramulus 캠페인 | U★ | U★ |
| 직접 증명 | ChatGPT 웹 인터페이스 | U★ | 7/4 |
| | Codex 단일 에이전트 | U★ | 1.8 |
| | Ramulus 캠페인 | U★ | U★ |

두 설정 모두 캠페인과 같은 모양을 보인다. 하계는 노드 1(사슬)이나 노드 2(직접)의 진술 하나로 정해졌고, 상계는 여러 진술의 경로와 다른 경로의 진술들을 필요로 했다. 단독 답은 직접 증명에서 캠페인의 초기 경로가 이미 거기에 닿아 있던 곳에서 끝났다. 닫는 경로의 첫 진술이 1.782를 증명했고, 진술 일곱 개가 더 그것을 U★까지 내렸다.

각주가 아니라 여기 적어야 할 단서가 하나 있다. 이것은 같은 예산의 비교가 아니다. 캠페인은 두 증명과 앞선 캠페인에 걸쳐 수억 입력 토큰을 썼고, 단일 에이전트는 명령 몇백 개 뒤 스스로 멈췄다. 이 비교가 보여 주는 것은 무리가 같은 청구서로 한 에이전트를 더 잘 추론한다는 것이 아니다. 지속되는 나무, 검증 루프, 새 에이전트를 가진 시스템이 단일 세션이 하지 못한 것에 닿았고, 모델이 같았으므로 그 차이는 모델을 둘러싼 시스템에 있었다는 것이다.

## 5. 제기된 질문에서 자라난 연구

논문의 세 번째 결과는 루프 전체를, 제기된 질문에서 완성된 연구까지 보여 주는 것이다. 밀집 검색(dense retrieval)에 관한 것이다. 밀집 검색 인덱스는 문서마다 벡터 하나를 저장하고 질의 벡터에 대해 가장 높은 점수를 받은 문서들을 돌려준다. 질문은 어느 질의 벡터를 쓰더라도 주어진 인덱스가 어떤 문서 집합을 애초에 돌려줄 수 있는가다. 단위 벡터에서, 주어진 k개 문서를 상위 k로 돌려주는 질의 벡터들은 문서 벡터들의 k차 보로노이 도형의 한 세포를 이루고, 그것은 k차 들로네 구조의 쌍대다. 인덱스를 압축하면 그 세포가 비어 버릴 수 있다.

질문은 표현들의 집합을 압축할 때 그 들로네 구조가 어떻게 변하는가에 관한 주제 문단에서 시작되었다. 문서당 64바이트를 쓰는 두 방법을 비교했다. 반정밀도 좌표 32개, 또는 4비트 좌표 128개. QUEST 벤치마크의 질의 512개에서 첫 시도는 더 좁은 인덱스가 그중 406개에서 세포를 잃음을 찾았다. 캠페인은 질문을 결정 절차 CapCert로 일반화했다. 질의의 정답 집합과 깊이 L, 목표 t가 주어지면, 상위 L개 안에 정답을 적어도 t개 놓는 질의 벡터를 돌려주거나, 그런 벡터가 없음을 증명하는 증명서(certificate)를 돌려준다. 기본 경우의 증명서는 정답들의 볼록 껍질과 다른 문서들의 볼록 껍질 모두에 속하는 점이다. 그러면 모든 질의 벡터가 그 점에 하나의 점수를 주므로, 어떤 벡터도 모든 정답을 모든 그 문서들 위에 순위 매길 수 없다. 증명서는 차원 d에서 최대 d + 2개의 문서를 필요로 하고 정확 유리수 산술로 검증된다.

답이 2~20개인 QUEST 질의 1,670개, 인덱스당 문서 325,427개, 좌표 1,024개짜리 인코더 셋(Qwen3-Embedding-0.6B, Jina-v3, BGE-M3)에 걸친 발견은 이렇다.

- 각 인코더의 전체 인덱스에서는 1,670개 질의 모두에 대해 정답 집합 전체를 검색하는 질의 벡터가 존재하지만, 원래 질의 인코더가 그걸 해내는 질의는 11개, 3개, 4개뿐이다. 인덱스는 허용하는데 질의 인코더가 찾지 못한다.
- 문서당 64바이트에서는 인덱스 자체가 한계가 되고, 비트를 어떻게 쓰는지가 얼마나 나빠질지를 가른다. 반정밀도 좌표 32개면 정답 집합 전체를 검색할 수 있는 질의가 1,670개 중 23~26%에 그친다. 4비트 좌표 128개면 97%를 넘고, 2비트 좌표 256개나 1비트 좌표 512개면 인코더 셋 모두에서 100%다.
- 어떤 질의는 1976년에 나온 데뷔 소설을 묻고 정답이 11개다. 첫 인코더의 32좌표 인덱스에서 CapCert는 그중 여섯 개를 상위 11에 놓는 질의 벡터를 찾았고, 증명서 1,650개로 어떤 질의 벡터도 일곱 개를 놓지 못함을 증명했다. 1비트 512좌표 인덱스에서는 벡터 하나가 11개를 모두 상위 11에 놓는다. 원래 질의는 두 인덱스 어느 쪽에서도 상위 100 안에 11개를 하나도 찾지 못한다.
- 후보 목록을 더 길게 해도 좁은 인덱스는 고쳐지지 않는다. 1,670개 질의 중 548개는 어떤 질의 벡터로도 32좌표 인덱스의 상위 100 안에 모든 정답을 넣을 수 없지만, 같은 크기의 512좌표 인덱스는 그것들을 모두 상위 k 안에 받아들인다.
- 손실이 시작되는 지점은 작업에 따라 다르다. 전체 정밀도 좌표를 256개에서 64개로 줄여도 LIMIT 벤치마크 질의 1,000개는 모두 검색 가능하고, QUEST 질의의 41.5~45.6%가 검색 불가가 된다. 벡터가 여러 방향으로 뻗은 정답 집합이 먼저 무너진다. 정답 12개짜리 집합으로 한 통제 실험에서, 서로 다른 세 주제에서 뽑은 집합은 한 주제에서 뽑은 집합보다 절반이 검색 가능해지기까지 좌표를 1.77배 더 필요로 했다(95% 구간 1.56~1.95).
- 증명서는 학습 전에 학습 목표를 미리 배제할 수도 있다. 32좌표 인덱스에서 전체 검색과 한 개 누락 검색에 대한 증명서들은, 어떤 질의 벡터를 골라도 깊이 k에서 거시평균 재현율이 87.2%를 넘지 못함을 보여 준다. 90% 목표는 질의 인코더만 바꿔서는 도달할 수 없다.

논문은 이것을 연구의 선 한가운데 있는 연구라고 적는다. Ramulus가 질문을 제기하고 그것이 추진할 가치가 있다는 첫 증거를 냈으며, 캠페인이 그 질문을 공개 벤치마크 실험을 갖춘 방법으로 키웠다.

## 6. 증거가 보여 주는 것과 보여 주지 못하는 것

이 결과는 프리프린트다. Ramulus 논문도, 아이위퉁의 Lean 형식화도 동료심사를 거치지 않았고, 값은 저자들이 보고하는 바 그대로 읽어야 한다. 그 경계 안에서 논문은 무엇이 어떤 방법으로 확인되었는지에 관해 유난히 신중하다.

**Ramulus가 스스로 확인하는 것은 수치 단계다.** 구간 산술 프로그램이 국소 비교와 수치 부등식을 인증하고, 증명의 산문은 저자들이 읽는다. 정리 전체의 기계 검사는 별개의 작업이다. 아이위퉁의 Lean 4 개발이다. 초록은 주 정리의 내보낸 증명이 로컬 Lean 커널 재실행을 통과했고(Lean 4.38.0-rc1, 종료 코드 0), 내보내기의 유일한 공리 선언이 propext, Classical.choice, Quot.sound라고 적는다. 진술된 그대로의 정리에 대해서는 강한 확인이지만, 그 출처는 깔끔하지 않다. 아이위퉁의 초록은 OpenAI Codex와 Google Gemini가 "수학적 유도, 형식 증명, 소프트웨어, 그림과 집필에 상당히 기여했다"고 적고, 버전 4.1에서 추가된 논증은 Codex가 전개했다고 한다. 그 작업과 Ramulus의 두 증명 사이 관계는 두 글 어디에도 설명되지 않는다. Ramulus 논문은 에이전트들이 웹 검색을 할 수 없었고 어느 증명도 아이위퉁의 증명을 참고하지 않았다고 적는다. 그 문제를 올려 둔 추적 페이지(Left to Solve)는 그 젠오도 투고를 미심사, 미검증으로 부른다.

**비용은 불완전하다.** 논문은 토큰(마무리 캠페인 두 개에 입력 486.9M과 889.5M, 그중 캐시 470.4M과 861.5M, 출력 2.04M과 3.83M)은 보고하지만, 달러 비용도, 실제 경과 시간도, 실패한 캠페인 수고 보고하지 않는다. 프로젝트 저장소의 숫자 — 질문 루프 두 바퀴 실행에 약 $240, 기본 아홉 바퀴 실행에 약 $920 — 는 질문 제기 루프의 추정치이지 증명 캠페인의 값이 아니다. 리치랜드 테크놀로지의 독립 기사도 같은 점을 짚었다. 문제 하나를 닫고 시도마다 얼마가 들었는지 보고하지 않는 시스템은 연구 결과이지 아직 경제학은 아니다.

**문제 하나는 성공률이 아니다.** 저자들의 한계 문장은 이렇다. "Ramulus는 오래 열려 있던 문제 하나를 닫았고, 문제 하나가 그런 캠페인이 얼마나 자주 성공하는지 보여 주지는 않는다. 세 결과도 서로 다른 질문에 있다." 그들이 말하는 다음 시험은 Ramulus가 스스로 제기한 질문에서 폐쇄까지 하나의 선을 끌고 가는 것이다.

**규칙 510개 가운데 211개는 말이다.** 엔진은 코드와 권한으로 299개를 강제하고, 나머지 211개는 프롬프트 지시다. 프로그램이 거부하는 규칙과 모델에게 지키라고 부탁하는 규칙의 구분은, 이 블로그가 예산과 권한 글에서 그어 온 바로 그 선이다. Ramulus 설계는 그 분할에 솔직하고 엔진의 권한 계층은 실재한다 — 역할별 도구, 새 신원, 중첩 생성 금지, 받아들여진 진술의 읽기 전용 — 하지만 프로토콜에서 프롬프트로 쓰인 부분까지 하네스가 심판이 되지는 못한다.

**프로그램이 없는 곳에서는 확인도 다른 모델이다.** 증명자의 반증, 검증자의 이의, 심사자의 점수는 모두 에이전트 출력이다. 논문은 그런 확인이 실패할 때 무슨 일이 생기는지 안다. 논문이 인용한 25,000회 실행 연구는 성능과 행동 모두를 결정하는 주된 요인이 스캐폴드가 아니라 기저 모델이었고(설명 분산의 41.4% 대 스캐폴드의 1.5%), 추적의 68%에서 증거가 무시되었고 반증 뒤 믿음 수정은 26%였으며, "스캐폴드 엔지니어링만으로는 고칠 수 없다"고 결론지었다. Ramulus는 모델을 인식론적으로 더 낫게 만들려 하지 않는다. 기억을 모델 밖으로 옮기고 에이전트와 기록 사이에 프로그램을 둔다. 거부된 증명이 조용히 보조정리가 되는 것을 막기 위해서다. 그것은 비바 라 비다(Viva La Vida)의 실패를 닫는다. 실패 시 닫히는 만장일치 검증자 앙상블이 12번의 검증 사건 가운데 10번에서 승인을 산술적으로 불가능하게 만들었고, 추출기가 거부된 리뷰까지 캐서 보조정리 93개 중 24개가 시스템 자신의 리뷰어가 거부한 논증에서 나왔던 실패다. 프로그램이 예나 아니오를 말할 수 없는 질문의 판단 문제는 닫지 못한다. 거기서 확인은 여전히 증명을 읽는 에이전트다.

**저절로 서는 것은 결과다.** 서로 다른 방법의 증명 둘, 저장소의 200쪽이 넘는 문서, 실행 가능한 확인 프로그램, 같은 상수에 대한 독립적인 Lean 증명. 아키텍처를 다소 낮게 평가하더라도 `1.5934986…`이라는 값은 이제 세 방향에서 뒷받침되고, 9월 논문의 원판 사슬 간격은 답해졌다.

## 7. 월요일에 바꿀 것들

1. **질문과 폐쇄 조건은 실행 전에 적고, 읽기 전용으로 만든다.** 열린 목표는 흘러간다. 어떤 에이전트도 고칠 수 없는 폐쇄 조건이 모든 에이전트에게 같은 "끝남"의 정의를 준다.
2. **상태의 유일한 기록자를 평범한 프로그램 하나로 만든다.** 에이전트는 보고를 제출하고, 코드가 검증하고 커밋한다. 거부된 보고는 필드, 파일, 줄과 함께 돌아온다.
3. **확립된 진술은 고치지 않는다.** 나중 과제가 오류를 찾으면 수정은 새 노드가 된다. 출처는 그래프이고, 실수의 역사도 그 안에 있다.
4. **모든 과제에 좁은 역할과 고정된 도구를 가진 새 에이전트를 준다.** 선택자, 증명자, 검증자, 경로 결정자는 서로 다른 에이전트이고, 어느 것도 다음 에이전트가 읽을 것을 쓰지 않는다.
5. **증명과 계산을 함께 다니게 한다.** 계산은 명제와 정의역을 밝히고, 정의역 전체를 덮고, 정확 또는 외향 반올림 산술을 쓰고, 코드와 데이터를 함께 낼 때만 센다. 검증자가 프로그램을 다시 돌린다.
6. **수리 횟수를 정하고, 두 번 실패하면 구조(salvage)로 넘긴다.** 수정이 두 번 실패하면 진술이 틀린 것이다. 다음 에이전트는 원래 진술을 부드럽게 바꾼 것이 아니라 실제로 확립된 가장 강한 문장을 쓴다.
7. **세 노드마다 경로 전체를 검토한다.** 세 노드 전의 장애물을 지목하고 새 진술들이 그것에 대해 무엇을 말하는지 적는다. 정체한 경로를 한 노드 더 가게 할 조건을 미리 적어 둔다.
8. **경로를 버리는 이유를 제한한다.** 반증, 다른 곳에서 이미 확립, 지지할 연속 없음 — 빠진 단계를 지목한 경우다. 어려움과 반복된 실패는 이유가 아니다.
9. **폐쇄 조건과 인정 출처는 고정한다.** 끝남을 다시 정의할 수 있는 캠페인은 무엇이든 끝낼 수 있는 캠페인이다.
10. **모든 인용을 동결하고 확인한다.** 인정 출처는 적힌 그대로 쓰고, 그 밖의 것은 동료심사 논문이나 표준 교과서에서만, 파일 해시와 함께 가져온다.
11. **저널은 변조가 드러나게, 상태는 버전으로.** 해시로 연결된 전이, 내용 원장, 검증 실패 시 롤백되는 트랜잭션, 재사용하지 않는 에이전트 신원.
12. **캠페인에 든 비용을 보고한다 — 보고하지 않은 것까지.** 캠페인당 토큰은 시작이고, 시간·달러·실패한 시도가 나머지다. 그리고 답을 프로그램으로 확인할 수 없다면, 모델의 승인이 증명을 대신하게 두지 말고 그렇다고 말한다.

## 8. 정리

최근 사흘 사이의 에이전트 아키텍처 논문들은 모두 같은 대상을 세 면에서 본 것이다. Agensh 1.5는 워커를 물러나게 해 새 에이전트가 팀의 상태에서 출발하게 하고, Session Master Kit는 인계 노트가 새로워질 때까지 압축을 붙잡으며, Ramulus는 진술의 나무를 유일하게 살아남는 것으로 만들고 그 펜을 모델이 전혀 없는 프로그램에게 넘긴다.

결과가 눈부신 이유는 문제가 실재하고 숫자가 정확하기 때문이다. 1.5934986…, 일곱 편의 논문과 거의 40년 뒤에, 두 가지로 증명되고 Lean이라는 세 번째 확인자까지 곁들였다. 그러나 논문이 자기 아키텍처를 변호하는 증거는 정리보다 조용하다. 단일 세션에서 상계 1.8에서 멈췄던 바로 그 GPT-6.3 Astra가 137개 과제, 42회 검증, 10회 경로 검토를 건너 U★를 들고 나왔다. 그 선을 기억할 필요가 없었기 때문이다. 과제가 필요한 나무의 부분만 읽고, 진술 하나를 증명하고, 끝내면 됐다.

**연구의 선에 필요한 것은 더 긴 기억을 가진 에이전트가 아니다. 어떤 에이전트도 다시 쓸 수 없는 기록, 그것을 쓰도록 허락된 유일한 프로그램, 그리고 새 에이전트가 자기 컨텍스트 대신 나무로 돌아갈 이유다. 에이전트는 잊는다. 한 번도 편집되지 않는 진술은 잊지 않는다.**

---

*출처: [모관린, 청캉커, 딩후, Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure (arXiv 2612.41435), 2026년 12월 24일](https://arxiv.org/abs/2612.41435) · [Ramulus 전문 (arXiv HTML)](https://arxiv.org/html/2612.41435) · [GitHub의 MoGuanlin/Ramulus (Apache-2.0)](https://github.com/MoGuanlin/Ramulus) · [Ramulus 엔진 README (ramulus-v6)](https://github.com/MoGuanlin/Ramulus/blob/main/engine/ramulus-v6/README.md) · [delaunay-stretch-factor: 증명, 문제 진술, 검증 프로그램](https://github.com/MoGuanlin/Ramulus/tree/main/delaunay-stretch-factor) · [직접 증명 문제 진술](https://github.com/MoGuanlin/Ramulus/blob/main/delaunay-stretch-factor/problems/problem_direct.md) · [모관린, 청캉커, 딩후, The Stretch Factor of Planar Delaunay Triangulations Is Nearly Determined (arXiv 2609.07979)](https://arxiv.org/abs/2609.07979) · [아이위퉁, The exact stretch factor of planar Delaunay triangulations (Zenodo v4.1, 2026년 12월 21일)](https://doi.org/10.5281/zenodo.25481249) · [아이위퉁의 Lean 4 증명 PostPrint 기록](https://postprint.net/sources/01a29848-1d93-77dd-816e-32185adb9610) · [Left to Solve: Sharp stretch factor of planar Euclidean Delaunay triangulations](https://lefttosolve.com/p/sharp-planar-delaunay-stretch-factor) · [Aivio News, Agents settle a 40-year-old geometry question, 2026년 12월 25일](https://aivio.news/news/ramulus-multi-agent-system-closes-delaunay-stretch-factor/) · [Richland Technology, Ramulus holds a research line in a tree an ordinary program owns, 2026년 12월 25일](https://richland.au/blog/ramulus-holds-a-research-line-in-a-tree-an-ordinary-program-owns-and-closes-a-40-year-old-delaunay-bound-at-15934986) · [Soon, Ramulus system proves exact stretch factor for Delaunay triangulations, 2026년 12월 25일](https://soon.tech/stories/1379015-ramulus-system-solves-a-40-year-old-geometry-problem) · [Xu, Zheng, Han, Viva La Vida: Verification and Accumulation Failures in Multi-Agent Proof Search (arXiv 2610.04829)](https://arxiv.org/abs/2610.04829) · [Ríos-García 등, AI scientists produce results without reasoning scientifically (arXiv 2604.18805)](https://arxiv.org/abs/2604.18805) · [Pith의 2026년 9월 들로네 논문 기계 리뷰 (2609.07979)](https://pith.science/paper/2609.07979) · [Thoai Dispatch, Ramulus Closes a 40-Year Geometry Problem With Claim Trees, Not a Deployable Agent, 2026년 12월 25일](https://vokythoai.dev/blog/)*
