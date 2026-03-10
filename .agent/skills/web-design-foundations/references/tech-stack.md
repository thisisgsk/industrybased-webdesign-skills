# Tech Stack Reference

## Project Framework Decision Matrix

| Project Type | Primary Recommendation | Alternative | Reasoning |
|-------------|----------------------|-------------|-----------|
| Marketing site with dynamic content | **Next.js (App Router)** | Astro | SSR/SSG flexibility, React ecosystem, image optimization, Vercel deployment |
| Mostly static / content-heavy site | **Astro** | Next.js | Zero JS by default, content collections, fastest static output |
| Simple 1–3 page site, no CMS | **Vanilla HTML/CSS/JS** | Astro | No build step needed, fastest to ship, no dependency overhead |
| Full-stack web application | **Next.js (App Router)** | Remix | Server actions, API routes, middleware, full-stack in one framework |
| Portfolio or creative showcase | **Astro** or **Next.js** | — | Astro for static, Next.js if interactive animations needed |
| E-commerce storefront | **Next.js** + Shopify/Snipcart | — | SSR for SEO, dynamic inventory, checkout flows |
| Documentation site | **Astro + Starlight** | Docusaurus | Purpose-built, fast, content-first |

### Decision Criteria
- **Client needs CMS**: Use Next.js (pairs with any headless CMS) or Astro (simpler for content)
- **Heavy interactivity required**: Use Next.js (full React ecosystem)
- **Performance is the #1 priority**: Use Astro (ships zero JS by default)
- **Client has developers on staff**: Use Next.js (largest community, most resources)
- **Budget is tight, site is simple**: Use vanilla HTML/CSS/JS or Astro
- **Project duration < 1 week**: Use Astro or vanilla (fastest scaffold-to-ship)

---

## CSS Approach & Styling

### Decision Matrix

| Approach | When To Use | When To Avoid |
|----------|-------------|---------------|
| **Tailwind CSS 4** | Most projects — fast prototyping, consistent spacing, design token integration | When the project needs highly custom/unusual CSS (e.g., generative art, complex layouts requiring named grid areas) |
| **Vanilla CSS with custom properties** | Small projects, learning contexts, or when full CSS control is needed | Large team projects where consistency is hard to enforce without utility classes |
| **CSS Modules** | React/Next.js projects that need scoped styles without Tailwind | Simple projects where global CSS suffices |
| **CSS-in-JS (styled-components)** | Legacy React codebases already using it | New projects — runtime cost is not worth it |

### CSS Custom Property Strategy
Even when using Tailwind, define design tokens as CSS custom properties for use in
custom components, animations, and JavaScript:

```css
:root {
  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;

  /* Radii */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.08);
  --shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.12);
  --shadow-xl: 0 16px 48px rgba(0, 0, 0, 0.16);

  /* Transitions */
  --ease-out: cubic-bezier(0, 0, 0.2, 1);
  --ease-in: cubic-bezier(0.4, 0, 1, 1);
  --ease-spring: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-fast: 150ms;
  --duration-normal: 250ms;
  --duration-slow: 400ms;
}
```

### CSS Architecture (When Not Using Tailwind)
Use a simplified **CUBE CSS** approach:
- **C**omposition: Layout-level containers and page structures
- **U**tility: Reusable single-purpose classes (`.sr-only`, `.text-center`, `.flex`)
- **B**lock: Component-level styles (`.card`, `.hero`, `.nav`)
- **E**xception: State modifiers (`.card--featured`, `.nav--scrolled`)

File organization:
```
styles/
├── globals.css          ← Reset, tokens, utilities
├── compositions.css     ← Layout patterns (grid, container, stack)
├── blocks/              ← Component styles
│   ├── hero.css
│   ├── card.css
│   └── nav.css
└── utilities.css        ← Single-purpose helpers
```

---

## Animation Libraries

### Decision Matrix

