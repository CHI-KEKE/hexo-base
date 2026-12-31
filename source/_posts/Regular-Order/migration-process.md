---
title: 定期購資料搬移的派送、續跑與補同步
date: 2026-10-13 13:44:00
description: 用一間商店的定期購遷移追蹤 NMQ 任務、MySQL 與 PostgreSQL 的資料交接、搬移和驗證游標、失敗續跑及切換前補同步。
categories: Regular-Order
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/regular-purchase.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/regular-purchase.png
toc:
toc_number:
comments :
tags:
---

{% tabs migration-process %}

<!-- tab 搬遷從哪裡開始 -->

<style>
#article-container .rma-hero { background: linear-gradient(135deg,#1a1a2e,#16213e,#0f3460); border-radius: 12px; margin: 0 0 18px; padding: 18px 22px; }
#article-container .rma-hero h2 { color: #fff; margin: 0; }
#article-container .rma-hero h2:before { display: none; }
#article-container .rma-diagram { max-width: 100%; overflow-x: auto; margin: 12px 0 20px; }
#article-container .rma-diagram svg { margin-inline: auto; }
#article-container .rma-note { background: #e7f5ff; color: #13395d; border-left: 4px solid #4dabf7; border-radius: 6px; padding: 12px 15px; margin: 16px 0; }
[data-theme=dark] #article-container .rma-note { background: #1b3449; color: #e3f4ff; }
#article-container .rma-note code { color: inherit; background: transparent; }
@media (max-width: 620px) {
  #article-container .rma-sequence svg { min-width: 800px; max-width: none; }
  #article-container .rma-sequence:before { content: "左右滑動可查看完整時序圖"; display: block; position: sticky; left: 0; font-size: .85em; margin-bottom: 6px; }
  #article-container [id^="migration-process-"] table { width: 100%; table-layout: fixed; }
  #article-container [id^="migration-process-"] :is(th,td,td code) { overflow-wrap: anywhere; white-space: normal; }
  #article-container [id^="migration-process-"] :is(th,td) { padding-inline: 6px; }
}
</style>

<script>
(() => {
  const page = document.documentElement
  if (page.dataset.migrationTocBound) return
  page.dataset.migrationTocBound = 'true'

  document.addEventListener('click', event => {
    if (!(event.target instanceof Element)) return
    const link = event.target.closest('#card-toc .toc-link')
    if (!link?.hash) return

    const heading = document.getElementById(decodeURIComponent(link.hash.slice(1)))
    const panel = heading?.closest('#migration-process .tab-item-content')
    if (!panel || panel.classList.contains('active')) return

    const tabs = panel.closest('#migration-process')
    const buttons = tabs.querySelectorAll('.nav-tabs button')
    const button = Array.from(buttons).find(item => item.dataset.href === panel.id)
    button?.click()
  }, true)
})()
</script>

<div class="rma-hero"><h2>定期購要搬去 PostgreSQL，誰派工、誰搬、誰驗？</h2></div>

<div class="rma-diagram" role="img" aria-label="RD 建立 NMQ 管理任務，Manage 讀 PostgreSQL 進度並派 Transfer 或 Validate，兩支 Job 依 Stage Handler 讀 MySQL、寫入或核對 PostgreSQL。">

{% mermaid %}
flowchart TD
  A["RD 透過 NMQ v3<br>建立管理任務"]
  M["Manage Job<br>讀 PostgreSQL 進度表"]
  W["NMQ v3 派送<br>Transfer 或 Validate Task"]
  J["Transfer／Validate Job"]
  H["對應的 Stage Handler"]
  S["舊 MySQL<br>來源業務表"]
  G["新 PostgreSQL<br>目標業務表"]
  P["PostgreSQL<br>public.migration_process"]
  A -->|"MigrationId、ShopId"| M
  M -->|"排下一個工作"| W
  W -->|"Worker 接手"| J
  J -->|"依 Stage 執行"| H
  J -->|"保存批次進度"| P
  H -->|"讀取批次"| S
  H -->|"Upsert 或比對"| G
  classDef control fill:#f3f0ff,stroke:#8261b5,color:#352453
  classDef task fill:#e7f5ff,stroke:#4c87b9,color:#173953
  classDef store fill:#e3f8ec,stroke:#4b9675,color:#183b2d
  class M,W control
  class A,J,H task
  class P,S,G store
{% endmermaid %}

</div>

### 要搬商店 123 的定期購資料，RD 從哪裡開工？

