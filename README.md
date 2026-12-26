# LinkTree Gatha

A dark, minimalist link-in-bio page for **Gatha — Web Developer & Technology Enthusiast**. It brings selected projects, social profiles, and contact channels together on one lightweight, mobile-friendly page.

Built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step, no backend.

## Live Demo

**https://horizon-x-dev.github.io/LinkTree_Gatha/**

## Preview

![LinkTree Gatha preview](og-image.jpg)

`og-image.jpg` is the project's social preview image (1200×630), also used as the page's Open Graph / Twitter card image, favicon, and avatar source.

## Features

- **Profile header** — avatar, name, role, and an availability badge.
- **Share button** — uses the Web Share API when available; otherwise copies the page URL to the clipboard and shows a toast. Includes a legacy `execCommand` copy fallback.
- **Toast notification** — non-intrusive feedback shown for 2 seconds after copying the link.
- **Avatar fallback** — if the profile image fails to load, a styled "G" monogram is shown instead, with proper `role="img"` and `aria-label`.
- **Projects section** — three project cards (HorizonX Translate, HorizonX Portfolio, Gatha AI Chatbot), each with **Live** and **Live Code** links.
- **Links section** — five link rows: GitHub, Instagram, WhatsApp Bisnis, WhatsApp Pribadi, and Top Up — each with an icon, label, sublabel, and arrow indicator.
- **Dark theme** — 60–30–10 color system (`#0F172A` background, `#1E293B` surfaces, `#F97316` accent), matching the HorizonX ClickType palette.
- **Typography** — Poppins via Google Fonts, with a `system-ui` fallback stack.
- **Responsive layout** — single-column, centered container (max-width 560px) that scales from small phones to wide desktop screens.
- **Accessibility** — semantic landmarks, `aria-labelledby` on sections, `aria-hidden` on decorative icons, visible `:focus-visible` outlines, and `prefers-reduced-motion` support.
- **Dynamic footer year** — footer copyright year is set by JavaScript.
- **SEO & social meta** — description, canonical URL, Open Graph, and Twitter card tags.

## Tech Stack

- **HTML5** — semantic, accessible markup
- **CSS3** — custom properties (design tokens), Flexbox/Grid, media queries, reduced-motion support
- **Vanilla JavaScript** — ES5-compatible IIFE, no dependencies
- **Web Share API / Clipboard API** — with graceful fallbacks
- **Google Fonts** — Poppins (400, 500, 600, 700)
- **Inline SVG icons** — no icon library required

## Project Structure

```
LinkTree_Gatha/
├── index.html     # Page markup: profile, projects, links, footer, toast
├── style.css      # Theme tokens, components, hover states, responsive rules
├── script.js      # Share/copy, toast, avatar fallback, footer year
├── og-image.jpg   # Social preview image, favicon, and avatar source
└── README.md
```

## Getting Started

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Horizon-X-DEV/LinkTree_Gatha.git
   cd LinkTree_Gatha
   ```

2. Open `index.html` directly in your browser, or serve the folder with any static server:

   ```bash
   npx serve .
   ```

   or

   ```bash
   python -m http.server 8080
   ```

3. Visit the local address shown by the server (or open the file directly).

No dependencies, install step, or build step is required.

### Customize

- **Links & projects** — edit `index.html`.
- **Colors & typography** — edit the tokens in `:root` in `style.css`.
- **Share / toast / fallback behavior** — edit `script.js`.
- **Profile image & social preview** — replace `og-image.jpg`.

## Repository

**https://github.com/Horizon-X-DEV/LinkTree_Gatha**

## Author

**Horizon-X-DEV**

- GitHub: [@Horizon-X-DEV](https://github.com/Horizon-X-DEV)
- Live: [LinkTree Gatha](https://horizon-x-dev.github.io/LinkTree_Gatha/)
