# Customization Examples

This file provides code snippets and examples for common customizations.

## 1. Adding Your Personal Info

### Update Hero Section
```html
<!-- In index.html, find and update: -->
<h1 class="hero-title">Hi, I'm [YOUR_NAME]</h1>
<p class="hero-subtitle">[YOUR_TITLE] | [YOUR_FOCUS]</p>
<p class="hero-description">
    [YOUR_PROFESSIONAL_SUMMARY]
</p>
```

### Example:
```html
<h1 class="hero-title">Hi, I'm Bhavya</h1>
<p class="hero-subtitle">Full Stack Web Developer | Open to Opportunities</p>
<p class="hero-description">
    Passionate about creating responsive, user-friendly web applications. 
    Specialized in React, Node.js, and modern web technologies.
</p>
```

## 2. Color Customization

### Change Primary Color Scheme
Edit `css/styles.css` line 9-20:

```css
:root {
    --primary-color: #667eea;      /* Change this */
    --secondary-color: #764ba2;    /* And this */
    --text-color: #333;
    --light-bg: #f5f7fa;
    --dark-bg: #1a1a1a;
    --white: #ffffff;
    --border-color: #e0e0e0;
    --success-color: #10b981;
    --error-color: #ef4444;
}
```

### Color Palette Examples:

**Modern Blue:**
```css
--primary-color: #3498db;
--secondary-color: #2980b9;
```

**Professional Purple:**
```css
--primary-color: #9b59b6;
--secondary-color: #8e44ad;
```

**Tech Green:**
```css
--primary-color: #27ae60;
--secondary-color: #229954;
```

**Coral Orange:**
```css
--primary-color: #e74c3c;
--secondary-color: #c0392b;
```

## 3. Adding a New Project

```html
<div class="project-card">
    <div class="project-image">
        <img src="assets/images/your-project.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Your Project Title</h3>
        <p>
            Brief description of what your project does, 
            the problem it solves, and key features.
        </p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
            <span>Technology 3</span>
        </div>
        <div class="project-links">
            <a href="https://github.com/username/project-name" class="btn-small">GitHub</a>
            <a href="https://project-demo-link.com" class="btn-small">Live Demo</a>
        </div>
    </div>
</div>
```

## 4. Adding a New Skill Category

```html
<div class="skill-category">
    <h3>Database Management</h3>
    <div class="skill-list">
        <span class="skill-badge">MySQL</span>
        <span class="skill-badge">PostgreSQL</span>
        <span class="skill-badge">MongoDB</span>
    </div>
</div>
```

## 5. Adding Education

```html
<div class="timeline-item">
    <div class="timeline-dot"></div>
    <div class="timeline-content">
        <h3>Your Degree Title</h3>
        <p class="institution">University Name | Year - Year</p>
        <p class="details">
            Major: Your Major<br>
            CGPA: Your GPA<br>
            <strong>Achievements:</strong> Award or achievement details
        </p>
    </div>
</div>
```

## 6. Adding a Certification

```html
<div class="cert-card">
    <div class="cert-icon">🏆</div>
    <h3>Certification Name</h3>
    <p class="cert-org">Platform/Organization | Year</p>
    <p class="cert-desc">
        Brief description of what you learned or the skills you gained.
    </p>
</div>
```

## 7. Update Contact Information

### Email
```html
<a href="mailto:your-email@example.com">your-email@example.com</a>
```

### Phone
```html
<a href="tel:+91-9XXXXXXXXX">+91-9XXXXXXXXX</a>
```

### Social Links
```html
<a href="https://linkedin.com/in/your-username" target="_blank" class="social-icon">LinkedIn</a>
<a href="https://github.com/your-username" target="_blank" class="social-icon">GitHub</a>
<a href="https://twitter.com/your-username" target="_blank" class="social-icon">Twitter</a>
<a href="https://portfolio.com" target="_blank" class="social-icon">Website</a>
```

## 8. CSS Customizations

### Change Font Family
In `styles.css`, update line 21:
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
/* or use Google Fonts */
font-family: 'Inter', 'Poppins', 'Roboto', sans-serif;
```

### Increase/Decrease Font Size
```css
.hero-title {
    font-size: 60px;  /* Change this value */
}

