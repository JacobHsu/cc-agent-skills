> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Code Simplification（程式碼簡化）

> 靈感來自 [Claude Code Simplifier plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)。這裡改寫為「不綁特定模型、以流程為主」的 skill，適用任何 AI 編碼 agent。

## 概述

簡化程式碼——降低複雜度，同時保留完全相同的行為。目標不是「行數更少」，而是「更容易讀、理解、修改、除錯」。每次簡化都要通過一個簡單測試：「一個新進團隊的成員，會比看原版更快理解這版嗎？」

## 何時使用

- 功能可動、測試也過了，但實作感覺比應有的還重
- Code review 標出可讀性或複雜度問題
- 你遇到深層巢狀邏輯、超長函式、或不清不楚的命名
- 重構在時間壓力下寫的程式碼
- 把散落在多檔案的相關邏輯整併
- merge 之後引入了重複或不一致

**不適用的情況：**

- 程式碼已乾淨易讀——不要為簡化而簡化
- 你還沒搞懂它在做什麼——先理解再簡化
- 程式碼是效能關鍵路徑，且「簡化版」會明顯變慢
- 你正打算整個模組重寫——對丟棄品做簡化是浪費

## 五個原則

### 1. Preserve Behavior Exactly（精確保留行為）

不要改它做什麼——只改它怎麼表達。所有輸入、輸出、副作用、錯誤行為、edge case 都必須完全相同。如果不確定一次簡化是否保留行為，就不要做。

```
每次改動之前先問：
→ 對所有輸入，輸出是否相同？
→ 錯誤行為是否相同？
→ 副作用與順序是否保留？
→ 所有既有測試是否能不修改就通過？
```

### 2. Follow Project Conventions（遵循專案慣例）

「簡化」意味著讓 code 更符合 codebase，而不是把外部偏好強加進去。簡化前：

```
1. 讀 CLAUDE.md / 專案慣例
2. 看鄰近 code 如何處理類似模式
3. 在以下面向匹配專案風格：
   - import 排序與模組系統
   - 函式宣告風格
   - 命名慣例
   - 錯誤處理模式
   - 型別標註深度
```

破壞專案一致性的「簡化」不是簡化——是 churn（雜訊）。

### 3. Prefer Clarity Over Cleverness（清楚優於聰明）

當「精簡版」需要讀者暫停思考才能 parse，「明確版」反而比較好。

```typescript
// 不清楚：密集的三元鏈
const label = isNew ? 'New' : isUpdated ? 'Updated' : isArchived ? 'Archived' : 'Active';

// 清楚：可讀的對應
function getStatusLabel(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  if (item.isArchived) return 'Archived';
  return 'Active';
}
```

```typescript
// 不清楚：reduce 鏈內嵌邏輯
const result = items.reduce((acc, item) => ({
  ...acc,
  [item.id]: { ...acc[item.id], count: (acc[item.id]?.count ?? 0) + 1 }
}), {});

// 清楚：給中間步驟命名
const countById = new Map<string, number>();
for (const item of items) {
  countById.set(item.id, (countById.get(item.id) ?? 0) + 1);
}
```

### 4. Maintain Balance（保持平衡）

簡化有它的失敗模式：過度簡化。注意這些陷阱：

- **inline 太兇** —— 移除了一個給概念命名的 helper，呼叫端反而更難讀
- **合併無關邏輯** —— 兩個簡單函式合成一個複雜函式，並不更簡單
- **拿掉「不必要的」抽象** —— 有些抽象存在是為了擴充性或可測試性，不是複雜
- **為行數而優化** —— 行數少不是目標；理解快才是

### 5. Scope to What Changed（限縮在改動範圍）

預設只簡化最近修改的 code。除非被明確要求擴大範圍，否則不要順手重構無關 code。沒範圍的簡化會在 diff 製造雜訊，並冒著意外回歸的風險。

## 簡化流程

### Step 1：動手前先理解（Chesterton's Fence）

改或刪任何東西前，先理解它為什麼存在。這就是 Chesterton's Fence：如果路上看到一道你不懂為什麼存在的圍籬，不要先拆。先理解原因，再決定原因是否仍適用。

