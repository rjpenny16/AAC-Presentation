# Architecture

**Analysis Date:** 2026-02-04

## Pattern Overview

**Overall:** Single-page slide presentation with DOM-based state management

**Key Characteristics:**
- Monolithic HTML file containing all markup, styles, and JavaScript
- Client-side slide navigation using vanilla JavaScript
- Progressive enhancement: works without build tools or server
- Responsive viewport management for 16:9 presentation format
- Event-driven architecture for keyboard, touch, and button interactions

## Layers

**Presentation UI Layer:**
- Purpose: Visual presentation of slides with animation and styling
- Location: `index.html` (CSS style block, lines 16-1983)
- Contains: CSS grid layouts, flexbox containers, animations, color variables, responsive design
- Depends on: None
- Used by: DOM structure, JavaScript event handlers

**DOM Structure Layer:**
- Purpose: Content organization and semantic HTML for slides
- Location: `index.html` (HTML markup, lines 1986-3394)
- Contains: Slide divs with class selectors, video elements, media assets, component classes (`.slide`, `.hero-slide`, `.video-slide`, `.step-through`, `.quote-slide`)
- Depends on: CSS layer for styling
- Used by: JavaScript slide controller, Plyr video player

**Slide Navigation Controller:**
- Purpose: Manage slide state and transitions
- Location: `index.html` (JavaScript script block, lines 3395-3613)
- Contains: State management (`currentSlideIndex`, `isAnimating`), navigation functions, keyboard/touch input handlers
- Depends on: DOM Structure Layer
- Used by: Event listeners, keyboard handlers, touch handlers

