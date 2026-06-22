> 此為 [SKILL.md](SKILL.md) 的繁體中文翻譯，僅供閱讀理解。實際執行以英文版 `SKILL.md` 為準（skill 載入器只讀取 `SKILL.md`）。

# Observability and Instrumentation（可觀測性與儀器化）

## 概述

無法觀測的程式碼，就是無法營運的程式碼。Observability 是「從外部，透過程式碼發出的 telemetry，回答系統正在做什麼以及為什麼」的能力。Instrumentation 不是上線後再補的東西——它和功能一起寫，就像測試一樣。如果功能上線時沒有 telemetry，第一個使用者回報的 bug 就會變成考古，而不是一次查詢。

## 何時使用

- 打造任何將在 production 運行的功能
- 新增 service、endpoint、背景 job 或外部整合
- 一次 production 事件診斷太久（「我們看不出發生了什麼」）
- 建立或審查 alerting 規則
- Review 一個加入 I/O、retry、queue 或跨服務呼叫的 PR

**不適用：**
- 正在發生中的故障診斷——用 `debugging-and-error-recovery` skill（Observability 是讓下次能更快的東西）
- 已測得的效能緩慢進行 profile 與優化——用 `performance-optimization` skill
- 上線當天監控清單與 rollback trigger——見 `shipping-and-launch` skill；本 skill 涵蓋餵給它們的儀器化

## 流程

### 1. 在 instrument 之前先定義「正常」是什麼

沒有問題的 telemetry 只是雜訊。加入任何儀器化之前，先寫下 2–4 個 on-call 工程師會對這個功能問的問題：

```
FEATURE: checkout payment retry
QUESTIONS ON-CALL WILL ASK:
1. 多少比例的付款第一次就成功 vs retry 後才成功？
2. 當付款永久失敗時，原因是什麼？（provider 錯誤？逾時？驗證？）
3. 支付服務商是否比平常慢？
→ 下面每個訊號都必須能幫忙回答其中一個。
```

如果你說不出問題，你還沒準備好 instrument——你會 log 一堆東西卻什麼也學不到。

### 2. 為每個問題選對訊號

| 訊號 | 回答什麼 | 成本特性 | 範例 |
|---|---|---|---|
| **Structured log** | 「這個特定 case 發生了什麼？」 | 每事件計費；隨流量成長 | `payment_failed` 帶 provider error code |
| **Metric** | 「整體上多頻繁／多快？」 | 每個 series 固定；查詢便宜 | provider call 的 p99 latency |
| **Trace** | 「跨服務時間花在哪？」 | 每請求計費；通常 sample | 一次慢的 checkout，分到每一段 |

口訣：metrics 告訴你**有東西**不對，trace 告訴你**在哪裡**，log 告訴你**為什麼**。

### 3. Structured Logging（結構化日誌）

Log 事件，不是散文。每行 log 是一個 JSON 物件，帶穩定的事件名和機器可讀欄位：

```typescript
// BAD：字串內插——不可查詢、不一致
logger.info(`Payment ${id} failed for user ${userId} after ${n} retries`);

// GOOD：穩定事件名 + 結構化欄位
logger.warn({
  event: 'payment_failed',
  paymentId: id,
  provider: 'stripe',
  errorCode: err.code,
  attempt: n,
}, 'payment failed');
```

**Log levels——一致地使用：**

| Level | 意義 | On-call 動作 |
|---|---|---|
| `error` | 不變式被破壞；可能需有人處理 | 調查 |
| `warn` | 降級但已處理（retry 成功、走 fallback） | 觀察趨勢 |
| `info` | 重要業務事件（下單、job 完成） | 無 |
| `debug` | 診斷細節 | 在 production 預設關閉 |

**Correlation ID 是強制的。** 在系統邊界生成（或接受）一個 request ID，附加到每一行 log、每個 span、每次對外呼叫。沒有它，你無法從交錯的 log 重建單一請求：

```typescript
// Express：每請求一個 child logger，ID 往下游傳遞
app.use((req, res, next) => {
  req.id = req.headers['x-request-id'] ?? crypto.randomUUID();
  req.log = logger.child({ requestId: req.id });
  res.setHeader('x-request-id', req.id);
  next();
});
```

**永遠不要 log secret、token、密碼或完整 PII。** 這是 `security-and-hardening` skill 的硬性規則——telemetry pipeline 是典型的資料外洩路徑。用 allowlist 列欄位；不要 log 整個 request body。

### 4. Metrics（指標）

對於 request-driven service，對每個 endpoint 和每個外部依賴都 instrument **RED**：**R**ate（每秒請求數）、**E**rrors（失敗率）、**D**uration（延遲 histogram，不是平均）。對資源（queue、pool、host）使用 **USE**：**U**tilization、**S**aturation、**E**rrors。

跟 tracing 一樣，vendor-neutral 路徑是 OpenTelemetry metrics API（與步驟 5 同 SDK 和 context）。下例使用 Prometheus 的 `prom-client`——這是一種常見後端選擇，不是唯一；RED/USE 與 cardinality 規則兩種都相同。

```typescript
import { Histogram } from 'prom-client';

const httpDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status_class'],  // '2xx'，不是 '200'
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});
```

**Cardinality 是失敗模式。** 每個獨特的 label 組合都是一個獨立的 time series。Label 必須來自小且固定的集合（route template、status class、provider 名）。永遠不要用 user ID、原始 URL、error 訊息、或其他無界值當 label——那些屬於 log 和 trace。

