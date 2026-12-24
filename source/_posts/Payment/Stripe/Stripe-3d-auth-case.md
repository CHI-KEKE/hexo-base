---
title: Stripe 3D Secure 驗證失敗案例：付款已取消，訂單為何仍待付款
date: 2026-07-21 10:07:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/3d.png
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/3d.png
toc:
toc_number:
comments :

---

{% tabs Stripe-3d-auth-case %}

<!-- tab 架構總覽 -->

<style>
#article-container .auth-graph{margin:0 0 1.4rem;border:1px solid #c6d2e0;border-radius:12px;background:#f7faff;color:#17324f;overflow-x:auto;padding:.75rem;}
#article-container .auth-graph pre.mermaid{display:none!important;}
#article-container .auth-graph>svg{display:block;margin-inline:auto;height:auto;}
#article-container .auth-graph svg .node rect,#article-container .auth-graph svg .node polygon,#article-container .auth-graph svg .node path.label-container{fill:#e7f0fc!important;stroke:#4c698b!important;}
#article-container .auth-graph svg .nodeLabel,#article-container .auth-graph svg .edgeLabel,#article-container .auth-graph svg .edgeLabel p{color:#142f4d!important;}
#article-container .auth-graph svg .edgeLabel :is(div,span,p),#article-container .auth-graph svg .labelBkg{background-color:#f7faff!important;fill:#f7faff!important;}
#article-container .auth-graph svg .flowchart-link{stroke:#3f5a76!important;}
#article-container .auth-graph svg marker path{fill:#3f5a76!important;stroke:#3f5a76!important;}
#article-container .auth-graph svg .nodeLabel p,#article-container .auth-graph svg .edgeLabel p{margin:0!important;}
#article-container .auth-section code{overflow-wrap:anywhere;}
</style>

<section class="auth-section" id="s3d-1">

<h2>架構總覽</h2>

<div class="auth-graph" role="img" aria-label="持卡人進行 3D 驗證，MWeb 透過 PaymentMiddleware 向 Stripe 查詢或取消付款，再寫入 WebStoreDB。">

```mermaid
flowchart TD
    A["持卡人操作銀行驗證"] --> B["MWeb 處理付款結果"]
    B -->|查詢或取消付款| C["PaymentMiddleware"]
    C -->|StripePlugin 呼叫| D["Stripe PaymentIntent"]
    D -.->|Stripe 狀態| C
    C -.->|ReturnCode| B
    B -->|更新付款與訂單進度| E["WebStoreDB"]
```

</div>

