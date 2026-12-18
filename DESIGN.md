# ICE Corp — Design System & Pattern Guide (`DESIGN.md`)

> **Reference Audit:** `https://ice.or.id/` & `https://ice.or.id/struktur-organisasi/`  
> **Viewports Audited:** `1440×900` Desktop (total height `6,040px`) & `390×844` Mobile (total height `9,745px`, `0px` horizontal overflow)  
> **Reference Stack:** WordPress + GeneratePress child theme (`ice-generatepress-child`) + Elementor flexbox/grid containers + custom `icps-*` & `icem-*` modules  
> **Target Codebase:** ICE Corp Hub (`index.html`, `styles.css`, `shared.js`)

---

## 1. Captured Reference Screenshots

All visual captures from the live audit are stored in [`assets/audit/`](assets/audit/):

| Capture | Viewport | Page / Section | File |
|---|---|---|---|
| Desktop Full Page | `1440×900` (`6,040px` tall) | `https://ice.or.id/` complete scroll | [`assets/audit/ice-1440-full.png`](assets/audit/ice-1440-full.png) |
| Desktop Hero & Header | `1440×900` | Topbar, main nav, asymmetric hero, 6-logo bar | [`assets/audit/ice-1440-hero.png`](assets/audit/ice-1440-hero.png) |
| Desktop Programs Grid | `1440×900` | 6 split horizontal program cards | [`assets/audit/ice-1440-programs.png`](assets/audit/ice-1440-programs.png) |
| Desktop Methodology & Partners | `1440×900` | 4-pillar hard-shadow cards & strategic partners | [`assets/audit/ice-1440-methodology.png`](assets/audit/ice-1440-methodology.png) |
| Desktop Struktur Organisasi | `1440×900` | `https://ice.or.id/struktur-organisasi/` dark-gold directory | [`assets/audit/ice-1440-struktur-organisasi.png`](assets/audit/ice-1440-struktur-organisasi.png) |
| Mobile Full Page | `390×844` (`9,745px` tall) | `https://ice.or.id/` complete mobile scroll | [`assets/audit/ice-390-full.png`](assets/audit/ice-390-full.png) |
| Mobile Hero & Compact Header | `390×844` | Compact topbar, 4-square drawer trigger, visual-first hero | [`assets/audit/ice-390-hero.png`](assets/audit/ice-390-hero.png) |

---

## 2. Visual Hierarchy & Band Cadence (`1440px` vs `390px`)

### A. Homepage 10-Band Structure (Desktop `1440×900`, Top-to-Bottom)

1. **Dual-Tier Sticky Header (`#ice-masthead`, `120px` static → `66px` sticky):**
   - **Utility Topbar (`.ice-topbar`, `34px`, `#151515`):** WhatsApp (`6285718041993`), hours (`Senin - Jumat: 09.00 - 17.00 WIB`), `ID | EN` toggle (active `ID` in `#d6b56e`), and 5 gold social icon links.
   - **Main Nav Bar (`.ice-header__main`, `84px` static / `66px` sticky, `#ffffff`):** Left ICE mark + wordmark; center 7 links (`HOME`, `ABOUT ICE ▾`, `PROGRAMS ▾`, `PARTNERSHIPS ▾`, `GALLERY`, `ARTICLES`, `CONTACT`); right gold pill CTA (`Partner with Us`). Anchored by a **2px gold gradient bottom border**. On scroll, topbar scrolls away and `.ice-header__main` locks fixed with `--ice-shadow-sticky`.
2. **Asymmetric Hero (`top: 120px`, `510px`):**
   - Subtle geometric triangle texture (`gplaypattern.webp`) over `#f8f8f8`.
   - Left (~44%): Gold eyebrow (`KOLABORASI KREATIF INTERNASIONAL`), editorial serif H2 (`Membangun Indonesia Melalui Kolaborasi`), muted body paragraph, 2 side-by-side rectangular buttons (`5px` radius: primary gold `#c5a059` + dark `#363636`).
   - Right (~56%): Rounded interactive showcase slider (`digi-hero-slider`) with circular `63×63px` play button, slide captions, and nav arrows.
3. **Program Logo Strip (`top: 630px`, `276px`, `padding: 55px 0`):**
   - Continues geometric texture; centered caption above a 6-logo monochrome/grayscale row (Trade Indonesia, Tutur Bangsa, Negeri Kami.id, 1Langkah, ICA, Pakindo).
