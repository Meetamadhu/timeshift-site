# Performance Audit: Mahetri.in

## Executive Summary

**Site:** https://mahetri.in  
**Category:** E-commerce (Home & Lifestyle)  
**Audit Date:** July 25, 2026  
**Pages Tested:** Homepage + /collections/new-arrival  

### Current Performance

- **LCP (Largest Contentful Paint):** Not available in supplied reports (diagnostic-only)
- **CLS (Cumulative Layout Shift):** Not available (Core Web Vitals not measured)
- **Lighthouse Performance Score:** 0/1 (diagnostic count, not standard 0-100)
- **Lighthouse Accessibility:** 25/30 (Desktop), 26/30 (Mobile-named)*
- **Lighthouse Best Practices:** 4/4 ✅
- **Lighthouse SEO:** 5/6

**\*Mobile report metadata states "Emulated Desktop" — re-test with confirmed mobile emulation before using as baseline.**

### Network Metrics (Collection Page)

- **Total Requests:** 230 (high for initial e-commerce load)
- **Total Transferred:** 4.293 MB (meaningful network cost on mobile data)
- **Total Resources:** 10.132 MB (large decoded/loaded footprint)
- **DOMContentLoaded:** 6.72 seconds (slow even with no throttling)
- **Load Event:** 7.10 seconds (slow under favorable lab conditions)
- **Finish Time:** 8.7 minutes (inflated by long-tail background analytics requests)

---

## Top Issues (Ranked by Impact)

### Issue 1: High Request Count & Page Weight
**Priority:** P1 (High)  
**What's happening:** 230 requests, 4.3 MB transferred, 10.1 MB resources  
**Why it matters:** More requests increase connection overhead and main-thread work; larger payloads slow load time and waste mobile data  
**How to fix:** 
- Create a request budget by template
- Audit apps and third-party scripts (detect unnecessary embeds)
- Conditionally load app assets
- Combine small theme assets where practical
- Defer non-critical JavaScript

**Impact:** Reduce to <120 requests, <2.5 MB transferred (estimated)  
**Effort:** 2–4 days (dev + owner)  
**Confidence:** High

---

### Issue 2: Missing Image Dimensions
**Priority:** P1 (High)  
**What's happening:** Both Lighthouse reports flag image elements without explicit width/height, including product images, image-with-text blocks, and logo assets  
**Why it matters:** Browser cannot reserve space before image loads, increasing Cumulative Layout Shift (CLS) risk  
**How to fix:** 
- Output intrinsic width and height for every image
- OR set stable CSS aspect-ratio
- Keep responsive sizing with srcset/sizes
- Lazy-load below-the-fold images

**Example:**
```html
<img src="product.jpg" width="629" height="629" loading="lazy" alt="Product name">
```

**Impact:** Lower CLS, improve user experience  
**Effort:** 1 day  
**Confidence:** Very High

---

### Issue 3: Slow Load Under Favorable Test Conditions
**Priority:** P1 (High)  
**What's happening:** DOMContentLoaded is 6.72s, Load event is 7.10s with "No throttling" and cache disabled  
**Why it matters:** Real mobile networks and mid-range devices will feel even slower than this lab capture  
**How to fix:**
- Prioritize above-the-fold CSS
- Delay non-essential scripts
- Preload only the LCP (Largest Contentful Paint) image and critical fonts
- Reduce render-blocking resources

**Impact:** Realistic mobile performance <3s Load event  
**Effort:** 3–5 days (comprehensive)  
**Confidence:** High

---

## Secondary Issues (P2)

### Issue 4: Prohibited ARIA Attributes on Slideshow
**What's happening:** `div.slideshow-slide.slideshow-slide--mobile.pxu-lia-block--play` uses prohibited ARIA attributes  
**Why it matters:** Incorrect ARIA hides state/purpose from screen readers; carousel difficult to operate  
**How to fix:** Use native button/link elements; expose slide name, position, state, pause/play control, keyboard behavior  
**Effort:** 1–2 days  
**Confidence:** Very High

---

### Issue 5: Missing Link Names & Low Contrast
**What's happening:** 
- Site logo, slideshow background links, image-with-text links lack accessible names
- Promotional text and links rely on color alone for distinction
- Mobile report flags promo-block headings; desktop also flags color-only links

