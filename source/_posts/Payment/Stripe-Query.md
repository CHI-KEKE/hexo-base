---
title: Stripe-Query
date: 2026-07-26 08:45:00
description: Stripe QueryPayment 的查詢鏈路、帳戶範圍與狀態判斷。
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/account.png
cover: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/account.png
toc:
toc_number:
comments:
tags:
---

{% tabs Stripe-Query %}

<!-- tab 全貌 -->
<style>
.stripe-query-article .sq-lead{font-size:1.06em;color:#364157;margin:1.1em 0 1.5em}.stripe-query-article table{display:block;overflow-x:auto;width:100%;border-collapse:collapse;margin:1.2em 0}.stripe-query-article table th,.stripe-query-article table td{padding:.7em .8em;border:1px solid #dce3ed;vertical-align:top;min-width:7em}.stripe-query-article table th{background:#f1f5fb;color:#23344e}.stripe-query-article table tr:nth-child(even){background:#fafbfd}.stripe-query-article .sq-path{display:flex;flex-wrap:wrap;align-items:center;gap:.45em;margin:.7em 0 1.5em;padding:.7em .9em;border-left:3px solid #6475c6;background:#f5f7fc;line-height:1.7}.stripe-query-article .sq-path span{white-space:normal}.stripe-query-article .sq-path b{color:#5062aa}.stripe-query-article h3{margin-top:1.8em}.stripe-query-article .sq-good{color:#176949;font-weight:700}.stripe-query-article .sq-wait{color:#986111;font-weight:700}.stripe-query-article .sq-fail{color:#a13c42;font-weight:700}
</style>
<div class="stripe-query-article">

{% mermaid %}
sequenceDiagram
    participant U as 上游系統
    participant M as PaymentMiddleware
    participant S as Stripe
    U->>M: QueryPayment／PaymentIntent ID pi_...
    M->>S: GET /v1/payment_intents/{id}
    S-->>M: PaymentIntent.status 或 API 錯誤
    M-->>U: ReturnCode、ReturnMessage、ExtendInfo
{% endmermaid %}

<p class="sq-lead">3D 驗證結束後，或需要補查付款時，上游用 Pay 取得的 <code>pi_...</code> 查 Stripe 目前記錄的狀態。</p>

| 使用時機 | 要確認的事 |
|:---|:---|
| 3D 驗證之後 | 付款已成功、被拒，還是仍在等待。 |
| 付款後補查 | Stripe 目前記錄的付款結果。 |
| 等待期間再查 | 同一個 `pi_...` 的狀態是否改變。 |

這是一次查詢請求，後續若要再次查詢，需由上游再次呼叫。

</div>
<!-- endtab -->

<!-- tab 請求與回應 -->
<div class="stripe-query-article">

{% mermaid %}
flowchart LR
    A["上游請求<br/>request_id、transaction_id、extend_info"] --> B["POST QueryPayment<br/>CreditCardOnce_Stripe"]
    B --> C["StripePlugin<br/>依 flow 選帳戶並查 pi_..."]
    C --> D["回應<br/>return_code、transaction_id、extend_info"]
    style A fill:#F5A623,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#4A90D9,color:#fff
    style D fill:#5BA85B,color:#fff
{% endmermaid %}

### 從哪裡呼叫

入口是 `POST /api/v1/QueryPayment/{payMethod}_{payChannel}`。信用卡一次付清使用 `CreditCardOnce_Stripe`；Apple Pay、Google Pay 使用各自的 `payMethod`。

### 請求帶哪些資料

| 欄位 | 在這支查詢中的用途 |
|:---|:---|
| `request_id` | 回應會帶回同一個值，供上游對照請求。 |
| `transaction_id` | 要查的 `PaymentIntent ID`，例如 `pi_123`。 |
| `extend_info.payment_flow` | `DirectCharge` 查子帳戶；`DestinationCharge` 查平台帳戶。 |
| `extend_info.stripe_account` | `DirectCharge` 時作為 `Stripe-Account` Header。 |

```json
{
  "request_id": "query-001",
  "transaction_id": "pi_123",
  "extend_info": {
    "payment_flow": "DirectCharge",
    "stripe_account": "acct_123"
  }
}
```

### 回應怎麼讀

{% mermaid %}
flowchart LR
    S["Stripe 狀態"] --> R["return_code<br/>付款查詢結果"]
    S --> M["return_message<br/>狀態或錯誤文字"]
    S --> E["extend_info<br/>成功時的 ID 或拒付細節"]
    style S fill:#4A90D9,color:#fff
    style R fill:#5BA85B,color:#fff
    style M fill:#555555,color:#fff
    style E fill:#7B68EE,color:#fff
{% endmermaid %}

例如 `pi_123` 付款成功時：

```json
{
  "request_id": "query-001",
  "return_code": "0000",
  "return_message": "succeeded",
  "transaction_id": "pi_123",
  "extend_info": {
    "payment_intent_id": "pi_123",
    "charge_id": "ch_123"
  }
}
```

`charge_id` 取自 Stripe 回應的第一筆 `charges.data`；清單空時，值為 `null`。

</div>
<!-- endtab -->

<!-- tab 查詢鏈路 -->
<div class="stripe-query-article">

{% mermaid %}
sequenceDiagram
    participant U as 上游系統
    participant C as MiddlewareController
    participant D as PluginDispatcher
    participant P as StripePlugin
    participant S as Stripe API
    U->>C: POST QueryPayment／pi_123、payment_flow
    C->>D: QueryPayment(requestBody, headers, Stripe, payMethod)
    D->>P: QueryPayment(request, payMethod)
    P->>P: DirectCharge 才設定 subAcct
    P->>S: GET /v1/payment_intents/pi_123
    S-->>P: PaymentIntent 或 API 錯誤
    P-->>D: QueryPaymentResponseEntity
    D-->>C: 查詢結果
    C-->>U: HTTP 回應
{% endmermaid %}

Stripe 回傳 PaymentIntent 後，`GetThirdPartyQueryPaymentDetail` 才依 `status` 決定回應碼。

| `payment_flow` | 傳給 Stripe HTTP client 的 `subAcct` | 查詢所在帳戶 |
|:---|:---|:---|
| `DirectCharge` | `extend_info.stripe_account` | 該 Stripe 子帳戶 |
| `DestinationCharge` | `null` | 平台帳戶 |

Stripe API 回傳 4xx 或 5xx 時，`ApiException` 分支回 `2003`。其他例外會記錄錯誤並重新拋出。

</div>
<!-- endtab -->

<!-- tab 狀態怎麼判 -->
<div class="stripe-query-article">

{% mermaid %}
flowchart TD
    A["GET PaymentIntent"] --> B{"Stripe API 有回應？"}
    B -->|ApiException| X["2003<br/>查詢未取得狀態"]
    B -->|其他例外| Y["記錄錯誤並拋出"]
    B -->|取得 PaymentIntent| C{"status"}
    C -->|succeeded| D["0000<br/>付款成功"]
    C -->|requires_payment_method<br/>且有 last_payment_error| E["3000<br/>付款被拒"]
    C -->|requires_action、requires_confirmation<br/>或 requires_payment_method 無錯誤| F["2003<br/>仍在等待"]
    C -->|其餘狀態| G["9001<br/>目前未映射"]
    style A fill:#F5A623,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#5BA85B,color:#fff
    style E fill:#D9534F,color:#fff
    style F fill:#F5A623,color:#fff
    style G fill:#555555,color:#fff
    style X fill:#F5A623,color:#fff
    style Y fill:#D9534F,color:#fff
{% endmermaid %}

| Stripe 回應 | `return_code` | `return_message` | `extend_info` |
|:---|:---:|:---|:---|
| `succeeded` | <span class="sq-good">0000</span> | `succeeded` | `payment_intent_id`、`charge_id`；Apple Pay／Google Pay 另帶卡片資料。 |
| `requires_payment_method` 且有 `last_payment_error` | <span class="sq-fail">3000</span> | `last_payment_error.message` | `status`、錯誤 code、decline code、message、type。 |
| `requires_action`、`requires_confirmation`、`requires_payment_method` 無錯誤 | <span class="sq-wait">2003</span> | 原始 status | `null` |
| `processing`、`requires_capture`、`canceled` 等其他 status | `9001` | 原始 status | `null`；同時記錄 warning。 |
| Stripe API 回 4xx／5xx，進入 `ApiException` | <span class="sq-wait">2003</span> | `status code: {HTTP 狀態碼}, message: {Stripe 錯誤}` | `null`；回應的 `transaction_id` 為空字串。 |
| 其他例外 | — | 例外重新拋出 | 由 Web API 錯誤處理。 |

### 成功時多帶哪些資料

{% mermaid %}
flowchart LR
    P["succeeded 的 PaymentIntent"] --> I["id → payment_intent_id"]
    P --> C["charges.data 第一筆 id → charge_id"]
    C --> W{"payMethod 是 ApplePay／GooglePay？"}
    W -->|是| K["補上卡片 brand、country<br/>exp_month、exp_year、last4"]
    W -->|否| N["只保留兩個 ID"]
    style P fill:#4A90D9,color:#fff
    style I fill:#5BA85B,color:#fff
    style C fill:#5BA85B,color:#fff
    style W fill:#7B68EE,color:#fff
    style K fill:#5BA85B,color:#fff
    style N fill:#555555,color:#fff
{% endmermaid %}

Apple Pay、Google Pay 的卡片欄位取自第一筆 Charge 的 `payment_method_details.card`。

</div>
<!-- endtab -->

<!-- tab 兩種交易 ID -->
<div class="stripe-query-article">

{% mermaid %}
flowchart TD
    P["PaymentIntent<br/>pi_...／付款流程與狀態"] --> C["charges.data<br/>該流程中的 Charge 記錄"]
    P --> Q["QueryPayment<br/>用 pi_... 查狀態"]
    C --> R["成功回應<br/>取第一筆 Charge 的 ch_..."]
    C --> F["Refund<br/>先用 pi_... 查 PaymentIntent<br/>再取 Charge ID 退款"]
    style P fill:#4A90D9,color:#fff
    style C fill:#7B68EE,color:#fff
    style Q fill:#5BA85B,color:#fff
    style R fill:#5BA85B,color:#fff
    style F fill:#F5A623,color:#fff
{% endmermaid %}

呼叫 `QueryPayment` 時，`transaction_id` 放 `pi_...`。查詢成功後，程式從 `charges.data.FirstOrDefault()?.id` 取得 `ch_...`，放進 `extend_info.charge_id`。退款程式則先用 `pi_...` 找 PaymentIntent，再用其中的 Charge ID 退款。

</div>
<!-- endtab -->

<!-- tab 查哪個帳戶 -->
<div class="stripe-query-article">

{% mermaid %}
flowchart LR
    Q["QueryPayment<br/>pi_123"] --> F{"Pay 時的 payment_flow"}
    F -->|DirectCharge| D["Stripe-Account: acct_123"]
    D --> S["子帳戶的 PaymentIntent"]
    F -->|DestinationCharge| P["不帶 Stripe-Account"]
    P --> M["平台帳戶的 PaymentIntent"]
    style Q fill:#F5A623,color:#fff
    style F fill:#7B68EE,color:#fff
    style D fill:#4A90D9,color:#fff
    style P fill:#4A90D9,color:#fff
    style S fill:#5BA85B,color:#fff
    style M fill:#5BA85B,color:#fff
{% endmermaid %}

| Pay 時的 flow | 查詢時帶法 | 結果 |
|:---|:---|:---|
| `DirectCharge` | `payment_flow: DirectCharge`，帶對應的 `stripe_account` | 在子帳戶查到 `pi_...`。 |
| `DestinationCharge` | `payment_flow: DestinationCharge` | 在平台帳戶查到 `pi_...`；傳入的 `stripe_account` 不作查詢 Header。 |
| 帳戶或 flow 帶錯 | 查到另一個帳戶範圍 | Stripe 若回 404，程式進入 `ApiException` 並回 `2003`。 |

</div>
<!-- endtab -->

<!-- tab 收到回應後 -->
<div class="stripe-query-article">

{% mermaid %}
flowchart TD
    A["QueryPayment 回應"] --> B{"return_code"}
    B -->|0000| C["付款成功<br/>保存 pi_... 與 charge_id"]
    B -->|3000| D["付款被拒<br/>查看 last_payment_error"]
    B -->|2003| E{"return_message"}
    E -->|requires_action 等 status| F["Stripe 仍在等待<br/>依上游流程安排下次查詢"]
    E -->|status code: ...| G["查詢 API 失敗<br/>先核對 ID、帳戶與 HTTP 錯誤"]
    B -->|9001| H["目前未映射的 status<br/>查看 return_message 與 warning"]
    style A fill:#F5A623,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#5BA85B,color:#fff
    style D fill:#D9534F,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#F5A623,color:#fff
    style G fill:#D9534F,color:#fff
    style H fill:#555555,color:#fff
{% endmermaid %}

收到 `2003` 時，先看 `return_message`：`requires_action` 等值是 Stripe 回覆的狀態；`status code: ...` 是 Stripe API 查詢失敗。查詢失敗時，回應的 `transaction_id` 是空字串，查帳要用原請求的 `pi_...`。

收到 `9001` 時，具體狀態在 `return_message`，例如 `canceled` 或 `processing`。

</div>
<!-- endtab -->

<!-- tab 八種查詢情境 -->
<div class="stripe-query-article">

{% mermaid %}
flowchart LR
    A["查詢 pi_..."] --> B{"Stripe 查詢結果"}
    B -->|取得 PaymentIntent| C["依 status 分流"]
    C --> D["成功：情境 1、4"]
    C --> E["等待：情境 2"]
    C --> F["拒付：情境 3、5"]
    C --> G["未映射：情境 7"]
    B -->|API 錯誤| H["查詢失敗：情境 6、8"]
    style A fill:#F5A623,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#5BA85B,color:#fff
    style E fill:#F5A623,color:#fff
    style F fill:#D9534F,color:#fff
    style G fill:#555555,color:#fff
    style H fill:#D9534F,color:#fff
{% endmermaid %}

以下用 `pi_123`、`acct_123` 示意。實際的錯誤文字以 Stripe 回覆為準。

### 1．3D 驗證完成，付款成功
<div class="sq-path"><span>Pay：<code>requires_action</code></span><b>→</b><span>完成 3D</span><b>→</b><span>Query：<code>succeeded</code></span><b>→</b><span class="sq-good">0000</span></div>

回應帶 `payment_intent_id`，以及第一筆 Charge 的 `charge_id`。

### 2．3D 還沒完成
<div class="sq-path"><span>Pay：<code>requires_action</code></span><b>→</b><span>Query：仍是 <code>requires_action</code></span><b>→</b><span class="sq-wait">2003</span></div>

回應的 `return_message` 是 `requires_action`，`extend_info` 為 `null`。上游需要補查時，再發一次請求。

### 3．3D 之後付款被拒
<div class="sq-path"><span>完成 3D</span><b>→</b><span>Query：<code>requires_payment_method</code>，有 <code>last_payment_error</code></span><b>→</b><span class="sq-fail">3000</span></div>

若 `last_payment_error.decline_code = insufficient_funds`，回應會帶回錯誤詳情，`return_message` 使用 Stripe 的錯誤文字。

### 4．付款已成功，主動補查
<div class="sq-path"><span>Pay：<code>succeeded</code></span><b>→</b><span>Query：<code>succeeded</code></span><b>→</b><span class="sq-good">0000</span></div>

### 5．卡片遭拒後再查
<div class="sq-path"><span>Stripe 有拒付原因</span><b>→</b><span>Query：<code>requires_payment_method</code>，有 <code>last_payment_error</code></span><b>→</b><span class="sq-fail">3000</span></div>

例如過期卡片，`last_payment_error_decline_code` 可能是 `expired_card`。程式只看 `requires_payment_method` 和 `last_payment_error` 是否存在；decline code 保留在錯誤詳情。

### 6．查錯 PaymentIntent 或帳戶
<div class="sq-path"><span>請求的 pi_...／帳戶不符</span><b>→</b><span>Stripe 回 404</span><b>→</b><span class="sq-wait">2003</span></div>

`ApiException` 分支的 `return_message` 以 `status code: 404, message: ...` 開頭，回應 `transaction_id` 是空字串。核對原請求的 `pi_...`、`payment_flow`、`stripe_account`。

### 7．PaymentIntent 已取消
<div class="sq-path"><span>Stripe 狀態：<code>canceled</code></span><b>→</b><span>未映射的 status 分支</span><b>→</b><span>9001</span></div>

`return_message` 為 `canceled`，`extend_info` 為 `null`；程式會記錄 warning。

### 8．Stripe API 回 5xx
<div class="sq-path"><span>Stripe 回 503 等 HTTP 錯誤</span><b>→</b><span><code>ApiException</code></span><b>→</b><span class="sq-wait">2003</span></div>

`return_message` 以 `status code: 503, message: ...` 開頭，`transaction_id` 為空字串。

</div>
<!-- endtab -->

{% endtabs %}
