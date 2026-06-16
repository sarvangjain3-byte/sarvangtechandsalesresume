cat > /mnt/user-data/outputs/SarvangJain_Web_Resume.html << 'HTMLEOF'
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Sarvang Jain — Sales & Analytics Professional</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,300&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#0e0f11;
  --bg2:#161719;
  --bg3:#1e2025;
  --blue:#4f8ef7;
  --blue2:#7aaeff;
  --blue-dim:rgba(79,142,247,0.12);
  --white:#f4f5f7;
  --gray:#8a8f9e;
  --gray2:#5a5f6e;
  --border:rgba(255,255,255,0.07);
  --font-display:'Syne',sans-serif;
  --font-body:'DM Sans',sans-serif;
}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--white);font-family:var(--font-body);overflow-x:hidden;cursor:none}

/* CURSOR */
#cur{width:8px;height:8px;background:var(--blue);border-radius:50%;position:fixed;top:0;left:0;pointer-events:none;z-index:9999;transition:transform .08s}
#cur-ring{width:32px;height:32px;border:1px solid rgba(79,142,247,.5);border-radius:50%;position:fixed;top:0;left:0;pointer-events:none;z-index:9998}

/* PROGRESS */
#prog{position:fixed;top:0;left:0;height:2px;background:linear-gradient(90deg,var(--blue),var(--blue2));z-index:1000;width:0%;transition:width .1s;box-shadow:0 0 8px var(--blue)}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:100;padding:22px 64px;display:flex;justify-content:space-between;align-items:center;transition:all .3s}
nav.solid{background:rgba(14,15,17,.92);backdrop-filter:blur(16px);border-bottom:1px solid var(--border);padding:16px 64px}
.nav-logo{font-family:var(--font-display);font-weight:800;font-size:1rem;letter-spacing:.04em;color:var(--white)}
.nav-logo span{color:var(--blue)}
.nav-links{display:flex;gap:32px;align-items:center}
.nav-links a{font-size:.75rem;font-weight:500;letter-spacing:.1em;text-transform:uppercase;color:var(--gray);text-decoration:none;transition:color .2s}
.nav-links a:hover{color:var(--white)}
.nav-cta{background:var(--blue);color:#fff !important;padding:8px 20px;border-radius:4px;font-weight:600 !important}
.nav-cta:hover{background:#3a7bf0 !important}

/* HERO */
#hero{min-height:100vh;display:grid;grid-template-columns:1fr 1fr;gap:0;position:relative;overflow:hidden}
.hero-left{display:flex;flex-direction:column;justify-content:center;padding:140px 64px 80px;position:relative;z-index:1}
.hero-right{display:flex;flex-direction:column;justify-content:center;align-items:center;padding:140px 64px 80px;position:relative;border-left:1px solid var(--border)}
.hero-eyebrow{font-size:.68rem;letter-spacing:.22em;text-transform:uppercase;color:var(--blue);margin-bottom:20px;opacity:0;animation:slideUp .6s .2s forwards}
.hero-name{font-family:var(--font-display);font-size:clamp(3.2rem,6vw,5.5rem);font-weight:800;line-height:.96;color:var(--white);margin-bottom:24px;opacity:0;animation:slideUp .7s .4s forwards}
.hero-name .outline{-webkit-text-stroke:1px var(--white);color:transparent}
.hero-typewriter{font-size:1.1rem;font-weight:300;color:var(--gray);margin-bottom:36px;min-height:1.6em;opacity:0;animation:fadeIn .6s .9s forwards}
.hero-typewriter span{color:var(--blue);font-weight:500}
.hero-desc{font-size:.92rem;line-height:1.75;color:var(--gray);max-width:440px;margin-bottom:48px;opacity:0;animation:slideUp .6s 1.1s forwards}
.hero-desc strong{color:var(--white);font-weight:500}
.hero-btns{display:flex;gap:16px;opacity:0;animation:slideUp .6s 1.3s forwards}
.btn-blue{background:var(--blue);color:#fff;padding:13px 28px;border-radius:4px;font-size:.8rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;text-decoration:none;transition:all .2s;display:inline-block}
.btn-blue:hover{background:#3a7bf0;transform:translateY(-2px)}
.btn-ghost{border:1px solid var(--border);color:var(--white);padding:13px 28px;border-radius:4px;font-size:.8rem;font-weight:500;letter-spacing:.08em;text-transform:uppercase;text-decoration:none;transition:all .2s;display:inline-block}
.btn-ghost:hover{border-color:var(--blue);transform:translateY(-2px)}

/* HERO STATS CARD */
.hero-card{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:36px;width:100%;max-width:380px;opacity:0;animation:slideLeft .7s .8s forwards}
.hero-card-title{font-size:.68rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gray);margin-bottom:28px}
.stat-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-bottom:32px}
.stat{background:var(--bg3);border-radius:8px;padding:20px}
.stat-n{font-family:var(--font-display);font-size:2rem;font-weight:800;color:var(--blue);line-height:1}
.stat-l{font-size:.72rem;color:var(--gray);margin-top:6px;letter-spacing:.05em}
.tech-stack{display:flex;flex-wrap:wrap;gap:8px}
.tech-badge{background:var(--blue-dim);color:var(--blue2);font-size:.7rem;font-weight:500;padding:5px 12px;border-radius:4px;letter-spacing:.04em}

/* BG GRID */
.hero-grid-bg{position:absolute;inset:0;background-image:linear-gradient(var(--border) 1px,transparent 1px),linear-gradient(90deg,var(--border) 1px,transparent 1px);background-size:48px 48px;mask-image:radial-gradient(ellipse 70% 70% at 50% 50%,black,transparent);pointer-events:none}
.hero-glow{position:absolute;top:20%;right:-10%;width:500px;height:500px;background:radial-gradient(circle,rgba(79,142,247,.06),transparent 60%);pointer-events:none}

/* SCROLL INDICATOR */
.scroll-hint{position:absolute;bottom:36px;left:64px;display:flex;align-items:center;gap:12px;font-size:.68rem;letter-spacing:.14em;text-transform:uppercase;color:var(--gray2);opacity:0;animation:fadeIn 1s 2s forwards}
.scroll-line{width:36px;height:1px;background:var(--blue);animation:pulse 2s infinite}

/* SECTIONS */
.section{padding:100px 64px;max-width:1200px;margin:0 auto}
.sec-tag{font-size:.68rem;letter-spacing:.2em;text-transform:uppercase;color:var(--blue);display:block;margin-bottom:14px}
.sec-title{font-family:var(--font-display);font-size:clamp(2rem,4vw,3rem);font-weight:800;line-height:1.05;margin-bottom:56px}
.sec-title .dim{-webkit-text-stroke:1px rgba(244,245,247,.3);color:transparent}

/* REVEAL */
.reveal{opacity:0;transform:translateY(32px);transition:opacity .65s ease,transform .65s ease}
.reveal.in{opacity:1;transform:none}
.d1{transition-delay:.08s}.d2{transition-delay:.16s}.d3{transition-delay:.24s}.d4{transition-delay:.32s}

/* ABOUT */
#about{background:var(--bg2)}
.about-grid{display:grid;grid-template-columns:1.1fr .9fr;gap:64px;align-items:start}
.about-text{font-size:.97rem;line-height:1.85;color:var(--gray)}
.about-text strong{color:var(--white);font-weight:500}
.about-cards{display:flex;flex-direction:column;gap:14px}
.acard{background:var(--bg3);border:1px solid var(--border);border-left:3px solid var(--blue);border-radius:0 6px 6px 0;padding:18px 22px;transition:transform .25s,background .25s}
.acard:hover{transform:translateX(6px);background:rgba(79,142,247,.05)}
.acard-t{font-weight:600;font-size:.88rem;margin-bottom:4px}
.acard-d{font-size:.78rem;color:var(--gray);line-height:1.5}

/* EXPERIENCE */
.timeline{position:relative;padding-left:28px}
.tl-line{position:absolute;left:0;top:0;bottom:0;width:1px;background:linear-gradient(to bottom,var(--blue),transparent)}
.tl-item{position:relative;margin-bottom:52px}
.tl-dot{position:absolute;left:-33px;top:6px;width:11px;height:11px;background:var(--blue);border-radius:50%;border:2px solid var(--bg);box-shadow:0 0 0 3px rgba(79,142,247,.25);transition:box-shadow .3s}
.tl-item:hover .tl-dot{box-shadow:0 0 0 7px rgba(79,142,247,.15)}
.tl-date{font-size:.7rem;letter-spacing:.12em;text-transform:uppercase;color:var(--blue);margin-bottom:8px}
.tl-badge{display:inline-block;background:var(--blue-dim);color:var(--blue2);font-size:.65rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;padding:3px 10px;border-radius:3px;margin-bottom:12px}
.tl-role{font-family:var(--font-display);font-size:1.15rem;font-weight:700;margin-bottom:3px}
.tl-co{font-size:.85rem;color:var(--gray);margin-bottom:18px}
.tl-bullets{list-style:none;display:flex;flex-direction:column;gap:7px}
.tl-bullets li{font-size:.85rem;color:#a0a8b8;padding-left:16px;position:relative;line-height:1.6}
.tl-bullets li::before{content:'→';position:absolute;left:0;color:var(--blue);font-size:.78rem}

/* SKILLS */
#skills{background:var(--bg2)}
.skills-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.sk-card{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:26px;position:relative;overflow:hidden;transition:border-color .3s,transform .3s}
.sk-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--blue);transform:scaleX(0);transform-origin:left;transition:transform .4s}
.sk-card:hover{border-color:rgba(79,142,247,.3);transform:translateY(-4px)}
.sk-card:hover::before{transform:scaleX(1)}
.sk-icon{font-size:1.5rem;margin-bottom:14px}
.sk-title{font-weight:700;font-size:.88rem;margin-bottom:14px;color:var(--white)}
.sk-tags{display:flex;flex-wrap:wrap;gap:7px}
.sk-tag{background:rgba(255,255,255,.05);color:var(--gray);font-size:.68rem;padding:4px 10px;border-radius:3px;transition:all .2s}
.sk-card:hover .sk-tag{background:var(--blue-dim);color:var(--blue2)}

/* SKILL BARS */
.bars{margin-top:48px}
.bar-item{margin-bottom:20px}
.bar-top{display:flex;justify-content:space-between;margin-bottom:8px}
.bar-label{font-size:.82rem;font-weight:500}
.bar-pct{font-size:.75rem;color:var(--blue)}
.bar-track{height:4px;background:rgba(255,255,255,.07);border-radius:2px;overflow:hidden}
.bar-fill{height:100%;background:linear-gradient(90deg,var(--blue),var(--blue2));border-radius:2px;width:0%;transition:width 1s ease}

/* PROJECT */
.proj-card{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:48px;position:relative;overflow:hidden;transition:border-color .3s}
.proj-card::after{content:'';position:absolute;bottom:0;right:0;width:300px;height:300px;background:radial-gradient(circle,rgba(79,142,247,.06),transparent 60%);pointer-events:none}
.proj-card:hover{border-color:rgba(79,142,247,.3)}
.proj-label{display:inline-block;background:var(--blue);color:#fff;font-size:.65rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;padding:4px 12px;border-radius:3px;margin-bottom:20px}
.proj-title{font-family:var(--font-display);font-size:1.7rem;font-weight:800;margin-bottom:6px}
.proj-org{font-size:.85rem;color:var(--blue);margin-bottom:28px;font-weight:500}
.proj-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px 40px}
.proj-grid li{font-size:.84rem;color:#a0a8b8;padding-left:16px;position:relative;line-height:1.6;list-style:none}
.proj-grid li::before{content:'▸';position:absolute;left:0;color:var(--blue);font-size:.75rem}

/* EDUCATION */
.edu-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-bottom:32px}
.edu-card{background:var(--bg2);border:1px solid var(--border);border-radius:8px;padding:28px;transition:border-color .3s,transform .3s}
.edu-card:hover{border-color:rgba(79,142,247,.3);transform:translateY(-4px)}
.edu-deg{font-weight:700;font-size:.97rem;margin-bottom:6px}
.edu-sch{font-size:.82rem;color:var(--blue);margin-bottom:4px}
.edu-yr{font-size:.75rem;color:var(--gray)}
.cert-row{display:flex;flex-wrap:wrap;gap:12px}
.cert{background:var(--blue-dim);border:1px solid rgba(79,142,247,.25);color:var(--blue2);font-size:.75rem;font-weight:600;padding:8px 18px;border-radius:4px;transition:background .2s}
.cert:hover{background:rgba(79,142,247,.2)}

/* CONTACT */
#contact-wrap{background:linear-gradient(135deg,#111827 0%,#0e1420 50%,#0e0f11 100%)}
.contact-inner{max-width:800px;margin:0 auto;padding:100px 64px;text-align:center}
.contact-inner .sec-title{margin-bottom:16px}
.contact-sub{font-size:.97rem;color:var(--gray);line-height:1.75;margin-bottom:48px}
.contact-links{display:flex;justify-content:center;flex-wrap:wrap;gap:14px;margin-bottom:48px}
.c-link{background:rgba(255,255,255,.06);border:1px solid var(--border);color:var(--white);text-decoration:none;padding:12px 22px;border-radius:6px;font-size:.8rem;font-weight:500;letter-spacing:.06em;transition:all .2s}
.c-link:hover{background:var(--blue-dim);border-color:rgba(79,142,247,.4);color:var(--blue2)}
.rights{font-size:.73rem;color:var(--gray2);letter-spacing:.08em}

/* FOOTER */
footer{background:#080a0d;text-align:center;padding:24px;font-size:.7rem;color:var(--gray2)}
footer span{color:var(--blue)}

/* ANIMATIONS */
@keyframes slideUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:none}}
@keyframes slideLeft{from{opacity:0;transform:translateX(24px)}to{opacity:1;transform:none}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0}}
.blink{animation:blink .9s infinite}

