> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Source-Driven Development（以原始文件為依據的開發）

## 概述

每一個框架相關的程式碼決定，都必須有官方文件作為依據。不要靠記憶實作——要驗證、要附上引用、讓使用者看得到你的來源。訓練資料會過時、API 會被 deprecate、最佳實踐會演進。這個 skill 確保使用者拿到的程式碼可以信任，因為每個 pattern 都能追回一個他能查證的權威來源。

## 何時使用

- 使用者要符合某框架當前最佳實踐的程式碼
- 建立 boilerplate、起手程式碼、或會被複製到整個專案的模式
- 使用者明確要求「有文件依據」、「已驗證」、或「正確」的實作
- 實作那種「框架推薦做法很重要」的功能（表單、routing、資料抓取、狀態管理、auth）
- Review 或改善使用框架特定模式的程式碼
- 任何你即將靠記憶寫框架特定程式碼的時候

**不適用的情況：**

- 正確性不依賴特定版本（重新命名變數、修錯字、搬檔案）
- 純邏輯（迴圈、條件、資料結構），在各版本皆相同
- 使用者明確要求速度優先於驗證（「快就好」）

## 流程

```
DETECT ──→ FETCH ──→ IMPLEMENT ──→ CITE
  │          │           │            │
  ▼          ▼           ▼            ▼
 What       Get the    Follow the   Show your
 stack?     relevant   documented   sources
            docs       patterns
```

### Step 1：偵測 Stack 與版本

讀專案的相依檔以識別確切版本：

```
package.json    → Node/React/Vue/Angular/Svelte
composer.json   → PHP/Symfony/Laravel
requirements.txt / pyproject.toml → Python/Django/Flask
go.mod          → Go
Cargo.toml      → Rust
Gemfile         → Ruby/Rails
```

明確說出你看到什麼：

```
STACK DETECTED:
- React 19.1.0 (from package.json)
- Vite 6.2.0
- Tailwind CSS 4.0.3
→ 我會去抓相關 pattern 的官方文件。
```

如果版本缺失或模糊，**向使用者確認**。不要猜——版本決定了哪個 pattern 才正確。

### Step 2：抓官方文件

抓你要實作的功能的「具體那一頁」文件，不是首頁、不是整個 docs。

**來源權威階序（依權威性排序）：**

| 優先序 | 來源 | 範例 |
|----------|--------|---------|
| 1 | 官方文件 | react.dev, docs.djangoproject.com, symfony.com/doc |
| 2 | 官方 blog / changelog | react.dev/blog, nextjs.org/blog |
| 3 | Web 標準參考 | MDN, web.dev, html.spec.whatwg.org |
| 4 | Browser/runtime 相容性 | caniuse.com, node.green |

**不具權威性——絕不引為主要來源：**

- Stack Overflow 答案
- Blog post 或 tutorial（即使很紅）
- AI 產生的文件或摘要
- 你自己的訓練資料（重點就在這——驗證它）

**精準抓取：**

```
BAD:  抓 React 首頁
GOOD: 抓 react.dev/reference/react/useActionState

BAD:  搜尋「django authentication best practices」
GOOD: 抓 docs.djangoproject.com/en/6.0/topics/auth/
```

抓完後，抽出關鍵 pattern 並記下任何 deprecation warning 或遷移指引。

當官方來源彼此衝突時（例如 migration guide 與 API reference 互相矛盾），把不一致丟回給使用者，並對偵測到的版本驗證哪個 pattern 真的可用。

### Step 3：依文件 pattern 實作

寫出與文件展示一致的程式碼：

- 用文件上的 API signature，不靠記憶
- 文件展示了新做法，就用新做法
- 文件 deprecate 了某個 pattern，就不要用舊版
- 文件沒涵蓋的，就標為未驗證

**當文件與既有專案程式碼衝突時：**

```
CONFLICT DETECTED:
既有 codebase 用 useState 處理表單 loading 狀態，
但 React 19 文件建議這個情境用 useActionState。
(Source: react.dev/reference/react/useActionState)

選項：
A) 用現代 pattern (useActionState) — 與當前文件一致
B) 配合既有程式碼 (useState) — 與 codebase 一致
→ 你想用哪個？
```

把衝突攤開來說。不要默默挑一個。

### Step 4：附上來源

每個框架特定 pattern 都要附上引用。使用者必須能驗證每個決定。

**在程式碼註解裡：**

```typescript
// React 19 form handling with useActionState
// Source: https://react.dev/reference/react/useActionState#usage
const [state, formAction, isPending] = useActionState(submitOrder, initialState);
```

**在對話裡：**

```
表單提交狀態我用 useActionState，不用手動 useState。
React 19 把手動 isPending/setIsPending 模式換成了這個 hook。

Source: https://react.dev/blog/2024/12/05/react-19#actions
"useTransition now supports async functions [...] to handle
pending states automatically"
```

**引用規則：**

- 完整 URL，不縮網址
- 盡量用帶 anchor 的深連結（例如 `/useActionState#usage` 優於 `/useActionState`）——anchor 比頂層頁面更能挺過文件重組
- 當某個決定不直觀時，引出相關段落
- 推薦平台特性時附上 browser/runtime 支援資料
- 找不到該 pattern 的文件時，明說：

```
UNVERIFIED: 我找不到這個 pattern 的官方文件。
這是基於訓練資料，可能已過時。
正式使用前請驗證。
```

對「無法驗證的部分」誠實，比假裝有信心更有價值。

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「我對這個 API 很有把握」 | 信心不是證據。訓練資料中有「看起來對但對當前版本會壞」的過時 pattern。驗證。 |
| 「抓文件浪費 token」 | 幻覺一個 API 更浪費。使用者除錯一小時後才發現 function signature 變了。一次 fetch 省下幾小時重工。 |
| 「文件不會有我要的」 | 如果文件沒涵蓋，那本身就是有價值的訊息——這個 pattern 可能不是官方建議。 |
| 「我加註『可能過時』就好」 | 免責聲明沒用。要嘛驗證並附引用，要嘛清楚標為未驗證。模糊兩可是最差的選擇。 |
| 「簡單任務不用查」 | 用錯 pattern 的簡單任務會變成範本。使用者把你 deprecated 的表單 handler 複製到十個元件裡，才發現有現代做法。 |

## 危險訊號

- 在沒查那個版本文件的情況下寫框架特定程式碼
- 對 API 用「我相信」、「我覺得」之類的詞，而不是附上來源
- 沒搞清楚 pattern 適用哪個版本就實作
- 引用 Stack Overflow 或 blog post 而不是官方文件
- 因為訓練資料裡有，就用了 deprecated API
- 實作前沒讀 `package.json` / 相依檔
- 框架特定決定的程式碼交付時沒附來源引用
- 只需要一頁時卻去抓整個文件站

## 驗證

用 source-driven development 實作後：

- [ ] 已從相依檔識別出框架與函式庫版本
- [ ] 已抓取框架特定 pattern 的官方文件
- [ ] 所有來源都是官方文件，不是 blog 或訓練資料
- [ ] 程式碼遵循目前版本文件展示的 pattern
- [ ] 非瑣碎決定有附完整 URL 的來源引用
- [ ] 沒有使用 deprecated API（已對照 migration guide）
- [ ] 文件與既有程式碼的衝突已丟回給使用者
- [ ] 任何無法驗證的部分都已明確標為未驗證
