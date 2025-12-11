# Quick Start: Production Deployment

## For Impatient Developers 🚀

### Prerequisites

- GitHub account
- Render.com account
- Vercel account

---

## Deploy Backend (Render) - 5 minutes

1. **Push code to GitHub**
   ```bash
   git add .
   git commit -m "Production ready: PostgreSQL migration"
   git push origin main
   ```

2. **Create Render Web Service**
   - Go to https://render.com → "New +" → "Web Service"
   - Connect GitHub repo
   - **Name**: `lca-manufacturing-api`
   - **Build**: `cd backend && npm install && npm run build`
   - **Start**: `cd backend && npm start`

3. **Create PostgreSQL on Render**
   - Go to https://render.com → "New +" → "PostgreSQL"
   - **Name**: `lca-manufacturing-db`
   - **Version**: PostgreSQL 15
   - Create instance

4. **Set Environment Variables** (in Web Service)
   ```
   NODE_ENV                = production
   DATABASE_URL            = (copy from PostgreSQL service)
   JWT_SECRET              = (generate: openssl rand -base64 32)
   CORS_ORIGIN             = https://lca-manufacturing.vercel.app
   LOG_LEVEL               = info
   ```

5. **Deploy**
   - Click "Deploy"
   - Wait ~5 minutes for build
   - Test: `curl https://lca-manufacturing-api.onrender.com/health`

---

## Deploy Frontend (Vercel) - 3 minutes

1. **Push code (already done above)**

2. **Create Vercel Project**
   - Go to https://vercel.com → "Add New" → "Project"
   - Import GitHub repo
   - **Framework**: Vite
   - **Build**: `npm run build`
   - **Output Directory**: `build`

3. **Set Environment Variables**
   ```
   VITE_API_URL = https://lca-manufacturing-api.onrender.com/api
   ```

4. **Deploy**
   - Click "Deploy"
   - Wait ~2 minutes
   - Access at `https://lca-manufacturing.vercel.app`

---

## Verify Everything Works

```bash
# Check backend health
curl https://lca-manufacturing-api.onrender.com/health

# Expected:
# {
#   "status": "healthy",
#   "database": "connected",
#   ...
# }

# Check API docs
curl https://lca-manufacturing-api.onrender.com/api

# Visit frontend
# https://lca-manufacturing.vercel.app
```

---

## Local Testing with PostgreSQL

```bash
# 1. Install PostgreSQL locally
# macOS: brew install postgresql@15
# Windows: https://www.postgresql.org/download/windows/

# 2. Create database
createdb lca_manufacturing

# 3. Set local .env
export DATABASE_URL="postgresql://localhost/lca_manufacturing"

# 4. Start backend (Terminal 1)
cd backend
npm install
npm run dev

# 5. Start frontend (Terminal 2)
npm run dev

# 6. Open http://localhost:5173
```

---

## Costs (Monthly)

| Service | Tier | Cost |
|---------|------|------|
| Render Backend | Starter | $7 |
| PostgreSQL | Starter | $7 |
| Vercel Frontend | Free | $0 |
| **Total** | - | **~$14** |

---

## Useful Links

| What | Where |
|------|-------|
| Backend Logs | https://render.com/dashboard |
| Frontend Logs | https://vercel.com/dashboard |
| Database Shell | Render → PostgreSQL → Shell |
| API Health | https://lca-manufacturing-api.onrender.com/health |
| API Docs | https://lca-manufacturing-api.onrender.com/api |

---

## Update CORS When Frontend Domain Changes

```bash
# Render Dashboard → Web Service → Environment
# Update CORS_ORIGIN to your new frontend URL
```

---

## Rollback to Previous Version

```bash
# Render: Deployments tab → select previous → "Deploy"
# Vercel: Deployments tab → select previous → click to rollback
```

---

## Monitor Logs

```bash
# Render (tail last 50 lines)
# Dashboard → Web Service → Logs

# Vercel (see all deployments)
# Dashboard → Project → Deployments
```

---

**That's it!** Your LCA app is now live on the internet. 🌍

For detailed troubleshooting, see `DEPLOYMENT.md`
