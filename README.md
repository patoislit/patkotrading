# PATKOTRADING

Trading dashboard — market data cez yfinance, backend FastAPI, frontend Next.js.

## Rýchly štart (Windows)

1. **Inštalácia** (raz):
   ```
   scripts\setup.bat
   ```
   Nainštaluje Python závislosti (backend) a npm balíčky (frontend).

2. **Spustenie**:
   ```
   .\scripts\start.ps1
   ```
   Otvorí dve okná: backend (port 8001), frontend (port 3000/3001/...).

- **Frontend:** http://localhost:3000  
- **Backend API:** http://127.0.0.1:8001  
- **API dokumentácia:** http://127.0.0.1:8001/docs  

## Manuálne spustenie

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
 
Ak port 8000 nefunguje na Windows (WinError 10013/10048), použi:
```bash
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8001
```
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

Frontend volá API cez Next.js proxy. Port backendu nastavíš cez `frontend/.env.local` (`NEXT_PUBLIC_API_PORT=8001`).

## Štruktúra

- `backend/` — FastAPI, SQLite, služba market_data (yfinance), endpointy `/api/stocks/*`
- `frontend/` — Next.js 14, Tailwind, dashboard s vyhľadávaním a detailom akcie
- `scripts/` — `setup.bat`, `start.bat`
