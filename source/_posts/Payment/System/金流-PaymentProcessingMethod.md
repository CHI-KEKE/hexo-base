---
title: 代收付與直收付：訂單如何決定收款方式
date: 2026-06-25 23:00:00
categories: Payment
description: 一筆訂單如何決定代收付或直收付，以及金流帳號、轉單與 ERP 對帳如何使用這個分類。
top_img: false
cover: false
tags:
toc:
toc_number:
comments:
---

{% tabs 金流-PaymentProcessingMethod %}

<!-- tab 全貌：發票與收款怎麼連動 -->

<style>
#article-container .tabs .ppm-diagram { overflow-x: auto; margin-bottom: 20px; }
#article-container .tabs .ppm-diagram > svg { display: block; max-width: none !important; height: auto; }
#article-container .tabs .tab-item-content:nth-child(1) .ppm-diagram > svg { width: 1115px !important; }
#article-container .tabs .tab-item-content:nth-child(2) .ppm-diagram > svg { width: 750px !important; }
#article-container .tabs .tab-item-content:nth-child(3) .ppm-diagram > svg { width: 1314px !important; }
#article-container .tabs .tab-item-content:nth-child(4) .ppm-diagram > svg { width: 842px !important; }
#article-container .tabs .tab-item-content:nth-child(5) .ppm-diagram > svg { width: 650px !important; }
#article-container .tabs .tab-item-content:nth-child(6) .ppm-diagram > svg { width: 780px !important; }
#article-container .tabs .tab-item-content:nth-child(7) .ppm-diagram > svg { width: 848px !important; }
</style>


<div class="ppm-diagram" role="img" aria-label="以 LINE Pay 訂單示意：發票處理方式參與建單分類，代收付使用平台收款關係，直收付使用商店收款關係">
{% mermaid %}
flowchart LR
    Buyer["消費者選 LINE Pay 結帳"] --> Mweb["mweb 建立訂單"]
    Invoice["商店發票設定 InvoiceIssueTypeDef"] --> Mweb
    Mweb -->|Issue 代為開立| Psp["ThroughPSP 代收付"]
    Mweb -->|NotIssue 全店不代開| Shop["DirectToBank 直收付"]
    Psp --> Platform["91APP 金流帳號代收"]
    Platform --> Settlement["後續對商店結算"]
    Shop --> Merchant["商店金流帳號直收"]
    Psp --> Erp["ERP 依分類處理帳務"]
    Shop --> Erp
{% endmermaid %}
</div>

代收付是 91APP 代商店收款，再依帳務流程與商店結算。直收付則由商店自己的金流帳號收款。<code>PaymentProcessingMethod</code> 記錄訂單走哪條路，金流服務據此選帳號，ERP 據此處理帳務。

發票設定指定發票怎麼處理，收款分類指定由誰的收款關係承接這筆付款。LINE Pay、街口與悠遊付建單時，會用發票設定選擇收款分類的初始值。

假設兩家商店各有一筆 100 元的 LINE Pay 訂單，兩家都沒有命中專屬覆寫設定：

| 商店發票設定 | 訂單先記成 | 付款時的收款關係 | ERP 這段付款報表 |
|:---|:---|:---|:---|
| <code>Issue</code>：91APP 代為開立 | <code>ThroughPSP</code>：代收付 | 顧客付 100 元，LINE Pay 使用平台憑證；91APP 代收後與商店結算 | 納入這類 <code>PaymentSlave</code> 計算 |
| <code>NotIssue</code>：全店不代開 | <code>DirectToBank</code>：直收付 | 顧客付 100 元，LINE Pay 使用商店憑證；商店依自己的收款關係收款 | 該段計算略過這類 <code>PaymentSlave</code> |

發票設定這回想當迎賓小組：「我來分！」LINE Pay、街口與悠遊付讓它先分初始值；信用卡、禮物卡與 Stripe 各有自己的規則。<code>OverseaNotIssue</code> 與 <code>Issue</code> 同組，<code>NoInvoiceRequired</code> 與 <code>NotIssue</code> 同組。商店專屬設定還可能在最後改寫結果。

<!-- endtab -->

<!-- tab 建單：誰決定初始值 -->

