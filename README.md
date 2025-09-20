```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>John Doe - Portfolio</title>
    <!-- Link to Google Fonts (using Roboto for a modern look) -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap" rel="stylesheet">
    <!-- Link to CSS -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- Header with sticky navigation -->
    <header class="header">
        <div class="container">
            <h1 class="logo">John Doe</h1>
            <nav class="nav">
                <ul class="nav-list">
                    <li><a href="#hero" class="nav-link">Home</a></li>
                    <li><a href="#about" class="nav-link">About</a></li>
                    <li><a href="#projects" class="nav-link">Projects</a></li>
                    <li><a href="#experience" class="nav-link">Experience</a></li>
                    <li><a href="#contact" class="nav-link">Contact</a></li>
                </ul>
            </nav>
            <!-- Hamburger menu for mobile -->
            <div class="hamburger">
                <span class="bar"></span>
                <span class="bar"></span>
                <span class="bar"></span>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="hero" class="hero">
        <div class="container">
            <img src="https://via.placeholder.com/150" alt="Profile Picture" class="profile-pic">
            <h2>Hello, I'm John Doe</h2>
            <p class="profession">Web Developer</p>
            <p class="tagline">Building modern, responsive websites with passion and precision.</p>
            <a href="#contact" class="btn">Get in Touch</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about">
        <div class="container">
            <h2>About Me</h2>
            <p>I'm a passionate web developer with over 5 years of experience in creating dynamic and user-friendly websites. I specialize in front-end technologies like HTML, CSS, JavaScript, and frameworks such as React.</p>
            <h3>Skills</h3>
            <ul class="skills-list">
                <li>HTML5 & CSS3</li>
                <li>JavaScript (ES6+)</li>
                <li>React.js</li>
                <li>Responsive Design</li>
                <li>Git & Version Control</li>
            </ul>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="projects">
        <div class="container">
            <h2>Projects</h2>
            <div class="project-grid">
                <div class="project-card">
                    <img src="https://via.placeholder.com/300x200" alt="Project 1">
                    <h3>Project One</h3>
                    <p>A responsive e-commerce website built with React and Node.js.</p>
                    <a href="#" class="btn">View Project</a>
                </div>
                <div class="project-card">
                    <img src="https://via.placeholder.com/300x200" alt="Project 2">
                    <h3>Project Two</h3>
                    <p>A personal blog platform using WordPress and custom themes.</p>
                    <a href="#" class="btn">View Project</a>
                </div>
                <div class="project-card">
                    <img src="https://via.placeholder.com/300x200" alt="Project 3">
                    <h3>Project Three</h3>
                    <p>An interactive dashboard application with data visualization.</p>
                    <a href="#" class="btn">View Project</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Experience Section -->
    <section id="experience" class="experience">
        <div class="container">
            <h2>Experience & Education</h2>
            <div class="timeline">
                <div class="timeline-item">
                    <div class="timeline-content">
                        <h3>Senior Web Developer</h3>
                        <p>Tech Company Inc. | 2020 - Present</p>
                        <p>Led front-end development for multiple client projects.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="timeline-content">
                        <h3>Junior Developer</h3>
                        <p>Startup XYZ | 2018 - 2020</p>
                        <p>Assisted in building responsive web applications.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="timeline-content">
                        <h3>Bachelor's in Computer Science</h3>
                        <p>University of Example | 2014 - 2018</p>
                        <p>Focused on web technologies and software engineering.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <h2>Contact Me</h2>
            <form id="contact-form" class="contact-form">
                <input type="text" id="name" placeholder="Your Name" required>
                <input type="email" id="email" placeholder="Your Email" required>
                <textarea id="message" placeholder="Your Message" required></textarea>
                <button type="submit" class="btn">Send Message</button>
            </form>
            <div class="social-links">
                <a href="#" class="social-link">LinkedIn</a>
                <a href="#" class="social-link">GitHub</a>
                <a href="#" class="social-link">Twitter</a>
            </div>
        </div>
    </section>

    <!-- Link to JavaScript -->
    <script src="script.js"></script>
</body>
</html>
```

