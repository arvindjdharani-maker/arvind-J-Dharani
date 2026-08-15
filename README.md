[arvind-portfolio (3).html](https://github.com/user-attachments/files/31097602/arvind-portfolio.3.html)
# arvind-J-Dharani<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arvind J Dharani — Full Stack &amp; ML Engineer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0F1B2D;
    --bg-raised: #16243D;
    --bg-raised-2: #1C2E4A;
    --text: #EDEAE2;
    --text-dim: #93A2B8;
    --text-faint: #5E6C82;
    --amber: #E8A33D;
    --amber-dim: #B87F2E;
    --teal: #4FA69B;<img width="1876" height="886" alt="Screenshot 2026-08-15 135306" src="https://github.com/user-attachments/assets/3dfeea04-aa50-4aaf-9604-1e6a0752fac3" />

    --line: rgba(237,234,226,0.10);
    --line-strong: rgba(237,234,226,0.18);
    --mono: 'JetBrains Mono', ui-monospace, monospace;
    --sans: 'Inter', -apple-system, sans-serif;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:var(--sans);
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  body::before{
    content:'';
    position:fixed; inset:0;
    background-image:
      linear-gradient(var(--line) 1px, transparent 1px),
      linear-gradient(90deg, var(--line) 1px, transparent 1px);
    background-size:64px 64px;
    opacity:0.35;
    pointer-events:none;
    z-index:0;
  }
  .orb{position:fixed;border-radius:50%;filter:blur(90px);pointer-events:none;z-index:0;}
  .orb-1{width:520px;height:520px;top:-220px;right:-160px;background:radial-gradient(circle,rgba(232,163,61,0.16),transparent 70%);}
  .orb-2{width:460px;height:460px;top:30%;left:-220px;background:radial-gradient(circle,rgba(79,166,155,0.14),transparent 70%);}
  .orb-3{width:380px;height:380px;bottom:-160px;right:10%;background:radial-gradient(circle,rgba(232,163,61,0.10),transparent 70%);}
  a{color:inherit;text-decoration:none;}
  ::selection{background:var(--amber);color:var(--bg);}
  :focus-visible{outline:2px solid var(--amber);outline-offset:3px;}

  .reveal{opacity:0;transform:translateY(22px);transition:opacity .7s cubic-bezier(.16,.8,.3,1),transform .7s cubic-bezier(.16,.8,.3,1);}
  .reveal.in{opacity:1;transform:translateY(0);}

  .wrap{max-width:920px;margin:0 auto;padding:0 28px;position:relative;z-index:1;}

  /* ---------- NAV ---------- */
  nav{
    position:sticky;top:0;z-index:10;
    background:rgba(15,27,45,0.85);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  nav .wrap{display:flex;align-items:center;justify-content:space-between;height:64px;max-width:920px;}
  .brand{font-family:var(--mono);font-weight:600;font-size:14px;letter-spacing:0.02em;color:var(--text);}
  .brand span{color:var(--amber);}
  .navlinks{display:flex;gap:28px;font-family:var(--mono);font-size:13px;color:var(--text-dim);}
  .navlinks a{position:relative;padding-bottom:3px;transition:color .15s;}
  .navlinks a::after{content:'';position:absolute;left:0;bottom:0;width:0;height:1px;background:var(--amber);transition:width .25s ease;}
  .navlinks a:hover{color:var(--amber);}
  .navlinks a:hover::after{width:100%;}
  @media(max-width:640px){.navlinks{display:none;}}

  /* ---------- HERO ---------- */
  header.hero{padding:88px 0 64px;position:relative;overflow:hidden;}
  .eyebrow{
    font-family:var(--mono);font-size:12.5px;color:var(--teal);
    letter-spacing:0.08em;margin-bottom:18px;display:flex;align-items:center;gap:10px;
  }
  .eyebrow::before{content:'';width:7px;height:7px;border-radius:50%;background:var(--teal);
    box-shadow:0 0 0 3px rgba(79,166,155,0.25);animation:pulse 2.4s ease-in-out infinite;}
  @keyframes pulse{0%,100%{box-shadow:0 0 0 3px rgba(79,166,155,0.25);}50%{box-shadow:0 0 0 6px rgba(79,166,155,0.12);}}

  h1.name{
    font-family:var(--sans);font-weight:800;
    font-size:clamp(40px,7.5vw,68px);
    letter-spacing:-0.025em;line-height:1.02;
    margin-bottom:16px;
    background:linear-gradient(100deg, var(--text) 30%, var(--amber) 55%, var(--teal) 75%, var(--text) 95%);
    background-size:300% 100%;
    -webkit-background-clip:text;background-clip:text;color:transparent;
    animation:sheen 9s ease-in-out infinite;
  }
  @keyframes sheen{0%{background-position:0% 50%;}50%{background-position:100% 50%;}100%{background-position:0% 50%;}}
  .role-line{
    font-family:var(--mono);font-size:clamp(14.5px,2.4vw,18px);
    color:var(--text-dim);margin-bottom:30px;
  }
  .role-line .accent{color:var(--amber);}

  .terminal{
    background:linear-gradient(165deg, var(--bg-raised), rgba(22,36,61,0.7));
    border:1px solid var(--line-strong);
    border-radius:10px;
    max-width:620px;
    overflow:hidden;
    margin-bottom:36px;
    box-shadow:0 24px 60px rgba(0,0,0,0.35);
  }
  .terminal .bar{
    display:flex;align-items:center;gap:6px;
    padding:10px 14px;border-bottom:1px solid var(--line);
    background:var(--bg-raised-2);
  }
  .terminal .dot{width:9px;height:9px;border-radius:50%;background:var(--text-faint);}
  .terminal .barlabel{margin-left:auto;font-family:var(--mono);font-size:11px;color:var(--text-faint);}
  .terminal .body{padding:16px 18px;font-family:var(--mono);font-size:13.5px;color:var(--text-dim);}
  .terminal .body .prompt{color:var(--amber);}
  .terminal .body .out{color:var(--text);}
  .caret{display:inline-block;width:7px;height:15px;background:var(--amber);margin-left:2px;
    animation:blink 1s step-end infinite;vertical-align:middle;}
  @keyframes blink{50%{opacity:0;}}

  .hero-links{display:flex;flex-wrap:wrap;gap:12px;}
  .btn{
    font-family:var(--mono);font-size:13px;padding:11px 18px;border-radius:6px;
    border:1px solid var(--line-strong);color:var(--text);transition:all .2s ease;
    display:inline-block;
  }
  .btn.primary{background:var(--amber);color:var(--bg);border-color:var(--amber);font-weight:600;}
  .btn.primary:hover{background:#f0af52;transform:translateY(-2px);box-shadow:0 10px 26px rgba(232,163,61,0.35);}
  .btn:not(.primary):hover{border-color:var(--amber);color:var(--amber);transform:translateY(-2px);box-shadow:0 8px 20px rgba(232,163,61,0.14);}

  /* ---------- SECTION SHELL ---------- */
  section{padding:64px 0;border-top:1px solid var(--line);}
  .sec-head{display:flex;align-items:center;gap:16px;margin-bottom:40px;}
  .sec-tag{
    font-family:var(--mono);font-size:11.5px;font-weight:600;color:var(--bg);
    background:linear-gradient(135deg, var(--amber), #f4c179);
    padding:5px 10px;border-radius:5px;letter-spacing:0.04em;
    box-shadow:0 4px 14px rgba(232,163,61,0.28);
  }
  .sec-title{font-size:clamp(23px,3.5vw,29px);font-weight:800;letter-spacing:-0.015em;}
  .sec-rule{flex:1;height:1px;background:linear-gradient(90deg, var(--line-strong), transparent);}

  /* ---------- SUMMARY ---------- */
  .summary-text{max-width:680px;font-size:16.5px;color:var(--text-dim);}
  .summary-text strong{color:var(--text);font-weight:600;}

  /* ---------- SKILLS ---------- */
  .skill-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1px;
    background:var(--line);border:1px solid var(--line-strong);border-radius:10px;overflow:hidden;
    box-shadow:0 14px 36px rgba(0,0,0,0.25);}
  .skill-cell{background:var(--bg-raised);padding:20px 22px;transition:background .2s ease;}
  .skill-cell:hover{background:var(--bg-raised-2);}
  .skill-cell .label{font-family:var(--mono);font-size:11px;color:var(--teal);letter-spacing:0.06em;margin-bottom:10px;}
  .tags{display:flex;flex-wrap:wrap;gap:7px;}
  .tag{font-family:var(--mono);font-size:12.5px;padding:5px 11px;border-radius:20px;
    background:var(--bg-raised-2);color:var(--text-dim);border:1px solid var(--line);
    transition:all .18s ease;}
  .tag:hover{border-color:var(--teal);color:var(--teal);transform:translateY(-1px);}

  /* ---------- PIPELINE SIGNATURE ---------- */
  .pipeline-card{
    background:linear-gradient(165deg, var(--bg-raised), var(--bg-raised-2));
    border:1px solid var(--line-strong);border-radius:12px;
    padding:28px 24px 22px;margin-bottom:26px;
    position:relative;
    transition:transform .3s cubic-bezier(.16,.8,.3,1), border-color .3s ease, box-shadow .3s ease;
  }
  .pipeline-card:hover{
    transform:translateY(-5px);
    border-color:rgba(232,163,61,0.5);
    box-shadow:0 20px 48px rgba(0,0,0,0.4), 0 0 0 1px rgba(232,163,61,0.08);
  }
  .pipeline-card .ptitle{font-weight:700;font-size:17px;margin-bottom:4px;}
  .pipeline-card .pdesc{color:var(--text-dim);font-size:14.5px;margin-bottom:22px;max-width:560px;}
  .pipeline{display:flex;align-items:center;overflow-x:auto;padding-bottom:6px;gap:0;}
  .pnode{
    flex:0 0 auto;display:flex;flex-direction:column;align-items:center;gap:8px;
    min-width:96px;
  }
  .pnode .dot{
    width:46px;height:46px;border-radius:50%;
    background:linear-gradient(150deg, var(--bg-raised-2), var(--bg-raised));
    border:1.5px solid var(--line-strong);display:flex;align-items:center;justify-content:center;
    font-family:var(--mono);font-size:10.5px;font-weight:600;color:var(--teal);
    animation:nodein .5s ease both;
    box-shadow:0 4px 12px rgba(0,0,0,0.25);
    transition:transform .2s ease;
  }
  .pnode:hover .dot{transform:scale(1.08);}
  .pnode:nth-child(1) .dot{animation-delay:.05s;}
  .pnode:nth-child(3) .dot{animation-delay:.2s;}
  .pnode:nth-child(5) .dot{animation-delay:.35s;}
  .pnode:nth-child(7) .dot{animation-delay:.5s;}
  .pnode:nth-child(9) .dot{
    animation-delay:.65s;border-color:var(--amber);color:var(--amber);
    background:linear-gradient(150deg, rgba(232,163,61,0.18), var(--bg-raised));
    box-shadow:0 4px 16px rgba(232,163,61,0.3);
  }
  @keyframes nodein{from{opacity:0;transform:scale(.6);}to{opacity:1;transform:scale(1);}}
  .pnode span{font-family:var(--mono);font-size:11px;color:var(--text-dim);text-align:center;white-space:nowrap;}
  .parrow{flex:0 0 auto;width:28px;height:1.5px;background:var(--line-strong);position:relative;top:-19px;overflow:hidden;}
  .parrow::after{
    content:'';position:absolute;top:0;left:-10px;width:10px;height:100%;
    background:linear-gradient(90deg,transparent,var(--amber),transparent);
    animation:flow 2.4s linear infinite;
  }
  .parrow:nth-child(4)::after{animation-delay:.3s;}
  .parrow:nth-child(6)::after{animation-delay:.6s;}
  .parrow:nth-child(8)::after{animation-delay:.9s;}
  @keyframes flow{0%{left:-10px;}100%{left:38px;}}
  .metric-row{display:flex;gap:22px;margin-top:20px;flex-wrap:wrap;}
  .metric{font-family:var(--mono);font-size:12.5px;color:var(--text-dim);}
  .metric b{color:var(--amber);font-size:15px;display:block;font-family:var(--sans);font-weight:800;}

  .proj-body{color:var(--text-dim);font-size:14.5px;margin-top:18px;padding-top:16px;border-top:1px solid var(--line);}

  /* ---------- TIMELINE ---------- */
  .timeline{position:relative;padding-left:26px;}
  .timeline::before{content:'';position:absolute;left:5px;top:6px;bottom:6px;width:1.5px;background:var(--line-strong);}
  .tl-item{position:relative;padding-bottom:30px;}
  .tl-item:last-child{padding-bottom:0;}
  .tl-item::before{content:'';position:absolute;left:-26px;top:4px;width:11px;height:11px;border-radius:50%;
    background:var(--bg);border:2px solid var(--amber);box-shadow:0 0 0 4px rgba(232,163,61,0.14);}
  .tl-item .when{font-family:var(--mono);font-size:12px;color:var(--teal);margin-bottom:4px;}
  .tl-item .what{font-weight:700;font-size:16px;margin-bottom:2px;}
  .tl-item .where{color:var(--text-dim);font-size:14px;}

  /* ---------- CERTS (log style) ---------- */
  .log{font-family:var(--mono);font-size:13.5px;
    background:linear-gradient(165deg, var(--bg-raised), var(--bg-raised-2));
    border:1px solid var(--line-strong);border-radius:10px;overflow:hidden;
    box-shadow:0 14px 36px rgba(0,0,0,0.28);}
  .log-row{display:flex;gap:16px;padding:14px 18px;border-bottom:1px solid var(--line);align-items:baseline;flex-wrap:wrap;
    transition:background .15s ease;}
  .log-row:hover{background:rgba(232,163,61,0.05);}
  .log-row:last-child{border-bottom:none;}
  .log-row .tag-ok{color:var(--teal);}
  .log-row .date{margin-left:auto;color:var(--text-faint);}
  @media(max-width:520px){.log-row .date{margin-left:0;}}

  /* ---------- STRENGTHS ---------- */
  .strength-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px;}
  .strength{padding:18px;border:1px solid var(--line);border-radius:10px;background:var(--bg-raised);
    transition:all .2s ease;}
  .strength:hover{border-color:rgba(79,166,155,0.5);transform:translateY(-3px);box-shadow:0 12px 28px rgba(0,0,0,0.3);}
  .strength .n{font-family:var(--mono);color:var(--amber-dim);font-size:12px;margin-bottom:8px;}
  .strength p{font-size:14.5px;color:var(--text-dim);}

  /* ---------- FOOTER ---------- */
  footer{padding:64px 0 50px;border-top:1px solid var(--line);}
  .foot-title{
    font-size:clamp(26px,4.5vw,38px);font-weight:800;letter-spacing:-0.015em;margin-bottom:12px;
    background:linear-gradient(100deg, var(--text) 20%, var(--amber) 60%, var(--teal) 90%);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .foot-sub{color:var(--text-dim);margin-bottom:28px;max-width:480px;}
  .contact-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px;margin-bottom:36px;}
  .contact-cell{border:1px solid var(--line);border-radius:8px;padding:14px 16px;transition:all .2s ease;display:block;}
  .contact-cell:hover{border-color:var(--amber);transform:translateY(-3px);box-shadow:0 10px 24px rgba(0,0,0,0.3);}
  .contact-cell .k{font-family:var(--mono);font-size:11px;color:var(--text-faint);margin-bottom:5px;}
  .contact-cell .v{font-size:14.5px;font-weight:600;}
  .foot-bottom{font-family:var(--mono);font-size:12px;color:var(--text-faint);}

  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important;animation-iteration-count:1 !important;}
    html{scroll-behavior:auto;}
  }
