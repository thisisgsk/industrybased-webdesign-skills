---
name: travel-lifestyle-web-design
description: >
  Use this skill whenever designing or developing a website for a client in the
  Travel, Tourism, or Lifestyle industry. This includes airline websites, luxury
  travel agency sites, boutique hotel pages, vacation rental platforms, resort
  landing pages, eco-tour operator sites, cruise line marketing pages, and any
  layout, color, typography, or animation decision for travel and hospitality
  booking. Trigger for ANY of these: "build a website for my travel agency",
  "design an airline homepage", "create a hotel booking landing page", "build a
  vacation rental website", "design a resort site", "create a boutique hotel
  page", "build a flight booking interface", "design a cruise line website",
  "make a travel destination landing page", "create an eco-tour operator site".
---

# Travel & Lifestyle Web Design Skill

This skill guides the design and development of high-quality websites for clients
in the Travel & Lifestyle sector. Follow every guideline in this document before
making any design, layout, typography, color, animation, or component decision.

When this skill is active, it overrides generic design defaults. Always prefer
the sector-specific guidance here over general best practices when they conflict.

---

## Sector Context

### Who The Client Is
The client operates a travel or lifestyle business — an airline, luxury travel
agency, boutique hotel, resort, vacation rental company, eco-tour operator, or
cruise line. Their product is an experience and a destination; the website must
sell the dream before the logistics. Revenue is driven by bookings, reservations,
fare purchases, and premium upsells.

### Who The End User Is
Visitors are in one of two modes: **dreaming** (browsing destinations, seeking
inspiration, building a wish list) or **booking** (comparing dates, checking
availability, ready to purchase). The dreaming phase demands cinematic visuals
and emotional storytelling. The booking phase demands a frictionless, transparent
engine with clear pricing, dates, and availability. Travel planning is inherently
stressful — comparing prices, coordinating groups, navigating cancellation
policies — so the website must alleviate anxiety through a serene, structured
layout while simultaneously stoking desire through immersive imagery.

### What The Website Must Achieve
- Emotionally transport the user to the destination within the first 3 seconds of landing
- Provide an immediately accessible, sticky booking/search widget that is always one click away
- Deliver transparent pricing and availability without requiring account creation
- Showcase the destination, property, or fleet through high-resolution, cinematic photography and video
- Build trust through social proof (reviews, ratings, press mentions, TripAdvisor badges)
- Deliver a mobile-first booking experience — the majority of travel research begins on phones

---

## Color System

### Primary Palette

**Palette 1 — "Tropical Escape"**
- Background: `#FAFAFA` — Clean warm white, airy and inviting
- Surface: `#F5F0EB` — Soft sand for card backgrounds and alternating sections
- Surface Elevated: `#EDE5DB` — Hover states and raised booking cards
- Border: `#DDD5CA` — Warm taupe for subtle card and section separation
- Text Primary: `#1A1A1A` — Deep black-brown for maximum readability
- Text Secondary: `#6B6258` — Warm clay for captions, metadata, and labels
- Primary: `#2C5234` — Deep Jungle Green for navigation, headers, and structural elements
- Accent: `#E6A15C` — Warm Sand/Sun for CTAs, highlights, and warm accents

**Palette 2 — "Luxury Expedition"**
- Background: `#FFFFFF` — Pure white, crisp and premium
- Surface: `#F7F8FA` — Cool subtle grey for card surfaces
- Surface Elevated: `#EFF1F5` — Light slate for hover and elevated cards
- Border: `#E0E4EB` — Soft steel border for clean separation
- Text Primary: `#0F1923` — Near-black for commanding headings
- Text Secondary: `#5A6478` — Muted slate-blue for secondary information
- Primary: `#1C2841` — Midnight Blue for navigation and structural elements
- Accent: `#87CEEB` — Glacier Ice Blue for CTAs, highlights, and cool accents

