---
title: 付款結果的背景補查
date: 2026-06-30 14:00:00
categories: Payment
top_img: false
cover: https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Codesss/Arch/ecom/Payment-RecheckJob/landing.png
tags:
toc:
toc_number:
comments:
---

{% tabs ThirdPartyPaymentReCheck %}

<!-- tab 全貌 -->

{% mermaid %}
flowchart TD
  S["SQL Agent<br/>依市場排程"] --> P["SP 檢查 PayType 與時間窗"]
  B[("WebStoreDB<br/>TradesOrderThirdPartyPayment")] -->|提供候選紀錄| P
  P -->|有候選紀錄<br/>每 PayType 建兩筆| T[("NMQV2DB<br/>Task")]
  T --> J["ThirdPartyPaymentReCheckProcess"]
  J --> F{"選中哪條路？"}
  F -->|Direct| D["直連實作<br/>含 ThroughN1"]
  F -->|PMW| M["PayChannel<br/>InternalFinishPayment"]
  F -->|被篩掉| X["Task 結束"]
{% endmermaid %}

付款送出去後，回傳路線還沒替某些訂單確認結果。SQL Agent 到點敲門：「這輪還有誰在等？」SP 翻開 `WebStoreDB.dbo.TradesOrderThirdPartyPayment`，把有候選紀錄的付款方式交給 NMQ；NMQ 再把時間窗與付款方式送到負責查詢的 Service 手上。

Direct 拿著 Task 走到 NMQ 門口：「欸，你怎麼也在這？」PMW 揚了揚同一種 `PayType` 的 Task：「笑死，SP 也叫我來，先看誰能進去查。」`FlowContinue` 按路由規則只讓其中一張進入 `GetList`。每輪叫兩位來，到門口再勸退一位，這個精神狀態。每張 Task 管一種付款方式與一段時間，Service 才從時間窗撈出逐筆付款。

| 角色 | 此刻拿到或交出的資料 |
| --- | --- |
| SQL Agent 與 SP | `PayType` 清單、查詢時間窗，寫入 `NMQV2DB.dbo.Task` |
| NMQ Job | 讀取 Task Data，選擇 Service，查詢該類付款 |
| Direct 路線 | 依 PayType 解析實作；`ThroughN1PaymentService` 查 Nine1Payment |
| PMW Service | 將付款資料交給 PayChannel 的 `InternalFinishPayment` |

PX 排程也來報到，手上的 Task 卻是自己在 SQL Agent 步驟裡組的。它的時間窗與 `IsOnlyCheckPaySuccessful` 會在「排程與建 Task」分頁接著出場。

<!-- endtab -->

<!-- tab 排程與建 Task -->

## SQL 排程先決定查哪段時間

{% mermaid %}
flowchart TD
  A["SQL Agent 到點"] --> B["傳入 PayType 清單<br/>與可選的起訖時間"]
  B --> C["SP 逐一取出 PayType"]
  C --> D{"WebStoreDB 中<br/>符合狀態、時間、有效旗標？"}
  D -->|沒有| E["換下一個 PayType"]
  D -->|有| F["建立 Direct Task"]
  D -->|有| G["建立 PMW Task"]
  F --> H["兩筆共用本輪時間窗"]
  G --> H
  H --> I["下一種 PayType 的<br/>BookingTime 加 30 秒"]
  I --> E
{% endmermaid %}

SQL Agent 把 `PayType` 清單交給 `csp_GenerateThirdPartyPaymentReCheck`。SP 逐一查看 `WebStoreDB.dbo.TradesOrderThirdPartyPayment`；還停在 `New` 或 `WaitingToPay` 的紀錄，想默默潛水也會被 `COUNT` 點到。SP 說：「有沒有候選紀錄，我都看在眼裡。」有，Direct 與 PMW 各領一張 Task；沒有，換下一種。逐筆付款由後面的 Service 用 `GetList` 取出。

| 市場排程 | 頻率 | 查詢時間窗與建 Task 方式 |
| --- | --- | --- |
| TW 主排程 | 每 30 分鐘 | 主 SP 預設前 3 天至前 30 分鐘 |
| HK | 每 3 分鐘 | 主 SP 使用前 3 天至前 3 分鐘 |
| MY | 每 3 分鐘 | 主 SP 使用前 7 天至前 3 分鐘 |
| FamilyMartOnlinePay | 每 10 分鐘 | 專用 SP 依 `ConfigDB` 設定的商店與時間窗查詢 |
| PX 專用排程，前 3 步 | 每 3 分鐘 | 前 7 至前 1 分鐘，直接建立 `IsOnlyCheckPaySuccessful=true` 的 Direct Task |
| PX 專用排程，第 4 步 | 同一排程 | 前 3 天至前 25 分鐘，直接建立一般 Direct Task |

