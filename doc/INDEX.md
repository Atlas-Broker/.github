# 📚 Atlas Organization Documentation

**Central documentation hub for the Atlas-Broker project**

---

## 🎯 About This Folder

The `.github` repository contains **organization-level documentation** that spans across all three Atlas repositories (database, backend, frontend). This is the single source of truth for:

- System architecture
- Setup guides
- Competition details
- Cross-repository workflows

---

## 📖 Documentation Index

### 🚀 Getting Started

1. **[README.md](../README.md)** - Main project overview
2. **[SETUP_GUIDE.md](./SETUP_GUIDE.md)** - Complete setup instructions
3. **[QUICK_START_COMPETITION.md](./QUICK_START_COMPETITION.md)** - 5-minute competition guide

### 🏗️ Architecture & Design

4. **[ARCHITECTURE.md](./ARCHITECTURE.md)** - System architecture deep dive
   - 3-tier architecture
   - Data flow diagrams
   - Multi-agent system
   - Security model
   - Technology choices

### 🏆 AI Agent Competition

5. **[AI_AGENT_COMPETITION.md](./AI_AGENT_COMPETITION.md)** - Competition details
   - 4 Gemini models competing
   - Rules and metrics
   - Public features
   - Explainable AI
   - API endpoints

### 💬 Chat Integration

6. **[OPENCLAW_INTEGRATION.md](./OPENCLAW_INTEGRATION.md)** - Chat bot planning
   - Telegram bot features
   - Multi-platform support
   - Trading commands
   - AI agent chat
   - Implementation roadmap

---

## 🗂️ Repository-Specific Documentation

Each repository has its own `/doc` folder with detailed documentation:

### 📊 [atlas-database](https://github.com/your-org/atlas-database/tree/main/doc)
- Database schema documentation
- Migration guides
- SQL reference
- MongoDB collections

### ⚙️ [atlas-backend](https://github.com/your-org/atlas-backend/tree/main/doc)
- API documentation
- Multi-agent system guide
- Configuration reference
- Deployment instructions

### 🎨 [atlas-frontend](https://github.com/your-org/atlas-frontend/tree/main/doc)
- Component documentation
- UI/UX guidelines
- Environment setup
- Testing guide

---

## 🎯 Quick Navigation

### I want to...

| Goal | Document |
|------|----------|
| **Get project overview** | [Main README](../README.md) |
| **Set up from scratch** | [Setup Guide](./SETUP_GUIDE.md) |
| **Understand architecture** | [Architecture](./ARCHITECTURE.md) |
| **Learn about AI competition** | [AI Agent Competition](./AI_AGENT_COMPETITION.md) |
| **Quick test competition** | [Quick Start](./QUICK_START_COMPETITION.md) |
| **Plan chat integration** | [OpenClaw Integration](./OPENCLAW_INTEGRATION.md) |
| **Deploy to production** | [Setup Guide § Production](./SETUP_GUIDE.md#-next-steps) |

---

## 📁 Folder Structure

```
.github/
├── README.md                       # Main organization README
└── doc/
    ├── INDEX.md                    # This file
    ├── ARCHITECTURE.md             # System architecture
    ├── SETUP_GUIDE.md              # Complete setup guide
    ├── AI_AGENT_COMPETITION.md     # Competition details
    └── QUICK_START_COMPETITION.md  # Quick competition setup
```

---

## 🤝 Documentation Guidelines

### When to Add Docs Here (.github/doc)

Add documentation to this folder when it:
- ✅ Spans multiple repositories
- ✅ Describes system-wide architecture
- ✅ Explains cross-component workflows
- ✅ Provides organization-level guides

### When to Add Docs to Repository-Specific /doc

Add documentation to repo-specific folders when it:
- ✅ Is specific to that component only
- ✅ Contains implementation details
- ✅ Describes API endpoints or functions
- ✅ Covers component-specific setup

### Documentation Standards

- Use Markdown (`.md`) files
- Include table of contents for long docs
- Add diagrams where helpful (ASCII art or images)
- Keep docs up-to-date with code changes
- Use consistent formatting and emoji icons
- Link between related documents

---

## 🔄 Keeping Docs Updated

Documentation should be updated when:
- Architecture changes
- New features are added
- Deployment process changes
- Breaking changes occur
- Security updates are made

**Last Organization Docs Update:** January 27, 2026

---

## 📞 Getting Help

### Documentation Issues
- Missing information? Open an issue
- Found errors? Submit a PR
- Unclear sections? Ask in discussions

### Technical Support
- Backend issues → Check `atlas-backend/doc/`
- Frontend issues → Check `atlas-frontend/doc/`
- Database issues → Check `atlas-database/doc/`
- System-wide → Check this folder

---

## 🎉 Welcome to Atlas!

You're viewing the organization-level documentation hub. Start with the [Main README](../README.md) or [Setup Guide](./SETUP_GUIDE.md) to get started.

**Happy trading! 🚀**
