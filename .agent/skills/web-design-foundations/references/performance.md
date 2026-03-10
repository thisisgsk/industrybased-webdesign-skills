# Performance Baseline Reference

**Performance is not optional.** Every project must meet Core Web Vitals thresholds before launch.

---

## Core Web Vitals Targets

| Metric | Target | What It Measures | Common Failure Causes |
|--------|--------|-----------------|----------------------|
| **LCP** | < 2.5s | Time until largest visible element renders | Slow server, render-blocking CSS/JS, large images, slow fonts |
| **INP** | < 200ms | Responsiveness to user input | Heavy JS execution, long main-thread tasks, unoptimized handlers |
| **CLS** | < 0.1 | Visual stability — elements shifting | Images without dimensions, dynamic content injection, FOUT |

---

## Font Loading Optimization

1. **Preload** critical font in `<head>`:
   ```html
   <link rel="preload" href="/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin>
   ```
2. **font-display: swap** on body fonts. **font-display: optional** for decorative fonts.
3. **Self-host** instead of CDN — eliminates DNS lookup overhead.
4. **woff2 only** — full support, best compression.
5. **Subset** to needed character sets only.
6. **Variable fonts** when using 3+ weights of the same family.

### Preventing Font CLS
Use fallback font metrics matching:
```css
@font-face {
  font-family: 'Inter Fallback';
  src: local('Arial');
  ascent-override: 90.49%;
  descent-override: 22.56%;
  size-adjust: 107.06%;
}
body { font-family: 'Inter', 'Inter Fallback', sans-serif; }
```
Use [Fontaine](https://github.com/unjs/fontaine) or Next.js font optimization to generate values.

---

## Image Optimization Checklist

- [ ] All images in **WebP** or **AVIF** (not JPEG/PNG)
- [ ] All images include `width` and `height` attributes (prevents CLS)
- [ ] Above-fold images: `loading="eager"` or Next.js `priority`
- [ ] Below-fold images: `loading="lazy"`
- [ ] Responsive images use `srcset` and `sizes`
- [ ] Hero images ≤ 200KB, card images ≤ 50KB, logos ≤ 10KB
- [ ] CSS `aspect-ratio` reserves space before load

---

## CSS Optimization

- Inline critical above-fold CSS in `<head>` for fastest FCP
- Defer non-critical CSS with `preload`/`onload` pattern
- Avoid deeply nested selectors (3+ levels)
- Never use `@import` in CSS — blocks rendering serially
- Purge unused CSS in production (Tailwind auto-purges, PurgeCSS for vanilla)
- Minimize expensive properties: `box-shadow`, `filter`, `backdrop-filter`

---

## JavaScript Optimization

| Script Type | Strategy | Implementation |
|------------|----------|----------------|
| Critical above-fold | Inline | `<script>` in head (< 1KB) |
| App bundle | Defer | `<script defer src="app.js">` |
| Analytics | Async | `<script async src="analytics.js">` |
| Third-party widgets | Dynamic | Load via Intersection Observer |
| Non-essential features | Lazy | `import()` on user trigger |

### Bundle Size Rules
- Total JS: target < 200KB gzipped for marketing sites
- Check deps with `npx bundlephobia <package>` before installing
- Tree-shake: `import { map } from 'lodash-es'` not `import _ from 'lodash'`
- Code-split by route (Next.js/Astro do this automatically)
- No single JS task > 50ms (break with `requestIdleCallback`)

---

## Third-Party Scripts

1. **Audit** every script for performance impact before adding
2. **Load async** — all analytics, chat, tracking must not block render
3. **Delay** non-essential scripts until after page load or user interaction
4. **Use Partytown** for moving analytics to web workers
5. **Measure**: If Lighthouse drops > 5 points after adding, find an alternative

---

## Caching Strategy

| Resource | Cache Duration | Header |
|----------|---------------|--------|
| HTML pages | No cache / revalidate | `Cache-Control: no-cache` |
| CSS/JS (hashed names) | 1 year | `Cache-Control: public, max-age=31536000, immutable` |
| Fonts (woff2) | 1 year | `Cache-Control: public, max-age=31536000, immutable` |
| Images (CDN) | 1 year | `Cache-Control: public, max-age=31536000` |
| API responses | Short/varies | `Cache-Control: private, max-age=60` |

Use hashed filenames for static assets — cache aggressively, filename changes bust cache.

---

## Pre-Launch Audit

### Tools (In Order)
1. **Lighthouse** (Chrome DevTools) — mobile + desktop, all scores ≥ 90
2. **PageSpeed Insights** — real-world + lab data, mobile + desktop
3. **WebPageTest** — multiple locations, check waterfall for blocking resources
4. **Bundle Analyzer** — `next-bundle-analyzer` or Vite inspect plugin

### Performance Checklist
- [ ] Lighthouse Performance ≥ 90 (mobile), ≥ 95 (desktop)
- [ ] LCP < 2.5s on mobile 4G
- [ ] INP < 200ms for all interactions
- [ ] CLS < 0.1
- [ ] Total page weight < 1.5MB
- [ ] Total JS < 200KB gzipped
- [ ] Fonts preloaded with font-display: swap
- [ ] Images in WebP/AVIF with srcset
- [ ] No render-blocking CSS/JS in critical path
- [ ] Third-party scripts async and audited
- [ ] HTTP cache headers correct
- [ ] GZIP/Brotli compression enabled