**Palette 3 — "Warm Mediterranean"**
- Background: `#FFF9F5` — Sunlit warm white, evokes golden-hour light
- Surface: `#FFF1E8` — Soft peach cream for card backgrounds
- Surface Elevated: `#FFE8D9` — Warm apricot for hover states
- Border: `#F0D5C0` — Light terracotta border
- Text Primary: `#2A1F17` — Deep warm brown for grounded readability
- Text Secondary: `#7D6B5D` — Warm umber for captions and metadata
- Primary: `#8B4513` — Saddle Brown for navigation and earthy structural presence
- Accent: `#1E6B8A` — Deep Ocean Blue for CTAs, contrast accents, and trust signals

### Color Usage Rules
- Mirror the destination's environment in your color choices — warm terracotta and ocean blues for beach resorts; crisp whites, slate greys, and deep blues for winter expeditions or corporate airlines.
- The booking widget must always use the Accent color for the primary "Search" or "Book Now" button. It must be the most visually prominent interactive element on the page.
- Background colors must never compete with destination photography — they exist as neutral canvases to frame the imagery.
- Never use more than one accent color per section. The accent draws the eye to the CTA or the featured destination.
- Dark overlays on hero images (`rgba(0, 0, 0, 0.25)–rgba(0, 0, 0, 0.45)`) are mandatory to ensure white text remains legible over photography.
- Use the Primary color for navigation, headings, and structural anchoring. Reserve the Accent exclusively for interactive elements and highlights.

### Colors To Avoid
- **Aggressive neon orange** (`#FF6600`): Reads as a budget aggregator or discount airline. Undermines luxury and aspiration.
- **Clinical blue-white** (`#F0F8FF`): Sterile and hospital-like. Kills the warmth and escapism the user is seeking.
- **Bright cherry red** (`#FF0000`): Signals urgency and danger — the opposite of relaxation. Exception only for carefully placed sale/deal badges.
- **Muddy olive** (`#808000`): Reads as stale, military surplus, and unappetizing. Even nature-oriented brands require rich, vibrant greens.

### Emotional Logic
Deep blues and greens are scientifically associated with serenity, safety, and
open space — the three emotional foundations of travel aspiration. Golden and
sand accents evoke warmth, sunlight, and luxury. Together, these palettes create
a psychological bridge: the user feels calm, reassured, and simultaneously
excited about escape. The color system must feel like looking out an airplane
window at sunrise — vast, serene, and full of possibility.

---

## Typography System

### Recommended Font Pairings

**Pairing 1 — "Editorial Luxury" (Resorts, Villas, Boutique Hotels)**
- Heading Font: Playfair Display — Google Fonts
- Body Font: Lato — Google Fonts
- Accent / Label Font: Cormorant Garamond (Italic) — Google Fonts

**Pairing 2 — "Clean & Functional" (Airlines, Booking Platforms)**
- Heading Font: Inter — Google Fonts
- Body Font: Inter — Google Fonts
- Accent / Label Font: Outfit — Google Fonts

**Pairing 3 — "Sophisticated Explorer" (Design Hotels, Curated Travel)**
- Heading Font: DM Serif Display — Google Fonts
- Body Font: DM Sans — Google Fonts
- Accent / Label Font: Josefin Sans — Google Fonts

### Type Scale

| Element        | Size (rem) | Weight | Line Height | Letter Spacing |
|----------------|------------|--------|-------------|----------------|
| H1 Hero        | 3.5–5.0    | 700    | 1.05        | -0.02em        |
| H2 Section     | 2.25–3.0   | 700    | 1.1         | -0.01em        |
| H3 Subheading  | 1.5–1.75   | 600    | 1.2         | 0              |
| Body           | 1.0–1.125  | 400    | 1.7         | 0              |
| Caption/Label  | 0.75–0.875 | 500    | 1.4         | 0.08em         |
| CTA Button     | 0.875–1.0  | 600    | 1.0         | 0.05em         |
| Price / Fare   | 1.125–1.5  | 700    | 1.0         | 0              |
| Date Selector  | 0.875–1.0  | 500    | 1.2         | 0              |

### Typography Rules
- Use elegant, high-contrast serif fonts for destination headlines and property names to evoke a premium editorial feel. Switch to highly legible sans-serifs for dates, pricing, fare matrices, and booking forms.
- Uppercase with generous letter-spacing (`0.08em–0.12em`) is effective for category labels (DESTINATIONS, EXPERIENCES, SUITES) and navigation items.
- Prices and fares must use `font-variant-numeric: tabular-nums` to ensure proper column alignment in fare comparison tables and availability grids.
- Body text line-height must be `1.7` for comfortable reading of destination descriptions and editorial travel content.
- Maximum line width for body text: `65ch` to maintain elegant reading cadence for longer destination narratives.
- Booking widget labels must be a minimum of `14px` (`0.875rem`) for legibility across all devices.