我是負責商店 `123` 的遷移 RD。舊 MySQL 有不同商店的定期購資料，同一家店也可能跑多輪，所以啟動時要先講清楚搬哪一家、算哪一輪。我在 NMQ v3 建立 Manage Task，填入 `ShopId=123` 指定商店，用 `MigrationId` 標記這輪搬移。Manage 在 PostgreSQL 的 `public.migration_process` 讀取或建立這一輪的進度。有人問「搬完了嗎？」我就從這張表查搬移和驗證的狀態。

### Manage、Transfer、Validate

這次的遷移系統要把定期購資料從舊 MySQL 搬到新 PostgreSQL，也要確認搬過去的資料跟來源一致。系統把工作拆給三個角色。**Manage** 看進度、派工作，**Transfer** 分批搬資料，**Validate** 比對來源和目標。三個角色透過 `public.migration_process` 交接進度，工作則經 NMQ v3 派送。

拿商品來說，Transfer 搬完商品後，Manage 才派 Validate 核對。商品驗完了，Manage 才接著派會員的工作。

| NMQ v3 Job | 讀取、寫入與交接 |
| --- | --- |
| `ManageShopRegularDataBatchJob` | 讀取或初始化 PostgreSQL 的 `public.migration_process`，依 Stage 與狀態派 Transfer 或 Validate Task |
| `TransferShopRegularDataBatchJob` | 透過 Stage Handler 讀取 MySQL 並 Upsert PostgreSQL 業務表，更新 `public.migration_process.last_pk`，再派 Transfer 或 Manage Task |
| `ValidateShopRegularDataBatchJob` | 透過 Stage Handler 比對來源與 PostgreSQL 業務表，更新 `public.migration_process.validation_last_pk`，再派 Validate 或 Manage Task |

### Handler

商品和訂閱都要分批搬，但要處理的資料不同。商品得向 SCM 查銷售期間，訂閱則要把主檔、明細和對應資料一起搬。這套系統讓 Transfer 與 Validate 處理批次，個別資料的搬移和比對交給對應的 Handler。Job 依 `Stage` 選 Handler，例如商品是 `Product`，訂閱是 `Order`。

`ProductTransferHandler` 讀取 MySQL 的 `regular_product.rpd_page_id`，用這個商品 ID 向 SCM 查銷售期間。`OrderTransferHandler` 則讀取 MySQL 的 `regular_order`、`regular_order_detail`、`regular_order_map`，寫入或比對 PostgreSQL 的同名表。

<!-- endtab -->

<!-- tab 何時交接驗證 -->

<div class="rma-hero"><h2>這批訂閱搬完了，什麼時候才輪到 Validate？</h2></div>

<div class="rma-diagram rma-sequence" role="img" aria-label="Manage 透過 NMQ 派工。Transfer 和 Validate 各自透過 Handler 查 MySQL，由 Job 按批次結果寫 PostgreSQL 進度。各自查到空批次後，回派 Manage 交接。">

{% mermaid %}
sequenceDiagram
  participant M as Manage Job
  participant N as NMQ v3
  participant W as Transfer Job
  participant V as Validate Job
  participant S as 舊 MySQL
  participant P as 新 PostgreSQL
  M->>P: 初始化 migration_process，選第一個未 Validated 的 Stage
  M->>N: 建立 Transfer Task
  N-->>M: 回傳 TaskId
  loop Transfer 逐批處理
    N->>W: 執行 Transfer Task
    W->>S: 透過 Handler 讀取來源批次
    S-->>W: 回傳來源批次
    alt 有來源資料
      W->>P: Handler Upsert 業務表
      W->>P: 存 last_pk、processed_count，寫 Pending
      W->>N: 建立下一個 Transfer Task
    else 來源批次 0 筆
      W->>P: 寫 Copied
      W->>N: 建立 Manage Task
    end
  end
  N->>M: 執行 Manage Task
  M->>P: 讀到該 Stage 為 Copied
  M->>N: 建立 Validate Task
  loop Validate 逐批處理
    N->>V: 執行 Validate Task
    V->>S: 透過 Handler 讀取來源批次
    S-->>V: 回傳來源批次
    alt 有來源資料且比對通過
      V->>P: Handler 讀目標業務表比對
      V->>P: 存 validation_last_pk、validated_count，寫 Copied
      V->>N: 建立下一個 Validate Task
    else 來源批次 0 筆
      V->>P: 寫 Validated
      V->>N: 建立 Manage Task
    end
  end
  N->>M: 執行 Manage Task
  M->>P: 讀到該 Stage 為 Validated，檢查下一 Stage
{% endmermaid %}

</div>

### TaskId

任務排進 NMQ 和資料搬到 PostgreSQL，是分開記錄的兩件事。NMQ v3 接受任務時回給 Manage 一個 `TaskId`，RD 可用它查任務的執行情況。要確認商店 `123` 的資料是否搬完，RD 則查 PostgreSQL 的 `public.migration_process.status`。

