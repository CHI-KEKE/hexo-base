---
title: 金流 FlowType 決策機制
date: 2026-06-25 17:00:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/landing.png
tags:
    - 金流
    - 訂單
toc:
toc_number:
comments :
---

{% tabs 金流-FlowType %}

<!-- tab 結帳全貌 -->

<style>
#article-container .flowtype-diagram { max-width: 100%; overflow-x: auto; }
@media (max-width: 600px) {
  #article-container .flowtype-sequence svg { min-width: 520px; max-width: none; }
#article-container [id^="\91d1\6d41-flowtype-"] table { width: 100%; table-layout: fixed; }
#article-container [id^="\91d1\6d41-flowtype-"] :is(th, td, td code) { white-space: normal; overflow-wrap: anywhere; }
}
</style>

## 一筆結帳怎麼找到付款流程？

「刷 Stripe。這單可以送了吧？」我按下確認下單。Cart 接過購物車，從裡面翻出付款方式 `CreditCardOnce_Stripe`，順手把 `ThirdPartyProcess` 也寫進結帳資料。mweb 拆開一看，連自己要跑哪條 Pipeline 都有人先填好了。

「蛤？付款方式是我選的。這條路又是誰選的？」

<div class="flowtype-diagram" role="img" aria-label="Cart 傳送付款方式與 FlowType 給 mweb，mweb 執行 Pipeline，第三方付款分支可交給 PMW">

```mermaid
flowchart TD
    U["消費者確認下單"] --> C["Cart　決定 PayProcessFlowType"]
    C -->|"結帳 context"| M["mweb　選 Processor Pipeline"]
    M -->|"第三方付款分支"| T["ThirdPartyProcess"]
    M -->|"各付款方式的 Pipeline"| D["例如 CreditCardProcess 或 LinePayProcess"]
    T -->|"依付款服務設定"| P["PaymentMiddleware"]
    P -->|"交給對應 Plugin"| G["外部金流"]
    P -.->|"ReturnCode 與付款動作"| T
    classDef entry fill:#fff0dc,stroke:#a65a11,color:#22252b
    classDef decision fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef executor fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class U entry
    class C,M decision
    class T,D,P,G executor
```

</div>

Cart 把 `PayProfileType` 和 `PayProcessFlowType` 一起交給 `CompleteForNewCartV2`。Controller 把請求轉成 `PayProcessContextEntity`，送進成單流程。到了 `PayProcessService.CreateTradesOrder`，mweb 才拿 `context.PayProcessFlowType` 找出要跑的 Processor Pipeline。

現主時，Cart 手上這兩格各有各的用處。付款選項叫 `CreditCardOnce_Stripe`，mweb 這次走的路叫 `ThirdPartyProcess`。mweb 選定 Pipeline 後，才輪到各步驟整理成單資料、建立訂單和送付款。

我看了一眼隊伍。「一筆 Stripe 何德何能，連購物車計價、拆單跟轉 ERP 都出動了？」這份 mweb 原始碼的 `RegisterThirdPartyProcess` 登記了 **36 個 Processor**。付款是其中一站，前後還有訂單與優惠等工作。

「那 3D 驗證、跳轉、付款失敗呢？」我還在旁邊追。Pipeline 和各付款分支會決定後續怎麼處理，付款回傳及 `QueryPayment` 也有自己的入口。成單端拿到的 3D 結果，還要按付款方式交回前端。

[原稿結帳全貌圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/1-what-is-flowtype.png)

<!-- endtab -->

<!-- tab Cart 決定 FlowType -->

## Cart 何時把付款方式換成 FlowType？

我剛按下結帳，Cart 的 `POST /api/checkouts/complete` 就把請求交給 `CheckoutController.Complete`。成單迎賓小組一字排開，先併入舊的結帳 context，再計算購物車付款限制。輪到 `GetPayDataProcessor` 時，我選的付款方式才被拿出來對照。

<div class="flowtype-diagram flowtype-sequence" role="img" aria-label="消費者送出結帳，Cart 依序處理 context、付款限制、付款方式與快取，再呼叫 mweb">

