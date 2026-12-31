---
title: 定期購續期建單 API 的付款與期別回寫
description: 從 RegularCreateOrderJob 送出 TraceId，到 mweb 組購物車、分流付款、建單與回寫本期狀態。逐步對照 Provider、三種信用卡與貨到付款，以及 Pending 後續確認。
date: 2026-10-14 17:41:00
categories: Regular-Order
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/regular-purchase.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/regular-purchase.png
toc:
toc_number:
toc_expand: true
comments :
tags:
---

{% tabs regular-order-payment-api %}

<!-- tab 定期購續期建單全貌 -->

<style>
#article-container [id^="regular-order-payment-api-"] h2 { background:linear-gradient(135deg,#1a1a2e,#16213e,#0f3460); color:#fff; border-radius:12px; padding:16px 20px; margin-top:0; }
#article-container [id^="regular-order-payment-api-"] h2:before { display:none; }
#article-container [id^="regular-order-payment-api-"] h2 .headerlink { color:inherit; }
#article-container .rpa-pay-diagram { max-width:100%; overflow-x:auto; margin:14px 0 22px; }
#article-container .rpa-pay-diagram svg { margin-inline:auto; }
#article-container .rpa-pay-note { background:#e7f5ff; color:#13395d; border-left:4px solid #4dabf7; border-radius:6px; padding:12px 15px; margin:16px 0; }
[data-theme=dark] #article-container .rpa-pay-note { background:#1b3449; color:#e3f4ff; }
@media (max-width:620px) {
  #article-container .rpa-pay-diagram::before { content:"左右滑動查看完整圖表"; display:block; position:sticky; inset-inline-start:0; width:max-content; font-size:.85rem; }
  #article-container .rpa-pay-diagram svg { min-width:520px; }
  #article-container .rpa-pay-sequence svg { min-width:880px; max-width:none; }
  #article-container [id^="regular-order-payment-api-"] table { width:100%; table-layout:fixed; }
  #article-container [id^="regular-order-payment-api-"] :is(th,td,td code) { overflow-wrap:anywhere; white-space:normal; }
  #article-container [id^="regular-order-payment-api-"] :is(th,td) { padding-inline:6px; }
}
</style>

## 定期購 Worker 送出本期資料，mweb 建單後回寫期別

<div class="rpa-pay-diagram" role="img" aria-label="NMQ 執行 RegularCreateOrderJob，送本期定期購資料給 mweb。mweb 讀寫 ERPDB 的追蹤紀錄、建交易訂單並執行付款，RegularCreateOrderJob 依 mweb 回應更新 PostgreSQL 的 regular_order_detail。">

{% mermaid %}
flowchart TD
  A["NMQ RegularCreateOrderJob<br>讀 regular_order_detail.rod_txid"]
  B["mweb SubscriptionOrderAutoGen"]
  C["ERPDB RegularOrderTracing"]
  D["mweb GetRegularOrder<br>組虛擬購物車"]
  E["mweb GetPayProcess<br>準備付款 Context"]
  F["mweb CreateTradesOrder<br>寫 WebStoreDB 訂單並執行付款"]
  G["Worker 回寫 PostgreSQL<br>regular_order_detail"]
  A -->|"POST，本期 TraceId"| B
  B <-->|"依 TraceId 查找／記錄結果"| C
  B -->|"需建立交易訂單"| D
  D -->|"ShoppingCartClientEntity"| E
  E -->|"PayProcessContextEntity"| F
  F -->|"API 回 TG／TS 與流程狀態"| G
  B -->|"已有 Success<br>重用 TG／TS"| G
  classDef control fill:#f3f0ff,stroke:#8258b5,color:#2f2048
  classDef flow fill:#e7f5ff,stroke:#4c87b9,color:#173953
  classDef data fill:#e5f7ef,stroke:#559776,color:#183b2d
  class A,B control
  class D,E,F flow
  class C,G data
{% endmermaid %}

</div>

### RegularCreateOrderJob 呼叫 SubscriptionOrderAutoGen

同一張定期購主單會有多期出貨。每次建單請求都帶本期的識別碼，後續才能把交易結果寫回同一期。

`RegularCreateOrderJob` 從 PostgreSQL 的 `regular_order_detail.rod_txid` 取得本期識別碼，例如 `T-01`，填入 `TraceId` 後呼叫 mweb 的 `POST /webapi/tradesOrderV2/SubscriptionOrderAutoGen`。

### 續期建單、交易訂單與期別結果的資料表

排查續期時，要分清楚 mweb 的建單嘗試、交易訂單目前的狀態和 Worker 對本期的處理結果。三種紀錄各有自己的識別欄位。建單取得 TG／TS 後，可以用這些識別碼連到交易訂單與期別明細。