/* MOBILE */
@media(max-width:900px){
  #hero{grid-template-columns:1fr}
  .hero-right{display:none}
  .section{padding:72px 28px}
  nav{padding:16px 28px}
  nav.solid{padding:14px 28px}
  .nav-links{display:none}
  body{cursor:auto}
  #cur,#cur-ring{display:none}
  .about-grid{grid-template-columns:1fr}
  .skills-grid{grid-template-columns:1fr 1fr}
  .proj-grid{grid-template-columns:1fr}
  .edu-grid{grid-template-columns:1fr}
  .hero-left{padding:120px 28px 60px}
}
</style>
</head>
<body>

<div id="cur"></div>
<div id="cur-ring"></div>
<div id="prog"></div>

<!-- NAV -->
<nav id="nav">
  <div class="nav-logo">SJ <span>·</span> Resume</div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#experience">Experience</a>
    <a href="#skills">Skills</a>
    <a href="#project">Project</a>
    <a href="#education">Education</a>
    <a href="#contact-wrap" class="nav-cta">Contact</a>
  </div>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-grid-bg"></div>
  <div class="hero-glow"></div>

  <div class="hero-left">
    <div class="hero-eyebrow">Sales · Analytics · Technology</div>
    <h1 class="hero-name">Sarvang<br><span class="outline">Jain</span></h1>
    <div class="hero-typewriter">Currently: <span id="typewriter"></span><span class="blink">|</span></div>
    <p class="hero-desc">
      <strong>4+ years</strong> spanning energy sales, field operations and data analytics.
      Power BI dashboards, SQL queries and CRM pipelines — I bridge
      <strong>commercial instinct</strong> with <strong>technical precision.</strong>
    </p>
    <div class="hero-btns">
      <a href="#experience" class="btn-blue">View Experience</a>
      <a href="#contact-wrap" class="btn-ghost">Get in Touch</a>
    </div>
  </div>

  <div class="hero-right">
    <div class="hero-card">
      <div class="hero-card-title">At a glance</div>
      <div class="stat-grid">
        <div class="stat">
          <div class="stat-n">4+</div>
          <div class="stat-l">Years Experience</div>
        </div>
        <div class="stat">
          <div class="stat-n">3</div>
          <div class="stat-l">Industries</div>
        </div>
        <div class="stat">
          <div class="stat-n">MoA</div>
          <div class="stat-l">RMIT University</div>
        </div>
        <div class="stat">
          <div class="stat-n">VIC</div>
          <div class="stat-l">Melbourne</div>
        </div>
      </div>
      <div class="hero-card-title" style="margin-bottom:14px">Tech stack</div>
      <div class="tech-stack">
        <span class="tech-badge">Power BI</span>
        <span class="tech-badge">SQL</span>
        <span class="tech-badge">R Programming</span>
        <span class="tech-badge">Excel</span>
        <span class="tech-badge">CRM</span>
        <span class="tech-badge">Data Analytics</span>
      </div>
    </div>
  </div>

  <div class="scroll-hint">
    <div class="scroll-line"></div>
    Scroll
  </div>
