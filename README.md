<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>⚽ WC 2026 Fantasy</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* ════════════════════════════════════════
   DESIGN TOKENS — World Cup Daylight Theme
   ════════════════════════════════════════ */
:root{
  --bg:        #F0F4F0;
  --bg-card:   #FFFFFF;
  --bg-surf:   #F7FAF7;
  --bg-input:  #FFFFFF;
  --green:     #1A8C44;
  --green-br:  #22A854;
  --green-lt:  #E8F5EE;
  --green-mid: #C8E8D4;
  --gold:      #C8860A;
  --gold-lt:   #FEF3DC;
  --gold-mid:  #F5D78A;
  --text:      #1A2820;
  --text-2:    #4A6050;
  --muted:     #7A9080;
  --border:    #D4E0D8;
  --border-gr: #B0D4BC;
  --red:       #C0392B;
  --red-lt:    #FDEDEB;

  --tier-a-bg: #FEF3DC;
  --tier-a-c:  #9A6500;
  --tier-a-bd: #F5D78A;
  --tier-b-bg: #E8F5EE;
  --tier-b-c:  #1A6B38;
  --tier-b-bd: #A0D4B4;
  --tier-c-bg: #EBF5FB;
  --tier-c-c:  #1A5276;
  --tier-c-bd: #A8D4E8;

  --radius: 14px;
  --radius-sm: 8px;
  --shadow-card: 0 2px 12px rgba(30,80,50,.08), 0 1px 3px rgba(30,80,50,.06);
  --shadow-hero: 0 8px 32px rgba(20,100,50,.15);
  --font-display: 'Oswald', sans-serif;
  --font-body: 'Inter', sans-serif;
}

/* ════ RESET & BASE ════ */
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:var(--bg);
  color:var(--text);
  font-family:var(--font-body);
  font-size:14px;
  line-height:1.6;
  min-height:100vh;
  overflow-x:hidden;
}

/* ════ PITCH STRIPE BACKGROUND ════ */
body::before{
  content:'';
  position:fixed;
  inset:0;
  background-image:
    repeating-linear-gradient(
      180deg,
      transparent,
      transparent 68px,
      rgba(20,120,60,.03) 68px,
      rgba(20,120,60,.03) 136px
    );
  pointer-events:none;
  z-index:0;
}
body::after{
  content:'';
  position:fixed;
  inset:0;
  background:radial-gradient(ellipse 90% 40% at 50% 0%, rgba(34,168,84,.06) 0%, transparent 65%);
  pointer-events:none;
  z-index:0;
}

.app{
  position:relative;
  z-index:1;
  max-width:980px;
  margin:0 auto;
  padding:1.25rem;
}