4. **About ICE / Founder Collage (`top: 906px`, `668px`, `#ffffff`, `padding: 88px 0 0`):**
   - Left: Multi-layered collage (cultural photo, warm cream `90% Fokus Aksi Nyata` stat card, gold vertical `6 Program Unggulan` badge, white-bordered founder portrait).
   - Right: Gold eyebrow (`TENTANG ICE`), bold sans-serif heading (`Wujud Rasa Syukur Untuk Kemajuan Indonesia.`), intro copy, 2×3 circular-gold checkmark list, handwritten signature, and `Atta Ul Karim / Founder & Global Head` credit.
5. **6 Featured Programs Grid (`top: 1573px`, `1527px`, `#ffffff` + batik `bg_ice.webp` at `0.15` opacity):**
   - Centered header block with gold eyebrow + short horizontal rule accent, bold heading, `max-width: 680px` lead copy.
   - 2-column grid (`repeat(2, 1fr)`, `651.5px` tracks, `gap: 40px 21px`) of split horizontal cards (`.icps-card`, `height: 280px`): overlapping white left panel (`border-radius: 28px`, `padding: 32px`) with logo, top-right gold category badge, summary, and pill outline CTA (`Selengkapnya →`) + right visual card (`border-radius: 18px`).
6. **Dark Textured Interstitial Band (`top: 3100px`, `247px`, `#0a0a0a` + batik `bg_ice.webp` at `0.14` opacity):**
   - Dark visual rhythm separator between light program cards and light methodology section (hosts mobile-only festival banner copy).
7. **"Cara Kami Bekerja" — 4-Pillar Methodology (`top: 3347px`, `778px`, `#ffffff` + batik `bg_ice.webp` at `0.27` opacity, `padding: 140px 0`):**
   - Left (~35%): Eyebrow, editorial serif display heading (`Terstruktur. Tapi Tetap Manusiawi`), description, dark navy CTA (`#0f172a`, `border-radius: 8px`).
   - Right (~65%): 2×2 grid of tactile white cards (`.icps-feature-card`, `border-radius: 16px`, `padding: 35px 30px`, `border: 1px solid #ebebeb`, **hard-offset shadow `6px 6px 0px #b0b0b0`**) with gold outline icons (`#c59d5f`).
8. **Strategic Partners Carousel (`top: 4126px`, `378px`, `#ffffff`, `padding: 80px 0`):**
   - Centered gold heading (`#c5a059`), single-line subtitle, horizontal partner logo slider.
9. **Latest News & Articles Dark Band (`top: 4504px`, `982px`, `#000000` + batik `bg_ice.webp` at `0.18` opacity, `padding: 140px 0`):**
   - Centered gold eyebrow + white heading + muted gray lead.
   - 3-column Owl Carousel of full-bleed photo cards (`.icps-article-card`, `435×320px`, `border-radius: 7px`) with dark bottom gradient vignette, gold tag pill, bold white headline (`20px`), and dot pagination.
10. **Dark Batik Footer (`#ice-colophon`, `top: 5486px`, `554px`, `#151515` + batik overlay `rgba(21,21,21,0.92)`):**
    - Top **2px gold gradient border**.
    - 4 equal columns (`repeat(4, 297px)`, `gap: 48px`, `padding: 0 16px`): Brand + 5 dark circular social buttons, `Explore`, `Featured Programs`, `Get In Touch` (titles use a `28px × 2px` gold bar over a full-width `rgba(255,255,255,0.12)` divider).
    - Bottom copyright bar (`75px`, `rgba(0,0,0,0.30)`) + floating `44×44px` circular gold back-to-top button.

### B. Responsive Delta Table (`1440px` Desktop vs. `390px` Mobile)