</style>
</head>
<body>
<div class="orb orb-1"></div>
<div class="orb orb-2"></div>
<div class="orb orb-3"></div>

<nav>
  <div class="wrap">
    <div class="brand">arvind<span>.</span>dharani</div>
    <div class="navlinks">
      <a href="#projects">projects</a>
      <a href="#stack">stack</a>
      <a href="#credentials">credentials</a>
      <a href="#contact">contact</a>
    </div>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div class="eyebrow">OPEN TO OPPORTUNITIES · BENGALURU, INDIA</div>
    <h1 class="name">Arvind J Dharani</h1>
    <div class="role-line">Java Full Stack Developer <span class="accent">/</span> Applied ML &amp; Explainable AI</div>

    <div class="terminal">
      <div class="bar">
        <div class="dot"></div><div class="dot"></div><div class="dot"></div>
        <div class="barlabel">whoami.sh</div>
      </div>
      <div class="body">
        <div><span class="prompt">$</span> <span class="out">whoami --summary</span></div>
        <div style="margin-top:8px;">Detail-oriented full stack developer — Java, Spring Boot,<br>
        Hibernate, SQL, JavaScript — with hands-on experience taking<br>
        ML models from data cleaning to explainable, deployed predictions.<span class="caret"></span></div>
      </div>
    </div>

    <div class="hero-links">
      <a class="btn primary" href="mailto:arvindjdharani@gmail.com">Email me</a>
      <a class="btn" href="tel:+916362893811">+91 63628 93811</a>
      <a class="btn" href="https://github.com/dashboard" target="_blank" rel="noopener">GitHub ↗</a>
      <a class="btn" href="https://www.linkedin.com/feed" target="_blank" rel="noopener">LinkedIn ↗</a>
    </div>
  </div>
