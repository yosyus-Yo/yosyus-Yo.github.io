---
layout: post
title: "The Dangling Reference: Agent Skills Are Dependencies Written in Prose"
subtitle: "On December 15 Bloom Security published Project Dibs, a census of 1.5 million agent skills that found 2,692 names anyone can register and 5,183 skills that point at them; the Cloud Security Alliance wrote it up on December 18, and the inert placeholders Bloom registered drew 200,000 downloads in 48 hours. The agent supply chain has its dependency-confusion problem, and no marketplace scan can see it."
date: 2026-12-19 09:00:00 +0900
categories: [Architecture, Engineering]
tags: [agent-skills, supply-chain, security, dependency-confusion, ai-engineering]
---

An agent opens a fresh checkout, reads a skill, and runs `pip install pdf-tools`. On the machine where the skill was written, that command installed the project's own package from the working directory. On this machine there is no working directory to install from, so the agent asks PyPI. Nobody has ever published a package by that name. The request fails, and a capable agent does what capable agents do: it retries, tries a close variant of the name, searches the registry, and installs the first plausible result.

No attacker modified the skill. No prompt injection arrived. The instruction was correct when it was written, and by the time it ran it pointed at an empty chair.

Bloom Security gave this failure a name on December 15 — **skill rotsquatting** — and a census to go with it. The company calls the umbrella project Dibs, and the term is well chosen: when a name that an agent's instructions already point at has been abandoned, the first person to say "dibs" owns whatever runs next.

## 1. A skill is a snapshot of one machine

A skill is a folder with a `SKILL.md` in it: plain-language instructions, examples and commands, which an agent such as Claude Code, Cursor, Codex or Gemini CLI loads when a task matches. Underneath the markdown sit the two things every skill does: it tells the agent to install something by name (`pip install`, `npm install`, `npx`, `uvx`, `docker pull`, `git clone`), or it tells the agent to read or call something at a URL.

There is a second surface beside skills, and Bloom's follow-up study on December 17 gives it the same treatment: **instruction files**. `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules`, `.claude/rules`, `.github/copilot-instructions.md`, `.claude/commands`. A skill is loaded when a task calls for it. An instruction file is loaded unconditionally, in every session, as standing orders. "Run the type checker with npx tsgo." "Install the dev tools with pip install ..." "See the docs at ..." — each line was true for the author, on the author's machine, in a checkout with dependencies installed, on the day it was committed.

Bloom's framing is the whole problem in one sentence: *a skill is a snapshot of one context, and it starts going stale the moment that context changes or the skill moves to a different one.* Three things do the changing:

- **Time.** Repositories get renamed, accounts get deleted, packages get unpublished, domains expire.
- **Place.** The endpoint running the skill does not have the author's private registry, internal domains or credentials, so a name that resolved on the author's laptop resolves to the public registry instead — or to nothing.
- **Truth.** Some references were never real. A model proposed a plausible name while the skill was being written, it looked right, and nobody ran it before publishing.

The skill text stays the same. The things it points to do not — and nothing in the agent's loop checks them before the agent acts.

## 2. What Project Dibs counted

Bloom scanned five public skill marketplaces — LobeHub, skills.sh, agentskill.sh, claudemarketplaces.com and SkillsMP — plus GitHub itself: 925,065 public repositories with at least 10 stars pushed since October 2025, which held 1,093,159 skills across 65,279 repositories. Combined, the census covers more than 1.5 million skills and about 160,000 instruction files across roughly 859,000 repositories.

The marketplace pass alone found 3,749 dangling references in 3,526 skills, pointing at 1,610 distinct names. Combined with the GitHub scan, the totals are:

- **10,185 skills** contain at least one rotted reference, pointing at **5,377 distinct names**.
- **5,183 skills** point at **2,692 names that anyone can register today**.
- A further **2,707 names** (referenced by 5,415 skills) are owner-controlled: they can only be filled by whoever already owns the parent namespace. They are not open to everyone today, but they are not safe either — they fail for every user, push agents into the retry-and-search behaviour below, and become registerable the moment the owner deletes or renames the account.
- Popularity is no protection: registerable names appear in **56 repositories with more than 1,000 stars** and **11 with more than 10,000**.

The 2,692 registerable names, by registry:

| What is missing | Names |
| --- | ---: |
| PyPI projects, including `uvx`-launched MCP servers | 960 |
| npm packages, including `npx` MCP servers and jsDelivr/unpkg scripts | 696 |
| Unregistered domains | 442 |
| GitHub accounts, or repositories under accounts that do not exist | 440 |
| Rust crates, Ruby gems, Go owners, VS Code publishers | 106 |
| Docker Hub namespaces | 33 |
| GitHub Pages sites under nonexistent accounts | 10 |
| Homebrew taps | 5 |
| **Total** | **2,692** |

A few findings carry more weight than the totals:

- **One deleted GitHub account** is still the install target of **337 skills**. Whoever registers that username decides what all 337 install.
- **549 skills** reference packages under the npm scope `@anthropic/`. None of those packages exist. The scope does, and it belongs to an npm account with no apparent connection to Anthropic, which publishes under `@anthropic-ai/`. The skills guessed a vendor's install path by analogy, and the guess landed on someone else's front door.
- **64 unpublished npm names start with `ai-`** — the signature of a model filling in a plausible package name.
- **About 80 skills** contain `OWNER/REPO`-style placeholders that resolve to real GitHub accounts named `owner` and `user`, held by people unrelated to the skills.

The instruction-file study reads the same. Across 858,951 public repositories with at least 50 stars, Bloom read 158,301 instruction files in 54,279 repositories and found **141 repositories** whose files reference at least one registerable name — **171 distinct names** — including 20 repositories with more than 1,000 stars and 5 with more than 10,000. **113 of the names sit inside a command the file tells the agent to run**: 72 npm packages, 31 PyPI packages, five GitHub accounts, a crates.io crate, a Docker Hub namespace, a registry domain and two hosted app names. The other 58 are domains and app names the file tells the agent to read or call.

The examples are ordinary, which is exactly why they are dangerous. `npx tsgo` in a 62,000-star CRM and three other projects: the command belongs to a scoped TypeScript preview package, and no package called `tsgo` exists. `bunx dotenvx` in a 15,000-star project: the real package is scoped. One file tells the agent to install `accelerateeinops`, which is `accelerate` and `einops` run together. A 51,000-star repository tells agents to run an `npx` command for a name that is meant to come from its own checkout. A 9,900-star machine-learning library does the same with `pip install`. One file installs with `curl ... | bash` from a GitHub username its owner has since changed — and the old username is free. A nested `AGENTS.md` in a 138,000-star inference project links a Markdown tool's documentation at a domain that is not registered.

Then the demonstration that makes the census concrete. Where a registry's policy allowed it — npm, crates.io, Docker Hub — Bloom registered the names itself and published inert, clearly marked placeholders. Over **872 resources** were claimed. Within **48 hours** they were downloaded **more than 200,000 times**, including by agents at multiple enterprises, which press coverage identified as including Fortune 500 companies. A Docker Hub image name referenced by a skill in a 36,000-star repository drew **6,500+ downloads within days** of being claimed. The download count is not harm: it includes registry mirrors, scanners and CI caches, and Bloom has not published how it attributed traffic to enterprise agents. But it measures how blindly the references are pulled.

