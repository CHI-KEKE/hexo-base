---
title: Stripe-Paytype-Express
date: 2026-07-13 10:07:00
description: Stripe 記住信用卡從結帳頁、付款分流，到保存與再次使用的資料流。
categories: Payment
top_img: false
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/paytype-express.png
toc:
toc_number:
comments :
tags:
---

<style>
@media (max-width: 600px) {
  #stripe_paytypeexpress .mermaid-wrap { overflow-x: auto; }
  #stripe_paytypeexpress .mermaid-wrap > svg {
    min-width: 500px;
    max-width: none !important;
    height: auto !important;
  }
  #stripe_paytypeexpress .tab-item-content.is-sequence-diagram .mermaid-wrap > svg {
    min-width: 760px;
  }
}
</style>

{% tabs Stripe_paytypeExpress %}

<!-- tab 快速結帳全貌 -->

{% mermaid %}
flowchart TD
    UI["會員結帳頁"] --> Shopping["Shopping：顯示已記住的卡"]
    Shopping --> Cart["Cart：送出結帳資料"]
    Cart --> Mweb["mweb：組裝付款資料"]
    Mweb --> PMW["PaymentMiddleware：選付款方式"]
    PMW --> Stripe["Stripe：執行付款"]
    Mweb -->|"讀舊卡／存新卡"| DB[("WebStoreDB.PayTypeExpress")]
{% endmermaid %}

Stripe 信用卡快速結帳 : 記卡設定啟用後，新卡付款會保存下次可用的卡片資料，因此再次結帳時，畫面顯示卡片摘要，付款資料則會由後端取出

| 位置 | 這一段負責什麼 |
|:---|:---|
| Shopping | 從 `PayTypeExpress` 取得預設卡片，把遮罩卡號、到期日和卡別交給結帳頁顯示，並回傳辨識卡片用的 `identity`。 |
| Cart | 接收結帳請求，將 `identity` 放進送往 mweb 的付款 context。 |
| mweb | 用 `identity` 找回 `customer_id`、`payment_method`，或用這次輸入的新卡資料組請求。 |
| PaymentMiddleware | 依請求欄位選一般付款、記住新卡或使用舊卡。 |
| Stripe | 建立 PaymentMethod／PaymentIntent；記卡時還會建立或使用 Customer。 |

<!-- endtab -->

<!-- tab 結帳資料交接 -->

{% mermaid %}
sequenceDiagram
    participant UI as 結帳頁
    participant Shop as Shopping
    participant Cart as Cart
    participant MW as mweb
    participant DB as PayTypeExpress
    UI->>Shop: 開啟結帳頁
    Shop->>DB: 取預設卡片
    DB-->>Shop: 遮罩摘要與 identity
    Shop-->>UI: 顯示卡片
    UI->>Cart: 送出所選卡片的 identity
    Cart->>MW: 付款 context 帶 identity
    MW->>DB: 用 identity 取 Info
    DB-->>MW: customer_id、payment_method
{% endmermaid %}

### 結帳頁取得哪些已記住的卡片資訊

Shopping 的 `PayTypeExpressProcessor` 取得會員在這間商店、這種付款方式下的預設卡片，回傳遮罩卡號、到期日、卡別與 `identity`。結帳頁顯示卡片摘要供會員辨認；`identity` 留待送出付款時辨識所選卡片。

### 選卡後，`identity` 如何進入 mweb

Cart 收到結帳請求中的 `Identity` 後，`GetPayDataProcessor.AssignPaymentMiddlewareCreditCardInfo` 將它寫入 `payProcessContext.ThirdPartyPaymentInfo.ExtendInfo["identity"]`。`CheckOutService` 接著呼叫 mweb 的 `tradesOrderLite/CompleteForNewCartV2`。

mweb 的 `ArrangePayTypeExpressInfoProcessor` 以會員、商店、付款方式和 `identity` 查 `PayTypeExpress`，再從 `Info` 取得 Stripe 的 `customer_id`、`payment_method`，放入 `paytype_express_info`。`StripePayChannelService.GetPayExtendInfo` 接著將這兩個值放進送給 PaymentMiddleware 的付款請求。

<!-- endtab -->

<!-- tab Stripe 付款分流 -->

{% mermaid %}
flowchart TD
    Start["StripePlugin.Pay"] --> Wallet{"Apple Pay／Google Pay？"}
    Wallet -->|是| Mobile["行動錢包流程"]
    Wallet -->|否| Saved{"payment_method 與 customer_id 都有值？"}
    Saved -->|是| Old["使用已記住的卡"]
    Saved -->|否| Remember{"is_reuse_payment_method = true？"}
    Remember -->|是| New["付款並記住新卡"]
    Remember -->|否| Once["一般信用卡付款"]
{% endmermaid %}

