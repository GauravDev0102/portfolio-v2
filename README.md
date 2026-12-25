# Gaurav Singh — Developer Portfolio

Personal portfolio for **Gaurav Singh**, full-stack web developer — terminal/hacker theme, fully static, zero dependencies.

🔗 **Live:** [gaurav-portfolio-henna.vercel.app](https://gaurav-portfolio-henna.vercel.app)

![Portfolio — desktop](screenshots/desktop.png)
![Portfolio — mobile](screenshots/mobile.png)

## Featured projects

| Project | What it is | Live demo | Source |
|---|---|---|---|
| **PlacementHub** | Full-stack campus placement platform (Next.js · NestJS · Prisma · PostgreSQL · Socket.IO) | [placement-hub-kohl.vercel.app](https://placement-hub-kohl.vercel.app) | [placement-platform](https://github.com/GauravDev0102/placement-platform) |
| **3D Solar System Explorer** | Interactive Three.js solar system with camera fly-to, minimap & offline Q&A bot | [solar-system-3d-one-wine.vercel.app](https://solar-system-3d-one-wine.vercel.app) | [solar-system-3d](https://github.com/GauravDev0102/solar-system-3d) |
| **Vyapar** | Bilingual shop-management app — storefront, leads, WhatsApp orders, QR codes | [vyapar-delta.vercel.app](https://vyapar-delta.vercel.app) | [vyapar](https://github.com/GauravDev0102/vyapar) |
| **Garhwal Hardware** | Bilingual Hindi/English hardware store website with PWA offline support | [garhwal-hardware.vercel.app](https://garhwal-hardware.vercel.app) | [garhwal-hardware](https://github.com/GauravDev0102/garhwal-hardware) |

## Features

- **Terminal aesthetic** — animated matrix-rain canvas, `gaurav@dev:~$` prompt, typing name animation, cycling role titles
- **Project cards** — live demo + source links for all 4 deployed projects
- **About + contact** — direct email, phone and GitHub links
- **Responsive** — mobile drawer nav and stacked layout on small screens
- **No build step** — plain HTML, CSS and vanilla JS; only external request is the JetBrains Mono Google Font

## Structure

```
portfolio-v2/
├── index.html        # Page structure, SEO/OG meta
├── style.css         # Theme, layout, animations, responsive rules
├── script.js         # Matrix canvas, typing effect, role cycle, mobile nav
├── favicon.svg
├── images/profile.jpg
└── screenshots/      # desktop.png + mobile.png (captured from the live site)
```

## Run locally

No install or build needed — open `index.html`, or serve the folder:

```bash
# any static server works, e.g.
npx serve .
# or
python -m http.server 8000
```

Then open http://localhost:3000 (or http://localhost:8000).

## Deploy

Static site — push to GitHub and import at [vercel.com/new](https://vercel.com/new) (framework: *Other*, no build command), or:

```bash
npx vercel --prod
```

## Customize

- **Text / project links / contact info** → `index.html`
- **Colors, fonts, spacing** → CSS variables at the top of `style.css`
- **Typing roles / animation timing** → `script.js`

## License

© 2026 Gaurav Singh. All rights reserved.
