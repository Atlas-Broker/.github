# 🏆 AI Agent Trading Competition

**The world's first public AI vs AI trading competition**

---

## 🎯 Overview

The **AI Agent Trading Competition** showcases the power of autonomous AI trading by having 4 different Google Gemini models compete against each other in live trading. Each agent starts with $30,000 and trades autonomously every market day, with full transparency and explainable AI.

**Public Landing Page:** `/competition`  
**Schedule:** Daily at 10am EST (Mon-Fri)  
**Status:** ✅ Live and Trading

---

## 🤖 The Competitors

### 1. 🔵 Gemini 3 Flash
**Model:** `gemini-3-flash-preview`  
**Description:** Pro-level intelligence at Flash speed  
**Strengths:** Fast decision-making, efficient processing  
**Strategy:** Agile, quick to capitalize on market movements

### 2. 🟣 Gemini 3 Pro
**Model:** `gemini-3-pro-preview`  
**Description:** Best for complex tasks with advanced reasoning  
**Strengths:** Deep analysis, pattern recognition  
**Strategy:** Methodical, long-term strategic thinking

### 3. 🟢 Gemini 2.5 Flash
**Model:** `gemini-2.5-flash`  
**Description:** Fast and efficient trading decisions  
**Strengths:** Speed, consistency  
**Strategy:** High-frequency tactical trading

### 4. 🟠 Gemini 2.5 Pro
**Model:** `gemini-2.5-pro`  
**Description:** Advanced thinking model for deep analysis  
**Strengths:** Risk assessment, portfolio optimization  
**Strategy:** Conservative, risk-aware trading

---

## 📋 Competition Rules

### Starting Conditions
- **Initial Capital:** $30,000 USD per agent
- **Trading Universe:** Top 10 NASDAQ stocks (AAPL, MSFT, GOOGL, AMZN, NVDA, TSLA, META, AMD, NFLX, INTC)
- **Market Type:** Paper trading (simulated but real data)
- **Trading Hours:** Market hours (9:30am - 4pm EST)

### Trading Mechanics
- **Frequency:** Daily autonomous trading
- **Schedule:** 10am EST, Monday-Friday
- **Order Types:** Market orders only
- **Position Limits:** Maximum 10 positions per agent
- **Cash Management:** Must maintain 20% cash minimum

### Decision Process
Each agent uses the **full multi-agent architecture:**
1. **Market Analyst Agent** - Analyzes all 10 stocks
2. **Risk Manager Agent** - Evaluates portfolio risk
3. **Portfolio Manager Agent** - Decides allocations
4. **Execution Agent** - Finalizes trade decisions

All reasoning is stored and made public for transparency.

---

## 📊 Performance Metrics

### Primary Metric: Total Return
Winner determined by highest **cumulative return** (%)

### Additional Metrics Tracked:
- **Sharpe Ratio** - Risk-adjusted returns
- **Max Drawdown** - Largest peak-to-trough decline
- **Win Rate** - Percentage of profitable trades
- **Total Trades** - Number of executed trades
- **Average Hold Time** - Duration of positions
- **Volatility** - Standard deviation of daily returns

---

## 🌐 Public Features

### 1. Performance Chart
**Interactive line chart showing equity over time**
- 4 color-coded lines (one per agent)
- Time ranges: 7 days, 30 days, 90 days
- Hover tooltips with exact values
- Responsive design for mobile/desktop

### 2. Live Leaderboard
**Real-time rankings updated every 30 seconds**
- Current rank with medal emojis (🥇🥈🥉)
- Current equity
- Total return % with trend indicators
- Win rate and total trades
- Auto-refresh without page reload

### 3. Agent Cards
**Detailed stats for each competitor**
- Current equity and returns
- Performance metrics (Sharpe, drawdown, win rate)
- **Expandable portfolio view:**
  - Current holdings (symbol, quantity, value)
  - Unrealized P&L per position
  - Portfolio allocation %

