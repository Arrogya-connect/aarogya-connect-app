<div align="center">

<img src="https://img.shields.io/badge/AarogyaConnect-Rural%20Healthcare-2E8B57?style=for-the-badge&logo=heart&logoColor=white" alt="AarogyaConnect" height="40"/>

#  AarogyaConnect

### *Connecting Rural Patients to Specialized Healthcare*

[![React Native](https://img.shields.io/badge/React%20Native-Expo-0EA5E9?style=flat-square&logo=expo&logoColor=white)](https://expo.dev)
[![Node.js](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%20Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Vercel](https://img.shields.io/badge/Hosted%20on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

**AarogyaConnect** is a hybrid telemedicine platform engineered to bridge the healthcare gap between rural villages and urban specialists — built offline-first to operate reliably even on 2G/Edge networks.

[Features](#-key-features) · [Tech Stack](#️-tech-stack) · [Quick Start](#-quick-start) · [Architecture](#-architecture) · [API Docs](#-api-overview) · [Contributing](#-contributing)

</div>

---

##  The Problem We're Solving

Over 65% of India's population lives in rural areas with limited access to specialist healthcare. Poor connectivity, long travel distances, and shortage of doctors create a massive care gap. AarogyaConnect puts a specialist in every ASHA worker's pocket — even without a stable internet connection.

---

##  Key Features

###  Offline-First Resilience
The app is designed to work without internet. Data never gets lost.

- **Store-and-Forward** — Forms, photos, and videos are encrypted and queued locally when offline
- **Auto-Sync** — `SyncManager.ts` automatically pushes pending records the moment connectivity is restored
- **Persistent Retry Logic** — Handles flaky 3G/2G connections gracefully without data loss or duplicate submissions

<img width="810" height="698" alt="image" src="https://github.com/user-attachments/assets/6d125eb7-3516-4093-9e24-d1e786b8cc82" />

<img width="655" height="552" alt="image" src="https://github.com/user-attachments/assets/1f4a80ee-86c0-457f-a3f5-ea2960d44908" />


###  Secure Direct Upload
Heavy medical files never bottleneck your server.

- **Zero Server Load** — X-Rays, MRI scans, and videos upload directly from the device to Cloudinary
- **Signed URLs** — Every upload is authorized with a time-limited cryptographic signature from the backend, preventing unauthorized access

###  Hybrid Security Model
Session integrity you can act on instantly.

- **Opaque Session Tokens** — Centralized session management (no stateless JWTs) enables an instant "Kill Switch" in case of device theft or compromise
- **Encrypted Local Storage** — Queued patient records are encrypted at rest on-device

###  End-to-End Doctor Portal Loop

```
ASHA Worker uploads data
        ↓
  Backend notifies Doctor
        ↓
  Doctor reviews high-res media
        ↓
  Doctor writes prescription
        ↓
  App downloads prescription to patient record
```

---

##  Tech Stack

| Layer | Technology | Language |
|---|---|---|
|  Mobile App | React Native (Expo) | TypeScript |
|  Backend API | Node.js + Express | JavaScript |
|  Database | MongoDB Atlas | NoSQL |
|  Media Storage | Cloudinary CDN | — |
|  Hosting | Vercel (Serverless) | — |

---

## 🚀 Quick Start

### Prerequisites

- [Node.js](https://nodejs.org) v18 or higher
- [Expo Go](https://expo.dev/go) installed on your Android or iOS device

### 1. Clone & Install

```bash
git clone https://github.com/Arrogya-connect/aarogya-connect-app.git
cd aarogya-connect-app
npm install
```

### 2. Run the App

```bash
npx expo start
```

Scan the QR code with Expo Go on your phone.

> **Note:** The app is pre-configured to connect to the production backend at `processed-backend.vercel.app`. No environment setup is needed to get started.

### 3. Test Credentials

| Field | Value |
|---|---|
| Username | `demo` |
| Password | `secret123` |

---

##  Project Structure

```
aarogya-connect-app/
│
├── app/                          # React Native (Expo) frontend
│   ├── components/
│   │   └── ChatbotForm.tsx       # Main patient intake form
│   ├── services/
│   │   └── SyncManager.ts        # Offline queue & auto-sync logic
│   └── ...
│
├── backend/                      # Node.js + Express API server
│   └── src/
│       ├── controllers/          # Business logic handlers
│       ├── models/               # MongoDB schemas
│       └── ...
│
└── README.md
```

---

##  Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Mobile App (Expo)                  │
│                                                      │
│   ChatbotForm  ──►  SyncManager  ──►  Encrypted      │
│   (Patient UI)       (Queue)          Local Store    │
└───────────────────────────┬─────────────────────────┘
                            │  (Online) HTTPS
                            ▼
┌─────────────────────────────────────────────────────┐
│              Backend API (Vercel Serverless)         │
│                                                      │
│   Auth (Sessions) │ Cloudinary Sign │ Notifications  │
└─────────┬─────────────────┬───────────────────────── ┘
          │                 │ Signed URL
          ▼                 ▼
   ┌─────────────┐   ┌───────────────┐
   │ MongoDB     │   │  Cloudinary   │
   │ Atlas       │   │  (X-Ray/MRI)  │
   └─────────────┘   └───────────────┘
```

---

##  API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Authenticate ASHA worker / Doctor |
| `POST` | `/api/auth/logout` | Revoke session (Kill Switch) |
| `POST` | `/api/records` | Submit patient record |
| `GET` | `/api/records/:id` | Fetch patient record |
| `GET` | `/api/upload/sign` | Get signed Cloudinary upload URL |
| `POST` | `/api/prescriptions` | Doctor submits prescription |
| `GET` | `/api/prescriptions/:recordId` | Download prescription |

> Full API documentation is available in [`/backend/docs/api.md`](./backend/docs/api.md).

---

##  Security Notes

- All API communication is over **HTTPS**
- Session tokens are **opaque** and managed server-side — not decoded client-side
- Cloudinary upload signatures **expire** — preventing replay attacks
- Patient data stored locally is **encrypted** before being written to device storage
- This project is intended for use in compliance with applicable health data regulations (DPDPA, etc.)

---

##  License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">


**AarogyaConnect** — *Healthcare should reach everyone, everywhere.*

</div>

