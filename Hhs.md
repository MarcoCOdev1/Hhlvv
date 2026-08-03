# Project Brief: Luxury 3D Jewelry & Accessories E-Commerce Platform

**Use this document as:** a build prompt for an AI coding assistant (Claude Code, etc.), a spec for a freelance developer/agency, or your own north star while building. It's written to be handed off directly.

---

## 1. Project Summary

Build a premium, fully custom e-commerce website for a **new jewelry and accessories brand**. The site's signature feature is **real-time 3D product visualization** — customers can rotate, zoom, and inspect every piece (rings, necklaces, bracelets, watches, sunglasses, bags) in the browser the way they would in a boutique showcase.

This is a paid, professional engagement (~$6,000 USD scope). The output must look and feel like a site built by a specialized luxury e-commerce studio — not a template. Think Cartier, Bulgari, or a high-end DTC brand (Mejuri, Vrai, Aurate) as the visual/UX bar.

**Brand tone:** modern luxury, minimal, confident, tactile. Lots of negative space, slow elegant motion, premium typography, restrained color palette (black/ivory/gold-accent or a palette matching the actual brand).

---

## 2. Tech Stack

**Frontend**
- HTML5 / CSS3 / vanilla JavaScript (ES6+) — no heavy framework required unless the dev prefers React/Vue, but keep it lean
- **Three.js** for all 3D product rendering (WebGL) — this is the core technical feature
- GSAP (or native CSS/JS transitions) for scroll animation, page transitions, micro-interactions
- Fully responsive — desktop-first design, but flawless on mobile (3D viewer must degrade gracefully on low-end devices)

**Backend**
- **Python** — FastAPI (preferred for speed/modern async, auto docs) or Django (if you want built-in admin panel out of the box)
- PostgreSQL for the database (SQLite acceptable for MVP/dev)
- Stripe API for payments (test mode initially, live keys before launch)
- JWT-based authentication for customer accounts
- REST API architecture, cleanly separated from frontend (or Django templates if going monolith — specify which)

**Assets**
- Product photography/renders sourced or licensed from stock/3D asset marketplaces (see Section 6) — until real product photography/3D scans of the actual inventory are available
- Icons: Lucide or Phosphor icon sets (clean, minimal, matches luxury aesthetic)
- Fonts: pair a refined serif (e.g., Playfair Display, Canela-style) for headlines with a clean sans (e.g., Inter, Neue Montreal-style) for body/UI

---

## 3. Core Features (Full Scope)

### Customer-facing
1. **Homepage** — hero with a rotating 3D hero product, brand story teaser, featured collections, editorial imagery
2. **3D Product Viewer** (the centerpiece)
   - Drag-to-rotate, pinch/scroll-to-zoom
   - Material/finish switcher (e.g., gold / rose gold / silver) that swaps textures in real time
   - Studio lighting setup (soft key light + rim light) so every product looks premium regardless of source asset quality
   - Optional AR "view in your space" stretch goal (WebXR) if budget/time allows
3. **Product Listing Pages** — filter by category, material, price, collection; smooth grid with hover-preview 3D spin
4. **Product Detail Page** — full 3D viewer, size/material selector, price, description, "complete the look" cross-sells
5. **Cart & Checkout** — persistent cart, guest checkout + account checkout, Stripe payment flow, order confirmation email
6. **Customer Accounts** — order history, saved addresses, wishlist
7. **Search** — instant search with autocomplete
8. **Content pages** — About/brand story, Care guide, Shipping & returns, Contact

### Admin / backend
9. **Admin Dashboard** — add/edit products (including uploading 3D models — .glb/.gltf format), manage orders, view customer list, basic sales stats
10. **Inventory management** — stock levels, low-stock flags
11. **Order management** — status updates (processing/shipped/delivered), triggers customer emails

### Non-functional requirements
- Page load: 3D assets must lazy-load and be optimized (compressed .glb, Draco compression) so first paint stays fast
- SEO: proper meta tags, semantic HTML, sitemap.xml, structured data (Product schema) for rich search results
- Accessibility: keyboard navigation, alt text, reduced-motion support for users who disable animation
- Security: HTTPS, sanitized inputs, hashed passwords, PCI compliance handled via Stripe (never store raw card data)

