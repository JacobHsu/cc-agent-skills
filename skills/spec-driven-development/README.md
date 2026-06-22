> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Spec-Driven Development（規格驅動開發）

## 概述

在寫任何程式碼之前，先寫一份結構化的規格（specification）。這份規格是你和工程師之間共同的事實來源——它定義了「我們在做什麼」、「為什麼做」、「怎麼知道做完了」。沒有規格的程式碼就是在猜。

## 何時使用

- 開始一個新專案或新功能
- 需求模糊或不完整
- 變更涉及多個檔案或模組
- 即將做出架構決策
- 任務需要超過 30 分鐘以上才能實作完成

**不適用的情況：** 單行修正、錯字修正，或需求本身明確且自足的變更。

## 有關卡的工作流程（Gated Workflow）

規格驅動開發有四個階段。在當前階段尚未驗證之前，不要推進到下一個階段。

```
SPECIFY ──→ PLAN ──→ TASKS ──→ IMPLEMENT
   │          │        │          │
   ▼          ▼        ▼          ▼
 Human      Human    Human      Human
 reviews    reviews  reviews    reviews
```

### Phase 1：Specify（規格化）

從高層次的願景開始。對使用者提出釐清問題，直到需求變得具體。

**立即攤開假設（surface assumptions）。** 在寫任何規格內容之前，先列出你正在假設的事情：

```
ASSUMPTIONS I'M MAKING:
1. This is a web application (not native mobile)
2. Authentication uses session-based cookies (not JWT)
3. The database is PostgreSQL (based on existing Prisma schema)
4. We're targeting modern browsers only (no IE11)
→ Correct me now or I'll proceed with these.
```

不要默默地把模糊需求補上。規格存在的全部目的，就是在程式碼寫出來之前曝光誤解——而假設正是最危險的一種誤解。

**寫一份規格文件，涵蓋以下六大核心區塊：**

1. **Objective（目標）** — 我們在建什麼，為什麼？使用者是誰？成功長什麼樣？

2. **Commands（指令）** — 完整可執行的指令，含 flag，而不是只寫工具名稱。
   ```
   Build: npm run build
   Test: npm test -- --coverage
   Lint: npm run lint --fix
   Dev: npm run dev
   ```

3. **Project Structure（專案結構）** — 原始碼放哪裡、測試放哪裡、文件放哪裡。
   ```
   src/           → Application source code
   src/components → React components
   src/lib        → Shared utilities
   tests/         → Unit and integration tests
   e2e/           → End-to-end tests
   docs/          → Documentation
   ```

4. **Code Style（程式風格）** — 一段真實的程式碼片段，勝過三段描述。納入命名慣例、格式規則，以及好輸出的範例。

5. **Testing Strategy（測試策略）** — 用什麼框架、測試放哪裡、覆蓋率期望、哪些測試層級對應哪些關注點。

6. **Boundaries（邊界）** — 三層分類系統：
   - **Always do（永遠做）：** commit 前跑測試、遵守命名慣例、驗證輸入
   - **Ask first（先問再做）：** 資料庫 schema 變更、新增相依套件、改 CI 設定
   - **Never do（絕對不做）：** commit 秘鑰、編輯 vendor 目錄、未經同意移除失敗的測試

**規格範本：**

```markdown
# Spec: [Project/Feature Name]

## Objective
[What we're building and why. User stories or acceptance criteria.]

## Tech Stack
[Framework, language, key dependencies with versions]

## Commands
[Build, test, lint, dev — full commands]

## Project Structure
[Directory layout with descriptions]

## Code Style
[Example snippet + key conventions]

## Testing Strategy
[Framework, test locations, coverage requirements, test levels]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Success Criteria
[How we'll know this is done — specific, testable conditions]

## Open Questions
[Anything unresolved that needs human input]
```

**將指令重新框架為成功標準（success criteria）。** 收到模糊需求時，把它翻譯成具體、可被檢驗的條件：

```
REQUIREMENT: "Make the dashboard faster"

REFRAMED SUCCESS CRITERIA:
- Dashboard LCP < 2.5s on 4G connection
- Initial data load completes in < 500ms
- No layout shift during load (CLS < 0.1)
→ Are these the right targets?
```

這讓你可以針對明確目標來迭代、重試、解決問題，而不是去猜「快」是什麼意思。

### Phase 2：Plan（計畫）

拿著已驗證的規格，產出一份技術實作計畫：

1. 找出主要元件以及它們之間的相依關係
2. 決定實作順序（什麼必須先建）
3. 標註風險與緩解策略
4. 區分什麼可以平行做、什麼必須循序做
5. 在階段之間定義驗證檢查點

這份計畫必須是可被審閱的：工程師應該能讀完它後說「對，這是對的做法」或「不對，把 X 改掉」。

### Phase 3：Tasks（任務）

把計畫拆成離散、可實作的任務：

- 每個任務應該能在一次專注的工作 session 內完成
- 每個任務都有明確的驗收條件（acceptance criteria）
- 每個任務都包含一個驗證步驟（測試、build、人工檢查）
- 任務按相依關係排序，而不是按感覺到的重要性
- 沒有任何任務應該需要改超過 ~5 個檔案

**任務範本：**
```markdown
- [ ] Task: [Description]
  - Acceptance: [What must be true when done]
  - Verify: [How to confirm — test command, build, manual check]
  - Files: [Which files will be touched]
```

### Phase 4：Implement（實作）

一次執行一個任務，依循 `skills/incremental-implementation/SKILL.md`（`incremental-implementation`）與 `skills/test-driven-development/SKILL.md`（`test-driven-development`）。使用 `skills/context-engineering/SKILL.md`（`context-engineering`）在每一步載入正確的規格段落與原始碼檔案，而不是把整份規格倒給 agent。

## 讓規格保持鮮活

規格是活的文件，不是一次性的產物：

- **決策變更時更新規格** — 如果發現資料模型需要改，先改規格，再實作。
- **範圍變更時更新規格** — 新增或砍掉的功能要反映在規格裡。
- **將規格納入版本控制** — 規格應該和程式碼一起進 git。
- **在 PR 中引用規格** — 在 PR 內連回該 PR 對應的規格段落。

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「這很簡單，不需要規格」 | 簡單任務不需要*長*規格，但仍然需要驗收條件。兩行的規格也可以。 |
| 「我寫完程式再補規格」 | 那叫文件，不叫規格。規格的價值在於*寫程式之前*強迫釐清。 |
| 「規格會拖慢進度」 | 15 分鐘的規格可以省下幾小時的重工。15 分鐘的瀑布勝過 15 小時的除錯。 |
| 「反正需求會變」 | 所以規格才是活文件。過時的規格仍然比沒有規格好。 |
| 「使用者知道他要什麼」 | 再清楚的請求也有隱含假設。規格就是用來曝光那些假設的。 |

## 危險訊號

- 在沒有任何書面需求的情況下開始寫程式
- 在釐清「做完是什麼樣子」之前就問「我可以開始建了嗎？」
- 實作任何規格或任務清單裡沒提到的功能
- 做了架構決策但沒記錄下來
- 因為「要建什麼很明顯」就跳過規格

## 驗證

進入實作之前，確認：

- [ ] 規格涵蓋了六個核心區塊
- [ ] 工程師已審閱並批准了規格
- [ ] 成功標準是具體且可被檢驗的
- [ ] Boundaries（Always / Ask First / Never）已定義
- [ ] 規格已存成 repo 內的一個檔案