```
OK 當 label：    route="/api/tasks/:id"   status_class="5xx"   provider="stripe"
絕不當 label：   user_id、email、request_id、完整 URL、error 訊息文字
```

絕不追蹤平均值，永遠追蹤 percentile：平均值會藏起 1% 過得很慘的使用者。用 histogram 並讀 p50/p95/p99。

### 5. Distributed Tracing（分散式追蹤）

使用 OpenTelemetry——它是 vendor-neutral 標準，auto-instrumentation 幾乎零程式碼涵蓋 HTTP、gRPC 和常見 DB client：

```typescript
// tracing.ts — 必須在任何其他東西之前 import
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

const sdk = new NodeSDK({
  serviceName: 'checkout-service',
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

只在有意義的內部工作單位（如 `applyDiscounts`、`chargeProvider`）加手動 span，並附上 on-call 會用來 filter 的屬性。在每個 async 邊界——HTTP header、queue message metadata——傳遞 context，否則 trace 會在斷點處中斷。預設用低比率 head-based sample；如果你的後端支援 tail sampling，把 error 100% 保留。

### 6. Alerting（告警）

對**使用者感受到的症狀**告警，不是對**原因**告警：

```
SYMPTOM（值得叫人）：               CAUSE（dashboard，不是叫人）：
error rate > 1% 持續 5 分鐘         CPU 達 85%
p99 latency > 2s                    一個 pod 重啟
queue age > 10 分鐘                 disk 達 70%
```

基於原因的告警在沒事時亂響，又會錯過你沒預料的失敗。基於症狀的告警會在使用者實際受傷時準確響起，不管原因是什麼。

每個你建立的告警的規則：

1. **必須可行動。** 如果回應是「忽略它，會自癒」，刪掉這個告警。
2. **要連到一份 runbook**——哪怕只有三行：意義、第一個要跑的 query、升級路徑。
3. **要有依 SLO 或歷史資料訂出的閾值與持續時間**，不要用猜的。
4. 只用兩種嚴重度：**page**（使用者面向，現在就處理）和 **ticket**（降級，本週處理）。第三級會變成雜訊，訓練人忽略所有東西。

### 7. 驗證 telemetry 本身

儀器化是程式碼，可能寫錯。在收工前，觸發那些路徑並看實際輸出：

- 在 staging 強迫一個錯誤 → 用 `requestId` 在 log 找到它，確認欄位是結構化的（不是 `[object Object]`）
- 送測試流量 → 確認 metric series 出現，且 label 與數值合理
- 在 tracing UI 跨服務追一個請求 → 沒有斷掉的 span
- 把每個新告警觸發一次（暫時調低閾值）→ 確認它到了正確 channel，runbook 連結可用

## 常見的合理化（與真相）

| 合理化 | 真相 |
|---|---|
| 「等它能動再加 log」 | 「之後」會變成「第一次事件之後」，那是發現自己看不見的最貴時機。建構時就 instrument。 |
| 「Log 越多 = observability 越好」 | 沒結構的雜訊讓事件處理變慢，不是變快。三個可查詢的事件勝過三百行散文。 |
| 「現在 console.log 就好」 | 沒結構的輸出無法 filter、correlate 或告警。結構化 logger 一次只多花五分鐘。 |
| 「壞了再看 dashboard」 | 沒定義問題就建的 dashboard 會給你看到一切，除了答案。從 on-call 問題開始。 |
| 「重要的都先 alert，之後再調」 | 吵的 pager 訓練人忽略它。調整永遠不會發生；錯過的真正告警會。 |
| 「User ID 當 metric label 比較好 debug」 | 它也會讓你的 metrics 後端倒下。高 cardinality 查詢屬於 log 和 trace。 |
| 「只有兩個服務不需要 tracing」 | 兩個服務就已經有跨服務延遲問題，log 答不出來。Auto-instrumentation 讓成本微不足道。 |

## 危險訊號

- 一個 PR 加入 retry、queue 或外部呼叫，卻沒新增任何 telemetry
- Log 是用字串內插組出來，而非結構化欄位
- 沒有 correlation/request ID——每行 log 都是孤兒
- Metric 以 user ID、原始 URL、error 訊息文字當 label（cardinality 炸彈）
- 延遲只追蹤平均，沒有 percentile
- 每天都響卻每天都被 ack、沒人處理的告警
- 對 cause（CPU、memory）發 page 給人，使用者面向的 error rate 卻沒監控
- Log 中出現 secret、token 或完整 request body
- 「在我機器上可以」是 production 功能健康的唯一證據

## 驗證

對一個功能 instrument 後確認：

- [ ] 這個功能的 on-call 問題已寫下，每個訊號對應到其中之一
- [ ] 所有 log 輸出都是結構化（JSON），有穩定事件名，每行帶 correlation ID
- [ ] 任何 log 中都沒有 secret、token 或未遮蔽的 PII（抽查實際輸出）
- [ ] 每個新 endpoint 與每個外部依賴都有 RED metric，label 集合有界
- [ ] 延遲是 histogram；p95/p99 可查
- [ ] 單一請求可在 tracing UI 端到端追蹤，無斷裂 span
- [ ] 每個新告警是症狀型、附 runbook 連結、且測試觸發過一次
- [ ] 在 staging 製造的失敗，純靠 telemetry 就能定位，不必讀 source

需要一眼看完的版本，包含上線前的儀器化關卡，請見 `references/observability-checklist.md`。
