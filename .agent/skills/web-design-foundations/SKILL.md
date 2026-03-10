---
name: web-design-foundations
description: >
  Universal baseline skill for ALL web design and development projects. This skill
  MUST be loaded for every website, landing page, web app, portfolio, e-commerce
  store, dashboard, SaaS marketing site, or any other web interface — regardless
  of industry sector. It provides the foundational design principles, technical
  stack decisions, accessibility standards, performance baselines, SEO requirements,
  and code conventions that every project is built on. Trigger for ANY of these:
  "build a website", "design a landing page", "create a web page", "make a
  portfolio site", "develop a frontend", "build a homepage", "design a UI",
  "create a web app", "make a responsive site", "build a page for", "design a
  site for", or any request involving HTML, CSS, JavaScript, React, Next.js,
  or frontend development.
---

# Web Design Foundations

Universal design and development baseline for every web project. This skill
establishes the laws, standards, and technical infrastructure that apply to
ALL websites — regardless of sector, client, or aesthetic direction.

---

## How This Skill Works With Sector Skills

1. **Load order**: Read this skill FIRST. Then load and read the sector-specific
   skill (e.g., `tech-saas-startups-web-design`, `healthcare-web-design`).
2. **Override logic**:
   - **Sector skills override this skill** on aesthetic choices: colors, fonts,
     imagery style, animation intensity, visual mood, and layout density.
   - **This skill overrides sector skills** on technical choices: frameworks,
     accessibility requirements, performance baselines, code conventions,
     SEO standards, and responsive breakpoints.
3. **When no sector skill exists**: This skill provides sufficient defaults to
   build a professional website. Use the design principles here as the baseline
   and make aesthetic decisions based on client requirements.
4. **Conflict resolution**: If a sector skill recommends something that violates
   an accessibility or performance rule in this skill, this skill wins. Never
   sacrifice accessibility or performance for aesthetics.

---

## Table of Contents — Reference Files

Open the relevant reference file when you need detailed guidance on a topic.
The main SKILL.md contains the project checklist, stack cheatsheet, and override
rules. Deep guidance lives in the reference files.

| Topic | File | What It Covers |
|-------|------|----------------|
| Design Principles | [design-principles.md](references/design-principles.md) | Typography, color theory, layout, motion, psychology, navigation, responsive design |
| Tech Stack | [tech-stack.md](references/tech-stack.md) | Frameworks, CSS, animation libraries, icons, SVG, fonts, components, CMS, forms, images, hosting |
| Accessibility | [accessibility.md](references/accessibility.md) | WCAG 2.1 AA requirements, semantic HTML, ARIA, keyboard nav, screen readers, testing |
| Performance | [performance.md](references/performance.md) | Core Web Vitals, font loading, image optimization, JS/CSS optimization, caching, auditing |
| Code Conventions | [code-conventions.md](references/code-conventions.md) | File structure, CSS conventions, TypeScript standards, Git workflow |
| SEO | [seo.md](references/seo.md) | Meta tags, Open Graph, structured data, sitemap, robots.txt, heading hierarchy |

---

## Universal Design Defaults

When no sector skill is loaded, use these defaults:

**Typography**
- Heading font: Inter (Google Fonts)
- Body font: Inter (Google Fonts)
- Mono font: JetBrains Mono (Google Fonts)
- Body size: 1rem (16px)
- Body line-height: 1.6
- Max line width: 65ch
- Heading letter-spacing: -0.02em

**Color**
- Follow the 60-30-10 rule: 60% neutral, 30% secondary, 10% accent
- Minimum contrast: 4.5:1 for body text, 3:1 for large text (WCAG AA)
- Always provide both light and dark mode via CSS custom properties

**Layout**
- Grid: 12-column, 1280px max-width, 24px gutter
- Base unit: 8px — all spacing in multiples of 8
- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128px
- Mobile-first CSS — always

**Animation**
- Default level: Medium
- Micro-interactions: 100–200ms, ease-out
- Transitions: 200–500ms, ease-in-out
- Always implement `prefers-reduced-motion: reduce`