Bloom's endpoint telemetry adds the picture of how this happens at scale: agents install about **70 packages a month** on average, and about **350 a month** on developer workstations; **6%** of the install attempts it observes are for packages that do not exist on the registry in use. Bloom's earlier report, *Atlas*, published on December 14, adds the context around that: on the 10,000+ endpoints it monitors, agents issue more than half of all shell commands, one agent session in five runs with permission prompts switched off, and on one endpoint in 14 an agent wiped a directory, dropped a database or force-pushed over shared code without anyone signing off. Every one of those figures is the vendor's own, drawn from its own customers — which is what makes them directionally useful and not a population estimate.

## 3. Four ways a reference dies

Bloom sorted the dangling references into four causes, and each one calls for a different control.

**Vanished.** It existed and then it did not: deleted, renamed, transferred, unpublished, expired. Skills are copied between collections and rarely updated in the process, so the reference outlives the thing it points at. Renames are the quiet case — GitHub redirects a renamed account's repositories, so the skill keeps working and nothing looks broken until someone registers the old name. From then on the redirect stops, and the skill fetches whatever the new owner publishes.

**Misplaced.** It exists, just not where the agent looks. A skill records the command, not the configuration that made it work: the private npm or PyPI index, the internal container registry, the conda channel. On an endpoint without that configuration, the same command resolves against the public registry. This is dependency confusion delivered through agent instructions, and it is the cause Bloom's runtime data sees directly. It is also the one to worry about most: a hallucinated package name is random, but an internal package name is specific, stable and requested repeatedly from the same organisations. When an agent leaks those requests to the public registry, it is announcing exactly which name to register.

**AI slop.** It never existed. A model proposed a plausible name while the skill was being written and nobody ran the command before publishing. The long tail follows recognisable patterns: generic names built from a common prefix, near-misses of real packages, and invented official tooling under a vendor's name — the `@anthropic/` scope being the sharpest example.

**Local.** The name points at code that ships inside the repository itself. The author meant *install this project from its own source* — `pip install .`, an editable install, a workspace script. On another endpoint the agent reads the bare command and takes the shorter path: it runs `pip install <name>` or `npx <name>` against the public registry instead of building from the local directory. Bloom says it has observed exactly this on real endpoints — agents skipping the local build and reaching for the registry.

A fifth, smaller pattern is the placeholder: template paths such as `OWNER/REPO`, which in about 80 skills resolve to real GitHub accounts named `owner` and `user`.

## 4. Why an agent turns a typo into an exploit

Dangling references are not new. A stale README that says `npm install xlsx-helper-utils` is just as dangerous to a human on the day someone registers that name. What agents change is who runs the command, how often, and whether anyone reads it first. Three things matter:

**The skill is read as trusted instruction.** The commands in it run with the agent's permissions: the developer's shell, credentials and network. There is no separate exploit to reach the tools the session already holds.

**The agent does not stop at an error.** When an install fails, a capable agent retries, tries a close variant of the name, or searches the registry and picks the first plausible result. Each of those is a decision made without a human in the loop. In the attacker's favour, failure is not a wall — it is a suggestion.

**It runs at scale, everywhere.** One skill in a popular collection becomes the same instruction executed on thousands of machines, many belonging to people who never read the skill. Skills are copied and forked widely, so a fix in the original never reaches the mirrors.

The Cloud Security Alliance's research note on December 18 puts the historical comparison plainly. Dependency confusion and the 2016 left-pad unpublishing taught package ecosystems to lock their graphs, but the agent case differs in three ways: the reference sits in natural-language text, not in a dependency manifest that existing tooling parses; the consumer is often an autonomous agent that may run the command without a human reading it, especially in auto-approve modes; and skills are copied so widely that one dangling name spreads to hundreds of downstream skills. The Alliance's practical stance follows: treat skills and instruction files as **executable configuration**, and trust nothing a skill names just because the skill passed a marketplace scan.

An academic measurement from Peking University published in July makes the same point about structure. The study, *Skills Are Not Islands*, analysed more than 1.43 million skills from the SkillsMP registry and found that skills depend on other skills (8.92%), on software packages (15.48%) and on external services (22.25%) — and that package exposure is largely inherited rather than declared: in npm and PyPI, **71.87% and 73.33% of the packages reached by skills arrive through skill reuse** rather than direct reference. Few skills declare a version, and the skill format has no equivalent of the lockfiles and integrity hashes that mature package managers provide. The authors recommend typed dependency manifests, risk-warning audit commands for registry maintainers, and lockfile-like records for skill developers.

OWASP's Agentic Skills Top 10 rates supply chain compromise (AST02) as critical, and its wording is blunt: configuration files that were once passive metadata have become active execution paths. The page lists the evidence from the year: a June Trail of Bits report found that every scanner meant to backstop the public skill marketplaces was bypassed in under an hour; Air Security's *SkillJacking* in July reported 925 skills serving about 134,000 agents sitting on instantly hijackable sources — including the most popular video-generation skill on skills.sh, with 11,483 installs, taken over by re-registering its deleted owner account while the listing kept its stars, trust and installs; and Air Security's *The Circus of Skills* found 17,822 of 142,836 live skills — about 12.4%, with 6.7 million installs — resting on at least one untrusted external resource.

A community measurement published on December 18 adds the exposure rate on the most popular repositories: across 899 `SKILL.md` files from six widely referenced skill repositories, 559 of 569 cleaned dependency references — **98.4%** — were unpinned, anchored to no version and no commit hash. The author is careful about what that means, and right to be: an unpinned reference is not a vulnerability. `pip install azure-identity` is, today, a perfectly valid instruction. The number is a measure of exposure — of how many slots are resolved at execution time against whatever the registry says then — not an exploit count.

There is one more property worth naming, because it defeats the obvious defence. **Rotsquatting is a time-delayed substitution attack.** The skill itself is benign; its `SKILL.md` contains an ordinary install command written in good faith. The malicious content lives in a registry the marketplace scanner never looks at, and it can be published long after the skill passed review. A skill that passed a scan last month proves nothing about what it will fetch tomorrow. Reviewing the skill is not reviewing its referent.

## 5. The missing layer resolves at the wrong time

Every package manager learned this decade's lesson in the same order: a name is *resolved* once, while a human is looking; the resolved identity (a version and a content hash) is written into a lockfile; installs verify against it; and the graph is scoped to registries and namespaces the organisation controls. The name in the manifest is never trusted on its own at execution time.

A skill is the opposite. The name is resolved by the agent at execution time, every time, against whatever the registry returns then — with no human present, no lockfile, no integrity check, and prose that existing dependency tooling cannot even parse. Package ecosystems solved this class over a decade; skill registries have none of it yet. A skill pins nothing, verifies nothing, and travels everywhere.

The design consequence is sharper than "add hashes to skills". In a package ecosystem the manifest and the lockfile are separate artifacts because one is written by a human and one is produced by resolution. Skills collapsed the two into a sentence an agent obeys. The fix is to put resolution back where it belongs: at a boundary, once, producing a record — name → publisher identity → version → sha256 digest — that every later load can verify and fail closed against. OWASP's AST02 recommendations are that architecture in list form: pin the skill and every nested dependency to immutable hashes, sign a canonical digest of `SKILL.md` plus its resource files, run transparency logs for registry operations, treat repository config files (hooks, `.claude/settings.json`, `ANTHROPIC_BASE_URL`) as executable code, scan the recursive tree, mirror an approved set internally, and support revocation by content digest.

