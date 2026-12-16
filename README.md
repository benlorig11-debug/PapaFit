<!DOCTYPE html>
<html lang="de">
<head>
  
      
<link rel="manifest" href="./manifest.webmanifest">
<meta name="theme-color" content="#0b1220">

	  
	  <!-- PapaFit App Icon -->
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='22' fill='%230b1220'/%3E%3Cpath d='M20 35h8v30h-8z M32 28h8v44h-8z M60 28h8v44h-8z M72 35h8v30h-8z M40 46h20v8H40z' fill='%2300aaff'/%3E%3C/svg%3E">
  <meta name="apple-mobile-web-app-title" content="PapaFit">
  <meta name="theme-color" content="#0b1220">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="application-name" content="PapaFit">
  
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#101210">
  <title>PapaFit – Dein Aktivitäts-Tracker</title>
  <style>
    :root {
      --bg: #0d0f0e;
      --panel: #151916;
      --panel-2: #1b201c;
      --panel-3: #222923;
      --line: #2a332c;
      --text: #f2f5f1;
      --muted: #9aa59b;
      --soft: #c4cdc5;
      --accent: #c4f36b;
      --accent-dark: #91c83d;
      --danger: #ff7777;
      --radius: 20px;
      --shadow: 0 18px 50px rgba(0,0,0,.26);
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle at 75% -15%, rgba(166,214,99,.09), transparent 30%), var(--bg);
      color: var(--text);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    button, input, select, textarea { font: inherit; }
    button { cursor: pointer; }
    button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible {
      outline: 2px solid var(--accent); outline-offset: 3px;
    }

    .app { display: flex; min-height: 100vh; }
    .sidebar {
      width: 248px; flex: 0 0 248px; padding: 28px 18px;
      border-right: 1px solid var(--line); background: rgba(15,18,16,.92);
      display: flex; flex-direction: column; position: sticky; top: 0; height: 100vh;
    }
    .brand { display: flex; align-items: center; gap: 12px; padding: 0 12px 38px; }
    .brand-mark {
      width: 39px; height: 39px; border-radius: 13px; display: grid; place-items: center;
      color: #17200e; background: var(--accent); font-weight: 900; font-size: 21px;
      box-shadow: 0 5px 22px rgba(196,243,107,.14);
    }
    .brand-name { font-size: 20px; font-weight: 800; letter-spacing: -.8px; }
    .brand-name span { color: var(--accent); }
    .nav-label { color: #68736a; font-size: 10px; text-transform: uppercase; letter-spacing: 1.7px; padding: 0 13px 12px; font-weight: 800; }
    .nav { display: grid; gap: 7px; }
    .nav-btn {
      border: 0; background: transparent; color: var(--muted); text-align: left;
      border-radius: 12px; padding: 13px 14px; display: flex; align-items: center; gap: 13px;
      transition: .18s ease; font-size: 14px; font-weight: 650;
    }
    .nav-btn:hover { background: var(--panel-2); color: var(--text); }
    .nav-btn.active { color: var(--accent); background: rgba(196,243,107,.09); }
    .nav-icon { width: 20px; text-align: center; font-size: 17px; }
    .sidebar-bottom { margin-top: auto; }
    .profile-card { border: 1px solid var(--line); border-radius: 15px; padding: 13px; display: flex; gap: 10px; align-items: center; background: var(--panel); }
    .avatar { width: 35px; height: 35px; border-radius: 50%; display: grid; place-items: center; background: #303b2b; color: var(--accent); font-weight: 800; }
    .profile-name { font-size: 12px; font-weight: 750; }
    .profile-sub { color: var(--muted); font-size: 10px; margin-top: 3px; }

    .main { width: min(100% - 248px, 1440px); margin: 0 auto; padding: 30px clamp(20px, 4vw, 58px) 55px; }
    .topbar { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin-bottom: 36px; }
    .eyebrow { color: var(--muted); font-size: 12px; letter-spacing: .3px; }
    .page-title { font-size: clamp(25px, 3vw, 34px); letter-spacing: -1.2px; margin: 5px 0 0; font-weight: 800; }
    .top-actions { display: flex; align-items: center; gap: 10px; }
    .date-pill { border: 1px solid var(--line); color: var(--soft); background: var(--panel); padding: 10px 13px; border-radius: 11px; font-size: 12px; }
    .primary-btn, .secondary-btn, .danger-btn {
      border: 0; border-radius: 11px; padding: 11px 16px; font-weight: 800; font-size: 12px;
      transition: transform .16s ease, background .16s ease;
    }
    .primary-btn { background: var(--accent); color: #17200f; }
    .primary-btn:hover { background: #d3ff7e; transform: translateY(-1px); }
    .secondary-btn { background: var(--panel-3); color: var(--text); border: 1px solid var(--line); }
    .secondary-btn:hover { background: #2b352d; }
    .danger-btn { color: var(--danger); background: rgba(255,119,119,.1); }

    .page { display: none; animation: appear .2s ease; }
    .page.active { display: block; }
    @keyframes appear { from { opacity: .4; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }
    .section-heading { display: flex; justify-content: space-between; align-items: end; gap: 16px; margin: 31px 0 16px; }
    .section-heading h2 { margin: 0; font-size: 17px; letter-spacing: -.35px; }
    .section-heading p { color: var(--muted); font-size: 12px; margin: 5px 0 0; }
    .text-btn { border: 0; background: transparent; color: var(--accent); font-size: 12px; font-weight: 800; padding: 6px 0; }

    .welcome-card {
      min-height: 218px; padding: 29px 31px; border: 1px solid #35432d; border-radius: 22px;
      background: linear-gradient(112deg, #202a1d 0%, #192119 53%, #172019 100%);
      display: flex; justify-content: space-between; align-items: center; overflow: hidden; position: relative;
    }
    .welcome-card::after { content: ""; position: absolute; width: 290px; height: 290px; border: 1px solid rgba(196,243,107,.13); border-radius: 50%; right: 7%; top: -90px; box-shadow: 0 0 0 28px rgba(196,243,107,.025), 0 0 0 58px rgba(196,243,107,.02); }
    .welcome-copy { position: relative; z-index: 1; max-width: 470px; }
    .welcome-kicker { color: var(--accent); font-size: 11px; letter-spacing: 1.8px; text-transform: uppercase; font-weight: 850; }
    .welcome-copy h2 { font-size: clamp(26px, 4vw, 39px); letter-spacing: -1.5px; line-height: 1.1; margin: 12px 0 10px; }
    .welcome-copy p { margin: 0 0 22px; color: #aeb9ad; font-size: 13px; line-height: 1.6; }
    .welcome-symbol { position: relative; z-index: 1; width: 142px; height: 142px; margin: 0 6% 0 20px; border-radius: 50%; display: grid; place-items: center; color: var(--accent); font-size: 62px; background: radial-gradient(circle, rgba(196,243,107,.17), rgba(196,243,107,.025) 65%); border: 1px solid rgba(196,243,107,.18); }

    .stats-grid { display: grid; grid-template-columns: repeat(4, minmax(0,1fr)); gap: 13px; }
    .stat-card { background: var(--panel); border: 1px solid var(--line); border-radius: 16px; padding: 17px 18px; min-height: 116px; }
    .stat-top { display: flex; align-items: center; justify-content: space-between; color: var(--muted); font-size: 11px; }
    .stat-icon { width: 28px; height: 28px; display: grid; place-items: center; border-radius: 9px; background: var(--panel-3); font-size: 14px; }
    .stat-value { margin-top: 12px; font-weight: 850; font-size: 25px; letter-spacing: -.8px; }
    .stat-unit { color: var(--muted); font-size: 11px; font-weight: 550; margin-left: 4px; letter-spacing: 0; }

    .dashboard-grid { display: grid; grid-template-columns: minmax(0,1.35fr) minmax(270px,.8fr); gap: 15px; }
    .panel { background: var(--panel); border: 1px solid var(--line); border-radius: 17px; padding: 20px; min-width: 0; }
    .panel-title-row { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
    .panel-title-row h3 { margin: 0; font-size: 14px; }
    .panel-sub { color: var(--muted); font-size: 11px; margin-top: 5px; }
    .week-chart { height: 164px; display: flex; align-items: end; justify-content: space-around; gap: 12px; padding: 19px 6px 0; }
    .chart-day { flex: 1; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: end; gap: 9px; min-width: 0; }
    .bar-track { height: 112px; width: min(100%, 30px); border-radius: 8px; background: #252d27; display: flex; align-items: end; overflow: hidden; }
    .bar-fill { width: 100%; min-height: 3px; border-radius: 8px; background: linear-gradient(180deg, #d5ff86, #83b63f); transition: height .25s ease; }
    .chart-day span { color: var(--muted); font-size: 10px; }
    .goal-number { font-size: 28px; font-weight: 850; letter-spacing: -1px; margin: 20px 0 3px; }
    .goal-number small { color: var(--muted); font-size: 12px; font-weight: 550; letter-spacing: 0; }
    .progress-track { height: 8px; background: #29312b; border-radius: 20px; overflow: hidden; margin: 13px 0 10px; }
    .progress-fill { width: 0; height: 100%; border-radius: inherit; background: var(--accent); transition: width .25s ease; }
    .goal-foot { display: flex; justify-content: space-between; color: var(--muted); font-size: 10px; }
    .activity-list { display: grid; gap: 9px; }
    .activity-row { display: flex; align-items: center; gap: 12px; padding: 12px; border: 1px solid var(--line); border-radius: 13px; background: rgba(255,255,255,.012); }
    .activity-emoji { width: 39px; height: 39px; display: grid; place-items: center; flex: 0 0 39px; border-radius: 12px; background: #252f27; font-size: 19px; }
    .activity-info { flex: 1; min-width: 0; }
    .activity-info strong { display: block; font-size: 12px; }
    .activity-info span { display: block; color: var(--muted); font-size: 10px; margin-top: 4px; }
    .activity-metric { text-align: right; white-space: nowrap; }
    .activity-metric strong { display: block; font-size: 12px; }
    .activity-metric span { color: var(--muted); display: block; font-size: 10px; margin-top: 4px; }
    .empty-state { text-align: center; border: 1px dashed #354037; padding: 28px 16px; border-radius: 14px; color: var(--muted); font-size: 12px; line-height: 1.6; }
    .empty-state .empty-icon { font-size: 27px; display: block; margin-bottom: 8px; }

    .activity-types { display: grid; grid-template-columns: repeat(3, minmax(0,1fr)); gap: 13px; }
    .type-card { min-height: 148px; padding: 18px; border: 1px solid var(--line); border-radius: 16px; background: var(--panel); color: var(--text); text-align: left; transition: .18s ease; }
    .type-card:hover { border-color: #667b4c; background: #1a211b; transform: translateY(-2px); }
    .type-card .type-emoji { font-size: 27px; display: block; margin-bottom: 19px; }
    .type-card strong { display: block; font-size: 14px; }
    .type-card span:last-child { color: var(--muted); display: block; font-size: 10px; margin-top: 5px; }
    .timer-panel { margin-top: 18px; display: flex; justify-content: space-between; align-items: center; gap: 20px; }
    .timer-display { font-size: 35px; font-weight: 850; letter-spacing: -1.5px; font-variant-numeric: tabular-nums; margin-top: 8px; }
    .timer-controls { display: flex; gap: 8px; flex-wrap: wrap; }
    .timer-activity { background: var(--panel-3); color: var(--text); border: 1px solid var(--line); border-radius: 10px; padding: 9px 11px; font-size: 11px; }

    .history-toolbar { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 15px; }
    .history-toolbar select, .field input, .field select, .field textarea, .goal-input {
      color: var(--text); background: #101411; border: 1px solid var(--line); border-radius: 10px; padding: 11px 12px; width: 100%;
    }
    select option { background: #151916; }
    input[type="date"] { color-scheme: dark; }
    input[type="date"]::-webkit-calendar-picker-indicator { filter: invert(86%) sepia(42%) saturate(640%) hue-rotate(35deg) brightness(108%); opacity: 1; cursor: pointer; }
    .date-field-icon { color: #c4f36b; font-size: 19px; margin-left: 6px; vertical-align: middle; text-shadow: 0 0 10px rgba(196,243,107,.25); }
    .history-count { color: var(--muted); font-size: 11px; }
    .history-item { display: flex; align-items: center; gap: 13px; padding: 15px; border: 1px solid var(--line); border-radius: 14px; background: var(--panel); margin-bottom: 9px; }
    .history-item .activity-info strong { font-size: 13px; }
    .history-right { display: flex; align-items: center; gap: 16px; }
    .delete-btn { border: 0; background: transparent; color: #778178; font-size: 16px; padding: 6px; }
    .delete-btn:hover { color: var(--danger); }
    .goal-layout { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 13px; }
    .goal-card { background: var(--panel); border: 1px solid var(--line); border-radius: 16px; padding: 19px; }
    .goal-card label { display: block; color: var(--muted); font-size: 11px; margin-bottom: 12px; }
    .goal-card .goal-current { font-size: 24px; font-weight: 850; margin: 12px 0 4px; }
    .goal-card .goal-current small { font-size: 11px; color: var(--muted); font-weight: 550; }
    .goal-card input { margin-top: 13px; }
    .goal-note { color: var(--muted); font-size: 11px; line-height: 1.6; margin-top: 17px; }


    .report-toolbar { display:flex; align-items:center; justify-content:space-between; gap:12px; flex-wrap:wrap; margin-bottom:16px; }
    .report-toolbar input { color:var(--text); background:#101411; border:1px solid var(--line); border-radius:10px; padding:10px 12px; }
    .report-grid { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:13px; }
    .report-stat { background:var(--panel); border:1px solid var(--line); border-radius:16px; padding:17px; }
    .report-stat span { display:block; color:var(--muted); font-size:11px; }
    .report-stat strong { display:block; margin-top:10px; font-size:25px; letter-spacing:-.7px; }
    .report-stat small { color:var(--muted); font-size:10px; display:block; margin-top:6px; }
    .report-columns { display:grid; grid-template-columns:1fr 1fr; gap:14px; margin-top:15px; }
    .report-breakdown { display:grid; gap:12px; margin-top:17px; }
    .report-break-row { display:grid; grid-template-columns:105px 1fr 48px; align-items:center; gap:10px; font-size:11px; }
    .report-break-row span:first-child { color:var(--soft); }
    .report-track { height:9px; background:#29312b; border-radius:20px; overflow:hidden; }
    .report-track i { display:block; height:100%; background:var(--accent); border-radius:inherit; }
    .report-break-row b { text-align:right; font-size:11px; }
    .weight-entry-row { display:grid; grid-template-columns:minmax(105px, 1fr) minmax(50px, 1.5fr) auto auto; align-items:center; gap:12px; padding:10px 12px; border:1px solid var(--line); border-radius:12px; background:var(--panel); }
    .weight-entry-date { color:var(--soft); font-size:13px; }
    .weight-entry-value { color:var(--text); font-size:14px; font-weight:850; white-space:nowrap; }
    .weight-delete-btn { border:1px solid rgba(255,119,119,.35); background:rgba(255,119,119,.08); color:#ff9292; border-radius:8px; padding:7px 10px; font-size:12px; font-weight:750; cursor:pointer; }
    .weight-delete-btn:hover { background:rgba(255,119,119,.16); color:#ffb0b0; }
    .report-highlight { border:1px solid #35432d; background:linear-gradient(110deg,#202a1d,#171f18); border-radius:16px; padding:18px; margin-top:15px; }
    .report-highlight strong { color:var(--accent); }
    .report-note { color:var(--muted); font-size:11px; line-height:1.6; margin-top:14px; }
    @media(max-width:760px) { .report-grid { grid-template-columns:repeat(2,minmax(0,1fr)); } .report-columns { grid-template-columns:1fr; } }

    .modal-backdrop { display: none; position: fixed; inset: 0; z-index: 20; background: rgba(0,0,0,.72); padding: 18px; align-items: center; justify-content: center; backdrop-filter: blur(7px); }
    .modal-backdrop.open { display: flex; }
    .modal { width: min(100%, 510px); max-height: min(90vh, 760px); overflow-y: auto; background: #171d18; border: 1px solid #354037; border-radius: 20px; padding: 24px; box-shadow: var(--shadow); }
    .modal-header { display: flex; justify-content: space-between; align-items: start; gap: 15px; margin-bottom: 20px; }
    .modal-header h2 { margin: 0; font-size: 20px; letter-spacing: -.5px; }
    .modal-header p { color: var(--muted); font-size: 11px; margin: 6px 0 0; }
    .close-btn { border: 0; background: var(--panel-3); color: var(--soft); width: 31px; height: 31px; border-radius: 9px; font-size: 17px; }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 13px; }
    .field { min-width: 0; }
    .field.full { grid-column: 1 / -1; }
    .field label { color: var(--soft); display: block; font-size: 11px; font-weight: 700; margin: 0 0 7px; }
    .field input, .field select, .field textarea { font-size: 12px; }
    .field textarea { min-height: 78px; resize: vertical; }
    .field input::placeholder, .field textarea::placeholder { color: #68736a; }
    .modal-actions { display: flex; justify-content: end; gap: 9px; margin-top: 20px; }
    .toast { position: fixed; z-index: 30; bottom: 22px; left: 50%; transform: translate(-50%, 20px); opacity: 0; pointer-events: none; background: var(--accent); color: #17200f; font-size: 12px; font-weight: 800; border-radius: 11px; padding: 12px 17px; box-shadow: var(--shadow); transition: .2s ease; }
    .toast.show { transform: translate(-50%, 0); opacity: 1; }

    .mobile-nav { display: none; }
    @media (max-width: 1050px) {
      .sidebar { width: 215px; flex-basis: 215px; }
      .main { width: calc(100% - 215px); padding-left: 28px; padding-right: 28px; }
      .stats-grid { grid-template-columns: repeat(2,minmax(0,1fr)); }
    }
    @media (max-width: 760px) {
      .sidebar { display: none; }
      .main { width: 100%; padding: 22px 17px 100px; }
      .topbar { align-items: start; margin-bottom: 24px; }
      .date-pill { display: none; }
      .top-actions .primary-btn { padding: 10px 12px; }
      .welcome-card { padding: 24px 21px; min-height: 205px; }
      .welcome-symbol { width: 86px; height: 86px; font-size: 39px; margin-right: 0; }
      .welcome-copy h2 { font-size: 27px; }
      .welcome-copy p { max-width: 320px; font-size: 11px; }
      .stats-grid { gap: 9px; }
      .stat-card { padding: 13px; min-height: 105px; }
      .stat-value { font-size: 22px; }
      .dashboard-grid { grid-template-columns: 1fr; }
      .activity-types { grid-template-columns: repeat(2,minmax(0,1fr)); gap: 9px; }
      .type-card { min-height: 132px; padding: 14px; }
      .goal-layout { grid-template-columns: 1fr; }
      .timer-panel { align-items: start; flex-direction: column; }
      .mobile-nav { position: fixed; display: flex; z-index: 10; bottom: 0; left: 0; right: 0; padding: 9px 7px calc(9px + env(safe-area-inset-bottom)); background: rgba(16,20,17,.96); border-top: 1px solid var(--line); justify-content: space-around; backdrop-filter: blur(12px); }
      .mobile-nav .nav-btn { flex: 1; padding: 8px 3px; gap: 4px; flex-direction: column; justify-content: center; font-size: 9px; border-radius: 9px; }
      .mobile-nav .nav-icon { font-size: 16px; }
      .history-item { padding: 11px; }
      .history-right { gap: 7px; }
      .activity-metric strong { font-size: 11px; }
      .activity-metric span { font-size: 9px; }
    }
    @media (max-width: 420px) {
      .welcome-symbol { display: none; }
      .welcome-copy { max-width: 100%; }
      .form-grid { grid-template-columns: 1fr; }
      .field.full { grid-column: auto; }
      .section-heading { align-items: start; }
      .activity-row { gap: 9px; padding: 10px; }
    }


    /* Bessere Lesbarkeit und neue PapaFit-Bereiche */
    body { font-size: 16px; }
    .nav-label { font-size: 12px; }
    .nav-btn { font-size: 16px; }
    .eyebrow { font-size: 14px; }
    .page-title { font-size: clamp(28px, 3.2vw, 38px); }
    .date-pill { font-size: 14px; }
    .primary-btn, .secondary-btn, .danger-btn { font-size: 14px; padding: 12px 17px; }
    .section-heading h2 { font-size: 20px; }
    .section-heading p { font-size: 15px; }
    .text-btn { font-size: 14px; }
    .welcome-kicker { font-size: 13px; }
    .welcome-copy p { font-size: 16px; }
    .stat-top { font-size: 14px; }
    .stat-value { font-size: 29px; }
    .stat-unit { font-size: 14px; }
    .panel-title-row h3 { font-size: 17px; }
    .panel-sub { font-size: 14px; }
    .chart-day span { font-size: 12px; }
    .goal-number small { font-size: 14px; }
    .goal-foot { font-size: 13px; }
    .activity-info strong, .activity-metric strong { font-size: 15px; }
    .activity-info span, .activity-metric span { font-size: 13px; }
    .empty-state { font-size: 15px; }
    .type-card strong { font-size: 16px; }
    .type-card span:last-child { font-size: 13px; }
    .timer-display { font-size: 46px; }
    .timer-activity { font-size: 14px; }
    .history-count { font-size: 14px; }
    .history-item .activity-info strong { font-size: 15px; }
    .goal-card label { font-size: 14px; }
    .goal-card .goal-current { font-size: 27px; }
    .goal-card .goal-current small { font-size: 14px; }
    .goal-note, .report-note { font-size: 14px; }
    .report-stat span { font-size: 14px; }
    .report-stat strong { font-size: 28px; }
    .report-stat small { font-size: 13px; }
    .report-break-row, .report-break-row b { font-size: 13px; }
    .modal-header h2 { font-size: 22px; }
    .modal-header p { font-size: 14px; }
    .field label { font-size: 14px; }
    .field input, .field select, .field textarea { font-size: 15px; }
    .profile-name { font-size: 14px; }
    .profile-sub { font-size: 12px; }

    .gift-hero {
      border: 1px solid #554a2a; border-radius: 22px; padding: 28px;
      background: linear-gradient(115deg, #30291a 0%, #20251b 58%, #182019 100%);
      margin-bottom: 18px;
    }
    .gift-hero .gift-icon { font-size: 34px; margin-bottom: 9px; }
    .gift-hero h2 { font-size: clamp(27px, 4vw, 38px); margin: 0 0 9px; letter-spacing: -.8px; }
    .gift-hero p { color: #d0c6a9; font-size: 16px; line-height: 1.65; margin: 0; }
    .gift-message { margin-top: 18px; border-color: #4b472e; background: linear-gradient(130deg, rgba(196,243,107,.07), rgba(255,255,255,.015)); }
    .gift-message-text { color: var(--soft); font-size: 18px; line-height: 1.85; white-space: pre-wrap; overflow-wrap: anywhere; margin: 0; }
    .training-panel { display: grid; gap: 22px; }
    .training-status { display: flex; justify-content: space-between; align-items: center; gap: 22px; flex-wrap: wrap; }
    .training-status .timer-display { font-size: clamp(42px, 6vw, 58px); margin: 9px 0; }
    .training-status-actions { display: flex; gap: 10px; flex-wrap: wrap; }
    .training-selection { border-top: 1px solid var(--line); padding-top: 20px; }
    .training-selection h3 { font-size: 20px; margin: 0 0 7px; }
    .training-selection p { color: var(--muted); font-size: 15px; margin: 0 0 15px; line-height: 1.55; }
    .training-selection .type-card { min-height: 132px; }
    .type-card.selected { border-color: var(--accent); background: rgba(196,243,107,.10); box-shadow: inset 0 0 0 1px rgba(196,243,107,.28); }
    .type-card.selected span:last-child { color: var(--accent); }
    .training-extra-fields { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 12px; border-top: 1px solid var(--line); padding-top: 18px; }
    .training-extra-fields .field label { margin-bottom: 7px; }
    .training-reminder { color: var(--muted); font-size: 14px; line-height: 1.6; margin: 0; }
    [hidden], .training-selection[hidden], .training-extra-fields[hidden] { display: none !important; }

    @media (max-width: 760px) {
      .nav-btn { font-size: 14px; }
      .mobile-nav { overflow-x: auto; justify-content: flex-start; }
      .mobile-nav .nav-btn { flex: 1 0 16.66%; min-width: 58px; font-size: 10px; white-space: normal; }
      .mobile-nav .nav-icon { font-size: 17px; }
      .eyebrow { font-size: 13px; }
      .section-heading p { font-size: 14px; }
      .welcome-copy p { font-size: 15px; }
      .stat-top { font-size: 13px; }
      .activity-info strong, .activity-metric strong { font-size: 14px; }
      .activity-info span, .activity-metric span { font-size: 12px; }
      .training-status { align-items: flex-start; }
      .training-extra-fields { grid-template-columns: 1fr; }
      .gift-hero { padding: 22px; }
    }

    .start-weight-card { margin: 0 0 16px; padding: 24px 26px; border-radius: 18px; border: 1px solid #536a3c; background: linear-gradient(135deg, #202a1d, #151b16 72%); box-shadow: inset 0 1px 0 rgba(255,255,255,.04); }
    .start-weight-card .eyebrow { color: #c4f36b; font-size: 13px; font-weight: 850; letter-spacing: 1.7px; }
    .start-weight-value { display:flex; align-items:baseline; gap:9px; margin: 7px 0 2px; font-size: clamp(48px, 8vw, 76px); line-height:1.05; font-weight: 900; letter-spacing:-2px; color:#fff; font-variant-numeric:tabular-nums; }
    .start-weight-value small { font-size: 22px; color:#c4f36b; font-weight:800; letter-spacing:0; }
    .start-weight-card p { margin: 8px 0 0; color:#d5ddcf; font-size:14px; }
    /* Hoher Kontrast für die Körpertransformation und Motivationsmeldung */
    #page-koerper,
    #page-koerper .section-heading h2,
    #page-koerper .goal-card label,
    #page-koerper .goal-current,
    #page-koerper .panel-title-row h3,
    #page-koerper .field label {
      color: #f3f6ef;
    }
    #page-koerper .section-heading p,
    #page-koerper .goal-note,
    #page-koerper .field input,
    #page-koerper .report-break-row span,
    #page-koerper .report-break-row b {
      color: #d5dfd2;
    }
    #page-koerper .goal-card,
    #page-koerper .panel {
      color: #f3f6ef;
    }
    .toast {
      position: fixed;
      top: 50%;
      bottom: auto;
      left: 50%;
      transform: translate(-50%, -40%);
      width: min(90vw, 560px);
      max-width: 560px;
      padding: 27px 32px;
      background: #263b25;
      color: #f4ffe9;
      border: 1px solid #9ac65b;
      border-radius: 20px;
      font-size: clamp(20px, 3vw, 27px);
      font-weight: 850;
      line-height: 1.5;
      text-align: center;
      box-shadow: 0 20px 70px rgba(0,0,0,.48);
    }
    .toast.show { transform: translate(-50%, -50%); }
    .trend-positive { color: #79e28b !important; font-weight: 850; }
    .trend-negative { color: #ff8585 !important; font-weight: 850; }
    .trend-neutral { color: var(--muted) !important; }


    /* Wochenserie und Trainingskalender */
    .streak-strip {
      display:flex; align-items:center; gap:20px; flex-wrap:wrap;
      margin:-17px 0 28px; padding:15px 19px;
      border:1px solid #35443a; border-radius:16px;
      background:linear-gradient(100deg, rgba(33,48,37,.96), rgba(22,29,25,.96));
      box-shadow:0 10px 28px rgba(0,0,0,.14);
    }
    .streak-stat { display:flex; align-items:center; gap:7px; color:#f2f6f1; font-size:17px; font-weight:750; white-space:nowrap; }
    .streak-stat strong { color:#d5ff86; font-size:21px; font-weight:900; font-variant-numeric:tabular-nums; }
    .streak-emoji { font-size:21px; }
    .streak-separator { height:26px; width:1px; background:#3a493e; }
    .calendar-jump { margin-left:auto; border:1px solid #466a9a; border-radius:11px; padding:10px 13px; background:rgba(47,140,255,.12); color:#c9e2ff; font-size:14px; font-weight:800; }
    .calendar-jump:hover { background:rgba(47,140,255,.2); }
    .calendar-jump span { margin-left:6px; color:#78b8ff; }
    .calendar-summary { display:flex; flex-wrap:wrap; gap:12px; margin:0 0 15px; }
    .calendar-summary-stat { display:flex; align-items:center; gap:8px; padding:12px 16px; border:1px solid var(--line); border-radius:13px; background:var(--panel); color:var(--text); }
    .calendar-summary-stat > span { font-size:20px; }
    .calendar-summary-stat strong { color:#d5ff86; font-size:19px; font-weight:900; }
    .calendar-summary-stat small { color:var(--muted); font-size:13px; }
    .calendar-panel { padding:22px; }
    .calendar-toolbar { display:flex; align-items:center; justify-content:space-between; gap:14px; margin-bottom:18px; }
    .calendar-toolbar h3 { margin:0; color:var(--text); font-size:21px; text-transform:capitalize; }
    .calendar-month-btn { width:42px; height:42px; display:grid; place-items:center; border:1px solid var(--line); border-radius:12px; background:var(--panel-3); color:var(--text); font-size:29px; line-height:1; }
    .calendar-month-btn:hover { border-color:#4a8edb; background:#202d3b; }
    .calendar-weekdays, .calendar-grid { display:grid; grid-template-columns:repeat(7,minmax(0,1fr)); gap:8px; }
    .calendar-weekdays { margin-bottom:8px; }
    .calendar-weekdays span { padding:7px 2px; color:#aab8c5; text-align:center; font-size:13px; font-weight:850; }
    .calendar-day { min-width:0; min-height:112px; padding:9px 5px 7px; display:flex; flex-direction:column; align-items:center; border:1px solid #2a342e; border-radius:12px; background:#171d19; }
    .calendar-day.empty { border-color:transparent; background:transparent; }
    .calendar-day.today { border-color:#667b4c; box-shadow:inset 0 0 0 1px rgba(196,243,107,.14); }
    .calendar-day-number { height:34px; display:flex; justify-content:center; align-items:center; margin-bottom:5px; }
    .calendar-date-circle { width:32px; height:32px; display:grid; place-items:center; border-radius:50%; color:#e7eee7; font-size:14px; font-weight:750; }
    .calendar-day.has-activity .calendar-date-circle { background:#287fdf; color:#fff; box-shadow:0 0 0 3px rgba(40,127,223,.16); }
    .calendar-day.today .calendar-date-circle { outline:2px solid #d5ff86; outline-offset:2px; }
    .calendar-activity-name { display:block; width:100%; overflow:hidden; color:#c8ddf5; font-size:10px; line-height:1.35; text-align:center; white-space:nowrap; text-overflow:ellipsis; margin-top:3px; }
    .calendar-more { color:#91a1b0; font-size:10px; margin-top:2px; }
    .calendar-legend { display:flex; align-items:center; gap:8px; margin-top:17px; color:var(--muted); font-size:13px; }
    .calendar-legend-dot { width:13px; height:13px; border-radius:50%; background:#287fdf; display:inline-block; }
    @media (max-width:760px) {
      .streak-strip { gap:11px; margin:-9px 0 22px; padding:12px; }
      .streak-stat { gap:5px; font-size:14px; }
      .streak-stat strong { font-size:18px; }
      .streak-emoji { font-size:18px; }
      .streak-separator { height:22px; }
      .calendar-jump { margin-left:0; width:100%; text-align:center; }
      .calendar-panel { padding:13px 9px; }
      .calendar-weekdays, .calendar-grid { gap:4px; }
      .calendar-day { min-height:88px; padding:6px 2px; border-radius:9px; }
      .calendar-date-circle { width:28px; height:28px; font-size:12px; }
      .calendar-activity-name { font-size:9px; }
      .calendar-toolbar h3 { font-size:18px; }
      .calendar-month-btn { width:36px; height:36px; }
      .calendar-summary { gap:8px; }
      .calendar-summary-stat { padding:10px; gap:6px; }
      .calendar-summary-stat small { font-size:11px; }
    }
  </style>
</head>
<body>
  <div class="app">
    <aside class="sidebar">
      <div class="brand"><div class="brand-mark">P</div><div class="brand-name">Papa<span>Fit</span></div></div>
      <div class="nav-label">Menü</div>
      <nav class="nav" aria-label="Hauptnavigation">
        <button class="nav-btn active" data-page="geschenk"><span class="nav-icon">🎁</span>Weihnachtsgeschenk</button>
        <button class="nav-btn" data-page="dashboard"><span class="nav-icon">▦</span>Übersicht</button>
        <button class="nav-btn" data-page="aktivitaet"><span class="nav-icon">＋</span>Aktivität</button>
        <button class="nav-btn" data-page="verlauf"><span class="nav-icon">◷</span>Verlauf</button>
        <button class="nav-btn" data-page="kalender"><span class="nav-icon">📅</span>Kalender</button>
        <button class="nav-btn" data-page="ziele"><span class="nav-icon">◎</span>Meine Ziele</button>
        <button class="nav-btn" data-page="koerper"><span class="nav-icon">⚖</span>Meine Körpertransformation</button>
        <button class="nav-btn" data-page="monatsbericht"><span class="nav-icon">▤</span>Monatsberichte</button>
      </nav>
      <div class="sidebar-bottom">
        <div class="profile-card"><div class="avatar">P</div><div><div class="profile-name">Papa</div><div class="profile-sub">Dein Fortschritt</div></div></div>
      </div>
    </aside>

    <main class="main">
      <header class="topbar">
        <div><div class="eyebrow" id="todayLabel">Dein persönlicher Aktivitätsbereich</div><h1 class="page-title" id="pageTitle">Weihnachtsgeschenk</h1></div>
        <div class="top-actions"><div class="date-pill" id="datePill"></div><button class="primary-btn" id="openAddTop">＋ Aktivität eintragen</button></div>
      </header>

      <section class="streak-strip" aria-label="Deine Trainingsserie und Ruhetage">
        <div class="streak-stat"><span class="streak-emoji">🔥</span><strong id="weekStreakValue">0</strong><span>-Wochen-Serie</span></div>
        <div class="streak-separator" aria-hidden="true"></div>
        <div class="streak-stat"><span class="streak-emoji">🌙</span><strong id="restDayValue">—</strong><span>Ruhetage</span></div>
        <button type="button" class="calendar-jump" data-go="kalender">📅 Kalender ansehen <span aria-hidden="true">→</span></button>
      </section>

      <section class="page active" id="page-geschenk">
        <div class="gift-hero">
          <div class="gift-icon" aria-hidden="true">🎁</div>
          <h2>Eine Webseite nur für dich</h2>
		</div>
        <div class="panel gift-message">
          <!-- DEIN WEIHNACHTSTEXT: Ersetze in Notepad++ einfach den Text innerhalb dieses <p>-Elements. -->
          <p class="gift-message-text">Lieber Papa,

Ein Weihnachtsgeschenk welches dich immer daran erinnern soll deine Ziele Dauerhaft durchzuziehen und nicht aufzuhören wenn mal keine Fortschritte kommen. Deshalb habe ich hier eine Webseite gemacht wo du deine Trainingseinheiten protokollieren kannst.
       </p>
      <h2>Hab dich Lieb❤️</h2> 
	   </div>
      </section>

      <section class="page" id="page-dashboard">
        <div class="welcome-card">
          <div class="welcome-copy"><div class="welcome-kicker">PapaFit</div><h2>Mach weiter!<br>In deinem Tempo!</h2><p>Jeder Schritt zählt, auch wenn nicht direkt Fortschritte zusehen ist. Protokolliere deine Aktivitäten und merke, wie viel du schon geschafft hast.</p><button class="primary-btn" id="welcomeAdd">Training starten&nbsp; ↗</button></div>
          <div class="welcome-symbol" aria-hidden="true">↗</div>
        </div>

        <div class="section-heading"><div><h2>Deine Woche</h2><p>Alles im Überblick.</p></div></div>
        <div class="stats-grid">
          <div class="stat-card"><div class="stat-top">Aktivitätszeit <span class="stat-icon">◷</span></div><div class="stat-value" id="statMinutes">0 <span class="stat-unit">Min.</span></div></div>
          <div class="stat-card"><div class="stat-top">Aktivitäten <span class="stat-icon">⚡</span></div><div class="stat-value" id="statCount">0</div></div>
          <div class="stat-card"><div class="stat-top">Strecke <span class="stat-icon">↗</span></div><div class="stat-value" id="statDistance">0,0 <span class="stat-unit">km</span></div></div>
          <div class="stat-card"><div class="stat-top">Kalorien <span class="stat-icon">✳</span></div><div class="stat-value" id="statCalories">0 <span class="stat-unit">kcal</span></div></div>
        </div>

        <div class="section-heading"><div><h2>Deine Aktivität</h2><p>Aktivität in den letzten 7 Tagen</p></div></div>
        <div class="dashboard-grid">
          <div class="panel"><div class="panel-title-row"><h3>Aktive Minuten</h3><span class="eyebrow">Letzte 7 Tage</span></div><div class="week-chart" id="weekChart"></div></div>
          <div class="panel"><div class="panel-title-row"><h3>Wochenziel</h3><span class="stat-icon">◎</span></div><div class="goal-number"><span id="weekGoalValue">0</span><small> / <span id="weekGoalTarget">180</span> Min.</small></div><div class="progress-track"><div class="progress-fill" id="weekGoalBar"></div></div><div class="goal-foot"><span>Fortschritt diese Woche</span><span id="weekGoalPercent">0 %</span></div><p class="goal-note">Regelmäßige Bewegung muss nicht kompliziert sein. Bleib dran und sammle Minuten.</p></div>
        </div>

        <div class="section-heading"><div><h2>Zuletzt erfasst</h2><p>Deine neuesten Einträge.</p></div><button class="text-btn" data-go="verlauf">Alle ansehen&nbsp; →</button></div>
        <div class="activity-list" id="recentActivities"></div>
      </section>

      <section class="page" id="page-aktivitaet">
        <div class="section-heading" style="margin-top:0"><div><h2>Dein Training</h2><p>Starte die Zeitmessung, wähle deine Sportart und beende das Training, wenn du fertig bist.</p></div></div>
        <div class="panel training-panel">
          <div class="training-status">
            <div>
              <div class="eyebrow" id="trainingStateLabel">Bereit für dein Training</div>
              <div class="timer-display" id="trainingTimer">00:00:00</div>
              <div class="panel-sub" id="trainingHint">Wähle zuerst deine Aktivität und bestätige anschließend mit „Training starten“.</div>
            </div>
            <div class="training-status-actions">
              <button class="primary-btn" id="trainingStart">Training starten</button>
              <button class="danger-btn" id="trainingEnd" disabled>Training beenden</button>
            </div>
          </div>
          <div class="training-selection" id="trainingSelection" hidden>
            <h3>Welche Aktivität machst du?</h3>
            <p>Wähle zuerst deine Sportart aus. Danach drückst du erneut auf „Training starten“ – erst dann beginnt die Zeit.</p>
            <div class="activity-types" id="activityTypes"></div>
          </div>
          <div class="training-extra-fields" id="trainingExtraFields" hidden>
            <div class="field"><label for="trainingDistance">Strecke in km (optional)</label><input id="trainingDistance" type="number" min="0" max="1000" step="0.01" placeholder="z. B. 4,5"></div>
            <div class="field"><label for="trainingCalories">Kalorien (optional)</label><input id="trainingCalories" type="number" min="0" max="20000" placeholder="z. B. 250"></div>
          </div>
          <p class="training-reminder" id="trainingReminder">Wähle zuerst eine Aktivität und drücke danach erneut auf „Training starten“.</p>
        </div>
      </section>

      <section class="page" id="page-verlauf">
        <div class="section-heading" style="margin-top:0"><div><h2>Dein Verlauf</h2><p>Alle deine eingetragenen Sport- und Bewegungsaktivitäten.</p></div><button class="primary-btn" id="historyAdd">＋ Eintragen</button></div>
        <div class="history-toolbar"><div class="history-count" id="historyCount">0 Aktivitäten</div><select id="historyFilter" style="max-width:190px" aria-label="Verlauf filtern"><option value="Alle">Alle Aktivitäten</option><option value="Laufen">Laufen</option><option value="Rudern">Rudern</option><option value="Spazieren">Spazieren</option><option value="Kraftsport">Kraftsport</option><option value="Radfahren">Radfahren</option><option value="Schwimmen">Schwimmen</option><option value="Wandern">Wandern</option><option value="Sonstiges">Sonstiges</option></select></div>
        <div id="historyList"></div>
      </section>

      <section class="page" id="page-kalender">
        <div class="section-heading" style="margin-top:0"><div><h2>Dein Trainingskalender</h2><p>Alle Tage mit gespeicherten Sporteinheiten sind blau markiert. Darunter siehst du, was du gemacht hast.</p></div></div>
        <div class="calendar-summary" aria-label="Trainingsserie im Kalender">
          <div class="calendar-summary-stat"><span>🔥</span><strong id="calendarStreakValue">0</strong><small>-Wochen-Serie</small></div>
          <div class="calendar-summary-stat"><span>🌙</span><strong id="calendarRestValue">—</strong><small>Ruhetage seit dem letzten Training</small></div>
        </div>
        <div class="panel calendar-panel">
          <div class="calendar-toolbar">
            <button type="button" class="calendar-month-btn" id="calendarPrev" aria-label="Vorheriger Monat">‹</button>
            <h3 id="calendarMonthTitle">Monat Jahr</h3>
            <button type="button" class="calendar-month-btn" id="calendarNext" aria-label="Nächster Monat">›</button>
          </div>
          <div class="calendar-weekdays" aria-hidden="true"><span>Mo</span><span>Di</span><span>Mi</span><span>Do</span><span>Fr</span><span>Sa</span><span>So</span></div>
          <div class="calendar-grid" id="calendarGrid" aria-live="polite"></div>
          <div class="calendar-legend"><span class="calendar-legend-dot"></span> Blauer Kreis = an diesem Tagen hast du Sport gemacht</div>
        </div>
      </section>

      <section class="page" id="page-ziele">
        <div class="section-heading" style="margin-top:0"><div><h2>Deine persönlichen Ziele</h2><p>Lege fest, was du erreichen möchtest. Du kannst die Werte jederzeit ändern.</p></div></div>
        <div class="goal-layout">
          <div class="goal-card"><label>Wöchentliche Bewegungszeit</label><div class="goal-current"><span id="goalMinutesCurrent">0</span> <small>/ <span id="goalMinutesTarget">180</span> Min.</small></div><div class="progress-track"><div class="progress-fill" id="goalMinutesBar"></div></div><label for="goalMinutesInput" style="margin-top:17px">Dein Ziel in Minuten</label><input class="goal-input" type="number" id="goalMinutesInput" min="1" max="10080" value="180"></div>
          <div class="goal-card"><label>Wöchentliche Aktivitäten</label><div class="goal-current"><span id="goalSessionsCurrent">0</span> <small>/ <span id="goalSessionsTarget">3</span> Einheiten</small></div><div class="progress-track"><div class="progress-fill" id="goalSessionsBar"></div></div><label for="goalSessionsInput" style="margin-top:17px">Dein Ziel pro Woche</label><input class="goal-input" type="number" id="goalSessionsInput" min="1" max="100" value="3"></div>
          <div class="goal-card"><label>Wöchentliche Strecke</label><div class="goal-current"><span id="goalDistanceCurrent">0,0</span> <small>/ <span id="goalDistanceTarget">10</span> km</small></div><div class="progress-track"><div class="progress-fill" id="goalDistanceBar"></div></div><label for="goalDistanceInput" style="margin-top:17px">Dein Ziel in Kilometern</label><input class="goal-input" type="number" id="goalDistanceInput" min="0.1" max="2000" step="0.1" value="10"></div>
        </div>
        <p class="goal-note">Die Ziele sind persönliche Orientierungswerte und keine medizinischen Vorgaben. Passe sie an deinen Alltag und dein Wohlbefinden an.</p>
        <button class="primary-btn" id="saveGoals" style="margin-top:15px">Ziele speichern</button>
      </section>

      <section class="page" id="page-koerper">
        <div class="section-heading" style="margin-top:0"><div><h2>Meine Körpertransformation</h2><p>Dokumentiere deine Gewichtswerte in deinem eigenen Tempo.</p></div></div>
        <div class="start-weight-card" aria-live="polite"><div class="eyebrow">DEIN STARTGEWICHT</div><div class="start-weight-value"><span id="weightStarting">—</span><small>kg</small></div><p id="weightStartingDate">Wird mit deinem ersten Gewichtseintrag angezeigt.</p></div>
        <div class="goal-layout" style="grid-template-columns:repeat(2,minmax(0,1fr))">
          <div class="goal-card"><label>Aktuellster Eintrag</label><div class="goal-current"><span id="weightLatest">—</span> <small>kg</small></div><p class="goal-note" id="weightLatestDate">Noch kein Gewicht eingetragen.</p></div>
          <div class="goal-card"><label>Veränderung seit dem ersten Eintrag</label><div class="goal-current"><span id="weightOverallChange">—</span> <small>kg</small></div><p class="goal-note">Zeigt die rechnerische Differenz zwischen deinem ersten und letzten Eintrag – ohne Bewertung.</p></div>
        </div>
        <div class="panel" style="margin-top:15px">
          <div class="panel-title-row"><h3>Gewicht eintragen</h3><span class="stat-icon">⚖</span></div>
          <form id="weightForm" class="form-grid">
            <div class="field"><label for="weightDate">Datum <span class="date-field-icon" aria-hidden="true">▣</span></label><input id="weightDate" type="date" required></div>
            <div class="field"><label for="weightValue">Gewicht in kg</label><input id="weightValue" type="number" min="1" max="500" step="0.1" placeholder="z. B. 75,0" required></div>
            <div class="field full"><button class="primary-btn" type="submit">Eintrag speichern</button></div>
          </form>
        </div>
        <div class="panel" style="margin-top:15px"><div class="panel-title-row"><h3>Deine Einträge</h3></div><div id="weightHistory" class="report-breakdown"><div class="empty-state">Noch keine Gewichtseinträge vorhanden.</div></div></div>
      </section>

      <section class="page" id="page-monatsbericht">
        <div class="section-heading" style="margin-top:0"><div><h2>Dein Monatsbericht</h2><p>Deine Bewegungsbilanz mit Vergleich zum Vormonat.</p></div></div>
        <div class="report-toolbar"><div class="eyebrow" id="reportMonthLabel">Monatsübersicht</div><label class="eyebrow" for="reportMonth">Monat auswählen</label><input type="month" id="reportMonth"></div>
        <div class="report-grid">
          <div class="report-stat"><span>Trainingseinheiten</span><strong id="reportSessions">0</strong><small id="reportSessionsChange">Im ausgewählten Monat</small></div>
          <div class="report-stat"><span>Bewegungszeit</span><strong id="reportMinutes">0 Min.</strong><small id="reportMinutesChange">Im ausgewählten Monat</small></div>
          <div class="report-stat"><span>Strecke</span><strong id="reportDistance">0,0 km</strong><small id="reportDistanceChange">Im ausgewählten Monat</small></div>
          <div class="report-stat"><span>Kalorien</span><strong id="reportCalories">0 kcal</strong><small id="reportCaloriesChange">Im ausgewählten Monat</small></div>
        </div>
        <div class="report-columns">
          <div class="panel"><div class="panel-title-row"><h3>Trainingseinheiten nach Sportart</h3><span class="stat-icon">▥</span></div><div class="report-breakdown" id="reportBreakdown"></div></div>
          <div class="panel"><div class="panel-title-row"><h3>Dein Monatsvergleich</h3><span class="stat-icon">↗</span></div><div class="report-breakdown" id="reportComparison"></div><p class="report-note">Der Vergleich bezieht sich auf den direkt vorherigen Kalendermonat.</p></div>
        </div>
        <div class="report-highlight" id="reportHighlight">Dein persönlicher Monatsrückblick erscheint hier, sobald du Aktivitäten eingetragen hast.</div>
        <div class="report-highlight" id="reportWeightSummary"><strong>Gewichtsverlauf</strong><br>Für diesen Monat wurden keine Gewichtswerte eingetragen.</div>
      </section>
    </main>
  </div>

  <nav class="mobile-nav" aria-label="Mobile Navigation">
    <button class="nav-btn active" data-page="geschenk"><span class="nav-icon">🎁</span>Geschenk</button>
    <button class="nav-btn" data-page="dashboard"><span class="nav-icon">▦</span>Übersicht</button>
    <button class="nav-btn" data-page="aktivitaet"><span class="nav-icon">＋</span>Aktivität</button>
    <button class="nav-btn" data-page="verlauf"><span class="nav-icon">◷</span>Verlauf</button>
    <button class="nav-btn" data-page="kalender"><span class="nav-icon">📅</span>Kalender</button>
    <button class="nav-btn" data-page="ziele"><span class="nav-icon">◎</span>Ziele</button>
    <button class="nav-btn" data-page="koerper"><span class="nav-icon">⚖</span>Körper</button>
    <button class="nav-btn" data-page="monatsbericht"><span class="nav-icon">▤</span>Berichte</button>
  </nav>

  <div class="modal-backdrop" id="activityModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal">
      <div class="modal-header"><div><h2 id="modalTitle">Aktivität eintragen</h2><p>Halte fest, was du heute geschafft hast.</p></div><button class="close-btn" id="closeModal" aria-label="Schließen">×</button></div>
      <form id="activityForm">
        <div class="form-grid">
          <div class="field full"><label for="activityType">Aktivität</label><select id="activityType" required><option value="Laufen">🏃 Laufen</option><option value="Rudern">🚣 Rudern</option><option value="Spazieren">🚶 Spazieren</option><option value="Kraftsport">🏋️ Kraftsport</option><option value="Radfahren">🚴 Radfahren</option><option value="Schwimmen">🏊 Schwimmen</option><option value="Wandern">🥾 Wandern</option><option value="Sonstiges">✨ Sonstiges</option></select></div>
          <div class="field"><label for="activityDate">Datum <span class="date-field-icon" aria-hidden="true">▣</span></label><input id="activityDate" type="date" required></div>
          <div class="field"><label for="activityDuration">Dauer (Minuten)</label><input id="activityDuration" type="number" min="1" max="1440" placeholder="z. B. 35" required></div>
          <div class="field"><label for="activityDistance">Strecke (km, optional)</label><input id="activityDistance" type="number" min="0" max="1000" step="0.01" placeholder="z. B. 4,5"></div>
          <div class="field"><label for="activityCalories">Kalorien (optional)</label><input id="activityCalories" type="number" min="0" max="20000" placeholder="z. B. 250"></div>
          <div class="field full"><label for="activityNotes">Notiz (optional)</label><textarea id="activityNotes" maxlength="300" placeholder="Wie lief deine Aktivität?"></textarea></div>
        </div>
        <div class="modal-actions"><button type="button" class="secondary-btn" id="cancelModal">Abbrechen</button><button type="submit" class="primary-btn">Aktivität speichern</button></div>
      </form>
    </div>
  </div>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    // PapaFit speichert deine Einträge nur lokal in diesem Browser (localStorage).
    const ACTIVITY_META = {
      Laufen: { emoji: '🏃', hint: 'Lauftraining' },
      Rudern: { emoji: '🚣', hint: 'Rudertraining' },
      Spazieren: { emoji: '🚶', hint: 'Spaziergang' },
      Kraftsport: { emoji: '🏋️', hint: 'Krafttraining' },
      Radfahren: { emoji: '🚴', hint: 'Radtour' },
      Schwimmen: { emoji: '🏊', hint: 'Schwimmeinheit' },
      Wandern: { emoji: '🥾', hint: 'Wanderung' },
      Sonstiges: { emoji: '✨', hint: 'Aktivität' }
    };
    const STORAGE_KEY = 'papafit_activities_v1';
    const GOALS_KEY = 'papafit_goals_v1';
    const WEIGHT_KEY = 'papafit_weight_entries_v1';
    let weightEntries = loadJSON(WEIGHT_KEY, []);
    let activities = loadJSON(STORAGE_KEY, []);
    let goals = loadJSON(GOALS_KEY, { minutes: 180, sessions: 3, distance: 10 });
    const ACTIVE_TRAINING_KEY = 'papafit_active_training_v1';
    let activeTraining = loadJSON(ACTIVE_TRAINING_KEY, null);
    if (activeTraining && (!Number.isFinite(Number(activeTraining.startedAt)) || Number(activeTraining.startedAt) <= 0)) activeTraining = null;
    let trainingInterval = null;
    let toastTimeout = null;
    let calendarMonth = new Date(new Date().getFullYear(), new Date().getMonth(), 1);

    function loadJSON(key, fallback) {
      try {
        const value = JSON.parse(localStorage.getItem(key));
        return value ?? fallback;
      } catch (error) {
        return fallback;
      }
    }
    function saveActivities() { localStorage.setItem(STORAGE_KEY, JSON.stringify(activities)); }
    function saveGoalsData() { localStorage.setItem(GOALS_KEY, JSON.stringify(goals)); }
    function saveWeightEntries() { localStorage.setItem(WEIGHT_KEY, JSON.stringify(weightEntries)); }
    function todayISO() {
      const now = new Date();
      const local = new Date(now.getTime() - now.getTimezoneOffset() * 60000);
      return local.toISOString().slice(0, 10);
    }
    function dateObject(value) { return new Date(value + 'T12:00:00'); }
    function formatDate(value) { return dateObject(value).toLocaleDateString('de-DE', { day: '2-digit', month: 'long', year: 'numeric' }); }
    function dateKey(date) {
      return `${date.getFullYear()}-${String(date.getMonth()+1).padStart(2,'0')}-${String(date.getDate()).padStart(2,'0')}`;
    }
    function shiftDateKey(key, amount) {
      const date = dateObject(key);
      date.setDate(date.getDate() + amount);
      return dateKey(date);
    }
    function weekKeyForDate(key) { return dateKey(startOfWeek(dateObject(key))); }
    function dayNumber(key) {
      const [year, month, day] = key.split('-').map(Number);
      return Math.floor(Date.UTC(year, month - 1, day) / 86400000);
    }
    function getStreakData() {
      const today = todayISO();
      const recordedDates = activities.map(item => item.date).filter(date => /^\d{4}-\d{2}-\d{2}$/.test(date || '') && date <= today);
      const uniqueWeeks = new Set(recordedDates.map(weekKeyForDate));
      const thisWeek = weekKeyForDate(today);
      // Die laufende Serie bleibt in der aktuellen Woche bestehen, auch wenn dort noch kein Training eingetragen wurde.
      let weekCursor = uniqueWeeks.has(thisWeek) ? thisWeek : shiftDateKey(thisWeek, -7);
      let weeks = 0;
      while (uniqueWeeks.has(weekCursor)) {
        weeks += 1;
        weekCursor = shiftDateKey(weekCursor, -7);
      }
      recordedDates.sort();
      const lastWorkout = recordedDates.length ? recordedDates[recordedDates.length - 1] : null;
      const restDays = lastWorkout ? Math.max(0, dayNumber(today) - dayNumber(lastWorkout)) : null;
      return { weeks, restDays, lastWorkout };
    }
    function renderStreakSummary() {
      const streak = getStreakData();
      document.getElementById('weekStreakValue').textContent = streak.weeks;
      document.getElementById('restDayValue').textContent = streak.restDays === null ? '—' : streak.restDays;
      document.getElementById('calendarStreakValue').textContent = streak.weeks;
      document.getElementById('calendarRestValue').textContent = streak.restDays === null ? '—' : streak.restDays;
    }
    function renderCalendar() {
      const year = calendarMonth.getFullYear();
      const month = calendarMonth.getMonth();
      const firstDay = new Date(year, month, 1);
      const daysInMonth = new Date(year, month + 1, 0).getDate();
      const leadingDays = (firstDay.getDay() + 6) % 7;
      const grid = document.getElementById('calendarGrid');
      document.getElementById('calendarMonthTitle').textContent = calendarMonth.toLocaleDateString('de-DE', { month:'long', year:'numeric' });
      const byDate = new Map();
      activities.forEach(item => {
        if (!item.date || !item.date.startsWith(`${year}-${String(month+1).padStart(2,'0')}-`)) return;
        if (!byDate.has(item.date)) byDate.set(item.date, []);
        byDate.get(item.date).push(item);
      });
      let html = '';
      for (let i = 0; i < leadingDays; i++) html += '<div class="calendar-day empty" aria-hidden="true"></div>';
      for (let day = 1; day <= daysInMonth; day++) {
        const key = dateKey(new Date(year, month, day));
        const items = (byDate.get(key) || []).sort((a,b) => String(a.type).localeCompare(String(b.type)));
        const names = items.slice(0, 2).map(item => {
          const meta = ACTIVITY_META[item.type] || ACTIVITY_META.Sonstiges;
          return `<span class="calendar-activity-name">${meta.emoji} ${escapeHTML(item.type)}</span>`;
        }).join('');
        const more = items.length > 2 ? `<span class="calendar-more">+${items.length - 2} weitere</span>` : '';
        const label = items.length ? `${formatDate(key)}: ${items.map(item => item.type).join(', ')}` : formatDate(key);
        const todayClass = key === todayISO() ? ' today' : '';
        html += `<div class="calendar-day${items.length ? ' has-activity' : ''}${todayClass}" aria-label="${escapeHTML(label)}" title="${escapeHTML(label)}"><div class="calendar-day-number"><span class="calendar-date-circle">${day}</span></div>${names}${more}</div>`;
      }
      const trailingDays = (7 - ((leadingDays + daysInMonth) % 7)) % 7;
      for (let i = 0; i < trailingDays; i++) html += '<div class="calendar-day empty" aria-hidden="true"></div>';
      grid.innerHTML = html;
    }
    function formatNumber(value, digits = 0) { return Number(value || 0).toLocaleString('de-DE', { minimumFractionDigits: digits, maximumFractionDigits: digits }); }
    function escapeHTML(value) {
      return String(value ?? '').replace(/[&<>"']/g, char => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[char]));
    }
    function startOfWeek(date = new Date()) {
      const d = new Date(date.getFullYear(), date.getMonth(), date.getDate());
      const day = (d.getDay() + 6) % 7;
      d.setDate(d.getDate() - day);
      d.setHours(0,0,0,0);
      return d;
    }
    function inCurrentWeek(item) {
      const d = dateObject(item.date);
      const start = startOfWeek();
      const end = new Date(start); end.setDate(end.getDate() + 7);
      return d >= start && d < end;
    }
    function weeklyActivities() { return activities.filter(inCurrentWeek); }
    function sum(items, field) { return items.reduce((total, item) => total + (Number(item[field]) || 0), 0); }
    function showToast(message, duration = 2400) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.add('show');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => toast.classList.remove('show'), duration);
    }

    function goToPage(page) {
      document.querySelectorAll('.page').forEach(section => section.classList.toggle('active', section.id === 'page-' + page));
      document.querySelectorAll('.nav-btn[data-page]').forEach(button => button.classList.toggle('active', button.dataset.page === page));
      const titles = { geschenk: 'Weihnachtsgeschenk', dashboard: 'Übersicht', aktivitaet: 'Aktivität', verlauf: 'Dein Verlauf', kalender: 'Trainingskalender', ziele: 'Meine Ziele', koerper: 'Meine Körpertransformation', monatsbericht: 'Monatsberichte' };
      document.getElementById('pageTitle').textContent = titles[page] || 'PapaFit';
      if (page === 'kalender') { renderStreakSummary(); renderCalendar(); }
      if (page === 'verlauf') renderHistory();
      if (page === 'koerper') renderWeightPage();
      if (page === 'monatsbericht') renderMonthlyReport();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }
    document.querySelectorAll('.nav-btn[data-page]').forEach(button => button.addEventListener('click', () => goToPage(button.dataset.page)));
    document.querySelectorAll('[data-go]').forEach(button => button.addEventListener('click', () => goToPage(button.dataset.go)));

    function openModal(type = 'Laufen', presetDuration = '') {
      document.getElementById('activityType').value = ACTIVITY_META[type] ? type : 'Sonstiges';
      document.getElementById('activityDate').value = todayISO();
      document.getElementById('activityDuration').value = presetDuration || '';
      document.getElementById('activityDistance').value = '';
      document.getElementById('activityCalories').value = '';
      document.getElementById('activityNotes').value = '';
      document.getElementById('activityModal').classList.add('open');
      setTimeout(() => document.getElementById('activityDuration').focus(), 50);
    }
    function closeModal() { document.getElementById('activityModal').classList.remove('open'); }
    document.getElementById('openAddTop').addEventListener('click', () => openModal());
    document.getElementById('historyAdd').addEventListener('click', () => openModal());
    document.getElementById('welcomeAdd').addEventListener('click', () => { goToPage('aktivitaet'); beginTraining(); });
    document.getElementById('closeModal').addEventListener('click', closeModal);
    document.getElementById('cancelModal').addEventListener('click', closeModal);
    document.getElementById('activityModal').addEventListener('click', event => { if (event.target.id === 'activityModal') closeModal(); });
    document.addEventListener('keydown', event => { if (event.key === 'Escape') closeModal(); });

    document.getElementById('activityForm').addEventListener('submit', event => {
      event.preventDefault();
      const duration = Number(document.getElementById('activityDuration').value);
      const distance = Number(document.getElementById('activityDistance').value || 0);
      const calories = Number(document.getElementById('activityCalories').value || 0);
      const date = document.getElementById('activityDate').value;
      if (!date || !Number.isFinite(duration) || duration < 1 || duration > 1440 || distance < 0 || calories < 0) {
        showToast('Bitte überprüfe deine Angaben.'); return;
      }
      activities.push({
        id: (window.crypto && crypto.randomUUID) ? crypto.randomUUID() : String(Date.now()) + Math.random().toString(16).slice(2),
        type: document.getElementById('activityType').value,
        date, duration, distance, calories,
        notes: document.getElementById('activityNotes').value.trim()
      });
      activities.sort((a,b) => b.date.localeCompare(a.date));
      saveActivities(); closeModal(); renderAll();
      showToast('Aktivität wurde gespeichert.');
    });

    function activityMarkup(item, withDelete = false) {
      const meta = ACTIVITY_META[item.type] || ACTIVITY_META.Sonstiges;
      const detailParts = [formatDate(item.date), `${formatNumber(item.duration)} Min.`];
      if (item.distance > 0) detailParts.push(`${formatNumber(item.distance, 1)} km`);
      if (item.notes) detailParts.push(item.notes);
      return `<div class="${withDelete ? 'history-item' : 'activity-row'}">
        <div class="activity-emoji">${meta.emoji}</div>
        <div class="activity-info"><strong>${escapeHTML(item.type)}</strong><span>${detailParts.map(escapeHTML).join(' · ')}</span></div>
        <div class="history-right"><div class="activity-metric"><strong>${formatNumber(item.duration)} Min.</strong><span>${item.calories > 0 ? formatNumber(item.calories) + ' kcal' : 'Aktivität'}</span></div>${withDelete ? `<button class="delete-btn" data-delete="${escapeHTML(item.id)}" aria-label="Eintrag löschen" title="Eintrag löschen">×</button>` : ''}</div>
      </div>`;
    }
    function renderRecent() {
      const list = document.getElementById('recentActivities');
      const latest = [...activities].sort((a,b) => b.date.localeCompare(a.date)).slice(0,3);
      list.innerHTML = latest.length ? latest.map(item => activityMarkup(item)).join('') : `<div class="empty-state"><span class="empty-icon">✳</span>Noch keine Aktivitäten eingetragen.<br>Dein erster Eintrag erscheint hier.</div>`;
    }
    function renderChart() {
      const chart = document.getElementById('weekChart');
      const start = startOfWeek();
      const days = ['Mo','Di','Mi','Do','Fr','Sa','So'];
      const values = days.map((_, index) => {
        const date = new Date(start); date.setDate(start.getDate() + index);
        const key = `${date.getFullYear()}-${String(date.getMonth()+1).padStart(2,'0')}-${String(date.getDate()).padStart(2,'0')}`;
        return sum(activities.filter(item => item.date === key), 'duration');
      });
      const max = Math.max(60, ...values);
      chart.innerHTML = values.map((value, i) => `<div class="chart-day"><div class="bar-track" title="${value} Minuten"><div class="bar-fill" style="height:${Math.max(value ? 5 : 2, value / max * 100)}%"></div></div><span>${days[i]}</span></div>`).join('');
    }
    function setProgress(barId, value, target) {
      document.getElementById(barId).style.width = `${Math.min(100, target > 0 ? value / target * 100 : 0)}%`;
    }
    function renderDashboard() {
      const week = weeklyActivities();
      document.getElementById('statMinutes').innerHTML = `${formatNumber(sum(week,'duration'))} <span class="stat-unit">Min.</span>`;
      document.getElementById('statCount').textContent = formatNumber(week.length);
      document.getElementById('statDistance').innerHTML = `${formatNumber(sum(week,'distance'),1)} <span class="stat-unit">km</span>`;
      document.getElementById('statCalories').innerHTML = `${formatNumber(sum(week,'calories'))} <span class="stat-unit">kcal</span>`;
      const minutes = sum(week,'duration');
      document.getElementById('weekGoalValue').textContent = formatNumber(minutes);
      document.getElementById('weekGoalTarget').textContent = formatNumber(goals.minutes);
      document.getElementById('weekGoalPercent').textContent = `${Math.round(Math.min(100, minutes / goals.minutes * 100))} %`;
      setProgress('weekGoalBar', minutes, goals.minutes);
      renderChart(); renderRecent();
    }
    function renderHistory() {
      const filter = document.getElementById('historyFilter').value;
      const filtered = [...activities].filter(item => filter === 'Alle' || item.type === filter).sort((a,b) => b.date.localeCompare(a.date));
      document.getElementById('historyCount').textContent = `${filtered.length} ${filtered.length === 1 ? 'Aktivität' : 'Aktivitäten'}`;
      const list = document.getElementById('historyList');
      list.innerHTML = filtered.length ? filtered.map(item => activityMarkup(item, true)).join('') : `<div class="empty-state"><span class="empty-icon">◷</span>Hier ist noch nichts zu sehen.<br>Trage eine Aktivität ein, um deinen Verlauf aufzubauen.</div>`;
      list.querySelectorAll('[data-delete]').forEach(button => button.addEventListener('click', () => {
        if (!confirm('Möchtest du diesen Eintrag wirklich löschen?')) return;
        activities = activities.filter(item => item.id !== button.dataset.delete);
        saveActivities(); renderAll(); renderHistory(); showToast('Eintrag gelöscht.');
      }));
    }
    document.getElementById('historyFilter').addEventListener('change', renderHistory);

    function renderGoals() {
      const week = weeklyActivities();
      const minutes = sum(week,'duration');
      const sessions = week.length;
      const distance = sum(week,'distance');
      document.getElementById('goalMinutesCurrent').textContent = formatNumber(minutes);
      document.getElementById('goalMinutesTarget').textContent = formatNumber(goals.minutes);
      document.getElementById('goalSessionsCurrent').textContent = formatNumber(sessions);
      document.getElementById('goalSessionsTarget').textContent = formatNumber(goals.sessions);
      document.getElementById('goalDistanceCurrent').textContent = formatNumber(distance,1);
      document.getElementById('goalDistanceTarget').textContent = formatNumber(goals.distance,1);
      setProgress('goalMinutesBar', minutes, goals.minutes);
      setProgress('goalSessionsBar', sessions, goals.sessions);
      setProgress('goalDistanceBar', distance, goals.distance);
      document.getElementById('goalMinutesInput').value = goals.minutes;
      document.getElementById('goalSessionsInput').value = goals.sessions;
      document.getElementById('goalDistanceInput').value = goals.distance;
    }
    document.getElementById('saveGoals').addEventListener('click', () => {
      const minutes = Number(document.getElementById('goalMinutesInput').value);
      const sessions = Number(document.getElementById('goalSessionsInput').value);
      const distance = Number(document.getElementById('goalDistanceInput').value);
      if (minutes < 1 || minutes > 10080 || sessions < 1 || sessions > 100 || distance <= 0 || distance > 2000) {
        showToast('Bitte gib gültige Zielwerte ein.'); return;
      }
      goals = { minutes, sessions, distance };
      saveGoalsData(); renderAll(); showToast('Deine Ziele wurden gespeichert.');
    });

    function renderActivityTypes() {
      const types = Object.entries(ACTIVITY_META);
      document.getElementById('activityTypes').innerHTML = types.map(([name, meta]) =>
        `<button type="button" class="type-card" data-type="${escapeHTML(name)}" aria-pressed="false"><span class="type-emoji">${meta.emoji}</span><strong>${escapeHTML(name)}</strong><span>${escapeHTML(meta.hint)} auswählen</span></button>`
      ).join('');
      document.querySelectorAll('#activityTypes [data-type]').forEach(button => {
        button.addEventListener('click', () => selectTrainingActivity(button.dataset.type));
      });
      updateTrainingUI();
    }

    function saveActiveTraining() {
      if (activeTraining) localStorage.setItem(ACTIVE_TRAINING_KEY, JSON.stringify(activeTraining));
      else localStorage.removeItem(ACTIVE_TRAINING_KEY);
    }
    function elapsedTrainingSeconds() {
      if (!activeTraining || !activeTraining.startedAt) return 0;
      return Math.max(0, Math.floor((Date.now() - Number(activeTraining.startedAt)) / 1000));
    }
    function formatClock(totalSeconds) {
      const h = String(Math.floor(totalSeconds / 3600)).padStart(2, '0');
      const m = String(Math.floor((totalSeconds % 3600) / 60)).padStart(2, '0');
      const sec = String(totalSeconds % 60).padStart(2, '0');
      return `${h}:${m}:${sec}`;
    }
    function updateTrainingUI() {
      const hasSession = Boolean(activeTraining);
      const running = Boolean(activeTraining && activeTraining.startedAt);
      const selectedType = Boolean(activeTraining && activeTraining.type);
      const elapsed = elapsedTrainingSeconds();
      const startButton = document.getElementById('trainingStart');
      const endButton = document.getElementById('trainingEnd');
      const selection = document.getElementById('trainingSelection');
      const extraFields = document.getElementById('trainingExtraFields');
      const stateLabel = document.getElementById('trainingStateLabel');
      const hint = document.getElementById('trainingHint');
      const reminder = document.getElementById('trainingReminder');

      document.getElementById('trainingTimer').textContent = formatClock(elapsed);
      startButton.disabled = running || (hasSession && !selectedType);
      startButton.textContent = running ? 'Training läuft' : (hasSession ? 'Training starten' : 'Training vorbereiten');
      selection.hidden = !hasSession || running;
      extraFields.hidden = !running;
      endButton.disabled = !running || !selectedType;

      if (!hasSession) {
        stateLabel.textContent = 'Bereit für dein Training';
        hint.textContent = 'Wähle zuerst deine Aktivität und bestätige anschließend mit „Training starten“.';
        reminder.textContent = '1. Aktivität auswählen. 2. Noch einmal „Training starten“ drücken. Erst dann läuft die Zeit.';
      } else if (!running && !selectedType) {
        stateLabel.textContent = 'Aktivität auswählen';
        hint.textContent = 'Die Zeit steht noch still. Wähle zuerst aus, was du machst.';
        reminder.textContent = 'Nach der Auswahl wird „Training starten“ freigeschaltet. Die Zeit beginnt erst mit diesem zweiten Klick.';
      } else if (!running && selectedType) {
        stateLabel.textContent = `Ausgewählt: ${ACTIVITY_META[activeTraining.type].emoji} ${activeTraining.type}`;
        hint.textContent = 'Alles bereit. Drücke jetzt erneut auf „Training starten“, um die Zeitmessung zu beginnen.';
        reminder.textContent = `Du hast ${activeTraining.type} ausgewählt. Erst der nächste Klick auf „Training starten“ startet die Uhr.`;
      } else {
        const meta = ACTIVITY_META[activeTraining.type] || ACTIVITY_META.Sonstiges;
        stateLabel.textContent = `Aktiv: ${meta.emoji} ${activeTraining.type}`;
        hint.textContent = 'Dein Training läuft. Drücke auf „Training beenden“, wenn du fertig bist.';
        reminder.textContent = `Zeit läuft für ${activeTraining.type}. Du kannst die Sportart während des Trainings nicht mehr versehentlich ändern.`;
      }

      document.querySelectorAll('#activityTypes [data-type]').forEach(button => {
        const selected = hasSession && button.dataset.type === activeTraining.type;
        button.classList.toggle('selected', selected);
        button.setAttribute('aria-pressed', selected ? 'true' : 'false');
      });
    }
    function beginTraining() {
      if (!activeTraining) {
        activeTraining = { startedAt: null, type: null };
        document.getElementById('trainingDistance').value = '';
        document.getElementById('trainingCalories').value = '';
        saveActiveTraining();
        updateTrainingUI();
        showToast('Wähle zuerst deine Aktivität aus.');
        return;
      }
      if (activeTraining.startedAt) {
        showToast('Dein Training läuft bereits.');
        return;
      }
      if (!activeTraining.type) {
        showToast('Bitte wähle zuerst eine Aktivität aus.');
        return;
      }
      activeTraining.startedAt = Date.now();
      saveActiveTraining();
      updateTrainingUI();
      startTrainingTicker();
      showToast(`${activeTraining.type}: Training gestartet!`);
    }
    function startTrainingTicker() {
      if (trainingInterval) clearInterval(trainingInterval);
      if (!activeTraining || !activeTraining.startedAt) return;
      updateTrainingUI();
      trainingInterval = setInterval(updateTrainingUI, 1000);
    }
    function selectTrainingActivity(type) {
      if (!activeTraining) {
        showToast('Drücke zuerst auf „Training vorbereiten“.');
        return;
      }
      if (activeTraining.startedAt) {
        showToast('Die Aktivität ist für dieses laufende Training festgelegt.');
        return;
      }
      if (!ACTIVITY_META[type]) return;
      activeTraining.type = type;
      saveActiveTraining();
      updateTrainingUI();
      showToast(`${type} ausgewählt. Drücke jetzt noch einmal auf „Training starten“.`);
    }
    function finishTraining() {
      if (!activeTraining || !activeTraining.startedAt) return;
      if (!activeTraining.type) {
        showToast('Bitte wähle zuerst eine Aktivität aus.');
        return;
      }
      const elapsedSeconds = elapsedTrainingSeconds();
      const duration = Math.max(1, Math.round(elapsedSeconds / 60));
      const distance = Number(document.getElementById('trainingDistance').value || 0);
      const calories = Number(document.getElementById('trainingCalories').value || 0);
      if (!Number.isFinite(distance) || distance < 0 || distance > 1000 || !Number.isFinite(calories) || calories < 0 || calories > 20000) {
        showToast('Bitte überprüfe Strecke und Kalorien.');
        return;
      }
      const startedAt = Number(activeTraining.startedAt);
      const startedDate = new Date(startedAt);
      const date = `${startedDate.getFullYear()}-${String(startedDate.getMonth()+1).padStart(2,'0')}-${String(startedDate.getDate()).padStart(2,'0')}`;
      activities.push({
        id: (window.crypto && crypto.randomUUID) ? crypto.randomUUID() : String(Date.now()) + Math.random().toString(16).slice(2),
        type: activeTraining.type, date, duration, distance, calories,
        notes: `Mit PapaFit getrackt (${formatClock(elapsedSeconds)}).`
      });
      activities.sort((a,b) => b.date.localeCompare(a.date));
      saveActivities();
      activeTraining = null;
      saveActiveTraining();
      if (trainingInterval) clearInterval(trainingInterval);
      trainingInterval = null;
      updateTrainingUI();
      renderAll();
      showToast(`Training beendet und gespeichert: ${duration} Min.`);
    }
    document.getElementById('trainingStart').addEventListener('click', beginTraining);
    document.getElementById('trainingEnd').addEventListener('click', finishTraining);


    function monthKey(date) { return `${date.getFullYear()}-${String(date.getMonth()+1).padStart(2,'0')}`; }
    function monthLabel(key) {
      const [year, month] = key.split('-').map(Number);
      return new Date(year, month - 1, 1).toLocaleDateString('de-DE', { month:'long', year:'numeric' });
    }
    function activitiesForMonth(key) { return activities.filter(item => item.date && item.date.slice(0,7) === key); }
    function monthStats(key) {
      const items = activitiesForMonth(key);
      return { items, sessions:items.length, minutes:sum(items,'duration'), distance:sum(items,'distance'), calories:sum(items,'calories') };
    }
    function changeLabel(current, previous, unit='') {
      if (!previous) return 'Kein Vormonat zum Vergleichen';
      const diff = current - previous;
      if (diff === 0) return 'Gleich wie im Vormonat';
      return `${diff > 0 ? '+' : '−'}${formatNumber(Math.abs(diff), unit === 'km' ? 1 : 0)} ${unit} zum Vormonat`;
    }
    function renderChangeLabel(elementId, current, previous, unit='') {
      const element = document.getElementById(elementId);
      element.textContent = changeLabel(current, previous, unit);
      element.classList.remove('trend-positive', 'trend-negative', 'trend-neutral');
      element.classList.add(!previous ? 'trend-neutral' : current > previous ? 'trend-positive' : current < previous ? 'trend-negative' : 'trend-neutral');
    }
    function renderWeightPage() {
      const sorted = [...weightEntries].sort((a,b) => a.date.localeCompare(b.date));
      const first = sorted[0], latest = sorted[sorted.length - 1];
      document.getElementById('weightStarting').textContent = first ? formatNumber(first.weight, 1) : '—';
      document.getElementById('weightStartingDate').textContent = first ? `Erster Eintrag am ${formatDate(first.date)}` : 'Trage dein erstes Gewicht ein, um dein Startgewicht festzuhalten.';
      document.getElementById('weightLatest').textContent = latest ? formatNumber(latest.weight, 1) : '—';
      document.getElementById('weightLatestDate').textContent = latest ? `Letzter Eintrag: ${formatDate(latest.date)}` : 'Noch kein Gewicht eingetragen.';
      const change = first && latest ? latest.weight - first.weight : null;
      document.getElementById('weightOverallChange').textContent = change === null ? '—' : `${change > 0 ? '+' : ''}${formatNumber(change, 1)}`;
      const list = document.getElementById('weightHistory');
      list.innerHTML = sorted.length ? [...sorted].reverse().map(item => `<div class="weight-entry-row"><span class="weight-entry-date">${escapeHTML(formatDate(item.date))}</span><div class="report-track" aria-hidden="true"><i style="width:100%"></i></div><strong class="weight-entry-value">${formatNumber(item.weight,1)} kg</strong><button type="button" class="weight-delete-btn" data-weight-delete="${escapeHTML(item.date)}" aria-label="Gewichtseintrag vom ${escapeHTML(formatDate(item.date))} löschen">Löschen</button></div>`).join('') : '<div class="empty-state">Noch keine Gewichtseinträge vorhanden.</div>';
      list.querySelectorAll('[data-weight-delete]').forEach(button => button.addEventListener('click', () => {
        const date = button.dataset.weightDelete;
        const entry = weightEntries.find(item => item.date === date);
        if (!entry) return;
        if (!confirm(`Möchtest du den Gewichtseintrag vom ${formatDate(date)} (${formatNumber(entry.weight, 1)} kg) wirklich löschen?`)) return;
        weightEntries = weightEntries.filter(item => item.date !== date);
        saveWeightEntries();
        renderWeightPage();
        renderMonthlyReport();
        showToast('Gewichtseintrag gelöscht.');
      }));
    }
    document.getElementById('weightDate').value = todayISO();
    document.getElementById('weightForm').addEventListener('submit', event => {
      event.preventDefault();
      const date = document.getElementById('weightDate').value;
      const weight = Number(document.getElementById('weightValue').value);
      if (!date || !Number.isFinite(weight) || weight < 1 || weight > 500) { showToast('Bitte überprüfe den Gewichtseintrag.'); return; }
      weightEntries = weightEntries.filter(item => item.date !== date);
      weightEntries.push({ date, weight });
      weightEntries.sort((a,b) => a.date.localeCompare(b.date));
      saveWeightEntries(); renderWeightPage(); renderMonthlyReport();
      document.getElementById('weightValue').value = '';
      // Die aufmunternde Nachricht erscheint bei jedem gespeicherten Eintrag – unabhängig davon, ob der Wert höher oder niedriger ist.
      showToast('Stark Papa! Ich hab dich lieb❤️. Mach weiter so.', 3000);
    });

    function renderMonthlyReport() {
      const picker = document.getElementById('reportMonth');
      if (!picker.value) picker.value = monthKey(new Date());
      const key = picker.value;
      const current = monthStats(key);
      const [year, month] = key.split('-').map(Number);
      const previousDate = new Date(year, month - 2, 1);
      const previous = monthStats(monthKey(previousDate));
      document.getElementById('reportMonthLabel').textContent = monthLabel(key);
      document.getElementById('reportSessions').textContent = formatNumber(current.sessions);
      document.getElementById('reportMinutes').textContent = `${formatNumber(current.minutes)} Min.`;
      document.getElementById('reportDistance').textContent = `${formatNumber(current.distance,1)} km`;
      document.getElementById('reportCalories').textContent = `${formatNumber(current.calories)} kcal`;
      renderChangeLabel('reportSessionsChange', current.sessions, previous.sessions, 'Trainingseinheiten');
      renderChangeLabel('reportMinutesChange', current.minutes, previous.minutes, 'Min.');
      renderChangeLabel('reportDistanceChange', current.distance, previous.distance, 'km');
      renderChangeLabel('reportCaloriesChange', current.calories, previous.calories, 'kcal');

      const counts = Object.entries(ACTIVITY_META).map(([type, meta]) => ({ type, emoji:meta.emoji, count:current.items.filter(item => item.type === type).length })).filter(item => item.count > 0).sort((a,b) => b.count-a.count);
      const breakdown = document.getElementById('reportBreakdown');
      breakdown.innerHTML = counts.length ? counts.map(item => `<div class="report-break-row"><span>${item.emoji} ${escapeHTML(item.type)}</span><div class="report-track"><i style="width:${Math.max(4,item.count/current.sessions*100)}%"></i></div><b>${item.count}×</b></div>`).join('') : '<div class="empty-state">Noch keine Aktivitäten in diesem Monat.</div>';

      const comparison = document.getElementById('reportComparison');
      const metrics = [
        ['Trainingseinheiten', current.sessions, previous.sessions, '×'],
        ['Bewegungszeit', current.minutes, previous.minutes, ' Min.'],
        ['Strecke', current.distance, previous.distance, ' km']
      ];
      comparison.innerHTML = metrics.map(([label, now, before, unit]) => {
        const diff = now - before;
        const text = diff === 0 ? '± 0' : `${diff > 0 ? '+' : '−'}${formatNumber(Math.abs(diff), label === 'Strecke' ? 1 : 0)}`;
        const trendClass = diff > 0 ? 'trend-positive' : diff < 0 ? 'trend-negative' : 'trend-neutral';
        return `<div class="report-break-row"><span>${label}</span><div class="report-track"><i style="width:${Math.max(now ? 4 : 0, Math.min(100, before ? now/before*50 : (now ? 100 : 0)))}%"></i></div><b class="${trendClass}">${text}${unit}</b></div>`;
      }).join('');

      const monthWeights = weightEntries.filter(item => item.date.startsWith(key)).sort((a,b) => a.date.localeCompare(b.date));
      const weightDelta = monthWeights.length > 1 ? monthWeights[monthWeights.length - 1].weight - monthWeights[0].weight : null;
      document.getElementById('reportWeightSummary').innerHTML = monthWeights.length ? `<strong>${monthWeights.length} Gewichtseinträge</strong><br>Erster Eintrag: ${formatNumber(monthWeights[0].weight,1)} kg · letzter Eintrag: ${formatNumber(monthWeights[monthWeights.length-1].weight,1)} kg<br>Veränderung im Monat: ${weightDelta === null ? 'Noch kein Vergleich möglich' : `${weightDelta > 0 ? '+' : ''}${formatNumber(weightDelta,1)} kg`}` : 'Für diesen Monat wurden keine Gewichtswerte eingetragen.';
      const best = [...current.items].sort((a,b) => b.duration-a.duration)[0];
      const highlight = document.getElementById('reportHighlight');
      if (!current.sessions) {
        highlight.textContent = 'In diesem Monat sind noch keine Aktivitäten gespeichert. Trage deine Bewegung ein – dein Monatsbericht füllt sich automatisch.';
      } else {
        const favorite = counts[0];
        highlight.innerHTML = `<strong>Dein persönlicher Rückblick:</strong> Im ${escapeHTML(monthLabel(key))} hast du ${current.sessions} ${current.sessions === 1 ? 'Trainingseinheit' : 'Trainingseinheiten'} gesammelt und dich insgesamt ${formatNumber(current.minutes)} Minuten bewegt. ${favorite ? `Am häufigsten warst du mit ${favorite.emoji} ${escapeHTML(favorite.type)} aktiv.` : ''} ${best ? `Deine längste Einheit war ${escapeHTML(best.type)} mit ${formatNumber(best.duration)} Minuten.` : ''}`;
      }
    }
    document.getElementById('reportMonth').addEventListener('change', renderMonthlyReport);
    document.getElementById('calendarPrev').addEventListener('click', () => {
      calendarMonth = new Date(calendarMonth.getFullYear(), calendarMonth.getMonth() - 1, 1);
      renderCalendar();
    });
    document.getElementById('calendarNext').addEventListener('click', () => {
      calendarMonth = new Date(calendarMonth.getFullYear(), calendarMonth.getMonth() + 1, 1);
      renderCalendar();
    });

    function renderAll() { renderDashboard(); renderGoals(); renderStreakSummary(); renderCalendar(); }
    const now = new Date();
    document.getElementById('datePill').textContent = now.toLocaleDateString('de-DE', { weekday: 'short', day: '2-digit', month: 'long' });
    document.getElementById('todayLabel').textContent = now.toLocaleDateString('de-DE', { weekday: 'long', day: 'numeric', month: 'long' });
    document.getElementById('activityDate').value = todayISO();
    document.getElementById('reportMonth').value = monthKey(new Date());
    renderActivityTypes(); renderAll(); renderCalendar(); renderWeightPage(); updateTrainingUI();
    if (activeTraining) startTrainingTicker();
  </script>

<script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("./sw.js");
  });
}
</script>

</body>
</html>
