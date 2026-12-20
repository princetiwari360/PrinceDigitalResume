
<!-- <!DOCTYPE html> -->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Prince Tiwari | Full Stack Web Developer</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

  <style>
    :root {
      --navy: #10243a;
      --blue: #2563eb;
      --blue-dark: #1d4ed8;
      --ink: #1e293b;
      --muted: #64748b;
      --line: #e2e8f0;
      --surface: #f8fafc;
      --white: #ffffff;
      --accent: #38bdf8;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #edf2f8;
      color: var(--ink);
      font-family: "DM Sans", sans-serif;
      line-height: 1.65;
      padding: 34px 18px;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .resume {
      width: min(100%, 980px);
      margin: auto;
      background: white;
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 24px 70px rgba(15, 35, 60, .13);
    }

    .hero {
      padding: 54px 64px 42px;
      color: white;
      background: linear-gradient(120deg, #10243a, #173b61, #1d4ed8);
    }

    .eyebrow {
      color: #bfdbfe;
      font-size: .76rem;
      font-weight: 700;
      letter-spacing: .17em;
      text-transform: uppercase;
      margin-bottom: 12px;
    }

    h1 {
      font-family: "Manrope", sans-serif;
      font-size: clamp(2.5rem, 6vw, 4rem);
      font-weight: 800;
      letter-spacing: -.045em;
      line-height: 1.12;
    }

    .role {
      margin-top: 12px;
      color: #dbeafe;
      font-size: 1.12rem;
    }

    .contact-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 12px 24px;
      margin-top: 29px;
    }

    .contact-link {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      color: #eff6ff;
      font-size: .88rem;
      overflow-wrap: anywhere;
    }

    .contact-link i {
      width: 15px;
      color: #7dd3fc;
    }

    .quick-links {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 19px;
    }

    .quick-links a {
      padding: 7px 12px;
      border: 1px solid rgba(255,255,255,.24);
      border-radius: 7px;
      color: #eff6ff;
      font-size: .8rem;
    }

    .content {
      padding: 43px 64px 48px;
    }

    .section {
      margin-bottom: 37px;
    }

    .section-heading {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 19px;
      color: var(--navy);
      font-family: "Manrope", sans-serif;
      font-size: 1.08rem;
      font-weight: 800;
      letter-spacing: .075em;
      text-transform: uppercase;
    }

    .section-heading::after {
      content: "";
      height: 1px;
      flex: 1;
      background: var(--line);
    }

    .heading-icon {
      display: grid;
      width: 34px;
      height: 34px;
      flex: 0 0 34px;
      place-items: center;
      border-radius: 9px;
      background: #eff6ff;
      color: var(--blue);
    }

    .summary {
      color: #475569;
      font-size: .98rem;
      line-height: 1.85;
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 13px;
    }

    .skill-group {
      padding: 17px 18px;
      border: 1px solid var(--line);
      border-radius: 11px;
      background: var(--surface);
    }

    .skill-group h3 {
      margin-bottom: 11px;
      color: var(--navy);
      font-size: .9rem;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
    }

    .tag {
      padding: 5px 10px;
      border: 1px solid #dbeafe;
      border-radius: 6px;
      background: white;
      color: #334155;
      font-size: .78rem;
    }

    .entry {
      position: relative;
      padding-left: 19px;
      border-left: 2px solid #dbeafe;
    }

    .entry + .entry {
      margin-top: 23px;
    }

    .entry::before {
      content: "";
      position: absolute;
      top: 5px;
      left: -6px;
      width: 10px;
      height: 10px;
      border: 2px solid white;
      border-radius: 50%;
      background: var(--blue);
    }

    .entry-top {
      display: flex;
      justify-content: space-between;
      gap: 15px;
    }

    .entry-title {
      color: var(--navy);
      font-family: "Manrope", sans-serif;
      font-size: 1rem;
      font-weight: 800;
    }

    .entry-subtitle {
      margin-top: 3px;
      color: var(--blue-dark);
      font-size: .88rem;
      font-weight: 600;
    }

    .date {
      padding: 5px 9px;
      border-radius: 6px;
      background: #eff6ff;
      color: #1d4ed8;
      font-size: .75rem;
      font-weight: 700;
      white-space: nowrap;
    }

    .details {
      margin: 11px 0 0;
      padding-left: 18px;
      color: #526174;
      font-size: .88rem;
    }

    .details li {
      margin: 5px 0;
      padding-left: 3px;
    }

    .tech-line {
      margin-top: 11px;
      color: var(--muted);
      font-size: .8rem;
    }

    .tech-line strong {
      color: #334155;
    }

    .education-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 13px;
    }

    .education-card {
      padding: 16px 17px;
      border: 1px solid var(--line);
      border-radius: 10px;
      background: var(--surface);
    }

    .education-card h3 {
      color: var(--navy);
      font-size: .9rem;
      font-weight: 800;
    }

    .education-card p {
      margin-top: 5px;
      color: var(--muted);
      font-size: .84rem;
    }

    .education-card .edu-date {
      color: var(--blue-dark);
      font-weight: 700;
    }

    .footer {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      padding: 17px 64px;
      border-top: 1px solid var(--line);
      color: #94a3b8;
      font-size: .75rem;
    }

    @media (max-width: 700px) {
      body {
        padding: 12px;
      }

      .hero {
        padding: 38px 25px 31px;
      }

      .content {
        padding: 31px 25px 36px;
      }

      .contact-grid {
        display: grid;
        gap: 11px;
      }

      .skills-grid,
      .education-grid {
        grid-template-columns: 1fr;
      }

      .entry-top {
        display: block;
      }

      .date {
        display: inline-block;
        margin-top: 8px;
      }

      .footer {
        padding: 16px 25px;
      }
    }

    @media print {
      @page {
        size: A4;
        margin: 10mm;
      }

      body {
        padding: 0;
        background: white;
      }

      .resume {
        width: 100%;
        border-radius: 0;
        box-shadow: none;
      }

      .hero {
        padding: 30px 38px 25px;
        print-color-adjust: exact;
        -webkit-print-color-adjust: exact;
      }

      .content {
        padding: 27px 38px 30px;
      }

      .section {
        margin-bottom: 24px;
        break-inside: avoid;
      }

      .footer {
        padding: 12px 38px;
      }
    }
  </style>
