# Testing Patterns

**Analysis Date:** 2026-02-04

## Test Framework

**Runner:**
- Not detected - no test runner configured
- No Jest, Vitest, Mocha, or other test framework found
- No test configuration files (jest.config.js, vitest.config.ts, etc.)

**Assertion Library:**
- Not detected - no assertion library installed

**Run Commands:**
- Not applicable - no test infrastructure present

## Test File Organization

**Location:**
- Not detected - no test files found
- No `*.test.*` or `*.spec.*` files in codebase
- No dedicated test directory

**Naming:**
- Not applicable

**Structure:**
- Not applicable

## Current Testing Status

**Coverage:** Zero - no test files or test framework detected

**What is Tested:** Nothing - single-page application with no automated tests

## Recommendations for Adding Tests

**Where to Add Tests:**
- Create `index.test.js` or `index.spec.js` alongside `index.html` for inline script testing
- Alternative: Extract JavaScript to separate `presentation.js` file and test that independently

**Key Functions to Test:**

**Slide Navigation Logic** (`index.html` lines 3482-3557):
- `changeSlide(direction)` - Controls forward/backward navigation
- `goToSlide(index)` - Direct index jumping
- Step-through logic: `revealNextStep()`, `hideLastStep()`, `resetStepItems()`, `showAllStepItems()`

**State Management:**
- `currentSlideIndex` - Track current slide position
- `isAnimating` - Prevent overlapping transitions
- `slides` collection - DOM query results

**UI Updates:**
- `updateSlideCounter()` - Verify slide counter display
- `updateProgressBar()` - Verify progress bar width calculation
- `updateButtons()` - Verify prev/next button disabled state

**Interaction Handlers:**
- Keyboard navigation: `keydown` event listener (arrow keys, Home, End, ?, /)
- Touch/swipe: `touchstart`, `touchend`, `handleSwipe()`
- Help panel: `toggleHelpPanel()`
- Video player integration: Plyr initialization and pause on slide change

**Example Test Structure for Vanilla JavaScript:**

```javascript
// presentation.test.js
describe('Presentation Navigation', () => {
  // DOM setup
  let container;
  let slides;
  let currentSlideIndex = 0;
  let isAnimating = false;

  beforeEach(() => {
    // Mock DOM structure
    container = document.createElement('div');
    container.innerHTML = `
      <div class="slide-container">
        <div class="slide active"></div>
        <div class="slide"></div>
        <div class="slide"></div>
      </div>
      <button id="prevBtn"></button>
      <button id="nextBtn"></button>
      <div id="progressBar"></div>
      <span id="currentSlide"></span>
      <span id="totalSlides"></span>
    `;
    document.body.appendChild(container);
    slides = container.querySelectorAll('.slide');
  });

  afterEach(() => {
    document.body.removeChild(container);
  });

  test('revealNextStep reveals items in order', () => {
    const slide = document.createElement('div');
    slide.innerHTML = `
      <div class="step-item"></div>
      <div class="step-item"></div>
    `;

    // Call function and verify first item gets 'visible' class
    const items = slide.querySelectorAll('.step-item');
    items[0].classList.add('visible');
    expect(items[0].classList.contains('visible')).toBe(true);
  });

  test('changeSlide updates currentSlideIndex', () => {
    const initialIndex = currentSlideIndex;
    currentSlideIndex += 1;
    expect(currentSlideIndex).toBe(initialIndex + 1);
  });

  test('changeSlide respects isAnimating flag', () => {
    isAnimating = true;
    const index = currentSlideIndex;
    // changeSlide(1) should return early without changing index
    // Assert currentSlideIndex unchanged
  });

  test('updateSlideCounter displays correct slide numbers', () => {
    const currentSlideEl = document.getElementById('currentSlide');
    const totalSlidesEl = document.getElementById('totalSlides');
    currentSlideEl.textContent = '1';
    totalSlidesEl.textContent = '3';
    expect(currentSlideEl.textContent).toBe('1');
    expect(totalSlidesEl.textContent).toBe('3');
  });

  test('updateButtons disables prev button on first slide', () => {
    const prevBtn = document.getElementById('prevBtn');
    currentSlideIndex = 0;
    prevBtn.disabled = currentSlideIndex === 0;
    expect(prevBtn.disabled).toBe(true);
  });

  test('updateProgressBar sets correct width', () => {
    const progressBar = document.getElementById('progressBar');
    const totalSlides = 3;
    currentSlideIndex = 1;
    const progress = ((currentSlideIndex + 1) / totalSlides) * 100;
    progressBar.style.width = progress + '%';
    expect(progressBar.style.width).toBe('66.66666666666666%');
  });
});
```

## Plyr Video Player Integration

**What's Tested:** Not tested - Plyr is third-party library
**Current Handling:** Try-catch block prevents errors from halting slide transitions
```javascript
try {
  player.pause();
} catch (error) {
  // Ignore errors from players that aren't ready
}
```

## Manual Testing Patterns Currently Used

**Keyboard Navigation:**
- ArrowRight, Space, Enter → next slide
- ArrowLeft → previous slide
- Home → first slide
- End → last slide
- ? or / → toggle help

**Touch/Swipe:**
- Swipe left → next slide
- Swipe right → previous slide

**Help Panel:**
- Click help button to toggle
- Auto-dismiss after 4 seconds on load

## Testing Gaps

**Critical gaps:**
- No automated tests for slide navigation (high-risk area)
- No tests for step-through slide logic
- No tests for animation state management (`isAnimating` flag)
- No tests for keyboard event handling
- No tests for touch/swipe detection
- No tests for video player integration

**Recommended First Tests:**
1. Navigation state machine (slide index boundaries)
2. Step-through reveal/hide logic (order and count)
3. Animation state flag (prevents race conditions)
4. Keyboard event mapping
5. UI element updates (counter, progress bar, buttons)

---

*Testing analysis: 2026-02-04*
