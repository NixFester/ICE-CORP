# ICE Corp — Ecosystem Bridging Web App Master Plan (`plan.md`)

## 1. Project Vision & "Bridging" Architecture
**ICE Corp** is a centralized digital hub (**Super-Portal**) under **International Creatives Exchange (ICE)**, founded by **Atta Ul Karim**.

Rather than rebuilding existing live sub-brand websites from scratch, ICE Corp operates on a **Hub-and-Spoke Bridging Model**:
1. **Public Ecosystem Bridge:** Unifies all active ICE platforms into one bilingual (`ID | EN`, defaulting to **Bahasa Indonesia**) interface. Outbound CTAs (`↗`) send visitors directly to live external platforms, while native in-app triggers (`→`) capture commercial bookings, catalog submissions, and inquiries inside ICE Corp.
2. **Digital Agency & B2B Storefront:** Sells ICE Corp's commercial tech and creative services—Website & App Development (5-Working-Day SLA), Social Media Agency, Stock Inventory/ERP, and iPOS.
3. **Internal Commission Engine:** Tracks closed revenue across all units using a fixed **35% / 30% / 35%** split ledger.

---

## 2. Ecosystem Bridging Matrix (Live Domains + New Modules)

| Pillar / Sub-Brand | Live External URL (`↗`) | Native Bridging & Commercial Features Inside ICE Corp (`→`) |
| :--- | :--- | :--- |
| **ICE (Parent Hub)** | `https://ice.or.id` | Institutional partnerships, ministry collaborations, and ecosystem overview. |
| **TradeIndonesia** | `https://tradeindonesia.co.id` | • **Catalog Cover Submission:** Upload & curation workflow for businesses applying to the official TradeIndonesia catalog book.<br>• **Portal Ad Placement:** Booking slot for paid advertorial articles and promotional videos. |
| **PAKINDO** | `https://pakistanindonesia.com` | • **Foreign Legal Consultant (WNA):** Consultation booking for Visa, KITAS/KITAP, PT PMA, and business licensing.<br>• **20 Indonesia Tourism Destinations:** Curated showcase of 20 Indonesian destinations with tour inquiry forms.<br>• **Pakistan Apparel & Accessories Store:** Mini e-commerce catalog for Pakistani clothing (Shalwar Kameez, Kurta, Sherwani) & accessories. |
| **1Langkah** | `https://1langkah.com` | • **Customizable Training Portal:** Dynamic course catalog where admins tailor syllabus, descriptions, and schedules for schools, universities, or corporate clients. |
| **Negeri Kami** | `https://negerikami.id` | • **38-Province Dance Booking:** Traditional dance performance catalog covering all 38 Indonesian provinces with event quotation forms.<br>• **Traditional Attire & Accessories Rental:** Costume rental catalog with date availability and sizing selection. |
| **Tutur Bangsa** | `https://tuturbangsa.com` | • **Provincial / City Roadshow:** Booking form for local governments, campuses, and communities to invite Tutur Bangsa.<br>• **Book Review (Bedah Buku):** Event scheduling and book submission portal. |
| **Bakti Merah Putih** | `https://baktimerahputih.id` | • **Social & CSR Bridge:** Humanitarian campaign overview and CSR/community partnership inquiry form. |
| **Indonesia Creative Awards** | `https://indonesiaawards.id` | • **Awards Bridge:** Nominee information and event sponsorship inquiries. |
| **Atta Ul Karim** | `https://attaulkarim.id` | • **Executive Personal Hub:** Founder profile, awards timeline, press kit, and speaking/collaboration booking. |

---

## 3. ICE Corp Digital Agency Specifications

### A. Website & Application Development Catalog
Filterable service catalog organized across two dimensions:
* **By Platform Type:** Personal Website, UMKM, Company Profile (Compro), E-Commerce, Corporate, News Portal, Mobile Apps, Marketplace, and LMS.
* **By Industry Blueprint:** School (*Sekolah*), Foundation (*Yayasan*), Clinic (*Klinik*), Barbershop, Laundry, Clothing Store (*Toko Baju*), and Electronics Store (*Toko Elektronik*).

### B. Standardized Service Tiers (Bronze, Silver, Platinum)

| Specification | Bronze (Starter) | Silver (Business) | Platinum (Enterprise) |
| :--- | :--- | :--- | :--- |
| **Target Clients** | Personal, UMKM, Laundry, Barbershop | Compro, School, Foundation, Retail Store | Corporate, Large E-Commerce, LMS, News Portal |
| **Turnaround SLA** | **5 Working Days** *(post-onboarding form)* | **5–7 Working Days** | Custom (14–30 Working Days) |
| **Page / Module Scope** | 1–5 Pages (Landing / Profile) | Up to 15 Pages + Blog/Product Catalog | Unlimited Pages + Custom Features |
| **Core Integrations** | WhatsApp Button, Google Maps, Basic SEO | Booking Form, Payment Gateway / Shipping | Custom API, ERP / iPOS Sync, Multi-language |

### C. 5-Working-Day SLA & Company Requirements Onboarding Form
To guarantee the **5-working-day delivery promise**, clients submit a mandatory **Company Requirements Form** (*Form Kebutuhan Isi Perusahaan*) before the countdown begins:
1. **Company Identity:** Business name, preferred domain, logo file, brand color preferences.
2. **Business Content:** Company profile, vision/mission, list of products/services with pricing and photos.
3. **Contact & References:** Address, WhatsApp/social media handles, and 2–3 reference URLs.
4. **5-Day Execution Timeline:**
   * **Day 1:** Form verification, domain/hosting setup, industry template initialization.
   * **Day 2–3:** UI customization, content population, core integration setup.
   * **Day 4:** Quality Assurance (mobile responsiveness, speed, SEO basics) & client staging preview.
   * **Day 5:** Final revisions, admin credential handover, and Go-Live.

### D. Additional B2B Digital Solutions
* **Social Media Agency:** Monthly content production (Feeds, Reels, TikTok) and paid ad management (Meta/Google Ads).
* **Stock Inventory / ERP:** Multi-warehouse inventory tracking, procurement, sales, and financial reporting demo requests.
* **iPOS (Point of Sale):** Cashier system for retail, F&B, clinics, and barbershops with QRIS support and real-time stock sync.

---

## 4. Internal Commission & Revenue Split Rules (Back-Office)

Every paid project or commercial booking inside ICE Corp is automatically allocated across three internal ledger buckets:

| Allocation Bucket | Percentage | Operational Rule |
| :--- | :---: | :--- |
| **Bawa Tamu (Sales / Referral)** | **35%** | Paid to the person or partner who sourced and closed the client. |
| **Gak Bawa Tamu (Production Team)** | **30%** | Distributed to the execution team (developers, designers, project ops). |
| **Petty Cash (Company Operations)** | **35%** | Retained for server infrastructure, tools, marketing, and operational reserves. |
| **Total** | **100%** | Calculated automatically per paid invoice in the Admin Ledger. |

---

## 5. Design System & Localization Standards
* **Language Strategy:** Bilingual (**Bahasa Indonesia** as primary default + **English** toggle with `localStorage` persistence).
* **Visual Identity (Neo-Swiss Editorial Monograph):**
  * **Canvas:** Warm Alabaster (`#F6F4EF`) paired with Deep Obsidian (`#121316`) high-contrast bands and crisp `1px` architectural grid borders (`#DDD9CE`).
  * **Accents:** Executive Amber (`#C87D20`) and Crimson (`#B9