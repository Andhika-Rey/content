# Web Project
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Advanced (Project-Based)
**Keywords:** project, portfolio, best practices, deployment, struktur folder, code organization

---

## 1. Pendahuluan

```
WEB PROJECT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pada pertemuan terakhir, kita akan mengintegrasikan semua yang        │
│  telah dipelajari untuk membangun PROYEK WEB LENGKAP.                  │
│                                                                         │
│  YANG SUDAH DIPELAJARI:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ HTML - Struktur dan semantik                               │   │
│  │  ✅ CSS - Styling, layout, responsive                          │   │
│  │  ✅ JavaScript - Logika, DOM, events                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami struktur folder proyek web                          │   │
│  │ • Menerapkan best practices dalam pengembangan                 │   │
│  │ • Membuat proyek portfolio personal                            │   │
│  │ • Memahami proses deployment                                   │   │
│  │ • Menggunakan tools development                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROYEK YANG AKAN DIBUAT:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Personal Portfolio Website                                     │   │
│  │  • Landing page dengan hero section                            │   │
│  │  • About me section                                            │   │
│  │  • Skills section                                              │   │
│  │  • Projects showcase                                           │   │
│  │  • Contact form                                                │   │
│  │  • Responsive design                                           │   │
│  │  • Interactive elements                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Struktur Folder Proyek

```
PROJECT STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR FOLDER:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  portfolio/                                                     │   │
│  │  ├── index.html              ← Halaman utama                   │   │
│  │  ├── about.html              ← (opsional) halaman terpisah     │   │
│  │  │                                                              │   │
│  │  ├── css/                    ← Folder CSS                      │   │
│  │  │   ├── style.css           ← Style utama                     │   │
│  │  │   ├── reset.css           ← CSS reset/normalize             │   │
│  │  │   └── responsive.css      ← Media queries (opsional)        │   │
│  │  │                                                              │   │
│  │  ├── js/                     ← Folder JavaScript               │   │
│  │  │   ├── main.js             ← Script utama                    │   │
│  │  │   └── utils.js            ← Helper functions (opsional)     │   │
│  │  │                                                              │   │
│  │  ├── images/                 ← Folder gambar                   │   │
│  │  │   ├── profile.jpg         ← Foto profil                     │   │
│  │  │   ├── project1.png        ← Screenshot proyek               │   │
│  │  │   └── icons/              ← Icons (jika ada)                │   │
│  │  │                                                              │   │
│  │  ├── fonts/                  ← Custom fonts (opsional)         │   │
│  │  │                                                              │   │
│  │  └── README.md               ← Dokumentasi proyek              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONVENSI PENAMAAN:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Lowercase: style.css, main.js                              │   │
│  │  ✅ Kebab-case: about-me.html, my-photo.jpg                    │   │
│  │  ✅ Deskriptif: contact-form.js, hero-background.jpg           │   │
│  │  ❌ Hindari spasi: my file.css → my-file.css                   │   │
│  │  ❌ Hindari karakter khusus: photo#1.jpg → photo-1.jpg         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. HTML Template

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Portfolio Andi - Web Developer">
    <meta name="keywords" content="web developer, portfolio, frontend">
    <meta name="author" content="Andi">
    
    <title>Andi | Web Developer</title>
    
    <!-- Favicon -->
    <link rel="icon" type="image/png" href="images/favicon.png">
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- CSS -->
    <link rel="stylesheet" href="css/reset.css">
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar">
        <div class="container">
            <a href="#" class="logo">Andi<span>.</span></a>
            <button class="nav-toggle" aria-label="Toggle menu">
                <span class="hamburger"></span>
            </button>
            <ul class="nav-menu">
                <li><a href="#home" class="nav-link">Home</a></li>
                <li><a href="#about" class="nav-link">About</a></li>
                <li><a href="#skills" class="nav-link">Skills</a></li>
                <li><a href="#projects" class="nav-link">Projects</a></li>
                <li><a href="#contact" class="nav-link">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <header id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <p class="hero-subtitle">Hello, I'm</p>
                <h1 class="hero-title">Andi Pratama</h1>
                <p class="hero-description">
                    A passionate <span class="highlight">Web Developer</span> 
                    creating modern and responsive websites.
                </p>
                <div class="hero-buttons">
                    <a href="#projects" class="btn btn-primary">View My Work</a>
                    <a href="#contact" class="btn btn-secondary">Contact Me</a>
                </div>
            </div>
            <div class="hero-image">
                <img src="images/profile.jpg" alt="Foto Andi">
            </div>
        </div>
    </header>

    <!-- About Section -->
    <section id="about" class="about">
        <div class="container">
            <h2 class="section-title">About Me</h2>
            <div class="about-content">
                <p>
                    Saya adalah mahasiswa Informatika semester 1 yang memiliki 
                    passion di bidang web development. Saya senang belajar 
                    teknologi baru dan membuat website yang menarik.
                </p>
                <div class="about-stats">
                    <div class="stat">
                        <span class="stat-number">5+</span>
                        <span class="stat-label">Projects</span>
                    </div>
                    <div class="stat">
                        <span class="stat-number">1</span>
                        <span class="stat-label">Year Experience</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="skills">
        <div class="container">
            <h2 class="section-title">My Skills</h2>
            <div class="skills-grid">
                <div class="skill-card">
                    <div class="skill-icon">🌐</div>
                    <h3>HTML5</h3>
                    <div class="skill-bar">
                        <div class="skill-progress" data-progress="90"></div>
                    </div>
                </div>
                <div class="skill-card">
                    <div class="skill-icon">🎨</div>
                    <h3>CSS3</h3>
                    <div class="skill-bar">
                        <div class="skill-progress" data-progress="85"></div>
                    </div>
                </div>
                <div class="skill-card">
                    <div class="skill-icon">⚡</div>
                    <h3>JavaScript</h3>
                    <div class="skill-bar">
                        <div class="skill-progress" data-progress="75"></div>
                    </div>
                </div>
                <div class="skill-card">
                    <div class="skill-icon">📱</div>
                    <h3>Responsive Design</h3>
                    <div class="skill-bar">
                        <div class="skill-progress" data-progress="80"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="projects">
        <div class="container">
            <h2 class="section-title">My Projects</h2>
            <div class="projects-grid">
                <article class="project-card">
                    <img src="images/project1.png" alt="Project 1" class="project-image">
                    <div class="project-content">
                        <h3 class="project-title">Todo App</h3>
                        <p class="project-description">
                            Aplikasi todo list dengan fitur add, edit, delete.
                        </p>
                        <div class="project-tech">
                            <span class="tech-tag">HTML</span>
                            <span class="tech-tag">CSS</span>
                            <span class="tech-tag">JavaScript</span>
                        </div>
                        <div class="project-links">
                            <a href="#" class="btn btn-small">Live Demo</a>
                            <a href="#" class="btn btn-small btn-outline">GitHub</a>
                        </div>
                    </div>
                </article>
                <!-- More project cards... -->
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title">Contact Me</h2>
            <form id="contactForm" class="contact-form">
                <div class="form-group">
                    <label for="name">Name</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="email">Email</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div class="form-group">
                    <label for="message">Message</label>
                    <textarea id="message" name="message" rows="5" required></textarea>
                </div>
                <button type="submit" class="btn btn-primary">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <p>&copy; 2024 Andi. All rights reserved.</p>
                <div class="social-links">
                    <a href="#" aria-label="GitHub">GitHub</a>
                    <a href="#" aria-label="LinkedIn">LinkedIn</a>
                    <a href="#" aria-label="Twitter">Twitter</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- JavaScript -->
    <script src="js/main.js"></script>
