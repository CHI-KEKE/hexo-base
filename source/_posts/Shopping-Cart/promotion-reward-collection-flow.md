---
title: 回饋給券活動商品異動的全貌鏈路
date: 2026-09-18 10:00:00
categories: Shopping-Cart
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/promotion/promotion-landing.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/promotion/promotion-landing.png
tags:
toc: true
toc_number: false
comments:
---

{% tabs promotion-reward-collection-flow %}

<!-- tab 全貌鏈路 -->

<style>
.rc-flow{--rc-ink:#493b2d;--rc-muted:#71624e;--rc-line:#e4d8bf;--rc-panel:#fbf7ef;--rc-accent:#57753f;--rc-bear:#a06a41;--rc-diagram-bg:#fffdf7;color:var(--rc-ink);line-height:1.9;overflow-wrap:anywhere}
.rc-flow *{box-sizing:border-box}
.rc-flow h2,.rc-flow h3,.rc-flow h4{color:var(--rc-ink)}
.rc-flow h3{margin-top:2.5em;margin-bottom:1.1em;font-size:1.15em;border-bottom:1px dashed var(--rc-line);padding-bottom:12px}
.rc-lead{position:relative;overflow:hidden;padding:28px 72px 28px 26px;border-radius:24px;background:radial-gradient(circle at 12% 10%,#ffffff12,transparent 50%),linear-gradient(150deg,#6f9250,#547a3d 60%,#3f5f2e);color:#fffbed;margin:20px 0 30px;box-shadow:0 6px 18px #59462212}
.rc-lead::before{content:'🌼';position:absolute;right:22px;top:14px;font-size:20px;opacity:.7}
.rc-lead::after{content:'🐻';position:absolute;right:18px;bottom:15px;font-size:32px}
.rc-lead p{margin:0;font-size:1em;line-height:1.9}
.rc-figure{border:1px solid var(--rc-line);border-radius:20px;overflow:hidden;margin:24px 0;background:var(--rc-diagram-bg)}
.rc-diagram{padding:24px 16px;overflow-x:auto;background:var(--rc-diagram-bg)}
.rc-diagram .mermaid-wrap{margin:0}
.rc-diagram svg{display:block;margin:auto;width:100%;min-width:600px;max-width:none!important;height:auto}
.rc-diagram.rc-decisions svg{min-width:1000px}
.rc-diagram.rc-select svg{min-width:420px;max-width:640px!important}
.rc-diagram.rc-compare svg{min-width:270px;max-width:500px!important}
.rc-diagram:focus-visible{outline:2px solid var(--rc-accent);outline-offset:-3px}
.rc-figure figcaption{background:var(--rc-panel);color:var(--rc-muted);padding:14px 18px;font-size:13px;border-top:1px solid var(--rc-line)}
.rc-flow .rc-figure h4{margin:0;padding:17px 20px;background:var(--rc-panel);font-size:1em}
#article-container .rc-flow code{overflow-wrap:anywhere;color:var(--rc-bear);background:var(--rc-panel)}
.rc-flow table{font-size:14px;width:100%}
.rc-flow th{background:var(--rc-panel);color:var(--rc-ink)}
.rc-flow th,.rc-flow td{white-space:normal;overflow-wrap:anywhere;border-color:var(--rc-line);padding:12px}
.rc-flow .rc-version-table{table-layout:fixed}
.rc-flow .rc-version-table th:nth-child(1){width:28%}
.rc-flow .rc-version-table th:nth-child(2){width:28%}
.rc-note{border-left:4px solid var(--rc-bear);border-radius:0 16px 16px 0;padding:18px 20px;background:var(--rc-panel);margin:24px 0}
.rc-evidence{border:1px solid var(--rc-line);border-radius:16px;padding:16px 20px;margin:24px 0;background:var(--rc-panel)}
.rc-evidence summary{cursor:pointer;color:var(--rc-accent);font-weight:700}
.rc-evidence[open] summary{margin-bottom:18px}
.rc-evidence li{margin:10px 0}
.rc-flow .cozy-line-steps{list-style:none;margin:26px 0;padding:0 0 0 84px;position:relative}
.cozy-line-steps::before{content:'';position:absolute;left:30px;top:18px;bottom:22px;width:2px;background:linear-gradient(var(--rc-bear),var(--rc-accent));opacity:.5}
.rc-flow .cozy-line-steps li{position:relative;margin:0 0 26px;padding:0 0 4px}
.cozy-line-steps .cl-time{position:absolute;left:-84px;top:0;width:62px;line-height:38px;border:1px solid var(--rc-line);border-radius:24px;background:var(--rc-panel);text-align:center;color:var(--rc-bear);font-size:14px;font-weight:700}
.cozy-line-steps .cl-title{display:block;padding-top:4px;font-weight:700}
.cozy-line-steps .cl-desc{display:block;color:var(--rc-muted);margin-top:5px}
[data-theme="dark"] .rc-flow{--rc-ink:#ece5d6;--rc-muted:#c6bca8;--rc-line:#575744;--rc-panel:#2b3025;--rc-accent:#b4cd92;--rc-bear:#e1b68c;--rc-diagram-bg:#242a20}
[data-theme="dark"] .rc-lead{background:linear-gradient(150deg,#4b6538,#354d29)}
[data-theme="dark"] .rc-diagram .cluster rect{fill:#343d2d!important;stroke:#8e9f78!important}
[data-theme="dark"] .rc-diagram .cluster-label span{color:#ece5d6!important}
.rc-sms{counter-reset:sms-section}
.rc-sms .rc-lead{padding:30px 72px 30px 28px;background:radial-gradient(ellipse at 100% 100%,#9cbb7238 0,transparent 62%),linear-gradient(135deg,#6c8950,#405e32);border:1px solid #8ea575;box-shadow:0 12px 30px #354b2518}
.rc-sms .rc-kicker{font-size:12px;letter-spacing:.16em;text-transform:uppercase;opacity:.82;margin:0 0 14px}
.rc-sms .rc-lead .rc-hero-title{font-size:1.45em;line-height:1.5;font-weight:700;margin-bottom:14px;color:#fffbed}
.rc-sms h3{counter-increment:sms-section;display:flex;align-items:center;gap:12px;border:0;margin-top:2.7em}
.rc-sms h3::before{content:counter(sms-section,decimal-leading-zero);flex:none;display:grid;place-items:center;width:36px;height:36px;border-radius:50%;background:var(--rc-panel);border:1px solid var(--rc-line);color:var(--rc-bear);font-size:13px;font-weight:600}
.rc-sms .rc-figure{box-shadow:0 8px 24px #5946220a;border-radius:22px;margin-top:18px}
.rc-sms .rc-figure h4{font-weight:600;border-bottom:1px dashed var(--rc-line);letter-spacing:.025em}
.rc-sms .rc-diagram.rc-entry svg{min-width:340px;max-width:520px!important}
.rc-sms .rc-diagram.rc-sequence svg{min-width:700px;max-width:950px!important}
.rc-sms .rc-diagram.rc-state svg{min-width:290px;max-width:440px!important}
.rc-sms .rc-sequence rect.actor{rx:12;ry:12;fill:#edf3e4!important;stroke:#7a9a5e!important}
.rc-sms .rc-sequence text.actor,.rc-sms .rc-sequence text.actor tspan{fill:#3f542d!important}
.rc-sms .rc-sequence line[id^="actor"]{stroke:var(--rc-muted)!important;stroke-dasharray:4 5!important}
.rc-sms .rc-sequence rect.note{fill:#fbf7ef!important;stroke:#b49b78!important;rx:8;ry:8}
.rc-sms .rc-sequence .noteText,.rc-sms .rc-sequence .noteText tspan{fill:#493b2d!important}
.rc-sms .rc-field-table{table-layout:fixed}
.rc-sms .rc-field-table th:nth-child(1),.rc-sms .rc-field-table th:nth-child(2){width:28%}
.rc-sms .rc-note{border-left-color:var(--rc-accent);box-shadow:0 5px 18px #59462206}
.rc-batch .rc-diagram.rc-diff svg{min-width:560px;max-width:760px!important}
.rc-batch .rc-diagram.rc-rebuild svg{min-width:420px;max-width:580px!important}
.rc-batch .rc-diagram.rc-history-risk svg{min-width:480px;max-width:480px!important}
@media(max-width:600px){.rc-sms .rc-lead{padding:24px 48px 24px 20px}.rc-sms .rc-lead .rc-hero-title{font-size:1.25em}.rc-sms h3{gap:9px}.rc-sms .rc-field-table th:nth-child(1),.rc-sms .rc-field-table th:nth-child(2){width:29%}}
@media(max-width:600px){.rc-lead{padding:22px 52px 22px 18px}.rc-lead::after{font-size:25px;right:12px}.rc-lead::before{right:16px;font-size:16px}.rc-note,.rc-evidence{padding:15px}.rc-diagram{padding:18px 10px}.rc-flow th,.rc-flow td{padding:9px 7px;font-size:13px}.rc-flow .rc-version-table th:nth-child(1){width:31%}.rc-flow .rc-version-table th:nth-child(2){width:26%}.rc-flow .cozy-line-steps{padding-left:76px}.cozy-line-steps .cl-time{left:-76px}}
</style>

<div class="rc-flow">

## 全貌鏈路

<div class="rc-lead">
<p>同樣是修改回饋給券活動的商品，從後台畫面圈選與從批次匯入進入，會走到不同的 API。畫面圈選直接修改原商品集合；批次異動會先比較商品清單，再更新活動引用的集合。</p>
</div>

這裡的商品集合是 `collection`，由 `collectionId` 識別。以下聚焦 `RewardReachPriceWithCoupon` 已有指定／排除商品集合的流程；實際執行仍需通過 API 驗證。

### 呼叫來源：SMS 畫面與 SCM NMQ 批次

<figure class="rc-figure">
<div class="rc-diagram" tabindex="0" role="region" aria-label="SMS 與批次商品異動的呼叫來源">

{% mermaid %}
flowchart TB
    subgraph SmsSource["SMS 後台入口"]
        Screen["給券活動商品圈選"] --> Edit["EditTargetIdList"]
        Upload["回饋商品批次匯入"] --> Task["建立批次任務"]
    end
    Task -.->|"批次交接"| Nmq["SCM NMQ：商品批次處理"]
    Nmq --> Client["SCM API Client"]
    Client --> Scm["SCMAPIV2：ModifyPromotionSalePages"]
    subgraph WebApi["Promotion WebAPI"]
        CollectionApi["collection update"]
        SalePageApi["salepage-update"]
    end
    Edit -->|"HTTP POST"| CollectionApi
    Scm -->|"HTTP POST"| SalePageApi
    classDef service fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    class Screen,Edit,Upload,Task,Nmq,Client,Scm,CollectionApi,SalePageApi service
    style SmsSource fill:#f6efdf,stroke:#b49b78,color:#493b2d
    style WebApi fill:#f6efdf,stroke:#b49b78,color:#493b2d
{% endmermaid %}

</div>
<figcaption>實線表示呼叫方向，虛線表示批次任務交接。第二條路徑由 SCMAPIV2 直接呼叫 Promotion WebAPI，SCM NMQ 是它的上游批次來源。</figcaption>
</figure>

<table>
<thead><tr><th>呼叫端</th><th>接收端與方法</th><th>完整 API 路徑</th></tr></thead>
<tbody>
<tr><td>SMS 前端</td><td>SMS <code>EditTargetIdList</code></td><td><code>Api/PromotionEngine/EditTargetIdList</code></td></tr>
<tr><td>SMS 後端</td><td>Promotion WebAPI，<code>POST</code></td><td><code>/api/salepage-collections/update</code></td></tr>
<tr><td>SCM API Client</td><td>SCMAPIV2，<code>POST</code></td><td><code>/v2/Promotion/ModifyPromotionSalePages</code></td></tr>
<tr><td>SCMAPIV2</td><td>Promotion WebAPI，<code>POST</code></td><td><code>/api/promotion-rules/salepage-update</code></td></tr>
</tbody>
</table>


SCM NMQ 由 `BatchModifyPromotionSalePageService.DoProcess` 呼叫 Client 的 `ModifyPromotionSalePages`。給券活動符合 SCMAPIV2 的轉送條件，因此進入 `salepage-update`。

### 處理分支：原集合增刪、重建與刪除

<figure class="rc-figure">
<div class="rc-diagram rc-decisions" tabindex="0" role="region" aria-label="Promotion WebAPI 的 collection 處理分支">

{% mermaid %}
flowchart TB
    Collection["collection update"] --> Content["CollectionService：原集合增刪商品"]
    Content --> Same["collectionId 不變"]
    Content --> Sync["建立 PromotionTag 同步任務"]
    SalePage["salepage-update"] --> Diff{"商品有實際異動？"}
    Diff -->|"否"| Return["直接返回，不重建"]
    Diff -->|"是"| Update["PromotionEngineService.UpdateAsync"]
    Save["活動 update API"] --> Update
    Update --> Scope{"這次處理的範圍"}
    Scope -->|"SalePage，已有 fixed collection"| New["建立新 collection，填入商品全集"]
    New --> Link["更新活動關聯與規則；保留舊 collection"]
    Scope -->|"Shop 或 None，存在舊 collection"| Delete["刪除該範圍目前引用的 collection"]
    classDef service fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef decision fill:#f5e8d3,stroke:#a06a41,color:#65442c
    classDef result fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    class Collection,Content,SalePage,Update,Save,New service
    class Diff,Scope decision
    class Same,Sync,Return,Link,Delete result
{% endmermaid %}

</div>
<figcaption>草地綠為處理步驟，棕色菱形為判斷，奶白色為結果；配色用於區分類型，不代表風險程度。圖中只展開給券活動的既有 fixed 商品集合，以及切換成全站或取消排除範圍的分支。</figcaption>
</figure>

`CollectionService` 直接增刪原集合，並建立 `SyncCollectionToPromotionTagJob`。這條路徑不經過活動的 `UpdateAsync`。

`salepage-update` 會比較異動前後的商品清單。有實際新增或移除才進入 `UpdateAsync`；重複新增已有商品、移除不存在的商品，都不會在這個差異分支重建集合。

<div class="rc-note">
<strong>活動儲存也能直接進入更新流程。</strong> <code>POST /api/promotion-rules/update</code> 直接呼叫 <code>UpdateAsync</code>，沒有經過上述商品差異判斷。給券活動處理既有 fixed collection 時，即使商品清單相同，也會進入重建分支。<code>salepage-update</code> 呼叫 <code>UpdateAsync</code> 則是內部方法呼叫，不會再發送一次 HTTP update 請求。
</div>

範圍由「全站排除商品」改成「全站活動」時，排除類型從 `SalePage` 變為 `None`，會刪除目前排除範圍引用的集合。這與一般商品異動重建後保留舊集合，是不同分支。

純全站且尚無排除集合時，`salepage-update` 的新增操作會先建立排除範圍，再進入商品比較；這個前置情境不包含在上圖的既有集合主線中。

<details class="rc-evidence">
<summary>鏈路來源對照</summary>

- SMS：`rewardCoupon.config.tsx:187` 的 `onUpdate` → `PromotionEngineService.EditTargetIdList:3641` → `Nine1PromotionWebApiHttpClient.UpdateCollectionSalepages:166`。
- SCM NMQ：`BatchModifyPromotionSalePageService.cs:182` → SCM Client `PromotionClient.cs:65`。
- SCMAPIV2：`PromotionService.ModifyPromotionSalePages:788` → `Nine1PromotionWebApiHttpClient.UpdateSalepageScopes:238`。
- Promotion WebAPI：`CollectionService.cs:76` 處理原集合；`PromotionEngineService.cs:421` 比較商品，`:2819` 分流範圍，`:3049` 重建集合。

來源為 2026-09-16 的「回饋給券活動商品異動與 Collection 生命週期鏈路分析」。以上為本機程式碼所確認的呼叫鏈，未比對線上部署版本。

</details>

</div>

<!-- endtab -->

<!-- tab 歷史保留 -->

<div class="rc-flow">

## 歷史保留：規則與商品範圍

<div class="rc-lead">
<p>訂單成立後，活動商品可能已經異動，回饋卻還沒開始計算。此時除了找回下單當時的活動規則，也要考慮規則引用的商品集合，是否仍保有當時的內容。</p>
</div>

### 一筆延後計算的訂單

以下是假設案例，用來說明回饋計算時間與下單時間不同時，歷史資料的用途。活動原本適用商品甲、乙，後來移除商品甲；這次異動走重建既有 fixed collection 的流程，且更新成功。

<ol class="cozy-line-steps">
<li><span class="cl-time">10:00</span><span class="cl-title">建立活動版本 V1。</span><span class="cl-desc">V1 引用舊集合，包含商品甲、乙。</span></li>
<li><span class="cl-time">10:30</span><span class="cl-title">消費者購買商品甲。</span><span class="cl-desc">這筆訂單對應下單當時的 V1。</span></li>
<li><span class="cl-time">11:00</span><span class="cl-title">活動移除商品甲，建立版本 V2。</span><span class="cl-desc">V2 引用新集合，只包含商品乙；本次重建未刪除舊集合。</span></li>
<li><span class="cl-time">12:00</span><span class="cl-title">Worker 開始計算這筆訂單的回饋。</span><span class="cl-desc">使用 10:30 的訂單時間查詢規則，選回 V1。</span></li>
</ol>

這裡只討論商品範圍的歷史保留。商品甲是否最終獲得回饋，仍需由該版本的完整活動條件與計算結果決定。

### 歷史規則依訂單時間選取

以訂單的 10:30 為查詢時間，先篩選符合時間條件的紀錄，再取最近一次活動更新。

<figure class="rc-figure">
<div class="rc-diagram rc-select" tabindex="0" role="region" aria-label="依訂單時間篩選歷史規則的流程">

{% mermaid %}
flowchart TB
    Order["訂單時間：10:30"] --> Filter{"活動更新不晚於 10:30？"}
    Filter -->|"V1：10:00，符合"| Pick["取符合條件中最近的更新：V1"]
    Filter -->|"V2：11:00，不符合"| Skip["V2 不列入本次候選"]
    Pick --> Snapshot["讀取 V1 的 S3 規則快照"]
    Snapshot --> Calculate["使用 V1 規則，以 10:30 作為計算時間"]
    classDef step fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef decision fill:#f5e8d3,stroke:#a06a41,color:#65442c
    classDef result fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    class Order,Pick,Snapshot,Calculate step
    class Filter decision
    class Skip result
{% endmermaid %}

</div>
<figcaption>箭頭表示查詢與使用規則的順序。圖中只比較案例的 V1、V2，實際選取依活動更新時間，不是直接取最大的版本編號；未展開查無紀錄或其他驗證分支。</figcaption>
</figure>

<details class="rc-evidence">
<summary>展開規則查詢方法與快照欄位</summary>

給券 Worker 使用 `OrderDateTime` 呼叫 `GetAndCheckPromotionRuleAsync`，再經 `GetPromotionRuleRecordAsync` 查詢歷史規則。

WebAPI 先篩選 `PromotionEngineDateTime <= OrderDateTime` 的紀錄，再取活動更新時間最大的一筆，讀取其 S3 快照。因此案例中的查詢時間是 10:30，會選取 10:00 的 V1，而不是 11:00 的 V2。這個選取方式也不是直接取最大的 `Version`。

取得規則後，Worker 將該版本的 `RuleJson` 放入計算請求，並將 `CalculateDateTime` 設為 `OrderDateTime`。規則快照封裝包含 `Rule`、`PromotionEngineDateTime`、`IncludeCollectionIds` 與 `ExcludeCollectionIds` 等資料；其中的集合 ID，將歷史規則連到對應的商品範圍。

</details>

### 重建集合，隔離本次商品異動

兩種做法都能得到「目前只剩商品乙」的清單，差別在於舊規則引用的集合是否跟著改變。

<figure class="rc-figure">
<h4>原地修改：舊規則仍指向被修改的集合</h4>
<div class="rc-diagram rc-compare" tabindex="0" role="region" aria-label="原地修改集合後舊規則的引用關係">

{% mermaid %}
flowchart TB
    OldRule["V1：舊規則"] -->|"仍引用舊 ID"| Same["同一集合：甲、乙改成只剩乙"]
    Current["目前活動"] -->|"沿用舊 ID"| Same
    classDef rule fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef collection fill:#f5e8d3,stroke:#a06a41,color:#65442c
    class OldRule,Current rule
    class Same collection
{% endmermaid %}

</div>
<figcaption>箭頭表示引用關係。這是沿用同一 ID 的對照情境，不假設 SMS 原地修改會新增 V2。若計算端直接讀取該集合、且沒有其他歷史快照保護，選回 V1 仍可能讀到異動後的商品範圍。</figcaption>
</figure>

<figure class="rc-figure">
<h4>重建集合：新舊規則各自引用一份商品範圍</h4>
<div class="rc-diagram rc-compare" tabindex="0" role="region" aria-label="重建後新舊規則分別引用不同商品集合">

{% mermaid %}
flowchart TB
    OldRule["V1：10:00 的規則"] -->|"引用舊 ID"| OldCollection["舊集合：商品甲、乙"]
    NewRule["V2：11:00 的規則"] -->|"引用新 ID"| NewCollection["新集合：商品乙"]
    classDef rule fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef collection fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    class OldRule,NewRule rule
    class OldCollection,NewCollection collection
{% endmermaid %}

</div>
<figcaption>由上往下閱讀，箭頭表示規則引用集合，不代表 HTTP 呼叫或執行順序。此圖延續上述假設案例，只呈現重建成功後的引用關係；舊集合未被本次更新覆蓋或刪除。</figcaption>
</figure>

<details class="rc-evidence">
<summary>展開重建方法與原地修改的推導前提</summary>

`ReCreateCollectionAndUpdateRelationAsync` 建立新集合、填入更新後的商品全集，再更新活動關聯。新 ID 會寫入活動規則，更新流程也會保存新的 RuleRecord 與 S3 快照；重建方法本身沒有刪除舊集合。

如果反過來沿用舊 ID，直接把舊集合中的商品甲移除，舊規則即使仍被保存，引用的集合內容也已經改變。在計算端透過該 ID 讀取商品資格、且沒有其他歷史快照機制介入的前提下，選回 V1 仍可能取得異動後的商品範圍。

</details>

<div class="rc-note">
<strong>保存規則 JSON，不等於保存它引用的所有資料。</strong> 重建並保留舊集合，可以避免本次更新覆蓋舊規則引用的商品範圍。但這不表示集合天生不可修改，也不表示其他流程永遠不會刪除它。
</div>

### 三種識別與版本，各自保存什麼

<table class="rc-version-table">
<thead><tr><th>資料</th><th>代表的意義</th><th>歷史保留的判讀界線</th></tr></thead>
<tbody>
<tr><td><code>RuleRecord.Version</code></td><td>活動規則歷程的遞增版本編號。</td><td>目前查詢依活動更新時間選取紀錄，不是直接選最大版本號。</td></tr>
<tr><td><code>CollectionId</code></td><td>一份商品集合的識別碼。</td><td>規則保存 ID，不代表該 ID 對應的商品內容不可修改。</td></tr>
<tr><td><code>UpdateIdx</code></td><td>同一個集合的內容異動版本。</td><td>目前分析尚不能證明計算端會使用它取得歷史商品內容。</td></tr>
</tbody>
</table>

因此，若要改成所有版本都沿用同一個集合，還需要可保存、可讀取歷史商品範圍的機制，例如依 `CollectionId + 版本` 查詢，或保存完整商品快照。這些是可評估的設計方式，不是本次已確認的現行能力。

### 已確認的保留行為與待查事項

依分析文件，已確認 Worker 會依訂單時間選取歷史規則，也已確認給券活動的重建方法保留舊集合。兩者支持「重建用來隔離不同活動版本的商品範圍」這個設計目的推論；原始 Story 的需求說明尚未核對。

<table>
<thead><tr><th>情境</th><th>已確認行為</th><th>還需要查核</th></tr></thead>
<tbody>
<tr><td>SMS 原地修改集合</td><td>不會進入活動整體更新與重新產生 RuleRecord 的流程。</td><td>如果舊規則引用同一個 ID，計算端是否另有商品快照或版本查詢保護？</td></tr>
<tr><td>範圍切換時刪除集合</td><td>目前範圍引用的集合會被呼叫刪除，歷史規則仍可能引用它。</td><td>下游刪除語意與計算端的讀取方式，會如何影響歷史資料？</td></tr>
<tr><td>商品相同仍重建</td><td>活動更新進入既有 fixed collection 的重建分支時，不比較商品是否相同。</td><td>歷史保留需求本身不足以證明每次都必須換 ID。是否能共用集合，仍需確認關聯、版本及其他副作用。</td></tr>
</tbody>
</table>

<div class="rc-note">
<strong>尚不能據此判定已發生錯算。</strong> 本次來源尚未追到底層計算服務如何取得集合中的商品資格，也未確認 Collection Service 的刪除策略、保存期限與清理機制。「本次重建保留舊集合」是已確認行為；「所有歷史商品範圍都能永久還原」則尚無足夠證據。
</div>

<details class="rc-evidence">
<summary>歷史保留的來源與提交紀錄</summary>

- 規則封裝：WebAPI `PromotionEngineService.cs:872`，包含規則、活動更新時間與適用／排除集合 ID。
- 版本寫入：WebAPI `PromotionEngineRuleRecordService.cs:57`，上傳 S3 並新增帶版本及更新時間的 RuleRecord。
- 訂單時間：Worker `PromotionRewardCouponJob.cs:273`，使用 `OrderDateTime` 取得規則；`PromotionRewardCalculateServiceBase.cs:456` 傳入歷史規則查詢。
- 版本選取：WebAPI `PromotionEngineService.cs:4297`，篩選不晚於查詢時間的紀錄，取最近一次活動更新並讀取 S3 快照。
- 計算請求：Worker `PromotionRewardCalculateServiceBase.cs:330`，使用歷史 `RuleJson`，並將計算時間設為訂單時間。
- 集合重建：WebAPI `PromotionEngineService.cs:3049`，建立新集合並更新關聯，方法本身沒有刪除舊集合。
- 提交 `337b3dbb`：`VSTS372853 - 新版給點活動異動Collection 將會新增而非覆蓋`，同次加入集合重建及活動更新時寫入 RuleRecord／S3。
- 提交 `e7929ea7`：`VSTS484767 - 更新活動_滿額贈券支援重建collectionId`，將給券加入 fixed collection 重建支援清單。

來源為 2026-09-16 的「回饋給券活動商品異動與 Collection 生命週期鏈路分析」第六、七、九、十節。以上轉述該文件的本機靜態分析與 Git 查核結果，未重新比對線上部署版本；提交紀錄能證明重建是刻意加入的行為，不能替代原始需求說明。

</details>

</div>

<!-- endtab -->

<!-- tab SMS 商品圈選 -->

<div class="rc-flow rc-sms">

## SMS 商品圈選：直接修改原 Collection

<div class="rc-lead">
<p class="rc-kicker">03 ／ SMS 商品圈選</p>
<p class="rc-hero-title">同一份集合，更新裡面的商品</p>
<p>後台圈選商品時，畫面會帶著既有的集合 ID，把這次選取的商品送往後端。新增完成後，活動仍引用原本的集合，改變的是集合裡的商品內容。</p>
</div>


### 起點：畫面必須已有集合 ID

給券 UI 的 `onUpdate` 先檢查 `targetTypeCollectionId`。已有 ID 才組成新增請求；尚無 ID 時，此回呼直接返回。

<figure class="rc-figure">
<h4>入口判斷 ／ 是否已有可修改的集合</h4>
<div class="rc-diagram rc-entry" tabindex="0" role="region" aria-label="SMS 給券商品圈選的既有集合判斷">

{% mermaid %}
flowchart TB
    Entry["給券商品圈選：onUpdate"] --> Exists{"已有集合 ID？"}
    Exists -->|"有"| Add["組成新增請求：IsRemove = false"]
    Add --> Send["呼叫 editTargetIdList"]
    Exists -->|"沒有"| Return["直接返回，不送出這次請求"]
    classDef step fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef decision fill:#f5e8d3,stroke:#a06a41,color:#65442c
    classDef result fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    class Entry,Add,Send step
    class Exists decision
    class Return result
{% endmermaid %}

</div>
<figcaption>箭頭表示回呼中的判斷與呼叫方向。「沒有 ID」只代表此 onUpdate 不送出請求，不表示整個活動建立流程都不會建立集合。</figcaption>
</figure>

### 主鏈路：從圈選到原集合新增商品

SMS 後端轉換欄位後，呼叫 Promotion WebAPI 的 collection update。WebAPI 使用傳入的集合 ID 異動商品，再建立 PromotionTag 同步任務。

<figure class="rc-figure">
<h4>一次新增請求 ／ 由左至右跨服務，由上往下看順序</h4>
<div class="rc-diagram rc-sequence" tabindex="0" role="region" aria-label="SMS 圈選新增商品至 Collection API 的時序圖">

{% mermaid %}
sequenceDiagram
    participant UI as SMS 前端
    participant SMS as SMS 後端
    participant API as Promotion WebAPI
    participant COL as Collection API
    UI->>SMS: EditTargetIdList：原集合 ID、選取商品
    activate SMS
    SMS->>SMS: 驗證登入與活動，轉換請求欄位
    SMS->>API: POST collection update
    activate API
    Note over SMS,API: IsRemoved = false：本圖為新增方向
    API->>COL: 使用原 CollectionId 新增商品
    activate COL
    COL-->>API: 商品異動結果
    deactivate COL
    API->>API: 稽核處理、建立 PromotionTag 同步任務
    Note over API: 建立任務不等於同步已完成
    API-->>SMS: 本次處理結果
    deactivate API
    SMS->>SMS: 再取得商品數量
    SMS-->>UI: 處理結果與 TotalCount
    deactivate SMS
{% endmermaid %}

</div>
<figcaption>實線為呼叫，虛線為回傳，細長方塊表示處理期間。圖中合併各服務內的 Controller、Service 與 Client，只畫文件確認的新增成功主線；商品數量查詢的下游細節未展開。窄螢幕可在圖內左右捲動。</figcaption>
</figure>

<details class="rc-evidence">
<summary>展開完整 API 路徑與內部責任</summary>

- SMS 前端 Service 呼叫 `Api/PromotionEngine/EditTargetIdList`，進入 SMS `PromotionEngineController.EditTargetIdList` 與同名 Service 方法。
- SMS `PromotionEngineService.EditTargetIdList` 驗證登入及活動，組成 `CollectionUpdateRequestEntity`。
- SMS `Nine1PromotionWebApiHttpClient.UpdateCollectionSalepages` 發送 `POST /api/salepage-collections/update`。
- Promotion WebAPI `CollectionController.Update` 依 `IsRemoved` 交給 `CollectionService` 的新增或移除方法。
- `CollectionHttpClientWithAudit` 使用原 `CollectionId` 呼叫下游，異動商品並處理稽核。
- `CollectionService` 建立 `SyncCollectionToPromotionTagJob`。時序圖中的自我呼叫是內部責任摘要，不表示同步任務已執行完成。
- SMS 再取得商品數量，將處理結果與 `TotalCount` 回傳前端。

</details>

### 請求欄位：商品與操作方向如何傳遞

畫面傳入的是「這次要異動的商品」，後端將欄位轉成 WebAPI 的請求格式，並沿用既有集合 ID。

<table class="rc-field-table">
<thead><tr><th>SMS 請求</th><th>WebAPI 請求</th><th>這條鏈路中的用途</th></tr></thead>
<tbody>
<tr><td><code>IsRemove</code></td><td><code>IsRemoved</code></td><td><code>false</code> 是新增，<code>true</code> 是移除；本章已定位的 UI 回呼傳入 <code>false</code>。</td></tr>
<tr><td><code>RequestIds</code></td><td><code>SalePageIdList</code></td><td>本次要新增或移除的商品 ID 清單。</td></tr>
<tr><td>既有集合 ID</td><td><code>CollectionId</code></td><td>指定要修改哪一份商品集合。</td></tr>
<tr><td>活動識別資料</td><td><code>PromotionEngineId</code></td><td>識別活動；與商品集合 ID 是不同用途。</td></tr>
<tr><td>商店資料</td><td><code>ShopId</code></td><td>指定此次操作的商店。</td></tr>
</tbody>
</table>

<div class="rc-note">
<strong>UI 的新增證據與 API 的增刪能力，需分開判讀。</strong> 分析文件定位到的給券 <code>onUpdate</code> 是新增方向。SMS 後端與 WebAPI 雖支援移除，仍不能推定所有給券 UI 移除操作都會即時走這條鏈路。
</div>

### 修改之後：ID 沿用，內容改變

假設活動 P 原本引用集合 A，內含商品 101、102；這次成功新增商品 103。

<figure class="rc-figure">
<h4>修改前後 ／ 活動 P 始終引用集合 A</h4>
<div class="rc-diagram rc-state" tabindex="0" role="region" aria-label="同一 collection 在新增商品前後的內容對照">

{% mermaid %}
flowchart TB
    Before["修改前：A 包含 101、102"] -->|"在原集合新增 103"| After["修改後：A 包含 101、102、103"]
    classDef before fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    classDef after fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    class Before before
    class After after
{% endmermaid %}

</div>
<figcaption>上下兩個方框是同一份集合在不同時間的內容，不是兩個不同的 collection。箭頭表示本次新增操作，collectionId 沒有更換。</figcaption>
</figure>

這條路徑不呼叫活動的 `UpdateAsync`，也沒有改走「重建 collection、重新產生活動 RuleRecord」的流程。稽核紀錄與 PromotionTag 同步任務，都不能視為活動整體更新。

第二章的歷史保留問題也因此成立：若舊規則引用同一個集合 ID，就需要進一步確認計算端如何讀取歷史商品範圍；僅憑本章鏈路，尚不能判定已造成錯算。

<details class="rc-evidence">
<summary>其他商品類型、補充欄位與查核邊界</summary>

- SMS `TargetType = Category` 改走動態 collection；`TargetType = MustSalePage` 改走必購商品處理，均不屬於本章一般 fixed 商品集合主線。
- WebAPI 的 `IsRemoved = true` 從原集合移除商品，`false` 在原集合新增商品，兩者皆沿用集合 ID。
- `TargetType`、`IsNeedRecordIo`、`UpdatedUser` 等欄位供歷程處理；collection 的 `UpdateIdx` 是同一集合的異動版本，不等於更換 `CollectionId`。
- 活動規則可保存帶前綴的集合識別值，呼叫下游前通常透過 `GetCollectionIdWithoutPrefix()` 去掉前綴，不能只按字串外觀判定是否換了集合。
- API 驗證失敗時不進入後續核心更新。分析文件另指出，SMS Service 會將 collection 修改 API 的 400／500 回應轉成後台對應例外與訊息；本章時序圖未展開這些例外分支。

</details>

<details class="rc-evidence">
<summary>SMS 商品圈選的來源對照</summary>

- 給券 UI：`rewardCoupon.config.tsx:187`，`onUpdate` 的既有集合判斷與新增請求。
- SMS 前端：`promotionEngine.service.ts:331`，`Api/PromotionEngine/EditTargetIdList`。
- SMS 後端：`PromotionEngineController.cs:743` → `PromotionEngineService.cs:3641` → `Nine1PromotionWebApiHttpClient.cs:166`。
- Promotion WebAPI：`CollectionController.cs:79` 的增刪分流；`CollectionService.cs:76` 的原集合異動及同步任務。

來源為 2026-09-16 的「回饋給券活動商品異動與 Collection 生命週期鏈路分析」第三、四、十、十一節。此章轉述文件的本機靜態分析；本次未重新核對來源程式碼或線上部署版本。行號僅作分析當時的追溯參考。

</details>

</div>

<!-- endtab -->

<!-- tab 批次商品異動 -->

<div class="rc-flow rc-sms rc-batch">

## 批次商品異動：從匯入任務到 Collection 重建

<div class="rc-lead">
<p class="rc-kicker">04 ／ 批次商品異動</p>
<p class="rc-hero-title">先比對商品，再更新活動引用的集合</p>
<p>商品清單從後台匯入後，交由批次任務處理。既有集合的商品確實有增減時，才進入活動更新，建立新集合並讓活動改用新的商品範圍。</p>
</div>


### 任務交接：從 SMS 匯入到 SCM NMQ

SMS 回饋活動商品匯入先建立批次任務，SCM NMQ 再解析資料並執行商品異動。任務建立與後續處理，是兩個不同階段。

<figure class="rc-figure">
<h4>任務來源 ／ 匯入後交由批次服務處理</h4>
<div class="rc-diagram rc-entry" tabindex="0" role="region" aria-label="SMS 匯入建立批次任務並交接 SCM NMQ">

{% mermaid %}
flowchart TB
    Upload["SMS：回饋活動商品匯入"] --> Create["CreateBatchTask：建立批次任務"]
    Create --> NmqTask["CreateBatchUploadNMQTask"]
    NmqTask -.->|"批次任務交接"| Process["SCM NMQ：解析並處理匯入資料"]
    classDef step fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef task fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    class Upload,Create,Process step
    class NmqTask task
{% endmermaid %}

</div>
<figcaption>實線表示建立任務的呼叫順序，虛線表示批次交接。圖中未指定佇列實體、交付協定或重試機制；建立任務不等於活動商品已更新完成。</figcaption>
</figure>

<details class="rc-evidence">
<summary>前端批次類型與 NMQ 處理服務</summary>

SMS 畫面 `pages/BatchUpLoad/SalePage/index.tsx` 選擇 `ModifyRewardPromotionSalePage`。共用流程 `AbstractCreateBatchTaskBaseService.CreateBatchTask` 會呼叫 `CreateBatchUploadNMQTask`。

但 SMS 的 `BatchModifyPromotionSalePageService.GetBatchUploadType()` 回傳 `BatchModifyPromotionSalePage`，匯入解析另支援 `ModifyRewardPromotionSalePage`。不能只看畫面選項，就推定最終 NMQ 任務類型字串。

<table>
<thead><tr><th>SCM NMQ 註冊的批次類型</th><th>共用處理服務</th></tr></thead>
<tbody>
<tr><td><code>BatchModifyPromotionSalePage</code></td><td><code>BatchModifyPromotionSalePageService</code></td></tr>
<tr><td><code>ModifyRewardPromotionSalePage</code></td><td><code>BatchModifyPromotionSalePageService</code></td></tr>
</tbody>
</table>

兩種類型在 `BatchUploadTaskProcessSetting` 都註冊到同一個處理服務，後續由 `DoProcess` 解析批次資料。

</details>

### 跨服務呼叫：SCMAPIV2 是 WebAPI 的直接呼叫端

SCM NMQ 組成商店、活動與商品增刪資料，透過 SCM API Client 呼叫 SCMAPIV2，再由 SCMAPIV2 轉送 Promotion WebAPI。

<figure class="rc-figure">
<h4>呼叫主線 ／ 批次處理經 SCM 公開 API 轉送</h4>
<div class="rc-diagram rc-sequence" tabindex="0" role="region" aria-label="SCM NMQ 經 Client 與 SCMAPIV2 呼叫 Promotion WebAPI 的時序">

{% mermaid %}
sequenceDiagram
    participant NMQ as SCM NMQ
    participant Client as SCM API Client
    participant SCM as SCMAPIV2
    participant API as Promotion WebAPI
    NMQ->>NMQ: 解析資料，組成商品增刪請求
    NMQ->>Client: ModifyPromotionSalePages
    activate Client
    Client->>SCM: POST ModifyPromotionSalePages
    activate SCM
    SCM->>SCM: 判斷活動是否符合轉送條件
    Note over SCM: 本章給券情境符合條件
    SCM->>API: POST salepage-update
    activate API
    API->>API: 比較商品；有差異才更新活動
    API-->>SCM: 處理結果
    deactivate API
    SCM-->>Client: API 回應
    deactivate SCM
    Client-->>NMQ: 批次處理結果
    deactivate Client
{% endmermaid %}

</div>
<figcaption>實線為呼叫，虛線為回傳，垂直虛線是參與者生命線。本圖只展開符合轉送條件的成功主線，完整路徑與其他轉送分支列於下方。窄螢幕可在圖內左右捲動。</figcaption>
</figure>

<div class="rc-note">
<strong>NMQ 是上游批次來源，SCMAPIV2 才直接呼叫 WebAPI。</strong> 其他系統也可能呼叫 SCM 公開 API，進入相同轉送鏈路；<code>salepage-update</code> 並非 NMQ 專用端點。
</div>

<details class="rc-evidence">
<summary>完整 API、請求欄位與轉送條件</summary>

- SCM NMQ 使用 Client Factory 建立 `IPromotionClient`，組成 `ShopId`、活動 `Id`、`ModifyType` 與 `SalePageIds`，呼叫 `promotionClient.ModifyPromotionSalePages(request)`。
- SCM API Client 發送 `POST /v2/Promotion/ModifyPromotionSalePages`，進入 SCMAPIV2 `PromotionController.ModifyPromotionSalePages` 與 `PromotionService.ModifyPromotionSalePages`。
- 符合條件時，SCMAPIV2 經 `ModifyPromotionSalePagesWithPromotionApi`，呼叫 `Nine1PromotionWebApiHttpClient.UpdateSalepageScopes`，發送 `POST /api/promotion-rules/salepage-update`。

<table>
<thead><tr><th>SCMAPIV2 判斷條件</th><th>處理去向</th></tr></thead>
<tbody>
<tr><td>MongoDB 活動 ID。</td><td>轉送 Promotion WebAPI。</td></tr>
<tr><td>非 MongoDB 活動，類型位於 <code>Nine1PromotionSwitchType</code>，且 <code>IsEnableSwitchToCollectionUI</code> 為 true。</td><td>轉送 Promotion WebAPI。</td></tr>
<tr><td>其餘情況。</td><td>留在 SCMAPIV2 原有處理流程。</td></tr>
</tbody>
</table>

依分析文件，給券類型位於 `Nine1PromotionSwitchType`，且 `IsEnableSwitchToCollectionUI` 對給券直接回傳 true，因此符合轉送條件。WebAPI 的 Controller 經 V2 Service 入口後，非 MongoDB 活動委派到 `PromotionEngineService.ModifyPromotionSalePages`；本章後續的規則比較與重建位於此服務。

</details>

### 差異判斷：商品真的有增減才進入更新

WebAPI 先找到活動適用或排除範圍的集合，讀取既有商品全集，再套用本次 `Add` 或 `Remove`。給券走支援 RuleRecord 的比較分支。

<figure class="rc-figure">
<h4>既有集合的判斷 ／ 重複新增與無效移除都不重建</h4>
<div class="rc-diagram rc-diff" tabindex="0" role="region" aria-label="Add 與 Remove 的商品差異判斷及活動更新分支">

{% mermaid %}
flowchart TB
    Read["讀取既有商品全集"] --> Operation{"本次操作"}
    Operation -->|"Add"| Union["取聯集，檢查合併後數量是否增加"]
    Operation -->|"Remove"| Remove["移除商品，檢查實際移除筆數"]
    Union --> Changed{"有實際新增或移除？"}
    Remove --> Changed
    Changed -->|"有"| Update["將新商品全集交給 UpdateAsync"]
    Changed -->|"沒有"| Return["直接返回，不進入本次活動更新"]
    classDef step fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef decision fill:#f5e8d3,stroke:#a06a41,color:#65442c
    classDef result fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    class Read,Union,Remove,Update step
    class Operation,Changed decision
    class Return result
{% endmermaid %}

</div>
<figcaption>箭頭表示服務內的商品比較流程。新增已有商品時，聯集數量不變；移除不存在的商品時，實際移除筆數為 0。本圖限定已存在商品／排除範圍的一般流程。</figcaption>
</figure>

<div class="rc-note">
<strong>純全站、尚無排除集合時，會先做一次前置更新。</strong> 原活動為 <code>Shop + None</code>，收到 <code>Add</code> 時，方法先將排除範圍改為 <code>SalePage</code> 並呼叫一次 <code>UpdateAsync</code>，建立可操作的排除範圍，再讀取及比較商品。因此「沒有差異就完全不更新」不能直接套用此情境。
</div>

<details class="rc-evidence">
<summary>如何找出集合，以及交給更新流程的資料</summary>

- 先讀取活動詳細資料，轉成完整活動更新 Entity。
- 從 `IncludedProductScopes` 或 `ExcludedProductScopes` 找出集合。有傳 `Tag` 時比對指定範圍；未傳且存在可用集合時取第一筆。`Tag` 是此 WebAPI 的選用欄位，不表示上述 NMQ 請求一定有傳入。
- 給券位於 `_ruleRecordSupportedPromotionTypes`，因此走比較商品清單、更新活動的分支。
- 確認有異動後，保留既有料號資料，將異動後的商品全集填入 `IncludeTargetIdList` 或 `ExcludeTargetIdList`，再交給內部 `UpdateAsync`。

</details>

### 集合重建：新活動規則引用新集合

假設活動 P 原本引用集合 A，包含商品 101、102；批次新增 103 且更新成功後，活動改引用包含三項商品的新集合 B。

<figure class="rc-figure">
<h4>更新前後 ／ 新集合接手，舊集合由本次重建保留</h4>
<div class="rc-diagram rc-rebuild" tabindex="0" role="region" aria-label="批次新增商品後活動從集合 A 改引用集合 B">

{% mermaid %}
flowchart TB
    Before["更新前：活動 P"] -->|"引用"| Old["集合 A：101、102"]
    Before -.->|"新增 103，完成活動更新"| After["更新後：活動 P"]
    After -->|"改引用"| New["新集合 B：101、102、103"]
    Old -.->|"本次重建沒有刪除"| Keep["集合 A 仍保留原內容"]
    classDef rule fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef collection fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    class Before,After rule
    class Old,New,Keep collection
{% endmermaid %}

</div>
<figcaption>實線表示活動引用集合，虛線標示更新前後及舊集合保留結果。兩個活動方框是同一活動在不同時間的狀態；保留舊集合不代表它永遠不會被其他流程修改或刪除。</figcaption>
</figure>

`UpdateAsync` 處理給券的既有 fixed collection 時，建立新集合、填入商品全集，再更新活動關聯與規則，保存 RuleRecord／S3 快照。本次重建不刪除舊集合，與第三章直接修改原集合的結果不同。

<div class="rc-note">
<strong>比較在前，重建在後。</strong> <code>salepage-update</code> 在這條既有集合主線先判斷商品差異，才內部呼叫 <code>UpdateAsync</code>，不會再送一個 HTTP 請求到活動 update API。直接呼叫 <code>POST /api/promotion-rules/update</code> 則不經過這個差異判斷，因此商品相同也可能進入重建。
</div>

<details class="rc-evidence">
<summary>失敗處理與查核邊界</summary>

- API 驗證失敗時，不進入後續核心更新；主線不代表所有活動狀態都允許商品異動。
- 給券異動遇到不支援的適用／排除組合，`ModifyPromotionSalePages` 會拋出 `NotSupportedException`。
- SCM NMQ 收到 SCM API 非 Success 結果時，記錄 API 錯誤並進入批次失敗訊息處理。
- 文件未確認跨資料庫、Collection HTTP 呼叫與 NMQ 任務的完整失敗補償；不能由呼叫端 `TransactionScope` 推定所有外部服務都能原子回滾，也不補造重試次數或補償順序。
- 歷史訂單能否完整還原商品資格，仍需核對底層計算服務的集合讀取方式，不能只憑「本次保留舊集合」就推定所有歷史內容都安全。

</details>

<details class="rc-evidence">
<summary>批次商品異動的來源對照</summary>

- SMS 匯入：`pages/BatchUpLoad/SalePage/index.tsx:80`；任務建立：`AbstractCreateBatchTaskBaseService.cs:96`。
- SCM NMQ：`BatchUploadTaskProcessSetting.cs:524` 的類型註冊；`BatchModifyPromotionSalePageService.cs:182` 的 Client 呼叫。
- SCM Client：`Client/V2/PromotionClient.cs:65`，`/v2/Promotion/ModifyPromotionSalePages`。
- SCMAPIV2：`PromotionService.cs:788` 的轉送條件；`Nine1PromotionWebApiHttpClient.cs:238`，`/api/promotion-rules/salepage-update`。
- Promotion WebAPI：`PromotionEngineV2Service.cs:533` 的委派；`PromotionEngineService.cs:421` 的差異比較、`:1005` 的活動更新、`:3049` 的集合重建。

來源為 2026-09-16 的「回饋給券活動商品異動與 Collection 生命週期鏈路分析」第五、六、十、十一節。本章轉述文件的靜態分析，未重新核對來源程式碼、實際部署套件或線上操作紀錄；行號僅供追溯分析當時的位置。

</details>

### 補充風險：範圍切換刪除集合，舊訂單還能取得商品範圍嗎？

一般批次商品增刪的重建流程會保留舊集合。但活動更新若將原本的 `SalePage` 範圍改成 `Shop`／`None`，且該範圍原本有集合，請求通過驗證後，會對目前引用的集合呼叫刪除 API。`Shop` 通常對應全站適用範圍，`None` 對應取消排除範圍，需分別看更新的是哪一側。

<figure class="rc-figure">
<h4>歷史引用風險 ／ 舊規則還在，集合卻可能讀不到</h4>
<div class="rc-diagram rc-history-risk" tabindex="0" role="region" aria-label="活動切換範圍並刪除集合後，舊訂單計算的條件式風險流程">

{% mermaid %}
flowchart TB
    Order["① 更新前下單<br/>當時規則引用集合 A"]
    Change["② 活動切換範圍<br/>SalePage → Shop／None"]
    Delete["驗證通過且原本有集合<br/>對目前集合 A 呼叫 DELETE"]
    Worker["③ 稍後計算這筆訂單<br/>Worker 依 OrderDateTime<br/>選回舊 RuleRecord"]
    Ref["舊規則仍可能引用 A"]
    Check{"④ 待驗證<br/>A 已無法讀取，且計算直接查 ID<br/>沒有歷史快照或版本保護？"}
    Risk["若條件成立<br/>選對歷史規則<br/>仍可能拿不到當時商品範圍"]
    Other["若條件不成立<br/>需依實際讀取機制判讀<br/>不能由 DELETE 推定錯算"]
    Order --> Change --> Delete --> Worker --> Ref
    Ref -.-> Check
    Check -.->|"是"| Risk
    Check -.->|"否"| Other
    classDef step fill:#edf3e4,stroke:#7a9a5e,color:#3f542d
    classDef record fill:#fbf7ef,stroke:#b49b78,color:#493b2d
    classDef pending fill:#fff0d5,stroke:#b58a42,color:#65442c
    class Order,Change,Delete,Worker step
    class Ref,Other record
    class Check,Risk pending
{% endmermaid %}

</div>
<figcaption>實線是此情境的事件先後，並非同一支程式的連續呼叫；虛線是待驗證的風險推論。呼叫 DELETE 已有靜態分析依據，集合是否不可讀及計算是否受影響，仍未確認。窄螢幕可在圖內左右捲動。</figcaption>
</figure>

<div class="rc-note">
<strong>這是尚待驗證的歷史引用風險，不能直接判定已經錯算。</strong> 已確認程式會呼叫 DELETE，但 Collection Service 採實體刪除或邏輯刪除、刪除後能否歷史查詢，以及計算端查無集合時會報錯、視為空集合或採取其他處理，均尚未確認。
</div>

刪除目標是該範圍目前引用的集合，不會在此分支遍歷清除歷次重建留下的所有集合。另外，給券批次移除最後一筆排除商品，不會在其 RuleRecord 分支自動將 `ExcludeTargetType` 改為 `None`；商品清單變空與明確切換範圍類型，應分開判讀。

此補充依分析文件第七、九、十節整理。刪除分支位於 WebAPI `PromotionEngineService.cs:2819` 的 `UpdatePromotionProductTag`；fixed 集合經 `RemoveFixedSalepageCollection` 呼叫 `DELETE api/fixed-salepage-collections/{collectionId}`。歷史規則選取與集合讀取的查核界線，仍沿用第二章的說明。

</div>

<!-- endtab -->

{% endtabs %}

<script>
document.querySelectorAll('.rc-flow .rc-diagram .mermaid-wrap').forEach(function (container) {
const observer = new MutationObserver(function (changes) {
const inserted = changes.flatMap(function (change) { return Array.from(change.addedNodes); }).filter(function (node) { return node.nodeType === 1 && node.tagName.toLowerCase() === 'svg'; });
const newest = inserted[inserted.length - 1];
if (!newest) return;
Array.from(container.children).forEach(function (node) { if (node.tagName.toLowerCase() === 'svg' && node !== newest) node.remove(); });
});
observer.observe(container, { childList: true });
});
</script>
