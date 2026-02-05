# GENINI.MD — Project Constitution
## AI Intelligence Dashboard

> **This is the single source of truth for the entire system.**
> All data schemas, behavioral rules, architectural invariants, and payload structures are defined here.

---

## 1. DATA SCHEMAS

### 1.1 Article Schema (Core Entity)

```json
{
  "id": "uuid",
  "title": "string (required, max 500 chars)",
  "url": "string (required, valid URL)",
  "source": "enum ['bens_bytes', 'ai_rundown', 'reddit', 'other']",
  "source_name": "string (display name of source)",
  "published_at": "timestamp (ISO 8601)",
  "fetched_at": "timestamp (ISO 8601, auto-generated)",
  "content_preview": "string (optional, max 1000 chars)",
  "full_content": "text (optional)",
  "author": "string (optional)",
  "tags": "array<string> (optional)",
  "is_saved": "boolean (default: false)",
  "is_read": "boolean (default: false)",
  "thumbnail_url": "string (optional, valid URL)",
  "metadata": "jsonb (flexible field for source-specific data)"
}
```

**Constraints**:
- `id` must be unique (primary key)
- `url` must be unique per source (prevent duplicates)
- `published_at` defaults to `fetched_at` if unavailable
- `source` must be from predefined enum

---

### 1.2 User Saved Articles Schema

```json
{
  "id": "uuid",
  "user_id": "uuid (foreign key to users table)",
  "article_id": "uuid (foreign key to articles table)",
  "saved_at": "timestamp (ISO 8601, auto-generated)",
  "notes": "text (optional, user notes on article)",
  "tags": "array<string> (optional, user-defined tags)"
}
```

**Constraints**:
- Composite unique constraint on (`user_id`, `article_id`)
- Cascade delete if article is removed

---

### 1.3 Scraping Job Log Schema

```json
{
  "id": "uuid",
  "source": "enum ['bens_bytes', 'ai_rundown', 'reddit']",
  "started_at": "timestamp (ISO 8601)",
  "completed_at": "timestamp (ISO 8601, nullable)",
  "status": "enum ['running', 'success', 'failed', 'partial']",
  "articles_found": "integer (default: 0)",
  "articles_new": "integer (default: 0)",
  "articles_duplicate": "integer (default: 0)",
  "error_message": "text (nullable)",
  "metadata": "jsonb (logs, debug info)"
}
```

**Purpose**: Track scraping health, detect failures, prevent silent errors

---

### 1.4 Source Configuration Schema

```json
{
  "id": "uuid",
  "source_key": "string (unique, e.g., 'bens_bytes')",
  "display_name": "string (e.g., 'Ben's Bytes')",
  "source_type": "enum ['newsletter', 'rss', 'reddit', 'api']",
  "scraper_config": {
    "url": "string (target URL)",
    "selectors": "object (CSS selectors or API params)",
    "rate_limit_ms": "integer (min delay between requests)",
    "enabled": "boolean (default: true)"
  },
  "last_scraped_at": "timestamp (ISO 8601, nullable)",
  "is_active": "boolean (default: true)"
}
```

**Purpose**: Make source management dynamic and configurable

---

## 2. BEHAVIORAL RULES

### 2.1 Scraping Behavior

**DO**:
- ✅ Respect rate limits (minimum 2 seconds between requests)
- ✅ Use descriptive User-Agent headers
- ✅ Log all scraping attempts (success or failure)
- ✅ Detect duplicates before inserting into database
- ✅ Handle timeouts gracefully (max 30 seconds per request)
- ✅ Retry failed requests (max 3 attempts with exponential backoff)

**DO NOT**:
- ❌ Scrape more frequently than every 24 hours per source
- ❌ Crash the entire system if one source fails
- ❌ Store duplicate articles
- ❌ Ignore robots.txt
- ❌ Make parallel requests to the same domain

---

### 2.2 Data Integrity Rules

**DO**:
- ✅ Validate all URLs before storing
- ✅ Sanitize HTML content to prevent XSS
- ✅ Normalize timestamps to UTC
- ✅ Deduplicate by URL + source combination
- ✅ Archive old articles (>90 days) to separate table

**DO NOT**:
- ❌ Store articles without a valid URL
- ❌ Allow null values in required fields
- ❌ Trust external data without validation

---

### 2.3 UI/UX Behavior

**DO**:
- ✅ Show loading states during data fetch
- ✅ Display timestamps in user's local timezone
- ✅ Persist saved articles across sessions
- ✅ Indicate new vs. previously seen articles
- ✅ Provide instant visual feedback on save/unsave actions
- ✅ Use optimistic UI updates

**DO NOT**:
- ❌ Show raw error messages to users
- ❌ Refresh page on save/unsave (use client-side state)
- ❌ Display broken images (use fallback placeholders)
- ❌ Allow UI to freeze during data operations

---

### 2.4 Error Handling Rules

**DO**:
- ✅ Log all errors with context (timestamp, source, stack trace)
- ✅ Send critical errors to monitoring service
- ✅ Display user-friendly error messages
- ✅ Implement circuit breaker for failing sources
- ✅ Gracefully degrade (show cached data if fresh data unavailable)

**DO NOT**:
- ❌ Expose internal error details to users
- ❌ Retry indefinitely
- ❌ Fail silently

---

