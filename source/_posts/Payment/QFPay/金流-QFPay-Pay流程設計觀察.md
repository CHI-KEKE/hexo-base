---
title: PMW 如何組出 QFPay 付款網址
date: 2026-07-01 16:00:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/QFPay/Pay/landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/QFPay/Pay/landing.png
tags:
toc:
toc_number:
comments :
---

{% tabs qfpay-hosted-checkout %}

<!-- tab QFPay 付款全貌 -->

<style>
#article-container .qfpay-pay-diagram { max-width: 100%; overflow-x: auto; }
@media (max-width: 600px) {
  #article-container .qfpay-pay-sequence svg { min-width: 620px; max-width: none; }
  #article-container [id^="qfpay-hosted-checkout-"] table { width: 100%; table-layout: fixed; }
  #article-container [id^="qfpay-hosted-checkout-"] :is(th, td, td code) { overflow-wrap: anywhere; white-space: normal; }
}
</style>

## PMW 交出付款網址，瀏覽器才去 QFPay

<div class="qfpay-pay-diagram" role="img" aria-label="mweb 透過 PMW Pay 取得 QFPay 付款網址，瀏覽器開啟付款頁並回 mweb，mweb 再向 PMW 查詢。">

{% mermaid %}
flowchart TD
  M["91APP mweb<br>準備訂單與付款請求"]
  P["PMW QFPayPlugin.Pay<br>組付款網址"]
  B["91APP 結帳頁<br>交付網址給瀏覽器"]
  H["QFPay Hosted Checkout<br>處理付款"]
  R["91APP mweb PayChannelReturn<br>接住瀏覽器回站"]
  Q["PMW QFPayPlugin.QueryPayment<br>整理查詢結果"]
  E["QFPay 交易查詢 API"]
  M -->|"POST Pay"| P
  P -->|"2003 + Redirect"| B
  B -->|"瀏覽器開付款頁"| H
  H -->|"瀏覽器依付款結果回站"| R
  R <-->|"TGCode／查詢結果"| Q
  Q <-->|"送查詢／回交易資料"| E
  classDef checkout fill:#e8f1fc,stroke:#4169a6,color:#17253b
  classDef middleware fill:#f0eafa,stroke:#71539e,color:#2c1f41
  classDef vendor fill:#eaf5ef,stroke:#47765e,color:#1e3829
  class M,B,R checkout
  class P,Q middleware
  class H,E vendor
{% endmermaid %}

</div>

「我需要網址，為了學術用途。」mweb 說完便把訂單號、金額和回站網址交給 PaymentMiddleware（PMW）。他趕著把消費者送去結帳，手上就差一個 QFPay 付款頁的地址。

「所以付款的事都交給 QFPay 了？」

「什麼都!?」`QFPayPlugin.Pay` 把收到的資料攤開。mweb 把資料 `POST` 到 PMW 的 `Pay/{payMethod}_{payChannel}/{tgCode}`，再由 PMW 分派給這支外掛。外掛在 PMW 內整理付款欄位、算簽名、組網址並寫 log，最後交回 `2003` 和 `Redirect`。

我剛要喊付好了，PMW 把回應翻到 `TransactionId` 那行。空的。現主時，mweb 只拿到一張去付款頁的門票，消費者還在商店的結帳頁。

### 瀏覽器開啟 QFPay 付款頁，回站後由 mweb 查結果

<div class="qfpay-pay-diagram qfpay-pay-sequence" role="img" aria-label="PMW 回 2003 後由瀏覽器以 GET 開啟 QFPay。完成或失敗時使用對應回站網址，兩個欄位目前由 mweb 填同一個入口。">

{% mermaid %}
sequenceDiagram
  participant B as 瀏覽器
  participant M as mweb
  participant P as PMW
  participant Q as QFPay
  B->>M: 送出結帳
  M->>P: POST Pay
  P->>P: QFPayPlugin.Pay 簽名並組網址
  P-->>M: 2003 + Redirect + Web / App 網址
  M-->>B: 交付付款網址
  B->>Q: GET Hosted Checkout
  alt QFPay 以成功網址回站
    Q-->>B: return_url
  else QFPay 以失敗網址回站
    Q-->>B: failed_url
  end
  B->>M: PayChannelReturn
  M->>P: QueryPayment
  P->>Q: 查詢交易
  Q-->>P: 交易查詢結果
  P-->>M: 回傳付款狀態
{% endmermaid %}

