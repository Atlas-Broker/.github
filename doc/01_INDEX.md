# 📚 Atlas Organization Documentation

**Central knowledge hub for the entire Atlas-Broker project**

---

## 🎯 About This Folder

The `.github/doc` directory contains **organization-level documentation** that spans across all repositories. This is the single source of truth for:

- System-wide architecture
- Complete setup guides
- Cross-repository workflows
- Integration planning

---

## 📖 Documentation Index

### **01. [INDEX.md](./01_INDEX.md)** 📍
Navigation hub - you are here!

### **02. [SETUP_GUIDE.md](./02_SETUP_GUIDE.md)** ⚙️
Complete setup for all 5 repositories:
- Prerequisites and accounts
- Database setup (Supabase + MongoDB)
- Backend setup (Python + FastAPI)
- Frontend setup (Next.js + React)
- OpenClaw setup (future)
- Verification checklist

### **03. [ARCHITECTURE.md](./03_ARCHITECTURE.md)** 🏗️
System architecture deep dive:
- 5-repository structure
- 3-tier architecture diagrams
- Data flow (user, autonomous, public)
- Multi-agent system hierarchy
- Database architecture (Facts vs Thoughts)
- Security model with RLS
- Deployment architecture
- Technology choices

### **04. [AI_AGENT_COMPETITION.md](./04_AI_AGENT_COMPETITION.md)** 🏆
AI Trading Competition:
- 4 Gemini models competing
- Competition rules and mechanics
- Performance metrics
- Public features (charts, leaderboard, portfolio)
- Explainable AI transparency
- Daily trading cycle
- Public API endpoints

### **05. [OPENCLAW_INTEGRATION.md](./05_OPENCLAW_INTEGRATION.md)** 💬
Chat bot integration planning:
- Telegram bot features
- Multi-platform support (Discord, Slack)
- Trading commands via chat
- AI agent interaction
- Implementation roadmap

---

## 🗂️ Repository-Specific Documentation

Each repository has its own `/doc` folder with focused documentation:

### 📊 [atlas-database](https://github.com/your-org/atlas-database/tree/main/doc)
**4 documents** - Database schemas and migrations
- 01_INDEX.md
- 02_SETUP.md - Migration deployment
- 03_SCHEMA_REFERENCE.md - Complete schema
- 04_AGENT_COMPETITION.md - Competition schema

### ⚙️ [atlas-backend](https://github.com/your-org/atlas-backend/tree/main/doc)
**9 documents** - API and multi-agent system
- 01_INDEX.md
- 02_SETUP.md - Backend setup
- 03_STRUCTURE.md - File organization
- 04_MONGODB.md - AI traces
- 05_SUPABASE.md - Database layer
- 06_MULTI_AGENT_SYSTEM.md - Agent architecture
- 07_GETTING_STARTED.md - Quick start
- 08_AGENT_COMPETITION.md - Competition coordinator
- 09_TROUBLESHOOTING.md - Common issues

### 🎨 [atlas-frontend](https://github.com/your-org/atlas-frontend/tree/main/doc)
**4 documents** - UI components and design
- 01_INDEX.md
- 02_SETUP.md - Frontend setup
- 03_DESIGN_SYSTEM.md - UI/UX guide
- 04_AGENT_COMPETITION.md - Competition components

### 💬 [atlas-openclaw](https://github.com/your-org/atlas-openclaw/tree/main/doc)
**Coming in Phase 2** - Chat bot documentation

---

## 🎯 Documentation by Purpose

### **For New Users** (Start Here!)
1. [Organization README](../profile/README.md) - Project overview
2. [02_SETUP_GUIDE.md](./02_SETUP_GUIDE.md) - Complete setup (all repos)
3. [03_ARCHITECTURE.md](./03_ARCHITECTURE.md) - Understand the system

### **For Understanding Competition**
1. [04_AI_AGENT_COMPETITION.md](./04_AI_AGENT_COMPETITION.md) - Competition details
2. [atlas-backend → 08_AGENT_COMPETITION.md](../../atlas-backend/doc/08_AGENT_COMPETITION.md) - Backend implementation
3. [atlas-frontend → 04_AGENT_COMPETITION.md](../../atlas-frontend/doc/04_AGENT_COMPETITION.md) - Frontend components
4. [atlas-database → 04_AGENT_COMPETITION.md](../../atlas-database/doc/04_AGENT_COMPETITION.md) - Database schema

