<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Mantra & Chimma Inventory (v10)</title>
<style>
  :root {
    --bg: #0f172a;
    --card: #ffffff;
    --ink: #0f172a;
    --muted: #64748b;
    --line: #e2e8f0;
    --brand: #0f766e;
    --danger: #e11d48;
    --warn: #d97706;
    --ok: #059669;
    --over: #7c3aed;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-size: 14px;
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans Thai", sans-serif;
    background: #f1f5f9;
    color: var(--ink);
  }
  header {
    background: var(--bg);
    color: #fff;
    padding: 14px 20px;
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    align-items: center;
    justify-content: space-between;
  }
  .brand-head { display: flex; gap: 12px; align-items: center; }
  .logo {
    width: 36px; height: 36px; border-radius: 9px;
    background: var(--brand); display: grid; place-items: center; font-weight: 700; font-size: 13px;
  }
  .toolbar { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
  button, select, input {
    font: inherit; font-size: 14px; padding: 7px 11px; border-radius: 7px; border: 1px solid var(--line);
  }
  button { cursor: pointer; background: #1e293b; color: #fff; border-color: #334155; }
  button.active { background: var(--brand); border-color: var(--brand); }
  button.primary { background: var(--ink); border-color: var(--ink); }
  button.danger { background: var(--danger); border-color: var(--danger); }
  button.ok { background: var(--ok); border-color: var(--ok); }
  .container { max-width: 1440px; margin: 20px auto; padding: 0 16px 40px; }
  .kpis { display: grid; grid-template-columns: repeat(4, minmax(180px, 1fr)); gap: 12px; margin-bottom: 16px; }
  .kpi {
    background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 14px 16px;
    border-top: 4px solid var(--muted);
  }
  .kpi.crit { border-top-color: var(--danger); }
  .kpi.rop { border-top-color: var(--warn); }
  .kpi.ok { border-top-color: var(--ok); }
  .kpi.over { border-top-color: var(--over); }
  .kpi .num { font-size: 26px; font-weight: 700; margin: 2px 0; line-height: 1.15; }
  .kpi { cursor: pointer; transition: transform 0.12s ease, box-shadow 0.12s ease; user-select: none; }
  .kpi:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(15,23,42,0.08); }
  .kpi.active-status { outline: 2px solid var(--ink); box-shadow: 0 8px 20px rgba(15,23,42,0.12); }
  .panel {
    background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 16px; margin-bottom: 16px;
  }
  .panel-head {
    display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-bottom:12px;
  }
  .cap-switch { display:inline-flex; gap:6px; align-items:center; background:#f8fafc; padding:4px; border-radius:10px; border:1px solid var(--line); }
  .cap-switch button { background:transparent; color:var(--ink); border:none; padding:6px 10px; }
  .cap-switch button.active { background:var(--brand); color:#fff; }
  .row-grid { display: grid; grid-template-columns: minmax(150px, 0.9fr) minmax(220px, 1.45fr) minmax(110px, 0.75fr) minmax(160px, 1fr) auto; gap: 10px; align-items: end; }
  .row-grid > div { min-width: 0; }
  select { max-width: 100%; text-overflow: ellipsis; }
  #itemSelect { font-size: 14px; padding: 6px 9px; }
  #itemSelect optgroup { font-size: 12.5px; font-weight: 700; color: #334155; }
  #itemSelect option { font-size: 13px; padding: 3px 5px; }
  .preview-grid {
    display: grid; grid-template-columns: repeat(6, minmax(130px, 1fr)); gap: 10px;
    margin-top: 12px; background: #f8fafc; border: 1px solid var(--line); border-radius: 10px; padding: 12px;
  }
  .box-label { font-size: 12.5px; color: var(--muted); }
  .box-val { font-size: 14px; font-weight: 700; margin-top: 2px; word-break: break-word; }
  .badge { display: inline-block; padding: 3px 8px; border-radius: 999px; font-size: 12px; font-weight: 600; }
  .b-ok { background: #dcfce7; color: #166534; }
  .b-warn { background: #fef3c7; color: #92400e; }
  .b-crit { background: #ffe4e6; color: #9f1239; }
  .b-over { background: #ede9fe; color: #5b21b6; }
  .b-none { background: #e2e8f0; color: #475569; }
  table { width: 100%; border-collapse: collapse; font-size: 13.5px; }
  th, td { padding: 6px 8px; border-bottom: 1px solid var(--line); text-align: left; vertical-align: middle; }
  th { background: #f8fafc; position: sticky; top: 0; font-size: 13px; }
  .table-wrap { max-height: 540px; overflow: auto; border: 1px solid var(--line); border-radius: 10px; }
  .filters { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; align-items:center; }
  .mini-input { width: 84px; padding: 4px 6px; font-size: 12px; }


  button.sm { padding: 4px 8px; font-size: 12px; border-radius: 6px; }
  .modal-backdrop {
    position: fixed; inset: 0; background: rgba(15,23,42,0.55);
    display: none; align-items: center; justify-content: center; z-index: 999; padding: 16px;
  }
  .modal-backdrop.open { display: flex; }
  .modal {
    background: #fff; border-radius: 12px; border: 1px solid var(--line);
    width: 100%; max-width: 680px; padding: 20px; box-shadow: 0 20px 50px rgba(0,0,0,0.25);
  }
  .modal-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; margin-top: 12px; }
  .modal-grid .full { grid-column: 1 / -1; }
  .modal-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 16px; }


  .nav-tabs { display: flex; gap: 8px; margin-bottom: 16px; border-bottom: 1px solid var(--line); padding-bottom: 10px; }
  .nav-tabs button { background: #fff; color: var(--ink); border: 1px solid var(--line); padding: 8px 16px; border-radius: 8px; font-weight: 600; }
  .nav-tabs button.active { background: var(--ink); color: #fff; border-color: var(--ink); }
  .tab-badge { display: inline-block; margin-left: 6px; padding: 1px 7px; border-radius: 999px; font-size: 11.5px; background: #e2e8f0; color: #334155; }
  .nav-tabs button.active .tab-badge { background: rgba(255,255,255,0.22); color: #fff; }
  .tx-summary-banner {
    display: none; margin-top: 12px; padding: 12px 14px; border-radius: 10px;
    background: #ecfdf5; border: 1px solid #a7f3d0; color: #065f46; font-size: 13.5px;
  }
  .tx-summary-banner.issue { background: #fff1f2; border-color: #fecdd3; color: #9f1239; }
  .tx-summary-banner.show { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 8px; }

  @media (max-width: 1100px) {
    .row-grid { grid-template-columns: 1fr 1fr; }
    .row-grid > div:nth-child(1), .row-grid > div:nth-child(2) { grid-column: 1 / -1; }
    .preview-grid { grid-template-columns: repeat(2, minmax(140px, 1fr)); }
  }
</style>
</head>
<body>
<header>
  <div class="brand-head">
    <div class="logo">MC</div>
    <div>
      <div style="font-size:14.5px;font-weight:700;">Mantra &amp; Chimma Inventory</div>
      <div id="subtitle" style="font-size:11.5px;color:#cbd5e1;">รวม 2 แบรนด์ (Chimma 69 • Mantra 56 = 125 รายการ) • สลับเกณฑ์ DS / Max Stock</div>
    </div>
  </div>
  <div class="toolbar">
    <button id="btnAll" class="active" onclick="setBrand('all')">ทั้งหมด (125)</button>
    <button id="btnChimma" onclick="setBrand('freeze')">Chimma (69)</button>
    <button id="btnMantra" onclick="setBrand('mantra')">Mantra (56)</button>
    <button onclick="exportJSON()">Export JSON</button>
    <button onclick="exportCSV()">Export CSV</button>
    <button class="ok" onclick="openAddModal()">+ เพิ่มสินค้า</button>
    <button class="danger" onclick="resetSeed()">รีเซ็ตเริ่มต้น</button>
  </div>
</header>

<div class="container">
  <div class="nav-tabs">
    <button id="tabBtnInv" class="active" onclick="switchTab('inventory')">คลังสินค้า &amp; ทำรายการ</button>
    <button id="tabBtnLog" onclick="switchTab('log')">ประวัติการรับ-เบิก (Log) <span id="logCountBadge" class="tab-badge">0</span></button>
  </div>
  <div id="tabInventory">
  <div class="kpis">
    <div id="kpiCardCrit" class="kpi crit" role="button" tabindex="0" title="คลิกเพื่อกรองเฉพาะรายการขาดสต็อก / ใกล้หมด" onclick="filterByKpiStatus('crit')" onkeydown="if(event.key==='Enter'||event.key===' ')filterByKpiStatus('crit')"><div class="box-label">ขาดสต็อก / ใกล้หมด</div><div id="kpiCrit" class="num">0</div><div class="box-label">คงเหลือ ≤ Safety Stock หรือ 0 • คลิกดู</div></div>
    <div id="kpiCardRop" class="kpi rop" role="button" tabindex="0" title="คลิกเพื่อกรองเฉพาะรายการถึงจุดสั่งซื้อ (ROP)" onclick="filterByKpiStatus('rop')" onkeydown="if(event.key==='Enter'||event.key===' ')filterByKpiStatus('rop')"><div class="box-label">ถึงจุดสั่งซื้อ (ROP)</div><div id="kpiRop" class="num">0</div><div class="box-label">ควรเปิดใบสั่งซื้อเติม (PO) • คลิกดู</div></div>
    <div id="kpiCardOk" class="kpi ok" role="button" tabindex="0" title="คลิกเพื่อกรองเฉพาะรายการสต็อกปกติ" onclick="filterByKpiStatus('ok')" onkeydown="if(event.key==='Enter'||event.key===' ')filterByKpiStatus('ok')"><div class="box-label">สต็อกปกติ</div><div id="kpiOk" class="num">0</div><div class="box-label">อยู่ในช่วงสมดุลพร้อมใช้งาน • คลิกดู</div></div>
    <div id="kpiCardOver" class="kpi over" role="button" tabindex="0" title="คลิกเพื่อกรองเฉพาะรายการล้นสต็อก / เกินเกณฑ์" onclick="filterByKpiStatus('over')" onkeydown="if(event.key==='Enter'||event.key===' ')filterByKpiStatus('over')"><div class="box-label">ล้นสต็อก / เกินเกณฑ์</div><div id="kpiOver" class="num">0</div><div id="kpiOverSub" class="box-label">เกินเกณฑ์ DS Threshold • คลิกดู</div></div>
  </div>

  <div class="panel">
    <div class="panel-head">
      <div>
        <div style="font-size:14.5px;font-weight:700;">ทำรายการเบิกออก / รับเข้า &amp; ตรวจเพดานการสั่งซื้อ (Dry-Run Preview)</div>
        <div style="font-size:12px;color:var(--muted);">คำนวณจาก <b>คงเหลือจริง + ยอดที่จะสั่ง/รับเข้า</b> เทียบกับเกณฑ์ที่เลือก</div>
      </div>
      <div style="display:flex;flex-wrap:wrap;gap:8px;align-items:center;">
        <div class="cap-switch" title="เลือกเกณฑ์เพดาน">
          <span style="font-size:12px;color:var(--muted);padding-left:6px;">เกณฑ์:</span>
          <button id="capDs" class="active" onclick="setCapMode('ds')">DS Threshold</button>
          <button id="capMax" onclick="setCapMode('max')">Max Stock</button>
        </div>
        <button id="modeIssue" class="danger" onclick="setMode('issue')">เบิกออก (ISSUE)</button>
        <button id="modeReceive" class="ok" onclick="setMode('receive')">รับเข้า / สั่งซื้อ (RECEIVE)</button>
      </div>
    </div>

    <div class="row-grid">
      <div>
        <div class="box-label">กลุ่มสินค้า (Category)</div>
        <select id="txCategoryFilter" style="width:100%;" onchange="onTxCategoryChange()"></select>
      </div>
      <div>
        <div class="box-label">เลือกสินค้า (ตามแบรนด์และกลุ่ม)</div>
        <select id="itemSelect" style="width:100%;" onchange="syncPoFromItem(); renderPreview();"></select>
      </div>
      <div>
        <div class="box-label">จำนวนที่สั่ง / รับเข้า</div>
        <input id="qtyInput" type="number" min="0" step="any" value="50" style="width:100%;" oninput="renderPreview()" />
      </div>
      <div>
        <div class="box-label">เลขที่ใบเบิก / PO / หมายเหตุ</div>
        <input id="refInput" type="text" placeholder="เช่น PO-2026-088 หรือ ISS-014" style="width:100%;" />
      </div>
      <button class="primary" onclick="applyTx()">ยืนยันทำรายการ</button>
    </div>

    <div class="preview-grid">
      <div><div class="box-label">สต็อกก่อนทำรายการ</div><div id="pvBefore" class="box-val">-</div></div>
      <div><div class="box-label">ผลต่าง (Delta)</div><div id="pvDelta" class="box-val">-</div></div>
      <div><div class="box-label">ยอดรวมหลังทำรายการ</div><div id="pvAfter" class="box-val">-</div></div>
      <div><div id="pvCapLabel" class="box-label">เพดาน (DS Threshold)</div><div id="pvCap" class="box-val">-</div></div>
      <div><div class="box-label">สั่งได้ไหม</div><div id="pvCanOrder" class="box-val">-</div></div>
      <div><div class="box-label">เกินเท่าไร / เหลือรับได้อีก</div><div id="pvExcess" class="box-val">-</div></div>
    </div>
    <div id="txSummaryBanner" class="tx-summary-banner"></div>
  </div>

  <div class="panel">
    <div class="panel-head" style="margin-bottom:8px;">
      <div style="font-size:14.5px;font-weight:700;">ตาราง Master Inventory</div>
      <button class="ok sm" onclick="openAddModal()">+ เพิ่มสินค้าใหม่</button>
    </div>
    <div class="filters">
      <input id="searchInput" type="text" placeholder="ค้นหา RM ID, ชื่อสินค้า, แบรนด์, กลุ่ม" oninput="renderTable()" />
      <select id="categoryFilter" onchange="renderTable()"></select>
      <select id="statusFilter" onchange="renderTable()">
        <option value="all">ทุกสถานะ</option>
        <option value="crit">ขาดสต็อก / ใกล้หมด</option>
        <option value="rop">ถึงจุดสั่งซื้อ (ROP)</option>
        <option value="ok">สต็อกปกติ</option>
        <option value="over">ล้นสต็อก / เกินเกณฑ์</option>
        <option value="none">ไม่มีแผนใช้</option>
      </select>
    </div>
    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>แบรนด์</th>
            <th>RM ID</th>
            <th>กลุ่มสินค้า</th>
            <th>รายการสินค้า</th>
            <th>หน่วย</th>
            <th>SS</th>
            <th>ROP</th>
            <th>Max Stock</th>
            <th>เกณฑ์ DS</th>
            <th>คงเหลือจริง</th>
            <th>สั่งได้ไหม / เกินเท่าไร</th>
            <th>สถานะ</th>
            <th>จัดการ</th>
          </tr>
        </thead>
        <tbody id="tableBody"></tbody>
      </table>
    </div>
  </div>
  </div> <!-- /#tabInventory -->

  <div id="tabLog" style="display:none;">
    <div class="panel">
      <div class="panel-head" style="margin-bottom:8px;">
        <div>
          <div style="font-size:14.5px;font-weight:700;">ประวัติการรับเข้า - เบิกออก (Transaction Log)</div>
          <div style="font-size:12px;color:var(--muted);">บันทึกอัตโนมัติในเบราว์เซอร์ (localStorage) พร้อมเลขที่เอกสาร เวลา และยอดคงเหลือหลังทำรายการ</div>
        </div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;">
          <button onclick="exportLogCSV()">Export Log CSV</button>
          <button class="danger sm" onclick="clearLogs()">ล้างประวัติ</button>
        </div>
      </div>
      <div class="filters">
        <input id="logSearchInput" type="text" placeholder="ค้นหา เลขที่เอกสาร, RM ID, ชื่อสินค้า" oninput="renderLogTable()" />
        <select id="logTypeFilter" onchange="renderLogTable()">
          <option value="all">ทุกประเภทรายการ</option>
          <option value="receive">รับเข้า (RECEIVE)</option>
          <option value="issue">เบิกออก (ISSUE)</option>
        </select>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>วัน-เวลา</th>
              <th>ประเภท</th>
              <th>เลขที่เอกสาร / หมายเหตุ</th>
              <th>แบรนด์</th>
              <th>RM ID</th>
              <th>รายการสินค้า</th>
              <th>ก่อนทำรายการ</th>
              <th>จำนวน (Delta)</th>
              <th>คงเหลือหลังทำรายการ</th>
            </tr>
          </thead>
          <tbody id="logTableBody"></tbody>
        </table>
      </div>
    </div>
  </div> <!-- /#tabLog -->
</div>

<script>
const STORAGE_KEY = "mantra_chimma_inventory_v3_crud";
const LOG_STORAGE_KEY = "mantra_chimma_tx_logs_v10";
const SEED_DATA = [{"uid": "freeze:RM-MG", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-MG", "name": "มะม่วงอบแห้ง Low Sugar", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 6450.0, "avgDaily": 21.5, "leadTime": 2.0, "eoq": 200.0, "ss": 11.0, "rop": 54.0, "maxStock": 211.0, "maxDays": 46.0, "dsThresh": 380.0, "stock": 200.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "freeze:RM-CN", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CN", "name": "มะพร้าวอบกรอบ", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 20.0, "eoq": 100.0, "ss": 17.0, "rop": 84.0, "maxStock": 117.0, "maxDays": 46.0, "dsThresh": 211.0, "stock": 151.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "freeze:RM-MS", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-MS", "name": "ข้าวเหนียวมะม่วง (เอาแบบต้ม ฆ่าเชื้อ และ อบ)", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 870.0, "avgDaily": 2.9, "leadTime": 15.0, "eoq": 0.0, "ss": 11.0, "rop": 55.0, "maxStock": 55.0, "maxDays": 46.0, "dsThresh": 99.0, "stock": 99.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "freeze:RM-DS", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-DS", "name": "ข้าวเหนียวทุเรียน (เอาแบบต้ม ฆ่าเชื้อ และ อบ)", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 860.0, "avgDaily": 2.8667, "leadTime": 15.0, "eoq": 0.0, "ss": 11.0, "rop": 54.0, "maxStock": 54.0, "maxDays": 46.0, "dsThresh": 98.0, "stock": 81.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "freeze:RM-MT", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-MT", "name": "มังคุด ( แบบลูก )", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 20.0, "avgDaily": 0.0667, "leadTime": 15.0, "eoq": 20.0, "ss": 1.0, "rop": 2.0, "maxStock": 21.0, "maxDays": 46.0, "dsThresh": 38.0, "stock": 0.0, "orderQty": 20.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-CM", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CM", "name": "คุกกี้มะม่วงเม็ดมะม่วงหิมพานต์", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 520.0, "avgDaily": 1.7333, "leadTime": 15.0, "eoq": 20.0, "ss": 7.0, "rop": 33.0, "maxStock": 33.0, "maxDays": 46.0, "dsThresh": 60.0, "stock": 0.0, "orderQty": 59.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-CD", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CD", "name": "คุกกี้ทุเรียนเม็ดมะม่วงหิมพานต์", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 520.0, "avgDaily": 1.7333, "leadTime": 15.0, "eoq": 20.0, "ss": 7.0, "rop": 33.0, "maxStock": 33.0, "maxDays": 46.0, "dsThresh": 60.0, "stock": 0.0, "orderQty": 59.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-DR", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-DR", "name": "ทุเรียนหมอนทอง เกรดA", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 3245.0, "avgDaily": 10.8167, "leadTime": 7.0, "eoq": 50.0, "ss": 19.0, "rop": 95.0, "maxStock": 95.0, "maxDays": 46.0, "dsThresh": 171.0, "stock": 150.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "freeze:RM-DC", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-DC", "name": "ทุเรียน Cube บล็อคC", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 1.74, "avgDaily": 0.0058, "leadTime": 15.0, "eoq": 5.0, "ss": 1.0, "rop": 2.0, "maxStock": 6.0, "maxDays": 46.0, "dsThresh": 11.0, "stock": 0.0, "orderQty": 5.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-IC", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IC", "name": "ไอศกรีม มะพร้าว Freeze Dried Ice-Cream Coconut [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.525, "avgDaily": 0.0018, "leadTime": 7.0, "eoq": 5.0, "ss": 1.0, "rop": 2.0, "maxStock": 6.0, "maxDays": 46.0, "dsThresh": 11.0, "stock": 0.0, "orderQty": 5.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-IP", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IP", "name": "ไอศกรีม สัปปะรด Freeze Dried Ice-Cream Pineapple [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.675, "avgDaily": 0.0023, "leadTime": 7.0, "eoq": 5.0, "ss": 1.0, "rop": 2.0, "maxStock": 6.0, "maxDays": 46.0, "dsThresh": 11.0, "stock": 0.0, "orderQty": 5.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-IM", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IM", "name": "ไอศกรีม มะม่วงเสาวรส Freeze Dried Ice-Cream Passion Fruit with Mango [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.84, "avgDaily": 0.0028, "leadTime": 7.0, "eoq": 5.0, "ss": 1.0, "rop": 2.0, "maxStock": 6.0, "maxDays": 46.0, "dsThresh": 11.0, "stock": 0.0, "orderQty": 5.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-IT", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IT", "name": "ไอศกรีม ชาไทย Freeze Dried Ice-Cream Thai Tea [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 5.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-IO", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IO", "name": "ไอศกรีม โกโก้ Freeze Dried Ice-Cream Cocoa [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 5.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-IF", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IF", "name": "ไอศกรีม กาแฟ Freeze Dried Ice-Cream Coffee [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 5.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-IK", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IK", "name": "ไอศกรีม กะทิ วูฟเฟีย - ไข่ผำ Freeze Dried Ice-Cream Wolffia [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 20.0, "avgDaily": 0.0667, "leadTime": 7.0, "eoq": 5.0, "ss": 1.0, "rop": 2.0, "maxStock": 6.0, "maxDays": 46.0, "dsThresh": 11.0, "stock": 0.0, "orderQty": 5.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-IS", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IS", "name": "ไอศกรีม สตรอว์เบอร์รี Freeze Dried Ice-Cream Strawberry [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 5.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-IW", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IW", "name": "ไอศกรีม แตงโม Freeze Dried Ice-Cream Watermelon [บรรจุถุงละ 1 Kg.]", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 5.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-SCM", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-SCM", "name": "สติ๊กเกอร์วงกลม 5x5 ผงกะทิ", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ดวง", "demandYear": 280000.0, "avgDaily": 933.3333, "leadTime": 20.0, "eoq": 30000.0, "ss": 3734.0, "rop": 22401.0, "maxStock": 33734.0, "maxDays": 180.0, "dsThresh": 62408.0, "stock": 0.0, "orderQty": 41068.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-SDR", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-SDR", "name": "สติ๊กเกอร์วงกลม 5x5 ผงทุเรียน", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ดวง", "demandYear": 20000.0, "avgDaily": 66.6667, "leadTime": 20.0, "eoq": 10000.0, "ss": 267.0, "rop": 1601.0, "maxStock": 10267.0, "maxDays": 180.0, "dsThresh": 18994.0, "stock": 0.0, "orderQty": 10000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-SSP", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-SSP", "name": "สติ๊กเกอร์ป้ายโปรโมชั่น ขนาด 11 x 10 Cm. Special Price", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ดวง", "demandYear": 3800.0, "avgDaily": 12.6667, "leadTime": 7.0, "eoq": 100.0, "ss": 18.0, "rop": 107.0, "maxStock": 118.0, "maxDays": 180.0, "dsThresh": 219.0, "stock": 0.0, "orderQty": 196.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-S31", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-S31", "name": "สติ๊กเกอร์ป้ายโปรโมชั่น ขนาด 11 x 10 Cm. 3 แถม 1", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ดวง", "demandYear": 13700.0, "avgDaily": 45.6667, "leadTime": 7.0, "eoq": 100.0, "ss": 64.0, "rop": 384.0, "maxStock": 384.0, "maxDays": 180.0, "dsThresh": 711.0, "stock": 0.0, "orderQty": 704.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-S41", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-S41", "name": "สติ๊กเกอร์ป้ายโปรโมชั่น ขนาด 11 x 10 Cm. 4 แถม 1", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ดวง", "demandYear": 800.0, "avgDaily": 2.6667, "leadTime": 7.0, "eoq": 100.0, "ss": 4.0, "rop": 23.0, "maxStock": 104.0, "maxDays": 180.0, "dsThresh": 193.0, "stock": 0.0, "orderQty": 100.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-CNM", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CNM", "name": "ผงกะทิ [บรรจุกระสอบละ 25 Kg.]", "category": "ผงวัตถุดิบ/ส่วนผสมหลัก", "unit": "kg", "demandYear": 5500.0, "avgDaily": 18.3333, "leadTime": 7.0, "eoq": 250.0, "ss": 26.0, "rop": 155.0, "maxStock": 276.0, "maxDays": 30.0, "dsThresh": 359.0, "stock": 0.0, "orderQty": 284.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-DRD", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-DRD", "name": "ผงทุเรียน", "category": "ผงวัตถุดิบ/ส่วนผสมหลัก", "unit": "kg", "demandYear": 220.0, "avgDaily": 0.7333, "leadTime": 7.0, "eoq": 60.0, "ss": 2.0, "rop": 8.0, "maxStock": 62.0, "maxDays": 30.0, "dsThresh": 81.0, "stock": 0.0, "orderQty": 60.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-SG2", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-SG2", "name": "Silica gel white 2 g (4000Pos/ลัง)", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "Pos", "demandYear": 260000.0, "avgDaily": 866.6667, "leadTime": 7.0, "eoq": 12000.0, "ss": 1214.0, "rop": 7281.0, "maxStock": 13214.0, "maxDays": 180.0, "dsThresh": 24446.0, "stock": 0.0, "orderQty": 13348.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-SG5", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-SG5", "name": "Silica gel white 5 g (2500 Pos/ลัง)", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "Pos", "demandYear": 110000.0, "avgDaily": 366.6667, "leadTime": 7.0, "eoq": 7500.0, "ss": 514.0, "rop": 3081.0, "maxStock": 8014.0, "maxDays": 180.0, "dsThresh": 14826.0, "stock": 0.0, "orderQty": 7500.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-J2Z", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-J2Z", "name": "กระปุก 2 ออนซ์ ฝาปิดในตัว ( ใส่ผงกะทิ+ดิปทุเรียน ) ( ปิดง่าย ) ขนาด ก 5.5 x ย 4.3 x ส 3 Cm. (ลังละ 1000ชิ้น)", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ชิ้น", "demandYear": 333000.0, "avgDaily": 1110.0, "leadTime": 7.0, "eoq": 20000.0, "ss": 2331.0, "rop": 10101.0, "maxStock": 22331.0, "maxDays": 240.0, "dsThresh": 41313.0, "stock": 0.0, "orderQty": 20000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PMS60", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PMS60", "name": "ซองตั้ง ติดซิป พิมพ์ลายข้าวเหนียวมะม่วง 60 กรัม ขนาดซอง 180mm x 240 mm ก้นลึก 50 mm กางออก 100mm สเปค PET12/ALU7/LLDPE100", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 21900.0, "avgDaily": 73.0, "leadTime": 25.0, "eoq": 3000.0, "ss": 548.0, "rop": 2373.0, "maxStock": 3548.0, "maxDays": 240.0, "dsThresh": 6564.0, "stock": 0.0, "orderQty": 4198.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PDS60", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PDS60", "name": "ซองตั้ง ติดซิป ซองตั้งติดซิปพิมพ์ลายข้าวเหนียวมะม่วง 60 กรัม ขนาดซอง 180mm x 240 mm ก้นลึก 50 mm กางออก 100mm สเปค", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 28530.0, "avgDaily": 95.1, "leadTime": 25.0, "eoq": 3000.0, "ss": 714.0, "rop": 3092.0, "maxStock": 3714.0, "maxDays": 240.0, "dsThresh": 6871.0, "stock": 0.0, "orderQty": 5470.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PCN65", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PCN65", "name": "ซองตั้ง ติดซิป ซองตั้งติดซิป มะพร้าวอบกรอบ พร้อมดิปทุเรียน (ขนาด 65กรัม) ขนาดซอง 180mm x 240 mm ก้นลึก 50 mm สเปค", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 16000.0, "avgDaily": 53.3333, "leadTime": 25.0, "eoq": 30000.0, "ss": 400.0, "rop": 1734.0, "maxStock": 30400.0, "maxDays": 240.0, "dsThresh": 56240.0, "stock": 0.0, "orderQty": 30000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PCD60", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PCD60", "name": "ซองตั้ง ติดซิป ซองตั้งติดซิป คุกกี้ ทุเรียน เม็ดมะม่วงหิมพานต์ พร้อมดิปกะทิ (ขนาด 60 กรัม) ขนาดซอง 180mm x 240 mm ก้นลึก 50 mm สเปค PET12/ALU7/LLDPE90 หนารวม 109 micron", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 9000.0, "avgDaily": 30.0, "leadTime": 25.0, "eoq": 3000.0, "ss": 225.0, "rop": 975.0, "maxStock": 3225.0, "maxDays": 240.0, "dsThresh": 5967.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PCM60", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PCM60", "name": "ซองตั้ง ติดซิป ซองตั้งติดซิป คุกกี้ มะม่วง เม็ดมะม่วงหิมพานต์ พร้อมดิปกะทิ (ขนาด 60 กรัม) ขนาดซอง 180mm x 240 mm ก้นลึก", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 9000.0, "avgDaily": 30.0, "leadTime": 25.0, "eoq": 3000.0, "ss": 225.0, "rop": 975.0, "maxStock": 3225.0, "maxDays": 240.0, "dsThresh": 5967.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PMG100", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PMG100", "name": "ซองตั้ง ติดซิป ซิปมะม่วงอบแห้งพร้อมดิปกะทิ 100 กรัม/ ขนาด W155 mmx H220 mm+G ก้นลึก 50 mm. กางออก 100 MM./ วัตถุดิบ:", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 80000.0, "avgDaily": 266.6667, "leadTime": 35.0, "eoq": 10000.0, "ss": 2800.0, "rop": 12134.0, "maxStock": 12800.0, "maxDays": 240.0, "dsThresh": 23680.0, "stock": 0.0, "orderQty": 21468.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PDR50", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PDR50", "name": "ซองตั้ง ติดซิป ซิปมะทุเรียนอบกรอบพร้อมดิปกะทิ 50 กรัม/ขนาด 180mmx240mm ก้นลึก 50/50 รวม 100 mm./วัตถุดิบ:", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 20000.0, "avgDaily": 66.6667, "leadTime": 60.0, "eoq": 10000.0, "ss": 1200.0, "rop": 5200.0, "maxStock": 11200.0, "maxDays": 240.0, "dsThresh": 20720.0, "stock": 0.0, "orderQty": 10000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PDR100", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PDR100", "name": "ซองตั้ง ติดซิป ซิปมะทุเรียนอบกรอบพร้อมดิปกะทิ 100 กรัม/ขนาด 200 mm x300 mm ก้นลึก 50/50 รวม 100 mm./วัตถุดิบ:", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 24000.0, "avgDaily": 80.0, "leadTime": 60.0, "eoq": 10000.0, "ss": 1440.0, "rop": 6240.0, "maxStock": 11440.0, "maxDays": 240.0, "dsThresh": 21164.0, "stock": 0.0, "orderQty": 11040.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PMT80", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PMT80", "name": "ซองตั้ง ติดซิป ซิปมะมังคุดอบกรอบ พร้อมดิปกะทิ ขนาด 80 กรัม ( พิมพ์ดิจิตอล )/ ขนาดซอง 200 mm x300 mm ก้นลึก 50/50 รวม", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 3000.0, "avgDaily": 10.0, "leadTime": 25.0, "eoq": 10000.0, "ss": 75.0, "rop": 325.0, "maxStock": 10075.0, "maxDays": 240.0, "dsThresh": 18639.0, "stock": 0.0, "orderQty": 10000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PMS20", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PMS20", "name": "ซองอลู ก้นตั้งไม่ติดซิปเจาะรูตรงกลางก้นตั้ง ซองข้าวเหนียวมะม่วงอบกรอบ 20 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm วัตถุดิบ:", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PDS20", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PDS20", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ซอง ข้าวเหนียว ทุเรียนอบกรอบ 20 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm วัตถุดิบ:", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PCN30", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PCN30", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ซอง มะพร้าว อบกรอบ 30 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm (กางออก)", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 4000.0, "avgDaily": 13.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 100.0, "rop": 434.0, "maxStock": 3100.0, "maxDays": 240.0, "dsThresh": 5735.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PCD20", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PCD20", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ซอง คุกกี้ ทุเรียน เม็ดมะม่วง หิมพานต์ 20 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PCM20", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PCM20", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ซอง คุกกี้ มะม่วงเม็ดมะม่วง หิมพานต์ 20 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PDC15", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PDC15", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ซองทุเรียนอบกรอบ 15 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm (กางออก)วัตถุดิบ:", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PIC15", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PIC15", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ไอศกรีม มะพร้าวอบกรอบ ขนาด 15 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm กาง", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PIM15", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PIM15", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ไอศกรีม เสาวรสและมะม่วง อบกรอบ ขนาด 15 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PIP15", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PIP15", "name": "ซองอลู ก้นตั้ง ไม่ติดซิป เจาะรูตรงกลางก้นตั้ง ไอศกรีม สัปปะรด อบกรอบ ขนาด 15 กรัม ขนาดซอง 19 x 13.5 cm. ก้นลึก 6 cm (กาง", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 25.0, "eoq": 3000.0, "ss": 25.0, "rop": 109.0, "maxStock": 3025.0, "maxDays": 240.0, "dsThresh": 5597.0, "stock": 0.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-ALU", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-ALU", "name": "งานม้วนเคลือบ ALU ไม่พิมพ์ ( 1 ม้วนบรรจุได้ 4,000 ซอง) ขนาด 130mm. - ขนาด 130 mm. ยาว 500 เมตร ซองกะทิ '- สเปค", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ม้วน", "demandYear": 75.0, "avgDaily": 0.25, "leadTime": 25.0, "eoq": 13.0, "ss": 2.0, "rop": 9.0, "maxStock": 15.0, "maxDays": 240.0, "dsThresh": 28.0, "stock": 0.0, "orderQty": 16.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-INE", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-INE", "name": "ซองซีนใน 8.5x18 cm. ซองซีลกลาง พับข้าง ไม่พิมพ์ ขนาด 80mmx165mm+พับข้าง 20mm กางออก 40mm สเปค", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ซอง", "demandYear": 240000.0, "avgDaily": 800.0, "leadTime": 25.0, "eoq": 60000.0, "ss": 6000.0, "rop": 26000.0, "maxStock": 66000.0, "maxDays": 240.0, "dsThresh": 122100.0, "stock": 0.0, "orderQty": 60000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PPM47", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PPM47", "name": "ถุงแพ็คโปร ขนาด15\"x16\" /380 mm.x 407mm.ซีลหัว 3\"/สเปค PP ใส 75 mic หนารวม 150 mic / ( 1 กก. มี 47 ใบ )", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 14100.0, "avgDaily": 47.0, "leadTime": 30.0, "eoq": 14100.0, "ss": 423.0, "rop": 1833.0, "maxStock": 14523.0, "maxDays": 240.0, "dsThresh": 26868.0, "stock": 0.0, "orderQty": 14100.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-PPM33", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-PPM33", "name": "ถุงแพ็คโปร ขนาด งานถุงพิมพ์โลตัส PP 7 สี ขนาด18\" x 17.25 \" /485 mm.x 460 mm. ซีลหัว 3\" /สเปค PP ใส 75 mic หนารวม 150", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 9900.0, "avgDaily": 33.0, "leadTime": 30.0, "eoq": 9900.0, "ss": 297.0, "rop": 1287.0, "maxStock": 10197.0, "maxDays": 240.0, "dsThresh": 18865.0, "stock": 0.0, "orderQty": 9900.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-OPP78", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-OPP78", "name": "ถุง แพ็ค INNER ซองจิ๋ว ถุงพลาสติก OPP ขนาด 13 x 16 นิ้ว หนา 50 Mic ( 1 Kg. มี 78 ใบ )", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 2340.0, "avgDaily": 7.8, "leadTime": 5.0, "eoq": 5.0, "ss": 12.0, "rop": 51.0, "maxStock": 51.0, "maxDays": 240.0, "dsThresh": 95.0, "stock": 0.0, "orderQty": 90.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-OPP55", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-OPP55", "name": "ถุง แพ็ค INNER ซองจิ๋ว ถุงพลาสติก OPP ขนาด 14 x 20 นิ้ว หนา 50 Mic ( 1 Kg. มี 55 ใบ )", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 4950.0, "avgDaily": 16.5, "leadTime": 5.0, "eoq": 5.0, "ss": 25.0, "rop": 108.0, "maxStock": 108.0, "maxDays": 240.0, "dsThresh": 200.0, "stock": 0.0, "orderQty": 191.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-OPP15", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-OPP15", "name": "ถุงพลาสติก OPP ขนาด15 x 20 นิ้ว หนา 50 Mic ( 1 Kg. มี 55 ใบ ) ( ปัจจุบันเลิกใช้ ใช้พิมพ์ลายแทน )", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 5.0, "eoq": 5.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 240.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-OPP18", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-OPP18", "name": "ถุงพลาสติก OPP ขนาด 18 x 22 นิ้ว หนา 50 Mic ( 1 Kg. มี ใบ ) ( ปัจจุบันเลิกใช้ ใช้พิมพ์ลายแทน )", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 5.0, "eoq": 5.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 240.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-P28CM", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-P28CM", "name": "หูหิ้วสีขาว ( ยาว 11 นิ้ว หรือ 28 ซม. ) (100ชิ้น = 1มัด)", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ชิ้น", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 5.0, "eoq": 100.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 240.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-CT338", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CT338", "name": "กล่องลูกฟูกไม่พิมพ์ลาย หนา 3 ชั้น ขนาด ก 38.5 x ย 39.2 x ส 29.3 CM.", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 6200.0, "avgDaily": 20.6667, "leadTime": 25.0, "eoq": 500.0, "ss": 155.0, "rop": 672.0, "maxStock": 672.0, "maxDays": 240.0, "dsThresh": 1244.0, "stock": 0.0, "orderQty": 1189.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-CT538", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CT538", "name": "กล่องลูกฟูกไม่พิมพ์ลาย หนา 5 ชั้น ขนาด ก 38.5 x ย39.2x ส 29.3CM.", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 25.0, "eoq": 500.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 240.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-CT340", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CT340", "name": "กล่องลูกฟูกไม่พิมพ์ลาย หนา 3 ชั้น ขนาด ก 40 x ย47 x ส39 CM.", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 25.0, "eoq": 500.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 240.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-CT540", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CT540", "name": "กล่องลูกฟูกไม่พิมพ์ลาย หนา 5 ชั้น ขนาด ก 40 x ย47 x ส39 CM. (big c hk )", "category": "บรรจุภัณฑ์ซอง/ถุง/กระปุก/กล่อง", "unit": "ใบ", "demandYear": 2600.0, "avgDaily": 8.6667, "leadTime": 25.0, "eoq": 500.0, "ss": 65.0, "rop": 282.0, "maxStock": 565.0, "maxDays": 240.0, "dsThresh": 1046.0, "stock": 0.0, "orderQty": 500.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-SBC", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-SBC", "name": "สติ๊กเกอร์ Barcode สติ๊กเกอร์กึ่งมัน ขนาด 2.2 x 1.2 ซม. มุมมน 4 ดวงชิด จำนวน 1 ม้วน (10,000 ดวง)", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ดวง", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 30000.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 180.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-IMK", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IMK", "name": "หมึกพิมพ์วันที่ ( IMK-C211 BK Printing Ink Cartridge Black 2BK708 )", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ตลับ", "demandYear": 2.0, "avgDaily": 0.0067, "leadTime": 5.0, "eoq": 1.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 180.0, "dsThresh": 4.0, "stock": 2.0, "orderQty": 1.0, "overstockQty": 0.0, "statusOrig": "3. ถึงจุดสั่งซื้อ (เปิด PO)"}, {"uid": "freeze:RM-IMRMV", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-IMRMV", "name": "น้ำยาลบหมึกพิมพ์วันที่", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ขวด", "demandYear": 20.0, "avgDaily": 0.0667, "leadTime": 5.0, "eoq": 10.0, "ss": 1.0, "rop": 2.0, "maxStock": 11.0, "maxDays": 180.0, "dsThresh": 21.0, "stock": 0.0, "orderQty": 10.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "freeze:RM-WFMG", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-WFMG", "name": "วาฟเฟิลกรอบรสมะม่วง", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-WFBN", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-WFBN", "name": "วาฟเฟิลกรอบรสกล้วยหอม", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-WFCN", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-WFCN", "name": "วาฟเฟิลกรอบรสมะพร้าวน้ำหอม", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-WFSB", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-WFSB", "name": "วาฟเฟิลกรอบรสสตรอเบอรี่", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-DCPC", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-DCPC", "name": "Dark compound coins", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-CCH", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-CCH", "name": "Coating Chocolate", "category": "วัตถุดิบอาหาร/ผลไม้อบกรอบ", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 46.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "freeze:RM-TP", "brand": "freeze", "brandLabel": "Chimma", "rmId": "RM-TP", "name": "ไม้จิ้มฟัน", "category": "สติ๊กเกอร์/กันชื้น/วัสดุสิ้นเปลือง", "unit": "ชิ้น", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 180.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-POR", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-POR", "name": "ซองข้าวเกรียบ ซองก้นตั้ง ไม่ติดซิป พิมพ์ดิจิตอล ซองข้าวเกรียบ ( รสออริจินัล ) /SPEC: PET12/ALU7/LLDPE80/ขนาด 18 Cm. x 24 Cm + 4 Cm กางออกรวม 8 Cm. /เจาะรูตรงกลางซอง ขนาด 8 mm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ซอง", "demandYear": 6000.0, "avgDaily": 20.0, "leadTime": 25.0, "eoq": 3000.0, "ss": 125.0, "rop": 625.0, "maxStock": 3125.0, "maxDays": 180.0, "dsThresh": 4063.0, "stock": 624.0, "orderQty": 3000.0, "overstockQty": 0.0, "statusOrig": "3. ถึงจุดสั่งซื้อ (เปิด PO)"}, {"uid": "mantra:RM-PSAW", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PSAW", "name": "ซองข้าวเกรียบ ซองก้นตั้ง ไม่ติดซิป พิมพ์ดิจิตอล ซองข้าวเกรียบ ( รสซาวครีมและหัวหอม ) /SPEC: PET12/ALU7/LLDPE80/ขนาด 18 Cm. x 24 Cm + 4 Cm กางออกรวม 8 Cm. /เจาะรูตรงกลางซอง ขนาด 8 mm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ซอง", "demandYear": 3000.0, "avgDaily": 10.0, "leadTime": 25.0, "eoq": 3000.0, "ss": 63.0, "rop": 313.0, "maxStock": 3063.0, "maxDays": 180.0, "dsThresh": 3982.0, "stock": 1700.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-PTOM", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PTOM", "name": "ซองข้าวเกรียบ ซองก้นตั้ง ไม่ติดซิป พิมพ์ดิจิตอล ซองข้าวเกรียบ ( รสต้มยำ ) /SPEC: PET12/ALU7/LLDPE80/ขนาด 18 Cm. x 24 Cm + 4 Cm กางออกรวม 8 Cm. /เจาะรูตรงกลางซอง ขนาด 8 mm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ซอง", "demandYear": 12000.0, "avgDaily": 40.0, "leadTime": 25.0, "eoq": 3000.0, "ss": 250.0, "rop": 1250.0, "maxStock": 3250.0, "maxDays": 180.0, "dsThresh": 4225.0, "stock": 2000.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-PNOR", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PNOR", "name": "ซองข้าวเกรียบ ซองก้นตั้ง ไม่ติดซิป พิมพ์ดิจิตอล ซองข้าวเกรียบ ( รสโนริสาหร่าย ) /SPEC: PET12/ALU7/LLDPE80/ขนาด 18 Cm. x 24 Cm + 4 Cm กางออกรวม 8 Cm. /เจาะรูตรงกลางซอง ขนาด 8 mm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ซอง", "demandYear": 12000.0, "avgDaily": 40.0, "leadTime": 25.0, "eoq": 3000.0, "ss": 250.0, "rop": 1250.0, "maxStock": 3250.0, "maxDays": 180.0, "dsThresh": 4225.0, "stock": 3000.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-PWAS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PWAS", "name": "ซองข้าวเกรียบ ซองก้นตั้ง ไม่ติดซิป พิมพ์ดิจิตอล ซองข้าวเกรียบ ( รสวาซาบิ ) /SPEC: PET12/ALU7/LLDPE80/ขนาด 18 Cm. x 24 Cm + 4 Cm กางออกรวม 8 Cm. /เจาะรูตรงกลางซอง ขนาด 8 mm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ซอง", "demandYear": 8000.0, "avgDaily": 26.6667, "leadTime": 25.0, "eoq": 3000.0, "ss": 167.0, "rop": 834.0, "maxStock": 3167.0, "maxDays": 180.0, "dsThresh": 4118.0, "stock": 3000.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-PSWE", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PSWE", "name": "ซองข้าวเกรียบ ซองก้นตั้ง ไม่ติดซิป พิมพ์ดิจิตอล ซองข้าวเกรียบ ( รสข้าวโพด ) /SPEC: PET12/ALU7/LLDPE80/ขนาด 18 Cm. x 24 Cm + 4 Cm กางออกรวม 8 Cm. /เจาะรูตรงกลางซอง ขนาด 8 mm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ซอง", "demandYear": 8000.0, "avgDaily": 26.6667, "leadTime": 25.0, "eoq": 3000.0, "ss": 167.0, "rop": 834.0, "maxStock": 3167.0, "maxDays": 180.0, "dsThresh": 4118.0, "stock": 3000.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-NIRON-0913", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-NIRON-0913", "name": "ถุงสุญญากาศซีล 3 ด้าน (ไนล่อน) ขนาด 9 x 13 cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 15.0, "eoq": 100.0, "ss": 13.0, "rop": 63.0, "maxStock": 113.0, "maxDays": 180.0, "dsThresh": 147.0, "stock": 100.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-NIRON-1217", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-NIRON-1217", "name": "ถุงสุญญากาศซีล 3 ด้าน (ไนล่อน) ขนาด 12x17 cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 35.0, "eoq": 10000.0, "ss": 30.0, "rop": 147.0, "maxStock": 10030.0, "maxDays": 180.0, "dsThresh": 13039.0, "stock": 160.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-NIRON-1520", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-NIRON-1520", "name": "ถุงสุญญากาศซีล 3 ด้าน (ไนล่อน) ขนาด 15x20 cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 35.0, "eoq": 10000.0, "ss": 30.0, "rop": 147.0, "maxStock": 10030.0, "maxDays": 180.0, "dsThresh": 13039.0, "stock": 600.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-NIRON-1725", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-NIRON-1725", "name": "ถุงสุญญากาศซีล 3 ด้าน (ไนล่อน) ขนาด 17x25 cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 35.0, "eoq": 10000.0, "ss": 30.0, "rop": 147.0, "maxStock": 10030.0, "maxDays": 180.0, "dsThresh": 13039.0, "stock": 600.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-NIRON-2030", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-NIRON-2030", "name": "ถุงสุญญากาศซีล 3 ด้าน (ไนล่อน) ขนาด 20x30 cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 35.0, "eoq": 10000.0, "ss": 30.0, "rop": 147.0, "maxStock": 10030.0, "maxDays": 180.0, "dsThresh": 13039.0, "stock": 600.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-NIRON-2840", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-NIRON-2840", "name": "ถุงสุญญากาศซีล 3 ด้าน (ไนล่อน) ขนาด 28x40 cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 35.0, "eoq": 100.0, "ss": 30.0, "rop": 147.0, "maxStock": 147.0, "maxDays": 180.0, "dsThresh": 192.0, "stock": 500.0, "orderQty": 0.0, "overstockQty": 308.0, "statusOrig": "5. ล้นสต็อก / Dead Stock"}, {"uid": "mantra:RM-WRAP", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-WRAP", "name": "Wrab ห่อ อาหาร 12 นิ้ว ยาว 500 เมตร ห่อข้าวเกรียบดิบ", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "ม้วน", "demandYear": 7.0, "avgDaily": 0.0233, "leadTime": 5.0, "eoq": 0.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 90.0, "dsThresh": 4.0, "stock": 3.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "5. ล้นสต็อก / Dead Stock"}, {"uid": "mantra:RM-SG10", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SG10", "name": "กันชื้น Saliga gel 10 g. (1500 pcs/ลัง)", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "pcs", "demandYear": 54000.0, "avgDaily": 180.0, "leadTime": 15.0, "eoq": 1500.0, "ss": 540.0, "rop": 3240.0, "maxStock": 3240.0, "maxDays": 90.0, "dsThresh": 6156.0, "stock": 5941.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-OXY", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-OXY", "name": "ซองดูดออกซิเจน Oxygen Absorber ขนาด 30 CC. ( 8400 pcs/ลัง)", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "pcs", "demandYear": 50400.0, "avgDaily": 168.0, "leadTime": 7.0, "eoq": 8400.0, "ss": 236.0, "rop": 1412.0, "maxStock": 8636.0, "maxDays": 90.0, "dsThresh": 16409.0, "stock": 8400.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-BSB", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BSB", "name": "กล่อง ลูกชิ้นกุ้งจากพืช ขนาด 200 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1500.0, "avgDaily": 5.0, "leadTime": 7.0, "eoq": 1000.0, "ss": 9.0, "rop": 44.0, "maxStock": 1009.0, "maxDays": 180.0, "dsThresh": 1312.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BMS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BMS", "name": "กล่อง เนื้อกุ้งบดจากพืช ขนาด 200 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 500.0, "avgDaily": 1.6667, "leadTime": 30.0, "eoq": 1000.0, "ss": 13.0, "rop": 63.0, "maxStock": 1013.0, "maxDays": 180.0, "dsThresh": 1317.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BMSG", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BMSG", "name": "กล่อง เนื้อทอดมันกุ้งจากพืช ขนาด 200 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 30.0, "eoq": 1000.0, "ss": 25.0, "rop": 125.0, "maxStock": 1025.0, "maxDays": 180.0, "dsThresh": 1333.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BSS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BSS", "name": "กล่อง เนื้อรมควันสไลด์จากพืช ขนาด 100 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 30.0, "eoq": 1000.0, "ss": 25.0, "rop": 125.0, "maxStock": 1025.0, "maxDays": 180.0, "dsThresh": 1333.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BDS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BDS", "name": "กล่อง เนื้อสไลด์จากพืช ขนาด 100 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 30.0, "eoq": 1000.0, "ss": 25.0, "rop": 125.0, "maxStock": 1025.0, "maxDays": 180.0, "dsThresh": 1333.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BFB", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BFB", "name": "กล่อง ลูกชิ้นปลาจากพืช ขนาด 200 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 30.0, "eoq": 1000.0, "ss": 25.0, "rop": 125.0, "maxStock": 1025.0, "maxDays": 180.0, "dsThresh": 1333.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BFF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BFF", "name": "กล่อง เนื้อปลาจากพืช ขนาด 240 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 30.0, "eoq": 1000.0, "ss": 25.0, "rop": 125.0, "maxStock": 1025.0, "maxDays": 180.0, "dsThresh": 1333.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BMF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BMF", "name": "กล่อง ปลาบดจากพืช ขนาด 200 กรัม L 17 x W 11 x H 3.5 Cm.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 1000.0, "avgDaily": 3.3333, "leadTime": 30.0, "eoq": 1000.0, "ss": 25.0, "rop": 125.0, "maxStock": 1025.0, "maxDays": 180.0, "dsThresh": 1333.0, "stock": 0.0, "orderQty": 1000.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-JAR800", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-JAR800", "name": "กระป๋องPET 800 Ml ฐาน 307 +ฝาปิดสีขาวทึบ PE แบบ A ครบชุด (105ใบ/ลัง)", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 105.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 180.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-SK200", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SK200", "name": "สติ๊กเกอร์ ขนาด 200 กรัม ด้านหน้า ขนาด 9 x 9 cm. ด้านหลังขนาด 9 x 10 cm. ( ปัจจุบัน ขนาดเล็กใส่กล่องแล้ว )", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "ดวง", "demandYear": 100.0, "avgDaily": 0.3333, "leadTime": 7.0, "eoq": 100.0, "ss": 1.0, "rop": 4.0, "maxStock": 101.0, "maxDays": 90.0, "dsThresh": 192.0, "stock": 0.0, "orderQty": 100.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-SKFF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SKFF", "name": "สติ๊กเกอร์ เนื้อปลา 240,480 กรัม ด้านหน้า ขนาด 11 x 11 cm. ด้านหลังขนาด 11 x 13 cm.", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "ดวง", "demandYear": 100.0, "avgDaily": 0.3333, "leadTime": 7.0, "eoq": 100.0, "ss": 1.0, "rop": 4.0, "maxStock": 101.0, "maxDays": 90.0, "dsThresh": 192.0, "stock": 0.0, "orderQty": 100.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-SK51", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SK51", "name": "สติ๊กเกอร์ ขนาด 500,1,000 กรัม ด้านหน้า ขนาด 11 x 11 cm. ด้านหลังขนาด 11 x 13 cm.", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "ดวง", "demandYear": 100.0, "avgDaily": 0.3333, "leadTime": 7.0, "eoq": 100.0, "ss": 1.0, "rop": 4.0, "maxStock": 101.0, "maxDays": 90.0, "dsThresh": 192.0, "stock": 0.0, "orderQty": 100.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-CT33", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-CT33", "name": "กล่องลูกฟูกไม่พิมพ์ลาย หนา 3 ชั้น ขนาด ก 38.5 x ย 39.2 x ส 29.3 CM.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 450.0, "avgDaily": 1.5, "leadTime": 25.0, "eoq": 500.0, "ss": 10.0, "rop": 48.0, "maxStock": 510.0, "maxDays": 180.0, "dsThresh": 663.0, "stock": 0.0, "orderQty": 500.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-CT34", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-CT34", "name": "กล่องลูกฟูกไม่พิมพ์ลาย หนา 3 ชั้น ขนาด ก 40 x ย 47 x ส 39 CM.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 300.0, "avgDaily": 1.0, "leadTime": 25.0, "eoq": 500.0, "ss": 7.0, "rop": 32.0, "maxStock": 507.0, "maxDays": 180.0, "dsThresh": 660.0, "stock": 0.0, "orderQty": 500.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-BOX", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-BOX", "name": "กล่องพิมพ์ลาย Mantra ขนาด ก 24 x ย 36.3 x ส 23.7 ซม.", "category": "บรรจุภัณฑ์พิมพ์ลาย/กล่อง", "unit": "ใบ", "demandYear": 100.0, "avgDaily": 0.3333, "leadTime": 25.0, "eoq": 500.0, "ss": 3.0, "rop": 12.0, "maxStock": 503.0, "maxDays": 180.0, "dsThresh": 654.0, "stock": 0.0, "orderQty": 500.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-LB", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-LB", "name": "ถั่วฝักยาว", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 5.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 50.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-PMS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PMS", "name": "เนื้อกุ้งจากพืช(ถั่ว)", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 900.0, "avgDaily": 3.0, "leadTime": 7.0, "eoq": 100.0, "ss": 4.0, "rop": 25.0, "maxStock": 104.0, "maxDays": 50.0, "dsThresh": 120.0, "stock": 100.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-PMF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PMF", "name": "เนื้อปลาจากพืช ( สูตรลดเค็ม)", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 106.0, "avgDaily": 0.3533, "leadTime": 7.0, "eoq": 100.0, "ss": 1.0, "rop": 4.0, "maxStock": 101.0, "maxDays": 50.0, "dsThresh": 117.0, "stock": 40.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "5. ล้นสต็อก / Dead Stock"}, {"uid": "mantra:RM-PFF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PFF", "name": "เนื้อปลาชิ้นจากพืช ( น้ำหนักต่อชิ้น 240 g./ ชิ้น )", "category": "วัตถุดิบสด/หลัก", "unit": "ชิ้น", "demandYear": 200.0, "avgDaily": 0.6667, "leadTime": 7.0, "eoq": 100.0, "ss": 1.0, "rop": 6.0, "maxStock": 101.0, "maxDays": 50.0, "dsThresh": 117.0, "stock": 100.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "5. ล้นสต็อก / Dead Stock"}, {"uid": "mantra:RM-PDS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PDS", "name": "แฮมจากพืช ( แท่งละ 2 กก. )", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 42.0, "avgDaily": 0.14, "leadTime": 7.0, "eoq": 44.0, "ss": 1.0, "rop": 2.0, "maxStock": 45.0, "maxDays": 50.0, "dsThresh": 52.0, "stock": 40.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "5. ล้นสต็อก / Dead Stock"}, {"uid": "mantra:RM-PSS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PSS", "name": "เบคอนจากพืช", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 42.0, "avgDaily": 0.14, "leadTime": 7.0, "eoq": 44.0, "ss": 1.0, "rop": 2.0, "maxStock": 45.0, "maxDays": 50.0, "dsThresh": 52.0, "stock": 6.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-PMC", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PMC", "name": "เนื้อปูบดจากพืช", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 100.0, "avgDaily": 0.3333, "leadTime": 30.0, "eoq": 100.0, "ss": 2.0, "rop": 12.0, "maxStock": 102.0, "maxDays": 50.0, "dsThresh": 118.0, "stock": 0.0, "orderQty": 100.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-RBO", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-RBO", "name": "น้ำมันรำข้าว ขนาด 20 ลิตร", "category": "วัตถุดิบสด/หลัก", "unit": "ลิตร", "demandYear": 200.0, "avgDaily": 0.6667, "leadTime": 5.0, "eoq": 100.0, "ss": 1.0, "rop": 5.0, "maxStock": 101.0, "maxDays": 50.0, "dsThresh": 117.0, "stock": 100.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "5. ล้นสต็อก / Dead Stock"}, {"uid": "mantra:RM-OIL", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-OIL", "name": "น้ำมันพืช/ปาล์ม ( ตราโบนัส)", "category": "วัตถุดิบสด/หลัก", "unit": "ลิตร", "demandYear": 440.0, "avgDaily": 1.4667, "leadTime": 3.0, "eoq": 13.75, "ss": 1.0, "rop": 6.0, "maxStock": 14.75, "maxDays": 50.0, "dsThresh": 17.0, "stock": 14.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-NOR", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-NOR", "name": "ผงปรุงรสโนริสาหร่าย สูตรเจ ( ถุงละ 1 Kg. )", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 28.0, "avgDaily": 0.0933, "leadTime": 5.0, "eoq": 1.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 90.0, "dsThresh": 3.0, "stock": 3.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-TOM", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-TOM", "name": "ผงปรุงรสต้มยำน้ำใส สูตรเจ ( ถุงละ 1 Kg. )", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 26.0, "avgDaily": 0.0867, "leadTime": 5.0, "eoq": 1.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 90.0, "dsThresh": 3.0, "stock": 3.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-SWE", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SWE", "name": "ผงปรุงรสสวีทคอร์น ( ถุงละ 1 Kg. )", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 5.0, "eoq": 1.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 90.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-SAW", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SAW", "name": "ผงปรุงรสซาวครีม และ หัวหอม ( ถุงละ 1 Kg. )", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 12.0, "avgDaily": 0.04, "leadTime": 5.0, "eoq": 1.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 90.0, "dsThresh": 3.0, "stock": 3.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-WAS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-WAS", "name": "ผงปรุงรสวาซาบิ สูตรเจ ( ถุงละ 1 Kg. )", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 24.0, "avgDaily": 0.08, "leadTime": 5.0, "eoq": 1.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 90.0, "dsThresh": 3.0, "stock": 3.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-SALT", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SALT", "name": "ปรุงทิพย์ เกลือป่น 1 กก.", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 26.0, "avgDaily": 0.0867, "leadTime": 5.0, "eoq": 1.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 90.0, "dsThresh": 3.0, "stock": 3.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "4. สต็อกปกติ"}, {"uid": "mantra:RM-PEP", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PEP", "name": "พริกไทยขาวป่นแท้ 100% ( 1 KG. )", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 2.0, "avgDaily": 0.0067, "leadTime": 5.0, "eoq": 1.0, "ss": 1.0, "rop": 2.0, "maxStock": 2.0, "maxDays": 90.0, "dsThresh": 3.0, "stock": 3.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "5. ล้นสต็อก / Dead Stock"}, {"uid": "mantra:RM-TAP", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-TAP", "name": "แป้งมันสำปะหลัง", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 720.0, "avgDaily": 2.4, "leadTime": 7.0, "eoq": 120.0, "ss": 3.0, "rop": 20.0, "maxStock": 123.0, "maxDays": 50.0, "dsThresh": 142.0, "stock": 0.0, "orderQty": 120.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-MF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-MF", "name": "Masking Flover ( 004-00209-00 )", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 5.8, "avgDaily": 0.0193, "leadTime": 60.0, "eoq": 25.0, "ss": 1.0, "rop": 3.0, "maxStock": 26.0, "maxDays": 90.0, "dsThresh": 39.0, "stock": 0.0, "orderQty": 25.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-SF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SF", "name": "Shrimp Flavor (18L050B1C)", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "kg", "demandYear": 8.5, "avgDaily": 0.0283, "leadTime": 60.0, "eoq": 25.0, "ss": 1.0, "rop": 3.0, "maxStock": 26.0, "maxDays": 90.0, "dsThresh": 39.0, "stock": 0.0, "orderQty": 25.0, "overstockQty": 0.0, "statusOrig": "1. หมดสต็อก (วิกฤต)"}, {"uid": "mantra:RM-SKCP", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SKCP", "name": "สติ๊กเกอร์ ไก่ป๊อป", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "ดวง", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 90.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-PCP", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-PCP", "name": "ไก่ป๊อป", "category": "วัตถุดิบสด/หลัก", "unit": "kg", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 50.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-RCP", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-RCP", "name": "พริกแกง", "category": "เครื่องปรุง/สารแต่งกลิ่น", "unit": "g", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 5.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 90.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-KAF", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-KAF", "name": "ใบมะกรูด", "category": "วัตถุดิบสด/หลัก", "unit": "g", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 5.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 50.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-SKDS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SKDS", "name": "สติ๊กเกอร์เนื้อสไลด์ 250g", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "ดวง", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 90.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-SKSS", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-SKSS", "name": "สติ๊กเกอร์เนื้อรมควันสไลด์ 250g", "category": "วัสดุสิ้นเปลือง/สติ๊กเกอร์", "unit": "ดวง", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 7.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 90.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}, {"uid": "mantra:RM-WATE", "brand": "mantra", "brandLabel": "Mantra", "rmId": "RM-WATE", "name": "น้ำอุ่น", "category": "วัตถุดิบสด/หลัก", "unit": "ลิตร", "demandYear": 0.0, "avgDaily": 0.0, "leadTime": 0.0, "eoq": 0.0, "ss": 0.0, "rop": 0.0, "maxStock": 0.0, "maxDays": 50.0, "dsThresh": 0.0, "stock": 0.0, "orderQty": 0.0, "overstockQty": 0.0, "statusOrig": "ไม่มีแผนใช้ (สต็อก 0)"}];

let items = loadItems();
let txLogs = loadLogs();
let activeTab = "inventory";
let brandFilter = "all";
let mode = "receive";
let capMode = "ds"; // 'ds' | 'max'

function getCategoriesScoped() {
  const scoped = items.filter(it => brandFilter === "all" || it.brand === brandFilter);
  return Array.from(new Set(scoped.map(it => it.category || "ไม่ระบุกลุ่ม"))).sort((a, b) => a.localeCompare(b, "th"));
}

function populateCategoryFilters() {
  const cats = getCategoriesScoped();
  const txSel = document.getElementById("txCategoryFilter");
  const tblSel = document.getElementById("categoryFilter");
  const prevTx = txSel.value;
  const prevTbl = tblSel.value;
  const opts = `<option value="all">ทุกกลุ่ม (${items.filter(it => brandFilter === "all" || it.brand === brandFilter).length})</option>` +
    cats.map(c => {
      const cnt = items.filter(it => (brandFilter === "all" || it.brand === brandFilter) && (it.category || "ไม่ระบุกลุ่ม") === c).length;
      return `<option value="${c.replace(/"/g, '&quot;')}">${c} (${cnt})</option>`;
    }).join("");
  txSel.innerHTML = opts;
  tblSel.innerHTML = opts;
  if (prevTx === "all" || cats.includes(prevTx)) txSel.value = prevTx || "all";
  if (prevTbl === "all" || cats.includes(prevTbl)) tblSel.value = prevTbl || "all";
}

function onTxCategoryChange() {
  populateSelect();
  syncPoFromItem();
  renderPreview();
}

function loadItems() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      return parsed.map(x => ({
        ...x,
        brandLabel: x.brand === "freeze" ? "Chimma" : x.brandLabel,
        onOrder: 0
      }));
    }
  } catch (e) {}
  return JSON.parse(JSON.stringify(SEED_DATA)).map(x => ({ ...x, onOrder: 0 }));
}

function saveItems() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
}

function loadLogs() {
  try {
    const raw = localStorage.getItem(LOG_STORAGE_KEY);
    if (raw) return JSON.parse(raw);
  } catch (e) {}
  return [];
}

function saveLogs() {
  localStorage.setItem(LOG_STORAGE_KEY, JSON.stringify(txLogs));
}

function switchTab(tab) {
  activeTab = tab;
  document.getElementById("tabInventory").style.display = tab === "inventory" ? "" : "none";
  document.getElementById("tabLog").style.display = tab === "log" ? "" : "none";
  document.getElementById("tabBtnInv").classList.toggle("active", tab === "inventory");
  document.getElementById("tabBtnLog").classList.toggle("active", tab === "log");
  if (tab === "log") renderLogTable();
}

function renderLogTable() {
  const badge = document.getElementById("logCountBadge");
  if (badge) badge.textContent = txLogs.length;
  const tbody = document.getElementById("logTableBody");
  if (!tbody) return;
  const q = (document.getElementById("logSearchInput")?.value || "").toLowerCase().trim();
  const typeFilter = document.getElementById("logTypeFilter")?.value || "all";
  const rows = txLogs.filter(l => {
    if (typeFilter !== "all" && l.type !== typeFilter) return false;
    if (!q) return true;
    return `${l.ref} ${l.rmId} ${l.name} ${l.brandLabel}`.toLowerCase().includes(q);
  });
  if (!rows.length) {
    tbody.innerHTML = `<tr><td colspan="9" style="text-align:center;color:var(--muted);padding:18px;">ยังไม่มีประวัติการทำรายการ</td></tr>`;
    return;
  }
  tbody.innerHTML = rows.map(l => {
    const isRec = l.type === "receive";
    const badgeHtml = isRec ? `<span class="badge b-ok">รับเข้า</span>` : `<span class="badge b-crit">เบิกออก</span>`;
    const deltaStr = `${isRec ? "+" : "-"}${Number(l.qty).toLocaleString()} ${l.unit}`;
    return `<tr>
      <td style="white-space:nowrap;">${l.timestamp}</td>
      <td>${badgeHtml}</td>
      <td>${l.ref || "-"}</td>
      <td>${l.brandLabel}</td>
      <td>${l.rmId}</td>
      <td>${l.name}</td>
      <td>${Number(l.before).toLocaleString()} ${l.unit}</td>
      <td style="font-weight:700;color:${isRec ? "var(--ok)" : "var(--danger)"};">${deltaStr}</td>
      <td><b>${Number(l.after).toLocaleString()} ${l.unit}</b></td>
    </tr>`;
  }).join("");
}

function clearLogs() {
  if (!txLogs.length) return;
  if (!confirm("ยืนยันล้างประวัติการรับ-เบิกทั้งหมดหรือไม่?")) return;
  txLogs = [];
  saveLogs();
  renderLogTable();
}

function exportLogCSV() {
  if (!txLogs.length) {
    alert("ยังไม่มีประวัติให้ส่งออก");
    return;
  }
  const header = ["timestamp","type","ref","brandLabel","rmId","name","before","qty","after","unit"];
  const lines = [header.join(",")].concat(
    txLogs.map(l => header.map(k => `"${String(l[k] ?? "").replace(/"/g, '""')}"`).join(","))
  );
  const blob = new Blob(["﻿" + lines.join("\n")], { type: "text/csv;charset=utf-8;" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = "inventory_tx_log_v10.csv";
  a.click();
}


function resetSeed() {
  localStorage.removeItem(STORAGE_KEY);
  items = JSON.parse(JSON.stringify(SEED_DATA)).map(x => ({ ...x, onOrder: 0 }));
  populateCategoryFilters();
  populateSelect();
  syncPoFromItem();
  renderAll();
}

function setBrand(b) {
  brandFilter = b;
  document.getElementById("btnAll").classList.toggle("active", b === "all");
  document.getElementById("btnChimma").classList.toggle("active", b === "freeze");
  document.getElementById("btnMantra").classList.toggle("active", b === "mantra");
  populateCategoryFilters();
  populateSelect();
  syncPoFromItem();
  renderAll();
}

function setCapMode(m) {
  capMode = m;
  document.getElementById("capDs").classList.toggle("active", m === "ds");
  document.getElementById("capMax").classList.toggle("active", m === "max");
  document.getElementById("pvCapLabel").textContent = m === "ds" ? "เพดาน (DS Threshold)" : "เพดาน (Max Stock)";
  document.getElementById("kpiOverSub").textContent = m === "ds" ? "เกินเกณฑ์ DS Threshold" : "เกินเกณฑ์ Max Stock";
  renderAll();
}

function setMode(m) {
  mode = m;
  renderPreview();
}

function getCapValue(it) {
  return capMode === "ds" ? Number(it.dsThresh || 0) : Number(it.maxStock || 0);
}

function getStatus(it) {
  const cap = getCapValue(it);
  const eff = (it.stock || 0) + (it.onOrder || 0);
  if (it.demandYear <= 0 && it.stock <= 0 && (it.onOrder || 0) <= 0) return { key: "none", label: "ไม่มีแผนใช้", cls: "b-none" };
  if (cap > 0 && eff > cap) return { key: "over", label: capMode === "ds" ? "ล้นสต็อก / DS" : "เกิน Max Stock", cls: "b-over" };
  if (it.stock <= 0 || it.stock <= it.ss) return { key: "crit", label: "ขาดสต็อก / วิกฤต", cls: "b-crit" };
  if (eff <= it.rop) return { key: "rop", label: "ถึงจุดสั่งซื้อ (ROP)", cls: "b-warn" };
  return { key: "ok", label: "สต็อกปกติ", cls: "b-ok" };
}

function evaluateOrder(it, addQty) {
  const cap = getCapValue(it);
  const base = (it.stock || 0) + (it.onOrder || 0);
  const projected = Math.max(0, base + (addQty || 0));
  if (cap <= 0) {
    return { ok: true, text: "ไม่มีเกณฑ์เพดาน", excess: 0, headroom: null, cap: 0 };
  }
  const excess = Math.max(0, projected - cap);
  const headroom = Math.max(0, cap - base);
  if (excess > 0) {
    return {
      ok: false,
      text: `เกิน ${excess.toLocaleString()} ${it.unit}`,
      excess,
      headroom,
      cap
    };
  }
  return {
    ok: true,
    text: `สั่งได้ (เหลือรับได้อีก ${headroom.toLocaleString()} ${it.unit})`,
    excess: 0,
    headroom,
    cap
  };
}

function populateSelect() {
  const sel = document.getElementById("itemSelect");
  const catFilter = document.getElementById("txCategoryFilter")?.value || "all";
  const filtered = items.filter(it => {
    if (brandFilter !== "all" && it.brand !== brandFilter) return false;
    const cat = it.category || "ไม่ระบุกลุ่ม";
    if (catFilter !== "all" && cat !== catFilter) return false;
    return true;
  });
  const prev = sel.value;
  const groups = new Map();
  for (const it of filtered) {
    const cat = it.category || "ไม่ระบุกลุ่ม";
    if (!groups.has(cat)) groups.set(cat, []);
    groups.get(cat).push(it);
  }
  const htmlGroups = Array.from(groups.entries()).map(([cat, list]) => {
    const opts = list.map(it => {
      const shortName = it.name.length > 52 ? it.name.slice(0, 52).trim() + "…" : it.name;
      const fullLabel = `[${it.brandLabel}] ${it.rmId} — ${it.name}`;
      return `<option value="${it.uid}" title="${fullLabel.replace(/"/g, '&quot;')}">[${it.brandLabel}] ${it.rmId} — ${shortName}</option>`;
    }).join("");
    return `<optgroup label="${cat.replace(/"/g, '&quot;')} (${list.length})">${opts}</optgroup>`;
  }).join("");
  sel.innerHTML = htmlGroups || `<option value="">ไม่พบสินค้าในกลุ่มนี้</option>`;
  if (filtered.some(it => it.uid === prev)) sel.value = prev;
}

function syncPoFromItem() {
  const uid = document.getElementById("itemSelect").value;
  const it = items.find(x => x.uid === uid) || items[0];
  if (!it) return;
  const poEl = document.getElementById("poInput"); if (poEl) poEl.value = it.onOrder || 0;
}

function updateCurrentItemPo() {
  const uid = document.getElementById("itemSelect").value;
  const it = items.find(x => x.uid === uid);
  if (!it) return;
  it.onOrder = Math.max(0, Number(document.getElementById("poInput").value || 0));
  saveItems();
  renderAll();
}

function updateRowPo(uid, val) {
  const it = items.find(x => x.uid === uid);
  if (!it) return;
  it.onOrder = Math.max(0, Number(val || 0));
  saveItems();
  const poEl = document.getElementById("poInput");
  if (poEl && document.getElementById("itemSelect").value === uid) {
    poEl.value = it.onOrder;
  }
  renderKPIs();
  renderPreview();
}

function renderPreview() {
  const uid = document.getElementById("itemSelect").value;
  const it = items.find(x => x.uid === uid) || items[0];
  if (!it) return;
  const qty = Math.max(0, Number(document.getElementById("qtyInput").value || 0));
  const delta = mode === "receive" ? qty : -qty;
  const afterStock = Math.max(0, it.stock + delta);
  const afterTotal = afterStock + (it.onOrder || 0);
  const evalRes = evaluateOrder(it, mode === "receive" ? qty : 0);

  document.getElementById("pvBefore").textContent = `${it.stock.toLocaleString()} ${it.unit}`;
  const pvPoEl = document.getElementById("pvPo"); if (pvPoEl) pvPoEl.textContent = `${(it.onOrder || 0).toLocaleString()} ${it.unit}`;
  document.getElementById("pvDelta").textContent = `${delta >= 0 ? "+" : ""}${delta.toLocaleString()} ${it.unit}`;
  document.getElementById("pvAfter").textContent = `${afterTotal.toLocaleString()} ${it.unit}`;
  document.getElementById("pvCap").textContent = evalRes.cap ? `${evalRes.cap.toLocaleString()} ${it.unit}` : "-";
  document.getElementById("pvCanOrder").innerHTML = evalRes.ok
    ? `<span class="badge b-ok">สั่งได้</span>`
    : `<span class="badge b-crit">เกินเกณฑ์ (สั่งเพิ่มไม่ได้)</span>`;
  document.getElementById("pvExcess").textContent = evalRes.excess > 0
    ? `เกิน ${evalRes.excess.toLocaleString()} ${it.unit}`
    : (evalRes.cap ? `ไม่เกิน (รับได้อีก ${evalRes.headroom.toLocaleString()} ${it.unit})` : "-");
}

function applyTx() {
  const uid = document.getElementById("itemSelect").value;
  const it = items.find(x => x.uid === uid);
  if (!it) return;
  const qty = Math.max(0, Number(document.getElementById("qtyInput").value || 0));
  if (qty <= 0) return;
  const beforeStock = Number(it.stock || 0);
  const refVal = (document.getElementById("refInput").value || "").trim();
  if (mode === "receive") {
    const evalRes = evaluateOrder(it, qty);
    if (!evalRes.ok) {
      const capName = capMode === "ds" ? "DS Threshold" : "Max Stock";
      const proceed = confirm(`รายการนี้เกินเกณฑ์ ${capName} ${evalRes.excess.toLocaleString()} ${it.unit} ยืนยันรับเข้าหรือไม่?`);
      if (!proceed) return;
    }
    it.stock = +(beforeStock + qty).toFixed(4);
  } else {
    it.stock = Math.max(0, +(beforeStock - qty).toFixed(4));
  }
  const nowStr = new Date().toLocaleString("th-TH", { dateStyle: "short", timeStyle: "medium" });
  txLogs.unshift({
    id: Date.now(),
    timestamp: nowStr,
    type: mode,
    ref: refVal || "-",
    brandLabel: it.brandLabel,
    rmId: it.rmId,
    name: it.name,
    before: beforeStock,
    qty,
    after: it.stock,
    unit: it.unit
  });
  saveLogs();
  saveItems();
  document.getElementById("refInput").value = "";
  const banner = document.getElementById("txSummaryBanner");
  if (banner) {
    const isRec = mode === "receive";
    banner.className = "tx-summary-banner show" + (isRec ? "" : " issue");
    banner.innerHTML = `<div><b>${isRec ? "รับเข้าสำเร็จ" : "เบิกออกสำเร็จ"}:</b> [${it.brandLabel}] ${it.rmId} — ${it.name} &nbsp;|&nbsp; ${isRec ? "+" : "-"}${qty.toLocaleString()} ${it.unit} &nbsp;|&nbsp; <b>คงเหลือใหม่: ${it.stock.toLocaleString()} ${it.unit}</b>${refVal ? ` &nbsp;(เอกสาร: ${refVal})` : ""}</div><button type="button" class="sm" style="background:rgba(0,0,0,0.08);color:inherit;border:none;" onclick="switchTab('log')">ดูประวัติ (Log)</button>`;
  }
  populateSelect();
  renderAll();
}

function renderKPIs() {
  const scoped = items.filter(it => brandFilter === "all" || it.brand === brandFilter);
  let crit = 0, rop = 0, ok = 0, over = 0;
  for (const it of scoped) {
    const st = getStatus(it).key;
    if (st === "crit") crit++;
    else if (st === "rop") rop++;
    else if (st === "ok") ok++;
    else if (st === "over") over++;
  }
  document.getElementById("kpiCrit").textContent = crit;
  document.getElementById("kpiRop").textContent = rop;
  document.getElementById("kpiOk").textContent = ok;
  document.getElementById("kpiOver").textContent = over;
}

function filterByKpiStatus(statusKey) {
  const sel = document.getElementById("statusFilter");
  sel.value = sel.value === statusKey ? "all" : statusKey;
  renderTable();
  const tablePanel = document.querySelector(".table-wrap");
  if (tablePanel) tablePanel.scrollIntoView({ behavior: "smooth", block: "nearest" });
}

function syncKpiActiveState(statusKey) {
  const map = {
    crit: "kpiCardCrit",
    rop: "kpiCardRop",
    ok: "kpiCardOk",
    over: "kpiCardOver"
  };
  for (const [k, id] of Object.entries(map)) {
    const el = document.getElementById(id);
    if (el) el.classList.toggle("active-status", statusKey === k);
  }
}

function renderTable() {
  const q = (document.getElementById("searchInput").value || "").toLowerCase().trim();
  const stFilter = document.getElementById("statusFilter").value;
  syncKpiActiveState(stFilter);
  const tbody = document.getElementById("tableBody");
  const rows = items.filter(it => {
    if (brandFilter !== "all" && it.brand !== brandFilter) return false;
    const catFilter = document.getElementById("categoryFilter")?.value || "all";
    const cat = it.category || "ไม่ระบุกลุ่ม";
    if (catFilter !== "all" && cat !== catFilter) return false;
    const st = getStatus(it);
    if (stFilter !== "all" && st.key !== stFilter) return false;
    if (!q) return true;
    return `${it.brandLabel} ${it.rmId} ${cat} ${it.name}`.toLowerCase().includes(q);
  });
  tbody.innerHTML = rows.map(it => {
    const st = getStatus(it);
    const ord = evaluateOrder(it, 0);
    return `<tr>
      <td>${it.brandLabel}</td>
      <td>${it.rmId}</td>
      <td>${it.category || "-"}</td>
      <td>${it.name}</td>
      <td>${it.unit}</td>
      <td>${it.ss}</td>
      <td>${it.rop}</td>
      <td>${it.maxStock}</td>
      <td>${it.dsThresh}</td>
      <td><b>${it.stock}</b></td>
      <td>${ord.text}</td>
      <td><span class="badge ${st.cls}">${st.label}</span></td>
      <td><button class="danger sm" onclick="deleteItem('${it.uid}')">ลบ</button></td>
    </tr>`;
  }).join("");
}

function exportJSON() {
  const blob = new Blob([JSON.stringify(items, null, 2)], { type: "application/json" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = "inventory_chimma_mantra_v3_crud.json";
  a.click();
}

function exportCSV() {
  const header = ["brandLabel","rmId","name","unit","ss","rop","maxStock","dsThresh","stock"];
  const lines = [header.join(",")].concat(
    items.map(it => header.map(k => `"${String(it[k] ?? "").replace(/"/g, '""')}"`).join(","))
  );
  const blob = new Blob(["﻿" + lines.join("\n")], { type: "text/csv;charset=utf-8;" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = "inventory_chimma_mantra_v3_crud.csv";
  a.click();
}


function openAddModal() {
  const allCats = Array.from(new Set(items.map(it => it.category || "ไม่ระบุกลุ่ม"))).sort((a, b) => a.localeCompare(b, "th"));
  document.getElementById("categorySuggestions").innerHTML = allCats.map(c => `<option value="${c.replace(/"/g, '&quot;')}"></option>`).join("");
  document.getElementById("addBrand").value = brandFilter === "mantra" ? "mantra" : "freeze";
  const curCat = document.getElementById("categoryFilter")?.value;
  document.getElementById("addCategory").value = (curCat && curCat !== "all") ? curCat : (allCats[0] || "");
  document.getElementById("addModal").classList.add("open");
}

function closeAddModal() {
  document.getElementById("addModal").classList.remove("open");
}

function submitAddItem(e) {
  e.preventDefault();
  const brand = document.getElementById("addBrand").value;
  const brandLabel = brand === "freeze" ? "Chimma" : "Mantra";
  const rmId = document.getElementById("addRmId").value.trim();
  const name = document.getElementById("addName").value.trim();
  const category = document.getElementById("addCategory").value.trim() || "ไม่ระบุกลุ่ม";
  const unit = document.getElementById("addUnit").value.trim() || "หน่วย";
  if (!rmId || !name) return;

  const baseUid = `${brand}:${rmId}`;
  const uid = items.some(x => x.uid === baseUid) ? `${baseUid}-${Date.now().toString().slice(-4)}` : baseUid;
  const stock = Math.max(0, Number(document.getElementById("addStock").value || 0));
  const onOrder = 0;
  const ss = Math.max(0, Number(document.getElementById("addSs").value || 0));
  const rop = Math.max(0, Number(document.getElementById("addRop").value || 0));
  const maxStock = Math.max(0, Number(document.getElementById("addMaxStock").value || 0));
  const dsThresh = Math.max(0, Number(document.getElementById("addDsThresh").value || 0));

  items.push({
    uid, brand, brandLabel, rmId, name, category, unit,
    demandYear: Math.max(1, rop * 3),
    avgDaily: 0, leadTime: 0, eoq: 0,
    ss, rop, maxStock, maxDays: 0, dsThresh,
    stock, onOrder, orderQty: 0, overstockQty: 0,
    statusOrig: "เพิ่มใหม่"
  });

  saveItems();
  populateCategoryFilters();
  document.getElementById("itemSelect").value = uid;
  populateSelect();
  document.getElementById("itemSelect").value = uid;
  syncPoFromItem();
  renderAll();
  closeAddModal();
  e.target.reset();
}

function deleteItem(uid) {
  const it = items.find(x => x.uid === uid);
  if (!it) return;
  if (!confirm(`ยืนยันลบรายการ [${it.brandLabel}] ${it.rmId} — ${it.name} หรือไม่?`)) return;
  items = items.filter(x => x.uid !== uid);
  saveItems();
  populateCategoryFilters();
  populateSelect();
  syncPoFromItem();
  renderAll();
}

function renderAll() {
  renderKPIs();
  renderPreview();
  renderTable();
  renderLogTable();
}

populateCategoryFilters();
populateSelect();
syncPoFromItem();
renderAll();
</script>

<div id="addModal" class="modal-backdrop" onclick="if(event.target===this)closeAddModal()">
  <div class="modal">
    <div style="font-size:14.5px;font-weight:700;">เพิ่มรายการสินค้าใหม่</div>
    <div style="font-size:12px;color:var(--muted);">บันทึกข้อมูลลงในเครื่อง (localStorage) และรวมเข้ากับกลุ่ม/แบรนด์ทันที</div>
    <form onsubmit="submitAddItem(event)">
      <div class="modal-grid">
        <div>
          <div class="box-label">แบรนด์ *</div>
          <select id="addBrand" style="width:100%;" required>
            <option value="freeze">Chimma</option>
            <option value="mantra">Mantra</option>
          </select>
        </div>
        <div>
          <div class="box-label">RM ID *</div>
          <input id="addRmId" type="text" placeholder="เช่น RM-NEW01" style="width:100%;" required />
        </div>
        <div class="full">
          <div class="box-label">ชื่อรายการสินค้า *</div>
          <input id="addName" type="text" placeholder="ระบุชื่อสินค้าและสเปค" style="width:100%;" required />
        </div>
        <div>
          <div class="box-label">กลุ่มสินค้า (Category) *</div>
          <input id="addCategory" list="categorySuggestions" type="text" placeholder="เลือกหรือพิมพ์กลุ่มใหม่" style="width:100%;" required />
          <datalist id="categorySuggestions"></datalist>
        </div>
        <div>
          <div class="box-label">หน่วย *</div>
          <input id="addUnit" type="text" value="kg" style="width:100%;" required />
        </div>
        <div>
          <div class="box-label">สต็อกเริ่มต้น (คงเหลือจริง)</div>
          <input id="addStock" type="number" min="0" step="any" value="0" style="width:100%;" />
        </div>
        <div>
          <div class="box-label">Safety Stock (SS)</div>
          <input id="addSs" type="number" min="0" step="any" value="0" style="width:100%;" />
        </div>
        <div>
          <div class="box-label">Reorder Point (ROP)</div>
          <input id="addRop" type="number" min="0" step="any" value="0" style="width:100%;" />
        </div>
        <div>
          <div class="box-label">Max Stock</div>
          <input id="addMaxStock" type="number" min="0" step="any" value="0" style="width:100%;" />
        </div>
        <div>
          <div class="box-label">เกณฑ์ DS Threshold</div>
          <input id="addDsThresh" type="number" min="0" step="any" value="0" style="width:100%;" />
        </div>
      </div>
      <div class="modal-actions">
        <button type="button" onclick="closeAddModal()" style="background:#e2e8f0;color:#0f172a;border-color:#cbd5e1;">ยกเลิก</button>
        <button type="submit" class="ok">บันทึกสินค้า</button>
      </div>
    </form>
  </div>
</div>


<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
// === ตั้งค่า SUPABASE (แก้ 2 บรรทัดนี้ก่อนอัปโหลดขึ้น Netlify) ===
const SUPABASE_URL = "PASTE_YOUR_SUPABASE_URL_HERE";
const SUPABASE_ANON_KEY = "PASTE_YOUR_SUPABASE_ANON_KEY_HERE";
const SUPABASE_ENABLED = SUPABASE_URL.startsWith("http") && SUPABASE_ANON_KEY.length > 20;
const sbClient = SUPABASE_ENABLED ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;

let isCloudBusy = false;

function setCloudStatus(text, isErr = false) {
  let el = document.getElementById("cloudSyncStatus");
  if (!el) {
    const sub = document.getElementById("subtitle");
    if (sub) {
      el = document.createElement("span");
      el.id = "cloudSyncStatus";
      el.style.marginLeft = "8px";
      el.style.padding = "2px 7px";
      el.style.borderRadius = "999px";
      el.style.fontSize = "11px";
      sub.parentNode.appendChild(el);
    }
  }
  if (!el) return;
  el.textContent = text;
  el.style.background = isErr ? "#ffe4e6" : "#dcfce7";
  el.style.color = isErr ? "#9f1239" : "#166534";
}

async function loadFromCloud() {
  if (!sbClient) {
    setCloudStatus("Local Only (ยังไม่ตั้งค่า Supabase)");
    return;
  }
  try {
    const [{ data: dbItems, error: e1 }, { data: dbLogs, error: e2 }] = await Promise.all([
      sbClient.from("inventory_items").select("*"),
      sbClient.from("inventory_logs").select("*").order("id", { ascending: false }).limit(500)
    ]);
    if (e1) throw e1;
    if (e2) throw e2;

    if (dbItems && dbItems.length > 0) {
      items = dbItems.map(r => ({
        uid: r.uid,
        brand: r.brand,
        brandLabel: r.brand_label || (r.brand === "freeze" ? "Chimma" : "Mantra"),
        rmId: r.rm_id,
        name: r.name,
        category: r.category || "ไม่ระบุกลุ่ม",
        unit: r.unit || "หน่วย",
        demandYear: Number(r.demand_year || 0),
        avgDaily: Number(r.avg_daily || 0),
        leadTime: Number(r.lead_time || 0),
        eoq: Number(r.eoq || 0),
        ss: Number(r.ss || 0),
        rop: Number(r.rop || 0),
        maxStock: Number(r.max_stock || 0),
        maxDays: Number(r.max_days || 0),
        dsThresh: Number(r.ds_thresh || 0),
        stock: Number(r.stock || 0),
        onOrder: 0
      }));
      localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
    }
    if (dbLogs) {
      txLogs = dbLogs.map(l => ({
        id: l.id,
        timestamp: l.timestamp_label,
        type: l.tx_type,
        ref: l.ref,
        brandLabel: l.brand_label,
        rmId: l.rm_id,
        name: l.name,
        before: Number(l.before_qty || 0),
        qty: Number(l.qty || 0),
        after: Number(l.after_qty || 0),
        unit: l.unit
      }));
      localStorage.setItem(LOG_STORAGE_KEY, JSON.stringify(txLogs));
    }
    populateCategoryFilters();
    populateSelect();
    syncPoFromItem();
    renderAll();
    setCloudStatus("Cloud Synced (Realtime)");
  } catch (err) {
    console.error(err);
    setCloudStatus("Cloud Error (ใช้ข้อมูลเครื่องชั่วคราว)", true);
  }
}

// Override submitAddItem to upsert to Supabase
const _origSubmitAddItem = submitAddItem;
submitAddItem = async function(e) {
  if (!sbClient) return _origSubmitAddItem(e);
  e.preventDefault();
  const brand = document.getElementById("addBrand").value;
  const brandLabel = brand === "freeze" ? "Chimma" : "Mantra";
  const rmId = document.getElementById("addRmId").value.trim();
  const name = document.getElementById("addName").value.trim();
  const category = document.getElementById("addCategory").value.trim() || "ไม่ระบุกลุ่ม";
  const unit = document.getElementById("addUnit").value.trim() || "หน่วย";
  if (!rmId || !name) return;

  const baseUid = `${brand}:${rmId}`;
  const uid = items.some(x => x.uid === baseUid) ? `${baseUid}-${Date.now().toString().slice(-4)}` : baseUid;
  const stock = Math.max(0, Number(document.getElementById("addStock").value || 0));
  const ss = Math.max(0, Number(document.getElementById("addSs").value || 0));
  const rop = Math.max(0, Number(document.getElementById("addRop").value || 0));
  const maxStock = Math.max(0, Number(document.getElementById("addMaxStock").value || 0));
  const dsThresh = Math.max(0, Number(document.getElementById("addDsThresh").value || 0));

  const { error } = await sbClient.from("inventory_items").upsert({
    uid, brand, brand_label: brandLabel, rm_id: rmId, name, category, unit,
    demand_year: Math.max(1, rop * 3), avg_daily: 0, lead_time: 0, eoq: 0,
    ss, rop, max_stock: maxStock, max_days: 0, ds_thresh: dsThresh, stock
  });
  if (error) {
    alert("บันทึกขึ้น Supabase ไม่สำเร็จ: " + error.message);
    return;
  }
  closeAddModal();
  e.target.reset();
  await loadFromCloud();
};

// Override deleteItem to delete from Supabase
const _origDeleteItem = deleteItem;
deleteItem = async function(uid) {
  if (!sbClient) return _origDeleteItem(uid);
  const it = items.find(x => x.uid === uid);
  if (!it) return;
  if (!confirm(`ยืนยันลบรายการ [${it.brandLabel}] ${it.rmId} — ${it.name} หรือไม่?`)) return;
  const { error } = await sbClient.from("inventory_items").delete().eq("uid", uid);
  if (error) {
    alert("ลบใน Supabase ไม่สำเร็จ: " + error.message);
    return;
  }
  await loadFromCloud();
};

// Override applyTx to use atomic RPC on Supabase
const _origApplyTx = applyTx;
applyTx = async function() {
  if (!sbClient) return _origApplyTx();
  if (isCloudBusy) return;
  const uid = document.getElementById("itemSelect").value;
  const it = items.find(x => x.uid === uid);
  if (!it) return;
  const qty = Math.max(0, Number(document.getElementById("qtyInput").value || 0));
  if (qty <= 0) return;
  const refVal = (document.getElementById("refInput").value || "").trim();
  if (mode === "receive") {
    const evalRes = evaluateOrder(it, qty);
    if (!evalRes.ok) {
      const capName = capMode === "ds" ? "DS Threshold" : "Max Stock";
      const proceed = confirm(`รายการนี้เกินเกณฑ์ ${capName} ${evalRes.excess.toLocaleString()} ${it.unit} ยืนยันรับเข้าหรือไม่?`);
      if (!proceed) return;
    }
  }
  isCloudBusy = true;
  const nowStr = new Date().toLocaleString("th-TH", { dateStyle: "short", timeStyle: "medium" });
  const { error } = await sbClient.rpc("apply_inventory_tx", {
    p_uid: uid,
    p_mode: mode,
    p_qty: qty,
    p_ref: refVal,
    p_ts_label: nowStr
  });
  isCloudBusy = false;
  if (error) {
    alert("ทำรายการบน Supabase ไม่สำเร็จ: " + error.message);
    return;
  }
  document.getElementById("refInput").value = "";
  const banner = document.getElementById("txSummaryBanner");
  if (banner) {
    const isRec = mode === "receive";
    banner.className = "tx-summary-banner show" + (isRec ? "" : " issue");
    banner.innerHTML = `<div><b>${isRec ? "รับเข้าสำเร็จ" : "เบิกออกสำเร็จ"}:</b> [${it.brandLabel}] ${it.rmId} — ${it.name} &nbsp;|&nbsp; ${isRec ? "+" : "-"}${qty.toLocaleString()} ${it.unit}${refVal ? ` &nbsp;(เอกสาร: ${refVal})` : ""}</div><button type="button" class="sm" style="background:rgba(0,0,0,0.08);color:inherit;border:none;" onclick="switchTab('log')">ดูประวัติ (Log)</button>`;
  }
  await loadFromCloud();
};

if (sbClient) {
  loadFromCloud();
  sbClient.channel("mantra-chimma-inv")
    .on("postgres_changes", { event: "*", schema: "public", table: "inventory_items" }, () => { if (!isCloudBusy) loadFromCloud(); })
    .on("postgres_changes", { event: "INSERT", schema: "public", table: "inventory_logs" }, () => { if (!isCloudBusy) loadFromCloud(); })
    .subscribe();
} else {
  setCloudStatus("Local Only (ยังไม่ตั้งค่า Supabase)");
}
</script>

</body>
</html>
