---
title: Cybersource-Pay
date: 2026-07-02 18:19:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/landing.png
cover : https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/landing.png
tags:
toc:
toc_number:
comments :
---

{% tabs Cybersource_Pay %}

<!-- tab 付款全貌 -->
<style>
.cy-hero,.cy-card,.cy-note,.cy-detail{font-family:'Segoe UI','PingFang TC','Microsoft JhengHei',sans-serif;box-sizing:border-box;}
.cy-hero{background:#fbf9f4;border:1px solid #ece7dc;border-radius:18px;padding:24px 28px;margin:8px 0 24px;color:#1f2430;box-shadow:0 10px 30px -12px rgba(31,36,48,.15);}
.cy-hero .cy-kicker{display:inline-block;background:#fff0e7;color:#b74d32;font-size:.78rem;font-weight:800;letter-spacing:.08em;padding:4px 12px;border-radius:999px;margin-bottom:10px;}
.cy-hero h2{color:#1f2430!important;font-size:1.55rem;margin:0 0 8px;border:0;padding:0;}
.cy-hero p{color:#5b6472!important;margin:0;line-height:1.8;}
.cy-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;margin:20px 0 26px;}
.cy-card{background:#fff;border:1px solid #ece7dc;border-top:4px solid #12a594;border-radius:15px;padding:17px 18px;box-shadow:0 10px 30px -12px rgba(31,36,48,.15);min-width:0;}
.cy-card:nth-child(2){border-top-color:#7c6cf7}.cy-card:nth-child(3){border-top-color:#ff9b50}
.cy-card strong{display:block;color:#1f2430!important;font-size:1rem;margin-bottom:7px;}
.cy-card p{color:#5b6472!important;font-size:.9rem;line-height:1.7;margin:0;overflow-wrap:anywhere;}
.cy-card code,.cy-note code{background:#f1eee6!important;color:#a33e20!important;border-radius:4px;padding:1px 4px;}
.cy-note{background:#eff6ff;border:1px solid #bfdbfe;border-radius:13px;color:#234563;padding:14px 18px;margin:18px 0;line-height:1.75;}
.cy-note strong{color:#183b5b!important}.cy-note code{overflow-wrap:anywhere;}
.cy-detail{border:1px solid #ece7dc;border-radius:12px;background:#fbf9f4;padding:10px 15px;margin:22px 0;color:#1f2430;}
.cy-detail summary{cursor:pointer;font-weight:700;color:#31536a;}
.cy-detail img{display:block;max-width:100%;height:auto;margin:16px auto;border-radius:10px;}
.cy-detail p{color:#5b6472!important;font-size:.88rem;margin:14px 0 5px;}
.cy-diagram{max-width:100%;overflow-x:auto;overscroll-behavior-inline:contain;margin:16px 0;}
.cy-diagram svg{display:block;margin:0 auto;}
@media(max-width:760px){.cy-grid{grid-template-columns:1fr}.cy-hero{padding:20px}.cy-diagram.cy-sequence svg{min-width:680px!important;max-width:none!important}.cy-diagram.cy-flow svg{min-width:420px!important;max-width:none!important}}
</style>

<div class="cy-hero"><span class="cy-kicker">SECURE ACCEPTANCE · PAY</span><h2>Pay 回傳表單，付款結果由後續回傳確認</h2><p>mweb 向 Payment Middleware（PMW）請求付款時，Cybersource 外掛先產生已簽名的表單，交由瀏覽器送往托管頁。消費者完成操作後，前台再處理回傳資料並確認付款結果。</p></div>

<div class="cy-grid"><div class="cy-card"><strong>① Pay 階段</strong><p>PMW 組表單、簽名，回傳 <code>WaitingToPay (2003)</code> 與 <code>FormPost</code> 動作；此時尚無付款結果。</p></div><div class="cy-card"><strong>② 托管頁階段</strong><p>瀏覽器把表單 POST 到 Cybersource Secure Acceptance，由托管頁接收卡片資料與付款操作。</p></div><div class="cy-card"><strong>③ 結果確認階段</strong><p>前台接收付款回傳，經過兩跳轉接後呼叫 <code>QueryPayment</code> 驗簽並解析 <code>decision</code>。</p></div></div>

<div class="cy-diagram cy-sequence">
{% mermaid %}
sequenceDiagram
    participant B as 瀏覽器
    participant M as mweb
    participant P as PMW
    participant C as Cybersource
    B->>M: 送出付款
    M->>P: Pay
    P-->>M: 2003 + 已簽名 FormPost
    M-->>B: 付款表單
    B->>C: POST Secure Acceptance /pay
    C-->>B: 托管頁與付款回傳
    B->>M: POST 回傳 Form-Data
    M->>P: QueryPayment 驗簽與解析
    P-->>M: Success / Failed / WaitingToPay
    M-->>B: 後續付款結果頁
{% endmermaid %}
</div>

<div class="cy-note"><strong>閱讀這條鏈路的關鍵：</strong><code>Pay()</code> 沒有呼叫 Cybersource REST API；它只準備下一步要送出的表單。付款結果要到後續回傳或補查時才能確認。圖中的 mweb 回傳處理，在「Callback 兩跳」分頁展開。</div>

<details class="cy-detail"><summary>補充圖解：付款全貌</summary><p>表單導向與整體付款流程</p><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/1-no-api-call.png" alt="Cybersource Pay 不直接呼叫 API 的示意圖"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/3-the-pay-process.png" alt="Cybersource Pay 整體付款流程圖"></details>

<!-- endtab -->

<!-- tab 表單與簽名 -->
## 兩套認證資料，各用在不同階段

| 認證集 | ShopSecret key 後綴（均以 `Cybersource_` 為前綴） | 實際用途 |
|:---|:---|:---|
| Secure Acceptance Profile | `ProfileId`、`ProfileAccessKey`、`ProfileSecret` | 建立 Pay 表單、簽署表單及驗證回傳資料 |
| REST API | `MerchantId`、`MerchantKeyId`、`SecretKey` | 供 Create Search API 查詢與退款等 REST 呼叫使用 |

`GetHeader()` 會把六個值都帶給 PMW；`CybersourcePlugin.Pay()` 建表單時使用的是 Profile 資料。mweb 的 `GetPayExtendInfo()` 另帶入 `lang` 與 `uniqueKey`。

## Pay 怎麼產生表單？

<div class="cy-diagram cy-flow">
{% mermaid %}
flowchart TD
    A["mweb 讀取 ShopSecret、lang、uniqueKey"] --> B["PMW 建立 11 個表單欄位"]
    B --> C["產生 signed_field_names"]
    C --> D["用 ProfileSecret 做 HMAC-SHA256 簽名"]
    D --> E["回傳 2003、ActionUrl、FormData"]
{% endmermaid %}
</div>

`CybersourcePaymentFormEntity.ToDictionary()` 先建立全部欄位，再將欄位名稱串成 `signed_field_names`，最後填回該欄位。`SecureAcceptanceHelper.sign()` 依這份名稱清單，按順序串成 `key=value`、以逗號分隔，再產生 Base64 編碼的 HMAC-SHA256 簽名。

| 表單欄位 | 值來源或作用 |
|:---|:---|
| `access_key` | `ProfileAccessKey` |
| `profile_id` | `ProfileId` |
| `transaction_uuid` | `uniqueKey`，交易唯一碼，最長 50 字元 |
| `signed_field_names` | 本表全部 11 個欄位名稱，包含自身 |
| `unsigned_field_names` | 空字串，此實作沒有未簽名欄位 |
| `signed_date_time` | 建立表單時的 UTC 時間，格式為 `yyyy-MM-dd'T'HH:mm:ss'Z'` |
| `locale` | `lang` |
| `transaction_type` | 固定為 `sale`，授權與請款一次完成 |
| `reference_number` | `TradesOrderGroupCode`，對應 TGCode |
| `amount` | 付款金額 |
| `currency` | 幣別 |

`signature` 在上述 11 個欄位完成後才加入 `FormData`。Pay 表單送往哪個位址由環境設定決定：

| 環境 | Secure Acceptance URL |
|:---|:---|
| Test | `https://testsecureacceptance.cybersource.com/pay` |
| Production | `https://secureacceptance.cybersource.com/pay` |

PMW 的回傳結構重點如下。前台據此讓瀏覽器以 POST 送出表單；這個回傳只表示付款流程進入托管頁。

| 回傳欄位 | Pay 階段的值 |
|:---|:---|
| `ReturnCode` | `2003（WaitingToPay）` |
| `RequiredAction` | `FormPost` |
| `ActionUrl` | 目前環境的 Secure Acceptance URL |
| `FormData` | 上述 11 個欄位加上 `signature` |
| `ReturnMessage`、`TransactionId` | 此階段尚無付款結果 |

<details class="cy-detail"><summary>補充圖解：兩套認證與表單簽名</summary><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/2-two-auth.png" alt="Secure Acceptance 與 REST API 兩套認證資料的對照圖"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/4-two-ways-sign.png" alt="Pay 表單及回傳資料的簽名驗證示意圖"></details>

<!-- endtab -->

<!-- tab Callback 兩跳 -->
## 為什麼需要中繼？

目前這份 Cybersource 整合的 Pay 表單沒有傳入每筆交易的 Return URL；付款後的回傳地址使用 Secure Acceptance Profile 後台設定的共用入口 `PayChannel/ReturnPost/CreditCardOnce/Cybersource`。這個網址沒有 TGCode，而 `PayChannelReturn` 的路由需要 `{tgCode}`，所以回傳無法直接進入既有的完成付款流程。

第一跳 `PayChannelReturnPost` 從回傳表單的 `req_reference_number` 取出 TGCode、從 `req_transaction_uuid` 取出 `k`，再讓瀏覽器把原回傳欄位 POST 到含 TGCode 的 `PayChannelReturn`。這就是目前需要第二跳的原因。Cybersource [支援逐筆覆蓋回傳網址](https://developer.cybersource.com/docs/cybs/en-us/sa/developer/all/sa-hosted/secure-acceptance/sa-wm-api-fields/sa-request-fields.html)，但這份實作沒有使用該欄位。

<div class="cy-diagram cy-sequence">
{% mermaid %}
sequenceDiagram
    participant B as 瀏覽器
    participant R as PayChannelReturnPost
    participant F as PayChannelReturn
    participant P as PMW
    B->>R: POST Cybersource 回傳欄位
    R->>R: 讀取 req_reference_number 與 req_transaction_uuid
    R-->>B: 回傳含 hidden inputs 的自動提交表單
    B->>F: POST TGCode、k、extendData
    F->>P: QueryPayment Form-Data 路徑
    P-->>F: 驗簽後解析 decision
{% endmermaid %}
</div>

| 步驟 | 執行者 | 實際動作 |
|:---|:---|:---|
| 第一跳 | `PayChannelReturnPost()` | 從 `req_reference_number` 取得 TGCode，從 `req_transaction_uuid` 取得 `k`，保留所有回傳欄位。此 Action 沒有登入檢查屬性。 |
| 中繼回應 | 瀏覽器 | 執行前台回傳的 HTML，自動 POST 隱藏表單；欄位名稱採 `extendData.{key}`。 |
| 第二跳 | `PayChannelReturn()` | 路由含 TGCode，且有登入檢查屬性；MVC 將 `extendData.{key}` 綁定為 `extendData`，再走 `FinishPayment()`。 |

`ProcessResponseFormAfterPayment()` 產生的第二跳 URL 形如：

```text
/V2/PayChannel/CreditCardOnce/Cybersource/{TGCode}?shopId={shopId}&k={uniqueKey}
```

第二跳由瀏覽器送出，因此會依瀏覽器對該站的 Cookie 規則附帶登入狀態。若只做 HTTP 302，第二次請求會是 GET，回傳的 Form-Data 無法當作 POST body 轉交；若由伺服器自行呼叫第二跳，也不會自動帶上瀏覽器的登入 Cookie。

<details class="cy-detail"><summary>補充圖解：兩跳與自動提交</summary><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/5-two-break-from-cybersource-callback.png" alt="付款回傳拆成兩跳的原因"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/6-two-hops.png" alt="PayChannelReturnPost 到 PayChannelReturn 的兩跳流程"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/7-auto-submits.png" alt="瀏覽器自動提交隱藏表單的流程"></details>

<!-- endtab -->

<!-- tab 結果確認與補查 -->
## 付款後轉導與定期補查，走兩條路徑

確認付款結果有兩個入口：**付款後轉導**會帶著 Cybersource 回傳的 Form-Data 進來；**定期詢問狀態**（Recheck Job）沒有這份回傳表單，會帶 TGCode 主動查詢。兩者最後都呼叫 `QueryPayment`，但取得結果的方法不同。

`GetQueryPaymentExtendInfo()` 收到轉導帶來的 `extendData` 時，將回傳欄位帶給 PMW；沒有 `extendData` 時，改帶 `TradesOrderGroupCode`。`CybersourcePlugin.QueryPayment()` 再依這個 key 選擇處理路徑。

<div class="cy-diagram cy-flow">
{% mermaid %}
flowchart TD
    J["付款後轉導：帶回傳 Form-Data"] --> A["QueryPayment"]
    K["定期詢問狀態：帶 TGCode"] --> A
    A --> B{"ExtendInfo 含 TradesOrderGroupCode？"}
    B -->|是| C["呼叫 Create Search API 查詢"]
    B -->|否| D["用 ProfileSecret 驗證 Form-Data 簽名"]
    D --> E{"簽名正確？"}
    E -->|否| F["拋出 SecurityException"]
    E -->|是| G["解析 decision"]
    C --> H["依 API 查詢結果轉換回應"]
    G --> I["回傳付款狀態"]
{% endmermaid %}
</div>

| 進入時機 | 帶入資料 | 如何取得結果 |
|:---|:---|:---|
| 付款後轉導 | Cybersource 回傳 Form-Data，包含 `extendData` | 先驗證 `signature`，再讀取 `decision`。 |
| 定期詢問狀態 | 沒有 `extendData`，帶 `TradesOrderGroupCode` | 呼叫 Create Search API 查詢交易。 |

Form-Data 驗簽通過後，`decision` 對應如下：

| `decision` | PMW ReturnCode |
|:---|:---|
| `ACCEPT` | `Success` |
| `DECLINE`、`ERROR`、`CANCEL` | `Failed` |
| 其他值 | `WaitingToPay` |

<div class="cy-note"><strong>為什麼付款回傳優先使用 Form-Data？</strong>Create Search API 查詢的是需要同步的搜尋資料。交易剛完成時，索引可能尚未更新；直接驗證 Cybersource 回傳的表單，可以避免此時查無交易而影響付款完成流程。沒有 Form-Data 的補查仍走 Create Search API。</div>

<details class="cy-detail"><summary>補充圖解：查詢分支與索引延遲</summary><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/8-query-two-paths.png" alt="QueryPayment 的 Form-Data 與 Create Search API 分支"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/9-search-api-delay.png" alt="交易完成後搜尋索引可能延遲的示意圖"></details>

<!-- endtab -->

<!-- tab 設計取捨與速查 -->
## 這個設計換來什麼？

<div class="cy-grid"><div class="cy-card"><strong>卡片資料由托管頁收取</strong><p>mweb 與 PMW 不處理卡號輸入；實際合規責任仍須依整體部署與流程評估。</p></div><div class="cy-card"><strong>Pay 階段不依賴交易 API</strong><p><code>Pay()</code> 建表單與簽名後即可回傳，付款結果留待後續確認。</p></div><div class="cy-card"><strong>回傳資料可直接驗簽</strong><p>有 Form-Data 時先驗證簽名、讀取 <code>decision</code>，避開剛完成交易時的搜尋索引同步等待。</p></div></div>

## 必須留意的邊界

| 情境 | 處理方式 |
|:---|:---|
| `Pay()` 已回傳 `2003` | 只代表瀏覽器可以進入托管頁，仍需等待付款結果。 |
| 沒有收到回傳 Form-Data | 補查請求帶 `TradesOrderGroupCode`，由 Create Search API 查詢；查詢時須考慮索引同步延遲。 |
| 回傳簽名不符 | Form-Data 路徑拋出 `SecurityException`，不依未驗證的 `decision` 判斷付款。 |
| `decision` 不是已知結果 | PMW 回傳 `WaitingToPay`，後續處置要依呼叫方流程判斷。 |
| 想調整卡片輸入畫面 | 付款 UI 由 Cybersource 托管頁及 Profile 設定管理。 |

## 從問題回找程式碼

| 想查的問題 | 入口或方法 |
|:---|:---|
| 認證與 `lang`、`uniqueKey` 從哪裡來？ | mweb `CybersourcePayChannelService.GetHeader()`、`GetPayExtendInfo()` |
| 表單欄位、`sale` 與簽名如何產生？ | PMW `CybersourcePaymentFormEntity`、`SecureAcceptanceHelper`、`CybersourcePlugin.Pay()` |
| 為什麼付款回傳要經過兩跳？ | mweb `PayChannelController.PayChannelReturnPost()`、`PayChannelReturn()` |
| TGCode 與 `k` 如何從回傳取得？ | mweb `CybersourcePayChannelService.ProcessResponseFormAfterPayment()` |
| 哪些情況驗簽，哪些情況呼叫 API？ | mweb `GetQueryPaymentExtendInfo()`、PMW `CybersourcePlugin.QueryPayment()` |

<details class="cy-detail"><summary>補充圖解：原流程總覽</summary><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/final-table.png" alt="Cybersource Pay 原流程總覽表"></details>

<!-- endtab -->

{% endtabs %}
