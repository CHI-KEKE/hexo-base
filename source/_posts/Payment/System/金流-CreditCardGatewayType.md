---
title: CreditCardGatewayType — 信用卡閘道路由機制
date: 2026-06-29 21:00:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/landing.png
tags:
toc:
toc_number:
comments :
---

{% tabs CreditCardGatewayType %}

<!-- tab 閘道與 FlowType -->

<style>
#article-container .gateway-diagram { max-width: 100%; overflow-x: auto; }
@media (max-width: 600px) {
  #article-container .gateway-sequence svg { min-width: 570px; max-width: none; }
  #article-container [id^="creditcardgatewaytype-"] table { width: 100%; table-layout: fixed; }
  #article-container [id^="creditcardgatewaytype-"] :is(th, td, td code) { white-space: normal; overflow-wrap: anywhere; }
}
</style>

## 刷一張信用卡，誰去請求授權？

「信用卡。結帳。」我按下去，Cart 馬上在 context 裡填了兩格。mweb 拿過來看了一眼，先用 `PayProcessFlowType` 找到要跑的 Pipeline，等輪到授權時，`CreditCardGatewayType` 才告訴相關 Processor 該走哪個閘道分支。

「蛤？同一張卡還要看兩個名字？」

<div class="gateway-diagram" role="img" aria-label="結帳先依 FlowType 選 Pipeline，CreditCardProcess 內再依 Gateway 分流，第三方付款另由付款服務設定決定。">

{% mermaid %}
flowchart TD
    U["消費者送出信用卡結帳"] --> C["Cart　設定結帳 context"]
    C -->|"傳給 mweb"| M{"mweb 依 FlowType 選 Pipeline"}
    M -->|"CreditCardProcess"| A["AuthProcessor 讀 Gateway"]
    M -->|"ThirdPartyProcess"| B["ThirdPartyPayApiProcessor"]
    A --> T["依 Gateway 選授權方法"]
    B --> P["依商店與付款方式選付款服務"]
    classDef trigger fill:#fff0dc,stroke:#a65a11,color:#22252b
    classDef control fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef endpoint fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class U trigger
    class C,M,A,B control
    class T,P endpoint
{% endmermaid %}

</div>

現主時，兩個名字各有工作。`CreditCardProcess` 讓 mweb 知道整條成單 Pipeline 怎麼跑。等 `AuthProcessor` 接到這筆訂單，閘道欄位才會影響它叫 TapPay、呼叫 Nine1Payment 的授權方法，還是把授權請求交去 `CreateAuth`。

| Gateway | 枚舉值 | 授權相關資料或用途 |
| --- | --- | --- |
| `NCCC` | `0` | 聯卡中心。信用卡授權分支會帶商店閘道的商家與端末資訊 |
| `TapPay` | `1` | TapPay 付款流程可使用 Prime，授權和卡資料走對應服務 |
| `Nine1Payment` | `2` | 九一金流。`CardToken` 是授權所需資料之一，context 另有 `IssuerBankCode` |
| `PaymentMiddleWare` | `3` | PMW。Stripe、CheckoutDotCom、KPay、Razer 等付款通常另由 `ThirdPartyProcess` 交給對應付款服務 |

我看 context 才剛出生，`CreditCardGatewayType` 已經有名字了。`PayProcessContextEntity` 初始把兩個 Gateway 欄位都設成 `NCCC`。按下新版 Cart 的台灣信用卡結帳後，Cart 還會再填一次，初始值這才換成這筆訂單真的要用的值。

「那寫著 `ThirdPartyProcess` 的呢？」mweb 抽出另一張單，拿去找 `ThirdPartyPayApiProcessor`。它下一站會查付款服務，和 `CreditCardProcess` 走到 `AuthProcessor` 是兩條各自登記的執行路徑。

[原稿授權路由圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/1-auth-routing.png) · [原稿閘道圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/2-4-psps.png) · [原稿 FlowType 與 PSP 關係圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/3-2-process-4-psp.png)

<!-- endtab -->

<!-- tab Cart 設定閘道 -->

## Cart 在哪裡寫入 CreditCardGatewayType？

