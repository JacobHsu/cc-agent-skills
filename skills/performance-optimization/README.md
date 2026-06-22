> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Performance Optimization（效能優化）

## 概述

先量測，再優化。沒有量測就動手調效能等於用猜的——而猜測只會帶來過早優化，徒增複雜度卻沒改善真正重要的東西。先 profile、找出真正的瓶頸、修掉它、再量一次。只優化量測證明重要的地方。

## 何時使用

- 規格中存在效能要求（載入時間預算、回應時間 SLA）
- 使用者或監控回報變慢
- Core Web Vitals 分數低於門檻
- 你懷疑某個變更引入了 regression
- 正在開發需要處理大量資料或高流量的功能

**不適用的情況：** 在沒有問題證據之前不要先優化。過早優化所增加的複雜度，比換來的效能成本更高。

## Core Web Vitals 目標

| 指標 | Good（良好） | Needs Improvement（需改進） | Poor（差） |
|--------|------|-------------------|------|
| **LCP** (Largest Contentful Paint) | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| **INP** (Interaction to Next Paint) | ≤ 200ms | ≤ 500ms | > 500ms |
| **CLS** (Cumulative Layout Shift) | ≤ 0.1 | ≤ 0.25 | > 0.25 |

## 優化工作流程

```
1. MEASURE  → 用真實資料建立基準
2. IDENTIFY → 找出實際瓶頸（不是猜的）
3. FIX      → 處理具體的瓶頸
4. VERIFY   → 再量一次，確認有改善
5. GUARD    → 加上監控或測試以防 regression
```

### Step 1：量測

兩種互補的方法——兩者都用：

- **Synthetic（合成測試，Lighthouse、DevTools Performance 分頁）：** 受控條件、可重現。最適合 CI 上偵測 regression 與隔離特定問題。
- **RUM（Real User Monitoring，web-vitals 函式庫、CrUX）：** 在真實條件下的真實使用者資料。要驗證修正是否真的改善了使用者體驗，必須靠 RUM。

**Frontend：**
```bash
# Synthetic: Chrome DevTools 中的 Lighthouse（或 CI）
# Chrome DevTools → Performance 分頁 → Record
# Chrome DevTools MCP → Performance trace

# RUM: 在程式碼中使用 Web Vitals 函式庫
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```

**Backend：**
```bash
# 回應時間記錄
# Application Performance Monitoring (APM)
# 帶時間戳的資料庫查詢日誌

# 簡單計時
console.time('db-query');
const result = await db.query(...);
console.timeEnd('db-query');
```

### 從哪裡開始量測

用症狀來決定第一步要量什麼：

```
What is slow?
├── First page load（首次載入）
│   ├── Bundle 太大？ --> 量 bundle size，檢查 code splitting
│   ├── Server 回應慢？ --> 在 DevTools Network waterfall 量 TTFB
│   │   ├── DNS 太久？ --> 對已知 origin 加上 dns-prefetch / preconnect
│   │   ├── TCP/TLS 太久？ --> 啟用 HTTP/2、檢查邊緣部署、keep-alive
│   │   └── Waiting (server) 太久？ --> Profile 後端、檢查 query 與 caching
│   └── Render-blocking resources？ --> 檢查 network waterfall 中 CSS/JS 的阻塞
├── Interaction feels sluggish（互動卡頓）
│   ├── UI 點擊後凍結？ --> Profile main thread，找 long tasks (>50ms)
│   ├── 表單輸入延遲？ --> 檢查 re-renders、controlled component 的負擔
│   └── 動畫卡頓？ --> 檢查 layout thrashing、forced reflow
├── Page after navigation（換頁後的頁面）
│   ├── 在載資料？ --> 量 API 回應時間，檢查是否有 waterfall
│   └── Client rendering？ --> Profile component render 時間，檢查 N+1 fetch
└── Backend / API
    ├── 單一 endpoint 慢？ --> Profile 資料庫 query、檢查 index
    ├── 所有 endpoint 都慢？ --> 檢查 connection pool、memory、CPU
    └── 偶發慢？ --> 檢查 lock contention、GC 暫停、外部相依
```