| Complexity Level | Library | Use Case |
|-----------------|---------|----------|
| Micro (hover, focus, toggle) | **CSS only** | Button hover states, underline draws, opacity fades, color transitions |
| Simple scroll reveals | **CSS + Intersection Observer** | Fade-up on scroll, stagger reveals — no library needed |
| Complex scroll sequences | **GSAP + ScrollTrigger** | Pinned sections, parallax, scroll-linked progress bars, timeline sequences |
| React component animation | **Framer Motion** | Mount/unmount transitions, layout animations, drag interactions, page transitions |
| Lightweight standalone | **Motion One** | Simple animations in non-React projects where GSAP is overkill |
| Icon / illustration animation | **Lottie** | Animated logos, illustrated icons, micro-celebration effects |
| 3D / WebGL | **Three.js + React Three Fiber** | 3D product renders, particle fields, spatial heroes — only when justified |

### GSAP Key Plugins
- **ScrollTrigger**: Scroll-linked animations, pinning, progress tracking. Use this for 90% of scroll effects.
- **SplitText**: Character and word-level text animation. Use for hero heading reveals.
- **Flip**: Layout transition animation. Use for grid reflow, filter/sort animations.

### CSS-Only Animations (Never Need a Library)
- Button hover scale/shadow changes
- Underline draw on link hover
- Opacity fade-in/out
- Color transitions
- Skeleton loading pulse
- Infinite logo ticker (CSS `@keyframes` + `translateX`)
- Checkbox/toggle state changes
- Tooltip appear/disappear

---

## Icon Libraries

### Primary Recommendation: Lucide Icons
- **Why**: Clean 24x24 grid, 1.5px stroke, 1000+ icons, tree-shakeable, React/Vue/Svelte components, MIT license.
- **Install**: `npm install lucide-react` (or framework variant)
- **Alternative**: Phosphor Icons — slightly larger set, more style variants (thin, light, regular, bold, fill, duotone).

### Icon Implementation Rules
- **React/Next.js**: Import icons as components. Never use icon fonts.
  ```jsx
  import { ArrowRight, Check, X } from 'lucide-react';
  <ArrowRight size={20} strokeWidth={1.5} />
  ```
- **Static HTML**: Use inline SVGs or SVG sprites. Never use icon fonts (accessibility and performance downsides).
- **Color**: Always use `currentColor` so icons inherit text color.
- **Sizing convention**: 16px (inline text), 20px (UI elements), 24px (standard), 40px (feature icons), 64–80px (section illustrations).
- **Stroke weight**: 1.5px universally. Thinner (1px) for dense UI, thicker (2px) for bold brand expression.

### Icon Accessibility
- **Decorative icons** (next to text that already describes them): `aria-hidden="true"`
- **Meaningful icons** (standalone, no adjacent text): Add `aria-label="Description"` or wrap in a `<span>` with `sr-only` text
- **Interactive icons** (buttons): The `<button>` must have an accessible name via `aria-label`

---

## SVG Handling

### Inline SVG vs. Tag vs. Background
| Method | When To Use |
|--------|-------------|
| **Inline SVG** | Icons, animated elements, anything needing CSS/JS control (color, hover, animation) |
| **`<img src="file.svg">`** | Static illustrations, logos — when no styling control is needed |
| **CSS `background-image`** | Decorative patterns, repeated textures — when the SVG is purely ornamental |

### SVG Optimization
Run all SVGs through **SVGO** before use:
```bash
npx svgo input.svg -o output.svg
```
This strips metadata, redundant attributes, and unnecessary precision. Typical savings: 30–60% file size.

### SVG Accessibility
- Decorative SVGs: Add `aria-hidden="true"` and `role="presentation"`
- Meaningful SVGs: Add `role="img"` and `aria-label="Description"`, or include a `<title>` element inside the SVG
- Never use SVG `<text>` elements for content that screen readers must access — use real HTML text overlaid on the SVG

---

