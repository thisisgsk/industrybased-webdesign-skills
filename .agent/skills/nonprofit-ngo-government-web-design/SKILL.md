---
name: nonprofit-ngo-government-web-design
description: >
  Use this skill whenever designing or developing a website for a client in the
  Non-Profit, NGO, or Government sector. This includes charity landing pages,
  donation platforms, advocacy campaign sites, municipal service portals,
  government agency homepages, humanitarian organization websites, volunteer
  recruitment pages, and any layout, color, typography, or animation decision
  for mission-driven organizations. Trigger for ANY of these: "build a website
  for my nonprofit", "design a charity homepage", "create a donation landing
  page", "build a government services portal", "design an NGO campaign site",
  "create a volunteer signup page", "build a municipal website", "design a
  fundraising platform", "make an advocacy organization website", "create a
  humanitarian aid site".
---

# Non-Profit, NGO & Government Web Design Skill

This skill guides the design and development of high-quality websites for clients
in the Non-Profit, NGO & Government sector. Follow every guideline in this
document before making any design, layout, typography, color, animation, or
component decision.

When this skill is active, it overrides generic design defaults. Always prefer
the sector-specific guidance here over general best practices when they conflict.

---

## Sector Context

### Who The Client Is
The client is a mission-driven organization — a nonprofit charity, international
NGO, advocacy group, government agency, or municipal service provider. Their
primary currency is public trust, not profit. Revenue comes through donations,
grants, and taxpayer funding, making transparency and accountability non-negotiable.
They range from small community foundations to global organizations operating
across multiple countries and languages.

### Who The End User Is
Visitors split into two primary groups: (1) **constituents** seeking critical
services or public information — often anxious, in a hurry, and low on patience
for jargon — and (2) **donors and volunteers** evaluating whether this
organization is credible, efficient, and worthy of their money or time. Both
groups demand immediate trust signals. A broken or outdated design signals
mismanagement. Users expect jargon-free language, ultra-clear pathways, and
strict accessibility compliance.

### What The Website Must Achieve
- Establish trust and institutional credibility within the first 3 seconds
- Provide frictionless donation flows that convert in under 2 minutes
- Surface critical services and information with jargon-free navigation
- Tell compelling, mission-driven stories backed by real impact data
- Meet or exceed WCAG 2.1 AA accessibility standards (Section 508 for government)
- Deliver a fast, mobile-optimized experience (62%+ of traffic is mobile)

---

## Color System

### Primary Palette

**Palette 1 — "Trust & Authority" (Government / Civic)**
- Background: `#FFFFFF` — Clean, institutional white
- Surface: `#F7F9FC` — Cool gray for card backgrounds and alternating sections
- Surface Elevated: `#EDF1F7` — Soft blue-gray for hover states and highlighted blocks
- Border: `#D9E2EC` — Cool silver border for subtle separation
- Text Primary: `#1B2A3D` — Deep navy for absolute readability
- Text Secondary: `#627D98` — Muted steel blue for captions and metadata
- Primary: `#005EA2` — USWDS Federal Blue for navigation, links, and primary actions
- Accent: `#E52207` — Alert Red for emergency CTAs and urgent notices

**Palette 2 — "Nature & Growth" (Environmental / Humanitarian NGO)**
- Background: `#F4F6F4` — Soft sage gray, warm and grounded
- Surface: `#EBF0EB` — Light moss for card backgrounds
- Surface Elevated: `#DDE5DD` — Warm green-gray for hover states
- Border: `#C8D4C8` — Gentle sage borders
- Text Primary: `#1A2B1A` — Deep forest black for headings and body
- Text Secondary: `#5A6E5A` — Muted olive for secondary text
- Primary: `#2E593F` — Deep Forest Green for primary actions and structure
- Accent: `#F2A900` — Warm Amber for CTAs, donation buttons, and highlights