</section>

<!-- ABOUT -->
<div id="about">
<div class="section">
  <span class="sec-tag reveal">About Me</span>
  <h2 class="sec-title reveal">Where <span class="dim">sales instinct</span><br>meets data intelligence.</h2>
  <div class="about-grid">
    <p class="about-text reveal">
      I'm a <strong>sales and analytics professional</strong> currently completing a Master of Analytics at RMIT University in Melbourne. My career spans energy sales, field sales and financial management — giving me a rare blend of commercial hustle and analytical rigour.<br><br>
      My industry project delivering <strong>live Power BI dashboards for Arrotex Pharmaceuticals</strong> proves I can turn complex data into clear business decisions. Whether I'm closing a contract or building a KPI framework, I bring the same drive: <strong>make it work, make it count.</strong>
    </p>
    <div class="about-cards">
      <div class="acard reveal d1">
        <div class="acard-t">📊 Data → Decisions</div>
        <div class="acard-d">Power BI dashboards, KPI frameworks and analytics that give teams real-time clarity.</div>
      </div>
      <div class="acard reveal d2">
        <div class="acard-t">⚙️ Sales Automation</div>
        <div class="acard-d">CRM mastery, pipeline management and process automation to unlock team performance.</div>
      </div>
      <div class="acard reveal d3">
        <div class="acard-t">🤝 Stakeholder Engagement</div>
        <div class="acard-d">Confident presenter, cross-functional collaborator and user coach.</div>
      </div>
      <div class="acard reveal d4">
        <div class="acard-t">🔍 Continuous Improvement</div>
        <div class="acard-d">Always scanning for process gaps, inefficiencies and smarter ways of working.</div>
      </div>
    </div>
  </div>