## Typography & Font Loading

### Font Sources (Ranked by Recommendation)
1. **Google Fonts** — Free, CDN-hosted or self-hostable, large library
2. **Fontshare** — Free, high-quality display and text fonts from Indian Type Foundry
3. **Font Squirrel** — Free, self-hosted fonts with @font-face generator
4. **Adobe Fonts** — Included with Creative Cloud, larger selection of premium fonts
5. **Paid foundries** (Pangram Pangram, Grilli Type, Colophon) — Premium quality, licensing required

### Self-Hosting Fonts (Recommended)
Self-hosting outperforms CDN in most cases due to same-origin benefit:

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-var.woff2') format('woff2');
  font-weight: 100 900;
  font-display: swap;
  font-style: normal;
}
```

### font-display Values
| Value | Behavior | When To Use |
|-------|----------|-------------|
| `swap` | Shows fallback immediately, swaps when loaded | Body text — always |
| `optional` | Shows fallback, only swaps if loaded very fast | Decorative heading fonts |
| `fallback` | Short block period, then fallback | Secondary fonts |
| `block` | Invisible text for up to 3s | Never for body text — only icon fonts |

### Variable Fonts
Use when loading 3+ weights of the same family. One file instead of many:
```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-var.woff2') format('woff2');
  font-weight: 100 900; /* Variable weight axis */
  font-display: swap;
}

h1 { font-weight: 750; } /* Any value in the 100–900 range */
```

---

## Component Libraries & UI Kits

### Decision Matrix

| Scenario | Recommendation | Reasoning |
|----------|---------------|-----------|
| Custom design, tight deadline | **shadcn/ui** | Copy-paste components, full control, Radix primitives underneath |
| Fully custom design, no constraints | **Build from scratch** with Radix UI primitives | Maximum control, no style conflicts |
| Quick prototype or MVP | **Mantine** or **Chakra UI** | Full component set, fast to ship, acceptable design |
| Enterprise dashboard | **Mantine** | Data tables, complex forms, rich component set |
| Headless only (bring your own styles) | **Radix UI** or **Headless UI** | Accessibility built in, zero visual opinions |

### When Component Libraries Hurt
- When the design requires a highly unique aesthetic that fights the library's defaults
- When bundle size is critical (full libraries add 50–200KB+ to the bundle)
- When the project only needs 3–5 component types (building them is faster than learning the library)

---

## CMS & Content Management

### Decision Matrix

| Scenario | Recommendation | Reasoning |
|----------|---------------|-----------|
| Non-technical client, frequent updates | **Sanity** | Visual editor, real-time preview, flexible schemas, generous free tier |
| Developer-managed content, Git workflow | **Tina** | Edits saved to Git, markdown/MDX support, visual editing |
| Blog-heavy site, simple content | **Contentful** | Clean UI, good for structured content, generous free tier |
| Client insists on WordPress | **WordPress** (headless via REST/GraphQL) | Familiar editing, massive plugin ecosystem |
| No dynamic content, content rarely changes | **No CMS** | Hardcode content, deploy on change |
| Self-hosted requirement | **Payload CMS** or **Strapi** | Full data ownership, custom fields, REST + GraphQL APIs |

---

## Forms & Interactivity

### Form Stack
- **React Hook Form**: Default form library for React/Next.js. Uncontrolled by default (performance), minimal re-renders, excellent TypeScript support.
- **Zod**: Schema-based validation. Pair with React Hook Form via `@hookform/resolvers/zod`.
- **Formspree**: Serverless form submission for simple sites (contact, newsletter). No backend needed.
- **Server Actions** (Next.js): For forms that need server-side processing in Next.js projects.

### Pattern
```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({
  email: z.string().email('Enter a valid email'),
  name: z.string().min(2, 'Name must be at least 2 characters'),
});

