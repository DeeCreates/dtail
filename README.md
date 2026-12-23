# Dtail marketing site

Public Dtail website for `dtailhq.com`, deployed from the `main` branch on
Vercel.

- Home: `index.html`
- Pricing: `pricing.html` → `/pricing`
- Help center: `help.html` → `/help`
- User manual: `manual.html` → `/manual` (PDF at `assets/downloads/dtail-user-manual-v1.pdf`)
- Business guides: `guides/index.html` → `/guides` (articles at `/guides/<slug>`)
- Changelog: `changelog.html` → `/changelog`
- Privacy: `privacy.html` → `/privacy`
- Terms: `terms.html` → `/terms`
- Trust center: `trust.html` → `/trust`
- DPA: `dpa.html` → `/dpa`
- Status: `status.html` → `/status`
- Styles: `assets/styles.css`, `assets/pages.css`
- Interactions: `assets/site.js`
- Product app: `https://beta.dtailhq.com`

The app is only the authenticated workspace. All public marketing, help,
documentation and legal pages live here on `dtailhq.com`.

Vercel project settings:

- Framework preset: Other
- Build command: none
- Output directory: `.`
- Production branch: `main`

Only Dtail marketing belongs here. Product code lives in
`DeeCreates/dtail-beta`.
