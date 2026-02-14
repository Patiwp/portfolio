# Portfolio Website

A minimal, elegant portfolio website built with plain HTML and CSS. Inspired by Scandinavian design principles with large serif typography, lots of whitespace, and a neutral color palette.

## Features

- **Zero Dependencies**: Pure HTML + CSS, no frameworks or build tools
- **Fully Responsive**: Mobile-first design that works on all devices
- **Easy Customization**: CSS variables for quick theme changes
- **Production Ready**: Deploy directly to Cloudflare Pages with no build step
- **Accessible**: Semantic HTML and ARIA labels
- **German Legal Pages**: Includes Impressum and Datenschutzerklärung

## Folder Structure

```
portfolio/
├── index.html              # Home page with hero section
├── work.html               # Portfolio/work showcase
├── about.html              # About page
├── contact.html            # Contact form page
├── impressum.html          # Legal notice (German)
├── datenschutz.html        # Privacy policy (German)
├── css/
│   └── style.css           # Main stylesheet with CSS variables
├── js/
│   └── main.js             # JavaScript for mobile menu
└── images/                 # Place your images here
```

## Quick Start

1. **Clone or download** this repository
2. **Replace placeholder content** with your own
3. **Add your images** to the `images/` folder
4. **Customize colors** in `css/style.css` (see CSS Variables section)
5. **Deploy** to Cloudflare Pages or any static host

## Deployment to Cloudflare Pages

1. Push your code to a GitHub repository
2. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
3. Go to **Pages** > **Create a project**
4. Connect your GitHub repository
5. Configure build settings:
   - **Build command**: Leave empty (no build needed)
   - **Build output directory**: `/`
   - **Root directory**: `/`
6. Click **Save and Deploy**

Your site will be live at `your-project.pages.dev`

## Customization Guide

### Changing Colors and Typography

All design tokens are defined as CSS variables in `css/style.css`. Edit the `:root` section at the top of the file:

```css
:root {
  /* Color Palette */
  --color-primary: #2d2d2d;
  --color-secondary: #6b6b6b;
  --color-accent: #8a7968;
  --color-bg-primary: #fafafa;
  /* ... more colors */
  
  /* Typography */
  --font-serif: 'Crimson Text', 'Georgia', serif;
  --font-sans: 'Inter', sans-serif;
  /* ... more typography */
  
  /* Spacing */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  /* ... more spacing */
}
```

### Updating Content

**Home Page (index.html)**:
- Update the hero title and subheading
- Replace client names in the logo strip
- Replace SVG placeholders with actual images

**Work Page (work.html)**:
- Add/remove project items in the `.work-grid`
- Replace placeholder SVGs with project images
- Update project titles and descriptions

**About Page (about.html)**:
- Update your bio and story
- List your services
- Add your achievements/recognition

**Contact Page (contact.html)**:
- Replace `YOUR_FORMSPREE_ID` with your Formspree form ID
- Replace `YOUR_HCAPTCHA_SITE_KEY` with your hCaptcha site key
- Update the contact email address

**Legal Pages**:
- Fill in your business details in `impressum.html`
- Update contact information in `datenschutz.html`

### Adding Real Images

Replace the SVG placeholders with your own images:

1. Save your images to the `images/` folder
2. Update the HTML:

```html
<!-- Before (SVG placeholder) -->
<div class="hero-image-container">
  <svg viewBox="0 0 400 500">...</svg>
</div>

<!-- After (real image) -->
<div class="hero-image-container">
  <img src="images/your-image.jpg" alt="Description">
</div>
```

### Setting Up Formspree

1. Go to [formspree.io](https://formspree.io/) and create an account
2. Create a new form
3. Copy your form ID (looks like `xyzabc123`)
4. In `contact.html`, replace:
   ```html
   <form action="https://formspree.io/f/YOUR_FORMSPREE_ID" method="POST">
   ```
   with:
   ```html
   <form action="https://formspree.io/f/xyzabc123" method="POST">
   ```

### Setting Up hCaptcha

1. Go to [hcaptcha.com](https://www.hcaptcha.com/) and create an account
2. Add a new site
3. Copy your site key
4. In `contact.html`, replace:
   ```html
   <div class="h-captcha" data-sitekey="YOUR_HCAPTCHA_SITE_KEY"></div>
   ```
   with:
   ```html
   <div class="h-captcha" data-sitekey="your-actual-site-key"></div>
   ```

### Changing Fonts

The site uses Google Fonts by default:
- **Serif**: Crimson Text (headings)
- **Sans-serif**: Inter (body text)

To change fonts:

1. Go to [Google Fonts](https://fonts.google.com/)
2. Select your fonts
3. Copy the `<link>` tag
4. Replace the font link in each HTML file's `<head>`
5. Update the CSS variables in `style.css`:

```css
:root {
  --font-serif: 'Your Serif Font', serif;
  --font-sans: 'Your Sans Font', sans-serif;
}
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## Performance Tips

1. **Optimize images**: Use tools like [TinyPNG](https://tinypng.com/) or [Squoosh](https://squoosh.app/)
2. **Use WebP format**: For better compression while maintaining quality
3. **Lazy load images**: Add `loading="lazy"` to image tags
4. **Minify CSS**: Use a CSS minifier before production deployment (optional)

## Accessibility

The site follows accessibility best practices:
- Semantic HTML5 elements
- ARIA labels for interactive elements
- Sufficient color contrast ratios
- Keyboard navigation support
- Responsive font sizes

## License

This template is free to use for personal and commercial projects.

## Support

For questions or issues, please refer to the code comments or create an issue in the repository.

---

**Built with ❤️ using plain HTML and CSS**
