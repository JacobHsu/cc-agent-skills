> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Code Review and Quality（程式碼審查與品質）

## 概述

帶品質關卡的多維度 code review。任何變更在 merge 前都要被 review——沒有例外。Review 涵蓋五個軸：correctness（正確性）、readability（可讀性）、architecture（架構）、security（安全）、performance（效能）。

**核可標準：** 當一個變更明確改善整體 code health，就 approve，即使它不完美。完美的程式碼不存在——目標是持續改善。不要因為「不是你會寫的樣子」就擋。只要它改善 codebase 且符合專案慣例，就 approve。

## 何時使用

- 任何 PR 或變更 merge 前
- 完成一個 feature 實作後
- 當其他 agent 或 model 產出的程式碼需要評估
- 重構既有程式碼時
- 任何 bug fix 之後（review 修正本身 + 回歸測試）

## 五軸 Review

每次 review 都從這幾個維度評估：

### 1. Correctness（正確性）

這段程式碼有沒有做到它宣稱會做的事？

- 有對齊 spec 或任務需求嗎？
- Edge case（null、空、邊界值）有處理嗎？
- Error path 有處理嗎（不只 happy path）？
- 所有 test 都過嗎？test 真的測對東西嗎？
- 有沒有 off-by-one、race condition、狀態不一致？

### 2. Readability & Simplicity（可讀性與簡潔）

另一個工程師（或 agent）不需要作者解釋就能讀懂這段程式碼嗎？

- 名字有沒有描述性、是否符合專案慣例？（沒有 context 的 `temp`、`data`、`result` 不行）
- 控制流是不是直觀（避免巢狀三元、深層 callback）？
- 程式碼組織合理嗎（相關的放一起、模組邊界清楚）？
- 有沒有「炫技」的地方應該被簡化？
- **能不能用更少行做完？**（用 1000 行做完 100 行就夠的事，是失敗）
- **抽象有沒有對得起它的複雜度？**（沒有第三個使用情境，不要先抽象）
- 註解能不能釐清不明顯的意圖？（但不要對顯而易見的程式碼寫註解）
- 有沒有死碼遺留：no-op 變數（`_unused`）、向後相容 shim、`// removed` 註解？

### 3. Architecture（架構）

這個變更有沒有融入系統的設計？

- 跟隨既有模式？還是新增一種？新增的話有正當理由嗎？
- 有保持乾淨的模組邊界嗎？
- 有沒有應該共用的重複程式碼？
- 依賴方向對嗎（沒有循環依賴）？
- 抽象層級恰當嗎（沒過度工程、沒過度耦合）？

### 4. Security（安全）

詳細安全指引見 `security-and-hardening`。這個變更有沒有引入漏洞？

- 使用者輸入有驗證與淨化嗎？
- Secret 有沒有遠離 code、log、版控？
- 該檢查的地方有沒有檢查 auth/authorization？
- SQL 查詢有 parameterize 嗎（不是字串拼接）？
- 輸出有編碼以防 XSS 嗎？
- 依賴來源可信、沒有已知漏洞嗎？
- 來自外部來源（API、log、使用者內容、設定檔）的資料有被當作不可信處理嗎？
- 外部資料流在進入邏輯或渲染前有在邊界驗證嗎？

### 5. Performance（效能）

詳細的 profiling 與優化見 `performance-optimization`。這個變更有沒有引入效能問題？

- 有 N+1 查詢模式嗎？
- 有沒有無界 loop 或不受限的資料抓取？
- 有沒有應該非同步卻寫成同步的地方？
- UI component 有沒有不必要的 re-render？
- list endpoint 有沒有漏掉分頁？
- 在熱路徑（hot path）建立大物件？

## 變更大小

小而聚焦的變更比較容易 review、比較快 merge、比較安全 deploy。鎖定這些大小：

```
~100 行變更    → 好。一次坐下能 review 完。
~300 行變更    → 可接受，前提是「一個邏輯變更」。
~1000 行變更   → 太大。拆。
```

**什麼算「一個變更」：** 一個自包含的修改，處理一件事，包含相關測試，並在提交後系統仍可運作。是「一個 feature 的一部分」——不是整個 feature。

**變更太大時的拆分策略：**

| 策略 | 怎麼做 | 何時用 |
|----------|-----|------|
| **Stack（堆疊）** | 提一個小變更，下一個基於它 | 有先後依賴 |
| **By file group（按檔案群組）** | 依不同 reviewer 拆分 | 跨切面關注點 |
| **Horizontal（水平）** | 先做共用 code/stub，再做 consumer | 分層架構 |
| **Vertical（垂直）** | 把 feature 切成更小的全棧片段 | feature 開發 |