/* ════ HERO HEADER ════ */
.hero{
  background: linear-gradient(135deg, #0E7A38 0%, #1A9648 40%, #0E6A30 100%);
  border:none;
  border-radius:var(--radius);
  padding:1.75rem 2rem;
  margin-bottom:1.5rem;
  position:relative;
  overflow:hidden;
  box-shadow:var(--shadow-hero);
}
/* Pitch lines inside hero */
.hero::before{
  content:'';
  position:absolute;
  inset:0;
  background-image:
    radial-gradient(circle 70px at 50% 50%, transparent 67px, rgba(255,255,255,.12) 67px, rgba(255,255,255,.12) 70px, transparent 70px),
    linear-gradient(90deg, transparent 49.6%, rgba(255,255,255,.12) 49.6%, rgba(255,255,255,.12) 50.4%, transparent 50.4%),
    repeating-linear-gradient(180deg, transparent, transparent 34px, rgba(255,255,255,.04) 34px, rgba(255,255,255,.04) 68px);
  pointer-events:none;
}
.hero-inner{display:flex;align-items:center;justify-content:space-between;gap:1rem;position:relative}
.hero-left{}
.hero-title{
  font-family:var(--font-display);
  font-size:clamp(22px,4vw,36px);
  font-weight:700;
  letter-spacing:.04em;
  text-transform:uppercase;
  line-height:1;
  color:#fff;
  text-shadow:0 2px 8px rgba(0,0,0,.2);
}
.hero-title span{color:#A8F0C0}
.hero-sub{
  font-size:12px;
  color:rgba(255,255,255,.7);
  letter-spacing:.08em;
  text-transform:uppercase;
  margin-top:5px;
}
.hero-badge-wrap{display:flex;align-items:center;gap:8px;margin-top:12px;flex-wrap:wrap}
.user-chip{
  display:inline-flex;align-items:center;gap:6px;
  background:rgba(255,255,255,.18);
  border:1px solid rgba(255,255,255,.3);
  border-radius:20px;
  padding:4px 12px;
  font-size:12px;
  color:#fff;
}
.user-chip .dot{width:6px;height:6px;border-radius:50%;background:#A8F0C0}
.btn-logout{
  background:rgba(255,255,255,.15);border:1px solid rgba(255,255,255,.3);border-radius:20px;
  color:rgba(255,255,255,.85);padding:4px 12px;font-size:12px;cursor:pointer;
  font-family:var(--font-body);transition:all .2s;
}
.btn-logout:hover{background:rgba(255,255,255,.25);border-color:rgba(255,255,255,.5)}
/* Trophy ornament */
.hero-trophy{font-size:64px;opacity:.15;position:absolute;right:28px;top:50%;transform:translateY(-50%);line-height:1;pointer-events:none}

/* ════ DEADLINE BANNER ════ */
#deadline-banner{margin-bottom:1.25rem}
.countdown{
  background:#fff;
  border:1.5px solid var(--border-gr);
  border-left:4px solid var(--green);
  border-radius:var(--radius);
  padding:.9rem 1.5rem;
  display:flex;align-items:center;gap:16px;flex-wrap:wrap;
  box-shadow:var(--shadow-card);
}
.countdown.urgent{
  border-color:var(--red);
  border-left-color:var(--red);
}
.countdown.locked{
  background:var(--red-lt);
  border-color:#E0A09A;
  border-left-color:var(--red);
}
.cd-label{font-size:12px;letter-spacing:.06em;text-transform:uppercase;color:var(--green);font-family:var(--font-display);font-weight:600}
.countdown.urgent .cd-label,.countdown.locked .cd-label{color:var(--red)}
.cd-sub{font-size:11px;color:var(--muted);margin-top:2px}
.cd-units{display:flex;align-items:center;gap:6px;margin-left:auto}
.cd-block{
  background:var(--green);
  border-radius:var(--radius-sm);
  padding:6px 10px;
  text-align:center;
  min-width:52px;
}
.countdown.urgent .cd-block{background:var(--red)}
.cd-num{font-family:var(--font-display);font-size:22px;font-weight:700;color:#fff;line-height:1;font-variant-numeric:tabular-nums}
.cd-lbl{font-size:9px;color:rgba(255,255,255,.8);margin-top:3px;letter-spacing:.06em;text-transform:uppercase}
.cd-sep{font-size:18px;color:var(--muted);font-weight:300}

/* ════ TABS ════ */
.tabs{
  display:flex;gap:4px;
  background:#fff;
  border:1.5px solid var(--border);
  border-radius:var(--radius);
  padding:5px;
  margin-bottom:1.25rem;
  flex-wrap:wrap;
  overflow-x:auto;
  box-shadow:var(--shadow-card);
}
.tab{
  padding:8px 16px;
  font-size:12px;
  font-family:var(--font-display);
  font-weight:500;
  letter-spacing:.06em;
  text-transform:uppercase;
  cursor:pointer;
  border-radius:var(--radius-sm);
  color:var(--muted);
  transition:all .2s;
  white-space:nowrap;
  border:none;
  background:transparent;
}
.tab:hover{color:var(--green);background:var(--green-lt)}
.tab.active{
  background:var(--green);
  color:#fff;
  box-shadow:0 2px 8px rgba(26,140,68,.3);
}
.panel{display:none}.panel.active{display:block}

/* ════ CARDS ════ */
.card{
  background:var(--bg-card);
  border:1.5px solid var(--border);
  border-radius:var(--radius);
  padding:1.25rem 1.5rem;
  margin-bottom:1rem;
  box-shadow:var(--shadow-card);
  position:relative;
  overflow:hidden;
}
/* green left accent */
.card::before{
  content:'';
  position:absolute;
  top:0;left:0;bottom:0;
  width:3px;
  background:linear-gradient(180deg,var(--green),var(--green-mid));
  border-radius:2px 0 0 2px;
}
.sec{
  font-family:var(--font-display);
  font-size:16px;
  font-weight:600;
  letter-spacing:.06em;
  text-transform:uppercase;
  color:var(--text);
  margin-bottom:14px;
  display:flex;align-items:center;gap:8px;
}
.sec-icon{font-size:18px;line-height:1}

/* ════ STAT CARDS ════ */
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:1.25rem}
.stat-card{
  background:#fff;
  border:1.5px solid var(--border);
  border-radius:var(--radius-sm);
  padding:16px;
  text-align:center;
  position:relative;
  overflow:hidden;
  box-shadow:var(--shadow-card);
}
.stat-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:3px;
  background:linear-gradient(90deg,var(--green),var(--green-mid));
}
.stat-val{
  font-family:var(--font-display);
  font-size:28px;font-weight:700;
  color:var(--green);
  line-height:1;
}
.stat-lbl{font-size:11px;color:var(--muted);margin-top:4px;letter-spacing:.04em}

/* ════ TABLE ════ */
table{width:100%;border-collapse:collapse;font-size:13px}
thead tr{border-bottom:2px solid var(--border)}
th{
  padding:9px 10px;
  font-family:var(--font-display);
  font-size:11px;font-weight:600;
  letter-spacing:.1em;text-transform:uppercase;
  color:var(--muted);text-align:left;
  background:var(--bg-surf);
}
td{padding:10px 10px;border-bottom:1px solid var(--border);vertical-align:middle;color:var(--text)}
tbody tr:last-child td{border-bottom:none}
tbody tr{transition:background .15s}
tbody tr:hover td{background:var(--green-lt)}
.rank-cell{font-family:var(--font-display);font-size:17px;font-weight:700}
.pts-cell{font-family:var(--font-display);font-size:18px;font-weight:700;color:var(--green);text-align:right}
.raw-cell{font-size:12px;color:var(--muted);text-align:right}

/* ════ BADGES ════ */
.badge{
  display:inline-flex;align-items:center;gap:3px;
  font-size:10px;font-weight:700;
  padding:2px 8px;border-radius:20px;
  letter-spacing:.05em;text-transform:uppercase;
}
.ba{background:var(--tier-a-bg);color:var(--tier-a-c);border:1.5px solid var(--tier-a-bd)}
.bb{background:var(--tier-b-bg);color:var(--tier-b-c);border:1.5px solid var(--tier-b-bd)}
.bc{background:var(--tier-c-bg);color:var(--tier-c-c);border:1.5px solid var(--tier-c-bd)}
.b-green{background:var(--green-lt);color:var(--green);border:1px solid var(--border-gr)}
.b-red{background:var(--red-lt);color:var(--red);border:1px solid #F5B4AE}
.b-gold{background:var(--gold-lt);color:var(--gold);border:1px solid var(--gold-mid)}
.b-admin{background:var(--gold-lt);color:var(--gold);border:1px solid var(--gold-mid)}
.b-player{background:var(--green-lt);color:var(--green);border:1px solid var(--border-gr)}
.b-ft{background:var(--green-lt);color:var(--green);border:1px solid var(--border-gr);font-size:9px}

/* ════ ALERTS ════ */
.alert{
  padding:10px 14px;border-radius:var(--radius-sm);font-size:13px;
  margin-bottom:10px;border:1.5px solid;
}
.a-info{background:#EBF5FB;color:#1A5276;border-color:#A8D4E8}
.a-success{background:var(--green-lt);color:var(--green);border-color:var(--border-gr)}
.a-danger{background:var(--red-lt);color:var(--red);border-color:#F5B4AE}
.a-warning{background:var(--gold-lt);color:var(--gold);border-color:var(--gold-mid)}
.empty{text-align:center;color:var(--muted);font-size:13px;padding:2.5rem}

/* ════ INPUTS & SELECTS ════ */
input,select{
  height:40px;
  border:1.5px solid var(--border);
  border-radius:var(--radius-sm);
  padding:0 12px;font-size:13px;
  font-family:var(--font-body);
  background:var(--bg-input);
  color:var(--text);width:100%;
  transition:border-color .2s,box-shadow .2s;
}
input:focus,select:focus{
  outline:none;
  border-color:var(--green);
  box-shadow:0 0 0 3px rgba(26,140,68,.12);
}
select option{background:#fff;color:var(--text)}
input:disabled,select:disabled{opacity:.45;cursor:not-allowed;background:var(--bg)}

/* ════ BUTTONS ════ */
button{
  height:40px;padding:0 18px;
  border-radius:var(--radius-sm);
  font-size:13px;font-family:var(--font-body);
  cursor:pointer;display:inline-flex;align-items:center;gap:6px;
  transition:all .2s;
}
.btn{border:1.5px solid var(--border);background:#fff;color:var(--text-2)}
.btn:hover{background:var(--bg-surf);border-color:var(--border-gr)}
.btn-primary{
  background:linear-gradient(135deg,var(--green-br),var(--green));
  border:none;
  color:#fff;font-weight:600;
  box-shadow:0 4px 14px rgba(26,140,68,.3);
}
.btn-primary:hover{background:linear-gradient(135deg,#28C060,#1A8C44);box-shadow:0 6px 20px rgba(26,140,68,.4);transform:translateY(-1px)}
.btn-primary:disabled{opacity:.4;cursor:not-allowed;box-shadow:none;transform:none}
.btn-sm{height:30px;padding:0 12px;font-size:11px;border-radius:6px}
.btn-danger{border:1.5px solid #F5B4AE;background:var(--red-lt);color:var(--red)}
.btn-danger:hover{background:#FBDBD8}
.btn-full{width:100%;justify-content:center}

/* ════ TIER PICK BOXES ════ */
.tier-pick{
  border-radius:var(--radius);
  padding:1rem 1.2rem;
  margin-bottom:.9rem;
  position:relative;overflow:hidden;
}
.tier-pick::before{content:'';position:absolute;top:0;left:0;bottom:0;width:4px;border-radius:2px 0 0 2px}
.tp-a{background:var(--tier-a-bg);border:1.5px solid var(--tier-a-bd)}
.tp-a::before{background:var(--gold)}
.tp-b{background:var(--tier-b-bg);border:1.5px solid var(--tier-b-bd)}
.tp-b::before{background:var(--green)}
.tp-c{background:var(--tier-c-bg);border:1.5px solid var(--tier-c-bd)}
.tp-c::before{background:var(--tier-c-c)}
.tp-hd{display:flex;align-items:center;gap:10px;margin-bottom:10px}
.tp-name{font-family:var(--font-display);font-size:14px;font-weight:600;letter-spacing:.04em}
.tp-meta{font-size:11px;color:var(--muted);margin-left:auto}

/* ════ FIX ROWS ════ */
.fix-row{
  display:flex;align-items:center;gap:10px;
  padding:8px 0;border-bottom:1px solid var(--border);
  font-size:13px;color:var(--text);
}
.fix-row:last-child{border-bottom:none}
.fix-home{flex:1;text-align:right}
.fix-away{flex:1}
.fix-score{
  font-family:var(--font-display);font-weight:700;font-size:14px;
  min-width:46px;text-align:center;
  background:var(--green);
  border-radius:6px;padding:3px 8px;
  color:#fff;
}
.fix-score.upcoming{background:var(--bg-surf);color:var(--muted);border:1px solid var(--border)}
.fix-grp{font-size:10px;color:var(--muted);min-width:54px;letter-spacing:.04em}
.fix-date-hd{
  font-family:var(--font-display);font-size:11px;letter-spacing:.1em;text-transform:uppercase;
  color:var(--green);padding:10px 0 4px;margin-top:6px;
  border-bottom:2px solid var(--green-mid);margin-bottom:4px;
}

/* ════ GRPTABS ════ */
.grp-tabs{display:flex;flex-wrap:wrap;gap:4px;margin-bottom:12px}
.grp-tab{
  display:inline-block;padding:5px 12px;font-size:11px;
  font-family:var(--font-display);letter-spacing:.05em;text-transform:uppercase;
  cursor:pointer;border-radius:20px;
  border:1.5px solid var(--border);background:#fff;color:var(--muted);
  transition:all .2s;
}
.grp-tab:hover{border-color:var(--green);color:var(--green);background:var(--green-lt)}
.grp-tab.active{background:var(--green);border-color:var(--green);color:#fff;box-shadow:0 2px 8px rgba(26,140,68,.25)}

/* ════ MODAL ════ */
.modal-bg{
  position:fixed;inset:0;
  background:rgba(10,40,20,.55);
  display:flex;align-items:center;justify-content:center;
  z-index:200;backdrop-filter:blur(6px);
}
.modal{
  background:#fff;
  border:2px solid var(--border-gr);
  border-radius:18px;
  padding:2rem;
  width:380px;max-width:95vw;
  box-shadow:0 20px 60px rgba(20,100,50,.2),0 4px 16px rgba(0,0,0,.08);
  position:relative;overflow:hidden;
}
.modal::before{
  content:'';position:absolute;top:0;left:0;right:0;height:4px;
  background:linear-gradient(90deg,var(--green),var(--green-br),var(--green));
}
.modal-logo{text-align:center;margin-bottom:1rem}
.modal-ball{font-size:48px;line-height:1;display:block;margin-bottom:8px}
.modal-title{
  font-family:var(--font-display);font-size:22px;font-weight:700;
  letter-spacing:.08em;text-transform:uppercase;color:var(--text);
}
.modal-title span{color:var(--green)}
.modal-sub{font-size:12px;color:var(--muted);text-align:center;margin-bottom:1.25rem}
.pin-wrap{display:flex;gap:8px;justify-content:center;margin:10px 0}
.pin-wrap input{
  width:54px;height:60px;text-align:center;
  font-size:26px;font-weight:700;
  font-family:var(--font-display);
  letter-spacing:.05em;padding:0;
  border:2px solid var(--border);
}
.pin-wrap input:focus{border-color:var(--green)}
.modal-hint{font-size:11px;color:var(--muted);text-align:center;margin-top:12px}
.modal-hint b{color:var(--gold)}

/* ════ GRID ════ */
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px}

/* ════ MATCH INPUT SCORE ════ */
.score-input-wrap{
  display:grid;grid-template-columns:1fr auto 1fr;
  gap:12px;align-items:center;margin-bottom:12px;
}
.score-big{height:64px;font-family:var(--font-display);font-size:28px;font-weight:700;text-align:center;border:2px solid var(--border-gr);background:var(--green-lt)}
.score-vs{font-family:var(--font-display);font-size:22px;color:var(--muted);text-align:center}

/* ════ RULES PAGE ════ */
.rule-row{
  display:flex;align-items:center;justify-content:space-between;
  padding:11px 0;border-bottom:1px solid var(--border);
}
.rule-row:last-child{border-bottom:none}
.rule-pts{
  font-family:var(--font-display);font-size:17px;font-weight:700;
  min-width:60px;text-align:right;
}
.rule-pts.pos{color:var(--green)}
.rule-pts.neg{color:var(--red)}
.rule-pts.neu{color:var(--muted)}

/* ════ MULTIPLIER TIER ════ */
.mult-card{
  display:flex;align-items:center;gap:12px;
  padding:12px 14px;border-radius:var(--radius-sm);
  background:var(--bg-surf);border:1.5px solid var(--border);
  margin-bottom:6px;
}
.mult-x{
  font-family:var(--font-display);font-size:22px;font-weight:700;
  min-width:54px;text-align:center;
  border-radius:6px;padding:4px 8px;
}
.mx-a{color:#fff;background:var(--gold)}
.mx-b{color:#fff;background:var(--green)}
.mx-c{color:#fff;background:var(--tier-c-c)}

/* ════ RESPONSIVE ════ */
@media(max-width:640px){
  .grid3{grid-template-columns:1fr 1fr}
  .grid2{grid-template-columns:1fr}
  .hero-trophy{display:none}
  .card{padding:1rem}
  th:nth-child(5),td:nth-child(5){display:none}
  .app{padding:.75rem}
  .tabs{gap:2px;padding:3px}
  .tab{padding:7px 10px;font-size:11px}
  .cd-units{margin-left:0;width:100%}
}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}

/* ════ TEAM TAG (light) ════ */
.team-tag{
  display:inline-flex;align-items:center;gap:4px;
  font-size:11px;padding:2px 8px;border-radius:4px;font-weight:500;
}
</style>
</head>
<body>
<div class="app" id="app">

<!-- ════ LOGIN MODAL ════ -->
<div class="modal-bg" id="login-modal">
  <div class="modal">
    <div class="modal-logo">
      <span class="modal-ball">⚽</span>
      <div class="modal-title">WC <span>2026</span> Fantasy</div>
    </div>
    <div class="modal-sub">กรอกชื่อ + PIN 4 หลัก เพื่อเข้าสู่ระบบ</div>
    <div id="login-alert"></div>
    <label style="font-size:12px;color:var(--muted);display:block;margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">ชื่อผู้ใช้</label>
    <input type="text" id="login-name" placeholder="ชื่อของคุณ" autocomplete="off" style="margin-bottom:12px">
    <label style="font-size:12px;color:var(--muted);display:block;margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">PIN 4 หลัก</label>
    <div class="pin-wrap">
      <input type="password" maxlength="1" inputmode="numeric" class="pin-digit">
      <input type="password" maxlength="1" inputmode="numeric" class="pin-digit">
      <input type="password" maxlength="1" inputmode="numeric" class="pin-digit">
      <input type="password" maxlength="1" inputmode="numeric" class="pin-digit">
    </div>
    <button class="btn-primary btn-full" style="margin-top:10px;height:46px;font-size:14px;font-family:var(--font-display);letter-spacing:.08em;text-transform:uppercase" onclick="doLogin()">
      🔐 เข้าสู่ระบบ
    </button>

    <!-- GAS URL Setup -->
    <div style="margin-top:16px;padding-top:14px;border-top:1px solid var(--border)">
      <div id="gas-connection-status"></div>
      <div id="gas-setup-section">
        <div style="font-size:11px;color:var(--muted);margin-bottom:6px;letter-spacing:.04em;text-transform:uppercase">
          🌐 เชื่อมต่อฐานข้อมูลกลาง (Google Apps Script)
        </div>
        <div style="display:flex;gap:6px;margin-bottom:6px">
          <input type="text" id="gas-url-input" placeholder="https://script.google.com/macros/s/.../exec" style="font-size:11px;height:32px">
          <button onclick="applyAndBakeUrl()" class="btn btn-sm" style="white-space:nowrap;min-width:60px">ใช้งาน</button>
        </div>
        <div style="font-size:11px;color:var(--muted);line-height:1.7">
          วาง GAS URL แล้วกด <b>ใช้งาน</b> → แอปจะดาวน์โหลดไฟล์ใหม่พร้อม URL ฝังไว้<br>
          แจกไฟล์นั้นให้ทีม — ทุกคนเชื่อมต่อได้ทันทีโดยไม่ต้องตั้งค่าอีก<br>
          <a href="#" onclick="showGasGuide();return false;" style="color:var(--green)">📖 วิธีสร้าง Google Apps Script (คลิกดู)</a>
        </div>
      </div>
    </div>

    <div class="modal-hint">Admin PIN: <b>0000</b> &nbsp;·&nbsp; ผู้เล่นใหม่สมัครอัตโนมัติ</div>
  </div>
</div>

<!-- ════ HERO HEADER ════ -->
<div class="hero">
  <div class="hero-inner">
    <div class="hero-left">
      <div class="hero-title">⚽ WC <span>2026</span> Fantasy</div>
      <div class="hero-sub">FIFA World Cup 2026 &nbsp;·&nbsp; 48 Nations &nbsp;·&nbsp; Tier Scoring System</div>
      <div class="hero-badge-wrap" id="hero-badges">
        <span class="user-chip" id="user-chip" style="display:none">
          <span class="dot"></span>
          <span id="user-chip-text"></span>
        </span>
        <button class="btn-logout" id="btn-logout" onclick="logout()" style="display:none">ออกจากระบบ</button>
        <span id="sync-badge" style="display:none;font-size:11px;padding:3px 10px;background:rgba(255,255,255,.15);border-radius:20px;color:rgba(255,255,255,.8)"></span>
      </div>
    </div>
  </div>
  <div class="hero-trophy">🏆</div>
</div>

<!-- ════ DEADLINE BANNER ════ -->
<div id="deadline-banner"></div>

<!-- ════ TABS ════ -->
<div class="tabs">
  <div class="tab active" onclick="showTab('leaderboard')">🏆 ตาราง</div>
  <div class="tab" onclick="showTab('fixtures')">📅 Fixtures</div>
  <div class="tab" onclick="showTab('register')">⚽ เลือกทีม</div>
  <div class="tab" onclick="showTab('input')">✏️ บันทึกผล</div>
  <div class="tab" onclick="showTab('teams')">🌍 ทีม</div>
  <div class="tab" onclick="showTab('rules')">📋 กติกา</div>
  <div class="tab" id="tab-admin" onclick="showTab('admin')" style="display:none">⚙️ Admin</div>
</div>

<!-- ══════════════════════════
     PANEL: LEADERBOARD
══════════════════════════ -->
<div class="panel active" id="panel-leaderboard">
  <div class="grid3">
    <div class="stat-card">
      <div class="stat-val" id="s-players">0</div>
      <div class="stat-lbl">👥 ผู้เข้าร่วม</div>
    </div>
    <div class="stat-card">
      <div class="stat-val" id="s-matches">0</div>
      <div class="stat-lbl">⚽ แมตช์บันทึก</div>
    </div>
    <div class="stat-card">
      <div class="stat-val" id="s-top" style="font-size:18px">—</div>
      <div class="stat-lbl">🥇 ผู้นำตาราง</div>
    </div>
  </div>

  <div class="card">
    <div class="sec"><span class="sec-icon">🏆</span> ตารางคะแนน</div>
    <table>
      <thead>
        <tr>
          <th style="width:36px">#</th>
          <th>ชื่อ</th>
          <th>Tier A</th>
          <th>Tier B</th>
          <th>Tier C</th>
          <th style="text-align:right">ดิบ</th>
          <th style="text-align:right">รวม</th>
        </tr>
      </thead>
      <tbody id="lb-body">
        <tr><td colspan="7" class="empty">ยังไม่มีผู้เข้าร่วม</td></tr>
      </tbody>
    </table>
  </div>

  <div class="card">
    <div class="sec"><span class="sec-icon">📋</span> แมตช์ล่าสุด</div>
    <div id="match-hist"><div class="empty">ยังไม่มีแมตช์</div></div>
  </div>
</div>

<!-- ══════════════════════════
     PANEL: FIXTURES
══════════════════════════ -->
<div class="panel" id="panel-fixtures">
  <div class="card">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:12px">
      <div class="sec" style="margin:0"><span class="sec-icon">📅</span> ตารางแข่งขัน WC 2026</div>
      <button class="btn btn-sm" onclick="renderFixtures()">↻ รีเฟรช</button>
    </div>
    <div class="grp-tabs" id="grp-tabs"></div>
    <div id="fix-list"></div>
  </div>
</div>

<!-- ══════════════════════════
     PANEL: REGISTER
══════════════════════════ -->
<div class="panel" id="panel-register">
  <div id="reg-deadline-info"></div>
  <div class="card">
    <div class="sec"><span class="sec-icon">⚽</span> เลือกทีมของคุณ</div>
    <div class="alert a-info" style="margin-bottom:14px;font-size:12px">
      เลือก <b>Tier ละ 1 ทีม</b> รวม 3 ทีม · เลือกซ้ำกับคนอื่นได้ · คะแนนคิดแยกกันทุก slot
    </div>
    <div id="reg-alert"></div>

    <div class="tier-pick tp-a">
      <div class="tp-hd">
        <span class="badge ba" style="font-size:12px;padding:4px 12px">Tier A</span>
        <span class="tp-name" style="color:var(--gold)">ทีมเต็ง</span>
        <span class="tp-meta">อันดับ 1–16 · ตัวคูณ × 1.0</span>
      </div>
      <select id="reg-ta"><option value="">— เลือกทีม Tier A —</option></select>
    </div>

    <div class="tier-pick tp-b">
      <div class="tp-hd">
        <span class="badge bb" style="font-size:12px;padding:4px 12px">Tier B</span>
        <span class="tp-name" style="color:var(--green-br)">ทีมกลาง</span>
        <span class="tp-meta">อันดับ 17–32 · ตัวคูณ × 1.5</span>
      </div>
      <select id="reg-tb"><option value="">— เลือกทีม Tier B —</option></select>
    </div>

    <div class="tier-pick tp-c">
      <div class="tp-hd">
        <span class="badge bc" style="font-size:12px;padding:4px 12px">Tier C</span>
        <span class="tp-name" style="color:var(--tier-c-c)">ม้ามืด</span>
        <span class="tp-meta">อันดับ 33–48 · ตัวคูณ × 2.0</span>
      </div>
      <select id="reg-tc"><option value="">— เลือกทีม Tier C —</option></select>
    </div>

    <button class="btn-primary" id="reg-btn" onclick="registerPlayer()" style="margin-top:4px">
      ✓ ยืนยันการเลือกทีม
    </button>
  </div>

  <div class="card">
    <div class="sec"><span class="sec-icon">👥</span> ผู้เข้าร่วมทั้งหมด</div>
    <table>
      <thead>
        <tr><th>ชื่อ</th><th>Tier A</th><th>Tier B</th><th>Tier C</th><th style="text-align:right">คะแนน</th><th></th></tr>
      </thead>
      <tbody id="players-body">
        <tr><td colspan="6" class="empty">ยังไม่มี</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- ══════════════════════════
     PANEL: MATCH INPUT (redirects to Admin)
══════════════════════════ -->
<div class="panel" id="panel-input">
  <div class="alert a-warning">⚠️ เฉพาะ Admin เท่านั้น — กรุณาเข้าสู่ระบบด้วย Admin PIN (0000) แล้วไปที่แท็บ ⚙️ Admin</div>
</div>

<!-- ══════════════════════════
     PANEL: TEAMS
══════════════════════════ -->
<div class="panel" id="panel-teams">
  <div class="card">
    <div class="sec"><span class="sec-icon">🌍</span> 48 ทีมบอลโลก 2026</div>
    <div class="grp-tabs" id="conf-tabs"></div>
    <table>
      <thead>
        <tr><th>#</th><th>ทีม</th><th>FIFA Rank</th><th>Tier</th><th>×</th></tr>
      </thead>
      <tbody id="teams-body"></tbody>
    </table>
  </div>
</div>

<!-- ══════════════════════════
     PANEL: RULES
══════════════════════════ -->
<div class="panel" id="panel-rules">
  <div class="card">
    <div class="sec"><span class="sec-icon">⏰</span> Deadline เลือกทีม</div>
    <div style="display:flex;align-items:center;gap:14px;padding:14px;background:var(--red-lt);border:1.5px solid #F5B4AE;border-radius:var(--radius-sm)">
      <span style="font-size:32px">🔒</span>
      <div>
        <div style="font-family:var(--font-display);font-size:15px;font-weight:600;letter-spacing:.04em;color:var(--text)">11 มิถุนายน 2026 · 19:00 UTC</div>
        <div style="font-size:12px;color:var(--muted);margin-top:3px">นัดแรก เม็กซิโก vs แอฟริกาใต้ · หลังจากนี้จะไม่สามารถเปลี่ยนทีมได้อีก</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="sec"><span class="sec-icon">📊</span> กติกาการให้คะแนน</div>
    <div class="rule-row"><span>ทีมชนะ (90 หรือ 120 นาที)</span><span class="rule-pts pos">+3</span></div>
    <div class="rule-row"><span>เสมอ</span><span class="rule-pts" style="color:var(--gold)">+1</span></div>
    <div class="rule-row"><span>แพ้</span><span class="rule-pts neu">0</span></div>
    <div class="rule-row"><span>ยิงประตูได้ (ต่อลูก)</span><span class="rule-pts pos">+1</span></div>
    <div class="rule-row"><span>คลีนชีต (ไม่เสียประตู)</span><span class="rule-pts pos">+1</span></div>
    <div class="rule-row"><span>ชนะจุดโทษ (รอบน็อคเอาท์)</span><span class="rule-pts pos">+2</span></div>
    <div class="rule-row"><span>โดนใบแดง (ต่อใบ)</span><span class="rule-pts neg">-1</span></div>
  </div>

  <div class="card">
    <div class="sec"><span class="sec-icon">🎯</span> ตัวคูณตาม Tier</div>
    <div class="mult-card">
      <span class="badge ba" style="font-size:13px;padding:5px 14px">Tier A</span>
      <div><div style="font-weight:500">อันดับ 1–16 · ทีมเต็ง</div><div style="font-size:11px;color:var(--muted)">ฝรั่งเศส, สเปน, อาร์เจนตินา ...</div></div>
      <span class="mult-x mx-a">×1.0</span>
    </div>
    <div class="mult-card">
      <span class="badge bb" style="font-size:13px;padding:5px 14px">Tier B</span>
      <div><div style="font-weight:500">อันดับ 17–32 · ทีมกลาง</div><div style="font-size:11px;color:var(--muted)">อุรุกวัย, ญี่ปุ่น, สวิตเซอร์แลนด์ ...</div></div>
      <span class="mult-x mx-b">×1.5</span>
    </div>
    <div class="mult-card">
      <span class="badge bc" style="font-size:13px;padding:5px 14px">Tier C</span>
      <div><div style="font-weight:500">อันดับ 33–48 · ม้ามืด</div><div style="font-size:11px;color:var(--muted)">อียิปต์, เฮติ, นิวซีแลนด์ ...</div></div>
      <span class="mult-x mx-c">×2.0</span>
    </div>
    <div style="font-size:12px;color:var(--muted);margin-top:12px;line-height:1.8">
      • คะแนนแต่ละทีมคิดแยกกัน แล้วรวมเป็นคะแนนรวมของผู้เล่น<br>
      • เลือกซ้ำกับผู้เล่นคนอื่นได้<br>
      • คะแนนรวม = Σ (คะแนนดิบ × ตัวคูณ Tier)
    </div>
  </div>
</div>

<!-- ══════════════════════════
     PANEL: ADMIN
══════════════════════════ -->
<div class="panel" id="panel-admin">

  <!-- Auto-sync status bar -->
  <div id="sync-status-bar" style="display:none" class="alert a-info" style="margin-bottom:1rem"></div>

  <!-- API Setup -->
  <div class="card">
    <div class="sec"><span class="sec-icon">🔑</span> ตั้งค่า API อัตโนมัติ</div>
    <div class="alert a-info" style="font-size:12px;margin-bottom:14px">
      ใช้ <b>football-data.org</b> (ฟรี 10 req/min) — สมัครที่ <a href="https://www.football-data.org/client/register" target="_blank" style="color:var(--green)">football-data.org</a> แล้วกรอก API Key ด้านล่าง
    </div>
    <div style="display:grid;gap:10px">
      <div>
        <div style="font-size:11px;color:var(--muted);margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">API Key (football-data.org)</div>
        <div style="display:flex;gap:8px">
          <input type="password" id="api-key-input" placeholder="กรอก API Key ของคุณ" autocomplete="off">
          <button class="btn btn-sm" onclick="toggleApiKeyVisibility()" id="api-key-eye" style="min-width:36px">👁</button>
        </div>
      </div>
      <div class="grid2">
        <div>
          <div style="font-size:11px;color:var(--muted);margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">ดึงข้อมูลทุก (นาที)</div>
          <select id="poll-interval">
            <option value="1">1 นาที (เฉพาะตอน Live)</option>
            <option value="3" selected>3 นาที</option>
            <option value="5">5 นาที</option>
            <option value="10">10 นาที</option>
          </select>
        </div>
        <div>
          <div style="font-size:11px;color:var(--muted);margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">สถานะ</div>
          <div id="api-status" style="height:40px;display:flex;align-items:center;font-size:13px;color:var(--muted)">⬜ ยังไม่ได้เปิดใช้งาน</div>
        </div>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <button class="btn-primary" onclick="saveApiKey()">💾 บันทึก &amp; เปิดใช้งาน</button>
        <button class="btn" onclick="fetchNow()">⚡ ดึงข้อมูลตอนนี้</button>
        <button class="btn btn-danger btn-sm" onclick="stopAutoSync()">⏹ หยุด Auto-sync</button>
      </div>
    </div>
  </div>

  <!-- Manual input still available -->
  <div class="card">
    <div class="sec"><span class="sec-icon">✏️</span> บันทึกผลด้วยตนเอง</div>
    <div id="inp-alert"></div>
    <div class="grid2" style="margin-bottom:12px">
      <div>
        <div style="font-size:11px;color:var(--muted);margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">ทีมเหย้า</div>
        <select id="m-home"><option value="">— เลือกทีม —</option></select>
      </div>
      <div>
        <div style="font-size:11px;color:var(--muted);margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">ทีมเยือน</div>
        <select id="m-away"><option value="">— เลือกทีม —</option></select>
      </div>
    </div>
    <div class="score-input-wrap">
      <input type="number" id="m-hg" class="score-big" min="0" value="0">
      <div class="score-vs">–</div>
      <input type="number" id="m-ag" class="score-big" min="0" value="0">
    </div>
    <div class="grid2" style="margin-bottom:12px">
      <div>
        <div style="font-size:11px;color:var(--muted);margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">🟥 ใบแดง เหย้า</div>
        <input type="number" id="m-hr" min="0" value="0">
      </div>
      <div>
        <div style="font-size:11px;color:var(--muted);margin-bottom:4px;letter-spacing:.05em;text-transform:uppercase">🟥 ใบแดง เยือน</div>
        <input type="number" id="m-ar" min="0" value="0">
      </div>
    </div>
    <div style="margin-bottom:12px">
      <label style="display:flex;align-items:center;gap:8px;cursor:pointer;font-size:13px">
        <input type="checkbox" id="m-ko" style="width:16px;height:16px;accent-color:var(--green)"> รอบน็อคเอาท์
      </label>
      <div id="pen-sec" style="display:none;margin-top:8px">
        <select id="m-pen">
          <option value="">— ไม่มีดวลจุดโทษ —</option>
          <option value="home">ทีมเหย้าชนะจุดโทษ</option>
          <option value="away">ทีมเยือนชนะจุดโทษ</option>
        </select>
      </div>
    </div>
    <div id="calc-prev" style="padding:12px;background:var(--green-lt);border:1.5px solid var(--border-gr);border-radius:var(--radius-sm);font-size:12px;color:var(--text-2);margin-bottom:12px">
      เลือกทีมและกรอกผลเพื่อดูการคำนวณ
    </div>
    <button class="btn-primary" onclick="submitMatch()">💾 บันทึกผลแมตช์</button>
  </div>

  <!-- Sync Log -->
  <div class="card">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:12px">
      <div class="sec" style="margin:0"><span class="sec-icon">📡</span> Log การดึงข้อมูล</div>
      <button class="btn btn-sm" onclick="clearLog()">🗑 ล้าง</button>
    </div>
    <div id="sync-log" style="max-height:260px;overflow-y:auto;font-family:monospace;font-size:11px;line-height:1.7;color:var(--text-2);background:var(--bg-surf);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px">
      <span style="color:var(--muted)">— ยังไม่มี log —</span>
    </div>
  </div>

</div>

</div><!-- /app -->

<script>
// ═══════════════════════════════════
// DATA
// ═══════════════════════════════════
const DEADLINE = new Date('2026-06-11T19:00:00Z');
const STORE_KEY = 'wc2026_fantasy_v4';

const TEAMS = [
  {name:'ฝรั่งเศส',flag:'🇫🇷',rank:1,conf:'UEFA',group:'E'},
  {name:'สเปน',flag:'🇪🇸',rank:2,conf:'UEFA',group:'F'},
  {name:'อาร์เจนตินา',flag:'🇦🇷',rank:3,conf:'CONMEBOL',group:'G'},
  {name:'อังกฤษ',flag:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',rank:4,conf:'UEFA',group:'H'},
  {name:'โปรตุเกส',flag:'🇵🇹',rank:5,conf:'UEFA',group:'I'},
  {name:'บราซิล',flag:'🇧🇷',rank:6,conf:'CONMEBOL',group:'C'},
  {name:'เนเธอร์แลนด์',flag:'🇳🇱',rank:7,conf:'UEFA',group:'J'},
  {name:'โมร็อกโก',flag:'🇲🇦',rank:8,conf:'CAF',group:'C'},
  {name:'เบลเยียม',flag:'🇧🇪',rank:9,conf:'UEFA',group:'K'},
  {name:'เยอรมนี',flag:'🇩🇪',rank:10,conf:'UEFA',group:'E'},
  {name:'โครเอเชีย',flag:'🇭🇷',rank:11,conf:'UEFA',group:'L'},
  {name:'โคลอมเบีย',flag:'🇨🇴',rank:13,conf:'CONMEBOL',group:'G'},
  {name:'เซเนกัล',flag:'🇸🇳',rank:14,conf:'CAF',group:'F'},
  {name:'เม็กซิโก',flag:'🇲🇽',rank:15,conf:'CONCACAF',group:'A'},
  {name:'สหรัฐอเมริกา',flag:'🇺🇸',rank:16,conf:'CONCACAF',group:'D'},
  {name:'อุรุกวัย',flag:'🇺🇾',rank:17,conf:'CONMEBOL',group:'H'},
  {name:'ญี่ปุ่น',flag:'🇯🇵',rank:18,conf:'AFC',group:'K'},
  {name:'สวิตเซอร์แลนด์',flag:'🇨🇭',rank:19,conf:'UEFA',group:'B'},
  {name:'อิหร่าน',flag:'🇮🇷',rank:21,conf:'AFC',group:'J'},
  {name:'ตุรกี',flag:'🇹🇷',rank:22,conf:'UEFA',group:'D'},
  {name:'เอกวาดอร์',flag:'🇪🇨',rank:23,conf:'CONMEBOL',group:'L'},
  {name:'ออสเตรีย',flag:'🇦🇹',rank:24,conf:'UEFA',group:'E'},
  {name:'เกาหลีใต้',flag:'🇰🇷',rank:25,conf:'AFC',group:'A'},
  {name:'ออสเตรเลีย',flag:'🇦🇺',rank:27,conf:'AFC',group:'D'},
  {name:'แคนาดา',flag:'🇨🇦',rank:30,conf:'CONCACAF',group:'B'},
  {name:'นอร์เวย์',flag:'🇳🇴',rank:32,conf:'UEFA',group:'I'},
  {name:'แอลจีเรีย',flag:'🇩🇿',rank:36,conf:'CAF',group:'J'},
  {name:'สวีเดน',flag:'🇸🇪',rank:37,conf:'UEFA',group:'G'},
  {name:'ปารากวัย',flag:'🇵🇾',rank:38,conf:'CONMEBOL',group:'D'},
  {name:'สกอตแลนด์',flag:'🏴󠁧󠁢󠁳󠁣󠁴󠁿',rank:43,conf:'UEFA',group:'C'},
  {name:'ปานามา',flag:'🇵🇦',rank:51,conf:'CONCACAF',group:'I'},
  {name:'DR คองโก',flag:'🇨🇩',rank:55,conf:'CAF',group:'F'},
  {name:'อียิปต์',flag:'🇪🇬',rank:33,conf:'CAF',group:'F'},
  {name:'ไอวอรี่โคสต์',flag:'🇨🇮',rank:39,conf:'CAF',group:'L'},
  {name:'เชโก',flag:'🇨🇿',rank:41,conf:'UEFA',group:'A'},
  {name:'อิรัก',flag:'🇮🇶',rank:56,conf:'AFC',group:'L'},
  {name:'ซาอุดีอาระเบีย',flag:'🇸🇦',rank:58,conf:'AFC',group:'H'},
  {name:'แอฟริกาใต้',flag:'🇿🇦',rank:60,conf:'CAF',group:'A'},
  {name:'เคปเวิร์ด',flag:'🇨🇻',rank:70,conf:'CAF',group:'K'},
  {name:'บอสเนีย',flag:'🇧🇦',rank:71,conf:'UEFA',group:'B'},
  {name:'กาน่า',flag:'🇬🇭',rank:73,conf:'CAF',group:'H'},
  {name:'เฮติ',flag:'🇭🇹',rank:79,conf:'CONCACAF',group:'C'},
  {name:'กูราเซา',flag:'🇨🇼',rank:81,conf:'CONCACAF',group:'E'},
  {name:'นิวซีแลนด์',flag:'🇳🇿',rank:88,conf:'OFC',group:'G'},
  {name:'กาตาร์',flag:'🇶🇦',rank:53,conf:'AFC',group:'B'},
  {name:'อุซเบกิสถาน',flag:'🇺🇿',rank:57,conf:'AFC',group:'K'},
  {name:'จอร์แดน',flag:'🇯🇴',rank:64,conf:'AFC',group:'I'},
  {name:'ตูนิเซีย',flag:'🇹🇳',rank:47,conf:'CAF',group:'G'},
];
TEAMS.sort((a,b)=>a.rank-b.rank);
TEAMS.forEach((t,i)=>{const p=i+1;t.tier=p<=16?'A':p<=32?'B':'C';t.mult=p<=16?1:p<=32?1.5:2;});

const FIXTURES=[
  {id:'f1',date:'2026-06-11',group:'A',home:'เม็กซิโก',away:'แอฟริกาใต้',venue:'Mexico City'},
  {id:'f2',date:'2026-06-11',group:'A',home:'เกาหลีใต้',away:'เชโก',venue:'Guadalajara'},
  {id:'f3',date:'2026-06-12',group:'B',home:'แคนาดา',away:'บอสเนีย',venue:'Toronto'},
  {id:'f4',date:'2026-06-12',group:'D',home:'สหรัฐอเมริกา',away:'ปารากวัย',venue:'Los Angeles'},
  {id:'f5',date:'2026-06-13',group:'B',home:'กาตาร์',away:'สวิตเซอร์แลนด์',venue:'San Francisco'},
  {id:'f6',date:'2026-06-13',group:'C',home:'บราซิล',away:'โมร็อกโก',venue:'New York/NJ'},
  {id:'f7',date:'2026-06-13',group:'C',home:'เฮติ',away:'สกอตแลนด์',venue:'Boston'},
  {id:'f8',date:'2026-06-13',group:'D',home:'ออสเตรเลีย',away:'ตุรกี',venue:'Vancouver'},
  {id:'f9',date:'2026-06-14',group:'E',home:'เยอรมนี',away:'กูราเซา',venue:'Houston'},
  {id:'f10',date:'2026-06-14',group:'E',home:'ฝรั่งเศส',away:'ออสเตรีย',venue:'Kansas City'},
  {id:'f11',date:'2026-06-14',group:'F',home:'สเปน',away:'DR คองโก',venue:'Dallas'},
  {id:'f12',date:'2026-06-14',group:'F',home:'เซเนกัล',away:'อียิปต์',venue:'Philadelphia'},
  {id:'f13',date:'2026-06-15',group:'G',home:'อาร์เจนตินา',away:'นิวซีแลนด์',venue:'Atlanta'},
  {id:'f14',date:'2026-06-15',group:'G',home:'โคลอมเบีย',away:'ตูนิเซีย',venue:'Miami'},
  {id:'f15',date:'2026-06-15',group:'H',home:'อังกฤษ',away:'ซาอุดีอาระเบีย',venue:'Seattle'},
  {id:'f16',date:'2026-06-15',group:'H',home:'อุรุกวัย',away:'กาน่า',venue:'Houston'},
  {id:'f17',date:'2026-06-16',group:'I',home:'โปรตุเกส',away:'ปานามา',venue:'Houston'},
  {id:'f18',date:'2026-06-16',group:'I',home:'อิรัก',away:'นอร์เวย์',venue:'Boston'},
  {id:'f19',date:'2026-06-16',group:'J',home:'เนเธอร์แลนด์',away:'อิหร่าน',venue:'Kansas City'},
  {id:'f20',date:'2026-06-16',group:'J',home:'อาร์เจนตินา',away:'แอลจีเรีย',venue:'Kansas City'},
  {id:'f21',date:'2026-06-17',group:'K',home:'เบลเยียม',away:'ญี่ปุ่น',venue:'Dallas'},
  {id:'f22',date:'2026-06-17',group:'K',home:'อุซเบกิสถาน',away:'เคปเวิร์ด',venue:'Miami'},
  {id:'f23',date:'2026-06-17',group:'L',home:'โครเอเชีย',away:'เอกวาดอร์',venue:'Atlanta'},
  {id:'f24',date:'2026-06-17',group:'L',home:'ไอวอรี่โคสต์',away:'อิรัก',venue:'Philadelphia'},
  {id:'f25',date:'2026-06-18',group:'A',home:'เชโก',away:'แอฟริกาใต้',venue:'Atlanta'},
  {id:'f26',date:'2026-06-18',group:'A',home:'เม็กซิโก',away:'เกาหลีใต้',venue:'Guadalajara'},
  {id:'f27',date:'2026-06-18',group:'B',home:'สวิตเซอร์แลนด์',away:'บอสเนีย',venue:'Los Angeles'},
  {id:'f28',date:'2026-06-18',group:'B',home:'แคนาดา',away:'กาตาร์',venue:'Vancouver'},
  {id:'f29',date:'2026-06-19',group:'C',home:'บราซิล',away:'เฮติ',venue:'Seattle'},
  {id:'f30',date:'2026-06-19',group:'C',home:'สกอตแลนด์',away:'โมร็อกโก',venue:'San Francisco'},
  {id:'f31',date:'2026-06-19',group:'D',home:'สหรัฐอเมริกา',away:'ออสเตรเลีย',venue:'Seattle'},
  {id:'f32',date:'2026-06-19',group:'D',home:'ปารากวัย',away:'ตุรกี',venue:'New York/NJ'},
  {id:'f33',date:'2026-06-20',group:'E',home:'ฝรั่งเศส',away:'เยอรมนี',venue:'San Francisco'},
  {id:'f34',date:'2026-06-20',group:'E',home:'ออสเตรีย',away:'กูราเซา',venue:'Dallas'},
  {id:'f35',date:'2026-06-20',group:'F',home:'สเปน',away:'เซเนกัล',venue:'Miami'},
  {id:'f36',date:'2026-06-20',group:'F',home:'DR คองโก',away:'อียิปต์',venue:'Boston'},
  {id:'f37',date:'2026-06-21',group:'G',home:'โคลอมเบีย',away:'นิวซีแลนด์',venue:'Atlanta'},
  {id:'f38',date:'2026-06-21',group:'G',home:'อาร์เจนตินา',away:'ตูนิเซีย',venue:'Kansas City'},
  {id:'f39',date:'2026-06-21',group:'H',home:'อังกฤษ',away:'กาน่า',venue:'Philadelphia'},
  {id:'f40',date:'2026-06-21',group:'H',home:'ซาอุดีอาระเบีย',away:'อุรุกวัย',venue:'Houston'},
  {id:'f41',date:'2026-06-22',group:'I',home:'โปรตุเกส',away:'นอร์เวย์',venue:'Los Angeles'},
  {id:'f42',date:'2026-06-22',group:'I',home:'ปานามา',away:'จอร์แดน',venue:'Seattle'},
  {id:'f43',date:'2026-06-22',group:'J',home:'เนเธอร์แลนด์',away:'แอลจีเรีย',venue:'New York/NJ'},
  {id:'f44',date:'2026-06-22',group:'J',home:'อิหร่าน',away:'ออสเตรีย',venue:'Miami'},
  {id:'f45',date:'2026-06-23',group:'K',home:'เบลเยียม',away:'อุซเบกิสถาน',venue:'Dallas'},
  {id:'f46',date:'2026-06-23',group:'K',home:'ญี่ปุ่น',away:'เคปเวิร์ด',venue:'San Francisco'},
  {id:'f47',date:'2026-06-23',group:'L',home:'โครเอเชีย',away:'ไอวอรี่โคสต์',venue:'Boston'},
  {id:'f48',date:'2026-06-23',group:'L',home:'เอกวาดอร์',away:'อิรัก',venue:'Kansas City'},
  {id:'f49',date:'2026-06-24',group:'A',home:'เชโก',away:'เม็กซิโก',venue:'Mexico City'},
  {id:'f50',date:'2026-06-24',group:'A',home:'แอฟริกาใต้',away:'เกาหลีใต้',venue:'Monterrey'},
  {id:'f51',date:'2026-06-24',group:'B',home:'สวิตเซอร์แลนด์',away:'แคนาดา',venue:'Vancouver'},
  {id:'f52',date:'2026-06-24',group:'B',home:'บอสเนีย',away:'กาตาร์',venue:'Toronto'},
  {id:'f53',date:'2026-06-25',group:'C',home:'บราซิล',away:'สกอตแลนด์',venue:'Boston'},
  {id:'f54',date:'2026-06-25',group:'C',home:'โมร็อกโก',away:'เฮติ',venue:'Dallas'},
  {id:'f55',date:'2026-06-25',group:'D',home:'สหรัฐอเมริกา',away:'ตุรกี',venue:'Los Angeles'},
  {id:'f56',date:'2026-06-25',group:'D',home:'ออสเตรเลีย',away:'ปารากวัย',venue:'Los Angeles'},
];


// ═══════════════════════════════════════════════════════════
// BACKEND — Google Apps Script (shared across all users)
// ⚙️  ตั้งค่า URL ตรงนี้ — แล้วแจกไฟล์นี้ให้ทุกคน
// ═══════════════════════════════════════════════════════════
const BAKED_GAS_URL = ''; //https://script.google.com/macros/s/AKfycbyGuoA-uOjsjambQ7MeAaaymMoLB3BBEts0qOBJEZjcM2ZmBu8e3a0nZ5aOY8jzYHeF/exec ← Admin วาง URL ตรงนี้ แล้ว Save As แจกทีม

let GAS_URL = BAKED_GAS_URL || localStorage.getItem('wc2026_gas_url') || '';
let state={players:{},matches:{},fixtureScores:{}};
let curUser=null,fixGroup='ALL',confFilter='ALL',curTab='leaderboard',cdInterval=null;
let pollInterval=null, lastSyncTs=0, syncBusy=false;

// ── persistence helpers ──────────────────────────────────
async function saveState(){
  // always write local cache first (instant)
  try{localStorage.setItem(STORE_KEY,JSON.stringify(state));}catch(e){}
  if(!GAS_URL)return;
  try{
    await fetch(GAS_URL,{method:'POST',body:JSON.stringify({action:'save',data:state})});
  }catch(e){ showSyncBadge('⚠️ บันทึกไม่สำเร็จ (offline?)','warn'); }
}

async function loadState(){
  // 1. load local cache immediately so UI isn't blank
  try{
    const raw=localStorage.getItem(STORE_KEY);
    if(raw){ state=JSON.parse(raw); applyFixtureScores(); }
  }catch(e){}
  // 2. if GAS URL set, fetch shared state from server
  if(GAS_URL) await syncFromServer();
}

async function syncFromServer(silent=false){
  if(syncBusy)return;
  syncBusy=true;
  if(!silent)showSyncBadge('🔄 กำลังซิงค์...','info');
  try{
    const r=await fetch(GAS_URL+'?action=load&t='+Date.now());
    if(!r.ok)throw new Error('HTTP '+r.status);
    const remote=await r.json();
    if(remote&&remote.players){
      state=remote;
      try{localStorage.setItem(STORE_KEY,JSON.stringify(state));}catch(e){}
      applyFixtureScores();
      render();
      lastSyncTs=Date.now();
      showSyncBadge('✅ ซิงค์ล่าสุด '+new Date().toLocaleTimeString('th-TH',{hour:'2-digit',minute:'2-digit',second:'2-digit'}),'ok');
    }
  }catch(e){
    showSyncBadge('❌ ซิงค์ไม่ได้ — ตรวจสอบ GAS URL','error');
  }finally{ syncBusy=false; }
}

function applyFixtureScores(){
  Object.entries(state.fixtureScores||{}).forEach(([id,sc])=>{
    const f=FIXTURES.find(x=>x.id===id);
    if(f){f.hScore=sc.h;f.aScore=sc.a;f.played=true;}
  });
}

function startPolling(){
  if(pollInterval)clearInterval(pollInterval);
  if(!GAS_URL)return;
  pollInterval=setInterval(()=>syncFromServer(true), 15000); // poll ทุก 15 วินาที
}

function showSyncBadge(msg, type='info'){
  const el=document.getElementById('sync-badge');
  if(!el)return;
  const colors={info:'var(--muted)',ok:'var(--green)',warn:'var(--gold)',error:'var(--red)'};
  el.style.color=colors[type]||'var(--muted)';
  el.textContent=msg;
  el.style.display='inline-flex';
}

// ═══ HELPERS ═══
function getTeam(n){return TEAMS.find(t=>t.name===n)}
function getFlag(n){const t=getTeam(n);return t?t.flag:'🏳'}
function getMult(n){const t=getTeam(n);return t?t.mult:1}
function isLocked(){return new Date()>=DEADLINE}
function pad(n){return String(n).padStart(2,'0')}
function tierBadge(tier){return`<span class="badge b${tier.toLowerCase()}">${tier}</span>`}
function teamTag(name,tier){
  const cls={'A':'ba','B':'bb','C':'bc'}[tier]||'ba';
  return name?`<span class="badge ${cls}">${getFlag(name)} ${name}</span>`:'<span style="color:var(--muted)">—</span>';
}

// ═══ PIN ═══
document.querySelectorAll('.pin-digit').forEach((el,i,arr)=>{
  el.addEventListener('input',()=>{if(el.value.length===1&&arr[i+1])arr[i+1].focus();});
  el.addEventListener('keydown',e=>{if(e.key==='Backspace'&&!el.value&&arr[i-1])arr[i-1].focus();});
});

// ═══ LOGIN ═══
function doLogin(){
  const name=document.getElementById('login-name').value.trim();
  const pin=[...document.querySelectorAll('.pin-digit')].map(i=>i.value).join('');
  const al=document.getElementById('login-alert');
  if(!name){al.className='alert a-danger';al.textContent='กรุณากรอกชื่อ';return;}
  if(pin.length<4){al.className='alert a-danger';al.textContent='กรุณากรอก PIN 4 หลัก';return;}
  const existing=Object.values(state.players).find(p=>p.name===name);
  if(existing){
    if(existing.pin!==pin){al.className='alert a-danger';al.textContent='PIN ไม่ถูกต้อง';return;}
    curUser={name,pin,isAdmin:false,id:existing.id};
  }else if(pin==='0000'){
    curUser={name,pin:'0000',isAdmin:true,id:'admin'};
  }else{
    const id='p'+Date.now();
    state.players[id]={id,name,pin,teamA:null,teamB:null,teamC:null,rawPts:0,totalPts:0};
    curUser={name,pin,isAdmin:false,id};
    saveState();
  }
  document.getElementById('login-modal').style.display='none';
  const chip=document.getElementById('user-chip');
  document.getElementById('user-chip-text').innerHTML=`<span class="badge ${curUser.isAdmin?'b-admin':'b-player'}" style="margin-right:2px">${curUser.isAdmin?'Admin':'Player'}</span> ${name}`;
  chip.style.display='inline-flex';
  document.getElementById('btn-logout').style.display='inline-flex';
  render();startCountdown();
}

function logout(){
  if(pollInterval){clearInterval(pollInterval);pollInterval=null;}
  curUser=null;
  document.getElementById('login-modal').style.display='flex';
  document.getElementById('login-name').value='';
  document.querySelectorAll('.pin-digit').forEach(i=>i.value='');
  document.getElementById('login-alert').innerHTML='';
  document.getElementById('user-chip').style.display='none';
  document.getElementById('btn-logout').style.display='none';
  document.getElementById('sync-badge').style.display='none';
  document.getElementById('deadline-banner').innerHTML='';
  if(cdInterval){clearInterval(cdInterval);cdInterval=null;}
}

// ═══ TABS ═══
function showTab(id){
  document.querySelectorAll('.tab').forEach((t,i)=>{
    ['leaderboard','fixtures','register','input','teams','rules'].forEach((tid,j)=>{
      if(i===j)t.classList.toggle('active',tid===id);
    });
  });
  document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
  document.getElementById('panel-'+id).classList.add('active');
  curTab=id;
  if(id==='input'){
    const ok=curUser?.isAdmin;
    document.getElementById('admin-gate').style.display=ok?'none':'block';
    document.getElementById('input-form').style.display=ok?'block':'none';
    if(ok)populateMatchSelects();
  }
  if(id==='fixtures')renderFixtures();
  if(id==='teams')renderTeams();
  if(id==='register'){populateRegSelects();updateRegPanel(isLocked());}
}

// ═══ COUNTDOWN ═══
function startCountdown(){if(cdInterval)clearInterval(cdInterval);updateBanner();cdInterval=setInterval(updateBanner,1000);}

function updateBanner(){
  const now=new Date(),diff=DEADLINE-now;
  const banner=document.getElementById('deadline-banner');
  if(diff<=0){
    banner.innerHTML=`<div class="countdown locked">
      <div>
        <div class="cd-label">🔒 ปิดรับการเลือกทีมแล้ว</div>
        <div class="cd-sub">Deadline ผ่านไปแล้ว · การแข่งขันเริ่มต้นแล้ว</div>
      </div>
    </div>`;
    updateRegPanel(true);
    if(cdInterval){clearInterval(cdInterval);cdInterval=null;}
    return;
  }
  const days=Math.floor(diff/86400000),hrs=Math.floor((diff%86400000)/3600000),
        mins=Math.floor((diff%3600000)/60000),secs=Math.floor((diff%60000)/1000);
  const cls=diff<3600000?'urgent':'';
  banner.innerHTML=`<div class="countdown ${cls}">
    <div>
      <div class="cd-label">⏰ เหลือเวลาเลือกทีม</div>
      <div class="cd-sub">Deadline: 11 มิ.ย. 2026 · 19:00 UTC · นัดแรก เม็กซิโก vs แอฟริกาใต้</div>
    </div>
    <div class="cd-units">
      <div class="cd-block"><div class="cd-num">${pad(days)}</div><div class="cd-lbl">วัน</div></div>
      <span class="cd-sep">:</span>
      <div class="cd-block"><div class="cd-num">${pad(hrs)}</div><div class="cd-lbl">ชม.</div></div>
      <span class="cd-sep">:</span>
      <div class="cd-block"><div class="cd-num">${pad(mins)}</div><div class="cd-lbl">นาที</div></div>
      <span class="cd-sep">:</span>
      <div class="cd-block"><div class="cd-num">${pad(secs)}</div><div class="cd-lbl">วินาที</div></div>
    </div>
  </div>`;
  updateRegPanel(false);
}

function updateRegPanel(locked){
  const info=document.getElementById('reg-deadline-info'),btn=document.getElementById('reg-btn');
  if(!info||!btn)return;
  const me=curUser?state.players[curUser.id]:null;
  if(locked){
    info.innerHTML=`<div class="alert a-danger" style="margin-bottom:1rem">🔒 หมดเวลาเลือกทีมแล้ว — ไม่สามารถเปลี่ยนทีมได้อีก</div>`;
    btn.disabled=true;btn.textContent='🔒 ปิดรับการเลือกทีมแล้ว';
    ['reg-ta','reg-tb','reg-tc'].forEach(id=>{const el=document.getElementById(id);if(el)el.disabled=true;});
  }else{
    if(me&&me.teamA){
      info.innerHTML=`<div class="alert a-info" style="margin-bottom:1rem">ทีมปัจจุบัน: <b>${getFlag(me.teamA)} ${me.teamA}</b> · <b>${getFlag(me.teamB||'')} ${me.teamB||'—'}</b> · <b>${getFlag(me.teamC||'')} ${me.teamC||'—'}</b></div>`;
    }else info.innerHTML='';
    btn.disabled=false;btn.textContent='✓ ยืนยันการเลือกทีม';
    ['reg-ta','reg-tb','reg-tc'].forEach(id=>{const el=document.getElementById(id);if(el)el.disabled=false;});
  }
}

// ═══ REGISTER ═══
function populateRegSelects(){
  ['A','B','C'].forEach(tier=>{
    const sel=document.getElementById('reg-t'+tier.toLowerCase());
    if(!sel)return;
    const me=curUser?state.players[curUser.id]:null;
    const myTeam=me?me['team'+tier]:null;
    sel.innerHTML=`<option value="">— เลือกทีม Tier ${tier} —</option>`+
      TEAMS.filter(t=>t.tier===tier).map(t=>
        `<option value="${t.name}"${t.name===myTeam?' selected':''}>${t.flag} ${t.name}</option>`
      ).join('');
  });
}

function registerPlayer(){
  if(!curUser||curUser.isAdmin)return;
  if(isLocked()){document.getElementById('reg-alert').className='alert a-danger';document.getElementById('reg-alert').textContent='❌ หมดเวลาเลือกทีมแล้ว';return;}
  const ta=document.getElementById('reg-ta').value,tb=document.getElementById('reg-tb').value,tc=document.getElementById('reg-tc').value;
  const al=document.getElementById('reg-alert');
  if(!ta||!tb||!tc){al.className='alert a-danger';al.textContent='กรุณาเลือกทีมครบทั้ง 3 Tier';return;}
  const me=state.players[curUser.id];
  if(!me){al.className='alert a-danger';al.textContent='ไม่พบบัญชี';return;}
  me.teamA=ta;me.teamB=tb;me.teamC=tc;
  al.className='alert a-success';al.textContent=`✓ บันทึกแล้ว: ${getFlag(ta)} ${ta} | ${getFlag(tb)} ${tb} | ${getFlag(tc)} ${tc}`;
  saveState();render();updateRegPanel(false);
}

// ═══ SCORING ═══
function calcRaw(goals,conc,res,reds,penWin){
  let p=0;if(res==='win')p+=3;else if(res==='draw')p+=1;
  p+=goals;if(conc===0)p+=1;if(penWin)p+=2;p-=reds;return p;
}

function submitMatch(){
  if(!curUser?.isAdmin)return;
  const ht=document.getElementById('m-home').value,at=document.getElementById('m-away').value;
  const hg=+document.getElementById('m-hg').value||0,ag=+document.getElementById('m-ag').value||0;
  const hr=+document.getElementById('m-hr').value||0,ar=+document.getElementById('m-ar').value||0;
  const ko=document.getElementById('m-ko').checked,pen=document.getElementById('m-pen').value;
  const al=document.getElementById('inp-alert');
  if(!ht||!at){al.className='alert a-danger';al.textContent='เลือกทีมทั้งสอง';return;}
  if(ht===at){al.className='alert a-danger';al.textContent='ทีมต้องไม่ซ้ำกัน';return;}
  let hRes='draw',aRes='draw';
  if(hg>ag){hRes='win';aRes='lose';}else if(hg<ag){hRes='lose';aRes='win';}
  const mid='m'+Date.now();
  if(!state.matches)state.matches={};
  state.matches[mid]={id:mid,home:ht,away:at,hGoals:hg,aGoals:ag,hRed:hr,aRed:ar,ko,pen,ts:Date.now()};
  Object.values(state.players).forEach(p=>{
    [{t:p.teamA},{t:p.teamB},{t:p.teamC}].forEach(({t})=>{
      if(!t)return;
      let res=null,goals=0,conc=0,reds=0,penW=false;
      if(t===ht){res=hRes;goals=hg;conc=ag;reds=hr;penW=pen==='home';}
      else if(t===at){res=aRes;goals=ag;conc=hg;reds=ar;penW=pen==='away';}
      if(res){const raw=calcRaw(goals,conc,res,reds,penW);p.rawPts=(p.rawPts||0)+raw;p.totalPts=Math.round(((p.totalPts||0)+raw*getMult(t))*10)/10;}
    });
  });
  const fx=FIXTURES.find(f=>f.home===ht&&f.away===at);
  if(fx){fx.hScore=hg;fx.aScore=ag;fx.played=true;if(!state.fixtureScores)state.fixtureScores={};state.fixtureScores[fx.id]={h:hg,a:ag};}
  al.className='alert a-success';al.textContent=`✓ ${getFlag(ht)} ${ht} ${hg}–${ag} ${at} ${getFlag(at)} บันทึกแล้ว`;
  ['m-home','m-away'].forEach(id=>document.getElementById(id).value='');
  ['m-hg','m-ag','m-hr','m-ar'].forEach(id=>document.getElementById(id).value=0);
  document.getElementById('m-ko').checked=false;document.getElementById('pen-sec').style.display='none';
  document.getElementById('calc-prev').textContent='เลือกทีมและกรอกผลเพื่อดูการคำนวณ';
  saveState();render();
}

function populateMatchSelects(){
  const opts=TEAMS.map(t=>`<option value="${t.name}">${t.flag} ${t.name}</option>`).join('');
  ['m-home','m-away'].forEach(id=>{document.getElementById(id).innerHTML='<option value="">— เลือกทีม —</option>'+opts;document.getElementById(id).onchange=previewCalc;});
  ['m-hg','m-ag','m-hr','m-ar'].forEach(id=>document.getElementById(id).oninput=previewCalc);
  document.getElementById('m-ko').onchange=function(){document.getElementById('pen-sec').style.display=this.checked?'block':'none';};
  document.getElementById('m-pen').onchange=previewCalc;
}

function previewCalc(){
  const ht=document.getElementById('m-home').value,at=document.getElementById('m-away').value,el=document.getElementById('calc-prev');
  if(!ht||!at){el.textContent='เลือกทีมและกรอกผลเพื่อดูการคำนวณ';return;}
  const hg=+document.getElementById('m-hg').value||0,ag=+document.getElementById('m-ag').value||0;
  const hr=+document.getElementById('m-hr').value||0,ar=+document.getElementById('m-ar').value||0;
  const pen=document.getElementById('m-pen').value;
  let hr2='draw',ar2='draw';if(hg>ag){hr2='win';ar2='lose';}else if(hg<ag){hr2='lose';ar2='win';}
  const hR=calcRaw(hg,ag,hr2,hr,pen==='home'),aR=calcRaw(ag,hg,ar2,ar,pen==='away');
    el.innerHTML=`<span style="color:var(--text)">${getFlag(ht)} <b>${ht}</b></span>: ดิบ <b style="color:var(--green)">${hR}</b> × ${getMult(ht)} = <b style="color:var(--gold)">${Math.round(hR*getMult(ht)*10)/10}</b>&nbsp;&nbsp;·&nbsp;&nbsp;<span style="color:var(--text)">${getFlag(at)} <b>${at}</b></span>: ดิบ <b style="color:var(--green)">${aR}</b> × ${getMult(at)} = <b style="color:var(--gold)">${Math.round(aR*getMult(at)*10)/10}</b>`;
}

// ═══ FIXTURES ═══
function renderFixtures(){
  const groups=['A','B','C','D','E','F','G','H','I','J','K','L'];
  document.getElementById('grp-tabs').innerHTML=
    ['ALL',...groups].map(g=>`<span class="grp-tab${fixGroup===g?' active':''}" onclick="fixGroup='${g}';renderFixtures()">${g==='ALL'?'ทั้งหมด':'กลุ่ม '+g}</span>`).join('');
  const fx=fixGroup==='ALL'?FIXTURES:FIXTURES.filter(f=>f.group===fixGroup);
  let html='',curDate='';
  fx.forEach(f=>{
    if(f.date!==curDate){curDate=f.date;html+=`<div class="fix-date-hd">${new Date(f.date).toLocaleDateString('th-TH',{weekday:'long',day:'numeric',month:'long'})}</div>`;}
    const sc=f.played&&f.hScore!==undefined;
    html+=`<div class="fix-row">
      <span class="fix-grp">กลุ่ม ${f.group}</span>
      <span class="fix-home">${getFlag(f.home)} ${f.home}</span>
      <span class="fix-score${sc?'':' upcoming'}">${sc?f.hScore+'–'+f.aScore:'vs'}</span>
      <span class="fix-away">${getFlag(f.away)} ${f.away}</span>
      ${sc?'<span class="badge b-ft">FT</span>':''}
    </div>`;
  });
  document.getElementById('fix-list').innerHTML=html||'<div class="empty">ไม่มีแมตช์</div>';
}

// ═══ TEAMS ═══
function renderTeams(){
  const confs=['ALL','UEFA','CONMEBOL','AFC','CAF','CONCACAF','OFC'];
  document.getElementById('conf-tabs').innerHTML=confs.map(c=>`<span class="grp-tab${confFilter===c?' active':''}" onclick="confFilter='${c}';renderTeams()">${c==='ALL'?'ทั้งหมด':c}</span>`).join('');
  document.getElementById('teams-body').innerHTML=(confFilter==='ALL'?TEAMS:TEAMS.filter(t=>t.conf===confFilter)).map(t=>`<tr>
    <td style="color:var(--muted);font-size:12px">${TEAMS.indexOf(t)+1}</td>
    <td>${t.flag} <span style="font-weight:500">${t.name}</span></td>
    <td style="color:var(--muted);font-size:12px">${t.rank}</td>
    <td>${tierBadge(t.tier)}</td>
    <td style="font-family:var(--font-display);font-weight:700;color:${t.tier==='A'?'var(--gold)':t.tier==='B'?'var(--green)':'var(--tier-c-c)'}">${t.mult}</td>
  </tr>`).join('');
}

// ═══ MAIN RENDER ═══
function render(){
  const players=Object.values(state.players).filter(p=>p.teamA||p.teamB||p.teamC).sort((a,b)=>b.totalPts-a.totalPts);
  document.getElementById('s-players').textContent=players.length;
  document.getElementById('s-matches').textContent=Object.keys(state.matches||{}).length;
  document.getElementById('s-top').textContent=players[0]?players[0].name:'—';

  const trophies=['🥇','🥈','🥉'];
  document.getElementById('lb-body').innerHTML=players.length?players.map((p,i)=>`<tr>
    <td class="rank-cell">${trophies[i]||`<span style="color:var(--muted)">${i+1}</span>`}</td>
    <td style="font-weight:500">${p.name}${p.id===curUser?.id?` <span class="badge b-player" style="font-size:9px">คุณ</span>`:''}</td>
    <td>${teamTag(p.teamA,'A')}</td>
    <td>${teamTag(p.teamB,'B')}</td>
    <td>${teamTag(p.teamC,'C')}</td>
    <td class="raw-cell">${p.rawPts||0}</td>
    <td class="pts-cell" style="color:var(--green)">${p.totalPts||0}</td>
  </tr>`).join(''):'<tr><td colspan="7" class="empty">ยังไม่มีผู้เข้าร่วม</td></tr>';

  const matchList=Object.values(state.matches||{}).sort((a,b)=>b.ts-a.ts).slice(0,6);
  document.getElementById('match-hist').innerHTML=matchList.length?matchList.map(m=>`<div class="fix-row">
    <span class="fix-grp" style="color:var(--muted)">${new Date(m.ts).toLocaleDateString('th-TH',{day:'numeric',month:'short'})}</span>
    <span class="fix-home">${getFlag(m.home)} ${m.home}</span>
    <span class="fix-score">${m.hGoals}–${m.aGoals}</span>
    <span class="fix-away">${getFlag(m.away)} ${m.away}</span>
    <span class="badge b-green" style="font-size:9px">FT</span>
  </div>`).join(''):'<div class="empty">ยังไม่มีแมตช์</div>';

  document.getElementById('players-body').innerHTML=Object.values(state.players).length?
    Object.values(state.players).map(p=>`<tr>
      <td style="font-weight:500">${p.name}${p.id===curUser?.id?` <span class="badge b-player" style="font-size:9px">คุณ</span>`:''}</td>
      <td>${teamTag(p.teamA,'A')}</td>
      <td>${teamTag(p.teamB,'B')}</td>
      <td>${teamTag(p.teamC,'C')}</td>
      <td style="text-align:right;font-family:var(--font-display);font-size:16px;font-weight:700;color:var(--green)">${p.totalPts||0}</td>
      <td>${curUser?.isAdmin?`<button class="btn btn-sm btn-danger" onclick="removePlayer('${p.id}')">🗑</button>`:''}</td>
    </tr>`).join('')
    :'<tr><td colspan="6" class="empty">ยังไม่มี</td></tr>';

  if(curTab==='fixtures')renderFixtures();
  if(curTab==='teams')renderTeams();
  if(curTab==='register'){populateRegSelects();updateRegPanel(isLocked());}
}

function removePlayer(id){
  if(!curUser?.isAdmin)return;
  if(!confirm('ลบผู้เล่นนี้?'))return;
  delete state.players[id];saveState();render();
}

// ═══ GAS URL — BAKE INTO FILE & DOWNLOAD ═══

function initGasStatusUI(){
  const el=document.getElementById('gas-connection-status');
  if(!el)return;
  if(GAS_URL){
    el.innerHTML=`<div class="alert a-success" style="margin-bottom:10px;font-size:12px">
      🟢 เชื่อมต่อฐานข้อมูลกลางแล้ว — ข้อมูลแชร์กับทุกคน<br>
      <span style="font-size:10px;opacity:.8;word-break:break-all">${GAS_URL.slice(0,60)}...</span>
    </div>`;
    document.getElementById('gas-setup-section').style.display='none';
  }else{
    el.innerHTML=`<div class="alert a-warning" style="margin-bottom:10px;font-size:12px">
      ⚪ ยังไม่ได้เชื่อมต่อฐานข้อมูลกลาง — ข้อมูลเก็บเฉพาะในเครื่องนี้เท่านั้น
    </div>`;
  }
}

function applyAndBakeUrl(){
  const url=(document.getElementById('gas-url-input')?.value||'').trim();
  if(!url){ alert('กรุณากรอก GAS URL ก่อน'); return; }
  if(!url.startsWith('https://script.google.com')){
    alert('URL ต้องเริ่มต้นด้วย https://script.google.com'); return;
  }
  // ทดสอบการเชื่อมต่อก่อน แล้วค่อย bake
  const btn=event.target;
  btn.textContent='⏳ กำลังทดสอบ...'; btn.disabled=true;
  fetch(url+'?action=ping&t='+Date.now())
    .then(r=>r.json())
    .then(d=>{
      if(!d.ok)throw new Error('GAS ตอบกลับผิดรูปแบบ');
      bakeUrlIntoFile(url);
    })
    .catch(e=>{
      btn.textContent='ใช้งาน'; btn.disabled=false;
      if(confirm(`⚠️ ทดสอบไม่สำเร็จ: ${e.message}\n\nต้องการฝัง URL ไว้ในไฟล์โดยไม่ทดสอบหรือไม่?`)){
        bakeUrlIntoFile(url);
      }
    });
}

function bakeUrlIntoFile(url){
  // ดึง source HTML ของไฟล์ปัจจุบัน แทนที่ BAKED_GAS_URL แล้ว download
  fetch(location.href)
    .then(r=>r.text())
    .then(html=>{
      // แทนที่ค่า BAKED_GAS_URL ในไฟล์
      const newHtml=html.replace(
        /const BAKED_GAS_URL = '.*?';/,
        `const BAKED_GAS_URL = '${url}';`
      );
      if(newHtml===html){
        alert('❌ ไม่พบ BAKED_GAS_URL ในไฟล์ — อาจเป็นเพราะเปิดจาก cache\nลองกด Ctrl+Shift+R แล้วลองใหม่');
        return;
      }
      // trigger download
      const blob=new Blob([newHtml],{type:'text/html;charset=utf-8'});
      const a=document.createElement('a');
      a.href=URL.createObjectURL(blob);
      a.download='wc2026_fantasy.html';
      a.click();
      URL.revokeObjectURL(a.href);
      // ใช้ URL ใน session ปัจจุบันด้วย
      GAS_URL=url;
      localStorage.setItem('wc2026_gas_url',url);
      syncFromServer(); startPolling();
      initGasStatusUI();
      alert('✅ ดาวน์โหลดไฟล์ใหม่แล้ว!\n\nแจกไฟล์ wc2026_fantasy.html ให้ทีม\nทุกคนเปิดไฟล์นั้นจะเชื่อมต่อฐานข้อมูลกลางได้เลยโดยไม่ต้องตั้งค่า');
    })
    .catch(()=>{
      // fetch ไม่ได้เพราะ file:// protocol — ให้ user แก้ไขเอง
      showManualBakeInstructions(url);
    });
}

function showManualBakeInstructions(url){
  alert(
    `📋 วิธีฝัง URL ด้วยตนเอง (เพราะเปิดจาก file:// ไม่สามารถ auto-download ได้)\n\n` +
    `1. เปิดไฟล์ wc2026_fantasy.html ด้วย Notepad หรือ VSCode\n` +
    `2. ค้นหา: const BAKED_GAS_URL = '';\n` +
    `3. แทนที่ด้วย: const BAKED_GAS_URL = '${url}';\n` +
    `4. บันทึกไฟล์ แล้วแจกให้ทีม\n\n` +
    `URL ที่ต้องวาง:\n${url}`
  );
  // ใช้ในเครื่องนี้ก่อนแม้ยังไม่ได้แก้ไฟล์
  GAS_URL=url;
  localStorage.setItem('wc2026_gas_url',url);
  syncFromServer(); startPolling(); initGasStatusUI();
}

function saveGasUrl(){ applyAndBakeUrl(); }
function clearGasUrl(){
  GAS_URL=''; localStorage.removeItem('wc2026_gas_url');
  if(pollInterval){clearInterval(pollInterval);pollInterval=null;}
  initGasStatusUI();
  showSyncBadge('ล้าง GAS URL แล้ว','warn');
}

async function testGasConnection(){
  if(!GAS_URL){ alert('ยังไม่ได้ตั้งค่า GAS URL'); return; }
  showSyncBadge('🔄 ทดสอบ...','info');
  try{
    const r=await fetch(GAS_URL+'?action=ping&t='+Date.now());
    const d=await r.json();
    if(d.ok){ showSyncBadge('✅ เชื่อมต่อสำเร็จ','ok'); alert('✅ เชื่อมต่อสำเร็จ!'); }
    else throw new Error(JSON.stringify(d));
  }catch(e){ showSyncBadge('❌ เชื่อมต่อไม่ได้','error'); alert('❌ '+e.message); }
}

function showGasGuide(){ document.getElementById('gas-guide-modal').style.display='flex'; }
function closeGasGuide(){ document.getElementById('gas-guide-modal').style.display='none'; }

// ═══ INIT ═══
loadState().then(()=>{ render(); startPolling(); });
initGasStatusUI();
</script>
<!-- ════ GAS GUIDE MODAL ════ -->
<div id="gas-guide-modal" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:300;align-items:center;justify-content:center;backdrop-filter:blur(4px)">
  <div style="background:#fff;border-radius:16px;padding:1.75rem;width:640px;max-width:95vw;max-height:90vh;overflow-y:auto;box-shadow:0 20px 60px rgba(0,0,0,.3)">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:1rem">
      <div style="font-family:var(--font-display);font-size:18px;font-weight:700;letter-spacing:.04em">📖 วิธีสร้าง Google Apps Script</div>
      <button onclick="closeGasGuide()" class="btn btn-sm">✕ ปิด</button>
    </div>

    <div class="alert a-info" style="margin-bottom:1rem;font-size:13px">
      Google Apps Script ทำหน้าที่เป็น <b>database ฟรี</b> — ทุกคนที่เปิดเว็บจะเห็นข้อมูลชุดเดียวกัน sync ทุก 15 วินาที
    </div>

    <div style="display:grid;gap:12px">

      <div style="padding:12px 14px;background:var(--bg-surf);border:1.5px solid var(--border);border-radius:var(--radius-sm)">
        <div style="font-weight:600;margin-bottom:6px">ขั้นตอนที่ 1 — สร้าง Apps Script</div>
        <div style="font-size:13px;color:var(--text-2);line-height:1.8">
          1. เปิด <a href="https://script.google.com" target="_blank" style="color:var(--green);font-weight:600">script.google.com</a><br>
          2. คลิก <b>+ โปรเจกต์ใหม่</b><br>
          3. ลบโค้ดเดิมออกทั้งหมด แล้ว <b>วางโค้ดด้านล่าง</b><br>
          4. คลิก 💾 บันทึก
        </div>
      </div>

      <div>
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:6px">
          <div style="font-weight:600;font-size:13px">โค้ด Apps Script (คัดลอกทั้งหมด)</div>
          <button onclick="copyGasCode()" class="btn btn-sm" style="font-size:11px">📋 คัดลอก</button>
        </div>
        <pre id="gas-code" style="background:#1A2820;color:#A8F0C0;padding:14px;border-radius:var(--radius-sm);font-size:11px;overflow-x:auto;line-height:1.6;white-space:pre-wrap">const SHEET_NAME = 'WC2026';

function doGet(e) {
  const action = e.parameter.action;
  if (action === 'ping') return jsonRes({ok:true});
  if (action === 'load') return jsonRes(loadData());
  return jsonRes({error:'unknown action'});
}

function doPost(e) {
  try {
    const body = JSON.parse(e.postData.contents);
    if (body.action === 'save') {
      saveData(body.data);
      return jsonRes({ok:true});
    }
  } catch(err) { return jsonRes({error:err.message}); }
}

function getSheet() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sh = ss.getSheetByName(SHEET_NAME);
  if (!sh) { sh = ss.insertSheet(SHEET_NAME); sh.getRange('A1').setValue('{}'); }
  return sh;
}

function loadData() {
  try {
    const val = getSheet().getRange('A1').getValue();
    return val ? JSON.parse(val) : {};
  } catch(e) { return {}; }
}

function saveData(data) {
  getSheet().getRange('A1').setValue(JSON.stringify(data));
}

function jsonRes(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}</pre>
      </div>

      <div style="padding:12px 14px;background:var(--bg-surf);border:1.5px solid var(--border);border-radius:var(--radius-sm)">
        <div style="font-weight:600;margin-bottom:6px">ขั้นตอนที่ 2 — Deploy</div>
        <div style="font-size:13px;color:var(--text-2);line-height:1.9">
          1. คลิก <b>Deploy → New deployment</b> (มุมขวาบน)<br>
          2. เลือก Type: <b>Web app</b><br>
          3. Execute as: <b>Me</b><br>
          4. Who has access: <b>Anyone</b> ← สำคัญมาก!<br>
          5. คลิก <b>Deploy</b> → Copy URL ที่ได้
        </div>
      </div>

      <div style="padding:12px 14px;background:var(--green-lt);border:1.5px solid var(--border-gr);border-radius:var(--radius-sm)">
        <div style="font-weight:600;margin-bottom:6px;color:var(--green)">ขั้นตอนที่ 3 — วาง URL ในแอป</div>
        <div style="font-size:13px;color:var(--text-2);line-height:1.8">
          นำ URL ที่ได้ (รูปแบบ <code style="background:var(--bg);padding:1px 5px;border-radius:3px">https://script.google.com/macros/s/.../exec</code>)<br>
          วางในช่อง <b>Google Apps Script URL</b> ที่หน้า Login แล้วคลิก <b>บันทึก</b>
        </div>
      </div>

      <div class="alert a-warning" style="font-size:12px">
        <b>หมายเหตุ:</b> ครั้งแรก Google อาจขอให้ Authorize — คลิก Allow ได้เลย เป็นโค้ดของคุณเอง
      </div>

    </div>

    <button class="btn-primary btn-full" style="margin-top:1rem" onclick="closeGasGuide()">เข้าใจแล้ว ✓</button>
  </div>
</div>

<script>
function copyGasCode(){
  const code=document.getElementById('gas-code').textContent;
  navigator.clipboard.writeText(code).then(()=>{
    const btn=event.target;btn.textContent='✅ คัดลอกแล้ว!';
    setTimeout(()=>btn.textContent='📋 คัดลอก',2000);
  });
}
</script>

</body>
</html>