### Step 2：找出瓶頸

依類別常見的瓶頸：

**Frontend：**

| 症狀 | 可能原因 | 調查方式 |
|---------|-------------|---------------|
| LCP 慢 | 大圖、render-blocking resource、server 慢 | 看 network waterfall、圖片大小 |
| CLS 高 | 圖片沒指定寬高、晚載入的內容、font shift | 檢查 layout shift attribution |
| INP 差 | 主執行緒上的重 JS、大量 DOM 更新 | 在 Performance trace 看 long tasks |
| 首次載入慢 | Bundle 太大、網路請求太多 | 檢查 bundle size、code splitting |

**Backend：**

| 症狀 | 可能原因 | 調查方式 |
|---------|-------------|---------------|
| API 回應慢 | N+1 queries、缺 index、未優化的 query | 看資料庫 query log |
| 記憶體成長 | 殘留的 reference、無上限的 cache、巨大 payload | Heap snapshot 分析 |
| CPU 飆高 | 同步重運算、regex backtracking | CPU profiling |
| 高延遲 | 缺 caching、重複運算、network hop 多 | 在整個 stack 追蹤 request |

### Step 3：修掉常見的 anti-pattern

#### N+1 Queries（Backend）

```typescript
// BAD: N+1 — 每個 task 都各查一次 owner
const tasks = await db.tasks.findMany();
for (const task of tasks) {
  task.owner = await db.users.findUnique({ where: { id: task.ownerId } });
}

// GOOD: 用 join/include 一次查完
const tasks = await db.tasks.findMany({
  include: { owner: true },
});
```

#### 沒上限的資料抓取

```typescript
// BAD: 抓全部 record
const allTasks = await db.tasks.findMany();

// GOOD: 分頁加上限
const tasks = await db.tasks.findMany({
  take: 20,
  skip: (page - 1) * 20,
  orderBy: { createdAt: 'desc' },
});
```

#### 缺少圖片優化（Frontend）

```html
<!-- BAD: 沒寬高、沒格式優化 -->
<img src="/hero.jpg" />

<!-- GOOD: Hero / LCP 圖片 — art direction + resolution switching，高優先級 -->
<!--
  結合兩種技巧：
  - Art direction (media): 不同斷點用不同的裁切/構圖
  - Resolution switching (srcset + sizes): 對應螢幕密度的正確檔案大小
-->
<picture>
  <!-- Mobile: 直式裁切 (8:10) -->
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.avif 400w, /hero-mobile-800.avif 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/avif"
  />
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.webp 400w, /hero-mobile-800.webp 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/webp"
  />
  <!-- Desktop: 橫式裁切 (2:1) -->
  <source
    srcset="/hero-800.avif 800w, /hero-1200.avif 1200w, /hero-1600.avif 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/avif"
  />
  <source
    srcset="/hero-800.webp 800w, /hero-1200.webp 1200w, /hero-1600.webp 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/webp"
  />
  <img
    src="/hero-desktop.jpg"
    width="1200"
    height="600"
    fetchpriority="high"
    alt="Hero image description"
  />
</picture>

<!-- GOOD: 在 fold 以下的圖片 — lazy load + async decoding -->
<img
  src="/content.webp"
  width="800"
  height="400"
  loading="lazy"
  decoding="async"
  alt="Content image description"
/>
```

#### 不必要的 re-render（React）

```tsx
// BAD: 每次 render 都建立新物件，造成子元件 re-render
function TaskList() {
  return <TaskFilters options={{ sortBy: 'date', order: 'desc' }} />;
}

// GOOD: 穩定的 reference
const DEFAULT_OPTIONS = { sortBy: 'date', order: 'desc' } as const;
function TaskList() {
  return <TaskFilters options={DEFAULT_OPTIONS} />;
}

// 對昂貴的元件用 React.memo
const TaskItem = React.memo(function TaskItem({ task }: Props) {
  return <div>{/* expensive render */}</div>;
});

// 對昂貴的運算用 useMemo
function TaskStats({ tasks }: Props) {
  const stats = useMemo(() => calculateStats(tasks), [tasks]);
  return <div>{stats.completed} / {stats.total}</div>;
}
```

