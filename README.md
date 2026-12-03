<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Htet Arkar Phyo - Game Store</title>
    <style>
        :root {
            --primary: #6c5ce7;
            --secondary: #a29bfe;
            --dark: #1e272e;
            --darker: #12171b;
            --light: #f5f6fa;
            --success: #00b894;
            --danger: #d63031;
            --warning: #fdcb6e;
        }
        * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 0; padding: 0; }
        body { background-color: var(--darker); color: var(--light); padding-bottom: 60px; }
        
        /* Header */
        header { background-color: var(--dark); padding: 15px 20px; display: flex; justify-content: space-between; align-items: center; border-bottom: 2px solid var(--primary); position: sticky; top: 0; z-index: 100; }
        .logo { font-size: 1.3rem; font-weight: bold; color: #fff; }
        .logo span { color: var(--secondary); }
        .admin-btn { background: transparent; border: 1px solid var(--secondary); color: var(--secondary); padding: 5px 12px; border-radius: 5px; cursor: pointer; font-size: 0.85rem; }
        
        /* Tabs */
        .tabs { display: flex; justify-content: center; gap: 10px; margin: 20px 15px; }
        .tab-btn { flex: 1; max-width: 200px; padding: 12px; background: var(--dark); border: none; color: #aaa; font-size: 1rem; font-weight: bold; border-radius: 8px; cursor: pointer; transition: 0.3s; }
        .tab-btn.active { background: var(--primary); color: #fff; }

        /* Container & Grid */
        .container { max-width: 1000px; margin: auto; padding: 0 15px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 15px; }
        
        /* Product Card */
        .card { background: var(--dark); border-radius: 10px; overflow: hidden; border: 1px solid #2f3640; display: flex; flex-direction: column; justify-content: space-between; position: relative; }
        .card img { width: 100%; height: 160px; object-fit: cover; background: #2f3640; }
        .card-body { padding: 15px; }
        .badge { display: inline-block; padding: 3px 8px; font-size: 0.75rem; border-radius: 4px; background: var(--primary); margin-bottom: 8px; }
        .card-title { font-size: 1.1rem; font-weight: bold; margin-bottom: 8px; }
        .card-desc { font-size: 0.85rem; color: #b2bec3; margin-bottom: 12px; line-height: 1.4; white-space: pre-line; }
        .card-price { font-size: 1.2rem; font-weight: bold; color: var(--warning); margin-bottom: 12px; }
        .buy-btn { width: 100%; padding: 10px; background: var(--success); border: none; color: #fff; font-weight: bold; border-radius: 6px; cursor: pointer; font-size: 1rem; }
        .buy-btn:disabled { background: #636e72; cursor: not-allowed; }
        
        /* Sold Out Overlay */
        .sold-badge { position: absolute; top: 10px; right: 10px; background: var(--danger); color: #fff; padding: 5px 12px; font-weight: bold; border-radius: 5px; font-size: 0.9rem; box-shadow: 0 2px 5px rgba(0,0,0,0.5); }

        /* Modal */
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); z-index: 200; justify-content: center; align-items: center; padding: 15px; overflow-y: auto; }
        .modal-content { background: var(--dark); padding: 20px; border-radius: 10px; width: 100%; max-width: 450px; border: 1px solid var(--primary); max-height: 90vh; overflow-y: auto; }
        .modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; border-bottom: 1px solid #2f3640; padding-bottom: 10px; }
        .close-btn { background: none; border: none; color: #fff; font-size: 1.5rem; cursor: pointer; }
        
        /* Form Inputs */
        .form-group { margin-bottom: 12px; }
        .form-group label { display: block; font-size: 0.85rem; margin-bottom: 5px; color: #dfe6e9; }
        .form-group input, .form-group select, .form-group textarea { width: 100%; padding: 10px; border-radius: 6px; border: 1px solid #353b48; background: var(--darker); color: #fff; font-size: 0.95rem; }
        
        /* Payment Info Box */
        .payment-box { background: #2f3640; padding: 12px; border-radius: 8px; margin: 15px 0; border-left: 4px solid var(--warning); }
        .payment-box p { font-size: 0.9rem; margin-bottom: 5px; }
        .copy-btn { background: var(--primary); border: none; color: #fff; padding: 4px 10px; border-radius: 4px; font-size: 0.8rem; cursor: pointer; margin-left: 5px; }
        
        /* Order Buttons */
        .order-actions { display: flex; flex-direction: column; gap: 10px; margin-top: 15px; }
        .tg-btn { background: #0088cc; color: #fff; border: none; padding: 12px; border-radius: 6px; font-weight: bold; cursor: pointer; text-align: center; }
        .vb-btn { background: #7360f2; color: #fff; border: none; padding: 12px; border-radius: 6px; font-weight: bold; cursor: pointer; text-align: center; }

        /* Admin Section */
        #adminPanel { display: none; background: var(--dark); padding: 20px; border-radius: 10px; margin-top: 20px; border: 1px solid var(--warning); }
        .admin-item-row { display: flex; justify-content: space-between; align-items: center; padding: 10px; border-bottom: 1px solid #2f3640; gap: 10px; flex-wrap: wrap; }
        .btn-sm { padding: 5px 10px; border: none; border-radius: 4px; cursor: pointer; font-size: 0.8rem; color: #fff; }
    </style>
</head>
<body>

<header>
    <div class="logo">🎮 <span>Htet Arkar Phyo</span> Store</div>
    <button class="admin-btn" onclick="toggleAdminAuth()">⚙️ Admin</button>
</header>

<div class="container">
    <!-- Admin Panel (Hidden by default) -->
    <div id="adminPanel">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
            <h3 style="color:var(--warning);">🛠️ Admin Dashboard (ပစ္စည်းစီမံရန်)</h3>
            <button class="btn-sm" style="background:var(--danger);" onclick="logoutAdmin()">ပိတ်မည်</button>
        </div>
        
        <!-- Add New Product Form -->
        <div style="background:var(--darker); padding:15px; border-radius:8px; margin-bottom:20px;">
            <h4 style="margin-bottom:10px;">+ ပစ္စည်းအသစ် / Account အသစ် ထည့်ရန်</h4>
            <div class="form-group">
                <label>အမျိုးအစား ရွေးပါ</label>
                <select id="prodCategory">
                    <option value="item">Game Item (Diamonds / UC)</option>
                    <option value="account">Game Account</option>
                </select>
            </div>
            <div class="form-group">
                <label>ပစ္စည်း / Account နာမည် (ဥပမာ - MLBB 86 Diamonds သို့မဟုတ် Mythic Account)</label>
                <input type="text" id="prodName" placeholder="နာမည်ထည့်ပါ">
            </div>
            <div class="form-group">
                <label>ဈေးနှုန်း (ကျပ်)</label>
                <input type="number" id="prodPrice" placeholder="ဥပမာ - 5000">
            </div>
            <div class="form-group">
                <label>ပုံ Link (Image URL) - မထည့်လည်းရပါသည်</label>
                <input type="text" id="prodImg" placeholder="https://...">
            </div>
            <div class="form-group">
                <label>အသေးစိတ် အချက်အလက် (Account ဆိုလျှင် Skin, Rank, Server စသည်ဖြင့် အပြည့်အစုံရေးပါ)</label>
                <textarea id="prodDesc" rows="3" placeholder="အသေးစိတ်အချက်အလက်..."></textarea>
            </div>
            <button class="buy-btn" onclick="addProduct()">စာရင်းထဲ ထည့်မည်</button>
        </div>

        <!-- Manage Existing Products -->
        <h4>လက်ရှိ ပစ္စည်းစာရင်းများ (ဈေးပြင်ရန် / Sold Out လုပ်ရန်)</h4>
        <div id="adminProductList" style="margin-top:10px;"></div>
    </div>

    <!-- Category Tabs -->
    <div class="tabs">
        <button class="tab-btn active" onclick="switchTab('item', this)">💎 Game Items</button>
        <button class="tab-btn" onclick="switchTab('account', this)">👤 Game Accounts</button>
    </div>

    <!-- Product Display Grid -->
    <div class="grid" id="productGrid"></div>
</div>

<!-- Order Checkout Modal -->
<div class="modal" id="orderModal">
    <div class="modal-content">
        <div class="modal-header">
            <h3>🛒 Order တင်ရန်</h3>
            <button class="close-btn" onclick="closeModal()">&times;</button>
        </div>
        
        <div id="selectedProductInfo" style="margin-bottom:15px; background:#12171b; padding:10px; border-radius:6px;"></div>

        <div class="form-group">
            <label>ဝယ်ယူသူ နာမည်</label>
            <input type="text" id="cusName" placeholder="သင့်နာမည် ထည့်ပါ" required>
        </div>
        <div class="form-group" id="gameIdGroup">
            <label>Game ID & Server ID (Item ဝယ်ယူပါက မဖြစ်မနေထည့်ပါ)</label>
            <input type="text" id="cusGameId" placeholder="ဥပမာ - 12345678 (1234)">
        </div>
        <div class="form-group">
            <label>ငွေပေးချေမည့် နည်းလမ်း ရွေးပါ</label>
            <select id="payMethod">
                <option value="KBZPay">KBZPay</option>
                <option value="WavePay">WavePay</option>
                <option value="AYA Pay">AYA Pay</option>
            </select>
        </div>

        <!-- Payment Details -->
        <div class="payment-box">
            <p style="color:var(--warning); font-weight:bold;">💳 ငွေလွှဲရန် အချက်အလက်</p>
            <p>ဖုန်းနံပါတ်: <strong id="payPhone">09672108091</strong> <button class="copy-btn" onclick="copyPhone()">Copy</button></p>
            <p>အကောင့်နာမည်: <strong>Htet Arkar Phyo</strong></p>
            <p style="font-size:0.8rem; color:#dfe6e9; margin-top:5px;">* ငွေလွှဲပြီးပါက အောက်ပါခလုတ်ကိုနှိပ်ပြီး ငွေလွှဲပြေစာ (Screenshot) နှင့်အတူ Order ပို့ပေးပါ။</p>
        </div>

        <div class="order-actions">
            <button class="tg-btn" onclick="sendOrder('telegram')">✈️ Telegram ဖြင့် Order တင်မည်</button>
            <button class="vb-btn" onclick="sendOrder('viber')">💬 Viber ဖြင့် Order တင်မည်</button>
        </div>
    </div>
</div>

<script>
    // ================= ပြင်ဆင်ရန် နေရာ =================
    const ADMIN_PASSWORD = "admin123"; // Admin ဝင်ရန် Password
    const ADMIN_TELEGRAM_USERNAME = "HtetArkarPhyo"; // သင့် Telegram Username (@ မပါဘဲထည့်ပါ)
    const ADMIN_PHONE = "09672108091"; // Viber နှင့် ငွေလွှဲဖုန်းနံပါတ်
    // ===================================================

    let currentTab = 'item';
    let selectedProduct = null;

    // Default Sample Data
    const defaultProducts = [
        {
            id: 1,
            category: 'item',
            name: 'MLBB - 86 Diamonds',
            price: 4800,
            img: 'https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=500&q=60',
            desc: 'Server: Global / Myanmar\nကြာချိန်: ၅ မိနစ်အတွင်း ရောက်ပါမည်။',
            soldOut: false
        },
        {
            id: 2,
            category: 'item',
            name: 'PUBG - 60 UC',
            price: 3500,
            img: 'https://images.unsplash.com/photo-1593305841991-05c297ba4575?auto=format&fit=crop&w=500&q=60',
            desc: 'Global Version Only\nPlayer ID ပေးရုံဖြင့် ချက်ချင်းထည့်ပေးပါသည်။',
            soldOut: false
        },
        {
            id: 3,
            category: 'account',
            name: 'MLBB Mythic Account (Collector Skin ပါ)',
            price: 85000,
            img: 'https://images.unsplash.com/photo-1511512578047-dfb367046420?auto=format&fit=crop&w=500&q=60',
            desc: 'Rank: Mythical Honor\nSkins: 120+ (Gusion Collector, Chou KOF)\nEmblem: Max All\nBind: Moonton Only (Clean Bind)',
            soldOut: false
        }
    ];

    // Load data from LocalStorage
    let products = JSON.parse(localStorage.getItem('gameStoreProducts')) || defaultProducts;

    function saveProducts() {
        localStorage.setItem('gameStoreProducts', JSON.stringify(products));
        renderProducts();
        renderAdminList();
    }

    // Switch Category Tabs
    function switchTab(tab, btn) {
        currentTab = tab;
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        renderProducts();
    }

    // Render Customer Products
    function renderProducts() {
        const grid = document.getElementById('productGrid');
        grid.innerHTML = '';
        const filtered = products.filter(p => p.category === currentTab);

        if (filtered.length === 0) {
            grid.innerHTML = '<p style="text-align:center; grid-column:1/-1; color:#aaa;">ပစ္စည်းများ မရှိသေးပါ။</p>';
            return;
        }

        filtered.forEach(p => {
            const imgUrl = p.img || 'https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=500&q=60';
            const card = document.createElement('div');
            card.className = 'card';
            card.innerHTML = `
                ${p.soldOut ? '<div class="sold-badge">SOLD OUT</div>' : ''}
                <img src="${imgUrl}" alt="${p.name}">
                <div class="card-body">
                    <span class="badge">${p.category === 'item' ? 'Game Item' : 'Game Account'}</span>
                    <div class="card-title">${p.name}</div>
                    <div class="card-desc">${p.desc}</div>
                    <div class="card-price">${Number(p.price).toLocaleString()} Ks</div>
                    <button class="buy-btn" ${p.soldOut ? 'disabled' : ''} onclick="openOrderModal(${p.id})">
                        ${p.soldOut ? 'ရောင်းပြီးပါပြီ' : 'ဝယ်ယူမည်'}
                    </button>
                </div>
            `;
            grid.appendChild(card);
        });
    }

    // Order Modal Logic
    function openOrderModal(id) {
        selectedProduct = products.find(p => p.id === id);
        if (!selectedProduct) return;

        document.getElementById('selectedProductInfo').innerHTML = `
            <div style="font-weight:bold; color:var(--warning);">${selectedProduct.name}</div>
            <div style="font-size:0.85rem; color:#ccc; margin:4px 0;">${selectedProduct.desc}</div>
            <div style="font-weight:bold; color:var(--success);">ကျသင့်ငွေ: ${Number(selectedProduct.price).toLocaleString()} Ks</div>
        `;
        
        // Show/Hide Game ID field based on category
        document.getElementById('gameIdGroup').style.display = selectedProduct.category === 'item' ? 'block' : 'none';
        document.getElementById('orderModal').style.display = 'flex';
    }

    function closeModal() {
        document.getElementById('orderModal').style.display = 'none';
    }

    function copyPhone() {
        navigator.clipboard.writeText(ADMIN_PHONE);
        alert("ဖုန်းနံပါတ် " + ADMIN_PHONE + " ကို Copy ကူးပြီးပါပြီ။");
    }

    // Send Order to Telegram or Viber
    function sendOrder(platform) {
        const cusName = document.getElementById('cusName').value.trim();
        const cusGameId = document.getElementById('cusGameId').value.trim();
        const payMethod = document.getElementById('payMethod').value;

        if (!cusName) {
            alert("ကျေးဇူးပြု၍ ဝယ်ယူသူ နာမည် ထည့်ပေးပါ။");
            return;
        }
        if (selectedProduct.category === 'item' && !cusGameId) {
            alert("ကျေးဇူးပြု၍ Game ID ထည့်ပေးပါ။");
            return;
        }

        let msg = `🛒 *NEW ORDER* 🛒\n\n`;
        msg += `📦 ပစ္စည်း: ${selectedProduct.name}\n`;
        msg += `💰 ဈေးနှုန်း: ${Number(selectedProduct.price).toLocaleString()} Ks\n`;
        msg += `👤 ဝယ်သူအမည်: ${cusName}\n`;
        if (selectedProduct.category === 'item') {
            msg += `🎮 Game ID: ${cusGameId}\n`;
        }
        msg += `💳 ငွေလွှဲနည်းလမ်း: ${payMethod} (Htet Arkar Phyo)\n\n`;
        msg += `✅ ငွေလွှဲပြေစာ (Screenshot) ပေးပို့ပေးပါခင်ဗျာ။`;

        const encodedMsg = encodeURIComponent(msg);

        if (platform === 'telegram') {
            window.open(`https://t.me/${ADMIN_TELEGRAM_USERNAME}?text=${encodedMsg}`, '_blank');
        } else if (platform === 'viber') {
            // Viber chat link with phone number
            window.open(`viber://chat?number=%2B959672108091&draft=${encodedMsg}`, '_blank');
        }
    }

    // ================= ADMIN FUNCTIONS =================
    function toggleAdminAuth() {
        const panel = document.getElementById('adminPanel');
        if (panel.style.display === 'block') {
            panel.style.display = 'none';
            return;
        }
        const pass = prompt("Admin Password ရိုက်ထည့်ပါ:");
        if (pass === ADMIN_PASSWORD) {
            panel.style.display = 'block';
            renderAdminList();
        } else if (pass !== null) {
            alert("Password မှားယွင်းနေပါသည်။");
        }
    }

    function logoutAdmin() {
        document.getElementById('adminPanel').style.display = 'none';
    }

    function addProduct() {
        const category = document.getElementById('prodCategory').value;
        const name = document.getElementById('prodName').value.trim();
        const price = document.getElementById('prodPrice').value.trim();
        const img = document.getElementById('prodImg').value.trim();
        const desc = document.getElementById('prodDesc').value.trim();

        if (!name || !price) {
            alert("ပစ္စည်းနာမည်နှင့် ဈေးနှုန်း မဖြစ်မနေထည့်ပါ။");
            return;
        }

        const newProd = {
            id: Date.now(),
            category,
            name,
            price: Number(price),
            img,
            desc: desc || 'အသေးစိတ်အချက်အလက် မရှိပါ',
            soldOut: false
        };

        products.unshift(newProd);
        saveProducts();

        // Clear inputs
        document.getElementById('prodName').value = '';
        document.getElementById('prodPrice').value = '';
        document.getElementById('prodImg').value = '';
        document.getElementById('prodDesc').value = '';
        alert("ပစ္စည်းအသစ် ထည့်သွင်းပြီးပါပြီ။");
    }

    function renderAdminList() {
        const list = document.getElementById('adminProductList');
        list.innerHTML = '';
        products.forEach(p => {
            const row = document.createElement('div');
            row.className = 'admin-item-row';
            row.innerHTML = `
                <div>
                    <strong>${p.name}</strong> (${p.category === 'item' ? 'Item' : 'Account'})<br>
                    <span style="color:var(--warning);">${Number(p.price).toLocaleString()} Ks</span> 
                    ${p.soldOut ? '<span style="color:var(--danger); font-weight:bold;">[SOLD OUT]</span>' : ''}
                </div>
                <div style="display:flex; gap:5px;">
                    <button class="btn-sm" style="background:#0984e3;" onclick="editPrice(${p.id})">ဈေးပြင်</button>
                    <button class="btn-sm" style="background:${p.soldOut ? '#00b894' : '#e17055'};" onclick="toggleSoldOut(${p.id})">
                        ${p.soldOut ? 'ပြန်ရောင်းမည်' : 'Sold Out လုပ်မည်'}
                    </button>
                    <button class="btn-sm" style="background:#d63031;" onclick="deleteProduct(${p.id})">ဖျက်မည်</button>
                </div>
            `;
            list.appendChild(row);
        });
    }

    function editPrice(id) {
        const prod = products.find(p => p.id === id);
        const newPrice = prompt(`"${prod.name}" အတွက် ဈေးနှုန်းအသစ် ထည့်ပါ:`, prod.price);
        if (newPrice && !isNaN(newPrice)) {
            prod.price = Number(newPrice);
            saveProducts();
        }
    }

    function toggleSoldOut(id) {
        const prod = products.find(p => p.id === id);
        prod.soldOut = !prod.soldOut;
        saveProducts();
    }

    function deleteProduct(id) {
        if (confirm("ဒီပစ္စည်းကို ဖျက်မှာ သေချာပါသလား?")) {
            products = products.filter(p => p.id !== id);
            saveProducts();
        }
    }

    // Initial Render
    renderProducts();
</script>

</body>
</html>

