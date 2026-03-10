---
name: designing-art-culture-entertainment-websites
description: >
  Use this skill whenever designing or developing a website for a client in the
  Arts, Culture, or Entertainment industry. This includes museum websites,
  performing arts and theatre sites, sports team pages, esports organization
  sites, live event and concert venue pages, gallery portfolios, exhibition
  microsites, athlete personal brands, and any layout, color, typography, or
  animation decision for arts, culture, or entertainment services. Trigger for
  ANY of these: "build a website for my museum", "design a theatre homepage",
  "create an esports team site", "build a sports franchise website", "design a
  gallery portfolio", "create an exhibition landing page", "build a performing
  arts venue site", "design an athlete personal brand page", "make a concert
  venue website", "create a gaming organization site".
---

# Arts, Culture & Entertainment Web Design Skill

This skill guides the design and development of high-quality websites for clients
in the Arts, Culture & Entertainment sector. Follow every guideline in this
document before making any design, layout, typography, color, animation, or
component decision.

When this skill is active, it overrides generic design defaults. Always prefer
the sector-specific guidance here over general best practices when they conflict.

---

## Sector Context

### Who The Client Is
The client operates a museum, performing arts venue, sports franchise, esports
organization, live event company, gallery, or cultural institution. They range
from boutique independent theatres and regional museums to internationally
recognized sports teams and major cultural institutions. Their primary business
goal is to translate the visceral, physical thrill of a live experience into a
digital interface that drives ticket sales, merchandise conversions, fan loyalty,
and cultural engagement.

### Who The End User Is
Visitors arrive seeking entertainment, cultural inspiration, or fan community
connection. They are emotionally primed — intellectually curious for traditional
arts, tribally loyal and adrenaline-driven for sports and esports. They respond
to high-fidelity multimedia, dramatic storytelling, bold visual identity, and
a sense of exclusivity or belonging. Trust is built through immersive visual
experiences, real-time information (schedules, scores, lineups), and frictionless
access to tickets and merchandise.

### What The Website Must Achieve
- Immerse the visitor in the atmosphere of the live experience within seconds of landing
- Drive ticket sales and event bookings through frictionless, integrated purchase flows
- Showcase current and upcoming events, exhibitions, or matches with dramatic, compelling presentation
- Convert visitors into fans and subscribers through newsletter signups, loyalty programs, and social integration
- Sell merchandise with a seamlessly embedded, brand-consistent shopping experience
- Provide real-time, dynamic content (scores, schedules, rosters, exhibition calendars) that rewards repeat visits

---

## Color System

### Primary Palette

**Palette 1 — "Gallery White" (Museums / Fine Arts / Theatre)**
- Primary: `#1A1A1A` — Ink Black for commanding headings and structural typography
- Secondary: `#4A4A4A` — Slate Gray for body text and secondary elements
- Accent: `#8C1C13` — Curtain Red for CTAs, highlights, and interactive focal points
- Background: `#FDFBF7` — Gallery White for a clean, reverent canvas that defers to imagery
- Surface: `#F0EDE8` — Warm Stone for card backgrounds and alternating sections
- Text Primary: `#1A1A1A` — Ink Black for maximum readability
- Text Secondary: `#6B6B63` — Muted Gray for captions, dates, and metadata

**Palette 2 — "Deep Void" (Esports / Sports / Nightlife / Live Events)**
- Primary: `#00E5FF` — Neon Cyan for primary headings, highlights, and interactive states
- Secondary: `#FF2D95` — Electric Magenta for secondary accents, badges, and live indicators
- Accent: `#FFEA00` — High-Voltage Yellow for CTAs, notifications, and critical callouts
- Background: `#0B0F1A` — Deep Void Black for an immersive, stadium-screen experience
- Surface: `#141A2E` — Midnight Navy for card backgrounds, panels, and data containers
- Text Primary: `#FFFFFF` — Pure White for maximum contrast on dark surfaces
- Text Secondary: `#8A94A6` — Steel Blue Gray for metadata, timestamps, and captions