</div>

瀏覽器照著 `WebPaymentUrl` 開門，要是店家開了幾種支付方式，信用卡和電子錢包選項便一湧而上，好一組迎賓小組。畫面怎麼排、能選哪些方式，交給 QFPay 付款頁和商戶設定。App 端接的是 `AppPaymentUrl`，目前外掛把兩個欄位都填成同一條網址。

我在門口等消費者回來。QFPay 依付款結果選回站欄位，mweb 的 `QFPayPayChannelService.GetPayExtendInfo` 給了兩個欄位同一條網址。

- **付款成功**。QFPay 讓瀏覽器依 `return_url` 回站。
- **付款失敗**。QFPay 讓瀏覽器依 `failed_url` 回站。

Web 的兩條路都回到 mweb 的 `PayChannelReturn`。它請 `TradesOrderPaymentService.FinishPayment` 用這筆 `TGCode` 查付款。`notify_url` 是另一個入口，讓 QFPay 把非同步通知送到商戶指定的地址。

### Pay、QFPay 付款頁與 QueryPayment 各看哪個結果

「付款成功，我都看在眼裡。」我指著 Pay 的 log，一副剛巡完店的樣子。瀏覽器把空白的交易編號又翻給我看。我只看了一站，後面兩站我先默默潛水，等各自有結果再回來對帳。

- **PMW Pay** 一把網址交出來，`2003` 就可以下班了。這站看產網址的成功率及耗時，少一次等 QFPay HTTP 的時間。單測也可以直接餵資料，驗欄位轉換與回應。
- **QFPay 付款頁** 等瀏覽器拿著網址過來才開門。門打不開、參數有誤，或門一開就顯示 `QFSign_Error`，都要從這一站看起。
- **PMW QueryPayment** 拿 TGCode 去 QFPay 查交易。QFPay 就算回「查詢成功」，清單裡找不到這筆，外掛還是會說「等一下」，給一個 `2003`。查到回應和查到這筆付款成功，是兩筆要分開看的紀錄。

三個地方各有自己的成績單。要確認這筆錢有沒有進來，`PayChannelReturn` 查的是交易結果。瀏覽器那張門票得先過 QFPay 的第一關，商戶是哪一位？

