# Techordia Website

Static Astro site for Techordia's GitHub Pages project site:

`https://kylesmcclain.github.io/new-ttech-web`

## Local Development

```powershell
npm install
npm run dev
```

The site is configured with the GitHub Pages base path, so local pages load under:

`http://127.0.0.1:4321/new-ttech-web/`

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml` and publishes `dist` to GitHub Pages.
