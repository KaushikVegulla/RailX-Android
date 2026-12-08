# 🚂 RailX

### Search. Book. Watch the waitlist. Cancel with the refund known in advance.

[![Android CI](https://github.com/KaushikVegulla/RailX-Android/actions/workflows/android.yml/badge.svg)](https://github.com/KaushikVegulla/RailX-Android/actions/workflows/android.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-1.7.5-4285F4?style=for-the-badge&logo=android&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth_%2B_Postgres-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**RailX is a native Android railway journey demo** — train search, demo bookings with test checkout, live status, and a set of tools no other railway app in this space ships together. Current version **1.14.0**. It is an academic project and is **not affiliated with IRCTC, CRIS, or Indian Railways**. Demo bookings are **not valid railway tickets**.

✨ Features • 📸 Screenshots • 🧠 How It Works • 🗂️ Project Layout • 🛠️ Run It Locally • 🧪 Tests • 🔒 Honesty Rules • 🚧 Known Limits

---

## ✨ What makes RailX different

| Feature | What it does | Since |
| --- | --- | --- |
| **Cancellation Advisor** | Every booking card shows the live refund quote and the cancel-by deadline, from the official IRCTC refund slabs coded in `data/RefundPolicy.kt` | v1.10.7 |
| **Trip Day companion** | One screen per travel day: departure countdown, reach-station-by time, passengers, live status, and a TDR coach | v1.11.0 |
| **Group fare splitter** | Splits a booking's fare equally across passengers (₹1 remainders spread over the first passengers) with a WhatsApp-ready summary | v1.11.0 |
| **Delay-refund / TDR coach** | When a booked train runs 3h+ late, explains full-refund / TDR eligibility and walks through the claim | v1.11.0 |
| **Train Watch** | Watch a train + date + class; RailX re-checks about every 6 hours and notifies you when the status improves (for example WL 14 moving to RAC 2) | v1.12.0 |
| **Waitlist predictor** | A transparent heuristic percentage + band (Very likely / Likely / Borderline / Unlikely) from queue position, days left, class, and quota — always labelled a RailX estimate, never official data | v1.12.0 |

Core, underneath all of that: train search on live RailRadar data with a bundled **10,723-station offline directory** and 10-minute search cache; PNR status that resolves RailX-issued PNRs from your own bookings first; Supabase Auth sign-in by email **or user ID**; bookings pushed to your account's cloud storage when made or cancelled, and **pulled back down on sign-in**, so a reinstall restores My journeys; Razorpay test checkout (Cards / Netbanking / Wallet — UPI is disabled on the test account); MPIN + biometric unlock; dark / light themes with a Liquid Glass look.

---

## 📸 Screenshots

All four shots are frames from the app running on a real phone (v1.13.0, November 2026), cropped only to remove the phone status bar. No mockups.

### Home — find your train

![Home: find your train](docs/screenshots/01-home.png)

New Delhi (NDLS) → Mumbai Central (MMCT), journey date **20 Nov 2026**, All Classes, quota **GN – General**, with a star to save the route as a favourite and a single **Search trains** button. The greeting is personal because the home screen belongs to the signed-in account.

### More — everything in one place

![More: enquiries, account, appearance](docs/screenshots/02-more.png)

**Enquiries:** PNR enquiry, Live train status, Train Watch, My bookings. **Account:** Profile & logout, Generate PIN, Tatkal Aadhaar link. **Appearance:** theme. This is the hub the six features above hang off — Train Watch and My bookings live here, not buried in settings.

### PNR status

![PNR status: 10-digit PNR, get live status](docs/screenshots/03-pnr-status.png)

A 10-digit PNR and **GET LIVE STATUS**. RailX-issued PNRs resolve from your own bookings first ("From your RailX bookings"); other PNRs go to RailRadar — which the free plan gates, so the app says so instead of inventing a status (see Known Limits).

### Live train status

![Live train status: train number, track now](docs/screenshots/04-live-status.png)

A train number and **TRACK NOW**. Live running status comes from the same RailRadar free-plan quota as search, so it works again after the key refresh that restored the full 100 requests/month.

---

## 🧠 How It Works

```
phone — Room mirror: bookings, watches, passengers, favourites
  │  Supabase Auth (email / user ID) → JWT
  ▼
Supabase Postgres (Row Level Security, per-user)
  profiles / bookings / passengers / favourite_routes
  │
  ├── Edge Functions — create-order / verify-payment
  │   (Razorpay test secrets live server-side only)
  └── RailRadar API — train search, live status
      (free plan: 100 requests/month)
```

- **Sign-in is cloud-first.** The session and profile come from Supabase; the on-device Room database is a mirror, not the source of truth. In v1.13.0 the sign-in path was cut to the auth call plus the profile fetch (favourites load after landing), measured at about **1 second** on-device, down from 5–6 seconds — and the Profile screen shows the last sign-in's timing breakdown.
- **Bookings sync both ways.** Pushed to the cloud when made or cancelled; pulled back down on sign-in (v1.14.0), which is what restores My journeys after a reinstall.
- **Payments never touch a secret on the phone.** The app asks the `create-order` Edge Function for an order, pays through Razorpay Checkout, and the `verify-payment` Edge Function verifies the signature server-side.
- **Transitions are per-screen opaque.** Every destination paints its own backdrop, the tab pill follows the settled screen, and back transitions run on stiff springs — so a swipe back never shows one screen through another.

---

## 🗂️ Project Layout

```
.
├── README.md                  — this file
├── app/
│   ├── build.gradle.kts       — version 1.14.0 (code 32); release is debug-signed + minified
│   └── src/main/java/com/kaushik/railway/
│       ├── MainActivity.kt    — NavHost, bottom bar, transitions
│       ├── AppViewModel.kt    — session, journey and booking state
│       ├── data/
│       │   ├── RefundPolicy.kt        — IRCTC refund slabs
│       │   ├── CancellationAdvisor.kt — live refund quote + deadline
│       │   ├── FareSplit.kt           — group fare splitter
│       │   ├── TdrCoach.kt            — 3h+ delay refund / TDR steps
│       │   ├── WlPredictor.kt         — waitlist estimate heuristic
│       │   ├── WatchStatus.kt         — Train Watch status ranking
│       │   ├── StationDirectory.kt    — 10,723-station offline directory
│       │   ├── repository/            — Supabase auth/sync, bookings, watches
│       │   ├── db/                    — Room entities, owner-scoped queries
│       │   └── work/WatchCheckWorker.kt — ~6h re-checks, notifications
│       ├── ui/
│       │   ├── screens/       — Home, Trips, PNR, More, TripDay, Watch
│       │   ├── components/    — shared cards, glass kit
│       │   └── theme/         — Liquid Glass theme, backdrop
│       └── supabase/          — GoTrue + PostgREST clients over OkHttp
├── supabase/
│   ├── schema.sql             — Postgres 17, RLS on all tables
│   ├── functions/             — create-order, verify-payment Edge Functions
│   └── README.md              — schema + deployment notes
├── backend/                   — optional Python Supabase-JWT / Razorpay test backend
├── docs/screenshots/          — the screenshots above, from the live app
└── .github/workflows/android.yml — CI: build + database-and-session-tests
```

---

## 🛠️ Run It Locally

**Requirements:** Android Studio, JDK 17+, Android SDK platform 35. Minimum Android 7.0 (API 24).

```sh
git clone https://github.com/KaushikVegulla/RailX-Android.git
cd Railway-Reservation-System-
cp local.properties.example local.properties
```

Set `sdk.dir` to your SDK path and `railradar.api.key` for live enquiries. Without a working provider, train search can display clearly marked sample data.

```sh
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
./gradlew :app:assembleRelease   # debug-signed, minified release build (~3.5 MB)
./gradlew :app:connectedDebugAndroidTest  # running emulator/device required
```

CI builds both APKs on every pull request and every push to `main`, and uploads them as the `railx-debug` and `railx-release` artifacts.

Accounts use Supabase Auth; the project URL and publishable key are public client configuration, safe in the app because every table has Row Level Security scoped to the signed-in user. **Never ship the secret / service_role key.** For backend-mediated Razorpay test payments, set `use.local.keys=false` and `backend.base.url` in `local.properties`, then follow [backend setup](backend/README.md). The `use.local.keys=true` mode is for academic experimentation with test keys only — `local.properties` is gitignored, but secrets injected into `BuildConfig` can be extracted from the APK.

---

## 🧪 Tests

```sh
./gradlew :app:testDebugUnitTest :app:lintDebug
./gradlew :app:connectedDebugAndroidTest   # emulator/device required
```

CI runs the same suite on every push and pull request: a **build** job (unit tests, lint, debug + release assemble) and a **database-and-session-tests** job (Room migrations, account isolation). Both are green on `main`.

---

## 🔒 Honesty Rules (non-negotiable)

- **No invented numbers.** Every figure in this README is from the code, CI, or on-device recordings.
- **No fake bookings.** Demo bookings are not real tickets. Cancelling one changes the demo record; it does not cancel a real railway ticket or issue a real refund. Refund quotes follow the IRCTC slabs coded in `RefundPolicy.kt`.
- **No fake predictions.** The waitlist percentage is a RailX estimate from a transparent heuristic — it is labelled as one everywhere it appears.
- **No fake availability.** On the free RailRadar plan, seat availability and foreign-PNR lookups return 403 — the app says so and falls back to clearly-marked demo availability instead of inventing seats.
- **No secrets in this repo.** The RailRadar key lives in the `RAILRADAR_API_KEY` repository secret; Razorpay secrets live in Supabase secrets. The publishable Supabase key is public client configuration.

---

## 🚧 Known Limits & Upgrade Path

- **RailRadar free plan (100 requests/month):** seat availability and foreign-PNR lookups are gated. The Developer plan (₹499 first month, then ₹999/month, 30,000 requests/month) unlocks them — no upgrade chosen yet.
- **Razorpay test account has UPI disabled** (Cards / Netbanking / Wallet only); enabling it is an account-side step.
- **Release-build payment sanity check still owed.** R8 now shrinks library code (the app's own classes are kept untouched in `proguard-rules.pro`); the release APK was verified to still contain the Supabase connection, the RailRadar key, and the Razorpay SDK, but a test payment on the release build has not been run yet.
- **v1.14.0 bookings restore is CI-verified;** on-device confirmation is pending.

---

## Version notes

| Version | What landed |
| --- | --- |
| 1.9.8 | Cloud-first Supabase sign-in; Room becomes a mirror |
| 1.10.0 | IRCTC refund engine; sign-in by email or user ID |
| 1.10.5 | 10,723-station offline directory; 10-minute search cache |
| 1.11.0 | Trip Day companion, group fare splitter, delay-refund / TDR coach |
| 1.12.0 | Train Watch, waitlist predictor |
| 1.12.1 | Swipe-back rework: every pop is a slide with parallax |
| 1.13.0 | Per-screen opaque backdrops, settled tab pill, faster sign-in |
| 1.14.0 | Performance pass (release build) + cloud bookings restore on sign-in |

## Scope

One-tap rebook, reuse of passengers from the last booking, seat preferences, PNR / live-status enquiries, and text ticket sharing are supported. Local cancellation changes the demo record; it does not cancel an actual railway ticket or issue a refund.
