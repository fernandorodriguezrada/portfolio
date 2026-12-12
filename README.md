<p align="center">
  <a href="https://fernandorodriguezrada.github.io/portfolio/">
    <img src="docs/assets/banner-hero.png" alt="Fernando Rodríguez — Frontend Developer Portfolio" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://fernandorodriguezrada.github.io/portfolio/"><strong>Live Portfolio ↗</strong></a> ·
  <a href="#preview">Preview</a> ·
  <a href="#overview">Overview</a> ·
  <a href="#local-development">Local development</a> ·
  <a href="#design-system">Design system</a>
</p>

---

## Preview

### Desktop (Light & Dark)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/assets/screenshot-desktop-light.png" alt="Portfolio desktop light mode">
      <p align="center"><sub>Desktop · Light Mode</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/assets/screenshot-desktop-dark.png" alt="Portfolio desktop dark mode">
      <p align="center"><sub>Desktop · Dark Mode</sub></p>
    </td>
  </tr>
</table>

### Selected Work & Mobile

<table>
  <tr>
    <td width="73%" valign="top">
      <img src="docs/assets/screenshot-work.png" alt="Portfolio Selected Work case studies">
      <p align="center"><sub>Selected Work — deep-dive case studies</sub></p>
    </td>
    <td width="27%" valign="top">
      <img src="docs/assets/screenshot-mobile.png" alt="Portfolio mobile view">
      <p align="center"><sub>Mobile (390×844)</sub></p>
    </td>
  </tr>
</table>

## Overview

Built with plain HTML5, CSS custom properties, and vanilla JavaScript—no bundler, framework runtime, or CSS preprocessor. Designed to load fast on GitHub Pages while keeping editorial typography, clean spacing, and full keyboard/mobile responsiveness.

- **Bilingual without reload:** `EN | ES` toggle backed by an inline dictionary in `app.js` that translates navigation, bio, case studies, skills, and toast notifications in place.
- **Light & Dark theme engine:** Tokenized via `html[data-theme="dark"]` in `style.css` and persisted in `localStorage`.
- **Structured project showcase:** Deep-dive cards for **Cambi**, **QR IUTECP**, and **Together**, followed by a directory of secondary projects (**Playful**, **Terra**, **Colmena**, **Mercader FBA**, **Python Monitor**).
- **One-click contact:** Clipboard copy for email with localized toast feedback, plus compiled LaTeX CVs in `cv/`.

## Structure

```text
portfolio/
├── index.html          # Main static markup (About, Work, Skills, Contact)
├── style.css           # Design tokens (Light/Dark), grid background, responsive layout
├── app.js              # EN/ES translation engine, theme toggle, mobile drawer, clipboard toast
├── PRODUCT.md          # Editorial & design guidelines
├── assets/             # Portrait, FR brand logo, project emblems, PDF CV
└── cv/                 # LaTeX source and compiled CV files
```

## Local development

No dependencies to install. Serve the directory with any static HTTP server:

```bash
git clone https://github.com/fernandorodriguezrada/portfolio.git
cd portfolio
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Design system

<p align="center">
  <img src="docs/assets/palette.png" alt="Portfolio Light and Dark color palette" width="100%">
</p>

- **Headings:** `Cabinet Grotesk` (Fontshare)
- **Body & UI:** `General Sans` (Fontshare)
- **Labels & Controls:** `JetBrains Mono` (Google Fonts)
- **Icons:** Inline Lucide SVGs
