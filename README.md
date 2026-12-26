<div align="center">

# Amlan Kar · 3D Bookshelf Portfolio

**An Interactive Theater Curtain & Animated 3D Bookshelf — in a Single Self-Contained HTML File**

Zero frameworks. Zero build steps. Zero external JS, CSS, font, or image requests.

[![Live Demo](https://img.shields.io/badge/Live_Portfolio-amlan0p.github.io%2FPortfolio-8B1E24?style=for-the-badge&logo=githubpages&logoColor=white)](https://amlan0p.github.io/Portfolio/)
[![HTML5](https://img.shields.io/badge/Single_HTML-324_KB-E34F26?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![WebGL](https://img.shields.io/badge/WebGL_GLSL-Custom_Shaders-990000?style=for-the-badge&logo=webgl&logoColor=white)](index.html)
[![Vanilla JS](https://img.shields.io/badge/Zero_Dependencies-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](index.html)

[Open Live Portfolio](https://amlan0p.github.io/Portfolio/) · [Screenshots](#-screenshots) · [Interactive Features](#-interactive-features) · [Bookshelf Contents](#-inside-the-bookshelf) · [Run Locally](#-run-locally)

<br />

<img src="docs/screenshots/bookshelf.png" alt="Amlan Kar 3D Bookshelf Portfolio" width="100%" />

</div>

---

## Overview

Rather than a standard scrolling resume site, this portfolio invites visitors behind a **WebGL red velvet theater curtain** to explore an **infinite 3D bookshelf** of **11 handcrafted volumes** — covering my bio, education timeline, internships, all 6 flagship projects, this portfolio itself, and contact links. Every font, book cover, shader, and line-art motif is generated or embedded right inside a single **`index.html`** (`976 lines`, `324 KB`).

---

## Screenshots

### WebGL Red Velvet Theater Curtain
<img src="docs/screenshots/curtain.png" alt="WebGL Red Velvet Theater Curtain" width="100%" />
<p align="center"><em>Custom GLSL cloth shaders with procedurally painted damask velvet texture, gold border &amp; hover wave physics.</em></p>

<br />

### Animated Book Spread
<img src="docs/screenshots/book-open.png" alt="Animated Two-Page Book Spread" width="100%" />
<p align="center"><em>Web Animations API two-page flip modal with a unique inline SVG line-drawing motif for each volume.</em></p>

---

## Interactive Features

- **WebGL Red Velvet Curtain (`GLSL` Shaders)** — Procedurally painted damask velvet texture with gold border, crown emblem, embossed `"AMLAN KAR"` lettering, shine glint sweep, interactive `64×24` cloth-wave hover physics, glowing flare, and graceful fallback if WebGL is unavailable.
- **Damped-Spring Physics Tassel Rope** — Drops and bounces into place once the curtain rises; a 12-segment spring simulation reacts to pointer proximity and lets you pull it to close the curtain again.
- **Infinite 3D Bookshelf Carousel** — Wraps smoothly using 3× copies (`33` DOM elements) of 11 books with spine-to-cover CSS 3D interpolation, pointer-driven cover tilt, hover lift, mask-slide captions, and category filters (`All`, `About`, `Internships`, `Projects`, `Contact`).
- **Procedural Canvas Book Art** — Every book cover (`474×846`) and spine (`160×846`) is painted dynamically on `<canvas>` as JPEG data URLs at runtime.
- **Animated Two-Page Book Opening** — Clicking the active cover, Play button, or pressing `Enter` flies the cover forward and opens a two-page spread via the **Web Animations API**, paired with a custom inline SVG line-drawing motif (`MOTIF`) unique to each volume. Collapses cleanly to a single column below `768px`.
- **Morphing Hand Cursor** — Custom SVG hand smoothly morphs between open-hand and grabbing-fist states on drag and press.
- **Accessibility & Zero External Requests** — Full `prefers-reduced-motion` support, `inert` background management while the curtain is closed, keyboard navigation (`ArrowLeft`/`ArrowRight`/`Enter`/`Escape`), `aria-live="polite"` captions, and **5 embedded base64 `woff2` fonts** (`Newsreader`, `Inter Tight`, `Noto Sans JP`, `Noto Serif SC`).

---

## Inside the Bookshelf

| # | Volume | Category | Contents |
| :---: | :--- | :---: | :--- |
| 1 | **Amlan Kar** | About | Bio, interests, technical toolkit |
| 2 | **My Timeline** | About | Education (2021–2028) — Narula Institute of Technology |
| 3 | **Internships** | Internships | AICTE/EduSkills AI-ML (Grade O) & Prasarnet Data Analytics |
| 4 | **Hidden India** | Projects | AI-powered Android travel platform + APK release |
| 5 | **Precursor-X** | Projects | SIF precursor safety intelligence platform + Render demo |
| 6 | **Health-Care** | Projects | Full-stack healthcare & AI tracking app + Render demo |
| 7 | **BidDrive** | Projects | Native Android vehicle auction app + APK release |
| 8 | **Todo-List** | Projects | Express 5 + PostgreSQL Card Catalog task manager + Render demo |
| 9 | **SmartMart** | Projects | Retail analytics pipeline, Power BI & Streamlit + live demo |
| 10 | **This Portfolio** | Projects | How this single-file bookshelf was built |
| 11 | **Contact** | Contact | LinkedIn, GitHub & email links |

### Controls

| Action | Input |
| :--- | :--- |
| Raise / close curtain | Click curtain · pull tassel rope |
| Browse bookshelf | Drag horizontally · mouse wheel / trackpad · `←` / `→` arrows · click side spines |
| Filter volumes | `All`, `About`, `Internships`, `Projects`, `Contact` tabs |
| Open / close book | Click active cover · Play button · `Enter` / `Escape` |

---

## Tech Stack & Numbers

- **Core:** HTML5, CSS3 (3D Transforms & Custom Properties), Vanilla JavaScript
- **Graphics & Motion:** WebGL (custom vertex/fragment GLSL shaders), Canvas 2D, SVG, Web Animations API
- **Fonts (Embedded Base64 `woff2`):** `Newsreader` (regular & italic), `Inter Tight`, `Noto Sans JP`, `Noto Serif SC`
- **Footprint:** 1 file (`index.html`), `976` lines, `324 KB`, **0** external dependencies
- **Hosting:** GitHub Pages with `.nojekyll`

---

## Run Locally

No install, no bundler, no environment variables needed:

```bash
git clone https://github.com/Amlan0p/Portfolio.git
cd Portfolio

# Open index.html directly, or serve statically:
python3 -m http.server 8080
```

---

## Author

Built by **Amlan Kar** — B.Tech CSE Student, Narula Institute of Technology

[![Portfolio](https://img.shields.io/badge/Live_Site-amlan0p.github.io-6D28D9?style=flat-square&logo=googlechrome&logoColor=white)](https://amlan0p.github.io/Portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-Amlan0p-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Amlan0p)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amlan_Kar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amlan-kar-961b7b43b)
[![Email](https://img.shields.io/badge/Email-amlankar00%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:amlankar00@gmail.com)
