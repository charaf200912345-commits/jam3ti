# ZELVON — Requirements

## Storefront
- Luxury minimalist RTL Arabic store, black/white/gold identity, ZELVON wordmark, tagline «أناقتك تبدأ من التفاصيل».
- Hero with CTA «اكتشف المنتجات», most-requested, latest, offers sections, «لماذا تختار ZELVON؟», delivery/contact info (Sidi Bennour only).
- Categories: الأساور والسنسلات، القلادات والسلاسل، الخواتم، أطقم الإكسسوارات، الجديد، العروض الخاصة (+ admin-created).
- Product: image, name, price MAD, description, availability, add-to-cart, order-now. Store starts EMPTY (no fake products).
- Search by name/category. Cart: quantities, remove, auto total, confirm order.
- Checkout form: full name, phone, address in Sidi Bennour, product(s), quantity, total → opens WhatsApp to 0621437999 (admin-editable) with ready message; order saved in DB.

## Admin (⚙ icon next to cart → login → /admin)
- Initial password `charaf123`, hashed server-side (scrypt), changeable from dashboard. Real server auth, HttpOnly signed cookie; visitors cannot reach admin data.
- Full CRUD: products (+image upload from phone), categories, offers/discounts, hero/home images & texts, logo text, WhatsApp number, store settings; orders list with status (جديد/قيد التجهيز/تم التسليم/ملغي), delete; sales stats; changes reflect live for visitors.
- Mobile-friendly dashboard.

## Animation System (this request)
1. Cinematic intro + gold logo reveal with light sweep, tagline fade, hero image zoom/parallax, smooth handoff to home.
2. Scroll animations: staggered slide-up/fade products, light parallax images, heading reveals, per-section variety.
3. Product interactions: hover zoom, glowing gold frame, animated buy button, 3D tilt, fly-to-cart, smooth detail modal.
4. Luxury effects: golden light sweep, soft glow, glassmorphism, blur transitions, magnetic buttons, floating elements, cinematic image reveal, animated gold particles (light).
5. Navigation: animated menu, fluid side drawer, cart icon bounce on add, smooth search reveal, page transitions.
6. Loading screen: black bg, gold ZELVON, animated gold line, percentage tied to real load, then reveal.
7. Shopping: press feedback on order buttons, smooth modal checkout, step transitions, elegant cart toast, success visual after order recorded.
8. Footer: staggered reveal, gold social hovers, logo micro-motion.
9. Mobile: touch instead of hover, no heavy effects, fast/smooth, respect prefers-reduced-motion.
10. Technical: Framer Motion + CSS animations, fast load, responsive, no interference with cart/admin/checkout functions, no existing function changed.

## Data & Security
- Real DB persistence (products, images, prices, categories, orders, settings, admin credentials) across devices.
- Server-side permission checks, hashed passwords, validated order input, customer data protected.