### Manage Job 的啟動參數與 Stage 順序

同一家店有商品、會員、訂閱等資料要搬，Manage 要能在每次接手時知道本輪要處理哪一家店、哪一類資料還沒驗完。RD 在 Manage Task 填入 `MigrationId` 和 `ShopId=123`，Manage 依這兩個值查保存的進度。每批筆數 `BatchSize` 預設為 `500`，`Action` 預設為 `Resume`。Shop 階段需要指定目標 Provider 時，再帶 `TargetProvider`。

Manage 依序調度 `Shop` → `Product` → `Member` → `Order` → `UpdateHistory` → `CreateRegularLog`。每次讀取 PostgreSQL 的 `public.migration_process` 後，Manage 從第一個尚未達到 `Validated` 的 Stage 派工。

### 一批訂閱只讀到 22 筆，Transfer 可以收工了嗎？

輪到 `Order`，`OrderTransferHandler` 從 MySQL 的 `regular_order` 取一批訂閱，把主檔及 `regular_order_detail`、`regular_order_map` 寫入 PostgreSQL 的同名表。MySQL 回來 22 筆，我看了一眼 `BatchSize=500`：「五百都湊不滿，現在可以交卷了吧？」

`BatchSize` 控制一批最多讀多少資料。只要 MySQL 還有回傳資料，Transfer 就寫完這批、保存 `last_pk`，再向 NMQ v3 建立下一個 Transfer Task。所以這 22 筆照搬，直到讀到 0 筆才收工。

### Transfer、Validate 讀到資料、空批次或遇到失敗時怎麼交接？

同一個階段可能要搬很多批、也要驗很多批。Transfer 和 Validate 各自處理下一批，讀到來源已空時才交回 Manage。Manage 就能用進度表的狀態決定接著派驗證，還是開始下一個 Stage。

| Job 讀取或處理一批後 | `TransferShopRegularDataBatchJob` | `ValidateShopRegularDataBatchJob` |
| --- | --- | --- |
| 有來源資料，處理成功 | Upsert 業務表，保存 `last_pk` 與 `processed_count`，派下一個 Transfer Task | 比對通過，保存 `validation_last_pk` 與 `validated_count`，派下一個 Validate Task |
| Handler 從 MySQL 讀到 0 筆 | 更新 `public.migration_process.status=Copied`，派 Manage Task 交接驗證 | 更新 `public.migration_process.status=Validated`，派 Manage Task 檢查下一 Stage |
| Handler 處理失敗 | 寫 `Failed` 與 `last_error`，保留搬移游標 | 寫 `ValidationFailed` 與 `last_error`，保留驗證游標 |

<!-- endtab -->

<!-- tab 查搬移和驗證進度 -->

<div class="rma-hero"><h2>訂閱搬到一半，怎麼查 Transfer 和 Validate 各做到哪裡？</h2></div>

<div class="rma-diagram" role="img" aria-label="同一個 MigrationId、ShopId、Stage 的進度列分開保存 Transfer 的 last_pk 與 Validate 的 validation_last_pk。兩支 Job 各自查來源主鍵。">

{% mermaid %}
flowchart TD
  K["MigrationId + ShopId + Stage"] --> P["PostgreSQL public.migration_process"]
  P -->|"Transfer 讀寫"| T["last_pk<br>processed_count"]
  P -->|"Validate 讀寫"| V["validation_last_pk<br>validated_count"]
  T -->|"rgo_pk > last_pk"| S["MySQL regular_order<br>同一 ShopId，按 rgo_pk 排序"]
  V -->|"rgo_pk > validation_last_pk"| S
  S --> H["OrderTransferHandler<br>展開 regular_order_detail、regular_order_map"]
{% endmermaid %}

</div>

### 搬移游標與驗證游標

這輪訂閱最後搬到主鍵 `1200`，驗到 `500` 時卻中斷了。恢復驗證時，還是要從 `500` 之後往下讀，才能驗到中間那段資料。進度表因此分開保存搬移游標 `last_pk` 和驗證游標 `validation_last_pk`。兩個游標都記 MySQL 的 `regular_order.rgo_pk`，並存於同一輪、同一商店、同一 Stage 的進度列，由 `migration_id`、`shop_id` 和 `stage` 定位。

| Job | 保存位置 | 累計成功筆數 |
| --- | --- | --- |
| `TransferShopRegularDataBatchJob` | `public.migration_process.last_pk` | `processed_count` |
| `ValidateShopRegularDataBatchJob` | `public.migration_process.validation_last_pk` | `validated_count` |

