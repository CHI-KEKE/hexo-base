---
title: LiveBuy 直播後台的多語系怎麼設計？
date: 2026-12-07 14:30:00
categories: Language
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/language/landing.png
cover: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/language/landing.png
tags:
toc: true
toc_number: false
comments:
---

要讓直播後台有多語系，先把「開始直播」翻成英文，再把每個按鈕都翻好，這樣就完成了嗎？

翻譯文字準備好了，頁面還得知道該拿哪一種語言。使用者在 91APP 後台偏好英文，進入 LiveBuy 應該看到英文；某次請求指定中文，又該聽誰的？如果連登入都失敗了，門口那張「無權限」告示又要用什麼語言？

{% tabs live-buy-web-api %}

<!-- tab 誰決定這次用哪種語言 -->


<style id="lb-article-style">
#article-container #live-buy-web-api {
  --lb-paper: #fcf7ef;
  --lb-paper-deep: #f4e8d9;
  --lb-ink: #44362f;
  --lb-muted: #75655b;
  --lb-bronze: #966842;
  --lb-gold: #d4aa73;
  --lb-line: #ddc8b3;
  color: var(--lb-ink);
}
#article-container #live-buy-web-api .nav-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
  padding: 15px;
  margin: 0 0 20px;
  border: 1px solid var(--lb-line);
  border-radius: 18px;
  background: linear-gradient(135deg, #f3e7d8, #fbf6ef);
}
#article-container #live-buy-web-api .nav-tabs .tab {
  width: auto;
  min-height: 42px;
  padding: 9px 16px;
  border: 1px solid #d8bfa5;
  border-radius: 999px;
  background: #fffaf3;
  color: var(--lb-ink);
  line-height: 1.35;
  white-space: normal;
  box-shadow: none;
}
#article-container #live-buy-web-api .nav-tabs .tab.active {
  background: #8b6045;
  border-color: #8b6045;
  color: #fffaf3;
  box-shadow: 0 5px 13px rgba(91, 53, 32, .18);
}
#article-container #live-buy-web-api .tab-item-content {
  padding: clamp(20px, 3.5vw, 38px);
  border: 1px solid var(--lb-line);
  border-radius: 20px;
  background: radial-gradient(circle at 95% 3%, rgba(220, 176, 116, .13), transparent 30%), var(--lb-paper);
  color: var(--lb-ink);
}
#article-container #live-buy-web-api .tab-item-content > p {
  max-width: 72ch;
  margin: 1.35em 0;
  color: var(--lb-ink);
  line-height: 1.9;
  letter-spacing: .015em;
}
#article-container #live-buy-web-api .tab-item-content > p:first-of-type {
  padding-left: 16px;
  border-left: 3px solid var(--lb-gold);
  font-size: 1.04em;
}
#article-container #live-buy-web-api .tab-item-content > p:has(img) {
  max-width: none;
  margin: 28px 0 36px;
  padding: 0;
  border: 0;
}
#article-container #live-buy-web-api .tab-item-content img {
  display: block;
  width: auto;
  max-width: min(100%, 500px);
  height: auto;
  margin: 0 auto;
  border-radius: 12px;
  box-shadow: 0 12px 28px rgba(75, 47, 34, .14);
}
#article-container #live-buy-web-api .tab-item-content h2 {
  margin: 42px 0 16px;
  padding: 0 0 10px;
  border-bottom: 1px solid var(--lb-line);
  color: #6e4734;
  line-height: 1.45;
}
#article-container #live-buy-web-api .tab-item-content strong {
  color: #835333;
}
#article-container #live-buy-web-api .tab-item-content p code,
#article-container #live-buy-web-api .tab-item-content li code,
#article-container #live-buy-web-api .tab-item-content td code,
#article-container #live-buy-web-api .tab-item-content h2 code {
  padding: 1px 4px;
  border-radius: 4px;
  background: #f1e4d4 !important;
  color: #794b32 !important;
  overflow-wrap: anywhere;
}
#article-container #live-buy-web-api .lb-table-scroll {
  max-width: 100%;
  margin: 26px 0 30px;
  overflow-x: auto;
}
#article-container #live-buy-web-api .lb-table-scroll table {
  width: auto;
  min-width: 590px !important;
  margin: 0;
  border: 0;
  border-collapse: separate;
  border-spacing: 0 7px;
  background: transparent;
}
#article-container #live-buy-web-api .lb-table-scroll table th {
  padding: 10px 18px;
  background: #e8d5be !important;
  color: #4e392e !important;
  white-space: nowrap;
}
#article-container #live-buy-web-api .lb-table-scroll table td {
  padding: 12px 18px;
  border-top: 1px solid #e9d7c6;
  border-bottom: 1px solid #e9d7c6;
  background: #fffdf8 !important;
  line-height: 1.6;
  white-space: nowrap;
}
#article-container #live-buy-web-api .lb-table-scroll table td:first-child {
  border-left: 1px solid #e9d7c6;
  border-radius: 11px 0 0 11px;
  color: #946440;
  font-weight: 800;
}
#article-container #live-buy-web-api .lb-table-scroll table td:last-child {
  border-right: 1px solid #e9d7c6;
  border-radius: 0 11px 11px 0;
}
#article-container #live-buy-web-api .tab-item-content ol {
  position: relative;
  margin: 26px 0 32px;
  padding: 0;
  list-style: none;
  counter-reset: lb-step;
}
#article-container #live-buy-web-api .tab-item-content ol::before {
  position: absolute;
  top: 17px;
  bottom: 17px;
  left: 18px;
  width: 2px;
  background: #d7b894;
  content: "";
}
#article-container #live-buy-web-api .tab-item-content ol > li {
  position: relative;
  min-height: 42px;
  margin: 0;
  padding: 0 0 25px 56px;
  line-height: 1.8;
  counter-increment: lb-step;
}
#article-container #live-buy-web-api .tab-item-content ol > li:last-child {
  padding-bottom: 0;
}
#article-container #live-buy-web-api .tab-item-content ol > li::before {
  position: absolute;
  top: 0;
  left: 0;
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border: 2px solid #b7895e;
  border-radius: 50%;
  background: #fff8ed;
  color: #775035;
  font-weight: 800;
  content: counter(lb-step);
}
#article-container #live-buy-web-api .lb-diagram {
  max-width: 100%;
  margin: 16px 0 38px;
  padding: 24px;
  overflow-x: auto;
  border: 1px solid #dfc8af;
  border-radius: 18px;
  background: #fffaf3;
  box-shadow: 0 10px 24px rgba(86, 54, 35, .07);
}
#article-container #live-buy-web-api .lb-diagram .mermaid-wrap {
  margin: 0;
  padding: 0;
}
#article-container #live-buy-web-api .lb-diagram svg {
  display: block;
  height: auto;
  margin: 0 auto;
}
#article-container #live-buy-web-api .tab-item-content .highlight,
#article-container #live-buy-web-api .tab-item-content figure.highlight {
  max-width: 100%;
  margin: 20px 0 30px;
  overflow-x: auto;
  border-radius: 14px;
}
@media (max-width: 680px) {
  #article-container #live-buy-web-api .nav-tabs { gap: 7px; padding: 10px; }
  #article-container #live-buy-web-api .nav-tabs .tab { padding: 8px 11px; font-size: 13px; }
  #article-container #live-buy-web-api .tab-item-content { padding: 18px 15px; }
  #article-container #live-buy-web-api .tab-item-content > p { line-height: 1.8; }
  #article-container #live-buy-web-api .lb-table-scroll table th,
  #article-container #live-buy-web-api .lb-table-scroll table td { padding: 9px 12px; }
  #article-container #live-buy-web-api .lb-diagram { padding: 14px; }
  #article-container #live-buy-web-api .lb-diagram svg {
    min-width: 600px !important;
    max-width: none !important;
    width: 600px !important;
  }
  #article-container #live-buy-web-api-1 .lb-diagram svg {
    min-width: 420px !important;
    width: 420px !important;
  }
  #article-container #live-buy-web-api-2 .lb-diagram svg {
    min-width: 520px !important;
    width: 520px !important;
  }
}
</style>