### **For Development**
1. Component-specific → Check respective repo `/doc` folder
2. API reference → http://localhost:8000/docs (FastAPI auto-docs)
3. Database schema → [atlas-database/doc/03_SCHEMA_REFERENCE.md](../../atlas-database/doc/03_SCHEMA_REFERENCE.md)

---

## 📐 Documentation Standards

### Hierarchy

**Organization-Level (.github/doc):**
- ✅ System-wide architecture
- ✅ Multi-repo setup guides
- ✅ Cross-component workflows
- ✅ Integration planning

**Repository-Level ({repo}/doc):**
- ✅ Component-specific implementation
- ✅ API/schema/component details
- ✅ Local setup instructions
- ✅ Feature documentation

### Structure (Consistent Across All Repos)

```
{repo}/doc/
├── 01_INDEX.md              # Navigation hub
├── 02_SETUP.md              # Setup instructions
├── 03_[CORE_FEATURE].md     # Main features
├── 04_[FEATURE].md          # Additional features
└── XX_TROUBLESHOOTING.md    # Last file (optional)
```

### Guidelines

- **Living Knowledge Base** - Update existing files, don't create logs
- **Sequential Numbering** - 01, 02, 03... (no gaps)
- **Clear Naming** - Descriptive, not generic
- **Cross-links** - Link between related docs
- **Keep Updated** - Docs reflect current code state

---

## 🔍 Finding Information

### **I want to...**

| Goal | Document |
|------|----------|
| **Get project overview** | [Organization README](../profile/README.md) |
| **Set up everything** | [02_SETUP_GUIDE.md](./02_SETUP_GUIDE.md) |
| **Understand architecture** | [03_ARCHITECTURE.md](./03_ARCHITECTURE.md) |
| **Learn about competition** | [04_AI_AGENT_COMPETITION.md](./04_AI_AGENT_COMPETITION.md) |
| **Plan chat integration** | [05_OPENCLAW_INTEGRATION.md](./05_OPENCLAW_INTEGRATION.md) |
| **Setup database** | [atlas-database → 02_SETUP.md](../../atlas-database/doc/02_SETUP.md) |
| **Setup backend** | [atlas-backend → 02_SETUP.md](../../atlas-backend/doc/02_SETUP.md) |
| **Setup frontend** | [atlas-frontend → 02_SETUP.md](../../atlas-frontend/doc/02_SETUP.md) |
| **View schema** | [atlas-database → 03_SCHEMA_REFERENCE.md](../../atlas-database/doc/03_SCHEMA_REFERENCE.md) |
| **Multi-agent system** | [atlas-backend → 06_MULTI_AGENT_SYSTEM.md](../../atlas-backend/doc/06_MULTI_AGENT_SYSTEM.md) |

---

## 📊 Documentation Statistics

| Repository | Total Docs | Focus |
|------------|------------|-------|
| .github | 5 | Organization-level, architecture, setup |
| atlas-database | 4 | Schema, migrations, competition DB |
| atlas-backend | 9 | API, multi-agent, competition backend |
| atlas-frontend | 4 | Components, UI, competition page |
| **Total** | **22** | Comprehensive coverage |

---

## 🔄 Keeping Docs Updated

Documentation should be updated when:
- ✅ Architecture changes
- ✅ New features are added
- ✅ Deployment process changes
- ✅ Breaking changes occur
- ✅ Security updates are made

**Last Organization Docs Update:** January 27, 2026

---

## 🤝 Contributing to Docs

### Before Creating New Docs
1. Check if information fits in existing docs
2. Update existing files when possible
3. Only create new file if truly necessary

### When Creating New Docs
1. Place in appropriate location (org-level vs repo-level)
2. Follow sequential numbering
3. Add entry to INDEX.md
4. Cross-link with related docs

---

## 📞 Getting Help

### Documentation Issues
- Missing information? Open an issue
- Found errors? Submit a PR
- Unclear sections? Ask in discussions

### Technical Support
- Backend issues → [atlas-backend/doc/09_TROUBLESHOOTING.md](../../atlas-backend/doc/09_TROUBLESHOOTING.md)
- Database issues → [atlas-database/doc/](../../atlas-database/doc/)
- Frontend issues → [atlas-frontend/doc/](../../atlas-frontend/doc/)
- System-wide → This folder

---

## 🎉 Welcome to Atlas!

You're viewing the organization documentation hub. Start with:

1. **[Organization README](../profile/README.md)** - Project overview
2. **[02_SETUP_GUIDE.md](./02_SETUP_GUIDE.md)** - Get everything running
3. **[04_AI_AGENT_COMPETITION.md](./04_AI_AGENT_COMPETITION.md)** - See flagship feature

**Happy trading! 🚀**