「連刷下去要叫誰都包辦了？」我看 `GetPayDataProcessor` 一口氣填了付款方式、FlowType 和閘道。

「什麼都!? 我先把這筆單的資料備好，mweb 那邊才要做授權。」Cart 把 `OldPayProcessContext` 裝進請求，送到 `CompleteForNewCartV2`。mweb 用 `Request.ToTypedObject<PayProcessContextEntity>()` 收下 context，再交給 `CreateTradesOrder`。

<div class="gateway-diagram" role="img" aria-label="新版 Cart 依付款選項準備閘道資訊，再將 context 交給 mweb 的成單 API。">

{% mermaid %}
flowchart TD
    U["新版 Cart 結帳"] --> Q{"GetPayDataProcessor 看 PayProfileType"}
    Q -->|"台灣信用卡"| C["CreditCardProcess ＋ Nine1Payment"]
    Q -->|"第三方信用卡"| P["ThirdPartyProcess ＋ 組 Gateway 欄位"]
    Q -->|"Apple Pay"| A["ApplePayProcess ＋ 檢查錢包條件"]
    C --> M["mweb CompleteForNewCartV2"]
    P --> M
    A --> M
    classDef trigger fill:#fff0dc,stroke:#a65a11,color:#22252b
    classDef control fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef endpoint fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class U trigger
    class Q control
    class C,P,A,M endpoint
{% endmermaid %}

</div>

### 台灣信用卡、第三方信用卡與 Apple Pay

- **台灣信用卡。** 我選一次付清，`AssignCreditCardInfoAsync` 直接填 `CreditCardProcess` 和 `Nine1Payment`。就這份 Cart 程式來看，選一次付清或分期，都不用再去翻舊的 NCCC 回退表。
- **第三方信用卡。** 「店家原本用哪家？」`AssignPaymentMiddlewareCreditCardInfo` 把 `PayProfileType` 當 key，向 `ShopStaticSetting` 的 `PaymentServiceProvider` 群組找設定。查到值就解析成 `OriginalCreditCardGatewayType`，查不到就填 `PaymentMiddleWare`。
- **第三方信用卡的本次值。** Cart 把原始設定留在 `OriginalCreditCardGatewayType`。本次有閘道欄位時，會另行解析為 `CreditCardGatewayType`，沒帶時就沿用原始值。允許的付款方式與閘道組合應由服務端政策確認。
- **Apple Pay。** 加碼！我換成 Apple Pay，Cart 先填 `ApplePayProcess`。若符合 Nine1Payment 請求條件而且有卡資料，`ArranageNine1PaymentInfo` 才設定 `Nine1Payment`。香港分支還會準備 PMW 錢包設定。

### mweb 查結帳資料時的 GetCreditCardGateway

舊的 `GetCreditCardGateway` 還在 mweb 的 `GetPayProcessDataProcessor` 裡。它跟著 `GetPayProcess` 跑。等到新版 Cart 送成單資料時，`CompleteForNewCartV2` 收的是已組好的 context。

「全域那張呢？」Processor 先看 `shopId = 0` 的 `CreditCard / PaymentServiceProviderSetting`。全域開關啟用、商店也沒有列在排除名單時，取全域指定的付款服務。設定缺席、未啟用、該店被排除或讀取全域設定失敗，便改查該店 `ShopDefault` 的 `CreditCard / PaymentGatewayType`。回來仍是空值時，才把 Gateway 填成 `NCCC`。

全域設定平時就在背景默默潛水，直到 `GetPayProcess` 真去翻它。看到 `NCCC` 初始值和舊流程的回退值，先對入口，再往後追這次成單是誰填的。

<!-- endtab -->

<!-- tab 授權前到成單 -->

## mweb 在哪幾個 Processor 看 Gateway？

我跟著 `CreditCardProcess` 一進門，迎賓小組先攔下 context。`CheckCreditCardProcessor` 看卡資料格式，`ArrangeDataProcessor` 再整理收單行。這一路會遇到六個 Processor，其中 `AuthProcessor` 還要分別處理商店閘道欄位和授權方法。

### 格式驗證、收單行與訂單 Secret

