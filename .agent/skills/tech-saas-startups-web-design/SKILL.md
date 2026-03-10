---
name: designing-tech-saas-websites
description: >
  Use this skill whenever designing or developing a website for a client in the
  Technology, SaaS, Startups, Fintech, or Developer Tools industry. This includes
  landing pages, full marketing sites, UI components, dashboards, pricing pages,
  layout planning, color selection, font pairing, and animation decisions. Trigger
  for ANY of these: "build a SaaS landing page", "design a startup website",
  "create a developer tool homepage", "fintech website design", "build a site for
  my API product", "design a pricing page for my software", "make a dark mode
  tech website", "create a homepage for my dev tool", "build a site like Stripe
  or Vercel", "design a B2B software marketing site".
---

# Technology, SaaS & Startups Web Design Skill

This skill guides the design and development of high-quality websites for clients
in the Technology, SaaS, and Startups sector. Follow every guideline in this
document before making any design, layout, typography, color, animation, or
component decision.

When this skill is active, it overrides generic design defaults. Always prefer
the sector-specific guidance here over general best practices when they conflict.

---

## Sector Context

### Who The Client Is
The client builds software — SaaS platforms, developer tools, fintech products,
API services, or AI/ML infrastructure. They operate in a hyper-competitive
ecosystem where the website IS the product demo. Their business lives or dies by
conversion rates and developer trust.

### Who The End User Is
Technical buyers — CTOs, senior engineers, startup founders, and product managers.
They are deeply skeptical of marketing hyperbole and actively filter for substance.
They seek functional minimalism: instant load times, visible UI, transparent
pricing, and proof of engineering quality. Trust is built through recognized
investor logos, clean API documentation, uptime metrics, and compliance badges
(SOC2, GDPR, HIPAA).

### What The Website Must Achieve
- Communicate the product's core value proposition in under 5 seconds
- Demonstrate the actual product UI above the fold — not abstract graphics
- Drive signups via low-friction CTAs (`npm install`, email capture, or "Start Free")
- Establish technical credibility through documentation links, code snippets, and live data
- Convert both self-serve developers AND enterprise buyers through dual CTAs
- Rank for technical SEO and meet Core Web Vitals thresholds (FCP < 1.5s)

---

## Color System

### Primary Palette

**Palette 1 — "DevTool Dark Mode"**
- Background: `#0A0A0A` — OLED-true black, reduces eye fatigue for developers
- Surface: `#1A1A1A` — Charcoal cards and bento containers
- Surface Elevated: `#252525` — Hover states and raised elements
- Border: `#2E2E2E` — Subtle grid lines and card borders
- Text Primary: `#EDEDED` — Off-white for maximum readability on dark
- Text Secondary: `#888888` — Muted labels, captions, and metadata
- Accent: `#7C3AED` — Electric Violet for primary CTAs and key glows
- Accent Secondary: `#10B981` — Neon Green for success states, live indicators

**Palette 2 — "Clean Fintech"**
- Background: `#FFFFFF` — Pure white canvas
- Surface: `#F7F9FC` — Ghost Blue for alternating sections
- Surface Elevated: `#EEF2F7` — Card backgrounds on hover
- Border: `#E2E8F0` — Soft slate borders
- Text Primary: `#112D4E` — Midnight for headings and body
- Text Secondary: `#64748B` — Slate for secondary content
- Accent: `#2563EB` — Trust Blue for CTAs and interactive elements
- Accent Secondary: `#0EA5E9` — Sky Blue for secondary actions and links

**Palette 3 — "Neon Terminal"**
- Background: `#050505` — Near-black
- Surface: `#111111` — Dark card surfaces
- Border: `#1E1E1E` — Barely-visible grid lines
- Text Primary: `#F0F0F0` — Clean white text
- Text Secondary: `#666666` — Dimmed secondary text
- Accent: `#00FF88` — Terminal Green for primary CTA and code highlights
- Accent Secondary: `#FF6B35` — Signal Orange for warnings and secondary emphasis

