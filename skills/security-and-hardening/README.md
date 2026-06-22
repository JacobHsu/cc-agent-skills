> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Security and Hardening（安全與加固）

## 概述

針對 Web 應用程式的「安全優先」開發實踐。把每一筆外部輸入都當成有敵意、每一個 secret 都當成神聖不可侵犯、每一個授權檢查都當成必須做。安全不是一個階段——它是每一行碰到使用者資料、認證、或外部系統的程式碼都要遵守的限制。

## 何時使用

- 開發任何接受使用者輸入的東西
- 實作認證或授權
- 儲存或傳輸敏感資料
- 整合外部 API 或服務
- 加入檔案上傳、webhook、或 callback
- 處理付款或 PII 資料

## 流程：先做 Threat Model

沒有 threat model 就硬加的控制都只是猜的。在加固之前，花五分鐘像攻擊者一樣思考：

1. **畫出信任邊界。** 不可信資料從哪裡進入你的系統？HTTP request、表單欄位、檔案上傳、webhook、第三方 API、message queue、以及 **LLM 輸出**。每一個邊界都是攻擊面。
2. **盤點資產。** 什麼值得被偷或被破壞？憑證、PII、付款資料、admin 操作、金流。
3. **對每個邊界跑一遍 STRIDE**——這是快速的視角，不是儀式：

| 威脅 | 問題 | 典型緩解 |
|---|---|---|
| **S**poofing（偽造身份） | 有人可以冒充 user/service 嗎？ | 認證、簽章驗證 |
| **T**ampering（竄改） | 資料在傳輸或儲存中可能被改嗎？ | Integrity check、parameterized query、HTTPS |
| **R**epudiation（否認） | 動作之後可以被否認嗎？ | 對安全事件做 audit log |
| **I**nformation disclosure（資訊洩漏） | 資料會外洩嗎？ | 加密、欄位 allowlist、通用錯誤訊息 |
| **D**enial of service（阻斷服務） | 系統會被淹沒嗎？ | Rate limiting、輸入大小上限、timeout |
| **E**levation of privilege（權限提升） | 使用者可能取得不該有的權限嗎？ | 授權檢查、最小權限 |

4. **在 use case 旁邊寫下 abuse case。** 對每個功能問：「我會怎麼濫用這個？」——然後把它變成你的第一個測試。

如果你沒辦法說出一個功能的信任邊界，那你還沒準備好把它加固。這就是 OWASP **A04: Insecure Design**——大部分破口起源於設計，不是程式碼。

## 三層邊界系統

### Always Do（永遠要做、無例外）

- **在系統邊界驗證所有外部輸入**（API route、表單 handler）
- **所有資料庫查詢都用 parameterized**——絕不把使用者輸入串接進 SQL
- **對輸出做 encode** 防止 XSS（用框架自動 escape，不要繞過）
- **所有外部通訊都用 HTTPS**
- **用 bcrypt/scrypt/argon2 雜湊密碼**（絕不存明文）
- **設定安全 header**（CSP、HSTS、X-Frame-Options、X-Content-Type-Options）
- **Session cookie 用 httpOnly、secure、sameSite**
- **每次發布前跑 `npm audit`**（或等價物）

### Ask First（要先問人類）

- 加入新的認證流程或更動 auth 邏輯
- 儲存新類別的敏感資料（PII、付款資訊）
- 加入新的外部服務整合
- 變更 CORS 設定
- 加入檔案上傳 handler
- 修改 rate limiting 或 throttling
- 授予提升的權限或角色

### Never Do（絕不做）

- **絕不把 secret commit 進版本控管**（API key、密碼、token）
- **絕不 log 敏感資料**（密碼、token、完整信用卡號）
- **絕不把 client-side 驗證當成安全邊界**
- **絕不為了方便而停用安全 header**
- **絕不對使用者提供的資料用 `eval()` 或 `innerHTML`**
- **絕不把 session 存在 client 可存取的儲存區**（auth token 放 localStorage）
- **絕不把 stack trace 或內部錯誤細節暴露給使用者**

## OWASP Top 10 防護模式

這些是防護模式，不是排名。2021 的排序請見 `references/security-checklist.md` 裡的快速參考表。

### Injection（SQL、NoSQL、OS Command）

```typescript
// BAD: 用字串串接造成的 SQL injection
const query = `SELECT * FROM users WHERE id = '${userId}'`;

// GOOD: Parameterized query
const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

// GOOD: ORM with parameterized input
const user = await prisma.user.findUnique({ where: { id: userId } });
```

### Broken Authentication（認證機制失效）

