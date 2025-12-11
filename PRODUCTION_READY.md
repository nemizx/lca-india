# LCA App for Manufacturing - Production Deployment Ready

**Status**: ✅ Full-stack app ready for production deployment  
**Last Updated**: December 10, 2025

## What's Been Done

### 1. Database Migration: SQLite → PostgreSQL
- ✅ Replaced SQLite (`sqlite3`) with PostgreSQL (`pg`) driver
- ✅ Updated `backend/src/utils/database.ts` for PostgreSQL connection pooling
- ✅ Updated `backend/src/models/index.ts` to use PostgreSQL parameterized queries (`$1, $2, ...`)
- ✅ Auto-creates tables on first startup (no manual migrations needed)

### 2. Backend Production Configuration
- ✅ `backend/.env.example` - template for environment variables
- ✅ Enhanced health check endpoint (`GET /health`) with database connectivity verification
- ✅ Updated `backend/package.json` - removed SQLite deps, added PostgreSQL
- ✅ Graceful shutdown handlers for Render/Railway/Heroku

### 3. Deployment Configurations
- ✅ `render.yaml` - Infrastructure-as-Code for Render.com
- ✅ `backend/Procfile` - Process file for Render/Railway/Heroku
- ✅ `vercel.json` - Frontend deployment config for Vercel
- ✅ `.env.production` - Frontend production API URL

