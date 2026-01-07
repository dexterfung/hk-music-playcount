# Implementation Plan: HK Music Playcount Dashboard

**Status:** In Progress  
**Created:** 2025-01-07  
**Owner:** HK Music Playcount Team  
**Branch:** 001-music-playcount-dashboard

## Overview

This implementation plan defines the technical architecture, technology stack, and development approach for the HK Music Playcount Dashboard. The system aggregates play count data from 5 streaming platforms (KKBOX, Spotify, MOOV, Apple Music, YouTube Music) and presents rankings through a public web dashboard with an internal curator interface for data quality management.

**Core Value Proposition:** Democratize access to Hong Kong music streaming data to provide transparent, data-driven insights into music popularity as an alternative to traditional radio airplay metrics.

## Constitution Alignment Check

Before proceeding, verify alignment with project constitution principles:

- [x] **Code Quality & Maintainability:** 
  - Prisma ORM provides type-safe database access with auto-generated types
  - Next.js App Router with clear separation of concerns (app/, lib/, components/)
  - Comprehensive inline documentation for API integration and data processing logic
  - Modular architecture allows adding new platforms without refactoring core logic

- [x] **Test-Driven Development:**
  - Vitest for unit tests (data aggregation, ranking algorithms, fuzzy matching)
  - Playwright for E2E tests (user scenarios from spec)
  - Jest for API route testing
  - 80%+ coverage target enforced in CI/CD
  - Test database with seed data for reproducible testing

- [x] **User-Centric Design:**
  - Addresses clear user need: transparent music popularity data
  - 5 user scenarios directly implemented as features
  - Responsive design (desktop + mobile down to 375px)
  - WCAG 2.1 Level AA accessibility standards
  - Performance budget: 3s initial load, 1s search response

