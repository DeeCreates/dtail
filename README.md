# Dtail marketing site

Public Dtail website for `dtailhq.com`, deployed from the `main` branch on
Vercel.

- Root page: `index.html`
- Product app: `https://beta.dtailhq.com`
- Pricing, help and changelog live on the app domain and are redirected from
  this site by `vercel.json`.
- No build step; Vercel serves the repository root as a static site.

Vercel project settings:

- Framework preset: Other
- Build command: none
- Output directory: `.`
- Production branch: `main`

Only Dtail marketing belongs here. Product code lives in
`DeeCreates/dtail-beta`.
