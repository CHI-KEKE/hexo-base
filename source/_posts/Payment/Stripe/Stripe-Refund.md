---
title: Stripe 退款完整解析：DirectCharge / DestinationCharge 與 Application Fee 拆帳
date: 2026-07-28 08:45:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/refund-landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/refund-landing.png
toc:
toc_number:
comments :
tags:
---

{% tabs Stripe-Refund %}

<!-- tab 架構總覽 -->

<style>
#article-container .sr-graph{margin:0 0 1.4rem;border:1px solid #c6d2e0;border-radius:12px;background:#f7faff;color:#17324f;overflow-x:auto;padding:.75rem;}
#article-container .sr-graph pre.mermaid{display:none!important;}
#article-container .sr-graph>svg{display:block;margin-inline:auto;height:auto;}
#article-container .sr-graph svg .node rect,#article-container .sr-graph svg .node polygon,#article-container .sr-graph svg .node path.label-container{fill:#e7f0fc!important;stroke:#4c698b!important;}
#article-container .sr-graph svg .nodeLabel,#article-container .sr-graph svg .edgeLabel,#article-container .sr-graph svg .edgeLabel p{color:#142f4d!important;}
#article-container .sr-graph svg .edgeLabel :is(div,span,p),#article-container .sr-graph svg .labelBkg{background-color:#f7faff!important;fill:#f7faff!important;}
#article-container .sr-graph svg .flowchart-link{stroke:#3f5a76!important;}
#article-container .sr-graph svg marker path{fill:#3f5a76!important;stroke:#3f5a76!important;}
#article-container .sr-graph svg .nodeLabel p,#article-container .sr-graph svg .edgeLabel p{margin:0!important;}
#article-container .sr-section code{overflow-wrap:anywhere;}
</style>

<span id="srf-1"></span>

<section class="sr-section" id="srf-2">

<h2>架構總覽</h2>

<div class="sr-graph" role="img" aria-label="ERPDB 的退款單由 NMQ 分群及派送，PaymentMiddleware 呼叫 Stripe，再由 ERP 回寫結果。">

```mermaid
flowchart TD
    A["ERPDB RefundRequest"] -->|待退款| B["NMQ 退款分群 Job"]
    B -->|建立任務| C["NMQ 退款 Job"]
    C --> D["ERP 組裝退款請求"]
    D -->|POST Refund| E["PaymentMiddleware"]
    E -->|外掛呼叫| F["Stripe API"]
    F -.->|API 結果| E
    E -.->|退款結果| D
    D -.->|回寫狀態| A
```

</div>

| 服務或資料表 | 在流程中的用途 |
| --- | --- |
| `ERPDB.dbo.RefundRequest` | 保存退款來源、金額和狀態。這張表是 NMQ 派送的起點，也是結果回寫的位置。 |
| NMQ `PaymentMiddleWareRefundRequestGrouping` | 呼叫 `PaymentMiddleWareRefundRequestService.CreateRefundRequestFinish` 讀取待處理退款單、按購物車訂單群組分組，並依付款方式建立任務。Stripe 信用卡的任務是 `CreditCardOnceStripeRefundRequestFinish`。 |
| ERP `PaymentMiddleWareRefundRequestService`、`StripePayChannelService` | 退款 Job 執行時，前者組裝請求並送到 PaymentMiddleware。後者提供付款流向、子帳號與 Application Fee 資訊。 |
| PaymentMiddleware `MiddlewareController.Refund`、`StripePlugin.Refund` | Middleware 收到 `POST /Refund/{payType}/{tgCode}` 後，由 Stripe 外掛依序呼叫 Stripe，回傳退款 ID 或錯誤。 |

### Stripe 退款操作

依據 Stripe Connect 的付款方式，在退款時會影響兩個面向:

1. 哪個帳號要退錢給持卡人
2. 平台是否需要收回先前轉給子帳號的款項。平台退還 Application Fee 則有獨立的條件和金額。

| 外掛執行順序 | Stripe API | 何時執行 |
| --- | --- | --- |
| 1. 查 PaymentIntent | `GET /v1/payment_intents/{id}` | 取得後續使用的 `charge.id`，以及條件分支需要的 Application Fee 或 Transfer ID。 |
| 2. 退還平台手續費 | `POST /v1/application_fees/{applicationFeeId}/refunds` | 退費旗標為 `true`，且 ERP 傳入的手續費金額大於 0。 |
| 3. 撤銷資金轉移 | `POST /v1/transfers/{transferId}/reversals` | `DestinationCharge`。撤銷金額使用這筆退款金額。 |
| 4. 退給持卡人 | `POST /v1/refunds` | 前面適用的步驟正常返回後，才送出退款。 |