上述排程的 SQL Agent Job 名稱：

- TW：`WebStoreDB_Routine_ThirdPartyPaymentReCheck`
- HK：`WebStoreDB_Routine_ThirdPartyPaymentReCheck_HK`
- MY：`WebStoreDB_Routine_ThirdPartyPaymentReCheck_MY`
- 全家：`WebStoreDB_Routine_ThirdPartyPaymentReCheck_FamilyMartOnlinePay`
- PX：`WebStoreDB_Routine_ThirdPartyPaymentReCheck_PX`

前三個 Job 呼叫 `csp_GenerateThirdPartyPaymentReCheck`；全家呼叫 `csp_GenerateThirdPartyPaymentReCheckForFamilyMart`，PX Job 在自己的四個步驟中直接組 Task。

### 主 SP 怎麼決定要不要建 Task

`csp_GenerateThirdPartyPaymentReCheck` 逐種 `PayType` 統計 `WebStoreDB.dbo.TradesOrderThirdPartyPayment`，候選紀錄需同時符合：

- `TradesOrderThirdPartyPayment_TypeDef` 是正在處理的 `PayType`。
- `TradesOrderThirdPartyPayment_StatusDef` 是 `New` 或 `WaitingToPay`。
- `TradesOrderThirdPartyPayment_StatusUpdatedDateTime` 大於起點，且小於或等於終點。
- `TradesOrderThirdPartyPayment_ValidFlag = 1`。

`New` 跟著進入 SP 的統計，到了 PMW Service 的 `GetList` 卻過不了第二關；PMW 只領 `WaitingToPay`。同一筆付款在兩道門前，遇到的是兩組不同的篩選條件。

SP 把 `ThirdPartyPaymentType`、`startTime`、`endTime`、`PaymentServiceProvider` 填進兩張 `Task_Data`。兩張紙只有 PSP 不同，一張寫 `Direct`，一張寫 `PaymentMiddleware`，`Task_BookingTime` 卻約在同一刻。下一種有候選紀錄的 `PayType` 再往後排 30 秒。主 SP 讓 `IsOnlyCheckPaySuccessful` 採預設 `false`，PX 前三個步驟則把它寫成 `true`。

若下一輪仍有符合時間窗的紀錄，SP 會再建一對新 Task。`FlowContinue` 看見新來的兩張：「上輪才送走一位，還在皮？」

SQL 08:00 把時間窗封進 Task，NMQ 到 08:12 才拿到。Task 問：「現主時都 08:12 了，要改時間嗎？」NMQ 照紙條查 08:00 那輪的起訖時間，保住原本的查詢範圍。

<!-- endtab -->

<!-- tab NMQ 選路 -->

## 兩筆 Task 到場，誰能繼續？

{% mermaid %}
flowchart TD
  A["讀取 Task Data"] --> B["ResolveService<br/>先取得實作"]
  B --> C{"Wallet 或 LinePay？"}
  C -->|是| D{"Task PSP 是 Direct？"}
  D -->|是| G["繼續"]
  D -->|否| X["結束"]
  C -->|否| E{"ShopStaticSetting<br/>有對應設定？"}
  E -->|有| F{"Task PSP 等於設定值？"}
  F -->|是| G
  F -->|否| X
  E -->|無| H{"PayType 具有<br/>PaymentMiddleware flag？"}
  H -->|有且 Task 是 PMW| G
  H -->|無且 Task 是 Direct| G
  H -->|其他組合| X
  G --> I["GetList → OrderReCheck"]
{% endmermaid %}

`ThirdPartyPaymentReCheckProcess.DoJob` 拆開 Task Data，先請 `ResolveService` 找出這個 `PayType` 的 Service。NMQ 門口的迎賓小組分工很嚴：`ResolveService` 指人，`FlowContinue` 查票。`FlowContinue` 看著同一種 `PayType` 的兩張 Task：「我何德何能，一次要核對三層規則？」`ResolveService` 若先拋錯，Task 就停在選路之前。

| 優先次序 | 判斷 | 留下的 Task |
| --- | --- | --- |
| 1 | `Wallet`、`LinePay` | `Direct` |
| 2 | `ShopStaticSetting(0, "PaymentServiceProvider", PayType)` 有值 | PSP 與設定值相同者，例如不同市場的 `Atome` |
| 3 | 沒有上述設定 | 帶 `PaymentMiddleware` flag 的 `PayType` 留 PMW；其餘留 Direct |

