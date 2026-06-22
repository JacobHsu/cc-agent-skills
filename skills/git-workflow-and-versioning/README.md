> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Git Workflow and Versioning（Git 流程與版本控管）

## 概述

Git 是你的安全網。把 commit 當成存檔點、把 branch 當成沙盒、把歷史當成文件。當 AI agent 以極快速度生成程式碼時，紀律嚴明的版本控管才是讓變更維持可管理、可審查、可還原的機制。

## 何時使用

永遠。每一次程式碼變更都會經過 git。

## 核心原則

### Trunk-Based Development（建議）

讓 `main` 隨時可部署。在短壽命的 feature branch 上工作，1–3 天內就合回去。長壽命的 dev branch 是隱藏成本——它們會發散、製造合併衝突、延後整合。DORA 研究一致顯示：trunk-based development 與高績效工程團隊高度相關。

```
main ──●──●──●──●──●──●──●──●──●──  (隨時可部署)
        ╲      ╱  ╲    ╱
         ●──●─╱    ●──╱    ← 短壽命 feature branch（1-3 天）
```

這是建議的預設做法。使用 gitflow 或長壽命 branch 的團隊可以把這些原則（atomic commit、小變更、清楚的訊息）套用到自己的分支策略——commit 紀律比特定分支策略更重要。

- **Dev branch 是成本。** Branch 每多活一天，合併風險就累積一天。
- **Release branch 可以接受。** 當你需要在 main 繼續推進時穩定一個 release。
- **Feature flag > 長 branch。** 寧可把未完成的工作藏在 flag 後面部署，也不要把它放在 branch 上好幾週。

### 1. 早 commit、常 commit

每個成功的增量都該有自己的 commit。不要累積大量未 commit 的變更。

```
工作模式：
  實作一個 slice → 測試 → 驗證 → commit → 下一個 slice

不要這樣：
  全部實作 → 祈禱可以動 → 一個巨大 commit
```

Commit 是存檔點。如果下一個變更弄壞了東西，你可以瞬間還原到上一個已知能動的狀態。

### 2. Atomic Commits

每個 commit 做一件邏輯上完整的事：

```
# Good：每個 commit 都自成一格
git log --oneline
a1b2c3d Add task creation endpoint with validation
d4e5f6g Add task creation form component
h7i8j9k Connect form to API and add loading state
m1n2o3p Add task creation tests (unit + integration)

# Bad：所有東西混在一起
git log --oneline
x1y2z3a Add task feature, fix sidebar, update deps, refactor utils
```

### 3. 描述清楚的 Commit Message

Commit message 解釋的是 *為什麼*，不只是 *做了什麼*：

```
# Good：解釋意圖
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses Zod schema validation at the route handler level,
consistent with existing validation patterns in auth.ts.

# Bad：只描述 diff 看就知道的東西
update auth.ts
```

**格式：**
```
<type>: <短描述>

<可選的 body，解釋 why，不是 what>
```

**Types：**
- `feat` — 新功能
- `fix` — Bug 修正
- `refactor` — 不修 bug、也不加功能的程式碼變動
- `test` — 新增或更新測試
- `docs` — 只改文件
- `chore` — 工具、相依套件、設定

### 4. 不要把不同關注點混在一起

不要把格式變更和行為變更放在一起。不要把 refactor 和 feature 放在一起。每種類型的變更都該是獨立的 commit——最好也是獨立的 PR：

```
# Good：分開
git commit -m "refactor: extract validation logic to shared utility"
git commit -m "feat: add phone number validation to registration"

# Bad：混在一起
git commit -m "refactor validation and add phone number field"
```

**把 refactor 跟 feature 分開。** Refactor 改動和 feature 改動是兩種變更——分開送出。這讓每個變更更容易被審查、還原、在歷史中理解。小型清理（重新命名一個變數）視 reviewer 接受度可以包進 feature commit。

### 5. 控制變更的大小

每個 commit/PR 目標約 100 行。超過 ~1000 行的變更應該拆開。拆分策略請見 `code-review-and-quality`。

```
~100 行  → 容易審查、容易還原
~300 行  → 對單一邏輯變更可接受
~1000 行 → 拆成更小的變更
```

## 分支策略

### Feature Branch

```
main（隨時可部署）
  │
  ├── feature/task-creation    ← 每個 branch 一個 feature
  ├── feature/user-settings    ← 平行進行
  └── fix/duplicate-tasks      ← Bug fix
```

- 從 `main`（或團隊預設 branch）切出來
- Branch 保持短壽命（1–3 天內合回去）——長壽命 branch 是隱藏成本
- 合併後刪掉 branch
- 對於未完成的 feature，偏好 feature flag 而非長壽命 branch

### Branch 命名

```
feature/<short-description>   → feature/task-creation
fix/<short-description>       → fix/duplicate-tasks
chore/<short-description>     → chore/update-deps
refactor/<short-description>  → refactor/auth-module
```

## 使用 Worktree

為了讓 AI agent 平行工作，可用 git worktree 同時跑多個 branch：

