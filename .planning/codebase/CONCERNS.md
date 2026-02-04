# Codebase Concerns

**Analysis Date:** 2026-02-04

## Tech Debt

**Monolithic HTML File:**
- Issue: Entire presentation is a single 3631-line HTML file with embedded CSS and JavaScript. No modularization or separation of concerns.
- Files: `AAC-Presentation-main/index.html`
- Impact: Extremely difficult to maintain, update, or reuse components. Large cognitive load. Any change requires editing a massive file.
- Fix approach: Break into separate files (HTML template, CSS stylesheet, JavaScript module). Consider using a presentation framework or static site generator.

**Inline Styles Throughout:**
- Issue: Extensive use of inline `style` attributes on individual elements (e.g., lines 2027-2078, 2124-2151). CSS variables defined but not consistently used.
- Files: `AAC-Presentation-main/index.html` (lines 16-1560 for style tag, plus hundreds of inline styles)
- Impact: CSS duplication, hard to maintain consistent theming, slow rendering, large file size. Difficult to apply global design changes.
- Fix approach: Extract all inline styles to CSS classes. Use CSS variables consistently throughout. Create utility classes for common patterns.

**Magic Numbers and Hard-coded Values:**
- Issue: Animation timings (500ms, 400ms, 4000ms), thresholds (swipeThreshold: 50), and layout dimensions scattered throughout JavaScript and CSS without explanation.
- Files: `AAC-Presentation-main/index.html` (lines 3459-3464, 3546-3548, 3595)
- Impact: Difficult to understand intent, hard to adjust for different devices/performance, maintenance nightmare.
- Fix approach: Extract all magic numbers to named constants at top of scripts with comments explaining purpose.

**No Build Process or Asset Optimization:**
- Issue: 139KB HTML file includes all styles and scripts inline. Large media files (44-86MB videos, 1-3MB images) loaded directly without compression, streaming, or lazy loading.
- Files: `AAC-Presentation-main/index.html`
- Impact: Extremely slow page load times, high bandwidth usage, poor mobile experience. Not suitable for remote presentations or low-bandwidth environments.
- Fix approach: Implement build pipeline. Compress/transcode videos to streaming-friendly formats (H.264 with adaptive bitrate). Optimize images. Lazy load non-critical content.

## Performance Bottlenecks

**Unoptimized Video Files:**
- Problem: Multiple large video files (james.mov 61MB, steven.mov 86MB, nora1.mp4 56MB, nora2.mp4 44MB, james.mp4 78MB, tucker.mp4 47MB, nora.jpg 1.2MB, tom.jpg 3.0MB) embedded in single-file presentation.
- Files: `AAC-Presentation-main/` (all video/image assets)
- Cause: Raw media files never transcoded or optimized. No streaming, progressive loading, or format selection.
- Improvement path:
  - Transcode to H.264 video (target 5-10Mbps bitrate) for 10x size reduction
  - Use WebM fallback for modern browsers
  - Implement progressive video loading (HTTP range requests)
  - Compress JPEG images (use WebP with fallback)
  - Consider hosting on CDN with adaptive bitrate streaming

**No Lazy Loading:**
- Problem: All videos and images loaded immediately on page load, even if user never navigates to those slides.
- Files: `AAC-Presentation-main/index.html` (video and image elements)
- Cause: Static HTML markup with all sources included upfront.
- Improvement path: Implement lazy loading - load video sources dynamically when slide becomes active (line 3531-3541 already handles slide changes).

**Animation Performance:**
- Problem: 8 keyframe animations defined (@keyframes at lines 173-253) with potential jank on lower-end devices. No will-change or GPU acceleration hints.
- Files: `AAC-Presentation-main/index.html` (lines 173-253)
- Cause: CSS animations lack hardware acceleration directives.
- Improvement path: Add `will-change`, `transform: translateZ(0)`, and `backface-visibility: hidden` to animated elements. Test on mobile devices.

**Touch Event Listeners Not Debounced:**
- Problem: touchstart and touchend listeners (lines 3585-3602) fire on every touch without debouncing, could cause jank during swipes.
- Files: `AAC-Presentation-main/index.html` (lines 3585-3602)
- Cause: No throttling or debouncing mechanism.
- Improvement path: Add debounce/throttle wrapper around handleSwipe() function.

## Known Bugs

