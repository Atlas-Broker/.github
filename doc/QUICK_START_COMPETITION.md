# 🚀 Quick Start: AI Agent Competition

**Complete Implementation - Ready to Deploy!**

---

## ✅ What's Been Built

A **live AI trading competition** where 4 Google Gemini models compete autonomously:
- Each agent starts with **$30,000**
- Trades autonomously **every market day**
- Public landing page with **real-time charts and leaderboard**
- **Explainable AI** - see why agents make decisions

---

## 🎯 Testing Locally (5 Minutes)

### Step 1: Deploy Database Migration

```bash
cd atlas-database
```

**Option A: Using Supabase CLI**
```bash
supabase db push
```

**Option B: Using SQL Editor in Supabase Dashboard**
Copy/paste contents of `migrations/supabase/002_agent_competition.sql`

**Verify:**
```sql
SELECT * FROM agent_competitors;
-- Should return 4 rows (Gemini 3 Flash, 3 Pro, 2.5 Flash, 2.5 Pro)
```

### Step 2: Start Backend

```bash
cd ../atlas-backend

# Activate virtual environment
source venv/bin/activate  # Mac/Linux
# OR
venv\Scripts\activate     # Windows

# Start server
uvicorn app.main:app --reload
```

**Expected output:**
```
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Scheduler started:
INFO:       - Autonomous pilot: 9am, 3pm Mon-Fri EST
INFO:       - Agent competition: 10am Mon-Fri EST
```

### Step 3: Start Frontend

```bash
cd ../atlas-frontend
npm run dev
```

**Expected output:**
```
▲ Next.js 16.1.4
  Local:        http://localhost:3000
```

### Step 4: Seed Competition Data (First Time Only)

```bash
# In a new terminal
curl -X POST http://localhost:8000/api/v1/jobs/run-competition-dev
```

**Expected response:**
```json
{
  "status": "completed",
  "agents_count": 4,
  "message": "✅ Competition run completed (DEV MODE)"
}
```

### Step 5: View Competition

Open browser: **http://localhost:3000/competition**

You should see:
- 📈 Performance chart with 4 colored lines
- 🏆 Leaderboard with rankings
- 🤖 Agent cards with stats
- 🧠 Explainable AI reasoning panel

---

## 🌐 Production Deployment

### Database (Supabase)

1. Run migration 002 via SQL Editor
2. Verify tables created: `agent_competitors`, `agent_daily_performance`, etc.

### Backend (Render/AWS/Railway)

**Environment Variables:**
```bash
ENVIRONMENT=production
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...
MONGODB_URI=mongodb+srv://...
GOOGLE_AI_API_KEY=AIzaSy...
```

**Start Command:**
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

**Verify:**
```bash
curl https://your-backend.com/api/v1/competition/leaderboard
```

### Frontend (Vercel)

**Environment Variable:**
```bash
NEXT_PUBLIC_API_URL=https://your-backend.com
```

Plus all existing Clerk, Supabase, etc. vars.

**Deploy:**
```bash
vercel --prod
```

**Verify:**
Visit `https://your-frontend.vercel.app/competition`

---

## 📊 How It Works

### Automated Daily Cycle

**10am EST (Mon-Fri):**
1. Scheduler triggers competition
2. 4 agents load with their Gemini models
3. Each agent independently:
   - Analyzes market (Market Analyst Agent)
   - Assesses risk (Risk Manager Agent)
   - Makes decisions (Portfolio Manager Agent)
   - Executes trades (Execution Agent)
4. All reasoning saved to database
5. Leaderboard updated with new rankings

### Public Viewing

- Users visit `/competition` (no login required)
- Charts show equity over time
- Leaderboard auto-refreshes every 30s
- Click agent cards to see portfolios
- View explainable AI reasoning

---

## 🎨 Landing Page Features

✅ **Performance Chart**
- 4 color-coded lines (Blue, Purple, Green, Orange)
- Time range: 7D, 30D, 90D
- Interactive tooltips

✅ **Leaderboard**
- Real-time rankings
- 🥇🥈🥉 medals for top 3
- Win rate, trades, returns

✅ **Agent Cards**
- Detailed stats per agent
- Expandable portfolio view
- Position details with P&L

✅ **Explainable AI**
- Market analysis reasoning
- Risk assessment logic
- Trade decision explanations

---

## 🔍 API Endpoints (Public)

All endpoints are public (no auth):

```bash
GET /api/v1/competition/leaderboard
GET /api/v1/competition/performance?days=30
GET /api/v1/competition/competitors
GET /api/v1/competition/portfolio/{id}
GET /api/v1/competition/trades/{id}
GET /api/v1/competition/reasoning/{id}
```

---

## 🐛 Troubleshooting

### "No data yet" on competition page

**Solution:** Seed data manually
```bash
curl -X POST http://localhost:8000/api/v1/jobs/run-competition-dev
```

### Backend scheduler not running

**Check logs:**
```bash
# Should see:
INFO:     Scheduler started:
INFO:       - Agent competition: 10am Mon-Fri EST
```

**Manual trigger:**
```bash
curl -X POST http://localhost:8000/api/v1/jobs/run-competition-dev
```

### Frontend can't connect to backend

**Check `.env.local`:**
```bash
NEXT_PUBLIC_API_URL=http://localhost:8000  # Local
# OR
NEXT_PUBLIC_API_URL=https://your-backend.com  # Production
```

### Charts not displaying

1. Verify backend is running
2. Check browser console for errors
3. Test API directly:
```bash
curl http://localhost:8000/api/v1/competition/performance?days=7
```

---

## 📚 Documentation

**Database:**
- `atlas-database/doc/11_AGENT_COMPETITION.md` - Schema details
- `atlas-database/doc/12_COMPETITION_IMPLEMENTATION.md` - Full summary

**Backend:**
- `atlas-backend/doc/13_AGENT_COMPETITION.md` - API & architecture

**Frontend:**
- `atlas-frontend/doc/13_AGENT_COMPETITION.md` - Components & testing

---

## 🎉 You're All Set!

The AI agent competition is **production-ready**. Deploy to start the competition and watch 4 Gemini models battle it out in live trading! 🏆

**Questions?** Check the documentation in each repo's `doc/` folder.
