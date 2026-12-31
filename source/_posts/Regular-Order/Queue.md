---
title: 定期購通知 Queue 設計
date: 2026-10-08 11:42:00
categories: Regular-Order
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/regular-purchase.png
cover: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/regular-purchase.png
toc:
toc_number:
comments:
tags:
---

{% tabs regular-notify-queue %}

<!-- tab 全貌與對象 -->
<style>
.rqa{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI","Noto Sans TC",sans-serif;color:#1a1a2e;background:#f0f2f5;padding:24px;border-radius:12px;font-size:16px;line-height:1.8;overflow:hidden}
.rqa *{box-sizing:border-box}
#article-container .rqa h2{font-size:23px;color:#1a1a2e;margin:0 0 18px;padding:0 0 9px;border-bottom:2px solid #bd93f9}
#article-container .rqa h3{font-size:18px;color:#16213e;margin:30px 0 12px;padding:0}
#article-container .rqa p{color:#364153;line-height:1.85;margin:14px 0}
#article-container .rqa code{font-family:Consolas,monospace;background:#e9e8f8;color:#7048e8;padding:1px 4px;border-radius:3px;overflow-wrap:anywhere}
#article-container .rqa strong{color:#1a1a2e}
.rqa-lead{font-size:18px;font-weight:650;color:#16213e;border-left:4px solid #bd93f9;padding:8px 0 8px 14px}
.rqa-figure{background:#fff;border:1px solid #dce3ed;border-radius:10px;padding:14px;margin:16px 0 22px;overflow-x:auto}
.rqa-figure .mermaid{min-width:0}
.rqa-figure .mermaid svg{max-width:100%;height:auto}
.rqa-proposal svg{display:block;margin:0 auto}
.rqa-caption{font-size:14px;color:#627085;margin:7px 0 20px}
.rqa-table-wrap{overflow-x:auto;margin:18px 0 24px}
#article-container .rqa table{width:100%;border-collapse:collapse;background:#fff;font-size:14px;margin:0}
#article-container .rqa table th{background:#e9e8f8;color:#373357;font-weight:700;text-align:left;padding:11px 13px;border:0;border-bottom:2px solid #c7b9f4}
#article-container .rqa table td{background:#fff;color:#364153;padding:11px 13px;border:0;border-bottom:1px solid #e7ebf1;vertical-align:top;line-height:1.65}
#article-container .rqa table tr:last-child td{border-bottom:0}
.rqa-lanes{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px;margin:18px 0}
.rqa-lane{background:#fff;border-top:3px solid #4dabf7;border-bottom:1px solid #dce3ed;padding:15px 16px}
.rqa-lane.shop{border-top-color:#20c997}
.rqa-lane strong{display:block;margin-bottom:3px}
.rqa-split{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px;margin:18px 0}
.rqa-split>div{background:#fff;border-left:3px solid #bd93f9;padding:12px 14px}
.rqa-split strong{display:block}
.rqa-note{border-left:4px solid #ff922b;background:#fff9ec;padding:12px 15px;margin:18px 0;color:#4a5568}
.rqa-note.blue{border-left-color:#4dabf7;background:#eff7ff}
.rqa-note.red{border-left-color:#ff5555;background:#fff2f2}
#article-container .rqa ul{margin:12px 0 18px;padding-left:24px}
#article-container .rqa li{margin:8px 0;color:#364153}
@media(max-width:760px){.rqa{padding:15px 10px}.rqa-lanes,.rqa-split{grid-template-columns:1fr}.rqa-figure{padding:6px}.rqa-figure::before,.rqa-table-wrap::before{content:"左右滑動查看完整內容 →";display:block;color:#627085;font-size:12px;margin:0 0 8px}.rqa-figure svg{width:620px!important;max-width:none!important}.rqa-figure.rqa-proposal::before{content:none}.rqa-figure.rqa-proposal svg{width:auto!important;max-width:100%!important}.rqa-table-wrap table{min-width:580px}}
</style>
<div class="rqa">
<h2>定期購通知 Queue：商店與消費者的通知路徑</h2>
<div class="rqa-figure" role="img" aria-label="定期購通知架構：三支排程 Job 建立商店及消費者通知，由共通 Retry Job 首送和重試；終止通知 Job 自行發送；Archive Job 將符合條件的舊通知搬到 notify_queue_bak。">
{% mermaid %}
flowchart TD
  C["通知排程"] --> N["NMQ Task"]
  E["Regular Purchase API<br/>終止事件"] --> N
  subgraph W["Regular Purchase V2 Worker"]
    P["Stock / Create / Failed Notify Job<br/>建立排程通知"]
    R["RegularNotifyQueueRetryJob<br/>首送與重試"]
    U["RegularOrderUnsubscribeNotifyJob<br/>建立並發送終止通知"]
    A["RegularNotifyQueueArchiveJob<br/>歸檔舊通知"]
  end
  N --> P
  N --> R
  N --> U
  N --> A
  D[("PostgreSQL<br/>regular_order / regular_product<br/>shop_info / member_info")] -->|查詢通知對象與內容| P
  P -->|寫入 status 0| Q[("PostgreSQL<br/>notify_queue")]
  U -->|建立或沿用| Q
  Q -->|五種排程通知| R
  Q -->|符合歸檔條件| A
  A -->|備份並刪除主表列| B[("notify_queue_bak")]
  R -->|StockNotify| S1["SCM API<br/>EstimatedQtyNotify"]
  R -->|四種訂單通知| S2["SCM API<br/>RegularOrder/Notify"]
  U -->|UnsubscribeNotify| S2
  S1 --> M["商店<br/>庫存預估通知"]
  S2 --> V["消費者<br/>訂單與終止通知"]
{% endmermaid %}
</div>
<h3>三支排程 Job 建立商店與消費者通知</h3>
<p class="rqa-lead">定期購通知系統中，商店需要知道未來三週要備多少貨，商店想通知消費者建單、付款與終止的情況如何。</p>
<p>排程先把備貨預估、建單前提醒和建單失敗通知存進 Queue。發送 Job 接手待發紀錄，SCM 呼叫失敗時也能從 Queue 找回符合重試條件的通知。</p>
<ul>
<li><code>RegularOrderStockNotifyJob</code> 查 PostgreSQL <code>regular_order</code>、<code>regular_product</code> 與 <code>shop_info</code>，依商店彙整未來三週的商品與贈品預計出貨量，將 <code>StockNotify</code> 寫入 <code>notify_queue</code>。</li>
<li><code>RegularCreateOrderNotifyJob</code> 查 <code>regular_order</code>、<code>shop_info</code> 與 <code>member_info</code>，依配送日距執行日三天的訂單付款方式建立建單前通知，寫入 <code>notify_queue</code>。</li>
<li><code>RegularOrderFailedNotifyJob</code> 查 <code>regular_order</code>、<code>shop_info</code> 與 <code>member_info</code>，為配送日距執行日一天且有建單錯誤碼的訂單建立失敗通知，寫入 <code>notify_queue</code>。</li>
</ul>
<h3>商店與消費者通知的 SCM 入口</h3>
<p>商店的備貨通知帶商品與贈品的預估量，消費者的訂單通知帶會員與訂單資訊。Worker 依通知用途呼叫對應的 SCM API。</p>
<div class="rqa-lanes">
<div class="rqa-lane shop"><strong>商店：備貨消息</strong><code>RegularNotifyQueueRetryJob</code> 將 <code>StockNotify</code> 的商品與贈品預估量送到 SCM <code>EstimatedQtyNotify</code>。</div>
<div class="rqa-lane"><strong>消費者：訂單消息</strong>共通 Retry Job 將建單前與失敗通知送到 SCM <code>RegularOrder/Notify</code>；終止通知由 <code>RegularOrderUnsubscribeNotifyJob</code> 送到同一 API。</div>
</div>
<h3>RegularNotifyQueueRetryJob：排程通知首送與重試</h3>
<p>新通知和發送失敗的通知由同一支 Job 接手。<code>RegularNotifyQueueRetryJob</code> 從 <code>notify_queue</code> 讀取狀態 <code>0</code> 的新通知首送，也挑選符合條件的失敗通知重試。</p>
<h3>RegularOrderUnsubscribeNotifyJob：終止通知</h3>
<p>訂單終止時，發送由終止事件觸發。Regular Purchase API 為該事件建立 NMQ Task。<code>RegularOrderUnsubscribeNotifyJob</code> 依商店 ID、訂單 ID 與通知類型查詢 <code>notify_queue</code>，建立或沿用 <code>UnsubscribeNotify</code> 通知列，呼叫 SCM <code>RegularOrder/Notify</code>，再將發送結果寫回該列。SCM 回報失敗時，Job 拋出例外，由 NMQ 重試這筆 Task。</p>
<h3>NMQ Task 與 notify_queue 通知列</h3>
<p>排查「排程跑完了，這筆通知送了嗎」需要兩份紀錄。NMQ Task 記錄一次 Job 執行，PostgreSQL <code>notify_queue</code> 記錄單筆通知的內容與發送進度。三支建立通知的 Job 完成後，新列的 <code>nq_send_status</code> 仍是待發的 <code>0</code>。要追 SCM 呼叫結果，可用 <code>nq_pk</code> 找通知列，查看發送狀態、次數和時間。</p>
<div class="rqa-table-wrap"><table><thead><tr><th>要追什麼</th><th>NMQ Task</th><th><code>notify_queue</code></th></tr></thead><tbody>
<tr><td>工作單位</td><td>一次指定 Job 的執行</td><td>一筆以 <code>nq_pk</code> 識別的通知</td></tr>
<tr><td>再次處理</td><td>NMQ 重試失敗的終止通知 Task</td><td><code>RegularNotifyQueueRetryJob</code> 再挑符合條件的排程通知列</td></tr>
<tr><td>查詢重點</td><td>指定 Job 的 Task 是否執行或失敗</td><td><code>nq_type</code>、<code>nq_send_status</code>、<code>nq_sended_count</code>、<code>nq_send_time</code></td></tr>
</tbody></table></div>
<div class="rqa-note blue">本文依目前可取得的 V2 Worker 程式說明；各市場部署版本尚未核對。跨 Pod 鎖、逐筆領取與 SCM 固定識別碼屬於「改進提案」分頁。</div>
</div>
<!-- endtab -->

<!-- tab 建立與防重 -->
<div class="rqa">
<h2>通知建立與 notify_queue 查重</h2>
<div class="rqa-figure" role="img" aria-label="通知建立與查重：三支排程通知 Job 查到既有列便略過，終止通知 Job 查到既有列則沿用；查不到時都在 notify_queue 新增狀態零的通知列。">
{% mermaid %}
flowchart TD
  P["三支排程通知 Job"] --> K{"notify_queue<br/>已有同條件列？"}
  U["終止通知 Job"] --> K
  K -->|排程通知已有列| X["建立 Job 略過建列"]
  K -->|終止通知已有列| Y["終止 Job 沿用舊列"]
  K -->|沒有| I["建立 Job 寫入 status 0"]
{% endmermaid %}
</div>
<h3>四支通知 Job 的查重欄位</h3>
<p>同一批資料重新執行時，通知 Job 會先在 <code>notify_queue</code> 查同一商店或訂單的通知。排程通知查到既有列就略過新增，終止通知則沿用既有列，以便接續之前的發送狀態。</p>
<ul>
<li><code>RegularOrderStockNotifyJob</code>：建立 <code>StockNotify</code> 前，用 <code>notify_queue.nq_ref_shop</code>（商店 ID）加 <code>nq_type</code> 查重。</li>
<li><code>RegularCreateOrderNotifyJob</code>：建立 <code>CreditCardOrderNotify</code> 或 <code>CashOnDeliveryOrderNotify</code> 前，用 <code>nq_ref_order</code>（定期購訂單 ID）加 <code>nq_type</code> 查重。</li>
<li><code>RegularOrderFailedNotifyJob</code>：建立 <code>CreditCardFailedNotify</code> 或 <code>CreateFailedNotify</code> 前，也用 <code>nq_ref_order</code> 加 <code>nq_type</code> 查重。</li>
<li><code>RegularOrderUnsubscribeNotifyJob</code>：建立或沿用 <code>UnsubscribeNotify</code> 時，用 <code>nq_ref_shop</code>、<code>nq_ref_order</code> 與 <code>nq_type</code> 查重。</li>
</ul>
<h3>StockNotify 查重未包含業務週期</h3>
<p>同一商店開始準備下一期庫存時，上一期的通知列可能仍在主表。<code>RegularOrderStockNotifyJob</code> 以商店 ID 與通知類型查 <code>notify_queue</code>，因此舊列也可能擋下新一期的 <code>StockNotify</code>。</p>
<h3>RegularNotifyQueueArchiveJob 歸檔舊通知</h3>
<p>舊的排程通知處理完後，系統把紀錄移到備份表，待發或仍可重試的通知留在主表。<code>RegularNotifyQueueArchiveJob</code> 以執行當下 UTC+8 的當日零點作為截止時間。非終止通知的 <code>nq_create_time</code> 早於截止時間，且發送成功或嘗試達上限時，Job 會將該列從 <code>notify_queue</code> 備份到 <code>notify_queue_bak</code>，再刪除主表列。<code>UnsubscribeNotify</code> 留在主表，供終止事件查重。</p>
<h3>庫存通知歸檔後，補跑同一期 ExecuteDate</h3>
<p>假設週一的庫存通知已在週二歸檔。週三用週一的執行日期補跑，Job 會再掃描週一那批預計出貨資料。<code>RegularOrderStockNotifyJob</code> 用 <code>ExecuteDate</code> 選擇出貨資料，但查重仍只比對主表 <code>notify_queue</code> 的商店 ID 和通知類型。查不到原列時，Job 可能再次建立同一期通知。</p>
</div>
<!-- endtab -->

<!-- tab 首送與重試 -->
<div class="rqa">
<h2>RegularNotifyQueueRetryJob：首送與重試</h2>
<div class="rqa-figure" role="img" aria-label="共通 Retry Job 先從 notify_queue 選候選主鍵，再依主鍵重讀通知；狀態零首送，狀態二滿五分鐘後重試；SCM API 結果回寫通知列。">
{% mermaid %}
flowchart TD
  J["RegularNotifyQueueRetryJob"] --> Q[("notify_queue<br/>挑最多 100 個 nq_pk")]
  Q --> C["依 nq_pk 重讀通知列<br/>並重查商店 Provider"]
  C --> T{"類型、狀態、次數與時間<br/>仍符合條件？"}
  T -->|status 0<br/>未達上限| F["首次發送"]
  T -->|status 2<br/>滿五分鐘且未達上限| R["失敗重試"]
  T -->|不符條件| X["本輪略過"]
  F --> S["ScmApiService<br/>呼叫對應通知 API"]
  R --> S
  S -->|成功| OK["notify_queue<br/>status 1、次數加一"]
  S -->|失敗| NG["notify_queue<br/>status 2、次數加一<br/>記錄發送時間"]
  NG -->|後續 Retry Job 再查| Q
{% endmermaid %}
</div>
<h3>NotifyQueueRepository 選出候選通知</h3>
<p>候選名單產生後，通知的狀態仍可能改變。發送 Job 先取得一批通知主鍵，輪到每筆時再讀目前的發送狀態，符合條件才呼叫 SCM。<code>RegularNotifyQueueRetryJob</code> 呼叫 <code>NotifyQueueRepository.GetRetryCandidatesAsync</code>，從 PostgreSQL <code>notify_queue</code> 挑出最多 100 個候選 <code>nq_pk</code>，再依下列條件重讀與篩選通知。</p>
<div class="rqa-table-wrap"><table><thead><tr><th>檢查項目</th><th>現行條件</th><th>結果</th></tr></thead><tbody>
<tr><td>通知類型</td><td><code>StockNotify</code> 與四種建單／失敗通知</td><td><code>UnsubscribeNotify</code> 由自己的 Job 發送</td></tr>
<tr><td>商店</td><td><code>shop_info.spi_regular_provider = 'Nine1V2'</code></td><td>候選查詢與依主鍵重讀都只取該 Provider 的商店</td></tr>
<tr><td>狀態</td><td><code>nq_send_status = 0</code>；或 <code>= 2</code> 且 <code>nq_send_time</code> 距今至少五分鐘</td><td>狀態 <code>0</code> 首送；狀態 <code>2</code> 重試，空發送時間不入選</td></tr>
<tr><td>次數</td><td><code>nq_sended_count &lt; nq_send_limit</code></td><td>新通知的 <code>nq_send_limit</code> 設為 3，包含首次嘗試</td></tr>
<tr><td>批次</td><td>按 <code>nq_create_time, nq_pk</code> 排序，每輪最多 100 筆</td><td>其餘符合條件的通知由後續 Job 執行時再選取</td></tr>
</tbody></table></div>
<h3>GetRetryCandidatesAsync 依建立時間取件</h3>
<p>當合格通知超過一批的上限，Job 按建立時間由早到晚取件。<code>GetRetryCandidatesAsync</code> 依 <code>nq_create_time, nq_pk</code> 排序，建立時間相同時用通知主鍵決定順序。<code>notify_queue.nq_priority</code> 不參與排序。</p>
<h3>ScmApiService 的兩條通知 API</h3>
<p>備貨通知要把預估量交給商店，訂單通知要把訂單消息交給會員。<code>RegularNotifyQueueRetryJob</code> 依通知列的 <code>nq_type</code> 選擇 SCM API。</p>
<ul>
<li><code>StockNotify</code>：<code>ScmApiService.SendEstimatedQtyNotifyAsync</code> 透過 <code>EstimatedQtyClient</code> 呼叫 SCM <code>/v2/RegularOrder/EstimatedQtyNotify</code>，傳入商店 ID、商品與贈品預估量。</li>
<li>四種建單／失敗通知：<code>ScmApiService.SendRegularOrderNotifyAsync</code> 呼叫 SCM <code>/v2/RegularOrder/Notify</code>，傳入商店 ID、會員 ID、通知類型與訂單通知內容。</li>
</ul>
<h3>SCM 回應寫回 notify_queue</h3>
<p>下一輪發送需要知道這筆通知是否已成功、試過幾次，以及距上次嘗試多久。<code>RegularNotifyQueueRetryJob</code> 將每次發送結果存回原本的通知列。</p>
<ul>
<li>SCM API 回報成功：<code>RegularNotifyQueueRetryJob</code> 將 <code>notify_queue.nq_send_status</code> 寫成 <code>1</code>。</li>
<li>SCM API 回報失敗、呼叫例外或通知內容無效：Job 將 <code>nq_send_status</code> 寫成 <code>2</code>。</li>
</ul>
<p>兩種結果都會讓 <code>nq_sended_count</code> 加一並更新 <code>nq_send_time</code>。狀態 <code>1</code> 記錄 SCM API 本次回應成功；收件者的通知結果需查 SCM 下游紀錄。</p>
<h3>RegularOrderUnsubscribeNotifyJob 發送終止通知</h3>
<p>終止通知由 NMQ 重跑原 Task。<code>RegularOrderUnsubscribeNotifyJob</code> 從終止 Task 取得通知資料，在 <code>notify_queue</code> 建立或沿用 <code>UnsubscribeNotify</code> 列。既有列已成功或已達發送上限時，Job 會略過該列，其餘情況會呼叫 SCM <code>/v2/RegularOrder/Notify</code>。</p>
<ul>
<li>SCM 回報成功：Job 將該列的 <code>nq_send_status</code> 寫成 <code>1</code>。</li>
<li>SCM 回報失敗：Job 將 <code>nq_send_status</code> 寫成 <code>2</code> 並拋出例外，由 NMQ 重試 Task。</li>
</ul>
</div>
<!-- endtab -->

<!-- tab 重複與併發 -->
<div class="rqa">
<h2>重複發送：SCM 呼叫與 notify_queue 回寫</h2>
<div class="rqa-figure" role="img" aria-label="共通 Retry Job、PostgreSQL notify_queue 與 SCM API 的時序：SCM 接受後若回應遺失或 Queue 回寫中斷，後續 Retry Task 可能再送同一通知。">
{% mermaid %}
sequenceDiagram
  participant J as RegularNotifyQueueRetryJob
  participant Q as PostgreSQL notify_queue
  participant S as SCM API
  J->>Q: 依 nq_pk 重讀 status 0 或符合間隔的 2
  Q-->>J: 返回通知內容與嘗試次數
  J->>S: 呼叫對應通知 API
  alt SCM 回報成功且回寫完成
    S-->>J: Success
    J->>Q: 寫入 status 1、次數與時間
  else SCM 接受但回應遺失
    Note over J,S: Job 視呼叫失敗
    J->>Q: 寫入 status 2、次數與時間
  else SCM 回報後、Queue 回寫前中斷
    S-->>J: Success
    Note over J,Q: notify_queue 保留舊狀態
  end
  Note over J,S: 後續 Task 可能再次呼叫 SCM
{% endmermaid %}
</div>
<h3>SCM 已接受 StockNotify，Worker 未取得成功回應</h3>
<p>SCM 已接受備貨通知後，回應仍可能在傳回 Worker 的途中遺失。Worker 依收到的呼叫結果記錄發送狀態，因此同一筆通知可能再送一次。以 <code>StockNotify</code> 為例，<code>ScmApiService</code> 可能把這次 <code>EstimatedQtyNotify</code> 呼叫回報為失敗，<code>RegularNotifyQueueRetryJob</code> 便將 <code>notify_queue</code> 的通知列寫為 <code>status 2</code>。後續 Retry Task 可能依同一個 <code>nq_pk</code> 再次呼叫 SCM。</p>
<h3>SCM 已回報成功，Worker 在回寫前中斷</h3>
<p>下一輪會依資料庫裡的通知狀態決定是否發送。若 SCM <code>EstimatedQtyNotify</code> 已回報成功，Worker 卻在更新 <code>notify_queue</code> 前中斷，通知列會保留原狀態。後續 <code>RegularNotifyQueueRetryJob</code> Task 可能再次選到這筆 <code>nq_pk</code>，重新呼叫 SCM。</p>
<h3>兩個 Retry Task 同時讀到同一筆 notify_queue</h3>
<p>發送前重讀可以看見已寫回的狀態。如果兩個 Worker 都在回寫前讀取同一列，就可能各自發送。兩個 <code>RegularNotifyQueueRetryJob</code> Task 若從 <code>notify_queue</code> 讀到同一個 <code>nq_pk</code>，且狀態都是 <code>0</code>，兩個 Worker 可能各自呼叫一次 SCM。</p>
<h3>通知建立、發送與回寫的現行保護</h3>
<p>查同一期通知為何送了兩次，可以先判斷是同一事件建立了多筆通知，還是同一筆通知被多次發送。前者查建列條件，後者看 Worker 的發送與回寫紀錄。</p>
<div class="rqa-table-wrap"><table><thead><tr><th>重複發生在哪一站</th><th>現行保護</th><th>仍要處理的邊界</th></tr></thead><tbody>
<tr><td>建立同一業務事件</td><td>三支排程通知 Job 建立前，依商店或訂單與類型查 <code>notify_queue</code></td><td>查詢與新增之間可能競爭；舊列歸檔後，同一期補跑可能重建</td></tr>
<tr><td>SCM 接受後，本地回寫中斷</td><td><code>RegularNotifyQueueRetryJob</code> 在 SCM 呼叫後才回寫 <code>notify_queue</code> 的狀態與次數</td><td>需評估 SCM 能否用固定識別碼辨認同一事件的重送</td></tr>
<tr><td>兩個 Retry Task 重疊</td><td>每個 Task 發送前依 <code>nq_pk</code> 重讀 <code>notify_queue</code></td><td>需評估跨 Worker 的獨占領取或鎖</td></tr>
</tbody></table></div>
<h3>CronJob 的 Forbid 限制範圍</h3>
<div class="rqa-note red">排程端的 <code>concurrencyPolicy: Forbid</code> 限制同一 CronJob 的執行重疊。NMQ Worker 依 Task 處理 <code>notify_queue</code>，同一通知能否被多個 Worker 同時發送，取決於 Worker 如何領取該列。目前 <code>RegularNotifyQueueRetryJob</code> 在發送前重讀通知列。</div>
</div>
<!-- endtab -->

<!-- tab 改進提案 -->
<div class="rqa">
<h2>改進提案：同一期補跑與通知重送</h2>
<h3>現況：補跑可能重建通知，重試可能重送</h3>
<ul>
<li>補跑同一期時，<code>RegularOrderStockNotifyJob</code> 只查 <code>notify_queue</code>。原列已歸檔時，Job 可能再次建列。</li>
<li>兩個 <code>RegularNotifyQueueRetryJob</code> Task 可能同時讀到同一筆通知並各自發送。</li>
<li>SCM 接受通知後，Worker 若在回寫 <code>notify_queue</code> 前中斷，後續 Task 可能重送。</li>
</ul>
<h3>建立、領取與 SCM 接受通知的保護邊界</h3>
<div class="rqa-figure rqa-proposal" role="img" aria-label="改進提案：建列時以業務事件鍵防重，發送時由 Worker 原子領取 notify_queue，呼叫 SCM 時帶固定事件識別碼供下游去重。">
{% mermaid %}
flowchart TD
  E["通知建立 Job<br/>產生業務事件鍵"] --> K[("持久事件紀錄<br/>唯一約束")]
  K --> Q[("notify_queue<br/>保存事件鍵")]
  Q --> L["Retry Worker<br/>原子領取或跨 Pod 鎖"]
  L --> W["Retry Worker<br/>帶固定事件 ID 呼叫 SCM"]
  W --> S["SCM API<br/>依事件 ID 去重"]
  S --> U["Retry Worker<br/>回寫 notify_queue"]
{% endmermaid %}
</div>
<h3>同一期補跑：以業務事件鍵查重</h3>
<p>補跑同一期時要找得到舊事件，新增下一期時則要建立新事件。提案讓 <code>RegularOrderStockNotifyJob</code> 將商店 ID、通知類型與業務週期組成事件鍵，寫入有唯一約束的獨立事件紀錄，再將事件鍵存入 <code>notify_queue</code>。通知列歸檔後，補跑仍可查到同一期事件。<code>RegularCreateOrderNotifyJob</code> 與 <code>RegularOrderFailedNotifyJob</code> 可先用訂單 ID 與通知類型驗證事件鍵，確認是否還需要商店或週期才能區分不同事件。</p>
<h3>兩個 Retry Task 重疊：由 Worker 領取處理權</h3>
<p>不同 Pod 同時處理通知時，需要共同確認哪個 Worker 可以發送。<code>C# lock</code> 的範圍是單一程序。提案比較兩種跨 Worker 協調方式。</p>
<ul>
<li>逐筆領取：由資料庫以單一原子操作把 <code>notify_queue</code> 的通知列交給一個 Worker。</li>
<li>整批加鎖：同類通知的 Worker 共用跨 Pod 鎖，鎖定涵蓋查詢、SCM 呼叫和資料庫回寫。</li>
</ul>
<div class="rqa-table-wrap"><table><thead><tr><th>怎麼分配處理權</th><th>整批跨 Pod 鎖</th><th>資料庫逐筆原子領取</th></tr></thead><tbody>
<tr><td>鎖的範圍</td><td>同一通知類型的一批處理</td><td>單筆 <code>notify_queue</code></td></tr>
<tr><td>同時處理</td><td>同類型一次由一個 Worker 處理</td><td>多個 Worker 可各領不同通知</td></tr>
<tr><td>中斷時</td><td>核對鎖的逾時與釋放</td><td>核對領取租期與重新接手</td></tr>
</tbody></table></div>
<h3>SCM 已接受請求：以固定事件 ID 辨認重送</h3>
<p>SCM 要辨認回寫中斷後送來的同一通知，需要兩次請求帶相同的事件 ID。提案讓 <code>RegularNotifyQueueRetryJob</code> 呼叫 SCM 時帶固定事件 ID，由 SCM 比對新請求的 ID 與已接受事件的 ID。<code>nq_pk</code> 能識別同一列的重試。若歸檔後重新建列，同一事件取得新主鍵，仍需沿用原本的業務事件鍵。</p>
<h3>三項提案落地前的核對項目</h3>
<div class="rqa-table-wrap"><table><thead><tr><th>方案</th><th>對應風險</th><th>落地前要核對</th></tr></thead><tbody>
<tr><td>業務週期鍵＋唯一約束</td><td>重複建列與歸檔後補跑</td><td>用相同商店、通知類型與週期補跑，比對新算出的事件鍵和獨立紀錄的舊鍵。確認同一期取得相同鍵，下一期取得不同鍵，並確認舊列如何補值。</td></tr>
<tr><td>原子領取或跨 Pod 鎖</td><td>兩個 Retry Task 同時發送</td><td>讓兩個 Worker 同時處理同一筆 <code>nq_pk</code>，檢查 SCM 呼叫紀錄，確認同一租期或鎖定期間只有一個 Worker 發送，再檢查持有者中斷後的接手行為。</td></tr>
<tr><td>SCM 固定事件 ID 去重</td><td>SCM 已接受、本地回寫中斷</td><td>核對 SCM API 契約是否支援事件 ID 及保存期限。在有效期限內用相同事件 ID 重送，確認 SCM 只建立一筆通知結果。</td></tr>
</tbody></table></div>
</div>
<!-- endtab -->

{% endtabs %}
