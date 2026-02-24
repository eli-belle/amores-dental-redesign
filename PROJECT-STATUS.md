# Amores Dental Redesign — Project Status

**File:** `C:\Users\ADMIN\index.html`
**Preview:** http://localhost:8765/index.html (Python HTTP server, port 8765)
**Started from:** Full Playwright audit of amoresdental.com (score: 5/10 professionalism)

---

## Design System

### Fonts (Google Fonts via `<link>` in `<head>`)
| Role | Family | Use |
|---|---|---|
| Display / Headings | Cormorant Garamond | H1, H2, blockquotes, stat numbers, italic accent lines |
| Body / UI | DM Sans | Nav, body copy, labels, buttons, utility text |

### Color Tokens (Tailwind custom config)
| Token | Value | Use |
|---|---|---|
| `navy-950` | `#07102a` | Darkest navy, hero gradient start |
| `navy-900` | `#0d1f52` | Utility bar background, hero gradient mid |
| `navy-800` | `#142567` | Primary button background |
| `navy-700` | `#1a2f7d` | Hero gradient end, button hover |
| `navy-500/300/200/100` | Scale | Nav text, borders, tints |
| `gold-700` | `#a07830` | Deep gold |
| `gold-600` | `#c9a84c` | Primary gold accent (eyebrows, rules, dots) |
| `gold-500` | `#d4b96a` | Icon fills |
| `gold-400` | `#dfcc8e` | Hero italic H1, testimonial names, stat numbers |
| `cream` | `#faf8f4` | Page background, tagline section background |

### Animation Classes
| Class | Effect |
|---|---|
| `.anim-up` | `fadeUp` — opacity 0→1, translateY 28px→0, 0.75s spring easing |
| `.anim-in` | `fadeIn` — opacity 0→1, 0.6s |
| `.d-0` – `.d-7` | Animation delays: 0ms → 800ms (120ms steps) |
| `.badge-pulse` | Subtle box-shadow glow pulse, 2.8s loop |
| `.pulse-ring` | Expanding ring on the "live" green dot, 2s loop |
| `.scroll-reveal` | Off-screen opacity + translateY, triggered by IntersectionObserver |
| `.scroll-reveal.in-view` | Reveal state; `.sd-1`–`.sd-4` provide stagger delays |
| `.btn-scale` | Spring hover scale 1.05, active 0.97; `cubic-bezier(0.34,1.56,0.64,1)` |
| `.btn-primary::after` | Shimmer sweep on hover |

### Technical Stack
- Single `index.html` file — no build step, no framework
- Tailwind CSS via CDN with inline `tailwind.config` block
- All custom styles in a `<style>` block in `<head>`
- JS inline in `<script>` block before `</body>`

---

## Sections Complete

### 1. Sticky Header
- **Row 1 — Utility bar** (`bg-navy-900`): both phone numbers with gold location labels and phone SVG icons; links to `tel:` URIs
- **Row 2 — Main nav**: `images/logos/logo-horizontal.png` wordmark, desktop nav links (Services, Why Us, Our Doctors, Reviews, Locations), "Book Appointment" CTA button with `.btn-scale`
- **Mobile hamburger**: fully working toggle, animated menu/X icon swap, drawer slides out with all nav links + Book Appointment button
- Scroll shadow: `#site-header.scrolled` adds `box-shadow` when `scrollY > 8px`
- Smooth scroll: all `a[href^="#"]` clicks calculate sticky header height offset before scrolling

### 2. Hero Section
- Full-viewport (`min-h-screen`) with `linear-gradient(140deg, #07102a → #0d1f52 → #1a2f7d)`
- Background decorations: two radial glows (blue top-right, gold bottom-left), concentric SVG rings (desktop only)
- **Left column:**
  - Eyebrow badge: green live-dot pulse + "Now Accepting New Patients" + gold location text + `.badge-pulse`
  - H1: "Beautiful Smiles / for a Lifetime." — split into three `<span>` lines with staggered `.anim-up` delays; last line in gold italic Cormorant Garamond
  - Subheadline: navy-200, 20-year claim, both location names
  - CTAs: "Request an Appointment" (white/navy, `.btn-primary.btn-scale`) + "Explore Our Services" (ghost border, `.btn-scale`)
