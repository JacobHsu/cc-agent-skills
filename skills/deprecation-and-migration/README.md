> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Deprecation and Migration（淘汰與遷移）

## 概述

程式碼是負債，不是資產。每一行程式碼都有持續的維護成本——要修 bug、要更新相依套件、要打安全 patch、要讓新工程師上手。Deprecation 是把不再產生足夠價值的程式碼移除掉的紀律；migration 則是把使用者安全地從舊系統搬到新系統的流程。

大多數工程組織擅長「建造東西」，卻很少組織擅長「拿掉東西」。這個 skill 就是補上這個落差。

## 何時使用

- 用新的系統、API、或函式庫取代舊的
- 收掉一個已經不需要的功能
- 合併重複的實作
- 移除沒人負責但人人依賴的死程式碼
- 規劃一個新系統的生命週期（deprecation 規劃從設計時就開始）
- 決定要維護一個 legacy 系統還是投資於遷移

## 核心原則

### Code Is a Liability（程式碼是負債）

每一行程式碼都有持續成本：需要測試、文件、安全 patch、相依套件更新，以及在附近工作的人付出的心智負擔。程式碼的價值在於它提供的功能，而不是程式碼本身。當同樣的功能可以用更少的程式碼、更低的複雜度、或更好的抽象提供時——舊程式碼就該走了。

### Hyrum's Law 讓移除變難

使用者夠多的時候，每一個可觀察的行為都會被依賴——包括 bug、時序怪癖、未文件化的副作用。這就是為什麼 deprecation 需要主動遷移，而不只是宣布。當使用者依賴的行為新版不會複製時，他們無法「直接切換」。

### Deprecation 規劃從設計時就開始

建造新東西時，問：「3 年後我們要怎麼移除它？」用乾淨介面、feature flags、最小化暴露面所設計的系統，比把實作細節到處外洩的系統更容易被淘汰。

## Deprecation 決策

淘汰任何東西之前，先回答這些問題：

```
1. Does this system still provide unique value?
   → If yes, maintain it. If no, proceed.

2. How many users/consumers depend on it?
   → Quantify the migration scope.

3. Does a replacement exist?
   → If no, build the replacement first. Don't deprecate without an alternative.

4. What's the migration cost for each consumer?
   → If trivially automated, do it. If manual and high-effort, weigh against maintenance cost.

5. What's the ongoing maintenance cost of NOT deprecating?
   → Security risk, engineer time, opportunity cost of complexity.
```

## Compulsory vs Advisory Deprecation（強制 vs 建議性淘汰）

| 類型 | 何時使用 | 機制 |
|------|-------------|-----------|
| **Advisory** | 遷移是選擇性的、舊系統穩定 | 警告、文件、提醒。使用者依自己時程遷移。 |
| **Compulsory** | 舊系統有安全問題、阻擋進展、或維護成本不可承受 | 硬性期限。舊系統將在 X 日前移除。提供遷移工具。 |

**預設使用 advisory。** 只有當維護成本或風險足以正當化強制遷移時才用 compulsory。Compulsory deprecation 必須提供遷移工具、文件、與支援——不能只是宣布一個期限。

## 遷移流程

### Step 1：先打造替代品

沒有可用的替代方案就不要淘汰。替代品必須：

- 涵蓋舊系統所有關鍵 use case
- 有文件與遷移指南
- 已在 production 驗證（不是「理論上更好」）

### Step 2：宣告與文件化

```markdown
## Deprecation Notice: OldService

**Status:** Deprecated as of 2025-03-01
**Replacement:** NewService (see migration guide below)
**Removal date:** Advisory — no hard deadline yet
**Reason:** OldService requires manual scaling and lacks observability.
            NewService handles both automatically.

### Migration Guide
1. Replace `import { client } from 'old-service'` with `import { client } from 'new-service'`
2. Update configuration (see examples below)
3. Run the migration verification script: `npx migrate-check`
```

### Step 3：漸進式遷移

一次遷移一個 consumer，不是一次全做。每個 consumer：

```
1. Identify all touchpoints with the deprecated system
2. Update to use the replacement
3. Verify behavior matches (tests, integration checks)
4. Remove references to the old system
5. Confirm no regressions
```

