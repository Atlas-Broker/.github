# 🏗️ Atlas Platform Architecture

**Last Updated:** January 27, 2026  
**Version:** 2.0 (Multi-Agent System + Competition)

---

## 📋 Table of Contents

- [System Overview](#system-overview)
- [3-Tier Architecture](#3-tier-architecture)
- [Data Flow](#data-flow)
- [Multi-Agent System](#multi-agent-system)
- [Database Architecture](#database-architecture)
- [Security Model](#security-model)
- [Deployment Architecture](#deployment-architecture)

---

## System Overview

Atlas is a **microservices-based autonomous trading platform** built on a 3-tier architecture with separate concerns:

1. **Database Layer** - Single source of truth for schemas and migrations
2. **Backend Layer** - AI agents, business logic, and APIs
3. **Frontend Layer** - User interface and public pages

### Design Principles

- **Separation of Concerns** - Each repo has a single responsibility
- **Facts vs. Thoughts** - PostgreSQL for transactions, MongoDB for AI reasoning
- **Multi-Tenant** - Row-level security for user data isolation
- **Explainable AI** - All agent decisions are traceable
- **Autonomous First** - AI agents operate independently with human oversight

---

## 3-Tier Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     FRONTEND LAYER                           │
│                   (Next.js / Vercel)                         │
├─────────────────────────────────────────────────────────────┤
│  • User Dashboard            • Admin Panels                  │
│  • Public Competition Page   • Authentication (Clerk)        │
│  • Real-time Charts          • Dark Mode Support             │
└────────────┬────────────────────────────────────────────────┘
             │ REST API (HTTP/HTTPS)
             │
┌────────────▼────────────────────────────────────────────────┐
│                     BACKEND LAYER                            │
│                (FastAPI / Python / Render)                   │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────┐   │
│  │         MULTI-AGENT AI SYSTEM (Gemini)              │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │  Market Analyst  │  Risk Manager  │  Portfolio Mgr  │   │
│  │  Execution Agent │  Coordinator   │  Comm Hub       │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         COMPETITION COORDINATOR                      │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │  4 Gemini Models │  Daily Trading │  Leaderboard    │   │
│  └──────────────────────────────────────────────────────┘   │
│  • REST API Endpoints        • Trading Scheduler             │
│  • Market Data Service       • Auth Middleware               │
│  • Order Management          • Audit Logging                 │
└────────────┬────────────────────────────────────────────────┘
             │ SQL Queries (asyncpg) / Aggregation Pipeline
             │
┌────────────▼────────────────────────────────────────────────┐
│                     DATABASE LAYER                           │
│           (PostgreSQL + MongoDB / Supabase + Atlas)          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────┐    ┌─────────────────────────┐    │
│  │  SUPABASE (Postgres)│    │  MONGODB ATLAS          │    │
│  ├─────────────────────┤    ├─────────────────────────┤    │
│  │  FACTS (Structured) │    │  THOUGHTS (Unstructured)│    │
│  ├─────────────────────┤    ├─────────────────────────┤    │
│  │  • profiles         │    │  • agent_traces         │    │
│  │  • accounts         │    │  • market_data_cache    │    │
│  │  • orders           │    │  • agent_reasoning      │    │
│  │  • positions        │    │  • agent_runs           │    │
│  │  • trades           │    │                         │    │
│  │  • watchlists       │    │                         │    │
│  │  • agent_competitors│    │                         │    │
│  │  • agent_leaderboard│    │                         │    │
│  └─────────────────────┘    └─────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Flow

### User Trading Flow

```
1. User Sign Up/In
   ↓ (Clerk JWT)
2. Frontend → Backend (with auth token)
   ↓ (verify token)
3. Backend → Supabase (check user profile)
   ↓ (RLS policies enforced)
4. Dashboard Data Retrieved
   ↓ (orders, positions, portfolio)
5. Frontend Renders UI
```

### Autonomous Trading Flow

```
1. Scheduler Triggers (10am EST, Mon-Fri)
   ↓
2. Competition Coordinator Loads 4 Agents
   ↓
3. Each Agent (parallel):
   ├─ Market Analyst → Analyze AAPL, MSFT, GOOGL...
   ├─ Risk Manager → Evaluate portfolio risk
   ├─ Portfolio Manager → Decide allocations
   └─ Execution Agent → Execute trades
   ↓
4. Store Trades → Supabase (agent_trades table)
   ↓
5. Store Reasoning → MongoDB (agent_reasoning collection)
   ↓
6. Update Performance → Supabase (agent_daily_performance)
   ↓
7. Update Leaderboard → Supabase (agent_leaderboard)
   ↓
8. Frontend Polls API → Display Updated Charts
```

### Public Competition Flow

```
1. User Visits /competition (no auth)
   ↓
2. Frontend Calls Public API Endpoints
   ├─ GET /competition/leaderboard
   ├─ GET /competition/performance?days=30
   ├─ GET /competition/competitors
   └─ GET /competition/portfolio/{id}
   ↓
3. Backend Queries Supabase (RLS: public read)
   ↓
4. Data Returned as JSON
   ↓
5. Frontend Renders:
   ├─ Performance Chart (Recharts)
   ├─ Leaderboard (Real-time)
   ├─ Agent Cards (Expandable)
   └─ Reasoning Panel (Explainable AI)
```

---

## Multi-Agent System

### Agent Hierarchy

```
┌────────────────────────────────────────────┐
│          AUTONOMOUS COORDINATOR             │
│  (Orchestrates all agents for a trade)     │
└────────────┬───────────────────────────────┘
             │
    ┌────────┴────────┐
    │ COMMUNICATION HUB│
    │ (Message Broker) │
    └────────┬─────────┘
             │
   ┌─────────┼─────────┬─────────┬──────────┐
   │         │         │         │          │
┌──▼──┐  ┌──▼──┐  ┌──▼──┐  ┌───▼───┐  ┌──▼──┐
│Market│  │Risk │  │Port-│  │Execution│ │Coord│
│Analys│  │Mgr  │  │folio│  │ Agent  │ │inator│
│t    │  │     │  │Mgr  │  │        │ │     │
└─────┘  └─────┘  └─────┘  └────────┘ └─────┘
```

### Agent Responsibilities

| Agent | Input | Output | AI Model |
|-------|-------|--------|----------|
| **Market Analyst** | Stock symbols, historical data | Market insights, trends, sentiment | Gemini |
| **Risk Manager** | Portfolio state, market insights | Risk assessment, position limits | Gemini |
| **Portfolio Manager** | Portfolio, risk assessment | Allocation recommendations | Gemini |
| **Execution Agent** | Recommendations, risk limits | Final trade decisions | Gemini |
| **Coordinator** | All agent outputs | Orchestration, conflict resolution | Gemini |

### Agent Communication

All agents communicate through the **Communication Hub**:

```python
# Example message
{
  "from": "market_analyst",
  "to": "risk_manager",
  "message_type": "market_analysis",
  "content": {
    "symbol": "AAPL",
    "trend": "bullish",
    "confidence": 0.85,
    "reasoning": "Strong Q4 earnings..."
  },
  "timestamp": "2026-01-27T10:00:00Z"
}
```

---

## Database Architecture

### Supabase (PostgreSQL) - "FACTS"

**Purpose:** Transactional data, user accounts, trading records

**Key Tables:**

1. **User & Auth:**
   - `profiles` - User profiles (synced with Clerk)
   - `accounts` - Trading accounts (paper/live)
   - `trader_settings` - Risk parameters

2. **Trading:**
   - `orders` - All orders (pending, filled, cancelled)
   - `positions` - Current holdings
   - `equity_snapshots` - Daily portfolio values
   - `audit_log` - Complete audit trail

3. **Competition:**
   - `agent_competitors` - 4 competing AI agents
   - `agent_daily_performance` - Time-series equity data
   - `agent_positions` - Agent holdings
   - `agent_trades` - Agent trade history
   - `agent_reasoning` - Decision explanations
   - `agent_leaderboard` - Daily rankings

**Security:** Row-Level Security (RLS) policies on all tables

### MongoDB - "THOUGHTS"

**Purpose:** Unstructured AI reasoning, market data cache

**Key Collections:**

1. **agent_traces** - Complete PPAR loop traces
2. **market_data_cache** - Cached Yahoo Finance data (15min TTL)
3. **agent_runs** - Autonomous pilot execution logs
4. **agent_communication** - Inter-agent message logs

**Indexes:**
- `agent_traces`: `run_id`, `timestamp`
- `market_data_cache`: `symbol`, `expires_at`

---

## Security Model

### Authentication Flow

```
1. User signs in via Clerk
   ↓
2. Clerk issues JWT token
   ↓
3. Frontend includes token in requests
   ↓
4. Backend verifies token (Clerk SDK)
   ↓
5. Extracts user_id from token
   ↓
6. Supabase RLS enforces data isolation
```

### Authorization Layers

| Layer | Mechanism | Purpose |
|-------|-----------|---------|
| **Frontend** | Clerk session | UI-level access control |
| **Backend** | JWT verification | API endpoint protection |
| **Database** | RLS policies | Row-level data isolation |

### RLS Policy Example

```sql
-- Users can only see their own orders
CREATE POLICY "Users can view own orders"
  ON orders FOR SELECT
  USING (auth.uid() = user_id);

-- Competition data is public (read-only)
CREATE POLICY "Public read agent_competitors"
  ON agent_competitors FOR SELECT
  USING (true);
```

---

## Deployment Architecture

### Production Environment

```
┌─────────────────────────────────────────────────────┐
│                  INTERNET                           │
└────────────┬────────────────────────────────────────┘
             │
    ┌────────┴────────┐
    │  Vercel CDN     │  (Frontend - Global)
    │  Edge Network   │
    └────────┬────────┘
             │ HTTPS
    ┌────────▼────────┐
    │   Next.js App   │
    │  (Serverless)   │
    └────────┬────────┘
             │ REST API (HTTPS)
    ┌────────▼────────┐
    │  Render / AWS   │  (Backend - US East)
    │  FastAPI        │
    │  + Scheduler    │
    └────────┬────────┘
             │ Connection Pools
    ┌────────┴───────┬────────────┐
    │                │            │
┌───▼───┐      ┌────▼───┐   ┌───▼────┐
│Supabase│      │MongoDB │   │External│
│(US East│      │Atlas   │   │APIs    │
│)       │      │(Global)│   │(Yahoo) │
└────────┘      └────────┘   └────────┘
```

### Scaling Strategy

**Frontend (Vercel):**
- Edge functions for low latency
- Static generation for public pages
- ISR for competition data (30s revalidation)

**Backend (Render/AWS):**
- Horizontal scaling with load balancer
- Stateless API servers
- Background workers for scheduler

**Database:**
- Supabase: Auto-scaling, read replicas
- MongoDB: Sharding for AI traces (future)

---

## Technology Choices

### Why These Technologies?

| Technology | Reason |
|------------|--------|
| **FastAPI** | High performance, auto-docs, async support |
| **Next.js** | SSR, ISR, excellent DX, Vercel integration |
| **Supabase** | PostgreSQL + RLS + real-time + auth (all-in-one) |
| **MongoDB** | Flexible schema for AI traces |
| **Google Gemini** | State-of-the-art LLM, multimodal, fast |
| **Clerk** | Best-in-class auth, JWT integration |
| **TypeScript** | Type safety, better DX |
| **Tailwind** | Rapid UI development, consistent design |

---

## Performance Targets

| Metric | Target | Current |
|--------|--------|---------|
| API Latency (p95) | <100ms | ~50ms |
| Frontend Load (FCP) | <2s | ~1.5s |
| Database Query | <50ms | ~20ms |
| AI Agent Decision | <5s | ~3s |
| Daily Competition | <2min | ~60s |

---

## Monitoring & Observability

**Backend:**
- Structured logging (Loguru)
- Error tracking (Sentry - planned)
- APM (New Relic - planned)

**Frontend:**
- Web Vitals (Vercel Analytics)
- Error boundaries
- User session replay (LogRocket - planned)

**Database:**
- Supabase dashboard (query performance)
- MongoDB Atlas charts (trace analysis)

---

## Future Architecture Enhancements

1. **Real-time Updates** - WebSocket support for live data
2. **Caching Layer** - Redis for high-frequency queries
3. **Event Sourcing** - CQRS pattern for audit trail
4. **GraphQL API** - Alternative to REST for flexible queries
5. **Kubernetes** - Container orchestration for backend
6. **CDN** - CloudFront for static assets
7. **Multi-Region** - Deploy backend in multiple regions

---

**[Back to Main README](../README.md)**
