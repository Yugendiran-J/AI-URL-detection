# Phishing Shield: AI-Based Phishing URL Detection & Real-Time Prevention System

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Node: v18+](https://img.shields.io/badge/Node.js-v18+-green.svg)
![React: 18](https://img.shields.io/badge/React-18-blue.svg)
![Python: 3.11](https://img.shields.io/badge/Python-3.11-yellow.svg)
![Extension: Manifest%20V3-Active](https://img.shields.io/badge/Chrome%20Extension-Manifest%20V3-brightgreen.svg)

## Overview
**Phishing Shield** is a production-grade cybersecurity platform that prevents users from navigating to fraudulent, typosquatted, and lookalike domains (e.g. `instagrarn.com`, `paypaI.com`, `faceb00k.com`).

Unlike passive scanners, Phishing Shield combines a **Manifest V3 Chrome Extension** that intercepts DOM anchor clicks prior to browser navigation, an **Express.js explainable detection engine**, a **MySQL relational repository**, and a **Scikit-learn Random Forest ML classifier**.

---

## Architecture Diagram

```
+-------------------------------------------------------------------------+
|                         User Browsing Workflow                          |
|                                                                         |
|  [ User clicks link in Chrome ] ---> [ Content Script (Capture Event) ] |
|                                                    |                    |
|                                                    v                    |
|  [ Red Security Warning Screen ] <--- [ Block / Warning Decision ]      |
+----------------------------------------------------+--------------------+
                                                     |
                                                     v (HTTP REST API)
+----------------------------------------------------+--------------------+
|               Express.js Multi-Layer Detection Backend                  |
|                                                                         |
|  1. Known Threat Feed Lookup (MySQL)                                    |
|  2. Canonical Brand Whitelist Check                                     |
|  3. Typosquat / Homoglyph Detection (Levenshtein + Leet-speak mapping)  |
|  4. Structural Heuristics (IP Host, Non-standard Port, High Entropy)   |
|  5. Optional AI/ML Classifier Query (Random Forest Probability)        |
+--------------------------+------------------------------+---------------+
                           |                              |
                           v                              v
                +---------------------+        +---------------------+
                |    MySQL Database   |        |  Python AI Service  |
                |  (phishing_shield)  |        |  (Scikit-learn RF)  |
                +---------------------+        +---------------------+
```

---

## Tech Stack
- **Frontend**: React 18, Vite, Tailwind CSS, Lucide React, Recharts, Axios, React Router.
- **Backend**: Node.js, Express.js, MySQL2, JWT, bcryptjs, Helmet, Express Rate Limit.
- **Database**: MySQL 8.0 with foreign keys, timestamps, indexes, and JSON diagnostic fields.
- **AI/ML**: Python 3.11, Scikit-learn Random Forest Classifier, Pandas, NumPy, Joblib, Flask.
- **Extension**: Google Chrome Manifest V3, Service Workers, Content Script event capture.

---

## Directory Layout
```
phishing-protection-system/
│
├── frontend/             # React 18 + Vite cybersecurity web application
├── backend/              # Node.js + Express REST API & Detection Engine
├── database/
│   ├── schema.sql        # MySQL 8.0 schema DDL
│   └── seed.sql          # Baseline threat signatures and demo users
├── browser-extension/    # Manifest V3 pre-navigation interception extension
├── ai-service/           # Scikit-learn model, feature extractor & Flask inference API
├── docs/
│   ├── API_DOCUMENTATION.md
│   └── SETUP_GUIDE.md
└── README.md
```

---

## Quick Start
1. **Database**: Import `database/schema.sql` and `database/seed.sql` into MySQL Workbench.
2. **Backend**:
   ```bash
   cd backend
   npm install
   npm test
   npm start
   ```
3. **Frontend**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. **AI Microservice (Optional)**:
   ```bash
   cd ai-service
   pip install -r requirements.txt
   python train_model.py
   python app.py
   ```
5. **Extension**: Open `chrome://extensions`, enable **Developer mode**, and **Load unpacked** from `browser-extension`.