**Palette 3 — "Bold Advocacy" (Human Rights / Campaign Organizations)**
- Background: `#FAFAFA` — Near-white with neutral warmth
- Surface: `#F0F0F0` — Light gray for content cards
- Surface Elevated: `#E5E5E5` — Medium gray for interactive states
- Border: `#D4D4D4` — Neutral mid-gray borders
- Text Primary: `#1A1A1A` — Pure near-black for maximum impact
- Text Secondary: `#525252` — Neutral dark gray for secondary content
- Primary: `#1A1A1A` — Black for structural boldness and authority
- Accent: `#FFD700` — Bright Gold-Yellow for urgency, action CTAs, and highlights

### Color Usage Rules
- All color combinations must pass WCAG 2.1 AA contrast requirements — minimum 4.5:1 for normal text, 3:1 for large text. Verify every pairing with WebAIM Contrast Checker.
- Never rely exclusively on color to convey meaning (e.g., red for errors). Always pair color with icons, labels, or patterns.
- Use universally understood system colors: Blue for informational, Green for success/confirmation, Red for alerts/emergencies, Yellow/Amber for warnings.
- Accent colors are reserved for CTAs and high-priority action elements — never decorative fills.
- Government sites must use Palette 1 or a similarly restrained institutional palette. Avoid anything that could be perceived as partisan or promotional.

### Colors To Avoid
- **Bright neons** (`#39FF14`, `#FF00FF`): Feel unserious and undermine the gravitas required for mission-critical organizations. They signal entertainment, not advocacy.
- **Pastel baby tones** (`#FFB6C1`, `#B0E0E6`): Too soft and whimsical. They dilute urgency and make the organization look amateur.
- **Dark red as primary background** (`#8B0000`): Evokes danger and aggression. Red is effective as an accent for alerts but oppressive as a dominant color.
- **Trendy gradients with no brand logic**: Gradient backgrounds that serve no communicative purpose feel like a tech startup, not a public service.

### Emotional Logic
Blue communicates tranquility, trust, and institutional authority — essential for
government portals and health-focused NGOs where credibility is paramount. Deep
green conveys nature, harmony, and growth, resonating with environmental and
humanitarian organizations. Gold and amber inject controlled urgency and
optimism — they say "act now" without creating panic. The palette must signal:
"We are serious, transparent, and worthy of your trust."

---

## Typography System

### Recommended Font Pairings

**Pairing 1 — "Institutional Clarity"**
- Heading Font: Public Sans — Google Fonts (designed for government readability)
- Body Font: Source Sans Pro — Google Fonts
- Accent / Label Font: Roboto Condensed — Google Fonts

**Pairing 2 — "Authoritative & Warm"**
- Heading Font: Merriweather — Google Fonts
- Body Font: Open Sans — Google Fonts
- Accent / Label Font: Lato — Google Fonts

**Pairing 3 — "Modern Advocacy"**
- Heading Font: Inter — Google Fonts
- Body Font: Roboto — Google Fonts
- Accent / Label Font: Outfit — Google Fonts

### Type Scale

| Element        | Size (rem) | Weight | Line Height | Letter Spacing |
|----------------|------------|--------|-------------|----------------|
| H1 Hero        | 2.75–3.5   | 800    | 1.1         | -0.02em        |
| H2 Section     | 2.0–2.5    | 700    | 1.2         | -0.01em        |
| H3 Subheading  | 1.5–1.75   | 600    | 1.3         | 0              |
| Body           | 1.0–1.125  | 400    | 1.7         | 0              |
| Caption/Label  | 0.8125     | 500    | 1.4         | 0.05em         |
| CTA Button     | 1.0–1.125  | 700    | 1.0         | 0.03em         |
| Stat Number    | 3.0–4.0    | 800    | 1.0         | -0.02em        |
| Stat Label     | 0.875      | 600    | 1.3         | 0.08em         |

