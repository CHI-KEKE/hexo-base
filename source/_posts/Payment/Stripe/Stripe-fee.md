---
title: Stripe 手續費怎麼算：從查費率到 Application Fee 與 ERP 費用單
date: 2026-07-10 11:09:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/app_fee_landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/stripe/app_fee_landing.png
toc:
toc_number:
comments :
tags:
---

{% tabs Stripe_fee %}

<!-- tab 架構總覽 -->

<style>
#article-container .fee-graph{margin:0 0 1.4rem;border:1px solid #c6d2e0;border-radius:12px;background:#f7faff;color:#17324f;overflow-x:auto;padding:.75rem;}
#article-container .fee-graph pre.mermaid{display:none!important;}
#article-container .fee-graph>svg{display:block;margin-inline:auto;height:auto;}
#article-container .fee-graph svg .node rect,#article-container .fee-graph svg .node polygon,#article-container .fee-graph svg .node path.label-container{fill:#e7f0fc!important;stroke:#4c698b!important;}
#article-container .fee-graph svg .nodeLabel,#article-container .fee-graph svg .edgeLabel,#article-container .fee-graph svg .edgeLabel p{color:#142f4d!important;}
#article-container .fee-graph svg .edgeLabel :is(div,span,p),#article-container .fee-graph svg .labelBkg{background-color:#f7faff!important;fill:#f7faff!important;}
#article-container .fee-graph svg .flowchart-link{stroke:#3f5a76!important;}
#article-container .fee-graph svg marker path{fill:#3f5a76!important;stroke:#3f5a76!important;}
#article-container .fee-graph svg .nodeLabel p,#article-container .fee-graph svg .edgeLabel p{margin:0!important;}
#article-container .fee-section code{overflow-wrap:anywhere;}
</style>

<section class="fee-section" id="stripe-fee-1">

<h2>架構總覽</h2>

<div class="fee-graph" role="img" aria-label="MWeb 準備卡片資料、查兩種費率，再將費用交給 Stripe。付款資訊保存後由 ERP 用於訂單會計與費用單。">

```mermaid
flowchart TD
    A["MWeb 結帳取得卡片資訊"] --> B["MWeb 查兩種費率"]
    B --> C["MWeb 計算 Application Fee"]
    C -->|付款請求| D["PaymentMiddleware"]
    D -->|送出費用金額| E["Stripe PaymentIntent"]
    E -.->|付款結果| F["MWeb 保存付款資訊"]
    B -->|本次費率| F
    F -->|轉單後更新費率| G["ERP 訂單與費用單"]
```

</div>

| 系統或元件 | 這一段負責什麼 |
| --- | --- |
| MWeb 結帳前端與 `ArrangePayTypeExpressInfoProcessor` | 依情境準備卡片品牌和發卡國。新卡與記住的卡走不同入口。 |
| MWeb `GetOrderProcessingFeeProcessor` | 查平台系統使用費率與金流手續費率。行動錢包在這一步向 Stripe 讀取卡片資訊。 |
| MWeb `ThirdPartyPayApiProcessor` 與 `StripePayChannelService` | 付款階段使用已取得的費率算出 `application_fee_amount`，由 `PaymentMiddlewareService` 送出。 |
| PaymentMiddleware（PMW）與 Stripe | Stripe 外掛將費用轉成最小貨幣單位，帶入建立 PaymentIntent 的請求。 |
| MWeb 付款紀錄、ERP 轉單與費用單 | MWeb 保存本次費率。轉單 Job 寫入會計欄位後排入費用單任務，NMQ 執行時再由 SCM API 寫入費用單。 |

### Application Fee 計入系統使用費，Custom 另加金流手續費

| 項目 | 費率怎麼來 | 在本流程中的用途 |
| --- | --- | --- |
| 系統使用費 | 看供應商合約和商品分類。 | 計算商品與運費的系統使用費。 |
| 金流手續費 | 看付款方式、商店及符合條件的發卡國和卡片品牌。 | `Custom` 帳號會把這項按比例費用和固定費一併納入。 |