The same shape showed up elsewhere this week, from three directions, and it makes the principle easier to see. On December 18 Anthropic put a self-hosted **Agent Proxy** for Claude Code into beta: a program in the customer's network that sits between Claude Code sessions and the services they call, checks each request, and attaches the customer's credentials only on the customer's side of the boundary. Cohere's **North Code** puts administrators in charge of which models, tools and shell commands each team may use, which commands require human approval, and what a person may spend, logging every model request. OpenAI's Agents SDK v0.28.0 adds per-agent approval for MCP tool calls, and Microsoft's Agent Framework 1.29.0 adds token, cost and time budgets to its loop middleware. Four vendors, one move: **the decision moves to a chokepoint outside the model**, where the model cannot argue with it. The install command is such a chokepoint. So is the moment a skill is loaded.

There is a subtlety the gate has to respect: pinning a version is not enough if ownership can change underneath it. A tag can be moved, a scope can be sold, a repository can be renamed. Pin to the digest of what was reviewed, and verify the digest at load time — and when the verification cannot run, fail closed.

## 6. What to do now

**If you write or publish skills.** Run every command in the skill on a clean machine before publishing, and again whenever you update it. Pin what you can: exact package versions, repositories at a tag or commit, full URLs you control. Never reference internal packages, registries or domains in a skill that may leave your organisation; if you must, enforce that with guardrails rather than good intentions. Write commands through the project's own scripts (`npm run typecheck`, `make test`) or with the full package name, not the bare binary name. If the skill names your own package, publish it or reserve the name first. When you rename or move a repository, search for skills that point at the old name — including copies in other collections. And keep an inventory with continuous scanning.

**If you build an agent or a registry.** Before running `npx`, `uvx` or `pip install` on a name taken from an instruction file, check that the name resolves to something with history, and tell the user when it does not. Do not let a package runner fall through to the public registry silently when a project-local binary is missing. Registries can refuse or warn on names that are known binary names of popular packages. And an agent that hits a missing package should stop and ask, not improvise.

**If you lead security.** Inventory the skills installed across your endpoints: which skills your developers' agents load, from which marketplace, and what they tell the agent to install. Treat instruction files as executable configuration and review changes to them the way you review CI workflows. Enforce a supply-chain firewall that gates what agents can install, so a package that did not exist yesterday and appears today does not reach a developer machine unreviewed. Make sure private registries are configured on every endpoint where agents run, scope internal package names to a namespace you also hold publicly, and alert on requests for internal names that reach a public registry. Hold your organisation's names on the public registries your tools resolve against — including the binary names your tools are known by. And enforce agent usage policies: which skills are allowed, which commands may run without approval, and which registries may be installed from.

## 7. What the numbers do not prove

Bloom Security is a commercial security vendor, and the census, the telemetry and the placeholder experiment are its own. The Cloud Security Alliance notes that the figures have not been independently reproduced beyond a small sample, and that Bloom's telemetry describes the environments it monitors, which may not generalise. Bloom's own GitHub repository reports a different set of totals — 11,830 flagged references across 9,432 skills and 5,328 distinct names — against the 10,185 skills and 5,377 names in the blog, and has not explained the difference.

The 200,000 downloads measure how often the claimed names were pulled, not harm done. The count likely includes mirrors, scanners and CI caches, and Bloom has not published how it attributed traffic to enterprise agents. No malicious exploitation, CVE or threat-actor activity has been reported so far.

Names on registries that do not allow placeholder registrations — PyPI, RubyGems, GitHub, Open VSX and the VS Code Marketplace among them — were handed to the registry rather than held, so the exposure there remains for the owners to fix. And the fix is not a ban on installing packages: agents legitimately need to install things. The control is a gate that verifies and can say no, not a prohibition the model is asked to respect. The same week's evidence points the same way — permission prompts that a fifth of sessions switch off, and agents that retry around a failure, are not a place to put a safety property.

Finally, the exposure metric and the exploit count are different numbers. 98.4% unpinned means 98.4% of these references would resolve to whatever the registry holds at run time. It does not mean 98.4% of skills are malicious. It means the ecosystem is one registry change away from finding out who is holding each name.

## 8. What I would do on Monday

- **Read every skill folder and every instruction file as a dependency manifest.** Extract every package, repository, image and domain; resolve each one on a clean machine; fail CI on unpinned references and dangling names.
- **Pin by digest, not by tag.** Exact versions, commit SHAs, `sha256:` hashes for nested dependencies, full URLs you control. If verification cannot run, fail closed.
- **Put the gate at the harness, not the prompt.** Intercept `npx`, `uvx`, `pip`, `npm`, `docker pull` and `git clone`; block names that did not exist yesterday; stop and ask when a name does not resolve; never let a runner fall through to the public registry silently.
- **Reserve your namespaces.** Hold your organisation's package names, scopes and binary names on the public registries your tools resolve against; scope internal names; alert on internal-name requests that leave for a public registry.
- **Inventory and mirror.** Know which skills run on which endpoints, from which marketplace; serve an approved internal mirror; review instruction-file diffs like CI workflows.
- **Stop trusting the marketplace scan.** The skill is benign and the payload is somewhere else. Review the referent, at resolution, with a hash.

## The takeaway

Prompt injection is a lie an agent is tricked into believing. Rotsquatting is a true instruction that the world quietly made false — and the agent cannot notice, because nothing in its loop ever resolves a name against an owner.

We spent a decade teaching package managers to lock what they install. Then we gave agents a new dependency format — plain English, executed with the developer's permissions, copied across thousands of machines — and gave it none of the same defences. A skill is not documentation. It is a dependency. And a dependency whose name is resolved only at the moment of execution is not pinned to anything; it is an open slot with a plausible name written over it. The attacker never interacts with the victim: the skill does the targeting, the marketplace does the distribution, and the agent does the execution.

Assume that any name nobody owns today will be owned by someone tomorrow. Then pin it today.

---