| Element / Section | Desktop (`1440×900`) | Mobile (`390×844`) |
|---|---|---|
| **Document Height** | `6,040px` | `9,745px` (`0px` horizontal overflow) |
| **Header Height** | `120px` (`34px` topbar + `84px` main); sticky `66px` | `96px` (`30px` compact topbar + `66px` main); hours hidden |
| **Navigation & CTA** | 7 horizontal links + gold pill CTA | Hidden; replaced by `48×48px` 4-square grid toggle opening `#151515` slide-over drawer |
| **Hero Layout & Order** | 2-column split (Text Left, Slider Right) | **Visual-first stack:** Portrait slider top; text + stacked full-width CTAs (`310×59px`) below |
| **Hero Headline** | `"Times New Roman"`, `55px` / `600` / `lh 64px` | Switches to `Archivo, sans-serif`, `28px` / `800` / `lh 33.6px` |
| **Base Body Copy** | `16px` (`lh 25.6px`) | `15px` (`lh 24px`); Hero lead `18px → 14px` |
| **About / Founder** | 2-col split, `padding: 88px 0 0`, H2 `42px`, 2×3 checklist | Vertical stack (`padding: 0`), H2 `23px`, 1-col checklist |
| **6 Programs Cards** | 2-col grid, horizontal split (`height: 280px`, panel `radius: 28px`, `padding: 32px`), H2 `44px` | 1-col stack (`366px`), `flex-direction: column-reverse` (image top, panel bottom, `height: 503px`, `radius: 20px`, `padding: 24px 20px`), full-width CTA, H2 `24px` |
| **Cara Kami Bekerja** | 2-col + 2×2 grid, `padding: 140px 0`, serif H2 `45px`, card `padding: 35px 30px`, H3 `22px` | 1-col stack (`padding: 20px 0`, `0 20px` outer), serif H2 `33px`, card `padding: 25px 20px`, H3 `20px` (retains `6px 6px 0px #b0b0b0`) |
| **Mitra Strategis** | `padding: 80px 0`, H2 `29px`, sub `16px` | `padding: 44px 0 55px`, H2 `20px`, sub `13px` |
| **Berita & Artikel** | `padding: 140px 0`, H2 `35px`, 3-col carousel | `padding: 50px 0 80px`, H2 `26px`, 1-col swipe carousel |
| **Footer** | 4-col grid (`297px × 4`, `gap: 48px`, `554px` tall) | 1-col stack (`358px`, `gap: 32px`, `1,431px` tall) |

---

## 3. Color Palette & Brand Token Mapping (`ice.or.id` → `ICE.CORP`)

### A. `ice.or.id` Audited Palette & `:root` Tokens

| Token / Usage | Hex / Value | Role on `https://ice.or.id/` |
|---|---|---|
| `--ice-primary` | `#151515` | Topbar, footer, mobile drawer, header pill CTA text |
| `--ice-accent` | `#d6b56e` | Primary gold (header CTA pill, active nav/language, topbar icons, back-to-top) |
| `--ice-accent-dark` | `#c2a259` | Darker gold gradient stop & hover state |
| `--ice-accent-light` | `#e5d0a1` | Soft gold highlight |
| `--icps-st-sub-color` / `--icps-feat-gold` | `#c59d5f` / `#c5a059` | Antique gold for eyebrows, badges, hero primary button, feature icons, partner H2 |
| `--ice-white` / `--ice-content-bg` | `#ffffff` | Card panels & clean white sections |
| `--ice-light` | `#f8f8f8` | Default light canvas beneath geometric pattern |
| `--ice-title` | `#041b16` | Deep forest-black heading & desktop nav text |
| `--ice-body` | `#6e7676` | Default muted slate body copy |
| `--ice-gray` | `#666666` | Section description paragraphs |
| `--ice-gray-light` | `#999999` | Subtle captions / tertiary labels |
| `--ice-border` | `#e7e7e7` / `#ebebeb` | Card & section hairlines |
| `--icps-feat-shadow` | `#b0b0b0` | Hard-offset card drop shadow (`6px 6px 0px #b0b0b0`) |
| Dark Interstitial / News / Org Directory | `#0a0a0a` / `#000000` / `#0d0d0c` | High-contrast dark editorial bands & `Struktur Organisasi` canvas |
| Dark Navy / Charcoal CTAs | `#0f172a` / `#363636` | Methodology CTA (`#0f172a`), Hero secondary CTA (`#363636`) |
| `--ice-footer-overlay` | `rgba(21, 21, 21, 0.92)` | Footer batik texture scrim |
| `--ice-footer-color` | `rgba(255, 255, 255, 0.78)` | Soft white copy on dark surfaces |
| **Signature Gradient Border** | `linear-gradient(90deg, transparent 0%, #d6b56e 20%, #c2a259 50%, #d6b56e 80%, transparent 100%)` | 2px hairline under `.ice-header__main` and above `#ice-colophon` |

