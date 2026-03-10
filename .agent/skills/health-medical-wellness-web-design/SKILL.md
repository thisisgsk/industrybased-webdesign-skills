---
name: designing-health-medical-wellness-websites
description: >
  Use this skill whenever designing or developing a website for a client in the
  Health, Medical, or Wellness industry. This includes hospital sites, clinic
  landing pages, telehealth platforms, mental health practice sites, doctor
  profile pages, patient portals, appointment booking interfaces, wellness brand
  sites, and any layout, color, typography, or animation decision for healthcare.
  Trigger for ANY of these: "build a website for my clinic", "design a hospital
  homepage", "create a telehealth landing page", "build a dentist website",
  "design a mental health practice site", "create a wellness brand page",
  "build a doctor portfolio", "design a patient booking interface",
  "make a medical practice website", "create a healthcare startup site".
---

# Health, Medical & Wellness Web Design Skill

This skill guides the design and development of high-quality websites for clients
in the Health, Medical & Wellness sector. Follow every guideline in this document
before making any design, layout, typography, color, animation, or component
decision.

When this skill is active, it overrides generic design defaults. Always prefer
the sector-specific guidance here over general best practices when they conflict.

---

## Sector Context

### Who The Client Is
The client operates a healthcare practice, hospital system, telehealth platform,
mental health service, wellness clinic, or medical startup. They range from solo
practitioners to multi-campus hospital networks. Their primary business goal is
patient acquisition and retention through digital trust and frictionless access.

### Who The End User Is
Patients and their families — frequently in states of anxiety, distress, or
urgency. They scan for doctor credentials, hospital affiliations, insurance
acceptance, and easy booking. They need immediate reassurance and proof of
competence. A chaotic, slow, or outdated design triggers deep psychological
anxiety, implying a corresponding lack of modern medical standards.

### What The Website Must Achieve
- Establish clinical authority and institutional trust within seconds
- Provide frictionless appointment booking with minimal clicks
- Communicate empathy, warmth, and human connection through visual design
- Meet WCAG 2.1 AA accessibility standards without exception
- Enable rapid access to critical information (locations, phone numbers, emergency info)
- Rank for condition/treatment long-tail SEO keywords

---

## Color System

### Primary Palette

**Palette 1 — "Clinical Trust"**
- Primary: `#137DC5` — True Blue for institutional authority and medical reliability
- Secondary: `#A8D5E3` — Soft Teal for calming accents and secondary elements
- Accent: `#1A9E75` — Reassuring Green for CTAs and success states
- Background: `#FFFFFF` — Pure clinical white
- Surface: `#F4F8FB` — Ice Blue for alternating sections and card backgrounds
- Text Primary: `#1B2A3D` — Deep Navy for maximum readability
- Text Secondary: `#5A7184` — Muted Slate for captions and secondary copy

**Palette 2 — "Holistic Wellness"**
- Primary: `#2C5234` — Forest Green for natural authority and healing
- Secondary: `#C99383` — Healing Clay for warm accents and humanizing touches
- Accent: `#6B8F5E` — Sage Green for CTAs and interactive elements
- Background: `#F7E8D3` — Warm Cream for an organic, non-clinical feel
- Surface: `#FDF5EC` — Light Parchment for card surfaces
- Text Primary: `#2D2A26` — Warm Charcoal for headings and body
- Text Secondary: `#6B6460` — Warm Gray for secondary content

**Palette 3 — "Modern Medical"**
- Primary: `#0B6E99` — Deep Cerulean for contemporary clinical authority
- Secondary: `#B4D9E8` — Powder Blue for soft backgrounds and highlights
- Accent: `#E8913A` — Amber for warm, approachable CTAs
- Background: `#FAFCFD` — Near-white with a cool tint
- Surface: `#EFF5F8` — Cool Gray for section breaks
- Text Primary: `#1A2B3C` — Dark Ink for strong readability
- Text Secondary: `#6C7D8E` — Steel Gray for metadata and captions

### Color Usage Rules
- Never use more than 2 palette colors in a single section. Restraint signals professionalism.
- Reserve accent colors exclusively for CTAs, success indicators, and interactive focus states.
- Backgrounds must remain in the white-to-light-cream range. Dark backgrounds are not appropriate for healthcare.
- Emergency alert banners are the ONLY context where red (`#D32F2F`) is permitted.
- Maintain a minimum contrast ratio of 4.5:1 for all text against its background at all times.