### Fonts To Avoid
- **System default sans-serif** without explicit font loading: Signals a generic template and undermines the aspirational quality travel brands require.
- **Comic Sans, Papyrus, or novelty fonts**: Destroy all credibility and premium positioning instantly.
- **Overly technical monospace fonts** (e.g., Fira Code): Feel developer-centric and analytical — the opposite of escapism and luxury.
- **Thin/hairline weights below 300**: Illegible over photographic backgrounds, especially on mobile screens with varying outdoor brightness.

---

## Layout & Spatial System

### Grid
- Base grid: 12-column
- Max content width: 1280px
- Wide breakout sections: 100vw (full-bleed for hero images, destination galleries, and panoramic photo sections)
- Column gutter: 24px
- Base spacing unit: 8px — all margins, padding, and gaps must be multiples of 8

### Content Density
**Sparse in inspiration sections, highly structured in booking sections.** The
homepage and destination gallery pages are visually driven and must breathe with
vast photography and generous whitespace. However, the booking engine, fare
comparison tables, and availability calendars require moderate-to-high density
with precise alignment and clear data hierarchy. The transition between these two
modes — dreaming and booking — must be seamless and never jarring.

### Hero Section Approach
A massive, full-screen, high-definition video loop or photograph of the
destination. This is non-negotiable. The hero must fill the viewport edge-to-edge,
with a subtle dark CSS gradient at the bottom (`linear-gradient(transparent 40%,
rgba(0,0,0,0.5))`) to ensure text legibility. Crucially, the booking/search
widget must float directly over or immediately below the hero image — a search
bar for flights (Origin → Destination → Dates → Passengers → Search) or a
booking bar for hotels (Check-in → Check-out → Guests → Search). It must be
immediately actionable without scrolling.

### Section Rhythm
Alternate between:
1. Full-bleed immersive imagery sections (hero video/photo, destination panoramas)
2. Structured booking/search panels (fare tables, availability calendars, search widgets)
3. Bento/masonry destination or room galleries (curated visual discovery grids)
4. Split-screen editorial sections (half image, half narrative — for "Local Experiences", "About the Property")
5. Social proof strips (TripAdvisor badges, press logos, guest review carousels)
6. Practical information blocks (location map, transport info, cancellation policy — compact and scannable)

This rhythm mirrors the traveler's mental journey: dream → explore → compare → decide → book.

### Whitespace Philosophy
Whitespace in travel design signifies openness, freedom, and space — the very
things a traveler is seeking. Generous vertical padding between sections
(100–140px) allows each destination photograph to breathe and command attention.
In inspiration sections, whitespace is the emotional amplifier. In booking
sections, whitespace is used more sparingly but still ensures each data point
(date, price, availability status) is clearly separated and scannable. The rule:
inspiration sections must feel like an open horizon; booking sections must feel
like a well-organized, professional itinerary.

### Responsive Breakpoints
- Mobile: 375px (min target — majority of travel research starts on mobile)
- Tablet: 768px
- Desktop: 1024px
- Wide: 1440px

---

## Visual Aesthetic Direction

### Primary Aesthetic
**"Cinematic Escapism"**
The visual identity transports the user to another place before a single word is
read. Full-screen, cinematically graded photography and video dominate the
layout, supported by clean typography and vast breathing room. The site should
feel like a cinema-quality travel documentary — sweeping, immersive, and
aspirational. Every pixel must make the user feel as though they are already
halfway there.

### Alternative Aesthetic Options
- **"Quiet Luxury"**: Restrained, editorial, and intensely premium. Vast white space, subtle serif typography, muted palettes, minimal text. Best for ultra-luxury resorts, boutique hotels, and private villas. Reference: Aman Resorts, Design Hotels.
- **"Vibrant Adventure"**: Bold, high-energy, and dynamic. Saturated colors, active lifestyle photography, strong typographic presence, energetic animations. Best for eco-tours, adventure travel operators, extreme sports destinations, and backpacking platforms. Reference: GladexTours, Intrepid Travel.