### B. Semantic Bridge (`ice.or.id` → `styles.css` ICE.CORP Tokens)

`ICE.CORP` keeps `ice.or.id`'s deep ink (`#041B16`), clean light/dark cadence, and container geometry (`1364px`), while translating gold accents into the `ICE.CORP` olive–teal–cyan–vermilion brand triad defined in [`styles.css`](styles.css):

| Semantic Role | `ice.or.id` Reference | `ICE.CORP` Token (`styles.css`) | Hex / Value |
|---|---|---|---|
| Deep Ink / Headings | `--ice-title` (`#041b16`) | `--ink` | `#041B16` |
| Light Canvas | `--ice-light` (`#f8f8f8`) | `--bg-canvas` | `#F4F7F7` |
| Card Surface | `--ice-white` (`#ffffff`) | `--bg-surface` | `#FFFFFF` |
| Dark Band Surface | `#0a0a0a` / `#0d0d0c` | `--bg-dark` / `--bg-dark-elev` | `#0E1A1D` / `#152529` |
| Topbar Surface | `--ice-primary` (`#151515`) | `--bg-topbar` | `#131B1C` |
| Primary Brand Action | `#c5a059` / `#c59d5f` | `--brand-teal` / `--brand-teal-mid` | `#296F7B` / `#1E8D91` |
| High-Energy Pill / Highlight | `--ice-accent` (`#d6b56e`) | `--brand-cyan` | `#00D1F2` |
| Heritage / Olive Anchor | `--ice-accent-dark` (`#c2a259`) | `--brand-olive` | `#3F442D` |
| Executive / Alert Accent | Red play pulse / badge | `--brand-red` | `#E02A14` |
| Signature Gradient Line | Gold 2px fade rule | `--brand-line-gradient` | `linear-gradient(90deg, transparent 0%, #3F442D 12%, #E02A14 26%, #296F7B 55%, #00D1F2 85%, transparent 100%)` |

---

## 4. Typography System & Responsive Scale

### Font Stack & Pitfall Prevention
- **UI & Geometric Headings:** `'Archivo'` (plus `'Plus Jakarta Sans'` for body readability and `'JetBrains Mono'` for eyebrows/metrics in `ICE.CORP`).
  - *Implementation Note:* On `ice.or.id`, `@font-face` for `Archivo` only calls `local("Archivo")`, causing `document.fonts` errors and system font fallback when not installed locally. `ICE.CORP` avoids this by loading `Archivo`, `Plus Jakarta Sans`, and `JetBrains Mono` directly via Google Fonts in [`index.html`](index.html).
- **Editorial Serif Display Contrast (Optional Desktop Accent):** `ice.or.id` pairs geometric sans UI with `"Times New Roman", sans-serif` on major desktop display headlines (`Hero H2` at `55px`, `Cara Kami Bekerja H2` at `45px`), switching back to `Archivo` (`28px / 800`) on mobile hero for legibility.

### Computed Type Scale (`1440px` Desktop → `390px` Mobile)