## 3. ARCHITECTURAL INVARIANTS

### 3.1 System Principles

1. **Modularity**: Each source scraper must be independent and pluggable
2. **Resilience**: One source failure must not affect others
3. **Scalability**: System must support adding new sources without refactoring
4. **Observability**: All operations must be logged and traceable
5. **Data-First**: Schema defines reality, not assumptions

---

### 3.2 Technology Stack

**Frontend**:
- Framework: Next.js 14+ (App Router)
- Styling: CSS Modules (to match brand guidelines precisely)
- State: React Context or Zustand
- UI: Custom components (premium design, Linear meets Notion aesthetic)
- Typography: Inter font (body and headings)

**Design System** (from brand guidelines):
- Primary Color: `#BFF549` (bright lime green)
- Accent Color: `#BFF549`
- Background: `#000000` (black)
- Text Primary: `#000000` (black on light surfaces)
- Link Color: `#99A1AF` (gray)
- Font Family: Inter
- Typography Scale:
  - h1: 96px
  - h2: 48px
  - body: 24px
- Spacing Base Unit: 8px
- Border Radius: 0px (sharp, modern edges)

**Backend**:
- API: Next.js API Routes
- Database: Supabase (PostgreSQL)
- ORM: Prisma or Supabase Client
- Scraping: Cheerio / Puppeteer (as needed)

**Infrastructure**:
- Hosting: Vercel or similar
- Cron Jobs: Vercel Cron or external service
- Monitoring: Sentry or LogRocket

---

### 3.3 Folder Structure

```
/scrapper
├── /app                  # Next.js app directory
│   ├── /dashboard        # Main dashboard page
│   ├── /api              # API routes
│   │   ├── /scrape       # Scraping endpoints
│   │   ├── /articles     # Article CRUD
│   │   └── /saved        # Saved articles
│   └── layout.tsx
├── /components           # Reusable UI components
│   ├── /ArticleCard
│   ├── /SaveButton
│   └── /SourceFilter
├── /lib                  # Core business logic
│   ├── /scrapers         # Source-specific scrapers
│   │   ├── bensBytes.ts
│   │   ├── aiRundown.ts
│   │   └── reddit.ts
│   ├── /db               # Database utilities
│   └── /utils            # Helper functions
├── /types                # TypeScript definitions
├── task_plan.md          # This file
├── findings.md
├── progress.md
└── genini.md             # Project constitution
```

---

## 4. PAYLOAD STRUCTURES

### 4.1 API Response Format (Standard)

```json
{
  "success": true,
  "data": {},
  "error": null,
  "timestamp": "2026-02-06T00:00:00Z"
}
```

**Error Response**:
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "SCRAPE_FAILED",
    "message": "User-friendly message",
    "details": "Technical details (dev mode only)"
  },
  "timestamp": "2026-02-06T00:00:00Z"
}
```

---

### 4.2 Scraper Output Format

```json
{
  "source": "bens_bytes",
  "articles": [
    {
      "title": "Article Title",
      "url": "https://example.com/article",
      "published_at": "2026-02-05T12:00:00Z",
      "content_preview": "First 1000 chars...",
      "author": "Author Name",
      "thumbnail_url": "https://example.com/image.jpg"
    }
  ],
  "metadata": {
    "scraped_at": "2026-02-06T00:00:00Z",
    "total_found": 10,
    "total_new": 5,
    "total_duplicate": 5
  }
}
```

---

## 5. OPERATIONAL RULES

### 5.1 Automation Schedule

- **Frequency**: Every 24 hours
- **Time**: 6:00 AM UTC (configurable)
- **Timeout**: 5 minutes max per source
- **Retry Policy**: 3 attempts, exponential backoff (1s, 2s, 4s)

---

### 5.2 Data Retention

- **Active Articles**: Last 30 days (displayed in dashboard)
- **Archived Articles**: 31-90 days (searchable, not in main feed)
- **Deleted Articles**: >90 days (permanent deletion)
- **Saved Articles**: Never deleted (user-controlled)

---

## 6. QUALITY STANDARDS

### 6.1 Code Quality

- ✅ TypeScript strict mode enabled
- ✅ ESLint + Prettier configured
- ✅ All functions have JSDoc comments
- ✅ No `any` types (use proper typing)
- ✅ Error boundaries in React components

---

### 6.2 UI/UX Quality

- ✅ Mobile-responsive (320px - 4K)
- ✅ Accessibility (WCAG 2.1 AA minimum)
- ✅ Loading states for all async operations
- ✅ Smooth animations (60fps)
- ✅ Dark mode support

---

## 7. SUCCESS METRICS

### 7.1 Technical Metrics

- Scraping success rate: >95%
- API response time: <500ms (p95)
- UI load time: <2s (First Contentful Paint)
- Zero silent failures

### 7.2 User Experience Metrics

- Dashboard feels premium (subjective, user feedback)
- Save/unsave is instant (<100ms perceived)
- No layout shifts during load
- Intuitive navigation (no user confusion)

---

## 8. CHANGE LOG

### 2026-02-06: Initial Constitution
- Defined all core schemas
- Established behavioral rules
- Set architectural invariants
- Created payload structures

---

**End of Constitution**

> This document must be updated whenever:
> - New data fields are added
> - Behavioral rules change
> - New integrations are added
> - Architectural decisions are made
