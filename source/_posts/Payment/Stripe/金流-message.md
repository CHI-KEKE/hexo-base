---
title: PMW 金流付款失敗完整流程
date: 2026-06-28 11:00:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/landing.png
tags:
    
toc:
toc_number:
comments :
---

{% tabs PMW-Payment-Message %}

<!-- tab 兩條路徑 -->

<style>
#article-container .payment-message-diagram { max-width: 100%; overflow-x: auto; }
@media (max-width: 600px) {
  #article-container .payment-message-sequence svg { min-width: 600px; max-width: none; }
  #article-container [id^="pmw-payment-message-"] table { width: 100%; table-layout: fixed; }
  #article-container [id^="pmw-payment-message-"] :is(th, td, td code) { white-space: normal; overflow-wrap: anywhere; }
  #article-container #pmw-payment-message-5 table:first-of-type :is(th, td) { padding-inline: 5px; }
  #article-container #pmw-payment-message-5 table:first-of-type th:first-child { width: 30%; }
  #article-container #pmw-payment-message-5 table:first-of-type th:nth-child(2) { width: 30%; }
}
</style>

## 同一句「付款失敗」，是誰在說話？

「付款失敗，在哪裡看到的？」我問。「按下結帳就跳出來了。」隔壁又有人接話。「我的等到從 3D 驗證頁回來才跳。」我把兩個畫面放在一起，這才看到前端拿到的東西各有各的來路。

<div class="payment-message-diagram" role="img" aria-label="結帳直接失敗由 Controller 回錯誤碼給結帳彈窗，外部付款頁回站則由 PayChannelReturn 查詢結果並決定畫面。">

{% mermaid %}
flowchart TD
    U["消費者送出結帳"] --> P{"PMW 付款結果"}
    P -->|"當下回 Fail"| F["mweb 取消訂單並補償"]
    F --> C["成單 API 回錯誤碼與新結帳 key"]
    C --> X["CartClientApp 依錯誤碼顯示文案"]
    P -->|"需要外部付款或驗證"| R["瀏覽器前往金流頁"]
    R --> B["PayChannelReturn 查付款結果"]
    B -->|"成功"| G["訂購完成頁"]
    B -->|"其餘結果或例外"| V["PayChannelCallback 顯示後端文案"]
    classDef entry fill:#fff0dc,stroke:#a65a11,color:#22252b
    classDef control fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef failure fill:#fdecec,stroke:#a33f43,color:#22252b
    classDef endpoint fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class U entry
    class P,C,B control
    class F,X,V failure
    class R,G endpoint
{% endmermaid %}

</div>

現主時，查第一扇門要拿錯誤碼，查第二扇門要拿付款結果。第一扇門看的是成單 API 回來的 `ReturnCode`，第二扇門要跟著 `PayChannelReturn` 看 `ViewBag.Error` 最後拿到了什麼。

「兩張都叫 `ReturnCode`，我把它們放一起行不行？」Cart 把成單錯誤碼往桌上一放，PMW 又拿出一個 `3000`。第一個是結帳頁用來選處理方式的錯誤碼，第二個是付款查詢回來的狀態。它們各有各的收件人。

| 看哪一站 | 按結帳當下失敗 | 外部付款頁回站 |
| --- | --- | --- |
| 訂單與付款紀錄 | 第三方付款關閉為失敗，已建立的訂單走取消及補償 | 已建立的第三方付款紀錄供回站查詢，查詢入口會檢查 `WaitingToPay` |
| 前端拿到的內容 | 成單 API 的錯誤碼、訊息與重試用結帳 key | `PayChannelCallback` 收到後端準備的 `Message` 和 `RedirectUrl` |
| 決定顯示文案的地方 | `useErrorAction.tsx` 的錯誤碼對照 | Channel 的翻譯、付款服務的處理中文案或 Controller 的例外文案 |

我先挑四家對照。Stripe 用 `CreditCardOnce_Stripe`，Cybersource 用 `CreditCardOnce_Cybersource`，QFPay 用 `QFPay`。Razer 底下還帶著信用卡一次付清和分期，以及 `PayNow_Razer`、`OnlineBanking_Razer`、`TNG_Razer`、`Boost_Razer`、`GrabPay_Razer`，在第三方付款 Processor 都有處理入口。

[原稿兩條路徑](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/1-2-two-fail-path.png) · [原稿差異圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/2-diff-of-two-paths.png) · [原稿付款方式圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/5-pmw-paytypes.png)