- **Right column (desktop only, `hidden lg:flex`):** framed portrait + right column composition
  - `.hero-portrait-scene` (560px / 600px xl): positioned container for the full composition
  - `.hero-frame-offset` (63% wide, decorative): gold-border offset rectangle behind portrait — `rgba(201,168,76,0.22)` stroke, no fill
  - `.hero-portrait-main` (63% wide, full height minus 18px): `dr-dennis-amores-headshot.jpg`, `object-position: center 5%`; shows Dr. Amores smiling face
  - `.hero-corner-tl` / `.hero-corner-br`: gold corner bracket accents at portrait corners
  - `.hero-icoi-badge`: floating credential bar at portrait bottom — "ICOI Fellow | Highest Implant Credential" + "20+ Years | Miami Dentistry" dual stat
  - `.hero-right-col` (39% wide, flex column): positions reviews card + secondary photo
  - `.hero-reviews-card`: white card — 5 amber stars, "680+" Cormorant display, "Five-Star Google Reviews", Google G logo + "Verified Google Reviews"
  - `.hero-secondary-photo` (flex-1): `doctors-at-computer.jpg` fills remaining right-column height
- **Mobile portrait (`block lg:hidden`):** framed headshot using `.mobile-portrait-scene`:
  - `.mobile-portrait-main` (74% wide): `dr-dennis-amores-headshot.jpg` headshot
  - `.mobile-frame-offset`: gold-border offset frame behind portrait
  - `.mobile-icoi-badge`: ICOI credential pill at portrait bottom
  - `.mobile-reviews-float` (28% wide, top-right): mini reviews card — 5 stars, "680+", "Google Reviews"
  - Scene heights: 380px (default) → 430px (480px+) → 490px (640px+)
