# Qatta Legal Pages

Static website hosting Privacy Policy, Terms of Service, and Support for the Qatta app.

## Pages

- `/` — Home (landing page)
- `/privacy` — Privacy Policy (Arabic)
- `/privacy-en` — Privacy Policy (English)
- `/terms` — Terms of Service (Arabic)
- `/terms-en` — Terms of Service (English)
- `/support` — Support (bilingual)

## Deploy to Vercel

```bash
npm i -g vercel
cd qatta-legal
vercel --prod
```

Or via GitHub + Vercel dashboard:
1. Push this folder to GitHub
2. Import in Vercel → deploy
3. Output Directory: leave blank (root)
4. No build command needed (static site)

## App Store Connect URLs

After deployment, use these URLs:

- **Privacy Policy URL:** `https://<your-vercel-domain>/privacy`
- **Support URL:** `https://<your-vercel-domain>/support`
- **Marketing URL:** `https://<your-vercel-domain>`