[QFPay Hosted Checkout 官方規格](https://sdk.qfapi.com/integration/online-shop/checkout-integration/checkout) · [QFPay QueryPayment 深度分析](/2026/07/02/Payment-QFPay-QFPay-QueryPayment%E6%B7%B1%E5%BA%A6%E5%88%86%E6%9E%90/)

<!-- endtab -->

<!-- tab QFPay 商戶識別與簽名 -->

## QFPay 付款網址帶商戶代碼，PMW 留著簽名密鑰

<div class="qfpay-pay-diagram" role="img" aria-label="PMW 收到 X-Api-Code 和 X-Api-Key。商戶代碼進付款參數，密鑰留在 PMW 產生簽名，瀏覽器拿到商戶代碼和簽名。">

{% mermaid %}
flowchart TD
  C["mweb 的 X-Api-Code<br>商戶代碼"] -->|"填 appcode"| P["付款參數"]
  K["mweb 的 X-Api-Key<br>簽名密鑰"] -->|"留在後端計算"| S["PMW 產生 SHA256 簽名"]
  P -->|"包含 appcode 的原始欄位"| S
  P -->|"參數值編碼後放進網址"| U["瀏覽器收到付款網址"]
  S -->|"附上 sign"| U
  U -->|"開啟 Hosted Checkout"| H["QFPay 識別商戶並驗證請求"]
{% endmermaid %}

</div>

「哪一家商戶？先把名字報上來。」瀏覽器拿著付款網址到了 QFPay 門口。我湊過去偷瞄一眼，`appcode` 就寫在上頭。「我真是個低俗的人。」才講完，我又把脖子伸長一點，想看看另一把密鑰有沒有跟著出門。

「你問有的沒的幹嘛。」PMW 把 `X-Api-Key` 留在後端，手上只交出算好的 `sign`。QFPay 官網也叫商戶在伺服器端簽名。商戶識別碼可以進網址，簽名拿來核對請求，密鑰由後端保管。 [QFPay Hosted Checkout 的簽名與導轉規格](https://sdk.qfapi.com/integration/online-shop/checkout-integration/checkout#example-signature--redirect)

| 名稱 | 放在哪裡 | 在這一步做什麼 |
| --- | --- | --- |
| `X-Api-Code` | mweb 呼叫 PMW 的 Header，之後成為網址裡的 `appcode` | 識別商戶，且 `appcode` 本身會參與簽名 |
| `X-Api-Key` | mweb 呼叫 PMW 的 Header，留在後端 | PMW 產生 SHA256 簽名時使用 |
| `sign` | 付款網址參數 | 帶著後端算好的簽名去 QFPay |

瀏覽器何德何能，手上只有一條網址，進門要報的商戶代碼和要交的簽名就都備齊了。我順手把網址抄去問 PMW，它翻開桌上第一份稿子。欄位名稱認得出來，裡面的空格卻好端端地待在原地。

<!-- endtab -->

<!-- tab PMW 組付款網址 -->

## PMW 用 Raw 字串簽名，用 URL 編碼組付款網址

<div class="qfpay-pay-diagram" role="img" aria-label="同一份已排序的付款欄位分兩路。Raw 值用來簽名，編碼後的值用來組付款網址，簽名算好才附上。">

{% mermaid %}
flowchart TD
  E["QFPayCreatePaymentRequestEntity"] -->|"取欄位名稱並排序"| D["GetPayloadToDictionary"]
  D -->|"GetPayloadString(false) 略過空值"| R["Raw，保留欄位原值"]
  D -->|"GetPayloadString(true) 略過空值"| C["URL 編碼，逐欄編碼欄位值"]
  R -->|"使用原值產生簽名"| S["GenerateSha256Signature"]
  C -->|"接到 checkstand 付款頁"| U["payPageUrl"]
  S -->|"算好再附上 sign"| U
{% endmermaid %}

</div>

PMW 拿著同一份 `QFPayCreatePaymentRequestEntity` 開了兩張稿。我心想，同一份資料寫兩遍又沒什麼好處，他還真有空。第一張照原樣拿去簽名，第二張得給瀏覽器用。回站網址裡原本就藏了一個 `&`，整包塞進付款參數之前，那個 `&` 得讓瀏覽器看成欄位值的一部分。

兩張稿子先共用一份名單。`GetPayloadToDictionary` 依 `JsonPropertyName` 取欄位名並排序，`GetPayloadString` 會略過空值，再照用途交出兩份字串。

- **Raw 簽名稿**。`GetPayloadString(..., false)` 照抄欄位值，留給 PMW 算簽名。
- **URL 編碼稿**。`GetPayloadString(..., true)` 編碼各欄的值，欄位之間的 `&` 照留，整串交給瀏覽器。

這個一份名單抄兩遍的精神狀態，等看到回站網址就懂了。

| PMW 傳入的原值 | `WebUtility.UrlEncode` 產出的欄位值 |
| --- | --- |
| `return_url`<br>`https://shop.example/V2/Return?shopId=2&k=demo` | `https%3A%2F%2Fshop.example%2FV2%2FReturn%3FshopId%3D2%26k%3Ddemo` |
| `txdtm`<br>`2026-07-01 01:05:00` | `2026-07-01+01%3A05%3A00` |

「那最後這個 `sign` 呢？」我把它推回第一張稿子，想叫 PMW 現在就填。PMW 問我值是多少，我偏要它先簽一次再告訴我。

「還在皮。」它把 `sign` 那格推回來。`GetPayloadString` 會略過這個尚未填值的欄位。簽名算好，才用 `&sign=...` 把結果附到網址最後。

```csharp
var fields = GetPayloadToDictionary(qfPayPayload);
var raw = GetPayloadString(fields, false);
var encoded = GetPayloadString(fields, true);
var signature = GenerateSha256Signature(raw, apiKey);
var payPageUrl = $"{payUrl}{encoded}&sign={signature}";
```

網址出得去，付款頁進得來。瀏覽器收到帶 `/checkstand/#/?…` 的網址就開頁面，`#` 後面那串由付款頁讀取。PMW 從設定拿 Hosted Checkout 的主機，像 `https://openapi-hk.qfapi.com/checkstand/#/?…` 這種網址就把欄位接在 `?` 後面。剛才那個空格在路上變成 `+`，接收端要照這種表單編碼還原才會得到同一個值。付款頁如果只回 `QFSign_Error`，先對照送出和解析後的欄位值，再核對原始參數。這樣才知道兩邊拿來算的是哪份稿。

<!-- endtab -->

<!-- tab QFPay 欄位與 PMW 回傳 -->

## mweb 交給 PMW 的欄位如何變成 QFPay 付款網址

<div class="qfpay-pay-diagram" role="img" aria-label="mweb 提供訂單和付款資料，PMW 依 Hosted Checkout 規格組網址並回傳 2003。瀏覽器跟著網址開付款頁，另一條後端路徑用 REST Header 查交易。">

{% mermaid %}
flowchart TD
  M["mweb PaymentMiddlewareService"] -->|"付款欄位與憑證"| P["PMW Pay"]
  P -->|"2003 + Redirect"| W["mweb 結帳頁"]
  W -->|"GET 付款網址"| H["QFPay Hosted Checkout"]
  R["PMW QueryPayment"] -->|"表單 + X-QF-* Header"| E["QFPay REST 查詢 API"]
{% endmermaid %}

</div>

拿一筆 `HKD 10.99` 的訂單 `TG-EXAMPLE-01` 給 PMW。`PaymentMiddlewareService` 先帶來 QFPay 這邊應收的金額，購物金、禮物卡等其他付款分攤已先扣掉。`QFPayPlugin.Pay` 接過 `Amount = 10.99`，乘以 100 再轉 `int`，留在付款網址上的就是 `txamt=1099`。

「加碼！多買一元呢？」我手才伸出去，PMW 已經把另一個數字算好。若送來的 `Amount` 是 `11.99`，換出來就是 `1199`。桌上這張仍是 `1099` 的訂單，我們繼續跟它走。

### QFPay Hosted Checkout 的付款、回站與到期欄位

「下午一點零五分。」mweb 要是把這個時間交給 PMW，`OrderDateTime` 會經過 `yyyy-MM-dd hh:mm:ss`，網址上會寫成 `01:05:00`。我拿著那張紙去和官方規格對，規格寫的是 24 小時制 `HH:mm:ss`。一眼望去少的只有一個大寫，下午一點就給它寫成凌晨一點了。 [QFPay Hosted Checkout 欄位規格](https://sdk.qfapi.com/integration/online-shop/checkout-integration/checkout#request-parameters)

| QFPay 閱讀的欄位 | PMW 怎麼帶入 |
| --- | --- |
| `appcode`、`sign_type`、`sign`、`paysource` | 取 `X-Api-Code` 當商戶代碼，固定 `sha256` 與 `91App_checkout`，最後附上算好的簽名 |
| `txamt`、`txcurrcd`、`out_trade_no`、`txdtm` | 分別來自 `(int)(request.Amount * 100)`、`request.Currency`、`request.TradesOrderGroupCode`、`ExtendInfo.OrderDateTime` |
| `return_url`、`failed_url`、`notify_url` | 外掛分別讀 `ExtendInfo.ReturnUrl`、`FailedUrl`、`NotifyUrl`。QFPay 文件三欄皆列為必填 |
| `goods_name` | `ExtendInfo.GoodsName`。QFPay 列為選填、最多 64 字，實體註解另註記勿帶特殊字元 |
| `mchntid`、`txzone`、`lang` | 分別讀 `ExtendInfo.Mchntid`、`TimeZone`、`Lang`。代理商情境需帶 `mchntid`，最多 16 字。時區註解預設 `+0800`。語言可帶 `zh-hk`、`zh-cn` 或 `en` |
| `expired_time`、`checkout_expired_time` | 分別讀 `ExtendInfo.ExpiredTime`、`CheckoutExpiredTime`。前者是 QR Code 的有效分鐘數，規格為 5 至 120 分鐘。後者在 mweb 是 UTC Unix 毫秒的到期時刻 |

我還想叫那兩個「到期」一起下班，mweb 才翻出 `GetPayExtendInfo`。`expiredTime` 算的是有幾分鐘，`checkoutExpiredTime` 算的是現在的 Unix 毫秒加上逾時秒數乘以 `1000`。一個給 QR Code 一段時間，一個給結帳頁一個關門時刻。

到了通知地址那一格，我本來等 mweb 報名字。這一欄由 `QFPayPlugin.Pay` 從收到的 `ExtendInfo.NotifyUrl` 取值，有值才組進付款網址。要找非同步通知的接收端，就沿著商戶提供給 QFPay 的通知地址查。

### PMW 的 Redirect 回應與瀏覽器的 Hosted Checkout GET

「兩條網址，還有一個 `POST`。這陣仗是要表單出征吧？」我伸手去拿 `RedirectHttpMethod`。mweb 的 `checkout.provider.tsx` 先看從哪個入口結帳，再挑 PMW 回應裡的網址。

- **Web 結帳**。瀏覽器拿 `WebPaymentUrl`，用 `window.location.href` 開啟 QFPay 付款頁。
- **App 結帳**。App 內的結帳頁拿 `AppPaymentUrl`，也用 `window.location.href` 開頁。

「你只是想臭人家吧。」瀏覽器指了指 PMW 交來的 `RedirectHttpMethod`。`QFPayPlugin.Pay` 的回應確實填 `POST`。結帳前端的 QFPay 分支用網址導頁，`redirectByForm` 那條由其他指定金流使用。QFPay 的 Hosted Checkout 規格也寫 `GET`。 [Hosted Checkout Endpoint 與 Method](https://sdk.qfapi.com/integration/online-shop/checkout-integration/checkout#api-request)

```json
{
  "RequestId": "REQ-EXAMPLE-01",
  "ReturnCode": "2003",
  "ReturnMessage": "付款頁面成功產出",
  "TransactionId": "",
  "TradesOrderGroupCode": "TG-EXAMPLE-01",
  "Action": {
    "Action": "Redirect",
    "WebPaymentUrl": "https://qfpay.example/checkstand/#/?out_trade_no=TG-EXAMPLE-01&txamt=1099&sign=SIGN",
    "AppPaymentUrl": "https://qfpay.example/checkstand/#/?out_trade_no=TG-EXAMPLE-01&txamt=1099&sign=SIGN",
    "RedirectHttpMethod": "POST"
  },
  "ExtendInfo": {
    "paymantPageUrl": "https://qfpay.example/checkstand/#/?out_trade_no=TG-EXAMPLE-01&txamt=1099&sign=SIGN"
  }
}
```

輪到 `QueryPayment`，PMW 才把表單編碼的 body 帶去 QFPay 的交易查詢 API。它用 `GetQFPayHeader` 組 `Content-Type: application/x-www-form-urlencoded`、`X-QF-APPCODE`、`X-QF-SIGN` 和 `X-QF-SIGNTYPE: SHA256`。網址裡那組參數剛才是讓瀏覽器進付款頁，這組 Header 現在是讓後端查交易。

「我需要網址。」mweb 終於把學術用途收了起來。PMW 指了指回應。「網址給了。要問錢進來沒有，報 TGCode，我幫你查。」

<!-- endtab -->

{% endtabs %}
