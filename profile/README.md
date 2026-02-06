# 🚀 Atlas - AI-Powered Trading Platform

<div align="center">

[![Status](https://img.shields.io/badge/Status-Active%20Development-green.svg)](https://github.com/Atlas-Broker)
[![Database](https://img.shields.io/badge/Database-PostgreSQL%20%2B%20MongoDB-blue.svg)](https://supabase.com)
[![AI](https://img.shields.io/badge/AI-Google%20Gemini-orange.svg)](https://ai.google.dev)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)]()

**Autonomous swing trading platform powered by multi-agent AI systems**

[Features](#-features) • [Architecture](#-architecture) • [Quick Start](#-quick-start) • [Documentation](#-documentation) • [Roadmap](#-roadmap)

</div>

---

## 🎯 Overview

**Atlas** is an AI-powered swing trading platform that combines cutting-edge artificial intelligence with robust trading infrastructure. Built on a **multi-agent architecture**, Atlas enables autonomous market analysis, risk management, and trade execution with full transparency and explainability.

### 🏆 AI Agent Competition

Our flagship feature: **4 Google Gemini models compete in live autonomous trading**, each starting with $30,000, trading daily, and displaying real-time performance on a public leaderboard. Watch AI agents battle it out with full explainable AI transparency!

**[View Competition Details →](../doc/04_AI_AGENT_COMPETITION.md)**

---

## ✨ Features

### 🤖 Multi-Agent AI System
- **Market Analyst Agent** - Technical analysis and market sentiment
- **Risk Manager Agent** - Portfolio risk assessment and position sizing
- **Portfolio Manager Agent** - Asset allocation and rebalancing
- **Execution Agent** - Trade execution and order management
- **Communication Hub** - Transparent inter-agent coordination

### 🏆 AI Trading Competition
- 4 Gemini models competing autonomously (3 Flash, 3 Pro, 2.5 Flash, 2.5 Pro)
- $30,000 starting capital per agent
- Daily automated trading (Mon-Fri at 10am EST)
- Public landing page with real-time leaderboard
- Performance charts and portfolio transparency
- Explainable AI reasoning for every decision

### 💼 Trading Capabilities
- **Paper Trading** - Risk-free testing and learning (Phase 1)
- **Live Trading** - Real money execution with MooMoo (Phase 2)
- **Flexible Autonomy** - Observer, Copilot, Guarded Auto, Full Auto modes
- **Risk Management** - Configurable stop losses, position limits, drawdown controls

### 💬 Chat & Messaging Integration
- **Telegram Bot** - Trade commands via Telegram
- **Multi-platform support** - Discord, Slack (planned)
- **AI agent access** - Chat with your trading agent
- **Real-time alerts** - Trade notifications and market updates
- **Portfolio commands** - Check positions via chat

### 📊 Platform Features
- Real-time market data via Yahoo Finance
- Multi-user support with role-based access (Trader, Admin, Superadmin)
- Complete audit trail and trade history
- Agent reasoning traces stored in MongoDB
- Responsive web interface with dark mode

---

## 🏗️ Architecture

Atlas is built on a **microservices architecture** with separate repositories for each layer:

```
Atlas-Broker (Organization)
│
├── 📊 atlas-database/          # Database schemas & migrations
│   ├── PostgreSQL (Supabase)   # Transactional "facts" (orders, positions)
│   └── MongoDB                  # AI "thoughts" (reasoning, traces)
│
├── ⚙️ atlas-backend/            # FastAPI Python backend
│   ├── Multi-agent AI system
│   ├── REST API endpoints
│   ├── Trading scheduler
│   └── Competition coordinator
│
├── 🎨 atlas-frontend/           # Next.js 14+ React frontend
│   ├── User dashboard
│   ├── Admin panels
│   └── Public competition page
│
└── 💬 atlas-openclaw/           # Chat & Telegram integration
    ├── OpenClaw framework
    ├── Telegram bot
    ├── Multi-platform chat
    └── AI agent access via messaging
```

### Tech Stack

**Backend:**
- Python 3.11+, FastAPI, SQLAlchemy
- Google Gemini (AI agents)
- APScheduler (automation)
- Yahoo Finance (market data)
- Docker (containerization)

**Frontend:**
- Next.js 14+ (App Router), TypeScript
- Tailwind CSS, shadcn/ui
- Clerk (authentication)
- Recharts (data visualization)

**Database:**
- Supabase (PostgreSQL) - Structured data with RLS
- MongoDB Atlas - Unstructured AI traces

**Deployment:**
- Backend: AWS EC2 / Render
- Frontend: Vercel
- Database: Supabase + MongoDB Atlas (cloud)
- Chat Bot: OpenClaw + Telegram API

**[View Detailed Architecture →](../doc/03_ARCHITECTURE.md)**

---

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- Node.js 18+
- Supabase account
- MongoDB Atlas account
- Google AI API key (Gemini)
- Clerk account (authentication)

### 1. Clone All Repositories

```bash
# Create workspace
mkdir Atlas-Broker && cd Atlas-Broker

# Clone repos
git clone https://github.com/your-org/atlas-database.git
git clone https://github.com/your-org/atlas-backend.git
git clone https://github.com/your-org/atlas-frontend.git
git clone https://github.com/your-org/atlas-openclaw.git
```

### 2. Setup Database

```bash
cd atlas-database

# Deploy migrations to Supabase
psql -h your-host -U postgres -d postgres -f migrations/supabase/001_unified_schema.sql
psql -h your-host -U postgres -d postgres -f migrations/supabase/002_agent_competition.sql

# MongoDB collections are auto-created
```

### 3. Setup Backend

```bash
cd ../atlas-backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your credentials

# Start server
uvicorn app.main:app --reload
```

### 4. Setup Frontend

```bash
cd ../atlas-frontend

# Install dependencies
npm install

# Configure environment
cp env.template .env.local
# Edit .env.local with your credentials

# Start dev server
npm run dev
```

### 5. Seed Competition Data

```bash
# Trigger first competition run
curl -X POST http://localhost:8000/api/v1/jobs/run-competition-dev
```

### 6. Access Application

- **Frontend:** http://localhost:3000
- **Competition:** http://localhost:3000/competition
- **Backend API:** http://localhost:8000/docs
- **Dashboard:** http://localhost:3000/dashboard (after sign-up)

**[Complete Setup Guide →](../doc/02_SETUP_GUIDE.md)**

---

## 📚 Documentation

### Getting Started
- [Quick Start Guide](../doc/02_SETUP_GUIDE.md)
- [System Architecture](../doc/03_ARCHITECTURE.md)
- [AI Agent Competition](../doc/04_AI_AGENT_COMPETITION.md)

### Repository-Specific Docs
- [Database Documentation](https://github.com/your-org/atlas-database/tree/main/doc)
- [Backend Documentation](https://github.com/your-org/atlas-backend/tree/main/doc)
- [Frontend Documentation](https://github.com/your-org/atlas-frontend/tree/main/doc)
- [OpenClaw Chat Bot](https://github.com/your-org/atlas-openclaw/tree/main/doc)

### Component Guides
- [Multi-Agent System](https://github.com/your-org/atlas-backend/blob/main/doc/06_MULTI_AGENT_SYSTEM.md)
- [Database Schema](https://github.com/your-org/atlas-database/blob/main/doc/03_SCHEMA_REFERENCE.md)
- [API Reference](http://localhost:8000/docs) (FastAPI auto-generated)

---

## 🗺️ Roadmap

### ✅ Phase 1: Foundation (Completed)
- [x] Multi-agent AI system
- [x] Paper trading infrastructure
- [x] User authentication and authorization
- [x] Unified database schema
- [x] AI agent competition system
- [x] Public landing page with charts
- [x] Explainable AI reasoning

### 🚧 Phase 2: Live Trading (In Progress)
- [ ] MooMoo broker integration
- [ ] Real money account management
- [ ] Advanced risk controls
- [ ] Live market data feeds
- [ ] Production deployment (AWS + Vercel)
- [ ] Telegram bot integration (OpenClaw)

### 🔮 Phase 3: Advanced Features (Planned)
- [ ] Multi-broker support
- [ ] Options trading
- [ ] Portfolio optimization algorithms
- [ ] Social trading features
- [ ] Mobile app (React Native)
- [ ] Real-time WebSocket updates
- [ ] Advanced analytics dashboard
- [ ] Multi-platform chat (Discord, Slack)
- [ ] Voice commands via chat

---

## 🏆 AI Agent Competition

The **AI Agent Trading Competition** is our flagship feature showcasing the power of autonomous AI trading:

### Competition Details
- **4 Competing Models:**
  - 🔵 Gemini 3 Flash (`gemini-3-flash-preview`)
  - 🟣 Gemini 3 Pro (`gemini-3-pro-preview`)
  - 🟢 Gemini 2.5 Flash (`gemini-2.5-flash`)
  - 🟠 Gemini 2.5 Pro (`gemini-2.5-pro`)

- **Rules:**
  - Each agent starts with $30,000 USD
  - Trades autonomously every market day (Mon-Fri)
  - Same multi-agent architecture, different AI models
  - No human intervention during trading

- **Public Features:**
  - Real-time performance charts
  - Daily leaderboard with rankings
  - Portfolio transparency (holdings visible)
  - Explainable AI reasoning for all decisions
  - Historical performance metrics

**[View Live Competition →](http://localhost:3000/competition)** (when deployed)

---

## 🔐 Security

- **Authentication:** Clerk with JWT tokens
- **Authorization:** Row-Level Security (RLS) in Supabase
- **API Security:** Role-based access control
- **Data Isolation:** User data segregated by user_id
- **Audit Trail:** Complete transaction logging
- **Secrets Management:** Environment variables, no hardcoded credentials

---

## 🤝 Contributing

This is a private project. For authorized contributors:

1. Fork the relevant repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Standards
- Python: Follow PEP 8, use type hints
- TypeScript: Strict mode, no `any` types
- Testing: Write tests for new features
- Documentation: Update docs with code changes
- Commits: Use conventional commits format

---

## 📊 Project Status

| Component | Status | Version | Deployment |
|-----------|--------|---------|------------|
| Database | ✅ Ready | 2.0 (Migration 002) | Supabase + MongoDB Atlas |
| Backend | ✅ Ready | 2.0 (Multi-Agent) | Localhost / Render |
| Frontend | ✅ Ready | 1.0 | Localhost / Vercel |
| Competition | ✅ Live | 1.0 | Public |
| OpenClaw Bot | 🚧 Planned | 0.1 | Coming Soon |

---

## 📈 Performance

- **Backend Latency:** <50ms average response time
- **Database:** 99.9% uptime (Supabase SLA)
- **Frontend:** <2s initial load (Vercel Edge)
- **AI Processing:** 2-5s per agent decision
- **Competition Cycle:** ~60s for all 4 agents to trade

---

## 📞 Support & Contact

- **Issues:** Open issues in respective repositories
- **Documentation:** Check `/doc` folders in each repo
- **API Status:** Check backend `/health` endpoint
- **Competition Status:** Check frontend `/competition` page

---

## 📄 License

Copyright © 2026 Atlas-Broker. All rights reserved.

This is proprietary software. Unauthorized copying, distribution, or use is prohibited.

---

## 🎉 Acknowledgments

- **Google Gemini** - Powering our multi-agent AI system
- **Supabase** - Robust PostgreSQL infrastructure
- **MongoDB Atlas** - Flexible AI trace storage
- **Clerk** - Seamless authentication
- **Vercel** - Frontend hosting and performance
- **FastAPI** - High-performance Python backend
- **OpenClaw** - Chat & messaging integration framework

---

<div align="center">

**Built with ❤️ by the Atlas Team**

[View Competition](http://localhost:3000/competition) • [Documentation](../doc) • [GitHub](https://github.com/Atlas-Broker)

</div>
