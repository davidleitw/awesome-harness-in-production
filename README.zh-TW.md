# [![Awesome Harness in Production](assets/banner.png)](https://github.com/davidleitw/awesome-harness-in-production) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md)

整理各家公司在正式環境怎麼打造 AI agent 的 harness。清單會持續追蹤各家的工程部落格，有新文章就補進來。

185 篇文章 · 57 家公司 · 已讀 1 篇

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

- OpenAI: [Harness engineering：在 agent-first 世界中運用 Codex](#pick-openai-com-index-harness-engineering)
- Cloudflare: [我們建在自家平台上的內部 AI 工程技術堆疊](#pick-blog-cloudflare-com-internal-ai-engineering-stack)
- Cursor: [持續改進我們的 agent harness](#pick-cursor-com-blog-continually-improving-agent-harness)
- Shopify: [打造比模型更長壽的 agentic harness](#pick-shopify-engineering-building-an-agentic-harness-that-outlast)
- Shopify: [深入 River 底層](#pick-shopify-engineering-under-the-river)
- Dropbox: [Dropbox Nova：把 agent 修補接上固定的驗證與交付流程](#pick-dropbox-tech-machine-learning-introducing-nova-our-internal)
- Stripe: [Minions：Stripe 一次交付、端到端的 Coding Agents](#pick-stripe-dev-blog-minions-stripes-one-shot-end-to-end-coding-a)
- Spotify: [超過 1,500 個 PR 之後：Spotify 的背景 Coding Agent 之旅（Honk 第一篇）](#pick-engineering-atspotify-com-2025-11-spotifys-background-coding)

## Harness 架構與設計

怎麼設計 agent 的執行框架、任務拆解、多 agent 協作，以及讓 harness 比模型更長壽。

### 公司內部 agent 平台

- <a id="pick-openai-com-index-harness-engineering"></a>[Harness engineering：在 agent-first 世界中運用 Codex](https://openai.com/index/harness-engineering/) - OpenAI。以儲存庫文件與架構檢查引導 Codex 開發內部產品，儲存庫達約百萬行。
  - 摘要：OpenAI 一個團隊從空 repo 開始，規定人不手寫任何程式碼，5 個月由 Codex 寫出約 100 萬行、合併約 1,500 個 PR（3 位工程師，後來 7 位，平均每人每天 3.5 個 PR）。人的工作變成：agent 卡住時找出缺了什麼能力，再讓 Codex 自己補進 repo。做法分四塊：
    - context：AGENTS.md 只寫約 100 行當目錄，細節放在 docs/，agent 需要時再去找；Slack 上的討論、沒寫下來的共識都要寫進 repo，不然 agent 看不到。
    - 規範：每個業務領域固定分層、只能單向依賴，用自訂 lint 和結構測試檢查；lint 錯誤訊息直接寫怎麼修。
    - 驗證：每個 worktree 各開一份 app 和一整套 log、metrics、traces 工具，agent 用 Chrome DevTools 操作 UI，查「啟動有沒有少於 800ms」這類指標，任務結束一起拆掉。
    - 合併：agent 互相 review，擋住合併的關卡很少；產量夠高時，事後修正比等待便宜。

    代價是 agent 會照抄 repo 裡既有的爛寫法。團隊曾經每週五整天人工清理，後來改成把 golden principles 寫進 repo，由背景 agent 定期掃描、開小的重構 PR。原文也說這套高度依賴這個 repo 的投入，不能假設舊 codebase 直接套用。
  - 心得：agent 能不靠人長時間運作，要靠三樣東西：context 讓它知道該做什麼，lint 和 test 檢查它寫得合不合規，可觀測性給它跑起來的證據。這三樣還要定期清理，不然 agent 會把走樣的部分當範例複製下去。
  - 值得思考：已經累積大量舊程式碼的專案，要怎麼一步步搭起這套 harness？
- <a id="pick-blog-cloudflare-com-internal-ai-engineering-stack"></a>[我們建在自家平台上的內部 AI 工程技術堆疊](https://blog.cloudflare.com/internal-ai-engineering-stack/) - Cloudflare。以 AI Gateway、共用 MCP、參考 Backstage 產生的儲存庫指引及自動審查打造內部 AI 開發平台。
- <a id="pick-shopify-engineering-building-an-agentic-harness-that-outlast"></a>[打造比模型更長壽的 agentic harness](https://shopify.engineering/building-an-agentic-harness-that-outlasts-the-model) - Shopify。用 Dispatch 平行掃描逾 80 個應用程式的漏洞，後續只重掃變更。
- <a id="pick-dropbox-tech-machine-learning-introducing-nova-our-internal"></a>[Dropbox Nova：把 agent 修補接上固定的驗證與交付流程](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents) - Dropbox。Nova 以隔離的程式碼快照及服務專屬 context 提出 CI 修正，由平台管理驗證與分支發布。
- <a id="pick-stripe-dev-blog-minions-stripes-one-shot-end-to-end-coding-a"></a>[Minions：Stripe 一次交付、端到端的 Coding Agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) - Stripe。Minions 在隔離環境透過 MCP 取得 context，最多跑兩輪 CI，每週產出逾千件獲合併的 PR。另見 [第二篇](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)。
- [LINE：從個人 Agent 到可重用的團隊工作（日文）](https://techblog.lycorp.co.jp/ja/20261116b) - LINE Yahoo。Agent Cluster 在 sandbox 執行用戶端開發流程，由 CI 建置，10 月任務量為 7 月的 31.6 倍。
- [「Hi @s」：我們如何打造公司的 Agent Harness](https://www.sanity.io/engineering/how-we-built-our-company-agent-harness) - Sanity。打造共用 harness，將請求分派給以文件定義的 agent，並在中斷後接續執行。
- [AirDev：我們如何教 AI agents 交付正式環境程式碼](https://careers.airwallex.com/blog/airdev-ai-agents/) - Airwallex。打造 AirDev，在隔離環境實作及測試範圍明確的工程任務，再送出合併請求供人工審查。
- [當 Agent 遇上瀏覽器：打造瀏覽器原生 Agent](https://www.linkedin.com/blog/engineering/ai/where-agents-meet-the-browser-building-a-browser-native-agent) - LinkedIn。打造瀏覽器 agent，以串流傳送工具請求給擴充功能，由它操作已開啟的分頁並回傳結果。
- [用兩個指令把 AI 驅動開發變成組織標準：Claude Code × Codex 從設計做到測試（日文）](https://techblog.zozo.com/entry/ai-development-two-commands) - ZOZO。以兩個指令從 Jira 啟動開發並依進度續作，由 Codex 獨立審查 Claude Code 的成果。
- [AI 寫程式碼飛快，為何交付沒有變快？小紅書 Muse 的 Agentic 架構實踐（簡體中文）](https://www.infoq.cn/article/l88X1azz8wfwphDyECoP) - Xiaohongshu。Muse 結合動態 agent 分工、各階段 hook 與持久化任務狀態，驗證並接續長時間開發任務。
- [在 Pinterest 打造內部資料科學 agent](https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4) - Pinterest。打造 Dash，利用團隊 context 查詢及解讀內部資料，並提供 SQL 與工具呼叫紀錄供檢視。
- [用 AI agent 探索候選模型：哪些事交給它，哪些事沒交給它（日文）](https://techblog.zozo.com/entry/ai-agent-model-exploration) - ZOZO。由 agent 提出行銷增益模型方案，再以獨立管線評估約 200 個候選方案。
- [從提示詞到解決方案：Uber 30,000 個由 AI 打造的應用程式背後的平台](https://www.uber.com/us/en/blog/ai-vibe-coding/) - Uber。員工用 Vibe 打造 3 萬個內部應用程式，MCP 呼叫公司服務時沿用使用者既有權限。
- [以 AI agent 自動化從漏洞資訊到影響調查與通知的流程（日文）](https://techblog.lycorp.co.jp/ja/20261222b) - LINE Yahoo。自動分流漏洞通報，比對技術清單與每日組態快照，依調查結果和通報來源發送通知。
- [Claude 不只產生程式碼：打造可大規模運作的自主工程架構](https://engineering.salesforce.com/claude-beyond-code-generation-architecting-autonomous-engineering-at-scale/) - Salesforce。EngOS 在儲存庫已有流程時沿用該流程，初期為 56% 的工單自動建立 PR。

### 產品 harness 的內部設計

- [拆解 Codex 的 agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) - OpenAI。說明 Codex CLI 如何透過 Responses API 回傳工具結果，並隨對話增長壓縮 context。
- [解鎖 Codex harness：我們如何打造 App Server](https://openai.com/index/unlocking-the-codex-harness/) - OpenAI。以雙向 JSON-RPC 介接 Codex harness，支援事件串流、保存對話及請求用戶端核准。
- [VS Code 中 GitHub Copilot 背後的 coding harness](https://code.visualstudio.com/blogs/2026/05/15/agent-harnesses-github-copilot-vscode) - Microsoft。打造 VSC-Bench，在可重現的 VS Code 工作區測試 GitHub Copilot 流程，合併前評估 harness 變更。
- [從補全到 Agentic Edit：Trae 在程式碼編輯上的實際應用與演進（簡體中文）](https://www.infoq.cn/article/ep5bs0fmyalbanwhohoe) - ByteDance。Trae 的 Chat 用 Apply 套用建議修改，Builder 用 Search/Replace 精準編輯多個檔案。

### 持續改進 harness

- <a id="pick-cursor-com-blog-continually-improving-agent-harness"></a>[持續改進我們的 agent harness](https://cursor.com/blog/continually-improving-agent-harness) - Cursor。以警示與每週調查追蹤工具呼叫錯誤，一次集中改善期間，非預期錯誤降至約十分之一。
- [讓模型決定委派、成本級別與思考強度](https://frontier.replit.com/free-the-models/) - Replit。採自主委派的 Replit Agent 在 DeepSWE 與 Terminal-Bench 分別領先單一工作 agent 基準 11、16 個百分點。
- [固定模型，以 Trace 分析改進 Harness](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering) - LangChain。固定模型，依追蹤紀錄調整 harness，使 Deep Agents 的 Terminal-Bench 2.0 分數從 52.8% 升至 66.5%。
- [以 Behavioral Evals 保護 Harness 的重要行為](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/) - Google。搭配端對端基準測試與行為評估，在修改 harness 時檢查工具呼叫等中間動作。

### 長時間執行與執行架構

- [為長時間執行的 Agents 設計有效的 Harness](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) - Anthropic。用功能清單與進度檔跨 context 視窗接續開發，每次實作並測試一項功能。
- [長時間應用程式開發的 Harness 設計](https://www.anthropic.com/research/harness-design-long-running-apps) - Anthropic。將開發分為規劃、實作與瀏覽器評估，再用 Opus 4.6 測試各階段是否仍有作用。
- [擴充 Managed Agents：將推理核心與執行工具分離](https://www.anthropic.com/research/managed-agents) - Anthropic。分離 harness、sandbox 與工作階段狀態，讓替換的 harness 可從持久化事件紀錄接續執行。
- [重新思考 Claude Code 的最佳實務](https://claude.dev/blog/rethinking-claude-code-best-practices/) - Anthropic。說明如何為 Claude Code 設定 sandbox 限制、驗收測試與合併前必須通過的 CI 檢查。

### 多 agent 與編排

- [Stripe 的付款方式工廠：協調 Agents，完成重複但各有差異的整合](https://stripe.dev/blog/stripes-payment-method-factory-orchestrating-agents-for-repeated-custom-integrations) - Stripe。以 agent 規劃、隔離實作，並在供應商提供 sandbox 時測試，將付款方式整合縮至兩到六週。
- [哪些多 Agent 模式在實務中有效](https://cognition.com/blog/multi-agents-working) - Cognition。發現獨立審查 agent 能找出細微錯誤，由單一開發 agent 保留 context 並修改程式碼。
- [歷史對照：多 Agent 的上下文與決策一致性](https://cognition.com/blog/dont-build-multi-agents) - Cognition。說明 context 共享不足如何造成 agent 決策衝突，並建議採用單執行緒 agent 保留 context。
- [我們如何打造多 agent 研究系統](https://www.anthropic.com/research/multi-agent-research-system) - Anthropic。打造研究系統，由主 agent 規劃搜尋、分派平行探索並彙整子 agent 的發現。
- [打造有效的 AI agents](https://www.anthropic.com/research/building-effective-agents) - Anthropic。比較提示詞串接、路由等固定流程與依環境回饋調整的自主 agent。
- [設計更好的迴圈：如何為多 agent 寫程式建立可靠的護欄](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding/) - Google Cloud。以逾 1,300 次執行測試多 agent 程式開發護欄，涵蓋 CI 隱藏檢查、變異測試及跨模型家族審查。

### 開源框架

- [介紹 eve](https://vercel.com/blog/introducing-eve) - Vercel。eve 將 agent 定義為可版控的目錄，各有專用 sandbox，每段對話皆有可續接的工作階段。
- [用於公司內部 Coding Agents 的開源框架](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents) - LangChain。Open SWE 以 Deep Agents 為底，整合隔離的雲端 sandbox、儲存庫指示與 Slack、Linear、GitHub 任務入口。
- [Copilot Fusion：程式開發 agents 排名第一，成本僅三分之一](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) - GitHub。Copilot Fusion 逐輪選擇流程，預設沿用主模型以保留 context 快取。
- [解開 agent harness 的束縛：該避免的常見反模式](https://claude.dev/blog/unhobbling-agent-harnesses/) - Anthropic。客服基準測試中，稽核提示詞與 harness 並移除刻意植入的反模式後，單張工單平均成本約降 23%。
- [開源全新的 security-audit skill：根據我們找到與漏掉的 bug 打造](https://blog.cloudflare.com/new-security-audit-skill/) - Cloudflare。開源的 security-audit-skill 分段審查程式碼，盲測找出十個已知漏洞中的七個。
- [讓 Agent「看懂」業務資料：本體（Ontology）在搜尋營運中的探索與實踐（簡體中文）](https://tech.meituan.com/2026/12/10/Agent-Ontology-in-meituan.html) - Meituan。以本體建立搜尋營運語意層，消融實驗中 agent 任務完成率由 31.7% 升至 85%。
- [自主式 AI agents 解鎖隱藏的效能提升：serving 吞吐量提升 3 倍、訓練記憶體減少 39%](https://engineering.salesforce.com/autonomous-ai-agents-unlock-hidden-performance-gains-3x-serving-throughput-39-less-training-memory/) - Salesforce。SFR Auto R&D 以 agent 平行執行最佳化實驗，SFR-RL 的 token 生成吞吐量最高達原本的 3.14 倍。

## Context 與知識

怎麼把公司知識、playbook 與 skills 寫進 repo，讓 agent 找得到、用得了。

### 規則檔、skill 與工具

- [具備情境的 Agent 工作手冊與工具：LinkedIn 如何讓 AI Coding Agents 理解組織知識](https://www.linkedin.com/blog/engineering/ai/contextual-agent-playbooks-and-tools-how-linkedin-gave-ai-coding-agents-organizational-context) - LinkedIn。CAPT 提供程式開發 agent 共用手冊與 MCP 工具，半年逾千名工程師使用。另見 [演講：500 項 Skills，零微調](https://ai.engineer/talks/9wZpvF3QleU-500-skills-zero-fine-tuning-linkedins-playbook)。
- [以 APM 把 Skills、指示與 MCP 設定分發到團隊（日文）](https://techblog.lycorp.co.jp/ja/20260930a) - LINE Yahoo。以 APM 清單集中管理 agent 技能、指示與 MCP 設定，發布至不同編輯器。
- [工程師的 AI Skill 改善指南：建立測試流程，優化任意 Repo 或 Skill 的 Agent 表現](https://medium.com/pinterest-engineering/an-engineers-guide-to-better-ai-skills-implementing-a-testing-process-to-optimize-agent-a000c9c9abcd) - Pinterest。以正反案例測試技能觸發，補充技能說明可改善兩款工具的觸發表現。
- [Datadog 如何為 Claude Code 打造「通用機床」](https://claude.com/resources/articles/how-datadog-built-a-universal-machine-tool-for-claude-code) - Datadog。Temper 的確定性核心在 agent 撰寫的行為、資料與授權契約通過四層驗證後執行契約。
- [強化 AI Agents：20 分鐘建立以 Git 為基礎的工程知識框架](https://engineering.salesforce.com/supercharging-ai-agents-build-a-git-based-engineering-knowledge-framework-in-20-minutes/) - Salesforce。以 Git 與知識圖譜打造 Second Brain，在 21 個領域知識庫串連工程決策與證據。
- [對 AI agent 輕聲細語是沒用的](https://stripe.dev/blog/ai-steering-experiments) - Stripe。模組化技能讓評測表現提升約 10%，阻斷式 API 錯誤促使 agent 更新請求中的 API 版本。
- [馴服 Mercari Web monorepo 裡的 agents](https://engineering.mercari.com/en/blog/entry/20251030-taming-agents-in-the-mercari-web-monorepo/) - Mercari。以 AGENTS.md 統一網站單一儲存庫的規範，並建議在架構變更時由 agent 提出文件更新。
- [用 agents 為 agents 開發好用的工具](https://www.anthropic.com/research/writing-tools-for-agents) - Anthropic。讓 agent 透過貼近實務的評估改進工具原型與說明，提高回傳內容的相關性與 token 使用效率。

### 記憶與知識檢索

- [Notion Lore：共享記憶如何保持有用](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion) - Notion。Lore 串連五個 Notion 資料庫，以 MCP 讀取共享記憶並在背景寫入新資訊。
- [Meta 如何用 AI 梳理大規模資料 Pipeline 中的隱性團隊知識](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/) - Meta。由逾 50 個 agent 將未曾記錄的資料管線知識寫成 59 份可視需要載入的檔案。
- [為 GitHub Copilot 打造 agentic 記憶系統](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/) - GitHub。在 GitHub Copilot 的 agent 間共享儲存庫記憶，使用前依目前分支驗證引用的程式碼。
- [把團隊的記憶變成可搜尋之後，就能把整個任務交給 AI 了（日文）](https://techblog.lycorp.co.jp/ja/20260929a) - LINE Yahoo。team-brain 以關鍵字與向量搜尋，為 Claude Code 回傳附出處的文件、程式碼、Slack 與工單搜尋結果。
- [agent 記憶的組成](https://www.anthropic.com/research/components-of-agent-memory) - Anthropic。說明如何透過背景回顧整合 agent 的跨工作階段筆記，並依合約審查等任務重整記憶。
- [如果你的資料分析 agent 能在請求之間持續學習會如何？Qubot 的兩個學習迴圈](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/) - GitHub。Qubot 每晚索引歷史查詢，每週以 PR 修正日誌中反覆出現的問題。

### Context engineering 與工作流程

- [背景 Coding Agents：上下文工程（Honk 第二篇）](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2) - Spotify。Honk 採用 Claude Code 執行遷移，以版控提示詞提供範例與預期結果，並限制工具。
- [Asana：規格驅動開發，三個月後學到什麼](https://asana.com/inside-asana/spec-driven-development) - Asana。以 /spec-driven 協調 Admin Console 設定的平行遷移，91% 的遷移作業審查後無須修改。
- [介紹 Roast：輕鬆建立結構化 AI 工作流](https://shopify.engineering/introducing-roast) - Shopify。Roast 用 YAML 與 Markdown 串接 AI 與確定性步驟，支援共享 context 與工作階段重播。
- [在 Microsoft 為複雜人資工作調校 AI agents](https://www.microsoft.com/insidetrack/blog/tuning-ai-agents-for-complex-hr-work-at-microsoft/) - Microsoft。以 Frontier Tuning 納入人資專業判斷，指定任務完成率從 13% 升至 87%。
- [AI agents 的 context engineering：打造 Manus 學到的經驗](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) - Manus。固定提示詞前綴以重用 KV-cache，將篇幅過大的觀察結果存成檔案供 agent 視需要讀取。
- [給 coding agents 的進階 context 工程](https://www.humanlayer.dev/blog/advanced-context-engineering) - HumanLayer。將研究與計畫濃縮為交接文件，讓 Claude Code 修正 30 萬行 Rust 程式碼庫中的問題。
- [AI agents 的有效 context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) - Anthropic。說明如何以按需檢索、壓縮、結構化筆記與子 agent 管理長程任務的 context。
- [我們如何為 AI agents 打造資料生態系](https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/) - Figma。Data OS 提供 agent 共享 context 與技能，分享須經人工核准，並以連結參照外部權威來源。
- [Google 如何以 ADK 與 MCP 打造資料中心供應鏈 AI 平台](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/) - Google。以 ADK 語意層整合逾百個供應鏈資料來源，透過 Remote MCP 提供先驗證再執行的 SQL 查詢工具。

## 執行環境與沙箱

遠端開發環境、sandbox、MCP gateway、身分與隔離，以及 agent 實際跑起來的那一層。

### 開發環境與 agent 執行平台

- <a id="pick-shopify-engineering-under-the-river"></a>[深入 River 底層](https://shopify.engineering/under-the-river) - Shopify。Aquifer 將 River 的 harness 與 sandbox 分離，並用 Postgres 保存工作階段事件以利復原。
- [我們為 AI Agents 打造了行動開發環境](https://shopify.engineering/remote-dev) - Shopify。Remote Dev 讓 River 在遠端 Mac 平行建置行動應用程式，並在 Mac 與 Linux 虛擬機分別執行 iOS 與 Android 模擬器。
- [Temporal Pi：中斷之後，先釐清哪些動作已經發生](https://temporal.io/blog/the-immortal-life-of-pi-running-the-pi-coding-agent-on-temporal) - Temporal。Pi 在 Temporal 上以共用工作階段檔案與 Git bundle 跨 Worker 恢復背景回合，並在重試工具前檢查現況。
- [重新設計 Anthropic 的原始碼版本控制](https://www.anthropic.com/research/redesigning-source-control) - Anthropic。Scion 以伺服器端變更集與按需簽出，支援代理程式在大型單一儲存庫開發。
- [River 如何將安全修復工作推進到合併](https://shopify.engineering/river-vulnerability-remediation) - Shopify。River 將資安修補測試綁定提交 SHA，並在工程師合併後確認漏洞已修復。
- [Coding Had a Concurrency Problem: How Mux Helped Solve It](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) - Coinbase。Mux 為每個開發代理程式配置獨立的 Git 工作樹、分支與終端機，讓任務並行。
- [Netflix 如何運用 JetBrains IDE 程式理解能力，提升 AI coding agents 的效率](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/) - Netflix / JetBrains。在 Java 與 Kotlin 基準測試中，JetBrains 程式碼分析功能通常讓開發代理程式的效率提升 20–30%。

### 沙箱與權限控管

- [超越權限提示：讓 Claude Code 更安全、更自主](https://www.anthropic.com/engineering/claude-code-sandboxing) - Anthropic。Claude Code 的 sandbox 限制檔案系統和網路存取，使內部權限提示減少 84%。
- [我們如何打造 Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode) - Anthropic。Claude Code auto mode 偵測工具輸出的提示詞注入，並以兩階段分類器審核擬執行的操作。
- [深入解析 GitHub Agentic Workflows 的安全架構](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/) - GitHub。工作流程的代理程式在隔離容器中執行，儲存庫寫入操作經暫存與審核後才執行。
- [我們如何在各產品中限制 Claude 的行動範圍](https://www.anthropic.com/engineering/how-we-contain-claude) - Anthropic。比較 Claude 的暫時性容器、例外操作須人工核准的本機 sandbox，以及本機虛擬機。
- [為本機 agents 實作安全的 sandbox](https://cursor.com/blog/agent-sandboxing) - Cursor。共用 sandbox API 採各平台的隔離機制，代理程式啟用 sandbox 後的暫停頻率比未啟用時低 40%。
- [隔離、觀察與控制 AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7) - Netflix。作業系統原生 sandbox 支援多種 harness，外部代理伺服器附加代理程式身分並管控網路流量。

### MCP 入口與工具存取

- [設計 MCP Gateway：Uber 的 MCP 管理平台](https://www.uber.com/us/en/blog/designing-mcp-gateway/) - Uber。MCP Gateway 探索既有 API，提供逾 5,000 個工具，並逐工具授權及遮蔽敏感資料。
- [WriteGuard：為 MCP servers 提供細粒度控制](https://blog.cloudflare.com/mcp-portal-writeguard-private-beta/) - Cloudflare。WriteGuard 依工具風險放行、標記或封鎖 MCP 呼叫，並記錄支援的寫入操作來自哪個代理程式工作階段。
- [在 Pinterest 建立 MCP 生態系](https://medium.com/pinterest-engineering/building-an-mcp-ecosystem-at-pinterest-d881eb4c16f1) - Pinterest。中央登錄服務記錄已核准的內部 MCP 伺服器，IDE 與聊天整合的月呼叫量據報逾 6.6 萬次。
- [How DoorDash Built a Centralized Gateway for AI Agent-Tool Access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/) - DoorDash。Agent Gateway 透過代理伺服器執行存取政策，並整合逾 200 個已登錄 MCP 伺服器的核准工具。
- [Flava MCP Hub 的歷程：為 AI 時代鋪設管線（日文）](https://techblog.lycorp.co.jp/ja/20261203a) - LINE Yahoo。Flava MCP Hub 以 stdio 代理將內部驗證設定從預估一週縮短至五分鐘內。
- [邁向 AI 驅動開發，freee 如何讓開發環境進化？（前篇）（日文）](https://developers.freee.co.jp/entry/ai-driven-development-01) - freee。以基於 Amazon Bedrock 的內部代理伺服器支援開發代理程式，並營運逾 20 個 MCP 伺服器。
- [用 MCP 執行程式碼，打造更有效率的 agents](https://www.anthropic.com/research/code-execution-with-mcp) - Anthropic。代理程式透過程式碼呼叫 MCP 工具，按需載入定義，並在結果進入模型 context 前篩選。

### 安全、身分與隔離

- [Palana 第一篇：Grab 為何替自主 AI agents 建立安全平台](https://engineering.grab.com/palana-part-1-secure-platform-for-ai-agents) - Grab。Palana 為每個代理程式配置獨立的 Kubernetes 命名空間，由出站代理注入憑證並執行政策。另見 [第二篇](https://engineering.grab.com/part-2-palana-architecture)。
- [解決 AI agents 的身分危機](https://www.uber.com/us/en/blog/solving-the-agent-identity-crisis/) - Uber。逐跳簽發短效權杖，保留原始請求者及整條代理程式身分鏈。
- [我們如何保護 Figma 的多人協作 agent 平台](https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/) - Figma。每位編輯者有獨立 sandbox，FigJWT 憑證綁定該 sandbox，且僅可存取目前檔案。
- [以安全的 Devin 管理機制推動 Mercari 的 AI 運用](https://engineering.mercari.com/en/blog/entry/20260403-secure-devin-management/) - Mercari。自製 Terraform provider 管理 Devin 組織與成員，並自動輪替 API 金鑰。
- [運用 LINE Yahoo AI Guardrails 實作外部護欄的完整指南（日文）](https://techblog.lycorp.co.jp/ja/20261216a) - LINE Yahoo。外部護欄偵測提示詞注入、遮蔽個資，並比對模型回答與來源文件。
- [如何保護 AI agents：從實際部署中學到的經驗](https://www.uber.com/us/en/blog/securing-ai-agents/) - Uber。正式環境依使用者意圖審核代理程式操作，並以影子測試與流量重播調整管控。
- [現行模型如何越界與不當行為：13 款模型的 agent 安全實測報告](https://www.langchain.com/blog/how-current-models-misbehave) - LangChain。以四種情境測試 13 款模型，發現未經授權的操作及不完整或誤導性的回報。

## 驗證、評測與 CI

eval、測試、AI code review、回饋迴路，以及用機制把品質變成可重跑的標準。

### AI code review

- [大規模編排 AI 程式碼審查](https://blog.cloudflare.com/ai-code-review/) - Cloudflare。以 OpenCode 為基礎的系統依變更風險分派專責代理程式並行審查，首 30 天執行 131,246 次審查。
- [Cloudflare 如何使用 AI 落實工程規範](https://blog.cloudflare.com/engineering-standards-enforcement/) - Cloudflare。審查代理程式套用 Cloudflare Codex 的結構化 RFC 規則，違反強制要求時可阻擋合併。
- [uReview：Uber 可擴展且值得信賴的生成式 AI 程式碼審查](https://www.uber.com/us/en/blog/ureview/) - Uber。uReview 由專責助理產生審查意見，經評分、篩選與去重後發布。
- [DoorDash 如何打造工程師願意採納的 AI Code Reviewer](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) - DoorDash。程式碼審查工具依變更選取 context，並用漏審案例及重大事故測試工具更新。另見 [續篇](https://careersatdoordash.com/blog/how-we-learned-to-trust-our-ai-code-reviewer-at-doordash/)。
- [更多 agents、更少盲點：深入 GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) - GitHub。Copilot code review 透過投票或代理程式彙整互補模型的獨立發現，以減少誤報。
- [審查意見由 AI 撰寫，由人挑選（日文）](https://blog.recruit.co.jp/data/articles/ai-review-skills/) - Recruit。Claude Code 技能將審查留言草稿分成四類，只發布審查者核准的留言。
- [混用不同的 AI 供應商能改善程式碼審查嗎？](https://blog.jetbrains.com/research/2026/12/multi-code-review/) - JetBrains。以最強兩個模型模擬完美篩選審查建議，IntelliJ Ultimate 的任務救回率跨供應商為 11%，同供應商為 6%。
- [AI 時代的大規模系統汰換 ── 開發加快後浮現的審查與驗證瓶頸（日文）](https://techblog.zozo.com/entry/ai-era-large-scale-replacement) - ZOZO。結帳流程汰換團隊如何因應 AI 加快實作後的程式碼審查、測試確認與問題追查瓶頸。

### 測試與回饋迴圈

- [背景 Coding Agents：透過強健的回饋迴圈取得可預期結果（Honk 第三篇）](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) - Spotify。Honk 在開 PR 前依元件執行檢查，LLM 評審否決約四分之一的工作階段。
- [Replit：把實際操作接回代理的自我測試](https://frontier.replit.com/automated-self-testing/) - Replit。Agent 3 委派子 agent 在保留狀態的 REPL 中執行 Playwright 瀏覽器測試。
- [使用 LLM 加速大規模測試遷移](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/) - Airbnb。透過自動驗證與 LLM 重試，六週內把近 3,500 個 Enzyme 測試檔遷移至 React Testing Library。
- [Agent 測試：Agents 在端到端測試架構中適合扮演什麼角色](https://slack.engineering/agentic-testing-where-agents-fit-in-the-e2e-testing-stack/) - Slack。逾 200 次端對端測試比較三種 Playwright 做法，MCP 在複雜流程中的失敗率最低。
- [AI 改變了 Spotify 的開發方式：加速交付後，我們學到並修正了哪些品質問題](https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity) - Spotify。變更量超出部分驗證措施的負荷，團隊加強防護、擴充回復能力，並追蹤行動版發布品質。
- [Claude Code 團隊如何思考驗證](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) - Anthropic。Claude Code 先執行低成本檢查，三輪未通過就請人工介入，並以過往事故評估自動審查。
- [用 AI 讓驗證可以重複執行：一個小團隊、三個產品](https://global.moneyforward-dev.jp/2026/11/18/making-verification-repeatable-with-ai/) - Money Forward。以 curl 為基礎的 Claude Code 技能建立短期測試工作階段，在合併前測試預覽環境中的應用程式。
- [AI Coding 的下一步不是寫得更快，而是可驗收：螞蟻數科 Harness 工程實踐（簡體中文）](https://www.infoq.cn/article/A2IFuW8yiYhRqXizT5Uu) - Ant Group。新 Rust 專案從第一天導入 harness，既有 C++ 專案則重建品質關卡。
- [用 Agent 評測的思維管理 AI Coding——31 萬行程式碼 AI 重構的實踐（簡體中文）](https://tech.meituan.com/2026/05/07/Agent-AI-Coding.html) - Meituan。團隊持續交付功能並重構 31 萬行的系統，將共通架構規範寫入開 PR 前的 AI 檢查。
- [如何在「不能出錯」的系統裡使用 AI Coding？分散式儲存實踐與邊界（簡體中文）](https://tech.meituan.com/2026/10/29/AI-Coding-IN-Distributed-Storage-System.html) - Meituan。分散式儲存團隊用 AI 審查與除錯，以測試、原始碼或日誌查證，並由人工確認根因。
- [AI Coding 與單元測試的協同進化：從驗證到驅動（簡體中文）](https://tech.meituan.com/2025/12/05/AI-Coding-Unit-Testing.html) - Meituan。三個案例用單元測試找出 AI 程式碼錯誤、保護既有行為，並在實作前定義需求。
- [我們如何重建計費系統並用 agent swarm 驗證帳務數學](https://frontier.replit.com/rebuilding-replit-billing) - Replit。多組 agents 測量 Bookie 效能，並用 Lean 驗證批次模型維持每次扣款金額與最終餘額。
- [讓團隊也能重現交給 AI agent 的「例行檢查」（日文）](https://techblog.lycorp.co.jp/ja/20261223c) - LINE Yahoo。搜尋前端 agents 送審前執行共用 CLI，並在 PR 附上預期與實際結果。

### 評測與 benchmark

- [Uber：把 Skill 當成持續維護的團隊能力](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) - Uber。團隊用真實提示詞比較啟用與停用技能的結果，衡量成效並決定淘汰哪些技能。
- [Datadog：讓事故評測保留真實雜訊](https://www.datadoghq.com/blog/engineering/bits-ai-eval-platform/) - Datadog。評測平台在隔離的模擬環境重現真實事故的調查情境，保留無關服務與背景錯誤。
- [Elastic：用可重複量測驗收代理的效能修改](https://www.elastic.co/search-labs/blog/ai-code-optimization-elasticsearch-agent-harness) - Elastic。Elasticsearch 最佳化 harness 篩選候選變更，再與基準版本成對測試驗證。
- [Grab Bench：以符合 Grab 真實情境的正式環境工作評估 AI](https://engineering.grab.com/grab-bench-evaluating-ai) - Grab。評測 harness 用合成或遮蔽敏感資訊的案例評估貼近正式環境的任務，並用隱藏測試找出取巧做法。
- [Airbnb 如何評測 coding 模型](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/) - Airbnb。以 241 項工程任務自動評測新程式開發模型，結合自動檢查與跨模型家族盲評。
- [關於近期 Claude Code 品質回報的說明](https://www.anthropic.com/engineering/april-23-postmortem) - Anthropic。調查指出 Claude Code 品質下降源於預設推理強度降低、反覆清除推理紀錄及限制篇幅的指令。
- [量化 agentic coding eval 中的基礎設施雜訊](https://www.anthropic.com/engineering/infrastructure-noise) - Anthropic。模型與 harness 固定時，六種資源配置讓 Terminal-Bench 2.0 分數最多相差六個百分點。
- [把瀏覽器自動化當成程式碼最佳化問題](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem) - Ramp。agents 為各網站撰寫可重用的瀏覽器自動化程式碼，harness 交替執行基準測試以區分改善與雜訊。
- [搞懂 AI agents 的 evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) - Anthropic。說明如何用多次隔離試驗評測 agents，並依任務搭配程式、模型與人工評分。
- [Uber SWE Benchmark：用我們自己已合併的 pull requests 為 coding agents 評分](https://www.uber.com/us/en/blog/uber-swe-benchmark/) - Uber。UberBench 取材自三個 monorepo 已合併的 PR，以 1,075 項任務評測 19 個模型。

### 資安與故障診斷

- [Figma 如何運用 Agents 提早找出安全弱點](https://www.figma.com/blog/how-figma-stays-ahead-of-vulnerabilities-with-agents/) - Figma。資安 agents 依書面政策審查每筆 PR，並以同一套政策平行稽核儲存庫。
- [我們如何運用 Agents 保護 Figma 的內部系統](https://www.figma.com/blog/how-we-secure-figmas-internal-systems-with-agents/) - Figma。資安 agents 以受限的工具權限查詢資安資料湖並擬定修正，複雜警示的解決時間縮短約 70%。
- [以 Pensive AI 提升故障診斷的可靠性](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015) - Netflix。Pensive AI 從失敗紀錄擷取錯誤並建議修正，診斷品質以可重現的評測來衡量。
- [打造能證明修補有效、並從經驗中進步的 bug 修復 agent](https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale/) - Google Cloud。BugFixAgent 要求回歸測試在套用修補後通過、撤回後失敗，才送審。
- [我們的 PR 每 45 天翻倍：code review 如何跟上](https://claude.dev/blog/our-prs-doubled-every-45-days/) - Anthropic。Claude Approvals 分類變更並套用各團隊的政策，判定哪些 PR 需要人工核准。
- [第 1 部分：像考試一樣為分析型 agent 評分](https://engineering.grab.com/part-1-grading-an-analytics-agent) - Grab。分析師指定預期資料來源、篩選條件與數值，先檢查未通過的考題，再分派給對應的負責人。
- [VS Code Sweeper：審查 25,000 個 issue，以及我們何時讓 bot 關閉一個 issue](https://code.visualstudio.com/blogs/2026/12/10/vscode-sweeper) - Microsoft (VS Code)。VS Code Sweeper 檢視逾 25,000 個議題，自動關閉須經第二個模型確認。
- [探索運用 AI 輔助發掘隱私漏洞](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/) - Meta。對照程式碼檢查隱私要求，先由獨立 agent 質疑發現，再交人工審查。
- [將 AI agent 導入事件調查的實戰紀錄（日文）](https://techblog.lycorp.co.jp/ja/20261222a) - LINE Yahoo。Agentic-DART 用 119 項唯讀工具調查事件，由 harness 比對發現與留存的工具回應。
- [Replit 的自動駕駛資安（上）：以即時核心事件與自主資安 agent 守護基礎設施](https://frontier.replit.com/self-driving-security-at-replit-part-1) - Replit。用 Falco 監測核心事件，並由 Sherlock 在 sandbox 初步判讀異常警報。
- [AI 驅動的 SRE：Salesforce Commerce 工程團隊如何在流量高峰與 bot 攻擊下維持 99.999% 可用性](https://engineering.salesforce.com/ai-powered-sre-how-salesforce-commerce-engineering-sustained-99-999-availability-under-peak-traffic-and-bot-attacks/) - Salesforce。在 Cyber Week 用 Gauntlet 建議抑制惡意 bot 流量的措施，並用 Warden 調查正式環境故障。

## 背景／非同步 coding agent

離開本機、在背景長時間跑、最後交回可審查 PR 的 coding agent。

- <a id="pick-engineering-atspotify-com-2025-11-spotifys-background-coding"></a>[超過 1,500 個 PR 之後：Spotify 的背景 Coding Agent 之旅（Honk 第一篇）](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) - Spotify。將 Honk 整合至 Fleet Management，以自然語言執行遷移，合併逾 1,500 個 agent 產生的 PR。
- [我們為什麼打造自己的背景 Agent](https://engineering.ramp.com/post/why-we-built-our-background-agent) - Ramp。Inspect 在 Modal sandbox 執行 OpenCode，以後端測試及視覺檢查驗證變更。
- [背景 Coding Agents：加速下游使用者的資料集遷移（Honk 第 4 篇）](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4) - Spotify。以資料血緣找出下游管線，再用 Fleetshift 送出 240 個自動遷移 PR。
- [Delegating Engineering Work To Cloud-Based Agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/) - DoorDash。Flux 以雲端 sandbox 和可重用的作業手冊，在一個月內自動處理 13 萬項工程任務。
- [一位工程師掌握長時間執行 Agents 的歷程](https://careersatdoordash.com/blog/engineers-journey-long-running-ai-agents/) - DoorDash。以狀態機取代 Bash 迴圈，管理長時間運作 agent 的審查關卡與當機復原。
- [iFood 如何將 coding agents 擴展到 15,000 個 repository](https://openai.com/business/customer-stories/ifood) - OpenAI。透過 REST API 派發 sandbox 內的程式任務，完成逾 2.5 萬項，每次執行的平均推論成本為 0.04 美元。
- [Sierra 用 Codex 在 2 天內完成 3 個月的工作](https://openai.com/business/customer-stories/sierra-internal-ai-codex) - OpenAI。用 Codex agents 並行改造涵蓋 80 項權限的存取控制，兩天完成並以瀏覽器驗證。
- [用 Codex 執行長時間任務](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex/) - OpenAI。讓 Codex 連續執行約 25 小時打造設計工具，測試其驗證與修正變更的能力。
- [用一組平行運作的 Claude 打造 C 編譯器](https://www.anthropic.com/engineering/building-c-compiler) - Anthropic。以 Git 任務鎖協調 16 個 Claude agents，用 Rust 寫出可建置 Linux 核心的 C 編譯器。
- [靠 AI 驅動開發，velocity 花一年翻倍、接著一個月變成五倍：開發流程自動化，以及跨入需求定義階段（日文）](https://tech.smarthr.jp/entry/2026/12/02/170145) - SmartHR。自動化實作與審查，讓工程師參與需求定義，每月 PR 從 40 件增至約 200 件。
- [Speck：我們把 agent 搬到工作所在之處，而不是把工作搬走](https://slack.engineering/speck-we-moved-the-agent-not-the-work/) - Slack。在 Slack 頻道執行 Speck，並建置 harness，在 PR 建立後追蹤測試、審查及合併衝突。
- [用 AI 自動化 Yahoo! News 的漏洞修復流程（日文）](https://techblog.lycorp.co.jp/ja/20261221b) - LINE Yahoo。自動開單、修補漏洞並審查 PR，每個 PR 的模型費用約 0.20 美元。

## 規模化營運與成本

用量上來之後的成本、遷移、技術債清理、平台營運與 CI/SCM 擴展。

### 平台營運

- [以 Uber 規模高效運作軟體工廠](https://www.uber.com/us/en/blog/efficient-software-factory/) - Uber。以實際任務評測模型，透過 context 壓縮、提示詞快取與按需載入工具降低成本。
- [Agent 平台第一篇：我們如何協助 Grab 大規模建置與執行 AI Agents](https://engineering.grab.com/how-grab-builds-and-runs-ai-agents-at-scale) - Grab。LLM-Kit 整合評測、追蹤與模型存取，將 agent 初次串接從至少兩週縮至約一小時。
- [Salesforce 如何將大規模 AI 生產力導入日常運作](https://engineering.salesforce.com/how-salesforce-engineering-operationalized-ai-productivity-at-scale/) - Salesforce。以 Engineering 360 追蹤 AI 用量並找出需支援的團隊，六大雲端產品團隊採用率逾九成。
- [當寫程式不再是瓶頸：為 AI Agents 擴充原始碼版本控制與 CI](https://www.harness.io/blog/when-code-stops-being-the-bottleneck) - Harness。PR 數量與 CI 執行次數增至約七倍，因而水平擴充 Git，並依預測調整 CI 容量。
- [Netflix 如何看清 GenAI 請求的內部運作](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a) - Netflix。透過服務網格代理擷取 GenAI 流量，在專用叢集重組串流回應供離線分析。
- [AI Agent 平台：做出 agent 很容易，在正式環境穩定運作需要平台](https://engineering.salesforce.com/ai-agent-platforms-building-agents-is-easy-running-them-in-production-takes-a-platform/) - Salesforce。將五套技術堆疊整合成正式環境 agent 平台，共用模型存取、用量計量與跨區容錯移轉。

### 程式遷移與技術債

- [用 AI 刪除程式碼：Uber 的 agent 技術債清理實務](https://www.uber.com/us/en/blog/ai-code-cleanup/) - Uber。用 AutoClean 搭配 PolyglotPiranha 與 CI 檢查，移除逾 1.6 萬個功能旗標。
- [用 AI 擴大 Distroless 的採用範圍](https://engineering.grab.com/scaling-out-distroless-adoption-with-ai) - Grab。以 agents 補齊測試，修改 Dockerfile 後重跑，找出遷移至 Distroless 的迴歸問題。
- [使用 AI 加速程式碼遷移](https://research.google/blog/accelerating-code-migrations-with-ai/) - Google。以靜態分析找出修改位置，再用建置及單元測試驗證 Gemini 的遷移變更。
- [開創 AI 輔助程式碼遷移：Google 如何讓 TensorFlow 到 JAX 的遷移加快六倍](https://cloud.google.com/blog/topics/developers-practitioners/6x-faster-migration-from-tensorflow-to-jax) - Google。由 agents 依相依順序將 TensorFlow 模型遷至 JAX，在 YouTube 模型評測中達人工速度的 6.4 至 8 倍。
- [結合傳統技巧與新能力：Slack 如何以 AI 將 Enzyme 測試轉換為 React Testing Library](https://slack.engineering/balancing-old-tricks-with-new-feats-ai-powered-conversion-from-enzyme-to-react-testing-library-at-slack/) - Slack。結合 AST 轉換與實際渲染的 DOM，讓 Claude 2.1 將 Enzyme 測試轉為 React Testing Library。
- [遷移我們的 Messages API 到 Rust](https://www.anthropic.com/research/migrating-api-to-rust) - Anthropic。將 Messages API 遷至 Rust，以鏡像流量比對行為並在 sandbox 重現差異，每筆請求的 CPU 用量降約 70%。
- [用 Devin AI 挑戰由 AI 工程師執行的舊版 API 移轉（DeNA 基礎設施 SRE）（日文）](https://engineering.dena.com/blog/2025/12/legacy-code-migration-using-devin/) - DeNA。以 Devin 實作、Claude Code 審查，將 Perl API 遷至 Go，並用測試驗證相容性。

### 成本與效能

- [持續細查與優化，讓我們的推論帳單減少 68%](https://blog.cloudflare.com/obsessive-inference-optimization/) - Cloudflare。透過快取提示詞前綴、減少呼叫並調整模型選擇，讓 AI 程式碼審查平均成本降低 68%。
- [從手動調校 Go 到自動優化程式碼：打造 BitsEvolve](https://www.datadoghq.com/blog/engineering/self-optimizing-system/) - Datadog。建置 BitsEvolve 演化與評測 Go 程式碼，發現過窄的基準測試可能偏好不符實況的最佳化。
- [如何比較 Agent 的成本與成果（日文）](https://techblog.lycorp.co.jp/ja/20261111b) - LINE Yahoo。建議按任務或 PR 彙整用量紀錄，比較模型切換策略的成本時納入失敗嘗試。
- [共享資金池、個人上限：Pinterest 如何為 AI 工具編列預算](https://medium.com/pinterest-engineering/shared-pools-individual-limits-how-pinterest-budgets-ai-tools-d2d35f4390ae) - Pinterest。模型閘道採28天滾動支出上限，推出期間調高個人AI額度的申請減少85%。
- [用數字回顧 freee 的 AI 驅動開發（後篇）（日文）](https://developers.freee.co.jp/entry/ai-driven-development-2025-report) - freee。回顧 2025 年 Claude Code 與 CodeRabbit 的導入，單日 AI 請求量高峰約為初期的 10 倍。
- [從領域專業到 AI agents：Meta 如何大規模最佳化廣告推論叢集](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/) - Meta。ASEA 協調專責 agent，調校廣告推論的自動擴縮並平衡副本間負載，上線變更由工程師核准。
- [距離黑色星期五 90 天：用 Rust 重寫 Shopify 的 Storefront Renderer](https://shopify.engineering/rust) - Shopify。用 Rust 重寫店面算繪器時，agent 以共用 JSON 規格測試維持新舊行為一致。
- [以效率拉近前沿差距：自架 Junie Lite 的正式環境實戰](https://blog.jetbrains.com/ai/2026/12/bridging-the-frontier-with-efficiency-self-hosting-junie-lite/) - JetBrains。為 Junie Lite 自架 Qwen3.6-27B，以快取感知路由與推測式解碼提高吞吐量。

## 組織導入與治理

團隊怎麼推廣、怎麼治理、AI-native 工程組織怎麼運作。

### 導入與工作方式

- [Block 如何推動 AI 輔助開發](https://engineering.block.xyz/blog/ai-assisted-development-at-block) - Block。以 Repo Quest 改善儲存庫規則與 context，自動送出的 PR 增至21倍。
- [Grab 使用 Cursor 的採用情況與影響](https://engineering.grab.com/cursor-at-grab-adoption-and-impact) - Grab。為 Cursor 建立單一儲存庫索引與共用規則，逾三分之一的合併請求使用該工具。
- [打造前沿企業：分享我們的 AI 原生軟體開發方式](https://www.microsoft.com/insidetrack/blog/engineering-the-frontier-firm-sharing-our-ai-native-approach-to-software-development/) - Microsoft。以版控規格及共用架構約束，讓 agent 產生的程式碼與測試可追溯至需求。
- [Meta 如何以 AI 原生工程方式打造 Forum](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) - Meta。以 agent 主導的迭代開發 Forum，執行自動化測試與畫面檢查，成果發布前由工程師核准。
- [Coinbase 押注以 agent 為先的開發方式](https://linear.app/customers/coinbase) - Coinbase。將產品 context 集中於 Linear，並打造 Forge 調查程式碼問題、提出修正供審查。
- [Anthropic 各團隊如何使用 Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf) - Anthropic。十個團隊分享如何用 Claude Code 操作 Kubernetes、產生廣告素材及製作法務工具原型。
- [擁抱 AI：少寫程式碼如何讓工程速度提升 10 倍](https://engineering.salesforce.com/embracing-ai-how-writing-less-code-accelerated-engineering-by-10x/) - Salesforce。以模擬通話與可重複使用的設定技能，將語音 agent 部署時間從數月縮短至數週。
- [從老舊專案轉型為 AI 主導型專案的 AX 路線圖（日文）](https://techblog.lycorp.co.jp/ja/20260706b) - LINE Yahoo。提出既有專案導入AI的四階段路線，從建立安全使用環境到由 agent 主導審查與合併。
- [3 年、1 萬人，快手技術團隊首次有系統地揭露 AI 研發典範升級歷程（簡體中文）](https://www.infoq.cn/article/9rX1Ov951gKtaTmQb8Jq) - Kuaishou。AI 生成的程式碼占新增行數逾 30%，交付效率仍持平，因而轉向全組織的 AI 研發流程。
- [預設部署、治理內建：微軟如何用 AI 加速功能釋出](https://www.microsoft.com/insidetrack/blog/deployment-by-default-governance-by-design-using-ai-to-speed-up-feature-releases-at-microsoft/) - Microsoft。由 agent 評估例行的內部功能釋出，例外交由政策權責人處理，審查期為 24 小時。

### 開發工具與體驗

- [Datadog 用 AI 打造的三項內部工具：改善開發者體驗與系統效能](https://www.datadoghq.com/blog/how-datadog-uses-ai-to-build-internal-software-delivery-tools-and-improve-system/) - Datadog。以 AI 打造三項內部工具，用於 agent 輔助部署支援、重播正式環境查詢及剖析指標。
- [Tools for Developer Productivity at Coinbase](https://www.coinbase.com/blog/Tools-for-Developer-Productivity-at-Coinbase) - Coinbase。導入 Cursor 並整合內部 MCP，依儲存庫敏感程度訂定 AI 開發工具的使用條件。
- [Automating Figma-to-Code at Coinbase](https://www.coinbase.com/blog/automating-figma-to-code-at-coinbase) - Coinbase。依參考實作將 Figma 截圖轉成程式碼，由多個 agent 平行按元件送出 PR。
- [寫程式已不再是限制：Spotify 如何為團隊與 agents 擴展開發者體驗](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) - Spotify。Honk 新增共用 agent 工作階段與團隊專案，工程師可從 Slack 呼叫它調查問題及送出 PR。
- [我們如何透過 Cloudflare OS 重新思考 Cloudflare 的工作方式](https://blog.cloudflare.com/how-we-use-ai-with-cloudflare-os/) - Cloudflare。先處理員工寄到電子郵件別名的請求，再將常見任務做成 Cloudflare OS 自助技能。
- [留在決策迴圈裡：衡量 agent 主導 AI 研究中的人類監督](https://openai.com/index/human-oversight-of-ai-research) - OpenAI。針對評為最重要的決策，研究人員辨認 Codex 做法的作答正確率為51%。

## 🥔 Poteto

Lauren Tan（poteto），[pstack](https://github.com/cursor/plugins/tree/main/pstack) 的作者，寫怎麼讓 agent 自己驗證成果：實際操作 app、留下影片和截圖當證據，糾正過的事寫成自動檢查。

- [可以信任的迴圈](https://x.com/poteto/status/2069824386283319343) - Cursor。打造由 Slack 觸發的錯誤分類與修復迴圈，先留存重現證據，再送出 PR 草稿。另見 [前篇：我怎麼用 Cursor](https://x.com/poteto/status/2058975157503570132)。
- [pstack 完整指南（上）：讓 agent 自己驗證](https://x.com/poteto/status/2094457600259842065) - SpaceXSI。說明 pstack 如何結合可重複使用的除錯 CLI 與功能地圖，讓 agent 自行驗證變更。另見 [下篇：用程式碼做規劃](https://x.com/poteto/status/2097732320606507506)。
- [所有程式碼都是垃圾（除了我的）（演講）](https://www.youtube.com/watch?v=O_zcc6Xl12g) - SpaceXSI。介紹 Grok Bot 的 lint 規則與驗證，並報告單月 11,000 件 PR，撤回率約 0.5%。

## 附錄：官方文件與工具（參考用，不計入文章數）

以下是官方產品文件、開源工具與安裝指南（持續更新的活文件），僅供參考，不計入上方的文章數。

- [Shopify Roast：結構化 AI 工作流專案](https://github.com/Shopify/roast) - Shopify。Roast 提供 Ruby DSL，將模型呼叫、本機開發 agent 與指令串成結構化工作流程。另見 [v1.0.0 發布](https://github.com/Shopify/roast/releases/tag/v1.0.0)。
- [LangChain Open SWE 開源專案](https://github.com/langchain-ai/open-swe) - LangChain。Open SWE 實作並驗證變更後送出 PR，後續雲端工作沿用 context 與 sandbox。另見 [安裝指南](https://github.com/langchain-ai/open-swe/blob/main/docs/INSTALLATION.md)。
- [Claude Code 術語表](https://code.claude.com/docs/en/glossary) - Anthropic。定義 Claude Code 的 harness、agent 迴圈、context 管理、權限規則與 sandbox 隔離。
- [透過 Skills 擴充 Claude 的能力](https://code.claude.com/docs/en/skills) - Anthropic。說明如何定義 Claude Code 技能，設定呼叫方式、工具權限及動態 context。
- [透過 MCP 將 Claude Code 連接到工具](https://code.claude.com/docs/en/mcp) - Anthropic。說明 Claude Code 的 MCP 伺服器設定範圍、遠端驗證與按需搜尋工具。

## 參與貢獻

想推薦文章，請參考 [contributing.md](contributing.md)。

## Footnotes

本專案的摘要與整理內容採用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權。
文中連結的原文版權屬於各原作者，不在此授權範圍內。