.section-title {
    font-size: 42px;  /* Change this value */
}
```

### Change Button Styles
```css
.btn {
    padding: 12px 30px;  /* Adjust padding */
    border-radius: 5px;  /* Adjust roundness */
    font-weight: 600;    /* Adjust weight */
}
```

### Modify Shadows
```css
--shadow: 0 2px 10px rgba(0, 0, 0, 0.1);      /* Regular shadow */
--shadow-lg: 0 10px 30px rgba(0, 0, 0, 0.15); /* Large shadow */
```

## 9. JavaScript Customizations

### Add Scroll to Top Button
Add HTML:
```html
<button id="scrollToTop" class="scroll-to-top">↑</button>
```

Add to `script.js`:
```javascript
const scrollToTopBtn = document.getElementById('scrollToTop');

window.addEventListener('scroll', () => {
    if (window.scrollY > 300) {
        scrollToTopBtn.style.display = 'block';
    } else {
        scrollToTopBtn.style.display = 'none';
    }
});

scrollToTopBtn.addEventListener('click', () => {
    window.scrollTo({ top: 0, behavior: 'smooth' });
});
```

### Add Google Analytics
```html
<!-- Add before closing </head> tag -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

## 10. Form Customization

### Add More Form Fields
```html
<div class="form-group">
    <label for="budget">Budget</label>
    <select id="budget" name="budget">
        <option value="">Select budget</option>
        <option value="low">Low - $500</option>
        <option value="medium">Medium - $5000</option>
        <option value="high">High - $10000+</option>
    </select>
</div>
```

## 11. Adding Dark Mode

### CSS for Dark Mode
```css
@media (prefers-color-scheme: dark) {
    :root {
        --text-color: #f0f0f0;
        --light-bg: #222222;
        --white: #1a1a1a;
    }
}
```

### Toggle Dark Mode with JS
```javascript
const darkModeToggle = document.getElementById('darkModeToggle');
darkModeToggle.addEventListener('click', () => {
    document.body.classList.toggle('dark-mode');
    localStorage.setItem('darkMode', document.body.classList.contains('dark-mode'));
});
```

## 12. Animation Customizations

### Slow Down Animations
In `css/styles.css`, change transition speed:
```css
--transition: all 0.3s ease;  /* Change 0.3s to slower value */
--transition: all 0.6s ease;  /* Slower animation */
```

### Change Animation Direction
```css
@keyframes slideInUp {
    from {
        opacity: 0;
        transform: translateY(30px);  /* Change direction here */
    }
}
```

## 13. Mobile Menu Customization

### Change Hamburger Style
In `css/styles.css`, modify:
```css
.bar {
    width: 25px;        /* Width of bar */
    height: 3px;        /* Thickness */
    margin: 5px 0;      /* Spacing between bars */
}
```

## 14. Add Testimonials Section

```html
<section id="testimonials" class="testimonials">
    <div class="container">
        <h2 class="section-title">Testimonials</h2>
        <div class="testimonials-grid">
            <div class="testimonial-card">
                <p class="testimonial-text">
                    "Great work and very responsive to feedback!"
                </p>
                <p class="testimonial-author">- Client Name, Company</p>
            </div>
        </div>
    </div>
</section>
```

## 15. SEO Customization

Update `index.html` head section:
```html
<meta name="description" content="Your professional portfolio describing who you are">
<meta name="keywords" content="web developer, portfolio, skills, projects">
<meta name="author" content="Your Name">
<meta property="og:title" content="Your Portfolio">
<meta property="og:description" content="Your description">
<meta property="og:image" content="assets/images/profile.jpg">
```

---

## Best Practices

1. **Always backup** your files before making major changes
2. **Test changes** in all browsers (Chrome, Firefox, Safari, Edge)
3. **Check mobile view** after each significant change
4. **Optimize images** before uploading
5. **Keep consistency** with colors and styling throughout
6. **Use meaningful names** for custom classes and IDs
7. **Comment your code** for future reference
8. **Validate HTML/CSS** regularly

---

For more information, see README.md or QUICK_START.md