</header>

<section id="summary" class="reveal">
  <div class="wrap">
    <div class="sec-head"><span class="sec-tag">01</span><span class="sec-title">Summary</span><div class="sec-rule"></div></div>
    <p class="summary-text">
      <strong>Motivated and detail-oriented Java Full Stack Developer</strong> with experience building, debugging,
      and optimizing web applications. Skilled in <strong>Java, Spring Boot, Hibernate, SQL, and JavaScript</strong>,
      with additional hands-on exposure to data cleaning, analysis, and machine learning. Adept at designing efficient
      backend systems, creating responsive user interfaces, and working with APIs — passionate about solving
      real-world problems through clean code and data-driven insights.
    </p>
  </div>
</section>

<section id="stack" class="reveal">
  <div class="wrap">
    <div class="sec-head"><span class="sec-tag">02</span><span class="sec-title">Technical Stack</span><div class="sec-rule"></div></div>
    <div class="skill-grid">
      <div class="skill-cell">
        <div class="label">LANGUAGES</div>
        <div class="tags"><span class="tag">Core Java</span><span class="tag">Advanced Java</span><span class="tag">JavaScript</span></div>
      </div>
      <div class="skill-cell">
        <div class="label">FRONTEND</div>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">React.js (Basic)</span></div>
      </div>
      <div class="skill-cell">
        <div class="label">BACKEND</div>
        <div class="tags"><span class="tag">Spring</span><span class="tag">Spring Boot</span><span class="tag">Hibernate</span><span class="tag">Node.js</span></div>
      </div>
      <div class="skill-cell">
        <div class="label">DATABASE</div>
        <div class="tags"><span class="tag">Oracle SQL</span><span class="tag">MySQL</span></div>
      </div>
      <div class="skill-cell">
        <div class="label">VERSION CONTROL</div>
        <div class="tags"><span class="tag">Git</span><span class="tag">GitHub</span></div>
      </div>
      <div class="skill-cell">
        <div class="label">TOOLS &amp; IDEs</div>
        <div class="tags"><span class="tag">VS Code</span><span class="tag">Eclipse</span></div>
      </div>
    </div>
  </div>
