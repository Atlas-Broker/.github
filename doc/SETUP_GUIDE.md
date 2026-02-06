# 🚀 Atlas Setup Guide

**Complete setup instructions for all three repositories**

---

## 📋 Prerequisites

Before starting, ensure you have:

- **Python 3.11+** (for backend)
- **Node.js 18+** (for frontend)
- **Git** installed
- **Terminal/Command Prompt** access
- **Text editor** (VS Code recommended)

### Required Accounts

1. **[Supabase](https://supabase.com)** - PostgreSQL database (free tier available)
2. **[MongoDB Atlas](https://www.mongodb.com/cloud/atlas)** - MongoDB database (free tier available)
3. **[Google AI Studio](https://makersuite.google.com/)** - Gemini API key (free tier available)
4. **[Clerk](https://clerk.com)** - Authentication (free tier available)

---

## 🗂️ Repository Structure

Create a workspace directory:

```bash
mkdir Atlas-Broker
cd Atlas-Broker
```

Your final structure should look like:

```
Atlas-Broker/
├── .github/                 # Organization-level docs (this repo)
│   ├── README.md
│   └── doc/
├── atlas-database/          # Database schemas & migrations
├── atlas-backend/           # FastAPI Python backend
└── atlas-frontend/          # Next.js React frontend
```

---

## 📊 Part 1: Database Setup

### Step 1: Clone Repository

```bash
cd Atlas-Broker
git clone https://github.com/your-org/atlas-database.git
cd atlas-database
```

### Step 2: Setup Supabase

1. **Create Supabase Project:**
   - Go to https://supabase.com/dashboard
   - Click "New Project"
   - Choose organization and project name
   - Select region (choose closest to you)
   - Create project (takes ~2 minutes)

2. **Get Credentials:**
   - Go to Project Settings → API
   - Copy **Project URL** and **anon key**
   - Go to Project Settings → Database
   - Copy **Connection string** (or use SQL Editor)

3. **Deploy Migrations:**

**Option A: Using Supabase SQL Editor (Recommended)**
   - Open SQL Editor in Supabase Dashboard
   - Copy contents of `migrations/supabase/001_unified_schema.sql`
   - Paste and run
   - Copy contents of `migrations/supabase/002_agent_competition.sql`
   - Paste and run

**Option B: Using psql CLI**
```bash
# Install psql if needed (comes with PostgreSQL)
psql "your-connection-string-here" -f migrations/supabase/001_unified_schema.sql
psql "your-connection-string-here" -f migrations/supabase/002_agent_competition.sql
```

**Option C: Using Supabase CLI**
```bash
# Install Supabase CLI
npm install -g supabase

# Link to project
supabase link --project-ref your-project-ref

# Push migrations
supabase db push
```

4. **Verify Setup:**
```sql
-- Run in SQL Editor
SELECT * FROM agent_competitors;
-- Should return 4 rows (Gemini models)

SELECT table_name FROM information_schema.tables 
WHERE table_schema = 'public' 
ORDER BY table_name;
-- Should show all tables created
```

### Step 3: Setup MongoDB

1. **Create MongoDB Atlas Cluster:**
   - Go to https://cloud.mongodb.com
   - Create free cluster (M0 Sandbox)
   - Choose cloud provider and region
   - Cluster takes ~5 minutes to create

2. **Configure Access:**
   - Database Access → Add New Database User
   - Create username and password (save these!)
   - Network Access → Add IP Address
   - Allow access from anywhere: `0.0.0.0/0` (for development)

3. **Get Connection String:**
   - Clusters → Connect → Connect your application
   - Choose Node.js driver
   - Copy connection string
   - Replace `<password>` with your password
   - Example: `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority`

4. **Verify Connection:**
```bash
# Using mongosh (MongoDB Shell)
mongosh "your-connection-string-here"

# In shell:
> use atlas_production
> db.agent_traces.insertOne({test: true})
> db.agent_traces.find()
```

### Step 4: Document Your Credentials

Save these for later (DO NOT commit to git):

```
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...

MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB_NAME=atlas_production
```

---

## ⚙️ Part 2: Backend Setup

### Step 1: Clone Repository

```bash
cd ..
git clone https://github.com/your-org/atlas-backend.git
cd atlas-backend
```

### Step 2: Create Virtual Environment

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

You should see `(venv)` in your terminal prompt.

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This installs:
- FastAPI, Uvicorn
- SQLAlchemy, asyncpg
- pymongo, motor
- google-generativeai
- loguru, APScheduler
- and more...

### Step 4: Get Google AI API Key

1. Go to https://makersuite.google.com/app/apikey
   (or https://aistudio.google.com/app/apikey)
2. Click "Create API Key"
3. Copy the key (starts with `AIzaSy...`)

### Step 5: Get Clerk Credentials

1. Go to https://dashboard.clerk.com
2. Create application
3. Choose authentication providers (Google, Email recommended)
4. Get credentials:
   - Dashboard → API Keys
   - Copy **Publishable Key** and **Secret Key**

5. Create JWT Template for Supabase:
   - Dashboard → JWT Templates
   - Click "New Template"
   - Choose "Supabase"
   - Copy Supabase URL
   - Save template

### Step 6: Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```bash
# Environment
ENVIRONMENT=development

# Supabase
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...

# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB_NAME=atlas_production

# Google AI
GOOGLE_AI_API_KEY=AIzaSy...

# Clerk (optional for dev)
CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

### Step 7: Test Backend

```bash
uvicorn app.main:app --reload
```

**Expected output:**
```
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Application startup complete.
INFO:     Scheduler started:
INFO:       - Autonomous pilot: 9am, 3pm Mon-Fri EST
INFO:       - Agent competition: 10am Mon-Fri EST
```

**Test endpoints:**
- Health: http://localhost:8000/health
- API Docs: http://localhost:8000/docs
- Leaderboard: http://localhost:8000/api/v1/competition/leaderboard

### Step 8: Seed Competition Data

In a new terminal:
```bash
curl -X POST http://localhost:8000/api/v1/jobs/run-competition-dev
```

**Expected response:**
```json
{
  "status": "completed",
  "agents_count": 4,
  "message": "✅ Competition run completed (DEV MODE)",
  "results": [...]
}
```

---

## 🎨 Part 3: Frontend Setup

### Step 1: Clone Repository

```bash
cd ..
git clone https://github.com/your-org/atlas-frontend.git
cd atlas-frontend
```

### Step 2: Install Dependencies

```bash
npm install
```

This installs:
- Next.js, React, TypeScript
- Tailwind CSS, shadcn/ui
- Clerk, Supabase client
- Recharts, Lucide icons
- and more...

### Step 3: Configure Environment

```bash
cp env.template .env.local
```

Edit `.env.local`:

```bash
# Backend API
NEXT_PUBLIC_API_URL=http://localhost:8000

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_WEBHOOK_SECRET=whsec_...  # Optional

# Clerk Routes
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...

# MongoDB (for frontend API routes)
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB_NAME=atlas_production

# Google AI (for frontend agent features)
GOOGLE_AI_API_KEY=AIzaSy...
GOOGLE_AI_MODEL=gemini-1.5-flash
```

### Step 4: Test Frontend

```bash
npm run dev
```

**Expected output:**
```
▲ Next.js 16.1.4
- Local:        http://localhost:3000
- Environments: .env.local
✓ Ready in 2.3s
```

**Test pages:**
- Home: http://localhost:3000
- Competition: http://localhost:3000/competition
- Sign Up: http://localhost:3000/sign-up
- Dashboard: http://localhost:3000/dashboard (after sign up)

### Step 5: Create Test User

1. Go to http://localhost:3000
2. Click "Get Started Free"
3. Sign up with email or Google
4. Verify you can access dashboard

---

## ✅ Verification Checklist

### Database
- [ ] Supabase project created
- [ ] Migration 001 applied successfully
- [ ] Migration 002 applied successfully
- [ ] `agent_competitors` table has 4 rows
- [ ] MongoDB cluster created
- [ ] Connection string works

### Backend
- [ ] Virtual environment activated
- [ ] Dependencies installed
- [ ] `.env` configured with all credentials
- [ ] Server starts without errors
- [ ] `/health` endpoint returns 200
- [ ] `/docs` shows API documentation
- [ ] Competition dev endpoint works
- [ ] Leaderboard returns 4 agents

### Frontend
- [ ] Dependencies installed
- [ ] `.env.local` configured
- [ ] Dev server starts without errors
- [ ] Home page loads
- [ ] Competition page loads with charts
- [ ] Can sign up new user
- [ ] Dashboard is accessible

---

## 🐛 Common Issues & Solutions

### Issue: "Connection refused" to Supabase

**Solution:**
- Check Supabase project is not paused
- Verify connection string is correct
- Check IP whitelist in Supabase settings

### Issue: "Authentication failed" to MongoDB

**Solution:**
- Verify username and password are correct
- Replace `<password>` in connection string
- Check network access allows your IP

### Issue: Backend won't start - "Module not found"

**Solution:**
```bash
# Deactivate and reactivate venv
deactivate
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

### Issue: Frontend build fails - Type errors

**Solution:**
```bash
# Clear Next.js cache
rm -rf .next
npm run build
```

### Issue: "Not authenticated" on API calls

**Solution:**
- Use dev endpoints (suffix with `-dev`)
- Check Clerk keys are correct
- Verify JWT template is configured

### Issue: Competition page shows "No data"

**Solution:**
```bash
# Seed data manually
curl -X POST http://localhost:8000/api/v1/jobs/run-competition-dev
```

---

## 🚀 Next Steps

### For Development:
1. Read [Architecture Documentation](./ARCHITECTURE.md)
2. Explore [API Documentation](http://localhost:8000/docs)
3. Check repository-specific docs in each `/doc` folder

### For Testing:
1. Run competition manually to populate data
2. Test all frontend pages
3. Try creating orders in dashboard
4. View agent reasoning in competition page

### For Production Deployment:
1. Follow [Production Deployment Guide](./PRODUCTION_DEPLOYMENT.md) (coming soon)
2. Deploy database migrations
3. Deploy backend to Render/AWS
4. Deploy frontend to Vercel
5. Configure production environment variables

---

## 📚 Additional Resources

- **Supabase Docs:** https://supabase.com/docs
- **MongoDB Atlas Docs:** https://www.mongodb.com/docs/atlas/
- **FastAPI Docs:** https://fastapi.tiangolo.com
- **Next.js Docs:** https://nextjs.org/docs
- **Clerk Docs:** https://clerk.com/docs
- **Google AI Docs:** https://ai.google.dev/docs

---

## 🎉 Setup Complete!

You now have Atlas running locally with:
- ✅ Database with competition data
- ✅ Backend with AI agents
- ✅ Frontend with charts and dashboard
- ✅ Authentication working
- ✅ Competition ready to run

**Start trading! 🚀**

---

**[Back to Main README](../README.md)**