### Aesthetic Anti-Patterns
The following aesthetics are NOT appropriate for this sector:
- **Cluttered 2000s aggregator style**: Dense text blocks, flashing banner ads, aggressive pop-ups, and tiny unreadable calendars. This is the cardinal sin of travel web design — it signals a low-trust, budget experience.
- **Generic corporate SaaS layout**: Grid-heavy, data-dense layouts with tech-startup card styles. Travel sites must feel sensory and aspirational, not analytical.
- **Over-gamified discount UI**: Spinning wheels, countdown timers, "DEAL ENDING IN 3:00!" banners, and excessive urgency tactics. This reads as desperate and erodes the premium positioning that drives higher booking values.

---

## Imagery & Iconography

### Photography Style
- **Subject matter**: Sweeping wide-angle drone shots of landscapes and destinations; high-end architectural photography of rooms, suites, and lobbies; authentic lifestyle shots of people enjoying the location (not posed stock); detail shots of luxury amenities (linens, infinity pools, cocktails at sunset, cockpit views).
- **Treatment**: Full-bleed, edge-to-edge. Vibrant, naturally color-graded with warm white balance. Landscapes should feel expansive and cinematic. Interior shots should feel aspirational with visible natural light, texture, and warmth. Use subtle dark CSS gradients at the bottom of images (`linear-gradient(transparent 50%, rgba(0,0,0,0.4))`) to ensure white text overlay remains legible.
- **Composition**: Full-viewport heroes, 16:9 or 21:9 cinematic ratio for destination features, square crops for room/amenity grids, vertical 4:5 for mobile-first destination cards.
- **Stock vs. custom**: Custom photography is strongly preferred — it is the single highest-ROI investment for any travel brand. Authentic property and destination photography converts at dramatically higher rates than stock. If custom is unavailable, use `generate_image` to create destination-appropriate visuals. Never use identifiable generic stock of beaches or mountains.
- **What to avoid**: Low-resolution or smartphone-quality photos; cold/blue color grading on warm destinations; empty, lifeless shots of rooms without any styling or human element; aerial shots that are so high the destination feels abstract and unrecognizable.

### Illustration (if applicable)
- **Style**: Minimalist, sophisticated line illustrations — custom map illustrations, journey route diagrams, and isometric travel infographics.
- **When to use**: Custom map illustrations for "How to Get Here", journey route visualizations for multi-stop itineraries, and simplified floor plans for suite/room layouts.
- **When to avoid**: Hero sections, destination galleries, or any context where photographic realism is the primary trust and aspiration driver. Illustrations in these contexts feel juvenile and undermine the immersive quality.

### Icon Style
- **Type**: Custom minimalist line icons, consistent stroke weight
- **Stroke weight**: 1.5px
- **Recommended libraries**: Lucide Icons, Phosphor Icons, or custom SVG icon sets matching the brand's personality
- **Size standards**: 24px UI/inline icons, 48px amenity feature icons (Wi-Fi, pool, spa, parking, gym, AC, minibar, ocean view), 80px section accent icons
- **Amenity icons**: Must be custom, minimalist line drawings representing room features (Wi-Fi, pool, square footage, bed configuration, view type) or travel perks (lounge access, priority boarding, baggage allowance). Grid-based presentation for easy scanning.

---

## Animation & Interaction System

### Animation Philosophy
Animation in travel sites creates a sense of exploration and discovery — each
scroll should feel like turning a page in a beautifully photographed travel
journal. Motion must evoke the relaxed, luxurious pace of a vacation, not the
urgency of a tech product. The easing must feel organic and unhurried.

### Animation Intensity Level
**Medium** — Smooth, noticeable, and atmospheric, but never delaying access to
the booking widget, search results, or pricing. Every animation must feel
relaxed and luxurious. The site should feel alive and explorative, like slowly
walking through a resort lobby, not rushed.

### Recommended Animation Types