**Video Format MIME Type Mismatch:**
- Symptoms: Steven's video slide (line 2102) serves .mov file with `type="video/mp4"` MIME type. This may cause playback failure on some browsers.
- Files: `AAC-Presentation-main/index.html` (line 2102)
- Trigger: Click on Steven's video slide (slide 4)
- Workaround: Browser may auto-detect codec. Better browsers have fallback. Some older browsers will fail.
- Fix: Change to `<source src="steven.mov" type="video/quicktime">` or transcode to .mp4 format.

**Missing Video Fallback:**
- Symptoms: Nora1 and Nora2 videos mentioned in code (lines 2351, 2361) but no corresponding video files in directory listing. Presentation will show blank slides.
- Files: `AAC-Presentation-main/index.html` (lines 2351-2361), missing: `nora1.mp4`, `nora2.mp4` (actually present but mentioned twice - appears to be intentional)
- Trigger: Navigate to Nora slides
- Workaround: None - videos required
- Fix: Ensure all referenced video files exist in correct location. Verify file paths match exactly.

**Step-Through Animation State Not Persisted:**
- Symptoms: When navigating backward to a step-through slide, all steps are shown (line 3539-3540). When navigating forward again and back, animation state is lost. Could confuse presentation flow.
- Files: `AAC-Presentation-main/index.html` (lines 3434-3540)
- Trigger: Navigate to step-through slide, reveal steps, go backward, go forward, go backward again
- Workaround: Manual reclicking to get back to same state
- Fix: Maintain step state per-slide (Map<slideIndex, visibleStepCount>) instead of resetting on navigation.

## Fragile Areas

**Plyr Video Player Integration:**
- Files: `AAC-Presentation-main/index.html` (lines 3615-3628)
- Why fragile: Depends on external CDN (cdn.plyr.io). If CDN is down, all videos fail. Plyr version pinned to 3.8.4 - could break with newer versions. No error handling if Plyr fails to load.
- Safe modification: Add fallback video player (native HTML5). Cache Plyr locally or use different CDN. Add try-catch around Plyr initialization.
- Test coverage: No unit tests. Manual testing required if Plyr is updated.

**Global `window.players` Array:**
- Files: `AAC-Presentation-main/index.html` (lines 3509-3517, 3619)
- Why fragile: Global mutable state. If videos are dynamically added/removed, `window.players` becomes stale. Error handling swallows failures silently (lines 3511-3515).
- Safe modification: Use Map<element, player> instead of array. Implement cleanup when players are destroyed.
- Test coverage: No tests for error cases.

**isAnimating Flag:**
- Files: `AAC-Presentation-main/index.html` (line 3397, 3483, 3506, 3547-3548)
- Why fragile: Single boolean flag controls all animation state. If any animation takes longer than 400ms (line 3548), state becomes inconsistent. Fast repeated clicks could bypass timeout.
- Safe modification: Use animation events instead of timer. Queue navigation requests instead of blocking.
- Test coverage: No tests.

**Keyboard Handler Not Namespaced:**
- Files: `AAC-Presentation-main/index.html` (lines 3560-3579)
- Why fragile: AddEventListener on document captures ALL keyboard events globally. If this script is ever embedded in a page with other scripts, conflicts occur. No event cleanup (memory leak if page reloaded).
- Safe modification: Use event delegation. Unregister listeners on cleanup. Namespace events.
- Test coverage: No tests.

**Hard-coded Slide Count:**
- Files: `AAC-Presentation-main/index.html` (line 3398, 3438)
- Why fragile: Slide count calculated from DOM query at load time. If slides are ever added/removed dynamically, count becomes wrong. Navigation will break.
- Safe modification: Use MutationObserver to track slide changes, or provide explicit slide count configuration.

## Security Considerations

**No Content Security Policy:**
- Risk: External CDN dependencies (Google Fonts, Plyr, cdn.plyr.io) are not protected by CSP headers. If CDN is compromised, malicious code could execute.
- Files: `AAC-Presentation-main/index.html` (lines 8-14, 3616)
- Current mitigation: None
- Recommendations: Add CSP header to restrict script sources. Consider hosting dependencies locally.

**No Input Validation:**
- Risk: Video sources are served from user-provided filenames without validation. If files are user-uploaded, could serve malicious content.
- Files: `AAC-Presentation-main/index.html` (video source lines)
- Current mitigation: None (presentation is static)
- Recommendations: If dynamic video loading is added later, validate file extensions and sizes.

**Inline JavaScript Execution:**
- Risk: All JavaScript is inline in HTML. Easier to execute malicious code if HTML is compromised. No way to use strict CSP.
- Files: `AAC-Presentation-main/index.html` (lines 3395-3613, 3617-3628)
- Current mitigation: None
- Recommendations: Extract JavaScript to separate file(s).