</body>
</html>
```

---

## 4. CSS Styles

```css
/* =====================
   CSS RESET
   ===================== */
*, *::before, *::after {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* =====================
   CSS VARIABLES
   ===================== */
:root {
    /* Colors */
    --color-primary: #3b82f6;
    --color-primary-dark: #2563eb;
    --color-secondary: #10b981;
    --color-text: #1f2937;
    --color-text-light: #6b7280;
    --color-bg: #ffffff;
    --color-bg-alt: #f3f4f6;
    --color-border: #e5e7eb;
    
    /* Typography */
    --font-family: 'Inter', sans-serif;
    --font-size-base: 1rem;
    --font-size-lg: 1.125rem;
    --font-size-xl: 1.25rem;
    --font-size-2xl: 1.5rem;
    --font-size-3xl: 2rem;
    --font-size-4xl: 2.5rem;
    
    /* Spacing */
    --spacing-xs: 0.5rem;
    --spacing-sm: 1rem;
    --spacing-md: 1.5rem;
    --spacing-lg: 2rem;
    --spacing-xl: 3rem;
    --spacing-2xl: 4rem;
    
    /* Border Radius */
    --radius-sm: 0.25rem;
    --radius-md: 0.5rem;
    --radius-lg: 1rem;
    --radius-full: 9999px;
    
    /* Shadows */
    --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
    --shadow-md: 0 4px 6px rgba(0,0,0,0.1);
    --shadow-lg: 0 10px 15px rgba(0,0,0,0.1);
    
    /* Transitions */
    --transition-fast: 150ms ease;
    --transition-normal: 300ms ease;
}

/* =====================
   BASE STYLES
   ===================== */
html {
    scroll-behavior: smooth;
}

body {
    font-family: var(--font-family);
    font-size: var(--font-size-base);
    line-height: 1.6;
    color: var(--color-text);
    background-color: var(--color-bg);
}

img {
    max-width: 100%;
    height: auto;
    display: block;
}

a {
    text-decoration: none;
    color: inherit;
}

ul {
    list-style: none;
}

/* =====================
   UTILITIES
   ===================== */
.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 var(--spacing-md);
}