「這張我都看在眼裡。」`MapToTradesOrderProcessor` 把可用的卡欄位填進 `TradesOrderSecretItem`。它先看付款類型，再決定從 `TapPayCardInfo` 還是 `PaymentInfo.CreditCardInfo` 取資料。

| 關卡 | Gateway 怎麼影響這一步 |
| --- | --- |
| `CheckCreditCardProcessor` | 「卡資料拿來對格式。」`CheckCreditCardProcessor` 用 `context.CreditCardInfo` 驗卡。看到 TapPay 或 Nine1Payment，就讓這兩個 Gateway 略過這項檢查。 |
| `ArrangeDataProcessor` | 數位配送的信用卡單先被分到玉山收單（`808`）。其餘信用卡單若免徵且走 TapPay 或 Nine1Payment，Processor 才伸手取 `TapPayCardInfo.BankId` 或 `PaymentInfo.CreditCardInfo.IssuerBankCode`。其他條件下這段維持原值。 |
| `MapToTradesOrderProcessor` | `MapToTradesOrderProcessor` 手上有兩份卡資料。台灣信用卡的 TapPay 從 `TapPayCardInfo` 拿銀行、首末碼和識別碼，Nine1Payment 換翻 `PaymentInfo.CreditCardInfo`。這個 switch 對 NCCC 和 PMW 沒有各自的映射。 |
| Apple Pay 的 Secret 分支 | Apple Pay 拿著 Nine1Payment 走進來，Processor 另外叫 `GetCreditCardTradesOrderSecret`，拿 `PaymentInfo.CreditCardInfo` 組 Secret。 |

「銀行代號、卡號首末碼，還有的沒的都要帶去授權嗎？」我見到 `AuthProcessor` 才問。它先填 `paymentRequest.PaymentServiceProvider`，NCCC 或 TapPay 才查 `ShopPaymentGateway` 取 `GatewayName`、`MerchantId`、`TerminalId`。TapPay 另外填 `ProxyMerchantId`。

### AuthProcessor 選授權方法

| Gateway | 使用的方法 |
| --- | --- |
| `TapPay` | `GetPaymentResponseAndProcessAuthDataByTapPay` |
| `Nine1Payment` | `GetPaymentResponseAndProcessAuthDataByNine1Payment` |
| 其他值，共用 `default` | `PaymentService.CreateAuth(paymentRequest)`。請求內仍有 `PaymentServiceProvider`，以供下游處理。 |

「這條 `default` 何德何能，還得把別家帶下去？」我盯著那個分支。它只告訴我經過這個 Processor 的請求會呼叫 `CreateAuth`。一般的 Stripe 等付款早就從 `ThirdPartyProcess` 走到 `ThirdPartyPayApiProcessor`，得跟著那條路看誰接單。

### 快速結帳與定期購

後頭兩位也伸手要卡資料。`AfterOrderProcessor` 要組下次快速結帳會用的卡片顯示資料，`CreateRegularOrderProcessor` 要找下次定期購能用的付款憑據。Auth 結果回來後，兩位仍要各查自己的來源。

| Gateway | 快速結帳資料來源 | 定期購資料來源 |
| --- | --- | --- |
| TapPay、NCCC | `TapPayCardInfo` 的首碼、末四碼與效期 | 條件符合時用 `TapPayCardInfo` 的 Token、Key、識別碼與銀行資料 |
| Nine1Payment | `PaymentInfo.CreditCardInfo` 的首六碼、末四碼與效期 | 同個物件的 `CardToken`、`CardCode`、`IssuerBankCode`、`FirstSix`、`LastFour` |
| `PaymentMiddleWare` | `context.CreditCardInfo` 的 `Brand`、`CreditCardNo` 和 `CreditCardDate`，顯示卡號時經過遮罩 | `GetCreditCardDataBysCreditCardGateway` 在此分支無專屬 Token 組裝 |
| 未知值 | 記錄異常 Gateway，回空的快速結帳卡資料 | 此 helper 回傳初始化的空資料 |

「一個 Gateway，前面問卡格式，中間問怎麼授權，後面又來問定期購。」我看同一張單被攤了好幾次。這個每到一站就要再問一遍的精神狀態，等要改介面時才知道有多重要。