| 查詢目的 | 資料來源與查詢欄位 |
| --- | --- |
| 查 mweb 是否已有本期建單結果 | 用請求的 `TraceId` 查 `ERPDB.dbo.RegularOrderTracing.RegularOrderTracing_TraceId`，讀取 `RegularOrderTracing_StatusDef` 和該列保存的 TG／TS |
| 查交易訂單與流程狀態 | 用 TG ID 查 `WebStoreDB.dbo.TradesOrderGroup`。交易子單識別資料在 `TradesOrderSlave`，流程狀態在 `OrderSlaveFlow` |
| 查 Worker 已把本期記成什麼狀態 | 用 `TraceId` 查 PostgreSQL 的 `regular_order_detail.rod_txid`，讀取 `rod_status`。已保存的訂單識別欄位為 `rod_tg_id`、`rod_tg_code`、`rod_ts_code` |

<!-- endtab -->

<!-- tab SubscriptionOrderAutoGen 與重送 -->

## SubscriptionOrderAutoGen 如何檢查入口並重用既有訂單

<div class="rpa-pay-diagram" role="img" aria-label="TradesOrderV2Controller 檢查呼叫來源與短期重複請求，再依 TraceId 查 ERPDB RegularOrderTracing。追蹤狀態為 Success 時，mweb 用原本的 TG 和 TS 組回應。">

{% mermaid %}
flowchart TD
  A["SubscriptionOrderAutoGen"]
  A -->|"來源符合要求"| D["BlockDuplicateRequest<br>開關啟用時檢查短期重複"]
  A -->|"來源不符"| X["回 API0002"]
  D -->|"可繼續"| B["查 ERPDB<br>RegularOrderTracing 與 RegularOrder"]
  D -->|"判定重複"| X
  B --> C{"Tracing 為 Success？"}
  C -->|"是"| E["重用 TG／TS<br>重新查 OrderSlaveFlowStatus"]
  C -->|"查無紀錄"| N["插入 New"]
  N --> G["建立購物車與交易訂單"]
  C -->|"有紀錄但未達 Success"| G
  classDef fail fill:#fde8eb,stroke:#bf5760,color:#5e2528
  classDef good fill:#e5f7ef,stroke:#559776,color:#183b2d
  class X fail
  class E good
{% endmermaid %}

</div>

### TradesOrderV2Controller 的呼叫來源和重複請求檢查

建單入口要限制可呼叫的來源，也要阻擋同一期的重複請求在短時間內同時進入。mweb 先驗證呼叫來源，通過後才執行短期去重。

- **來源檢查**。`TradesOrderV2Controller` 以 `IsFromCompany` 判斷本次 HTTP 請求是否來自公司內部。來源不符時回 `API0002`。
- **重複檢查**。`DuplicateRequestService.Enabled` 啟用時，`BlockDuplicateRequest` 用 API 動作名稱 `SubscriptionOrderAutoGen` 與請求的 `TraceId` 組成 Redis 判斷鍵。60 秒內已有同鍵紀錄時，條件寫入失敗，`BlockDuplicateRequest` 拋出 `NoMoreElmahException`。

### SubscriptionOrderAutoGen 依 RegularOrderTracing 狀態決定是否建單

通過短期去重的請求，可能已經建立過交易訂單。mweb 檢查本期留下的建單結果，讓已取得成功建單結果的請求沿用原交易訂單。

`TradesOrderV2Controller` 以 API 請求的 `TraceId` 查 `ERPDB.dbo.RegularOrderTracing.RegularOrderTracing_TraceId`。Controller 也依請求的 `RegularOrderId` 讀取 `ERPDB.dbo.RegularOrder` 的主單，再根據追蹤列的 `StatusDef` 分流。

| TraceId 的追蹤結果 | mweb 的處理 |
| --- | --- |
| 查無紀錄 | `TradesOrderV2Controller` 插入一筆 `New` 追蹤紀錄。執行日為當天，預計出貨日取請求的 `NextExpectShippingDate`。`TradesOrderService` 準備付款 Context，由 `PayProcessService` 建單 |
| `Success` | `TradesOrderService` 使用追蹤紀錄保存的 TG／TS，依 TG ID 重新查 `WebStoreDB.dbo.OrderSlaveFlow` 的流程狀態，再組成含贈品結果的回應 |
| `New`、`Fail` 或其他未達成功狀態 | `TradesOrderV2Controller` 準備本次付款 Context，並呼叫 `PayProcessService.CreateTradesOrder` |

### ERPDB.RegularOrderTracing 的更新時機

下一次收到同一筆續期請求時，mweb 要知道該沿用哪張訂單。Controller 用同一個 `TraceId` 維護追蹤紀錄，依本次建單結果更新狀態和交易訂單識別碼。

- **建單完成並取得訂單識別資訊**。`TradesOrderV2Controller` 將 `Success`、TG／TS 的 ID 和代碼寫入 `ERPDB.dbo.RegularOrderTracing`。
- **一般例外**。`TradesOrderV2Controller` 以本次 `TraceId` 查到追蹤列時，將該列更新為 `Fail`，再向 Worker 回 `API0002`。
- **`NoMoreElmahException`**。`TradesOrderV2Controller` 向 Worker 回 `API0002`，保留現有追蹤狀態。

### WebStoreDB 已建單，RegularOrderTracing 尚未更新