<div class="ppm-diagram" role="img" aria-label="建單先按付款方式分流，LINE Pay、街口、悠遊付再依發票類型決定值">
{% mermaid %}
flowchart TD
    Start["付款方式進入 ArrangeDataProcessor"] --> Group{"LINE Pay、街口、悠遊付？"}
    Group -->|是| Invoice{"InvoiceIssueTypeDef"}
    Invoice -->|Issue、OverseaNotIssue| Psp["ThroughPSP"]
    Invoice -->|NotIssue、NoInvoiceRequired| Direct["DirectToBank"]
    Group -->|否| Own["StoreCredit、禮物卡、信用卡與其他"]
    Own --> Rule["依各自規則設定初始值"]
{% endmermaid %}
</div>

<code>CompleteForNewCartV2</code> 的建單流程走到 <code>ArrangeDataProcessor.ArrangePaymentProcessingMethod()</code>，付款方式先報姓名，程式才挑對應規則。有人想喊「甚麼都!? 發票一個設定就決定全部？」LINE Pay、街口與悠遊付確實看 <code>InvoiceIssueTypeDef</code>；換成信用卡，建單時先填 <code>ThroughPSP</code>；換成禮物卡，又要翻商店靜態設定。只用發票畫一條直線，還停在新手村。

### LINE Pay、街口、悠遊付怎麼分

| <code>InvoiceIssueTypeDef</code> | 建單值 |
|:---|:---|
| <code>Issue</code>、<code>OverseaNotIssue</code> | <code>ThroughPSP</code> |
| <code>NotIssue</code>、<code>NoInvoiceRequired</code> | <code>DirectToBank</code> |

### 其他付款方式的規則

- <code>StoreCredit</code> 把發票類型與 <code>StoreCredit.TrustAccountType</code> 擺在一起核對。91APP 信託搭配代開類型走 <code>ThroughPSP</code>；商店信託搭配不代開類型走 <code>DirectToBank</code>；組合衝突會擋下結帳。
- <code>GiftCard</code>、<code>HamiPoint</code> 翻出商店的 <code>PaymentProcessingMethod</code> 靜態設定，沒有設定時用 <code>ThroughPSP</code>。
- <code>CreditCardOnce</code>、<code>CreditCardInstallment</code> 建單先領 <code>ThroughPSP</code> 名牌；走 91Payments 時，<code>MerchantId</code> 要等授權回應才到。非香港的 <code>ApplePay</code>、<code>GooglePay</code> 也先走這一步；香港版本改讀預設規則。
- 其他付款方式依 <code>PayType.DirectToBank</code>、<code>PayType.ThroughPSP</code> 與付款類型規則判斷。若兩份設定同時命中，後執行的 <code>ThroughPSP</code> 會覆寫前值。兩份名單都喊有份，這個精神狀態，排查時就得兩份一起看。

<div class="ppm-diagram" role="img" aria-label="建單各分支完成後，商店專屬直收付設定可覆寫初始值">
{% mermaid %}
flowchart LR
    Initial["前一步的初始值"] --> Override{"商店 ID 與付款方式 命中直收付設定？"}
    Override -->|是| Direct["改成 DirectToBank"]
    Override -->|否| Keep["保留初始值"]
{% endmermaid %}
</div>
所有分支走完，<code>PayTypeWithShop.DirectToBank</code> 還會檢查「商店 ID：付款方式」。它若命中，就把值改成 <code>DirectToBank</code>。發票設定才講完，商店專屬規則又從門口補一句。還在皮，但程式順序就是如此。多種付款方式再加碼禮物卡或購物金時，主付款方式與新增項目也會各自保留處理方式。

<!-- endtab -->

<!-- tab 授權：信用卡何時修正 -->

<div class="ppm-diagram" role="img" aria-label="91Payments 回傳 MerchantId 後修正訂單分類">
{% mermaid %}
sequenceDiagram
    participant M as mweb 建單
    participant A as 91Payments 授權回應
    participant S as AuthorizedService
    participant P as 分類服務
    participant D as WebStoreDB 訂單
    M->>D: 初始寫入 ThroughPSP
    A-->>S: MerchantId
    S->>P: UpdateTGByMerchantId(TG ID, MerchantId)
    alt MerchantId 命中 PayType.DirectToBankMid
        P->>D: 更新為 DirectToBank
    else 未命中
        P-->>S: 保留原值
    end
{% endmermaid %}
</div>

信用卡訂單建好時，<code>ThroughPSP</code> 已經先坐上位子。91Payments 回傳 <code>MerchantId</code>，<code>AuthorizedService</code> 才把它交給 <code>UpdateTGByMerchantId()</code>。它像那位總說「我都看在眼裡」的長輩，真正看的只有 <code>PayType.DirectToBankMid</code> 名單：命中才把 <code>TradesOrderGroup</code> 改為 <code>DirectToBank</code>，未命中就留在原位。