`application_fee_amount` 是 MWeb 算好後交給 Stripe 的單一金額。Stripe Connect 用它把平台收取的費用計入交易，Stripe 自己向交易收取的處理費另依帳號和付款流向處理。 [Stripe Direct Charges 收費規則](https://docs.stripe.com/connect/direct-charges?platform=web&ui=stripe-hosted#collect-fees) · [Stripe Destination Charges 收費規則](https://docs.stripe.com/connect/destination-charges?platform=web&ui=stripe-hosted#collect-fees)

</section>

<!-- endtab -->

<!-- tab 卡片資料來源 -->

<section class="fee-section" id="stripe-fee-2">

<h2>卡片品牌與發卡國從哪裡來</h2>

<div class="fee-graph" role="img" aria-label="新卡、記住的卡與行動錢包在不同的入口取得卡片品牌與發卡國，共同用於查金流費率。">

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 36, "padding": 8}}}%%
flowchart TD
    A{"用哪種付款工具？"}
    A -->|新卡| B["送單前驗卡"]
    A -->|記住的卡| C["讀快速結帳紀錄"]
    A -->|行動錢包| D["查 Stripe"]
    B --> E["取得卡片品牌與發卡國"]
    C --> E
    D --> E
    E --> F["查金流手續費率"]
```

</div>

### Stripe 新卡從送單前的驗卡回應取得品牌與發卡國

香港結帳頁在 `HasCreditCard` 為 `false`，且付款方式為 `CreditCardOnce_Stripe` 時，會先執行下列步驟。

1. 前端由 `ValidateService.CardValidate` 呼叫 MWeb 的 `POST /CreditCard/Validate`。
2. `CreditCardController.Validate` 交給 `StripeService.CreditCardValidation`，向 Stripe 取得 PaymentMethod 的卡片品牌與國別資訊。
3. 驗證成功時，前端把 `Brand` 和 `CountryAliasCode` 寫回 `PayProcessData.CreditCardInfo.Brand` 與 `IssueCountryCode`，再繼續送單。後端查費率時就能讀這兩個值。 [Stripe PaymentMethod 卡片欄位](https://docs.stripe.com/api/payment_methods/object#payment_method_object-card)

### 記住的卡從 `PayTypeExpress` 讀取品牌與發卡國

`ArrangePayTypeExpressInfoProcessor` 讀取付款資料中的 `identity`，找出會員在這家商店選的 `PayTypeExpress` 紀錄。Stripe 分支會用紀錄的 `Association` 和 `country` 設定 `context.CreditCardInfo.Brand` 與 `IssueCountryCode`。這個 Processor 也處理其他金流的已記住工具，Stripe 才有這一段費率欄位的處理。

### Google Pay 與 Apple Pay 查費率時向 Stripe 取得品牌與發卡國

`GetOrderProcessingFeeProcessor.GetBrandAndCountry` 用本次的 `payment_method` 呼叫 `StripeService.RetrievePaymentMethod`。它讀 Stripe 回傳的品牌與國別，再交給金流費率查詢。若缺少 PaymentMethod ID 或取得資料時發生錯誤，這條路徑會回報異常。

### 定期購組裝付款請求時帶入保存的品牌與發卡國

`StripePayChannelService.GetPayExtendInfo` 的定期購分支從 `RegularOrderCheckoutInfo` 取 `Association` 和 `Country`，寫回 `CreditCardInfo`。這段程式位於付款請求組裝。判斷定期購在哪一步已具備費率輸入時，需對照該流程進入費率查詢前的 `CreditCardInfo`。

</section>

<!-- endtab -->

<!-- tab 費率查詢 -->

<section class="fee-section" id="stripe-fee-3">

<h2>MWeb 怎麼查兩種費率</h2>

<div class="fee-graph" role="img" aria-label="MWeb 的費率 Processor 在香港適用的付款方式下分別查系統使用費及金流費率。">

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 36, "padding": 8}}}%%
flowchart TD
    A["MWeb 結帳查費率"] --> B{"HK 且付款方式適用？"}
    B -->|是| C["查兩種費率"]
    B -->|否| D["略過或回傳空值"]
    C --> E["系統使用費率"]
    C --> F["金流費率與固定費"]
    E --> G["ProcessingFeeInfo"]
    F --> G
```

</div>

`GetOrderProcessingFeeProcessor` 先判斷 `SettingHelper.DefaultCountry`。非 `HK` 時，它直接結束。香港站的 `CreditCardOnce_Stripe`、`GooglePay`、`ApplePay` 會查下列兩類費率，其他付款方式在這兩個查詢方法都回傳 `null`。

### 系統使用費率看供應商與商品分類

Processor 從購物車取得第一個非贈品商品的 `SourceCategoryId`，找不到時用 `0`。`ProcessingFeeService.GetSalesFeeInfo` 依商店取得供應商，再以分類查 `ERPDB` 的費率。結果寫進 `ProcessingFeeInfo.SalesOrder`。

