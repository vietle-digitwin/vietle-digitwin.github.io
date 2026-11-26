<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lê Tuấn Việt — Kỹ thuật Cơ điện tử</title>
<meta name="description" content="Lê Tuấn Việt — Kỹ thuật Cơ điện tử, Digital Twin.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<!--
  HƯỚNG DẪN CHỈNH SỬA
  - Các chỗ có class="ph" (viền gạch đứt màu cam) là dữ liệu mẫu: thay bằng thông tin thật rồi xoá class "ph".
  - Muốn tắt viền cam cho tất cả: đổi  body class="demo"  thành  body class="" .
  - Ảnh đại diện: đặt file avatar.jpg cạnh index.html, rồi bỏ comment thẻ <img> trong phần .avatar.
-->
<style>
  :root{
    --bg:#f4f5f7; --panel:#ffffff; --ink:#1b1f24; --ink-2:#4a525c; --ink-3:#7c858f;
    --line:#dde1e6; --accent:#0b5cad; --accent-soft:#e6eef8; --ok:#2e7d4f; --warn:#c26a00;
    --mono:'JetBrains Mono',ui-monospace,monospace; --sans:'Be Vietnam Pro',system-ui,sans-serif;
    --r:10px;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{font-family:var(--sans);background:var(--bg);color:var(--ink);line-height:1.6;font-size:16px}
  a{color:var(--accent);text-decoration:none}
  a:hover{text-decoration:underline}
  .wrap{max-width:1040px;margin:0 auto;padding:0 24px}

  /* placeholder marker (demo) */
  body.demo .ph{outline:1.5px dashed var(--warn);outline-offset:2px;border-radius:3px}

  /* top bar */
  header.bar{position:sticky;top:0;z-index:10;background:rgba(255,255,255,.92);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
  header.bar .wrap{display:flex;align-items:center;justify-content:space-between;height:56px}
  .brand{font-family:var(--mono);font-weight:500;font-size:14px;color:var(--ink);display:flex;align-items:center;gap:8px}
  .brand .dot{width:8px;height:8px;border-radius:50%;background:var(--ok);box-shadow:0 0 0 3px #2e7d4f22}
  nav a{color:var(--ink-2);font-size:14px;margin-left:22px}
  nav a:hover{color:var(--accent);text-decoration:none}

  /* hero */
  .hero{padding:72px 0 64px;position:relative;overflow:hidden;background:
    linear-gradient(90deg,var(--bg) 0%,rgba(244,245,247,.94) 42%,rgba(244,245,247,.55) 100%),
    linear-gradient(var(--line) 1px,transparent 1px) 0 0/28px 28px,
    linear-gradient(90deg,var(--line) 1px,transparent 1px) 0 0/28px 28px;}
  .hero .wrap{position:relative;z-index:1}
  .dt-bg{position:absolute;right:max(-120px,calc((100vw - 1040px)/2 - 170px));top:24px;width:400px;height:296px;z-index:0;opacity:.9;pointer-events:none}
  .dt-bg .solid{stroke:#4a525c;stroke-width:1.6;fill:none}
  .dt-bg .twin{stroke:var(--accent);stroke-width:1.2;fill:none;stroke-dasharray:4 4}
  .dt-bg .link{fill:none;stroke:var(--accent);stroke-width:1;stroke-dasharray:2 6;animation:flow 1.6s linear infinite}
  .dt-bg .pkt{fill:var(--accent)}
  .dt-bg text{font-family:var(--mono);font-size:10px;fill:var(--ink-3)}
  .dt-bg .lbl{fill:var(--accent)}
  @keyframes flow{to{stroke-dashoffset:-16}}
  @keyframes blink{50%{opacity:.25}}
  .dt-bg .live{animation:blink 1.4s ease-in-out infinite}
  @media (max-width:820px){.dt-bg{opacity:.25;right:-200px}}
  .hero .grid{display:grid;grid-template-columns:auto 1fr;gap:36px;align-items:center;max-width:700px}
  .lead{max-width:520px}
  .avatar{width:132px;height:132px;border-radius:14px;background:linear-gradient(135deg,#0b5cad,#1b1f24);display:grid;place-items:center;color:#fff;font-size:44px;font-weight:700;overflow:hidden}
  .avatar img{width:100%;height:100%;object-fit:cover}
  .tag{font-family:var(--mono);font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--accent)}
  h1{font-size:44px;line-height:1.15;margin:6px 0 10px;letter-spacing:-.02em}
  .lead{font-size:18px;color:var(--ink-2);max-width:620px}
  .chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:18px}
  .chip{font-size:13px;padding:5px 12px;border:1px solid var(--line);border-radius:999px;background:var(--panel);color:var(--ink-2)}
  .cta{display:flex;gap:12px;margin-top:24px}
  .btn{display:inline-block;padding:10px 18px;border-radius:8px;font-weight:600;font-size:14px;border:1px solid var(--accent)}
  .btn.primary{background:var(--accent);color:#fff}
  .btn.ghost{color:var(--accent);background:transparent}
  .btn:hover{text-decoration:none;filter:brightness(1.05)}

  /* stats strip */
  .stats{display:grid;grid-template-columns:repeat(4,1fr);background:var(--panel);border:1px solid var(--line);border-radius:var(--r);margin-top:44px}
  .stat{padding:18px 20px;border-right:1px solid var(--line)}
  .stat:last-child{border-right:none}
  .stat .k{font-family:var(--mono);font-size:11px;color:var(--ink-3);text-transform:uppercase;letter-spacing:.06em}
  .stat .v{font-size:22px;font-weight:700;margin-top:2px}

  /* sections */
  section{padding:56px 0}
  .sec-head{display:flex;align-items:baseline;gap:14px;margin-bottom:28px}
  .sec-head .no{font-family:var(--mono);color:var(--accent);font-size:13px}
  h2{font-size:28px;letter-spacing:-.01em}
  .sec-head .rule{flex:1;height:1px;background:var(--line)}

  .about{display:grid;grid-template-columns:1.4fr 1fr;gap:28px}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:var(--r);padding:24px}
  .about p{color:var(--ink-2);margin-bottom:12px}
  .kv{display:grid;grid-template-columns:120px 1fr;row-gap:10px;font-size:14px}
  .kv dt{color:var(--ink-3);font-family:var(--mono);font-size:12px;padding-top:2px}

  /* timeline */
  .tl{position:relative;padding-left:28px}
  .tl::before{content:"";position:absolute;left:7px;top:6px;bottom:6px;width:2px;background:var(--line)}
  .tl-item{position:relative;margin-bottom:22px}
  .tl-item::before{content:"";position:absolute;left:-28px;top:22px;width:16px;height:16px;border-radius:50%;background:var(--panel);border:3px solid var(--accent)}
  .tl-item.now::before{background:var(--accent);box-shadow:0 0 0 5px var(--accent-soft)}
  .tl-item .card{padding:20px 22px}
  .tl-top{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}
  .tl-item h3{font-size:18px}
  .when{font-family:var(--mono);font-size:12px;color:var(--ink-3);white-space:nowrap;padding-top:3px}
  .org{color:var(--accent);font-weight:500;font-size:14px;margin:2px 0 8px}
  .tl-item ul{padding-left:18px;color:var(--ink-2);font-size:15px}
  .tl-item li{margin:3px 0}
  .badge{display:inline-block;font-family:var(--mono);font-size:11px;padding:2px 8px;border-radius:4px;background:var(--accent-soft);color:var(--accent);margin-left:8px;vertical-align:2px}

  /* activities */
  .acts{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
  .act .ic{width:36px;height:36px;border-radius:8px;background:var(--accent-soft);display:grid;place-items:center;margin-bottom:12px}
  .act .ic svg{width:20px;height:20px;stroke:var(--accent);fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
  .act h3{font-size:16px;margin-bottom:4px}
  .act .when{display:block;margin-bottom:8px}
  .act p{font-size:14px;color:var(--ink-2)}

  /* skills */
  .skills{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
  .skill-row{margin-bottom:14px}
  .skill-row .lbl{display:flex;justify-content:space-between;font-size:14px;margin-bottom:5px}
  .skill-row .lbl span:last-child{font-family:var(--mono);font-size:12px;color:var(--ink-3)}
  .meter{height:6px;background:#e9ecef;border-radius:3px;overflow:hidden}
  .meter i{display:block;height:100%;background:var(--accent);border-radius:3px}
  .skills .card h3{font-size:15px;margin-bottom:14px;font-family:var(--mono);font-weight:500;color:var(--ink-3);text-transform:uppercase;letter-spacing:.06em}
  .tags{display:flex;flex-wrap:wrap;gap:8px}
  .tags span{font-size:13px;padding:4px 10px;border-radius:6px;background:#f0f2f5;color:var(--ink-2)}

  .private{display:flex;gap:14px;align-items:center;margin-top:16px;padding:16px 20px;border:1px dashed var(--line);border-radius:var(--r);color:var(--ink-2);font-size:14px;background:var(--panel)}
  .private svg{flex:none;width:22px;height:22px;stroke:var(--ink-3);fill:none;stroke-width:1.8}

  /* contact */
  .contact{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
  .contact a.card{display:block;color:var(--ink)}
  .contact a.card:hover{border-color:var(--accent);text-decoration:none}
  .contact .k{font-family:var(--mono);font-size:12px;color:var(--ink-3)}
  .contact .v{font-weight:600;margin-top:4px;word-break:break-all}

  footer{border-top:1px solid var(--line);padding:24px 0;color:var(--ink-3);font-size:13px;font-family:var(--mono)}
  footer .wrap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px}

  @media (max-width:820px){
    nav{display:none}
    .hero{padding:44px 0 36px}
    .hero .grid{grid-template-columns:1fr;gap:20px}
    h1{font-size:34px}
    .stats{grid-template-columns:repeat(2,1fr)}
    .stat:nth-child(2){border-right:none}
    .stat:nth-child(-n+2){border-bottom:1px solid var(--line)}
    .about,.skills,.acts,.contact{grid-template-columns:1fr}
  }
</style>
<style>
.iso{
  --anatomy-page:#0b0b0b;--anatomy-card:#131313;--anatomy-text:#a3a3a3;--anatomy-strong:#e6e6e6;--anatomy-muted:#6e6e6e;
  --anatomy-paper:#131313;--anatomy-face:#1b1b1b;--anatomy-top:#1c1c1c;
  --anatomy-shade-0:#0f0f0f;--anatomy-shade-1:#121212;--anatomy-shade-2:#151515;--anatomy-shade-3:#181818;
  --anatomy-lit-top:#262626;--anatomy-lit-shade:#1d1d1d;
  --anatomy-hi:#d4d4d4;--anatomy-mid:#6a6a6a;--anatomy-lo:#3e3e3e;--anatomy-faint:#2a2a2a;--anatomy-lit:#ffffff;
  --anatomy-halo:#050505;--anatomy-halo-opacity:.9;--anatomy-dot:#e6e6e6;
  --anatomy-red:#ff6b6b;--anatomy-green:#6be0a0;--anatomy-blue:#6b9bff;
  --anatomy-weight:.6px;--anatomy-ease:cubic-bezier(.32,.72,0,1);
  --anatomy-mono:ui-monospace,"SF Mono",Menlo,Consolas,monospace;
  --anatomy-lift:inset 0 1px 0 0 #ffffff0a,inset 0 0 0 1px #ffffff06,0 0 0 1px #00000026,0 1px 1px -.5px #00000014,0 3px 3px -1.5px #00000014,0 6px 6px -3px #00000014,0 12px 12px -6px #00000014;
}
.iso[data-theme="light"]{
  --anatomy-page:#f2f2ef;--anatomy-card:#fbfbfa;--anatomy-text:#57575a;--anatomy-strong:#18181a;--anatomy-muted:#8c8c90;
  --anatomy-paper:#fbfbfa;--anatomy-face:#ffffff;--anatomy-top:#ffffff;
  --anatomy-shade-0:#dcdcd9;--anatomy-shade-1:#e5e5e2;--anatomy-shade-2:#ededea;--anatomy-shade-3:#f4f4f1;
  --anatomy-lit-top:#ffffff;--anatomy-lit-shade:#eeeeeb;
  --anatomy-hi:#26262a;--anatomy-mid:#8a8a8f;--anatomy-lo:#b4b4b8;--anatomy-faint:#d4d4d6;--anatomy-lit:#000000;
  --anatomy-halo:#8a8a80;--anatomy-halo-opacity:.32;--anatomy-dot:#3a3a3e;
  --anatomy-red:#e5484d;--anatomy-green:#30a46c;--anatomy-blue:#3e63dd;
  --anatomy-lift:inset 0 1px 0 0 #ffffff,0 0 0 1px #0000000f,0 1px 1px -.5px #0000000a,0 3px 3px -1.5px #0000000a,0 6px 6px -3px #0000000a,0 12px 12px -6px #0000000a;
}
.iso-svg{display:block;width:100%;height:auto;overflow:visible}
.iso-svg path,.iso-svg circle{vector-effect:non-scaling-stroke}
.iso-fill{fill:var(--anatomy-paper);stroke:none}
.iso-solid[data-lit]>.iso-fill{fill:var(--anatomy-face)}
.iso-shade,.iso-top{stroke:none}
.iso-shade[data-shade="0"]{fill:var(--anatomy-shade-0)}
.iso-shade[data-shade="1"]{fill:var(--anatomy-shade-1)}
.iso-shade[data-shade="2"]{fill:var(--anatomy-shade-2)}
.iso-shade[data-shade="3"]{fill:var(--anatomy-shade-3)}
.iso-top{fill:var(--anatomy-top)}
.iso-solid[data-lit]>.iso-top{fill:var(--anatomy-lit-top)}
.iso-solid[data-lit]>.iso-shade{fill:var(--anatomy-lit-shade)}
.iso-solid[data-seamless]>.iso-shade,.iso-solid[data-seamless]>.iso-top{stroke-width:.4;stroke-linejoin:round}
.iso-solid[data-seamless]>.iso-shade[data-shade="0"]{stroke:var(--anatomy-shade-0)}
.iso-solid[data-seamless]>.iso-shade[data-shade="1"]{stroke:var(--anatomy-shade-1)}
.iso-solid[data-seamless]>.iso-shade[data-shade="2"]{stroke:var(--anatomy-shade-2)}
.iso-solid[data-seamless]>.iso-shade[data-shade="3"]{stroke:var(--anatomy-shade-3)}
.iso-solid[data-seamless]>.iso-top{stroke:var(--anatomy-top)}
.iso-solid[data-seamless][data-lit]>.iso-top{stroke:var(--anatomy-lit-top)}
.iso-solid[data-seamless][data-lit]>.iso-shade{stroke:var(--anatomy-lit-shade)}
.iso-solid[data-lit]>.iso-edge{stroke:var(--anatomy-lit)}
.iso-halo{fill:var(--anatomy-halo);stroke:none;filter:blur(9px);opacity:var(--anatomy-halo-opacity);transform:translateY(3px)}
.iso-line{fill:none;stroke:var(--anatomy-lo);stroke-width:var(--anatomy-weight);stroke-linecap:round;stroke-linejoin:round}
.iso-line[data-tone="hi"]{stroke:var(--anatomy-hi)}
.iso-line[data-tone="mid"]{stroke:var(--anatomy-mid)}
.iso-line[data-tone="lo"]{stroke:var(--anatomy-lo)}
.iso-line[data-tone="faint"]{stroke:var(--anatomy-faint)}
.iso-line[data-tone="lit"]{stroke:var(--anatomy-lit)}
.iso-line[data-tone="red"]{stroke:var(--anatomy-red)}
.iso-line[data-tone="green"]{stroke:var(--anatomy-green)}
.iso-line[data-tone="blue"]{stroke:var(--anatomy-blue)}
.iso-line[data-dotted]{stroke-dasharray:.01 3.5;stroke-width:1}
.iso-line[data-dashed]{stroke-dasharray:3 3}
.iso-line[data-flow]{stroke-dasharray:2 6}
.iso-wire-end{fill:var(--anatomy-paper);stroke:var(--anatomy-lo);stroke-width:var(--anatomy-weight)}
.iso-wire[data-tone="hi"] .iso-wire-end{stroke:var(--anatomy-hi)}
.iso-wire[data-tone="mid"] .iso-wire-end{stroke:var(--anatomy-mid)}
.iso-wire[data-tone="faint"] .iso-wire-end{stroke:var(--anatomy-faint)}
.iso-wire[data-tone="lit"] .iso-wire-end{stroke:var(--anatomy-lit)}
.iso-dots circle{fill:var(--anatomy-dot);stroke:none;opacity:.32}
.iso-dots[data-tone="hi"] circle{opacity:.85}
.iso-dots[data-tone="mid"] circle{opacity:.45}
.iso-dots[data-tone="lo"] circle{opacity:.22}
.iso-dots[data-tone="faint"] circle{opacity:.12}
.iso-face-text{fill:var(--anatomy-mid);font-family:var(--anatomy-mono);letter-spacing:.04em}
.iso-face-text[data-tone="hi"]{fill:var(--anatomy-hi)}
.iso-face-text[data-tone="lo"]{fill:var(--anatomy-lo)}
.iso-face-text[data-tone="faint"]{fill:var(--anatomy-faint)}
.tb-body{fill:var(--anatomy-shade-2);stroke:none}
.tb-shine{fill:var(--anatomy-top);stroke:none}
.tb-shade{fill:var(--anatomy-shade-0);stroke:none}
.tb-ring{fill:none;stroke:var(--anatomy-lo);stroke-width:.45;stroke-linecap:butt;stroke-linejoin:round}
.tb-ring[data-tone="mid"]{stroke:var(--anatomy-mid)}
.tb-ring[data-tone="faint"]{stroke:var(--anatomy-faint)}
.tb-ring[data-tone="hi"]{stroke:var(--anatomy-hi)}
@keyframes iso-flow{to{stroke-dashoffset:-32}}
@keyframes iso-pulse{0%,100%{opacity:.18}12%{opacity:1}40%{opacity:.18}}
.iso-line[data-flow]{animation:iso-flow 1600ms linear infinite}
.iso-dots circle[data-pulse]{animation:iso-pulse 1600ms steps(1,end) infinite;animation-delay:var(--pulse-at,0ms)}
.iso-figure{margin:32px 0 36px}
.iso-plate{position:relative;padding:52px 24px;border-radius:0;background:var(--anatomy-card);box-shadow:0 0 0 1px var(--anatomy-mid);--anatomy-paper:var(--anatomy-card)}
.iso-plate-corners{position:absolute;inset:18px 20px;pointer-events:none}
.iso-plate-corner{position:absolute;color:var(--anatomy-muted);font-family:var(--anatomy-mono);font-size:10.5px;line-height:1;letter-spacing:.04em;white-space:nowrap}
.iso-plate-corner[data-corner="fig"]{top:0;left:0;color:var(--anatomy-text)}
.iso-plate-corner[data-corner="title"]{top:0;right:0;text-transform:uppercase;letter-spacing:.1em}
.iso-plate-corner[data-corner="hint"]{bottom:0;left:0;text-transform:uppercase;letter-spacing:.1em}
.iso-plate-corner[data-corner="readout"]{right:0;bottom:0;color:var(--anatomy-text);font-variant-numeric:tabular-nums}
.iso-plate .iso-svg{margin:0 auto}
.iso-legend{display:grid;gap:8px;margin-top:12px;color:var(--anatomy-muted);font-size:13px;line-height:1.55}
.iso-keys{display:flex;flex-wrap:wrap;gap:6px 18px}
.iso-key{display:inline-flex;align-items:center;gap:7px}
.iso-swatch{width:16px;height:10px;flex:none;overflow:visible}
.iso-swatch path{fill:none;stroke:var(--anatomy-hi);stroke-width:1;vector-effect:non-scaling-stroke;stroke-linejoin:round;stroke-linecap:round}
.iso-swatch[data-mark="raised"] path,.iso-swatch[data-mark="flat"] path{stroke:var(--anatomy-mid)}
.iso-swatch[data-mark="lit"] path{stroke:var(--anatomy-lit)}
.iso-swatch[data-mark="dim"] path{stroke:var(--anatomy-lo)}
.iso-swatch[data-mark="dotted"] path{stroke-dasharray:.01 3;stroke-width:1.4}
.iso-swatch[data-mark="dashed"] path{stroke-dasharray:3 2.5}
.iso-swatch[data-mark="red"] path{stroke:var(--anatomy-red)}
.iso-swatch[data-mark="green"] path{stroke:var(--anatomy-green)}
.iso-swatch[data-mark="blue"] path{stroke:var(--anatomy-blue)}
.iso-swatch-crease{stroke:var(--anatomy-lo)!important}
@media (max-width:560px){.iso-plate{padding:48px 12px 70px}.iso-plate-corner[data-corner="hint"]{bottom:18px}}
@media (prefers-reduced-motion:reduce){.iso-line[data-flow],.iso-dots circle[data-pulse]{animation:none}}

.dt-host{background:transparent}
.dt-host .iso-figure{margin:0}
</style>
</head>
<body>

<header class="bar">
  <div class="wrap">
    <div class="brand"><span class="dot"></span>Lê Tuấn Việt</div>
    <nav>
      <a href="#twin">Digital Twin</a>
      <a href="#edu">Học tập</a>
    </nav>
  </div>
</header>

<main>
  <!-- HERO -->
  <div class="hero">
    <svg class="dt-bg" viewBox="0 0 620 460" aria-hidden="true">
      <!-- physical machine (left, solid) -->
      <g transform="translate(70,150)">
        <path class="solid" d="M0 180 L90 220 L190 170 L100 130 Z"/>
        <path class="solid" d="M0 180 V200 L90 240 V220 M90 240 L190 190 V170"/>
        <path class="solid" d="M20 150 V40 M160 140 V30 M20 40 L160 30 L160 50 L20 60 Z"/>
        <path class="solid" d="M80 52 V110 L100 118 V60 M90 118 V140"/>
        <path class="solid" d="M60 165 L110 188 L140 172 L90 150 Z"/>
        <text x="-4" y="268">PHYSICAL SYSTEM</text>
      </g>
      <!-- virtual twin (right, dashed) -->
      <g transform="translate(370,60)">
        <path class="twin" d="M0 180 L90 220 L190 170 L100 130 Z"/>
        <path class="twin" d="M0 180 V200 L90 240 V220 M90 240 L190 190 V170"/>
        <path class="twin" d="M20 150 V40 M160 140 V30 M20 40 L160 30 L160 50 L20 60 Z"/>
        <path class="twin" d="M80 52 V110 L100 118 V60 M90 118 V140"/>
        <path class="twin" d="M60 165 L110 188 L140 172 L90 150 Z"/>
        <text class="lbl" x="-4" y="268">VIRTUAL TWIN</text>
        <circle class="pkt live" cx="90" cy="125" r="4"/>
      </g>
      <!-- data link -->
      <path class="link" d="M230 250 C300 250 300 200 370 200"/>
      <path class="link" d="M230 280 C320 290 330 240 390 240"/>
      <g transform="translate(262,140)">
        <rect x="0" y="0" width="112" height="58" rx="6" fill="#fff" stroke="#dde1e6"/>
        <text x="10" y="18">T_spindle  <tspan class="lbl">42.6°C</tspan></text>
        <text x="10" y="33">RPM        <tspan class="lbl">12 000</tspan></text>
        <text x="10" y="48">sync <tspan class="lbl live">● live</tspan></text>
      </g>
      
    </svg>
    <div class="wrap">
      <div class="grid">
        <div class="avatar">TV<!-- <img src="avatar.jpg" alt="Lê Tuấn Việt"> --></div>
        <div>
          <div class="tag">Digital Twin · Kỹ thuật Cơ điện tử</div>
          <h1>Lê Tuấn Việt</h1>
          <p class="lead">Học viên cao học ngành Kỹ thuật Cơ điện tử, định hướng Digital Twin.</p>
        </div>
      </div>

      <div class="stats">
        <div class="stat"><div class="k">Định hướng</div><div class="v">Digital Twin</div></div>
        <div class="stat"><div class="k">Bậc hiện tại</div><div class="v">Học viên cao học</div></div>
        <div class="stat"><div class="k">Tốt nghiệp ĐH</div><div class="v">Loại Giỏi</div></div>
        <div class="stat"><div class="k">Chuyên ngành</div><div class="v">Cơ điện tử</div></div>
      </div>
    </div>
  </div>


  <!-- DIGITAL TWIN FIGURE -->
  <section id="twin">
    <div class="wrap">
      <div class="sec-head"><span class="no">01</span><h2>Mô hình Digital Twin</h2><span class="rule"></span></div>
      <div class="iso dt-host" data-theme="light"><style>
@import url("https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&display=swap");
.iso{--anatomy-mono:"JetBrains Mono",Consolas,Menlo,"DejaVu Sans Mono",monospace}
.iso-plate-corner,.dt-scr-text{font-family:"JetBrains Mono",Consolas,Menlo,"DejaVu Sans Mono",monospace}
.dt-well{fill:var(--anatomy-shade-1)}
.dt-bezel{fill:var(--anatomy-top)}
.dt-glass{fill:var(--anatomy-lit-shade)}
.dt-scan{fill:none;stroke:var(--anatomy-faint);stroke-width:.4px;vector-effect:non-scaling-stroke;opacity:.55}
.dt-grid{fill:none;stroke:var(--anatomy-faint);stroke-width:.5px;vector-effect:non-scaling-stroke}
.dt-work{fill:none;stroke:var(--anatomy-lo);stroke-width:.6px;vector-effect:non-scaling-stroke}
.dt-plan{fill:none;stroke:var(--anatomy-lo);stroke-width:.5px;stroke-dasharray:1.2 1.4;vector-effect:non-scaling-stroke}
.dt-trace{fill:none;stroke:var(--anatomy-lit);stroke-width:.9px;vector-effect:non-scaling-stroke;stroke-linejoin:round;stroke-linecap:round}
.dt-beam,.dt-cross{fill:none;stroke:var(--anatomy-lit);stroke-width:.6px;vector-effect:non-scaling-stroke;opacity:.55}
.dt-dot{fill:var(--anatomy-lit)}
.dt-ring{fill:none;stroke:var(--anatomy-lit);stroke-width:.6px;vector-effect:non-scaling-stroke}
.dt-ring[data-off]{stroke-dasharray:1 1.2}
.dt-scr-text{fill:var(--anatomy-lit);font-family:var(--anatomy-mono);letter-spacing:.06em}
.dt-cut{fill:none;stroke:var(--anatomy-lo);stroke-width:1.6px;stroke-linecap:round;stroke-linejoin:round;vector-effect:non-scaling-stroke;opacity:.7}
.dt-cord{stroke-width:1.1px}
.dt-link{transition:opacity .4s var(--anatomy-ease)}
.dt-link[data-off]{opacity:.35;stroke-dasharray:2 2}
[data-part="link-led"],[data-part="sync-led"]{transition:opacity .4s var(--anatomy-ease)}
.iso-stage{touch-action:pan-y;cursor:pointer}
.iso-stage:focus{outline:none}
.iso-stage:focus-visible{outline:1px solid var(--anatomy-muted);outline-offset:6px}
.dt-sr{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
</style><figure class="iso-figure"><div class="iso-plate"><div class="iso-plate-corners" aria-hidden="true"><span class="iso-plate-corner" data-corner="fig">Hình 1</span><span class="iso-plate-corner" data-corner="title">Digital Twin</span><span class="iso-plate-corner" data-corner="hint">Bấm để ngắt đường truyền</span><span class="iso-plate-corner" data-corner="readout" data-readout>X −56.0 · Y −5.0 · trễ 0.0 mm</span></div><div class="iso-stage" tabindex="0" role="button" aria-label="Digital Twin. Bấm để ngắt hoặc nối lại đường truyền dữ liệu."><svg xmlns="http://www.w3.org/2000/svg" class="iso-svg" viewBox="0 0 640 430" role="img" aria-label="A digital twin on a bench: a mini three-axis gantry mill cuts a pocket in a POM block, its controller reads the motor positions and sends them down a cord to a monitor, where a top-down twin of the machine follows the real spindle."><path class="iso-halo" d="M56.5 236.5L56.5 234.9L57.2 233.4L58.4 232L60.1 230.7L213.7 139.2L215.9 138.1L218.5 137.3L221.4 136.7L224.4 136.4L227.5 136.4L230.5 136.8L233.3 137.4L235.9 138.2L577.9 281.7L580.1 282.9L581.8 284.1L582.9 285.6L583.5 287.1L583.5 300.7L583.5 302.2L582.8 303.8L581.6 305.2L579.9 306.4L426.3 398L424.1 399.1L421.5 399.9L418.6 400.5L415.6 400.8L412.5 400.7L409.5 400.4L406.7 399.8L404.1 398.9L62.1 255.4L59.9 254.3L58.2 253L57.1 251.6L56.5 250.1Z"/><g class="iso-solid"><path class="iso-fill" d="M217.1 168.9L217.4 167.6L218.3 166.5L219.7 165.5L221.5 164.6L223.6 164L225.9 163.6L228.4 163.5L230.8 163.7L233.1 164.1L235.2 164.8L236.9 165.7L238.1 166.7L238.9 167.9L239.1 169.1L239.1 171.3L238.8 172.5L237.9 173.7L236.5 174.7L234.7 175.6L232.6 176.2L230.3 176.6L227.8 176.7L225.4 176.5L223.1 176.1L221 175.4L219.3 174.5L218.1 173.4L217.3 172.3L217.1 171Z"/><path class="iso-shade" data-shade="0" d="M236.5 174.7L234.7 175.6L234.7 173.4L236.5 172.5ZM234.7 175.6L232.6 176.2L232.6 174L234.7 173.4ZM239.1 171.3L238.8 172.5L238.8 170.3L239.1 169.1ZM238.8 172.5L237.9 173.7L237.9 171.5L238.8 170.3ZM237.9 173.7L236.5 174.7L236.5 172.5L237.9 171.5Z"/><path class="iso-shade" data-shade="1" d="M232.6 176.2L230.3 176.6L230.3 174.4L232.6 174ZM230.3 176.6L227.8 176.7L227.8 174.5L230.3 174.4Z"/><path class="iso-shade" data-shade="2" d="M227.8 176.7L225.4 176.5L225.4 174.3L227.8 174.5ZM225.4 176.5L223.1 176.1L223.1 173.9L225.4 174.3Z"/><path class="iso-shade" data-shade="3" d="M223.1 176.1L221 175.4L221 173.2L223.1 173.9ZM221 175.4L219.3 174.5L219.3 172.3L221 173.2ZM219.3 174.5L218.1 173.4L218.1 171.3L219.3 172.3ZM218.1 173.4L217.3 172.3L217.3 170.1L218.1 171.3ZM217.3 172.3L217.1 171L217.1 168.9L217.3 170.1Z"/><path class="iso-top" d="M236.5 172.5L234.7 173.4L232.6 174L230.3 174.4L227.8 174.5L225.4 174.3L223.1 173.9L221 173.2L219.3 172.3L218.1 171.3L217.3 170.1L217.1 168.9L217.4 167.6L218.3 166.5L219.7 165.5L221.5 164.6L223.6 164L225.9 163.6L228.4 163.5L230.8 163.7L233.1 164.1L235.2 164.8L236.9 165.7L238.1 166.7L238.9 167.9L239.1 169.1L238.8 170.3L237.9 171.5Z"/><path class="iso-line iso-crease" data-tone="faint" d="M239.1 169.1L238.8 170.3L237.9 171.5L236.5 172.5L234.7 173.4L232.6 174L230.3 174.4L227.8 174.5L225.4 174.3L223.1 173.9L221 173.2L219.3 172.3L218.1 171.3L217.3 170.1L217.1 168.9"/><path class="iso-line iso-edge" data-tone="lo" d="M217.1 168.9L217.4 167.6L218.3 166.5L219.7 165.5L221.5 164.6L223.6 164L225.9 163.6L228.4 163.5L230.8 163.7L233.1 164.1L235.2 164.8L236.9 165.7L238.1 166.7L238.9 167.9L239.1 169.1M239.1 171.3L238.8 172.5L237.9 173.7L236.5 174.7L234.7 175.6L232.6 176.2L230.3 176.6L227.8 176.7L225.4 176.5L223.1 176.1L221 175.4L219.3 174.5L218.1 173.4L217.3 172.3L217.1 171M217.1 168.9L217.1 171M239.1 169.1L239.1 171.3"/></g><g class="iso-solid"><path class="iso-fill" d="M219.6 164.3L219.9 163.3L220.5 162.4L221.6 161.6L223 161L224.6 160.5L226.4 160.2L228.3 160.1L230.2 160.2L232 160.6L233.6 161.1L234.9 161.8L235.8 162.6L236.4 163.5L236.6 164.5L236.6 169.1L236.3 170L235.7 170.9L234.6 171.7L233.2 172.4L231.6 172.9L229.8 173.1L227.9 173.2L226 173.1L224.2 172.8L222.6 172.2L221.3 171.6L220.4 170.7L219.8 169.8L219.6 168.9Z"/><path class="iso-shade" data-shade="0" d="M234.6 171.7L233.2 172.4L233.2 167.7L234.6 167.1ZM233.2 172.4L231.6 172.9L231.6 168.2L233.2 167.7ZM236.6 169.1L236.3 170L236.3 165.4L236.6 164.5ZM236.3 170L235.7 170.9L235.7 166.3L236.3 165.4ZM235.7 170.9L234.6 171.7L234.6 167.1L235.7 166.3Z"/><path class="iso-shade" data-shade="1" d="M231.6 172.9L229.8 173.1L229.8 168.5L231.6 168.2ZM229.8 173.1L227.9 173.2L227.9 168.6L229.8 168.5Z"/><path class="iso-shade" data-shade="2" d="M227.9 173.2L226 173.1L226 168.5L227.9 168.6ZM226 173.1L224.2 172.8L224.2 168.1L226 168.5Z"/><path class="iso-shade" data-shade="3" d="M224.2 172.8L222.6 172.2L222.6 167.6L224.2 168.1ZM222.6 172.2L221.3 171.6L221.3 166.9L222.6 167.6ZM221.3 171.6L220.4 170.7L220.4 166.1L221.3 166.9ZM220.4 170.7L219.8 169.8L219.8 165.2L220.4 166.1ZM219.8 169.8L219.6 168.9L219.6 164.3L219.8 165.2Z"/><path class="iso-top" d="M234.6 167.1L233.2 167.7L231.6 168.2L229.8 168.5L227.9 168.6L226 168.5L224.2 168.1L222.6 167.6L221.3 166.9L220.4 166.1L219.8 165.2L219.6 164.3L219.9 163.3L220.5 162.4L221.6 161.6L223 161L224.6 160.5L226.4 160.2L228.3 160.1L230.2 160.2L232 160.6L233.6 161.1L234.9 161.8L235.8 162.6L236.4 163.5L236.6 164.5L236.3 165.4L235.7 166.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M236.6 164.5L236.3 165.4L235.7 166.3L234.6 167.1L233.2 167.7L231.6 168.2L229.8 168.5L227.9 168.6L226 168.5L224.2 168.1L222.6 167.6L221.3 166.9L220.4 166.1L219.8 165.2L219.6 164.3"/><path class="iso-line iso-edge" data-tone="mid" d="M219.6 164.3L219.9 163.3L220.5 162.4L221.6 161.6L223 161L224.6 160.5L226.4 160.2L228.3 160.1L230.2 160.2L232 160.6L233.6 161.1L234.9 161.8L235.8 162.6L236.4 163.5L236.6 164.5M236.6 169.1L236.3 170L235.7 170.9L234.6 171.7L233.2 172.4L231.6 172.9L229.8 173.1L227.9 173.2L226 173.1L224.2 172.8L222.6 172.2L221.3 171.6L220.4 170.7L219.8 169.8L219.6 168.9M219.6 164.3L219.6 168.9M236.6 164.5L236.6 169.1"/></g><g class="iso-solid"><path class="iso-fill" d="M87.7 245.9L88.1 244.7L88.9 243.6L90.3 242.5L92.1 241.7L94.2 241.1L96.6 240.7L99 240.6L101.5 240.7L103.8 241.2L105.8 241.9L107.5 242.7L108.8 243.8L109.5 245L109.7 246.2L109.7 248.4L109.4 249.6L108.5 250.8L107.2 251.8L105.4 252.6L103.3 253.3L100.9 253.6L98.5 253.8L96 253.6L93.7 253.1L91.7 252.5L90 251.6L88.7 250.5L88 249.3L87.7 248.1Z"/><path class="iso-shade" data-shade="0" d="M107.2 251.8L105.4 252.6L105.4 250.5L107.2 249.6ZM105.4 252.6L103.3 253.3L103.3 251.1L105.4 250.5ZM109.7 248.4L109.4 249.6L109.4 247.4L109.7 246.2ZM109.4 249.6L108.5 250.8L108.5 248.6L109.4 247.4ZM108.5 250.8L107.2 251.8L107.2 249.6L108.5 248.6Z"/><path class="iso-shade" data-shade="1" d="M103.3 253.3L100.9 253.6L100.9 251.5L103.3 251.1ZM100.9 253.6L98.5 253.8L98.5 251.6L100.9 251.5Z"/><path class="iso-shade" data-shade="2" d="M98.5 253.8L96 253.6L96 251.4L98.5 251.6ZM96 253.6L93.7 253.1L93.7 251L96 251.4Z"/><path class="iso-shade" data-shade="3" d="M93.7 253.1L91.7 252.5L91.7 250.3L93.7 251ZM91.7 252.5L90 251.6L90 249.4L91.7 250.3ZM90 251.6L88.7 250.5L88.7 248.3L90 249.4ZM88.7 250.5L88 249.3L88 247.2L88.7 248.3ZM88 249.3L87.7 248.1L87.7 245.9L88 247.2Z"/><path class="iso-top" d="M107.2 249.6L105.4 250.5L103.3 251.1L100.9 251.5L98.5 251.6L96 251.4L93.7 251L91.7 250.3L90 249.4L88.7 248.3L88 247.2L87.7 245.9L88.1 244.7L88.9 243.6L90.3 242.5L92.1 241.7L94.2 241.1L96.6 240.7L99 240.6L101.5 240.7L103.8 241.2L105.8 241.9L107.5 242.7L108.8 243.8L109.5 245L109.7 246.2L109.4 247.4L108.5 248.6Z"/><path class="iso-line iso-crease" data-tone="faint" d="M109.7 246.2L109.4 247.4L108.5 248.6L107.2 249.6L105.4 250.5L103.3 251.1L100.9 251.5L98.5 251.6L96 251.4L93.7 251L91.7 250.3L90 249.4L88.7 248.3L88 247.2L87.7 245.9"/><path class="iso-line iso-edge" data-tone="lo" d="M87.7 245.9L88.1 244.7L88.9 243.6L90.3 242.5L92.1 241.7L94.2 241.1L96.6 240.7L99 240.6L101.5 240.7L103.8 241.2L105.8 241.9L107.5 242.7L108.8 243.8L109.5 245L109.7 246.2M109.7 248.4L109.4 249.6L108.5 250.8L107.2 251.8L105.4 252.6L103.3 253.3L100.9 253.6L98.5 253.8L96 253.6L93.7 253.1L91.7 252.5L90 251.6L88.7 250.5L88 249.3L87.7 248.1M87.7 245.9L87.7 248.1M109.7 246.2L109.7 248.4"/></g><g class="iso-solid"><path class="iso-fill" d="M90.3 241.3L90.5 240.4L91.2 239.5L92.2 238.7L93.6 238.1L95.3 237.6L97.1 237.3L99 237.2L100.8 237.3L102.6 237.7L104.2 238.2L105.5 238.9L106.5 239.7L107.1 240.6L107.2 241.5L107.2 246.2L107 247.1L106.3 248L105.2 248.8L103.9 249.5L102.2 249.9L100.4 250.2L98.5 250.3L96.6 250.2L94.9 249.8L93.3 249.3L92 248.6L91 247.8L90.4 246.9L90.3 246Z"/><path class="iso-shade" data-shade="0" d="M105.2 248.8L103.9 249.5L103.9 244.8L105.2 244.2ZM103.9 249.5L102.2 249.9L102.2 245.3L103.9 244.8ZM107.2 246.2L107 247.1L107 242.5L107.2 241.5ZM107 247.1L106.3 248L106.3 243.4L107 242.5ZM106.3 248L105.2 248.8L105.2 244.2L106.3 243.4Z"/><path class="iso-shade" data-shade="1" d="M102.2 249.9L100.4 250.2L100.4 245.6L102.2 245.3ZM100.4 250.2L98.5 250.3L98.5 245.7L100.4 245.6Z"/><path class="iso-shade" data-shade="2" d="M98.5 250.3L96.6 250.2L96.6 245.6L98.5 245.7ZM96.6 250.2L94.9 249.8L94.9 245.2L96.6 245.6Z"/><path class="iso-shade" data-shade="3" d="M94.9 249.8L93.3 249.3L93.3 244.7L94.9 245.2ZM93.3 249.3L92 248.6L92 244L93.3 244.7ZM92 248.6L91 247.8L91 243.2L92 244ZM91 247.8L90.4 246.9L90.4 242.3L91 243.2ZM90.4 246.9L90.3 246L90.3 241.3L90.4 242.3Z"/><path class="iso-top" d="M105.2 244.2L103.9 244.8L102.2 245.3L100.4 245.6L98.5 245.7L96.6 245.6L94.9 245.2L93.3 244.7L92 244L91 243.2L90.4 242.3L90.3 241.3L90.5 240.4L91.2 239.5L92.2 238.7L93.6 238.1L95.3 237.6L97.1 237.3L99 237.2L100.8 237.3L102.6 237.7L104.2 238.2L105.5 238.9L106.5 239.7L107.1 240.6L107.2 241.5L107 242.5L106.3 243.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M107.2 241.5L107 242.5L106.3 243.4L105.2 244.2L103.9 244.8L102.2 245.3L100.4 245.6L98.5 245.7L96.6 245.6L94.9 245.2L93.3 244.7L92 244L91 243.2L90.4 242.3L90.3 241.3"/><path class="iso-line iso-edge" data-tone="mid" d="M90.3 241.3L90.5 240.4L91.2 239.5L92.2 238.7L93.6 238.1L95.3 237.6L97.1 237.3L99 237.2L100.8 237.3L102.6 237.7L104.2 238.2L105.5 238.9L106.5 239.7L107.1 240.6L107.2 241.5M107.2 246.2L107 247.1L106.3 248L105.2 248.8L103.9 249.5L102.2 249.9L100.4 250.2L98.5 250.3L96.6 250.2L94.9 249.8L93.3 249.3L92 248.6L91 247.8L90.4 246.9L90.3 246M90.3 241.3L90.3 246M107.2 241.5L107.2 246.2"/></g><g class="iso-solid"><path class="iso-fill" d="M530.3 300.2L530.6 299L531.5 297.9L532.8 296.8L534.6 296L536.7 295.4L539.1 295L541.5 294.9L544 295L546.3 295.5L548.3 296.2L550 297L551.3 298.1L552 299.3L552.3 300.5L552.3 302.7L551.9 303.9L551.1 305.1L549.7 306.1L547.9 306.9L545.8 307.6L543.4 307.9L541 308.1L538.5 307.9L536.2 307.4L534.2 306.8L532.5 305.9L531.2 304.8L530.5 303.6L530.3 302.4Z"/><path class="iso-shade" data-shade="0" d="M549.7 306.1L547.9 306.9L547.9 304.8L549.7 303.9ZM547.9 306.9L545.8 307.6L545.8 305.4L547.9 304.8ZM552.3 302.7L551.9 303.9L551.9 301.7L552.3 300.5ZM551.9 303.9L551.1 305.1L551.1 302.9L551.9 301.7ZM551.1 305.1L549.7 306.1L549.7 303.9L551.1 302.9Z"/><path class="iso-shade" data-shade="1" d="M545.8 307.6L543.4 307.9L543.4 305.8L545.8 305.4ZM543.4 307.9L541 308.1L541 305.9L543.4 305.8Z"/><path class="iso-shade" data-shade="2" d="M541 308.1L538.5 307.9L538.5 305.7L541 305.9ZM538.5 307.9L536.2 307.4L536.2 305.3L538.5 305.7Z"/><path class="iso-shade" data-shade="3" d="M536.2 307.4L534.2 306.8L534.2 304.6L536.2 305.3ZM534.2 306.8L532.5 305.9L532.5 303.7L534.2 304.6ZM532.5 305.9L531.2 304.8L531.2 302.6L532.5 303.7ZM531.2 304.8L530.5 303.6L530.5 301.5L531.2 302.6ZM530.5 303.6L530.3 302.4L530.3 300.2L530.5 301.5Z"/><path class="iso-top" d="M549.7 303.9L547.9 304.8L545.8 305.4L543.4 305.8L541 305.9L538.5 305.7L536.2 305.3L534.2 304.6L532.5 303.7L531.2 302.6L530.5 301.5L530.3 300.2L530.6 299L531.5 297.9L532.8 296.8L534.6 296L536.7 295.4L539.1 295L541.5 294.9L544 295L546.3 295.5L548.3 296.2L550 297L551.3 298.1L552 299.3L552.3 300.5L551.9 301.7L551.1 302.9Z"/><path class="iso-line iso-crease" data-tone="faint" d="M552.3 300.5L551.9 301.7L551.1 302.9L549.7 303.9L547.9 304.8L545.8 305.4L543.4 305.8L541 305.9L538.5 305.7L536.2 305.3L534.2 304.6L532.5 303.7L531.2 302.6L530.5 301.5L530.3 300.2"/><path class="iso-line iso-edge" data-tone="lo" d="M530.3 300.2L530.6 299L531.5 297.9L532.8 296.8L534.6 296L536.7 295.4L539.1 295L541.5 294.9L544 295L546.3 295.5L548.3 296.2L550 297L551.3 298.1L552 299.3L552.3 300.5M552.3 302.7L551.9 303.9L551.1 305.1L549.7 306.1L547.9 306.9L545.8 307.6L543.4 307.9L541 308.1L538.5 307.9L536.2 307.4L534.2 306.8L532.5 305.9L531.2 304.8L530.5 303.6L530.3 302.4M530.3 300.2L530.3 302.4M552.3 300.5L552.3 302.7"/></g><g class="iso-solid"><path class="iso-fill" d="M532.8 295.6L533 294.7L533.7 293.8L534.8 293L536.1 292.4L537.8 291.9L539.6 291.6L541.5 291.5L543.4 291.6L545.1 292L546.7 292.5L548 293.2L549 294L549.6 294.9L549.7 295.8L549.7 300.5L549.5 301.4L548.8 302.3L547.8 303.1L546.4 303.8L544.7 304.2L542.9 304.5L541 304.6L539.2 304.5L537.4 304.1L535.8 303.6L534.5 302.9L533.5 302.1L532.9 301.2L532.8 300.3Z"/><path class="iso-shade" data-shade="0" d="M547.8 303.1L546.4 303.8L546.4 299.1L547.8 298.5ZM546.4 303.8L544.7 304.2L544.7 299.6L546.4 299.1ZM549.7 300.5L549.5 301.4L549.5 296.8L549.7 295.8ZM549.5 301.4L548.8 302.3L548.8 297.7L549.5 296.8ZM548.8 302.3L547.8 303.1L547.8 298.5L548.8 297.7Z"/><path class="iso-shade" data-shade="1" d="M544.7 304.2L542.9 304.5L542.9 299.9L544.7 299.6ZM542.9 304.5L541 304.6L541 300L542.9 299.9Z"/><path class="iso-shade" data-shade="2" d="M541 304.6L539.2 304.5L539.2 299.9L541 300ZM539.2 304.5L537.4 304.1L537.4 299.5L539.2 299.9Z"/><path class="iso-shade" data-shade="3" d="M537.4 304.1L535.8 303.6L535.8 299L537.4 299.5ZM535.8 303.6L534.5 302.9L534.5 298.3L535.8 299ZM534.5 302.9L533.5 302.1L533.5 297.5L534.5 298.3ZM533.5 302.1L532.9 301.2L532.9 296.6L533.5 297.5ZM532.9 301.2L532.8 300.3L532.8 295.6L532.9 296.6Z"/><path class="iso-top" d="M547.8 298.5L546.4 299.1L544.7 299.6L542.9 299.9L541 300L539.2 299.9L537.4 299.5L535.8 299L534.5 298.3L533.5 297.5L532.9 296.6L532.8 295.6L533 294.7L533.7 293.8L534.8 293L536.1 292.4L537.8 291.9L539.6 291.6L541.5 291.5L543.4 291.6L545.1 292L546.7 292.5L548 293.2L549 294L549.6 294.9L549.7 295.8L549.5 296.8L548.8 297.7Z"/><path class="iso-line iso-crease" data-tone="faint" d="M549.7 295.8L549.5 296.8L548.8 297.7L547.8 298.5L546.4 299.1L544.7 299.6L542.9 299.9L541 300L539.2 299.9L537.4 299.5L535.8 299L534.5 298.3L533.5 297.5L532.9 296.6L532.8 295.6"/><path class="iso-line iso-edge" data-tone="mid" d="M532.8 295.6L533 294.7L533.7 293.8L534.8 293L536.1 292.4L537.8 291.9L539.6 291.6L541.5 291.5L543.4 291.6L545.1 292L546.7 292.5L548 293.2L549 294L549.6 294.9L549.7 295.8M549.7 300.5L549.5 301.4L548.8 302.3L547.8 303.1L546.4 303.8L544.7 304.2L542.9 304.5L541 304.6L539.2 304.5L537.4 304.1L535.8 303.6L534.5 302.9L533.5 302.1L532.9 301.2L532.8 300.3M532.8 295.6L532.8 300.3M549.7 295.8L549.7 300.5"/></g><g class="iso-solid"><path class="iso-fill" d="M400.9 377.3L401.2 376.1L402.1 374.9L403.5 373.9L405.3 373.1L407.4 372.4L409.7 372.1L412.2 372L414.6 372.1L416.9 372.6L419 373.2L420.7 374.1L421.9 375.2L422.7 376.4L422.9 377.6L422.9 379.8L422.6 381L421.7 382.1L420.3 383.2L418.5 384L416.4 384.7L414.1 385L411.6 385.1L409.2 385L406.9 384.5L404.8 383.8L403.1 383L401.9 381.9L401.1 380.7L400.9 379.5Z"/><path class="iso-shade" data-shade="0" d="M420.3 383.2L418.5 384L418.5 381.8L420.3 381ZM418.5 384L416.4 384.7L416.4 382.5L418.5 381.8ZM422.9 379.8L422.6 381L422.6 378.8L422.9 377.6ZM422.6 381L421.7 382.1L421.7 380L422.6 378.8ZM421.7 382.1L420.3 383.2L420.3 381L421.7 380Z"/><path class="iso-shade" data-shade="1" d="M416.4 384.7L414.1 385L414.1 382.8L416.4 382.5ZM414.1 385L411.6 385.1L411.6 383L414.1 382.8Z"/><path class="iso-shade" data-shade="2" d="M411.6 385.1L409.2 385L409.2 382.8L411.6 383ZM409.2 385L406.9 384.5L406.9 382.4L409.2 382.8Z"/><path class="iso-shade" data-shade="3" d="M406.9 384.5L404.8 383.8L404.8 381.7L406.9 382.4ZM404.8 383.8L403.1 383L403.1 380.8L404.8 381.7ZM403.1 383L401.9 381.9L401.9 379.7L403.1 380.8ZM401.9 381.9L401.1 380.7L401.1 378.5L401.9 379.7ZM401.1 380.7L400.9 379.5L400.9 377.3L401.1 378.5Z"/><path class="iso-top" d="M420.3 381L418.5 381.8L416.4 382.5L414.1 382.8L411.6 383L409.2 382.8L406.9 382.4L404.8 381.7L403.1 380.8L401.9 379.7L401.1 378.5L400.9 377.3L401.2 376.1L402.1 374.9L403.5 373.9L405.3 373.1L407.4 372.4L409.7 372.1L412.2 372L414.6 372.1L416.9 372.6L419 373.2L420.7 374.1L421.9 375.2L422.7 376.4L422.9 377.6L422.6 378.8L421.7 380Z"/><path class="iso-line iso-crease" data-tone="faint" d="M422.9 377.6L422.6 378.8L421.7 380L420.3 381L418.5 381.8L416.4 382.5L414.1 382.8L411.6 383L409.2 382.8L406.9 382.4L404.8 381.7L403.1 380.8L401.9 379.7L401.1 378.5L400.9 377.3"/><path class="iso-line iso-edge" data-tone="lo" d="M400.9 377.3L401.2 376.1L402.1 374.9L403.5 373.9L405.3 373.1L407.4 372.4L409.7 372.1L412.2 372L414.6 372.1L416.9 372.6L419 373.2L420.7 374.1L421.9 375.2L422.7 376.4L422.9 377.6M422.9 379.8L422.6 381L421.7 382.1L420.3 383.2L418.5 384L416.4 384.7L414.1 385L411.6 385.1L409.2 385L406.9 384.5L404.8 383.8L403.1 383L401.9 381.9L401.1 380.7L400.9 379.5M400.9 377.3L400.9 379.5M422.9 377.6L422.9 379.8"/></g><g class="iso-solid"><path class="iso-fill" d="M403.4 372.7L403.7 371.8L404.3 370.9L405.4 370.1L406.8 369.4L408.4 369L410.2 368.7L412.1 368.6L414 368.7L415.8 369L417.4 369.6L418.7 370.3L419.6 371.1L420.2 372L420.4 372.9L420.4 377.6L420.1 378.5L419.5 379.4L418.4 380.2L417 380.8L415.4 381.3L413.6 381.6L411.7 381.7L409.8 381.6L408 381.2L406.4 380.7L405.1 380L404.2 379.2L403.6 378.3L403.4 377.3Z"/><path class="iso-shade" data-shade="0" d="M418.4 380.2L417 380.8L417 376.2L418.4 375.6ZM417 380.8L415.4 381.3L415.4 376.7L417 376.2ZM420.4 377.6L420.1 378.5L420.1 373.9L420.4 372.9ZM420.1 378.5L419.5 379.4L419.5 374.8L420.1 373.9ZM419.5 379.4L418.4 380.2L418.4 375.6L419.5 374.8Z"/><path class="iso-shade" data-shade="1" d="M415.4 381.3L413.6 381.6L413.6 377L415.4 376.7ZM413.6 381.6L411.7 381.7L411.7 377.1L413.6 377Z"/><path class="iso-shade" data-shade="2" d="M411.7 381.7L409.8 381.6L409.8 376.9L411.7 377.1ZM409.8 381.6L408 381.2L408 376.6L409.8 376.9Z"/><path class="iso-shade" data-shade="3" d="M408 381.2L406.4 380.7L406.4 376.1L408 376.6ZM406.4 380.7L405.1 380L405.1 375.4L406.4 376.1ZM405.1 380L404.2 379.2L404.2 374.6L405.1 375.4ZM404.2 379.2L403.6 378.3L403.6 373.7L404.2 374.6ZM403.6 378.3L403.4 377.3L403.4 372.7L403.6 373.7Z"/><path class="iso-top" d="M418.4 375.6L417 376.2L415.4 376.7L413.6 377L411.7 377.1L409.8 376.9L408 376.6L406.4 376.1L405.1 375.4L404.2 374.6L403.6 373.7L403.4 372.7L403.7 371.8L404.3 370.9L405.4 370.1L406.8 369.4L408.4 369L410.2 368.7L412.1 368.6L414 368.7L415.8 369L417.4 369.6L418.7 370.3L419.6 371.1L420.2 372L420.4 372.9L420.1 373.9L419.5 374.8Z"/><path class="iso-line iso-crease" data-tone="faint" d="M420.4 372.9L420.1 373.9L419.5 374.8L418.4 375.6L417 376.2L415.4 376.7L413.6 377L411.7 377.1L409.8 376.9L408 376.6L406.4 376.1L405.1 375.4L404.2 374.6L403.6 373.7L403.4 372.7"/><path class="iso-line iso-edge" data-tone="mid" d="M403.4 372.7L403.7 371.8L404.3 370.9L405.4 370.1L406.8 369.4L408.4 369L410.2 368.7L412.1 368.6L414 368.7L415.8 369L417.4 369.6L418.7 370.3L419.6 371.1L420.2 372L420.4 372.9M420.4 377.6L420.1 378.5L419.5 379.4L418.4 380.2L417 380.8L415.4 381.3L413.6 381.6L411.7 381.7L409.8 381.6L408 381.2L406.4 380.7L405.1 380L404.2 379.2L403.6 378.3L403.4 377.3M403.4 372.7L403.4 377.3M420.4 372.9L420.4 377.6"/></g><g class="iso-solid"><path class="iso-fill" d="M56.5 229.7L56.5 228.1L57.2 226.6L58.4 225.2L60.1 223.9L213.7 132.4L215.9 131.3L218.5 130.5L221.4 129.9L224.4 129.6L227.5 129.6L230.5 130L233.3 130.6L235.9 131.4L577.9 274.9L580.1 276L581.8 277.3L582.9 278.8L583.5 280.3L583.5 293.9L583.5 295.4L582.8 296.9L581.6 298.4L579.9 299.6L426.3 391.2L424.1 392.2L421.5 393.1L418.6 393.7L415.6 393.9L412.5 393.9L409.5 393.6L406.7 393L404.1 392.1L62.1 248.6L59.9 247.5L58.2 246.2L57.1 244.8L56.5 243.3Z"/><path class="iso-shade" data-shade="0" d="M583.5 293.9L583.5 295.4L583.5 281.8L583.5 280.3ZM583.5 295.4L582.8 296.9L582.8 283.3L583.5 281.8ZM582.8 296.9L581.6 298.4L581.6 284.7L582.8 283.3ZM581.6 298.4L579.9 299.6L579.9 286L581.6 284.7ZM579.9 299.6L426.3 391.2L426.3 377.6L579.9 286ZM426.3 391.2L424.1 392.2L424.1 378.6L426.3 377.6ZM424.1 392.2L421.5 393.1L421.5 379.5L424.1 378.6Z"/><path class="iso-shade" data-shade="1" d="M421.5 393.1L418.6 393.7L418.6 380L421.5 379.5ZM418.6 393.7L415.6 393.9L415.6 380.3L418.6 380Z"/><path class="iso-shade" data-shade="2" d="M415.6 393.9L412.5 393.9L412.5 380.3L415.6 380.3ZM412.5 393.9L409.5 393.6L409.5 380L412.5 380.3ZM409.5 393.6L406.7 393L406.7 379.4L409.5 380Z"/><path class="iso-shade" data-shade="3" d="M406.7 393L404.1 392.1L404.1 378.5L406.7 379.4ZM404.1 392.1L62.1 248.6L62.1 235L404.1 378.5ZM62.1 248.6L59.9 247.5L59.9 233.9L62.1 235ZM59.9 247.5L58.2 246.2L58.2 232.6L59.9 233.9ZM58.2 246.2L57.1 244.8L57.1 231.2L58.2 232.6ZM57.1 244.8L56.5 243.3L56.5 229.7L57.1 231.2Z"/><path class="iso-top" d="M577.9 274.9L580.1 276L581.8 277.3L582.9 278.8L583.5 280.3L583.5 281.8L582.8 283.3L581.6 284.7L579.9 286L426.3 377.6L424.1 378.6L421.5 379.5L418.6 380L415.6 380.3L412.5 380.3L409.5 380L406.7 379.4L404.1 378.5L62.1 235L59.9 233.9L58.2 232.6L57.1 231.2L56.5 229.7L56.5 228.1L57.2 226.6L58.4 225.2L60.1 223.9L213.7 132.4L215.9 131.3L218.5 130.5L221.4 129.9L224.4 129.6L227.5 129.6L230.5 130L233.3 130.6L235.9 131.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M583.5 280.3L583.5 281.8L582.8 283.3L581.6 284.7L579.9 286L426.3 377.6L424.1 378.6L421.5 379.5L418.6 380L415.6 380.3L412.5 380.3L409.5 380L406.7 379.4L404.1 378.5L62.1 235L59.9 233.9L58.2 232.6L57.1 231.2L56.5 229.7"/><path class="iso-line iso-bevel" data-tone="faint" d="M583.5 280.3L581 281.7L580.4 282.9L579.4 284.1L577.9 285.3L424.4 376.7L422.5 377.7L420.3 378.4L417.9 378.8L415.4 379.1L412.8 379.1L410.2 378.8L407.9 378.3L405.6 377.5L63.8 234.1L61.9 233.1L60.4 232L59.5 230.8L56.5 229.7"/><path class="iso-line" data-tone="faint" d="M583.5 289.8L583.5 291.4L582.8 292.9L581.6 294.3L579.9 295.5L426.3 387.1L424.1 388.2L421.5 389L418.6 389.6L415.6 389.9L412.5 389.8L409.5 389.5L406.7 388.9L404.1 388.1L62.1 244.5L59.9 243.4L58.2 242.2L57.1 240.7L56.5 239.2"/><path class="iso-line iso-edge" data-tone="mid" d="M56.5 229.7L56.5 228.1L57.2 226.6L58.4 225.2L60.1 223.9L213.7 132.4L215.9 131.3L218.5 130.5L221.4 129.9L224.4 129.6L227.5 129.6L230.5 130L233.3 130.6L235.9 131.4L577.9 274.9L580.1 276L581.8 277.3L582.9 278.8L583.5 280.3M583.5 293.9L583.5 295.4L582.8 296.9L581.6 298.4L579.9 299.6L426.3 391.2L424.1 392.2L421.5 393.1L418.6 393.7L415.6 393.9L412.5 393.9L409.5 393.6L406.7 393L404.1 392.1L62.1 248.6L59.9 247.5L58.2 246.2L57.1 244.8L56.5 243.3M583.5 280.3L583.5 293.9M56.5 229.7L56.5 243.3"/></g><path class="iso-line" data-tone="lo" d="M572.9 278L574 278.5L574.8 279.1L575.4 279.9L575.7 280.6L575.7 281.4L575.3 282.1L574.7 282.9L573.9 283.5L420.2 375L419.1 375.6L417.9 376L416.4 376.3L414.9 376.4L413.4 376.4L411.9 376.2L410.4 375.9L409.2 375.5L67.1 232L66 231.4L65.2 230.8L64.6 230.1L64.3 229.3L64.3 228.6L64.7 227.8L65.3 227.1L66.1 226.5L219.8 134.9L220.9 134.4L222.1 134L223.6 133.7L225.1 133.5L226.6 133.5L228.1 133.7L229.6 134L230.8 134.4Z"/><path class="iso-line" data-tone="lo" d="M228.4 138.6L227.4 139L226.1 139.2L224.7 139.1L223.6 138.8L222.7 138.3L222.3 137.6L222.5 136.9L223.1 136.3L224.2 135.9L225.5 135.7L226.8 135.8L228 136.1L228.8 136.7L229.2 137.3L229.1 138ZM570.5 282.1L569.4 282.5L568.1 282.7L566.8 282.6L565.6 282.3L564.8 281.8L564.4 281.1L564.5 280.4L565.2 279.9L566.2 279.4L567.5 279.2L568.9 279.3L570.1 279.6L570.9 280.2L571.3 280.8L571.1 281.5ZM74.8 230.1L73.8 230.5L72.5 230.7L71.1 230.6L69.9 230.3L69.1 229.8L68.7 229.1L68.9 228.5L69.5 227.9L70.6 227.5L71.9 227.3L73.2 227.3L74.4 227.7L75.2 228.2L75.6 228.8L75.5 229.5ZM416.9 373.6L415.8 374L414.5 374.2L413.2 374.1L412 373.8L411.2 373.3L410.8 372.7L410.9 372L411.6 371.4L412.6 371L413.9 370.8L415.3 370.9L416.4 371.2L417.3 371.7L417.7 372.3L417.5 373Z"/><g class="iso-dots" data-tone="mid"><circle cx="225.8" cy="137.5" r="0.5"/><circle cx="567.8" cy="281" r="0.5"/><circle cx="72.2" cy="229" r="0.5"/><circle cx="414.2" cy="372.5" r="0.5"/></g><g class="iso-solid"><path class="iso-fill" d="M86.2 215.1L86.5 214.7L213.9 138.8L214.6 138.6L215.4 138.6L216.1 138.7L222.1 141.3L222.6 141.6L222.7 142L222.7 142.8L222.3 143.2L95 219.1L94.3 219.3L93.5 219.3L92.8 219.2L86.7 216.6L86.3 216.3L86.2 215.9Z"/><path class="iso-shade" data-shade="0" d="M222.7 142.8L222.3 143.2L222.3 142.4L222.7 142ZM222.3 143.2L95 219.1L95 218.2L222.3 142.4ZM95 219.1L94.3 219.3L94.3 218.5L95 218.2Z"/><path class="iso-shade" data-shade="1" d="M94.3 219.3L93.5 219.3L93.5 218.5L94.3 218.5Z"/><path class="iso-shade" data-shade="2" d="M93.5 219.3L92.8 219.2L92.8 218.3L93.5 218.5Z"/><path class="iso-shade" data-shade="3" d="M92.8 219.2L86.7 216.6L86.7 215.8L92.8 218.3ZM86.7 216.6L86.3 216.3L86.3 215.5L86.7 215.8ZM86.3 216.3L86.2 215.9L86.2 215.1L86.3 215.5Z"/><path class="iso-top" d="M222.1 141.3L222.6 141.6L222.7 142L222.3 142.4L95 218.2L94.3 218.5L93.5 218.5L92.8 218.3L86.7 215.8L86.3 215.5L86.2 215.1L86.5 214.7L213.9 138.8L214.6 138.6L215.4 138.6L216.1 138.7Z"/><path class="iso-line iso-edge" data-tone="lo" d="M86.2 215.1L86.5 214.7L213.9 138.8L214.6 138.6L215.4 138.6L216.1 138.7L222.1 141.3L222.6 141.6L222.7 142M222.7 142.8L222.3 143.2L95 219.1L94.3 219.3L93.5 219.3L92.8 219.2L86.7 216.6L86.3 216.3L86.2 215.9M222.7 142L222.7 142.8M86.2 215.1L86.2 215.9"/></g><path class="iso-line" data-tone="lo" d="M214.5 146.3L212.1 145.3M210.5 148.7L208.1 147.7M206.4 151.1L204 150.1M202.4 153.5L200 152.5M194.3 158.3L191.9 157.3M190.3 160.7L187.9 159.7M186.2 163.1L183.8 162.1M182.2 165.5L179.8 164.5M174.1 170.4L171.7 169.4M170.1 172.8L167.6 171.8M166 175.2L163.6 174.2M162 177.6L159.6 176.6M153.9 182.4L151.5 181.4M149.8 184.8L147.4 183.8M145.8 187.2L143.4 186.2M141.8 189.6L139.3 188.6M133.7 194.5L131.3 193.4M129.6 196.9L127.2 195.9M125.6 199.3L123.2 198.3M121.5 201.7L119.1 200.7M113.5 206.5L111 205.5M109.4 208.9L107 207.9M105.4 211.3L103 210.3M101.3 213.7L98.9 212.7"/><path class="iso-line" data-tone="mid" d="M218.6 143.9L214.2 142.1M198.4 155.9L194 154.1M178.1 168L173.8 166.1M157.9 180L153.6 178.2M137.7 192L133.4 190.2M117.5 204.1L113.2 202.3M97.3 216.1L92.9 214.3"/><g class="iso-solid"><path class="iso-fill" d="M78.2 231.9L78.6 231.4L88.3 225.6L89.1 225.4L90.1 225.3L90.9 225.5L143.5 247.5L144 247.9L144.1 248.4L144.1 249.5L143.7 250L134 255.7L133.2 256L132.2 256.1L131.3 255.9L78.8 233.8L78.3 233.4L78.2 232.9Z"/><path class="iso-shade" data-shade="0" d="M144.1 249.5L143.7 250L143.7 248.9L144.1 248.4ZM143.7 250L134 255.7L134 254.7L143.7 248.9ZM134 255.7L133.2 256L133.2 254.9L134 254.7Z"/><path class="iso-shade" data-shade="1" d="M133.2 256L132.2 256.1L132.2 255L133.2 254.9Z"/><path class="iso-shade" data-shade="2" d="M132.2 256.1L131.3 255.9L131.3 254.8L132.2 255Z"/><path class="iso-shade" data-shade="3" d="M131.3 255.9L78.8 233.8L78.8 232.7L131.3 254.8ZM78.8 233.8L78.3 233.4L78.3 232.3L78.8 232.7ZM78.3 233.4L78.2 232.9L78.2 231.9L78.3 232.3Z"/><path class="iso-top" d="M143.5 247.5L144 247.9L144.1 248.4L143.7 248.9L134 254.7L133.2 254.9L132.2 255L131.3 254.8L78.8 232.7L78.3 232.3L78.2 231.9L78.6 231.4L88.3 225.6L89.1 225.4L90.1 225.3L90.9 225.5Z"/><path class="iso-line iso-edge" data-tone="lo" d="M78.2 231.9L78.6 231.4L88.3 225.6L89.1 225.4L90.1 225.3L90.9 225.5L143.5 247.5L144 247.9L144.1 248.4M144.1 249.5L143.7 250L134 255.7L133.2 256L132.2 256.1L131.3 255.9L78.8 233.8L78.3 233.4L78.2 232.9M144.1 248.4L144.1 249.5M78.2 231.9L78.2 232.9"/></g><path class="iso-line" data-tone="faint" d="M141.8 248.3L132.5 253.8L80.5 232L89.8 226.5Z"/><path class="iso-line" data-tone="lo" data-free="" d="M92.1 229.5L125.8 243.6M89.5 231L130.4 248.2M86.8 232.6L110.9 242.7"/><g class="iso-dots" data-tone="mid"><circle cx="138.3" cy="248.4" r="0.45"/><circle cx="132.2" cy="252.1" r="0.45"/></g><path class="iso-halo" d="M412.4 252.3L412.4 251.4L412.8 250.5L413.5 249.6L414.6 248.9L453 226L454.3 225.3L455.9 224.8L457.6 224.5L459.4 224.3L461.2 224.3L463.1 224.5L464.8 224.9L466.3 225.4L557.8 263.8L559.1 264.5L560.1 265.2L560.8 266.1L561.1 267L561.1 277.9L561.1 278.8L560.7 279.7L560 280.6L559 281.4L520.6 304.2L519.3 304.9L517.7 305.4L516 305.7L514.2 305.9L512.3 305.9L510.5 305.7L508.8 305.3L507.3 304.8L415.7 266.4L414.5 265.8L413.4 265L412.8 264.1L412.4 263.2Z"/><g class="iso-solid"><path class="iso-fill" d="M418.7 256.1L418.7 255.8L418.8 255.5L419.1 255.2L419.4 255L457.8 232.1L458.2 231.9L458.8 231.7L459.3 231.6L459.9 231.5L460.6 231.5L461.2 231.6L461.7 231.7L462.2 231.9L553.8 270.3L554.2 270.5L554.5 270.8L554.8 271.1L554.9 271.4L554.9 278.2L554.9 278.5L554.8 278.8L554.5 279.1L554.2 279.3L515.8 302.2L515.3 302.4L514.8 302.6L514.2 302.7L513.6 302.8L513 302.8L512.4 302.7L511.8 302.6L511.3 302.4L419.8 264L419.4 263.8L419 263.5L418.8 263.2L418.7 262.9Z"/><path class="iso-shade" data-shade="0" d="M554.9 278.2L554.9 278.5L554.9 271.7L554.9 271.4ZM554.9 278.5L554.8 278.8L554.8 272L554.9 271.7ZM554.8 278.8L554.5 279.1L554.5 272.3L554.8 272ZM554.5 279.1L554.2 279.3L554.2 272.5L554.5 272.3ZM554.2 279.3L515.8 302.2L515.8 295.4L554.2 272.5ZM515.8 302.2L515.3 302.4L515.3 295.6L515.8 295.4ZM515.3 302.4L514.8 302.6L514.8 295.8L515.3 295.6Z"/><path class="iso-shade" data-shade="1" d="M514.8 302.6L514.2 302.7L514.2 295.9L514.8 295.8ZM514.2 302.7L513.6 302.8L513.6 296L514.2 295.9Z"/><path class="iso-shade" data-shade="2" d="M513.6 302.8L513 302.8L513 296L513.6 296ZM513 302.8L512.4 302.7L512.4 295.9L513 296ZM512.4 302.7L511.8 302.6L511.8 295.8L512.4 295.9Z"/><path class="iso-shade" data-shade="3" d="M511.8 302.6L511.3 302.4L511.3 295.6L511.8 295.8ZM511.3 302.4L419.8 264L419.8 257.2L511.3 295.6ZM419.8 264L419.4 263.8L419.4 257L419.8 257.2ZM419.4 263.8L419 263.5L419 256.7L419.4 257ZM419 263.5L418.8 263.2L418.8 256.4L419 256.7ZM418.8 263.2L418.7 262.9L418.7 256.1L418.8 256.4Z"/><path class="iso-top" d="M553.8 270.3L554.2 270.5L554.5 270.8L554.8 271.1L554.9 271.4L554.9 271.7L554.8 272L554.5 272.3L554.2 272.5L515.8 295.4L515.3 295.6L514.8 295.8L514.2 295.9L513.6 296L513 296L512.4 295.9L511.8 295.8L511.3 295.6L419.8 257.2L419.4 257L419 256.7L418.8 256.4L418.7 256.1L418.7 255.8L418.8 255.5L419.1 255.2L419.4 255L457.8 232.1L458.2 231.9L458.8 231.7L459.3 231.6L459.9 231.5L460.6 231.5L461.2 231.6L461.7 231.7L462.2 231.9Z"/><path class="iso-line iso-crease" data-tone="faint" d="M554.9 271.4L554.9 271.7L554.8 272L554.5 272.3L554.2 272.5L515.8 295.4L515.3 295.6L514.8 295.8L514.2 295.9L513.6 296L513 296L512.4 295.9L511.8 295.8L511.3 295.6L419.8 257.2L419.4 257L419 256.7L418.8 256.4L418.7 256.1"/><path class="iso-line iso-edge" data-tone="lo" d="M418.7 256.1L418.7 255.8L418.8 255.5L419.1 255.2L419.4 255L457.8 232.1L458.2 231.9L458.8 231.7L459.3 231.6L459.9 231.5L460.6 231.5L461.2 231.6L461.7 231.7L462.2 231.9L553.8 270.3L554.2 270.5L554.5 270.8L554.8 271.1L554.9 271.4M554.9 278.2L554.9 278.5L554.8 278.8L554.5 279.1L554.2 279.3L515.8 302.2L515.3 302.4L514.8 302.6L514.2 302.7L513.6 302.8L513 302.8L512.4 302.7L511.8 302.6L511.3 302.4L419.8 264L419.4 263.8L419 263.5L418.8 263.2L418.7 262.9M554.9 271.4L554.9 278.2M418.7 256.1L418.7 262.9"/></g><g class="iso-solid"><path class="iso-fill" d="M412.4 99.8L412.4 98.9L412.8 98L413.5 97.1L414.6 96.4L453 73.5L454.3 72.8L455.9 72.3L457.6 72L459.4 71.8L461.2 71.8L463.1 72L464.8 72.4L466.3 72.9L557.8 111.3L559.1 112L560.1 112.7L560.8 113.6L561.1 114.5L561.1 271.1L561.1 272L560.7 272.9L560 273.8L559 274.5L520.6 297.4L519.3 298.1L517.7 298.6L516 298.9L514.2 299.1L512.3 299.1L510.5 298.9L508.8 298.5L507.3 298L415.7 259.6L414.5 258.9L413.4 258.2L412.8 257.3L412.4 256.4Z"/><path class="iso-shade" data-shade="0" d="M561.1 271.1L561.1 272L561.1 115.4L561.1 114.5ZM561.1 272L560.7 272.9L560.7 116.3L561.1 115.4ZM560.7 272.9L560 273.8L560 117.2L560.7 116.3ZM560 273.8L559 274.5L559 118L560 117.2ZM559 274.5L520.6 297.4L520.6 140.8L559 118ZM520.6 297.4L519.3 298.1L519.3 141.5L520.6 140.8ZM519.3 298.1L517.7 298.6L517.7 142L519.3 141.5Z"/><path class="iso-shade" data-shade="1" d="M517.7 298.6L516 298.9L516 142.3L517.7 142ZM516 298.9L514.2 299.1L514.2 142.5L516 142.3Z"/><path class="iso-shade" data-shade="2" d="M514.2 299.1L512.3 299.1L512.3 142.5L514.2 142.5ZM512.3 299.1L510.5 298.9L510.5 142.3L512.3 142.5ZM510.5 298.9L508.8 298.5L508.8 141.9L510.5 142.3Z"/><path class="iso-shade" data-shade="3" d="M508.8 298.5L507.3 298L507.3 141.4L508.8 141.9ZM507.3 298L415.7 259.6L415.7 103L507.3 141.4ZM415.7 259.6L414.5 258.9L414.5 102.4L415.7 103ZM414.5 258.9L413.4 258.2L413.4 101.6L414.5 102.4ZM413.4 258.2L412.8 257.3L412.8 100.7L413.4 101.6ZM412.8 257.3L412.4 256.4L412.4 99.8L412.8 100.7Z"/><path class="iso-top" d="M557.8 111.3L559.1 112L560.1 112.7L560.8 113.6L561.1 114.5L561.1 115.4L560.7 116.3L560 117.2L559 118L520.6 140.8L519.3 141.5L517.7 142L516 142.3L514.2 142.5L512.3 142.5L510.5 142.3L508.8 141.9L507.3 141.4L415.7 103L414.5 102.4L413.4 101.6L412.8 100.7L412.4 99.8L412.4 98.9L412.8 98L413.5 97.1L414.6 96.4L453 73.5L454.3 72.8L455.9 72.3L457.6 72L459.4 71.8L461.2 71.8L463.1 72L464.8 72.4L466.3 72.9Z"/><path class="iso-line iso-crease" data-tone="faint" d="M561.1 114.5L561.1 115.4L560.7 116.3L560 117.2L559 118L520.6 140.8L519.3 141.5L517.7 142L516 142.3L514.2 142.5L512.3 142.5L510.5 142.3L508.8 141.9L507.3 141.4L415.7 103L414.5 102.4L413.4 101.6L412.8 100.7L412.4 99.8"/><path class="iso-line iso-bevel" data-tone="faint" d="M561.1 114.5L558.6 115.3L558.3 116L557.8 116.6L557 117.2L518.7 140L517.7 140.5L516.5 140.9L515.3 141.1L514 141.3L512.6 141.2L511.3 141.1L510 140.8L508.8 140.4L417.5 102.1L416.4 101.6L415.7 101L415.2 100.4L412.4 99.8"/><path class="iso-line" data-tone="faint" d="M561.1 250.7L561.1 251.6L560.7 252.5L560 253.4L559 254.1L520.6 277L519.3 277.6L517.7 278.2L516 278.5L514.2 278.7L512.3 278.7L510.5 278.5L508.8 278.1L507.3 277.6L415.7 239.2L414.5 238.5L413.4 237.7L412.8 236.9L412.4 236"/><path class="iso-line iso-edge" data-tone="mid" d="M412.4 99.8L412.4 98.9L412.8 98L413.5 97.1L414.6 96.4L453 73.5L454.3 72.8L455.9 72.3L457.6 72L459.4 71.8L461.2 71.8L463.1 72L464.8 72.4L466.3 72.9L557.8 111.3L559.1 112L560.1 112.7L560.8 113.6L561.1 114.5M561.1 271.1L561.1 272L560.7 272.9L560 273.8L559 274.5L520.6 297.4L519.3 298.1L517.7 298.6L516 298.9L514.2 299.1L512.3 299.1L510.5 298.9L508.8 298.5L507.3 298L415.7 259.6L414.5 258.9L413.4 258.2L412.8 257.3L412.4 256.4M561.1 114.5L561.1 271.1M412.4 99.8L412.4 256.4"/></g><path class="iso-line" data-tone="lo" d="M529.3 107.5L530.3 108.1L531.2 108.7L531.7 109.4L532 110.2L532 111L531.7 111.7L531.1 112.4L530.2 113.1L530.2 113.1L529.1 113.6L527.8 114L526.4 114.3L524.9 114.5L523.3 114.5L521.8 114.3L520.4 114L519.1 113.6L468.6 92.3L467.5 91.8L466.6 91.1L466.1 90.4L465.8 89.7L465.8 88.9L466.1 88.1L466.7 87.4L467.6 86.8L467.6 86.8L468.7 86.3L470 85.8L471.4 85.6L472.9 85.4L474.5 85.4L476 85.6L477.4 85.9L478.7 86.3Z"/><path class="iso-line" data-tone="faint" d="M527.2 108.7L527.9 109.1L528.4 109.5L528.7 109.9L528.9 110.3L528.9 110.8L528.7 111.3L528.3 111.7L527.8 112.1L527.8 112.1L527.2 112.4L526.4 112.6L525.5 112.8L524.6 112.9L523.7 112.9L522.8 112.8L521.9 112.6L521.2 112.4L470.6 91.1L469.9 90.8L469.4 90.4L469.1 90L468.9 89.5L468.9 89.1L469.1 88.6L469.5 88.2L470 87.8L470 87.8L470.7 87.5L471.4 87.2L472.3 87.1L473.2 87L474.1 87L475 87.1L475.9 87.3L476.6 87.5Z"/><path class="iso-line" data-tone="faint" d="M523.1 121.4L523.4 121.5L523.5 121.7L523.4 122L523.2 122.1L523.2 122.1L522.9 122.3L522.5 122.3L522 122.3L521.7 122.2L451.1 92.6L450.8 92.4L450.7 92.2L450.7 92L451 91.8L451 91.8L451.3 91.7L451.7 91.6L452.1 91.7L452.5 91.8ZM519.6 123.4L519.9 123.6L520 123.8L520 124L519.8 124.2L519.8 124.2L519.4 124.3L519 124.4L518.6 124.4L518.2 124.3L447.7 94.6L447.4 94.5L447.3 94.3L447.3 94.1L447.5 93.9L447.5 93.9L447.8 93.7L448.3 93.7L448.7 93.7L449.1 93.8ZM516.2 125.5L516.5 125.6L516.6 125.8L516.6 126L516.3 126.2L516.3 126.2L516 126.4L515.6 126.4L515.2 126.4L514.8 126.3L444.2 96.7L443.9 96.5L443.8 96.3L443.9 96.1L444.1 95.9L444.1 95.9L444.4 95.8L444.8 95.7L445.3 95.7L445.6 95.8ZM512.8 127.5L513 127.7L513.2 127.9L513.1 128.1L512.9 128.3L512.9 128.3L512.6 128.4L512.2 128.5L511.7 128.5L511.4 128.4L440.8 98.7L440.5 98.6L440.4 98.4L440.4 98.2L440.6 98L440.6 98L441 97.8L441.4 97.8L441.8 97.8L442.2 97.9ZM509.3 129.6L509.6 129.7L509.7 129.9L509.7 130.1L509.5 130.3L509.5 130.3L509.1 130.5L508.7 130.5L508.3 130.5L507.9 130.4L437.3 100.8L437.1 100.6L437 100.4L437 100.2L437.2 100L437.2 100L437.5 99.9L438 99.8L438.4 99.8L438.8 99.9ZM505.9 131.6L506.2 131.8L506.3 132L506.2 132.2L506 132.4L506 132.4L505.7 132.5L505.3 132.6L504.9 132.6L504.5 132.4L433.9 102.8L433.6 102.7L433.5 102.5L433.6 102.2L433.8 102.1L433.8 102.1L434.1 101.9L434.5 101.9L434.9 101.9L435.3 102Z"/><path class="iso-line" data-tone="faint" d="M554.9 174.8L554.6 174.9L554.4 174.9L554.2 174.6L554.1 174.2L554.1 141L554.2 140.5L554.4 140.1L554.6 139.7L554.9 139.4L554.9 139.4L555.2 139.3L555.5 139.4L555.7 139.7L555.7 140L555.7 173.3L555.7 173.7L555.5 174.2L555.2 174.6L554.9 174.8ZM551.7 176.8L551.4 176.9L551.1 176.8L551 176.5L550.9 176.1L550.9 142.9L551 142.5L551.1 142L551.4 141.6L551.7 141.4L551.7 141.4L552 141.3L552.3 141.3L552.4 141.6L552.5 142L552.5 175.2L552.4 175.6L552.3 176.1L552 176.5L551.7 176.8ZM548.5 178.7L548.2 178.8L547.9 178.7L547.7 178.5L547.7 178.1L547.7 144.9L547.7 144.4L547.9 143.9L548.2 143.5L548.5 143.3L548.5 143.3L548.8 143.2L549 143.3L549.2 143.5L549.3 143.9L549.3 177.1L549.2 177.6L549 178L548.8 178.4L548.5 178.7ZM545.2 180.6L544.9 180.7L544.7 180.6L544.5 180.4L544.4 180L544.4 146.8L544.5 146.3L544.7 145.9L544.9 145.5L545.2 145.2L545.2 145.2L545.5 145.1L545.8 145.2L546 145.4L546 145.8L546 179L546 179.5L545.8 180L545.5 180.3L545.2 180.6ZM542 182.5L541.7 182.6L541.4 182.6L541.3 182.3L541.2 181.9L541.2 148.7L541.3 148.3L541.4 147.8L541.7 147.4L542 147.1L542 147.1L542.3 147L542.6 147.1L542.7 147.4L542.8 147.7L542.8 181L542.7 181.4L542.6 181.9L542.3 182.3L542 182.5ZM538.8 184.5L538.5 184.6L538.2 184.5L538 184.2L538 183.9L538 150.6L538 150.2L538.2 149.7L538.5 149.3L538.8 149.1L538.8 149.1L539.1 149L539.3 149L539.5 149.3L539.6 149.7L539.6 182.9L539.5 183.3L539.3 183.8L539.1 184.2L538.8 184.5ZM535.5 186.4L535.2 186.5L535 186.4L534.8 186.2L534.7 185.8L534.7 152.6L534.8 152.1L535 151.6L535.2 151.3L535.5 151L535.5 151L535.8 150.9L536.1 151L536.3 151.2L536.3 151.6L536.3 184.8L536.3 185.3L536.1 185.7L535.8 186.1L535.5 186.4ZM532.3 188.3L532 188.4L531.7 188.3L531.6 188.1L531.5 187.7L531.5 154.5L531.6 154L531.7 153.6L532 153.2L532.3 152.9L532.3 152.9L532.6 152.8L532.9 152.9L533 153.1L533.1 153.5L533.1 186.7L533 187.2L532.9 187.7L532.6 188.1L532.3 188.3ZM529.1 190.2L528.8 190.3L528.5 190.3L528.3 190L528.3 189.6L528.3 156.4L528.3 156L528.5 155.5L528.8 155.1L529.1 154.8L529.1 154.8L529.4 154.7L529.6 154.8L529.8 155.1L529.9 155.5L529.9 188.7L529.8 189.1L529.6 189.6L529.4 190L529.1 190.2Z"/><g transform="matrix(1.204 0.505 0 1.362 348.298 238.114)"><path class="iso-line" data-tone="faint" d="M130 -9L131 -9.1L132 -9.5L132.8 -10.2L133.5 -11L133.9 -12L134 -13L134 -112L133.9 -113L133.5 -114L132.8 -114.8L132 -115.5L131 -115.9L130 -116L58 -116L57 -115.9L56 -115.5L55.2 -114.8L54.5 -114L54.1 -113L54 -112L54 -13L54.1 -12L54.5 -11L55.2 -10.2L56 -9.5L57 -9.1L58 -9Z"/></g><clipPath id="dt-clip-1"><path transform="matrix(1.204 0.505 0 1.362 348.298 238.114)" d="M126 -40L127 -40.1L128 -40.5L128.8 -41.2L129.5 -42L129.9 -43L130 -44L130 -106L129.9 -107L129.5 -108L128.8 -108.8L128 -109.5L127 -109.9L126 -110L62 -110L61 -109.9L60 -109.5L59.2 -108.8L58.5 -108L58.1 -107L58 -106L58 -44L58.1 -43L58.5 -42L59.2 -41.2L60 -40.5L61 -40.1L62 -40Z"/></clipPath><g clip-path="url(#dt-clip-1)"><path class="iso-top" d="M500.1 247.3L501.3 247.7L502.9 246.7L501.7 246.4ZM501.3 247.7L502.5 247.6L504.1 246.6L502.9 246.7ZM502.5 247.6L503.5 247.2L505.1 246.2L504.1 246.6ZM503.5 247.2L504.2 246.3L505.8 245.4L505.1 246.2ZM504.2 246.3L504.7 245.2L506.3 244.3L505.8 245.4ZM504.7 245.2L504.9 243.9L506.5 242.9L506.3 244.3ZM419.6 212L420.6 213.2L422.2 212.3L421.2 211ZM420.6 213.2L421.7 214.3L423.3 213.3L422.2 212.3ZM421.7 214.3L423 215L424.6 214L423.3 213.3ZM423 215L500.1 247.3L501.7 246.4L424.6 214Z"/><path class="iso-shade" data-shade="0" d="M419.6 119.8L418.8 120.6L420.4 119.7L421.2 118.9ZM418.8 120.6L418.3 121.7L419.9 120.8L420.4 119.7ZM418.3 121.7L418.2 123.1L419.8 122.1L419.9 120.8ZM418.2 123.1L418.2 207.5L419.8 206.5L419.8 122.1ZM418.2 207.5L418.3 209L419.9 208L419.8 206.5ZM418.3 209L418.8 210.5L420.4 209.5L419.9 208ZM418.8 210.5L419.6 212L421.2 211L420.4 209.5Z"/><path class="iso-shade" data-shade="1" d="M423 119.7L421.7 119.3L423.3 118.4L424.6 118.7ZM421.7 119.3L420.6 119.4L422.2 118.4L423.3 118.4ZM420.6 119.4L419.6 119.8L421.2 118.9L422.2 118.4Z"/><g transform="matrix(1.204 0.505 0 1.362 349.915 237.15)"><path class="dt-bezel" d="M126 -40L127 -40.1L128 -40.5L128.8 -41.2L129.5 -42L129.9 -43L130 -44L130 -106L129.9 -107L129.5 -108L128.8 -108.8L128 -109.5L127 -109.9L126 -110L62 -110L61 -109.9L60 -109.5L59.2 -108.8L58.5 -108L58.1 -107L58 -106L58 -44L58.1 -43L58.5 -42L59.2 -41.2L60 -40.5L61 -40.1L62 -40Z"/><path class="iso-line" data-tone="faint" d="M126 -40L127 -40.1L128 -40.5L128.8 -41.2L129.5 -42L129.9 -43L130 -44L130 -106L129.9 -107L129.5 -108L128.8 -108.8L128 -109.5L127 -109.9L126 -110L62 -110L61 -109.9L60 -109.5L59.2 -108.8L58.5 -108L58.1 -107L58 -106L58 -44L58.1 -43L58.5 -42L59.2 -41.2L60 -40.5L61 -40.1L62 -40Z"/></g><clipPath id="dt-clip-0"><path transform="matrix(1.204 0.505 0 1.362 349.915 237.15)" d="M123 -44L123.8 -44.1L124.5 -44.4L125.1 -44.9L125.6 -45.5L125.9 -46.2L126 -47L126 -103L125.9 -103.8L125.6 -104.5L125.1 -105.1L124.5 -105.6L123.8 -105.9L123 -106L65 -106L64.2 -105.9L63.5 -105.6L62.9 -105.1L62.4 -104.5L62.1 -103.8L62 -103L62 -47L62.1 -46.2L62.4 -45.5L62.9 -44.9L63.5 -44.4L64.2 -44.1L65 -44Z"/></clipPath><g clip-path="url(#dt-clip-0)"><path class="iso-top" d="M498.1 239.4L499 239.6L502 237.8L501.1 237.6ZM499 239.6L499.9 239.6L502.9 237.8L502 237.8ZM499.9 239.6L500.6 239.3L503.6 237.5L502.9 237.8ZM500.6 239.3L501.2 238.7L504.2 236.9L503.6 237.5ZM501.2 238.7L501.6 237.8L504.6 236L504.2 236.9ZM501.6 237.8L501.7 236.8L504.7 235L504.6 236ZM425.6 207.8L426.4 208.8L429.4 207L428.7 206ZM426.4 208.8L427.3 209.6L430.3 207.7L429.4 207ZM427.3 209.6L428.2 210.1L431.2 208.3L430.3 207.7ZM428.2 210.1L498.1 239.4L501.1 237.6L431.2 208.3Z"/><path class="iso-shade" data-shade="0" d="M425.6 125.8L425.1 126.4L428.1 124.6L428.7 124ZM425.1 126.4L424.7 127.2L427.7 125.4L428.1 124.6ZM424.7 127.2L424.6 128.2L427.6 126.4L427.7 125.4ZM424.6 128.2L424.6 204.5L427.6 202.7L427.6 126.4ZM424.6 204.5L424.7 205.6L427.7 203.8L427.6 202.7ZM424.7 205.6L425.1 206.7L428.1 204.9L427.7 203.8ZM425.1 206.7L425.6 207.8L428.7 206L428.1 204.9Z"/><path class="iso-shade" data-shade="1" d="M428.2 125.7L427.3 125.4L430.3 123.6L431.2 123.9ZM427.3 125.4L426.4 125.5L429.4 123.6L430.3 123.6ZM426.4 125.5L425.6 125.8L428.7 124L429.4 123.6Z"/><g transform="matrix(1.204 0.505 0 1.362 352.947 235.344)"><path class="dt-glass" d="M123 -44L123.8 -44.1L124.5 -44.4L125.1 -44.9L125.6 -45.5L125.9 -46.2L126 -47L126 -103L125.9 -103.8L125.6 -104.5L125.1 -105.1L124.5 -105.6L123.8 -105.9L123 -106L65 -106L64.2 -105.9L63.5 -105.6L62.9 -105.1L62.4 -104.5L62.1 -103.8L62 -103L62 -47L62.1 -46.2L62.4 -45.5L62.9 -44.9L63.5 -44.4L64.2 -44.1L65 -44Z"/><path class="dt-scan" d="M62 -45.2H126M62 -46.8H126M62 -48.4H126M62 -50.0H126M62 -51.6H126M62 -53.2H126M62 -54.8H126M62 -56.4H126M62 -58.0H126M62 -59.6H126M62 -61.2H126M62 -62.8H126M62 -64.4H126M62 -66.0H126M62 -67.6H126M62 -69.2H126M62 -70.8H126M62 -72.4H126M62 -74.0H126M62 -75.6H126M62 -77.2H126M62 -78.8H126M62 -80.4H126M62 -82.0H126M62 -83.6H126M62 -85.2H126M62 -86.8H126M62 -88.4H126M62 -90.0H126M62 -91.6H126M62 -93.2H126M62 -94.8H126M62 -96.4H126M62 -98.0H126M62 -99.6H126M62 -101.2H126M62 -102.8H126M62 -104.4H126M62 -106.0H126"/><path class="dt-grid" d="M70 -44V-106M78 -44V-106M86 -44V-106M94 -44V-106M102 -44V-106M110 -44V-106M118 -44V-106"/><rect class="dt-work" x="68.4" y="-100" width="51.2" height="44.800000000000004" rx="1"/><path class="dt-plan" d="M108.4 -95.2L109.4 -95.1L110.4 -94.9L111.3 -94.5L112.2 -94L112.9 -93.3L113.6 -92.6L114.1 -91.7L114.5 -90.8L114.7 -89.8L114.8 -88.8L114.8 -66.4L114.7 -65.4L114.5 -64.4L114.1 -63.5L113.6 -62.6L112.9 -61.9L112.2 -61.2L111.3 -60.7L110.4 -60.3L109.4 -60.1L108.4 -60L79.6 -60L78.6 -60.1L77.6 -60.3L76.7 -60.7L75.8 -61.2L75.1 -61.9L74.4 -62.6L73.9 -63.5L73.5 -64.4L73.3 -65.4L73.2 -66.4L73.2 -88.8L73.3 -89.8L73.5 -90.8L73.9 -91.7L74.4 -92.6L75.1 -93.3L75.8 -94L76.7 -94.5L77.6 -94.9L78.6 -95.1L79.6 -95.2L94 -95.2L94 -85.6L94 -85.6L95.8 -85.4L97.5 -84.8L99 -83.9L100.3 -82.6L101.2 -81.1L101.8 -79.4L102 -77.6L101.8 -75.8L101.2 -74.1L100.3 -72.6L99 -71.3L97.5 -70.4L95.8 -69.8L94 -69.6L92.2 -69.8L90.5 -70.4L89 -71.3L87.7 -72.6L86.8 -74.1L86.2 -75.8L86 -77.6L86.2 -79.4L86.8 -81.1L87.7 -82.6L89 -83.9L90.5 -84.8L92.2 -85.4L94 -85.6L94 -85.6L94 -95.2L108.4 -95.2Z"/><path class="dt-trace" data-part="trace" d=""/><path class="dt-beam" data-part="twin-beam" d="M62 -76.8H126"/><path class="dt-cross" data-part="twin-x" d="M94 -44V-106"/><circle class="dt-ring" data-part="twin-ring" cx="94" cy="-76.8" r="3.2"/><circle class="dt-dot" data-part="twin-dot" cx="94" cy="-76.8" r="1.5"/><text class="dt-scr-text" x="65" y="-47.2" font-size="3.2" data-part="scr-text">SYNC · 20 Hz</text><path class="iso-line" data-tone="faint" d="M123 -44L123.8 -44.1L124.5 -44.4L125.1 -44.9L125.6 -45.5L125.9 -46.2L126 -47L126 -103L125.9 -103.8L125.6 -104.5L125.1 -105.1L124.5 -105.6L123.8 -105.9L123 -106L65 -106L64.2 -105.9L63.5 -105.6L62.9 -105.1L62.4 -104.5L62.1 -103.8L62 -103L62 -47L62.1 -46.2L62.4 -45.5L62.9 -44.9L63.5 -44.4L64.2 -44.1L65 -44Z"/></g></g><g transform="matrix(1.204 0.505 0 1.362 349.915 237.15)"><path class="iso-line" data-tone="lo" d="M123 -44L123.8 -44.1L124.5 -44.4L125.1 -44.9L125.6 -45.5L125.9 -46.2L126 -47L126 -103L125.9 -103.8L125.6 -104.5L125.1 -105.1L124.5 -105.6L123.8 -105.9L123 -106L65 -106L64.2 -105.9L63.5 -105.6L62.9 -105.1L62.4 -104.5L62.1 -103.8L62 -103L62 -47L62.1 -46.2L62.4 -45.5L62.9 -44.9L63.5 -44.4L64.2 -44.1L65 -44Z"/></g></g><g transform="matrix(1.204 0.505 0 1.362 348.298 238.114)"><path class="iso-line" data-tone="lo" d="M126 -40L127 -40.1L128 -40.5L128.8 -41.2L129.5 -42L129.9 -43L130 -44L130 -106L129.9 -107L129.5 -108L128.8 -108.8L128 -109.5L127 -109.9L126 -110L62 -110L61 -109.9L60 -109.5L59.2 -108.8L58.5 -108L58.1 -107L58 -106L58 -44L58.1 -43L58.5 -42L59.2 -41.2L60 -40.5L61 -40.1L62 -40Z"/></g><g data-part="sync-led"><g class="iso-dots" data-tone="hi"><circle cx="423" cy="239.5" r="0.85"/></g></g><g class="iso-solid"><path class="iso-fill" d="M477.4 260.8L477.7 260.4L478.4 260.2L479.2 260.4L486 263.2L486.4 263.6L486.4 271.7L486.1 272.1L485.4 272.3L484.6 272.2L477.8 269.4L477.4 269Z"/><path class="iso-shade" data-shade="0" d="M486.4 271.7L486.1 272.1L486.1 264L486.4 263.6Z"/><path class="iso-shade" data-shade="1" d="M486.1 272.1L485.4 272.3L485.4 264.2L486.1 264Z"/><path class="iso-shade" data-shade="2" d="M485.4 272.3L484.6 272.2L484.6 264L485.4 264.2Z"/><path class="iso-shade" data-shade="3" d="M484.6 272.2L477.8 269.4L477.8 261.2L484.6 264ZM477.8 269.4L477.4 269L477.4 260.8L477.8 261.2Z"/><path class="iso-top" d="M486 263.2L486.4 263.6L486.1 264L486.1 264L485.4 264.2L484.6 264L477.8 261.2L477.4 260.8L477.7 260.4L477.7 260.4L478.4 260.2L479.2 260.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M486.4 263.6L486.1 264M486.1 264L485.4 264.2L484.6 264L477.8 261.2L477.4 260.8"/><path class="iso-line iso-bevel" data-tone="faint" d="M486.4 263.6L486.1 264M486.1 264L485.3 263.9L484.8 263.8L478.2 261.1L477.4 260.8"/><path class="iso-line iso-edge" data-tone="mid" d="M486.1 264L486.1 264M477.4 260.8L477.7 260.4L477.7 260.4L478.4 260.2L479.2 260.4L486 263.2L486.4 263.6M486.4 271.7L486.1 272.1M486.1 272.1L485.4 272.3L484.6 272.2L477.8 269.4L477.4 269M486.4 263.6L486.4 271.7M486.1 264L486.1 272.1M486.1 264L486.1 272.1M477.4 260.8L477.4 269"/></g><g class="iso-solid"><path class="iso-fill" d="M489.5 265.9L489.7 265.5L490.5 265.3L491.3 265.4L498 268.2L498.4 268.6L498.4 276.8L498.1 277.2L497.4 277.4L496.6 277.3L489.8 274.4L489.5 274.1Z"/><path class="iso-shade" data-shade="0" d="M498.4 276.8L498.1 277.2L498.1 269L498.4 268.6Z"/><path class="iso-shade" data-shade="1" d="M498.1 277.2L497.4 277.4L497.4 269.2L498.1 269Z"/><path class="iso-shade" data-shade="2" d="M497.4 277.4L496.6 277.3L496.6 269.1L497.4 269.2Z"/><path class="iso-shade" data-shade="3" d="M496.6 277.3L489.8 274.4L489.8 266.3L496.6 269.1ZM489.8 274.4L489.5 274.1L489.5 265.9L489.8 266.3Z"/><path class="iso-top" d="M498 268.2L498.4 268.6L498.1 269L498.1 269L497.4 269.2L496.6 269.1L489.8 266.3L489.5 265.9L489.7 265.5L489.7 265.5L490.5 265.3L491.3 265.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M498.4 268.6L498.1 269M498.1 269L497.4 269.2L496.6 269.1L489.8 266.3L489.5 265.9"/><path class="iso-line iso-bevel" data-tone="faint" d="M498.4 268.6L498.1 269M498.1 269L497.4 269L496.8 268.9L490.2 266.1L489.5 265.9"/><path class="iso-line iso-edge" data-tone="mid" d="M498.1 269L498.1 269M489.5 265.9L489.7 265.5L489.7 265.5L490.5 265.3L491.3 265.4L498 268.2L498.4 268.6M498.4 276.8L498.1 277.2M498.1 277.2L497.4 277.4L496.6 277.3L489.8 274.4L489.5 274.1M498.4 268.6L498.4 276.8M498.1 269L498.1 277.2M498.1 269L498.1 277.2M489.5 265.9L489.5 274.1"/></g><g transform="matrix(1.204 0.505 0 1.362 348.298 238.114)"><path class="iso-line" data-tone="lo" d="M70.7 -16L71 -16.1L71.2 -16.2L71.3 -16.4L71.4 -16.7L71.4 -27.3L71.3 -27.6L71.2 -27.8L71 -27.9L70.7 -28L70.7 -28L70.4 -27.9L70.2 -27.8L70.1 -27.6L70 -27.3L70 -16.7L70.1 -16.4L70.2 -16.2L70.4 -16.1L70.7 -16ZM73.7 -16L74 -16.1L74.2 -16.2L74.3 -16.4L74.4 -16.7L74.4 -27.3L74.3 -27.6L74.2 -27.8L74 -27.9L73.7 -28L73.7 -28L73.4 -27.9L73.2 -27.8L73.1 -27.6L73 -27.3L73 -16.7L73.1 -16.4L73.2 -16.2L73.4 -16.1L73.7 -16ZM76.7 -16L77 -16.1L77.2 -16.2L77.3 -16.4L77.4 -16.7L77.4 -27.3L77.3 -27.6L77.2 -27.8L77 -27.9L76.7 -28L76.7 -28L76.4 -27.9L76.2 -27.8L76.1 -27.6L76 -27.3L76 -16.7L76.1 -16.4L76.2 -16.2L76.4 -16.1L76.7 -16ZM79.7 -16L80 -16.1L80.2 -16.2L80.3 -16.4L80.4 -16.7L80.4 -27.3L80.3 -27.6L80.2 -27.8L80 -27.9L79.7 -28L79.7 -28L79.4 -27.9L79.2 -27.8L79.1 -27.6L79 -27.3L79 -16.7L79.1 -16.4L79.2 -16.2L79.4 -16.1L79.7 -16ZM82.7 -16L83 -16.1L83.2 -16.2L83.3 -16.4L83.4 -16.7L83.4 -27.3L83.3 -27.6L83.2 -27.8L83 -27.9L82.7 -28L82.7 -28L82.4 -27.9L82.2 -27.8L82.1 -27.6L82 -27.3L82 -16.7L82.1 -16.4L82.2 -16.2L82.4 -16.1L82.7 -16ZM85.7 -16L86 -16.1L86.2 -16.2L86.3 -16.4L86.4 -16.7L86.4 -27.3L86.3 -27.6L86.2 -27.8L86 -27.9L85.7 -28L85.7 -28L85.4 -27.9L85.2 -27.8L85.1 -27.6L85 -27.3L85 -16.7L85.1 -16.4L85.2 -16.2L85.4 -16.1L85.7 -16ZM88.7 -16L89 -16.1L89.2 -16.2L89.3 -16.4L89.4 -16.7L89.4 -27.3L89.3 -27.6L89.2 -27.8L89 -27.9L88.7 -28L88.7 -28L88.4 -27.9L88.2 -27.8L88.1 -27.6L88 -27.3L88 -16.7L88.1 -16.4L88.2 -16.2L88.4 -16.1L88.7 -16Z"/></g><g transform="matrix(1.204 0.505 0 1.362 348.298 238.114)"><text x="94" y="-25" class="iso-face-text" data-tone="lo" transform="" font-size="3.4" text-anchor="start">TWIN</text></g><g class="iso-solid"><path class="iso-fill" d="M530.7 270.6L531 270.3L541.5 264L542.1 263.8L542.7 263.8L543.3 264L543.7 264.2L543.7 264.5L543.7 278.2L543.4 278.5L532.9 284.7L532.4 284.9L531.8 284.9L531.2 284.8L530.8 284.5L530.7 284.2Z"/><path class="iso-shade" data-shade="0" d="M543.7 278.2L543.4 278.5L543.4 264.8L543.7 264.5ZM543.4 278.5L532.9 284.7L532.9 271.1L543.4 264.8ZM532.9 284.7L532.4 284.9L532.4 271.3L532.9 271.1Z"/><path class="iso-shade" data-shade="1" d="M532.4 284.9L531.8 284.9L531.8 271.3L532.4 271.3Z"/><path class="iso-shade" data-shade="2" d="M531.8 284.9L531.2 284.8L531.2 271.2L531.8 271.3Z"/><path class="iso-shade" data-shade="3" d="M531.2 284.8L530.8 284.5L530.8 270.9L531.2 271.2ZM530.8 284.5L530.7 284.2L530.7 270.6L530.8 270.9Z"/><path class="iso-top" d="M543.3 264L543.7 264.2L543.7 264.5L543.4 264.8L532.9 271.1L532.4 271.3L531.8 271.3L531.2 271.2L531.2 271.2L530.8 270.9L530.7 270.6L531 270.3L541.5 264L542.1 263.8L542.7 263.8L543.3 264Z"/><path class="iso-line iso-crease" data-tone="faint" d="M543.7 264.5L543.4 264.8L532.9 271.1L532.4 271.3L531.8 271.3L531.2 271.2M531.2 271.2L530.8 270.9L530.7 270.6"/><path class="iso-line iso-edge" data-tone="lo" d="M531.2 271.2L531.2 271.2M530.7 270.6L531 270.3L541.5 264L542.1 263.8L542.7 263.8L543.3 264L543.3 264L543.7 264.2L543.7 264.5M543.7 278.2L543.4 278.5L532.9 284.7L532.4 284.9L531.8 284.9L531.2 284.8M531.2 284.8L530.8 284.5L530.7 284.2M543.7 264.5L543.7 278.2M531.2 271.2L531.2 284.8M531.2 271.2L531.2 284.8M530.7 270.6L530.7 284.2"/></g><g class="iso-solid"><path class="iso-fill" d="M534.8 272.2L535.2 271.8L541.2 268.2L541.9 268L542.7 267.9L543.4 268.1L546.3 269.3L546.8 269.7L546.9 270.1L546.9 279.6L546.5 280L540.5 283.6L539.8 283.8L539 283.8L538.2 283.7L535.4 282.5L534.9 282.1L534.8 281.7Z"/><path class="iso-shade" data-shade="0" d="M546.9 279.6L546.5 280L546.5 270.4L546.9 270.1ZM546.5 280L540.5 283.6L540.5 274L546.5 270.4ZM540.5 283.6L539.8 283.8L539.8 274.3L540.5 274Z"/><path class="iso-shade" data-shade="1" d="M539.8 283.8L539 283.8L539 274.3L539.8 274.3Z"/><path class="iso-shade" data-shade="2" d="M539 283.8L538.2 283.7L538.2 274.1L539 274.3Z"/><path class="iso-shade" data-shade="3" d="M538.2 283.7L535.4 282.5L535.4 272.9L538.2 274.1ZM535.4 282.5L534.9 282.1L534.9 272.6L535.4 272.9ZM534.9 282.1L534.8 281.7L534.8 272.2L534.9 272.6Z"/><path class="iso-top" d="M546.3 269.3L546.8 269.7L546.9 270.1L546.5 270.4L540.5 274L539.8 274.3L539 274.3L538.2 274.1L535.4 272.9L534.9 272.6L534.8 272.2L535.2 271.8L541.2 268.2L541.9 268L542.7 267.9L543.4 268.1Z"/><path class="iso-line iso-crease" data-tone="faint" d="M546.9 270.1L546.5 270.4L540.5 274L539.8 274.3L539 274.3L538.2 274.1L535.4 272.9L534.9 272.6L534.8 272.2"/><path class="iso-line iso-bevel" data-tone="faint" d="M546.9 270.1L546 270.3L540 273.8L539.6 274L539.1 274L538.6 273.9L535.8 272.7L535.5 272.5L534.8 272.2"/><path class="iso-line iso-edge" data-tone="mid" d="M534.8 272.2L535.2 271.8L541.2 268.2L541.9 268L542.7 267.9L543.4 268.1L546.3 269.3L546.8 269.7L546.9 270.1M546.9 279.6L546.5 280L540.5 283.6L539.8 283.8L539 283.8L538.2 283.7L535.4 282.5L534.9 282.1L534.8 281.7M546.9 270.1L546.9 279.6M534.8 272.2L534.8 281.7"/></g><g class="iso-dots" data-tone="mid"><circle cx="542.3" cy="262.4" r="0.4"/><circle cx="532.2" cy="268.4" r="0.4"/></g><g class="iso-solid"><path class="iso-fill" d="M99.8 222L100.2 221.7L231.6 143.4L232.2 143.1L233 143.1L233.8 143.3L243.4 147.3L243.9 147.7L244 148.1L244 149.7L243.6 150.1L112.2 228.4L111.6 228.6L110.7 228.6L110 228.4L100.4 224.4L99.9 224.1L99.8 223.7Z"/><path class="iso-shade" data-shade="0" d="M244 149.7L243.6 150.1L243.6 148.4L244 148.1ZM243.6 150.1L112.2 228.4L112.2 226.7L243.6 148.4ZM112.2 228.4L111.6 228.6L111.6 227L112.2 226.7Z"/><path class="iso-shade" data-shade="1" d="M111.6 228.6L110.7 228.6L110.7 227L111.6 227Z"/><path class="iso-shade" data-shade="2" d="M110.7 228.6L110 228.4L110 226.8L110.7 227Z"/><path class="iso-shade" data-shade="3" d="M110 228.4L100.4 224.4L100.4 222.8L110 226.8ZM100.4 224.4L99.9 224.1L99.9 222.4L100.4 222.8ZM99.9 224.1L99.8 223.7L99.8 222L99.9 222.4Z"/><path class="iso-top" d="M243.4 147.3L243.9 147.7L244 148.1L243.6 148.4L112.2 226.7L111.6 227L110.7 227L110 226.8L100.4 222.8L99.9 222.4L99.8 222L100.2 221.7L231.6 143.4L232.2 143.1L233 143.1L233.8 143.3Z"/><path class="iso-line iso-edge" data-tone="lo" d="M99.8 222L100.2 221.7L231.6 143.4L232.2 143.1L233 143.1L233.8 143.3L243.4 147.3L243.9 147.7L244 148.1M244 149.7L243.6 150.1L112.2 228.4L111.6 228.6L110.7 228.6L110 228.4L100.4 224.4L99.9 224.1L99.8 223.7M244 148.1L244 149.7M99.8 222L99.8 223.7"/></g><g class="iso-solid"><path class="iso-fill" d="M104.3 216.4L104.6 216L232 140.1L232.6 139.9L233.4 139.9L234.2 140L239 142.1L239.5 142.4L239.5 142.8L239.5 148.3L239.2 148.6L111.8 224.5L111.2 224.7L110.4 224.8L109.6 224.6L104.8 222.6L104.3 222.2L104.3 221.8Z"/><path class="iso-shade" data-shade="0" d="M239.5 148.3L239.2 148.6L239.2 143.2L239.5 142.8ZM239.2 148.6L111.8 224.5L111.8 219.1L239.2 143.2ZM111.8 224.5L111.2 224.7L111.2 219.3L111.8 219.1Z"/><path class="iso-shade" data-shade="1" d="M111.2 224.7L110.4 224.8L110.4 219.3L111.2 219.3Z"/><path class="iso-shade" data-shade="2" d="M110.4 224.8L109.6 224.6L109.6 219.2L110.4 219.3Z"/><path class="iso-shade" data-shade="3" d="M109.6 224.6L104.8 222.6L104.8 217.1L109.6 219.2ZM104.8 222.6L104.3 222.2L104.3 216.8L104.8 217.1ZM104.3 222.2L104.3 221.8L104.3 216.4L104.3 216.8Z"/><path class="iso-top" d="M239 142.1L239.5 142.4L239.5 142.8L239.2 143.2L111.8 219.1L111.2 219.3L110.4 219.3L109.6 219.2L104.8 217.1L104.3 216.8L104.3 216.4L104.6 216L232 140.1L232.6 139.9L233.4 139.9L234.2 140Z"/><path class="iso-line iso-crease" data-tone="faint" d="M239.5 142.8L239.2 143.2L111.8 219.1L111.2 219.3L110.4 219.3L109.6 219.2L104.8 217.1L104.3 216.8L104.3 216.4"/><path class="iso-line iso-bevel" data-tone="faint" d="M239.5 142.8L238.6 143L111.4 218.8L111 219L110.5 219L110 218.9L105.3 216.9L104.9 216.7L104.3 216.4"/><path class="iso-line iso-edge" data-tone="mid" d="M104.3 216.4L104.6 216L232 140.1L232.6 139.9L233.4 139.9L234.2 140L239 142.1L239.5 142.4L239.5 142.8M239.5 148.3L239.2 148.6L111.8 224.5L111.2 224.7L110.4 224.8L109.6 224.6L104.8 222.6L104.3 222.2L104.3 221.8M239.5 142.8L239.5 148.3M104.3 216.4L104.3 221.8"/></g><g class="iso-dots" data-tone="lo"><circle cx="230.5" cy="144.7" r="0.4"/><circle cx="218.4" cy="151.9" r="0.4"/><circle cx="206.3" cy="159.1" r="0.4"/><circle cx="194.1" cy="166.4" r="0.4"/><circle cx="182" cy="173.6" r="0.4"/><circle cx="169.9" cy="180.8" r="0.4"/><circle cx="157.7" cy="188" r="0.4"/><circle cx="145.6" cy="195.3" r="0.4"/><circle cx="133.5" cy="202.5" r="0.4"/><circle cx="121.4" cy="209.7" r="0.4"/><circle cx="109.2" cy="216.9" r="0.4"/></g><g class="iso-solid"><path class="iso-fill" d="M233.2 131.9L233.6 131.6L236.6 129.7L237.3 129.5L238.1 129.5L238.8 129.6L248.5 133.7L248.9 134L249 134.4L249 146.7L248.7 147.1L245.6 148.9L245 149.1L244.2 149.1L243.4 149L233.8 144.9L233.3 144.6L233.2 144.2Z"/><path class="iso-shade" data-shade="0" d="M249 146.7L248.7 147.1L248.7 134.8L249 134.4ZM248.7 147.1L245.6 148.9L245.6 136.6L248.7 134.8ZM245.6 148.9L245 149.1L245 136.8L245.6 136.6Z"/><path class="iso-shade" data-shade="1" d="M245 149.1L244.2 149.1L244.2 136.9L245 136.8Z"/><path class="iso-shade" data-shade="2" d="M244.2 149.1L243.4 149L243.4 136.7L244.2 136.9Z"/><path class="iso-shade" data-shade="3" d="M243.4 149L233.8 144.9L233.8 132.7L243.4 136.7ZM233.8 144.9L233.3 144.6L233.3 132.3L233.8 132.7ZM233.3 144.6L233.2 144.2L233.2 131.9L233.3 132.3Z"/><path class="iso-top" d="M248.5 133.7L248.9 134L249 134.4L248.7 134.8L245.6 136.6L245 136.8L244.2 136.9L243.4 136.7L233.8 132.7L233.3 132.3L233.2 131.9L233.6 131.6L236.6 129.7L237.3 129.5L238.1 129.5L238.8 129.6Z"/><path class="iso-line iso-crease" data-tone="faint" d="M249 134.4L248.7 134.8L245.6 136.6L245 136.8L244.2 136.9L243.4 136.7L233.8 132.7L233.3 132.3L233.2 131.9"/><path class="iso-line iso-bevel" data-tone="faint" d="M249 134.4L248.1 134.6L245.2 136.4L244.7 136.5L244.3 136.6L243.8 136.4L234.2 132.4L233.9 132.2L233.2 131.9"/><path class="iso-line iso-edge" data-tone="mid" d="M233.2 131.9L233.6 131.6L236.6 129.7L237.3 129.5L238.1 129.5L238.8 129.6L248.5 133.7L248.9 134L249 134.4M249 146.7L248.7 147.1L245.6 148.9L245 149.1L244.2 149.1L243.4 149L233.8 144.9L233.3 144.6L233.2 144.2M249 134.4L249 146.7M233.2 131.9L233.2 144.2"/></g><g class="iso-dots" data-tone="mid"><circle cx="238.2" cy="132" r="0.4"/><circle cx="244" cy="134.4" r="0.4"/></g><g class="iso-solid"><path class="iso-fill" d="M263.6 290.8L264 290.4L395.4 212.1L396 211.9L396.8 211.8L397.6 212L407.2 216L407.7 216.4L407.8 216.8L407.8 218.4L407.4 218.8L276 297.1L275.4 297.3L274.6 297.3L273.8 297.2L264.2 293.1L263.7 292.8L263.6 292.4Z"/><path class="iso-shade" data-shade="0" d="M407.8 218.4L407.4 218.8L407.4 217.2L407.8 216.8ZM407.4 218.8L276 297.1L276 295.4L407.4 217.2ZM276 297.1L275.4 297.3L275.4 295.7L276 295.4Z"/><path class="iso-shade" data-shade="1" d="M275.4 297.3L274.6 297.3L274.6 295.7L275.4 295.7Z"/><path class="iso-shade" data-shade="2" d="M274.6 297.3L273.8 297.2L273.8 295.5L274.6 295.7Z"/><path class="iso-shade" data-shade="3" d="M273.8 297.2L264.2 293.1L264.2 291.5L273.8 295.5ZM264.2 293.1L263.7 292.8L263.7 291.2L264.2 291.5ZM263.7 292.8L263.6 292.4L263.6 290.8L263.7 291.2Z"/><path class="iso-top" d="M407.2 216L407.7 216.4L407.8 216.8L407.4 217.2L276 295.4L275.4 295.7L274.6 295.7L273.8 295.5L264.2 291.5L263.7 291.2L263.6 290.8L264 290.4L395.4 212.1L396 211.9L396.8 211.8L397.6 212Z"/><path class="iso-line iso-edge" data-tone="lo" d="M263.6 290.8L264 290.4L395.4 212.1L396 211.9L396.8 211.8L397.6 212L407.2 216L407.7 216.4L407.8 216.8M407.8 218.4L407.4 218.8L276 297.1L275.4 297.3L274.6 297.3L273.8 297.2L264.2 293.1L263.7 292.8L263.6 292.4M407.8 216.8L407.8 218.4M263.6 290.8L263.6 292.4"/></g><g class="iso-solid"><path class="iso-fill" d="M268.1 285.1L268.4 284.7L395.8 208.9L396.4 208.6L397.2 208.6L398 208.8L402.8 210.8L403.3 211.1L403.3 211.5L403.3 217L403 217.3L275.6 293.2L275 293.5L274.2 293.5L273.4 293.3L268.6 291.3L268.1 291L268.1 290.6Z"/><path class="iso-shade" data-shade="0" d="M403.3 217L403 217.3L403 211.9L403.3 211.5ZM403 217.3L275.6 293.2L275.6 287.8L403 211.9ZM275.6 293.2L275 293.5L275 288L275.6 287.8Z"/><path class="iso-shade" data-shade="1" d="M275 293.5L274.2 293.5L274.2 288L275 288Z"/><path class="iso-shade" data-shade="2" d="M274.2 293.5L273.4 293.3L273.4 287.9L274.2 288Z"/><path class="iso-shade" data-shade="3" d="M273.4 293.3L268.6 291.3L268.6 285.9L273.4 287.9ZM268.6 291.3L268.1 291L268.1 285.5L268.6 285.9ZM268.1 291L268.1 290.6L268.1 285.1L268.1 285.5Z"/><path class="iso-top" d="M402.8 210.8L403.3 211.1L403.3 211.5L403 211.9L275.6 287.8L275 288L274.2 288L273.4 287.9L268.6 285.9L268.1 285.5L268.1 285.1L268.4 284.7L395.8 208.9L396.4 208.6L397.2 208.6L398 208.8Z"/><path class="iso-line iso-crease" data-tone="faint" d="M403.3 211.5L403 211.9L275.6 287.8L275 288L274.2 288L273.4 287.9L268.6 285.9L268.1 285.5L268.1 285.1"/><path class="iso-line iso-bevel" data-tone="faint" d="M403.3 211.5L402.5 211.7L275.2 287.5L274.8 287.7L274.3 287.7L273.8 287.6L269.1 285.6L268.7 285.4L268.1 285.1"/><path class="iso-line iso-edge" data-tone="mid" d="M268.1 285.1L268.4 284.7L395.8 208.9L396.4 208.6L397.2 208.6L398 208.8L402.8 210.8L403.3 211.1L403.3 211.5M403.3 217L403 217.3L275.6 293.2L275 293.5L274.2 293.5L273.4 293.3L268.6 291.3L268.1 291L268.1 290.6M403.3 211.5L403.3 217M268.1 285.1L268.1 290.6"/></g><g class="iso-dots" data-tone="lo"><circle cx="394.3" cy="213.4" r="0.4"/><circle cx="382.2" cy="220.6" r="0.4"/><circle cx="370.1" cy="227.8" r="0.4"/><circle cx="357.9" cy="235.1" r="0.4"/><circle cx="345.8" cy="242.3" r="0.4"/><circle cx="333.7" cy="249.5" r="0.4"/><circle cx="321.6" cy="256.8" r="0.4"/><circle cx="309.4" cy="264" r="0.4"/><circle cx="297.3" cy="271.2" r="0.4"/><circle cx="285.2" cy="278.4" r="0.4"/><circle cx="273" cy="285.7" r="0.4"/></g><g class="iso-solid"><path class="iso-fill" d="M397 200.6L397.4 200.3L400.4 198.5L401.1 198.2L401.9 198.2L402.6 198.4L412.3 202.4L412.7 202.7L412.8 203.2L412.8 215.4L412.5 215.8L409.4 217.6L408.8 217.8L408 217.9L407.2 217.7L397.6 213.6L397.1 213.3L397 212.9Z"/><path class="iso-shade" data-shade="0" d="M412.8 215.4L412.5 215.8L412.5 203.5L412.8 203.2ZM412.5 215.8L409.4 217.6L409.4 205.3L412.5 203.5ZM409.4 217.6L408.8 217.8L408.8 205.6L409.4 205.3Z"/><path class="iso-shade" data-shade="1" d="M408.8 217.8L408 217.9L408 205.6L408.8 205.6Z"/><path class="iso-shade" data-shade="2" d="M408 217.9L407.2 217.7L407.2 205.4L408 205.6Z"/><path class="iso-shade" data-shade="3" d="M407.2 217.7L397.6 213.6L397.6 201.4L407.2 205.4ZM397.6 213.6L397.1 213.3L397.1 201L397.6 201.4ZM397.1 213.3L397 212.9L397 200.6L397.1 201Z"/><path class="iso-top" d="M412.3 202.4L412.7 202.7L412.8 203.2L412.5 203.5L409.4 205.3L408.8 205.6L408 205.6L407.2 205.4L397.6 201.4L397.1 201L397 200.6L397.4 200.3L400.4 198.5L401.1 198.2L401.9 198.2L402.6 198.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M412.8 203.2L412.5 203.5L409.4 205.3L408.8 205.6L408 205.6L407.2 205.4L397.6 201.4L397.1 201L397 200.6"/><path class="iso-line iso-bevel" data-tone="faint" d="M412.8 203.2L411.9 203.4L409 205.1L408.6 205.3L408.1 205.3L407.6 205.2L398 201.2L397.7 200.9L397 200.6"/><path class="iso-line iso-edge" data-tone="mid" d="M397 200.6L397.4 200.3L400.4 198.5L401.1 198.2L401.9 198.2L402.6 198.4L412.3 202.4L412.7 202.7L412.8 203.2M412.8 215.4L412.5 215.8L409.4 217.6L408.8 217.8L408 217.9L407.2 217.7L397.6 213.6L397.1 213.3L397 212.9M412.8 203.2L412.8 215.4M397 200.6L397 212.9"/></g><g class="iso-dots" data-tone="mid"><circle cx="402" cy="200.7" r="0.4"/><circle cx="407.8" cy="203.1" r="0.4"/></g><path class="iso-halo" d="M167.7 213.8L167.7 213.5L167.9 213.2L168.1 212.9L168.5 212.6L241.2 169.3L241.7 169.1L242.2 168.9L242.8 168.8L243.4 168.7L244 168.7L244.6 168.8L245.1 168.9L245.7 169.1L351.6 213.5L352.1 213.8L352.4 214L352.6 214.3L352.8 214.6L352.8 220.1L352.8 220.4L352.6 220.7L352.4 221L352 221.2L279.3 264.6L278.8 264.8L278.3 265L277.7 265.1L277.1 265.1L276.5 265.1L275.9 265.1L275.3 264.9L274.8 264.8L168.8 220.3L168.4 220.1L168.1 219.8L167.9 219.5L167.7 219.2Z"/><g class="iso-solid"><path class="iso-fill" d="M167.8 207.9L168.5 207.2L241.2 163.8L242.6 163.4L244.2 163.3L245.7 163.6L351.6 208.1L352.6 208.8L352.7 209.6L352.7 220.5L352 221.2L279.3 264.6L277.9 265L276.3 265.1L274.8 264.8L168.8 220.3L167.9 219.6L167.8 218.8Z"/><path class="iso-shade" data-shade="0" d="M352.7 220.5L352 221.2L352 210.3L352.7 209.6ZM352 221.2L279.3 264.6L279.3 253.7L352 210.3ZM279.3 264.6L277.9 265L277.9 254.1L279.3 253.7Z"/><path class="iso-shade" data-shade="1" d="M277.9 265L276.3 265.1L276.3 254.2L277.9 254.1Z"/><path class="iso-shade" data-shade="2" d="M276.3 265.1L274.8 264.8L274.8 253.9L276.3 254.2Z"/><path class="iso-shade" data-shade="3" d="M274.8 264.8L168.8 220.3L168.8 209.4L274.8 253.9ZM168.8 220.3L167.9 219.6L167.9 208.7L168.8 209.4ZM167.9 219.6L167.8 218.8L167.8 207.9L167.9 208.7Z"/><path class="iso-top" d="M351.6 208.1L352.6 208.8L352.7 209.6L352 210.3L279.3 253.7L277.9 254.1L276.3 254.2L274.8 253.9L168.8 209.4L167.9 208.7L167.8 207.9L168.5 207.2L241.2 163.8L242.6 163.4L244.2 163.3L245.7 163.6Z"/><path class="iso-line iso-crease" data-tone="faint" d="M352.7 209.6L352 210.3L279.3 253.7L277.9 254.1L276.3 254.2L274.8 253.9L168.8 209.4L167.9 208.7L167.8 207.9"/><path class="iso-line iso-bevel" data-tone="faint" d="M352.7 209.6L351.2 210.1L278.6 253.3L277.6 253.7L276.5 253.7L275.3 253.5L169.5 209.1L168.8 208.6L167.8 207.9"/><path class="iso-line iso-edge" data-tone="mid" d="M167.8 207.9L168.5 207.2L241.2 163.8L242.6 163.4L244.2 163.3L245.7 163.6L351.6 208.1L352.6 208.8L352.7 209.6M352.7 220.5L352 221.2L279.3 264.6L277.9 265L276.3 265.1L274.8 264.8L168.8 220.3L167.9 219.6L167.8 218.8M352.7 209.6L352.7 220.5M167.8 207.9L167.8 218.8"/></g><path class="iso-line" data-tone="faint" d="M251.3 169.1L251.9 169.5L251.9 170L251.5 170.4L183.2 211.1L182.4 211.4L181.4 211.4L180.6 211.2L180.6 211.2L180 210.8L179.9 210.3L180.3 209.9L248.6 169.2L249.4 168.9L250.4 168.9L251.3 169.1ZM273.6 178.4L274.1 178.8L274.2 179.3L273.8 179.8L205.5 220.5L204.7 220.7L203.7 220.8L202.8 220.6L202.8 220.6L202.3 220.2L202.2 219.7L202.6 219.3L270.9 178.5L271.7 178.3L272.7 178.2L273.6 178.4ZM295.9 187.8L296.4 188.2L296.5 188.7L296.1 189.1L227.8 229.8L227 230.1L226 230.1L225.1 229.9L225.1 229.9L224.6 229.5L224.5 229L224.9 228.6L293.2 187.9L294 187.6L295 187.6L295.9 187.8ZM318.1 197.1L318.7 197.5L318.8 198L318.4 198.5L250.1 239.2L249.3 239.4L248.3 239.5L247.4 239.3L247.4 239.3L246.8 238.9L246.8 238.4L247.2 238L315.5 197.2L316.3 197L317.3 196.9L318.1 197.1ZM340.4 206.5L341 206.9L341.1 207.4L340.7 207.8L272.3 248.5L271.5 248.8L270.6 248.8L269.7 248.6L269.7 248.6L269.1 248.2L269 247.7L269.4 247.3L337.8 206.6L338.6 206.3L339.5 206.3L340.4 206.5Z"/><g class="iso-solid"><path class="iso-fill" d="M198.6 189.9L199.1 189.5L253.2 157.2L254 156.9L255 156.9L255.9 157.1L330.1 188.2L330.6 188.6L330.7 189.1L330.7 208.1L330.3 208.6L276.1 240.9L275.3 241.1L274.4 241.2L273.5 241L199.3 209.9L198.7 209.5L198.6 209Z"/><path class="iso-shade" data-shade="0" d="M330.7 208.1L330.3 208.6L330.3 189.5L330.7 189.1ZM330.3 208.6L276.1 240.9L276.1 221.8L330.3 189.5ZM276.1 240.9L275.3 241.1L275.3 222.1L276.1 221.8Z"/><path class="iso-shade" data-shade="1" d="M275.3 241.1L274.4 241.2L274.4 222.1L275.3 222.1Z"/><path class="iso-shade" data-shade="2" d="M274.4 241.2L273.5 241L273.5 221.9L274.4 222.1Z"/><path class="iso-shade" data-shade="3" d="M273.5 241L199.3 209.9L199.3 190.8L273.5 221.9ZM199.3 209.9L198.7 209.5L198.7 190.4L199.3 190.8ZM198.7 209.5L198.6 209L198.6 189.9L198.7 190.4Z"/><path class="iso-top" d="M330.1 188.2L330.6 188.6L330.7 189.1L330.3 189.5L276.1 221.8L275.3 222.1L274.4 222.1L273.5 221.9L199.3 190.8L198.7 190.4L198.6 189.9L199.1 189.5L253.2 157.2L254 156.9L255 156.9L255.9 157.1Z"/><path class="iso-line iso-crease" data-tone="lo" d="M330.7 189.1L330.3 189.5L276.1 221.8L275.3 222.1L274.4 222.1L273.5 221.9L199.3 190.8L198.7 190.4L198.6 189.9"/><path class="iso-line iso-bevel" data-tone="lo" d="M330.7 189.1L329.5 189.3L275.5 221.5L275 221.6L274.5 221.7L274 221.5L200 190.5L199.6 190.2L198.6 189.9"/><path class="iso-line iso-edge" data-tone="hi" d="M198.6 189.9L199.1 189.5L253.2 157.2L254 156.9L255 156.9L255.9 157.1L330.1 188.2L330.6 188.6L330.7 189.1M330.7 208.1L330.3 208.6L276.1 240.9L275.3 241.1L274.4 241.2L273.5 241L199.3 209.9L198.7 209.5L198.6 209M330.7 189.1L330.7 208.1M198.6 189.9L198.6 209"/></g><path class="dt-cut" data-part="cut" d=""/><g class="iso-solid"><path class="iso-fill" d="M225 165.4L225.2 164.9L229.7 162.3L230.5 162L231.5 162.2L234.4 163.4L234.8 163.8L234.8 174.7L234.5 175.2L230.1 177.8L229.2 178L228.3 177.9L225.4 176.7L225 176.3Z"/><path class="iso-shade" data-shade="0" d="M234.8 174.7L234.5 175.2L234.5 164.3L234.8 163.8ZM234.5 175.2L230.1 177.8L230.1 166.9L234.5 164.3Z"/><path class="iso-shade" data-shade="1" d="M230.1 177.8L229.2 178L229.2 167.1L230.1 166.9Z"/><path class="iso-shade" data-shade="2" d="M229.2 178L228.3 177.9L228.3 167L229.2 167.1Z"/><path class="iso-shade" data-shade="3" d="M228.3 177.9L225.4 176.7L225.4 165.8L228.3 167ZM225.4 176.7L225 176.3L225 165.4L225.4 165.8Z"/><path class="iso-top" d="M234.4 163.4L234.8 163.8L234.5 164.3L230.1 166.9L229.2 167.1L228.3 167L225.4 165.8L225 165.4L225.2 164.9L229.7 162.3L230.5 162L231.5 162.2Z"/><path class="iso-line iso-crease" data-tone="faint" d="M234.8 163.8L234.5 164.3L230.1 166.9L229.2 167.1L228.3 167L225.4 165.8L225 165.4"/><path class="iso-line iso-edge" data-tone="lo" d="M225 165.4L225.2 164.9L229.7 162.3L230.5 162L231.5 162.2L234.4 163.4L234.8 163.8M234.8 174.7L234.5 175.2L230.1 177.8L229.2 178L228.3 177.9L225.4 176.7L225 176.3M234.8 163.8L234.8 174.7M225 165.4L225 176.3"/></g><g class="iso-solid"><path class="iso-fill" d="M224.6 162.1L224.9 161.7L230 158.7L230.7 158.4L231.5 158.4L232.2 158.6L250.3 166.2L250.7 166.5L250.8 166.9L250.8 170.3L250.5 170.7L245.4 173.7L244.7 173.9L243.9 173.9L243.2 173.8L225.1 166.2L224.7 165.9L224.6 165.5Z"/><path class="iso-shade" data-shade="0" d="M250.8 170.3L250.5 170.7L250.5 167.3L250.8 166.9ZM250.5 170.7L245.4 173.7L245.4 170.3L250.5 167.3ZM245.4 173.7L244.7 173.9L244.7 170.5L245.4 170.3Z"/><path class="iso-shade" data-shade="1" d="M244.7 173.9L243.9 173.9L243.9 170.5L244.7 170.5Z"/><path class="iso-shade" data-shade="2" d="M243.9 173.9L243.2 173.8L243.2 170.4L243.9 170.5Z"/><path class="iso-shade" data-shade="3" d="M243.2 173.8L225.1 166.2L225.1 162.8L243.2 170.4ZM225.1 166.2L224.7 165.9L224.7 162.5L225.1 162.8ZM224.7 165.9L224.6 165.5L224.6 162.1L224.7 162.5Z"/><path class="iso-top" d="M250.3 166.2L250.7 166.5L250.8 166.9L250.5 167.3L245.4 170.3L244.7 170.5L243.9 170.5L243.2 170.4L225.1 162.8L224.7 162.5L224.6 162.1L224.9 161.7L230 158.7L230.7 158.4L231.5 158.4L232.2 158.6Z"/><path class="iso-line iso-crease" data-tone="faint" d="M250.8 166.9L250.5 167.3L245.4 170.3L244.7 170.5L243.9 170.5L243.2 170.4L225.1 162.8L224.7 162.5L224.6 162.1"/><path class="iso-line iso-bevel" data-tone="faint" d="M250.8 166.9L249.9 167.1L245 170L244.5 170.2L244 170.2L243.5 170.1L225.6 162.6L225.3 162.3L224.6 162.1"/><path class="iso-line iso-edge" data-tone="mid" d="M224.6 162.1L224.9 161.7L230 158.7L230.7 158.4L231.5 158.4L232.2 158.6L250.3 166.2L250.7 166.5L250.8 166.9M250.8 170.3L250.5 170.7L245.4 173.7L244.7 173.9L243.9 173.9L243.2 173.8L225.1 166.2L224.7 165.9L224.6 165.5M250.8 166.9L250.8 170.3M224.6 162.1L224.6 165.5"/></g><g class="iso-solid"><path class="iso-fill" d="M232.4 161.6L233 159.8L236.6 159.1L239.4 160.3L239.4 163.1L238.8 164.9L235.2 165.6L232.4 164.4Z"/><path class="iso-shade" data-shade="0" d="M239.4 163.1L238.8 164.9L238.8 162.2L239.4 160.3Z"/><path class="iso-shade" data-shade="1" d="M238.8 164.9L235.2 165.6L235.2 162.8L238.8 162.2Z"/><path class="iso-shade" data-shade="3" d="M235.2 165.6L232.4 164.4L232.4 161.6L235.2 162.8Z"/><path class="iso-top" d="M238.8 162.2L235.2 162.8L232.4 161.6L233 159.8L236.6 159.1L239.4 160.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M239.4 160.3L238.8 162.2L235.2 162.8L232.4 161.6"/><path class="iso-line iso-edge" data-tone="mid" d="M232.4 161.6L233 159.8L236.6 159.1L239.4 160.3M239.4 163.1L238.8 164.9L235.2 165.6L232.4 164.4M232.4 161.6L232.4 164.4M239.4 160.3L239.4 163.1"/></g><g class="iso-dots" data-tone="mid"><circle cx="235.9" cy="161" r="0.45"/></g><g class="iso-solid"><path class="iso-fill" d="M188.6 187L188.9 186.6L193.3 183.9L194.2 183.7L195.1 183.9L198 185.1L198.4 185.5L198.4 196.4L198.1 196.8L193.7 199.5L192.8 199.7L191.9 199.6L189 198.4L188.6 197.9Z"/><path class="iso-shade" data-shade="0" d="M198.4 196.4L198.1 196.8L198.1 186L198.4 185.5ZM198.1 196.8L193.7 199.5L193.7 188.6L198.1 186Z"/><path class="iso-shade" data-shade="1" d="M193.7 199.5L192.8 199.7L192.8 188.8L193.7 188.6Z"/><path class="iso-shade" data-shade="2" d="M192.8 199.7L191.9 199.6L191.9 188.7L192.8 188.8Z"/><path class="iso-shade" data-shade="3" d="M191.9 199.6L189 198.4L189 187.5L191.9 188.7ZM189 198.4L188.6 197.9L188.6 187L189 187.5Z"/><path class="iso-top" d="M198 185.1L198.4 185.5L198.1 186L193.7 188.6L192.8 188.8L191.9 188.7L189 187.5L188.6 187L188.9 186.6L193.3 183.9L194.2 183.7L195.1 183.9Z"/><path class="iso-line iso-crease" data-tone="faint" d="M198.4 185.5L198.1 186L193.7 188.6L192.8 188.8L191.9 188.7L189 187.5L188.6 187"/><path class="iso-line iso-edge" data-tone="lo" d="M188.6 187L188.9 186.6L193.3 183.9L194.2 183.7L195.1 183.9L198 185.1L198.4 185.5M198.4 196.4L198.1 196.8L193.7 199.5L192.8 199.7L191.9 199.6L189 198.4L188.6 197.9M198.4 185.5L198.4 196.4M188.6 187L188.6 197.9"/></g><g class="iso-solid"><path class="iso-fill" d="M188.2 183.7L188.6 183.4L193.6 180.4L194.3 180.1L195.1 180.1L195.8 180.3L213.9 187.8L214.4 188.2L214.4 188.6L214.4 192L214.1 192.3L209 195.4L208.4 195.6L207.6 195.6L206.8 195.5L188.8 187.9L188.3 187.5L188.2 187.1Z"/><path class="iso-shade" data-shade="0" d="M214.4 192L214.1 192.3L214.1 188.9L214.4 188.6ZM214.1 192.3L209 195.4L209 192L214.1 188.9ZM209 195.4L208.4 195.6L208.4 192.2L209 192Z"/><path class="iso-shade" data-shade="1" d="M208.4 195.6L207.6 195.6L207.6 192.2L208.4 192.2Z"/><path class="iso-shade" data-shade="2" d="M207.6 195.6L206.8 195.5L206.8 192L207.6 192.2Z"/><path class="iso-shade" data-shade="3" d="M206.8 195.5L188.8 187.9L188.8 184.5L206.8 192ZM188.8 187.9L188.3 187.5L188.3 184.1L188.8 184.5ZM188.3 187.5L188.2 187.1L188.2 183.7L188.3 184.1Z"/><path class="iso-top" d="M213.9 187.8L214.4 188.2L214.4 188.6L214.1 188.9L209 192L208.4 192.2L207.6 192.2L206.8 192L188.8 184.5L188.3 184.1L188.2 183.7L188.6 183.4L193.6 180.4L194.3 180.1L195.1 180.1L195.8 180.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M214.4 188.6L214.1 188.9L209 192L208.4 192.2L207.6 192.2L206.8 192L188.8 184.5L188.3 184.1L188.2 183.7"/><path class="iso-line iso-bevel" data-tone="faint" d="M214.4 188.6L213.6 188.8L208.6 191.7L208.2 191.9L207.7 191.9L207.2 191.8L189.2 184.3L188.9 184L188.2 183.7"/><path class="iso-line iso-edge" data-tone="mid" d="M188.2 183.7L188.6 183.4L193.6 180.4L194.3 180.1L195.1 180.1L195.8 180.3L213.9 187.8L214.4 188.2L214.4 188.6M214.4 192L214.1 192.3L209 195.4L208.4 195.6L207.6 195.6L206.8 195.5L188.8 187.9L188.3 187.5L188.2 187.1M214.4 188.6L214.4 192M188.2 183.7L188.2 187.1"/></g><g class="iso-solid"><path class="iso-fill" d="M196 183.3L196.6 181.5L200.2 180.8L203.1 182L203.1 184.7L202.4 186.6L198.9 187.3L196 186Z"/><path class="iso-shade" data-shade="0" d="M203.1 184.7L202.4 186.6L202.4 183.9L203.1 182Z"/><path class="iso-shade" data-shade="1" d="M202.4 186.6L198.9 187.3L198.9 184.5L202.4 183.9Z"/><path class="iso-shade" data-shade="3" d="M198.9 187.3L196 186L196 183.3L198.9 184.5Z"/><path class="iso-top" d="M202.4 183.9L198.9 184.5L196 183.3L196.6 181.5L200.2 180.8L203.1 182Z"/><path class="iso-line iso-crease" data-tone="faint" d="M203.1 182L202.4 183.9L198.9 184.5L196 183.3"/><path class="iso-line iso-edge" data-tone="mid" d="M196 183.3L196.6 181.5L200.2 180.8L203.1 182M203.1 184.7L202.4 186.6L198.9 187.3L196 186M196 183.3L196 186M203.1 182L203.1 184.7"/></g><g class="iso-dots" data-tone="mid"><circle cx="199.5" cy="182.7" r="0.45"/></g><g class="iso-solid"><path class="iso-fill" d="M330.9 209.8L331.2 209.4L335.7 206.7L336.5 206.5L337.5 206.6L340.3 207.9L340.8 208.3L340.8 219.2L340.5 219.6L336.1 222.3L335.2 222.5L334.3 222.4L331.4 221.2L330.9 220.7Z"/><path class="iso-shade" data-shade="0" d="M340.8 219.2L340.5 219.6L340.5 208.7L340.8 208.3ZM340.5 219.6L336.1 222.3L336.1 211.4L340.5 208.7Z"/><path class="iso-shade" data-shade="1" d="M336.1 222.3L335.2 222.5L335.2 211.6L336.1 211.4Z"/><path class="iso-shade" data-shade="2" d="M335.2 222.5L334.3 222.4L334.3 211.5L335.2 211.6Z"/><path class="iso-shade" data-shade="3" d="M334.3 222.4L331.4 221.2L331.4 210.3L334.3 211.5ZM331.4 221.2L330.9 220.7L330.9 209.8L331.4 210.3Z"/><path class="iso-top" d="M340.3 207.9L340.8 208.3L340.5 208.7L336.1 211.4L335.2 211.6L334.3 211.5L331.4 210.3L330.9 209.8L331.2 209.4L335.7 206.7L336.5 206.5L337.5 206.6Z"/><path class="iso-line iso-crease" data-tone="faint" d="M340.8 208.3L340.5 208.7L336.1 211.4L335.2 211.6L334.3 211.5L331.4 210.3L330.9 209.8"/><path class="iso-line iso-edge" data-tone="lo" d="M330.9 209.8L331.2 209.4L335.7 206.7L336.5 206.5L337.5 206.6L340.3 207.9L340.8 208.3M340.8 219.2L340.5 219.6L336.1 222.3L335.2 222.5L334.3 222.4L331.4 221.2L330.9 220.7M340.8 208.3L340.8 219.2M330.9 209.8L330.9 220.7"/></g><g class="iso-solid"><path class="iso-fill" d="M314.9 199.9L315.3 199.6L320.3 196.6L321 196.3L321.8 196.3L322.5 196.5L340.6 204.1L341.1 204.4L341.1 204.8L341.1 208.2L340.8 208.6L335.7 211.6L335.1 211.8L334.3 211.8L333.5 211.7L315.5 204.1L315 203.8L314.9 203.4Z"/><path class="iso-shade" data-shade="0" d="M341.1 208.2L340.8 208.6L340.8 205.2L341.1 204.8ZM340.8 208.6L335.7 211.6L335.7 208.2L340.8 205.2ZM335.7 211.6L335.1 211.8L335.1 208.4L335.7 208.2Z"/><path class="iso-shade" data-shade="1" d="M335.1 211.8L334.3 211.8L334.3 208.4L335.1 208.4Z"/><path class="iso-shade" data-shade="2" d="M334.3 211.8L333.5 211.7L333.5 208.3L334.3 208.4Z"/><path class="iso-shade" data-shade="3" d="M333.5 211.7L315.5 204.1L315.5 200.7L333.5 208.3ZM315.5 204.1L315 203.8L315 200.4L315.5 200.7ZM315 203.8L314.9 203.4L314.9 199.9L315 200.4Z"/><path class="iso-top" d="M340.6 204.1L341.1 204.4L341.1 204.8L340.8 205.2L335.7 208.2L335.1 208.4L334.3 208.4L333.5 208.3L315.5 200.7L315 200.4L314.9 199.9L315.3 199.6L320.3 196.6L321 196.3L321.8 196.3L322.5 196.5Z"/><path class="iso-line iso-crease" data-tone="faint" d="M341.1 204.8L340.8 205.2L335.7 208.2L335.1 208.4L334.3 208.4L333.5 208.3L315.5 200.7L315 200.4L314.9 199.9"/><path class="iso-line iso-bevel" data-tone="faint" d="M341.1 204.8L340.3 205L335.3 207.9L334.9 208.1L334.4 208.1L333.9 208L315.9 200.5L315.6 200.2L314.9 199.9"/><path class="iso-line iso-edge" data-tone="mid" d="M314.9 199.9L315.3 199.6L320.3 196.6L321 196.3L321.8 196.3L322.5 196.5L340.6 204.1L341.1 204.4L341.1 204.8M341.1 208.2L340.8 208.6L335.7 211.6L335.1 211.8L334.3 211.8L333.5 211.7L315.5 204.1L315 203.8L314.9 203.4M341.1 204.8L341.1 208.2M314.9 199.9L314.9 203.4"/></g><g class="iso-solid"><path class="iso-fill" d="M326.3 201.1L327 199.2L330.5 198.5L333.4 199.8L333.4 202.5L332.7 204.3L329.2 205L326.3 203.8Z"/><path class="iso-shade" data-shade="0" d="M333.4 202.5L332.7 204.3L332.7 201.6L333.4 199.8Z"/><path class="iso-shade" data-shade="1" d="M332.7 204.3L329.2 205L329.2 202.3L332.7 201.6Z"/><path class="iso-shade" data-shade="3" d="M329.2 205L326.3 203.8L326.3 201.1L329.2 202.3Z"/><path class="iso-top" d="M332.7 201.6L329.2 202.3L326.3 201.1L327 199.2L330.5 198.5L333.4 199.8Z"/><path class="iso-line iso-crease" data-tone="faint" d="M333.4 199.8L332.7 201.6L329.2 202.3L326.3 201.1"/><path class="iso-line iso-edge" data-tone="mid" d="M326.3 201.1L327 199.2L330.5 198.5L333.4 199.8M333.4 202.5L332.7 204.3L329.2 205L326.3 203.8M326.3 201.1L326.3 203.8M333.4 199.8L333.4 202.5"/></g><g class="iso-dots" data-tone="mid"><circle cx="329.8" cy="200.4" r="0.45"/></g><g class="iso-solid"><path class="iso-fill" d="M294.6 231.5L294.9 231.1L299.3 228.4L300.2 228.2L301.1 228.3L304 229.5L304.4 230L304.4 240.9L304.1 241.3L299.7 244L298.8 244.2L297.9 244L295 242.8L294.6 242.4Z"/><path class="iso-shade" data-shade="0" d="M304.4 240.9L304.1 241.3L304.1 230.4L304.4 230ZM304.1 241.3L299.7 244L299.7 233.1L304.1 230.4Z"/><path class="iso-shade" data-shade="1" d="M299.7 244L298.8 244.2L298.8 233.3L299.7 233.1Z"/><path class="iso-shade" data-shade="2" d="M298.8 244.2L297.9 244L297.9 233.2L298.8 233.3Z"/><path class="iso-shade" data-shade="3" d="M297.9 244L295 242.8L295 231.9L297.9 233.2ZM295 242.8L294.6 242.4L294.6 231.5L295 231.9Z"/><path class="iso-top" d="M304 229.5L304.4 230L304.1 230.4L299.7 233.1L298.8 233.3L297.9 233.2L295 231.9L294.6 231.5L294.9 231.1L299.3 228.4L300.2 228.2L301.1 228.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M304.4 230L304.1 230.4L299.7 233.1L298.8 233.3L297.9 233.2L295 231.9L294.6 231.5"/><path class="iso-line iso-edge" data-tone="lo" d="M294.6 231.5L294.9 231.1L299.3 228.4L300.2 228.2L301.1 228.3L304 229.5L304.4 230M304.4 240.9L304.1 241.3L299.7 244L298.8 244.2L297.9 244L295 242.8L294.6 242.4M304.4 230L304.4 240.9M294.6 231.5L294.6 242.4"/></g><g class="iso-solid"><path class="iso-fill" d="M278.5 221.6L278.9 221.3L283.9 218.2L284.6 218L285.4 218L286.2 218.2L304.2 225.7L304.7 226.1L304.8 226.5L304.8 229.9L304.4 230.2L299.4 233.3L298.7 233.5L297.9 233.5L297.2 233.4L279.1 225.8L278.6 225.4L278.5 225Z"/><path class="iso-shade" data-shade="0" d="M304.8 229.9L304.4 230.2L304.4 226.8L304.8 226.5ZM304.4 230.2L299.4 233.3L299.4 229.9L304.4 226.8ZM299.4 233.3L298.7 233.5L298.7 230.1L299.4 229.9Z"/><path class="iso-shade" data-shade="1" d="M298.7 233.5L297.9 233.5L297.9 230.1L298.7 230.1Z"/><path class="iso-shade" data-shade="2" d="M297.9 233.5L297.2 233.4L297.2 229.9L297.9 230.1Z"/><path class="iso-shade" data-shade="3" d="M297.2 233.4L279.1 225.8L279.1 222.4L297.2 229.9ZM279.1 225.8L278.6 225.4L278.6 222L279.1 222.4ZM278.6 225.4L278.5 225L278.5 221.6L278.6 222Z"/><path class="iso-top" d="M304.2 225.7L304.7 226.1L304.8 226.5L304.4 226.8L299.4 229.9L298.7 230.1L297.9 230.1L297.2 229.9L279.1 222.4L278.6 222L278.5 221.6L278.9 221.3L283.9 218.2L284.6 218L285.4 218L286.2 218.2Z"/><path class="iso-line iso-crease" data-tone="faint" d="M304.8 226.5L304.4 226.8L299.4 229.9L298.7 230.1L297.9 230.1L297.2 229.9L279.1 222.4L278.6 222L278.5 221.6"/><path class="iso-line iso-bevel" data-tone="faint" d="M304.8 226.5L303.9 226.7L298.9 229.6L298.5 229.8L298 229.8L297.5 229.7L279.5 222.2L279.2 221.9L278.5 221.6"/><path class="iso-line iso-edge" data-tone="mid" d="M278.5 221.6L278.9 221.3L283.9 218.2L284.6 218L285.4 218L286.2 218.2L304.2 225.7L304.7 226.1L304.8 226.5M304.8 229.9L304.4 230.2L299.4 233.3L298.7 233.5L297.9 233.5L297.2 233.4L279.1 225.8L278.6 225.4L278.5 225M304.8 226.5L304.8 229.9M278.5 221.6L278.5 225"/></g><g class="iso-solid"><path class="iso-fill" d="M289.9 222.7L290.6 220.9L294.1 220.2L297 221.4L297 224.2L296.4 226L292.8 226.7L289.9 225.5Z"/><path class="iso-shade" data-shade="0" d="M297 224.2L296.4 226L296.4 223.3L297 221.4Z"/><path class="iso-shade" data-shade="1" d="M296.4 226L292.8 226.7L292.8 223.9L296.4 223.3Z"/><path class="iso-shade" data-shade="3" d="M292.8 226.7L289.9 225.5L289.9 222.7L292.8 223.9Z"/><path class="iso-top" d="M296.4 223.3L292.8 223.9L289.9 222.7L290.6 220.9L294.1 220.2L297 221.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M297 221.4L296.4 223.3L292.8 223.9L289.9 222.7"/><path class="iso-line iso-edge" data-tone="mid" d="M289.9 222.7L290.6 220.9L294.1 220.2L297 221.4M297 224.2L296.4 226L292.8 226.7L289.9 225.5M289.9 222.7L289.9 225.5M297 221.4L297 224.2"/></g><g class="iso-dots" data-tone="mid"><circle cx="293.5" cy="222.1" r="0.45"/></g><g data-part="gantry"><g class="iso-solid"><path class="iso-fill" d="M179.6 154.7L180 154.2L197.4 143.8L198.4 143.5L199.5 143.5L200.5 143.7L214 149.4L214.7 149.8L214.8 150.4L214.8 162.4L214.3 162.9L196.9 173.3L196 173.6L194.8 173.6L193.8 173.4L180.3 167.7L179.7 167.3L179.6 166.7Z"/><path class="iso-shade" data-shade="0" d="M214.8 162.4L214.3 162.9L214.3 150.9L214.8 150.4ZM214.3 162.9L196.9 173.3L196.9 161.3L214.3 150.9ZM196.9 173.3L196 173.6L196 161.6L196.9 161.3Z"/><path class="iso-shade" data-shade="1" d="M196 173.6L194.8 173.6L194.8 161.7L196 161.6Z"/><path class="iso-shade" data-shade="2" d="M194.8 173.6L193.8 173.4L193.8 161.4L194.8 161.7Z"/><path class="iso-shade" data-shade="3" d="M193.8 173.4L180.3 167.7L180.3 155.8L193.8 161.4ZM180.3 167.7L179.7 167.3L179.7 155.3L180.3 155.8ZM179.7 167.3L179.6 166.7L179.6 154.7L179.7 155.3Z"/><path class="iso-top" d="M214 149.4L214.7 149.8L214.8 150.4L214.3 150.9L196.9 161.3L196 161.6L194.8 161.7L193.8 161.4L180.3 155.8L179.7 155.3L179.6 154.7L180 154.2L197.4 143.8L198.4 143.5L199.5 143.5L200.5 143.7Z"/><path class="iso-line iso-crease" data-tone="faint" d="M214.8 150.4L214.3 150.9L196.9 161.3L196 161.6L194.8 161.7L193.8 161.4L180.3 155.8L179.7 155.3L179.6 154.7"/><path class="iso-line iso-bevel" data-tone="faint" d="M214.8 150.4L213.6 150.7L196.4 161L195.7 161.2L195 161.3L194.2 161.1L180.9 155.5L180.4 155.2L179.6 154.7"/><path class="iso-line iso-edge" data-tone="mid" d="M179.6 154.7L180 154.2L197.4 143.8L198.4 143.5L199.5 143.5L200.5 143.7L214 149.4L214.7 149.8L214.8 150.4M214.8 162.4L214.3 162.9L196.9 173.3L196 173.6L194.8 173.6L193.8 173.4L180.3 167.7L179.7 167.3L179.6 166.7M214.8 150.4L214.8 162.4M179.6 154.7L179.6 166.7"/></g><g class="iso-dots" data-tone="mid"><circle cx="199.3" cy="145.7" r="0.42"/><circle cx="210.4" cy="150.3" r="0.42"/><circle cx="183.9" cy="154.8" r="0.42"/><circle cx="195" cy="159.5" r="0.42"/></g><g class="iso-solid"><path class="iso-fill" d="M182.7 56L183.1 55.6L196.8 47.4L197.6 47.1L198.6 47.1L199.5 47.3L211 52.1L211.6 52.5L211.7 53L211.7 151.1L211.3 151.5L197.5 159.7L196.7 160L195.7 160L194.9 159.8L183.3 155L182.7 154.6L182.7 154.1Z"/><path class="iso-shade" data-shade="0" d="M211.7 151.1L211.3 151.5L211.3 53.5L211.7 53ZM211.3 151.5L197.5 159.7L197.5 61.7L211.3 53.5ZM197.5 159.7L196.7 160L196.7 61.9L197.5 61.7Z"/><path class="iso-shade" data-shade="1" d="M196.7 160L195.7 160L195.7 62L196.7 61.9Z"/><path class="iso-shade" data-shade="2" d="M195.7 160L194.9 159.8L194.9 61.8L195.7 62Z"/><path class="iso-shade" data-shade="3" d="M194.9 159.8L183.3 155L183.3 56.9L194.9 61.8ZM183.3 155L182.7 154.6L182.7 56.5L183.3 56.9ZM182.7 154.6L182.7 154.1L182.7 56L182.7 56.5Z"/><path class="iso-top" d="M211 52.1L211.6 52.5L211.7 53L211.3 53.5L197.5 61.7L196.7 61.9L195.7 62L194.9 61.8L183.3 56.9L182.7 56.5L182.7 56L183.1 55.6L196.8 47.4L197.6 47.1L198.6 47.1L199.5 47.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M211.7 53L211.3 53.5L197.5 61.7L196.7 61.9L195.7 62L194.9 61.8L183.3 56.9L182.7 56.5L182.7 56"/><path class="iso-line iso-bevel" data-tone="faint" d="M211.7 53L210.5 53.2L196.9 61.3L196.4 61.5L195.9 61.5L195.4 61.4L184 56.6L183.6 56.4L182.7 56"/><path class="iso-line" data-tone="faint" d="M211.7 129.3L211.3 129.7L197.5 137.9L196.7 138.2L195.7 138.2L194.9 138L183.3 133.2L182.7 132.8L182.7 132.3"/><path class="iso-line iso-edge" data-tone="mid" d="M182.7 56L183.1 55.6L196.8 47.4L197.6 47.1L198.6 47.1L199.5 47.3L211 52.1L211.6 52.5L211.7 53M211.7 151.1L211.3 151.5L197.5 159.7L196.7 160L195.7 160L194.9 159.8L183.3 155L182.7 154.6L182.7 154.1M211.7 53L211.7 151.1M182.7 56L182.7 154.1"/></g><g transform="matrix(1.204 0.505 0 1.362 343.245 241.125)"><path class="iso-line" data-tone="faint" d="M-126.5 -36L-125.9 -36.1L-125.4 -36.4L-125.1 -36.9L-125 -37.5L-125 -74.5L-125.1 -75.1L-125.4 -75.6L-125.9 -75.9L-126.5 -76L-129.5 -76L-130.1 -75.9L-130.6 -75.6L-130.9 -75.1L-131 -74.5L-131 -37.5L-130.9 -36.9L-130.6 -36.4L-130.1 -36.1L-129.5 -36Z"/></g><g class="iso-solid"><path class="iso-fill" d="M343.4 223.4L343.8 222.9L361.2 212.6L362.2 212.2L363.3 212.2L364.3 212.4L377.8 218.1L378.5 218.6L378.6 219.1L378.6 231.1L378.1 231.6L360.7 242L359.8 242.3L358.6 242.4L357.6 242.1L344.1 236.5L343.5 236L343.4 235.4Z"/><path class="iso-shade" data-shade="0" d="M378.6 231.1L378.1 231.6L378.1 219.6L378.6 219.1ZM378.1 231.6L360.7 242L360.7 230L378.1 219.6ZM360.7 242L359.8 242.3L359.8 230.3L360.7 230Z"/><path class="iso-shade" data-shade="1" d="M359.8 242.3L358.6 242.4L358.6 230.4L359.8 230.3Z"/><path class="iso-shade" data-shade="2" d="M358.6 242.4L357.6 242.1L357.6 230.1L358.6 230.4Z"/><path class="iso-shade" data-shade="3" d="M357.6 242.1L344.1 236.5L344.1 224.5L357.6 230.1ZM344.1 236.5L343.5 236L343.5 224L344.1 224.5ZM343.5 236L343.4 235.4L343.4 223.4L343.5 224Z"/><path class="iso-top" d="M377.8 218.1L378.5 218.6L378.6 219.1L378.1 219.6L360.7 230L359.8 230.3L358.6 230.4L357.6 230.1L344.1 224.5L343.5 224L343.4 223.4L343.8 222.9L361.2 212.6L362.2 212.2L363.3 212.2L364.3 212.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M378.6 219.1L378.1 219.6L360.7 230L359.8 230.3L358.6 230.4L357.6 230.1L344.1 224.5L343.5 224L343.4 223.4"/><path class="iso-line iso-bevel" data-tone="faint" d="M378.6 219.1L377.4 219.4L360.2 229.7L359.5 230L358.8 230L358 229.8L344.7 224.2L344.2 223.9L343.4 223.4"/><path class="iso-line iso-edge" data-tone="mid" d="M343.4 223.4L343.8 222.9L361.2 212.6L362.2 212.2L363.3 212.2L364.3 212.4L377.8 218.1L378.5 218.6L378.6 219.1M378.6 231.1L378.1 231.6L360.7 242L359.8 242.3L358.6 242.4L357.6 242.1L344.1 236.5L343.5 236L343.4 235.4M378.6 219.1L378.6 231.1M343.4 223.4L343.4 235.4"/></g><g class="iso-dots" data-tone="mid"><circle cx="363.1" cy="214.4" r="0.42"/><circle cx="374.2" cy="219" r="0.42"/><circle cx="347.7" cy="223.5" r="0.42"/><circle cx="358.8" cy="228.2" r="0.42"/></g><g class="iso-solid"><path class="iso-fill" d="M346.5 124.8L346.9 124.3L360.6 116.1L361.4 115.8L362.4 115.8L363.3 116L374.8 120.9L375.4 121.3L375.5 121.7L375.5 219.8L375.1 220.2L361.3 228.4L360.5 228.7L359.5 228.7L358.7 228.5L347.1 223.7L346.5 223.3L346.5 222.8Z"/><path class="iso-shade" data-shade="0" d="M375.5 219.8L375.1 220.2L375.1 122.2L375.5 121.7ZM375.1 220.2L361.3 228.4L361.3 130.4L375.1 122.2ZM361.3 228.4L360.5 228.7L360.5 130.7L361.3 130.4Z"/><path class="iso-shade" data-shade="1" d="M360.5 228.7L359.5 228.7L359.5 130.7L360.5 130.7Z"/><path class="iso-shade" data-shade="2" d="M359.5 228.7L358.7 228.5L358.7 130.5L359.5 130.7Z"/><path class="iso-shade" data-shade="3" d="M358.7 228.5L347.1 223.7L347.1 125.6L358.7 130.5ZM347.1 223.7L346.5 223.3L346.5 125.2L347.1 125.6ZM346.5 223.3L346.5 222.8L346.5 124.8L346.5 125.2Z"/><path class="iso-top" d="M374.8 120.9L375.4 121.3L375.5 121.7L375.1 122.2L361.3 130.4L360.5 130.7L359.5 130.7L358.7 130.5L347.1 125.6L346.5 125.2L346.5 124.8L346.9 124.3L360.6 116.1L361.4 115.8L362.4 115.8L363.3 116Z"/><path class="iso-line iso-crease" data-tone="faint" d="M375.5 121.7L375.1 122.2L361.3 130.4L360.5 130.7L359.5 130.7L358.7 130.5L347.1 125.6L346.5 125.2L346.5 124.8"/><path class="iso-line iso-bevel" data-tone="faint" d="M375.5 121.7L374.3 121.9L360.7 130L360.2 130.2L359.7 130.2L359.2 130.1L347.8 125.3L347.4 125.1L346.5 124.8"/><path class="iso-line" data-tone="faint" d="M375.5 198L375.1 198.4L361.3 206.6L360.5 206.9L359.5 207L358.7 206.7L347.1 201.9L346.5 201.5L346.5 201"/><path class="iso-line iso-edge" data-tone="mid" d="M346.5 124.8L346.9 124.3L360.6 116.1L361.4 115.8L362.4 115.8L363.3 116L374.8 120.9L375.4 121.3L375.5 121.7M375.5 219.8L375.1 220.2L361.3 228.4L360.5 228.7L359.5 228.7L358.7 228.5L347.1 223.7L346.5 223.3L346.5 222.8M375.5 121.7L375.5 219.8M346.5 124.8L346.5 222.8"/></g><g transform="matrix(1.204 0.505 0 1.362 343.245 241.125)"><path class="iso-line" data-tone="faint" d="M9.5 -36L10.1 -36.1L10.6 -36.4L10.9 -36.9L11 -37.5L11 -74.5L10.9 -75.1L10.6 -75.6L10.1 -75.9L9.5 -76L6.5 -76L5.9 -75.9L5.4 -75.6L5.1 -75.1L5 -74.5L5 -37.5L5.1 -36.9L5.4 -36.4L5.9 -36.1L6.5 -36Z"/></g><g class="iso-solid"><path class="iso-fill" d="M175.6 36.6L176 36.1L189.4 28.1L190.3 27.8L191.4 27.8L192.5 28L379.4 106.4L380.1 106.9L380.2 107.5L380.2 123.8L379.7 124.3L366.3 132.3L365.4 132.6L364.3 132.7L363.2 132.4L176.3 54L175.7 53.5L175.6 53Z"/><path class="iso-shade" data-shade="0" d="M380.2 123.8L379.7 124.3L379.7 108L380.2 107.5ZM379.7 124.3L366.3 132.3L366.3 115.9L379.7 108ZM366.3 132.3L365.4 132.6L365.4 116.3L366.3 115.9Z"/><path class="iso-shade" data-shade="1" d="M365.4 132.6L364.3 132.7L364.3 116.3L365.4 116.3Z"/><path class="iso-shade" data-shade="2" d="M364.3 132.7L363.2 132.4L363.2 116.1L364.3 116.3Z"/><path class="iso-shade" data-shade="3" d="M363.2 132.4L176.3 54L176.3 37.6L363.2 116.1ZM176.3 54L175.7 53.5L175.7 37.2L176.3 37.6ZM175.7 53.5L175.6 53L175.6 36.6L175.7 37.2Z"/><path class="iso-top" d="M379.4 106.4L380.1 106.9L380.2 107.5L379.7 108L366.3 115.9L365.4 116.3L364.3 116.3L363.2 116.1L176.3 37.6L175.7 37.2L175.6 36.6L176 36.1L189.4 28.1L190.3 27.8L191.4 27.8L192.5 28Z"/><path class="iso-line iso-crease" data-tone="faint" d="M380.2 107.5L379.7 108L366.3 115.9L365.4 116.3L364.3 116.3L363.2 116.1L176.3 37.6L175.7 37.2L175.6 36.6"/><path class="iso-line iso-bevel" data-tone="faint" d="M380.2 107.5L378.6 107.7L365.5 115.5L365 115.7L364.5 115.7L363.9 115.5L177.2 37.2L176.8 37L175.6 36.6"/><path class="iso-line" data-tone="faint" d="M380.2 118.4L379.7 118.9L366.3 126.8L365.4 127.2L364.3 127.2L363.2 127L176.3 48.5L175.7 48.1L175.6 47.5"/><path class="iso-line iso-edge" data-tone="mid" d="M175.6 36.6L176 36.1L189.4 28.1L190.3 27.8L191.4 27.8L192.5 28L379.4 106.4L380.1 106.9L380.2 107.5M380.2 123.8L379.7 124.3L366.3 132.3L365.4 132.6L364.3 132.7L363.2 132.4L176.3 54L175.7 53.5L175.6 53M380.2 107.5L380.2 123.8M175.6 36.6L175.6 53"/></g><g class="iso-solid"><path class="iso-fill" d="M187.4 48.3L187.7 47.9L188.5 47.4L189.1 47.3L189.8 47.4L347.3 113.5L347.7 113.8L347.7 122L347.5 122.3L346.6 122.8L346 123L345.3 122.9L187.8 56.8L187.4 56.4Z"/><path class="iso-shade" data-shade="0" d="M347.7 122L347.5 122.3L347.5 114.2L347.7 113.8ZM347.5 122.3L346.6 122.8L346.6 114.6L347.5 114.2Z"/><path class="iso-shade" data-shade="1" d="M346.6 122.8L346 123L346 114.8L346.6 114.6Z"/><path class="iso-shade" data-shade="2" d="M346 123L345.3 122.9L345.3 114.7L346 114.8Z"/><path class="iso-shade" data-shade="3" d="M345.3 122.9L187.8 56.8L187.8 48.6L345.3 114.7ZM187.8 56.8L187.4 56.4L187.4 48.3L187.8 48.6Z"/><path class="iso-top" d="M347.3 113.5L347.7 113.8L347.5 114.2L346.6 114.6L346 114.8L345.3 114.7L187.8 48.6L187.4 48.3L187.7 47.9L188.5 47.4L189.1 47.3L189.8 47.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M347.7 113.8L347.5 114.2L346.6 114.6L346 114.8L345.3 114.7L187.8 48.6L187.4 48.3"/><path class="iso-line iso-edge" data-tone="lo" d="M187.4 48.3L187.7 47.9L188.5 47.4L189.1 47.3L189.8 47.4L347.3 113.5L347.7 113.8M347.7 122L347.5 122.3L346.6 122.8L346 123L345.3 122.9L187.8 56.8L187.4 56.4M347.7 113.8L347.7 122M187.4 48.3L187.4 56.4"/></g><g class="iso-dots" data-tone="lo"><circle cx="194.3" cy="55.4" r="0.38"/><circle cx="208.7" cy="61.5" r="0.38"/><circle cx="223.2" cy="67.5" r="0.38"/><circle cx="237.6" cy="73.6" r="0.38"/><circle cx="252.1" cy="79.7" r="0.38"/><circle cx="266.5" cy="85.7" r="0.38"/><circle cx="281" cy="91.8" r="0.38"/><circle cx="295.5" cy="97.9" r="0.38"/><circle cx="309.9" cy="103.9" r="0.38"/><circle cx="324.4" cy="110" r="0.38"/><circle cx="338.8" cy="116" r="0.38"/></g><g class="iso-solid"><path class="iso-fill" d="M371.6 117.8L371.8 116.8L372.8 115.9L374.3 115.3L376.2 115.1L378.1 115.2L379.9 115.6L381.1 116.4L381.6 117.3L381.6 125.5L381.4 126.5L380.5 127.4L378.9 128L377.1 128.2L375.1 128.1L373.4 127.7L372.2 126.9L371.6 126Z"/><path class="iso-shade" data-shade="0" d="M380.5 127.4L378.9 128L378.9 119.8L380.5 119.2ZM381.6 125.5L381.4 126.5L381.4 118.3L381.6 117.3ZM381.4 126.5L380.5 127.4L380.5 119.2L381.4 118.3Z"/><path class="iso-shade" data-shade="1" d="M378.9 128L377.1 128.2L377.1 120.1L378.9 119.8Z"/><path class="iso-shade" data-shade="2" d="M377.1 128.2L375.1 128.1L375.1 120L377.1 120.1ZM375.1 128.1L373.4 127.7L373.4 119.5L375.1 120Z"/><path class="iso-shade" data-shade="3" d="M373.4 127.7L372.2 126.9L372.2 118.7L373.4 119.5ZM372.2 126.9L371.6 126L371.6 117.8L372.2 118.7Z"/><path class="iso-top" d="M380.5 119.2L378.9 119.8L377.1 120.1L375.1 120L373.4 119.5L372.2 118.7L371.6 117.8L371.8 116.8L372.8 115.9L374.3 115.3L376.2 115.1L378.1 115.2L379.9 115.6L381.1 116.4L381.6 117.3L381.4 118.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M381.6 117.3L381.4 118.3L380.5 119.2L378.9 119.8L377.1 120.1L375.1 120L373.4 119.5L372.2 118.7L371.6 117.8"/><path class="iso-line iso-edge" data-tone="lo" d="M371.6 117.8L371.8 116.8L372.8 115.9L374.3 115.3L376.2 115.1L378.1 115.2L379.9 115.6L381.1 116.4L381.6 117.3M381.6 125.5L381.4 126.5L380.5 127.4L378.9 128L377.1 128.2L375.1 128.1L373.4 127.7L372.2 126.9L371.6 126M371.6 117.8L371.6 126M381.6 117.3L381.6 125.5"/></g><g class="iso-solid"><path class="iso-fill" d="M371.8 116.5L372.4 115.9L383.3 109.4L384.4 109L385.6 108.9L386.8 109.2L399.8 114.7L400.6 115.2L400.7 115.9L400.7 134.9L400.1 135.5L389.2 142L388.2 142.4L386.9 142.4L385.7 142.2L372.7 136.7L371.9 136.2L371.8 135.5Z"/><path class="iso-shade" data-shade="0" d="M400.7 134.9L400.1 135.5L400.1 116.4L400.7 115.9ZM400.1 135.5L389.2 142L389.2 122.9L400.1 116.4ZM389.2 142L388.2 142.4L388.2 123.3L389.2 122.9Z"/><path class="iso-shade" data-shade="1" d="M388.2 142.4L386.9 142.4L386.9 123.4L388.2 123.3Z"/><path class="iso-shade" data-shade="2" d="M386.9 142.4L385.7 142.2L385.7 123.1L386.9 123.4Z"/><path class="iso-shade" data-shade="3" d="M385.7 142.2L372.7 136.7L372.7 117.6L385.7 123.1ZM372.7 136.7L371.9 136.2L371.9 117.1L372.7 117.6ZM371.9 136.2L371.8 135.5L371.8 116.5L371.9 117.1Z"/><path class="iso-top" d="M399.8 114.7L400.6 115.2L400.7 115.9L400.1 116.4L389.2 122.9L388.2 123.3L386.9 123.4L385.7 123.1L372.7 117.6L371.9 117.1L371.8 116.5L372.4 115.9L383.3 109.4L384.4 109L385.6 108.9L386.8 109.2Z"/><path class="iso-line iso-crease" data-tone="faint" d="M400.7 115.9L400.1 116.4L389.2 122.9L388.2 123.3L386.9 123.4L385.7 123.1L372.7 117.6L371.9 117.1L371.8 116.5"/><path class="iso-line iso-bevel" data-tone="faint" d="M400.7 115.9L399.4 116.2L388.6 122.6L387.8 122.9L387 122.9L386.2 122.7L373.4 117.3L372.8 117L371.8 116.5"/><path class="iso-line" data-tone="faint" d="M400.7 129.2L400.1 129.8L389.2 136.3L388.2 136.7L386.9 136.7L385.7 136.4L372.7 131L371.9 130.5L371.8 129.8M400.7 121.6L400.1 122.2L389.2 128.7L388.2 129L386.9 129.1L385.7 128.8L372.7 123.4L371.9 122.8L371.8 122.2"/><path class="iso-line iso-edge" data-tone="mid" d="M371.8 116.5L372.4 115.9L383.3 109.4L384.4 109L385.6 108.9L386.8 109.2L399.8 114.7L400.6 115.2L400.7 115.9M400.7 134.9L400.1 135.5L389.2 142L388.2 142.4L386.9 142.4L385.7 142.2L372.7 136.7L371.9 136.2L371.8 135.5M400.7 115.9L400.7 134.9M371.8 116.5L371.8 135.5"/></g><g class="iso-dots" data-tone="mid"><circle cx="385.3" cy="110.8" r="0.45"/><circle cx="396.9" cy="115.7" r="0.45"/><circle cx="375.6" cy="116.6" r="0.45"/><circle cx="387.2" cy="121.5" r="0.45"/></g><g data-part="carriage"><g class="iso-solid"><path class="iso-fill" d="M253.7 70.2L254.1 69.8L255.7 68.8L256.5 68.5L257.5 68.5L258.4 68.7L289.2 81.6L289.8 82L289.8 82.5L289.8 134.2L289.4 134.7L287.8 135.6L287 135.9L286 136L285.1 135.8L254.3 122.8L253.8 122.4L253.7 121.9Z"/><path class="iso-shade" data-shade="0" d="M289.8 134.2L289.4 134.7L289.4 82.9L289.8 82.5ZM289.4 134.7L287.8 135.6L287.8 83.9L289.4 82.9ZM287.8 135.6L287 135.9L287 84.2L287.8 83.9Z"/><path class="iso-shade" data-shade="1" d="M287 135.9L286 136L286 84.2L287 84.2Z"/><path class="iso-shade" data-shade="2" d="M286 136L285.1 135.8L285.1 84L286 84.2Z"/><path class="iso-shade" data-shade="3" d="M285.1 135.8L254.3 122.8L254.3 71.1L285.1 84ZM254.3 122.8L253.8 122.4L253.8 70.7L254.3 71.1ZM253.8 122.4L253.7 121.9L253.7 70.2L253.8 70.7Z"/><path class="iso-top" d="M289.2 81.6L289.8 82L289.8 82.5L289.4 82.9L287.8 83.9L287 84.2L286 84.2L285.1 84L254.3 71.1L253.8 70.7L253.7 70.2L254.1 69.8L255.7 68.8L256.5 68.5L257.5 68.5L258.4 68.7Z"/><path class="iso-line iso-crease" data-tone="faint" d="M289.8 82.5L289.4 82.9L287.8 83.9L287 84.2L286 84.2L285.1 84L254.3 71.1L253.8 70.7L253.7 70.2"/><path class="iso-line iso-bevel" data-tone="faint" d="M289.8 82.5L288.8 82.7L287.3 83.6L286.7 83.8L286.2 83.8L285.6 83.7L254.9 70.8L254.5 70.6L253.7 70.2"/><path class="iso-line iso-edge" data-tone="mid" d="M253.7 70.2L254.1 69.8L255.7 68.8L256.5 68.5L257.5 68.5L258.4 68.7L289.2 81.6L289.8 82L289.8 82.5M289.8 134.2L289.4 134.7L287.8 135.6L287 135.9L286 136L285.1 135.8L254.3 122.8L253.8 122.4L253.7 121.9M289.8 82.5L289.8 134.2M253.7 70.2L253.7 121.9"/></g><g class="iso-dots" data-tone="mid"><circle cx="256.5" cy="76.1" r="0.42"/><circle cx="256.5" cy="119.7" r="0.42"/><circle cx="283" cy="87.2" r="0.42"/><circle cx="283" cy="130.8" r="0.42"/></g><g class="iso-solid"><path class="iso-fill" d="M263.7 113.2L275.8 118.2L275.8 134.5L263.7 129.5Z"/><path class="iso-shade" data-shade="3" d="M263.7 113.2L275.8 118.2L275.8 134.5L263.7 129.5Z"/><path class="iso-top" d="M275.8 118.2L275.8 118.2L263.7 113.2L263.7 113.2Z"/><path class="iso-line iso-crease" data-tone="faint" d="M263.7 113.2L275.8 118.2"/><path class="iso-line iso-bevel" data-tone="faint" d="M263.7 113.2L275.8 118.2"/><path class="iso-line iso-edge" data-tone="lo" d="M275.8 118.2L275.8 118.2L263.7 113.2L263.7 113.2M263.7 129.5L275.8 134.5M275.8 118.2L275.8 134.5M263.7 113.2L263.7 129.5"/></g><g class="iso-solid"><path class="iso-fill" d="M256.2 170L256.2 169L256.8 168.1L257.9 167.2L259.3 166.6L261.1 166.1L263 165.9L265 166L266.9 166.3L268.5 166.8L269.9 167.5L270.8 168.4L271.2 169.3L271.2 176.2L271.1 177.1L270.5 178.1L269.4 178.9L268 179.6L266.2 180L264.3 180.2L262.4 180.2L260.5 179.9L258.8 179.4L257.5 178.6L256.6 177.8L256.2 176.8Z"/><path class="iso-shade" data-shade="0" d="M269.4 178.9L268 179.6L268 172.8L269.4 172.1ZM271.2 176.2L271.1 177.1L271.1 170.3L271.2 169.3ZM271.1 177.1L270.5 178.1L270.5 171.3L271.1 170.3ZM270.5 178.1L269.4 178.9L269.4 172.1L270.5 171.3Z"/><path class="iso-shade" data-shade="1" d="M268 179.6L266.2 180L266.2 173.2L268 172.8ZM266.2 180L264.3 180.2L264.3 173.4L266.2 173.2Z"/><path class="iso-shade" data-shade="2" d="M264.3 180.2L262.4 180.2L262.4 173.4L264.3 173.4ZM262.4 180.2L260.5 179.9L260.5 173.1L262.4 173.4Z"/><path class="iso-shade" data-shade="3" d="M260.5 179.9L258.8 179.4L258.8 172.6L260.5 173.1ZM258.8 179.4L257.5 178.6L257.5 171.8L258.8 172.6ZM257.5 178.6L256.6 177.8L256.6 171L257.5 171.8ZM256.6 177.8L256.2 176.8L256.2 170L256.6 171Z"/><path class="iso-top" d="M269.4 172.1L268 172.8L266.2 173.2L264.3 173.4L262.4 173.4L260.5 173.1L258.8 172.6L257.5 171.8L256.6 171L256.2 170L256.2 169L256.8 168.1L257.9 167.2L259.3 166.6L261.1 166.1L263 165.9L265 166L266.9 166.3L268.5 166.8L269.9 167.5L270.8 168.4L271.2 169.3L271.1 170.3L270.5 171.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M271.2 169.3L271.1 170.3L270.5 171.3L269.4 172.1L268 172.8L266.2 173.2L264.3 173.4L262.4 173.4L260.5 173.1L258.8 172.6L257.5 171.8L256.6 171L256.2 170"/><path class="iso-line iso-edge" data-tone="mid" d="M256.2 170L256.2 169L256.8 168.1L257.9 167.2L259.3 166.6L261.1 166.1L263 165.9L265 166L266.9 166.3L268.5 166.8L269.9 167.5L270.8 168.4L271.2 169.3M271.2 176.2L271.1 177.1L270.5 178.1L269.4 178.9L268 179.6L266.2 180L264.3 180.2L262.4 180.2L260.5 179.9L258.8 179.4L257.5 178.6L256.6 177.8L256.2 176.8M256.2 170L256.2 176.8M271.2 169.3L271.2 176.2"/></g><path class="iso-line" data-tone="lo" d="M269.4 178.4L269.4 172.6M267.7 179.1L267.7 173.4M265.5 179.6L265.5 173.9M263.1 179.7L263.1 174M260.8 179.4L260.8 173.7M258.8 178.8L258.8 173.1M257.3 177.9L257.3 172.2M256.3 176.8L256.3 171.1M270.7 177.4L270.7 171.6"/><g class="iso-solid"><path class="iso-fill" d="M251.8 138.9L251.8 137.7L252.3 136.6L253.2 135.5L254.5 134.5L256.2 133.7L258.2 133.1L260.3 132.6L262.6 132.4L265 132.4L267.3 132.7L269.4 133.1L271.3 133.8L273 134.6L274.3 135.6L275.1 136.7L275.6 137.8L275.6 169.2L275.5 170.3L275.1 171.5L274.1 172.5L272.8 173.5L271.1 174.3L269.2 175L267 175.4L264.7 175.6L262.4 175.6L260.1 175.4L257.9 174.9L256 174.2L254.3 173.4L253.1 172.4L252.2 171.3L251.8 170.2Z"/><path class="iso-shade" data-shade="0" d="M272.8 173.5L271.1 174.3L271.1 143L272.8 142.2ZM271.1 174.3L269.2 175L269.2 143.7L271.1 143ZM275.6 169.2L275.5 170.3L275.5 139L275.6 137.8ZM275.5 170.3L275.1 171.5L275.1 140.2L275.5 139ZM275.1 171.5L274.1 172.5L274.1 141.2L275.1 140.2ZM274.1 172.5L272.8 173.5L272.8 142.2L274.1 141.2Z"/><path class="iso-shade" data-shade="1" d="M269.2 175L267 175.4L267 144.1L269.2 143.7ZM267 175.4L264.7 175.6L264.7 144.3L267 144.1Z"/><path class="iso-shade" data-shade="2" d="M264.7 175.6L262.4 175.6L262.4 144.3L264.7 144.3ZM262.4 175.6L260.1 175.4L260.1 144.1L262.4 144.3ZM260.1 175.4L257.9 174.9L257.9 143.6L260.1 144.1Z"/><path class="iso-shade" data-shade="3" d="M257.9 174.9L256 174.2L256 142.9L257.9 143.6ZM256 174.2L254.3 173.4L254.3 142.1L256 142.9ZM254.3 173.4L253.1 172.4L253.1 141.1L254.3 142.1ZM253.1 172.4L252.2 171.3L252.2 140L253.1 141.1ZM252.2 171.3L251.8 170.2L251.8 138.9L252.2 140Z"/><path class="iso-top" d="M272.8 142.2L271.1 143L269.2 143.7L267 144.1L264.7 144.3L262.4 144.3L260.1 144.1L257.9 143.6L256 142.9L254.3 142.1L253.1 141.1L252.2 140L251.8 138.9L251.8 137.7L252.3 136.6L253.2 135.5L254.5 134.5L256.2 133.7L258.2 133.1L260.3 132.6L262.6 132.4L265 132.4L267.3 132.7L269.4 133.1L271.3 133.8L273 134.6L274.3 135.6L275.1 136.7L275.6 137.8L275.5 139L275.1 140.2L274.1 141.2Z"/><path class="iso-line iso-crease" data-tone="lo" d="M275.6 137.8L275.5 139L275.1 140.2L274.1 141.2L272.8 142.2L271.1 143L269.2 143.7L267 144.1L264.7 144.3L262.4 144.3L260.1 144.1L257.9 143.6L256 142.9L254.3 142.1L253.1 141.1L252.2 140L251.8 138.9"/><path class="iso-line iso-edge" data-tone="hi" d="M251.8 138.9L251.8 137.7L252.3 136.6L253.2 135.5L254.5 134.5L256.2 133.7L258.2 133.1L260.3 132.6L262.6 132.4L265 132.4L267.3 132.7L269.4 133.1L271.3 133.8L273 134.6L274.3 135.6L275.1 136.7L275.6 137.8M275.6 169.2L275.5 170.3L275.1 171.5L274.1 172.5L272.8 173.5L271.1 174.3L269.2 175L267 175.4L264.7 175.6L262.4 175.6L260.1 175.4L257.9 174.9L256 174.2L254.3 173.4L253.1 172.4L252.2 171.3L251.8 170.2M251.8 138.9L251.8 170.2M275.6 137.8L275.6 169.2"/></g><g class="iso-solid"><path class="iso-fill" d="M248.9 117.2L249 115.8L249.6 114.3L250.7 113L252.3 111.8L254.4 110.8L256.8 110L259.5 109.5L262.4 109.2L265.3 109.2L268.1 109.5L270.8 110.1L273.2 110.9L275.2 111.9L276.8 113.2L277.9 114.5L278.4 115.9L278.4 137.7L278.4 139.2L277.8 140.6L276.6 141.9L275 143.1L272.9 144.1L270.5 144.9L267.8 145.4L265 145.7L262.1 145.7L259.2 145.4L256.6 144.8L254.2 144L252.1 143L250.6 141.8L249.5 140.4L248.9 139Z"/><path class="iso-shade" data-shade="0" d="M275 143.1L272.9 144.1L272.9 122.3L275 121.3ZM272.9 144.1L270.5 144.9L270.5 123.1L272.9 122.3ZM278.4 137.7L278.4 139.2L278.4 117.4L278.4 115.9ZM278.4 139.2L277.8 140.6L277.8 118.8L278.4 117.4ZM277.8 140.6L276.6 141.9L276.6 120.1L277.8 118.8ZM276.6 141.9L275 143.1L275 121.3L276.6 120.1Z"/><path class="iso-shade" data-shade="1" d="M270.5 144.9L267.8 145.4L267.8 123.7L270.5 123.1ZM267.8 145.4L265 145.7L265 123.9L267.8 123.7Z"/><path class="iso-shade" data-shade="2" d="M265 145.7L262.1 145.7L262.1 123.9L265 123.9ZM262.1 145.7L259.2 145.4L259.2 123.6L262.1 123.9ZM259.2 145.4L256.6 144.8L256.6 123L259.2 123.6Z"/><path class="iso-shade" data-shade="3" d="M256.6 144.8L254.2 144L254.2 122.2L256.6 123ZM254.2 144L252.1 143L252.1 121.2L254.2 122.2ZM252.1 143L250.6 141.8L250.6 120L252.1 121.2ZM250.6 141.8L249.5 140.4L249.5 118.6L250.6 120ZM249.5 140.4L248.9 139L248.9 117.2L249.5 118.6Z"/><path class="iso-top" d="M275 121.3L272.9 122.3L270.5 123.1L267.8 123.7L265 123.9L262.1 123.9L259.2 123.6L256.6 123L254.2 122.2L252.1 121.2L250.6 120L249.5 118.6L248.9 117.2L249 115.8L249.6 114.3L250.7 113L252.3 111.8L254.4 110.8L256.8 110L259.5 109.5L262.4 109.2L265.3 109.2L268.1 109.5L270.8 110.1L273.2 110.9L275.2 111.9L276.8 113.2L277.9 114.5L278.4 115.9L278.4 117.4L277.8 118.8L276.6 120.1Z"/><path class="iso-line iso-crease" data-tone="faint" d="M278.4 115.9L278.4 117.4L277.8 118.8L276.6 120.1L275 121.3L272.9 122.3L270.5 123.1L267.8 123.7L265 123.9L262.1 123.9L259.2 123.6L256.6 123L254.2 122.2L252.1 121.2L250.6 120L249.5 118.6L248.9 117.2"/><path class="iso-line iso-bevel" data-tone="faint" d="M278.4 115.9L277.4 117.3L276.9 118.6L275.8 119.9L274.3 121L272.3 122L270.1 122.7L267.5 123.2L264.9 123.5L262.2 123.4L259.5 123.2L257 122.6L254.8 121.9L252.9 120.9L251.4 119.8L250.4 118.5L248.9 117.2"/><path class="iso-line" data-tone="faint" d="M278.4 132.9L278.3 134.1L277.7 135.2L276.8 136.3L275.6 137.3L274.1 138.1L272.4 138.9L270.4 139.5L268.2 139.9L266 140.2L263.7 140.3L261.4 140.2L259.1 139.9L257 139.5L255 138.9L253.2 138.1L251.7 137.3L250.5 136.3L249.6 135.2L249.1 134.1L248.9 132.9M278.4 122L278.3 123.2L277.7 124.3L276.8 125.4L275.6 126.4L274.1 127.2L272.4 128L270.4 128.6L268.2 129L266 129.3L263.7 129.4L261.4 129.3L259.1 129L257 128.6L255 128L253.2 127.2L251.7 126.4L250.5 125.4L249.6 124.3L249.1 123.2L248.9 122"/><path class="iso-line iso-edge" data-tone="mid" d="M248.9 117.2L249 115.8L249.6 114.3L250.7 113L252.3 111.8L254.4 110.8L256.8 110L259.5 109.5L262.4 109.2L265.3 109.2L268.1 109.5L270.8 110.1L273.2 110.9L275.2 111.9L276.8 113.2L277.9 114.5L278.4 115.9M278.4 137.7L278.4 139.2L277.8 140.6L276.6 141.9L275 143.1L272.9 144.1L270.5 144.9L267.8 145.4L265 145.7L262.1 145.7L259.2 145.4L256.6 144.8L254.2 144L252.1 143L250.6 141.8L249.5 140.4L248.9 139M248.9 117.2L248.9 139M278.4 115.9L278.4 137.7"/></g><g class="iso-solid"><path class="iso-fill" d="M251.8 106.2L251.8 105L252.3 103.9L253.2 102.8L254.5 101.8L256.2 101L258.2 100.4L260.3 99.9L262.6 99.7L265 99.7L267.3 100L269.4 100.4L271.3 101.1L273 101.9L274.3 102.9L275.1 104L275.6 105.2L275.6 116L275.5 117.2L275.1 118.4L274.1 119.4L272.8 120.4L271.1 121.2L269.2 121.9L267 122.3L264.7 122.5L262.4 122.5L260.1 122.3L257.9 121.8L256 121.1L254.3 120.3L253.1 119.3L252.2 118.2L251.8 117.1Z"/><path class="iso-shade" data-shade="0" d="M272.8 120.4L271.1 121.2L271.1 110.3L272.8 109.5ZM271.1 121.2L269.2 121.9L269.2 111L271.1 110.3ZM275.6 116L275.5 117.2L275.5 106.3L275.6 105.2ZM275.5 117.2L275.1 118.4L275.1 107.5L275.5 106.3ZM275.1 118.4L274.1 119.4L274.1 108.5L275.1 107.5ZM274.1 119.4L272.8 120.4L272.8 109.5L274.1 108.5Z"/><path class="iso-shade" data-shade="1" d="M269.2 121.9L267 122.3L267 111.4L269.2 111ZM267 122.3L264.7 122.5L264.7 111.6L267 111.4Z"/><path class="iso-shade" data-shade="2" d="M264.7 122.5L262.4 122.5L262.4 111.6L264.7 111.6ZM262.4 122.5L260.1 122.3L260.1 111.4L262.4 111.6ZM260.1 122.3L257.9 121.8L257.9 110.9L260.1 111.4Z"/><path class="iso-shade" data-shade="3" d="M257.9 121.8L256 121.1L256 110.3L257.9 110.9ZM256 121.1L254.3 120.3L254.3 109.4L256 110.3ZM254.3 120.3L253.1 119.3L253.1 108.4L254.3 109.4ZM253.1 119.3L252.2 118.2L252.2 107.3L253.1 108.4ZM252.2 118.2L251.8 117.1L251.8 106.2L252.2 107.3Z"/><path class="iso-top" d="M272.8 109.5L271.1 110.3L269.2 111L267 111.4L264.7 111.6L262.4 111.6L260.1 111.4L257.9 110.9L256 110.3L254.3 109.4L253.1 108.4L252.2 107.3L251.8 106.2L251.8 105L252.3 103.9L253.2 102.8L254.5 101.8L256.2 101L258.2 100.4L260.3 99.9L262.6 99.7L265 99.7L267.3 100L269.4 100.4L271.3 101.1L273 101.9L274.3 102.9L275.1 104L275.6 105.2L275.5 106.3L275.1 107.5L274.1 108.5Z"/><path class="iso-line iso-crease" data-tone="lo" d="M275.6 105.2L275.5 106.3L275.1 107.5L274.1 108.5L272.8 109.5L271.1 110.3L269.2 111L267 111.4L264.7 111.6L262.4 111.6L260.1 111.4L257.9 110.9L256 110.3L254.3 109.4L253.1 108.4L252.2 107.3L251.8 106.2"/><path class="iso-line iso-edge" data-tone="hi" d="M251.8 106.2L251.8 105L252.3 103.9L253.2 102.8L254.5 101.8L256.2 101L258.2 100.4L260.3 99.9L262.6 99.7L265 99.7L267.3 100L269.4 100.4L271.3 101.1L273 101.9L274.3 102.9L275.1 104L275.6 105.2M275.6 116L275.5 117.2L275.1 118.4L274.1 119.4L272.8 120.4L271.1 121.2L269.2 121.9L267 122.3L264.7 122.5L262.4 122.5L260.1 122.3L257.9 121.8L256 121.1L254.3 120.3L253.1 119.3L252.2 118.2L251.8 117.1M251.8 106.2L251.8 117.1M275.6 105.2L275.6 116"/></g><g class="iso-solid"><path class="iso-fill" d="M254.3 100.6L254.3 99.7L254.7 98.8L255.4 98L256.4 97.2L257.8 96.6L259.3 96L261 95.7L262.8 95.5L264.7 95.5L266.5 95.7L268.2 96.1L269.7 96.6L271 97.3L272 98.1L272.7 98.9L273.1 99.8L273.1 105.3L273 106.2L272.7 107.1L271.9 107.9L270.9 108.7L269.6 109.4L268 109.9L266.3 110.2L264.5 110.4L262.6 110.4L260.8 110.2L259.1 109.8L257.6 109.3L256.3 108.6L255.3 107.9L254.6 107L254.3 106.1Z"/><path class="iso-shade" data-shade="0" d="M270.9 108.7L269.6 109.4L269.6 103.9L270.9 103.3ZM269.6 109.4L268 109.9L268 104.4L269.6 103.9ZM273.1 105.3L273 106.2L273 100.7L273.1 99.8ZM273 106.2L272.7 107.1L272.7 101.6L273 100.7ZM272.7 107.1L271.9 107.9L271.9 102.5L272.7 101.6ZM271.9 107.9L270.9 108.7L270.9 103.3L271.9 102.5Z"/><path class="iso-shade" data-shade="1" d="M268 109.9L266.3 110.2L266.3 104.8L268 104.4ZM266.3 110.2L264.5 110.4L264.5 104.9L266.3 104.8Z"/><path class="iso-shade" data-shade="2" d="M264.5 110.4L262.6 110.4L262.6 104.9L264.5 104.9ZM262.6 110.4L260.8 110.2L260.8 104.7L262.6 104.9ZM260.8 110.2L259.1 109.8L259.1 104.4L260.8 104.7Z"/><path class="iso-shade" data-shade="3" d="M259.1 109.8L257.6 109.3L257.6 103.8L259.1 104.4ZM257.6 109.3L256.3 108.6L256.3 103.2L257.6 103.8ZM256.3 108.6L255.3 107.9L255.3 102.4L256.3 103.2ZM255.3 107.9L254.6 107L254.6 101.5L255.3 102.4ZM254.6 107L254.3 106.1L254.3 100.6L254.6 101.5Z"/><path class="iso-top" d="M270.9 103.3L269.6 103.9L268 104.4L266.3 104.8L264.5 104.9L262.6 104.9L260.8 104.7L259.1 104.4L257.6 103.8L256.3 103.2L255.3 102.4L254.6 101.5L254.3 100.6L254.3 99.7L254.7 98.8L255.4 98L256.4 97.2L257.8 96.6L259.3 96L261 95.7L262.8 95.5L264.7 95.5L266.5 95.7L268.2 96.1L269.7 96.6L271 97.3L272 98.1L272.7 98.9L273.1 99.8L273 100.7L272.7 101.6L271.9 102.5Z"/><path class="iso-line iso-crease" data-tone="faint" d="M273.1 99.8L273 100.7L272.7 101.6L271.9 102.5L270.9 103.3L269.6 103.9L268 104.4L266.3 104.8L264.5 104.9L262.6 104.9L260.8 104.7L259.1 104.4L257.6 103.8L256.3 103.2L255.3 102.4L254.6 101.5L254.3 100.6"/><path class="iso-line iso-bevel" data-tone="faint" d="M273.1 99.8L272.4 100.7L272.1 101.6L271.4 102.3L270.4 103.1L269.2 103.7L267.7 104.1L266.1 104.5L264.4 104.6L262.7 104.6L261 104.4L259.4 104.1L258 103.6L256.8 103L255.9 102.3L255.2 101.5L254.3 100.6"/><path class="iso-line iso-edge" data-tone="mid" d="M254.3 100.6L254.3 99.7L254.7 98.8L255.4 98L256.4 97.2L257.8 96.6L259.3 96L261 95.7L262.8 95.5L264.7 95.5L266.5 95.7L268.2 96.1L269.7 96.6L271 97.3L272 98.1L272.7 98.9L273.1 99.8M273.1 105.3L273 106.2L272.7 107.1L271.9 107.9L270.9 108.7L269.6 109.4L268 109.9L266.3 110.2L264.5 110.4L262.6 110.4L260.8 110.2L259.1 109.8L257.6 109.3L256.3 108.6L255.3 107.9L254.6 107L254.3 106.1M254.3 100.6L254.3 106.1M273.1 99.8L273.1 105.3"/></g><path class="iso-line" data-tone="lo" d="M270.9 108.2L270.9 103.8M269.4 108.9L269.4 104.5M267.5 109.4L267.5 105.1M265.5 109.8L265.5 105.4M263.4 109.8L263.4 105.5M261.3 109.7L261.3 105.3M259.4 109.3L259.4 105M257.6 108.7L257.6 104.4M256.1 108L256.1 103.6M255.1 107.1L255.1 102.7M254.4 106.1L254.4 101.7M272.8 106.3L272.8 101.9M272.1 107.3L272.1 102.9"/><path class="iso-line" data-tone="lo" d="M267.8 101.9L266.5 102.5L265 102.8L263.3 102.9L261.7 102.7L260.2 102.3L259.1 101.6L258.5 100.9L258.3 100L258.7 99.2L259.6 98.5L260.8 98L262.4 97.6L264 97.6L265.7 97.8L267.1 98.2L268.2 98.8L268.9 99.6L269 100.4L268.6 101.2Z"/><g class="iso-dots" data-tone="mid"><circle cx="263.7" cy="100.2" r="0.5"/></g><g class="iso-dots" data-tone="mid"><circle cx="264.9" cy="134.7" r="0.45"/></g><g class="iso-solid" data-lit=""><path class="iso-fill" d="M261.3 176.3L261.9 175.7L262.9 175.4L264.1 175.3L265.2 175.6L265.9 176.1L266 176.7L266 190L265.5 190.6L264.5 190.9L263.3 191L262.2 190.7L261.5 190.2L261.3 189.6Z"/><path class="iso-shade" data-shade="0" d="M265.5 190.6L264.5 190.9L264.5 177.6L265.5 177.2ZM266 190L265.5 190.6L265.5 177.2L266 176.7Z"/><path class="iso-shade" data-shade="1" d="M264.5 190.9L263.3 191L263.3 177.6L264.5 177.6Z"/><path class="iso-shade" data-shade="2" d="M263.3 191L262.2 190.7L262.2 177.4L263.3 177.6Z"/><path class="iso-shade" data-shade="3" d="M262.2 190.7L261.5 190.2L261.5 176.9L262.2 177.4ZM261.5 190.2L261.3 189.6L261.3 176.3L261.5 176.9Z"/><path class="iso-top" d="M265.5 177.2L264.5 177.6L263.3 177.6L262.2 177.4L261.5 176.9L261.3 176.3L261.9 175.7L262.9 175.4L264.1 175.3L265.2 175.6L265.9 176.1L266 176.7Z"/><path class="iso-line iso-crease" data-tone="faint" d="M266 176.7L265.5 177.2L264.5 177.6L263.3 177.6L262.2 177.4L261.5 176.9L261.3 176.3"/><path class="iso-line iso-edge" data-tone="hi" d="M261.3 176.3L261.9 175.7L262.9 175.4L264.1 175.3L265.2 175.6L265.9 176.1L266 176.7M266 190L265.5 190.6L264.5 190.9L263.3 191L262.2 190.7L261.5 190.2L261.3 189.6M261.3 176.3L261.3 189.6M266 176.7L266 190"/></g></g></g><g class="iso-solid"><path class="iso-fill" d="M82.7 212.5L83.2 211.9L94.1 205.4L95.2 205L96.5 205L97.7 205.2L110.7 210.7L111.4 211.2L111.5 211.9L111.5 230.9L111 231.5L100.1 238L99 238.4L97.7 238.5L96.5 238.2L83.5 232.7L82.8 232.2L82.7 231.6Z"/><path class="iso-shade" data-shade="0" d="M111.5 230.9L111 231.5L111 212.5L111.5 211.9ZM111 231.5L100.1 238L100.1 219L111 212.5ZM100.1 238L99 238.4L99 219.3L100.1 219Z"/><path class="iso-shade" data-shade="1" d="M99 238.4L97.7 238.5L97.7 219.4L99 219.3Z"/><path class="iso-shade" data-shade="2" d="M97.7 238.5L96.5 238.2L96.5 219.1L97.7 219.4Z"/><path class="iso-shade" data-shade="3" d="M96.5 238.2L83.5 232.7L83.5 213.7L96.5 219.1ZM83.5 232.7L82.8 232.2L82.8 213.1L83.5 213.7ZM82.8 232.2L82.7 231.6L82.7 212.5L82.8 213.1Z"/><path class="iso-top" d="M110.7 210.7L111.4 211.2L111.5 211.9L111 212.5L100.1 219L99 219.3L97.7 219.4L96.5 219.1L83.5 213.7L82.8 213.1L82.7 212.5L83.2 211.9L94.1 205.4L95.2 205L96.5 205L97.7 205.2Z"/><path class="iso-line iso-crease" data-tone="faint" d="M111.5 211.9L111 212.5L100.1 219L99 219.3L97.7 219.4L96.5 219.1L83.5 213.7L82.8 213.1L82.7 212.5"/><path class="iso-line iso-bevel" data-tone="faint" d="M111.5 211.9L110.2 212.2L99.4 218.6L98.7 218.9L97.9 218.9L97 218.7L84.2 213.4L83.7 213L82.7 212.5"/><path class="iso-line" data-tone="faint" d="M111.5 225.2L111 225.8L100.1 232.3L99 232.7L97.7 232.7L96.5 232.5L83.5 227L82.8 226.5L82.7 225.8M111.5 217.6L111 218.2L100.1 224.7L99 225.1L97.7 225.1L96.5 224.8L83.5 219.4L82.8 218.9L82.7 218.2"/><path class="iso-line iso-edge" data-tone="mid" d="M82.7 212.5L83.2 211.9L94.1 205.4L95.2 205L96.5 205L97.7 205.2L110.7 210.7L111.4 211.2L111.5 211.9M111.5 230.9L111 231.5L100.1 238L99 238.4L97.7 238.5L96.5 238.2L83.5 232.7L82.8 232.2L82.7 231.6M111.5 211.9L111.5 230.9M82.7 212.5L82.7 231.6"/></g><g class="iso-dots" data-tone="mid"><circle cx="96.2" cy="206.9" r="0.45"/><circle cx="107.7" cy="211.7" r="0.45"/><circle cx="86.5" cy="212.6" r="0.45"/><circle cx="98" cy="217.5" r="0.45"/></g><g class="iso-solid"><path class="iso-fill" d="M246.5 281.2L247 280.6L257.9 274.1L259 273.7L260.3 273.7L261.5 274L274.5 279.4L275.2 280L275.4 280.6L275.4 299.7L274.8 300.3L263.9 306.8L262.8 307.1L261.5 307.2L260.3 306.9L247.3 301.5L246.6 300.9L246.5 300.3Z"/><path class="iso-shade" data-shade="0" d="M275.4 299.7L274.8 300.3L274.8 281.2L275.4 280.6ZM274.8 300.3L263.9 306.8L263.9 287.7L274.8 281.2ZM263.9 306.8L262.8 307.1L262.8 288.1L263.9 287.7Z"/><path class="iso-shade" data-shade="1" d="M262.8 307.1L261.5 307.2L261.5 288.1L262.8 288.1Z"/><path class="iso-shade" data-shade="2" d="M261.5 307.2L260.3 306.9L260.3 287.9L261.5 288.1Z"/><path class="iso-shade" data-shade="3" d="M260.3 306.9L247.3 301.5L247.3 282.4L260.3 287.9ZM247.3 301.5L246.6 300.9L246.6 281.9L247.3 282.4ZM246.6 300.9L246.5 300.3L246.5 281.2L246.6 281.9Z"/><path class="iso-top" d="M274.5 279.4L275.2 280L275.4 280.6L274.8 281.2L263.9 287.7L262.8 288.1L261.5 288.1L260.3 287.9L247.3 282.4L246.6 281.9L246.5 281.2L247 280.6L257.9 274.1L259 273.7L260.3 273.7L261.5 274Z"/><path class="iso-line iso-crease" data-tone="faint" d="M275.4 280.6L274.8 281.2L263.9 287.7L262.8 288.1L261.5 288.1L260.3 287.9L247.3 282.4L246.6 281.9L246.5 281.2"/><path class="iso-line iso-bevel" data-tone="faint" d="M275.4 280.6L274 280.9L263.2 287.3L262.5 287.6L261.7 287.7L260.8 287.5L248 282.1L247.5 281.7L246.5 281.2"/><path class="iso-line" data-tone="faint" d="M275.4 293.9L274.8 294.5L263.9 301L262.8 301.4L261.5 301.5L260.3 301.2L247.3 295.7L246.6 295.2L246.5 294.6M275.4 286.3L274.8 286.9L263.9 293.4L262.8 293.8L261.5 293.8L260.3 293.6L247.3 288.1L246.6 287.6L246.5 286.9"/><path class="iso-line iso-edge" data-tone="mid" d="M246.5 281.2L247 280.6L257.9 274.1L259 273.7L260.3 273.7L261.5 274L274.5 279.4L275.2 280L275.4 280.6M275.4 299.7L274.8 300.3L263.9 306.8L262.8 307.1L261.5 307.2L260.3 306.9L247.3 301.5L246.6 300.9L246.5 300.3M275.4 280.6L275.4 299.7M246.5 281.2L246.5 300.3"/></g><g class="iso-dots" data-tone="mid"><circle cx="260" cy="275.6" r="0.45"/><circle cx="271.5" cy="280.4" r="0.45"/><circle cx="250.3" cy="281.4" r="0.45"/><circle cx="261.8" cy="286.2" r="0.45"/></g><path class="iso-halo" d="M342.5 303.2L342.5 302.8L342.7 302.3L343.1 301.9L343.6 301.5L384 277.4L384.7 277.1L385.5 276.8L386.3 276.7L387.2 276.6L388.2 276.6L389.1 276.7L389.9 276.9L390.7 277.1L462.9 307.4L463.6 307.8L464.1 308.2L464.4 308.6L464.6 309L464.6 314.5L464.6 315L464.4 315.4L464 315.8L463.5 316.2L423.1 340.3L422.4 340.6L421.7 340.9L420.8 341.1L419.9 341.1L419 341.1L418.1 341L417.2 340.9L416.5 340.6L344.2 310.3L343.5 309.9L343 309.6L342.7 309.1L342.5 308.7Z"/><g class="iso-solid"><path class="iso-fill" d="M384.2 285.9L384.3 285L385.1 284.2L386.5 283.7L388.3 283.5L390.1 283.7L391.5 284.3L392.2 285.1L392.2 287.3L392.2 288.2L391.4 289L389.9 289.6L388.1 289.7L386.4 289.5L385 288.9L384.2 288.1Z"/><path class="iso-shade" data-shade="0" d="M391.4 289L389.9 289.6L389.9 287.4L391.4 286.8ZM392.2 287.3L392.2 288.2L392.2 286L392.2 285.1ZM392.2 288.2L391.4 289L391.4 286.8L392.2 286Z"/><path class="iso-shade" data-shade="1" d="M389.9 289.6L388.1 289.7L388.1 287.6L389.9 287.4Z"/><path class="iso-shade" data-shade="2" d="M388.1 289.7L386.4 289.5L386.4 287.3L388.1 287.6Z"/><path class="iso-shade" data-shade="3" d="M386.4 289.5L385 288.9L385 286.8L386.4 287.3ZM385 288.9L384.2 288.1L384.2 285.9L385 286.8Z"/><path class="iso-top" d="M391.4 286.8L389.9 287.4L388.1 287.6L386.4 287.3L385 286.8L384.2 285.9L384.3 285L385.1 284.2L386.5 283.7L388.3 283.5L390.1 283.7L391.5 284.3L392.2 285.1L392.2 286Z"/><path class="iso-line iso-crease" data-tone="faint" d="M392.2 285.1L392.2 286L391.4 286.8L389.9 287.4L388.1 287.6L386.4 287.3L385 286.8L384.2 285.9"/><path class="iso-line iso-edge" data-tone="lo" d="M384.2 285.9L384.3 285L385.1 284.2L386.5 283.7L388.3 283.5L390.1 283.7L391.5 284.3L392.2 285.1M392.2 287.3L392.2 288.2L391.4 289L389.9 289.6L388.1 289.7L386.4 289.5L385 288.9L384.2 288.1M384.2 285.9L384.2 288.1M392.2 285.1L392.2 287.3"/></g><g class="iso-solid"><path class="iso-fill" d="M349.9 306.4L349.9 305.5L350.7 304.7L352.2 304.1L354 304L355.7 304.2L357.1 304.8L357.9 305.6L357.9 307.8L357.8 308.7L357 309.5L355.5 310L353.8 310.2L352 310L350.6 309.4L349.9 308.6Z"/><path class="iso-shade" data-shade="0" d="M357 309.5L355.5 310L355.5 307.9L357 307.3ZM357.9 307.8L357.8 308.7L357.8 306.5L357.9 305.6ZM357.8 308.7L357 309.5L357 307.3L357.8 306.5Z"/><path class="iso-shade" data-shade="1" d="M355.5 310L353.8 310.2L353.8 308L355.5 307.9Z"/><path class="iso-shade" data-shade="2" d="M353.8 310.2L352 310L352 307.8L353.8 308Z"/><path class="iso-shade" data-shade="3" d="M352 310L350.6 309.4L350.6 307.2L352 307.8ZM350.6 309.4L349.9 308.6L349.9 306.4L350.6 307.2Z"/><path class="iso-top" d="M357 307.3L355.5 307.9L353.8 308L352 307.8L350.6 307.2L349.9 306.4L349.9 305.5L350.7 304.7L352.2 304.1L354 304L355.7 304.2L357.1 304.8L357.9 305.6L357.8 306.5Z"/><path class="iso-line iso-crease" data-tone="faint" d="M357.9 305.6L357.8 306.5L357 307.3L355.5 307.9L353.8 308L352 307.8L350.6 307.2L349.9 306.4"/><path class="iso-line iso-edge" data-tone="lo" d="M349.9 306.4L349.9 305.5L350.7 304.7L352.2 304.1L354 304L355.7 304.2L357.1 304.8L357.9 305.6M357.9 307.8L357.8 308.7L357 309.5L355.5 310L353.8 310.2L352 310L350.6 309.4L349.9 308.6M349.9 306.4L349.9 308.6M357.9 305.6L357.9 307.8"/></g><g class="iso-solid"><path class="iso-fill" d="M449.3 313.2L449.3 312.3L450.1 311.5L451.6 310.9L453.4 310.8L455.1 311L456.5 311.6L457.3 312.4L457.3 314.6L457.2 315.5L456.4 316.3L454.9 316.9L453.2 317L451.4 316.8L450 316.2L449.3 315.4Z"/><path class="iso-shade" data-shade="0" d="M456.4 316.3L454.9 316.9L454.9 314.7L456.4 314.1ZM457.3 314.6L457.2 315.5L457.2 313.3L457.3 312.4ZM457.2 315.5L456.4 316.3L456.4 314.1L457.2 313.3Z"/><path class="iso-shade" data-shade="1" d="M454.9 316.9L453.2 317L453.2 314.9L454.9 314.7Z"/><path class="iso-shade" data-shade="2" d="M453.2 317L451.4 316.8L451.4 314.6L453.2 314.9Z"/><path class="iso-shade" data-shade="3" d="M451.4 316.8L450 316.2L450 314L451.4 314.6ZM450 316.2L449.3 315.4L449.3 313.2L450 314Z"/><path class="iso-top" d="M456.4 314.1L454.9 314.7L453.2 314.9L451.4 314.6L450 314L449.3 313.2L449.3 312.3L450.1 311.5L451.6 310.9L453.4 310.8L455.1 311L456.5 311.6L457.3 312.4L457.2 313.3Z"/><path class="iso-line iso-crease" data-tone="faint" d="M457.3 312.4L457.2 313.3L456.4 314.1L454.9 314.7L453.2 314.9L451.4 314.6L450 314L449.3 313.2"/><path class="iso-line iso-edge" data-tone="lo" d="M449.3 313.2L449.3 312.3L450.1 311.5L451.6 310.9L453.4 310.8L455.1 311L456.5 311.6L457.3 312.4M457.3 314.6L457.2 315.5L456.4 316.3L454.9 316.9L453.2 317L451.4 316.8L450 316.2L449.3 315.4M449.3 313.2L449.3 315.4M457.3 312.4L457.3 314.6"/></g><g class="iso-solid"><path class="iso-fill" d="M414.9 333.7L414.9 332.8L415.8 332L417.2 331.4L419 331.2L420.8 331.5L422.2 332.1L422.9 332.9L422.9 335.1L422.9 336L422 336.8L420.6 337.3L418.8 337.5L417 337.3L415.6 336.7L414.9 335.9Z"/><path class="iso-shade" data-shade="0" d="M422 336.8L420.6 337.3L420.6 335.2L422 334.6ZM422.9 335.1L422.9 336L422.9 333.8L422.9 332.9ZM422.9 336L422 336.8L422 334.6L422.9 333.8Z"/><path class="iso-shade" data-shade="1" d="M420.6 337.3L418.8 337.5L418.8 335.3L420.6 335.2Z"/><path class="iso-shade" data-shade="2" d="M418.8 337.5L417 337.3L417 335.1L418.8 335.3Z"/><path class="iso-shade" data-shade="3" d="M417 337.3L415.6 336.7L415.6 334.5L417 335.1ZM415.6 336.7L414.9 335.9L414.9 333.7L415.6 334.5Z"/><path class="iso-top" d="M422 334.6L420.6 335.2L418.8 335.3L417 335.1L415.6 334.5L414.9 333.7L414.9 332.8L415.8 332L417.2 331.4L419 331.2L420.8 331.5L422.2 332.1L422.9 332.9L422.9 333.8Z"/><path class="iso-line iso-crease" data-tone="faint" d="M422.9 332.9L422.9 333.8L422 334.6L420.6 335.2L418.8 335.3L417 335.1L415.6 334.5L414.9 333.7"/><path class="iso-line iso-edge" data-tone="lo" d="M414.9 333.7L414.9 332.8L415.8 332L417.2 331.4L419 331.2L420.8 331.5L422.2 332.1L422.9 332.9M422.9 335.1L422.9 336L422 336.8L420.6 337.3L418.8 337.5L417 337.3L415.6 336.7L414.9 335.9M414.9 333.7L414.9 335.9M422.9 332.9L422.9 335.1"/></g><g class="iso-solid"><path class="iso-fill" d="M342.5 276L342.7 275.1L343.6 274.3L384 250.2L385.5 249.6L387.2 249.4L389.1 249.5L390.7 249.9L462.9 280.2L464.1 280.9L464.6 281.8L464.6 312.3L464.4 313.2L463.5 314L423.1 338.1L421.7 338.7L419.9 339L418.1 338.9L416.5 338.4L344.2 308.1L343 307.4L342.5 306.5Z"/><path class="iso-shade" data-shade="0" d="M464.6 312.3L464.4 313.2L464.4 282.7L464.6 281.8ZM464.4 313.2L463.5 314L463.5 283.5L464.4 282.7ZM463.5 314L423.1 338.1L423.1 307.6L463.5 283.5ZM423.1 338.1L421.7 338.7L421.7 308.2L423.1 307.6Z"/><path class="iso-shade" data-shade="1" d="M421.7 338.7L419.9 339L419.9 308.5L421.7 308.2Z"/><path class="iso-shade" data-shade="2" d="M419.9 339L418.1 338.9L418.1 308.4L419.9 308.5ZM418.1 338.9L416.5 338.4L416.5 307.9L418.1 308.4Z"/><path class="iso-shade" data-shade="3" d="M416.5 338.4L344.2 308.1L344.2 277.6L416.5 307.9ZM344.2 308.1L343 307.4L343 276.9L344.2 277.6ZM343 307.4L342.5 306.5L342.5 276L343 276.9Z"/><path class="iso-top" d="M462.9 280.2L464.1 280.9L464.6 281.8L464.4 282.7L463.5 283.5L423.1 307.6L421.7 308.2L419.9 308.5L418.1 308.4L416.5 307.9L344.2 277.6L343 276.9L342.5 276L342.7 275.1L343.6 274.3L384 250.2L385.5 249.6L387.2 249.4L389.1 249.5L390.7 249.9Z"/><path class="iso-line iso-crease" data-tone="faint" d="M464.6 281.8L464.4 282.7L463.5 283.5L423.1 307.6L421.7 308.2L419.9 308.5L418.1 308.4L416.5 307.9L344.2 277.6L343 276.9L342.5 276"/><path class="iso-line iso-bevel" data-tone="faint" d="M464.6 281.8L462.9 282.5L462.2 283.1L422 307.1L420.9 307.5L419.8 307.7L418.5 307.6L417.3 307.3L345.3 277L344.4 276.5L342.5 276"/><path class="iso-line" data-tone="faint" d="M464.6 303.6L464.4 304.5L463.5 305.3L423.1 329.4L421.7 330L419.9 330.2L418.1 330.1L416.5 329.7L344.2 299.4L343 298.7L342.5 297.8"/><path class="iso-line iso-edge" data-tone="mid" d="M342.5 276L342.7 275.1L343.6 274.3L384 250.2L385.5 249.6L387.2 249.4L389.1 249.5L390.7 249.9L462.9 280.2L464.1 280.9L464.6 281.8M464.6 312.3L464.4 313.2L463.5 314L423.1 338.1L421.7 338.7L419.9 339L418.1 338.9L416.5 338.4L344.2 308.1L343 307.4L342.5 306.5M464.6 281.8L464.6 312.3M342.5 276L342.5 306.5"/></g><g class="iso-solid"><path class="iso-fill" d="M366.7 266.1L366.9 265.8L388.1 253.2L388.6 253L389.2 253.1L389.7 253.3L390 253.6L390 258L389.8 258.2L368.6 270.9L368 271L367.5 270.9L367 270.7L366.7 270.5Z"/><path class="iso-shade" data-shade="0" d="M390 258L389.8 258.2L389.8 253.9L390 253.6ZM389.8 258.2L368.6 270.9L368.6 266.5L389.8 253.9Z"/><path class="iso-shade" data-shade="1" d="M368.6 270.9L368 271L368 266.7L368.6 266.5Z"/><path class="iso-shade" data-shade="2" d="M368 271L367.5 270.9L367.5 266.6L368 266.7Z"/><path class="iso-shade" data-shade="3" d="M367.5 270.9L367 270.7L367 266.4L367.5 266.6ZM367 270.7L366.7 270.5L366.7 266.1L367 266.4Z"/><path class="iso-top" d="M389.7 253.3L390 253.6L389.8 253.9L368.6 266.5L368 266.7L367.5 266.6L367 266.4L366.7 266.1L366.9 265.8L388.1 253.2L388.6 253L389.2 253.1Z"/><path class="iso-line iso-edge" data-tone="mid" d="M366.7 266.1L366.9 265.8L388.1 253.2L388.6 253L389.2 253.1L389.7 253.3L390 253.6M390 258L389.8 258.2L368.6 270.9L368 271L367.5 270.9L367 270.7L366.7 270.5M390 253.6L390 258M366.7 266.1L366.7 270.5"/></g><g class="iso-solid"><path class="iso-fill" d="M371.8 268.2L371.9 268L393.2 255.3L393.7 255.2L394.3 255.3L394.8 255.5L395 255.7L395 260.1L394.9 260.4L373.6 273L373.1 273.2L372.5 273.1L372 272.9L371.8 272.6Z"/><path class="iso-shade" data-shade="0" d="M395 260.1L394.9 260.4L394.9 256L395 255.7ZM394.9 260.4L373.6 273L373.6 268.7L394.9 256Z"/><path class="iso-shade" data-shade="1" d="M373.6 273L373.1 273.2L373.1 268.8L373.6 268.7Z"/><path class="iso-shade" data-shade="2" d="M373.1 273.2L372.5 273.1L372.5 268.7L373.1 268.8Z"/><path class="iso-shade" data-shade="3" d="M372.5 273.1L372 272.9L372 268.5L372.5 268.7ZM372 272.9L371.8 272.6L371.8 268.2L372 268.5Z"/><path class="iso-top" d="M394.8 255.5L395 255.7L394.9 256L373.6 268.7L373.1 268.8L372.5 268.7L372 268.5L371.8 268.2L371.9 268L393.2 255.3L393.7 255.2L394.3 255.3Z"/><path class="iso-line iso-edge" data-tone="mid" d="M371.8 268.2L371.9 268L393.2 255.3L393.7 255.2L394.3 255.3L394.8 255.5L395 255.7M395 260.1L394.9 260.4L373.6 273L373.1 273.2L372.5 273.1L372 272.9L371.8 272.6M395 255.7L395 260.1M371.8 268.2L371.8 272.6"/></g><g class="iso-solid"><path class="iso-fill" d="M376.8 270.4L377 270.1L398.2 257.4L398.8 257.3L399.3 257.4L399.8 257.6L400.1 257.8L400.1 262.2L399.9 262.5L378.7 275.1L378.2 275.3L377.6 275.2L377.1 275L376.8 274.7Z"/><path class="iso-shade" data-shade="0" d="M400.1 262.2L399.9 262.5L399.9 258.1L400.1 257.8ZM399.9 262.5L378.7 275.1L378.7 270.8L399.9 258.1Z"/><path class="iso-shade" data-shade="1" d="M378.7 275.1L378.2 275.3L378.2 270.9L378.7 270.8Z"/><path class="iso-shade" data-shade="2" d="M378.2 275.3L377.6 275.2L377.6 270.8L378.2 270.9Z"/><path class="iso-shade" data-shade="3" d="M377.6 275.2L377.1 275L377.1 270.6L377.6 270.8ZM377.1 275L376.8 274.7L376.8 270.4L377.1 270.6Z"/><path class="iso-top" d="M399.8 257.6L400.1 257.8L399.9 258.1L378.7 270.8L378.2 270.9L377.6 270.8L377.1 270.6L376.8 270.4L377 270.1L398.2 257.4L398.8 257.3L399.3 257.4Z"/><path class="iso-line iso-edge" data-tone="mid" d="M376.8 270.4L377 270.1L398.2 257.4L398.8 257.3L399.3 257.4L399.8 257.6L400.1 257.8M400.1 262.2L399.9 262.5L378.7 275.1L378.2 275.3L377.6 275.2L377.1 275L376.8 274.7M400.1 257.8L400.1 262.2M376.8 270.4L376.8 274.7"/></g><g class="iso-solid"><path class="iso-fill" d="M381.9 272.5L382.1 272.2L403.3 259.6L403.8 259.4L404.4 259.5L404.9 259.7L405.1 260L405.1 264.3L405 264.6L383.7 277.3L383.2 277.4L382.6 277.3L382.2 277.1L381.9 276.8Z"/><path class="iso-shade" data-shade="0" d="M405.1 264.3L405 264.6L405 260.3L405.1 260ZM405 264.6L383.7 277.3L383.7 272.9L405 260.3Z"/><path class="iso-shade" data-shade="1" d="M383.7 277.3L383.2 277.4L383.2 273L383.7 272.9Z"/><path class="iso-shade" data-shade="2" d="M383.2 277.4L382.6 277.3L382.6 273L383.2 273Z"/><path class="iso-shade" data-shade="3" d="M382.6 277.3L382.2 277.1L382.2 272.8L382.6 273ZM382.2 277.1L381.9 276.8L381.9 272.5L382.2 272.8Z"/><path class="iso-top" d="M404.9 259.7L405.1 260L405 260.3L383.7 272.9L383.2 273L382.6 273L382.2 272.8L381.9 272.5L382.1 272.2L403.3 259.6L403.8 259.4L404.4 259.5Z"/><path class="iso-line iso-edge" data-tone="mid" d="M381.9 272.5L382.1 272.2L403.3 259.6L403.8 259.4L404.4 259.5L404.9 259.7L405.1 260M405.1 264.3L405 264.6L383.7 277.3L383.2 277.4L382.6 277.3L382.2 277.1L381.9 276.8M405.1 260L405.1 264.3M381.9 272.5L381.9 276.8"/></g><g class="iso-solid"><path class="iso-fill" d="M386.9 274.6L387.1 274.3L408.3 261.7L408.9 261.5L409.4 261.6L409.9 261.8L410.2 262.1L410.2 266.5L410 266.7L388.8 279.4L388.3 279.5L387.7 279.4L387.2 279.2L386.9 279Z"/><path class="iso-shade" data-shade="0" d="M410.2 266.5L410 266.7L410 262.4L410.2 262.1ZM410 266.7L388.8 279.4L388.8 275L410 262.4Z"/><path class="iso-shade" data-shade="1" d="M388.8 279.4L388.3 279.5L388.3 275.2L388.8 275Z"/><path class="iso-shade" data-shade="2" d="M388.3 279.5L387.7 279.4L387.7 275.1L388.3 275.2Z"/><path class="iso-shade" data-shade="3" d="M387.7 279.4L387.2 279.2L387.2 274.9L387.7 275.1ZM387.2 279.2L386.9 279L386.9 274.6L387.2 274.9Z"/><path class="iso-top" d="M409.9 261.8L410.2 262.1L410 262.4L388.8 275L388.3 275.2L387.7 275.1L387.2 274.9L386.9 274.6L387.1 274.3L408.3 261.7L408.9 261.5L409.4 261.6Z"/><path class="iso-line iso-edge" data-tone="mid" d="M386.9 274.6L387.1 274.3L408.3 261.7L408.9 261.5L409.4 261.6L409.9 261.8L410.2 262.1M410.2 266.5L410 266.7L388.8 279.4L388.3 279.5L387.7 279.4L387.2 279.2L386.9 279M410.2 262.1L410.2 266.5M386.9 274.6L386.9 279"/></g><g class="iso-solid"><path class="iso-fill" d="M392 276.7L392.2 276.4L413.4 263.8L413.9 263.7L414.5 263.7L415 263.9L415.3 264.2L415.3 268.6L415.1 268.9L393.9 281.5L393.3 281.6L392.8 281.6L392.3 281.4L392 281.1Z"/><path class="iso-shade" data-shade="0" d="M415.3 268.6L415.1 268.9L415.1 264.5L415.3 264.2ZM415.1 268.9L393.9 281.5L393.9 277.1L415.1 264.5Z"/><path class="iso-shade" data-shade="1" d="M393.9 281.5L393.3 281.6L393.3 277.3L393.9 277.1Z"/><path class="iso-shade" data-shade="2" d="M393.3 281.6L392.8 281.6L392.8 277.2L393.3 277.3Z"/><path class="iso-shade" data-shade="3" d="M392.8 281.6L392.3 281.4L392.3 277L392.8 277.2ZM392.3 281.4L392 281.1L392 276.7L392.3 277Z"/><path class="iso-top" d="M415 263.9L415.3 264.2L415.1 264.5L393.9 277.1L393.3 277.3L392.8 277.2L392.3 277L392 276.7L392.2 276.4L413.4 263.8L413.9 263.7L414.5 263.7Z"/><path class="iso-line iso-edge" data-tone="mid" d="M392 276.7L392.2 276.4L413.4 263.8L413.9 263.7L414.5 263.7L415 263.9L415.3 264.2M415.3 268.6L415.1 268.9L393.9 281.5L393.3 281.6L392.8 281.6L392.3 281.4L392 281.1M415.3 264.2L415.3 268.6M392 276.7L392 281.1"/></g><g class="iso-solid"><path class="iso-fill" d="M397.1 278.9L397.2 278.6L418.5 265.9L419 265.8L419.6 265.9L420 266.1L420.3 266.3L420.3 270.7L420.1 271L398.9 283.6L398.4 283.8L397.8 283.7L397.3 283.5L397.1 283.2Z"/><path class="iso-shade" data-shade="0" d="M420.3 270.7L420.1 271L420.1 266.6L420.3 266.3ZM420.1 271L398.9 283.6L398.9 279.3L420.1 266.6Z"/><path class="iso-shade" data-shade="1" d="M398.9 283.6L398.4 283.8L398.4 279.4L398.9 279.3Z"/><path class="iso-shade" data-shade="2" d="M398.4 283.8L397.8 283.7L397.8 279.3L398.4 279.4Z"/><path class="iso-shade" data-shade="3" d="M397.8 283.7L397.3 283.5L397.3 279.1L397.8 279.3ZM397.3 283.5L397.1 283.2L397.1 278.9L397.3 279.1Z"/><path class="iso-top" d="M420 266.1L420.3 266.3L420.1 266.6L398.9 279.3L398.4 279.4L397.8 279.3L397.3 279.1L397.1 278.9L397.2 278.6L418.5 265.9L419 265.8L419.6 265.9Z"/><path class="iso-line iso-edge" data-tone="mid" d="M397.1 278.9L397.2 278.6L418.5 265.9L419 265.8L419.6 265.9L420 266.1L420.3 266.3M420.3 270.7L420.1 271L398.9 283.6L398.4 283.8L397.8 283.7L397.3 283.5L397.1 283.2M420.3 266.3L420.3 270.7M397.1 278.9L397.1 283.2"/></g><g class="iso-dots" data-tone="mid"><circle cx="387.6" cy="251.7" r="0.45"/><circle cx="459.9" cy="282" r="0.45"/><circle cx="347.2" cy="275.8" r="0.45"/><circle cx="419.5" cy="306.1" r="0.45"/></g><g class="iso-solid"><path class="iso-fill" d="M355.9 274.7L356.2 273.8L356.8 273L357.9 272.2L359.2 271.6L360.8 271.1L362.5 270.8L364.3 270.7L366.1 270.9L367.9 271.2L369.4 271.7L370.6 272.4L371.6 273.1L372.1 274L372.3 274.9L372.3 276.8L372 277.7L371.4 278.6L370.4 279.4L369.1 280L367.5 280.5L365.7 280.7L363.9 280.8L362.1 280.7L360.4 280.4L358.9 279.9L357.6 279.2L356.7 278.4L356.1 277.5L355.9 276.6Z"/><path class="iso-shade" data-shade="0" d="M370.4 279.4L369.1 280L369.1 278.1L370.4 277.4ZM369.1 280L367.5 280.5L367.5 278.5L369.1 278.1ZM372.3 276.8L372 277.7L372 275.8L372.3 274.9ZM372 277.7L371.4 278.6L371.4 276.7L372 275.8ZM371.4 278.6L370.4 279.4L370.4 277.4L371.4 276.7Z"/><path class="iso-shade" data-shade="1" d="M367.5 280.5L365.7 280.7L365.7 278.8L367.5 278.5ZM365.7 280.7L363.9 280.8L363.9 278.9L365.7 278.8Z"/><path class="iso-shade" data-shade="2" d="M363.9 280.8L362.1 280.7L362.1 278.8L363.9 278.9ZM362.1 280.7L360.4 280.4L360.4 278.5L362.1 278.8Z"/><path class="iso-shade" data-shade="3" d="M360.4 280.4L358.9 279.9L358.9 278L360.4 278.5ZM358.9 279.9L357.6 279.2L357.6 277.3L358.9 278ZM357.6 279.2L356.7 278.4L356.7 276.5L357.6 277.3ZM356.7 278.4L356.1 277.5L356.1 275.6L356.7 276.5ZM356.1 277.5L355.9 276.6L355.9 274.7L356.1 275.6Z"/><path class="iso-top" d="M370.4 277.4L369.1 278.1L367.5 278.5L365.7 278.8L363.9 278.9L362.1 278.8L360.4 278.5L358.9 278L357.6 277.3L356.7 276.5L356.1 275.6L355.9 274.7L356.2 273.8L356.8 273L357.9 272.2L359.2 271.6L360.8 271.1L362.5 270.8L364.3 270.7L366.1 270.9L367.9 271.2L369.4 271.7L370.6 272.4L371.6 273.1L372.1 274L372.3 274.9L372 275.8L371.4 276.7Z"/><path class="iso-line iso-crease" data-tone="faint" d="M372.3 274.9L372 275.8L371.4 276.7L370.4 277.4L369.1 278.1L367.5 278.5L365.7 278.8L363.9 278.9L362.1 278.8L360.4 278.5L358.9 278L357.6 277.3L356.7 276.5L356.1 275.6L355.9 274.7"/><path class="iso-line iso-edge" data-tone="lo" d="M355.9 274.7L356.2 273.8L356.8 273L357.9 272.2L359.2 271.6L360.8 271.1L362.5 270.8L364.3 270.7L366.1 270.9L367.9 271.2L369.4 271.7L370.6 272.4L371.6 273.1L372.1 274L372.3 274.9M372.3 276.8L372 277.7L371.4 278.6L370.4 279.4L369.1 280L367.5 280.5L365.7 280.7L363.9 280.8L362.1 280.7L360.4 280.4L358.9 279.9L357.6 279.2L356.7 278.4L356.1 277.5L355.9 276.6M355.9 274.7L355.9 276.6M372.3 274.9L372.3 276.8"/></g><g class="iso-solid"><path class="iso-fill" d="M360 271.7L360.3 271.1L361 270.5L362 270.1L363.1 269.8L364.4 269.8L365.7 269.9L366.7 270.3L367.6 270.7L368.1 271.3L368.2 272L368.2 275L367.9 275.6L367.3 276.1L366.3 276.6L365.1 276.8L363.8 276.9L362.6 276.7L361.5 276.4L360.7 275.9L360.2 275.3L360 274.7Z"/><path class="iso-shade" data-shade="0" d="M367.3 276.1L366.3 276.6L366.3 273.6L367.3 273.1ZM368.2 275L367.9 275.6L367.9 272.6L368.2 272ZM367.9 275.6L367.3 276.1L367.3 273.1L367.9 272.6Z"/><path class="iso-shade" data-shade="1" d="M366.3 276.6L365.1 276.8L365.1 273.8L366.3 273.6ZM365.1 276.8L363.8 276.9L363.8 273.9L365.1 273.8Z"/><path class="iso-shade" data-shade="2" d="M363.8 276.9L362.6 276.7L362.6 273.7L363.8 273.9Z"/><path class="iso-shade" data-shade="3" d="M362.6 276.7L361.5 276.4L361.5 273.4L362.6 273.7ZM361.5 276.4L360.7 275.9L360.7 272.9L361.5 273.4ZM360.7 275.9L360.2 275.3L360.2 272.3L360.7 272.9ZM360.2 275.3L360 274.7L360 271.7L360.2 272.3Z"/><path class="iso-top" d="M367.3 273.1L366.3 273.6L365.1 273.8L363.8 273.9L362.6 273.7L361.5 273.4L360.7 272.9L360.2 272.3L360 271.7L360.3 271.1L361 270.5L362 270.1L363.1 269.8L364.4 269.8L365.7 269.9L366.7 270.3L367.6 270.7L368.1 271.3L368.2 272L367.9 272.6Z"/><path class="iso-line iso-crease" data-tone="faint" d="M368.2 272L367.9 272.6L367.3 273.1L366.3 273.6L365.1 273.8L363.8 273.9L362.6 273.7L361.5 273.4L360.7 272.9L360.2 272.3L360 271.7"/><path class="iso-line iso-edge" data-tone="mid" d="M360 271.7L360.3 271.1L361 270.5L362 270.1L363.1 269.8L364.4 269.8L365.7 269.9L366.7 270.3L367.6 270.7L368.1 271.3L368.2 272M368.2 275L367.9 275.6L367.3 276.1L366.3 276.6L365.1 276.8L363.8 276.9L362.6 276.7L361.5 276.4L360.7 275.9L360.2 275.3L360 274.7M360 271.7L360 274.7M368.2 272L368.2 275"/></g><g class="iso-solid"><path class="iso-fill" d="M357.2 268.2L357.4 267.4L358 266.7L358.8 266.1L359.9 265.5L361.3 265.1L362.7 264.9L364.3 264.8L365.8 264.9L367.3 265.2L368.6 265.6L369.6 266.2L370.4 266.9L370.9 267.6L371 268.4L371 271.9L370.8 272.7L370.3 273.4L369.4 274L368.3 274.6L367 275L365.5 275.2L363.9 275.3L362.4 275.2L361 274.9L359.7 274.5L358.6 273.9L357.8 273.2L357.3 272.5L357.2 271.7Z"/><path class="iso-shade" data-shade="0" d="M369.4 274L368.3 274.6L368.3 271L369.4 270.5ZM368.3 274.6L367 275L367 271.4L368.3 271ZM371 271.9L370.8 272.7L370.8 269.1L371 268.4ZM370.8 272.7L370.3 273.4L370.3 269.9L370.8 269.1ZM370.3 273.4L369.4 274L369.4 270.5L370.3 269.9Z"/><path class="iso-shade" data-shade="1" d="M367 275L365.5 275.2L365.5 271.7L367 271.4ZM365.5 275.2L363.9 275.3L363.9 271.7L365.5 271.7Z"/><path class="iso-shade" data-shade="2" d="M363.9 275.3L362.4 275.2L362.4 271.6L363.9 271.7ZM362.4 275.2L361 274.9L361 271.4L362.4 271.6Z"/><path class="iso-shade" data-shade="3" d="M361 274.9L359.7 274.5L359.7 270.9L361 271.4ZM359.7 274.5L358.6 273.9L358.6 270.4L359.7 270.9ZM358.6 273.9L357.8 273.2L357.8 269.7L358.6 270.4ZM357.8 273.2L357.3 272.5L357.3 269L357.8 269.7ZM357.3 272.5L357.2 271.7L357.2 268.2L357.3 269Z"/><path class="iso-top" d="M369.4 270.5L368.3 271L367 271.4L365.5 271.7L363.9 271.7L362.4 271.6L361 271.4L359.7 270.9L358.6 270.4L357.8 269.7L357.3 269L357.2 268.2L357.4 267.4L358 266.7L358.8 266.1L359.9 265.5L361.3 265.1L362.7 264.9L364.3 264.8L365.8 264.9L367.3 265.2L368.6 265.6L369.6 266.2L370.4 266.9L370.9 267.6L371 268.4L370.8 269.1L370.3 269.9Z"/><path class="iso-line iso-crease" data-tone="lo" d="M371 268.4L370.8 269.1L370.3 269.9L369.4 270.5L368.3 271L367 271.4L365.5 271.7L363.9 271.7L362.4 271.6L361 271.4L359.7 270.9L358.6 270.4L357.8 269.7L357.3 269L357.2 268.2"/><path class="iso-line iso-bevel" data-tone="lo" d="M371 268.4L369.6 269L369.2 269.6L368.5 270.1L367.5 270.5L366.4 270.9L365.2 271.1L364 271.1L362.7 271L361.5 270.8L360.5 270.5L359.6 270L359 269.4L358.6 268.8L357.2 268.2"/><path class="iso-line iso-edge" data-tone="hi" d="M357.2 268.2L357.4 267.4L358 266.7L358.8 266.1L359.9 265.5L361.3 265.1L362.7 264.9L364.3 264.8L365.8 264.9L367.3 265.2L368.6 265.6L369.6 266.2L370.4 266.9L370.9 267.6L371 268.4M371 271.9L370.8 272.7L370.3 273.4L369.4 274L368.3 274.6L367 275L365.5 275.2L363.9 275.3L362.4 275.2L361 274.9L359.7 274.5L358.6 273.9L357.8 273.2L357.3 272.5L357.2 271.7M357.2 268.2L357.2 271.7M371 268.4L371 271.9"/></g><path class="iso-line" data-tone="faint" d="M367 269.5L366.1 269.9L365 270.1L363.9 270.2L362.7 270L361.7 269.7L360.9 269.3L360.5 268.7L360.4 268.2L360.6 267.6L361.2 267.1L362.1 266.7L363.2 266.5L364.4 266.4L365.5 266.5L366.5 266.8L367.3 267.3L367.8 267.8L367.9 268.4L367.6 269Z"/><g class="iso-solid"><path class="iso-fill" d="M406 287.8L406.3 287.5L426.5 275.4L427.2 275.2L428 275.1L428.7 275.3L448 283.4L448.5 283.7L448.6 284.1L448.6 285L448.2 285.3L428 297.4L427.3 297.6L426.5 297.6L425.8 297.5L406.5 289.4L406 289L406 288.6Z"/><path class="iso-shade" data-shade="0" d="M448.6 285L448.2 285.3L448.2 284.5L448.6 284.1ZM448.2 285.3L428 297.4L428 296.6L448.2 284.5ZM428 297.4L427.3 297.6L427.3 296.8L428 296.6Z"/><path class="iso-shade" data-shade="1" d="M427.3 297.6L426.5 297.6L426.5 296.8L427.3 296.8Z"/><path class="iso-shade" data-shade="2" d="M426.5 297.6L425.8 297.5L425.8 296.6L426.5 296.8Z"/><path class="iso-shade" data-shade="3" d="M425.8 297.5L406.5 289.4L406.5 288.6L425.8 296.6ZM406.5 289.4L406 289L406 288.2L406.5 288.6ZM406 289L406 288.6L406 287.8L406 288.2Z"/><path class="iso-top" d="M448 283.4L448.5 283.7L448.6 284.1L448.2 284.5L428 296.6L427.3 296.8L426.5 296.8L425.8 296.6L406.5 288.6L406 288.2L406 287.8L406.3 287.5L426.5 275.4L427.2 275.2L428 275.1L428.7 275.3Z"/><path class="iso-line iso-edge" data-tone="lo" d="M406 287.8L406.3 287.5L426.5 275.4L427.2 275.2L428 275.1L428.7 275.3L448 283.4L448.5 283.7L448.6 284.1M448.6 285L448.2 285.3L428 297.4L427.3 297.6L426.5 297.6L425.8 297.5L406.5 289.4L406 289L406 288.6M448.6 284.1L448.6 285M406 287.8L406 288.6"/></g><path class="iso-line" data-tone="lo" data-free="" d="M428.1 278.1L416 285.4M431.7 279.6L422.6 285.1M435.3 281.2L422.2 289"/><g class="iso-solid"><path class="iso-fill" d="M349.4 295.8L349.6 295.5L350.2 295.3L350.9 295.4L359.1 298.8L359.5 299.2L359.5 308.7L359.2 309L358.6 309.2L357.9 309.1L349.7 305.7L349.4 305.3Z"/><path class="iso-shade" data-shade="0" d="M359.5 308.7L359.2 309L359.2 299.5L359.5 299.2Z"/><path class="iso-shade" data-shade="1" d="M359.2 309L358.6 309.2L358.6 299.7L359.2 299.5Z"/><path class="iso-shade" data-shade="2" d="M358.6 309.2L357.9 309.1L357.9 299.6L358.6 299.7Z"/><path class="iso-shade" data-shade="3" d="M357.9 309.1L349.7 305.7L349.7 296.1L357.9 299.6ZM349.7 305.7L349.4 305.3L349.4 295.8L349.7 296.1Z"/><path class="iso-top" d="M359.1 298.8L359.5 299.2L359.2 299.5L359.2 299.5L358.6 299.7L357.9 299.6L349.7 296.1L349.4 295.8L349.6 295.5L349.6 295.5L350.2 295.3L350.9 295.4Z"/><path class="iso-line iso-crease" data-tone="faint" d="M359.5 299.2L359.2 299.5M359.2 299.5L358.6 299.7L357.9 299.6L349.7 296.1L349.4 295.8"/><path class="iso-line iso-bevel" data-tone="faint" d="M359.5 299.2L359.2 299.5M359.2 299.5L358.6 299.4L358.1 299.4L350.1 296L349.4 295.8"/><path class="iso-line iso-edge" data-tone="lo" d="M359.2 299.5L359.2 299.5M349.4 295.8L349.6 295.5L349.6 295.5L350.2 295.3L350.9 295.4L359.1 298.8L359.5 299.2M359.5 308.7L359.2 309M359.2 309L358.6 309.2L357.9 309.1L349.7 305.7L349.4 305.3M359.5 299.2L359.5 308.7M359.2 299.5L359.2 309M359.2 299.5L359.2 309M349.4 295.8L349.4 305.3"/></g><g class="iso-solid"><path class="iso-fill" d="M363.8 301.9L364.1 301.5L364.7 301.4L365.4 301.5L373.6 304.9L373.9 305.2L373.9 314.8L373.7 315.1L373 315.3L372.4 315.2L364.2 311.7L363.8 311.4Z"/><path class="iso-shade" data-shade="0" d="M373.9 314.8L373.7 315.1L373.7 305.6L373.9 305.2Z"/><path class="iso-shade" data-shade="1" d="M373.7 315.1L373 315.3L373 305.7L373.7 305.6Z"/><path class="iso-shade" data-shade="2" d="M373 315.3L372.4 315.2L372.4 305.6L373 305.7Z"/><path class="iso-shade" data-shade="3" d="M372.4 315.2L364.2 311.7L364.2 302.2L372.4 305.6ZM364.2 311.7L363.8 311.4L363.8 301.9L364.2 302.2Z"/><path class="iso-top" d="M373.6 304.9L373.9 305.2L373.7 305.6L373.7 305.6L373 305.7L372.4 305.6L364.2 302.2L363.8 301.9L364.1 301.5L364.1 301.5L364.7 301.4L365.4 301.5Z"/><path class="iso-line iso-crease" data-tone="faint" d="M373.9 305.2L373.7 305.6M373.7 305.6L373 305.7L372.4 305.6L364.2 302.2L363.8 301.9"/><path class="iso-line iso-bevel" data-tone="faint" d="M373.9 305.2L373.7 305.6M373.7 305.6L373 305.5L372.6 305.4L364.5 302L363.8 301.9"/><path class="iso-line iso-edge" data-tone="lo" d="M373.7 305.6L373.7 305.6M363.8 301.9L364.1 301.5L364.1 301.5L364.7 301.4L365.4 301.5L373.6 304.9L373.9 305.2M373.9 314.8L373.7 315.1M373.7 315.1L373 315.3L372.4 315.2L364.2 311.7L363.8 311.4M373.9 305.2L373.9 314.8M373.7 305.6L373.7 315.1M373.7 305.6L373.7 315.1M363.8 301.9L363.8 311.4"/></g><g class="iso-dots" data-tone="mid"><circle cx="388.7" cy="308.5" r="0.75"/></g><g data-part="link-led"><g class="iso-dots" data-tone="hi"><circle cx="396" cy="311.6" r="0.75"/></g></g><g transform="matrix(1.204 0.505 0 1.362 275.532 281.473)"><path class="iso-line" data-tone="faint" d="M106.6 -6L106.8 -6L107 -6.2L107.2 -6.4L107.2 -6.6L107.2 -17.4L107.2 -17.6L107 -17.8L106.8 -18L106.6 -18L106.6 -18L106.4 -18L106.2 -17.8L106 -17.6L106 -17.4L106 -6.6L106 -6.4L106.2 -6.2L106.4 -6L106.6 -6ZM109.2 -6L109.4 -6L109.6 -6.2L109.8 -6.4L109.8 -6.6L109.8 -17.4L109.8 -17.6L109.6 -17.8L109.4 -18L109.2 -18L109.2 -18L109 -18L108.8 -17.8L108.6 -17.6L108.6 -17.4L108.6 -6.6L108.6 -6.4L108.8 -6.2L109 -6L109.2 -6ZM111.8 -6L112 -6L112.2 -6.2L112.4 -6.4L112.4 -6.6L112.4 -17.4L112.4 -17.6L112.2 -17.8L112 -18L111.8 -18L111.8 -18L111.6 -18L111.4 -17.8L111.2 -17.6L111.2 -17.4L111.2 -6.6L111.2 -6.4L111.4 -6.2L111.6 -6L111.8 -6ZM114.4 -6L114.6 -6L114.8 -6.2L115 -6.4L115 -6.6L115 -17.4L115 -17.6L114.8 -17.8L114.6 -18L114.4 -18L114.4 -18L114.2 -18L114 -17.8L113.8 -17.6L113.8 -17.4L113.8 -6.6L113.8 -6.4L114 -6.2L114.2 -6L114.4 -6ZM117 -6L117.2 -6L117.4 -6.2L117.6 -6.4L117.6 -6.6L117.6 -17.4L117.6 -17.6L117.4 -17.8L117.2 -18L117 -18L117 -18L116.8 -18L116.6 -17.8L116.4 -17.6L116.4 -17.4L116.4 -6.6L116.4 -6.4L116.6 -6.2L116.8 -6L117 -6Z"/></g><g class="iso-solid"><path class="iso-fill" d="M438.3 309.1L438.6 308.8L447.1 303.7L447.6 303.6L448.3 303.5L448.8 303.7L449.2 303.9L449.3 304.3L449.3 316.5L449 316.8L440.5 321.9L440 322.1L439.3 322.1L438.7 321.9L438.4 321.7L438.3 321.4Z"/><path class="iso-shade" data-shade="0" d="M449.3 316.5L449 316.8L449 304.6L449.3 304.3ZM449 316.8L440.5 321.9L440.5 309.6L449 304.6ZM440.5 321.9L440 322.1L440 309.8L440.5 309.6Z"/><path class="iso-shade" data-shade="1" d="M440 322.1L439.3 322.1L439.3 309.8L440 309.8Z"/><path class="iso-shade" data-shade="2" d="M439.3 322.1L438.7 321.9L438.7 309.7L439.3 309.8Z"/><path class="iso-shade" data-shade="3" d="M438.7 321.9L438.4 321.7L438.4 309.4L438.7 309.7ZM438.4 321.7L438.3 321.4L438.3 309.1L438.4 309.4Z"/><path class="iso-top" d="M448.8 303.7L449.2 303.9L449.3 304.3L449 304.6L440.5 309.6L440 309.8L439.3 309.8L438.7 309.7L438.7 309.7L438.4 309.4L438.3 309.1L438.6 308.8L447.1 303.7L447.6 303.6L448.3 303.5L448.8 303.7Z"/><path class="iso-line iso-crease" data-tone="faint" d="M449.3 304.3L449 304.6L440.5 309.6L440 309.8L439.3 309.8L438.7 309.7M438.7 309.7L438.4 309.4L438.3 309.1"/><path class="iso-line iso-edge" data-tone="lo" d="M438.7 309.7L438.7 309.7M438.3 309.1L438.6 308.8L447.1 303.7L447.6 303.6L448.3 303.5L448.8 303.7L448.8 303.7L449.2 303.9L449.3 304.3M449.3 316.5L449 316.8L440.5 321.9L440 322.1L439.3 322.1L438.7 321.9M438.7 321.9L438.4 321.7L438.3 321.4M449.3 304.3L449.3 316.5M438.7 309.7L438.7 321.9M438.7 309.7L438.7 321.9M438.3 309.1L438.3 321.4"/></g><g class="iso-solid"><path class="iso-fill" d="M441.9 311L442.2 310.6L447.3 307.6L447.9 307.4L448.8 307.3L449.5 307.5L452.1 308.6L452.6 309L452.7 309.4L452.7 317.5L452.3 317.9L447.3 320.9L446.6 321.2L445.8 321.2L445.1 321L442.4 319.9L442 319.6L441.9 319.2Z"/><path class="iso-shade" data-shade="0" d="M452.7 317.5L452.3 317.9L452.3 309.7L452.7 309.4ZM452.3 317.9L447.3 320.9L447.3 312.8L452.3 309.7ZM447.3 320.9L446.6 321.2L446.6 313L447.3 312.8Z"/><path class="iso-shade" data-shade="1" d="M446.6 321.2L445.8 321.2L445.8 313L446.6 313Z"/><path class="iso-shade" data-shade="2" d="M445.8 321.2L445.1 321L445.1 312.8L445.8 313Z"/><path class="iso-shade" data-shade="3" d="M445.1 321L442.4 319.9L442.4 311.7L445.1 312.8ZM442.4 319.9L442 319.6L442 311.4L442.4 311.7ZM442 319.6L441.9 319.2L441.9 311L442 311.4Z"/><path class="iso-top" d="M452.1 308.6L452.6 309L452.7 309.4L452.3 309.7L447.3 312.8L446.6 313L445.8 313L445.1 312.8L442.4 311.7L442 311.4L441.9 311L442.2 310.6L447.3 307.6L447.9 307.4L448.8 307.3L449.5 307.5Z"/><path class="iso-line iso-crease" data-tone="faint" d="M452.7 309.4L452.3 309.7L447.3 312.8L446.6 313L445.8 313L445.1 312.8L442.4 311.7L442 311.4L441.9 311"/><path class="iso-line iso-bevel" data-tone="faint" d="M452.7 309.4L451.8 309.6L446.9 312.5L446.4 312.7L445.9 312.7L445.4 312.6L442.9 311.5L442.5 311.3L441.9 311"/><path class="iso-line iso-edge" data-tone="mid" d="M441.9 311L442.2 310.6L447.3 307.6L447.9 307.4L448.8 307.3L449.5 307.5L452.1 308.6L452.6 309L452.7 309.4M452.7 317.5L452.3 317.9L447.3 320.9L446.6 321.2L445.8 321.2L445.1 321L442.4 319.9L442 319.6L441.9 319.2M452.7 309.4L452.7 317.5M441.9 311L441.9 319.2"/></g><g class="iso-solid"><path class="iso-fill" d="M268.9 291.8L269.1 291.4L272.6 289.3L273.4 289.1L274.3 289.2L276 290L276.5 290.4L276.5 297.2L276.2 297.6L272.8 299.7L271.9 299.9L271 299.8L269.3 299.1L268.9 298.6Z"/><path class="iso-shade" data-shade="0" d="M276.5 297.2L276.2 297.6L276.2 290.8L276.5 290.4ZM276.2 297.6L272.8 299.7L272.8 292.9L276.2 290.8Z"/><path class="iso-shade" data-shade="1" d="M272.8 299.7L271.9 299.9L271.9 293.1L272.8 292.9Z"/><path class="iso-shade" data-shade="2" d="M271.9 299.9L271 299.8L271 293L271.9 293.1Z"/><path class="iso-shade" data-shade="3" d="M271 299.8L269.3 299.1L269.3 292.3L271 293ZM269.3 299.1L268.9 298.6L268.9 291.8L269.3 292.3Z"/><path class="iso-top" d="M276 290L276.5 290.4L276.2 290.8L272.8 292.9L271.9 293.1L271 293L269.3 292.3L268.9 291.8L269.1 291.4L272.6 289.3L273.4 289.1L274.3 289.2Z"/><path class="iso-line iso-crease" data-tone="faint" d="M276.5 290.4L276.2 290.8L272.8 292.9L271.9 293.1L271 293L269.3 292.3L268.9 291.8"/><path class="iso-line iso-edge" data-tone="lo" d="M268.9 291.8L269.1 291.4L272.6 289.3L273.4 289.1L274.3 289.2L276 290L276.5 290.4M276.5 297.2L276.2 297.6L272.8 299.7L271.9 299.9L271 299.8L269.3 299.1L268.9 298.6M276.5 290.4L276.5 297.2M268.9 291.8L268.9 298.6"/></g><path class="iso-line dt-cord" data-tone="mid" d="M274.5 295.3L275 295.8L275.6 296.4L276.3 297.2L277.1 298L278 298.9L279.1 299.9L280.3 300.8L281.7 301.7L283.3 302.7L285.1 303.8L287.1 304.9L289.2 306L291.3 307.1L293.4 308.1L295.5 308.8L297.5 309.3L299.2 309.4L300.6 309.1L302 308.6L303.3 308L304.8 307.3L306.6 306.9L308.8 306.7L311.6 307L315.2 307.9L319.6 309.2L324.6 310.9L329.8 312.7L335 314.5L339.7 316.1L343.8 317.2L346.9 317.7L349 317.6L350.4 317.1L351.2 316.1L351.6 314.9L351.7 313.6L351.7 312.2L351.7 310.9L352 309.8L352.4 308.8L352.7 307.8L353 306.8L353.2 305.7L353.4 304.8L353.6 303.9L353.7 303.2L353.8 302.6"/><g class="iso-solid"><path class="iso-fill" d="M349 299.9L349.2 299.6L350.2 299L350.8 298.8L351.5 298.9L356.1 300.8L356.4 301.2L356.4 306.6L356.2 307L355.2 307.6L354.6 307.7L353.9 307.6L349.3 305.7L349 305.4Z"/><path class="iso-shade" data-shade="0" d="M356.4 306.6L356.2 307L356.2 301.5L356.4 301.2ZM356.2 307L355.2 307.6L355.2 302.1L356.2 301.5Z"/><path class="iso-shade" data-shade="1" d="M355.2 307.6L354.6 307.7L354.6 302.3L355.2 302.1Z"/><path class="iso-shade" data-shade="2" d="M354.6 307.7L353.9 307.6L353.9 302.2L354.6 302.3Z"/><path class="iso-shade" data-shade="3" d="M353.9 307.6L349.3 305.7L349.3 300.3L353.9 302.2ZM349.3 305.7L349 305.4L349 299.9L349.3 300.3Z"/><path class="iso-top" d="M356.1 300.8L356.4 301.2L356.2 301.5L355.2 302.1L354.6 302.3L353.9 302.2L349.3 300.3L349 299.9L349.2 299.6L350.2 299L350.8 298.8L351.5 298.9Z"/><path class="iso-line iso-crease" data-tone="faint" d="M356.4 301.2L356.2 301.5L355.2 302.1L354.6 302.3L353.9 302.2L349.3 300.3L349 299.9"/><path class="iso-line iso-edge" data-tone="mid" d="M349 299.9L349.2 299.6L350.2 299L350.8 298.8L351.5 298.9L356.1 300.8L356.4 301.2M356.4 306.6L356.2 307L355.2 307.6L354.6 307.7L353.9 307.6L349.3 305.7L349 305.4M356.4 301.2L356.4 306.6M349 299.9L349 305.4"/></g><path class="iso-line dt-cord dt-link" data-part="link" data-tone="mid" d="M449.8 315.3L450.1 315.7L450.4 316.3L450.8 316.9L451.2 317.6L451.6 318.4L452.2 319.2L452.8 320L453.5 320.8L454.4 321.6L455.4 322.4L456.4 323.3L457.4 324.3L458.5 325.5L459.7 326.6L461 327.8L462.5 328.8L464.2 329.7L466.1 330.4L468.3 330.7L470.9 330.7L473.9 330.3L477.4 329.6L481.3 328.6L485.5 327.4L489.8 326L494.2 324.5L498.5 323L502.6 321.4L506.5 319.9L510 318.4L513.2 317L516.3 315.6L519.2 314.2L522 312.7L524.7 311.2L527.2 309.6L529.6 308.1L531.8 306.5L533.9 304.8L535.8 303.1L537.6 301.4L539.2 299.5L540.7 297.5L542 295.4L543.1 293.3L544.1 291.3L545 289.4L545.7 287.6L546.3 285.9L546.8 284.5L547 283.3L547 282.2L546.7 281.2L546.3 280.4L545.8 279.6L545.2 278.9L544.7 278.4L544.2 277.8L543.7 277.4L543.5 277"/></svg><span class="dt-sr" role="status" aria-live="polite" data-status></span></div></div><figcaption class="iso-legend"><span class="iso-keys"><span class="iso-key"><svg class="iso-swatch" data-mark="lit" viewBox="0 0 16 10" aria-hidden="true"><path d="M2 4.5 8 1.5 14 4.5 14 6 8 9 2 6Z"/><path class="iso-swatch-crease" d="M2 4.5 8 7.5 14 4.5"/></svg>Bản sao số: hình chiếu bằng của máy, cập nhật liên tục trên màn hình</span><span class="iso-key"><svg class="iso-swatch" data-mark="raised" viewBox="0 0 16 10" aria-hidden="true"><path d="M2 4.5 8 1.5 14 4.5 14 6 8 9 2 6Z"/><path class="iso-swatch-crease" d="M2 4.5 8 7.5 14 4.5"/></svg>Máy phay mini 3 trục kiểu cổng đang phay hốc trên phôi POM</span><span class="iso-key"><svg class="iso-swatch" data-mark="edge" viewBox="0 0 16 10" aria-hidden="true"><path d="M1.5 5h13"/></svg>Cáp dữ liệu: bộ điều khiển → màn hình, lấy mẫu 20 Hz</span></span><span class="iso-caption">Bộ điều khiển đọc vị trí động cơ 20 lần mỗi giây và gửi sang màn hình. Màn hình vẽ dầm cổng thành một đường ngang và trục chính thành một chấm, trễ 60 ms so với máy thật; ở tốc độ chạy dao 22 mm/s, độ trễ đó vào khoảng 2 mm. Ngắt đường truyền thì bản sao dừng ở mẫu cuối cùng trong khi dao thật vẫn cắt, nên độ lệch tăng dần cho tới khi kết nối trở lại.</span></figcaption></figure></div>
    </div>
  </section>

  <!-- EDUCATION -->
  <section id="edu">
    <div class="wrap">
      <div class="sec-head"><span class="no">02</span><h2>Quá trình học tập</h2><span class="rule"></span></div>
      <div class="tl">

        <div class="tl-item now">
          <div class="card">
            <div class="tl-top"><h3>Học viên cao học <span class="badge">Đang học</span></h3><span class="when">01/2027 — nay</span></div>
            <div class="org">Chuyên ngành Kỹ thuật Cơ điện tử</div>
          </div>
        </div>

        <div class="tl-item">
          <div class="card">
            <div class="tl-top"><h3>Đại học Bách khoa Hà Nội <span class="badge">Loại Giỏi</span></h3><span class="when">10/2021 — 09/2026</span></div>
            <div class="org">Chuyên ngành Kỹ thuật Cơ điện tử</div>
          </div>
        </div>

      </div>
    </div>
  </section>
</main>

<footer>
  <div class="wrap"><span>© <span id="y"></span> Lê Tuấn Việt</span><span>Hosted on GitHub Pages</span></div>
</footer>
<script>document.getElementById('y').textContent=new Date().getFullYear();</script>
<script type="module">const AZIMUTH = 45;
const ELEVATION = 30;
const SHADES = 4;
const RADIANS = Math.PI / 180;
const UNIT = Math.sqrt(1.6);
function cameraOf({ scale, azimuth = AZIMUTH, elevation = ELEVATION }) {
    const a = azimuth * RADIANS;
    const e = elevation * RADIANS;
    return { sinA: Math.sin(a), cosA: Math.cos(a), sinE: Math.sin(e), cosE: Math.cos(e), k: scale * UNIT };
}
function iso([x, y, z], projection) {
    const { origin } = projection;
    const { sinA, cosA, sinE, cosE, k } = cameraOf(projection);
    return [origin[0] + (x * sinA - y * cosA) * k, origin[1] + ((x * cosA + y * sinA) * sinE - z * cosE) * k];
}
function towardViewer(projection) {
    const { sinA, cosA } = cameraOf(projection);
    return [cosA, sinA];
}
function depthOf([x, y, z], projection) {
    const { sinA, cosA, sinE, cosE } = cameraOf(projection);
    return (x * cosA + y * sinA) * cosE + z * sinE;
}
const tenth = (value) => {
    const text = (Math.round(value * 10) / 10).toFixed(1).replace(/\.0$/, "");
    return text === "-0" ? "0" : text;
};
function pathOf(points, closed = false) {
    if (!points.length)
        return "";
    return points.map(([x, y], at) => `${at ? "L" : "M"}${tenth(x)} ${tenth(y)}`).join("") + (closed ? "Z" : "");
}
const joinPaths = (paths) => paths.filter(Boolean).join("");
function roundedPlan({ x, y, w, d, r }, steps = 8) {
    const radius = Math.max(0, Math.min(r, w / 2, d / 2));
    const corners = [
        [x + w - radius, y + radius, -90],
        [x + w - radius, y + d - radius, 0],
        [x + radius, y + d - radius, 90],
        [x + radius, y + radius, 180],
    ];
    const out = [];
    for (const [cx, cy, start] of corners) {
        const count = radius > 0 ? steps : 0;
        for (let step = 0; step <= count; step++) {
            const angle = (start + (count ? (90 * step) / count : 45)) * RADIANS;
            out.push([cx + radius * Math.cos(angle), cy + radius * Math.sin(angle)]);
        }
    }
    return out;
}
function signedArea(points) {
    let area = 0;
    for (let index = 0; index < points.length; index++) {
        const [ax, ay] = points[index];
        const [bx, by] = points[(index + 1) % points.length];
        area += ax * by - bx * ay;
    }
    return area / 2;
}
const oriented = (points) => (signedArea(points) < 0 ? [...points].reverse() : points);
function convexHull(points) {
    const sorted = [...points].sort((a, b) => a[0] - b[0] || a[1] - b[1]);
    if (sorted.length < 3)
        return sorted;
    const cross = (o, a, b) => (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0]);
    const lower = [];
    for (const point of sorted) {
        while (lower.length >= 2 && cross(lower[lower.length - 2], lower[lower.length - 1], point) <= 0)
            lower.pop();
        lower.push(point);
    }
    const upper = [];
    for (let index = sorted.length - 1; index >= 0; index--) {
        const point = sorted[index];
        while (upper.length >= 2 && cross(upper[upper.length - 2], upper[upper.length - 1], point) <= 0)
            upper.pop();
        upper.push(point);
    }
    return [...lower.slice(0, -1), ...upper.slice(0, -1)];
}
function runsOf(flags, want) {
    const count = flags.length;
    const runs = [];
    const start = flags.findIndex((flag, index) => flag !== flags[(index + count - 1) % count]);
    if (start < 0)
        return flags[0] === want ? [Array.from({ length: count + 1 }, (_, index) => index % count)] : [];
    let run = null;
    for (let step = 0; step < count; step++) {
        const index = (start + step) % count;
        if (flags[index] === want) {
            if (!run)
                run = [index];
            run.push((index + 1) % count);
        }
        else if (run) {
            runs.push(run);
            run = null;
        }
    }
    if (run)
        runs.push(run);
    return runs;
}
function extrude(ring, z, height, projection, options = {}) {
    const convex = options.convex ?? true;
    const count = ring.length;
    const counter = signedArea(ring) > 0;
    const [vx, vy] = towardViewer(projection);
    const { sinA, cosA } = cameraOf(projection);
    const normals = ring.map(([ax, ay], index) => {
        const [bx, by] = ring[(index + 1) % count];
        const dx = bx - ax;
        const dy = by - ay;
        const length = Math.hypot(dx, dy) || 1;
        return (counter ? [dy / length, -dx / length] : [-dy / length, dx / length]);
    });
    const facing = normals.map(([nx, ny]) => nx * vx + ny * vy > 1e-9);
    const top = ring.map(([x, y]) => iso([x, y, z + height], projection));
    const bottom = ring.map(([x, y]) => iso([x, y, z], projection));
    const outline = [];
    const crease = [];
    for (const run of runsOf(facing, false))
        outline.push(pathOf(run.map((index) => top[index])));
    for (const run of runsOf(facing, true)) {
        crease.push(pathOf(run.map((index) => top[index])));
        if (height > 0)
            outline.push(pathOf(run.map((index) => bottom[index])));
    }
    if (height > 0) {
        for (let index = 0; index < count; index++) {
            if (facing[(index + count - 1) % count] !== facing[index])
                outline.push(pathOf([top[index], bottom[index]]));
        }
    }
    let fill;
    if (convex) {
        fill = pathOf(convexHull([...top, ...bottom]), true);
    }
    else {
        const parts = [pathOf(oriented(top), true), pathOf(oriented(bottom), true)];
        for (let index = 0; index < count; index++) {
            if (!facing[index])
                continue;
            const next = (index + 1) % count;
            parts.push(pathOf(oriented([top[index], top[next], bottom[next], bottom[index]]), true));
        }
        fill = parts.join("");
    }
    const buckets = Array.from({ length: SHADES }, () => []);
    if (height > 0) {
        const [lx, ly] = [-sinA, cosA];
        for (let index = 0; index < count; index++) {
            if (!facing[index])
                continue;
            const [nx, ny] = normals[index];
            const lit = (nx * lx + ny * ly + 1) / 2;
            const shade = Math.min(SHADES - 1, Math.max(0, Math.floor(lit * SHADES)));
            const next = (index + 1) % count;
            buckets[shade].push(pathOf(oriented([top[index], top[next], bottom[next], bottom[index]]), true));
        }
    }
    let bevel;
    if (options.bevel && options.bevel > 0) {
        const by = options.bevel;
        const inset = ring.map(([x, y], index) => {
            const [ax, ay] = normals[(index + count - 1) % count];
            const [bx, by2] = normals[index];
            const mx = ax + bx;
            const my = ay + by2;
            const length = Math.hypot(mx, my) || 1;
            return [x - (mx / length) * by, y - (my / length) * by];
        });
        const insetTop = inset.map(([x, y]) => iso([x, y, z + height], projection));
        bevel = runsOf(facing, true)
            .map((run) => pathOf([top[run[0]], ...run.slice(1, -1).map((index) => insetTop[index]), top[run[run.length - 1]]]))
            .join("");
    }
    return {
        fill,
        outline: outline.join(""),
        crease: crease.join(""),
        top: pathOf(oriented(top), true),
        shades: buckets.map((paths) => paths.join("")),
        bevel,
    };
}
const ringOf = (plan, steps = 8) => roundedPlan(plan, steps);
function slabOf(plan, z, height, projection, steps = 8, bevel = 0) {
    return extrude(ringOf(plan, steps), z, height, projection, { convex: true, bevel });
}
function circleRing(cx, cy, radius, steps = 40) {
    return Array.from({ length: steps }, (_, step) => {
        const angle = (step / steps) * Math.PI * 2;
        return [cx + radius * Math.cos(angle), cy + radius * Math.sin(angle)];
    });
}
function cylinder(cx, cy, radius, z, height, projection, steps = 32, bevel = 0) {
    return extrude(circleRing(cx, cy, radius, steps), z, height, projection, { convex: true, bevel });
}
const insetPlan = ({ x, y, w, d, r }, by) => ({ x: x + by, y: y + by, w: w - by * 2, d: d - by * 2, r: Math.max(0, r - by) });
function onTop(points, z, projection, closed = false) {
    return pathOf(points.map(([x, y]) => iso([x, y, z], projection)), closed);
}
const planOutline = (plan, z, projection, steps = 8) => onTop(ringOf(plan, steps), z, projection, true);
const lineOnTop = (from, to, z, projection) => onTop([from, to], z, projection);
const segment = (from, to, projection) => pathOf([iso(from, projection), iso(to, projection)]);
const rise = (at, from, to, projection) => segment([at[0], at[1], from], [at[0], at[1], to], projection);
const ring = (cx, cy, radius, z, projection, steps = 40) => onTop(circleRing(cx, cy, radius, steps), z, projection, true);
const pointsAt = (points, projection) => points.map((point) => iso(point, projection));
function dotGrid(x, y, columns, rows, gap, z, projection) {
    const dots = [];
    for (let row = 0; row < rows; row++) {
        for (let column = 0; column < columns; column++)
            dots.push(iso([x + column * gap, y + row * gap, z], projection));
    }
    return dots;
}
function corners({ x, y, w, d }, inset = 0) {
    return [
        [x + inset, y + inset],
        [x + w - inset, y + inset],
        [x + inset, y + d - inset],
        [x + w - inset, y + d - inset],
    ];
}
function boxCorners({ x, y, w, d }, z0, z1) {
    const out = [];
    for (const px of [x, x + w])
        for (const py of [y, y + d])
            for (const z of [z0, z1])
                out.push([px, py, z]);
    return out;
}
function knurl(cx, cy, radius, z0, z1, count, projection, inset = 0.4) {
    const [vx, vy] = towardViewer(projection);
    const lines = [];
    for (let index = 0; index < count; index++) {
        const angle = (index / count) * Math.PI * 2;
        const nx = Math.cos(angle);
        const ny = Math.sin(angle);
        if (nx * vx + ny * vy < 0.15)
            continue;
        lines.push(segment([cx + radius * nx, cy + radius * ny, z0 + inset], [cx + radius * nx, cy + radius * ny, z1 - inset], projection));
    }
    return lines.join("");
}
function sideArc(cx, cy, radius, z, projection, steps = 24) {
    const [vx, vy] = towardViewer(projection);
    const facing = Math.atan2(vy, vx);
    const points = [];
    for (let step = 0; step <= steps; step++) {
        const angle = facing - Math.PI / 2 + (step / steps) * Math.PI;
        points.push(iso([cx + radius * Math.cos(angle), cy + radius * Math.sin(angle), z], projection));
    }
    return pathOf(points);
}
function ringSeam(ring, z, projection) {
    const count = ring.length;
    const counter = signedArea(ring) > 0;
    const [vx, vy] = towardViewer(projection);
    const facing = ring.map(([ax, ay], index) => {
        const [bx, by] = ring[(index + 1) % count];
        const dx = bx - ax;
        const dy = by - ay;
        const [nx, ny] = counter ? [dy, -dx] : [-dy, dx];
        return nx * vx + ny * vy > 1e-9;
    });
    return runsOf(facing, true).map((run) => pathOf(run.map((index) => iso([ring[index][0], ring[index][1], z], projection)))).join("");
}
const sideSeam = (plan, z, projection, steps = 8) => ringSeam(ringOf(plan, steps), z, projection);
function sideRing(center, radius, axis, projection, steps = 20) {
    const [px, py, pz] = center;
    const points = [];
    for (let step = 0; step < steps; step++) {
        const angle = (step / steps) * Math.PI * 2;
        const u = radius * Math.cos(angle);
        const v = radius * Math.sin(angle);
        points.push(iso(axis === "x" ? [px, py + u, pz + v] : [px + u, py, pz + v], projection));
    }
    return pathOf(points, true);
}
function coil(from, to, center, radius, turns, axis, projection, perTurn = 16) {
    const count = Math.max(1, Math.round(turns * perTurn));
    const back = [];
    const front = [];
    let run = [];
    let near = null;
    for (let index = 0; index <= count; index++) {
        const share = index / count;
        const angle = share * turns * Math.PI * 2;
        const u = radius * Math.cos(angle);
        const v = radius * Math.sin(angle);
        const along = from + (to - from) * share;
        const point = axis === "x" ? [along, center[0] + u, center[1] + v] : [center[0] + u, along, center[1] + v];
        const normal = axis === "x" ? [0, Math.cos(angle), Math.sin(angle)] : [Math.cos(angle), 0, Math.sin(angle)];
        const facing = depthOf(normal, projection) > 0;
        const flat = iso(point, projection);
        if (near === null)
            near = facing;
        if (facing !== near) {
            run.push(flat);
            (near ? front : back).push(pathOf(run));
            run = [flat];
            near = facing;
            continue;
        }
        run.push(flat);
    }
    if (run.length > 1)
        (near ? front : back).push(pathOf(run));
    return { back: back.join(""), front: front.join("") };
}
function topTicks(from, to, step, every, edge, z, lengths, projection, axis = "x") {
    const minor = [];
    const major = [];
    const first = Math.ceil(from / step) * step;
    for (let at = first, index = Math.round(first / step); at <= to + 1e-9; at += step, index++) {
        const big = index % every === 0;
        const length = big ? lengths[1] : lengths[0];
        const a = axis === "x" ? [at, edge] : [edge, at];
        const b = axis === "x" ? [at, edge + length] : [edge + length, at];
        (big ? major : minor).push(lineOnTop(a, b, z, projection));
    }
    return { minor: minor.join(""), major: major.join("") };
}
function sideTicks(from, to, step, every, face, top, lengths, projection, axis = "x") {
    const minor = [];
    const major = [];
    const first = Math.ceil(from / step) * step;
    for (let at = first, index = Math.round(first / step); at <= to + 1e-9; at += step, index++) {
        const big = index % every === 0;
        const length = big ? lengths[1] : lengths[0];
        const a = axis === "x" ? [at, face, top] : [face, at, top];
        const b = axis === "x" ? [at, face, top - length] : [face, at, top - length];
        (big ? major : minor).push(segment(a, b, projection));
    }
    return { minor: minor.join(""), major: major.join("") };
}
function radialTicks(cx, cy, radius, count, every, z, lengths, projection, from = 0, span = Math.PI * 2) {
    const minor = [];
    const major = [];
    const closed = Math.abs(span - Math.PI * 2) < 1e-9;
    const steps = closed ? count : count + 1;
    for (let index = 0; index < steps; index++) {
        const angle = from + (index / count) * span;
        const big = index % every === 0;
        const inner = radius - (big ? lengths[1] : lengths[0]);
        const sx = Math.sin(angle);
        const sy = -Math.cos(angle);
        (big ? major : minor).push(lineOnTop([cx + sx * inner, cy + sy * inner], [cx + sx * radius, cy + sy * radius], z, projection));
    }
    return { minor: minor.join(""), major: major.join("") };
}
const haloOf = (plan, z, height, projection) => slabOf(plan, z, height, projection).fill;
function axisVector(projection, [dx, dy, dz]) {
    const origin = iso([0, 0, 0], projection);
    const moved = iso([dx, dy, dz], projection);
    return [moved[0] - origin[0], moved[1] - origin[1]];
}
const fine = (value) => Math.round(value * 100) / 100;
function translateAlong(projection, by) {
    const [x, y] = axisVector(projection, by);
    return `translate(${fine(x)} ${fine(y)})`;
}
const thousandth = (value) => Math.round(value * 1000) / 1000;
function axesAt(at, z, projection) {
    const origin = iso([at[0], at[1], z], projection);
    const along = (point) => {
        const [px, py] = iso(point, projection);
        return [px - origin[0], py - origin[1]];
    };
    return { origin, x: along([at[0] + 1, at[1], z]), y: along([at[0], at[1] + 1, z]), z: along([at[0], at[1], z + 1]) };
}
const matrixOf = (u, v, origin) => `matrix(${thousandth(u[0])} ${thousandth(u[1])} ${thousandth(v[0])} ${thousandth(v[1])} ${thousandth(origin[0])} ${thousandth(origin[1])})`;
function holdStill(element, [dx, dy]) {
    const text = dx || dy ? `translate(${-dx} ${-dy})` : "";
    element.querySelectorAll("[data-hold]").forEach((node) => (text ? node.setAttribute("transform", text) : node.removeAttribute("transform")));
}
function topMatrix(at, z, projection, along = "x") {
    const { origin, x, y } = axesAt(at, z, projection);
    return along === "x" ? matrixOf(x, y, origin) : matrixOf([-y[0], -y[1]], x, origin);
}
function sideMatrix(at, z, projection, face) {
    const { origin, x, y, z: up } = axesAt(at, z, projection);
    const down = [-up[0], -up[1]];
    return face === "left" ? matrixOf(x, down, origin) : matrixOf([-y[0], -y[1]], down, origin);
}
function screenRise(height, projection) {
    const { cosE, k } = cameraOf(projection);
    return height * cosE * k;
}
function fitProjection(points, width, height, { pad = 24, headroom = 0, azimuth = AZIMUTH, elevation = ELEVATION } = {}) {
    const unit = { origin: [0, 0], scale: 1, azimuth, elevation };
    const flat = points.map((point) => iso(point, unit));
    const xs = flat.map(([x]) => x);
    const ys = flat.map(([, y]) => y);
    const left = Math.min(...xs);
    const right = Math.max(...xs);
    const up = Math.min(...ys);
    const down = Math.max(...ys);
    const scale = Math.min((width - pad * 2) / (right - left), (height - pad * 2 - headroom) / (down - up));
    return {
        origin: [width / 2 - ((left + right) / 2) * scale, headroom + (height - headroom) / 2 - ((up + down) / 2) * scale],
        scale,
        azimuth,
        elevation,
    };
}
const escape = (text) => text.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
const attrs = (pairs) => Object.entries(pairs)
    .filter(([, value]) => value !== undefined && value !== false)
    .map(([key, value]) => ` ${key}="${escape(String(value))}"`)
    .join("");
function solidSvg(paths, { tone = "hi", crease = "faint", halo = false, lit = false, flat = false, className, inner = "" } = {}) {
    const parts = [];
    if (halo)
        parts.push(`<path class="iso-halo" d="${paths.fill}"/>`);
    parts.push(`<path class="iso-fill" d="${paths.fill}"/>`);
    if (!flat) {
        paths.shades.forEach((d, shade) => {
            if (d)
                parts.push(`<path class="iso-shade" data-shade="${shade}" d="${d}"/>`);
        });
        parts.push(`<path class="iso-top" d="${paths.top}"/>`);
    }
    if (crease !== "none" && paths.crease)
        parts.push(`<path class="iso-line iso-crease" data-tone="${crease}" d="${paths.crease}"/>`);
    if (crease !== "none" && paths.bevel)
        parts.push(`<path class="iso-line iso-bevel" data-tone="${crease}" d="${paths.bevel}"/>`);
    if (inner)
        parts.push(inner);
    parts.push(`<path class="iso-line iso-edge" data-tone="${tone}" d="${paths.outline}"/>`);
    return `<g${attrs({ class: className ? `iso-solid ${className}` : "iso-solid", "data-lit": lit ? "" : undefined, "data-seamless": paths.seamless ? "" : undefined })}>${parts.join("")}</g>`;
}
function lineSvg(d, { tone = "lo", dotted = false, dashed = false, flow = false, className, free } = {}) {
    if (!d)
        return "";
    return `<path${attrs({
        class: className ? `iso-line ${className}` : "iso-line",
        "data-tone": tone,
        "data-free": free === true ? "" : free || undefined,
        "data-dotted": dotted ? "" : undefined,
        "data-dashed": dashed ? "" : undefined,
        "data-flow": flow ? "" : undefined,
        d,
    })}/>`;
}
function dotsSvg(points, { size = 0.5, tone = "mid", pulse = false } = {}) {
    const dots = points
        .map(([x, y, alpha], index) => `<circle cx="${tenth(x)}" cy="${tenth(y)}" r="${size}"${alpha !== undefined && alpha < 1 ? ` fill-opacity="${Math.max(0, alpha).toFixed(2)}"` : ""}${pulse ? ` data-pulse="" style="--pulse-at:${(index * 137) % 1600}ms"` : ""}/>`)
        .join("");
    return `<g class="iso-dots" data-tone="${tone}">${dots}</g>`;
}
function fadedSvg(list, style = {}) {
    const groups = new Map();
    for (const entry of list) {
        const [d, alpha] = Array.isArray(entry) ? entry : [entry.d, entry.alpha];
        if (!d || !(alpha > 0.02))
            continue;
        const level = Math.min(1, Math.round(alpha * 20) / 20);
        groups.set(level, (groups.get(level) ?? "") + d);
    }
    return [...groups].map(([alpha, d]) => (alpha >= 1 ? lineSvg(d, style) : `<g opacity="${alpha.toFixed(2)}">${lineSvg(d, style)}</g>`)).join("");
}
function fadeLineSvg(points, { fade = [0, 0], tone = "lo", className, stops = 6 } = {}) {
    if (points.length < 2)
        return "";
    const ease = (t) => t * t * (3 - 2 * t);
    const hashOf = (text) => {
        let hash = 2166136261;
        for (let index = 0; index < text.length; index++)
            hash = Math.imul(hash ^ text.charCodeAt(index), 16777619);
        return (hash >>> 0).toString(36);
    };
    const lengths = [0];
    for (let index = 1; index < points.length; index++)
        lengths.push(lengths[index - 1] + Math.hypot(points[index][0] - points[index - 1][0], points[index][1] - points[index - 1][1]));
    const at = (length) => {
        let index = 1;
        while (index < points.length - 1 && lengths[index] < length)
            index++;
        const span = lengths[index] - lengths[index - 1] || 1;
        const t = Math.max(0, Math.min(1, (length - lengths[index - 1]) / span));
        return [points[index - 1][0] + (points[index][0] - points[index - 1][0]) * t, points[index - 1][1] + (points[index][1] - points[index - 1][1]) * t];
    };
    const pieceOf = (from, to) => [at(from), ...points.filter((_, index) => lengths[index] > from + 1e-6 && lengths[index] < to - 1e-6), at(to)];
    const total = lengths[lengths.length - 1];
    if (total < 1e-6)
        return "";
    let [start, end] = Array.isArray(fade) ? fade : [fade, fade];
    if (start + end > total) {
        const share = total / (start + end);
        start *= share;
        end *= share;
    }
    const paint = `var(--anatomy-${tone})`;
    const ramp = (piece, rising) => {
        const d = pathOf(piece);
        const [x1, y1] = piece[0];
        const [x2, y2] = piece[piece.length - 1];
        const id = `iso-fade-${hashOf(`${d}|${tone}|${rising}`)}`;
        const marks = Array.from({ length: stops + 1 }, (_, index) => {
            const t = index / stops;
            const alpha = ease(rising ? t : 1 - t);
            return `<stop offset="${t.toFixed(3)}" stop-opacity="${alpha.toFixed(3)}" style="stop-color:${paint}"/>`;
        }).join("");
        const gradient = `<linearGradient id="${id}" gradientUnits="userSpaceOnUse" x1="${tenth(x1)}" y1="${tenth(y1)}" x2="${tenth(x2)}" y2="${tenth(y2)}">${marks}</linearGradient>`;
        return `<defs>${gradient}</defs><path${attrs({ class: className ? `iso-line ${className}` : "iso-line", "data-tone": tone, "data-free": rising ? "start" : "end", d, style: `stroke:url(#${id})` })}/>`;
    };
    const parts = [];
    if (start > 0.05)
        parts.push(ramp(pieceOf(0, start), true));
    if (total - end - start > 0.05)
        parts.push(lineSvg(pathOf(pieceOf(start, total - end)), { tone, className }));
    if (end > 0.05)
        parts.push(ramp(pieceOf(total - end, total), false));
    return `<g class="iso-fade">${parts.join("")}</g>`;
}
function wireSvg(from, to, { via = [], tone = "lo", dotted = false, dashed = false, flow = false, ends = "both", size = 1.2 } = {}) {
    const d = pathOf([from, ...via, to]);
    const end = ([x, y]) => `<circle class="iso-wire-end" cx="${tenth(x)}" cy="${tenth(y)}" r="${size}"/>`;
    return `<g class="iso-wire" data-tone="${tone}">${lineSvg(d, { tone, dotted, dashed, flow })}${ends === "both" || ends === "from" ? end(from) : ""}${ends === "both" || ends === "to" ? end(to) : ""}</g>`;
}
function faceTextSvg(transform, text, { size = 3, tone = "mid", anchor = "start" } = {}) {
    return `<text class="iso-face-text" data-tone="${tone}" transform="${transform}" font-size="${size}" text-anchor="${anchor}">${escape(text)}</text>`;
}
function groupSvg(children, extra = {}) {
    return `<g${attrs(extra)}>${Array.isArray(children) ? children.join("") : children}</g>`;
}
function figureSvg({ width, height, label, body, standalone = false, className }) {
    const style = standalone ? `<style>${ISO_CSS}</style>` : "";
    return `<svg${attrs({
        xmlns: "http://www.w3.org/2000/svg",
        class: `iso-svg${standalone ? " iso" : ""}${className ? ` ${className}` : ""}`,
        "data-theme": standalone || undefined,
        viewBox: `0 0 ${width} ${height}`,
        role: "img",
        "aria-label": label,
    })}>${style}${Array.isArray(body) ? body.join("") : body}</svg>`;
}
function swatchSvg(mark) {
    if (mark === "raised" || mark === "flat" || mark === "lit") {
        const body = mark === "flat" ? "M2 6.5 8 3.5 14 6.5 8 9.5Z" : "M2 4.5 8 1.5 14 4.5 14 6 8 9 2 6Z";
        const crease = mark === "flat" ? "" : `<path class="iso-swatch-crease" d="M2 4.5 8 7.5 14 4.5"/>`;
        return `<svg class="iso-swatch" data-mark="${mark}" viewBox="0 0 16 10" aria-hidden="true"><path d="${body}"/>${crease}</svg>`;
    }
    return `<svg class="iso-swatch" data-mark="${mark}" viewBox="0 0 16 10" aria-hidden="true"><path d="M1.5 5h13"/></svg>`;
}
function plateHtml({ fig, title, hint, readout = "", keys = [], caption, body }) {
    const corner = (name, text, extra = "") => `<span class="iso-plate-corner" data-corner="${name}"${extra}>${escape(text)}</span>`;
    const legend = keys.length || caption
        ? `<figcaption class="iso-legend">${keys.length ? `<span class="iso-keys">${keys.map((key) => `<span class="iso-key">${swatchSvg(key.mark)}${escape(key.label)}</span>`).join("")}</span>` : ""}${caption ? `<span class="iso-caption">${escape(caption)}</span>` : ""}</figcaption>`
        : "";
    return `<figure class="iso-figure"><div class="iso-plate"><div class="iso-plate-corners" aria-hidden="true">${corner("fig", fig)}${title ? corner("title", title) : ""}${hint ? corner("hint", hint) : ""}${corner("readout", readout, " data-readout")}</div>${body}</div>${legend}</figure>`;
}
function pageHtml({ title, theme = "dark", body, script = "", width = 650 }) {
    return `<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>${escape(title)}</title><style>${ISO_CSS}${PAGE_CSS.replace("__WIDTH__", String(width))}</style></head><body class="iso" data-theme="${theme}"><main class="iso-page">${body}</main>${script ? `<script type="module">${script.replace(/<\/(script)/gi, "<\\/$1")}<\/script>` : ""}</body></html>`;
}
const PAGE_CSS = `
*{box-sizing:border-box}
html{color-scheme:dark}
body[data-theme="light"]{color-scheme:light}
body{margin:0;background:var(--anatomy-page);color:var(--anatomy-text);font:14px/1.6 ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;-webkit-font-smoothing:antialiased}
.iso-page{width:min(__WIDTH__px,100% - 32px);margin:64px auto 96px}
`;
const ISO_CSS = `
.iso{
  --anatomy-page:#0b0b0b;--anatomy-card:#131313;--anatomy-text:#a3a3a3;--anatomy-strong:#e6e6e6;--anatomy-muted:#6e6e6e;
  --anatomy-paper:#131313;--anatomy-face:#1b1b1b;--anatomy-top:#1c1c1c;
  --anatomy-shade-0:#0f0f0f;--anatomy-shade-1:#121212;--anatomy-shade-2:#151515;--anatomy-shade-3:#181818;
  --anatomy-lit-top:#262626;--anatomy-lit-shade:#1d1d1d;
  --anatomy-hi:#d4d4d4;--anatomy-mid:#6a6a6a;--anatomy-lo:#3e3e3e;--anatomy-faint:#2a2a2a;--anatomy-lit:#ffffff;
  --anatomy-halo:#050505;--anatomy-halo-opacity:.9;--anatomy-dot:#e6e6e6;
  --anatomy-red:#ff6b6b;--anatomy-green:#6be0a0;--anatomy-blue:#6b9bff;
  --anatomy-weight:.6px;--anatomy-ease:cubic-bezier(.32,.72,0,1);
  --anatomy-mono:ui-monospace,"SF Mono",Menlo,Consolas,monospace;
  --anatomy-lift:inset 0 1px 0 0 #ffffff0a,inset 0 0 0 1px #ffffff06,0 0 0 1px #00000026,0 1px 1px -.5px #00000014,0 3px 3px -1.5px #00000014,0 6px 6px -3px #00000014,0 12px 12px -6px #00000014;
}
.iso[data-theme="light"]{
  --anatomy-page:#f2f2ef;--anatomy-card:#fbfbfa;--anatomy-text:#57575a;--anatomy-strong:#18181a;--anatomy-muted:#8c8c90;
  --anatomy-paper:#fbfbfa;--anatomy-face:#ffffff;--anatomy-top:#ffffff;
  --anatomy-shade-0:#dcdcd9;--anatomy-shade-1:#e5e5e2;--anatomy-shade-2:#ededea;--anatomy-shade-3:#f4f4f1;
  --anatomy-lit-top:#ffffff;--anatomy-lit-shade:#eeeeeb;
  --anatomy-hi:#26262a;--anatomy-mid:#8a8a8f;--anatomy-lo:#b4b4b8;--anatomy-faint:#d4d4d6;--anatomy-lit:#000000;
  --anatomy-halo:#8a8a80;--anatomy-halo-opacity:.32;--anatomy-dot:#3a3a3e;
  --anatomy-red:#e5484d;--anatomy-green:#30a46c;--anatomy-blue:#3e63dd;
  --anatomy-lift:inset 0 1px 0 0 #ffffff,0 0 0 1px #0000000f,0 1px 1px -.5px #0000000a,0 3px 3px -1.5px #0000000a,0 6px 6px -3px #0000000a,0 12px 12px -6px #0000000a;
}
.iso-svg{display:block;width:100%;height:auto;overflow:visible}
.iso-svg path,.iso-svg circle{vector-effect:non-scaling-stroke}
.iso-fill{fill:var(--anatomy-paper);stroke:none}
.iso-solid[data-lit]>.iso-fill{fill:var(--anatomy-face)}
.iso-shade,.iso-top{stroke:none}
.iso-shade[data-shade="0"]{fill:var(--anatomy-shade-0)}
.iso-shade[data-shade="1"]{fill:var(--anatomy-shade-1)}
.iso-shade[data-shade="2"]{fill:var(--anatomy-shade-2)}
.iso-shade[data-shade="3"]{fill:var(--anatomy-shade-3)}
.iso-top{fill:var(--anatomy-top)}
.iso-solid[data-lit]>.iso-top{fill:var(--anatomy-lit-top)}
.iso-solid[data-lit]>.iso-shade{fill:var(--anatomy-lit-shade)}
.iso-solid[data-seamless]>.iso-shade,.iso-solid[data-seamless]>.iso-top{stroke-width:.4;stroke-linejoin:round}
.iso-solid[data-seamless]>.iso-shade[data-shade="0"]{stroke:var(--anatomy-shade-0)}
.iso-solid[data-seamless]>.iso-shade[data-shade="1"]{stroke:var(--anatomy-shade-1)}
.iso-solid[data-seamless]>.iso-shade[data-shade="2"]{stroke:var(--anatomy-shade-2)}
.iso-solid[data-seamless]>.iso-shade[data-shade="3"]{stroke:var(--anatomy-shade-3)}
.iso-solid[data-seamless]>.iso-top{stroke:var(--anatomy-top)}
.iso-solid[data-seamless][data-lit]>.iso-top{stroke:var(--anatomy-lit-top)}
.iso-solid[data-seamless][data-lit]>.iso-shade{stroke:var(--anatomy-lit-shade)}
.iso-solid[data-lit]>.iso-edge{stroke:var(--anatomy-lit)}
.iso-halo{fill:var(--anatomy-halo);stroke:none;filter:blur(9px);opacity:var(--anatomy-halo-opacity);transform:translateY(3px)}
.iso-line{fill:none;stroke:var(--anatomy-lo);stroke-width:var(--anatomy-weight);stroke-linecap:round;stroke-linejoin:round}
.iso-line[data-tone="hi"]{stroke:var(--anatomy-hi)}
.iso-line[data-tone="mid"]{stroke:var(--anatomy-mid)}
.iso-line[data-tone="lo"]{stroke:var(--anatomy-lo)}
.iso-line[data-tone="faint"]{stroke:var(--anatomy-faint)}
.iso-line[data-tone="lit"]{stroke:var(--anatomy-lit)}
.iso-line[data-tone="red"]{stroke:var(--anatomy-red)}
.iso-line[data-tone="green"]{stroke:var(--anatomy-green)}
.iso-line[data-tone="blue"]{stroke:var(--anatomy-blue)}
.iso-line[data-dotted]{stroke-dasharray:.01 3.5;stroke-width:1}
.iso-line[data-dashed]{stroke-dasharray:3 3}
.iso-line[data-flow]{stroke-dasharray:2 6}
.iso-wire-end{fill:var(--anatomy-paper);stroke:var(--anatomy-lo);stroke-width:var(--anatomy-weight)}
.iso-wire[data-tone="hi"] .iso-wire-end{stroke:var(--anatomy-hi)}
.iso-wire[data-tone="mid"] .iso-wire-end{stroke:var(--anatomy-mid)}
.iso-wire[data-tone="faint"] .iso-wire-end{stroke:var(--anatomy-faint)}
.iso-wire[data-tone="lit"] .iso-wire-end{stroke:var(--anatomy-lit)}
.iso-dots circle{fill:var(--anatomy-dot);stroke:none;opacity:.32}
.iso-dots[data-tone="hi"] circle{opacity:.85}
.iso-dots[data-tone="mid"] circle{opacity:.45}
.iso-dots[data-tone="lo"] circle{opacity:.22}
.iso-dots[data-tone="faint"] circle{opacity:.12}
.iso-face-text{fill:var(--anatomy-mid);font-family:var(--anatomy-mono);letter-spacing:.04em}
.iso-face-text[data-tone="hi"]{fill:var(--anatomy-hi)}
.iso-face-text[data-tone="lo"]{fill:var(--anatomy-lo)}
.iso-face-text[data-tone="faint"]{fill:var(--anatomy-faint)}
.tb-body{fill:var(--anatomy-shade-2);stroke:none}
.tb-shine{fill:var(--anatomy-top);stroke:none}
.tb-shade{fill:var(--anatomy-shade-0);stroke:none}
.tb-ring{fill:none;stroke:var(--anatomy-lo);stroke-width:.45;stroke-linecap:butt;stroke-linejoin:round}
.tb-ring[data-tone="mid"]{stroke:var(--anatomy-mid)}
.tb-ring[data-tone="faint"]{stroke:var(--anatomy-faint)}
.tb-ring[data-tone="hi"]{stroke:var(--anatomy-hi)}
@keyframes iso-flow{to{stroke-dashoffset:-32}}
@keyframes iso-pulse{0%,100%{opacity:.18}12%{opacity:1}40%{opacity:.18}}
.iso-line[data-flow]{animation:iso-flow 1600ms linear infinite}
.iso-dots circle[data-pulse]{animation:iso-pulse 1600ms steps(1,end) infinite;animation-delay:var(--pulse-at,0ms)}
.iso-figure{margin:32px 0 36px}
.iso-plate{position:relative;padding:52px 24px;border-radius:0;background:var(--anatomy-card);box-shadow:0 0 0 1px var(--anatomy-mid);--anatomy-paper:var(--anatomy-card)}
.iso-plate-corners{position:absolute;inset:18px 20px;pointer-events:none}
.iso-plate-corner{position:absolute;color:var(--anatomy-muted);font-family:var(--anatomy-mono);font-size:10.5px;line-height:1;letter-spacing:.04em;white-space:nowrap}
.iso-plate-corner[data-corner="fig"]{top:0;left:0;color:var(--anatomy-text)}
.iso-plate-corner[data-corner="title"]{top:0;right:0;text-transform:uppercase;letter-spacing:.1em}
.iso-plate-corner[data-corner="hint"]{bottom:0;left:0;text-transform:uppercase;letter-spacing:.1em}
.iso-plate-corner[data-corner="readout"]{right:0;bottom:0;color:var(--anatomy-text);font-variant-numeric:tabular-nums}
.iso-plate .iso-svg{margin:0 auto}
.iso-legend{display:grid;gap:8px;margin-top:12px;color:var(--anatomy-muted);font-size:13px;line-height:1.55}
.iso-keys{display:flex;flex-wrap:wrap;gap:6px 18px}
.iso-key{display:inline-flex;align-items:center;gap:7px}
.iso-swatch{width:16px;height:10px;flex:none;overflow:visible}
.iso-swatch path{fill:none;stroke:var(--anatomy-hi);stroke-width:1;vector-effect:non-scaling-stroke;stroke-linejoin:round;stroke-linecap:round}
.iso-swatch[data-mark="raised"] path,.iso-swatch[data-mark="flat"] path{stroke:var(--anatomy-mid)}
.iso-swatch[data-mark="lit"] path{stroke:var(--anatomy-lit)}
.iso-swatch[data-mark="dim"] path{stroke:var(--anatomy-lo)}
.iso-swatch[data-mark="dotted"] path{stroke-dasharray:.01 3;stroke-width:1.4}
.iso-swatch[data-mark="dashed"] path{stroke-dasharray:3 2.5}
.iso-swatch[data-mark="red"] path{stroke:var(--anatomy-red)}
.iso-swatch[data-mark="green"] path{stroke:var(--anatomy-green)}
.iso-swatch[data-mark="blue"] path{stroke:var(--anatomy-blue)}
.iso-swatch-crease{stroke:var(--anatomy-lo)!important}
@media (max-width:560px){.iso-plate{padding:48px 12px 70px}.iso-plate-corner[data-corner="hint"]{bottom:18px}}
@media (prefers-reduced-motion:reduce){.iso-line[data-flow],.iso-dots circle[data-pulse]{animation:none}}
`;

const P = {"origin":[326.06385403212073,251.36257582186377],"scale":1.2429967698070885,"azimuth":50,"elevation":30};
const PATH = [[-38,-28],[-36.74852427967815,-27.901506724761102],[-35.52786404500042,-27.60845213036123],[-34.368076002083626,-27.128052193506942],[-33.29771798166021,-26.47213595499958],[-32.34314575050762,-25.65685424949238],[-31.52786404500042,-24.702282018339787],[-30.871947806493058,-23.631923997916374],[-30.39154786963877,-22.47213595499958],[-30.098493275238898,-21.251475720321846],[-30,-20],[-30,8],[-30.098493275238898,9.251475720321848],[-30.39154786963877,10.47213595499958],[-30.871947806493058,11.631923997916374],[-31.52786404500042,12.702282018339785],[-32.34314575050762,13.65685424949238],[-33.29771798166021,14.47213595499958],[-34.368076002083626,15.128052193506942],[-35.52786404500042,15.60845213036123],[-36.74852427967815,15.901506724761102],[-38,16],[-74,16],[-75.25147572032185,15.901506724761102],[-76.47213595499957,15.60845213036123],[-77.63192399791637,15.128052193506942],[-78.70228201833979,14.47213595499958],[-79.65685424949238,13.65685424949238],[-80.47213595499957,12.702282018339787],[-81.12805219350695,11.631923997916374],[-81.60845213036123,10.47213595499958],[-81.9015067247611,9.251475720321848],[-82,8.000000000000002],[-82,-20],[-81.9015067247611,-21.251475720321846],[-81.60845213036123,-22.47213595499958],[-81.12805219350695,-23.631923997916374],[-80.47213595499957,-24.702282018339783],[-79.65685424949238,-25.65685424949238],[-78.70228201833979,-26.47213595499958],[-77.63192399791637,-27.128052193506942],[-76.47213595499959,-27.60845213036123],[-75.25147572032185,-27.901506724761102],[-74,-28],[-56,-28],[-56,-16],[-56,-16],[-53.77479066043686,-15.749279121818237],[-51.66116260882442,-15.009688679024192],[-49.76510198141266,-13.818314824680298],[-48.1816851753197,-12.234898018587334],[-46.990311320975806,-10.33883739117558],[-46.25072087818177,-8.225209339563143],[-46,-6],[-46.25072087818177,-3.774790660436856],[-46.990311320975806,-1.6611626088244185],[-48.1816851753197,0.2348980185873346],[-49.76510198141266,1.8183148246802947],[-51.66116260882442,3.009688679024192],[-53.77479066043686,3.749279121818237],[-56,4],[-58.225209339563136,3.749279121818237],[-60.33883739117558,3.009688679024192],[-62.23489801858734,1.8183148246802956],[-63.8183148246803,0.2348980185873355],[-65.0096886790242,-1.6611626088244176],[-65.74927912181823,-3.774790660436855],[-66,-5.999999999999999],[-65.74927912181823,-8.225209339563134],[-65.0096886790242,-10.33883739117558],[-63.8183148246803,-12.234898018587334],[-62.23489801858734,-13.818314824680296],[-60.33883739117557,-15.009688679024194],[-58.22520933956314,-15.749279121818237],[-56,-16],[-56,-16],[-56,-28],[-38,-28]];
const G0 = -25, C0 = -56, SP_DY = 20;
const MAP = {"s":0.8,"u0":138.8,"z0":100};
const WORK_TOP = 22;
const FEED = 22;           // mm/s along the path
const RATE = 20;           // twin samples per second
const LATENCY = 0.06;      // s from sample to screen
const stage = document.querySelector(".iso-stage");
const svg = stage.querySelector("svg");
const $ = (n) => svg.querySelector('[data-part="' + n + '"]');
const gantryEl = $("gantry"), carEl = $("carriage"), cutEl = $("cut"), traceEl = $("trace");
const beamEl = $("twin-beam"), xEl = $("twin-x"), dotEl = $("twin-dot"), ringEl = $("twin-ring"), textEl = $("scr-text");
const linkEl = $("link"), led1 = $("link-led"), led2 = $("sync-led");
const readout = document.querySelector("[data-readout]");
const status = document.querySelector("[data-status]");
const still = matchMedia("(prefers-reduced-motion: reduce)");

const seg = []; let total = 0;
for (let i = 0; i < PATH.length - 1; i++) { const l = Math.hypot(PATH[i+1][0]-PATH[i][0], PATH[i+1][1]-PATH[i][1]); seg.push(l); total += l; }
function pointAt(s) { s = ((s % total) + total) % total; for (let i = 0; i < seg.length; i++) { if (s <= seg[i]) { const t = seg[i] ? s / seg[i] : 0; return [PATH[i][0] + (PATH[i+1][0]-PATH[i][0]) * t, PATH[i][1] + (PATH[i+1][1]-PATH[i][1]) * t]; } s -= seg[i]; } return PATH[PATH.length-1]; }
const toScreen = (x, y) => [MAP.u0 + MAP.s * x, -(100 - MAP.s * (y + 34))];

let clock = 0, dist = 0, link = true, frame = 0, previous = 0, visible = false;
let samples = [], nextSample = 0, twin = pointAt(0), cutPts = [], trace = [], linkClock = 0, tourClock = 0, touring = !still.matches, idle = 0;

function place(pos) {
  const [x, y] = pos;
  gantryEl.setAttribute("transform", translateAlong(P, [0, y - SP_DY - G0, 0]));
  carEl.setAttribute("transform", translateAlong(P, [x - C0, 0, 0]));
}
function drawTwin() {
  const [u, v] = toScreen(twin[0], twin[1]);
  beamEl.setAttribute("d", "M62 " + v.toFixed(2) + "H126");
  xEl.setAttribute("d", "M" + u.toFixed(2) + " -44V-106");
  for (const el of [dotEl, ringEl]) { el.setAttribute("cx", u.toFixed(2)); el.setAttribute("cy", v.toFixed(2)); }
  traceEl.setAttribute("d", trace.length > 1 ? "M" + trace.map(([a, b]) => { const [p, q] = toScreen(a, b); return p.toFixed(1) + " " + q.toFixed(1); }).join("L") : "");
}
function drawCut() {
  if (cutPts.length < 2) return;
  cutEl.setAttribute("d", "M" + cutPts.map((p) => { const [a, b] = iso([p[0], p[1], WORK_TOP], P); return a.toFixed(1) + " " + b.toFixed(1); }).join("L"));
}
function setLink(on) {
  if (on === link) return;
  link = on; linkClock = 0;
  linkEl.toggleAttribute("data-off", !on);
  led1.style.opacity = on ? "" : "0.15"; led2.style.opacity = on ? "" : "0.15";
  textEl.textContent = on ? "SYNC · 20 Hz" : "NO LINK";
  ringEl.toggleAttribute("data-off", !on);
  if (status) status.textContent = on ? "Đã nối lại: bản sao bắt kịp máy." : "Đã ngắt: bản sao dừng ở mẫu cuối.";
}
function step(dt) {
  clock += dt;
  dist += FEED * dt;
  const pos = pointAt(dist);
  place(pos);
  if (dist <= total + 1) { cutPts.push(pos); drawCut(); }
  if (clock >= nextSample) { samples.push({ t: clock, p: pos }); nextSample = clock + 1 / RATE; if (samples.length > 40) samples.shift(); }
  if (link) {
    let shown = null;
    for (const s of samples) if (s.t <= clock - LATENCY) shown = s;
    if (shown && shown.p !== twin) { twin = shown.p; trace.push(twin); if (trace.length > 120) trace.shift(); }
  }
  drawTwin();
  const err = Math.hypot(pos[0] - twin[0], pos[1] - twin[1]);
  const text = "X " + pos[0].toFixed(1) + " · Y " + pos[1].toFixed(1) + " · " + (link ? "trễ " : "lệch ") + err.toFixed(1) + " mm";
  if (readout.textContent !== text) readout.textContent = text;
}
function tick(now) {
  const dt = previous ? Math.min((now - previous) / 1000, 1 / 30) : 1 / 60;
  previous = now;
  if (touring) { tourClock += dt; const t = tourClock % 16; setLink(!(t > 11 && t < 14.5)); }
  step(dt);
  frame = visible && !still.matches ? requestAnimationFrame(tick) : 0;
}
function run() { if (!frame && visible && !still.matches) { previous = 0; frame = requestAnimationFrame(tick); } }
function toggle() {
  touring = false; setLink(!link);
  clearTimeout(idle); idle = setTimeout(() => { touring = true; tourClock = 0; setLink(true); }, 10000);
}
new IntersectionObserver((e) => { visible = e[e.length - 1].isIntersecting; if (visible) run(); }, { rootMargin: "120px 0px" }).observe(stage);
svg.addEventListener("click", toggle);
stage.addEventListener("keydown", (e) => { if (e.key === " " || e.key === "Enter") { e.preventDefault(); toggle(); } });
// settle a first frame
for (let i = 0; i < 90; i++) step(1 / 60);
</script>
</body>
</html>