| Element | Font Family | `1440px` Size / Weight | `1440px` Line-Height / Tracking | `390px` Mobile Override | Color |
|---|---|---|---|---|---|
| `body` | `Archivo, sans-serif` | `16px` / `500` | `1.6` (`25.6px`) / `normal` | `15px` (`24px`) | `#6e7676` |
| Topbar links | `Archivo, sans-serif` | `12px` / `500` (`ID`: `700`) | `1.6` (`19.2px`) / `normal` | `12px` (hours hidden) | `#ffffff` / `#d6b56e` |
| Desktop Nav | `Archivo, sans-serif` | `16px` / `600` | `1.6` (`25.6px`) / `-0.02em` | Hidden (drawer menu) | `#041b16` |
| Header CTA | `Archivo, sans-serif` | `14px` / `600` | `1.0` (`14px`) / `-0.02em` | Hidden | `#151515` |
| Hero Eyebrow | `Archivo, sans-serif` | `15px` / `700` | `1.0` (`15px`) / `-0.02em` | `12px` | `#c5a059` |
| Hero Display H2 | `"Times New Roman"` (desktop) / `Archivo` (mobile) | `55px` / `600` | `1.16` (`64px`) / `-0.02em` | **`Archivo` `28px` / `800` / `33.6px`** | `#363636` |
| Hero Lead Copy | `Archivo, sans-serif` | `18px` / `500` | `1.6` (`28.8px`) / `normal` | `14px` (`22.4px`) | `#6e7676` |
| Section Eyebrows | `Archivo, sans-serif` | `14px` / `600–700` | `1.0` / `1px` or `-0.02em` (caps) | `12px` | `#c59d5f` / `#c5a059` |
| About H2 | `Archivo, sans-serif` | `42px` / `800` | `1.2` (`50.4px`) / `-0.02em` | `23px` | `#333333` |
| Programs H2 | `Archivo, sans-serif` | `44px` / `700` | `1.15` (`50.6px`) / `-0.01em` | `24px` | `#1a1a1a` |
| Methodology H2 | `"Times New Roman"` | `45px` / `800` | `1.0` (`45px`) / `-0.02em` | `33px` | `#041b16` |
| Partners H2 | `Archivo, sans-serif` | `29px` / `700` | `1.0` / `-0.02em` | `20px` | `#c5a059` |
| News H2 | `Archivo, sans-serif` | `35px` / `700` | `1.0` / `-0.02em` | `26px` | `#ffffff` |
| Org Page H1 | `Archivo, sans-serif` | `52px` / `700` | `~1.15` | Scaled down | `#ffffff` + gold |
| Feature Card H3 | `Archivo, sans-serif` | `22px` / `700` | `1.3` (`28.6px`) / `-0.02em` | `20px` | `#333333` |
| Article Card H3 | `Archivo, sans-serif` | `20px` / `700` | `1.3` (`26px`) / `-0.02em` | Scaled in 1-col | `#ffffff` |
| Program Badge | `Archivo, sans-serif` | `10px` / `700` | `normal` / `1px` (uppercase) | `10px` | `#ffffff` on `#c5a059` |
| Footer Heading | `Archivo, sans-serif` | `18px` / `700` | `1.15` (`20.7px`) / `-0.02em` | `18px` | `#ffffff` |

---

## 5. Spacing, Grid, Radius & Elevation System

### Container & Spacing Scale
- **Main Container:** `max-width: 1364px` (`--ice-container: 1364px`, `--container: 1364px` in `styles.css`). Narrow / Org Directory container: `860px` / `1120px`.
- **Base `:root` Spacing Tokens:** `4px` (`3xs`), `8px` (`2xs`), `12px` (`xs`), `16px` (`sm`), `24px` (`md`), `32px` (`lg`), `48px` (`xl`), `64px` (`2xl`), `80px` (`3xl`).
- **Section Padding Rhythm:**
  - Compact strips (Logo bar / Partners): `55px 0` / `80px 0` desktop → `44px 0 55px` mobile.
  - Major content bands (Programs / Methodology / News): `120px 0 77px` and `140px 0` desktop → `20px 0` to `50px 0 80px` mobile.
- **Grid Tracks & Gaps:**
  - Programs Grid: `grid-template-columns: repeat(2, 1fr)`, `gap: 40px 21px`.
  - Methodology Grid: `2×2` (`412px` cards).
  - Footer Grid: `repeat(4, 297px)` desktop (`gap: 48px`, `padding: 0 16px`) → `1fr` (`gap: 32px`) mobile.

### Border-Radius & Elevation Tokens
- **Radii:**
  - `5px`: Hero rectangular CTAs (`padding: 15px`).
  - `6px`: Category badges (`padding: 4px 10px`), small UI buttons.
  - `7px–8px`: Dark article cards (`7px`), dark navy CTA (`8px`, `padding: 12px 28px`).
  - `16px`: Feature methodology cards (`padding: 35px 30px`).
  - `18px`: Program media thumbnail (`box-shadow: 0 8px 32px rgba(0, 0, 0, 0.16)`).
  - `20px–28px`: Org Directory cards (`20px`), Org portraits (`24px`), Program white overlap panels (`28px` desktop → `20px` mobile).
  - `999px` (`25px+`): Header CTA pill (`padding: 10px 22px`), Program outline CTA (`Selengkapnya →`, `padding: 10px 16px`), Org role & bio pills.