.section-title {
    font-size: var(--font-size-3xl);
    text-align: center;
    margin-bottom: var(--spacing-xl);
}

.btn {
    display: inline-block;
    padding: var(--spacing-sm) var(--spacing-lg);
    border-radius: var(--radius-md);
    font-weight: 500;
    cursor: pointer;
    transition: var(--transition-fast);
    border: none;
}

.btn-primary {
    background-color: var(--color-primary);
    color: white;
}

.btn-primary:hover {
    background-color: var(--color-primary-dark);
}

.btn-secondary {
    background-color: transparent;
    border: 2px solid var(--color-primary);
    color: var(--color-primary);
}

.btn-secondary:hover {
    background-color: var(--color-primary);
    color: white;
}

.highlight {
    color: var(--color-primary);
}

/* =====================
   NAVBAR
   ===================== */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background-color: var(--color-bg);
    box-shadow: var(--shadow-sm);
    z-index: 1000;
}

.navbar .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 70px;
}

.logo {
    font-size: var(--font-size-xl);
    font-weight: 700;
}

.logo span {
    color: var(--color-primary);
}

.nav-menu {
    display: flex;
    gap: var(--spacing-lg);
}

.nav-link {
    font-weight: 500;
    transition: var(--transition-fast);
}

.nav-link:hover {
    color: var(--color-primary);
}

.nav-toggle {
    display: none;
}

/* =====================
   HERO SECTION
   ===================== */
.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 70px;
}

.hero .container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--spacing-xl);
    align-items: center;
}

.hero-subtitle {
    color: var(--color-text-light);
    font-size: var(--font-size-lg);
}

.hero-title {
    font-size: var(--font-size-4xl);
    margin: var(--spacing-xs) 0;
}

.hero-description {
    font-size: var(--font-size-lg);
    color: var(--color-text-light);
    margin-bottom: var(--spacing-lg);
}

.hero-buttons {
    display: flex;
    gap: var(--spacing-sm);
}

.hero-image img {
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-lg);
}

/* =====================
   SECTIONS
   ===================== */
section {
    padding: var(--spacing-2xl) 0;
}

.about, .skills, .contact {
    background-color: var(--color-bg-alt);
}

/* Skills Grid */
.skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: var(--spacing-lg);
}

.skill-card {
    background: var(--color-bg);
    padding: var(--spacing-lg);
    border-radius: var(--radius-md);
    box-shadow: var(--shadow-md);
    text-align: center;
}

.skill-icon {
    font-size: 2.5rem;
    margin-bottom: var(--spacing-sm);
}

