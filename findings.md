# Findings — AI Intelligence Dashboard

## Research & Discoveries

### Project Context
- **Created**: 2026-02-06
- **Project Type**: Production-grade SaaS intelligence dashboard
- **Complexity Level**: High (requires scraping, automation, persistence, premium UI)

---

## Discovery Questions ✅ ANSWERED

### 1. North Star — What is the singular desired outcome?
**Status**: ✅ CONFIRMED

**User's Vision**:
- Build a modern, visually stunning, highly interactive intelligence dashboard
- Aggregates and presents latest AI-related content from trusted sources
- Operates as a **premium intelligence terminal** (not a generic dashboard)
- System operates quietly in background, continuously keeping dashboard fresh
- Users should feel like they're opening a professional-grade SaaS platform
- **Production-grade system** — not a prototype

**Success Definition**:
- Dashboard automatically updates itself
- Saved articles persist across sessions
- UI feels premium, fast, elegant, and addictive
- Architecture supports future expansion
- System operates reliably without supervision

---

### 2. Integrations — Which external services are required?
**Status**: ✅ CONFIRMED

**Confirmed Integrations**:
- **Supabase**: Database and persistence layer (connection to be implemented later, but must be architected now)
- **Scraping Targets**:
  - **Ben's Bytes** (newsletter) — START HERE as primary example
  - **The AI Rundown** (newsletter)
  - **Reddit** (AI-related subreddits)

**Scraping Strategy**:
- Build web scrapers (user explicitly said "go online and build a scraper")
- Start with newsletter ingestion as primary example
- Design system so additional sources can be plugged in later without refactoring
- No RSS or email parsing initially — direct web scraping

**Credentials Status**:
- Supabase: To be set up (architecture first, connection later)
- Reddit: Will determine if API or scraping is needed
- No other API keys mentioned

---

### 3. Source of Truth — Where does the primary data live?
**Status**: ✅ CONFIRMED

**Primary Data Source**:
- Data must live inside the **application database** (Supabase)
- Initially exists within the website (scraped content)
- All fetched articles must be stored persistently

**Data Persistence Requirements**:
- Refreshing the dashboard does NOT erase data
- Saved articles remain permanently accessible
- Historical data can be queried later
- **Schema must be designed BEFORE building ingestion** (Data-First rule)

**Data Retention**:
- No specific retention policy mentioned
- Assume: Keep all data indefinitely (saved articles are permanent)
- Can optimize later with archival strategy

---

### 4. Delivery Payload — How and where should results be delivered?
**Status**: ✅ CONFIRMED

**Primary Delivery**:
- **Web dashboard** (primary and only interface for now)
- System automatically executes ingestion every **24 hours**

**Behavior Rules**:
- If new articles exist → display them immediately
- If no new articles exist → do nothing silently (no false alerts)
- No duplicate rendering

**User Capabilities**:
- Save/bookmark articles
- Revisit saved items after refresh
- View newly fetched content instantly
- Distinguish between new and archived articles

**NOT Required** (for now):
- Email notifications
- Mobile app
- Export functionality
- Sharing features

---

### 5. Behavioral Rules — How should the system act?
**Status**: ✅ CONFIRMED

**System Behavior**:
- **Reliability over speed** — "Reliability is more important than speed"
- **Graceful failure handling** — "If a source fails, log it — do not crash the system"
- **Silent operation** — No false alerts, no duplicate rendering
- **Modular architecture** — Prefer modular design for future integrations
- **Never assume data structure** — Define schemas before ingestion
- **Never build on ambiguity** — Ask questions when unclear

**UI/UX Personality**:
- **Premium SaaS intelligence platform** aesthetic
- Think: **Linear meets Notion** — optimized for intelligence consumption
- Gorgeous visual hierarchy
- Fluid interactions
- Modern typography (Inter font from brand guidelines)
- Soft shadows, clean spacing, smooth hover states
- Subtle animations
- Fast, elegant, addictive experience
- Avoid clutter

**Design Constraints** (from brand guidelines):
- Primary Color: `#BFF549` (bright lime green)
- Background: `#000000` (black)
- Text Primary: `#000000` (black on light backgrounds)
- Link Color: `#99A1AF` (gray)
- Font: Inter (body and headings)
- Typography: h1: 96px, h2: 48px, body: 24px
- Spacing Base Unit: 8px
- Border Radius: 0px (sharp edges)

**Automation Requirements**:
- Ingestion workflow must be schedulable and safe
- Include: retry logic, logging, failure visibility, duplicate protection
- System should become smarter over time

---

## Technical Constraints

### Known Constraints
- Must use Supabase for persistence
- Must run automated ingestion every 24 hours
- Must handle source failures gracefully
- Must support article bookmarking

### Unknown Constraints
- Rate limiting on source websites
- Newsletter access methods
- Reddit API limitations
- Hosting environment

---

## Integration Requirements

### Confirmed
- Supabase (database)
- Web scraping capability
- Scheduling/automation (cron or similar)

### To Be Determined
- Newsletter access method (RSS, email forwarding, web scraping)
- Reddit API vs scraping
- Deployment platform
- Monitoring/logging service

---

## Risks & Mitigation

### Risk 1: Scraping Reliability
**Risk**: Websites change structure, breaking scrapers
**Mitigation**: Modular scraper design, error logging, graceful degradation

### Risk 2: Rate Limiting
**Risk**: Sources may block or rate-limit requests
**Mitigation**: Respectful scraping intervals, user-agent rotation, API usage where available

### Risk 3: Data Quality
**Risk**: Duplicate or irrelevant content
**Mitigation**: Robust deduplication logic, content validation

### Risk 4: Automation Failures
**Risk**: Scheduled jobs may fail silently
**Mitigation**: Health checks, logging, alerting system

---

## Next Steps
1. Get answers to all 5 discovery questions
2. Define complete data schema in genini.md
3. Map system architecture in task_plan.md
4. Begin Phase 2 (Link)

---

## Notes
- This is a flagship portfolio project — quality over speed
- System must be scalable for future source additions
- UI/UX is critical differentiator