### DirectCharge 與 DestinationCharge 的退款帳號及轉帳撤銷

| 付款方式 | 查付款與退給持卡人的帳號 | Transfer Reversal | API 呼叫數 |
| --- | --- | --- | --- |
| `DirectCharge` | 子帳號，帶 `Stripe-Account` | 跳過 | 2 次，退 Application Fee 時為 3 次。 |
| `DestinationCharge` | 平台主帳號 | 執行 | 3 次，退 Application Fee 時為 4 次。 |

</section>

<!-- endtab -->

<!-- tab 退款欄位與金額單位 -->

<section class="sr-section" id="srf-3">

<h2>ERP 退款請求欄位與 Stripe 金額單位</h2>

<div class="sr-graph" role="img" aria-label="ERP 的退款單、付款資料、銷售子單及退款來源共同決定送往 Stripe 的退款與手續費金額。">

```mermaid
flowchart TD
    A["退款單"] -->|退款額| D["ERP 組裝退款請求"]
    B["付款資料"] -->|流向與帳號| D
    C["銷售子單"] -->|手續費| D
    D --> E["StripePlugin 轉換單位"]
    E -->|退款額| F["持卡人退款及撤銷轉帳"]
    E -->|手續費| G["手續費退款"]
```

</div>

### ERP 組裝 Stripe 退款請求的欄位來源

| 欄位 | ERP 端來源 | 外掛用途 |
| --- | --- | --- |
| `TransactionId` | `SalesOrderThirdPartyPayment_TransactionId` | 當作 PaymentIntent ID 查詢原付款。 |
| `Amount`、`Currency` | `RefundRequest_Amount`、第三方付款的幣別 | `Amount` 用於持卡人退款，`DestinationCharge` 的 Transfer Reversal 也用這個金額。 |
| `payment_flow`、`stripe_account` | `StripePayChannelService.GetRefundFlowAndSubAccount` | 對應 `StripePaymentFlow`、`SubAccount`。外掛用它們決定查付款與退款時的帳號。 |
| `is_refund_application_fee`、`application_fee_amount` | `StripePayChannelService.GetRefundExtendInfo` | 對應 `RefundPaymentExtendInfo` 的旗標與金額，用於手續費退款。 |

### ERP 如何依付款紀錄選用付款流向與子帳號

ERP 先讀這筆交易的 `SalesOrderThirdPartyPayment_Info`，再依缺少的資料決定各欄位的來源。

| 交易付款資料 | `payment_flow` | `stripe_account` |
| --- | --- | --- |
| `Info` 有記錄 `PaymentFlow` | 交易的 `PaymentFlow` | 交易的 `SubAccount` |
| 有 `Info`，但 `PaymentFlow` 為空 | `DirectCharge` | 交易的 `SubAccount` |
| 整欄 `Info` 為空 | `DirectCharge` | ShopDefault 的子帳號 |

### `StripePlugin` 將退款金額轉為最小貨幣單位