| Element              | Animation Type                    | Trigger      | Duration | Easing                          |
|---------------------|-----------------------------------|--------------|----------|---------------------------------|
| Hero heading        | Fade up + subtle scale            | Page load    | 800ms    | cubic-bezier(0.16, 1, 0.3, 1)  |
| Hero image/video    | Slow Ken Burns zoom-in            | Page load    | 15000ms  | linear                         |
| Booking widget      | Fade in (delayed 500ms)           | Page load    | 600ms    | ease-out                       |
| Destination cards   | Stagger reveal from bottom        | Scroll enter | 400ms    | ease-out                       |
| Gallery images      | Image reveal (clip-path wipe)     | Scroll enter | 600ms    | cubic-bezier(0.65, 0, 0.35, 1) |
| CTA buttons         | Scale 1.04 + subtle shadow lift   | Hover        | 200ms    | ease-out                       |
| Navigation links    | Underline draw from left          | Hover        | 250ms    | ease-in-out                    |
| Cards               | Lift shadow + slight scale 1.02   | Hover        | 250ms    | ease-out                       |
| Section backgrounds | Subtle parallax (desktop only)    | Scroll       | Cont.    | linear                         |
| Page transitions    | Crossfade                         | Route change | 400ms    | ease-in-out                    |
| Map markers         | Bounce-in on load                 | Page load    | 500ms    | ease-out                       |
| Price reveal        | Count-up animation                | Scroll enter | 800ms    | ease-out                       |

### Recommended Libraries & Techniques
- **CSS-only**: Hover states, underline draws, opacity transitions, Ken Burns effect via `@keyframes`, subtle card transforms, clip-path image reveals.
- **GSAP**: Parallax scrolling on background destination images, timeline-based hero reveals, horizontal scroll sections for room tours or itineraries, scroll-triggered stagger animations for gallery grids.
- **Framer Motion** (React/Next.js): Component mount/unmount animations, smooth page transitions, layout animations for search result filtering and sorting.
- **Lottie**: Animated loading states for search results (airplane flying, compass spinning), subtle icon animations (map pin drop, calendar flip), booking confirmation celebrations.
- **Intersection Observer**: All scroll-triggered reveals. Never use scroll event listeners directly.

### Animation Anti-Patterns
- **Autoplay video with audio**: The most hated pattern on the web. Background video must always be muted. Audio must be user-initiated only.
- **Scroll hijacking that locks the user**: Never prevent free scrolling. No "one section at a time" full-page scroll locks that delay access to the booking widget or search results.
- **Heavy parallax on mobile**: Disable all parallax effects below the 768px breakpoint. They cause scroll jank and battery drain on mobile devices during travel research.
- **Animations that delay booking access**: If an animation prevents a user from interacting with the booking/search widget within 3 seconds of page load, remove it. The booking engine must never be gated behind an intro sequence.

---

## SVG & Decorative Elements

### Use of SVGs
**High utility for amenities and navigation, limited for decoration.** SVGs in
travel are primarily functional — amenity icons, map markers, transport mode
icons, and rating stars. Decorative SVGs should be subtle and atmospheric.

### Recommended SVG Types
- **Amenity icon sets**: Custom line-drawn icons for room/property features (Wi-Fi, pool, spa, gym, parking, pet-friendly, ocean view, balcony, air conditioning, minibar). Display in consistent grids for easy scanning.
- **Transport mode icons**: Airplane, car, train, boat — used in journey routing and "How to Get Here" sections.
- **Section dividers (organic wave shapes)**: Soft, flowing wave or mountain-silhouette dividers between major sections to create visual transitions that echo the landscape.
- **Map pin markers**: Custom branded map pins for interactive location maps and destination exploration.

### Decorative Motifs
- Horizon line and wave shapes (ocean, beach, coastal themes)
- Mountain silhouettes and ridgelines (ski resorts, alpine destinations)
- Palm leaf and tropical foliage outlines (tropical resorts, island getaways)
- Compass rose and cartographic elements (adventure travel, exploration brands)
- Sun/sunset radial patterns (warm-weather destinations, lifestyle brands)
- Aviation elements: simplified wing shapes, route arcs (airlines)