type FormData = z.infer<typeof schema>;
```

### State Management Decision
| Need | Tool | Reasoning |
|------|------|-----------|
| Component-local state | `useState` / `useReducer` | No library needed, React built-in |
| Shared state across few components | **React Context** | Built-in, no dependency |
| Global client state (theme, auth, UI) | **Zustand** | Tiny (1KB), simple API, no boilerplate |
| Atomic / granular reactive state | **Jotai** | Atom model, fine-grained re-renders |
| Complex async state | **TanStack Query** | Server state caching, refetching, mutations |
| Legacy or large enterprise | **Redux Toolkit** | Only if already in use — do not add to new projects |

---

## Image Handling & Optimization

### Image Format Priority
1. **AVIF** — Best compression, modern browsers (Chrome, Firefox, Safari 16.1+)
2. **WebP** — Excellent compression, full browser support
3. **PNG** — Fallback for transparency when WebP/AVIF not possible
4. **JPEG** — Never use for new assets if WebP is an option
5. **SVG** — Logos, icons, illustrations — anything vector

### Implementation
**Next.js projects**: Always use the `<Image>` component:
```jsx
import Image from 'next/image';
<Image src="/hero.webp" alt="Product dashboard" width={1200} height={800} priority />
```

**Non-Next.js projects**: Use `<picture>` for format fallbacks:
```html
<picture>
  <source srcset="/hero.avif" type="image/avif">
  <source srcset="/hero.webp" type="image/webp">
  <img src="/hero.jpg" alt="Product dashboard" loading="lazy" decoding="async" width="1200" height="800">
</picture>
```

### Responsive Images
```html
<img
  srcset="hero-400.webp 400w, hero-800.webp 800w, hero-1200.webp 1200w"
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
  src="hero-800.webp"
  alt="Dashboard preview"
  loading="lazy"
  width="1200" height="800"
>
```

### CDN Recommendations
- **Cloudinary**: Best-in-class image CDN with on-the-fly transforms, generous free tier
- **Imgix**: Premium image CDN, excellent for high-traffic sites
- **Vercel Image Optimization**: Automatic if hosting on Vercel with Next.js

### Lazy Loading Rules
- **Above-the-fold images**: `loading="eager"` or Next.js `priority` prop — never lazy-load these
- **Below-the-fold images**: `loading="lazy"` — native browser lazy loading
- **Background images**: Use Intersection Observer to load when section enters viewport
- Always set `width` and `height` attributes to prevent CLS

---

## Performance Tooling

### Build Tools
| Tool | When To Use |
|------|-------------|
| **Next.js bundler** (Turbopack) | Next.js projects — built in, no config |
| **Vite** | Standalone React/Vue apps, non-framework projects |
| **Astro** | Content-heavy sites — zero JS by default, island architecture |

### Bundle Analysis
- **Bundlephobia** (bundlephobia.com): Check package size before installing
- **Import Cost** VS Code extension: See package size inline as you import
- **next/bundle-analyzer**: Next.js specific, generates visual bundle treemap
- Rule of thumb: Question any dependency over 50KB gzipped

---

## Hosting & Deployment

### Decision Matrix
| Scenario | Recommendation | Reasoning |
|----------|---------------|-----------|
| Next.js project | **Vercel** | Native integration, edge functions, image optimization, analytics |
| Static site (Astro, HTML) | **Netlify** or **Vercel** | CDN deployment, form handling, branch previews |
| Full-stack with database | **Vercel** + **Planetscale/Supabase** | Serverless functions + managed DB |
| Self-hosted requirement | **Railway** or **Render** | Easy container deployment, managed infrastructure |
| Client needs budget hosting | **Netlify free tier** | Generous free tier, sufficient for most marketing sites |

### CI/CD Baseline (GitHub Actions)
Every project should have:
- **Build check on PR**: Ensure the project builds without errors before merge
- **Lint check on PR**: ESLint + Prettier must pass
- **Lighthouse CI** (optional but recommended): Gate deploys on performance scores ≥ 90