資料庫以 `SupplierContract` 判斷是否採分類預設費率。需要合約費率時，`SalesFeeRateRepository` 會查 `SupplierContractSalesFeeRate`，並依分類與合約資料選用費率。

### 金流費率按四層優先順序選用

`ProcessingFeeService.GetCreditCardPayProfileFeeInfo` 把付款方式、商店、發卡國和品牌交給 `WebStoreDB.dbo.csp_GetPayProfileProcessingFee`。從上往下取第一層有符合資料的設定，結果寫進 `ProcessingFeeInfo.PayProfile`。

| 優先順序 | 費率來源 | 這層比對的條件 |
| --- | --- | --- |
| 1 | 商店專屬 `PayProfileProcessingFee` | 商店、付款方式、發卡國、卡片品牌。 |
| 2 | 商店專屬 `PayProfileFeeRate` | 商店和付款方式。 |
| 3 | 共用 `PayProfileProcessingFee` | `ShopId = 0`、付款方式、發卡國、卡片品牌。 |
| 4 | 預設 `PayProfile` | 付款方式。 |

查詢排除無效資料，前面三層也檢查費率是否在有效期限內。結果包含費率、固定費、來源種類和該筆來源的 ID。

</section>

<!-- endtab -->

<!-- tab 費用計算 -->

<section class="fee-section" id="stripe-fee-4">

<h2>算出 Application Fee 金額</h2>

<div class="fee-graph" role="img" aria-label="商品及運費扣除購物金攤提後計算系統使用費，Custom 帳號再加入金流費，最後加總。">

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 36, "padding": 8}}}%%
flowchart TD
    A["商品扣購物金"] --> D["逐筆計算後加總"]
    B["運費扣購物金"] --> D
    C["Custom 金流費"] --> D
    D --> E["Application Fee"]
```

</div>

### 系統使用費與金流手續費的計算基礎

| 組成 | `StripePayChannelService.GetStripeApplicationFee` 的計算 |
| --- | --- |
| 商品系統使用費 | 排除贈品。按商品 `CartId` 扣除購物金攤提，對各筆商品金額套系統使用費率，再加總。 |
| 運費系統使用費 | 取已選擇的配送方式。按運費 ID 扣除購物金攤提，對各筆運費套系統使用費率，再加總。 |
| 金流手續費 | `IsCustomAccountType()` 為 `true` 才加入。先對 `GetTotalPaymentWithoutMultiPayment()` 的金額套金流費率，再加固定費。 |

商品或運費沒有對應的購物金攤提時，使用原應付金額。金流費用的基礎則是扣除購物金、禮物卡及其他付款方式分攤後，由這個付款方式負擔的金額。

### 商品與運費的系統使用費逐筆四捨五入再加總

每筆乘上費率後，`CalculateFee` 先四捨五入至小數點後兩位。金額或費率為 0 時，直接回傳 0。其他輸入若四捨五入後的結果不大於 0，方法回傳 `0.01`。例如兩筆 HKD 3.00 各乘 0.5%，每筆取到分是 HKD 0.02，加總為 HKD 0.04。

### 香港訂單的 Application Fee 試算

以下是假設金額。商品 HKD 100、運費 HKD 20，分別攤到購物金 HKD 10、HKD 5，另用禮物卡 HKD 5。系統使用費率為 5%，金流費率為 1.5%，固定費為 HKD 0.30。

| 組成 | 算式 | 金額 |
| --- | --- | --- |
| 商品系統使用費 | `90 × 5%` | HKD 4.50 |
| 運費系統使用費 | `15 × 5%` | HKD 0.75 |
| Custom 帳號的金流手續費 | `100 × 1.5% + 0.30` | HKD 1.80 |

這筆訂單的 Custom 帳號會送出 HKD 7.05 的 Application Fee。未加金流手續費的分支是 HKD 5.25。

</section>

<!-- endtab -->

<!-- tab 送給 Stripe -->

<section class="fee-section" id="stripe-fee-5">

<h2>PaymentMiddleware 怎麼把費用送給 Stripe</h2>

<div class="fee-graph" role="img" aria-label="MWeb 透過付款請求交付費用，PaymentMiddleware 轉成 Stripe 最小貨幣單位，再依付款流向建立 PaymentIntent。">

```mermaid
flowchart TD
    A["MWeb 算出費用金額"] --> B["付款請求的 ExtendInfo"]
    B --> C["PMW 轉換貨幣單位"]
    C --> D{"使用哪種付款流向？"}
    D -->|DirectCharge| E["在子帳號建立"]
    D -->|DestinationCharge| F["在平台帳號建立"]
