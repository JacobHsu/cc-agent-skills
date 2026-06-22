> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Doubt-Driven Development（懷疑驅動開發）

## 概述

有信心的答案不代表是對的答案。長 session 會悄悄把假設累積成「事實」，而沒人察覺。Doubt-driven development 是一種紀律：在任何非瑣碎的產出站穩腳跟之前，先具現化一個全新 context 的審查者——並偏向「**反證**」，而非「核可」。

這不是 `/review`。`/review` 是對成品下判決。這是一種「在途姿態」（in-flight posture）：非瑣碎決策要在「修正方向還很便宜」的時候就被交叉檢驗。

## 何時使用

一個決策是**非瑣碎**的，至少滿足下列其一：

- 引入或修改分支邏輯
- 跨越模組或服務邊界
- 主張一個型別系統或編譯器無法驗證的性質（thread safety、idempotence、ordering、invariants）
- 它的正確性依賴於未來讀者看不到的 context
- 影響半徑不可回復（production deploy、資料遷移、公開 API 變更）

套用此 skill 的時機：

- 即將在不確定性下做架構決策
- 即將 commit 非瑣碎的程式碼
- 即將宣稱一個非顯而易見的事實（「這是安全的」、「這可擴展」、「這符合規格」）
- 在你還沒完全理解的程式碼中工作

**不適用：**

- 機械性操作（重命名、格式化、檔案搬移）
- 遵循清楚明確的使用者指令
- 讀取或總結既有程式碼
- 正確性顯而易見的一行變更
- 純工具操作（執行測試、列出檔案）
- 使用者明確要求速度優先於驗證

如果你對每一鍵盤敲擊都懷疑，你什麼都不會出貨。這個 skill 只適用於上面定義的非瑣碎決策。

## 載入限制

本 skill 是為**主 session orchestrator** 設計的，Step 3（DOUBT，下面詳述）可以在其中孵化一個全新 context 的審查者。

- **不要把這個 skill 加到 persona 的 `skills:` frontmatter 裡。** 一個遵循 Step 3 的 persona 會去孵化另一個 persona——這正是 `references/orchestration-patterns.md` 明確禁止的編排反模式（「persona 不呼叫其他 persona」）。
- **如果你發現自己在 subagent context 內套用此 skill**（Claude Code 會阻止巢狀 subagent 孵化）：較好的做法是把「doubt-driven 無法在巢狀情境執行」這件事浮現給使用者，讓主 session 來處理。萬不得已時才使用降級的自問自答 fallback——把 ARTIFACT + CONTRACT 重寫成一個全新自我 prompt，與你先前的推理之間用堅實的心智隔板分開，然後走 Steps 1–5。這**不是 fresh-context review**（你還是帶著自己的 context），所以結果要標示為降級版本，使用者可達時優先升級處理。

## 流程

套用 skill 時複製這份檢查清單：

```
Doubt cycle:
- [ ] Step 1: CLAIM — wrote the claim + why-it-matters
- [ ] Step 2: EXTRACT — isolated artifact + contract, stripped reasoning
- [ ] Step 3: DOUBT — invoked fresh-context reviewer with adversarial prompt
- [ ] Step 4: RECONCILE — classified every finding against the artifact text
- [ ] Step 5: STOP — met stop condition (trivial findings, 3 cycles, or user override)
```

### Step 1：CLAIM——把站穩的東西攤出來

用兩三行命名這個決策：

```
CLAIM: "The new caching layer is thread-safe under the
        read-heavy workload described in the spec."
WHY THIS MATTERS: a race here corrupts user data and is
                  hard to detect in QA.
```

如果你沒辦法把 claim 寫得這麼精簡，你擁有的只是一種 vibe，不是決策。在審視它之前先讓它浮出來。

### Step 2：EXTRACT——最小可審查單元

一個全新 context 的審查者需要的是**artifact** 和 **contract**，不是過程。

