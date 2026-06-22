> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Planning and Task Breakdown（規劃與任務拆解）

## 概述

把工作拆成「小、可驗證、有明確驗收標準」的任務。好的任務拆解，是「能可靠完成工作的 agent」與「產出一團混亂的 agent」之間的差別。每一項任務都應該小到能在單一聚焦的工作 session 中實作、測試、並驗證完成。

## 何時使用

- 你已有規格，需要拆成可實作的單位
- 某個任務感覺太大或太模糊，難以下手
- 工作要分散到多個 agent 或 session 平行處理
- 你需要向人類溝通範圍
- 實作順序不明顯

**不適用的情況：** 範圍明顯的單一檔案修改，或規格中已包含定義明確的任務。

## 規劃流程

### Step 1：進入 Plan Mode

在寫任何程式碼之前，先以唯讀模式運作：

- 讀規格與相關的 codebase 區段
- 找出既有模式與慣例
- 對應元件之間的相依關係
- 記下風險與未知

**規劃期間不要寫程式碼。** 產出是一份計畫文件，不是實作。

### Step 2：找出相依圖

對應「什麼依賴什麼」：

```
Database schema
    │
    ├── API models/types
    │       │
    │       ├── API endpoints
    │       │       │
    │       │       └── Frontend API client
    │       │               │
    │       │               └── UI components
    │       │
    │       └── Validation logic
    │
    └── Seed data / migrations
```

實作順序順著相依圖由下往上：先把基礎建好。

### Step 3：垂直切片

不要先把所有 database 蓋完、再把所有 API 蓋完、再把所有 UI 蓋完——一次完成一條完整的功能路徑：

**Bad（水平切片）：**
```
Task 1: 蓋整個 database schema
Task 2: 蓋全部 API endpoint
Task 3: 蓋全部 UI component
Task 4: 把全部串起來
```

**Good（垂直切片）：**
```
Task 1: 使用者可以註冊帳號（schema + API + 註冊 UI）
Task 2: 使用者可以登入（auth schema + API + 登入 UI）
Task 3: 使用者可以建立 task（task schema + API + 建立 UI）
Task 4: 使用者可以看 task list（query + API + list 畫面 UI）
```

每個垂直切片都交付可運作、可測試的功能。

### Step 4：寫任務

每個任務遵循以下結構：

```markdown
## Task [N]: [簡短描述性標題]

**Description（描述）：** 一段話說明這個任務要達成什麼。

**Acceptance criteria（驗收標準）：**
- [ ] [具體、可測試的條件]
- [ ] [具體、可測試的條件]

**Verification（驗證）：**
- [ ] 測試通過： `npm test -- --grep "feature-name"`
- [ ] Build 成功： `npm run build`
- [ ] 人工檢查：[描述要驗證的內容]

**Dependencies（相依）：** [所依賴的 task 編號，或 "None"]

**Files likely touched（可能動到的檔案）：**
- `src/path/to/file.ts`
- `tests/path/to/test.ts`

**Estimated scope（規模估計）：** [Small: 1-2 檔案 | Medium: 3-5 檔案 | Large: 5+ 檔案]
```

### Step 5：排序與設立檢查點

把任務排成這樣：

1. 相依關係滿足（先建基礎）
2. 每個任務完成後，系統都維持在可運作狀態
3. 每 2–3 個任務就有一次驗證檢查點
4. 高風險任務排在前面（fail fast）

加入明確的 checkpoint：

```markdown
## Checkpoint: After Tasks 1-3
- [ ] 全部測試通過
- [ ] 應用程式 build 無錯
- [ ] 核心使用者流程端到端可運作
- [ ] 與人類 review 後再繼續
```

## 任務規模指引

| 規模 | 檔案數 | 範圍 | 範例 |
|------|-------|-------|---------|
| **XS** | 1 | 單一函式或設定變更 | 加一條驗證規則 |
| **S** | 1-2 | 一個元件或 endpoint | 加一個新的 API endpoint |
| **M** | 3-5 | 一個功能切片 | 使用者註冊流程 |
| **L** | 5-8 | 多元件功能 | 含篩選與分頁的搜尋 |
| **XL** | 8+ | **太大——再拆下去** | — |

如果任務是 L 或更大，就應該再拆成更小的任務。Agent 在 S 與 M 規模的任務上表現最好。

**何時要把任務再拆下去：**
- 需要超過一次聚焦的工作 session（大致是 agent 2 小時以上的工作量）
- 你沒辦法用 3 個或更少的 bullet 描述驗收標準
- 它觸及兩個以上獨立子系統（例如 auth 和 billing）
- 你發現自己在任務標題裡寫「and」（這是它其實是兩個任務的信號）

## 計畫文件範本

```markdown
# Implementation Plan: [Feature/Project Name]

## Overview
[一段話總結要做什麼]

## Architecture Decisions
- [關鍵決策 1 與理由]
- [關鍵決策 2 與理由]

## Task List

### Phase 1: Foundation
- [ ] Task 1: ...
- [ ] Task 2: ...

### Checkpoint: Foundation
- [ ] 測試通過、build 乾淨

### Phase 2: Core Features
- [ ] Task 3: ...
- [ ] Task 4: ...

### Checkpoint: Core Features
- [ ] 端到端流程可運作

### Phase 3: Polish
- [ ] Task 5: ...
- [ ] Task 6: ...

### Checkpoint: Complete
- [ ] 全部驗收標準達成
- [ ] 可以 review

## Risks and Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| [風險] | [High/Med/Low] | [策略] |

## Open Questions
- [需要人類輸入的問題]
```

## 平行化機會

當有多個 agent 或 session 可用時：

- **可安全平行：** 獨立的功能切片、已實作功能的測試、文件
- **必須循序：** 資料庫 migration、共享狀態變更、相依鏈
- **需要協調：** 共享 API 合約的功能（先定義合約，再平行）

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「我邊做邊想」 | 那就是會搞出一團混亂與重工的方式。10 分鐘的規劃省下好幾小時。 |
| 「任務很明顯」 | 還是寫下來。明確的任務會曝光隱藏的相依與被忘掉的 edge case。 |
| 「規劃是 overhead」 | 規劃就是任務。沒計畫的實作只是在打字。 |
| 「我可以全部記在腦袋裡」 | Context window 有上限。寫下來的計畫能跨越 session 邊界與 compaction。 |

## 危險訊號

- 沒有書面任務清單就開始實作
- 任務寫「實作這個功能」卻沒有驗收標準
- 計畫裡沒有驗證步驟
- 所有任務都是 XL 規模
- 任務之間沒有 checkpoint
- 沒有考慮相依順序

## 驗證

開始實作前，確認：

- [ ] 每個任務都有驗收標準
- [ ] 每個任務都有驗證步驟
- [ ] 任務相依已被識別且順序正確
- [ ] 沒有任務動到超過 ~5 個檔案
- [ ] 主要階段之間有 checkpoint
- [ ] 人類已 review 並核准計畫
