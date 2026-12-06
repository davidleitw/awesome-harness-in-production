# Awesome Harness in Production

[繁體中文](README.zh-TW.md)

How companies build AI coding agent harnesses in production: first-hand engineering posts on verification, sandboxes, and code review, with a short summary for each.

**110 posts · 39 companies · 0 summarized**

A harness is everything around the model: the environment the agent runs in, the tools it can call, and how its work gets verified and reviewed. This list collects posts where companies describe the harness they actually run.

- **Included:** posts written by the company itself, with concrete mechanisms or numbers.
- **Summaries:** entries with a summary (problem, approach, trade-off) have been read and discussed. The rest are links for now; summaries are added as we read.

## Contents

- [Start here](#start-here)
- [Harness Architecture & Design](#harness-architecture--design)
- [Context & Knowledge](#context--knowledge)
- [Execution Environments & Sandboxes](#execution-environments--sandboxes)
- [Verification, Evals & CI](#verification-evals--ci)
- [Background & Async Coding Agents](#background--async-coding-agents)
- [Scale, Operations & Cost](#scale-operations--cost)
- [Organizational Adoption & Governance](#organizational-adoption--governance)
- [Official Docs & Tools](#official-docs--tools)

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
- **Cloudflare** — [The AI engineering stack we built internally — on the platform we ship](https://blog.cloudflare.com/internal-ai-engineering-stack/)
- **Shopify** — [Building an agentic harness that outlasts the model](https://shopify.engineering/building-an-agentic-harness-that-outlasts-the-model)
- **Dropbox** — [Introducing Nova, our internal platform for coding agents](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents)
- **Stripe** — [Minions: Stripe’s one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) · [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- **LINE Yahoo** — [From local to cloud: how the LINE client team scaled AI workflows on an agent platform (Japanese)](https://techblog.lycorp.co.jp/ja/20261116b)
- **Sanity** — [“Hi @s”: How we built our company agent harness](https://www.sanity.io/engineering/how-we-built-our-company-agent-harness)
- **Airwallex** — [AirDev: How We Taught AI Agents to Ship Production Code](https://careers.airwallex.com/blog/airdev-ai-agents/)
- **LinkedIn** — [Where Agents Meet the Browser: Building a Browser-Native Agent](https://www.linkedin.com/blog/engineering/ai/where-agents-meet-the-browser-building-a-browser-native-agent)

### Evolving the harness

- **Cursor** — [Continually improving our agent harness](https://cursor.com/blog/continually-improving-agent-harness)
- **Replit** — [Free the models: Harness design at the frontier](https://frontier.replit.com/free-the-models/)
- **LangChain** — [Improving Deep Agents with harness engineering](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering)
- **Google** — [The Anatomy of Harness Engineering: How to Evaluate, Iterate, and Guard AI Coding Agents](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/)

### Long-running agents and runtime design

- **Anthropic** — [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- **Anthropic** — [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps)
- **Anthropic** — [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents)

### Multi-agent orchestration

- **Stripe** — [Stripe’s Payment Method Factory: Orchestrating agents for repeated, custom integrations](https://stripe.dev/blog/stripes-payment-method-factory-orchestrating-agents-for-repeated-custom-integrations)
- **Cognition** — [Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working)
- **Cognition** — [Don’t Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents)

### Open-source frameworks

- **Vercel** — [Introducing eve](https://vercel.com/blog/introducing-eve)
- **LangChain** — [Open SWE: An Open-Source Framework for Internal Coding Agents](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents)

## Context & Knowledge

Getting company knowledge, playbooks, and skills (AGENTS.md and the like) into the repo so agents can find and use them.

- **LinkedIn** — [Contextual agent playbooks and tools: How LinkedIn gave AI coding agents organizational context](https://www.linkedin.com/blog/engineering/ai/contextual-agent-playbooks-and-tools-how-linkedin-gave-ai-coding-agents-organizational-context)
- **Spotify** — [Background Coding Agents: Context Engineering (Honk, Part 2)](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2)
- **LINE Yahoo** — [Turning personal AI agent setups into team assets: distributing skills, instructions, and MCP with APM across editors (Japanese)](https://techblog.lycorp.co.jp/ja/20260930a)
- **Asana** — [Spec-driven development: The Good Parts - and what we learned after three months](https://asana.com/inside-asana/spec-driven-development)
- **Notion** — [Building Shared Memory for AI Agents in Notion](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion)
- **Shopify** — [Introducing Roast: Structured AI workflows made easy](https://shopify.engineering/introducing-roast)
- **Meta** — [How Meta Used AI to Map Tribal Knowledge in Large-Scale Data Pipelines](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/)
- **Pinterest** — [An Engineer’s Guide to Better AI Skills: Implementing a Testing Process to Optimize Agent Performance in Any Repository or Skill](https://medium.com/pinterest-engineering/an-engineers-guide-to-better-ai-skills-implementing-a-testing-process-to-optimize-agent-a000c9c9abcd)
- **Datadog** — [How Datadog built a “universal machine tool” for Claude Code](https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code)
- **LinkedIn** — [500 Skills, Zero Fine-Tuning: LinkedIn’s Playbook for AI Agents](https://ai.engineer/talks/9wZpvF3QleU-500-skills-zero-fine-tuning-linkedins-playbook)
- **Salesforce** — [Supercharging AI Agents: Build a Git-Based Engineering Knowledge Framework in 20 Minutes](https://engineering.salesforce.com/supercharging-ai-agents-build-a-git-based-engineering-knowledge-framework-in-20-minutes/)
- **Microsoft** — [Tuning AI agents for complex HR work at Microsoft](https://www.microsoft.com/insidetrack/blog/tuning-ai-agents-for-complex-hr-work-at-microsoft/)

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

### MCP gateways and tool access

- **Uber** — [Designing MCP Gateway Uber’s MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/)
- **Cloudflare** — [WriteGuard: Fine-grained controls for MCP Servers](https://blog.cloudflare.com/mcp-portal-writeguard-private-beta/)
- **Pinterest** — [Building an MCP Ecosystem at Pinterest](https://medium.com/pinterest-engineering/building-an-mcp-ecosystem-at-pinterest-d881eb4c16f1)
- **DoorDash** — [How DoorDash Built a Centralized Gateway for AI Agent-Tool Access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/)
- **LINE Yahoo** — [The story of Flava MCP Hub: laying the plumbing for the AI era (Japanese)](https://techblog.lycorp.co.jp/ja/20261203a)

### Security, identity and isolation

- **Grab** — [Palana (Part 1): Why Grab built a secure platform for autonomous AI Agents](https://engineering.grab.com/palana-part-1-secure-platform-for-ai-agents) · [Part 2](https://engineering.grab.com/part-2-palana-architecture)
- **Uber** — [Solving the Identity Crisis for AI Agents](https://www.uber.com/us/en/blog/solving-the-agent-identity-crisis/)
- **Figma** — [How we secure Figma’s multiplayer agent platform](https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/)

## Verification, Evals & CI

Evals, tests, AI code review, and feedback loops that turn quality into checks you can rerun.

### AI code review

- **Cloudflare** — [Orchestrating AI Code Review at scale](https://blog.cloudflare.com/ai-code-review/)
- **Cloudflare** — [How Cloudflare enforces engineering standards using AI](https://blog.cloudflare.com/engineering-standards-enforcement/)
- **Uber** — [uReview: Scalable, Trustworthy GenAI for Code Review at Uber](https://www.uber.com/us/en/blog/ureview/)
- **DoorDash** — [How DoorDash built an AI code reviewer engineers actually listen to](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) · [Follow-up](https://careersatdoordash.com/blog/how-we-learned-to-trust-our-ai-code-reviewer-at-doordash/)
- **GitHub** — [More agents, fewer blind spots: Inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)

### Testing and feedback loops

- **Spotify** — [Background Coding Agents: Predictable Results Through Strong Feedback Loops (Honk, Part 3)](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)
- **Replit** — [Enabling Agent 3 to Self-Test at Scale with REPL-Based Verification](https://frontier.replit.com/automated-self-testing/)
- **Airbnb** — [Accelerating Large-Scale Test Migration with LLMs](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/)
- **Slack** — [Agentic Testing: Where Agents Fit in the E2E Testing Stack](https://slack.engineering/agentic-testing-where-agents-fit-in-the-e2e-testing-stack/)
- **Spotify** — [AI Changed How Spotify Builds. What We Learned (and Fixed) About Quality at Higher Velocity](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity)
- **Anthropic** — [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)

### Evals and benchmarks

- **Uber** — [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)
- **Datadog** — [How we built a real-world evaluation platform for autonomous SRE agents at scale](https://www.datadoghq.com/blog/engineering/bits-ai-eval-platform/)
- **Elastic** — [Trust, but benchmark: How we let an AI agent optimize Elasticsearch](https://www.elastic.co/search-labs/blog/ai-code-optimization-elasticsearch-agent-harness)
- **Grab** — [Grab Bench: Evaluating AI on Grab-shaped production work](https://engineering.grab.com/grab-bench-evaluating-ai)
- **Airbnb** — [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/)

### Security and failure diagnosis

- **Figma** — [How Figma Stays Ahead of Vulnerabilities With Agents](https://www.figma.com/blog/how-figma-stays-ahead-of-vulnerabilities-with-agents/)
- **Figma** — [How we secure Figma’s internal systems with agents](https://www.figma.com/blog/how-we-secure-figmas-internal-systems-with-agents/)
- **Netflix** — [Making Failure Diagnosis Reliable with Pensive AI](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015)

## Background & Async Coding Agents

Coding agents that leave the laptop, run in the background for a long time, and hand back a reviewable PR.

- **Spotify** — [1,500+ PRs Later: Spotify’s Journey with Our Background Coding Agent (Honk, Part 1)](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- **Ramp** — [Why We Built Our Own Background Agent](https://engineering.ramp.com/post/why-we-built-our-background-agent)
- **Spotify** — [Background Coding Agents: Supercharging Downstream Consumer Dataset Migrations (Honk, Part 4)](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4)
- **DoorDash** — [Delegating Engineering Work To Cloud-Based Agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/)
- **DoorDash** — [Inside One Engineer’s Journey to Master Long-Running Agents](https://careersatdoordash.com/blog/engineers-journey-long-running-ai-agents/)
- **OpenAI** — [How iFood scales coding agents across 15,000 repositories](https://openai.com/business/customer-stories/ifood)

## Scale, Operations & Cost

What happens once usage grows: cost, migrations, tech-debt cleanup, platform operations, and scaling CI and source control.

### Platform operations

- **Uber** — [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/)
- **Grab** — [Agent platform (Part 1): How we help Grab build and run AI agents at scale](https://engineering.grab.com/how-grab-builds-and-runs-ai-agents-at-scale)
- **Salesforce** — [How Salesforce Operationalized AI Productivity at Scale](https://engineering.salesforce.com/how-salesforce-engineering-operationalized-ai-productivity-at-scale/)
- **Harness** — [When Code Stops Being the Bottleneck: Scaling Source Control and CI for AI Agents](https://www.harness.io/blog/when-code-stops-being-the-bottleneck)
- **Salesforce** — [Operationalizing SLOs with AI: Service Degradation Detection in Under 5 Minutes](https://engineering.salesforce.com/operationalizing-slos-with-ai-service-degradation-detection-in-under-5-minutes/)

### Code migrations and tech debt

- **Uber** — [Using AI to Delete Code: Agentic Tech Debt Cleanup at Uber](https://www.uber.com/us/en/blog/ai-code-cleanup/)
- **Grab** — [Scaling out Distroless adoption With AI](https://engineering.grab.com/scaling-out-distroless-adoption-with-ai)
- **Google** — [Accelerating code migrations with AI](https://research.google/blog/accelerating-code-migrations-with-ai/)
- **Google** — [Pioneering AI-assisted code migration: How Google achieved 6x faster migration from TensorFlow to JAX](https://cloud.google.com/blog/topics/developers-practitioners/6x-faster-migration-from-tensorflow-to-jax)
- **Slack** — [Balancing Old Tricks with New Feats: AI-Powered Conversion From Enzyme to React Testing Library at Slack](https://slack.engineering/balancing-old-tricks-with-new-feats-ai-powered-conversion-from-enzyme-to-react-testing-library-at-slack/)
- **Anthropic** — [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)

### Cost and performance

- **Cloudflare** — [Cutting our inference bill by 68% by being obsessive about optimization](https://blog.cloudflare.com/obsessive-inference-optimization/)
- **Datadog** — [From hand-tuned Go to self-optimizing code: Building BitsEvolve](https://www.datadoghq.com/blog/engineering/self-optimizing-system/)
- **LINE Yahoo** — [How to compare the cost and results of AI agents: log aggregation units and model choice (Japanese)](https://techblog.lycorp.co.jp/ja/20261111b)
- **Pinterest** — [Shared Pools, Individual Limits: How Pinterest Budgets AI Tools](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae)

## Organizational Adoption & Governance

How teams roll agents out, govern them, and run an AI-native engineering org.

- **Block** — [AI-Assisted Development at Block](https://engineering.block.xyz/blog/ai-assisted-development-at-block)
- **Grab** — [Cursor at Grab: Adoption and impact](https://engineering.grab.com/cursor-at-grab-adoption-and-impact)
- **Microsoft** — [Engineering the Frontier Firm: Sharing our AI-native approach to software development](https://www.microsoft.com/insidetrack/blog/engineering-the-frontier-firm-sharing-our-ai-native-approach-to-software-development/)
- **Meta** — [How Meta Built Forum With AI-Native Engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/)
- **Datadog** — [Three internal tools Datadog built with AI that improved developer experience and system performance](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/)
- **Coinbase** — [Tools for Developer Productivity at Coinbase](https://www.coinbase.com/blog/Tools-for-Developer-Productivity-at-Coinbase)
- **Coinbase** — [Coinbase’s bet on agent-first development](https://linear.app/customers/coinbase)
- **Coinbase** — [Automating Figma-to-Code at Coinbase](https://www.coinbase.com/blog/automating-figma-to-code-at-coinbase)
- **Spotify** — [Coding Is No Longer the Constraint: Scaling Developer Experience to Teams and Agents at Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)
- **Cloudflare** — [How we’re rethinking work at Cloudflare with Cloudflare OS](https://blog.cloudflare.com/how-we-use-ai-with-cloudflare-os/)
- **Anthropic** — [How Anthropic teams use Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
- **Salesforce** — [Embracing AI: How Writing Less Code Accelerated Engineering by 10x](https://engineering.salesforce.com/embracing-ai-how-writing-less-code-accelerated-engineering-by-10x/)

## Official Docs & Tools

Official product docs, open-source tools, and setup guides (living documents).

- **Shopify** — [Shopify/roast](https://github.com/Shopify/roast) · [v1.0.0 release](https://github.com/Shopify/roast/releases/tag/v1.0.0)
- **LangChain** — [langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) · [Installation guide](https://github.com/langchain-ai/open-swe/blob/main/docs/INSTALLATION.md)
- **Anthropic** — [Glossary](https://code.claude.com/docs/en/glossary)
- **Anthropic** — [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- **Anthropic** — [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
## License

The summaries and curation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Linked articles belong to their original authors and are not covered by this license.