.skill-bar {
    height: 8px;
    background: var(--color-border);
    border-radius: var(--radius-full);
    overflow: hidden;
    margin-top: var(--spacing-sm);
}

.skill-progress {
    height: 100%;
    background: var(--color-primary);
    border-radius: var(--radius-full);
    width: 0;
    transition: width 1s ease;
}

/* Projects Grid */
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: var(--spacing-lg);
}

.project-card {
    background: var(--color-bg);
    border-radius: var(--radius-md);
    overflow: hidden;
    box-shadow: var(--shadow-md);
    transition: var(--transition-normal);
}

.project-card:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-lg);
}

.project-image {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.project-content {
    padding: var(--spacing-md);
}

.project-tech {
    display: flex;
    gap: var(--spacing-xs);
    margin: var(--spacing-sm) 0;
}

.tech-tag {
    font-size: 0.75rem;
    padding: 4px 8px;
    background: var(--color-bg-alt);
    border-radius: var(--radius-sm);
}

/* Contact Form */
.contact-form {
    max-width: 600px;
    margin: 0 auto;
}

.form-group {
    margin-bottom: var(--spacing-md);
}

.form-group label {
    display: block;
    margin-bottom: var(--spacing-xs);
    font-weight: 500;
}

.form-group input,
.form-group textarea {
    width: 100%;
    padding: var(--spacing-sm);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    font-family: inherit;
    transition: var(--transition-fast);
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--color-primary);
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
}

/* Footer */
.footer {
    background: var(--color-text);
    color: white;
    padding: var(--spacing-lg) 0;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.social-links {
    display: flex;
    gap: var(--spacing-md);
}

.social-links a:hover {
    color: var(--color-primary);
}

/* =====================
   RESPONSIVE
   ===================== */
@media (max-width: 768px) {
    .nav-toggle {
        display: block;
        background: none;
        border: none;
        cursor: pointer;
    }
    
    .hamburger {
        display: block;
        width: 25px;
        height: 3px;
        background: var(--color-text);
        position: relative;
    }
    
    .hamburger::before,
    .hamburger::after {
        content: '';
        position: absolute;
        width: 25px;
        height: 3px;
        background: var(--color-text);
    }
    
    .hamburger::before { top: -8px; }
    .hamburger::after { top: 8px; }
    
    .nav-menu {
        display: none;
        position: absolute;
        top: 70px;
        left: 0;
        right: 0;
        background: var(--color-bg);
        flex-direction: column;
        padding: var(--spacing-md);
        box-shadow: var(--shadow-md);
    }
    
    .nav-menu.active {
        display: flex;
    }
    
    .hero .container {
        grid-template-columns: 1fr;
        text-align: center;
    }
    
    .hero-image {
        order: -1;
    }
    
    .hero-buttons {
        justify-content: center;
    }
    
    .footer-content {
        flex-direction: column;
        gap: var(--spacing-sm);
        text-align: center;
    }
}
```

---

## 5. JavaScript Code

```javascript
// =====================
// MAIN.JS
// =====================

// Wait for DOM to load
document.addEventListener('DOMContentLoaded', () => {
    // Initialize all features
    initNavbar();
    initSmoothScroll();
    initSkillBars();
    initContactForm();
    initScrollAnimations();
});

// =====================
// NAVBAR
// =====================
function initNavbar() {
    const navToggle = document.querySelector('.nav-toggle');
    const navMenu = document.querySelector('.nav-menu');
    const navLinks = document.querySelectorAll('.nav-link');
    
    // Toggle mobile menu
    navToggle.addEventListener('click', () => {
        navMenu.classList.toggle('active');
    });
    
    // Close menu when link clicked
    navLinks.forEach(link => {
        link.addEventListener('click', () => {
            navMenu.classList.remove('active');
        });
    });
    
    // Change navbar on scroll
    window.addEventListener('scroll', () => {
        const navbar = document.querySelector('.navbar');
        if (window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    });
    
    // Active link on scroll
    window.addEventListener('scroll', () => {
        const sections = document.querySelectorAll('section[id]');
        const scrollPos = window.scrollY + 100;
        
        sections.forEach(section => {
            const top = section.offsetTop;
            const height = section.offsetHeight;
            const id = section.getAttribute('id');
            const link = document.querySelector(`.nav-link[href="#${id}"]`);
            
            if (scrollPos >= top && scrollPos < top + height) {
                navLinks.forEach(l => l.classList.remove('active'));
                link?.classList.add('active');
            }
        });
    });
}

// =====================
// SMOOTH SCROLL
// =====================
function initSmoothScroll() {
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                const headerOffset = 70;
                const position = target.offsetTop - headerOffset;
                
                window.scrollTo({
                    top: position,
                    behavior: 'smooth'
                });
            }
        });
    });
}