```mermaid
sequenceDiagram
    participant U as 消費者
    participant C as Cart
    participant M as mweb
    U->>C: POST /api/checkouts/complete
    C->>C: 合併 context，計算付款限制
    C->>C: GetPayDataProcessor 設定付款方式與 FlowType
    C->>C: 更新或清除快取，檢查取貨門市
    C->>M: POST CompleteForNewCartV2，帶結帳 context
    M->>M: 依 FlowType 執行 Pipeline
    M-->>C: 成單 API 結果
    C-->>U: 結帳結果
```

</div>

1. `MergeRequestAndOldPayProcessContextProcessor` 先把請求和舊 context 併好。`CalculateShoppingCartPayPriceLimitProcessor` 接著算付款限制。
2. 「選的是哪一家？」`GetPayDataProcessor` 去看 `SelectedCheckoutPayTypeGroup.StatisticsTypeDef`。一般付款方式會填進 `PayProfileType`，超商 `StorePay` 則看配送方式，辨認是全家、7-ELEVEN、萊爾富還是 OK。
3. Cart 把 `PayProfileType` 交給 `AssignPayProcessFlowTypeAsync`。Stripe 走 `AssignPaymentMiddlewareCreditCardInfo`，把 `PayProcessFlowType` 填成 `ThirdPartyProcess`。
4. `UpdateOrClearCacheBeforeComplete` 更新或清除快取，Cart 在 Pipeline 跑完後檢查取貨門市，再由 `CheckOutService` 把 context POST 到 mweb。

「那我就不客氣了。」mweb 接過 context 就開始找 Pipeline。我以為 Cart 只送來一張付款選單，往下翻才看到它連 `ThirdPartyProcess` 都寫好了。

加碼！我把同一段結帳想成換選 LinePay。付款方式仍是 `LinePay`，`SwitchToThirdPartyProcessor / LinePay` 卻會改變結果。開關在商店設定裡默默潛水，`GetSwitchThirdPartySettingAsync` 一讀到它，Cart 手上就有兩條路。

| 付款方式或判斷 | Cart 填的 FlowType |
| --- | --- |
| Stripe、Razer、CheckoutDotCom、AsiaPay、KPay、Cybersource、EftPay、SwiftPass、Atome、2C2P、QFPay、PayMe，以及符合 `CommonThirdPartyPayType` 的類型 | `ThirdPartyProcess` |
| LinePay，商店開關可解析為 true | `ThirdPartyProcess` |
| LinePay，商店開關未啟用 | `LinePayProcess` |
| 台灣信用卡一次付清或分期 | `CreditCardProcess` |
| Apple Pay、Google Pay | `ApplePayProcess`、`GooglePayProcess` |
| ATM、超商取貨付款、貨到付款 | `AtmProcess`、`ShopProcess`、`CashOnDeliveryProcess` |
| 免費訂單、自訂離線付款 | `FreeOfChargeProcess`、`CustomOfflinePaymentProcess` |

「我這張選的明明是 LinePay。」我對著兩條路看了半天。Cart 把商店開關往桌上一放。付款方式那格沒動，換的是交給 mweb 的路。

[原稿 Cart 設定流程圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/2-where-to-set-flowtype.png)

<!-- endtab -->

<!-- tab PMW 選 Plugin -->

## 同一條 ThirdPartyProcess，PMW 怎麼知道要叫誰？

Stripe、Razer、CheckoutDotCom、EftPay 和 Atome 都排到 `ThirdPartyProcess`。我看隊伍走到 `ThirdPartyPayApiProcessor`，忍不住問：「這幾家你都包辦？」

「什麼都!? 我把付款交給 `TradesOrderPaymentService.ProcessPayment`。」Processor 把 context 往隔壁一推。`PaymentServiceFactory` 依商店和付款方式拿到付款服務。這筆如果選到 `PaymentMiddlewareProvider`，才輪到 `PaymentMiddlewareService.PaymentRequest()` 整理資料並送往 PMW。

