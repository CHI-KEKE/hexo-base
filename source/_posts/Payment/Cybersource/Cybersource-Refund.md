---
title: Cybersource 退款流程從 NMQ 派單到 ERP 結案
date: 2026-07-06 17:51:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Query/landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Query/landing.png
tags:
    - Payment
    - Cybersource
    - Refund
toc: true
toc_number: true
comments : true
---

{% tabs Cybersource-Refund %}

<!-- tab 整體流程 -->

<style>
#article-container .cyb-refund-graph {
  margin: 0 0 1.2rem;
  border: 1px solid #c6d2e0;
  border-radius: 10px;
  background: #f7faff;
  color: #17324f;
  padding: .7rem;
  overflow-x: auto;
}
#article-container .cyb-refund-graph pre.mermaid { display: none !important; }
#article-container .cyb-refund-graph > svg { display: block; margin-inline: auto; height: auto; }
#article-container .cyb-refund-graph svg .node :is(rect, polygon, path.label-container),
#article-container .cyb-refund-graph svg .actor {
  fill: #e7f0fc !important;
  stroke: #4c698b !important;
}
#article-container .cyb-refund-graph svg :is(.nodeLabel, .edgeLabel) { color: #17324f !important; }
#article-container .cyb-refund-graph svg :is(.edgeLabel, .edgeLabel p, .labelBkg) { background-color: #f7faff !important; }
#article-container .cyb-refund-graph svg :is(.flowchart-link, .transition, .messageLine0, .messageLine1, .actor-line) { stroke: #3f5a76 !important; }
#article-container .cyb-refund-graph svg marker path { fill: #3f5a76 !important; stroke: #3f5a76 !important; }
#article-container .cyb-refund-graph svg :is(.nodeLabel, .edgeLabel) p { margin: 0 !important; }
#article-container .cyb-refund-graph svg :is(text, text > tspan) {
  fill: #17324f !important;
}
#article-container .cyb-refund-graph svg :is(text.actor, text.actor > tspan, .noteText, .noteText > tspan) {
  fill: #17324f !important;
  color: #17324f !important;
}
#article-container .cyb-refund-graph svg rect.note {
  fill: #fff2ba !important;
  stroke: #896b21 !important;
}
#article-container .cyb-refund-graph svg .actor-line {
  stroke: #597393 !important;
  stroke-dasharray: 4 3;
}
#article-container .cyb-refund-graph svg :is(.state-start, .state-end) {
  fill: #3f5a76 !important;
  stroke: #3f5a76 !important;
}
#article-container .cyb-refund-section :is(code, th, td) { overflow-wrap: anywhere; }
@media (max-width: 600px) {
  #article-container .cyb-refund-sequence > svg { min-width: 540px; }
}
</style>

<section class="cyb-refund-section">

## 架構總覽

<div class="cyb-refund-graph" role="img" aria-label="SQL Server Agent 建立分群 Task，NMQ 讀取 ERPDB 退款單並建 Finish Task，再依 Cybersource 的回應更新退款單。">

```mermaid
flowchart TD
    A["SQL Server Agent"] -->|"建立分群 Task"| B["NMQ 退款分群 Job"]
    C["ERPDB RefundRequest"] -->|"待處理退款單"| B
    B -->|"退款單 ID 清單"| D["Cybersource Finish Job"]
    D -->|"建立或查詢退款"| E["PaymentMiddleware"]
    E -->|"退款或交易明細 API"| F["Cybersource"]
    F -.->|"退款 ID 與狀態"| E
    E -.->|"ReturnCode"| D
    D -->|"回寫退款 ID 與狀態"| C
```

</div>

