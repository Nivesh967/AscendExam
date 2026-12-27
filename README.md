# AscendExam OS — Complete Bank, Insurance, SSC & Railway Prep SaaS (2026–28)

A customizable, offline-first preparation OS built for working professionals (default: **7:00 AM – 6:30 PM work protected**, **6h 30m exact sleep**, morning & evening study blocks) and full-time beginners — with separate **Client**, **Admin**, **Sales Page**, **Firestore Security Rules**, and **Razorpay Checkout / Webhook** backend modules.

## Complete Package Structure (17 Files)

```text
ascend-exam-os/
├── index.html               # Hub launcher & hybrid license verifier
├── sales-page.html          # Launch sales page (coupons + embedded Razorpay Standard Checkout modal)
├── client-app.html          # Aspirant app (18 exams in sidebar, custom schedule, vault, mocks, health, AI chat)
├── admin-portal.html        # Separate owner CMS (branding, pricing, exam JSON CMS, CA broadcasts, keys)
├── exam-catalog.json        # Editable 18-exam catalog (Dec 27, 2026 baseline)
├── manifest.json            # PWA install manifest
├── sw.js                    # Offline service worker (v2 — caches sales-page.html, bypasses /api/)
├── firestore.rules          # Production Firestore rules (null-safe admin checks + default deny)
├── package.json             # Node 18+ ESM + firebase-admin dependency for Vercel serverless API
├── vercel.json              # Security headers & Cache-Control: no-store for /api/
├── .env.example             # Environment variable template (NEVER commit real .env.local!)
├── .gitignore               # Blocks secrets, node_modules, .vercel & zip archives
├── README.md                # GitHub overview & quick deploy guide
├── README-DEPLOYMENT.md     # Detailed deployment, Firebase & monetization guide
└── api/
    ├── create-order.js      # Creates Razorpay Orders + validates Firestore coupons server-side
    ├── razorpay-webhook.js  # HMAC-SHA256 webhook -> 4-segment Firestore transaction -> Resend email
    └── verify-license.js    # Public read-safe license verification endpoint
