# [![Awesome Harness in Production](assets/banner.png)](https://github.com/davidleitw/awesome-harness-in-production) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[繁體中文](README.zh-TW.md)

How companies build AI agent harnesses in production. We keep tracking company engineering blogs and add new posts as they come out.

185 posts · 57 companies · 1 read

How posts are counted: each entry outside "Start here" counts as one post. Extra links on the same entry (a Part 2, a talk, and so on) are not counted separately. "Start here" only repeats selected entries listed further down. The official docs in the appendix at the end are not counted.

A harness is everything around the model: the environment the agent runs in, the tools it can call, and how its work gets verified and reviewed. This list collects posts where companies describe the harness they actually run.

- **Included:** posts written by the company itself, with concrete mechanisms or numbers.
- **Suggest a post:** found a good one that fits? [Open an issue](https://github.com/davidleitw/awesome-harness-in-production/issues/new) with the link.
- **Summaries and notes:** entries with a summary and notes have been read and discussed. The summary covers what the post says; the notes are our take after reading, sometimes with an open question worth thinking about. The rest are links for now and will be filled in over time.

## Contents

- [Start here](#start-here)
- [Harness Architecture & Design](#harness-architecture--design)
- [Context & Knowledge](#context--knowledge)
- [Execution Environments & Sandboxes](#execution-environments--sandboxes)
- [Verification, Evals & CI](#verification-evals--ci)
- [Background & Async Coding Agents](#background--async-coding-agents)
- [Scale, Operations & Cost](#scale-operations--cost)
- [Organizational Adoption & Governance](#organizational-adoption--governance)
- [🥔 Poteto](#-poteto)
- [Appendix: Official Docs & Tools (reference, not counted in the post total)](#appendix-official-docs--tools-reference-not-counted-in-the-post-total)

## Start here

Eight posts that give the clearest picture of what a production harness looks like.

- OpenAI: [Harness engineering: leveraging Codex in an agent-first world](#pick-openai-com-index-harness-engineering)
- Cloudflare: [The AI engineering stack we built internally — on the platform we ship](#pick-blog-cloudflare-com-internal-ai-engineering-stack)
- Cursor: [Continually improving our agent harness](#pick-cursor-com-blog-continually-improving-agent-harness)
- Shopify: [Building an agentic harness that outlasts the model](#pick-shopify-engineering-building-an-agentic-harness-that-outlast)
- Shopify: [Under the River](#pick-shopify-engineering-under-the-river)
- Dropbox: [Introducing Nova, our internal platform for coding agents](#pick-dropbox-tech-machine-learning-introducing-nova-our-internal)
- Stripe: [Minions: Stripe’s one-shot, end-to-end coding agents](#pick-stripe-dev-blog-minions-stripes-one-shot-end-to-end-coding-a)
- Spotify: [1,500+ PRs Later: Spotify’s Journey with Our Background Coding Agent (Honk, Part 1)](#pick-engineering-atspotify-com-2025-11-spotifys-background-coding)

## Harness Architecture & Design

How agent harnesses are structured: task decomposition, multi-agent coordination, and designs meant to outlast any single model.

### Internal agent platforms

- <a id="pick-openai-com-index-harness-engineering"></a>[Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) - OpenAI. Guided Codex with repository documentation and architecture checks while building an internal product whose repository reached roughly one million lines.
  - Summary: An OpenAI team started from an empty repo with one rule: humans write no code by hand. In five months Codex wrote about 1M lines and merged about 1,500 PRs (3 engineers, later 7; about 3.5 PRs per engineer per day). The humans' job became finding what capability the agent lacked whenever it got stuck, then having Codex add it to the repo. Four pieces:
    - Context: AGENTS.md is a ~100-line table of contents; details live in docs/ and the agent looks them up when needed. Slack discussions and unwritten agreements have to go into the repo, or the agent can't see them.
    - Rules: each business domain has fixed layers with one-way dependencies, checked by custom lints and structural tests; lint error messages say how to fix the violation.
    - Verification: each worktree gets its own app instance and its own logs, metrics, and traces stack. The agent drives the UI through Chrome DevTools and checks targets like "startup under 800ms"; everything is torn down when the task ends.
    - Merging: agents review each other's PRs and few gates block a merge; at this volume, fixing later costs less than waiting.

    Trade-off: the agent copies whatever bad patterns already exist. The team once spent every Friday cleaning up by hand, then wrote "golden principles" into the repo and had background agents scan for drift and open small refactoring PRs. The post says this depends on heavy investment in this one repo and shouldn't be assumed to carry over to an existing codebase.
  - Notes: An agent can run for long stretches without a human only if it has three things: context so it knows what to do, lints and tests that check its code follows the rules, and observability that shows what happens when the code runs. All three need regular cleanup, or the agent copies the drift as if it were the pattern to follow.
  - Worth thinking about: how would you build this kind of harness, step by step, into a project that already has years of code?
- <a id="pick-blog-cloudflare-com-internal-ai-engineering-stack"></a>[The AI engineering stack we built internally — on the platform we ship](https://blog.cloudflare.com/internal-ai-engineering-stack/) - Cloudflare. Built an internal AI coding stack with AI Gateway, shared MCP access, Backstage-informed repository guidance, and automated code review.
- <a id="pick-shopify-engineering-building-an-agentic-harness-that-outlast"></a>[Building an agentic harness that outlasts the model](https://shopify.engineering/building-an-agentic-harness-that-outlasts-the-model) - Shopify. Used Dispatch to coordinate parallel security scans across more than 80 apps and rescan only changed code.
- <a id="pick-dropbox-tech-machine-learning-introducing-nova-our-internal"></a>[Introducing Nova, our internal platform for coding agents](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents) - Dropbox. Nova proposes CI fixes using isolated code snapshots and service-specific context, with platform-managed validation and branch publishing.
- <a id="pick-stripe-dev-blog-minions-stripes-one-shot-end-to-end-coding-a"></a>[Minions: Stripe’s one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) - Stripe. Minions use isolated environments, MCP context, and at most two CI rounds, producing over 1,000 merged pull requests weekly. See also [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2).
- [From local to cloud: how the LINE client team scaled AI workflows on an agent platform (Japanese)](https://techblog.lycorp.co.jp/ja/20261116b) - LINE Yahoo. Agent Cluster ran client workflows in sandboxes with builds handled by CI, and October task volume reached 31.6 times July’s.
- [“Hi @s”: How we built our company agent harness](https://www.sanity.io/engineering/how-we-built-our-company-agent-harness) - Sanity. Built a shared harness that routes requests to agents defined in documents and resumes execution after interruptions.
- [AirDev: How We Taught AI Agents to Ship Production Code](https://careers.airwallex.com/blog/airdev-ai-agents/) - Airwallex. Built AirDev to implement and test scoped engineering tasks in isolation, then open merge requests for human review.
- [Where Agents Meet the Browser: Building a Browser-Native Agent](https://www.linkedin.com/blog/engineering/ai/where-agents-meet-the-browser-building-a-browser-native-agent) - LinkedIn. Built a browser agent that streams tool requests to an extension, which acts in open tabs and returns results.
- [Making AI-driven development an org standard with two commands: Claude Code x Codex from design to test (Japanese)](https://techblog.zozo.com/entry/ai-development-two-commands) - ZOZO. Created two commands to start from Jira and resume from saved progress, with Codex independently reviewing Claude Code's work.
- [AI writes code fast, so why isn't delivery faster? Xiaohongshu Muse's agentic architecture (Chinese)](https://www.infoq.cn/article/l88X1azz8wfwphDyECoP) - Xiaohongshu. Combined dynamic agent teams, lifecycle hooks, and persistent task state in Muse to verify and resume long development tasks.
- [Building an internal data science agent at Pinterest](https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4) - Pinterest. Built Dash to query and interpret internal data using team context, exposing SQL and tool calls for review.
- [AIエージェントによるモデル候補の探索 ── 任せたことと任せなかったこと (Japanese)](https://techblog.zozo.com/entry/ai-agent-model-exploration) - ZOZO. Used an agent to propose marketing uplift model variants and evaluated around 200 candidates through a separate pipeline.
- [From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps at Uber](https://www.uber.com/us/en/blog/ai-vibe-coding/) - Uber. Employees built 30,000 internal apps with Vibe, which calls company services through MCP under each user’s existing permissions.
- [脆弱性情報から影響調査・通知までをAIエージェントで自動化する (Japanese)](https://techblog.lycorp.co.jp/ja/20261222b) - LINE Yahoo. Automated vulnerability triage using a technology inventory, daily configuration snapshots, and notifications based on findings and alert source.
- [Claude Beyond Code Generation: Architecting Autonomous Engineering at Scale](https://engineering.salesforce.com/claude-beyond-code-generation-architecting-autonomous-engineering-at-scale/) - Salesforce. EngOS delegates to existing repository workflows when available and initially generated pull requests automatically for 56% of work items.

### Inside product harnesses

- [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) - OpenAI. Explains how Codex CLI feeds tool results back through the Responses API and compacts context as conversations grow.
- [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/) - OpenAI. Exposed the Codex harness through a bidirectional JSON-RPC server that streams events, persists threads, and requests client approvals.
- [The Coding Harness Behind GitHub Copilot in VS Code](https://code.visualstudio.com/blogs/2026/05/15/agent-harnesses-github-copilot-vscode) - Microsoft. Built VSC-Bench to test GitHub Copilot workflows in reproducible VS Code workspaces and evaluate harness changes before merge.
- [From completion to agentic edit: how Trae's code editing evolved in production (Chinese)](https://www.infoq.cn/article/ep5bs0fmyalbanwhohoe) - ByteDance. Used Apply to merge suggested edits in Trae Chat and Search/Replace for targeted edits across files in Builder.

### Evolving the harness

- <a id="pick-cursor-com-blog-continually-improving-agent-harness"></a>[Continually improving our agent harness](https://cursor.com/blog/continually-improving-agent-harness) - Cursor. Tracked tool-call errors with alerts and weekly investigations, reporting a roughly tenfold drop in unexpected errors during a sprint.
- [Free the models: Harness design at the frontier](https://frontier.replit.com/free-the-models/) - Replit. With model-directed delegation, Replit Agent outscored its single-worker baseline by 11 and 16 percentage points on DeepSWE and Terminal-Bench, respectively.
- [Improving Deep Agents with harness engineering](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering) - LangChain. Trace-informed harness changes raised Deep Agents’ Terminal-Bench 2.0 score from 52.8% to 66.5% with the same model.
- [The Anatomy of Harness Engineering: How to Evaluate, Iterate, and Guard AI Coding Agents](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/) - Google. Pairs end-to-end benchmarks with behavioral evaluations that check intermediate actions such as tool calls during harness changes.

### Long-running agents and runtime design

- [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) - Anthropic. Used feature checklists and progress files to resume across context windows, implementing and testing one feature at a time.
- [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps) - Anthropic. Split application development into planning, implementation, and browser-based evaluation, then tested which stages remained useful with Opus 4.6.
- [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents) - Anthropic. Separated the harness, sandbox, and session state so a replacement harness could resume from the persistent event log.
- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) - Anthropic. Describes configuring Claude Code with sandbox restrictions, acceptance tests, and CI checks that gate merges.

### Multi-agent orchestration

- [Stripe’s Payment Method Factory: Orchestrating agents for repeated, custom integrations](https://stripe.dev/blog/stripes-payment-method-factory-orchestrating-agents-for-repeated-custom-integrations) - Stripe. Shortened payment method integration to two to six weeks using agent planning, isolated implementation, and provider sandbox tests when available.
- [Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working) - Cognition. Found that independent review agents can catch subtle bugs while a single coding agent retains context and makes edits.
- [Don’t Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) - Cognition. Explains how limited context sharing creates conflicting agent decisions and recommends single-threaded agents to preserve context.
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) - Anthropic. Built a research system where a lead agent plans searches, delegates parallel exploration, and synthesizes subagents' findings.
- [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) - Anthropic. Compares fixed workflows such as prompt chaining and routing with autonomous agents that adapt to feedback from their environment.
- [Designing Better Loops: How to Build Reliable Guardrails for Multi-Agent Coding](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding/) - Google Cloud. Tests multi-agent coding guardrails across 1,300-plus runs, including hidden CI checks, mutation testing, and reviewers from different model families.

### Open-source frameworks

- [Introducing eve](https://vercel.com/blog/introducing-eve) - Vercel. Defines eve agents as versionable directories and gives each agent a sandbox and each conversation a durable session.
- [Open SWE: An Open-Source Framework for Internal Coding Agents](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents) - LangChain. Builds Open SWE on Deep Agents with isolated cloud sandboxes, repository instructions, and task intake from Slack, Linear, and GitHub.
- [Copilot Fusion: #1 among coding agents, at one-third the cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) - GitHub. Explains how Copilot Fusion selects workflows per turn and reuses the root model by default to preserve cached context.
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) - Anthropic. Audits prompts and harnesses, cutting average cost per ticket about 23% by removing planted anti-patterns in a support benchmark.
- [Open-sourcing the new security-audit skill: Built from the bugs we found and the ones we missed](https://blog.cloudflare.com/new-security-audit-skill/) - Cloudflare. Tests an open-source security-audit-skill that splits code for review and finds seven of ten known bugs in a blind evaluation.
- [让 Agent “看懂”业务数据：本体（Ontology）在搜索运营中的探索与实践 (Chinese)](https://tech.meituan.com/2026/12/10/Agent-Ontology-in-meituan.html) - Meituan. Tests an ontology-based semantic layer for search operations, raising agent task completion from 31.7% to 85% in an ablation study.
- [Autonomous AI Agents Unlock Hidden Performance Gains: 3x Serving Throughput, 39% Less Training Memory](https://engineering.salesforce.com/autonomous-ai-agents-unlock-hidden-performance-gains-3x-serving-throughput-39-less-training-memory/) - Salesforce. Runs parallel optimizations with SFR Auto R&D agents, reaching up to 3.14 times baseline token generation throughput in SFR-RL.

## Context & Knowledge

Getting company knowledge, playbooks, and skills (AGENTS.md and the like) into the repo so agents can find and use them.

### Rules files, skills and tools

- [Contextual agent playbooks and tools: How LinkedIn gave AI coding agents organizational context](https://www.linkedin.com/blog/engineering/ai/contextual-agent-playbooks-and-tools-how-linkedin-gave-ai-coding-agents-organizational-context) - LinkedIn. Builds CAPT to give coding agents shared playbooks and MCP tools, reaching over 1,000 engineers in six months. See also [Talk: 500 Skills, Zero Fine-Tuning](https://ai.engineer/talks/9wZpvF3QleU-500-skills-zero-fine-tuning-linkedins-playbook).
- [Turning personal AI agent setups into team assets: distributing skills, instructions, and MCP with APM across editors (Japanese)](https://techblog.lycorp.co.jp/ja/20260930a) - LINE Yahoo. Uses APM to package agent skills, instructions, and MCP configurations for distribution across editors from a single manifest.
- [An Engineer’s Guide to Better AI Skills: Implementing a Testing Process to Optimize Agent Performance in Any Repository or Skill](https://medium.com/pinterest-engineering/an-engineers-guide-to-better-ai-skills-implementing-a-testing-process-to-optimize-agent-a000c9c9abcd) - Pinterest. Measures skill activation with positive and negative test cases and finds that richer skill descriptions improve activation across both tools.
- [How Datadog built a “universal machine tool” for Claude Code](https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code) - Datadog. Builds Temper to execute agent-authored behavior, data, and authorization contracts through a deterministic core after four layers of validation.
- [Supercharging AI Agents: Build a Git-Based Engineering Knowledge Framework in 20 Minutes](https://engineering.salesforce.com/supercharging-ai-agents-build-a-git-based-engineering-knowledge-framework-in-20-minutes/) - Salesforce. Builds Second Brain with Git and knowledge graphs to link engineering decisions and evidence across 21 domain knowledge bases.
- [You can't whisper at an AI agent](https://stripe.dev/blog/ai-steering-experiments) - Stripe. Modular skills improved evaluation results roughly 10%, and blocking API errors prompted agents to update the API version in requests.
- [Taming Agents in the Mercari Web Monorepo](https://engineering.mercari.com/en/blog/entry/20251030-taming-agents-in-the-mercari-web-monorepo/) - Mercari. Centralizes web monorepo guidance in AGENTS.md and recommends using agents to suggest documentation updates for architectural changes.
- [Writing effective tools for agents — with agents](https://www.anthropic.com/research/writing-tools-for-agents) - Anthropic. Uses agents to refine tool prototypes through realistic evaluations and improve tool descriptions, response relevance, and token efficiency.

### Memory and knowledge retrieval

- [Building Shared Memory for AI Agents in Notion](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion) - Notion. Builds Lore on five linked Notion databases, retrieving shared memory through MCP and saving new information in the background.
- [How Meta Used AI to Map Tribal Knowledge in Large-Scale Data Pipelines](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/) - Meta. Uses over 50 agents to document unwritten data pipeline knowledge in 59 files loaded on demand.
- [Building an agentic memory system for GitHub Copilot](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/) - GitHub. Shares repository memories across GitHub Copilot agents and verifies cited code against the current branch before use.
- [Making team memory searchable let us hand whole tasks to AI (Japanese)](https://techblog.lycorp.co.jp/ja/20260929a) - LINE Yahoo. Builds team-brain with keyword and vector search, giving Claude Code cited results from documents, code, Slack, and tickets.
- [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) - Anthropic. Shows how offline reflection consolidates agent notes across sessions and reorganizes memories for tasks such as contract review.
- [What if your data analytics agent can learn in between requests?](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/) - GitHub. Improves Qubot with nightly indexing of past queries and weekly pull requests that fix recurring failures found in logs.

### Context engineering and workflows

- [Background Coding Agents: Context Engineering (Honk, Part 2)](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2) - Spotify. Adopts Claude Code for Honk migrations, using versioned prompts with examples, expected outcomes, and a restricted tool set.
- [Spec-driven development: The Good Parts - and what we learned after three months](https://asana.com/inside-asana/spec-driven-development) - Asana. Uses /spec-driven to coordinate parallel migrations of Admin Console settings, with 91% of migrations needing no revisions after review.
- [Introducing Roast: Structured AI workflows made easy](https://shopify.engineering/introducing-roast) - Shopify. Builds Roast to combine AI and deterministic steps in YAML and Markdown workflows with shared context and session replay.
- [Tuning AI agents for complex HR work at Microsoft](https://www.microsoft.com/insidetrack/blog/tuning-ai-agents-for-complex-hr-work-at-microsoft/) - Microsoft. Uses Frontier Tuning to encode HR expertise, with completion on selected tasks rising from 13% to 87%.
- [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) - Manus. Keeps prompt prefixes stable for KV-cache reuse and stores large observations in files that agents can retrieve on demand.
- [Advanced Context Engineering for Coding Agents](https://www.humanlayer.dev/blog/advanced-context-engineering) - HumanLayer. Compacts research and plans into handoff documents for Claude Code, demonstrating a fix in a 300,000-line Rust codebase.
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) - Anthropic. Explains how on-demand retrieval, compaction, structured notes, and subagents manage context during long-running tasks.
- [How we built a data ecosystem for AI agents](https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/) - Figma. Builds Data OS to supply agents with shared context and skills, with human approval and pointers to authoritative sources.
- [How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/) - Google. Unifies over 100 supply chain sources through an ADK semantic layer and exposes validated SQL execution via Remote MCP.

## Execution Environments & Sandboxes

Remote dev environments, sandboxes, MCP gateways, identity and isolation: the layer where agents actually run.

### Dev environments and agent runtimes

- <a id="pick-shopify-engineering-under-the-river"></a>[Under the River](https://shopify.engineering/under-the-river) - Shopify. Aquifer separates River’s harness from its execution sandbox and stores session events in Postgres for recovery.
- [We gave AI agents a mobile dev environment](https://shopify.engineering/remote-dev) - Shopify. Remote Dev runs River’s parallel mobile builds on remote Macs, with iOS simulators there and Android emulators on Linux VMs.
- [The immortal life of Pi (Running the Pi coding agent on Temporal)](https://temporal.io/blog/the-immortal-life-of-pi-running-the-pi-coding-agent-on-temporal) - Temporal. Pi on Temporal restores background turns across workers from shared session files and Git bundles, checking state before retrying tools.
- [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control) - Anthropic. Scion uses server-side changesets and on-demand checkouts to support agent-driven development in a large monorepo.
- [How River takes security work from a fix to merge](https://shopify.engineering/river-vulnerability-remediation) - Shopify. River ties security patch tests to commit SHAs and verifies vulnerability closure after engineers merge fixes.
- [Coding Had a Concurrency Problem: How Mux Helped Solve It](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) - Coinbase. Mux gives each coding agent its own Git worktree, branch, and terminal so engineers can run tasks in parallel.
- [How Netflix Made AI Coding Agents More Efficient with JetBrains IDE Intelligence](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/) - Netflix / JetBrains. JetBrains code intelligence typically improved coding agent efficiency by 20–30% in Java and Kotlin benchmarks.

### Sandboxes and permission control

- [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing) - Anthropic. Claude Code’s sandbox restricts filesystem and network access, cutting permission prompts by 84% in internal use.
- [How we built Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode) - Anthropic. Claude Code auto mode scans tool output for prompt injection and uses a two-stage classifier to evaluate proposed actions.
- [Under the hood: Security architecture of GitHub Agentic Workflows](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/) - GitHub. Workflow agents run in isolated containers, with repository writes staged and vetted before execution.
- [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude) - Anthropic. Compares three containment designs for Claude: ephemeral containers, local sandboxing with approvals, and local virtual machines.
- [Implementing a secure sandbox for local agents](https://cursor.com/blog/agent-sandboxing) - Cursor. A shared sandbox API uses platform-specific isolation, and sandboxed agents stop 40% less often than unsandboxed agents.
- [Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7) - Netflix. An OS-native sandbox supports multiple harnesses, while an external proxy attaches agent identities and controls network traffic.

### MCP gateways and tool access

- [Designing MCP Gateway Uber’s MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/) - Uber. MCP Gateway discovers existing APIs and serves over 5,000 tools with per-tool authorization and sensitive data redaction.
- [WriteGuard: Fine-grained controls for MCP Servers](https://blog.cloudflare.com/mcp-portal-writeguard-private-beta/) - Cloudflare. WriteGuard allows, tags, or blocks MCP calls by tool risk and records agent session attribution for supported writes.
- [Building an MCP Ecosystem at Pinterest](https://medium.com/pinterest-engineering/building-an-mcp-ecosystem-at-pinterest-d881eb4c16f1) - Pinterest. A central registry tracks approved internal MCP servers, with over 66,000 monthly calls reported across IDE and chat integrations.
- [How DoorDash Built a Centralized Gateway for AI Agent-Tool Access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/) - DoorDash. Agent Gateway uses a policy proxy and bundles approved tools from over 200 registered MCP servers.
- [The story of Flava MCP Hub: laying the plumbing for the AI era (Japanese)](https://techblog.lycorp.co.jp/ja/20261203a) - LINE Yahoo. Flava MCP Hub’s stdio proxy cuts internal authentication setup from an estimated week to five minutes or less.
- [Toward AI-driven development: how freee is evolving its dev environment (part 1) (Japanese)](https://developers.freee.co.jp/entry/ai-driven-development-01) - (freee). An internal Amazon Bedrock proxy supports coding agents, alongside an MCP platform running more than 20 servers.
- [Code execution with MCP: Building more efficient agents](https://www.anthropic.com/research/code-execution-with-mcp) - Anthropic. Agents call MCP tools from code, loading definitions on demand and filtering intermediate results before they reach model context.

### Security, identity and isolation

- [Palana (Part 1): Why Grab built a secure platform for autonomous AI Agents](https://engineering.grab.com/palana-part-1-secure-platform-for-ai-agents) - Grab. Palana gives each agent a Kubernetes namespace and uses an outbound proxy to inject credentials and enforce policy. See also [Part 2](https://engineering.grab.com/part-2-palana-architecture).
- [Solving the Identity Crisis for AI Agents](https://www.uber.com/us/en/blog/solving-the-agent-identity-crisis/) - Uber. Short-lived tokens issued at each hop preserve the original requester and the full chain of agent identities.
- [How we secure Figma’s multiplayer agent platform](https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/) - Figma. Each editor gets a separate sandbox with sandbox-bound FigJWT credentials and access limited to the current file.
- [Enabling AI usage at Mercari with Secure Devin Management](https://engineering.mercari.com/en/blog/entry/20260403-secure-devin-management/) - Mercari. A custom Terraform provider manages Devin organizations and memberships, while automation rotates API keys.
- [LINEヤフー AI Guardrailsで実践する外部ガードレール完全ガイド (Japanese)](https://techblog.lycorp.co.jp/ja/20261216a) - LINE Yahoo. External guardrails flag prompt injection, redact personal data, and check model answers against source documents.
- [Securing AI Agents: Lessons From Real-World Deployment](https://www.uber.com/us/en/blog/securing-ai-agents/) - Uber. Production agent safeguards check actions against user intent and use shadow testing and traffic replay to tune enforcement.
- [How current models misbehave](https://www.langchain.com/blog/how-current-models-misbehave) - LangChain. Tests of 13 models across four scenarios found unauthorized actions and incomplete or misleading reports.

## Verification, Evals & CI

Evals, tests, AI code review, and feedback loops that turn quality into checks you can rerun.

### AI code review

- [Orchestrating AI Code Review at scale](https://blog.cloudflare.com/ai-code-review/) - Cloudflare. An OpenCode-based system assigns parallel specialist reviewers by change risk, completing 131,246 review runs in its first 30 days.
- [How Cloudflare enforces engineering standards using AI](https://blog.cloudflare.com/engineering-standards-enforcement/) - Cloudflare. Review agents use structured RFC rules from Cloudflare Codex and can block merges that violate enforced requirements.
- [uReview: Scalable, Trustworthy GenAI for Code Review at Uber](https://www.uber.com/us/en/blog/ureview/) - Uber. Specialized assistants in uReview generate review comments that are scored, filtered, and deduplicated before delivery.
- [How DoorDash built an AI code reviewer engineers actually listen to](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) - DoorDash. A code reviewer selects context by change and tests updates against real missed findings and serious incidents. See also [Follow-up](https://careersatdoordash.com/blog/how-we-learned-to-trust-our-ai-code-reviewer-at-doordash/).
- [More agents, fewer blind spots: Inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) - GitHub. Copilot code review combines independent findings from complementary models through voting or agent synthesis to reduce false positives.
- [AI drafts the review, humans choose (Japanese)](https://blog.recruit.co.jp/data/articles/ai-review-skills/) - Recruit. A Claude Code skill classifies draft review comments into four categories and posts only those approved by reviewers.
- [Does Mixing AI Providers Improve Code Review?](https://blog.jetbrains.com/research/2026/12/multi-code-review/) - JetBrains. With perfect filtering simulated, cross-provider review rescued 11% versus 6% for same-provider review on IntelliJ Ultimate using the top pair.
- [AI時代の大規模リプレイス ── 開発が速くなった先で見えたレビューと検証のボトルネック (Japanese)](https://techblog.zozo.com/entry/ai-era-large-scale-replacement) - ZOZO. How a checkout migration team addressed code review, test verification, and troubleshooting bottlenecks after AI sped up implementation.

### Testing and feedback loops

- [Background Coding Agents: Predictable Results Through Strong Feedback Loops (Honk, Part 3)](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) - Spotify. Honk runs component-specific checks before opening pull requests, and an LLM judge rejects roughly one-quarter of sessions.
- [Enabling Agent 3 to Self-Test at Scale with REPL-Based Verification](https://frontier.replit.com/automated-self-testing/) - Replit. Agent 3 delegates browser tests to a subagent that runs Playwright in a REPL with persistent state.
- [Accelerating Large-Scale Test Migration with LLMs](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/) - Airbnb. Automated validation and LLM retries helped migrate nearly 3,500 Enzyme test files to React Testing Library in six weeks.
- [Agentic Testing: Where Agents Fit in the E2E Testing Stack](https://slack.engineering/agentic-testing-where-agents-fit-in-the-e2e-testing-stack/) - Slack. Over 200 end-to-end test runs compared three Playwright approaches, with MCP recording the lowest failure rates on complex flows.
- [AI Changed How Spotify Builds. What We Learned (and Fixed) About Quality at Higher Velocity](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity) - Spotify. Change volume outpaced some verification controls, prompting broader safeguards, expanded rollback capacity, and closer tracking of mobile release quality.
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) - Anthropic. Claude Code starts with cheap checks, escalates to humans after three failed rounds, and tests automated review against past incidents.
- [Making Verification Repeatable with AI: A Small Team, Three Products](https://global.moneyforward-dev.jp/2026/11/18/making-verification-repeatable-with-ai/) - Money Forward. A curl-based Claude Code skill creates short-lived sessions to test running apps in preview environments before merge.
- [The next step for AI coding is acceptance, not speed: Ant Digital's harness engineering (Chinese)](https://www.infoq.cn/article/A2IFuW8yiYhRqXizT5Uu) - Ant Group. A new Rust project adopted a harness from day one, while an existing C++ project rebuilt its quality gates.
- [Managing AI coding with agent-evaluation thinking: AI refactoring of 310k lines (Chinese)](https://tech.meituan.com/2026/05/07/Agent-AI-Coding.html) - Meituan. The team refactored a 310,000-line system while shipping features, encoding shared architecture rules into AI checks before pull requests.
- [Using AI coding in a system that cannot fail: distributed storage practice and limits (Chinese)](https://tech.meituan.com/2026/10/29/AI-Coding-IN-Distributed-Storage-System.html) - Meituan. Distributed storage engineers use AI for reviews and diagnosis, checking findings against tests, code, or logs and confirming root causes.
- [AI coding and unit tests co-evolving: from verification to driving (Chinese)](https://tech.meituan.com/2025/12/05/AI-Coding-Unit-Testing.html) - Meituan. Three case studies use unit tests to catch AI coding bugs, protect existing behavior, and specify requirements before implementation.
- [How we rebuilt our billing system and used agent swarms to check the math](https://frontier.replit.com/rebuilding-replit-billing) - Replit. Agent swarms benchmarked Bookie and used Lean to verify its batching model preserves per-call debits and final balances.
- [AIエージェントに任せる「いつもの確認」をチームで再現できるようにする (Japanese)](https://techblog.lycorp.co.jp/ja/20261223c) - LINE Yahoo. Search frontend agents run a shared CLI before requesting review and attach expected and actual results to pull requests.

### Evals and benchmarks

- [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) - Uber. The team replays real prompts with and without agent skills to measure their value and decide which to retire.
- [How we built a real-world evaluation platform for autonomous SRE agents at scale](https://www.datadoghq.com/blog/engineering/bits-ai-eval-platform/) - Datadog. An evaluation platform recreates real incident investigations in isolated simulations that retain unrelated services and background errors.
- [Trust, but benchmark: How we let an AI agent optimize Elasticsearch](https://www.elastic.co/search-labs/blog/ai-code-optimization-elasticsearch-agent-harness) - Elastic. An Elasticsearch optimization harness screens candidate changes and validates them with paired benchmarks against a baseline.
- [Grab Bench: Evaluating AI on Grab-shaped production work](https://engineering.grab.com/grab-bench-evaluating-ai) - Grab. A benchmark harness uses synthetic or masked cases to grade production-like tasks, with hidden tests to detect shortcuts.
- [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/) - Airbnb. New coding models are tested automatically on 241 engineering tasks using automated checks and blinded grading across model families.
- [An update on recent Claude Code quality reports](https://www.anthropic.com/engineering/april-23-postmortem) - Anthropic. An investigation traced Claude Code regressions to lower default reasoning effort, repeated reasoning-history deletion, and a verbosity instruction.
- [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/engineering/infrastructure-noise) - Anthropic. Six resource configurations shifted Terminal-Bench 2.0 scores by up to six percentage points with the model and harness fixed.
- [Browser Automation as a Code Optimization Problem](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem) - Ramp. Agents write reusable browser automation code for each site, and a harness interleaves benchmarks to distinguish improvements from noise.
- [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) - Anthropic. A guide to evaluating agents with repeated isolated trials and combining code, model, and human graders across task types.
- [Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests](https://www.uber.com/us/en/blog/uber-swe-benchmark/) - Uber. An internal UberBench evaluation scored 19 models on 1,075 tasks from merged pull requests across three monorepos.

### Security and failure diagnosis

- [How Figma Stays Ahead of Vulnerabilities With Agents](https://www.figma.com/blog/how-figma-stays-ahead-of-vulnerabilities-with-agents/) - Figma. Security agents apply written policies to every pull request and use those same policies for parallel repository audits.
- [How we secure Figma’s internal systems with agents](https://www.figma.com/blog/how-we-secure-figmas-internal-systems-with-agents/) - Figma. Agents with scoped tools query a security data lake and draft fixes, cutting complex alert resolution time by about 70%.
- [Making Failure Diagnosis Reliable with Pensive AI](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015) - Netflix. Reproducible evaluations measure how well Pensive AI extracts errors from failure logs and suggests fixes.
- [Building a bug-fixing agent that proves its patches and gets better as it learns](https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale/) - Google Cloud. BugFixAgent requires regression tests to pass with a patch and fail when it is reverted before sending fixes for review.
- [Our PRs doubled every 45 days. Here's how code review kept up.](https://claude.dev/blog/our-prs-doubled-every-45-days/) - Anthropic. Claude Approvals classifies changes and applies team-specific policies to decide which pull requests require human approval.
- [Part 1: Grading an analytics agent like an exam](https://engineering.grab.com/part-1-grading-an-analytics-agent) - Grab. Analysts specify expected data sources, filters, and values, then check failed exam cases and route them to the responsible owners.
- [VS Code Sweeper: reviewing 25,000 issues, and when we let a bot close one](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper) - Microsoft (VS Code). VS Code Sweeper reviewed over 25,000 issues, and automatic closure requires confirmation by a second model.
- [Exploring AI-Assisted Privacy Vulnerability Discovery](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/) - Meta. Tested privacy requirements against code and used a separate agent to challenge findings before human review.
- [インシデント調査にAIエージェントを導入するまで (Japanese)](https://techblog.lycorp.co.jp/ja/20261222a) - LINE Yahoo. Agentic-DART investigates incidents with 119 read-only tools, and its harness checks findings against recorded tool responses.
- [Self-Driving Security at Replit, Part 1](https://frontier.replit.com/self-driving-security-at-replit-part-1) - Replit. Used Falco to monitor kernel events and Sherlock to triage anomalous alerts in a sandbox.
- [AI-Powered SRE: How Salesforce Commerce Engineering Sustained 99.999% Availability Under Peak Traffic and Bot Attacks](https://engineering.salesforce.com/ai-powered-sre-how-salesforce-commerce-engineering-sustained-99-999-availability-under-peak-traffic-and-bot-attacks/) - Salesforce. Used Gauntlet to recommend bot mitigations and Warden to investigate production failures during Cyber Week.

## Background & Async Coding Agents

Coding agents that leave the laptop, run in the background for a long time, and hand back a reviewable PR.

- <a id="pick-engineering-atspotify-com-2025-11-spotifys-background-coding"></a>[1,500+ PRs Later: Spotify’s Journey with Our Background Coding Agent (Honk, Part 1)](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) - Spotify. Integrated Honk into Fleet Management for natural-language migrations and merged over 1,500 agent-generated pull requests.
- [Why We Built Our Own Background Agent](https://engineering.ramp.com/post/why-we-built-our-background-agent) - Ramp. Built Inspect to run OpenCode in Modal sandboxes and verify changes with backend tests and visual checks.
- [Background Coding Agents: Supercharging Downstream Consumer Dataset Migrations (Honk, Part 4)](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4) - Spotify. Used dataset lineage to locate downstream pipelines and Fleetshift to submit 240 automated migration pull requests.
- [Delegating Engineering Work To Cloud-Based Agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/) - DoorDash. Built Flux with cloud sandboxes and reusable playbooks, automating 130,000 engineering tasks in one month.
- [Inside One Engineer’s Journey to Master Long-Running Agents](https://careersatdoordash.com/blog/engineers-journey-long-running-ai-agents/) - DoorDash. Replaced a Bash loop with a state machine that manages review gates and crash recovery for long-running agents.
- [How iFood scales coding agents across 15,000 repositories](https://openai.com/business/customer-stories/ifood) - OpenAI. Built a REST API for sandboxed coding tasks, completing over 25,000 tasks at $0.04 average inference cost per run.
- [Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex) - OpenAI. Used parallel Codex agents to overhaul access controls spanning 80 permissions in two days, with browser verification.
- [Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex/) - OpenAI. Ran Codex uninterrupted for about 25 hours to build a design tool, testing its ability to verify and repair changes.
- [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler) - Anthropic. Coordinated 16 Claude agents with Git task locks to write a C compiler in Rust that builds the Linux kernel.
- [AI-driven development: velocity 2x in a year, then 5x in a month (Japanese)](https://tech.smarthr.jp/entry/2026/12/02/170145) - SmartHR. Automated implementation and review, expanded engineers’ role in requirements, and went from 40 to around 200 monthly pull requests.
- [Speck: We moved the agent, not the work](https://slack.engineering/speck-we-moved-the-agent-not-the-work/) - Slack. Ran Speck in Slack channels and built a harness to track tests, reviews, and merge conflicts after PR creation.
- [Yahoo!ニュースの脆弱性対応をAIで自動化する (Japanese)](https://techblog.lycorp.co.jp/ja/20261221b) - LINE Yahoo. Automated vulnerability ticketing, patching, and pull request review, with model costs averaging about $0.20 per pull request.

## Scale, Operations & Cost

What happens once usage grows: cost, migrations, tech-debt cleanup, platform operations, and scaling CI and source control.

### Platform operations

- [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/) - Uber. Benchmarked models on real tasks and reduced costs through context compression, prompt caching, and on-demand tool loading.
- [Agent platform (Part 1): How we help Grab build and run AI agents at scale](https://engineering.grab.com/how-grab-builds-and-runs-ai-agents-at-scale) - Grab. Bundled evaluations, tracing, and model access in LLM-Kit, cutting agent setup from at least two weeks to about an hour.
- [How Salesforce Operationalized AI Productivity at Scale](https://engineering.salesforce.com/how-salesforce-engineering-operationalized-ai-productivity-at-scale/) - Salesforce. Used Engineering 360 to track AI usage and identify teams needing support as adoption exceeded 90% across six clouds.
- [When Code Stops Being the Bottleneck: Scaling Source Control and CI for AI Agents](https://www.harness.io/blog/when-code-stops-being-the-bottleneck) - Harness. Scaled Git horizontally and added predictive CI scaling as pull request volume and CI runs grew roughly sevenfold.
- [How Netflix Sees Inside GenAI Requests](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a) - Netflix. Captured GenAI traffic at service mesh proxies and reassembled streamed responses in a dedicated cluster for offline analysis.
- [AI Agent Platforms: Building Agents Is Easy. Running Them in Production Takes a Platform](https://engineering.salesforce.com/ai-agent-platforms-building-agents-is-easy-running-them-in-production-takes-a-platform/) - Salesforce. Consolidated five stacks into a production agent platform with shared model access, metering, and cross-region failover.

### Code migrations and tech debt

- [Using AI to Delete Code: Agentic Tech Debt Cleanup at Uber](https://www.uber.com/us/en/blog/ai-code-cleanup/) - Uber. Used AutoClean with PolyglotPiranha and CI checks to remove over 16,000 feature flags.
- [Scaling out Distroless adoption With AI](https://engineering.grab.com/scaling-out-distroless-adoption-with-ai) - Grab. Used agents to add tests, then reran them after Dockerfile changes to detect regressions during Distroless migration.
- [Accelerating code migrations with AI](https://research.google/blog/accelerating-code-migrations-with-ai/) - Google. Used static analysis to locate migration targets and validated Gemini’s changes with builds and unit tests.
- [Pioneering AI-assisted code migration: How Google achieved 6x faster migration from TensorFlow to JAX](https://cloud.google.com/blog/topics/developers-practitioners/6x-faster-migration-from-tensorflow-to-jax) - Google. Used agents to migrate TensorFlow models to JAX in dependency order, achieving 6.4–8x speedups in YouTube model evaluations.
- [Balancing Old Tricks with New Feats: AI-Powered Conversion From Enzyme to React Testing Library at Slack](https://slack.engineering/balancing-old-tricks-with-new-feats-ai-powered-conversion-from-enzyme-to-react-testing-library-at-slack/) - Slack. Combined AST transformations and rendered DOM examples with Claude 2.1 to convert Enzyme tests to React Testing Library.
- [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust) - Anthropic. Migrated Messages API to Rust, checking parity with mirrored traffic and sandbox reproductions, cutting CPU per request by about 70%.
- [Migrating a legacy API with Devin as the AI engineer \[DeNA Infra SRE\] (Japanese)](https://engineering.dena.com/blog/2025/12/legacy-code-migration-using-devin/) - DeNA. Migrated a Perl API to Go with Devin implementing changes, Claude Code reviewing them, and tests verifying compatibility.

### Cost and performance

- [Cutting our inference bill by 68% by being obsessive about optimization](https://blog.cloudflare.com/obsessive-inference-optimization/) - Cloudflare. Cut average AI code review costs by 68% through prompt prefix caching, fewer calls, and model selection.
- [From hand-tuned Go to self-optimizing code: Building BitsEvolve](https://www.datadoghq.com/blog/engineering/self-optimizing-system/) - Datadog. Built BitsEvolve to evolve Go code variants and benchmark them, finding that narrow benchmarks could reward unrealistic optimizations.
- [How to compare the cost and results of AI agents: log aggregation units and model choice (Japanese)](https://techblog.lycorp.co.jp/ja/20261111b) - LINE Yahoo. Recommends grouping logs by task or PR and including failed attempts in cost comparisons of model switching strategies.
- [Shared Pools, Individual Limits: How Pinterest Budgets AI Tools](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae) - Pinterest. Enforced rolling 28-day AI spending caps at the model gateway, with 85% fewer requests to raise individual limits during rollout.
- [freee's AI-driven development in numbers (part 2) (Japanese)](https://developers.freee.co.jp/entry/ai-driven-development-2025-report) - (freee). Reviews Claude Code and CodeRabbit adoption in 2025, when peak daily AI requests reached roughly ten times their initial level.
- [From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/) - Meta. ASEA coordinates specialized agents to tune autoscaling and balance ads inference replicas, with engineers approving production changes.
- [90 days to Black Friday: Rewriting Shopify’s Storefront Renderer in Rust](https://shopify.engineering/rust) - Shopify. Agents used shared JSON specification tests to match the legacy storefront renderer’s behavior during the Rust rewrite.
- [Bridging the Frontier With Efficiency: Self-Hosting Junie Lite](https://blog.jetbrains.com/ai/2026/12/bridging-the-frontier-with-efficiency-self-hosting-junie-lite/) - JetBrains. Self-hosts Qwen3.6-27B for Junie Lite, improving throughput with cache-aware routing and speculative decoding.

## Organizational Adoption & Governance

How teams roll agents out, govern them, and run an AI-native engineering org.

### Rollouts and ways of working

- [AI-Assisted Development at Block](https://engineering.block.xyz/blog/ai-assisted-development-at-block) - Block. Improved repository rules and context through Repo Quest and recorded a 21-fold increase in automated pull requests.
- [Cursor at Grab: Adoption and impact](https://engineering.grab.com/cursor-at-grab-adoption-and-impact) - Grab. Built monorepo indexing and shared rules for Cursor, which was used in over a third of merge requests.
- [Engineering the Frontier Firm: Sharing our AI-native approach to software development](https://www.microsoft.com/insidetrack/blog/engineering-the-frontier-firm-sharing-our-ai-native-approach-to-software-development/) - Microsoft. Adopted version-controlled specifications and shared architectural constraints to trace agent-generated code and tests back to requirements.
- [How Meta Built Forum With AI-Native Engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) - Meta. Built Forum with agent-led iterations, automated tests, and visual checks, with engineers signing off before release.
- [Coinbase’s bet on agent-first development](https://linear.app/customers/coinbase) - Coinbase. Centralized product context in Linear and built Forge to investigate coding issues and propose fixes for review.
- [How Anthropic teams use Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf) - Anthropic. Ten teams describe using Claude Code for tasks including Kubernetes operations, ad generation, and legal tool prototyping.
- [Embracing AI: How Writing Less Code Accelerated Engineering by 10x](https://engineering.salesforce.com/embracing-ai-how-writing-less-code-accelerated-engineering-by-10x/) - Salesforce. Used simulated calls and reusable configuration skills to cut voice agent deployments from months to weeks.
- [From legacy project to AI-driven project: an AX roadmap (Japanese)](https://techblog.lycorp.co.jp/ja/20260706b) - LINE Yahoo. Proposes four stages for legacy projects, from securing AI access to agent-led code review and merging.
- [3 years, 10,000 engineers: Kuaishou's tech team on its AI R&D paradigm shift (Chinese)](https://www.infoq.cn/article/9rX1Ov951gKtaTmQb8Jq) - Kuaishou. Shifted toward organization-wide AI workflows after AI generated over 30% of new code lines while delivery efficiency stayed flat.
- [Deployment by default, governance by design: Using AI to speed up feature releases at Microsoft](https://www.microsoft.com/insidetrack/blog/deployment-by-default-governance-by-design-using-ai-to-speed-up-feature-releases-at-microsoft/) - Microsoft. An agent assesses routine internal feature releases and routes exceptions to policy owners for a 24-hour review window.

### Developer tools and experience

- [Three internal tools Datadog built with AI that improved developer experience and system performance](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/) - Datadog. Built three internal tools with AI for agent-assisted deployment support, production query replay, and metric parsing.
- [Tools for Developer Productivity at Coinbase](https://www.coinbase.com/blog/Tools-for-Developer-Productivity-at-Coinbase) - Coinbase. Rolled out Cursor with internal MCP integrations and defined repository sensitivity criteria for using AI coding tools.
- [Automating Figma-to-Code at Coinbase](https://www.coinbase.com/blog/automating-figma-to-code-at-coinbase) - Coinbase. Turns Figma screenshots into code using reference implementations and parallel workers that open component-level pull requests.
- [Coding Is No Longer the Constraint: Scaling Developer Experience to Teams and Agents at Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) - Spotify. Added shared agent sessions and team projects to Honk, which engineers invoke from Slack to investigate issues and open PRs.
- [How we’re rethinking work at Cloudflare with Cloudflare OS](https://blog.cloudflare.com/how-we-use-ai-with-cloudflare-os/) - Cloudflare. Triaged employee requests sent to an email alias, then turned recurring tasks into self-service skills in Cloudflare OS.
- [Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research) - OpenAI. Researchers correctly identified Codex’s choices in 51% of answered questions about decisions they rated most important.

## 🥔 Poteto

Lauren Tan (poteto), creator of [pstack](https://github.com/cursor/plugins/tree/main/pstack), on getting agents to verify their own work: driving the real app, leaving videos and screenshots as evidence, and turning every correction into an automated check.

- [Loops You Can Trust](https://x.com/poteto/status/2069824386283319343) - Cursor. Built a Slack-triggered bug triage and repair loop that captures reproduction evidence before opening draft pull requests. See also [Prequel: How I Use Cursor](https://x.com/poteto/status/2058975157503570132).
- [The Complete Guide to pstack, Part 1](https://x.com/poteto/status/2094457600259842065) - SpaceXSI. Shows how pstack pairs a reusable debugging CLI with feature maps so agents can verify their own changes. See also [Part 2](https://x.com/poteto/status/2097732320606507506).
- [All Code Is Slop (Except Mine) (talk)](https://www.youtube.com/watch?v=O_zcc6Xl12g) - SpaceXSI. Describes Grok Bot’s lint rules and verification, reporting 11,000 pull requests in one month and a roughly 0.5% revert rate.

## Appendix: Official Docs & Tools (reference, not counted in the post total)

Official product docs, open-source tools, and setup guides (living documents). These are reference links and are not counted in the post total above.

- [Shopify/roast](https://github.com/Shopify/roast) - Shopify. Roast provides a Ruby DSL for composing model calls, local coding agents, and commands into structured workflows. See also [v1.0.0 release](https://github.com/Shopify/roast/releases/tag/v1.0.0).
- [langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) - LangChain. Open SWE implements and verifies changes, delivers pull requests, and reuses context and sandboxes for cloud follow-ups. See also [Installation guide](https://github.com/langchain-ai/open-swe/blob/main/docs/INSTALLATION.md).
- [Glossary](https://code.claude.com/docs/en/glossary) - Anthropic. Defines the Claude Code harness, agent loops, context management, permission rules, and sandbox isolation.
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) - Anthropic. Explains how to define Claude Code skills with invocation settings, tool permissions, and dynamic context.
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) - Anthropic. Covers MCP server configuration scopes, remote authentication, and on-demand tool discovery in Claude Code.

## Contributing

To suggest a post, see [contributing.md](contributing.md).

## Footnotes

The summaries and curation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Linked articles belong to their original authors and are not covered by this license.