</div>
</div>

<!-- EXPERIENCE -->
<div id="experience">
<div class="section">
  <span class="sec-tag reveal">Career History</span>
  <h2 class="sec-title reveal">Work <span class="dim">Experience</span></h2>
  <div class="timeline">
    <div class="tl-line"></div>

    <div class="tl-item reveal">
      <div class="tl-dot"></div>
      <div class="tl-date">Aug 2025 – Present</div>
      <div class="tl-badge">Current</div>
      <div class="tl-role">Sales Operations Manager</div>
      <div class="tl-co">Redefine Energy · Melbourne, VIC</div>
      <ul class="tl-bullets">
        <li>Perform daily analysis of sales figures to identify performance trends and drive team improvements</li>
        <li>Utilize CRM to manage customer pipelines, track interactions and ensure accurate follow-up scheduling</li>
        <li>Conduct market research to evaluate customer needs and identify new energy sales opportunities</li>
        <li>Negotiate and close energy contracts, presenting tailored solutions to each client's requirements</li>
        <li>Analyse customer behaviour data to refine targeting strategies and improve conversion rates</li>
      </ul>
    </div>

    <div class="tl-item reveal">
      <div class="tl-dot"></div>
      <div class="tl-date">Jul 2024 – Aug 2025</div>
      <div class="tl-role">Field Sales Representative</div>
      <div class="tl-co">Smart Upgrades · Melbourne, VIC</div>
      <ul class="tl-bullets">
        <li>Generated new business through door-to-door sales, cold calling and referral networks across territories</li>
        <li>Consistently met and exceeded weekly/monthly sales targets through disciplined pipeline management</li>
        <li>Maintained accurate CRM records of leads, appointments and activities for performance reporting</li>
        <li>Conducted on-site consultations explaining government rebates, promotions and financing options</li>
        <li>Collaborated with installation and operations teams to ensure seamless post-sale experiences</li>
      </ul>
    </div>

    <div class="tl-item reveal">
      <div class="tl-dot"></div>
      <div class="tl-date">Sep 2021 – May 2024</div>
      <div class="tl-role">Accountant</div>
      <div class="tl-co">Sambhav Associates · Banswara, Rajasthan</div>
      <ul class="tl-bullets">
        <li>Managed bookkeeping, account reconciliations and financial records with precision</li>
        <li>Prepared financial statements and Excel-based budget tracking reports for multiple client accounts</li>
        <li>Analysed client transactions to identify discrepancies and resolve issues efficiently</li>
      </ul>
    </div>

  </div>