#### Bundle 過大

```typescript
// 現代 bundler（Vite、webpack 5+）對 named import 會自動 tree-shake，
// 前提是相依套件以 ESM 發行，且 package.json 標示 `sideEffects: false`。
// 改 import 風格前先 profile——真正的收益來自 splitting 與 lazy loading。

// GOOD: 對重且少用的功能用 dynamic import
const ChartLibrary = lazy(() => import('./ChartLibrary'));

// GOOD: 用 Suspense 包住的 route 層級 code splitting
const SettingsPage = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <SettingsPage />
    </Suspense>
  );
}
```

#### 缺少 caching（Backend）

```typescript
// 對「常讀、少改」的資料做 cache
const CACHE_TTL = 5 * 60 * 1000; // 5 分鐘
let cachedConfig: AppConfig | null = null;
let cacheExpiry = 0;

async function getAppConfig(): Promise<AppConfig> {
  if (cachedConfig && Date.now() < cacheExpiry) {
    return cachedConfig;
  }
  cachedConfig = await db.config.findFirst();
  cacheExpiry = Date.now() + CACHE_TTL;
  return cachedConfig;
}

// 對靜態資源加上 HTTP cache header
app.use('/static', express.static('public', {
  maxAge: '1y',           // cache 一年
  immutable: true,        // 永不 revalidate（檔名用 content hashing）
}));

// API 回應的 Cache-Control
res.set('Cache-Control', 'public, max-age=300'); // 5 分鐘
```

## Performance Budget（效能預算）

設好預算，並且強制執行：

```
JavaScript bundle: < 200KB gzipped（首次載入）
CSS: < 50KB gzipped
Images: < 200KB per image（above the fold）
Fonts: < 100KB total
API response time: < 200ms (p95)
Time to Interactive: < 3.5s on 4G
Lighthouse Performance score: ≥ 90
```

**在 CI 中強制：**
```bash
# Bundle size 檢查
npx bundlesize --config bundlesize.config.json

# Lighthouse CI
npx lhci autorun
```

## 參見

更詳細的效能檢查清單、優化指令、與 anti-pattern 參考，請見 `references/performance-checklist.md`。


## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「之後再優化」 | 效能債會複利。明顯的 anti-pattern 現在就修，micro-optimization 可以延後。 |
| 「在我電腦上很快」 | 你的電腦不是使用者的。在有代表性的硬體與網路上 profile。 |
| 「這個優化很明顯」 | 沒量你就不知道。先 profile。 |
| 「使用者不會注意到 100ms」 | 研究顯示 100ms 的延遲會影響轉換率。使用者比你想的更敏感。 |
| 「框架會處理效能」 | 框架可以避免一些問題，但無法修掉 N+1 query 或過大的 bundle。 |

## 危險訊號

- 沒有 profiling 資料支持就動手優化
- 資料抓取出現 N+1 query 模式
- List endpoint 沒有分頁
- 圖片沒有寬高、lazy loading、或 responsive 尺寸
- Bundle size 在沒人 review 的情況下不斷成長
- 生產環境沒有 performance monitoring
- 到處都是 `React.memo` 與 `useMemo`（濫用跟漏用一樣糟）

## 驗證

任何效能相關的變更之後：

- [ ] 有 before / after 的量測數字（具體數值）
- [ ] 具體的瓶頸已被找出並處理
- [ ] Core Web Vitals 在「Good」門檻內
- [ ] Bundle size 沒有顯著增加
- [ ] 新的資料抓取程式碼裡沒有 N+1 query
- [ ] CI 上的 performance budget 通過（如有設定）
- [ ] 既有的測試仍然通過（優化沒有改壞行為）