### Typography Rules
- Base body text must be at least 16px, preferably 18px. Many nonprofit and government audiences include older adults and users with visual impairments.
- Line height must be generous — 1.6 to 1.8 for body text — to assist users with cognitive or visual impairments.
- Maximum line width for body text: `65ch`. Long-form policy documents and impact reports are common; reading comfort is paramount.
- Use `font-variant-numeric: tabular-nums` for all financial figures, donation amounts, and statistical data to ensure decimal alignment.
- Uppercase text with wide letter-spacing (`0.05em–0.1em`) is effective for category labels and section eyebrow text — but never for paragraphs.
- All text must be selectable and rendered as HTML — never embedded in images. This is critical for screen readers and translation tools.

### Fonts To Avoid
- **Decorative / script fonts** (Pacifico, Great Vibes, Lobster): Undermine institutional credibility. These feel casual and personal, not authoritative and transparent.
- **Ultra-thin weights below 300**: Fail accessibility contrast requirements at standard sizes and are unreadable for older users.
- **Novelty or display fonts** (Impact, Comic Sans, Papyrus): Destroy trust instantly. No exceptions.
- **Overly stylized sans-serifs** (Audiowide, Orbitron): Feel techy and futuristic — wrong register for public service and humanitarian work.

---

## Layout & Spatial System

### Grid
- Base grid: 12-column — strict, predictable, and symmetrical
- Max content width: 1200px
- Wide breakout sections: 1440px (for full-bleed hero imagery and impact stats)
- Column gutter: 24px
- Base spacing unit: 8px — all margins, padding, and gaps must be multiples of 8

### Content Density
**Moderate.** Nonprofit and government sites handle vast amounts of information —
policy documents, service directories, impact reports, event calendars. Content
must be chunked into scannable cards, accordions, summary boxes, and tabbed
interfaces. Avoid walls of text. Every section should answer one clear question
and provide one clear action. Dense information requires visual structure, not
visual minimalism.

### Hero Section Approach
A clear, high-impact emotional photograph (real beneficiaries, real volunteers,
real community members) paired with a simple, powerful headline (under 10 words)
and two distinct CTAs: one for supporters ("Donate Now") and one for service
seekers ("Get Help" / "Find Services"). Government portals should lead with a
prominent search bar instead of a photograph. The hero must make the
organization's mission unmistakable within 2 seconds.

### Section Rhythm
Alternate between:
1. Full-bleed emotional imagery with overlay text (hero, impact stories)
2. Card-grid informational sections (services, programs, recent news)
3. Data/statistics highlight strips (impact numbers, donation counters)
4. Long-form content sections with generous whitespace (about, mission, reports)
5. Action-oriented sections with clear CTAs (donate, volunteer, petition)

This rhythm prevents cognitive fatigue while maintaining emotional engagement
across what can be very content-heavy pages.

### Whitespace Philosophy
Whitespace is essential for preventing cognitive overload on information-rich
sites. Generous vertical padding between sections (80–120px) allows each content
block to breathe and prevents the page from feeling like a dense government PDF.
Within sections, spacing between cards (24–32px) and between text blocks
(16–24px) ensures scannability. White space signals clarity and transparency —
cramped layouts signal bureaucratic chaos.

### Responsive Breakpoints
- Mobile: 375px (minimum target — majority of constituent traffic)
- Tablet: 768px
- Desktop: 1024px
- Wide: 1440px

---

## Visual Aesthetic Direction

### Primary Aesthetic
**"Accessible Utility"** (Government) / **"Emotional Transparency"** (NGO)
The visual identity communicates competence, transparency, and mission-driven
purpose. Government sites prioritize functional clarity — every element exists
to help citizens find services or information fast. NGO sites layer emotional
storytelling on top of this utility, using real-world photojournalism and
impact data to drive donations and volunteer signups. Both must feel
trustworthy, inclusive, and never decorative for decoration's sake.

