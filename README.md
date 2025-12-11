# LCA App for Manufacturing

A comprehensive Life Cycle Assessment (LCA) application for Indian manufacturing industries. Complete full-stack application with React frontend, Express.js backend, SQLite database, JWT authentication, and strict input validation.

**Original Design**: [Figma Design](https://www.figma.com/design/7HPcmBRuhoVcAc9qvRa7h0/LCA-App-for-Manufacturing)

## 🚀 Quick Start

See **[INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md)** for detailed setup or quickly:

```bash
# Terminal 1: Backend (Port 3001)
cd backend
npm run dev

# Terminal 2: Frontend (Port 5173)
npm run dev
```

Open http://localhost:5173 in your browser.

## ✨ Features

### 📊 Dashboard
- Real-time metrics (count, emissions, compliance)
- Phase-breakdown visualizations
- Compliance status indicators
- Recent assessments list

### ✏️ Data Entry
- 6-step multi-phase assessment wizard
- 14 numeric inputs per assessment
- Real-time emissions calculation
- 6 manufacturing sectors supported
- Automatic validation with feedback

### 📈 Visualization
- Cradle-to-grave emissions charts
- Multi-impact analysis (radar)
- Phase breakdowns (pie, bar)
- Sector comparisons

### 📋 Reports
- ISO 14040/14044 templates
- GHG Protocol compliance
- BIS reporting standards
- Executive summaries

### 🔐 Authentication & Security
- JWT token-based auth (7-day expiration)
- Bcrypt password hashing
- User-scoped data (each user sees only their data)
- Audit logging (all operations tracked)
- Rate limiting on auth (5 attempts/15min)
- Helmet security headers
- CORS protection

### ✅ Validation
- **14 numeric input ranges** with strict min/max
- Email format validation
- Password strength (8+ chars, mixed case, numbers, special chars)
- Future date prevention
- 6 sector options
- 4 status options

## 📚 Tech Stack

### Frontend
- **React 18.3.1** - UI framework
- **TypeScript 5.3.3** - Type safety
- **Vite 6.3.5** - Build tool
- **Tailwind CSS 3.4.1** - Styling
- **React Query 5.32.0** - Server state management
- **Axios 1.6.2** - HTTP client
- **Recharts** - Charts & visualization
- **Shadcn UI** - Component library
- **Vitest 1.1.0** - Unit testing

### Backend
- **Express 4.18.2** - HTTP server
- **TypeScript 5.3.3** - Type safety
- **SQLite3 5.1.6** - Database
- **JWT** - Token authentication
- **Bcrypt 5.1.1** - Password hashing
- **Joi 17.11.0** - Input validation
- **Winston 3.11.0** - Logging
- **Helmet 7.1.0** - Security headers
- **Express Rate Limit 7.1.5** - Rate limiting
- **Morgan 1.10.0** - HTTP logging

### Database
- **SQLite3** - File-based ACID database
- **4 Tables**: users, assessments, phases, audit_logs
- **Indexes** on frequently queried columns
- **Foreign keys** with cascading deletes
- **Constraints** for data integrity

## 📦 Installation

### Prerequisites
- Node.js 18+ and npm 8+
- Git (optional)

### Setup

1. **Install frontend dependencies**:
   ```bash
   npm install
   ```

2. **Install backend dependencies**:
   ```bash
   cd backend
   npm install
   cd ..
   ```

3. **Verify builds**:
   ```bash
   npm run build
   cd backend && npm run build && cd ..
   ```

## ▶️ Running the Application

### Development Mode (Recommended)

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
npm run dev
```

Then open http://localhost:5173

### Production Mode

**Build:**
```bash
npm run build
cd backend && npm run build && cd ..
```

**Run:**
```bash
cd backend
npm start

# In another terminal
npm run preview
```

## 🔌 API Endpoints

All endpoints require JWT token in `Authorization: Bearer TOKEN` header (except auth endpoints).

### Authentication
```
POST   /api/auth/register          # Create account
POST   /api/auth/login             # Get JWT token
GET    /api/auth/me                # Get current user
```

### Assessments
```
POST   /api/assessments            # Create assessment
GET    /api/assessments            # List (with filters)
GET    /api/assessments/:id        # Get single
PUT    /api/assessments/:id        # Update
DELETE /api/assessments/:id        # Delete
GET    /api/assessments/:id/recommendations  # Get recommendations
```

See **[BACKEND_API.md](BACKEND_API.md)** for detailed documentation with examples.

## 🗄️ Database Schema

```sql
-- 4 tables, 14 numeric input fields per phase
users (id, email, password_hash, company, timestamps)
assessments (id, user_id, name, sector, date, status, total_emissions, timestamps)
phases (id, assessment_id, phase_type, 14x numeric inputs, emissions_total)
audit_logs (id, user_id, action, resource_type, resource_id, changes, created_at)
```

All tables have:
- Primary keys for unique identification
- Foreign keys for relationships
- Indexes for query performance
- Constraints for data integrity

## ✅ Validation Rules

### Numeric Ranges

| Input | Min | Max | Unit |
|-------|-----|-----|------|
| electricity | 0 | 1,000,000 | kWh |
| fuel | 0 | 500,000 | liters |
| water | 0 | 100,000 | m³ |
| materials | 0 | 1,000,000 | kg |
| waste | 0 | 500,000 | kg |
| transport | 0 | 100,000 | km |
| packaging | 0 | 100,000 | kg |
| storage | 0 | 100,000 | kWh |
| energy | 0 | 1,000,000 | kWh/year |
| maintenance | 0 | 100,000 | kg/year |
| duration | 0 | 100 | years |
| recycling | 0 | 100,000 | kg |
| landfill | 0 | 100,000 | kg |
| incineration | 0 | 100,000 | kg |

### Other Rules
- **Email**: Valid email format
- **Password**: Min 8 chars, uppercase, lowercase, number, special char
- **Sector**: textile, automotive, cement, steel, chemical, food
- **Status**: draft, in-progress, completed, archived
- **Date**: Cannot be in the future

## 📊 Emission Calculations

### Formula
```
Phase Emissions = Σ(Input × Emission Factor)
Total Emissions = Σ(All Phases)
Adjusted = Total × Sector Multiplier
```

### Emission Factors (kg CO₂e per unit)

Based on India grid average and industry standards:
- Electricity: 0.82 (grid avg)
- Fuel: 2.68 (diesel/petrol)
- Water: 0.34 (m³)
- Materials: 1.5 (kg)
- Waste: 0.5 (kg)
- Transport: 0.15 (km)
- Packaging: 2.1 (kg)
- Storage: 0.5 (kWh)
- Energy: 0.82 (kWh/year)
- Maintenance: 1.2 (kg/year)
- Recycling: -0.3 (kg) ← Negative = benefit
- Landfill: 0.45 (kg)
- Incineration: 0.92 (kg)

### Sector Multipliers

Manufacturing-specific adjustments:
- Textile: 1.2x
- Automotive: 1.5x
- Cement: 2.0x (highest)
- Steel: 1.8x
- Chemical: 1.6x
- Food: 0.9x (lowest)

## 📁 File Structure

```
LCA App for Manufacturing/
├── src/                          # Frontend React
│   ├── components/               # UI Components
│   │   ├── Dashboard.tsx
│   │   ├── DataEntry.tsx
│   │   ├── Visualization.tsx
│   │   ├── Reports.tsx
│   │   └── Database.tsx
│   ├── api/                      # API Clients
│   │   ├── assessmentApi.ts
│   │   ├── authApi.ts
│   │   └── assessmentApi.test.ts
│   ├── types/assessment.ts       # Shared Types
│   ├── hooks/useAssessments.ts   # React Query
│   └── App.tsx
│
├── backend/                      # Express Backend
│   ├── src/
│   │   ├── routes/               # Route Handlers
│   │   ├── models/               # DB Models
│   │   ├── middleware/           # Middleware
│   │   ├── utils/                # Utilities
│   │   └── server.ts
│   ├── data/lca.db               # Database
│   ├── logs/                     # Application Logs
│   └── package.json
│
├── package.json                  # Frontend Config
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── ...config files
```

## 🌍 Environment Variables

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

## 📖 Documentation

- **[INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md)** - Full-stack setup & testing
- **[BACKEND_API.md](BACKEND_API.md)** - API reference with cURL examples
- **[QUICKSTART.md](QUICKSTART.md)** - 5-minute setup
- **[SETUP_SUMMARY.md](SETUP_SUMMARY.md)** - Detailed checklist
- **[FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md)** - Comprehensive guide
- **[backend/README.md](backend/README.md)** - Backend docs

## ✅ Completed Features

### Phase 1 - Frontend ✅
- [x] React 18 with TypeScript
- [x] Tailwind CSS styling
- [x] 5 main components
- [x] React Query state management
- [x] Form validation
- [x] Error handling
- [x] Production build

### Phase 2 - Backend ✅
- [x] Express server
- [x] SQLite database
- [x] JWT authentication
- [x] Joi validation (14 ranges)
- [x] 6 API endpoints
- [x] Emissions calculations
- [x] Winston logging
- [x] Security (Helmet, CORS, rate limit)
- [x] TypeScript compilation
- [x] Production build

### Phase 3 - Coming Soon 🔄
- [ ] Frontend auth UI
- [ ] Session persistence
- [ ] PDF/CSV export
- [ ] Advanced analytics
- [ ] Data import
- [ ] Mobile optimization
- [ ] Docker setup
- [ ] API docs (Swagger)

## 🧪 Testing

### Unit Tests
```bash
npm run test
```

### API Testing (cURL)
```bash
# Register
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "TestPass123!",
    "company": "Test Corp"
  }'
