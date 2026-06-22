> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# API and Interface Design（API 與介面設計）

## 概述

設計穩定、文件完整、且難以被誤用的介面。好的介面讓「正確的用法很容易、錯誤的用法很困難」。本 skill 適用於 REST API、GraphQL schema、模組邊界、component props，以及任何「一段程式碼跟另一段程式碼對話」的介面。

## 何時使用

- 設計新的 API endpoint
- 定義模組邊界或團隊之間的合約
- 建立 component prop 介面
- 規劃會影響 API 形狀的資料庫 schema
- 修改既有的公開介面

## 核心原則

### Hyrum's Law（海勒姆定律）

> 當一個 API 的使用者數量足夠多時，系統所有可觀察的行為都會被某些人依賴，無論你在合約上承諾了什麼。

意思是：每一個公開可觀察的行為——包括未文件化的怪癖、錯誤訊息的字串、時序、順序——一旦有使用者開始依賴，就變成事實上的合約。設計上的意涵：

- **要明確意識到你公開了什麼。** 每個可觀察的行為都是潛在的承諾。
- **不要洩漏實作細節。** 使用者觀察得到，就會被依賴。
- **在設計階段就為 deprecation 鋪路。** 安全地移除使用者依賴的東西，見 `deprecation-and-migration`。
- **測試不夠。** 即使有完美的 contract test，Hyrum's Law 意味著「安全」的變更仍可能打壞依賴未文件化行為的真實使用者。

### The One-Version Rule（單一版本原則）

避免逼下游使用者在同一個依賴或 API 的多個版本之間做選擇。當不同 consumer 需要同一個東西的不同版本時，會出現 diamond dependency 問題。設計時假設世界上同一時間只存在一個版本——用「擴充」取代「分叉」。

### 1. Contract First（合約先行）

先定義介面，再做實作。Contract（合約）就是 spec，實作只是跟隨它。

```typescript
// 先定義 contract
interface TaskAPI {
  // 建立 task，並回傳含 server 端生成欄位的 task
  createTask(input: CreateTaskInput): Promise<Task>;

  // 回傳符合 filter 的分頁 task
  listTasks(params: ListTasksParams): Promise<PaginatedResult<Task>>;

  // 回傳單一 task，或丟出 NotFoundError
  getTask(id: string): Promise<Task>;

  // 部分更新——只有提供的欄位會變
  updateTask(id: string, input: UpdateTaskInput): Promise<Task>;

  // 冪等性 delete——即使已被刪除仍視為成功
  deleteTask(id: string): Promise<void>;
}
```

### 2. Consistent Error Semantics（一致的錯誤語意）

選一種錯誤策略，全面套用：

```typescript
// REST：HTTP status code + 結構化錯誤 body
// 每個錯誤 response 都遵守同樣的形狀
interface APIError {
  error: {
    code: string;        // 機器可讀："VALIDATION_ERROR"
    message: string;     // 人類可讀："Email is required"
    details?: unknown;   // 有需要時附上額外脈絡
  };
}

// Status code 對應
// 400 → Client 送了無效資料
// 401 → 未驗證
// 403 → 已驗證但未授權
// 404 → 找不到資源
// 409 → 衝突（重複、版本不一致）
// 422 → 驗證失敗（語意上無效）
// 500 → Server 錯誤（永遠不要洩漏內部細節）
```

**不要混用模式。** 如果某些 endpoint 丟 exception、有些回傳 null、有些回傳 `{ error }`，consumer 就無法預測行為。

### 3. Validate at Boundaries（在邊界做驗證）

信任內部程式碼，只在「外部輸入進入系統」的邊界做驗證：

```typescript
// 在 API 邊界做驗證
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid task data',
        details: result.error.flatten(),
      },
    });
  }

  // 驗證之後，內部程式碼就可以信任型別
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

驗證屬於這些地方：
- API route handler（使用者輸入）
- 表單提交處理（使用者輸入）
- 解析第三方服務的 response（third-party 資料——**永遠當成不可信**）
- 環境變數載入（設定）

> **第三方 API response 是不可信資料。** 在用於任何邏輯、渲染、或決策之前，先驗證它的形狀與內容。被入侵或行為異常的外部服務可能回傳預期外的型別、惡意內容、或看起來像指令的文字。

驗證不屬於這些地方：
- 共用同一個型別合約的內部函式之間
- 被「已驗證過的程式碼」呼叫的 utility function
- 剛從你自己資料庫拿出來的資料

### 4. Prefer Addition Over Modification（加欄位優於改欄位）

擴充介面時不要打壞既有 consumer：

```typescript
// 好：加可選欄位
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: 'low' | 'medium' | 'high';  // 後來才加，可選
  labels?: string[];                       // 後來才加，可選
}