### Transfer 與 Validate Task 的 LastPk

每個 NMQ Task 都要帶上自己從哪個主鍵續讀。任務欄位都叫 `LastPk`，但 Manage 送出時會依 Job 填入不同游標。Transfer Task 用 `last_pk=1200`，Validate Task 用 `validation_last_pk=500`。RD 查 NMQ v3 時，可以用 `JobName` 回查 `public.migration_process` 裡對應的游標。

`OrderTransferHandler` 查 MySQL `regular_order` 時會限定 `rgo_shop_id=123`，再用 Transfer 的 `rgo_pk > 1200` 或 Validate 的 `rgo_pk > 500` 查下一批，按 `rgo_pk` 排序並套用 `BatchSize`。主鍵可能跳號。想確認成功處理的筆數，RD 查的是 `processed_count` 和 `validated_count`。

<!-- endtab -->

<!-- tab 中斷後怎麼續跑 -->

<div class="rma-hero"><h2>搬到一半停了，Manage 怎麼安排續跑？</h2></div>

<div class="rma-diagram" role="img" aria-label="一般 Resume 由 Manage 從 PostgreSQL 進度表挑第一個未 Validated 的 Stage，依狀態等待、派 Transfer 或派 Validate。ValidationFailed 交由 RD 判斷後續操作。">

{% mermaid %}
flowchart TD
  A["Manage 收到一般 Resume<br>讀 migration_process，挑第一個未 Validated 的 Stage"]
  A --> B{"仍有未完成階段？"}
  B -->|"否"| Z["本輪完成"]
  B -->|"有"| C{"Running／Validating？"}
  C -->|"是"| W["等候執行中工作"]
  C -->|"否"| D{"ValidationFailed？"}
  D -->|"是"| H["停止派工<br>由 RD 判斷重驗或修復"]
  D -->|"否"| E{"Copied？"}
  E -->|"是"| V["Validate Job<br>用 validation_last_pk"]
  E -->|"Pending／Failed"| T["Transfer Job<br>用 last_pk"]
  classDef warning fill:#fff3cd,stroke:#d18b24,color:#5a3b10
  class W,H warning
{% endmermaid %}

</div>

### Order 搬到一半失敗，原本那一輪怎麼接著跑？

商店 `123` 搬到 `Order` 時中斷，前面的商品和會員已驗完。這時要接著搬這一輪剩下的訂閱，所以我在 NMQ v3 建立 `Resume` 的 Manage Task，沿用 `MigrationId` 和 `ShopId`。Manage 從 `public.migration_process` 讀到 `Shop`、`Product` 和 `Member` 已是 `Validated`，便從 `Failed` 的 `Order` 用保存的 `last_pk` 派 Transfer Task。

### Manage Job 收到 Resume 後，怎麼依 Stage 狀態派工？

搬移中斷、資料已搬完、驗證中斷，後續要做的事各不相同。Manage 用當前 Stage 的進度狀態判斷要續搬、驗證，還是等正在執行的工作。

| `public.migration_process.status` | 一般 `Resume` |
| --- | --- |
| `Pending`、`Failed` | 派 Transfer，沿保存的 `last_pk` 處理 |
| `Copied` | 派 Validate，沿保存的 `validation_last_pk` 處理 |
| `Running`、`Validating` | Manage 暫停派工。RD 可用 `TaskId` 到 NMQ v3 查 Transfer 或 Validate Task 的執行情況 |
| `ValidationFailed` | 停在該 Stage，等待 RD 判斷 |
| 全部 `Validated` | 本輪到此結束 |

### RetryValidation 與 RepairValidation

商品可能只是暫時讀取失敗，也可能是 PostgreSQL 的資料真的需要修正。系統提供兩種操作，讓 RD 決定是否要改寫業務資料。`RetryValidation` 重讀資料做比對，`RepairValidation` 重寫目標商品後再比對。兩種操作都要指定 `public.migration_process` 裡第一個還未 `Validated` 的 `Stage`，而且該階段目前要是 `ValidationFailed`。

| RD 的操作 | Manage 派送 |
| --- | --- |
| `Resume` | 停在 `ValidationFailed`，留給 RD 查差異 |
| `RetryValidation` | 派 `ValidateShopRegularDataBatchJob`，從 `validation_last_pk` 唯讀重驗 |
| `RepairValidation` | 從 `validation_last_pk` 派 `TransferShopRegularDataBatchJob` 的修復模式，由 `ProductTransferHandler` 執行 |

決定重驗或修復前，RD 先查 `public.migration_process.last_error` 和 Validate Job 的差異日誌，確認比對時是否讀取失敗，或是哪個欄位出現差異。

<!-- endtab -->