交易訂單和追蹤狀態分兩次寫入。若流程在 WebStoreDB 建單後、寫入 ERPDB 前中斷，交易訂單可能已經存在，追蹤列仍為 `New`。

排查時用本期 `TraceId` 比對 `RegularOrderTracing_TraceId`，確認追蹤狀態。若已取得該次建單的 TG ID 或 TS ID，再用 `TradesOrderGroup_Id` 或 `TradesOrderSlave_Id` 查 WebStoreDB 的交易紀錄。兩邊的結果各自確認。

<!-- endtab -->

<!-- tab GetRegularOrderProcessor 檢查 Provider -->

## GetRegularOrderProcessor 先選主單來源，再核對 Provider

<div class="rpa-pay-diagram" role="img" aria-label="GetRegularOrderProcessor 用 ShopDefault 的 Provider 選擇主單資料來源，核對主單的商店、狀態與會員。商店設定為其他 Provider 時，比對商店與 API 請求的 Provider，遇門市自取會先驗 StoreId。">

{% mermaid %}
flowchart TD
  A["ShopDefault<br>商店 RegularOrderProvider"]
  Q["SubscriptionOrderAutoGen 請求<br>RegularOrderProvider"]
  A --> B{"商店設定是哪一種？"}
  B -->|"GameBall／Nine1V2"| C["讀 ERPDB CheckoutInfo<br>由請求欄位組主單"]
  B -->|"其他值，含 Nine1"| D["RegularOrderService.Get<br>載入 ERPDB 既有主單"]
  C --> E["GetRegularOrderProcessor<br>核對主單商店、狀態與會員"]
  D --> E
  E --> F{"商店設定為 Nine1？"}
  F -->|"是"| H["繼續驗商店與商品"]
  F -->|"否"| G["門市自取時先檢查門市<br>再比對兩個 Provider"]
  Q --> G
  G -->|"一致"| H
  G -->|"Provider 不同"| X["停止建單，原因 Other"]
  G -->|"該門市無法自取"| U["停止建單<br>LocationPickupNotAvailable"]
{% endmermaid %}

</div>

### ShopDefault 與 API 請求的 RegularOrderProvider

商店目前使用的 Provider 與續期請求送來的 Provider 可能不同。購物車把兩個來源各自保存，後續才有兩個值可以比對。

| 資料來源 | `ShoppingCartV2Service` 保存的欄位 |
| --- | --- |
| `ShopDefault` 的商店設定 `RegularOrderProvider` | `context.Data.RegularOrderProvider` |
| `SubscriptionOrderAutoGen` 請求的 `RegularOrderProvider` | `context.RegularOrderData.Data.Provider` |

### GetRegularOrderProcessor 依商店設定選擇主單來源

續期需要主單資料和本期組車所需的欄位。現行流程依商店設定選擇兩種來源：取既有主單，或以本期請求組出主單資料並讀回首次結帳資訊。

| 商店設定的 `RegularOrderProvider` | 取主單的方式 |
| --- | --- |
| `GameBall`、`Nine1V2` | `GetRegularOrderProcessor` 依主單 ID 呼叫 `RegularOrderService.GetCheckOutInfo`，讀取 `ERPDB.dbo.RegularOrder.RegularOrder_CheckoutInfo`。主單資料由 API 請求組成 |
| 其他值，包含 `Nine1` | `GetRegularOrderProcessor` 依主單 ID 呼叫 `RegularOrderService.Get`，讀取 `ERPDB.dbo.RegularOrder` 的既有主單 |

### GetRegularOrderProcessor 核對主單欄位

續期要落在同一間商店、同一位會員的有效訂閱。組車前，`GetRegularOrderProcessor` 將主單的歸屬與狀態當成建單條件，任何一項不符就拋出原因為 `Other` 的 `RegularOrderException`。

| 主單資料 | 比對目標 | 通過條件 |
| --- | --- | --- |
| `regularOrderEntity.ShopId` | 由本期 API 請求帶入的 `context.ShopId` | 兩者相同 |
| `regularOrderEntity.MemberId` | 由本期 API 請求帶入的 `context.MemberId` | 兩者相同 |
| `regularOrderEntity.StatusDef` | 定期購狀態 `Ordering`（訂購中） | 狀態為 `Ordering` |

### GetRegularOrderProcessor 驗證自取門市與 Provider

續期請求若指定一間已停用的自取門市，或仍帶著舊的 Provider，組車需要先判定能否依這份請求繼續。商店設定為 `Nine1` 時，主單核對後接著驗商店與商品頁。其餘 Provider 會另外驗證自取門市和請求 Provider。

- **門市自取**。本期請求的 `ShippingProfileTypeDef` 為 `LocationPickup` 時，以請求的 `StoreId` 比對 InfoDB 的 `Location.Location_Id`。該列須符合 `Location_ValidFlag=true`、`Location_Status=published`、`Location_IsDefault=0`，以及 `Location_IsAvailableLocationPickup=true`。沒有符合的門市時，停止建單，原因為 `LocationPickupNotAvailable`。
- **Provider 一致性**。自取檢查通過或請求採用其他配送方式後，`GetRegularOrderProcessor` 比對商店設定的 `context.Data.RegularOrderProvider` 與請求的 `context.RegularOrderData.Data.Provider`。兩者相同才繼續驗商店及商品頁。