```typescript
// 密碼雜湊
import { hash, compare } from 'bcrypt';

const SALT_ROUNDS = 12;
const hashedPassword = await hash(plaintext, SALT_ROUNDS);
const isValid = await compare(plaintext, hashedPassword);

// Session 管理
app.use(session({
  secret: process.env.SESSION_SECRET,  // 從環境取，不寫在程式碼
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,     // JavaScript 不可存取
    secure: true,       // 僅 HTTPS
    sameSite: 'lax',    // CSRF 保護
    maxAge: 24 * 60 * 60 * 1000,  // 24 小時
  },
}));
```

### Cross-Site Scripting (XSS)

```typescript
// BAD: 把使用者輸入當 HTML 渲染
element.innerHTML = userInput;

// GOOD: 用框架自動 escape（React 預設就會）
return <div>{userInput}</div>;

// 如果你「必須」渲染 HTML，先 sanitize
import DOMPurify from 'dompurify';
const clean = DOMPurify.sanitize(userInput);
```

### Broken Access Control（存取控制失效）

```typescript
// 一定要檢查授權，不只是認證
app.patch('/api/tasks/:id', authenticate, async (req, res) => {
  const task = await taskService.findById(req.params.id);

  // 檢查已認證的 user 擁有這筆資源
  if (task.ownerId !== req.user.id) {
    return res.status(403).json({
      error: { code: 'FORBIDDEN', message: 'Not authorized to modify this task' }
    });
  }

  // 繼續更新
  const updated = await taskService.update(req.params.id, req.body);
  return res.json(updated);
});
```

### Security Misconfiguration（安全設定錯誤）

```typescript
// 安全 header（Express 用 helmet）
import helmet from 'helmet';
app.use(helmet());

// Content Security Policy
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'"],
    styleSrc: ["'self'", "'unsafe-inline'"],  // 能更嚴就更嚴
    imgSrc: ["'self'", 'data:', 'https:'],
    connectSrc: ["'self'"],
  },
}));

// CORS — 限制在已知 origin
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
  credentials: true,
}));
```

### Sensitive Data Exposure（敏感資料暴露）

```typescript
// 絕不把敏感欄位放進 API 回應
function sanitizeUser(user: UserRecord): PublicUser {
  const { passwordHash, resetToken, ...publicFields } = user;
  return publicFields;
}

// Secret 用環境變數
const API_KEY = process.env.STRIPE_API_KEY;
if (!API_KEY) throw new Error('STRIPE_API_KEY not configured');
```

### Server-Side Request Forgery (SSRF)

任何 server 要去 fetch 使用者影響到的 URL ——webhook、「從 URL 匯入」、圖片代理、連結預覽——攻擊者都可以把它導向內部服務（cloud metadata、`localhost`、私有 IP）。

```typescript
// BAD: 使用者給什麼就 fetch 什麼
await fetch(req.body.webhookUrl);

// GOOD: 對 scheme + host 做 allowlist，任何解析出的 IP 是私有就拒絕，禁止 redirect
import { lookup } from 'node:dns/promises';
import ipaddr from 'ipaddr.js';

const ALLOWED_HOSTS = new Set(['hooks.example.com']);

async function assertSafeUrl(raw: string): Promise<URL> {
  const url = new URL(raw);
  if (url.protocol !== 'https:') throw new Error('https only');
  if (!ALLOWED_HOSTS.has(url.hostname)) throw new Error('host not allowed');
  // 解析所有記錄；只要有一個私有/保留位址就失敗
  const addrs = await lookup(url.hostname, { all: true });
  if (addrs.some((a) => ipaddr.parse(a.address).range() !== 'unicast')) {
    throw new Error('private/reserved IP');
  }
  return url;
}

await fetch(await assertSafeUrl(req.body.webhookUrl), { redirect: 'error' });
```

`range() !== 'unicast'` 這個檢查涵蓋 loopback、link-local `169.254.169.254`（cloud metadata，SSRF 第一名目標）、私有、與 unique-local 範圍，IPv4 與 IPv6 都包含。

**注意——這還是有 TOCTOU 漏洞。** `fetch` 在檢查後會再解析一次 DNS，所以攻擊者用短 TTL 的 record 可以在驗證與連線之間重新綁定到內部 IP。對高風險面，要嘛解析一次就連到固定 IP，要嘛在前面放一個過濾 agent（`request-filtering-agent` / `ssrf-req-filter`）。

## 輸入驗證模式

### 在邊界做 Schema 驗證

```typescript
import { z } from 'zod';

const CreateTaskSchema = z.object({
  title: z.string().min(1).max(200).trim(),
  description: z.string().max(2000).optional(),
  priority: z.enum(['low', 'medium', 'high']).default('medium'),
  dueDate: z.string().datetime().optional(),
});

// 在 route handler 做驗證
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid input',
        details: result.error.flatten(),
      },
    });
  }
  // 此時 result.data 已具型別且驗證通過
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

### 檔案上傳安全

```typescript
// 限制檔案類型與大小
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
const MAX_SIZE = 5 * 1024 * 1024; // 5MB

