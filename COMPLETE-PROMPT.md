# Avanora Digitals — Complete Website Development Prompt

Copy everything below the line and paste it into any AI coding tool (Cursor, Replit, v0, Lovable, Bolt, OpenCode, ChatGPT, Claude, etc.). It will develop the complete website.

---

Build a complete, production-ready website for **Avanora Digitals**, a digital marketing agency. This is an original brand — do not copy any existing website's logo, text, or artwork. Build everything from scratch in the style described below.

## Brand identity (fixed, do not change)
- Name: **Avanora Digitals**
- Logo: geometric triangular letter "A" mark in a cyan-to-blue gradient, beside a two-tone italic bold wordmark — "AVANORA" in cyan, "DIGITALS" in blue. Recreate this logo as clean SVG/CSS so it stays sharp at every size. Also make a small square version (A mark only) for favicon and profile pictures.
- Color pattern (use everywhere, this is the agency theme):
  - Background: near-black / very dark charcoal (#05070D to #0A0F1E)
  - Primary accent: cyan (#00D4FF)
  - Secondary accent: blue (#2563EB / #1E90FF)
  - Headings: white, bold, heavy sans-serif, with key words highlighted in cyan
  - Body text: muted gray (#9AA4B2)
  - Thin borders in dark blue-gray, subtle grid pattern and soft cyan radial glow in hero sections
  - Red only for LIVE/discount badges, green only for WhatsApp/verified cues
- UI style: very rounded, pill-shaped everything — header, buttons, search, category chips, cards, bottom navigation. Floating sticky pill header with thin border. Smooth hover effects and small animations, premium app-like feel, especially on mobile.

## Services to present (digital marketing agency)
1. Social Media Management & Marketing (Facebook, Instagram, TikTok, LinkedIn, Pinterest, Threads)
2. Meta Ads (Facebook & Instagram advertising, WhatsApp-message campaigns)
3. Professional Website Development (custom-coded, fast, mobile-first, online booking/contact systems)
4. SEO (Google ranking, local SEO, Google Business Profile)
5. Graphic Design (logos, social media posts, banners, brand identity)

Target clients: salons, cafes, gyms, dental clinics, home services, real estate, and small businesses in Pakistan, UAE, UK, US, and Canada. Working hours 7:00 PM – 5:00 AM PKT. Contact: WhatsApp +92 321 3548485. Location: Multan, Pakistan. Payment model: 50% advance, 50% on delivery. Never promise guaranteed sales/results anywhere on the site; use honest wording like "more enquiries, more bookings, more trust."

## Pages and sections
1. **Top announcement strip** — thin cyan strip with scrolling offers/services marquee.
2. **Header** — floating pill header: logo left, center nav inside a darker inner pill (Home, Services, Tools, Packs, Blog, Contact), active item highlighted cyan, right side currency selector pill (PKR/USD), cart icon, chat icon, solid cyan Login pill button.
3. **Hero** — two columns: left small outlined badge pill, huge bold headline with cyan highlighted words, gray subtext, cyan WhatsApp CTA + dark outlined secondary CTA, avatar initials with rating/social-proof text. Right side: dashed orbit circle with floating social/tool icons, a "Deal of the Day" dark card, floating badges (Instant Delivery, orders count, discount).
4. **Scrolling marquee strip** of services/tools names.
5. **Trust/stats bar** — 4 columns in a dark rounded card with cyan icons.
6. **Services section** — cards for the 5 services above, each with icon, problem-first description (the client's problem, then our solution), and a "Get Free Audit" / WhatsApp CTA.
7. **Tools store section** — this agency also sells premium tools/subscriptions. Category filter chips (All Tools highlighted cyan, others dark outlined), search field, product grid (4 columns desktop, 2 columns mobile). Each card: dark rounded card, product image on top with cyan "Buy Now" button overlaid, wishlist heart, red LIVE badge and red discount badge, small cyan category label, bold white title, star rating + review count, stock-progress bar, cyan price with gray strikethrough original price, two buttons — outlined "View Details" and solid cyan add-to-cart. Tools to list as sample products: ChatGPT Plus, Claude Pro, Canva Pro, SEMrush, CapCut Pro, ElevenLabs, Netflix, Spotify, YouTube Premium, Grammarly, Notion, Midjourney. Prices in PKR with USD toggle. Delivery via WhatsApp, payment EasyPaisa/JazzCash/bank. Add a clear note that tools are delivered after payment confirmation on WhatsApp. Do not write anything that violates any tool's terms; keep wording as "premium access / subscription service" and let the owner edit final wording.
8. **Packs section** — bundle packs combining services + tools, with pricing cards (Starter / Growth / Premium style), most-popular highlighted.
9. **Pricing section** — Starter Rs 30,000/mo ($149), Growth Rs 60,000/mo ($299), Premium Rs 120,000/mo ($499), PKR/USD toggle, 50% advance note.
10. **Portfolio / before-after section** — example scenarios only, clearly labelled "example", never fake proof or guarantees.
11. **Testimonials, FAQ, Blog preview, Contact section** with WhatsApp button, email, location, hours, and a contact form.
12. **Footer** — dark footer: logo + short description + social icons (Facebook, Instagram, YouTube, TikTok, LinkedIn, Pinterest), link columns (Quick Links, Services, Support), contact info, bottom bar with copyright and payment badges (EasyPaisa, JazzCash, bank).

## Login / account system (must include)
- **Login page** at /login: same floating pill header over a dark background with soft cyan glow and stars/grid. Centered dark translucent rounded card, logo mark in a dark rounded square overlapping the top edge, welcome heading, gray subtext. Fields: Email (envelope icon), Password (lock icon + show/hide eye), simple math security question (e.g. "8 - 1 = ?") with answer field and dashed border. "Keep me signed in" checkbox, cyan "Forgot password?" link, large full-width cyan gradient "Sign in" button, "Create an account" link below, small "Encrypted session / Protected access" trust text under the card.
- **Signup page**, forgot-password flow, and after login a **customer dashboard**: my orders, my tools/subscriptions with expiry dates, downloads, support tickets, profile settings.
- **Admin panel**: manage tools/products, prices, packs, orders, users, blog posts, and site settings. Protect admin routes; only admin role can open them.
- Use secure password hashing, sessions/JWT, input validation, and rate limiting on login. Never store plain passwords.

## Mobile / app-like experience (very important)
- Simplified header: logo left, cart + hamburger right; desktop nav hidden.
- Centered hero text, full-width search pill with cyan search button, horizontally scrolling category chips, 2-column product cards.
- **App-style floating bottom navigation bar**: dark rounded pill with Home, Tools, Packs, Orders, Login icons/labels, active tab highlighted cyan. Only on mobile, not desktop.
- Floating cyan Support Chat pill with LIVE badge bottom-right, recent-purchase toast bottom-left, timed deal popup with countdown, price, and cyan CTA (dismissible, does not repeat aggressively).

## Technical requirements
- Fully responsive, mobile-first, fast loading, SEO-ready (title/meta/OG tags per page, semantic HTML, alt text, sitemap).
- Clean, organized code with reusable components; tell me how to change logo, colors, prices, tools, and contact details in one config file.
- Cart with add/remove, quantity, total in PKR/USD, checkout via WhatsApp order message (name, items, total) plus EasyPaisa/JazzCash instructions page.
- No fake reviews, fake counters, or guaranteed-result claims — use clearly editable placeholder numbers.
- Accessibility: readable contrast, focus states, labels on all inputs.

## Deliverable
Build the complete working website with all pages above, then give me: (1) how to run it, (2) how to deploy it on Hostinger/shared hosting or a VPS, (3) default admin login instructions to change immediately, and (4) where to edit prices, tools, and contact details.

## FINAL TEMPLATE UPDATE (2026-12-13, supersedes dark-only theme above)
- Logo in header/footer must be SMALL, same proportion as reference premium tools store: small A mark + small two-line AVANORA (cyan) / DIGITALS (blue) wordmark at left of floating pill navigation. Never big, never black text.
- Navigation: thin announcement strip with scrolling offer on top, floating rounded pill header, center nav inside darker inner pill (Home, Tools, Packs, Blog, Contact, More) active item cyan, right side currency pill (USD/PKR), cart icon, chat icon, solid cyan Login pill button.
- Top hero: glassy cyan-blue glassmorphism, frosted glass cards, glossy shine.
- Below hero: clean WHITE background sections, dark navy text, cyan-blue accents, services/tools/pricing cards on white.
- Footer: dark navy, small logo, description, social icons, Quick Links / Services / Support / Contact columns, copyright + payment badges.
- Mobile: small logo left, cart + hamburger right, centered hero, search pill, 2-column tool cards, floating bottom navigation Home / Tools / Packs / Orders / Login, active tab cyan.
- Final template reference image: Avanora final template mockup (desktop + mobile) approved style; sample numbers/prices in mockup are placeholders only.

## LATEST REQUIREMENTS (2026-12-13)
- Premium bold modern font throughout, no cheap/default font look. Headings heavy, body clean.
- Logo exactly variant 03, small in header/footer/mobile, AVANORA cyan italic bold, DIGITALS blue italic bold, geometric A cyan-to-blue.
- Location selector in navigation: Pakistan = PKR, US/UK/UAE/Canada = USD, all prices auto-update.
- Pages: Home, Services, Tools, Packs, Pricing, Image Posts, Blog, Reels, Long Videos, Screenshots/Results, Contact, Login, Admin. All attached, no dead links.
- Admin panel: social links attach/edit, image upload, reference image as link (URL), descriptions/titles/prices edit, posts/blog/reels/long videos/screenshots add by upload or link, deal timer/offer edit, reviews approval. Static preview edits browser-only; secure permanent admin needs backend hosting.
- Screenshots page + homepage trust section, only real screenshots, placeholder frames until uploaded.
- Live countdown timer in announcement strip and Deal of the Day glass card.
- Reviews section with Write a Review button opening form: name, business, service/tool, star rating, review text, optional photo/screenshot upload or image link; pending admin approval; no fake reviews.
- Tools/packs cards must contain images. Sharp bright white text on blue/navy pill navigation. Glassy cyan-blue hero, white background below, mobile bottom navigation Home Tools Packs Orders Login.