// =====================
// SKILL BARS ANIMATION
// =====================
function initSkillBars() {
    const skillBars = document.querySelectorAll('.skill-progress');
    
    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                const progress = entry.target.dataset.progress;
                entry.target.style.width = progress + '%';
            }
        });
    }, { threshold: 0.5 });
    
    skillBars.forEach(bar => observer.observe(bar));
}

// =====================
// CONTACT FORM
// =====================
function initContactForm() {
    const form = document.querySelector('#contactForm');
    
    form.addEventListener('submit', async (e) => {
        e.preventDefault();
        
        // Get form data
        const formData = new FormData(form);
        const data = {
            name: formData.get('name'),
            email: formData.get('email'),
            message: formData.get('message')
        };
        
        // Validate
        if (!validateEmail(data.email)) {
            showMessage('Please enter a valid email', 'error');
            return;
        }
        
        // Show loading
        const submitBtn = form.querySelector('button[type="submit"]');
        const originalText = submitBtn.textContent;
        submitBtn.textContent = 'Sending...';
        submitBtn.disabled = true;
        
        try {
            // Simulate API call (replace with actual API)
            await new Promise(resolve => setTimeout(resolve, 1500));
            
            showMessage('Message sent successfully!', 'success');
            form.reset();
        } catch (error) {
            showMessage('Failed to send message. Please try again.', 'error');
        } finally {
            submitBtn.textContent = originalText;
            submitBtn.disabled = false;
        }
    });
}

function validateEmail(email) {
    const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return regex.test(email);
}

function showMessage(text, type) {
    // Create message element
    const message = document.createElement('div');
    message.className = `message message-${type}`;
    message.textContent = text;
    
    // Add to DOM
    document.body.appendChild(message);
    
    // Remove after delay
    setTimeout(() => {
        message.remove();
    }, 3000);
}

// =====================
// SCROLL ANIMATIONS
// =====================
function initScrollAnimations() {
    const elements = document.querySelectorAll(
        '.skill-card, .project-card, .about-content'
    );
    
    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('animate-in');
            }
        });
    }, { threshold: 0.1 });
    
    elements.forEach(el => {
        el.classList.add('animate-hidden');
        observer.observe(el);
    });
}
```

**Tambahan CSS untuk animasi:**

```css
/* Animation classes */
.animate-hidden {
    opacity: 0;
    transform: translateY(20px);
}

