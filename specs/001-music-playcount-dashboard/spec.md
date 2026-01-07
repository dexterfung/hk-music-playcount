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
  - Title
  - Artist(s) (can be multiple)
  - Album
  - Release Date
  - Genre(s)
  - Language (Cantonese, Mandarin, English, etc.)
  - Total Play Count (aggregated)
  - Platform-specific Play Counts (map of platform → count)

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

### Time Period Snapshot

- **Attributes:**
  - Snapshot ID
  - Period Type (monthly, yearly, all-time)
  - Period Label (e.g., "2024", "2024-12")
  - Song Rankings (ordered list of Song IDs with play counts)
  - Artist Rankings (ordered list of Artist IDs with aggregated counts)
  - Snapshot Date

### Relationships

- One Artist has many Songs (many-to-many, as songs can have multiple artists)
- One Song has many Platform Play Counts (one per platform)
- Time Period Snapshots reference Songs and Artists at specific time points

## Success Criteria

The HK Music Playcount Dashboard will be considered successful when:

1. **Data Completeness**: Dashboard displays play count data from all 5 target streaming platforms (KKBOX, Spotify, MOOV, Apple Music, YouTube Music)
2. **Data Freshness**: Play count data is updated at least weekly with last-update timestamp visible to users
3. **User Engagement**: Users can complete any of the 5 primary scenarios in under 2 minutes
4. **Performance**: Dashboard initial load completes within 3 seconds on standard broadband connection
5. **Search Speed**: Search results appear within 1 second of query input
6. **Mobile Usability**: Dashboard is fully functional on mobile devices with screen widths down to 375px
7. **Historical Coverage**: At least 12 months of historical data available for trend analysis
8. **Ranking Accuracy**: Song and artist rankings accurately reflect aggregated play counts with no calculation errors
9. **Transparency**: Data sources and update frequency clearly documented and visible to users
10. **Accessibility**: Dashboard meets WCAG 2.1 Level AA accessibility standards

## Assumptions

1. **Data Access**: Play count data will be collected using official streaming platform APIs where available, requiring API access agreements and compliance with platform terms of service
2. **Platform Coverage**: Initial release will include at least 5 streaming platforms: KKBOX, Spotify, MOOV, Apple Music, and YouTube Music, covering both Hong Kong-specific and global platforms
3. **Hong Kong Music Scope**: "Hong Kong songs" will be defined primarily by artist origin (Hong Kong-based artists) and secondarily by language (Cantonese) and record label
4. **Update Frequency**: Weekly data updates will provide sufficient freshness for user needs without overloading data sources or hitting API rate limits
5. **Public Access**: Dashboard will be publicly accessible without requiring user authentication (read-only)
6. **Data Retention**: Historical data will be retained indefinitely to support long-term trend analysis
7. **Award Alignment**: Play count data will align with FM903 award calendar (annual awards typically cover January-December period)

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
4. **Data Collection Failure:** Display cached data with clear notice about data freshness issues
5. **Complete Failure:** Serve static landing page explaining the issue and estimated restoration time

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
- Search functionality returning correct filtered results
- Time period selector updating displayed rankings
- Platform comparison view aggregating data correctly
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

- Verify no duplicate songs in rankings
- Validate play count totals match sum of platform counts
- Confirm artist aggregations include all songs by that artist
- Check for missing or null data in required fields
- Validate date ranges and time period boundaries

## Monitoring & Observability

### Key Metrics

- **Data Freshness:** Time since last successful data update per platform (threshold: < 7 days)
- **Dashboard Load Time:** P95 page load time (threshold: < 3 seconds)
- **Search Response Time:** P95 search query response (threshold: < 1 second)
- **Data Collection Success Rate:** Percentage of successful data fetches per platform (threshold: > 95%)
- **User Traffic:** Daily active users and page views
- **Error Rate:** Application errors per 1000 requests (threshold: < 5)
- **Query Performance:** Database query execution time (threshold: < 500ms)

### Alerts

- Data update failure for any platform lasting > 24 hours
- Dashboard response time exceeds 5 seconds for > 5 minutes
- Error rate exceeds 10 per 1000 requests
- Database connection failures
- Disk space usage exceeds 80% capacity

### Logging

- Data collection job start/completion with record counts
- Search queries (anonymized) for analytics and optimization
- User navigation patterns (page views, time period changes)
- API rate limit hits (if applicable)
- Data validation warnings and errors
- Performance bottlenecks in data processing

## Security Considerations

- **Data Source Authentication:** Securely store any API keys or credentials for streaming platforms using environment variables or secret management
- **Rate Limiting:** Implement rate limiting on search and filter queries to prevent abuse (e.g., 100 requests per minute per IP)
- **Input Sanitization:** All search inputs must be sanitized to prevent injection attacks
- **HTTPS Only:** All traffic must use HTTPS encryption
- **No PII Collection:** Avoid collecting personally identifiable information unless absolutely necessary; implement cookie consent if tracking analytics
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
