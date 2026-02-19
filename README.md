
html_code = '''<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zuha Fatima Inamdar | Software Developer</title>
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #4f46e5;
            --primary-light: #6366f1;
            --secondary: #ec4899;
            --accent: #06b6d4;
            --dark: #1e293b;
            --darker: #0f172a;
            --light: #f8fafc;
            --lighter: #ffffff;
            --gray: #64748b;
            --gray-light: #94a3b8;
            --bg: #f1f5f9;
            --card-bg: #ffffff;
            --border: #e2e8f0;
            --gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --gradient-2: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --gradient-3: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--bg);
            color: var(--dark);
            overflow-x: hidden;
            line-height: 1.6;
        }

        h1, h2, h3, h4 {
            font-family: 'Space Grotesk', sans-serif;
        }

        /* Animated Background */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            overflow: hidden;
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 50%, #f0f9ff 100%);
        }

        .bg-animation span {
            position: absolute;
            display: block;
            width: 20px;
            height: 20px;
            background: rgba(99, 102, 241, 0.08);
            animation: move 25s linear infinite;
            bottom: -150px;
            border-radius: 50%;
        }

        .bg-animation span:nth-child(1) { left: 25%; width: 80px; height: 80px; animation-delay: 0s; }
        .bg-animation span:nth-child(2) { left: 10%; width: 20px; height: 20px; animation-delay: 2s; animation-duration: 12s; }
        .bg-animation span:nth-child(3) { left: 70%; width: 20px; height: 20px; animation-delay: 4s; }
        .bg-animation span:nth-child(4) { left: 40%; width: 60px; height: 60px; animation-delay: 0s; animation-duration: 18s; }
        .bg-animation span:nth-child(5) { left: 65%; width: 20px; height: 20px; animation-delay: 0s; }
        .bg-animation span:nth-child(6) { left: 75%; width: 110px; height: 110px; animation-delay: 3s; }
        .bg-animation span:nth-child(7) { left: 35%; width: 150px; height: 150px; animation-delay: 7s; }
        .bg-animation span:nth-child(8) { left: 50%; width: 25px; height: 25px; animation-delay: 15s; animation-duration: 45s; }
        .bg-animation span:nth-child(9) { left: 20%; width: 15px; height: 15px; animation-delay: 2s; animation-duration: 35s; }
        .bg-animation span:nth-child(10) { left: 85%; width: 150px; height: 150px; animation-delay: 0s; animation-duration: 11s; }

        @keyframes move {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; border-radius: 0; }
            100% { transform: translateY(-1000px) rotate(720deg); opacity: 0; border-radius: 50%; }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border);
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }

        .logo {
            font-family: 'Space Grotesk', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            gap: 30px;
            list-style: none;
        }

        .nav-links a {
            color: var(--gray);
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gradient-2);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 0 5%;
            position: relative;
        }

        .hero-content {
            max-width: 800px;
        }

        .hero-greeting {
            font-size: 1.2rem;
            color: var(--primary);
            margin-bottom: 10px;
            opacity: 0;
            animation: fadeInUp 0.8s forwards;
            font-weight: 500;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 5vw, 4rem);
            font-weight: 700;
            line-height: 1.1;
            margin-bottom: 20px;
            opacity: 0;
            animation: fadeInUp 0.8s 0.2s forwards;
            color: var(--darker);
        }

        .hero h1 span {
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-title {
            font-size: 1.4rem;
            color: var(--gray);
            margin-bottom: 20px;
            opacity: 0;
            animation: fadeInUp 0.8s 0.4s forwards;
            font-weight: 400;
        }

        .hero-desc {
            font-size: 1.1rem;
            color: var(--gray);
            max-width: 600px;
            margin-bottom: 30px;
            opacity: 0;
            animation: fadeInUp 0.8s 0.6s forwards;
        }

        .hero-buttons {
            display: flex;
            gap: 20px;
            opacity: 0;
            animation: fadeInUp 0.8s 0.8s forwards;
        }

        .btn {
            padding: 12px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }

        .btn-primary {
            background: var(--gradient-1);
            color: white;
            box-shadow: 0 4px 15px rgba(99, 102, 241, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(99, 102, 241, 0.4);
        }

        .btn-secondary {
            border: 2px solid var(--border);
            color: var(--dark);
            background: white;
        }

        .btn-secondary:hover {
            background: var(--bg);
            border-color: var(--primary);
            color: var(--primary);
        }

        .hero-stats {
            display: flex;
            gap: 40px;
            margin-top: 50px;
            opacity: 0;
            animation: fadeInUp 0.8s 1s forwards;
        }

        .stat {
            text-align: center;
            background: white;
            padding: 20px 30px;
            border-radius: 15px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border: 1px solid var(--border);
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 700;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .stat-label {
            color: var(--gray);
            font-size: 0.9rem;
            margin-top: 5px;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Section Styles */
        section {
            padding: 100px 5%;
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-header h2 {
            font-size: 2.5rem;
            margin-bottom: 15px;
            position: relative;
            display: inline-block;
            color: var(--darker);
        }

        .section-header h2::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 4px;
            background: var(--gradient-1);
            border-radius: 2px;
        }

        .section-header p {
            color: var(--gray);
            max-width: 600px;
            margin: 20px auto 0;
        }

        /* About Section */
        .about {
            background: white;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 50px;
            align-items: center;
        }

        .about-image {
            position: relative;
        }

        .about-image::before {
            content: '';
            position: absolute;
            top: -20px;
            left: -20px;
            width: 100%;
            height: 100%;
            border: 3px solid var(--primary);
            border-radius: 20px;
            z-index: -1;
        }

        .image-placeholder {
            width: 100%;
            aspect-ratio: 1;
            background: var(--gradient-1);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: white;
            position: relative;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.2);
        }

        .image-placeholder::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.3), transparent);
            transform: rotate(45deg);
            animation: shimmer 3s infinite;
        }

        @keyframes shimmer {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
        }

        .about-text h3 {
            font-size: 2rem;
            margin-bottom: 20px;
            color: var(--primary);
        }

        .about-text p {
            color: var(--gray);
            margin-bottom: 20px;
            font-size: 1.1rem;
        }

        .highlight-box {
            background: linear-gradient(135deg, rgba(99, 102, 241, 0.1) 0%, rgba(236, 72, 153, 0.05) 100%);
            border-left: 4px solid var(--primary);
            padding: 20px;
            border-radius: 0 10px 10px 0;
            margin-top: 20px;
        }

        .highlight-box p {
            margin: 0;
            color: var(--dark);
        }

        /* Education Timeline */
        .timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 2px;
            height: 100%;
            background: var(--gradient-1);
        }

        .timeline-item {
            margin-bottom: 50px;
            position: relative;
            width: 50%;
            padding: 0 40px;
        }

        .timeline-item:nth-child(odd) {
            left: 0;
            text-align: right;
        }

        .timeline-item:nth-child(even) {
            left: 50%;
            text-align: left;
        }

        .timeline-dot {
            position: absolute;
            width: 20px;
            height: 20px;
            background: var(--primary);
            border-radius: 50%;
            top: 5px;
            box-shadow: 0 0 0 4px white, 0 0 0 6px var(--primary);
        }

        .timeline-item:nth-child(odd) .timeline-dot {
            right: -10px;
        }

        .timeline-item:nth-child(even) .timeline-dot {
            left: -10px;
        }

        .timeline-content {
            background: white;
            padding: 25px;
            border-radius: 15px;
            border: 1px solid var(--border);
            transition: all 0.3s;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .timeline-content:hover {
            transform: translateY(-5px);
            border-color: var(--primary);
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.15);
        }

        .timeline-date {
            color: var(--primary);
            font-weight: 600;
            font-size: 0.9rem;
            margin-bottom: 10px;
        }

        .timeline-content h3 {
            font-size: 1.3rem;
            margin-bottom: 5px;
            color: var(--darker);
        }

        .timeline-content h4 {
            color: var(--gray);
            font-weight: 400;
            font-size: 1rem;
            margin-bottom: 10px;
        }

        .grade {
            display: inline-block;
            background: var(--gradient-1);
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-top: 10px;
        }

        /* Skills Section */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 25px;
            max-width: 900px;
            margin: 0 auto;
        }

        .skill-card {
            background: white;
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .skill-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--gradient-1);
            opacity: 0;
            transition: opacity 0.3s;
            z-index: 0;
        }

        .skill-card:hover::before {
            opacity: 0.05;
        }

        .skill-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
            box-shadow: 0 20px 40px rgba(99, 102, 241, 0.15);
        }

        .skill-icon {
            font-size: 2.5rem;
            margin-bottom: 15px;
            position: relative;
            z-index: 1;
        }

        .skill-card:nth-child(1) .skill-icon { color: #3776ab; }
        .skill-card:nth-child(2) .skill-icon { color: #ed8b00; }
        .skill-card:nth-child(3) .skill-icon { color: #e34c26; }
        .skill-card:nth-child(4) .skill-icon { color: #264de4; }
        .skill-card:nth-child(5) .skill-icon { color: #f7df1e; }

        .skill-card h3 {
            font-size: 1.2rem;
            margin-bottom: 8px;
            position: relative;
            z-index: 1;
            color: var(--darker);
        }

        .skill-level {
            color: var(--gray);
            font-size: 0.9rem;
            position: relative;
            z-index: 1;
        }

        .skill-bar {
            width: 100%;
            height: 6px;
            background: var(--border);
            border-radius: 3px;
            margin-top: 15px;
            overflow: hidden;
            position: relative;
            z-index: 1;
        }

        .skill-progress {
            height: 100%;
            background: var(--gradient-1);
            border-radius: 3px;
            width: 0;
            transition: width 1.5s ease;
        }

        /* Projects Section */
        .projects {
            background: white;
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
        }

        .project-card {
            background: var(--bg);
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid var(--border);
            transition: all 0.3s;
            position: relative;
        }

        .project-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
            box-shadow: 0 20px 40px rgba(99, 102, 241, 0.15);
        }

        .project-image {
            height: 200px;
            background: var(--gradient-1);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .project-image::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to bottom, transparent, rgba(30, 41, 59, 0.8));
        }

        .project-content {
            padding: 25px;
        }

        .project-tag {
            display: inline-block;
            background: rgba(99, 102, 241, 0.1);
            color: var(--primary);
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            margin-bottom: 10px;
            font-weight: 500;
        }

        .project-content h3 {
            font-size: 1.3rem;
            margin-bottom: 10px;
            color: var(--darker);
        }

        .project-content p {
            color: var(--gray);
            font-size: 0.95rem;
            margin-bottom: 15px;
        }

        .project-links {
            display: flex;
            gap: 15px;
        }

        .project-links a {
            color: var(--gray);
            text-decoration: none;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: color 0.3s;
            font-weight: 500;
        }

        .project-links a:hover {
            color: var(--primary);
        }

        /* Achievements */
        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .achievement-card {
            background: white;
            border: 1px solid var(--border);
            border-radius: 15px;
            padding: 25px;
            display: flex;
            align-items: flex-start;
            gap: 15px;
            transition: all 0.3s;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .achievement-card:hover {
            background: rgba(99, 102, 241, 0.05);
            border-color: var(--primary);
            transform: translateX(10px);
        }

        .achievement-icon {
            width: 50px;
            height: 50px;
            background: var(--gradient-1);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            flex-shrink: 0;
            color: white;
        }

        .achievement-content h4 {
            font-size: 1.1rem;
            margin-bottom: 5px;
            color: var(--darker);
        }

        .achievement-content p {
            color: var(--gray);
            font-size: 0.9rem;
        }

        /* Contact Section */
        .contact {
            background: white;
            text-align: center;
        }

        .contact-content {
            max-width: 700px;
            margin: 0 auto;
        }

        .contact-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 40px;
            flex-wrap: wrap;
        }

        .contact-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            padding: 25px 30px;
            background: var(--bg);
            border-radius: 15px;
            border: 1px solid var(--border);
            transition: all 0.3s;
            text-decoration: none;
            color: var(--dark);
            min-width: 160px;
        }

        .contact-item:hover {
            transform: translateY(-5px);
            border-color: var(--primary);
            background: white;
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.15);
        }

        .contact-item i {
            font-size: 2rem;
            color: var(--primary);
        }

        .contact-item span {
            font-size: 0.9rem;
            color: var(--gray);
            font-weight: 500;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 30px;
            border-top: 1px solid var(--border);
            color: var(--gray);
            background: var(--bg);
        }

        footer span {
            background: var(--gradient-2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        /* Scroll Animation */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .about-content {
                grid-template-columns: 1fr;
            }

            .timeline::before {
                left: 30px;
            }

            .timeline-item {
                width: 100%;
                left: 0 !important;
                padding-left: 80px;
                text-align: left !important;
            }

            .timeline-dot {
                left: 20px !important;
            }

            .hero-stats {
                flex-direction: column;
                gap: 15px;
            }

            .hero-buttons {
                flex-direction: column;
            }
        }

        /* Typing Effect */
        .typing-text::after {
            content: '|';
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0; }
        }
    </style>
</head>
<body>
    <!-- Animated Background -->
    <div class="bg-animation">
        <span></span><span></span><span></span><span></span><span></span>
        <span></span><span></span><span></span><span></span><span></span>
    </div>

    <!-- Navigation -->
    <nav>
        <div class="logo">ZF.</div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#education">Education</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <p class="hero-greeting">Hello, I'm</p>
            <h1>Zuha Fatima <span>Inamdar</span></h1>
            <p class="hero-title typing-text">Aspiring Software Developer</p>
            <p class="hero-desc">
                Computer Science student passionate about learning and building software solutions. 
                Currently exploring web development and programming fundamentals while seeking opportunities 
                to grow as a developer in a professional environment.
            </p>
            <div class="hero-buttons">
                <a href="#contact" class="btn btn-primary">
                    <i class="fas fa-paper-plane"></i> Get In Touch
                </a>
                <a href="#projects" class="btn btn-secondary">
                    <i class="fas fa-eye"></i> View Projects
                </a>
            </div>
            <div class="hero-stats">
                <div class="stat">
                    <div class="stat-number">8.65</div>
                    <div class="stat-label">CGPA</div>
                </div>
                <div class="stat">
                    <div class="stat-number">90%</div>
                    <div class="stat-label">PU College</div>
                </div>
                <div class="stat">
                    <div class="stat-number">2026</div>
                    <div class="stat-label">Graduation</div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="section-header reveal">
            <h2>About Me</h2>
            <p>Dedicated Computer Science student eager to learn and contribute</p>
        </div>
        <div class="about-content">
            <div class="about-image reveal">
                <div class="image-placeholder">
                    <i class="fas fa-user"></i>
                </div>
            </div>
            <div class="about-text reveal">
                <h3>Aspiring Software Developer</h3>
                <p>
                    I am a Computer Science and Engineering student at Secab Institute of Engineering and Technology, 
                    VTU, with an expected graduation in 2026. My academic journey has been marked by consistent learning 
                    and growth, securing 2nd position in my 3rd semester with a current CGPA of 8.65/10.
                </p>
                <p>
                    I am currently building my foundation in programming and web development. My final year project on 
                    AI-Based Multi-Disease Retinal Detection has sparked my interest in exploring new technologies. 
                    As a former IEEE Student Member, I enjoy being part of the tech community.
                </p>
                <div class="highlight-box">
                    <p><strong>Career Goal:</strong> Seeking an entry-level Software Developer role where I can learn, 
                    grow, and contribute while applying my programming knowledge to build reliable applications.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section class="education" id="education">
        <div class="section-header reveal">
            <h2>Education</h2>
            <p>My academic journey and achievements</p>
        </div>
        <div class="timeline">
            <div class="timeline-item reveal">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <div class="timeline-date">2022 - 2026 (Expected)</div>
                    <h3>Bachelor of Engineering (B.E.)</h3>
                    <h4>Computer Science and Engineering</h4>
                    <p>Secab Institute of Engineering and Technology, VTU</p>
                    <span class="grade">CGPA: 8.65/10</span>
                    <p style="margin-top: 10px; font-size: 0.9rem; color: var(--primary);"><i class="fas fa-trophy"></i> Secured 2nd Position in 3rd Semester</p>
                </div>
            </div>
            <div class="timeline-item reveal">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <div class="timeline-date">2022</div>
                    <h3>Pre-University (Science)</h3>
                    <h4>Secab PU College</h4>
                    <span class="grade">Percentage: 90.33%</span>
                </div>
            </div>
            <div class="timeline-item reveal">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <div class="timeline-date">2020</div>
                    <h3>SSLC</h3>
                    <h4>Secab High School for Girls</h4>
                    <span class="grade">Percentage: 73.44%</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section class="skills" id="skills">
        <div class="section-header reveal">
            <h2>Technical Skills</h2>
            <p>Technologies I'm currently learning and working with</p>
        </div>
        <div class="skills-grid">
            <div class="skill-card reveal">
                <div class="skill-icon"><i class="fab fa-python"></i></div>
                <h3>Python</h3>
                <p class="skill-level">Basic</p>
                <div class="skill-bar">
                    <div class="skill-progress" data-width="60%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <div class="skill-icon"><i class="fab fa-java"></i></div>
                <h3>Core Java</h3>
                <p class="skill-level">Learning</p>
                <div class="skill-bar">
                    <div class="skill-progress" data-width="55%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <div class="skill-icon"><i class="fab fa-html5"></i></div>
                <h3>HTML</h3>
                <p class="skill-level">Intermediate</p>
                <div class="skill-bar">
                    <div class="skill-progress" data-width="80%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <div class="skill-icon"><i class="fab fa-css3-alt"></i></div>
                <h3>CSS</h3>
                <p class="skill-level">Intermediate</p>
                <div class="skill-bar">
                    <div class="skill-progress" data-width="75%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <div class="skill-icon"><i class="fab fa-js"></i></div>
                <h3>JavaScript</h3>
                <p class="skill-level">Learning</p>
                <div class="skill-bar">
                    <div class="skill-progress" data-width="50%"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section class="projects" id="projects">
        <div class="section-header reveal">
            <h2>Featured Projects</h2>
            <p>Projects that demonstrate my learning journey</p>
        </div>
        <div class="projects-grid">
            <div class="project-card reveal">
                <div class="project-image">
                    <i class="fas fa-eye"></i>
                </div>
                <div class="project-content">
                    <span class="project-tag">Final Year Project</span>
                    <h3>AI-Based Multi-Disease Retinal Detection</h3>
                    <p>Developing an AI model to detect multiple retinal diseases using deep learning algorithms. This project helps me understand machine learning concepts and medical image processing.</p>
                    <div class="project-links">
                        <a href="#"><i class="fab fa-github"></i> View Code</a>
                        <a href="#"><i class="fas fa-external-link-alt"></i> Demo</a>
                    </div>
                </div>
            </div>
            <div class="project-card reveal">
                <div class="project-image" style="background: var(--gradient-2);">
                    <i class="fas fa-lightbulb"></i>
                </div>
                <div class="project-content">
                    <span class="project-tag" style="background: rgba(236, 72, 153, 0.1); color: var(--secondary);">Award Winning</span>
                    <h3>Automatic Streetlight System</h3>
                    <p>Designed a smart lighting system that automatically turns ON/OFF based on environmental light intensity using sensors. Won 2nd Place in departmental project exhibition.</p>
                    <div class="project-links">
                        <a href="#"><i class="fas fa-trophy"></i> 2nd Place</a>
                    </div>
                </div>
            </div>
            <div class="project-card reveal">
                <div class="project-image" style="background: var(--gradient-3);">
                    <i class="fas fa-user-circle"></i>
                </div>
                <div class="project-content">
                    <span class="project-tag" style="background: rgba(6, 182, 212, 0.1); color: var(--accent);">Web Development</span>
                    <h3>Personal Portfolio Website</h3>
                    <p>Designed and developed this responsive portfolio website using HTML, CSS, and JavaScript to showcase my skills and projects. Continuously improving it as I learn.</p>
                    <div class="project-links">
                        <a href="#"><i class="fas fa-globe"></i> Live Site</a>
                        <a href="#"><i class="fab fa-github"></i> Code</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Achievements Section -->
    <section class="achievements" id="achievements">
        <div class="section-header reveal">
            <h2>Achievements & Certifications</h2>
            <p>Recognitions and learning milestones</p>
        </div>
        <div class="achievements-grid">
            <div class="achievement-card reveal">
                <div class="achievement-icon">
                    <i class="fas fa-medal"></i>
                </div>
                <div class="achievement-content">
                    <h4>2nd Place - Project Exhibition</h4>
                    <p>Won 2nd Place in departmental project exhibition for Automatic Streetlight System</p>
                </div>
            </div>
            <div class="achievement-card reveal">
                <div class="achievement-icon">
                    <i class="fas fa-graduation-cap"></i>
                </div>
                <div class="achievement-content">
                    <h4>Academic Excellence</h4>
                    <p>Secured 2nd Position in 3rd semester academics</p>
                </div>
            </div>
            <div class="achievement-card reveal">
                <div class="achievement-icon">
                    <i class="fas fa-certificate"></i>
                </div>
                <div class="achievement-content">
                    <h4>Python Fundamentals</h4>
                    <p>Completed Fundamentals of Python certification from Great Learning</p>
                </div>
            </div>
            <div class="achievement-card reveal">
                <div class="achievement-icon">
                    <i class="fas fa-chart-line"></i>
                </div>
                <div class="achievement-content">
                    <h4>Deloitte Data Analytics</h4>
                    <p>Completed Deloitte Data Analytics Job Simulation program</p>
                </div>
            </div>
            <div class="achievement-card reveal">
                <div class="achievement-icon">
                    <i class="fas fa-users"></i>
                </div>
                <div class="achievement-content">
                    <h4>IEEE Student Member</h4>
                    <p>Former IEEE Student Member with active participation in tech community</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="section-header reveal">
            <h2>Get In Touch</h2>
            <p>Looking for opportunities to learn and grow</p>
        </div>
        <div class="contact-content reveal">
            <p style="font-size: 1.1rem; color: var(--gray); margin-bottom: 20px;">
                I'm currently looking for entry-level Software Developer opportunities where I can contribute 
                and enhance my skills. Feel free to reach out!
            </p>
            <div class="contact-links">
                <a href="mailto:zuhainamdar00@gmail.com" class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <span>zuhainamdar00@gmail.com</span>
                </a>
                <a href="tel:+918431786361" class="contact-item">
                    <i class="fas fa-phone"></i>
                    <span>+91-8431786361</span>
                </a>
                <a href="https://linkedin.com/in/zuha-inamdar-75893b283" target="_blank" class="contact-item">
                    <i class="fab fa-linkedin"></i>
                    <span>LinkedIn Profile</span>
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>Designed & Built with <span>❤</span> by Zuha Fatima Inamdar | © 2025</p>
    </footer>

    <script>
        // Scroll Animation
        function reveal() {
            var reveals = document.querySelectorAll(".reveal");
            for (var i = 0; i < reveals.length; i++) {
                var windowHeight = window.innerHeight;
                var elementTop = reveals[i].getBoundingClientRect().top;
                var elementVisible = 150;
                if (elementTop < windowHeight - elementVisible) {
                    reveals[i].classList.add("active");
                }
            }
        }

        window.addEventListener("scroll", reveal);
        reveal();

        // Skill Bar Animation
        function animateSkills() {
            var skills = document.querySelectorAll('.skill-progress');
            skills.forEach(function(skill) {
                var width = skill.getAttribute('data-width');
                skill.style.width = width;
            });
        }

        // Trigger skill animation when skills section is visible
        var skillsSection = document.querySelector('.skills');
        var skillsAnimated = false;

        window.addEventListener('scroll', function() {
            if (!skillsAnimated && skillsSection.getBoundingClientRect().top < window.innerHeight - 100) {
                animateSkills();
                skillsAnimated = true;
            }
        });

        // Smooth Scroll for Navigation
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Typing Effect
        const text = document.querySelector('.typing-text');
        const originalText = text.textContent;
        text.textContent = '';
        let i = 0;

        function typeWriter() {
            if (i < originalText.length) {
                text.textContent += originalText.charAt(i);
                i++;
                setTimeout(typeWriter, 100);
            }
        }

        setTimeout(typeWriter, 1000);

        // Navbar Background on Scroll
        window.addEventListener('scroll', function() {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.background = 'rgba(255, 255, 255, 0.98)';
                nav.style.boxShadow = '0 2px 10px rgba(0,0,0,0.1)';
            } else {
                nav.style.background = 'rgba(255, 255, 255, 0.9)';
                nav.style.boxShadow = '0 1px 3px rgba(0,0,0,0.05)';
            }
        });
    </script>
</body>
</html>'''

