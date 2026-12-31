<!DOCTYPE html>  
<html lang="zh-Hant">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />  
  <title>OSAKA 2026 | 旅遊手冊</title>  
  <!-- 引入手繪感字體與簡潔無襯線字體 -->  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&family=Patrick+Hand&display=swap" rel="stylesheet">  
  <style>  
    :root {  
      /* 金屬黑白灰色系 */  
      --bg-color: #F4F4F6;  
      --card-bg: #FFFFFF;  
      --ink-black: #18181B;  
      --metal-dark: #27272A;  
      --metal-mid: #71717A;  
      --metal-light: #D4D4D8;  
      --metal-shine: #E4E4E7;  
      --accent-bg: #F4F4F5;  
      --shadow-solid: 4px 4px 0px #18181B;  
      --shadow-sm: 2px 2px 0px #18181B;  
      --border-sketch: 2px solid #18181B;  
      --radius-lg: 20px;  
      --radius-md: 14px;  
      --radius-sm: 10px;  
    }  
  
    * {  
      box-sizing: border-box;  
      margin: 0;  
      padding: 0;  
      -webkit-tap-highlight-color: transparent;  
    }  
  
    body {  
      font-family: 'Noto Sans TC', sans-serif;  
      background-color: var(--bg-color);  
      background-image: radial-gradient(#d4d4d8 1px, transparent 1px);  
      background-size: 20px 20px;  
      color: var(--ink-black);  
      padding-bottom: 90px;  
      line-height: 1.5;  
    }  
  
    .hand-font {  
      font-family: 'Patrick Hand', 'Noto Sans TC', cursive;  
      letter-spacing: 0.5px;  
    }  
  
    /* 頂部標題列 */  
    header {  
      background: linear-gradient(135deg, #18181b 0%, #3f3f46 100%);  
      color: #fff;  
      padding: 18px 20px 14px;  
      border-bottom: 3px solid var(--ink-black);  
      position: sticky;  
      top: 0;  
      z-index: 100;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
    }  
  
    .brand h1 {  
      font-size: 1.35rem;  
      font-weight: 700;  
      letter-spacing: 1px;  
    }  
  
    .brand p {  
      font-size: 0.75rem;  
      color: #d4d4d8;  
      margin-top: 2px;  
    }  
  
    .sync-btn {  
      background: #fff;  
      color: var(--ink-black);  
      border: 2px solid #000;  
      border-radius: 999px;  
      padding: 6px 12px;  
      font-size: 0.78rem;  
      font-weight: 700;  
      cursor: pointer;  
      box-shadow: 2px 2px 0px #000;  
      transition: transform 0.1s;  
    }  
    .sync-btn:active {  
      transform: translate(2px, 2px);  
      box-shadow: 0px 0px 0px #000;  
    }  
  
    /* 主要容器 */  
    main {  
      max-width: 720px;  
      margin: 0 auto;  
      padding: 16px;  
    }  
  
    .tab-page {  
      display: none;  
      animation: fadeIn 0.25s ease;  
    }  
    .tab-page.active {  
      display: block;  
    }  
  
    @keyframes fadeIn {  
      from { opacity: 0; transform: translateY(6px); }  
      to { opacity: 1; transform: translateY(0); }  
    }  
  
    /* 手繪風圓角卡片 */  
    .card {  
      background: var(--card-bg);  
      border: var(--border-sketch);  
      border-radius: var(--radius-lg);  
      box-shadow: var(--shadow-solid);  
      padding: 18px;  
      margin-bottom: 18px;  
      position: relative;  
    }  
  
    .card-title {  
      font-size: 1.1rem;  
      font-weight: 700;  
      display: flex;  
      align-items: center;  
      gap: 8px;  
      margin-bottom: 12px;  
      padding-bottom: 8px;  
      border-bottom: 2px dashed var(--metal-light);  
    }  
  
    .badge {  
      display: inline-block;  
      background: var(--ink-black);  
      color: #fff;  
      font-size: 0.72rem;  
      padding: 2px 8px;  
      border-radius: 99px;  
      font-weight: 700;  
    }  
    .badge-outline {  
      background: var(--metal-shine);  
      color: var(--ink-black);  
      border: 1.5px solid var(--ink-black);  
    }  
  
    /* 航班樣式 */  
    .flight-box {  
      border: 2px solid var(--ink-black);  
      border-radius: var(--radius-md);  
      padding: 14px;  
      margin-bottom: 12px;  
      background: linear-gradient(to right, #fafafa, #f4f4f5);  
    }  
    .flight-route {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-top: 8px;  
    }  
    .flight-time {  
      font-size: 1.3rem;  
      font-weight: 700;  
    }  
    .flight-arrow {  
      flex: 1;  
      text-align: center;  
      border-bottom: 2px dashed var(--metal-mid);  
      margin: 0 12px;  
      position: relative;  
      font-size: 0.8rem;  
      color: var(--metal-mid);  
      padding-bottom: 2px;  
    }  
  
    /* 住宿列表 */  
    .hotel-item {  
      border: 1.5px solid var(--ink-black);  
      border-radius: var(--radius-md);  
      padding: 12px;  
      margin-bottom: 10px;  
      background: #fff;  
    }  
    .hotel-actions {  
      display: flex;  
      gap: 8px;  
      margin-top: 8px;  
    }  
    .btn-sm {  
      background: var(--metal-shine);  
      border: 1.5px solid var(--ink-black);  
      border-radius: 8px;  
      padding: 4px 10px;  
      font-size: 0.75rem;  
      font-weight: 600;  
      cursor: pointer;  
      text-decoration: none;  
      color: var(--ink-black);  
      display: inline-block;  
    }  
    .btn-sm:hover {  
      background: var(--ink-black);  
      color: #fff;  
    }  
  
    /* 時間軸切換 */  
    .day-selector {  
      display: flex;  
      gap: 8px;  
      overflow-x: auto;  
      padding-bottom: 8px;  
      margin-bottom: 14px;  
      scrollbar-width: none;  
    }  
    .day-selector::-webkit-scrollbar { display: none; }  
    .day-pill {  
      flex: 0 0 auto;  
      background: #fff;  
      border: 2px solid var(--ink-black);  
      border-radius: 14px;  
      padding: 8px 14px;  
      font-size: 0.85rem;  
      font-weight: 700;  
      cursor: pointer;  
      box-shadow: var(--shadow-sm);  
      text-align: center;  
      transition: all 0.15s;  
    }  
    .day-pill.active {  
      background: var(--ink-black);  
      color: #fff;  
      transform: translate(1px, 1px);  
      box-shadow: 0px 0px 0px #000;  
    }  
    .day-pill span {  
      display: block;  
      font-size: 0.7rem;  
      font-weight: 400;  
      opacity: 0.85;  
    }  
  
    /* 每日行程時間軸 */  
    .timeline {  
      position: relative;  
      padding-left: 22px;  
      border-left: 2px dashed var(--ink-black);  
      margin-left: 8px;  
    }  
    .tl-item {  
      position: relative;  
      margin-bottom: 16px;  
      background: #fafafa;  
      border: 1.5px solid var(--ink-black);  
      border-radius: var(--radius-md);  
      padding: 12px;  
    }  
    .tl-item::before {  
      content: '';  
      position: absolute;  
      left: -29px;  
      top: 14px;  
      width: 12px;  
      height: 12px;  
      background: #fff;  
      border: 2.5px solid var(--ink-black);  
      border-radius: 50%;  
    }  
    .tl-time {  
      font-size: 0.8rem;  
      font-weight: 700;  
      color: var(--metal-dark);  
      margin-bottom: 4px;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
    }  
    .tl-title {  
      font-size: 0.98rem;  
      font-weight: 700;  
      margin-bottom: 4px;  
    }  
    .tl-desc {  
      font-size: 0.83rem;  
      color: #3f3f46;  
    }  
    .stationery-box {  
      margin-top: 8px;  
      background: #fff;  
      border: 1.5px dashed var(--metal-mid);  
      border-radius: 10px;  
      padding: 8px 10px;  
      font-size: 0.8rem;  
    }  
    .stationery-box label {  
      display: flex;  
      align-items: center;  
      gap: 6px;  
      padding: 3px 0;  
      cursor: pointer;  
    }  
  
    /* 統計數字卡 */  
    .stat-grid {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 12px;  
      margin-bottom: 14px;  
    }  
    .stat-card {  
      background: linear-gradient(145deg, #27272a, #18181b);  
      color: #fff;  
      border: 2px solid #000;  
      border-radius: var(--radius-md);  
      padding: 14px;  
      box-shadow: var(--shadow-sm);  
    }  
    .stat-card.light {  
      background: #fff;  
      color: var(--ink-black);  
    }  
    .stat-label {  
      font-size: 0.75rem;  
      opacity: 0.8;  
    }  
    .stat-value {  
      font-size: 1.35rem;  
      font-weight: 700;  
      margin-top: 4px;  
    }  
  
    /* 表單元素 */  
    .form-grid {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 10px;  
      margin-bottom: 10px;  
    }  
    .form-full {  
      grid-column: 1 / -1;  
    }  
    input, select, textarea {  
      width: 100%;  
      padding: 9px 11px;  
      border: 2px solid var(--ink-black);  
      border-radius: var(--radius-sm);  
      font-family: inherit;  
      font-size: 0.88rem;  
      background: #fff;  
      color: var(--ink-black);  
    }  
    .btn-primary {  
      width: 100%;  
      background: var(--ink-black);  
      color: #fff;  
      border: 2px solid var(--ink-black);  
      border-radius: var(--radius-sm);  
      padding: 10px;  
      font-size: 0.92rem;  
      font-weight: 700;  
      cursor: pointer;  
      box-shadow: var(--shadow-sm);  
    }  
    .btn-primary:active {  
      transform: translate(2px, 2px);  
      box-shadow: none;  
    }  
  
    /* 清單與記帳項目 */  
    .list-item {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      padding: 10px 12px;  
      border: 1.5px solid var(--ink-black);  
      border-radius: var(--radius-sm);  
      margin-bottom: 8px;  
      background: #fafafa;  
      gap: 10px;  
    }  
    .list-item.checked span {  
      text-decoration: line-through;  
      color: var(--metal-mid);  
    }  
    .del-btn {  
      background: transparent;  
      border: 1.5px solid var(--metal-mid);  
      color: var(--metal-dark);  
      border-radius: 6px;  
      padding: 2px 7px;  
      font-size: 0.72rem;  
      cursor: pointer;  
    }  
  
    /* 打卡牆照片網格 */  
    .spot-card {  
      border: 2px solid var(--ink-black);  
      border-radius: var(--radius-md);  
      overflow: hidden;  
      margin-bottom: 14px;  
      background: #fff;  
      box-shadow: var(--shadow-sm);  
    }  
    .spot-img-wrap {  
      width: 100%;  
      height: 190px;  
      background: #e4e4e7;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      position: relative;  
      border-bottom: 2px solid var(--ink-black);  
      overflow: hidden;  
    }  
    .spot-img-wrap img {  
      width: 100%;  
      height: 100%;  
      object-fit: cover;  
    }  
    .spot-body {  
      padding: 12px;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      gap: 8px;  
    }  
    .upload-label {  
      background: var(--ink-black);  
      color: #fff;  
      padding: 6px 12px;  
      border-radius: 8px;  
      font-size: 0.75rem;  
      font-weight: 700;  
      cursor: pointer;  
      white-space: nowrap;  
    }  
  
    /* 底部固定導覽列 */  
    nav.bottom-nav {  
      position: fixed;  
      bottom: 0;  
      left: 0;  
      right: 0;  
      background: #fff;  
      border-top: 2.5px solid var(--ink-black);  
      display: flex;  
      justify-content: space-around;  
      padding: 8px 4px env(safe-area-inset-bottom, 8px);  
      z-index: 200;  
    }  
    .nav-btn {  
      background: none;  
      border: none;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      gap: 2px;  
      font-size: 0.68rem;  
      color: var(--metal-mid);  
      cursor: pointer;  
      padding: 4px 6px;  
      border-radius: 10px;  
      font-weight: 500;  
    }  
    .nav-btn .icon {  
      font-size: 1.2rem;  
    }  
    .nav-btn.active {  
      color: var(--ink-black);  
      font-weight: 700;  
      background: var(--metal-shine);  
    }  
  
    /* Modal 共編同步 */  
    .modal-overlay {  
      display: none;  
      position: fixed;  
      inset: 0;  
      background: rgba(0,0,0,0.6);  
      z-index: 300;  
      align-items: center;  
      justify-content: center;  
      padding: 16px;  
    }  
    .modal-overlay.show { display: flex; }  
    .modal-box {  
      background: #fff;  
      border: 3px solid #000;  
      border-radius: var(--radius-lg);  
      box-shadow: 6px 6px 0 #000;  
      max-width: 460px;  
      width: 100%;  
      padding: 20px;  
    }  
  </style>  
</head>  
<body>  
  
  <header>  
    <div class="brand">  
      <h1 class="hand-font">OSAKA TRIP 2026</h1>  
      <p>1/6 – 1/11 · 2 Travelers · 手繪金屬旅遊手冊</p>  
    </div>  
    <button class="sync-btn" onclick="openSyncModal()">⇄ 旅伴共編</button>  
  </header>  
  
  <main>  
    <!-- 分頁 1：航班與住宿 -->  
    <section id="tab-flight" class="tab-page active">  
      <div class="card">  
        <div class="card-title">✈️ 航班資訊 <span class="badge">2位</span></div>  
          
        <div class="flight-box">  
          <div style="display:flex; justify-content:space-between; align-items:center;">  
            <span class="badge">去程 1/6</span>  
            <strong class="hand-font" style="font-size:1.1rem;">IT284</strong>  
          </div>  
          <div class="flight-route">  
            <div>  
              <div class="flight-time">06:55</div>  
              <div style="font-size:0.75rem; color:#52525b;">出發 (KHH)</div>  
            </div>  
            <div class="flight-arrow">直飛關西機場</div>  
            <div style="text-align:right;">  
              <div class="flight-time">10:40</div>  
              <div style="font-size:0.75rem; color:#52525b;">抵達 (KIX)</div>  
            </div>  
          </div>  
        </div>  
  
        <div class="flight-box" style="margin-bottom:0;">  
          <div style="display:flex; justify-content:space-between; align-items:center;">  
            <span class="badge badge-outline">回程 1/11</span>  
            <strong class="hand-font" style="font-size:1.1rem;">IT285</strong>  
          </div>  
          <div class="flight-route">  
            <div>  
              <div class="flight-time">11:30</div>  
              <div style="font-size:0.75rem; color:#52525b;">關西機場 (KIX)</div>  
            </div>  
            <div class="flight-arrow">返回高雄</div>  
            <div style="text-align:right;">  
              <div class="flight-time">14:00</div>  
              <div style="font-size:0.75rem; color:#52525b;">抵達高雄 (KHH)</div>  
            </div>  
          </div>  
        </div>  
      </div>  
  
      <div class="card">  
        <div class="card-title">🏨 住宿資訊 <span class="badge badge-outline">共3段</span></div>  
          
        <div class="hotel-item">  
          <span class="badge">1/6 – 1/8 (2晚)</span>  
          <div style="font-weight:700; margin-top:6px;">住宿一（行程備註：The Peak）</div>  
          <div style="font-size:0.83rem; color:#3f3f46; margin-top:2px;">1-chōme-5-4 Sangenyahigashi 大阪 日本 551-0002</div>  
          <div class="hotel-actions">  
            <button class="btn-sm" onclick="copyText('1-chōme-5-4 Sangenyahigashi 大阪 日本 551-0002')">複製地址</button>  
            <a class="btn-sm" target="_blank" href="https://www.google.com/maps/search/?api=1&query=1-chome-5-4+Sangenyahigashi+Osaka+551-0002">Google 地圖</a>  
          </div>  
        </div>  
  
        <div class="hotel-item">  
          <span class="badge">1/8 – 1/10 (2晚)</span>  
          <div style="font-weight:700; margin-top:6px;">住宿二（行程備註：WAYFARER）</div>  
          <div style="font-size:0.83rem; color:#3f3f46; margin-top:2px;">1-chōme-2-7 Minamisenba, Chuo Ward, Osaka 大阪 日本 542-0081</div>  
          <div class="hotel-actions">  
            <button class="btn-sm" onclick="copyText('1-chōme-2-7 Minamisenba, Chuo Ward, Osaka 542-0081')">複製地址</button>  
            <a class="btn-sm" target="_blank" href="https://www.google.com/maps/search/?api=1&query=1-chome-2-7+Minamisenba+Chuo+Ward+Osaka+542-0081">Google 地圖</a>  
          </div>  
        </div>  
  
        <div class="hotel-item" style="margin-bottom:0;">  
          <span class="badge badge-outline">1/10 – 1/11 (1晚)</span>  
          <div style="font-weight:700; margin-top:6px;">住宿三（行程備註：Odysis）</div>  
          <div style="font-size:0.83rem; color:#3f3f46; margin-top:2px;">Rinku Oral North 1 Block 泉佐野 日本 5980048</div>  
          <div class="hotel-actions">  
            <button class="btn-sm" onclick="copyText('Rinku Oral North 1 Block 泉佐野 日本 5980048')">複製地址</button>  
            <a class="btn-sm" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Rinku+Town+Izumisano+Osaka+598-0048">Google 地圖</a>  
          </div>  
        </div>  
      </div>  
    </section>  
  
    <!-- 分頁 2：旅遊總支出及個人花費 -->  
    <section id="tab-summary" class="tab-page">  
      <div class="card">  
        <div class="card-title">📊 旅遊總支出統計</div>  
        <div style="display:flex; align-items:center; justify-content:space-between; margin-bottom:12px; font-size:0.82rem;">  
          <span>匯率設定：1 JPY = </span>  
          <input type="number" id="exchange-rate" step="0.001" value="0.215" style="width:90px; padding:4px 8px;" onchange="updateSummary()" />  
          <span>TWD</span>  
        </div>  
        <div class="stat-grid">  
          <div class="stat-card">  
            <div class="stat-label">總支出（折合台幣）</div>  
            <div class="stat-value" id="sum-total-twd">NT$ 0</div>  
          </div>  
          <div class="stat-card light">  
            <div class="stat-label">每人平均分攤</div>  
            <div class="stat-value" id="sum-per-person">NT$ 0</div>  
          </div>  
        </div>  
        <div id="payer-breakdown" style="font-size:0.85rem; border-top:2px dashed var(--metal-light); padding-top:12px;"></div>  
      </div>  
  
      <div class="card">  
        <div class="card-title">🧾 分類花費明細（含未支付／已記錄）</div>  
        <div id="category-breakdown" style="font-size:0.85rem;"></div>  
        <p style="font-size:0.75rem; color:var(--metal-mid); margin-top:10px;">  
          ※ 提示：所有在「記帳」分頁新增的款項（包含未支付/待付款項目）都會自動加總至此處。  
        </p>  
      </div>  
    </section>  
  
    <!-- 分頁 3：每日行程 -->  
    <section id="tab-itinerary" class="tab-page">  
      <div class="day-selector" id="day-selector"></div>  
      <div class="card">  
        <div class="card-title" id="itinerary-title">DAY 1</div>  
        <div id="itinerary-stay" style="font-size:0.8rem; background:var(--metal-shine); padding:6px 10px; border-radius:8px; margin-bottom:14px; border:1.5px solid var(--ink-black);"></div>  
        <div class="timeline" id="itinerary-timeline"></div>  
      </div>  
    </section>  
  
    <!-- 分頁 4：記帳 -->  
    <section id="tab-expense" class="tab-page">  
      <div class="card">  
        <div class="card-title">➕ 新增花費</div>  
        <div class="form-grid">  
          <select id="exp-date">  
            <option value="1/6 (D1)">1/6 (D1)</option>  
            <option value="1/7 (D2)">1/7 (D2)</option>  
            <option value="1/8 (D3)">1/8 (D3)</option>  
            <option value="1/9 (D4)">1/9 (D4)</option>  
            <option value="1/10 (D5)">1/10 (D5)</option>  
            <option value="1/11 (D6)">1/11 (D6)</option>  
            <option value="事前/未支付">事前 / 未支付</option>  
          </select>  
          <select id="exp-cat" onchange="toggleCustomCat()">  
            <option value="餐飲">餐飲</option>  
            <option value="住宿">住宿</option>  
            <option value="門票">門票</option>  
            <option value="交通">交通</option>  
            <option value="伴手禮">伴手禮</option>  
            <option value="購物">購物</option>  
            <option value="custom">自行輸入...</option>  
          </select>  
          <input type="text" id="exp-cat-custom" class="form-full" placeholder="請輸入自訂分類" style="display:none;" />  
          <input type="text" id="exp-item" class="form-full" placeholder="項目名稱（例：板前燒肉一光）" />  
          <input type="number" id="exp-amount" placeholder="金額" />  
          <select id="exp-currency">  
            <option value="JPY">JPY (日圓)</option>  
            <option value="TWD">TWD (台幣)</option>  
          </select>  
          <select id="exp-payer" class="form-full">  
            <option value="旅伴 A">旅伴 A 付款</option>  
            <option value="旅伴 B">旅伴 B 付款</option>  
            <option value="待支付">未支付 / 待付款</option>  
          </select>  
        </div>  
        <button class="btn-primary" onclick="addExpense()">新增記帳紀錄</button>  
      </div>  
  
      <div class="card">  
        <div class="card-title">📝 花費清單 <span class="badge" id="exp-count">0 筆</span></div>  
        <div id="expense-list"></div>  
      </div>  
    </section>  
  
    <!-- 分頁 5：行李準備 -->  
    <section id="tab-packing" class="tab-page">  
      <div class="card">  
        <div class="card-title">🧳 行李準備清單 <span class="badge badge-outline" id="pack-progress">0/0</span></div>  
        <div style="display:flex; gap:8px; margin-bottom:14px;">  
          <input type="text" id="pack-input" placeholder="新增行李項目（例：行動電源）" />  
          <button class="btn-primary" style="width:90px;" onclick="addPacking()">新增</button>  
        </div>  
        <div id="packing-list"></div>  
      </div>  
    </section>  
  
    <!-- 分頁 6：必拍景點＆美食打卡 -->  
    <section id="tab-spots" class="tab-page">  
      <div class="card">  
        <div class="card-title">📸 必拍景點 ＆ 美食打卡牆</div>  
        <p style="font-size:0.8rem; color:var(--metal-mid); margin-bottom:12px;">點擊下方按鈕可從手機或電腦上傳實拍照片打卡（照片會壓縮並儲存在本機瀏覽器中）。</p>  
        <div style="display:flex; gap:8px; margin-bottom:14px;">  
          <input type="text" id="spot-input" placeholder="新增自訂打卡地點..." />  
          <button class="btn-primary" style="width:90px;" onclick="addCustomSpot()">新增</button>  
        </div>  
        <div id="spots-container"></div>  
      </div>  
    </section>  
  </main>  
  
  <!-- 底部導覽列 -->  
  <nav class="bottom-nav">  
    <button class="nav-btn active" onclick="switchTab('tab-flight', this)"><span class="icon">✈️</span><span>航班住宿</span></button>  
    <button class="nav-btn" onclick="switchTab('tab-summary', this)"><span class="icon">📊</span><span>總支出</span></button>  
    <button class="nav-btn" onclick="switchTab('tab-itinerary', this)"><span class="icon">🗓️</span><span>每日行程</span></button>  
    <button class="nav-btn" onclick="switchTab('tab-expense', this)"><span class="icon">💰</span><span>記帳</span></button>  
    <button class="nav-btn" onclick="switchTab('tab-packing', this)"><span class="icon">🧳</span><span>行李</span></button>  
    <button class="nav-btn" onclick="switchTab('tab-spots', this)"><span class="icon">📸</span><span>打卡</span></button>  
  </nav>  
  
  <!-- 共編同步 Modal -->  
  <div class="modal-overlay" id="sync-modal">  
    <div class="modal-box">  
      <h3 style="margin-bottom:8px;">⇄ 旅伴共編資料同步</h3>  
      <p style="font-size:0.8rem; color:#52525b; margin-bottom:10px;">  
        <strong>操作方式：</strong><br>  
        1. 點擊「匯出共編碼」並複製傳給旅伴（LINE / 備忘錄）。<br>  
        2. 旅伴打開此網頁後，貼上共編碼並點擊「匯入覆蓋」，即可同步所有記帳、行李勾選與文具清單！  
      </p>  
      <textarea id="sync-data-area" rows="4" placeholder="在此貼上旅伴傳來的共編碼..." style="margin-bottom:10px; font-size:0.75rem;"></textarea>  
      <div style="display:flex; gap:8px;">  
        <button class="btn-primary" onclick="exportSyncData()">匯出並複製</button>  
        <button class="btn-primary" style="background:#fff; color:#000;" onclick="importSyncData()">匯入覆蓋</button>  
      </div>  
      <button class="btn-sm" style="width:100%; margin-top:10px; text-align:center;" onclick="closeSyncModal()">關閉</button>  
    </div>  
  </div>  
  
  <script>  
    // ====== 每日行程資料 ======  
    const ITINERARY = [  
      {  
        day: 'DAY 1', date: '1/6', title: '抵達大阪 · 難波 · 心齋橋購物',  
        stay: '住宿：1-chōme-5-4 Sangenyahigashi 大阪 551-0002 (The Peak)',  
        items: [  
          { time: '10:40', mode: '✈️ 航班', title: '抵達關西機場', desc: 'IT284 降落' },  
          { time: '10:40–12:30', mode: '🚆 電車/交通', title: '入境、領行李、前往大阪', desc: '預計停留 1h50m' },  
          { time: '12:30–13:15', mode: '🚶 步行', title: '午餐：天婦羅まきの-難波千日前店', desc: '預計停留 45m' },  
          { time: '13:30–14:45', mode: '🚶 步行', title: '日本橋電電街', desc: 'Torejaras、Jungle、VOLKS、Joshin' },  
          { time: '14:45–15:15', mode: '🚇 搭車或步行', title: '前往 Orange Street', desc: '視當時位置決定' },  
          { time: '15:15–15:45', mode: '🚶 步行', title: 'Orange Street 逛街', desc: 'WISM、STUDIOUS、SORA、Kindal、Override' },  
          { time: '15:45–16:00', mode: '🚶 步行', title: '前往 Mok.Ph', desc: '移動時間 15m' },  
          { time: '16:00–17:00', mode: '📷 體驗', title: 'Mok.Photo 自拍攝影', desc: '預計停留 1h' },  
          { time: '17:00–18:30', mode: '🛍️ 步行', title: '心齋橋購物', desc: 'Vivienne Westwood、BILLY’S、atmos、3COINS、PET PARADISE、Godzilla Store' },  
          { time: '19:00–21:00', mode: '🍽️ 晚餐', title: '板前燒肉一光 千日前店', desc: '預計停留 2h' },  
          { time: '21:00–21:30', mode: '🚶 步行', title: '道頓堀、Strawberry Mania', desc: '夜拍與甜點' }  
        ]  
      },  
      {  
        day: 'DAY 2', date: '1/7', title: 'USJ 日本環球影城全天',  
        stay: '住宿：1-chōme-5-4 Sangenyahigashi 大阪 551-0002 (The Peak)',  
        items: [  
          { time: '全天', mode: '🚆 JR', title: 'USJ 日本環球影城', desc: '盡情遊玩一整天！' }  
        ]  
      },  
      {  
        day: 'DAY 3', date: '1/8', title: '海遊館 · 古董車博物館 · JoJo拉麵',  
        stay: '住宿：1-chōme-2-7 Minamisenba, Chuo Ward, Osaka 542-0081 (WAYFARER)',  
        items: [  
          { time: '08:30–09:30', mode: '🚇 地鐵', title: '早餐、出發', desc: '前往天保山' },  
          { time: '09:45–10:00', mode: '🎫 入場', title: '入場大阪海遊館', desc: '預計停留約 3h' },  
          { time: '13:00–14:00', mode: '🍽️ 午餐', title: '午餐 (天保山附近)', desc: '預計停留 1h' },  
          { time: '14:00–15:30', mode: '🚶 步行', title: 'GLION MUSEUM 古董車博物館', desc: '預計停留 1h30m' },  
          { time: '15:30–18:30', mode: '✨ 自由時間', title: '自由活動時間', desc: '可前往入住 WAYFARER 或市區逛街' },  
          { time: '18:30–19:00', mode: '🚇 地鐵', title: '前往本町拉麵店', desc: '移動時間 30m' },  
          { time: '19:00–20:30', mode: '🍜 晚餐', title: 'JoJo 主題拉麵店クセが強い麺屋 れいわ', desc: '預計停留 1h30m' }  
        ]  
      },  
      {  
        day: 'DAY 4', date: '1/9', title: '大阪城 · 梅田逛街 · 藍天大廈夜景',  
        stay: '住宿：1-chōme-2-7 Minamisenba, Chuo Ward, Osaka 542-0081 (WAYFARER)',  
        items: [  
          { time: '07:30–08:30', mode: '🏨 退房', title: 'The Peak 退房、處理行李', desc: '先確認 WAYFARER 能否寄放' },  
          { time: '08:30–09:00', mode: '🚇 地鐵', title: '前往大阪城', desc: '移動 30m' },  
          { time: '09:00–11:00', mode: '🏯 觀光', title: '大阪城 天守閣、拍照', desc: '預計停留 2h' },  
          { time: '11:00–12:00', mode: '🍽️ 午餐', title: '午餐 (大阪城附近)', desc: '預計停留 1h' },  
          { time: '12:00–12:30', mode: '🚇 地鐵', title: '前往梅田', desc: '移動 30m' },  
          { time: '12:30–13:00', mode: '☕ 咖啡', title: 'Blue Bottle Coffee 茶屋町店', desc: '預計停留 30m' },  
          { time: '13:00–13:30', mode: '⛩️ 參拜', title: '綱敷天神社御旅社 (Godzilla 御守)', desc: '預計停留 30m' },  
          { time: '13:30–15:00', mode: '🛍️ 購物', title: 'Yodobashi Camera 文具購物', desc: '勾選下方文具清單：', hasStationery: true },  
          { time: '15:00–15:30', mode: '🍰 甜點', title: 'grenier Osaka 甜點、伴手禮', desc: '預計停留 30m' },  
          { time: '15:30–16:00', mode: '🍦 甜點', title: 'KITH TREATS 甜點', desc: '預計停留 30m' },  
          { time: '16:00–16:40', mode: '⭐ 購物', title: 'THE★JOJO WORLD OSAKA LUCUA SOUTH 10F', desc: '預計停留 40m' },  
          { time: '16:40–17:00', mode: '🚶 步行', title: '前往梅田藍天大廈', desc: '步行 20m' },  
          { time: '17:00–18:30', mode: '🌇 夜景', title: '梅田藍天大廈空中庭園 (黃昏、夜景)', desc: '預計停留 1h30m' },  
          { time: '18:30–19:00', mode: '☕ 商店', title: '展望台商店／咖啡', desc: '預計停留 30m' },  
          { time: '19:00–20:00', mode: '🍽️ 晚餐', title: '晚餐可考慮瀧見小路', desc: '預計停留 1h' },  
          { time: '20:00–21:00', mode: '🚇 地鐵', title: '返回 WAYFARER', desc: '休息' }  
        ]  
      },  
      {  
        day: 'DAY 5', date: '1/10', title: '勝尾寺 · Rinku Premium Outlets',  
        stay: '住宿：Rinku Oral North 1 Block 泉佐野 5980048 (Odysis)',  
        items: [  
          { time: '07:00–08:00', mode: '🏨 退房', title: 'WAYFARER 退房、寄放行李', desc: '先向飯店確認' },  
          { time: '08:00–09:30', mode: '🚇 地鐵＋公車', title: '前往勝尾寺', desc: '移動 1h30m' },  
          { time: '09:30–11:30', mode: '⛩️ 觀光', title: '勝尾寺 (參拜、達摩、拍照)', desc: '預計停留 2h' },  
          { time: '11:30–12:30', mode: '🍽️ 午餐', title: '午餐 (勝尾寺附近)', desc: '預計停留 1h' },  
          { time: '12:30–14:00', mode: '🚇 地鐵＋公車', title: '返回大阪市區', desc: '移動 1h30m' },  
          { time: '14:00–14:30', mode: '🏨 領行李', title: '回 WAYFARER 領行李', desc: '預計 30m' },  
          { time: '14:30–15:30', mode: '🚆 JR／南海', title: '前往 Rinku Town', desc: '移動 1h' },  
          { time: '15:30–19:30', mode: '🛍️ 購物', title: 'Rinku Premium Outlets 購物', desc: '預計停留 4h' },  
          { time: '19:30–20:00', mode: '🚶 步行', title: '前往 Odysis', desc: '辦理入住' }  
        ]  
      },  
      {  
        day: 'DAY 6', date: '1/11', title: '關西機場 → 高雄',  
        stay: '溫暖的家',  
        items: [  
          { time: '11:30–14:00', mode: '✈️ 航班', title: '關西機場 → 高雄 (IT285)', desc: '準備搭機返台，滿載而歸！' }  
        ]  
      }  
    ];  
  
    const STATIONERY_DEFAULT = [  
      'PATAP 自動翻頁書籤',  
      'uni-ball ZENTO Signature Model',  
      'MIDORI 360° 旋轉陶瓷裁紙刀',  
      'Orenz Nero 自動鉛筆',  
      'STICKYLE TSAMUNO 鑷子剪刀'  
    ];  
  
    // ====== 狀態管理與 localStorage ======  
    const DEFAULT_STATE = {  
      rate: 0.215,  
      expenses: [],  
      packing: [  
        { id: 1, text: '護照（效期6個月以上）', done: false },  
        { id: 2, text: 'Visit Japan Web QR Code', done: false },  
        { id: 3, text: '日圓現金 / 信用卡 / ICOCA', done: false },  
        { id: 4, text: '網卡 / eSIM / 行動電源', done: false },  
        { id: 5, text: '保暖衣物（1月大阪約5-10°C）', done: false },  
        { id: 6, text: '折疊購物袋 / 行李秤', done: false }  
      ],  
      stationeryChecked: {},  
      spots: [  
        { id: 's1', name: '天婦羅まきの-難波千日前店', tag: '美食', img: '' },  
        { id: 's2', name: 'Mok.Photo 自拍攝影', tag: '必拍', img: '' },  
        { id: 's3', name: '板前燒肉一光 千日前店', tag: '美食', img: '' },  
        { id: 's4', name: '大阪海遊館 & GLION MUSEUM', tag: '必拍', img: '' },  
        { id: 's5', name: 'JoJo 主題拉麵店 れいわ', tag: '美食', img: '' },  
        { id: 's6', name: '大阪城天守閣 & 梅田藍天大廈', tag: '必拍', img: '' },  
        { id: 's7', name: '勝尾寺 (達摩)', tag: '必拍', img: '' }  
      ]  
    };  
  
    let state = JSON.parse(localStorage.getItem('osaka_2026_state')) || DEFAULT_STATE;  
    function saveState() {  
      localStorage.setItem('osaka_2026_state', JSON.stringify(state));  
    }  
  
    // ====== 分頁切換 ======  
    function switchTab(tabId, btnEl) {  
      document.querySelectorAll('.tab-page').forEach(p => p.classList.remove('active'));  
      document.getElementById(tabId).classList.add('active');  
      document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));  
      btnEl.classList.add('active');  
      if (tabId === 'tab-summary') updateSummary();  
    }  
  
    function copyText(text) {  
      navigator.clipboard.writeText(text).then(() => alert('已複製地址：' + text));  
    }  
  
    // ====== 渲染每日行程 ======  
    let currentDayIndex = 0;  
    function renderDaySelector() {  
      const el = document.getElementById('day-selector');  
      el.innerHTML = ITINERARY.map((d, i) => `  
        <button class="day-pill ${i === currentDayIndex ? 'active' : ''}" onclick="selectDay(${i})">  
          ${d.day}<span>${d.date}</span>  
        </button>  
      `).join('');  
    }  
    function selectDay(idx) {  
      currentDayIndex = idx;  
      renderDaySelector();  
      renderItinerary();  
    }  
    function toggleStationery(idx, checked) {  
      state.stationeryChecked[idx] = checked;  
      saveState();  
    }  
    function renderItinerary() {  
      const d = ITINERARY[currentDayIndex];  
      document.getElementById('itinerary-title').textContent = `${d.day} (${d.date})｜${d.title}`;  
      document.getElementById('itinerary-stay').textContent = `🏨 ${d.stay}`;  
      document.getElementById('itinerary-timeline').innerHTML = d.items.map(item => `  
        <div class="tl-item">  
          <div class="tl-time">  
            <span>${item.time}</span>  
            <span class="badge badge-outline">${item.mode}</span>  
          </div>  
          <div class="tl-title">${item.title}</div>  
          <div class="tl-desc">${item.desc}</div>  
          ${item.hasStationery ? `  
            <div class="stationery-box">  
              <strong>📝 文具清單：</strong>  
              ${STATIONERY_DEFAULT.map((st, idx) => `  
                <label>  
                  <input type="checkbox" style="width:auto;" ${state.stationeryChecked[idx] ? 'checked' : ''} onchange="toggleStationery(${idx}, this.checked)" />  
                  <span>${idx+1}. ${st}</span>  
                </label>  
              `).join('')}  
            </div>  
          ` : ''}  
        </div>  
      `).join('');  
    }  
  
    // ====== 記帳與總支出 ======  
    function toggleCustomCat() {  
      const v = document.getElementById('exp-cat').value;  
      document.getElementById('exp-cat-custom').style.display = v === 'custom' ? 'block' : 'none';  
    }  
    function addExpense() {  
      const date = document.getElementById('exp-date').value;  
      let cat = document.getElementById('exp-cat').value;  
      if (cat === 'custom') cat = document.getElementById('exp-cat-custom').value.trim() || '其他';  
      const item = document.getElementById('exp-item').value.trim();  
      const amount = parseFloat(document.getElementById('exp-amount').value);  
      const currency = document.getElementById('exp-currency').value;  
      const payer = document.getElementById('exp-payer').value;  
      if (!item || isNaN(amount) || amount <= 0) return alert('請填寫項目與正確金額！');  
      state.expenses.unshift({ id: Date.now(), date, cat, item, amount, currency, payer });  
      saveState();  
      document.getElementById('exp-item').value = '';  
      document.getElementById('exp-amount').value = '';  
      renderExpenses();  
      updateSummary();  
    }  
    function delExpense(id) {  
      state.expenses = state.expenses.filter(e => e.id !== id);  
      saveState();  
      renderExpenses();  
      updateSummary();  
    }  
    function renderExpenses() {  
      document.getElementById('exp-count').textContent = `${state.expenses.length} 筆`;  
      const el = document.getElementById('expense-list');  
      if (!state.expenses.length) {  
        el.innerHTML = `<p style="font-size:0.85rem; color:#71717a; text-align:center; padding:12px;">尚未新增花費，上方表單可開始記帳！</p>`;  
        return;  
      }  
      el.innerHTML = state.expenses.map(e => `  
        <div class="list-item">  
          <div>  
            <div style="font-weight:700; font-size:0.9rem;">${e.item} <span class="badge badge-outline">${e.cat}</span></div>  
            <div style="font-size:0.75rem; color:#52525b;">${e.date} · ${e.payer}</div>  
          </div>  
          <div style="text-align:right; display:flex; align-items:center; gap:8px;">  
            <strong style="font-size:0.92rem;">${e.currency === 'JPY' ? '¥' : 'NT$'}${e.amount.toLocaleString()}</strong>  
            <button class="del-btn" onclick="delExpense(${[e.id](http://e.id)})">✕</button>  
          </div>  
        </div>  
      `).join('');  
    }  
    function updateSummary() {  
      const rate = parseFloat(document.getElementById('exchange-rate').value) || 0.215;  
      state.rate = rate;  
      saveState();  
      let totalTwd = 0;  
      const byPayer = { '旅伴 A': 0, '旅伴 B': 0, '待支付': 0 };  
      const byCat = {};  
      state.expenses.forEach(e => {  
        const twd = e.currency === 'JPY' ? e.amount * rate : e.amount;  
        totalTwd += twd;  
        byPayer[e.payer] = (byPayer[e.payer] || 0) + twd;  
        byCat[e.cat] = (byCat[e.cat] || 0) + twd;  
      });  
      document.getElementById('sum-total-twd').textContent = `NT$ ${Math.round(totalTwd).toLocaleString()}`;  
      document.getElementById('sum-per-person').textContent = `NT$ ${Math.round(totalTwd / 2).toLocaleString()}`;  
      document.getElementById('payer-breakdown').innerHTML = Object.entries(byPayer).map(([k, v]) =>  
        `<div style="display:flex; justify-content:space-between; padding:4px 0;"><span>${k}</span><strong>NT$ ${Math.round(v).toLocaleString()}</strong></div>`  
      ).join('');  
      const catEntries = Object.entries(byCat);  
      document.getElementById('category-breakdown').innerHTML = catEntries.length  
        ? catEntries.map(([k, v]) => `<div style="display:flex; justify-content:space-between; padding:5px 0; border-bottom:1px solid #e4e4e7;"><span>${k}</span><strong>NT$ ${Math.round(v).toLocaleString()}</strong></div>`).join('')  
        : `<p style="color:#71717a;">尚無分類統計資料</p>`;  
    }  
  
    // ====== 行李準備 ======  
    function addPacking() {  
      const txt = document.getElementById('pack-input').value.trim();  
      if (!txt) return;  
      state.packing.push({ id: Date.now(), text: txt, done: false });  
      document.getElementById('pack-input').value = '';  
      saveState();  
      renderPacking();  
    }  
    function togglePack(id) {  
      const item = state.packing.find(p => p.id === id);  
      if (item) item.done = !item.done;  
      saveState();  
      renderPacking();  
    }  
    function delPack(id) {  
      state.packing = state.packing.filter(p => p.id !== id);  
      saveState();  
      renderPacking();  
    }  
    function renderPacking() {  
      const doneCount = state.packing.filter(p => p.done).length;  
      document.getElementById('pack-progress').textContent = `${doneCount}/${state.packing.length}`;  
      document.getElementById('packing-list').innerHTML = state.packing.map(p => `  
        <div class="list-item ${p.done ? 'checked' : ''}">  
          <label style="display:flex; align-items:center; gap:8px; cursor:pointer; flex:1;">  
            <input type="checkbox" style="width:auto;" ${p.done ? 'checked' : ''} onchange="togglePack(${[p.id](http://p.id)})" />  
            <span>${p.text}</span>  
          </label>  
          <button class="del-btn" onclick="delPack(${[p.id](http://p.id)})">✕</button>  
        </div>  
      `).join('');  
    }  
  
    // ====== 打卡牆 ======  
    function addCustomSpot() {  
      const name = document.getElementById('spot-input').value.trim();  
      if (!name) return;  
      state.spots.unshift({ id: 's' + Date.now(), name, tag: '自訂', img: '' });  
      document.getElementById('spot-input').value = '';  
      saveState();  
      renderSpots();  
    }  
    function uploadSpotImg(spotId, input) {  
      const file = input.files[0];  
      if (!file) return;  
      const reader = new FileReader();  
      reader.onload = function(e) {  
        const img = new Image();  
        img.onload = function() {  
          const canvas = document.createElement('canvas');  
          const maxW = 600;  
          const scale = Math.min(1, maxW / img.width);  
          canvas.width = img.width * scale;  
          canvas.height = img.height * scale;  
          const ctx = canvas.getContext('2d');  
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);  
          const dataUrl = canvas.toDataURL('image/jpeg', 0.72);  
          const spot = state.spots.find(s => s.id === spotId);  
          if (spot) spot.img = dataUrl;  
          saveState();  
          renderSpots();  
        };  
        img.src = e.target.result;  
      };  
      reader.readAsDataURL(file);  
    }  
    function renderSpots() {  
      document.getElementById('spots-container').innerHTML = state.spots.map(s => `  
        <div class="spot-card">  
          <div class="spot-img-wrap">  
            ${s.img ? `<img src="${s.img}" alt="${s.name}" />` : `<span style="color:#71717a; font-size:0.85rem;">尚未上傳打卡照片</span>`}  
          </div>  
          <div class="spot-body">  
            <div>  
              <span class="badge badge-outline">${s.tag}</span>  
              <div style="font-weight:700; margin-top:4px; font-size:0.92rem;">${s.name}</div>  
            </div>  
            <label class="upload-label">  
              ${s.img ? '更換照片' : '上傳打卡'}  
              <input type="file" accept="image/*" style="display:none;" onchange="uploadSpotImg('${s.id}', this)" />  
            </label>  
          </div>  
        </div>  
      `).join('');  
    }  
  
    // ====== 旅伴共編同步 ======  
    function openSyncModal() { document.getElementById('sync-modal').classList.add('show'); }  
    function closeSyncModal() { document.getElementById('sync-modal').classList.remove('hide', 'show'); }  
    function exportSyncData() {  
      const code = JSON.stringify(state);  
      document.getElementById('sync-data-area').value = code;  
      navigator.clipboard.writeText(code).then(() => alert('已匯出並複製共編碼！可以直接傳給旅伴。'));  
    }  
    function importSyncData() {  
      try {  
        const parsed = JSON.parse(document.getElementById('sync-data-area').value.trim());  
        state = parsed;  
        saveState();  
        initAll();  
        closeSyncModal();  
        alert('同步成功！已更新為最新共編資料。');  
      } catch (e) {  
        alert('共編碼格式錯誤，請確認有完整複製。');  
      }  
    }  
  
    function initAll() {  
      document.getElementById('exchange-rate').value = state.rate || 0.215;  
      renderDaySelector();  
      renderItinerary();  
      renderExpenses();  
      renderPacking();  
      renderSpots();  
      updateSummary();  
    }  
    initAll();  
  </script>  
</body>  
</html>  