### Alternative Aesthetic Options
- **"Monochromatic Bold"**: High-contrast black-and-white with one strong accent color (yellow, red). Best for advocacy groups, human rights organizations, and campaign-driven sites that need to make a bold, unapologetic statement. Reference: Amnesty International, ACLU.
- **"Tech-Forward Civic"**: Clean, component-based design with subtle gradients and plenty of structured white space. Best for modern municipal portals and digital government services. Reference: boston.gov, designsystem.digital.gov.
- **"Warm Community"**: Earthy tones, rounded cards, and approachable photography. Best for local community nonprofits, food banks, and family-service organizations. Reference: Feeding America, Quechua Benefit.

### Aesthetic Anti-Patterns
The following aesthetics are NOT appropriate for this sector:
- **Heavy WebGL/3D interactive experiences**: They crash on older devices common among low-income constituents, fail accessibility requirements, and signal misuse of donor funds on flashy tech.
- **Low-contrast pastel text on light backgrounds**: Fails WCAG requirements and is unreadable for a significant portion of the audience, many of whom are older or visually impaired.
- **Chaotic, asymmetric editorial layouts**: While trendy in magazine design, they confuse users who need to find critical services fast. Predictable grids are mandatory.
- **Dark mode as default for government sites**: Government portals must default to high-contrast light mode for maximum accessibility across all devices and lighting conditions.

---

## Imagery & Iconography

### Photography Style
- **Subject matter**: Real volunteers, actual beneficiaries, authentic community events, unposed candid moments of service delivery, and raw photojournalistic impact shots. Show diverse populations that reflect the communities being served.
- **Treatment**: Bright, unmanipulated, and honest. Keep images high-key with natural lighting. Avoid heavy filters, dramatic color grading, or over-saturated processing that makes situations look staged or inauthentic.
- **Composition**: Full-bleed for hero and impact sections, cropped/contained for card grids and profiles. Editorial-style documentary compositions that tell stories. Eye-level shots that treat subjects with dignity — never looking down on beneficiaries.
- **Stock vs. custom**: Avoid generic stock photos at all costs — they severely damage credibility. A donor who spots a stock photo assumes the organization is inauthentic. If custom photography is unavailable, use `generate_image` to create realistic, diverse community scenes that match the organization's mission.
- **What to avoid**: "Savior" imagery (outsiders helping helpless locals), poverty exploitation photos, overly polished corporate headshots, and any imagery that strips dignity from the people being served.

### Illustration (if applicable)
- **Style**: Clean, flat vector illustrations with limited color palettes. Isometric diagrams for explaining complex programs or service flows.
- **When to use**: Service category explainers, infographic hero sections for annual reports, process flowcharts for how donations are used, and icons for program areas.
- **When to avoid**: As primary hero imagery on landing pages — real photography is always more credible for mission-driven organizations. Never use cartoon-style illustrations for serious humanitarian topics.

### Icon Style
- **Type**: Line icons (stroke) — clean, functional, and universally readable
- **Stroke weight**: 1.5px for UI consistency
- **Recommended libraries**: Phosphor Icons, Lucide Icons, USWDS icons (for government), or custom SVG icons
- **Size standards**: 24px for inline/UI icons, 48px for feature list and service category icons, 80px for section-level decorative icons

---

## Animation & Interaction System

### Animation Philosophy
Animation in this sector is purely functional — it guides attention, confirms
interactions, and creates a sense of responsiveness. It should never be
decorative, distracting, or resource-intensive. The user is here for critical
services or to make a meaningful financial decision. Animation must respect
this seriousness and never feel frivolous.

### Animation Intensity Level
**Low** — Minimal, purposeful motion that prioritizes accessibility, speed, and
clarity. All animations must respect the `prefers-reduced-motion` media query
strictly. If any animation delays access to donation forms or service
information by even one second, remove it.

### Recommended Animation Types