`Atome` 把 TW 與 HK 的兩張 Task 帶到 `FlowContinue` 前面：付款方式同名，市場設定卻可能讓它們走不同 PSP。HK Atome 拍拍 TW Atome：「都市很複雜的，同名也得看這裡的設定。」

`ShopStaticSetting` 站成一股設定強權：「這一關我先講。」enum flag 說要對抗強權，`FlowContinue` 指向判斷順序：有設定就照設定，沒設定才輪到 flag。若同一市場剛切換 PSP，舊付款與新付款可能同時待查；`TradesOrderThirdPartyPayment` 目前沒有逐筆 PSP 欄位，現行設定便無從替每筆舊單確認原路線。

### 各 PayType 註冊了哪個補查 Service

| PayType | 註冊的實作 |
| --- | --- |
| `CathayPay`、`JKOPay`、`PXPay` | `CathayPaymentService`、`JKOPaymentService`、`PXPayPaymentService` |
| `Aftee`、`icashPay`、`EasyWallet`、`PoyaPay` | `AfteePayPaymentService`、`ICashPayV2PaymentService`、`EasyWalletPaymentService`、`PoyaPayPaymentService` |
| `Atome`、`PXPayPlus`、`FamilyMartOnlinePay` | `AtomePaymentService`、`PXPayPlusPaymentService`、`FamilyMartOnlinePayService` |
| `Wallet`、`PlusPay`、`OpenWallet`、`RazerPay`、`LinePay`、`OPPayLater` | 共用 `ThroughN1PaymentService` |

PMW Task 進門找 `PaymentMiddlewareReCheckService`。帶 PMW flag 的 `PayType` 就算拿 Direct Task 來，`ResolveService` 也會先找到 PMW Service；接著 `FlowContinue` 才決定是否放行。上表是註冊名冊，這兩個方法才是 Task 實際走到哪裡的裁判。

<!-- endtab -->

<!-- tab 兩條補查 -->

## PMW 與 Direct 各怎麼查付款結果

{% mermaid %}
flowchart TD
  J["DoJob"] --> R{"選中的 Service"}
  R -->|PMW| M["GetList<br/>WaitingToPay"]
  M --> A["PayChannel<br/>InternalFinishPayment"]
  R -->|Direct| D["依 PayType 執行直連 Service"]
  D -->|Wallet 等| N["ThroughN1 GetList<br/>New、WaitingToPay"]
  D -->|PXPay、CathayPay 等| O["各自的 GetList<br/>與 OrderReCheck"]
  N --> Q["Nine1Payment Query"]
  Q --> S{"查詢結果"}
  S -->|成功| OK["完成付款、更新紀錄<br/>轉單與快照"]
  S -->|未成功| TO["取消訂單<br/>狀態改 Timeout"]
{% endmermaid %}

### PMW 把付款交給 PayChannel

`PaymentMiddlewareReCheckService` 只從 `WaitingToPay` 名單叫號。它把以下資料交給 `PayChannelApiHttpClient`，請對方呼叫 `/webapi/PayChannel/InternalFinishPayment`：

- 付款識別：`ShopId`、`MemberId`、`TradesOrderGroupCode`、`UniqueKey`
- 付款方式：`PayProfileType`

SP 說：「`New`、`WaitingToPay` 我都算進候選紀錄。」PMW 回頭：「什麼都算進去！？我的 `GetList` 只撈 `WaitingToPay`；ThroughN1 才把 `New` 也帶上。」

`PayChannelApiHttpClient` 接過 PMW 的請求：「我需要網址，為了學術用途。」它把 `ShopId` 放進 `/webapi/PayChannel/InternalFinishPayment` 的 query string，再用 POST 送給 PayChannel。PayChannel 接手查詢及後續狀態處理；PMW Service 每送完一筆，停 250 毫秒再送下一筆。

### Direct 由各金流 Service 查詢

Direct Task 進門後還要報 `PayType`。`PXPay`、`CathayPay`、`PXPayPlus` 各找自己的 `OrderReCheck`；`Wallet`、`PlusPay`、`OpenWallet`、`RazerPay`、`LinePay`、`OPPayLater` 一起去找 `ThroughN1PaymentService`。同一張 Direct 入場券，後面仍有不同的窗口。