**Palette 3 — "Heritage Stage" (Heritage Arts / Classical Music / Cultural Institutions)**
- Primary: `#2C2C2C` — Deep Charcoal for established, timeless authority
- Secondary: `#5B4A6B` — Plum for cultured sophistication and theatrical warmth
- Accent: `#C4A34D` — Stage Gold for CTAs, award highlights, and prestige markers
- Background: `#FAF8F5` — Soft Ivory for editorial elegance
- Surface: `#EDEAE4` — Warm Linen for alternating sections and content blocks
- Text Primary: `#1C1C1C` — Rich Black for maximum readability
- Text Secondary: `#6B6B63` — Muted Olive Gray for captions and supporting text

### Color Usage Rules
- For museums and fine arts, the background must remain neutral (Gallery White or Soft Ivory) to let artwork and photography command complete attention — the website is a digital gallery wall.
- For esports and sports, dark backgrounds are mandatory. Neon accents must be used sparingly — reserve them for interactive states, live indicators, headings, and CTAs. Never use neon as a flat background fill.
- Accent colors are reserved exclusively for CTAs, hover states, live match indicators, and key interactive elements. Never apply them to large background areas.
- Maintain a minimum contrast ratio of 4.5:1 for all body text. On dark backgrounds, ensure white or light text is never placed over bright neon elements without a contrast buffer.
- Use CSS gradients (`linear-gradient(to top, rgba(0,0,0,0.7), transparent)`) at the base of hero images and video backgrounds to guarantee text legibility.

### Colors To Avoid
- **Pastels or soft tones** (for esports/sports): Feel weak, completely undermining the adrenaline and intensity these brands demand.
- **Warm browns or earth tones** (for esports/sports): Read as outdated and grounded — the opposite of the futuristic, digital-native identity these organizations project.
- **Bright primary reds and blues** (for museums/theatre): Feel commercial and generic, conflicting with the intellectual prestige and curation of cultural institutions.
- **Generic corporate blues or greens** (all sub-sectors): Misaligned with every audience in this sector. These signal enterprise software, not entertainment.

### Emotional Logic
Dark backgrounds with neon accents directly replicate the sensory environment of
a gaming arena, stadium under floodlights, or a nightclub — triggering
adrenaline, excitement, and digital-native identity. Gallery whites and stark
blacks replicate the museum environment, deferring all attention to the artwork
or performance imagery and creating a premium, intellectual atmosphere that
signals curation and cultural authority. Heritage tones (golds, plums, deep
reds) evoke theatrical curtains, gilt frames, and concert hall luxury — signaling
tradition, artistry, and prestige.

---

## Typography System

### Recommended Font Pairings

**Pairing 1 — "Editorial Elegance" (Museums / Theatre / Fine Arts)**
- Heading Font: Playfair Display — Google Fonts
- Body Font: Inter — Google Fonts
- Accent / Label Font: Outfit (uppercase, tracked) — Google Fonts

**Pairing 2 — "High-Impact Arena" (Esports / Sports)**
- Heading Font: Bebas Neue — Google Fonts
- Body Font: Inter — Google Fonts
- Accent / Label Font: Oswald (uppercase, tracked) — Google Fonts

**Pairing 3 — "Classical Stage" (Heritage Arts / Cultural Institutions)**
- Heading Font: Cormorant Garamond — Google Fonts
- Body Font: DM Sans — Google Fonts

### Type Scale

| Element         | Size (rem) | Weight | Line Height | Letter Spacing |
|----------------|------------|--------|-------------|----------------|
| H1 Hero        | 4.0–6.0    | 700    | 0.95        | -0.03em        |
| H2 Section     | 2.5–3.5    | 700    | 1.05        | -0.02em        |
| H3 Subheading  | 1.5–2.0    | 600    | 1.15        | -0.01em        |
| Body           | 1.0–1.125  | 400    | 1.7         | 0              |
| Caption/Label  | 0.75–0.875 | 500    | 1.5         | 0.06em         |
| CTA Button     | 0.875–1.0  | 700    | 1.0         | 0.1em          |

