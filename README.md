<div align="center">
  <img src="https://img.icons8.com/color/120/000000/shield.png" alt="PayMigo Logo" />
  <h1 align="center">PayMigo (GigKavach GeoTruth™)</h1>
  <p align="center">
    <strong>Advanced Parametric Micro-Insurance for the Gig Economy, Powered by AI-Driven Geo-Intelligence.</strong>
    <br />
    <br />
    <a href="#-architecture">Architecture</a> •
    <a href="#-tech-stack">Tech Stack</a> •
    <a href="#-project-structure">Structure</a> •
    <a href="#-getting-started">Getting Started</a> •
    <a href="#-geotruth-ai">GeoTruth™ AI</a> •
    <a href="#-key-features">Features</a>
  </p>
</div>

---

> [!NOTE]
> *PayMigo is an insurance platform designed to solve the "ground truth" problem in the gig economy. By utilizing real-time data feeds and proprietary ML models, we provide instantaneous payouts for climate and socio-political disruptions.*

## 💡 The Problem
The gig economy backbone (Swiggy, Zomato, Uber) employs millions of daily-wage workers. When extreme climate events (floods, monsoons) or civil disruptions (curfews, strikes) occur, their income drops to zero. Traditional insurance is too slow and bureaucratic for these workers. 

**PayMigo** eliminates claims departments entirely using **Parametric Triggers** to execute payouts instantaneously.

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph "Client Tier"
        A[Worker/Admin Dashboard - React]
    end

    subgraph "Logic Tier"
        B[Node.js / Express Backend]
        F[Firebase Admin / JWT Auth]
    end

    subgraph "Data Tier"
        C[(PostgreSQL / Prisma ORM)]
        G[Razorpay Payment Gateway]
    end

    subgraph "Intelligence Tier (GeoTruth™)"
        D[FastAPI ML Services]
        E["7+ Specialized ML Models (LSTM, BERT, XGBoost)"]
    end

    A <-->|REST API| B
    B <-->|ORM| C
    B <-->|Inference| D
    D <-->|Models| E
    B <-->|Auth| F
    B <-->|Payments| G
```

### Core Components:
1.  **Frontend**: High-performance React (Vite) dashboard with real-time data visualization.
2.  **Backend**: Node.js orchestrator managing business logic, security, and payment integrations.
3.  **ML Services**: Python-based FastAPI service running a suite of 7 specialized models for risk prediction and fraud detection.
4.  **Persistence**: PostgreSQL database with Prisma for type-safe database access and migrations.

---

## 🛠️ Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite, TypeScript, Tailwind CSS, Framer Motion, i18next |
| **Backend** | Node.js, Express, Prisma ORM, Firebase Admin SDK, Razorpay SDK |
| **Intelligence** | Python 3.9+, FastAPI, Scikit-learn, XGBoost, Pandas, NumPy, BERT |
| **Database** | PostgreSQL, Redis (Optional) |

---

## 📂 Project Structure

```text
PayMigo_Final/
├── backend/                # Node.js API Service
│   ├── prisma/             # DB Schema & Migrations
│   ├── routes/             # API Endpoints
│   └── config/             # Security Configurations
├── Paymigo_Frontend/       # React Web Application
│   └── web/                # Core frontend logic
├── ml-services/            # Python ML Suite
│   └── ML-Service/         # FastAPI Inference Server
│       ├── app/models/     # Pre-trained ML weights
│       └── app/pipelines/  # Data processing pipelines
└── Features_tobe_implemented/ # Future Roadmap & Analysis
```

---

## 🚀 Getting Started

### 1. Repository Setup
```bash
git clone <repository-url>
cd PayMigo_Final
```

### 2. Backend Configuration
```bash
cd backend
npm install
# Configure your .env (refer to .env.example)
npx prisma generate
npx prisma db push
npm start
```

### 3. Frontend Configuration
```bash
cd Paymigo_Frontend/web
npm install
# Configure your .env (Firebase & API keys)
npm run dev
```

### 4. ML Services Configuration
```bash
cd ml-services/ML-Service
python -m venv venv
source venv/bin/activate  # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

---

## 🛡️ GeoTruth™ AI Intelligence

Our proprietary **GeoTruth™** layer consists of 7 specialized models ensuring platform solvency and fraud prevention:

1.  **Risk Forecaster (LSTM)**: 7-day predicted risk forecasting across delivery zones.
2.  **Curfew NLP (BERT/TF-IDF)**: Real-time news scraping for local socio-political unrest.
3.  **GPS Spoofing Shield (Random Forest)**: Multi-layered detection of location fabrication.
4.  **Fraud Detector (Isolation Forest)**: Anomaly detection for zero-day fraud tactics.
5.  **Zone Clusterer (K-Means)**: Dynamic risk-based zoning for delivery hubs.
6.  **Premium Engine (XGBoost)**: Dynamic policy pricing based on live risk metrics.
7.  **Trigger Classifier (Random Forest)**: Instant validation of parametric payout events.

---

## 💎 Key Features

- **Live Risk Heatmaps**: Real-time spatial risk visualization for gig workers.
- **Parametric Payouts**: Instant insurance disbursements via Razorpay without claims filing.
- **Loyalty Pool**: Gamified bonus system for claim-free periods.
- **Admin Command Center**: Complete transparency into fraud queues and market analytics.

---

<div align="center">
  <br />
  <strong>Built for impact. Engineered for survival. 🚀</strong>
</div>
