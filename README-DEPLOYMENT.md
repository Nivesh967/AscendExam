# AscendExam OS — Commercial SaaS & Downloadable App Package (v1.0)

Built for **Bank, Insurance, SSC & Railway** aspirants (2026–2028 cycles), featuring **completely separate Client & Admin apps**, zero pre-filled personal data, customizable working/sleep/study hours, 18 individual exam workspaces, IndexedDB offline vault, health & body transformation tools, Pomodoro focus bar, and AI doubt chat.

## Package Contents
| File | Purpose |
|---|---|
| `index.html` | Commercial SaaS landing page, pricing grid, license verifier & app launcher |
| `client-app.html` | Standalone Aspirant App (18 exams in sidebar, custom schedule, notes/videos, mocks, health, meditation, Pomodoro, AI chat, RPG progression) |
| `admin-portal.html` | Separate Owner/Admin Console (white-label branding, pricing editor, Exam CMS, daily CA publisher, license key generator, revenue analytics) |
| `exam-catalog.json` | Standalone editable catalog of 18 verified exams (Dec 27, 2026 baseline) |
| `manifest.json` & `sw.js` | PWA installability & offline caching when served over HTTPS |

## Option A — Use Instantly Offline (No Server Needed)
1. Unzip the folder.
2. Double-click `index.html` (or directly open `client-app.html` and `admin-portal.html`).
3. Changes made inside `admin-portal.html` (Brand Name, Exam Updates, Current Affairs Broadcasts, License Keys) automatically share with `client-app.html` on the **same browser/origin** via `localStorage`.
4. Students' uploaded PDFs, images, videos, and custom RPG portraits are stored locally in **IndexedDB** (high storage capacity, private, zero cloud cost).

## Option B — Deploy Online as a Real Installable SaaS App (Free Tier)
1. Create a free repository on **GitHub** and upload all files.
2. Connect the repo to **Vercel**, **Netlify**, or **Cloudflare Pages** (Framework Preset: *Other / Static*, Output Directory: `.`).
3. Your HTTPS URL immediately activates **PWA Install** (Windows, Android, iOS "Add to Home Screen").

## Option C — Scale & Sell to Paid Users
1. **Payments:** Set up **Razorpay Payment Pages** (India) / **Cosmofeed** / **Gumroad** / **Lemon Squeezy** and paste each tier's checkout link inside **Admin Portal → Brand & Pricing**.
2. **License Distribution:** Generate buyer keys (`ASCEND-XXXX-XXXX-XXXX`) in **Admin Portal → License Manager** and send the pre-formatted WhatsApp/Email welcome message after payment.
3. **Real-Time Multi-Device Cloud Sync (Production Upgrade):**
   - Enable **Firebase Authentication** + **Cloud Firestore** on `spark` (free) or `blaze` plan.
   - Collections recommended: `users/{uid}/profile`, `users/{uid}/appliedExams`, `users/{uid}/mocks`, `public/examCatalog`, `public/broadcasts`, `admin/licenses/{key}`.
   - Paste your Firebase config snippet inside `client-app.html` → Settings → Cloud Sync JSON hook, and protect `admin/` writes with a Firebase custom claim (`admin: true`).
4. **Separate Admin URL Security:** When hosting publicly, host `admin-portal.html` behind a private subdomain/route (e.g., Cloudflare Access / Netlify Password / Firebase Admin Auth) so customers only access `index.html` and `client-app.html`.

## Default Working-Professional Schedule Baseline
- **Working/Unavailable Hours:** 7:00 AM – 6:30 PM (11h 30m — untouched)
- **Sleep:** 11:00 PM – 5:30 AM (**6h 30m exact**)
- **Morning Active (5:30 AM – 7:00 AM · 1h 30m):** Hydration/breathwork (15m) → Study Block 1 (45m) → Workout (20m) → Prep/Shake (10m)
- **Evening Active (6:30 PM – 11:00 PM · 4h 30m):** Decompress/Meal (30m) → Study Block 2 (90m) → Dinner/Walk (30m) → Study Block 3 (45m) → Test/Error Log/1-7-30 Revision (45m) → Meditation/NSDR (15m) → Digital Sunset (15m)
- Every single timestamp updates dynamically when the user changes Wake Time, Sleep Duration, Work Start, or Work End inside the app.

## Disclaimer
Exam patterns and dates reflect verified late-2026 notifications and date listings as of **27 December 2026**. Official 2027–28 IBPS/SSC/RRB calendars are pending release; update `exam-catalog.json` via the Admin CMS whenever a new official notice drops.