### Colors To Avoid
- **Red as brand or accent color**: Psychologically triggers alarm, bleeding, and danger in a medical context. Permitted only for emergency alert banners.
- **Dark / moody palettes** (deep blacks, charcoals): Strip away the feeling of clinical hygiene and cleanliness that patients expect.
- **Neon / saturated electric colors**: Feel jarring, unprofessional, and anxiety-inducing for users already in distress.
- **Pure gray monotones**: Convey coldness and institutional indifference — the opposite of empathy.

### Emotional Logic
Green has been empirically shown to improve the perception of pain and reduce
anxiety in clinical environments. Blue is universally associated with hygiene,
reliability, and institutional trust. Warm creams and clays add a human touch
that prevents the palette from feeling sterile and impersonal. The overall palette
must feel like a clean, well-lit, modern clinic — safe, warm, and competent.

---

## Typography System

### Recommended Font Pairings

**Pairing 1 — "Authoritative & Approachable"**
- Heading Font: Lora — Google Fonts
- Body Font: Open Sans — Google Fonts

**Pairing 2 — "Clean Clinical"**
- Heading Font: Proxima Nova — Adobe Fonts
- Body Font: DM Sans — Google Fonts

**Pairing 3 — "Modern Humanist"**
- Heading Font: Merriweather — Google Fonts
- Body Font: Inter — Google Fonts

### Type Scale

| Element         | Size (rem) | Weight | Line Height | Letter Spacing |
|----------------|------------|--------|-------------|----------------|
| H1 Hero        | 2.75–3.5   | 700    | 1.15        | -0.02em        |
| H2 Section     | 2.0–2.5    | 700    | 1.2         | -0.015em       |
| H3 Subheading  | 1.5        | 600    | 1.3         | -0.01em        |
| Body           | 1.0–1.125  | 400    | 1.7         | 0              |
| Caption/Label  | 0.875      | 500    | 1.5         | 0.02em         |
| CTA Button     | 1.0        | 600    | 1.0         | 0.01em         |

### Typography Rules
- Body text must never fall below `16px` (`1rem`) to accommodate visually impaired and elderly users.
- Line-height for body text must be generous: `1.6` minimum, `1.7–1.8` preferred for maximum legibility.
- Maximum line width for body text: `70ch` to maintain comfortable reading for longer medical content.
- Use sentence case for all headings — title case feels overly corporate; all-caps feels aggressive.
- Medical terminology in body text should be set in the same font but may use bold or a contrasting color to highlight key terms, always paired with a plain-language explanation.

### Fonts To Avoid
- **Display / decorative fonts** (e.g., Lobster, Pacifico): Undermine clinical seriousness.
- **Condensed or compressed fonts**: Reduce legibility for elderly and visually impaired users.
- **Thin / ultralight weights** below 300: Fail accessibility on lighter backgrounds.
- **Monospaced fonts** for body text: Feel cold, clinical in the wrong way, and computer-generated.

---

## Layout & Spatial System

### Grid
- Base grid: 12-column symmetrical grid
- Max content width: 1200px
- Column gutter: 24px
- Base spacing unit: 8px — all margins, padding, and gaps must be multiples of 8

### Content Density
**Sparse to Moderate.** Abundant macro white space is essential to prevent
cognitive overload for users in distress. Each section should communicate one
clear idea. Information density increases gradually as users navigate deeper into
the site (e.g., condition libraries, doctor profiles), but the homepage and
landing pages must remain spacious and calming.

### Hero Section Approach
Keep the hero profoundly simple: A compassionate, clear headline (under 10 words),
a reassuring lifestyle image featuring a healthy patient or caring doctor, and a
highly visible, high-contrast "Book Appointment" or "Find a Doctor" CTA. Split
layout works best — image on one side, headline + CTA on the other. Avoid video
backgrounds, complex animations, or dense content in the hero. The hero must
answer: "You're in safe hands. Here's how to get started."

### Section Rhythm
Alternate between:
1. Full-width informational sections with generous padding (services, about)
2. Card-based grids (doctor profiles, departments, conditions)
3. Single testimonial or patient story spotlights
4. CTA break sections with calming background color shifts

Maintain consistent vertical padding of 80–100px between major sections on desktop.