### Color Usage Rules
- Never use more than one accent color per section. Accent colors are for CTAs and focal points only.
- Reserve gradient meshes strictly for hero backgrounds or section transitions — never for body content areas.
- Dark mode must be the default for DevTool and developer-facing products. Light mode default for fintech and B2B enterprise.
- Implement a system-level dark/light mode toggle. Respect `prefers-color-scheme` automatically.
- All backgrounds in bento grids must use the Surface color, never the primary Background color.

### Colors To Avoid
- **Pastel pinks / soft lavenders**: Convey gentleness and softness, directly conflicting with technical precision and engineering credibility.
- **Muddy earth tones** (olive, tan, terracotta): Signal organic/artisanal branding, not computational speed or enterprise security.
- **Pure saturated red** (`#FF0000`): Reads as error/danger in software contexts. Use only for destructive action warnings, never for branding.
- **Neon yellow** (`#FFFF00`): Causes eye strain on both dark and light backgrounds. Unusable for accessibility.

### Emotional Logic
Deep blacks and slate grays create a zero-distraction canvas that mirrors the
developer's IDE environment — immediately signaling "this is built for people
like you." High-contrast neon accents create deliberate focal points on conversion
elements, generating a futuristic, high-performance mood. The overall palette
should feel like a cockpit: purposeful, precise, and engineered.

---

## Typography System

### Recommended Font Pairings

**Pairing 1 — "Engineered Precision"**
- Heading Font: Inter — Google Fonts
- Body Font: Inter — Google Fonts
- Mono / Code Font: JetBrains Mono — Google Fonts

**Pairing 2 — "Editorial Tech"**
- Heading Font: Outfit — Google Fonts
- Body Font: DM Sans — Google Fonts
- Mono / Code Font: Fira Code — Google Fonts

**Pairing 3 — "Corporate Developer"**
- Heading Font: Plus Jakarta Sans — Google Fonts
- Body Font: Plus Jakarta Sans — Google Fonts
- Mono / Code Font: Source Code Pro — Google Fonts

### Type Scale

| Element        | Size (rem) | Weight | Line Height | Letter Spacing |
|----------------|------------|--------|-------------|----------------|
| H1 Hero        | 3.5–4.5    | 700    | 1.05        | -0.04em        |
| H2 Section     | 2.25–3     | 700    | 1.1         | -0.03em        |
| H3 Subheading  | 1.5        | 600    | 1.2         | -0.02em        |
| Body           | 1.0–1.125  | 400    | 1.6         | 0              |
| Caption/Label  | 0.75–0.875 | 500    | 1.4         | 0.05em         |
| CTA Button     | 0.875–1.0  | 600    | 1.0         | 0.02em         |
| Code Snippet   | 0.875      | 400    | 1.5         | 0              |

### Typography Rules
- Apply tight negative tracking (`-0.02em` to `-0.04em`) on all headings to create a dense, engineered look.
- Body text line-height must be `1.6` minimum for readability of technical content.
- All code snippets and terminal commands must use a monospaced font — never render code in a proportional font.
- Labels, badges, and category tags should use uppercase with `letter-spacing: 0.05em` and `font-weight: 500`.
- Maximum line width for body text: `65ch` to maintain comfortable reading cadence.

### Fonts To Avoid
- **Serif fonts** (e.g., Georgia, Playfair Display): Feel editorial and literary, not technical. Exception: Mercury-style elevated fintech can use a restrained serif for headings only.
- **Handwritten / script fonts**: Completely incompatible with engineering credibility.
- **Rounded / playful fonts** (e.g., Fredoka, Comic Neue): Too casual for B2B enterprise buyers.
- **System default sans-serif** without explicit font loading: Signals laziness and undermines premium perception.

---

## Layout & Spatial System

### Grid
- Base grid: 12-column
- Max content width: 1280px
- Wide breakout sections: 1440px (for full-width bento grids and hero sections)
- Column gutter: 24px
- Base spacing unit: 8px — all margins, padding, and gaps must be multiples of 8

