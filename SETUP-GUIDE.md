# Portfolio Website - Complete Documentation

## 📁 Project Structure

```
portfolio/
├── index.html              # Home page with hero section
├── work.html               # Portfolio showcase with project grid
├── about.html              # About page with bio and services
├── contact.html            # Contact form with Formspree integration
├── impressum.html          # Legal notice (German Impressum)
├── datenschutz.html        # Privacy policy (German DSGVO)
├── robots.txt              # SEO robots file
├── README.md               # Project documentation
├── .gitignore             # Git ignore rules
├── css/
│   └── style.css          # Main stylesheet (3,500+ lines)
├── js/
│   └── main.js            # Mobile menu functionality
└── images/
    └── README.md          # Image guidelines
```

## 🎨 Design System

### Color Palette (Scandinavian-Inspired)

All colors are defined as CSS variables and can be easily changed:

```css
--color-primary: #2d2d2d;       /* Dark gray for text/buttons */
--color-secondary: #6b6b6b;     /* Medium gray for secondary text */
--color-accent: #8a7968;        /* Warm taupe accent */
--color-bg-primary: #fafafa;    /* Off-white background */
--color-bg-secondary: #ffffff;  /* Pure white backgrounds */
--color-bg-tertiary: #f5f5f5;   /* Light gray backgrounds */
--color-border: #e8e8e8;        /* Subtle borders */
```

### Typography

**Fonts:**
- Headings: Crimson Text (serif) - Google Fonts
- Body: Inter (sans-serif) - Google Fonts

**Scale:**
- Hero Title: 3rem - 5.5rem (responsive)
- H1: 2.5rem - 4rem
- H2: 2rem - 3rem
- H3: 1.5rem - 2rem
- Body: 1.125rem
- Small: 0.95rem

### Spacing System

Consistent spacing using CSS variables:
- xs: 0.5rem (8px)
- sm: 1rem (16px)
- md: 2rem (32px)
- lg: 4rem (64px)
- xl: 6rem (96px)
- 2xl: 8rem (128px)
- 3xl: 12rem (192px)

## 🚀 Deployment Instructions

### Cloudflare Pages (Recommended)

1. **Create GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin your-repo-url
   git push -u origin main
   ```

2. **Deploy to Cloudflare**
   - Go to dash.cloudflare.com
   - Navigate to Pages
   - Click "Create a project"
   - Connect your GitHub repository
   - Build settings:
     * Build command: (leave empty)
     * Build output directory: /
     * Root directory: /
   - Click "Save and Deploy"

3. **Your site is live!**
   - Access at: your-project.pages.dev
   - Add custom domain in Cloudflare settings

### Alternative Hosting Options

**Netlify:**
- Drag and drop the portfolio folder to netlify.com/drop
- Or connect GitHub repository with same settings as Cloudflare

**GitHub Pages:**
```bash
# In your repository settings, enable GitHub Pages
# Select source: main branch, / (root)
```

**Vercel:**
- Import project from GitHub
- No build configuration needed

## ✏️ Customization Guide

### 1. Update Site Content

**Logo/Brand Name:**
Edit in each HTML file:
```html
<a href="index.html" class="logo">Portfolio</a>
```

**Hero Section (index.html):**
```html
<h1 class="hero-title">Crafting elegant digital experiences</h1>
<p class="subheading">Your custom description here...</p>
```

**Client Names:**
```html
<div class="client-name">Your Client Name</div>
```

### 2. Change Color Scheme

Edit `css/style.css` - lines 5-20:

**Example: Dark Mode**
```css
:root {
  --color-primary: #ffffff;
  --color-secondary: #cccccc;
  --color-accent: #8a7968;
  --color-bg-primary: #1a1a1a;
  --color-bg-secondary: #242424;
  --color-text-primary: #ffffff;
  --color-text-secondary: #cccccc;
}
```

**Example: Vibrant**
```css
:root {
  --color-primary: #1a1a1a;
  --color-accent: #ff6b6b;     /* Coral red */
  --color-bg-primary: #fff5f5;  /* Light pink */
}
```

### 3. Replace Placeholder Images

**Current:** SVG placeholders are used
**To replace:**

```html
<!-- Old -->
<div class="hero-image-container">
  <svg viewBox="0 0 400 500">...</svg>
</div>

<!-- New -->
<div class="hero-image-container">
  <img src="images/hero-image.jpg" alt="Your description" loading="lazy">
