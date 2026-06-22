> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Shipping and Launch（發佈與上線）

## 概述

有把握地出貨。目標不只是部署——而是「安全地部署、監控就位、rollback 計畫待命、且對什麼叫成功有清楚理解」。每一次發佈都應是可回復、可觀測、可增量的。

## 何時使用

- 第一次把功能部署到生產
- 對使用者發佈一項重大變更
- 遷移資料或基礎設施
- 開啟 beta 或 early access 計畫
- 任何帶風險的部署（其實全部都帶）

## 上線前 Checklist

### Code Quality（程式品質）

- [ ] 全部測試通過（unit、integration、e2e）
- [ ] Build 成功且無 warning
- [ ] Lint 與型別檢查通過
- [ ] Code 已被 review 並核准
- [ ] 沒有應在發佈前解決的 TODO 註解
- [ ] 生產程式碼中沒有 `console.log` 除錯語句
- [ ] 錯誤處理涵蓋預期的失敗情況

### Security（安全）

- [ ] 程式碼或版本控管中沒有 secret
- [ ] `npm audit` 沒有 critical 或 high 漏洞
- [ ] 所有面向使用者的 endpoint 都有輸入驗證
- [ ] 已就位的認證與授權檢查
- [ ] 已設定安全 header（CSP、HSTS 等）
- [ ] 認證 endpoint 有 rate limiting
- [ ] CORS 設成特定 origin（不是 wildcard）

### Performance（效能）

- [ ] Core Web Vitals 在「Good」門檻內
- [ ] 關鍵路徑沒有 N+1 query
- [ ] 圖片已優化（壓縮、responsive 尺寸、lazy loading）
- [ ] Bundle size 在預算內
- [ ] 資料庫 query 有適當的 index
- [ ] 對靜態資源與重複 query 已設定 caching

### Accessibility（無障礙）

- [ ] 所有互動元素都能用鍵盤操作
- [ ] 螢幕閱讀器可傳達頁面內容與結構
- [ ] 色彩對比符合 WCAG 2.1 AA（文字 4.5:1）
- [ ] Modal 與動態內容的 focus 管理正確
- [ ] 錯誤訊息具描述性，且與表單欄位關聯
- [ ] axe-core 或 Lighthouse 上沒有 accessibility warning

### Infrastructure（基礎設施）

- [ ] 生產環境變數已設定
- [ ] 資料庫 migration 已套用（或備妥可套用）
- [ ] DNS 與 SSL 已設定
- [ ] 靜態資源 CDN 已設定
- [ ] Logging 與錯誤回報已設定
- [ ] Health check endpoint 存在且有回應

### Documentation（文件）

- [ ] README 已更新任何新的安裝需求
- [ ] API 文件為最新
- [ ] 已為架構決策寫 ADR
- [ ] Changelog 已更新
- [ ] 面向使用者的文件已更新（如適用）

## Feature Flag 策略

用 feature flag 出貨，把部署與發佈解耦：

```typescript
// Feature flag 檢查
const flags = await getFeatureFlags(userId);

if (flags.taskSharing) {
  // 新功能：task sharing
  return <TaskSharingPanel task={task} />;
}

// 預設：既有行為
return null;
```

**Feature flag 生命週期：**

```
1. DEPLOY with flag OFF     → 程式碼在生產但未啟用
2. ENABLE for team/beta     → 在生產環境做內部測試
3. GRADUAL ROLLOUT          → 5% → 25% → 50% → 100% 使用者
4. MONITOR at each stage    → 觀察錯誤率、效能、使用者回饋
5. CLEAN UP                 → 全量上線後移除 flag 與舊路徑
```

**規則：**
- 每個 feature flag 都有 owner 與到期日
- 全量上線後 2 週內清掉 flag
- 不要巢狀 feature flag（會造成指數級組合）
- CI 中要測 flag 的兩種狀態（on 與 off）

## 分階段 Rollout

### Rollout 順序

```
1. DEPLOY 到 staging
   └── Staging 環境跑完整測試
   └── 對關鍵流程做人工 smoke test

2. DEPLOY 到 production（feature flag OFF）
   └── 確認部署成功（health check）
   └── 檢查錯誤監控（沒新錯誤）

3. ENABLE for team（內部使用者 flag ON）
   └── 團隊在生產使用該功能
   └── 24 小時觀察窗

4. CANARY rollout（5% 使用者 flag ON）
   └── 觀察錯誤率、延遲、使用者行為
   └── 比較指標：canary vs 基準
   └── 24–48 小時觀察窗
   └── 全部門檻通過才前進（見下表）

5. GRADUAL 增加（25% -> 50% -> 100%）
   └── 每一步都同樣監控
   └── 任何時候都能 rollback 到上一個比例

6. FULL rollout（全部使用者 flag ON）
   └── 監控一週
   └── 清掉 feature flag
```

### Rollout 決策門檻

用這些門檻決定每階段要前進、按住、還是回退：