- 程式碼：diff 或那個函式——不是整個檔案
- 決策：3–5 句話的提議加上它必須滿足的限制
- 主張：claim 加上號稱支持它的證據（與 Step 1 的 CLAIM 區塊分開，CLAIM 是 orchestrator 待審視的假說）

剝離你的推理。如果你交出結論，你會拿回對你結論的背書。單元必須小到審查者一次讀就能放進腦中——若是 500 行的 PR，先拆分。

### Step 3：DOUBT——啟動全新 context 審查者

審查者的 prompt **必須是對抗式的**。框架決定答案。

```
Adversarial review. Find what is wrong with this artifact.
Assume the author is overconfident. Look for:
- Unstated assumptions
- Edge cases not handled
- Hidden coupling or shared state
- Ways the contract could be violated
- Existing conventions this might break
- Failure modes under unexpected input

Do NOT validate. Do NOT summarize. Find issues, or state
explicitly that you cannot find any after thorough examination.

ARTIFACT: <paste artifact>
CONTRACT: <paste contract>
```

**只傳 ARTIFACT + CONTRACT。不要傳 CLAIM。** 把你的結論交給審查者會讓他偏向同意。審查者必須獨立判定 artifact 是否滿足 contract。

在 Claude Code 中，`agents/` 中的角色型審查者根據設計起點即為隔離 context，可在此處使用——參見 `agents/` 的清單與各領域對應。

**上面的對抗式 prompt 凌駕於 persona 預設的回應結構。** 像 `code-reviewer` 這類 persona 被寫成產出含優缺點的平衡判決；doubt-driven 需要的是只列問題的輸出。把對抗式 prompt 原文貼進呼叫，覆蓋掉 persona 預設。若某 persona 的回應結構無法乾淨地被覆蓋，退而使用一個通用 subagent 配上對抗式 prompt。

#### Cross-model escalation（跨模型升級）

單一模型的審查者會與原作者共享盲點——一個更冷、不同架構的模型能抓到那些盲點。Doubt-driven 本身對非瑣碎決策已是選擇性開啟，所以在此範圍內提供 cross-model 是這個 skill 價值的一部分，不是可選摩擦。

**互動式 session：永遠提供。永不靜默跳過。**

**Step 1：問使用者**

完成 Step 3 的單模型 review 後，在 RECONCILE 之前，暫停並詢問：

> *「Single-model review complete. Want a cross-model second opinion? Options: Gemini CLI, Codex CLI, manual external review (you paste it elsewhere), or skip.」*

這個問題在每個互動式 doubt cycle 中都是強制性的——即便 artifact 看似低風險。是使用者——不是 agent——決定成本是否值得。Agent 的職責是把選擇浮現出來。

**Step 2：若使用者選 CLI——驗證後再呼叫**

1. 確認工具在 PATH 中（`which gemini`、`which codex`）。
2. 在傳完整 prompt 前先測試它能跑（`gemini --version` 或同等指令）——過時或壞掉的 binary 可能通過 `which` 但會在真實輸入時失敗。
3. 與使用者確認確切的呼叫，包括必要 flag、auth、env var（例如 API keys）。實作各異；永遠不要假設。
4. **只**傳 ARTIFACT + CONTRACT + 對抗式 prompt。不傳 session context、不傳 CLAIM。
5. 注意 shell 跳脫。若 artifact 含有引號、`$(...)`、或 backtick，優先使用 stdin（`echo … | gemini`）或 heredoc，而非 inline `-p "…"`。不確定時，請使用者在執行前確認 invocation。
6. 將輸出帶入 Step 4（RECONCILE）。

**永遠不要把 artifact 插值到 shell 引號參數中。** 程式碼、markdown、review prompt 經常含有 backtick、`$(...)` 及引號字元，會截斷 prompt 或執行內嵌 shell。把完整 prompt 寫到檔案再透過 stdin 餵入。

範例形狀（請對照你安裝的工具驗證 flag——不同實作與版本語法各異）：

