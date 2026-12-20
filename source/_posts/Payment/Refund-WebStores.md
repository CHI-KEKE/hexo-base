---
title: 會員訂單明細 - 退款資訊
date: 2026-08-13 15:42:00
categories: Payment
top_img: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Refund/webstore-refund-landing.png
cover: https://raw.githubusercontent.com/CHI-KEKE/Payment/refs/heads/master/pics/Refund/webstore-refund-landing.png
toc: false
toc_number:
comments:
tags:
---

{% tabs 退費計算 %}

<!-- tab 全貌 -->
<style>
.srf{
  display:block;
  font-family:'Segoe UI',-apple-system,BlinkMacSystemFont,'PingFang TC','Microsoft JhengHei',sans-serif;
  background:
    radial-gradient(700px 400px at 90% -5%, rgba(255,182,72,.18), transparent 60%),
    radial-gradient(900px 500px at -5% 10%, rgba(124,108,247,.10), transparent 55%),
    #fbf9f4;
  color:#1f2430!important;
  line-height:1.75;
  border-radius:20px;
  padding:1px 0 28px;
  margin:0 0 20px;
  overflow:hidden;
  --ink:#1f2430; --sub:#5b6472; --card:#ffffff; --line:#ece7dc;
  --brand:#ff6b4a; --brand2:#ffb648; --teal:#12a594; --violet:#7c6cf7; --blue:#3b82f6; --danger:#e5484d;
  --shadow:0 10px 30px -12px rgba(31,36,48,.15);
}
.srf *{box-sizing:border-box;}
.srf a{color:var(--brand)!important;text-decoration:none;}
.srf a:hover{text-decoration:underline;}
.srf .srf-hero{padding:48px 6vw 34px;text-align:center;position:relative;overflow:hidden;}
.srf .srf-hero::before{content:"";position:absolute;inset:0;background:linear-gradient(180deg, rgba(255,182,72,.10), transparent 70%);pointer-events:none;}
.srf .srf-eyebrow{display:inline-block;font-size:.78rem;letter-spacing:.16em;color:var(--brand)!important;text-transform:uppercase;font-weight:700;margin-bottom:12px;background:rgba(255,107,74,.1);padding:6px 14px;border-radius:999px;}
.srf .srf-hero h1{font-size:1.7rem;margin:0 0 12px;color:var(--ink)!important;font-weight:800;}
.srf .srf-hero p{color:var(--sub)!important;max-width:700px;margin:0 auto;font-size:1rem;}
.srf .srf-badges{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-top:20px;}
.srf .srf-badge{background:var(--card);border:1px solid var(--line);padding:6px 14px;border-radius:999px;font-size:.8rem;color:var(--sub)!important;box-shadow:var(--shadow);}
.srf .srf-container{padding:0 5vw;}
.srf section{margin-bottom:44px;}
.srf .srf-section-head{display:flex;align-items:center;gap:12px;margin-bottom:18px;}
.srf .srf-section-head .srf-chip{flex:none;width:38px;height:38px;border-radius:11px;display:flex;align-items:center;justify-content:center;font-weight:800;background:linear-gradient(135deg,#1f2430,#485068);color:#fff!important;font-size:1rem;box-shadow:var(--shadow);}
.srf .srf-section-head.ok .srf-chip{background:linear-gradient(135deg,#12a594,#5ee6bf);}
.srf .srf-section-head.warn .srf-chip{background:linear-gradient(135deg,#ff6b4a,#ffb648);}
.srf .srf-section-head.purple .srf-chip{background:linear-gradient(135deg,#7c6cf7,#a78bfa);}
.srf .srf-section-head h2{margin:0;font-size:1.3rem;font-weight:800;color:var(--ink)!important;}
.srf h3{font-size:1.08rem;margin:26px 0 10px;color:var(--ink)!important;border-left:4px solid var(--brand);padding-left:10px;}
.srf p{color:var(--sub)!important;}
.srf .srf-card{background:var(--card);border:1px solid var(--line);border-radius:18px;box-shadow:var(--shadow);padding:18px 22px;margin:14px 0;}
.srf table{width:100%;border-collapse:separate;border-spacing:0;background:var(--card)!important;border:1px solid var(--line);border-radius:16px;overflow:hidden;margin:14px 0 22px;font-size:.88rem;box-shadow:var(--shadow);}
.srf thead th{background:#f3f0e8!important;color:var(--ink)!important;text-align:left;padding:13px 16px;font-weight:800;border-bottom:1px solid var(--line);}
.srf tbody td{padding:13px 16px;border-bottom:1px solid var(--line);color:#3b4150!important;vertical-align:top;background:var(--card)!important;}
.srf tbody tr:last-child td{border-bottom:none;}
.srf tbody tr:hover td{background:#fffaf2!important;}
.srf tbody td strong{color:var(--ink)!important;}
.srf tbody td code{color:#c2410c!important;}
.srf code{font-family:Consolas,'SFMono-Regular','Liberation Mono',Menlo,monospace;background:#f1eee6!important;color:#c2410c!important;padding:2px 7px;border-radius:6px;font-size:.88em;border:1px solid #e9e3d5;}
.srf pre.srf-pre{background:#1c1f2b!important;border:none;border-radius:16px;padding:20px 22px;overflow-x:auto;margin:16px 0;position:relative;color:#e9ecf7!important;font-size:.85rem!important;line-height:1.7!important;font-family:Consolas,'SFMono-Regular','Liberation Mono',Menlo,monospace!important;white-space:pre!important;box-shadow:var(--shadow);}
.srf pre.srf-pre::before{content:attr(data-lang);position:absolute;top:12px;right:16px;font-size:.65rem;letter-spacing:.08em;text-transform:uppercase;color:#8a92b2!important;font-family:'Segoe UI',sans-serif;}
.srf .kw{color:#ff9d6c!important;} .srf .str{color:#c3e88d!important;} .srf .cm{color:#6b7394!important;font-style:italic;} .srf .fn{color:#7fd0ff!important;} .srf .type{color:#ffd479!important;} .srf .num{color:#c3e88d!important;} .srf .op{color:#ff6b9d!important;}
.srf .srf-callout{border-radius:16px;padding:18px 22px;margin:18px 0;border:1px solid transparent;display:flex;gap:14px;}
.srf .srf-callout .srf-icon{font-size:1.3rem;flex:none;}
.srf .srf-callout.info{background:#eff6ff;border-color:#bfdbfe;}
.srf .srf-callout.warn{background:#fffbeb;border-color:#fde68a;}
.srf .srf-callout.danger{background:#fef2f2;border-color:#fecaca;}
.srf .srf-callout.ok{background:#ecfdf5;border-color:#a7f3d0;}
.srf .srf-callout p{margin:0;font-size:.92rem;color:#3b4150!important;}
.srf .srf-callout strong{color:var(--ink)!important;}
.srf .srf-file-path{font-family:Consolas,monospace;font-size:.76rem;color:var(--sub)!important;background:#f1eee6!important;display:inline-block;padding:3px 10px;border-radius:6px;margin:4px 0 12px;border:1px solid var(--line);}
.srf .srf-tag{display:inline-block;font-size:.72rem;font-weight:800;padding:3px 11px;border-radius:999px;letter-spacing:.02em;}
.srf .srf-tag.danger{background:#fee2e2!important;color:#b91c1c!important;}
.srf .srf-tag.ok{background:#dcfce7!important;color:#15803d!important;}
.srf .srf-tag.warn{background:#fef3c7!important;color:#b45309!important;}
.srf .srf-tag.info{background:#e0f2fe!important;color:#0369a1!important;}
.srf .srf-tag.purple{background:#ede9fe!important;color:#6d28d9!important;}
.srf .srf-summary-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin:18px 0;}
.srf .srf-summary-grid .srf-box{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:18px 20px;box-shadow:var(--shadow);border-top:4px solid var(--brand);position:relative;overflow:hidden;}
.srf .srf-summary-grid .srf-box.trait{border-top-color:var(--brand);}
.srf .srf-summary-grid .srf-box.risk{border-top-color:var(--brand2);}
.srf .srf-summary-grid .srf-box.fix{border-top-color:var(--teal);}
.srf .srf-summary-grid .srf-box h4{margin:0 0 8px;color:var(--ink)!important;font-size:.85rem;text-transform:uppercase;letter-spacing:.04em;}
.srf .srf-summary-grid .srf-box p{margin:0;font-size:.87rem;color:var(--sub)!important;}
@media (max-width:780px){.srf .srf-summary-grid{grid-template-columns:1fr;}}
.srf .srf-flow{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin:20px 0;}
.srf .srf-flow .srf-step{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:10px 16px;font-size:.85rem;font-weight:700;color:var(--ink)!important;box-shadow:var(--shadow);}
.srf .srf-flow .srf-step.cond{background:#fffbeb;border-color:#fde68a;color:#b45309!important;}
.srf .srf-flow .srf-arrow{color:var(--violet)!important;font-size:1.2rem;font-weight:900;}
.srf .srf-steps{display:flex;flex-direction:column;gap:14px;margin:16px 0 22px;}
.srf .srf-stepcard{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px 20px;position:relative;padding-left:60px;box-shadow:var(--shadow);}
.srf .srf-stepcard .srf-stepnum{position:absolute;left:16px;top:16px;width:30px;height:30px;border-radius:50%;background:linear-gradient(135deg,var(--brand),var(--brand2));color:#fff!important;font-weight:800;font-size:.9rem;display:flex;align-items:center;justify-content:center;}
.srf .srf-stepcard.cond .srf-stepnum{background:linear-gradient(135deg,#ffb454,#c97f2a);}
.srf .srf-stepcard .srf-step-title{font-weight:700;color:var(--ink)!important;font-size:1rem;margin-bottom:4px;display:flex;align-items:center;gap:8px;flex-wrap:wrap;}
.srf .srf-stepcard p{margin:6px 0;font-size:.9rem;color:var(--sub)!important;}
.srf .srf-checklist{list-style:none;padding:0;margin:16px 0;}
.srf .srf-checklist li{display:flex;gap:12px;align-items:flex-start;padding:10px 0;border-bottom:1px dashed var(--line);color:var(--sub)!important;}
.srf .srf-checklist li:last-child{border-bottom:none;}
.srf .srf-checklist li::before{content:"✓";flex:none;width:22px;height:22px;border-radius:7px;background:#dcfce7;color:#15803d!important;font-size:.75rem;display:flex;align-items:center;justify-content:center;margin-top:2px;font-weight:900;}
.srf .srf-evidence{border:1px solid var(--line);background:var(--card);border-radius:18px;box-shadow:var(--shadow);padding:18px 20px;margin:16px 0 22px;}
.srf .srf-evidence .srf-evidence-head{display:flex;align-items:center;gap:8px;margin-bottom:10px;}
.srf .srf-evidence .srf-evidence-head .srf-tag{background:var(--ink)!important;color:#fff!important;}
.srf .risk-num{counter-reset:risknum;list-style:none;padding:0;margin:14px 0;}
.srf .risk-num li{counter-increment:risknum;position:relative;padding:12px 16px 12px 48px;margin-bottom:10px;background:var(--card);border:1px solid var(--line);border-radius:12px;color:var(--sub)!important;box-shadow:var(--shadow);}
.srf .risk-num li::before{content:counter(risknum);position:absolute;left:12px;top:12px;width:24px;height:24px;border-radius:50%;background:var(--danger);color:#fff!important;font-size:.78rem;font-weight:800;display:flex;align-items:center;justify-content:center;}
.srf footer{text-align:center;padding:30px 5vw 6px;color:var(--sub)!important;font-size:.82rem;border-top:1px solid var(--line);margin-top:8px;}
@media (max-width:680px){.srf .srf-summary-grid{grid-template-columns:1fr;}}

.srf .srf-container{padding-top:26px;}
.srf .srf-container > section > p:first-of-type{font-size:1.01rem;color:#354052!important;}
.srf .srf-diagram{background:#fff;border:1px solid #ece7dc;border-radius:14px;padding:16px;margin:20px 0 26px;overflow-x:auto;box-shadow:0 8px 24px -18px rgba(31,36,48,.25);}
.srf .srf-diagram .mermaid{min-width:720px;color:#1f2430!important;}
.srf .srf-diagram svg{max-width:none;min-width:720px;height:auto;}
.srf :is(#srf-1,#srf-2,#srf-3,#srf-4,#srf-5) .srf-diagram :is(.mermaid,svg){min-width:0;width:100%;max-width:100%;}
.srf #srf-7 .srf-diagram svg{min-width:1080px;}
.srf .srf-diagram.mobile-only{display:none;}
html[data-theme=dark] .srf .srf-diagram{background:#1c1f2b;border-color:#3f4359;}
.srf .srf-table-scroll{max-width:100%;overflow-x:auto;margin:14px 0 22px;}
.srf .srf-table-scroll table{min-width:560px;margin:0;}
.srf .srf-container > section > pre{background:#1c1f2b!important;color:#e9ecf7!important;border-radius:12px;padding:18px 20px;overflow-x:auto;white-space:pre;}
.srf .srf-container > section > pre code{background:transparent!important;color:#e9ecf7!important;border:0;padding:0;font-size:.86rem;white-space:pre;}
.srf .srf-container > section > h3{margin-top:28px;}
.srf .srf-container > section > p{max-width:76ch;}
.srf .srf-container > section > table th,.srf .srf-container > section > table td{overflow-wrap:anywhere;}
@media(max-width:680px){.srf .srf-container{padding:20px 20px 0;}.srf .srf-diagram{padding:12px;}.srf :is(#srf-1,#srf-2,#srf-3,#srf-4,#srf-5) .srf-diagram :is(.mermaid,svg){min-width:480px;width:480px;max-width:none;}.srf #srf-7 .srf-diagram.mobile-only svg{min-width:0;width:100%;max-width:100%;}.srf .srf-diagram.desktop-only{display:none;}.srf .srf-diagram.mobile-only{display:block;}}
</style>
<div class="srf">
<div class="srf-container"><section id="srf-1">
<div class="srf-section-head"><div class="srf-chip">01</div><h2>全貌</h2></div>
<div class="srf-diagram " role="img" aria-label="CreateRequest 寫入 WebStoreDB.dbo.ReturnGoodsRequest；SQL Agent 匯入 ERPDB.dbo.ReturnGoodsRequest；退貨頁查詢執行 ArrangePartialQtyCancelInfo">
{% mermaid %}
flowchart TD
  A{"會員操作"}
  A -->|開啟退貨頁| D1["GetDetail：同步查退貨明細"]
  D1 --> D2["★ ArrangePartialQtyCancelInfo：重算數量與金額"]
  D2 -->|確認後送出| S["CreateRequest"]
  S -->|新增申請| W[("WebStoreDB.dbo.<br/>ReturnGoodsRequest")]
  W -->|待轉單| J["SQL Agent：跨庫匯入"]
  J -->|沿用申請 Id 新增| E[("ERPDB.dbo.<br/>ReturnGoodsRequest")]
  E --> T["NMQV2：ReturnGoodsOrderBatchInsert"]
  A -->|查看會員訂單| O["ArrangeRefundInfo：整理退款欄位"]
  classDef focus fill:#dbeafe,stroke:#2563eb,stroke-width:3px,color:#12366b
  class D2 focus
{% endmermaid %}
</div>
<p>退貨頁使用 TS 原始資料與 <code>OrderSlaveFlow</code> 異動，算出目前可退的件數與金額。會員訂單明細則讀取 <code>RefundRequest</code>，整理已建立的退款紀錄。</p>
<div class="srf-table-scroll"><table>
<thead>
<tr>
<th>縮寫</th>
<th>意義</th>
</tr>
</thead>
<tbody><tr>
<td>TG</td>
<td>訂單群組</td>
</tr>
<tr>
<td>TM</td>
<td>一張訂單主單</td>
</tr>
<tr>
<td>TS</td>
<td><code>TradesOrderSlave</code>，主單內的一筆商品子單</td>
</tr>
</tbody></table></div>
</section></div></div>
<!-- endtab -->

<!-- tab 數量與金額 -->
<div class="srf">
<div class="srf-container"><section id="srf-2">
<div class="srf-section-head"><div class="srf-chip">02</div><h2>數量與金額</h2></div>
<div class="srf-diagram " role="img" aria-label="開啟退貨頁或送出申請時，依 TradesOrderSlave 與 OrderSlaveFlow 重算 TS 數量和金額">
{% mermaid %}
flowchart TD
  OPEN["開啟退貨頁：GetDetail"] --> REV["退貨用訂單明細查詢"]
  SUB["送出退貨申請：CreateRequest"] --> REV
  REV --> CALC["★ ArrangePartialQtyCancelInfo"]
  TS[("TradesOrderSlave<br/>原始數量與金額")] --> CALC
  FLOW[("OrderSlaveFlow<br/>取消、退貨與先退的部分金額")] --> CALC
  CALC --> OUT["重算 TS.Qty 與 TS.TotalPayment"]
  OUT --> PAGE["退貨頁顯示"]
  OUT --> CHECK["送出申請時驗證"]
  classDef focus fill:#dbeafe,stroke:#2563eb,stroke-width:3px,color:#12366b
  class CALC focus
{% endmermaid %}
</div>
<h3 id="如何算出這筆訂單剩下可退的數量與金額">如何算出這筆訂單剩下可退的數量與金額</h3>
<p>退貨頁的 <code>GetDetail</code> 經由 <code>GetReturnGoodsRequestDetail</code> 取得退貨用訂單明細，並在 <code>GetMemberTradesOrderDetailForReverseFlow(..., ReturnGoodsRequest)</code> 中重算 TS。送出申請的 <code>CreateRequest</code> 也會再取一次退貨用明細。兩次都在 WebAPI 請求中執行。</p>
<p>數量扣掉已取消、已退貨的件數；金額扣掉取消與退貨金額，再加上 <code>OrderSpreadsAmount</code>。它對應 <code>OrderSlaveFlow_OrderSpreadsAmount</code>：後台對待出貨 TS 操作「部分金額取消」時，系統將指定的金額轉成負數，加進這個欄位。</p>
<pre><code class="language-text">目前 Qty = 原始 Qty − CancelQty − ReturnGoodsQty
目前 TotalPayment = 原始 TotalPayment − CancelTotalPayment
                     − ReturnGoodsTotalPayment + OrderSpreadsAmount
</code></pre>
<pre><code class="language-csharp">entity.Qty = entity.Qty - entity.OrderSlaveFlowCancelQty
                        - entity.OrderSlaveFlowReturnGoodsQty;
entity.TotalPayment = entity.TotalPayment
    - entity.OrderSlaveFlowCancelTotalPayment
    - entity.OrderSlaveFlowReturnGoodsTotalPayment
    + entity.OrderSlaveFlowOrderSpreadsAmount;
</code></pre>
<div class="srf-table-scroll"><table>
<thead>
<tr>
<th>輸入</th>
<th>在公式中的位置</th>
</tr>
</thead>
<tbody><tr>
<td><code>Qty</code>、<code>TotalPayment</code></td>
<td>TS 原始基準值</td>
</tr>
<tr>
<td><code>OrderSlaveFlowCancelQty</code>、<code>OrderSlaveFlowReturnGoodsQty</code></td>
<td>從原始數量扣除</td>
</tr>
<tr>
<td><code>OrderSlaveFlowCancelTotalPayment</code>、<code>OrderSlaveFlowReturnGoodsTotalPayment</code></td>
<td>直接代入公式中的減項</td>
</tr>
<tr>
<td><code>OrderSlaveFlowOrderSpreadsAmount</code></td>
<td>直接代入公式中的加項</td>
</tr>
</tbody></table></div>
<p>例如原始數量 3 件，取消 1 件、退貨 1 件，目前剩 <code>3 − 1 − 1 = 1</code> 件。原始金額 900、取消 300、退貨 300，先退 50 元記為 <code>−50</code>，目前金額是 <code>900 − 300 − 300 + (−50) = 250</code>。</p>
</section></div></div>
<!-- endtab -->

<!-- tab 退款欄位 -->
<div class="srf">
<div class="srf-container"><section id="srf-3">
<div class="srf-section-head"><div class="srf-chip">03</div><h2>退款欄位</h2></div>
<p>會員訂單明細頁會使用兩個退款金額欄位 <code>PartialRefundAmount</code>、<code>TotalRefundAmount</code>，以及控制退款資訊區塊是否顯示的 <code>ShowRefundInfo</code>。</p>
<div class="srf-diagram " role="img" aria-label="會員訂單查詢在 ArrangeRefundInfo 中以部分數量取消金額、先退的部分金額及商品退款單計算兩個退款欄位">
{% mermaid %}
flowchart TD
  API["會員訂單 GetDetail"] --> ARR["ArrangeRefundInfo"]
  ARR --> PART["PartialRefundAmount"]
  ARR --> TOTAL["TotalRefundAmount"]
  CANCEL["部分數量取消的金額"] --> PART
  PARTIAL["後台：待出貨 TS<br/>部分金額取消"] --> RECEIPT[("RechargeReceipt<br/>OrderSpreads：負數")]
  RECEIPT --> SPREAD[("OrderSlaveFlow<br/>OrderSpreadsAmount")]
  SPREAD --> PART
  REF[("ERPDB.dbo.<br/>RefundRequest")] --> FILTER["排除 SalesOrderFee"]
  FILTER --> TOTAL
{% endmermaid %}
</div>
<h3 id="會員訂單明細如何計算兩種退款金額">會員訂單明細如何計算兩種退款金額</h3>
<p>會員查看一般訂單明細時，<code>MemberTradesOrderController.GetDetail</code> 會進入 <code>ArrangeRefundInfo</code>，在同步查詢中整理退款欄位。</p>
<div class="srf-table-scroll"><table>
<thead>
<tr>
<th>欄位</th>
<th>程式計算方式</th>
<th>條件</th>
</tr>
</thead>
<tbody><tr>
<td><code>PartialRefundAmount</code></td>
<td><code>−CancelTotalPayment + OrderSpreadsAmount</code></td>
<td><code>IsExistsOrderSpreadAmount</code> 或 <code>IsExistsPartialQtyCancel</code> 為真</td>
</tr>
<tr>
<td><code>TotalRefundAmount</code></td>
<td><code>−Sum(RefundRequest_Amount)</code>，排除 <code>SalesOrderFee</code></td>
<td>該 TS 找到商品類退款單</td>
</tr>
</tbody></table></div>
<h3 id="部分退款金額從哪裡來">部分退款金額從哪裡來</h3>
<p>會員訂單明細頁會用兩種紀錄計算 <code>PartialRefundAmount</code>。</p>
<p><strong>先退一部分金額</strong></p>
<p>例如商品仍要出貨，商店決定先退 200 元：</p>
<ol>
<li>後台對待出貨的 TS 執行「部分金額取消」，輸入 200 元。</li>
<li><code>RechargeReceiptService.CreatePartialAmount</code> 建立 <code>OrderSpreads</code> 類型的 <code>RechargeReceipt</code>，金額記為 <code>−200</code>。</li>
<li><code>−200</code> 加進 ERPDB 的 <code>OrderSlaveFlow_OrderSpreadsAmount</code>，再同步到 WebStoreDB。欄位小於 0 時，<code>IsExistsOrderSpreadAmount = true</code>。</li>
</ol>
<p><strong>只取消部分件數</strong></p>
<p><code>IsPartialQtyCancel(CancelQty, Qty)</code> 比較取消數量與原始購買數量：</p>
<ul>
<li><code>CancelQty = 0</code> → <code>IsExistsPartialQtyCancel = false</code></li>
<li><code>0 &lt; CancelQty &lt; Qty</code> → <code>IsExistsPartialQtyCancel = true</code></li>
</ul>
<h3 id="何時顯示退款資訊區塊">何時顯示退款資訊區塊</h3>
<p><code>ShowRefundInfo</code> 控制退款資訊區塊是否顯示。狀態為 <code>RefundProcessing</code>、<code>RefundFinish</code>、<code>RefundFail</code>，或上述任一部分退款旗標為 true 時，就會顯示。</p>
</section></div></div>
<!-- endtab -->

<!-- tab 運費 -->
<div class="srf">
<div class="srf-container"><section id="srf-4">
<div class="srf-section-head"><div class="srf-chip">04</div><h2>運費</h2></div>
<p>退貨頁讀取商店運費規則；會員訂單明細頁查詢運費退款紀錄，決定是否顯示運費退款資訊。</p>
<div class="srf-diagram " role="img" aria-label="退貨頁讀運費規則；會員訂單查 ERPDB 的 SalesOrderFee 退款單並決定是否顯示">
{% mermaid %}
flowchart TD
  PAGE["退貨頁 GetDetail"] --> RULE["ArrangeShippingFeeType"]
  RULE --> TYPE["ShopShippingType_FeeTypeDef<br/>運費規則"]
  ORDER["會員訂單 GetDetail"] --> INFO["ArrangeRefundInfo"]
  REF[("ERPDB.dbo.RefundRequest<br/>SourceDef = SalesOrderFee")] --> INFO
  INFO --> FIND{"找到運費退款單？"}
  FIND -->|有| SHOW["顯示運費退款資訊"]
  FIND -->|無| HIDE["不顯示該區塊"]
{% endmermaid %}
</div>
<h3 id="退貨頁如何取得商店的運費規則">退貨頁如何取得商店的運費規則</h3>
<p>退貨頁的 <code>GetMemberTradesOrderDetailForReverseFlow</code> 會執行 <code>ArrangeShippingFeeType</code>，取得 <code>ShopShippingType_FeeTypeDef</code>，包含以下類型：</p>
<ul>
<li><code>Fixed</code> 是固定運費</li>
<li><code>Free</code> 是免運</li>
<li><code>OverPrice</code> 是滿額規則</li>
<li><code>PriceRule</code> 是多階運費</li>
<li><code>WeightBilling</code> 是依重量計費</li>
</ul>
<h3 id="會員訂單明細如何顯示運費退款">會員訂單明細如何顯示運費退款</h3>
<p>一張 TM 的運費可能掛在任一筆 TS 上。<code>ArrangeRefundInfo</code> 先用 TM Code 找出掛載運費的 TS Code，再查這筆 TS 是否有 <code>SourceDef = SalesOrderFee</code> 的 <code>RefundRequest</code>。</p>
<p><code>ArrangeRefundInfo</code> 計算商品退款總額時會略過運費退款單；找到運費退款單後，則把 <code>tm.ShowShippingFeeRefundInfo</code> 設為 true，讓畫面顯示運費退款資訊。</p>
<p>運費退款單可從以下兩個 ERP 入口建立：</p>
<div class="srf-table-scroll"><table>
<thead>
<tr>
<th>觸發入口</th>
<th>執行鏈路</th>
</tr>
</thead>
<tbody><tr>
<td>ERP 後台操作「退還消費者自付運費」</td>
<td><code>SalesOrderController.ReturnSalesOrderFee</code> → <code>SalesOrderManager.ReturnSalesOrderFee</code> → <code>csp_ReturnSalesOrderFee</code>，寫入 <code>ERPDB.dbo.RefundRequest</code></td>
</tr>
<tr>
<td>請款排程處理符合條件的全部取消訂單</td>
<td>SQL Agent Job <code>Batch_ERPDB_GeneratePaymentRequest</code> → <code>csp_BatchGeneratePaymentRequest</code> → <code>csp_GenerateCreditCardRefundRequestSalesOrderFee</code>，寫入 <code>ERPDB.dbo.RefundRequest</code></td>
</tr>
</tbody></table></div>
</section></div></div>
<!-- endtab -->

<!-- tab 退貨資格 -->
<div class="srf">
<div class="srf-container"><section id="srf-5">
<div class="srf-section-head"><div class="srf-chip">05</div><h2>退貨資格</h2></div>
<div class="srf-diagram " role="img" aria-label="送出退貨申請時先檢查選取商品，再檢查部分退貨條件">
{% mermaid %}
flowchart LR
  START["CreateRequest"] --> SELECT{"選取商品檢查"}
  SELECT -->|通過| PART{"部分退貨檢查"}
  SELECT -.->|失敗| STOP["拒絕申請"]
  PART -.->|失敗| STOP
  PART -->|通過| NEXT["繼續其他驗證"]
{% endmermaid %}
</div>
<h3 id="送出退貨申請時如何檢查商品與部分退貨資格">送出退貨申請時如何檢查商品與部分退貨資格</h3>
<p><code>ReturnGoodsRequestV2Controller.CreateRequest</code> 會進入 <code>ReturnGoodsRequestService.CreateReturnGoodsRequest</code>。先檢查選取的 TS、退貨原因與可退條件；通過後，再按下表順序檢查能否部分退貨。涉及未攤提活動時，也會檢查勾選組合。</p>
<div class="srf-table-scroll"><table>
<thead>
<tr>
<th>順序</th>
<th>條件</th>
<th>結果</th>
</tr>
</thead>
<tbody><tr>
<td>1</td>
<td><code>IsPartialReturnBlockedByGiftCard()</code> 為 true</td>
<td>拋出「禮物卡不允許部分退貨」</td>
</tr>
<tr>
<td>2</td>
<td>商店 <code>IsPartialReturnGoodsEnabled</code> 為 true</td>
<td>此項檢查通過</td>
</tr>
<tr>
<td>3</td>
<td>沒有活動，也沒有加價購</td>
<td>此項檢查通過</td>
</tr>
<tr>
<td>4</td>
<td>所有 TS 的 <code>HasPartialReturn</code> 都為 true</td>
<td>此項檢查通過</td>
</tr>
<tr>
<td>5</td>
<td>沒有選到「不可部分退但可退貨」的 TS</td>
<td>此項檢查通過</td>
</tr>
<tr>
<td>6</td>
<td>選到上述 TS，卻漏選同組其他必須一起退的 TS</td>
<td>拋出「不允許部分退貨」；沒有漏選則通過</td>
</tr>
</tbody></table></div>
<p>通過 <code>ValidatePartialReturn</code> 後，申請還會檢查組合商品、加價購等條件。商店的部分退貨開關由 <code>ArrangeShopPartialSetting</code> 取得。</p>
</section></div></div>
<!-- endtab -->

<!-- tab 資料關係 -->
<div class="srf">
<div class="srf-container"><section id="srf-6">
<div class="srf-section-head"><div class="srf-chip">06</div><h2>資料關係</h2></div>
<div class="srf-diagram " role="img" aria-label="WebStoreDB 的申請與流程欄位匯入 ERPDB；ERP 以申請建立退貨明細，退款單按 TS Code 查詢">
{% mermaid %}
flowchart TD
  subgraph WEB["WebStore DB"]
    TS["TradesOrderSlave：商品子單"] -->|TS Id| WFLOW["OrderSlaveFlow：前台狀態與異動"]
    WFLOW -->|ReturnGoodsRequestId| WREQ["ReturnGoodsRequest：前台申請"]
  end
  subgraph ERP["ERP DB"]
    EFLOW["OrderSlaveFlow：ERP 流程欄位"]
    EREQ["ReturnGoodsRequest：匯入後的申請"] -->|ReturnGoodsOrderBatchInsert| RGO["ReturnGoodsOrderSlave：退貨明細"]
    REF["RefundRequest：退款單"]
  end
  WFLOW -->|匯入時更新| EFLOW
  WREQ -->|SQL Agent 匯入，沿用申請 Id| EREQ
  EFLOW -.->|ReturnGoodsOrderSlaveId| RGO
  REF -.->|TS Code、SourceDef| TS
{% endmermaid %}
</div>
<h3 id="退貨申請如何連到-erp-退貨明細與退款單">退貨申請如何連到 ERP 退貨明細與退款單</h3>
<p>WebStoreDB 與 ERPDB 各有一張 <code>ReturnGoodsRequest</code>，跨庫匯入沿用同一個申請 Id。會員查退款時，另外從 <code>ERPDB.dbo.RefundRequest</code> 取得退款紀錄。</p>
<div class="srf-table-scroll"><table>
<thead>
<tr>
<th>資料</th>
<th>主要用途</th>
<th>連接欄位</th>
</tr>
</thead>
<tbody><tr>
<td><code>WebStoreDB.dbo.TradesOrderSlave</code></td>
<td>原始商品子單</td>
<td>TS Id、TS Code</td>
</tr>
<tr>
<td><code>WebStoreDB.dbo.OrderSlaveFlow</code></td>
<td>狀態、數量／金額異動及關聯 Id</td>
<td><code>OrderSlaveFlow_TradesOrderSlaveId</code>、<code>OrderSlaveFlow_ReturnGoodsRequestId</code>、<code>OrderSlaveFlow_ReturnGoodsOrderSlaveId</code></td>
</tr>
<tr>
<td><code>WebStoreDB.dbo.ReturnGoodsRequest</code></td>
<td>前台建立的退貨申請</td>
<td><code>ReturnGoodsRequest_Id</code>、<code>ReturnGoodsRequest_TradesOrderSlaveId</code></td>
</tr>
<tr>
<td><code>ERPDB.dbo.OrderSlaveFlow</code></td>
<td>ERP 端的流程狀態與退貨明細關聯</td>
<td><code>OrderSlaveFlow_ReturnGoodsRequestId</code>、<code>OrderSlaveFlow_ReturnGoodsOrderSlaveId</code></td>
</tr>
<tr>
<td><code>ERPDB.dbo.ReturnGoodsRequest</code></td>
<td>從 WebStoreDB 匯入、供 NMQV2 轉單的申請</td>
<td><code>ReturnGoodsRequest_Id</code></td>
</tr>
<tr>
<td><code>ERPDB.dbo.ReturnGoodsOrderSlave</code></td>
<td>ERP 退貨處理明細</td>
<td>由 <code>OrderSlaveFlow_ReturnGoodsOrderSlaveId</code> 指向</td>
</tr>
<tr>
<td><code>ERPDB.dbo.RefundRequest</code></td>
<td>退款來源、狀態與金額</td>
<td><code>RefundRequest_TradesOrderSlaveCode</code>、<code>RefundRequest_SourceDef</code></td>
</tr>
</tbody></table></div>
<p>前台 Repository <code>CreateReturnGoodsRequest</code> 會把新申請 Id 寫入 <code>OrderSlaveFlow_ReturnGoodsRequestId</code>，並將申請設為 <code>WaitingToTrans</code>。</p>
</section></div></div>
<!-- endtab -->

<!-- tab 跨庫處理 -->
<div class="srf">
<div class="srf-container"><section id="srf-7">
<div class="srf-section-head"><div class="srf-chip">07</div><h2>跨庫處理</h2></div>
<div class="srf-diagram desktop-only" role="img" aria-label="WebStore 待轉單申請經 SQL Agent Job 匯入 ERP，建立 NMQV2 Task 交 Worker 處理">
{% mermaid %}
sequenceDiagram
  participant W as WebStoreDB
  participant J as SQL Agent Job
  participant I as ERP 匯入 SP
  participant E as ERPDB
  participant Q as NMQV2DB.Task
  participant P as NMQV2 Process
  W->>W: CreateRequest INSERT dbo.ReturnGoodsRequest / WaitingToTrans
  J->>I: csp_ImportWebStoreDBRequestDataToERPDB
  I->>W: 讀取 WaitingToTrans 的 dbo.ReturnGoodsRequest
  W-->>I: 退貨申請資料
  I->>E: INSERT dbo.ReturnGoodsRequest，沿用 Id
  J->>E: 掃描 WaitingToTrans 的退貨申請
  E-->>J: ReturnGoodsRequest_Id
  loop 每筆申請
    J->>E: 更新為 WaitingToProcess
    J->>Q: INSERT Task，Job=ReturnGoodsOrderBatchInsert，Data=Id
  end
  P->>Q: 領取 ReturnGoodsOrderBatchInsert Task
  Q-->>P: Task_Data = ReturnGoodsRequest_Id
  P->>E: BatchInsertReturnGoodsOrder(Id)，建立退貨明細
  P->>E: 更新申請狀態 Finish，呼叫狀態同步 SP
  E->>W: 回寫 ReturnGoodsRequest 狀態
{% endmermaid %}
</div>
<div class="srf-diagram mobile-only" role="img" aria-label="手機版依序顯示 WebStore、Job、ERP、NMQV2 Worker 與狀態同步">
{% mermaid %}
flowchart TD
  W["WebStoreDB.dbo.<br/>ReturnGoodsRequest"] --> J["SQL Agent：匯入申請"]
  J --> E["ERPDB.dbo.<br/>ReturnGoodsRequest"]
  E --> T["NMQV2 Task：ReturnGoodsOrderBatchInsert"]
  T --> P["NMQV2 Process：依申請 Id 建立退貨明細"]
  P --> S["申請狀態同步回 WebStoreDB"]
{% endmermaid %}
</div>
<h3 id="退貨申請如何跨庫並交給-nmqv2-處理">退貨申請如何跨庫並交給 NMQV2 處理</h3>
<ol>
<li><strong>前台建立申請。</strong> <code>ReturnGoodsRequestV2Controller.CreateRequest</code> 呼叫 Service，由 Repository 新增 <code>WebStoreDB.dbo.ReturnGoodsRequest</code>，狀態為 <code>WaitingToTrans</code>。</li>
<li><strong>跨庫匯入。</strong> SQL Agent Job <code>NMQV2_ImportWebStoreDBRequestDataToERPDB</code> 呼叫 <code>csp_ImportWebStoreDBRequestDataToERPDB</code>，將申請寫入 <code>ERPDB.dbo.ReturnGoodsRequest</code>，沿用原本的 <code>ReturnGoodsRequest_Id</code>。</li>
<li><strong>建立 NMQV2 Task。</strong> 同一支 Job 將 ERPDB 申請改為 <code>WaitingToProcess</code>，在 <code>NMQV2DB.dbo.Task</code> 建立 <code>ReturnGoodsOrderBatchInsert</code> 工作；<code>Task_Data</code> 是申請 Id 字串。</li>
<li><strong>ERP 處理與回寫。</strong> <code>ReturnGoodsOrderBatchInsertProcess.DoJob</code> 用申請 Id 呼叫 <code>BatchInsertReturnGoodsOrder(id)</code>，建立退貨單與明細。完成後更新 ERPDB 申請狀態，並透過 <code>csp_SyncERPDBReturnGoodsRequestStatusToWebStoreDB</code> 同步回 WebStoreDB。</li>
</ol>
</section></div></div>
<!-- endtab -->

{% endtabs %}