<!-- tab 重跑與商品修復 -->

<div class="rma-hero"><h2>訂閱搬到一半中斷、商品驗證沒過，該重跑還是修復？</h2></div>

<div class="rma-diagram" role="img" aria-label="比較目標 Upsert 完成但進度未保存，以及進度已保存但 NMQ 續批未確認的兩個中斷點。前者同批重跑，後者沿新游標補派。">

{% mermaid %}
flowchart TD
  A["OrderTransferHandler 已 Upsert PostgreSQL 業務表"] --> C{"migration_process.last_pk 已更新？"}
  C -->|"進度尚未保存"| X["舊 last_pk<br>沿原游標重跑同一批"]
  C -->|"進度已保存"| Y{"NMQ 回有效 TaskId？"}
  Y -->|"有"| Z["下一批已派送"]
  Y -->|"尚未確認"| B["新 last_pk<br>待續派時用新游標；若已 Running 則等待"]
  X --> P["依主鍵重跑 Upsert<br>進度表比對原游標與狀態才累計"]
  classDef waiting fill:#fff3cd,stroke:#d18b24,color:#5a3b10
  class X,B waiting
{% endmermaid %}

</div>

### 訂閱已寫入 PostgreSQL，游標還沒存就中斷了怎麼辦？

PostgreSQL 的業務資料和搬移進度分開保存，Worker 可能在兩次寫入之間中斷。以 `Order` 為例，`OrderTransferHandler` 已提交 PostgreSQL 的 `regular_order`、`regular_order_detail` 和 `regular_order_map`，但進度表仍是**舊 `last_pk`**。如果這批能續跑，Transfer Job 就從舊游標重讀同一批 MySQL 訂閱，並依目標表主鍵 Upsert。

### 游標存好了，但沒收到下一批的 NMQ TaskId，怎麼續跑？

游標已寫入進度表，但 Transfer Job 沒收到 NMQ v3 回傳的有效 `TaskId`，當下還無法確認下一批是否已排入。舊 Transfer Task 重試時，`TransferShopRegularDataBatchJob` 會拿 Task 的 `LastPk` 跟 `public.migration_process.last_pk` 比對。確認這批已提交後，就沿**新 `last_pk`**補派 Transfer Task。若該 Stage 已是 `Running`，就讓執行中的任務繼續。

### Order 中斷後，RD 要等原 Task 重試，還是交給 Manage 續跑？

恢復同一輪時，要先確認原 Task 是否還會重試，再決定要不要交給 Manage 續跑。以商店 `123` 的 `Order` 為例，RD 先用 `TaskId` 查 NMQ v3 的任務狀態。進度表也會限制何時可累計筆數。Transfer 要符合原 `last_pk` 與 `Running`，Validate 要符合原 `validation_last_pk` 與 `Validating`。

### Product 驗證沒過，要重驗還是重寫 PostgreSQL？

商品驗證失敗後，RD 要先分辨是服務暫時讀不到、資料已另行修正，還是目標商品有差異且可以覆寫。先查 `public.migration_process.last_error` 和 Validate Job 的差異日誌，再依下表選擇重驗或修復。

| 看到的情況 | RD 接著核對或選擇 |
| --- | --- |
| SCM、DB 或網路錯誤 | 確認服務恢復，再選 `RetryValidation` |
| Product 的目標資料缺漏或有欄位差異 | 先確認來源與轉換結果，且目標可安全覆寫，再選 `RepairValidation` |
| 已人工修正資料 | 用 `RetryValidation` 驗收 |
| 來源異常、轉換程式有問題，或目標已由 V2 更新 | 先確認正確資料或交接責任，再決定重驗或重寫 |

#### RetryValidation 由 Validate Job 重讀並比對商品

如果只需要重新確認這批商品是否一致，重驗會保留目標業務資料。`ValidateShopRegularDataBatchJob` 呼叫 `ProductTransferHandler.ValidateAsync`，依 `public.migration_process.validation_last_pk` 讀取 MySQL 的 `regular_product`。Handler 用來源商品資料和 SCM 銷售期間算出預期值，再和 PostgreSQL 的 `regular_product` 比對。

#### RepairValidation 由 Transfer Job 重寫商品並接回驗證

如果目標商品需要覆寫，同一批的寫入與驗證要使用同一份轉換結果。Manage 依 `public.migration_process.validation_last_pk` 建立 NMQ v3 的 Transfer Task。`TransferShopRegularDataBatchJob` 呼叫 `ProductTransferHandler.RepairValidationAsync`，讀取 MySQL 的 `regular_product` 和 SCM 銷售期間，Upsert 到 PostgreSQL 的 `regular_product`，再用該批的轉換結果比對寫入值。