</section>

<section id="projects" class="reveal">
  <div class="wrap">
    <div class="sec-head"><span class="sec-tag">03</span><span class="sec-title">Projects</span><div class="sec-rule"></div></div>

    <div class="pipeline-card">
      <div class="ptitle">Financial Fraud Detection — Stacking Ensemble &amp; Explainable AI</div>
      <div class="pdesc">Logistic Regression, Random Forest, and XGBoost stacked into a single ensemble, with SMOTE handling severe class imbalance and SHAP surfacing why each prediction was made — not just what it was.</div>
      <div class="pipeline">
        <div class="pnode"><div class="dot">DATA</div><span>Raw<br>transactions</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">SMT</div><span>SMOTE<br>balancing</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">ENS</div><span>LR + RF<br>+ XGBoost</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">SHP</div><span>SHAP<br>explainer</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">OUT</div><span>Fraud<br>score</span></div>
      </div>
      <div class="metric-row">
        <div class="metric"><b>0.99</b>ROC-AUC</div>
        <div class="metric"><b>Streamlit</b>real-time dashboard</div>
        <div class="metric"><b>3</b>models stacked</div>
      </div>
    </div>

    <div class="pipeline-card">
      <div class="ptitle">E-Phishing Detection — ML-Based URL Analysis</div>
      <div class="pdesc">A phishing URL classifier comparing Decision Tree, Random Forest, and XGBoost, shipped behind a Flask web app for real-time URL safety checks.</div>
      <div class="pipeline">
        <div class="pnode"><div class="dot">URL</div><span>URL<br>features</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">DT</div><span>Decision<br>Tree</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">RF</div><span>Random<br>Forest</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">XGB</div><span>XGBoost</span></div>
        <div class="parrow"></div>
        <div class="pnode"><div class="dot">API</div><span>Flask<br>app</span></div>
      </div>
      <div class="proj-body">Improved phishing detection accuracy over traditional signature-based methods, with predictions served through a real-time web interface.</div>
    </div>
  </div>