**No SRI (Subresource Integrity) for External Deps:**
- Risk: Plyr loaded from CDN (line 3616) without integrity check. CDN compromise = code injection.
- Files: `AAC-Presentation-main/index.html` (line 3616)
- Current mitigation: None
- Recommendations: Add `integrity` attribute with SRI hash to all external scripts and stylesheets.

## Missing Critical Features

**No Offline Support:**
- Problem: Presentation requires internet for Google Fonts and Plyr CDN. All video files must be locally available (good), but fonts will fail without CDN.
- Blocks: Cannot present in environments without internet
- Fix: Download fonts as WOFF2 files, host locally. Bundle Plyr locally.

**No Print/Export Capability:**
- Problem: No way to print slides or export presentation to PDF/image format. Presentation only works in browser.
- Blocks: Cannot share static version with attendees
- Fix: Add print stylesheet. Implement export-to-PDF functionality.

**No Speaker Notes:**
- Problem: No way to add speaker notes or presenter view. All content is visible to audience.
- Blocks: Presenter cannot use notes without separate document
- Fix: Add note-taking functionality, keyboard shortcut for presenter mode.

**No Accessibility Features:**
- Problem: Presentation lacks ARIA labels, alt text for decorative images, semantic HTML structure. Video captions/transcripts missing.
- Blocks: Presentation inaccessible to screen reader users, deaf/hard of hearing users
- Fix: Add ARIA labels. Implement keyboard navigation (already has arrow keys, good). Add video captions. Use semantic HTML.

**No Analytics/Tracking:**
- Problem: No way to track which slides audience spends time on, where they pause videos, etc.
- Blocks: Cannot assess engagement
- Fix: Add optional analytics (with user consent). Track slide views, video play/pause events.

## Test Coverage Gaps

**No Slide Navigation Tests:**
- What's not tested: changeSlide() function, boundary conditions (first/last slide), animation locking
- Files: `AAC-Presentation-main/index.html` (lines 3482-3549)
- Risk: Bug in navigation could make presentation unusable. Fast clicking could break state.
- Priority: High

**No Step-Through Slide Tests:**
- What's not tested: revealNextStep(), hideLastStep(), step state across navigation
- Files: `AAC-Presentation-main/index.html` (lines 3401-3437)
- Risk: Step animations could fail silently or become inconsistent
- Priority: High

**No Video Player Tests:**
- What's not tested: Plyr initialization, error handling, pause-on-slide-change
- Files: `AAC-Presentation-main/index.html` (lines 3615-3628)
- Risk: Video playback failures not caught until live presentation
- Priority: Medium

**No Keyboard/Touch Input Tests:**
- What's not tested: Arrow key handling, touch swipe thresholds, event listener conflicts
- Files: `AAC-Presentation-main/index.html` (lines 3560-3602)
- Risk: Input handling could fail on certain devices or browsers
- Priority: Medium

**No Visual Regression Tests:**
- What's not tested: CSS rendering, animations, responsive layout at different viewport sizes
- Files: `AAC-Presentation-main/index.html` (CSS: lines 16-1560)
- Risk: Design could break on mobile or different browsers without notice
- Priority: Low

## Dependencies at Risk

**Plyr 3.8.4 from CDN:**
- Risk: Version is pinned but CDN could go down or file could be removed. No fallback if Plyr fails to load.
- Impact: Videos become unplayable if CDN fails or version changes incompatibly
- Migration plan: Host Plyr locally. Add fallback to native HTML5 video player. Implement error handling and recovery.

**Google Fonts from CDN:**
- Risk: Requires internet connection. Google could change API or block requests.
- Impact: Presentation appearance breaks without fonts
- Migration plan: Download fonts as WOFF2, self-host. Add system font fallbacks.

## Scaling Limits

**Single-File Deployment:**
- Current capacity: Fine for single presentation, single presenter
- Limit: Cannot create multiple presentations, branch versions, or collaborate easily
- Scaling path: Move to modular presentation system. Use templating. Create separate HTML files for each presentation topic.

**Memory for Video Players:**
- Current capacity: 5 videos in array, each with Plyr instance
- Limit: Creating multiple Plyr instances could slow older devices
- Scaling path: Implement lazy-loading of Plyr. Destroy players when not visible.

**CSS Load Time:**
- Current capacity: 1560 lines of inline CSS
- Limit: CSS grows with each new slide or feature
- Scaling path: Extract CSS to separate file. Use CSS minification and extraction.

---

*Concerns audit: 2026-02-04*