- ~~Stat strip~~ **removed** — stats consolidated into the Why Choose Us section (#6) to eliminate repetition

### 3. Specialty Tagline Section
- `bg-cream`, generous vertical padding
- Gold eyebrow: "Miami, Florida · Since 1989"
- Large Cormorant Garamond H2: "A Miami, FL Dentist / Specializing In / *General, Cosmetic & Implants* / Dentistry" — specialty words in `text-gold-600 italic`
- Decorative gold rule with center dot
- Supporting copy: Dr. Dennis Amores credentials, family-owned practice
- "Schedule a Consultation" CTA with `.btn-scale`
- All elements use `.scroll-reveal` with IntersectionObserver

### 4. Testimonials Section
- Dark navy gradient background (`#07102a → #0d1f52 → #142567`), concentric circle SVG geometry
- Header: Google G logo SVG + "Google Reviews" label
- Large gold `680+` display number (Cormorant Garamond, ~120px desktop)
- Five gold stars row
- **Carousel:** 5 real Google reviews (pulled from audit report)
  - Shanda Mazzorana — November 2024
  - Amarilys Cano — October 2024
  - Zoraida Collazo — October 2024
  - Karina Villanueva — November 2024
  - Zack B. — October 2024
  - CSS Grid `grid-area: 1/1` stacking (all slides same cell, `visibility:hidden/visible` + `opacity` crossfade)
  - Track `min-height: 320px` (420px on mobile) prevents collapse
  - Auto-advances every 5s; pauses on hover
  - Arrow buttons (prev/next), dot navigation with ARIA tab roles
  - Touch swipe support (threshold: 40px delta)
- "Read all 680+ reviews on Google" external link

### 5. Services Section
- `bg-white`, generous vertical padding
- Gold eyebrow: "What We Offer"
- Cormorant Garamond H2: "Comprehensive Care, / *Beautiful Results*" — specialty words in `text-gold-600 italic`
- Supporting copy
- **Featured card** (Dental Implants): horizontal `flex-col lg:flex-row`
  - Image left (52% wide on desktop, `aspect-[4/3]` on mobile, `absolute inset-0` fill)
  - Category badge (top-left overlay) + ICOI Fellow badge (bottom-right overlay)
  - Content right: eyebrow "Signature Service", Cormorant H3, description, 4 bullet points with gold check icons, "Request a Consultation" navy CTA
- **4-card grid** (`sm:grid-cols-2 lg:grid-cols-4`): Invisalign, All-on-4 & Snap Dentures, Emergency Dentistry, Gum Reconstruction
  - Each card: `aspect-[4/3]` image with `absolute inset-0` fill, category badge overlay, Cormorant H3, short copy, "Learn More →" arrow link
  - `flex flex-col flex-1` for equal-height cards; CTA pinned to bottom
- Hover effects: `.svc-card:hover` — lift `translateY(-3px)` + shadow; `.svc-card-img img` / `.svc-featured-img img` — `scale(1.06)` zoom; `.svc-arrow` slides right 5px on `.svc-link:hover`
- Header, featured card, 4-card grid each wrapped in `.scroll-reveal`

### 6. Why Choose Us Section
- Dark navy gradient background (`#07102a → #0d1f52 → #142567`), concentric SVG rings + gold/blue radial glow accents
- Gold eyebrow "Why Choose Us" + Cormorant H2 "Miami's Most Trusted / *Dental Practice*" (white + gold-400 italic)
- **4-column trust indicator grid** (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`)
  - Desktop: `border-left: 1px solid rgba(255,255,255,0.10)` dividers via `.why-item + .why-item`
  - Tablet: top border on items 3 & 4 (`:nth-child(3/4)`) + `padding-top: 3rem`
  - Mobile: top border + `padding-top: 2.5rem` on `.why-item + .why-item`
- Scroll-reveal stagger: 0ms / 120ms / 240ms / 360ms inline `transition-delay`
- **Indicator 1 — ICOI Fellowship**: 68px gold ring icon (trophy/award SVG, `box-shadow` outer glow), `60px+` Cormorant "20+" in `text-gold-400`, "Years of Experience" title, "ICOI Fellow" gold eyebrow label
- **Indicator 2 — 680+ Reviews**: five 22px amber stars (replaces icon ring), "680+" display number, "Google Reviews" label
- **Indicator 3 — Platinum Invisalign**: real badge image `images/certifications/invisalign-platinum-2024.png` at 68px height, "Platinum" as display word, "2024 Certification" label
- **Indicator 4 — Two Locations**: 68px gold ring with map-pin SVG, "2" display number, "Dadeland · Palmetto Bay" label

### 7. Meet the Doctors Section
- `bg-cream`, generous vertical padding
- Gold eyebrow "Our Team" + Cormorant H2 "Meet the / *Doctors*"
- **3-card grid** (`md:grid-cols-3`), staggered scroll-reveal (0ms / 120ms / 240ms inline delays)
- Each card: `bg-white rounded-2xl overflow-hidden border border-navy-100 shadow-sm flex flex-col`
  - Photo: `aspect-[3/4]` container, `absolute inset-0 object-cover object-top` image
  - Gold gradient accent bar at photo bottom (`h-1 bg-gradient-to-r from-gold-700 via-gold-500 to-gold-700`)
  - Content: Cormorant H3 name, gold-600 specialty title, thin gold rule with center dot
  - Credential pills (`bg-navy-50 text-navy-600` rounded-full tags)
  - Bio paragraph (`text-navy-500 text-sm flex-1`)
  - `border-t border-navy-100` footer with "Schedule with Dr. X →" link
- Hover: `.doc-card:hover` — `translateY(-4px)` + shadow; photo zoom `scale(1.04)`

### 7. Locations / Contact Section
- `bg-white`
- Gold eyebrow "Visit Us" + Cormorant H2 "Two Convenient / *Miami Locations*"
- **Exterior image banner**: `images/heroes/office-exterior-dadeland-wide.jpg`, `aspect-ratio: 21/7`, rounded-2xl, gradient overlay bottom-to-transparent, "Dadeland Office" label bottom-left, "Now Accepting New Patients" pill top-right
- **2-column card grid** (`md:grid-cols-2`): Dadeland | Palmetto Bay
  - Each card: dark navy gradient header band (Location number, H3 name, map pin icon) + white body
  - Info rows: Address, Phone (tel: link + hover gold), Hours — each with navy-50 icon square + label
  - CTAs: "Call [Location]" navy button + "Get Directions ↗" ghost border button
- **⚠ Placeholder data**: Addresses and hours marked `<!-- TODO: verify -->` — must be confirmed against real website before launch

### 9. Footer
- `images/office/footer-background.webp` as background, `rgba(7,16,42,0.93)` overlay, `position: absolute inset-0`
- Top gold accent rule: `linear-gradient(to right, transparent, rgba(201,168,76,0.45), transparent)`
- **4-column grid** (`lg:grid-cols-[2fr_1fr_1fr_1fr]`):
  - **Brand**: logo (`brightness-0 invert` for white), tagline, Invisalign + cert-badge-1/2 images, Google Reviews external link (Google G SVG + arrow)
  - **Quick Links**: Services / Why Choose Us / Doctors / Reviews / Locations / Book Appointment (gold with arrow)
  - **Dadeland**: `<address>` with map-pin, address, phone (`tel:` link), clock + Mon–Thu hours
  - **Palmetto Bay**: same structure with Palmetto Bay data + Mon–Fri hours
- **Bottom bar** (`border-t border-white/[0.07]`): © 2025 Amores Dental + ICOI credit | Privacy Policy · Terms · Accessibility
- `.footer-link`: `color: navy-200`, `hover: gold-400`, 200ms ease transition

---

## All Sections — Build Complete

| Section | ID | Background | Status |
|---|---|---|---|
| Sticky Header | — | white / navy-900 utility | ✅ |
| Hero | `#hero` | dark navy gradient | ✅ |
| Specialty Tagline | — | cream | ✅ |
| Services | `#services` | white | ✅ |
| Why Choose Us | `#why-us` | dark navy gradient | ✅ |
| Meet the Doctors | `#doctors` | cream | ✅ |
| Testimonials | `#testimonials` | dark navy gradient | ✅ |
| Locations | `#locations` | white | ✅ |
| Appointment / Contact | `#appointment` | dark navy gradient | ✅ |
| Footer | — | dark navy + bg image | ✅ |

**Remaining tasks before launch:** verify addresses, hours, and placeholder links (Privacy Policy, Terms, Accessibility); connect appointment form to a real backend or form service.

---

## Images Downloaded (`C:\Users\ADMIN\images\`)

### Currently Used in Page
| File | Used In |
|---|---|
| `logos/logo-horizontal.png` | Header wordmark |
| `logos/logo-icon.png` | Available (not yet used) |
| `doctors/dr-dennis-amores-treating-patient.jpg` | Hero main photo (desktop + mobile) |
| `heroes/doctors-at-computer.jpg` | Hero secondary photo (desktop + mobile) |

### Available for Future Sections
| File | Suggested Use |
|---|---|
| `doctors/dr-dennis-amores-headshot.jpg` | #doctors section |
| `doctors/dr-gus-arocha-headshot.jpg` | #doctors section |
| `doctors/dr-jennifer-martinez-amores-headshot.jpg` | #doctors section |
| `certifications/invisalign-platinum-2024.png` | #why-us or header |
| `certifications/cert-badge-1.png` – `cert-badge-4.png` | #why-us trust badges |
| `heroes/office-exterior-dadeland.jpg` | #locations section |
| `heroes/office-exterior-dadeland-wide.jpg` | #locations hero image |
| `office/lobby-dadeland.jpg` | #locations or #why-us |
| `office/reception-front.jpg` | #locations or #why-us |
| `office/footer-background.webp` | Footer background |
| `services/dental-implants.webp` | #services card |
| `services/invisalign.jpg` | #services card |
| `services/all-on-4-snap-dentures.webp` | #services card |
| `services/emergency-dentistry.webp` | #services card |
| `services/gum-reconstruction.webp` | #services card |

---

## Key Decisions Made

- **No JS libraries** — all animations are CSS keyframes; carousel is vanilla JS
- **No build step** — single HTML file, Tailwind CDN, everything self-contained
- **Portrait crop strategy:** `object-position: center 12–15%` pulls the frame down to show face + torso rather than just the top of the head
- **Staggered photo composition** uses absolute positioning inside a fixed-height container, not CSS Grid or flexbox — this gives precise control over overlap
- **Carousel stacking** uses CSS Grid `grid-area: 1/1` (not `position: absolute`) so the track always holds its height and controls don't collapse
- **Mobile photos** mirror the desktop staggered editorial layout (`.mobile-photo-stack`) rather than simple stacked 16:9 crops
- **Spring easing** `cubic-bezier(0.34, 1.56, 0.64, 1)` used on all `.btn-scale` interactions for an overshoot bounce feel
- **Gold accent (#c9a84c)** is used sparingly — eyebrows, rules, stat icons, carousel dots, testimonial names — never as a dominant color

---

## Practice Info (Reference)

| Field | Value |
|---|---|
| Business | Amores Dental |
| Lead Doctor | Dr. Dennis Amores, ICOI Fellow |
| Other Doctors | Dr. Gus Arocha, Dr. Jennifer Martinez-Amores |
| Founded | 1989 |
| Location 1 | Dadeland — (305) 603-8686 |
| Location 2 | Palmetto Bay — (305) 238-1391 |
| Google Reviews | 680+ rated Excellent |
| Credentials | ICOI Fellowship, Platinum Invisalign Provider 2024 |
| Services | General, Cosmetic, Implant Dentistry |
