---
title: PayProcessContext 流程控制
date: 2026-06-28 15:00:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-context/landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-context/landing.png
tags:
toc:
toc_number:
comments :
---

{% tabs PayProcessContext流程控制 %}

<!-- tab 全貌 -->
<style>
#payprocesscontext流程控制 .pc-diagram { max-width: 100%; overflow-x: auto; overflow-y: hidden; margin: 1.2em 0; }
#payprocesscontext流程控制 .pc-diagram > svg { max-width: none !important; height: auto; display: block; }
#payprocesscontext流程控制 .pc-overview > svg { width: 690px !important; }
#payprocesscontext流程控制 .pc-results > svg { width: 850px !important; }
#payprocesscontext流程控制 .pc-handoff > svg { width: 1100px !important; }
#payprocesscontext流程控制 .pc-isfinish > svg { width: 520px !important; }
#payprocesscontext流程控制 .pc-after > svg { width: 600px !important; }
</style>
<div class="pc-diagram pc-overview">
{% mermaid %}
flowchart TD
  UI["前端送出結帳"] --> API["WebAPI CreateTradesOrder"]
  subgraph WEB["WebStore／BLV2"]
    API --> PIPE["ThirdPartyProcess 驗證與建單"]
    PIPE --> PAY["ThirdPartyPayApiProcessor"]
    DEC{"付款結果"}
    DEC -->|"同步成功"| POST["後段 Processor"]
    DEC -->|"Redirect"| CTX["PayProcessContext 記下網址與中斷旗標"]
    CTX --> REPLY["Controller 回傳轉導資料"]
    FINISH["FinishPayment 查詢付款"] -->|"成功"| POST
  end
  PAY --> PMW["Payment Middleware Pay"]
  PMW --> DEC
  REPLY --> PAGE["前端開啟付款頁"]
  PAGE -->|"付款頁回傳"| FINISH
  POST --> TASK["發票／ERP 轉單等後續工作"]
  style UI fill:#F5A623,color:#fff
  style API fill:#7B68EE,color:#fff
  style PIPE fill:#7B68EE,color:#fff
  style PMW fill:#4A90D9,color:#fff
  style CTX fill:#4A90D9,color:#fff
  style POST fill:#5BA85B,color:#fff
  style FINISH fill:#5BA85B,color:#fff
{% endmermaid %}
</div>

前端送出結帳後，WebAPI 把同一份 `PayProcessContext` 交給付款 Pipeline。前段 Processor 像迎賓小組：驗資料、建訂單，輪到 `ThirdPartyPayApiProcessor` 才向 PMW 要付款結果。請求出得去、結果進得來，接下來能否繼續跑，由這份 `context` 記下來。

`context` 把兩份工作分得很清楚：一份讓 Pipeline 看，一份留給 Controller 取件。

- `context.IsFinish`
  - **誰設定**：付款服務或 PayChannel。
  - **誰使用**：`ExecuteProcess` 每做完一站就檢查它，決定本輪是否停下。
- `context.ThirdPartyPaymentInfo`
  - **誰寫入**：PayChannel 放入交易識別碼與轉導資料。
  - **誰讀取**：Controller 等 Pipeline 退場後取出。

後段四個 Processor 的接手時機：

- **同步成功**：在初次 Pipeline 接手。
- **需要轉導**：先在場邊等；`FinishPayment` 查到付款成功後，透過 `ThirdPartyFinishProcess` 接手。

<!-- endtab -->

<!-- tab 付款結果 -->
<div class="pc-diagram pc-results">
{% mermaid %}
flowchart TD
  A["PaymentRequest 回傳"] --> B{"IsFlowFinished？"}
  B -->|"是"| C["IsFinish = true<br>結束本輪"]
  B -->|"否"| D{"Status"}
  D -->|"Success"| E["更新付款紀錄<br>繼續本輪"]
  D -->|"Redirect"| F["PayChannel 寫入 context<br>IsFinish = true"]
  F --> C
  D -->|"Fail"| G["取消訂單與返還資源<br>拋出例外"]
  D -->|"Pending"| H["交給各 PayChannel 的<br>Pending handler"]
  style A fill:#F5A623,color:#fff
  style B fill:#4A90D9,color:#fff
  style D fill:#4A90D9,color:#fff
  style C fill:#7B68EE,color:#fff
  style E fill:#5BA85B,color:#fff
  style G fill:#D9534F,color:#fff
  style H fill:#7B68EE,color:#fff
{% endmermaid %}
</div>

