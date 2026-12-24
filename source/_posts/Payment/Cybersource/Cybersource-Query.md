---
title: Cybersource-Query
date: 2026-07-03 10:44:00
description: Cybersource 付款回傳與補查如何判斷付款結果。
categories: Payment
top_img: false
cover: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Query/landing.png
tags:
toc:
toc_number:
comments:
---

{% tabs Cybersource-Query %}

<!-- tab 全貌 -->

<style>
@media (max-width: 600px) {
  #cybersource-query .tab-item-content { overflow-x: auto; }
  #cybersource-query .tab-item-content svg { min-width: 460px; }
}
</style>

{% mermaid %}
flowchart TB
    subgraph Entry["兩個入口"]
        C["Cybersource 回傳表單"] --> R["PayChannelReturnPost<br/>→ PayChannelReturn"]
        J["ReCheck / 內部補查"] --> I["InternalFinishPayment"]
    end
    subgraph Web["mweb / WebAPI"]
        R --> M["FinishPayment<br/>extendData 有值"]
        I --> N["FinishPayment<br/>extendData = null"]
    end
    subgraph PMW["Payment Middleware"]
        M --> F["驗簽 → decision"]
        N --> Q["Create Search API"]
    end
    F --> O["ReturnCode"]
    Q --> O
{% endmermaid %}

付款剛結束，前台要知道這筆有沒有付成；稍後要補查，則拿 TG Code 去 Cybersource 找交易。前台驗證付款頁回傳的 form-data，補查使用 Create Search API。搜尋紀錄可能晚一點才出現，所以付款當下先看回傳表單。

同樣呼叫 `QueryPayment`，傳進來的資料不同，走的路也不同。mweb 的 `GetQueryPaymentExtendInfo` 收到 `extendData`，就將表單欄位 URL decode 後送進 PMW；收到 `null`，就放入 `TradesOrderGroupCode`。PMW 的 `CybersourcePlugin.QueryPayment` 看到這個欄位便查交易，否則驗證表單。

| 入口 | 傳入 PMW 的資料 | 判斷依據 |
|:---|:---|:---|
| 付款回傳 | Cybersource form-data | 驗證 `signature`，再讀 `decision` |
| ReCheck／內部補查 | `TradesOrderGroupCode` | 搜尋同一 TG 的交易紀錄 |

<!-- endtab -->

<!-- tab 付款回傳 -->

{% mermaid %}
sequenceDiagram
    participant C as Cybersource
    participant B as 瀏覽器
    participant W as mweb / WebAPI
    participant P as Payment Middleware
    C->>W: POST PayChannelReturnPost<br/>form-data
    W-->>B: 回傳自動送出的 HTML 表單
    B->>W: POST PayChannelReturn<br/>extendData
    W->>P: QueryPayment<br/>URL decode 後的 form-data
    P->>P: 用 ProfileSecret 重算 signature
    P->>P: 依 decision 轉 ReturnCode
    P-->>W: ReturnCode、transaction_id、message
{% endmermaid %}

### 為什麼有兩次轉送

Cybersource 先把表單送到 `PayChannelReturnPost`。`ProcessResponseFormAfterPayment` 從 `req_reference_number` 取出 TG Code，並保留其他表單欄位。接著 `PayChannelReturnPost` 回傳一份會自動提交的 HTML 表單，讓瀏覽器把資料送到 `PayChannelReturn`；付款完成流程從第二跳接手。

### PMW 先驗簽，再看付款結果

表單進到 PMW，第一關是驗簽。`CybersourcePlugin.QueryPayment` 用 `ProfileSecret` 重算簽名，與表單的 `signature` 比對。對不上就拋出 `SecurityException("'signature' is not match")`；對上才讀 `decision`。

| `decision` | `ReturnCode` | 付款結果 |
|:---|:---|:---|
| `ACCEPT` | `1000` Success | 成功 |
| `DECLINE`、`ERROR`、`CANCEL` | `3000` Failed | 失敗 |
| 其他值 | `2003` WaitingToPay | 暫待確認 |

判完付款結果，PMW 也會把表單欄位帶進回應：

- `TransactionId` 取自 `transaction_id`，`ReturnMessage` 取自 `message`。
- `Source` 設為 `FormData`。
- 卡別資訊取自 `card_type_name` 與 `req_payment_method`。

<!-- endtab -->

<!-- tab 補查交易 -->

{% mermaid %}
flowchart TD
    A["InternalFinishPayment / ReCheck<br/>extendData = null"] --> B["mweb 傳 TradesOrderGroupCode"]
    B --> C["PMW POST /tss/v2/searches<br/>依 clientReferenceInformation.code 搜尋"]
    C --> D{"有 transactionSummaries？"}
    D -- "沒有" --> W["2003 WaitingToPay"]
    D -- "有" --> E{"任一筆有 ics_bill<br/>且 reasonCode = 100？"}
    E -- "有" --> S["1000 Success<br/>TransactionId = 該筆 id"]
    E -- "沒有" --> F{"任一筆 reasonCode ≠ 100<br/>且 rFlag = ESYSTEM？"}
    F -- "有" --> X["3000 Failed"]
    F -- "沒有" --> W
{% endmermaid %}

### 補查怎麼找到這筆交易