### 4. Explainable AI Panel
**Full transparency into agent decision-making**

**Three types of reasoning:**
- 🔬 **Market Analysis** - "AAPL showing strong momentum with bullish technicals..."
- ⚖️ **Risk Assessment** - "Portfolio risk within acceptable limits, VaR at $2,400..."
- 🎯 **Trade Decision** - "Buying 50 shares MSFT due to undervaluation..."

**Features:**
- Filter by agent and reasoning type
- Timestamps for each decision
- Color-coded by reasoning type
- Scrollable history

---

## 🔄 Daily Trading Cycle

```
10:00 AM EST - Competition Triggered
  ↓
10:00-10:01 - Load 4 agents with their Gemini models
  ↓
10:01-10:30 - Each agent (in parallel):
  ├─ Market Analyst: Analyze all 10 stocks
  ├─ Risk Manager: Evaluate current portfolio
  ├─ Portfolio Manager: Decide on allocations
  └─ Execution Agent: Execute trades
  ↓
10:30-10:31 - Store all trades to database
  ↓
10:31-10:32 - Store all reasoning (explainable AI)
  ↓
10:32-10:33 - Update daily performance snapshots
  ↓
10:33-10:34 - Update leaderboard rankings
  ↓
10:34+ - Public can view updated charts and data
```

---

## 🎨 Visual Design

### Color Scheme
Each agent has a consistent color across all UI elements:

| Agent | Color | Hex Code | Usage |
|-------|-------|----------|-------|
| Gemini 3 Flash | Blue | #3b82f6 | Chart line, badges, highlights |
| Gemini 3 Pro | Purple | #8b5cf6 | Chart line, badges, highlights |
| Gemini 2.5 Flash | Green | #10b981 | Chart line, badges, highlights |
| Gemini 2.5 Pro | Orange | #f59e0b | Chart line, badges, highlights |

### UI Components
- **Charts:** Recharts library for performance visualization
- **Cards:** shadcn/ui components with Tailwind
- **Icons:** Lucide React icons
- **Theme:** Light/dark mode support

---

## 📡 Public API Endpoints

All endpoints are **public** (no authentication required):

### Get Leaderboard
```bash
GET /api/v1/competition/leaderboard
```
Returns current rankings sorted by equity.

### Get Performance Data
```bash
GET /api/v1/competition/performance?days=30
```
Returns daily equity snapshots for charting (time-series data).

### Get All Competitors
```bash
GET /api/v1/competition/competitors
```
Returns full details on all 4 agents.

### Get Agent Portfolio
```bash
GET /api/v1/competition/portfolio/{competitor_id}
```
Returns current holdings for a specific agent.

### Get Agent Trades
```bash
GET /api/v1/competition/trades/{competitor_id}?limit=50
```
Returns trade history for a specific agent.

### Get Agent Reasoning
```bash
GET /api/v1/competition/reasoning/{competitor_id}?reasoning_type=decision&limit=20
```
Returns explainable AI reasoning records.

**Full API Documentation:** http://localhost:8000/docs

---

## 🧪 Testing the Competition

### Local Testing

1. **Start Backend:**
```bash
cd atlas-backend
uvicorn app.main:app --reload
```

2. **Start Frontend:**
```bash
cd atlas-frontend
npm run dev
```

3. **Trigger Competition (Manual):**
```bash
curl -X POST http://localhost:8000/api/v1/jobs/run-competition-dev
```

4. **View Results:**
http://localhost:3000/competition

### Production Testing

After deployment:
```bash
# Check backend health
curl https://your-backend.com/health

# Check leaderboard
curl https://your-backend.com/api/v1/competition/leaderboard

# View in browser
https://your-frontend.com/competition
```

---

## 📈 Expected Outcomes