[原稿分流點圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/4-7-splits.png) · [原稿 Processor 矩陣](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/5-psp-different-in-this-splits.png)

<!-- endtab -->

<!-- tab PMW 卡資訊 -->

## 快速結帳拿的卡資訊，付款前後各在哪裡？

我跟著一筆 Stripe 訂單走到 `ThirdPartyPayApiProcessor`，以為得等 PMW 回來才看得到卡資料。Cart 卻從結帳 context 翻出 `CreditCardInfo`，說：「這格我送出去以前就有填。」

<div class="gateway-diagram gateway-sequence" role="img" aria-label="Stripe 的結帳卡資料可以在 Cart 組 context 時就出現，PMW 回付款結果，AfterOrderProcessor 使用 context 內的卡資料。">

{% mermaid %}
sequenceDiagram
    participant C as Cart
    participant M as mweb
    participant P as PMW
    C->>C: 組 Stripe 的 context.CreditCardInfo
    C->>M: 完成結帳，傳送 context
    M->>P: 付款請求（付款服務選到 PMW 時）
    P-->>M: ReturnCode、TransactionId、ExtendInfo
    opt 後續執行快速結帳資料組裝
        M->>M: AfterOrderProcessor 讀 context.CreditCardInfo
    end
{% endmermaid %}

</div>

Cart 的 `AssignPaymentMiddlewareCreditCardInfo` 會為 Stripe、KPay 等有對應 case 的方式組 `context.CreditCardInfo`。隨後 mweb 選到 PMW 的付款服務時，`PaymentMiddlewareService` 接回 `ReturnCode`、`TransactionId` 和 `ExtendInfo`。不同通道和快速結帳流程仍可能各自補資料，單看 `CreditCardInfo` 裡已有值，還讀不出付款結果。

「授權送得出去，結果回得進來。」我把卡資料和結果放在桌上。前一份讓 `AfterOrderProcessor` 能組卡組織、遮罩卡號與效期，後一份讓付款流程處理交易回應，兩份都得各就各位。

等我問發卡行叫什麼，`GetCreditCardIssuer` 翻了一圈，只找到 TapPay、Nine1Payment 和 NCCC 的取值。PMW 在這個 helper 沒有自己的分支，回傳值可能是空字串。「先別把這張卡抹黑成沒有發卡行。」我把卡資料往回一推，得先問現在取的是哪個欄位。

[原稿 AfterOrderProcessor 圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/6-afterorderprocessor.png)

<!-- endtab -->

<!-- tab 整條結帳路徑 -->

## 台灣信用卡和 Stripe 分別在哪一步選路？

我把兩張單並排放。一張是台灣信用卡一次付清，一張選了 Stripe。Cart 一看，台灣那張填 `CreditCardProcess` 與 `Nine1Payment`，Stripe 那張填 `ThirdPartyProcess`，再準備與商店設定相關的 Gateway 資料。

<div class="gateway-diagram" role="img" aria-label="同一個 mweb 成單入口接收 Cart context，台灣信用卡進 AuthProcessor，Stripe 進第三方付款服務。">

{% mermaid %}
flowchart TD
    C["Cart 帶結帳 context"] --> M["mweb CompleteForNewCartV2"]
    M --> Q{"依 PayProcessFlowType 選 Pipeline"}
    Q -->|"台灣一次付清：CreditCardProcess"| A["AuthProcessor"]
    A -->|"Gateway = Nine1Payment"| N["AuthorizedService 的 Nine1Payment 授權"]
    Q -->|"Stripe：ThirdPartyProcess"| P["ThirdPartyPayApiProcessor"]
    P -->|"商店付款服務選到 PMW"| S["PaymentMiddlewareProvider"]
    S -->|"送付款請求"| D["PMW 對應 Plugin"]
    classDef control fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef endpoint fill:#e6f4e9,stroke:#3c7950,color:#22252b
    class C,M,Q,A,P control
    class N,S,D endpoint
{% endmermaid %}

</div>

