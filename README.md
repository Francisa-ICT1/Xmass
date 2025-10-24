<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>G11-Numbers Christmas Party — December 20, 2025</title>
  <style>
    /* ----- Variables & Reset ----- */
    :root{
      --bg:#0b1020;
      --card:#0f1724;
      --accent:#ffcb6b;
      --accent-2:#ff6b6b;
      --muted:#b9c3d3;
      --glass: rgba(255,255,255,0.03);
      --radius:14px;
      --max-w:980px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:
        radial-gradient(600px 300px at 10% 10%, rgba(255,203,107,0.04), transparent 6%),
        radial-gradient(600px 300px at 90% 90%, rgba(255,107,107,0.03), transparent 6%),
        var(--bg);
      color:#eef6ff;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:28px;
      -webkit-font-smoothing:antialiased;
    }
    /* ----- Card ----- */
    .poster{
      width:100%;
      max-width:var(--max-w);
      background: linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));
      border-radius:18px;
      overflow:hidden;
      box-shadow: 0 18px 50px rgba(2,6,23,0.7);
      display:grid;
      grid-template-columns: 1fr 380px;
      gap:20px;
    }
    @media (max-width:900px){
      .poster{grid-template-columns:1fr; padding-bottom:12px}
    }
    /* ----- Header + Nav ----- */
    header{
      grid-column:1 / -1;
      display:flex;
      align-items:center;
      gap:16px;
      padding:20px 24px;
      background: linear-gradient(90deg, rgba(255,203,107,0.06), rgba(255,107,107,0.03));
    }
    .brand{
      display:flex;
      gap:12px;
      align-items:center;
    }
    .logo{
      width:64px;
      height:64px;
      border-radius:12px;
      background:linear-gradient(135deg,var(--accent),var(--accent-2));
      display:grid;
      place-items:center;
      font-weight:800;
      color:#2b0b06;
      font-size:18px;
      box-shadow:0 6px 18px rgba(0,0,0,0.35);
    }
    h1{margin:0; font-size:20px}
    p.lead{margin:0; color:var(--muted); font-size:13px}
    nav{margin-left:auto; display:flex; gap:12px; align-items:center}
    nav a{color:var(--muted); text-decoration:none; font-size:13px}
    /* ----- Left: Main content ----- */
    main{
      padding:22px;
      display:flex;
      flex-direction:column;
      gap:16px;
      background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);
      border-radius:10px;
      margin:18px;
    }
    .hero{
      display:flex;
      gap:16px;
      align-items:flex-start;
      flex-wrap:wrap;
    }
    figure{
      margin:0;
      width:210px;
      min-width:140px;
      border-radius:12px;
      overflow:hidden;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
      border:1px solid rgba(255,255,255,0.03);
      background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));
    }
    figure img{display:block; width:100%; height:100%; object-fit:cover}
    figcaption{padding:8px; font-size:13px; color:var(--muted); text-align:center}
    .main-info{flex:1; min-width:220px}
    .tag{
      display:inline-block;
      background:linear-gradient(90deg,var(--accent),var(--accent-2));
      color:#2b0b06;
      padding:6px 10px;
      border-radius:999px;
      font-weight:700;
      margin-bottom:10px;
      font-size:13px;
    }
    .grid{
      display:grid;
      grid-template-columns:repeat(2,1fr);
      gap:10px;
      margin-top:10px;
    }
    @media (max-width:600px){
      .grid{grid-template-columns:1fr}
    }
    .info{
      background:var(--glass);
      padding:12px;
      border-radius:10px;
      font-size:14px;
    }
    .info h4{margin:0 0 6px; font-size:13px}
    .info p{margin:0; color:var(--muted); font-size:13px}
    /* ----- Right: Aside / sidebar ----- */
    aside{
      padding:18px;
      border-radius:10px;
      margin:18px;
      background: linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));
      display:flex;
      flex-direction:column;
      gap:14px;
    }
    .schedule{
      background:linear-gradient(180deg, rgba(255,255,255,0.015), transparent);
      padding:12px;
      border-radius:10px;
    }
    .schedule h3{margin:0 0 8px; font-size:15px}
    .slot{font-size:14px; color:var(--muted); margin-bottom:6px}
    .rsvp{
      margin-top:auto;
      display:flex;
      flex-direction:column;
      gap:10px;
    }
    .btn{
      display:inline-block;
      text-decoration:none;
      text-align:center;
      padding:11px 14px;
      border-radius:12px;
      font-weight:700;
      letter-spacing:0.2px;
      cursor:pointer;
    }
    .primary{
      background: linear-gradient(90deg,var(--accent),var(--accent-2));
      color:#2b0b06;
      box-shadow: 0 10px 30px rgba(255,107,107,0.08);
    }
    .ghost{
      background:transparent;
      color:var(--muted);
      border:1px solid rgba(255,255,255,0.06);
    }
    footer{
      grid-column:1 / -1;
      padding:14px 22px;
      display:flex;
      justify-content:space-between;
      align-items:center;
      color:var(--muted);
      font-size:13px;
      border-top:1px dashed rgba(255,255,255,0.02);
    }
    small.note{color:var(--muted); font-size:12px}
    /* subtle ornament (pure CSS) */
    .ornament{
      position:relative;
    }
    .ornament::after{
      content:"❄";
      position:absolute;
      right:-8px;
      top:-12px;
      font-size:22px;
      opacity:0.12;
    }
  </style>
</head>
<body>
  <article class="poster" aria-labelledby="title">
    <header>
      <div class="brand" role="img" aria-label="G11-B badge">
        <div class="logo">G11</div>
        <div>
          <h1 id="title">G11-B Holiday Jolly Fest — 2025</h1>
          <p class="lead">A night of laughter, food, games and a very special guest: a cute cat! 🐾</p>
        </div>
      </div>
      <nav aria-label="poster navigation">
