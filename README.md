# Agent Skills

**為 AI 程式設計代理打造的生產級工程技能組。**

Skills 將資深工程師在開發軟體時所遵循的工作流程、品質關卡與最佳實踐加以編碼封裝，讓 AI 代理在開發的每一個階段都能一致地遵循這些做法。

> 英文原版請見 [README.en.md](README.en.md)

<a href="https://trendshift.io/repositories/25200" target="_blank"><img src="https://trendshift.io/api/badge/repositories/25200" alt="addyosmani%2Fagent-skills | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

![Addy's Agent Skills](https://addyosmani.com/assets/images/addys-agent-skills.jpg)

```
  DEFINE          PLAN           BUILD          VERIFY         REVIEW          SHIP
 定義階段        規劃階段        建構階段        驗證階段        審查階段        交付階段
 ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐
 │ 想法 │ ───▶ │ 規格 │ ───▶ │ 程式 │ ───▶ │ 測試 │ ───▶ │ 品保 │ ───▶ │ 上線 │
 │ 精煉 │      │ PRD  │      │ 實作 │      │ 除錯 │      │ 把關 │      │ 部署 │
 └──────┘      └──────┘      └──────┘      └──────┘      └──────┘      └──────┘
  /spec          /plan          /build        /test         /review       /ship
```

---

## 指令（Commands）

8 個對應開發生命週期的 slash 指令，每一個都會自動啟用相應的 skills。

| 你在做什麼 | 指令 | 核心原則 |
|-----------|------|---------|
| 定義要做什麼 | `/spec` | 先有規格再寫程式 |
| 規劃如何實作 | `/plan` | 小而原子化的任務 |
| 漸進式建構 | `/build` | 一次只做一片 |
| 證明它能運作 | `/test` | 測試即證據 |
| 合併前審查 | `/review` | 提升程式碼健康度 |
| 網頁效能稽核 | `/webperf` | 先量測再優化 |
| 簡化程式碼 | `/code-simplify` | 清晰勝於聰明 |
| 部署上線 | `/ship` | 越快越安全 |

想在規格完成後減少手動步驟？**`/build auto`** 會自動產生計畫並在一次核准的流程中實作所有任務 — 你核准計畫一次，後續它就會自主執行。它移除的是任務「之間」的人為干預，並非驗證本身：每個任務仍會以 TDD 進行並各自獨立提交，遇到失敗或高風險步驟時會暫停。

Skills 也會根據你正在做的事自動啟用 — 在設計 API 時會觸發 `api-and-interface-design`，在建構 UI 時會觸發 `frontend-ui-engineering`，依此類推。

---

## 快速開始

<details>
<summary><b>Claude Code（推薦）</b></summary>

**透過 Marketplace 安裝：**

```
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

Install for you (user scope) `~/.claude/ (全域家目錄)`  
Install for all collaborators on this repository (project scope) `<repo>/.claude/settings.json`  
Install for you, in this repo only (local scope) `<repo>/.claude/settings.local.json (不要進版控) `    

> **遇到 SSH 錯誤？** Marketplace 預設透過 SSH clone repo。如果你的 GitHub 未設定 SSH 金鑰，請[新增 SSH 金鑰](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)，或改用完整的 HTTPS URL 強制以 HTTPS clone：
> ```bash
> /plugin marketplace add https://github.com/addyosmani/agent-skills.git
> /plugin install agent-skills@addy-agent-skills
> ```

**本機 / 開發模式：**

```bash
git clone https://github.com/addyosmani/agent-skills.git
claude --plugin-dir /path/to/agent-skills
```

</details>

<details>
<summary><b>Cursor</b></summary>

將任何 `SKILL.md` 複製到 `.cursor/rules/`，或直接引用整個 `skills/` 目錄。詳見 [docs/cursor-setup.md](docs/cursor-setup.md)。

</details>

<details>
<summary><b>Antigravity CLI</b></summary>

以原生 plugin 方式安裝 skills、subagents 與 slash commands。詳見 [docs/antigravity-setup.md](docs/antigravity-setup.md)。

**從 repo 安裝：**

```bash
agy plugin install https://github.com/addyosmani/agent-skills.git
```

**從本機 clone 安裝：**

```bash
git clone https://github.com/addyosmani/agent-skills.git
agy plugin install ./agent-skills
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

以原生 skills 安裝以支援自動探索，或加入 `GEMINI.md` 作為持久 context。詳見 [docs/gemini-cli-setup.md](docs/gemini-cli-setup.md)。

**從 repo 安裝：**

```bash
gemini skills install https://github.com/addyosmani/agent-skills.git --path skills
```

**從本機 clone 安裝：**

```bash
gemini skills install ./agent-skills/skills/
```

</details>

<details>
<summary><b>Windsurf</b></summary>

將 skill 內容加入 Windsurf 的 rules 設定。詳見 [docs/windsurf-setup.md](docs/windsurf-setup.md)。

</details>

<details>
<summary><b>OpenCode</b></summary>

透過 AGENTS.md 與 `skill` 工具，以 agent 驅動的方式執行 skills。

詳見 [docs/opencode-setup.md](docs/opencode-setup.md)。

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

將 `agents/` 中的 agent 定義作為 Copilot 角色使用，並將 skill 內容放入 `.github/copilot-instructions.md`。詳見 [docs/copilot-setup.md](docs/copilot-setup.md)。

</details>

<details>
  <summary><b>Kiro IDE & CLI</b></summary>
  Kiro 的 skills 放在 ".kiro/skills/" 之下，可以儲存在 Project 或 Global 層級。Kiro 亦支援 Agents.md。詳見 Kiro 官方文件：https://kiro.dev/docs/skills/
</details>

<details>
<summary><b>Codex / 其他 Agents</b></summary>

Skills 是純 Markdown — 與任何能接受 system prompt 或 instruction 檔案的 agent 都相容。詳見 [docs/getting-started.md](docs/getting-started.md)。

</details>

---

## 全部 24 個 Skills

上述指令是入口。整個 pack 共有 24 個 skills — 23 個生命週期 skills 加上 `using-agent-skills` 這一個 meta skill。每一個 skill 都是包含步驟、驗證關卡與反合理化（anti-rationalization）表的結構化工作流程。你也可以直接引用任何一個 skill。

### Meta — 找出該套用哪個 skill

| Skill | 功能 | 使用時機 |
|-------|------|---------|
| [using-agent-skills](skills/using-agent-skills/SKILL.md) | 將輸入的工作對應到正確的 skill 工作流程，並定義共用的運作規則 | 開啟新一輪會話或決定該套用哪個 skill 時 |

### Define — 釐清要做什麼

| Skill | 功能 | 使用時機 |
|-------|------|---------|
| [interview-me](skills/interview-me/SKILL.md) | 一次問一題的訪談式釐清，挖出使用者真正想要的（而非他自以為該要的），直到信心約 95% | 需求過於模糊，或使用者明確表示「interview me / grill me」時 |
| [idea-refine](skills/idea-refine/SKILL.md) | 結構化的發散／收斂思考，把模糊概念轉成具體提案 | 你手上有粗略概念但需要進一步探索 |
| [spec-driven-development](skills/spec-driven-development/SKILL.md) | 在動工前先寫一份涵蓋目標、指令、結構、程式風格、測試與邊界的 PRD | 開啟新專案、新功能或重大變更 |

### Plan — 拆解任務

| Skill | 功能 | 使用時機 |
|-------|------|---------|
| [planning-and-task-breakdown](skills/planning-and-task-breakdown/SKILL.md) | 將規格拆解為小、可驗證、具備驗收標準與相依順序的任務 | 已有規格、需要拆成可實作單位 |

### Build — 撰寫程式

| Skill | 功能 | 使用時機 |
|-------|------|---------|
| [incremental-implementation](skills/incremental-implementation/SKILL.md) | 薄垂直切片 — 實作、測試、驗證、提交。Feature flag、安全預設值、易回滾的變更 | 任何影響超過一個檔案的變更 |
| [test-driven-development](skills/test-driven-development/SKILL.md) | Red-Green-Refactor、測試金字塔（80/15/5）、測試規模、DAMP over DRY、Beyonce 規則、瀏覽器測試 | 實作邏輯、修 bug 或改變行為時 |
| [context-engineering](skills/context-engineering/SKILL.md) | 在對的時間給 agent 對的資訊 — rules 檔、context packing、MCP 整合 | 開啟新會話、切換任務，或產出品質下降時 |
| [source-driven-development](skills/source-driven-development/SKILL.md) | 任何 framework 決策都要以官方文件為依據 — 查證、引用、標記未驗證項 | 你需要任何 framework／library 都有權威依據與引用 |
| [doubt-driven-development](skills/doubt-driven-development/SKILL.md) | 對每個非平凡決策進行對抗式 fresh-context 審查 — CLAIM → EXTRACT → DOUBT → RECONCILE → STOP，並可選擇授權跨模型升級 | 風險高（production、安全、不可逆）、不熟的程式碼、或現在驗證一個自信的輸出比後續除錯便宜得多 |
| [frontend-ui-engineering](skills/frontend-ui-engineering/SKILL.md) | 元件架構、設計系統、狀態管理、響應式設計、WCAG 2.1 AA 無障礙 | 建構或修改面向使用者的介面時 |
| [api-and-interface-design](skills/api-and-interface-design/SKILL.md) | Contract-first、Hyrum's Law、One-Version Rule、錯誤語意、邊界驗證 | 設計 API、模組邊界或公開介面時 |

### Verify — 證明它能跑

| Skill | 功能 | 使用時機 |
|-------|------|---------|
| [browser-testing-with-devtools](skills/browser-testing-with-devtools/SKILL.md) | 透過 Chrome DevTools MCP 取得即時 runtime 資料 — DOM 檢視、console log、network trace、效能 profiling | 建構或除錯任何在瀏覽器中執行的東西 |
| [debugging-and-error-recovery](skills/debugging-and-error-recovery/SKILL.md) | 五步驟 triage：重現、定位、縮小、修正、防護。Stop-the-line 規則、安全 fallback | 測試失敗、build 壞掉或行為異常時 |

### Review — 合併前的品質關卡

| Skill | 功能 | 使用時機 |
|-------|------|---------|
| [code-review-and-quality](skills/code-review-and-quality/SKILL.md) | 五軸審查、change sizing（約 100 行）、嚴重度標籤（Nit/Optional/FYI）、審查速度規範、拆分策略 | 合併任何變更之前 |
| [code-simplification](skills/code-simplification/SKILL.md) | Chesterton's Fence、500 行法則，在不改變行為的前提下降低複雜度 | 程式能跑但比應有的更難讀、更難維護時 |
| [security-and-hardening](skills/security-and-hardening/SKILL.md) | OWASP Top 10 防護、認證模式、secret 管理、相依套件稽核、三層邊界系統 | 處理使用者輸入、認證、資料儲存或外部整合時 |
| [performance-optimization](skills/performance-optimization/SKILL.md) | 量測優先 — Core Web Vitals 目標、profiling 流程、bundle 分析、反模式偵測 | 有效能要求或懷疑出現退步時 |

### Ship — 有把握地交付

| Skill | 功能 | 使用時機 |
|-------|------|---------|
| [git-workflow-and-versioning](skills/git-workflow-and-versioning/SKILL.md) | Trunk-based development、原子提交、change sizing（約 100 行）、commit-as-save-point 模式 | 進行任何程式變更時（永遠） |
| [ci-cd-and-automation](skills/ci-cd-and-automation/SKILL.md) | Shift Left、Faster is Safer、feature flag、品質關卡 pipeline、失敗回饋迴路 | 建立或修改 build／deploy pipeline 時 |
| [deprecation-and-migration](skills/deprecation-and-migration/SKILL.md) | 「程式即負債」思維、強制 vs 建議性棄用、遷移模式、殭屍程式移除 | 移除舊系統、遷移使用者或下架功能時 |
| [documentation-and-adrs](skills/documentation-and-adrs/SKILL.md) | Architecture Decision Records、API 文件、行內註解標準 — 記錄「為什麼」 | 做架構決策、改 API、或推出新功能時 |
| [observability-and-instrumentation](skills/observability-and-instrumentation/SKILL.md) | 結構化 logging、RED 指標、OpenTelemetry tracing、症狀導向告警 — 邊做邊埋點 | 加入 telemetry，或要部署任何 production 服務時 |
| [shipping-and-launch](skills/shipping-and-launch/SKILL.md) | 上線前 checklist、feature flag 生命週期、漸進式 rollout、回滾流程、監控設置 | 準備部署到 production 時 |

---

## Agent 角色（Personas）

預先配置的專家角色，用於針對性審查：

| Agent | 角色 | 觀點 |
|-------|------|------|
| [code-reviewer](agents/code-reviewer.md) | Senior Staff Engineer | 以「staff engineer 會核准嗎？」的標準執行五軸 code review |
| [test-engineer](agents/test-engineer.md) | QA Specialist | 測試策略、覆蓋率分析與 Prove-It 模式 |
| [security-auditor](agents/security-auditor.md) | Security Engineer | 漏洞偵測、威脅模型、OWASP 評估 |
| [web-performance-auditor](agents/web-performance-auditor.md) | Web Performance Engineer | Core Web Vitals 稽核，含 Quick/Deep 模式與指標誠實規範；透過 `/webperf` 執行 |

詳見 [docs/agents.md](docs/agents.md) 了解決策矩陣、調度規則，以及這些角色如何與 skills 和 slash commands 組合運用。

---

## 參考用 Checklist

skills 在需要時會引入的快速參考資料：

| 參考檔 | 涵蓋內容 |
|--------|---------|
| [testing-patterns.md](references/testing-patterns.md) | 測試結構、命名、mocking、React/API/E2E 範例、反模式 |
| [security-checklist.md](references/security-checklist.md) | Pre-commit 檢查、認證、輸入驗證、HTTP headers、CORS、OWASP Top 10 |
| [performance-checklist.md](references/performance-checklist.md) | Core Web Vitals 目標、前後端 checklist、量測指令 |
| [accessibility-checklist.md](references/accessibility-checklist.md) | 鍵盤導覽、螢幕閱讀器、視覺設計、ARIA、測試工具 |
| [observability-checklist.md](references/observability-checklist.md) | On-call 問題、結構化 logging、RED/USE 指標、tracing、症狀導向告警、上線前關卡 |
| [orchestration-patterns.md](references/orchestration-patterns.md) | 認可的多角色調度模式、反模式，以及「persona 不能呼叫 persona」原則 |

---

## Skills 如何運作

每個 skill 都遵循一致的結構：

```
┌─────────────────────────────────────────────────┐
│  SKILL.md                                       │
│                                                 │
│  ┌─ Frontmatter ─────────────────────────────┐  │
│  │ name: lowercase-hyphen-name               │  │
│  │ description: 引導 agent 處理 [任務]。     │  │
│  │              Use when…                    │  │
│  └───────────────────────────────────────────┘  │
│  Overview         → 這個 skill 做什麼            │
│  When to Use      → 觸發條件                     │
│  Process          → 步驟式工作流程               │
│  Rationalizations → 常見藉口 + 反駁              │
│  Red Flags        → 出問題的徵兆                 │
│  Verification     → 證據要求                     │
└─────────────────────────────────────────────────┘
```

**核心設計選擇：**

- **流程，而非散文。** Skills 是 agent 要遵循的工作流程，不是給人讀的參考文件。每個都有步驟、檢查點與退出條件。
- **反合理化。** 每個 skill 都列出常被用來跳過步驟的藉口（例如「之後再加測試」），並附上反駁論點。
- **驗證不可妥協。** 每個 skill 的結尾都要求證據 — 測試通過、build 輸出、runtime 資料。「看起來對」永遠不算數。
- **漸進式揭露。** `SKILL.md` 是入口，輔助參考只在需要時載入，將 token 用量壓到最低。

---

## 專案結構

```
agent-skills/
├── skills/                            # 24 個 skills（23 個生命週期 + 1 個 meta）
│   ├── interview-me/                  #   Define
│   ├── idea-refine/                   #   Define
│   ├── spec-driven-development/       #   Define
│   ├── planning-and-task-breakdown/   #   Plan
│   ├── incremental-implementation/    #   Build
│   ├── context-engineering/           #   Build
│   ├── source-driven-development/     #   Build
│   ├── doubt-driven-development/      #   Build
│   ├── frontend-ui-engineering/       #   Build
│   ├── test-driven-development/       #   Build
│   ├── api-and-interface-design/      #   Build
│   ├── browser-testing-with-devtools/ #   Verify
│   ├── debugging-and-error-recovery/  #   Verify
│   ├── code-review-and-quality/       #   Review
│   ├── code-simplification/           #   Review
│   ├── security-and-hardening/        #   Review
│   ├── performance-optimization/      #   Review
│   ├── git-workflow-and-versioning/   #   Ship
│   ├── ci-cd-and-automation/          #   Ship
│   ├── deprecation-and-migration/     #   Ship
│   ├── documentation-and-adrs/        #   Ship
│   ├── observability-and-instrumentation/ # Ship
│   ├── shipping-and-launch/           #   Ship
│   └── using-agent-skills/            #   Meta：如何使用這個 pack
├── agents/                            # 4 個專家角色
├── references/                        # 5 份輔助 checklist
├── hooks/                             # 會話生命週期 hooks
├── .claude/commands/                  # 8 個 slash 指令（Claude Code）
├── .gemini/commands/                  # 8 個 slash 指令（Gemini CLI）
├── commands/                          # 8 個 slash 指令（Antigravity CLI）
├── plugin.json                        # Antigravity plugin manifest
└── docs/                              # 各工具的設置指南
```

---

## 為什麼需要 Agent Skills？

AI 程式設計代理預設會走最短路徑 — 通常意味著跳過規格、測試、安全審查，以及那些讓軟體可靠的實踐。Agent Skills 給 agent 一套結構化工作流程，迫使它套用資深工程師在 production code 上會有的同樣紀律。

每個 skill 都封裝了得來不易的工程判斷：何時要寫規格、要測什麼、如何審查、何時可以出貨。這些不是通用 prompt — 而是把產品級工作與原型級工作區分開來的、以流程為核心的「有立場」的工作流程。

Skills 內建了取自 Google 工程文化的最佳實踐 — 包含 [Software Engineering at Google](https://abseil.io/resources/swe-book) 與 Google [engineering practices guide](https://google.github.io/eng-practices/) 中的概念。你會在 API 設計裡看到 Hyrum's Law、在測試裡看到 Beyonce 規則與測試金字塔、在 code review 裡看到 change sizing 與審查速度規範、在簡化裡看到 Chesterton's Fence、在 git workflow 裡看到 trunk-based development、在 CI/CD 裡看到 Shift Left 與 feature flag，並有專門的 deprecation skill 把程式碼視為負債。這些並非抽象原則 — 它們被直接嵌入到 agent 要走的步驟式工作流程裡。

---

## 與其他方案比較

想知道它與 [Superpowers](https://github.com/obra/superpowers) 或 [Matt Pocock 的 skills](https://github.com/mattpocock/skills) 怎麼比？請看 **[docs/comparison.md](docs/comparison.md)**，裡面誠實地並排說明三者形狀的差異與適用時機 — 也附上了一篇受控的[對照實驗](https://www.linkedin.com/pulse/superpowers-vs-agent-skills-faster-shipping-safer-reasoning-om-mishra-dzakf/)連結。

---

## 貢獻

好的 skill 應該是：**具體**（可執行步驟，而非模糊建議）、**可驗證**（有清楚的退出條件與證據要求）、**經實戰驗證**（基於真實工作流程），以及**極簡**（只放引導 agent 所需的內容）。

格式規範請見 [docs/skill-anatomy.md](docs/skill-anatomy.md)，貢獻指南請見 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 授權

MIT — 你可以自由地在你的專案、團隊與工具中使用這些 skills。
