# AscendExam OS — Bank, Insurance, SSC & Railway Prep SaaS (2026–28)

A customizable, offline-first preparation OS built for working professionals (default: **7:00 AM – 6:30 PM work protected**, **6h 30m sleep**, morning & evening study blocks) and full-time beginners — with separate **Client**, **Admin**, **Sales Page**, **Firestore Rules**, and **Razorpay Checkout + Webhook** serverless APIs.

## Repository Structure (17 Files)

```text
ascend-exam-os/
├── index.html               # Hub launcher & hybrid license verifier
├── sales-page.html          # Launch sales page (Payment Page URL OR embedded Razorpay modal)
├── client-app.html          # Aspirant app (18 exams in sidebar, custom schedule, vault, mocks, health, AI chat)
├── admin-portal.html        # Separate owner CMS (branding, pricing, exam JSON CMS, CA broadcasts, keys)
├── exam-catalog.json        # Editable 18-exam catalog (Dec 27, 2026 baseline)
├── manifest.json            # PWA install manifest
├── sw.js                    # Offline service worker (v2 — bypasses /api/ routes)
├── package.json             # ESM + firebase-admin dependency for Vercel serverless API
├── vercel.json              # Security headers & no-store caching for /api/
├── firestore.rules          # Production Cloud Firestore security rules (admin/records/* locked)
├── .env.example             # Environment variable template (never commit real .env.local!)
├── .gitignore               # Blocks secrets, node_modules, .vercel & zip archives
├── README.md                # GitHub overview & deploy instructions
├── README-DEPLOYMENT.md     # Detailed monetization & scaling notes
└── api/
    ├── create-order.js      # Server-side Razorpay Order creator + Firestore coupon validator
    ├── razorpay-webhook.js  # HMAC-SHA256 webhook -> 4-segment Firestore tx -> Resend email
    └── verify-license.js    # Public read-safe license verification endpoint
```

## Quick Deploy (GitHub → Vercel)

1. Push the **contents** of `ascend-exam-os/` (all 17 files, including `api/` and dotfiles) to GitHub (**Private** recommended for commercial products).
2. Import the repo into **Vercel** (*Framework Preset:* `Other`, *Root Directory:* `./`).
3. Add environment variables from `.env.example` under **Project Settings → Environment Variables**.
4. Redeploy — your HTTPS URL activates **PWA Install**, `/api/create-order`, `/api/razorpay-webhook`, and `/api/verify-license`.
5. Publish `firestore.rules` in Firebase Console → Firestore Database → Rules.
6. Protect `admin-portal.html` behind authentication (e.g., Cloudflare Access or a separate private deployment) before sharing your public sales link.

## Local Testing (Windows PowerShell)

```powershell
Copy-Item .env.example .env.local
npm install
npm i -g vercel
vercel dev
```

## Security Reminders

- Never commit `.env.local`, Firebase Admin SDK JSON keys, or Razorpay secrets to GitHub.
- Exam dates and patterns reflect verified late-2026 notifications and date listings as of **27 Dec 2026**; update `exam-catalog.json` via `admin-portal.html` whenever official 2027–28 calendars are published.