function validateUpload(file: UploadedFile) {
  if (!ALLOWED_TYPES.includes(file.mimetype)) {
    throw new ValidationError('File type not allowed');
  }
  if (file.size > MAX_SIZE) {
    throw new ValidationError('File too large (max 5MB)');
  }
  // 不要相信副檔名 — 若是關鍵情境，去檢查 magic bytes
}
```

## 處理 npm audit 結果的優先順序

不是每個 audit 發現都要立刻處理。用這個決策樹：

```
npm audit 回報了一個漏洞
├── Severity: critical 或 high
│   ├── 漏洞程式碼在你 app 中可到達嗎？
│   │   ├── YES --> 立刻修（更新、patch、或換掉相依）
│   │   └── NO（dev-only 相依、未用到的程式路徑） --> 盡快修，但不是 blocker
│   └── 有修復可用嗎？
│       ├── YES --> 更新到 patched 版本
│       └── NO --> 找 workaround、考慮換掉相依、或加入 allowlist 並訂下 review 日期
├── Severity: moderate
│   ├── 在生產可達？ --> 下個 release cycle 修
│   └── Dev-only？ --> 方便時修，列進 backlog
└── Severity: low
    └── 列管，跟著一般相依更新一起修
```

**關鍵問題：**
- 那個有漏洞的函式真的在你的程式路徑中被呼叫嗎？
- 那個相依是 runtime 相依還是只在 dev？
- 在你的部署情境下，這個漏洞是否實際可被利用（例如 server-side 漏洞，但你的 app 只是 client）？

當你決定延後修，記下原因並訂下 review 日期。

### 供應鏈衛生

`npm audit` 抓得到已知 CVE；它抓不到惡意或 typosquat 的套件。此外：

- **Commit lockfile**，CI 用 `npm ci`（不是 `npm install`）安裝——可重現建置，沒有靜默版本漂移。
- **新增相依前要 review**——維護狀態、下載數、是否真的值得加入。每個相依都是攻擊面（OWASP **A06: Vulnerable Components**、**LLM03: Supply Chain**）。
- **小心不熟套件的 `postinstall` script**——它們在安裝時跑任意程式碼。
- **小心 typosquat**——`cross-env` vs `crossenv`、`react-dom` vs `reactdom`。

## Rate Limiting

```typescript
import rateLimit from 'express-rate-limit';

// 一般 API rate limit
app.use('/api/', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分鐘
  max: 100,                   // 每個 window 100 次
  standardHeaders: true,
  legacyHeaders: false,
}));

// Auth endpoint 更嚴
app.use('/api/auth/', rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,  // 15 分鐘內 10 次
}));
```

## Secret 管理

```
.env 檔案：
  ├── .env.example  → Commit（放佔位值的範本）
  ├── .env          → 不 commit（含真實 secret）
  └── .env.local    → 不 commit（本地覆寫）

.gitignore 必須包含：
  .env
  .env.local
  .env.*.local
  *.pem
  *.key
```

**Commit 前一律檢查：**
```bash
# 檢查不小心被 stage 的 secret
git diff --cached | grep -i "password\|secret\|api_key\|token"
```

**只要 secret 被 commit 過，就一定要 rotate。** 刪掉那行或重寫歷史不夠——只要它上過 remote，就當作已洩漏。先撤銷、重發 key，再從歷史中清除。

## 加固 AI / LLM 功能

如果你的 app 會呼叫 LLM ——chatbot、摘要器、agent、RAG ——它就繼承了一個新的攻擊面。對照 [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/)：

- **把所有 model 輸出當作不可信輸入（LLM05: Improper Output Handling）。** 絕不把 LLM 輸出直接餵進 `eval`、SQL、shell、`innerHTML`、或檔案路徑。要像對原始使用者輸入一樣驗證、encode。
- **假設 prompt 會被劫持（LLM01: Prompt Injection）。** Context window 中的不可信文字——使用者訊息、抓回來的網頁、PDF——都可能挾帶指令。System prompt 不是安全邊界；權限要在程式碼裡執行，不是在 prompt 裡。
- **把 secret 與其他使用者的資料排除在 prompt 之外（LLM02 / LLM07）。** Context 裡的任何東西都可能被回吐出來。不要把 API key、跨租戶資料、或完整 system prompt 放在模型能複述的位置。
- **限制 tool 與 agent 權限（LLM06: Excessive Agency）。** Tool 範圍訂到最小、破壞性或不可逆動作要確認、每個 tool 參數都驗證。
- **限制消耗（LLM10: Unbounded Consumption）。** 限制 token、request rate、loop/遞迴深度，讓刻意構造的輸入無法暴衝成本或讓系統卡死。
- **隔離 retrieval 資料（LLM08: Vector and Embedding Weaknesses）。** RAG 中把 vector store 當成信任邊界：對每個租戶切分 embedding，避免使用者拿到別人的資料；索引前驗證文件，避免被污染的內容導向錯誤答案。

```typescript
// BAD: 把 model 輸出當成指令或當成 markup
const sql = await llm.generate(`Write SQL for: ${userQuestion}`);
await db.query(sql);                                   // 任意 query 執行
container.innerHTML = await llm.reply(userMessage);   // 透過 model 造成 stored XSS

