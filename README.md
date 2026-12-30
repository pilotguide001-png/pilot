<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PILOT — AI Automation Agency</title>
  <style>
    :root {
      --bg: #0a0a0a;
      --surface: #141414;
      --border: #262626;
      --text: #f5f5f5;
      --muted: #a3a3a3;
      --accent: #ffffff;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    a { color: inherit; text-decoration: none; }
    .container { max-width: 1000px; margin: 0 auto; padding: 0 24px; }

    /* Header */
    header {
      border-bottom: 1px solid var(--border);
      padding: 20px 0;
      position: sticky;
      top: 0;
      background: rgba(10, 10, 10, 0.92);
      backdrop-filter: blur(8px);
      z-index: 10;
    }
    .nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }
    .brand { display: flex; align-items: center; gap: 12px; }
    .brand-mark {
      width: 34px; height: 34px;
      border: 2px solid var(--accent);
      border-radius: 50%;
      display: grid; place-items: center;
      font-weight: 800; font-size: 16px;
    }
    .brand-name { font-weight: 800; letter-spacing: 3px; font-size: 18px; }
    .nav-links { display: flex; gap: 20px; font-size: 14px; color: var(--muted); }
    .nav-links a:hover { color: var(--text); }

    /* Hero */
    .hero { padding: 80px 0 64px; text-align: center; }
    .badge {
      display: inline-block;
      border: 1px solid var(--border);
      background: var(--surface);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 12px;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 20px;
    }
    .hero h1 {
      font-size: clamp(32px, 5vw, 52px);
      line-height: 1.15;
      margin-bottom: 16px;
      letter-spacing: -0.5px;
    }
    .tagline {
      font-size: 14px;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 24px;
    }
    .hero p {
      max-width: 680px;
      margin: 0 auto 32px;
      color: var(--muted);
      font-size: 17px;
    }
    .btn-group { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    .btn {
      display: inline-block;
      padding: 12px 24px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 15px;
      transition: opacity 0.2s;
    }
    .btn:hover { opacity: 0.85; }
    .btn-primary { background: var(--accent); color: #000; }
    .btn-outline { border: 1px solid var(--border); color: var(--text); background: var(--surface); }

    /* Sections */
    section { padding: 56px 0; border-top: 1px solid var(--border); }
    .section-title { font-size: 26px; margin-bottom: 8px; }
    .section-sub { color: var(--muted); margin-bottom: 32px; font-size: 15px; }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px;
    }
    .card h3 { font-size: 18px; margin-bottom: 10px; }
    .card p { color: var(--muted); font-size: 14px; margin-bottom: 12px; }
    .tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 12px; }
    .tag {
      font-size: 12px;
      padding: 4px 10px;
      border-radius: 6px;
      background: #1f1f1f;
      border: 1px solid var(--border);
      color: var(--text);
    }

    /* Steps */
    .step-num {
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 1px;
      color: var(--muted);
      margin-bottom: 6px;
    }

    /* Contact */
    .contact-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 36px;
      text-align: center;
    }
    .contact-links {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
      margin-top: 20px;
      font-size: 15px;
    }
    .contact-links a {
      padding: 10px 18px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--bg);
    }
    footer {
      border-top: 1px solid var(--border);
      padding: 24px 0;
      text-align: center;
      color: var(--muted);
      font-size: 13px;
    }
  </style>