| 系統或資料 | 在這起事件中的作用 |
| --- | --- |
| MWeb（WebStore） | `TradesOrderPaymentService.FinishPayment` 查付款結果，依 PaymentMiddleware 的回傳碼選擇結案流程。 |
| PaymentMiddleware（PMW） | `StripePlugin.QueryPayment` 查 Stripe；`StripePlugin.Cancel` 取消 PaymentIntent。查詢與取消各自有回傳邏輯。 |
| Stripe | 透過 `PaymentIntent.status` 表示付款進度。需要 3D Secure 時，持卡人依 Stripe 提供的下一步完成驗證。 [Stripe 3D Secure 驗證流程](https://docs.stripe.com/payments/3d-secure/authentication-flow) |
| WebStoreDB | `TradesOrderThirdPartyPayment` 儲存本地第三方付款狀態，`OrderSlaveFlow` 儲存訂單子單的流程進度。 |
| Redis | 保存 MWeb 結案時要讀取的 `PayProcessContextEntity`。這份上下文和 DB 的付款狀態各自存在。 |

### Stripe 付款已取消，WebStoreDB 付款紀錄仍待付款

案例中的持卡人驗證失敗後，MWeb 透過 PMW 取消 Stripe 付款。Stripe 接受取消，接著 MWeb 寫入本地付款狀態時遇到資料庫交易例外。兩邊因此留下不同結果。

| 觀察位置 | 案例留下的狀態 |
| --- | --- |
| Stripe 的 PaymentIntent | `canceled`。第三方付款已取消。 |
| WebStoreDB 的付款紀錄 | `WaitingToPay`。本地仍把這筆付款列為待付款。 |
| WebStoreDB 的訂單子單 | `WaitingTo3DAuth`。子單仍停在等待 3D 驗證。 |

</section>

<!-- endtab -->

<!-- tab 事件時間軸 -->

<section class="auth-section" id="s3d-2">

<h2>Stripe 3D 驗證失敗與 MWeb 結案中斷的時間軸</h2>

<div class="auth-graph" role="img" aria-label="驗證失敗後 Stripe 取消成功，本地付款資料寫入失敗，重查讀到已取消的狀態。">

```mermaid
flowchart TD
    A["Stripe 等待 3D 驗證"] --> B["Stripe 回報驗證失敗"]
    B --> C["Stripe 取消成功"]
    C --> D["MWeb 寫入本地付款狀態失敗"]
    D --> E["後續重查讀到 canceled"]
```

</div>

### Stripe PaymentIntent 從建立、3D 驗證失敗到取消的紀錄

| 時間 | 紀錄中的事件 |
| --- | --- |
| `01:16:55.049` | 建立 PaymentMethod 與 PaymentIntent。 |
| `01:16:58.780` | 訂單進入待付款，持卡人等待完成 3D Secure。 |
| `01:21:10.334` | 查到 `requires_action`，`amount_received = 0`。 |
| `01:27:37.290` | Stripe 回報 `payment_intent_authentication_failure`。 |
| `01:27:37.350` | Stripe Cancel API 成功。 |
| `01:31:07.879` | 後續查詢讀到 `canceled`。 |

### MWeb 寫入 `TradesOrderThirdPartyPayment` 時交易中斷

事故紀錄中的堆疊顯示，MWeb 的 `CancelTradeOrder` 在寫入 `TradesOrderThirdPartyPayment` 時，Entity Framework 的 `SaveChanges()` 拋出 `TransactionException`。當時資料顯示本地付款仍為 `WaitingToPay`，子單仍為 `WaitingTo3DAuth`。這些紀錄能定位失敗的寫入，SQL 交易失效的底層原因仍待確認。

</section>

<!-- endtab -->

<!-- tab 驗證失敗與取消 -->

<section class="auth-section" id="s3d-4">

<span id="s3d-3"></span>

<h2>MWeb 如何在 3D 驗證失敗後取消 Stripe 付款</h2>

<div class="auth-graph" role="img" aria-label="MWeb 收到付款失敗後，先檢查是否要取消 Stripe 付款，再執行 CancelTradeOrder。">

```mermaid
flowchart TD
    A["Stripe 回報驗證失敗"] -->|查付款| B["PMW 回 Failed 並附錯誤碼"]
    B --> C{"符合 Stripe 取消條件？"}
    C -->|是| D["MWeb 透過 PMW 取消 Stripe 付款"]
    D --> E["MWeb 執行 CancelTradeOrder"]
    C -->|否| E
```

</div>

### PMW 將 Stripe `PaymentIntent` 查詢結果轉成 `ReturnCode`

`StripePlugin.GetThirdPartyQueryPaymentDetail` 讀 `PaymentIntent.status` 和付款錯誤，把 Stripe 查詢結果轉為 MWeb 使用的 `ReturnCode`。

| Stripe 查詢結果 | 本文查核的 PMW 回傳 |
| --- | --- |
| `succeeded` | `0000`（`Success`）。 |
| `requires_payment_method`，且有 `last_payment_error` | `3000`（`Failed`）。`ExtendInfo` 帶 `status` 和 `last_payment_error_code` 等欄位。 |
| `requires_action`、`requires_confirmation`，或沒有錯誤的 `requires_payment_method` | `2003`（`WaitingToPay`）。 |
| `canceled` | 目前沒有專屬的查詢分支，落到 `9001`（`UnhandledException`）。 |

原始事故文稿提到 `9999`。目前核對的常數中，`9999` 是 `UnknownException`，上表的 `9001` 則來自 `canceled` 落入的查詢分支。兩個值各有定義，事故當時實際傳回哪個數字仍需比對原始回應。

### MWeb 何時透過 PMW 取消 Stripe PaymentIntent

MWeb 收到 `Failed` 後，`StripePayChannelService.IsRequiredCancelPaymentRequestOnReturnFailed` 檢查 `ExtendInfo` 裡的兩項欄位。

- `status` 是 `requires_payment_method`。
- `last_payment_error_code` 是 `payment_intent_authentication_failure`。

兩項都成立，`FinishPayment` 才透過 PMW 送出 Stripe Cancel。案例中的 `canceled` 是這次取消後的 PaymentIntent 狀態。 [Stripe PaymentIntent 生命週期](https://docs.stripe.com/payments/paymentintents/lifecycle) · [Stripe 取消 PaymentIntent](https://docs.stripe.com/api/payment_intents/cancel)

### MWeb 透過 `CancelTradeOrder` 更新付款狀態並取消訂單

在這條 `Failed` 路徑，`CancelTradeOrder` 先嘗試將第三方付款狀態寫成 `Fail`。寫入後才繼續取消訂單群組，處理外部購物金、點數、活動配額和符合條件的還券。本案記錄的例外落在付款狀態寫入階段，因此後續查詢仍可能看到本地付款是 `WaitingToPay`。

</section>

<!-- endtab -->

<!-- tab 後續付款重查 -->

<section class="auth-section" id="s3d-5">

<h2>SQL Server Agent、NMQ 與 MWeb 如何重查付款</h2>

<div class="auth-graph" role="img" aria-label="SQL Server Agent 建立 NMQ 重查任務，MWeb 取得 Redis 付款上下文後才向 Stripe 查詢。">

```mermaid
flowchart TD
    A["SQL Server Agent 付款重查排程"] -->|建立任務| B["NMQ ThirdPartyPaymentReCheck"]
    B -->|選取待付款資料| C["MWeb FinishPayment"]
    C --> D{"Redis 有付款上下文？"}
    D -->|有，且仍待付款| E["透過 PMW 查 Stripe"]
    D -->|沒有| F["回報無法取得付款上下文"]
```

</div>

### SQL Server Agent 建立 `ThirdPartyPaymentReCheck` 任務，NMQ 執行

| 角色 | 查核到的行為 |
| --- | --- |
| SQL Server Agent | 以 DB 專案的香港 `WebStoreDB_Routine_ThirdPartyPaymentReCheck_HK` 為例，排程包含 `CreditCardOnce_Stripe`。它呼叫 `csp_GenerateThirdPartyPaymentReCheck` 檢查是否有符合付款方式與時間區間的資料，符合條件才建立 `ThirdPartyPaymentReCheck` 任務。 |
| NMQ `ThirdPartyPaymentReCheck` | `ThirdPartyPaymentReCheckProcess` 依任務選擇 `PaymentMiddlewareReCheckService`。後者讀取該付款方式和區間內的 `WaitingToPay` 記錄，再呼叫 MWeb 的 `PayChannelController.InternalFinishPayment`。 |
| 獨立付款 Worker | 專案裡另有 `TradesOrderPaymentWorker`，會依設定選取 `WaitingToPay` 訂單，呼叫相同的 MWeb 入口。 |

事故堆疊指向 `InternalFinishPayment`。這個入口會以 Worker 模式執行 `FinishPayment`，但單憑堆疊無法區分該次呼叫來自 NMQ 或獨立 Worker。

### MWeb 重查遇到 Stripe `canceled` 或 Redis 缺資料時怎麼處理

| MWeb 重查到哪一步 | 實際行為 |
| --- | --- |
| 付款上下文還在，DB 仍為 `WaitingToPay` | MWeb 查到 Stripe 已是 `canceled`。PMW 回 `9001` 時，MWeb 記錄「訂單將由 Console 進行處理」並回傳處理中，這個分支沒有寫入新的付款狀態或建立下一輪任務。符合條件的資料之後仍可能被其他批次選到。 |
| Redis 找不到 `PayProcessContextEntity` | `GetPayProcessContext` 在查 Stripe 之前就拋出 `GetPayProcessDataProcessorException`。事故紀錄將這個症狀連到快取過期。 |

</section>

<!-- endtab -->

<!-- tab 逾時與人工補處理 -->

<section class="auth-section" id="s3d-6">

<h2>MWeb 付款逾時流程與人工補處理</h2>

<div class="auth-graph" role="img" aria-label="MWeb 依 PMW 回傳碼分流，Expired 進入逾時處理，Worker 的待付款另檢查時間，9001 維持處理中。">

```mermaid
flowchart TD
    A["MWeb 收到 PMW 回傳碼"] -->|Expired| B["進入本地逾時處理"]
    A -->|Worker 查到待付或已授權| C{"超過設定時間？"}
    C -->|是| B
    C -->|否| D["保留目前狀態"]
    A -->|9001| E["回傳訂單處理中"]
```

</div>

### 哪些 PMW 回傳碼會讓 MWeb 進入付款逾時處理

- **`2001`（`Expired`）**。`FinishPayment` 直接呼叫 `DoProcessOnReturnForTimeoutTradesOrder`。這個分支沒有再呼叫 Stripe Cancel。
- **Worker 查到 `WaitingToPay` 或 `Authorized`**。MWeb 先比對該付款方式的逾時設定。超時後，會依付款通道設定決定是否送取消請求，再進入逾時處理。
- **本案重查的 `9001`**。即使從 Worker 入口呼叫，也會走預設分支回傳處理中。重新查詢本身不會讓它進入逾時處理。

### MWeb 處理付款逾時並建取消單，`CancelOrderProcess` 接續補償

1. MWeb 將 `TradesOrderThirdPartyPayment` 更新為 `Timeout`，接著取消外部購物金扣除。
2. `CancelRequestService.CreateCancelRequest` 依訂單子單建立 `WebStoreDB.dbo.CancelRequest`，MWeb 再更新 `OrderSlaveFlow`。
3. 後續 `CancelOrderProcess` 處理補庫存、退點與退券。

### 事故紀錄提出重查付款與追蹤點數、優惠券補償

事故紀錄提出讓 Re-Check 再檢查訂單，並追蹤補還點數、優惠券與轉單。紀錄可支持這是處理方向。個別補償是否完成、實際由哪個入口觸發，需看後續處理紀錄。排查已取消的付款時，先對照 Stripe 付款、WebStoreDB 狀態、取消申請單及已經完成的補償，再決定要補哪些項目。

</section>

<!-- endtab -->

<!-- tab 修正提案 -->

<section class="auth-section" id="s3d-8">

<h2>Stripe 取消狀態與 MWeb 接續結案的修正提案</h2>

<div class="auth-graph" role="img" aria-label="提案由重查辨認 Stripe 已取消，接續本地結案，記錄並補做尚未完成的補償。">

```mermaid
flowchart TD
    A["重查確認 Stripe 已取消"] --> B["提案：回傳可辨識的終態"]
    B --> C["接續本地逾時結案"]
    C --> D["記錄已完成的補償"]
    D --> E["只接續未完成的步驟"]
```

</div>

### 提案一將 Stripe `canceled` 轉成 MWeb 可處理的 `Expired`

可在 `StripePlugin.GetThirdPartyQueryPaymentDetail` 對 `canceled` 回傳 `2001`（`Expired`），並保留原始 Stripe 狀態。依目前 MWeb 分支，這會進入本地逾時處理。這項變更需先確認其他使用同一外掛的呼叫端是否也接受 `Expired`，並確認它們對本地逾時狀態、建單和通知的預期。

### 提案二依付款狀態及補償紀錄續跑本地結案

#### `Fail` 或 `Timeout` 寫入前後的結案接續條件

| 中斷位置 | 後續查詢與接續條件 |
| --- | --- |
| `Fail` 或 `Timeout` 寫入前 | 若本地仍待付款，而且付款上下文仍在，`FinishPayment` 可重新查 Stripe。這是本案記錄所見的方向。 |
| `Fail` 或 `Timeout` 已寫入，後續步驟中斷 | 再次執行 `FinishPayment` 會因付款已非 `WaitingToPay` 而在查 Stripe 前拋出 `NotWaitingToPay`。需要能依資料庫紀錄接手的結案流程。 |

#### 用各步驟的執行紀錄接續建單與補償

| 做法 | 要處理的問題 |
| --- | --- |
| 記錄各步驟的執行結果 | 寫入付款狀態、歸還點數和建取消單各有完成記錄。重跑時讀取記錄並接續未完成的工作。若外部操作完成後、進度寫入前中斷，還需能用原操作識別核對結果。 |
| 讓執行端辨認同一筆操作 | 取消申請依子單核對既有工作，外部購物金、點數與券各用穩定的業務識別。併發時仍需由資料庫唯一性或下游的冪等機制防止重複執行。 |

### 驗證 Stripe 取消終態與本地結案重跑

- 用本案的 `canceled` 加本地 `WaitingToPay` 驗證終態轉換，確認只接續本地處理。
- 分別在付款狀態寫入前後、建立取消申請與執行補償後驗證重跑，觀察是否能接續未完成的工作。
- 驗證 Redis 上下文過期與同一筆工作同時被兩個執行者取到時，是否能用持久化資料判斷並避免重複補償。

這些是待驗證的改善方案。本文的現行流程以查核到的程式碼為準，案例結果以當時的紀錄為準。

</section>

<!-- endtab -->

{% endtabs %}