| Element              | Animation Type                    | Trigger      | Duration | Easing              |
|---------------------|-----------------------------------|--------------|----------|----------------------|
| Hero heading        | Fade up                           | Page load    | 600ms    | ease-out             |
| Section elements    | Fade in (stagger by 100ms)        | Scroll enter | 400ms    | ease-out             |
| CTA buttons         | Scale 1.02 + subtle shadow deepen | Hover        | 200ms    | ease-out             |
| Navigation links    | Underline draw from left          | Hover        | 200ms    | ease-in-out          |
| Cards               | Lift shadow (2px → 8px)           | Hover        | 200ms    | ease-out             |
| Donation progress   | Width fill animation              | Scroll enter | 1200ms   | cubic-bezier(0.16, 1, 0.3, 1) |
| Impact counters     | Count-up number animation         | Scroll enter | 1500ms   | ease-out             |
| Page transition     | Fade                              | Route change | 250ms    | ease-in-out          |
| Accordion expand    | Height reveal + fade              | Click        | 300ms    | ease-out             |
| Alert/toast         | Slide down + fade in              | System event | 300ms    | ease-out             |

### Recommended Libraries & Techniques
- **CSS-only**: Hover states, underline draws, opacity/transform transitions, accordion reveals, progress bar fills. CSS-only is preferred for most interactions in this sector.
- **GSAP**: Count-up animations for impact statistics, scroll-triggered stagger reveals for card grids.
- **Framer Motion** (React/Next.js): Page transitions, layout animations for filtering services or programs.
- **Lottie**: Animated icons for confirmation states (checkmarks, loading spinners). Keep files under 50KB.
- **Intersection Observer**: All scroll-triggered reveals. Never use scroll event listeners directly.

### Animation Anti-Patterns
- **Autoplay video with sound**: Disruptive, inaccessible, and inappropriate for a site that may be accessed by users in crisis situations (e.g., emergency services, domestic violence resources).
- **Scroll hijacking or full-page scroll locks**: Never prevent free scrolling. Users accessing government services must be able to navigate freely and quickly.
- **Decorative particle effects or floating shapes**: Signal misuse of donor funds and distract from the mission. They also degrade performance on low-end devices.
- **Animations that ignore `prefers-reduced-motion`**: This is a hard requirement. All animations must be wrapped in a `@media (prefers-reduced-motion: no-preference)` query or equivalent JavaScript check.

---

## SVG & Decorative Elements

### Use of SVGs
**Functional and limited.** SVGs in this sector serve as icons, service category
identifiers, and accessibility tools — never as decorative flourishes. Every SVG
must communicate meaning or improve usability.

### Recommended SVG Types
- **Service category icons**: Clear, universally recognizable iconography for program areas (e.g., a house for housing, a shield for safety, a heart for health, a book for education). Must be simple enough to read at 24px.
- **Accessibility tool icons**: Language toggle, text-size adjustment, contrast mode switch, and screen reader indicators. These signal the organization's commitment to inclusive design.
- **Infographic elements**: Simple bar charts, pie graphs, and progress indicators for impact reports and annual summaries. Must include `aria-label` or alternative text.

### Decorative Motifs
- Globe / world map outlines (international NGOs, humanitarian organizations)
- Hands reaching, holding, or connecting (community service, mutual aid)
- Leaf and nature shapes (environmental organizations)
- Shield / badge shapes (government, protection services)
- Ribbon / awareness loops (health-related nonprofits, advocacy campaigns)

### What To Avoid
- **Complex animated SVG backgrounds**: They degrade performance on low-end devices common among constituents and serve no functional purpose.
- **Abstract geometric mesh or blob shapes**: Feel like tech startups, not public service organizations. They undermine institutional seriousness.
- **Decorative SVG borders or ornamental dividers**: Add visual noise without communicating anything. Use simple horizontal rules or whitespace instead.

---

## Navigation & Header

### Preferred Navigation Pattern
**"Persistent sticky header with contrasting action button"**
A fixed-position header with a highly visible, high-contrast CTA button
("Donate" or "Emergency Services") permanently visible in the top right.
For government portals, the right-side CTA should be "Report an Issue" or
"Contact Us." The header must remain accessible at all scroll depths because
users may decide to donate or seek emergency services at any moment during
their visit.

