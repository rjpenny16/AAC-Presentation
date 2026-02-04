# Technology Stack

**Analysis Date:** 2026-02-04

## Languages

**Primary:**
- HTML5 - Markup and presentation structure
- CSS3 - Styling and layout with CSS custom properties (variables)
- JavaScript (ES6+) - Interactive functionality and presentation control

**Secondary:**
- Not applicable

## Runtime

**Environment:**
- Browser-based (no Node.js or server-side runtime)
- Modern browsers supporting ES6+ JavaScript

**Package Manager:**
- npm (minimal setup with package-lock.json present)
- No installed packages - this is a static single-page presentation

## Frameworks

**Core:**
- None - vanilla HTML/CSS/JavaScript

**Presentation:**
- Custom presentation framework (built from scratch)
  - Slide deck navigation system
  - Custom keyboard controls and gesture handling
  - Full-screen presentation mode

**Video:**
- Plyr 3.8.4 - Open-source video player library
  - CDN: `https://cdn.plyr.io/3.8.4/plyr.css`
  - CDN: `https://cdn.plyr.io/3.8.4/plyr.polyfilled.js`

**Typography:**
- Google Fonts API
  - Libre Baskerville (serif, weights: 400, 700)
  - Source Sans 3 (sans-serif, weights: 400, 500, 600)
  - CDN: `https://fonts.googleapis.com/css2`

**Testing:**
- Not detected

**Build/Dev:**
- Not detected - no build process or bundler

## Key Dependencies

**Critical:**
- Plyr 3.8.4 - Video player for embedded video content (educational videos of AAC users)

**Infrastructure:**
- Google Fonts API - Typography delivery
- No other external dependencies

## Configuration

**Environment:**
- No environment variables required
- No configuration files (.env, .config) detected
- Static content delivery

**Build:**
- No build configuration detected
- No build tools (webpack, Vite, Rollup, Parcel)
- Direct HTML/CSS/JS file serving

## Platform Requirements

**Development:**
- Text editor (any editor can open HTML/CSS/JS files)
- Web browser with ES6+ support
- No package installation required

**Production:**
- Static hosting (GitHub Pages, Netlify, Vercel, traditional web server)
- Web server to serve HTML, CSS, JS, and media files
- HTTPS recommended for secure delivery

---

*Stack analysis: 2026-02-04*