這個修正跟取得授權回應及 <code>MerchantId</code> 有關，不能簡化成「授權成功後才更新」。程式有多個更新授權資料的入口會呼叫同一方法；<code>UpdateTGByMerchantId()</code> 本身也只處理命中後的直收付更新。現主時，建單的名牌可能已經換過一次，後續查訂單須看儲存的值。

<!-- endtab -->

<!-- tab 金流 API：用誰的帳號 -->

<div class="ppm-diagram" role="img" aria-label="LINE Pay、街口、悠遊付依分類選擇平台或商店憑證">
{% mermaid %}
flowchart LR
    Order["結帳 context 的 PaymentProcessingMethod"] --> Line["LINE Pay SetSecret"]
    Order --> Jko["街口 SetSecret"]
    Order --> Easy["悠遊付 SetSecret"]
    Line -->|DirectToBank| ShopSecret["ShopSecret 商店憑證"]
    Jko -->|DirectToBank| ShopSecret
    Easy -->|DirectToBank| ShopSecret
    Line -->|ThroughPSP| Platform["服務設定或活動設定"]
    Jko -->|ThroughPSP| Platform
    Easy -->|ThroughPSP| Platform
{% endmermaid %}
</div>

付款方式分好隊，LINE Pay、街口與悠遊付的 <code>SetSecret()</code> 就要找憑證。<code>DirectToBank</code> 到 <code>ShopSecret</code> 取商店資料；<code>ThroughPSP</code> 使用服務端設定，街口在行銷活動期間可改讀活動的 <code>StoreId</code>。它們不是拿同一把 key 換個名字，<code>SetSecret()</code> 實際取的欄位各不相同。

| 金流 | 直收付讀取的商店資料 | 程式入口 |
|:---|:---|:---|
| LINE Pay | <code>ChannelId</code>、<code>ChannelSecretKey</code> | <code>LinePaymentService.SetSecret()</code> |
| 街口 | <code>StoreId</code> | <code>JkoPaymentService.SetSecret()</code> |
| 悠遊付 | <code>ProxyMerchantId</code> | <code>EasyWalletService.SetSecret()</code> |

建單值若選錯，金流服務拿到的就是另一組帳號。這時把 <code>PaymentProcessingMethod</code> 當純財務標籤，結帳會先抗議：它要用這個值決定向誰拿憑證。API 呼叫才是它此刻真正要辦的事。

<!-- endtab -->

<!-- tab 轉單：欄位怎麼到 ERP -->

<div class="ppm-diagram" role="img" aria-label="WebStoreDB 的 TradesOrderGroup 經 NMQ 匯入 ERPDB 暫存表，再由轉單任務建立正式銷售單">
{% mermaid %}
flowchart TD
    subgraph W["WebStoreDB"]
        TG["TradesOrderGroup"]
    end
    subgraph Q["NMQ 轉單"]
        Task["TransToERPTmpV2Process"]
        Job["TransToERPV2"]
    end
    subgraph E["ERPDB"]
        Proc["匯入 SP"]
        Source["SourceTradesOrderGroup"]
        Sales["SalesOrderGroup"]
        Finance["PaymentSlave、PaymentRequest"]
    end
    TG -->|TG ID| Task
    Task -->|呼叫| Proc
    Proc -->|寫入| Source
    Task -->|匯入成功才排入| Job
    Source -->|提供資料| Job
    Job -->|建立正式銷售單| Sales
    Sales -->|後續財務流程| Finance
{% endmermaid %}
</div>

訂單資料走到這一站，<code>TransToERPTmpV2Process</code> 讀 TG ID，呼叫 <code>csp_ImportWebStoreDBTradesOrdersToERPDBSourceTablesByOrderId_Mall</code>。這支 SP 從 WebStoreDB 的 <code>TradesOrderGroup</code> 把欄位複製進 ERPDB 的 <code>SourceTradesOrderGroup</code>；成功後才排 <code>TransToERPV2</code>。資料出得去，欄位進得來；每站都有表名，不能把暫存表直接畫成正式銷售單。

<code>SourceTradesOrderGroup</code> 像家族聚餐時負責把菜端進來的人，訂單資料會先到這張暫存表。正式銷售單的 <code>SalesOrderGroup_PaymentProcessingMethodDef</code> 是 ERP 後續讀取的欄位；<code>PaymentSlave</code> 與 <code>PaymentRequest</code> 則是不同財務流程的資料，下一頁分開看。