### 商店設定為 Nine1V2，續期請求帶 GameBall

商店設定與續期請求的 Provider 不一致時，這個分支會在組車前擋下建單。以 `T-01` 為例，`ShopDefault.RegularOrderProvider` 是 `Nine1V2`，而 API 請求的 `RegularOrderProvider` 是 `GameBall`。`GetRegularOrderProcessor` 比較兩個值時發現不一致，拋出原因為 `Other` 的 `RegularOrderException`。

<!-- endtab -->

<!-- tab GetRegularOrder 組虛擬購物車 -->

## GetRegularOrder 如何把本期資料組成虛擬購物車

<div class="rpa-pay-diagram" role="img" aria-label="ShoppingCartV2Service 建立購物車 Context，GetRegularOrderProcessor 用本期定期購資料和商品頁資料組車，RegularOrderGiftPrepareProcessor 準備本期贈品。GetRegularOrder Pipeline 完成後，TradesOrderService 取得 ShoppingCartClientEntity。">

{% mermaid %}
flowchart TD
  I["本期日期、SKU、數量、主單價格"]
  A["商店設定"]
  B["商品頁可售商品與金物流"]
  C["ShoppingCartV2Service<br>建立 ShoppingCartV2Context"]
  I --> C
  A --> C
  B --> D
  C --> D["GetRegularOrderProcessor<br>映射購物車商品"]
  D --> E["GetRegularOrder Pipeline<br>準備贈品、計算可用金物流"]
  E --> F["ShoppingCartClientEntity"]
{% endmermaid %}

</div>

### GetRegularOrder 的商品、付款與配送資料

續期要把本期的價格、數量和出貨日帶進購物車，同時保留商品目前可用的付款與配送選項。組車時以定期購資料填商品內容，再從商品頁支援的選項中整理可結帳的組合。

| 資料來源 | 處理者與購物車資料 |
| --- | --- |
| 定期購主單與本期 API 請求 | `GetRegularOrderProcessor` 透過 `AssingShoppingCartInfo` 將定期購資料的價格、數量與下一次預計出貨日填入購物車 |
| 商品頁的 SKU 與金物流設定 | 商店 Provider 不是 `Nine1` 時，付款選項的 `StatisticsTypeDef` 須等於主單的 `PayProfileTypeDef`，配送選項的 `ShippingProfileTypeDef` 須等於主單的 `ShippingProfileTypeDef`。`GetRegularOrderProcessor` 依物流溫層組成 `SalePageGroupList` |
| `ShoppingCartV2Context` 的購物車資料 | `GetPayTypeIsAvaliableProcessor` 取得可用付款方式。`CalculateShoppingCartCheckoutPayShippingV2Processor` 計算可結帳的金物流組合。Pipeline 也會處理運費、金額限制、預選結帳方式、配送日期和供應商物流代碼 |
| `shoppingCartContext.Data` | `TradesOrderService` 取得 `ShoppingCartClientEntity`，其中帶有 `RegularOrderProvider`。`GameBall`／`Nine1V2` 另有 `RegularOrderCheckoutInfo` |

### GiftItems 與 SubscriptionGiftItems

本期若有訂閱贈品，後續組車流程需要取得這次預定發放的品項。`GetRegularOrderProcessor` 把 API 請求的 `GiftItems` 複製成購物車的 `SubscriptionGiftItems`，除商品本身之外另外保留本期的贈品資料，供 `RegularOrderGiftPrepareProcessor` 處理。

### GetRegularOrderProcessor 何時停止續期建單

組車只有在本期資料和可售商品齊全時才有後續處理。`GetRegularOrderProcessor` 依失敗發生的位置決定略過處理、結束 Pipeline 或拋出例外。

- **缺本期資料**。購物車 Context 的 `RegularOrderData` 為空，或 `RegularOrderData.Id=0` 時，Processor 直接返回。
- **沒有可組車的商品**。查不到組車用的商品頁資料，或商品全數售完時，Processor 設定 `context.IsFinish=true`，由 `GetRegularOrder` 結束 Pipeline。
- **商品缺結帳選項**。轉換商品時缺可用金流、缺可用物流，或可用物流同時有多個溫層時，`GetRegularOrderProcessor` 拋出購物車例外。

<!-- endtab -->

<!-- tab GetPayProcess 準備付款 Context -->

## GetPayProcess 如何選付款流程並補上本期資料

<div class="rpa-pay-diagram rpa-pay-sequence" role="img" aria-label="TradesOrderService 將購物車和 MemberId 傳給 PayProcessService。PayProcessService 暫存付款 Context 並執行 GetPayProcess，將付款 Context 回傳給 TradesOrderService，由 TradesOrderService 補本期收件與發票資訊。">

