# cloud
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="Personal portfolio showcasing projects and skills. Hosted on AWS S3 + CloudFront." />
  <title>My Portfolio</title>
  <style>
    :root{
      --bg: #0f1724;
      --panel: #ffffff;
      --muted: #6b7280;
      --accent: #2563eb;
      --max-width: 1000px;
      --radius: 12px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      color:var(--panel);
      background: linear-gradient(180deg,#071029 0%, #0f1724 100%);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.6;
    }
    .container{ width:90%; max-width:var(--max-width); margin:0 auto; padding:3rem 0; }
    .site-header{ position:sticky; top:0; background: rgba(4,6,10,0.6); backdrop-filter: blur(6px); border-bottom:1px solid rgba(255,255,255,0.03); z-index:20; }
    .header-inner{ display:flex; align-items:center; justify-content:space-between; padding:0.75rem 0; }
    .brand{ color:var(--panel); text-decoration:none; font-weight:700; font-size:1.1rem; }
    .nav-toggle{ display:none; background:transparent; color:var(--panel); border:0; font-size:1.4rem; cursor:pointer; }
    .site-nav a{ color:var(--panel); text-decoration:none; margin-left:1.15rem; font-weight:600; opacity:0.9; }
    .site-nav a:hover{opacity:1;text-decoration:underline}
    .hero{ padding:5rem 0; background: radial-gradient(600px 300px at 10% 10%, rgba(37,99,235,0.08), transparent 10%), radial-gradient(500px 250px at 90% 90%, rgba(99,102,241,0.04), transparent 15%); }
    .hero-content{ text-align:left; max-width:720px; padding:2rem 0; }
    h1{ font-size:2rem; margin:0 0 0.5rem; line-height:1.05;}
    .lead{ color:var(--muted); margin:0 0 1.25rem;}
    .accent{ color:var(--accent); font-weight:700; }
    .btn{ display:inline-block; background:var(--accent); color:white; padding:0.6rem 1rem; border-radius:8px; text-decoration:none; font-weight:700; box-shadow: 0 6px 18px rgba(37,99,235,0.12);}
    .section{ padding:3rem 0; }
    .section.alt{ background: linear-gradient(180deg, rgba(255,255,255,0.02), transparent); border-top:1px solid rgba(255,255,255,0.02);}
    h2{ margin-top:0; color:var(--panel); font-size:1.25rem; }
    .card-grid{ display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:1rem; margin-top:1rem; }
    .card{ background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); padding:1rem; border-radius:var(--radius); box-shadow: 0 6px 20px rgba(2,6,23,0.6); }
    .card h3{ margin:0 0 0.5rem; }
    .card p{ margin:0 0 0.75rem; color:var(--muted); }
    .card-btn{ text-decoration:none; font-weight:700; color:var(--accent); }
    .skills{ list-style:none; padding:0; margin:0.5rem 0 0; display:flex; gap:0.75rem; flex-wrap:wrap;}
    .skills li{ padding:0.4rem 0.6rem; background:rgba(255,255,255,0.03); border-radius:8px; color:var(--panel); font-weight:600; font-size:0.95rem; }
    .contact-form{ max-width:560px; display:grid; gap:0.6rem; margin-top:1rem; }
    .contact-form input, .contact-form textarea{ width:100%; padding:0.6rem; border-radius:8px; border:1px solid rgba(255,255,255,0.06); background:rgba(255,255,255,0.02); color:var(--panel); font-size:0.95rem; }
    .contact-form label{ color:var(--muted); font-size:0.9rem; margin-bottom:0.2rem; }
    .small{ font-size:0.86rem; }
    .muted{ color:var(--muted); }
    .site-footer{ border-top:1px solid rgba(255,255,255,0.03); padding:1.2rem 0; }
    .footer-inner{ display:flex; gap:1rem; align-items:center; justify-content:space-between; color:var(--muted); }
    @media (max-width:800px){
      .site-nav{ position:fixed; top:64px; right:0; background:rgba(7,10,20,0.98); width:220px; height:calc(100% - 64px); transform:translateX(100%); transition:transform .22s ease; padding:1rem; display:flex; flex-direction:column; }
      .site-nav.open{ transform:translateX(0); }
      .site-nav a{ margin:0 0 0.8rem 0; font-size:1.05rem; }
      .nav-toggle{ display:inline-block; }
      .header-inner{ padding:0.6rem 0; }
      .hero{ padding:4rem 0; }
      .container{ padding:2rem 0; }
      .footer-inner{ flex-direction:column; align-items:flex-start; gap:0.4rem; }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="#home">Bhuvanesh</a>
      <button id="navToggle" aria-label="Toggle navigation" class="nav-toggle">☰</button>
      <nav id="siteNav" class="site-nav" aria-label="Main navigation">
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="container hero-content">
        <h1>Hi, I’m <span class="accent">Bhuvanesh</span></h1>
        <p class="lead">I build simple, fast, and accessible web projects. Currently working on cloud-hosted static sites and small web apps.</p>
        <a class="btn" href="#projects">See my work</a>
      </div>
    </section>

    <section id="about" class="section">
      <div class="container">
        <h2>About</h2>
        <p>I am a student/engineer interested in cloud computing, front-end development, and automation projects. This portfolio demonstrates a static site hosted on AWS S3 with CloudFront for CDN and ACM for HTTPS.</p>
      </div>
    </section>

    <section id="projects" class="section alt">
      <div class="container">
        <h2>Projects</h2>
        <div class="card-grid">
          <article class="card">
            <h3>Portfolio Hosting</h3>
            <p>Static portfolio deployed to AWS S3; CDN via CloudFront; HTTPS via ACM. Source: HTML/CSS with deployment script.</p>
            <p class="muted">Technologies: HTML, CSS, AWS S3, CloudFront</p>
          </article>
          <article class="card">
            <h3>Serverless To-Do</h3>
            <p>A demo app using API Gateway + Lambda + DynamoDB for tasks.</p>
            <p class="muted">Technologies: AWS Lambda, DynamoDB</p>
          </article>
          <article class="card">
            <h3>File Storage Demo</h3>
            <p>Simple upload/download to S3 with pre-signed URLs and a Lambda backend.</p>
            <p class="muted">Technologies: S3, IAM, Lambda</p>
          </article>
        </div>
      </div>
    </section>

    <section id="skills" class="section">
      <div class="container">
        <h2>Skills</h2>
        <ul class="skills">
          <li>HTML / CSS / JS</li>
          <li>AWS: S3 • CloudFront • ACM</li>
          <li>CLI / Deployment automation</li>
          <li>Responsive UI</li>
        </ul>
      </div>
    </section>

    <section id="contact" class="section alt">
      <div class="container">
        <h2>Contact</h2>
        <form class="contact-form" action="#" onsubmit="alert('This is a static demo. Replace with Formspree or API.'); return false;">
          <label for="name">Name</label>
          <input id="name" name="name" type="text" required>
          <label for="email">Email</label>
          <input id="email" name="email" type="email" required>
          <label for="message">Message</label>
          <textarea id="message" name="message" rows="4" required></textarea>
          <button class="btn" type="submit">Send</button>
        </form>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>© <span id="year"></span> Bhuvanesh — Hosted on AWS S3 + CloudFront</p>
      <p class="muted small">Built with minimal, accessible HTML & CSS.</p>
    </div>
  </footer>

  <script>
    (function () {
      const nav = document.getElementById('siteNav');
      const toggle = document.getElementById('navToggle');
      toggle.addEventListener('click', () => nav.classList.toggle('open'));
      Array.from(nav.querySelectorAll('a')).forEach(a => a.addEventListener('click', () => nav.classList.remove('open')));
