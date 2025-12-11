# Documentation Navigation Guide

This guide helps you find the right documentation for your needs.

## 🚀 I Want to Get Started NOW

**Start here**: [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) → Quick Start section

```bash
# Terminal 1: Backend
cd backend
npm run dev

# Terminal 2: Frontend  
npm run dev
```

Then open http://localhost:5173

**Time needed**: 2 minutes to start

---

## 📚 Documentation by Purpose

### 1. Setting Up & Running

| Question | Document | Section |
|----------|----------|---------|
| How do I install everything? | [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) | Installation |
| How do I run the app? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Running the Application |
| How do I fix startup issues? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Troubleshooting |
| What are the ports? | [README.md](README.md) | Quick Start |
| What are environment variables? | [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) | Environment Variables |

### 2. Understanding the Architecture

| Question | Document | Section |
|----------|----------|---------|
| What's the overall architecture? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Architecture Overview |
| What files do what? | [README.md](README.md) | File Structure |
| What's the database schema? | [BACKEND_API.md](BACKEND_API.md) | Database Schema |
| How are calculations done? | [README.md](README.md) | Emission Calculations |
| What validation rules apply? | [README.md](README.md) | Validation Rules |

### 3. Using the API

| Question | Document | Section |
|----------|----------|---------|
| What endpoints exist? | [BACKEND_API.md](BACKEND_API.md) | API Endpoints |
| How do I call each endpoint? | [BACKEND_API.md](BACKEND_API.md) | (Each endpoint section) |
| How do I test with cURL? | [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) | Testing API with cURL |
| What validation errors can I get? | [BACKEND_API.md](BACKEND_API.md) | Error Responses |
| How do I authenticate? | [BACKEND_API.md](BACKEND_API.md) | Authentication Endpoints |

### 4. Testing & Debugging

| Question | Document | Section |
|----------|----------|---------|
| What test scenarios should I try? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Testing Scenarios |
| How do I test the API? | [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) | API Testing with cURL |
| What logs should I check? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Troubleshooting |
| Where are the logs? | [backend/README.md](backend/README.md) | Logging |
| How do I verify everything works? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Verification Checklist |

### 5. Understanding Validation

| Question | Document | Section |
|----------|----------|---------|
| What's the valid range for electricity? | [README.md](README.md) | Validation Rules → Numeric Ranges |
| What password is required? | [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) | Validation Rules → Password Requirements |
| What sectors are supported? | [BACKEND_API.md](BACKEND_API.md) | Validation Rules → Enum Validations |
| Why is my input rejected? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Validation Rules Reference |
| How are inputs validated? | [backend/README.md](backend/README.md) | Validation Rules |

### 6. Deployment & Production

| Question | Document | Section |
|----------|----------|---------|
| How do I deploy? | [backend/README.md](backend/README.md) | Deployment |
| What's the production checklist? | [README.md](README.md) | Deployment → Production Checklist |
| How do I use Docker? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | (Dockerfile example) |
| How do I configure for production? | [BACKEND_API.md](BACKEND_API.md) | Deployment |
| What environment variables do I need? | [backend/README.md](backend/README.md) | Environment Setup for Production |

### 7. Backend Specific

| Question | Document | Section |
|----------|----------|---------|
| How does the backend work? | [backend/README.md](backend/README.md) | Overview |
| What's the backend tech stack? | [backend/README.md](backend/README.md) | Architecture → Technology Stack |
| How do I build the backend? | [backend/README.md](backend/README.md) | Development → Building |
| How do I debug the backend? | [backend/README.md](backend/README.md) | Development → Debugging |
| What are the backend features? | [backend/README.md](backend/README.md) | Core Features |

### 8. Frontend Specific

| Question | Document | Section |
|----------|----------|---------|
| How does the frontend work? | [README.md](README.md) | Features |
| What are the components? | [README.md](README.md) | Features → (Dashboard, DataEntry, etc.) |
| How do I run the frontend? | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Running the Application |
| What's the frontend tech stack? | [README.md](README.md) | Tech Stack → Frontend |

### 9. Emission Calculations

| Question | Document | Section |
|----------|----------|---------|
| How are emissions calculated? | [README.md](README.md) | Emission Calculations |
| What are the emission factors? | [README.md](README.md) | Emission Calculations → Emission Factors |
| How do sector multipliers work? | [README.md](README.md) | Emission Calculations → Sector Multipliers |
| What's the formula? | [BACKEND_API.md](BACKEND_API.md) | Emission Calculations |
| How are recommendations generated? | [BACKEND_API.md](BACKEND_API.md) | (Recommendations endpoint) |

### 10. Troubleshooting