- **Elevation & Shadows:**
  - Soft scale: `sm` (`0 1px 2px rgba(15,23,42,0.04)`), `base` (`0 4px 16px rgba(15,23,42,0.08)`), `sticky` (`0 6px 20px rgba(15,23,42,0.10)`), `lg` (`0 12px 32px rgba(15,23,42,0.12)`).
  - Program split panel: `0 4px 24px rgba(0, 0, 0, 0.08)`.
  - **Signature Hard-Offset Shadow (Methodology Cards):** `6px 6px 0px #b0b0b0` paired with `1px solid #ebebeb`.

---

## 6. Reusable UI Patterns for `ICE.CORP`

1. **Dual-Tier Sticky Header + 2px Gradient Accent Rule:**
   - Keep the utility topbar (`34px` dark strip with WhatsApp, hours, `ID | EN`, social links) separate from the main nav (`84px → 66px` white sticky bar), bordered below by a full-width `2px` center-weighted gradient line. On mobile (`≤ 768px`), replace nav links + pill CTA with a `48×48px` 4-square grid toggle opening a dark `#151515` drawer.
2. **Alternating Band Cadence & Subtle Watermark Textures:**
   - Alternate light geometric canvas (`#f8f8f8` / `#F4F7F7`), pure white (`#FFFFFF` + optional `0.15–0.27` opacity motif watermark), and deep obsidian (`#0E1A1D` / `#0a0a0a` / `#0d0d0c`) bands so long multi-module pages stay scannable.
3. **Overlapping Split-Panel Ecosystem Card:**
   - Desktop: `280px` horizontal card where a rounded white content panel (`border-radius: 28px`, `padding: 32px`) overlaps a rounded visual thumbnail (`border-radius: 18px`), housing a top-right category badge + logo + 2-line copy + pill outline CTA (`Selengkapnya →`).
   - Mobile: Switches to `flex-direction: column-reverse` (visual top, `20px`-radius white panel bottom, full-width button).
4. **Hard-Offset 2×2 Methodology / SLA Feature Cards:**
   - Use `border: 1px solid #ebebeb`, `border-radius: 16px`, `padding: 35px 30px`, accent outline icon, and `6px 6px 0px #b0b0b0` (or `#B8CCCF` in `ICE.CORP` teal-gray) for high-trust process/SLA steps.
5. **Dark Full-Bleed Vignette Carousel Cards:**
   - `7px` radius photo card with bottom dark gradient overlay, solid accent category pill, and crisp `20px / 700` white headline for articles, event recaps, or agency case studies.
6. **Dark-Mode Tiered Executive Directory (`Struktur Organisasi`):**
   - Adapted directly from `https://ice.or.id/struktur-organisasi/` (`.icem-sec` + `.icem-card--lead`). Uses an obsidian container (`#0d0d0c` / `#0E1A1D`) with numbered tier badges (`01`, `02`), elevated top-bordered leadership cards, `4:5` rounded portraits (`border-radius: 24px`), pill role badges, and horizontal dividers.

---

## 7. Struktur Organisasi — Data & Reusable Component Spec

### A. Canonical Leadership Dataset & Saved Assets

| Tier | Jabatan / Role (`ID` / `EN`) | Nama Lengkap | Workspace Asset Path | Source & Portrait Type |
|---|---|---|---|---|
| `01` — Kepemimpinan Eksekutif | **Founder** | **Atta Ul Karim** | [`assets/img/atta-ul-karim-founder.jpg`](assets/img/atta-ul-karim-founder.jpg) | Uploaded Asset 2 — Studio portrait (dark charcoal backdrop) |
| `01` — Kepemimpinan Eksekutif | **Chief Technical Officer** | **Zaky Afrizal, C. DM** | [`assets/img/zaky-afrizal-cto.png`](assets/img/zaky-afrizal-cto.png) | Uploaded Asset 1 — Transparent cutout PNG (navy suit, blue tie) |

### B. Ready-to-Use Data Structure (for `shared.js` / `index.html`)

