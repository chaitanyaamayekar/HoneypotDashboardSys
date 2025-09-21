
# Honeypot Dashboard (Full-Stack Starter)

This is a ready-to-run full‑stack demo that visualizes Cowrie SSH honeypot logs.

## Run (Local)

### 1) Backend
```
cd backend
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate
pip install -r requirements.txt
python app.py
```
Backend runs at http://localhost:5000

### 2) Frontend
```
cd frontend
npm install
npm run dev
```
Open the URL printed (usually http://localhost:3000). The dev server proxies `/logs` and `/stats` to the backend.

## Use with Real Cowrie Logs
Replace `backend/sample_logs.json` with data parsed from `cowrie/var/log/cowrie/cowrie.json` keeping keys:
timestamp, src_ip, username, password, outcome, protocol, port.