### What To Avoid
- **Geometric tech patterns** (circuit boards, hex grids, dot matrices): Feel like SaaS or fintech, not travel and escape. Creates a clinical atmosphere that kills aspiration.
- **Heavy ornamental borders/frames**: Feel dated and clip-art-like. Borders should be minimal or invisible — let the photography define the visual boundaries.
- **3D rendered abstract shapes**: Floating spheres, blob meshes, and glassmorphism orbs feel like tech startup marketing, not destination-driven travel design.

---

## Navigation & Header

### Preferred Navigation Pattern
**"Sticky transparent-to-solid header with persistent booking bar"**
A fixed-position header that starts transparent over the hero image/video and
transitions to a solid or semi-transparent background on scroll. The critical
differentiator for travel: the booking/search widget must be either embedded in
the header itself or pinned as a sticky element at the top or bottom of the
viewport. As the user scrolls through destination photography, the ability to
search or book must remain constantly accessible. A traveler's decision to book
can happen at any moment of inspiration — the CTA must never be more than zero
scrolls away.

### Header Contents
- Logo position: Left-aligned (airlines, booking platforms) or Centered (luxury resorts, boutique hotels)
- Nav links: 5–7 maximum (Destinations, Rooms/Suites, Experiences, Gallery, About, Contact)
- CTA in header: Yes — right-aligned, accent color. Text: "Book Now", "Search Flights", or "Check Availability"
- Mobile: Hamburger menu with full-screen overlay. Mobile view must prioritize: **Search/Book**, **Destinations**, **Contact**
- Booking widget: Embedded inline (desktop) or expandable sticky bar (mobile)

### Scroll Behavior
- **0–80px**: Fully transparent background, logo and nav in white text over hero imagery. Booking widget overlays the hero.
- **80px+**: Background transitions to `rgba(255, 255, 255, 0.95)` (light) or `rgba(15, 25, 35, 0.92)` (dark) with `backdrop-filter: blur(10px)` and a subtle `1px` bottom border. Booking widget remains pinned within or directly below the header.
- Logo may shift from a full wordmark to a compact icon on scroll for space efficiency
- CTA button color remains unchanged and always visible
- On mobile, the booking widget collapses to a single "Search" or "Book" button that expands on tap

---

## Footer Design

### Structure
A comprehensive, organized footer that serves as a travel hub — providing
navigation, legal assurances, and trust signals that close the confidence loop
for potential bookers.

### Must-Have Footer Elements
- **Interactive map**: Embedded map showing property location(s), nearby airports, or destination overview
- **Quick booking/search link**: Repeated CTA for searching or booking — one final opportunity to convert
- **Cancellation and refund policies**: Clear, prominent links to policies. Travel anxiety peaks at the booking moment — visible policy links reduce abandonment.
- **Local area guides**: Links to curated guides about the destination — restaurants, activities, transport. Valuable for SEO and user confidence.
- **Newsletter signup**: Simple inline email field for travel deals, seasonal offers, and destination inspiration
- **Trust badges**: TripAdvisor ratings, Booking.com scores, airline safety ratings, secure payment icons (SSL, PCI-DSS compliance), and industry certifications
- **Social media links**: Instagram first (critical for travel), then Facebook, YouTube, Pinterest
- **Contact information**: Phone (with `tel:` protocol), email, and physical address where applicable
- **Language/currency selector**: Travel is international — provide locale switching in the footer (and ideally the header)

---

## Key Pages & Section Checklist

### Must-Have Pages
- [ ] **Homepage**: Full-screen cinematic hero with embedded booking/search widget. Featured destinations or rooms in a curated visual grid. Social proof strip. Newsletter signup.
- [ ] **Destination / Room Galleries**: High-resolution photo grid (masonry or bento layout) for each destination or room type. Each gallery item must include pricing, key amenities (as SVG icons), and a "Book Now" CTA.
- [ ] **Local Experience Guides**: Editorially written guides to the destination's restaurants, activities, cultural highlights, and transport. Highly valuable for SEO — these pages capture search intent from travelers researching destinations.
- [ ] **Availability Calendar / Booking Page**: Interactive calendar with clear date selection (large touch targets on mobile), transparent pricing, guest/room selector, and a streamlined multi-step or single-page checkout flow. No account creation required to view pricing.
- [ ] **About / Our Story**: Brand narrative, property history, team, and unique value proposition. Supported by atmospheric photography and editorial-quality writing.
- [ ] **Contact / Getting Here**: Interactive map, airport transfer information, driving directions, public transport options, and a contact form for special requests.

