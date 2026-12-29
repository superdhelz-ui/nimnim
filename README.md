```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>tebak aku! game gemas</title>
  <style>
    :root {
      --bg-a: #fff3f8;
      --bg-b: #f4ecff;
      --bg-c: #eaf7ff;
      --card: rgba(255, 255, 255, 0.92);
      --card-soft: #fff8fc;
      --ink: #3d2239;
      --muted: #845979;
      --pink: #ff6aa4;
      --pink-dark: #e24382;
      --lilac: #9d7bff;
      --mint: #25bfa3;
      --rose: #ff5b84;
      --amber: #f59e0b;
      --sky: #5cc8ff;
      --border: rgba(255, 125, 176, 0.28);
      --shadow: 0 16px 38px rgba(212, 109, 158, 0.16);
    }

    * {
      box-sizing: border-box;
      text-transform: lowercase;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      min-height: 100%;
      font-family: "inter", -apple-system, blinkmacsystemfont, "segoe ui", roboto, sans-serif;
      color: var(--ink);
      background: linear-gradient(155deg, var(--bg-a) 0%, var(--bg-b) 52%, var(--bg-c) 100%);
      overflow-x: hidden;
    }

    /* layered animated kawaii pastel background */
    .bg-layer {
      position: fixed;
      inset: -20px;
      z-index: 0;
      pointer-events: none;
      overflow: hidden;
      transition: transform 0.18s ease-out;
    }

    .bg-layer::before {
      content: "";
      position: absolute;
      inset: -18%;
      background-image:
        repeating-linear-gradient(0deg, rgba(255, 148, 192, 0.14) 0 1px, transparent 1px 42px),
        repeating-linear-gradient(90deg, rgba(167, 139, 250, 0.13) 0 1px, transparent 1px 42px),
        radial-gradient(rgba(255, 110, 164, 0.25) 1.6px, transparent 1.6px),
        radial-gradient(rgba(92, 200, 255, 0.2) 1.4px, transparent 1.4px);
      background-size: 42px 42px, 42px 42px, 28px 28px, 56px 56px;
      background-position: 0 0, 0 0, 8px 8px, 22px 22px;
      opacity: 0.88;
      animation: veilDrift 30s linear infinite;
    }

    .bg-layer::after {
      content: "";
      position: absolute;
      inset: -10%;
      background:
        radial-gradient(ellipse 54% 40% at 14% 18%, rgba(255, 178, 212, 0.56), transparent 66%),
        radial-gradient(ellipse 50% 44% at 86% 24%, rgba(214, 178, 255, 0.54), transparent 66%),
        radial-gradient(ellipse 56% 42% at 78% 84%, rgba(156, 240, 252, 0.52), transparent 66%),
        radial-gradient(ellipse 52% 38% at 24% 86%, rgba(254, 240, 138, 0.36), transparent 66%);
      animation: auroraShift 15s ease-in-out infinite alternate;
      mix-blend-mode: soft-light;
    }

    .blob {
      position: absolute;
      border-radius: 999px;
      filter: blur(46px);
      opacity: 0.72;
      will-change: transform;
    }
    .blob.b1 { width: 360px; height: 360px; top: -90px; left: -80px; background: radial-gradient(circle, #ff96c5, rgba(255,150,197,0)); animation: blobA 18s ease-in-out infinite alternate; }
    .blob.b2 { width: 410px; height: 410px; top: 24%; right: -120px; background: radial-gradient(circle, #c4b5fd, rgba(196,181,253,0)); animation: blobB 22s ease-in-out infinite alternate; }
    .blob.b3 { width: 380px; height: 380px; bottom: -110px; left: 12%; background: radial-gradient(circle, #7dd3fc, rgba(125,211,252,0)); animation: blobC 20s ease-in-out infinite alternate; }
    .blob.b4 { width: 310px; height: 310px; bottom: 18%; right: 14%; background: radial-gradient(circle, #fde68a, rgba(253,230,138,0)); animation: blobA 24s ease-in-out infinite alternate-reverse; }

    .deco-cloud {
      position: absolute;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.85);
      box-shadow: 0 10px 28px rgba(255, 145, 192, 0.2), inset 0 -6px 14px rgba(244, 188, 224, 0.35);
      will-change: transform;
    }
    .deco-cloud::before, .deco-cloud::after { content: ""; position: absolute; border-radius: 999px; background: inherit; }
    .deco-cloud.c1 { width: 138px; height: 42px; top: 9%; left: -150px; animation: cloudGlideA 34s linear infinite; }
    .deco-cloud.c1::before { width: 58px; height: 58px; top: -26px; left: 18px; }
    .deco-cloud.c1::after { width: 70px; height: 70px; top: -32px; right: 16px; }
    .deco-cloud.c2 { width: 114px; height: 36px; top: 52%; right: -140px; opacity: 0.88; animation: cloudGlideB 40s linear infinite; }
    .deco-cloud.c2::before { width: 46px; height: 46px; top: -22px; left: 14px; }
    .deco-cloud.c2::after { width: 56px; height: 56px; top: -26px; right: 14px; }
    .deco-cloud.c3 { width: 94px; height: 30px; top: 82%; left: -120px; opacity: 0.76; animation: cloudGlideA 48s linear -18s infinite; }
    .deco-cloud.c3::before { width: 38px; height: 38px; top: -18px; left: 12px; }
    .deco-cloud.c3::after { width: 44px; height: 44px; top: -20px; right: 12px; }

    .deco-moon {
      position: absolute;
      top: 12%;
      right: 7%;
      font-size: 38px;
      opacity: 0.68;
      filter: drop-shadow(0 6px 18px rgba(196, 181, 253, 0.55));
      animation: moonBob 6.5s ease-in-out infinite alternate;
    }

    .twinkle-star {
      position: absolute;
      font-size: var(--st-sz, 15px);
      opacity: 0.45;
      filter: drop-shadow(0 0 8px rgba(255, 255, 255, 0.92));
      animation: starTwinkle var(--st-dur, 3.6s) ease-in-out infinite;
    }

    .spark {
      position: absolute;
      bottom: -42px;
      font-size: var(--sz, 18px);
      opacity: 0;
      filter: drop-shadow(0 4px 10px rgba(255, 126, 179, 0.3));
      animation: riseSpark linear infinite;
      will-change: transform, opacity;
    }

    @keyframes veilDrift { 0% { transform: translate3d(0,0,0); } 100% { transform: translate3d(42px,42px,0); } }
    @keyframes auroraShift { 0% { transform: scale(1) rotate(-1deg); } 100% { transform: scale(1.06) rotate(1.5deg); } }
    @keyframes starTwinkle { 0%,100% { opacity: 0.25; transform: scale(0.85) rotate(-8deg); } 50% { opacity: 0.95; transform: scale(1.24) rotate(12deg); } }
    @keyframes cloudGlideA { 0% { transform: translate3d(0,0,0); } 100% { transform: translate3d(calc(100vw + 290px), 18px, 0); } }
    @keyframes cloudGlideB { 0% { transform: translate3d(0,0,0); } 100% { transform: translate3d(calc(-100vw - 270px), -20px, 0); } }
    @keyframes moonBob { 0% { transform: translateY(0) rotate(-8deg) scale(0.96); } 100% { transform: translateY(-14px) rotate(10deg) scale(1.06); } }
    @keyframes blobA { 0% { transform: translate(0,0) scale(1); } 100% { transform: translate(60px,48px) scale(1.1); } }
    @keyframes blobB { 0% { transform: translate(0,0) scale(1); } 100% { transform: translate(-65px,-42px) scale(1.08); } }
    @keyframes blobC { 0% { transform: translate(0,0) scale(1); } 100% { transform: translate(44px,-58px) scale(1.12); } }
    @keyframes riseSpark {
      0% { transform: translate3d(0,0,0) rotate(var(--rot0, -8deg)) scale(0.82); opacity: 0; }
      14% { opacity: 0.78; }
      82% { opacity: 0.6; }
      100% { transform: translate3d(var(--dx, 24px), -116vh, 0) rotate(var(--rot1, 24deg)) scale(1.16); opacity: 0; }
    }

    @media (prefers-reduced-motion: reduce) {
      .bg-layer::before, .bg-layer::after, .blob, .spark, .deco-cloud, .deco-moon, .twinkle-star { animation: none !important; opacity: 0.35; }
      .bg-layer { transform: none !important; }
    }

    /* layout & illustrated kawaii cards */
    .wrap {
      position: relative;
      z-index: 2;
      max-width: 860px;
      margin: 0 auto;
      padding: 18px 14px 78px;
    }

    .card {
      position: relative;
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 28px;
      box-shadow: var(--shadow), inset 0 0 0 2px rgba(255, 255, 255, 0.7);
      padding: 18px;
      backdrop-filter: blur(12px);
      overflow: hidden;
    }

    .card::before {
      content: "";
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 7px;
      background: repeating-linear-gradient(90deg, #ff85b8 0 14px, #c4b5fd 14px 28px, #8ce0ff 28px 42px, #fde68a 42px 56px);
      opacity: 0.78;
    }

    .subcard {
      position: relative;
      background: #fff;
      border: 1.5px solid var(--border);
      border-radius: 20px;
      padding: 14px;
      box-shadow: 0 8px 20px rgba(255, 130, 178, 0.08);
    }

    .header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      min-width: 0;
      flex: 1 1 240px;
    }

    .mascot-box {
      width: 58px;
      height: 58px;
      border-radius: 20px;
      background: linear-gradient(135deg, #ffe2ee, #ede4ff);
      border: 2px solid rgba(255, 110, 166, 0.35);
      display: grid;
      place-items: center;
      flex-shrink: 0;
      box-shadow: 0 8px 18px rgba(255, 110, 166, 0.22);
      animation: mascotFloat 3.4s ease-in-out infinite alternate;
    }
    @keyframes mascotFloat { from { transform: translateY(0) rotate(-3deg); } to { transform: translateY(-4px) rotate(3deg); } }

    .title { margin: 0; font-size: 21px; font-weight: 850; letter-spacing: -0.02em; }
    .subtitle { margin: 2px 0 0; font-size: 12.5px; color: var(--muted); }

    .stats { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 8px 14px;
      border-radius: 999px;
      background: #fff;
      border: 1.5px solid var(--border);
      font-size: 12.5px;
      font-weight: 800;
      box-shadow: 0 4px 12px rgba(255, 125, 176, 0.12);
    }

    .nav {
      display: flex;
      gap: 7px;
      overflow-x: auto;
      padding: 3px 2px 9px;
      margin-bottom: 14px;
      scrollbar-width: none;
    }
    .nav::-webkit-scrollbar { display: none; }

    .tab-btn {
      flex: 0 0 auto;
      padding: 10px 16px;
      border-radius: 999px;
      border: 1.5px solid var(--border);
      background: rgba(255, 255, 255, 0.92);
      color: var(--muted);
      font-weight: 750;
      font-size: 13px;
      cursor: pointer;
      transition: transform 0.14s ease, background 0.16s ease, color 0.16s ease;
    }
    .tab-btn:active { transform: scale(0.95); }
    .tab-btn.active {
      background: linear-gradient(135deg, #ff74ae, #ff537e);
      color: #fff;
      border-color: transparent;
      box-shadow: 0 8px 20px rgba(255, 83, 126, 0.3);
    }

    .panel { display: none; }
    .panel.active { display: block; animation: panelIn 0.2s ease; }
    @keyframes panelIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(270px, 1fr)); gap: 14px; }
    .mood-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(108px, 1fr)); gap: 8px; margin-top: 10px; }

    .mood-btn {
      padding: 11px 8px;
      border-radius: 17px;
      border: 1.5px solid var(--border);
      background: var(--card-soft);
      font-size: 13px;
      font-weight: 750;
      color: var(--ink);
      cursor: pointer;
      transition: transform 0.12s ease, border-color 0.12s ease, background 0.12s ease;
    }
    .mood-btn:active { transform: scale(0.95); }
    .mood-btn.selected {
      background: #ffe0ed;
      border-color: var(--pink);
      box-shadow: 0 0 0 3px rgba(255, 106, 164, 0.2);
    }

    .btn {
      border: none;
      border-radius: 16px;
      padding: 10px 15px;
      font-size: 13px;
      font-weight: 750;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      background: #ffe4f0;
      color: var(--ink);
      transition: transform 0.12s ease, filter 0.12s ease;
      box-shadow: 0 4px 12px rgba(255, 125, 176, 0.14);
    }
    .btn:hover { filter: brightness(0.97); }
    .btn:active { transform: scale(0.95); }
    .btn-primary { background: linear-gradient(135deg, var(--pink), var(--lilac)); color: #fff; box-shadow: 0 8px 20px rgba(255, 106, 164, 0.32); }
    .btn-mint { background: #d1fae5; color: #065f46; }
    .btn-rose { background: #ffe4e6; color: #9f1239; }
    .btn-indigo { background: #e0e7ff; color: #3730a3; }
    .btn-amber { background: #fef3c7; color: #92400e; }

    .opt-btn {
      width: 100%;
      text-align: left;
      padding: 12px 14px;
      border-radius: 16px;
      border: 1.5px solid var(--border);
      background: #fff;
      color: var(--ink);
      font-size: 14px;
      font-weight: 650;
      cursor: pointer;
      margin-bottom: 8px;
      transition: background 0.14s ease, border-color 0.14s ease;
    }
    .opt-btn:hover { background: #fff4f8; }
    .opt-btn.ok { background: #d1fae5; border-color: #10b981; color: #065f46; }
    .opt-btn.no { background: #ffe4e6; border-color: #f43f5e; color: #9f1239; }

    .game-canvas {
      width: 100%;
      height: 360px;
      display: block;
      border-radius: 22px;
      border: 2px solid rgba(255, 125, 176, 0.38);
      background: linear-gradient(180deg, #fff5fa 0%, #f1ebff 65%, #e6f7ff 100%);
      touch-action: none;
    }

    .touch-pad { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 10px; }

    .input, .textarea, .select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 14px;
      border: 1.5px solid var(--border);
      background: #fff;
      color: var(--ink);
      font-size: 13px;
      outline: none;
    }
    .input:focus, .textarea:focus, .select:focus { border-color: var(--pink); box-shadow: 0 0 0 3px rgba(255, 106, 164, 0.16); }

    .price-tag {
      display: inline-block;
      margin-top: 6px;
      padding: 4px 10px;
      border-radius: 999px;
      background: #fff0f6;
      color: var(--pink-dark);
      font-size: 12px;
      font-weight: 800;
      word-break: break-all;
    }

    .sticker-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 10px;
    }

    .list-row {
      padding: 10px 12px;
      border-radius: 14px;
      background: #fff8fc;
      border: 1px solid var(--border);
      margin-bottom: 8px;
      font-size: 13px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .modal-bg {
      position: fixed;
      inset: 0;
      background: rgba(61, 34, 57, 0.45);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 90;
    }
    .modal-bg.open { display: flex; }

    .modal-box {
      width: 100%;
      max-width: 520px;
      max-height: 90vh;
      overflow-y: auto;
      background: #fff;
      border-radius: 26px;
      padding: 20px;
      box-shadow: 0 24px 60px rgba(61, 34, 57, 0.28);
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(18px);
      background: #3d2239;
      color: #fff;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      opacity: 0;
      pointer-events: none;
      transition: all 0.22s ease;
      z-index: 120;
      max-width: 92vw;
      text-align: center;
    }
    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    .pop-emoji {
      position: fixed;
      pointer-events: none;
      font-size: 22px;
      z-index: 80;
      animation: popUp 0.9s ease-out forwards;
    }
    @keyframes popUp {
      0% { opacity: 1; transform: translate(-50%, 0) scale(0.85); }
      100% { opacity: 0; transform: translate(-50%, -84px) scale(1.32); }
    }
  </style>
</head>
<body>
  <div class="bg-layer" id="bg-layer" aria-hidden="true">
    <div class="blob b1"></div>
    <div class="blob b2"></div>
    <div class="blob b3"></div>
    <div class="blob b4"></div>
    <div class="deco-cloud c1"></div>
    <div class="deco-cloud c2"></div>
    <div class="deco-cloud c3"></div>
    <div class="deco-moon">🌙</div>
    <div class="twinkle-star" style="top:17%;left:13%;--st-sz:16px;--st-dur:3.1s;">✦</div>
    <div class="twinkle-star" style="top:28%;left:79%;--st-sz:19px;--st-dur:4.2s;">✧</div>
    <div class="twinkle-star" style="top:46%;left:8%;--st-sz:14px;--st-dur:3.7s;">✦</div>
    <div class="twinkle-star" style="top:66%;left:89%;--st-sz:17px;--st-dur:4.8s;">✩</div>
    <div class="twinkle-star" style="top:79%;left:24%;--st-sz:15px;--st-dur:3.4s;">✧</div>
    <div class="twinkle-star" style="top:39%;left:54%;--st-sz:13px;--st-dur:5.1s;">✦</div>
  </div>

  <div class="wrap">
    <header class="card header">
      <div class="brand">
        <div class="mascot-box" aria-hidden="true">
          <svg width="42" height="42" viewBox="0 0 48 48" fill="none">
            <circle cx="14" cy="14" r="7" fill="#ffb3d1"/>
            <circle cx="34" cy="14" r="7" fill="#ffb3d1"/>
            <circle cx="24" cy="26" r="15" fill="#fff"/>
            <circle cx="19" cy="25" r="2.4" fill="#3d2239"/>
            <circle cx="29" cy="25" r="2.4" fill="#3d2239"/>
            <ellipse cx="14.5" cy="28.5" rx="3.2" ry="1.8" fill="#ff8ab8"/>
            <ellipse cx="33.5" cy="28.5" rx="3.2" ry="1.8" fill="#ff8ab8"/>
            <path d="M21 30.5 Q24 34 27 30.5" stroke="#ff5b84" stroke-width="2.2" stroke-linecap="round"/>
            <path d="M24 10 L29 14 L24 18 L19 14 Z" fill="#ff6aa4"/>
          </svg>
        </div>
        <div style="min-width:0;">
          <h1 class="title">tebak aku!</h1>
          <p class="subtitle" id="header-sub">khusus buat sayang</p>
        </div>
      </div>
      <div class="stats">
        <div class="pill">🪙 <span id="pts-val">0</span> poin</div>
        <div class="pill">🔥 <span id="streak-val">0</span></div>
      </div>
    </header>

    <nav class="nav" id="nav-tabs" aria-label="menu utama">
      <button type="button" class="tab-btn active" data-tab="beranda">🏠 beranda</button>
      <button type="button" class="tab-btn" data-tab="kuis">💌 tebak aku</button>
      <button type="button" class="tab-btn" data-tab="hoax">🃏 benar/hoax</button>
      <button type="button" class="tab-btn" data-tab="tangkap">🧺 tangkap hati</button>
      <button type="button" class="tab-btn" data-tab="tembak">✈️ tembak hati</button>
      <button type="button" class="tab-btn" data-tab="voucher">🎟️ tukar voucher</button>
      <button type="button" class="tab-btn" data-tab="personality">🔐 edit personality</button>
    </nav>

    <!-- beranda -->
    <section id="panel-beranda" class="panel active">
      <div class="grid-2">
        <div class="card">
          <div class="sticker-row">
            <h2 style="margin:0;font-size:17px;">mood hari ini</h2>
            <svg width="34" height="34" viewBox="0 0 36 36" fill="none" aria-hidden="true">
              <path d="M18 30 C8 23 5 15 10 10 C13.5 6.8 17 8.5 18 11 C19 8.5 22.5 6.8 26 10 C31 15 28 23 18 30 Z" fill="#ff7eb3"/>
              <circle cx="13" cy="14" r="2.2" fill="#fff"/>
            </svg>
          </div>
          <p style="margin:0;font-size:13px;color:var(--muted);">pilih mood kamu hari ini biar makin gemas.</p>
          <div class="mood-grid" id="mood-grid"></div>
          <div style="margin-top:12px;display:flex;gap:8px;flex-wrap:wrap;">
            <input type="text" id="mood-note" class="input" placeholder="catatan kecil (opsional)" style="flex:1 1 170px;" />
            <button type="button" class="btn btn-primary" id="btn-save-mood">simpan mood</button>
          </div>
          <p id="mood-feedback" style="margin:10px 0 0;font-size:12px;color:var(--muted);"></p>
        </div>

        <div class="card">
          <div class="sticker-row">
            <h2 style="margin:0;font-size:17px;">peluk virtual</h2>
            <svg width="34" height="34" viewBox="0 0 36 36" fill="none" aria-hidden="true">
              <circle cx="18" cy="18" r="14" fill="#ede4ff"/>
              <path d="M11 19 C14 14 22 14 25 19" stroke="#ff6aa4" strok