直播站台置入多語系系統前，我們知道後台轉導到直播站台前就可以設定會員的偏好語系，也就是說我們希望直播後台也顯示英文，那我們怎麼讓這次的 request 知道要使用哪一個方式取得對應語系?

用 querystring 決定 ? cookie 決定 ? 還是應該要用會員語系? 不不不...


![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/translation/iwantall.jpeg)


LiveBuy 把「這次選哪種語系」放在 `TranslationsMiddleware`，每個走到它的 Request 都判斷一次，它先從目前環境的 `_N1CONFIG:TranslationSetting` 讀取 `Locales`（允許清單）與 `DefaultLocale`（預設值），再依順序找語系

<div class="lb-table-scroll">
<table>
<thead><tr><th>順序</th><th>來源</th><th>什麼條件下採用</th></tr></thead>
<tbody>
<tr><td>1</td><td>Query string <code>?lang=...</code></td><td>值在 <code>Locales</code> 內</td></tr>
<tr><td>2</td><td><code>lang</code> Cookie</td><td>值在 <code>Locales</code> 內</td></tr>
<tr><td>3</td><td>使用者偏好</td><td>有 SSO 使用者資料，且偏好在 <code>Locales</code> 內</td></tr>
<tr><td>4</td><td><code>DefaultLocale</code></td><td>前面都沒有選到</td></tr>
</tbody>
</table>
</div>



