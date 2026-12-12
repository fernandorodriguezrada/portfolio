<p align="center">
  <img src="docs/assets/banner.svg" alt="Fernando Rodríguez — Personal Portfolio" width="100%">
</p>

<p align="center">
  <strong>Static studio-monograph developer portfolio with zero build step, instant EN/ES switching, and Light/Dark themes.</strong>
</p>

<p align="center">
  <a href="#preview">Preview</a> ·
  <a href="#structure">Structure</a> ·
  <a href="#local-development">Local development</a> ·
  <a href="#design-system">Design system</a>
</p>

---

## Overview

Built with plain HTML5, CSS custom properties, and vanilla JavaScript—no bundler, framework runtime, or CSS preprocessor. Designed to load fast on GitHub Pages while keeping editorial typography, clean spacing, and full keyboard/mobile responsiveness.

### Key details

- **Bilingual without reload:** `EN | ES` toggle backed by an inline dictionary in `app.js` that translates navigation, bio, case studies, skills, and toast notifications in place.
- **Light & Dark theme engine:** Tokenized via `html[data-theme="dark"]` in `style.css` and persisted in `localStorage`.
- **Structured project showcase:** Deep-dive cards for **Cambi**, **QR IUTECP**, and **Together**, followed by a directory of secondary projects (**Playful**, **Terra**, **Colmena**, **Mercader FBA**, **Python Monitor**).
- **One-click contact:** Clipboard copy for email with localized toast feedback, plus compiled LaTeX CVs in `cv/`.

## Preview

<table>
  <tr>
    <td width="73%" valign="top">
      <img src="docs/assets/screenshot-desktop.png" alt="Portfolio desktop light mode">
      <p align="center"><sub>Desktop view (Light Mode, 1440×900)</sub></p>
    </td>
    <td width="27%" valign="top">
      <img src="docs/assets/screenshot-mobile.png" alt="Portfolio mobile view">
      <p align="center"><sub>Mobile view (390×844)</sub></p>
    </td>
  </tr>
</table>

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
  <img src="docs/assets/palette.svg" alt="Portfolio Light and Dark color palette" width="100%">
</p>

- **Headings:** `Cabinet Grotesk` (Fontshare)
- **Body & UI:** `General Sans` (Fontshare)
- **Labels & Controls:** `JetBrains Mono` (Google Fonts)
- **Icons:** Inline Lucide SVGs
