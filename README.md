<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prince Tiwari - Digital Resume</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #0d47a1;
            --secondary: #1976d2;
            --accent: #ff6f00;
            --light: #f5f5f5;
            --dark: #212121;
            --gray: #757575;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f0f4f8;
            color: #333;
            line-height: 1.6;
            padding: 20px;
        }

        .resume-container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            border-radius: 10px;
            overflow: hidden;
            position: relative;
        }

        .header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 40px;
            text-align: center;
            position: relative;
        }

        .name {
            font-size: 2.8rem;
            font-weight: 700;
            margin-bottom: 10px;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .title {
            font-size: 1.4rem;
            font-weight: 400;
            opacity: 0.9;
            margin-bottom: 25px;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 20px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1rem;
        }

        .contact-item a {
            color: white;
            text-decoration: none;
            transition: opacity 0.2s;
        }

        .contact-item a:hover {
            opacity: 0.85;
            text-decoration: underline;
        }

        .contact-icon {
            background: rgba(255, 255, 255, 0.2);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .resume-body {
            padding: 40px;
        }

        .section {
            margin-bottom: 35px;
        }

        .section-title {
            font-size: 1.7rem;
            color: var(--primary);
            margin-bottom: 20px;
            padding-bottom: 8px;
            border-bottom: 3px solid var(--accent);
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -3px;
            left: 0;
            width: 60px;
            height: 3px;
            background: var(--secondary);
        }

        .section-content {
            padding-left: 10px;
        }

        .career-objective {
            font-size: 1.05rem;
            line-height: 1.8;
            color: var(--dark);
        }

        .skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 20px;
            margin-top: 10px;
        }

        .skill-category {
            background: var(--light);
            padding: 18px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.05);
        }

        .skill-category h3 {
            color: var(--secondary);
            margin-bottom: 12px;
            font-size: 1.15rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .skill-list {
            list-style: none;
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .skill-item {
            background: white;
            padding: 6px 13px;
            border-radius: 20px;
            font-size: 0.9rem;
            border: 1px solid #e0e0e0;
            transition: all 0.3s ease;
        }

        .skill-item:hover {
            background: var(--secondary);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 4px 10px rgba(25, 118, 210, 0.25);
        }

        .experience-card {
            background: var(--light);
            padding: 22px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.05);
            border-left: 4px solid var(--accent);
        }

        .experience-header {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 5px;
        }

        .experience-role {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--dark);
        }

        .experience-date {
            font-size: 0.95rem;
            font-weight: 600;
            color: var(--gray);
        }

        .experience-company {
            font-size: 1.05rem;
            font-weight: 600;
            color: var(--secondary);
            margin-bottom: 12px;
        }

        .bullet-list {
            padding-left: 20px;
            color: var(--dark);
        }

        .bullet-list li {
            margin-bottom: 8px;
            font-size: 0.98rem;
        }

        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 20px;
        }

        .project-card {
            background: var(--light);
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.05);
            border-top: 4px solid var(--accent);
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .project-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
        }

        .project-title {
            font-size: 1.15rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: var(--dark);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .project-bullets {
            padding-left: 18px;
            margin-bottom: 15px;
            color: var(--gray);
            font-size: 0.92rem;
        }

        .project-bullets li {
            margin-bottom: 6px;
        }

        .education-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 20px;
        }

        .education-item {
            background: var(--light);
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.05);
            border-left: 4px solid var(--accent);
        }

        .education-title {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 5px;
            color: var(--dark);
        }

        .education-subtitle {
            font-size: 1rem;
            color: var(--secondary);
            margin-bottom: 8px;
        }

        .education-meta {
            display: flex;
            justify-content: space-between;
            color: var(--gray);
            font-size: 0.9rem;
            margin-top: 8px;
        }

        .footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 18px;
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            body {
                padding: 10px;
            }

            .header {
                padding: 30px 20px;
            }

            .name {
                font-size: 2.1rem;
            }

            .title {
                font-size: 1.15rem;
            }

            .contact-info {
                flex-direction: column;
                align-items: center;
                gap: 12px;
            }

            .resume-body {
                padding: 25px 18px;
            }

            .skills-container,
            .education-grid,
            .project-grid {
                grid-template-columns: 1fr;
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .section {
            animation: fadeIn 0.5s ease-out forwards;
        }
    </style>
</head>
<body>
    <div class="resume-container">
        <header class="header">
            <h1 class="name">Prince Tiwari</h1>
            <div class="title">Software Developer | Full-Stack Web Developer (MERN)</div>

            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-icon"><i class="fas fa-map-marker-alt"></i></div>
                    <span>Noida, Uttar Pradesh, India</span>
                </div>
                <div class="contact-item">
                    <div class="contact-icon"><i class="fas fa-phone"></i></div>
                    <a href="tel:+916203811578">+91 6203811578</a>
                </div>
                <div class="contact-item">
                    <div class="contact-icon"><i class="fas fa-envelope"></i></div>
                    <a href="mailto:tiwariprince340@gmail.com">tiwariprince340@gmail.com</a>
                </div>
            </div>

            <div class="contact-info" style="margin-top: 15px;">
                <div class="contact-item">
                    <div class="contact-icon"><i class="fab fa-linkedin-in"></i></div>
                    <a href="https://linkedin.com/in/princetiwariprincetiwari" target="_blank">linkedin.com/in/princetiwariprincetiwari</a>
                </div>
                <div class="contact-item">
                    <div class="contact-icon"><i class="fab fa-github"></i></div>
                    <a href="https://github.com/princetiwari360" target="_blank">github.com/princetiwari360</a>
                </div>
                <div class="contact-item">
                    <div class="contact-icon"><i class="fas fa-globe"></i></div>
                    <a href="https://princetiwari.in" target="_blank">princetiwari.in</a>
                </div>
            </div>
        </header>

        <div class="resume-body">
            <!-- Professional Summary Section -->
            <section class="section">
                <h2 class="section-title">
                    <i class="fas fa-bullseye"></i> Professional Summary
                </h2>
                <div class="section-content">
                    <p class="career-objective">
                        MCA graduate with a strong foundation in full-stack web development using the MERN stack. Hands-on experience building responsive web applications through a 6-month Web Developer internship and multiple real-world projects. Skilled in React.js, Node.js, Express.js, REST APIs and MySQL, with solid knowledge of Object-Oriented Programming, Data Structures and Algorithms. Seeking a Software Developer role to build reliable, user-friendly web solutions.
                    </p>
                </div>
            </section>

            <!-- Technical Skills Section -->
            <section class="section">
                <h2 class="section-title">
                    <i class="fas fa-laptop-code"></i> Technical Skills
                </h2>
                <div class="section-content">
                    <div class="skills-container">
                        <div class="skill-category">
                            <h3><i class="fas fa-code"></i> Programming Languages</h3>
                            <ul class="skill-list">
                                <li class="skill-item">JavaScript</li>
                                <li class="skill-item">SQL</li>
                                <li class="skill-item">HTML</li>
                                <li class="skill-item">CSS</li>
                            </ul>
                        </div>

                        <div class="skill-category">
                            <h3><i class="fas fa-desktop"></i> Frontend</h3>
                            <ul class="skill-list">
                                <li class="skill-item">React.js</li>
                                <li class="skill-item">React Router</li>
                                <li class="skill-item">React Hooks</li>
                                <li class="skill-item">Bootstrap</li>
                                <li class="skill-item">Responsive Design</li>
                            </ul>
                        </div>

                        <div class="skill-category">
                            <h3><i class="fas fa-server"></i> Backend</h3>
                            <ul class="skill-list">
                                <li class="skill-item">Node.js</li>
                                <li class="skill-item">Express.js</li>
                                <li class="skill-item">REST APIs</li>
                            </ul>
                        </div>

                        <div class="skill-category">
                            <h3><i class="fas fa-database"></i> Database</h3>
                            <ul class="skill-list">
                                <li class="skill-item">MySQL</li>
                                <li class="skill-item">Database Design</li>
                            </ul>
                        </div>

                        <div class="skill-category">
                            <h3><i class="fas fa-tools"></i> Tools</h3>
                            <ul class="skill-list">
                                <li class="skill-item">Git</li>
                                <li class="skill-item">GitHub</li>
                                <li class="skill-item">VS Code</li>
                                <li class="skill-item">Eclipse</li>
                                <li class="skill-item">Android Studio</li>
                                <li class="skill-item">Microsoft Excel</li>
                            </ul>
                        </div>

                        <div class="skill-category">
                            <h3><i class="fas fa-brain"></i> Core Concepts</h3>
                            <ul class="skill-list">
                                <li class="skill-item">OOP</li>
                                <li class="skill-item">Data Structures</li>
                                <li class="skill-item">Algorithms</li>
                                <li class="skill-item">SDLC</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Work Experience Section -->
            <section class="section">
                <h2 class="section-title">
                    <i class="fas fa-briefcase"></i> Experience
                </h2>
                <div class="section-content">
                    <div class="experience-card">
                        <div class="experience-header">
                            <div class="experience-role">Web Developer Intern</div>
                            <div class="experience-date">Dec 2025 - May 2026</div>
                        </div>
                        <div class="experience-company">Ishanix Custom Software and AI Solutions</div>
                        <ul class="bullet-list">
                            <li>Developed responsive web applications using React.js, reusable components and REST APIs.</li>
                            <li>Built reusable UI components and managed application state to keep the codebase clean and maintainable.</li>
                            <li>Integrated frontend screens with backend REST APIs to display and update data dynamically.</li>
                            <li>Used Git and GitHub for version control and team collaboration.</li>
                        </ul>
                    </div>
                </div>
            </section>

            <!-- Projects Section -->
            <section class="section">
                <h2 class="section-title">
                    <i class="fas fa-project-diagram"></i> Projects
                </h2>
                <div class="section-content">
                    <div class="project-grid">
                        <div class="project-card">
                            <div>
                                <h3 class="project-title">
                                    <i class="fas fa-shopping-cart"></i> E-Commerce Platform
                                </h3>
                                <ul class="project-bullets">
                                    <li>Built a fully responsive e-commerce website with product filtering, sorting, shopping cart and wishlist using React Hooks.</li>
                                    <li>Designed dynamic product pages with image gallery, size selection and add-to-cart functionality.</li>
                                    <li>Improved load speed through code splitting and lazy loading.</li>
                                </ul>
                            </div>
                            <div class="skill-list">
                                <span class="skill-item">HTML</span>
                                <span class="skill-item">CSS</span>
                                <span class="skill-item">JavaScript</span>
                                <span class="skill-item">React.js</span>
                                <span class="skill-item">Node.js</span>
                                <span class="skill-item">SQL</span>
                            </div>
                        </div>

                        <div class="project-card">
                            <div>
                                <h3 class="project-title">
                                    <i class="fas fa-tint"></i> ELIXIR - Premium Mineral Water Store
                                </h3>
                                <ul class="project-bullets">
                                    <li>Developed a modern, responsive e-commerce website for a mineral water brand with a user-friendly interface.</li>
                                    <li>Implemented product catalog, search, category navigation and page routing using React Router.</li>
                                    <li>Built reusable React components with efficient state management for a smooth user experience.</li>
                                </ul>
                            </div>
                            <div class="skill-list">
                                <span class="skill-item">React.js</span>
                                <span class="skill-item">JavaScript</span>
                                <span class="skill-item">Bootstrap</span>
                            </div>
                        </div>

                        <div class="project-card">
                            <div>
                                <h3 class="project-title">
                                    <i class="fas fa-graduation-cap"></i> Full Stack Master - Learning Platform
                                </h3>
                                <ul class="project-bullets">
                                    <li>Built a full-stack learning platform with tutorials on HTML, CSS, JavaScript, React and Node.js.</li>
                                    <li>Integrated animated video content with interactive code examples to increase user engagement.</li>
                                    <li>Implemented course navigation with progress tracking and bookmark features.</li>
                                </ul>
                            </div>
                            <div class="skill-list">
                                <span class="skill-item">HTML</span>
                                <span class="skill-item">CSS</span>
                                <span class="skill-item">JavaScript</span>
                                <span class="skill-item">React.js</span>
                                <span class="skill-item">Node.js</span>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Education Section -->
            <section class="section">
                <h2 class="section-title">
                    <i class="fas fa-graduation-cap"></i> Education
                </h2>
                <div class="section-content">
                    <div class="education-grid">
                        <div class="education-item">
                            <div class="education-title">Master of Computer Applications (MCA)</div>
                            <div class="education-subtitle">Galgotias University, Greater Noida</div>
                            <div class="education-meta">
                                <span>Jul 2024 - Jul 2026</span>
                            </div>
                        </div>

                        <div class="education-item">
                            <div class="education-title">Bachelor of Computer Applications (BCA)</div>
                            <div class="education-subtitle">SDGI, Ghaziabad</div>
                            <div class="education-meta">
                                <span>Jan 2021 - Feb 2024</span>
                            </div>
                        </div>

                        <div class="education-item">
                            <div class="education-title">Secondary Education</div>
                            <div class="education-subtitle">High School, Jamunaha</div>
                            <div class="education-meta">
                                <span>Completed</span>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <footer class="footer">
            <p>Designed with ❤️ | Prince Tiwari | 2026</p>
        </footer>
    </div>
</body>
</html>
