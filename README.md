![Awesome Harness in Production](assets/banner.png)

# Awesome Harness in Production

[繁體中文](README.zh-TW.md)

How companies build AI agent harnesses in production. We keep tracking company engineering blogs and add new posts as they come out.

**183 posts · 57 companies · 1 read**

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

- **OpenAI** — [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- **Cloudflare** — [The AI engineering stack we built internally — on the platform we ship](https://blog.cloudflare.com/internal-ai-engineering-stack/)
- **Cursor** — [Continually improving our agent harness](https://cursor.com/blog/continually-improving-agent-harness)
- **Shopify** — [Building an agentic harness that outlasts the model](https://shopify.engineering/building-an-agentic-harness-that-outlasts-the-model)
- **Shopify** — [Under the River](https://shopify.engineering/under-the-river)
- **Dropbox** — [Introducing Nova, our internal platform for coding agents](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents)
- **Stripe** — [Minions: Stripe’s one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- **Spotify** — [1,500+ PRs Later: Spotify’s Journey with Our Background Coding Agent (Honk, Part 1)](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)

## Harness Architecture & Design

How agent harnesses are structured: task decomposition, multi-agent coordination, and designs meant to outlast any single model.

### Internal agent platforms

- **OpenAI** — [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
  - Summary: An OpenAI team started from an empty repo with one rule: humans write no code by hand. In five months Codex wrote about 1M lines and merged about 1,500 PRs (3 engineers, later 7; about 3.5 PRs per engineer per day). The humans' job became finding what capability the agent lacked whenever it got stuck, then having Codex add it to the repo. Four pieces:
    - Context: AGENTS.md is a ~100-line table of contents; details live in docs/ and the agent looks them up when needed. Slack discussions and unwritten agreements have to go into the repo, or the agent can't see them.
    - Rules: each business domain has fixed layers with one-way dependencies, checked by custom lints and structural tests; lint error messages say how to fix the violation.
    - Verification: each worktree gets its own app instance and its own logs, metrics, and traces stack. The agent drives the UI through Chrome DevTools and checks targets like "startup under 800ms"; everything is torn down when the task ends.
    - Merging: agents review each other's PRs and few gates block a merge; at this volume, fixing later costs less than waiting.

    Trade-off: the agent copies whatever bad patterns already exist. The team once spent every Friday cleaning up by hand, then wrote "golden principles" into the repo and had background agents scan for drift and open small refactoring PRs. The post says this depends on heavy investment in this one repo and shouldn't be assumed to carry over to an existing codebase.
  - Notes: An agent can run for long stretches without a human only if it has three things: context so it knows what to do, lints and tests that check its code follows the rules, and observability that shows what happens when the code runs. All three need regular cleanup, or the agent copies the drift as if it were the pattern to follow.
  - Worth thinking about: how would you build this kind of harness, step by step, into a project that already has years of code?
- **Cloudflare** — [The AI engineering stack we built internally — on the platform we ship](https://blog.cloudflare.com/internal-ai-engineering-stack/)
- **Shopify** — [Building an agentic harness that outlasts the model](https://shopify.engineering/building-an-agentic-harness-that-outlasts-the-model)
- **Dropbox** — [Introducing Nova, our internal platform for coding agents](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents)
- **Stripe** — [Minions: Stripe’s one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) · [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- **LINE Yahoo** — [From local to cloud: how the LINE client team scaled AI workflows on an agent platform (Japanese)](https://techblog.lycorp.co.jp/ja/20261116b)
- **Sanity** — [“Hi @s”: How we built our company agent harness](https://www.sanity.io/engineering/how-we-built-our-company-agent-harness)
- **Airwallex** — [AirDev: How We Taught AI Agents to Ship Production Code](https://careers.airwallex.com/blog/airdev-ai-agents/)
- **LinkedIn** — [Where Agents Meet the Browser: Building a Browser-Native Agent](https://www.linkedin.com/blog/engineering/ai/where-agents-meet-the-browser-building-a-browser-native-agent)
- **ZOZO** — [Making AI-driven development an org standard with two commands: Claude Code x Codex from design to test (Japanese)](https://techblog.zozo.com/entry/ai-development-two-commands)
- **Xiaohongshu** — [AI writes code fast, so why isn't delivery faster? Xiaohongshu Muse's agentic architecture (Chinese)](https://www.infoq.cn/article/l88X1azz8wfwphDyECoP)
- **Pinterest** — [Building an internal data science agent at Pinterest](https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4)
- **ZOZO** — [AIエージェントによるモデル候補の探索 ── 任せたことと任せなかったこと (Japanese)](https://techblog.zozo.com/entry/ai-agent-model-exploration)
- **Uber** — [From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps at Uber](https://www.uber.com/us/en/blog/ai-vibe-coding/)
- **LINE Yahoo** — [脆弱性情報から影響調査・通知までをAIエージェントで自動化する (Japanese)](https://techblog.lycorp.co.jp/ja/20261222b)
- **Salesforce** — [Claude Beyond Code Generation: Architecting Autonomous Engineering at Scale](https://engineering.salesforce.com/claude-beyond-code-generation-architecting-autonomous-engineering-at-scale/)

### Inside product harnesses

- **OpenAI** — [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- **OpenAI** — [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/)
- **Microsoft** — [The Coding Harness Behind GitHub Copilot in VS Code](https://code.visualstudio.com/blogs/2026/05/15/agent-harnesses-github-copilot-vscode)
- **ByteDance** — [From completion to agentic edit: how Trae's code editing evolved in production (Chinese)](https://www.infoq.cn/article/ep5bs0fmyalbanwhohoe)

### Evolving the harness

- **Cursor** — [Continually improving our agent harness](https://cursor.com/blog/continually-improving-agent-harness)
- **Replit** — [Free the models: Harness design at the frontier](https://frontier.replit.com/free-the-models/)
- **LangChain** — [Improving Deep Agents with harness engineering](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering)
- **Google** — [The Anatomy of Harness Engineering: How to Evaluate, Iterate, and Guard AI Coding Agents](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/)

### Long-running agents and runtime design

- **Anthropic** — [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- **Anthropic** — [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps)
- **Anthropic** — [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents)
- **Anthropic** — [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)

### Multi-agent orchestration

- **Stripe** — [Stripe’s Payment Method Factory: Orchestrating agents for repeated, custom integrations](https://stripe.dev/blog/stripes-payment-method-factory-orchestrating-agents-for-repeated-custom-integrations)
- **Cognition** — [Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working)
- **Cognition** — [Don’t Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents)
- **Anthropic** — [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)
- **Anthropic** — [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents)
- **Google Cloud** — [Designing Better Loops: How to Build Reliable Guardrails for Multi-Agent Coding](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding/)

### Open-source frameworks

- **Vercel** — [Introducing eve](https://vercel.com/blog/introducing-eve)
- **LangChain** — [Open SWE: An Open-Source Framework for Internal Coding Agents](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents)
- **GitHub** — [Copilot Fusion: #1 among coding agents, at one-third the cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)
- **Anthropic** — [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
- **Cloudflare** — [Open-sourcing the new security-audit skill: Built from the bugs we found and the ones we missed](https://blog.cloudflare.com/new-security-audit-skill/)
- **Meituan** — [让 Agent “看懂”业务数据：本体（Ontology）在搜索运营中的探索与实践 (Chinese)](https://tech.meituan.com/2026/12/10/Agent-Ontology-in-meituan.html)
- **Salesforce** — [Autonomous AI Agents Unlock Hidden Performance Gains: 3x Serving Throughput, 39% Less Training Memory](https://engineering.salesforce.com/autonomous-ai-agents-unlock-hidden-performance-gains-3x-serving-throughput-39-less-training-memory/)

## Context & Knowledge

Getting company knowledge, playbooks, and skills (AGENTS.md and the like) into the repo so agents can find and use them.

### Rules files, skills and tools

- **LinkedIn** — [Contextual agent playbooks and tools: How LinkedIn gave AI coding agents organizational context](https://www.linkedin.com/blog/engineering/ai/contextual-agent-playbooks-and-tools-how-linkedin-gave-ai-coding-agents-organizational-context) · [Talk: 500 Skills, Zero Fine-Tuning](https://ai.engineer/talks/9wZpvF3QleU-500-skills-zero-fine-tuning-linkedins-playbook)
- **LINE Yahoo** — [Turning personal AI agent setups into team assets: distributing skills, instructions, and MCP with APM across editors (Japanese)](https://techblog.lycorp.co.jp/ja/20260930a)
- **Pinterest** — [An Engineer’s Guide to Better AI Skills: Implementing a Testing Process to Optimize Agent Performance in Any Repository or Skill](https://medium.com/pinterest-engineering/an-engineers-guide-to-better-ai-skills-implementing-a-testing-process-to-optimize-agent-a000c9c9abcd)
- **Datadog** — [How Datadog built a “universal machine tool” for Claude Code](https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code)
- **Salesforce** — [Supercharging AI Agents: Build a Git-Based Engineering Knowledge Framework in 20 Minutes](https://engineering.salesforce.com/supercharging-ai-agents-build-a-git-based-engineering-knowledge-framework-in-20-minutes/)
- **Stripe** — [You can't whisper at an AI agent](https://stripe.dev/blog/ai-steering-experiments)
- **Mercari** — [Taming Agents in the Mercari Web Monorepo](https://engineering.mercari.com/en/blog/entry/20251030-taming-agents-in-the-mercari-web-monorepo/)
- **Anthropic** — [Writing effective tools for agents — with agents](https://www.anthropic.com/research/writing-tools-for-agents)

### Memory and knowledge retrieval

- **Notion** — [Building Shared Memory for AI Agents in Notion](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion)
- **Meta** — [How Meta Used AI to Map Tribal Knowledge in Large-Scale Data Pipelines](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/)
- **GitHub** — [Building an agentic memory system for GitHub Copilot](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)
- **LINE Yahoo** — [Making team memory searchable let us hand whole tasks to AI (Japanese)](https://techblog.lycorp.co.jp/ja/20260929a)
- **Anthropic** — [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)
- **GitHub** — [What if your data analytics agent can learn in between requests?](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)

### Context engineering and workflows

- **Spotify** — [Background Coding Agents: Context Engineering (Honk, Part 2)](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2)
- **Asana** — [Spec-driven development: The Good Parts - and what we learned after three months](https://asana.com/inside-asana/spec-driven-development)
- **Shopify** — [Introducing Roast: Structured AI workflows made easy](https://shopify.engineering/introducing-roast)
- **Microsoft** — [Tuning AI agents for complex HR work at Microsoft](https://www.microsoft.com/insidetrack/blog/tuning-ai-agents-for-complex-hr-work-at-microsoft/)
- **Manus** — [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- **HumanLayer** — [Advanced Context Engineering for Coding Agents](https://www.humanlayer.dev/blog/advanced-context-engineering)
- **Anthropic** — [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- **Figma** — [How we built a data ecosystem for AI agents](https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/)
- **Google** — [How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)

## Execution Environments & Sandboxes

Remote dev environments, sandboxes, MCP gateways, identity and isolation: the layer where agents actually run.

### Dev environments and agent runtimes

- **Shopify** — [Under the River](https://shopify.engineering/under-the-river)
- **Shopify** — [We gave AI agents a mobile dev environment](https://shopify.engineering/remote-dev)
- **Temporal** — [The immortal life of Pi (Running the Pi coding agent on Temporal)](https://temporal.io/blog/the-immortal-life-of-pi-running-the-pi-coding-agent-on-temporal)
- **Anthropic** — [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control)
- **Shopify** — [How River takes security work from a fix to merge](https://shopify.engineering/river-vulnerability-remediation)
- **Coinbase** — [Coding Had a Concurrency Problem: How Mux Helped Solve It](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it)
- **Netflix / JetBrains** — [How Netflix Made AI Coding Agents More Efficient with JetBrains IDE Intelligence](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/)

### Sandboxes and permission control

- **Anthropic** — [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing)
- **Anthropic** — [How we built Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- **GitHub** — [Under the hood: Security architecture of GitHub Agentic Workflows](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/)
- **Anthropic** — [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude)
- **Cursor** — [Implementing a secure sandbox for local agents](https://cursor.com/blog/agent-sandboxing)
- **Netflix** — [Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7)

### MCP gateways and tool access

- **Uber** — [Designing MCP Gateway Uber’s MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/)
- **Cloudflare** — [WriteGuard: Fine-grained controls for MCP Servers](https://blog.cloudflare.com/mcp-portal-writeguard-private-beta/)
- **Pinterest** — [Building an MCP Ecosystem at Pinterest](https://medium.com/pinterest-engineering/building-an-mcp-ecosystem-at-pinterest-d881eb4c16f1)
- **DoorDash** — [How DoorDash Built a Centralized Gateway for AI Agent-Tool Access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/)
- **LINE Yahoo** — [The story of Flava MCP Hub: laying the plumbing for the AI era (Japanese)](https://techblog.lycorp.co.jp/ja/20261203a)
- **freee** — [Toward AI-driven development: how freee is evolving its dev environment (part 1) (Japanese)](https://developers.freee.co.jp/entry/ai-driven-development-01)
- **Anthropic** — [Code execution with MCP: Building more efficient agents](https://www.anthropic.com/research/code-execution-with-mcp)

### Security, identity and isolation

- **Grab** — [Palana (Part 1): Why Grab built a secure platform for autonomous AI Agents](https://engineering.grab.com/palana-part-1-secure-platform-for-ai-agents) · [Part 2](https://engineering.grab.com/part-2-palana-architecture)
- **Uber** — [Solving the Identity Crisis for AI Agents](https://www.uber.com/us/en/blog/solving-the-agent-identity-crisis/)
- **Figma** — [How we secure Figma’s multiplayer agent platform](https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/)
- **Mercari** — [Enabling AI usage at Mercari with Secure Devin Management](https://engineering.mercari.com/en/blog/entry/20260403-secure-devin-management/)
- **LINE Yahoo** — [LINEヤフー AI Guardrailsで実践する外部ガードレール完全ガイド (Japanese)](https://techblog.lycorp.co.jp/ja/20261216a)
- **Uber** — [Securing AI Agents: Lessons From Real-World Deployment](https://www.uber.com/us/en/blog/securing-ai-agents/)
- **LangChain** — [How current models misbehave](https://www.langchain.com/blog/how-current-models-misbehave)

## Verification, Evals & CI

Evals, tests, AI code review, and feedback loops that turn quality into checks you can rerun.

### AI code review

- **Cloudflare** — [Orchestrating AI Code Review at scale](https://blog.cloudflare.com/ai-code-review/)
- **Cloudflare** — [How Cloudflare enforces engineering standards using AI](https://blog.cloudflare.com/engineering-standards-enforcement/)
- **Uber** — [uReview: Scalable, Trustworthy GenAI for Code Review at Uber](https://www.uber.com/us/en/blog/ureview/)
- **DoorDash** — [How DoorDash built an AI code reviewer engineers actually listen to](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) · [Follow-up](https://careersatdoordash.com/blog/how-we-learned-to-trust-our-ai-code-reviewer-at-doordash/)
- **GitHub** — [More agents, fewer blind spots: Inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)
- **Recruit** — [AI drafts the review, humans choose (Japanese)](https://blog.recruit.co.jp/data/articles/ai-review-skills/)
- **JetBrains** — [Does Mixing AI Providers Improve Code Review?](https://blog.jetbrains.com/research/2026/12/multi-code-review/)

### Testing and feedback loops

- **Spotify** — [Background Coding Agents: Predictable Results Through Strong Feedback Loops (Honk, Part 3)](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)
- **Replit** — [Enabling Agent 3 to Self-Test at Scale with REPL-Based Verification](https://frontier.replit.com/automated-self-testing/)
- **Airbnb** — [Accelerating Large-Scale Test Migration with LLMs](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/)
- **Slack** — [Agentic Testing: Where Agents Fit in the E2E Testing Stack](https://slack.engineering/agentic-testing-where-agents-fit-in-the-e2e-testing-stack/)
- **Spotify** — [AI Changed How Spotify Builds. What We Learned (and Fixed) About Quality at Higher Velocity](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity)
- **Anthropic** — [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
- **Money Forward** — [Making Verification Repeatable with AI: A Small Team, Three Products](https://global.moneyforward-dev.jp/2026/11/18/making-verification-repeatable-with-ai/)
- **Ant Group** — [The next step for AI coding is acceptance, not speed: Ant Digital's harness engineering (Chinese)](https://www.infoq.cn/article/A2IFuW8yiYhRqXizT5Uu)
- **Meituan** — [Managing AI coding with agent-evaluation thinking: AI refactoring of 310k lines (Chinese)](https://tech.meituan.com/2026/05/07/Agent-AI-Coding.html)
- **Meituan** — [Using AI coding in a system that cannot fail: distributed storage practice and limits (Chinese)](https://tech.meituan.com/2026/10/29/AI-Coding-IN-Distributed-Storage-System.html)
- **Meituan** — [AI coding and unit tests co-evolving: from verification to driving (Chinese)](https://tech.meituan.com/2025/12/05/AI-Coding-Unit-Testing.html)
- **Replit** — [How we rebuilt our billing system and used agent swarms to check the math](https://frontier.replit.com/rebuilding-replit-billing)
- **LINE Yahoo** — [AIエージェントに任せる「いつもの確認」をチームで再現できるようにする (Japanese)](https://techblog.lycorp.co.jp/ja/20261223c)

### Evals and benchmarks

- **Uber** — [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)
- **Datadog** — [How we built a real-world evaluation platform for autonomous SRE agents at scale](https://www.datadoghq.com/blog/engineering/bits-ai-eval-platform/)
- **Elastic** — [Trust, but benchmark: How we let an AI agent optimize Elasticsearch](https://www.elastic.co/search-labs/blog/ai-code-optimization-elasticsearch-agent-harness)
- **Grab** — [Grab Bench: Evaluating AI on Grab-shaped production work](https://engineering.grab.com/grab-bench-evaluating-ai)
- **Airbnb** — [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/)
- **Anthropic** — [An update on recent Claude Code quality reports](https://www.anthropic.com/engineering/april-23-postmortem)
- **Anthropic** — [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/engineering/infrastructure-noise)
- **Ramp** — [Browser Automation as a Code Optimization Problem](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem)
- **Anthropic** — [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- **Uber** — [Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests](https://www.uber.com/us/en/blog/uber-swe-benchmark/)

### Security and failure diagnosis

- **Figma** — [How Figma Stays Ahead of Vulnerabilities With Agents](https://www.figma.com/blog/how-figma-stays-ahead-of-vulnerabilities-with-agents/)
- **Figma** — [How we secure Figma’s internal systems with agents](https://www.figma.com/blog/how-we-secure-figmas-internal-systems-with-agents/)
- **Netflix** — [Making Failure Diagnosis Reliable with Pensive AI](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015)
- **Google Cloud** — [Building a bug-fixing agent that proves its patches and gets better as it learns](https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale/)
- **Anthropic** — [Our PRs doubled every 45 days. Here's how code review kept up.](https://claude.dev/blog/our-prs-doubled-every-45-days/)
- **Grab** — [Part 1: Grading an analytics agent like an exam](https://engineering.grab.com/part-1-grading-an-analytics-agent)
- **Microsoft (VS Code)** — [VS Code Sweeper: reviewing 25,000 issues, and when we let a bot close one](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)
- **Meta** — [Exploring AI-Assisted Privacy Vulnerability Discovery](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/)
- **LINE Yahoo** — [インシデント調査にAIエージェントを導入するまで (Japanese)](https://techblog.lycorp.co.jp/ja/20261222a)
- **Replit** — [Self-Driving Security at Replit, Part 1](https://frontier.replit.com/self-driving-security-at-replit-part-1)
- **Salesforce** — [AI-Powered SRE: How Salesforce Commerce Engineering Sustained 99.999% Availability Under Peak Traffic and Bot Attacks](https://engineering.salesforce.com/ai-powered-sre-how-salesforce-commerce-engineering-sustained-99-999-availability-under-peak-traffic-and-bot-attacks/)

## Background & Async Coding Agents

Coding agents that leave the laptop, run in the background for a long time, and hand back a reviewable PR.

- **Spotify** — [1,500+ PRs Later: Spotify’s Journey with Our Background Coding Agent (Honk, Part 1)](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- **Ramp** — [Why We Built Our Own Background Agent](https://engineering.ramp.com/post/why-we-built-our-background-agent)
- **Spotify** — [Background Coding Agents: Supercharging Downstream Consumer Dataset Migrations (Honk, Part 4)](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4)
- **DoorDash** — [Delegating Engineering Work To Cloud-Based Agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/)
- **DoorDash** — [Inside One Engineer’s Journey to Master Long-Running Agents](https://careersatdoordash.com/blog/engineers-journey-long-running-ai-agents/)
- **OpenAI** — [How iFood scales coding agents across 15,000 repositories](https://openai.com/business/customer-stories/ifood)
- **OpenAI** — [Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex)
- **OpenAI** — [Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex/)
- **Anthropic** — [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler)
- **SmartHR** — [AI-driven development: velocity 2x in a year, then 5x in a month (Japanese)](https://tech.smarthr.jp/entry/2026/12/02/170145)
- **Slack** — [Speck: We moved the agent, not the work](https://slack.engineering/speck-we-moved-the-agent-not-the-work/)
- **LINE Yahoo** — [Yahoo!ニュースの脆弱性対応をAIで自動化する (Japanese)](https://techblog.lycorp.co.jp/ja/20261221b)

## Scale, Operations & Cost

What happens once usage grows: cost, migrations, tech-debt cleanup, platform operations, and scaling CI and source control.

### Platform operations

- **Uber** — [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/)
- **Grab** — [Agent platform (Part 1): How we help Grab build and run AI agents at scale](https://engineering.grab.com/how-grab-builds-and-runs-ai-agents-at-scale)
- **Salesforce** — [How Salesforce Operationalized AI Productivity at Scale](https://engineering.salesforce.com/how-salesforce-engineering-operationalized-ai-productivity-at-scale/)
- **Harness** — [When Code Stops Being the Bottleneck: Scaling Source Control and CI for AI Agents](https://www.harness.io/blog/when-code-stops-being-the-bottleneck)
- **Netflix** — [How Netflix Sees Inside GenAI Requests](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a)
- **Salesforce** — [AI Agent Platforms: Building Agents Is Easy. Running Them in Production Takes a Platform](https://engineering.salesforce.com/ai-agent-platforms-building-agents-is-easy-running-them-in-production-takes-a-platform/)

### Code migrations and tech debt

- **Uber** — [Using AI to Delete Code: Agentic Tech Debt Cleanup at Uber](https://www.uber.com/us/en/blog/ai-code-cleanup/)
- **Grab** — [Scaling out Distroless adoption With AI](https://engineering.grab.com/scaling-out-distroless-adoption-with-ai)
- **Google** — [Accelerating code migrations with AI](https://research.google/blog/accelerating-code-migrations-with-ai/)
- **Google** — [Pioneering AI-assisted code migration: How Google achieved 6x faster migration from TensorFlow to JAX](https://cloud.google.com/blog/topics/developers-practitioners/6x-faster-migration-from-tensorflow-to-jax)
- **Slack** — [Balancing Old Tricks with New Feats: AI-Powered Conversion From Enzyme to React Testing Library at Slack](https://slack.engineering/balancing-old-tricks-with-new-feats-ai-powered-conversion-from-enzyme-to-react-testing-library-at-slack/)
- **Anthropic** — [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)
- **DeNA** — [Migrating a legacy API with Devin as the AI engineer [DeNA Infra SRE] (Japanese)](https://engineering.dena.com/blog/2025/12/legacy-code-migration-using-devin/)

### Cost and performance

- **Cloudflare** — [Cutting our inference bill by 68% by being obsessive about optimization](https://blog.cloudflare.com/obsessive-inference-optimization/)
- **Datadog** — [From hand-tuned Go to self-optimizing code: Building BitsEvolve](https://www.datadoghq.com/blog/engineering/self-optimizing-system/)
- **LINE Yahoo** — [How to compare the cost and results of AI agents: log aggregation units and model choice (Japanese)](https://techblog.lycorp.co.jp/ja/20261111b)
- **Pinterest** — [Shared Pools, Individual Limits: How Pinterest Budgets AI Tools](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae)
- **freee** — [freee's AI-driven development in numbers (part 2) (Japanese)](https://developers.freee.co.jp/entry/ai-driven-development-2025-report)
- **Meta** — [From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/)
- **Shopify** — [90 days to Black Friday: Rewriting Shopify’s Storefront Renderer in Rust](https://shopify.engineering/rust)
- **JetBrains** — [Bridging the Frontier With Efficiency: Self-Hosting Junie Lite](https://blog.jetbrains.com/ai/2026/12/bridging-the-frontier-with-efficiency-self-hosting-junie-lite/)

## Organizational Adoption & Governance

How teams roll agents out, govern them, and run an AI-native engineering org.

### Rollouts and ways of working

- **Block** — [AI-Assisted Development at Block](https://engineering.block.xyz/blog/ai-assisted-development-at-block)
- **Grab** — [Cursor at Grab: Adoption and impact](https://engineering.grab.com/cursor-at-grab-adoption-and-impact)
- **Microsoft** — [Engineering the Frontier Firm: Sharing our AI-native approach to software development](https://www.microsoft.com/insidetrack/blog/engineering-the-frontier-firm-sharing-our-ai-native-approach-to-software-development/)
- **Meta** — [How Meta Built Forum With AI-Native Engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/)
- **Coinbase** — [Coinbase’s bet on agent-first development](https://linear.app/customers/coinbase)
- **Anthropic** — [How Anthropic teams use Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
- **Salesforce** — [Embracing AI: How Writing Less Code Accelerated Engineering by 10x](https://engineering.salesforce.com/embracing-ai-how-writing-less-code-accelerated-engineering-by-10x/)
- **LINE Yahoo** — [From legacy project to AI-driven project: an AX roadmap (Japanese)](https://techblog.lycorp.co.jp/ja/20260706b)
- **Kuaishou** — [3 years, 10,000 engineers: Kuaishou's tech team on its AI R&D paradigm shift (Chinese)](https://www.infoq.cn/article/9rX1Ov951gKtaTmQb8Jq)
- **Microsoft** — [Deployment by default, governance by design: Using AI to speed up feature releases at Microsoft](https://www.microsoft.com/insidetrack/blog/deployment-by-default-governance-by-design-using-ai-to-speed-up-feature-releases-at-microsoft/)

### Developer tools and experience

- **Datadog** — [Three internal tools Datadog built with AI that improved developer experience and system performance](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/)
- **Coinbase** — [Tools for Developer Productivity at Coinbase](https://www.coinbase.com/blog/Tools-for-Developer-Productivity-at-Coinbase)
- **Coinbase** — [Automating Figma-to-Code at Coinbase](https://www.coinbase.com/blog/automating-figma-to-code-at-coinbase)
- **Spotify** — [Coding Is No Longer the Constraint: Scaling Developer Experience to Teams and Agents at Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)
- **Cloudflare** — [How we’re rethinking work at Cloudflare with Cloudflare OS](https://blog.cloudflare.com/how-we-use-ai-with-cloudflare-os/)
- **OpenAI** — [Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research)

## 🥔 Poteto

Lauren Tan (poteto), creator of [pstack](https://github.com/cursor/plugins/tree/main/pstack), on getting agents to verify their own work: driving the real app, leaving videos and screenshots as evidence, and turning every correction into an automated check.

- **Cursor** — [Loops You Can Trust](https://x.com/poteto/status/2069824386283319343) · [Prequel: How I Use Cursor](https://x.com/poteto/status/2058975157503570132)
- **SpaceXSI** — [The Complete Guide to pstack, Part 1](https://x.com/poteto/status/2094457600259842065) · [Part 2](https://x.com/poteto/status/2097732320606507506)
- **SpaceXSI** — [All Code Is Slop (Except Mine) (talk)](https://www.youtube.com/watch?v=O_zcc6Xl12g)

## Appendix: Official Docs & Tools (reference, not counted in the post total)

Official product docs, open-source tools, and setup guides (living documents). These are reference links and are not counted in the post total above.

- **Shopify** — [Shopify/roast](https://github.com/Shopify/roast) · [v1.0.0 release](https://github.com/Shopify/roast/releases/tag/v1.0.0)
- **LangChain** — [langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) · [Installation guide](https://github.com/langchain-ai/open-swe/blob/main/docs/INSTALLATION.md)
- **Anthropic** — [Glossary](https://code.claude.com/docs/en/glossary)
- **Anthropic** — [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- **Anthropic** — [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)

## License

The summaries and curation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Linked articles belong to their original authors and are not covered by this license.
