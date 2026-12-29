<div align="center">

<a href="https://sahooshuvranshu.is-a.dev/">
  <img src="https://avatars.githubusercontent.com/u/70892515?v=4" alt="Shuvransu Sekhar Sahoo Avatar" width="96" height="96" />
</a>

# Shuvransu Sekhar Sahoo

**Retro Discord Brutalist Portfolio — Data Scientist, ML Developer & Systems Builder.**  
Built with **zero frameworks** (pure HTML5, CSS3, Vanilla JS) and deployed on **GitHub Pages** at **[sahooshuvranshu.is-a.dev](https://sahooshuvranshu.is-a.dev/)**.

<p>
  <a href="https://sahooshuvranshu.is-a.dev/">🌐 Live Portfolio</a> •
  <a href="#-routes--pages">🗂 Routes</a> •
  <a href="#-key-features">✨ Features</a> •
  <a href="#-architecture">⚙️ Architecture</a> •
  <a href="#-quick-start">🚀 Quick Start</a> •
  <a href="https://sahooshuvranshu.is-a.dev/freelance/">💼 Freelance</a>
</p>

<!-- Core Stack -->
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://html.spec.whatwg.org/)
[![CSS3](https://img.shields.io/badge/CSS3-Discord_Brutalism-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)

<!-- Site & Repository Metadata -->
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fsahooshuvranshu.is-a.dev&up_message=online&down_message=offline&style=for-the-badge&logo=githubpages&logoColor=white&label=Status)](https://sahooshuvranshu.is-a.dev/)
[![License](https://img.shields.io/github/license/SahooShuvranshu/SahooShuvranshu.github.io?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Stars](https://img.shields.io/github/stars/SahooShuvranshu/SahooShuvranshu.github.io?style=for-the-badge&color=FFD700&logo=github)](https://github.com/SahooShuvranshu/SahooShuvranshu.github.io/stargazers)
[![Forks](https://img.shields.io/github/forks/SahooShuvranshu/SahooShuvranshu.github.io?style=for-the-badge&color=5865F2&logo=git)](https://github.com/SahooShuvranshu/SahooShuvranshu.github.io/network/members)
[![Last Commit](https://img.shields.io/github/last-commit/SahooShuvranshu/SahooShuvranshu.github.io?style=for-the-badge&color=3ba55c&logo=git)](https://github.com/SahooShuvranshu/SahooShuvranshu.github.io/commits/main)

<br />

<img src="https://count.getloli.com/@SahooShuvranshu?name=SahooShuvranshu&theme=3d-num&scale=0.6&darkmode=1" alt="Profile Views" />

</div>

---

> [!TIP]
> **Self-Hosted & Zero Build Step**  
> Every background GIF, organization logo, project banner, and Discord badge is bundled locally inside this repository — no fragile third-party hotlinks, no compilation step, and fast static hosting directly from GitHub Pages.

---

## 🗂 Routes & Pages

All sections use clean directory URLs with dedicated `index.html` entry points and are indexed in [`sitemap.xml`](sitemap.xml).

| Route | Source File | Purpose |
| :--- | :--- | :--- |
| **`/`** | [`index.html`](index.html) | Profile header, Bio, What I Do, Now, Organizations (CSL & OSCC), live Lanyard presence & Music Status Banner |
| **`/about/`** | [`about/index.html`](about/index.html) | Standalone synced overview route |
| **`/skills/`** | [`skills/index.html`](skills/index.html) | Live GitHub profile stats, language breakdown, streak card (with 3-tier fallbacks) & tech stack |
| **`/education/`** | [`education/index.html`](education/index.html) | **Experience** tab — CSL, OSCC, internships & academic timeline loaded from JSON with modal previews |
| **`/projects/`** | [`projects/index.html`](projects/index.html) | Searchable, filterable showcase of **13 projects** with real repository banners & detail modal |
| **`/freelance/`** | [`freelance/index.html`](freelance/index.html) | Availability banner, service cards with timelines, 3-step workflow, inquiry CTAs & FAQ accordion |
| **`/socials/`** | [`socials/index.html`](socials/index.html) | Standalone Discord-style links hub (`10` active channels from [`socials/links.json`](socials/links.json)) |
| **`/blog/`** | External repo | Technical writing & guides at [`SahooShuvranshu/blog`](https://github.com/SahooShuvranshu/blog) |
| **`/slot/`** | External repo | Weekend 60-min session booking (IST) at [`SahooShuvranshu/slot`](https://github.com/SahooShuvranshu/slot) |

> [!NOTE]
> The previous retro Discord snapshot before the 2026 polish pass is permanently archived on branch **`backup/retro-discord`** and tag **`v1-retro-discord`**.

---

## ✨ Key Features

| Area | Details |
| :--- | :--- |
| **Discord Brutalist UI** | Sharp `0px` card geometry, hard `#18191c` offset shadows, `#2f3136` / `#202225` dark surfaces, Courier New monospace accents, dashed retro banner edge, and unified header bar (`Blog` + `Socials`). |
| **Animated Avatar Header** | Clean spinning circular blurple/cyan orbital ring, pulsing green online status dot, speech-bubble custom status, click-to-copy `#2801` handle toast, and bundled local SVG badges. |
| **Pixel Snowflakes** | Lightweight `pointer-events: none` canvas snowfall ([`js/snow.js`](js/snow.js)) tailored to the pixel-art street backdrop, respecting `prefers-reduced-motion` and scaling automatically for mobile. |
| **Live Integrations** | Embeds my own [**Music Status Banner**](https://music-status-banner.vercel.app/about) (keyless SVG widget), **Lanyard** Discord presence (`borderRadius=0px`), and **GitHub Stats** SVGs with graceful offline fallbacks. |
| **JSON-Driven Feeds** | Projects, experience/education timelines, and social links are driven by structured JSON files for instant updates without touching HTML markup. |
| **Responsive & Accessible** | Zero horizontal overflow from `320px` mobile to wide desktop, equal-width mobile action buttons, semantic `<footer>` landmarks, `rel="noopener noreferrer"` on external links, and blurple `:focus-visible` outlines. |

---

## ⚙️ Architecture

```mermaid
flowchart TD
    subgraph Client["Static GitHub Pages Site (sahooshuvranshu.is-a.dev)"]
        UI["HTML5 Pages + css/discord-retro.css + js/snow.js"]
        ASSETS["Local Assets: images/ • assets/education/ • media/projects/"]
    end

    subgraph Data["Structured JSON Feeds"]
        PJ["media/projects/projects.json (13 projects)"]
        EJ["media/education/education.json (Experience & Edu)"]
        SJ["socials/links.json (10 channels)"]
    end

    subgraph Live["Live Status Widgets"]
        MSB["music-status-banner.vercel.app"]
        LAN["lanyard.cnrad.dev"]
        GHS["github-readme-stats + streak-stats"]
    end

    UI --> ASSETS
    UI <--> Data
    UI -.-> Live
```

---

## 📁 Project Structure

```text
SahooShuvranshu.github.io/
├── index.html                   # Root profile overview (About)
├── 404.html                     # Custom retro 404 page
├── CNAME                        # Custom domain (sahooshuvranshu.is-a.dev)
├── sitemap.xml                  # Clean directory URL sitemap
├── .gitattributes               # LF line-ending normalization
├── css/
│   └── discord-retro.css        # Master Discord brutalist stylesheet
├── js/
│   └── snow.js                  # Lightweight pixel-art snowflake overlay
├── images/                      # Self-hosted bg.gif, banner.gif, badges & OG preview
├── assets/education/            # Local logos & banners for orgs, internships & schools
├── media/
│   ├── education/education.json # Experience & academic dataset
│   └── projects/                # projects.json + repo banners/SVGs
├── about/                       # /about/
├── skills/                      # /skills/
├── education/                   # /education/ (Experience tab)
├── projects/                    # /projects/
├── freelance/                   # /freelance/
└── socials/                     # /socials/ (index.html, links.json, README.md)
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/SahooShuvranshu/SahooShuvranshu.github.io.git
cd SahooShuvranshu.github.io
python3 -m http.server 8000
```

Open **`http://localhost:8000/`** in your browser. A local HTTP server is required so `fetch()` can load JSON feeds cleanly without `file://` CORS blocks.

---

## 📬 Connect & Policies

- **Portfolio:** [sahooshuvranshu.is-a.dev](https://sahooshuvranshu.is-a.dev/)
- **Email:** [contact@sahooshuvranshu.is-a.dev](mailto:contact@sahooshuvranshu.is-a.dev)
- **GitHub:** [@SahooShuvranshu](https://github.com/SahooShuvranshu)
- **LinkedIn:** [Shuvransu Sekhar Sahoo](https://www.linkedin.com/in/shuvranshu-sekhar-sahoo-931396207/)
- **Organizations:** [Crystal Studio Labs](https://github.com/Crystal-Studio-Labs) • [Odisha Students Code Community](https://github.com/Odisha-Students-Code-Community)
- **Docs:** [Contributing](CONTRIBUTING.md) • [Code of Conduct](CODE_OF_CONDUCT.md) • [Security Policy](SECURITY.md) • [MIT License](LICENSE)

<div align="center">
  <sub>Made with ❤️ and ☕ by <b>Shuvransu Sekhar Sahoo</b> • © 2026 All Rights Reserved</sub>
</div>