</head>

<body>

  <main class="resume">

    <header class="hero">
      <div class="eyebrow">Resume</div>

      <h1>Prince Tiwari</h1>

      <p class="role">
        Full Stack Web Developer | React.js &amp; Node.js
      </p>

      <div class="contact-grid">
        <a class="contact-link" href="tel:+916203811578">
          <i class="fa-solid fa-phone"></i>
          +91 6203811578
        </a>

        <a class="contact-link" href="mailto:tiwariprince340@gmail.com">
          <i class="fa-solid fa-envelope"></i>
          tiwariprince340@gmail.com
        </a>

        <span class="contact-link">
          <i class="fa-solid fa-location-dot"></i>
          Noida, Uttar Pradesh, India
        </span>
      </div>

      <nav class="quick-links">
        <a href="https://princetiwari.in" target="_blank">
          <i class="fa-solid fa-globe"></i> Portfolio
        </a>

        <a href="https://github.com/princetiwari360" target="_blank">
          <i class="fa-brands fa-github"></i> GitHub
        </a>

        <a href="https://linkedin.com/in/princetiwariprincetiwari" target="_blank">
          <i class="fa-brands fa-linkedin"></i> LinkedIn
        </a>
      </nav>
    </header>

    <div class="content">

      <section class="section">
        <h2 class="section-heading">
          <span class="heading-icon"><i class="fa-solid fa-user"></i></span>
          Professional Summary
        </h2>

        <p class="summary">
          MCA graduate with a strong foundation in full-stack web development
          using the MERN stack. Hands-on experience building responsive web
          applications through a six-month Web Developer internship and
          practical projects. Skilled in React.js, Node.js, Express.js,
          REST APIs and MySQL, with knowledge of Object-Oriented Programming,
          Data Structures and Algorithms. Interested in building reliable,
          maintainable and user-friendly web applications.
        </p>
      </section>

      <section class="section">
        <h2 class="section-heading">
          <span class="heading-icon"><i class="fa-solid fa-code"></i></span>
          Technical Skills
        </h2>

        <div class="skills-grid">

          <div class="skill-group">
            <h3>Frontend Development</h3>
            <div class="tags">
              <span class="tag">HTML5</span>
              <span class="tag">CSS3</span>
              <span class="tag">JavaScript</span>
              <span class="tag">React.js</span>
              <span class="tag">React Router</span>
              <span class="tag">React Hooks</span>
              <span class="tag">Bootstrap</span>
              <span class="tag">Responsive Design</span>
            </div>
          </div>

          <div class="skill-group">
            <h3>Backend Development</h3>
            <div class="tags">
              <span class="tag">Node.js</span>
              <span class="tag">Express.js</span>
              <span class="tag">REST APIs</span>
            </div>
          </div>

          <div class="skill-group">
            <h3>Database</h3>
            <div class="tags">
              <span class="tag">MySQL</span>
              <span class="tag">SQL</span>
              <span class="tag">Database Design</span>
            </div>
          </div>

          <div class="skill-group">
            <h3>Tools &amp; Core Concepts</h3>
            <div class="tags">
              <span class="tag">Git</span>
              <span class="tag">GitHub</span>
              <span class="tag">VS Code</span>
              <span class="tag">OOP</span>
              <span class="tag">Data Structures</span>
              <span class="tag">Algorithms</span>
              <span class="tag">SDLC</span>
            </div>
          </div>

        </div>
      </section>

      <section class="section">
        <h2 class="section-heading">
          <span class="heading-icon"><i class="fa-solid fa-briefcase"></i></span>
          Experience
        </h2>

        <article class="entry">
          <div class="entry-top">
            <div>
              <h3 class="entry-title">Web Developer Intern</h3>
              <p class="entry-subtitle">
                Ishanix Custom Software and AI Solutions
              </p>
            </div>

            <span class="date">Dec 2025 – May 2026</span>
          </div>

          <ul class="details">
            <li>
              Developed responsive web application interfaces using React.js
              and reusable components.
            </li>
            <li>
              Managed application state to keep components organized
              and maintainable.
            </li>
            <li>
              Integrated frontend screens with backend REST APIs to display
              and update data dynamically.
            </li>
            <li>
              Used Git and GitHub for version control and team collaboration.
            </li>
          </ul>
        </article>
      </section>

      <section class="section">
        <h2 class="section-heading">
          <span class="heading-icon"><i class="fa-solid fa-laptop-code"></i></span>
          Projects
        </h2>

        <article class="entry">
          <h3 class="entry-title">E-Commerce Platform</h3>

          <ul class="details">
            <li>
              Built a responsive e-commerce website with product filtering,
              sorting, shopping cart and wishlist functionality using React Hooks.
            </li>
            <li>
              Created dynamic product pages with an image gallery,
              size selection and add-to-cart functionality.
            </li>
            <li>
              Improved page loading performance using code splitting and lazy loading.
            </li>
          </ul>

          <p class="tech-line">
            <strong>Technologies:</strong>
            HTML, CSS, JavaScript, React.js, Node.js, SQL
          </p>
        </article>

        <article class="entry">
          <h3 class="entry-title">
            ELIXIR – Premium Mineral Water Store
          </h3>

          <ul class="details">
            <li>
              Developed a modern, responsive e-commerce website for a mineral water brand.
            </li>
            <li>
              Implemented a product catalog, search, category navigation
              and page routing using React Router.
            </li>
            <li>
              Built reusable React components and managed application state
              for a smooth user experience.
            </li>
          </ul>

          <p class="tech-line">
            <strong>Technologies:</strong>
            React.js, JavaScript, Bootstrap
          </p>
        </article>

        <article class="entry">
          <h3 class="entry-title">
            Full Stack Master – Learning Platform
          </h3>

          <ul class="details">
            <li>
              Built a learning platform featuring tutorials on HTML, CSS,
              JavaScript, React and Node.js.
            </li>
            <li>
              Integrated video-based learning content with interactive code examples.
            </li>
            <li>
              Implemented course navigation, progress tracking and bookmarking features.
            </li>
          </ul>

          <p class="tech-line">
            <strong>Technologies:</strong>
            HTML, CSS, JavaScript, React.js, Node.js
          </p>
        </article>
      </section>

      <section class="section">
        <h2 class="section-heading">
          <span class="heading-icon"><i class="fa-solid fa-graduation-cap"></i></span>
          Education
        </h2>

        <div class="education-grid">

          <article class="education-card">
            <h3>Master of Computer Applications (MCA)</h3>
            <p>Galgotias University, Greater Noida</p>
            <p class="edu-date">Jul 2024 – Jul 2026</p>
          </article>

          <article class="education-card">
            <h3>Bachelor of Computer Applications (BCA)</h3>
            <p>Sunder Deep Group of Institutions, Ghaziabad</p>
            <p class="edu-date">Jan 2021 – Feb 2024</p>
          </article>

          <article class="education-card">
            <h3>High School</h3>
            <p>High School, Jamunaha</p>
            <p class="edu-date">Completed</p>
          </article>

        </div>
      </section>

    </div>

    <footer class="footer">
      <span>Prince Tiwari · Full Stack Web Developer</span>
      <span>princetiwari.in</span>
    </footer>

  </main>

</body>
</html>
