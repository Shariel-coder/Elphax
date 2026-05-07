# Elphas Digital Services — Website

A multi-page static website for **Elphas Kiyai**, a professional digital services provider based in Kampala, Uganda. The site is built entirely with vanilla HTML, CSS, and JavaScript — no frameworks or build tools required.

---

## Pages

| File | Title | Description |
|---|---|---|
| `index-1.html` | Home | Landing page with hero, service cards, testimonials, and a call-to-action |
| `services.html` | Services | Full service catalogue with pricing and WhatsApp order links |
| `about.html` | About | Background, story, and values of Elphas Kiyai |
| `contact.html` | Contact | Contact form and direct WhatsApp / phone links |
| `app.html` | Mobile App | Interactive phone-frame mockup showcasing a mobile app UI |
| `elphas-app.html` | App (PWA Shell) | Mobile-first PWA-style app shell with bottom navigation |
| `workstation.html` | Digital Workstation | Dark-themed, neon-accented creative portfolio / workstation view |

---

## Services & Pricing

| Service | Starting Price |
|---|---|
| CV / Resume Writing | UGX 25,000 |
| Logo Design | UGX 40,000 |
| Posters & Flyers | UGX 20,000 |
| Website Setup | UGX 150,000 |
| Social Media Setup | UGX 30,000 |
| Business Branding | UGX 60,000 |

All orders are placed via **WhatsApp (+256 741 312 864)**. Most services are delivered within 24 hours.

---

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — no frameworks or dependencies
- **Google Fonts** — Playfair Display, DM Sans, Cormorant Garamond, Syne, Space Grotesk, Space Mono, Outfit
- **CSS custom properties** for consistent theming across pages
- **IntersectionObserver** for scroll-reveal animations
- **Canvas API** — animated background in the Workstation page
- **No build step required** — open any `.html` file directly in a browser

---

## Design System

The site uses two distinct visual themes depending on the page:

**Light theme** (Home, Services, About, Contact)
- Background: `#f8f5ef` (warm cream)
- Primary accent: `#0d9488` (teal)
- Headings: `#3d2b1f` (dark brown)
- Fonts: Playfair Display (headings) + DM Sans (body)

**Dark theme** (Workstation, App pages)
- Background: `#050505` / `#000000` (true black)
- Primary accents: Neon green `#00ff88`, teal `#00e5cc`
- Fonts: Space Grotesk + Space Mono (Workstation) / Cormorant Garamond + Syne (App)

---

## Key Features

- **Fully responsive** — mobile hamburger menu with full-screen overlay on all pages
- **Sticky navigation** with scroll-triggered background blur
- **WhatsApp deep links** — every service card links directly to a pre-filled WhatsApp message
- **Phone frame mockup** (`app.html`) — interactive multi-screen mobile app simulation
- **PWA-style shell** (`elphas-app.html`) — bottom tab navigation, status bar, screen transitions
- **Custom animated cursor** (`workstation.html`) — crosshair with neon colour zones
- **Boot screen** (`workstation.html`) — power-on sequence with animated progress log
- **Scroll-reveal animations** on all section cards and content blocks

---

## Getting Started

No installation or build step needed.

```bash
# Clone or download the files, then open any page in a browser
open index-1.html
```

To use as a full site, ensure all HTML files are in the same directory so internal links (`href="services.html"` etc.) resolve correctly.

---

## Contact

**Elphas Kiyai** · Kampala, Uganda
- WhatsApp / Phone: [+256 741 312 864](https://wa.me/256741312864)
- © 2025 Elphas Digital Services
