# 💧 AquaPulse AI

**Smart Water Quality & Tank Safety Monitor**
*"See What You Drink Before You Use It"*

![Status](https://img.shields.io/badge/status-proposed%20%2F%20in%20development-yellow)
![Hardware](https://img.shields.io/badge/hardware-ESP32-blue)
![Stack](https://img.shields.io/badge/stack-MERN-green)
![AI](https://img.shields.io/badge/AI-scikit--learn%20%2B%20RAG-purple)

> **Project status:** AquaPulse AI is a proposed system. This README is the design and build guide. Accuracy figures below are **targets**, not measured results.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Problem Statement](#2-problem-statement)
3. [Features](#3-features)
4. [How It Works](#4-how-it-works)
5. [System Architecture](#5-system-architecture)
6. [Data Flow Diagrams](#6-data-flow-diagrams-dfd)
7. [Entity Relationship Diagram](#7-entity-relationship-diagram-erd)
8. [Water Quality Rules](#8-water-quality-rules)
9. [Hardware](#9-hardware)
10. [Step-by-Step Build Guide](#10-step-by-step-build-guide)
11. [API Design](#11-api-design)
12. [Testing Plan](#12-testing-plan)
13. [Budget](#13-estimated-budget)
14. [Safety, Privacy and Limitations](#14-safety-privacy-and-limitations)
15. [Future Scope](#15-future-scope)
16. [Team](#16-team)

---

## 1. Overview

AquaPulse AI is a low-cost system that monitors water **quality** and **level** in household and hostel storage tanks.

- An **ESP32 sensor node** measures water level, TDS, turbidity, pH and temperature.
- A **MERN web app** stores the readings and shows them on a dashboard.
- **Machine learning** estimates when the tank needs cleaning, water usage and time to empty or refill.
- **AquaBot**, a RAG chatbot, explains live readings in Hindi, English or Hinglish.

## 2. Problem Statement

| Problem | Effect |
|---|---|
| No quality visibility | Users cannot see changes in TDS, pH or turbidity |
| Overflow and dry running | Water and electricity are wasted, and the pump can be damaged |
| Irregular cleaning | Tanks are cleaned only after visible dirt or odour |
| Raw numbers | "620 ppm" or "6.2 pH" does not tell a user what to do |

## 3. Features

- Near real-time monitoring of TDS, pH, turbidity and temperature
- Tank level tracking with automatic pump cutoff
- Green / Yellow / Red safety status
- Cleaning-due prediction and usage estimation
- Trend graphs, alerts and a maintenance log
- Multilingual AquaBot chat

## 4. How It Works

| Step | Stage | What happens |
|---|---|---|
| 1 | **Sense** | Probes measure the water; the ultrasonic sensor measures distance to the surface |
| 2 | **Process** | ESP32 filters noise, applies calibration and temperature compensation, and computes tank percentage |
| 3 | **Protect** | ESP32 switches the relay at set high and low levels, without needing the internet |
| 4 | **Transmit** | Readings go to the Node.js API as JSON, normally once a minute |
| 5 | **Store and classify** | Backend validates, stores and assigns a status |
| 6 | **Predict** | ML layer analyses 7–15 days of data |
| 7 | **Explain** | AquaBot combines retrieved passages with the latest readings |
| 8 | **Act** | User sees alerts and records cleaning in the maintenance log |

## 5. System Architecture

```mermaid
flowchart LR
    subgraph Tank["Tank Node"]
        S[Sensors] --> E[ESP32]
        E --> R[Relay and Contactor]
        R --> P[Pump]
    end
    subgraph Server["Backend"]
        API[Node.js + Express API]
        DB[(MongoDB)]
        ML[Python ML Service]
        RAG[RAG Service: LangChain + ChromaDB]
    end
    UI[React Dashboard]
    LLM[LLM API]

    E -- "HTTPS / JSON" --> API
    API <--> DB
    API <--> ML
    API <--> RAG
    RAG <--> LLM
    UI <--> API
```

| Layer | Technology | Role |
|---|---|---|
| IoT sensing | JSN-SR04T, TDS, turbidity, pH, DS18B20 | Capture level and water parameters |
| Controller | ESP32, Wi-Fi, HTTPS, relay | Process, transmit, control pump |
| Backend | Node.js, Express.js, MongoDB | API, authentication, storage, alerts |
| ML | Python, scikit-learn | Cleaning prediction, usage estimation |
| Generative AI | LangChain, ChromaDB, LLM API | Grounded multilingual answers |
| Frontend | React, Chart.js or Recharts | Dashboard, graphs, log, chat |

## 6. Data Flow Diagrams (DFD)

**Notation:** rectangles are external entities, rounded shapes are processes, cylinders are data stores, and arrows are data flows.

### 6.1 Level 0: Context Diagram

The whole system as a single process.

```mermaid
flowchart LR
    SN[Sensors]
    U[User / Caretaker]
    PU[Pump Relay]
    L[LLM API]
    A([0.0 AquaPulse AI System])

    SN -- "raw readings" --> A
    A -- "on / off signal" --> PU
    U -- "login, questions, cleaning entry" --> A
    A -- "status, graphs, alerts, answers" --> U
    A -- "question + context + readings" --> L
    L -- "generated answer" --> A
```

### 6.2 Level 1: Main Processes

```mermaid
flowchart TB
    SN[Sensors]
    PU[Pump Relay]
    U[User / Caretaker]
    L[LLM API]

    P1([1.0 Acquire and Process Readings])
    P2([2.0 Control Pump])
    P3([3.0 Authenticate User])
    P4([4.0 Validate and Classify])
    P5([5.0 Predict Cleaning and Usage])
    P6([6.0 Show Dashboard and Alerts])
    P7([7.0 Record Maintenance])
    P8([8.0 Answer Queries: AquaBot])

    D1[(D1 users)]
    D2[(D2 devices)]
    D3[(D3 readings)]
    D4[(D4 alerts)]
    D5[(D5 maintenance_logs)]
    D6[(D6 knowledge base)]

    SN -- "raw signals" --> P1
    P1 -- "tank level" --> P2
    P2 -- "switch command" --> PU
    P1 -- "JSON reading + device key" --> P4
    D2 -- "device key, tank settings" --> P4
    P4 -- "validated reading + status" --> D3
    P4 -- "threshold breach" --> D4

    U -- "credentials" --> P3
    D1 -- "password hash" --> P3
    P3 -- "session token" --> U

    D3 -- "7-15 day history" --> P5
    D5 -- "last cleaning date" --> P5
    P5 -- "cleaning alert" --> D4
    P5 -- "estimates" --> P6

    D3 -- "latest and past readings" --> P6
    D4 -- "active alerts" --> P6
    P6 -- "status, graphs, alerts" --> U

    U -- "cleaning details" --> P7
    P7 -- "log entry" --> D5

    U -- "question" --> P8
    D3 -- "latest reading" --> P8
    D6 -- "relevant passages" --> P8
    P8 -- "prompt" --> L
    L -- "answer text" --> P8
    P8 -- "answer in user's language" --> U
```

### 6.3 Level 2: AquaBot (Process 8.0)

```mermaid
flowchart LR
    DOC[BIS IS 10500 extracts and maintenance guides]
    U[User]
    L[LLM API]

    P81([8.1 Split and Embed Documents])
    P82([8.2 Retrieve Passages])
    P83([8.3 Build Prompt])
    P84([8.4 Return Answer])

    V[(ChromaDB)]
    R[(readings)]

    DOC --> P81
    P81 -- "embeddings" --> V
    U -- "question" --> P82
    V -- "matching passages" --> P82
    P82 -- "passages + question" --> P83
    R -- "latest reading" --> P83
    P83 -- "grounded prompt" --> L
    L -- "draft answer" --> P84
    P84 -- "answer + reading used" --> U
```

## 7. Entity Relationship Diagram (ERD)

The five MongoDB collections are `users`, `devices`, `readings`, `alerts` and `maintenance_logs`. The fields and relationships below are a proposed schema.

```mermaid
erDiagram
    USERS ||--o{ DEVICES : owns
    DEVICES ||--o{ READINGS : sends
    DEVICES ||--o{ ALERTS : raises
    DEVICES ||--o{ MAINTENANCE_LOGS : has
    USERS ||--o{ MAINTENANCE_LOGS : records
    READINGS |o--o{ ALERTS : triggers

    USERS {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash
        string role
        string preferredLanguage
        date createdAt
    }
    DEVICES {
        ObjectId _id PK
        ObjectId userId FK
        string tankName
        string deviceKeyHash
        number capacityLitres
        number emptyDistanceCm
        number fullDistanceCm
        number lowLevelPercent
        number highLevelPercent
    }
    READINGS {
        ObjectId _id PK
        ObjectId deviceId FK
        number levelPercent
        number tdsPpm
        number turbidityNtu
        number ph
        number temperatureC
        string status
        date recordedAt
    }
    ALERTS {
        ObjectId _id PK
        ObjectId deviceId FK
        ObjectId readingId FK "optional"
        string type
        string severity
        string message
        boolean resolved
        date createdAt
    }
    MAINTENANCE_LOGS {
        ObjectId _id PK
        ObjectId deviceId FK
        ObjectId userId FK
        string activity
        string notes
        date performedAt
    }
```

| Relationship | Type | Meaning |
|---|---|---|
| User → Device | 1 : N | One user can manage several tank nodes |
| Device → Reading | 1 : N | Each node sends many readings |
| Device → Alert | 1 : N | Alerts belong to one tank |
| Reading → Alert | 0..1 : N | A prediction alert may have no single reading |
| Device → Maintenance log | 1 : N | Cleaning history per tank |
| User → Maintenance log | 1 : N | Records who did the work |

Suggested index: `readings { deviceId: 1, recordedAt: -1 }` for fast latest-value and history queries.

## 8. Water Quality Rules

Reference: BIS IS 10500:2012. Check current amendments before deployment.

| Parameter | Acceptable limit | Permissible limit (no alternate source) |
|---|---|---|
| pH | 6.5–8.5 | No relaxation |
| TDS | 500 mg/L | 2000 mg/L |
| Turbidity | 1 NTU | 5 NTU |

```mermaid
flowchart TD
    A[New reading] --> B{pH outside 6.5-8.5?}
    B -- Yes --> R[RED]
    B -- No --> C{TDS over 2000 or turbidity over 5?}
    C -- Yes --> R
    C -- No --> D{TDS over 500 or turbidity over 1?}
    D -- Yes --> Y[YELLOW]
    D -- No --> G[GREEN]
```

**Green covers only the measured parameters.** It does not certify the water as safe to drink.

## 9. Hardware

| Component | Purpose |
|---|---|
| ESP32 development board | Microcontroller with Wi-Fi |
| JSN-SR04T (preferred) or HC-SR04 | Water level |
| TDS sensor module | Dissolved solids (ppm) |
| Turbidity sensor module | Cloudiness |
| pH sensor kit | Acidity or alkalinity |
| DS18B20 waterproof sensor | Temperature and TDS compensation |
| Relay module (opto-isolated) | Drives a rated pump contactor |
| Float switch | Source (sump) level, **required for dry-run protection** |
| IP65+ enclosure, power supply, wiring | Protection and power |

### Suggested Pin Map

| Signal | ESP32 pin | Note |
|---|---|---|
| TDS (analog) | GPIO34 | ADC1 |
| Turbidity (analog) | GPIO35 | ADC1; divide 5 V output |
| pH (analog) | GPIO32 | ADC1; divide if above 3.3 V |
| DS18B20 data | GPIO4 | 4.7 kΩ pull-up to 3.3 V |
| Ultrasonic TRIG | GPIO25 | |
| Ultrasonic ECHO | GPIO33 | Level-shift from 5 V |
| Relay IN | GPIO26 | Confirm active-high or active-low |
| Float switch | GPIO27 | Use `INPUT_PULLUP` |

> ⚠️ **Mains safety:** keep mains wiring physically separate, use a fuse and earth leakage protection, and have a qualified electrician connect the pump.

## 10. Step-by-Step Build Guide

The repository has no source code yet. These steps show how to build it.

### Step 0: Prerequisites

- Arduino IDE (with ESP32 board support) or PlatformIO
- Node.js (LTS) and npm
- MongoDB (local or Atlas)
- Python 3.10+
- An LLM API key

### Step 1: Set Up the Repository

```bash
git clone https://github.com/<your-username>/aquapulse-ai.git
cd aquapulse-ai
mkdir -p firmware server client ml rag/docs docs
```

Proposed structure:

```text
aquapulse-ai/
├── firmware/      # ESP32 code
├── server/        # Express API
├── client/        # React dashboard
├── ml/            # training and prediction scripts
├── rag/           # AquaBot service and source documents
├── docs/          # circuit diagrams, calibration and test records
└── README.md
```

### Step 2: Assemble the Hardware

1. Wire the sensors using the pin map, powered from a low-voltage DC supply.
2. Mount the ultrasonic sensor vertically, away from the inlet and walls.
3. Keep at least 25 cm between the JSN-SR04T and the highest water level (blind zone).
4. Keep probes away from inlet splash and bottom sediment.
5. Shield the turbidity sensor from sunlight.
6. Test the relay with a safe low-voltage load before any pump connection.

### Step 3: Calibrate the Sensors

| Sensor | Method |
|---|---|
| Level | Compare with a measuring tape at five levels |
| TDS | Standard solution and reference meter |
| pH | pH 4.0, 6.86 and 9.18 buffers |
| Turbidity | Clear and progressively cloudy samples |

Record the calibration values in `docs/`. Low-cost pH probes are not suited to continuous immersion, so sample periodically or remove them for storage.

### Step 4: Write the Firmware

1. Take several samples per sensor and use the median.
2. Read TDS and pH at different moments to limit interference.
3. Apply calibration and temperature compensation.
4. Compute the level:

   ```text
   level % = (emptyDistance - measuredDistance) / (emptyDistance - fullDistance) × 100
   ```

   Clamp the result to 0–100.
5. Control the pump **locally**: ON at the low level, OFF at the high level, and always OFF if the sump is empty.
6. Turn the pump OFF if the level reading is invalid.
7. Send readings once a minute.
8. Keep Wi-Fi credentials and the device key in an untracked `secrets.h`.

### Step 5: Build the Backend

```bash
cd server
npm init -y
npm install express mongoose jsonwebtoken bcryptjs cors dotenv
```

Create `server/.env`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/aquapulse
JWT_SECRET=replace_with_a_long_random_string
ML_SERVICE_URL=http://localhost:8001
RAG_SERVICE_URL=http://localhost:8002
```

Then add the models from the ERD, the routes in [API Design](#11-api-design), device-key checks, input validation and the status rules.

Add this `.gitignore` in the repository root:

```gitignore
node_modules/
.env
secrets.h
__pycache__/
.venv/
chroma_db/
```

### Step 6: Build the Dashboard

```bash
cd ../client
npm create vite@latest . -- --template react
npm install
npm install recharts axios
npm run dev
```

Build: login, animated tank level, status badge, trend graphs, alerts, maintenance log and chat window. Check it on mobile and desktop.

### Step 7: Add the ML Models

```bash
cd ../ml
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install pandas scikit-learn joblib fastapi uvicorn
```

1. **Features:** 7–15 day turbidity and TDS averages, their slopes, and days since last cleaning.
2. **Baseline:** a rule-based threshold.
3. **Model:** regression or Random Forest, adopted only if it beats the baseline on labelled data.
4. **Usage estimate:** rate of level change × tank volume.
5. **Simulated data:** label it clearly and replace it with logged readings later.

### Step 8: Add AquaBot

```bash
cd ../rag
python -m venv .venv
source .venv/bin/activate
pip install langchain langchain-chroma langchain-text-splitters fastapi uvicorn
```

Also install the LangChain package for your chosen LLM and embedding provider.

1. Place BIS IS 10500 extracts and maintenance guides in `rag/docs/`. Confirm you may share them before committing them.
2. Split them into passages and store embeddings in ChromaDB.
3. For each question, retrieve passages and attach the latest reading.
4. Instruct the model to answer in the user's language, state the reading used, and refuse to certify water as safe without sufficient evidence.
5. Keep the API key on the server and send no personal identifiers to the LLM.

### Step 9: Integrate and Test

Run MongoDB, the ML service, the RAG service, the API and the dashboard. Point the ESP32 at the API, confirm readings appear, then run the [Testing Plan](#12-testing-plan). Disconnect Wi-Fi and check that pump control still works.

## 11. API Design

Proposed REST endpoints:

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/api/auth/register` | Create account | None |
| POST | `/api/auth/login` | Log in | None |
| POST | `/api/readings` | Sensor ingestion | Device key |
| GET | `/api/devices/:id/latest` | Latest status | User token |
| GET | `/api/devices/:id/history` | Trend data | User token |
| GET | `/api/devices/:id/maintenance` | View log | User token |
| POST | `/api/devices/:id/maintenance` | Add entry | User token |
| POST | `/api/chat` | Ask AquaBot | User token |

Every user route must also check that the device belongs to the logged-in user.

Example ingestion request (sample values only):

```http
POST /api/readings
x-device-key: <device-key>
Content-Type: application/json

{
  "deviceId": "<device-id>",
  "levelPercent": 72,
  "tdsPpm": 620,
  "turbidityNtu": 0.8,
  "ph": 7.2,
  "temperatureC": 24.5
}
```

This sample is **Yellow**, because TDS exceeds 500 mg/L but stays within 2000 mg/L.

## 12. Testing Plan

| Test | Method | Target |
|---|---|---|
| Water level accuracy | Tape comparison at five levels | Within ±2 cm |
| TDS calibration | Standard solution and reference meter | Within ±10% |
| pH calibration | Three buffer solutions | Within ±0.2 pH |
| Turbidity response | Increasingly cloudy samples | Consistent rising trend |
| Auto-cutoff relay | 20 high and low level trials, safe test load | 20/20 correct, within 3 s |
| ML alert trigger | Labelled or simulated trends | At least 80% detected; report false alerts |
| AquaBot accuracy | 30 reviewed questions, three language styles | At least 90% correct and source-supported |

Low-cost analog turbidity sensors cannot reliably resolve 1 NTU. Treat them as showing **relative change** unless validated against a laboratory meter. This also limits how far the Green/Yellow turbidity rule can be trusted.

## 13. Estimated Budget

| Component | Cost (INR) |
|---|---|
| ESP32 board | 450 |
| Ultrasonic sensor (JSN-SR04T) | 350 |
| TDS sensor module | 700 |
| Turbidity sensor module | 800 |
| pH sensor kit with probe | 2,000 |
| DS18B20 sensor | 150 |
| Relay module | 100 |
| Enclosure, wiring, power supply, misc. | 1,000 |
| **Total** | **5,550** |

Indicative December 2026 estimates. Excludes the pump, contactor, electrician charges, float switch, calibration solutions, hosting and LLM API usage.

## 14. Safety, Privacy and Limitations

- **Calibration drift:** clean and recalibrate sensors regularly.
- **Not a laboratory test:** the system cannot confirm water is free from microorganisms or toxic chemicals. Use a certified lab for health-critical cases or suspected illness.
- **Wi-Fi dependency:** dashboard, alerts and AquaBot need connectivity; level control runs locally.
- **AI errors:** predictions and chatbot answers are advisory only.
- **Data protection:** collect minimal data, use HTTPS, hash passwords, restrict access and allow data deletion.

## 15. Future Scope

- WhatsApp and SMS alerts
- Multi-tank and multi-building support
- Solar-powered, low-energy sensor node

**Use cases:** hostels, apartments, homes and schools.

## 16. Team

| Name | Role |
|---|---|
| Ritika Kumari | Team Leader |
| Shweta Kumari | Team Member |
| Khashi Kumari | Team Member |
