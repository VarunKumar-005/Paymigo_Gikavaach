<div align="center">
  <img src="https://img.icons8.com/color/120/000000/shield.png" alt="PayMigo Logo" />
  <h1 align="center">PayMigo (GigKavach GeoTruth™)</h1>
  <p align="center">
    <strong>Parametric Micro-Insurance for the Gig Economy, Powered by AI Decisioning.</strong>
    <br />
    <br />
    <a href="#-architecture">Architecture</a> •
    <a href="#-tech-stack">Tech Stack</a> •
    <a href="#-getting-started">Getting Started</a> •
    <a href="#-key-features">Features</a> •
    <a href="#-business-model">Business Model</a>
  </p>
</div>

---

> *"An insurance platform built not just to disburse funds, but to establish absolute ground truth in a chaotic gig economy."*

## 💡 The Problem & Why This Persona?
The gig economy backbone (Swiggy, Zomato, Zepto, Uber) employs millions of daily-wage workers. When extreme climate events (flash floods, monsoons) or civil disruptions (curfews, strikes) strike, their daily income drops to **zero**. 

Traditional insurance is broken for them: it's paper-based, slow, and expensive. **PayMigo** eliminates the claims department entirely by using **Parametric Triggers** (Live Weather APIs + Curfew NLP) to execute smart payouts instantaneously.

---

## 🏗️ Architecture

```mermaid
graph TD
    A[Worker App - React/Vite] <-->|REST API| B[Node.js Backend]
    B <-->|ORM| C[(PostgreSQL / Prisma)]
    B <-->|Inference| D[Python ML Services]
    D <-->|Models| E[XGBoost / LSTM / BERT]
    B <-->|Auth| F[Firebase Admin]
    B <-->|Payments| G[Razorpay]
    
    subgraph "GeoTruth™ AI Layer"
    D
    E
    end
```

### System Components:
1.  **Frontend (Paymigo_Frontend)**: A premium React-based dashboard for workers and admins.
2.  **Backend (Node.js)**: The orchestrator handling authentication, payments (Razorpay), and business logic.
3.  **ML Services (FastAPI)**: The "GeoTruth™" intelligence layer for fraud detection, GPS spoofing prevention, and NLP-based event detection.
4.  **Database**: PostgreSQL managed via Prisma for structured, relational data integrity.

---

## 🛠️ Tech Stack

### **Frontend**
- **Framework**: React 18 (Vite)
- **Language**: TypeScript
- **Styling**: Tailwind CSS, Framer Motion (for micro-animations)
- **State/Auth**: Firebase Client SDK
- **Localization**: i18next

### **Backend**
- **Runtime**: Node.js (Express)
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: Firebase Admin SDK + JWT
- **Payments**: Razorpay SDK
- **Infrastructure**: Dotenv, Nodemon, Axios

### **ML Services**
- **Framework**: Python (FastAPI / Uvicorn)
- **ML Libraries**: Scikit-learn, XGBoost, Pandas, NumPy
- **NLP**: BERT Embeddings for curfew/strike detection
- **Models**: LSTM (Forecasting), Isolation Forest (Anomaly Detection), Random Forest (GPS Spoofing)

---

## 🚀 Getting Started

### Prerequisites
- **Node.js**: v18 or higher
- **Python**: v3.9 or higher
- **PostgreSQL**: Local instance or cloud (e.g., Supabase)
- **Firebase Account**: For Auth and Real-time database features

### 1. Clone the Repository
```bash
git clone <repository-url>
cd PayMigo_Final
```

### 2. Backend Setup
```bash
cd backend
npm install
# Create a .env file based on the schema
# DATABASE_URL="postgresql://user:password@localhost:5432/paymigo"
# FIREBASE_SERVICE_ACCOUNT_PATH="./config/firebase-key.json"
# RAZORPAY_KEY_ID="your_key"
# RAZORPAY_KEY_SECRET="your_secret"
npx prisma generate
npx prisma db push
npm start
```

### 3. Frontend Setup
```bash
cd Paymigo_Frontend/web
npm install
# Create a .env file with Firebase config
npm run dev
```

### 4. ML Services Setup
```bash
cd ml-services/ML-Service
python -m venv venv
source venv/bin/activate  # On Windows: .\venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

## 💎 Key Features

### 1. The Worker App
- **Live Risk Dashboard**: Real-time spatial risk and severe weather alerts.
- **Loyalty Pool Tracker**: Gamified bonus tracking for claim-free periods.
- **Instant Wallet**: One-click payout processing via Razorpay.
- **Dynamic Policy Checkout**: ML-driven pricing based on real-time risk.

### 2. The Command Center (Admin)
- **Risk Heatmaps**: 7-day predicted risk forecasting across delivery zones.
- **Fraud Queue**: AI-driven investigation of blocked claims with explainability.
- **Market Analytics**: Live tracking of Loss Ratios and Active Policies.

---

## 🛡️ GeoTruth™ AI Intelligence

To secure the business model, we built **GeoTruth™**—a 7-layer ML suite:
- **NLP Event Detection**: BERT-based news scraping for local socio-political unrest.
- **GPS Spoofing Shield**: Multi-layered model to detect location fabrication apps.
- **Behavioral Anomaly**: Isolation Forest to catch zero-day fraud tactics (e.g., device farms).

---

## 📈 Business Model

| Strategy | Impact |
| :--- | :--- |
| **Parametric Triggers** | Eliminates manual underwriting, reducing OPEX by ~80%. |
| **Loyalty Pool** | Lowers CAC and churn by incentivizing honest behavior. |
| **Dynamic Pricing** | Uses LSTM forecasting to adjust premiums weekly, ensuring solvency. |

---

<div align="center">
  <br />
  <strong>Built for impact. Engineered for survival. 🚀</strong>
</div>