### Hero Section Must-Haves
- [ ] Full-screen, high-definition video loop (muted, auto-looped) or cinematic photograph of the destination
- [ ] Booking/search widget directly overlaying or immediately below the hero — actionable without scrolling
- [ ] Clear, concise headline (under 8 words) that names the destination or promise: "Discover Paradise", "Your Journey Begins Here"
- [ ] Subtle dark gradient overlay on the image (`linear-gradient(transparent 40%, rgba(0,0,0,0.5))`) to ensure text legibility
- [ ] Primary CTA above the fold integrated into the booking widget: "Search", "Book Now", or "Check Availability"

### Trust Signal Placement
- [ ] TripAdvisor, Booking.com, or Google Reviews rating badges near the top of the homepage or in a dedicated strip below the hero
- [ ] Guest review quotes with names, photos, and star ratings placed before the booking/pricing section
- [ ] Press mentions and awards (Condé Nast Traveler, Travel + Leisure, Skytrax) in a logo strip
- [ ] Secure payment and cancellation policy badges visible on the booking/checkout page
- [ ] Instagram feed integration or curated user-generated content gallery showing authentic guest experiences

### CTA Strategy
- **Primary CTA**: "Book Now" or "Search Flights" — accent color, prominently placed in the booking widget overlay on the hero, sticky in the navigation header, and repeated in a final full-width section before the footer
- **Secondary CTA**: "Explore Destinations" or "View Rooms" — ghost/outline button, paired alongside the primary CTA to serve users still in the dreaming/discovery phase
- **Micro CTAs**: "View Local Guide", "See Amenities", "Read Reviews", "View Gallery" — text links or subtle buttons within relevant sections to guide exploration and deepen engagement

---

## Sector-Specific Do's and Don'ts

### DO
- ✅ Prioritize the mobile booking experience above all else — massive amounts of travel research and booking happen on phones, often in transit
- ✅ Use high-resolution, optimized imagery — compress aggressively (WebP format, lazy loading) so the site remains fast despite large hero assets
- ✅ Make pricing and availability instantly clear without requiring the user to create an account or complete multiple form steps
- ✅ Group amenities using clear, recognizable SVG icons in consistent grids for easy scanning (Wi-Fi, pool, gym, parking, etc.)
- ✅ Implement large, touch-friendly date pickers and calendars — tiny unreadable calendars are a conversion killer on mobile
- ✅ Include cancellation and refund policy links prominently on every booking-related page to reduce abandonment anxiety
- ✅ Use a sticky booking/search widget that remains accessible as the user scrolls through inspiration content
- ✅ Provide a language and currency selector for international travelers

### DON'T
- ❌ Auto-play audio on background video — this is universally despised and results in immediate bounces, especially on mobile in public settings
- ❌ Clutter the booking flow with aggressive upsells, cross-sells, or insurance add-ons that confuse the primary purchase path
- ❌ Use tiny, unreadable calendars for date selection — touch targets must be large and forgiving on mobile devices
- ❌ Rely on generic stock photos of tropical beaches or mountain ranges that do not represent the actual property or destination
- ❌ Require account creation before showing prices or availability — this is a trust-destroying gate that dramatically increases bounce rate
- ❌ Build flashing banner ads, spinning countdown timers, or "DEAL ENDING SOON" urgency tactics into the core layout — these signal a low-trust aggregator experience
- ❌ Neglect the loading performance of hero video/images — if the hero takes more than 2 seconds to render, the user is already forming a negative impression

---

## Reference Websites

The following are the highest-quality websites in this sector to study before
starting any design work. Open and analyze at least 3 of these before making
major design decisions.