### Whitespace Philosophy
Whitespace is a trust signal in healthcare design. It creates a "clean, sterile
but warm" environment. Medical terminology and complex information must be
separated into digestible chunks with generous breathing room. Dense walls of
text trigger anxiety in patients already under stress. Use whitespace to isolate
key messages — each paragraph, card, or section should feel like its own calm,
organized space.

### Responsive Breakpoints
- Mobile: 375px (min target)
- Tablet: 768px
- Desktop: 1024px
- Wide: 1440px

---

## Visual Aesthetic Direction

### Primary Aesthetic
**"Clean Clinical Trust"**
The website must feel like walking into a modern, well-equipped medical facility —
bright, organized, reassuringly clean, and staffed by competent professionals.
Every element communicates safety, expertise, and approachability. The design is
contemporary but never trendy; authoritative but never cold. Think Mayo Clinic
meets a modern boutique practice: clinical precision with genuine human warmth.

### Alternative Aesthetic Options
- **"Organic Wellness"**: Earthy tones, textured backgrounds, botanical motifs, and softer rounded shapes. Best for alternative medicine, physical therapy, holistic nutrition, yoga therapy, and wellness retreats.
- **"Consumer Health"**: Brighter, more playful palettes with editorial serif typography and lifestyle photography. Best for D2C health brands, telehealth startups targeting millennials, and mental health apps. Reference: Hims & Hers, Talkspace.

### Aesthetic Anti-Patterns
The following aesthetics are NOT appropriate for this sector:
- **Brutalism**: Raw, aggressive design language directly conflicts with the need for comfort and safety.
- **Dark mode / moody palettes**: Feels gloomy, morbid, and unprofessional in a medical context. Patients associate darkness with illness, not healing.
- **Experimental asymmetric layouts**: Confusing navigation in a context where users may be in distress causes real harm. Predictability is a virtue.
- **Overly gamified / playful design**: Trivializes serious health concerns and undermines professional credibility.

---

## Imagery & Iconography

### Photography Style
- **Subject matter**: Authentic, human-centered photography featuring diverse patients, real staff members, and actual clinic environments. Show genuine doctor-patient interactions, caring gestures, and healthy outcomes.
- **Treatment**: Bright, natural lighting with soft focus backgrounds. Warm color grading — never cold or desaturated. Draw attention to the human element.
- **Composition**: Medium shots and close-ups that create intimacy. Full-bleed hero images should show people, not empty rooms. Mix environmental shots of the practice with portrait shots of staff.
- **Stock vs. custom**: Custom photography is paramount. Avoid cheesy stock photos of models in unblemished lab coats pointing at clipboards — users immediately identify these as inauthentic, severely damaging trust.
- **What to avoid**: Sterile, impersonal images of empty medical equipment. Overly staged "perfect family" stock photos. Images showing visible illness, medical procedures, or anything that could trigger patient anxiety.

### Illustration (if applicable)
- **Style**: Soft, comforting illustrations with rounded edges and warm colors. Flat with subtle gradients — never harsh outlines.
- **When to use**: Explaining complex medical processes, onboarding flows, FAQ sections, telehealth flow diagrams, and empty states in patient portals.
- **When to avoid**: Never use illustration as a substitute for real doctor/staff photography. Illustrations of doctors or patients should not replace actual team photos on profile pages.

### Icon Style
- **Type**: Filled or thick-line icons with rounded corners
- **Stroke weight**: 2px for warmth and visibility
- **Recommended libraries**: Phosphor Icons (regular weight), Lucide Icons (with rounded variant), Heroicons (solid variant)
- **Size standards**: 24px UI/navigation icons, 48px feature icons, 72px section hero icons
- **Critical rule**: Sharp edges in icons must be avoided. Rounded corners maintain a feeling of safety and approachability.

---

## Animation & Interaction System

### Animation Philosophy
Animation in healthcare sites is purely functional — it guides attention and
creates a sense of calm, orderly progression. Animation must never distract a
patient from finding critical care information. Every motion must serve
accessibility and usability, not brand expression.

### Animation Intensity Level
**Low** — Minimal, subtle animations that enhance the user experience without
triggering motion sickness (vestibular disorders) or distracting from critical
content. Developers must respect the `prefers-reduced-motion` CSS media query,
disabling all animations for users with accessibility settings enabled.

### Recommended Animation Types