### Content Density
**Moderate to High.** The bento grid layout enables dense technical specifications
to be organized into scannable, non-intimidating cards. Each bento cell contains
one idea — a feature, a metric, or a code snippet. Dense content is acceptable
inside bento boxes; generous whitespace lives AROUND and BETWEEN the boxes.

### Hero Section Approach
Center-aligned bold H1 (tight tracking, max 8–10 words), followed by a clarifying
sub-headline (1–2 sentences), followed by a low-friction CTA (email capture field,
`npm install` command, or "Start Building" button). Immediately below or bridging
the fold: an interactive dashboard mockup, a live code snippet with syntax
highlighting, or an animated product UI demonstration. Never use a generic stock
image as the hero visual.

### Section Rhythm
Alternate between:
1. Full-width feature explainer sections (single-column, generous whitespace)
2. Dense multi-column bento grids (3–4 columns on desktop, showcasing features/integrations)
3. Social proof / logo bars (compact, single-row)
4. Code/API demonstration sections (split-screen: explanation left, code right)

This rhythmic alternation prevents visual fatigue and maintains reading momentum.

### Whitespace Philosophy
Macro whitespace is deployed around the perimeter of bento boxes and between major
sections (80–120px vertical padding). The whitespace acts as a pressure valve —
it ensures that the dense technical data within bento cells has breathing room.
Inside bento cards, spacing is tighter (16–24px padding). The contrast between
dense-inside and spacious-outside creates a dashboard-like visual hierarchy.

### Responsive Breakpoints
- Mobile: 375px (min target)
- Tablet: 768px
- Desktop: 1024px
- Wide: 1440px

---

## Visual Aesthetic Direction

### Primary Aesthetic
**"Functional Minimalism"**
Every visual element earns its place through utility. No decorative ornamentation
exists without purpose. The interface feels like a beautifully designed productivity
tool — clean lines, precise spacing, and restrained color. Think Vercel, Linear, or
Raycast: the marketing site feels like an extension of the product itself.

### Alternative Aesthetic Options
- **"Sci-Fi Corporate"**: Deep space blacks, cosmic glows, particle fields, and
  parallax star backgrounds. Best for AI/ML platforms, cloud infrastructure, and
  DevOps tools. Reference: Linear, Formless.
- **"Gamified 3D"**: Heavy use of WebGL, 3D rendered assets (coins, tokens, devices),
  kinetic typography, and interactive spatial elements. Best for Web3, crypto, and
  consumer fintech. Reference: CashApp, Ethereum.
- **"Editorial Clean"**: Muted palettes, sophisticated serif-and-sans combinations,
  measured editorial pacing. Best for HR tech, payroll, and less technical SaaS
  where the buyer is a business executive, not a developer. Reference: Mercury.

### Aesthetic Anti-Patterns
The following aesthetics are NOT appropriate for this sector:
- **Corporate stock photography**: People in suits shaking hands or staring at laptops. This signals generic enterprise and actively repels technical buyers.
- **Clip-art style illustrations**: Flat, generic vector people in blob scenes (e.g., unDraw-style). These signal a template-based approach and lack of investment.
- **Skeuomorphic textures**: Wood grain, paper textures, leather stitching. These are anachronistic and conflict with the digital-native identity of SaaS.

---

## Imagery & Iconography

### Photography Style
- **Subject matter**: Product UI screenshots, dashboard mockups, and code editor views. Human photography is restricted to authentic team photos and customer success stories only.
- **Treatment**: Product UI illustrations should be stylized — shown in isometric perspective or enhanced with glassmorphism effects (`backdrop-filter: blur()`) for depth. Screenshots must use the actual product interface, not generic placeholders.
- **Composition**: Angled, floating UI panels (a la Stripe) or embedded-in-device frames. Never flat, full-width screenshots pasted directly onto the page.
- **Stock vs. custom**: Stock photography is strictly forbidden. All UI mockups must be custom-rendered representations of the actual software. Generate abstract 3D renders for non-UI visual needs.
- **What to avoid**: Generic business stock photos, abstract meaningless gradients used as hero images, and any image that doesn't communicate product capability.

