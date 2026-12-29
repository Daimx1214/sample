# Flippin' Pages — Bookstore Homepage Concept

A homepage redesign concept for **Flippin' Pages**, a secondhand online bookstore — a single-page, storybook-style site where visitors browse books, filter by price, try a demo book bag, and read shipping/return answers. Built with plain **HTML, CSS and JavaScript** (no framework, no build step).

**Live demo:** https://sample-mocha-psi-96.vercel.app

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

> This is a design concept, not the store's live production website. The book bag is a front-end demo — no real orders are placed.

## Features

- **New arrivals** shelf with book covers, prices and price filtering
- **Bundles** section — three hand-picked books for a set price
- **Blind Date with a Book** section — mystery picks without seeing the cover
- **Browse by mood / genres** section
- **Demo book bag** — add books and see the bag count update, with a bag drawer
- **Our Story** and **Readers Blog** sections
- **FAQ** covering shipping, processing times and returns
- Dark plum-and-gold storybook design with Playfair Display / PT Serif typography, scroll-reveal animations, a reading-progress bar, sticky shrinking header, and a mobile slide-in menu
- Responsive layout with `prefers-reduced-motion` support

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 (single `index.html`) |
| Styling | CSS3 — custom properties, grid, clamp-based fluid sizing |
| Behaviour | Vanilla JavaScript |
| Hosting | Vercel |

## Project Structure

```
sample/
├── index.html   # Entire page: markup, styles and scripts
└── img/         # Book covers, banner, blog and logo images
```

## Getting Started

No build step or dependencies — clone and open the page, or serve it locally:

```bash
git clone https://github.com/Daimx1214/sample.git
cd sample
python3 -m http.server 8000
```

Then open http://localhost:8000 — or simply open `index.html` in a browser.

## Author

**Daim Ali** — Full Stack Developer (.NET / React / Node.js)

## Connect

- Portfolio: https://daim-portfolio-wine.vercel.app
- LinkedIn: https://www.linkedin.com/in/daimx1214
- Fiverr: https://www.fiverr.com/daimx1214
- Email: daimx1214@gmail.com
