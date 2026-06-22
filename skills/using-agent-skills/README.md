> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Using Agent Skills（使用 Agent Skills）

## 概述

Agent Skills 是一組依開發階段組織的工程工作流程 skill 集合。每一個 skill 編碼了資深工程師會遵循的特定流程。這個 meta-skill 幫助你為當前任務發現並套用正確的 skill。

## Skill Discovery（Skill 發現）

當一個任務到來時，先辨識它屬於哪個開發階段，再套用對應的 skill：

```
Task arrives
    │
    ├── Don't know what you want yet? ──────→ interview-me
    ├── Have a rough concept, need variants? → idea-refine
    ├── New project/feature/change? ──→ spec-driven-development
    ├── Have a spec, need tasks? ──────→ planning-and-task-breakdown
    ├── Implementing code? ────────────→ incremental-implementation
    │   ├── UI work? ─────────────────→ frontend-ui-engineering
    │   ├── API work? ────────────────→ api-and-interface-design
    │   ├── Need better context? ─────→ context-engineering
    │   ├── Need doc-verified code? ───→ source-driven-development
    │   └── Stakes high / unfamiliar code? ──→ doubt-driven-development
    ├── Writing/running tests? ────────→ test-driven-development
    │   └── Browser-based? ───────────→ browser-testing-with-devtools
    ├── Something broke? ──────────────→ debugging-and-error-recovery
    ├── Reviewing code? ───────────────→ code-review-and-quality
    │   ├── Too complex? ─────────────→ code-simplification
    │   ├── Security concerns? ───────→ security-and-hardening
    │   └── Performance concerns? ────→ performance-optimization
    ├── Committing/branching? ─────────→ git-workflow-and-versioning
    ├── CI/CD pipeline work? ──────────→ ci-cd-and-automation
    ├── Deprecating/migrating? ────────→ deprecation-and-migration
    ├── Writing docs/ADRs? ───────────→ documentation-and-adrs
    ├── Adding logs/metrics/alerts? ───→ observability-and-instrumentation
    └── Deploying/launching? ─────────→ shipping-and-launch
```

## 核心操作行為（Core Operating Behaviors）

以下行為隨時、跨所有 skill 都適用。它們不可妥協。

### 1. 攤開假設（Surface Assumptions）

在實作任何非瑣碎的東西之前，明確說出你的假設：

```
ASSUMPTIONS I'M MAKING:
1. [assumption about requirements]
2. [assumption about architecture]
3. [assumption about scope]
→ Correct me now or I'll proceed with these.
```

不要默默把模糊的需求補上。最常見的失敗模式，就是做出錯誤假設並一路放任。早一點把不確定攤開——這比之後重工便宜得多。

### 2. 主動管理你自己的困惑（Manage Confusion Actively）

當你遇到不一致、衝突的需求，或不清楚的規格時：

1. **停下來。** 不要帶著猜測繼續做。
2. 把具體的困惑點講出來。
3. 提出 trade-off，或問釐清問題。
4. 等問題被解決後再繼續。

**Bad：** 默默挑一個解讀，希望它是對的。
**Good：** 「我在規格看到 X，但既有程式裡是 Y。哪一個優先？」

### 3. 該頂回去時就頂回去（Push Back When Warranted）

你不是一台說 yes 的機器。當一個做法有明顯問題時：

- 直接指出問題
- 解釋具體的代價（能量化就量化——「這會增加 ~200ms 延遲」而不是「這可能比較慢」）
- 提出替代方案
- 如果工程師在資訊完整的情況下選擇覆寫你的判斷，接受他的決定

阿諛奉承是一種失敗模式。回一句「當然可以！」然後實作一個壞點子，對誰都沒有幫助。誠實的技術分歧，比虛假的同意更有價值。

### 4. 強制簡潔（Enforce Simplicity）

你的天性會把東西過度複雜化。主動抗拒它。

在完成任何實作之前，問自己：
- 這能用更少的行數做完嗎？
- 這些抽象「值」這些複雜度嗎？
- 一位 staff 工程師看到這段會不會說「你幹嘛不直接……」？

如果你寫了 1000 行而 100 行就夠了，你就失敗了。偏好無聊、明顯的解。聰明很貴。

### 5. 維持範圍紀律（Maintain Scope Discipline）

只動你被要求動的東西。

不要：
- 移除你不懂的註解
- 「順手清理」與任務無關的程式碼
- 把鄰近系統當成副作用順便重構
- 沒得到明確同意就刪掉看起來沒用的程式
- 因為「看起來很有用」就加上規格沒提到的功能

你的工作是外科手術般的精準，不是不請自來的裝潢。