{% mermaid %}
sequenceDiagram
  participant T as TradesOrderService
  participant P as PayProcessService
  participant U as UserDataHelper
  participant X as GetPayProcess
  T->>P: ShoppingCartClientEntity + MemberId
  P->>P: 檢查 SalePageGroupList，建立 V2 Context
  P->>U: 暫存 PayProcessContextEntity
  P->>X: 執行付款前置 Pipeline
  X-->>P: 還原資料、選 FlowType、準備與驗證
  P-->>T: PayProcessContextEntity
  T->>T: 覆寫定期購收件人，處理發票欄位
{% endmermaid %}

</div>

### PayProcessContextEntity 的識別碼與設定

續期請求和本次付款準備各有自己的查詢用途。Worker 用 `TraceId` 追查建單結果，付款流程用另一組識別碼取回本次購物車與結帳設定。

`PayProcessService.GetProcessContextForRegularOrderPay` 為本次付款 Context 產生 `UniqueKey`，並將同一個值填入 `ContextId`。購物車沒有 `SalePageGroupList` 或清單為空時，`PayProcessService` 拋出「購物車不得為空」。

`PayProcessService` 從 `ShopDefault` 讀取商店的 `IsOrdersSplitByQty` 拆單設定。此值未設定且 `ShopDefaultService` 回傳空值時，`bool.Parse` 會拋出例外。`PayProcessService` 把 `RegularOrderProvider`、`IsRegularOrderAutoGen` 和 `RegularOrderCheckoutInfo` 填入 V2 付款 Context 後，呼叫 `UserDataHelper.Save` 暫存。

### GetPayProcessDataProcessor 讀取快取並選擇 PayProcessFlowType

付款準備要沿用同一位會員、同一次結帳的購物車。續期流程依這兩個識別條件取回暫存資料，再從購物車已選的結帳方式決定付款流程。

`GetPayProcessDataProcessor` 用 `PayProcessContextEntity.CacheTypeName`、會員的 `MemberId` 與本次 `UniqueKey` 呼叫 `UserDataHelper.Load`。查無符合資料時拋出 `GetPayProcessDataProcessorException`。取回資料後，Processor 依 `SelectedCheckoutPayTypeGroup.StatisticsTypeDef` 選出 `PayProfileType`，再決定 `PayProcessFlowType`。

### PayProcessFlowType 的付款方式對照

同一套建單服務要接多種付款方式。現行流程先把購物車已選的方式轉成付款類型，建單流程再依類型執行對應的付款或轉單作業。

| 分流條件 | `GetPayProcessDataProcessor` 選出的 `PayProcessFlowType` |
| --- | --- |
| `PayProfileType` 為 `CreditCardOnce` 或 `CreditCardInstallment` | `CreditCardProcess` |
| `PayProfileType` 為 `CreditCardOnce_Stripe`、`CreditCardOnce_Razer` 或 `CreditCardInstallment_Razer` | `ThirdPartyProcess` |
| `PayProfileType` 為 `CashOnDelivery` | `CashOnDeliveryProcess` |
| `PayProfileType` 為 `ATM` | `AtmProcess` |
| 已選付款方式的 `StatisticsTypeDef` 為 `StorePay`，已選配送方式的 `ShippingProfileTypeDef` 為 `Family`、`SevenEleven`、`HiLife` 或 `OKmart` | Processor 從配送類型取得 `PayProfileType`，再選 `ShopProcess` |

### GetPayProcess Pipeline 的 Processor 分工

選出付款流程後，建單仍要用到會員、配送與付款前置設定。付款 Pipeline 把資料還原、限制檢查和資料驗證分給各個 Processor，處理後交由交易訂單服務補上本期收件資訊。

| 付款前置工作 | 代表性 Processor |
| --- | --- |
| 還原資料並選流程 | `GetPayProcessDataProcessor` |
| 備註、Token、會員與快速結帳資料 | `GetSalePageMemoSettingsProcessor`、`GetPayProcessTokenProcessor`、`GetLastOrderInfoProcessor`、`PayTypeExpressProcessor` |
| 配送情境與限制 | `OverseaShippingProcessor`、`CheckStorePayProcessor`、`CheckLocationPickupProcessor` |
| 驗證、保存及遮罩 | `ValidateProcessDataProcessor`、`MaskProcessDataProcessor` |

### TradesOrderService 補上 Receiver 與 MemberInvoice

續期訂單要用本期的收件資料。發票則依適用情境取首次訂單的擴充資訊或本次請求的統編等欄位。`TradesOrderService` 在付款前置處理結束後把這些資料補進本期 Context。

- **收件資料**。從 `shoppingCartContext.RegularOrderData.Data` 取得本期收件資訊，寫入 `Receiver`。
- **馬來西亞發票**。`ProcessMyInvoice` 先以首次訂單 TS Code 找到 TG Code，再依該 TG Code 與商店 ID 查首次訂單的擴充資料。有 `MalaysiaInvoice` 類型及對應發票資料時，由 `TradesOrderService` 取用。
- **本次請求的會員發票**。API 請求的 `InvoiceNo` 有值時，將請求的 Email、統編與抬頭寫入 `MemberInvoice`。

