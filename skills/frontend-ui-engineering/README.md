> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Frontend UI Engineering（前端 UI 工程）

## 概述

打造可上線品質的使用者介面：具備無障礙、效能良好、視覺精緻。目標是讓 UI 看起來像是一位有設計意識的工程師、在一流公司寫出來的東西——而不是像 AI 隨手生成的。這意味著真正遵循 design system、正確處理無障礙、深思熟慮的互動模式，並且沒有那種千篇一律的「AI 美學」。

## 何時使用

- 建立新的 UI 元件或頁面
- 修改既有面向使用者的介面
- 實作 responsive layout
- 加入互動性或狀態管理
- 修復視覺或 UX 問題

## 元件架構

### 檔案結構

把所有跟元件相關的東西放在一起（colocate）：

```
src/components/
  TaskList/
    TaskList.tsx          # 元件實作
    TaskList.test.tsx     # 測試
    TaskList.stories.tsx  # Storybook stories（如有使用）
    use-task-list.ts      # 自訂 hook（狀態較複雜時）
    types.ts              # 元件專屬的型別（如需要）
```

### 元件模式

**偏好 composition 而非 configuration：**

```tsx
// Good：可組合
<Card>
  <CardHeader>
    <CardTitle>Tasks</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// Avoid：過度設定
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**讓元件保持聚焦：**

```tsx
// Good：只做一件事
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**將資料取得與呈現分開：**

```tsx
// Container：處理資料
export function TaskListContainer() {
  const { tasks, isLoading, error } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} />;
}

// Presentation：處理渲染
export function TaskList({ tasks }: { tasks: Task[] }) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} />)}
    </ul>
  );
}
```

## 狀態管理

**選擇能解決問題的最簡單方案：**

```
Local state (useState)           → 元件內部 UI 狀態
Lifted state                     → 在 2-3 個同層元件之間共享
Context                          → Theme、auth、locale（讀多寫少）
URL state (searchParams)         → Filter、分頁、可分享的 UI 狀態
Server state (React Query, SWR)  → 帶快取的遠端資料
Global store (Zustand, Redux)    → 跨應用共享的複雜 client 狀態
```

**避免 prop drilling 超過 3 層。** 如果你透過完全不使用 props 的元件層層傳遞，請改用 context 或重組元件樹。

## 遵循 Design System

### 避免「AI 美學」

AI 生成的 UI 有可辨識的模式，全部要避開：

| AI 預設 | 為何是問題 | 上線品質做法 |
|---|---|---|
| 全部紫色／靛色 | 模型預設使用視覺上「安全」的色盤，導致每個 app 長得都一樣 | 使用專案實際的色盤 |
| 過多漸層 | 漸層增加視覺噪音，與多數 design system 衝突 | 平塗，或符合 design system 的微妙漸層 |
| 全部圓角（rounded-2xl） | 最大圓角給人「友善」感，但忽略真實設計中圓角的層次 | 使用 design system 一致的 border-radius |
| 通用 hero section | 模板式排版，與實際內容或使用者需求無關 | 以內容為先的排版 |
| Lorem ipsum 風格文案 | 佔位文字會隱藏真實內容才會浮現的排版問題（長度、換行、溢出） | 真實的佔位內容 |
| 到處過大的 padding | 統一寬鬆的 padding 破壞視覺層次，浪費螢幕空間 | 一致的間距 scale |
| 罐頭式 card grid | 統一 grid 是排版偷懶，忽略資訊優先順序與掃讀模式 | 以目的驅動的排版 |
| 厚重陰影 | 多層陰影增加深度，但會與內容競爭並拖慢低階裝置渲染 | 除非 design system 指定，否則使用淡或無陰影 |

### 間距與排版

使用一致的間距 scale，不要自創數值：

```css
/* 使用 scale：0.25rem 為單位（或專案使用的單位） */
/* Good */  padding: 1rem;      /* 16px */
/* Good */  gap: 0.75rem;       /* 12px */
/* Bad */   padding: 13px;      /* 不在任何 scale 上 */
/* Bad */   margin-top: 2.3rem; /* 不在任何 scale 上 */
```

### Typography

尊重字級層次：