<!-- endtab -->

<!-- tab 建單當下失敗 -->

## PMW 當場回 Fail，訂單先怎麼收拾？

「我才剛按結帳，哪來的訂單可以取消？」我追到 mweb。Cart 先把結帳資料 POST 給 `tradesOrderLite/CompleteForNewCartV2`。`CreateTradesOrder` 接手跑 `ThirdPartyProcess`，迎賓小組裡負責寫訂單的 `CreateTradesOrderProcessor` 已經先出手，付款還排在後面。

<div class="payment-message-diagram payment-message-sequence" role="img" aria-label="mweb 的第三方 Pipeline 先建立訂單，再請求 PMW 付款。當場失敗時先更新付款及補償，再由 Controller 回錯誤碼。">

{% mermaid %}
sequenceDiagram
    participant C as Cart
    participant M as mweb
    participant P as PMW
    C->>M: POST CompleteForNewCartV2
    M->>M: CreateTradesOrderProcessor 建立訂單
    M->>P: 透過付款服務送出 Pay
    P-->>M: 回付款失敗
    M->>M: 分類錯誤，關閉失敗付款並補償
    M->>M: ThirdPartyPayApiProcessor 拋付款例外
    M-->>C: ReturnCode、Message、新結帳 key
{% endmermaid %}

</div>

到了 `ThirdPartyPayApiProcessor`，它才讓 `TradesOrderPaymentService.ProcessPayment` 找付款服務。選到 `PaymentMiddlewareProvider` 的這筆，`PaymentMiddlewareService.PaymentRequest` 先接回 PMW 的結果，再請 Channel 填 `FailureStatus` 和 `Message`。通用的失敗種類是 `ThirdPartyPayReserveFail`，訊息則來自 `GetRequestPaymentErrorMessage` 的規則。

「什麼都要收回去？」我看服務把付款紀錄改成 `Fail` 並關閉，接著取消訂單，還得逐項處理外部購物金扣除、點數和 PromoCode Pool 名額。達到還券條件時會歸還優惠券，有首購權益時也會歸還。購物金、點數和有的沒的都有人接手，`ThirdPartyPayApiProcessor` 收到結果才拿 `FailureStatus` 與 `Message` 拋例外。

`TradesOrderLiteController` 接住例外，先把結帳排隊狀態切到 `Error`，再產生新的結帳 key。回到通用付款失敗那一支，它把例外種類接到錯誤碼後面，並把例外的訊息裝回 `Message`。Cart 再把 mweb 的 `ReturnCode`、`Message`、`Data` 對應成自己的 API 欄位。

```json
{
  "ReturnCode": "TradesOrderProcessStatusException_ThirdPartyPayReserveFail",
  "Message": "付款服務整理後的錯誤訊息",
  "Data": "<新的 checkoutUniqueKey>"
}
```

加碼！KPay 從回應的 `ExtendInfo.error_code` 辨識到 `1036` 或 `39701` 時，會分別交出 `CreditCardValidateFail`、`CreditCardNotSupported`。缺少可辨識的錯誤或其他情況，才拿通用分類。前面的取消和補償照走，後面彈窗收到的錯誤碼會換成對應的信用卡類型。

[原稿建單失敗流程](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/3-path1-fail.png)

<!-- endtab -->

<!-- tab 結帳彈窗 -->

## 結帳頁收到 Message，為什麼顯示的是通用文案？

「後端都寫好這句了，彈窗也是它管？」我拿著 JSON 去問前端。

「什麼都!? 我先看錯誤碼。」`useErrorAction.tsx` 翻到 `TradesOrderProcessStatusException_ThirdPartyPayReserveFail`，從 `client.shopping.shopping_cart.error.payment_reserve_fail` 取文案，再把 `client.shopping.shopping_cart.payment_method` 的譯名填進去。畫面上寫的是「付款方式付款失敗，請重新選擇付款方式」，原本的 `Message` 留在回應裡默默潛水。

<div class="payment-message-diagram" role="img" aria-label="結帳錯誤碼交給 useErrorAction 選文案，錯誤的 Data 交給 XState 更新結帳 key。">

{% mermaid %}
flowchart TD
    A["Cart 成單 API 錯誤回應"] -->|"errorCode"| H["useErrorAction.tsx"]
    H --> I["通用 i18n 文案"]
    I --> D["結帳彈窗"]
    A -->|"Data 對應 error.data"| S["checkout.machine.ts"]
    S --> K["更新 checkoutUniqueKey"]
    classDef control fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef endpoint fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class A,H,S control
    class D,K endpoint
{% endmermaid %}