| Product 修復結果 | Transfer Job 如何寫進度與交接 |
| --- | --- |
| 有資料且比對通過 | Transfer Job 保存 `public.migration_process.validation_last_pk` 與 `validated_count`，將狀態改成 `Copied`，並在 `ValidationRepaired` 階段建立 NMQ v3 的 Manage Task。Manage 讀到 `Copied` 後，從新的驗證游標派 Validate Task |
| 來源這批 0 筆 | 寫 `Validated`，建立 Manage Task，由 Manage 檢查下一 Stage |
| 修復後仍有差異 | 寫 `ValidationFailed` 與 `last_error`，留給 RD 查明 |

`RepairValidation` 從 `public.migration_process.validation_last_pk` 接續驗證。下次需要續搬時，Transfer Job 仍從 `last_pk` 記錄的上次搬移位置往下讀。

<!-- endtab -->

<!-- tab 舊資料又改了 -->

<div class="rma-hero"><h2>第一輪驗完後，怎麼用新 MigrationId 補同步？</h2></div>

<div class="rma-diagram" role="img" aria-label="第一輪游標走完後 MySQL 仍可變更。第二輪使用相同 ShopId 與新 MigrationId 建立獨立進度，從頭讀取、Upsert 並驗證。">

{% mermaid %}
flowchart TD
  A["第一輪完成<br>舊游標已到來源尾端"] --> B["MySQL 又有新增或更新"]
  B --> C["RD 在 NMQ v3 建立 Manage Task<br>相同 ShopId、新 MigrationId"]
  C --> D["Manage 建立 migration_process 新進度列"]
  D --> E["Transfer Handler 從 MySQL 起點重讀<br>依主鍵 Upsert PostgreSQL"]
  E --> F["Validate Job 重新驗證本輪"]
{% endmermaid %}

</div>

### 第一次 migration 完成後，發現舊資料改動了怎麼辦？

商店 `123` 第一輪驗完後，我發現舊 MySQL 裡訂閱的收件地址改了，PostgreSQL 還留著第一輪搬過去的地址。第一輪的游標早就跨過這筆訂閱。要讓 Transfer 把新地址搬過去，得為同一家店開新一輪，重新讀到這個主鍵。

系統用 `MigrationId` 區分每輪進度。我在 NMQ v3 建立第二輪 Manage Task，沿用 `ShopId=123`，換新的 `MigrationId`。Manage 在 PostgreSQL 的 `public.migration_process` 建立新進度。`OrderTransferHandler` 從 MySQL 的 `regular_order` 起點讀取，讀到 `rgo_pk=300` 時，就更新 PostgreSQL 同一筆訂閱的收件地址。Validate Job 再核對本輪搬過去的資料。

| 舊 MySQL 重新讀到的資料 | 新 PostgreSQL 的結果 |
| --- | --- |
| `regular_order.rgo_pk=300` 的收件地址已變更 | 更新 `regular_order` 同一主鍵的收件地址 |
| `regular_order.rgo_pk=500` 的訂閱多一期 | Upsert `regular_order`、`regular_order_detail` 和 `regular_order_map`，補入新增明細 |
| `regular_order.rgo_pk=1001` 是新訂閱 | 插入 PostgreSQL `regular_order` 的新主鍵，處理明細與對應列 |
| `regular_product` 的商品 `100` 仍在來源 | `ProductTransferHandler` Upsert PostgreSQL `regular_product` 的同一主鍵 |

### TargetProvider

Shop 要分批搬移，續批或驗證時都需要知道這一輪選的是哪個定期購服務提供者。Manage 建立進度列時，從任務或 Worker 設定選出 `TargetProvider`，保存到 `public.migration_process.stage_options`。`ShopTransferHandler` 讀取 MySQL 的 `shopinfo`，用選定的值寫入 PostgreSQL 的 `shop_info.spi_regular_provider`。

| 進度列情況 | 這次 Provider 怎麼取 |
| --- | --- |
| 新 Shop 進度，有指定 `TargetProvider` | 保存指定值 |
| 新 Shop 進度，任務未指定 `TargetProvider` | Manage 讀取 Worker 的 `TargetProvider` 設定。Worker 未設定時，使用預設值 `GameBall` |
| 同一輪，Shop 列已有 Provider | 續批與驗證使用保存值。指定成不同值時回報參數錯誤 |
| Shop 列的 `stage_options` 是空物件 | 使用執行當時的設定。續跑前核對它和原本搬移目的是否一致 |

### 切換建議：V2 接手前，最後一次補同步要排在什麼時候？