`StripePlugin.AmountConvert` 使用 `Math.Floor(amount * 100)`，再把結果轉成字串。Stripe 依交易幣別接收最小貨幣單位，這個乘以 100 的實作對應兩位小數幣別。 [Stripe 貨幣金額規則](https://docs.stripe.com/currencies#specify-amounts-in-api-requests)

| 港幣金額 | 送給 Stripe 的 `amount` |
| --- | --- |
| 持卡人退款 HKD 100.00 | `10000` |
| Application Fee 退款 HKD 3.00 | `300` |

</section>

<!-- endtab -->

<!-- tab DirectCharge 退款 -->

<section class="sr-section" id="srf-5">

<h2>DirectCharge 退款</h2>

<div class="sr-graph" role="img" aria-label="DirectCharge 從子帳號查付款並退給持卡人，平台依條件退手續費給子帳號。">

```mermaid
flowchart TD
    A["子帳號的 PaymentIntent 與 Charge"] -->|第 1 步查付款| B{"需要退 Application Fee？"}
    B -->|是| C["第 2 步 平台退手續費給子帳號"]
    B -->|否| D["第 4 步 子帳號退給持卡人"]
    C --> D
```

</div>

付款的 Charge 建在子帳號（Connected Account）。兩類退款各有執行帳號。 [Stripe Direct Charges 退款](https://docs.stripe.com/connect/direct-charges?platform=web&ui=stripe-hosted#issue-refunds)

- **查付款、退給持卡人**。外掛用 `Stripe-Account: {subAcct}` 指定原付款的子帳號。
- **退 Application Fee**。平台用自己的帳號執行，款項退回原先被收費的子帳號。

### DirectCharge 退款的 Stripe API 呼叫順序

- **第 1 步**。用 `GET /v1/payment_intents/{transactionId}` 讀取 `charges.data` 中唯一的 Charge。
- **第 2 步（有退手續費時）**。用 `charge.ApplicationFee` 呼叫 Fee Refund API。
- **第 4 步**。用 `POST /v1/refunds` 送出 `charge.id` 和退款金額。

### DirectCharge 的持卡人退款與 Application Fee 金額範例

子帳號退持卡人 HKD 100 時，執行第 1、4 步。若平台也要退子帳號 HKD 3 的 Application Fee，會在中間執行第 2 步。

</section>

<!-- endtab -->

<!-- tab DestinationCharge 退款 -->

<section class="sr-section" id="srf-6">

<h2>DestinationCharge 退款</h2>

<div class="sr-graph" role="img" aria-label="DestinationCharge 在平台查付款，依條件退手續費，收回子帳號的轉帳金額後再退給持卡人。">

```mermaid
flowchart TD
    A["平台帳號的 PaymentIntent 與 Charge"] -->|第 1 步查付款| B{"需要退 Application Fee？"}
    B -->|是| C["第 2 步 平台退手續費給子帳號"]
    B -->|否| D["第 3 步 從子帳號收回轉帳到平台"]
    C --> D
    D --> E["第 4 步 平台退給持卡人"]
```

</div>

付款的 Charge 建在平台帳號，款項透過 Transfer 轉給子帳號。退款時，平台先收回此次退款對應的轉帳金額，再由平台帳號退給持卡人。 [Stripe Destination Charges 退款](https://docs.stripe.com/connect/destination-charges?platform=web&ui=stripe-hosted#issue-refunds)

### DestinationCharge 退款的 Stripe API 呼叫順序

1. 用 `GET /v1/payment_intents/{transactionId}` 在平台帳號下查付款。Charge 提供後續使用的 `ApplicationFee`、`Transfer` 和 `id`。
2. 需要退手續費時，使用 `charge.ApplicationFee` 在平台帳號下建立 Fee Refund。
3. 用 `POST /v1/transfers/{transferId}/reversals` 對 `charge.Transfer` 撤銷本次退款金額，由子帳號收回平台。
4. 用 `POST /v1/refunds` 在平台帳號下對 `charge.id` 退給持卡人。

### DestinationCharge 的轉帳撤銷與退款金額範例

若平台要退持卡人 HKD 100，外掛撤銷的轉帳金額也是 HKD 100。若 ERP 還指定退 HKD 3 的 Application Fee，會先完成第 2 步的 Fee Refund，再執行第 3、4 步。

</section>

<!-- endtab -->

<!-- tab Application Fee 退款規則 -->

<section class="sr-section" id="srf-7">

<h2>Application Fee 退款規則</h2>

<div class="sr-graph" role="img" aria-label="外掛同時檢查手續費退款旗標與金額，再決定是否呼叫 Stripe Fee Refund。">

```mermaid
flowchart TD
    A["ERP 傳入退費旗標與金額"] --> B{"要退且金額大於 0？"}
    B -->|是| C["平台退手續費"]
    B -->|否| D["接續退款流程"]
    C -->|Stripe 接受| D
    C -->|Stripe API 回傳錯誤| E["外掛回傳 RefundFailed"]
```

</div>

### `StripePayChannelService` 計算本次 Application Fee 退款金額

| 情境 | `StripePayChannelService` 的計算或判斷 |
| --- | --- |
| 一般退款 | 用 `RefundRequest_Amount` 乘以銷售子單 `SalesOrderSlave_SCMSalesFeeRate`，四捨五入至小數點後兩位。金額或費率為 0 時回傳 0。其他情況若計算結果不大於 0，回傳 0.01。 |
| 退貨子單有未作廢補收單 | 檢查「退款額＋補收額」等於銷售子單總支付額，再以總支付額的手續費減掉補收額的手續費。 |

### ERP 依退款來源決定 Application Fee 退款旗標

一般退款會開啟旗標。若來源是 `SalesOrderFee`，銷售子單日期自 2020-07-01 起，或商店列於 `Charge.SalesOrderFee.Shop`，才開啟旗標。

### `StripePlugin` 何時呼叫 Stripe Fee Refund API

Stripe 外掛在兩項條件都成立時送出手續費退款。

- `is_refund_application_fee` 為 `true`。
- `application_fee_amount` 大於 0。

外掛用平台帳號以 `charge.ApplicationFee` 呼叫 `POST /v1/application_fees/{applicationFeeId}/refunds`。例如 ERP 指定退 HKD 7.50，請求會帶 `amount=750`。Stripe 檢查該筆 Fee 的剩餘可退額，並將款項退給原先被收費的帳號。 [Stripe Application Fee Refund API](https://docs.stripe.com/api/fee_refunds/create)

任一條件不成立時，外掛跳過 Fee Refund 並接續退款流程。最終送給持卡人的 `POST /v1/refunds` 固定帶 `refund_application_fee=false`。手續費退款金額由前面的 Fee Refund API 控制。

</section>

<!-- endtab -->

<!-- tab 持卡人退款請求與 ERP 回寫 -->

<section class="sr-section" id="srf-4">

<h2>持卡人退款請求與 ERP 回寫</h2>

<div class="sr-graph" role="img" aria-label="外掛建立 Stripe 退款，ERP 依外掛回傳的結果更新退款單。">

```mermaid
flowchart TD
    A["前面的適用步驟已正常返回"] --> B["StripePlugin 送出 POST /v1/refunds"]
    B -->|取得退款物件| C["外掛回傳 Success 與 Stripe 退款 ID"]
    C --> D["ERP 回寫 RefundRequest 為 Finish"]
    B -->|Stripe API 例外| E["外掛回傳 RefundFailed 與錯誤訊息"]
    E --> F["ERP 回寫 RefundRequestFail"]
```

</div>

### `POST /v1/refunds` 帶哪些欄位

外掛用表單編碼送出以下欄位。`DirectCharge` 加上 `Stripe-Account`，`DestinationCharge` 用平台帳號。

| 欄位 | 值 |
| --- | --- |
| `charge` | 第 1 步回傳的 `charge.id`。 |
| `amount` | `AmountConvert(request.Amount)` 的結果。 |
| `refund_application_fee` | 固定為 `false`。 |
| `metadata[request_id]` | PaymentMiddleware 請求的 `RequestId`，用於關聯請求。 |

### ERP 依 `StripePlugin` 回傳結果更新 `RefundRequest`

| 外掛遇到的結果 | `ReturnCode` 與後續處理 |
| --- | --- |
| `CreateRefundsAsync` 正常回傳退款物件 | `0000`（`Success`）。外掛回傳 `response.id`，ERP 將 `RefundRequest` 更新為 `Finish` 並記錄退款 ID。 |
| `ApiException` 或 `ArgumentNullException` | `4000`（`RefundFailed`）。ERP 將退款單更新為 `RefundRequestFail` 並記錄回應訊息。Stripe API 例外可能發生在任何一步。 |
| 其他例外 | 記錄後往上拋。若 `charges.data` 是空集合或含多筆，`.Single()` 會拋 `InvalidOperationException`，走這條路徑。 |

### 用 Stripe 退款 ID 查退款物件的 `status`

Stripe 退款物件的 `status` 表示 Stripe 端的處理進度，也可能是 `pending`。這個版本的外掛以 API 正常返回及 `response.id` 建立 `Success` 回應。要確認 Stripe 端結果，可用 ERP 記下的退款 ID 查退款物件。 [Stripe Refund 物件](https://docs.stripe.com/api/refunds/object)

</section>

<!-- endtab -->

<!-- tab DestinationCharge 案例 -->

<section class="sr-section" id="srf-8">

<h2>DestinationCharge 案例的金額與可能路徑</h2>

<div class="sr-graph" role="img" aria-label="案例紀錄中的付款方式與金額可對照 ERP 計算，是否退手續費仍取決於請求旗標。">

```mermaid
flowchart TD
    A["紀錄中的 DestinationCharge 與退款金額"] --> B["可確認 ERP 有計算出手續費"]
    B --> C{"請求旗標是否開啟退手續費？"}
    C -->|開啟| D["依實作會先送 Fee Refund"]
    C -->|關閉| E["依實作接續 Transfer Reversal"]
    D -->|正常返回後| E
    E -->|正常返回後| F["送出持卡人退款請求"]
```

</div>

### 退款 Job 紀錄可核對退款額與 Application Fee 計算結果

| 退款 Job 的紀錄 | 值 |
| --- | --- |
| 付款方式與流向 | `CreditCardOnce_Stripe`、`DestinationCharge` |
| 退款額 | `4,203.72` |
| 手續費率 | `0.050` |
| 手續費金額 | `210.19` |

以退款額乘上費率得 `210.186`，依 ERP 規則四捨五入為 `210.19`，與紀錄一致。

### 依 Application Fee 退款旗標推演 Stripe API 路徑

兩條路徑都是依外掛實作推演，並假設各步正常返回。

- **旗標開啟**。查 PaymentIntent，退 Application Fee，再撤銷 Transfer，最後送出持卡人退款。
- **旗標關閉**。查 PaymentIntent 後直接撤銷 Transfer，再送出持卡人退款。

### 比對 ERP、PaymentMiddleware 與 Stripe 確認退款結果

| 查什麼 | 到哪裡看 |
| --- | --- |
| 原付款及訂單群組 | 用 `TradesOrderGroupId` 找原付款資料與 `OrderSlaveFlow`，確認 `PayType` 及交易識別。 |
| ERP 的退款結果 | 用 `RefundRequestIds` 找退款單，查狀態、交易序號及回應訊息。 |
| 實際完成到哪個 Stripe API | 對照同一次請求的 PaymentMiddleware 紀錄，以及 Stripe 的 Fee Refund、Transfer Reversal 與 Refund 物件。 |

</section>

<!-- endtab -->

<!-- tab 手續費退款異常案例 -->

<section class="sr-section" id="srf-10">

<h2>異常案例：手續費已退，退款流程中斷</h2>

<div class="sr-graph" role="img" aria-label="第一次手續費已退後撤銷轉帳失敗，重跑再退手續費時超出剩餘可退額。">

```mermaid
flowchart TD
    A["第一輪 Application Fee 已退"] --> B["Transfer Reversal 遇到權限錯誤"]
    B --> C["該輪未送持卡人退款"]
    C -->|案例後續重新執行| D["再次送出 Fee Refund"]
    D --> E["Stripe 拒絕 8.96 大於剩餘可退 7.36"]
```

</div>

### 首輪停在 Transfer Reversal，重跑停在 Fee Refund

| 執行紀錄 | 結果 |
| --- | --- |
| 第一輪約 13:02 | 案例記載查到 PaymentIntent，Application Fee 退款已成功。後續 Transfer Reversal 遇到 API Key 權限問題，持卡人退款還沒送出。 |
| 重新執行 | 外掛再次呼叫 Fee Refund API。告警記錄 Stripe 回傳 HTTP 400 與 `invalid_request_error`，因為請求退 `8.96`，該筆 Fee 當時只剩 `7.36` 可退。這一輪停在 Fee Refund。 |

Stripe 回應中的 `7.36` 是重跑當下的**剩餘可退額**。

### 比對 Stripe 操作紀錄，確認要補做的退款步驟

1. 依 Fee ID、Transfer ID 和 Charge ID 比對三類 Stripe 操作紀錄，找出已完成的操作。
2. 確認尚未完成的操作，再決定要補做哪些步驟。

這個案例人工補做 Transfer Reversal 和持卡人退款後，退款狀態恢復正常。

### Stripe 外掛續跑提案（依紀錄接續未完成的退款步驟）

現行外掛依序發出寫入請求，後一步失敗時，先前成功的 Stripe 操作仍然有效。可為每個寫入步驟保留執行結果與獨立的冪等鍵，讓系統根據紀錄接續尚未完成的操作。 [Stripe 冪等請求](https://docs.stripe.com/api/idempotent_requests)

</section>

<!-- endtab -->

{% endtabs %}