要補查時，內部入口 `InternalFinishPayment` 以 `isFromWorker=true` 呼叫 `FinishPayment`。這時 `extendData=null`，`GetQueryPaymentExtendInfo` 會放入 TG Code。PMW 接著呼叫 `POST /tss/v2/searches`，用 `clientReferenceInformation.code:{TGCode}` 找這筆訂單的交易。

呼叫 Create Search API 使用 Cybersource REST API 的 HTTP Signature；付款回傳表單則用 Secure Acceptance 的 `ProfileSecret` 驗簽。

### 為什麼先找成功交易

一筆 TG 可能留下不只一筆交易：第一次 3D 驗證失敗，消費者留在 Cybersource 頁面重試，第二筆成功。Create Search 於是同時帶回失敗與成功紀錄。

若只拿第一筆失敗紀錄替整筆訂單下結論，就會把這筆已成功的付款抹黑成失敗。`ConvertToQueryPaymentResponse` 先從所有紀錄找 `ics_bill` 且 `reasonCode=100` 的成功交易；找不到，才查是否有 `rFlag=ESYSTEM` 的失敗交易。

| 搜尋結果 | 目前程式回傳 |
|:---|:---|
| 沒有 `transactionSummaries` | `2003`，訊息為 `there is no transaction` |
| 任一筆符合成功條件 | `1000`，`TransactionId` 為該筆 `id` |
| 沒有成功，且任一筆 `rFlag=ESYSTEM` | `3000`，訊息串接 application 錯誤 |
| 其餘結果 | `2003` |

以 TG `TG260703K00025` 的補查紀錄為例：Create Search 回了 HTTP 201，但 `count=0`、`totalCount=0`，也沒有 `_embedded`，因此這次查詢得到 `2003`。這筆紀錄能確定的是**當時搜尋結果為空**；付款最終狀態要看後續紀錄。

<!-- endtab -->

<!-- tab 回應欄位 -->

{% mermaid %}
flowchart LR
    F["付款回傳表單"] --> FT["transaction_id<br/>Source = FormData<br/>card_type_name / req_payment_method"]
    Q["Create Search 結果"] --> QT["成功：transactionSummaries[].id<br/>Source = Query<br/>paymentType.type / method"]
    Q --> QW["待付款：TransactionId 空字串<br/>Source 未設定"]
    Q --> QF["失敗：TransactionId 空字串<br/>Source = Query"]
{% endmermaid %}

同樣是查付款，兩條路徑填進回應的資料並不一樣。`QueryPaymentResponseExtendInfo` 會標出資料來源，也會帶上各自取得的卡別欄位。

| 欄位 | 付款回傳 | Create Search |
|:---|:---|:---|
| `TransactionId` | form-data 的 `transaction_id` | 成功時取 `transactionSummaries[].id`；其他結果為空字串 |
| `Source` | `FormData` | 成功、失敗為 `Query`；待付款未設定 |
| `card_type_name`、`req_payment_method` | form-data 欄位 | 空值 |
| `paymentInformation_paymentType_type`、`paymentInformation_paymentType_method` | 空值 | 成功、失敗時取搜尋紀錄的付款類型；待付款為空值 |

要追一筆交易 ID，先看 `Source`。付款回傳用表單的 `transaction_id`；搜尋成功用 `transactionSummaries[].id`。

<!-- endtab -->

<!-- tab 待付款與例外 -->

{% mermaid %}
flowchart TD
    A["查詢回傳 2003"] --> B{"資料來自哪條路徑？"}
    B -- "付款回傳" --> C["decision 不在已知值中"]
    B -- "Create Search" --> D["沒有交易紀錄"]
    B -- "Create Search" --> E["有紀錄，但沒有成功<br/>也沒有 ESYSTEM"]
    C --> W["維持 WaitingToPay"]
    D --> W
    E --> W
{% endmermaid %}

### `2003` 可能來自哪裡

回傳表單遇到未知 `decision`，得到 `2003`；Create Search 沒找到交易，也是 `2003`；找到紀錄但沒命中成功與 `ESYSTEM`，還是 `2003`。什麼都 `2003` 的這個精神狀態，我看就是怕被罵。

追查時，先分清結果來自回傳表單還是 Create Search，再看原始 `decision` 或交易搜尋紀錄。

### 付款結果由誰接手

`FinishPayment` 接到結果後，依代碼繼續處理：

- `1000`：更新第三方付款資料，將查到的 `TransactionId` 寫入 `TradesOrderThirdPartyPayment`。
- `3000`：走付款失敗處理。
- worker 查到 `2003`：檢查是否逾時。還沒逾時就保留目前狀態；已逾時則走逾時處理。

再次補查需要上游重新呼叫內部補查入口。

### 追查時先看什麼

| 觀察點 | 程式中的具體行為 |
|:---|:---|
| 搜尋失敗條件 | 目前只將 `rFlag=ESYSTEM` 列為 `3000`，其餘未命中成功的搜尋結果回 `2003`。 |
| 未知 `decision` | 目前回 `2003`；排查時需查看表單原始 `decision` 與該次查詢紀錄。 |
| 沒有搜尋結果 | `Source` 未設定，`ReturnMessage` 為 `there is no transaction`。 |

<!-- endtab -->

{% endtabs %}