### Illustration
- **Style**: Abstract 3D renders, isometric technical diagrams, or frosted-glass/matte-clay icon sets. Never flat 2D vector people.
- **When to use**: Hero graphics, feature section backgrounds, empty states, and loading sequences.
- **When to avoid**: Do not use illustration as a substitute for showing the actual product UI. If the product has a visual interface, show it.

### Icon Style
- **Type**: Linear (stroke) icons for UI and navigation; custom 3D rendered icons for feature showcases
- **Stroke weight**: 1.5px for consistency at all sizes
- **Recommended libraries**: Lucide Icons, Phosphor Icons, Heroicons (outline variant)
- **Size standards**: 20px inline/UI icons, 40px feature list icons, 64–80px section hero icons

---

## Animation & Interaction System

### Animation Philosophy
Animation in SaaS sites serves two roles: it makes the site feel "alive" and
responsive (reinforcing the product's technical excellence), and it acts as a
live product demo — scroll-triggered code typing, cursor-following UI glows,
and interactive dashboard previews.

### Animation Intensity Level
**Medium** — The site must feel responsive and polished, but never at the cost
of performance. Target sub-1.5s First Contentful Paint (FCP). All animations
must be interruptible and never block user interaction.

### Recommended Animation Types

| Element              | Animation Type                    | Trigger      | Duration | Easing              |
|---------------------|-----------------------------------|--------------|----------|----------------------|
| Hero heading        | Fade up + letter stagger          | Page load    | 600ms    | cubic-bezier(0.16, 1, 0.3, 1) |
| Hero sub-text       | Fade up (delayed 200ms)           | Page load    | 500ms    | ease-out             |
| Bento cards         | Stagger reveal from bottom        | Scroll enter | 400ms    | ease-out             |
| Bento card borders  | Cursor-triggered gradient glow    | Mouse move   | 150ms    | linear               |
| CTA buttons         | Scale 1.02 + subtle shadow lift   | Hover        | 200ms    | ease-out             |
| Code blocks         | Typewriter / line-by-line reveal  | Scroll enter | 1200ms   | linear               |
| Navigation links    | Underline draw from left          | Hover        | 250ms    | ease-in-out          |
| Logo ticker         | Infinite horizontal scroll        | Continuous   | 30s      | linear               |
| Page transitions    | Cross-fade via View Transitions API| Route change | 300ms    | ease-in-out          |
| Metric counters     | Count-up animation                | Scroll enter | 1500ms   | ease-out             |

### Recommended Libraries & Techniques
- **CSS-only**: Hover states, underline draws, subtle transforms, opacity transitions, and `@keyframes` for logo tickers.
- **GSAP**: Complex scroll-pinned sequences, parallax effects, and timeline-based hero animations.
- **Framer Motion** (React/Next.js): Component mount/unmount animations, layout animations, and page transitions.
- **Lottie**: Animated icon sequences on hover, loading indicators, and micro-celebration moments (e.g., successful form submit).
- **Intersection Observer**: All scroll-triggered reveals. Never use scroll event listeners directly.
- **View Transitions API**: Page-level transitions in multi-page or MPA architectures.

### Animation Anti-Patterns
- **Autoplay video with sound**: Immediately drives bounce. Video must be muted, inline, and user-initiated for full playback.
- **Scroll hijacking that locks the user**: Scroll-linked animations are acceptable, but never prevent the user from freely scrolling. No "one section at a time" full-page scroll locks.
- **Animations longer than 800ms for UI feedback**: Hover states, button presses, and micro-interactions must resolve within 200–300ms. Only narrative sequences (hero intros, code typing) can run longer.
- **Parallax on mobile**: Disable all parallax effects below the 768px breakpoint. They cause scroll jank on mobile browsers.

---

## SVG & Decorative Elements

### Use of SVGs
**Highly appropriate.** SVGs are essential for keeping DOM size small while rendering
sharp geometric visuals at any resolution. This sector relies heavily on SVG-based
backgrounds, illustrations, and decorative systems.

### Recommended SVG Types
- **Grid-line backgrounds**: Subtle dot grids or line grids (`stroke: #1E1E1E` on `#0A0A0A`) behind bento sections. Creates a technical, blueprint-like atmosphere.
- **Fluid gradient meshes**: Multi-stop radial gradients as SVG backgrounds behind hero sections. Animate subtly on load for a "living" environment.
- **Connecting node diagrams**: Pipeline/workflow visualizations showing data flow, API connections, or integration architectures.
- **Isometric product illustrations**: 3D-perspective SVG renderings of devices, dashboards, or abstract geometric shapes.

### Decorative Motifs
- Connecting nodes and data pipelines (visualizing integrations)
- Branching logic paths and decision trees (visualizing workflows)
- Cosmic/nebula themes with particle fields (for cloud/AI products)
- Circuit board traces and microchip patterns (for hardware-adjacent products)
- Terminal cursor blinks and command-line aesthetics

### What To Avoid
- **Organic shapes** (leaves, flowers, natural curves): Conflict with the engineered, digital-native aesthetic.
- **Hand-drawn doodles or sketch effects**: Undermine technical credibility.
- **Heavy decorative borders or frames**: Feel dated and template-like. Bento card borders should be 1px solid or gradient-glow, never ornamental.

---

## Navigation & Header

### Preferred Navigation Pattern
**"Sticky glassmorphism header"**
A fixed-position header with `backdrop-filter: blur(10px)` and a semi-transparent
background that floats above scrolling content. On scroll, the header gains a
subtle bottom border or shadow to separate it from content. The nav should feel
like part of the product's own UI — not a separate marketing element.

### Header Contents
- Logo position: Left-aligned
- Nav links: 5–7 top-level items (Product, Solutions, Developers, Pricing, Resources, Blog, Enterprise)
- CTA in header: Yes — right-aligned, primary accent color. Text: "Start for Free", "Get Started", or "Sign Up"
- Secondary header CTA: "Talk to Sales" or "Book a Demo" as a ghost/outline button
- Mobile: Hamburger icon triggering a full-screen overlay with stacked links

### Mega Menu
Essential for SaaS with multiple product lines. Mega menus should use multi-column
dropdowns with custom icons, brief one-line descriptions per item, and clear
category groupings (Features, Solutions, Resources). Include a "What's New"
section in the mega menu linking to the latest product updates.

### Scroll Behavior
- **0–50px**: Fully transparent background, no border
- **50px+**: Background transitions to `rgba(10, 10, 10, 0.8)` (dark) or `rgba(255, 255, 255, 0.9)` (light) with `backdrop-filter: blur(10px)` and a `1px` bottom border
- Logo and nav text remain unchanged; only the background surface shifts

---

## Footer Design

### Structure
Massive, multi-column "fat footer" acting as a complete secondary navigation system.
Minimum 4 columns on desktop: Product, Resources, Company, Legal.

### Must-Have Footer Elements
- Product column: Features, Pricing, Integrations, Changelog, API Status
- Resources column: Documentation, Blog, Community, Tutorials, Support
- Company column: About, Careers, Press, Contact, Partners
- Legal column: Privacy Policy, Terms of Service, Cookie Settings, Security
- Trust badges row: SOC2, GDPR, HIPAA compliance badges displayed prominently
- Social links: GitHub, Twitter/X, Discord, LinkedIn
- System status link: Link to a public status page (e.g., status.example.com)
- Newsletter signup: Simple inline email field

---

## Key Pages & Section Checklist

### Must-Have Pages
- [ ] **Homepage**: Hero with value prop, product demo, bento features, social proof, pricing teaser, final CTA
- [ ] **Pricing**: Clear tier comparison table with monthly/annual toggle. No hidden costs. Include FAQ section.
- [ ] **Documentation / Developers**: Full API reference, quickstart guides, SDK examples, code playground
- [ ] **Integrations / Marketplace**: Grid of integration logos with search/filter, individual integration detail pages
- [ ] **Case Studies / Customers**: 3–5 detailed stories with metrics, company logos, and named customer quotes
- [ ] **Security / Trust**: Infrastructure details, compliance certifications, encryption standards, SOC2 report access
- [ ] **Blog / Resources**: Technical blog posts, product updates, industry insights organized by category

### Hero Section Must-Haves
- [ ] Value proposition headline: under 10 words, benefit-driven, not feature-driven
- [ ] Clarifying sub-headline: 1–2 sentences explaining what the product does
- [ ] Primary CTA: low-friction (email field, `npm install` command, or "Start Free" button)
- [ ] Product visual: interactive dashboard mockup, live code snippet, or animated UI preview
- [ ] Social proof micro-bar: "Trusted by 10,000+ developers" or investor/customer logo strip

### Trust Signal Placement
- [ ] Customer/investor logos immediately below the hero section
- [ ] Compliance badges (SOC2, GDPR) in the footer and on the Security page
- [ ] Live metric counters (uptime %, requests served, active users) in a bento card
- [ ] Named customer testimonials with company, role, and photo before the pricing CTA
- [ ] "Built with" or "Powered by" endorsements from recognized technology partners

### CTA Strategy
- **Primary CTA**: "Start for Free" or "Get Started" — accent color, prominently placed in the hero, sticky in the nav header, and repeated in a final full-width section before the footer
- **Secondary CTA**: "Talk to Sales" or "Book a Demo" — ghost/outline button, paired alongside the primary CTA for enterprise visitors
- **Micro CTAs**: "Read the Docs", "View on GitHub", "See the API" — text links or subtle buttons placed within feature sections to drive technical exploration
- **Persistent CTA**: A sticky "Get Started" button in the navigation that remains visible on all pages during scroll

---

## Sector-Specific Do's and Don'ts

### DO
- ✅ Feature the actual product UI/dashboard prominently above the fold
- ✅ Implement a system-level dark/light mode toggle that respects OS preferences
- ✅ Highlight API endpoints and code snippets directly on marketing pages with syntax highlighting
- ✅ Use social proof with specific numbers ("Trusted by 12,847 developers") immediately below the hero
- ✅ Optimize obsessively for Core Web Vitals — slow page loads destroy software credibility instantly
- ✅ Include a keyboard shortcut (`Cmd+K` / `Ctrl+K`) to open a global search palette on the marketing site
- ✅ Show transparent pricing — even if it's "Starting at $X/mo" — above the fold on the pricing page
- ✅ Use monospaced fonts for all code, terminal commands, and API references without exception
- ✅ Build the marketing site with the same technology stack as the product where possible (Next.js for React products, etc.)
- ✅ Include a public changelog or "What's New" page to signal active development

### DON'T
- ❌ Hide pricing behind a "Contact Sales" wall without any starting price indication
- ❌ Use abstract buzzwords like "synergistic paradigm shift" — be literal and specific about capabilities
- ❌ Place autoplay video with sound anywhere on the site
- ❌ Use corporate stock photography of people in suits, handshakes, or staged laptop poses
- ❌ Ignore mobile responsiveness — even if the product is desktop-only, the marketing site must be flawless on mobile
- ❌ Use multi-step forms for simple demo requests — single-field email capture or one-page form maximum
- ❌ Deploy generic placeholder UI screenshots — always show the real product interface
- ❌ Overload pages with animations that push FCP above 1.5 seconds
- ❌ Use flat, unDraw-style vector illustrations as a substitute for product visuals
- ❌ Neglect the footer — a thin, minimal footer signals an incomplete or immature product

---

## Reference Websites

The following are the highest-quality websites in this sector to study before
starting any design work. Open and analyze at least 3 of these before making
major design decisions.

| # | URL              | Why It's Outstanding |
|---|------------------|----------------------|
| 1 | stripe.com       | Gold standard for SaaS conversion — hyper-focused bento grids, angled high-fidelity UI screenshots, and flawless gradient mesh backgrounds |
| 2 | vercel.com       | Defines developer-centric functional minimalism — perfect dark mode, utilitarian typography, and interactive command-line aesthetics |
| 3 | linear.app       | Pioneered "cosmic glow" dark mode — extraordinary spatial interactions, purple neon on OLED black, seamless scroll-linked animation |
| 4 | raycast.com      | Command-line aesthetic mirroring the product — keyboard-first navigation hints, orange accent glows, beautifully engineered micro-interactions |
| 5 | supabase.com     | Strong DevTool visual signature — vibrant neon green accents, dark mode default, grid-line background patterns, excellent documentation |
| 6 | revolut.com      | Sleek bento UI emphasizing financial security — high-contrast typography, crisp glassmorphism on cards, subtle but polished micro-interactions |
| 7 | mercury.com      | Elevated editorial approach to B2B tech banking — serene muted palette, sophisticated serif usage, highly polished card hover states |
| 8 | framer.com       | Scroll-triggered animations as live product demos — product interface merges with marketing design, fluid layout shifting |
| 9 | slack.com        | Masterclass in instant above-the-fold clarity — benefit-driven headline copy, masterful brand color use, generous macro whitespace |
|10 | cash.app         | Disruptive gamified 3D in fintech — heavy 3D coin rendering, vibrant non-traditional palette, kinetic typography |

> When in doubt about a design decision, ask: "Would this look at home on any of these sites?"

---

## Emerging Trends

The following design trends are currently appearing in best-in-class sites in
this sector. Consider adopting them selectively — they signal currency and
modernity without sacrificing professionalism.

1. **Generative Aesthetics**: Background visuals that react dynamically to live API data, server loads, or cursor movement. Sites like Formless use cursor-triggered particle effects and "living" interface backgrounds to reflect the underlying AI/data architecture. Apply this via WebGL particle fields or SVG noise animations that respond to mouse position.

2. **Interactive Command Palettes**: Integrating `Cmd+K` / `Ctrl+K` search palettes directly into the marketing site navigation. This trains users on the software's UI patterns before they even sign up. Build with a modal overlay containing fuzzy search across pages, docs, and blog posts.

3. **View Transitions API**: Browser-native page transitions replacing JavaScript-heavy route animations. The View Transitions API enables smooth cross-page fades and morph effects with minimal performance overhead. Apply this for multi-page SaaS marketing sites to create app-like navigation fluidity.

4. **Bento Grid Evolution**: Bento layouts are evolving from static card grids to interactive, hover-responsive modules. Cards now reveal additional information, trigger micro-animations, or display live data on hover — transforming the marketing page into a functional dashboard preview.

5. **AI-Native Interfaces**: Chat-style interfaces, streaming text reveals, and typing indicators are appearing on marketing sites to demonstrate AI capabilities. If the product involves AI/ML, consider embedding a live demo chat or prompt interface directly in the hero section.

---

## Quick-Reference Cheatsheet

> Copy-paste these values at the start of any new project in this sector.

**Primary Font:** Inter
**Body Font:** Inter
**Mono Font:** JetBrains Mono
**Primary Color:** `#7C3AED` (Electric Violet)
**Accent Color:** `#10B981` (Neon Green)
**Background (Dark):** `#0A0A0A`
**Background (Light):** `#FFFFFF`
**Surface (Dark):** `#1A1A1A`
**Surface (Light):** `#F7F9FC`
**Aesthetic Label:** Functional Minimalism
**Animation Level:** Medium
**Grid:** 12-col, 1280px max-width, 24px gutter, 8px base unit
**Nav Pattern:** Sticky glassmorphism header with blur
**Hero Approach:** Center-aligned H1 + sub-headline + CTA + interactive product visual
**Primary CTA:** "Start for Free"
**Secondary CTA:** "Talk to Sales"
**Trust Signals:** Customer logos, compliance badges (SOC2/GDPR), developer count, uptime metrics
**Performance Target:** FCP < 1.5s, all Core Web Vitals green