**Navigation**
- Sticky header, max 7 nav items
- Mobile: hamburger menu triggering slide-out or overlay
- 44x44px minimum touch targets on all interactive elements

---

## Project Kickoff Checklist

Run through this checklist at the START of every project before writing code.

### Discovery
- [ ] Identify the sector → load the appropriate sector skill
- [ ] Clarify the primary goal (leads, sales, bookings, awareness, portfolio)
- [ ] Identify the primary audience (age range, device preference, tech literacy)
- [ ] Clarify existing brand assets (logo, brand guide, colors, fonts)
- [ ] Determine CMS requirement (does client need to edit content?)
- [ ] Determine timeline and budget tier (affects framework and component choices)
- [ ] Identify must-have pages and features

### Technical Setup
- [ ] Choose framework per [tech-stack.md](references/tech-stack.md) decision matrix
- [ ] Initialize project with TypeScript enabled
- [ ] Set up ESLint + Prettier with shared config
- [ ] Configure CSS approach (Tailwind with design tokens OR CSS custom properties)
- [ ] Set up font loading: self-host woff2, preload critical fonts, `font-display: swap`
- [ ] Configure image optimization pipeline (Next.js Image, or manual WebP/AVIF)
- [ ] Initialize Git with conventional commits and `.gitignore`
- [ ] Set up folder structure per [code-conventions.md](references/code-conventions.md)

### Design Decisions
- [ ] Load sector skill → identify aesthetic direction
- [ ] Choose font pairing from sector skill (or use Inter default)
- [ ] Choose color palette from sector skill (or build custom using 60-30-10)
- [ ] Define spacing scale and grid (default: 8px base, 12-col, 1280px max)
- [ ] Define animation intensity level (Low / Medium / High)
- [ ] Determine dark mode requirement (yes / no / optional toggle)

### Pre-Launch
- [ ] Lighthouse audit: all scores ≥ 90
- [ ] axe DevTools accessibility audit: zero critical violations
- [ ] Test on real mobile device (not just DevTools emulation)
- [ ] Keyboard navigation end-to-end: every interactive element reachable
- [ ] Validate all meta tags and Open Graph tags (use metatags.io)
- [ ] All images have appropriate alt text
- [ ] Font loading does not cause visible FOUT on 3G connection
- [ ] Test with `prefers-reduced-motion: reduce` enabled
- [ ] Test with screen reader (NVDA on Windows, VoiceOver on Mac)
- [ ] Verify Core Web Vitals: LCP < 2.5s, INP < 200ms, CLS < 0.1
- [ ] Run PageSpeed Insights on both mobile and desktop
- [ ] Check responsive behavior at all breakpoints (375, 768, 1024, 1280, 1536px)
- [ ] Verify all forms submit correctly and show proper error states
- [ ] Check 404 page exists and is styled
- [ ] Validate sitemap.xml and robots.txt

---

## Non-Negotiable Rules

These rules cannot be overridden by any sector skill or client request:

### Accessibility
1. Every website meets WCAG 2.1 AA or higher
2. All interactive elements have 44x44px minimum touch targets
3. Focus styles are always visible — never `outline: none` without replacement
4. All images have alt text (decorative images use `alt=""`)
5. Forms have associated labels and visible error states
6. `prefers-reduced-motion` disables all non-essential animations
7. Color is never the sole means of conveying information

### Performance
1. Largest Contentful Paint (LCP) < 2.5 seconds
2. Interaction to Next Paint (INP) < 200 milliseconds
3. Cumulative Layout Shift (CLS) < 0.1
4. All fonts use `font-display: swap` and are preloaded
5. Images are served in WebP/AVIF with responsive srcset
6. Third-party scripts load async and are audited for performance cost
7. No render-blocking CSS or JS in the critical path

### Code Quality
1. TypeScript on every project — no exceptions
2. ESLint + Prettier enforced — no commit without passing lint
3. Mobile-first CSS — all styles start from smallest viewport
4. Semantic HTML — use `nav`, `main`, `article`, `section`, `header`, `footer`
5. Conventional commits — every commit message follows the format

