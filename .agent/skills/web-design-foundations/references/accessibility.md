# Accessibility Baseline Reference

**Accessibility is not optional.** Every website built with these skills must
meet **WCAG 2.1 AA** as an absolute minimum. This is not a nice-to-have — it
is a legal requirement in many jurisdictions (ADA, EAA, AODA) and a fundamental
quality standard.

---

## Semantic HTML (First Line of Defense)

Semantic HTML provides accessibility for free. Use it before reaching for ARIA.

### Required Landmark Elements
Every page must include these landmarks in the correct hierarchy:

```html
<body>
  <header>           <!-- Site header with logo and nav -->
    <nav>             <!-- Primary navigation -->
      ...
    </nav>
  </header>

  <main>              <!-- Primary content — ONE per page -->
    <article>         <!-- Self-contained content (blog post, product) -->
      <section>       <!-- Thematic grouping within article -->
        ...
      </section>
    </article>
    <aside>           <!-- Related but secondary content (sidebar) -->
      ...
    </aside>
  </main>

  <footer>            <!-- Site footer -->
    ...
  </footer>
</body>
```

### Heading Hierarchy
- **One `<h1>` per page** — always. It must describe the page's primary topic.
- **Never skip levels**: h1 → h2 → h3. Never h1 → h3.
- Headings are structural, not visual. Do not use `<h3>` because you want smaller text — use CSS for sizing.
- Screen reader users navigate by headings. Correct hierarchy is critical.

### Interactive Elements
| Need | Correct Element | Wrong Element |
|------|----------------|---------------|
| Navigational link | `<a href="...">` | `<div onclick="...">` |
| Action/trigger | `<button>` | `<a href="#">` or `<div>` |
| Form input | `<input>` / `<select>` / `<textarea>` | Custom divs |
| List of items | `<ul>` / `<ol>` | Nested divs |
| Data comparison | `<table>` with `<thead>`, `<tbody>`, `<th>` | Div-based grids |

---

## ARIA: Last Resort, Not First Tool

**First rule of ARIA**: If you can use a native HTML element that already has the
semantics you need, do that instead. ARIA is a patch, not a feature.

### When ARIA Is Appropriate
- Custom components with no native equivalent (tabs, accordions, comboboxes)
- Dynamic content updates (live regions: `aria-live="polite"`)
- Additional context not conveyed by HTML alone (`aria-describedby`, `aria-label`)

### When ARIA Is Harmful
- Adding `role="button"` to a `<div>` instead of using `<button>` — the div won't get keyboard events for free
- Using `aria-hidden="true"` on visible content — hides it from screen readers
- Over-labeling: adding `aria-label` to elements that already have visible text labels

### Common ARIA Patterns
```html
<!-- Tab interface -->
<div role="tablist">
  <button role="tab" aria-selected="true" aria-controls="panel-1">Tab 1</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2">Tab 2</button>
</div>
<div role="tabpanel" id="panel-1">Content 1</div>
<div role="tabpanel" id="panel-2" hidden>Content 2</div>

<!-- Live region for dynamic updates -->
<div aria-live="polite" aria-atomic="true">
  <!-- Content updated dynamically will be announced by screen readers -->
</div>

<!-- Modal dialog -->
<dialog aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Confirm Action</h2>
  ...
</dialog>
```

---

## Keyboard Navigation

### Non-Negotiable Rules
1. **Every interactive element** must be reachable via Tab key in a logical order.
2. **Focus styles must be visible.** Never apply `outline: none` without a custom replacement.
3. **Skip link**: Every page must have a skip-to-main-content link as the first focusable element.
4. **Focus trapping**: Modal dialogs must trap focus — Tab must cycle within the modal, not escape behind it.
5. **Escape key**: Modals, dropdowns, and overlays must close on Escape keypress.

### Focus Style Implementation
```css
/* Remove default outline only when replacing it */
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
  border-radius: var(--radius-sm);
}

/* Hide outline for mouse users, show for keyboard */
:focus:not(:focus-visible) {
  outline: none;
}
```

### Skip Link Pattern
```html
<a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:p-4 focus:bg-white focus:text-black">
  Skip to main content
</a>
...
<main id="main-content">
```

Or in vanilla CSS:
```css
.skip-link {
  position: absolute;
  left: -9999px;
  top: auto;
  width: 1px;
  height: 1px;
  overflow: hidden;
}
.skip-link:focus {
  position: fixed;
  top: 16px;
  left: 16px;
  width: auto;
  height: auto;
  padding: 16px 24px;
  background: white;
  color: black;
  z-index: 9999;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
```

---

## Color Contrast

### Required Ratios
| Content Type | Minimum Ratio | Standard | How To Test |
|-------------|---------------|----------|-------------|
| Body text (< 18px regular, < 14px bold) | **4.5:1** | WCAG AA | WebAIM Contrast Checker |
| Large text (≥ 18px regular, ≥ 14px bold) | **3:1** | WCAG AA | Browser DevTools |
| UI components (borders, icons, form fields) | **3:1** | WCAG AA | Stark plugin / axe |
| Body text (enhanced accessibility) | **7:1** | WCAG AAA | For high-priority content |