### Typography Rules
- H1 headings in this sector are oversized structural elements, not just labels. Expect screen-filling, viewport-dominant headlines that function as visual architecture — especially for sports and esports.
- For museums and theatre, use elegant serif headings at light-to-regular weight (400) with tight line-height for an editorial, intellectual presence.
- For esports and sports, use bold condensed sans-serifs at heavy weight (700–900) with aggressive negative letter-spacing for maximum visual impact and adrenaline.
- Kinetic (animated) typography is permitted and encouraged in this sector — text that splits, reveals, or animates on scroll creates theatrical drama.
- All uppercase labels and navigation items must have wide tracking (`letter-spacing: 0.06em` minimum) for legibility and style.
- Body text must remain at `16px` (`1rem`) minimum with generous line-height (`1.7`) for comfortable readability in longer descriptions (exhibition texts, event details, player bios).
- Maximum line width for body text: `65ch`.

### Fonts To Avoid
- **Generic system fonts** (Arial, Times New Roman): Signal zero design investment — unacceptable for any creative or entertainment brand.
- **Rounded / playful fonts** (e.g., Fredoka, Nunito): Trivialize the intensity of sports and the seriousness of cultural institutions.
- **Thin / ultra-light weights** (for esports/sports): Feel fragile and passive — the opposite of competitive energy.
- **Script / handwritten fonts**: Feel unprofessional for institutions and amateurish for sports organizations.
- **Standard corporate sans-serifs at regular weight** (e.g., plain Roboto, Source Sans): Read as generic enterprise — not entertainment.

---

## Layout & Spatial System

### Grid
- Base grid: Asymmetrical, masonry, and intentionally broken grids — entertainment sites must break rigid structures to create visual dynamism, movement, and controlled chaos
- Max content width: 1440px (allow hero imagery and video to extend full-bleed beyond)
- Column gutter: 24px (desktop), 16px (mobile)
- Base spacing unit: 8px — all spacing must be multiples of 8
- For esports roster pages and match statistics, use dense bento-style grids to pack data into clean, tight containers
- For museum and gallery pages, use airy masonry layouts with generous spacing to create a gallery-walk pacing

### Content Density
**Variable by sub-sector.** Museums and fine arts demand sparse, airy layouts
where each artwork or exhibition gets room to breathe — the digital equivalent
of a gallery wall. Esports and sports sites require dense, information-rich
layouts packing match statistics, video feeds, news tickers, merchandise, and
roster data into tight, well-organized bento grids. The density difference
between a museum site and an esports site is enormous — treat them as distinct
layout paradigms even under the same skill.

### Hero Section Approach
A full-screen (100vh), auto-playing high-definition video loop — a performance
trailer, game highlight reel, exhibition walkthrough, or live event montage —
without sound. Overlay with a bold headline (event title, exhibition name, or
brand tagline) and a clear primary CTA ("Get Tickets", "Watch Now", "Explore").
The video must be muted by default with optional sound controls. Apply a dark
gradient overlay (`linear-gradient(to top, rgba(0,0,0,0.6) 0%, transparent 50%)`)
for text legibility. The hero is the stage curtain opening — it must be
cinematic, dramatic, and immediately immersive.

### Section Rhythm
Pace the user like a narrative experience. Follow this rhythm:
1. **Full-bleed hero video/image** — immersive, cinematic, auto-playing, with a single headline and CTA
2. **Featured content block** — current exhibition, upcoming match, or headline event with dramatic imagery
3. **Event/Exhibition grid** — calendar-driven grid of upcoming events with dates, times, and ticket links
4. **Immersive story section** — editorial deep-dive into a featured artist, player, or performance
5. **Merchandise or fan engagement block** — product showcase or newsletter/loyalty signup
6. **Social proof / community section** — social feeds, fan content, sponsor logos, or media embeds

Maintain 80–140px vertical padding between major sections on desktop. For
esports and sports sites, sections should feel like rapid cuts in a highlight
reel. For museums and theatre, sections should feel like walking into the next
gallery room.

### Whitespace Philosophy
In museums and fine arts, whitespace functions as a digital gallery wall — it is
sacred, intentional space that elevates the artwork and prevents visual noise
from competing with the exhibits. In esports and sports, whitespace is minimal
but deliberate — tight gutters between data-dense panels create a dashboard-like
efficiency, but key moments (hero sections, flagship player features) still
need dramatic negative space to land with impact.

### Responsive Breakpoints
- Mobile: 375px (min target)
- Tablet: 768px
- Desktop: 1024px
- Wide: 1440px
- Ultra-wide: 1920px (important for full-bleed cinematic presentation)

---

## Visual Aesthetic Direction

