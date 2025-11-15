# 🤖 AGENTS.md - AI Agent Activity Log

## 📋 Overview

This document tracks AI-assisted development activities, changes, and improvements made to the n8n_automatizaciones repository. It provides transparency about what agents have worked on and helps maintain continuity across sessions.

---

## 📅 Activity Timeline

### 2025-11-15 - Initial Repository Setup

**Agent:** Continue CLI  
**Session:** Repository Analysis and AGENTS.md Creation  
**Commit:** `abaef5a` - First commit

#### 🎯 Key Changes

**Repository Structure Initialized:**
- Created comprehensive n8n automation project structure under `follow-n8n/`
- Established workflow organization (inbound, outbound, internal, testing)
- Set up documentation framework and credential management guidelines

**Workflows Deployed:**
1. **WF-B41-01-Ofertas-Reservas-Contraofertas.json** (57KB)
   - Handles offer, reservation, and counteroffer processes
   - Core business logic workflow for Licitación Express

2. **WF-B41-02-Consultas-Estado.json** (9.7KB)
   - Status query management workflow
   - Provides real-time status updates

3. **WF-B41-03-Cierre-Operador.json** (18.9KB)
   - Operator closure workflow
   - Manages final closure operations

**Documentation Created:**
- `follow-n8n/README.md`: Complete project documentation including:
  - Project objectives and architecture
  - Collaboration guidelines and Git workflow
  - Naming conventions and security standards
  - Team communication protocols
  
- `follow-n8n/credenciales/Licitacion Express/licitacion-express-ia.md`:
  - Detailed credential requirements for workflows
  - Environment variable configuration
  - API integration guidelines (Follow API, Gemini AI, WhatsApp)
  - Database and Redis connection specs

**Infrastructure Details:**
- API Base: `https://api-staging.follow.com`
- Database: PostgreSQL (follow_db)
- Cache: Redis
- AI Integration: Google Gemini 2.5 (Flash & Pro models)
- Messaging: WhatsApp integration via WLH API

**Key Features Documented:**
- Context Builder for dynamic data enrichment
- Commercial derivation system with fallback
- Session management (TTL: 1800s)
- Error logging to `/logs/errors`
- Staging environment ready

#### 📁 Repository Structure

```
n8n_automatizaciones/
├── follow-n8n/
│   ├── workflows/
│   │   ├── inbound/
│   │   │   └── Licitación Express/
│   │   │       ├── WF-B41-01-Ofertas-Reservas-Contraofertas.json
│   │   │       ├── WF-B41-02-Consultas-Estado.json
│   │   │       └── WF-B41-03-Cierre-Operador.json
│   │   ├── outbound/
│   │   ├── internal/
│   │   └── testing/
│   ├── docs/
│   │   └── casos-de-uso/
│   ├── credenciales/
│   │   └── Licitacion Express/
│   │       └── licitacion-express-ia.md
│   ├── endpoints_follow_go.xlsx
│   ├── B.4.1 Proceso de N8N... .docx
│   └── README.md
└── README.md
```

#### 🔐 Security Standards Established

- ✅ No credentials in repository
- ✅ Environment variable usage documented
- ✅ Bearer token authentication configured
- ✅ Credential reference documentation only
- ✅ .gitignore properly configured

#### 🎓 Best Practices Implemented

1. **Version Control**
   - Feature branch workflow required
   - Pull request review process
   - No direct commits to main

2. **Documentation First**
   - Every workflow must be documented
   - API dependencies clearly specified
   - Credential requirements enumerated

3. **Collaboration**
   - Clear naming conventions
   - Spanish language standards for nodes
   - Team communication channels defined

---

## 🔄 Workflow Categories

### Inbound Workflows
Processes that receive external data (webhooks, forms, APIs)
- Licitación Express automation suite

### Outbound Workflows  
Processes that send data externally (emails, notifications, integrations)
- *To be populated*

### Internal Workflows
Internal business logic and data synchronization
- *To be populated*

### Testing Workflows
Experimental and development workflows
- *To be populated*

---

## 📊 Statistics

- **Total Commits:** 1
- **Workflows Deployed:** 3
- **Documentation Files:** 4
- **Contributors:** gabriel benitez

---

## 🎯 Current Focus Areas

1. **Licitación Express Integration**
   - Automated offer/reservation handling
   - AI-powered response generation (Gemini)
   - Commercial derivation system

2. **Infrastructure**
   - Staging environment (`api-staging.follow.com`)
   - PostgreSQL logging and tracking
   - Redis session management

3. **Documentation**
   - Comprehensive setup guides
   - Credential management framework
   - Team collaboration protocols

---

## 🚀 Next Steps

Based on the current repository state, recommended next actions:

- [ ] Deploy workflows to production environment
- [ ] Create internal workflow documentation in `docs/casos-de-uso/`
- [ ] Develop outbound notification workflows
- [ ] Implement monitoring and alerting workflows
- [ ] Create testing suite for workflow validation

---

## 📝 Notes for AI Agents

When working on this repository:

1. **Always check** `follow-n8n/README.md` for project standards
2. **Document** credential requirements in `credenciales/` directory
3. **Follow** naming conventions: `verb_noun_context.json`
4. **Use Spanish** for node names within workflows
5. **Never commit** actual credentials or API keys
6. **Create feature branches** for new work
7. **Update this file** when making significant changes

---

## 🤝 Contributors

- **gabriel benitez** (gabibenitezzz003@gmail.com) - Initial setup and workflow deployment

---

**Last Updated:** 2025-11-15  
**Repository:** n8n_automatizaciones  
**Maintainer:** Follow Digital Transformation Team

---

*This file is automatically maintained by AI agents working on the repository. For questions, contact the development team.*
