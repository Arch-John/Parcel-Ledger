[parcel-ledger-pwa (1).html](https://github.com/user-attachments/files/29078269/parcel-ledger-pwa.1.html)
# Parcel-Ledger
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Parcel Ledger">
<meta name="theme-color" content="#222C1F">
<title>Parcel Ledger</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=Space+Mono:wght@400;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<!-- Inline manifest via JS blob — no separate manifest.json file needed -->
<script>
(function(){
  const manifest = {
    name: "Parcel Ledger",
    short_name: "Parcel",
    description: "Every delivery, counted. Every peso, computed.",
    start_url: ".",
    display: "standalone",
    background_color: "#F2ECDD",
    theme_color: "#222C1F",
    icons: [
      { src: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='36' fill='%23222C1F'/%3E%3Cpath d='M40 80 96 52 152 80 96 108 40 80Z' stroke='%23F2ECDD' stroke-width='6' fill='none' stroke-linejoin='round'/%3E%3Cpath d='M40 80v60L96 168l56-28V80' stroke='%23F2ECDD' stroke-width='6' fill='none' stroke-linejoin='round'/%3E%3Cpath d='M96 108v60' stroke='%23F2ECDD' stroke-width='6' stroke-linecap='round'/%3E%3C/svg%3E", sizes: "192x192", type: "image/svg+xml", purpose: "any maskable" },
      { src: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%23222C1F'/%3E%3Cpath d='M108 213 256 140 404 213 256 286 108 213Z' stroke='%23F2ECDD' stroke-width='14' fill='none' stroke-linejoin='round'/%3E%3Cpath d='M108 213v160L256 446l148-73V213' stroke='%23F2ECDD' stroke-width='14' fill='none' stroke-linejoin='round'/%3E%3Cpath d='M256 286v160' stroke='%23F2ECDD' stroke-width='14' stroke-linecap='round'/%3E%3C/svg%3E", sizes: "512x512", type: "image/svg+xml", purpose: "any maskable" }
    ]
  };
  const blob = new Blob([JSON.stringify(manifest)], {type:'application/json'});
  const url = URL.createObjectURL(blob);
  const link = document.createElement('link');
  link.rel = 'manifest';
  link.href = url;
  document.head.appendChild(link);
})();
</script>

<style>
:root{
  --paper:#F2ECDD;
  --paper-card:#FFFDF6;
  --ink:#222C1F;
  --ink-soft:#5B5546;
  --line:#CBBF9E;
  --cod:#B83A24;
  --paid:#3F6B4D;
  --warn:#9A6B12;
  --gold:#8C5E10;
  --gold-bg:#F8ECCF;
  --gold-line:#E2C988;
  --safe-bottom: env(safe-area-inset-bottom, 0px);
}
*{box-sizing:border-box; -webkit-tap-highlight-color:transparent;}
html,body{margin:0;padding:0;}
body{
  background:var(--paper);
  background-image:radial-gradient(rgba(34,44,31,0.05) 1px, transparent 1px);
  background-size:14px 14px;
  color:var(--ink);
  font-family:'Inter',-apple-system,BlinkMacSystemFont,sans-serif;
  min-height:100vh;
  padding:20px 16px calc(60px + var(--safe-bottom));
  padding-top:calc(20px + env(safe-area-inset-top, 0px));
}
.wrap{max-width:480px; margin:0 auto;}

/* ── Header ── */
.brand{display:flex;align-items:center;gap:12px;margin-bottom:6px;}
.badge{
  width:40px;height:40px;border-radius:9px;background:var(--ink);
  flex-shrink:0;display:flex;align-items:center;justify-content:center;
}
h1{font-family:'Archivo Black',sans-serif;font-size:24px;line-height:1;margin:0;letter-spacing:-0.01em;}
.tagline{font-size:12px;color:var(--ink-soft);margin:3px 0 0;}
.rule{border:none;border-top:2px solid var(--ink);border-bottom:1px solid var(--ink);height:3px;margin:14px 0 0;}

/* ── Install banner ── */
.install-banner{
  margin-top:12px;
  background:var(--ink);
  color:var(--paper);
  border-radius:10px;
  padding:11px 14px;
  display:flex;
  align-items:center;
  gap:10px;
  font-size:12.5px;
  animation:rise 0.3s ease-out;
}
.install-banner p{margin:0;flex:1;line-height:1.4;}
.install-banner strong{font-weight:700;}
.install-btn{
  background:var(--gold-bg);
  color:var(--gold);
  border:none;
  border-radius:7px;
  padding:7px 12px;
  font-family:'Inter',sans-serif;
  font-weight:700;
  font-size:12px;
  cursor:pointer;
  white-space:nowrap;
  flex-shrink:0;
}
.install-close{
  background:none;border:none;color:var(--paper);opacity:0.6;
  cursor:pointer;font-size:18px;padding:2px 4px;flex-shrink:0;
}

/* ── Hero pay card ── */
.card{background:var(--paper-card);border:1px solid var(--line);border-radius:12px;box-shadow:0 2px 6px rgba(34,44,31,0.06);}
.hero{
  margin-top:18px;background:var(--gold-bg);border:1px solid var(--gold-line);
  border-radius:12px;padding:18px 18px 16px;box-shadow:0 2px 6px rgba(140,94,16,0.10);
}
.hero-eyebrow{font-family:'Space Mono',monospace;font-size:11px;letter-spacing:0.16em;text-transform:uppercase;color:var(--gold);margin:0 0 2px;}
.hero-total{font-family:'Archivo Black',sans-serif;font-size:42px;color:var(--ink);margin:0 0 14px;transition:transform 0.18s ease;}
.hero-total.pulse{transform:scale(1.04);}
@media (prefers-reduced-motion:reduce){.hero-total{transition:none;}.hero-total.pulse{transform:none;}}

.ledger-line{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:9px 0;border-top:1px dashed var(--gold-line);font-size:13.5px;}
.ledger-line:first-of-type{border-top:none;}
.ll-label{color:var(--ink-soft);flex-shrink:0;}
.ll-mid{display:flex;align-items:center;gap:8px;flex-shrink:0;}
.ll-value{font-family:'Space Mono',monospace;font-weight:700;text-align:right;}

.stepper{display:flex;align-items:center;border:1px solid var(--gold-line);border-radius:7px;overflow:hidden;background:var(--paper-card);}
.stepper button{border:none;background:none;width:36px;height:36px;font-family:'Inter',sans-serif;font-size:18px;color:var(--gold);cursor:pointer;display:flex;align-items:center;justify-content:center;}
.stepper button:active{background:var(--gold-bg);}
.stepper input{width:44px;border:none;border-left:1px solid var(--gold-line);border-right:1px solid var(--gold-line);text-align:center;font-family:'Space Mono',monospace;font-weight:700;font-size:14px;padding:6px 0;background:var(--paper-card);color:var(--ink);}
.stepper input:focus{outline:2px solid var(--gold);outline-offset:-1px;}
.stepper input::-webkit-outer-spin-button,.stepper input::-webkit-inner-spin-button{-webkit-appearance:none;margin:0;}

.total-row{border-top:2px solid var(--ink);margin-top:4px;padding-top:10px;display:flex;justify-content:space-between;align-items:baseline;}
.total-row .ll-label{font-family:'Archivo Black',sans-serif;color:var(--ink);font-size:13px;letter-spacing:0.02em;}
.total-row .ll-value{font-size:18px;}
.big-warn{font-size:11.5px;color:var(--warn);margin:6px 0 0;}

/* ── Date pill ── */
.date-strip{
  margin-top:14px;
  display:flex;align-items:center;justify-content:space-between;gap:10px;
}
.date-label{font-family:'Space Mono',monospace;font-size:11px;letter-spacing:0.1em;text-transform:uppercase;color:var(--ink-soft);}
.date-val{font-family:'Space Mono',monospace;font-size:12px;color:var(--ink);font-weight:700;}
.reset-day-btn{
  font-size:11.5px;color:var(--cod);background:none;border:1px solid var(--cod);
  border-radius:6px;padding:4px 10px;cursor:pointer;font-family:'Inter',sans-serif;
}

/* ── Drop zone ── */
.section-label{font-family:'Space Mono',monospace;font-size:11px;letter-spacing:0.12em;text-transform:uppercase;color:var(--ink-soft);margin:22px 0 8px;}


.toolbar{display:flex;justify-content:flex-end;margin-top:8px;}
.clear-btn{font-size:12px;color:var(--ink-soft);background:none;border:none;text-decoration:underline;cursor:pointer;padding:4px;}
.clear-btn:disabled{opacity:0.3;cursor:default;text-decoration:none;}

/* ── Ledger rows ── */
.ledger{display:flex;flex-direction:column;}
.ticket{
  background:var(--paper-card);border:1px solid var(--line);border-radius:8px;
  padding:12px 14px;margin-bottom:9px;display:flex;align-items:center;gap:11px;
  animation:rise 0.22s ease-out;
}
@keyframes rise{from{opacity:0;transform:translateY(5px);}to{opacity:1;transform:translateY(0);}}
@media (prefers-reduced-motion:reduce){.ticket{animation:none;}}
.thumb{width:54px;height:54px;border-radius:6px;object-fit:cover;border:1px solid var(--line);flex-shrink:0;background:var(--paper);}
.info{flex:1;min-width:0;}
.tracking{font-family:'Space Mono',monospace;font-size:12px;font-weight:700;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.name{font-size:12.5px;color:var(--ink-soft);margin-top:2px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.status-col{text-align:right;flex-shrink:0;}
.stamp{
  display:inline-block;font-family:'Archivo Black',sans-serif;font-size:10.5px;letter-spacing:0.06em;
  padding:3px 9px;border:2px solid currentColor;border-radius:7px 13px 9px 15px;transform:rotate(-6deg);
}
.stamp.cod{color:var(--cod);}
.stamp.paid{color:var(--paid);}
.amount{display:block;font-family:'Space Mono',monospace;font-weight:700;font-size:13px;color:var(--cod);margin-top:5px;}
.remove{background:none;border:none;color:var(--ink-soft);cursor:pointer;font-size:16px;line-height:1;padding:6px;flex-shrink:0;}
.loading-row .info{color:var(--ink-soft);font-size:13px;display:flex;align-items:center;gap:6px;}
.spinner{width:14px;height:14px;border:2px solid var(--line);border-top-color:var(--ink-soft);border-radius:50%;display:inline-block;animation:spin 0.8s linear infinite;flex-shrink:0;}
@keyframes spin{to{transform:rotate(360deg);}}
@media (prefers-reduced-motion:reduce){.spinner{animation:none;}}
.error-row .info{color:var(--warn);font-size:13px;}
.retry{font-size:11.5px;color:var(--warn);background:none;border:1px solid var(--warn);border-radius:5px;padding:4px 10px;cursor:pointer;margin-left:8px;font-family:'Inter',sans-serif;}
.empty{text-align:center;color:var(--ink-soft);font-size:13px;padding:22px 0 6px;}

/* ── Manual entry ── */
.manual-toggle{
  margin-top:6px;text-align:center;
}
.manual-toggle button{
  background:none;border:none;font-size:12px;color:var(--ink-soft);text-decoration:underline;cursor:pointer;
}
.manual-form{
  background:var(--paper-card);border:1px solid var(--line);border-radius:10px;padding:14px 14px 12px;margin-top:8px;
  display:none;
}
.manual-form.open{display:block;}
.mf-row{display:flex;flex-direction:column;gap:5px;margin-bottom:10px;}
.mf-row label{font-size:11.5px;color:var(--ink-soft);font-weight:600;}
.mf-row input{
  border:1px solid var(--line);border-radius:7px;padding:9px 10px;font-family:'Space Mono',monospace;
  font-size:13px;background:var(--paper);color:var(--ink);width:100%;
}
.mf-row input:focus{outline:2px solid var(--gold);outline-offset:-1px;}
.mf-check-row{display:flex;align-items:center;gap:8px;margin-bottom:10px;}
.mf-check-row label{font-size:13px;color:var(--ink);cursor:pointer;}
.mf-check-row input[type=checkbox]{width:18px;height:18px;accent-color:var(--cod);cursor:pointer;}
.add-manual-btn{
  background:var(--ink);color:var(--paper);border:none;border-radius:8px;width:100%;
  padding:11px;font-family:'Archivo Black',sans-serif;font-size:13.5px;letter-spacing:0.02em;cursor:pointer;
}
.add-manual-btn:active{opacity:0.85;}

/* ── Collections ── */
.collections{margin-top:22px;padding:14px 16px;}
.collections-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.stat-label{font-family:'Space Mono',monospace;font-size:10px;letter-spacing:0.1em;text-transform:uppercase;color:var(--ink-soft);margin:0 0 4px;}
.stat-value{font-family:'Archivo Black',sans-serif;font-size:20px;margin:0;}
.stat-value.cod-num{color:var(--cod);}
.stat-value.salary-num{color:var(--gold);}
.stat-amount{font-family:'Space Mono',monospace;font-size:12px;color:var(--ink-soft);margin-top:2px;}
.collections-note{font-size:11px;color:var(--ink-soft);margin:12px 0 0;padding-top:10px;border-top:1px dashed var(--line);}

/* ── Export bar ── */
.export-bar{margin-top:16px;display:flex;gap:8px;}
.export-btn{
  flex:1;padding:11px;border-radius:8px;font-family:'Archivo Black',sans-serif;font-size:12.5px;
  letter-spacing:0.02em;cursor:pointer;border:1.5px solid var(--ink);background:none;color:var(--ink);
  display:flex;align-items:center;justify-content:center;gap:6px;
}
.export-btn:active{background:var(--paper);}
.export-btn.primary{background:var(--ink);color:var(--paper);}

/* ── Offline toast ── */
.toast{
  position:fixed;bottom:calc(18px + var(--safe-bottom));left:50%;transform:translateX(-50%) translateY(20px);
  background:var(--ink);color:var(--paper);border-radius:20px;padding:9px 18px;
  font-size:12.5px;white-space:nowrap;opacity:0;transition:opacity 0.2s,transform 0.2s;pointer-events:none;z-index:100;
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

/* ── Offline badge ── */
.offline-badge{
  display:inline-flex;align-items:center;gap:4px;font-size:11px;font-family:'Space Mono',monospace;
  color:var(--warn);margin-left:10px;
}
.offline-dot{width:7px;height:7px;border-radius:50%;background:var(--warn);}

@media (max-width:400px){
  h1{font-size:20px;}
  .hero-total{font-size:34px;}
  .thumb{width:46px;height:46px;}
}

/* ── Upload buttons ── */
.upload-btns{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:10px;
  margin-top:0;
}
.upload-choice{
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:8px;
  background:var(--paper-card);
  border:1.5px dashed var(--line);
  border-radius:10px;
  padding:20px 10px;
  cursor:pointer;
  font-size:13.5px;
  font-weight:600;
  color:var(--ink);
  transition:background 0.15s, border-color 0.15s;
  user-select:none;
}
.upload-choice:active{background:var(--gold-bg); border-color:var(--gold);}
.upload-choice svg{opacity:0.75;}
#fileGallery, #fileCamera{display:none;}
</style>
</head>
<body>
<div class="wrap">

  <!-- Header -->
  <div class="brand">
    <div class="badge">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#F2ECDD" stroke-width="1.8">
        <path d="M3 7.5 12 3l9 4.5-9 4.5-9-4.5Z" stroke-linejoin="round"/>
        <path d="M3 7.5v9L12 21l9-4.5v-9" stroke-linejoin="round"/>
        <path d="M12 12v9"/>
      </svg>
    </div>
    <div>
      <h1>Parcel ledger <span class="offline-badge" id="offlineBadge" style="display:none;"><span class="offline-dot"></span>Offline</span></h1>
      <p class="tagline">Every delivery, counted. Every peso, computed.</p>
    </div>
  </div>
  <hr class="rule">

  <!-- Install banner (shown when installable) -->
  <div class="install-banner" id="installBanner" style="display:none;">
    <p><strong>Add to home screen</strong> for full offline use — works like a real app.</p>
    <button class="install-btn" id="installBtn">Install</button>
    <button class="install-close" id="installClose" aria-label="Dismiss">×</button>
  </div>

  <!-- Hero pay card -->
  <div class="hero">
    <p class="hero-eyebrow">Today's pay</p>
    <p class="hero-total" id="heroTotal">₱0</p>
    <div class="ledger-line">
      <span class="ll-label">Parcels delivered</span>
      <div class="ll-mid"><span id="parcelCountLabel">0</span><span class="ll-label">× ₱10</span></div>
      <span class="ll-value" id="baseValue">₱0</span>
    </div>
    <div class="ledger-line">
      <span class="ll-label">Big parcels</span>
      <div class="ll-mid">
        <div class="stepper">
          <button type="button" id="bigMinus" aria-label="Decrease">−</button>
          <input type="number" id="bigInput" value="0" min="0" step="1" inputmode="numeric" aria-label="Big parcels">
          <button type="button" id="bigPlus" aria-label="Increase">+</button>
        </div>
        <span class="ll-label">× ₱5 bonus</span>
      </div>
      <span class="ll-value" id="bigValue">₱0</span>
    </div>
    <div class="total-row">
      <span class="ll-label">Total salary</span>
      <span class="ll-value" id="totalEcho">₱0</span>
    </div>
    <p class="big-warn" id="bigWarn" style="display:none;">Big parcel count exceeds total deliveries.</p>
  </div>

  <!-- Date strip -->
  <div class="date-strip">
    <span class="date-label">Date</span>
    <span class="date-val" id="dateVal"></span>
    <button class="reset-day-btn" id="resetDayBtn">New day →</button>
  </div>

  <!-- Add parcel -->
  <p class="section-label">Add a delivered parcel</p>
  <div class="upload-btns">
    <label class="upload-choice" for="fileGallery">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="M21 15l-5-5L5 21"/></svg>
      From gallery
    </label>
    <input type="file" id="fileGallery" accept="image/*" multiple>

    <label class="upload-choice" for="fileCamera">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
      Take photo
    </label>
    <input type="file" id="fileCamera" accept="image/*" capture="environment">
  </div>

  <!-- Manual entry -->
  <div class="manual-toggle">
    <button id="manualToggleBtn">+ Add manually (no photo)</button>
  </div>
  <div class="manual-form" id="manualForm">
    <div class="mf-row">
      <label for="mfTracking">Tracking / Order #</label>
      <input type="text" id="mfTracking" placeholder="e.g. J3Z0012345678" inputmode="text" autocomplete="off" spellcheck="false">
    </div>
    <div class="mf-row">
      <label for="mfReceiver">Receiver name</label>
      <input type="text" id="mfReceiver" placeholder="e.g. Juan Dela Cruz">
    </div>
    <div class="mf-check-row">
      <input type="checkbox" id="mfIsCod">
      <label for="mfIsCod">COD parcel</label>
    </div>
    <div class="mf-row" id="mfAmountRow" style="display:none;">
      <label for="mfAmount">COD amount (₱)</label>
      <input type="number" id="mfAmount" placeholder="0" min="0" inputmode="decimal">
    </div>
    <button class="add-manual-btn" id="addManualBtn">Add to ledger</button>
  </div>

  <div class="toolbar"><button class="clear-btn" id="clearBtn" disabled>Clear all</button></div>

  <!-- Delivery log -->
  <p class="section-label">Delivery log</p>
  <div class="ledger" id="ledger"></div>
  <p class="empty" id="emptyMsg">No parcels logged yet.</p>

  <!-- Collections -->
  <div class="card collections">
    <p class="section-label" style="margin-top:0;">Cash to remit</p>
    <div class="collections-grid">
      <div>
        <p class="stat-label">COD parcels</p>
        <p class="stat-value cod-num" id="statCodCount">0</p>
        <p class="stat-amount" id="statCodAmount">₱0 to collect</p>
      </div>
      <div>
        <p class="stat-label">Delivery salary</p>
        <p class="stat-value salary-num" id="statSalaryTotal">₱0</p>
        <p class="stat-amount">your pay today</p>
      </div>
    </div>
    <p class="collections-note">COD cash is collected from customers and remitted to the company — it stays separate from your delivery salary, shown here for quick reference.</p>
  </div>

  <!-- Export -->
  <div class="export-bar">
    <button class="export-btn primary" id="copyBtn">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
      Copy summary
    </button>
    <button class="export-btn" id="shareBtn">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 12v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8M16 6l-4-4-4 4M12 2v13"/></svg>
      Share
    </button>
  </div>

</div>

<div class="toast" id="toast"></div>

<script>
// ── State ──────────────────────────────────────────────────────────────────
let entries = [];
let nextId = 1;
const STORAGE_KEY = 'parcel-ledger-v1';

// ── Persistence ────────────────────────────────────────────────────────────
function save(){
  try{
    const data = { entries, nextId, bigCount: bigInput.value, date: todayStr() };
    localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
  }catch(e){}
}
function load(){
  try{
    const raw = localStorage.getItem(STORAGE_KEY);
    if(!raw) return;
    const data = JSON.parse(raw);
    // Only restore if same day
    if(data.date === todayStr()){
      entries = data.entries || [];
      nextId = data.nextId || 1;
      bigInput.value = data.bigCount || 0;
    }
  }catch(e){}
}
function clearData(){
  entries = [];
  nextId = 1;
  bigInput.value = 0;
  save();
}

// ── Helpers ────────────────────────────────────────────────────────────────
function todayStr(){
  return new Date().toLocaleDateString('en-PH', {year:'numeric',month:'2-digit',day:'2-digit'});
}
function formatPeso(n){
  return '₱' + Number(n).toLocaleString('en-PH', {maximumFractionDigits:2});
}
function escapeHtml(str){
  if(str===null||str===undefined) return '';
  return String(str).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'), 2200);
}

// ── DOM refs ───────────────────────────────────────────────────────────────
const ledgerEl   = document.getElementById('ledger');
const emptyMsg   = document.getElementById('emptyMsg');
const clearBtn   = document.getElementById('clearBtn');
const bigInput   = document.getElementById('bigInput');
const bigWarn    = document.getElementById('bigWarn');
const heroTotal  = document.getElementById('heroTotal');
const dateVal    = document.getElementById('dateVal');

// ── Date display ───────────────────────────────────────────────────────────
dateVal.textContent = new Date().toLocaleDateString('en-PH',{weekday:'short',year:'numeric',month:'short',day:'numeric'});

document.getElementById('resetDayBtn').addEventListener('click', ()=>{
  if(!confirm('Start a new day? This will clear all logged parcels and reset the count.')) return;
  clearData();
  render();
  showToast('New day started ✓');
});

// ── Upload buttons ─────────────────────────────────────────────────────────
document.getElementById('fileGallery').addEventListener('change',e=>{
  addFiles(Array.from(e.target.files));
  e.target.value='';
});
document.getElementById('fileCamera').addEventListener('change',e=>{
  addFiles(Array.from(e.target.files));
  e.target.value='';
});

// ── Clear ──────────────────────────────────────────────────────────────────
clearBtn.addEventListener('click',()=>{
  if(!confirm('Remove all logged parcels?')) return;
  entries=[];
  save();
  render();
});

// ── Stepper ───────────────────────────────────────────────────────────────
bigInput.addEventListener('input',()=>{updateSalary();save();});
document.getElementById('bigMinus').addEventListener('click',()=>{
  bigInput.value=Math.max(0,(parseInt(bigInput.value,10)||0)-1);
  updateSalary();save();
});
document.getElementById('bigPlus').addEventListener('click',()=>{
  bigInput.value=(parseInt(bigInput.value,10)||0)+1;
  updateSalary();save();
});

// ── Manual entry ───────────────────────────────────────────────────────────
const manualForm = document.getElementById('manualForm');
document.getElementById('manualToggleBtn').addEventListener('click',()=>{
  manualForm.classList.toggle('open');
});
document.getElementById('mfIsCod').addEventListener('change',function(){
  document.getElementById('mfAmountRow').style.display = this.checked ? 'flex' : 'none';
});
document.getElementById('addManualBtn').addEventListener('click',()=>{
  const tracking = document.getElementById('mfTracking').value.trim();
  const receiver = document.getElementById('mfReceiver').value.trim();
  const isCod    = document.getElementById('mfIsCod').checked;
  const amount   = isCod ? (parseFloat(document.getElementById('mfAmount').value)||0) : null;

  if(!tracking && !receiver){
    showToast('Please enter at least a tracking # or name.');
    return;
  }
  const entry = {
    id: nextId++,
    dataUrl: null,
    status: 'done',
    tracking: tracking || null,
    receiver: receiver || null,
    isCod: isCod && amount > 0,
    amount: (isCod && amount > 0) ? amount : null,
    errorMsg: '',
    manual: true
  };
  entries.push(entry);
  // Reset form
  document.getElementById('mfTracking').value='';
  document.getElementById('mfReceiver').value='';
  document.getElementById('mfIsCod').checked=false;
  document.getElementById('mfAmount').value='';
  document.getElementById('mfAmountRow').style.display='none';
  manualForm.classList.remove('open');
  save();
  render();
  showToast('Parcel added ✓');
});

// ── File processing ────────────────────────────────────────────────────────
function addFiles(files){
  files.forEach(file=>{
    const reader = new FileReader();
    reader.onload = ()=>{
      const entry = {
        id:nextId++, mediaType:file.type||'image/jpeg', dataUrl:reader.result,
        status:'loading', tracking:null, receiver:null, isCod:false, amount:null, errorMsg:'', manual:false
      };
      entries.push(entry);
      save();
      render();
      processEntry(entry);
    };
    reader.readAsDataURL(file);
  });
}

async function processEntry(entry){
  if(!navigator.onLine){
    entry.status='error';
    entry.errorMsg='No internet — add details manually or retry when online.';
    save();render();return;
  }
  try{
    const base64=entry.dataUrl.split(',')[1];
    const res=await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify({
        model:'claude-sonnet-4-6',
        max_tokens:300,
        system:"You are an OCR data-extraction engine for screenshots of a Philippine parcel delivery app's 'Order Info' screen. From the image, extract exactly: the tracking/order number shown near the top, the receiver's name under 'Receiver Information', and the COD amount if a 'COD' badge or 'COD Amount' field is visible anywhere on the screen. If there is no COD badge or COD Amount field, the parcel is already paid and cod_amount must be null. Respond with ONLY a raw JSON object and nothing else, no markdown, no code fences, no commentary, in exactly this shape: {\"tracking_number\": string|null, \"receiver_name\": string|null, \"cod_amount\": number|null}. cod_amount must be a plain number with no commas or currency symbols.",
        messages:[{role:'user',content:[
          {type:'image',source:{type:'base64',media_type:entry.mediaType,data:base64}},
          {type:'text',text:'Extract the fields from this Order Info screenshot.'}
        ]}]
      })
    });
    if(!res.ok) throw new Error('HTTP '+res.status);
    const data=await res.json();
    const textBlock=(data.content||[]).find(b=>b.type==='text');
    if(!textBlock) throw new Error('No text block');
    const parsed=JSON.parse(textBlock.text.replace(/```json|```/g,'').trim());
    entry.tracking=parsed.tracking_number||null;
    entry.receiver=parsed.receiver_name||null;
    entry.amount=(typeof parsed.cod_amount==='number')?parsed.cod_amount:null;
    entry.isCod=entry.amount!==null&&entry.amount>0;
    entry.status='done';
  }catch(err){
    entry.status='error';
    entry.errorMsg=navigator.onLine?"Couldn't read this screenshot":"No internet — retry when online.";
  }
  save();render();
}

function removeEntry(id){
  const idx=entries.findIndex(e=>e.id===id);
  if(idx!==-1) entries.splice(idx,1);
  save();render();
}
function retryEntry(id){
  const entry=entries.find(e=>e.id===id);
  if(!entry) return;
  entry.status='loading';entry.errorMsg='';
  save();render();
  processEntry(entry);
}

// ── Render ─────────────────────────────────────────────────────────────────
function render(){
  ledgerEl.innerHTML='';
  emptyMsg.style.display=entries.length===0?'block':'none';
  clearBtn.disabled=entries.length===0;

  entries.slice().reverse().forEach(entry=>{
    const row=document.createElement('div');
    row.className='ticket';

    const thumbHtml = entry.dataUrl
      ? `<img class="thumb" src="${entry.dataUrl}" alt="" loading="lazy">`
      : `<div class="thumb" style="display:flex;align-items:center;justify-content:center;font-size:22px;">📦</div>`;

    if(entry.status==='loading'){
      row.classList.add('loading-row');
      row.innerHTML=`${thumbHtml}<div class="info"><span class="spinner"></span>Reading manifest…</div><button class="remove" data-id="${entry.id}" aria-label="Remove">✕</button>`;
    }else if(entry.status==='error'){
      row.classList.add('error-row');
      row.innerHTML=`${thumbHtml}<div class="info">${escapeHtml(entry.errorMsg)}<button class="retry" data-retry="${entry.id}">Retry</button></div><button class="remove" data-id="${entry.id}" aria-label="Remove">✕</button>`;
    }else{
      const stampHtml=entry.isCod
        ?`<span class="stamp cod">COD</span><span class="amount">${formatPeso(entry.amount)}</span>`
        :`<span class="stamp paid">PAID</span>`;
      row.innerHTML=`
        ${thumbHtml}
        <div class="info">
          <div class="tracking">${escapeHtml(entry.tracking||'No tracking #')}</div>
          <div class="name">${escapeHtml(entry.receiver||'No name found')}</div>
        </div>
        <div class="status-col">${stampHtml}</div>
        <button class="remove" data-id="${entry.id}" aria-label="Remove">✕</button>`;
    }
    ledgerEl.appendChild(row);
  });

  ledgerEl.querySelectorAll('[data-id]').forEach(btn=>btn.addEventListener('click',()=>removeEntry(Number(btn.dataset.id))));
  ledgerEl.querySelectorAll('[data-retry]').forEach(btn=>btn.addEventListener('click',()=>retryEntry(Number(btn.dataset.retry))));

  const done=entries.filter(e=>e.status==='done');
  const codEntries=done.filter(e=>e.isCod);
  const totalCod=codEntries.reduce((s,e)=>s+(e.amount||0),0);
  document.getElementById('statCodCount').textContent=codEntries.length;
  document.getElementById('statCodAmount').textContent=formatPeso(totalCod)+' to collect';

  updateSalary();
}

function updateSalary(){
  const totalParcels=entries.filter(e=>e.status==='done').length;
  const big=Math.max(0,parseInt(bigInput.value,10)||0);
  const base=totalParcels*10;
  const bigBonus=big*5;
  const total=base+bigBonus;

  document.getElementById('parcelCountLabel').textContent=totalParcels;
  document.getElementById('baseValue').textContent=formatPeso(base);
  document.getElementById('bigValue').textContent=formatPeso(bigBonus);
  document.getElementById('totalEcho').textContent=formatPeso(total);
  document.getElementById('statSalaryTotal').textContent=formatPeso(total);

  const prevText=heroTotal.textContent;
  const newText=formatPeso(total);
  heroTotal.textContent=newText;
  if(prevText!==newText){
    heroTotal.classList.remove('pulse');
    void heroTotal.offsetWidth;
    heroTotal.classList.add('pulse');
  }
  bigWarn.style.display=(big>totalParcels&&totalParcels>0)?'block':'none';
}

// ── Export / share ─────────────────────────────────────────────────────────
function buildSummary(){
  const done=entries.filter(e=>e.status==='done');
  const codEntries=done.filter(e=>e.isCod);
  const totalCod=codEntries.reduce((s,e)=>s+(e.amount||0),0);
  const big=parseInt(bigInput.value,10)||0;
  const salary=done.length*10+big*5;
  const date=new Date().toLocaleDateString('en-PH',{year:'numeric',month:'long',day:'numeric'});
  let txt=`📦 Parcel Ledger — ${date}\n`;
  txt+=`${'─'.repeat(32)}\n`;
  txt+=`Delivered : ${done.length} parcel${done.length!==1?'s':''}\n`;
  txt+=`Big items : ${big}\n`;
  txt+=`Salary    : ${formatPeso(salary)}\n`;
  txt+=`COD items : ${codEntries.length} (${formatPeso(totalCod)} to remit)\n`;
  txt+=`${'─'.repeat(32)}\n`;
  done.forEach((e,i)=>{
    const flag=e.isCod?`COD ${formatPeso(e.amount)}`:'PAID';
    txt+=`${String(i+1).padStart(2,'0')}. ${e.tracking||'—'} · ${e.receiver||'—'} · ${flag}\n`;
  });
  return txt;
}
document.getElementById('copyBtn').addEventListener('click',()=>{
  const txt=buildSummary();
  navigator.clipboard.writeText(txt).then(()=>showToast('Summary copied ✓')).catch(()=>showToast('Could not copy'));
});
document.getElementById('shareBtn').addEventListener('click',()=>{
  const txt=buildSummary();
  if(navigator.share){
    navigator.share({title:'Parcel Ledger Summary',text:txt}).catch(()=>{});
  }else{
    navigator.clipboard.writeText(txt).then(()=>showToast('Summary copied ✓'));
  }
});

// ── Offline detection ──────────────────────────────────────────────────────
function updateOnlineStatus(){
  const badge=document.getElementById('offlineBadge');
  badge.style.display=navigator.onLine?'none':'inline-flex';
  if(!navigator.onLine) showToast('You\'re offline — manual entry still works');
}
window.addEventListener('online',updateOnlineStatus);
window.addEventListener('offline',updateOnlineStatus);
updateOnlineStatus();

// ── PWA install prompt ─────────────────────────────────────────────────────
let deferredPrompt=null;
window.addEventListener('beforeinstallprompt',e=>{
  e.preventDefault();
  deferredPrompt=e;
  const banner=document.getElementById('installBanner');
  const dismissed=localStorage.getItem('install-dismissed');
  if(!dismissed) banner.style.display='flex';
});
document.getElementById('installBtn').addEventListener('click',async()=>{
  if(!deferredPrompt) return;
  deferredPrompt.prompt();
  const {outcome}=await deferredPrompt.userChoice;
  deferredPrompt=null;
  document.getElementById('installBanner').style.display='none';
  if(outcome==='accepted') showToast('App installed! Find it on your home screen ✓');
});
document.getElementById('installClose').addEventListener('click',()=>{
  document.getElementById('installBanner').style.display='none';
  localStorage.setItem('install-dismissed','1');
});

// ── Service Worker (inline via blob URL) ──────────────────────────────────
if('serviceWorker' in navigator){
  const swCode=`
const CACHE='parcel-ledger-v1';
const ASSETS=[
  'https://fonts.googleapis.com/css2?family=Archivo+Black&family=Space+Mono:wght@400;700&family=Inter:wght@400;500;600;700&display=swap'
];
self.addEventListener('install',e=>{
  e.waitUntil(caches.open(CACHE).then(c=>c.addAll(ASSETS).catch(()=>{})).then(()=>self.skipWaiting()));
});
self.addEventListener('activate',e=>{
  e.waitUntil(caches.keys().then(keys=>Promise.all(keys.filter(k=>k!==CACHE).map(k=>caches.delete(k)))).then(()=>self.clients.claim()));
});
self.addEventListener('fetch',e=>{
  if(e.request.url.includes('api.anthropic.com')) return; // never cache API calls
  e.respondWith(
    caches.match(e.request).then(cached=>{
      if(cached) return cached;
      return fetch(e.request).then(res=>{
        if(res&&res.status===200&&e.request.method==='GET'){
          const clone=res.clone();
          caches.open(CACHE).then(c=>c.put(e.request,clone));
        }
        return res;
      }).catch(()=>cached);
    })
  );
});
  `;
  const blob=new Blob([swCode],{type:'application/javascript'});
  const swUrl=URL.createObjectURL(blob);
  navigator.serviceWorker.register(swUrl).catch(()=>{});
}

// ── Init ───────────────────────────────────────────────────────────────────
load();
render();
</script>
</body>
</html>