### Primary Aesthetic
**"Immersive Storytelling"**
The website is not a brochure — it is an extension of the live experience. Every
page must feel like stepping into a curated space: a darkened theatre before the
curtain rises, a buzzing arena moments before kickoff, or a hushed gallery lit
by spotlighting. The design is inherently theatrical, using dramatic lighting,
cinematic composition, bold typography-as-architecture, and scroll-driven
narrative reveals to immerse the visitor in the world of the brand.

### Alternative Aesthetic Options
- **"Cyberpunk / Sci-Fi"**: High-contrast neon-on-black with geometric patterns, glitch effects, HUD-style data overlays, and futuristic UI elements. Best for esports organizations, gaming brands, and emerging digital entertainment that wants to signal cutting-edge technology and virtual culture. Reference: Team Liquid, Fnatic.
- **"Editorial Minimalist"**: Clean, gallery-white canvas with refined serif typography, precise image grids, and museum-like restraint. Best for fine art galleries, classical music venues, and cultural institutions that want the art itself to be the only protagonist. Reference: Natural History Museum, MoMA.

### Aesthetic Anti-Patterns
The following aesthetics are NOT appropriate for this sector:
- **Generic corporate / enterprise**: Clean blue-and-white layouts with stock photography and rounded cards. This signals software, not entertainment. It kills the emotional charge immediately.
- **Overly colorful / playful**: Bright rainbow palettes, cartoon illustrations, and bouncy animations trivialize the cultural weight of institutions and the competitive intensity of sports.
- **Dense portal / classified-ad aesthetics**: Small thumbnails, sidebar-heavy layouts, and text-link-dominated navigation. These reduce immersive experiences to commodity listings.

---

## Imagery & Iconography

### Photography Style
- **Subject matter**: Dramatic performance shots with theatrical lighting, action photography with motion blur and high-speed capture, exhibition installation shots with spatial depth, crowd atmosphere shots, and backstage or behind-the-scenes content that creates intimacy.
- **Treatment**: High contrast, dramatic lighting with deep blacks and vivid highlights. For museums: neutral, faithful color reproduction to respect the artwork. For sports/esports: duotone color grading, saturated action shots, and high-energy compositions. Use cut-out subjects overlapping text to create a layered, 3D magazine effect.
- **Composition**: Full-bleed and edge-to-edge is the default for hero and feature sections. Use editorial-style asymmetric placement for gallery pages. Support parallax layering between foreground subjects and background environments.
- **Stock vs. custom**: Custom event photography and professional action shots are critical. If stock is unavoidable, use only high-production editorial or sports photography from premium sources. Never use generic event stock with flat corporate lighting.
- **What to avoid**: Low-resolution smartphone photos of events, flash-lit audience shots, generic stock images of "people having fun", poorly lit exhibition photos that flatten the artwork, and heavily watermarked or compressed images.

### Illustration (if applicable)
- **Style**: Not generally appropriate for most sub-sectors. If used, restrict to bold graphic poster art (for event promotion), abstract generative patterns (for digital/tech-forward brands), or precise architectural diagrams (for venue maps).
- **When to use**: Venue seating maps, event poster graphics, wayfinding diagrams, and stylized event identity graphics.
- **When to avoid**: Never substitute illustration for event photography. Avoid cartoon or clip-art depictions of performances, athletes, or exhibits.

### Icon Style
- **Type**: For museums/theatre: thin line icons with 1.5px stroke weight for elegance. For esports/sports: filled or duotone icons with sharp geometric edges for boldness.
- **Stroke weight**: 1.5px (museums/theatre), 2px (sports/esports)
- **Recommended libraries**: Phosphor Icons (for arts), Lucide Icons (general), or custom SVG icon sets for brand-specific identity
- **Size standards**: 24px UI icons, 40px feature icons (ticket, calendar, location), 64px section icons

---

## Animation & Interaction System

### Animation Philosophy
Animation in entertainment is not decorative — it IS the entertainment. The
website is a stage, and motion design is the performance. Animations must create
the sensation of a curtain rising, a spotlight sweeping, or a highlight reel
unfolding. Every transition should feel like a dramatic reveal, building
anticipation and rewarding the user's attention.