| 系統、Job 或資料表 | 在退款流程中的工作 |
| --- | --- |
| SQL Server Agent `NMQV2_GeneratePaymentMiddleWareRefundRequestGrouping` | 每小時把一筆分群 Task 放進 `NMQV2DB.dbo.Task`。「NMQ Worker，換你了。」 |
| NMQ `PaymentMiddleWareRefundRequestGrouping` | 「單呢？」ERP 的 `PaymentMiddleWareRefundRequestService.CreateRefundRequestFinish` 翻出待處理的退款單，按購物車訂單群組分好，再把名單交給各自的 Finish Task。 |
| NMQ `CreditCardOnceCybersourceRefundRequestFinish` | 「一疊都給我？」`ThirdPartyPaymentRequestFinishProcess` 叫來 `DoRefundRequestFinish`。同一個 Task 可以夾好幾筆退款單 ID，Cybersource 到了這一關得一筆一筆辦。 |
| PaymentMiddleware（PMW）`CybersourcePlugin` | 拿著付款 ID 去建退款，拿著退款 ID 去查進度。Cybersource 回什麼，PMW 都得先譯成 ERP 看得懂的 `ReturnCode`。 |
| `ERPDB.dbo.RefundRequest`、`ERPDB.dbo.OrderSlaveFlow` | 退款結果先回 `RefundRequest`，退款 ID、狀態和結案時間都記在這張單。商品退款符合條件時，ERP 才接著更新 `OrderSlaveFlow`。 |

### Cybersource 先交出退款 ID，Finish Job 下一輪再問結果

「這筆 HKD 300 退了嗎？」我問。

「付款的號碼呢？」Finish Job 翻出透過 Cybersource 刷卡的原付款 `P-01`，拿著這個號碼請 PMW 送退款。PMW 把 HKD 300 的退款請求送了出去，我跟著等 Cybersource 回話。

「到了。」Cybersource 把 `R-01` 往前一推。

「錢到了？」

「號碼到了。進度是 `PENDING`。」Cybersource 把兩個欄位一併回給 PMW。PMW 拿回去交差，Finish Job 一把接過 `R-01`，把它抄進 `ERPDB.dbo.RefundRequest`。

「蛤？我只想問退了沒，怎麼又多一個號碼？」現主時，`P-01` 還掛在原付款上，`R-01` 已經收進退款單。等 NMQ 再派單，Finish Job 就能拿這個新號碼去問「這筆退到哪了？」

</section>

<!-- endtab -->

<!-- tab SQL 排程與分群 Job -->

<section class="cyb-refund-section">

## SQL Server Agent 建立分群 Task，NMQ 再派出 Finish Task

<div class="cyb-refund-graph" role="img" aria-label="SQL Server Agent 先新增分群 Task，NMQ Worker 執行分群 Job，再依訂單群組建立 Cybersource Finish Task。">

```mermaid
flowchart TD
    A["SQL Server Agent"] -->|"查分群 Job 定義"| B["NMQV2DB Job"]
    B -->|"新增 Ready Task"| C["NMQV2DB Task"]
    C -->|"Worker 執行"| D["退款分群 Job"]
    E["ERPDB 待處理退款單"] --> D
    D -->|"按 TG ID 派單"| F["Cybersource Finish Task"]
```

</div>

### SQL Server Agent 每小時建立 PaymentMiddleWareRefundRequestGrouping Task

每小時第 02 分鐘，SQL Server Agent 都要先看讀寫 Job 放行了沒。一確認可以開工，它便到 `NMQV2DB.dbo.Job` 抽出 `PaymentMiddleWareRefundRequestGrouping` 的 Job ID。NMQ Worker 見狀，伸手就要接。

「那我就不客氣了。要退哪幾筆，你都整理好了吧？」NMQ Worker 問。

「什麼都!? 我只找了分群 Job 的編號。」SQL Server Agent 把 `Ready` 的分群 Task 寫進 `NMQV2DB.dbo.Task`，才轉頭對 Worker 說：「退款單在 ERPDB，你得叫分群 Job 自己去翻。」

NMQ Worker 從 `NMQV2DB.dbo.Task` 撈到這筆 `PaymentMiddleWareRefundRequestGrouping` 的分群 Task。手伸了半天，拿到的是一件待辦。它轉身就去叫分群 Job。

### ERP 依 TradesOrderGroupId 整批派單，Cybersource Finish Job 逐筆處理

