![Awesome Harness in Production](assets/banner.png)

# Awesome Harness in Production

[English](README.md)

整理各家公司在正式環境怎麼打造 AI agent 的 harness。清單會持續追蹤各家的工程部落格，有新文章就補進來。

**183 篇文章 · 57 家公司 · 已讀 1 篇**

文章數的計算方式：統計「從這裡開始」以外的條目，每個條目算一篇；同一條目附帶的第二個連結（續篇、演講等）不另外計數。「從這裡開始」只是重複列出下方的精選條目。文末附錄的官方文件不計入。

Harness 指的是模型以外的整套系統：agent 在什麼環境裡執行、可以呼叫哪些工具、做完的東西怎麼驗證和審查。這份清單收錄各家公司描述自己實際在用的 harness 的文章。

- **收錄標準：** 公司自己發表、有具體做法或數字的文章。
- **推薦文章：** 讀到寫得好、符合標準的文章，歡迎[開 issue](https://github.com/davidleitw/awesome-harness-in-production/issues/new) 附上連結。
- **摘要與心得：** 附摘要和心得的條目都已讀完並討論過。摘要寫文章講了什麼；心得是讀完後的判斷，有時會附一個值得思考的問題。其他條目暫時只有連結，會慢慢補上。

## 目錄

- [從這裡開始](#從這裡開始)
- [Harness 架構與設計](#harness-架構與設計)
- [Context 與知識](#context-與知識)
- [執行環境與沙箱](#執行環境與沙箱)
- [驗證、評測與 CI](#驗證評測與-ci)
- [背景／非同步 coding agent](#背景非同步-coding-agent)
- [規模化營運與成本](#規模化營運與成本)
- [組織導入與治理](#組織導入與治理)
- [🥔 Poteto](#-poteto)
- [附錄：官方文件與工具（參考用，不計入文章數）](#附錄官方文件與工具參考用不計入文章數)

## 從這裡開始

最能看出正式環境的 harness 長什麼樣子的 8 篇。

- **OpenAI** — [Harness engineering：在 agent-first 世界中運用 Codex](https://openai.com/index/harness-engineering/)
- **Cloudflare** — [我們建在自家平台上的內部 AI 工程技術堆疊](https://blog.cloudflare.com/internal-ai-engineering-stack/)
- **Cursor** — [持續改進我們的 agent harness](https://cursor.com/blog/continually-improving-agent-harness)
- **Shopify** — [打造比模型更長壽的 agentic harness](https://shopify.engineering/building-an-agentic-harness-that-outlasts-the-model)
- **Shopify** — [深入 River 底層](https://shopify.engineering/under-the-river)
- **Dropbox** — [Dropbox Nova：把 agent 修補接上固定的驗證與交付流程](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents)
- **Stripe** — [Minions：Stripe 一次交付、端到端的 Coding Agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- **Spotify** — [超過 1,500 個 PR 之後：Spotify 的背景 Coding Agent 之旅（Honk 第一篇）](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)

## Harness 架構與設計

怎麼設計 agent 的執行框架、任務拆解、多 agent 協作，以及讓 harness 比模型更長壽。

### 公司內部 agent 平台

- **OpenAI** — [Harness engineering：在 agent-first 世界中運用 Codex](https://openai.com/index/harness-engineering/)
  - 摘要：OpenAI 一個團隊從空 repo 開始，規定人不手寫任何程式碼，5 個月由 Codex 寫出約 100 萬行、合併約 1,500 個 PR（3 位工程師，後來 7 位，平均每人每天 3.5 個 PR）。人的工作變成：agent 卡住時找出缺了什麼能力，再讓 Codex 自己補進 repo。做法分四塊：
    - context：AGENTS.md 只寫約 100 行當目錄，細節放在 docs/，agent 需要時再去找；Slack 上的討論、沒寫下來的共識都要寫進 repo，不然 agent 看不到。
    - 規範：每個業務領域固定分層、只能單向依賴，用自訂 lint 和結構測試檢查；lint 錯誤訊息直接寫怎麼修。
    - 驗證：每個 worktree 各開一份 app 和一整套 log、metrics、traces 工具，agent 用 Chrome DevTools 操作 UI，查「啟動有沒有少於 800ms」這類指標，任務結束一起拆掉。
    - 合併：agent 互相 review，擋住合併的關卡很少；產量夠高時，事後修正比等待便宜。

    代價是 agent 會照抄 repo 裡既有的爛寫法。團隊曾經每週五整天人工清理，後來改成把 golden principles 寫進 repo，由背景 agent 定期掃描、開小的重構 PR。原文也說這套高度依賴這個 repo 的投入，不能假設舊 codebase 直接套用。
  - 心得：agent 能不靠人長時間運作，要靠三樣東西：context 讓它知道該做什麼，lint 和 test 檢查它寫得合不合規，可觀測性給它跑起來的證據。這三樣還要定期清理，不然 agent 會把走樣的部分當範例複製下去。
  - 值得思考：已經累積大量舊程式碼的專案，要怎麼一步步搭起這套 harness？
- **Cloudflare** — [我們建在自家平台上的內部 AI 工程技術堆疊](https://blog.cloudflare.com/internal-ai-engineering-stack/)
- **Shopify** — [打造比模型更長壽的 agentic harness](https://shopify.engineering/building-an-agentic-harness-that-outlasts-the-model)
- **Dropbox** — [Dropbox Nova：把 agent 修補接上固定的驗證與交付流程](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents)
- **Stripe** — [Minions：Stripe 一次交付、端到端的 Coding Agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) · [第二篇](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- **LINE Yahoo** — [LINE：從個人 Agent 到可重用的團隊工作（日文）](https://techblog.lycorp.co.jp/ja/20261116b)
- **Sanity** — [「Hi @s」：我們如何打造公司的 Agent Harness](https://www.sanity.io/engineering/how-we-built-our-company-agent-harness)
- **Airwallex** — [AirDev：我們如何教 AI agents 交付正式環境程式碼](https://careers.airwallex.com/blog/airdev-ai-agents/)
- **LinkedIn** — [當 Agent 遇上瀏覽器：打造瀏覽器原生 Agent](https://www.linkedin.com/blog/engineering/ai/where-agents-meet-the-browser-building-a-browser-native-agent)
- **ZOZO** — [用兩個指令把 AI 驅動開發變成組織標準：Claude Code × Codex 從設計做到測試（日文）](https://techblog.zozo.com/entry/ai-development-two-commands)
- **Xiaohongshu** — [AI 寫程式碼飛快，為何交付沒有變快？小紅書 Muse 的 Agentic 架構實踐（簡體中文）](https://www.infoq.cn/article/l88X1azz8wfwphDyECoP)
- **Pinterest** — [在 Pinterest 打造內部資料科學 agent](https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4)
- **ZOZO** — [用 AI agent 探索候選模型：哪些事交給它，哪些事沒交給它（日文）](https://techblog.zozo.com/entry/ai-agent-model-exploration)
- **Uber** — [從提示詞到解決方案：Uber 30,000 個由 AI 打造的應用程式背後的平台](https://www.uber.com/us/en/blog/ai-vibe-coding/)
- **LINE Yahoo** — [以 AI agent 自動化從漏洞資訊到影響調查與通知的流程（日文）](https://techblog.lycorp.co.jp/ja/20261222b)
- **Salesforce** — [Claude 不只產生程式碼：打造可大規模運作的自主工程架構](https://engineering.salesforce.com/claude-beyond-code-generation-architecting-autonomous-engineering-at-scale/)

### 產品 harness 的內部設計

- **OpenAI** — [拆解 Codex 的 agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- **OpenAI** — [解鎖 Codex harness：我們如何打造 App Server](https://openai.com/index/unlocking-the-codex-harness/)
- **Microsoft** — [VS Code 中 GitHub Copilot 背後的 coding harness](https://code.visualstudio.com/blogs/2026/05/15/agent-harnesses-github-copilot-vscode)
- **ByteDance** — [從補全到 Agentic Edit：Trae 在程式碼編輯上的實際應用與演進（簡體中文）](https://www.infoq.cn/article/ep5bs0fmyalbanwhohoe)

### 持續改進 harness

- **Cursor** — [持續改進我們的 agent harness](https://cursor.com/blog/continually-improving-agent-harness)
- **Replit** — [讓模型決定委派、成本級別與思考強度](https://frontier.replit.com/free-the-models/)
- **LangChain** — [固定模型，以 Trace 分析改進 Harness](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering)
- **Google** — [以 Behavioral Evals 保護 Harness 的重要行為](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/)

### 長時間執行與執行架構

- **Anthropic** — [為長時間執行的 Agents 設計有效的 Harness](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- **Anthropic** — [長時間應用程式開發的 Harness 設計](https://www.anthropic.com/research/harness-design-long-running-apps)
- **Anthropic** — [擴充 Managed Agents：將推理核心與執行工具分離](https://www.anthropic.com/research/managed-agents)
- **Anthropic** — [重新思考 Claude Code 的最佳實務](https://claude.dev/blog/rethinking-claude-code-best-practices/)

### 多 agent 與編排

- **Stripe** — [Stripe 的付款方式工廠：協調 Agents，完成重複但各有差異的整合](https://stripe.dev/blog/stripes-payment-method-factory-orchestrating-agents-for-repeated-custom-integrations)
- **Cognition** — [哪些多 Agent 模式在實務中有效](https://cognition.com/blog/multi-agents-working)
- **Cognition** — [歷史對照：多 Agent 的上下文與決策一致性](https://cognition.com/blog/dont-build-multi-agents)
- **Anthropic** — [我們如何打造多 agent 研究系統](https://www.anthropic.com/research/multi-agent-research-system)
- **Anthropic** — [打造有效的 AI agents](https://www.anthropic.com/research/building-effective-agents)
- **Google Cloud** — [設計更好的迴圈：如何為多 agent 寫程式建立可靠的護欄](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding/)

### 開源框架

- **Vercel** — [介紹 eve](https://vercel.com/blog/introducing-eve)
- **LangChain** — [用於公司內部 Coding Agents 的開源框架](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents)
- **GitHub** — [Copilot Fusion：程式開發 agents 排名第一，成本僅三分之一](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)
- **Anthropic** — [解開 agent harness 的束縛：該避免的常見反模式](https://claude.dev/blog/unhobbling-agent-harnesses/)
- **Cloudflare** — [開源全新的 security-audit skill：根據我們找到與漏掉的 bug 打造](https://blog.cloudflare.com/new-security-audit-skill/)
- **Meituan** — [讓 Agent「看懂」業務資料：本體（Ontology）在搜尋營運中的探索與實踐（簡體中文）](https://tech.meituan.com/2026/12/10/Agent-Ontology-in-meituan.html)
- **Salesforce** — [自主式 AI agents 解鎖隱藏的效能提升：serving 吞吐量提升 3 倍、訓練記憶體減少 39%](https://engineering.salesforce.com/autonomous-ai-agents-unlock-hidden-performance-gains-3x-serving-throughput-39-less-training-memory/)

## Context 與知識

怎麼把公司知識、playbook 與 skills 寫進 repo，讓 agent 找得到、用得了。

### 規則檔、skill 與工具

- **LinkedIn** — [具備情境的 Agent 工作手冊與工具：LinkedIn 如何讓 AI Coding Agents 理解組織知識](https://www.linkedin.com/blog/engineering/ai/contextual-agent-playbooks-and-tools-how-linkedin-gave-ai-coding-agents-organizational-context) · [演講：500 項 Skills，零微調](https://ai.engineer/talks/9wZpvF3QleU-500-skills-zero-fine-tuning-linkedins-playbook)
- **LINE Yahoo** — [以 APM 把 Skills、指示與 MCP 設定分發到團隊（日文）](https://techblog.lycorp.co.jp/ja/20260930a)
- **Pinterest** — [工程師的 AI Skill 改善指南：建立測試流程，優化任意 Repo 或 Skill 的 Agent 表現](https://medium.com/pinterest-engineering/an-engineers-guide-to-better-ai-skills-implementing-a-testing-process-to-optimize-agent-a000c9c9abcd)
- **Datadog** — [Datadog 如何為 Claude Code 打造「通用機床」](https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code)
- **Salesforce** — [強化 AI Agents：20 分鐘建立以 Git 為基礎的工程知識框架](https://engineering.salesforce.com/supercharging-ai-agents-build-a-git-based-engineering-knowledge-framework-in-20-minutes/)
- **Stripe** — [對 AI agent 輕聲細語是沒用的](https://stripe.dev/blog/ai-steering-experiments)
- **Mercari** — [馴服 Mercari Web monorepo 裡的 agents](https://engineering.mercari.com/en/blog/entry/20251030-taming-agents-in-the-mercari-web-monorepo/)
- **Anthropic** — [用 agents 為 agents 開發好用的工具](https://www.anthropic.com/research/writing-tools-for-agents)

### 記憶與知識檢索

- **Notion** — [Notion Lore：共享記憶如何保持有用](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion)
- **Meta** — [Meta 如何用 AI 梳理大規模資料 Pipeline 中的隱性團隊知識](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/)
- **GitHub** — [為 GitHub Copilot 打造 agentic 記憶系統](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)
- **LINE Yahoo** — [把團隊的記憶變成可搜尋之後，就能把整個任務交給 AI 了（日文）](https://techblog.lycorp.co.jp/ja/20260929a)
- **Anthropic** — [agent 記憶的組成](https://www.anthropic.com/research/components-of-agent-memory)
- **GitHub** — [如果你的資料分析 agent 能在請求之間持續學習會如何？Qubot 的兩個學習迴圈](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)

### Context engineering 與工作流程

- **Spotify** — [背景 Coding Agents：上下文工程（Honk 第二篇）](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2)
- **Asana** — [Asana：規格驅動開發，三個月後學到什麼](https://asana.com/inside-asana/spec-driven-development)
- **Shopify** — [介紹 Roast：輕鬆建立結構化 AI 工作流](https://shopify.engineering/introducing-roast)
- **Microsoft** — [在 Microsoft 為複雜人資工作調校 AI agents](https://www.microsoft.com/insidetrack/blog/tuning-ai-agents-for-complex-hr-work-at-microsoft/)
- **Manus** — [AI agents 的 context engineering：打造 Manus 學到的經驗](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- **HumanLayer** — [給 coding agents 的進階 context 工程](https://www.humanlayer.dev/blog/advanced-context-engineering)
- **Anthropic** — [AI agents 的有效 context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- **Figma** — [我們如何為 AI agents 打造資料生態系](https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/)
- **Google** — [Google 如何以 ADK 與 MCP 打造資料中心供應鏈 AI 平台](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)

## 執行環境與沙箱

遠端開發環境、sandbox、MCP gateway、身分與隔離，以及 agent 實際跑起來的那一層。

### 開發環境與 agent 執行平台

- **Shopify** — [深入 River 底層](https://shopify.engineering/under-the-river)
- **Shopify** — [我們為 AI Agents 打造了行動開發環境](https://shopify.engineering/remote-dev)
- **Temporal** — [Temporal Pi：中斷之後，先釐清哪些動作已經發生](https://temporal.io/blog/the-immortal-life-of-pi-running-the-pi-coding-agent-on-temporal)
- **Anthropic** — [重新設計 Anthropic 的原始碼版本控制](https://www.anthropic.com/research/redesigning-source-control)
- **Shopify** — [River 如何將安全修復工作推進到合併](https://shopify.engineering/river-vulnerability-remediation)
- **Coinbase** — [Coding Had a Concurrency Problem: How Mux Helped Solve It](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it)
- **Netflix / JetBrains** — [Netflix 如何運用 JetBrains IDE 程式理解能力，提升 AI coding agents 的效率](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/)

### 沙箱與權限控管

- **Anthropic** — [超越權限提示：讓 Claude Code 更安全、更自主](https://www.anthropic.com/engineering/claude-code-sandboxing)
- **Anthropic** — [我們如何打造 Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- **GitHub** — [深入解析 GitHub Agentic Workflows 的安全架構](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/)
- **Anthropic** — [我們如何在各產品中限制 Claude 的行動範圍](https://www.anthropic.com/engineering/how-we-contain-claude)
- **Cursor** — [為本機 agents 實作安全的 sandbox](https://cursor.com/blog/agent-sandboxing)
- **Netflix** — [隔離、觀察與控制 AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7)

### MCP 入口與工具存取

- **Uber** — [設計 MCP Gateway：Uber 的 MCP 管理平台](https://www.uber.com/us/en/blog/designing-mcp-gateway/)
- **Cloudflare** — [WriteGuard：為 MCP servers 提供細粒度控制](https://blog.cloudflare.com/mcp-portal-writeguard-private-beta/)
- **Pinterest** — [在 Pinterest 建立 MCP 生態系](https://medium.com/pinterest-engineering/building-an-mcp-ecosystem-at-pinterest-d881eb4c16f1)
- **DoorDash** — [How DoorDash Built a Centralized Gateway for AI Agent-Tool Access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/)
- **LINE Yahoo** — [Flava MCP Hub 的歷程：為 AI 時代鋪設管線（日文）](https://techblog.lycorp.co.jp/ja/20261203a)
- **freee** — [邁向 AI 驅動開發，freee 如何讓開發環境進化？（前篇）（日文）](https://developers.freee.co.jp/entry/ai-driven-development-01)
- **Anthropic** — [用 MCP 執行程式碼，打造更有效率的 agents](https://www.anthropic.com/research/code-execution-with-mcp)

### 安全、身分與隔離

- **Grab** — [Palana 第一篇：Grab 為何替自主 AI agents 建立安全平台](https://engineering.grab.com/palana-part-1-secure-platform-for-ai-agents) · [第二篇](https://engineering.grab.com/part-2-palana-architecture)
- **Uber** — [解決 AI agents 的身分危機](https://www.uber.com/us/en/blog/solving-the-agent-identity-crisis/)
- **Figma** — [我們如何保護 Figma 的多人協作 agent 平台](https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/)
- **Mercari** — [以安全的 Devin 管理機制推動 Mercari 的 AI 運用](https://engineering.mercari.com/en/blog/entry/20260403-secure-devin-management/)
- **LINE Yahoo** — [運用 LINE Yahoo AI Guardrails 實作外部護欄的完整指南（日文）](https://techblog.lycorp.co.jp/ja/20261216a)
- **Uber** — [如何保護 AI agents：從實際部署中學到的經驗](https://www.uber.com/us/en/blog/securing-ai-agents/)
- **LangChain** — [現行模型如何越界與不當行為：13 款模型的 agent 安全實測報告](https://www.langchain.com/blog/how-current-models-misbehave)

## 驗證、評測與 CI

eval、測試、AI code review、回饋迴路，以及用機制把品質變成可重跑的標準。

### AI code review

- **Cloudflare** — [大規模編排 AI 程式碼審查](https://blog.cloudflare.com/ai-code-review/)
- **Cloudflare** — [Cloudflare 如何使用 AI 落實工程規範](https://blog.cloudflare.com/engineering-standards-enforcement/)
- **Uber** — [uReview：Uber 可擴展且值得信賴的生成式 AI 程式碼審查](https://www.uber.com/us/en/blog/ureview/)
- **DoorDash** — [DoorDash 如何打造工程師願意採納的 AI Code Reviewer](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) · [續篇](https://careersatdoordash.com/blog/how-we-learned-to-trust-our-ai-code-reviewer-at-doordash/)
- **GitHub** — [更多 agents、更少盲點：深入 GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)
- **Recruit** — [審查意見由 AI 撰寫，由人挑選（日文）](https://blog.recruit.co.jp/data/articles/ai-review-skills/)
- **JetBrains** — [混用不同的 AI 供應商能改善程式碼審查嗎？](https://blog.jetbrains.com/research/2026/12/multi-code-review/)

### 測試與回饋迴圈

- **Spotify** — [背景 Coding Agents：透過強健的回饋迴圈取得可預期結果（Honk 第三篇）](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)
- **Replit** — [Replit：把實際操作接回代理的自我測試](https://frontier.replit.com/automated-self-testing/)
- **Airbnb** — [使用 LLM 加速大規模測試遷移](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/)
- **Slack** — [Agent 測試：Agents 在端到端測試架構中適合扮演什麼角色](https://slack.engineering/agentic-testing-where-agents-fit-in-the-e2e-testing-stack/)
- **Spotify** — [AI 改變了 Spotify 的開發方式：加速交付後，我們學到並修正了哪些品質問題](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity)
- **Anthropic** — [Claude Code 團隊如何思考驗證](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
- **Money Forward** — [用 AI 讓驗證可以重複執行：一個小團隊、三個產品](https://global.moneyforward-dev.jp/2026/11/18/making-verification-repeatable-with-ai/)
- **Ant Group** — [AI Coding 的下一步不是寫得更快，而是可驗收：螞蟻數科 Harness 工程實踐（簡體中文）](https://www.infoq.cn/article/A2IFuW8yiYhRqXizT5Uu)
- **Meituan** — [用 Agent 評測的思維管理 AI Coding——31 萬行程式碼 AI 重構的實踐（簡體中文）](https://tech.meituan.com/2026/05/07/Agent-AI-Coding.html)
- **Meituan** — [如何在「不能出錯」的系統裡使用 AI Coding？分散式儲存實踐與邊界（簡體中文）](https://tech.meituan.com/2026/10/29/AI-Coding-IN-Distributed-Storage-System.html)
- **Meituan** — [AI Coding 與單元測試的協同進化：從驗證到驅動（簡體中文）](https://tech.meituan.com/2025/12/05/AI-Coding-Unit-Testing.html)
- **Replit** — [我們如何重建計費系統並用 agent swarm 驗證帳務數學](https://frontier.replit.com/rebuilding-replit-billing)
- **LINE Yahoo** — [讓團隊也能重現交給 AI agent 的「例行檢查」（日文）](https://techblog.lycorp.co.jp/ja/20261223c)

### 評測與 benchmark

- **Uber** — [Uber：把 Skill 當成持續維護的團隊能力](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)
- **Datadog** — [Datadog：讓事故評測保留真實雜訊](https://www.datadoghq.com/blog/engineering/bits-ai-eval-platform/)
- **Elastic** — [Elastic：用可重複量測驗收代理的效能修改](https://www.elastic.co/search-labs/blog/ai-code-optimization-elasticsearch-agent-harness)
- **Grab** — [Grab Bench：以符合 Grab 真實情境的正式環境工作評估 AI](https://engineering.grab.com/grab-bench-evaluating-ai)
- **Airbnb** — [Airbnb 如何評測 coding 模型](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/)
- **Anthropic** — [關於近期 Claude Code 品質回報的說明](https://www.anthropic.com/engineering/april-23-postmortem)
- **Anthropic** — [量化 agentic coding eval 中的基礎設施雜訊](https://www.anthropic.com/engineering/infrastructure-noise)
- **Ramp** — [把瀏覽器自動化當成程式碼最佳化問題](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem)
- **Anthropic** — [搞懂 AI agents 的 evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- **Uber** — [Uber SWE Benchmark：用我們自己已合併的 pull requests 為 coding agents 評分](https://www.uber.com/us/en/blog/uber-swe-benchmark/)

### 資安與故障診斷

- **Figma** — [Figma 如何運用 Agents 提早找出安全弱點](https://www.figma.com/blog/how-figma-stays-ahead-of-vulnerabilities-with-agents/)
- **Figma** — [我們如何運用 Agents 保護 Figma 的內部系統](https://www.figma.com/blog/how-we-secure-figmas-internal-systems-with-agents/)
- **Netflix** — [以 Pensive AI 提升故障診斷的可靠性](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015)
- **Google Cloud** — [打造能證明修補有效、並從經驗中進步的 bug 修復 agent](https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale/)
- **Anthropic** — [我們的 PR 每 45 天翻倍：code review 如何跟上](https://claude.dev/blog/our-prs-doubled-every-45-days/)
- **Grab** — [第 1 部分：像考試一樣為分析型 agent 評分](https://engineering.grab.com/part-1-grading-an-analytics-agent)
- **Microsoft (VS Code)** — [VS Code Sweeper：審查 25,000 個 issue，以及我們何時讓 bot 關閉一個 issue](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper)
- **Meta** — [探索運用 AI 輔助發掘隱私漏洞](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/)
- **LINE Yahoo** — [將 AI agent 導入事件調查的實戰紀錄（日文）](https://techblog.lycorp.co.jp/ja/20261222a)
- **Replit** — [Replit 的自動駕駛資安（上）：以即時核心事件與自主資安 agent 守護基礎設施](https://frontier.replit.com/self-driving-security-at-replit-part-1)
- **Salesforce** — [AI 驅動的 SRE：Salesforce Commerce 工程團隊如何在流量高峰與 bot 攻擊下維持 99.999% 可用性](https://engineering.salesforce.com/ai-powered-sre-how-salesforce-commerce-engineering-sustained-99-999-availability-under-peak-traffic-and-bot-attacks/)

## 背景／非同步 coding agent

離開本機、在背景長時間跑、最後交回可審查 PR 的 coding agent。

- **Spotify** — [超過 1,500 個 PR 之後：Spotify 的背景 Coding Agent 之旅（Honk 第一篇）](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- **Ramp** — [我們為什麼打造自己的背景 Agent](https://engineering.ramp.com/post/why-we-built-our-background-agent)
- **Spotify** — [背景 Coding Agents：加速下游使用者的資料集遷移（Honk 第 4 篇）](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4)
- **DoorDash** — [Delegating Engineering Work To Cloud-Based Agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/)
- **DoorDash** — [一位工程師掌握長時間執行 Agents 的歷程](https://careersatdoordash.com/blog/engineers-journey-long-running-ai-agents/)
- **OpenAI** — [iFood 如何將 coding agents 擴展到 15,000 個 repository](https://openai.com/business/customer-stories/ifood)
- **OpenAI** — [Sierra 用 Codex 在 2 天內完成 3 個月的工作](https://openai.com/business/customer-stories/sierra-internal-ai-codex)
- **OpenAI** — [用 Codex 執行長時間任務](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex/)
- **Anthropic** — [用一組平行運作的 Claude 打造 C 編譯器](https://www.anthropic.com/engineering/building-c-compiler)
- **SmartHR** — [靠 AI 驅動開發，velocity 花一年翻倍、接著一個月變成五倍：開發流程自動化，以及跨入需求定義階段（日文）](https://tech.smarthr.jp/entry/2026/12/02/170145)
- **Slack** — [Speck：我們把 agent 搬到工作所在之處，而不是把工作搬走](https://slack.engineering/speck-we-moved-the-agent-not-the-work/)
- **LINE Yahoo** — [用 AI 自動化 Yahoo! News 的漏洞修復流程（日文）](https://techblog.lycorp.co.jp/ja/20261221b)

## 規模化營運與成本

用量上來之後的成本、遷移、技術債清理、平台營運與 CI/SCM 擴展。

### 平台營運

- **Uber** — [以 Uber 規模高效運作軟體工廠](https://www.uber.com/us/en/blog/efficient-software-factory/)
- **Grab** — [Agent 平台第一篇：我們如何協助 Grab 大規模建置與執行 AI Agents](https://engineering.grab.com/how-grab-builds-and-runs-ai-agents-at-scale)
- **Salesforce** — [Salesforce 如何將大規模 AI 生產力導入日常運作](https://engineering.salesforce.com/how-salesforce-engineering-operationalized-ai-productivity-at-scale/)
- **Harness** — [當寫程式不再是瓶頸：為 AI Agents 擴充原始碼版本控制與 CI](https://www.harness.io/blog/when-code-stops-being-the-bottleneck)
- **Netflix** — [Netflix 如何看清 GenAI 請求的內部運作](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a)
- **Salesforce** — [AI Agent 平台：做出 agent 很容易，在正式環境穩定運作需要平台](https://engineering.salesforce.com/ai-agent-platforms-building-agents-is-easy-running-them-in-production-takes-a-platform/)

### 程式遷移與技術債

- **Uber** — [用 AI 刪除程式碼：Uber 的 agent 技術債清理實務](https://www.uber.com/us/en/blog/ai-code-cleanup/)
- **Grab** — [用 AI 擴大 Distroless 的採用範圍](https://engineering.grab.com/scaling-out-distroless-adoption-with-ai)
- **Google** — [使用 AI 加速程式碼遷移](https://research.google/blog/accelerating-code-migrations-with-ai/)
- **Google** — [開創 AI 輔助程式碼遷移：Google 如何讓 TensorFlow 到 JAX 的遷移加快六倍](https://cloud.google.com/blog/topics/developers-practitioners/6x-faster-migration-from-tensorflow-to-jax)
- **Slack** — [結合傳統技巧與新能力：Slack 如何以 AI 將 Enzyme 測試轉換為 React Testing Library](https://slack.engineering/balancing-old-tricks-with-new-feats-ai-powered-conversion-from-enzyme-to-react-testing-library-at-slack/)
- **Anthropic** — [遷移我們的 Messages API 到 Rust](https://www.anthropic.com/research/migrating-api-to-rust)
- **DeNA** — [用 Devin AI 挑戰由 AI 工程師執行的舊版 API 移轉（DeNA 基礎設施 SRE）（日文）](https://engineering.dena.com/blog/2025/12/legacy-code-migration-using-devin/)

### 成本與效能

- **Cloudflare** — [持續細查與優化，讓我們的推論帳單減少 68%](https://blog.cloudflare.com/obsessive-inference-optimization/)
- **Datadog** — [從手動調校 Go 到自動優化程式碼：打造 BitsEvolve](https://www.datadoghq.com/blog/engineering/self-optimizing-system/)
- **LINE Yahoo** — [如何比較 Agent 的成本與成果（日文）](https://techblog.lycorp.co.jp/ja/20261111b)
- **Pinterest** — [共享資金池、個人上限：Pinterest 如何為 AI 工具編列預算](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae)
- **freee** — [用數字回顧 freee 的 AI 驅動開發（後篇）（日文）](https://developers.freee.co.jp/entry/ai-driven-development-2025-report)
- **Meta** — [從領域專業到 AI agents：Meta 如何大規模最佳化廣告推論叢集](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/)
- **Shopify** — [距離黑色星期五 90 天：用 Rust 重寫 Shopify 的 Storefront Renderer](https://shopify.engineering/rust)
- **JetBrains** — [以效率拉近前沿差距：自架 Junie Lite 的正式環境實戰](https://blog.jetbrains.com/ai/2026/12/bridging-the-frontier-with-efficiency-self-hosting-junie-lite/)

## 組織導入與治理

團隊怎麼推廣、怎麼治理、AI-native 工程組織怎麼運作。

### 導入與工作方式

- **Block** — [Block 如何推動 AI 輔助開發](https://engineering.block.xyz/blog/ai-assisted-development-at-block)
- **Grab** — [Grab 使用 Cursor 的採用情況與影響](https://engineering.grab.com/cursor-at-grab-adoption-and-impact)
- **Microsoft** — [打造前沿企業：分享我們的 AI 原生軟體開發方式](https://www.microsoft.com/insidetrack/blog/engineering-the-frontier-firm-sharing-our-ai-native-approach-to-software-development/)
- **Meta** — [Meta 如何以 AI 原生工程方式打造 Forum](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/)
- **Coinbase** — [Coinbase 押注以 agent 為先的開發方式](https://linear.app/customers/coinbase)
- **Anthropic** — [Anthropic 各團隊如何使用 Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
- **Salesforce** — [擁抱 AI：少寫程式碼如何讓工程速度提升 10 倍](https://engineering.salesforce.com/embracing-ai-how-writing-less-code-accelerated-engineering-by-10x/)
- **LINE Yahoo** — [從老舊專案轉型為 AI 主導型專案的 AX 路線圖（日文）](https://techblog.lycorp.co.jp/ja/20260706b)
- **Kuaishou** — [3 年、1 萬人，快手技術團隊首次有系統地揭露 AI 研發典範升級歷程（簡體中文）](https://www.infoq.cn/article/9rX1Ov951gKtaTmQb8Jq)
- **Microsoft** — [預設部署、治理內建：微軟如何用 AI 加速功能釋出](https://www.microsoft.com/insidetrack/blog/deployment-by-default-governance-by-design-using-ai-to-speed-up-feature-releases-at-microsoft/)

### 開發工具與體驗

- **Datadog** — [Datadog 用 AI 打造的三項內部工具：改善開發者體驗與系統效能](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/)
- **Coinbase** — [Tools for Developer Productivity at Coinbase](https://www.coinbase.com/blog/Tools-for-Developer-Productivity-at-Coinbase)
- **Coinbase** — [Automating Figma-to-Code at Coinbase](https://www.coinbase.com/blog/automating-figma-to-code-at-coinbase)
- **Spotify** — [寫程式已不再是限制：Spotify 如何為團隊與 agents 擴展開發者體驗](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)
- **Cloudflare** — [我們如何透過 Cloudflare OS 重新思考 Cloudflare 的工作方式](https://blog.cloudflare.com/how-we-use-ai-with-cloudflare-os/)
- **OpenAI** — [留在決策迴圈裡：衡量 agent 主導 AI 研究中的人類監督](https://openai.com/index/human-oversight-of-ai-research)

## 🥔 Poteto

Lauren Tan（poteto），[pstack](https://github.com/cursor/plugins/tree/main/pstack) 的作者，寫怎麼讓 agent 自己驗證成果：實際操作 app、留下影片和截圖當證據，糾正過的事寫成自動檢查。

- **Cursor** — [可以信任的迴圈](https://x.com/poteto/status/2069824386283319343) · [前篇：我怎麼用 Cursor](https://x.com/poteto/status/2058975157503570132)
- **SpaceXSI** — [pstack 完整指南（上）：讓 agent 自己驗證](https://x.com/poteto/status/2094457600259842065) · [下篇：用程式碼做規劃](https://x.com/poteto/status/2097732320606507506)
- **SpaceXSI** — [所有程式碼都是垃圾（除了我的）（演講）](https://www.youtube.com/watch?v=O_zcc6Xl12g)

## 附錄：官方文件與工具（參考用，不計入文章數）

以下是官方產品文件、開源工具與安裝指南（持續更新的活文件），僅供參考，不計入上方的文章數。

- **Shopify** — [Shopify Roast：結構化 AI 工作流專案](https://github.com/Shopify/roast) · [v1.0.0 發布](https://github.com/Shopify/roast/releases/tag/v1.0.0)
- **LangChain** — [LangChain Open SWE 開源專案](https://github.com/langchain-ai/open-swe) · [安裝指南](https://github.com/langchain-ai/open-swe/blob/main/docs/INSTALLATION.md)
- **Anthropic** — [Claude Code 術語表](https://code.claude.com/docs/en/glossary)
- **Anthropic** — [透過 Skills 擴充 Claude 的能力](https://code.claude.com/docs/en/skills)
- **Anthropic** — [透過 MCP 將 Claude Code 連接到工具](https://code.claude.com/docs/en/mcp)

## 授權

本專案的摘要與整理內容採用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權。
文中連結的原文版權屬於各原作者，不在此授權範圍內。