`ThroughN1PaymentService` 接手後，`New` 和 `WaitingToPay` 都會進名單。它先回頭核對該付款目前的狀態，再拿 `TransactionId` 去問 Nine1Payment；碰上 `WebException` 最多問三次。PMW 把付款交給 PayChannel，ThroughN1 卻得自己看查詢結果、完成或取消訂單。

### ThroughN1 如何判結果

| 查詢回應 | `IsSuccessfulOrder` 判定 | 後續 |
| --- | --- | --- |
| 回應為空，或 API `Status` 不是 `Success` | false | 進入未成功處理 |
| `CaptureStatus = Success` | true | 完成付款 |
| `CaptureStatus = Processing / Unprocessed / ProcessRequested`，且 `RecordStatus = Pending / Failed / Canceled / Processing` | false | 進入未成功處理 |
| 上述 CaptureStatus 搭配其他 RecordStatus | true | 完成付款 |
| 其他 CaptureStatus | 拋出例外 | 交由 Job 的例外路徑 |

### ThroughN1 查完如何收尾

- **成功**：ThroughN1 收到成功結果，便把 `TradesOrderGroupId` 交給 `FinishPayProcess`；付款完成後，它更新第三方付款，接著建立轉單 Task 與快照。
- **未成功**：ThroughN1 建立取消申請、取消訂單，並把第三方付款狀態改為 `Timeout`。`IsSuccessfulOrder` 回傳 `false` 後就走這條路；除下方 `OPPayLater` 的期限分支外，`RecordStatus=Processing` 也會被改成 `Timeout`，原先還在處理的狀態就被抹黑成逾時。
- **`OPPayLater`**：成功時，ThroughN1 再更新分期資料。若仍在審核中 `Processing`，它先查期限；期限內先收手，逾時才取消並加建 `CancelThirdPartyPaymentJob`。
- **`LinePay`**：回應多交出一份 `EcInfo.CashFlow`，ThroughN1 接手更新 `PaymentProcessingMethodDef`。

### PX 專用排程為什麼傳 `IsOnlyCheckPaySuccessful`

PX Job 先後把 `PXPay`、`CathayPay`、`PXPayPlus` 叫到前面，交出 `IsOnlyCheckPaySuccessful=true` 的 Direct Task。各 Service 這輪只收查到成功的付款；到第四步，PX Job 才交出較長時間窗的一般 Direct Task，非成功結果改由各 Service 的取消邏輯處理。

### 一筆處理失敗時

{% mermaid %}
flowchart TD
  A["foreach 付款紀錄"] --> B{"OrderReCheck 結果"}
  B -->|完成| C["處理下一筆"]
  B -->|CancelRequestException| C
  B -->|其他 Exception| D["記入 errorList"]
  D --> C
  C --> E{"清單走完後<br/>errorList 有資料？"}
  E -->|沒有| F["DoJob 結束"]
  E -->|有| G["對失敗項目再執行一次"]
  G --> H{"第二次結果"}
  H -->|完成| F
  H -->|拋出例外| I["例外向上傳遞"]
{% endmermaid %}

Job 第一輪遇到一般例外，先把付款放進 `errorList`，轉身去處理下一筆。清單走完，它再把 `errorList` 叫回來加碼，各試一次；第二次仍拋例外便向上傳遞。`CancelRequestException` 第一輪就略過；下一輪能否再碰到這筆付款，取決於 SP 與 Service 的查詢條件。

<!-- endtab -->

<!-- tab 改善提案 -->

## 目前每種 PayType 為何建兩筆 Task

{% mermaid %}
flowchart TD
  A["一種 PayType 有待查紀錄"] --> B["Direct Task"]
  A --> C["PMW Task"]
  B --> D{"FlowContinue"}
  C --> D
  D --> E["其中一條繼續"]
  D --> F["另一條結束"]
  E --> G["GetList 與逐筆補查"]
{% endmermaid %}

Direct 與 PMW 每輪一起報到，`FlowContinue` 再發入場券。`Atome` 跨市場的路線靠設定選出來；`Wallet`、`LinePay` 又得先查 one-time 名單，其餘再看 enum flag。現在是兩位來查票，未來若照樣為第三種 PSP 加碼建 Task，守門規則還得再長一層，這就玩過頭了。

### 這種選路方式帶來什麼成本