### Header Contents
- Logo position: Left-aligned (standard for government and institutional sites)
- Nav links: 5–7 maximum, grouped by user intent (e.g., "How to Help," "Our Impact," "Programs & Services," "About Us," "News")
- CTA in header: Yes — right-aligned, accent color, high contrast. Text: "Donate Now", "Get Help", or "Emergency Services"
- Mobile: Hamburger menu with full-screen overlay. Must prioritize: **Donate**, **Get Help / Services**, **Contact** at the top of the mobile menu
- Accessibility controls: Optional language toggle and text-size control in the utility bar above the main navigation

### Mega Menu Guidance
Mega menus are often necessary for large organizations with complex service
directories or multinational operations. Group links by user intent, not
internal department structure. Use clear category headings, limit each category
to 5–7 links, and include a brief description or icon for each top-level
category. Always include a search bar within the mega menu for sites with 20+
pages.

### Scroll Behavior
- **0–60px**: Full-color header with organization logo, utility bar (language, accessibility), main navigation, and CTA button
- **60px+**: Compact header — utility bar collapses, logo reduces in size, background solidifies with `backdrop-filter: blur(8px)` and a subtle bottom shadow
- CTA button remains unchanged and always visible
- Skip-to-content link appears on focus for keyboard users (required for accessibility)

---

## Footer Design

### Structure
A comprehensive, well-organized footer that serves as the site's accountability
section — providing transparency credentials, legal information, and every
pathway a user might need.

### Must-Have Footer Elements
- **EIN / Tax ID number**: Visible for tax-deductible donation verification
- **Charity Navigator / GuideStar rating**: Badge or link demonstrating third-party accountability
- **Full mailing address**: For institutional credibility and legal compliance
- **Phone number**: Hyperlinked with `tel:` protocol for mobile tap-to-call
- **Privacy Policy and Terms of Use**: Required by law; link prominently
- **Accessibility Statement**: A dedicated page or section describing accessibility commitments and how to report barriers
- **Multi-language translation toggle**: If serving multilingual populations, provide language options in the footer and header
- **Newsletter signup**: Simple inline email field for updates and advocacy alerts
- **Social media links**: Place organization's active social channels (Facebook, Twitter/X, Instagram, LinkedIn, YouTube)
- **Repeated Donate CTA**: Final opportunity to convert before exit
- **Annual report / financials link**: Direct link to most recent financial disclosures

---

## Key Pages & Section Checklist

### Must-Have Pages
- [ ] **Donation Page**: Frictionless, distraction-free (strip main navigation). Pre-selected tier amounts ($25, $50, $100, $250) with a monthly recurring option. Must include a clear explanation of where money goes. Support credit card, PayPal, Apple Pay, and Google Pay. Completable in under 2 minutes.
- [ ] **About / Mission**: Clear mission statement, organizational history, leadership bios with photos, and a compelling "Why We Exist" narrative. Supported by impact photography.
- [ ] **Programs & Services**: Organized directory of programs, services, or operations. Card-based layout with clear descriptions, eligibility info, and action links.
- [ ] **Impact / Annual Report**: Data-driven page with key metrics, progress charts, beneficiary stories, and financial transparency. Downloadable PDF supplement acceptable, but key data must be in HTML.
- [ ] **Volunteer / Get Involved**: Signup form, descriptions of volunteer opportunities, time commitments, and testimonials from current volunteers.
- [ ] **News / Blog**: Regularly updated content hub for press releases, field reports, advocacy updates, and event announcements. Card grid with featured article.
- [ ] **Contact**: Multiple contact methods (form, email, phone, physical address), office hours, and a map embed for physical locations.

### Hero Section Must-Haves
- [ ] High-impact, authentic photograph of real people the organization serves
- [ ] Clear, powerful headline — under 10 words — stating the mission or urgent need
- [ ] Two distinct CTAs: one for supporters ("Donate Now") and one for service seekers ("Get Help")
- [ ] For government portals: prominent search bar replacing the emotional headline