例如使用者雖偏好 `en-US`，但這次 querystring 帶 `?lang=zh-TW`，只要環境與細清單允許 `zh-TW`，這次就用中文。下次不帶 `lang`，Middleware 又重新判斷從偏好判斷


反過來，網址帶 `?lang=ja-JP` 但 `ja-JP` 不在 `Locales`允許清單中，Middleware 會跳過它，繼續看 Cookie、使用者偏好，環境清單像一道門，Query 和偏好都要先過這道門


## 「使用者偏好」從哪裡查？ 


Middleware 從 SSO 的第一個 `ShopId` 取得 `SupplierId`，再用 `SupplierId` 與 `UserId` 到 DynamoDB 找偏好。商店在這裡幫忙辨認要查哪筆資料

**偏好語系的查詢路徑**

<div class="lb-diagram">
{% mermaid %}
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff5e7", "primaryBorderColor": "#a67551", "primaryTextColor": "#44362f", "lineColor": "#9b765c", "secondaryColor": "#f2dfc8", "tertiaryColor": "#fffaf3", "background": "#fffaf3", "actorBkg": "#f2dfc8", "actorBorder": "#a67551", "actorTextColor": "#44362f", "signalColor": "#80583f", "signalTextColor": "#44362f", "fontFamily": "Noto Sans TC, sans-serif", "fontSize": "15px"}}}%%
flowchart TD
    sso["SSO：第一個 ShopId、UserId"] --> shop["商店資訊：ShopId 對應 SupplierId"]
    shop --> ddb["DynamoDB：SupplierId + UserId 查偏好"]
    ddb --> culture["這次 Request 的 CurrentUICulture"]
    classDef source fill:#fffaf3,stroke:#ad8569,color:#44362f,stroke-width:1.5px
    classDef result fill:#e9c99d,stroke:#966842,color:#44362f,stroke-width:2px
    class sso,shop,ddb source
    class culture result
{% endmermaid %}
</div>



選好後，Middleware 設定這次請求的 `CurrentCulture`、`CurrentUICulture`，後面的後端程式便能依它取翻譯。這就是設計上的兩個維度：**每次 Request 都重新選；選項受環境限制，結果再依請求與使用者而變。**


<!-- endtab -->

<!-- tab 前端什麼時候知道語系 -->


後端有語系翻譯的需求，而前端的顯示上也有，但這裡是指內容的部分，而語系呢?

後端已經決定這次要用英文，前端一進站理論上也會顯示英文，但前端是怎麼知道的？難道它需要翻一次 Cookie 或自己讀會員偏好嗎？


一句話，不知道就問啊


![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/hahapicture/askgod.jpeg)



拿需要有商店權限的 `/live-events?shopId=17` 來看，進站時會先走這條路

1. `EnvironmentProvider` 呼叫公開的 `GET /api/environment-settings/frontend`，取得前端環境設定。
2. `AuthProvider` 呼叫 `GET /api/auth/check`，確認登入狀態。確認後，`ShopProvider`、`I18nProvider` 與頁面才繼續載入。
3. `I18nProvider` 透過 `useCurrentLocale` 呼叫需要授權的 `GET /api/translations/current-locale`。這個 Request 會經過 SSO 與 `TranslationsMiddleware`，Controller 回傳剛剛選好的 UI 語系。