### Animation Intensity Level
**High / Expressive** — This is one of the few sectors where aggressive,
prominent animation is not only acceptable but expected. The website is part of
the entertainment product. Use WebGL for 3D environments, GSAP for physics-based
interactions, and custom scroll-triggered sequences that feel like interactive
cinema. However, all animation MUST degrade gracefully on mobile and respect
`prefers-reduced-motion` settings.

### Recommended Animation Types

| Element              | Animation Type                   | Trigger      | Duration | Easing                         |
|---------------------|----------------------------------|--------------|----------|--------------------------------|
| Hero heading        | Split text character reveal       | Page load    | 1000ms   | cubic-bezier(0.25, 1, 0.5, 1) |
| Hero video overlay  | Fade up from black               | Page load    | 800ms    | ease-out                       |
| Section elements    | Curtain-wipe clip-path reveal    | Scroll enter | 900ms    | cubic-bezier(0.25, 1, 0.5, 1) |
| Section headings    | Staggered word-by-word reveal    | Scroll enter | 700ms    | cubic-bezier(0.25, 1, 0.5, 1) |
| CTA buttons         | Scale up + glow/shadow pulse     | Hover        | 250ms    | ease-out                       |
| Navigation links    | Underline draw-in or color shift | Hover        | 200ms    | ease-in-out                    |
| Cards (events)      | Lift + shadow increase           | Hover        | 300ms    | ease-out                       |
| Gallery items       | Parallax depth layer             | Scroll       | N/A      | linear                         |
| Custom cursor       | Shape-shift near gallery items   | Mouse move   | 100ms    | linear                         |
| Page transition     | Curtain close/open (wipe)        | Route change | 600ms    | cubic-bezier(0.65, 0, 0.35, 1)|
| Live match ticker   | Continuous horizontal scroll     | Auto         | 20000ms  | linear (infinite)              |
| Player/cast cards   | 3D tilt on hover                 | Hover        | 300ms    | ease-out                       |

### Recommended Libraries & Techniques
- **CSS-only**: Hover transitions, opacity fades, clip-path reveals, `@keyframes` for looping animations (tickers, pulse effects), and CSS custom properties for theme-driven animation values.
- **GSAP + ScrollTrigger**: The primary animation library for this sector. Use for timeline-based scroll sequences, staggered reveals, parallax effects, text splitting (SplitText plugin), and page transitions. ScrollTrigger is essential for scroll-linked narrative pacing.
- **Three.js / WebGL**: For 3D virtual gallery environments, stadium walkthroughs, and interactive 3D objects. Use selectively for hero sections or dedicated experience pages — do not burden every page with WebGL.
- **Framer Motion** (React): Component enter/exit animations, layout transitions for filtering exhibition or event grids, and shared layout animations between list and detail views.
- **Lottie**: Animated logos, loading sequences, and micro-interaction feedback (e.g., "added to cart" confirmation).
- **Intersection Observer**: For triggering scroll-based reveals when GSAP is not present. Never use raw scroll event listeners.

### Animation Anti-Patterns
- **Auto-play audio on any element**: Completely unacceptable. All video and audio must be user-initiated. Muted autoplay video for backgrounds is the only exception.
- **Animations that destroy mobile performance**: Every animation must be tested on mid-range mobile devices. Disable or simplify WebGL and particle effects on mobile. Battery drain is a hard bounce.
- **Generic fade-in-up on everything**: Lazy, repetitive fade-up animations on every element signal a template, not a crafted experience. Vary animation types per section.
- **Scroll hijacking on content pages**: Users must be able to browse event listings and schedules freely. Never lock users into forced section snapping on pages with practical information (calendars, ticketing, roster).
- **Slow-loading animations that block content**: Animations must never delay access to critical information (event times, ticket prices, venue location). Content-first, animation-second.

---

## SVG & Decorative Elements

### Use of SVGs
**Yes — essential for this sector.** SVGs serve as both functional tools (venue
maps, seating charts, interactive diagrams) and expressive decorative elements
(abstract patterns, brand motifs, animated graphic accents). This sector strongly
benefits from custom SVG work that reinforces brand identity.