<!-- endtab -->

<!-- tab 四種付款方式建單與付款 -->

## CreateTradesOrder 如何分派信用卡、第三方付款與貨到付款

<div class="rpa-pay-diagram" role="img" aria-label="PayProcessService 依 PayProcessFlowType 選建單 Pipeline。CreateTradesOrderProcessor 先寫 WebStoreDB 交易訂單。一般信用卡交給 3DS 和授權 Processor，Stripe 與 Razer 交給 ThirdPartyPayApiProcessor，貨到付款由 TransferOrderProcessor 建立 ERP 轉單任務。">

{% mermaid %}
flowchart TD
  A["CreateTradesOrder 依 FlowType 選 Pipeline"]
  B["CreateTradesOrderProcessor<br>寫 WebStoreDB 交易訂單"]
  A --> B
  B -->|"CreditCardProcess"| C["ThreeDSecureProcessor<br>AuthProcessor"]
  B -->|"ThirdPartyProcess"| D["ThirdPartyPayApiProcessor<br>Stripe／Razer"]
  B -->|"CashOnDeliveryProcess"| E["TransferOrderProcessor<br>建立 ERP 轉單 Task"]
{% endmermaid %}

</div>

### PayProcessService.CreateTradesOrder 的付款 Context

付款資料準備好後，建單服務需要用同一份 Context 建立交易訂單，並保留後續付款所需的流程狀態。`TradesOrderV2Controller` 因此將 `TradesOrderService` 回傳的 `PayProcessContextEntity` 傳給 `PayProcessService.CreateTradesOrder`，由 `CreateTradesOrderProcessor` 寫入 WebStoreDB 的交易訂單及 `OrderSlaveFlow_StatusDef`。

### 建單當下的 OrderSlaveFlow 狀態

同樣是交易訂單剛建立，後續可能是授權、第三方付款或轉單。`CreateTradesOrderProcessor` 依付款方式與本次是否為定期購自動建單，寫入適用的初始流程狀態。

| 付款方式與條件 | 初始 `OrderSlaveFlow_StatusDef` | 建單後接手 |
| --- | --- | --- |
| 一般信用卡 | `WaitingToAuth` | `ThreeDSecureProcessor` 檢查驗證條件，`AuthProcessor` 依付款 Context 的 `CreditCardGatewayType` 授權 |
| Stripe 信用卡 | `WaitingToTrans` | `ThirdPartyPayApiProcessor` 呼叫 `ITradesOrderPaymentService.ProcessPayment` |
| Razer 信用卡一次付清，`IsRegularOrderAutoGen=true` | `WaitingToTrans` | `ThirdPartyPayApiProcessor` 呼叫 `ITradesOrderPaymentService.ProcessPayment` |
| Razer 信用卡一次付清，`IsRegularOrderAutoGen=false` | `WaitingToPay` | `ThirdPartyPayApiProcessor` 呼叫 `ITradesOrderPaymentService.ProcessPayment` |
| 貨到付款 | `WaitingToTrans` | `TransferOrderProcessor` 建立 ERP 轉單任務，貨款於交付時收取 |

### TransferOrderProcessor 的 ERP 轉單任務

貨到付款的交易訂單建立後，ERP 還需要取得要轉單的那個交易群組。`TransferOrderProcessor` 將本次 `TradesOrderGroup_Id` 傳入轉單任務，並從應用程式設定讀取 `TransferOrderV2.Enabled`，用設定值選擇任務名稱。

- 設定值等於 `Enable`，建立 `TransferOrderToERP`。
- 設定值不是 `Enable`，建立 `TransToERPTmp`。

### CreateTradesOrder 各付款分支的失敗與待付款處理

交易訂單寫入後，付款可能失敗，也可能還在等待結果。付款 Processor 依通道回傳的結果取消訂單、回報失敗或保留待付款狀態，讓後面接到訂單結果的服務能採取對應處理。

- **一般信用卡授權失敗**。`AuthProcessor` 依授權結果進入訂單取消處理。
- **第三方付款回 `Fail`**。`ThirdPartyPayApiProcessor` 判斷付款服務回傳的 `PaymentResultEntity.Status` 為 `Fail`，拋出流程狀態例外。
- **第三方付款回 `Pending`**。`TradesOrderPaymentService` 判斷通道回傳的 `PaymentResultEntity.Status` 為 `Pending`，將本筆 `OrderSlaveFlow_StatusDef` 改為 `WaitingToPay`。mweb 讀取此值並回給 Worker。

### CreateRegularOrderProcessor 略過內部續期請求

續期建的是既有訂閱的新一期交易訂單。建單要求帶著內部排程來源，讓負責建立定期購主單的 Processor 識別這種請求。

`TradesOrderService` 將續期請求標為 `InternalSchedule`。`CreateRegularOrderProcessor` 檢查購物車的 `UserClientTrack.IsInternalSource`，值為 `true` 時直接返回。建單 Pipeline 另依 `context.IsFinish` 與例外處理決定後續 Processor 是否繼續。