```js
const ORG_STRUCTURE = [
  {
    id: 'atta-ul-karim',
    tier: '01',
    name: 'Atta Ul Karim',
    role: { id: 'Founder', en: 'Founder' },
    photo: 'assets/img/atta-ul-karim-founder.jpg',
    photoAlt: {
      id: 'Potret Founder ICE Corp — Atta Ul Karim',
      en: 'Portrait of ICE Corp Founder — Atta Ul Karim'
    },
    profileUrl: 'atta-ul-karim.html',
    externalUrl: 'https://attaulkarim.id'
  },
  {
    id: 'zaky-afrizal',
    tier: '01',
    name: 'Zaky Afrizal, C. DM',
    role: { id: 'Chief Technical Officer', en: 'Chief Technical Officer' },
    photo: 'assets/img/zaky-afrizal-cto.png',
    photoAlt: {
      id: 'Potret Chief Technical Officer ICE Corp — Zaky Afrizal, C. DM',
      en: 'Portrait of ICE Corp Chief Technical Officer — Zaky Afrizal, C. DM'
    },
    profileUrl: '#agency',
    externalUrl: null
  }
];
```

### C. Component Layout & Portrait Normalization Rules

Modeled on `https://ice.or.id/struktur-organisasi/` (`.icem-sec` + `.icem-card--lead`), adapted for seamless integration into `ICE.CORP`:

1. **Section Container (`.org-sec`):**
   - Max-width `1120px` centered inside a dark obsidian band (`#0E1A1D` in `ICE.CORP`, or `#0d0d0c` in `ice.or.id` gold theme), `border-radius: 20px`, `padding: 44px` (`24px 18px` at `390px`), `border: 1px solid rgba(0, 209, 242, 0.14)` (or `rgba(201, 162, 74, 0.14)`).
   - **Section Header:** Numbered badge (`01`, `42×36px`, `border-radius: 9px`), tier title (`Kepemimpinan Eksekutif / Executive Leadership`), subtitle (`Struktur Organisasi ICE Corp`), and extending `1px` hairline rule.
2. **Executive Card Grid (`.org-grid`):**
   - **Desktop (`≥ 769px`):** `display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 28px;`.
   - **Mobile (`≤ 768px` / `390px`):** Stacks to `1fr`, portrait centers above name & role pill.
   - **Card Chrome (`.org-card--lead`):** `display: grid; grid-template-columns: 148px 1fr; gap: 24px; align-items: center; padding: 32px 34px 28px; border-radius: 20px; border: 1px solid rgba(255, 255, 255, 0.12); border-top: 3px solid var(--brand-cyan);` (or `#c9a24a` gold), backed by a subtle top-left corner radial glow over `#152529 → #0E1A1D`.
3. **Portrait Normalization Rule (Mandatory for Mixed Studio JPG + Cutout PNG):**
   - Because `atta-ul-karim-founder.jpg` has a dark charcoal studio background while `zaky-afrizal-cto.png` is a transparent cutout PNG, **every portrait must be wrapped in a fixed `4:5` studio frame** with a shared radial gradient backdrop so both cards look cohesive:

```css
.org-portrait-frame {
  width: 148px;
  aspect-ratio: 4 / 5;
  border-radius: 24px;
  overflow: hidden;
  border: 1.5px solid rgba(0, 209, 242, 0.45); /* or rgba(201, 162, 74, 0.55) */
  background: radial-gradient(circle at 50% 28%, #24363B 0%, #0E1A1D 100%);
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.55), 0 0 40px rgba(0, 209, 242, 0.10);
  flex-shrink: 0;
}

.org-portrait-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 50% 15%;
  display: block;
}
```

4. **Typography & Role Pill inside `.org-card--lead`:**
   - **Name:** `Archivo`, `24px–26px`, weight `800`, `#F2F7F8` (`#FFFFFF`), `letter-spacing: -0.02em`.
   - **Role Pill Badge:** Inline pill (`border-radius: 999px`, `padding: 5px 14px`, `font-size: 11px`, `font-weight: 700`, `letter-spacing: 0.08em`, `text-transform: uppercase`, border `1px solid rgba(0, 209, 242, 0.45)` or `#c9a24a`, text `--brand-cyan` or `#d6b56e`).
   - **Divider & Action:** `1px solid rgba(255, 255, 255, 0.10)` divider followed by concise bio/unit scope and optional pill CTA (`LIHAT PROFIL →`).