`StripePlugin.Pay` 先將行動錢包分流。信用卡則依 `customer_id`、`payment_method` 與 `is_reuse_payment_method` 選擇下面三種處理方式。

| 請求狀態 | PaymentMiddleware 執行 | 主要動作 |
|:---|:---|:---|
| 有 `payment_method` 與 `customer_id` | `ReusePaymentMethodPaymentIntentProcess` | 核對 Customer 後，用已保存的 PaymentMethod 建立 PaymentIntent。 |
| 沒有上述兩個值，且 `is_reuse_payment_method = true` | `RememberPaymentMethodProcess` | 以新卡建立 PaymentMethod、付款，再依付款狀態綁定 Customer。 |
| 其餘一般信用卡請求 | `strategy.Pay(request)` | 以這次輸入的卡片付款。 |

### mweb 怎麼設定 `is_reuse_payment_method`

mweb 在 `RememberCreditCardNo = true` 或購物車包含定期購商品時，將 `is_reuse_payment_method` 設為 true。定期購自動成單則從已保存的 `RegularOrderCheckoutInfo` 取得 `customer_id` 與 `payment_method`。

<!-- endtab -->

<!-- tab 新卡付款與保存 -->

{% mermaid %}
flowchart TD
    New["這次輸入新卡，啟用記卡"] --> Search["PMW 查會員 Stripe Customer"]
    Search --> Method["建立 PaymentMethod"]
    Method --> Intent["建立 PaymentIntent：setup_future_usage = off_session"]
    Intent --> Status{"status 是 succeeded 或 requires_action？"}
    Status -->|是| Count{"找到幾筆 Customer？"}
    Count -->|0| Create["建立 Customer 並綁卡"]
    Count -->|1| Attach["將卡片綁到既有 Customer"]
    Count -->|其他| Log["記錄異常"]
    Create --> Response["回傳 customer_id、payment_method"]
    Attach --> Response
    Status -->|其他狀態| End["依付款結果回傳"]
{% endmermaid %}

`RememberPaymentMethodProcess` 以新卡建立 PaymentMethod，再建立 `setup_future_usage=off_session` 的 PaymentIntent。

PaymentIntent 狀態為 `succeeded` 或 `requires_action` 時，程式會查詢會員的 Stripe Customer：沒有紀錄就建立 Customer 並綁卡；找到一筆就綁到既有 Customer；找到多筆則記錄異常。

### 新卡付款後，Stripe 資料怎麼存進 `PayTypeExpress`

{% mermaid %}
flowchart TD
    PMW["PMW 回傳 customer_id、payment_method"] --> Context["mweb 暫存於付款 context"]
    Context --> After["AfterOrderProcessor 更新快速結帳資料"]
    After --> Identity["依商店、會員、卡片資料算 identity"]
    Identity --> DB[("WebStoreDB.PayTypeExpress")]
    After --> Info["保存遮罩摘要與 Stripe 欄位"]
    Info --> DB
{% endmermaid %}

新卡付款取得的 `customer_id`、`payment_method`，先由 `StripePayChannelService.ChangeExtendInfoAfterPaymentResult` 放入這次付款的 context。後續 `AfterOrderProcessor.UpdatePayTypeExpressData` 在 `RememberCreditCardNo = true`，且來源與資料符合條件時，建立或更新 `PayTypeExpress`，並清除該會員的快速結帳快取。

對 Stripe 信用卡，`GetPayTypeExpressIdentity` 將 `ShopId`、`MemberId`、這次卡號與到期日串接後做 SHA256，產生辨識卡片用的 `Identity`。`Info` 保存顯示摘要，以及後續付款要用的 Stripe 欄位。若會員已有另一張預設卡，更新時也會切換 `IsDefault`。

<!-- endtab -->

<!-- tab 已記住的卡再付款 -->

{% mermaid %}
flowchart TD
    Pick["會員選擇已記住的卡"] --> Identity["identity 進入 mweb"]
    Identity --> Info["從 PayTypeExpress.Info 取出 customer_id、payment_method"]
    Info --> Request["GetPayExtendInfo 組送往 PMW 的請求"]
    Request --> Search["StripePlugin 搜尋此會員的 Customer"]
    Search --> Check{"customer_id 在搜尋結果中？"}
    Check -->|是| Intent["用已保存的 PaymentMethod 建立 PaymentIntent"]
    Check -->|否| Reject["Illegal Customer"]
{% endmermaid %}