```css
/* style.css */

/* CSS Variables for colors */
:root {
    --primary: #007bff; /* Blue */
    --secondary: #6c757d; /* Gray */
    --background: #f8f9fa; /* Light gray */
    --text: #333333; /* Dark text */
    --white: #ffffff;
    --accent: #28a745; /* Green for accents */
}

/* Reset and base styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Roboto', sans-serif;
    background-color: var(--background);
    color: var(--text);
    line-height: 1.6;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Header */
.header {
    position: sticky;
    top: 0;
    background-color: var(--white);
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    z-index: 1000;
    transition: background-color 0.3s ease;
}

.header .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 20px;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
}

.nav-list {
    display: flex;
    list-style: none;
}

.nav-link {
    text-decoration: none;
    color: var(--text);
    padding: 10px 15px;
    transition: color 0.3s ease;
}

.nav-link:hover {
    color: var(--primary);
}

/* Hamburger menu */
.hamburger {
    display: none;
    flex-direction: column;
    cursor: pointer;
}

.bar {
    height: 3px;
    width: 25px;
    background-color: var(--text);
    margin: 4px 0;
    transition: 0.4s;
}

/* Hero Section */
.hero {
    background-color: var(--primary);
    color: var(--white);
    text-align: center;
    padding: 100px 20px;
}

.profile-pic {
    border-radius: 50%;
    width: 150px;
    height: 150px;
    object-fit: cover;
    margin-bottom: 20px;
}

.hero h2 {
    font-size: 2.5rem;
    margin-bottom: 10px;
}

.profession {
    font-size: 1.5rem;
    margin-bottom: 10px;
}

.tagline {
    font-size: 1.2rem;
    margin-bottom: 20px;
}

.btn {
    display: inline-block;
    background-color: var(--accent);
    color: var(--white);
    padding: 10px 20px;
    text-decoration: none;
    border-radius: 5px;
    transition: background-color 0.3s ease, transform 0.3s ease;
}

.btn:hover {
    background-color: darken(var(--accent), 10%);
    transform: scale(1.05);
}

/* About Section */
.about {
    padding: 80px 20px;
    background-color: var(--white);
}

.about h2 {
    text-align: center;
    margin-bottom: 30px;
}

.skills-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    list-style: none;
}

.skills-list li {
    background-color: var(--primary);
    color: var(--white);
    padding: 10px 20px;
    margin: 10px;
    border-radius: 5px;
    transition: transform 0.3s ease;
}

.skills-list li:hover {
    transform: translateY(-5px);
}

/* Projects Section */
.projects {
    padding: 80px 20px;
    background-color: var(--background);
}

.projects h2 {
    text-align: center;
    margin-bottom: 30px;
}

.project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
}

.project-card {
    background-color: var(--white);
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}

.project-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.project-card h3,
.project-card p {
    padding: 15px;
}

.project-card .btn {
    display: block;
    margin: 0 auto 15px;
    text-align: center;
    width: fit-content;
}

/* Experience Section */
.experience {
    padding: 80px 20px;
    background-color: var(--white);
}

.experience h2 {
    text-align: center;
    margin-bottom: 30px;
}

.timeline {
    position: relative;
    max-width: 800px;
    margin: 0 auto;
}

.timeline::before {
    content: '';
    position: absolute;
    width: 2px;
    background-color: var(--secondary);
    top: 0;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
}

.timeline-item {
    padding: 20px 40px;
    position: relative;
    width: 50%;
    left: 50%;
    margin-bottom: 20px;
}

.timeline-item:nth-child(even) {
    left: 0;
}

.timeline-content {
    background-color: var(--background);
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    position: relative;
}

.timeline-content::before {
    content: '';
    position: absolute;
    top: 20px;
    right: -15px;
    border: 8px solid transparent;
    border-left-color: var(--background);
}

.timeline-item:nth-child(even) .timeline-content::before {
    right: auto;
    left: -15px;
    border-left-color: transparent;
    border-right-color: var(--background);
}

/* Contact Section */
.contact {
    padding: 80px 20px;
    background-color: var(--background);
    text-align: center;
}

.contact-form {
    max-width: 600px;
    margin: 0 auto 30px;
    display: flex;
    flex-direction: column;
}

.contact-form input,
.contact-form textarea {
    margin-bottom: 15px;
    padding: 10px;
    border: 1px solid var(--secondary);
    border-radius: 5px;
    font-size: 1rem;
}

.contact-form button {
    cursor: pointer;
}

.social-links {
    display: flex;
    justify-content: center;
    gap: 20px;
}

.social-link {
    text-decoration: none;
    color: var(--primary);
    font-size: 1.2rem;
    transition: color 0.3s ease;
}

.social-link:hover {
    color: var(--accent);
}

/* Responsive Design */
@media (max-width: 768px) {
    .nav-list {
        display: none;
        flex-direction: column;
        position: absolute;
        top: 60px;
        left: 0;
        width: 100%;
        background-color: var(--white);
        box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    }

    .nav-list.active {
        display: flex;
    }

    .nav-link {
        padding: 15px;
        text-align: center;
    }

    .hamburger {
        display: flex;
    }

    .hamburger.active .bar:nth-child(1) {
        transform: rotate(-45deg) translate(-5px, 6px);
    }

    .hamburger.active .bar:nth-child(2) {
        opacity: 0;
    }

    .hamburger.active .bar:nth-child(3) {
        transform: rotate(45deg) translate(-5px, -6px);
    }

    .timeline::before {
        left: 20px;
    }

    .timeline-item {
        width: 100%;
        left: 0;
        padding-left: 60px;
        padding-right: 20px;
    }

    .timeline-item:nth-child(even) {
        left: 0;
    }

    .timeline-content::before {
        left: -15px;
        border-right-color: var(--background);
        border-left-color: transparent;
    }

    .timeline-item:nth-child(even) .timeline-content::before {
        left: -15px;
        border-right-color: var(--background);
        border-left-color: transparent;
    }
}
```

```javascript
// script.js

// Mobile navigation toggle
const hamburger = document.querySelector('.hamburger');
const navList = document.querySelector('.nav-list');

hamburger.addEventListener('click', () => {
    hamburger.classList.toggle('active');
    navList.classList.toggle('active');
});

// Close mobile menu when clicking a link
document.querySelectorAll('.nav-link').forEach(link => {
    link.addEventListener('click', () => {
        hamburger.classList.remove('active');
        navList.classList.remove('active');
    });
});

// Smooth scroll for nav links
document.querySelectorAll('.nav-link, .btn[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const targetId = this.getAttribute('href').substring(1);
        const targetElement = document.getElementById(targetId);
        if (targetElement) {
            targetElement.scrollIntoView({
                behavior: 'smooth'
            });
        }
    });
});

// Form validation
const contactForm = document.getElementById('contact-form');

contactForm.addEventListener('submit', (e) => {
    e.preventDefault();
    const name = document.getElementById('name').value.trim();
    const email = document.getElementById('email').value.trim();
    const message = document.getElementById('message').value.trim();

    if (!name || !email || !message) {
        alert('Please fill in all fields.');
        return;
    }

    if (!validateEmail(email)) {
        alert('Please enter a valid email address.');
        return;
    }

    // Simulate form submission (no actual backend)
    alert('Form submitted successfully!');
    contactForm.reset();
});

function validateEmail(email) {
    const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return re.test(email);
}
```