### Testing Before Shipping
- Use Chrome DevTools: Inspect element → color picker shows contrast ratio
- Use axe DevTools extension: Flags all contrast violations automatically
- Check both light AND dark mode for contrast compliance

---

## Images

### Alt Text Rules
| Image Type | Alt Text Approach | Example |
|-----------|------------------|---------|
| Informative image | Describe the content and purpose | `alt="Team meeting in the office conference room"` |
| Decorative image | Empty alt attribute | `alt=""` |
| Image of text | Transcribe the text exactly | `alt="Sale: 50% off all items this weekend"` |
| Complex image (chart, diagram) | Brief alt + linked long description | `alt="Q3 revenue chart, described below"` |
| Image used as a link | Describe the destination | `alt="Go to homepage"` |

### Alt Text Quality Rules
- Be specific: "Golden retriever playing in a park" not "Dog"
- Be concise: Under 125 characters
- Don't start with "Image of" or "Picture of" — screen readers already announce it as an image
- If the image is purely decorative (background textures, dividers), use `alt=""`

---

## Forms

### Required Patterns
```html
<!-- Every input must have an associated label -->
<label for="email">Email address</label>
<input type="email" id="email" name="email" required aria-describedby="email-hint">
<span id="email-hint" class="hint">We'll never share your email.</span>

<!-- Required fields must be indicated visually AND programmatically -->
<label for="name">Full name <span aria-hidden="true">*</span></label>
<input type="text" id="name" name="name" required aria-required="true">

<!-- Error states must be announced -->
<input type="email" id="email" aria-invalid="true" aria-describedby="email-error">
<span id="email-error" role="alert">Please enter a valid email address.</span>
```

### Form Accessibility Checklist
- [ ] Every input has a visible `<label>` (not just placeholder text)
- [ ] Required fields are indicated both visually and with `aria-required="true"`
- [ ] Error messages use `role="alert"` or `aria-live="polite"` to be announced
- [ ] Error messages describe what's wrong AND how to fix it
- [ ] Form can be submitted with Enter key (single-input) or via a visible submit button
- [ ] Autocomplete attributes are set for common fields (`autocomplete="email"`, `"name"`, etc.)

---

## Motion Accessibility

### prefers-reduced-motion Implementation
This is **non-negotiable**. Every project must include:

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

Additionally, in JavaScript animation libraries:
```javascript
// GSAP
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if (prefersReducedMotion) {
  gsap.globalTimeline.timeScale(100); // Skip all animations
}

// Framer Motion
<motion.div animate={{ opacity: 1 }} transition={{ duration: prefersReducedMotion ? 0 : 0.5 }}>
```

---

## Touch Targets

**Minimum size**: 44x44px for all interactive elements (WCAG 2.5.8, Level AA).

```css
/* Ensure all buttons and links meet minimum touch target */
button, a, [role="button"], input, select, textarea {
  min-height: 44px;
  min-width: 44px;
}

/* For inline links in text, add padding to meet the target */
p a {
  padding: 4px 0;  /* Vertical padding to expand touch area */
}
```

---

## Testing Tools & Process

### Automated Testing (Run on Every Project)
| Tool | What It Catches | How To Use |
|------|----------------|------------|
| **axe DevTools** (browser extension) | WCAG violations, missing labels, contrast issues | Install extension → run on every page |
| **Lighthouse** (built into Chrome) | Accessibility score + specific violations | DevTools → Lighthouse → Accessibility |
| **eslint-plugin-jsx-a11y** | JSX accessibility issues during development | Install as ESLint plugin, catches issues at write-time |

### Manual Testing (Run Before Launch)
| Test | Tool | Process |
|------|------|---------|
| Screen reader | **NVDA** (Windows) + Firefox | Navigate the entire site with only keyboard + NVDA |
| Screen reader | **VoiceOver** (Mac) + Safari | `Cmd+F5` to enable, navigate with rotor |
| Keyboard only | No tool needed | Unplug mouse, Tab through entire site |
| Color contrast | Chrome DevTools or **Stark** | Check every text/background combination |
| Zoom | Browser zoom | Test at 200% zoom — layout must not break |
| Reduced motion | OS settings | Enable reduced motion, verify all animations stop |

### Pre-Launch Accessibility Checklist
- [ ] axe DevTools: zero critical or serious violations
- [ ] Keyboard-only navigation: every element reachable, focus visible
- [ ] Screen reader: page content announced in logical order
- [ ] Contrast: all text and UI elements meet WCAG AA ratios
- [ ] Images: all meaningful images have descriptive alt text
- [ ] Forms: all inputs labeled, errors announced, submit works via keyboard
- [ ] Focus trapping: modals and overlays trap focus correctly
- [ ] Skip link: present and functional
- [ ] Zoom: layout functional at 200% browser zoom
- [ ] Reduced motion: animations disabled when preference is set
