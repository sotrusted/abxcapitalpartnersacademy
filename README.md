# ABX Capital Partners Academy

A static website for ABX Capital Partners Academy: an educational initiative focused on quantitative methods, AI literacy, and responsible market research.

## Overview

This site is designed to be deployed on **Cloudflare Pages** with zero build configuration. All pages are static HTML with CSS, JavaScript, and SVG assets.

### Key Features

- **Static HTML/CSS/JS** – No build step required
- **Responsive design** – Mobile-first layout with a yellow/cream theme
- **SEO-ready** – Includes sitemap.xml, robots.txt, and proper meta tags
- **Security headers** – Via `_headers` file for Cloudflare Pages
- **Accessibility** – Semantic HTML and ARIA labels on SVG illustrations

## Site Structure

```
abxcapitalpartnersacademy/
├── index.html              # Landing page
├── about.html              # About the Academy
├── curriculum.html         # Curriculum tracks
├── research.html           # Research notes overview
├── mentorship.html         # Mentorship program
├── contact.html            # Contact form (placeholder)
├── css/
│   └── styles.css          # Main stylesheet
├── js/
│   └── main.js             # Mobile nav & year update
├── assets/
│   ├── logo-abx-academy.svg
│   ├── academy-hero.svg
│   ├── learning-loop.svg
│   ├── research-network.svg
│   └── mentorship-path.svg
├── sitemap.xml             # SEO sitemap
├── robots.txt              # Search engine directives
├── _headers                # Cloudflare Pages security headers
└── README.md               # This file
```

## Design Notes

### Color Palette

- **Background**: Warm cream gradient (`#fff8e6`, `#fff2d4`)
- **Accent**: Yellow gold (`#f4c343`)
- **Text**: Near-black (`#1f1f20`) with muted gray (`#666666`)
- **Cards**: White with soft shadows

### Typography

- **Body**: Inter (via Google Fonts)
- **Headings**: Playfair Display (via Google Fonts)

### Compliance & Disclaimers

All pages include clear disclaimers that the Academy:
- Does **not** provide investment advice
- Does **not** offer securities or strategies
- Is for **educational purposes only**

## Deployment Instructions

### Deploy to Cloudflare Pages

1. **Initialize Git repository** (if not already done):

   ```bash
   git init
   git add .
   git commit -m "Initial commit: ABX Capital Partners Academy"
   ```

2. **Push to GitHub** (or GitLab/Bitbucket):

   ```bash
   # Create a new repo on GitHub, then:
   git remote add origin https://github.com/YOUR_USERNAME/abx-academy.git
   git branch -M main
   git push -u origin main
   ```

3. **Connect to Cloudflare Pages**:

   - Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
   - Go to **Pages** → **Create a project**
   - Choose **Connect to Git**
   - Authorize and select your repository
   - **Build settings**:
     - **Build command**: Leave empty (no build needed)
     - **Build output directory**: `/` (root)
   - Click **Save and Deploy**

4. **Configure custom domain** (optional):

   - In Pages project settings → **Custom domains**
   - Add `abxcapitalpartnersacademy.com` and `www.abxcapitalpartnersacademy.com`
   - Update DNS records as instructed by Cloudflare

5. **Verify security headers**:

   - After deployment, check headers using browser dev tools or:

   ```bash
   curl -I https://abxcapitalpartnersacademy.com/
   ```

   You should see:
   - `X-Frame-Options: SAMEORIGIN`
   - `X-Content-Type-Options: nosniff`
   - `Referrer-Policy: strict-origin-when-cross-origin`

### Local Development

To preview locally, use any static file server:

**Option 1: Python**
```bash
python3 -m http.server 8000
```

**Option 2: Node.js (with npx)**
```bash
npx serve
```

**Option 3: VS Code Live Server**
Install the [Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) and right-click `index.html` → "Open with Live Server"

Then visit [http://localhost:8000](http://localhost:8000) (or whatever port your server uses).

## Customization

### Update Domain References

If deploying to a different domain, search and replace:
- `https://abxcapitalpartnersacademy.com` → your domain

Files to update:
- All HTML files (canonical links)
- `sitemap.xml`
- `robots.txt`

### Update Copyright Year

The year in the footer is automatically set by `js/main.js` using:
```javascript
document.getElementById("year").textContent = new Date().getFullYear();
```

### Modify Content

All content is in plain HTML files. Key sections:

- **Hero copy**: `index.html` (lines ~35–60)
- **Curriculum tracks**: `curriculum.html` (cards grid)
- **Research themes**: `research.html` (three-column cards)
- **Mentorship structure**: `mentorship.html`

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile Safari and Chrome (iOS/Android)
- Graceful degradation for older browsers (fonts may fall back to system defaults)

## Performance

- **Fonts**: Preconnected to Google Fonts with `crossorigin`
- **Images**: All illustrations are SVGs (small file size, crisp at any scale)
- **CSS**: Single stylesheet, no external frameworks
- **JS**: Minimal vanilla JavaScript (~20 lines)

Expected Lighthouse scores:
- Performance: 95+
- Accessibility: 90+
- Best Practices: 100
- SEO: 100

## Legal & Usage

This site is educational only and includes prominent disclaimers on every page. It does not:
- Provide investment advice
- Solicit clients or investors
- Offer securities, strategies, or advisory services

All copy and design are provided as-is. Update as needed to reflect your specific compliance requirements.

## Contact & Support

For questions about the Academy, use the contact page or reach out via the main ABX Capital Partners site.

---

**Built with care for clarity, education, and transparency.**