| Element              | Animation Type         | Trigger      | Duration | Easing          |
|---------------------|------------------------|--------------|----------|-----------------|
| Hero heading        | Gentle fade in         | Page load    | 500ms    | ease-out        |
| Hero CTA            | Fade in (delayed 200ms)| Page load    | 400ms    | ease-out        |
| Section elements    | Subtle fade up         | Scroll enter | 400ms    | ease-out        |
| CTA buttons         | Subtle background shift| Hover        | 200ms    | ease-in-out     |
| Navigation links    | Underline fade in      | Hover        | 200ms    | ease-in-out     |
| Cards               | Soft shadow lift       | Hover        | 250ms    | ease-out        |
| Page transition     | Simple fade            | Route change | 250ms    | ease-in-out     |
| Form validation     | Gentle color shift     | Input change | 150ms    | ease-out        |

### Recommended Libraries & Techniques
- **CSS-only**: All hover states, transitions, opacity fades, and scroll-triggered reveals via `@keyframes`. CSS is preferred for all standard animations to minimize bundle size.
- **GSAP**: Only for sequential stagger reveals on scroll if CSS alone proves insufficient. Keep usage minimal.
- **Framer Motion** (React): Component mount/unmount fades. Keep spring physics gentle — no bouncy, playful easing.
- **Lottie**: Loading spinners and micro-feedback on form submission only. Avoid decorative Lottie animations.
- **Intersection Observer**: For all scroll-triggered fade-ins. Never use scroll event listeners directly.

### Animation Anti-Patterns
- **Autoplay video with sound**: Causes panic or embarrassment in public settings. All video must be muted by default with explicit play controls.
- **Parallax scrolling**: Can trigger vestibular disorders and motion sickness. Avoid entirely, or disable below 768px at minimum.
- **Rapid or bouncy animations**: Energetic spring physics, elastic easing, or fast stagger effects are inappropriate — they create anxiety, not calm.
- **Scroll hijacking**: Never lock the user into section-by-section scrolling. Patients need to navigate freely and quickly.

---

## SVG & Decorative Elements

### Use of SVGs
**Limited.** SVG decoration is appropriate but must be used sparingly. Every
decorative element must serve to reduce visual monotony without adding cognitive
clutter. The page should feel clean and organized, not decorated.

### Recommended SVG Types
- **Subtle organic blobs**: Soft, abstract background shapes in muted palette colors to break up white space. Place behind testimonial sections or CTA blocks.
- **Section dividers**: Gentle wave or curve shapes between major sections as an alternative to hard horizontal lines.
- **Medical-themed line icons**: Stethoscopes, hearts, shields, crosses, and pulse-line motifs rendered as subtle SVG decorations in section backgrounds.

### Decorative Motifs
Soft organic curves, subtle pulse-line patterns, circular/rounded geometric
shapes, and leaf motifs (for wellness sub-sector). The visual language should
evoke nature, life, and calm — never machinery, grids, or angular geometry.

### What To Avoid
- **Sharp geometric patterns**: Angular, technical-feeling patterns conflict with the soft, healing aesthetic.
- **Complex animated SVGs**: Heavy motion graphics add cognitive load and can trigger motion sensitivity.
- **Dense repeating patterns**: Tiling patterns feel industrial and claustrophobic — the opposite of the spacious, breathable environment patients need.

---

## Navigation & Header

### Preferred Navigation Pattern
**"Sticky solid header with emergency access"**
A fixed-position, opaque header that remains in the viewport at all times. It
must feature a prominent, high-contrast "Patient Portal" link and a red
"Emergency Info" button. The header provides constant orientation — patients must
never lose access to navigation, especially on long pages with multiple
departments and services.

### Header Contents
- Logo position: Left-aligned
- Nav links: 4–6 top-level items (Services, Find a Doctor, Locations, Patient Portal, Contact)
- CTA in header: Yes — high-contrast "Book Appointment" button in the primary accent color
- Emergency: A clearly visible red "Emergency" or "ER Info" button, always present
- Mobile: Hamburger icon triggering a slide-out drawer with stacked links. Keep top-level items to 4–6 maximum.

### Scroll Behavior
- **0–30px**: Full header with branding, navigation, and CTA
- **30px+**: Header gains a subtle drop shadow (`box-shadow: 0 2px 8px rgba(0,0,0,0.06)`) for visual separation. Background remains fully opaque white — no transparency or blur effects that could reduce readability of critical navigation items.