「`CompleteForNewCartV2` 都收到了，怎麼還走不同扇門？」mweb 把兩張 context 的 `PayProcessFlowType` 向我亮一次。第一張往 `AuthProcessor`，拿到 `Nine1Payment` 就叫專用授權方法。第二張往 `ThirdPartyPayApiProcessor`，等付款服務工廠決定要不要交給 PMW。

我本來還想把 Stripe 的 Gateway 一路追到 `AuthProcessor`，等兩張單各找到自己的下游，差點淚崩。原來先翻出 Pipeline 那一格，才知道下一站有沒有這個 Processor。

<!-- endtab -->

<!-- tab 維護風險 -->

## 哪些授權分支需要先收緊？

我把「換一種 Gateway」想得太便宜，手都伸到枚舉裡了。`CheckCreditCardProcessor` 問格式，`ArrangeDataProcessor` 問收單行，`AuthProcessor` 問商店閘道，後頭還有人要快速結帳和定期購。光把名字加進 `enum`，這一圈還得逐站核對。

| 要確認的事 | 程式證據與維護影響 |
| --- | --- |
| 新閘道要支援哪幾站 | 格式、收單、訂單 Secret、授權、快速結帳、定期購各有自己的判斷。新 Gateway 只需改實際受影響的站，但每項能力都要核對。 |
| 授權的 `default` 處理哪些值 | `AuthProcessor` 認得 TapPay 和 Nine1Payment，餘下的會一路交到 `CreateAuth`。「哪幾家能進來？」共用入口需要列清楚准許的 Gateway，遇到未註冊值就提早回報。 |
| 欄位缺失時如何區分未設定 | context 剛建起來，`0` 就先自報名號：「NCCC。」跨版本讀到缺欄位的資料時，應以實際入口驗證反序列化與後續設定行為。 |
| 哪一層決定可用閘道 | 對有外部輸入參與的閘道選擇，應由服務端依商店、付款方式和已核准的設定確認。 |

我把 `0` 夾在兩張紙中間。它一張寫著「真的要用 NCCC」，另一張還在等設定。只看欄位內容，兩張長得一樣。要回到入口看這個值有沒有經過明確決策，才知道它該往哪裡送。

[原稿分流分散圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/7-problem1-spread-all.png) · [原稿預設值圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/8-default-fallback.png)

<!-- endtab -->

<!-- tab 策略介面提案 -->

## 提案讓閘道策略接手哪些事？

「那我把全部 switch 一口氣拆了？」我伸手想把桌上的分支全收走。mweb 把手按在 `AuthProcessor` 上面。「授權結果都還沒比過，先全拆是玩過頭了。」

<div class="gateway-diagram" role="img" aria-label="提案由工廠解析 Gateway，Processor 委派已知策略處理格式、資料和授權，未註冊型別回報不支援。">

{% mermaid %}
flowchart TD
    P["Processor 需要閘道行為"] --> F{"策略工廠查詢 Gateway"}
    F -->|"有註冊"| G["策略處理格式、卡資訊或授權"]
    F -->|"未註冊"| X["回報不支援"]
    classDef control fill:#e6efff,stroke:#426eb4,color:#22252b
    classDef endpoint fill:#e6f4e9,stroke:#3c7950,color:#22252b
    classDef invalid fill:#fdecec,stroke:#a33f43,color:#22252b
    class P,F control
    class G endpoint
    class X invalid
{% endmermaid %}

</div>

策略介面先把幾個現有關卡的工作收口。Processor 仍負責自己的步驟，需要閘道細節時便交給策略。格式要不要檢查、商家資料怎麼取、授權怎麼送，都有負責接話的地方。