<div class="flowtype-diagram" role="img" aria-label="第三方付款分支選到 PaymentMiddlewareProvider 時，由 PMW 按通道找到 Plugin，各 Plugin 回傳統一付款結果">

```mermaid
flowchart TD
    A["mweb　ThirdPartyPayApiProcessor"] --> B["按商店與付款方式選 PSP"]
    B -->|"選到 PaymentMiddlewareProvider"| C["組付款資料與 paymentPath"]
    C -->|"POST Pay，帶 paymentPath 與 TGCode"| D{"PMW 依 payChannel 找 Plugin"}
    D --> S["Stripe Plugin"]
    D --> R["Razer Plugin"]
    D --> O["其他金流 Plugin"]
    S --> V["回傳付款結果"]
    R --> V
    O --> V
    V -.->|"ReturnCode 與 PaymentAction"| C
    classDef control fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef destination fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class A,B,D control
    class S,R,O,V destination
```

</div>

「別把三家金流的流程和有的沒的都搬進來。把這次的 `paymentPath` 給我。」PMW 收下 `POST /api/v1.0/pay/{paymentPath}/{TGCode}`。一般付款直接用 `PayProfileType` 當 `paymentPath`。遇到走 PMW 的 Apple Pay 或 Google Pay，mweb 會把付款方式和收單行組成路徑。

「通道呢？付款方法呢？」`MiddlewareController.Pay` 把路徑拆開來看。有 `payMethod_payChannel` 就把兩個值都交給 `PluginDispatcher.Pay`。路徑只有 `payType`，就把它當成 `payChannel`，付款方法用 `Default`。Dispatcher 依 `payChannel` 叫出對應 Plugin，再把付款方法和請求交給它。

付款送得出去，結果回得進來。PMW 把 `ReturnCode` 和付款動作推回來。mweb 一看，「我都看在眼裡。現在是能直接收工、得帶人跳頁，還是要再等？」

| PMW 回覆 | mweb 整理後的付款狀態 |
| --- | --- |
| 成功且無付款動作 | `Success` |
| `WaitingToPay` 搭配 `Redirect` | `Redirect`，帶回跳轉網址與方法等資料 |
| `WaitingToPay` 搭配 `Pending` | `Pending` |
| 其餘分支 | `Fail`，由付款服務處理錯誤訊息及失敗分類 |

「我需要網址，為了學術用途。」收到 `Redirect` 的 mweb 伸手接網址。`PaymentMiddlewareService` 把 `PaymentAction` 的網頁或 App 付款網址、跳轉方法與送出資料放回結果。另一筆如果還在 `Pending`，它就留在等待狀態，免得被抹黑成付款失敗。

[原稿 PMW 路由圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/4-pmw-direct-routing.png) · [原稿共用 Pipeline 圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/5-thirdpartyprocess-to-pmw.png)

<!-- endtab -->

<!-- tab mweb 直連與獨立流程 -->

## 有自己的 FlowType，付款又是誰送出去？

「這張我自己辦。」商店未開啟第三方處理時，`LinePayProcess` 把 LinePay 的付款請求和跳轉接回自己的 Pipeline。街口接過 `JKOPayProcess`，送完付款還要等自己的 Callback。兩條 Pipeline 各自帶著需要的 Processor。

| 付款方式 | FlowType | 付款責任或後續分支 |
| --- | --- | --- |
| LinePay 直連 | `LinePayProcess` | mweb 先送 LinePay 付款請求，再接住跳轉與確認。 |
| 街口支付 | `JKOPayProcess` | mweb 送出付款後，等街口的 Callback 回來。 |
| 台灣信用卡 | `CreditCardProcess` | Cart 設定信用卡流程，現行程式指定 `Nine1Payment` Gateway |
| Apple Pay、Google Pay | `ApplePayProcess`、`GooglePayProcess` | 各自的付款 Processor 會看付款設定再找下游。選到 PMW 的分支會把付款交給 PMW。 |
| GlobalPay | `GlobalPayProcess` | mweb 接過共用名稱，再按 `GlobalPayInfo.PayType` 抽出信用卡、網路銀行或電子錢包 Pipeline。 |
| 國泰 Pay、PXPay、Aftee、icash Pay、悠遊付、寶雅 Pay | `CathayPayProcess`、`PXPayProcess`、`AfteePayProcess`、`icashPayProcess`、`EasyWalletProcess`、`PoyaPayProcess` | mweb 各自登記對應流程 |

