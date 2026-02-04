# External Integrations

**Analysis Date:** 2026-02-04

## APIs & External Services

**Content Delivery:**
- Google Fonts API - Typography delivery service
  - Usage: Load Libre Baskerville and Source Sans 3 font families
  - Endpoint: `https://fonts.googleapis.com/css2`
  - Preconnect: `https://fonts.googleapis.com` and `https://fonts.gstatic.com`
  - No authentication required

**Media Delivery:**
- Plyr Video Player CDN - Video player library
  - CSS: `https://cdn.plyr.io/3.8.4/plyr.css`
  - JavaScript: `https://cdn.plyr.io/3.8.4/plyr.polyfilled.js`
  - Used for: Embedded video playback (MP4 and MOV video files)
  - No authentication required

**Research Links:**
- Google Scholar API integration (links only)
  - Endpoint: `https://scholar.google.com/scholar`
  - Usage: Citation links to research papers on AAC
  - Parameters: `q=[search query]` (in presentation links)
  - No direct API integration, only HTML links

## Data Storage

**Databases:**
- Not applicable - no backend database
- All data is static HTML content

**File Storage:**
- Local filesystem serving
  - Media files: `.mp4`, `.mov` files served from same directory as `index.html`
  - Video files in codebase:
    - `tucker.mp4`
    - `steven.mov`
    - `james.mp4`
    - `nora1.mp4`
    - `nora2.mp4`
  - Image files:
    - `tom.jpg`
    - `nora.jpg`
    - `gesture.png`
    - `envmanip.png`
    - `logo_full.png`
  - No cloud storage integration

**Caching:**
- Browser caching (HTTP cache headers managed by hosting provider)
- No explicit caching service

## Authentication & Identity

**Auth Provider:**
- Not applicable - no authentication system
- Publicly accessible presentation
- No user accounts or login required

**User Tracking:**
- Not detected

## Monitoring & Observability

**Error Tracking:**
- Not detected
- No external error tracking service

**Logs:**
- Browser console logging only (development/debugging)
- No server-side logging

**Analytics:**
- Not detected
- No external analytics service (Google Analytics, Mixpanel, etc.)

## CI/CD & Deployment

**Hosting:**
- Designed for static hosting platforms:
  - GitHub Pages (referenced in README.md: "GitHub Pages URL will go here once enabled")
  - Netlify, Vercel, or traditional static web servers
  - Could also serve from GitHub raw content or GitHub Pages

**CI Pipeline:**
- Not detected
- No CI/CD configuration files found

**Build Process:**
- Not applicable - static files served directly

## Environment Configuration

**Required env vars:**
- None - no environment variables used

**Secrets location:**
- Not applicable - no secrets in codebase

**Configuration:**
- All configuration is hardcoded in HTML/CSS/JavaScript
- Brand colors defined in CSS custom properties (variables)
- API endpoints hardcoded in HTML links

## Webhooks & Callbacks

**Incoming:**
- None - no webhook receivers

**Outgoing:**
- None - no outgoing webhooks

## External Links

**Reference Resources:**
- myVoice LLC website: `https://myvoicespeechtherapy.com`
- PrAACtical AAC: `https://praacticalaac.org`
- AssistiveWare Learn AAC: `https://learn.assistiveware.com`
- Communication Community: `https://communicationcommunity.com`
- ASHA Practice Portal: `https://www.asha.org/practice-portal/clinical-topics/augmentative-and-alternative-communication/`

**Social/Contact:**
- Email: ryan@myvoicespeechtherapy.com (in README.md)
- Phone: 567-304-3306 (in README.md)
- Physical address: 1787 Tiffin Avenue, Findlay, Ohio 45840

---

*Integration audit: 2026-02-04*