1. 分群 Job 攤開名單。「我先找還開著的單。」它執行 `CreateRefundRequestFinish`，透過 `csp_GetThirdPartyPaymentRefundData` 翻 `ERPDB.dbo.RefundRequest`。有效、未結案、狀態是 `RefundRequestProcessing`，還得關聯到有效的 `SalesOrderGroup`，這幾項都對得上才會抽出來。
2. 「同一個 TG 的先放一疊。」分群服務按購物車訂單群組的內部 ID `TradesOrderGroupId` 疊好，一疊一疊改成 `RefundRequestGrouping`。下輪再來拿待處理單，剛擱到旁邊的這幾疊就先留在原處。
3. 分群服務挾著 TG ID、`RefundRequestIds` 和付款方式，建立 `CreditCardOnceCybersourceRefundRequestFinish` Task。「下一筆還要隔多久？」Cybersource 通道的 `RefundTaskBookingTime` 回 `null`。分群服務一看，便沿用目前的 Task 時間。

「有舊單要重做嗎？」分群服務還得逐個問付款通道。問到 Cybersource，`GetRedoRefundRequestList` 回 `null`。這筆 HKD 300 照一般待處理條件選入。Finish Task 把 TG ID 和退款單 ID 帶走，原付款和退款金額留給 Finish Job 回 ERPDB 對。

</section>

<!-- endtab -->

<!-- tab Finish Job 逐筆退款 -->

<section class="cyb-refund-section">

## Cybersource Finish Job 用退款 ID 決定新退款或查詢

<div class="cyb-refund-graph" role="img" aria-label="Finish Job 逐筆看退款單的退款 ID，空白時送 Refund，有值時送 RefundQuery。">

```mermaid
flowchart TD
    A["Finish Job 逐筆讀 RefundRequest"] --> B{"退款單已有退款 ID？"}
    B -->|"空白"| C["送 Refund"]
    B -->|"有值"| D["送 RefundQuery"]
    C --> E["依 PMW 回應寫回 ERPDB"]
    D --> E
```

</div>

### DoRefundRequestFinish 先找原付款，再逐筆讀退款單

Finish Job 攤開清單，先拿 `TradesOrderGroupId` 到 `ERPDB.dbo.SalesOrderThirdPartyPayment` 找原付款，再拿 `RefundRequestIds` 到 `ERPDB.dbo.RefundRequest` 逐筆對單。

「原付款？」有。「退款單？」有。狀態 `RefundRequestProcessing`、`RefundRequestGrouping` 都能接著辦。要是找不到哪張單，或讀不出退款單狀態，Finish Job 就在那一步拋出例外。

「同一個 TG 都疊在一起了，你怎麼還一張一張拿？」我看 Finish Job 把整疊拿進來，又逐張攤開。Cybersource 通道的 `CanGroupingRefund` 是 `false`，`RefundByRequestId` 便照每張單自己的金額退。Razer 才另有合併金額的分支。這疊進了 Cybersource 的路，幾張就得辦幾次。

### CybersourcePayChannelService 看 RefundRequest_TransactionId 選操作

「原付款 `P-01` 有了。退款 ID 呢？」Finish Job 把退款單翻過來，`RefundRequest_TransactionId` 還在默默潛水，第一輪讀到的是空值。

「那我先去辦一張。」Finish Job 拿著 `P-01`，把 HKD 300 的 `Refund` 交給 PMW。等 ERPDB 上真的出現 `R-01`，同一張單再交到它手上，才輪到 `RefundQuery`。

| 退款 ID 欄位 | Finish Job 呼叫 | 用哪個號碼辦事 |
| --- | --- | --- |
| `RefundRequest_TransactionId` 空白 | 「那就先建一筆。」走 `Refund`，`IsRefund` 沿用預設 `true`。 | Finish Job 從 `SalesOrderThirdPartyPayment_TransactionId` 拿原付款 ID，請 PMW 對這筆付款建立退款。 |
| `RefundRequest_TransactionId` 有值 | 「這筆有號碼了，我查進度。」走 `RefundQuery`。 | Finish Job 把退款 ID 裝進 `ExtendInfo.RefundRequestTransactionId`，交給 PMW 查既有退款。 |

「辦完了沒？」我在旁邊問。Finish Job 伸著手等 PMW 的 `ReturnCode`，接到才用 `ChangeRefundRequestStatus` 判狀態、回寫退款單。接下來還得依退款來源和結果處理訂單子單。`RefundDelay` 排在回寫後面，Cybersource 通道到這裡就走過去，方法裡是空的。

</section>

<!-- endtab -->

<!-- tab PMW 與 Cybersource API -->

<section class="cyb-refund-section">