```

</div>

### MWeb 傳入 Application Fee，PMW 轉成最小貨幣單位

在 MWeb，`StripePayChannelService.GetPayExtendInfo` 把算好的 Application Fee 放進 `ExtendInfo["application_fee_amount"]`，再由 `PaymentMiddlewareService.PaymentRequest` 隨付款請求送給 PMW。

PMW 的 Stripe 付款策略將金額轉成最小貨幣單位，以 `Math.Floor(amount * 100)` 計算後轉成字串。延續前面的香港訂單範例，HKD 7.05 會以 `705` 送給 Stripe。 [Stripe PaymentIntent 建立參數](https://docs.stripe.com/api/payment_intents/create)

### 付款流向決定 PaymentIntent 建在哪個帳號

| 付款流向 | PaymentIntent 的帳號 | 費用欄位 |
| --- | --- | --- |
| `DirectCharge` | 子帳號。 | 帶 `application_fee_amount`。 |
| `DestinationCharge` | 平台帳號。請求另帶轉帳目的地。 | 同樣帶 `application_fee_amount`。 |

</section>

<!-- endtab -->

<!-- tab 保存費率與轉單 -->

<section class="fee-section" id="stripe-fee-6">

<h2>費率如何存進付款紀錄並交給 ERP</h2>

<div class="fee-graph" role="img" aria-label="MWeb 保存這次付款的費率資訊，ERP 轉單取得來源付款資料，更新訂單與子單會計欄位。">

```mermaid
flowchart TD
    A["MWeb 取得付款回應"] --> B["WebStoreDB 保存付款 Info"]
    B -->|轉單取得來源資料| C["ERPDB 來源付款資料"]
    C --> D["ERP 轉單後更新費率"]
    D --> E["SalesOrderSlave 與 SalesOrderGroup"]
```

</div>

### MWeb 將當次費率寫入 WebStoreDB 的付款紀錄

`TradesOrderPaymentService` 收到付款回應後，透過 `StripePayChannelService.GetTradesOrderThirdPartyPaymentInfo` 組成 JSON，隨第三方付款狀態更新寫入 `WebStoreDB.dbo.TradesOrderThirdPartyPayment_Info`。直接成功會寫入。需要轉導或仍在等待付款的分支也會更新這筆資料，因此可在最終成功之前就留有費率快照。

| JSON 欄位 | 資料內容 |
| --- | --- |
| `PaymentFlow`、`AccountType`、`SubAccount` | 付款組裝時取得的 Stripe 流向及帳號資訊。 |
| `CardBrand`、`CardIssueCountry` | 卡片品牌及發卡國。行動錢包直接成功時，保存的卡片資訊由付款結果取得。 |
| `FeeRate`、`FixedFee`、`SourceType`、`SourceId` | 本次選出的金流費率、固定費以及費率來源。`SourceId` 對應 `SourceType` 指定的資料種類。 |
| `SCMSalesFeeRate` | 本次系統使用費率。 |
| `PaymentServiceProvider` | `PaymentMiddleware`。 |

### ERP 轉單將費率寫入子單、固定費寫入訂單群組

訂單轉入 ERP 後，`csp_UpdateDataAfterTradesOrderTransToSalesOrderWithFlow` 呼叫 `csp_UpdateSalesOrderSlaveFeeRateByGroupId`。Stripe 信用卡與香港 Google Pay、Apple Pay 這條分支，在 `SalesOrderThirdPartyPayment` 建立前讀 `ERPDB.dbo.SourceTradesOrderThirdPartyPayment` 的 `TradesOrderThirdPartyPayment_Info`。JSON 合法時，用下列值更新 ERP 欄位。

| JSON 欄位 | ERP 目標欄位 |
| --- | --- |
| `SCMSalesFeeRate` | `SalesOrderSlave_SCMSalesFeeRate`。缺值時保留這次程序已取得的系統使用費率。 |
| `FeeRate` | `SalesOrderSlave_SCMCreditCardFeeRate` 與 `SalesOrderSlave_SCMCreditCardFeeRate2`。缺值時用 0。 |
| `FixedFee` | `SalesOrderGroup_PaymentFixedFee`。缺值時用 0。 |

</section>

<!-- endtab -->

<!-- tab ERP 費用單 -->

<section class="fee-section" id="stripe-fee-7">

<h2>ERP 什麼時候建立費用單</h2>

<div class="fee-graph" role="img" aria-label="直收直付的同一筆 TG 可排兩筆或三筆費用任務。CreateExpenseOrders 需要新增費用子單時呼叫 SCM API V2，由 API 沿用或新增費用主單並寫入子單。">

```mermaid
flowchart TD
    A["NMQ TransferOrderToERP"] -->|直收直付| B["同一筆 TG 排入 2 或 3 筆任務"]
    B -->|每筆帶 TG 與費用類型| C["NMQ CreateExpenseOrders"]
    C -->|需新增費用子單| D["SCM API V2 CreateWithSlave"]
    D --> E["沿用或新增 ExpenseOrder"]
    E --> F["新增 ExpenseOrderSlave"]