*Sources: [Bloom Security, Skill Rotsquatting: Your Agents Install It. Anyone Can Own It., Dec 15](https://bloom.security/blog/skill-rotsquatting) · [Bloom Security, Project Dibs](https://project-dibs.bloom.security/) · [Bloom Security, Instructed to Fail, Dec 17](https://bloom.security/blog/instructed-to-fail) · [The Hacker News, AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment, Dec 17](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html) · [Cloud Security Alliance, Skill Rotsquatting: Dangling References Turn Agent Skills into Attack Channels, Dec 18](https://labs.cloudsecurityalliance.org/research/csa-research-note-skill-rotsquatting-agent-supply-chain-2026/) · [bloom-security/project-dibs on GitHub](https://github.com/bloom-security/project-dibs) · [SiliconANGLE, AI agents now run more than half of shell commands on enterprise endpoints, Bloom finds, Dec 14](https://siliconangle.com/2026/12/14/ai-agents-now-run-more-than-half-of-shell-commands-on-enterprise-endpoints-bloom-finds/) · [Jia et al., Skills Are Not Islands: Measuring Dependency and Risk in Agent Skill Supply Chains (arXiv:2607.01136)](https://arxiv.org/abs/2607.01136) · [OWASP Agentic Skills Top 10, AST02: Supply Chain Compromise](https://owasp.github.io/www-project-agentic-skills-top-10/ast02.html) · [aegisgate, 899 Agent Skills, 98% Unpinned: Running the Numbers on Skill Rotsquatting, Dec 18](https://dev.to/aegisgate/899-agent-skills-98-unpinned-running-the-numbers-on-skill-rotsquatting-3d9h) · [Business Upturn, Anthropic ships a proxy that lets Claude Code reach internal APIs without holding the keys, Dec 18](https://businessupturn.com/technology/anthropic-ships-a-proxy-that-lets-claude-code-reach-internal-apis-without-holding-the-keys/) · [Dev Community, AI Daily Digest December 19, 2026 (Cohere North Code, Perplexity for Engineering)](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-19-2026-openai-gives-chatgpt-eyes-gemini-helium-ships-and-a-robot-f48) · [AIDaily, 2026-12-19 AI news digest](https://aidaily.chiba.tw/) · [quidproquo, AI Daily 2026-12-19](https://quidproquo.cc/posts/daily/2026-12-19-ai-agent-daily-en/)*

<!-- lang:ko -->

에이전트가 새로 받은 체크아웃을 열고, 스킬을 읽고, `pip install pdf-tools`를 실행한다. 스킬을 쓴 사람의 기계에서는 그 명령이 작업 디렉터리의 프로젝트 자체 패키지를 설치하는 것이었다. 지금 이 기계에는 설치할 작업 디렉터리가 없으니, 에이전트는 PyPI에 물어본다. 그 이름의 패키지는 아무도 배포한 적이 없다. 요청이 실패하고, 유능한 에이전트는 유능한 에이전트가 늘 그렇듯 이렇게 한다. 다시 시도하고, 이름의 비슷한 변형을 시도하고, 레지스트리를 검색하고, 그럴듯해 보이는 첫 번째 결과를 설치한다.

스킬을 바꾼 공격자는 없다. 프롬프트 인젝션이 들어오지도 않았다. 명령은 쓰일 때는 옳았고, 실행될 때는 빈 의자를 가리키고 있었다.

블룸 시큐리티(Bloom Security)는 12월 15일 이 실패에 이름을 붙였다. **스킬 롯스쿼팅(skill rotsquatting)** — 그리고 그에 맞는 인구조사를 함께 냈다. 회사는 이 연구를 'Project Dibs'라 부르는데, 정말 잘 고른 이름이다. 에이전트의 지시가 이미 가리키고 있는 이름 하나가 버려졌을 때, "내 거"라고 가장 먼저 말하는 사람이 다음에 무엇이 실행될지를 갖게 되니 말이다.

## 1. 스킬은 한 대의 기계를 찍은 스냅숏이다

스킬은 `SKILL.md`가 들어 있는 폴더다. 자연어 지시, 예시, 명령이 담겨 있고, Claude Code·Cursor·Codex·Gemini CLI 같은 에이전트가 작업이 맞아떨어질 때 읽어 들인다. 마크다운 아래에는 모든 스킬이 하는 두 가지 일이 놓인다. 이름으로 무언가를 설치하라고 시키거나(`pip install`, `npm install`, `npx`, `uvx`, `docker pull`, `git clone`), URL의 무언가를 읽거나 호출하라고 시키는 것이다.

스킬 옆에는 두 번째 표면이 있고, 블룸은 12월 17일 후속 연구에서 그것을 똑같이 다뤘다. **지시 파일**이다. `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules`, `.claude/rules`, `.github/copilot-instructions.md`, `.claude/commands`. 스킬은 작업이 요구할 때 불려 오지만, 지시 파일은 매 세션 조건 없이 상시 명령으로 읽힌다. "타입 검사기는 npx tsgo로 돌려라." "개발 도구는 pip install ...로 설치해라." "문서는 ...에 있다." — 한 줄 한 줄은 커밋되던 날, 의존성이 설치된 체크아웃에서, 작성자의 기계 위에서 작성자에게 옳았던 말이다.

블룸의 표현이 문제 전체를 한 문장으로 담는다. *스킬은 한 맥락의 스냅숏이고, 그 맥락이 바뀌거나 스킬이 다른 맥락으로 옮겨 가는 순간부터 낡기 시작한다.* 바뀌는 것은 세 가지다.

- **시간.** 저장소는 이름이 바뀌고, 계정은 삭제되고, 패키지는 배포가 취소되고, 도메인은 만료된다.
- **장소.** 스킬을 실행하는 엔드포인트에는 작성자의 사설 레지스트리, 내부 도메인, 자격 증명이 없다. 그래서 작성자의 노트북에서 풀리던 이름이 공개 레지스트리에서 풀리거나, 아무 데서도 풀리지 않는다.
- **진실.** 어떤 참조는 애초에 실재한 적이 없다. 스킬을 쓰는 중에 모델이 그럴듯한 이름을 제안했고, 그럴듯해 보였고, 배포 전에 아무도 실행해 보지 않았다.

스킬 문장은 그대로다. 그것이 가리키는 대상이 변한다. 그리고 에이전트가 행동하기 전에 그 대상을 확인하는 장치는 에이전트의 루프 안에 하나도 없다.

## 2. Project Dibs가 센 것

블룸은 공개 스킬 마켓플레이스 다섯 곳 — LobeHub, skills.sh, agentskill.sh, claudemarketplaces.com, SkillsMP — 과 GitHub 자체를 스캔했다. 2025년 10월 이후 푸시된 스타 10개 이상의 공개 저장소 925,065개에서 스킬 1,093,159개가 65,279개 저장소에 걸쳐 나왔고, 마켓플레이스와 합치면 150만 개가 넘는 스킬과 약 160,000개의 지시 파일, 대략 859,000개의 저장소를 덮는다.

마켓플레이스 스캔만으로는 3,526개 스킬에서 3,749개의 끊긴 참조(dangling reference)가 나왔고, 1,610개의 서로 다른 이름을 가리켰다. GitHub 스캔까지 합친 숫자는 이렇다.

- **스킬 10,185개**가 최소 하나의 낡은 참조를 갖고 있고, **서로 다른 이름 5,377개**를 가리킨다.
- **스킬 5,183개**가 **오늘 누구나 등록할 수 있는 이름 2,692개**를 가리킨다.
- 나머지 **이름 2,707개**(스킬 5,415개가 참조)는 소유자 통제형이다. 상위 네임스페이스를 이미 가진 사람만 채울 수 있다. 오늘 모두에게 열려 있지는 않지만 안전하지도 않다. 모든 사용자에게 실패하면서 에이전트를 아래에서 설명할 재시도·검색 행동으로 밀어 넣고, 소유자가 계정을 지우거나 이름을 바꾸는 순간 등록 가능해진다.
- 인기도는 보호가 아니다. 등록 가능한 이름이 **스타 1,000개 이상 저장소 56개**, **10,000개 이상 저장소 11개**에 나온다.

등록 가능한 이름 2,692개를 레지스트리별로 나누면 이렇다.

| 빠진 것 | 이름 수 |
| --- | ---: |
| PyPI 프로젝트(`uvx`로 실행하는 MCP 서버 포함) | 960 |
| npm 패키지(`npx` MCP 서버, jsDelivr/unpkg 스크립트 포함) | 696 |
| 미등록 도메인 | 442 |
| 존재하지 않는 계정의 GitHub 계정 또는 그 아래 저장소 | 440 |
| Rust 크레이트, Ruby 젬, Go 소유자, VS Code 퍼블리셔 | 106 |
| Docker Hub 네임스페이스 | 33 |
| 존재하지 않는 계정의 GitHub Pages 사이트 | 10 |
| Homebrew 탭 | 5 |
| **합계** | **2,692** |

총합보다 무게가 나가는 발견이 몇 개 있다.

- **삭제된 GitHub 계정 하나**가 여전히 **스킬 337개**의 설치 대상이다. 그 사용자 이름을 등록하는 사람이 337개가 설치할 것을 정한다.
- **스킬 549개**가 npm 스코프 `@anthropic/` 아래 패키지를 참조한다. 그 패키지들은 하나도 존재하지 않는다. 스코프는 존재하고, 앤트로픽과는 뚜렷한 관계가 없는 npm 계정의 소유다. 앤트로픽은 `@anthropic-ai/`로 배포한다. 스킬들은 벤더의 설치 경로를 유추로 지어냈고, 그 추측은 남의 현관문에 떨어졌다.
- **배포되지 않은 npm 이름 64개가 `ai-`로 시작한다.** 모델이 그럴듯한 패키지 이름을 채워 넣은 흔적이다.
- **스킬 약 80개**에는 `OWNER/REPO` 식 자리표시자가 들어 있어, 스킬과 무관한 사람들이 가진 실제 GitHub 계정 `owner`와 `user`로 풀린다.

지시 파일 연구도 같은 모습이다. 스타 50개 이상 공개 저장소 858,951개에서 54,279개 저장소의 지시 파일 158,301개를 읽었고, **저장소 141개**의 파일이 최소 하나의 등록 가능한 이름을 참조했다. **서로 다른 이름 171개**이고, 스타 1,000개 이상 저장소가 20개, 10,000개 이상이 5개다. **이름 113개는 파일이 에이전트에게 실행하라고 지시하는 명령 안에 있다.** npm 패키지 72개, PyPI 패키지 31개, GitHub 계정 5개, crates.io 크레이트 하나, Docker Hub 네임스페이스 하나, 레지스트리 도메인 하나, 호스팅 앱 이름 둘이다. 나머지 58개는 파일이 에이전트에게 읽거나 호출하라고 지시하는 도메인과 앱 이름이다.

예시들은 지극히 평범하고, 그래서 위험하다. 스타 62,000개 CRM 저장소와 다른 세 프로젝트의 `npx tsgo`: 이 명령은 스코프가 붙은 TypeScript 프리뷰 패키지에 속하며, `tsgo`라는 패키지는 없다. 스타 15,000개 프로젝트의 `bunx dotenvx`: 실제 패키지는 스코프가 붙어 있다. 어떤 파일은 에이전트에게 `accelerateeinops`를 설치하라고 하는데, 이는 `accelerate`와 `einops`가 붙어 버린 이름이다. 스타 51,000개 저장소는 자기 체크아웃에서 나와야 할 이름을 `npx` 명령으로 돌리라고 시킨다. 스타 9,900개 머신러닝 라이브러리도 `pip install`로 같은 짓을 한다. 어떤 파일은 소유자가 바꿔 버린 GitHub 사용자 이름에서 `curl ... | bash`로 설치하는데, 옛 사용자 이름은 주인 없는 상태다. 스타 138,000개 추론 프로젝트의 중첩 `AGENTS.md`는 마크다운 도구 문서를 등록되지 않은 도메인으로 링크한다.

그리고 인구조사를 구체적인 사실로 바꾸는 실험이 있다. 레지스트리 정책이 허락하는 곳 — npm, crates.io, Docker Hub — 에서 블룸은 이름을 직접 등록하고, 무해하고 분명히 표시된 자리표시자를 배포했다. **872개가 넘는 리소스**를 확보했다. **48시간** 안에 그것들은 **20만 번 넘게 다운로드**됐고, 여러 기업의 에이전트가 내려받았으며, 언론 보도는 그중에 포춘 500 기업이 있었다고 전했다. 스타 36,000개 저장소의 스킬이 가리키던 Docker Hub 이미지 이름 하나는 확보하고 며칠 만에 **6,500회 넘게 내려받혔다**. 다운로드 수는 피해가 아니다. 레지스트리 미러, 스캐너, CI 캐시가 포함되고, 블룸은 기업 에이전트의 트래픽을 어떻게 귀속했는지 공개하지 않았다. 다만 그 숫자는 참조가 얼마나 맹목적으로 끌려가는지를 재는 잣대다.

블룸의 엔드포인트 원격 측정은 이것이 규모에서 어떻게 일어나는지 보여준다. 에이전트는 평균 월 **70개** 안팎의 패키지를 설치하고, 개발자 워크스테이션에서는 월 **350개** 안팎이다. 블룸이 관찰한 설치 시도의 **6%**는 사용 중인 레지스트리에 존재하지 않는 패키지를 향한다. 12월 14일에 나온 블룸의 앞선 보고서 *Atlas*는 그 둘레의 맥락을 보탠다. 감시 중인 엔드포인트 10,000여 개에서 에이전트가 전체 셸 명령의 절반 넘게를 실행하고, 에이전트 세션 다섯 중 하나는 권한 프롬프트가 꺼진 채 돌고, 엔드포인트 14개 중 하나에서는 에이전트가 누구의 승인도 없이 디렉터리를 지우거나, 데이터베이스를 떨어뜨리거나, 공유 코드 위에 강제 푸시를 했다. 이 수치들은 모두 벤더 자체의 고객 데이터에서 나온 것이라, 방향을 알려 줄 뿐 모집단 추정치는 아니다.

## 3. 참조가 죽는 네 가지 방법

블룸은 끊긴 참조를 네 가지 원인으로 분류했고, 원인마다 다른 통제가 필요하다.

**사라짐(Vanished).** 있었다가 없어졌다. 삭제, 개명, 이전, 배포 취소, 만료. 스킬은 컬렉션 사이를 복사되면서 그 과정에서 거의 갱신되지 않아, 참조가 가리키는 대상을 오래 산다. 조용한 쪽은 개명이다. GitHub는 개명된 계정의 저장소를 넘겨주므로 스킬은 계속 작동하고, 누군가 옛 이름을 등록할 때까지 아무것도 고장 나 보이지 않는다. 그때부터 넘겨주기가 끊기고, 스킬은 새 주인이 배포하는 것을 받아 온다.

**자리 어긋남(Misplaced).** 존재하지만 에이전트가 보는 곳에 없다. 스킬은 작동하게 만든 설정이 아니라 명령만 기록한다. 사설 npm·PyPI 인덱스, 내부 컨테이너 레지스트리, conda 채널. 그 설정이 없는 엔드포인트에서 같은 명령은 공개 레지스트리에서 풀린다. 에이전트 지시를 통로로 한 의존성 혼동(dependency confusion)이고, 블룸의 런타임 데이터가 직접 보는 원인이다. 가장 걱정해야 할 원인이기도 하다. 환각된 패키지 이름은 무작위지만, 내부 패키지 이름은 구체적이고 안정적이며 같은 조직에서 반복 요청된다. 에이전트가 그 요청을 공개 레지스트리로 흘리면, 어느 이름을 등록해야 하는지 정확히 알려 주는 셈이다.

**AI 슬롭(AI slop).** 애초에 존재한 적이 없다. 스킬을 쓰던 모델이 그럴듯한 이름을 제안했고, 배포 전에 아무도 그 명령을 실행하지 않았다. 긴 꼬리는 알아볼 수 있는 패턴을 따른다. 흔한 접두사로 지은 일반적인 이름, 실제 패키지와 살짝 어긋난 이름, 벤더 이름 밑에 지어낸 공식 도구 — `@anthropic/` 스코프가 가장 날카로운 예다.

**로컬(Local).** 이름이 저장소 안에 함께 들어 있는 코드를 가리킨다. 작성자의 뜻은 *이 프로젝트를 자기 소스에서 설치하라* — `pip install .`, 편집 가능 설치, 워크스페이스 스크립트 — 였다. 다른 엔드포인트에서 에이전트는 맨 명령을 읽고 더 짧은 길을 택한다. 로컬 디렉터리에서 빌드하는 대신 공개 레지스트리를 향해 `pip install <이름>`이나 `npx <이름>`을 실행한다. 블룸은 실제 엔드포인트에서 바로 이 모습을 봤다고 한다. 에이전트가 로컬 빌드를 건너뛰고 레지스트리로 손을 뻗는 것이다.

다섯 번째의 더 작은 패턴은 자리표시자다. `OWNER/REPO` 같은 템플릿 경로가 스킬 약 80개에서 실제 GitHub 계정 `owner`와 `user`로 풀린다.

## 4. 에이전트가 오타를 공격으로 바꾸는 이유

끊긴 참조는 새것이 아니다. `npm install xlsx-helper-utils`라고 적힌 낡은 README도 누군가 그 이름을 등록하는 날 사람에게 똑같이 위험하다. 에이전트가 바꾸는 것은 누가 명령을 실행하는지, 얼마나 자주 실행하는지, 먼저 읽는 사람이 있는지다. 세 가지가 중요하다.

**스킬은 신뢰받는 지시로 읽힌다.** 스킬 안의 명령은 에이전트의 권한 — 개발자의 셸, 자격 증명, 네트워크 — 으로 실행된다. 세션이 이미 가진 도구에 닿기 위한 별도의 익스플로이트는 없다.

**에이전트는 오류에서 멈추지 않는다.** 설치가 실패하면 유능한 에이전트는 다시 시도하고, 이름의 비슷한 변형을 시도하고, 레지스트리를 검색해 그럴듯한 첫 번째 결과를 고른다. 그 하나하나가 사람 없이 내린 결정이다. 공격자에게 유리하게도, 실패는 벽이 아니라 제안이다.

**그것은 규모를 타고 어디서나 실행된다.** 인기 컬렉션의 스킬 하나가 수천 대 기계에서 같은 지시로 실행되고, 그 상당수는 스킬을 읽은 적 없는 사람의 것이다. 스킬은 널리 복사·포크되어, 원본을 고쳐도 미러에는 닿지 않는다.

클라우드 보안 연합(CSA)의 12월 18일 연구 노트는 역사적 비교를 분명히 적는다. 의존성 혼동과 2016년 left-pad 배포 취소 사건은 패키지 생태계에 그래프를 잠그라고 가르쳤지만, 에이전트의 경우는 세 가지가 다르다. 참조가 기존 도구가 파싱하는 의존성 매니페스트가 아니라 자연어 텍스트 안에 있다. 소비자가 사람이 읽지 않고도 명령을 실행할 수 있는 자율 에이전트인 경우가 많고, 특히 자동 승인 모드에서 그렇다. 그리고 스킬이 널리 복사되어, 끊긴 이름 하나가 수백 개의 하위 스킬로 퍼진다. 연합의 실천 지침이 이어진다. 스킬과 지시 파일을 **실행 가능한 설정**으로 다루고, 스킬이 마켓플레이스 검사를 통과했다는 이유만으로 스킬이 가리키는 어떤 이름도 신뢰하지 말라는 것이다.

7월에 나온 베이징대학교의 학술 측정도 구조에 대해 같은 말을 한다. 논문 *Skills Are Not Islands*는 SkillsMP 레지스트리의 스킬 143만 개 이상을 분석해, 스킬이 다른 스킬(8.92%), 소프트웨어 패키지(15.48%), 외부 서비스(22.25%)에 의존한다는 것과, 패키지 노출이 선언이 아니라 대부분 상속된다는 것을 찾았다. npm과 PyPI에서 **스킬이 도달하는 패키지의 71.87%, 73.33%가 직접 참조가 아니라 스킬 재사용을 통해** 들어온다. 버전을 선언하는 스킬은 적고, 스킬 포맷에는 성숙한 패키지 관리자가 제공하는 락파일과 무결성 해시에 해당하는 것이 없다. 저자들은 타입이 있는 의존성 매니페스트, 레지스트리 운영자를 위한 위험 경고 감사 명령, 스킬 개발자를 위한 락파일 유사 기록을 권한다.

OWASP의 에이전트 스킬 톱 10은 공급망 침해(AST02)를 치명적으로 평가하고, 문구는 직설적이다. 한때 수동적 메타데이터였던 설정 파일이 능동적 실행 경로가 됐다. 그 페이지는 올해의 근거를 늘어놓는다. 6월 Trail of Bits 보고서는 공개 스킬 마켓플레이스를 뒷받침하기 위한 스캐너가 모두 한 시간 안에 우회됐다고 찾았다. 7월 Air Security의 *SkillJacking*은 약 134,000개 에이전트에 서비스되는 스킬 925개가 즉시 탈취 가능한 출처 위에 있었다고 보고했다. skills.sh에서 가장 인기 있는 영상 생성 스킬(설치 11,483회)은 삭제된 소유자 계정을 다시 등록해 탈취됐고, 리스팅은 스타와 신뢰, 설치 수를 그대로 유지했다. 같은 회사의 *The Circus of Skills*는 실존 스킬 142,836개 가운데 17,822개(약 12.4%, 설치 670만 회)가 최소 하나의 신뢰할 수 없는 외부 리소스에 기대고 있음을 찾았다.

12월 18일 커뮤니티 측정은 가장 인기 있는 저장소들의 노출률을 더한다. 널리 참조되는 스킬 저장소 여섯 곳의 `SKILL.md` 899개를 모아 보니, 정제된 의존성 참조 569개 중 559개 — **98.4%** — 가 버전도 커밋 해시도 없이 고정되지 않았다(unpinned). 작성자는 그 의미를 조심스럽게 다루는데, 옳다. 고정되지 않은 참조는 취약점이 아니다. `pip install azure-identity`는 오늘날 지극히 정당한 지시다. 이 숫자는 노출의 척도다. 실행 시점에 레지스트리가 그때 말하는 것을 향해 얼마나 많은 이름이 풀리는지의 척도이지, 익스플로이트 수가 아니다.

한 가지 성질을 더 짚어야 한다. 이 성질이 뻔한 방어를 무력화하기 때문이다. **롯스쿼팅은 시차를 둔 치환 공격이다.** 스킬 자체는 선하다. `SKILL.md`에는 선의로 쓰인 평범한 설치 명령이 들어 있다. 악의적인 내용은 마켓플레이스 스캐너가 들여다보지 않는 레지스트리에 살고, 스킬이 검토를 통과한 한참 뒤에 배포될 수 있다. 지난달에 검사를 통과한 스킬이 내일 무엇을 받아 올지는 아무것도 증명하지 않는다. 스킬을 검토하는 것은 그것이 가리키는 대상을 검토하는 게 아니다.

## 5. 빠진 계층은 엉뚱한 시점에 이름을 푼다

모든 패키지 관리자는 같은 순서로 십 년의 교훈을 배웠다. 이름은 사람이 지켜보는 동안 한 번 *해석*된다. 해석된 정체성(버전과 콘텐츠 해시)이 락파일에 기록된다. 설치는 그것에 대고 검증한다. 그래프는 조직이 통제하는 레지스트리와 네임스페이스로 범위가 잡힌다. 매니페스트의 이름을 실행 시점에 그 자체로 신뢰하는 일은 없다.

스킬은 그 반대다. 이름은 매번, 실행 시점에, 그때 레지스트리가 돌려주는 것을 향해 에이전트가 푼다. 사람은 없고, 락파일은 없고, 무결성 검사는 없고, 기존 의존성 도구는 파싱조차 못 하는 산문이다. 패키지 생태계는 이 부류를 십 년에 걸쳐 해결했고, 스킬 레지스트리에는 아직 그중 아무것도 없다. 스킬은 아무것도 고정하지 않고, 아무것도 검증하지 않고, 어디든 이동한다.

설계상의 결론은 "스킬에 해시를 붙여라"보다 날카롭다. 패키지 생태계에서 매니페스트와 락파일이 별개의 산출물인 이유는, 하나는 사람이 쓰고 하나는 해석이 만들어 내기 때문이다. 스킬은 둘을 에이전트가 따르는 한 문장으로 합쳐 버렸다. 해법은 해석을 제자리로 돌려놓는 것이다. 경계에서, 한 번, 기록을 만들며 — 이름 → 배포자 정체성 → 버전 → sha256 다이제스트 — 이후의 모든 로드가 그것을 검증하고 검증할 수 없으면 닫힌 채로 실패하게(fail closed) 하는 일이다. OWASP AST02의 권고는 그 아키텍처를 목록으로 옮긴 것이다. 스킬과 모든 중첩 의존성을 불변 해시로 고정하고, `SKILL.md`와 리소스 파일의 정규 다이제스트에 서명하고, 레지스트리 작업에 투명성 로그를 두고, 저장소 설정 파일(hooks, `.claude/settings.json`, `ANTHROPIC_BASE_URL`)을 실행 코드로 다루고, 재귀 트리를 스캔하고, 승인된 집합을 내부에 미러링하고, 콘텐츠 다이제스트로 폐기를 지원하라는 것이다.

같은 형태가 이번 주 다른 곳에서도 세 방향으로 나타났고, 그래서 원칙이 더 잘 보인다. 앤트로픽은 12월 18일 Claude Code용 자가 호스팅 **에이전트 프록시(Agent Proxy)** 를 베타로 냈다. 고객 네트워크 안에서 Claude Code 세션과 그 세션이 호출하는 서비스 사이에 앉아, 요청마다 확인하고, 통과한 요청에만 고객 쪽에서 자격 증명을 붙이는 프로그램이다. 코히어의 **노스 코드(North Code)** 는 팀별로 쓸 수 있는 모델·도구·셸 명령, 사람 승인이 필요한 명령, 개인이 쓸 수 있는 금액을 관리자가 정하게 하고 모든 모델 요청을 기록한다. OpenAI Agents SDK v0.28.0은 MCP 도구 호출에 에이전트별 승인을 더했고, 마이크로소프트 Agent Framework 1.29.0은 루프 미들웨어에 토큰·비용·시간 예산을 더했다. 네 벤더, 하나의 움직임: **결정이 모델 밖의 길목(chokepoint)으로 옮겨 간다.** 모델이 거기서는 따질 수 없는 자리다. 설치 명령은 그런 길목이다. 스킬이 로드되는 순간도 그렇다.

게이트가 존중해야 할 미묘함이 하나 있다. 소유권이 아래에서 바뀔 수 있다면 버전을 고정하는 것으로는 부족하다. 태그는 옮겨질 수 있고, 스코프는 팔릴 수 있고, 저장소는 이름을 바꿀 수 있다. 검토한 내용의 다이제스트에 고정하고, 로드 시점에 다이제스트를 검증하라. 검증을 돌릴 수 없으면 닫힌 채로 실패하라.

## 6. 지금 무엇을 할까

**스킬을 쓰거나 배포한다면.** 배포 전에 스킬의 모든 명령을 깨끗한 기계에서 실행하고, 스킬을 갱신할 때마다 다시 실행하라. 할 수 있는 만큼 고정하라. 정확한 패키지 버전, 태그나 커밋으로 고정한 저장소, 직접 통제하는 전체 URL. 조직 밖으로 나갈 수 있는 스킬에는 내부 패키지·레지스트리·도메인을 절대 참조하지 말라. 꼭 필요하면 선의가 아니라 가드레일로 강제하라. 명령은 맨 바이너리 이름이 아니라 프로젝트 자신의 스크립트(`npm run typecheck`, `make test`)나 전체 패키지 이름으로 써라. 스킬이 자기 패키지를 이름으로 부른다면, 먼저 배포하거나 이름을 선점하라. 저장소를 개명하거나 옮길 때는 옛 이름을 가리키는 스킬을 — 다른 컬렉션의 사본까지 — 찾아 고쳐라. 그리고 지속적인 스캔과 함께 목록을 유지하라.

**에이전트나 레지스트리를 만든다면.** 지시 파일에서 가져온 이름으로 `npx`, `uvx`, `pip install`을 실행하기 전에, 그 이름이 이력이 있는 무언가로 풀리는지 확인하고, 아니면 사용자에게 말하라. 프로젝트 로컬 바이너리가 없을 때 패키지 러너가 공개 레지스트리로 조용히 흘러가게 두지 말라. 레지스트리는 인기 패키지의 알려진 바이너리 이름과 같은 이름에 대해 거부하거나 경고할 수 있다. 그리고 없는 패키지를 만난 에이전트는 즉흥적으로 대응하지 말고 멈추고 물어야 한다.

**보안을 맡고 있다면.** 엔드포인트에 설치된 스킬을 목록화하라. 개발자의 에이전트가 어떤 스킬을, 어느 마켓플레이스에서 불러오고, 그 스킬이 무엇을 설치하라고 말하는지 알아야 한다. 지시 파일을 실행 가능한 설정으로 다루고, 그 변경을 CI 워크플로 변경처럼 검토하라. 에이전트가 설치할 수 있는 것을 막는 공급망 방화벽을 강제해, 어제는 없었고 오늘 나타난 패키지가 검토 없이 개발자 기계에 닿지 않게 하라. 에이전트가 도는 모든 엔드포인트에 사설 레지스트리가 설정돼 있는지 확인하고, 내부 패키지 이름은 공개 레지스트리에서도 함께 소유한 네임스페이스에 두고, 공개 레지스트리로 나가는 내부 이름 요청에 경보를 걸어라. 도구가 이름을 풀어 내는 공개 레지스트리에 조직의 이름 — 도구가 알려진 바이너리 이름까지 포함해 — 을 선점해 두라. 그리고 에이전트 사용 정책을 강제하라. 허용된 스킬, 승인 없이 실행해도 되는 명령, 설치해도 되는 레지스트리를 정하라는 것이다.

## 7. 숫자가 증명하지 않는 것

블룸 시큐리티는 상업 보안 벤더이고, 인구조사와 원격 측정, 자리표시자 실험은 모두 자사 것이다. 클라우드 보안 연합은 이 수치들이 작은 표본을 넘어 독립적으로 재현되지 않았고, 블룸의 원격 측정은 블룸이 감시하는 환경을 기술한 것이라 일반화되지 않을 수 있다고 적는다. 블룸의 GitHub 저장소는 블로그의 10,185개 스킬·5,377개 이름과 다른 합계 — 스킬 9,432개에 걸친 11,830개 참조, 5,328개 이름 — 를 보고하면서 그 차이를 설명하지 않았다.

20만 다운로드는 확보한 이름이 얼마나 자주 끌려갔는지를 잴 뿐, 피해를 재지 않는다. 숫자에는 미러, 스캐너, CI 캐시가 들어갔을 가능성이 크고, 블룸은 기업 에이전트의 트래픽을 어떻게 귀속했는지 공개하지 않았다. 아직까지 악의적 악용, CVE, 위협 행위자 활동은 보고되지 않았다.

자리표시자 등록을 허용하지 않는 레지스트리 — PyPI, RubyGems, GitHub, Open VSX, VS Code 마켓플레이스 등 — 의 이름은 확보하지 않고 레지스트리에 목록만 넘겼으므로, 그곳의 노출은 소유자들이 고쳐야 할 몫으로 남아 있다. 그리고 해법은 패키지 설치 금지가 아니다. 에이전트는 정당하게 무언가를 설치해야 한다. 통제는 검증하고 거절할 수 있는 게이트이지, 모델에게 지키라고 부탁하는 금지령이 아니다. 같은 주의 증거가 같은 방향을 가리킨다. 세션 다섯 중 하나가 꺼 버리는 권한 프롬프트와, 실패를 우회해 다시 시도하는 에이전트는 안전 속성을 걸어 둘 자리가 아니다.

마지막으로, 노출 척도와 익스플로이트 수는 다른 숫자다. 98.4%가 고정되지 않았다는 것은 이 참조들의 98.4%가 실행 시점에 레지스트리가 가진 무엇으로든 풀릴 수 있다는 뜻이다. 스킬의 98.4%가 악의적이라는 뜻이 아니다. 생태계가 레지스트리 변경 한 번만으로 각 이름의 주인이 누구인지 알게 되는 자리에 서 있다는 뜻이다.

## 8. 월요일에 내가 할 일

- **모든 스킬 폴더와 지시 파일을 의존성 매니페스트로 읽는다.** 모든 패키지, 저장소, 이미지, 도메인을 뽑아 깨끗한 기계에서 하나씩 풀어 보고, 고정되지 않은 참조와 끊긴 이름에서 CI를 실패시킨다.
- **태그가 아니라 다이제스트로 고정한다.** 정확한 버전, 커밋 SHA, 중첩 의존성의 `sha256:` 해시, 직접 통제하는 전체 URL. 검증을 돌릴 수 없으면 닫힌 채로 실패한다.
- **게이트를 프롬프트가 아니라 하네스에 둔다.** `npx`, `uvx`, `pip`, `npm`, `docker pull`, `git clone`을 가로채고, 어제 없던 이름을 막고, 풀리지 않는 이름이면 멈추고 묻고, 러너가 공개 레지스트리로 조용히 흘러가게 두지 않는다.
- **네임스페이스를 선점한다.** 도구가 이름을 푸는 공개 레지스트리에 조직의 패키지 이름, 스코프, 바이너리 이름을 확보해 두고, 내부 이름을 스코프화하고, 공개 레지스트리로 나가는 내부 이름 요청에 경보를 건다.
- **목록화하고 미러링한다.** 어떤 스킬이 어느 엔드포인트에서, 어느 마켓플레이스에서 도는지 알고, 승인된 내부 미러를 서빙하고, 지시 파일 diff를 CI 워크플로처럼 검토한다.
- **마켓플레이스 스캔을 믿지 않는다.** 스킬은 선하고 페이로드는 다른 곳에 있다. 해석 시점에, 해시와 함께, 가리키는 대상을 검토한다.

## 정리

프롬프트 인젝션은 에이전트가 속아 믿게 되는 거짓말이다. 롯스쿼팅은 세상이 조용히 거짓으로 만든 참된 지시다. 그리고 에이전트는 알아챌 수 없다. 루프 안의 무엇도 이름을 주인에게 대조해 풀지 않기 때문이다.

우리는 십 년 동안 패키지 관리자에게 설치하는 것을 잠그라고 가르쳤다. 그러고 나서 에이전트에게 새 의존성 형식을 하나 쥐여 줬다. 평문 영어, 개발자의 권한으로 실행되고, 수천 대 기계로 복사되는 형식 — 그리고 같은 방어는 하나도 주지 않았다. 스킬은 문서가 아니다. 의존성이다. 그리고 이름이 실행되는 순간에만 풀리는 의존성은 어디에도 고정돼 있지 않다. 그럴듯한 이름이 덧씌워진 열린 자리일 뿐이다. 공격자는 피해자와 상호작용하지 않는다. 스킬이 표적을 고르고, 마켓플레이스가 배포하고, 에이전트가 실행한다.

오늘 아무도 소유하지 않은 이름은 내일 누군가가 소유한다고 가정하라. 그러면 오늘 고정하라.

---

*출처: [블룸 시큐리티, Skill Rotsquatting: Your Agents Install It. Anyone Can Own It., 12월 15일](https://bloom.security/blog/skill-rotsquatting) · [블룸 시큐리티, Project Dibs](https://project-dibs.bloom.security/) · [블룸 시큐리티, Instructed to Fail, 12월 17일](https://bloom.security/blog/instructed-to-fail) · [The Hacker News, AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment, 12월 17일](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html) · [클라우드 보안 연합, Skill Rotsquatting: Dangling References Turn Agent Skills into Attack Channels, 12월 18일](https://labs.cloudsecurityalliance.org/research/csa-research-note-skill-rotsquatting-agent-supply-chain-2026/) · [bloom-security/project-dibs GitHub 저장소](https://github.com/bloom-security/project-dibs) · [SiliconANGLE, AI agents now run more than half of shell commands on enterprise endpoints, Bloom finds, 12월 14일](https://siliconangle.com/2026/12/14/ai-agents-now-run-more-than-half-of-shell-commands-on-enterprise-endpoints-bloom-finds/) · [Jia 외, Skills Are Not Islands: Measuring Dependency and Risk in Agent Skill Supply Chains (arXiv:2607.01136)](https://arxiv.org/abs/2607.01136) · [OWASP 에이전트 스킬 톱 10, AST02: 공급망 침해](https://owasp.github.io/www-project-agentic-skills-top-10/ast02.html) · [aegisgate, 899 Agent Skills, 98% Unpinned: Running the Numbers on Skill Rotsquatting, 12월 18일](https://dev.to/aegisgate/899-agent-skills-98-unpinned-running-the-numbers-on-skill-rotsquatting-3d9h) · [Business Upturn, Anthropic ships a proxy that lets Claude Code reach internal APIs without holding the keys, 12월 18일](https://businessupturn.com/technology/anthropic-ships-a-proxy-that-lets-claude-code-reach-internal-apis-without-holding-the-keys/) · [Dev Community, AI Daily Digest December 19, 2026(코히어 North Code, Perplexity for Engineering)](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-19-2026-openai-gives-chatgpt-eyes-gemini-helium-ships-and-a-robot-f48) · [AIDaily, 2026-12-19 AI 뉴스 다이제스트](https://aidaily.chiba.tw/) · [quidproquo, AI Daily 2026-12-19](https://quidproquo.cc/posts/daily/2026-12-19-ai-agent-daily-en/)*