- **建 Task 的成本**：SP 每種 `PayType` 先做一次 `COUNT`，有候選紀錄才叫兩張 Task 到場。MY 腳本列出 14 種，等於每輪 14 次計數、最多 28 張 Task；真正發幾張，還得看誰有候選紀錄。
- **選路的責任**：`Wallet`、`LinePay` 先找硬編碼名單，`Atome` 再看 `ShopStaticSetting`，其餘走 enum flag。`FlowContinue` 像門口被塞了三張不同規則的名單，新增路線時還得替它添一張。
- **每筆付款的歷史路線**：`Atome` 舊單與新單若在 PSP 切換後一起排隊，門口只拿著現行的 PayType 設定，難以替每筆付款找回原來的路線。
- **查詢契約**：PMW 只領 `WaitingToPay`，ThroughN1 也領 `New`；`OPPayLater`、`LinePay` 進了 ThroughN1 還各有後續處理。兩位拿的是不同名單，接下來的工作也不同。
- **流控與例外**：PMW 每筆暫停 250 毫秒，ThroughN1 遇 `WebException` 最多問 Nine1Payment 三次。兩位把節奏管在各自的 Service，排程改寫後仍得保留這些行為。

## 改成按 PayType 與 PSP 指定任務

{% mermaid %}
flowchart TD
  A["每 PayType 的 CronJob<br/>指定 PSP"] --> B["先檢查有無候選紀錄"]
  B -->|有| C["只建該路線的 Task"]
  B -->|無| D["本輪結束"]
  C --> E["DoJob 依 Task 指定路線"]
  E --> F["Service 依交易建立時<br/>保存的路線逐筆核對"]
{% endmermaid %}

提案讓每個 `PayType` 各有一個 CronJob。新排程把 PSP 寫進工作單：「這一種付款，由這個路線查。」它仍先查候選紀錄，再把 `ThirdPartyPaymentType`、`PaymentServiceProvider`、`startTime`、`endTime` 交給 NMQ；各市場原有的時間窗、Task 初始狀態與排程時間也要一起帶上。

| 比較點 | 現況 | 提案落地時要做到 |
| --- | --- | --- |
| Task 建立 | 有候選紀錄就建 Direct、PMW 各一筆 | 只建指定 PSP 的 Task，仍先檢查候選紀錄 |
| 路由 | `FlowContinue` 三層篩選 | Task 指定路線；新增可信的逐筆 PSP 資料後，Service 才能核對舊付款 |
| 時間窗 | TW 預設前 3 天至前 30 分鐘；HK、MY 另傳入時間 | 各市場原規則原樣保存 |
| 狀態 | Service 的 `GetList` 條件不同 | 明訂各路線可處理的狀態，再改程式與測試 |
| 特殊處理 | ThroughN1 內含 `OPPayLater`、`LinePay` 分支 | 拆 Service 時保留同樣結果與後續 Task |
| 流控、重試 | 分散在各 Service 與 Job | 定義共同政策後再移動，不憑排程拆分自動消失 |
| PayType 清單 | 市場 Job 以字串傳給 SP | 每個 CronJob 固定自己的 PayType；新增時建立對應排程與 DI 註冊 |
| 頻率與隔離 | 同一市場 Job 共用排程頻率；Service 依 Task 分開處理 | 各 PayType 可獨立設定頻率；排程故障可分別追查 |

### 切換期間怎麼照顧舊付款

{% mermaid %}
flowchart TD
  A["先建立逐筆 PSP<br/>保存與舊資料回填規則"] --> B{"補查這筆付款"}
  B -->|舊付款| C["使用該筆保存的舊 PSP"]
  B -->|新付款| D["使用新設定的 PSP"]
  C --> E["查詢後照原有完成或取消流程"]
  D --> E
  F["切換前已建的 NMQ Task"] --> G["讓既有 Task 完成或有序排空"]
  G --> H["再停用舊排程與篩選規則"]
{% endmermaid %}

新排程準備接班，舊付款還拿著原本的交易資料站在門口。新 CronJob 若只說「以後都照新 PSP 查」，舊付款就要反問：「你這個很新手村欸，我建立時可能走的是另一條。」

舊付款問新排程：「你認得我當年走哪家 PSP 嗎？」新排程翻開 `TradesOrderThirdPartyPayment`，目前找不到逐筆 PSP 欄位。接班前得先查其他持久資料能否對回原路線；來源可靠就用它，否則補保存欄位與舊資料回填規則。新付款建立時記下 PSP，舊付款依查證過的歷史資料補查。排在 NMQ 裡的舊 Task 先完成或有序排空，舊排程才退場；缺少路線證據的舊單交人工核對與監控。

新排程對新付款說：「走新 PSP。」舊付款拿出建立時的資料：「我那時走的是另一條。」兩位各拿自己的路線進門，Task 出得去，正確的結果才查得回來。

<!-- endtab -->

{% endtabs %}
