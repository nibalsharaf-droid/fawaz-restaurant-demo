<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مطعم فواز | الطلبات أونلاين</title>

  <!-- إعدادات تحويل الموقع إلى تطبيق (PWA) -->
  <link rel="manifest" href="manifest.json" />
  <meta name="theme-color" content="#c62828" />
  <link rel="apple-touch-icon" href="icon-192.png" />

  <style>
    :root {
      --primary: #c62828;
      --primary-dark: #8e0000;
      --accent: #25d366;
      --bg: #f6f6f6;
      --card: #ffffff;
      --text: #222222;
      --muted: #666666;
      --border: #e5e5e5;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      padding-bottom: 95px;
      line-height: 1.5;
    }

    header {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: #fff;
      padding: 18px 16px;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 10px rgba(0,0,0,0.15);
    }

    header h1 {
      font-size: 1.45rem;
      margin-bottom: 4px;
    }

    header p {
      font-size: 0.88rem;
      opacity: 0.92;
    }

    .container {
      max-width: 720px;
      margin: 0 auto;
      padding: 14px;
    }

    .section-title {
      font-size: 1.1rem;
      font-weight: 700;
      margin: 10px 0 12px;
      color: var(--primary-dark);
      border-right: 4px solid var(--primary);
      padding-right: 10px;
    }

    .menu-grid {
      display: grid;
      gap: 12px;
    }

    .item-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
    }

    .item-info h3 {
      font-size: 1rem;
      margin-bottom: 4px;
    }

    .item-info p {
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .price {
      font-weight: 700;
      color: var(--primary);
      font-size: 0.98rem;
    }

    .add-btn {
      background: var(--primary);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 9px 14px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .add-btn:active {
      transform: scale(0.96);
    }

    .cart-bar {
      position: fixed;
      bottom: 0;
      right: 0;
      left: 0;
      background: #ffffff;
      border-top: 1px solid var(--border);
      padding: 12px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 -4px 12px rgba(0,0,0,0.08);
      z-index: 200;
    }

    .cart-summary {
      font-size: 0.95rem;
      font-weight: 700;
    }

    .cart-summary span {
      color: var(--primary);
    }

    .open-cart-btn {
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 10px;
      padding: 10px 18px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.55);
      display: none;
      align-items: flex-end;
      justify-content: center;
      z-index: 300;
    }

    .modal-backdrop.active {
      display: flex;
    }

    .modal {
      background: #fff;
      width: 100%;
      max-width: 720px;
      max-height: 90vh;
      overflow-y: auto;
      border-radius: 18px 18px 0 0;
      padding: 18px 16px 24px;
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
    }

    .close-btn {
      background: #eee;
      border: none;
      border-radius: 50%;
      width: 32px;
      height: 32px;
      font-size: 1.1rem;
      cursor: pointer;
    }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 0.92rem;
    }

    .qty-controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .qty-btn {
      width: 28px;
      height: 28px;
      border: 1px solid var(--border);
      background: #f9f9f9;
      border-radius: 6px;
      font-weight: 700;
      cursor: pointer;
    }

    .total-box {
      display: flex;
      justify-content: space-between;
      font-weight: 700;
      font-size: 1.05rem;
      margin: 14px 0;
      color: var(--primary-dark);
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 0.88rem;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.95rem;
    }

    .send-btn {
      width: 100%;
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 10px;
      padding: 13px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
    }

    .empty-msg {
      text-align: center;
      color: var(--muted);
      padding: 18px 0;
    }
  </style>
