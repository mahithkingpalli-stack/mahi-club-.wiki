Welcome to the mahi-club- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>91 CLUB - Official Game</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; -webkit-tap-highlight-color: transparent; }
    body { background-color: #1a1d29; color: #fff; display: flex; justify-content: center; min-height: 100vh; }
    .app-box { width: 100%; max-width: 480px; background: #222738; min-height: 100vh; position: relative; padding-bottom: 75px; box-shadow: 0 0 25px rgba(0,0,0,0.5); }

    /* Top Bar */
    .header-bar { background: #1a1d29; padding: 14px 16px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #2e364a; position: sticky; top: 0; z-index: 100; }
    .club-logo { font-size: 22px; font-weight: 900; color: #d4af37; cursor: pointer; letter-spacing: 1px; display: flex; align-items: center; gap: 6px; user-select: none; }
    .club-logo span { color: #ff3b30; }

    /* Wallet Card */
    .wallet-banner { margin: 14px 16px; background: linear-gradient(135deg, #d4af37, #aa7c11); border-radius: 16px; padding: 18px; color: #1c1500; box-shadow: 0 6px 18px rgba(212,175,55,0.25); }
    .wallet-sub { font-size: 12px; font-weight: 700; opacity: 0.9; }
    .wallet-amount { font-size: 28px; font-weight: 900; margin: 6px 0 12px; }
    .wallet-buttons { display: flex; gap: 10px; }
    .w-btn { flex: 1; padding: 8px; border: none; border-radius: 20px; font-weight: 800; font-size: 13px; cursor: pointer; }
    .btn-dep { background: #1c1500; color: #d4af37; }
    .btn-wit { background: rgba(255,255,255,0.9); color: #1c1500; }

    /* Win Go Tabs */
    .time-tabs { display: flex; margin: 0 16px 14px; background: #1a1d29; border-radius: 12px; padding: 4px; gap: 4px; }
    .t-tab { flex: 1; padding: 10px 4px; text-align: center; border-radius: 8px; font-size: 12px; font-weight: 700; color: #8a96a9; cursor: pointer; }
    .t-tab.active { background: #d4af37; color: #1c1500; }

    /* Game Stage */
    .game-arena { margin: 0 16px 16px; background: #2a3144; border-radius: 16px; padding: 16px; border: 1px solid #384259; }
    .info-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px dashed #3e4b66; padding-bottom: 12px; margin-bottom: 14px; }
    .period-title { font-size: 11px; color: #8a96a9; }
    .period-val { font-size: 16px; font-weight: 800; color: #fff; margin-top: 2px; }
    .clock-display { font-size: 26px; font-weight: 900; color: #d4af37; letter-spacing: 1px; }

    /* Prediction Preview */
    .live-prediction { background: #1a1d29; border: 1px dashed #d4af37; border-radius: 8px; padding: 10px 14px; margin-bottom: 14px; display: flex; justify-content: space-between; font-size: 13px; }

    /* Color Grid */
    .color-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 12px; }
    .btn-color { padding: 14px; border: none; border-radius: 10px; font-weight: 900; font-size: 14px; color: #fff; cursor: pointer; }
    .c-green { background: linear-gradient(180deg, #18b664, #0e8546); }
    .c-violet { background: linear-gradient(180deg, #9b51e0, #6c23b2); }
    .c-red { background: linear-gradient(180deg, #eb5757, #b82525); }

    /* Number Grid */
    .number-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 8px; margin-bottom: 14px; }
    .btn-num { aspect-ratio: 1; border-radius: 50%; border: none; font-size: 16px; font-weight: 900; color: #fff; cursor: pointer; display: flex; align-items: center; justify-content: center; }
    .n-0 { background: linear-gradient(135deg, #eb5757 50%, #9b51e0 50%); }
    .n-5 { background: linear-gradient(135deg, #18b664 50%, #9b51e0 50%); }
    .n-red { background: #eb5757; }
    .n-green { background: #18b664; }

    /* Big / Small */
    .bs-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 6px; }
    .btn-bs { padding: 12px; border: none; border-radius: 10px; font-size: 14px; font-weight: 900; cursor: pointer; }
    .btn-big { background: linear-gradient(180deg, #ff9f43, #ee5253); color: #fff; }
    .btn-small { background: linear-gradient(180deg, #54a0ff, #2e86de); color: #fff; }

    /* History Table */
    .history-box { margin: 0 16px 16px; background: #2a3144; border-radius: 16px; padding: 16px; border: 1px solid #384259; }
    .history-head { font-size: 14px; font-weight: 800; color: #d4af37; margin-bottom: 12px; }
    table { width: 100%; border-collapse: collapse; font-size: 12px; text-align: center; }
    th { color: #8a96a9; padding: 8px 4px; border-bottom: 1px solid #384259; font-weight: 700; }
    td { padding: 10px 4px; border-bottom: 1px solid #323a4f; }
    .num-ball { display: inline-flex; width: 22px; height: 22px; border-radius: 50%; align-items: center; justify-content: center; font-weight: 900; font-size: 11px; }

    /* Bottom Bar */
    .footer-nav { position: fixed; bottom: 0; width: 100%; max-width: 480px; height: 65px; background: #1a1d29; border-top: 1px solid #2e364a; display: flex; justify-content: space-around; align-items: center; z-index: 100; }
    .f-item { display: flex; flex-direction: column; align-items: center; color: #8a96a9; font-size: 11px; font-weight: 700; gap: 4px; cursor: pointer; }
    .f-item.active { color: #d4af37; }
    .f-item i { font-size: 18px; }

    /* Bet Sheet Modal */
    .modal-sheet { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); z-index: 999; align-items: flex-end; justify-content: center; }
    .modal-body { background: #222738; width: 100%; max-width: 480px; border-radius: 20px 20px 0 0; padding: 20px; color: #fff; }
    .chips-row { display: flex; gap: 8px; margin: 16px 0; }
    .chip { flex: 1; padding: 10px; background: #1a1d29; border: 1px solid #384259; border-radius: 8px; text-align: center; font-weight: 800; cursor: pointer; }
    .chip.active { border-color: #d4af37; background: #d4af37; color: #1c1500; }
    .btn-gold { width: 100%; padding: 14px; background: #d4af37; color: #1c1500; border: none; border-radius: 12px; font-weight: 900; font-size: 16px; cursor: pointer; }

    /* Withdrawal Modal */
    .input-field { width: 100%; padding: 12px; background: #1a1d29; border: 1px solid #384259; border-radius: 8px; color: #fff; margin: 8px 0 14px; font-size: 14px; }

    /* Admin Dashboard */
    .admin-dashboard-overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: #12151e; z-index: 10000; overflow-y: auto; padding: 20px; }
    .admin-card-section { background: #1c2130; border: 1px solid #2e364a; border-radius: 14px; padding: 16px; margin-bottom: 18px; }
    .admin-grid-opt { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 10px; }
    .adm-btn { padding: 12px; border: none; border-radius: 8px; font-weight: 800; font-size: 13px; color: #fff; cursor: pointer; }
  </style>
</head>
<body>

<div class="app-box">

  <!-- Header -->
  <div class="header-bar">
    <div class="club-logo" onclick="tapAdminControl()"><i class="fa-solid fa-crown"></i> 91 <span>CLUB</span></div>
    <div style="font-size: 12px; color: #d4af37; cursor:pointer;" onclick="openAdminPanel()"><i class="fa-solid fa-user-shield"></i> Admin Panel</div>
  </div>

  <!-- Wallet Header -->
  <div class="wallet-banner">
    <div class="wallet-sub">Available Balance</div>
    <div class="wallet-amount">₹<span id="balDisplay">1000.00</span></div>
    <div class="wallet-buttons">
      <button class="w-btn btn-dep" onclick="addDepositDemo()">Deposit</button>
      <button class="w-btn btn-wit" onclick="openWithdrawModal()">Withdraw</button>
    </div>
  </div>

  <!-- Win Go Tabs -->
  <div class="time-tabs">
    <div class="t-tab active" onclick="switchTimer(this, 30)">Win Go 30s</div>
    <div class="t-tab" onclick="switchTimer(this, 60)">Win Go 1Min</div>
    <div class="t-tab" onclick="switchTimer(this, 180)">Win Go 3Min</div>
    <div class="t-tab" onclick="switchTimer(this, 300)">Win Go 5Min</div>
  </div>

  <!-- Game Arena -->
  <div class="game-arena">
    <div class="info-header">
      <div>
        <div class="period-title">Period ID</div>
        <div class="period-val" id="periodId">20260819901</div>
      </div>
      <div style="text-align: right;">
        <div class="period-title">Time Remaining</div>
        <div class="clock-display" id="timeClock">00:30</div>
      </div>
    </div>

    <!-- Live Prediction Monitor -->
    <div class="live-prediction">
      <span style="color:#8a96a9;"><i class="fa-solid fa-eye" style="color:#d4af37;"></i> Next Planned Result:</span>
      <span id="previewText" style="font-weight:900; color:#d4af37;">Calculating...</span>
    </div>

    <!-- Color Buttons -->
    <div class="color-grid">
      <button class="btn-color c-green" onclick="openSheet('Green', 'color')">Green (x2)</button>
      <button class="btn-color c-violet" onclick="openSheet('Violet', 'color')">Violet (x4.5)</button>
      <button class="btn-color c-red" onclick="openSheet('Red', 'color')">Red (x2)</button>
    </div>

    <!-- Number Grid (0-9) -->
    <div class="number-grid">
      <button class="btn-num n-0" onclick="openSheet(0, 'number')">0</button>
      <button class="btn-num n-green" onclick="openSheet(1, 'number')">1</button>
      <button class="btn-num n-red" onclick="openSheet(2, 'number')">2</button>
      <button class="btn-num n-green" onclick="openSheet(3, 'number')">3</button>
      <button class="btn-num n-red" onclick="openSheet(4, 'number')">4</button>
      <button class="btn-num n-5" onclick="openSheet(5, 'number')">5</button>
      <button class="btn-num n-red" onclick="openSheet(6, 'number')">6</button>
      <button class="btn-num n-green" onclick="openSheet(7, 'number')">7</button>
      <button class="btn-num n-red" onclick="openSheet(8, 'number')">8</button>
      <button class="btn-num n-green" onclick="openSheet(9, 'number')">9</button>
    </div>

    <!-- Big / Small -->
    <div class="bs-row">
      <button class="btn-bs btn-big" onclick="openSheet('Big', 'size')">Big (5-9)</button>
      <button class="btn-bs btn-small" onclick="openSheet('Small', 'size')">Small (0-4)</button>
    </div>
  </div>

  <!-- History Record -->
  <div class="history-box">
    <div class="history-head"><i class="fa-solid fa-chart-line"></i> Game Records</div>
    <table>
      <thead>
        <tr>
          <th>Period</th>
          <th>Number</th>
          <th>Big/Small</th>
          <th>Color</th>
        </tr>
      </thead>
      <tbody id="historyRows"></tbody>
    </table>
  </div>

  <!-- Bottom Navigation -->
  <div class="footer-nav">
    <div class="f-item active"><i class="fa-solid fa-gamepad"></i> Game</div>
    <div class="f-item" onclick="alert('Activity bonus is active')"><i class="fa-solid fa-gift"></i> Activity</div>
    <div class="f-item" onclick="alert('Invite code: 91CLUB88')"><i class="fa-solid fa-share-nodes"></i> Promotion</div>
    <div class="f-item" onclick="alert('Profile UID: 9188201')"><i class="fa-solid fa-user"></i> Mine</div>
  </div>

</div>

<!-- Bet Sheet Modal -->
<div class="modal-sheet" id="betSheet">
  <div class="modal-body">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h3 id="sheetTitle" style="color:#d4af37;">Bet: Green</h3>
      <i class="fa-solid fa-xmark" style="font-size:22px; cursor:pointer;" onclick="closeSheet()"></i>
    </div>
    <div class="chips-row">
      <div class="chip active" onclick="pickChip(this, 10)">₹10</div>
      <div class="chip" onclick="pickChip(this, 50)">₹50</div>
      <div class="chip" onclick="pickChip(this, 100)">₹100</div>
      <div class="chip" onclick="pickChip(this, 500)">₹500</div>
    </div>
    <button class="btn-gold" onclick="submitBet()">Confirm (₹<span id="chipVal">10</span>)</button>
  </div>
</div>

<!-- Dummy Withdrawal Modal -->
<div class="modal-sheet" id="withdrawSheet">
  <div class="modal-body">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
      <h3 style="color:#d4af37;"><i class="fa-solid fa-wallet"></i> Mock Withdrawal</h3>
      <i class="fa-solid fa-xmark" style="font-size:22px; cursor:pointer;" onclick="closeWithdrawModal()"></i>
    </div>
    
    <label style="font-size:12px; color:#8a96a9;">Withdrawal Amount (₹)</label>
    <input type="number" id="mockWithdrawAmt" class="input-field" placeholder="Enter amount (Min ₹100)" min="100">

    <label style="font-size:12px; color:#8a96a9;">Mock Bank Account / UPI</label>
    <input type="text" id="mockAccountInput" class="input-field" placeholder="e.g. demo@upi / 1234567890">

    <button class="btn-gold" onclick="executeMockWithdrawal()">Confirm Withdrawal</button>
  </div>
</div>

<!-- Admin Dashboard -->
<div class="admin-dashboard-overlay" id="adminDashboard">
  <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1px solid #2e364a; padding-bottom:14px; margin-bottom:20px;">
    <div style="font-size:18px; font-weight:900; color:#d4af37;"><i class="fa-solid fa-sliders"></i> Master Admin</div>
    <button style="background:#eb5757; color:#fff; border:none; padding:8px 16px; border-radius:8px; font-weight:800; cursor:pointer;" onclick="closeAdminPanel()">Back</button>
  </div>

  <div class="admin-card-section" style="border-color:#d4af37;">
    <div style="font-size:14px; font-weight:800; color:#d4af37; margin-bottom:8px;">Next Planned Result</div>
    <div style="font-size:22px; font-weight:900; color:#d4af37;" id="adminCurrentPrediction">Loading...</div>
  </div>

  <div class="admin-card-section">
    <div style="font-size:14px; font-weight:800; color:#d4af37; margin-bottom:10px;">1. Force Color / Size</div>
    <div class="admin-grid-opt">
      <button class="adm-btn" style="background:#18b664;" onclick="fixOutcome('Green')">Green</button>
      <button class="adm-btn" style="background:#9b51e0;" onclick="fixOutcome('Violet')">Violet</button>
      <button class="adm-btn" style="background:#eb5757;" onclick="fixOutcome('Red')">Red</button>
      <button class="adm-btn" style="background:#ff9f43; color:#000;" onclick="fixOutcome('Big')">Big</button>
      <button class="adm-btn" style="background:#54a0ff;" onclick="fixOutcome('Small')">Small</button>
      <button class="adm-btn" style="background:#475569;" onclick="fixOutcome(null)">Auto</button>
    </div>
  </div>

  <div class="admin-card-section">
    <div style="font-size:14px; font-weight:800; color:#d4af37; margin-bottom:10px;">2. Force Exact Number</div>
    <div style="display:grid; grid-template-columns:repeat(5, 1fr); gap:6px;">
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(0)">0</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(1)">1</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(2)">2</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(3)">3</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(4)">4</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(5)">5</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(6)">6</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(7)">7</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(8)">8</button>
      <button class="adm-btn" style="background:#2a3144;" onclick="fixNumber(9)">9</button>
    </div>
  </div>
</div>

<script>
  let balance = 1000.00;
  let duration = 30;
  let timer = 30;
  let period = 20260819901;
  let activeBet = null;
  let activeType = null;
  let activeChip = 10;

  let adminOutcome = null;
  let adminNum = null;
  let nextRoll = null;

  let logoClicks = 0;
  let logoTimer = null;
  let timerInterval = null;

  const numData = {
    0: { color: 'Red/Violet', size: 'Small', css: 'n-0' },
    1: { color: 'Green', size: 'Small', css: 'n-green' },
    2: { color: 'Red', size: 'Small', css: 'n-red' },
    3: { color: 'Green', size: 'Small', css: 'n-green' },
    4: { color: 'Red', size: 'Small', css: 'n-red' },
    5: { color: 'Green/Violet', size: 'Big', css: 'n-5' },
    6: { color: 'Red', size: 'Big', css: 'n-red' },
    7: { color: 'Green', size: 'Big', css: 'n-green' },
    8: { color: 'Red', size: 'Big', css: 'n-red' },
    9: { color: 'Green', size: 'Big', css: 'n-green' }
  };

  function openWithdrawModal() {
    document.getElementById('withdrawSheet').style.display = 'flex';
  }

  function closeWithdrawModal() {
    document.getElementById('withdrawSheet').style.display = 'none';
  }

  function executeMockWithdrawal() {
    const amtInput = document.getElementById('mockWithdrawAmt');
    const accInput = document.getElementById('mockAccountInput');
    const amt = parseFloat(amtInput.value);

    if (isNaN(amt) || amt < 100) {
      alert("Minimum withdrawal is ₹100");
      return;
    }
    if (amt > balance) {
      alert("Insufficient Balance!");
      return;
    }
    if (!accInput.value.trim()) {
      alert("Please enter account details");
      return;
    }

    balance -= amt;
    document.getElementById('balDisplay').innerText = balance.toFixed(2);
    amtInput.value = '';
    accInput.value = '';
    closeWithdrawModal();
    alert(`Mock Withdrawal Request of ₹${amt} Processed Successfully!`);
  }

  function openAdminPanel() {
    document.getElementById('adminDashboard').style.display = 'block';
  }

  function closeAdminPanel() {
    document.getElementById('adminDashboard').style.display = 'none';
  }

  function tapAdminControl() {
    logoClicks++;
    clearTimeout(logoTimer);
    logoTimer = setTimeout(() => { logoClicks = 0; }, 1000);
    if (logoClicks >= 3) {
      openAdminPanel();
      logoClicks = 0;
    }
  }

  function switchTimer(el, sec) {
    document.querySelectorAll('.t-tab').forEach(t => t.classList.remove('active'));
    el.classList.add('active');
    duration = sec;
    timer = sec;
    updateClockDisplay();
  }

  function openSheet(val, type) {
    activeBet = val;
    activeType = type;
    document.getElementById('sheetTitle').innerText = `Bet on: ${val}`;
    document.getElementById('betSheet').style.display = 'flex';
  }

  function closeSheet() {
    document.getElementById('betSheet').style.display = 'none';
  }

  function pickChip(el, amt) {
    document.querySelectorAll('.chip').forEach(c => c.classList.remove('active'));
    el.classList.add('active');
    activeChip = amt;
    document.getElementById('chipVal').innerText = amt;
  }

  function submitBet() {
    if (activeChip > balance) return alert("Insufficient Balance!");
    balance -= activeChip;
    document.getElementById('balDisplay').innerText = balance.toFixed(2);
    closeSheet();
    alert(`₹${activeChip} bet placed on ${activeBet}!`);
  }

  function fixOutcome(val) {
    adminOutcome = val;
    adminNum = null;
    calculateNext();
    alert(val ? `Fixed outcome: ${val}` : 'Outcome reset to Random');
  }

  function fixNumber(n) {
    adminNum = n;
    adminOutcome = null;
    calculateNext();
    alert(`Fixed number: ${n}`);
  }

  function calculateNext() {
    if (adminNum !== null) {
      nextRoll = adminNum;
    } else if (adminOutcome === 'Green') {
      const arr = [1, 3, 7, 9];
      nextRoll = arr[Math.floor(Math.random() * arr.length)];
    } else if (adminOutcome === 'Red') {
      const arr = [2, 4, 6, 8];
      nextRoll = arr[Math.floor(Math.random() * arr.length)];
    } else if (adminOutcome === 'Violet') {
      const arr = [0, 5];
      nextRoll = arr[Math.floor(Math.random() * arr.length)];
    } else if (adminOutcome === 'Big') {
      const arr = [5, 6, 7, 8, 9];
      nextRoll = arr[Math.floor(Math.random() * arr.length)];
    } else if (adminOutcome === 'Small') {
      const arr = [0, 1, 2, 3, 4];
      nextRoll = arr[Math.floor(Math.random() * arr.length)];
    } else {
      nextRoll = Math.floor(Math.random() * 10);
    }
    const info = numData[nextRoll];
    const previewString = `Number ${nextRoll} ➔ ${info.color} | ${info.size}`;
    
    const pElem = document.getElementById('previewText');
    const aElem = document.getElementById('adminCurrentPrediction');
    if (pElem) pElem.innerText = previewString;
    if (aElem) aElem.innerText = previewString;
  }

  function addDepositDemo() {
    balance += 500;
    document.getElementById('balDisplay').innerText = balance.toFixed(2);
    alert('₹500 added to demo wallet!');
  }

  function updateClockDisplay() {
    let s = timer < 10 ? '0' + timer : timer;
    const clk = document.getElementById('timeClock');
    if (clk) clk.innerText = `00:${s}`;
  }

  function runGameEngine() {
    if (timer > 0) {
      timer--;
      updateClockDisplay();
    } else {
      let winNumber = nextRoll !== null ? nextRoll : Math.floor(Math.random() * 10);
      let outcome = numData[winNumber];

      if (activeBet !== null) {
        let win = false;
        if (activeType === 'color' && outcome.color.includes(activeBet)) win = true;
        if (activeType === 'size' && activeBet === outcome.size) win = true;
        if (activeType === 'number' && parseInt(activeBet) === winNumber) win = true;

        if (win) {
          balance += (activeChip * 2);
          alert(`🎉 WINNER! Number: ${winNumber} (${outcome.color})`);
        }
        activeBet = null;
        activeType = null;
        document.getElementById('balDisplay').innerText = balance.toFixed(2);
      }

      let table = document.getElementById('historyRows');
      if (table) {
        let row = document.createElement('tr');
        row.innerHTML = `
          <td>${period}</td>
          <td><span class="num-ball ${outcome.css}">${winNumber}</span></td>
          <td style="font-weight:800; color:${outcome.size === 'Big' ? '#ff9f43' : '#54a0ff'}">${outcome.size}</td>
          <td>${outcome.color}</td>
        `;
        table.prepend(row);
        if (table.children.length > 8) table.removeChild(table.lastChild);
      }

      period++;
      const pIdElem = document.getElementById('periodId');
      if (pIdElem) pIdElem.innerText = period;

      adminOutcome = null;
      adminNum = null;
      calculateNext();
      timer = duration;
      updateClockDisplay();
    }
  }

  window.addEventListener('DOMContentLoaded', () => {
    calculateNext();
    updateClockDisplay();

    // Populate initial dummy records
    const hist = document.getElementById('historyRows');
    if (hist && hist.children.length === 0) {
      for(let i=0; i<4; i++) {
        let rnd = Math.floor(Math.random()*10);
        let inf = numData[rnd];
        let row = document.createElement('tr');
        row.innerHTML = `
          <td>${period-4+i}</td>
          <td><span class="num-ball ${inf.css}">${rnd}</span></td>
          <td style="font-weight:800; color:${inf.size === 'Big' ? '#ff9f43' : '#54a0ff'}">${inf.size}</td>
          <td>${inf.color}</td>
        `;
        hist.prepend(row);
      }
    }

    if (timerInterval) clearInterval(timerInterval);
    timerInterval = setInterval(runGameEngine, 1000);
  });
</script>

</body>
</html>
![alt](url)