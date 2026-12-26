# ZELVON — Architecture & Design

## Design Movement
Cinematic Luxury Minimalism — references Cartier / Van Cleef & Arpels digital flagships: black void, gold light, generous negative space, serif display type.

## Core Principles
1. Darkness as canvas: pure black sections carry the gold; white sections give editorial contrast.
2. Light is the motion: every animation simulates light moving (sweep, glow, shimmer), never random bounce.
3. Restraint: few elements, perfect spacing, hairline gold rules.
4. Motion respects the device: `prefers-reduced-motion` disables parallax/tilt/particles.

## Color Philosophy
- Ink black `#0a0a0a` — mystery, depth, the stage.
- Ivory white `#faf8f4` — gallery paper, readability.
- Signature gold gradient `#b08d3e → #d4af37 → #f3e5b8` — the only accent; warmth and value.

## Layout Paradigm
Editorial asymmetric hero (text right in RTL, product image left with parallax), full-bleed black bands, alternating light product galleries. RTL Arabic-first.

## Signature Elements
- Gold shimmer sweep across the ZELVON wordmark.
- Hairline gold rules with a centered diamond.
- Floating gold dust particles (canvas, light).

## Interaction Philosophy
Every hover whispers luxury: image zooms slowly, a gold glow border blooms, buttons are magnetic. Scroll reveals are slow fades with blur, like a curtain lifting.

## Animation System (Framer Motion + CSS)
- **Intro loader**: black screen, ZELVON letters reveal with stagger, gold sweep, progress line tied to real storefront query, then curtain lift.
- **Hero**: staggered word/letter reveal, gold sweep on logo, tagline fade, image zoom-in + scroll parallax (useScroll/useTransform), floating gold particles canvas, scroll indicator.
- **Scroll reveals**: `whileInView` fade+rise+blur for sections, headings (clip reveal), product cards staggered.
- **Product cards**: 3D tilt on pointer (desktop only), image scale on hover, glowing gold border, magnetic buy buttons, fly-to-cart dot animation, cart badge bounce.
- **Navigation**: animated underline, glassmorphism sticky header on scroll, slide-in side menu, search overlay with layout animation.
- **Modals**: AnimatePresence scale/blur transitions for product detail, cart drawer, checkout, admin login.
- **Toast**: elegant gold-accented success notification; success check animation after order submit.
- **Footer**: staggered fade-in, gold hover on socials, logo shimmer on hover.
- **Performance**: transform/opacity only, `will-change` sparingly, particles paused off-screen/reduced-motion, mobile: no tilt/magnetic (touch-safe), shorter durations.

## Typography System
- Display (Latin): Cormorant Garamond / Cinzel for ZELVON wordmark elegance.
- Arabic UI: "IBM Plex Sans Arabic" / system Arabic; headings in a refined Arabic serif stack (Amiri fallback) — keep to Google Fonts: Cinzel + IBM Plex Sans Arabic + Cormorant.

## Brand Essence
«أناقتك تبدأ من التفاصيل» — luxury accessories for those who notice details. Personality: راقٍ، هادئ، واثق.

## Tech Architecture
- Frontend: React 19 + Vite + Tailwind 4 + Framer Motion, wouter routing (`/`, `/admin`), RTL `dir=rtl lang=ar`.
- Backend: Express + tRPC (starter) on port 3000; MySQL via Drizzle (`categories, products, orders, store_settings, admin_auth`).
- Admin auth: server-side scrypt hash + signed HttpOnly cookie (`zelvon_admin` JWT via `jose`), `adminProcedure` guards all mutations. Initial password `charaf123` seeded hashed on first login attempt / settings fetch.
- Orders: validated server-side, stored in DB, then client opens WhatsApp deep link to store number.
- Images: uploaded files converted to compressed WebP data-URLs stored in DB (no fake products; store starts empty). Hero image generated and committed in `client/public/hero.jpg`.

## Routes
- `/` storefront, `/admin` dashboard (guarded server-side; UI shows login modal otherwise).