</head>
<body>

  <header>
    <h1>مطعم فواز</h1>
    <p>دمشق - السبينة الصغرى | اطلب الآن ويصلك الطلب فوراً عبر واتساب</p>
  </header>

  <main class="container">
    <h2 class="section-title">قائمة الوجبات</h2>
    <div id="menu-list" class="menu-grid"></div>
  </main>

  <div class="cart-bar">
    <div class="cart-summary">
      السلة (<span id="cart-count">0</span>) — الإجمالي: <span id="cart-total">0</span> ل.س
    </div>
    <button class="open-cart-btn" onclick="openCart()">إتمام الطلب</button>
  </div>

  <!-- نافذة السلة وتأكيد الطلب -->
  <div id="cart-modal" class="modal-backdrop">
    <div class="modal">
      <div class="modal-header">
        <h2>تفاصيل الطلب</h2>
        <button class="close-btn" onclick="closeCart()">×</button>
      </div>

      <div id="cart-items"></div>

      <div class="total-box">
        <span>الإجمالي الكلي:</span>
        <span id="modal-total">0 ل.س</span>
      </div>

      <div class="form-group">
        <label for="customer-name">الاسم الكامل</label>
        <input type="text" id="customer-name" placeholder="مثال: أحمد محمد" />
      </div>

      <div class="form-group">
        <label for="customer-phone">رقم الهاتف</label>
        <input type="tel" id="customer-phone" placeholder="مثال: 09XXXXXXXX" />
      </div>

      <div class="form-group">
        <label for="customer-address">العنوان بالتفصيل</label>
        <input type="text" id="customer-address" placeholder="المنطقة - الشارع - البناء" />
      </div>

      <div class="form-group">
        <label for="customer-notes">ملاحظات إضافية (اختياري)</label>
        <textarea id="customer-notes" rows="2" placeholder="بدون مخلل، زيادة ثوم، إلخ..."></textarea>
      </div>

      <button class="send-btn" onclick="sendWhatsAppOrder()">إرسال الطلب عبر واتساب</button>
    </div>
  </div>

  <script>
    // رقم واتساب التجريبي الخاص بك (بدّله لاحقاً إلى 963935104445 عند التسليم النهائي)
    const WHATSAPP_NUMBER = "963930735310";

    // قائمة الوجبات (عدّل الأسعار والأصناف بسهولة من هنا)
    const menuItems = [
      { id: 1, name: "كيلو شاورما فرط", desc: "شاورما دجاج طازجة مع ثوم ومخلل وخبز", price: 1450 },
      { id: 2, name: "نصف كيلو شاورما فرط", desc: "شاورما دجاج مع كامل الإضافات", price: 750 },
      { id: 3, name: "ربع كيلو شاورما فرط", desc: "شاورما دجاج مع ثوم ومخلل", price: 400 },
      { id: 4, name: "وجبة عربي", desc: "سندويش شاورما مقطع مع بطاطا وثوم ومخلل", price: 400 },
      { id: 5, name: "وجبة عربي دبل", desc: "وجبتين شاورما عربي مع بطاطا وثوم ومخلل", price: 750 }
    ];

    let cart = [];

    function renderMenu() {
      const menuList = document.getElementById("menu-list");
      menuList.innerHTML = menuItems.map(item => `
        <div class="item-card">
          <div class="item-info">
            <h3>${item.name}</h3>
            <p>${item.desc}</p>
            <div class="price">${item.price.toLocaleString()} ل.س</div>
          </div>
          <button class="add-btn" onclick="addToCart(${item.id})">+ إضافة</button>
        </div>
      `).join("");
    }

    function addToCart(id) {
      const item = menuItems.find(i => i.id === id);
      const existing = cart.find(c => c.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      updateCartUI();
    }

    function changeQty(id, delta) {
      const index = cart.findIndex(c => c.id === id);
      if (index === -1) return;
      cart[index].qty += delta;
      if (cart[index].qty <= 0) {
        cart.splice(index, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const count = cart.reduce((sum, i) => sum + i.qty, 0);
      const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      document.getElementById("cart-count").textContent = count;
      document.getElementById("cart-total").textContent = total.toLocaleString();
      document.getElementById("modal-total").textContent = total.toLocaleString() + " ل.س";

      const cartItemsEl = document.getElementById("cart-items");
      if (cart.length === 0) {
        cartItemsEl.innerHTML = `<div class="empty-msg">السلة فارغة، أضف وجبات أولاً</div>`;
        return;
      }

      cartItemsEl.innerHTML = cart.map(item => `
        <div class="cart-item">
          <div>
            <strong>${item.name}</strong><br />
            <small>${(item.price * item.qty).toLocaleString()} ل.س</small>
          </div>
          <div class="qty-controls">
            <button class="qty-btn" onclick="changeQty(${item.id}, -1)">-</button>
            <span>${item.qty}</span>
            <button class="qty-btn" onclick="changeQty(${item.id}, 1)">+</button>
          </div>
        </div>
      `).join("");
    }

    function openCart() {
      document.getElementById("cart-modal").classList.add("active");
    }

    function closeCart() {
      document.getElementById("cart-modal").classList.remove("active");
    }

    function sendWhatsAppOrder() {
      if (cart.length === 0) {
        alert("يرجى إضافة وجبة واحدة على الأقل إلى السلة.");
        return;
      }

      const name = document.getElementById("customer-name").value.trim();
      const phone = document.getElementById("customer-phone").value.trim();
      const address = document.getElementById("customer-address").value.trim();
      const notes = document.getElementById("customer-notes").value.trim();

      if (!name || !phone || !address) {
        alert("يرجى تعبئة الاسم ورقم الهاتف والعنوان.");
        return;
      }

      const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      const itemsText = cart
        .map(i => `• ${i.name} × ${i.qty} = ${(i.price * i.qty).toLocaleString()} ل.س`)
        .join("\n");

      const message =
`*طلب جديد - مطعم فواز*
-----------------------
${itemsText}
-----------------------
*الإجمالي:* ${total.toLocaleString()} ل.س
*الاسم:* ${name}
*الهاتف:* ${phone}
*العنوان:* ${address}${notes ? `\n*ملاحظات:* ${notes}` : ""}`;

      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
      window.open(url, "_blank");
    }

    renderMenu();
    updateCartUI();

    // تسجيل Service Worker ليعمل الموقع كتطبيق (PWA)
    if ("serviceWorker" in navigator) {
      window.addEventListener("load", () => {
        navigator.serviceWorker.register("./service-worker.js")
          .catch(err => console.log("SW Error:", err));
      });
    }
  </script>
</body>
</html>
