# Banana Bio-Fertilizer — Banana2Bio Seller Hub

**Team Quad Core · AITAM**  
IoT-enabled decentralized platform for monitoring submerged aqueous fermentation of banana agricultural waste into experimental liquid bio-fertilizer formulations.

- **Live Web App:** https://banana2bio-seller-hub-81869051723.asia-south1.run.app

> **Important Experimental Notes**
> - Uses **submerged aqueous fermentation** (12–15 days), kept separate from the target crop growth stage (Months 1–10).
> - All four formulations are experimental — **exact NPK percentages are not claimed** without a laboratory ion assay.
> - **TDS** measures total dissolved conductive ions/salts, not individual N, P, or K levels.

---

## Repository Structure

```text
banana-biofertilizer/
├── web-app/            # Live Cloud Run web app (Node.js + Express + Vite + Firebase + Blynk ESP32)
│   ├── src/            # main.js, domain.js, firebase.js
│   ├── server.js       # Express API, Blynk Cloud bridge, QR verification endpoint
│   ├── firestore.rules # Owner-scoped Firestore security rules
│   └── BioReactor_Controller_Blynk__1_.ino
├── python-dashboard/   # Local Python dashboard & FastAPI backend (Streamlit + SQLite)
│   ├── app.py
│   ├── pages/
│   ├── backend/
│   ├── database/
│   ├── ai/
│   ├── hardware/
│   └── utils/
└── README.md
```

---

## Target Batch Intervals (100 L Scale)

| Batch | Crop Growth Stage | Target TDS | Target pH | 100 L Formulation |
| :--- | :--- | :--- | :--- | :--- |
| **Batch M1–3** | Months 1–3 | `600–800 ppm` | `6.2–6.8` | Banana leaves 15 kg · Pseudostem 5 kg · Drumstick leaves 3 kg · Jaggery 2 kg · Water 100 L |
| **Batch M4–6** | Months 4–6 | `900–1200 ppm` | `6.2–6.8` | Banana leaves 10 kg · Pseudostem 10 kg · Flower buds 2 kg · Jaggery 2 kg · Water 100 L |
| **Batch M7–8** | Months 7–8 | `1200–1400 ppm` | `6.2–6.8` | Pseudostem 16 kg · Bunch stalks 6 kg · Wood ash 1 kg · Jaggery 2 kg · Water 100 L |
| **Batch M9–10** | Months 9–10 | `1400–1600 ppm` | `6.2–6.8` | Pseudostem 15 kg · Banana peels 8 kg · Jaggery 2 kg · Water 100 L |

Hard bottling safety lock applies above **2500 ppm TDS** or outside **pH 3.8–8.0**, or whenever any Auto-Reject QC tag is logged.

---

## Quick Start

### 1. Live Web App (`web-app/`)
```bash
cd web-app
npm install
npm run build
npm start
```
Includes SVG TDS/pH semi-circle gauges, per-batch target windows, mass-balance **Water Dilution Calculator**, English/Telugu **Farmer Notifications** (Copy / WhatsApp), **Action Alerts** popup, Blynk Cloud ESP32 sync (tokens stored server-side), QR bottle labels, and the public `?batch=<ID>&owner=<UID>` Farmer Verification View.

### 2. Python / Streamlit Dashboard (`python-dashboard/`)
```bash
cd python-dashboard
python -m venv .venv
source .venv/bin/activate   # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
streamlit run app.py
```
*(Optional FastAPI backend: `uvicorn backend.api:app --host 0.0.0.0 --port 8000 --reload`.)*

---

## Security Hygiene
No Blynk Auth Tokens, `.env` secrets, `hardware/config.h` files, runtime SQLite databases, `node_modules/`, or build artifacts (`dist/`) are committed to this repository.