**從進站到拿到語系的往返**

<div class="lb-diagram">
{% mermaid %}
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff5e7", "primaryBorderColor": "#a67551", "primaryTextColor": "#44362f", "lineColor": "#9b765c", "secondaryColor": "#f2dfc8", "tertiaryColor": "#fffaf3", "background": "#fffaf3", "actorBkg": "#f2dfc8", "actorBorder": "#a67551", "actorTextColor": "#44362f", "signalColor": "#80583f", "signalTextColor": "#44362f", "fontFamily": "Noto Sans TC, sans-serif", "fontSize": "15px"}}}%%
sequenceDiagram
    participant ui as 前端
    participant api as LiveBuy WebAPI
    ui->>api: 取得環境設定
    api-->>ui: frontend settings
    ui->>api: checkAuth
    api-->>ui: 已登入
    ui->>api: current-locale
    api-->>ui: en-US
{% endmermaid %}
</div>

例如 SSO 告訴我們：`UserId = u-123`、第一個 `ShopId = 17`。商店資料查出 `SupplierId = 900`，DynamoDB 裡 `900_u-123` 的偏好是 `en-US`。這次沒有有效的 `lang` Query 或 Cookie，環境也允許英文，那 `current-locale` 回來的就是 `"en-US"`。

到這裡，前端只是知道**該講哪種語言**，還沒拿到任何一句翻譯


<!-- endtab -->

<!-- tab 一個頁面要拿多少翻譯 -->



既然已經知道要 `en-US`，乾脆把整個 LiveBuy 的英文翻譯一次送到瀏覽器，事情不就結束了？

想像只點了一杯咖啡，店員卻把早餐、午餐、晚餐、外帶、員工餐的菜單全塞過來。「我只是想點一杯咖啡耶？」直播列表頁也是這樣，它用不到設定頁的每一句文字

因此翻譯本身可以被拆成模組。`translation.config.ts` 看目前路由，挑出該頁需要的模組，走到 `/live-events`，就會選到 `frontend.common` 和 `frontend.live_events`，換成其他頁面，專屬模組也跟著換

**路由如何變成模組清單**

<div class="lb-diagram">
{% mermaid %}
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff5e7", "primaryBorderColor": "#a67551", "primaryTextColor": "#44362f", "lineColor": "#9b765c", "secondaryColor": "#f2dfc8", "tertiaryColor": "#fffaf3", "background": "#fffaf3", "actorBkg": "#f2dfc8", "actorBorder": "#a67551", "actorTextColor": "#44362f", "signalColor": "#80583f", "signalTextColor": "#44362f", "fontFamily": "Noto Sans TC, sans-serif", "fontSize": "15px"}}}%%
flowchart TD
    route["/live-events 路由"] --> select["translation.config.ts 選模組"]
    select --> common["frontend.common"]
    select --> events["frontend.live_events"]
    common --> request["client-modules/en-US"]
    events --> request
    request --> display["i18next 顯示文字"]
    classDef source fill:#fffaf3,stroke:#ad8569,color:#44362f,stroke-width:1.5px
    classDef focus fill:#e9c99d,stroke:#966842,color:#44362f,stroke-width:2px
    class route,select,common,events,display source
    class request focus
{% endmermaid %}
</div>

於是，前端拿著上一支 API 回來的 `en-US`，只要這兩份菜單

```Bash
POST /api/translations/client-modules/en-US
Content-Type: application/json

{"Modules":["frontend.common","frontend.live_events"]}
```

`client-modules/{locale}` 回的是指定語系、指定模組底下的翻譯鍵值對，前端再交給 `i18next` 顯示。先從 `current-locale` 拿到 `en-US`，再把 `en-US` 和模組清單交給 `client-modules`，頁面的英文文字這時才到齊。前端進入其他路由時，再依路由選模組



![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/hahapicture/packthedogonly.png)




<!-- endtab -->

<!-- tab 連登入都失敗，怎麼顯示錯誤 -->



因為我想知道這個人的偏好語系，因此有權限的頁面會先驗身分再拿語系，那如果驗身分這一步就出錯了呢？