- [x] **Security by Default:**
  - Curator interface requires NextAuth.js authentication
  - API keys stored in environment variables (never committed)
  - Input validation with Zod schemas on all API routes
  - Rate limiting on public endpoints (Vercel's built-in + custom middleware)
  - SQL injection prevention through Prisma (parameterized queries)
  - HTTPS enforced on Vercel deployment

- [x] **Observability & Debugging:**
  - Vercel Analytics for performance monitoring
  - Structured logging with Winston (JSON format)
  - API collection job logs stored in database with error details
  - Sentry for error tracking and alerting
  - Custom dashboard for data freshness monitoring
  - Detailed retry logs for API failures

- [x] **Incremental Delivery:**
  - Phase 1: Single platform (KKBOX), basic dashboard, current year
  - Phase 2: All 5 platforms, aggregation, comparison views
  - Phase 3: Historical data, trends, time period selection
  - Phase 4: Advanced features (search, filters, curator interface)
  - Each phase independently deployable with feature flags

## Technology Stack

### Frontend
- **Framework:** Next.js 14 (App Router, React Server Components)
- **UI Library:** React 18 with TypeScript
- **Styling:** Tailwind CSS + shadcn/ui components
- **Charts:** Recharts for data visualization
- **State Management:** React Context + Server Actions (minimize client state)
- **Forms:** React Hook Form + Zod validation

### Backend
- **Runtime:** Next.js API Routes (Node.js on Vercel)
- **Database:** PostgreSQL (Vercel Postgres, upgrade to Supabase if needed)
- **ORM:** Prisma 5 (type-safe, migrations, seeding)
- **Authentication:** NextAuth.js v5 (curator interface only)
- **Cron Jobs:** Vercel Cron (staggered API collection schedule)
- **API Clients:** Platform-specific SDKs where available, axios for REST APIs

### Data Processing
- **Fuzzy Matching:** fuzzball.js (Levenshtein distance for song deduplication)
- **Search:** PostgreSQL full-text search (pg_trgm extension for fuzzy search)
- **Queue System:** Database-backed queue (Prisma + cron for task processing)

### DevOps & Monitoring
- **Hosting:** Vercel (frontend + API routes + cron jobs + database)
- **Version Control:** Git + GitHub
- **CI/CD:** GitHub Actions + Vercel auto-deploy
- **Error Tracking:** Sentry
- **Analytics:** Vercel Analytics + custom metrics dashboard
- **Logging:** Winston (structured JSON logs)

### Development Tools
- **Package Manager:** pnpm (fast, efficient)
- **Linting:** ESLint + Prettier
- **Testing:** Vitest (unit), Playwright (E2E), Jest (API routes)
- **Type Checking:** TypeScript strict mode
- **Git Hooks:** Husky + lint-staged

## Technical Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Vercel Platform                       │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │              Next.js Application                   │    │
│  │                                                     │    │
│  │  ┌──────────────┐  ┌────────────────────────┐    │    │
│  │  │   Public     │  │   Curator Interface    │    │    │
│  │  │  Dashboard   │  │   (Authenticated)      │    │    │
│  │  │              │  │                         │    │    │
│  │  │ - Rankings   │  │ - Task Queue           │    │    │
│  │  │ - Search     │  │ - Deduplication UI     │    │    │
│  │  │ - Filters    │  │ - Classification       │    │    │
│  │  │ - Trends     │  │ - Audit Log            │    │    │
│  │  └──────────────┘  └────────────────────────┘    │    │
│  │                                                     │    │
│  │  ┌───────────────────────────────────────────┐   │    │
│  │  │           API Routes                       │   │    │
│  │  │                                            │   │    │
│  │  │ /api/songs         - Public queries       │   │    │
│  │  │ /api/artists       - Artist data          │   │    │
│  │  │ /api/search        - Search & filters     │   │    │
│  │  │ /api/curator/*     - Curation tasks       │   │    │
│  │  │ /api/cron/*        - Scheduled jobs       │   │    │
│  │  └───────────────────────────────────────────┘   │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │            Vercel Cron Jobs                        │    │
│  │                                                     │    │
│  │  Monday 2AM    → Collect KKBOX data               │    │
│  │  Tuesday 2AM   → Collect Spotify data             │    │
│  │  Wednesday 2AM → Collect MOOV data                │    │
│  │  Thursday 2AM  → Collect Apple Music data         │    │
│  │  Friday 2AM    → Collect YouTube Music data       │    │
│  │  Daily 3AM     → Generate snapshots & rankings    │    │
│  │  Daily 4AM     → Auto-generate curation tasks     │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Vercel Postgres Database                   │    │
│  │                                                     │    │
│  │  - Songs                                           │    │
│  │  - Artists                                         │    │
│  │  - PlatformPlayCounts                              │    │
│  │  - TimePerodSnapshots                              │    │
│  │  - CurationTasks                                   │    │
│  │  - CollectionLogs                                  │    │
│  │  - Users (curators)                                │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                           │
                           │ API Calls
                           ▼
         ┌─────────────────────────────────────┐
         │   External Streaming Platform APIs   │
         │                                      │
         │  - KKBOX API                         │
         │  - Spotify Web API                   │
         │  - MOOV API                          │
         │  - Apple Music API                   │
         │  - YouTube Music API (via scraping?) │
         └─────────────────────────────────────┘
```

### Data Flow

#### 1. Data Collection Flow (Weekly, Staggered)

```
Vercel Cron Trigger (2AM UTC, specific weekday)
    ↓
/api/cron/collect-[platform] API Route
    ↓
Platform API Client
    ├→ Fetch top HK songs list
    ├→ Fetch play counts for tracked songs
    └→ Handle rate limits & retries (exponential backoff)
    ↓
Data Validation & Sanitization (Zod schemas)
    ↓
Upsert to PlatformPlayCount table
    ├→ Update existing songs
    ├→ Create new songs (raw, unverified)
    └→ Log collection status
    ↓
Auto-generate Curation Tasks
    ├→ New songs → deduplication tasks
    ├→ Genre/language conflicts → classification tasks
    └→ Add to task queue with priority
    ↓
Update Collection Log (success/failure, retry count)
```

#### 2. User Query Flow (Public Dashboard)

```
User visits dashboard
    ↓
Next.js Server Component
    ├→ Fetch data from database (Prisma)
    ├→ Cache results (Next.js cache, 1 hour TTL)
    └→ Render HTML on server
    ↓
Stream to client (React Server Components)
    ↓
Client hydration (minimal JavaScript)
    ↓
User interactions (search, filter)
    ├→ Client-side API call to /api/songs?q=...
    ├→ Server validates & queries database
    ├→ Return JSON results
    └→ Client updates UI (React state)
```

#### 3. Curator Workflow

```
Curator logs in (NextAuth.js)
    ↓
View curation queue (/curator/tasks)
    ├→ Fetch pending tasks from database
    └→ Display with priority, type, auto-suggestions
    ↓
Curator claims task
    ├→ Lock task row (status: claimed, curator_id)
    └→ Prevent duplicate claims (database constraint)
    ↓
Task detail view with fuzzy match suggestions
    ├→ Side-by-side metadata comparison
    └→ Auto-generated confidence scores
    ↓
Curator makes decision
    ├→ Merge songs (update foreign keys, mark duplicates)
    ├→ Normalize classification (update genre/language)
    └→ Add notes for audit trail
    ↓
Save decision
    ├→ Update Song records
    ├→ Mark task complete
    ├→ Log to audit trail
    └→ Release task lock
```

## Database Schema (Prisma Models)

See `data-model.md` for complete entity definitions. Key tables:

- **Song:** Canonical song record with normalized metadata
- **Artist:** Artist records (many-to-many with Song)
- **PlatformPlayCount:** Play counts per song per platform with timestamps
- **TimePeriodSnapshot:** Historical rankings for monthly/yearly archives
- **CurationTask:** Work queue for manual data quality tasks
- **CollectionLog:** Audit trail for API collection jobs
- **User:** Curator accounts (NextAuth integration)

## API Contracts

See `/contracts/` directory for OpenAPI specifications. Key endpoints:

### Public API
- `GET /api/songs` - List top songs with filters
- `GET /api/songs/[id]` - Song details with platform breakdown
- `GET /api/artists` - List top artists
- `GET /api/artists/[id]` - Artist profile with songs
- `GET /api/search` - Unified search (songs + artists)
- `GET /api/snapshots/[period]` - Historical rankings

### Curator API (Authenticated)
- `GET /api/curator/tasks` - Pending curation tasks
- `POST /api/curator/tasks/[id]/claim` - Claim task
- `PUT /api/curator/tasks/[id]` - Update task with decision
- `GET /api/curator/audit` - Audit log

### Cron API (Internal)
- `POST /api/cron/collect-kkbox` - KKBOX collection job
- `POST /api/cron/collect-spotify` - Spotify collection job
- `POST /api/cron/collect-moov` - MOOV collection job
- `POST /api/cron/collect-apple-music` - Apple Music collection job
- `POST /api/cron/collect-youtube-music` - YouTube Music collection job
- `POST /api/cron/generate-snapshots` - Daily snapshot generation
- `POST /api/cron/generate-tasks` - Auto-create curation tasks

## User Stories (Mapped to Implementation)

### 1. Browse Current Year Top Songs
- **Route:** `/` (homepage)
- **Components:** `SongRankingTable`, `PlatformBreakdownChart`, `TimePerio dSelector`
- **Data:** Fetch top 50 songs from database filtered by current year
- **Features:** Pagination, expand rows for platform details

### 2. Compare Artist Performance
- **Route:** `/artists/[id]`
- **Components:** `ArtistProfile`, `ArtistSongsList`, `TrendChart`
- **Data:** Aggregate play counts for all songs by artist
- **Features:** Year-over-year comparison, ranking badge

### 3. Analyze Cross-Platform Trends
- **Route:** `/platform-comparison`
- **Components:** `PlatformComparisonGrid`, `VennDiagram`, `PlatformFilter`
- **Data:** Top 20 per platform, overlap analysis
- **Features:** Toggle platforms, percentage distribution

### 4. View Historical Trends
- **Route:** `/history` or `/songs/[id]/trends`
- **Components:** `HistoricalChart`, `SnapshotArchive`, `TrendIndicators`
- **Data:** Query TimePeriodSnapshot table
- **Features:** Monthly/quarterly/yearly selectors

### 5. Filter and Search
- **Route:** `/search?q=...&genre=...&lang=...`
- **Components:** `SearchBar`, `FilterSidebar`, `ResultsList`
- **Data:** PostgreSQL full-text search with filters
- **Features:** Auto-complete, multi-select filters, instant results

## Technical Approach

### Phase 1: MVP - Single Platform, Basic Dashboard (Weeks 1-3)

**Goal:** Deploy functional dashboard with KKBOX data for current year

**Tasks:**
1. Project setup (Next.js, TypeScript, Prisma, Tailwind)
2. Database schema (Song, Artist, PlatformPlayCount tables)
3. KKBOX API integration (research API access, implement client)
4. Data collection cron job (Monday 2AM schedule)
5. Basic UI (homepage with top 50 songs table)
6. Deploy to Vercel (connect PostgreSQL, configure cron)

**Deliverables:**
- Working dashboard showing KKBOX top songs
- Automated weekly data collection
- Responsive design (desktop + mobile)

### Phase 2: Multi-Platform Aggregation (Weeks 4-6)

**Goal:** Add remaining 4 platforms and implement aggregation logic

**Tasks:**
1. Implement API clients for Spotify, MOOV, Apple Music, YouTube Music
2. Configure staggered cron schedule (Tue-Fri)
3. Fuzzy matching algorithm for song deduplication
4. Initial curator interface (claim task, merge songs)
5. Platform comparison view
6. Aggregated rankings (combine all platforms)

**Deliverables:**
- All 5 platforms integrated
- Deduplication workflow operational
- Platform comparison feature

### Phase 3: Historical Data & Trends (Weeks 7-9)

**Goal:** Add historical data collection and trend visualization

**Tasks:**
1. TimePeriodSnapshot table and snapshot generation cron
2. Import/backfill historical data (if available from APIs)
3. Time period selector UI component
4. Trend charts (line charts, sparklines)
5. Archive pages (past months/years)
6. Performance optimization (caching, indexes)

**Deliverables:**
- 12+ months of historical data
- Trend visualization
- Archive browsing

### Phase 4: Advanced Features (Weeks 10-12)

**Goal:** Polish with search, filters, and complete curator interface

**Tasks:**
1. Full-text search with PostgreSQL (pg_trgm extension)
2. Auto-complete suggestions
3. Advanced filtering (genre, language, year, platform)
4. Genre/language classification curation workflow
5. Audit log UI
6. Export data features (CSV, JSON)
7. Performance monitoring dashboard

**Deliverables:**
- Fast search (<1s)
- Complete curator interface
- Production-ready observability

## Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|-----------|------------|
| **Platform API Access Denied** | High | Medium | Start with platforms known to have open APIs (Spotify); research API terms before committing; prepare fallback to web scraping (ethically) |
| **API Rate Limits Hit** | Medium | High | Implement exponential backoff; stagger collection (already planned); cache aggressively; monitor rate limit headers |
| **Vercel Free Tier Exceeded** | Medium | Medium | Monitor usage closely; optimize database queries; upgrade to Pro ($20/mo) or migrate to Supabase (free 500MB) |
| **Fuzzy Matching False Positives** | High | Medium | Require manual curator approval; tune confidence thresholds; add "flag for review" option; maintain audit trail |
| **Data Freshness Lag** | Low | Medium | Weekly updates acceptable per spec; display last-updated timestamps; implement retry logic for failures |
| **Curator Bottleneck** | Medium | Low | Prioritize high-visibility songs (popular tracks first); implement queue auto-expiration (release stale claims); recruit multiple curators |
| **Complex Aggregation Performance** | Medium | Medium | Database indexes on play_count, artist_id, release_date; pre-compute rankings during snapshot generation; cache results |
| **WCAG AA Compliance Gaps** | Low | Low | Use shadcn/ui (accessible by default); test with Axe DevTools; manual keyboard navigation testing |

## Dependencies

**External APIs:**
- [x] KKBOX API - Research access requirements
- [x] Spotify Web API - Register app, get OAuth client credentials
- [x] MOOV API - Investigate availability and terms
- [x] Apple Music API - Apple Developer account required
- [x] YouTube Music API - No official API, assess scraping vs. alternatives

**Third-Party Services:**
- [x] Vercel account (free tier) - Sign up
- [x] GitHub repository - Already created
- [x] Sentry account (optional) - For error tracking
- [x] Domain name (optional) - For custom domain

**Development Tools:**
- [x] Node.js 18+ installed
- [x] pnpm package manager
- [x] VS Code or preferred editor
- [x] Git configured

## Milestones

1. **Week 2 (2025-01-21):** Phase 1 MVP deployed to Vercel with KKBOX data
2. **Week 6 (2025-02-18):** Phase 2 complete with all 5 platforms integrated
3. **Week 9 (2025-03-11):** Phase 3 historical data and trends operational
4. **Week 12 (2025-04-01):** Phase 4 production-ready with full feature set
5. **Ongoing:** Monitor, iterate based on user feedback, maintain API integrations

## Open Questions

- [ ] **Q1:** Which platforms have publicly accessible APIs vs. requiring partnerships?
  - **Action:** Research each platform's API documentation and terms of service
  - **Owner:** Dev team
  - **Due:** Before Week 1

- [ ] **Q2:** What is the exact definition of "Hong Kong song" for filtering?
  - **Criteria:** Artist is Hong Kong-based OR language is Cantonese OR record label is HK-based
  - **Action:** Document criteria in `research.md`, implement as database query
  - **Owner:** Product + Dev
  - **Due:** Week 1

- [ ] **Q3:** How to handle songs with multiple artists (collaborations)?
  - **Solution:** Many-to-many relationship (Song ↔ Artist join table)
  - **Implementation:** Prisma model with `SongArtist` table
  - **Due:** Week 1 (database schema)

- [ ] **Q4:** What's the curator onboarding process?
  - **Solution:** Admin manually creates curator accounts via NextAuth
  - **Action:** Document curator invitation process
  - **Due:** Week 4 (Phase 2)

- [ ] **Q5:** Should we support internationalization (English + Traditional Chinese)?
  - **Decision:** Deferred to post-MVP; start with English only
  - **Rationale:** Focus on core functionality first, add i18n later if needed

## Success Metrics

Aligned with specification success criteria:

1. **Data Completeness:** All 5 platforms integrated and collecting data ✅ Phase 2
2. **Data Freshness:** Weekly updates with visible timestamps ✅ Phase 1
3. **User Engagement:** Users complete scenarios in <2 min ✅ Phase 4 (UX testing)
4. **Performance:** <3s initial load, <1s search ✅ Phase 4 (performance testing)
5. **Mobile Usability:** Responsive down to 375px ✅ Phase 1 (responsive design)
6. **Historical Coverage:** 12+ months of data ✅ Phase 3
7. **Ranking Accuracy:** No calculation errors ✅ Ongoing (unit tests)
8. **Transparency:** Data sources visible ✅ Phase 1 (footer metadata)
9. **Accessibility:** WCAG 2.1 Level AA ✅ Phase 4 (Axe audit)
10. **Test Coverage:** 80%+ coverage ✅ Ongoing (CI enforcement)

## Next Steps

1. **Immediate (This Week):**
   - [ ] Create GitHub repository
   - [ ] Set up Next.js project with recommended stack
   - [ ] Initialize Prisma schema (see `data-model.md`)
   - [ ] Research platform API access requirements (see `research.md`)
   - [ ] Set up Vercel project and connect repository

2. **Week 1:**
   - [ ] Implement KKBOX API client
   - [ ] Create basic database schema
   - [ ] Build MVP homepage UI
   - [ ] Set up first cron job

3. **Week 2:**
   - [ ] Deploy MVP to Vercel
   - [ ] Test data collection flow end-to-end
   - [ ] Gather initial feedback
   - [ ] Plan Phase 2 tasks (see `tasks.md` after generation)

---

**Document Version:** 1.0  
**Last Updated:** 2025-01-07  
**Review Date:** 2025-01-14 (after Phase 1 completion)
