# Deploy TradeLedger to the Web

Deploy both frontend and backend as a single app. **Render.com** is free and easy.

---

## Option 1: Render.com (Recommended)

### Step 1: Push to GitHub

1. Create a new repo at [github.com/new](https://github.com/new)
2. Push your code:

```powershell
cd c:\Users\leno1\Desktop\ignou\trading-journal
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### Step 2: Deploy on Render

1. Go to [render.com](https://render.com) and sign up (free)
2. Click **New** → **Web Service**
3. Connect your GitHub repo
4. Configure:
   - **Name:** `trade-ledger` (or any name)
   - **Region:** Oregon (or closest)
   - **Build Command:**  
     ```
     cd frontend && npm install && npm run build && cd ../backend && npm install
     ```
   - **Start Command:**  
     ```
     cd backend && node server.js
     ```
   - **Root Directory:** leave empty (or `trading-journal` if repo root is one level up)
   - **Environment Variable:** Add `NODE_ENV` = `production`
5. Click **Create Web Service**
6. Wait 2–5 minutes for the build to finish
7. Open the URL (e.g. `https://trade-ledger-xxx.onrender.com`)

---

## Option 2: Using render.yaml (Blueprint)

If you added `render.yaml` to the repo:

1. Go to [render.com](https://render.com) → **New** → **Blueprint**
2. Connect the repo
3. Render will read `render.yaml` and create the service
4. Click **Apply**

---

## Option 3: Railway

1. Go to [railway.app](https://railway.app) and sign up
2. **New Project** → **Deploy from GitHub repo**
3. Select your repo
4. Add a service, set:
   - **Build:** `cd frontend && npm install && npm run build && cd ../backend && npm install`
   - **Start:** `cd backend && node server.js`
   - **Root Directory:** `/` or your project folder
5. Add variable: `NODE_ENV` = `production`
6. Deploy and open the generated URL

---

## Notes

- **Data:** Trades are stored in a JSON file. On free tiers, data may be reset on redeploy or after inactivity. For permanent storage, add a database (e.g. Supabase) later.
- **Free tier:** Render free services sleep after ~15 minutes of no traffic; first load may take 30–60 seconds.
- **Custom domain:** In Render dashboard → Settings → Custom Domains you can add your own domain.