```
h1 → 頁面標題（每頁一個）
h2 → 區塊標題
h3 → 次區塊標題
body → 預設文字
small → 次要／輔助文字
```

不要跳過 heading 等級。不要把 heading 樣式套在非 heading 內容上。

### 色彩

- 使用語意色 token：`text-primary`、`bg-surface`、`border-default`——不要用原始 hex
- 確保足夠對比（一般文字 4.5:1，大字體 3:1）
- 不要單靠顏色傳遞資訊（同時搭配 icon、文字或圖案）

## 無障礙（WCAG 2.1 AA）

每個元件都必須符合下列標準：

### 鍵盤操作

```tsx
// 每個可互動元素都必須能用鍵盤操作
<button onClick={handleClick}>Click me</button>        // ✓ 預設可 focus
<div onClick={handleClick}>Click me</div>               // ✗ 不可 focus
<div role="button" tabIndex={0} onClick={handleClick}    // ✓ 但更建議直接用 <button>
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  Click me
</div>
```

### ARIA Label

```tsx
// 為缺少可見文字的可互動元素加上 label
<button aria-label="Close dialog"><XIcon /></button>

// 為表單欄位加上 label
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// 或在沒有可見 label 時使用 aria-label
<input aria-label="Search tasks" type="search" />
```

### Focus 管理

```tsx
// 當內容改變時移動 focus
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  // 開啟時把 focus 困在 dialog 內
  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>Close</button>
      {/* dialog content */}
    </dialog>
  );
}
```

### 有意義的 Empty 與 Error 狀態

```tsx
// 不要顯示空白畫面
function TaskList({ tasks }: { tasks: Task[] }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">No tasks</h3>
        <p className="mt-1 text-sm text-muted">Get started by creating a new task.</p>
        <Button className="mt-4" onClick={onCreateTask}>Create Task</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## Responsive Design

從 mobile 開始設計，再往上擴充：

```tsx
// Tailwind：mobile-first responsive
<div className="
  grid grid-cols-1      /* Mobile：單欄 */
  sm:grid-cols-2        /* Small：兩欄 */
  lg:grid-cols-3        /* Large：三欄 */
  gap-4
">
```

在這些斷點測試：320px、768px、1024px、1440px。

## 載入與轉場

```tsx
// Skeleton loading（內容載入用 skeleton，不要用 spinner）
function TaskListSkeleton() {
  return (
    <div className="space-y-3" aria-busy="true" aria-label="Loading tasks">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// Optimistic update 提升感受速度
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      queryClient.setQueryData(['tasks'], (old: Task[]) =>
        old.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
  });
}
```

## 延伸閱讀

詳細的無障礙要求與測試工具請見 `references/accessibility-checklist.md`。

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「無障礙是 nice-to-have」 | 在許多司法管轄區是法律要求，也是工程品質標準。 |
| 「之後再做 responsive」 | 事後改 responsive 比一開始就做難 3 倍。 |
| 「設計還沒定稿，先不套樣式」 | 用 design system 的預設值。沒套樣式的 UI 會給 reviewer 留下糟糕的第一印象。 |
| 「這只是 prototype」 | Prototype 會變成上線程式碼。把基礎打好。 |
| 「現在先用 AI 美學沒關係」 | 那會釋出低品質訊號。從一開始就用專案實際的 design system。 |

## 危險訊號

- 元件超過 200 行（拆開）
- 行內樣式或任意 pixel 值
- 缺少 error state、loading state 或 empty state
- 沒做鍵盤操作測試
- 只用顏色表示狀態（紅／綠卻沒有文字或 icon）
- 通用「AI 風格」（紫色漸層、過大 card、罐頭排版）

## 驗證

建好 UI 之後：

- [ ] 元件渲染時沒有 console error
- [ ] 所有可互動元素都能用鍵盤操作（用 Tab 走過整頁）
- [ ] 螢幕閱讀器能正確傳達頁面內容與結構
- [ ] Responsive：在 320px、768px、1024px、1440px 都能正常運作
- [ ] Loading、error、empty 狀態都有處理
- [ ] 遵循專案 design system（間距、色彩、typography）
- [ ] Dev tools 或 axe-core 沒有無障礙警告
