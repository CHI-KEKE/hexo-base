---
title: Stripe Apple Pay：憑證、金鑰與付款全貌
date: 2026-09-24 14:10:00
categories: Payment
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/pay/applepay.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ecom/pay/applepay.png
toc:
toc_number:
comments :
tags:
---

{% tabs Stripe_ApplePay %}

<!-- tab 全貌 -->

<style>
.sap-hero{background:linear-gradient(135deg,#352b80 0%,#635bff 74%,#827cff 100%);color:#fff;border-radius:18px;padding:32px 34px;margin:0 0 26px;box-shadow:0 14px 30px rgba(71,62,155,.18)}
.sap-hero .sap-eyebrow{font-size:.78rem;font-weight:800;letter-spacing:.16em;text-transform:uppercase;opacity:.82}
.sap-hero .sap-title{color:#fff;font-size:1.65rem;font-weight:800;line-height:1.35;margin:12px 0 10px}
.sap-rel{background:#f8f8ff;border:1px solid #e1e1f4;border-radius:18px;padding:22px;margin:0 0 28px;color:#292746!important;box-shadow:0 10px 24px rgba(71,62,155,.08)}
.sap-rel-radio{position:absolute;width:1px;height:1px;opacity:0}
.sap-rel-map{display:grid;grid-template-columns:minmax(130px,1fr) minmax(85px,.7fr) minmax(130px,1fr) minmax(100px,.85fr) minmax(130px,1fr);gap:8px;align-items:center;margin:0 0 18px}
.sap-rel-node{min-height:110px;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;background:#fff;border:2px solid #dce0ef;border-radius:14px;padding:13px 10px;transition:transform .2s,border-color .2s,box-shadow .2s}
.sap-rel-node strong{display:block;color:#292746!important;font-size:1.05rem;line-height:1.35}
.sap-rel-node small{display:block;color:#677087!important;font-size:.76rem;margin-top:5px}
.sap-rel-apple{background:#edf4ff;border-color:#9bb8dc}
.sap-rel-stripe{background:#efedff;border-color:#b9b0ff}
.sap-rel-edge{display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:76px;padding:9px 5px;border:2px solid transparent;border-radius:12px;color:#585274!important;cursor:pointer;text-align:center;transition:background .2s,border-color .2s,transform .2s}
.sap-rel-edge span{font-size:.77rem;font-weight:700;line-height:1.45}
.sap-rel-edge b{font-size:1.5rem;line-height:1.2}
.sap-rel-edge:hover,.sap-rel-edge:focus-visible{transform:translateY(-3px);background:#eeecff}
.sap-rel-questions{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:12px}
.sap-rel-questions label{display:flex;align-items:center;gap:10px;padding:12px 14px;background:#fff;border:1px solid #dedff0;border-radius:10px;color:#353263!important;font-weight:700;line-height:1.5;cursor:pointer;transition:background .2s,border-color .2s,transform .2s}
.sap-rel-questions label:hover{transform:translateY(-2px)}
.sap-rel-questions label span{flex:none;color:#635bff;font-size:.78rem;font-weight:800}
.sap-rel-answer{background:#fff;border:1px solid #dedff0;border-radius:11px;padding:15px 18px;color:#41465a!important;line-height:1.8}
.sap-rel-answer p,.sap-rel-answer ol{margin:0;color:#41465a!important}
.sap-rel-answer ol{padding-left:1.35em}
.sap-rel-answer li+li{margin-top:4px}
.sap-rel-answer code{background:#eeecff!important;color:#4239a1!important;border-radius:4px;padding:1px 5px}
.sap-rel-answer-merchant,.sap-rel-answer-stripe{display:none}
#sap-rel-merchant:checked~.sap-rel-map .sap-rel-edge-merchant,#sap-rel-stripe:checked~.sap-rel-map .sap-rel-edge-stripe{background:#e5e2ff;border-color:#635bff;color:#29236d!important}
#sap-rel-merchant:checked~.sap-rel-map .sap-rel-merchant,#sap-rel-merchant:checked~.sap-rel-map .sap-rel-apple,#sap-rel-stripe:checked~.sap-rel-map .sap-rel-apple,#sap-rel-stripe:checked~.sap-rel-map .sap-rel-stripe{border-color:#635bff;box-shadow:0 5px 18px rgba(99,91,255,.18)}
#sap-rel-merchant:checked~.sap-rel-questions label[for=sap-rel-merchant],#sap-rel-stripe:checked~.sap-rel-questions label[for=sap-rel-stripe]{background:#e5e2ff;border-color:#635bff}
#sap-rel-merchant:checked~.sap-rel-answer .sap-rel-answer-merchant,#sap-rel-stripe:checked~.sap-rel-answer .sap-rel-answer-stripe{display:block}
#sap-rel-merchant:focus-visible~.sap-rel-questions label[for=sap-rel-merchant],#sap-rel-stripe:focus-visible~.sap-rel-questions label[for=sap-rel-stripe]{outline:3px solid #635bff;outline-offset:3px}
.sap-section{margin:34px 0 12px;padding:0 0 0 14px;border-left:4px solid #635bff;color:#292746;font-size:1.2rem;font-weight:800}
.sap-lead{color:#4d5266;line-height:1.9;margin:0 0 18px}
.sap-csr-flow{list-style:none;margin:18px 0 24px;padding:0;display:grid;gap:17px}
.sap-csr-flow li{position:relative;display:grid;grid-template-columns:42px 145px minmax(0,1fr);gap:12px;align-items:center;background:#fff;border:1px solid #e1e4f1;border-radius:13px;padding:14px 17px;box-shadow:0 5px 14px rgba(34,38,75,.05)}
.sap-csr-flow li:not(:last-child)::after{content:"↓";position:absolute;left:29px;bottom:-20px;color:#635bff;font-size:1.1rem;font-weight:800;z-index:1}
.sap-csr-num{display:grid;place-items:center;width:36px;height:36px;border-radius:50%;background:#e9e7ff;color:#4239a1;font-weight:800}
.sap-csr-place{font-size:.8rem;font-weight:800;line-height:1.4;color:#435f82}
.sap-csr-flow li:nth-child(even) .sap-csr-place{color:#4c3fc5}
.sap-csr-action strong{display:block;color:#292746;font-size:1rem;line-height:1.4}
.sap-csr-action p{margin:4px 0 0;color:#575d6e;font-size:.88rem;line-height:1.65}
.sap-csr-action code{background:#eeecff!important;color:#4239a1!important;border-radius:4px;padding:1px 5px}
.sap-csr-action a{color:#4239a1;text-decoration:underline;text-underline-offset:2px}
.sap-cert-checks{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:11px;margin:18px 0 22px}
.sap-cert-check{background:#fff;border:1px solid #e1e4f1;border-top:4px solid #635bff;border-radius:11px;padding:16px 15px;box-shadow:0 5px 14px rgba(34,38,75,.05)}
.sap-cert-check:nth-child(2){border-top-color:#4879be}
.sap-cert-check:nth-child(3){border-top-color:#758096}
.sap-cert-check strong{display:block;color:#292746;font-size:.98rem;margin-bottom:7px}
.sap-cert-check p{color:#575d6e;font-size:.88rem;line-height:1.7;margin:0}
.sap-cert-check code{background:#eeecff!important;color:#4239a1!important;border-radius:4px;padding:1px 5px}
.sap-diagram{border:1px solid #e4e7f2;border-radius:16px;background:#fbfcff;padding:14px 18px;margin:14px 0 22px;overflow-x:auto}
.sap-key-diagram svg{min-width:360px}
.sap-caption{font-size:.87rem;color:#667085;line-height:1.7;margin:-10px 0 22px}
.sap-roles{display:grid;grid-template-columns:1fr;gap:10px;margin:18px 0 20px}
.sap-role{background:#fff;border:1px solid #e5e7f2;border-left:4px solid #635bff;border-radius:11px;padding:15px 19px;box-shadow:0 4px 12px rgba(34,38,75,.04)}
.sap-role:nth-child(2){border-left-color:#4879be}
.sap-role:nth-child(3){border-left-color:#758096}
.sap-role strong{display:block;color:#252746;font-size:.98rem;margin-bottom:7px}
.sap-role p{color:#575d6e;font-size:.9rem;line-height:1.8;margin:0}
.sap-lead code,.sap-caption code,.sap-role code,.sap-note code{background:#eeecff!important;color:#4239a1!important;border-radius:4px;padding:1px 5px}
.sap-note{background:#f1f0ff;border-left:4px solid #635bff;border-radius:0 11px 11px 0;padding:16px 19px;color:#353263;line-height:1.85;margin:20px 0}
.sap-note strong{color:#29236d}
[data-theme=dark] .sap-section{color:#e9e8ff}
[data-theme=dark] .sap-lead,[data-theme=dark] .sap-caption{color:#cbd2e0}
[data-theme=dark] .sap-diagram{background:#202431;border-color:#414862}
[data-theme=dark] .sap-csr-flow li{background:#282b3b;border-color:#414862}
[data-theme=dark] .sap-csr-action strong{color:#e9e8ff}
[data-theme=dark] .sap-csr-action p{color:#cbd2e0}
[data-theme=dark] .sap-csr-place{color:#9fc6ef}
[data-theme=dark] .sap-csr-flow li:nth-child(even) .sap-csr-place{color:#b8b2ff}
[data-theme=dark] .sap-csr-action a{color:#b8b2ff}
[data-theme=dark] .sap-cert-check{background:#282b3b;border-color:#414862}
[data-theme=dark] .sap-cert-check strong{color:#e9e8ff}
[data-theme=dark] .sap-cert-check p{color:#cbd2e0}
@media(max-width:760px){.sap-hero{padding:25px 23px}.sap-hero .sap-title{font-size:1.35rem}.sap-diagram{padding:10px}.sap-rel{padding:15px}.sap-rel-map{grid-template-columns:1fr;gap:5px}.sap-rel-node{min-height:72px}.sap-rel-edge{min-height:51px}.sap-rel-edge b{transform:rotate(90deg)}.sap-rel-questions{grid-template-columns:1fr}}
@media(max-width:760px){.sap-csr-flow li{grid-template-columns:36px minmax(0,1fr);gap:5px 10px;padding:13px}.sap-csr-place{grid-column:2}.sap-csr-action{grid-column:2}.sap-csr-flow li:not(:last-child)::after{left:25px}}
@media(max-width:760px){.sap-cert-checks{grid-template-columns:1fr}}
@media(max-width:760px){ #stripe_applepay-5 table{min-width:580px}#stripe_applepay-5 th:first-child,#stripe_applepay-5 td:first-child{white-space:nowrap}}
.sap-payment-sequence svg{min-width:660px}
.sap-certificate-flow svg{min-width:620px}
#stripe_applepay-6 table{table-layout:fixed;width:100%}
#stripe_applepay-6 td code{white-space:normal;overflow-wrap:anywhere}
@media(max-width:760px){ #stripe_applepay-6 table{min-width:580px}}
.sap-key-route{background:#fbfcff;border:1px solid #e4e7f2;border-radius:16px;padding:18px;margin:14px 0 22px}
.sap-route-stage{display:flex;align-items:flex-start;gap:13px;background:#fff;border:1px solid #e1e4f1;border-radius:11px;padding:14px 16px}
.sap-route-badge{display:grid;place-items:center;flex:none;width:32px;height:32px;border-radius:50%;background:#e9e7ff;color:#4239a1;font-weight:800}
.sap-route-stage strong,.sap-route-fork strong{display:block;color:#292746;line-height:1.45}
.sap-route-stage p,.sap-route-fork p{margin:5px 0 0;color:#575d6e;font-size:.88rem;line-height:1.65}
.sap-route-arrow{text-align:center;color:#635bff;font-size:1.3rem;font-weight:800;line-height:1.4}
.sap-route-fork{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin:11px 0}
.sap-route-fork>div{border:1px solid #ced9ed;border-top:3px solid #4879be;background:#f4f8ff;border-radius:10px;padding:13px 15px}
.sap-route-fork>div:nth-child(2){border-color:#d8d3ff;border-top-color:#635bff;background:#f8f7ff}
.sap-type-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin:16px 0 22px}
.sap-type-grid>div{background:#fff;border:1px solid #e1e4f1;border-radius:10px;padding:13px 16px}
.sap-type-grid strong{display:block;color:#292746}
.sap-type-grid p{color:#575d6e;font-size:.88rem;line-height:1.75;margin:5px 0 0}
.sap-field-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px;margin:16px 0 22px}
.sap-field,.sap-signal-grid>div{background:#fff;border:1px solid #e1e4f1;border-top:4px solid #635bff;border-radius:11px;padding:15px 17px;box-shadow:0 5px 14px rgba(34,38,75,.05)}
.sap-field:nth-child(even),.sap-signal-grid>div:nth-child(2){border-top-color:#4879be}
.sap-field strong,.sap-signal-grid strong{display:block;color:#292746;line-height:1.4}
.sap-field p,.sap-signal-grid p{margin:6px 0 0;color:#575d6e;font-size:.88rem;line-height:1.65}
.sap-mode-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin:16px 0 24px}
.sap-mode-grid>div{display:flex;flex-direction:column;align-items:flex-start;gap:6px;background:#f8f8ff;border:1px solid #dddaf6;border-radius:11px;padding:14px}
.sap-mode-grid span{color:#635bff;font-weight:800}
.sap-mode-grid strong{color:#292746;overflow-wrap:anywhere}
.sap-mode-grid small{color:#667085;line-height:1.5}
.sap-example-route{display:flex;align-items:stretch;gap:8px;margin:16px 0 21px}
.sap-example-route>div{flex:1;min-width:0;background:#fff;border:1px solid #e1e4f1;border-radius:11px;padding:14px 12px}
.sap-example-route>div:last-child{flex:1.6}
.sap-example-route small,.sap-version-grid small,.sap-signal-grid small{display:block;color:#5a65a0;font-weight:800;font-size:.77rem;margin-bottom:7px}
.sap-example-route strong,.sap-version-grid strong{display:block;color:#292746;overflow-wrap:anywhere}
.sap-example-route span{display:block;color:#575d6e;font-size:.82rem;line-height:1.6;margin-top:6px;overflow-wrap:anywhere}
.sap-example-route>b{align-self:center;color:#635bff;font-size:1.35rem}
.sap-version-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px;margin:17px 0}
.sap-version-grid>div{background:#f8f8ff;border:1px solid #dddaf6;border-left:4px solid #635bff;border-radius:10px;padding:15px 17px}
.sap-version-grid>div:nth-child(2){border-left-color:#4879be}
.sap-version-grid p{margin:6px 0 0;color:#575d6e;font-size:.88rem}
.sap-signal-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:11px;margin:16px 0 22px}
.sap-signal-grid>div:nth-child(3){border-top-color:#758096}
.sap-switch-title{font-size:1rem;color:#292746;margin:25px 0 9px;font-weight:800}
.sap-switch-diagram{background:#fff;border:1px solid #dfe3f1;border-radius:12px;padding:10px;margin:13px 0 17px;overflow-x:auto}
.sap-switch-diagram svg{display:block;width:100%;min-width:700px;height:auto}
.sap-switch-points{margin:5px 0 19px;padding-left:1.4em;color:#4d5266;line-height:1.8}
.sap-switch-points li+li{margin-top:5px}
.sap-switch-points code{background:#eeecff!important;color:#4239a1!important;border-radius:4px;padding:1px 5px}
.sap-arch{background:#fff;border:1px solid #dfe3f1;border-radius:15px;padding:10px;margin:14px 0 22px;overflow-x:auto}
.sap-arch svg{display:block;width:100%;min-width:1100px;height:auto}
[data-theme=dark] .sap-switch-title{color:#e9e8ff}
[data-theme=dark] .sap-switch-points{color:#cbd2e0}
.sap-key-route code,.sap-field code,.sap-mode-grid code,.sap-example-route code,.sap-signal-grid code{background:#eeecff!important;color:#4239a1!important;border-radius:4px;padding:1px 5px}
[data-theme=dark] .sap-key-route,[data-theme=dark] .sap-mode-grid>div,[data-theme=dark] .sap-version-grid>div{background:#202431;border-color:#414862}
[data-theme=dark] .sap-route-stage,[data-theme=dark] .sap-field,[data-theme=dark] .sap-example-route>div,[data-theme=dark] .sap-signal-grid>div{background:#282b3b;border-color:#414862}
[data-theme=dark] .sap-route-fork>div{background:#252d3c;border-color:#414862}
[data-theme=dark] .sap-type-grid>div{background:#282b3b;border-color:#414862}
[data-theme=dark] .sap-type-grid strong{color:#e9e8ff}
[data-theme=dark] .sap-type-grid p{color:#cbd2e0}
[data-theme=dark] .sap-route-stage strong,[data-theme=dark] .sap-route-fork strong,[data-theme=dark] .sap-field strong,[data-theme=dark] .sap-mode-grid strong,[data-theme=dark] .sap-example-route strong,[data-theme=dark] .sap-version-grid strong,[data-theme=dark] .sap-signal-grid strong{color:#e9e8ff}
[data-theme=dark] .sap-route-stage p,[data-theme=dark] .sap-route-fork p,[data-theme=dark] .sap-field p,[data-theme=dark] .sap-example-route span,[data-theme=dark] .sap-version-grid p,[data-theme=dark] .sap-signal-grid p{color:#cbd2e0}
@media(max-width:760px){.sap-route-fork,.sap-type-grid,.sap-field-grid,.sap-mode-grid,.sap-version-grid,.sap-signal-grid{grid-template-columns:1fr}.sap-example-route{flex-direction:column}.sap-example-route>b{transform:rotate(90deg)}}
</style>

<div class="sap-hero">
<div class="sap-eyebrow">Stripe × Apple Pay · Architecture</div>
<div class="sap-title">Apple Pay、商家與 Stripe 怎麼接起來？</div>
</div>

## Apple Pay、商家與 Stripe 的關係

<div class="sap-section">付款前準備</div>

<div class="sap-rel" role="group" aria-label="商家、Apple Pay 與 Stripe 的設定關係">
<input class="sap-rel-radio" type="radio" name="sap-rel-topic" id="sap-rel-merchant" checked>
<input class="sap-rel-radio" type="radio" name="sap-rel-topic" id="sap-rel-stripe">
<div class="sap-rel-map">
<div class="sap-rel-node sap-rel-merchant"><strong>商家 / iOS App</strong><small>Apple Merchant ID</small></div>
<label for="sap-rel-merchant" class="sap-rel-edge sap-rel-edge-merchant"><span>商家身分</span><b aria-hidden="true">→</b></label>
<div class="sap-rel-node sap-rel-apple"><strong>Apple Pay</strong><small>簽發付款處理憑證</small></div>
<label for="sap-rel-stripe" class="sap-rel-edge sap-rel-edge-stripe"><span>CSR · 憑證</span><b aria-hidden="true">↔</b></label>
<div class="sap-rel-node sap-rel-stripe"><strong>Stripe</strong><small>處理加密付款資料</small></div>
</div>
<div class="sap-rel-questions">
<label for="sap-rel-merchant"><span>01</span>Apple 怎麼知道是哪個商家收款？</label>
<label for="sap-rel-stripe"><span>02</span>Stripe 怎麼取得 Apple Pay 的付款處理憑證？</label>
</div>
<div class="sap-rel-answer" aria-live="polite">
<p class="sap-rel-answer-merchant"><code>Apple Merchant ID</code> 是商家在 Apple Pay 的身分。iOS App 在 Apple Pay capability 設定它，代表 App 以這個商家身分收款。</p>
<ol class="sap-rel-answer-stripe"><li>Stripe 提供 <code>CSR</code>。</li><li>Apple 根據 CSR，為該 Merchant ID 簽發付款處理憑證。</li><li>將憑證上傳回 Stripe。</li></ol>
</div>
</div>

<div class="sap-diagram">

{% mermaid %}
flowchart TB
    merchant["Apple Merchant ID"] -->|指定給| app["iOS App"]
    merchant -->|關聯| certificate["Apple Pay 付款處理憑證"]
    csr["Stripe 提供 CSR"] -->|交給 Apple 簽發| certificate
    certificate -->|上傳回| stripe["Stripe 帳戶"]

    classDef apple fill:#eff3fa,stroke:#56729b,color:#243b5a,stroke-width:2px
    classDef stripeStyle fill:#eeecff,stroke:#635bff,color:#342d80,stroke-width:2px
    class merchant,app,certificate apple
    class csr,stripe stripeStyle
{% endmermaid %}

</div>

<p class="sap-caption">Apple 用憑證中的公鑰加密付款資料，Stripe 持有相對應的私鑰來解密並處理。</p>

<div class="sap-section">付款過程</div>

<p class="sap-lead">App 呼叫 <code>GetMobileAppSettings</code>，取得從 <code>ShopDefault</code> 與 <code>ShopSecret</code> 選出的 publishable key，再初始化 Stripe SDK。使用者完成 Apple Pay 操作後，App 把 <code>PaymentMethod ID</code> 交給 mweb。後端用自己的 secret key，透過 PaymentMiddleware 向 Stripe 建立付款。</p>

<div class="sap-diagram">

{% mermaid %}
flowchart TB
    shop["ShopDefault + ShopSecret"] --> config["GetMobileAppSettings"]
    config -->|pk_test_ 或 pk_live_| app["App + Stripe SDK"]
    app -->|PaymentMethod ID| middleware["mweb + PaymentMiddleware"]
    serverKey["後端 AppSetting"] -->|sk_test_ 或 sk_live_| middleware
    middleware -->|PaymentIntent| stripe["Stripe API"]

    classDef setting fill:#edf4ff,stroke:#4879be,color:#234874,stroke-width:2px
    classDef application fill:#eeecff,stroke:#635bff,color:#342d80,stroke-width:2px
    classDef service fill:#f2f4f7,stroke:#758096,color:#344054,stroke-width:2px
    class shop,config,serverKey setting
    class app application
    class middleware,stripe service
{% endmermaid %}

</div>



<div class="sap-section">名詞釐清</div>

<div class="sap-roles">
<div class="sap-role"><strong>Apple Merchant ID</strong><p>在 Apple Developer 建立，並加入 iOS App 的 Apple Pay capability。同一個 Merchant ID 可以供多個 App 使用。</p></div>
<div class="sap-role"><strong>憑證中的公鑰</strong><p>Stripe 的 CSR 將公鑰交給 Apple，Apple 將它放進付款處理憑證。Apple Pay 用公鑰加密付款資料，Stripe 用對應的私鑰解密並處理。</p></div>
<div class="sap-role"><strong>Stripe publishable key</strong><p>由 Stripe 帳戶提供，用於初始化 App 的 Stripe SDK。<code>pk_test_</code> 對應 Test 模式，<code>pk_live_</code> 對應 Live 模式。</p></div>
</div>


<!-- endtab -->

<!-- tab CSR -->

## CSR 的用途

<p class="sap-lead"><code>CSR</code>（Certificate Signing Request，憑證簽署請求）是 Stripe 交給 Apple 的憑證申請文件，內含公鑰。Stripe 保管同一組金鑰中的私鑰。Apple 依指定的 <code>Apple Merchant ID</code> 簽發後，公鑰會出現在付款處理憑證中。</p>

<div class="sap-section">公鑰與私鑰從哪裡來</div>

<div class="sap-diagram">

{% mermaid %}
flowchart TB
    pair["Stripe 產生一組公私鑰"] -->|公鑰| csr["公鑰放入 CSR"]
    pair -->|私鑰| privateKey["Stripe 保管私鑰"]
    csr -->|提交給 Apple| certificate["Apple 為 Merchant ID 簽發憑證"]

    classDef stripeStyle fill:#eeecff,stroke:#635bff,color:#342d80,stroke-width:2px
    classDef appleStyle fill:#eff3fa,stroke:#56729b,color:#243b5a,stroke-width:2px
    class pair,csr,privateKey stripeStyle
    class certificate appleStyle
{% endmermaid %}

</div>

<div class="sap-section">為什麼從 Stripe 取得 CSR</div>

<p class="sap-lead">這筆 Apple Pay 付款由 Stripe 解密，因此要使用處理該筆付款的 Stripe 帳戶所提供的 CSR，讓憑證中的公鑰對應該帳戶保管的私鑰。</p>

<div class="sap-section">取得與提交</div>

<ol class="sap-csr-flow" aria-label="CSR 申請與憑證上傳流程">
<li><span class="sap-csr-num">1</span><span class="sap-csr-place">Apple Developer</span><div class="sap-csr-action"><strong>確認 Merchant ID</strong><p>確認 App 使用的 <code>Apple Merchant ID</code>。</p></div></li>
<li><span class="sap-csr-num">2</span><span class="sap-csr-place">Stripe Dashboard</span><div class="sap-csr-action"><strong>下載 CSR</strong><p>在處理付款的 Stripe 帳戶開啟 <a href="https://dashboard.stripe.com/settings/ios_certificates">iOS Certificate Settings</a>，選擇 <code>Add new application</code>。</p></div></li>
<li><span class="sap-csr-num">3</span><span class="sap-csr-place">Apple Developer</span><div class="sap-csr-action"><strong>簽發付款處理憑證</strong><p>在該 Merchant ID 下建立 <code>Apple Pay Payment Processing Certificate</code>，提交 Stripe 的 CSR。</p></div></li>
<li><span class="sap-csr-num">4</span><span class="sap-csr-place">Stripe Dashboard</span><div class="sap-csr-action"><strong>上傳 .cer</strong><p>下載 Apple 核發的 <code>.cer</code>，上傳回提供 CSR 的 Stripe 帳戶。</p></div></li>
</ol>



<!-- endtab -->

<!-- tab 憑證 -->

## 付款處理憑證

<p class="sap-lead">Apple 為指定的 <code>Merchant ID</code> 簽發 <code>Apple Pay Payment Processing Certificate</code>。下載的 <code>.cer</code> 含有付款資料加密所需的公鑰；對應私鑰由 Stripe 保管。</p>

<div class="sap-section">設定完成前，核對三個位置</div>

<div class="sap-cert-checks">
<div class="sap-cert-check"><strong>iOS App</strong><p>Apple Pay capability 的 <code>Merchant ID</code>，與付款請求使用的一致。</p></div>
<div class="sap-cert-check"><strong>Apple Developer</strong><p>付款處理憑證建立在該 <code>Merchant ID</code> 下，且仍在有效期內。</p></div>
<div class="sap-cert-check"><strong>Stripe Dashboard</strong><p>Apple 核發的 <code>.cer</code> 已上傳到提供 CSR、處理付款的 Stripe 帳戶。</p></div>
</div>

<p class="sap-lead">三處設定核對後，用測試 API keys 執行 Apple Pay 付款，確認 Stripe 能處理付款資料。</p>

<div class="sap-section">到期前更新</div>

<p class="sap-lead">付款處理憑證自啟用起有效 <strong>25 個月</strong>。到期前先讓 Stripe 備好新憑證，再到 Apple 啟用。</p>

<div class="sap-diagram">

{% mermaid %}
flowchart TB
    csr["Stripe：下載新 CSR"] -->|新 CSR| certificate["Apple：簽發並下載新憑證"]
    certificate -->|.cer| upload["Stripe：上傳新憑證，保留舊憑證"]
    upload -->|新舊憑證都在 Stripe| activate["Apple：啟用新憑證"]
    activate -->|約 5 分鐘後| encrypt["Apple：改用新公鑰加密"]
    encrypt --> verify["用測試 API keys 驗證付款"]

    classDef stripeStyle fill:#eeecff,stroke:#635bff,color:#342d80,stroke-width:2px
    classDef appleStyle fill:#eff3fa,stroke:#56729b,color:#243b5a,stroke-width:2px
    classDef checkStyle fill:#f2f4f7,stroke:#758096,color:#344054,stroke-width:2px
    class csr,upload stripeStyle
    class certificate,activate,encrypt appleStyle
    class verify checkStyle
{% endmermaid %}

</div>

<p class="sap-caption">每次更新使用新的 CSR。憑證更新完成後，App 版本維持原樣。</p>

有效期依據 [Apple 付款處理憑證說明](https://developer.apple.com/help/account/capabilities/configure-apple-pay)；切換順序與驗證方式依據 [Stripe 憑證更新建議](https://docs.stripe.com/apple-pay/best-practices#apple-pay-certificate-renewal)。

<div class="sap-section">直接整合 Apple Pay on the Web</div>

<p class="sap-lead">網站直接整合 Apple Pay 時，網站後端或負責商家驗證的一方產生 CSR 並保管私鑰。Apple 核發的 <code>Apple Pay Merchant Identity Certificate</code> 會安裝到網站後端，用於向 Apple 取得付款工作階段。</p>

<div class="sap-diagram sap-certificate-flow">

{% mermaid %}
flowchart LR
    webCsr["網站後端或維運方產生 CSR 與私鑰"] -->|"上傳 CSR"| appleIdentity["Apple Developer 核發商家身分憑證"]
    appleIdentity -->|"下載 .cer 並安裝"| webServer["網站後端搭配私鑰向 Apple 驗證商家身分"]

    classDef appleStyle fill:#eff3fa,stroke:#56729b,color:#243b5a,stroke-width:2px
    classDef neutralStyle fill:#f2f4f7,stroke:#758096,color:#344054,stroke-width:2px
    class appleIdentity appleStyle
    class webCsr,webServer neutralStyle
{% endmermaid %}

</div>

設定方式見 [Apple Pay on the Web](https://developer.apple.com/help/account/capabilities/configure-apple-pay-on-the-web)。

<!-- endtab -->

<!-- tab App 金鑰 -->

## App 金鑰

<p class="sap-lead">香港站的 App 呼叫 <code>GET /webapi/APPNotification/GetMobileAppSettings/{shopId}</code>，從 <code>Data.ExtendInfo.StripeConfiguration.PublishableKey</code> 取得初始化 Stripe SDK 的公開金鑰。</p>

<div class="sap-section">從 shopId 找到 PublishableKey</div>

<div class="sap-key-route" role="img" aria-label="香港站 App 帶 shopId 呼叫 GetMobileAppSettings，服務取得執行時帳戶類型；Standard 使用商店帳號自己的 PublishableKey，Custom 使用平台帳戶共用的 PublishableKey，再回傳 App">
<div class="sap-route-stage"><span class="sap-route-badge">1</span><div><strong>App → GetMobileAppSettings</strong><p>帶入 <code>shopId</code>；香港站才加入 <code>StripeConfiguration</code>。</p></div></div>
<div class="sap-route-arrow" aria-hidden="true">↓</div>
<div class="sap-route-stage"><span class="sap-route-badge">2</span><div><strong>ShopDefault → 執行時 AccountType</strong><p>先依 <code>EnableCustomDate</code> 算出目前使用的帳戶類型。</p></div></div>
<div class="sap-route-fork">
<div><strong>Standard 類型</strong><p>使用商店帳號自己的 PublishableKey：查商店 <code>shopId</code> 的 ShopSecret。</p></div>
<div><strong>Custom 類型</strong><p>使用平台帳戶共用的 PublishableKey：查 <code>ShopId = 0</code> 的 ShopSecret。</p></div>
</div>
<div class="sap-route-arrow" aria-hidden="true">↓</div>
<div class="sap-route-stage"><span class="sap-route-badge">3</span><div><strong>Stripe／{AccountType}PublishableKey → App</strong><p>讀取並解密對應設定鍵，再放入 API 回應。</p></div></div>
</div>

<p class="sap-caption">例如 <code>Standard</code> 查商店自己的 <code>StandardPublishableKey</code>，<code>CustomTest</code> 查平台共用的 <code>CustomTestPublishableKey</code>。找不到設定鍵時，回傳的 <code>PublishableKey</code> 為 <code>null</code>。</p>

<div class="sap-section">API 回傳的四個欄位</div>

<div class="sap-field-grid">
<div class="sap-field"><strong>PublishableKey</strong><p>從 ShopSecret 取得的 <code>pk_*</code>。</p></div>
<div class="sap-field"><strong>MerchantName</strong><p>商店名稱。</p></div>
<div class="sap-field"><strong>MerchantCountryCode</strong><p>商店的 <code>Stripe / CountryCode</code>；缺值時用 <code>HK</code>。</p></div>
<div class="sap-field"><strong>Mode</strong><p>依取得的 PublishableKey 前綴判定。</p></div>
</div>

<div class="sap-section">Mode 怎麼判定</div>

<div class="sap-mode-grid" role="img" aria-label="pk_live_ 對應 Live，pk_test_ 對應 Test；其他或空值讀 Stripe.DefaultMode，未設定時為 Live">
<div><code>pk_live_</code><span>→</span><strong>Live</strong></div>
<div><code>pk_test_</code><span>→</span><strong>Test</strong></div>
<div><code>其他或 null</code><span>→</span><strong>Stripe.DefaultMode</strong><small>未設定時為 Live</small></div>
</div>

<div class="sap-note"><strong>核對實際金鑰。</strong><code>PublishableKey = null</code> 且未設定預設模式時，API 仍會回傳 <code>Mode = Live</code>。付款設定需同時核對 App 的 <code>pk_*</code>、後端的 <code>sk_*</code> 與所屬 Stripe 帳戶。</div>

<details>
<summary>程式碼對照：設定入口與選取規則</summary>

| 位置 | 行為 |
| --- | --- |
| `APPNotificationController.GetMobileAppSettings` | 接收 shopId 並回傳設定 |
| `MobileAppSettingService.GetMobileAppSettings` | 香港站條件及四個回傳欄位 |
| `MobileAppSettingService.GetStripeStaticSetting` | 設定鍵、ShopId 範圍與國別預設值 |
| `MobileAppSettingService.GetStripeMode` | 金鑰前綴與預設模式 |
| `StripeSettingsEntity.GetRuntimeAccountType` | 啟用日期與執行時帳戶類型 |

</details>

<!-- endtab -->

<!-- tab 帳戶與金鑰 -->

## 帳戶與金鑰

<p class="sap-lead">商店設定的 <code>AccountType</code> 會先經過啟用日期判定。App 用執行時類型查 <code>pk_*</code>，後端也依執行時類型選 <code>sk_*</code>。</p>

<div class="sap-section">啟用日期先決定帳戶類型</div>

<div class="sap-key-route" role="img" aria-label="DB 帳戶類型若不是 Custom 就保留；Custom 類型若啟用日期已到便保留，日期缺漏、無法解析或未到時改成 Standard 並移除 Test">
<div class="sap-route-stage"><span class="sap-route-badge">1</span><div><strong>DB 的 AccountType</strong><p>先看類型是否以 <code>Custom</code> 開頭。</p></div></div>
<div class="sap-route-fork">
<div><strong>其他類型</strong><p>維持原本類型。</p></div>
<div><strong>Custom 類型</strong><p>接著核對 <code>EnableCustomDate</code>。</p></div>
</div>
<div class="sap-route-arrow" aria-hidden="true">↓ Custom 類型</div>
<div class="sap-route-fork">
<div><strong>日期已到</strong><p>保留 Custom 類型。</p></div>
<div><strong>未設定、無法解析或未到</strong><p>Custom 改 Standard，並移除 Test。</p></div>
</div>
</div>

<p class="sap-caption">以伺服器的 <code>DateTime.Now</code> 判定；同一個設定物件算出非空結果後，會保留該次結果。</p>

<div class="sap-type-grid">
<div><strong>Custom</strong><p>啟用前 <code>Standard</code><br>啟用後 <code>Custom</code></p></div>
<div><strong>CustomTest</strong><p>啟用前 <code>Standard</code><br>啟用後 <code>CustomTest</code></p></div>
<div><strong>CustomUAT</strong><p>啟用前 <code>StandardUAT</code><br>啟用後 <code>CustomUAT</code></p></div>
<div><strong>CustomUATTest</strong><p>啟用前 <code>StandardUAT</code><br>啟用後 <code>CustomUATTest</code></p></div>
</div>

<div class="sap-section">同一種執行時類型，分別選兩把金鑰</div>

<div class="sap-key-route" role="img" aria-label="同一執行時帳戶類型分成兩條設定路徑：ShopSecret 的 PublishableKey 由 GetMobileAppSettings 回傳給 App；AppSetting 的 secret key 透過 X-Secret 給 PaymentMiddleware">
<div class="sap-route-stage"><span class="sap-route-badge">1</span><div><strong>執行時 AccountType</strong><p>App 與付款請求依同一套類型規則各自選設定。</p></div></div>
<div class="sap-route-arrow" aria-hidden="true">↓</div>
<div class="sap-route-fork">
<div><strong>ShopSecret → App</strong><p><code>{AccountType}PublishableKey</code> 經 <code>GetMobileAppSettings</code> 回傳為 <code>pk_*</code>。</p></div>
<div><strong>AppSetting → PMW</strong><p>對應的 <code>sk_*</code> 經 <code>X-Secret</code> 傳入 PaymentMiddleware。</p></div>
</div>
</div>

<details>
<summary>六種帳戶類型的後端金鑰對照</summary>

下表設定尾碼都接在 `Stripe.` 後面。

| 執行時 AccountType | AppSetting 設定尾碼 |
| --- | --- |
| `Standard` | `StandardAcct.SecretKeys.Live` |
| `StandardUAT` | `StandardUATAcct.SecretKeys.Live` |
| `Custom` | `CustomAcct.SecretKeys.Live` |
| `CustomTest` | `CustomAcct.SecretKeys.Test` |
| `CustomUAT` | `CustomUATAcct.SecretKeys.Live` |
| `CustomUATTest` | `CustomUATAcct.SecretKeys.Test` |
| 未匹配的類型 | `StandardAcct.SecretKeys.Live` |

Standard 與 StandardUAT 的新設定值若為 `null` 或空字串，分別改讀舊設定 `Stripe.Private.Key` 與 `Stripe.Test.Private.Key`。未匹配的類型也沿用 Standard 的退回路徑；Custom 各組直接使用對應設定。

</details>

<div class="sap-section">例子：CustomTest 尚未啟用</div>

<div class="sap-example-route" role="img" aria-label="資料庫 CustomTest 且啟用日期未到，執行時轉成 Standard；App 查 StandardPublishableKey，後端查 StandardAcct.SecretKeys.Live，值缺漏時退回 Stripe.Private.Key">
<div><small>DB 設定</small><strong>CustomTest</strong><span>EnableCustomDate 未到</span></div>
<b aria-hidden="true">→</b>
<div><small>執行時類型</small><strong>Standard</strong></div>
<b aria-hidden="true">→</b>
<div><small>App ／後端</small><strong>StandardPublishableKey</strong><span>Stripe.StandardAcct.SecretKeys.Live<br>無值時讀 Stripe.Private.Key</span></div>
</div>

<p class="sap-caption">設定名稱中的 <code>Test</code> 或 <code>Live</code> 是選取路徑；實際付款模式還要檢查取出的 <code>pk_*</code>、<code>sk_*</code> 與 Stripe 帳戶。</p>

<details>
<summary>程式碼對照：帳戶轉換與後端金鑰</summary>

| 位置 | 行為 |
| --- | --- |
| `StripeSettingsEntity.GetRuntimeAccountType` | 依 Custom 啟用日期轉換類型，並在物件內保留結果 |
| `StripePayChannelService.GetStripeApiKey` | 帳戶類型與後端金鑰設定的對照 |
| `AppSettingsConfigurations` | Standard 新舊設定退回 |
| `StripePayChannelService` 的付款標頭設定 | 將所選金鑰放入 `X-Secret` |

</details>

<div class="sap-section">改進建議</div>

<h3 class="sap-switch-title">現況：帳戶類型由兩個設定算出</h3>

<div class="sap-switch-diagram" role="img" aria-label="資料庫的 AccountType 為 CustomTest，EnableCustomDate 尚未到；兩個設定進入 GetRuntimeAccountType 後得到 Standard，App 取得商店帳戶的公開金鑰，後端取得 Standard 的私密金鑰。啟用日期到了之後，下次重新取得設定才會算成 CustomTest。">
<svg viewBox="0 0 760 260" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
<defs><marker id="sap-switch-current-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0 L8 4 L0 8 Z" fill="#635bff"/></marker></defs>
<g font-family="Arial, 'Noto Sans TC', sans-serif">
<path d="M150 91 H264 M150 177 H228 Q244 177 244 145 H264 M433 127 H496 Q510 127 510 79 H540 M433 127 H496 Q510 127 510 174 H540" fill="none" stroke="#635bff" stroke-width="2.5" marker-end="url(#sap-switch-current-arrow)"/>
<path d="M25 56 Q86 42 148 56 V107 Q86 121 25 107 Z" fill="#f3f0ff" stroke="#8e84d9" stroke-width="2"/>
<ellipse cx="86" cy="56" rx="62" ry="15" fill="#f3f0ff" stroke="#8e84d9" stroke-width="2"/>
<text x="86" y="83" text-anchor="middle" fill="#292746" font-size="14" font-weight="700">AccountType</text><text x="86" y="103" text-anchor="middle" fill="#4b426e" font-size="14">CustomTest</text>
<circle cx="86" cy="176" r="49" fill="#f5f9ff" stroke="#7fa7d0" stroke-width="2"/>
<text x="86" y="171" text-anchor="middle" fill="#292746" font-size="12" font-weight="700">啟用日期</text><text x="86" y="190" text-anchor="middle" fill="#426489" font-size="13">尚未到</text>
<rect x="265" y="83" width="168" height="88" rx="8" fill="#fff" stroke="#8e84d9" stroke-width="2"/>
<text x="349" y="109" text-anchor="middle" fill="#5b5387" font-size="12">GetRuntimeAccountType()</text><text x="349" y="141" text-anchor="middle" fill="#292746" font-size="21" font-weight="700">Standard</text>
<text x="504" y="57" text-anchor="middle" fill="#635bff" font-size="12" font-weight="700">pk_*</text>
<rect x="540" y="41" width="190" height="77" rx="8" fill="#f5f3ff" stroke="#c9c2f1"/>
<text x="556" y="72" fill="#292746" font-size="15" font-weight="700">App</text><text x="556" y="95" fill="#575d6e" font-size="13">商店自己的公開金鑰</text>
<text x="504" y="199" text-anchor="middle" fill="#635bff" font-size="12" font-weight="700">sk_*</text>
<rect x="540" y="135" width="190" height="77" rx="8" fill="#f5f9ff" stroke="#bed2e8"/>
<text x="556" y="165" fill="#292746" font-size="15" font-weight="700">後端</text><text x="556" y="188" fill="#575d6e" font-size="13">Standard 對應金鑰</text>
<text x="26" y="244" fill="#667085" font-size="12">DB 仍寫 CustomTest；日期到後，新取得的設定才會算成 CustomTest。</text>
</g>
</svg>
</div>

<h3 class="sap-switch-title">困擾：切換時間與舊單資料各有一個風險</h3>

<div class="sap-switch-diagram" role="img" aria-label="第一條時間線：App 在啟用前取得 Standard 公開金鑰，啟用時間到了，後端在啟用後取得 CustomTest 私密金鑰，同一筆付款的金鑰可能屬於不同帳戶。第二條資料路徑：若舊付款的付款資訊缺失，現行查詢與取消的帳戶類型預設 Standard，Stripe 子帳戶卻取目前設定，可能與原交易不符。">
<svg viewBox="0 0 760 370" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
<defs><marker id="sap-switch-risk-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0 L8 4 L0 8 Z" fill="#635bff"/></marker></defs>
<g font-family="Arial, 'Noto Sans TC', sans-serif">
<text x="26" y="28" fill="#292746" font-size="15" font-weight="700">新付款｜兩次讀取跨過啟用時間</text>
<path d="M62 103 H697" fill="none" stroke="#635bff" stroke-width="2.5" marker-end="url(#sap-switch-risk-arrow)"/>
<path d="M380 51 V162" fill="none" stroke="#b34f43" stroke-width="2" stroke-dasharray="5 5"/>
<circle cx="107" cy="103" r="6" fill="#635bff"/><circle cx="380" cy="103" r="7" fill="#b34f43"/><circle cx="658" cy="103" r="6" fill="#635bff"/>
<text x="107" y="74" text-anchor="middle" fill="#292746" font-size="14" font-weight="700">App 先讀</text><text x="107" y="133" text-anchor="middle" fill="#5b5387" font-size="13">Standard pk</text>
<text x="380" y="43" text-anchor="middle" fill="#a3443b" font-size="13" font-weight="700">EnableCustomDate 到</text>
<text x="658" y="74" text-anchor="middle" fill="#292746" font-size="14" font-weight="700">後端再讀</text><text x="658" y="133" text-anchor="middle" fill="#5b5387" font-size="13">CustomTest sk</text>
<text x="380" y="167" text-anchor="middle" fill="#a3443b" font-size="13" font-weight="700">同一筆付款，兩把金鑰可能對到不同帳戶</text>
<path d="M26 192 H734" stroke="#dfe3f1" stroke-width="1.5"/>
<text x="26" y="220" fill="#292746" font-size="15" font-weight="700">舊付款｜付款資訊缺失時</text>
<text x="36" y="282" fill="#292746" font-size="14" font-weight="700">付款紀錄</text><text x="36" y="303" fill="#667085" font-size="13">Info 缺失</text>
<path d="M142 281 H253 Q268 281 268 260 H295 M142 281 H253 Q268 281 268 316 H295" fill="none" stroke="#635bff" stroke-width="2.5" marker-end="url(#sap-switch-risk-arrow)"/>
<text x="313" y="266" fill="#4b426e" font-size="13" font-weight="700">帳戶類型 → Standard</text>
<text x="313" y="322" fill="#4b426e" font-size="13" font-weight="700">Stripe 子帳戶 → 目前設定</text>
<path d="M516 260 H563 Q577 260 577 285 H606 M516 316 H563 Q577 316 577 285 H606" fill="none" stroke="#635bff" stroke-width="2.5" marker-end="url(#sap-switch-risk-arrow)"/>
<text x="620" y="279" fill="#a3443b" font-size="13" font-weight="700">可能與原交易</text><text x="620" y="299" fill="#a3443b" font-size="13" font-weight="700">帳戶不符</text>
</g>
</svg>
</div>

<p class="sap-caption">第一條是切換時需防範的風險；第二條的預設值來自現行查詢／取消程式。資料庫只寫 CustomTest 時，還得看啟用日期才能知道目前實際使用的帳戶。</p>

<h3 class="sap-switch-title">改善後：切換目前設定，每筆付款保留自己的版本</h3>

<div class="sap-switch-diagram" role="img" aria-label="切換時間線：切換前目前設定為 Standard，核對 CustomTest 帳戶、金鑰及付款策略後，將目前設定改成 CustomTest。切換前建立的付款 A 保留 Standard 設定版本，切換後仍用 Standard 查詢、取消或退款；切換後建立的付款 B 保留 CustomTest 版本。App 取得公開金鑰時一併取得版本 ID，結帳請求把版本 ID 帶到後端選取同版私密金鑰。">
<svg viewBox="0 0 760 430" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
<defs><marker id="sap-switch-next-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0 L8 4 L0 8 Z" fill="#4879be"/></marker></defs>
<g font-family="Arial, 'Noto Sans TC', sans-serif">
<text x="26" y="36" fill="#292746" font-size="15" font-weight="700">目前收款帳戶</text>
<path d="M140 62 H680" fill="none" stroke="#a9b7cc" stroke-width="2.5" marker-end="url(#sap-switch-next-arrow)"/>
<text x="188" y="57" text-anchor="middle" fill="#285c98" font-size="16" font-weight="700">Standard</text><text x="568" y="57" text-anchor="middle" fill="#4c3fc5" font-size="16" font-weight="700">CustomTest</text>
<path d="M380 34 V330" fill="none" stroke="#8c86b5" stroke-width="2" stroke-dasharray="6 6"/>
<circle cx="380" cy="62" r="9" fill="#635bff"/>
<text x="380" y="102" text-anchor="middle" fill="#4239a1" font-size="13" font-weight="700">後台啟用／排程到時</text><text x="380" y="121" text-anchor="middle" fill="#575d6e" font-size="12">核對帳戶、金鑰與付款策略</text>
<text x="26" y="167" fill="#292746" font-size="15" font-weight="700">付款 A｜切換前建立</text>
<path d="M174 206 H688" fill="none" stroke="#4879be" stroke-width="3" marker-end="url(#sap-switch-next-arrow)"/>
<circle cx="174" cy="206" r="7" fill="#4879be"/>
<text x="174" y="192" text-anchor="middle" fill="#285c98" font-size="13" font-weight="700">保存 Standard 版本 ID</text>
<text x="568" y="194" text-anchor="middle" fill="#285c98" font-size="13" font-weight="700">日後查詢／取消／退款</text><text x="568" y="230" text-anchor="middle" fill="#575d6e" font-size="12">依付款 A 的版本選原帳戶</text>
<text x="26" y="278" fill="#292746" font-size="15" font-weight="700">付款 B｜切換後建立</text>
<path d="M500 306 H688" fill="none" stroke="#635bff" stroke-width="3" marker-end="url(#sap-switch-next-arrow)"/>
<circle cx="500" cy="306" r="7" fill="#635bff"/>
<text x="560" y="290" text-anchor="middle" fill="#4c3fc5" font-size="13" font-weight="700">保存 CustomTest 版本 ID</text>
<text x="568" y="332" text-anchor="middle" fill="#575d6e" font-size="12">後續操作沿用 CustomTest</text>
<path d="M26 351 H734" stroke="#dfe3f1" stroke-width="1.5"/>
<text x="26" y="379" fill="#292746" font-size="14" font-weight="700">每筆新付款的版本如何傳遞</text>
<text x="43" y="405" fill="#285c98" font-size="13">App：pk + 版本 ID</text><text x="298" y="405" fill="#635bff" font-size="17">→</text><text x="339" y="405" fill="#285c98" font-size="13">結帳請求帶版本 ID</text><text x="548" y="405" fill="#635bff" font-size="17">→</text><text x="587" y="405" fill="#285c98" font-size="13">後端：同版 sk</text>
</g>
</svg>
</div>

<ul class="sap-switch-points">
<li>後台與排程走同一段切換流程；設定缺漏時繼續用 Standard，並記錄原因。兩者同時觸發時只切換一次，記錄實際時間。</li>
<li>付款紀錄保存設定版本 ID、付款策略、Stripe 子帳戶與交易識別；金鑰留在受控設定中。已開啟的結帳沿用取得公開金鑰時的版本完成。</li>
</ul>

<h3 class="sap-switch-title">上線前，補齊舊付款的帳戶對照</h3>

<p class="sap-lead">現有付款資訊已保存 <code>AccountType</code>、<code>PaymentFlow</code>、<code>SubAccount</code>。先用這些資料建立舊付款與設定版本的對照；資料缺漏的付款依交易紀錄核對並補齊。仍可能查詢或退款、卻無法確認原帳戶的付款，列入人工處理，完成對照後再啟用切換。</p>

<p class="sap-lead">舊版本的金鑰與帳戶對照要保留到相關付款不再需要查詢、取消或退款。圖中的設定版本、切換流程與舊紀錄補齊都是改進設計；現行程式尚未實作。</p>

<!-- endtab -->

<!-- tab 付款鏈路 -->

## 付款鏈路

<p class="sap-lead">香港站結帳頁與 iOS App 交換 <code>paymentMethodId</code>；mweb 經 PaymentMiddleware 建立 PaymentIntent，成功時把 <code>clientSecret</code> 交回 App。下圖是已核對的成功路徑。</p>

<div class="sap-section">一筆付款的資料交接</div>

<div class="sap-arch" role="img" aria-label="Apple Pay 成功付款的系統交互圖：用戶端包含 iOS App 與 mweb 結帳頁；91APP 服務端包含 mweb API 與 PaymentMiddleware；外部系統為 Stripe。結帳頁呼叫 App 開啟 Apple Pay，App 回傳 paymentMethodId；結帳頁送出付款請求，mweb API 加入 X-Secret 後交給 PaymentMiddleware，PaymentMiddleware 向 Stripe 建立 PaymentIntent；成功結果含 client_secret，沿原路回到結帳頁，再交給 App。">
<svg viewBox="0 0 1140 680" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
<defs>
<marker id="sap-arch-request" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0 L8 4 L0 8 Z" fill="#635bff"/></marker>
<marker id="sap-arch-return" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0 L8 4 L0 8 Z" fill="#4879be"/></marker>
</defs>
<rect x="16" y="17" width="410" height="637" rx="16" fill="#f8f7ff" stroke="#c9c4ed" stroke-width="2"/>
<rect x="437" y="17" width="471" height="637" rx="16" fill="#f5f9ff" stroke="#b7cde8" stroke-width="2"/>
<rect x="919" y="17" width="205" height="637" rx="16" fill="#f7f9fb" stroke="#cbd4df" stroke-width="2"/>
<g font-family="Arial, 'Noto Sans TC', sans-serif" fill="#39455d" font-size="15" font-weight="700">
<text x="33" y="45">用戶端｜iOS App 與 WebView</text>
<text x="453" y="45">91APP 服務端</text>
<text x="935" y="45">外部系統</text>
</g>
<g stroke-width="2">
<rect x="34" y="68" width="169" height="98" rx="12" fill="#fff" stroke="#8f86db"/>
<rect x="239" y="68" width="169" height="98" rx="12" fill="#fff" stroke="#8f86db"/>
<rect x="455" y="68" width="194" height="98" rx="12" fill="#fff" stroke="#82aed9"/>
<rect x="685" y="68" width="205" height="98" rx="12" fill="#fff" stroke="#82aed9"/>
<rect x="937" y="68" width="169" height="98" rx="12" fill="#fff" stroke="#a8b7c9"/>
</g>
<g font-family="Arial, 'Noto Sans TC', sans-serif" text-anchor="middle" fill="#292746">
<text x="118" y="101" font-size="18" font-weight="700">iOS App</text><text x="118" y="126" font-size="13">Stripe SDK · pk_*</text><text x="118" y="147" font-size="12" fill="#667085">公開金鑰由設定 API 取得</text>
<text x="323" y="101" font-size="18" font-weight="700">mweb 結帳頁</text><text x="323" y="126" font-size="13">App 內 WebView</text><text x="323" y="147" font-size="12" fill="#667085">組合付款請求</text>
<text x="552" y="101" font-size="18" font-weight="700">mweb API</text><text x="552" y="126" font-size="13">StripePayChannelService</text><text x="552" y="147" font-size="12" fill="#667085">選 sk_* · 傳 X-Secret</text>
<text x="787" y="101" font-size="18" font-weight="700">PaymentMiddleware</text><text x="787" y="126" font-size="13">Stripe Plugin</text><text x="787" y="147" font-size="12" fill="#667085">套用付款策略</text>
<text x="1021" y="101" font-size="18" font-weight="700">Stripe API</text><text x="1021" y="126" font-size="13">PaymentIntent</text><text x="1021" y="147" font-size="12" fill="#667085">建立與確認</text>
</g>
<g stroke="#c5cbd8" stroke-width="1.5" stroke-dasharray="5 5">
<path d="M118 166 V633 M323 166 V633 M552 166 V633 M787 166 V633 M1021 166 V633"/>
</g>
<g font-family="Arial, 'Noto Sans TC', sans-serif" font-size="13" font-weight="700">
<text x="36" y="193" fill="#4c3fc5">請求 →</text><text x="36" y="424" fill="#285c98">← 回傳</text>
</g>
<g fill="none" stroke="#635bff" stroke-width="2.5" marker-end="url(#sap-arch-request)">
<path d="M315 221 H126"/><path d="M126 266 H315"/><path d="M331 311 H544"/><path d="M560 356 H779"/><path d="M795 401 H1013"/>
</g>
<g fill="none" stroke="#4879be" stroke-width="2.5" marker-end="url(#sap-arch-return)">
<path d="M1013 446 H795"/><path d="M779 491 H560"/><path d="M544 536 H331"/><path d="M315 581 H126"/>
</g>
<g font-family="Arial, 'Noto Sans TC', sans-serif" font-size="13" font-weight="700" text-anchor="middle" stroke="#fff" stroke-width="6" paint-order="stroke" stroke-linejoin="round">
<text x="220" y="211" fill="#4239a1">1  launchApplePay(金額)</text>
<text x="220" y="256" fill="#4239a1">2  SUCCESS · paymentMethodId</text>
<text x="437" y="301" fill="#4239a1">3  結帳請求 · paymentMethodId</text>
<text x="670" y="346" fill="#4239a1">4  payment_method · X-Secret</text>
<text x="904" y="391" fill="#4239a1">5  建立 PaymentIntent · confirm=true</text>
<text x="904" y="436" fill="#285c98">6  status · TransactionId · client_secret</text>
<text x="670" y="481" fill="#285c98">7  Success · client_secret</text>
<text x="437" y="526" fill="#285c98">8  orderData.clientSecret</text>
<text x="220" y="571" fill="#285c98">9  setStripeClientSecret</text>
</g>
<g font-family="Arial, 'Noto Sans TC', sans-serif" font-size="12" fill="#667085"><text x="36" y="632">紫色：建立付款　　藍色：成功結果回傳</text></g>
</svg>
</div>

<p class="sap-caption">第 2 步僅在 App 回呼為 <code>SUCCESS</code> 且 PSP 為 PaymentMiddleware 時繼續。第 6 步的 <code>PaymentIntent.status=succeeded</code> 才會回傳 <code>Success</code>。交接止於 <code>jsi.setStripeClientSecret({ clientSecret })</code>；原生 App 收到後的處理尚未核對。</p>

<details>
<summary>欄位如何在結帳請求中改名</summary>

| 交接位置 | 欄位 |
| --- | --- |
| App → 結帳頁 | `paymentMethodId` |
| 結帳頁 → mweb | `paymentMiddlewareCreditCardInfo.extendInfo.paymentMethodId` |
| mweb → PMW | `ExtendInfo.payment_method` |
| PMW → mweb | `ExtendInfo.client_secret` |
| mweb → 結帳頁 → App | `orderData.extendInfo.clientSecret` → `jsi.setStripeClientSecret` |

此付款分支的卡號、有效期與 CVV 欄位在結帳請求中為空字串。

</details>

<div class="sap-section">付款策略決定商家帳戶怎麼帶入</div>

| 策略 | 帳戶資料送到 Stripe 的位置 |
| --- | --- |
| `DirectCharge` | `Stripe-Account` header |
| `DestinationCharge` | `transfer_data[destination]` 與 `on_behalf_of` |

<p class="sap-caption">兩種策略都帶入 <code>application_fee_amount</code>，並以 <code>POST /v1/payment_intents</code> 建立 PaymentIntent。<a href="https://docs.stripe.com/api/payment_intents/create">Stripe PaymentIntent 建立 API</a>。</p>

<div class="sap-section">每個成功訊號各表示什麼</div>

<div class="sap-signal-grid">
<div><small>App 回呼</small><strong>SUCCESS</strong><p>結帳頁繼續組合並送出付款請求。</p></div>
<div><small>PMW 建立付款</small><strong>Success</strong><p>收到的 <code>PaymentIntent.status</code> 是 <code>succeeded</code>。</p></div>
<div><small>PMW 查詢付款</small><strong>Success</strong><p>查詢時 Stripe 回傳 <code>status=succeeded</code>；商城訂單狀態另由訂單資料核對。</p></div>
</div>

<p class="sap-lead"><code>StripePlugin.GetMobileWalletThirdPartyPayResponseEntity</code> 以 <code>status == succeeded</code> 決定建立付款的回傳碼。Stripe API 拋出 <code>ApiException</code> 時回傳 <code>Failed</code> 與錯誤訊息；其他未預期例外記錄後拋出。</p>

<details>
<summary>查詢付款時的狀態對照</summary>

| Stripe 狀態／條件 | 此版 PMW 查詢回應 |
| --- | --- |
| `succeeded` | `Success` |
| `requires_payment_method` 且有 `last_payment_error` | `Failed`，附錯誤資訊 |
| `requires_action`、`requires_confirmation`，或沒有付款錯誤的 `requires_payment_method` | `WaitingToPay` |
| 其他狀態 | `UnhandledException` |

這是 `StripePlugin.GetThirdPartyQueryPaymentDetail` 的映射。商城訂單如何根據查詢結果更新，以及補查或通知的觸發方式，需沿訂單流程另行核對。

</details>

<div class="sap-note"><strong>clientSecret 的紀錄需修正。</strong><code>StripePayChannelService.RetrieveApplePayClientSecret</code> 目前會在 Info log 記錄完整 <code>clientSecret</code>；建議移除或遮蔽。<a href="https://docs.stripe.com/api/payment_intents/object#payment_intent_object-client_secret">Stripe 的 client_secret 保護說明</a>。</div>

<details>
<summary>程式碼對照：付款請求與結果回傳</summary>

| 程式位置 | 核對內容 |
| --- | --- |
| `CartClientApp/src/pages/checkout/index.tsx` | App 回呼與 `paymentMethodId` |
| `StripePayChannelService.GetMobileWalletPayExtendInfo` | 付款方式、策略、帳戶與費用 |
| `StripePlugin.Pay` | 行動錢包分支與例外處理 |
| `DirectChargePaymentFlowStrategy.ProcessMobileWalletPayment` | PaymentIntent 與子帳戶 header |
| `DestinationChargePaymentFlowStrategy.ProcessMobileWalletPayment` | PaymentIntent 與款項目的帳戶 |
| `StripePlugin.GetMobileWalletThirdPartyPayResponseEntity` | `status`、`TransactionId`、`client_secret` 與回傳碼 |
| `StripePayChannelService.RetrieveApplePayClientSecret` | 轉存 `clientSecret`，目前含 Info log |
| `CartClientApp/src/providers/checkout.provider.tsx` | `jsi.setStripeClientSecret` |
| `StripePlugin.GetThirdPartyQueryPaymentDetail` | 查詢結果的狀態映射 |

</details>

<!-- endtab -->
{% endtabs %}