</section>

<section id="credentials" class="reveal">
  <div class="wrap">
    <div class="sec-head"><span class="sec-tag">04</span><span class="sec-title">Academic Credentials</span><div class="sec-rule"></div></div>
    <div class="timeline">
      <div class="tl-item">
        <div class="when">2025 — Pursuing · CGPA 7.11</div>
        <div class="what">M.Tech in Artificial Intelligence</div>
        <div class="where">CMR University, Bengaluru</div>
      </div>
      <div class="tl-item">
        <div class="when">Completed</div>
        <div class="what">Bachelor of Engineering in Computer Science</div>
        <div class="where">Akshaya Institute of Technology, Tumkur</div>
      </div>
    </div>
  </div>
</section>

<section id="certifications" class="reveal">
  <div class="wrap">
    <div class="sec-head"><span class="sec-tag">05</span><span class="sec-title">Certifications</span><div class="sec-rule"></div></div>
    <div class="log">
      <div class="log-row"><span class="tag-ok">✓</span> Java Full Stack — J Spiders <span class="date">Oct 2025</span></div>
      <div class="log-row"><span class="tag-ok">✓</span> Natural Language Processing with Real-World Projects <span class="date">Jun 2026</span></div>
      <div class="log-row"><span class="tag-ok">✓</span> Introduction to NLP and Syntactic Processing <span class="date">Jul 2026</span></div>
      <div class="log-row"><span class="tag-ok">✓</span> Data Science &amp; Machine Learning Fundamentals <span class="date">Jun 2026</span></div>
      <div class="log-row"><span class="tag-ok">✓</span> Cloud Application Developer — Skill India <span class="date">Apr 2025</span></div>
    </div>
  </div>
