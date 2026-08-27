# Personal-portfolio-website

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Gudala Sai Charan | Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            background: #f5f7fa;
            color: #222;
        }

        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: #111827;
            padding: 15px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
        }

        .logo {
            color: white;
            font-size: 24px;
            font-weight: bold;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-size: 16px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #38bdf8;
        }

        section {
            padding: 90px 8%;
        }

        .home {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #eaf6ff;
        }

        .home-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 50px;
            max-width: 1100px;
            width: 100%;
        }

        .home-text {
            flex: 1;
        }

        .home-text h1 {
            font-size: 48px;
            margin-bottom: 10px;
        }

        .home-text h2 {
            font-size: 28px;
            margin-bottom: 20px;
        }

        .home-text h2 span {
            color: #0077b6;
        }

        .home-text p {
            font-size: 18px;
            max-width: 650px;
            margin-bottom: 25px;
            color: #444;
        }

        .button {
            display: inline-block;
            padding: 12px 25px;
            background: #0077b6;
            color: white;
            text-decoration: none;
            border-radius: 6px;
            transition: 0.3s;
        }

        .button:hover {
            background: #023e8a;
            transform: translateY(-2px);
        }

        .profile-photo {
            width: 230px;
            height: 230px;
            border-radius: 50%;
            background: #0077b6;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 60px;
            font-weight: bold;
            border: 8px solid white;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.2);
        }

        .section-title {
            text-align: center;
            font-size: 35px;
            margin-bottom: 40px;
        }

        .about {
            background: white;
        }

        .about-content {
            max-width: 900px;
            margin: auto;
            text-align: center;
        }

        .about-content p {
            font-size: 17px;
            margin-bottom: 15px;
            color: #555;
        }

        .education {
            background: #f5f7fa;
        }

        .education-card {
            max-width: 800px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
            text-align: center;
        }

        .education-card h3 {
            color: #0077b6;
            margin-bottom: 10px;
        }

        .skills {
            background: white;
        }

        .skills-container {
            max-width: 1000px;
            margin: auto;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
        }

        .skill-card {
            padding: 25px;
            text-align: center;
            background: #f5f7fa;
            border-radius: 10px;
            transition: 0.3s;
        }

        .skill-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
        }

        .skill-card h3 {
            margin-bottom: 8px;
            color: #0077b6;
        }

        .projects {
            background: #f5f7fa;
        }

        .project-card {
            max-width: 850px;
            margin: auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
        }

        .project-card h3 {
            color: #0077b6;
            font-size: 24px;
            margin-bottom: 15px;
        }

        .project-card p {
            margin-bottom: 12px;
            color: #555;
        }

        .project-card ul {
            margin-left: 20px;
            margin-bottom: 15px;
        }

        .internship {
            background: white;
        }

        .internship-content {
            max-width: 850px;
            margin: auto;
            text-align: center;
        }

        .internship-content p {
            font-size: 17px;
            color: #555;
        }

        .goals {
            background: #eaf6ff;
        }

        .goals-content {
            max-width: 850px;
            margin: auto;
            text-align: center;
        }

        .goals-content p {
            font-size: 18px;
            color: #444;
        }

        .contact {
            background: #111827;
            color: white;
            text-align: center;
        }

        .contact .section-title {
            color: white;
        }

        .contact p {
            margin-bottom: 10px;
        }

        .contact a {
            color: #38bdf8;
            text-decoration: none;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #0b1120;
            color: white;
        }

        @media (max-width: 800px) {

            header {
                padding: 15px 5%;
            }

            .logo {
                font-size: 19px;
            }

            nav ul {
                gap: 10px;
            }

            nav a {
                font-size: 13px;
            }

            .home-content {
                flex-direction: column-reverse;
                text-align: center;
            }

            .home-text h1 {
                font-size: 38px;
            }

            .home-text h2 {
                font-size: 23px;
            }

            .profile-photo {
                width: 180px;
                height: 180px;
                font-size: 45px;
            }

            .skills-container {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 500px) {

            header {
                flex-direction: column;
                gap: 8px;
            }

            nav ul {
                gap: 8px;
            }

            nav a {
                font-size: 12px;
            }

            section {
                padding: 100px 5% 60px;
            }

            .skills-container {
                grid-template-columns: 1fr;
            }

            .home-text h1 {
                font-size: 32px;
            }
        }
    </style>
</head>

<body>

    <header>
        <div class="logo">Sai Charan</div>

        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>


    <section class="home" id="home">

        <div class="home-content">

            <div class="home-text">

                <h1>Hi, I'm Gudala Sai Charan</h1>

                <h2>
                    Final-Year <span>CSIT Student</span>
                </h2>

                <p>
                    I am a Computer Science and Information Technology
                    student interested in software development, Python,
                    web technologies, data analysis and machine learning.
                    I am looking for opportunities where I can develop
                    my technical skills and contribute to real-world
                    projects.
                </p>

                <a href="#projects" class="button">
                    View My Projects
                </a>

            </div>

            <div class="profile-photo">
                SC
            </div>

        </div>

    </section>


    <section class="about" id="about">

        <h2 class="section-title">About Me</h2>

        <div class="about-content">

            <p>
                I am Gudala Sai Charan, a final-year Computer Science
                and Information Technology student at Sree Dattha
                Institutions of Engineering and Science.
            </p>

            <p>
                I am building my foundation in programming and
                information technology with a strong interest in
                Python, web development, data analysis and machine
                learning.
            </p>

            <p>
                I enjoy learning new technologies and applying my
                knowledge through practical projects. My goal is to
                start my professional career in the IT industry and
                continuously improve my technical and problem-solving
                skills.
            </p>

        </div>

    </section>


    <section class="education" id="education">

        <h2 class="section-title">Education</h2>

        <div class="education-card">

            <h3>B.Tech - Computer Science and Information Technology</h3>

            <p>
                Sree Dattha Institutions of Engineering and Science
            </p>

            <p>
                Final Year
            </p>

            <p>
                Focus Areas: Programming, Web Development,
                Machine Learning and Information Technology
            </p>

        </div>

    </section>


    <section class="skills" id="skills">

        <h2 class="section-title">Technical Skills</h2>

        <div class="skills-container">

            <div class="skill-card">
                <h3>Python</h3>
                <p>Programming and problem solving</p>
            </div>

            <div class="skill-card">
                <h3>HTML</h3>
                <p>Web page structure</p>
            </div>

            <div class="skill-card">
                <h3>CSS</h3>
                <p>Web design and responsive layouts</p>
            </div>

            <div class="skill-card">
                <h3>JavaScript</h3>
                <p>Interactive web applications</p>
            </div>

            <div class="skill-card">
                <h3>Machine Learning</h3>
                <p>Basic ML concepts and applications</p>
            </div>

            <div class="skill-card">
                <h3>Data Analysis</h3>
                <p>Working with data and visualization</p>
            </div>

            <div class="skill-card">
                <h3>Git & GitHub</h3>
                <p>Project version control</p>
            </div>

            <div class="skill-card">
                <h3>Problem Solving</h3>
                <p>Logical and analytical thinking</p>
            </div>

        </div>

    </section>


    <section class="projects" id="projects">

        <h2 class="section-title">My Project</h2>

        <div class="project-card">

            <h3>Cloud Classification Using Machine Learning</h3>

            <p>
                A machine learning project based on sky images for
                weather and climate monitoring.
            </p>

            <p>
                The project focuses on classifying cloud images using
                machine learning techniques to help analyze different
                cloud conditions.
            </p>

            <ul>
                <li>Used sky images as input data.</li>
                <li>Applied machine learning concepts.</li>
                <li>Focused on cloud classification.</li>
                <li>Explored applications in weather monitoring.</li>
                <li>Studied its potential use in climate monitoring.</li>
            </ul>

        </div>

    </section>


    <section class="internship">

        <h2 class="section-title">Internship & Career</h2>

        <div class="internship-content">

            <p>
                I am actively developing my technical skills through
                practical programming and web development projects.
                I am interested in internship opportunities that allow
                me to gain real-world experience, work with professional
                teams and improve my software development skills.
            </p>

        </div>

    </section>


    <section class="goals">

        <h2 class="section-title">Career Goals</h2>

        <div class="goals-content">

            <p>
                My short-term goal is to gain practical experience in
                the IT industry and strengthen my programming and
                development skills. My long-term goal is to become a
                skilled IT professional who can build useful and
                reliable technology solutions.
            </p>

        </div>

    </section>


    <section class="contact" id="contact">

        <h2 class="section-title">Contact Me</h2>

        <p>
            I am open to internship and entry-level opportunities.
        </p>

        <p>
            Let's connect and build something useful together.
        </p>

    </section>


    <footer>
        <p>© 2026 Gudala Sai Charan. All Rights Reserved.</p>
    </footer>


    <script>

        const sections = document.querySelectorAll("section");
        const navigationLinks = document.querySelectorAll("nav a");

        window.addEventListener("scroll", function() {

            let currentSection = "";

            sections.forEach(function(section) {

                const sectionTop = section.offsetTop;

                if (window.scrollY >= sectionTop - 150) {
                    currentSection = section.getAttribute("id");
                }

            });

            navigationLinks.forEach(function(link) {

                link.style.color = "white";

                if (link.getAttribute("href") === "#" + currentSection) {
                    link.style.color = "#38bdf8";
                }

            });

        });

    </script>

</body>
</html>