### Trust Signal Placement
- [ ] Charity Navigator / GuideStar / BBB rating badge near the top of the homepage or in the hero
- [ ] Financial transparency metrics (percentage of funds going to programs) visible on the homepage
- [ ] Real beneficiary testimonials and impact stories placed before the primary donation CTA
- [ ] Partner and funder logos displayed in a dedicated strip (UN, foundations, government agencies)

### CTA Strategy
- **Primary CTA**: "Donate Now" — accent color, placed in the hero, sticky in the header, and repeated in a final full-width section before the footer. Donation page strips main navigation to eliminate distractions.
- **Secondary CTA**: "Get Help" / "Find Services" / "Take Action" — outline/ghost button, paired alongside the primary CTA in the hero for service seekers or advocates
- **Micro CTAs**: "Sign a Petition", "Volunteer", "Share This Story", "Read the Report" — contextual text links or subtle buttons within relevant content sections

---

## Sector-Specific Do's and Don'ts

### DO
- ✅ Ensure strict WCAG 2.1 AA compliance on every page — alt text for all images, ARIA labels, full keyboard navigation, skip links, and proper heading hierarchy
- ✅ Feature financial transparency prominently — show donors exactly how their money is used with clear percentages and impact metrics
- ✅ Use high-contrast color pairings verified with WebAIM Contrast Checker — minimum 4.5:1 for normal text, 3:1 for large text
- ✅ Strip the main navigation from the donation page to eliminate distractions and maximize conversion
- ✅ Provide pre-selected donation tiers ($25, $50, $100) with a monthly recurring option checked by default — reduce decision friction
- ✅ Support digital wallet payments (Apple Pay, Google Pay, PayPal) alongside traditional credit card processing
- ✅ Use descriptive anchor text for all links — "Read our 2024 Impact Report" instead of "Click here"
- ✅ Include an accessibility statement page detailing your compliance standards and how to report barriers
- ✅ Test on low-end devices and slow connections — many constituents access government and nonprofit services on budget phones and public Wi-Fi

### DON'T
- ❌ Use "click here" for link text — it is meaningless for screen reader users and fails accessibility best practices
- ❌ Require account creation for one-time donations — this is the single largest source of donor abandonment
- ❌ Rely exclusively on color to convey meaning (e.g., red text for errors) — always pair with icons, labels, or patterns
- ❌ Hide the mission statement below the fold — it must be the first thing a visitor reads or sees
- ❌ Use autoplay video with sound on any page — many users access these sites in public, at work, or in crisis situations
- ❌ Deploy heavy JavaScript frameworks or WebGL effects that crash on older devices common among low-income constituents
- ❌ Use jargon, acronyms, or internal department names in navigation — write for the public, not for the organization's staff
- ❌ Bury the donation button — it must be accessible within one click from any page at any scroll depth

---

## Reference Websites

The following are the highest-quality websites in this sector to study before
starting any design work. Open and analyze at least 3 of these before making
major design decisions.

