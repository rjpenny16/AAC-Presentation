# Codebase Structure

**Analysis Date:** 2026-02-04

## Directory Layout

```
AAC-Presentation-main/
├── index.html           # Monolithic presentation file (all markup, styles, JS)
├── README.md            # Project documentation
├── package.json         # Minimal npm metadata
├── package-lock.json    # Dependency lock (minimal)
├── tucker.mp4           # AAC user video (Tucker)
├── steven.mov           # AAC user video (Steven)
├── james.mp4            # AAC user video (James)
├── nora1.mp4            # Optional demonstration video
├── nora2.mp4            # Optional demonstration video
├── nora.jpg             # Optional illustration image
├── tom.jpg              # Live presenter photo
├── logo_full.png        # myVoice LLC branding
├── gesture.png          # Icon for gesture communication modality
├── envmanip.png         # Icon for environment manipulation modality
└── .claude/             # AI assistant state (not committed)
```

## Directory Purposes

**Project Root:**
- Purpose: Single-file presentation distribution
- Contains: HTML file (no separate src/ or assets/ directories)
- Key files: `index.html` (entire application)

## Key File Locations

**Entry Points:**
- `index.html`: Main presentation file; open in browser to run; contains all HTML, CSS, and JavaScript

**Configuration:**
- `package.json`: Node.js metadata; minimally configured; no build process
- `README.md`: Project description, presenter contact info, key principles

**Content Assets:**
- `index.html` (embedded): All slide content (markup lines 2020-3394)
- `tucker.mp4`: Video testimonial (sourced at line 2089)
- `steven.mov`: Video testimonial (sourced at line 2102)
- `james.mp4`: Video testimonial (sourced at line 2115)
- `tom.jpg`: Live presenter photo (sourced at line 2129)

**Branding Assets:**
- `logo_full.png`: myVoice LLC logo (not directly referenced in HTML, available for external use)
- `gesture.png`: Communication method icon (sourced at line 2225)
- `envmanip.png`: Communication method icon (sourced at line 2241)

**Illustration Assets:**
- `nora.jpg`: Example AAC user image (not referenced in current HTML)
- `nora1.mp4`, `nora2.mp4`: Example videos (not referenced in current HTML)

## Naming Conventions

**Files:**
- Video files: Lowercase name of AAC user + video format (`tucker.mp4`, `steven.mov`, `james.mp4`)
- Image files: Descriptive lowercase with underscores or camelCase (`logo_full.png`, `tom.jpg`)
- Config files: Standard names (`package.json`, `README.md`)

**HTML Structure:**
- CSS Classes: kebab-case for multi-word classes (`.slide-container`, `.aac-user-badge`, `.bg-circle`, `.step-item`)
- ID attributes: camelCase for JavaScript hooks (`progressBar`, `helpText`, `helpButton`, `helpPanel`, `currentSlide`, `totalSlides`)
- Data attributes: Not used; state managed through class names and DOM queries

**CSS Variables:**
- Naming: Descriptive with hierarchy using double dashes (`--green`, `--green-soft`, `--green-pale`, `--green-dark`)
- Categories: Brand colors, neutrals, shadows, transitions (lines 17-56)
- Scope: Global `:root` level

**JavaScript Variables:**
- State variables: camelCase, global scope (`currentSlideIndex`, `isAnimating`, `totalSlides`, `touchStartX`, `touchEndX`)
- DOM caches: camelCase, descriptive names (`slides`, `helpText`, `progressBar`, `helpButton`, `helpPanel`)
- Functions: camelCase, action-oriented (`changeSlide`, `updateProgressBar`, `revealNextStep`, `handleSwipe`)

## Where to Add New Code

**New Slide Content:**
- Location: Insert new `.slide` div in the slide container (before closing `</div>` of `.slide-container`, around line 3394)
- Pattern: Copy existing slide structure with matching indentation and class selectors
- Example patterns:
  - Simple text slide: `<div class="slide"><div class="slide-content">...</div></div>`
  - Video slide: `<div class="slide video-slide">` with `.aac-user-badge` and `.video-container`
  - Step-through content: Add `.step-through` class and wrap revealable items in `.step-item` divs
- Styles: Reuse existing CSS classes (`.text-center`, `.gradient-text`, `.info-box`, `.key-fact`, etc.)
- Assets: Place media files in project root; reference with relative paths in `src` attributes

**New CSS Styles:**
- Primary location: Add to `<style>` block (lines 16-1983) in HTML head
- Pattern: Append to end of relevant section before media queries (line 1906)
- Variables: Use CSS custom properties from `:root` (lines 17-56) for colors and effects
- Animations: Define keyframes (lines 173-258), reference in animation property with `var(--transition)` or `var(--transition-fast)`

**New JavaScript Functions:**
- Primary location: Add to main script block before "Initialize" section (before line 3604)
- Pattern: Use camelCase, place helper functions above entry points
- Event handlers: Attach to document or specific elements with `addEventListener`
- State access: Use cached `slides` NodeList and `currentSlideIndex` variable
- Example: `function myNewFunction() { /* implementation */ }`

**New Keyboard Shortcuts:**
- Location: Add to keydown event listener (line 3560-3579)
- Pattern: Add `else if` clause with specific key check
- Update help panel: Add to help panel HTML list (lines 2000-2006)

**New Interactive Components:**
- Pattern 1 - Step-through items: Add `.step-through` to slide class, wrap content in `.step-item` divs
- Pattern 2 - Info boxes: Use `.info-box` class with inline styles for border color
- Pattern 3 - Key facts: Use `.key-fact` class with gradient background
- Pattern 4 - Custom styling: Use inline `style` attribute for one-off styles; consider adding to stylesheet if reused

## Special Directories

**Not Present - Single File Architecture:**
- No `src/`, `dist/`, `components/`, or `assets/` directories
- All code lives in `index.html`
- This is appropriate for a standalone presentation that:
  - Requires no build step
  - Distributes as a single file
  - Doesn't need module organization
  - Has moderate complexity (50+ slides, ~3600 lines)

**Configuration Directories:**
- `.claude/`: AI assistant state (not committed to repository)
- Not part of the presentation codebase

## File Size and Complexity Indicators

**index.html Breakdown:**
- Lines 1-15: DOCTYPE and meta tags
- Lines 16-1983: CSS styling (responsive, animations, print styles)
- Lines 1984-2007: HTML setup and help interface
- Lines 2008-3394: Slide content markup (all ~90 slides)
- Lines 3395-3613: Slide navigation JavaScript
- Lines 3615-3628: Plyr video player initialization

**Media Assets:**
- Total size: ~380MB (dominated by video files)
- Video files: Individual files 45-81MB each
- Images: Logo, photos, icons 1-50MB
- All assets served from project root with relative paths

## Build and Deployment

**No Build Process:**
- Open `index.html` directly in browser
- Serve from web server with MIME types configured for video
- Single file distribution - no compilation or transpilation needed

**Development Workflow:**
- Edit `index.html` in text editor
- Refresh browser to see changes
- Test keyboard shortcuts, touch gestures, and video playback locally

**Hosting Requirements:**
- Static file server with HTTP/HTTPS support
- Correct MIME types for video formats (video/mp4, video/quicktime)
- CORS headers if served from different domain than media
- Gzip compression recommended for HTML file (~150KB uncompressed)

---

*Structure analysis: 2026-02-04*