---

## Responsive Breakpoints (Universal)

Use these breakpoints across all projects. Sector skills do not override these.

| Name | Breakpoint | Usage |
|------|-----------|-------|
| sm   | 640px     | Large phones in landscape |
| md   | 768px     | Tablets in portrait |
| lg   | 1024px    | Tablets in landscape, small laptops |
| xl   | 1280px    | Standard desktops |
| 2xl  | 1536px    | Wide desktops, high-res displays |

**Container padding by breakpoint:**
- < 640px: 16px horizontal padding
- 640–767px: 24px
- 768–1023px: 32px
- 1024–1279px: 48px
- 1280px+: auto-centered with max-width

**Mobile-first cascade logic**: Write base styles for the smallest screen. Use
`min-width` media queries to add complexity as the viewport grows. Never write
desktop-first CSS that is then overridden for mobile.

```css
/* BASE: mobile (< 640px) */
.grid { grid-template-columns: 1fr; gap: 16px; }

/* sm: 640px+ */
@media (min-width: 640px) { .grid { grid-template-columns: repeat(2, 1fr); gap: 24px; } }

/* lg: 1024px+ */
@media (min-width: 1024px) { .grid { grid-template-columns: repeat(3, 1fr); gap: 32px; } }

/* xl: 1280px+ */
@media (min-width: 1280px) { .grid { grid-template-columns: repeat(4, 1fr); gap: 32px; } }
```

**Touch vs. pointer**: Use `@media (hover: hover)` to scope hover effects to
pointer devices only. Touch devices should never rely on hover for information.

```css
/* Only apply hover effects on devices that support hover */
@media (hover: hover) {
  .card:hover { transform: translateY(-4px); box-shadow: 0 8px 24px rgba(0,0,0,0.12); }
}
```

---

## Quick-Reference Tech Stack Cheatsheet

> Copy-paste these values at the start of any new project.

```
UNIVERSAL WEB DESIGN FOUNDATIONS — STACK CHEATSHEET

FRAMEWORK          → Next.js (App Router) / Astro (static/content) / Vanilla HTML (simple)
STYLING            → Tailwind CSS 4 + CSS custom properties / Vanilla CSS for small projects
ANIMATIONS         → GSAP + ScrollTrigger (scroll) / Framer Motion (React) / CSS-only (micro)
ICONS              → Lucide Icons (primary) / Phosphor Icons (alternative)
SVG OPTIMIZATION   → SVGO (CLI or Figma plugin)
FONTS              → Google Fonts or self-hosted woff2 / font-display: swap / preload critical
IMAGES             → WebP + AVIF with srcset / Next.js Image component / Cloudinary (CDN)
FORMS              → React Hook Form + Zod validation / Formspree (simple) / custom API (complex)
CMS (if needed)    → Sanity (headless) / WordPress (traditional) / Tina (Git-based)
STATE (if needed)  → Zustand (simple) / Jotai (atomic) / React Context (minimal)
HOSTING            → Vercel (primary) / Netlify (alternative) / Railway (backend)
PERFORMANCE AUDIT  → Lighthouse CI + PageSpeed Insights + WebPageTest
ACCESSIBILITY TEST → axe DevTools + NVDA + VoiceOver
BUILD TOOL         → Vite (standalone) / Next.js bundler (Next projects) / Astro (content sites)
TYPE CHECKING      → TypeScript (strict mode)
LINTING            → ESLint + Prettier (enforced pre-commit)

BREAKPOINTS        → sm:640 / md:768 / lg:1024 / xl:1280 / 2xl:1536
GRID               → 12-col / 1280px max / 24px gutter / 8px base unit
SPACING SCALE      → 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 (px)
CONTRAST MIN       → 4.5:1 body text / 3:1 large text + UI elements
TOUCH TARGET       → 44x44px minimum
CORE WEB VITALS    → LCP<2.5s / INP<200ms / CLS<0.1
```
