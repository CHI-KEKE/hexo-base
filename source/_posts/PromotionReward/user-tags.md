---
title: user-tags
description: 從 Shopping、Cart 到促購引擎，理解 User.Tags 如何參與會員資格與回饋門檻判斷。
date: 2026-11-02 13:52:00
categories: PromotionReward
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/promotion/promotionreward.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/promotion/promotionreward.png
toc:
toc_number:
comments :
tags:
---

{% tabs user-tags %}

<!-- tab 概念 -->
<div class="ut-article">
<style>
.ut-article{--ut-ink:#493b2d;--ut-muted:#71624e;--ut-line:#e4d8bf;--ut-panel:#fbf7ef;--ut-green:#57753f;--ut-brown:#a06a41;--ut-paper:#fffdf7;color:var(--ut-ink);line-height:1.85;overflow-wrap:anywhere}
.ut-article *{box-sizing:border-box}
.ut-article h2,.ut-article h3{color:var(--ut-ink)}
.ut-article h2{margin:2.3em 0 1em;padding-bottom:10px;border-bottom:1px dashed var(--ut-line);font-size:1.2em}
.ut-article p{margin:1em 0}
.ut-hero{padding:27px 30px;border-radius:22px;background:linear-gradient(145deg,#6f9250,#547a3d 62%,#3f5f2e);color:#fffbed;margin:15px 0 27px}
.ut-hero h2,.ut-hero p{color:#fffbed!important;margin:0!important;padding:0!important;border:0!important}
.ut-hero h2{font-size:1.32em!important;margin-bottom:8px!important}
.ut-figure{border:1px solid var(--ut-line);border-radius:18px;overflow:hidden;margin:25px 0;background:var(--ut-paper)}
.ut-figure h3{margin:0!important;padding:15px 19px;border:0!important;background:var(--ut-panel);font-size:1em!important}
.ut-figure figcaption{padding:12px 17px;border-top:1px solid var(--ut-line);background:var(--ut-panel);color:var(--ut-muted);font-size:13px;line-height:1.7}
.ut-diagram{padding:22px 14px;overflow-x:auto;background:var(--ut-paper)}
.ut-diagram svg{display:block;margin:auto;width:100%;height:auto}
.ut-diagram.ut-wide svg{min-width:580px}
.ut-diagram.ut-sequence svg{min-width:920px}
.ut-diagram:focus-visible{outline:2px solid var(--ut-green);outline-offset:-3px}
.ut-note{border-left:4px solid var(--ut-brown);border-radius:0 13px 13px 0;padding:14px 18px;margin:20px 0;background:var(--ut-panel)}
.ut-note p{margin:0}
.ut-rail{border-left:3px solid var(--ut-green);margin:23px 0 23px 13px;padding-left:24px}
.ut-rail-step{position:relative;margin:0 0 20px;padding-bottom:2px}
.ut-rail-step:before{content:'';position:absolute;left:-33px;top:9px;width:15px;height:15px;border-radius:50%;background:var(--ut-paper);border:3px solid var(--ut-green)}
.ut-rail-step strong{display:block;color:var(--ut-ink);margin-bottom:4px}
.ut-rail-step p{margin:0;color:var(--ut-muted)}
.ut-rail-step.is-stop:before{border-color:var(--ut-brown)}
.ut-rail-step.is-stop strong{color:var(--ut-brown)}
.ut-facts{display:flex;flex-wrap:wrap;gap:10px;padding:17px}
.ut-fact{flex:1 1 170px;min-width:0;border-left:2px solid var(--ut-green);padding:2px 12px}
.ut-fact strong{display:block;color:var(--ut-green);font-size:13px}
.ut-fact span{display:block;color:var(--ut-ink);margin-top:3px}
.ut-table-wrap{display:inline-block;max-width:100%;overflow-x:auto;margin:18px 0;border:1px solid var(--ut-line);border-radius:14px}
.ut-table-wrap table{width:auto;max-width:100%;margin:0;font-size:14px;table-layout:auto}
.ut-table-wrap th{background:var(--ut-panel);color:var(--ut-ink)}
.ut-table-wrap td,.ut-table-wrap th{padding:10px 12px;white-space:normal;overflow-wrap:anywhere;border-color:var(--ut-line);vertical-align:top}
.ut-table-wrap td:first-child{min-width:160px}
.ut-article details{border:1px solid var(--ut-line);border-radius:13px;background:var(--ut-panel);padding:13px 17px;margin:18px 0}
.ut-article details summary{cursor:pointer;color:var(--ut-green);font-weight:700}
.ut-article details[open] summary{margin-bottom:13px}
.ut-article .highlight{max-width:100%;overflow-x:auto}
#article-container .ut-article code{overflow-wrap:anywhere;color:var(--ut-brown);background:var(--ut-panel)}
#article-container .tabs[id^="user-tags"] .nav-tabs{gap:8px;padding:12px;margin-bottom:24px;background:var(--card-bg,#fbf7ef)}
#article-container .tabs[id^="user-tags"] .nav-tabs button.tab{flex:1 1 150px;width:auto!important;min-width:0;padding:10px 13px!important;border:1px solid #e4d8bf!important;border-radius:12px!important;background:#fffdf7!important;color:#493b2d!important;text-align:left!important;line-height:1.45}
#article-container .tabs[id^="user-tags"] .nav-tabs button.tab.active{background:#e8f1dc!important;border-color:#7a9a5e!important;color:#3f542d!important}
[data-theme="dark"] .ut-article{--ut-ink:#ece5d6;--ut-muted:#c6bba8;--ut-line:#575744;--ut-panel:#303226;--ut-paper:#25291f;--ut-green:#9cbd7d;--ut-brown:#d6a371}
[data-theme="dark"] .ut-hero{background:linear-gradient(145deg,#3d5c35,#2e482c)}
[data-theme="dark"] #article-container .tabs[id^="user-tags"] .nav-tabs button.tab{background:#2b3025!important;color:#ece5d6!important;border-color:#575744!important}
[data-theme="dark"] #article-container .tabs[id^="user-tags"] .nav-tabs button.tab.active{background:#3a4b30!important;color:#ece5d6!important;border-color:#8e9f78!important}
@media(max-width:600px){.ut-hero{padding:22px 19px}.ut-diagram{padding:16px 8px}.ut-fact{flex-basis:100%}.ut-table-wrap table{min-width:560px}.ut-table-wrap td,.ut-table-wrap th{font-size:13px;padding:9px}}
</style>
<div class="ut-hero"><h2>購物車如何告訴促購「這位會員符合什麼條件」</h2><p>Cart 把本次計算取得的會員資料轉成幾個字串。活動規則讀取這些字串，先判斷資格，再選擇回饋門檻。</p></div>

<p><code>User.Tags</code> 是本次促購請求中的<strong>可比對字串集合</strong>，不是一張額外的會員貼標籤資料表。它只提供判斷線索；是否符合活動、要套用哪組回饋，仍由各活動規則決定。</p>

<figure class="ut-figure"><h3>同一份 tags，有兩種不同用法</h3><div class="ut-diagram ut-wide" tabindex="0" role="region" aria-label="會員 tags 分別用於活動資格與回饋門檻">
{% mermaid %}
flowchart TB
  tags["Cart 送出 User.Tags"] --> qualify["活動資格"]
  tags --> threshold["回饋門檻"]
  qualify --> card["卡別：CrmShopMemberCard:5"]
  qualify --> first["首購：FirstPurchase"]
  threshold --> general["通用門檻：AllUserScope"]
  threshold --> tier["卡別門檻：CrmShopMemberCard:5"]
{% endmermaid %}
</div><figcaption>使用者有某個 tag，不代表活動一定會檢查它。圖中列出本文追查到的用途。</figcaption></figure>

<div class="ut-table-wrap"><table><thead><tr><th>tag</th><th>本次計算代表什麼</th><th>活動可能怎麼用</th></tr></thead><tbody><tr><td><code>CrmShopMemberCard:5</code></td><td>此次採用的 CRM 卡 ID 是 5</td><td>限定卡別資格，或卡別給點門檻</td></tr><tr><td><code>FirstPurchase</code></td><td>Cart 查到會員符合首購旗標</td><td>活動要求首購時檢查</td></tr><tr><td><code>AllUserScope</code></td><td>Cart 固定附上的通用 key</td><td>部分回饋規則用來找通用門檻</td></tr></tbody></table></div>

<div class="ut-note"><p>「活動對象不限」使用的是 <code>AllUserScope</code> scope，該 scope 直接回傳 <code>true</code>，不檢查使用者是否有同名 tag。<code>AllUserScope</code> tag 的作用是讓部分回饋規則找到通用門檻。兩者同名，判斷位置不同。</p></div>

<h2>用一筆回饋活動走一次</h2>
<figure class="ut-figure"><h3>模擬輸入</h3><div class="ut-facts"><div class="ut-fact"><strong>會員</strong><span>ID 123，CRM 卡 ID 5，符合首購</span></div><div class="ut-fact"><strong>活動</strong><span>限卡別 5、需首購，滿 800 元給 80 點</span></div><div class="ut-fact"><strong>購物車</strong><span>符合活動的商品售價合計 900 元</span></div></div><figcaption>這是依程式碼建立的靜態模擬情境，不是實際資料庫中的活動或服務執行紀錄。</figcaption></figure>

<figure class="ut-figure"><h3>資格與門檻依序通過</h3><div class="ut-diagram ut-wide" tabindex="0" role="region" aria-label="會員卡、首購、通用門檻與金額的判斷流程">
{% mermaid %}
flowchart TB
  shopping["Shopping 提供 CRM 卡 ID 5"] --> cart["Cart 組成三個 User.Tags"]
  cart --> card{"有卡別 5 tag？"}
  card -->|"否"| fail["活動資格不符"]
  card -->|"是"| first{"有 FirstPurchase？"}
  first -->|"否"| fail
  first -->|"是"| key{"找到 AllUserScope 門檻？"}
  key -->|"否"| failThreshold["無可用門檻"]
  key -->|"是"| price{"900 元達 800 元？"}
  price -->|"否"| failPrice["金額未達"]
  price -->|"是"| matched["符合這組給 80 點條件"]
{% endmermaid %}
</div><figcaption>此例的規則只有一組通用門檻。若同時存在通用與卡別兩組門檻，選取順序見「優先序」分頁。</figcaption></figure>

<p>Shopping 傳入 CRM 欄位時還沒有貼 tag。Cart 的 <code>GetUserTags</code> 才組成 <code>["AllUserScope", "CrmShopMemberCard:5", "FirstPurchase"]</code>。引擎先用卡別與首購判斷活動資格，再以 <code>AllUserScope</code> 找到滿 800 元給 80 點的門檻；符合活動的商品售價 900 元達標。後續結果仍受活動其他設定與完整計算流程影響。</p>
</div>
<!-- endtab -->

<!-- tab Shopping -->
<div class="ut-article">
<div class="ut-hero"><h2>Shopping 傳會員卡資料，尚未產生 User.Tags</h2><p>購物車建立流程先查商店 CRM 合約，再取得會員卡。Cart 收到的是卡別欄位，之後才把它轉成 tag。</p></div>

<figure class="ut-figure"><h3>CRM 卡別資料怎麼進入 Cart</h3><div class="ut-diagram" tabindex="0" role="region" aria-label="Shopping 查詢 CRM 卡別與回退分支">
{% mermaid %}
flowchart TB
  start["GetCrmMemberTierProcessor"] --> contract{"商店有 CRM 合約？"}
  contract -->|"否"| request["保留一般建車請求"]
  contract -->|"是"| lookup["取得有效卡清單與會員卡資料"]
  lookup --> valid{"卡 ID 有效？"}
  valid -->|"是"| assign["寫入 CrmMemberTier"]
  valid -->|"否或查詢異常"| fallback["採用最低等級卡"]
  fallback --> assign
{% endmermaid %}
</div><figcaption>卡 ID 為 0 時，會員 service 會先清快取重取；仍查無有效資料或發生例外，Shopping processor 才改用最低等級卡。</figcaption></figure>

<div class="ut-note"><p><code>ProcessorDefinitionCenter.CartCreateProcessorLayers</code> 把 <code>GetCrmMemberTierProcessor</code> 排在 <code>CartCreateProcessor</code> 前。這裡傳送 <code>HasCrmShopContract</code>、<code>CrmShopMemberCardList</code>、<code>CrmMemberTier</code>，沒有傳 <code>UserTags</code> 字串。</p></div>

<div class="ut-table-wrap"><table><thead><tr><th>建車方式</th><th><code>CartCreateProcessor</code> 呼叫</th></tr></thead><tbody><tr><td>一般下單</td><td><code>api/carts/create</code></td></tr><tr><td>代客下單</td><td><code>api/carts/assist-create</code></td></tr></tbody></table></div>

<details><summary>查看 Shopping 的資料來源與例外處理</summary>
<div class="ut-table-wrap"><table><thead><tr><th>位置</th><th>處理</th></tr></thead><tbody><tr><td><code>GetShopContractSetting</code></td><td>讀商店是否啟用 CRM 合約</td></tr><tr><td><code>VIPMemberService.GetCrmShopMemberCardDataFromWebStoreDB</code></td><td>從 <code>VipMember_CrmShopMemberCardId</code> 與商店卡別清單組出會員卡 ID、名稱</td></tr><tr><td><code>GetCrmMemberTierProcessor</code></td><td>捕捉 <code>CrmMemberTierException</code> 或其他例外，選 <code>CrmShopMemberCardLevel</code> 最低的一張卡</td></tr></tbody></table></div>
<p>因此 <code>CrmShopMemberCard:5</code> 也可能代表回退後的最低等級卡，不能單憑 tag 斷定它是會員原始 CRM 等級。</p>
</details>
</div>
<!-- endtab -->

<!-- tab Cart -->
<div class="ut-article">
<div class="ut-hero"><h2>Cart 在促購計算前，把會員資料組成 tags</h2><p>回饋活動的主要執行點是 <code>CalculatePromotionProcessor.ExecuteAsync</code>。<code>GetUserTags</code> 是它呼叫的 service 方法，本身不是 processor。</p></div>

<figure class="ut-figure"><h3>回饋活動促購計算的呼叫順序</h3><div class="ut-rail"><div class="ut-rail-step"><strong>LogisticCalculateProcessorLayers</strong><p><code>CalculatePromoCodeProcessor</code> 之後執行 <code>CalculatePromotionProcessor</code>。</p></div><div class="ut-rail-step"><strong>ArrangePromotionPayloadAsync</strong><p>建立 <code>CalculateRequestEntity</code>，其中的 <code>User</code> 由 <code>ArrangeUserEntityAsync</code> 組成。</p></div><div class="ut-rail-step"><strong>GetUserTags</strong><p>讀取 CRM 合約、卡 ID 與會員首購旗標，寫入 <code>User.Tags</code>。</p></div><div class="ut-rail-step"><strong>CalculateAsync</strong><p><code>PromotionHttpClient.Calculate</code> 將含 tags 的請求送往 Frontend API。</p></div></div><figcaption>若 <code>AssistType</code> 是 <code>FreeOfChargeAssistOrder</code>，<code>CalculatePromotionProcessor</code> 會在組請求前返回。</figcaption></figure>

<figure class="ut-figure"><h3>GetUserTags 如何決定輸出</h3><div class="ut-diagram ut-compact" tabindex="0" role="region" aria-label="Cart 組成 AllUserScope、卡別與首購 tags 的分支">
{% mermaid %}
flowchart TB
  start["先加入 AllUserScope"] --> crm{"有 CRM 合約？"}
  crm -->|"是"| card["加入 CrmShopMemberCard:卡 ID"]
  crm -->|"否"| member{"有會員資料？"}
  card --> member
  member -->|"否"| output["返回目前 tags"]
  member -->|"是"| first{"IsFirstPurchase？"}
  first -->|"是"| add["加入 FirstPurchase"]
  first -->|"否"| output
  add --> output
{% endmermaid %}
</div><figcaption>只有拿到會員資料時，方法才會更新 <code>context.Data.IsMemberFirstPurchase</code>；無會員資料會在首購判斷前返回。</figcaption></figure>

<p>會員首購旗標來自 <code>VipMemberInfo_IsFirstPurchase</code>。<code>VIPMemberService.GetVipMemberBriefDataAsync</code> 先查 300 秒的 Redis cache，未命中時查 Webstore 唯讀庫，再以讀寫庫回退。若查不到會員且商店不允許免登，<code>ArrangeUserEntityAsync</code> 會拋出 <code>ArgumentNullException</code>，不會正常送出促購請求。</p>

<div class="ut-table-wrap"><table><thead><tr><th>本次情境</th><th>組出的 User.Tags／結果</th></tr></thead><tbody><tr><td>允許免登、無 CRM 合約</td><td><code>["AllUserScope"]</code></td></tr><tr><td>無 CRM 合約、首購</td><td><code>["AllUserScope", "FirstPurchase"]</code></td></tr><tr><td>CRM 卡 ID 5、非首購</td><td><code>["AllUserScope", "CrmShopMemberCard:5"]</code></td></tr><tr><td>CRM 卡 ID 5、首購</td><td><code>["AllUserScope", "CrmShopMemberCard:5", "FirstPurchase"]</code></td></tr><tr><td>查不到會員且不允許免登</td><td>拋錯，未送促購計算</td></tr></tbody></table></div>

<details><summary>查看其他會間接執行 GetUserTags 的路徑</summary>
<p><code>CalculatePromoCodeProcessor</code> 也會呼叫 <code>ArrangePromotionPayloadAsync</code> 來驗證優惠碼。<code>CalculatePriceProcessor</code> 透過 <code>ArrangePriceCalculatePayloadAsync</code> 進入 <code>ArrangeUserEntityAsync</code>。因此 <code>CalculatePromotionProcessor</code> 是本文回饋活動促購計算的主要入口，不是 <code>GetUserTags</code> 唯一可能的呼叫者。</p>
</details>
</div>
<!-- endtab -->

<!-- tab Frontend API -->
<div class="ut-article">
<div class="ut-hero"><h2>Frontend API 把 tags 交給引擎判斷</h2><p>請求進來後，Frontend API 建立引擎的 <code>UserContext</code>。引擎依序檢查會員資格，再選出回饋門檻並比較商品金額。</p></div>

<h2>實際的 Promotion Rule JSON</h2>
<p>以下是 Promotion Frontend API 的 <code>src/Test/Nine1.Promotion.BL.Services.Test/Calculates/Groups/CustomRuleBasketGroupTests.cs</code> 中，<code>InlineData(5439, "RewardReachPriceWithPoint2", ...)</code> 使用的完整規則。欄位和值來自測試程式，只調整縮排。這是實際用於測試的 JSON，不是前面「滿 800 元給 80 點」的模擬活動，也不是線上活動紀錄。</p>

<div class="ut-table-wrap"><table><thead><tr><th>規則欄位</th><th>這筆 JSON 的值</th><th>引擎怎麼用</th></tr></thead><tbody><tr><td><code>MatchedUserScopes</code></td><td><code>AllUserScope</code> scope</td><td>活動對象不限，這裡不查同名 tag</td></tr><tr><td><code>VisibleUserScopes</code></td><td><code>AllUserScope</code> scope</td><td>活動可見資格不限</td></tr><tr><td><code>Thresholds</code></td><td><code>AllUserScope</code>：滿 150 元給 200 點</td><td>用購物車的 <code>AllUserScope</code> tag 找到這組門檻</td></tr><tr><td><code>ConsumerTags</code></td><td>此筆 JSON 沒有這個欄位</td><td>這檔活動不要求首購 tag</td></tr></tbody></table></div>

<details><summary>展開完整的 Promotion Rule JSON</summary>

```json
{
  "TypeFullName": "NineYi.Msa.Promotion.Rule.RewardReachPriceWithPoint2",
  "Id": 5439,
  "Name": "👻訂單成立後固定給點Test",
  "Enabled": true,
  "Description": "訂單成立後固定給點Test",
  "Since": "2024-05-07T17:40:00+08:00",
  "Until": "2024-05-24T00:00:59.997+08:00",
  "UpdatedAt": "2024-05-07T17:28:15.5781812+08:00",
  "Cyclable": false,
  "Accumulated": false,
  "IncludedProductScopes": [
    {
      "ProductScopeType": "NineYi.Msa.Tagging.TagProductScope",
      "Tag": "Collection:f_178558629881065728"
    }
  ],
  "ExcludedProductScopes": null,
  "IncludeRegionScopes": [
    {
      "RegionScopeType": "NineYi.Msa.Promotion.Engine.AllCountryRegionScope"
    }
  ],
  "MatchedUserScopes": [
    {
      "UserScopeType": "NineYi.Msa.Promotion.Engine.AllUserScope"
    }
  ],
  "VisibleUserScopes": [
    {
      "UserScopeType": "NineYi.Msa.Promotion.Engine.AllUserScope"
    }
  ],
  "MatchedSalesChannels": 7,
  "VisibleSalesChannels": 7,
  "IncludedLocationScopes": null,
  "Thresholds": {
    "AllUserScope": {
      "ReachPricePointPairs": [
        {
          "ReachPrice": 150.0,
          "Point": 200.0
        }
      ]
    }
  },
  "PointUntil": {
    "UntilType": 1,
    "AfterDays": 14,
    "UntilYearOffset": 0,
    "UntilYearMonth": 12,
    "FixedDate": "0001-01-01T00:00:00"
  }
}
```

</details>

<p>這份規則把同一個 <code>AllUserScope</code> 字串放在兩個不同位置。<code>MatchedUserScopes</code> 的 scope 直接通過資格判斷；<code>Thresholds</code> 的 key 則要由 <code>User.Tags</code> 命中。若活動另外要求首購，建立規則時才會加入 <code>ConsumerTags: ["FirstPurchase"]</code>。</p>

<figure class="ut-figure"><h3>Cart 請求在 Frontend API 的計算時序</h3><div class="ut-diagram ut-sequence" tabindex="0" role="region" aria-label="Cart、Frontend API 與促購引擎的計算時序">
{% mermaid %}
sequenceDiagram
    participant Cart
    participant Frontend as Promotion Frontend API
    participant Engine as Promotion Engine
    Cart->>Frontend: POST /api/cart-calculate，帶 User.Tags
    Frontend->>Frontend: CartCalculateAsync → CalculateShoppingCartAsync
    Frontend->>Frontend: 建立 UserContext(ID, Tags)
    Frontend->>Engine: ShoppingCartContext，包含 Consumer
    Engine->>Engine: IsUserScopeMatched 與 IsConsumerTagMatched
    Engine->>Engine: GetThreshold 與商品金額判斷
    Engine-->>Frontend: 活動計算結果
    Frontend-->>Cart: CalculateResponseEntity
{% endmermaid %}
</div><figcaption>此圖聚焦本文的會員資格與給點門檻。其他商品、通路、地區等規則仍會在完整計算流程中判斷。</figcaption></figure>

<div class="ut-table-wrap"><table><thead><tr><th>判斷位置</th><th>本例使用的資料</th><th>結果</th></tr></thead><tbody><tr><td><code>MatchedUserScopes</code></td><td><code>CrmShopMemberCard:5</code></td><td>卡別資格通過</td></tr><tr><td><code>ConsumerTags</code></td><td><code>FirstPurchase</code></td><td>首購必要條件通過</td></tr><tr><td><code>Thresholds</code></td><td><code>AllUserScope</code></td><td>取出滿 800 元給 80 點</td></tr><tr><td><code>IsMatch</code></td><td>符合商品售價 900 元</td><td>900 元達到 800 元門檻</td></tr></tbody></table></div>

<div class="ut-note"><p><code>MatchedUserScopes</code> 決定是否符合活動對象，<code>VisibleUserScopes</code> 決定活動是否可見，兩者各自呼叫 scope 的 <code>IsInScope</code>。活動若要求首購，規則建立時會把 <code>FirstPurchase</code> 放進 <code>ConsumerTags</code>；引擎要求其中<strong>全部</strong> tag 都存在。<code>AllUserScope.IsInScope</code> 直接回傳 <code>true</code>。</p></div>

<figure class="ut-figure"><h3>通用與卡別門檻的 key 在建立規則時決定</h3><div class="ut-diagram ut-compact" tabindex="0" role="region" aria-label="CRM 卡 ID 轉成回饋 Threshold key">
{% mermaid %}
flowchart TB
  rule["RewardPointRuleList 的一筆規則"] --> card{"CrmShopMemberCardId = 0？"}
  card -->|"是"| all["key = AllUserScope"]
  card -->|"否"| tier["key = CrmShopMemberCard:ID"]
  all --> dictionary["寫入 Thresholds 字典"]
  tier --> dictionary
{% endmermaid %}
</div><figcaption><code>RewardReachPriceWithPoint2RuleService.GetPromotionEngineRule</code> 在組成活動規則時建立 key。購物車計算時讀取既有規則，不在每次請求中重新建立門檻。</figcaption></figure>

<p>規則建立時也會把 <code>RewardPointRuleList</code> 的 <code>Condition</code> 與 <code>Point</code> 組成 <code>ReachPricePointPairs</code>。條件無法轉為數字、點數缺失，或 <code>Thresholds.Add</code> 遇到重複 key，都會失敗。給點處理階段會再用同一個 <code>GetThreshold</code> 選點數。</p>

<h2>與判斷對照的原始碼</h2>
<p>以下程式碼分別來自 Promotion Frontend API 與它使用的 Promotion Engine。引擎的 <code>IsMatch</code> 在活動對象、必要 tag 等條件通過後，才取門檻並檢查金額。</p>

<details><summary>接收請求並建立 UserContext：CalculateController、BaseProcessGroup</summary>
<p><code>CalculateController.CartCalculateAsync</code> 將請求交給計算 service；<code>BaseProcessGroup.CreateShoppingCartContext</code> 將 <code>User.Tags</code> 傳給引擎：</p>

```csharp
[HttpPost("cart-calculate")]
[ProducesResponseType(typeof(ApiResponseEntity<CalculateResponseEntity>), 200)]
[ProducesResponseType(typeof(ApiErrorResponseEntity<object>), 400)]
[ProducesResponseType(typeof(ApiErrorResponseEntity<object>), 500)]
public async Task<IActionResult> CartCalculateAsync([FromBody] CalculateRequestEntity request)
{
    var result = await _calculateService.CalculateShoppingCartAsync(_traceContext.ShopId, request);

    var response = new ApiResponseEntity<object>()
    {
        //// 詳細資訊
        Data = result,
    };

    if (request.Options.IsVerbose == false)
    {
        //// 必要資訊
        response.Data = result.ToParent();
    }

    return Ok(response);
}
```

```csharp
var userContext = new UserContext(context.Calculate.User.Id, context.Calculate.User.Tags);
```
</details>

<details><summary>檢查資格：PromotionCommonRuleBase.IsMatch</summary>
<p>會員 scope 不符或活動必要 tag 不齊，規則就返回 <code>false</code>。<code>ConsumerTags</code> 的檢查使用 <code>All</code>，代表活動要求的 tag 必須全部存在。</p>

```csharp
if (!this.IsUserScopeMatched(context.Consumer))
{
    return false;
}

if (this.IsBirthdayMonthEnabled && context.Consumer.Tags.Contains(UserTagConstants.CurrentBirthdayMonth) == false)
{
    return false;
}

if (!this.IsConsumerTagMatched(context.Consumer))
{
    return false;
}
```

```csharp
if (this.ConsumerTags.All(tag => context.Tags.Contains(tag)) == false)
{
    return false;
}
```
<p>這兩段分別節錄自同一個引擎類別的 <code>IsMatch</code> 與 <code>IsConsumerTagMatched</code>；原方法還會檢查其他條件。</p>
</details>

<details><summary>選門檻與檢查金額：RewardReachPriceWithPoint2</summary>
<p><code>GetThreshold</code> 枚舉使用者 tags，第一個命中的字典 key 就是本次使用的門檻。找不到或金額未達時，<code>IsMatch</code> 返回 <code>false</code>。</p>

```csharp
public override bool IsMatch(ShoppingCartContext context)
{
    if (!base.IsMatch(context)) return false;

    var threshold = this.GetThreshold(context.Consumer);
    if (threshold == null) return false;

    var minPricePair = threshold.ReachPricePointPairs.OrderBy(x => x.ReachPrice).FirstOrDefault();
    return minPricePair != null && this.GetMatchedProductScopeItems(context).Sum(x => x.SalePrice) >= minPricePair.ReachPrice;
}
```

```csharp
private RewardReachPriceWithPointThreshold GetThreshold(UserContext userContext)
{
    if (Thresholds == null) return null;

    foreach (var tag in userContext.Tags)
    {
        if (Thresholds.TryGetValue(tag, out var threshold))
        {
            return threshold;
        }
    }

    return null;
}
```
</details>

<details><summary>建立門檻 key：RewardReachPriceWithPoint2RuleService</summary>
<p>這是活動規則建立階段的程式碼。<code>CrmShopMemberCardId = 0</code> 會產生通用 key，其餘則產生卡別 key。</p>

```csharp
var crmShopMemberCard = rewardPointRule.CrmShopMemberCardId == 0 ?
    nameof(AllUserScope) :
    $"CrmShopMemberCard:{rewardPointRule.CrmShopMemberCardId}";

thresholds.Add(crmShopMemberCard, rewardReachPriceWithPointThreshold);
```
</details>
</div>
<!-- endtab -->

<!-- tab 優先序 -->
<div class="ut-article">
<div class="ut-hero"><h2>同時命中兩組門檻，程式沒有明訂誰優先</h2><p>Cart 可能同時送出 <code>AllUserScope</code> 與卡別 tag。若活動也同時設定通用和卡別門檻，實際選取取決於引擎先枚舉到哪個 tag。</p></div>

<figure class="ut-figure"><h3>同一會員，兩條可能的門檻路徑</h3><div class="ut-diagram ut-compact" tabindex="0" role="region" aria-label="同時命中通用與卡別門檻的兩種可能結果">
{% mermaid %}
flowchart TB
  tags["UserContext.Tags 含兩個 key"] --> first{"先枚舉到哪個命中 tag？"}
  first -->|"AllUserScope"| general["使用滿 1000 元給 50 點"]
  first -->|"CrmShopMemberCard:5"| tier["使用滿 800 元給 80 點"]
{% endmermaid %}
</div><figcaption>此圖是依程式碼的條件式推演，不是單次實測結果，也不代表兩組門檻會一起套用。</figcaption></figure>

<p><code>RewardReachPriceWithPoint2.GetThreshold</code> 以 <code>foreach (var tag in userContext.Tags)</code> 找第一個命中值，找到就返回。Cart 雖先把 <code>AllUserScope</code> 放進陣列，Frontend API 建立 <code>UserContext</code> 時會轉成 <code>HashSet&lt;string&gt;</code>。目前沒有明確的卡別優先或通用優先規則，不能把集合枚舉順序當作業務保證。</p>

<div class="ut-note"><p>若活動只設定一組 <code>AllUserScope</code> 門檻，Cart 固定附上的同名 tag 就能讓引擎找到它；若從 Cart 移除該 tag，活動對象設為「全部」仍可通過，但這類回饋規則會找不到通用門檻。</p></div>
</div>
<!-- endtab -->

{% endtabs %}