| # | URL                  | Why It's Outstanding |
|---|----------------------|----------------------|
| 1 | aman.com             | The pinnacle of ultra-luxury hospitality — cinematic slow-moving video heroes, vast elegant white space, sticky booking bar, and restrained editorial typography that defines quiet luxury |
| 2 | cathaypacific.com    | Award-winning airline UX — seamless flight search widget, premium calming color palette, high-utility navigation, and excellent mobile responsive booking flow |
| 3 | airbnb.com           | The gold standard of search-based travel UX — iconic simplified search bar, map-based browsing integration, high-quality user-generated image grids, and trust-building review infrastructure |
| 4 | qatarairways.com     | Top-tier digital airline booking — strong burgundy/grey branding, easy-to-read fare matrices, and excellent mobile responsiveness across complex booking flows |
| 5 | singaporeair.com     | World-class service projected digitally — elegant gold and navy palette, highly structured booking flow, and premium lifestyle imagery that sells the in-flight experience |
| 6 | designhotels.com     | Curated, architectural approach to travel — magazine-style grid layouts, exceptional interior design photography, and sophisticated typography pairings that elevate the browsing experience |
| 7 | condor.com           | Bold, distinctive airline rebranding — striking striped visual motifs, playful yet highly functional UI, and excellent use of brand colors that differentiate in a sea of generic airline sites |

> When in doubt about a design decision, ask: "Would this look at home on any of these sites?"

---

## Emerging Trends

The following design trends are currently appearing in best-in-class sites in
this sector. Consider adopting them selectively — they signal currency and
modernity without sacrificing professionalism.

1. **Immersive Horizontal Scrolling**: Utilizing horizontal scroll sections for room tours, property walkthroughs, or multi-stop itineraries, creating a dynamic, app-like narrative flow. The user swipes or drags through a curated visual journey — each "page" reveals a new space or destination stop. Implement with GSAP ScrollTrigger pinning and horizontal translation. Use sparingly and always provide a skip/exit mechanism.

2. **Dynamic Homepage Personalization**: Websites that adapt their hero imagery, color palette accents, or featured destinations based on the time of day, the user's geographic location, or the current season. A resort website might show sunrise beach shots in the morning, poolside scenes at midday, and candlelit dining at night. Implement via JavaScript `Date` objects and conditional asset loading — lightweight and high-impact.

3. **Cinematic Scroll-Driven Storytelling**: Deep, narrative scroll experiences that take the user on a visual journey through the destination — each scroll increment reveals a new layer, photo, or text block, mimicking the pages of a luxury travel magazine. The user doesn't just view a gallery; they experience a curated editorial story. Implement with GSAP ScrollTrigger, Intersection Observer for progressive reveals, and WebGL for advanced environmental integration on premium builds.

---

## Quick-Reference Cheatsheet

> Copy-paste these values at the start of any new project in this sector.

**Primary Font:** Playfair Display (luxury) / Inter (airline/booking)
**Body Font:** Lato (luxury) / Inter (airline/booking)
**Accent Font:** Cormorant Garamond Italic (luxury) / Outfit (airline/booking)
**Primary Color:** `#2C5234` (Tropical) / `#1C2841` (Expedition)
**Accent Color:** `#E6A15C` (Warm Sand) / `#87CEEB` (Glacier Ice)
**Background:** `#FAFAFA` (Tropical) / `#FFFFFF` (Expedition)
**Surface:** `#F5F0EB` (Tropical) / `#F7F8FA` (Expedition)
**Aesthetic Label:** Cinematic Escapism (default) / Quiet Luxury (ultra-premium) / Vibrant Adventure (eco-tours)
**Animation Level:** Medium — smooth and luxurious, never delaying booking access
**Grid:** 12-col, 1280px max-width, 24px gutter, 8px base unit
**Nav Pattern:** Sticky transparent-to-solid with blur + persistent booking widget
**Hero Approach:** Full-screen video/photo + booking widget overlay + dark gradient for text legibility
**Primary CTA:** "Book Now" or "Search Flights"
**Secondary CTA:** "Explore Destinations" or "View Rooms"
**Trust Signals:** TripAdvisor ratings, press logos (Condé Nast, Travel + Leisure), guest reviews, secure payment badges
**Booking Widget:** Always sticky — pinned to header, hero overlay, or bottom bar on mobile
**Image Format:** WebP, lazy-loaded, full-bleed heroes, dark gradient overlays for text legibility
**Mobile Priority:** Search/Book, Destinations, Contact — in that order
**Performance Target:** FCP < 1.5s, all Core Web Vitals green, hero video < 5MB compressed
