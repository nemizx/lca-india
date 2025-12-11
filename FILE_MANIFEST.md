# File Manifest: Production Deployment

## Configuration Files (New/Updated)

### Root Level
- ✅ `render.yaml` - Infrastructure-as-Code for Render deployment
- ✅ `vercel.json` - Vercel frontend deployment config
- ✅ `.env` - Local development (VITE_API_URL=http://localhost:3001/api)
- ✅ `.env.production` - Production frontend (VITE_API_URL=https://lca-manufacturing-api.onrender.com/api)

### Backend
- ✅ `backend/.env.example` - Environment variable template
- ✅ `backend/package.json` - Updated: pg driver, removed sqlite
- ✅ `backend/Procfile` - Process file for deployment
- ✅ `backend/src/utils/database.ts` - PostgreSQL connection pool
- ✅ `backend/src/models/index.ts` - PostgreSQL-compatible models
- ✅ `backend/src/server.ts` - Enhanced health check endpoint

---

## Documentation Files (New)

### Deployment Guides
- 📖 `QUICK_DEPLOY.md` - 5-minute deployment walkthrough
- 📖 `DEPLOYMENT.md` - Detailed step-by-step guide with troubleshooting
- 📖 `PRODUCTION_READY.md` - Architecture, features, and scaling
- 📖 `DEPLOY_COMPLETE.md` - This deployment checklist

---

## Key Dependencies Added

### Backend (package.json)
```json
{
  "dependencies": {
    "pg": "^8.11.3",              // PostgreSQL driver
    "@types/pg": "^8.11.2"        // TypeScript types
  }
}
```

### Removed
```json
"sqlite3": "^5.1.6"               // ❌ Removed
"sqlite": "^5.0.1"                // ❌ Removed
```

---

## API Endpoints Available

### Health & Info
```
GET  /health                      Health check with DB status
GET  /api                         API documentation
```

### Authentication
```
POST /api/auth/register           Register new user
POST /api/auth/login              Login user
GET  /api/auth/me                 Get current user (JWT required)
```

### Assessments (CRUD)
```
GET    /api/assessments                    List all assessments
POST   /api/assessments                    Create assessment
GET    /api/assessments/:id                Get assessment
PUT    /api/assessments/:id                Update assessment
DELETE /api/assessments/:id                Delete assessment
GET    /api/assessments/:id/recommendations  Get recommendations
```

### LCA Calculations
```
GET  /api/lca/datasets                     Get India-specific datasets
GET  /api/lca/transport-factor?phase=...   Get weighted transport factor
POST /api/lca/calculate-transport          Calculate ton-km emissions
```

---

## Environment Variables

### Required (Backend)

| Variable | Example | Purpose |
|----------|---------|---------|
| `DATABASE_URL` | `postgresql://user:pass@host/db` | PostgreSQL connection |
| `JWT_SECRET` | `<32-char-random>` | JWT token signing |
| `NODE_ENV` | `production` | Node environment |
| `PORT` | `3001` | Server port |
| `CORS_ORIGIN` | `https://lca-manufacturing.vercel.app` | Frontend domain |

### Optional (Backend)

| Variable | Default | Purpose |
|----------|---------|---------|
| `LOG_LEVEL` | `info` | Logging verbosity |

### Frontend

| Variable | Example | Purpose |
|----------|---------|---------|
| `VITE_API_URL` | `https://api.example.com/api` | Backend API URL |

---

## Database Schema

### Tables Created Automatically

1. **users**
   - Columns: id, email, password_hash, company, created_at, updated_at
   - Indexes: email (UNIQUE)

2. **assessments**
   - Columns: id, user_id, name, sector, date, status, total_emissions, created_at, updated_at
   - Indexes: user_id, status, date
   - Constraints: FK user_id → users.id

3. **phases**
   - Columns: id, assessment_id, phase_type + 14 numeric fields + emissions_total
   - Indexes: assessment_id
   - Constraints: FK assessment_id → assessments.id, UNIQUE(assessment_id, phase_type)

4. **audit_logs**
   - Columns: id, user_id, action, resource_type, resource_id, changes, created_at
   - Indexes: user_id, created_at
   - Constraints: FK user_id → users.id (nullable)

---

## Build Commands

### Backend
```bash
cd backend
npm install              # Install dependencies
npm run build           # Compile TypeScript to dist/
npm run dev             # Start dev server with hot reload
npm start               # Start production server
npm test                # Run tests (if configured)
```

### Frontend
```bash
npm install             # Install dependencies
npm run dev             # Start Vite dev server
npm run build           # Build for production
npm run preview         # Preview production build
npm test                # Run Vitest
```

---

## Deployment Services

### Render (Backend & Database)

**Web Service Setup**
- Build Command: `cd backend && npm install && npm run build`
- Start Command: `cd backend && npm start`
- Plan: Starter ($7/month)

**PostgreSQL Setup**
- Version: PostgreSQL 15+
- Plan: Starter ($7/month)
- Auto-backups: Yes

### Vercel (Frontend)

**Project Setup**
- Framework: Vite
- Build: `npm run build`
- Output Directory: `build/`
- Plan: Free tier

---

## Monitoring

### Health Check
```bash
curl https://lca-manufacturing-api.onrender.com/health
```

Expected 200 response with:
```json
{
  "status": "healthy",
  "database": "connected",
  "environment": "production",
  "timestamp": "2024-12-10T..."
}
```

### Logs Location
- **Backend**: Render Dashboard → Web Service → Logs
- **Frontend**: Vercel Dashboard → Deployments → Logs
- **Database**: Render Dashboard → PostgreSQL → Logs

---

## Security Features Enabled

- ✅ JWT Authentication
- ✅ Bcrypt Password Hashing
- ✅ Rate Limiting (100 req/15min, 5 auth attempts/15min)
- ✅ CORS Configured
- ✅ Helmet Security Headers
- ✅ SQL Injection Protection (Parameterized Queries)
- ✅ XSS Protection (React default)
- ✅ Environment Variable Isolation

---

## Cost Breakdown

### Development (Free)
- Vercel Frontend: Free
- Render Backend: Free tier (sleeps after 15min)
- PostgreSQL: Free tier (0.5GB)
- Total: $0/month

### Production (Recommended)
- Vercel Frontend: Free
- Render Backend Starter: $7/month
- PostgreSQL Starter: $7/month
- Total: $14/month

---

## Troubleshooting Quick Links

| Issue | Solution |
|-------|----------|
| 500 error | Check backend logs: Render Dashboard |
| CORS error | Update CORS_ORIGIN environment variable |
| DB connection failed | Verify DATABASE_URL format |
| Frontend not loading | Check Vercel logs |
| API timeout | Check Render free tier sleep (upgrade to starter) |

---

## Files to Commit to Git

```bash
# All new/modified files ready for deployment
git add .
git commit -m "Production deployment: PostgreSQL + Render + Vercel"
git push origin main
```

---

## Rollback Plan

### If deployment fails:
1. **Backend**: Render → Deployments → Select previous → Deploy
2. **Frontend**: Vercel → Deployments → Select previous → Redeploy

### If database issues:
1. Render automatically creates backups
2. Access via Render PostgreSQL shell
3. Restore from backup if needed

---

## Next Steps

1. ✅ Review this file
2. ✅ Read `QUICK_DEPLOY.md`
3. ✅ Deploy backend to Render
4. ✅ Deploy frontend to Vercel
5. ✅ Test health endpoint
6. ✅ Monitor logs
7. ✅ Set up alerts (optional)

---

**Production Deployment Ready! 🚀**

Last Updated: December 10, 2024