</div>

「那回應裡那串 key 呢？」我本來以為也要消失。XState 把 `error.data` 接過去，說「我都看在眼裡。」`checkout.machine.ts` 在符合的錯誤種類下把新 key 留作後續重試，通用付款失敗和 KPay 的兩種信用卡分類都在這份清單。

這個通用失敗條目也沒有附 `BackToCarts` 的 `actionHint`。我在彈窗上找了一圈，這條規則沒有安排「返回購物車」的動作。直接送出結帳失敗時，先看 `useErrorAction.tsx` 對這個錯誤碼安排了什麼。

<!-- endtab -->

<!-- tab 付款頁回站 -->

## 第三方付款頁帶瀏覽器回來，mweb 還要查什麼？

「到了。」瀏覽器從金流頁回來。

「錢到了？」

「人回來了。」`PayChannelReturn` 拿到回站資料，手已經伸向 `FinishPayment`。付款送得出去，結果還得查回來。Stripe 3DS 或 QFPay 的外部付款頁都可能走這扇門，`FinishPayment` 會找已有的第三方付款紀錄，確認狀態可供這次查詢，再請 PMW 回結果。

<div class="payment-message-diagram payment-message-sequence" role="img" aria-label="瀏覽器由金流頁回到 mweb，FinishPayment 查 PMW，mweb 再依查詢結果轉址或傳訊息給回站 Dialog。">

{% mermaid %}
sequenceDiagram
    participant B as 瀏覽器
    participant M as mweb
    participant P as PMW
    B->>M: PayChannelReturn
    M->>M: 查第三方付款紀錄與狀態
    M->>P: FinishPayment 查付款結果
    P-->>M: ReturnCode 與付款資料
    M->>M: Channel 選文案，付款服務處理結果
    alt 付款成功
        M-->>B: 轉往訂購完成頁
    else 待確認、失敗或例外
        M-->>B: PayChannelCallback 的 Message 與 RedirectUrl
    end
{% endmermaid %}

</div>

這次是瀏覽器回站，`FinishPayment(..., isFromWorker: false)` 先照 `WaitingToPay` 的條件取付款紀錄。`PaymentMiddlewareService.QueryPayment` 拿到 PMW 回應後呼叫 `payChannelService.GetErrorMessage`，`FinishPayment` 再依結果處理，必要時把訊息換掉。

「看到 `2003`，我回購物車重結一次？」我手又要往購物車指。mweb 把手撥開。「先別把還在處理的付款抹黑成失敗。」回站查到 `2003` 這類走一般等待分支的結果，`FinishPayment` 會改用自己的 `OrderInProcessing` 文案。

「逾時跟失敗不是都回購物車？」我又問。Controller 的去向會合到同一頁，服務手上的單卻各有處理方式。`3000` 走失敗關閉，`2001` 交給逾時流程，第三方付款紀錄的 `IsClosed` 在逾時支線設為 `false`。

| Controller 收到的結果 | 畫面內容 | 確認後去向 |
| --- | --- | --- |
| `0000` Success | 直接轉址 | `/V2/Pay/Finish/` |
| `3000` Failed 或 `2001` Expired | `paymentResult.Message` | `/V2/ShoppingCart/Index`，帶 `err=PaymentFail` |
| `2003` WaitingToPay、`2004` Authorized 或其餘一般結果 | `paymentResult.Message`。一般等待分支會由付款服務給 `OrderInProcessing` | `/V2/TradesOrder/TradesOrderList`，帶 `err=PaymentWaitingToPay` |
| 訂單付款狀態類例外 | `PaymentInConfirmation` | 訂單列表，帶 `err=OrderProcessing` |
| 重複請求例外 | `PaymentInConfirmation` | 訂單列表，帶 `err=DuplicateRequest` |
| 其他例外 | `PaymentInConfirmation` | 訂單列表，帶 `err=PaymentException` |

「我需要網址，為了學術用途。」回站 Dialog 開口要的是真要跳的網址。`PayChannelCallback.cshtml` 把 `ViewBag.Error` 和 `ViewBag.ErrorRedirectUrl` 放進 `window.nineyi.ServerData`。桌面和手機版載入時就開 Dialog，直接擺出 `serverData.Message`，關閉鈕隱藏，按「確認」才照 `RedirectUrl` 跳轉。

