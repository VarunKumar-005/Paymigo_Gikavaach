# Paymigo Frontend

This directory contains the React-based frontend for the PayMigo platform.

## Features
- Real-time Risk Dashboard
- Worker Loyalty Pool Tracker
- Admin Command Center
- Multilingual Support (i18next)

## Setup

1. **Install Dependencies**:
   ```bash
   cd web
   npm install
   ```

2. **Environment Variables**:
   Create a `.env` file in the `web` directory with your Firebase configuration:
   ```env
   VITE_FIREBASE_API_KEY=your_key
   VITE_FIREBASE_AUTH_DOMAIN=your_domain
   VITE_API_BASE_URL=http://localhost:5000
   ```

3. **Run Locally**:
   ```bash
   npm run dev
   ```

## Build
```bash
npm run build
```
