# Koyekola

**Koyekola** is an educational web app concept for teaching **Lingala** to French-speaking children through short, playful mini-games.

> **Status:** early stage. The landing page is built and deployed; the games, word book and progress tracking are planned and not built yet.

**Live demo:** https://katarina-bajnokova.github.io/koyekola/

## What's built so far

- Responsive landing page (header, hero section, feature cards) in French
- Component-based structure with CSS Modules and a shared Sass design-token layer (colours, typography, mixins)
- "Under construction" overlay for sections that aren't ready
- Automatic build and deployment to GitHub Pages with GitHub Actions on every push to `main`

## Planned features

- **Mini-jeux:** mini-games to learn Lingala words and expressions
- **Livre de mots:** a word book to review unlocked words
- **Suivi des progrès:** level-by-level progress tracking

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React 19, Vite 7 |
| Styling | Sass (SCSS), CSS Modules, design tokens |
| Tooling | ESLint, Prettier, path aliases (`@`, `@styles`) |
| CI/CD | GitHub Actions → GitHub Pages |

## Project structure

```text
frontend/
├── src/
│   ├── components/
│   │   ├── landing/     # Hero, FeatureCard, FeaturesRow
│   │   ├── layout/      # Header
│   │   └── ui/          # Button, UnderConstruction
│   ├── pages/           # Landing page
│   └── styles/          # Global styles and design tokens
└── vite.config.js
.github/workflows/deploy.yml   # Build and deploy to GitHub Pages
```

## Run it locally

Requires Node.js 20 or newer.

```bash
cd frontend
npm install
npm run dev       # starts the dev server on http://localhost:5173/koyekola/
npm run build     # production build in frontend/dist
```

## Author

Built by [Katarina](https://github.com/katarina-bajnokova).