mweb 從 `PayTypeExpress.Info` 取出 `customer_id` 與 `payment_method`，交給 PaymentMiddleware。`ReusePaymentMethodPaymentIntentProcess` 先核對 `customer_id` 是否屬於本次搜尋到的會員 Customer。核對通過後，才用保存的 `payment_method` 建立 PaymentIntent；核對失敗則拋出 `Illegal Customer`。

### 快速結帳資料缺漏時，mweb 如何處理

{% mermaid %}
flowchart TD
    Input["mweb 取得付款 context"] --> HasInfo{"ThirdPartyPaymentInfo.ExtendInfo 有值？"}
    HasInfo -->|空值| Fresh["以本次卡片資料組一般付款請求"]
    HasInfo -->|有值| Token{"有 paytype_express_info，且含兩個 Stripe 欄位？"}
    Token -->|是| Reuse["組舊卡付款請求"]
    Token -->|否| Error["IncorrectPayTypeExpress"]
{% endmermaid %}

`GetPayExtendInfo` 依 `ExtendInfo` 的內容處理：

- `ExtendInfo` 為 `null`：以這次輸入的卡片資料組付款請求。
- `ExtendInfo` 已有值，卻缺少 `paytype_express_info` 或其中任一 Stripe 欄位：拋出 `IncorrectPayTypeExpress`。

若傳入的 `identity` 找不到相符的 `PayTypeExpress` 記錄，`ArrangePayTypeExpressInfoProcessor` 也會失敗。

<!-- endtab -->

<!-- tab 記卡資料欄位 -->

{% mermaid %}
flowchart TD
    Row[("WebStoreDB.PayTypeExpress")] --> Scope["依商店、會員、付款方式與供應商查詢"]
    Scope --> Pick["以 IsDefault 或 Identity 選定卡片"]
    Pick --> Info["讀取 Info JSON"]
    Info --> Display["遮罩摘要供結帳頁顯示"]
    Info --> Stripe["Stripe 欄位供 mweb 付款"]
{% endmermaid %}

查詢 `PayTypeExpress` 時，先以商店、會員、付款方式和供應商限定範圍，再用 `IsDefault` 或 `Identity` 選定卡片。選到的 `Info` 包含畫面摘要與 Stripe 後續付款所需的欄位。

| 欄位 | 用途 |
|:---|:---|
| `PayTypeExpress_ShopId`、`PayTypeExpress_MemberId` | 對應商店與會員。 |
| `PayTypeExpress_PayProfileType`、`PayTypeExpress_PaymentServiceProvider` | 對應付款方式與供應商。 |
| `PayTypeExpress_Identity` | 從同一會員的卡片記錄找出所選卡片。 |
| `PayTypeExpress_IsDefault` | 決定結帳頁預先顯示哪張卡。 |
| `PayTypeExpress_Info` | JSON；外層有遮罩卡號、到期日、卡別，`ExtendInfo` 有 Stripe `customer_id`、`payment_method` 與 `country`。 |

<!-- endtab -->

{% endtabs %}

<script>
(function () {
  const tabs = document.getElementById('stripe_paytypeexpress');
  if (!tabs) return;

  tabs.querySelectorAll('.tab-item-content').forEach(panel => {
    if (panel.querySelector('.mermaid-src')?.textContent.trimStart().startsWith('sequenceDiagram')) {
      panel.classList.add('is-sequence-diagram');
    }
  });

  function focusDiagram() {
    tabs.querySelectorAll('.mermaid-wrap').forEach(wrap => {
      const svg = wrap.nextElementSibling;
      if (svg?.tagName.toLowerCase() === 'svg') wrap.appendChild(svg);
    });
    if (window.innerWidth > 600) return;
    const panel = tabs.querySelector('.tab-item-content.active');
    if (!panel) return;
    panel.querySelectorAll('.mermaid-wrap').forEach(diagram => {
      const source = diagram.querySelector('.mermaid-src')?.textContent.trimStart() || '';
      diagram.scrollLeft = source.startsWith('sequenceDiagram')
        ? 0
        : (diagram.scrollWidth - diagram.clientWidth) / 2;
    });
  }

  tabs.querySelector('.nav-tabs')?.addEventListener('click', () => requestAnimationFrame(focusDiagram));
  new MutationObserver(() => requestAnimationFrame(focusDiagram)).observe(tabs, {
    childList: true,
    subtree: true,
    attributes: true,
    attributeFilter: ['class']
  });
  window.addEventListener('resize', focusDiagram);
  requestAnimationFrame(focusDiagram);
})();
</script>