</div>
```

**Recommended image sizes:**
- Hero image: 800x1000px (4:5)
- Work images: 1600x1000px (16:10)
- About image: 600x800px (3:4)

### 4. Set Up Contact Form

**Formspree Setup:**
1. Go to formspree.io
2. Sign up and create a new form
3. Copy your form ID
4. In `contact.html`, replace:
   ```html
   action="https://formspree.io/f/YOUR_FORMSPREE_ID"
   ```

**hCaptcha Setup:**
1. Go to hcaptcha.com
2. Register and add your site
3. Copy site key
4. In `contact.html`, replace:
   ```html
   data-sitekey="YOUR_HCAPTCHA_SITE_KEY"
   ```

### 5. Update Legal Pages

**Impressum (impressum.html):**
- Company/business name
- Your name
- Address
- Phone number
- Email
- VAT ID (if applicable)

**Datenschutzerklärung (datenschutz.html):**
- Update contact information
- Add/remove sections based on tools you use
- Ensure GDPR compliance

### 6. Modify Navigation

Add or remove menu items in each HTML file:

```html
<nav>
  <ul>
    <li><a href="work.html">Work</a></li>
    <li><a href="about.html">About</a></li>
    <li><a href="services.html">Services</a></li> <!-- New page -->
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

## 📱 Responsive Breakpoints

The site uses these breakpoints:
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

Adjust in `css/style.css` starting at line 800:
```css
@media (max-width: 768px) {
  /* Mobile styles */
}
```

## 🎯 SEO Optimization

### 1. Update Meta Tags

In each HTML file's `<head>`:
```html
<meta name="description" content="Your custom description">
<title>Your Page Title - Your Brand</title>
```

### 2. Add Open Graph Tags

```html
<meta property="og:title" content="Your Site Title">
<meta property="og:description" content="Your description">
<meta property="og:image" content="https://yoursite.com/images/og-image.jpg">
<meta property="og:url" content="https://yoursite.com">
```

### 3. Create Sitemap

Create `sitemap.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yoursite.com/</loc>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://yoursite.com/work.html</loc>
    <priority>0.8</priority>
  </url>
  <!-- Add more URLs -->
</urlset>
```

### 4. Update robots.txt

Already included - just update your domain:
```
Sitemap: https://yourdomain.com/sitemap.xml
```

## 🎨 Advanced Customization

### Change Fonts

1. Visit [Google Fonts](https://fonts.google.com/)
2. Select fonts and copy the `<link>` tag
3. Replace in all HTML files
4. Update CSS variables:

```css
:root {
  --font-serif: 'Playfair Display', serif;
  --font-sans: 'Montserrat', sans-serif;
}
```

### Add Animations

The CSS includes transition variables:
```css
--transition-fast: 0.2s ease;
--transition-normal: 0.3s ease;
--transition-slow: 0.5s ease;
```

Add custom animations:
```css
.custom-element {
  transition: all var(--transition-normal);
}

.custom-element:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-medium);
}
```

### Modify Layout

Grid layouts are easy to adjust:
```css
.work-grid {
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  /* Change minmax value to adjust column width */
}
```

## 🔧 Technical Details

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS Grid and Flexbox support required
- No IE11 support

### Performance
- No JavaScript frameworks = fast load times
- Minimal CSS (~15KB unminified)
- Optimize images for production
- Consider lazy loading for images

### Accessibility
- Semantic HTML5
- ARIA labels on interactive elements
- Keyboard navigation support
- Color contrast ratios meet WCAG AA standards

## 📝 Common Customizations

### Add a Services Page

1. Duplicate `about.html`
2. Rename to `services.html`
3. Update content
4. Add to navigation in all files

### Add Blog Section

1. Create `blog.html` listing page
2. Create individual blog post pages
3. Use the same structure as work items

### Change Button Styles

In `css/style.css`:
```css
.btn-primary {
  background-color: var(--color-accent);
  border-radius: var(--border-radius-lg);
  /* Modify as needed */
}
```

### Update Footer

Edit in each HTML file:
```html
<footer>
  <div class="container">
    <div class="footer-content">
      <p class="footer-text">&copy; 2024 Your Name</p>
      <!-- Add social links, etc. -->
    </div>
  </div>
</footer>
```

## 🐛 Troubleshooting

**Mobile menu not working:**
- Check that `js/main.js` is linked
- Verify browser console for errors

**Fonts not loading:**
- Check Google Fonts link in `<head>`
- Verify internet connection (fonts load from CDN)

**Form not submitting:**
- Verify Formspree ID is correct
- Check hCaptcha configuration
- Review browser console for errors

**Images not displaying:**
- Check file paths (case-sensitive)
- Verify images are in `/images/` folder
- Check file formats (jpg, png, webp, svg)

## 📚 Resources

- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Google Fonts](https://fonts.google.com/)
- [Formspree Documentation](https://help.formspree.io/)
- [hCaptcha Documentation](https://docs.hcaptcha.com/)
- [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)

## 📄 License

This template is free to use for personal and commercial projects.

---

**Questions?** Check the inline comments in the CSS and HTML files for detailed explanations.

**Happy building! 🚀**