</section>

<section id="strengths" class="reveal">
  <div class="wrap">
    <div class="sec-head"><span class="sec-tag">06</span><span class="sec-title">Strengths</span><div class="sec-rule"></div></div>
    <div class="strength-grid">
      <div class="strength"><div class="n">→</div><p>Strong problem-solving ability</p></div>
      <div class="strength"><div class="n">→</div><p>Quick learner and adaptable</p></div>
      <div class="strength"><div class="n">→</div><p>Team player with effective communication</p></div>
      <div class="strength"><div class="n">→</div><p>Passionate about software development and continuous learning</p></div>
    </div>
  </div>
</section>

<footer id="contact">
  <div class="wrap">
    <div class="foot-title">Let's build something.</div>
    <div class="foot-sub">Looking for full stack developer roles where backend engineering meets data-driven products. Reach out directly — I reply fast.</div>
    <div class="contact-grid">
      <a class="contact-cell" href="mailto:arvindjdharani@gmail.com">
        <div class="k">EMAIL</div><div class="v">arvindjdharani@gmail.com</div>
      </a>
      <a class="contact-cell" href="tel:+916362893811">
        <div class="k">PHONE</div><div class="v">+91 63628 93811</div>
      </a>
      <div class="contact-cell">
        <div class="k">LOCATION</div><div class="v">Bengaluru, India</div>
      </div>
      <a class="contact-cell" href="https://github.com/dashboard" target="_blank" rel="noopener">
        <div class="k">GITHUB</div><div class="v">github.com/dashboard</div>
      </a>
      <a class="contact-cell" href="https://www.linkedin.com/feed" target="_blank" rel="noopener">
        <div class="k">LINKEDIN</div><div class="v">linkedin.com/feed</div>
      </a>
    </div>
    <div class="foot-bottom">© 2026 Arvind J Dharani — built from resume, ready to edit.</div>
  </div>
</footer>

<script>
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); } });
  }, { threshold: 0.12, rootMargin: '0px 0px -60px 0px' });
  revealEls.forEach(el => io.observe(el));
</script>
</body>
</html>
