# LCA App - Full Stack Startup Guide

## Overview

The LCA App for Manufacturing is now a complete full-stack application with:
- **Frontend**: React + TypeScript + Vite (port 5173)
- **Backend**: Express + TypeScript + SQLite (port 3001)
- **API**: RESTful with JWT authentication
- **Database**: SQLite with persistent storage

## Prerequisites

- Node.js 18+ ([download](https://nodejs.org/))
- npm 8+ (comes with Node.js)
- Git (optional, for version control)
- A code editor (VS Code recommended)

## Installation

### 1. Frontend Setup (if not already done)

```bash
# From project root
npm install
```

### 2. Backend Setup

```bash
# Navigate to backend
cd backend
npm install

# Return to root
cd ..
```

## Running the Application

### Option 1: Two Terminal Windows (Recommended for Development)

**Terminal 1 - Start Backend (Port 3001)**
```bash
cd backend
npm run dev
```

You should see:
```
Server running on http://localhost:3001
Database connected at ./data/lca.db
```

**Terminal 2 - Start Frontend (Port 5173)**
```bash
npm run dev
```

You should see:
```
Local: http://localhost:5173
```

### Option 2: Sequential (Build then Run)

```bash
# Build backend
cd backend
npm run build

# Build frontend
cd ..
npm run build

# Run backend (in background)
cd backend
npm start

# Run frontend
cd ..
npm run dev
```

## First Time Usage

### 1. Start Both Servers

Follow "Running the Application" above.

### 2. Open Frontend in Browser

Navigate to: **http://localhost:5173**

### 3. Create Account

- Click "Register" (if no login screen, authentication UI is coming)
- Email: `test@example.com`
- Password: `TestPass123!` (must have uppercase, lowercase, number, special char)
- Company: `Test Manufacturing`

### 4. Create First Assessment

- Click "New Assessment"
- Enter assessment details:
  - **Name**: "Q4 2024 Production"
  - **Sector**: Select from dropdown (textile, automotive, cement, steel, chemical, food)
  - **Date**: Today's date or earlier
  
### 5. Enter Lifecycle Data

Fill in the 5 lifecycle phases:
- **Raw Material**: Electricity, Fuel, Water, Materials
- **Manufacturing**: Electricity, Fuel, Water, Waste
- **Distribution**: Transport, Packaging, Storage
- **Use**: Energy, Maintenance
- **Disposal**: Recycling, Landfill, Incineration

### 6. View Results

- Check Dashboard for total emissions
- View Visualization for phase breakdown
- Get automatic recommendations for carbon reduction

## API Endpoints

### Authentication
- `POST /api/auth/register` - Create account
- `POST /api/auth/login` - Login and get token
- `GET /api/auth/me` - Get current user

### Assessments
- `GET /api/assessments` - List all assessments
- `POST /api/assessments` - Create new assessment
- `GET /api/assessments/:id` - Get single assessment
- `PUT /api/assessments/:id` - Update assessment
- `DELETE /api/assessments/:id` - Delete assessment
- `GET /api/assessments/:id/recommendations` - Get recommendations

## Testing API with cURL

### Register User
```bash
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@company.com",
    "password": "TestPass123!",
    "company": "Manufacturing Corp"
  }'
```

### Login
```bash
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@company.com",
    "password": "TestPass123!"
  }'
```

Response will include a `token` - copy this for the next requests.

### Create Assessment
```bash
curl -X POST http://localhost:3001/api/assessments \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Assessment",
    "sector": "textile",
    "date": "2024-12-09",
    "rawMaterial": {
      "electricity": 500,
      "fuel": 200,
      "water": 100,
      "materials": 800
    },
    "manufacturing": {
      "electricity": 400,
      "fuel": 150,
      "water": 80,
      "waste": 100
    },
    "distribution": {
      "transport": 300,
      "packaging": 50,
      "storage": 30
    },
    "use": {
      "energy": 200,
      "maintenance": 50
    },
    "disposal": {
      "recycling": 100,
      "landfill": 80,
      "incineration": 40
    }
  }'
```

## Important Files & Directories

```
LCA App for Manufacturing/
├── src/                          # Frontend React code
│   ├── components/               # React components
│   ├── api/                      # API client (assessmentApi.ts, authApi.ts)
│   ├── types/                    # TypeScript types
│   ├── hooks/                    # React hooks (useAssessments.ts)
│   └── App.tsx                   # Main app component
│
├── backend/                      # Express backend code
│   ├── src/
│   │   ├── routes/               # API endpoints
│   │   ├── models/               # Database models
│   │   ├── middleware/           # Auth & validation
│   │   ├── utils/                # Helpers (emissions, validation, database)
│   │   └── server.ts             # Express app
│   ├── logs/                     # Application logs
│   ├── data/                     # SQLite database (created on first run)
│   ├── package.json              # Backend dependencies
│   └── tsconfig.json             # Backend TypeScript config
│
├── public/                       # Static assets
├── dist/                         # Built frontend (after npm run build)
├── build/                        # Built backend (after npm run build)
├── package.json                  # Frontend dependencies
├── tsconfig.json                 # Frontend TypeScript config
├── tailwind.config.js            # Tailwind CSS config
├── vite.config.ts                # Vite build config
├── vitest.config.ts              # Vitest test config
├── index.html                    # HTML entry point
├── .env.example                  # Environment variables template
├── README.md                     # Main project documentation
├── BACKEND_API.md                # Backend API documentation
└── QUICKSTART.md                 # Quick start guide
```

## Environment Variables

### Frontend (.env)
```env
VITE_API_URL=http://localhost:3001/api
```

### Backend (backend/.env)
```env
NODE_ENV=development
PORT=3001
JWT_SECRET=dev-secret-key
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173,http://localhost:3000
DATABASE_URL=sqlite:./data/lca.db
```

## Input Validation Rules

All numeric inputs have strict range validation:

| Input | Min | Max | Example |
|-------|-----|-----|---------|
| electricity | 0 | 1,000,000 kWh | 500 |
| fuel | 0 | 500,000 liters | 200 |
| water | 0 | 100,000 m³ | 100 |
| materials | 0 | 1,000,000 kg | 800 |
| waste | 0 | 500,000 kg | 100 |
| transport | 0 | 100,000 km | 300 |
| packaging | 0 | 100,000 kg | 50 |
| storage | 0 | 100,000 kWh | 30 |
| energy | 0 | 1,000,000 kWh/year | 200 |
| maintenance | 0 | 100,000 kg/year | 50 |
| duration | 0 | 100 years | 1 |
| recycling | 0 | 100,000 kg | 100 |
| landfill | 0 | 100,000 kg | 80 |
| incineration | 0 | 100,000 kg | 40 |

## Emission Calculations

The app calculates emissions based on:

**Emission Factors** (kg CO₂e per unit):
- Electricity: 0.82 (India grid average)
- Fuel: 2.68
- And 12 more factors for all inputs

**Formula**:
```
Phase Emissions = Σ(Input × Factor)
Total Emissions = Σ(All Phases)
Adjusted = Total × Sector Multiplier
```

**Sector Multipliers**:
- Textile: 1.2x
- Automotive: 1.5x
- Cement: 2.0x
- Steel: 1.8x
- Chemical: 1.6x
- Food: 0.9x

## Common Issues & Solutions

### Backend Won't Start
```bash
# Check if port 3001 is already in use
# Windows:
netstat -ano | findstr :3001

# Kill process on port 3001 or use different port:
# Update PORT in backend/.env
```

### Database File Not Created
```bash
# Create data directory if it doesn't exist
mkdir data

# Database will be created automatically on first server start
```

### CORS Error
Ensure `CORS_ORIGIN` in backend/.env includes your frontend URL:
```env
CORS_ORIGIN=http://localhost:5173,http://localhost:3000
```

### Token Expired
Tokens expire after 7 days. Simply login again to get a new token.

### Validation Error
Double-check numeric inputs are within the specified ranges.

## Building for Production

### Backend
```bash
cd backend
npm run build
npm start
```

### Frontend
```bash
npm run build
npm run preview
```

## Documentation Files

- **README.md** - Full project overview and tech stack
- **BACKEND_API.md** - Complete API reference with examples
- **QUICKSTART.md** - 5-minute quick start guide
- **SETUP_SUMMARY.md** - Detailed setup checklist
- **backend/README.md** - Backend-specific documentation

## Next Steps

### Coming Soon
- [ ] User authentication UI (Login/Register screens)
- [ ] Session persistence (remember user across page reload)
- [ ] Export to PDF/CSV reports
- [ ] Advanced analytics dashboard
- [ ] Data import features
- [ ] Mobile optimization
- [ ] Docker deployment
- [ ] API documentation (Swagger/OpenAPI)

### Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     React Frontend                       │
│              (Vite Dev Server :5173)                    │
│  ┌────────────────────────────────────────────────────┐ │
│  │ Dashboard | DataEntry | Visualization | Reports   │ │
│  │               React Query + Axios                   │ │
│  └────────────────────────────────────────────────────┘ │
└────────────────┬──────────────────────────────────────┘
                 │ HTTP/REST API
                 │ JSON + JWT Bearer Token
                 │ http://localhost:3001/api
┌────────────────▼──────────────────────────────────────┐
│              Express.js Backend                         │
│            (Node.js :3001)                             │
│  ┌────────────────────────────────────────────────────┐ │
│  │ Routes (Auth, Assessments)                         │ │
│  │ Middleware (JWT, Validation, Error Handling)       │ │
│  │ Models (User, Assessment, AuditLog)                │ │
│  │ Utils (Emissions Calc, Validation, Logging)        │ │
│  └────────────────────────────────────────────────────┘ │
└────────────────┬──────────────────────────────────────┘
                 │
┌────────────────▼──────────────────────────────────────┐
│           SQLite3 Database                             │
│        (data/lca.db - Persistent)                      │
│  Tables: users, assessments, phases, audit_logs        │
└──────────────────────────────────────────────────────┘
```

## Performance Tips

1. **Keep backends running** - Restart only when needed
2. **Use production build** - For deployment use `npm run build`
3. **Monitor logs** - Check `backend/logs/error.log` for issues
4. **Database optimization** - SQLite auto-vacuums, but manual vacuums help

## Support

If you encounter issues:

1. Check error logs: `backend/logs/error.log`
2. Verify environment variables: `backend/.env`
3. Ensure ports 3001 and 5173 are available
4. Confirm Node.js version: `node --version` (should be 18+)
5. Check database connection: Browser console (Frontend) or terminal (Backend)

---

**Ready to start?** Open two terminals and run:

Terminal 1:
```bash
cd backend
npm run dev
```

Terminal 2:
```bash
npm run dev
```

Then open http://localhost:5173 in your browser!
