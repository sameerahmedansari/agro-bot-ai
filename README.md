# 🌾 Agro-Bot AI

> **Author:** Sameer Ahmed Ansari ([@sameerahmedansari](https://github.com/sameerahmedansari))

**Autonomous Agricultural Robotics & Soil Monitoring Automation System** — Built by Sameer Ahmed Ansari.

Agro-Bot AI combines an embedded-ready **C Soil & Crop Decision Engine** with a **Trilingual Smart Agriculture Progressive Web App (PWA)** supporting Kannada, Hindi, and English, offline caching, NPK dosage computation, plant pathology guidance, and Capacitor Android packaging.

---

## ✨ Core Capabilities

- **Soil & Crop Intelligence (`src/agribot.c`)**: Lightweight C CLI engine for soil-type crop matching (Black, Red, Sandy, Loamy), moisture-based irrigation scheduling, pest/disease symptom triage, and weather-precaution alerts.
- **Trilingual Field Assistant (`app.js`, `index.html`)**: Instant switching between English, Kannada (`ಕನ್ನಡ`), and Hindi (`हिंदी`) with Web Speech API voice synthesis.
- **Plant Pathology & NPK Calculator**: Leaf symptom diagnostic workflow, treatment dosage guidance, and Karnataka land-unit (`Guntha` / `Acre`) NPK fertilizer calculations.
- **Offline-First PWA & Mobile Build (`sw.js`, `manifest.json`, `capacitor.config.json`)**: Service-worker asset caching for low-connectivity rural environments and Capacitor Android readiness.

---

## 📁 Project Structure

```text
agro-bot-ai/
├── src/
│   └── agribot.c           # C-based soil, irrigation & crop advisory prototype
├── index.html              # Responsive PWA interface
├── app.js                  # Trilingual state, voice synthesis & agronomy logic
├── manifest.json           # Web App Manifest
├── sw.js                   # Offline Service Worker cache
├── capacitor.config.json   # Android Capacitor configuration
├── package.json            # Scripts & Capacitor dependencies
└── README.md
```

---

## 🚀 Quick Start

### 1. Run the C Soil & Crop Prototype
```bash
gcc src/agribot.c -o agribot
./agribot
```

### 2. Run the Web / PWA Suite
```bash
npm install
npm start
```

---
*Built by Sameer Ahmed Ansari*