**Video Player Integration:**
- Purpose: Enhanced video playback with controls and responsive sizing
- Location: `index.html` (Plyr CDN integration, lines 3616-3628)
- Contains: Plyr library initialization, video element selection, player configuration
- Depends on: External Plyr library (https://cdn.plyr.io/3.8.4/)
- Used by: Video slide containers

## Data Flow

**Slide Navigation Forward (Next Slide):**

1. User triggers action (keyboard arrow key, spacebar, button click, or swipe left)
2. Event handler calls `changeSlide(1)`
3. Check if current slide is step-through: if so, reveal next step via `revealNextStep()`
4. If no more steps or not step-through, pause all video players
5. Remove `.active` class from current slide
6. Increment `currentSlideIndex`
7. Add `.active` and `.slide-forward` animation classes to new slide
8. Update progress bar and slide counter
9. Set `isAnimating` flag for 400ms to debounce rapid navigation

**Slide Navigation Backward (Previous Slide):**

1. User triggers action (keyboard arrow left or swipe right)
2. Event handler calls `changeSlide(-1)`
3. Check if current slide is step-through: if so, hide last step via `hideLastStep()`
4. If no more steps to hide, proceed to previous slide
5. Pause all video players
6. Remove `.active` class from current slide
7. Decrement `currentSlideIndex`
8. Add `.active` and `.slide-backward` animation classes to new slide
9. If entering step-through slide backwards, show all step items via `showAllStepItems()`
10. Update progress bar and slide counter

**State Management:**

- `currentSlideIndex`: Number (0-based index of active slide)
- `isAnimating`: Boolean flag to prevent rapid navigation changes
- `slides`: NodeList of all `.slide` elements (static, cached on initialization)
- Step visibility: Managed per slide via `.visible` class on `.step-item` children
- Video players: Global `window.players` array for centralized access

## Key Abstractions

**Slide Container:**
- Purpose: Represents a single presentable unit with full viewport coverage
- Examples: `index.html` lines 2021 (hero-slide), 2035 (text slide), 2083 (video-slide), 2304 (step-through)
- Pattern: Absolute positioned div with `.slide` class, hidden by default, shown with `.active` class and opacity/animation

**Step-Through Slide:**
- Purpose: Allows incremental reveal of content within a single slide during forward navigation
- Examples: `index.html` line 2304 (Myth vs. Reality section)
- Pattern: Slide with `.step-through` class containing `.step-item` children; items start hidden, revealed one per forward navigation via `.visible` class

**Video Slide:**
- Purpose: Full-screen video playback with AAC user identity badge
- Examples: `index.html` lines 2083 (Tucker), 2096 (Steven), 2109 (James)
- Pattern: Slide with `.video-slide` class, contains `.aac-user-badge` and `.video-container` with native video element; Plyr enhances with controls

**AAC User Badge:**
- Purpose: Identify the AAC user speaking in videos
- Examples: `index.html` lines 2084, 2097, 2110
- Pattern: Positioned absolutely at top-left with color-coded background (green/blue/yellow/peach) and user's first name

**Info Box / Key Fact:**
- Purpose: Highlight important information with visual accent
- Examples: `index.html` lines 2158 (agenda items), 2179 (interactive note), 2297 (key-fact)
- Pattern: Container with left border accent color and background styling, used for callouts and emphasized content

**Gradient Text:**
- Purpose: Apply multi-color gradient to headings and quotes
- Examples: `index.html` lines 2040 (quote), 2155 (agenda heading)
- Pattern: Element with `.gradient-text` class using `-webkit-background-clip: text` and `-webkit-text-fill-color`

## Entry Points

**Window Load:**
- Location: `index.html` script initialization (lines 3604-3612)
- Triggers: Browser page load event
- Responsibilities: Initialize slide counter, update button states, show progress bar, set entrance animation for first slide

**Keyboard Events:**
- Location: `index.html` keydown listener (lines 3560-3579)
- Triggers: User presses Arrow Right, Arrow Left, Space, Enter, Home, End, ? keys
- Responsibilities: Call `changeSlide()` with appropriate direction, toggle help panel, navigate to first/last slide

**Touch/Swipe Events:**
- Location: `index.html` touchstart/touchend listeners (lines 3585-3602)
- Triggers: User swipes on touch device
- Responsibilities: Calculate swipe direction, call `changeSlide()` with appropriate direction

**Button Click Events:**
- Location: Bound to `.nav-button` elements (prev/next buttons in slide-controls)
- Triggers: User clicks navigation buttons
- Responsibilities: Call `changeSlide()` with appropriate direction

**Help Button Click:**
- Location: `index.html` help button listener (lines 3445-3456)
- Triggers: User clicks help button or presses ?
- Responsibilities: Toggle `.show` class on help panel, close panel when clicking outside

## Error Handling

**Strategy:** Graceful degradation with try-catch for video player operations

**Patterns:**

- **Video Player Pause Errors** (lines 3509-3517): Wrapped in try-catch to ignore errors from players that aren't fully initialized; prevents slide navigation from failing if a video player state is invalid
- **Boundary Checks**: Navigation functions check bounds (`newIndex < 0 || newIndex >= totalSlides`) before updating state; disabled buttons prevent out-of-bounds navigation
- **Animation Flag**: `isAnimating` flag (line 3506) prevents rapid successive navigation calls that could corrupt state
- **Missing Video Elements**: Native HTML5 video fallback text (line 2090) handles browsers that don't support video tag

## Cross-Cutting Concerns

**Responsive Presentation Format:**
- CSS: Viewport-relative sizing with `clamp()` for fluid typography (lines 1233-1299)
- Maintains 16:9 aspect ratio regardless of screen size (line 286: `max-width: calc(100vh * 16 / 9)`)
- Media queries for print export (lines 1907-1982)

**Keyboard Accessibility:**
- Arrow keys, space, home/end for navigation
- Help panel with keyboard shortcuts (lines 1997-2007)
- Aria labels on interactive buttons (line 1997)
- Native video controls via Plyr with keyboard support

**Touch Accessibility:**
- Swipe gesture support (lines 3581-3602) with 50px threshold
- Touch events complement keyboard/button navigation
- Video elements have `playsinline` attribute for mobile (lines 2088, 2101, 2114)

**Animation Performance:**
- CSS transitions with hardware-accelerated transforms (lines 322-328, 173-237)
- JavaScript animation flag prevents overlapping animations
- Lazy initialization of animations (lines 3459-3464)

**Video Management:**
- Centralized player array (`window.players`) for coordinated pause/play (lines 3509-3517, 3619-3627)
- Players only initialize for visible video elements on page load
- Plyr configuration disables fullscreen to keep presentation context (line 3623)

---

*Architecture analysis: 2026-02-04*