### Mega Menu Guidance
Use mega menus only for large, multi-campus hospital networks with many
departments. For solo practices and small clinics, a flat navigation with 4–6
items is sufficient and less overwhelming for anxious users.

---

## Footer Design

### Structure
Multi-column footer acting as a legal and operational necessity. Minimum 4
columns on desktop: Services, Patient Resources, About, Legal.

### Must-Have Footer Elements
- Physical addresses with embedded Google Maps links
- Phone numbers (click-to-call on mobile)
- HIPAA compliance notice
- ADA accessibility statement
- Privacy policy link (prominent — healthcare privacy is a patient concern)
- Insurance accepted list or link
- Social media links
- After-hours / emergency contact information
- Copyright and licensing information

---

## Key Pages & Section Checklist

### Must-Have Pages
- [ ] **Homepage**: Hero with value prop, primary CTA, services overview, doctor highlights, testimonials, insurance info, and location map
- [ ] **Doctor/Provider Profiles**: Professional headshots, detailed credentials, board certifications, specialties, patient reviews, and short video introductions where possible
- [ ] **Services / Departments**: Individual pages for each specialty with plain-language descriptions, related conditions, and booking CTAs
- [ ] **Conditions & Treatments Library**: Comprehensive, SEO-optimized pages for each condition treated — critical for long-tail organic search acquisition
- [ ] **Insurance & Billing**: Transparent list of accepted insurance plans, billing FAQ, financial assistance information
- [ ] **Locations & Contact**: Interactive Google Maps integration, hours, phone numbers, parking/transit directions, virtual tour if available
- [ ] **Patient Portal**: Secure login for medical records, appointment management, prescription refills, and messaging

### Hero Section Must-Haves
- [ ] Clear, compassionate headline in under 10 words (e.g., "Expert Care. Genuine Compassion.")
- [ ] Reassuring lifestyle image — healthy patient or caring provider
- [ ] High-contrast "Book Appointment" or "Find a Doctor" CTA above the fold
- [ ] Search bar for conditions or doctors immediately visible
- [ ] Trust indicators: accreditation badges, "Accepting New Patients" notice

### Trust Signal Placement
- [ ] Doctor credentials and board certifications on every profile page
- [ ] Hospital affiliations and accreditation badges near the top of the homepage
- [ ] Patient testimonials with first names and conditions (with consent) before primary CTAs
- [ ] Insurance logos in a visible section on the homepage
- [ ] Awards, rankings, and recognition badges (e.g., "US News Best Hospitals")

### CTA Strategy
- **Primary CTA**: "Book an Appointment" — accent color, above the fold, repeated at section ends, and present in the sticky header
- **Secondary CTA**: "Find a Doctor" or "Call Us Now" — outline button, paired with primary CTA
- **Micro CTAs**: "Learn More About [Condition]", "View Insurance Plans", "Watch Dr. [Name]'s Video" — text links within content sections for deeper navigation
- **Emergency CTA**: "Emergency? Call 911" or "ER Wait Times" — red, always visible in the header

---

## Sector-Specific Do's and Don'ts

### DO
- ✅ Adhere strictly to WCAG 2.1 AA accessibility standards — color contrast, alt text, ARIA labels, keyboard navigation, and screen reader compatibility
- ✅ Ensure strict HIPAA compliance if capturing any patient data via web forms, chat, or patient portal
- ✅ Optimize aggressively for mobile — patients frequently search for clinics while in transit or feeling unwell
- ✅ Display phone numbers as click-to-call links on every page, especially mobile
- ✅ Include plain-language explanations alongside all medical terminology — never assume health literacy
- ✅ Provide clear, honest information about insurance acceptance, costs, and billing before the booking flow
- ✅ Use real photography of actual staff and facilities — authenticity is the strongest trust signal
- ✅ Implement structured data (Schema.org MedicalOrganization, Physician, MedicalCondition) for rich search results
- ✅ Include AI-powered chatbots to handle basic triage, scheduling, and FAQ queries when appropriate