```bash
# 為 feature branch 建立 worktree
git worktree add ../project-feature-a feature/task-creation
git worktree add ../project-feature-b feature/user-settings

# 每個 worktree 是獨立目錄，各自有自己的 branch
# Agent 可平行工作而不互相干擾
ls ../
  project/              ← main branch
  project-feature-a/    ← task-creation branch
  project-feature-b/    ← user-settings branch

# 完成後合併並清理
git worktree remove ../project-feature-a
```

好處：

- 多個 agent 可同時在不同 feature 上工作
- 不需切換 branch（每個目錄有自己的 branch）
- 某個實驗失敗就刪掉 worktree——什麼都不會弄丟
- 在明確合併之前，變更彼此隔離

## 存檔點模式

```
Agent 開始工作
    │
    ├── 做一個變更
    │   ├── 測試過？→ commit → 繼續
    │   └── 測試敗？→ 還原到上個 commit → 調查
    │
    ├── 做另一個變更
    │   ├── 測試過？→ commit → 繼續
    │   └── 測試敗？→ 還原到上個 commit → 調查
    │
    └── Feature 完成 → 所有 commit 形成乾淨的歷史
```

這個模式意味著你最多只會損失一個增量的工作。如果 agent 走偏了，`git reset --hard HEAD` 會把你帶回上一個成功狀態。

## 變更摘要

任何修改後都提供結構化摘要。這讓 review 更輕鬆、紀錄範圍紀律、攤開非預期的變更：

```
CHANGES MADE:
- src/routes/tasks.ts: Added validation middleware to POST endpoint
- src/lib/validation.ts: Added TaskCreateSchema using Zod

THINGS I DIDN'T TOUCH (intentionally):
- src/routes/auth.ts: Has similar validation gap but out of scope
- src/middleware/error.ts: Error format could be improved (separate task)

POTENTIAL CONCERNS:
- The Zod schema is strict — rejects extra fields. Confirm this is desired.
- Added zod as a dependency (72KB gzipped) — already in package.json
```

這個模式能早點抓出錯誤假設，並給 reviewer 一張清楚的變更地圖。「DIDN'T TOUCH」那段特別重要——它顯示你有遵守範圍紀律，沒有展開未經邀請的大裝修。

## Pre-Commit 衛生

每次 commit 前：

```bash
# 1. 檢查即將 commit 的內容
git diff --staged

# 2. 確認沒有 secret
git diff --staged | grep -i "password\|secret\|api_key\|token"

# 3. 跑測試
npm test

# 4. 跑 linter
npm run lint

# 5. 跑型別檢查
npx tsc --noEmit
```

用 git hook 自動化：

```json
// package.json（使用 lint-staged + husky）
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

## 處理產生的檔案

- **Commit 產生的檔案**只在專案預期要 commit 時（例如 `package-lock.json`、Prisma migration）
- **不要 commit**：build 產出（`dist/`、`.next/`）、環境檔（`.env`）、IDE 設定（除非團隊共用的 `.vscode/settings.json`）
- **要有 `.gitignore`** 涵蓋：`node_modules/`、`dist/`、`.env`、`.env.local`、`*.pem`

## 用 Git 來 Debug

```bash
# 找出哪個 commit 引入了 bug
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# Git 會切換到中間點，在每個點跑測試以縮小範圍

# 看最近改了什麼
git log --oneline -20
git diff HEAD~5..HEAD -- src/

# 找出某行最後是誰改的
git blame src/services/task.ts

# 用關鍵字搜尋 commit message
git log --grep="validation" --oneline
```

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「等 feature 做完再 commit」 | 一個巨大 commit 無法 review、debug 或還原。每個 slice 都該 commit。 |
| 「訊息不重要」 | 訊息就是文件。未來的你（和未來的 agent）需要理解改了什麼以及為什麼。 |
| 「之後我會 squash 起來」 | Squash 會摧毀開發脈絡。從一開始就保持乾淨的增量 commit。 |
| 「Branch 增加額外開銷」 | 短壽命 branch 是免費的，可避免衝突。長壽命 branch 才是問題——1–3 天內合回去。 |
| 「之後再拆」 | 大變更更難 review、部署更危險、更難還原。送出前就拆，不要送出後。 |
| 「我不需要 .gitignore」 | 直到包含 production secret 的 `.env` 被 commit。馬上設好。 |

## 危險訊號

- 大量未 commit 的變更不斷累積
- Commit message 像「fix」、「update」、「misc」
- 格式變更和行為變更混在一起
- 專案沒有 `.gitignore`
- Commit 了 `node_modules/`、`.env` 或 build 產物
- 長壽命 branch 與 main 嚴重發散
- 對共用 branch 做 force push

## 驗證

每個 commit：

- [ ] 只做一件邏輯上的事
- [ ] 訊息解釋 why，遵循 type 慣例
- [ ] Commit 前測試通過
- [ ] Diff 中沒有 secret
- [ ] 沒有把純格式變更和行為變更混在一起
- [ ] `.gitignore` 涵蓋標準排除項目
