# Feature Specification: HK Music Playcount Dashboard

**Version:** 0.1.0  
**Status:** Draft  
**Author:** HK Music Playcount Team  
**Date:** 2025-01-07

## Executive Summary

This specification defines a web application dashboard that aggregates and displays play count data for Hong Kong songs across multiple music streaming platforms. The dashboard provides an alternative, data-driven perspective on music popularity to complement traditional radio airplay metrics used in music award ceremonies like FM903's Ultimate Song Chart Awards. Users can explore current and historical play count trends to understand genuine audience preferences and predict award outcomes based on streaming behavior.

## Background & Context

Hong Kong's music industry relies heavily on award presentations to recognize artistic achievement, with FM903's Ultimate Song Chart Awards Presentation being the most trusted due to its airplay-based criteria. However, recent years have shown discrepancies between airplay counts and actual award winners, raising questions about credibility.

As music consumption shifts from radio to streaming platforms, play count data from these platforms represents a more direct measure of listener preferences. This dashboard democratizes access to streaming data, enabling the public to track favorites, compare platforms, and make informed predictions about music trends and awards.

## User Scenarios & Acceptance Criteria

### Scenario 1: Browse Current Year Top Songs

**As a** music enthusiast  
**I want to** view the top Hong Kong songs of the current year sorted by total play counts  
**So that** I can discover which songs are most popular and predict potential award winners

**Acceptance Criteria:**

- Dashboard displays top 50 songs for the current year by default
- Each song shows: title, artist, total play count, platform breakdown
- List updates to reflect latest available data
- Users can expand to view top 100 or 200 songs
- Songs are filterable by genre, language, or release date

### Scenario 2: Compare Artist Performance

**As a** music fan  
**I want to** view aggregated play counts for all songs by a specific artist  
**So that** I can track my favorite artist's overall performance and popularity

**Acceptance Criteria:**

- Search functionality finds artists by name
- Artist page shows total play count across all their songs
- Individual songs by the artist are listed with play counts
- Year-over-year comparison is available
- Artist ranking among all Hong Kong artists is displayed

### Scenario 3: Analyze Cross-Platform Trends

**As a** music industry analyst  
**I want to** compare play count data across different streaming platforms  
**So that** I can understand platform-specific preferences and audience demographics

**Acceptance Criteria:**

- Dashboard shows play count breakdown by platform for each song
- Platform comparison view displays top songs per platform side-by-side
- Percentage distribution visualized for each song across platforms
- Filters allow viewing data for specific platforms only

### Scenario 4: View Historical Trends

**As a** music award predictor  
**I want to** view monthly and yearly historical play count data  
**So that** I can identify trends, seasonal patterns, and predict future performance

**Acceptance Criteria:**

- Time period selector (monthly, quarterly, yearly, all-time)
- Historical charts show play count evolution over time
- Year-over-year comparisons available
- Archive of past year's top songs accessible
- Trend indicators show rising or falling popularity

### Scenario 5: Filter and Search

**As a** casual user  
**I want to** filter songs by various criteria and search for specific tracks  
**So that** I can quickly find songs and artists I'm interested in

**Acceptance Criteria:**

- Search bar finds songs by title, artist, or album
- Filters available: genre, language (Cantonese/Mandarin/English), year, platform
- Multiple filters can be applied simultaneously
- Search results appear within 1 second
- Filter selections persist during browsing session

## Requirements

### Functional Requirements

**Constitutional Principle: User-Centric Design**

