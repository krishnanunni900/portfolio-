# Portfolio Website - Krishnanunni U

A modern, minimalist portfolio website designed for a designer internship application. Inspired by clean, sophisticated design portfolios.

## Features

- ✨ Clean, minimalist design
- 📱 Fully responsive (mobile, tablet, desktop)
- 🎨 Smooth animations and transitions
- 🚀 Easy to customize
- 🌙 Dark theme aesthetic
- 📊 Animated statistics counter
- 💼 Project showcase section

## Quick Start

1. **Open the website:**
   - Simply double-click `index.html` to open in your browser
   - Or use a live server (VS Code Live Server extension recommended)

2. **Customize the content:**
   - Open `index.html` in any text editor
   - Replace placeholder content with your information
   - Update project details, skills, and contact info

## Customization Guide

### 1. Personal Information

In `index.html`, find and replace:

```html
<!-- Name -->
<span class="reveal">Krishnanunni U</span>

<!-- Role/Title -->
<span class="reveal">An MCA graduate and aspiring designer</span>

<!-- About Section -->
<p>I'm an MCA graduate with a passion for design and technology...</p>
```

### 2. Update Email

In `index.html`, find:
```
html
<a href="mailto:your.email@example.com" class="contact-email">
    <span class="email-address">your.email@example.com</span>
</a>
```

Replace `your.email@example.com` with your actual email.

### 3. Update Social Links

In `index.html`, find the social links section and replace `#` with your actual profile URLs:

```
html
<a href="YOUR_LINKEDIN_URL" class="social-link" aria-label="LinkedIn">
<a href="YOUR_DRIBBBLE_URL" class="social-link" aria-label="Dribbble">
<a href="YOUR_BEHANCE_URL" class="social-link" aria-label="Behance">
<a href="YOUR_TWITTER_URL" class="social-link" aria-label="Twitter">
```

### 4. Update Projects

In the Projects section, replace placeholder projects:

```
html
<article class="project-card">
    <div class="project-image">
        <!-- Replace with actual project image -->
        <img src="path-to-your-image.jpg" alt="Project Name">
    </div>
    <div class="project-info">
        <h3>Project Title</h3>
        <p>Brief description of the project...</p>
        <div class="project-tags">
            <span>UI Design</span>
            <span>Figma</span>
        </div>
        <a href="LINK_TO_PROJECT">View Project →</a>
    </div>
</article>
```

### 5. Add Project Images

1. Create an `images` folder in the portfolio directory
2. Add your project images there
3. Update the `src` attribute in the project cards

### 6. Update Skills

In the Skills section, modify the skill lists:

```
html
<ul class="skill-list">
    <li>UI Design</li>
    <li>Your New Skill</li>
</ul>
```

### 7. Customize Colors (Optional)

In `style.css`, modify the CSS variables:

```
css
:root {
    --bg-primary: #0a0a0a;      /* Background color */
    --text-primary: #ffffff;     /* Main text color */
    --text-secondary: #a0a0a0;   /* Secondary text */
    --accent: #e0e0e0;           /* Accent color */
    --border: #2a2a2a;           /* Border color */
}
```

## Project Structure

```
portfolio/
├── index.html      # Main HTML file
├── style.css       # Styles
├── script.js       # JavaScript for animations
├── README.md       # This file
└── images/         # Project images (create this folder)
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Deployment

### Option 1: GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Select main branch and save

### Option 2: Netlify (Free)
1. Go to netlify.com
2. Drag and drop your portfolio folder
3. Your site is live!

### Option 3: Vercel (Free)
1. Install Vercel CLI or use their dashboard
2. Connect your GitHub repository
3. Deploy automatically

## Tips for Designer Internship Application

1. **Keep it simple** - Less is more
2. **Show your best work** - Quality over quantity
3. **Make it mobile-friendly** - Recruiters check on phones
4. **Easy contact** - Remove barriers to reaching you
5. **Update regularly** - Keep content fresh
6. **Test everywhere** - Check on different devices

## Credits

- Design inspiration: azumbrunnen.me
- Font: Inter (Google Fonts)
- Icons: Inline SVGs

## License

This template is free to use for your personal portfolio.

---

Made with ❤️ for Krishnanunni U's designer career