</div>
</div>

<!-- SKILLS -->
<div id="skills">
<div style="background:var(--bg2)">
<div class="section">
  <span class="sec-tag reveal">Capabilities</span>
  <h2 class="sec-title reveal">Skills & <span class="dim">Toolkit</span></h2>
  <div class="skills-grid">
    <div class="sk-card reveal d1">
      <div class="sk-icon">📊</div>
      <div class="sk-title">Analytics & BI</div>
      <div class="sk-tags">
        <span class="sk-tag">Power BI</span><span class="sk-tag">Dashboards</span>
        <span class="sk-tag">KPI Reporting</span><span class="sk-tag">Data Visualisation</span>
        <span class="sk-tag">Trend Analysis</span>
      </div>
    </div>
    <div class="sk-card reveal d2">
      <div class="sk-icon">💻</div>
      <div class="sk-title">Data & Coding</div>
      <div class="sk-tags">
        <span class="sk-tag">SQL</span><span class="sk-tag">R Programming</span>
        <span class="sk-tag">Excel Advanced</span><span class="sk-tag">Data Cleaning</span>
        <span class="sk-tag">ETL</span>
      </div>
    </div>
    <div class="sk-card reveal d3">
      <div class="sk-icon">⚙️</div>
      <div class="sk-title">Sales Technology</div>
      <div class="sk-tags">
        <span class="sk-tag">CRM Software</span><span class="sk-tag">Pipeline Mgmt</span>
        <span class="sk-tag">Lead Tracking</span><span class="sk-tag">Sales Automation</span>
      </div>
    </div>
    <div class="sk-card reveal d1">
      <div class="sk-icon">🤝</div>
      <div class="sk-title">Commercial</div>
      <div class="sk-tags">
        <span class="sk-tag">B2B & B2C Sales</span><span class="sk-tag">Negotiation</span>
        <span class="sk-tag">Lead Conversion</span><span class="sk-tag">Market Research</span>
      </div>
    </div>
    <div class="sk-card reveal d2">
      <div class="sk-icon">🌏</div>
      <div class="sk-title">Communication</div>
      <div class="sk-tags">
        <span class="sk-tag">Presentations</span><span class="sk-tag">User Coaching</span>
        <span class="sk-tag">Cross-Cultural</span><span class="sk-tag">Report Writing</span>
      </div>
    </div>
    <div class="sk-card reveal d3">
      <div class="sk-icon">📋</div>
      <div class="sk-title">Finance</div>
      <div class="sk-tags">
        <span class="sk-tag">Financial Reporting</span><span class="sk-tag">Bookkeeping</span>
        <span class="sk-tag">Reconciliation</span><span class="sk-tag">Budget Tracking</span>
      </div>
    </div>
  </div>

  <!-- PROFICIENCY BARS -->
  <div class="bars reveal">
    <div style="font-size:.68rem;letter-spacing:.18em;text-transform:uppercase;color:var(--blue);margin-bottom:28px;margin-top:56px">Proficiency</div>
    <div class="bar-item">
      <div class="bar-top"><span class="bar-label">Power BI & Data Visualisation</span><span class="bar-pct">85%</span></div>
      <div class="bar-track"><div class="bar-fill" data-w="85"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-top"><span class="bar-label">CRM & Sales Pipeline Management</span><span class="bar-pct">92%</span></div>
      <div class="bar-track"><div class="bar-fill" data-w="92"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-top"><span class="bar-label">SQL & Data Analysis</span><span class="bar-pct">78%</span></div>
      <div class="bar-track"><div class="bar-fill" data-w="78"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-top"><span class="bar-label">B2B & B2C Sales</span><span class="bar-pct">95%</span></div>
      <div class="bar-track"><div class="bar-fill" data-w="95"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-top"><span class="bar-label">Microsoft Excel Advanced</span><span class="bar-pct">88%</span></div>
      <div class="bar-track"><div class="bar-fill" data-w="88"></div></div>
    </div>
  </div>
