---
title: Stripe-Account
date: 2026-07-13 10:07:00
description: 91APP 如何依 Stripe 帳戶類型選擇金鑰、付款流程，以及切換後如何處理舊交易。
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/account.png
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/account.png
toc:
toc_number:
comments :
tags:
---

<style>
@media (max-width: 600px) {
  #stripe_account .tab-item-content { overflow-x: auto; }
  #stripe_account .tab-item-content > svg {
    min-width: 760px;
    max-width: none !important;
    height: auto !important;
  }
}
</style>

{% tabs Stripe_account %}

<!-- tab 全貌 -->

{% mermaid %}
flowchart TD
    Shop["商店結帳"] --> Mweb["mweb 讀取商店 Stripe 設定"]
    Mweb --> PMW["PaymentMiddleware 選付款策略"]
    PMW -->|Standard / DirectCharge| Direct["在商店 Connected Account 建立付款"]
    PMW -->|Custom / DestinationCharge| Dest["在平台帳戶建立付款"]
    Dest -->|transfer_data.destination| Acct["轉給商店 Connected Account"]
    style Shop fill:#F5A623,color:#fff
    style Mweb fill:#7B68EE,color:#fff
    style PMW fill:#7B68EE,color:#fff
    style Direct fill:#5BA85B,color:#fff
    style Dest fill:#4A90D9,color:#fff
    style Acct fill:#5BA85B,color:#fff
{% endmermaid %}

91APP 在 Stripe 有平台帳戶，商店則有自己的 Connected Account，識別碼為 `acct_...`。結帳時，商店設定決定使用哪個帳戶建立付款；mweb 把選好的 `payment_flow` 與 `stripe_account` 交給 PaymentMiddleware。

| 商店設定 | PaymentMiddleware 使用的流程 | PaymentIntent 建在哪裡 | 商店怎麼取得款項 |
|:---|:---|:---|:---|
| Standard 系列 | `DirectCharge` | 商店 Connected Account | 付款直接記在商店帳戶。 |
| Custom 系列 | `DestinationCharge` | 91APP 平台帳戶 | Stripe 依 `transfer_data[destination]` 將款項轉給商店帳戶。 |

