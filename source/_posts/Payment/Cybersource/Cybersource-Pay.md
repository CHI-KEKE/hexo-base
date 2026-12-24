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
.cy-note,.cy-detail{font-family:'Segoe UI','PingFang TC','Microsoft JhengHei',sans-serif;box-sizing:border-box;}
.cy-note code{background:#f1eee6!important;color:#a33e20!important;border-radius:4px;padding:1px 4px;}
.cy-note{background:#eff6ff;border:1px solid #bfdbfe;border-radius:13px;color:#234563;padding:14px 18px;margin:18px 0;line-height:1.75;}
.cy-note strong{color:#183b5b!important}.cy-note code{overflow-wrap:anywhere;}
.cy-detail{border:1px solid #ece7dc;border-radius:12px;background:#fbf9f4;padding:10px 15px;margin:22px 0;color:#1f2430;}
.cy-detail summary{cursor:pointer;font-weight:700;color:#31536a;}
.cy-detail img{display:block;max-width:100%;height:auto;margin:16px auto;border-radius:10px;}
.cy-detail p{color:#5b6472!important;font-size:.88rem;margin:14px 0 5px;}
.cy-diagram{max-width:100%;overflow-x:auto;overscroll-behavior-inline:contain;margin:16px 0;}
.cy-diagram svg{display:block;margin:0 auto;}
.cy-diagram.cy-sequence svg{min-width:1000px!important;max-width:none!important;}
@media(max-width:760px){.cy-diagram.cy-flow svg{min-width:420px!important;max-width:none!important}}
</style>

<div class="cy-diagram cy-sequence">
{% mermaid %}
sequenceDiagram
    participant B as 瀏覽器
    participant M as mweb
    participant P as PMW
    participant C as Cybersource
    B->>M: 送出付款
    M->>P: Pay
    P-->>M: 2003 + FormPost + ActionUrl + FormData
    M-->>B: 付款表單
    B->>C: POST FormData 到 ActionUrl
    C-->>B: 托管頁與付款回傳
    B->>M: POST PayChannelReturnPost
    M-->>B: 自動提交表單
    B->>M: POST PayChannelReturn
    M->>P: QueryPayment 驗簽與解析
    P-->>M: Success / Failed / WaitingToPay
    M-->>B: 後續付款結果頁
{% endmermaid %}
</div>

付款請求剛到，mweb 就追著 PMW 問：「付款結果呢？」PMW 把 `WaitingToPay (2003)` 推回來：「人還沒進付款頁，先把路交給瀏覽器。」mweb 低頭一看，還得自己去拿地址。

> **mweb：**「我需要網址，為了學術用途。」
>
> **PMW：**「你是要帶人去付款頁吧？這是 `ActionUrl`，簽好的 `FormData` 也帶走。」

mweb 把地址和表單交給瀏覽器。瀏覽器照 `ActionUrl` POST `FormData`，Cybersource 才接手付款頁。mweb 手裡那張 `2003` 號碼牌還在：表單出得去，錢還沒進得來。等瀏覽器帶回表單，或 Recheck Job 帶著 TGCode 來查，才輪得到付款結果登場。

<details class="cy-detail"><summary>補充圖解：付款全貌</summary><p>表單導向與整體付款流程</p><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/1-no-api-call.png" alt="Cybersource Pay 不直接呼叫 API 的示意圖"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/3-the-pay-process.png" alt="Cybersource Pay 整體付款流程圖"></details>

<!-- endtab -->

<!-- tab 表單與簽名 -->
<div class="cy-diagram cy-flow">
{% mermaid %}
flowchart TD
    S["ShopSecret"] --> P["Secure Acceptance Profile 認證"]
    S --> R["REST API 認證"]
    P --> F["PMW 建立 Pay 表單並簽名"]
    L["mweb 傳入 lang 與 uniqueKey"] --> F
    F --> O["2003、ActionUrl、FormData"]
    R --> Q["Create Search 與退款 REST 呼叫"]
{% endmermaid %}
</div>

## 兩套認證資料，各用在不同階段

PMW 正要替瀏覽器準備付款表單，mweb 便透過 `GetHeader()` 送來 `ShopSecret` 的六個認證值。PMW 把它們分成兩班：Profile 三個值留下來製作表單、日後驗回傳簽名；REST 三個值等 Create Search 或退款呼叫時再上場。

| 認證集 | ShopSecret key 後綴（均以 `Cybersource_` 為前綴） | 實際用途 |
|:---|:---|:---|
| Secure Acceptance Profile | `ProfileId`、`ProfileAccessKey`、`ProfileSecret` | PMW 讓這組先上工：建立 Pay 表單、簽名；回傳資料到了，再由它驗簽。 |
| REST API | `MerchantId`、`MerchantKeyId`、`SecretKey` | 這組先在旁邊等，Create Search 查詢或退款 REST 呼叫時才接手。 |

`CybersourcePlugin.Pay()` 從中拿出 Profile 資料，準備動手。PMW 說：「六個認證值都來了，什麼都有了吧？」mweb 把 `GetPayExtendInfo()` 帶來的 `lang` 和 `uniqueKey` 放到桌上：「什麼都！？還有這兩個，待會兒 `ActionUrl` 也得由我交給瀏覽器。」PMW 這才把材料收齊。

## 付款表單如何簽名

PMW 以為材料收齊就能把人送出門，簽名這關又攔住它：先點名 11 個欄位，簽完還得補上第 12 個。`signed_field_names` 拿著名單，連自己的名字也不肯漏。

1. PMW 請 `CybersourcePaymentFormEntity.ToDictionary()` 排好 11 個欄位；`signed_field_names` 把這 11 個名稱依序寫下，包含自己。
2. `SecureAcceptanceHelper.sign()` 按名單把欄位串成以逗號分隔的 `key=value`，用 `ProfileSecret` 產生 Base64 編碼的 HMAC-SHA256 簽名。PMW 等著它交卷。
3. 簽名到手，PMW 說聲「加碼！」，把 `signature` 當第 12 個欄位放進 `FormData`。這回表單才真的備齊。

PMW 把名單攤給 mweb 核對，11 個欄位各自帶著這些資料：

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

mweb 正要拿表單走，PMW 又把它叫住：「地址還沒挑。」Test 與 Production 各有自己的付款頁，PMW 依目前環境選好 `ActionUrl`：

| 環境 | Secure Acceptance URL |
|:---|:---|
| Test | `https://testsecureacceptance.cybersource.com/pay` |
| Production | `https://secureacceptance.cybersource.com/pay` |

PMW 終於把地址、表單交回 mweb。mweb 又看了一眼 `ReturnCode`：「付款結果呢？」PMW 指向 `2003`：「這張只是出發用的號碼牌。」mweb 帶著 `FormPost` 去找瀏覽器，回程還得再來一次。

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

## 為什麼需要中繼？

現主時，瀏覽器從 Cybersource 帶著回傳表單回來。mweb 等了半天，以為終於能收結果，`PayChannelReturn` 卻在門口伸手：「TGCode 呢？我的路由要 `{tgCode}`。」這次 Pay 表單使用 Secure Acceptance Profile 後台設定的共用入口 `PayChannel/ReturnPost/CreditCardOnce/Cybersource`，沒有傳入每筆交易的 Return URL；共用入口的網址也沒有 TGCode。於是 `PayChannelReturnPost` 先當迎賓小組，接下瀏覽器手上的表單。

第一跳 `PayChannelReturnPost` 翻開回傳欄位：`req_reference_number` 裡有 TGCode，`req_transaction_uuid` 裡有 `k`。它把兩個值放進下一站的路線，再囑咐瀏覽器：「那些有的沒的回傳欄位也一個都別落下，PMW 還要驗簽。」瀏覽器接過自動提交表單，POST 到含 TGCode 的 `PayChannelReturn`。剛才問路的那一站，這回終於肯讓它進門。

若想少走這一站，Cybersource [支援逐筆覆蓋回傳網址](https://developer.cybersource.com/docs/cybs/en-us/sa/developer/all/sa-hosted/secure-acceptance/sa-wm-api-fields/sa-request-fields.html)；目前這份 Pay 表單走的是後台設定的共用入口。

第一跳找路，第二跳帶著完整表單進入付款完成流程。兩站各有自己的工作：

| 步驟 | 執行者 | 實際動作 |
|:---|:---|:---|
| 第一跳 | `PayChannelReturnPost()` | 迎賓小組從 `req_reference_number` 找 TGCode、從 `req_transaction_uuid` 找 `k`，把所有回傳欄位交還瀏覽器；這一站沒有登入檢查屬性。 |
| 中繼回應 | 瀏覽器 | 接過前台回傳的 HTML，自動 POST 隱藏表單，並把欄位名稱寫成 `extendData.{key}`。 |
| 第二跳 | `PayChannelReturn()` | 這一站的路由終於有 TGCode，也有登入檢查屬性；MVC 把 `extendData.{key}` 綁成 `extendData`，接著走 `FinishPayment()`。 |

`ProcessResponseFormAfterPayment()` 把 TGCode 放進第二跳 URL。瀏覽器拿著 `shopId` 與 `k`，沿這條路繼續走：

```text
/V2/PayChannel/CreditCardOnce/Cybersource/{TGCode}?shopId={shopId}&k={uniqueKey}
```

瀏覽器帶著隱藏表單 POST 第二跳，會依該站的 Cookie 規則附帶登入狀態。若 `PayChannelReturnPost` 想省事，改丟 HTTP 302，下一站收到的會是 GET，Form-Data 還留在上一站。這下玩過頭了。伺服器若代替瀏覽器呼叫，也不會自動帶上瀏覽器的登入 Cookie。繞這第二跳，正是為了讓表單和登入狀態一起到場。

<details class="cy-detail"><summary>補充圖解：兩跳與自動提交</summary><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/5-two-break-from-cybersource-callback.png" alt="付款回傳拆成兩跳的原因"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/6-two-hops.png" alt="PayChannelReturnPost 到 PayChannelReturn 的兩跳流程"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/7-auto-submits.png" alt="瀏覽器自動提交隱藏表單的流程"></details>

<!-- endtab -->

<!-- tab 結果確認與補查 -->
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

過了兩跳，mweb 又把「付款結果呢？」這句話送到 PMW。這回 PMW 先看來客帶了什麼：瀏覽器帶回 Form-Data，或 Recheck Job 帶來 TGCode；兩條路都進 `QueryPayment`，查法卻各有一套。

## 付款後轉導

瀏覽器帶著 Cybersource 的回傳 Form-Data 抵達：「表單這次真的回來了。」`GetQueryPaymentExtendInfo()` 收到 `extendData`，把整份回傳欄位交給 PMW 的 `CybersourcePlugin.QueryPayment()`。PMW 接過表單，先檢查它的簽名。

PMW 用 `ProfileSecret` 驗證 `signature`：「你帶來的欄位，我都看在眼裡。」簽名吻合，才拆開 `decision`；若簽名不符，`SecurityException` 就把表單擋在這一關。

過了驗簽這關，`decision` 才能說出這筆付款的結果：

| `decision` | PMW ReturnCode |
|:---|:---|
| `ACCEPT` | `Success` |
| `DECLINE`、`ERROR`、`CANCEL` | `Failed` |
| 其他值 | `WaitingToPay` |

`Pay()` 起手發了一張 `WaitingToPay (2003)` 的號碼牌；回傳表單若帶回陌生的 `decision`，PMW 又發同一張。mweb 帶人出去一趟，回來仍得等。這個精神狀態，我看就是怕被罵。

## 定期補查

另一回，來敲門的是 Recheck Job。它只帶 TGCode：「這筆付款現在怎樣，再幫我查一次。」`GetQueryPaymentExtendInfo()` 收到 `null`，便把 TGCode 放進 `TradesOrderGroupCode`。PMW 的 `CybersourcePlugin.QueryPayment()` 看見這個欄位，轉身去呼叫 Create Search API。

<div class="cy-note"><strong>交易剛完成時的索引落差：</strong>Recheck Job 帶 TGCode 去查，Create Search 卻可能還在等搜尋索引收錄剛完成的交易。Recheck Job 問「查到了嗎？」API 暫時只交出查無交易的結果；若急著替付款下結論，就會把已完成的交易抹黑成沒發生過。</div>

<details class="cy-detail"><summary>補充圖解：查詢分支與索引延遲</summary><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/8-query-two-paths.png" alt="QueryPayment 的 Form-Data 與 Create Search API 分支"><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/9-search-api-delay.png" alt="交易完成後搜尋索引可能延遲的示意圖"></details>

<!-- endtab -->

<!-- tab 設計取捨與速查 -->
## 設計選擇與效果

mweb 追了好幾站的「付款結果呢？」，每次拿到的東西都不同：出發時是付款頁表單，回程是帶著欄位的 Form-Data，補查時則只剩 TGCode。這條路能接起來，靠的是三個選擇：卡號交給誰收、`Pay()` 先交出什麼、回程從哪裡取得結果。

| 設計選擇 | 效果 |
|:---|:---|
| 卡號由 Cybersource 托管頁收取 | 瀏覽器把人送到托管頁輸入卡號；mweb 與 PMW 接手表單和結果。實際合規責任仍須依整體部署與流程評估。 |
| `Pay()` 建立表單並簽名 | PMW 先交 `2003` 和付款頁資料，讓瀏覽器出發；回傳或補查才把付款結果帶回來。 |
| 付款回傳帶 Form-Data | 回傳欄位跟著瀏覽器到 PMW 面前，驗簽後就能讀 `decision`，避開剛完成交易時的搜尋索引等待。 |

## 必須留意的邊界

同一句「付款結果呢？」問在不同時刻，PMW 手上會是不同的東西。把材料認錯，下一步就走偏；接手時先看是付款頁資料、回傳表單，還是只有 TGCode：

| 情境 | 處理方式 |
|:---|:---|
| `Pay()` 已回傳 `2003` | 瀏覽器才拿到前往托管頁的路線；回傳或補查會再帶付款結果來。 |
| 補查帶來 TGCode | Recheck Job 把 `TradesOrderGroupCode` 交給 Create Search API；交易剛完成時得留意搜尋索引延遲。 |
| 回傳簽名不符 | PMW 拋出 `SecurityException`，把未驗證的 `decision` 擋在這一關。 |
| `decision` 是未知值 | PMW 再發 `WaitingToPay`，由後續呼叫方流程接手。 |
| 想調整卡片輸入畫面 | 這一站得找 Cybersource 托管頁與 Profile 設定。 |

## 從問題回找程式碼

哪一站把資料交丟了，就沿著這份名單找接手的人：

| 想查的問題 | 入口或方法 |
|:---|:---|
| 認證與 `lang`、`uniqueKey` 從哪裡來？ | mweb `CybersourcePayChannelService.GetHeader()`、`GetPayExtendInfo()` |
| 表單欄位、`sale` 與簽名如何產生？ | PMW `CybersourcePaymentFormEntity`、`SecureAcceptanceHelper`、`CybersourcePlugin.Pay()` |
| 為什麼付款回傳要經過兩跳？ | mweb `PayChannelController.PayChannelReturnPost()`、`PayChannelReturn()` |
| TGCode 與 `k` 如何從回傳取得？ | mweb `CybersourcePayChannelService.ProcessResponseFormAfterPayment()` |
| 哪些情況驗簽，哪些情況呼叫 API？ | mweb `GetQueryPaymentExtendInfo()`、PMW `CybersourcePlugin.QueryPayment()` |

開頭是 mweb 追著 PMW 問：「付款結果呢？」到了回傳或補查的入口，帶 Form-Data 就驗簽並讀 `decision`，帶 TGCode 就走 Create Search。這回輪到 PMW 伸手問 mweb：「你帶來的是哪一份？」

<details class="cy-detail"><summary>補充圖解：原流程總覽</summary><img src="https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Cybersource/Pay/final-table.png" alt="Cybersource Pay 原流程總覽表"></details>

<!-- endtab -->

{% endtabs %}
