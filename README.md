# Motofolio — Official Website Mirror (Yumika Software)

Primary official website is served from **`yumikasoftware.com`** (Cloudflare Pages):
- Landing Page & Waitlist: `https://yumikasoftware.com/motofolio/`
- Privacy Policy: `https://yumikasoftware.com/motofolio/privacy/`
- Terms of Use: `https://yumikasoftware.com/motofolio/terms/`
- Support Email: `support@yumikasoftware.com`
- Privacy Email (UU PDP / GDPR): `privacy@yumikasoftware.com`

This repository (`yUm1k4/motofolio`) mirrors the public static site at `https://yum1k4.github.io/motofolio/` with canonical tags pointing to `https://yumikasoftware.com/motofolio/`, matching the `yUm1k4/dompetku` convention.

## Structure
- `index.html` — Landing page with interactive Instrument Cluster simulator (4 vehicles, rolling odometer slider, city-traffic factor, Workshop Card), asymmetric product bento, scroll-driven ownership story, anomaly chart, pricing, FAQ, and Waitlist / Tester form
- `privacy/index.html` — Standalone Privacy Policy (Play Data Safety, App Store Privacy Labels, Google OAuth `drive.appdata` Limited Use, UU PDP, GDPR)
- `terms/index.html` — Standalone Terms of Use (informational disclaimer, IAP/billing, Lifetime vs. future cloud clarity)
- `privacy.html` & `terms.html` — Legacy redirect stubs to `./privacy/` and `./terms/`
- `styles.css` — Vanilla CSS with `light-dark()` tokens, rolling odometer drums, native slider styling, and responsive bento/story layout
- `vehicles-svg.js` — Brand-neutral technical side-profile SVG diagrams and maintenance interval presets for Scooter, Sport, MPV, and EV
- `app.js` — Bilingual `EN`/`ID` switcher (auto-detects browser `id*` on first visit), two-state theme toggle, interactive cockpit engine, self-hosted GSAP + ScrollTrigger motion choreography, accessible form validation, and configurable waitlist endpoint
- `vendor/` — Self-hosted `gsap.min.js`, `ScrollTrigger.min.js`, and `lucide.min.js` (strict CSP, zero external script CDNs)
- `assets/` — Brand emblem (`favicon.svg`, `icon.png`) and Open Graph share banner (`og-banner.png`)

## Wiring the Waitlist Form (Google Apps Script + Google Sheets)
Set `WAITLIST_ENDPOINT` in `app.js` (both in `yUm1k4/yumikasoftware-web/motofolio/app.js` and this mirror) to your deployed Google Apps Script Web App `/exec` URL:
```js
const WAITLIST_ENDPOINT = "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec";
```
The form sends a CORS-safe `POST` with `Content-Type: text/plain;charset=utf-8`. While empty, it validates accessibly and honestly opens a pre-filled `mailto:support@yumikasoftware.com` draft.