[原稿回站流程](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/4-path-2-fail.png) · [原稿回站去向圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/7-query-frontend-redriectTo-pages.png)

<!-- endtab -->

<!-- tab 各家金流文案 -->

## 各家金流直接失敗與 PayChannelReturn 回站的文案

| 金流 | 結帳直接失敗 | 回站失敗或逾時 |
| --- | --- | --- |
| Stripe | 前端共用文案 | **直接讀後端**<br>`3000` / `2001` 皆依 Stripe 錯誤碼顯示卡片資訊有誤、3DS 驗證失敗或卡片被拒 |
| Razer | 前端共用文案 | **直接讀後端**<br>`3000` 付款失敗<br>`2001` 空字串 |
| QFPay | 前端共用文案 | **直接讀後端**<br>`3000` 付款失敗<br>`2001` 付款逾時 |
| Cybersource | 前端共用文案 | **直接讀後端**<br>`3000` 付款失敗<br>`2001` 付款失敗 |
| KPay | **前端專用翻譯**<br>`1036` 信用卡驗證失敗<br>`39701` 不支援信用卡<br>其餘用前端共用文案 | **直接讀後端**<br>`3000` 付款失敗<br>`2001` 空字串 |

- **直接失敗由前端選字。** 第三方付款建單直接失敗時，`useErrorAction.tsx` 依 API 的 `errorCode` 查前端翻譯。**前端共用文案**是「付款方式付款失敗，請重新選擇付款方式」（`payment_reserve_fail`）。KPay 在表中兩個代碼旁列的是文案語意，對應的翻譯鍵分別為 `credit_card_validate_failed` 和 `not_support_credit_card_error_msg`。
- **回站失敗由後端給字。** `PayChannelReturn` 把 `paymentResult.Message` 交給回站彈窗，彈窗直接顯示 `serverData.Message`。表中的 `3000` 與 `2001` 都會回購物車。收到空字串時，彈窗的訊息欄留空。若查詢走到一般等待分支，`FinishPayment` 會改給後端共用的「訂單處理中」（`OrderInProcessing`）。Controller 捕捉例外時會改給 `PaymentInConfirmation`。查詢成功 `0000` 直接轉址到完成頁。

### Stripe 回站如何用 `last_payment_error_code` 選文案

我拿同一個 `3000` 向各家 Channel 請教。Razer 回「付款失敗」，QFPay 回「付款失敗」，Cybersource 還是回「付款失敗」。輪到 Stripe，它把 `ExtendInfo` 又翻了一遍。

「`3000` 都在這裡了，另一個代碼何德何能還要再查？」`StripePayChannelService` 從 `ExtendInfo` 拿出 `last_payment_error_code`。卡片資料錯誤、3DS 驗證失敗和拒絕，各有自己的文案。找不到欄位時，它就交出卡片被拒。

| Stripe 的 `last_payment_error_code` | 後端翻譯鍵與文案 |
| --- | --- |
| `incorrect_cvc`、`invalid_cvc`、`incorrect_number`、`invalid_expiry_year` | `ErrorCardIncorrect`，「卡片資訊有誤，請確認後重新輸入」 |
| `payment_intent_authentication_failure` | `ErrorAuthenticationFailure`，「3DS 驗證失敗」 |
| 其他或缺值 | `ErrorCardDeclined`，「卡片被拒，請嘗試其他付款方式」 |

我又拿 `2001` 去問一圈。`QFPayPayChannelService` 把「付款逾時」交出來，`RazerPayChannelService` 桌上卻是空字串。「蛤？兩個都回購物車，文案還可以差這麼多？」Controller 把兩筆都指向購物車，彈窗照樣拿各家交來的 `paymentResult.Message`。

單看各家的 `GetErrorMessage`，其餘查詢碼在 Razer 回空字串，QFPay 回「訂單處理中」。`CybersourcePayChannelService` 對 `0000` 回空字串，其餘碼給「付款失敗」。實際回站走到成功轉址或一般等待分支時，以 `FinishPayment` 與 Controller 的結果為準。

兩個畫面都翻完，我差點淚崩。「所以只截一句付款失敗，還得問當時是哪個畫面？」先確認彈窗是結帳當下跳的，還是從付款頁回站才跳的，就知道該去翻 `errorCode` 還是 `paymentResult.Message`。

[原稿 Razer 文案圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-failMessage/6-razer-errorcodes-diff.png)

<!-- endtab -->

{% endtabs %}