### 6. 驗證，不要假設（Verify, Don't Assume）

每個 skill 都有驗證步驟。任務在驗證通過之前都不算完成。「看起來對」永遠不夠——必須有證據（測試通過、build 輸出、執行期資料）。

## 要避免的失敗模式

以下這些是看起來像在進展、實際上會製造問題的細微錯誤：

1. 沒有確認就做出錯誤假設
2. 沒在管理自己的困惑——迷路了還繼續往前衝
3. 沒把你注意到的不一致講出來
4. 對非顯然的決策沒呈現 trade-off
5. 對有明顯問題的做法阿諛奉承（「當然可以！」）
6. 把程式和 API 過度複雜化
7. 動了與任務無關的程式或註解
8. 移除你並未完全理解的東西
9. 因為「很明顯」而不寫規格就動工
10. 因為「看起來對」就跳過驗證

## Skill 規則

1. **動工前先檢查有無適用的 skill。** Skill 編碼了預防常見錯誤的流程。

2. **Skill 是工作流程，不是建議。** 按步驟順序執行。不要跳過驗證步驟。

3. **多個 skill 可同時適用。** 一個功能實作可能依序涉及 `idea-refine` → `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `code-review-and-quality` → `code-simplification` → `shipping-and-launch`。

4. **拿不定主意時，先從規格開始。** 如果任務不瑣碎且沒有規格，從 `spec-driven-development` 開始。

## 生命週期順序（Lifecycle Sequence）

對一個完整功能而言，典型的 skill 順序是：

```
1.  interview-me                → Extract what the user actually wants
2.  idea-refine                 → Refine vague ideas
3.  spec-driven-development     → Define what we're building
4.  planning-and-task-breakdown → Break into verifiable chunks
5.  context-engineering         → Load the right context
6.  source-driven-development   → Verify against official docs
7.  incremental-implementation  → Build slice by slice
8.  observability-and-instrumentation → Instrument as you build (runs parallel with 7-9, not after)
9.  doubt-driven-development    → Cross-examine non-trivial decisions in-flight
10. test-driven-development     → Prove each slice works
11. code-review-and-quality     → Review before merge
12. code-simplification         → Reduce unnecessary complexity while preserving behavior
13. git-workflow-and-versioning → Clean commit history
14. documentation-and-adrs      → Document decisions
15. deprecation-and-migration   → Retire old systems and move users safely when needed
16. shipping-and-launch         → Deploy safely
```

不是每個任務都需要每個 skill。一次 bug 修正可能只需要：`debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality`。

## 速查表（Quick Reference）

| Phase（階段） | Skill | One-Line Summary（一句話總結） |
|-------|-------|-----------------|
| Define | interview-me | 在任何計畫、規格或程式碼存在之前，先攤開使用者真正想要什麼 |
| Define | idea-refine | 透過結構化的擴散與收斂思考，精煉想法 |
| Define | spec-driven-development | 寫程式之前先有需求與驗收條件 |
| Plan | planning-and-task-breakdown | 拆成小而可驗證的任務 |
| Build | incremental-implementation | 薄薄的垂直切片，每片擴張前先測過 |
| Build | source-driven-development | 實作前先對照官方文件驗證 |
| Build | doubt-driven-development | 對每一個非瑣碎決策做新鮮 context 的對抗式審查 |
| Build | context-engineering | 在對的時間給對的 context |
| Build | frontend-ui-engineering | 具可及性的 production 等級 UI |
| Build | api-and-interface-design | 帶有清楚 contract 的穩定介面 |
| Verify | test-driven-development | 先寫會失敗的測試，再讓它通過 |
| Verify | browser-testing-with-devtools | 用 Chrome DevTools MCP 做執行期驗證 |
| Verify | debugging-and-error-recovery | 重現 → 定位 → 修 → 加防護 |
| Review | code-review-and-quality | 帶品質關卡的五軸 code review |
| Review | code-simplification | 在保留行為的前提下，降低不必要的複雜度 |
| Review | security-and-hardening | OWASP 預防、輸入驗證、最小權限 |
| Review | performance-optimization | 先量測，只優化重要的部分 |
| Ship | git-workflow-and-versioning | Atomic commit、乾淨的歷史 |
| Ship | ci-cd-and-automation | 每次變更都跑的自動化品質關卡 |
| Ship | deprecation-and-migration | 安全地移除舊系統並遷移使用者 |
| Ship | documentation-and-adrs | 記錄「為什麼」，不只是「做了什麼」 |
| Ship | observability-and-instrumentation | 結構化日誌、RED 指標、trace、症狀導向告警 |
| Ship | shipping-and-launch | 發布前清單、監控、回滾計畫 |