<div class="rma-note">第一輪驗完到 V2 接手之間，舊 MySQL 還可能收到更新。安排最後一次補同步時，先確認舊 MySQL 的停寫時間和 V2 接手時間，讓最後一輪讀到停寫前的更新。</div>

<!-- endtab -->

<!-- tab 改進提案：來源刪除 -->

<div class="rma-hero"><h2>改進提案 : 切換前來源資料庫資料刪除!?</h2></div>

<div class="rma-diagram" role="img" aria-label="改進提案的背景。切換前 MySQL 刪掉 regular_order 的主鍵 200，第二輪只把從 MySQL 讀到的 100 和 300 寫入 PostgreSQL，目標仍有 200。">

{% mermaid %}
flowchart TD
  A["切換前兩邊 regular_order 都有<br>rgo_pk 100、200、300"] --> B["MySQL 刪除 regular_order 的 PK 200"]
  B --> C["OrderTransferHandler 第二輪讀到 100、300"]
  C --> D["Upsert 到 PostgreSQL regular_order"]
  D --> E["目標仍有 PK 100、200、300"]
  E --> F["PK 200 是目標獨有"]
  style F fill:#fff3cd,stroke:#d18b24,color:#5a3b10
{% endmermaid %}

</div>

### 切換前 MySQL 刪了一筆訂閱，為什麼 PostgreSQL 還查得到？

補同步會把 MySQL 這一輪讀到的資料寫進 PostgreSQL。若來源在切換前刪了資料，下一輪能讀到的是仍留在 MySQL 的紀錄。假設商店 `123` 刪掉 `regular_order.rgo_pk=200` 後再補同步，`OrderTransferHandler` 這輪只會 Upsert 讀到的訂閱，PostgreSQL 的 `200` 會留在原位。

### 改進提案：切換前怎麼找出只在 PostgreSQL 的資料？

只在 PostgreSQL 找得到的訂閱，可能是舊端刪除後留在目標，也可能是 V2 新建的資料。提案把找差異和決定如何處置分開，先查明每一列的由來，才能判斷它是否應該保留。

建議在切換前，由資料負責人確認商店、資料範圍和 MySQL 停寫時間，再比對兩邊的完整主鍵清單，列出只在 PostgreSQL 的候選資料。

針對候選訂閱，資料負責人核對 `regular_order` 與 `regular_order_detail`、`regular_order_map` 的關聯，再決定該筆資料要刪除、停用或保留。

| 目標獨有的資料 | 處置前確認 |
| --- | --- |
| 商品、會員、訂閱 | 來源是否真的刪除，或目標是切換後建立 |
| `regular_order_detail`、`regular_order_map` | 依 `regular_order.rgo_pk` 追訂閱關聯，主檔、明細與對應列分開核對 |
| `UpdateHistory`、`CreateRegularLog` 的紀錄 | 核對保留期限和資料用途 |

<!-- endtab -->

<!-- tab 庫存通知 -->

<div class="rma-hero"><h2>到了 V2，庫存通知怎麼發？</h2></div>

<div class="rma-diagram" role="img" aria-label="RegularOrderStockNotifyJob 將 StockNotify 寫入 PostgreSQL 的 notify_queue。RegularNotifyQueueRetryJob 取出待發或可重試的通知，驗證 Version 2 JSON 後呼叫 SCM。">

{% mermaid %}
flowchart TD
  L["RegularOrderStockNotifyJob"] -->|"建立 StockNotify，寫 Version 2 JSON"| W["PostgreSQL notify_queue.nq_content"]
  W -->|"待發或符合重試條件"| R["RegularNotifyQueueRetryJob<br>按 nq_pk 讀取，檢查 Version 2"]
  R -->|"內容有效"| Q["SCM SendEstimatedQtyNotifyAsync<br>商店預估庫存通知"]
  R -->|"內容格式不符"| F["此筆通知處理失敗"]
  classDef failure fill:#fde8eb,stroke:#c45059,color:#5e1f26
  class F failure
{% endmermaid %}

</div>

### RegularOrderStockNotifyJob

庫存通知從建立到發出，中間有一段待發時間。V2 把這兩件事分給不同 Job，用 PostgreSQL 的 `notify_queue` 保存待處理的內容。`RegularOrderStockNotifyJob` 負責建立 `StockNotify`，將 Version 2 JSON 寫入 `nq_content`。以 `nq_pk=12001` 為例，`nq_ref_shop=2` 指向收通知的商店，`nq_type=StockNotify` 是通知種類。

### RegularNotifyQueueRetryJob

