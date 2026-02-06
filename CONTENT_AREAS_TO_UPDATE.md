# Content Areas Needing Updates

**Analysis Date:** February 6, 2026  
**Presentation:** Speech Generating Devices: Empowering Communication  
**File:** `index.html`

---

## 1. AAC Presenter Video Slides (Incomplete Content)

**Location:** Lines 1943-2019 in `index.html`

**Issue:** The "Meet Tucker," "Meet Steven," and "Meet James" slides currently contain placeholder content instead of actual embedded videos. Each slide shows:
- A dashed border video placeholder box
- Text saying "Insert video here"
- Generic descriptions like "Hear [Name] share his experiences as an AAC user..."

**What Needs to Be Done:**
- Replace placeholder boxes with actual embedded video elements
- Add specific biographical information about each AAC presenter
- Include personalized descriptions of what each person shares in their video
- Consider adding specific quotes or key points from each presenter's message

**Current Placeholder Example (Tucker's slide):**
```html
<!-- Video Placeholder -->
<div style="width: 100%; max-width: 720px; aspect-ratio: 16/9; background: linear-gradient(135deg, var(--green-pale) 0%, var(--bg-off-white) 100%); border-radius: 16px; display: flex; flex-direction: column; align-items: center; justify-content: center; border: 3px dashed var(--green); position: relative;">
  <p style="font-size: 20px; color: var(--green-dark); font-weight: 600;">Tucker's Video</p>
  <p style="font-size: 14px; color: var(--text-light); margin-top: 8px;">Insert video here</p>
</div>
```

**Priority:** High - These are key testimonial slides from AAC users

---

## 2. Stepping Into AAC Resource Slide (Missing Assets & Links)

**Location:** Lines 3141-3187 in `index.html`

**Issue:** This slide promoting the Angelman Syndrome Foundation's "Stepping Into AAC" program has incomplete content:
- Placeholder image that says "[Add image here]" instead of the actual promo graphic
- No direct link to access the resource
- No URL to the Angelman Syndrome Foundation's program page

**What Needs to Be Done:**
- Add the actual promotional image for "Stepping Into AAC"
- Include a direct link/URL to the program (e.g., `angelman.org/stepping-into-aac` or similar)
- Add a QR code for easy mobile access during live presentations
- Consider adding contact information for the Angelman Syndrome Foundation

**Current Placeholder:**
```html
<div style="background: linear-gradient(135deg, var(--green-pale) 0%, var(--blue-pale) 100%); border: 3px dashed var(--green); border-radius: 16px; padding: 40px; display: flex; flex-direction: column; align-items: center; justify-content: center; min-height: 280px;">
  <div style="font-size: 48px; color: var(--green); margin-bottom: 12px;">📷</div>
  <p style="color: var(--green-dark); font-weight: 600; font-size: 16px; text-align: center;">Stepping Into AAC<br>Promo Image</p>
  <p style="color: var(--text-light); font-size: 13px; margin-top: 8px;">[Add image here]</p>
</div>
```

**Priority:** Medium - Important resource for families but slide is still functional

---

## 3. Funding Information Slide (Needs Expansion & Updates)

**Location:** Lines 3065-3104 in `index.html`

**Issue:** The "Funding Your Speech Generating Device" slide provides basic funding information but could benefit from significant expansion:

**Current Coverage (What's There):**
- General mention of Medicare, Medicaid, Private Insurance, School Districts
- Brief mention of Ohio BVR, AT Loans, Manufacturer Payment Plans, Nonprofit Grants
- General statement about handling paperwork

**What Needs to Be Expanded:**

### A. Insurance Coverage Details
- **Medicare:** Add specific information about the SGD benefit under Medicare Part B, documentation requirements, and the Letter of Medical Necessity process
- **Medicaid:** Note that coverage varies by state; add Ohio-specific Medicaid program details (since presenter is in Ohio)
- **Private Insurance:** Add information about appeal rights and typical turnaround times

### B. Ohio-Specific Resources
- **Ohio Assistive Technology Program (OATP):** Add contact info and link (https://www.ataccess.org/)
- **Ohio Bureau of Vocational Rehabilitation:** Add more detail about eligibility and process
- **Ohio Medicaid Waiver Programs:** Mention relevant waivers that cover AAC (e.g., SELF Waiver, Level One Waiver)

### C. Additional Funding Sources to Add
- **AAC Funding Help organizations:** UCP, United Healthcare Children's Foundation, First Hand Foundation
- **Device manufacturer loaner/demo programs**
- **Crowdfunding guidance** (many families use GoFundMe)
- **Regional AACLC (Augmentative and Alternative Communication Learning Center)** resources

### D. Updated Information
- Current average costs for popular SGD options (2025-2026 pricing)
- Timeline expectations for insurance approval (with new 2024-2025 CMS guidelines if applicable)
- Links to resources like ASHA's AAC Funding page

**Suggested Additions:**
```html
<!-- New info box for specific funding links -->
<div class="info-box" style="margin-top: 20px; border-left: 4px solid var(--green);">
  <h3 style="color: var(--green);">Helpful Funding Resources</h3>
  <ul>
    <li><a href="https://www.ataccess.org/" target="_blank">Ohio Assistive Technology (OATP)</a></li>
    <li><a href="https://rsc.ohio.gov/" target="_blank">Ohio Rehabilitation Services Commission</a></li>
    <li><a href="https://www.asha.org/public/speech/disorders/AAC/" target="_blank">ASHA AAC Resources</a></li>
  </ul>
</div>
```

**Priority:** Medium-High - Funding is a major barrier and families need comprehensive information

---

## Summary

| Content Area | Location | Priority | Type of Update |
|--------------|----------|----------|----------------|
| AAC Presenter Videos | Lines 1943-2019 | High | Add missing video content |
| Stepping Into AAC | Lines 3141-3187 | Medium | Add promo image & URL |
| Funding Information | Lines 3065-3104 | Medium-High | Expand with current details |

---

## Next Steps

1. **Video Content:** Coordinate with Tucker, Steven, and James (or their families) to obtain video testimonials
2. **Resource Links:** Contact Angelman Syndrome Foundation for proper promotional materials and URL
3. **Funding Research:** Verify current (2026) Medicare/Medicaid requirements and update accordingly
4. **Ohio Resources:** Confirm current contact information and URLs for Ohio-specific programs

---

*Analysis prepared for myVoice LLC AAC Presentation*