</div>
</div>
</div>

<!-- PROJECT -->
<div id="project">
<div class="section">
  <span class="sec-tag reveal">Featured Work</span>
  <h2 class="sec-title reveal">Industry <span class="dim">Project</span></h2>
  <div class="proj-card reveal">
    <div class="proj-label">Work Integrated Learning · 2026</div>
    <div class="proj-title">Arrotex Pharmaceuticals × RMIT</div>
    <div class="proj-org">Industry Project Intern · Power BI · Data Analytics · Business Intelligence</div>
    <ul class="proj-grid">
      <li>Built interactive Power BI dashboards for performance monitoring and executive reporting</li>
      <li>Analyzed business and operational data to surface trends and support strategic decisions</li>
      <li>Performed end-to-end data cleaning, transformation and ETL pipeline preparation</li>
      <li>Developed KPIs and visualizations for academic and industry stakeholders</li>
      <li>Applied BI techniques to solve real-world pharmaceutical business challenges</li>
      <li>Presented findings and recommendations to senior stakeholders with confidence</li>
    </ul>
  </div>
</div>
</div>

<!-- EDUCATION -->
<div id="education" style="background:var(--bg2)">
<div class="section">
  <span class="sec-tag reveal">Qualifications</span>
  <h2 class="sec-title reveal">Education & <span class="dim">Certifications</span></h2>
  <div class="edu-grid">
    <div class="edu-card reveal d1">
      <div class="edu-deg">Master of Analytics</div>
      <div class="edu-sch">RMIT University · Melbourne</div>
      <div class="edu-yr">2024 – June 2026</div>
    </div>
    <div class="edu-card reveal d2">
      <div class="edu-deg">Bachelor of Commerce</div>
      <div class="edu-sch">Gyayak College · Rajasthan</div>
      <div class="edu-yr">2018 – 2021</div>
    </div>
  </div>
  <div class="cert-row reveal">
    <div class="cert">🏅 Google Business Analytics Certificate</div>
    <div class="cert">🏅 Common Proficiency Test (CPT Cleared · 2018)</div>
  </div>