```csharp
public interface ICreditCardGatewayStrategy
{
    PayProcessCreditCardGatewayTypeEnum GatewayType { get; }

    // CheckCreditCardProcessor
    bool ShouldSkipCardFormatValidation();

    // ArrangeDataProcessor
    string GetAcquiringBankCode(PayProcessContextEntity context);
    void ArrangeRegularOrderCreditCardInfo(PayProcessContextEntity context);

    // AuthProcessor
    bool ShouldQueryShopPaymentGateway();
    string GetProxyMerchantId(ShopPaymentGatewayEntity shopPaymentGateway);
    PaymentResponseEntity Authorize(PayProcessContextEntity context, PaymentRequestEntity request);

    // AfterOrderProcessor
    string GetMemberExpressCreditCardJson(PayProcessContextEntity context);
    PayTypeExpressCreditCardEntity<T> GetPayTypeExpressCreditCardData<T>(
        PayProcessContextEntity context,
        Func<PayProfileTypeDefEnum, string, string> maskFunc);
    string GetCreditCardIssuer(PayProcessContextEntity context);
    string GetCreditCardBrand(PayProcessContextEntity context);

    // CreateRegularOrderProcessor（不支援定期購時回傳 null）
    RegularOrderCreditCardData? GetRegularOrderCreditCardData(PayProcessContextEntity context);
}
```

下一站是工廠。閘道有註冊，便交出去辦。註冊表沒有這一位，當場回報 `NotSupportedException`，讓維護者知道哪個型別還沒接好。

```csharp
public class CreditCardGatewayStrategyFactory
{
    private readonly IReadOnlyDictionary<PayProcessCreditCardGatewayTypeEnum,
                                         ICreditCardGatewayStrategy> _map;

    public CreditCardGatewayStrategyFactory(IEnumerable<ICreditCardGatewayStrategy> strategies)
        => _map = strategies.ToDictionary(s => s.GatewayType);

    public ICreditCardGatewayStrategy Get(PayProcessCreditCardGatewayTypeEnum type)
        => _map.TryGetValue(type, out var s) ? s
           : throw new NotSupportedException($"不支援的 CreditCardGatewayType: {type}");
}
```

我先拿格式驗證和授權兩站對帳。前者保留原本該驗證的資料，後者把商家欄位和授權方法交回策略。我沿著兩個 Processor 的呼叫位置各走一次，確認策略接手的是原本同一項判斷。

```csharp
// CheckCreditCardProcessor — Before
if (context.CreditCardGatewayType == TapPay || context.CreditCardGatewayType == Nine1Payment)
    return;
this.Validator.ValidateAndThrow(context.CreditCardInfo);

// CheckCreditCardProcessor — After
var strategy = _factory.Get(context.CreditCardGatewayType);
if (!strategy.ShouldSkipCardFormatValidation())
    this.Validator.ValidateAndThrow(context.CreditCardInfo);
```

```csharp
// AuthProcessor — Before
if (context.CreditCardGatewayType == NCCC || context.CreditCardGatewayType == TapPay)
{
    var gw = GetShopPaymentGateway(context);
    paymentRequest.MerchantId      = gw.MerchantId;
    paymentRequest.ProxyMerchantId = context.CreditCardGatewayType == TapPay
                                     ? gw.ProxyMerchantId : null;
}
switch (context.CreditCardGatewayType)
{
    case TapPay:       paymentResponse = ByTapPay(...);       break;
    case Nine1Payment: paymentResponse = ByNine1Payment(...); break;
    default:           paymentResponse = CreateAuth(...);     break;
}

// AuthProcessor — After
var strategy = _factory.Get(context.CreditCardGatewayType);
if (strategy.ShouldQueryShopPaymentGateway())
{
    var gw = GetShopPaymentGateway(context);
    paymentRequest.MerchantId      = gw.MerchantId;
    paymentRequest.ProxyMerchantId = strategy.GetProxyMerchantId(gw);
}
paymentResponse = strategy.Authorize(context, paymentRequest);
```

遷移時先把四種 Gateway 的授權、快速結帳和定期購結果攤開，一項項對過才換 Processor。入口仍要確認商店允許的閘道，也要能辨認缺值。工廠負責查註冊，PMW 的 issuer 與定期購支援則由策略明確表達。

「信用卡。結帳。」回到那張台灣信用卡單，提案裡 mweb 仍先找到 `CreditCardProcess`。等 `AuthProcessor` 伸手，拿到的是 `Nine1Payment` 的策略。該走的授權方法有人接，原先那張 context 也還跟得上。

[原稿策略介面示意](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/10-fix-use-interface.png) · [原稿改善效果圖](https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/gateway/11-what-benefits.png)

<!-- endtab -->

{% endtabs %}