### DON'T
- ❌ Hide contact information or force users through a multi-step marketing funnel to find a phone number
- ❌ Use dense medical jargon without immediate plain-language explanations or tooltips
- ❌ Auto-play videos with sound anywhere on the site — this causes panic and embarrassment
- ❌ Use dark, moody color palettes that strip away the feeling of clinical hygiene
- ❌ Deploy cheesy stock photography of models in lab coats — users identify this instantly and lose trust
- ❌ Neglect page load speed — a slow medical site implies outdated technology and substandard care
- ❌ Use aggressive pop-ups or interstitials that block access to critical health information
- ❌ Collect patient data without clear consent notices, encryption, and HIPAA-compliant form handling

---

## Reference Websites

The following are the highest-quality websites in this sector to study before
starting any design work. Open and analyze at least 3 of these before making
major design decisions.

| # | URL                    | Why It's Outstanding |
|---|------------------------|----------------------|
| 1 | mavenclinic.com        | Masterful use of calming monochromatic greens and color psychology to alleviate patient anxiety — approachable typography and soft organic shapes |
| 2 | onemedical.com         | Consumerizes healthcare with a sleek, app-like UI, human-centric photography, and millennial-optimized copywriting |
| 3 | my.clevelandclinic.org | Exceptional information architecture for a massive institution — highly visible search, clear medical categorization, accessible contrast ratios |
| 4 | hims.com               | Disrupts traditional pharma with approachable pastel palettes, editorial serif typography, and frictionless D2C checkout |
| 5 | mayoclinic.org         | Unrivaled SEO structure and clinical precision — "answering the why" content hierarchy, stark clinical white space, and high text legibility |
| 6 | parsleyhealth.com      | Blends organic wellness with hard clinical science — earthy holistic tones, scientific data visualizations, premium lifestyle imagery |
| 7 | talkspace.com          | Warm, inviting UI that lowers the barrier to mental healthcare — seamless onboarding flows, comforting illustrations, and clear therapist matching |
| 8 | hioscar.com            | Simplifies complex health insurance data with custom friendly illustrations, step-by-step UI breakdowns, and highly legible data tables |
| 9 | adventhealth.com       | Compassionate patient storytelling backed by deep SEO architecture — video hero, intuitive mega-menus, and clear care mission |
|10 | asktia.com             | Highly localized, community-focused feminine design — vibrant non-traditional medical colors with a playful yet respectful tone |

> When in doubt about a design decision, ask: "Would this look at home on any of these sites?"

---

## Emerging Trends

The following design trends are currently appearing in best-in-class sites in
this sector. Consider adopting them selectively — they signal currency and
modernity without sacrificing professionalism.

1. **Telehealth Browser Integration**: Seamlessly embedding WebRTC video consultation software directly into the browser experience, eliminating the need for patients to download third-party applications. Implement this as a "Start Video Visit" CTA that launches an in-browser consultation room with camera, microphone, and screen-sharing capabilities built into the site.

2. **Biometric Authentication for Patient Portals**: Implementing streamlined, highly secure logins for patient portals using WebAuthn, FaceID, or TouchID integration from the mobile browser. This reduces login friction for repeat patients while maintaining HIPAA-grade security standards.

3. **AI-Powered Symptom Checkers & Chatbots**: Embedding conversational AI interfaces that guide patients through basic symptom triage, answer FAQs, and facilitate appointment booking — reducing phone call volume while providing 24/7 accessibility. Must include clear disclaimers that AI is not a substitute for professional medical advice.

---

## Quick-Reference Cheatsheet

> Copy-paste these values at the start of any new project in this sector.

**Primary Font:** Lora
**Body Font:** Open Sans
**Primary Color:** `#137DC5` (True Blue)
**Accent Color:** `#1A9E75` (Reassuring Green)
**Background:** `#FFFFFF`
**Surface:** `#F4F8FB`
**Text Primary:** `#1B2A3D`
**Aesthetic Label:** Clean Clinical Trust
**Animation Level:** Low
**Grid:** 12-col, 1200px max-width, 24px gutter, 8px base unit
**Nav Pattern:** Sticky solid header with emergency access
**Hero Approach:** Split layout — reassuring image + compassionate headline + prominent booking CTA
**Primary CTA:** "Book an Appointment"
**Secondary CTA:** "Find a Doctor"
**Emergency CTA:** Red "Emergency Info" button — always visible in header
**Trust Signals:** Doctor credentials, accreditation badges, patient testimonials, insurance logos
**Accessibility Target:** WCAG 2.1 AA compliance — mandatory, non-negotiable
**Compliance:** HIPAA for all patient data handling
