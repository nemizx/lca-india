# Backend API Documentation

## Overview

The LCA App backend is built with Express.js and SQLite, providing a complete REST API for lifecycle assessment management with authentication, validation, and comprehensive logging.

## Architecture

```
backend/
├── src/
│   ├── routes/          # API route handlers
│   ├── models/          # Database models
│   ├── middleware/      # Express middleware
│   ├── utils/           # Utility functions
│   └── server.ts        # Main server entry point
├── logs/                # Application logs
├── .env                 # Environment variables
└── package.json         # Dependencies
```

## Features

### Security
- ✅ **Authentication**: JWT-based token authentication
- ✅ **Authorization**: User-scoped resource access
- ✅ **Validation**: Strict input validation with Joi schemas
- ✅ **Rate Limiting**: IP-based rate limiting (100 req/15min, 5 auth attempts/15min)
- ✅ **CORS**: Configurable cross-origin resource sharing
- ✅ **Helmet**: Security headers
- ✅ **Password**: Bcrypt hashing with salt rounds

### Database
- ✅ **SQLite3**: Persistent relational database
- ✅ **Schema**: Normalized tables for users, assessments, phases, audit logs
- ✅ **Constraints**: Foreign keys, unique constraints, check constraints
- ✅ **Indexing**: Performance-optimized indices
- ✅ **Transactions**: ACID compliance

### API Features
- ✅ **RESTful**: Standard HTTP methods and status codes
- ✅ **JSON**: Request/response serialization
- ✅ **Error Handling**: Comprehensive error messages
- ✅ **Logging**: Request/response logging with Winston
- ✅ **Audit Trail**: Automatic audit logging for CRUD operations
- ✅ **Validation**: Strict numeric ranges for all inputs

## Installation

### Prerequisites
- Node.js 18+
- npm 8+

### Setup

```bash
cd backend
npm install
```

### Environment Configuration

Create/update `.env`:

```env
NODE_ENV=development
PORT=3001
JWT_SECRET=your-secret-key-change-in-production
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:5173,http://localhost:3000
DATABASE_URL=sqlite:./data/lca.db
```

## Running the Server

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm run build
npm start
```

## API Reference

### Authentication Endpoints

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@company.com",
  "password": "SecurePass123!",
  "company": "Manufacturing Corp"
}

Response 201:
{
  "user": {
    "id": 1,
    "email": "user@company.com",
    "company": "Manufacturing Corp"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@company.com",
  "password": "SecurePass123!"
}

Response 200:
{
  "user": {
    "id": 1,
    "email": "user@company.com",
    "company": "Manufacturing Corp"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Get Current User
```http
GET /api/auth/me
Authorization: Bearer {token}

Response 200:
{
  "id": 1,
  "email": "user@company.com",
  "company": "Manufacturing Corp",
  "created_at": "2024-12-09T10:00:00Z",
  "updated_at": "2024-12-09T10:00:00Z"
}
```

### Assessment Endpoints

#### Create Assessment
```http
POST /api/assessments
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Textile Production Q4 2024",
  "sector": "textile",
  "date": "2024-12-01",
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
}

Response 201:
{
  "id": 1,
  "user_id": 1,
  "name": "Textile Production Q4 2024",
  "sector": "textile",
  "date": "2024-12-01",
  "status": "draft",
  "total_emissions": 2450.5,
  "created_at": "2024-12-09T10:00:00Z",
  "updated_at": "2024-12-09T10:00:00Z"
}
```

#### List Assessments
```http
GET /api/assessments?status=completed&sector=textile
Authorization: Bearer {token}

Response 200:
[
  {
    "id": 1,
    "user_id": 1,
    "name": "Textile Production Q4 2024",
    "sector": "textile",
    "date": "2024-12-01",
    "status": "completed",
    "total_emissions": 2450.5,
    "created_at": "2024-12-09T10:00:00Z",
    "updated_at": "2024-12-09T10:00:00Z"
  }
]
```

#### Get Assessment
```http
GET /api/assessments/1
Authorization: Bearer {token}

Response 200:
{
  "id": 1,
  "user_id": 1,
  "name": "Textile Production Q4 2024",
  "sector": "textile",
  "date": "2024-12-01",
  "status": "completed",
  "total_emissions": 2450.5,
  "created_at": "2024-12-09T10:00:00Z",
  "updated_at": "2024-12-09T10:00:00Z",
  "phases": [
    {
      "id": 1,
      "assessment_id": 1,
      "phase_type": "rawMaterial",
      "electricity": 500,
      "fuel": 200,
      "water": 100,
      "materials": 800,
      "waste": 0,
      "transport": 0,
      "packaging": 0,
      "storage": 0,
      "energy": 0,
      "maintenance": 0,
      "duration": 0,
      "recycling": 0,
      "landfill": 0,
      "incineration": 0,
      "emissions_total": 1350.4
    }
  ]
}
```

#### Update Assessment
```http
PUT /api/assessments/1
Authorization: Bearer {token}
Content-Type: application/json

{
  "status": "completed",
  "name": "Updated Assessment Name"
}

Response 200:
{
  "id": 1,
  "user_id": 1,
  "name": "Updated Assessment Name",
  "sector": "textile",
  "date": "2024-12-01",
  "status": "completed",
  "total_emissions": 2450.5,
  "created_at": "2024-12-09T10:00:00Z",
  "updated_at": "2024-12-09T10:15:00Z"
}
```

#### Delete Assessment
```http
DELETE /api/assessments/1
Authorization: Bearer {token}