「啊不就 GlobalPay？」我看 mweb 剛收起 `GlobalPayProcess` 的名單，又把信用卡、網路銀行、電子錢包全攤開。`PayProcessService.CreateTradesOrder` 把 `GlobalPayInfo.PayType` 接到流程名稱後面，才找得到對應 Pipeline。同一家金流還得再分三條，這個分流的精神狀態，我看到第二個名字才跟上。

我轉頭去找 Apple Pay。「手上都有 `ApplePayProcess` 了，還有事找 PMW？」Apple Pay 錢包往付款服務設定一指。台灣的 TapPay 串接情境會處理 Prime。現行 Apple Pay 有 TapPay、Nine1Payment 與 PMW 等分支，Google Pay Processor 在付款服務設定指向 PMW 時也會交出去。

「我拿著自己的流程名，照樣可以請別人送付款。」mweb 把付款交出去，我跟到付款服務那一站，才看見是誰接下對外呼叫。

[原稿直連與 PMW 比較圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/6-why-direct.png)

<!-- endtab -->

<!-- tab FlowType 遷移提案 -->

## 提案讓 mweb 決定自己的 Pipeline

「付款方式，Stripe。流程，`ThirdPartyProcess`。」Cart 把兩張單一口氣交過來。mweb 看著第二張，「連這張也幫我填？我如果改 Pipeline 名稱，還要請 Cart 跟著換。」目前 `GetPayDataProcessor` 持有這份對照，mweb 依收到的名稱找流程。

<div class="flowtype-diagram" role="img" aria-label="現況由 Cart 填入 FlowType，mweb 接到後選擇 Pipeline">

```mermaid
flowchart TD
    C["現況　Cart 的 GetPayDataProcessor"] -->|"PayProfileType 與 PayProcessFlowType"| M["mweb　依傳入欄位找 Pipeline"]
    classDef decision fill:#e6efff,stroke:#426eb4,color:#22252b
    class C,M decision
```

</div>

「把付款方式和決策用得上的設定交過來，流程名字我自己填。」提案是在 mweb 增加 `FlowTypeResolver`。Stripe 的路容易對，LinePay 得把商店開關一併納入決策，還要核對市場和付款服務設定有沒有在往返時走樣。

<div class="flowtype-diagram" role="img" aria-label="遷移提案由 mweb 讀取付款資料與商店設定，自行推導 Pipeline">

```mermaid
flowchart TD
    C["提案　Cart"] -->|"付款與結帳所需資料"| F["mweb　FlowTypeResolver"]
    S["決策所需的商店設定"] --> F
    F -->|"推導 PayProcessFlowType"| M["mweb　執行對應 Pipeline"]
    classDef decision fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef destination fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class C,S,F decision
    class M destination
```

</div>

「那舊欄位可以扔了吧？」我手才伸到一半，mweb 就把 `PayProcessFlowType` 按回桌上。「路都還沒對完，這樣就扔是玩過頭了。」

1. mweb 先加 resolver。對同一筆結帳比對舊欄位與新結果，尤其看 LinePay 開關兩側和 GlobalPay 的子類型。
2. 一致的案例核對完，再讓 mweb 用新推導結果，Cart 移除設定 FlowType 的 switch。Cart 仍照既有責任備好付款資訊。
3. 等 API 呼叫方都換過去，再從 request DTO 清掉 `PayProcessFlowType`。

「刷 Stripe。這單可以送了吧？」回到那筆付款，提案裡 Cart 拿來的是付款方式，mweb 把自己的流程名填好，照樣叫來原本那條 `ThirdPartyProcess`。

[原稿責任邊界圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/3-problem-of-responsibility.png) · [原稿摘要圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-Flowtype/summary.png)

<!-- endtab -->

{% endtabs %}
