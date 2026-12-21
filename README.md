# SafeSphere Website

Static website for **SafeSphere**, built with [Astro v7](https://astro.build/).

## Prerequisites

- **Node.js `>= 22.23.4`** (Node 24 LTS or Node 26 LTS recommended)

## Local Development

```bash
npm install       # Install dependencies & create package-lock.json
npm run dev       # Start dev server at http://localhost:4321
npm run build     # Build static site into ./dist
npm run preview   # Preview production build locally
```

## Deployment

Pushes to `main` automatically build and deploy to GitHub Pages via `.github/workflows/deploy.yml` (ensure **Settings -> Pages -> Source** is set to **GitHub Actions**).