假設門口貼著「無權限，請洽管理員」，結果那張告示被鎖在門內，還規定你要先刷卡才能看到，這個情境就是 "權限錯誤這幾個字也需要翻譯，否則使用者連自己為什麼進不去都看不懂


![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/language/authentication-contradict.png)



LiveBuy 的 `/no-permission` 因此是一條公開路由，它不走受保護頁面的 `AuthProvider`、`I18nProvider`，而是先從公開的環境設定拿 `defaultLocale`，再載入錯誤頁需要的 `frontend.common`。假設預設是 `zh-HK`，它會送



```BASH
POST /api/translations/client-modules/zh-HK
Content-Type: application/json

{"Modules":["frontend.common"]}
```



**登入頁與錯誤頁的分流**

<div class="lb-diagram">
{% mermaid %}
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff5e7", "primaryBorderColor": "#a67551", "primaryTextColor": "#44362f", "lineColor": "#9b765c", "secondaryColor": "#f2dfc8", "tertiaryColor": "#fffaf3", "background": "#fffaf3", "actorBkg": "#f2dfc8", "actorBorder": "#a67551", "actorTextColor": "#44362f", "signalColor": "#80583f", "signalTextColor": "#44362f", "fontFamily": "Noto Sans TC, sans-serif", "fontSize": "15px"}}}%%
flowchart TD
    entry["進入站台"] --> auth{"checkAuth"}
    auth -- "已登入" --> protected["受保護頁面：current-locale"]
    auth -- "尚未登入" --> oidc["嘗試 OIDC 登入"]
    auth -- "呼叫錯誤" --> error["/no-permission"]
    error --> locale["公開環境設定：defaultLocale"]
    locale --> texts["client-modules/zh-HK：AllowAnonymous"]
    classDef source fill:#fffaf3,stroke:#ad8569,color:#44362f,stroke-width:1.5px
    classDef public fill:#e9c99d,stroke:#966842,color:#44362f,stroke-width:2px
    classDef warn fill:#f7e1d8,stroke:#bb7b68,color:#543d34,stroke-width:1.5px
    class entry,auth,protected,oidc source
    class locale,texts public
    class error warn
{% endmermaid %}
</div>

這就是 `client-modules/{locale}` 標上 `[AllowAnonymous]` 的原因，它得讓還沒有登入身分的人也拿得到「無權限」那幾個字。這個公開入口拿的是**指定模組的翻譯文字**，有權限頁面用來取得個人偏好結果的 `current-locale`，仍然需要身分


不過，匿名一樣會經過 `TranslationsMiddleware`，請求還是會經過它，只是沒有 SSO 使用者資料，無從查 DynamoDB 偏好，Middleware 會看有效的 Query、Cookie，最後才用環境預設。至於這支翻譯 API 真正回傳哪一種文字，這裡已經由 URL 的 `zh-HK` 指定了。Middleware 設定 Request 的 Culture，和 URL 指定要拿哪個 locale 的文字，是兩個動作


<!-- endtab -->

<!-- tab 翻譯文字放在哪裡 -->


現在我們已經設計好決定這次語系的機制以及怎麼取得相關模組了，接下來是，翻譯資料本身要從哪裡取得?我們要存在哪裡?

這個專案流程是從 Branch code 打包一個 image 上傳到 AM 後 Deploy 階段拉下來佈署到 k8s 上，我們可以選擇都讓他動態的打 API 從外部呼叫資料，又或者連翻譯資料一開始就先打包好放在 image 中與程式碼同進同出

實際流程從 Docker 的 `buildTranslation` 階段開始...


1. `translation.cake` 的 `Init Translation` 先向 Translation API 查模組清單，若查不到，就沿用 `translation_config.json` 原本的 `Modules`。這份設定也列出要產生的 `Locales`
2. 接著 `translations-autogen` 產生 `i18n/` 裡面有 json 翻譯檔與 `AutoGenerated/` 也就是程式使用的靜態程式碼檔案
3. `Common.Translations.csproj` 把 `i18n/**` 複製進發佈輸出
4. 最後跟著 image 一起到 Pod，Release 建置另有同步 PP／Prod 翻譯內容的步驟
5. Pod 啟動後，後端若只要一句文字，自動產生的類別依 `CurrentUICulture` 和 key 取值，前端若要一整個模組，`TranslationService` 透過 client 的 `GetManifest()`、`GetTranslation()` 取得鍵值對。依目前 `Nine1.Translation.Client` 的實作，這些文字來自本機檔案與快取


