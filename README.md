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

        <div
