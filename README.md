# Nexlova Marketing Website

Modern, fully responsive single-page marketing site for **Nexlova** — an AI company building agents and systems that run business operations.

## Features

- **Languages**: Arabic (default, RTL), English, German — with persistent language switcher
- **Sections**: Hero, Products, Services, How it works, About, Contact, Footer
- **Design**: Fresh dark premium aesthetic with mint accent (`#00E5C3`), high contrast, subtle animations
- **Performance**: No heavy dependencies, system + Google Fonts (Cairo + Inter), pure CSS/JS
- **SEO**: Meta tags, Open Graph, semantic HTML
- **Accessibility**: Proper contrast, ARIA labels, keyboard-friendly
- **Sticky navigation** + mobile menu
- **Contact**: WhatsApp CTAs + simple form (client-side confirmation)

## Products covered

| Product          | Status          |
|------------------|-----------------|
| Nour             | Live            |
| Adam             | Live (+ Try now)|
| Mentora          | Coming soon     |
| Dawwar           | In development  |
| Future Robotics  | Upcoming        |

## Setup

1. Open `index.html` in a browser, or serve the folder with any static server.
2. **Important**: Replace the placeholder WhatsApp number `201000000000` in `index.html` with the real number (appears in multiple `wa.me` links).
3. Update social media links in the footer (`instagram.com/`, `tiktok.com/`, etc.).

## Files

- `index.html` — structure & content
- `styles.css` — design system & responsive styles
- `script.js` — i18n, menu, scroll animations, form handling

## Tech notes

- No build step required.
- Language preference stored in `localStorage`.
- Intersection Observer for scroll-triggered fade-ins.
- Form does not send data (demo only); wire to your backend or Formspree/etc. as needed.