- **REQ-F-001:** Dashboard MUST display top Hong Kong songs ranked by aggregated play counts from all tracked streaming platforms
- **REQ-F-002:** Users MUST be able to view play count data for multiple time periods: current year, specific year, monthly, and all-time
- **REQ-F-003:** Each song entry MUST display: title, artist name(s), total play count, and play count breakdown by platform
- **REQ-F-004:** Users MUST be able to search for songs by title or artist name with auto-complete suggestions
- **REQ-F-005:** Users MUST be able to filter songs by genre, language, release year, and streaming platform
- **REQ-F-006:** Artist pages MUST aggregate total play counts across all songs by that artist within selected time periods
- **REQ-F-007:** Dashboard MUST display visual charts showing play count trends over time for songs and artists
- **REQ-F-008:** Users MUST be able to compare play counts across different streaming platforms for the same song
- **REQ-F-009:** Dashboard MUST provide rankings showing top songs and artists with their position and change indicators
- **REQ-F-010:** Users MUST be able to view historical archives of top songs from previous years and months
- **REQ-F-011:** Dashboard MUST aggregate play count data from streaming platforms using official platform APIs where available
- **REQ-F-012:** System MUST define "Hong Kong songs" using clear criteria (e.g., artist nationality, language, record label affiliation, or song origin)
- **REQ-F-014:** System MUST deduplicate songs across platforms using fuzzy matching algorithms to suggest candidates, with manual curator approval required before merging song records
- **REQ-F-015:** System MUST import genre and language metadata from platform APIs, flag inconsistencies across platforms, and allow curators to normalize classifications to a standard taxonomy for Hong Kong music
- **REQ-F-016:** When platform API collection fails, system MUST retry up to 3 times with exponential backoff, maintain last successful data with visible staleness warning, and alert operations team if failure persists beyond 24 hours
- **REQ-F-017:** System MUST collect data from each platform on a staggered weekly schedule (one platform per weekday) to distribute system load and minimize risk of simultaneous API failures affecting all platforms
- **REQ-F-018:** System MUST provide a curator interface with queue-based workflow where curators claim curation tasks (deduplication, classification review) from a shared queue to prevent duplicate work and track progress
- **REQ-F-013:** Dashboard MUST be accessible on desktop and mobile devices with responsive design

### Non-Functional Requirements

**Constitutional Principle: Code Quality & Maintainability**

- **REQ-NF-001:** Code MUST follow established style guidelines for chosen development stack
- **REQ-NF-002:** All components MUST include inline documentation explaining data flow and business logic
- **REQ-NF-003:** Data models and schemas MUST be clearly documented and version controlled
- **REQ-NF-004:** Code architecture MUST support adding new streaming platforms without major refactoring

**Constitutional Principle: Test-Driven Development**

- **REQ-NF-005:** Test coverage MUST remain above 80% for all business logic and data processing
- **REQ-NF-006:** All data aggregation and ranking algorithms MUST have explicit unit tests covering edge cases
- **REQ-NF-007:** End-to-end tests MUST validate all primary user scenarios defined in this specification
- **REQ-NF-008:** Performance tests MUST validate dashboard load times and query response times

**Constitutional Principle: Security by Default**

- **REQ-NF-009:** All external data sources MUST be validated and sanitized before processing
- **REQ-NF-010:** API endpoints (if any) MUST implement rate limiting to prevent abuse
- **REQ-NF-011:** User data (if collected) MUST be encrypted at rest and in transit
- **REQ-NF-012:** Dependencies MUST be audited monthly for known vulnerabilities

**Constitutional Principle: Observability & Debugging**

- **REQ-NF-013:** Data collection processes MUST log success/failure status with error details
- **REQ-NF-014:** System MUST track key metrics: data freshness, query response times, user activity
- **REQ-NF-015:** Error states MUST be logged with sufficient context to diagnose data quality issues
- **REQ-NF-016:** Dashboard MUST display data last-updated timestamp for transparency

**Constitutional Principle: Incremental Delivery**

- **REQ-NF-017:** Feature MUST be deliverable in 4 independent increments:
  - Phase 1: Basic dashboard with single platform data and current year view
  - Phase 2: Multi-platform aggregation and comparison features
  - Phase 3: Historical data and trend analysis
  - Phase 4: Advanced filtering, search, and artist pages

## Key Entities & Data Model

### Song