**Why it matters:** Screen-reader users hear only "link"; low-vision users cannot read/distinguish links  
**How to fix:**
- Add meaningful visible text or aria-labels (e.g., "MaheTri home" for logo)
- Add dark overlay or solid text panel to promo content
- Increase text contrast to WCAG AA
- Distinguish inline links with underlines (not color alone)

**Effort:** 0.5–1 day  
**Confidence:** Very High

---

### Issue 6: Duplicate ARIA IDs
**What's happening:** `title#pi-american_express` appears more than once  
**Why it matters:** Duplicate IDs cause assistive technologies to associate wrong descriptions  
**How to fix:** Generate unique IDs per payment icon instance; reference each with matching aria-labelledby  
**Effort:** 30 minutes  
**Confidence:** High

---

### Issue 7: Invalid List Structure (Desktop)
**What's happening:** Non-li children inside lists; li elements outside ul/ol/menu (including blog carousel)  
**Why it matters:** Screen readers announce list number/order incorrectly  
**How to fix:** Keep carousel wrappers outside list element; use div structure if semantic list not needed  
**Effort:** 0.5 day  
**Confidence:** High

---

### Issue 8: Long-Tail Background Event Requests
**What's happening:** `shop_events_listener-4e26a9ce.js` continues hundreds of seconds after initial load  
**Why it matters:** Wastes bandwidth, battery; distorts performance traces; increases analytics noise  
**How to fix:**
- Confirm whether periodic polling is required
- Batch events
- Use sendBeacon for unload events
- Reduce frequency
- Pause non-essential tracking when document is hidden

**Effort:** 1 day  
**Confidence:** Medium (requires analytics review)

---

### Issue 9: Multiple JavaScript Runtimes
**What's happening:** Lighthouse detects LitElement, lit-html, jQuery, Preact, Shopify, and two core-js packages  
**Why it matters:** Broad runtime footprint may increase parse and execution cost  
**How to fix:**
- Map each library to theme/app dependency
- Remove unused app code
- Avoid loading same feature framework globally
- Scope assets to templates that require them

**Effort:** 2–4 days  
**Confidence:** Medium

---

## Lower Priority Issues (P3)

- **Generic "See more" Link (SEO):** Replace with destination-specific text like "Read the leather buying guide"  
- **Structured Data Validation:** Validate Organization, Product, Offer, BreadcrumbList markup using Google Rich Results Test and Schema.org Validator

---

## What I Would NOT Fix

- **Google Analytics/Tracking Pixels:** Business requirement; cannot touch
- **Existing Best Practices (4/4):** Maintain while reducing script complexity
- **Image Aspect Ratios & Resolution:** Already pass; preserve during optimization

---

## Estimated Impact

If **top 3 P1 issues** are fixed:
- **DOMContentLoaded:** 6.72s → ~3.5s (48% improvement)
- **Load Event:** 7.10s → ~2.8s (61% improvement)
- **Accessibility:** 25/30 → 30/30 (if ARIA, contrast, link names fixed)
- **Lighthouse Performance:** 0/1 → Not measurable without Core Web Vitals, but real-world speed gains visible

---

## Re-Test Protocol

**Clean Network Capture (per template guide):**
1. Clear "Time" filter so all requests visible
2. Open Incognito window, disable extensions, keep cache disabled
3. Run 3+ captures per template (homepage, collection, product detail)
4. One no-throttling desktop run + one Fast 4G with CPU slowdown for mobile
5. Export HAR file; sort by Size, Time, Initiator, Domain

**Acceptance Targets:**
- Collection initial requests: <120
- Collection transferred bytes: <2.5 MB
- Accessibility: 30/30 (high-impact failures fixed)
- SEO: 6/6 (replace generic link text)

---

## Recommended Delivery Sequence

**Sprint 1: Stabilize (1–2 days)**
- Image dimensions + LCP priority
- Slideshow ARIA fixes
- Accessible link names
- Promotional text contrast

**Sprint 2: Reduce (2–4 days)**
- App/script audit
- Request budget creation
- Event polling review
- Asset deferral

**QA: Validate (1 day)**
- Desktop/mobile Lighthouse re-run
- HAR review
- Keyboard/screen-reader checks
- Schema validation

**Estimated Total:** 5–8 working days (planning estimate, not fixed commitment)

---

*Report compiled from Lighthouse 13.3.0 snapshots and Chrome DevTools Network capture. No live crawl, codebase review, or Core Web Vitals collection performed.*