---

## 4. 3D Implementation Notes

- Use **Three.js** with `GLTFLoader` for models in `.glb` format (industry standard, compact, widely supported)
- Set up a reusable `ProductViewer` component/module: takes a model URL + material config, handles camera controls (`OrbitControls`), lighting rig, and canvas responsiveness
- For products without a real 3D scan yet, two paths:
  - **Photogrammetry-lite**: generate a 360° image sequence (24–36 photos) and fake "3D" with a JS image-sequence spinner (cheaper, faster, still impressive) — good fallback for launch
  - **True 3D models**: source or commission low-poly jewelry models (see Section 6) and re-texture them to match the brand's actual product materials/colors
- Keep polycount and texture sizes optimized — jewelry has fine detail (facets, engraving) but doesn't need to be film-quality; aim for real-time 60fps on mid-range devices

---

## 5. Site Map

```
/                      Home
/collections           All collections
/collections/:slug     Category page (rings, necklaces, etc.)
/product/:slug         Product detail (3D viewer)
/cart
/checkout
/account               Login/register, order history, wishlist
/about                 Brand story
/care                  Product care guide
/shipping-returns
/contact
/admin                 (protected) product, order, inventory management
```

---

## 6. Where to Source Assets (until real product content exists)

- **3D models**: Sketchfab (filter by "downloadable," check license), TurboSquid, CGTrader, Poly Pizza (free, CC0) — search "ring," "bracelet," "jewelry," "sunglasses"
- **Product photography (placeholder/editorial)**: Unsplash, Pexels (free, no attribution required) for lifestyle/editorial shots; note these are placeholders and should be swapped for real branded photography before public launch
- **Textures/materials** (gold, rose gold, platinum, leather): PolyHaven (free, CC0 PBR textures) — critical for making the 3D materials look convincingly premium
- ⚠️ Flag clearly to the client: any stock or third-party assets used for a working demo must be **licensed appropriately or replaced with owned/commissioned assets before commercial launch** — this protects the brand legally and is worth stating explicitly in your deliverable notes.

---

## 7. Deliverables & Suggested Milestones (for a $6,000 scope)

| Phase | Deliverable | Approx. % of budget |
|---|---|---|
| 1. Discovery & Design | Brand mood board, wireframes, homepage + PDP design mockup approval | 15% |
| 2. Frontend Build | Static pages, responsive layout, all UI components, animations | 25% |
| 3. 3D Integration | Product viewer built, material switching, at least 3–5 real products fully modeled | 25% |
| 4. Backend Build | Python API, database, auth, cart/checkout logic, Stripe integration | 20% |
| 5. Admin Panel | Product/order/inventory management | 10% |
| 6. QA, Optimization, Launch | Cross-browser/device testing, performance pass, deployment | 5% |

Recommend structuring payment as 30% deposit / 40% at mid-build demo / 30% on launch — standard for a project this size and protects both sides.

---

## 8. Deployment

- Frontend: Vercel, Netlify, or static hosting behind a CDN (Cloudflare) for fast global asset delivery — important since 3D assets are heavier than typical images
- Backend: Render, Railway, or a small VPS (DigitalOcean/Linode) running FastAPI/Django behind Gunicorn + Nginx
- Database: managed Postgres (Supabase, Neon, or provider-hosted)
- Domain + SSL: standard, via host or Cloudflare

---

## 9. Brand Voice Direction (for copywriting throughout the site)

Confident, understated, sensory. Short sentences. Avoid generic e-commerce language ("Shop Now! Best Deals!"). Prefer language that evokes craftsmanship and permanence — this is a jewelry brand selling meaning, not just objects. Example homepage headline direction: *"Pieces made to outlast the moment."*

---

### How to use this document
If handing to a developer: send as-is, it's a complete scope. If pasting into an AI coding tool: paste this whole document as your first message and ask it to start with Section 7, Phase 1 (design/wireframes) before writing code, so structure gets locked in before implementation.
