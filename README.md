<div align="center">

# Maffi Bhall: Portfolio

**Personal portfolio and résumé of Maffi Bhall, AI Engineer (Machine Learning and LLM Agents) and founder of A&N Web Services**

<p><img<img src="docs/demo.gif" alt="Portfolio: hero with 3D avatar, About, What I do and career timeline" width="880"></p>

[![Live site](https://img.shields.io/badge/Live%20site-maffi--devi.github.io-7c3aed?style=for-the-badge)](https://maffi-devi.github.io/)
[![Résumé](https://img.shields.io/badge/Résumé-PDF-0f172a?style=for-the-badge)](https://maffi-devi.github.io/assets/Maffi_Bhall_Resume.pdf)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#structure)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#structure)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#structure)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](#structure)

</div>

## What is on the site

- **About** and current roles
- **What I do:** machine learning, LLM agents and automation, full-stack web, teaching
- **Career** timeline
- **Work:** KrishiMitra, AI Blogging Agent, DigitalKawach, EduTrack, a multi-agent SEO pipeline, client websites and IoT student projects
- **Live demo:** a scam message checker that runs the rule layer of the DigitalKawach engine in the browser
- **Tech stack, training, certifications** and contact

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | Single-page site |
| `assets/styles.css` | All styles |
| `assets/main.js` | Navigation, scroll animations, lightbox and the scam message checker demo |
| `assets/avatar.js` | Three.js 3D avatar in the hero |
| `assets/img/` | Images and project screenshots |
| `resume.html` | Source of the résumé |
| `assets/Maffi_Bhall_Resume.pdf` | Résumé PDF generated from `resume.html` |
| `llms.txt`, `robots.txt`, `sitemap.xml` | Search engine and AI crawler files |

Plain HTML, CSS and JavaScript, no build step.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Update the résumé

Edit `resume.html`, then print it to PDF with headless Chrome:

```bash
chrome --headless --no-pdf-header-footer --print-to-pdf=assets/Maffi_Bhall_Resume.pdf resume.html
```

## Deploy

Hosted on GitHub Pages from the `main` branch.

## Contact

[LinkedIn](https://www.linkedin.com/in/bhallmaffi/) · [GitHub](https://github.com/Maffi-Devi) · [A&N Web Services](https://www.anwebservice.com)

© 2026 Maffi Bhall. All rights reserved.