Response 200:
{
  "success": true
}
```

#### Get Recommendations
```http
GET /api/assessments/1/recommendations
Authorization: Bearer {token}

Response 200:
{
  "assessment_id": 1,
  "sector": "textile",
  "emissions": {
    "rawMaterial": 1350.4,
    "manufacturing": 980.3,
    "distribution": 320.5,
    "use": 180.8,
    "disposal": -30,
    "total": 2782
  },
  "recommendations": [
    "Consider sourcing sustainable raw materials to reduce extraction emissions",
    "Implement supplier sustainability requirements",
    "Upgrade manufacturing equipment to more efficient models"
  ]
}
```

## Input Validation

### Numeric Ranges

All numeric inputs are strictly validated within these ranges:

| Field | Min | Max | Unit |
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

### Validation Rules

- **Name**: 3-255 characters
- **Sector**: One of: textile, automotive, cement, steel, chemical, food
- **Date**: Cannot be in the future
- **Status**: One of: draft, in-progress, completed, archived
- **Email**: Valid email format
- **Password**: Min 8 chars, must contain uppercase, lowercase, number, special char

## Error Responses

### Validation Error
```json
{
  "error": "Validation failed",
  "details": [
    {
      "field": "electricity",
      "message": "cannot exceed 1000000"
    }
  ]
}
```

### Authentication Error
```json
{
  "error": "Invalid or expired token"
}
```

### Resource Not Found
```json
{
  "error": "Assessment not found"
}
```

### Duplicate Resource
```json
{
  "error": "Resource already exists"
}
```

## Emission Calculations

### Emission Factors (kg CO₂e per unit)

- Electricity: 0.82 kg CO₂e/kWh (India grid)
- Fuel: 2.68 kg CO₂e/liter
- Water: 0.34 kg CO₂e/m³
- Materials: 1.5 kg CO₂e/kg
- Waste: 0.5 kg CO₂e/kg
- Transport: 0.15 kg CO₂e/km
- Packaging: 2.1 kg CO₂e/kg
- Storage: 0.5 kg CO₂e/kWh
- Energy: 0.82 kg CO₂e/kWh
- Maintenance: 1.2 kg CO₂e/kg
- Recycling: -0.3 kg CO₂e/kg (negative = benefit)
- Landfill: 0.45 kg CO₂e/kg
- Incineration: 0.92 kg CO₂e/kg

### Calculation Method

```
Phase Emissions = Σ(Input × Emission Factor)
Total Emissions = Σ(All Phase Emissions)
```

## Database Schema

### users
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  company TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### assessments
```sql
CREATE TABLE assessments (
  id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL,
  name TEXT NOT NULL,
  sector TEXT NOT NULL,
  date DATE NOT NULL,
  status TEXT DEFAULT 'draft',
  total_emissions REAL NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### phases
```sql
CREATE TABLE phases (
  id INTEGER PRIMARY KEY,
  assessment_id INTEGER NOT NULL,
  phase_type TEXT NOT NULL,
  electricity REAL DEFAULT 0,
  fuel REAL DEFAULT 0,
  water REAL DEFAULT 0,
  materials REAL DEFAULT 0,
  waste REAL DEFAULT 0,
  transport REAL DEFAULT 0,
  packaging REAL DEFAULT 0,
  storage REAL DEFAULT 0,
  energy REAL DEFAULT 0,
  maintenance REAL DEFAULT 0,
  duration REAL DEFAULT 0,
  recycling REAL DEFAULT 0,
  landfill REAL DEFAULT 0,
  incineration REAL DEFAULT 0,
  emissions_total REAL NOT NULL,
  FOREIGN KEY (assessment_id) REFERENCES assessments(id)
);
```

### audit_logs
```sql
CREATE TABLE audit_logs (
  id INTEGER PRIMARY KEY,
  user_id INTEGER,
  action TEXT NOT NULL,
  resource_type TEXT NOT NULL,
  resource_id INTEGER,
  changes TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## Logging

The application logs to:
- **Console**: Development mode (colorized)
- **logs/error.log**: All errors
- **logs/combined.log**: All requests and operations

Log levels: error, warn, info, debug

## Performance

- **Database**: Indexed queries for fast lookups
- **Caching**: Query result caching via SQLite
- **Validation**: Early validation to prevent invalid data
- **Rate Limiting**: Prevents abuse

## Testing

Test with curl or Postman:

```bash
# Register
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "TestPass123!",
    "company": "Test Corp"
  }'

# Login
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "TestPass123!"
  }'

# Create Assessment (use token from login)
curl -X POST http://localhost:3001/api/assessments \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Assessment",
    "sector": "textile",
    "date": "2024-12-01",
    "rawMaterial": {"electricity": 100},
    "manufacturing": {"electricity": 100},
    "distribution": {"transport": 50},
    "use": {"energy": 75},
    "disposal": {"landfill": 30}
  }'
```

## Deployment

For production deployment:

1. Set `NODE_ENV=production`
2. Update `JWT_SECRET` to a strong random value
3. Configure `CORS_ORIGIN` for your domain
4. Use a production database (PostgreSQL recommended)
5. Set up reverse proxy (nginx)
6. Enable HTTPS/SSL
7. Configure logging aggregation
8. Set up monitoring and alerts

## Support

For issues or questions, check logs and error responses for detailed debugging information.