```bash
# Write the adversarial prompt + ARTIFACT + CONTRACT to a temp file first.
# Then pipe via stdin so shell metacharacters in the artifact stay inert.

# Codex (read-only sandbox keeps the CLI from writing to your workspace):
codex exec --sandbox read-only -C <repo-path> - < /tmp/doubt-prompt.md

# Gemini ('--approval-mode plan' is read-only; '-p ""' triggers non-interactive
# mode and the prompt is read from stdin):
gemini --approval-mode plan -p "" < /tmp/doubt-prompt.md
```

Read-only sandbox 是關鍵載荷細節：doubt artifact 本身可能含有指令（蓄意或意外的 prompt injection），否則 cross-model CLI 會在你的工作區執行它們。

**Step 3：若 CLI 不可用或失敗**

明確浮現失敗。提供選項：手動執行、嘗試別的工具、或跳過。不要靜默退回單模型——使用者應該知道 cross-model 沒有發生。

**Step 4：若使用者跳過**

在輸出中承認跳過（*「Proceeding with single-model findings only」*）並繼續 RECONCILE。跳過沒問題；靜默跳過才有問題。

**非互動式情境**（CI、`/loop`、自主迴圈、排程執行）：

- Cross-model **跳過**，且跳過必須在輸出中**宣告**：*「Cross-model skipped: non-interactive context.」*
- **未經明確使用者授權，永遠不要呼叫外部 CLI**——這是關鍵的安全性質。

Cross-model 增加成本、延遲與工具脆弱性。Agent 每個 cycle 浮現選擇；使用者決定這個 artifact 是否值得。

### Step 4：RECONCILE——把發現折回

審查者的輸出是資料，不是判決。**你仍是 orchestrator。** 在分類前，重新讀 artifact 的文字並對照每個發現——盲簽審查者跟忽略它是同樣的失敗模式。

對每個發現，按下列**優先序**分類（第一個符合的類別為準）：

1. **Contract misread（合約誤讀）**——審查者標記了某項，特別是因為你提供的 CONTRACT 不清楚或不完整。先修 contract，下個 cycle 再分類。
2. **Valid + actionable（有效且可行動）**——真正的問題，需要更動 artifact。改它，重新迴圈。
3. **Valid trade-off（有效的取捨）**——問題真實，但修它的成本超過接受它的成本。明確記錄這個取捨，讓使用者看見。
4. **Noise（雜訊）**——審查者標記了某項在它沒看到的 context 下其實是正確的。記下、繼續，並問：把那段 context 加進 contract 能否避免這個誤報？

全新審查者也可能因為缺 context 而錯。不要因為它「fresh」就讓步。

### Step 5：STOP——有界迴圈，不是遞迴

停止條件：

- 下一個迭代只回傳瑣碎或已考慮過的發現，**或**
- 完成 3 個 cycle（升級給使用者，別獨自磨第 4 個），**或**
- 使用者明確說「ship it」

如果 3 個 cycle 後審查者仍浮現實質問題，artifact 可能還沒準備好。把這件事浮現給使用者——三次未解決的 cycle 是關於 artifact 的資訊，不是繼續迴圈的理由。

如果你覺得 3 個 cycle「明顯不夠」是因為 artifact 太大：artifact 太大——回到 Step 2 拆分。不要提高上限。

## 常見的合理化

| 合理化 | 真相 |
|---|---|
| 「我很有信心，跳過 doubt」 | 在新問題上信心與正確性相關性差。確定的時刻正是盲點藏身之處。 |
| 「孵化審查者很貴」 | 在 production 除錯一個錯誤 commit 更貴。檢查有界限；bug 沒有。 |
| 「審查者只會挑毛病」 | 只有在未設定範圍時才會。把 prompt 限制成「在 contract 下會導致失敗的問題」。 |
| 「最後用 `/review` 做 doubt」 | `/review` 是最終關卡。Doubt-driven 在修正方向便宜時抓錯方向。到 PR 時已太晚。 |
| 「每步都懷疑就出不了貨」 | 此 skill 套用在非瑣碎決策，不是每個鍵盤敲擊。重讀「不適用」。 |
| 「兩個意見總比一個好」 | 不一定。第二個若 context 較少就會產生雜訊。Reconcile，不是讓步。 |
| 「審查者不同意，所以我錯了」 | 審查者缺你的 context——不同意是資訊，不是判決。重讀 artifact、分類、再決定。 |
| 「Cross-model 總是更好」 | Cross-model 抓單模型與自身共享的盲點，但增加成本與工具脆弱性。每個互動式 doubt cycle 都要提供——使用者決定 artifact 是否值得。Agent 的職責是浮現選擇，不是把關。 |
| 「使用者已經答應過一次，我可以繼續呼叫 CLI」 | 每次呼叫都是獨立授權。Artifact、prompt、flag 在每次呼叫間都會變——每次執行前都要重新與使用者確認確切指令。 |

