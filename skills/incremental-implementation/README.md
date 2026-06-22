> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Incremental Implementation（增量式實作）

## 概述

以薄的垂直切片建構——實作一塊、測試、驗證、再擴展。避免一口氣實作整個功能。每個增量都要讓系統處於可運作、可測試的狀態。這是讓大型功能變得可管理的執行紀律。

## 何時使用

- 實作任何跨多檔案的變更
- 依任務拆解打造新功能
- 重構既有程式碼
- 任何時候你打算在測試之前寫超過 ~100 行

**不適用的情況：** 範圍已經很小的單檔、單函式變更。

## 增量循環

```
┌──────────────────────────────────────┐
│                                      │
│   實作 ──→ 測試 ──→ 驗證 ──┐         │
│       ▲                    │         │
│       └───── commit ◄──────┘         │
│              │                       │
│              ▼                       │
│          下一個 slice                │
│                                      │
└──────────────────────────────────────┘
```

每個切片：

1. **實作**最小、完整的一塊功能
2. **測試**——跑測試套件（沒有就寫一個）
3. **驗證**——確認該切片如預期運作（測試通過、build 成功、人工檢查）
4. **Commit**——以描述清楚的訊息存進度（atomic commit 指引請見 `git-workflow-and-versioning`）
5. **移到下一個切片**——往前推進，不要重來

## 切片策略

### 垂直切片（建議）

打造一條完整的端到端路徑：

```
Slice 1: Create a task（DB + API + 基本 UI）
    → 測試通過，使用者可在 UI 建立 task

Slice 2: List tasks（query + API + UI）
    → 測試通過，使用者可看到他的 tasks

Slice 3: Edit a task（update + API + UI）
    → 測試通過，使用者可修改 tasks

Slice 4: Delete a task（delete + API + UI + 確認）
    → 測試通過，完整 CRUD 完成
```

每個切片都交付可運作的端到端功能。

### Contract-First 切片

當前端後端需要平行開發時：

```
Slice 0: 定義 API contract（type、interface、OpenAPI spec）
Slice 1a: 依 contract 實作後端 + API 測試
Slice 1b: 依符合 contract 的 mock data 實作前端
Slice 2: 整合並做端到端測試
```

### 風險優先切片

先處理風險最高或最不確定的部分：

```
Slice 1: 證明 WebSocket 連線可運作（風險最高）
Slice 2: 在已驗證的連線上建立即時 task 更新
Slice 3: 加入離線支援和重連
```

如果 Slice 1 失敗，你會在投入 Slice 2、3 之前就發現。

## 實作規則

### 規則 0：簡單優先

寫任何程式碼之前，先問：「最簡單能運作的方式是什麼？」

寫完後，用這些檢查回顧：
- 可以用更少行做到嗎？
- 這些抽象有對得起它帶來的複雜度嗎？
- 一位 staff engineer 看到會不會說「為什麼不直接……」？
- 我在為假設的未來需求建構，還是當下的任務？

```
SIMPLICITY CHECK:
✗ 為一個通知打造帶 middleware pipeline 的通用 EventBus
✓ 一個簡單的函式呼叫

✗ 為兩個相似元件用 abstract factory pattern
✓ 兩個直白的元件，共用一些 utility

✗ 為三個 form 打造 config-driven form builder
✓ 三個 form 元件
```

三行相似的程式碼，勝過過早的抽象。先實作天真、明顯正確的版本。在測試證明正確性後再優化。

### 規則 0.5：範圍紀律

只動任務需要動的東西。

不要：
- 「順便清理」變更附近的程式碼
- 重構你並未修改的檔案的 import
- 移除你並不完全理解的註解
- 加入規格中沒有但「看起來有用」的功能
- 把你只是在讀的檔案裡的語法現代化

如果你注意到任務範圍外有值得改進的東西，記下來——不要修：

```
NOTICED BUT NOT TOUCHING:
- src/utils/format.ts 有未使用的 import（與本任務無關）
- auth middleware 的錯誤訊息可以更好（另開任務）
→ 要幫這些開任務嗎？
```