## PMW 如何送出 Cybersource Refund 與 RefundQuery

| 操作 | NMQ 呼叫 PMW | PMW 呼叫 Cybersource |
| --- | --- | --- |
| 建立退款 | `POST /Refund/CreditCardOnce_Cybersource/{tgCode}` | `POST /pts/v2/payments/{originalPaymentId}/refunds/` |
| 查已建立的退款 | `POST /RefundQuery/CreditCardOnce_Cybersource` | `GET /tss/v2/transactions/{refundId}` |

「一個號碼能走兩個入口吧？」我問。PMW 把兩張單往桌上一擺。「`P-01` 是付款，這張送去建退款。等 `R-01` 回來，這張才填進 `refundId`，去交易明細查原先建的退款。」[Cybersource 查詢交易明細](https://developer.cybersource.com/docs/cybs/en-us/txn-search/developer/all/rest/txn-search/txn-details-intro/txn-details-request.html)

### CybersourcePayChannelService 從 ShopSecret 取得店家設定

「我還缺店家設定。」PMW 要出門，ERP 的 `CybersourcePayChannelService` 便去 `ShopSecret` 的 `Cybersource` 群組翻設定，連同請求遞上六個標頭。

「六個都要簽？」我看它一次接了六個。

「啊不就前三個？」PMW 說著便把商戶 ID、密鑰和金鑰 ID 交給 `HttpSignatureHelper.GenerateHttpSignatureHeaders` 做 HTTP 簽章。其餘三個 Profile 標頭照樣帶進 PMW。建立退款和查退款時，簽章都只取前三個。

| ERP 傳給 PMW 的標頭 | ShopSecret 欄位 | 用途 |
| --- | --- | --- |
| `x-merchant-id` | `Cybersource_MerchantId` | PMW 先報店家身分，這個值用在退款 API 簽章。 |
| `x-secret-key` | `Cybersource_SecretKey` | PMW 拿這把密鑰來產生退款 API 的簽章。 |
| `x-merchant-key-id` | `Cybersource_MerchantKeyId` | PMW 在簽章裡交代用的是哪一把商戶金鑰。 |
| `x-profile-id` | `Cybersource_ProfileId` | ERP 隨通道設定交給 PMW。兩支退款 API 的簽章都用不到這個 Profile ID。 |
| `x-profile-access-key` | `Cybersource_ProfileAccessKey` | 隨通道設定交給 PMW，兩支退款 API 的簽章均不取用。 |
| `x-profile-secret` | `Cybersource_ProfileSecret` | 隨通道設定交給 PMW，兩支退款 API 的簽章均不取用。 |

### Refund 用原付款 ID 建立退款

| 送到 Cybersource 的欄位 | 資料來源 |
| --- | --- |
| 路徑的 `originalPaymentId` | 「退哪一筆付款？」PMW 把 `SalesOrderThirdPartyPayment_TransactionId` 的 `P-01` 放進 URL。 |
| `clientReferenceInformation.code` | PMW 從 `RefundRequestExtendInfo.TradesOrderGroupCode` 抄下 TG 代碼，當作這筆退款的商戶參考編號。 |
| `orderInformation.amountDetails.totalAmount` | 「退多少？」PMW 讀 `RefundRequest_Amount`，把金額轉成字串放進內文。 |
| `orderInformation.amountDetails.currency` | 「什麼幣別？」PMW 看原付款的 `SalesOrderThirdPartyPayment_CurrencyTypeDef`。這筆付 HKD，就用 HKD 退。 |

```http
POST /pts/v2/payments/{originalPaymentId}/refunds/
Content-Type: application/json

{
  "clientReferenceInformation": { "code": "{TradesOrderGroupCode}" },
  "orderInformation": {
    "amountDetails": { "totalAmount": "{Amount}", "currency": "{Currency}" }
  }
}
```

「退哪筆？退多少？」Cybersource 一開口就是兩句。PMW 把路徑裡的 `P-01` 往前一亮，內文寫著 `300` 和 `HKD`。Cybersource 接過 follow-on refund，就照路徑裡的原請款或銷售交易 ID 找出原交易。[Cybersource Follow-On Refund](https://developer.cybersource.com/docs/cybs/en-us/payments/developer/ctv/rest/payments/payments-processing-basic-intro/payments-processing-basic-refund-intro.html)

退款送得出去，退款 ID 拿得回來。「`R-01` 收好。」Cybersource 把 ID 推過去，等 PMW 要轉身才補上一句：「進度是 `PENDING` 啊。」PMW 把進度翻成 `4003`，連同 `R-01` 一併帶回 Finish Job。

HTTP 一報錯，我以為 PMW 要空手回來。「急什麼，裡面先翻翻看。」`CybersourceHttpClient.RefundAsync` 捕捉到 `FlurlHttpException`，會先試著拆開回應內文。讀到可解析的退款物件，便交給 `CybersourceRefundResponseEntity` 轉換。內文讀取或解析失敗時，例外仍可能往上拋。

| Cybersource 退款回應的 `status` | PMW 回傳 |
| --- | --- |
| `PENDING` | PMW 回 `4003 RefundPending`。「有回 `id` 的話，退款 ID 也一起給你。」 |
| `500` 或 `DECLINED` | PMW 看到回應內容的狀態是這兩種，就交回 `4000 RefundFailed`。要說是哪裡失敗，它會從 `errorInformation` 找原因、第一筆明細原因和訊息。 |
| 其他狀態 | PMW 翻不到對應的處理分支，直接拋 `NotImplementedException`。 |

### RefundQuery 用退款 ID 讀取既有退款

| `applicationInformation.status` | `reasonCode` | PMW 回傳 |
| --- | --- | --- |
| `PENDING` | 任意 | PMW 把單據送回等待流程，交出 `4003 RefundPending`。 |
| `TRANSMITTED` | 任意 | PMW 把 `0000 Success` 交給 Finish Job。ERP 這次可以結案。 |
| 其他 | `100` | PMW 多看了一眼 `reasonCode`。是 `100`，繼續交回 `4003 RefundPending`。 |
| 其他 | 非 `100` | PMW 找不到可以繼續等的條件，交回 `4002 RefundRejected`。 |

Cybersource 攤開明細，PMW 一指按在 `status` 上。「`PENDING`，我交 `4003`。`TRANSMITTED`，我交 `0000`。」我才想問旁邊那個 `reasonCode` 做什麼，PMW 已經把前兩種結果收好了。遇上其他狀態，它才把視線移到旁邊的 `reasonCode`。

Cybersource 查回 `PENDING` 時，PMW 便把 `4003 RefundPending` 帶回來。「我都看在眼裡。」Finish Job 說完，便把收到的回應內文記進 log。讀完 `ReturnCode`，它又把單推回待處理的那一疊。

「那等 `TRANSMITTED`，持卡人就看得到錢了？」我又問。ERP 把手往退款單一指。「我這裡可以結案。錢到沒到，要看帳務。」

</section>

<!-- endtab -->

<!-- tab ERP 退款狀態與回寫 -->

<section class="cyb-refund-section">

## ERPDB 的 RefundRequest 如何依 ReturnCode 更新狀態

<div class="cyb-refund-graph" role="img" aria-label="退款單分群後會依 PMW 回應回到待處理、標成成功或標成失敗。">

```mermaid
stateDiagram-v2
    state "RefundRequestProcessing" as Processing
    state "RefundRequestGrouping" as Grouping
    state "Finish" as Finish
    state "RefundRequestFail" as Fail
    [*] --> Processing
    Processing --> Grouping: 分群 Job 選入
    Grouping --> Processing: 4003 待處理
    Grouping --> Finish: 0000 成功
    Grouping --> Fail: 4000 或 4002
    Finish --> [*]
    Fail --> [*]
```

</div>

### ERP 依 PMW 結果更新 RefundRequest 與結案欄位

| PMW 回傳 | `ERPDB.dbo.RefundRequest` 的結果 | 下次如何觸發 |
| --- | --- | --- |
| `4003 RefundPending` | Finish Job 把單據放回 `RefundRequestProcessing`。回應有退款 ID，就把號碼寫進 `RefundRequest_TransactionId`。 | 還符合撈單條件時，分群 Job 會再派 Task。Finish Job 這回看到退款 ID，就走 `RefundQuery`。 |
| `0000 Success` | Finish Job 把單據改成 `Finish`、將 `RefundRequest_IsClosed` 設成 `true`，再填 `ConfirmDate` 和 `ConfirmDateTime`。 | ERP 在結案時把執行日加 10 天，填進預計退款日。 |
| `4000 RefundFailed` 或 `4002 RefundRejected` | Finish Job 把失敗結果寫成 `RefundRequestFail`。 | 分群流程沒有 Cybersource 的失敗自動 Redo，接下來換人對照退款單與金流結果。 |

我看退款單又被推回去。「這張退失敗了？」

「你哪來的結論？別把它抹黑成失敗單。」Finish Job 把 `4003` 往桌上一放，將退款單改回 `RefundRequestProcessing`，又把 `R-01` 抄進 `RefundRequest_TransactionId`。下一輪看到這個號碼，它就知道要拿舊單去查。

PMW 寫來一長串回應。「全塞進去？」我問。ERP 看一眼 `RefundRequest_ResponseMsg`，這格最多收 200 個字元。至於特定錯誤碼的三天內重試，共用服務替 Razer 和 KPay 留了入口。Cybersource 這張還拿著 `4003`，回一般排程等下次喊名。

### ERP 依退款來源更新 OrderSlaveFlow 並同步前台

| 退款情境 | ERP 結案後的動作 |
| --- | --- |
| 一般商品退款 | 「退款單收好了，子單呢？」有對應的 `ERPDB.dbo.OrderSlaveFlow` 時，ERP 把內部和使用者看到的流程狀態都改成 `RefundFinish`，再建立 `SyncOrderFlow`。 |
| 運費退款（`SourceDef = SalesOrderFee`） | ERP 翻到來源是運費，就在 `RefundRequest` 這張結案。`OrderSlaveFlow` 不用跟著改。 |
| 多付款方式 | ERP 把點名工作交給 NMQ V3 的 `SyncRefundRequestFinishJob`。同一訂單子單的每張退款單都到了 `Finish`，才更新 `OrderSlaveFlow` 並建立 `SyncOrderFlow`。 |

加碼！這回換一張 HKD 300 的訂單子單。結帳時，先用禮物卡折抵 HKD 50，再刷 Cybersource 信用卡 HKD 250。我把子單往 ERP 那頭一推，問：「全退。錢往哪裡走？」

ERP 啪一聲擱下兩張退款單。「你當初怎麼付，我現在分開還。」一張退 HKD 250 給原刷卡交易，另一張退 HKD 50 回禮物卡。

「刷卡這張結案了，禮物卡那張呢？」ERP 看 Cybersource 那張到了 `Finish`，便排入 `SyncRefundRequestFinishJob`。Job 一張一張點名，信用卡和禮物卡都到了，才讓子單的 `OrderSlaveFlow` 進到 `RefundFinish`，再建立 `SyncOrderFlow`。刷卡那張先到，就先在桌上等同伴。

</section>

<!-- endtab -->

<!-- tab 兩輪退款時序 -->

<section class="cyb-refund-section">

## 同一筆退款從 PENDING 查到 TRANSMITTED

<div class="cyb-refund-graph cyb-refund-sequence" role="img" aria-label="第一輪送 Refund 並保存退款 ID，下一輪使用同一筆退款 ID 查詢，收到 TRANSMITTED 才結案。">

```mermaid
sequenceDiagram
    participant N as NMQ
    participant E as ERPDB
    participant P as PMW
    participant C as Cybersource
    N->>E: 讀退款單，退款 ID 空白
    N->>P: Refund 帶原付款 ID
    P->>C: 建立退款
    C-->>P: PENDING 與退款 ID
    P-->>N: 4003 與退款 ID
    N->>E: 保存退款 ID，回到待處理
    Note over N,E: 下一輪排程重新分群派單
    N->>E: 讀到已保存的退款 ID
    N->>P: RefundQuery 帶退款 ID
    P->>C: 查退款明細
    C-->>P: TRANSMITTED
    P-->>N: 0000
    N->>E: 寫入 Finish 與確認時間
```

</div>

### Finish Job 第一輪用 P-01 退款，第二輪用 R-01 查詢

| 時點 | Finish Job 用哪一個 ID | ERP 結果 |
| --- | --- | --- |
| 第一輪送 HKD 300 退款 | Finish Job 報 `P-01`，Cybersource 交回 `PENDING` 和 `R-01`。 | ERP 把 `R-01` 存起來，將退款單放回 `RefundRequestProcessing`。 |
| 下一輪查既有退款 | Finish Job 從單上抄回 `R-01` 去查。Cybersource 若回 `TRANSMITTED`，PMW 就帶 `0000` 回來。 | 這次可以收工，ERP 把退款單改成 `Finish`。 |
| 下一輪查到仍在處理 | Finish Job 帶的是同一個 `R-01`，這一趟 PMW 只拿回 `4003`。 | ERP 把單放回待處理，還符合條件時，後續排程再來查。 |

下一輪，Finish Job 又把手伸進 ERPDB。

「找什麼？」

「`R-01`。」

一串 `R-01` 何德何能，值得它再回來翻一次？第一輪抄在 `RefundRequest_TransactionId` 裡的就是這串號碼。Finish Job 一把抄起它交給 PMW，這回請 Cybersource 把先前那筆退款叫出來。

「找到了，`TRANSMITTED`。」Cybersource 把明細遞過來，PMW 轉手交給 Finish Job 一個 `0000`。

「所以這筆 HKD 300 退了嗎？」我擠在旁邊又問了一遍。

ERP 淚崩了一下，把退款單改成 `Finish`，寫下確認時間。「這張結案了。」

</section>

<!-- endtab -->

<!-- tab 異常與後續處理 -->

<section class="cyb-refund-section">

## 退款卡住時由 NMQ Task 和 PMW 回應定位

| 看到的現象 | 先對照哪一筆資料 |
| --- | --- |
| 退款單仍是 `RefundRequestGrouping` | 「單交出去了沒？」先找原 Finish Task，再沿著送請求、收回應、寫回退款單的順序查它在哪裡停下來。 |
| 有退款 ID，單據回到 `RefundRequestProcessing` | 先把最近一筆 PMW 回傳碼和 Cybersource 明細擺在一起。看到 `4003`，就知道單據會回到下一輪的一般撈單流程。 |
| 退款單是 `RefundRequestFail` | 我先翻 `RefundRequest_ResponseMsg`，再把 PMW 回應和 Cybersource 原始結果叫來對質。「就這一句。誰先說的？」 |
| 退款單 `Finish`，訂單流程未同步 | 「退款單收了，子單還在等誰？」先看來源是不是 `SalesOrderFee`，再查 `SyncRefundRequestFinishJob` 是否正在等同一子單的其他退款。 |

### PMW 收到未知的 Refund status 時會中斷轉換

第一輪也可能拿到對照表裡從沒寫過的 `Refund` 狀態。「這什麼狀態？我的表上沒這一列。」PMW 翻遍分支，拋出 `NotImplementedException`。

Finish Job 若還沒跑到 `UpdateRefundRequest` 就中斷，ERPDB 可能還留著 `RefundRequestGrouping`。一般分群來翻待處理單，看到這一列就略過去。我回頭找原 Finish Task，看 PMW 是在哪裡斷掉，再問 Cybersource 到底有沒有受理。

### RefundQuery 持續回 PENDING 時，下一輪用同一退款 ID 查詢

第二次 Finish Task 拿著 `R-01` 上門。「有動靜了嗎？」Cybersource 這回若把 `PENDING` 推回來，退款單就再等一輪。NMQ 下次派單，Finish Job 照舊拿著 `R-01` 去問。

第一輪查 `R-01`，`PENDING`。下一輪還是查 `R-01`，還是 `PENDING`。第三輪，`PENDING`，NMQ 這個死纏爛打的精神狀態，容我小小致敬一下。

「你到底還要問幾次？」我望著 NMQ。只要 Cybersource 還回 `PENDING`，PMW 就交回 `4003`。單據回到待處理、仍符合撈單條件時，下一輪還是拿 `R-01` 問。

要是某一輪 HTTP 逾時或回應拆不開，我就拿那一輪的 Finish Task 和 PMW 記錄對時間。等到 PMW 回 `4002`，ERP 把單據寫成 `RefundRequestFail`。這張單退出一般待處理名單，接著換人核對。

</section>

<!-- endtab -->

{% endtabs %}