## 危險訊號

- 為一行重命名或格式化變更孵化全新 context 審查者
- 把審查者輸出當權威，沒重讀 artifact 文字
- 超過 3 個 cycle 還沒升級給使用者
- 用「這個好嗎？」而非「找問題」提示審查者
- 在高風險決策上因時間壓力跳過 doubt
- 對未變更的 artifact 重新孵化全新 context（會拿到同樣發現；你在拖延）
- **Doubt theater（可檢驗訊號）：** 跨越 2 個以上 cycle，審查者浮現了實質發現，但被分類為 actionable 的數量為零。你在背書，不是懷疑。停下並升級。
- 只在 commit 後才懷疑——那是 `/review`，不是 doubt-driven development
- 寫死外部 CLI invocation，未與使用者確認工具存在、已設定、接受該確切語法
- **互動式 doubt cycle 中靜默跳過 cross-model。** 即使不推薦，提供選項也必須可見。跳過沒問題；靜默跳過不行。
- 外部 CLI 出錯或缺失時靜默退回——浮現失敗讓使用者重新導向
- 從審查者輸入中剝離 contract
- 把 CLAIM 傳給審查者（偏向同意）

## 與其他 Skill 的互動

- **`code-review-and-quality` / `/review`**：互補。`/review` 是事後 PR 判決；doubt-driven 是在途、按決策進行。兩者並用。
- **`source-driven-development`**：SDD 對照官方文件驗證**框架事實**。Doubt-driven 驗證**你對 artifact 的推理**。SDD 檢查 API 存在；doubt-driven 檢查你在 contract 下用對。
- **`test-driven-development`**：TDD 的 RED 步驟就是把懷疑具體化——失敗的測試是反證嘗試。當 TDD 適用時，那個失敗測試**就是**行為主張的 doubt step。
- **`debugging-and-error-recovery`**：當審查者浮現真實失敗模式時，切入除錯 skill 來定位與修復。
- **Repo orchestration rules**（`references/orchestration-patterns.md`）：本 skill 從主 session orchestrate。Persona 呼叫另一個 persona 是反模式 B——見上面的載入限制。

## 驗證

套用 doubt-driven development 後：

- [ ] 每個非瑣碎決策（依上面定義）在站穩之前都被明確命名為 CLAIM
- [ ] 每個非瑣碎 artifact 至少有一次 fresh-context review（TDD 的 RED 步驟產生的失敗測試對行為主張可滿足這項，依「與其他 Skill 的互動」）
- [ ] 審查者收到的是 ARTIFACT + CONTRACT——**不是** CLAIM，**不是**你的推理
- [ ] 審查者的 prompt 是對抗式（「find issues」），不是驗證式（「is it good」）
- [ ] 發現按 artifact 文字分類（非盲簽），使用優先序：contract misread / actionable / trade-off / noise
- [ ] 已達停止條件（瑣碎發現、3 cycle、或使用者覆寫）
- [ ] 互動模式下，cross-model 對使用者**明確提供**（無論 artifact 風險），且回應在輸出中被承認
- [ ] 非互動模式下，cross-model 被跳過且跳過被宣告
- [ ] 任何外部 CLI 呼叫都先做 PATH 檢查、可運作 binary 測試、與使用者確認語法、明確授權執行