### 規則 1：一次一件事

每個增量改一件邏輯上的事。不要把不同關注點混在一起：

**Bad：** 一個 commit 同時新增元件、重構既有元件、更新 build config。

**Good：** 三個獨立 commit——每個變更一個。

### 規則 2：保持可編譯

每個增量之後，專案必須能 build、既有測試必須通過。不要在切片之間讓 codebase 處於壞狀態。

### 規則 3：未完功能用 Feature Flag

如果功能還沒準備好給使用者，但你需要合併增量：

```typescript
// 為 work-in-progress 加 feature flag
const ENABLE_TASK_SHARING = process.env.FEATURE_TASK_SHARING === 'true';

if (ENABLE_TASK_SHARING) {
  // 新的分享 UI
}
```

這讓你能把小增量合進主幹，而不會曝露未完成工作。

### 規則 4：安全預設值

新程式碼應該預設為安全、保守的行為：

```typescript
// Safe：預設關閉、需明確 opt-in
export function createTask(data: TaskInput, options?: { notify?: boolean }) {
  const shouldNotify = options?.notify ?? false;
  // ...
}
```

### 規則 5：可還原

每個增量應該能獨立被還原：

- 加法變更（新檔案、新函式）容易還原
- 對既有程式碼的修改應該最小且聚焦
- DB migration 要有對應的 rollback migration
- 避免在同一個 commit 裡刪掉某東西又取代它——分開

## 與 Agent 協作

指示 agent 做增量式實作時：

```
「我們來實作計畫中的 Task 3。

先只做 DB schema 變更和 API endpoint。
先不要碰 UI——那是下一個增量。

實作完跑 `npm test` 和 `npm run build` 確認沒壞東西。」
```

明確說出每個增量裡什麼是 in scope、什麼不是。

## 增量檢查清單

每個增量後驗證：

- [ ] 變更做一件事且做完
- [ ] 所有既有測試仍通過（`npm test`）
- [ ] Build 成功（`npm run build`）
- [ ] 型別檢查通過（`npx tsc --noEmit`）
- [ ] Linter 通過（`npm run lint`）
- [ ] 新功能如預期運作
- [ ] 變更以描述清楚的訊息 commit

**注意：** 在可能影響結果的變更後跑各項驗證。成功跑過後就不要重複跑同樣指令，除非程式碼又改了——對未變動的程式碼重跑沒有新資訊。

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「我最後再一起測」 | Bug 會累積。Slice 1 的 bug 會讓 Slice 2-5 都錯。每個切片都要測。 |
| 「一口氣做完比較快」 | 「感覺」比較快——直到某處壞了，而你找不出 500 行裡是哪一行造成的。 |
| 「這些變更太小，不必分開 commit」 | 小 commit 是免費的。大 commit 隱藏 bug，讓 rollback 痛苦。 |
| 「Feature flag 之後再加」 | 如果功能還沒完成，就不該讓使用者看到。現在就加 flag。 |
| 「這個 refactor 小到可以一起包」 | Refactor 混 feature 會讓兩者都更難 review、debug。分開。 |
| 「我再跑一次 build 確認一下」 | 上次成功後，沒有任何程式碼變動再跑同樣指令沒有新資訊。下一次編輯之後再跑，不要當作心理安慰。 |

## 危險訊號

- 寫超過 100 行還沒跑測試
- 一個增量裡塞多個無關變更
- 「順手再加這個」式的範圍擴張
- 為了快而跳過 test/verify
- 增量之間 build 或測試是壞的
- 大量未 commit 的變更累積
- 第三個使用情境出現之前就建抽象
- 「反正我在這了」順便動到任務範圍外的檔案
- 為一次性操作建立新的 utility 檔
- 在程式碼沒有任何變動的情況下，連續跑同一個 build/test 指令兩次

## 驗證

完成一個任務的所有增量後：

- [ ] 每個增量都個別測過且 commit 過
- [ ] 完整測試套件通過
- [ ] Build 乾淨
- [ ] 功能依規格端到端運作
- [ ] 沒有未 commit 的變更