### 第一關：`IsFlowFinished`

付款服務收到 PMW 的結果，先看 Provider 的 `IsFlowFinished`：

- `true`：設定 `context.IsFinish=true` 並返回，本輪 Pipeline 停下。
- `false`：接著依 `Status` 分流。

### 第二關：`Status`

- `Success`：更新付款紀錄，後段 Processor 在本輪接手。
- `Redirect`：PayChannel 寫入轉導資料並設 `IsFinish=true`。`FinishPayment` 查到付款成功後，後段 Processor 才接手。
- `Fail`：取消訂單、返還相關資源並拋出例外，本輪停止。
- `Pending`：交給對應 PayChannel 的 Pending handler，後段是否接手依該 handler 的實作決定。

### `Pending` 還要看 PayChannel

- **Razer**：handler 設定 `IsFinish=true`，本輪 Pipeline 停下。
- **QFPay**：handler 目前沒有修改 `context`。`ExecuteProcess` 仍依當時的 `IsFinish` 值決定是否往下執行。
- **尚未實作 Pending handler 的 PayChannel**：拋出 `NotImplementedException`。

<!-- endtab -->

<!-- tab URL 交接 -->
<div class="pc-diagram pc-handoff">
{% mermaid %}
sequenceDiagram
  participant UI as 前端
  participant API as WebAPI
  participant FLOW as PayProcessService
  participant PMW as PMW
  participant CTX as context
  UI->>API: 送出結帳
  API->>FLOW: CreateTradesOrder
  FLOW->>PMW: Pay
  PMW-->>FLOW: RedirectWebUrl + TransactionId
  FLOW->>CTX: 寫入轉導資料
  FLOW->>CTX: IsFinish = true
  FLOW-->>API: 返回
  API->>CTX: 讀取轉導資料
  CTX-->>API: 3DS 標記與 URL
  API-->>UI: ReturnCode + Data
{% endmermaid %}
</div>

前端：「我需要網址，為了學術用途。」付款結果需要轉導時，PayChannel 把資料放進 `context.ThirdPartyPaymentInfo`，依金流實作填入：

- `TransactionId`：交易識別碼。
- `WebPaymentUrl`：前端開啟付款頁使用的網址。
- `AppPaymentUrl`：App 使用的轉導網址。

`context` 先默默潛水，等 `CreateTradesOrder` 返回，Controller 才來取走這份資料。

`Process(context)` 的回傳型別是 `void`。轉導網址沿共享 `context` 往上帶，Controller 再用 `ApiResultEntity.Data` 回給前端。

### Controller 如何組回應

- **Stripe 等 3DS 驗證**（`Is3DSecure=true`）：`ReturnCode` 是 `WaitingFor3d`，`Data` 帶 `ThirdPartyPaymentInfo`。
- **一般第三方轉導**：`ReturnCode` 是 `Success`，`Data` 帶 `ThirdPartyPaymentInfo`。前端從 `Data.WebPaymentUrl` 取得下一站的網址。
- **同步完成**：`ReturnCode` 是 `Success`，`Data` 可為空。

不同 PayChannel 還會調整轉導資料：

- **Razer 表單轉導**：另外提供 `RedirectHttpMethod` 與 `PostData`，供前端提交表單。
- **手機版 PayMe、BoCPay**：把 App Deep Link 放進 `WebPaymentUrl`，供手機開啟 App。

這些資料讓前端知道下一站怎麼去。金流回傳後，`FinishPayment` 才查詢付款結果。

<!-- endtab -->

<!-- tab IsFinish 怎麼煞車 -->
<div class="pc-diagram pc-isfinish">
{% mermaid %}
flowchart TD
  A["ThirdPartyPayApiProcessor 執行完"] --> B{"context.IsFinish？"}
  B -->|"true"| STOP["break：本輪 Pipeline 停止"]
  B -->|"false"| POST["後段四個 Processor"]
  STOP -.->|"付款查詢成功後另開流程"| F["ThirdPartyFinishProcess"]
  F --> POST
  style A fill:#F5A623,color:#fff
  style B fill:#4A90D9,color:#fff
  style STOP fill:#7B68EE,color:#fff
  style F fill:#5BA85B,color:#fff
{% endmermaid %}
</div>

