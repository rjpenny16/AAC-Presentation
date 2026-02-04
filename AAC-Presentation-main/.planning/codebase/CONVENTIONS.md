# Coding Conventions

**Analysis Date:** 2026-02-04

## Naming Patterns

**Files:**
- Lowercase with hyphens for multi-word filenames (HTML convention)
- Single file application: `index.html`
- Media files use descriptive names: `james.mp4`, `nora1.mp4`, `logo_full.png`

**Functions:**
- camelCase for function declarations: `getStepItems()`, `revealNextStep()`, `changeSlide()`
- Descriptive action verbs: `update*`, `toggle*`, `handle*`, `reset*`, `show*`, `hide*`
- Examples from `index.html`:
  - `updateProgressBar()`, `updateSlideCounter()`, `updateButtons()`
  - `getStepItems()`, `getVisibleStepCount()`
  - `revealNextStep()`, `hideLastStep()`
  - `handleSwipe()`

**Variables:**
- camelCase for all variable names: `currentSlideIndex`, `isAnimating`, `totalSlides`
- Boolean flags prefixed with `is` or `has`: `isAnimating`, `isStepThrough`
- Descriptive noun-based names: `touchStartX`, `touchEndX`, `swipeThreshold`
- State variables use full words: `currentSlideIndex` not `idx` or `current`
- Event-related variables: `touchStartX`, `touchEndX`

**CSS Custom Properties (CSS Variables):**
- Kebab-case with double dashes: `--green`, `--green-soft`, `--green-dark`, `--text-dark`, `--shadow-card`
- Organized by category: colors, effects, shadows, transitions

**IDs and Data Attributes:**
- camelCase: `helpText`, `progressBar`, `helpButton`, `helpPanel`, `currentSlide`, `totalSlides`
- Related to function behavior: `prevBtn`, `nextBtn`, `currentSlide`, `totalSlides`

## Code Style

**Formatting:**
- No explicit linter configured (Prettier, ESLint absent from config files)
- Consistent indentation: 2 spaces
- Single-file architecture with inline styles and scripts

**Linting:**
- Not detected - no ESLint or linting configuration found

## Import Organization

**External Dependencies:**
- Google Fonts loaded via `<link rel="preconnect">` for performance
- Plyr video player via CDN: `https://cdn.plyr.io/3.8.4/plyr.css` and `https://cdn.plyr.io/3.8.4/plyr.polyfilled.js`
- No module system or import statements (vanilla JavaScript, single HTML file)

**Path Aliases:**
- Not applicable - no bundler or module system detected

## Error Handling

**Patterns:**
- Try-catch for third-party integrations: Plyr video player error handling when pausing
  ```javascript
  if (window.players) {
    window.players.forEach((player) => {
      try {
        player.pause();
      } catch (error) {
        // Ignore errors from players that aren't ready
      }
    });
  }
  ```
- Comments explain suppressed errors: "Ignore errors from players that aren't ready"
- Defensive checks before operations: `if (window.players)`, `if (newSlide.classList.contains('step-through'))`
- Boundary conditions checked: `if (newIndex < 0 || newIndex >= totalSlides) return;`

## Logging

**Framework:** console (implicit, no explicit logging detected)

**Patterns:**
- No logging statements detected in codebase
- Error handling relies on try-catch for silent failures
- No debug/trace logging visible

## Comments

**When to Comment:**
- Explain non-obvious behavior: "Ignore errors from players that aren't ready"
- Mark functional sections: "// Step-through slide functionality", "// Help panel toggle", "// Keyboard navigation", "// Touch/swipe support", "// Initialize"
- Inline comments for specific tricks: "// Swipe left, go to next slide"

**JSDoc/TSDoc:**
- Not detected - vanilla JavaScript without type annotations or JSDoc comments

## Function Design

**Size:**
- Relatively compact functions (10-30 lines typical)
- Functions have single responsibilities: `revealNextStep()` reveals one step, `hideLastStep()` hides one step
- Larger complex functions like `changeSlide()` handle one logical flow but have clear sections

**Parameters:**
- Minimal parameter lists: most functions take 0-1 parameters
- Examples: `getStepItems(slide)`, `changeSlide(direction)`, `goToSlide(index)`
- Direction parameter as integer: `-1` for backward, `1` for forward

**Return Values:**
- Boolean returns for conditional logic: `revealNextStep()` returns true/false for "step revealed" or "no more steps"
- State transitions prefer early returns: `if (isAnimating) return;`
- Side effects trigger state changes via class manipulation

## Module Design

**Exports:**
- Single-file architecture - no module exports
- Global state via `let` declarations at function scope level
- Window object augmented: `window.players` stores Plyr instances

**Barrel Files:**
- Not applicable - no module system

## Animation and Timing Patterns

**CSS Animations:**
- Named animations defined at top of stylesheet: `@keyframes fadeInUp`, `fadeIn`, `slideInFromRight`, `slideInFromLeft`, `staggerFadeIn`, `shimmer`, `gradientShift`, `floatSlow`, `scaleIn`, `ripple`, `borderGlow`
- Cubic-bezier easing: `cubic-bezier(0.4, 0, 0.2, 1)`
- Consistent transition timing: `--transition: all 0.3s`, `--transition-fast: all 0.2s`

**Timing Control:**
- JavaScript manages animation state: `isAnimating` flag prevents overlapping animations
- setTimeout for sequential timing: `setTimeout(() => { isAnimating = false; }, 400);`
- Coordinated timing for slide transitions (400ms animation duration)

---

*Convention analysis: 2026-02-04*
