# Ako spustiť PATKOTRADING online

Aplikácia má **frontend** (Next.js) a **backend** (FastAPI). Na spustenie online ich nasadíš na dva servery a prepojíš ich.

---

## Možnosť 1: Render (backend) + Vercel (frontend) — zadarmo

### Krok 1: Backend na Render.com

1. **Účet:** Choď na [render.com](https://render.com), zaregistruj sa (môžeš cez GitHub).
2. **Nový Web Service:** Dashboard → **New +** → **Web Service**.
3. **Pripoj repozitár:** Ak máš projekt na GitHube, pripoj repo. Ak nie, najprv ho nahraj:
   - `git init` v priečinku projektu
   - Vytvor nový repo na GitHub a pushni kód
4. **Nastavenia služby:**
   - **Root Directory:** `backend`
   - **Runtime:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
   - **Environment:** Pridaj premennú (voliteľné):
     - `CORS_ORIGINS` = `https://tvoja-app.vercel.app` (doplníš po nasadení frontendu)
5. **Deploy:** Klikni **Create Web Service**. Po nasadení dostaneš URL, napr. `https://patkotrading-api.onrender.com`.

**Poznámka:** Na free tieri Render služba po cca 15 min nečinnosti „uspie“. Prvý request môže trvať 30–60 s (cold start).

---

### Krok 2: Frontend na Vercel

1. **Účet:** [vercel.com](https://vercel.com), prihlásenie cez GitHub.
2. **Import projektu:** **Add New** → **Project** → importuj svoj GitHub repozitár.
3. **Nastavenia:**
   - **Root Directory:** `frontend`
   - **Framework Preset:** Next.js
   - **Environment variables** (dôležité):
     - `NEXT_PUBLIC_API_URL` = `https://patkotrading-api.onrender.com/api`  
       (použi svoju skutočnú backend URL z Renderu, **bez** lomítka na konci)
4. **Deploy:** Klikni **Deploy**. Vercel ti dá URL frontendu, napr. `https://patkotrading.vercel.app`.

---

### Krok 3: Prepojenie a CORS

1. Na **Render** v nastaveniach backend služby pridaj/uprav Environment variable:
   - `CORS_ORIGINS` = `https://patkotrading.vercel.app`  
     (presne URL tvojho Vercel frontendu, môžeš pridať viac oddelených čiarkou).
2. Na Renderi sprav **Manual Deploy** (Redeploy), aby sa CORS načítal nanovo.

Hotovo: frontend na Vercel volá backend na Render. Aplikácia beží online.

---

## Možnosť 2: Všetko na Railway

1. [railway.app](https://railway.app) → prihlásenie cez GitHub.
2. **New Project** → **Deploy from GitHub repo** → vyber repozitár.
3. Pridaj **dve služby** v tom istom projekte:
   - **Backend:** Root Directory `backend`, Build: `pip install -r requirements.txt`, Start: `uvicorn main:app --host 0.0.0.0 --port $PORT`.
   - **Frontend:** Root Directory `frontend`, Build: `npm install && npm run build`, Start: `npm start`.  
     Premenná: `NEXT_PUBLIC_API_URL` = URL backend služby (Railway ti ju zobrazí) + `/api`.
4. V backend službe nastav `CORS_ORIGINS` na URL frontend služby z Railway.

---

## Možnosť 3: Vlastný VPS (napr. DigitalOcean, Hetzner)

Na serveri s Pythonom a Node:

- **Backend:**  
  `cd backend && pip install -r requirements.txt && uvicorn main:app --host 0.0.0.0 --port 8000`  
  (ideálne cez systemd alebo Docker, aby to bežalo stále.)
- **Frontend:**  
  `cd frontend && npm install && npm run build && npm start`  
  alebo servuj `out` / build cez nginx.
- Nastav `NEXT_PUBLIC_API_URL` na `https://tvoja-domena-api.example.com/api` a v backend `CORS_ORIGINS` na `https://tvoja-domena.example.com`.

---

## Kontrola po nasadení

- Backend: otvor `https://tvoja-backend-url.onrender.com/docs` — mala by sa zobraziť Swagger dokumentácia.
- Frontend: otvor URL z Vercel/Railway — dashboard by mal načítavať dáta z backendu (ak je `NEXT_PUBLIC_API_URL` nastavená správne).

## Ak frontend nevidí backend

- Skontroluj, či `NEXT_PUBLIC_API_URL` končí na `/api` (nie na `/api/`).
- Skontroluj, či je backend URL v `CORS_ORIGINS` na backende (presne tak, ako ju otváraš v prehliadači).
- V DevTools (F12) → Network zisti, na akú URL frontend posiela requesty a či nie sú blokované CORS.
