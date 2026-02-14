# Quick Start Checklist

Use this checklist to customize your portfolio website step by step.

## ✅ Essential Setup (5-10 minutes)

- [ ] **Replace logo/brand name**
  - Edit `<a class="logo">Portfolio</a>` in all HTML files
  
- [ ] **Update hero content** (index.html)
  - Line 45: Change hero title
  - Line 46: Update subheading text
  
- [ ] **Change client names** (index.html)
  - Lines 73-78: Replace with your actual clients
  
- [ ] **Update about page** (about.html)
  - Lines 52-65: Write your bio
  - Lines 67-72: List your services
  - Lines 74-77: Add your recognition/awards
  
- [ ] **Configure contact form** (contact.html)
  - Line 49: Add your Formspree ID
  - Line 87: Add your hCaptcha site key
  - Line 96: Update email address
  
- [ ] **Update legal pages**
  - impressum.html: Add your business details (lines 45-80)
  - datenschutz.html: Add your contact info (line 154)

## 🎨 Design Customization (10-15 minutes)

- [ ] **Choose color palette** (css/style.css)
  - Lines 8-17: Update color variables
  - Test on all pages to ensure good contrast
  
- [ ] **Select fonts** (optional)
  - Visit Google Fonts
  - Update `<link>` tag in all HTML files
  - Update lines 20-21 in css/style.css
  
- [ ] **Adjust spacing** (optional)
  - Lines 33-39 in css/style.css

## 🖼️ Content Updates (30-60 minutes)

- [ ] **Add real images**
  - Save images to `/images/` folder
  - Replace SVG placeholders with `<img>` tags
  - Recommended: Use WebP format for smaller file sizes
  
- [ ] **Update work projects** (work.html)
  - Replace placeholder projects
  - Add your actual project images
  - Update titles and descriptions
  
- [ ] **Add more work items** (optional)
  - Duplicate `.work-item` structure
  - Add as many projects as you need

## 🚀 Deployment (5 minutes)

- [ ] **Choose hosting platform**
  - Recommended: Cloudflare Pages (free, fast)
  - Alternatives: Netlify, Vercel, GitHub Pages
  
- [ ] **Create git repository**
  ```bash
  git init
  git add .
  git commit -m "Initial commit"
  ```
  
- [ ] **Push to GitHub**
  ```bash
  git remote add origin your-repo-url
  git push -u origin main
  ```
  
- [ ] **Connect to Cloudflare Pages**
  - Link GitHub repository
  - No build settings needed
  - Deploy!

## 🔍 SEO & Performance (10-15 minutes)

- [ ] **Update meta descriptions**
  - Change `<meta name="description">` in all files
  
- [ ] **Add page titles**
  - Update `<title>` tags in all files
  
- [ ] **Optimize images**
  - Use TinyPNG or Squoosh
  - Target: < 200KB per image
  - Add `loading="lazy"` to images
  
- [ ] **Update robots.txt**
  - Replace `yourdomain.com` with your actual domain
  
- [ ] **Create sitemap.xml** (optional but recommended)
  - See SETUP-GUIDE.md for template

## ✨ Optional Enhancements

- [ ] **Add favicon**
  - Create 32x32 and 180x180 icons
  - Add to `<head>` of all pages:
  ```html
  <link rel="icon" type="image/png" sizes="32x32" href="/images/favicon-32x32.png">
  ```
  
- [ ] **Add social media meta tags**
  - Open Graph for Facebook
  - Twitter Cards
  - See SETUP-GUIDE.md for templates
  
- [ ] **Set up Google Analytics** (optional)
  - Add tracking code to all pages
  
- [ ] **Add more pages**
  - Blog section
  - Services page
  - Testimonials

## 📱 Testing

- [ ] **Test on mobile devices**
  - iPhone and Android
  - Check navigation menu
  
- [ ] **Test on different browsers**
  - Chrome, Firefox, Safari, Edge
  
- [ ] **Test contact form**
  - Submit a test message
  - Verify you receive it
  
- [ ] **Check all links**
  - Navigation links
  - Footer links
  - External links
  
- [ ] **Validate HTML**
  - Use validator.w3.org
  - Fix any errors

## 🎉 Launch Checklist

- [ ] **Domain connected** (if using custom domain)
- [ ] **SSL certificate active** (HTTPS)
- [ ] **All placeholder content replaced**
- [ ] **Contact form working**
- [ ] **Legal pages updated with real info**
- [ ] **Images optimized and displaying correctly**
- [ ] **Mobile responsive on all pages**
- [ ] **Tested on multiple browsers**

---

## Time Estimates

- **Minimal viable site**: 20-30 minutes
  - Update text content
  - Configure contact form
  - Deploy
  
- **Fully customized**: 2-3 hours
  - All content updates
  - Custom images
  - Color scheme changes
  - Testing

- **Production ready**: 4-6 hours
  - Everything above
  - SEO optimization
  - Image optimization
  - Comprehensive testing

---

**Pro tip**: Start with the Essential Setup, deploy, then customize incrementally. This way you have a live site quickly that you can improve over time.

**Need help?** Check SETUP-GUIDE.md for detailed instructions on each step.
