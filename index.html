<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TDKJC Shop - ร้านค้าของเกม Roblox สุดพรีเมียม</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600&display=swap');
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Kanit', sans-serif; }
        body { background-color: #121214; color: #ffffff; display: flex; flex-direction: column; min-height: 100vh; }
        header { display: flex; justify-content: space-between; align-items: center; padding: 20px 8%; background-color: #1a1a1e; border-bottom: 2px solid #ff4757; }
        .logo { font-size: 26px; font-weight: 600; color: #ff4757; text-transform: uppercase; letter-spacing: 1px; }
        .container { max-width: 1000px; margin: 0 auto; padding: 40px 20px; flex-grow: 1; }
        .category-section { margin-bottom: 50px; }
        .category-title { font-size: 24px; margin-bottom: 20px; border-left: 5px solid #ff4757; padding-left: 12px; }
        .product-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 30px; }
        .product-card { background-color: #1a1a1e; border-radius: 16px; overflow: hidden; border: 1px solid #2d2d35; display: flex; flex-direction: column; justify-content: space-between; }
        .product-img-container { width: 100%; height: 320px; background-color: #2d2d35; }
        .product-img { width: 100%; height: 100%; object-fit: cover; }
        .product-info { padding: 22px; flex-grow: 1; display: flex; flex-direction: column; justify-content: space-between; }
        .product-name { font-size: 20px; font-weight: 600; margin-bottom: 15px; }
        .product-price { color: #ff4757; font-size: 28px; font-weight: 600; margin-bottom: 15px; }
        .btn-buy { display: block; width: 100%; padding: 12px; background-color: #ff4757; color: white; border: none; border-radius: 8px; font-size: 16px; font-weight: 600; cursor: pointer; transition: 0.2s; }
        .btn-buy:hover { background-color: #ff6b81; }

        /* Popup Modal */
        .modal-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-color: rgba(0, 0, 0, 0.85); display: flex; justify-content: center; align-items: center; z-index: 1000; opacity: 0; pointer-events: none; transition: opacity 0.3s ease; }
        .modal-overlay.active { opacity: 1; pointer-events: auto; }
        .modal-box { background-color: #1a1a1e; border: 2px solid #ff4757; border-radius: 16px; width: 100%; max-width: 400px; padding: 25px; text-align: center; position: relative; }
        .modal-close { position: absolute; top: 15px; right: 15px; background: none; border: none; color: #a4a4a8; font-size: 24px; cursor: pointer; }
        .payment-info { background-color: #121214; border: 1px dashed #ff4757; border-radius: 12px; padding: 15px; margin: 15px 0; text-align: left; }
        .btn-submit { width: 100%; padding: 10px; background-color: #ff4757; color: white; border: none; border-radius: 6px; font-weight: bold; cursor: pointer; margin-top: 5px; }
        .btn-confirm { display: block; width: 100%; padding: 12px; background-color: #3ae374; color: #121214; text-decoration: none; border-radius: 8px; font-size: 16px; font-weight: 600; border: none; cursor: pointer; margin-top: 15px; }
    </style>
</head>
<body>

    <header>
        <div class="logo">TDKJC Shop</div>
        <div style="background: #2d2d35; padding: 8px 15px; border-radius: 20px; font-size: 14px;">
            👤 เครดิตของคุณ: <span id="navCredit" style="color:#3ae374; font-weight:bold;">0</span> ฿
        </div>
    </header>

    <main class="container">
        <div class="category-section">
            <h2 class="category-title">หมวดหมู่: Sailor Piece</h2>
            <div class="product-grid">
                
                <div class="product-card">
                    <div class="product-img-container">
                        <img class="product-img" src="king.png" alt="ราชาน้ำเดียว" onerror="this.src='https://via.placeholder.com/320x320?text=king.png'">
                    </div>
                    <div class="product-info">
                        <div class="product-name">เซ็ตพิเศษ: ราชาน้ำเดียว (1 เซ็ตสุดคุ้ม)</div>
                        <div>
                            <div class="product-price">10 ฿</div>
                            <button class="btn-buy" onclick="openOrderModal('ราชาน้ำเดียว', 10)">สั่งซื้อสินค้า</button>
                        </div>
                    </div>
                </div>

                <div class="product-card">
                    <div class="product-img-container">
                        <img class="product-img" src="afk.png" alt="รับ afk sailor piece" onerror="this.src='https://via.placeholder.com/320x320?text=afk.png'">
                    </div>
                    <div class="product-info">
                        <div class="product-name">บริการรับฟาร์ม: รับ afk sailor piece</div>
                        <div>
                            <div class="product-price">5 ฿</div>
                            <button class="btn-buy" onclick="openOrderModal('รับ afk sailor piece (1 วัน)', 5)">สั่งซื้อบริการ</button>
                        </div>
                    </div>
                </div>
                
            </div>
        </div>
    </main>

    <div class="modal-overlay" id="orderModal">
        <div class="modal-box">
            <button class="modal-close" onclick="closeOrderModal()">&times;</button>
            <h3 style="color:#ff4757; margin-bottom:10px;">🛒 สั่งซื้อสินค้า</h3>
            <div id="modalItemName" style="background:#2d2d35; padding:8px; border-radius:6px; margin-bottom:10px;">-</div>

            <div class="payment-info">
                <p style="font-size:12px; color:#a4a4a8; margin-bottom:5px;">เครดิตไม่พอ? เติมเงินด้วยซองของขวัญ TrueMoney Wallet:</p>
                <input type="text" id="topupLink" placeholder="วางลิงก์ซองของขวัญที่นี่..." style="width:100%; padding:8px; background:#121214; color:#fff; border:1px solid #2d2d35; border-radius:4px;">
                <button class="btn-submit" onclick="actionTopup()">⚡ เติมเครดิตเข้าระบบ</button>
            </div>

            <p>ราคาสินค้า: <span id="modalItemPrice" style="color:#ff4757; font-weight:bold;">0</span> ฿</p>
            <button class="btn-confirm" onclick="actionBuy()">🛒 ยืนยันการซื้อด้วยเครดิต</button>
        </div>
    </div>

    <script>
        let currentPrice = 0;
        let currentItem = "";

        // ดึงเครดิตเริ่มต้นจากหลังบ้านมาโชว์เมื่อโหลดหน้าเว็บ
        function loadCredit() {
            fetch('/api/credit')
                .then(res => res.json())
                .then(data => { document.getElementById('navCredit').innerText = data.credit; });
        }
        window.onload = loadCredit;

        function openOrderModal(name, price) {
            currentItem = name;
            currentPrice = price;
            document.getElementById('modalItemName').innerText = name;
            document.getElementById('modalItemPrice').innerText = price;
            document.getElementById('orderModal').classList.add('active');
        }

        function closeOrderModal() {
            document.getElementById('orderModal').classList.remove('active');
        }

        // ฟังก์ชันกดเติมเงิน
        function actionTopup() {
            const link = document.getElementById('topupLink').value;
            if(!link) return alert("กรุณาวางลิงก์ซองของขวัญก่อนครับ");

            fetch('/api/topup', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ walletLink: link })
            })
            .then(res => res.json())
            .then(data => {
                alert(data.message);
                if(data.success) {
                    document.getElementById('navCredit').innerText = data.newCredit;
                    document.getElementById('topupLink').value = "";
                }
            });
        }

        // ฟังก์ชันกดซื้อสินค้า
        function actionBuy() {
            fetch('/api/buy', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ item: currentItem, price: currentPrice })
            })
            .then(res => res.json())
            .then(data => {
                alert(data.message);
                if(data.success) {
                    document.getElementById('navCredit').innerText = data.newCredit;
                    closeOrderModal();
                }
            });
        }
    </script>
</body>
</html>