<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบจัดการร้านไอติมครบวงจร - Sweet Scoop</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap');

        :root {
            --primary: #ff6b81;
            --primary-dark: #e84393;
            --secondary: #fff0f3;
            --accent: #ffa502;
            --dark: #2f3542;
            --gray: #747d8c;
            --light: #f1f2f6;
            --white: #ffffff;
            --success: #2ed573;
            --danger: #ff4757;
            --warning: #ffa502;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Prompt', sans-serif; }

        body {
            background-color: var(--secondary);
            color: var(--dark);
            line-height: 1.6;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        header {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: var(--white);
            padding: 15px 30px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 15px;
            box-shadow: 0 4px 12px rgba(255, 107, 129, 0.3);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo { font-size: 22px; font-weight: 700; display: flex; align-items: center; gap: 8px; }

        nav { display: flex; flex-wrap: wrap; gap: 8px; }

        .nav-btn {
            background: rgba(255, 255, 255, 0.2);
            color: var(--white);
            border: 1px solid rgba(255, 255, 255, 0.4);
            padding: 8px 14px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 500;
            cursor: pointer;
            transition: 0.2s;
        }

        .nav-btn:hover, .nav-btn.active {
            background: var(--white);
            color: var(--primary-dark);
            font-weight: 600;
        }

        .main-wrap { max-width: 1200px; width: 100%; margin: 25px auto; padding: 0 20px; flex: 1; }
        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeIn 0.25s ease; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .section-title {
            font-size: 20px;
            margin-bottom: 18px;
            color: var(--dark);
            border-left: 5px solid var(--primary);
            padding-left: 12px;
        }

        .pos-grid { display: grid; grid-template-columns: 1fr 350px; gap: 25px; }
        @media (max-width: 850px) { .pos-grid { grid-template-columns: 1fr; } }

        .menu-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 18px; }

        .card {
            background: var(--white);
            border-radius: 14px;
            padding: 18px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.06);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: 0.2s;
        }

        .card:hover { transform: translateY(-4px); box-shadow: 0 8px 16px rgba(255, 107, 129, 0.2); }
        .card-icon { font-size: 48px; margin-bottom: 8px; }
        .card h3 { font-size: 17px; margin-bottom: 4px; }
        .card .desc { font-size: 12px; color: var(--gray); margin-bottom: 10px; }
        .card .price { font-size: 17px; font-weight: 700; color: var(--primary-dark); margin-bottom: 10px; }
        .topping-select { width: 100%; padding: 6px; border: 1px solid #dfe4ea; border-radius: 8px; margin-bottom: 10px; font-size: 13px; }

        .btn { border: none; padding: 9px 16px; border-radius: 8px; font-weight: 600; cursor: pointer; transition: 0.2s; font-size: 14px; }
        .btn-primary { background: var(--primary); color: var(--white); width: 100%; }
        .btn-primary:hover { background: var(--primary-dark); }
        .btn-success { background: var(--success); color: var(--white); }
        .btn-success:hover { background: #26af61; }
        .btn-danger { background: var(--danger); color: var(--white); padding: 5px 10px; font-size: 12px; }
        .btn-warning { background: var(--warning); color: var(--white); padding: 5px 10px; font-size: 12px; }

        .panel { background: var(--white); border-radius: 14px; padding: 20px; box-shadow: 0 4px 14px rgba(0,0,0,0.07); margin-bottom: 20px; }
        .cart-panel { height: fit-content; position: sticky; top: 85px; }

        .cart-items {
            max-height: 280px;
            overflow-y: auto;
            margin: 12px 0;
            border-top: 1px dashed #ced6e0;
            border-bottom: 1px dashed #ced6e0;
            padding: 10px 0;
        }

        .cart-empty { text-align: center; color: #a4b0be; padding: 20px 0; font-size: 14px; }
        .cart-item { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; font-size: 14px; }
        .qty-controls { display: flex; align-items: center; gap: 6px; }
        .qty-btn { background: var(--light); border: none; width: 24px; height: 24px; border-radius: 6px; cursor: pointer; font-weight: bold; }
        .total-row { display: flex; justify-content: space-between; font-size: 18px; font-weight: 700; margin-bottom: 14px; }

        .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; margin-bottom: 15px; }
        input, select { width: 100%; padding: 8px 10px; border: 1px solid #ced6e0; border-radius: 8px; font-size: 14px; }

        .table-wrap { overflow-x: auto; margin-top: 15px; }
        table { width: 100%; border-collapse: collapse; font-size: 14px; }
        th, td { padding: 10px 12px; border-bottom: 1px solid #f1f2f6; text-align: left; }
        th { background: var(--secondary); color: var(--primary-dark); }

        .status-badge { padding: 3px 10px; border-radius: 12px; font-size: 12px; font-weight: 600; }
        .status-ok { background: #d1fae5; color: #065f46; }
        .status-low { background: #fee2e2; color: #b91c1c; }

        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 18px; margin-bottom: 20px; }
        .stat-card { background: var(--white); padding: 20px; border-radius: 14px; box-shadow: 0 4px 10px rgba(0,0,0,0.06); border-left: 5px solid var(--primary); }
        .stat-card h4 { font-size: 14px; color: var(--gray); }
        .stat-card .stat-num { font-size: 26px; font-weight: 700; color: var(--dark); margin-top: 5px; }

        .dfd-map {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 14px;
            margin-top: 12px;
        }
        .dfd-box {
            border: 2px solid #ffd6de;
            background: #fff9fa;
            border-radius: 12px;
            padding: 14px;
        }
        .dfd-box strong { color: var(--primary-dark); display: block; margin-bottom: 6px; }
        .dfd-box ul { padding-left: 18px; font-size: 13px; }

        .modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.5); justify-content: center; align-items: center; z-index: 200; }
        .modal-content { background: var(--white); padding: 24px; border-radius: 14px; width: 90%; max-width: 380px; text-align: center; }
        .receipt-box { text-align: left; background: #f8f9fa; padding: 14px; border-radius: 10px; border: 1px dashed #a4b0be; margin: 14px 0; font-size: 13px; }
        .receipt-box hr { border: none; border-top: 1px dashed #ced6e0; margin: 8px 0; }

        footer { text-align: center; padding: 16px; font-size: 13px; color: var(--gray); }
    </style>
</head>
<body>

<header>
    <div class="logo">🍦 Sweet Scoop ร้านไอติม</div>
    <nav>
        <button class="nav-btn active" onclick="switchTab('pos', this)">1.0 สั่งซื้อ/ชำระเงิน</button>
        <button class="nav-btn" onclick="switchTab('menu', this)">2.0 จัดการเมนู</button>
        <button class="nav-btn" onclick="switchTab('stock', this)">3.0 ตัดสต๊อกวัตถุดิบ</button>
        <button class="nav-btn" onclick="switchTab('report', this)">4.0 รายงานยอดขาย</button>
        <button class="nav-btn" onclick="switchTab('master', this)">6.0 ข้อมูลหลัก & DFD</button>
    </nav>
</header>

<div class="main-wrap">

    <!-- 1.0 รับคำสั่งซื้อและชำระเงิน -->
    <section id="tab-pos" class="tab-content active">
        <div class="pos-grid">
            <div>
                <h2 class="section-title">เลือกเมนูไอศกรีม (Data Store: D1 ข้อมูลเมนูไอศกรีม)</h2>
                <div class="menu-grid" id="posMenuGrid"></div>
            </div>

            <aside class="panel cart-panel">
                <h2 class="section-title">ตะกร้าสินค้า (<span id="cartCount">0</span>)</h2>
                <div class="cart-items" id="cartItems">
                    <div class="cart-empty">ยังไม่มีสินค้าในตะกร้า</div>
                </div>

                <div class="total-row">
                    <span>ยอดรวมสุทธิ:</span>
                    <span id="totalPrice">0.00 ฿</span>
                </div>

                <div style="margin-bottom: 12px;">
                    <label style="font-size:13px; font-weight:600;">วิธีชำระเงิน:</label>
                    <select id="paymentType" onchange="toggleCashInput()" style="margin-top:4px;">
                        <option value="สแกน QR">สแกน QR Code</option>
                        <option value="เงินสด">เงินสด</option>
                    </select>
                </div>

                <div id="cashBox" style="display: none; margin-bottom: 12px;">
                    <label style="font-size:13px; font-weight:600;">รับเงินมา (บาท):</label>
                    <input type="number" id="cashReceived" placeholder="กรอกจำนวนเงิน" style="margin-top:4px;">
                </div>

                <button class="btn btn-success" style="width:100%; padding:12px;" onclick="checkout()">
                    ยืนยันชำระเงินและออกใบเสร็จ
                </button>
            </aside>
        </div>
    </section>

    <!-- 2.0 จัดการเมนูไอศกรีม -->
    <section id="tab-menu" class="tab-content">
        <div class="panel">
            <h2 class="section-title">เพิ่ม / แก้ไขข้อมูลเมนูไอศกรีม (2.0)</h2>
            <div class="form-grid">
                <input type="text" id="newMenuName" placeholder="ชื่อเมนู (เช่น บลูเบอร์รีชีสพาย)">
                <input type="text" id="newMenuDesc" placeholder="คำอธิบายสั้นๆ">
                <input type="number" id="newMenuPrice" placeholder="ราคา (บาท)">
                <select id="newMenuIcon">
                    <option value="🍦">🍦 โคนไอติม</option>
                    <option value="🍨">🍨 ถ้วยซันเด</option>
                    <option value="🍫">🍫 ช็อกโกแลต</option>
                    <option value="🍓">🍓 สตรอว์เบอร์รี</option>
                    <option value="🍵">🍵 ชาเขียว</option>
                    <option value="🍪">🍪 คุกกี้</option>
                    <option value="🥭">🥭 มะม่วง</option>
                    <option value="🫐">🫐 บลูเบอร์รี</option>
                </select>
            </div>
            <button class="btn btn-primary" style="width:auto;" onclick="addNewMenu()">+ เพิ่มเมนูใหม่</button>

            <div class="table-wrap">
                <table>
                    <thead>
                        <tr>
                            <th>รหัสเมนู</th>
                            <th>ไอคอน</th>
                            <th>ชื่อเมนู</th>
                            <th>คำอธิบาย</th>
                            <th>ราคา (บาท)</th>
                            <th>จัดการ</th>
                        </tr>
                    </thead>
                    <tbody id="menuManageBody"></tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- 3.0 ตัดสต๊อกวัตถุดิบ -->
    <section id="tab-stock" class="tab-content">
        <div class="panel">
            <h2 class="section-title">คลังและตัดสต๊อกวัตถุดิบ (Data Store: D3 / D4 ข้อมูลวัตถุดิบ)</h2>
            <p style="font-size:13px; color:var(--gray); margin-bottom:10px;">
                * ระบบจะตัดสต๊อก <strong>เนื้อไอติม / ถ้วย-โคน / ท็อปปิ้ง</strong> ให้อัตโนมัติทุกครั้งที่มีการกดชำระเงินที่หน้า 1.0
            </p>
            <div class="table-wrap">
                <table>
                    <thead>
                        <tr>
                            <th>รหัส</th>
                            <th>ชื่อวัตถุดิบ</th>
                            <th>คงเหลือ</th>
                            <th>หน่วย</th>
                            <th>สถานะ</th>
                            <th>จัดการสต๊อก</th>
                        </tr>
                    </thead>
                    <tbody id="stockBody"></tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- 4.0 รายงานยอดขาย -->
    <section id="tab-report" class="tab-content">
        <div class="stats-grid">
            <div class="stat-card">
                <h4>ยอดขายรวมทั้งหมด</h4>
                <div class="stat-num" id="statTotalSales">0.00 ฿</div>
            </div>
            <div class="stat-card" style="border-left-color: var(--success);">
                <h4>จำนวนบิลที่ขายได้</h4>
                <div class="stat-num" id="statTotalOrders">0 บิล</div>
            </div>
            <div class="stat-card" style="border-left-color: var(--warning);">
                <h4>วัตถุดิบใกล้หมด</h4>
                <div class="stat-num" id="statLowStock">0 รายการ</div>
            </div>
        </div>

        <div class="panel">
            <h2 class="section-title">ประวัติคำสั่งซื้อและยอดขาย (Data Store: D2 ข้อมูลคำสั่งซื้อ)</h2>
            <div class="table-wrap">
                <table>
                    <thead>
                        <tr>
                            <th>เลขที่ใบเสร็จ</th>
                            <th>วันที่-เวลา</th>
                            <th>รายการที่สั่ง</th>
                            <th>วิธีชำระ</th>
                            <th>ยอดรวม (บาท)</th>
                        </tr>
                    </thead>
                    <tbody id="salesBody">
                        <tr><td colspan="5" style="text-align:center; color:#a4b0be;">ยังไม่มีรายการขาย</td></tr>
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- 6.0 ข้อมูลหลัก & สรุปความเชื่อมโยง DFD -->
    <section id="tab-master" class="tab-content">
        <div class="panel">
            <h2 class="section-title">6.0 จัดการข้อมูลหลัก & ความเชื่อมโยงกับแผนภาพ DFD</h2>
            <div class="dfd-map">
                <div class="dfd-box">
                    <strong>1.0 รับคำสั่งซื้อและชำระเงิน</strong>
                    <ul>
                        <li>รับรายการสั่งซื้อจากลูกค้า</li>
                        <li>อ้างอิง D1 และบันทึก D2</li>
                        <li>ออกใบเสร็จรับเงิน</li>
                    </ul>
                </div>
                <div class="dfd-box">
                    <strong>2.0 ปรับปรุงข้อมูลเมนูไอศกรีม</strong>
                    <ul>
                        <li>เพิ่ม / ลบเมนูในระบบ</li>
                        <li>เชื่อมข้อมูลเมนูและราคา</li>
                    </ul>
                </div>
                <div class="dfd-box">
                    <strong>3.0 ตัดสต๊อกวัตถุดิบ</strong>
                    <ul>
                        <li>หักยอดวัตถุดิบอัตโนมัติ (D3/D4)</li>
                        <li>แจ้งเตือนเมื่อใกล้หมด</li>
                    </ul>
                </div>
                <div class="dfd-box">
                    <strong>4.0 จัดทำรายงานยอดขาย</strong>
                    <ul>
                        <li>สรุปบิลและยอดรวมสุทธิ</li>
                        <li>ส่งรายงานให้ผู้จัดการร้าน</li>
                    </ul>
                </div>
            </div>
            <p style="margin-top:14px; font-size:13px; color:var(--gray);">
                หมายเหตุสำหรับส่งงาน: ในผังต้นฉบับที่แนบมามีเลข <code>3.0</code> ซ้ำและคำที่ปะปนจากระบบอื่นอยู่ หากอาจารย์ตรวจความถูกต้องของ DFD แนะนำให้ใช้โครงสร้าง 1.0–4.0 และ 6.0 ตามแท็บด้านบนนี้ครับ[cite: 8]
            </p>
        </div>
    </section>

</div>

<!-- Modal ใบเสร็จรับเงิน -->
<div class="modal" id="receiptModal">
    <div class="modal-content">
        <h3>🧾 ใบเสร็จรับเงิน</h3>
        <div class="receipt-box" id="receiptContent"></div>
        <button class="btn btn-primary" onclick="closeModal()">ปิดหน้าต่าง</button>
    </div>
</div>

<footer>
    ระบบจัดการร้านไอติมครบวงจร | จัดทำโดย นายทินภัทร อยู่คง | รหัสนักศึกษา 69319090074 | ปวส. 1/4 เลขที่ 11
</footer>

<script>
    let menus = [
        { id: 'ICE-01', name: 'วานิลลาคลาสสิก', desc: 'หอมหวาน นุ่มละมุนลิ้น', price: 35, icon: '🍦' },
        { id: 'ICE-02', name: 'ช็อกโกแลตเข้มข้น', desc: 'ดาร์กช็อกแท้ 70%', price: 45, icon: '🍫' },
        { id: 'ICE-03', name: 'สตรอว์เบอร์รีซันเด', desc: 'เปรี้ยวอมหวาน สดชื่น', price: 50, icon: '🍓' },
        { id: 'ICE-04', name: 'มัทฉะชาเขียว', desc: 'ชาเขียวแท้จากญี่ปุ่น', price: 55, icon: '🍵' },
        { id: 'ICE-05', name: 'คุกกี้แอนด์ครีม', desc: 'ผสมโอริโอ้กรอบเต็มคำ', price: 50, icon: '🍪' },
        { id: 'ICE-06', name: 'มะม่วงอกร่องทอง', desc: 'รสมะม่วงแท้หอมหวาน', price: 45, icon: '🥭' }
    ];

    let stocks = [
        { id: 'MAT-01', name: 'ถ้วย/โคนไอศกรีม', qty: 50, unit: 'ชิ้น', min: 15 },
        { id: 'MAT-02', name: 'เนื้อไอติมรวมทุกรส', qty: 40, unit: 'สกู๊ป', min: 10 },
        { id: 'MAT-03', name: 'วิปครีม', qty: 20, unit: 'เสิร์ฟ', min: 5 },
        { id: 'MAT-04', name: 'โอริโอ้บด', qty: 20, unit: 'เสิร์ฟ', min: 5 },
        { id: 'MAT-05', name: 'อัลมอนด์สไลซ์', qty: 15, unit: 'เสิร์ฟ', min: 5 }
    ];

    let cart = [];
    let salesHistory = [];
    let orderCounter = 1;
    let menuCounter = 7;

    function switchTab(tabId, btn) {
        document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
        document.querySelectorAll('.nav-btn').forEach(el => el.classList.remove('active'));
        document.getElementById('tab-' + tabId).classList.add('active');
        btn.classList.add('active');
        if (tabId === 'report') updateStats();
    }

    function renderMenus() {
        const grid = document.getElementById('posMenuGrid');
        grid.innerHTML = menus.map(item => `
            <div class="card">
                <div>
                    <div class="card-icon">${item.icon}</div>
                    <h3>${item.name}</h3>
                    <p class="desc">${item.desc}</p>
                    <div class="price">${item.price} ฿</div>
                    <select class="topping-select" id="topping-${item.id}">
                        <option value="ไม่ใส่ท็อปปิ้ง|0">ไม่ใส่ท็อปปิ้ง (+0฿)</option>
                        <option value="วิปครีม|10">วิปครีม (+10฿)</option>
                        <option value="โอริโอ้บด|10">โอริโอ้บด (+10฿)</option>
                        <option value="อัลมอนด์สไลซ์|15">อัลมอนด์สไลซ์ (+15฿)</option>
                    </select>
                </div>
                <button class="btn btn-primary" onclick="addToCart('${item.id}')">เพิ่มลงตะกร้า</button>
            </div>
        `).join('');

        const tbody = document.getElementById('menuManageBody');
        tbody.innerHTML = menus.map(item => `
            <tr>
                <td><strong>${item.id}</strong></td>
                <td style="font-size:20px;">${item.icon}</td>
                <td>${item.name}</td>
                <td>${item.desc}</td>
                <td>${item.price.toFixed(2)}</td>
                <td><button class="btn btn-danger" onclick="deleteMenu('${item.id}')">ลบ</button></td>
            </tr>
        `).join('');
    }

    function addToCart(menuId) {
        const menu = menus.find(m => m.id === menuId);
        const [toppingName, toppingPriceStr] = document.getElementById(`topping-${menuId}`).value.split('|');
        const toppingPrice = parseInt(toppingPriceStr);
        const key = `${menu.id}_${toppingName}`;
        const existing = cart.find(c => c.key === key);

        if (existing) existing.qty++;
        else cart.push({ key, id: menu.id, name: menu.name, topping: toppingName, unitPrice: menu.price + toppingPrice, qty: 1 });
        renderCart();
    }

    function changeQty(key, delta) {
        const item = cart.find(c => c.key === key);
        if (!item) return;
        item.qty += delta;
        if (item.qty <= 0) cart = cart.filter(c => c.key !== key);
        renderCart();
    }

    function renderCart() {
        const cartEl = document.getElementById('cartItems');
        const totalQty = cart.reduce((s, i) => s + i.qty, 0);
        const totalPrice = cart.reduce((s, i) => s + (i.unitPrice * i.qty), 0);

        document.getElementById('cartCount').textContent = totalQty;
        document.getElementById('totalPrice').textContent = totalPrice.toFixed(2) + ' ฿';

        if (cart.length === 0) {
            cartEl.innerHTML = '<div class="cart-empty">ยังไม่มีสินค้าในตะกร้า</div>';
            return;
        }
        cartEl.innerHTML = cart.map(item => `
            <div class="cart-item">
                <div>
                    <strong>${item.name}</strong><br>
                    <small style="color:#747d8c;">${item.topping} • ${item.unitPrice}฿</small>
                </div>
                <div class="qty-controls">
                    <button class="qty-btn" onclick="changeQty('${item.key}', -1)">-</button>
                    <span>${item.qty}</span>
                    <button class="qty-btn" onclick="changeQty('${item.key}', 1)">+</button>
                </div>
            </div>
        `).join('');
    }

    function toggleCashInput() {
        const method = document.getElementById('paymentType').value;
        document.getElementById('cashBox').style.display = (method === 'เงินสด') ? 'block' : 'none';
    }

    function checkout() {
        if (cart.length === 0) return alert('กรุณาเลือกเมนูอย่างน้อย 1 รายการครับ');
        const totalPrice = cart.reduce((s, i) => s + (i.unitPrice * i.qty), 0);
        const payMethod = document.getElementById('paymentType').value;
        let received = totalPrice, change = 0;

        if (payMethod === 'เงินสด') {
            received = parseFloat(document.getElementById('cashReceived').value);
            if (isNaN(received) || received < totalPrice) return alert('จำนวนเงินที่รับมาไม่เพียงพอครับ');
            change = received - totalPrice;
        }

        cart.forEach(item => {
            adjustStock('MAT-01', -item.qty);
            adjustStock('MAT-02', -item.qty);
            if (item.topping === 'วิปครีม') adjustStock('MAT-03', -item.qty);
            if (item.topping === 'โอริโอ้บด') adjustStock('MAT-04', -item.qty);
            if (item.topping === 'อัลมอนด์สไลซ์') adjustStock('MAT-05', -item.qty);
        });

        const orderId = 'ORD-' + String(orderCounter++).padStart(4, '0');
        const dateStr = new Date().toLocaleString('th-TH');
        const summaryText = cart.map(i => `${i.name} (${i.topping}) x${i.qty}`).join(', ');
        salesHistory.unshift({ orderId, dateStr, summaryText, payMethod, totalPrice });
        renderSales();
        updateStats();

        document.getElementById('receiptContent').innerHTML = `
            <div><strong>เลขที่ใบเสร็จ:</strong> ${orderId}</div>
            <div><strong>วันที่-เวลา:</strong> ${dateStr}</div>
            <hr>
            ${cart.map(i => `<div style="display:flex; justify-content:space-between;"><span>${i.name} (${i.topping}) x${i.qty}</span><span>${(i.unitPrice*i.qty).toFixed(2)}</span></div>`).join('')}
            <hr>
            <div style="display:flex; justify-content:space-between;"><strong>ยอดรวมสุทธิ:</strong><strong>${totalPrice.toFixed(2)} บาท</strong></div>
            <div style="display:flex; justify-content:space-between;"><span>ชำระโดย (${payMethod}):</span><span>${received.toFixed(2)} บาท</span></div>
            <div style="display:flex; justify-content:space-between;"><span>เงินทอน:</span><span>${change.toFixed(2)} บาท</span></div>
        `;
        document.getElementById('receiptModal').style.display = 'flex';

        cart = [];
        document.getElementById('cashReceived').value = '';
        renderCart();
    }

    function closeModal() { document.getElementById('receiptModal').style.display = 'none'; }

    function addNewMenu() {
        const name = document.getElementById('newMenuName').value.trim();
        const desc = document.getElementById('newMenuDesc').value.trim() || 'เมนูอร่อยประจำร้าน';
        const price = parseFloat(document.getElementById('newMenuPrice').value);
        const icon = document.getElementById('newMenuIcon').value;

        if (!name || isNaN(price) || price <= 0) return alert('กรุณากรอกชื่อเมนูและราคาให้ถูกต้องครับ');
        menus.push({ id: 'ICE-' + String(menuCounter++).padStart(2, '0'), name, desc, price, icon });

        document.getElementById('newMenuName').value = '';
        document.getElementById('newMenuDesc').value = '';
        document.getElementById('newMenuPrice').value = '';
        renderMenus();
        alert('เพิ่มเมนูใหม่เรียบร้อยแล้วครับ!');
    }

    function deleteMenu(id) {
        if (!confirm('ต้องการลบเมนูนี้ใช่หรือไม่?')) return;
        menus = menus.filter(m => m.id !== id);
        renderMenus();
    }

    function adjustStock(id, delta) {
        const s = stocks.find(x => x.id === id);
        if (!s) return;
        s.qty = Math.max(0, s.qty + delta);
        renderStocks();
    }

    function renderStocks() {
        const tbody = document.getElementById('stockBody');
        tbody.innerHTML = stocks.map(s => {
            const isLow = s.qty <= s.min;
            return `
                <tr>
                    <td><strong>${s.id}</strong></td>
                    <td>${s.name}</td>
                    <td><strong>${s.qty}</strong></td>
                    <td>${s.unit}</td>
                    <td><span class="status-badge ${isLow ? 'status-low' : 'status-ok'}">${isLow ? 'ใกล้หมด' : 'ปกติ'}</span></td>
                    <td>
                        <button class="btn btn-warning" onclick="adjustStock('${s.id}', -1)">-1</button>
                        <button class="btn btn-success" style="padding:5px 10px; font-size:12px;" onclick="adjustStock('${s.id}', 10)">+10 เติม</button>
                    </td>
                </tr>
            `;
        }).join('');
        updateStats();
    }

    function renderSales() {
        const tbody = document.getElementById('salesBody');
        if (salesHistory.length === 0) return;
        tbody.innerHTML = salesHistory.map(s => `
            <tr>
                <td><strong>${s.orderId}</strong></td>
                <td>${s.dateStr}</td>
                <td>${s.summaryText}</td>
                <td>${s.payMethod}</td>
                <td>${s.totalPrice.toFixed(2)}</td>
            </tr>
        `).join('');
    }

    function updateStats() {
        const total = salesHistory.reduce((sum, s) => sum + s.totalPrice, 0);
        const lowCount = stocks.filter(s => s.qty <= s.min).length;
        document.getElementById('statTotalSales').textContent = total.toFixed(2) + ' ฿';
        document.getElementById('statTotalOrders').textContent = salesHistory.length + ' บิล';
        document.getElementById('statLowStock').textContent = lowCount + ' รายการ';
    }

    renderMenus();
    renderStocks();
    updateStats();
</script>

</body>
</html>