### Recommended SVG Types
- **Venue seating maps**: Interactive SVG seating charts with hover states showing section details, availability, and pricing tiers — critical for ticketing integration.
- **Abstract generative patterns**: Geometric or organic patterns used as subtle background textures, section dividers, or hover-reveal overlays — reflecting the creative, artistic nature of the sector.
- **Animated brand marks**: SVG logos and brand elements with draw-on or morph animations for page load sequences.
- **Custom section dividers**: Dramatic angular cuts, wave forms, or theatrical curtain shapes separating content sections — replacing generic horizontal rules.

### Decorative Motifs
Theatrical curtain drapes, spotlight cone shapes, abstract geometric patterns
inspired by stage design, angular slashes and speed lines (for sports/esports),
player silhouettes, musical staff lines, filmstrip patterns, and arena/stadium
geometric outlines. Each sub-sector has its own native visual vocabulary — a
museum site draws from frame shapes and gallery wall proportions, while an
esports site draws from circuit boards, HUD elements, and angular speed geometry.

### What To Avoid
- **Corporate clip-art or generic flat illustrations**: Feel completely alien to entertainment branding — sterile and lifeless.
- **Dense repeating wallpaper patterns**: Compete with photography and video, creating visual chaos rather than drama.
- **Overly complex animated SVGs on every page**: Reserve complex SVG animation for hero sections and feature moments. Performance is non-negotiable.
- **Childish or cartoonish motifs**: Triangles and stars that feel primary-school rather than theatrical or competitive.

---

## Navigation & Header

### Preferred Navigation Pattern
**"Full-screen overlay menu"**
A minimal, clean header with a logo and a custom hamburger icon that opens a
full-screen takeover navigation overlay. The overlay is the event — highly
designed, featuring large typographic menu items, background imagery of current
exhibitions or star players, and smooth entrance/exit animations (curtain wipe,
stagger reveal). This pattern maximizes the immersive quality of the site by
keeping the header minimal and unobtrusive while making navigation a theatrical
experience in itself.