### 4. Frontend Production Setup
- ✅ `.env` - Local development (API: http://localhost:3001/api)
- ✅ `.env.production` - Production (API: https://lca-manufacturing-api.onrender.com/api)
- ✅ `src/api/lcaApi.ts` - API client with token interceptors
- ✅ Environment-aware API URL configuration

### 5. Documentation
- ✅ `DEPLOYMENT.md` - Step-by-step deployment guide
- ✅ This file - architecture and deployment summary

### 6. Build Verification
- ✅ Backend compiles cleanly (`npm run build` ✓)
- ✅ Frontend builds successfully (`npm run build` ✓)

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     User Browser                                │
└────────────┬────────────────────────────────────────────────────┘
             │
             ├─ HTTPS ──────────────────────────────────────────────┐
             │                                                       │
      ┌──────▼──────────────┐                               ┌───────▼─────────┐
      │  Frontend (Vercel)  │                               │  Backend (Render)│
      │  React + Vite       │                               │  Express + Node  │
      │  Port: 443 (HTTPS)  │                               │  Port: 443 (HTTPS)
      │                     │                               │                  │
      │  - DataEntry.tsx    │                               │  /api/auth       │
      │  - Dashboard.tsx    │                               │  /api/assessments│
      │  - Reports          │                               │  /api/lca        │
      │                     │                               │  /health         │
      └─────────────────────┘                               └────────┬─────────┘
                                                                     │
                                                                     │
                                                            ┌────────▼──────────┐
                                                            │  PostgreSQL DB    │
                                                            │  (Render Managed) │
                                                            │                   │
                                                            │  - users          │
                                                            │  - assessments    │
                                                            │  - phases         │
                                                            │  - audit_logs     │
                                                            └───────────────────┘
```

## Environment Variables

### Backend (Node.js + Express)

```env
# Production
NODE_ENV=production
PORT=3001
DATABASE_URL=postgresql://user:password@host:port/db
JWT_SECRET=<32-char-random-key>
CORS_ORIGIN=https://lca-manufacturing.vercel.app
LOG_LEVEL=info
```

### Frontend (React + Vite)

```env
# Production
VITE_API_URL=https://lca-manufacturing-api.onrender.com/api
```

## Database Schema

### Tables

1. **users**
   - id (SERIAL PRIMARY KEY)
   - email (TEXT UNIQUE)
   - password_hash (TEXT)
   - company (TEXT)
   - created_at, updated_at (TIMESTAMP)

2. **assessments**
   - id (SERIAL PRIMARY KEY)
   - user_id (INTEGER FK)
   - name, sector (TEXT)
   - date (DATE)
   - status ('draft' | 'in-progress' | 'completed' | 'archived')
   - total_emissions (NUMERIC)
   - created_at, updated_at (TIMESTAMP)

3. **phases** (5 per assessment: rawMaterial, manufacturing, distribution, use, disposal)
   - id (SERIAL PRIMARY KEY)
   - assessment_id (INTEGER FK)
   - phase_type (TEXT)
   - 14 numeric inputs (electricity, fuel, water, materials, waste, transport, packaging, storage, energy, maintenance, duration, recycling, landfill, incineration)
   - emissions_total (NUMERIC)
   - UNIQUE(assessment_id, phase_type)

4. **audit_logs** (immutable log of all changes)
   - id (SERIAL PRIMARY KEY)
   - user_id (INTEGER FK nullable)
   - action (TEXT)
   - resource_type (TEXT)
   - resource_id (INTEGER)
   - changes (JSONB)
   - created_at (TIMESTAMP)

### Indexes

- `idx_assessments_user_id` - Fast lookup by user
- `idx_assessments_status` - Filter by status
- `idx_assessments_date` - Sort by date
- `idx_phases_assessment_id` - Get phases for assessment
- `idx_audit_logs_user_id` - Audit trail per user
- `idx_audit_logs_created_at` - Recent audit logs

## API Endpoints

### Authentication

```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me (requires JWT)
```

### Assessments (CRUD)

```
GET    /api/assessments          (list all for user)
POST   /api/assessments          (create new)
GET    /api/assessments/:id      (get one)
PUT    /api/assessments/:id      (update)
DELETE /api/assessments/:id      (delete)
GET    /api/assessments/:id/recommendations
```

### LCA & Transport Calculations

```
GET    /api/lca/datasets         (get India-specific datasets/scenarios)
GET    /api/lca/transport-factor (weighted factor by phase)
POST   /api/lca/calculate-transport (ton-km + emissions calculator)
```

### Health & Info

```
GET    /health                   (health check + DB status)
GET    /api                      (API documentation)
```

## Deployment Steps (Quick Reference)

### 1. Backend on Render

```bash
1. Push to GitHub
2. Go to render.com → New Web Service
3. Connect GitHub repo
4. Build: cd backend && npm install && npm run build
5. Start: cd backend && npm start
6. Add PostgreSQL database
7. Set environment variables (DATABASE_URL, JWT_SECRET, CORS_ORIGIN)
8. Deploy
```

### 2. Frontend on Vercel

```bash
1. Push to GitHub
2. Go to vercel.com → New Project
3. Import GitHub repo
4. Framework: Vite
5. Build: npm run build
6. Output: build/
7. Set VITE_API_URL environment variable
8. Deploy
```

## Monitoring & Health Checks

### Health Check Endpoint

```bash
curl https://lca-manufacturing-api.onrender.com/health
```

Expected response (healthy):
```json
{
  "status": "healthy",
  "timestamp": "2024-12-10T10:30:00Z",
  "environment": "production",
  "database": "connected",
  "time": "2024-12-10T10:30:00.123Z"
}
```

### Logs

- **Backend**: Render Dashboard → Web Service → Logs
- **Frontend**: Vercel Dashboard → Project → Deployments → Logs
- **Database**: Render Dashboard → PostgreSQL → Logs

## Scaling & Performance Considerations

### Current Setup (Free Tier)

- Vercel Frontend: Unlimited free tier, CDN included
- Render Backend: Free tier (sleeps after 15 min inactivity)
- PostgreSQL: Free tier (0.5GB storage, limited connections)
- Cost: $0/month (free tier only)

### Production Setup (Recommended)

- Vercel Frontend: $20/month (Pro) for faster builds
- Render Backend: $7/month (Starter tier, no sleep)
- PostgreSQL: $7/month (Starter tier, better performance)
- Cost: ~$34/month

### Optimization Tips

1. **Database**: Add read replicas for analytics
2. **Backend**: Enable caching headers, compress responses
3. **Frontend**: Code-split large bundles, lazy load components
4. **CDN**: Both Vercel and Render include CDN

## Features Included

### Frontend Features
- ✅ 7-step LCA assessment wizard
- ✅ Real-time scenario selection with India-specific defaults
- ✅ Advanced inputs: manufacturing time, volume, transport time, amount per truck
- ✅ Transport calculator: ton-km emissions with fleet age adjustment
- ✅ JSON report generation (downloadable)
- ✅ Dashboard with assessment history
- ✅ Responsive UI (Tailwind CSS + Radix UI)
- ✅ Authentication with JWT

### Backend Features
- ✅ RESTful API with Express
- ✅ PostgreSQL database with auto-migration
- ✅ JWT authentication + bcrypt password hashing
- ✅ Input validation (Joi schemas with strict ranges)
- ✅ India-focused LCA datasets
- ✅ Transport calculator with ton-km + fleet age factors
- ✅ Audit logging for compliance
- ✅ Health check + database monitoring
- ✅ CORS, rate limiting, security headers (Helmet)
- ✅ Winston logging with request tracking

## Security Features

- ✅ JWT authentication (secure tokens)
- ✅ Password hashing (bcrypt)
- ✅ Rate limiting (15 req/min per IP, 5 auth attempts/min)
- ✅ CORS configured for production domains
- ✅ Helmet.js security headers
- ✅ SQL injection protection (parameterized queries)
- ✅ XSS protection (React escapes by default)
- ✅ Environment variable isolation (no secrets in code)

## Testing

### Manual Testing

```bash
# Local development
cd backend && npm run dev  # Terminal 1
npm run dev                 # Terminal 2 (frontend)

# Test endpoints
curl http://localhost:3001/health
curl http://localhost:3001/api
```

### Frontend Tests

```bash
npm test -- --run
```

### Database Connectivity

```bash
# Check if DATABASE_URL is correct
psql $DATABASE_URL -c "SELECT NOW();"
```

## Troubleshooting

### "DATABASE_URL not set" Error

```bash
# For Render: Set in Environment Variables
# For local: export DATABASE_URL="postgresql://localhost/lca_manufacturing"
```

### CORS Errors

```bash
# Update CORS_ORIGIN in backend to match frontend domain
# Frontend: https://lca-manufacturing.vercel.app
# Backend: CORS_ORIGIN=https://lca-manufacturing.vercel.app
```

### Build Failures

```bash
# Backend
cd backend && npm run build

# Frontend
npm run build

# Check for TypeScript errors
npm run build -- --verbose
```

## Next Steps (Post-Launch)

1. **Monitoring**
   - Set up Sentry for error tracking
   - Configure Render alerts for uptime
   - Monitor PostgreSQL query performance

2. **Analytics**
   - Track user behavior with Plausible/Fathom
   - Monitor LCA data patterns

3. **Backups**
   - Enable automated PostgreSQL backups (Render)
   - Test backup restoration

4. **Optimization**
   - Analyze slow queries
   - Optimize assessment retrieval
   - Implement caching for datasets

5. **Enhancements**
   - Multi-language support
   - Advanced reporting (PDF export)
   - Real-time collaboration features
   - Integration with external LCA databases

## Support & Resources

- **Render Docs**: https://render.com/docs
- **Vercel Docs**: https://vercel.com/docs
- **PostgreSQL Docs**: https://www.postgresql.org/docs/
- **Express.js**: https://expressjs.com/
- **React Docs**: https://react.dev/
- **Vite**: https://vitejs.dev/

## Files Modified for Production

```
backend/
  src/
    utils/database.ts         (SQLite → PostgreSQL)
    models/index.ts           (SQLite syntax → PostgreSQL)
  package.json                (sqlite3 → pg)
  .env.example                (new)
  Procfile                    (new)

frontend/
  .env                        (local dev)
  .env.production             (production)
  vercel.json                 (new)

root/
  render.yaml                 (new)
  DEPLOYMENT.md               (new)
  PRODUCTION_READY.md         (this file)
```

## Version Info

- Node.js: 18+ (required)
- React: 18.3.1
- Express: 4.18.2
- PostgreSQL: 13+ (recommended 15+)
- TypeScript: 5.3.3

---

**Ready for production deployment!** 🚀

Follow the steps in `DEPLOYMENT.md` to deploy to Render and Vercel.