第一次待發和符合條件的失敗通知，都交給同一支 Job 處理。`RegularNotifyQueueRetryJob` 會取待發紀錄，例如 `nq_pk=12001` 的 `nq_send_status=0`、`nq_sended_count=0`，也會取符合重試條件的失敗紀錄。Job 按 `nq_pk` 讀取 PostgreSQL `notify_queue.nq_content`，解析成 `StockNotifyQueueEntity`，檢查 `SchemaVersion=2`，且 `ProductItems` 和 `GiftItems` 都有陣列、合計至少一筆。

`RegularNotifyQueueRetryJob` 讀到符合格式的內容，就帶上 `nq_ref_shop`、`ProductItems` 和 `GiftItems`，呼叫 SCM 的 `SendEstimatedQtyNotifyAsync`，交由 SCM 發送商店的預估庫存通知。Job 從現役 `notify_queue` 取件，`notify_queue_bak` 留作封存。

### 庫存通知只有商品清單，為什麼送不出去？

通知內容要讓收件的 Job 能分辨商品和贈品，所以 Version 2 JSON 分開保存兩份清單。若 `notify_queue.nq_content` 只有商品陣列，`RegularNotifyQueueRetryJob` 就無法按照 Version 2 的結構解析。

```json
[
  { "Cycle": 1, "SalePageId": 456, "Qty": 2 }
]
```

`RegularOrderStockNotifyJob` 寫入的 Version 2 JSON 帶有版本號，沒有贈品時以空的 `GiftItems` 陣列表示。

```json
{
  "SchemaVersion": 2,
  "ProductItems": [
    { "Cycle": 1, "SalePageId": 456, "Qty": 2 }
  ],
  "GiftItems": []
}
```

### 同事問「搬完了嗎？」該查遷移進度還是庫存通知？

同事問我：「搬完了嗎？」如果他在等資料切換，要查遷移進度。如果他在等商店收到庫存通知，要查通知的發送狀態。這兩條流程各自保存結果。

「遷移要查 PostgreSQL `public.migration_process`。同一組 `MigrationId` 和 `ShopId` 的 Stage 全部 `Validated`，這一輪才完成。要查庫存通知有沒有發送，去 PostgreSQL `notify_queue` 找 `nq_pk=12001` 的 `nq_send_status`。」

<!-- endtab -->

<!-- tab 商品銷售期間 -->

<div class="rma-hero"><h2>V2 的商品銷售期間從哪裡來？</h2></div>

<div class="rma-diagram" role="img" aria-label="ProductTransferHandler 用 MySQL 的 regular_product.rpd_page_id 向 SCM 取得銷售起訖時間，轉換後寫入 PostgreSQL 商品表的銷售與方案期間。">

{% mermaid %}
flowchart TD
  P["MySQL regular_product.rpd_page_id"] -->|"商品 ID"| H["ProductTransferHandler"]
  H -->|"查銷售期間"| S["SCM 商品銷售期間"]
  S -->|"回傳開始和結束時間"| H
  H -->|"轉換至分鐘"| G["PostgreSQL regular_product<br>銷售與方案期間"]
{% endmermaid %}

</div>

### ProductTransferHandler 將 SCM 銷售期間寫入 PostgreSQL regular_product

V2 的商品資料要保留銷售期間，也要填方案生效期間。搬商品時，這兩組日期使用 SCM 回傳的銷售時間。`ProductTransferHandler` 用 MySQL 的 `regular_product.rpd_page_id` 向 SCM 查 `SellingStartDateTime` 和 `SellingEndDateTime`。取得有效期間後，Handler 將時間截到分鐘，再寫入 PostgreSQL `regular_product` 的銷售期間 `rpd_sale_date_begin`、`rpd_sale_date_end`，以及方案期間 `rpd_plan_date_begin`、`rpd_plan_date_end`。

| SCM 查詢結果 | `ProductTransferHandler` 的處理 |
| --- | --- |
| 有有效銷售期間 | PostgreSQL 的銷售與方案期間使用 SCM 回傳值，`rpd_status` 沿用 MySQL `regular_product` |
| SCM 明確查無商品 | `HasCurrentSales = false`。`rpd_status` 沿用 MySQL。更新既有商品時，銷售與方案期間沿用 PostgreSQL 既有日期 |
| 批次回應缺該商品結果，或時間無效 | `ProductTransferHandler` 回報失敗 |

### 商品搬完後 SCM 改了日期，ProductTransferHandler 驗證時會用哪個值？

搬移和驗證可能在不同時間執行。一般驗證時，`ProductTransferHandler` 會重新向 SCM 讀取銷售期間，所以 SCM 若在中間改過日期，驗證預期值也會變。`RepairValidation` 則在同一個批次裡用同一次 SCM 查詢完成 Upsert 和比對。

<!-- endtab -->

{% endtabs %}