// GOOD: model 輸出是資料 — 防禦性解析、驗證、encode
let intent;
try {
  intent = CommandSchema.parse(JSON.parse(await llm.replyJson(userMessage)));
} catch {
  throw new ValidationError('unexpected model output'); // JSON.parse 或 schema 失敗
}
await runAllowlistedAction(intent.action, intent.params);
container.textContent = await llm.reply(userMessage);
```

## 安全 Review Checklist

```markdown
### Authentication
- [ ] 密碼用 bcrypt/scrypt/argon2 雜湊（salt rounds ≥ 12）
- [ ] Session token 是 httpOnly、secure、sameSite
- [ ] 登入有 rate limiting
- [ ] 密碼重設 token 會過期

### Authorization
- [ ] 每個 endpoint 都檢查 user 權限
- [ ] User 只能存取自己的資源
- [ ] Admin 動作需驗證 admin 角色

### Input
- [ ] 所有使用者輸入在邊界驗證
- [ ] SQL query 全為 parameterized
- [ ] HTML 輸出已 encode/escape
- [ ] Server 端 URL fetch 走 allowlist（不會 SSRF 到內部服務）

### Data
- [ ] 程式碼或版本控管中沒有 secret
- [ ] API 回應排除敏感欄位
- [ ] PII 在 rest 時加密（如適用）

### Infrastructure
- [ ] 已設定安全 header（CSP、HSTS 等）
- [ ] CORS 限制在已知 origin
- [ ] 相依已做漏洞 audit
- [ ] 錯誤訊息不暴露內部

### Supply Chain
- [ ] 已 commit lockfile；CI 用 `npm ci` 安裝
- [ ] 新增相依已被 review（維護、下載量、postinstall script）

### AI / LLM（若有使用）
- [ ] Model 輸出當作不可信（不進 eval/SQL/innerHTML/shell）
- [ ] Secret 與他人資料未進入 prompt
- [ ] Tool/agent 權限有範圍限制；破壞性動作需確認
```
## 參見

更詳細的安全檢查清單與 pre-commit 驗證步驟，請見 `references/security-checklist.md`。

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「這是內部工具，安全不重要」 | 內部工具一樣會被攻破。攻擊者會找最弱的連結。 |
| 「之後再加安全」 | 事後加裝安全比一開始就做困難 10 倍。現在就加。 |
| 「沒人會來打這個」 | 自動掃描器會找到。靠隱晦不是安全。 |
| 「框架會處理安全」 | 框架提供工具不是保證。你還是得正確使用它們。 |
| 「這只是原型」 | 原型會變生產。安全習慣從第一天養成。 |
| 「Threat modeling 在這裡太過了」 | 五分鐘「我會怎麼打這個？」可以避免任何控制都補不回來的設計瑕疵。 |
| 「那只是 LLM 輸出，就只是文字」 | 那段「文字」可能是 SQL、script tag、shell command。當成不可信輸入處理。 |

## 危險訊號

- 使用者輸入直接傳進資料庫 query、shell command、或 HTML 渲染
- Secret 在程式碼或 commit 歷史裡
- API endpoint 沒有認證或授權檢查
- 缺少 CORS 設定或用了 wildcard (`*`) origin
- 認證 endpoint 沒有 rate limiting
- Stack trace 或內部錯誤暴露給使用者
- 相依有已知的 critical 漏洞
- Server fetch 使用者提供的 URL 卻沒有 allowlist（SSRF）
- LLM/model 輸出被傳進 query、DOM、shell、或 `eval`
- Secret、PII、或完整 system prompt 被放進 LLM context window

## 驗證

實作安全相關程式碼後：

- [ ] `npm audit` 沒有 critical 或 high 漏洞
- [ ] 程式碼或 git 歷史中沒有 secret
- [ ] 所有使用者輸入在系統邊界驗證
- [ ] 每個受保護 endpoint 都檢查了認證與授權
- [ ] 回應中有安全 header（用瀏覽器 DevTools 確認）
- [ ] 錯誤回應不暴露內部細節
- [ ] Auth endpoint 有 rate limiting
- [ ] Server 端 URL fetch 對 allowlist 做驗證（不會 SSRF）
- [ ] LLM/model 輸出在使用前已驗證並 encode（若有 AI 功能）
