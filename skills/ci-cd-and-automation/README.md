> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# CI/CD and Automation（CI/CD 與自動化）

## 概述

把品質關卡自動化，讓任何變更都必須通過 test、lint、type check、build 才能進到 production。CI/CD 是所有其他 skill 的執行機制——它能抓到人類與 agent 遺漏的東西，並且對每一次變更都一視同仁。

**Shift Left（左移）：** 在 pipeline 越早抓到問題越好。linting 階段抓到的 bug 成本是分鐘級；同一個 bug 漏到 production 才抓，是小時級。把檢查往上游移——靜態分析在測試之前、測試在 staging 之前、staging 在 production 之前。

**Faster is Safer（更快即更安全）：** 更小批次、更頻繁的發布降低風險，不是提升風險。一次 deploy 3 個變更比一次 deploy 30 個好除錯。頻繁發布也會讓你對發布流程本身建立信心。

## 何時使用

- 為新專案設置 CI pipeline
- 新增或修改自動檢查
- 設置 deployment pipeline
- 當一個變更應觸發自動驗證時
- 除錯 CI 失敗

## 品質關卡 Pipeline

每個變更在 merge 前都要過這些關：

```
PR 被開啟
    │
    ▼
┌─────────────────┐
│   LINT CHECK     │  eslint、prettier
│   ↓ pass         │
│   TYPE CHECK     │  tsc --noEmit
│   ↓ pass         │
│   UNIT TESTS     │  jest/vitest
│   ↓ pass         │
│   BUILD          │  npm run build
│   ↓ pass         │
│   INTEGRATION    │  API/DB tests
│   ↓ pass         │
│   E2E (optional) │  Playwright/Cypress
│   ↓ pass         │
│   SECURITY AUDIT │  npm audit
│   ↓ pass         │
│   BUNDLE SIZE    │  bundlesize check
└─────────────────┘
    │
    ▼
  可進 review
```

**任何關卡都不能跳。** Lint 過不了就修 lint——不要 disable rule。測試 fail 就修程式碼——不要 skip test。

## GitHub Actions 設定

### 基本 CI Pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npx tsc --noEmit

      - name: Test
        run: npm test -- --coverage

      - name: Build
        run: npm run build

      - name: Security audit
        run: npm audit --audit-level=high
```

### 含資料庫的 Integration Test

```yaml
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: ci_user
          POSTGRES_PASSWORD: ${{ secrets.CI_DB_PASSWORD }}
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Run migrations
        run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
      - name: Integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
```

> **注意：** 即使是 CI 專用的測試資料庫，也用 GitHub Secrets 存放憑證，不要把值寫死在 yaml。這能養成好習慣，並避免測試憑證被不小心用到其他環境。

### E2E Test

```yaml
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Install Playwright
        run: npx playwright install --with-deps chromium
      - name: Build
        run: npm run build
      - name: Run E2E tests
        run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

## 把 CI 失敗回饋給 Agent

AI agent + CI 的威力在於 feedback loop。當 CI fail：

```
CI fail
    │
    ▼
複製失敗輸出
    │
    ▼
餵給 agent：
「CI pipeline 出現這個錯誤：
[貼上具體錯誤]
修好問題並在本地驗證後再 push。」
    │
    ▼
Agent 修 → push → CI 再跑
```

**關鍵模式：**

```
Lint 失敗 → Agent 跑 `npm run lint --fix` 並 commit
Type error  → Agent 讀錯誤位置並修型別
Test 失敗 → Agent 走 debugging-and-error-recovery skill
Build 錯誤 → Agent 檢查設定與依賴
```

## 部署策略

### Preview Deployment

每個 PR 都拿到一個 preview deployment 供手動測試：

```yaml
# 在 PR 上部署 preview（Vercel/Netlify 等）
deploy-preview:
  runs-on: ubuntu-latest
  if: github.event_name == 'pull_request'
  steps:
    - uses: actions/checkout@v4
    - name: Deploy preview
      run: npx vercel --token=${{ secrets.VERCEL_TOKEN }}
```

### Feature Flag

Feature flag 把「deploy」與「release」解耦。把未完成或有風險的功能放在 flag 後面，就能：

- **出貨但不啟用。** 早早 merge 到 main，準備好再開。
- **不需要 redeploy 就能 rollback。** 關掉 flag，而不是回退程式碼。
- **新功能金絲雀。** 先開給 1% 使用者、再 10%、再 100%。
- **跑 A/B test。** 比較開與不開的行為。