`IsFinish`：「我何德何能，一個 `bool` 就能攔住後面四位？」`ExecuteProcess` 按這個順序執行：

1. 先呼叫當前 Processor 的 `Process(context)`。
2. 執行完才檢查 `context.IsFinish`；值為 `true` 時，`foreach` 立刻 `break`。

`ExecuteProcess`：「你每次改值，我都看在眼裡。」`ThirdPartyPayApiProcessor` 若遇 `Redirect`，PayChannel 設完旗標、寫完轉導資料才離開；因此 Controller 仍取得同一份 `context`。後段若還在皮、想在付款確認前往下跑，這個檢查點就把本輪停住。

~~~csharp
foreach (var processor in processorList.OrderBy(i => i.Metadata.Order))
{
    processor.Value.Process(context);
    if (isCheckFinish && context.IsFinish)
    {
        break;
    }
}
~~~

`IsFinish`：「我管的是 `isCheckFinish=true` 時，這輪迴圈要不要繼續。」兩條流程各自從入口開始：

- `CreateTradesOrder`：呼叫 `ExecuteProcess` 時傳入 `true`，逐站檢查 `IsFinish`。
- `ThirdPartyFinishProcess`：付款確認後另行啟動，從第一個後段 Processor 開始執行。

<!-- endtab -->

<!-- tab 付款後誰接手 -->
<div class="pc-diagram pc-after">
{% mermaid %}
flowchart TD
  A["付款頁回傳 PayChannelReturn"] --> C["FinishPayment"]
  B["內部入口 InternalFinishPayment"] --> C
  C --> Q["PMW QueryPayment"]
  Q --> R{"查詢結果"}
  R -->|"Success"| S["更新付款狀態"]
  S --> F["ThirdPartyFinishProcess"]
  F --> I["CreateGlobalInvoiceProcessor"]
  I --> T["TransferOrderProcessor"]
  T --> REG["CreateRegularOrderProcessor"]
  REG --> AFTER["AfterOrderProcessor"]
  R -->|"Failed"| X["取消訂單"]
  R -->|"Expired"| Y["逾時處理"]
  style A fill:#F5A623,color:#fff
  style B fill:#F5A623,color:#fff
  style C fill:#7B68EE,color:#fff
  style Q fill:#4A90D9,color:#fff
  style R fill:#4A90D9,color:#fff
  style F fill:#5BA85B,color:#fff
  style X fill:#D9534F,color:#fff
  style Y fill:#D9534F,color:#fff
{% endmermaid %}
</div>

轉導時先停下的四位，等 `FinishPayment` 確認付款成功再接手。`FinishPayment` 有兩個入口：

- **付款頁回傳**：進入 `PayChannelReturn`。
- **內部呼叫**：進入 `InternalFinishPayment`。

兩個入口都會查詢 PMW 的付款結果。查到 `Success` 後，更新同一筆訂單的付款狀態，再啟動 `ThirdPartyFinishProcess`。

### 四個後段 Processor 各做什麼

- `CreateGlobalInvoiceProcessor`：市場開關啟用時，排入 `GenerateMyInvoiceTask`。
- `TransferOrderProcessor`：依 `TransferOrderV2.Enabled` 選擇轉單任務。
  - `Enable`：建立 `TransferOrderToERP`。
  - 其他設定：建立 `TransToERPTmp`。
- `CreateRegularOrderProcessor`：訂單含符合條件的定期購商品時，建立定期購資料。
- `AfterOrderProcessor`：處理訂單收尾，包含：
  - 快速結帳資料。
  - 訂單快照。
  - 購物車與快取等清理工作。

### 國際版發票從開關到產檔

- **市場設定**：`Global.Invoice.Enable` 控制是否啟用。
  - TW 設定檔：關閉。
  - HK、MY 設定檔：開啟。
- **排入任務**：啟用時，`CreateGlobalInvoiceProcessor` 建立 `GenerateMyInvoiceTask`。
- **產生發票**：SCM NMQV2 接手，產生 `MyInvoice` 號碼與 PDF。

`TradesOrderSlave_IsIssuedInvoice` 屬於一般代開電子發票流程，與這裡的 `MyInvoice` 分開處理。

<!-- endtab -->

{% endtabs %}