```

See **[INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md)** for more testing scenarios.

## 🐛 Troubleshooting

### Backend won't start
- Check port 3001 is available
- Delete `backend/data/lca.db` and restart
- Check `backend/logs/error.log`

### CORS errors
- Verify `CORS_ORIGIN` in `backend/.env`
- Should include `http://localhost:5173`

### Database locked
- Ensure only one backend process running
- Restart backend if stuck

## 📊 Performance

- **Frontend build**: ~2 seconds
- **Backend build**: ~3 seconds
- **First load**: ~1 second
- **API response**: <100ms typical
- **Database**: Handles 1000s of assessments

## 🚀 Deployment

### Production Checklist
- [ ] Change `JWT_SECRET` to random value
- [ ] Set `NODE_ENV=production`
- [ ] Update `CORS_ORIGIN` for your domain
- [ ] Enable HTTPS/SSL
- [ ] Use PostgreSQL (not SQLite)
- [ ] Set up database backups
- [ ] Configure monitoring

## 📝 License

MIT

## 💬 Support

Need help?
1. Check **[INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md)** for troubleshooting
2. Review logs: `backend/logs/error.log`
3. Check browser console (F12)
4. See API docs: **[BACKEND_API.md](BACKEND_API.md)**

---

**Ready to start?** Follow the [Quick Start](#-quick-start) above or see [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) for detailed instructions.

**Current Status**: ✅ Full-stack ready for development and testing