**建置時，翻譯如何進入 image**

<div class="lb-diagram">
{% mermaid %}
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff5e7", "primaryBorderColor": "#a67551", "primaryTextColor": "#44362f", "lineColor": "#9b765c", "secondaryColor": "#f2dfc8", "tertiaryColor": "#fffaf3", "background": "#fffaf3", "actorBkg": "#f2dfc8", "actorBorder": "#a67551", "actorTextColor": "#44362f", "signalColor": "#80583f", "signalTextColor": "#44362f", "fontFamily": "Noto Sans TC, sans-serif", "fontSize": "15px"}}}%%
flowchart TD
    api["Translation API：模組清單"] --> init["translation.cake：Init Translation"]
    config["translation_config.json：Modules、Locales"] -. "查詢失敗時沿用 Modules" .-> init
    init --> autogen["translations-autogen：取得翻譯並產生檔案"]
    autogen --> json["i18n/ JSON 翻譯檔"]
    autogen --> cs["AutoGenerated/ 靜態類別"]
    json --> image["Docker image"]
    cs --> image
    image --> pod["Pod：本機檔案與快取"]
    classDef source fill:#fffaf3,stroke:#ad8569,color:#44362f,stroke-width:1.5px
    classDef focus fill:#e9c99d,stroke:#966842,color:#44362f,stroke-width:2px
    class api,config,init,autogen,json,cs,pod source
    class image focus
{% endmermaid %}
</div>

## 讀取翻譯的 client 如何接進程式


- `builder.Services.RegisterTranslationsClient(configuration)` 設定 DI、檔案儲存與快取，啟動時也會向 Translation API 查一次模組**名稱**
- `app.Services.RegisterTranslationsClient()` 把 DI 裡的 client 放進 `TranslationsClientLocator`，讓自動產生的靜態類別找得到它


<!-- endtab -->

<!-- tab 新翻譯要怎麼上線 -->

翻譯跟在 image 身邊，可是假如我臨時在遠端的翻譯平台新增一筆英文文案，線上的直播後台是不是可以立刻拿到這筆翻譯資料來用？


打妹！


新翻譯要進線上的 Pod，需要重新建置、部署含有新翻譯檔的 image。K8s 拉的是 image，也就是說 S3 的內容變了，已經打包好的檔案不會跟著改


## 開一支 `Fetch API` 呢？

打妹！

這個做法無法達成目的的原因在於，假設線上有 A、B、C 三個 Pod，請求只打到 A，A 的本機檔案變新，下一個使用者卻被分到 B，看到的還是舊字。再下一個到 C，又是另一張舊菜單。翻譯內容變成抽籤，A 一重啟還會從原本的 image 版本開始

**同一個 image、三個 Pod 的版本落差**

<div class="lb-diagram">
{% mermaid %}
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff5e7", "primaryBorderColor": "#a67551", "primaryTextColor": "#44362f", "lineColor": "#9b765c", "secondaryColor": "#f2dfc8", "tertiaryColor": "#fffaf3", "background": "#fffaf3", "actorBkg": "#f2dfc8", "actorBorder": "#a67551", "actorTextColor": "#44362f", "signalColor": "#80583f", "signalTextColor": "#44362f", "fontFamily": "Noto Sans TC, sans-serif", "fontSize": "15px"}}}%%
flowchart TD
    image["既有 image：舊翻譯"] --> a["Pod A"]
    image --> b["Pod B"]
    image --> c["Pod C"]
    fetch["臨時 Fetch 請求"] -. "只命中 A" .-> a
    a --> newer["新翻譯"]
    b --> older["舊翻譯"]
    c --> older
    classDef source fill:#fffaf3,stroke:#ad8569,color:#44362f,stroke-width:1.5px
    classDef focus fill:#e9c99d,stroke:#966842,color:#44362f,stroke-width:2px
    classDef stale fill:#ede8e1,stroke:#a99d92,color:#594d45,stroke-width:1.5px
    class image,a,b,c,fetch source
    class newer focus
    class older stale
{% endmermaid %}
</div>

這也是目前多語系設計上的缺點

<!-- endtab -->

{% endtabs %}
