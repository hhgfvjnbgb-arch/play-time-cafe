<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0b0717" />
  <title>نايت زون لاونج — منيو إلكتروني</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    :root {
      --bg: #070511;
      --surface: #120d26;
      --surface-2: #1a1336;
      --cyan: #00e5ff;
      --purple: #b537f2;
      --text: #f5f3ff;
      --muted: #a89ec9;
      --border: rgba(0, 229, 255, 0.25);
      --danger: #ff4d8d;
      --ok: #22e584;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background:
        radial-gradient(circle at 15% 10%, rgba(181, 55, 242, 0.22), transparent 40%),
        radial-gradient(circle at 85% 20%, rgba(0, 229, 255, 0.18), transparent 42%),
        var(--bg);
      color: var(--text);
      padding-bottom: 84px;
      min-height: 100vh;
    }
    header {
      position: sticky; top: 0; z-index: 20;
      backdrop-filter: blur(14px);
      background: rgba(7, 5, 17, 0.85);
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand-title { font-weight: 800; font-size: 1.05rem; letter-spacing: 0.2px; }
    .brand-sub { font-size: 0.78rem; color: var(--muted); }
    .badge-neon {
      background: linear-gradient(135deg, var(--cyan), var(--purple));
      color: #070511; font-weight: 800; font-size: 0.72rem;
      padding: 5px 12px; border-radius: 999px; border: 0; cursor: pointer;
    }
    .container { max-width: 920px; margin: 0 auto; padding: 14px; }
    .stickers-bar {
      display: flex; gap: 10px; overflow-x: auto; padding: 4px 0 12px;
      scrollbar-width: none;
    }
    .sticker {
      flex: 0 0 auto; display: flex; align-items: center; gap: 6px;
      background: var(--surface); border: 1px solid rgba(181, 55, 242, 0.35);
      border-radius: 14px; padding: 6px 12px; font-size: 0.8rem;
      box-shadow: 0 0 16px rgba(181, 55, 242, 0.14);
    }
    .search-row { display: flex; gap: 8px; margin-bottom: 12px; }
    input, select, textarea {
      width: 100%; background: var(--surface); color: var(--text);
      border: 1px solid rgba(255,255,255,0.14); border-radius: 12px;
      padding: 10px 12px; font-size: 0.92rem; outline: none;
    }
    input:focus, select:focus, textarea:focus { border-color: var(--cyan); }
    .cats { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 10px; margin-bottom: 12px; }
    .cat-btn {
      flex: 0 0 auto; background: var(--surface); color: var(--muted);
      border: 1px solid rgba(255,255,255,0.1); border-radius: 999px;
      padding: 7px 14px; font-size: 0.84rem; cursor: pointer; font-weight: 600;
    }
    .cat-btn.active {
      color: #070511; border-color: transparent;
      background: linear-gradient(135deg, var(--cyan), var(--purple));
    }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 12px; }
    .card {
      background: linear-gradient(180deg, var(--surface-2), var(--surface));
      border: 1px solid var(--border); border-radius: 18px; overflow: hidden;
      display: flex; flex-direction: column;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
    }
    .card img { width: 100%; height: 155px; object-fit: cover; background: #0d081c; }
    .card-body { padding: 12px; display: flex; flex-direction: column; gap: 8px; flex: 1; }
    .card-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; }
    .card-title { font-weight: 700; font-size: 0.98rem; }
    .discount-tag {
      background: rgba(255, 77, 141, 0.18); color: #ff8ab5;
      border: 1px solid rgba(255, 77, 141, 0.4);
      font-size: 0.72rem; padding: 2px 8px; border-radius: 999px; white-space: nowrap;
    }
    .card-desc { color: var(--muted); font-size: 0.82rem; margin: 0; line-height: 1.45; }
    .price-row { display: flex; align-items: center; gap: 8px; margin-top: auto; }
    .price { color: var(--cyan); font-weight: 800; font-size: 1rem; }
    .old-price { color: var(--muted); text-decoration: line-through; font-size: 0.82rem; }
    .btn {
      border: 0; border-radius: 12px; padding: 10px 14px; font-weight: 700;
      cursor: pointer; font-size: 0.88rem;
    }
    .btn-primary {
      background: linear-gradient(135deg, var(--cyan), var(--purple)); color: #070511;
    }
    .btn-ok {
      background: rgba(34, 229, 132, 0.18); color: var(--ok);
      border: 1px solid rgba(34, 229, 132, 0.45);
    }
    .btn-ghost {
      background: var(--surface-2); color: var(--text); border: 1px solid var(--border);
    }
    .btn-danger {
      background: rgba(255,77,141,0.18); color: #ff8ab5;
      border: 1px solid rgba(255,77,141,0.35);
    }
    .panel {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 18px; padding: 16px; margin-bottom: 14px;
    }
    .cart-item {
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
      padding: 12px 0; border-bottom: 1px solid rgba(255,255,255,0.08);
    }
    .qty-controls { display: flex; align-items: center; gap: 6px; }
    .qty-btn {
      width: 30px; height: 30px; border-radius: 8px; border: 1px solid var(--border);
      background: var(--surface-2); color: var(--text); font-weight: 700; cursor: pointer;
    }
    .status-pill {
      font-size: 0.78rem; padding: 3px 10px; border-radius: 999px;
      background: rgba(0, 229, 255, 0.14); color: var(--cyan);
      border: 1px solid rgba(0, 229, 255, 0.35);
    }
    .status-pill.prep {
      background: rgba(181, 55, 242, 0.18); color: #df9eff;
      border-color: rgba(181, 55, 242, 0.45);
    }
    .qr-box {
      display: flex; flex-direction: column; align-items: center; gap: 12px;
      background: #fff; color: #0b0717; padding: 20px; border-radius: 18px;
      max-width: 320px; margin: 12px auto;
    }
    .bottom-nav {
      position: fixed; bottom: 0; left: 0; right: 0; z-index: 30;
      background: rgba(11, 7, 23, 0.94); backdrop-filter: blur(14px);
      border-top: 1px solid var(--border);
      display: grid; grid-template-columns: repeat(6, 1fr); padding: 6px 2px;
    }
    .nav-btn {
      background: none; border: 0; color: var(--muted); font-size: 0.7rem;
      display: flex; flex-direction: column; align-items: center; gap: 3px;
      cursor: pointer; padding: 6px 2px; font-weight: 600;
    }
    .nav-btn.active { color: var(--cyan); }
    .hidden { display: none !important; }
    .edit-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 10px; }
    .hint { font-size: 0.8rem; color: var(--muted); margin: 0 0 10px; line-height: 1.5; }
    @media (max-width: 560px) { .edit-row { grid-template-columns: 1fr; } }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <svg width="34" height="34" viewBox="0 0 48 48" aria-hidden="true">
        <defs>
          <linearGradient id="g1" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#00e5ff"/>
            <stop offset="100%" stop-color="#b537f2"/>
          </linearGradient>
        </defs>
        <rect x="4" y="12" width="40" height="24" rx="12" fill="none" stroke="url(#g1)" stroke-width="3"/>
        <circle cx="15" cy="24" r="3" fill="#00e5ff"/>
        <polygon points="33,18 37,25 29,25" fill="#b537f2"/>
      </svg>
      <div>
        <div class="brand-title" id="shopNameDisplay">نايت زون لاونج</div>
        <div class="brand-sub" id="shopSubDisplay">بلي ستيشن • أراكيل • مشروبات</div>
      </div>
    </div>
    <button class="badge-neon" id="installBtn">تثبيت</button>
  </header>

  <main class="container">
    <div class="stickers-bar">
      <div class="sticker">🎮 PS5 / VIP</div>
      <div class="sticker">💨 أراكيل مميزة</div>
      <div class="sticker">△ ○ × □ نيون</div>
      <div class="sticker">⚡ طلب مباشر للمطبخ</div>
    </div>

    <section id="tab-menu">
      <div class="search-row">
        <input id="searchInput" type="search" placeholder="ابحث عن أركيلة، غرفة بلي، مشروب..." />
      </div>
      <div class="cats" id="catsBar"></div>
      <div class="grid" id="itemsGrid"></div>
    </section>

    <section id="tab-cart" class="hidden">
      <div class="panel">
        <h3 style="margin-top:0">سلة الطلبات</h3>
        <div id="cartList"></div>
        <div style="margin-top:12px; display:grid; gap:8px;">
          <input id="tableInput" placeholder="رقم الطاولة أو غرفة البلي (مثال: VIP 2)" />
          <input id="notesInput" placeholder="ملاحظات إضافية (مثال: فحم إضافي، بدون ثلج)" />
        </div>
        <div style="margin-top:14px; display:flex; justify-content:space-between; font-weight:800;">
          <span>المجموع النهائي:</span>
          <span id="cartTotal" style="color:var(--cyan)">0</span>
        </div>
        <div style="margin-top:12px; display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn btn-primary" style="flex:1" id="sendOrderBtn">إرسال الطلب للمطبخ</button>
          <button class="btn btn-ghost" id="clearCartBtn">تفريغ</button>
        </div>
      </div>
    </section>

    <section id="tab-orders" class="hidden">
      <div class="panel">
        <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap">
          <div>
            <h3 style="margin:0">صندوق الطلبات (المطبخ)</h3>
            <div id="syncStatus" class="hint" style="margin:4px 0 0">الوضع: محلي (أضف رابط Firebase من تبويب تعديل)</div>
          </div>
          <div style="display:flex;gap:8px;flex-wrap:wrap">
            <button class="btn btn-ghost" id="toggleSoundBtn">الصوت: مفعل</button>
            <button class="btn btn-ghost" id="testSoundBtn">اختبار الصوت</button>
            <button class="btn btn-ghost" onclick="lockStaffSession()">قفل</button>
            <button class="btn btn-danger" id="clearOrdersBtn">حذف الكل</button>
          </div>
        </div>
        <div id="ordersList" style="margin-top:12px"></div>
      </div>
    </section>

    <section id="tab-qr" class="hidden">
      <div class="panel" style="text-align:center">
        <h3 style="margin-top:0">باركود المنيو للزبائن</h3>
        <input id="qrUrlInput" placeholder="الصق رابط المنيو النهائي بعد الرفع (https://...)" />
        <div style="margin-top:10px; display:flex; gap:8px; justify-content:center; flex-wrap:wrap;">
          <button class="btn btn-primary" id="updateQrBtn">تحديث الباركود</button>
          <button class="btn btn-ghost" id="downloadQrBtn">تحميل PNG</button>
          <button class="btn btn-ghost" onclick="window.print()">طباعة</button>
        </div>
        <div class="qr-box">
          <div id="qrcode"></div>
          <div id="qrLabel" style="font-weight:700; font-size:0.9rem;">نايت زون لاونج</div>
        </div>
      </div>
    </section>

    <section id="tab-edit" class="hidden">
      <div class="panel">
        <h3 style="margin-top:0">ربط قاعدة الطلبات (Firebase المجانية)</h3>
        <p class="hint">الصق رابط القاعدة بدون سلاش في النهاية، مثلاً: <code>https://play-time-1c761-default-rtdb.firebaseio.com</code></p>
        <input id="cfgFirebaseUrl" type="url" placeholder="https://YOUR-PROJECT-ID-default-rtdb.firebaseio.com" />
        <div style="margin-top:10px; display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn btn-primary" id="saveFirebaseBtn">حفظ والاتصال</button>
          <button class="btn btn-ghost" id="clearFirebaseBtn">فصل الربط (محلي فقط)</button>
        </div>
      </div>

      <div class="panel">
        <h3 style="margin-top:0">إعدادات الكافيه</h3>
        <div class="edit-row">
          <input id="cfgName" placeholder="اسم الكافيه" />
          <input id="cfgSub" placeholder="الوصف المختصر" />
          <input id="cfgCurrency" placeholder="العملة (مثال: د.ع أو $)" />
        </div>
        <button class="btn btn-primary" id="saveCfgBtn">حفظ الإعدادات</button>
      </div>

      <div class="panel">
        <h3 style="margin-top:0">حماية المطبخ والتعديل (PIN)</h3>
        <div class="edit-row">
          <input id="newPinInput" type="password" inputmode="numeric" maxlength="8" placeholder="رمز PIN جديد (أرقام)" />
        </div>
        <div style="display:flex;gap:8px;flex-wrap:wrap">
          <button class="btn btn-primary" id="savePinBtn">تحديث الرمز السري</button>
          <button class="btn btn-ghost" id="lockStaffBtn">قفل الآن</button>
        </div>
      </div>

      <div class="panel">
        <h3 style="margin-top:0">إضافة صنف جديد</h3>
        <div class="edit-row">
          <input id="newName" placeholder="اسم الصنف" />
          <select id="newCat">
            <option value="عروض">عروض</option>
            <option value="أراكيل">أراكيل</option>
            <option value="بلي ستيشن">بلي ستيشن</option>
            <option value="مشروبات">مشروبات</option>
            <option value="سناكات">سناكات</option>
          </select>
          <input id="newPrice" type="number" placeholder="السعر الحالي" />
          <input id="newOldPrice" type="number" placeholder="السعر قبل الخصم (اختياري)" />
          <input id="newImg" placeholder="رابط الصورة (اختياري)" />
          <input id="newDesc" placeholder="وصف قصير" />
        </div>
        <button class="btn btn-primary" id="addItemBtn">إضافة للمنيو</button>
      </div>

      <div class="panel">
        <h3 style="margin-top:0">الأصناف الحالية</h3>
        <div id="editItemsList"></div>
        <div style="margin-top:12px; display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn btn-ghost" id="exportJsonBtn">تصدير نسخة JSON</button>
          <button class="btn btn-danger" id="resetDataBtn">استعادة الافتراضي</button>
        </div>
      </div>
    </section>
  </main>

  <nav class="bottom-nav">
    <button class="nav-btn active" data-tab="menu"><span>المنيو</span></button>
    <button class="nav-btn" data-tab="offers"><span>العروض</span></button>
    <button class="nav-btn" data-tab="cart"><span>السلة (<span id="cartCount">0</span>)</span></button>
    <button class="nav-btn" data-tab="orders"><span>الطلبات (<span id="ordersCount">0</span>)</span></button>
    <button class="nav-btn" data-tab="qr"><span>الباركود</span></button>
    <button class="nav-btn" data-tab="edit"><span>تعديل</span></button>
  </nav>

  <script>
    const STORAGE_KEY = "nz_menu_v4";
    const ORDERS_KEY = "nz_orders_v4";
    const PIN_KEY = "nz_staff_pin_v1";
    const SESSION_UNLOCK_KEY = "nz_staff_unlocked_v1";
    const SOUND_KEY = "nz_kitchen_sound_v1";
    const DEFAULT_PIN = "1234";

    const defaultData = {
      config: {
        name: "نايت زون لاونج",
        sub: "بلي ستيشن • أراكيل • مشروبات",
        currency: "د.ع",
        qrUrl: window.location.href,
        firebaseUrl: "https://play-time-1c761-default-rtdb.firebaseio.com"
      },
      items: [
        { id: 1, name: "أركيلة تفاحتين VIP", cat: "أراكيل", price: 10000, oldPrice: 13000, desc: "رأس نظيف + فحم طبيعي + تبديل مبسم", img: "" },
        { id: 2, name: "غرفة PS5 ساعة", cat: "بلي ستيشن", price: 6000, oldPrice: 8000, desc: "يدتان DualSense + شاشة 4K + تكييف", img: "" },
        { id: 3, name: "بكج السهرة (PS5 + أركيلة)", cat: "عروض", price: 14000, oldPrice: 18000, desc: "ساعة بلي + أركيلة + مشروب غازي", img: "" },
        { id: 4, name: "موهيتو ليمون ونعناع", cat: "مشروبات", price: 4000, oldPrice: 0, desc: "بارد ومنعش", img: "" }
      ]
    };

    let state = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null") || structuredClone(defaultData);
    state.config = { ...defaultData.config, ...(state.config || {}) };

    let orders = JSON.parse(localStorage.getItem(ORDERS_KEY) || "[]");
    let cart = [];
    let activeCat = "الكل";
    let onlyOffers = false;
    let pollTimer = null;

    let staffPin = localStorage.getItem(PIN_KEY) || DEFAULT_PIN;
    let isStaffUnlocked = sessionStorage.getItem(SESSION_UNLOCK_KEY) === "1";

    let soundEnabled = localStorage.getItem(SOUND_KEY) !== "0";
    let knownOrderKeys = new Set();
    let isFirstOrdersLoad = true;
    let audioCtx = null;

    const normalizeDbUrl = (u) => (u || "").trim().replace(/\/+$/, "");
    const getOrdersEndpoint = () => {
      const base = normalizeDbUrl(state.config.firebaseUrl);
      return base ? `${base}/orders.json` : "";
    };

    const saveState = () => localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    const saveLocalOrders = () => localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));

    function updateSyncStatus(text) {
      const el = document.getElementById("syncStatus");
      if (el) el.textContent = text;
    }

    // أمر إصدار الصوت عند وصول طلب جديد (نغمة مزدوجة عبر Web Audio API)
    function playKitchenAlert() {
      if (!soundEnabled) return;
      try {
        const Ctx = window.AudioContext || window.webkitAudioContext;
        if (!audioCtx) audioCtx = new Ctx();
        if (audioCtx.state === "suspended") audioCtx.resume();
        const now = audioCtx.currentTime;
        [880, 1174.66, 880].forEach((freq, idx) => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(freq, now + idx * 0.17);
          gain.gain.setValueAtTime(0.001, now + idx * 0.17);
          gain.gain.exponentialRampToValueAtTime(0.28, now + idx * 0.17 + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.17 + 0.34);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now + idx * 0.17);
          osc.stop(now + idx * 0.17 + 0.36);
        });
      } catch (e) {
        console.warn("تعذر تشغيل الصوت:", e);
      }
    }

    function updateSoundButton() {
      const btn = document.getElementById("toggleSoundBtn");
      if (btn) btn.textContent = soundEnabled ? "الصوت: مفعل" : "الصوت: مكتوم";
    }

    document.getElementById("toggleSoundBtn")?.addEventListener("click", () => {
      soundEnabled = !soundEnabled;
      localStorage.setItem(SOUND_KEY, soundEnabled ? "1" : "0");
      updateSoundButton();
      if (soundEnabled) playKitchenAlert();
    });

    document.getElementById("testSoundBtn")?.addEventListener("click", () => {
      soundEnabled = true;
      localStorage.setItem(SOUND_KEY, "1");
      updateSoundButton();
      playKitchenAlert();
    });

    function ensureStaffAccess(onSuccess) {
      if (isStaffUnlocked) return onSuccess();
      const entered = prompt("أدخل رمز الدخول الخاص بالموظفين (PIN):");
      if (entered === null) return;
      if (entered.trim() === staffPin) {
        isStaffUnlocked = true;
        sessionStorage.setItem(SESSION_UNLOCK_KEY, "1");
        onSuccess();
      } else {
        alert("الرمز السري غير صحيح.");
      }
    }

    window.lockStaffSession = () => {
      isStaffUnlocked = false;
      sessionStorage.removeItem(SESSION_UNLOCK_KEY);
      document.querySelector('.nav-btn[data-tab="menu"]')?.click();
      alert("تم قفل شاشة الموظفين.");
    };

    async function fetchOrders() {
      const endpoint = getOrdersEndpoint();
      if (!endpoint) {
        updateSyncStatus("الوضع: محلي (أضف رابط Firebase من تبويب تعديل)");
        renderOrders();
        return;
      }
      try {
        const res = await fetch(endpoint);
        if (!res.ok) throw new Error("HTTP " + res.status);
        const data = await res.json();
        orders = data
          ? Object.entries(data).map(([fbKey, val]) => ({ ...val, fbKey })).reverse()
          : [];
        saveLocalOrders();

        const currentKeys = new Set(orders.map(o => o.fbKey).filter(Boolean));
        const hasNewOrder = [...currentKeys].some(k => !knownOrderKeys.has(k));
        if (!isFirstOrdersLoad && hasNewOrder) {
          playKitchenAlert();
        }
        knownOrderKeys = currentKeys;
        isFirstOrdersLoad = false;

        updateSyncStatus("متصل بـ Firebase • تحديث تلقائي كل 4 ثوانٍ");
        renderOrders();
      } catch (e) {
        updateSyncStatus("تعذر الاتصال بـ Firebase — تحقق من الرابط أو القواعد");
        renderOrders();
      }
    }

    function restartPolling() {
      if (pollTimer) clearInterval(pollTimer);
      isFirstOrdersLoad = true;
      knownOrderKeys = new Set();
      fetchOrders();
      if (getOrdersEndpoint()) pollTimer = setInterval(fetchOrders, 4000);
    }

    function renderHeader() {
      shopNameDisplay.textContent = state.config.name;
      shopSubDisplay.textContent = state.config.sub;
      qrLabel.textContent = state.config.name;
      cfgName.value = state.config.name;
      cfgSub.value = state.config.sub;
      cfgCurrency.value = state.config.currency;
      cfgFirebaseUrl.value = state.config.firebaseUrl || "";
      qrUrlInput.value = state.config.qrUrl || window.location.href;
    }

    function renderCats() {
      const cats = ["الكل", "عروض", "أراكيل", "بلي ستيشن", "مشروبات", "سناكات"];
      catsBar.innerHTML = cats.map(c =>
        `<button class="cat-btn ${!onlyOffers && activeCat === c ? "active" : ""}" onclick="setCat('${c}')">${c}</button>`
      ).join("");
    }

    window.setCat = (c) => { onlyOffers = false; activeCat = c; renderCats(); renderGrid(); };

    function renderGrid() {
      const q = searchInput.value.trim().toLowerCase();
      const list = state.items.filter(it => {
        const matchOffer = !onlyOffers || (it.oldPrice && it.oldPrice > it.price);
        const matchCat = onlyOffers || activeCat === "الكل" || it.cat === activeCat;
        const matchQ = !q || it.name.toLowerCase().includes(q) || (it.desc || "").toLowerCase().includes(q);
        return matchOffer && matchCat && matchQ;
      });
      itemsGrid.innerHTML = list.map(it => {
        const hasDisc = it.oldPrice && Number(it.oldPrice) > Number(it.price);
        const pct = hasDisc ? Math.round((1 - it.price / it.oldPrice) * 100) : 0;
        return `
          <div class="card">
            ${it.img ? `<img src="${it.img}" alt="${it.name}">` : ""}
            <div class="card-body">
              <div class="card-top">
                <div class="card-title">${it.name}</div>
                ${hasDisc ? `<span class="discount-tag">خصم ${pct}%</span>` : ""}
              </div>
              <p class="card-desc">${it.desc || ""}</p>
              <div class="price-row">
                <span class="price">${Number(it.price).toLocaleString()} ${state.config.currency}</span>
                ${hasDisc ? `<span class="old-price">${Number(it.oldPrice).toLocaleString()}</span>` : ""}
              </div>
              <button class="btn btn-primary" onclick="addToCart(${it.id})">أضف للسلة</button>
            </div>
          </div>`;
      }).join("") || `<p style="color:var(--muted)">لا توجد أصناف مطابقة.</p>`;
    }

    window.addToCart = (id) => {
      const item = state.items.find(x => x.id === id);
      if (!item) return;
      const found = cart.find(x => x.id === id);
      if (found) found.qty++; else cart.push({ ...item, qty: 1 });
      renderCart();
    };

    function renderCart() {
      cartCount.textContent = cart.reduce((s, x) => s + x.qty, 0);
      cartList.innerHTML = cart.length ? cart.map(x => `
        <div class="cart-item">
          <div>
            <div style="font-weight:700">${x.name}</div>
            <div style="font-size:0.8rem;color:var(--muted)">${(x.price * x.qty).toLocaleString()} ${state.config.currency}</div>
          </div>
          <div class="qty-controls">
            <button class="qty-btn" onclick="chgQty(${x.id},-1)">-</button>
            <span>${x.qty}</span>
            <button class="qty-btn" onclick="chgQty(${x.id},1)">+</button>
          </div>
        </div>`).join("") : `<p style="color:var(--muted)">السلة فارغة.</p>`;
      const total = cart.reduce((s, x) => s + x.price * x.qty, 0);
      cartTotal.textContent = `${total.toLocaleString()} ${state.config.currency}`;
    }

    window.chgQty = (id, d) => {
      const it = cart.find(x => x.id === id);
      if (!it) return;
      it.qty += d;
      if (it.qty <= 0) cart = cart.filter(x => x.id !== id);
      renderCart();
    };

    sendOrderBtn.onclick = async () => {
      if (!cart.length) return alert("أضف أصنافاً للسلة أولاً.");
      const total = cart.reduce((s, x) => s + x.price * x.qty, 0);
      const newOrder = {
        id: "ORD-" + Date.now().toString().slice(-5),
        time: new Date().toLocaleTimeString("ar-IQ", { hour: "2-digit", minute: "2-digit" }),
        table: tableInput.value.trim() || "غير محدد",
        notes: notesInput.value.trim(),
        items: cart.map(x => ({ name: x.name, qty: x.qty, price: x.price })),
        total,
        status: "جديد"
      };

      const endpoint = getOrdersEndpoint();
      if (endpoint) {
        const res = await fetch(endpoint, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(newOrder)
        });
        if (!res.ok) return alert("تعذر إرسال الطلب إلى Firebase. تحقق من رابط القاعدة.");
        await fetchOrders();
      } else {
        orders.unshift({ ...newOrder, fbKey: newOrder.id });
        saveLocalOrders();
        renderOrders();
        playKitchenAlert();
      }

      cart = [];
      tableInput.value = "";
      notesInput.value = "";
      renderCart();
      alert(`تم إرسال الطلب (${newOrder.id}) إلى المطبخ.`);
    };

    clearCartBtn.onclick = () => { cart = []; renderCart(); };

    window.updateOrderStatus = async (key, status) => {
      const base = normalizeDbUrl(state.config.firebaseUrl);
      if (base) {
        await fetch(`${base}/orders/${key}.json`, {
          method: "PATCH",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ status })
        });
        await fetchOrders();
      } else {
        orders = orders.map(o => o.fbKey === key ? { ...o, status } : o);
        saveLocalOrders();
        renderOrders();
      }
    };

    window.completeOrder = async (key) => {
      const base = normalizeDbUrl(state.config.firebaseUrl);
      if (base) {
        await fetch(`${base}/orders/${key}.json`, { method: "DELETE" });
        knownOrderKeys.delete(key);
        await fetchOrders();
      } else {
        orders = orders.filter(o => o.fbKey !== key);
        saveLocalOrders();
        renderOrders();
      }
    };

    function renderOrders() {
      ordersCount.textContent = orders.length;
      if (!orders.length) {
        ordersList.innerHTML = `<p style="color:var(--muted)">لا توجد طلبات حالياً.</p>`;
        return;
      }
      ordersList.innerHTML = orders.map(o => {
        const key = o.fbKey || o.id;
        return `
          <div class="cart-item" style="flex-direction:column;align-items:stretch;gap:8px">
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap">
              <b>#${o.id} — طاولة/غرفة: ${o.table}</b>
              <span class="status-pill ${o.status === "قيد التحضير" ? "prep" : ""}">${o.time} • ${o.status}</span>
            </div>
            <div style="font-size:0.9rem;color:var(--text)">
              ${(o.items || []).map(i => `${i.name} ×${i.qty}`).join(" ، ")}
            </div>
            ${o.notes ? `<div style="font-size:0.82rem;color:#ff8ab5">ملاحظة: ${o.notes}</div>` : ""}
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;margin-top:4px">
              <b style="color:var(--cyan)">المجموع: ${Number(o.total).toLocaleString()} ${state.config.currency}</b>
              <div style="display:flex;gap:8px">
                <button class="btn btn-ghost" onclick="updateOrderStatus('${key}','قيد التحضير')">تحضير</button>
                <button class="btn btn-ok" onclick="completeOrder('${key}')">تم</button>
              </div>
            </div>
          </div>`;
      }).join("");
    }

    clearOrdersBtn.onclick = async () => {
      if (!confirm("حذف جميع الطلبات الحالية؟")) return;
      const endpoint = getOrdersEndpoint();
      if (endpoint) {
        await fetch(endpoint, { method: "DELETE" });
        knownOrderKeys.clear();
        await fetchOrders();
      } else {
        orders = [];
        saveLocalOrders();
        renderOrders();
      }
    };

    saveFirebaseBtn.onclick = () => {
      const clean = normalizeDbUrl(cfgFirebaseUrl.value);
      if (clean && !clean.startsWith("https://")) {
        return alert("يجب أن يبدأ رابط Firebase بـ https://");
      }
      state.config.firebaseUrl = clean;
      saveState();
      restartPolling();
      alert(clean ? "تم حفظ رابط Firebase وبدء المزامنة." : "تم فصل الربط.");
    };

    clearFirebaseBtn.onclick = () => {
      state.config.firebaseUrl = "";
      cfgFirebaseUrl.value = "";
      saveState();
      restartPolling();
      alert("تم التحويل إلى الوضع المحلي.");
    };

    function renderQR() {
      qrcode.innerHTML = "";
      new QRCode(qrcode, { text: state.config.qrUrl || window.location.href, width: 200, height: 200 });
    }

    updateQrBtn.onclick = () => {
      state.config.qrUrl = qrUrlInput.value.trim() || window.location.href;
      saveState(); renderQR();
    };

    downloadQrBtn.onclick = () => {
      const img = qrcode.querySelector("img") || qrcode.querySelector("canvas");
      if (!img) return;
      const url = img.src || img.toDataURL("image/png");
      const a = document.createElement("a");
      a.href = url; a.download = "menu-qr.png"; a.click();
    };

    saveCfgBtn.onclick = () => {
      state.config.name = cfgName.value.trim() || state.config.name;
      state.config.sub = cfgSub.value.trim();
      state.config.currency = cfgCurrency.value.trim() || "د.ع";
      saveState(); renderHeader(); renderGrid(); renderQR();
      alert("تم حفظ الإعدادات.");
    };

    savePinBtn.onclick = () => {
      const nextPin = newPinInput.value.trim();
      if (nextPin.length < 4) return alert("اختر رمزاً من 4 أرقام على الأقل.");
      staffPin = nextPin;
      localStorage.setItem(PIN_KEY, staffPin);
      newPinInput.value = "";
      alert("تم تحديث الرمز السري بنجاح.");
    };

    lockStaffBtn.onclick = lockStaffSession;

    addItemBtn.onclick = () => {
      const name = newName.value.trim();
      const price = Number(newPrice.value);
      if (!name || !price) return alert("أدخل اسم الصنف والسعر.");
      state.items.unshift({
        id: Date.now(), name, cat: newCat.value, price,
        oldPrice: Number(newOldPrice.value) || 0,
        img: newImg.value.trim(), desc: newDesc.value.trim()
      });
      saveState(); renderGrid(); renderEditList();
      newName.value = newPrice.value = newOldPrice.value = newImg.value = newDesc.value = "";
    };

    function renderEditList() {
      editItemsList.innerHTML = state.items.map(it => `
        <div class="cart-item">
          <div><b>${it.name}</b> <span style="color:var(--muted)">(${it.cat} — ${it.price})</span></div>
          <button class="btn btn-danger" onclick="delItem(${it.id})">حذف</button>
        </div>`).join("");
    }

    window.delItem = (id) => {
      state.items = state.items.filter(x => x.id !== id);
      saveState(); renderGrid(); renderEditList();
    };

    exportJsonBtn.onclick = () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob); a.download = "nightzone-menu.json"; a.click();
    };

    resetDataBtn.onclick = () => {
      if (!confirm("استعادة البيانات الافتراضية؟")) return;
      state = structuredClone(defaultData);
      saveState(); renderHeader(); renderCats(); renderGrid(); renderEditList(); renderQR();
      restartPolling();
    };

    document.querySelectorAll(".nav-btn").forEach(btn => {
      btn.onclick = () => {
        const tab = btn.dataset.tab;
        const openTab = () => {
          document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
          btn.classList.add("active");
          ["menu", "cart", "orders", "qr", "edit"].forEach(t =>
            document.getElementById("tab-" + t).classList.add("hidden")
          );
          if (tab === "offers") {
            onlyOffers = true;
            document.getElementById("tab-menu").classList.remove("hidden");
            renderCats(); renderGrid();
          } else {
            onlyOffers = false;
            document.getElementById("tab-" + tab).classList.remove("hidden");
            if (tab === "qr") renderQR();
            if (tab === "orders") fetchOrders();
            if (tab === "edit") renderEditList();
          }
        };

        if (tab === "orders" || tab === "edit") ensureStaffAccess(openTab);
        else openTab();
      };
    });

    let deferredPrompt;
    window.addEventListener("beforeinstallprompt", (e) => { e.preventDefault(); deferredPrompt = e; });
    installBtn.onclick = async () => {
      if (deferredPrompt) { deferredPrompt.prompt(); deferredPrompt = null; }
      else alert("من قائمة المتصفح اختر (إضافة إلى الشاشة الرئيسية).");
    };

    searchInput.oninput = renderGrid;

    updateSoundButton();
    renderHeader(); renderCats(); renderGrid(); renderCart(); renderEditList(); renderQR();
    restartPolling();
  </script>
</body>
</html>
