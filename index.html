<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f47b20">
<title>ระบบแผนที่กลุ่มเปราะบาง</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Thai:wght@300;400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.4/dist/chart.umd.min.js"></script>
<style>
:root{--orange:#f47b20;--orange2:#ff9b45;--orange-pale:#fff1e5;--ink:#24252b;--muted:#858894;--line:#ececf0;--bg:#f7f7f9;--white:#fff;--green:#1e9b70;--red:#e45454;--blue:#4c82d8;--shadow:0 12px 35px rgba(33,34,40,.06)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:'IBM Plex Sans Thai',sans-serif;font-size:14px}button,input,select,textarea{font:inherit}button{cursor:pointer}.app{min-height:100vh}.sidebar{position:fixed;inset:0 auto 0 0;width:252px;background:#fff;border-right:1px solid var(--line);padding:24px 16px;z-index:20;display:flex;flex-direction:column;transition:.25s}.brand{display:flex;align-items:center;gap:11px;padding:0 10px 27px}.brand-mark{width:42px;height:42px;border-radius:14px;background:linear-gradient(145deg,#ff9d4d,#ed6811);display:grid;place-items:center;color:white;font-size:22px;box-shadow:0 7px 16px #f47b2040}.brand-name{font:800 15px Manrope,sans-serif;letter-spacing:-.5px}.brand-sub{font-size:10px;color:var(--muted);margin-top:2px}.nav-label{font-size:10px;font-weight:700;color:#b0b1b8;letter-spacing:1.2px;padding:13px 12px 8px}.nav{display:grid;gap:4px}.nav button{border:0;background:transparent;color:#737580;border-radius:11px;padding:11px 12px;text-align:left;display:flex;align-items:center;gap:12px;font-size:13px;transition:.18s}.nav button .ico{width:20px;text-align:center;font-size:17px}.nav button:hover{background:#fff7f0;color:var(--orange)}.nav button.active{background:var(--orange-pale);color:#e96e16;font-weight:700}.side-bottom{margin-top:auto;border-top:1px solid var(--line);padding:16px 8px 0}.user-mini{display:flex;align-items:center;gap:10px}.avatar{width:35px;height:35px;border-radius:50%;background:#ffe1c8;color:#c45b12;display:grid;place-items:center;font-weight:700}.user-mini b{font-size:12px}.user-mini small{display:block;color:var(--muted);font-size:10px}.main{margin-left:252px;min-height:100vh}.topbar{height:76px;background:#fff;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 34px;position:sticky;top:0;z-index:10}.crumb{color:var(--muted);font-size:12px}.crumb b{color:var(--ink);font-size:14px;margin-left:8px}.top-actions{display:flex;align-items:center;gap:13px}.date-chip{background:#f7f7f8;padding:8px 12px;border-radius:9px;color:#666;font-size:11px}.icon-btn{width:36px;height:36px;border:1px solid var(--line);background:white;border-radius:10px;color:#777}.content{padding:29px 34px 45px;max-width:1600px;margin:auto}.page-head{display:flex;justify-content:space-between;align-items:flex-start;gap:15px;margin-bottom:23px}.eyebrow{font:700 10px Manrope,sans-serif;color:var(--orange);letter-spacing:1.3px;text-transform:uppercase}.page-title{font-size:25px;font-weight:700;letter-spacing:-.5px;margin:5px 0}.page-desc{color:var(--muted);font-size:12px}.btn{border:0;border-radius:10px;padding:10px 16px;font-weight:600;font-size:12px;display:inline-flex;align-items:center;justify-content:center;gap:7px;transition:.2s}.btn-primary{background:var(--orange);color:#fff;box-shadow:0 6px 14px #f47b2030}.btn-primary:hover{background:#e96d13;transform:translateY(-1px)}.btn-light{background:#fff;border:1px solid var(--line);color:#5e606a}.btn-danger{background:#fff0f0;color:var(--red)}.grid{display:grid;gap:16px}.stats{grid-template-columns:repeat(4,minmax(0,1fr));margin-bottom:17px}.stat-card,.panel{background:#fff;border:1px solid #eeeeF1;border-radius:15px;box-shadow:var(--shadow)}.stat-card{padding:19px 20px;position:relative;overflow:hidden}.stat-top{display:flex;align-items:center;justify-content:space-between;color:var(--muted);font-size:11px}.stat-icon{width:35px;height:35px;border-radius:11px;background:var(--orange-pale);display:grid;place-items:center;font-size:17px}.stat-num{font:800 29px Manrope,sans-serif;margin:13px 0 3px;letter-spacing:-1px}.stat-foot{font-size:10px;color:var(--muted)}.stat-foot strong{color:var(--green)}.dash-grid{grid-template-columns:1.45fr 1fr;margin-bottom:17px}.panel{padding:19px 20px}.panel-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px;gap:10px}.panel-title{font-size:14px;font-weight:700}.panel-sub{font-size:10px;color:var(--muted);margin-top:3px}.chart-wrap{height:245px;position:relative}.donut-wrap{height:210px;position:relative}.legend-list{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}.legend-item{font-size:11px;color:#666;display:flex;align-items:center;gap:7px}.dot{width:8px;height:8px;border-radius:50%;display:inline-block}.bottom-grid{grid-template-columns:1.2fr .8fr}.table-wrap{overflow:auto}.table{width:100%;border-collapse:collapse;white-space:nowrap}.table th{text-align:left;font-size:10px;color:#999;font-weight:600;padding:11px 10px;border-bottom:1px solid var(--line)}.table td{font-size:11px;padding:13px 10px;border-bottom:1px solid #f1f1f3}.table tr:last-child td{border:0}.patient-name{font-weight:600;color:#333}.muted{color:var(--muted)}.pill{display:inline-flex;align-items:center;border-radius:20px;padding:4px 9px;font-size:10px;font-weight:600}.pill-red{background:#fff0ee;color:#dc5a4d}.pill-orange{background:#fff3e6;color:#dc7b20}.pill-blue{background:#edf4ff;color:#4b7cc9}.pill-green{background:#eaf8f1;color:#218c64}.pill-gray{background:#f1f1f4;color:#777}.map-layout{display:grid;grid-template-columns:minmax(0,1fr) 290px;gap:15px}.map-box{height:570px;border-radius:14px;overflow:hidden;border:1px solid var(--line);position:relative}.map-side{display:flex;flex-direction:column;gap:13px}.filter-panel{background:#fff;border:1px solid var(--line);border-radius:14px;padding:16px}.filter-title{font-weight:700;font-size:12px;margin-bottom:12px}.field{display:grid;gap:6px;margin-bottom:13px}.field label{font-size:11px;font-weight:600;color:#555}.field input,.field select,.field textarea{width:100%;border:1px solid #e5e5e9;border-radius:9px;padding:10px 11px;background:#fff;outline:none;font-size:12px;color:#333}.field input:focus,.field select:focus,.field textarea:focus{border-color:#f5a15f;box-shadow:0 0 0 3px #fff0e4}.field textarea{min-height:75px;resize:vertical}.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:0 14px}.full{grid-column:1/-1}.toolbar{display:flex;align-items:center;gap:9px;flex-wrap:wrap;margin-bottom:15px}.search{position:relative;flex:1;min-width:190px}.search input{width:100%;border:1px solid var(--line);border-radius:10px;padding:10px 12px 10px 35px;background:#fff;outline:none;font-size:12px}.search span{position:absolute;left:12px;top:8px;color:#aaa}.select-small{border:1px solid var(--line);border-radius:10px;padding:10px;background:#fff;color:#666;font-size:11px}.section{display:none}.section.active{display:block}.login-lock{min-height:calc(100vh - 76px);display:grid;place-items:center;padding:25px}.locked-card{background:#fff;border:1px solid var(--line);border-radius:18px;padding:32px;max-width:420px;text-align:center;box-shadow:var(--shadow)}.lock-icon{width:58px;height:58px;border-radius:18px;background:var(--orange-pale);display:grid;place-items:center;font-size:25px;margin:0 auto 15px}.lock-card h2{font-size:18px;margin:0 0 7px}.lock-card p{color:var(--muted);font-size:12px;line-height:1.7}.login-form{text-align:left;margin-top:20px}.notice{padding:11px 13px;border-radius:10px;background:#fff6eb;color:#a65a19;font-size:11px;line-height:1.7;margin:12px 0}.modal-backdrop{position:fixed;inset:0;background:#17191f70;z-index:50;display:none;align-items:center;justify-content:center;padding:18px}.modal-backdrop.show{display:flex}.modal{width:min(720px,100%);max-height:92vh;overflow:auto;background:#fff;border-radius:17px;box-shadow:0 25px 80px #0003}.modal-head{padding:19px 22px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center}.modal-head h3{font-size:15px;margin:0}.modal-body{padding:20px 22px}.modal-foot{padding:15px 22px;border-top:1px solid var(--line);display:flex;justify-content:flex-end;gap:8px}.close{border:0;background:#f4f4f5;width:30px;height:30px;border-radius:8px}.empty{text-align:center;padding:35px;color:#999;font-size:12px}.toast{position:fixed;right:24px;bottom:24px;background:#26272d;color:#fff;padding:12px 17px;border-radius:11px;font-size:12px;box-shadow:0 10px 30px #0002;z-index:100;opacity:0;transform:translateY(10px);transition:.25s;pointer-events:none}.toast.show{opacity:1;transform:translateY(0)}.mobile-menu{display:none}.map-legend{display:flex;gap:12px;flex-wrap:wrap;font-size:10px;color:#666;margin-top:11px}.map-legend .dot{margin-right:4px}.profile-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.info-tile{background:#f8f8fa;border-radius:10px;padding:12px}.info-tile small{display:block;color:#999;font-size:10px}.info-tile b{font-size:12px}.map-popup b{font-size:12px}.map-popup div{font-size:11px;margin-top:4px}.hidden{display:none!important}
@media(max-width:1100px){.stats{grid-template-columns:repeat(2,1fr)}.dash-grid{grid-template-columns:1fr}.bottom-grid{grid-template-columns:1fr}.map-layout{grid-template-columns:1fr}.map-side{display:grid;grid-template-columns:1fr 1fr}.map-box{height:470px}}
@media(max-width:760px){.sidebar{transform:translateX(-100%);box-shadow:10px 0 30px #0001}.sidebar.open{transform:translateX(0)}.main{margin-left:0}.topbar{height:64px;padding:0 16px}.content{padding:22px 15px 35px}.mobile-menu{display:inline-grid}.date-chip{display:none}.page-title{font-size:21px}.page-head{align-items:center}.stats{gap:10px}.stat-card{padding:14px}.stat-num{font-size:24px}.map-side{grid-template-columns:1fr}.map-box{height:420px}.form-grid{grid-template-columns:1fr}.full{grid-column:auto}.panel{padding:15px}.table th,.table td{padding:11px 8px}}
</style>
<style>
.nav button.locked{color:#999;opacity:.8}
.nav button .lock-tag{margin-left:auto;font-size:10px}
.house-number-tooltip{border:0;border-radius:6px;box-shadow:0 2px 8px #0003;font:600 11px 'IBM Plex Sans Thai',sans-serif}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar" id="sidebar">
  <div class="brand"><div class="brand-mark">✚</div><div><div class="brand-name">ระบบแผนที่กลุ่มเปราะบาง</div><div class="brand-sub">แผนที่และดูแลสุขภาพชุมชน</div></div></div>
  <div class="nav-label">WORKSPACE</div>
  <nav class="nav">
    <button class="active" data-page="dashboard"><span class="ico">▦</span> ภาพรวม</button>
    <button data-page="map" class="protected"><span class="ico">⌖</span> แผนที่กลุ่มเปราะบาง <span class="lock-tag">🔒</span></button>
    <button data-page="patients" class="protected"><span class="ico">♙</span> ทะเบียนผู้ป่วย <span class="lock-tag">🔒</span></button>
    <button data-page="visits" class="protected"><span class="ico">⌂</span> บันทึกเยี่ยมบ้าน <span class="lock-tag">🔒</span></button>
    <button data-page="assessment" class="protected"><span class="ico">☷</span> ทะเบียนผู้ได้รับประเมิน <span class="lock-tag">🔒</span></button>
    <button data-page="assistance" class="protected"><span class="ico">♡</span> ความช่วยเหลือ <span class="lock-tag">🔒</span></button>
    <div class="nav-label protected-nav-label">ANALYTICS</div>
    <button data-page="reports" class="protected"><span class="ico">▤</span> รายงานและสถิติ <span class="lock-tag">🔒</span></button>
  </nav>
  <div class="side-bottom"><div class="user-mini"><div class="avatar">VC</div><div><b id="sideUser">ผู้เยี่ยมชม</b><small id="sideRole">ยังไม่ได้เข้าสู่ระบบ</small></div></div></div>
</aside>
<main class="main">
<header class="topbar">
  <div style="display:flex;align-items:center;gap:12px"><button class="icon-btn mobile-menu" id="menuBtn">☰</button><div class="crumb">ระบบแผนที่กลุ่มเปราะบาง <b id="crumbTitle">/ ภาพรวม</b></div></div>
  <div class="top-actions"><div class="date-chip" id="today"></div><button class="icon-btn" id="loginTop" title="เข้าสู่ระบบ">♙</button><button class="btn btn-light hidden" id="logoutBtn">ออกจากระบบ</button></div>
</header>
<div class="content">
<section class="section active" id="page-dashboard">
  <div class="page-head"><div><div class="eyebrow">COMMUNITY HEALTH OVERVIEW</div><h1 class="page-title">ระบบแผนที่กลุ่มเปราะบาง</h1><div class="page-desc">ติดตามสถานการณ์และการดูแลประชากรกลุ่มเปราะบางในพื้นที่รับผิดชอบ</div></div><button class="btn btn-primary" onclick="refreshData()">↻ อัปเดตข้อมูล</button></div>
  <div class="grid stats">
    <div class="stat-card"><div class="stat-top">กลุ่มเปราะบางทั้งหมด <span class="stat-icon">♙</span></div><div class="stat-num" id="statTotal">—</div><div class="stat-foot">จำนวนทะเบียนทั้งหมด</div></div>
    <div class="stat-card"><div class="stat-top">ผู้พิการ <span class="stat-icon">♿</span></div><div class="stat-num" id="statDisabled">—</div><div class="stat-foot">ผู้มีข้อมูลความพิการ</div></div>
    <div class="stat-card"><div class="stat-top">ผู้ป่วยโรคเรื้อรัง <span class="stat-icon">♡</span></div><div class="stat-num" id="statChronic">—</div><div class="stat-foot">ผู้มีโรคเรื้อรัง</div></div>
    <div class="stat-card"><div class="stat-top">ผู้ป่วยติดเตียง <span class="stat-icon">⌂</span></div><div class="stat-num" id="statBed" >—</div><div class="stat-foot">ต้องดูแลใกล้ชิด</div></div>
  </div>
  <div class="grid dash-grid">
    <div class="panel"><div class="panel-head"><div><div class="panel-title">จำนวนกลุ่มเปราะบางรายเดือน</div><div class="panel-sub">ภาพรวมจำนวนทะเบียนที่เพิ่มในแต่ละเดือน</div></div><span class="pill pill-orange">ปีปัจจุบัน</span></div><div class="chart-wrap"><canvas id="trendChart"></canvas></div></div>
    <div class="panel"><div class="panel-head"><div><div class="panel-title">สัดส่วนประเภทผู้ป่วย</div><div class="panel-sub">จำแนกตามประเภทกลุ่มเปราะบาง</div></div></div><div class="donut-wrap"><canvas id="typeChart"></canvas></div><div class="legend-list" id="typeLegend"></div></div>
  </div>
  <div class="grid bottom-grid">
    <div class="panel"><div class="panel-head"><div><div class="panel-title">ผู้ป่วยที่เพิ่มล่าสุด</div><div class="panel-sub">รายการทะเบียนล่าสุดในระบบ</div></div><button class="btn btn-light" onclick="go('patients')">ดูทั้งหมด →</button></div><div class="table-wrap"><table class="table"><thead><tr><th>ชื่อ-สกุล</th><th>ประเภท</th><th>หมู่</th><th>ระดับติดตาม</th></tr></thead><tbody id="recentRows"><tr><td colspan="4" class="empty">เข้าสู่ระบบเพื่อดูข้อมูล</td></tr></tbody></table></div></div>
    <div class="panel"><div class="panel-head"><div><div class="panel-title">รายการติดตามเร่งด่วน</div><div class="panel-sub">ผู้ป่วยที่ควรได้รับการติดตาม</div></div><span class="pill pill-red">Priority</span></div><div id="priorityList" class="empty">เข้าสู่ระบบเพื่อดูข้อมูล</div></div>
  </div>
</section>

<section class="section" id="page-map">
  <div class="page-head"><div><div class="eyebrow">GEOGRAPHIC INFORMATION SYSTEM</div><h1 class="page-title">แผนที่กลุ่มเปราะบาง</h1><div class="page-desc">แสดงเลขที่บ้านตามพิกัดบนแผนที่ (ข้อมูลตำแหน่งแสดงหลังเข้าสู่ระบบ)</div></div><button class="btn btn-primary protected-action" onclick="openPatientModal()">＋ เพิ่มผู้ป่วย</button></div>
  <div class="map-layout">
    <div><div class="map-box" id="map"></div><div class="map-legend"><span><i class="dot" style="background:#f47b20"></i>บ้านกลุ่มเปราะบาง</span></div></div>
    <div class="map-side">
      <div class="filter-panel"><div class="filter-title">สรุปบนแผนที่</div><div id="mapSummary" style="font-size:12px;color:#777;line-height:2">ไม่มีข้อมูล</div></div>
      <div class="filter-panel"><div class="filter-title">วิธีใช้งาน</div><div style="font-size:11px;color:#888;line-height:1.8">คลิกตำแหน่งบนแผนที่เพื่อเพิ่มบ้านกลุ่มเปราะบาง ระบุเลขที่บ้านแล้วกดบันทึก ซูมเข้าเพื่อแสดงเลขที่บ้านใกล้หมุด</div></div>
    </div>
  </div>
</section>

<section class="section" id="page-patients">
  <div class="page-head"><div><div class="eyebrow">PATIENT DIRECTORY</div><h1 class="page-title">ทะเบียนกลุ่มเปราะบาง</h1><div class="page-desc">จัดการข้อมูลผู้พิการ ผู้ป่วยโรคเรื้อรัง และผู้ป่วยติดเตียง</div></div><button class="btn btn-primary" onclick="openPatientModal()">＋ เพิ่มทะเบียน</button></div>
  <div class="toolbar"><div class="search"><span>⌕</span><input id="patientSearch" placeholder="ค้นหาชื่อ เลขทะเบียน หรือหมู่บ้าน..." oninput="renderPatients()"></div><select class="select-small" id="patientType" onchange="renderPatients()"><option value="">ทุกประเภท</option><option>ผู้พิการ</option><option>ผู้ป่วยโรคเรื้อรัง</option><option>ผู้ป่วยติดเตียง</option></select><select class="select-small" id="patientRisk" onchange="renderPatients()"><option value="">ทุกระดับ</option><option>เร่งด่วน</option><option>สูง</option><option>ปานกลาง</option><option>ทั่วไป</option></select></div>
  <div class="panel"><div class="table-wrap"><table class="table"><thead><tr><th>รหัส</th><th>ชื่อ-สกุล</th><th>ประเภท</th><th>อายุ</th><th>หมู่</th><th>ระดับติดตาม</th><th>สถานะ</th><th>จัดการ</th></tr></thead><tbody id="patientRows"></tbody></table></div></div>
</section>

<section class="section" id="page-visits">
  <div class="page-head"><div><div class="eyebrow">HOME VISIT MANAGEMENT</div><h1 class="page-title">บันทึกการเยี่ยมบ้าน</h1><div class="page-desc">บันทึกกิจกรรม ผลการเยี่ยม และแผนติดตามผู้ป่วย</div></div><button class="btn btn-primary" onclick="openVisitModal()">＋ บันทึกเยี่ยมบ้าน</button></div>
  <div class="panel"><div class="table-wrap"><table class="table"><thead><tr><th>วันที่เยี่ยม</th><th>ผู้ป่วย</th><th>ผู้เยี่ยม</th><th>ผลการเยี่ยม</th><th>นัดครั้งถัดไป</th></tr></thead><tbody id="visitRows"></tbody></table></div></div>
</section>

<section class="section" id="page-assessment">
  <div class="page-head"><div><div class="eyebrow">HEALTH ASSESSMENT</div><h1 class="page-title">ทะเบียนผู้ได้รับประเมิน</h1><div class="page-desc">จัดการผลประเมิน ADL ระดับการพึ่งพิง และสถานะความเสี่ยง</div></div><button class="btn btn-primary" onclick="openAssessmentModal()">＋ เพิ่มผลประเมิน</button></div>
  <div class="panel"><div class="table-wrap"><table class="table"><thead><tr><th>วันที่</th><th>ผู้ป่วย</th><th>ADL</th><th>ระดับการพึ่งพิง</th><th>สถานะความเสี่ยง</th><th>หมายเหตุ</th><th>จัดการ</th></tr></thead><tbody id="assessmentRows"></tbody></table></div></div>
</section>

<section class="section" id="page-assistance">
  <div class="page-head"><div><div class="eyebrow">CARE & ASSISTANCE</div><h1 class="page-title">ความต้องการช่วยเหลือ</h1><div class="page-desc">ติดตามอุปกรณ์ สิ่งของ และการสนับสนุนที่ผู้ป่วยต้องการ</div></div><button class="btn btn-primary" onclick="openAssistanceModal()">＋ เพิ่มคำขอช่วยเหลือ</button></div>
  <div class="panel"><div class="table-wrap"><table class="table"><thead><tr><th>วันที่แจ้ง</th><th>ผู้ป่วย</th><th>รายการช่วยเหลือ</th><th>ความเร่งด่วน</th><th>สถานะ</th><th>จัดการ</th></tr></thead><tbody id="assistanceRows"></tbody></table></div></div>
</section>

<section class="section" id="page-reports">
  <div class="page-head"><div><div class="eyebrow">REPORTS & INSIGHTS</div><h1 class="page-title">รายงานและสถิติ</h1><div class="page-desc">สรุปข้อมูลกลุ่มเปราะบางเพื่อใช้วางแผนงานสาธารณสุข</div></div><button class="btn btn-primary" onclick="window.print()">⤓ พิมพ์ / บันทึก PDF</button></div>
  <div class="grid stats"><div class="stat-card"><div class="stat-top">ผู้ป่วยทั้งหมด</div><div class="stat-num" id="rTotal">0</div></div><div class="stat-card"><div class="stat-top">มีพิกัดบนแผนที่</div><div class="stat-num" id="rMapped">0</div></div><div class="stat-card"><div class="stat-top">เยี่ยมบ้านทั้งหมด</div><div class="stat-num" id="rVisits">0</div></div><div class="stat-card"><div class="stat-top">คำขอช่วยเหลือค้างอยู่</div><div class="stat-num" id="rPending">0</div></div></div>
  <div class="panel"><div class="panel-head"><div><div class="panel-title">สรุปรายชื่อและข้อมูลทะเบียน</div><div class="panel-sub">ดาวน์โหลดข้อมูล CSV เพื่อเปิดด้วย Excel</div></div><button class="btn btn-light" onclick="exportCSV()">ดาวน์โหลด CSV</button></div><div class="table-wrap"><table class="table"><thead><tr><th>รหัส</th><th>ชื่อ</th><th>ประเภท</th><th>หมู่</th><th>ระดับติดตาม</th></tr></thead><tbody id="reportRows"></tbody></table></div></div>
</section>
</div>
</main>
</div>

<div class="modal-backdrop" id="modalBackdrop" onclick="if(event.target===this)closeModal()"><div class="modal"><div class="modal-head"><h3 id="modalTitle">แบบฟอร์ม</h3><button class="close" onclick="closeModal()">✕</button></div><div class="modal-body" id="modalBody"></div><div class="modal-foot" id="modalFoot"></div></div></div>
<div class="toast" id="toast"></div>
<script>
// ใส่ URL ของ Google Apps Script Web App ที่ได้จากการ Deploy ในบรรทัดนี้
const GAS_URL = "https://script.google.com/macros/s/AKfycbxl4wWTfnu2JGaGKQqArv-0DfzUtZTVzUZWgZFvyFEYjvLucOuAQ8X-L5wajWYcKPGB/exec";
const DEMO_MODE = !GAS_URL.startsWith("https://script.google.com/");
const state={token:sessionStorage.getItem("vcm_token")||"",user:sessionStorage.getItem("vcm_user")||"",patients:[],visits:[],assessments:[],assistance:[],map:null,markers:[],houseMarkers:[],houseLocationsFitted:false,pendingHouseCoordinates:null,charts:{},currentPage:"dashboard"};
// Source PDF labels are reversed: 16.x is latitude and 102.x is longitude.
const HOUSE_LOCATIONS_KEY="vulnerableCareHouseLocations";
const HOUSE_LOCATIONS=[
  ["16",16.88509484590873,102.25808680057526],
  ["38",16.88283367822775,102.25765228271484],
  ["61",16.88170436754228,102.25906312465668],
  ["26",16.88240762089905,102.25814044475555],
  ["161",16.88157603635513,102.25837111473083],
  ["159",16.881647901830686,102.25765764713287],
  ["158",16.882202291722585,102.2588860988617],
  ["157",16.880498050939384,102.25828528404236],
  ["156",16.879871789919093,102.25848913192749],
  ["155",16.8803697189323,102.25834429264069],
  ["154",16.881653035077896,102.25801706314087],
  ["153",16.88145283833341,102.25934743881226],
  ["151",16.884332571067585,102.25767910480499],
  ["149",16.88233575571268,102.2588700056076],
  ["146",16.88452249842032,102.25776493549347],
  ["145",16.884635428107025,102.25759327411652],
  ["143",16.882962008560032,102.25875735282898],
  ["142",16.88084711355735,102.25936353206635],
  ["141",16.880123321234212,102.2584730386734],
  ["139",16.88185836485172,102.25742697715759],
  ["138",16.881863498093203,102.25728750228882],
  ["136",16.884009180811077,102.25881099700928],
  ["135",16.88203289498389,102.25930988788605],
  ["134",16.8817505667483,102.2593206167221],
  ["133",16.883526660985652,102.25902020931244],
  ["132",16.883978381710133,102.25819945335388],
  ["131",16.88144257182798,102.25904703140259],
  ["130",16.88170436754228,102.25730359554291],
  ["129",16.88280801215084,102.2591382265091],
  ["125",16.88407077899788,102.25857496261597],
  ["124",16.88206882763813,102.25882709026337],
  ["122",16.882931209288238,102.25913286209106],
  ["120",16.88224335757574,102.25743234157562],
  ["119",16.881853231610094,102.25851595401764],
  ["118",16.884132377164597,102.25824773311615],
  ["117",16.88405537945307,102.25803852081299],
  ["116",16.88370632276689,102.25713193416595],
  ["115",16.881853231610094,102.25840866565704],
  ["114",16.88334186583227,102.25707828998566],
  ["113",16.883788453809935,102.25893437862396],
  ["111",16.881026777888543,102.25934743881226],
  ["109",16.88190456402004,102.25717484951019],
  ["108",16.884640561273,102.25743234157562],
  ["106",16.882397354445523,102.25743234157562],
  ["104",16.882099627050604,102.25914895534515],
  ["103",16.882659148835874,102.25920796394348],
  ["102",16.882458953158274,102.25775420665741],
  ["101",16.882330622484048,102.25772738456726],
  ["100",16.8838911175635,102.25778639316559],
  ["99",16.88374225510263,102.25757718086243],
  ["97",16.883454796225273,102.25804924964905],
  ["96",16.88195076317708,102.25798487663269],
  ["95",16.882002095560512,102.25719094276428],
  ["94",16.88445063403905,102.25714266300201],
  ["93",16.883085205596934,102.25832283496857],
  ["92",16.883218668962854,102.25674033164978],
  ["90",16.884373636457344,102.25736260414124],
  ["88",16.882084227344993,102.2573733329773],
  ["87",16.881632502088234,102.25778639316559],
  ["86",16.881868631334545,102.25814580917358],
  ["85",16.880564783548586,102.2593367099762],
  ["84",16.8816094024722,102.257526218891],
  ["83",16.882874743943567,102.25672960281372],
  ["82",16.882556484412344,102.25853741168976],
  ["79",16.883316199824442,102.25862324237823],
  ["78",16.88213042645805,102.25768983364105],
  ["77",16.882089360580345,102.25823163986206],
  ["76",16.88124750811856,102.25932598114014],
  ["74",16.881488771098052,102.25776493549347],
  ["71",16.882669415275153,102.25905239582062],
  ["70",16.881611969096337,102.2582745552063],
  ["69",16.881863498093203,102.2579151391983],
  ["68",16.881853231610094,102.25869834423065],
  ["66",16.882222824650274,102.25915431976318],
  ["65",16.882346022169553,102.25912749767303],
  ["64",16.88253595152094,102.25925624370575],
  ["63",16.882915809650452,102.25892901420593],
  ["62",16.88137583952902,102.25809216499329],
  ["59",16.882346022169553,102.2593206167221],
  ["57",16.882371688309288,102.25862324237823],
  ["55",16.883675523616546,102.2577702999115],
  ["54",16.883018473878582,102.25862860679626],
  ["53",16.883778187431506,102.25810825824738],
  ["52",16.882920942863183,102.25800096988678],
  ["51",16.88366525723197,102.25728213787079],
  ["50",16.884091311722358,102.2577166557312],
  ["49",16.883244334983953,102.25888073444366],
  ["48",16.88231522279728,102.25724458694458],
  ["47",16.88185836485172,102.25749135017395],
  ["46",16.87941492606117,102.25869297981262],
  ["45",16.881945629937963,102.2577702999115],
  ["44",16.879979589095175,102.25846767425537],
  ["43",16.882412754125596,102.25699245929718],
  ["41",16.8826437491759,102.2567617893219],
  ["40",16.883218668962854,102.25762009620667],
  ["39",16.882648882396037,102.25713729858398],
  ["37",16.88385518525611,102.25849449634552],
  ["36",16.88179676594302,102.25884318351746],
  ["35",16.881504170852235,102.25812435150146],
  ["33",16.883398331037228,102.25819408893585],
  ["32",16.882202291722585,102.2593367099762],
  ["31",16.881514437354323,102.25733041763306],
  ["30",16.88283881144272,102.25756108760834],
  ["29",16.88363445807491,102.2580760717392],
  ["28",16.883346999033424,102.25831747055054],
  ["27",16.882094493815544,102.25803852081299],
  ["25",16.88268994815204,102.25790977478027],
  ["24",16.883146804085243,102.25808680057526],
  ["23",16.883264867798314,102.259122133255],
  ["22",16.882710481026706,102.25760400295258],
  ["21",16.883280267407613,102.25733041763306],
  ["20",16.882797745719095,102.25691199302673],
  ["19",16.883557460160283,102.25752890110016],
  ["17",16.884250440261276,102.25778639316559],
  ["15",16.88190456402004,102.25930988788605],
  ["14",16.883593392524354,102.25837111473083],
  ["13",16.882253624037634,102.25765228271484],
  ["12",16.88259755018845,102.25753426551819],
  ["11",16.882269023729428,102.25841403007507],
  ["10",16.883511261396453,102.25859105587006],
  ["9",16.883085205596934,102.25780248641968],
  ["8",16.881863498093203,102.25825846195221],
  ["7",16.885647406002505,102.25768767005218],
  ["6",16.884445500867923,102.25792050361633],
  ["3",16.883141670878643,102.25770056247711],
  ["1",16.883516394592988,102.25774347782135],
  ["123",16.881509304103346,102.2587251663208],
  ["150",16.881365573019387,102.25781857967377],
  ["162",16.88148363784638,102.25885391235352],
  ["2",16.883480462214262,102.25789904594421],
  ["18",16.88221769141856,102.2580760717392],
  ["121",16.883454796225273,102.256600856781],
  ["89",16.883398331037228,102.25692808628082],
  ["22/1",16.88250515217963,102.25734651088715],
  ["107",16.88294147571272,102.25742697715759],
  ["182",16.882048294693682,102.25856959819794],
  ["5",16.882648882396037,102.25832283496857]
];
function getHouseLocations(){
  try{
    return [...HOUSE_LOCATIONS,...readSavedHouseLocations()];
  }catch(error){
    console.error("ไม่สามารถอ่านตำแหน่งบ้านจาก localStorage",error);
    toast(error.message||"ไม่สามารถอ่านตำแหน่งบ้านจาก localStorage");
    return HOUSE_LOCATIONS;
  }
}
function readSavedHouseLocations(){
  const saved=localStorage.getItem(HOUSE_LOCATIONS_KEY);
  if(!saved)return [];
  const locations=JSON.parse(saved);
  if(!Array.isArray(locations))throw new Error("ข้อมูลตำแหน่งบ้านใน localStorage ไม่ถูกต้อง");
  const isCoordinate=value=>(typeof value==="number"||(typeof value==="string"&&value.trim()!==""))&&Number.isFinite(Number(value));
  const valid=locations.filter(p=>Array.isArray(p)&&p.length===3&&(typeof p[0]==="string"||typeof p[0]==="number")&&String(p[0]).trim()!==""&&isCoordinate(p[1])&&isCoordinate(p[2])&&Math.abs(Number(p[1]))<=90&&Math.abs(Number(p[2]))<=180);
  if(valid.length!==locations.length)throw new Error("พบข้อมูลตำแหน่งบ้านใน localStorage ที่ไม่ถูกต้อง");
  return valid;
}
const $=id=>document.getElementById(id);
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const fmtDate=d=>d?new Date(d).toLocaleDateString("th-TH",{day:"numeric",month:"short",year:"numeric"}):"-";
const typeColor=t=>t==="ผู้ป่วยติดเตียง"?"#e45b50":t==="ผู้พิการ"?"#f28b28":"#4c82d8";
function toast(msg){const t=$("toast");t.textContent=msg;t.classList.add("show");setTimeout(()=>t.classList.remove("show"),2800)}
function api(action,data={}){return new Promise((resolve,reject)=>{if(DEMO_MODE){setTimeout(()=>resolve(demoApi(action,data)),180);return}const cb="vcmcb_"+Date.now()+"_"+Math.floor(Math.random()*9999);const script=document.createElement("script");const timer=setTimeout(()=>{cleanup();reject(new Error("เชื่อมต่อ GAS ไม่สำเร็จ กรุณาตรวจสอบ URL และการ Deploy"))},18000);function cleanup(){clearTimeout(timer);delete window[cb];script.remove()}window[cb]=(res)=>{cleanup();if(res&&res.ok)resolve(res);else reject(new Error(res?.message||"เกิดข้อผิดพลาด"))};const params=new URLSearchParams({action,callback:cb,token:state.token,payload:JSON.stringify(data)});script.src=GAS_URL+"?"+params.toString();script.onerror=()=>{cleanup();reject(new Error("โหลดข้อมูลจาก GAS ไม่สำเร็จ"))};document.body.appendChild(script)})}
function demoApi(action,d){const p=state.patients;if(action==="login"){if(d.username==="admin"&&d.password==="1234"){state.token="DEMO";state.user="admin";return{ok:true,token:"DEMO",user:"admin"}}throw Error("ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง")}if(action==="logout")return{ok:true};if(["dashboard","listPatients","listVisits","listAssessments","listAssistance","reports"].includes(action))return{ok:true,patients:p,visits:state.visits,assessments:state.assessments,assistance:state.assistance};if(action==="savePatient"){let x={...d};if(x.id){let i=p.findIndex(a=>a.id===x.id);if(i>=0)p[i]=x}else{x.id="VCM-DEMO-"+String(Date.now()).slice(-6);x.createdAt=new Date().toISOString();p.unshift(x)}return{ok:true,patient:x}}if(action==="deletePatient"){state.patients=p.filter(x=>x.id!==d.id);return{ok:true}}if(action==="saveVisit"){state.visits.unshift({...d,id:"V"+Date.now()});return{ok:true}}if(action==="saveAssessment"){const i=d.id?state.assessments.findIndex(a=>a.id===d.id):-1;const a={...d,id:d.id||"A"+Date.now()};if(i>=0)state.assessments[i]=a;else state.assessments.unshift(a);return{ok:true,record:a}}if(action==="deleteAssessment"){state.assessments=state.assessments.filter(a=>a.id!==d.id);return{ok:true}}if(action==="saveAssistance"){state.assistance.unshift({...d,id:"S"+Date.now()});return{ok:true}}return{ok:true}}
function isLogged(){return !!state.token}
function setAuthUI(){
  $("sideUser").textContent=isLogged()?state.user:"ผู้เยี่ยมชม";
  $("sideRole").textContent=isLogged()?"เจ้าหน้าที่สาธารณสุข":"ยังไม่ได้เข้าสู่ระบบ";
  $("loginTop").classList.toggle("hidden",isLogged());
  $("logoutBtn").classList.toggle("hidden",!isLogged());
  document.querySelectorAll(".protected").forEach(b=>b.classList.toggle("locked",!isLogged()));
  document.querySelectorAll(".protected .lock-tag").forEach(tag=>tag.classList.toggle("hidden",isLogged()));
  document.querySelectorAll('.nav button[data-page]:not([data-page="dashboard"]):not([data-page="map"])').forEach(b=>b.classList.toggle("hidden",!isLogged()));
  document.querySelectorAll(".protected-nav-label").forEach(label=>label.classList.toggle("hidden",!isLogged()));
}
function go(page){
  if(page!=="dashboard"&&!isLogged()){showLogin();toast("กรุณาเข้าสู่ระบบก่อนดูข้อมูล");return}
  state.currentPage=page;
  document.querySelectorAll(".section").forEach(s=>s.classList.remove("active"));
  $("page-"+page).classList.add("active");
  document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===page));
  $("crumbTitle").textContent="/ "+({dashboard:"ภาพรวม",map:"แผนที่กลุ่มเปราะบาง",patients:"ทะเบียนผู้ป่วย",visits:"บันทึกเยี่ยมบ้าน",assessment:"ทะเบียนผู้ได้รับประเมิน",assistance:"ความช่วยเหลือ",reports:"รายงานและสถิติ"}[page]);
  $("sidebar").classList.remove("open");
  if(page==="map")setTimeout(initMap,120);
  if(page==="patients")renderPatients();
  if(page==="visits")renderVisits();
  if(page==="assessment")renderAssessments();
  if(page==="assistance")renderAssistance();
  if(page==="reports")renderReports();
}
document.querySelectorAll(".nav button").forEach(b=>b.addEventListener("click",()=>go(b.dataset.page)));
$("menuBtn").onclick=()=>$("sidebar").classList.toggle("open");$("loginTop").onclick=showLogin;$("logoutBtn").onclick=logout;
function showLogin(){openModal("เข้าสู่ระบบเจ้าหน้าที่",`<div style="text-align:center;margin-bottom:18px"><div class="lock-icon">🔐</div><b>ยินดีต้อนรับกลับ</b><div class="muted" style="font-size:11px;margin-top:5px">กรุณาเข้าสู่ระบบเพื่อเข้าถึงข้อมูลผู้ป่วย</div></div><div class="field"><label>ชื่อผู้ใช้</label><input id="loginUser" value="admin" autocomplete="username"></div><div class="field"><label>รหัสผ่าน</label><input id="loginPass" type="password" value="1234" autocomplete="current-password" onkeydown="if(event.key==='Enter')doLogin()"></div><div class="notice">บัญชีเริ่มต้นสำหรับทดสอบ: admin / 1234 กรุณาเปลี่ยนรหัสผ่านก่อนใช้งานจริง</div>`,`<button class="btn btn-light" onclick="closeModal()">ยกเลิก</button><button class="btn btn-primary" onclick="doLogin()">เข้าสู่ระบบ →</button>`)}
async function doLogin(){try{const r=await api("login",{username:$("loginUser").value.trim(),password:$("loginPass").value});state.token=r.token;state.user=r.user||"admin";sessionStorage.setItem("vcm_token",state.token);sessionStorage.setItem("vcm_user",state.user);setAuthUI();closeModal();toast("เข้าสู่ระบบสำเร็จ");await refreshData();go("map")}catch(e){toast(e.message)}}
async function logout(){try{await api("logout",{})}catch(e){}state.token="";state.user="";sessionStorage.removeItem("vcm_token");sessionStorage.removeItem("vcm_user");setAuthUI();state.patients=[];state.visits=[];state.assessments=[];state.assistance=[];if(state.map)renderMapMarkers();closeModal();go("dashboard");renderDashboard();toast("ออกจากระบบแล้ว")}
function openModal(title,body,foot){$("modalTitle").textContent=title;$("modalBody").innerHTML=body;$("modalFoot").innerHTML=foot;$("modalBackdrop").classList.add("show")}
function closeModal(){$("modalBackdrop").classList.remove("show");state.pendingHouseCoordinates=null}
function patientForm(p={}){return `<form id="patientForm" onsubmit="event.preventDefault();savePatientForm()"><input type="hidden" id="p_id" value="${esc(p.id||"")}"><div class="form-grid">
<div class="field"><label>ชื่อ-สกุล *</label><input id="p_name" required value="${esc(p.name||"")}" placeholder="ชื่อ นามสกุล"></div>
<div class="field"><label>เลขประจำตัวประชาชน / รหัสอ้างอิง</label><input id="p_ref" value="${esc(p.refNo||"")}" placeholder="ควรใช้รหัสอ้างอิงแทนเลขบัตร"></div>
<div class="field"><label>ประเภทกลุ่มเปราะบาง *</label><select id="p_type" required><option ${p.type==="ผู้พิการ"?"selected":""}>ผู้พิการ</option><option ${p.type==="ผู้ป่วยโรคเรื้อรัง"?"selected":""}>ผู้ป่วยโรคเรื้อรัง</option><option ${p.type==="ผู้ป่วยติดเตียง"?"selected":""}>ผู้ป่วยติดเตียง</option></select></div>
<div class="field"><label>เพศ</label><select id="p_gender"><option value="">ไม่ระบุ</option><option ${p.gender==="ชาย"?"selected":""}>ชาย</option><option ${p.gender==="หญิง"?"selected":""}>หญิง</option><option ${p.gender==="อื่นๆ"?"selected":""}>อื่นๆ</option></select></div>
<div class="field"><label>วันเกิด</label><input id="p_birth" type="date" value="${esc(p.birthDate||"")}"></div>
<div class="field"><label>เบอร์โทรศัพท์</label><input id="p_phone" value="${esc(p.phone||"")}"></div>
<div class="field"><label>บ้านเลขที่</label><input id="p_house" value="${esc(p.houseNo||"")}"></div>
<div class="field"><label>หมู่ที่</label><input id="p_village" value="${esc(p.village||"")}" placeholder="เช่น 4"></div>
<div class="field"><label>ตำบล</label><input id="p_subdistrict" value="${esc(p.subdistrict||"")}"></div>
<div class="field"><label>อำเภอ</label><input id="p_district" value="${esc(p.district||"")}"></div>
<div class="field"><label>จังหวัด</label><input id="p_province" value="${esc(p.province||"ขอนแก่น")}"></div>
<div class="field"><label>ระดับติดตาม</label><select id="p_risk"><option ${p.risk==="เร่งด่วน"?"selected":""}>เร่งด่วน</option><option ${p.risk==="สูง"?"selected":""}>สูง</option><option ${p.risk==="ปานกลาง"?"selected":""}>ปานกลาง</option><option ${!p.risk||p.risk==="ทั่วไป"?"selected":""}>ทั่วไป</option></select></div>
<div class="field"><label>โรคประจำตัว / รายละเอียดความพิการ</label><input id="p_condition" value="${esc(p.condition||"")}" placeholder="ระบุโรคหรือประเภทความพิการ"></div>
<div class="field"><label>ADL (คะแนน)</label><input id="p_adl" type="number" min="0" max="20" value="${esc(p.adl||"")}" placeholder="0-20"></div>
<div class="field"><label>ผู้ดูแล</label><input id="p_caregiver" value="${esc(p.caregiver||"")}"></div>
<div class="field"><label>เบอร์ผู้ดูแล</label><input id="p_caregiverPhone" value="${esc(p.caregiverPhone||"")}"></div>
<div class="field"><label>Latitude *</label><input id="p_lat" type="number" step="any" value="${esc(p.lat||"")}" placeholder="เช่น 16.05"></div>
<div class="field"><label>Longitude *</label><input id="p_lng" type="number" step="any" value="${esc(p.lng||"")}" placeholder="เช่น 102.73"></div>
<div class="field full"><button type="button" class="btn btn-light" onclick="useMyLocation()">◎ ใช้ตำแหน่งปัจจุบัน</button><small class="muted">ต้องอนุญาตการเข้าถึงตำแหน่งจากเบราว์เซอร์</small></div>
<div class="field full"><label>หมายเหตุ / ความต้องการช่วยเหลือ</label><textarea id="p_note">${esc(p.note||"")}</textarea></div>
</div></form>`}
function openPatientModal(id){if(!isLogged()){showLogin();return}const p=id?state.patients.find(x=>x.id===id)||{}:{};openModal(id?"แก้ไขข้อมูลผู้ป่วย":"เพิ่มทะเบียนกลุ่มเปราะบาง",patientForm(p),`<button class="btn btn-light" onclick="closeModal()">ยกเลิก</button><button class="btn btn-primary" onclick="savePatientForm()">บันทึกข้อมูล</button>`)}
function useMyLocation(){if(!navigator.geolocation){toast("อุปกรณ์ไม่รองรับ GPS");return}navigator.geolocation.getCurrentPosition(pos=>{$("p_lat").value=pos.coords.latitude.toFixed(7);$("p_lng").value=pos.coords.longitude.toFixed(7);toast("บันทึกพิกัดแล้ว")},()=>toast("ไม่สามารถอ่านตำแหน่งได้ กรุณาอนุญาต GPS"),{enableHighAccuracy:true,timeout:12000})}
async function savePatientForm(){const v=id=>$(id).value.trim();const d={id:v("p_id"),name:v("p_name"),refNo:v("p_ref"),type:v("p_type"),gender:v("p_gender"),birthDate:v("p_birth"),phone:v("p_phone"),houseNo:v("p_house"),village:v("p_village"),subdistrict:v("p_subdistrict"),district:v("p_district"),province:v("p_province"),risk:v("p_risk"),condition:v("p_condition"),adl:v("p_adl"),caregiver:v("p_caregiver"),caregiverPhone:v("p_caregiverPhone"),lat:v("p_lat"),lng:v("p_lng"),note:v("p_note")};if(!d.name||!d.lat||!d.lng){toast("กรุณากรอกชื่อและพิกัดบ้าน");return}if(Math.abs(+d.lat)>90||Math.abs(+d.lng)>180){toast("พิกัดไม่ถูกต้อง");return}try{await api("savePatient",d);closeModal();await refreshData();toast("บันทึกข้อมูลเรียบร้อย")}catch(e){toast(e.message)}}
async function deletePatient(id){if(!confirm("ยืนยันลบทะเบียนนี้?"))return;try{await api("deletePatient",{id});await refreshData();toast("ลบข้อมูลแล้ว")}catch(e){toast(e.message)}}
function riskPill(r){return `<span class="pill ${r==="เร่งด่วน"?"pill-red":r==="สูง"?"pill-orange":r==="ปานกลาง"?"pill-blue":"pill-green"}">${esc(r||"ทั่วไป")}</span>`}
function renderPatients(){const q=($("patientSearch")?.value||"").toLowerCase(),t=$("patientType")?.value||"",r=$("patientRisk")?.value||"";const rows=state.patients.filter(p=>(!q||[p.name,p.id,p.village,p.houseNo].join(" ").toLowerCase().includes(q))&&(!t||p.type===t)&&(!r||p.risk===r));$("patientRows").innerHTML=rows.length?rows.map(p=>`<tr><td>${esc(p.id)}</td><td><span class="patient-name">${esc(p.name)}</span><br><span class="muted">${esc(p.houseNo||"-")}</span></td><td><span class="pill pill-orange">${esc(p.type)}</span></td><td>${age(p.birthDate)}</td><td>${esc(p.village||"-")}</td><td>${riskPill(p.risk)}</td><td><span class="pill ${p.followStatus==="ติดตามแล้ว"?"pill-green":"pill-gray"}">${esc(p.followStatus||"รอติดตาม")}</span></td><td><button class="btn btn-light" onclick="openPatientModal('${esc(p.id)}')">แก้ไข</button> <button class="btn btn-danger" onclick="deletePatient('${esc(p.id)}')">ลบ</button></td></tr>`).join(""):`<tr><td colspan="8" class="empty">ไม่พบข้อมูลผู้ป่วย</td></tr>`}
function age(b){if(!b)return"-";return Math.max(0,Math.floor((Date.now()-new Date(b).getTime())/31557600000))+" ปี"}
function initMap(){
  if(!isLogged()){showLogin();toast("กรุณาเข้าสู่ระบบก่อนดูแผนที่");return}
  if(state.map){state.map.invalidateSize();renderMapMarkers();return}
  state.map=L.map("map").setView([16.05,102.73],11);
  L.tileLayer("https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",{maxZoom:19,attribution:'Imagery &copy; Esri, Vantor, Earthstar Geographics, and the GIS User Community'}).addTo(state.map);
  L.tileLayer("https://services.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}",{maxZoom:19,attribution:'Labels &copy; Esri, HERE, Garmin, &copy; OpenStreetMap contributors, and the GIS user community'}).addTo(state.map);
  state.map.on("zoomend",updateHouseLabels);
  state.map.on("click",event=>{
    if(!isLogged()){showLogin();toast("กรุณาเข้าสู่ระบบก่อนเพิ่มตำแหน่งบ้าน");return}
    state.pendingHouseCoordinates=[event.latlng.lat,event.latlng.lng];
    openModal("เพิ่มบ้านกลุ่มเปราะบาง",`<form id="houseLocationForm" onsubmit="event.preventDefault();saveHouseLocation()"><div class="field"><label for="houseLocationNumber">บ้านเลขที่ *</label><input id="houseLocationNumber" required maxlength="40" autocomplete="off" placeholder="กรอกเลขที่บ้าน"></div></form>`,`<button class="btn btn-light" onclick="closeModal()">ยกเลิก</button><button class="btn btn-primary" onclick="saveHouseLocation()">บันทึกหมุด</button>`);
    $("houseLocationNumber").focus();
  });
  renderMapMarkers();
}
function updateHouseLabels(){
  if(!state.map)return;
  const show=state.map.getZoom()>=17;
  state.houseMarkers.forEach(marker=>{if(show)marker.openTooltip();else marker.closeTooltip()});
}
function renderMapMarkers(){
  if(!state.map)return;
  state.markers.forEach(marker=>state.map.removeLayer(marker));
  state.markers=[];
  state.houseMarkers.forEach(marker=>state.map.removeLayer(marker));
  state.houseMarkers=[];
  if(!isLogged()){
    $("mapSummary").textContent="กรุณาเข้าสู่ระบบเพื่อดูแผนที่";
    return;
  }
  const locations=getHouseLocations();
  locations.forEach(([houseNo,latitude,longitude])=>{
    const lat=Number(latitude),lng=Number(longitude),number=String(houseNo);
    const marker=L.circleMarker([lat,lng],{radius:6,color:"#fff",weight:2,fillColor:"#f47b20",fillOpacity:1,bubblingMouseEvents:false}).addTo(state.map);
    marker.bindTooltip(esc(number),{permanent:false,direction:"top",offset:[0,-5],className:"house-number-tooltip"});
    marker.bindPopup(`<div class="map-popup"><b>บ้านเลขที่ ${esc(number)}</b></div>`);
    state.houseMarkers.push(marker);
  });
  updateHouseLabels();
  if(!state.houseLocationsFitted&&locations.length){
    state.map.fitBounds(L.latLngBounds(locations.map(([,lat,lng])=>[Number(lat),Number(lng)])),{padding:[24,24],maxZoom:17});
    state.houseLocationsFitted=true;
  }
  $("mapSummary").textContent=`แสดงบ้านกลุ่มเปราะบาง ${locations.length} หลัง`;
}
function saveHouseLocation(){
  if(!isLogged()){toast("กรุณาเข้าสู่ระบบก่อนเพิ่มตำแหน่งบ้าน");return}
  const houseNo=$("houseLocationNumber").value.trim();
  const coordinates=state.pendingHouseCoordinates;
  if(!houseNo){toast("กรุณากรอกบ้านเลขที่");return}
  if(!coordinates||!Number.isFinite(coordinates[0])||!Number.isFinite(coordinates[1])){toast("ไม่พบพิกัดตำแหน่งที่เลือก");return}
  try{
    const locations=readSavedHouseLocations();
    locations.push([houseNo,coordinates[0],coordinates[1]]);
    localStorage.setItem(HOUSE_LOCATIONS_KEY,JSON.stringify(locations));
  }catch(error){
    console.error("ไม่สามารถบันทึกตำแหน่งบ้านลง localStorage",error);
    toast(error.message||"ไม่สามารถบันทึกตำแหน่งบ้านได้");
    return;
  }
  state.pendingHouseCoordinates=null;
  closeModal();
  renderMapMarkers();
  toast("บันทึกหมุดบ้านเรียบร้อย");
}
function openVisitModal(){const opts=state.patients.map(p=>`<option value="${esc(p.id)}">${esc(p.name)} (${esc(p.type)})</option>`).join("");openModal("บันทึกการเยี่ยมบ้าน",`<div class="form-grid"><div class="field"><label>ผู้ป่วย *</label><select id="v_patient">${opts}</select></div><div class="field"><label>วันที่เยี่ยม *</label><input type="date" id="v_date" value="${new Date().toISOString().slice(0,10)}"></div><div class="field"><label>ผู้เยี่ยม</label><input id="v_staff" value="${esc(state.user)}"></div><div class="field"><label>ผลการเยี่ยม</label><select id="v_result"><option>เยี่ยมตามแผน</option><option>พบปัญหาต้องติดตาม</option><option>ไม่พบผู้ป่วย</option><option>ส่งต่อ</option></select></div><div class="field full"><label>รายละเอียดการเยี่ยม</label><textarea id="v_detail"></textarea></div><div class="field"><label>วันนัดครั้งถัดไป</label><input type="date" id="v_next"></div><div class="field"><label>สถานะหลังเยี่ยม</label><select id="v_status"><option>ติดตามแล้ว</option><option>รอติดตาม</option></select></div></div>`,`<button class="btn btn-light" onclick="closeModal()">ยกเลิก</button><button class="btn btn-primary" onclick="saveVisit()">บันทึก</button>`)}
async function saveVisit(){const d={patientId:$("v_patient").value,date:$("v_date").value,staff:$("v_staff").value,result:$("v_result").value,detail:$("v_detail").value,nextDate:$("v_next").value,status:$("v_status").value};try{await api("saveVisit",d);closeModal();await refreshData();toast("บันทึกการเยี่ยมบ้านแล้ว")}catch(e){toast(e.message)}}
function renderVisits(){$("visitRows").innerHTML=state.visits.length?state.visits.map(v=>{const p=state.patients.find(x=>x.id===v.patientId);return `<tr><td>${fmtDate(v.date)}</td><td>${esc(p?.name||v.patientName||"-")}</td><td>${esc(v.staff||"-")}</td><td>${esc(v.result||"-")}</td><td>${fmtDate(v.nextDate)}</td></tr>`}).join(""):`<tr><td colspan="5" class="empty">ยังไม่มีประวัติการเยี่ยมบ้าน</td></tr>`}
function openAssessmentModal(id){if(!isLogged()){showLogin();return}const a=id?state.assessments.find(x=>x.id===id)||{}:{};const opts=state.patients.map(p=>`<option value="${esc(p.id)}" ${a.patientId===p.id?"selected":""}>${esc(p.name)}</option>`).join("");openModal(id?"แก้ไขผลประเมิน":"เพิ่มผลประเมิน",`<input type="hidden" id="a_id" value="${esc(a.id||"")}"><input type="hidden" id="a_createdAt" value="${esc(a.createdAt||"")}"><div class="form-grid"><div class="field"><label>ผู้ป่วย *</label><select id="a_patient" required>${opts}</select></div><div class="field"><label>วันที่ประเมิน</label><input id="a_date" type="date" value="${esc(a.date||new Date().toISOString().slice(0,10))}"></div><div class="field"><label>คะแนน ADL (0-20)</label><input id="a_adl" type="number" min="0" max="20" value="${esc(a.adl||"")}"></div><div class="field"><label>ระดับการพึ่งพิง</label><select id="a_level"><option ${a.level==="ช่วยเหลือตนเองได้"?"selected":""}>ช่วยเหลือตนเองได้</option><option ${a.level==="พึ่งพิงเล็กน้อย"?"selected":""}>พึ่งพิงเล็กน้อย</option><option ${a.level==="พึ่งพิงปานกลาง"?"selected":""}>พึ่งพิงปานกลาง</option><option ${a.level==="พึ่งพิงมาก"?"selected":""}>พึ่งพิงมาก</option></select></div><div class="field"><label>สถานะความเสี่ยง</label><select id="a_risk"><option ${!a.risk||a.risk==="ทั่วไป"?"selected":""}>ทั่วไป</option><option ${a.risk==="ปานกลาง"?"selected":""}>ปานกลาง</option><option ${a.risk==="สูง"?"selected":""}>สูง</option><option ${a.risk==="เร่งด่วน"?"selected":""}>เร่งด่วน</option></select></div><div class="field"><label>ผู้ประเมิน</label><input id="a_staff" value="${esc(a.staff||state.user)}"></div><div class="field full"><label>หมายเหตุ</label><textarea id="a_note">${esc(a.note||"")}</textarea></div></div>`,`<button class="btn btn-light" onclick="closeModal()">ยกเลิก</button><button class="btn btn-primary" onclick="saveAssessment()">บันทึก</button>`)}
async function saveAssessment(){const d={id:$("a_id").value,createdAt:$("a_createdAt").value,patientId:$("a_patient").value,date:$("a_date").value,adl:$("a_adl").value,level:$("a_level").value,risk:$("a_risk").value,staff:$("a_staff").value,note:$("a_note").value};if(!d.patientId){toast("กรุณาเลือกผู้ป่วย");return}try{await api("saveAssessment",d);closeModal();await refreshData();toast("บันทึกผลประเมินแล้ว")}catch(e){toast(e.message)}}
async function deleteAssessment(id){if(!confirm("ยืนยันลบผลประเมินนี้?"))return;try{await api("deleteAssessment",{id});await refreshData();toast("ลบผลประเมินแล้ว")}catch(e){toast(e.message)}}
function renderAssessments(){$("assessmentRows").innerHTML=state.assessments.length?state.assessments.map(a=>{const p=state.patients.find(x=>x.id===a.patientId);return `<tr><td>${fmtDate(a.date)}</td><td>${esc(p?.name||"-")}</td><td>${esc(a.adl||"-")}</td><td>${esc(a.level||"-")}</td><td>${riskPill(a.risk)}</td><td>${esc(a.note||"-")}</td><td><button class="btn btn-light" onclick="openAssessmentModal('${esc(a.id)}')">แก้ไข</button> <button class="btn btn-danger" onclick="deleteAssessment('${esc(a.id)}')">ลบ</button></td></tr>`}).join(""):`<tr><td colspan="7" class="empty">ยังไม่มีผลประเมิน</td></tr>`}
function openAssistanceModal(){const opts=state.patients.map(p=>`<option value="${esc(p.id)}">${esc(p.name)}</option>`).join("");openModal("เพิ่มคำขอความช่วยเหลือ",`<div class="form-grid"><div class="field"><label>ผู้ป่วย *</label><select id="s_patient">${opts}</select></div><div class="field"><label>วันที่แจ้ง</label><input id="s_date" type="date" value="${new Date().toISOString().slice(0,10)}"></div><div class="field"><label>รายการช่วยเหลือ *</label><select id="s_item"><option>รถเข็น</option><option>เตียงผู้ป่วย</option><option>ที่นอนลม</option><option>ผ้าอ้อมผู้ใหญ่</option><option>อุปกรณ์ทำแผล</option><option>อาหาร/สิ่งของจำเป็น</option><option>การสนับสนุนทางสังคม</option><option>อื่นๆ</option></select></div><div class="field"><label>ความเร่งด่วน</label><select id="s_urgency"><option>เร่งด่วน</option><option>สูง</option><option>ปานกลาง</option><option>ทั่วไป</option></select></div><div class="field full"><label>รายละเอียด</label><textarea id="s_detail"></textarea></div></div>`,`<button class="btn btn-light" onclick="closeModal()">ยกเลิก</button><button class="btn btn-primary" onclick="saveAssistance()">บันทึก</button>`)}
async function saveAssistance(){const d={patientId:$("s_patient").value,date:$("s_date").value,item:$("s_item").value,urgency:$("s_urgency").value,detail:$("s_detail").value,status:"รอดำเนินการ"};try{await api("saveAssistance",d);closeModal();await refreshData();toast("เพิ่มคำขอช่วยเหลือแล้ว")}catch(e){toast(e.message)}}
async function updateAssistance(id){const a=state.assistance.find(x=>x.id===id);const next=a.status==="รอดำเนินการ"?"ดำเนินการแล้ว":"รอดำเนินการ";try{await api("updateAssistance",{id,status:next});await refreshData();toast("อัปเดตสถานะแล้ว")}catch(e){toast(e.message)}}
function renderAssistance(){$("assistanceRows").innerHTML=state.assistance.length?state.assistance.map(a=>{const p=state.patients.find(x=>x.id===a.patientId);return `<tr><td>${fmtDate(a.date)}</td><td>${esc(p?.name||"-")}</td><td>${esc(a.item)}</td><td>${riskPill(a.urgency)}</td><td><span class="pill ${a.status==="ดำเนินการแล้ว"?"pill-green":"pill-orange"}">${esc(a.status)}</span></td><td><button class="btn btn-light" onclick="updateAssistance('${esc(a.id)}')">เปลี่ยนสถานะ</button></td></tr>`}).join(""):`<tr><td colspan="6" class="empty">ยังไม่มีรายการช่วยเหลือ</td></tr>`}
function renderReports(){$("rTotal").textContent=state.patients.length;$("rMapped").textContent=state.patients.filter(p=>p.lat&&p.lng).length;$("rVisits").textContent=state.visits.length;$("rPending").textContent=state.assistance.filter(a=>a.status!=="ดำเนินการแล้ว").length;$("reportRows").innerHTML=state.patients.map(p=>`<tr><td>${esc(p.id)}</td><td>${esc(p.name)}</td><td>${esc(p.type)}</td><td>${esc(p.village||"-")}</td><td>${riskPill(p.risk)}</td></tr>`).join("")||'<tr><td colspan="5" class="empty">ไม่มีข้อมูล</td></tr>'}
function exportCSV(){const rows=[["รหัส","ชื่อ","ประเภท","เพศ","วันเกิด","บ้านเลขที่","หมู่","ตำบล","อำเภอ","จังหวัด","ระดับติดตาม","โรค/ความพิการ","Latitude","Longitude"],...state.patients.map(p=>[p.id,p.name,p.type,p.gender,p.birthDate,p.houseNo,p.village,p.subdistrict,p.district,p.province,p.risk,p.condition,p.lat,p.lng])];const csv="\uFEFF"+rows.map(r=>r.map(x=>'"'+String(x??"").replace(/"/g,'""')+'"').join(",")).join("\n");const a=document.createElement("a");a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv;charset=utf-8"}));a.download="Vulnerable_Care_Map.csv";a.click();URL.revokeObjectURL(a.href)}
function renderDashboard(){const p=state.patients;$("statTotal").textContent=p.length;$("statDisabled").textContent=p.filter(x=>x.type==="ผู้พิการ").length;$("statChronic").textContent=p.filter(x=>x.type==="ผู้ป่วยโรคเรื้อรัง").length;$("statBed").textContent=p.filter(x=>x.type==="ผู้ป่วยติดเตียง").length;$("recentRows").innerHTML=isLogged()?(p.slice(0,5).map(x=>`<tr><td class="patient-name">${esc(x.name)}</td><td>${esc(x.type)}</td><td>${esc(x.village||"-")}</td><td>${riskPill(x.risk)}</td></tr>`).join("")||'<tr><td colspan="4" class="empty">ยังไม่มีข้อมูล</td></tr>'):'<tr><td colspan="4" class="empty">เข้าสู่ระบบเพื่อดูข้อมูล</td></tr>';$("priorityList").innerHTML=isLogged()?(p.filter(x=>["เร่งด่วน","สูง"].includes(x.risk)).slice(0,5).map(x=>`<div style="display:flex;justify-content:space-between;align-items:center;padding:9px 0;border-bottom:1px solid #f1f1f3"><div><b style="font-size:11px">${esc(x.name)}</b><div class="muted" style="font-size:10px">${esc(x.type)} · หมู่ ${esc(x.village||"-")}</div></div>${riskPill(x.risk)}</div>`).join("")||'<div class="empty">ไม่มีรายการเร่งด่วน</div>'):'เข้าสู่ระบบเพื่อดูข้อมูล';drawCharts()}
function drawCharts(){if(typeof Chart==="undefined")return;const counts=["ผู้พิการ","ผู้ป่วยโรคเรื้อรัง","ผู้ป่วยติดเตียง"].map(t=>state.patients.filter(p=>p.type===t).length);if(state.charts.type)state.charts.type.destroy();state.charts.type=new Chart($("typeChart"),{type:"doughnut",data:{labels:["ผู้พิการ","โรคเรื้อรัง","ติดเตียง"],datasets:[{data:counts,backgroundColor:["#f28b28","#4c82d8","#e45b50"],borderWidth:0,hoverOffset:5}]},options:{responsive:true,maintainAspectRatio:false,cutout:"72%",plugins:{legend:{display:false}}}});$("typeLegend").innerHTML=[["ผู้พิการ","#f28b28",counts[0]],["โรคเรื้อรัง","#4c82d8",counts[1]],["ติดเตียง","#e45b50",counts[2]]].map(x=>`<div class="legend-item"><i class="dot" style="background:${x[1]}"></i>${x[0]} <b style="margin-left:auto;color:#333">${x[2]}</b></div>`).join("");if(state.charts.trend)state.charts.trend.destroy();const months=["ม.ค.","ก.พ.","มี.ค.","เม.ย.","พ.ค.","มิ.ย.","ก.ค.","ส.ค.","ก.ย.","ต.ค.","พ.ย.","ธ.ค."];const vals=months.map((_,i)=>state.patients.filter(p=>{const d=new Date(p.createdAt||p.birthDate||0);return d.getMonth()===i&&d.getFullYear()===new Date().getFullYear()}).length);state.charts.trend=new Chart($("trendChart"),{type:"bar",data:{labels:months,datasets:[{data:vals,backgroundColor:"#f8a15c",borderRadius:6,maxBarThickness:25}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{grid:{display:false},ticks:{font:{family:"IBM Plex Sans Thai",size:10}}},y:{beginAtZero:true,ticks:{precision:0,font:{size:10}},grid:{color:"#f1f1f3"}}}}})}
async function refreshData(){if(!isLogged()){renderDashboard();return}try{const r=await api("dashboard");state.patients=r.patients||[];state.visits=r.visits||[];state.assessments=r.assessments||[];state.assistance=r.assistance||[];renderDashboard();if(state.currentPage==="map")renderMapMarkers();if(state.currentPage==="patients")renderPatients();if(state.currentPage==="visits")renderVisits();if(state.currentPage==="assessment")renderAssessments();if(state.currentPage==="assistance")renderAssistance();if(state.currentPage==="reports")renderReports()}catch(e){toast(e.message)}}
$("today").textContent=new Date().toLocaleDateString("th-TH",{weekday:"short",day:"numeric",month:"short",year:"numeric"});setAuthUI();renderDashboard();if(state.token){refreshData()}else{go("dashboard")}
</script>
</body>
</html>
