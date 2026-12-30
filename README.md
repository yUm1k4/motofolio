# Motofolio — Official Website (Yumika Software)

Static bilingual (`EN` / `ID`) landing page, waitlist & Android Closed Testing (`12×14`) signup, Privacy Policy, and Terms of Use for **Motofolio: Car & Moto Log**.

## Public URLs (GitHub Pages Target)
- Landing Page & Waitlist: `https://yum1k4.github.io/motofolio/`
- Privacy Policy: `https://yum1k4.github.io/motofolio/privacy.html`
- Terms of Use: `https://yum1k4.github.io/motofolio/terms.html`
- Contact Email: `yumikasoftware@gmail.com`

## Structure
- `index.html` — Landing page with interactive Instrument Cluster simulator (4 vehicles, rolling odometer slider, city-traffic factor, Workshop Card), asymmetric product bento, scroll-driven ownership story, anomaly chart, pricing, FAQ, and Waitlist / Tester form
- `privacy.html` — Standalone Privacy Policy (Play Data Safety, App Store Privacy Labels, Google OAuth `drive.appdata` Limited Use, UU PDP, GDPR)
- `terms.html` — Standalone Terms of Use (informational disclaimer, IAP/billing, Lifetime vs. future cloud clarity)
- `styles.css` — Vanilla CSS with `light-dark()` tokens, rolling odometer drums, native slider styling, and responsive bento/story layout
- `vehicles-svg.js` — Brand-neutral technical side-profile SVG diagrams and maintenance interval presets for Scooter, Sport, MPV, and EV
- `app.js` — Bilingual `EN`/`ID` switcher (auto-detects browser `id*` on first visit), two-state theme toggle, interactive cockpit engine, GSAP + ScrollTrigger motion choreography (with IntersectionObserver fallback), accessible form validation, and configurable waitlist endpoint
- `assets/` — Brand emblem (`favicon.svg`, `icon.png`) and Open Graph share banner (`og-banner.png`)
- `robots.txt` & `sitemap.xml` — Search engine crawl hints and sitemap
- `.nojekyll` — Disables Jekyll processing on GitHub Pages

## Wiring the Waitlist Form (Google Apps Script + Google Sheets)
Open `app.js` and set `WAITLIST_ENDPOINT` to your deployed Google Apps Script Web App `/exec` URL:
```js
const WAITLIST_ENDPOINT = "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec";
```
The form sends a CORS-safe `POST` request with `Content-Type: text/plain;charset=utf-8`. While `WAITLIST_ENDPOINT` is empty, the form validates accessibly and honestly opens a pre-filled `mailto:yumikasoftware@gmail.com` draft so no submission is ever silently dropped or faked.

## Publishing to GitHub Pages
1. Create a public repo named `motofolio` under `yUm1k4` (when ready).
2. Push this folder's contents to `main` and enable GitHub Pages (Source: `Deploy from a branch` → `main` / `/ (root)`).
3. Verify **exact URL-prefix** `https://yum1k4.github.io/motofolio/` in Google Search Console, wait **24 hours**, and submit OAuth Branding (`yumika-product-playbook` checklist).
