# <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HYZO | Professional Cleaning Solutions — Cleaning You Can Trust</title>
<meta name="description" content="HYZO manufactures premium professional cleaning products — toilet cleaners, dishwash liquid, phenyl, floor & glass cleaners — for homes, hotels, hospitals & industries. Become a HYZO dealer today.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@500;600;700;800;900&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --royal:#0057D9;
    --royal-dark:#003C99;
    --emerald:#28A745;
    --emerald-dark:#1E7A34;
    --white:#FFFFFF;
    --grey:#F4F6F9;
    --grey-mid:#E4E9F0;
    --ink:#0B1B34;
    --ink-soft:#4A5872;
    --glass: rgba(255,255,255,0.14);
    --glass-brd: rgba(255,255,255,0.35);
    --grad: linear-gradient(135deg, var(--royal) 0%, var(--emerald) 100%);
    --grad-soft: linear-gradient(135deg, rgba(0,87,217,0.12), rgba(40,167,69,0.12));
    --shadow: 0 20px 60px rgba(11,27,52,0.12);
    --bg: var(--white);
    --surface: var(--grey);
    --text: var(--ink);
    --text-soft: var(--ink-soft);
    --nav-bg: rgba(255,255,255,0.72);
    --card-bg: #ffffff;
    --border: rgba(11,27,52,0.08);
  }
  [data-theme="dark"]{
    --bg:#070D1A;
    --surface:#0E1830;
    --text:#EAF0FF;
    --text-soft:#AEBBD6;
    --nav-bg: rgba(7,13,26,0.72);
    --card-bg:#0F1B36;
    --border: rgba(255,255,255,0.08);
    --glass: rgba(255,255,255,0.06);
    --glass-brd: rgba(255,255,255,0.14);
    --shadow: 0 20px 60px rgba(0,0,0,0.45);
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Poppins', sans-serif;
    background:var(--bg);
    color:var(--text);
    overflow-x:hidden;
    transition:background .4s ease, color .4s ease;
  }
  h1,h2,h3,h4{font-family:'Montserrat', sans-serif; letter-spacing:-0.02em;}
  a{text-decoration:none; color:inherit;}
  ul{list-style:none;}
  img{max-width:100%; display:block;}
  .container{max-width:1240px; margin:0 auto; padding:0 24px;}
  section{position:relative; padding:110px 0;}
  .eyebrow{
    display:inline-flex; align-items:center; gap:8px;
    font-family:'Montserrat',sans-serif; font-weight:700; font-size:12.5px;
    letter-spacing:2.5px; text-transform:uppercase; color:var(--royal);
    background:var(--grad-soft); padding:8px 16px; border-radius:100px; margin-bottom:20px;
  }
  [data-theme="dark"] .eyebrow{color:#6FA6FF;}
  .eyebrow::before{content:''; width:6px; height:6px; border-radius:50%; background:var(--emerald);}
  .sec-title{font-size:clamp(28px,4vw,44px); font-weight:800; margin-bottom:16px; line-height:1.15;}
  .sec-sub{font-size:16.5px; color:var(--text-soft); max-width:640px; line-height:1.7; margin-bottom:56px;}
  .center{text-align:center; margin-left:auto; margin-right:auto;}
  .btn{
    display:inline-flex; align-items:center; justify-content:center; gap:10px;
    font-family:'Montserrat',sans-serif; font-weight:700; font-size:14.5px;
    padding:16px 32px; border-radius:100px; cursor:pointer; border:none;
    transition:transform .25s ease, box-shadow .25s ease; white-space:nowrap;
  }
  .btn-primary{background:var(--grad); color:#fff; box-shadow:0 14px 30px rgba(0,87,217,0.35);}
  .btn-primary:hover{transform:translateY(-3px); box-shadow:0 20px 40px rgba(0,87,217,0.45);}
  .btn-ghost{background:var(--glass); color:var(--text); border:1px solid var(--glass-brd); backdrop-filter:blur(12px);}
  .btn-ghost:hover{transform:translateY(-3px); background:rgba(255,255,255,0.22);}
  .btn-outline{background:transparent; border:1.5px solid var(--border); color:var(--text);}
  .btn-outline:hover{border-color:var(--royal); color:var(--royal); transform:translateY(-2px);}

  /* ===== NAV ===== */
  #nav{
    position:fixed; top:0; left:0; width:100%; z-index:1000;
    background:var(--nav-bg); backdrop-filter:blur(18px) saturate(160%);
    border-bottom:1px solid var(--border);
    transition:padding .3s ease;
  }
  .nav-row{display:flex; align-items:center; justify-content:space-between; padding:18px 24px;}
  .logo{display:flex; align-items:center; gap:10px; font-family:'Montserrat',sans-serif; font-weight:900; font-size:24px;}
  .logo-mark{
    width:38px; height:38px; border-radius:11px; background:var(--grad);
    display:flex; align-items:center; justify-content:center; color:#fff; font-size:18px; font-weight:900;
    box-shadow:0 8px 18px rgba(0,87,217,0.4);
  }
  .logo-text span{background:var(--grad); -webkit-background-clip:text; background-clip:text; color:transparent;}
  .nav-links{display:flex; align-items:center; gap:36px;}
  .nav-links a{font-size:14.5px; font-weight:500; color:var(--text-soft); transition:color .2s;}
  .nav-links a:hover{color:var(--royal);}
  .nav-actions{display:flex; align-items:center; gap:14px;}
  .theme-toggle{
    width:44px; height:44px; border-radius:50%; border:1px solid var(--border);
    background:var(--surface); cursor:pointer; display:flex; align-items:center; justify-content:center;
    font-size:18px; transition:transform .2s;
  }
  .theme-toggle:hover{transform:rotate(20deg);}
  .burger{display:none; flex-direction:column; gap:5px; cursor:pointer; background:none; border:none;}
  .burger span{width:26px; height:2.5px; background:var(--text); border-radius:2px;}
  .mobile-menu{
    display:none; position:fixed; top:74px; left:0; width:100%; background:var(--bg);
    border-bottom:1px solid var(--border); padding:20px 24px; flex-direction:column; gap:18px; z-index:999;
  }
  .mobile-menu.open{display:flex;}

  /* ===== HERO ===== */
  #hero{
    min-height:100vh; display:flex; align-items:center; padding-top:120px;
    background:
      radial-gradient(circle at 15% 20%, rgba(0,87,217,0.16), transparent 45%),
      radial-gradient(circle at 85% 75%, rgba(40,167,69,0.16), transparent 50%),
      var(--bg);
    position:relative; overflow:hidden;
  }
  .bubble{
    position:absolute; border-radius:50%;
    background:radial-gradient(circle at 32% 28%, rgba(255,255,255,0.85), rgba(0,87,217,0.12) 60%, transparent 75%);
    filter:blur(0.3px); animation:float 9s ease-in-out infinite;
    opacity:0.75;
  }
  [data-theme="dark"] .bubble{background:radial-gradient(circle at 32% 28%, rgba(255,255,255,0.35), rgba(40,167,69,0.15) 60%, transparent 75%);}
  @keyframes float{
    0%,100%{transform:translateY(0) translateX(0);}
    50%{transform:translateY(-40px) translateX(18px);}
  }
  .splash-ring{
    position:absolute; border-radius:50%; border:1.5px solid rgba(0,87,217,0.18);
    animation:ripple 6s ease-out infinite;
  }
  [data-theme="dark"] .splash-ring{border-color:rgba(111,166,255,0.25);}
  @keyframes ripple{
    0%{transform:scale(0.8); opacity:0.6;}
    100%{transform:scale(1.6); opacity:0;}
  }
  .hero-grid{display:grid; grid-template-columns:1.05fr 0.95fr; gap:60px; align-items:center; position:relative; z-index:2;}
  .hero-title{font-size:clamp(36px,5.2vw,64px); font-weight:900; line-height:1.08; margin-bottom:22px;}
  .hero-title .grad-text{background:var(--grad); -webkit-background-clip:text; background-clip:text; color:transparent;}
  .hero-sub{font-size:18px; color:var(--text-soft); line-height:1.7; max-width:520px; margin-bottom:36px;}
  .hero-btns{display:flex; gap:16px; flex-wrap:wrap; margin-bottom:44px;}
  .hero-stats{display:flex; gap:36px; flex-wrap:wrap;}
  .hero-stats div b{font-family:'Montserrat',sans-serif; font-size:24px; font-weight:800; display:block;}
  .hero-stats div span{font-size:12.5px; color:var(--text-soft); text-transform:uppercase; letter-spacing:1px;}
  .hero-visual{position:relative; height:520px; display:flex; align-items:center; justify-content:center;}
  .glass-panel{
    position:absolute; inset:0; margin:auto; width:100%; max-width:400px; height:460px;
    background:var(--glass); border:1px solid var(--glass-brd); border-radius:32px;
    backdrop-filter:blur(20px); box-shadow:var(--shadow);
  }
  .bottle-hero{
    position:relative; z-index:3; width:150px; height:340px; border-radius:26px 26px 40px 40px;
    background:linear-gradient(160deg, var(--royal), var(--emerald));
    box-shadow:0 30px 60px rgba(0,87,217,0.4), inset 0 0 40px rgba(255,255,255,0.25);
    animation:bob 5s ease-in-out infinite;
  }
  .bottle-hero::before{
    content:''; position:absolute; top:-28px; left:50%; transform:translateX(-50%);
    width:52px; height:36px; border-radius:8px 8px 0 0; background:var(--royal-dark);
  }
  .bottle-hero::after{
    content:''; position:absolute; top:12%; left:14%; width:22%; height:60%;
    background:linear-gradient(rgba(255,255,255,0.55), rgba(255,255,255,0));
    border-radius:50px; filter:blur(2px);
  }
  @keyframes bob{0%,100%{transform:translateY(0) rotate(-2deg);} 50%{transform:translateY(-18px) rotate(2deg);}}
  .bottle-side{position:absolute; z-index:2; width:90px; height:200px; border-radius:20px 20px 32px 32px; opacity:0.85;}
  .bottle-side.left{left:6%; bottom:6%; background:linear-gradient(160deg, var(--emerald), #7ee08e); animation:bob 6s ease-in-out infinite .5s;}
  .bottle-side.right{right:4%; top:8%; background:linear-gradient(160deg, var(--royal), #6fa6ff); animation:bob 5.5s ease-in-out infinite 1s;}
  .scroll-cue{position:absolute; bottom:34px; left:50%; transform:translateX(-50%); font-size:12px; color:var(--text-soft); letter-spacing:2px; text-transform:uppercase; display:flex; flex-direction:column; align-items:center; gap:8px; z-index:3;}
  .scroll-cue span{width:1px; height:34px; background:var(--text-soft); position:relative; overflow:hidden;}
  .scroll-cue span::after{content:''; position:absolute; top:-100%; left:0; width:100%; height:100%; background:var(--royal); animation:scrolldown 1.8s ease-in-out infinite;}
  @keyframes scrolldown{0%{top:-100%;} 100%{top:100%;}}

  /* ===== ABOUT ===== */
  #about{background:var(--surface);}
  .about-grid{display:grid; grid-template-columns:1fr 1fr; gap:70px; align-items:center;}
  .about-copy p{color:var(--text-soft); line-height:1.85; margin-bottom:18px; font-size:15.5px;}
  .counters{display:grid; grid-template-columns:1fr 1fr; gap:24px; margin-top:20px;}
  .counter-card{
    background:var(--card-bg); border:1px solid var(--border); border-radius:20px; padding:28px 24px;
    box-shadow:var(--shadow); text-align:center;
  }
  .counter-card b{font-family:'Montserrat',sans-serif; font-size:38px; font-weight:900; background:var(--grad); -webkit-background-clip:text; background-clip:text; color:transparent; display:block;}
  .counter-card span{font-size:13px; color:var(--text-soft); text-transform:uppercase; letter-spacing:1px;}

  /* ===== PRODUCTS ===== */
  .products-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:30px;}
  .product-card{
    background:var(--card-bg); border:1px solid var(--border); border-radius:26px; padding:32px 28px;
    position:relative; overflow:hidden; transition:transform .35s ease, box-shadow .35s ease;
  }
  .product-card:hover{transform:translateY(-10px); box-shadow:var(--shadow);}
  .product-card::before{
    content:''; position:absolute; top:-60px; right:-60px; width:180px; height:180px; border-radius:50%;
    background:var(--grad-soft); opacity:0.7;
  }
  .bottle-wrap{height:190px; display:flex; align-items:center; justify-content:center; position:relative; z-index:1;}
  .mini-bottle{width:64px; height:150px; border-radius:14px 14px 24px 24px; position:relative; box-shadow:0 18px 30px rgba(0,0,0,0.15);}
  .mini-bottle::before{content:''; position:absolute; top:-14px; left:50%; transform:translateX(-50%); width:24px; height:16px; border-radius:5px 5px 0 0; background:rgba(0,0,0,0.25);}
  .mini-bottle::after{content:''; position:absolute; top:10%; left:16%; width:20%; height:55%; background:linear-gradient(rgba(255,255,255,0.55),transparent); border-radius:20px;}
  .product-card h3{font-size:20px; font-weight:700; margin:18px 0 8px; position:relative; z-index:1;}
  .product-tags{display:flex; gap:8px; flex-wrap:wrap; margin-bottom:14px; position:relative; z-index:1;}
  .tag{font-size:11px; font-weight:600; background:var(--surface); border:1px solid var(--border); padding:5px 11px; border-radius:100px; color:var(--text-soft);}
  .product-card ul{margin-bottom:16px; position:relative; z-index:1;}
  .product-card ul li{font-size:13.5px; color:var(--text-soft); padding-left:18px; position:relative; margin-bottom:6px; line-height:1.5;}
  .product-card ul li::before{content:'✓'; position:absolute; left:0; color:var(--emerald); font-weight:700;}
  .product-meta{font-size:12.5px; color:var(--text-soft); margin-bottom:18px; position:relative; z-index:1;}
  .product-btns{display:flex; gap:10px; position:relative; z-index:1;}
  .product-btns .btn{padding:11px 18px; font-size:12.5px; flex:1;}

  /* ===== WHY CHOOSE / STANDARDS ===== */
  .icon-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:24px;}
  .icon-card{
    background:var(--card-bg); border:1px solid var(--border); border-radius:20px; padding:30px 24px;
    text-align:center; transition:transform .3s ease;
  }
  .icon-card:hover{transform:translateY(-6px);}
  .icon-circle{
    width:60px; height:60px; border-radius:18px; margin:0 auto 18px; display:flex; align-items:center; justify-content:center;
    background:var(--grad); font-size:26px; color:#fff; box-shadow:0 12px 24px rgba(0,87,217,0.3);
  }
  .icon-card h4{font-size:16px; font-weight:700; margin-bottom:8px;}
  .icon-card p{font-size:13px; color:var(--text-soft); line-height:1.6;}

  /* ===== INDUSTRIES ===== */
  .industry-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:22px;}
  .industry-card{
    background:linear-gradient(160deg, var(--card-bg), var(--surface)); border:1px solid var(--border);
    border-radius:18px; padding:26px 20px; text-align:center; font-weight:600; font-size:14.5px;
    transition:all .3s ease; cursor:default;
  }
  .industry-card:hover{background:var(--grad); color:#fff; transform:scale(1.04);}
  .industry-card .ic-emoji{font-size:30px; display:block; margin-bottom:12px;}

  /* ===== DEALER FORM ===== */
  #dealer{background:var(--surface);}
  .dealer-wrap{display:grid; grid-template-columns:1fr 1.15fr; gap:60px; align-items:center;}
  .dealer-perks li{display:flex; gap:12px; align-items:flex-start; margin-bottom:18px; font-size:14.5px; color:var(--text-soft);}
  .dealer-perks li::before{content:'✓'; color:var(--emerald); font-weight:800; font-size:16px;}
  .form-card{background:var(--card-bg); border:1px solid var(--border); border-radius:26px; padding:40px; box-shadow:var(--shadow);}
  .form-row{display:grid; grid-template-columns:1fr 1fr; gap:16px; margin-bottom:16px;}
  .form-group{margin-bottom:16px;}
  .form-group label{font-size:12.5px; font-weight:600; text-transform:uppercase; letter-spacing:0.5px; color:var(--text-soft); display:block; margin-bottom:7px;}
  .form-group input, .form-group select, .form-group textarea{
    width:100%; padding:13px 16px; border-radius:12px; border:1.5px solid var(--border);
    background:var(--surface); color:var(--text); font-family:'Poppins',sans-serif; font-size:14px; outline:none;
    transition:border-color .2s;
  }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus{border-color:var(--royal);}
  .form-card .btn{width:100%; margin-top:6px;}

  /* ===== TESTIMONIALS ===== */
  .testi-track{position:relative; overflow:hidden;}
  .testi-slide{
    display:none; background:var(--card-bg); border:1px solid var(--border); border-radius:24px;
    padding:44px; max-width:680px; margin:0 auto; text-align:center; box-shadow:var(--shadow);
  }
  .testi-slide.active{display:block; animation:fadein .6s ease;}
  @keyframes fadein{from{opacity:0; transform:translateY(14px);} to{opacity:1; transform:translateY(0);}}
  .stars{color:#F5A623; font-size:18px; letter-spacing:3px; margin-bottom:16px;}
  .testi-slide p{font-size:16px; color:var(--text-soft); line-height:1.75; margin-bottom:22px; font-style:italic;}
  .testi-name{font-weight:700; font-family:'Montserrat',sans-serif;}
  .testi-role{font-size:12.5px; color:var(--text-soft);}
  .testi-dots{display:flex; gap:10px; justify-content:center; margin-top:26px;}
  .testi-dots span{width:9px; height:9px; border-radius:50%; background:var(--border); cursor:pointer; transition:background .2s;}
  .testi-dots span.active{background:var(--royal);}

  /* ===== GALLERY ===== */
  .gallery-grid{display:grid; grid-template-columns:repeat(4,1fr); grid-auto-rows:150px; gap:16px;}
  .gallery-grid img{width:100%; height:100%; object-fit:cover; border-radius:16px; transition:transform .4s ease;}
  .gallery-grid a{overflow:hidden; border-radius:16px; display:block;}
  .gallery-grid a:hover img{transform:scale(1.08);}
  .g1{grid-column:span 2; grid-row:span 2;}
  .g2{grid-column:span 2;}
  .g5{grid-column:span 2;}

  /* ===== FAQ ===== */
  .faq-item{border-bottom:1px solid var(--border); padding:22px 0;}
  .faq-q{display:flex; justify-content:space-between; align-items:center; cursor:pointer; font-weight:600; font-size:16px;}
  .faq-q .plus{font-size:22px; color:var(--royal); transition:transform .3s ease; font-weight:300;}
  .faq-item.open .plus{transform:rotate(45deg);}
  .faq-a{max-height:0; overflow:hidden; transition:max-height .35s ease;}
  .faq-item.open .faq-a{max-height:200px;}
  .faq-a p{padding-top:14px; color:var(--text-soft); font-size:14.5px; line-height:1.7;}

  /* ===== CONTACT ===== */
  .contact-grid{display:grid; grid-template-columns:1fr 1fr; gap:50px;}
  .contact-info-card{background:var(--card-bg); border:1px solid var(--border); border-radius:20px; padding:26px; display:flex; gap:16px; align-items:center; margin-bottom:18px;}
  .contact-info-card .ic{width:48px; height:48px; border-radius:14px; background:var(--grad); display:flex; align-items:center; justify-content:center; color:#fff; font-size:20px; flex-shrink:0;}
  .contact-info-card b{display:block; font-size:15px;}
  .contact-info-card span{font-size:13px; color:var(--text-soft);}
  .map-box{height:220px; border-radius:20px; background:var(--surface); border:1px solid var(--border); display:flex; align-items:center; justify-content:center; color:var(--text-soft); font-size:14px; margin-top:10px;}

  /* ===== FOOTER ===== */
  footer{background:var(--ink); color:#cfd8ea; padding:70px 0 30px;}
  [data-theme="dark"] footer{background:#040810;}
  .footer-grid{display:grid; grid-template-columns:1.4fr 1fr 1fr 1.2fr; gap:40px; margin-bottom:50px;}
  .footer-logo{display:flex; align-items:center; gap:10px; font-family:'Montserrat',sans-serif; font-weight:900; font-size:24px; color:#fff; margin-bottom:14px;}
  .footer-col h4{font-size:14px; margin-bottom:18px; color:#fff;}
  .footer-col a{display:block; font-size:14px; color:#9AA9C4; margin-bottom:12px; transition:color .2s;}
  .footer-col a:hover{color:#fff;}
  .social-row{display:flex; gap:12px; margin-top:16px;}
  .social-row a{width:38px; height:38px; border-radius:50%; background:rgba(255,255,255,0.08); display:flex; align-items:center; justify-content:center; font-size:15px;}
  .footer-bottom{border-top:1px solid rgba(255,255,255,0.1); padding-top:26px; display:flex; justify-content:space-between; flex-wrap:wrap; gap:10px; font-size:13px; color:#8695B3;}

  /* ===== FLOATING WHATSAPP ===== */
  .whatsapp-float{
    position:fixed; bottom:26px; right:26px; width:60px; height:60px; border-radius:50%;
    background:#25D366; color:#fff; display:flex; align-items:center; justify-content:center;
    font-size:28px; box-shadow:0 14px 30px rgba(37,211,102,0.5); z-index:998; animation:pulse 2.4s infinite;
  }
  @keyframes pulse{0%{box-shadow:0 0 0 0 rgba(37,211,102,0.55);} 70%{box-shadow:0 0 0 16px rgba(37,211,102,0);} 100%{box-shadow:0 0 0 0 rgba(37,211,102,0);}}

  .reveal{opacity:0; transform:translateY(30px); transition:opacity .7s ease, transform .7s ease;}
  .reveal.in{opacity:1; transform:translateY(0);}

  @media(max-width:900px){
    .nav-links{display:none;}
    .burger{display:flex;}
    .hero-grid, .about-grid, .dealer-wrap, .contact-grid{grid-template-columns:1fr;}
    .hero-visual{height:360px; margin-top:20px;}
    .footer-grid{grid-template-columns:1fr 1fr;}
    .gallery-grid{grid-template-columns:repeat(2,1fr);}
    .g1,.g2,.g5{grid-column:span 2;}
    .form-row{grid-template-columns:1fr;}
    section{padding:70px 0;}
  }
</style>
</head>
<body>

<!-- NAV -->
<nav id="nav">
  <div class="nav-row">
    <a href="#hero" class="logo">
      <div class="logo-mark">H</div>
      <div class="logo-text">HYZO<span>.</span></div>
    </a>
    <div class="nav-links">
      <a href="#about">About</a>
      <a href="#products">Products</a>
      <a href="#industries">Industries</a>
      <a href="#dealer">Become a Dealer</a>
      <a href="#gallery">Gallery</a>
      <a href="#faq">FAQ</a>
      <a href="#contact">Contact</a>
    </div>
    <div class="nav-actions">
      <button class="theme-toggle" id="themeToggle" aria-label="Toggle dark mode">🌙</button>
      <a href="#dealer" class="btn btn-primary" style="padding:12px 24px; font-size:13px;">Become a Dealer</a>
      <button class="burger" id="burger" aria-label="Menu"><span></span><span></span><span></span></button>
    </div>
  </div>
  <div class="mobile-menu" id="mobileMenu">
    <a href="#about">About</a>
    <a href="#products">Products</a>
    <a href="#industries">Industries</a>
    <a href="#dealer">Become a Dealer</a>
    <a href="#gallery">Gallery</a>
    <a href="#faq">FAQ</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="bubble" style="width:80px; height:80px; top:14%; left:8%; animation-delay:0s;"></div>
  <div class="bubble" style="width:36px; height:36px; top:65%; left:18%; animation-delay:1.4s;"></div>
  <div class="bubble" style="width:54px; height:54px; top:30%; left:88%; animation-delay:0.8s;"></div>
  <div class="bubble" style="width:26px; height:26px; top:75%; left:80%; animation-delay:2s;"></div>
  <div class="bubble" style="width:100px; height:100px; top:8%; left:70%; animation-delay:0.5s;"></div>
  <div class="splash-ring" style="width:120px; height:120px; top:20%; left:12%;"></div>
  <div class="splash-ring" style="width:180px; height:180px; top:55%; left:78%; animation-delay:2s;"></div>

  <div class="container hero-grid">
    <div>
      <div class="eyebrow">Professional Cleaning Manufacturer</div>
      <h1 class="hero-title">Professional Cleaning Solutions for <span class="grad-text">Every Space</span></h1>
      <p class="hero-sub">Premium quality cleaning products designed for homes, offices, hotels, hospitals, restaurants, schools, industries and commercial use — built on hygiene, performance and trust.</p>
      <div class="hero-btns">
        <a href="#products" class="btn btn-primary">Explore Products</a>
        <a href="#dealer" class="btn btn-ghost">Become a Dealer</a>
      </div>
      <div class="hero-stats">
        <div><b>50,000+</b><span>Happy Customers</span></div>
        <div><b>500+</b><span>Dealers</span></div>
        <div><b>7+</b><span>Products</span></div>
        <div><b>120+</b><span>Cities Served</span></div>
      </div>
    </div>
    <div class="hero-visual">
      <div class="glass-panel"></div>
      <div class="bottle-side left"></div>
      <div class="bottle-hero"></div>
      <div class="bottle-side right"></div>
    </div>
  </div>
  <div class="scroll-cue">Scroll<span></span></div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="container about-grid">
    <div class="reveal">
      <div class="eyebrow">About HYZO</div>
      <h2 class="sec-title">Built on Hygiene. Backed by Performance.</h2>
      <div class="about-copy">
        <p>HYZO was founded with a simple purpose — to make professional-grade cleaning accessible to every home and business across India. From a single idea about better hygiene, HYZO has grown into a trusted manufacturer of high-performance cleaning solutions.</p>
        <p>Every HYZO product is formulated for real results — powerful stain and germ removal, long-lasting freshness, and safe use across homes, hotels, hospitals, restaurants, schools and industrial facilities.</p>
        <p>We combine rigorous quality testing with affordable pricing, so that our retail customers and wholesale dealers get performance they can rely on, every single time.</p>
      </div>
    </div>
    <div class="counters reveal">
      <div class="counter-card"><b class="count" data-target="50000">0</b><span>Happy Customers</span></div>
      <div class="counter-card"><b class="count" data-target="500">0</b><span>Dealers</span></div>
      <div class="counter-card"><b class="count" data-target="7">0</b><span>Products</span></div>
      <div class="counter-card"><b class="count" data-target="120">0</b><span>Cities Served</span></div>
    </div>
  </div>
</section>

<!-- PRODUCTS -->
<section id="products">
  <div class="container">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">Our Range</div>
    <h2 class="sec-title center">Premium Products, Engineered to Perform</h2>
    <p class="sec-sub center">Seven specialised formulas covering every corner of home, hospitality and industrial hygiene.</p>
    <div class="products-grid">

      <div class="product-card reveal">
        <div class="bottle-wrap"><div class="mini-bottle" style="background:linear-gradient(160deg,#0057D9,#3d82ff);"></div></div>
        <h3>Toilet Cleaner</h3>
        <div class="product-tags"><span class="tag">Ocean Fresh</span><span class="tag">Anti-Germ</span></div>
        <ul>
          <li>Kills 99.9% germs</li>
          <li>Removes tough stains & limescale</li>
          <li>Long-lasting fragrance</li>
        </ul>
        <div class="product-meta">Available in 500ml, 1L, 5L</div>
        <div class="product-btns"><a class="btn btn-outline">Learn More</a><a class="btn btn-primary">Request Quote</a></div>
      </div>

      <div class="product-card reveal">
        <div class="bottle-wrap"><div class="mini-bottle" style="background:linear-gradient(160deg,#28A745,#7ee08e);"></div></div>
        <h3>Dishwash Liquid</h3>
        <div class="product-tags"><span class="tag">Lemon</span><span class="tag">Grease-Cut</span></div>
        <ul>
          <li>Cuts grease instantly</li>
          <li>Gentle on hands</li>
          <li>Rich foaming action</li>
        </ul>
        <div class="product-meta">Available in 250ml, 500ml, 5L</div>
        <div class="product-btns"><a class="btn btn-outline">Learn More</a><a class="btn btn-primary">Request Quote</a></div>
      </div>

      <div class="product-card reveal">
        <div class="bottle-wrap"><div class="mini-bottle" style="background:linear-gradient(160deg,#0B1B34,#3a4a6b);"></div></div>
        <h3>Black Phenyl</h3>
        <div class="product-tags"><span class="tag">Pine</span><span class="tag">Heavy-Duty</span></div>
        <ul>
          <li>Powerful disinfectant</li>
          <li>Ideal for floors & drains</li>
          <li>Long-lasting odour control</li>
        </ul>
        <div class="product-meta">Available in 1L, 5L, 20L</div>
        <div class="product-btns"><a class="btn btn-outline">Learn More</a><a class="btn btn-primary">Request Quote</a></div>
      </div>

      <div class="product-card reveal">
        <div class="bottle-wrap"><div class="mini-bottle" style="background:linear-gradient(160deg,#c8d6e5,#ffffff); box-shadow:0 18px 30px rgba(0,0,0,0.1);"></div></div>
        <h3>White Phenyl</h3>
        <div class="product-tags"><span class="tag">Floral</span><span class="tag">Multi-Surface</span></div>
        <ul>
          <li>Disinfects & deodorises</li>
          <li>Safe on all floor types</li>
          <li>Economical bulk packs</li>
        </ul>
        <div class="product-meta">Available in 1L, 5L, 20L</div>
        <div class="product-btns"><a class="btn btn-outline">Learn More</a><a class="btn btn-primary">Request Quote</a></div>
      </div>

      <div class="product-card reveal">
        <div class="bottle-wrap"><div class="mini-bottle" style="background:linear-gradient(160deg,#0057D9,#28A745);"></div></div>
        <h3>Floor Cleaner</h3>
        <div class="product-tags"><span class="tag">Jasmine</span><span class="tag">Shine Boost</span></div>
        <ul>
          <li>Deep cleans & shines</li>
          <li>Safe for tiles, marble & wood</li>
          <li>Refreshing long fragrance</li>
        </ul>
        <div class="product-meta">Available in 500ml, 1L, 5L</div>
        <div class="product-btns"><a class="btn btn-outline">Learn More</a><a class="btn btn-primary">Request Quote</a></div>
      </div>

      <div class="product-card reveal">
        <div class="bottle-wrap"><div class="mini-bottle" style="background:linear-gradient(160deg,#8fd3f4,#a1c4fd); opacity:0.9;"></div></div>
        <h3>Glass Cleaner</h3>
        <div class="product-tags"><span class="tag">Streak-Free</span><span class="tag">Quick Dry</span></div>
        <ul>
          <li>Streak-free crystal shine</li>
          <li>For glass, mirrors & chrome</li>
          <li>Fast evaporating formula</li>
        </ul>
        <div class="product-meta">Available in 250ml, 500ml</div>
        <div class="product-btns"><a class="btn btn-outline">Learn More</a><a class="btn btn-primary">Request Quote</a></div>
      </div>

      <div class="product-card reveal">
        <div class="bottle-wrap"><div class="mini-bottle" style="background:linear-gradient(160deg,#eef2f7,#cfd8ea);"></div></div>
        <h3>Fabric Bleach</h3>
        <div class="product-tags"><span class="tag">Whitening</span><span class="tag">Stain-Out</span></div>
        <ul>
          <li>Restores fabric whiteness</li>
          <li>Removes tough stains</li>
          <li>Safe on cotton blends</li>
        </ul>
        <div class="product-meta">Available in 500ml, 1L, 5L</div>
        <div class="product-btns"><a class="btn btn-outline">Learn More</a><a class="btn btn-primary">Request Quote</a></div>
      </div>

    </div>
  </div>
</section>

<!-- WHY CHOOSE -->
<section id="why" style="background:var(--surface);">
  <div class="container">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">Why HYZO</div>
    <h2 class="sec-title center">Why Businesses & Homes Choose HYZO</h2>
    <p class="sec-sub center">Consistent quality, dependable supply, and formulas trusted across industries.</p>
    <div class="icon-grid">
      <div class="icon-card reveal"><div class="icon-circle">⭐</div><h4>Premium Quality</h4><p>Every batch tested for consistency and performance.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">💧</div><h4>Powerful Cleaning</h4><p>Deep-action formulas built for real-world grime.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">🌿</div><h4>Long Lasting Freshness</h4><p>Fragrance that stays for hours, not minutes.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">🛡️</div><h4>Safe Formula</h4><p>Gentle on surfaces and hands, tough on dirt.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">💰</div><h4>Affordable Pricing</h4><p>Premium performance without the premium price tag.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">📦</div><h4>Bulk Supply</h4><p>Reliable large-order fulfilment for institutions.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">🤝</div><h4>Retail & Wholesale</h4><p>Flexible packaging for every scale of business.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">✅</div><h4>Trusted Performance</h4><p>Backed by dealers and customers across India.</p></div>
    </div>
  </div>
</section>

<!-- INDUSTRIES -->
<section id="industries">
  <div class="container">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">Where We Deliver</div>
    <h2 class="sec-title center">Industries We Serve</h2>
    <p class="sec-sub center">From single households to citywide distribution networks.</p>
    <div class="industry-grid">
      <div class="industry-card reveal"><span class="ic-emoji">🏠</span>Homes</div>
      <div class="industry-card reveal"><span class="ic-emoji">🏨</span>Hotels</div>
      <div class="industry-card reveal"><span class="ic-emoji">🍽️</span>Restaurants</div>
      <div class="industry-card reveal"><span class="ic-emoji">🏥</span>Hospitals</div>
      <div class="industry-card reveal"><span class="ic-emoji">🏫</span>Schools</div>
      <div class="industry-card reveal"><span class="ic-emoji">🏢</span>Offices</div>
      <div class="industry-card reveal"><span class="ic-emoji">🏭</span>Factories</div>
      <div class="industry-card reveal"><span class="ic-emoji">🛍️</span>Retail Stores</div>
      <div class="industry-card reveal"><span class="ic-emoji">🚚</span>Distributors</div>
    </div>
  </div>
</section>

<!-- DEALER -->
<section id="dealer">
  <div class="container dealer-wrap">
    <div class="reveal">
      <div class="eyebrow">Partner With Us</div>
      <h2 class="sec-title">Become an Authorized HYZO Dealer</h2>
      <p class="sec-sub" style="margin-bottom:26px;">Join a growing network of dealers earning consistent margins with a brand customers trust.</p>
      <ul class="dealer-perks">
        <li>Attractive dealer margins & bulk pricing</li>
        <li>Marketing & branding support</li>
        <li>Fast, reliable delivery network</li>
        <li>Exclusive territory opportunities</li>
        <li>Dedicated dealer support team</li>
      </ul>
    </div>
    <div class="form-card reveal">
      <h3 style="margin-bottom:22px; font-size:20px;">Dealer Registration Form</h3>
      <form id="dealerForm">
        <div class="form-row">
          <div class="form-group"><label>Full Name</label><input type="text" required placeholder="Your name"></div>
          <div class="form-group"><label>Business Name</label><input type="text" required placeholder="Your business name"></div>
        </div>
        <div class="form-row">
          <div class="form-group"><label>Mobile Number</label><input type="tel" required placeholder="10-digit mobile number"></div>
          <div class="form-group"><label>City</label><input type="text" required placeholder="Your city"></div>
        </div>
        <div class="form-row">
          <div class="form-group"><label>State</label><input type="text" required placeholder="Your state"></div>
          <div class="form-group"><label>Monthly Requirement</label><select required><option value="">Select range</option><option>Below ₹25,000</option><option>₹25,000 – ₹1,00,000</option><option>₹1,00,000 – ₹5,00,000</option><option>Above ₹5,00,000</option></select></div>
        </div>
        <div class="form-group"><label>Products Interested In</label><input type="text" placeholder="e.g. Toilet Cleaner, Floor Cleaner"></div>
        <button type="submit" class="btn btn-primary">Become an Authorized HYZO Dealer</button>
      </form>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section id="testimonials" style="background:var(--surface);">
  <div class="container">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">Testimonials</div>
    <h2 class="sec-title center">What Our Customers Say</h2>
    <div class="testi-track">
      <div class="testi-slide active">
        <div class="stars">★★★★★</div>
        <p>"HYZO's floor cleaner has completely changed our housekeeping routine. The fragrance lasts the whole day and the shine is unmatched."</p>
        <div class="testi-name">Rina Kumari</div><div class="testi-role">Homemaker, Patna</div>
      </div>
      <div class="testi-slide">
        <div class="stars">★★★★★</div>
        <p>"As a hotel manager, hygiene is non-negotiable. HYZO's toilet cleaner and phenyl range never disappoint on performance or supply reliability."</p>
        <div class="testi-name">Vikas Sharma</div><div class="testi-role">Hotel Manager, Ranchi</div>
      </div>
      <div class="testi-slide">
        <div class="stars">★★★★★</div>
        <p>"Becoming a HYZO dealer was the best business decision this year. Great margins, strong demand, and excellent support."</p>
        <div class="testi-name">Md. Asif</div><div class="testi-role">Authorized Dealer, Muzaffarpur</div>
      </div>
    </div>
    <div class="testi-dots"><span class="active" data-i="0"></span><span data-i="1"></span><span data-i="2"></span></div>
  </div>
</section>

<!-- STANDARDS -->
<section id="standards">
  <div class="container">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">Manufacturing</div>
    <h2 class="sec-title center">Manufacturing Standards</h2>
    <p class="sec-sub center">Every product moves through rigorous checks before it reaches you.</p>
    <div class="icon-grid">
      <div class="icon-card reveal"><div class="icon-circle">🔬</div><h4>Quality Tested</h4><p>Multi-stage lab testing for every batch.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">🧪</div><h4>Premium Ingredients</h4><p>Sourced formulations for real performance.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">📦</div><h4>Safe Packaging</h4><p>Leak-proof, tamper-evident packaging.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">🔄</div><h4>Reliable Supply</h4><p>Consistent stock availability, always.</p></div>
      <div class="icon-card reveal"><div class="icon-circle">🚀</div><h4>Fast Delivery</h4><p>Efficient logistics across regions.</p></div>
    </div>
  </div>
</section>

<!-- GALLERY -->
<section id="gallery" style="background:var(--surface);">
  <div class="container">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">Gallery</div>
    <h2 class="sec-title center">Inside HYZO</h2>
    <p class="sec-sub center">A glimpse into our manufacturing, packaging and product quality.</p>
    <div class="gallery-grid">
      <a href="#" class="g1"><img src="https://picsum.photos/seed/hyzo-mfg/700/700" alt="HYZO manufacturing facility"></a>
      <a href="#" class="g2"><img src="https://picsum.photos/seed/hyzo-bottles/700/340" alt="HYZO product bottles"></a>
      <a href="#"><img src="https://picsum.photos/seed/hyzo-warehouse/340/340" alt="HYZO warehouse"></a>
      <a href="#"><img src="https://picsum.photos/seed/hyzo-clean/340/340" alt="Cleaning results"></a>
      <a href="#" class="g5"><img src="https://picsum.photos/seed/hyzo-pack/700/340" alt="Professional packaging"></a>
    </div>
  </div>
</section>

<!-- FAQ -->
<section id="faq">
  <div class="container" style="max-width:820px;">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">FAQ</div>
    <h2 class="sec-title center">Frequently Asked Questions</h2>
    <div id="faqList" style="margin-top:30px;">
      <div class="faq-item"><div class="faq-q"><span>Are HYZO products safe for daily household use?</span><span class="plus">+</span></div><div class="faq-a"><p>Yes, all HYZO products are formulated to be safe for regular use in homes when used as directed on the label.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>Do you supply in bulk for hotels and institutions?</span><span class="plus">+</span></div><div class="faq-a"><p>Yes, we offer bulk packaging and dedicated supply plans for hotels, hospitals, schools and industrial clients.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>How can I become a HYZO dealer?</span><span class="plus">+</span></div><div class="faq-a"><p>Simply fill out the dealer registration form above, and our team will contact you with the onboarding process.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>What sizes are your products available in?</span><span class="plus">+</span></div><div class="faq-a"><p>Most products are available from 250ml retail packs up to 20L bulk containers, depending on the product.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>Do HYZO products contain harsh chemicals?</span><span class="plus">+</span></div><div class="faq-a"><p>Our formulas are designed to balance strong cleaning power with safety for surfaces, fabrics and skin.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>Which cities do you currently deliver to?</span><span class="plus">+</span></div><div class="faq-a"><p>We currently serve 120+ cities across India and are expanding our dealer and delivery network continuously.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>Can I request product samples before bulk ordering?</span><span class="plus">+</span></div><div class="faq-a"><p>Yes, sample requests can be made through our contact form or by reaching out directly via WhatsApp.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>What is the shelf life of HYZO products?</span><span class="plus">+</span></div><div class="faq-a"><p>Most HYZO products have a shelf life of 18–24 months when stored in a cool, dry place.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>Do you offer private labeling or custom fragrance options?</span><span class="plus">+</span></div><div class="faq-a"><p>For select bulk and institutional orders, we can discuss custom fragrance and labeling options — contact our team to learn more.</p></div></div>
      <div class="faq-item"><div class="faq-q"><span>How do I place a wholesale order?</span><span class="plus">+</span></div><div class="faq-a"><p>Wholesale orders can be placed by contacting us directly via phone or WhatsApp, or through the dealer registration form.</p></div></div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" style="background:var(--surface);">
  <div class="container">
    <div class="eyebrow center" style="display:table; margin-left:auto; margin-right:auto;">Get In Touch</div>
    <h2 class="sec-title center">Contact HYZO</h2>
    <div class="contact-grid" style="margin-top:20px;">
      <div class="reveal">
        <div class="contact-info-card"><div class="ic">📞</div><div><b>Call Us</b><span>9122331715</span></div></div>
        <div class="contact-info-card"><div class="ic">💬</div><div><b>WhatsApp</b><span>8540954217</span></div></div>
        <div class="contact-info-card"><div class="ic">📍</div><div><b>Location</b><span>Bihar, India</span></div></div>
        <div class="map-box">Google Map Placeholder</div>
      </div>
      <div class="form-card reveal">
        <h3 style="margin-bottom:22px; font-size:20px;">Send Us a Message</h3>
        <form id="contactForm">
          <div class="form-group"><label>Name</label><input type="text" required placeholder="Your name"></div>
          <div class="form-group"><label>Phone / Email</label><input type="text" required placeholder="Phone or email"></div>
          <div class="form-group"><label>Message</label><textarea rows="4" placeholder="How can we help?"></textarea></div>
          <button type="submit" class="btn btn-primary">Send Message</button>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div>
        <div class="footer-logo"><div class="logo-mark">H</div>HYZO</div>
        <p style="color:#9AA9C4; font-size:14px; line-height:1.7; max-width:280px;">Cleaning You Can Trust. Professional cleaning solutions manufactured for homes, hospitality and industry across India.</p>
        <div class="social-row">
          <a href="#">𝕏</a><a href="#">f</a><a href="#">in</a><a href="#">▶</a>
        </div>
      </div>
      <div class="footer-col"><h4>Quick Links</h4><a href="#about">About</a><a href="#products">Products</a><a href="#industries">Industries</a><a href="#faq">FAQ</a></div>
      <div class="footer-col"><h4>Business</h4><a href="#dealer">Become Dealer</a><a href="#gallery">Gallery</a><a href="#testimonials">Reviews</a><a href="#contact">Contact</a></div>
      <div class="footer-col"><h4>Contact</h4><a href="tel:9122331715">📞 9122331715</a><a href="https://wa.me/918540954217">💬 8540954217</a><a href="#">Bihar, India</a></div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 HYZO Professional Cleaning Solutions. All Rights Reserved.</span>
      <span>Cleaning You Can Trust</span>
    </div>
  </div>
</footer>

<a href="https://wa.me/918540954217" class="whatsapp-float" target="_blank" aria-label="Chat on WhatsApp">💬</a>

<script>
  // Theme toggle
  const themeToggle = document.getElementById('themeToggle');
  const root = document.documentElement;
  themeToggle.addEventListener('click', ()=>{
    const isDark = root.getAttribute('data-theme') === 'dark';
    root.setAttribute('data-theme', isDark ? 'light' : 'dark');
    themeToggle.textContent = isDark ? '🌙' : '☀️';
  });

  // Mobile menu
  const burger = document.getElementById('burger');
  const mobileMenu = document.getElementById('mobileMenu');
  burger.addEventListener('click', ()=> mobileMenu.classList.toggle('open'));
  mobileMenu.querySelectorAll('a').forEach(a=>a.addEventListener('click', ()=>mobileMenu.classList.remove('open')));

  // Reveal on scroll
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{ if(e.isIntersecting){ e.target.classList.add('in'); } });
  }, {threshold:0.15});
  revealEls.forEach(el=>io.observe(el));

  // Animated counters
  const counters = document.querySelectorAll('.count');
  let countersStarted = false;
  const countIO = new IntersectionObserver((entries)=>{
    entries.forEach(entry=>{
      if(entry.isIntersecting && !countersStarted){
        countersStarted = true;
        counters.forEach(c=>{
          const target = +c.dataset.target;
          const dur = 1600;
          const start = performance.now();
          function tick(now){
            const p = Math.min((now-start)/dur, 1);
            c.textContent = Math.floor(p*target).toLocaleString('en-IN');
            if(p<1) requestAnimationFrame(tick);
            else c.textContent = target.toLocaleString('en-IN') + '+';
          }
          requestAnimationFrame(tick);
        });
      }
    });
  }, {threshold:0.4});
  if(counters.length) countIO.observe(counters[0].closest('.counters'));

  // FAQ accordion
  document.querySelectorAll('.faq-item').forEach(item=>{
    item.querySelector('.faq-q').addEventListener('click', ()=>{
      const wasOpen = item.classList.contains('open');
      document.querySelectorAll('.faq-item').forEach(i=>i.classList.remove('open'));
      if(!wasOpen) item.classList.add('open');
    });
  });

  // Testimonial slider
  const slides = document.querySelectorAll('.testi-slide');
  const dots = document.querySelectorAll('.testi-dots span');
  let current = 0;
  function showSlide(i){
    slides.forEach(s=>s.classList.remove('active'));
    dots.forEach(d=>d.classList.remove('active'));
    slides[i].classList.add('active');
    dots[i].classList.add('active');
    current = i;
  }
  dots.forEach(d=>d.addEventListener('click', ()=> showSlide(+d.dataset.i)));
  setInterval(()=>{ showSlide((current+1)%slides.length); }, 5000);

  // Forms (no backend — friendly confirmation)
  ['dealerForm','contactForm'].forEach(id=>{
    const f = document.getElementById(id);
    if(f) f.addEventListener('submit', e=>{
      e.preventDefault();
      alert('Thank you! Your submission has been received. Our HYZO team will contact you shortly.');
      f.reset();
    });
  });

  // Nav shadow on scroll
  window.addEventListener('scroll', ()=>{
    document.getElementById('nav').style.boxShadow = window.scrollY>10 ? '0 6px 24px rgba(0,0,0,0.08)' : 'none';
  });
</script>
</body>
</html>
-