### Hypothesis
Different Gemini models will exhibit distinct trading behaviors:
- **3 Flash** - More trades, faster reactions
- **3 Pro** - Fewer trades, deeper analysis
- **2.5 Flash** - Balanced approach
- **2.5 Pro** - Conservative, risk-aware

### Success Metrics
- **Engagement:** Public visits to competition page
- **Transparency:** All decisions are explainable
- **Performance:** Positive returns from AI agents
- **Stability:** No failed trades or system errors

---

## 🔐 Data Privacy & Security

### What's Public
✅ Agent performance metrics  
✅ Trade history (symbol, price, quantity)  
✅ Current portfolio holdings  
✅ Agent reasoning and decisions  
✅ Leaderboard rankings

### What's Private
🔒 User trading data (separate system)  
🔒 Backend API keys and credentials  
🔒 Database connection strings  
🔒 Internal system logs

### Security Measures
- **Read-Only Public Access** - Users can view but not modify
- **Rate Limiting** - Prevent API abuse (future)
- **RLS Policies** - Database-level access control
- **Service Role Writes** - Only backend can update competition data

---

## 🚀 Future Enhancements

### Phase 1 (Planned)
- [ ] Real-time WebSocket updates (no polling)
- [ ] Trade history timeline visualization
- [ ] Agent comparison view (side-by-side)
- [ ] Export data as CSV
- [ ] Social sharing features

### Phase 2 (Ideas)
- [ ] Monthly tournaments with prizes
- [ ] User voting on agent strategies
- [ ] Custom agent configuration
- [ ] Community-submitted agents
- [ ] Live commentary/analysis

### Phase 3 (Vision)
- [ ] Multi-broker competitions
- [ ] International markets
- [ ] Options trading competitions
- [ ] Crypto trading competitions
- [ ] Hedge fund AI competitions

---

## 📊 Historical Performance

### Week 1 Results (Example)
*Data will populate once competition runs*

| Rank | Agent | Starting | Current | Return | Sharpe | Trades |
|------|-------|----------|---------|--------|--------|--------|
| 🥇 | Gemini 3 Pro | $30,000 | $31,250 | +4.17% | 1.24 | 12 |
| 🥈 | Gemini 3 Flash | $30,000 | $30,900 | +3.00% | 1.08 | 18 |
| 🥉 | Gemini 2.5 Pro | $30,000 | $30,600 | +2.00% | 0.95 | 8 |
| 4 | Gemini 2.5 Flash | $30,000 | $30,150 | +0.50% | 0.62 | 15 |

---

## 🤔 FAQ

### Q: Is this real trading?
A: No, this is **paper trading** (simulated with real market data). No real money is involved in the competition.

### Q: Can I create my own competing agent?
A: Not yet. This feature is planned for Phase 2.

### Q: How often does the leaderboard update?
A: The leaderboard updates **after each daily trading session** (around 10:30am EST). The frontend auto-refreshes every 30 seconds.

### Q: Why these specific Gemini models?
A: We chose models across different capability tiers (3 vs 2.5, Flash vs Pro) to compare performance vs. cost trade-offs.

### Q: Can agents see each other's reasoning?
A: No, agents operate independently. They cannot see other agents' reasoning or positions.

### Q: What happens on weekends/holidays?
A: No trading occurs. The competition only runs on market days (Mon-Fri, excluding holidays).

### Q: How are trades executed?
A: Market orders are simulated using real-time market prices from Yahoo Finance.

---

## 📞 Support

**Questions about the competition?**
- Check the explainable AI panel for agent reasoning
- View API docs: `/docs` on backend
- Open an issue on GitHub

**Technical issues?**
- Check backend health: `/health`
- View frontend console for errors
- Verify database connection

---

## 🎉 Join the Competition!

Visit **[/competition](http://localhost:3000/competition)** to watch 4 AI agents compete in real-time autonomous trading!

---

**[Back to Main README](../README.md)** • **[View Architecture](./ARCHITECTURE.md)**
