<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مطعم فواز - نظام الطلبات التجريبي</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Cairo', sans-serif; background-color: #f8fafc; }
    .hide-scrollbar::-webkit-scrollbar { display: none; }
  </style>
</head>
<body class="text-slate-800 pb-24">

  <!-- الشريط العلوي -->
  <header class="bg-amber-600 text-white shadow-md sticky top-0 z-40">
    <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between">
      <div>
        <h1 class="text-xl font-extrabold tracking-tight">🍗 مطعم فواز</h1>
        <p class="text-xs text-amber-100">دمشق - السبينة الصغرى | نموذج مطوّر</p>
      </div>
      <div class="flex items-center gap-2">
        <button id="btnCustomerView" onclick="switchView('customer')" class="px-3 py-1.5 rounded-lg text-sm font-bold bg-white text-amber-700 shadow-sm transition">
          واجهة الزبون
        </button>
        <button id="btnAdminView" onclick="switchView('admin')" class="relative px-3 py-1.5 rounded-lg text-sm font-bold bg-amber-700 text-white hover:bg-amber-800 transition">
          لوحة التحكم
          <span id="newOrdersBadge" class="hidden absolute -top-2 -left-2 bg-red-500 text-white text-xs w-5 h-5 rounded-full flex items-center justify-center font-bold animate-bounce">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== واجهة الزبون ==================== -->
  <main id="customerView" class="max-w-5xl mx-auto px-4 py-5">

    <!-- شريط التصنيفات -->
    <div class="flex gap-2 overflow-x-auto hide-scrollbar pb-3 mb-4" id="categoriesBar">
      <button onclick="filterCategory('الكل')" class="cat-btn active shrink-0 px-4 py-2 rounded-full text-sm font-bold bg-amber-600 text-white shadow-sm">الكل</button>
      <button onclick="filterCategory('شاورما')" class="cat-btn shrink-0 px-4 py-2 rounded-full text-sm font-bold bg-white text-slate-700 border">شاورما</button>
      <button onclick="filterCategory('وجبات')" class="cat-btn shrink-0 px-4 py-2 rounded-full text-sm font-bold bg-white text-slate-700 border">وجبات</button>
      <button onclick="filterCategory('فروج')" class="cat-btn shrink-0 px-4 py-2 rounded-full text-sm font-bold bg-white text-slate-700 border">فروج مشوي وبروستد</button>
      <button onclick="filterCategory('سندويش')" class="cat-btn shrink-0 px-4 py-2 rounded-full text-sm font-bold bg-white text-slate-700 border">سندويش</button>
    </div>

    <!-- شبكة الأصناف -->
    <div id="menuGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>

    <!-- زر السلة العائم -->
    <div class="fixed bottom-4 inset-x-0 px-4 z-30 flex justify-center">
      <button onclick="openCartModal()" class="w-full max-w-md bg-slate-900 text-white py-3.5 px-5 rounded-2xl shadow-xl flex items-center justify-between hover:bg-slate-800 transition">
        <div class="flex items-center gap-2">
          <span id="cartCount" class="bg-amber-500 text-white text-sm font-bold px-2.5 py-0.5 rounded-lg">0</span>
          <span class="font-bold">عرض السلة وإتمام الطلب</span>
        </div>
        <span id="cartTotalBar" class="font-extrabold text-amber-400">0 ل.س</span>
      </button>
    </div>
  </main>

  <!-- ==================== لوحة تحكم المطعم ==================== -->
  <section id="adminView" class="hidden max-w-5xl mx-auto px-4 py-5">
    <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 mb-6">
      <div class="bg-white p-4 rounded-2xl shadow-sm border">
        <p class="text-xs text-slate-500 font-semibold">إجمالي الطلبات</p>
        <p id="statTotalOrders" class="text-2xl font-extrabold text-slate-800 mt-1">0</p>
      </div>
      <div class="bg-white p-4 rounded-2xl shadow-sm border">
        <p class="text-xs text-slate-500 font-semibold">طلبات جديدة</p>
        <p id="statNewOrders" class="text-2xl font-extrabold text-amber-600 mt-1">0</p>
      </div>
      <div class="bg-white p-4 rounded-2xl shadow-sm border col-span-2 sm:col-span-1">
        <p class="text-xs text-slate-500 font-semibold">إجمالي المبيعات المسجلة</p>
        <p id="statRevenue" class="text-2xl font-extrabold text-emerald-600 mt-1">0 ل.س</p>
      </div>
    </div>

    <div class="flex items-center justify-between mb-3">
      <h2 class="text-lg font-extrabold">الطلبات الواردة (تحديث فوري)</h2>
      <button onclick="clearDemoOrders()" class="text-xs text-red-600 hover:underline font-bold">مسح السجل التجريبي</button>
    </div>

    <div id="ordersList" class="space-y-4"></div>
  </section>

  <!-- ==================== نافذة السلة وإتمام الطلب ==================== -->
  <div id="cartModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full max-w-lg rounded-t-3xl sm:rounded-3xl p-5 max-h-[90vh] overflow-y-auto shadow-2xl">
      <div class="flex items-center justify-between border-b pb-3 mb-4">
        <h3 class="text-lg font-extrabold">🛒 سلة الطلب</h3>
        <button onclick="closeCartModal()" class="text-slate-400 hover:text-slate-700 text-2xl font-bold leading-none">&times;</button>
      </div>

      <div id="cartItems" class="space-y-3 mb-4"></div>

      <div class="border-t pt-3 mb-4 space-y-1 text-sm">
        <div class="flex justify-between font-bold text-base">
          <span>الإجمالي النهائي:</span>
          <span id="modalTotal" class="text-amber-600">0 ل.س</span>
        </div>
      </div>

      <form onsubmit="submitOrder(event)" class="space-y-3">
        <div>
          <label class="block text-xs font-bold mb-1">اسم الزبون *</label>
          <input id="custName" type="text" required placeholder="مثال: أحمد محمد" class="w-full border rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500">
        </div>
        <div>
          <label class="block text-xs font-bold mb-1">رقم الهاتف *</label>
          <input id="custPhone" type="tel" required placeholder="09xxxxxxxx" class="w-full border rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500">
        </div>
        <div>
          <label class="block text-xs font-bold mb-1">العنوان بالتفصيل *</label>
          <input id="custAddress" type="text" required placeholder="السبينة الصغرى - جانب جامع..." class="w-full border rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500">
        </div>
        <div>
          <label class="block text-xs font-bold mb-1">ملاحظات للطلب (اختياري)</label>
          <textarea id="custNotes" rows="2" placeholder="بدون ثوم، إكسترا مخلل..." class="w-full border rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500"></textarea>
        </div>

        <button type="submit" class="w-full bg-amber-600 hover:bg-amber-700 text-white font-extrabold py-3 rounded-xl shadow-md transition">
          تأكيد وتسجيل الطلب في الموقع الآن
        </button>
      </form>
    </div>
  </div>

  <!-- ==================== نافذة نجاح الطلب ==================== -->
  <div id="successModal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-sm rounded-3xl p-6 text-center shadow-2xl">
      <div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center text-3xl mx-auto mb-3">✓</div>
      <h3 class="text-xl font-extrabold mb-1">تم تسجيل طلبك بنجاح!</h3>
      <p class="text-sm text-slate-600 mb-3">رقم الطلب: <span id="successOrderId" class="font-extrabold text-amber-600">#0000</span></p>
      <p class="text-xs text-slate-500 mb-5">تم إرسال الطلب مباشرة إلى لوحة تحكم المطعم، ويمكنك أيضاً إرسال نسخة منه عبر واتساب للتأكيد السريع.</p>
      <div class="space-y-2">
        <a id="whatsappOrderLink" href="#" target="_blank" rel="noopener noreferrer" class="block w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-2.5 rounded-xl transition">
          إرسال نسخة عبر واتساب
        </a>
        <button onclick="document.getElementById('successModal').classList.add('hidden'); switchView('admin');" class="w-full bg-slate-900 hover:bg-slate-800 text-white font-bold py-2.5 rounded-xl transition">
          عرض الطلب في لوحة التحكم
        </button>
        <button onclick="document.getElementById('successModal').classList.add('hidden')" class="w-full text-slate-500 font-bold py-2 text-sm">
          إغلاق
        </button>
      </div>
    </div>
  </div>

  <!-- التذييل -->
  <footer class="text-center text-xs text-slate-400 mt-8 mb-20 px-4">
    نموذج تجريبي للتطوير والعرض — للتواصل:
    <a href="https://wa.me/963930735310" target="_blank" rel="noopener noreferrer" class="text-amber-600 font-bold" dir="ltr">0930735310</a>
  </footer>

  <script>
    const menuItems = [
      { id: 1, name: "كيلو شاورما فرط", desc: "1 كيلو شاورما دجاج مع ثوم ومخلل", price: 1450, cat: "شاورما", icon: "🥙" },
      { id: 2, name: "نصف كيلو شاورما فرط", desc: "500 غرام شاورما دجاج", price: 750, cat: "شاورما", icon: "🥙" },
      { id: 3, name: "وجبة عربي", desc: "وجبة شاورما عربي لشخص مع بطاطا وثوم", price: 400, cat: "وجبات", icon: "🍱" },
      { id: 4, name: "وجبة عربي دبل", desc: "وجبة عربي دبل مع إضافات كاملة", price: 750, cat: "وجبات", icon: "🍱" },
      { id: 5, name: "بوكس الرواء", desc: "2 عربي + 3 دبابيس بروستد", price: 800, cat: "وجبات", icon: "📦" },
      { id: 6, name: "اوزي شاورما", desc: "وجبة شاورما مميزة مع أرز اوزي", price: 550, cat: "وجبات", icon: "🍛" },
      { id: 7, name: "فروج مشوي كامل", desc: "فروج مشوي على الفحم مع ثوم ومخلل", price: 1000, cat: "فروج", icon: "🍗" },
      { id: 8, name: "فروج بروستد كامل", desc: "فروج بروستد مقرمش كامل", price: 1150, cat: "فروج", icon: "🍖" },
      { id: 9, name: "نص فروج مشوي", desc: "نصف فروج مشوي مع الإضافات", price: 550, cat: "فروج", icon: "🍗" },
      { id: 10, name: "سندويشة شاورما عادي", desc: "شاورما دجاج بخبز صاج", price: 200, cat: "سندويش", icon: "🌯" },
      { id: 11, name: "سندويشة شاورما دبل", desc: "حجم كبير دبل شاورما", price: 300, cat: "سندويش", icon: "🌯" },
      { id: 12, name: "وجبة كريسبي", desc: "وجبة لشخص مع بطاطا وصوص", price: 450, cat: "وجبات", icon: "🍟" },
      { id: 13, name: "كريسبي / زنجر", desc: "سندويش دجاج مقرمش", price: 300, cat: "سندويش", icon: "🍔" },
      { id: 14, name: "سندويش بطاطا", desc: "بطاطا مقلية مع ثوم ومخلل", price: 120, cat: "سندويش", icon: "🍟" },
    ];

    let cart = [];
    let orders = JSON.parse(localStorage.getItem('fawaz_demo_orders') || '[]');
    let currentCategory = 'الكل';

    function renderMenu() {
      const grid = document.getElementById('menuGrid');
      const filtered = currentCategory === 'الكل' ? menuItems : menuItems.filter(i => i.cat === currentCategory);
      grid.innerHTML = filtered.map(item => `
        <div class="bg-white rounded-2xl p-4 shadow-sm border flex flex-col justify-between hover:shadow-md transition">
          <div class="flex items-start gap-3">
            <div class="w-12 h-12 rounded-xl bg-amber-50 flex items-center justify-center text-2xl shrink-0">${item.icon}</div>
            <div>
              <h3 class="font-bold text-slate-800">${item.name}</h3>
              <p class="text-xs text-slate-500 mt-0.5">${item.desc}</p>
            </div>
          </div>
          <div class="flex items-center justify-between mt-4 pt-3 border-t border-slate-100">
            <span class="font-extrabold text-amber-600">${item.price.toLocaleString()} ل.س</span>
            <button onclick="addToCart(${item.id})" class="bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl transition">
              + أضف للسلة
            </button>
          </div>
        </div>
      `).join('');
    }

    function filterCategory(cat) {
      currentCategory = cat;
      document.querySelectorAll('.cat-btn').forEach(btn => {
        if (btn.textContent.includes(cat) || (cat === 'فروج' && btn.textContent.includes('فروج'))) {
          btn.className = 'cat-btn shrink-0 px-4 py-2 rounded-full text-sm font-bold bg-amber-600 text-white shadow-sm';
        } else {
          btn.className = 'cat-btn shrink-0 px-4 py-2 rounded-full text-sm font-bold bg-white text-slate-700 border';
        }
      });
      renderMenu();
    }

    function addToCart(id) {
      const existing = cart.find(c => c.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        const item = menuItems.find(m => m.id === id);
        cart.push({ ...item, qty: 1 });
      }
      updateCartUI();
    }

    function changeQty(id, delta) {
      const idx = cart.findIndex(c => c.id === id);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) cart.splice(idx, 1);
      updateCartUI();
      renderCartItems();
    }

    function updateCartUI() {
      const count = cart.reduce((sum, i) => sum + i.qty, 0);
      const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      document.getElementById('cartCount').textContent = count;
      document.getElementById('cartTotalBar').textContent = `${total.toLocaleString()} ل.س`;
      document.getElementById('modalTotal').textContent = `${total.toLocaleString()} ل.س`;
    }

    function openCartModal() {
      if (cart.length === 0) {
        alert('السلة فارغة، أضف وجبة أولاً!');
        return;
      }
      renderCartItems();
      document.getElementById('cartModal').classList.remove('hidden');
    }

    function closeCartModal() {
      document.getElementById('cartModal').classList.add('hidden');
    }

    function renderCartItems() {
      const container = document.getElementById('cartItems');
      if (cart.length === 0) {
        closeCartModal();
        return;
      }
      container.innerHTML = cart.map(item => `
        <div class="flex items-center justify-between bg-slate-50 p-3 rounded-xl">
          <div>
            <p class="font-bold text-sm">${item.name}</p>
            <p class="text-xs text-amber-600 font-semibold">${(item.price * item.qty).toLocaleString()} ل.س</p>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="changeQty(${item.id}, -1)" class="w-7 h-7 rounded-lg bg-white border font-bold">-</button>
            <span class="font-bold text-sm w-4 text-center">${item.qty}</span>
            <button onclick="changeQty(${item.id}, 1)" class="w-7 h-7 rounded-lg bg-white border font-bold">+</button>
          </div>
        </div>
      `).join('');
    }

    function playNotificationSound() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(880, ctx.currentTime);
        osc.frequency.setValueAtTime(1100, ctx.currentTime + 0.15);
        gain.gain.setValueAtTime(0.15, ctx.currentTime);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.35);
      } catch (e) {}
    }

    function submitOrder(e) {
      e.preventDefault();
      if (cart.length === 0) return;

      const orderId = Math.floor(1000 + Math.random() * 9000);
      const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      const newOrder = {
        id: orderId,
        customer: document.getElementById('custName').value.trim(),
        phone: document.getElementById('custPhone').value.trim(),
        address: document.getElementById('custAddress').value.trim(),
        notes: document.getElementById('custNotes').value.trim(),
        items: [...cart],
        total,
        status: 'جديد',
        time: new Date().toLocaleTimeString('ar-SY', { hour: '2-digit', minute: '2-digit' })
      };

      orders.unshift(newOrder);
      localStorage.setItem('fawaz_demo_orders', JSON.stringify(orders));

      const itemsText = newOrder.items.map(i => `- ${i.name} (${i.qty})`).join('\n');
      const waMsg = encodeURIComponent(
        `طلب جديد #${newOrder.id} - مطعم فواز\n` +
        `الاسم: ${newOrder.customer}\n` +
        `الهاتف: ${newOrder.phone}\n` +
        `العنوان: ${newOrder.address}\n` +
        (newOrder.notes ? `ملاحظات: ${newOrder.notes}\n` : '') +
        `الطلبات:\n${itemsText}\n` +
        `الإجمالي: ${newOrder.total.toLocaleString()} ل.س`
      );
      document.getElementById('whatsappOrderLink').href = `https://wa.me/963930735310?text=${waMsg}`;

      document.getElementById('successOrderId').textContent = `#${orderId}`;
      cart = [];
      updateCartUI();
      closeCartModal();
      e.target.reset();
      playNotificationSound();
      renderAdmin();
      document.getElementById('successModal').classList.remove('hidden');
    }

    function switchView(view) {
      const cust = document.getElementById('customerView');
      const admin = document.getElementById('adminView');
      const btnC = document.getElementById('btnCustomerView');
      const btnA = document.getElementById('btnAdminView');

      if (view === 'customer') {
        cust.classList.remove('hidden');
        admin.classList.add('hidden');
        btnC.className = 'px-3 py-1.5 rounded-lg text-sm font-bold bg-white text-amber-700 shadow-sm transition';
        btnA.className = 'relative px-3 py-1.5 rounded-lg text-sm font-bold bg-amber-700 text-white hover:bg-amber-800 transition';
      } else {
        cust.classList.add('hidden');
        admin.classList.remove('hidden');
        btnA.className = 'relative px-3 py-1.5 rounded-lg text-sm font-bold bg-white text-amber-700 shadow-sm transition';
        btnC.className = 'px-3 py-1.5 rounded-lg text-sm font-bold bg-amber-700 text-white hover:bg-amber-800 transition';
        renderAdmin();
      }
    }

    function updateOrderStatus(id, newStatus) {
      const order = orders.find(o => o.id === id);
      if (order) {
        order.status = newStatus;
        localStorage.setItem('fawaz_demo_orders', JSON.stringify(orders));
        renderAdmin();
      }
    }

    function clearDemoOrders() {
      orders = [];
      localStorage.removeItem('fawaz_demo_orders');
      renderAdmin();
    }

    function renderAdmin() {
      const newCount = orders.filter(o => o.status === 'جديد').length;
      const revenue = orders.reduce((s, o) => s + o.total, 0);

      document.getElementById('statTotalOrders').textContent = orders.length;
      document.getElementById('statNewOrders').textContent = newCount;
      document.getElementById('statRevenue').textContent = `${revenue.toLocaleString()} ل.س`;

      const badge = document.getElementById('newOrdersBadge');
      if (newCount > 0) {
        badge.textContent = newCount;
        badge.classList.remove('hidden');
      } else {
        badge.classList.add('hidden');
      }

      const list = document.getElementById('ordersList');
      if (orders.length === 0) {
        list.innerHTML = `<div class="bg-white rounded-2xl p-8 text-center text-slate-400 border">لا توجد طلبات مسجلة حالياً. جرّب إرسال طلب من "واجهة الزبون".</div>`;
        return;
      }

      list.innerHTML = orders.map(o => {
        const badgeColor = o.status === 'جديد' ? 'bg-red-100 text-red-700' : o.status === 'قيد التحضير' ? 'bg-amber-100 text-amber-700' : 'bg-emerald-100 text-emerald-700';
        return `
          <div class="bg-white rounded-2xl p-4 shadow-sm border space-y-3">
            <div class="flex items-center justify-between border-b pb-2">
              <div>
                <span class="font-extrabold text-slate-800">طلب #${o.id}</span>
                <span class="text-xs text-slate-400 mr-2">الساعة ${o.time}</span>
              </div>
              <span class="px-3 py-1 rounded-full text-xs font-bold ${badgeColor}">${o.status}</span>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm">
              <p><span class="text-slate-500">الزبون:</span> <strong>${o.customer}</strong></p>
              <p><span class="text-slate-500">الهاتف:</span> <strong dir="ltr">${o.phone}</strong></p>
              <p class="sm:col-span-2"><span class="text-slate-500">العنوان:</span> ${o.address}</p>
              ${o.notes ? `<p class="sm:col-span-2 text-amber-700 bg-amber-50 p-2 rounded-lg text-xs">ملاحظات: ${o.notes}</p>` : ''}
            </div>
            <div class="bg-slate-50 p-3 rounded-xl text-sm space-y-1">
              ${o.items.map(i => `<div class="flex justify-between"><span>${i.name} × ${i.qty}</span><span class="font-semibold">${(i.price * i.qty).toLocaleString()} ل.س</span></div>`).join('')}
              <div class="border-t pt-1 mt-1 flex justify-between font-extrabold text-amber-600">
                <span>الإجمالي:</span><span>${o.total.toLocaleString()} ل.س</span>
              </div>
            </div>
            <div class="flex flex-wrap gap-2">
              <button onclick="updateOrderStatus(${o.id}, 'جديد')" class="px-3 py-1.5 rounded-lg text-xs font-bold border hover:bg-red-50">جديد</button>
              <button onclick="updateOrderStatus(${o.id}, 'قيد التحضير')" class="px-3 py-1.5 rounded-lg text-xs font-bold border hover:bg-amber-50">قيد التحضير</button>
              <button onclick="updateOrderStatus(${o.id}, 'تم التسليم')" class="px-3 py-1.5 rounded-lg text-xs font-bold border hover:bg-emerald-50">تم التسليم</button>
            </div>
          </div>
        `;
      }).join('');
    }

    renderMenu();
    renderAdmin();
  </script>
</body>
</html>