</head>
<body>

  <header>
    <div class="container nav">
      <div class="brand">
        <div class="brand-mark">P</div>
        <span class="brand-name">PILOT</span>
      </div>
      <nav class="nav-links">
        <a href="#services">Services</a>
        <a href="#work">Demos</a>
        <a href="#process">Process</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <!-- Hero -->
    <section class="hero" style="border-top: none;">
      <div class="container">
        <span class="badge">AI Automation Agency · MCA-Engineered</span>
        <h1>Automate Repetitive Work.<br />Scale Without Extra Overhead.</h1>
        <div class="tagline">Chart Your Path</div>
        <p>
          PILOT builds reliable AI workflows and custom integrations—combining no-code speed
          (<strong>n8n, Make, Zapier</strong>) with MCA-grade backend engineering
          (<strong>Python, SQL, REST APIs</strong>) so your systems stay solid as you grow.
        </p>
        <div class="btn-group">
          <a class="btn btn-primary" href="https://wa.me/919994494886?text=Hi%20PILOT,%20I%27d%20like%20a%20free%20AI%20automation%20audit.">Chat on WhatsApp</a>
          <a class="btn btn-outline" href="mailto:Pilotguide001@gmail.com">Pilotguide001@gmail.com</a>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section id="services">
      <div class="container">
        <h2 class="section-title">Core Services</h2>
        <p class="section-sub">Practical automation systems tailored to how your business actually operates.</p>
        <div class="grid">
          <div class="card">
            <h3>Lead Capture &amp; Instant Follow-Up</h3>
            <p>Connect website forms, ads, and WhatsApp directly to your CRM with AI qualification and instant replies so no warm lead goes cold.</p>
          </div>
          <div class="card">
            <h3>AI Support &amp; Booking Assistants</h3>
            <p>24/7 assistants trained on your FAQs and services to answer inquiries, book appointments, and hand complex questions to your team.</p>
          </div>
          <div class="card">
            <h3>Operations &amp; Reporting Automation</h3>
            <p>Automated invoicing, inventory/dispatch alerts, spreadsheet syncing, and daily executive summary reports without copy-pasting.</p>
          </div>
          <div class="card">
            <h3>Custom API &amp; Database Integrations</h3>
            <p>When off-the-shelf connectors fall short, I build custom Python/SQL middleware with clean error handling and logging.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Demos -->
    <section id="work">
      <div class="container">
        <h2 class="section-title">Featured Demos &amp; Builds</h2>
        <p class="section-sub">Ready-to-deploy workflow blueprints and engineering showcases.</p>
        <div class="grid">
          <div class="card">
            <h3>Instant Lead-to-CRM Engine</h3>
            <p>Automatically captures, enriches, and scores incoming leads, sends a personalized reply in under 60 seconds, and alerts sales.</p>
            <div class="tags">
              <span class="tag">n8n</span>
              <span class="tag">LLM API</span>
              <span class="tag">WhatsApp</span>
              <span class="tag">CRM</span>
            </div>
          </div>
          <div class="card">
            <h3>Manufacturing &amp; Dispatch Pipeline</h3>
            <p>End-to-end storage, production, dispatch, and reporting system with automated low-stock alerts and daily management summaries.</p>
            <div class="tags">
              <span class="tag">Python</span>
              <span class="tag">MySQL</span>
              <span class="tag">REST API</span>
              <span class="tag">Make</span>
            </div>
          </div>
          <div class="card">
            <h3>24/7 Clinic &amp; Service Booking Bot</h3>
            <p>Answers pricing, timing, and location FAQs, checks live calendar slots, books appointments, and sends automated reminders.</p>
            <div class="tags">
              <span class="tag">n8n / Make</span>
              <span class="tag">AI Agent</span>
              <span class="tag">Calendar</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Process -->
    <section id="process">
      <div class="container">
        <h2 class="section-title">How We Work Together</h2>
        <p class="section-sub">Simple, transparent delivery from idea to live system.</p>
        <div class="grid">
          <div class="card">
            <div class="step-num">STEP 01</div>
            <h3>Free 15-Min Audit</h3>
            <p>We identify 1–2 repetitive bottlenecks costing your team the most time or missed leads.</p>
          </div>
          <div class="card">
            <div class="step-num">STEP 02</div>
            <h3>Blueprint &amp; Fixed Scope</h3>
            <p>You get a clear workflow diagram, timeline, and fixed build price before any work starts.</p>
          </div>
          <div class="card">
            <div class="step-num">STEP 03</div>
            <h3>Build, Test &amp; Handover</h3>
            <p>Clean build with error handling, tested on real data, and handed over with full ownership.</p>
          </div>
          <div class="card">
            <div class="step-num">STEP 04</div>
            <h3>Ongoing Support</h3>
            <p>Optional monthly monitoring, prompt tuning, and updates as your tools evolve.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <div class="container">
        <div class="contact-box">
          <h2 class="section-title">Ready to Chart Your Path?</h2>
          <p class="section-sub" style="margin-bottom: 12px;">
            Send me one repetitive task your team hates doing, and I’ll show you how we can automate it.
          </p>
          <div class="contact-links">
            <a href="mailto:Pilotguide001@gmail.com">📧 Pilotguide001@gmail.com</a>
            <a href="tel:+919994494886">📞 +91 99944 94886</a>
            <a href="https://wa.me/919994494886">💬 WhatsApp Now</a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      © 2026 PILOT — AI Automation Agency · Madurai, India · Chart Your Path
    </div>
  </footer>

</body>
</html>