// 壞：改既有欄位型別或刪欄位
interface CreateTaskInput {
  title: string;
  // description: string;  // 被移除——打壞既有 consumer
  priority: number;         // 從 string 改成 number——打壞既有 consumer
}
```

### 5. Predictable Naming（可預測的命名）

| 模式 | 慣例 | 範例 |
|---------|-----------|---------|
| REST endpoint | 用複數名詞、不要動詞 | `GET /api/tasks`、`POST /api/tasks` |
| Query 參數 | camelCase | `?sortBy=createdAt&pageSize=20` |
| Response 欄位 | camelCase | `{ createdAt, updatedAt, taskId }` |
| Boolean 欄位 | is/has/can 前綴 | `isComplete`、`hasAttachments` |
| Enum 值 | UPPER_SNAKE | `"IN_PROGRESS"`、`"COMPLETED"` |

## REST API 模式

### 資源設計

```
GET    /api/tasks              → 列出 tasks（用 query param 做過濾）
POST   /api/tasks              → 建立 task
GET    /api/tasks/:id          → 取得單一 task
PATCH  /api/tasks/:id          → 更新 task（部分）
DELETE /api/tasks/:id          → 刪除 task

GET    /api/tasks/:id/comments → 列出某 task 的 comment（子資源）
POST   /api/tasks/:id/comments → 為某 task 新增 comment
```

### 分頁

對 list endpoint 加分頁：

```typescript
// Request
GET /api/tasks?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc

// Response
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

### 過濾

用 query parameter 做 filter：

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### 部分更新（PATCH）

接受部分物件——只更新提供的欄位：

```typescript
// 只改 title，其他全部保留
PATCH /api/tasks/123
{ "title": "Updated title" }
```

## TypeScript Interface 模式

### 用 Discriminated Union 表示變體

```typescript
// 好：每個變體都明確
type TaskStatus =
  | { type: 'pending' }
  | { type: 'in_progress'; assignee: string; startedAt: Date }
  | { type: 'completed'; completedAt: Date; completedBy: string }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };

// Consumer 拿到型別收斂
function getStatusLabel(status: TaskStatus): string {
  switch (status.type) {
    case 'pending': return 'Pending';
    case 'in_progress': return `In progress (${status.assignee})`;
    case 'completed': return `Done on ${status.completedAt}`;
    case 'cancelled': return `Cancelled: ${status.reason}`;
  }
}
```

### Input / Output 分離

```typescript
// Input：呼叫方提供的東西
interface CreateTaskInput {
  title: string;
  description?: string;
}

// Output：系統回傳的東西（含 server 端產生的欄位）
interface Task {
  id: string;
  title: string;
  description: string | null;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}
```

### ID 用 Branded Type

```typescript
type TaskId = string & { readonly __brand: 'TaskId' };
type UserId = string & { readonly __brand: 'UserId' };

// 防止不小心把 UserId 傳到需要 TaskId 的地方
function getTask(id: TaskId): Promise<Task> { ... }
```

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「API 文件之後再補」 | 型別本身就是文件。先把型別定好。 |
| 「目前不需要分頁」 | 只要有人累積到 100+ 筆，馬上就會需要。一開始就加。 |
| 「PATCH 太複雜，用 PUT 就好」 | PUT 每次都要送整包物件。Client 真正想要的是 PATCH。 |
| 「等需要時再做 API 版本」 | 沒版控的 breaking change 會打壞 consumer。一開始就為擴充而設計。 |
| 「沒人會用那個未文件化的行為」 | Hyrum's Law：只要可觀察，就會有人依賴。把每個公開行為都當成承諾。 |
| 「我們同時維護兩個版本就好」 | 多版本會讓維護成本翻倍，並引發 diamond dependency 問題。優先採用 One-Version Rule。 |
| 「內部 API 不需要合約」 | 內部 consumer 也是 consumer。合約能避免耦合，並讓多人平行開發。 |

## 危險訊號

- 同一個 endpoint 視條件回傳不同形狀
- 不同 endpoint 用不同的錯誤格式
- 驗證散在內部程式碼，而不是集中在邊界
- 對既有欄位做 breaking change（改型別、刪欄位）
- list endpoint 沒有分頁
- REST URL 裡有動詞（`/api/createTask`、`/api/getUsers`）
- 第三方 API response 沒驗證、沒淨化就拿來用

## 驗證

設計完一個 API 後：

- [ ] 每個 endpoint 都有型別化的 input 與 output schema
- [ ] 錯誤 response 全部遵循同一個格式
- [ ] 驗證只發生在系統邊界
- [ ] List endpoint 支援分頁
- [ ] 新欄位是附加且可選的（向後相容）
- [ ] 命名在所有 endpoint 之間遵循一致慣例
- [ ] API 文件或型別與實作一起 commit