```typescript
// 簡單的 feature flag 模式
if (featureFlags.isEnabled('new-checkout-flow', { userId })) {
  return renderNewCheckout();
}
return renderLegacyCheckout();
```

**Flag 生命週期：** 建立 → 開給測試 → 金絲雀 → 全量 → 移除 flag 與死碼。永遠不死的 flag 會變成技術債——建立時就要設清理日期。

### 分階段 Rollout

```
PR merge 進 main
    │
    ▼
  Staging 部署（自動）
    │ 手動驗證
    ▼
  Production 部署（手動觸發，或 staging 後自動）
    │
    ▼
  監控錯誤（15 分鐘窗口）
    │
    ├── 偵測到錯誤 → 回滾
    └── 乾淨 → 完成
```

### Rollback 計畫

每個 deployment 都要能反向：

```yaml
# 手動 rollback workflow
name: Rollback
on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to rollback to'
        required: true

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      - name: Rollback deployment
        run: |
          # 部署指定的前一個版本
          npx vercel rollback ${{ inputs.version }}
```

## 環境管理

```
.env.example       → commit 進去（給開發者用的範本）
.env                → 不 commit（本地開發）
.env.test           → commit 進去（測試環境，不放真實 secret）
CI secret           → 放 GitHub Secrets / vault
Production secret   → 放部署平台 / vault
```

CI 永遠不該有 production secret。CI 測試用獨立的 secret。

## CI 以外的自動化

### Dependabot / Renovate

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 5
```

### Build Cop 角色

指派一個人負責讓 CI 維持綠燈。Build 壞了，Build Cop 的工作是去修或 revert——而不是讓「弄壞的人」自己修。這能避免大家都假設「應該有別人會去修」而讓壞掉的 build 累積。

### PR 檢查

- **必須 review：** 至少 1 個 approval 才能 merge
- **必須 status check：** CI 過了才能 merge
- **branch protection：** 禁止 force-push 到 main
- **auto-merge：** 所有 check 過了且 approved，就自動 merge

## CI 優化

當 pipeline 超過 10 分鐘，按影響力排序套用：

```
CI Pipeline 太慢？
├── 快取依賴
│   └── 用 actions/cache 或 setup-node 的 cache option 快取 node_modules
├── job 平行跑
│   └── lint、typecheck、test、build 拆成各自獨立的平行 job
├── 只跑變更影響的
│   └── 用 path filter 跳過無關的 job（例如純文件 PR 跳過 e2e）
├── 矩陣 build
│   └── 把 test suite shard 到多個 runner
├── 優化 test suite
│   └── 把慢測試移出關鍵路徑，改用排程跑
└── 用更大的 runner
    └── GitHub-hosted 大 runner 或 self-hosted 應付 CPU-heavy build
```

**範例：快取與平行**
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npx tsc --noEmit

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm test -- --coverage
```

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「CI 太慢」 | 優化 pipeline（見上面的 CI 優化），不要跳過。5 分鐘的 pipeline 能省下好幾小時除錯。 |
| 「這變更很小，跳過 CI 吧」 | 小變更也會弄壞 build。小變更本來 CI 就跑很快。 |
| 「Test 很 flaky，重跑就好」 | flaky test 會掩蓋真實 bug 並浪費大家時間。修 flakiness。 |
| 「CI 之後再加」 | 沒 CI 的專案會累積壞掉的狀態。第一天就建好。 |
| 「手動測試就夠了」 | 手動測試不 scale、不可重現。能自動化的盡量自動化。 |

## 危險訊號

- 專案沒有 CI pipeline
- CI 失敗被忽略或靜音
- 為了讓 pipeline 過，把測試 disable 掉
- 不經 staging 驗證就直接 deploy production
- 沒有 rollback 機制
- Secret 寫死在 code 或 CI 設定檔（不在 secret manager 內）
- CI 時間長、卻沒做優化

## 驗證

設定或修改 CI 後：

- [ ] 所有品質關卡都到位（lint、type、test、build、audit）
- [ ] Pipeline 在每個 PR 與 push 到 main 時都會跑
- [ ] 失敗會擋 merge（已設 branch protection）
- [ ] CI 結果會回饋進開發循環
- [ ] Secret 在 secret manager，不在 code
- [ ] 部署有 rollback 機制
- [ ] Pipeline 的測試套件能在 10 分鐘內跑完
