# Quick Start Guide - LCA App for Manufacturing

## Prerequisites
- Node.js 16+ and npm 8+

## 5-Minute Setup

### 1. Install Dependencies
```bash
cd "LCA App for Manufacturing"
npm install
```

### 2. Start Backend (Terminal 1)
```bash
npm run api
```
✅ Backend running on `http://localhost:3001`

### 3. Start Frontend (Terminal 2)
```bash
npm run dev
```
✅ Application running on `http://localhost:5173`

## What You Get

The app will open with:
- **Dashboard**: View existing assessments and metrics
- **Data Entry**: Create new LCA assessments (6-step wizard)
- **Visualization**: See environmental impact charts
- **Reports**: Generate compliance reports
- **Database**: Reference sector information

## First Steps

1. **Create an Assessment**:
   - Click "Data Entry" tab
   - Follow the 6-step wizard
   - Enter values for each lifecycle phase
   - Click "Complete Assessment"

2. **View Results**:
   - Assessment appears on Dashboard
   - Check Visualization for impact breakdown
   - Generate reports from Reports tab

## Build for Production

```bash
npm run build
npm run preview
```

Production build in `dist/` directory

## Run Tests

```bash
npm run test
```

## Project Structure

```
src/
├── components/        # UI components
├── api/              # Axios + React Query
├── hooks/            # Custom React hooks
├── types/            # TypeScript interfaces
└── styles/           # Tailwind CSS
```

## Key Features

✅ **Multi-step Assessment Form** - 6-step wizard for data entry  
✅ **Real-time Calculations** - Automatic emissions calculation  
✅ **Responsive Dashboard** - Real-time metrics and charts  
✅ **Data Persistence** - Mock backend (json-server)  
✅ **Full CRUD** - Create, read, update, delete assessments  
✅ **TypeScript** - Full type safety  
✅ **Testing** - Comprehensive test suite  

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| "Cannot connect to API" | Ensure `npm run api` is running on port 3001 |
| "Module not found" | Run `npm install` again |
| "Port already in use" | Kill process on port 5173 or 3001, or change in code |
| "Build fails" | Delete `dist/` and `node_modules/`, then reinstall |

## API Endpoints

All endpoints available at `http://localhost:3001`:

```
GET    /assessments         # List all
POST   /assessments         # Create new
GET    /assessments/:id     # Get one
PUT    /assessments/:id     # Update
DELETE /assessments/:id     # Delete
```

## Next Steps

1. **Customize**: Modify emission factors in `src/types/assessment.ts`
2. **Deploy**: Build with `npm run build` and host on Vercel/Netlify
3. **Integrate**: Replace json-server with your backend API
4. **Extend**: Add authentication, more features, etc.

## Support & Resources

- **Main Documentation**: See `README.md`
- **Component Docs**: Check JSDoc comments in source files
- **TypeScript Types**: See `src/types/assessment.ts`
- **API Methods**: See `src/api/assessmentApi.ts`

---
**Happy LCA Assessing! 🌱**