.animate-in {
    opacity: 1;
    transform: translateY(0);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

/* Message notification */
.message {
    position: fixed;
    bottom: 20px;
    right: 20px;
    padding: 15px 25px;
    border-radius: var(--radius-md);
    color: white;
    font-weight: 500;
    z-index: 9999;
    animation: slideIn 0.3s ease;
}

.message-success {
    background-color: var(--color-secondary);
}

.message-error {
    background-color: #ef4444;
}

@keyframes slideIn {
    from {
        transform: translateX(100%);
        opacity: 0;
    }
    to {
        transform: translateX(0);
        opacity: 1;
    }
}
```

---

## 6. Best Practices

```
BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HTML:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Gunakan semantic tags (<header>, <nav>, <main>, <section>)  │   │
│  │  ✅ Selalu sertakan alt untuk <img>                            │   │
│  │  ✅ Gunakan heading hierarchy (h1 → h2 → h3)                   │   │
│  │  ✅ Tambahkan meta tags untuk SEO                              │   │
│  │  ✅ Gunakan aria-label untuk accessibility                     │   │
│  │  ✅ Validasi HTML di validator.w3.org                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CSS:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Gunakan CSS variables untuk consistency                    │   │
│  │  ✅ Mobile-first approach                                      │   │
│  │  ✅ Gunakan BEM atau naming convention yang konsisten          │   │
│  │  ✅ Hindari !important                                         │   │
│  │  ✅ Gunakan shorthand properties                               │   │
│  │  ✅ Minify CSS untuk production                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JavaScript:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Gunakan const dan let, hindari var                         │   │
│  │  ✅ Gunakan === bukan ==                                       │   │
│  │  ✅ Event delegation untuk dynamic elements                    │   │
│  │  ✅ Pisahkan concerns (modular code)                           │   │
│  │  ✅ Handle errors dengan try-catch                             │   │
│  │  ✅ Gunakan async/await untuk asynchronous code                │   │
│  │  ✅ Comment code yang kompleks                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERFORMANCE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Optimize images (WebP, lazy loading)                       │   │
│  │  ✅ Minify CSS dan JavaScript                                  │   │
│  │  ✅ Gunakan CDN untuk external resources                       │   │
│  │  ✅ Letakkan <script> sebelum </body> atau gunakan defer       │   │
│  │  ✅ Reduce HTTP requests                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Deployment

```
DEPLOYMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPSI HOSTING GRATIS:                                                  │
│  ┌───────────────────┬─────────────────────────────────────────────┐   │
│  │    Platform       │  Keterangan                                 │   │
│  ├───────────────────┼─────────────────────────────────────────────┤   │
│  │ GitHub Pages      │  Gratis, langsung dari repo GitHub         │   │
│  │ Netlify           │  Gratis, CI/CD, custom domain              │   │
│  │ Vercel            │  Gratis, fokus frontend/Next.js            │   │
│  │ Cloudflare Pages  │  Gratis, cepat, unlimited bandwidth        │   │
│  └───────────────────┴─────────────────────────────────────────────┘   │
│                                                                         │
│  DEPLOY KE GITHUB PAGES:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Buat repository di GitHub                                   │   │
│  │  2. Push code ke repository                                     │   │
│  │     git init                                                    │   │
│  │     git add .                                                   │   │
│  │     git commit -m "Initial commit"                              │   │
│  │     git branch -M main                                          │   │
│  │     git remote add origin <url>                                 │   │
│  │     git push -u origin main                                     │   │
│  │                                                                  │   │
│  │  3. Settings → Pages → Source: main branch                      │   │
│  │  4. Website live di: username.github.io/repository              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEPLOY KE NETLIFY:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Login ke netlify.com                                        │   │
│  │  2. Drag & drop folder project ATAU connect GitHub repo         │   │
│  │  3. Website langsung live!                                      │   │
│  │  4. Custom domain bisa ditambahkan gratis                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHECKLIST SEBELUM DEPLOY:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ☐ Test di berbagai browser (Chrome, Firefox, Safari)          │   │
│  │  ☐ Test responsive di berbagai ukuran layar                    │   │
│  │  ☐ Check semua link berfungsi                                  │   │
│  │  ☐ Optimize images                                             │   │
│  │  ☐ Minify CSS dan JavaScript                                   │   │
│  │  ☐ Update meta tags dan title                                  │   │
│  │  ☐ Test form submission                                        │   │
│  │  ☐ Check console untuk errors                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Tools Development

```
TOOLS UNTUK WEB DEVELOPMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CODE EDITOR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Visual Studio Code (gratis, recommended)                    │   │
│  │    Extensions:                                                  │   │
│  │    - Live Server (auto refresh)                                │   │
│  │    - Prettier (code formatting)                                │   │
│  │    - ESLint (JavaScript linting)                               │   │
│  │    - Auto Rename Tag (HTML)                                    │   │
│  │    - CSS Peek                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BROWSER DEVTOOLS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • F12 atau Ctrl+Shift+I untuk membuka                         │   │
│  │  • Elements: inspect dan edit HTML/CSS                         │   │
│  │  • Console: debug JavaScript                                   │   │
│  │  • Network: monitor requests                                   │   │
│  │  • Device toolbar: test responsive                             │   │
│  │  • Lighthouse: performance audit                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERSION CONTROL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Git: version control system                                 │   │
│  │  • GitHub: hosting repository                                  │   │
│  │  Commands dasar:                                                │   │
│  │    git init           - inisialisasi repo                      │   │
│  │    git add .          - stage semua perubahan                  │   │
│  │    git commit -m "x"  - commit dengan pesan                    │   │
│  │    git push           - upload ke remote                       │   │
│  │    git pull           - download dari remote                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ONLINE TOOLS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • CodePen.io - prototype dan share code                       │   │
│  │  • Can I Use - cek browser support                             │   │
│  │  • Coolors.co - generate color palettes                        │   │
│  │  • Google Fonts - free fonts                                   │   │
│  │  • Unsplash.com - free images                                  │   │
│  │  • Figma.com - design mockups                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman Course

```
RANGKUMAN PEMROGRAMAN WEB 1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHAPTER 1-3: HTML                                                     │
│  • Struktur dasar dokumen HTML                                        │
│  • Tags, elements, attributes                                         │
│  • Semantic HTML5                                                     │
│  • Forms dan Tables                                                   │
│                                                                         │
│  CHAPTER 4-6: CSS                                                      │
│  • Selectors, properties, values                                      │
│  • Box model, typography, colors                                      │
│  • Flexbox dan CSS Grid                                               │
│  • Responsive design dan media queries                                │
│                                                                         │
│  CHAPTER 7-9: JavaScript                                               │
│  • Variables, data types, operators                                   │
│  • Conditions, loops, functions                                       │
│  • DOM manipulation                                                   │
│  • Event handling                                                     │
│                                                                         │
│  CHAPTER 10: Web Project                                               │
│  • Struktur folder proyek                                             │
│  • Best practices                                                     │
│  • Deployment                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NEXT STEPS:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Lanjutkan belajar:                                             │   │
│  │  • CSS Framework (Bootstrap, Tailwind)                         │   │
│  │  • JavaScript modern (ES6+, async/await)                       │   │
│  │  • Frontend framework (React, Vue, Angular)                    │   │
│  │  • Backend basics (Node.js, PHP)                               │   │
│  │  • Database (MySQL, MongoDB)                                   │   │
│  │  • API dan REST                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIPS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Practice, practice, practice!                               │   │
│  │  • Build real projects                                         │   │
│  │  • Contribute to open source                                   │   │
│  │  • Join developer communities                                  │   │
│  │  • Never stop learning!                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan Akhir

### Project: Personal Portfolio
Buat website portfolio personal dengan ketentuan:

1. **Minimum 5 section**: Hero, About, Skills, Projects, Contact
2. **Responsive**: Mobile, Tablet, Desktop
3. **Interactive**: Navigation, smooth scroll, animations
4. **Form**: Contact form dengan validasi
5. **Deploy**: Publish ke GitHub Pages atau Netlify

### Kriteria Penilaian

| Aspek | Bobot |
|-------|-------|
| Struktur HTML semantik | 20% |
| CSS styling & responsiveness | 25% |
| JavaScript interactivity | 25% |
| Best practices & clean code | 15% |
| Deployment | 15% |

---

## 11. Referensi

1. MDN Web Docs. "Learn Web Development."
2. FreeCodeCamp. "Responsive Web Design Certification."
3. JavaScript.info. "The Modern JavaScript Tutorial."
4. CSS-Tricks. "A Complete Guide to Flexbox/Grid."
5. GitHub Pages Documentation.

---

## 12. Penutup

```
SELAMAT!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Anda telah menyelesaikan mata kuliah PEMROGRAMAN WEB 1!              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │     ⭐ Terus berlatih dan membangun proyek nyata! ⭐          │   │
│  │                                                                 │   │
│  │     "The only way to learn programming is by programming."     │   │
│  │                                          - Brian Kernighan     │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Semoga ilmu yang didapat bermanfaat.                                  │
│  Sampai jumpa di mata kuliah PEMROGRAMAN WEB 2!                        │
│                                                                         │
│  -- Eko Budi Setiawan, S.Kom., M.T.                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