- **Attributes:**
  - Song ID (unique identifier)
  - Title (canonical, normalized)
  - Artist(s) (can be multiple)
  - Album
  - Release Date
  - Genre(s) (normalized to standard taxonomy, e.g., Cantopop, Mandopop, Hong Kong Rock, etc.)
  - Language (normalized: Cantonese, Mandarin, English, Mixed, Instrumental)
  - Platform-Provided Genres (map of platform → original genre labels)
  - Platform-Provided Language (map of platform → original language tags)
  - Total Play Count (aggregated)
  - Platform-specific Play Counts (map of platform → count)
  - Platform Source IDs (map of platform → platform's internal song ID)
  - Deduplication Status (verified, pending review, flagged for manual check)
  - Classification Status (auto-imported, curator-reviewed, inconsistency-flagged)
  - Last Reviewed Date (timestamp of last manual verification)

### Artist

- **Attributes:**
  - Artist ID (unique identifier)
  - Name (English and Chinese)
  - Total Play Count (sum of all songs)
  - Active Years
  - Song Count

### Platform Play Count

- **Attributes:**
  - Song ID (reference)
  - Platform Name (Spotify, Apple Music, KKBOX, YouTube Music, etc.)
  - Play Count
  - Last Updated Timestamp
  - Data Source Status (active, stale, error)
  - Retry Count (number of failed collection attempts)
  - Last Error Message (diagnostic information for troubleshooting)
  - Next Retry Scheduled (timestamp for next collection attempt)

### Time Period Snapshot

- **Attributes:**
  - Snapshot ID
  - Period Type (monthly, yearly, all-time)
  - Period Label (e.g., "2024", "2024-12")
  - Song Rankings (ordered list of Song IDs with play counts)
  - Artist Rankings (ordered list of Artist IDs with aggregated counts)
  - Snapshot Date

### Curation Task

- **Attributes:**
  - Task ID (unique identifier)
  - Task Type (deduplication, genre-review, language-review, new-song-verification)
  - Task Priority (high, medium, low based on song popularity or data age)
  - Related Song IDs (songs requiring review)
  - Task Status (pending, claimed, in-progress, completed, rejected)
  - Assigned Curator ID (curator who claimed the task)
  - Created Timestamp
  - Claimed Timestamp
  - Completed Timestamp
  - Task Notes (curator observations or decisions)
  - Auto-Generated Suggestions (fuzzy match results, classification conflicts)

### Relationships

- One Artist has many Songs (many-to-many, as songs can have multiple artists)
- One Song has many Platform Play Counts (one per platform)
- One Song may have many Curation Tasks (for different review types)
- One Curator can have many active Curation Tasks (claimed but not completed)
- Time Period Snapshots reference Songs and Artists at specific time points

## Success Criteria

The HK Music Playcount Dashboard will be considered successful when:

1. **Data Completeness**: Dashboard displays play count data from all 5 target streaming platforms (KKBOX, Spotify, MOOV, Apple Music, YouTube Music)
2. **Data Freshness**: Each platform's play count data is updated weekly (staggered schedule), with per-platform last-update timestamp visible to users; at least 3 platforms updated within the last 5 days at any given time
3. **User Engagement**: Users can complete any of the 5 primary scenarios in under 2 minutes
4. **Performance**: Dashboard initial load completes within 3 seconds on standard broadband connection
5. **Search Speed**: Search results appear within 1 second of query input
6. **Mobile Usability**: Dashboard is fully functional on mobile devices with screen widths down to 375px
7. **Historical Coverage**: At least 12 months of historical data available for trend analysis
8. **Ranking Accuracy**: Song and artist rankings accurately reflect aggregated play counts with no calculation errors
9. **Transparency**: Data sources and update frequency clearly documented and visible to users
10. **Accessibility**: Dashboard meets WCAG 2.1 Level AA accessibility standards

## Clarifications

### Session 2025-01-07

- Q: How should the system identify and deduplicate the same song across different platforms? → A: Manual curation with fuzzy matching assistance (system suggests matches, human approves)
- Q: Who/what assigns genre and language classifications to songs? → A: Pull from platform APIs, curator reviews inconsistencies and normalizes to standard taxonomy
- Q: When a platform API fails during scheduled data collection, what should the system do? → A: Retry with exponential backoff (3 attempts), keep stale data visible with warning
- Q: How should weekly data collection be scheduled across the 5 platforms? → A: Staggered collection throughout the week (one platform per day on different days)
- Q: How should curator access and workflow be managed when multiple curators work on data quality tasks? → A: Queue-based workflow with task assignment (curators claim items from queue, no duplicate work)

## Assumptions

1. **Data Access**: Play count data will be collected using official streaming platform APIs where available, requiring API access agreements and compliance with platform terms of service
2. **Platform Coverage**: Initial release will include at least 5 streaming platforms: KKBOX, Spotify, MOOV, Apple Music, and YouTube Music, covering both Hong Kong-specific and global platforms
3. **Hong Kong Music Scope**: "Hong Kong songs" will be defined primarily by artist origin (Hong Kong-based artists) and secondarily by language (Cantonese) and record label
4. **Update Frequency**: Data collection will be staggered throughout the week with one platform collected per day (e.g., Monday: KKBOX, Tuesday: Spotify, Wednesday: MOOV, Thursday: Apple Music, Friday: YouTube Music) to distribute system load, reduce cascading failure risk, and respect API rate limits
5. **Public Access**: Public dashboard will be accessible without authentication (read-only); curator interface requires authentication with role-based access control
6. **Data Retention**: Historical data will be retained indefinitely to support long-term trend analysis
7. **Award Alignment**: Play count data will align with FM903 award calendar (annual awards typically cover January-December period)
8. **Taxonomy Standards**: A standardized genre and language taxonomy will be established for Hong Kong music (e.g., Cantopop, Mandopop, HK Rock) to normalize cross-platform metadata variations

## User Interface

### Dashboard Layout

**Header:**

- Application title and logo
- Time period selector (Current Year, 2024, 2023, Monthly, All-Time)
- Search bar with auto-complete
- Navigation: Songs | Artists | Platform Comparison | About

**Main Content Area:**

1. **Top Songs View:**

   - Ranking table with columns: Rank, Song Title, Artist, Total Plays, Platform Breakdown (icons/bars)
   - Expandable rows showing detailed platform-specific counts
   - Pagination or infinite scroll for browsing beyond top 50

2. **Filter Sidebar:**

   - Genre multi-select
   - Language multi-select
   - Year range slider
   - Platform toggles
   - Apply/Reset buttons

3. **Artist View:**

   - Artist profile card (name, photo if available, total plays)
   - Ranking among all artists
   - List of songs by this artist with play counts
   - Play count trend chart

4. **Platform Comparison:**

   - Side-by-side top 20 lists for each platform
   - Venn diagram or overlap visualization
   - Platform-specific trends

5. **Trend Charts:**
   - Line charts showing play count evolution over time
   - Bar charts for period comparisons
   - Annotations for notable events or releases

**Footer:**

- Data sources and last updated timestamp
- About the project and methodology
- Contact/feedback link

### Curator Interface (Internal Tool)

**Curation Queue Dashboard:**

- Pending tasks list with priority, task type, and creation date
- "Claim Task" button to assign task to current curator
- Filter by task type (deduplication, classification review)
- Sort by priority, age, or related song popularity

**Task Detail View:**

- Auto-generated suggestions (e.g., "Song A from KKBOX matches 87% with Song B from Spotify")
- Side-by-side comparison of conflicting metadata
- Decision buttons: Merge, Keep Separate, Flag for Senior Review
- Notes field for documenting curator reasoning
- Complete/Submit button to finalize task

**My Tasks View:**

- List of tasks claimed by current curator
- Time elapsed since claim (to identify stuck tasks)
- Release/Unclaim button to return task to queue

**Audit Log:**

- History of all curation decisions
- Curator attribution for accountability
- Ability to review past decisions and revert if needed

### Visual Design Principles

- Clean, modern interface prioritizing data readability
- High contrast for accessibility
- Platform-specific colors for visual differentiation
- Responsive grid layout adapting to screen size
- Loading states for data fetching
- Empty states with helpful guidance

## Deployment Plan

### Rollout Strategy

- **Phase 1: MVP - Single Platform, Current Year**

  - Basic dashboard with KKBOX or Spotify data (whichever API is secured first)
  - Current year top 100 songs display
  - Simple search and filtering
  - Desktop-first responsive design
  - API integration for automated data collection
  - Limited public beta for feedback

- **Phase 2: Multi-Platform Aggregation**

  - Expand to all 5 platforms: KKBOX, Spotify, MOOV, Apple Music, YouTube Music
  - Implement data aggregation and deduplication logic
  - Platform comparison features
  - Unified API data collection pipeline
  - Mobile optimization improvements
  - Public release with marketing

- **Phase 3: Historical Data & Trends**

  - Import/collect historical data (12+ months)
  - Time period selection and filtering
  - Trend visualization charts
  - Artist aggregation pages
  - Archive of monthly/yearly snapshots
  - Performance optimizations for large datasets

- **Phase 4: Advanced Features**
  - Genre and language classification
  - Advanced search with auto-complete
  - Social sharing features
  - Export data capabilities
  - Predictive analytics or award probability indicators
  - Community feedback integration

### Rollback Plan

In case of critical issues during any phase:

1. **Data Issues:** Revert to previous data snapshot, display notice about temporary stale data
2. **Performance Problems:** Enable simplified view mode with reduced data visualization
3. **Critical Bugs:** Rollback to previous stable deployment, show maintenance message
4. **Data Collection Failure:** System automatically retries with exponential backoff; display cached data with staleness warning showing last successful update time per platform
5. **Complete Failure:** Serve static landing page explaining the issue and estimated restoration time

### Data Collection Schedule

**Staggered Weekly Collection:**

- **Monday 2:00 AM UTC:** KKBOX data collection
- **Tuesday 2:00 AM UTC:** Spotify data collection
- **Wednesday 2:00 AM UTC:** MOOV data collection
- **Thursday 2:00 AM UTC:** Apple Music data collection
- **Friday 2:00 AM UTC:** YouTube Music data collection

**Rationale:** Staggering collection across weekdays ensures:

- Users always see some recently updated data (within 1-5 days depending on platform)
- System load is distributed evenly throughout the week
- API rate limits are respected with sufficient time between collections
- Debugging and troubleshooting can focus on one platform at a time
- Single platform API failures don't cascade to affect all data freshness simultaneously

### API Retry Strategy

- **Initial Retry:** 1 minute after first failure
- **Second Retry:** 5 minutes after second failure (exponential backoff)
- **Third Retry:** 15 minutes after third failure
- **After 3 Failures:** Wait for next scheduled collection cycle (7 days later), maintain stale data with warning
- **Alert Threshold:** Operations team alerted if any platform fails for > 24 hours

## Testing Strategy

### Unit Tests

- Song ranking algorithm with various play count scenarios
- Data aggregation logic across multiple platforms
- Search and filter logic with edge cases (special characters, empty results)
- Date range calculations for time period filtering
- Artist total play count calculation
- Data validation and sanitization routines

### Integration Tests

- Data collection pipeline from source to database
- API retry logic with exponential backoff timing
- Stale data warning display when platform API fails
- Search functionality returning correct filtered results
- Time period selector updating displayed rankings
- Platform comparison view aggregating data correctly (with and without failed platforms)
- Responsive layout rendering on different screen sizes
- Data caching and refresh mechanisms

### End-to-End Tests

- User browses top songs for current year successfully
- User searches for specific song and views details
- User filters by genre and platform combination
- User navigates to artist page and views all songs
- User switches between time periods and sees updated data
- User accesses dashboard on mobile device and completes search
- Historical archive navigation works correctly

### Data Quality Tests

- Verify no duplicate songs in rankings (post-deduplication)
- Validate play count totals match sum of platform counts across merged records
- Confirm artist aggregations include all songs by that artist
- Check for missing or null data in required fields
- Validate date ranges and time period boundaries
- Test fuzzy matching algorithm accuracy with known duplicate songs
- Verify deduplication workflow flags edge cases for manual review (e.g., remixes vs originals, featuring artist variations)
- Validate genre/language normalization maintains original platform values for reference
- Test inconsistency detection flags songs with conflicting genre/language across platforms (e.g., one platform: "Pop", another: "Rock")
- Test curator task queue prevents duplicate claims (two curators can't claim same task)
- Verify task auto-release if curator doesn't complete within reasonable timeframe (e.g., 24 hours)
- Validate curator audit log captures all data modification decisions

## Monitoring & Observability

### Key Metrics

- **Data Freshness:** Time since last successful data update per platform (threshold: < 8 days to account for staggered schedule + 1 day buffer)
- **Dashboard Load Time:** P95 page load time (threshold: < 3 seconds)
- **Search Response Time:** P95 search query response (threshold: < 1 second)
- **Data Collection Success Rate:** Percentage of successful data fetches per platform (threshold: > 95%)
- **User Traffic:** Daily active users and page views
- **Curation Queue Health:** Number of pending tasks by type and priority, average time-to-completion
- **Curator Activity:** Active curators per day, tasks completed per curator, task abandonment rate (claimed but not completed)
- **Error Rate:** Application errors per 1000 requests (threshold: < 5)
- **Query Performance:** Database query execution time (threshold: < 500ms)

### Alerts

- Data update failure for any platform lasting > 24 hours
- Dashboard response time exceeds 5 seconds for > 5 minutes
- Error rate exceeds 10 per 1000 requests
- Database connection failures
- Disk space usage exceeds 80% capacity

### Logging

- Data collection job start/completion with record counts and scheduled platform
- Collection schedule adherence (actual vs. scheduled time, delays)
- Curation task creation, claim, completion with curator identity and task details
- Curator decisions (merge, separate, classification changes) with before/after values
- API failures with error details, retry attempts, and backoff timing
- Successful API recovery after retry attempts
- Search queries (anonymized) for analytics and optimization
- User navigation patterns (page views, time period changes)
- API rate limit hits (if applicable)
- Data validation warnings and errors
- Performance bottlenecks in data processing
- Stale data warning displays shown to users (per platform)

## Security Considerations

- **Data Source Authentication:** Securely store any API keys or credentials for streaming platforms using environment variables or secret management
- **Rate Limiting:** Implement rate limiting on search and filter queries to prevent abuse (e.g., 100 requests per minute per IP)
- **Input Sanitization:** All search inputs must be sanitized to prevent injection attacks
- **HTTPS Only:** All traffic must use HTTPS encryption
- **No PII Collection:** Avoid collecting personally identifiable information unless absolutely necessary; implement cookie consent if tracking analytics
- **Curator Authentication:** Curator interface MUST require authentication with role-based access control; only authorized curators can claim and complete tasks
- **Audit Trail:** All curator actions (task claims, decisions, data modifications) MUST be logged with curator identity and timestamp for accountability
- **Dependency Management:** Regular security audits of third-party libraries and frameworks
- **Error Messages:** Never expose system details or stack traces in user-facing error messages

## Performance Considerations

- **Database Indexing:** Index song titles, artist names, and play counts for fast query performance
- **Caching Strategy:** Cache top song rankings for at least 1 hour to reduce database load
- **Lazy Loading:** Load detailed song information only when rows are expanded
- **Pagination:** Limit initial results to top 50-100 songs, load more on demand
- **Image Optimization:** Compress artist photos and album art to reduce bandwidth
- **CDN Usage:** Serve static assets through CDN for global performance
- **Query Optimization:** Pre-compute artist aggregations rather than calculating on every request
- **Data Archival:** Move historical snapshots to cold storage after 2 years while maintaining query access

## Documentation Requirements

- [x] User documentation: User guide explaining how to navigate and interpret dashboard data
- [x] Methodology documentation: Clear explanation of how "Hong Kong songs" are defined and data is collected
- [x] API documentation: If APIs are exposed, document all endpoints and response formats
- [x] Architecture decision records: Document key decisions about data model, platform selection, and update frequency
- [x] Runbook for operations: Guide for monitoring data freshness, troubleshooting collection failures, and manual data correction

## Open Issues

- **API Access Negotiations**: Need to secure API access agreements with all 5 target platforms (KKBOX, Spotify, MOOV, Apple Music, YouTube Music)
- **API Rate Limits**: Must understand and plan for rate limits and data access restrictions from each platform
- **Data Availability**: Need to verify which specific play count metrics are available through each platform's API (some may provide limited data)
- **API Costs**: Some platforms may charge for API access; budget must be allocated accordingly

## Appendix

### References

- FM903 Ultimate Song Chart Awards Presentation: Official criteria and history
- Streaming platform APIs and data access policies
- Web Content Accessibility Guidelines (WCAG) 2.1
- Hong Kong music industry reports and statistics

### Glossary

- **Airplay:** The number of times a song is played on radio stations
- **Play Count:** The number of times a song has been streamed on a music platform
- **Streaming Platform:** Digital service providing music streaming (e.g., Spotify, Apple Music, KKBOX)
- **Ultimate Song Chart Awards:** Annual music awards by FM903 based on airplay data
- **FM903:** Commercial Radio Hong Kong's popular music radio station
- **Hong Kong Songs:** Songs by Hong Kong-based artists or in Cantonese language representing HK music culture
- **Aggregation:** Combining play count data from multiple platforms into a single total
- **Time Period Snapshot:** Historical record of rankings and play counts at a specific point in time
