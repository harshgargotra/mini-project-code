<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BloodLink AI – Smart Donor Matching System</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Syne:wght@400;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --red: #DC2626; --red-dark: #991B1B; --red-light: #FEF2F2; --red-mid: #FCA5A5;
    --dark: #0F0F0F; --card: #1A1A1A; --card2: #242424; --border: rgba(255,255,255,0.08);
    --text: #F5F5F5; --muted: #888; --muted2: #555;
    --green: #10B981; --amber: #F59E0B; --blue: #3B82F6;
    --font: 'Space Grotesk', sans-serif; --display: 'Syne', sans-serif;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { background: var(--dark); color: var(--text); font-family: var(--font); min-height: 100vh; }

  /* NAV */
  nav { display: flex; align-items: center; justify-content: space-between; padding: 1rem 2rem; border-bottom: 1px solid var(--border); position: sticky; top: 0; background: rgba(15,15,15,0.95); backdrop-filter: blur(10px); z-index: 100; }
  .logo { font-family: var(--display); font-size: 1.4rem; font-weight: 800; }
  .logo span { color: var(--red); }
  .nav-tabs { display: flex; gap: 4px; background: var(--card); border-radius: 10px; padding: 4px; }
  .tab-btn { padding: 6px 16px; border: none; background: transparent; color: var(--muted); cursor: pointer; border-radius: 7px; font-family: var(--font); font-size: 0.85rem; font-weight: 500; transition: all 0.2s; }
  .tab-btn.active { background: var(--red); color: white; }
  .status-dot { width: 8px; height: 8px; background: var(--green); border-radius: 50%; display: inline-block; margin-right: 6px; animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }
  .nav-right { display: flex; align-items: center; gap: 8px; font-size: 0.8rem; color: var(--muted); }

  /* PAGES */
  .page { display: none; padding: 2rem; max-width: 1100px; margin: 0 auto; }
  .page.active { display: block; }

  /* HERO */
  .hero { text-align: center; padding: 3rem 0 2rem; }
  .hero h1 { font-family: var(--display); font-size: 3.2rem; font-weight: 800; line-height: 1.1; }
  .hero h1 em { color: var(--red); font-style: normal; }
  .hero p { color: var(--muted); margin-top: 1rem; font-size: 1.05rem; max-width: 540px; margin-left: auto; margin-right: auto; }
  .hero-btns { display: flex; gap: 12px; justify-content: center; margin-top: 2rem; }
  .btn { padding: 12px 28px; border-radius: 10px; font-family: var(--font); font-weight: 600; cursor: pointer; font-size: 0.9rem; border: none; transition: all 0.2s; }
  .btn-red { background: var(--red); color: white; }
  .btn-red:hover { background: var(--red-dark); transform: translateY(-1px); }
  .btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }
  .btn-outline:hover { border-color: rgba(255,255,255,0.3); }

  /* STATS BAR */
  .stats-bar { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin: 2rem 0; }
  .stat-card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 1.2rem; text-align: center; }
  .stat-card .num { font-family: var(--display); font-size: 2rem; font-weight: 800; color: var(--red); }
  .stat-card .lbl { font-size: 0.78rem; color: var(--muted); margin-top: 4px; }

  /* SECTIONS */
  .section-title { font-family: var(--display); font-size: 1.4rem; font-weight: 700; margin-bottom: 1.2rem; }
  .section-title span { color: var(--red); }

  /* DONOR TABLE */
  .table-wrap { background: var(--card); border: 1px solid var(--border); border-radius: 14px; overflow: hidden; }
  table { width: 100%; border-collapse: collapse; }
  th { background: var(--card2); padding: 12px 16px; text-align: left; font-size: 0.78rem; font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: 0.05em; }
  td { padding: 12px 16px; font-size: 0.88rem; border-top: 1px solid var(--border); }
  tr:hover td { background: rgba(255,255,255,0.02); }
  .blood-badge { display: inline-block; background: var(--red); color: white; border-radius: 6px; padding: 2px 10px; font-size: 0.8rem; font-weight: 700; }
  .avail-badge { display: inline-block; border-radius: 20px; padding: 3px 10px; font-size: 0.75rem; font-weight: 600; }
  .avail-yes { background: rgba(16,185,129,0.15); color: var(--green); }
  .avail-no { background: rgba(239,68,68,0.1); color: #F87171; }
  .score-bar { height: 6px; background: var(--card2); border-radius: 3px; width: 80px; overflow: hidden; }
  .score-fill { height: 100%; border-radius: 3px; background: var(--green); }

  /* FORM */
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-group label { font-size: 0.8rem; font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: 0.04em; }
  .form-group input, .form-group select { background: var(--card); border: 1px solid var(--border); color: var(--text); padding: 11px 14px; border-radius: 9px; font-family: var(--font); font-size: 0.9rem; transition: border-color 0.2s; }
  .form-group input:focus, .form-group select:focus { outline: none; border-color: var(--red); }
  .form-group select option { background: #1A1A1A; }
  .form-full { grid-column: 1 / -1; }
  .form-card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 1.5rem; }
  .form-card h3 { font-size: 1rem; font-weight: 600; margin-bottom: 1.2rem; }
  .form-actions { display: flex; gap: 10px; margin-top: 1.4rem; }

  /* ALERT FEED */
  .alert-feed { display: flex; flex-direction: column; gap: 10px; }
  .alert-item { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 14px 16px; display: flex; align-items: flex-start; gap: 12px; animation: slideIn 0.4s ease; }
  @keyframes slideIn { from{opacity:0;transform:translateX(-10px)} to{opacity:1;transform:translateX(0)} }
  .alert-icon { width: 36px; height: 36px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 1rem; flex-shrink: 0; }
  .alert-critical .alert-icon { background: rgba(220,38,38,0.2); }
  .alert-normal .alert-icon { background: rgba(59,130,246,0.2); }
  .alert-success .alert-icon { background: rgba(16,185,129,0.2); }
  .alert-content { flex: 1; }
  .alert-title { font-size: 0.9rem; font-weight: 600; }
  .alert-desc { font-size: 0.8rem; color: var(--muted); margin-top: 2px; }
  .alert-time { font-size: 0.75rem; color: var(--muted2); white-space: nowrap; }
  .alert-critical .alert-title { color: #F87171; }
  .alert-success .alert-title { color: var(--green); }

  /* MATCH RESULT */
  .match-result { background: var(--card); border: 1px solid rgba(220,38,38,0.3); border-radius: 14px; padding: 1.5rem; display: none; }
  .match-result.show { display: block; }
  .match-list { display: flex; flex-direction: column; gap: 10px; margin-top: 1rem; }
  .match-item { display: flex; align-items: center; gap: 12px; background: var(--card2); border-radius: 10px; padding: 12px 16px; }
  .match-rank { width: 28px; height: 28px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 0.75rem; font-weight: 700; flex-shrink: 0; }
  .rank-1 { background: var(--red); color: white; }
  .rank-2 { background: rgba(245,158,11,0.2); color: var(--amber); }
  .rank-3 { background: rgba(107,114,128,0.2); color: #9CA3AF; }
  .match-info { flex: 1; }
  .match-name { font-size: 0.9rem; font-weight: 600; }
  .match-meta { font-size: 0.78rem; color: var(--muted); margin-top: 2px; }
  .match-score { font-size: 0.85rem; font-weight: 700; color: var(--green); }
  .notify-btn { padding: 6px 14px; background: var(--red); color: white; border: none; border-radius: 7px; font-size: 0.78rem; font-weight: 600; cursor: pointer; font-family: var(--font); }
  .notify-btn:hover { background: var(--red-dark); }
  .notify-btn.sent { background: var(--green); cursor: default; }

  /* COMPATIBILITY CHART */
  .compat-grid { display: grid; grid-template-columns: repeat(8, 1fr); gap: 4px; }
  .compat-header { font-size: 0.7rem; color: var(--muted); text-align: center; padding: 4px; font-weight: 600; }
  .compat-cell { width: 100%; aspect-ratio: 1; border-radius: 6px; display: flex; align-items: center; justify-content: center; font-size: 0.65rem; font-weight: 600; }
  .compat-yes { background: rgba(16,185,129,0.2); color: var(--green); }
  .compat-no { background: rgba(239,68,68,0.08); color: #3f1f1f; }
  .compat-label { font-size: 0.72rem; color: var(--muted); font-weight: 600; display: flex; align-items: center; padding-right: 6px; }

  /* DASHBOARD */
  .dash-grid { display: grid; grid-template-columns: 2fr 1fr; gap: 16px; }
  .dash-card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 1.2rem; }
  .urgency-list { display: flex; flex-direction: column; gap: 8px; }
  .urgency-item { display: flex; align-items: center; gap: 10px; padding: 10px 12px; background: var(--card2); border-radius: 8px; }
  .urgency-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
  .u-critical { background: var(--red); }
  .u-urgent { background: var(--amber); }
  .u-normal { background: var(--blue); }
  .urgency-info { flex: 1; }
  .urgency-type { font-size: 0.85rem; font-weight: 600; }
  .urgency-loc { font-size: 0.75rem; color: var(--muted); }
  .urgency-badge { font-size: 0.72rem; padding: 3px 8px; border-radius: 20px; font-weight: 600; }
  .badge-critical { background: rgba(220,38,38,0.2); color: #F87171; }
  .badge-urgent { background: rgba(245,158,11,0.15); color: var(--amber); }
  .badge-normal { background: rgba(59,130,246,0.15); color: #93C5FD; }

  /* BLOOD GROUP FILTER */
  .blood-filters { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 1rem; }
  .blood-filter { padding: 6px 14px; border-radius: 8px; background: var(--card2); border: 1px solid var(--border); color: var(--muted); cursor: pointer; font-size: 0.82rem; font-weight: 600; font-family: var(--font); transition: all 0.2s; }
  .blood-filter:hover, .blood-filter.active { background: var(--red); color: white; border-color: var(--red); }

  /* MAP PLACEHOLDER */
  .map-area { background: var(--card2); border: 1px solid var(--border); border-radius: 12px; height: 200px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 8px; color: var(--muted); font-size: 0.85rem; }
  .map-pins { font-size: 2rem; }

  /* SUCCESS TOAST */
  .toast { position: fixed; bottom: 24px; right: 24px; background: var(--card2); border: 1px solid rgba(16,185,129,0.3); border-radius: 12px; padding: 14px 20px; display: flex; align-items: center; gap: 10px; color: var(--green); font-size: 0.88rem; font-weight: 600; z-index: 999; transform: translateX(200%); transition: transform 0.3s ease; box-shadow: 0 8px 32px rgba(0,0,0,0.4); }
  .toast.show { transform: translateX(0); }

  /* PROGRESS STEPS */
  .steps { display: flex; gap: 0; margin-bottom: 2rem; }
  .step { flex: 1; text-align: center; position: relative; }
  .step::after { content: ''; position: absolute; top: 15px; left: 50%; width: 100%; height: 2px; background: var(--border); z-index: 0; }
  .step:last-child::after { display: none; }
  .step-circle { width: 32px; height: 32px; border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto; font-size: 0.8rem; font-weight: 700; position: relative; z-index: 1; }
  .step-done .step-circle { background: var(--red); color: white; }
  .step-active .step-circle { background: var(--card2); color: var(--text); border: 2px solid var(--red); }
  .step-todo .step-circle { background: var(--card2); color: var(--muted); border: 1px solid var(--border); }
  .step-label { font-size: 0.72rem; color: var(--muted); margin-top: 6px; }
  .step-done .step-label { color: var(--red); }

  @media(max-width:700px) {
    .form-grid { grid-template-columns: 1fr; }
    .stats-bar { grid-template-columns: repeat(2,1fr); }
    .dash-grid { grid-template-columns: 1fr; }
    .hero h1 { font-size: 2rem; }
    .nav-tabs { display: none; }
  }
</style>
</head>
<body>

<nav>
  <div class="logo">Blood<span>Link</span> AI</div>
  <div class="nav-tabs">
    <button class="tab-btn active" onclick="showPage('home')">Dashboard</button>
    <button class="tab-btn" onclick="showPage('donors')">Donors</button>
    <button class="tab-btn" onclick="showPage('request')">Request Blood</button>
    <button class="tab-btn" onclick="showPage('register')">Register Donor</button>
    <button class="tab-btn" onclick="showPage('alerts')">Alerts</button>
  </div>
  <div class="nav-right"><span class="status-dot"></span>System Live</div>
</nav>

<!-- HOME PAGE -->
<div id="page-home" class="page active">
  <div class="hero">
    <h1>AI-Powered <em>Blood Donor</em><br>Matching System</h1>
    <p>Connecting compatible donors with recipients in emergencies using machine learning and geolocation.</p>
    <div class="hero-btns">
      <button class="btn btn-red" onclick="showPage('request')">🚨 Emergency Request</button>
      <button class="btn btn-outline" onclick="showPage('register')">Register as Donor</button>
    </div>
  </div>

  <div class="stats-bar">
    <div class="stat-card"><div class="num" id="stat-donors">247</div><div class="lbl">Registered Donors</div></div>
    <div class="stat-card"><div class="num" id="stat-available">183</div><div class="lbl">Available Now</div></div>
    <div class="stat-card"><div class="num" id="stat-matched">1,842</div><div class="lbl">Successful Matches</div></div>
    <div class="stat-card"><div class="num">4.2<small style="font-size:1rem">min</small></div><div class="lbl">Avg Response Time</div></div>
  </div>

  <div class="dash-grid">
    <div class="dash-card">
      <div class="section-title">Active <span>Emergency Requests</span></div>
      <div class="urgency-list" id="urgency-list">
        <div class="urgency-item">
          <div class="urgency-dot u-critical"></div>
          <div class="urgency-info"><div class="urgency-type">O– Blood Needed</div><div class="urgency-loc">📍 SMGS Hospital, Jammu · 0.3 km away</div></div>
          <span class="urgency-badge badge-critical">CRITICAL</span>
        </div>
        <div class="urgency-item">
          <div class="urgency-dot u-urgent"></div>
          <div class="urgency-info"><div class="urgency-type">AB+ Required</div><div class="urgency-loc">📍 GMC Hospital, Jammu · 2.1 km away</div></div>
          <span class="urgency-badge badge-urgent">URGENT</span>
        </div>
        <div class="urgency-item">
          <div class="urgency-dot u-normal"></div>
          <div class="urgency-info"><div class="urgency-type">B+ Donation Camp</div><div class="urgency-loc">📍 Blood Bank, Gandhi Nagar · 3.8 km away</div></div>
          <span class="urgency-badge badge-normal">SCHEDULED</span>
        </div>
        <div class="urgency-item">
          <div class="urgency-dot u-critical"></div>
          <div class="urgency-info"><div class="urgency-type">A– Emergency</div><div class="urgency-loc">📍 Acharya Shri Chander College Hospital · 1.2 km</div></div>
          <span class="urgency-badge badge-critical">CRITICAL</span>
        </div>
      </div>
    </div>
    <div class="dash-card">
      <div class="section-title">Blood <span>Stock Levels</span></div>
      <div style="display:flex;flex-direction:column;gap:8px;" id="blood-stock">
      </div>
    </div>
  </div>

  <div style="margin-top:16px;" class="dash-card">
    <div class="section-title">Blood Group <span>Compatibility Chart</span></div>
    <p style="font-size:0.8rem;color:var(--muted);margin-bottom:1rem;">Who can donate to whom — the AI uses this matrix for matching</p>
    <div id="compat-table"></div>
  </div>
</div>

<!-- DONORS PAGE -->
<div id="page-donors" class="page">
  <div class="section-title">Registered <span>Donors Database</span></div>
  <div class="blood-filters" id="blood-filters">
    <button class="blood-filter active" onclick="filterDonors('ALL', this)">All</button>
  </div>
  <div class="table-wrap">
    <table>
      <thead>
        <tr>
          <th>Donor</th><th>Blood Group</th><th>Location</th><th>Last Donated</th><th>Distance</th><th>Availability</th><th>AI Score</th>
        </tr>
      </thead>
      <tbody id="donor-tbody"></tbody>
    </table>
  </div>
</div>

<!-- REQUEST PAGE -->
<div id="page-request" class="page">
  <div class="section-title">🚨 Emergency <span>Blood Request</span></div>

  <div class="steps">
    <div class="step step-active" id="step1">
      <div class="step-circle">1</div><div class="step-label">Patient Info</div>
    </div>
    <div class="step step-todo" id="step2">
      <div class="step-circle">2</div><div class="step-label">AI Matching</div>
    </div>
    <div class="step step-todo" id="step3">
      <div class="step-circle">3</div><div class="step-label">Alert Donors</div>
    </div>
  </div>

  <div class="form-card" id="request-form-section">
    <h3>Patient & Request Details</h3>
    <div class="form-grid">
      <div class="form-group">
        <label>Patient Name</label>
        <input type="text" id="req-name" placeholder="Full name" />
      </div>
      <div class="form-group">
        <label>Blood Group Needed</label>
        <select id="req-blood">
          <option value="">Select blood group</option>
          <option>A+</option><option>A-</option><option>B+</option><option>B-</option>
          <option>AB+</option><option>AB-</option><option>O+</option><option>O-</option>
        </select>
      </div>
      <div class="form-group">
        <label>Hospital / Location</label>
        <input type="text" id="req-hospital" placeholder="e.g. SMGS Hospital, Jammu" />
      </div>
      <div class="form-group">
        <label>Units Required</label>
        <input type="number" id="req-units" placeholder="Number of units" min="1" max="10" />
      </div>
      <div class="form-group">
        <label>Urgency Level</label>
        <select id="req-urgency">
          <option value="critical">🔴 Critical – Immediate</option>
          <option value="urgent">🟡 Urgent – Within 2 hours</option>
          <option value="normal">🔵 Normal – Within 24 hours</option>
        </select>
      </div>
      <div class="form-group">
        <label>Contact Number</label>
        <input type="tel" id="req-contact" placeholder="+91 XXXXX XXXXX" />
      </div>
    </div>
    <div class="form-actions">
      <button class="btn btn-red" onclick="runMatching()">🔍 Find Matching Donors</button>
    </div>
  </div>

  <div class="match-result" id="match-result">
    <div style="display:flex;align-items:center;gap:10px;margin-bottom:0.5rem;">
      <span style="font-size:1.2rem;">🤖</span>
      <div>
        <div style="font-weight:700;font-size:1rem;" id="match-title">AI Found 5 Compatible Donors</div>
        <div style="font-size:0.8rem;color:var(--muted);" id="match-subtitle">Ranked by blood compatibility, proximity & availability score</div>
      </div>
    </div>
    <div class="match-list" id="match-list"></div>
    <div style="margin-top:1rem;display:flex;gap:10px;">
      <button class="btn btn-red" onclick="sendAllAlerts()">📱 Send SMS Alert to All Top Donors</button>
      <button class="btn btn-outline" onclick="resetRequest()">New Request</button>
    </div>
  </div>
</div>

<!-- REGISTER PAGE -->
<div id="page-register" class="page">
  <div class="section-title">Register as a <span>Blood Donor</span></div>
  <div class="form-card">
    <h3>Personal Information</h3>
    <div class="form-grid">
      <div class="form-group">
        <label>Full Name</label>
        <input type="text" id="reg-name" placeholder="Your full name" />
      </div>
      <div class="form-group">
        <label>Age</label>
        <input type="number" id="reg-age" placeholder="18–65" min="18" max="65" />
      </div>
      <div class="form-group">
        <label>Blood Group</label>
        <select id="reg-blood">
          <option value="">Select</option>
          <option>A+</option><option>A-</option><option>B+</option><option>B-</option>
          <option>AB+</option><option>AB-</option><option>O+</option><option>O-</option>
        </select>
      </div>
      <div class="form-group">
        <label>Mobile Number</label>
        <input type="tel" id="reg-phone" placeholder="+91 XXXXX XXXXX" />
      </div>
      <div class="form-group">
        <label>Location / Area</label>
        <input type="text" id="reg-location" placeholder="e.g. Gandhi Nagar, Jammu" />
      </div>
      <div class="form-group">
        <label>Last Donation Date</label>
        <input type="date" id="reg-last-donation" />
      </div>
      <div class="form-group">
        <label>Weight (kg)</label>
        <input type="number" id="reg-weight" placeholder="Min 50 kg" min="50" />
      </div>
      <div class="form-group">
        <label>Health Status</label>
        <select id="reg-health">
          <option value="healthy">Healthy – No conditions</option>
          <option value="mild">Mild conditions (BP controlled)</option>
          <option value="unavailable">Currently unavailable</option>
        </select>
      </div>
    </div>
    <div class="form-actions">
      <button class="btn btn-red" onclick="registerDonor()">✓ Register as Donor</button>
    </div>
  </div>
  <div style="margin-top:1rem;" id="reg-eligibility" style="display:none;"></div>
</div>

<!-- ALERTS PAGE -->
<div id="page-alerts" class="page">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1.2rem;">
    <div class="section-title" style="margin:0">Real-Time <span>Alert Feed</span></div>
    <button class="btn btn-red" onclick="addAlert()" style="padding:8px 16px;font-size:0.82rem;">+ Simulate Alert</button>
  </div>
  <div class="alert-feed" id="alert-feed"></div>
</div>

<div class="toast" id="toast">✓ <span id="toast-msg">Notification sent!</span></div>

<script>
const DONORS = [
  { name: "Ramesh Kumar", blood: "O+", location: "Gandhi Nagar", dist: 0.8, lastDonated: "2024-10-12", available: true },
  { name: "Priya Sharma", blood: "A+", location: "Bakshi Nagar", dist: 1.2, lastDonated: "2025-01-05", available: true },
  { name: "Vikram Singh", blood: "B+", location: "Talab Tillo", dist: 2.1, lastDonated: "2024-08-20", available: true },
  { name: "Anjali Gupta", blood: "O-", location: "Rehari Colony", dist: 0.5, lastDonated: "2025-02-14", available: true },
  { name: "Harsh Gargotra", blood: "AB+", location: "Shastri Nagar", dist: 3.2, lastDonated: "2024-11-30", available: false },
  { name: "Suman Devi", blood: "A-", location: "Patel Nagar", dist: 1.9, lastDonated: "2025-01-20", available: true },
  { name: "Rahul Choudhary", blood: "B-", location: "Amphalla", dist: 4.1, lastDonated: "2024-07-10", available: true },
  { name: "Neha Kapoor", blood: "O+", location: "New Plot", dist: 2.8, lastDonated: "2025-03-01", available: false },
  { name: "Amit Bhat", blood: "AB-", location: "Channi Himmat", dist: 5.0, lastDonated: "2024-12-15", available: true },
  { name: "Prince Kumar", blood: "A+", location: "Sainik Colony", dist: 1.5, lastDonated: "2025-02-28", available: true },
  { name: "Meera Verma", blood: "O-", location: "Trikuta Nagar", dist: 3.5, lastDonated: "2024-09-05", available: true },
  { name: "Suresh Dogra", blood: "B+", location: "Nanak Nagar", dist: 2.3, lastDonated: "2025-01-10", available: true },
];

const COMPAT = {
  "O-":  ["O-","O+","A-","A+","B-","B+","AB-","AB+"],
  "O+":  ["O+","A+","B+","AB+"],
  "A-":  ["A-","A+","AB-","AB+"],
  "A+":  ["A+","AB+"],
  "B-":  ["B-","B+","AB-","AB+"],
  "B+":  ["B+","AB+"],
  "AB-": ["AB-","AB+"],
  "AB+": ["AB+"],
};

function canDonateTo(donor, recipient) {
  return COMPAT[donor]?.includes(recipient) || false;
}

function daysSince(dateStr) {
  return Math.floor((Date.now() - new Date(dateStr)) / 86400000);
}

function aiScore(donor, requestedBlood) {
  let score = 0;
  if (!donor.available) return 0;
  if (donor.blood === requestedBlood) score += 40;
  else if (canDonateTo(donor.blood, requestedBlood)) score += 25;
  else return 0;
  const days = daysSince(donor.lastDonated);
  if (days >= 90) score += 30; else if (days >= 56) score += 15;
  score += Math.max(0, 30 - donor.dist * 4);
  return Math.min(99, Math.round(score));
}

function renderDonors(filter) {
  const tbody = document.getElementById('donor-tbody');
  const filtered = filter === 'ALL' ? DONORS : DONORS.filter(d => d.blood === filter);
  tbody.innerHTML = filtered.map(d => {
    const days = daysSince(d.lastDonated);
    const eligible = days >= 56;
    const score = Math.round(50 + (eligible ? 20 : 0) + (d.available ? 15 : 0) + Math.max(0, 15 - d.dist));
    return `<tr>
      <td style="font-weight:600">${d.name}</td>
      <td><span class="blood-badge">${d.blood}</span></td>
      <td style="color:var(--muted)">${d.location}, Jammu</td>
      <td style="color:${eligible ? 'var(--green)' : 'var(--muted)'}">${days}d ago</td>
      <td>${d.dist} km</td>
      <td><span class="avail-badge ${d.available ? 'avail-yes' : 'avail-no'}">${d.available ? 'Available' : 'On Cooldown'}</span></td>
      <td><div style="display:flex;align-items:center;gap:8px"><div class="score-bar"><div class="score-fill" style="width:${score}%"></div></div><span style="font-size:0.78rem;color:var(--muted)">${score}%</span></div></td>
    </tr>`;
  }).join('');
}

function filterDonors(blood, btn) {
  document.querySelectorAll('.blood-filter').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderDonors(blood);
}

function buildFilters() {
  const container = document.getElementById('blood-filters');
  const groups = [...new Set(DONORS.map(d => d.blood))].sort();
  groups.forEach(g => {
    const btn = document.createElement('button');
    btn.className = 'blood-filter';
    btn.textContent = g;
    btn.onclick = function() { filterDonors(g, this); };
    container.appendChild(btn);
  });
}

function renderBloodStock() {
  const stocks = {
    "O+": 72, "O-": 18, "A+": 85, "A-": 22, "B+": 61, "B-": 15, "AB+": 45, "AB-": 12
  };
  const container = document.getElementById('blood-stock');
  container.innerHTML = Object.entries(stocks).map(([bg, pct]) => {
    const color = pct < 25 ? '#EF4444' : pct < 50 ? '#F59E0B' : '#10B981';
    return `<div style="display:flex;align-items:center;gap:10px;">
      <span style="min-width:36px;font-size:0.82rem;font-weight:700">${bg}</span>
      <div style="flex:1;height:8px;background:var(--card2);border-radius:4px;overflow:hidden">
        <div style="width:${pct}%;height:100%;background:${color};border-radius:4px;transition:width 0.5s"></div>
      </div>
      <span style="min-width:32px;font-size:0.78rem;color:${color};font-weight:600">${pct}%</span>
    </div>`;
  }).join('');
}

function renderCompatChart() {
  const groups = ["A+","A-","B+","B-","AB+","AB-","O+","O-"];
  let html = '<div style="display:grid;grid-template-columns:auto repeat(8,1fr);gap:3px;max-width:600px;">';
  html += '<div></div>';
  groups.forEach(g => { html += `<div class="compat-header">${g}</div>`; });
  groups.forEach(donor => {
    html += `<div class="compat-label">${donor}</div>`;
    groups.forEach(recip => {
      const ok = canDonateTo(donor, recip);
      html += `<div class="compat-cell ${ok ? 'compat-yes' : 'compat-no'}">${ok ? '✓' : ''}</div>`;
    });
  });
  html += '</div><div style="margin-top:10px;font-size:0.75rem;color:var(--muted)">Rows = Donor blood type &nbsp;|&nbsp; Columns = Recipient blood type</div>';
  document.getElementById('compat-table').innerHTML = html;
}

function runMatching() {
  const name = document.getElementById('req-name').value;
  const blood = document.getElementById('req-blood').value;
  const hospital = document.getElementById('req-hospital').value;
  if (!name || !blood || !hospital) { showToast('Please fill all required fields', true); return; }
  
  // Step animation
  document.getElementById('step1').className = 'step step-done';
  document.getElementById('step2').className = 'step step-active';
  setTimeout(() => {
    document.getElementById('step2').className = 'step step-done';
    document.getElementById('step3').className = 'step step-active';
  }, 1200);

  const matches = DONORS
    .map(d => ({ ...d, score: aiScore(d, blood) }))
    .filter(d => d.score > 0)
    .sort((a, b) => b.score - a.score)
    .slice(0, 5);

  const list = document.getElementById('match-list');
  list.innerHTML = matches.map((d, i) => {
    const rankClass = i === 0 ? 'rank-1' : i === 1 ? 'rank-2' : 'rank-3';
    const tag = d.blood === blood ? '🎯 Exact match' : '✓ Compatible';
    return `<div class="match-item">
      <div class="match-rank ${rankClass}">${i+1}</div>
      <div class="match-info">
        <div class="match-name">${d.name} <span style="font-size:0.75rem;color:var(--muted);font-weight:400">${tag}</span></div>
        <div class="match-meta"><span class="blood-badge" style="padding:1px 8px;font-size:0.72rem">${d.blood}</span> &nbsp;📍 ${d.location} (${d.dist} km) &nbsp;·&nbsp; Last donated: ${daysSince(d.lastDonated)}d ago</div>
      </div>
      <div class="match-score">${d.score}%</div>
      <button class="notify-btn" id="notify-${i}" onclick="notifyDonor(${i},'${d.name}')">📱 Notify</button>
    </div>`;
  }).join('');

  document.getElementById('match-title').textContent = `🤖 AI Found ${matches.length} Compatible Donors`;
  document.getElementById('match-subtitle').textContent = `For ${blood} blood · ${hospital} · Ranked by compatibility & proximity`;
  document.getElementById('match-result').classList.add('show');
  document.getElementById('match-result').scrollIntoView({ behavior: 'smooth', block: 'start' });
}

function notifyDonor(idx, name) {
  const btn = document.getElementById('notify-' + idx);
  btn.textContent = '✓ Sent';
  btn.classList.add('sent');
  btn.disabled = true;
  showToast(`SMS alert sent to ${name}`);
  addAlertItem('normal', '📱', `Donor notified: ${name}`, 'SMS alert delivered successfully', 'Just now');
}

function sendAllAlerts() {
  document.querySelectorAll('.notify-btn:not(.sent)').forEach(btn => { btn.click(); });
  showToast('Bulk SMS alerts sent to all top donors!');
}

function resetRequest() {
  document.getElementById('match-result').classList.remove('show');
  document.getElementById('req-name').value = '';
  document.getElementById('req-blood').value = '';
  document.getElementById('req-hospital').value = '';
  document.getElementById('req-units').value = '';
  document.getElementById('req-contact').value = '';
  ['step1','step2','step3'].forEach((s,i) => {
    document.getElementById(s).className = `step ${i===0?'step-active':'step-todo'}`;
  });
}

function registerDonor() {
  const name = document.getElementById('reg-name').value;
  const blood = document.getElementById('reg-blood').value;
  const phone = document.getElementById('reg-phone').value;
  const location = document.getElementById('reg-location').value;
  const age = document.getElementById('reg-age').value;
  const weight = document.getElementById('reg-weight').value;
  const health = document.getElementById('reg-health').value;

  if (!name || !blood || !phone || !location || !age) { showToast('Please fill all required fields', true); return; }

  const eligible = parseInt(age) >= 18 && parseInt(age) <= 65 && parseInt(weight || 50) >= 50 && health !== 'unavailable';
  const container = document.getElementById('reg-eligibility');
  container.innerHTML = `<div class="form-card" style="border-color:${eligible ? 'rgba(16,185,129,0.3)' : 'rgba(239,68,68,0.3)'}">
    <div style="display:flex;align-items:center;gap:10px;">
      <span style="font-size:1.5rem">${eligible ? '✅' : '❌'}</span>
      <div>
        <div style="font-weight:700;font-size:1rem;color:${eligible ? 'var(--green)' : '#F87171'}">${eligible ? 'Eligibility Confirmed!' : 'Currently Ineligible'}</div>
        <div style="font-size:0.82rem;color:var(--muted);margin-top:3px">${eligible
          ? `${name} has been registered as an ${blood} donor. You will be alerted during emergencies.`
          : `Please check age (18-65), weight (≥50kg), and health conditions before registering.`}</div>
      </div>
    </div>
  </div>`;
  container.style.display = 'block';

  if (eligible) {
    DONORS.push({ name, blood, location, dist: +(Math.random() * 5 + 0.5).toFixed(1), lastDonated: '2025-01-01', available: true });
    document.getElementById('stat-donors').textContent = DONORS.length;
    showToast(`${name} registered successfully as ${blood} donor!`);
    renderDonors('ALL');
  }
}

const ALERT_TEMPLATES = [
  { type: 'alert-critical', icon: '🚨', title: 'Critical: O– Blood Needed!', desc: 'SMGS Hospital, Jammu – Accident victim, 2 units urgently' },
  { type: 'alert-normal', icon: '📋', title: 'New donor registration', desc: 'A+ donor registered in Trikuta Nagar' },
  { type: 'alert-success', icon: '✓', title: 'Successful Match!', desc: 'B+ donor reached GMC Hospital within 18 minutes' },
  { type: 'alert-critical', icon: '🚨', title: 'Emergency: AB+ Required', desc: 'JKIMS – Surgery in 2 hours, 3 units needed' },
  { type: 'alert-normal', icon: '📱', title: 'SMS Alerts Sent', desc: '7 donors notified for A- request at Blood Bank' },
];

let alertIdx = 0;
function addAlertItem(type, icon, title, desc, time) {
  const feed = document.getElementById('alert-feed');
  const item = document.createElement('div');
  item.className = `alert-item alert-${type}`;
  item.innerHTML = `<div class="alert-icon">${icon}</div>
    <div class="alert-content"><div class="alert-title">${title}</div><div class="alert-desc">${desc}</div></div>
    <div class="alert-time">${time || 'Just now'}</div>`;
  feed.insertBefore(item, feed.firstChild);
}

function addAlert() {
  const t = ALERT_TEMPLATES[alertIdx % ALERT_TEMPLATES.length];
  const type = t.type.replace('alert-', '');
  addAlertItem(type, t.icon, t.title, t.desc);
  alertIdx++;
}

function initAlerts() {
  const initial = [
    { type: 'critical', icon: '🚨', title: 'Emergency: O– Needed at SMGS', desc: '2 units required – Accident victim', time: '2 min ago' },
    { type: 'success', icon: '✓', title: 'Match Confirmed', desc: 'Ramesh Kumar (O+) heading to GMC Hospital', time: '8 min ago' },
    { type: 'normal', icon: '📱', title: 'Alerts Sent to 5 Donors', desc: 'B+ request from Talab Tillo Blood Bank', time: '15 min ago' },
    { type: 'normal', icon: '📋', title: 'New Donor: Priya Sharma (A+)', desc: 'Registered from Bakshi Nagar', time: '32 min ago' },
    { type: 'success', icon: '✓', title: 'Emergency Resolved', desc: 'AB+ secured for JKIMS surgery', time: '1 hr ago' },
  ];
  initial.forEach(a => addAlertItem(a.type, a.icon, a.title, a.desc, a.time));
}

function showToast(msg, isError) {
  const t = document.getElementById('toast');
  document.getElementById('toast-msg').textContent = msg;
  t.style.borderColor = isError ? 'rgba(239,68,68,0.3)' : 'rgba(16,185,129,0.3)';
  t.style.color = isError ? '#F87171' : 'var(--green)';
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

function showPage(name) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.getElementById('page-' + name).classList.add('active');
  const tabs = ['home','donors','request','register','alerts'];
  const idx = tabs.indexOf(name);
  if (idx >= 0) document.querySelectorAll('.tab-btn')[idx].classList.add('active');
}

// Animate stats counter
function animateCount(el, target) {
  let cur = 0; const step = Math.ceil(target / 40);
  const t = setInterval(() => {
    cur = Math.min(cur + step, target);
    el.textContent = cur.toLocaleString();
    if (cur >= target) clearInterval(t);
  }, 30);
}

// Init
buildFilters();
renderDonors('ALL');
renderBloodStock();
renderCompatChart();
initAlerts();
animateCount(document.getElementById('stat-donors'), 247);
animateCount(document.getElementById('stat-available'), 183);
animateCount(document.getElementById('stat-matched'), 1842);

// Auto-update stats occasionally
setInterval(() => {
  const el = document.getElementById('stat-matched');
  const cur = parseInt(el.textContent.replace(',',''));
  el.textContent = (cur + 1).toLocaleString();
}, 8000);
</script>
</body>
</html>