# Design Principles Reference

## Typography Fundamentals

### Hierarchy Rules
- **H1**: One per page. The primary statement. 3–4.5rem, weight 700–800.
- **H2**: Major section dividers. 2–3rem, weight 600–700.
- **H3**: Subsection headers within H2 blocks. 1.25–1.5rem, weight 600.
- **H4**: Rare. Card titles or minor groupings. 1.125rem, weight 600.
- **Body**: Default reading text. 1rem (16px minimum), weight 400.
- **Caption/Label**: Metadata, timestamps, legal. 0.75–0.875rem, weight 400–500.
- Never skip heading levels (H1 → H3). Screen readers and SEO depend on correct nesting.

### Readability Standards
- Minimum body font size: **16px** (1rem). Never smaller for primary reading text.
- Line-height: **1.5–1.7** for body text. 1.05–1.2 for headings.
- Optimal line length (measure): **45–75 characters** per line. Target **65ch**.
- Paragraph spacing: 1–1.5em margin-bottom between paragraphs.
- Never justify body text on the web — it creates uneven word spacing without hyphenation.

### Font Pairing Logic
- **Contrast principle**: Pair fonts that differ in at least one axis — serif + sans, geometric + humanist, heavy + light.
- **Mood matching**: Both fonts must share the same emotional register. A playful heading font + a formal body font creates dissonance.
- **Never pair two fonts from the same classification** (two geometric sans, two transitional serifs). Use weight/size contrast on a single family instead.
- **Safe default**: Use a single font family (e.g., Inter) with weight variation. A second font is only justified when it adds meaningful contrast.

### Responsive Type Scaling
Use CSS `clamp()` for fluid type that scales smoothly between breakpoints:

```css
/* Fluid type: min 1rem at 375px, max 1.125rem at 1280px */
body { font-size: clamp(1rem, 0.95rem + 0.25vw, 1.125rem); }

/* Fluid heading: min 2rem at 375px, max 3.5rem at 1280px */
h1 { font-size: clamp(2rem, 1.2rem + 3.5vw, 3.5rem); }

/* Fluid H2: min 1.5rem at 375px, max 2.5rem at 1280px */
h2 { font-size: clamp(1.5rem, 1rem + 2vw, 2.5rem); }
```

