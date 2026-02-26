
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Asmaa — Content and Digital Marketing Expert</title>
<style>
  :root {
    --black: #0A0A0A;
    --cream: #F5F0E8;
    --pink: #FF4D6D;
    --yellow: #FFD60A;
    --green: #06D6A0;
    --orange: #FF6B35;
    --gray: rgba(245,240,232,0.55);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--black);
    color: var(--cream);
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    padding: 1rem 2.5rem;
    display: flex; justify-content: space-between; align-items: center;
    z-index: 100;
    background: rgba(10,10,10,0.95);
    border-bottom: 1px solid rgba(255,255,255,0.07);
  }
  .nav-logo { font-size: 1.4rem; font-weight: 900; letter-spacing: 4px; color: var(--yellow); text-transform: uppercase; }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a { color: var(--cream); text-decoration: none; font-size: 0.8rem; font-weight: 600; letter-spacing: 1.5px; text-transform: uppercase; transition: color 0.2s; }
  .nav-links a:hover { color: var(--yellow); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: grid; grid-template-columns: 1fr 1fr;
    align-items: center;
    padding: 7rem 2.5rem 3rem;
    gap: 3rem;
  }
  .hero-tag {
    display: inline-block;
    background: var(--pink); color: var(--black);
    font-size: 0.65rem; font-weight: 800;
    letter-spacing: 3px; text-transform: uppercase;
    padding: 0.4rem 1rem; margin-bottom: 1.5rem;
    animation: fadeUp 0.6s ease 0.1s both;
  }
  .hero h1 {
    font-size: clamp(3.5rem, 7vw, 6.5rem);
    font-weight: 900; line-height: 0.95;
    letter-spacing: -1px; margin-bottom: 1.5rem;
    text-transform: uppercase;
    animation: fadeUp 0.6s ease 0.2s both;
  }
  .hero h1 .accent { color: var(--yellow); }
  .hero h1 .stroke { -webkit-text-stroke: 2px var(--cream); color: transparent; }
  .hero-desc {
    font-size: 1rem; line-height: 1.75; color: var(--gray);
    max-width: 480px; margin-bottom: 2.5rem;
    animation: fadeUp 0.6s ease 0.3s both;
  }
  .hero-desc strong { color: var(--green); font-weight: 700; }
  .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; animation: fadeUp 0.6s ease 0.4s both; }

  .btn-primary {
    background: var(--yellow); color: var(--black);
    padding: 0.9rem 2rem; font-weight: 800; font-size: 0.85rem;
    letter-spacing: 1.5px; text-transform: uppercase;
    text-decoration: none; display: inline-block;
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
  }
  .btn-primary:hover { transform: translate(-3px,-3px); box-shadow: 6px 6px 0 var(--pink); }

  .btn-outline {
    background: transparent; color: var(--cream);
    padding: 0.9rem 2rem; font-weight: 700; font-size: 0.85rem;
    letter-spacing: 1.5px; text-transform: uppercase;
    text-decoration: none; display: inline-block;
    border: 2px solid rgba(245,240,232,0.3);
    transition: border-color 0.2s, color 0.2s;
    cursor: pointer;
  }
  .btn-outline:hover { border-color: var(--yellow); color: var(--yellow); }
  .btn-outline.green { border-color: var(--green); color: var(--green); }
  .btn-outline.green:hover { background: rgba(6,214,160,0.1); }

  /* STAT CARDS */
  .hero-right { display: flex; flex-direction: column; gap: 1rem; animation: fadeUp 0.6s ease 0.5s both; }
  .stat-card {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    border-left: 4px solid var(--pink);
    padding: 1.2rem 1.5rem;
    transition: transform 0.3s;
  }
  .stat-card:hover { transform: translateX(-6px); }
  .stat-card:nth-child(2) { border-left-color: var(--yellow); }
  .stat-card:nth-child(3) { border-left-color: var(--green); }
  .stat-card:nth-child(4) { border-left-color: var(--orange); }
  .stat-number { font-size: 2.8rem; font-weight: 900; color: var(--yellow); line-height: 1; margin-bottom: 0.2rem; }
  .stat-label { font-size: 0.75rem; color: var(--gray); text-transform: uppercase; letter-spacing: 2px; }
  .stat-note { font-size: 0.72rem; color: rgba(245,240,232,0.35); margin-top: 0.25rem; font-style: italic; }

  /* MARQUEE */
  .marquee-wrap { overflow: hidden; background: var(--pink); padding: 0.8rem 0; }
  .marquee-track { display: flex; white-space: nowrap; animation: marquee 18s linear infinite; }
  .marquee-item { font-size: 1rem; font-weight: 900; letter-spacing: 3px; color: var(--black); padding: 0 1.5rem; text-transform: uppercase; }

  /* SECTIONS */
  section { padding: 5rem 2.5rem; }
  .section-tag {
    display: inline-flex; align-items: center; gap: 0.5rem;
    font-size: 0.65rem; font-weight: 800; letter-spacing: 3px;
    text-transform: uppercase; color: var(--pink); margin-bottom: 1rem;
  }
  .section-tag::before { content: ''; width: 20px; height: 2px; background: var(--pink); }
  .section-title { font-size: clamp(2.2rem, 5vw, 3.8rem); font-weight: 900; line-height: 1; text-transform: uppercase; letter-spacing: -1px; margin-bottom: 0.8rem; }
  .section-title .yellow { color: var(--yellow); }
  .section-title .pink { color: var(--pink); }
  .section-title .green { color: var(--green); }
  .section-title .orange { color: var(--orange); }
  .section-sub { font-size: 0.95rem; color: var(--gray); max-width: 560px; line-height: 1.7; margin-bottom: 3rem; font-style: italic; }

  /* EXPERIENCE */
  #experience { background: rgba(255,255,255,0.02); }
  .timeline { position: relative; padding-left: 2rem; }
  .timeline::before {
    content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 2px;
    background: linear-gradient(to bottom, var(--pink), var(--yellow), var(--green), var(--orange));
  }
  .t-item { position: relative; margin-bottom: 3rem; padding-left: 2rem; opacity: 0; transform: translateX(-20px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .t-item.show { opacity: 1; transform: translateX(0); }
  .t-dot { position: absolute; left: -2.4rem; top: 0.3rem; width: 14px; height: 14px; border-radius: 50%; border: 3px solid var(--black); background: var(--pink); }
  .t-item:nth-child(2) .t-dot { background: var(--yellow); }
  .t-item:nth-child(3) .t-dot { background: var(--green); }
  .t-item:nth-child(4) .t-dot { background: var(--orange); }
  .t-period { font-size: 0.7rem; letter-spacing: 2px; text-transform: uppercase; color: var(--yellow); font-weight: 700; margin-bottom: 0.3rem; }
  .t-role { font-size: 1.6rem; font-weight: 900; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 0.2rem; }
  .t-company { font-size: 0.88rem; color: var(--pink); font-weight: 700; margin-bottom: 0.8rem; }
  .t-list { list-style: none; }
  .t-list li { font-size: 0.9rem; color: var(--gray); padding: 0.28rem 0 0.28rem 1.2rem; position: relative; }
  .t-list li::before { content: '->'; position: absolute; left: 0; color: var(--pink); }
  .t-badge { display: inline-block; background: rgba(255,214,10,0.1); border: 1px solid rgba(255,214,10,0.3); color: var(--yellow); font-size: 0.68rem; padding: 0.2rem 0.6rem; letter-spacing: 1px; margin-top: 0.6rem; font-weight: 700; }

  /* WORK GRID */
  .work-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 1.5rem; }
  .w-card {
    background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.07);
    padding: 1.8rem; opacity: 0; transform: translateY(20px);
    transition: opacity 0.5s ease, transform 0.5s ease, border-color 0.3s, background 0.3s;
  }
  .w-card.show { opacity: 1; transform: translateY(0); }
  .w-card:hover { transform: translateY(-6px); border-color: rgba(255,255,255,0.18); background: rgba(255,255,255,0.06); }
  .w-icon { font-size: 2rem; margin-bottom: 0.8rem; display: block; }
  .w-type { font-size: 0.62rem; letter-spacing: 3px; text-transform: uppercase; color: var(--pink); font-weight: 800; margin-bottom: 0.5rem; }
  .w-title { font-size: 1.2rem; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 0.7rem; }
  .w-desc { font-size: 0.87rem; line-height: 1.65; color: var(--gray); margin-bottom: 1.2rem; }
  .tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }
  .tag { background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.1); font-size: 0.68rem; padding: 0.22rem 0.55rem; letter-spacing: 1px; color: rgba(245,240,232,0.55); }

  /* CAMPAIGNS */
  #campaigns { background: rgba(255,77,109,0.03); }
  .c-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; }
  .c-card { padding: 2rem; border: 1px solid rgba(255,255,255,0.07); opacity: 0; transform: translateY(20px); transition: opacity 0.5s ease, transform 0.5s ease; }
  .c-card.show { opacity: 1; transform: translateY(0); }
  .c-card:hover { transform: scale(1.02); }
  .c-featured { grid-column: 1 / -1; display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; background: rgba(255,77,109,0.06); border-color: rgba(255,77,109,0.25); }
  .c-emoji { font-size: 2.5rem; margin-bottom: 0.8rem; }
  .c-client { font-size: 0.62rem; letter-spacing: 3px; text-transform: uppercase; color: var(--green); font-weight: 800; margin-bottom: 0.4rem; }
  .c-title { font-size: 1.5rem; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 0.7rem; }
  .c-desc { font-size: 0.87rem; line-height: 1.65; color: var(--gray); margin-bottom: 1rem; }
  .c-metrics { display: flex; gap: 1.5rem; flex-wrap: wrap; margin-bottom: 1rem; }
  .metric { display: flex; flex-direction: column; gap: 0.2rem; }
  .m-val { font-size: 2rem; font-weight: 900; color: var(--yellow); line-height: 1; }
  .m-lbl { font-size: 0.68rem; color: var(--gray); letter-spacing: 1px; }

  /* SKILLS */
  .s-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 1rem; }
  .s-item { padding: 1.2rem; border: 1px solid rgba(255,255,255,0.07); opacity: 0; transform: translateY(15px); transition: opacity 0.5s ease, transform 0.5s ease, border-color 0.3s; }
  .s-item.show { opacity: 1; transform: translateY(0); }
  .s-item:hover { border-color: var(--yellow); }
  .s-label { font-size: 0.82rem; font-weight: 600; margin-bottom: 0.7rem; display: flex; justify-content: space-between; align-items: center; }
  .s-pct { color: var(--yellow); font-weight: 900; }
  .s-bar { height: 3px; background: rgba(255,255,255,0.08); }
  .s-fill { height: 100%; width: 0; background: linear-gradient(to right, var(--pink), var(--yellow)); transition: width 1.2s ease; }

  /* LANGUAGES */
  .l-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; max-width: 500px; margin-top: 2.5rem; }
  .l-card { padding: 2rem; text-align: center; background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.07); opacity: 0; transform: translateY(15px); transition: all 0.5s; }
  .l-card.show { opacity: 1; transform: translateY(0); }
  .l-flag { font-size: 2.8rem; margin-bottom: 0.7rem; }
  .l-name { font-size: 1.3rem; font-weight: 900; text-transform: uppercase; letter-spacing: 2px; margin-bottom: 0.3rem; }
  .l-level { font-size: 0.75rem; color: var(--green); font-weight: 700; letter-spacing: 1px; }

  /* CTA */
  #cta { text-align: center; padding: 7rem 2.5rem; position: relative; overflow: hidden; }
  #cta::before {
    content: 'HIRE ME'; position: absolute; font-size: 22vw; font-weight: 900;
    color: rgba(255,255,255,0.025); left: 50%; top: 50%;
    transform: translate(-50%, -50%); white-space: nowrap; pointer-events: none;
  }
  .cta-tag { font-size: 0.65rem; letter-spacing: 3px; text-transform: uppercase; color: var(--green); font-weight: 800; margin-bottom: 1rem; }
  .cta-title { font-size: clamp(2.8rem, 7vw, 5.5rem); font-weight: 900; line-height: 1; text-transform: uppercase; letter-spacing: -1px; margin-bottom: 1.2rem; }
  .cta-title .yellow { color: var(--yellow); }
  .cta-sub { font-size: 1rem; color: var(--gray); margin-bottom: 3rem; font-style: italic; max-width: 480px; margin-left: auto; margin-right: auto; line-height: 1.7; }
  .cta-btns { display: flex; gap: 1.5rem; justify-content: center; flex-wrap: wrap; margin-bottom: 2.5rem; }
  .cta-links { display: flex; gap: 2.5rem; justify-content: center; flex-wrap: wrap; }
  .cta-link { font-size: 1rem; font-weight: 700; color: var(--cream); text-decoration: none; border-bottom: 3px solid var(--pink); padding-bottom: 0.3rem; transition: color 0.2s; cursor: pointer; }
  .cta-link:hover { color: var(--pink); }
  .cta-link.phone { border-color: var(--green); }
  .cta-link.phone:hover { color: var(--green); }

  /* FOOTER */
  footer { padding: 2rem 2.5rem; border-top: 1px solid rgba(255,255,255,0.06); display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem; font-size: 0.78rem; color: rgba(245,240,232,0.35); }
  footer span { cursor: pointer; transition: color 0.2s; }
  footer span:hover { color: var(--yellow); }
  footer a { color: inherit; text-decoration: none; transition: color 0.2s; }
  footer a:hover { color: var(--yellow); }

  /* ANIMATIONS */
  @keyframes fadeUp { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes marquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    .hero { grid-template-columns: 1fr; padding-top: 6rem; }
    .c-grid { grid-template-columns: 1fr; }
    .c-featured { grid-template-columns: 1fr; }
    .nav-links { display: none; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">Asmaa.</div>
  <ul class="nav-links">
    <li><a href="#experience">Experience</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#campaigns">Campaigns</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#cta">Hire Me</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="hero-tag">Content &amp; Digital Marketing Expert</div>
    <h1>
      Words<br>
      That<br>
      <span class="accent">Actually</span><br>
      <span class="stroke">Work.</span>
    </h1>
    <p class="hero-desc">
      I don't just "create content." I make people <strong>stop scrolling</strong>,
      click that button, and actually buy things. Bilingual, data-driven,
      and annoyingly good at this.
    </p>
    <div class="hero-btns">
      <a href="#work" class="btn-primary">See My Work</a>
      <a href="#cta" class="btn-outline">Let's Talk</a>
      <a href="https://drive.google.com/drive/folders/1aZ7z4JqWmoy3EPgJKzfCdQSsUcSqk_cb" target="_blank" rel="noopener" class="btn-outline green">Full Samples</a>
    </div>
  </div>
  <div class="hero-right">
    <div class="stat-card">
      <div class="stat-number">31K</div>
      <div class="stat-label">Twitter Followers</div>
      <div class="stat-note">Grown in ONE month. Yes, one.</div>
    </div>
    <div class="stat-card">
      <div class="stat-number">6+</div>
      <div class="stat-label">Years of Experience</div>
      <div class="stat-note">Journalism to Social to Digital to All of it.</div>
    </div>
    <div class="stat-card">
      <div class="stat-number">2</div>
      <div class="stat-label">Languages</div>
      <div class="stat-note">Arabic + English. No Google Translate, I promise.</div>
    </div>
    <div class="stat-card">
      <div class="stat-number">4+</div>
      <div class="stat-label">Content Types Mastered</div>
      <div class="stat-note">Email · Scripts · Social · Push Notifs</div>
    </div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-wrap">
  <div class="marquee-track">
    <span class="marquee-item">Email Marketing</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Influencer Scripts</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Social Media Content</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Push Notifications</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Saudi Market Expert</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Arabic + English</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Email Marketing</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Influencer Scripts</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Social Media Content</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Push Notifications</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Saudi Market Expert</span>
    <span class="marquee-item">*</span>
    <span class="marquee-item">Arabic + English</span>
    <span class="marquee-item">*</span>
  </div>
</div>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-tag">Career Timeline</div>
  <h2 class="section-title">The Journey<br><span class="yellow">So Far.</span></h2>
  <p class="section-sub">From breaking news to breaking algorithms — here's how I got here. (Spoiler: a lot of coffee was involved.)</p>

  <div class="timeline">
    <div class="t-item">
      <div class="t-dot"></div>
      <div class="t-period">April 2024 — Present</div>
      <div class="t-role">Digital Marketing Manager</div>
      <div class="t-company">MidOcean University</div>
      <ul class="t-list">
        <li>Lead full social media strategy — from idea to execution to "wait, that actually went viral?"</li>
        <li>Managing creative teams, ad campaigns, and influencer partnerships</li>
        <li>Community monitoring and engagement that actually feels human</li>
      </ul>
      <span class="t-badge">Currently Here</span>
    </div>

    <div class="t-item">
      <div class="t-dot"></div>
      <div class="t-period">Feb 2021 — Feb 2024</div>
      <div class="t-role">Digital Marketing Specialist</div>
      <div class="t-company">Webook / SuperTech</div>
      <ul class="t-list">
        <li>Content for Riyadh Season — the biggest entertainment event in Saudi Arabia</li>
        <li>Email, in-app campaigns, and push notifications people actually read</li>
        <li>Data-driven optimization for conversions and traffic</li>
        <li>Grew Twitter from 0 to 31K followers in one month</li>
        <li>1,600 Instagram followers in that same month</li>
      </ul>
      <span class="t-badge">Star Achievement: 31K Twitter in 1 Month</span>
    </div>

    <div class="t-item">
      <div class="t-dot"></div>
      <div class="t-period">Feb 2019 — June 2020</div>
      <div class="t-role">Senior Social Media Specialist</div>
      <div class="t-company">O2 Group (NASH2, IDA2AT)</div>
      <ul class="t-list">
        <li>Planned and ran full social media campaigns end-to-end</li>
        <li>Wrote posts people actually stopped to read (revolutionary, I know)</li>
        <li>Performance analysis and metrics that told real stories</li>
      </ul>
    </div>

    <div class="t-item">
      <div class="t-dot"></div>
      <div class="t-period">Previous Roles</div>
      <div class="t-role">The Foundations</div>
      <div class="t-company">Multiple Organizations</div>
      <ul class="t-list">
        <li>Digital Channel Manager — CBC Egypt</li>
        <li>Social Media and Content Trainer — Freelance</li>
        <li>Reporter and Journalist — El Shorouk News</li>
        <li>Editor and Translator (yes, I do that too)</li>
      </ul>
    </div>
  </div>
</section>

<!-- WORK SAMPLES -->
<section id="work">
  <div class="section-tag">Work Samples</div>
  <h2 class="section-title">Work That<br><span class="pink">Delivered.</span></h2>
  <p class="section-sub">Not just pretty content — content that made people click, buy, sign up, and come back for more.</p>

  <div class="work-grid">
    <div class="w-card">
      <span class="w-icon">&#x1F4E7;</span>
      <div class="w-type">Email Marketing</div>
      <div class="w-title">FIFA Club World Cup Access Campaign</div>
      <div class="w-desc">Bilingual email covering accessibility ticketing — wheelchair specs, access rules — written to be warm, clear, and readable. Because nobody should feel excluded from the world's biggest games.</div>
      <div class="tags">
        <span class="tag">Arabic + English</span>
        <span class="tag">Accessibility</span>
        <span class="tag">FIFA</span>
        <span class="tag">Technical Copy</span>
      </div>
    </div>

    <div class="w-card">
      <span class="w-icon">&#x1F3CE;&#xFE0F;</span>
      <div class="w-type">Email Campaign</div>
      <div class="w-title">Formula E Early Bird Promo</div>
      <div class="w-desc">Six ticket options. Two languages. 20-33% discounts. UNESCO Heritage site. A limited-time offer that made people feel FOMO before they finished reading. Tickets from 80 to 204 SAR.</div>
      <div class="tags">
        <span class="tag">Formula E</span>
        <span class="tag">Early Bird</span>
        <span class="tag">Urgency Copy</span>
        <span class="tag">Bilingual</span>
      </div>
    </div>

    <div class="w-card">
      <span class="w-icon">&#x1F3AC;</span>
      <div class="w-type">Influencer Script</div>
      <div class="w-title">Melai T14 Laser Device — 1,500+ Words</div>
      <div class="w-desc">Complete script: hook, unboxing, 5 lens types, step-by-step usage, FDA approvals, discount codes, warranty, and shipping — all sounding like a real human, not a robot reading a manual.</div>
      <div class="tags">
        <span class="tag">Beauty Tech</span>
        <span class="tag">1,500+ Words</span>
        <span class="tag">Saudi FDA</span>
        <span class="tag">Authentic Voice</span>
      </div>
    </div>

    <div class="w-card">
      <span class="w-icon">&#x1F4F1;</span>
      <div class="w-type">Push Notifications</div>
      <div class="w-title">Re-engagement Notifications — Webook</div>
      <div class="w-desc">When users missed sold-out events, we didn't say "sorry!" — we offered the resale platform as the solution immediately. Sharp copy that cut through notification fatigue.</div>
      <div class="tags">
        <span class="tag">Push Notifs</span>
        <span class="tag">Re-engagement</span>
        <span class="tag">Conversion</span>
        <span class="tag">Ultra-Short Copy</span>
      </div>
    </div>

    <div class="w-card">
      <span class="w-icon">&#x1F393;</span>
      <div class="w-type">Social Media Video Scripts</div>
      <div class="w-title">MidOcean University — 4 Program Videos</div>
      <div class="w-desc">Scripts for Project Management, MBA, Cybersecurity, and IT programs. Each opens with the audience's exact pain point — then positions education as the only logical answer.</div>
      <div class="tags">
        <span class="tag">Education</span>
        <span class="tag">Video Scripts</span>
        <span class="tag">Problem-Solution</span>
        <span class="tag">CTA</span>
      </div>
    </div>

    <div class="w-card">
      <span class="w-icon">&#x1F3C4;</span>
      <div class="w-type">Social Media Content</div>
      <div class="w-title">Hala Yalla Platform — Multi-Campaign</div>
      <div class="w-desc">Bilingual social content for Saudi Arabia's leading entertainment platform. Paddle sports, art, desert VIP tours, adrenaline — storytelling that made people reach for their wallets before finishing the caption.</div>
      <div class="tags">
        <span class="tag">Entertainment</span>
        <span class="tag">Saudi Arabia</span>
        <span class="tag">Bilingual</span>
        <span class="tag">Visual Story</span>
      </div>
    </div>
  </div>
</section>

<!-- CAMPAIGNS -->
<section id="campaigns">
  <div class="section-tag">Highlight Campaigns</div>
  <h2 class="section-title">The Big<br><span class="green">Wins.</span></h2>
  <p class="section-sub">The campaigns I'm genuinely proud of. Numbers don't lie — even when they're embarrassingly good.</p>

  <div class="c-grid">
    <div class="c-card c-featured">
      <div>
        <div class="c-emoji">&#x1F3DF;&#xFE0F;</div>
        <div class="c-client">Webook / SuperTech</div>
        <div class="c-title">Riyadh Season Content Empire</div>
        <div class="c-desc">Full content strategy and execution for Saudi Arabia's biggest entertainment season. Email, in-app banners, push notifications — every touchpoint, every platform, two languages, zero misses.</div>
      </div>
      <div>
        <div class="c-metrics">
          <div class="metric"><div class="m-val">31K</div><div class="m-lbl">Twitter Month 1</div></div>
          <div class="metric"><div class="m-val">1.6K</div><div class="m-lbl">Instagram Month 1</div></div>
          <div class="metric"><div class="m-val">3yr</div><div class="m-lbl">Client Retention</div></div>
        </div>
        <div class="tags">
          <span class="tag">Saudi Season</span>
          <span class="tag">Multi-Platform</span>
          <span class="tag">Email + App + Push</span>
          <span class="tag">Bilingual</span>
        </div>
      </div>
    </div>

    <div class="c-card">
      <div class="c-emoji">&#x26BD;</div>
      <div class="c-client">FIFA x Accessibility</div>
      <div class="c-title">Club World Cup — Inclusive Ticketing</div>
      <div class="c-desc">Bilingual campaign ensuring fans with disabilities had a seamless experience. Technical specs met inclusive tone. A rare combo — done right.</div>
      <div class="tags"><span class="tag">FIFA</span><span class="tag">Bilingual</span><span class="tag">Inclusive</span></div>
    </div>

    <div class="c-card">
      <div class="c-emoji">&#x26A1;</div>
      <div class="c-client">Formula E x Diriyah</div>
      <div class="c-title">Early Bird FOMO Machine</div>
      <div class="c-desc">UNESCO site. 6 ticket tiers. Up to 33% discount. Time-limited urgency that made people act before they thought twice.</div>
      <div class="tags"><span class="tag">Formula E</span><span class="tag">Urgency</span><span class="tag">20-33% Off</span></div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="section-tag">Capabilities</div>
  <h2 class="section-title">What I<br><span class="orange">Actually Do.</span></h2>
  <p class="section-sub">The honest breakdown. No buzzwords, no fluff. (Okay, maybe a little.)</p>

  <div class="s-grid">
    <div class="s-item"><div class="s-label"><span>Email Marketing</span><span class="s-pct">95%</span></div><div class="s-bar"><div class="s-fill" data-w="95"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Social Media Strategy</span><span class="s-pct">95%</span></div><div class="s-bar"><div class="s-fill" data-w="95"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Arabic Copywriting</span><span class="s-pct">100%</span></div><div class="s-bar"><div class="s-fill" data-w="100"></div></div></div>
    <div class="s-item"><div class="s-label"><span>English Copywriting</span><span class="s-pct">95%</span></div><div class="s-bar"><div class="s-fill" data-w="95"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Influencer Scripts</span><span class="s-pct">90%</span></div><div class="s-bar"><div class="s-fill" data-w="90"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Push Notifications</span><span class="s-pct">90%</span></div><div class="s-bar"><div class="s-fill" data-w="90"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Campaign Strategy</span><span class="s-pct">92%</span></div><div class="s-bar"><div class="s-fill" data-w="92"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Data and Analytics</span><span class="s-pct">85%</span></div><div class="s-bar"><div class="s-fill" data-w="85"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Saudi Market Expertise</span><span class="s-pct">98%</span></div><div class="s-bar"><div class="s-fill" data-w="98"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Team Leadership</span><span class="s-pct">88%</span></div><div class="s-bar"><div class="s-fill" data-w="88"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Journalism and Research</span><span class="s-pct">93%</span></div><div class="s-bar"><div class="s-fill" data-w="93"></div></div></div>
    <div class="s-item"><div class="s-label"><span>Translation and Editing</span><span class="s-pct">90%</span></div><div class="s-bar"><div class="s-fill" data-w="90"></div></div></div>
  </div>

  <div class="l-grid">
    <div class="l-card">
      <div class="l-flag">&#x1F1F8;&#x1F1E6;</div>
      <div class="l-name">Arabic</div>
      <div class="l-level">Native — Mother Tongue</div>
    </div>
    <div class="l-card">
      <div class="l-flag">&#x1F1EC;&#x1F1E7;</div>
      <div class="l-name">English</div>
      <div class="l-level">Professional — Full Fluency</div>
    </div>
  </div>
</section>

<!-- CTA -->
<section id="cta">
  <div class="cta-tag">Ready When You Are</div>
  <h2 class="cta-title">
    Let's Make<br>
    <span class="yellow">Something</span><br>
    Unforgettable.
  </h2>
  <p class="cta-sub">Got a campaign, a launch, a product, or just a vague idea that needs the right words? That's exactly where I come in.</p>

  <div class="cta-btns">
    <a id="emailBtn" class="btn-primary" style="font-size:0.95rem;padding:1rem 2.2rem;">Email Me</a>
    <a href="tel:+201007749955" class="btn-outline" style="font-size:0.95rem;padding:1rem 2.2rem;">Call Me</a>
  </div>

  <div class="cta-links">
    <span id="emailLink" class="cta-link">Asmaa.mea@gmail.com</span>
    <a href="tel:+201007749955" class="cta-link phone">+20 100 774 995</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div>2025 — Asmaa — Content and Digital Marketing</div>
  <div>Made with too much caffeine</div>
  <div>
    <span id="footerEmail">Asmaa.mea@gmail.com</span>
    &nbsp;·&nbsp;
    <a href="tel:+201007749955">+20 100 774 995</a>
  </div>
</footer>

<script>
  // Email links — assembled at runtime to avoid any proxy interference
  var e = 'Asmaa.mea' + '@' + 'gmail.com';
  var mailto = 'mailto:' + e;
  document.getElementById('emailBtn').href = mailto;
  document.getElementById('emailLink').onclick = function(){ window.location.href = mailto; };
  document.getElementById('footerEmail').onclick = function(){ window.location.href = mailto; };

  // Scroll reveal
  var obs = new IntersectionObserver(function(entries) {
    entries.forEach(function(entry, i) {
      if (entry.isIntersecting) {
        setTimeout(function() {
          entry.target.classList.add('show');
          var bar = entry.target.querySelector('.s-fill');
          if (bar) bar.style.width = bar.getAttribute('data-w') + '%';
        }, i * 80);
        obs.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.t-item, .w-card, .c-card, .s-item, .l-card').forEach(function(el) {
    obs.observe(el);
  });
</script>
</body>
</html>