**可接受的大變更：** 完整刪檔、自動化重構——reviewer 只需要驗證意圖，不需要逐行看。

**重構跟新功能要分開。** 一個 PR 既重構又加新行為，就是兩個 PR——分開提。小清理（變數改名）可由 reviewer 自行斟酌是否一起。

## 變更描述

每個變更都要有一段「在版控歷史中能獨立看懂」的描述。

**第一行：** 簡短、祈使句、能獨立。「Delete the FizzBuzz RPC」不是「Deleting the FizzBuzz RPC」。要充足到「不看 diff 也能搜歷史看懂」。

**Body：** 改了什麼、為什麼。包含 context、決策、推理——這些在 code 裡看不到。相關時連結 bug 編號、benchmark 結果、設計文件。有缺點時誠實標出。

**反模式：** 「Fix bug」、「Fix build」、「Add patch」、「Moving code from A to B」、「Phase 1」、「Add convenience functions」。

## Review 流程

### Step 1：理解 context

看 code 之前，先理解意圖：

```
- 這個變更想完成什麼？
- 它實作哪個 spec 或任務？
- 預期的行為變化是什麼？
```

### Step 2：先 review 測試

測試會揭示意圖與覆蓋率：

```
- 這個變更有 test 嗎？
- 測試是測行為（不是測實作細節）嗎？
- Edge case 有被涵蓋嗎？
- 測試名字有描述性嗎？
- 如果 code 變了，test 抓得到 regression 嗎？
```

### Step 3：Review 實作

帶著五個軸把 code 走一遍：

```
對每個改動的檔案：
1. Correctness：這 code 有沒有做 test 說它該做的事？
2. Readability：我不需要別人幫忙能看懂嗎？
3. Architecture：這融入系統嗎？
4. Security：有沒有漏洞？
5. Performance：有沒有瓶頸？
```

### Step 4：把回饋分級

每個 comment 都標嚴重度，讓作者知道哪些必改、哪些可選：

| 前綴 | 意義 | 作者該怎麼做 |
|--------|---------|---------------|
| *(無前綴)* | 必改 | merge 前必須處理 |
| **Critical:** | 擋 merge | 安全漏洞、資料遺失、功能破損 |
| **Nit:** | 小、可選 | 作者可忽略——格式、風格偏好 |
| **Optional:** / **Consider:** | 建議 | 值得考慮但非必要 |
| **FYI** | 純資訊 | 不必做——供未來參考 |

這能避免作者把所有回饋當必改，把時間浪費在可選建議上。

### Step 5：驗證「驗證」

檢查作者的驗證敘述：

```
- 跑了什麼 test？
- Build 過了嗎？
- 有手動測試嗎？
- UI 變更有截圖嗎？
- 有 before/after 比對嗎？
```

## Multi-Model Review 模式

用不同 model 取不同 review 視角：

```
Model A 寫 code
    │
    ▼
Model B review 正確性與架構
    │
    ▼
Model A 處理回饋
    │
    ▼
人類做最終決定
```

這能抓到單一 model 漏看的問題——不同 model 有不同盲點。

**Review agent 的 prompt 範例：**
```
請對這個變更做 review，檢查正確性、安全、以及是否符合
我們的專案慣例。Spec 說 [X]。這個變更應該 [Y]。
把問題標為 Critical、Required、Optional、Nit。
```

## 死碼衛生

任何重構或實作後，檢查孤立程式碼：

1. 找出已不可達或未使用的程式碼
2. 明確列出
3. **刪前先問：** 「這些已未使用的東西可以移除嗎：[清單]？」

不要讓死碼累積——它會讓未來的讀者與 agent 困惑。但也不要靜悄悄刪不確定的東西。有疑慮就問。

```
發現死碼：
- formatLegacyDate() in src/utils/date.ts —— 已被 formatDate() 取代
- OldTaskCard component in src/components/ —— 已被 TaskCard 取代
- LEGACY_API_URL constant in src/config.ts —— 已無任何引用
→ 可以移除這些嗎？
```

## Review 速度

緩慢的 review 會擋住整個團隊。切換 context 去 review 的成本，遠小於別人等待的成本。

- **一個工作日內回應**——這是上限，不是目標
- **理想節奏：** 收到 review request 後盡快回應，除非你正深陷專注編碼。一般變更應在一天內完成多輪 review
- **優先快速個別回應**，不是急著最終 approve。即使多輪也好，快速回饋能降低挫折感
- **大變更：** 要求作者拆分，不要硬吞一個巨大 changeset