<!-- endtab -->

<!-- tab ERP：財務怎麼使用 -->

<div class="ppm-diagram" role="img" aria-label="ERP 付款報表依分類篩選，請款單保留分類供匯出">
{% mermaid %}
flowchart TD
    Sales["SalesOrderGroup 的處理方式"] --> Report{"PaymentManager 付款報表計算"}
    Report -->|PaymentSlave 是 ThroughPSP| Include["納入該段報表金額"]
    Report -->|其他值| Skip["略過該筆 PaymentSlave"]
    Sales --> Request["PaymentRequest 資料列可保存處理方式"]
    Request --> Export["退款申請等 CSV 匯出顯示欄位"]
{% endmermaid %}
</div>

ERP 接手後，<code>PaymentManager.GetPaymentReportItemList()</code> 逐筆看 <code>PaymentSlave</code>。遇到 <code>ThroughPSP</code> 就繼續算報表金額；遇到其他值就 <code>continue</code>。直收付在這段報表裡默默潛水，但資料表與其他流程仍要各自核對，不能把「略過這次計算」講成「絕對不建立付款單」。

<code>PaymentRequest</code> 是 ERPDB 的請款單資料表，欄位 <code>PaymentRequest_PaymentProcessingMethodDef</code> 保存分類。<code>csp_BatchGeneratePaymentRequest</code> 會從 <code>SalesOrderGroup</code> 帶入這個值；<code>RefundRequestManager</code> 也把描述值放進退款申請匯出資料。CSV 是匯出的結果，請款單本身不是一張 CSV。財務同事若要看這筆屬哪條路，這個欄位才有地方可查。

付款報表剛把直收付略過，就有人宣布「付款單從此絕跡，退款全交給商家」。這就玩過頭了。程式碼目前能證實的是上述報表篩選與匯出欄位；退款動作仍須按實際金流流程判斷。

<!-- endtab -->

<!-- tab Stripe：路由與發票怎麼分 -->

<div class="ppm-diagram" role="img" aria-label="香港 Stripe 設定影響訂單分類，Stripe Connect 另有 DirectCharge 與 DestinationCharge 兩種 Charge 所在帳戶">
{% mermaid %}
flowchart TD
    subgraph C["訂單分類"]
        Config["香港 PayType.DirectToBank 含 Stripe"] --> Method["訂單值 DirectToBank"]
    end
    subgraph R["Stripe Connect 收款路由"]
        Mode{"帳戶模式"} -->|Standard DirectCharge| Connected["Charge 在商家帳戶"]
        Mode -->|Custom DestinationCharge| Platform["Charge 在平台帳戶"]
        Platform --> Transfer["transfer_data 指向商家"]
    end
{% endmermaid %}
</div>

Stripe 一進門，香港設定就想替它宣布「永遠直收付」。程式看到的範圍更具體：香港現有設定把 <code>CreditCardOnce_Stripe</code> 放進 <code>PayType.DirectToBank</code>，建單時走到預設規則才得到 <code>DirectToBank</code>。商店專屬設定與其他環境仍須看各自設定。把某份設定寫成所有市場的永恆規則，何德何能。

Stripe Connect 的收款路由另有兩種做法，與訂單欄位不是同一層判斷：

| Stripe 流程 | 程式怎麼建立 PaymentIntent | Charge 所在帳戶 |
|:---|:---|:---|
| Standard 的 <code>DirectCharge</code> | 呼叫 Stripe API 時帶商家的 <code>SubAccount</code> | 商家 connected account |
| Custom 的 <code>DestinationCharge</code> | 平台建立，帶 <code>transfer_data[destination]</code>、<code>on_behalf_of</code> 與 <code>application_fee_amount</code> | 平台帳戶，款項依 destination 規則轉往商家 |

<code>DestinationCharge</code> 先在平台帳戶建立 Charge，這時若有人說平台「從未持有貨款」，帳戶路由就會出來糾正。至於誰開發票，要核對商店發票設定及當地業務安排；<code>DirectCharge</code> 或 <code>DestinationCharge</code> 的技術名稱無法單獨定案。訂單進門時那張 <code>PaymentProcessingMethod</code> 名牌，到了這裡仍只負責它原本的工作。

延伸閱讀：[Stripe direct charges](https://docs.stripe.com/connect/direct-charges)；[Stripe destination charges](https://docs.stripe.com/connect/destination-charges)。

<!-- endtab -->

{% endtabs %}