```

</div>

### 一筆 TG 將建立多個費用單任務 `CreateExpenseOrders`

`TransferOrderToERP` Job 在第三步更新 ERP 訂單和費率欄位後，透過 `ExpenseOrderService.CreateExpenseOrderSlave` 排入費用單任務。每筆任務都帶購物車訂單群組 ID（TG ID）與費用類型。Job 名稱統一是 `CreateExpenseOrders`，所以同一筆 TG 可以有多筆同名任務，分別處理商品、運費與金流手續費。

| 轉單時的條件 | 排入幾筆 `CreateExpenseOrders` 任務 |
| --- | --- |
| `ExpenseFlow` 不是 `Direct` | 0 筆。 |
| 直收直付（`Direct`），金流費用單開關關閉 | 2 筆 `SalesFee`。商品來源是 `OrderEstablishedFee`，運費來源是 `OrderFeeFee`。 |
| 直收直付，金流費用單開關開啟 | 3 筆。兩筆 `SalesFee`，加一筆 `PaymentProcFee`。 |

開關是 `ExpenseOrder.PaymentProcFee.{PayProfileType}.IsEnableCreateExpenseOrder`。例如一筆直收直付的 **Stripe Standard 訂單**，只要該付款方式的開關開啟，轉單時就會排入三筆任務。以下沿用這筆 TG 看任務執行後的結果。

### `CreateExpenseOrders` 分支 : Standard & Custom

`CreateExpenseOrdersProcess` 每次處理一筆任務。兩筆 `SalesFee` 各自處理商品和運費的系統使用費。標成 `PaymentProcFee` 的那筆才會進入金流手續費的處理分支。

在這個分支，`PaymentProcessingFeeExpenseOrderSlaveCreateEntityFactory` 會再次檢查付款方式開關。Stripe 信用卡、Apple Pay 和 Google Pay 還需要符合兩項條件。

- ERP 的 `SalesOrderThirdPartyPayment` 狀態為 `Success`，且 `Info` 有值。
- 從 `Info` 讀出的 `AccountType` 以 `Custom` 開頭。

範例中的 Standard 訂單，金流手續費任務在帳號類型檢查時就結束，商品和運費的任務仍各自處理。若同樣的 TG 情境改為 Custom，且付款已成功、`Info` 也有值，金流手續費任務會準備一筆要交給 SCM API 的費用子單資料。

### 費用單寫入 ERPDB的流程

`CreateExpenseOrders` 任務先組出費用子單的請求資料（`ExpenseOrderSlaveCreateEntity`），其中包含來源類型、來源編號、計費金額、費率和固定費。NMQ 用來源類型和來源編號查 ERPDB，確認還沒有這筆 `ExpenseOrderSlave`，才呼叫 SCM API V2 的 `POST /ExpenseOrder/CreateWithSlave`。API 收到請求後才會寫入資料庫。

| ERPDB 資料表 | 這一步怎麼寫 |
| --- | --- |
| `dbo.ExpenseOrder`（費用主單） | 依供應商、帳期和費用項目找有效且非人工的主單。找不到才新增，有就沿用。 |
| `dbo.ExpenseOrderSlave`（費用子單） | 新增這筆費用子單，`ExpenseOrderSlave_ExpenseOrderId` 指向新增或既有的主單。 |

接續上面的 Custom 分支，假設這家供應商在同一帳期已經有 `PaymentProcFee` 主單，SCM API 會沿用那張主單，只新增這筆 TG 的金流手續費子單。

</section>

<!-- endtab -->

{% endtabs %}