**Churn Rule（流失法則）：** 如果你擁有要被淘汰的基礎設施，你就有責任遷移你的使用者——或提供向下相容、不需遷移的更新。不要宣布 deprecation 然後丟給使用者自己想辦法。

### Step 4：移除舊系統

只有當所有 consumer 都遷移完才執行：

```
1. Verify zero active usage (metrics, logs, dependency analysis)
2. Remove the code
3. Remove associated tests, documentation, and configuration
4. Remove the deprecation notices
5. Celebrate — removing code is an achievement
```

## 遷移模式

### Strangler Pattern（絞殺者模式）

讓舊系統與新系統並行。把流量漸進地從舊轉到新。當舊系統處理 0% 流量時，移除它。

```
Phase 1: New system handles 0%, old handles 100%
Phase 2: New system handles 10% (canary)
Phase 3: New system handles 50%
Phase 4: New system handles 100%, old system idle
Phase 5: Remove old system
```

### Adapter Pattern（轉接器模式）

建立 adapter 把舊介面的呼叫翻譯到新實作。Consumer 繼續使用舊介面，你在後端遷移。

```typescript
// Adapter: old interface, new implementation
class LegacyTaskService implements OldTaskAPI {
  constructor(private newService: NewTaskService) {}

  // Old method signature, delegates to new implementation
  getTask(id: number): OldTask {
    const task = this.newService.findById(String(id));
    return this.toOldFormat(task);
  }
}
```

### Feature Flag Migration（功能旗標遷移）

用 feature flag 一次切換一個 consumer 從舊系統到新系統：

```typescript
function getTaskService(userId: string): TaskService {
  if (featureFlags.isEnabled('new-task-service', { userId })) {
    return new NewTaskService();
  }
  return new LegacyTaskService();
}
```

## Zombie Code（殭屍程式碼）

殭屍程式碼是沒人擁有但人人依賴的程式碼。它沒被主動維護、沒有明確擁有者，並累積安全漏洞與相容性問題。徵兆：

- 6 個月以上無 commit，但仍有 active consumer
- 沒有指派的維護者或團隊
- 測試失敗、沒人修
- 相依套件有已知漏洞、沒人更新
- 文件引用已不存在的系統

**回應：** 要嘛指派擁有者並好好維護，要嘛用具體遷移計畫淘汰它。殭屍程式碼不能卡在中間——要嘛獲得投資，要嘛被移除。

## 常見的合理化

| 合理化 | 真相 |
|---|---|
| 「它還能用，幹嘛移除？」 | 沒人維護的程式碼會默默累積安全債與複雜度。維護成本是隱性的。 |
| 「以後可能會需要」 | 如果以後需要，可以重建。為了「以防萬一」留著比重建還貴。 |
| 「遷移太貴」 | 把遷移成本和未來 2–3 年的維護成本比一比。長期來看遷移通常更便宜。 |
| 「等新系統完成後再淘汰舊的」 | Deprecation 規劃從設計時就開始。新系統做完時你會有新的優先項。現在就規劃。 |
| 「使用者會自己遷移」 | 他們不會。提供工具、文件、誘因——或自己做遷移（Churn Rule）。 |
| 「兩個系統可以無限期維護」 | 兩個做同樣事的系統是雙倍的維護、測試、文件、上手成本。 |

## 危險訊號

- Deprecated 系統沒有可用替代品
- Deprecation 宣告沒有遷移工具或文件
- 已建議淘汰多年但毫無進展的「soft」deprecation
- 沒擁有者卻有 active consumer 的殭屍程式碼
- 為 deprecated 系統加新功能（應投資替代品）
- 沒測量目前用量就 deprecate
- 沒驗證零 active consumer 就移除程式碼

## 驗證

完成一次 deprecation 後：

- [ ] 替代品已 production 驗證並涵蓋所有關鍵 use case
- [ ] 遷移指南存在，含具體步驟與範例
- [ ] 所有 active consumer 已遷移（透過 metrics/logs 驗證）
- [ ] 舊程式碼、測試、文件、設定已完全移除
- [ ] Codebase 中不再有對 deprecated 系統的引用
- [ ] Deprecation 通知已移除（已完成任務）
