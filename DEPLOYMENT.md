# Deployment Guide: LCA App for Manufacturing

This guide covers how to deploy the full-stack LCA Application to production using cloud services.

## Architecture

- **Frontend**: React + Vite (hosted on Vercel or similar)
- **Backend API**: Node.js + Express + TypeScript (hosted on Render or Railway)
- **Database**: PostgreSQL (managed by hosting provider)

## Prerequisites

- GitHub account (for CI/CD)
- Render account (https://render.com) OR Railway account (https://railway.app)
- Vercel account (https://vercel.com) for frontend

## Backend Deployment (Render)

### Step 1: Prepare Backend Repository

1. Ensure `backend/.env.example` exists with required variables
2. Verify `backend/package.json` has PostgreSQL (`pg`) dependency
3. Confirm `backend/src/utils/database.ts` uses PostgreSQL

### Step 2: Deploy on Render

1. **Create a new Web Service on Render**:
   - Go to https://render.com/dashboard
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Select the repository

2. **Configure the service**:
   - **Name**: `lca-manufacturing-api`
   - **Environment**: Node
   - **Build Command**: `cd backend && npm install && npm run build`
   - **Start Command**: `cd backend && npm start`
   - **Plan**: Free tier or Starter

3. **Add PostgreSQL Database**:
   - Go to Render Dashboard → "New +" → "PostgreSQL"
   - Create a new PostgreSQL instance
   - Note the `Internal Database URL`

4. **Set Environment Variables**:
   In the Web Service settings, add:
   - `NODE_ENV`: `production`
   - `DATABASE_URL`: (paste from PostgreSQL service)
   - `JWT_SECRET`: (generate a random secure string, e.g., `$(openssl rand -base64 32)`)
   - `CORS_ORIGIN`: `https://your-frontend-domain.vercel.app`
   - `LOG_LEVEL`: `info`

5. **Deploy**:
   - Click "Deploy"
   - Wait for build to complete
   - Access at `https://lca-manufacturing-api.onrender.com`

### Verify Backend is Running

```bash
curl https://lca-manufacturing-api.onrender.com/health
```

Expected response:
```json
{
  "status": "healthy",
  "timestamp": "2024-12-10T10:30:00Z",
  "environment": "production",
  "database": "connected"
}
```

## Frontend Deployment (Vercel)

### Step 1: Prepare Frontend

1. Update `.env.production` with production API URL:
   ```
   VITE_API_URL=https://lca-manufacturing-api.onrender.com/api
   ```

2. Commit and push to GitHub

### Step 2: Deploy on Vercel

1. **Connect Vercel to GitHub**:
   - Go to https://vercel.com/dashboard
   - Click "Add New..." → "Project"
   - Import your GitHub repository

2. **Configure Project**:
   - **Framework**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `build`
   - **Install Command**: `npm install`

3. **Set Environment Variables**:
   - `VITE_API_URL`: `https://lca-manufacturing-api.onrender.com/api`

4. **Deploy**:
   - Click "Deploy"
   - Wait for build to complete
   - Access at `https://lca-manufacturing.vercel.app`

## Database Migrations

The app auto-creates tables on first startup. No manual migrations needed.

If you need to manually initialize:

```bash
# Local development
psql postgresql://localhost/lca_manufacturing < backend/src/utils/database.ts

# Or via Render shell
# (Access via Render dashboard → Database → Shell)
```

## Environment Variables Summary

### Backend (.env)

```
DATABASE_URL=postgresql://user:password@host:5432/db
PORT=3001
NODE_ENV=production
JWT_SECRET=<generate-secure-random>
CORS_ORIGIN=https://lca-manufacturing.vercel.app
LOG_LEVEL=info
```

### Frontend (.env.production)

```
VITE_API_URL=https://lca-manufacturing-api.onrender.com/api
```

## Monitoring & Logs

### Render Backend Logs
- Go to Render Dashboard → Web Service → Logs
- View real-time application logs

### Vercel Frontend Logs
- Go to Vercel Dashboard → Project → Deployments → Logs
- View build and runtime logs

## Health Checks

### Backend Health Status
```bash
curl https://lca-manufacturing-api.onrender.com/health
```

### API Documentation
```bash
curl https://lca-manufacturing-api.onrender.com/api
```

## Troubleshooting

### 500 Error from Backend
1. Check logs on Render Dashboard
2. Verify `DATABASE_URL` environment variable is set correctly
3. Ensure PostgreSQL database is running and accessible

### CORS Errors in Frontend
1. Verify `CORS_ORIGIN` environment variable matches frontend domain
2. Check backend logs for CORS-related errors
3. Ensure frontend is using correct `VITE_API_URL`

### Database Connection Failed
1. Verify `DATABASE_URL` format: `postgresql://user:password@host:port/dbname`
2. Check that PostgreSQL database is accessible from Web Service
3. Confirm database credentials are correct

### Build Failures
1. Check build logs on Render/Vercel
2. Ensure all dependencies are installed: `npm install`
3. Verify TypeScript compiles: `npm run build`

## Scaling Tips

- **Database**: Upgrade from free to paid PostgreSQL tier on Render for better performance
- **API**: Scale up Web Service plan for higher traffic
- **Frontend**: Vercel automatically handles CDN and scaling
- **Monitoring**: Set up alerts for API response times and errors

## Cost Estimate (Monthly)

- **Render PostgreSQL**: $7 (Starter tier)
- **Render Web Service**: $7 (Starter tier)
- **Vercel Frontend**: Free tier (up to 100GB bandwidth)
- **Total**: ~$14/month for basic production setup

## Local Development with PostgreSQL

```bash
# Install PostgreSQL locally
# macOS:
brew install postgresql@15

# Windows:
# Download from https://www.postgresql.org/download/windows/

# Create development database
createdb lca_manufacturing

# Set local .env
export DATABASE_URL="postgresql://localhost/lca_manufacturing"

# Start backend
cd backend
npm install
npm run dev

# In another terminal, start frontend
npm run dev
```

## CI/CD Pipeline (Optional)

Enable auto-deploy on push:

### Render
- Automatic deploys on push to main branch (if connected to GitHub)

### Vercel
- Automatic preview deployments for PRs
- Automatic production deployments on push to main

## Next Steps

1. Set up monitoring/alerting (Render Alerts, Sentry, etc.)
2. Configure automated backups for PostgreSQL
3. Set up SSL certificates (automatic on both Render and Vercel)
4. Monitor costs and usage

## Support & Resources

- Render Docs: https://render.com/docs
- Vercel Docs: https://vercel.com/docs
- PostgreSQL Docs: https://www.postgresql.org/docs/
- Express Docs: https://expressjs.com/

---

**Last Updated**: December 10, 2024