Use [Utopia Fluid Type Calculator](https://utopia.fyi/type/calculator/) to generate scales.

### Web Font Loading
1. **Format**: Serve only `woff2`. It has universal browser support and the best compression.
2. **Preload** the critical font (body weight 400) in `<head>`:
   ```html
   <link rel="preload" href="/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin>
   ```
3. **font-display**: Use `swap` for body text (shows fallback immediately). Use `optional` for decorative fonts (skip if not loaded fast enough).
4. **Subset**: Strip unused character sets (Cyrillic, Greek) if not needed. Use [glyphhanger](https://github.com/filamentgroup/glyphhanger) or Google Fonts `&text=` parameter.
5. **Variable fonts**: Prefer them when using 3+ weights of the same family. One file replaces multiple weight files.

### When System Fonts Are Acceptable
- Internal tools, admin dashboards, and prototypes
- Performance-critical pages where every KB matters
- When the sector skill does not specify a custom font

System font stack:
```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

---

## Color Theory Applied to Web

### The 60-30-10 Rule
- **60%**: Dominant color — backgrounds and large surfaces (neutral/muted)
- **30%**: Secondary color — cards, sections, supporting areas
- **10%**: Accent color — CTAs, links, highlights, interactive elements
- **Breaking it**: Only break this rule when the sector skill explicitly calls for it (e.g., high-saturation fintech brands). Even then, keep accent usage under 15%.

### Contrast Requirements (WCAG 2.1)
| Context | Minimum Ratio | Standard |
|---------|--------------|----------|
| Body text (< 18px / < 14px bold) | 4.5:1 | WCAG AA |
| Large text (≥ 18px / ≥ 14px bold) | 3:1 | WCAG AA |
| UI components and graphical objects | 3:1 | WCAG AA |
| Body text (enhanced) | 7:1 | WCAG AAA |

Use [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) or the browser DevTools color picker.

### Color Token Architecture
Build a three-layer token system using CSS custom properties:

```css
/* Layer 1: Primitives (raw values) */
:root {
  --color-blue-50: #eff6ff;
  --color-blue-500: #3b82f6;
  --color-blue-900: #1e3a5f;
  --color-gray-50: #f9fafb;
  --color-gray-900: #111827;
}

/* Layer 2: Semantic tokens (purpose-driven) */
:root {
  --color-bg-primary: var(--color-gray-50);
  --color-bg-surface: #ffffff;
  --color-text-primary: var(--color-gray-900);
  --color-text-secondary: #6b7280;
  --color-accent: var(--color-blue-500);
  --color-border: #e5e7eb;
}

/* Layer 3: Dark mode override */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg-primary: #0a0a0a;
    --color-bg-surface: #1a1a1a;
    --color-text-primary: #ededed;
    --color-text-secondary: #888888;
    --color-accent: var(--color-blue-500);
    --color-border: #2e2e2e;
  }
}
```

### Emotional Associations (Quick Reference)
| Color Family | Associations | Common Use |
|-------------|-------------|------------|
| Blue | Trust, stability, professionalism | Finance, SaaS, corporate |
| Green | Growth, health, success | Healthcare, eco, fintech |
| Purple | Premium, creative, innovation | Tech, luxury, AI |
| Red | Urgency, energy, danger | CTAs, alerts, food |
| Orange | Warmth, friendliness, action | E-commerce, community |
| Black/Dark | Sophistication, power, tech | Developer tools, luxury |
| White/Light | Cleanliness, space, clarity | Healthcare, minimal |

---

## Layout & Spatial Composition

### The 8pt Grid System
All spacing values must be multiples of 8px. This creates consistent vertical
and horizontal rhythm across every component and section.

**Spacing scale**:
| Token | Value | Common Use |
|-------|-------|------------|
| space-1 | 4px | Icon-to-text gap, fine adjustments |
| space-2 | 8px | Tight padding, inline gaps |
| space-3 | 12px | Input padding, tight card padding |
| space-4 | 16px | Standard card padding, section gap |
| space-6 | 24px | Column gutters, card gaps |
| space-8 | 32px | Section internal padding |
| space-12 | 48px | Section spacing (mobile) |
| space-16 | 64px | Section spacing (tablet) |
| space-24 | 96px | Major section separation |
| space-32 | 128px | Hero padding, dramatic spacing |

### Max Content Widths
| Layout Type | Max Width | Usage |
|------------|-----------|-------|
| Prose/text | 65ch (~700px) | Blog posts, documentation, long-form |
| Standard content | 1280px | Most page content, bento grids, card layouts |
| Wide breakout | 1440px | Hero sections, full-width features |
| Full-bleed | 100vw | Background colors, images, video |

### Reading Patterns
- **F-pattern**: Users scan left-to-right, then down. Use for text-heavy pages (blogs, docs). Place key info in the first two lines and at the left margin.
- **Z-pattern**: Eye moves top-left → top-right → bottom-left → bottom-right. Use for landing pages and minimal-content pages. Place logo top-left, CTA top-right, value prop center, action bottom-right.

### Gestalt Principles in Layout
- **Proximity**: Group related elements with tight spacing. Separate unrelated groups with large spacing.
- **Alignment**: Every element must align to at least one other element on the page. No orphaned misalignments.
- **Repetition**: Use consistent component patterns (card styles, button shapes, spacing rhythm) to create visual coherence.
- **Contrast**: The most important element on each section should be visually distinct from everything else (size, color, weight, or position).

### CSS Grid vs. Flexbox Decision Rules
| Use Case | Tool | Reason |
|----------|------|--------|
| Page-level layout | Grid | Two-dimensional control |
| Card grids with equal sizing | Grid | `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))` |
| Navigation link rows | Flexbox | Single-axis, variable widths |
| Center a single element | Flexbox | `display: flex; align-items: center; justify-content: center;` |
| Overlapping elements | Grid | Grid areas allow stacking without position: absolute |
| Dashboard / bento layouts | Grid | Named areas + span control |
| Button groups, tag lists | Flexbox | Wrap + gap for flowing inline content |

---

## Motion & Animation Principles

### Duration Guidelines
| Category | Duration | Example |
|----------|----------|---------|
| Micro-interactions | 100–200ms | Button hover, checkbox toggle, tooltip appear |
| Standard transitions | 200–500ms | Card hover lift, dropdown open, tab switch |
| Complex sequences | 500–1000ms | Hero entrance, section reveal, page transition |
| Narrative animations | 1000–2000ms | Code typing effect, count-up counters |

### Easing Standards
| Context | Easing | CSS Value |
|---------|--------|-----------|
| Element entering view | ease-out | `cubic-bezier(0, 0, 0.2, 1)` |
| Element leaving view | ease-in | `cubic-bezier(0.4, 0, 1, 1)` |
| State transitions | ease-in-out | `cubic-bezier(0.4, 0, 0.2, 1)` |
| Springy/bouncy UI | custom spring | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Linear (progress bars, tickers) | linear | `linear` |

### Purposeful Motion Rules
Every animation must serve one of these functions:
1. **Guide attention**: Draw the eye to a new element or change
2. **Provide feedback**: Confirm a user action (click, submit, toggle)
3. **Establish spatial relationships**: Show where an element came from or goes to
4. **Create continuity**: Smooth transitions between states or pages

If an animation serves none of these purposes, remove it.

### prefers-reduced-motion (Non-Negotiable)
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

This must be present in every project. No exceptions. Test it before shipping.

### When Animation Hurts
- **Medical/anxiety contexts**: Reduce or eliminate motion for healthcare, mental health, accessibility-focused sites.
- **Dense data interfaces**: Dashboards with live data — animation distracts from reading numbers.
- **Performance-constrained environments**: If FCP exceeds 2s, strip all non-essential animation.
- **Professionalism override**: If the client's industry demands gravitas (law, finance, government), reduce animation to hover states and page transitions only.

---

## Psychological Principles for Web Design

### Hick's Law
The time to make a decision increases with the number of options. **Reduce choices.**
- Navigation: max 7 items. If more, use mega-menus with clear grouping.
- CTAs: one primary CTA per section. One secondary maximum.
- Forms: show fewer fields. Use progressive disclosure for optional fields.

### Fitts's Law
The time to reach a target depends on its size and distance.
- All clickable elements: **minimum 44x44px** touch target.
- Primary CTAs should be **large and near the user's natural thumb zone** on mobile.
- Reduce distance between related actions (e.g., "Add to Cart" near product image).

### Miller's Law
Working memory holds 7±2 items. **Chunk information.**
- Feature lists: group into 3–4 categories, not a flat list of 15.
- Pricing tiers: max 3–4 options (Free, Pro, Enterprise).
- Navigation: organize into logical groups of 3–5.

### Von Restorff Effect (Isolation Effect)
The item that is visually distinct from its peers will be remembered.
- Make the recommended pricing tier visually different (larger, highlighted, "Most Popular" badge).
- Make the primary CTA a different color, size, or shape from secondary CTAs.
- Use contrast to isolate the most important element in each viewport.

### Trust Signal Hierarchy
Ranked by persuasive power (strongest to weakest):
1. **Third-party certifications** (SOC2, GDPR, HIPAA, BBB, industry-specific accreditations)
2. **Named testimonials** with photo, name, title, and company
3. **Recognizable client logos** ("Trusted by Google, Microsoft, Stripe")
4. **Specific metrics** ("12,847 customers", "99.99% uptime")
5. **Social proof counters** ("Join 50,000+ users")
6. **Star ratings and review scores** from verified platforms

### Above-the-Fold Requirements
Before the user scrolls, they must see:
1. **What you do** (headline — 10 words or fewer)
2. **Who it's for** (sub-headline — 1–2 sentences)
3. **What to do next** (primary CTA — visible, clickable)
4. **Why to trust you** (logo bar, social proof, or credential — at least one)

---

## Navigation & UX Patterns

### Primary Navigation Rules
- **Max items**: 7 in the top-level nav. More → use a mega-menu with groupings.
- **Label length**: 1–2 words per nav item. "Our Services" → "Services".
- **Order**: Most important pages first (left) and last (right). Users remember first and last items (serial position effect).
- **Active state**: Current page nav item must have a visible active state (underline, background, or weight change).

### Mobile Navigation Patterns
| Pattern | When To Use |
|---------|-------------|
| Hamburger menu | 5+ nav items, complex site, standard approach |
| Bottom tab bar | App-like experiences, 3–5 top-level sections |
| Full-screen overlay | Design-forward sites, fewer than 8 nav items, dramatic branding |

### Sticky vs. Static Headers
| Choose Sticky When | Choose Static When |
|--------------------|--------------------|
| Single-page marketing sites | Multi-page content sites with long articles |
| E-commerce and SaaS | Portfolios or editorial sites where immersion matters |
| The CTA must be always accessible | The header is very tall (> 80px) |

### Footer Contents
**Always include**: Copyright, privacy policy, terms, contact info, sitemap link.
**Often include**: Social links, newsletter signup, secondary navigation, trust badges.
**Never include**: Primary CTAs competing with header, duplicate hero content.

### Error & 404 Pages
- Use a friendly, helpful tone — not "Error 404".
- Include navigation or a search bar to recover.
- Suggest 3–5 popular pages the user might have been looking for.
- Match the site's design language (don't use a generic error page).

---

## Responsive Design Standards

### Mobile-First Cascade Logic
Write base styles for the smallest viewport (375px). Add complexity with `min-width` queries:

```css
/* Mobile base */
.section { padding: 48px 16px; }
.heading { font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3rem); }