<!-- endtab -->

<!-- tab 信用卡定期購沿用的結帳資料 -->

## 首次訂閱的 CheckoutInfo 如何交給本期金流

<div class="rpa-pay-diagram" role="img" aria-label="CreateRegularOrderProcessor 在首次訂閱時保存 ERPDB RegularOrder_CheckoutInfo。下一期由 GetRegularOrderProcessor 讀回，再由 PayProcessService 放入本期付款 Context，供 Nine1Payment、Stripe 或 Razer 取值。">

{% mermaid %}
flowchart TD
  A["首次訂閱<br>CreateRegularOrderProcessor"]
  B["ERPDB RegularOrder<br>RegularOrder_CheckoutInfo"]
  C["本期 GetRegularOrderProcessor<br>讀到購物車"]
  D["PayProcessContext<br>RegularOrderCheckoutInfo"]
  A -->|"GetCheckOutInfo 產出保存資料"| B
  B -->|"GetCheckOutInfo 讀回"| C
  C -->|"建立付款 Context"| D
  D -->|"沿用信用卡資料"| E["ArrangeDataProcessor<br>寫 PaymentInfo.CreditCardInfo"]
  D -->|"取客戶與付款方式"| F["StripePayChannelService"]
  D -->|"取卡片 Token 與聯絡資料"| G["RazerPayChannelService"]
{% endmermaid %}

</div>

### RegularOrder_CheckoutInfo 的保存與取用

自動續期沒有當次前台輸入的信用卡結帳資料。`GameBall`／`Nine1V2` 的流程在首次一般結帳時保存結帳資料，下一期再用同一張定期購主單讀回，讓付款通道取得本期要用的值。

`CreateRegularOrderProcessor` 使用 `GetCheckOutInfo` 產生資料，寫入 `ERPDB.dbo.RegularOrder.RegularOrder_CheckoutInfo`。續期時，`GetRegularOrderProcessor` 以主單 ID 透過 `RegularOrderService.GetCheckOutInfo` 將資料帶進購物車的 `RegularOrderCheckoutInfo`。`PayProcessService` 把該欄位放進付款 Context，並設定 `IsRegularOrderAutoGen=true`。

### Nine1Payment、Stripe 與 Razer 各自讀取的結帳資料

同一個保存欄位要供不同信用卡通道使用，各通道對續期授權或扣款需要的資料各不相同。付款流程依目前的通道與自動建單條件，從本期 Context 抽取適用欄位。

| 通道 | 取用條件與欄位 |
| --- | --- |
| 一般信用卡的 Nine1Payment 分支 | `ArrangeDataProcessor` 將保留的信用卡結帳資料放進 `PaymentInfo.CreditCardInfo`，供 `AuthProcessor` 授權 |
| Stripe | `IsRegularOrderAutoGen=true` 且 `RegularOrderCheckoutInfo` 有值時，`StripePayChannelService.GetPayExtendInfo` 將 `customer_id`、`payment_method` 與 `off_session=true` 加入付款參數。扣款結果以付款服務回應為準 |
| 馬來西亞 Razer 信用卡 | 自動建單、所選通道屬信用卡通道，且 `RegularOrderCheckoutInfo` 可讀出結帳資料時，`RazerPayChannelService` 將保留的 `credit_card_token` 放進 `card_token`，並帶入 `card_user_email`、`card_user_fullname`、`card_user_phone` |

<!-- endtab -->

<!-- tab Worker 回寫本期結果 -->

## RegularCreateOrderJob 與 Pending Job 如何回寫期別

<div class="rpa-pay-diagram" role="img" aria-label="RegularCreateOrderJob 依 mweb 建單回應與 OrderSlaveFlowStatus 更新 PostgreSQL regular_order_detail。Pending 由 RegularCheckPendingPaymentJob 帶商店 ID 和 TG Code 查 SCM，再比對本期 TS Code。">

{% mermaid %}
flowchart TD
  A["RegularCreateOrderJob<br>取得 mweb 回應"]
  A --> B{"API0001 且 Data.Status=Success？"}
  B -->|"否／無資料"| F["更新 regular_order_detail<br>記錄失敗與原因"]
  B -->|"是"| C{"OrderSlaveFlowStatus<br>為 WaitingToPay？"}
  C -->|"是"| P["本期記 Pending<br>保存 TG／TS"]
  C -->|"否"| S["本期記 Success<br>更新週期與 regular_order_map"]
  P -->|"Pending Job 查本期明細"| W["RegularCheckPendingPaymentJob<br>查 SCM 訂單"]
  W -->|"符合成功條件"| S
  W -->|"查無有效子單或狀態不符"| F
  W -->|"SCM 查詢拋出例外"| R["寫 Job log<br>本期維持 Pending"]
  classDef pending fill:#fff3d6,stroke:#d18b24,color:#5a3b10
  classDef good fill:#e5f7ef,stroke:#559776,color:#183b2d
  classDef fail fill:#fde8eb,stroke:#bf5760,color:#5e2528
  class P,W pending
  class S good
  class F fail
{% endmermaid %}