Standard 商店自行管理 Stripe 帳戶與費率；Custom 帳戶由平台流程管理，費率由平台設定。這裡的「帳戶類型」決定結帳怎麼走；`pk_...`、`sk_...` 的選擇在「金鑰」分頁說明。[Stripe 的 Direct charge](https://docs.stripe.com/connect/direct-charges) 與 [Destination charge](https://docs.stripe.com/connect/destination-charges) 分別對應圖中的兩條路徑。

<!-- endtab -->

<!-- tab 設定與切換 -->

{% mermaid %}
flowchart TD
    DB["WebStoreDB.ShopDefault 的 Stripe 設定"] --> Load["GetShopStripeSetting(shopId)"]
    Load --> Runtime["StripeSettingsEntity 判定執行時帳戶類型"]
    Runtime --> Flow["GetStripePaymentFlow()"]
    Runtime --> Acct["GetSubAccount()"]
    Flow --> Pay["mweb 送出 Pay"]
    Acct --> Pay
    style DB fill:#4A90D9,color:#fff
    style Load fill:#7B68EE,color:#fff
    style Runtime fill:#7B68EE,color:#fff
    style Flow fill:#5BA85B,color:#fff
    style Acct fill:#5BA85B,color:#fff
    style Pay fill:#F5A623,color:#fff
{% endmermaid %}

`GetShopStripeSetting` 依 `ShopId` 讀取 `ShopDefault` 中的 Stripe 設定，組成 `StripeSettingsEntity`。付款需要的兩個結果是流程和子帳戶：

| `ShopDefault` Key | 用在什麼地方 |
|:---|:---|
| `StripeAccountType` | 結帳時判斷 Standard／Custom，並選擇對應的金鑰。 |
| `EnableCustomDate` | 控制 Custom 設定從哪一天開始用於結帳。 |
| `StripeSubAccount` | Standard 的 `acct_...`。 |
| `StripeCustomSubAccount` | Custom 正式模式的 `acct_...`。 |
| `StripeCustomTestSubAccount` | Custom 測試模式的 `acct_...`。 |
| `StripeAccountSettingType` | SMS／OSM 設定畫面判斷要顯示哪種欄位、檢查哪個帳戶；這是另一個設定維度。 |

程式支援 `Standard`、`StandardUAT`、`Custom`、`CustomTest`、`CustomUAT`、`CustomUATTest` 六種字串。`GetSubAccount()` 在 Standard 系列取 `StripeSubAccount`；Custom 正式模式取 `StripeCustomSubAccount`，Custom 測試模式取 `StripeCustomTestSubAccount`。

### 啟用日期前後，實際用哪個帳戶

{% mermaid %}
flowchart TD
    Set["DB 設為 Custom 系列"] --> Date{"EnableCustomDate 可解析，且日期已到？"}
    Date -->|是| Custom["維持 Custom 系列"]
    Date -->|否| Standard["將 Custom 改成 Standard，再移除 Test"]
    Custom --> Dest["DestinationCharge / Custom 子帳戶"]
    Standard --> Direct["DirectCharge / StripeSubAccount"]
    style Set fill:#4A90D9,color:#fff
    style Date fill:#7B68EE,color:#fff
    style Custom fill:#5BA85B,color:#fff
    style Standard fill:#F5A623,color:#fff
    style Dest fill:#5BA85B,color:#fff
    style Direct fill:#F5A623,color:#fff
{% endmermaid %}

例如資料庫已設 `Custom`，`EnableCustomDate` 設為 2027-01-01：在 2026-12-31 讀到的執行時類型是 `Standard`；2027-01-01 起，新讀取的設定會使用 `Custom`。日期空白、無法解析或尚未到達時，程式也會走 Standard 分支。

| DB 設定 | 啟用日前的執行時類型 |
|:---|:---|
| `Custom` | `Standard` |
| `CustomTest` | `Standard` |
| `CustomUAT` | `StandardUAT` |
| `CustomUATTest` | `StandardUAT` |

這是 `GetRuntimeAccountType()` 對字串依序執行 `Custom → Standard`、移除 `Test` 的結果。`StripeSettingsEntity` 第一次計算後會在該物件內保存執行時類型；舊交易如何沿用原本流程，見「舊交易」分頁。

<!-- endtab -->

<!-- tab 金鑰 -->

{% mermaid %}
flowchart TD
    Type["商店執行時帳戶類型"] --> Pub{"App 用的 Publishable Key"}
    Type --> Sec["mweb 按類型選平台 Secret Key"]
    Pub -->|Standard| ShopKey["ShopSecret：該商店的 pk_..."]
    Pub -->|Custom| PlatformKey["ShopSecret：shopId 0 的共用 pk_..."]
    Sec --> X["X-Secret 傳給 PaymentMiddleware"]
    X --> Stripe["PaymentMiddleware 用該 sk_... 呼叫 Stripe"]
    style Type fill:#4A90D9,color:#fff
    style Pub fill:#7B68EE,color:#fff
    style Sec fill:#7B68EE,color:#fff
    style ShopKey fill:#5BA85B,color:#fff
    style PlatformKey fill:#5BA85B,color:#fff
    style X fill:#F5A623,color:#fff
    style Stripe fill:#5BA85B,color:#fff
{% endmermaid %}

App 與後端用的是兩種金鑰。`MobileAppSettingService.GetStripeStaticSetting` 讀取 App 的 `pk_...`：Standard 系列按商店 `ShopId` 取值；Custom 系列使用 `shopId = 0` 的平台共用值。App 用 [Publishable Key 初始化 Stripe SDK](https://docs.stripe.com/keys)。

mweb 的 `GetStripeApiKey` 按執行時帳戶類型選平台設定中的 Secret Key，放在送往 PaymentMiddleware 的 `X-Secret`。PaymentMiddleware 把它作為 Stripe API 的 Authorization。Standard 的 `sk_...` 也來自平台設定，商店帳戶由 `Stripe-Account: acct_...` 指定。

| 執行時帳戶類型 | App 的 Publishable Key 來源 | mweb 使用的 Secret Key 設定項 |
|:---|:---|:---|
| `Standard` | 商店的 `StandardPublishableKey` | `StandardAcctLiveSecretKey` |
| `StandardUAT` | 商店的 `StandardUATPublishableKey` | `StandardUATAcctLiveSecretKey` |
| `Custom` | 平台共用的 `CustomPublishableKey` | `CustomAcctLiveSecretKey` |
| `CustomTest` | 平台共用的 `CustomTestPublishableKey` | `CustomAcctTestSecretKey` |
| `CustomUAT` | 平台共用的 `CustomUATPublishableKey` | `CustomUATAcctLiveSecretKey` |
| `CustomUATTest` | 平台共用的 `CustomUATTestPublishableKey` | `CustomUATAcctTestSecretKey` |

上表的公開金鑰名稱由 `{StripeAccountType}PublishableKey` 組成；Secret Key 名稱由 `GetStripeApiKey` 的分支決定。帳戶類型在啟用日前轉成 `Standard` 或 `StandardUAT` 時，兩端都會按轉換後的類型選值。

<!-- endtab -->

<!-- tab 帳戶綁定 -->

{% mermaid %}
sequenceDiagram
    participant Shop as 商店
    participant Stripe as Stripe
    participant Web as mweb
    participant Ops as SMS/OSM
    participant DB as ShopDefault
    Shop->>Stripe: 授權 91APP
    Stripe-->>Web: 導回 code
    Web->>Stripe: 用 code 換授權回應
    Stripe-->>Web: 傳回帳戶資料
    Web-->>Shop: 授權完成
    Ops->>DB: 設定商店 acct_...
{% endmermaid %}

Standard 商店先把自己的 Stripe 帳戶授權給 91APP 平台。Stripe 導回 mweb 的 `StripeOAuthController`；`StripeService.OAuth` 用 code 換回應並記錄 Log。維運在 SMS／OSM 的 `StripeSubAccount` 欄位填入該商店的 `acct_...`，`UpdateSettingDetails` 寫入 `ShopDefault` 並清除 mweb、Shopping API 的設定快取。

原稿所附的 OAuth 連結省略 `redirect_uri`。依 [Stripe OAuth 文件](https://docs.stripe.com/connect/oauth-standard-accounts)，Stripe 會使用平台設定中的第一個導回網址；回呼入口在此系統是 `/StripeOAuth`。連結中的 `client_id` 用來識別平台的 Connect 應用程式。

### SMS／OSM 怎麼顯示與檢查帳戶

{% mermaid %}
flowchart TD
    Setting["StripeAccountSettingType"] --> Pick{"是否為 Custom 系列？"}
    Pick -->|否| Std["顯示 StripeSubAccount 編輯欄位"]
    Std --> Save["儲存到 ShopDefault"]
    Pick -->|是| Cus["顯示 Custom 設定狀態"]
    Cus --> Check["SCM API 檢查子帳戶收款能力"]
    style Setting fill:#4A90D9,color:#fff
    style Pick fill:#7B68EE,color:#fff
    style Std fill:#5BA85B,color:#fff
    style Save fill:#5BA85B,color:#fff
    style Cus fill:#F5A623,color:#fff
    style Check fill:#7B68EE,color:#fff
{% endmermaid %}

`CreditCardOnceStripePaymentMethodSetting` 的 Standard 畫面可編輯 `StripeSubAccount`，設定狀態依欄位是否有值判斷。Custom 畫面由平台流程管理帳戶；設定狀態同時檢查 `StripeCustomSubAccount` 與 SCM API 回傳的 `IsChargeEnabled`。後台這項畫面判斷讀的是 `StripeAccountSettingType`，結帳流程讀的是「設定與切換」分頁提到的執行時 `StripeAccountType`。

<!-- endtab -->

<!-- tab 付款與費用 -->

{% mermaid %}
flowchart TD
    Pay["StripePlugin.Pay"] --> Strategy{"payment_flow"}
    Strategy -->|DirectCharge| Direct["CreatePaymentMethod / CreatePaymentIntent 都帶 Stripe-Account"]
    Direct --> Dpi["PaymentIntent 在商店帳戶"]
    Strategy -->|DestinationCharge| Dest["在平台建立 PaymentMethod / PaymentIntent"]
    Dest --> Transfer["PaymentIntent 帶 transfer_data.destination 與 on_behalf_of"]
    Transfer --> Cpi["付款在平台帳戶，款項轉往商店"]
    style Pay fill:#F5A623,color:#fff
    style Strategy fill:#7B68EE,color:#fff
    style Direct fill:#4A90D9,color:#fff
    style Dest fill:#4A90D9,color:#fff
    style Dpi fill:#5BA85B,color:#fff
    style Transfer fill:#7B68EE,color:#fff
    style Cpi fill:#5BA85B,color:#fff
{% endmermaid %}

一般信用卡付款先建立 PaymentMethod，再建立並確認 PaymentIntent。`StripePlugin.Pay` 依 `payment_flow` 選 `DirectChargePaymentFlowStrategy` 或 `DestinationChargePaymentFlowStrategy`。

| Stripe 請求 | DirectCharge | DestinationCharge |
|:---|:---|:---|
| 建立 PaymentMethod | 帶 `Stripe-Account: acct_...` | 用平台帳戶建立。 |
| 建立 PaymentIntent | 帶 `Stripe-Account: acct_...`、`application_fee_amount`。 | 用平台帳戶建立，並帶 `transfer_data[destination]`、`on_behalf_of`、`application_fee_amount`。 |
| 帳戶資料 | PaymentIntent 屬於商店帳戶。 | 建立前先讀子帳戶的 `statement_descriptor`，有值時加入請求；讀取失敗會記錄 warning 並繼續。 |

### `application_fee_amount` 怎麼算

{% mermaid %}
flowchart TD
    Goods["商品 TS 系統使用費"] --> Base["application_fee_amount"]
    Ship["運費 TS 系統使用費"] --> Base
    Type["執行時帳戶類型"] --> Flow
    Flow{"執行時帳戶為 Custom？"} -->|是| Processing["再加金流手續費：付款金額 × 費率 + 固定費"]
    Processing --> Base
    Flow -->|否| Base
    style Goods fill:#4A90D9,color:#fff
    style Ship fill:#4A90D9,color:#fff
    style Type fill:#4A90D9,color:#fff
    style Flow fill:#7B68EE,color:#fff
    style Processing fill:#F5A623,color:#fff
    style Base fill:#5BA85B,color:#fff
{% endmermaid %}

mweb 的 `GetStripeApplicationFee` 先加商品與運費的 TS 系統使用費。Custom 系列再加 `PayProfile` 的金流費率計算值與固定費；Standard 系列使用前兩項。算出的值交給 PaymentMiddleware，成為 Stripe 請求的 `application_fee_amount`。

<!-- endtab -->

<!-- tab 舊交易 -->

{% mermaid %}
flowchart TD
    A["切換前建立付款 A：Standard"] --> AI["保存 A 的 DirectCharge / Standard / acct_A"]
    AI --> Cut["商店啟用 Custom"]
    Cut --> B["切換後建立付款 B：Custom"]
    B --> BI["保存 B 的 DestinationCharge / Custom / acct_B"]
    AI --> AQ["日後查詢、取消、退款 A：沿用 A 的資訊"]
    BI --> BQ["日後查詢、取消、退款 B：沿用 B 的資訊"]
    style A fill:#F5A623,color:#fff
    style Cut fill:#7B68EE,color:#fff
    style B fill:#F5A623,color:#fff
    style AI fill:#4A90D9,color:#fff
    style BI fill:#4A90D9,color:#fff
    style AQ fill:#5BA85B,color:#fff
    style BQ fill:#5BA85B,color:#fff
{% endmermaid %}

新付款會把當時使用的 `PaymentFlow`、`AcctType`、`SubAcct` 寫入 `TradesOrderThirdPartyPayment_Info`。切換商店設定後，已建立的付款仍有自己的帳戶資料；查詢與取消會從該筆付款資訊取得 `payment_flow`、子帳戶和選 Secret Key 用的帳戶類型。退款的 NMQ 路徑也從 `SalesOrderThirdPartyPayment_Info` 取得原交易資料。

| 後續操作 | 從原交易資訊取什麼 |
|:---|:---|
| Query／Cancel | `PaymentFlow`、`SubAcct`、`AcctType`。 |
| Refund | `PaymentFlow`、`SubAcct`、`AcctType`；DestinationCharge 另需該筆 Charge 的 Transfer ID。 |

### 舊資料沒有付款資訊時

{% mermaid %}
flowchart TD
    Empty["原交易 Info 空白"] --> Default["payment_flow = DirectCharge / accountType = Standard"]
    Default --> Sub["從目前 ShopDefault 取 StripeSubAccount"]
    Sub --> Query["用 Standard Key 與該子帳戶查詢或退款"]
    style Empty fill:#F5A623,color:#fff
    style Default fill:#7B68EE,color:#fff
    style Sub fill:#4A90D9,color:#fff
    style Query fill:#5BA85B,color:#fff
{% endmermaid %}

`GetRequestExtendInfoForQueryCancel` 在 Info 空白時改用 `DirectCharge` 與目前的 `StripeSubAccount`；`GetHeadersForQuery` 此時選 Standard Key。退款路徑的 `GetRefundFlowAndSubAccount` 也以 Standard 的子帳戶作為回退來源。若商店後來改過 `StripeSubAccount`，缺少原交易資訊的舊單就需要核對當時的實際帳戶。

<!-- endtab -->

<!-- tab 退款 -->

{% mermaid %}
sequenceDiagram
    participant W as 呼叫端
    participant P as Refund
    participant S as Stripe
    W->>P: 交易與帳戶資料
    P->>S: 查 PaymentIntent
    S-->>P: Charge、Transfer
    opt 退 Application Fee 條件成立
        P->>S: 退 Application Fee
    end
    alt DestinationCharge
        P->>S: 撤銷 Transfer
    end
    P->>S: 退 Charge
    S-->>P: Refund ID 或錯誤
    P-->>W: 退款回應
{% endmermaid %}

`StripePlugin.Refund` 先用 PaymentIntent ID 取得 Charge。DirectCharge 在商店帳戶查詢及退款；DestinationCharge 在平台帳戶查詢，先按 Charge 的 Transfer ID 執行轉帳撤銷，再對 Charge 退款。[Stripe 的 Transfer Reversal](https://docs.stripe.com/api/transfer_reversals) 會把已轉給 Connected Account 的款項轉回平台餘額。

退 Application Fee 是另一個條件：`IsRefundApplicationFee = true` 且 `ApplicationFeeAmount > 0` 時，程式在轉帳撤銷與一般退款之前呼叫 `CreateApplicationFeeRefundAsync`。這個判斷適用兩種付款流程。

### 延伸資料

- [Stripe Custom Account 需求規劃](https://docs.google.com/presentation/d/1rf8MKdV2Vh6ofZq6repFjUd-2DUYjhpv9I2ppT0rSYI/edit?slide=id.p#slide=id.p)
- [Stripe 配置 Notion](https://www.notion.so/STRIPE-24e558dd52a9800fb4cfefcc627101d9)
- [帳戶配置總表](https://docs.google.com/spreadsheets/d/1Wc3SB8I2qlHJ5xw2JzrOuXZVUpKAAHs7OsbJAUVeG0A/edit?gid=0#gid=0)

<!-- endtab -->

{% endtabs %}

<script>
(function () {
  const tabs = document.getElementById('stripe_account');
  if (!tabs) return;

  function focusDiagram() {
    if (window.innerWidth > 600) return;
    const panel = tabs.querySelector('.tab-item-content.active');
    if (!panel) return;
    const source = panel.querySelector('.mermaid-src')?.textContent.trimStart() || '';
    panel.scrollLeft = source.startsWith('sequenceDiagram')
      ? 0
      : (panel.scrollWidth - panel.clientWidth) / 2;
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
