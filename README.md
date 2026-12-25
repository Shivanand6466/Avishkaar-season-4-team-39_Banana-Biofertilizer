# Banana2Bio Seller Hub — Avishkaar Season 4 · Team 39

IoT-enabled cloud web platform for monitoring **submerged aqueous fermentation** of banana agricultural waste into experimental liquid bio-fertilizer formulations — covering procurement, drum scaling, live **ESP32 / Blynk** pH & TDS monitoring, water dilution guidance, QC safety locks, QR bottle labels, sales tracking, and a bilingual (**English / తెలుగు**) Farmer Verification View.

- **Live Web App:** https://banana2bio-seller-hub-81869051723.asia-south1.run.app

---

## Technical Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Frontend** | **HTML5, JavaScript (ES Modules), Tailwind CSS** | Responsive seller dashboard, forms, Action Alerts popup, text-only AI Assistant, and mobile Farmer QR View. |
| **Visual Gauges** | **Inline SVG Gauges** | Live **TDS & pH** semi-circle gauges with shaded green target intervals and unsafe red zones. |
| **Build Tool** | **Vite** (`^6.2.0`) | Bundles and optimizes frontend assets for fast loading. |
| **Backend / API** | **Node.js 22 + Express** (`^4.21.2`) | Serves the web app and handles Blynk ESP32 sync, QR generation, and public batch verification routes. |
| **Cloud Hosting** | **Google Cloud Run** (`asia-south1`, Mumbai) | Live HTTPS hosting with zero local installation needed. |
| **Authentication** | **Firebase Auth (Google Sign-In)** | Secures seller login with server-side token verification (`firebase-admin`). |
| **Database & Security** | **Cloud Firestore + `firestore.rules`** | Persists batches, drums, readings, bottling runs, orders, and lab assays with owner-only rules and immutable rejection tombstones. |
| **IoT Bridge** | **ESP32 + Blynk IoT Cloud REST API** | Reads live **pH & TDS** data from Blynk Cloud while keeping the Blynk Auth Token stored server-side. |
| **QR & Alerts** | **`qrcode` (`^1.5.4`) + WhatsApp Share** | Generates printable QR stickers for `APPROVED` batches and shareable **English / తెలుగు** farmer alerts. |

---

## Repository Structure

```text
Avishkaar-season-4-team-39_Banana-Biofertilizer/
├── index.html                          # Entry HTML page
├── package.json                        # Node.js dependencies & scripts
├── bun.lock                            # Lockfile
├── vite.config.js                      # Vite build config
├── server.js                           # Express API, Blynk Cloud bridge, QR & public batch routes
├── src/
│   ├── main.js                         # Dashboard UI, SVG gauges, alerts popup, Farmer QR view
│   ├── domain.js                       # Batch recipes, target intervals, dilution math, notifications
│   └── firebase.js                     # Firebase client SDK setup & auth helpers
├── firestore.rules                     # Owner-scoped Cloud Firestore security rules
├── firebase-blueprint.json             # Collection schema reference
├── firebase-applet-config.json         # Public Firebase web config (no private keys)
├── .firebaserc                         # Firebase project alias
├── .gcloudignore                       # Cloud Run deploy rules
├── .gitignore                          # Excludes node_modules/, dist/, and .env secrets
├── BioReactor_Controller_Blynk__1_.ino # ESP32 Arduino sketch for Blynk IoT
└── README.md
```

---

## Batch Target Intervals (100 L Scale)

| Batch | Crop Growth Stage | Target TDS | Target pH | 100 L Formulation |
| :--- | :--- | :--- | :--- | :--- |
| **Batch M1–3** | Months 1–3 | `600–800 ppm` | `6.2–6.8` | Banana leaves 15 kg · Pseudostem 5 kg · Drumstick leaves 3 kg · Jaggery 2 kg · Water 100 L |
| **Batch M4–6** | Months 4–6 | `900–1200 ppm` | `6.2–6.8` | Banana leaves 10 kg · Pseudostem 10 kg · Flower buds 2 kg · Jaggery 2 kg · Water 100 L |
| **Batch M7–8** | Months 7–8 | `1200–1400 ppm` | `6.2–6.8` | Pseudostem 16 kg · Bunch stalks 6 kg · Wood ash 1 kg · Jaggery 2 kg · Water 100 L |
| **Batch M9–10** | Months 9–10 | `1400–1600 ppm` | `6.2–6.8` | Pseudostem 15 kg · Banana peels 8 kg · Jaggery 2 kg · Water 100 L |

- **Process:** Submerged aqueous fermentation (**12–15 days**), kept separate from crop growth stage (**Months 1–10**).
- **Water Dilution Formula:** `V_water = V_liquid × (TDS_current − TDS_target) / (TDS_target − TDS_water)`
- **Safety Lock:** Bottling stays locked whenever `TDS > 2500 ppm`, `pH` is outside `3.8–8.0`, or any Auto-Reject QC odour/mold tag is logged.
- **Scientific Honesty:** TDS tracks total dissolved ions/salts — not exact NPK%. Do not claim exact NPK ratios without a verified Laboratory Ion Assay.

---

## Run Locally

```bash
npm install
npm run build
npm start
```

> **Note:** Never commit real Blynk Auth Tokens or Wi-Fi passwords to a public repository. Enter your live Blynk token securely inside the **Sensors & Blynk** page after signing in.
