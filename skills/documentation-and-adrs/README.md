> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Documentation and ADRs（文件與架構決策紀錄）

## 概述

記錄決策，不只是程式碼。最有價值的文件捕捉的是「**為什麼**」——導致該決策的脈絡、限制、取捨。程式碼顯示「**做了什麼**」；文件解釋「**為何這樣做**」以及「**考慮過哪些替代方案**」。這份脈絡對於未來在這個 codebase 工作的人類與 agent 至關重要。

## 何時使用

- 做出重要的架構決策
- 在競爭性方案之間取捨
- 新增或變更公開 API
- 推出會改變使用者可見行為的功能
- 讓新團隊成員（或 agent）上手專案
- 當你發現自己一直在重複解釋同樣的事

**不適用：** 不要為顯而易見的程式碼寫文件。不要加只是覆述程式碼的註解。不要為一次性原型寫文件。

## Architecture Decision Records（ADR，架構決策紀錄）

ADR 捕捉重要技術決策背後的推理。它們是你能寫的最高價值文件。

### 何時撰寫 ADR

- 選擇框架、函式庫、或主要相依套件
- 設計資料模型或資料庫 schema
- 選擇 authentication 策略
- 決定 API 架構（REST vs. GraphQL vs. tRPC）
- 在建置工具、託管平台、基礎設施之間取捨
- 任何「反悔成本很高」的決策

### ADR 範本

把 ADR 放在 `docs/decisions/`，採用順序編號：

```markdown
# ADR-001: Use PostgreSQL for primary database

## Status
Accepted | Superseded by ADR-XXX | Deprecated

## Date
2025-01-15

## Context
We need a primary database for the task management application. Key requirements:
- Relational data model (users, tasks, teams with relationships)
- ACID transactions for task state changes
- Support for full-text search on task content
- Managed hosting available (for small team, limited ops capacity)

## Decision
Use PostgreSQL with Prisma ORM.

## Alternatives Considered

### MongoDB
- Pros: Flexible schema, easy to start with
- Cons: Our data is inherently relational; would need to manage relationships manually
- Rejected: Relational data in a document store leads to complex joins or data duplication

### SQLite
- Pros: Zero configuration, embedded, fast for reads
- Cons: Limited concurrent write support, no managed hosting for production
- Rejected: Not suitable for multi-user web application in production

### MySQL
- Pros: Mature, widely supported
- Cons: PostgreSQL has better JSON support, full-text search, and ecosystem tooling
- Rejected: PostgreSQL is the better fit for our feature requirements

## Consequences
- Prisma provides type-safe database access and migration management
- We can use PostgreSQL's full-text search instead of adding Elasticsearch
- Team needs PostgreSQL knowledge (standard skill, low risk)
- Hosting on managed service (Supabase, Neon, or RDS)
```

### ADR 生命週期

```
PROPOSED → ACCEPTED → (SUPERSEDED or DEPRECATED)
```

- **不要刪除舊 ADR。** 它們捕捉歷史脈絡。
- 當決策改變時，寫一份新 ADR，引用並取代舊的。

## Inline Documentation（行內文件）

### 何時加註解

註解寫「**為什麼**」，不是「**做什麼**」：

```typescript
// BAD: Restates the code
// Increment counter by 1
counter += 1;

// GOOD: Explains non-obvious intent
// Rate limit uses a sliding window — reset counter at window boundary,
// not on a fixed schedule, to prevent burst attacks at window edges
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

### 何時不要加註解

```typescript
// Don't comment self-explanatory code
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// Don't leave TODO comments for things you should just do now
// TODO: add error handling  ← Just add it

// Don't leave commented-out code
// const oldImplementation = () => { ... }  ← Delete it, git has history
```

### 文件化已知地雷（Gotcha）

```typescript
/**
 * IMPORTANT: This function must be called before the first render.
 * If called after hydration, it causes a flash of unstyled content
 * because the theme context isn't available during SSR.
 *
 * See ADR-003 for the full design rationale.
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API 文件

對公開 API（REST、GraphQL、函式庫介面）：

### 行內 + 型別（TypeScript 首選）

```typescript
/**
 * Creates a new task.
 *
 * @param input - Task creation data (title required, description optional)
 * @returns The created task with server-generated ID and timestamps
 * @throws {ValidationError} If title is empty or exceeds 200 characters
 * @throws {AuthenticationError} If the user is not authenticated
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

### REST API 的 OpenAPI / Swagger

```yaml
paths:
  /api/tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: Validation error
```

## README 結構

每個專案都應該有一份 README，涵蓋：

```markdown
# Project Name

One-paragraph description of what this project does.

## Quick Start
1. Clone the repo
2. Install dependencies: `npm install`
3. Set up environment: `cp .env.example .env`
4. Run the dev server: `npm run dev`

## Commands
| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm test` | Run tests |
| `npm run build` | Production build |
| `npm run lint` | Run linter |

## Architecture
Brief overview of the project structure and key design decisions.
Link to ADRs for details.

## Contributing
How to contribute, coding standards, PR process.
```

## Changelog 維護

對已出貨的功能：

```markdown
# Changelog

## [1.2.0] - 2025-01-20
### Added
- Task sharing: users can share tasks with team members (#123)
- Email notifications for task assignments (#124)

### Fixed
- Duplicate tasks appearing when rapidly clicking create button (#125)

### Changed
- Task list now loads 50 items per page (was 20) for better UX (#126)
```

## 給 Agent 的文件

對 AI agent context 的特別考量：

- **CLAUDE.md / 規則檔**——記錄專案慣例，讓 agent 遵循
- **規格檔**——保持規格更新，讓 agent 做對的東西
- **ADR**——幫 agent 了解過去決策為何如此（避免重新決策）
- **行內地雷說明**——避免 agent 踩進已知陷阱

## 常見的合理化

| 合理化 | 真相 |
|---|---|
| 「程式碼會自己說明」 | 程式碼顯示「做什麼」，不顯示「為什麼」、「拒絕了哪些選項」、「有哪些限制」。 |
| 「等 API 穩定再寫文件」 | API 文件化後反而穩定得更快。文件是設計的第一個測試。 |
| 「沒人讀文件」 | Agent 會讀。未來的工程師會讀。3 個月後的你也會讀。 |
| 「ADR 是額外開銷」 | 10 分鐘的 ADR 可以避免 6 個月後再為同一決策辯論 2 小時。 |
| 「註解會過時」 | 解釋「為什麼」的註解是穩定的。解釋「做什麼」的會過時——所以你只寫前者。 |

## 危險訊號

- 架構決策沒有書面理由
- 公開 API 沒有文件或型別
- README 沒解釋如何執行專案
- 註解掉的程式碼而不是刪除
- 放好幾週的 TODO 註解
- 有重大架構選擇的專案沒有 ADR
- 文件複述程式碼而不是解釋意圖

## 驗證

文件化完成後：

- [ ] 所有重要架構決策都有 ADR
- [ ] README 涵蓋 quick start、commands、架構概觀
- [ ] API 函式有參數與回傳型別文件
- [ ] 已知地雷在它們發生的地方就有行內文件
- [ ] 沒有殘留註解掉的程式碼
- [ ] 規則檔（CLAUDE.md 等）是最新且正確的