```
簡化前先回答：
- 這段 code 的職責是什麼？
- 誰呼叫它？它呼叫誰？
- Edge case 與 error path 是什麼？
- 有沒有 test 定義了預期行為？
- 它可能為什麼會被這樣寫？（效能？平台限制？歷史因素？）
- 看 git blame：這段 code 原本的 context 是什麼？
```

回答不出來，就還沒準備好簡化。先讀更多 context。

### Step 2：找出簡化機會

掃描這些模式——每一個都是具體訊號，不是模糊的氣味。

**結構性複雜度：**

| 模式 | 訊號 | 簡化 |
|---------|--------|----------------|
| 深層巢狀（3 層以上） | 控制流難跟 | 抽 guard clause 或 helper function |
| 長函式（50+ 行） | 多重職責 | 拆成有描述性名字的聚焦小函式 |
| 巢狀三元 | 需要心智堆疊解析 | 改 if/else 鏈、switch、或 lookup object |
| Boolean 參數旗標 | `doThing(true, false, true)` | 改成 options 物件或分開的函式 |
| 重複條件 | 同樣的 `if` 出現多處 | 抽成命名良好的 predicate function |

**命名與可讀性：**

| 模式 | 訊號 | 簡化 |
|---------|--------|----------------|
| 泛名 | `data`、`result`、`temp`、`val`、`item` | 改成描述內容的名字：`userProfile`、`validationErrors` |
| 縮寫 | `usr`、`cfg`、`btn`、`evt` | 用完整單字，除非縮寫是通用的（`id`、`url`、`api`） |
| 誤導名 | 叫 `get` 卻會 mutate 狀態的函式 | 改成反映真實行為的名字 |
| 解釋「做什麼」的註解 | `count++` 上面寫 `// increment counter` | 刪掉——code 已夠清楚 |
| 解釋「為什麼」的註解 | `// 因為 API 在高負載下不穩，所以 retry` | 留下——它帶有 code 無法表達的意圖 |

**冗餘：**

| 模式 | 訊號 | 簡化 |
|---------|--------|----------------|
| 重複邏輯 | 5+ 行的相同 code 出現多處 | 抽成共用函式 |
| 死碼 | 不可達分支、未使用變數、註解掉的區塊 | 移除（確認真的死了之後） |
| 不必要的抽象 | 沒加價值的 wrapper | inline 掉，直接呼叫底層函式 |
| 過度工程的模式 | factory-for-a-factory、只有一個 strategy 的 strategy pattern | 直接寫簡單做法 |
| 多餘的型別斷言 | 對已被推斷的型別再 cast | 移除斷言 |

### Step 3：增量套用

一次一個簡化。每次改完跑測試。**重構變更與功能/修 bug 變更要分開提交。** 既重構又加 feature 的 PR 是兩個 PR——分開。

```
每個簡化：
1. 改動
2. 跑測試套件
3. 過 → commit（或繼續下一個簡化）
4. 不過 → revert 並重新考慮
```

不要把多個簡化批次塞進一個沒測試的變更。如果壞了，你需要知道是哪個簡化造成的。

**500 行原則：** 如果重構會動到超過 500 行，投資在自動化（codemod、sed script、AST transform），不要手動改。這個規模的手動編輯既容易出錯也讓 review 痛苦。

### Step 4：驗證結果

簡化完，退一步看整體：

```
比對前後：
- 簡化版真的更容易理解嗎？
- 有沒有引入與 codebase 不一致的新模式？
- diff 是否乾淨可 review？
- 同事會 approve 這個變更嗎？
```

如果「簡化版」反而更難理解或 review，revert。不是每次簡化嘗試都會成功。

## 語言特定指引

### TypeScript / JavaScript