### Header Contents
- Logo position: Left-aligned (custom wordmark or symbol)
- Nav links: On desktop, show 3–5 key links (What's On, Tickets, About, Shop) alongside the hamburger menu for quick access. The full overlay contains the complete site map.
- CTA in header: Yes — "Get Tickets" or "Buy Now" button, accent color, right-aligned, always visible
- Mobile: Full-screen overlay activated by a custom, animated hamburger icon. The overlay uses the dark palette with centered, large serif or bold sans-serif navigation links.

### Scroll Behavior
- **0px (at hero)**: Fully transparent header. Logo and hamburger icon in white (or neon for esports) for contrast against dark hero video/imagery. The header must not compete with the hero.
- **Past hero (100vh+)**: Smooth transition to a semi-transparent dark background (`background: rgba(11,15,26,0.9)`) with a subtle blur (`backdrop-filter: blur(12px)`) over 300ms. The floating, transparent effect preserves the immersive quality.
- The header should remain slim and non-intrusive at all times. Compact height (60–70px) after scroll.

---

## Footer Design

### Structure
Bold, engaging footer on a dark background. This is the encore — not an
afterthought. Maximum 4 columns on desktop: What's On, Explore, Connect, Legal.

### Must-Have Footer Elements
- Massive newsletter signup block — fan loyalty and repeat attendance are the lifeblood of this sector. Use a full-width signup bar with compelling copy ("Be the first to know. Join the inner circle.")
- Social media feed embeds — Instagram and TikTok are critical channels for arts and entertainment brands. Embed a live feed or prominent social links
- Sponsor and partner logo wall — clean, desaturated (grayscale) logos of sponsors, partners, and funders
- Venue address with embedded map link and directions
- Contact information and box office hours
- Accessibility statement and accommodations information
- Links to privacy policy, terms, and cookie consent
- Copyright and organization registration information
- App download links if applicable (team apps, museum audio guides)

---

## Key Pages & Section Checklist

### Must-Have Pages
- [ ] **Homepage**: Full-screen cinematic hero video, featured current/upcoming event spotlight, event calendar grid, merchandise or membership callout, social feed, newsletter signup, and sponsor logos
- [ ] **What's On / Events Calendar**: Filterable and sortable grid of upcoming events, exhibitions, or matches with date, time, venue, thumbnail, and direct ticket links. Support calendar/list view toggle
- [ ] **Individual Event / Exhibition / Match Detail**: Immersive full-width hero image/video, comprehensive event information (date, time, venue, duration, age rating), embedded ticketing widget, cast/roster/artist profiles, gallery of related imagery, and social sharing
- [ ] **Roster / Cast / Artist Profiles**: Individual profile pages with high-quality hero portrait, biography, statistics or credits, photo gallery, social links, and related upcoming appearances
- [ ] **Merchandise Shop**: Brand-consistent online store with high-quality product photography, quick-add functionality, and seamless cart/checkout integration. Must feel native to the main site, never like a bolted-on third-party store
- [ ] **About / Our Story**: Institutional narrative page with mission statement, history timeline, leadership team, venue information, and community impact

### Hero Section Must-Haves
- [ ] Full-screen (100vh) auto-playing muted video loop or dramatic cinematic imagery
- [ ] Bold, oversized headline — event name, exhibition title, or brand tagline
- [ ] Primary CTA above the fold ("Get Tickets", "Watch Now", "Explore Exhibition")
- [ ] Dark gradient overlay for strict text legibility over video/imagery
- [ ] Subtle animated scroll indicator (pulsing chevron or animated "Scroll" text)
- [ ] No autoplay audio — ever

### Trust Signal Placement
- [ ] Attendance figures, membership numbers, or fan community size displayed as animated counters on the homepage
- [ ] Press quotes, critical reviews, and media logos ("As Featured In") near the top of the homepage or event detail pages
- [ ] Award badges and accolades (Awwwards, D&AD, championships won) prominently placed
- [ ] Sponsor and partner logos in a dedicated section — grey-scaled for visual consistency
- [ ] User-generated content and fan testimonials integrated into the social proof section

### CTA Strategy
- **Primary CTA**: "Get Tickets" or "Book Now" — accent color, prominent, above the fold and persistent in the sticky header. This is the money button.
- **Secondary CTA**: "Explore What's On" or "View Exhibition" — outline/ghost button guiding exploration and discovery.
- **Micro CTAs**: "Watch Trailer", "View Seating Chart", "Meet the Cast", "Shop Merch" — text links or small buttons embedded within content sections. Use action-oriented, imperative language that builds excitement.

---

## Sector-Specific Do's and Don'ts

### DO
- ✅ Invest heavily in motion design and micro-interactions — the website must feel alive, not static. Animation is part of the entertainment product.
- ✅ Implement AJAX page loading for seamless, app-like transitions between pages — no full-page refreshes that break immersion.
- ✅ Embed ticketing APIs (Eventbrite, Ticketmaster, or custom) directly into the UI for frictionless purchase — never redirect to an external ticketing page.
- ✅ Use oversized, screen-filling typography as a core structural design element — text IS architecture in this sector.
- ✅ Provide prominently placed, immediately accessible event schedules, match times, and venue locations — these are the most-sought pieces of information.
- ✅ Implement real-time data feeds for sports (live scores, match tickers) and update event calendars dynamically.
- ✅ Optimize all video and imagery aggressively (WebP/AVIF, lazy loading, CDN) — immersive sites are heavy by nature and must perform despite rich media.
- ✅ Design custom cursors, hover states, and interactive details that surprise and delight — the user experience should feel curated and special.

### DON'T
- ❌ Use boring, generic templates for creative or high-energy brands — a cookie-cutter site is an insult to any entertainment brand's identity.
- ❌ Auto-play audio on page load — let the user initiate sound. Muted background video is acceptable; unexpected audio is not.
- ❌ Let animations destroy mobile performance or drain battery — test every animation on mid-range devices and gracefully degrade.
- ❌ Hide venue location, event times, or ticket prices deep within the site architecture — these must be accessible within 1–2 clicks from any page.
- ❌ Use small, compressed thumbnail images for events or exhibitions — this is a visual sector and image size directly reflects perceived quality.
- ❌ Neglect the merchandise shop design — a poorly integrated or generic-looking shop undermines the brand and loses revenue.
- ❌ Create separate mobile "lite" experiences that strip out immersive elements — optimize the full experience for mobile instead.

---

## Reference Websites

The following are the highest-quality websites in this sector to study before
starting any design work. Open and analyze at least 3 of these before making
major design decisions.

| # | URL                            | Why It's Outstanding |
|---|--------------------------------|----------------------|
| 1 | nhm.ac.uk                      | Masterclass in clean, imagery-forward communication for vast museum content — perfect balance of information density and visual elegance with simple, intuitive navigation |
| 2 | lusion.co                      | Award-winning WebGL and real-time 3D particle systems with gamified navigation — demonstrates the upper boundary of what interactive entertainment sites can achieve |
| 3 | teamliquid.com                 | Futuristic esports minimalism with clean geometric lines, monochrome palette with bold accents, and real-time match tickers that keep fans returning |
| 4 | fnatic.com                     | Bold typographic identity with aggressive use of negative space, dynamic video headers, and seamless esports merchandise shop integration |
| 5 | landonorris.com                | High-speed personal athlete branding with kinetic typography, vibrant neon colors, and flawless merchandise integration — a model for individual talent sites |
| 6 | cloud9.gg                      | Soft, innovative gaming aesthetic with curved UI elements and a limited, instantly recognizable color scheme — proves esports sites don't need to be aggressive |
| 7 | g2esports.com                  | Aggressive, dynamic custom typography with high-energy layouts and strong brand personality that translates competitive spirit into digital design |
| 8 | eiger-extreme.mammut.com       | Breathtaking visual storytelling with scroll-triggered narrative, extreme sports imagery, and flawless UI/UX integration — the gold standard for sports narrative microsites |
| 9 | cornrevolution.resn.global     | Award-winning interactive 3D narrative with parallax and physics-based motion effects — demonstrates how entertainment sites can be fully immersive experiences |

> When in doubt about a design decision, ask: "Would this look at home on any of these sites?"

---

## Emerging Trends

The following design trends are currently appearing in best-in-class sites in
this sector. Consider adopting them selectively — they signal currency and
modernity without sacrificing professionalism.

1. **WebGL & 3D Environments**: Creating virtual, navigable 3D gallery spaces or stadium walkthroughs directly in the browser. Museums are building explorable digital twins of exhibitions, and sports organizations are offering 3D seat-selection experiences. This trend requires careful performance optimization but delivers a genuinely differentiated, immersive experience that no static layout can match.

2. **Projection Mapping UX**: Designing web interfaces that mimic real-world lighting and projection mapping, where UI elements appear to "glow", cast realistic shadows, or respond to simulated light sources on the digital background. This creates a tactile, theatrical quality that blurs the line between physical venue design and web design — especially powerful for performing arts and live event sites.

3. **AI-Personalized Event Discovery**: Implementing recommendation engines that surface events, exhibitions, or matches based on user behavior, past attendance, and preferences — moving beyond simple calendar listings to curated, Netflix-style discovery interfaces. This transforms event browsing from a search task into an engaging discovery experience, increasing ticket conversion and repeat visits.

---

## Quick-Reference Cheatsheet

> Copy-paste these values at the start of any new project in this sector.

**Primary Font (Museum/Theatre):** Playfair Display
**Primary Font (Esports/Sports):** Bebas Neue
**Body Font:** Inter
**Primary Color (Museum):** `#1A1A1A` (Ink Black)
**Primary Color (Esports):** `#00E5FF` (Neon Cyan)
**Accent Color (Museum):** `#8C1C13` (Curtain Red)
**Accent Color (Esports):** `#FF2D95` (Electric Magenta)
**Background (Museum):** `#FDFBF7` (Gallery White)
**Background (Esports):** `#0B0F1A` (Deep Void)
**Aesthetic Label:** Immersive Storytelling
**Animation Level:** High / Expressive
**Grid:** Asymmetric / masonry / broken, 1440px max-width, 24px gutter, 8px base unit
**Nav Pattern:** Full-screen overlay menu with transparent floating header
**Hero Approach:** Full-screen muted video loop, bold oversized headline, dark gradient overlay, primary CTA
**Primary CTA:** "Get Tickets"
**Secondary CTA:** "Explore What's On"
**Trust Signals:** Attendance figures, press quotes, award badges, sponsor logos, fan community metrics
**Image Strategy:** WebP/AVIF, lazy-loaded, full-bleed, CDN-optimized, dramatic lighting
**Key Libraries:** GSAP + ScrollTrigger for scroll-driven narrative, Three.js for 3D experiences (selective)