</div>
</div>

<!-- CONTACT -->
<div id="contact-wrap">
<div class="contact-inner">
  <span class="sec-tag reveal" style="display:block;text-align:center">Let's Connect</span>
  <h2 class="sec-title reveal" style="text-align:center">Open to <span class="dim">great</span><br>opportunities.</h2>
  <p class="contact-sub reveal">I bring the rare combination of real-world sales experience and modern data analytics skills. Let's talk about what I can bring to your team.</p>
  <div class="contact-links reveal">
    <a href="mailto:sarvangjain3@gmail.com" class="c-link">✉ sarvangjain3@gmail.com</a>
    <a href="tel:0474464470" class="c-link">📱 0474 464 470</a>
    <a href="https://www.linkedin.com/in/sarvangjain22062000" target="_blank" class="c-link">🔗 LinkedIn</a>
    <a href="https://checkmyresumefornestle.netlify.app/" target="_blank" class="c-link">🌐 Interactive Resume</a>
  </div>
  <div class="rights reveal">✅ Full Australian Working Rights &nbsp;·&nbsp; Available for pre-employment checks &nbsp;·&nbsp; References on request</div>
</div>
</div>

<footer>Built by <span>Sarvang Jain</span> · Sales & Analytics Professional · Melbourne, VIC · 2026</footer>