/* Tablet (768px+) */
@media (min-width: 768px) {
  .section { padding: 64px 32px; }
}

/* Desktop (1024px+) */
@media (min-width: 1024px) {
  .section { padding: 96px 48px; }
}
```

### Component Behavior by Breakpoint
| Component | Mobile (< 768px) | Tablet (768–1023px) | Desktop (1024px+) |
|-----------|-------------------|--------------------|--------------------|
| Navigation | Hamburger menu | Hamburger or horizontal | Full horizontal + mega-menu |
| Grid columns | 1 column | 2 columns | 3–4 columns |
| Hero layout | Stacked (text → image) | Stacked or split | Split (text left, image right) |
| Cards | Full-width stack | 2-column grid | 3–4 column grid |
| Font sizes | Base (clamp min) | Mid-range | Full size (clamp max) |
| Spacing | 48–64px sections | 64–80px sections | 80–128px sections |
| Images | Full-width, aspect-ratio preserved | Sized to grid | Sized to grid or floating |
| CTA | Full-width button | Auto-width | Auto-width with hover states |

### Touch vs. Pointer Handling
```css
/* Hover effects only on devices that support hover */
@media (hover: hover) and (pointer: fine) {
  .card:hover { transform: translateY(-4px); }
  .link:hover { color: var(--color-accent); }
}

/* Touch-friendly tap states */
@media (pointer: coarse) {
  .button { min-height: 48px; min-width: 48px; }
}
```

### Minimum Testing Viewports
Before shipping, test at these exact widths:
- **375px** — iPhone SE / small Android (minimum viable mobile)
- **390px** — iPhone 14 / modern default mobile
- **768px** — iPad portrait / tablet breakpoint
- **1024px** — iPad landscape / small laptop
- **1280px** — Standard desktop
- **1536px** — Wide desktop / high-res displays
- **1920px** — Full HD monitors (check for excessive whitespace)