| Question | Document | Section |
|----------|----------|---------|
| Backend won't start | [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) | Common Issues & Solutions |
| CORS error in browser | [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) | Common Issues & Solutions |
| Database locked | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Troubleshooting |
| Authentication fails | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Troubleshooting |
| No data in frontend | [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Troubleshooting |
| Build fails | [backend/README.md](backend/README.md) | Troubleshooting |

---

## 📖 Document Quick Reference

### Main Documentation

| File | Purpose | Length | Best For |
|------|---------|--------|----------|
| **README.md** | Project overview | 5,000 words | Getting oriented |
| **INTEGRATION_GUIDE.md** | Full-stack guide | 8,500 words | Understanding architecture |
| **BACKEND_API.md** | API reference | 6,000 words | Using the API |
| **FULLSTACK_STARTUP.md** | Setup guide | 5,500 words | Getting started |
| **backend/README.md** | Backend docs | 6,000 words | Backend development |
| **SETUP_SUMMARY.md** | Implementation checklist | Details | Verification |
| **PHASE_2_COMPLETION.md** | What was built | Summary | Understanding what exists |
| **SESSION_CHANGELOG.md** | Changes made | Details | What changed in this session |

### Quick Links

**For First-Time Users**:
1. Read: [README.md](README.md) (5 min)
2. Follow: [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) (10 min)
3. Run: The two terminal commands above (2 min)

**For API Users**:
1. Check: [BACKEND_API.md](BACKEND_API.md) - API Endpoints (10 min)
2. Try: cURL examples from [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) (10 min)

**For Backend Developers**:
1. Read: [backend/README.md](backend/README.md) - Architecture (15 min)
2. Review: [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) - Database Schema (10 min)

**For Debugging**:
1. Check: [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) - Troubleshooting (10 min)
2. Review: `backend/logs/error.log` for backend issues
3. Check: Browser console (F12) for frontend issues

---

## 🎯 Common Tasks & Where to Find Help

### "I want to create an assessment"
→ [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) → First Time Usage Workflow

### "I want to test the API"
→ [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) → Testing API with cURL

### "I want to understand calculations"
→ [README.md](README.md) → Emission Calculations

### "I want to deploy to production"
→ [backend/README.md](backend/README.md) → Deployment

### "Something's broken"
→ [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) → Troubleshooting

### "I want to understand the database"
→ [BACKEND_API.md](BACKEND_API.md) → Database Schema

### "I want to understand validation"
→ [README.md](README.md) → Validation Rules

### "I want to understand the code structure"
→ [README.md](README.md) → File Structure

---

## 📊 Document Statistics

| Document | Words | Sections | Best Time | Purpose |
|----------|-------|----------|-----------|---------|
| README.md | 5,000 | 20+ | 10 min | Overview |
| INTEGRATION_GUIDE.md | 8,500 | 25+ | 20 min | Full setup & testing |
| BACKEND_API.md | 6,000 | 15+ | 15 min | API reference |
| FULLSTACK_STARTUP.md | 5,500 | 20+ | 15 min | Step-by-step startup |
| backend/README.md | 6,000 | 20+ | 15 min | Backend details |
| PHASE_2_COMPLETION.md | 3,500 | 15+ | 10 min | What was built |
| SESSION_CHANGELOG.md | 4,000 | 20+ | 10 min | Session summary |

**Total Documentation**: ~38,000 words across 7 files

---

## 🚀 Recommended Reading Order

### For First-Time Users
1. This file (2 min)
2. [README.md](README.md) (10 min)
3. Quick Start above (2 min to run)
4. [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) → First Use Workflow (10 min)

### For Frontend Developers
1. [README.md](README.md) (10 min)
2. [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) → Architecture (15 min)
3. Existing frontend code

### For Backend Developers
1. [backend/README.md](backend/README.md) (15 min)
2. [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) → Architecture (15 min)
3. [BACKEND_API.md](BACKEND_API.md) → Endpoints (15 min)

### For DevOps/Deployment
1. [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) → Building for Production
2. [backend/README.md](backend/README.md) → Deployment
3. [README.md](README.md) → Deployment

### For Testing/QA
1. [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) → Testing Scenarios
2. [FULLSTACK_STARTUP.md](FULLSTACK_STARTUP.md) → API Testing with cURL
3. [BACKEND_API.md](BACKEND_API.md) → Error Responses

---

## 💡 Tips

1. **Use Ctrl+F** to search for keywords in documentation
2. **Bookmark** [BACKEND_API.md](BACKEND_API.md) if you're developing
3. **Keep terminal open** to `backend/logs/error.log` while debugging
4. **Check browser console** (F12) for frontend errors
5. **Use the quick start** above first, then explore docs as needed

---

## 📝 Document Maintenance

Last updated: December 9, 2024
Status: ✅ Current
Total words: ~38,000
Files documented: 7
API endpoints: 6
Database tables: 4

---

**Next steps**: Pick a task from "Common Tasks & Where to Find Help" above and dive in!