<script>
// Cursor
const cur=document.getElementById('cur'),ring=document.getElementById('cur-ring');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{
  mx=e.clientX;my=e.clientY;
  cur.style.transform=`translate(${mx-4}px,${my-4}px)`;
});
(function loop(){
  rx+=(mx-rx)*.1;ry+=(my-ry)*.1;
  ring.style.transform=`translate(${rx-16}px,${ry-16}px)`;
  requestAnimationFrame(loop);
})();
document.querySelectorAll('a,button,.acard,.sk-card,.edu-card,.tl-item').forEach(el=>{
  el.addEventListener('mouseenter',()=>{ring.style.transform+=' scale(1.6)';ring.style.borderColor='rgba(79,142,247,.8)'});
  el.addEventListener('mouseleave',()=>{ring.style.borderColor='rgba(79,142,247,.5)'});
});

// Progress bar
const prog=document.getElementById('prog');
window.addEventListener('scroll',()=>{
  const pct=window.scrollY/(document.body.scrollHeight-window.innerHeight)*100;
  prog.style.width=pct+'%';
});

// Nav
const nav=document.getElementById('nav');
window.addEventListener('scroll',()=>nav.classList.toggle('solid',window.scrollY>60));

// Typewriter
const roles=['Sales Operations Manager','Analytics Professional','Power BI Developer','CRM Specialist','Field Sales Leader'];
let ri=0,ci=0,deleting=false,tw=document.getElementById('typewriter');
function type(){
  const r=roles[ri];
  if(!deleting){tw.textContent=r.slice(0,++ci);if(ci===r.length){deleting=true;setTimeout(type,1600);return}}
  else{tw.textContent=r.slice(0,--ci);if(ci===0){deleting=false;ri=(ri+1)%roles.length}}
  setTimeout(type,deleting?50:90);
}
setTimeout(type,1400);

// Reveal on scroll
const obs=new IntersectionObserver(entries=>{
  entries.forEach(e=>{if(e.isIntersecting)e.target.classList.add('in')});
},{threshold:.12,rootMargin:'0px 0px -40px 0px'});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

// Skill bars
const barObs=new IntersectionObserver(entries=>{
  entries.forEach(e=>{
    if(e.isIntersecting){
      e.target.querySelectorAll('.bar-fill').forEach(b=>{
        b.style.width=b.dataset.w+'%';
      });
    }
  });
},{threshold:.3});
document.querySelectorAll('.bars').forEach(el=>barObs.observe(el));
</script>
</body>
</html>
HTMLEOF
echo "Done"
 






