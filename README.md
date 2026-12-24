<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Deepika Binginapalli · Technical Support Portfolio</title>
  <!-- Font Awesome 6 (free) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: #f5f9fe;
      color: #1e2b3a;
      line-height: 1.5;
      padding: 2rem 1.5rem;
    }

    /* smooth scroll + container */
    html {
      scroll-behavior: smooth;
    }

    .portfolio-container {
      max-width: 1300px;
      margin: 0 auto;
    }

    /* ---------- CARD STYLE ---------- */
    .card {
      background: #ffffff;
      border-radius: 28px;
      box-shadow: 0 12px 30px rgba(0, 20, 50, 0.06);
      padding: 1.8rem 2rem;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .card:hover {
      box-shadow: 0 20px 35px rgba(0, 30, 70, 0.08);
    }

    /* ---------- HEADER / HERO ---------- */
    .hero {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 2rem;
      background: linear-gradient(135deg, #0b1f33 0%, #132e48 100%);
      border-radius: 32px;
      padding: 2.2rem 2.5rem;
      color: white;
      box-shadow: 0 25px 35px -8px rgba(2, 20, 40, 0.35);
    }

    .hero-left h1 {
      font-size: 2.9rem;
      font-weight: 700;
      letter-spacing: -0.5px;
      line-height: 1.2;
      margin-bottom: 0.5rem;
    }

    .hero-left .title-badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.15);
      backdrop-filter: blur(4px);
      padding: 0.4rem 1.2rem;
      border-radius: 40px;
      font-size: 0.9rem;
      font-weight: 500;
      letter-spacing: 0.3px;
      margin-bottom: 1.2rem;
      border: 1px solid rgba(255, 255, 255, 0.2);
    }

    .hero-left .title-badge i {
      margin-right: 8px;
      color: #81c4ff;
    }

    .hero-contact {
      display: flex;
      flex-wrap: wrap;
      gap: 1.5rem;
      margin-top: 1.2rem;
      font-size: 0.95rem;
    }

    .hero-contact a {
      color: #b8d9ff;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: color 0.2s;
    }

    .hero-contact a:hover {
      color: white;
    }

    .hero-contact i {
      width: 1.2rem;
      color: #6db3f2;
    }

    .hero-right {
      text-align: right;
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }

    .hero-right .live-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
      justify-content: flex-end;
    }

    .live-btn {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.2);
      padding: 0.5rem 1rem;
      border-radius: 40px;
      color: white;
      font-size: 0.85rem;
      font-weight: 500;
      text-decoration: none;
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .live-btn i {
      font-size: 0.8rem;
    }

    .live-btn:hover {
      background: rgba(255, 255, 255, 0.25);
      border-color: rgba(255, 255, 255, 0.5);
    }

    /* ---------- GRID LAYOUT ---------- */
    .grid-main {
      display: grid;
      grid-template-columns: 1fr 1.8fr;
      gap: 1.8rem;
    }

    .grid-left {
      display: flex;
      flex-direction: column;
      gap: 1.8rem;
    }

    .grid-right {
      display: flex;
      flex-direction: column;
      gap: 1.8rem;
    }

    /* ---------- SECTION HEADINGS ---------- */
    .section-title {
      font-size: 1.2rem;
      font-weight: 600;
      letter-spacing: 0.3px;
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 1.3rem;
      color: #0b2b4a;
      border-bottom: 2px solid #e7eef6;
      padding-bottom: 0.7rem;
    }

    .section-title i {
      color: #1f6390;
      font-size: 1.3rem;
      width: 2rem;
    }

    /* ---------- SKILLS TAG CLOUD ---------- */
    .skills-cloud {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem 0.6rem;
      margin-top: 0.5rem;
    }

    .skill-tag {
      background: #edf4fd;
      color: #12385c;
      padding: 0.4rem 1.2rem;
      border-radius: 40px;
      font-size: 0.85rem;
      font-weight: 500;
      border: 1px solid #cfdff2;
      transition: all 0.15s;
    }

    .skill-tag:hover {
      background: #1e5b8e;
      color: white;
      border-color: #1e5b8e;
    }

    /* ---------- EXPERIENCE / PROJECTS ---------- */
    .exp-item {
      margin-bottom: 2rem;
    }

    .exp-item:last-child {
      margin-bottom: 0;
    }

    .exp-header {
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      justify-content: space-between;
      margin-bottom: 0.5rem;
    }

    .exp-header h3 {
      font-size: 1.15rem;
      font-weight: 600;
      color: #0d2d47;
    }

    .exp-header .exp-company {
      font-weight: 500;
      color: #1e6390;
      font-size: 0.95rem;
      background: #e6f0fc;
      padding: 0.15rem 0.8rem;
      border-radius: 30px;
    }

    .exp-date {
      font-size: 0.85rem;
      color: #557a9c;
      font-weight: 400;
      margin-bottom: 0.5rem;
    }

    .exp-desc {
      list-style-type: none;
      margin-top: 0.6rem;
    }

    .exp-desc li {
      position: relative;
      padding-left: 1.5rem;
      font-size: 0.94rem;
      margin-bottom: 0.6rem;
      color: #253d52;
    }

    .exp-desc li::before {
      content: "▹";
      position: absolute;
      left: 0;
      color: #1f6eb0;
      font-weight: 700;
    }

    .project-links {
      margin-top: 0.5rem;
      display: flex;
      gap: 1.2rem;
      flex-wrap: wrap;
    }

    .project-links a {
      color: #1b6bb0;
      font-size: 0.85rem;
      text-decoration: none;
      font-weight: 500;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      border-bottom: 1px dashed #a0c2e0;
    }

    .project-links a:hover {
      color: #0a3b5e;
      border-bottom-style: solid;
    }

    /* ---------- INTERNSHIP / EDUCATION ---------- */
    .timeline-item {
      display: flex;
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    .timeline-icon {
      width: 2.2rem;
      height: 2.2rem;
      background: #e2efff;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #1a5f91;
      font-size: 1rem;
      flex-shrink: 0;
    }

    .timeline-content h4 {
      font-weight: 600;
      font-size: 1rem;
      color: #0f314b;
    }

    .timeline-content .meta {
      font-size: 0.85rem;
      color: #507595;
      margin-bottom: 0.3rem;
    }

    .timeline-content p, .timeline-content ul {
      font-size: 0.9rem;
      color: #2d465b;
    }

    .timeline-content ul {
      padding-left: 1.2rem;
      margin-top: 0.4rem;
    }

    /* ---------- CERTIFICATIONS ---------- */
    .cert-list {
      display: flex;
      flex-direction: column;
      gap: 0.9rem;
    }

    .cert-item {
      display: flex;
      align-items: center;
      gap: 0.8rem;
      background: #f6faff;
      padding: 0.8rem 1.2rem;
      border-radius: 18px;
      border: 1px solid #deecfa;
      font-size: 0.92rem;
      font-weight: 500;
      color: #143b59;
    }

    .cert-item i {
      color: #1f6eb0;
      font-size: 1.2rem;
      width: 1.6rem;
    }

    /* ---------- RESPONSIVE ---------- */
    @media (max-width: 900px) {
      .grid-main {
        grid-template-columns: 1fr;
      }
      .hero {
        flex-direction: column;
        align-items: flex-start;
        gap: 1.5rem;
      }
      .hero-right {
        text-align: left;
        width: 100%;
      }
      .hero-right .live-links {
        justify-content: flex-start;
      }
    }

    @media (max-width: 550px) {
      body { padding: 1rem; }
      .hero { padding: 1.8rem; }
      .hero-left h1 { font-size: 2.2rem; }
      .card { padding: 1.5rem; }
      .exp-header { flex-direction: column; align-items: flex-start; gap: 0.3rem; }
    }

    /* subtle badge for "available" etc. */
    .available-badge {
      background: #1b8f5e;
      color: white;
      font-size: 0.7rem;
      font-weight: 600;
      padding: 0.25rem 0.9rem;
      border-radius: 40px;
      letter-spacing: 0.3px;
      display: inline-block;
      margin-left: 0.8rem;
      vertical-align: middle;
    }

    i.fa, i.fas, i.far, i.fab {
      line-height: 1;
    }

    .footer-note {
      margin-top: 2.5rem;
      text-align: center;
      font-size: 0.8rem;
      color: #768ea3;
      border-top: 1px solid #d9e5f0;
      padding-top: 1.5rem;
    }
  </style>
</head>
<body>
<div class="portfolio-container">

  <!-- HERO SECTION -->
  <div class="hero">
    <div class="hero-left">
      <div class="title-badge">
        <i class="fas fa-briefcase"></i> Technical Support Engineer · L1/L2
      </div>
      <h1>Binginapalli Deepika</h1>
      <div class="hero-contact">
        <a href="mailto:deepikabinginapalli931@gmail.com"><i class="fas fa-envelope"></i> deepikabinginapalli931@gmail.com</a>
        <a href="tel:+917207090693"><i class="fas fa-phone-alt"></i> +91 7207090693</a>
        <a href="https://github.com/BinginapalliDeepika" target="_blank"><i class="fab fa-github"></i> GitHub Portfolio</a>
      </div>
    </div>
    <div class="hero-right">
      <div class="live-links">
        <a href="https://salesuitone.onrender.com" target="_blank" class="live-btn"><i class="fas fa-external-link-alt"></i> Sale Suit</a>
        <a href="https://call-fuel.onrender.com" target="_blank" class="live-btn"><i class="fas fa-external-link-alt"></i> Call Fuel</a>
      </div>
      <div style="font-size:0.85rem; opacity:0.8; margin-top:0.5rem;">
        <i class="fas fa-check-circle" style="color:#7fd1a0;"></i> Available for opportunities
      </div>
    </div>
  </div>

  <!-- TWO COLUMN GRID -->
  <div class="grid-main">
    <!-- LEFT COLUMN: skills + certs + education -->
    <div class="grid-left">
      <!-- Technical Skills card -->
      <div class="card">
        <div class="section-title">
          <i class="fas fa-code"></i> Technical Skills
        </div>
        <div class="skills-cloud">
          <span class="skill-tag">Linux</span>
          <span class="skill-tag">Git</span>
          <span class="skill-tag">GitHub</span>
          <span class="skill-tag">Jenkins</span>
          <span class="skill-tag">SQL</span>
          <span class="skill-tag">Generative AI</span>
          <span class="skill-tag">HTML</span>
          <span class="skill-tag">CSS</span>
          <span class="skill-tag">Java</span>
          <span class="skill-tag">JavaScript</span>
          <span class="skill-tag">Spring Boot</span>
          <span class="skill-tag">Android Studio</span>
          <span class="skill-tag">Vibe Coding (AI)</span>
        </div>
      </div>

      <!-- Certifications card -->
      <div class="card">
        <div class="section-title">
          <i class="fas fa-certificate"></i> Certifications
        </div>
        <div class="cert-list">
          <div class="cert-item"><i class="fas fa-chart-line"></i> Deloitte Australia – Data Analytics (Forage)</div>
          <div class="cert-item"><i class="fas fa-shield-alt"></i> Cyber Security Virtual Internship</div>
          <div class="cert-item"><i class="fas fa-cloud"></i> Cloud & Generative AI Virtual Internship</div>
        </div>
      </div>

      <!-- Education card -->
      <div class="card">
        <div class="section-title">
          <i class="fas fa-graduation-cap"></i> Education
        </div>
        <div class="timeline-item">
          <div class="timeline-icon"><i class="fas fa-university"></i></div>
          <div class="timeline-content">
            <h4>B.Tech in Computer Science & Engineering</h4>
            <div class="meta">QIS College of Engineering and Technology, Ongole · 2021 – 2025</div>
          </div>
        </div>
        <div class="timeline-item">
          <div class="timeline-icon"><i class="fas fa-book-open"></i></div>
          <div class="timeline-content">
            <h4>Intermediate (MPC)</h4>
            <div class="meta">Narayana Junior College, Nellore · 2019 – 2021</div>
          </div>
        </div>
        <div class="timeline-item">
          <div class="timeline-icon"><i class="fas fa-school"></i></div>
          <div class="timeline-content">
            <h4>SSC</h4>
            <div class="meta">Sri Chaitanya School, Singarayakonda · 2018 – 2019</div>
          </div>
        </div>
      </div>
    </div>

    <!-- RIGHT COLUMN: summary + work + projects + internship -->
    <div class="grid-right">
      <!-- Professional Summary card -->
      <div class="card">
        <div class="section-title">
          <i class="fas fa-user-tie"></i> Professional Summary
        </div>
        <p style="font-size:0.96rem; color:#1f3a50; line-height:1.6;">
          Computer Science and Engineering graduate with hands-on experience in application and technical support, 
          including remote client system integration, configuration of Java-based tools, SQL queries, and customer onboarding. 
          Working knowledge of Linux, Git, GitHub and Jenkins, with project experience in machine learning and NLP. 
          Seeking a Technical Support / Application Support role (L1/L2).
        </p>
      </div>

      <!-- Work Experience + Projects card -->
      <div class="card">
        <div class="section-title">
          <i class="fas fa-briefcase"></i> Experience & Projects
        </div>

        <!-- Technical Support Engineer - ZennX -->
        <div class="exp-item">
          <div class="exp-header">
            <h3>Technical Support Engineer</h3>
            <span class="exp-company">ZennX</span>
          </div>
          <div class="exp-date"><i class="far fa-calendar-alt"></i> Application & Technical Support</div>
          <ul class="exp-desc">
            <li>Provided application and technical support to customers, integrating client systems remotely using AnyDesk.</li>
            <li>Configured predefined Java tools on customer systems and used basic SQL queries to sync data to the ZennX cloud server.</li>
            <li>Performed back-end admin settings to set up products, parties, outstanding balances and invoices.</li>
            <li>Explained product features to customers, including product and party setup, invoicing, outstanding balance tracking and cloud data sync, and guided them through onboarding and day-to-day usage.</li>
            <li>Managed customer requests, complaints and support tickets to timely resolution; escalated complex issues to internal teams.</li>
            <li>Collaborated with colleagues to understand requirements and resolve issues.</li>
          </ul>
        </div>

        <!-- Sale Suit project (AI coding) -->
        <div class="exp-item">
          <div class="exp-header">
            <h3>Sale Suit</h3>
            <span class="exp-company">AI Coding Project</span>
          </div>
          <div class="project-links">
            <a href="https://salesuitone.onrender.com" target="_blank"><i class="fas fa-link"></i> salesuitone.onrender.com</a>
          </div>
          <ul class="exp-desc" style="margin-top:0.8rem;">
            <li>Built the Sale Suit sales application using AI coding (vibe coding) and deployed it live on the web.</li>
          </ul>
        </div>

        <!-- Call Fuel project (AI coding) -->
        <div class="exp-item">
          <div class="exp-header">
            <h3>Call Fuel</h3>
            <span class="exp-company">AI Coding Project</span>
          </div>
          <div class="project-links">
            <a href="https://call-fuel.onrender.com" target="_blank"><i class="fas fa-link"></i> call-fuel.onrender.com</a>
          </div>
          <ul class="exp-desc" style="margin-top:0.8rem;">
            <li>Built the Call Fuel web application using AI coding (vibe coding) and deployed it live on the web.</li>
          </ul>
        </div>

        <!-- B.Tech Project (Fraud detection) -->
        <div class="exp-item">
          <div class="exp-header">
            <h3>Fraudulent Job Posting Detection System</h3>
            <span class="exp-company">B.Tech Project</span>
          </div>
          <div class="exp-date"><i class="far fa-calendar-alt"></i> August 2024</div>
          <ul class="exp-desc">
            <li>Built a machine-learning classification system to identify fraudulent job postings using textual and numerical features.</li>
            <li>Explored Decision Tree, Random Forest and deep-learning approaches; applied feature engineering and NLP.</li>
            <li><strong>Technologies:</strong> Python, Scikit-learn, NLP, Machine Learning</li>
          </ul>
        </div>
      </div>

      <!-- Internship card -->
      <div class="card">
        <div class="section-title">
          <i class="fas fa-laptop-code"></i> Internship
        </div>
        <div class="timeline-item" style="margin-bottom:0;">
          <div class="timeline-icon"><i class="fas fa-android"></i></div>
          <div class="timeline-content">
            <h4>Android Developer Virtual Internship</h4>
            <div class="meta">December 2025 – February 2026</div>
            <ul style="padding-left:1.2rem; margin-top:0.5rem; color:#2d465b; font-size:0.9rem;">
              <li>Developed Android applications using Java/Kotlin and Android Studio; worked with Activities, Intents and Material Design.</li>
              <li>Practised API integration and data storage using SQLite/Firebase, Android lifecycle concepts, UI/UX and debugging.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- subtle footer -->
  <div class="footer-note">
    <i class="fas fa-code-branch"></i> Binginapalli Deepika · Technical Support Portfolio · Live projects on Render
  </div>
</div>
</body>
</html>