| 指標 | Advance（綠燈） | Hold and investigate（黃燈） | Roll back（紅燈） |
|--------|-----------------|-------------------------------|-----------------|
| 錯誤率 | 與基準差 10% 內 | 高於基準 10–100% | 超過基準 2 倍 |
| P95 latency | 與基準差 20% 內 | 高於基準 20–50% | 高於基準 50% 以上 |
| Client JS errors | 沒有新錯誤類型 | 新錯誤影響 <0.1% session | 新錯誤影響 >0.1% session |
| 商業指標 | 持平或正向 | 下滑 <5%（可能是噪音） | 下滑 >5% |

### 何時 Rollback

立刻 rollback 如果：
- 錯誤率超過基準 2 倍
- P95 latency 增加超過 50%
- 使用者回報問題大量上升
- 偵測到資料完整性問題
- 發現安全漏洞

## 監控與可觀測性

### 要監控什麼

```
Application metrics:
├── 錯誤率（總體與分 endpoint）
├── 回應時間（p50、p95、p99）
├── 請求量
├── 活躍使用者
└── 關鍵商業指標（conversion、engagement）

Infrastructure metrics:
├── CPU 與記憶體使用率
├── DB connection pool 使用
├── 磁碟空間
├── 網路延遲
└── Queue 深度（如適用）

Client metrics:
├── Core Web Vitals (LCP, INP, CLS)
├── JavaScript 錯誤
├── 從 client 視角的 API 錯誤率
└── 頁面載入時間
```

### 錯誤回報

```typescript
// 設定帶回報的 error boundary
class ErrorBoundary extends React.Component {
  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // 回報到錯誤追蹤服務
    reportError(error, {
      componentStack: info.componentStack,
      userId: getCurrentUser()?.id,
      page: window.location.pathname,
    });
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback onRetry={() => this.setState({ hasError: false })} />;
    }
    return this.props.children;
  }
}

// Server 端錯誤回報
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  reportError(err, {
    method: req.method,
    url: req.url,
    userId: req.user?.id,
  });

  // 不暴露內部給使用者
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' },
  });
});
```

### 發佈後驗證

發佈後第一個小時內：

```
1. 確認 health endpoint 回 200
2. 看錯誤監控 dashboard（沒新錯誤類型）
3. 看延遲 dashboard（沒 regression）
4. 手動測一次關鍵使用者流程
5. 確認日誌有在流動且可讀
6. 確認 rollback 機制可用（可能的話做一次 dry run）
```

## Rollback 策略

每次部署都要有 rollback 計畫，事先就要準備好：

```markdown
## Rollback Plan for [Feature/Release]

### 觸發條件
- 錯誤率 > 基準 2 倍
- P95 latency > [X]ms
- 使用者回報 [特定問題]

### Rollback 步驟
1. 關掉 feature flag（如適用）
   或
1. 部署前一版：`git revert <commit> && git push`
2. 驗證 rollback：health check、錯誤監控
3. 溝通：通知團隊已 rollback

### 資料庫考量
- Migration [X] 可回退：`npx prisma migrate rollback`
- 新功能寫入的資料：[保留 / 清除]

### Rollback 時間
- Feature flag：< 1 分鐘
- 重部署前一版：< 5 分鐘
- 資料庫回退：< 15 分鐘
```
## 參見

- 上線前安全檢查請見 `references/security-checklist.md`
- 上線前效能檢查請見 `references/performance-checklist.md`
- 上線前無障礙驗證請見 `references/accessibility-checklist.md`

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「在 staging 可以，正式也可以」 | 生產的資料、流量模式、edge case 都不同。部署後一定要監控。 |
| 「這個不需要 feature flag」 | 每個功能都受益於 kill switch。連「簡單」變更都會搞壞東西。 |
| 「監控是 overhead」 | 沒監控就只能從使用者抱怨發現問題，而不是從 dashboard。 |
| 「監控之後再加」 | 上線前就加。看不見的東西沒辦法 debug。 |
| 「Rollback 等於承認失敗」 | Rollback 是負責任的工程。出貨壞掉的功能才是失敗。 |

## 危險訊號

- 沒有 rollback 計畫就部署
- 生產沒監控或錯誤回報
- 一次到底的大爆炸式 release（沒 staging）
- Feature flag 沒到期日或 owner
- 部署後第一個小時沒人盯
- 用記憶設定生產環境，沒寫成程式碼
- 「週五下午來出貨吧」

## 驗證

部署前：

- [ ] 上線前 checklist 完成（所有區段都綠）
- [ ] Feature flag 設定好（如適用）
- [ ] Rollback 計畫已文件化
- [ ] 監控 dashboard 設定好
- [ ] 團隊已被告知部署

部署後：

- [ ] Health check 回 200
- [ ] 錯誤率正常
- [ ] 延遲正常
- [ ] 關鍵使用者流程可用
- [ ] 日誌有在流動
- [ ] Rollback 已測試或已驗證可用