```typescript
// 簡化：不必要的 async wrapper
// Before
async function getUser(id: string): Promise<User> {
  return await userService.findById(id);
}
// After
function getUser(id: string): Promise<User> {
  return userService.findById(id);
}

// 簡化：囉嗦的條件指派
// Before
let displayName: string;
if (user.nickname) {
  displayName = user.nickname;
} else {
  displayName = user.fullName;
}
// After
const displayName = user.nickname || user.fullName;

// 簡化：手動建陣列
// Before
const activeUsers: User[] = [];
for (const user of users) {
  if (user.isActive) {
    activeUsers.push(user);
  }
}
// After
const activeUsers = users.filter((user) => user.isActive);

// 簡化：多餘的 boolean 回傳
// Before
function isValid(input: string): boolean {
  if (input.length > 0 && input.length < 100) {
    return true;
  }
  return false;
}
// After
function isValid(input: string): boolean {
  return input.length > 0 && input.length < 100;
}
```

### Python

```python
# 簡化：囉嗦的 dict 建構
# Before
result = {}
for item in items:
    result[item.id] = item.name
# After
result = {item.id: item.name for item in items}

# 簡化：用 early return 解巢狀條件
# Before
def process(data):
    if data is not None:
        if data.is_valid():
            if data.has_permission():
                return do_work(data)
            else:
                raise PermissionError("No permission")
        else:
            raise ValueError("Invalid data")
    else:
        raise TypeError("Data is None")
# After
def process(data):
    if data is None:
        raise TypeError("Data is None")
    if not data.is_valid():
        raise ValueError("Invalid data")
    if not data.has_permission():
        raise PermissionError("No permission")
    return do_work(data)
```

### React / JSX

```tsx
// 簡化：囉嗦的條件渲染
// Before
function UserBadge({ user }: Props) {
  if (user.isAdmin) {
    return <Badge variant="admin">Admin</Badge>;
  } else {
    return <Badge variant="default">User</Badge>;
  }
}
// After
function UserBadge({ user }: Props) {
  const variant = user.isAdmin ? 'admin' : 'default';
  const label = user.isAdmin ? 'Admin' : 'User';
  return <Badge variant={variant}>{label}</Badge>;
}

// 簡化：透過中間 component 的 prop drilling
// Before —— 考慮 context 或 composition 是否更好。
// 這是判斷題——標記出來，不要自動重構。
```

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「它跑得起來，別碰它」 | 跑得起來但難讀的 code，壞掉時也難修。現在簡化，每次未來變更都省時間。 |
| 「行數越少越簡單」 | 1 行巢狀三元並不比 5 行 if/else 簡單。簡潔的標準是理解速度，不是行數。 |
| 「順手把這段無關的也簡化一下吧」 | 沒範圍的簡化會製造雜訊 diff，並可能讓你沒打算碰的 code 出現 regression。保持聚焦。 |
| 「型別讓它自帶文件」 | 型別記錄結構，不是意圖。命名良好的函式比型別簽章更能解釋「為什麼」。 |
| 「這個抽象之後可能用得到」 | 不要保留猜測性的抽象。現在沒用就是純複雜度。先移除，需要時再加。 |
| 「原作者一定有理由」 | 也許。看 git blame——套用 Chesterton's Fence。但累積的複雜度經常沒理由，只是壓力下迭代留下的渣。 |
| 「加新 feature 順便重構」 | 重構跟新功能分開。混合變更難 review、難 revert、在歷史中也難理解。 |

## 危險訊號

- 必須改測試才能讓「簡化」過（你大概改了行為）
- 「簡化版」反而更長更難跟
- 把名字改成你的偏好，而不是專案慣例
- 為了「乾淨」而移除錯誤處理
- 簡化你不完全理解的 code
- 把多個簡化批次塞進一個大、難 review 的 commit
- 沒被要求就跑去重構任務範圍外的 code

## 驗證

完成一輪簡化後：

- [ ] 所有既有測試不需修改就通過
- [ ] Build 成功且無新警告
- [ ] linter/formatter 通過（沒有風格回歸）
- [ ] 每個簡化都是可 review 的增量變更
- [ ] diff 乾淨——沒夾雜無關變更
- [ ] 簡化後的 code 符合專案慣例（對照 CLAUDE.md 或等價文件）
- [ ] 沒移除或弱化錯誤處理
- [ ] 沒留下死碼（未使用 import、不可達分支）
- [ ] 同事或 review agent 會把這個變更視為淨改善並 approve