## 處理歧見

解決 review 爭議時的優先順序：

1. **技術事實與資料**勝過意見與偏好
2. **Style guide** 是 style 議題的最終權威
3. **軟體設計**必須用工程原則評估，不是個人偏好
4. **Codebase 一致性**只要不損害整體健康就可以接受

**不要接受「我之後會清」。** 經驗顯示「延後清理」很少真正發生。除非真的緊急，否則要求提交前先清。若周邊問題無法在本次變更處理，要求開 bug 並自指派。

## Review 的誠實

review code 時——無論是你自己、其他 agent、還是人類寫的：

- **不要橡皮圖章。** 沒有實質 review 的「LGTM」對誰都沒幫助。
- **不要把真實問題說得很客氣。** 明明是會打到 production 的 bug，卻寫「這可能是個小問題」是不誠實。
- **可量化就量化。** 「這個 N+1 query 每筆 item 多 ~50ms」比「這可能會慢」好。
- **對明顯有問題的做法要推回去。** 阿諛奉承是 review 的失敗模式。實作有問題就直說，並提替代方案。
- **接受 override 要有風度。** 若作者掌握完整 context 並堅持，尊重他的判斷。對 code 不對人——把個人批評重新框架為對 code 本身的評論。

## 依賴紀律

Code review 的一部分是 dependency review：

**新增任何依賴前：**
1. 既有 stack 能不能解？（往往可以）
2. 這依賴多大？（看 bundle 影響）
3. 還在積極維護嗎？（看最近 commit、open issue）
4. 有已知漏洞嗎？（`npm audit`）
5. 授權是什麼？（必須與專案相容）

**原則：** 優先 standard library 與既有 utility，再考慮新依賴。每個依賴都是 liability。

## Review 檢查清單

```markdown
## Review：[PR/變更標題]

### Context
- [ ] 我理解這個變更做什麼、為什麼做

### Correctness
- [ ] 變更符合 spec/任務需求
- [ ] Edge case 處理好了
- [ ] Error path 處理好了
- [ ] Test 覆蓋變更足夠

### Readability
- [ ] 命名清楚一致
- [ ] 邏輯直觀
- [ ] 沒有不必要的複雜度

### Architecture
- [ ] 跟隨既有模式
- [ ] 沒有不必要的耦合或依賴
- [ ] 抽象層級恰當

### Security
- [ ] code 中沒有 secret
- [ ] 邊界有驗證輸入
- [ ] 沒有 injection 漏洞
- [ ] auth 檢查到位
- [ ] 外部資料來源被視為不可信

### Performance
- [ ] 沒有 N+1 模式
- [ ] 沒有無界操作
- [ ] list endpoint 有分頁

### Verification
- [ ] Test 過
- [ ] Build 成功
- [ ] 已手動驗證（若適用）

### 結論
- [ ] **Approve** —— 可以 merge
- [ ] **Request changes** —— 必須處理問題
```
## 延伸閱讀

- 詳細的 security review 指引，見 `references/security-checklist.md`
- 效能 review 檢查項，見 `references/performance-checklist.md`

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「它跑得起來就好」 | 跑得起來但難讀、不安全、架構錯的 code 會累積技術債並滾雪球。 |
| 「我自己寫的我知道對」 | 作者對自己的假設盲目。每個變更都受益於另一雙眼睛。 |
| 「我們之後再清」 | 之後永遠不會到。Review 就是品質關卡——好好用它。在 merge 前清，不是之後。 |
| 「AI 生成的 code 大概沒問題」 | AI 生成的 code 需要更多檢視，不是更少。它信心十足且看似合理，即使是錯的。 |
| 「Test 過了，就沒問題」 | Test 必要但不充足。它不會抓架構問題、不會抓安全問題、不會抓可讀性問題。 |

## 危險訊號

- PR 沒任何 review 就被 merge
- Review 只看 test 過沒過（忽略其他軸）
- 沒有實質 review 的「LGTM」
- 安全敏感變更沒做安全聚焦的 review
- 「太大不好 review」的大 PR（拆它）
- Bug fix PR 沒附 regression test
- Review comment 沒嚴重度標籤——讓人分不清必改與可選
- 接受「我之後會修」——永遠不會發生

## 驗證

Review 完成後：

- [ ] 所有 Critical 已解
- [ ] 所有 Required（無前綴）已解或明確延後並有理由
- [ ] Test 過
- [ ] Build 成功
- [ ] 已記錄驗證敘述（改了什麼、怎麼驗證的）