</div>

### TradesOrderService 回傳 OrderSlaveFlowStatus

Worker 收到 TG／TS 後，仍需要知道交易訂單是否待付款。建單 API 把目前的訂單流程狀態一起回傳，讓 Worker 能把交易識別碼和付款進度分開使用。

`TradesOrderService.GetAutoGenResponseEntity` 用 TG ID 查 `WebStoreDB.dbo.OrderSlaveFlow`，比對有效列的 `OrderSlaveFlow_TradesOrderGroupId`。`OrderSlaveFlow_StatusDef` 放入 API 的 `OrderSlaveFlowStatus`。會員畫面使用的是 `OrderSlaveFlow_StatusForUserDef`。

### RegularCreateOrderJob 如何依 API 回應更新 regular_order_detail

建單、付款與續期完成是不同的結果。Worker 先判定這次建單是否成功，再以訂單流程狀態區分本期可以結案或要留待付款確認。

以下狀態字串均以不分大小寫比對。

| mweb 回應的來源與判斷條件 | `RegularCreateOrderJob` 的回寫 |
| --- | --- |
| API 無回應或呼叫拋出被 Job 處理的例外、`ReturnCode` 不等於 `API0001`、`Data` 為空，或 `Data.Status` 不等於 `Success` | 將失敗與原因寫入本期 `regular_order_detail`，並更新定期購主單 |
| `ReturnCode=API0001`、`Data` 有值、`Data.Status=Success`，且 `Data.OrderSlaveFlowStatus=WaitingToPay` | 從 `Data` 取 TG ID、TG Code、TS Code，寫入 `rod_tg_id`、`rod_tg_code`、`rod_ts_code`，並設 `rod_create_order_status=1`、`rod_status=3`（Pending） |
| 通過相同的建單成功條件，且 `Data.OrderSlaveFlowStatus` 不等於 `WaitingToPay` | 在 `regular_order_detail` 將本期記為成功，推進主單週期，更新 `regular_order_map` 的最新期別對應 |

### RegularCreateOrderJob 寫入建單紀錄與贈品結果

建單結果與本期贈品結果各有排查需求。`RegularCreateOrderJob` 把 API 回應和逐項贈品結果分別保存，查贈品時可同時追到送入 API 的品項與前置庫存檢查略過的品項。

- **建單紀錄**。以本期明細識別碼關聯 `create_regular_log`，保存建單 API 結果與錯誤資訊。
- **贈品紀錄**。從 mweb 回應的 `Data.GiftResults` 及前置庫存檢查的略過清單取結果，寫入 `regular_order_detail_promotion`。

### RegularCheckPendingPaymentJob 查 SCM 並更新待付款期別

同一個 TG 可能包含多筆 TS，Worker 要確認的是本期保存的那筆子單。Pending Job 先查指定商店與交易群組，再用本期 TS Code 選出要判斷付款結果的銷售子單。

1. `RegularCheckPendingPaymentJob` 從本期 `regular_order_detail` 取 `rod_shop_id` 與 `rod_tg_code`，呼叫 SCM 的 `V2/SalesOrder/Get`。若 TG Code、TS Code 為空，或找不到本期對應的主單，Job 跳過該明細。
2. 從 SCM 回傳的子單清單取第一筆 `TSCode` 與本期 `rod_ts_code` 相同的子單，比對不分大小寫。
3. 依該子單的 `OrderStatus` 更新本期明細。狀態字串同樣不分大小寫。

   - **子單狀態為 `WaitingToShipping`、`ConfirmedToShipping` 或 `Finish`**。Job 將 `regular_order_detail` 的本期明細記為成功，推進主單週期，更新 `regular_order_map`。
   - **SCM 回傳空結果、查無本期 TS 或子單狀態不符**。Job 將本期明細記為失敗，寫入原因 `CreditCardFail`。
   - **SCM 查詢拋出例外**。Job 寫入錯誤 log，本期明細維持 Pending。

<!-- endtab -->

{% endtabs %}

<script>
document.addEventListener('DOMContentLoaded', () => {
  const tabs = document.getElementById('regular-order-payment-api')
  const toc = document.getElementById('card-toc')
  if (!tabs || !toc || typeof btf === 'undefined') return

  // Butterfly includes the headings in hidden tabs when updating the active link.
  const getEleTop = btf.getEleTop
  btf.getEleTop = element => {
    const hiddenTab = element.closest('#regular-order-payment-api .tab-item-content:not(.active)')
    return hiddenTab ? Infinity : getEleTop(element)
  }

  // Open the native tab before Butterfly scrolls to the heading.
  toc.addEventListener('click', event => {
    const link = event.target.closest('.toc-link')
    if (!link || !link.hash) return
    const heading = document.getElementById(decodeURI(link.hash).slice(1))
    const hiddenTab = heading?.closest('#regular-order-payment-api .tab-item-content:not(.active)')
    if (!hiddenTab) return
    tabs.querySelector('.nav-tabs button[data-href="' + hiddenTab.id + '"]')?.click()
  }, true)
})
</script>