| # | URL                        | Why It's Outstanding |
|---|----------------------------|----------------------|
| 1 | charitywater.org           | The gold standard for modern NGO design — interactive impact maps, minimalist tech-forward UI, and data-driven storytelling that drives donations |
| 2 | boston.gov                  | Cutting-edge municipal portal — search-first hero, high-contrast typography, service-oriented bento grid, and exemplary accessibility compliance |
| 3 | designsystem.digital.gov   | The benchmark for accessible government design — strict 4.5:1 contrast ratios, component-based architecture, and ultra-fast load speeds |
| 4 | feedingamerica.org          | Masterful dual-path UX with highly visible "Need Help" vs "Donate" pathways, sticky navigation, and real-world photojournalism |
| 5 | amnesty.org                | Manages global multilingual news and advocacy with striking yellow/black brand identity, dense but scannable grids, and persistent urgency in CTAs |
| 6 | woundedwarriorproject.org  | Story-led donation funnels with high-contrast palette, hero video backgrounds, and frictionless recurring donation widgets |
| 7 | kiva.org                   | E-commerce-style micro-lending with profile-card grids, progress bars for funding goals, and a clean optimistic palette that drives engagement |
| 8 | worldwildlife.org          | Stunning macro photography paired with urgent conservation stats, clear symbolic branding, and compelling animal-centric emotional connection |
| 9 | greenpeace.org.au          | Action-oriented urgency with protest-style bold typography, petition forms integrated alongside donations, and high-contrast CTAs |
|10 | aclu.org                   | Text-heavy legal advocacy made digestible through magazine-style editorial grids, clear red/blue contrast, and sticky action banners |

> When in doubt about a design decision, ask: "Would this look at home on any of these sites?"

---

## Emerging Trends

The following design trends are currently appearing in best-in-class sites in
this sector. Consider adopting them selectively — they signal currency and
modernity without sacrificing professionalism.

1. **Digital Wallet Donation Integration**: Integrating Apple Pay, Google Pay, and PayPal directly into the donation flow as the primary payment options, with traditional credit card entry as a fallback. This significantly reduces friction and boosts conversion rates — mobile donors can complete a gift in under 30 seconds. Implement using Stripe or PayPal SDK with one-tap payment buttons prominently placed above the credit card form.

2. **AI-Powered Accessibility Widgets**: Deploying dynamic accessibility overlays (like UserWay or AccessiBe — used judiciously alongside native accessibility) to offer real-time contrast adjustments, text-to-speech, dyslexia-friendly font toggles, and keyboard navigation enhancements directly on the site. These signal genuine commitment to inclusion and serve aging donor demographics.

3. **Interactive Impact Dashboards**: Replacing static annual reports with live, interactive data visualizations — donation progress bars that fill in real time, maps showing geographic reach of services, and before/after sliders for project outcomes. These build donor confidence by making impact tangible and immediate. Implement with lightweight charting libraries (Chart.js, Recharts) or custom SVG animations.

---

## Quick-Reference Cheatsheet

> Copy-paste these values at the start of any new project in this sector.

**Primary Font:** Public Sans
**Body Font:** Source Sans Pro
**Accent Font:** Roboto Condensed
**Primary Color (Govt):** `#005EA2` (Federal Blue)
**Primary Color (NGO):** `#2E593F` (Deep Forest)
**Accent Color (Govt):** `#E52207` (Alert Red)
**Accent Color (NGO):** `#F2A900` (Warm Amber)
**Background:** `#FFFFFF` (Govt) / `#F4F6F4` (NGO)
**Surface:** `#F7F9FC` (Govt) / `#EBF0EB` (NGO)
**Text Primary:** `#1B2A3D` (Govt) / `#1A2B1A` (NGO)
**Aesthetic Label:** Accessible Utility (Govt) / Emotional Transparency (NGO)
**Animation Level:** Low — functional, purposeful, always respects prefers-reduced-motion
**Grid:** 12-col, 1200px max-width, 24px gutter, 8px base unit
**Nav Pattern:** Persistent sticky header with contrasting "Donate" button always visible
**Hero Approach:** Emotional photo + mission headline + dual CTAs (Donate / Get Help)
**Primary CTA:** "Donate Now"
**Secondary CTA:** "Get Help" / "Take Action"
**Trust Signals:** Charity Navigator badge, financial transparency metrics, real beneficiary stories, partner logos
**Accessibility:** WCAG 2.1 AA mandatory, Section 508 for government
**Donation Page:** Distraction-free (no main nav), pre-set tiers, recurring default, digital wallets
**Mobile Priority:** Donate, Get Help, Contact — in that order
**Performance Target:** FCP < 1.5s, all Core Web Vitals green, images lazy-loaded and optimized
