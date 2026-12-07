# Thrift Fashion Store 

A responsive, single-page web application for sustainable second-hand fashion shopping.

## Project Structure

thrift-fashion-store/
├── index.html          # Main application — all markup, modals, nav, cart drawer
├── style.css           # All styles — variables, layout, components, animations
├── script.js           # All JavaScript — ProductGenerator, Particle4D, ThriftApp, LiveTicker
├── assets/
│   └── README.md       # Notes on CDN used and adding local assets
└── README.md           # This file
```

---

## Quick Start

1. **Clone or download** this repository
2. **Open `index.html`** in any modern browser — no build step, no server required


---

## Features

| Feature | Description |
|---|---|
|  Hero Slider | Swiper-powered full-screen product carousel with fade transitions |
|  Personalised Greeting | First-visit name capture; returns greeting on subsequent visits |
|  Shop & Filters | Search, category, size, condition, price-range, and sort controls |
|  Shopping Cart | Slide-in drawer with quantity controls and live totals |
|  Invoice | Printable invoice modal with itemised breakdown |
|  Eco-Impact Stats | Animated gauges showing sustainability metrics |
|  4D Particles | Interactive particle background responding to mouse and scroll |
|  Live Ticker | Real-time clock, date, and geolocation display |
|  Responsive | Mobile-first, works on all screen sizes |


## File Descriptions

### `index.html`
The single HTML shell. Contains:
- All `<head>` CDN links (fonts, Font Awesome, Swiper, Lenis, Anime.js, Three.js, GSAP)
- Loading screen, first-visit modal, header/nav
- Three view sections: `#view-home`, `#view-shop`, `#view-about`
- Footer, live ticker, product modal, invoice modal, cart drawer, toast container
- Script tags for Swiper and `script.js`

### `style.css`
All CSS in one file, organised by section:
- CSS custom properties (colour palette, spacing, typography, transitions)
- Reset and base styles
- Layout: header, main, footer
- Components: hero slider, product cards, cart drawer, modals, pagination, toasts
- Animations: float3D, particle canvas, loading bar, bump
- Responsive breakpoints

### `script.js`
Four classes, one initialisation call:
- **`ProductGenerator`** — generates 500+ unique product objects procedurally
- **`Particle4D`** — canvas-based 4D particle system with mouse and scroll interaction
- **`LiveTicker`** — real-time clock and geolocation ticker
- **`ThriftApp`** — main controller: routing, hero slider, shop rendering, filters, cart, invoice

**Product schema:**
```json
{
  "id": "TFS-0001",
  "title": "Vintage 70s Oversized Silk Blouse",
  "category": "Tops",
  "price": 45.00,
  "originalPrice": 89.99,
  "discountPercent": 50,
  "size": "M",
  "condition": "Like New",
  "stock": 3,
  "description": "A rare find in excellent condition, sourced from a curated estate sale.",
  "image": "https://picsum.photos/seed/thrift17/1200/800",
  "createdAt": "2025-01-15T10:30:00.000Z"
}
```

**Valid values:**
- `category`: `Tops` | `Outerwear` | `Denim` | `Vintage Dresses` | `Footwear` | `Accessories`
- `size`: `XS` | `S` | `M` | `L` | `XL`
- `condition`: `Like New` | `Excellent` | `Gently Used` | `Vintage`

---

## Browser Support

| Browser | Minimum Version |
|---|---|
| Chrome | 90+ |
| Firefox | 88+ |
| Edge | 90+ |
| Safari | 14+ |

---

## Dependencies (all CDN)

No npm install required. All dependencies are loaded from CDN at runtime:

- [Swiper 11](https://swiperjs.com/) — hero carousel
- [GSAP 3.12.5](https://gsap.com/) + ScrollTrigger — scroll animations
- [Anime.js 3.2.2](https://animejs.com/) — element animations
- [Three.js r128](https://threejs.org/) — 3D logo animation
- [Lenis 1.1.20](https://lenis.darkroom.engineering/) — smooth scrolling
- [Font Awesome 6.5.1](https://fontawesome.com/) — icons
- [Google Fonts](https://fonts.google.com/) — Plus Jakarta Sans, Cormorant Garamond

---

## Customisation

**Change the colour palette** — edit the CSS custom properties at the top of `style.css`:
```css
:root {
  --color-burgundy: #800020;
  --color-burgundy-dark: #6B0D23;
  --color-burgundy-light: #A52A4A;
  --color-off-white: #F9F9FB;
  --color-off-white-warm: #F4F4F0;
  --color-charcoal: #121212;
  --color-black: #0A0A0A;
  --color-gray-light: #EDE8E0;
  --color-gray-mid: #B0A89C;
  --color-gray-dark: #5A5A5A;
  --color-white: #FFFFFF;
  --color-cyan: #66E5F3;
}

---

## License

Educational use only.

## Devlopment Team:

SFC - ARSH
Team-Lead : Abdul Rehman
Members : 
Abdul Rauf
Syed Ata Ul Hai 
Hasnain 