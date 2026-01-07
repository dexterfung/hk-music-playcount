# Technical Research: HK Music Playcount Dashboard

**Purpose:** Resolve technical unknowns and document technology decisions  
**Created:** 2025-01-07  
**Status:** Complete

## Decision Summary

| Decision Area | Choice | Status |
|--------------|--------|--------|
| Frontend Framework | Next.js 14 (App Router) | ✅ Confirmed |
| Backend Architecture | Next.js API Routes + Vercel Postgres | ✅ Confirmed |
| Database | PostgreSQL (Vercel Postgres) | ✅ Confirmed |
| ORM | Prisma 5 | ✅ Confirmed |
| Authentication | NextAuth.js v5 | ✅ Confirmed |
| Scheduling | Vercel Cron | ✅ Confirmed |
| Deployment | Vercel (unified platform) | ✅ Confirmed |

## 1. Backend Technology Choice

### Question
User asked: "Is Convex a good choice? What other options would you recommend?"

### Research Findings

**Convex Analysis:**

*Pros:*
- Excellent real-time capabilities
- Built-in reactivity and subscriptions
- Simple deployment model
- Good TypeScript support

*Cons for this use case:*
- Optimized for real-time collaborative apps, not batch data processing
- Scheduled jobs (cron) less natural compared to traditional backend
- Complex aggregation queries (rankings, cross-platform totals) may be challenging
- Free tier limits (1GB storage, 1M function calls/month) could be restrictive with:
  - 10K+ songs × 5 platforms = 50K+ records
  - Weekly collection + daily snapshots + user queries
- Fuzzy matching and deduplication algorithms need custom functions
- Less mature ecosystem for data-intensive operations

### Alternatives Evaluated

#### Option A: Next.js + Vercel Postgres + Vercel Cron ⭐ RECOMMENDED

**Architecture:**
- Next.js API Routes handle all backend logic
- Vercel Postgres (managed PostgreSQL)
- Prisma ORM for type-safe database access
- Vercel Cron for scheduled API collection jobs

**Pros:**
- ✅ Unified Vercel platform (frontend + backend + database + cron)
- ✅ PostgreSQL perfect for complex queries, aggregations, full-text search
- ✅ Generous free tier (256MB storage, good for MVP)
- ✅ Easy scaling path: upgrade Vercel Pro or migrate to Supabase/AWS RDS
- ✅ Mature ecosystem (Prisma, PostgreSQL extensions)
- ✅ Built-in cron scheduling (Vercel Cron)
- ✅ Excellent DX with Prisma + TypeScript

**Cons:**
- ⚠️ Vercel free tier database size limited (256MB)
- ⚠️ Need to manage database migrations
- ⚠️ Cron jobs limited on free tier (12 executions/day)

**Mitigation:**
- 256MB is sufficient for MVP (estimated ~100K song-platform records = ~50MB)
- Prisma migrations are well-documented and automated
- 12 cron executions covers: 5 platforms (Mon-Fri) + 2 daily jobs (snapshots, tasks)
- Upgrade path clear: Vercel Pro ($20/mo) or migrate database to Supabase (500MB free)

#### Option B: Next.js + Supabase (PostgreSQL) + Supabase Edge Functions

**Architecture:**
- Next.js frontend on Vercel
- Supabase PostgreSQL (managed)
- Supabase Edge Functions for cron jobs
- Supabase Auth for curator authentication

**Pros:**
- ✅ More generous free tier (500MB storage, 2GB transfer)
- ✅ Built-in authentication
- ✅ Real-time subscriptions if needed later
- ✅ Excellent PostgreSQL management UI
- ✅ Row-level security (RLS) for fine-grained access control

**Cons:**
- ⚠️ Split deployment (frontend on Vercel, backend on Supabase)
- ⚠️ Edge Functions use Deno (different runtime from Node.js)
- ⚠️ Additional complexity managing two platforms
- ⚠️ Supabase Cron less mature than Vercel Cron

**Use case:** Good fallback if Vercel free tier exceeded

#### Option C: Next.js + Prisma + Railway/Render PostgreSQL

**Architecture:**
- Next.js on Vercel
- PostgreSQL on Railway or Render (separate hosting)
- Vercel Cron or Railway Cron

**Pros:**
- ✅ More control over database configuration
- ✅ Railway free tier (512MB storage)
- ✅ Can use any PostgreSQL extensions

**Cons:**
- ⚠️ Another platform to manage
- ⚠️ Network latency (Vercel → Railway)
- ⚠️ More complex setup

**Use case:** For production scale if Vercel/Supabase limits exceeded

### Decision: Next.js + Vercel Postgres + Vercel Cron

**Rationale:**
1. **Unified platform:** Everything on Vercel simplifies deployment and reduces moving parts
2. **Free tier viability:** 256MB sufficient for MVP with clear upgrade path
3. **Developer experience:** Best-in-class DX with Next.js + Prisma + TypeScript
4. **PostgreSQL power:** Complex queries, aggregations, full-text search are core requirements
5. **Scaling flexibility:** Can upgrade Vercel Pro or migrate database to Supabase later without rewriting application code

## 2. Streaming Platform API Access

### Question
What APIs are available for each platform, and what are the access requirements?

### Research Findings

#### Spotify Web API ✅ Accessible

**Documentation:** https://developer.spotify.com/documentation/web-api

**Access:**
- Free tier available with Spotify Developer account
- OAuth 2.0 authentication required
- Rate limits: ~180 requests/minute per app

**Play Count Data:**
- `GET /v1/tracks/{id}` provides `popularity` score (0-100, algorithmic)
- **⚠️ Issue:** No direct play count exposed; popularity is a relative score
- **Workaround:** Track popularity score over time as proxy; acknowledge limitation

**Search API:**
- `GET /v1/search?q=artist:...&market=HK` filters by market
- Can filter Hong Kong releases

**Recommendation:** Use Spotify API for data collection; document that "popularity score" is used instead of absolute play counts

#### Apple Music API ✅ Accessible

**Documentation:** https://developer.apple.com/documentation/applemusicapi

**Access:**
- Requires Apple Developer account ($99/year)
- JWT-based authentication (MusicKit)
- Rate limits: ~20 requests/second

**Play Count Data:**
- **⚠️ Issue:** Play counts not publicly exposed in API
- Chart data available: `GET /v1/catalog/{storefront}/charts` shows top songs
- **Workaround:** Track chart positions over time; use rank as proxy for popularity

**Search API:**
- Supports Hong Kong storefront (`storefront=hk`)

**Recommendation:** Use chart positions as proxy for play counts; requires $99/year Apple Developer account

#### KKBOX API ⚠️ Limited Documentation

**Documentation:** https://docs-en.kkbox.codes/ (some pages)

**Access:**
- Developer API exists but documentation sparse
- May require partnership or business agreement
- Rate limits unknown

**Play Count Data:**
- Chart data available: `GET /v1.1/charts` returns top songs
- Play counts may not be directly exposed

**Action Required:** Contact KKBOX developer relations to clarify API access and data availability

**Recommendation:** Start with chart data if available; investigate partnership for raw play counts

#### YouTube Music ❌ No Official API

**Documentation:** None (no dedicated YouTube Music API)

**Access:**
- No official API for YouTube Music
- YouTube Data API v3 exists but for videos, not music streams specifically
- Play counts on YouTube videos available via `GET /youtube/v3/videos` but doesn't distinguish music streams from other views

**Alternatives:**
1. **Web scraping** (ethically, respecting robots.txt)
   - Use Puppeteer/Playwright to scrape chart pages
   - High risk of breaking when UI changes
   - May violate terms of service
2. **YouTube Data API as proxy**
   - Track official music video view counts
   - Limited to songs with official videos
   - Doesn't capture pure streaming behavior
3. **Defer to Phase 4**
   - Launch with 4 platforms, add YouTube Music later if access becomes available

**Recommendation:** **Defer YouTube Music to Phase 4**; focus on platforms with APIs (Spotify, Apple Music, KKBOX, MOOV)

#### MOOV (PCCW) ⚠️ Unknown

**Documentation:** Not publicly available

**Access:**
- MOOV is a Hong Kong-specific service by PCCW
- No public developer portal found
- Likely requires business partnership

**Action Required:** Contact PCCW/MOOV to inquire about API access for non-commercial/educational purposes

**Recommendation:** Investigate during Phase 1; consider deferring if API access requires lengthy approval

### Revised Platform Strategy

**Phase 1 (MVP):** Spotify only (confirmed API access)  
**Phase 2:** Add Apple Music (chart data), investigate KKBOX + MOOV partnerships  
**Phase 3:** Integrate KKBOX and/or MOOV if APIs secured  
**Phase 4:** Add YouTube Music if solution found (web scraping as last resort)

**Transparency:** Clearly document on dashboard which platforms use absolute play counts vs. proxy metrics (popularity scores, chart positions)

## 3. Fuzzy Matching Algorithm

### Question
How to implement fuzzy song matching for deduplication across platforms?

### Research Findings

**Requirement:** Match songs that are the same but have metadata variations:
- Spelling: "陳奕迅" vs "陈奕迅" (Traditional vs Simplified Chinese)
- Featuring artists: "Song (feat. X)" vs "Song"
- Punctuation: "Song - Remix" vs "Song (Remix)"
- Whitespace: "Song  Title" vs "Song Title"

**Algorithm Options:**

#### Option A: Levenshtein Distance (Edit Distance) ⭐ RECOMMENDED

**Library:** fuzzball.js (JavaScript port of Python's fuzzywuzzy)

**Approach:**
```typescript
import { ratio, partial_ratio, token_sort_ratio } from 'fuzzball';

function calculateSongSimilarity(songA, songB) {
  // Normalize strings (lowercase, trim, remove special chars)
  const titleScore = token_sort_ratio(songA.title, songB.title);
  const artistScore = token_sort_ratio(songA.artist, songB.artist);
  
  // Weighted average (title more important than artist)
  const confidence = (titleScore * 0.7) + (artistScore * 0.3);
  
  return confidence; // 0-100
}

// Threshold: 85+ = high confidence, 70-84 = review needed, <70 = different songs
```

**Pros:**
- ✅ Well-tested algorithm
- ✅ Handles typos, reorderings, partial matches
- ✅ Fast (O(n*m) but optimized)
- ✅ Adjustable thresholds

**Cons:**
- ⚠️ May struggle with Chinese character variations (Traditional vs Simplified)
- ⚠️ Computationally expensive for large datasets (n^2 comparisons)

**Mitigation:**
- Pre-filter candidates by first letter or release year
- Use PostgreSQL for initial filtering, fuzzy match only within candidates
- Cache match results to avoid recomputation

#### Option B: ISRC Codes (International Standard Recording Code)

**Approach:** Use ISRC codes if available from platform APIs

**Pros:**
- ✅ 100% accurate matching
- ✅ International standard

**Cons:**
- ⚠️ Not all platforms expose ISRC in API responses
- ⚠️ Not all songs have ISRC codes (older catalog)
- ⚠️ Regional variations may have different ISRCs

**Recommendation:** Use ISRC as **primary** matching method when available, fallback to fuzzy matching

#### Option C: Hybrid Approach ⭐ FINAL RECOMMENDATION

**Algorithm:**
1. **Exact ISRC match:** If both songs have ISRC and they match → 100% confidence
2. **Exact title + artist:** Normalized exact match → 95% confidence
3. **Fuzzy matching:** Levenshtein distance with thresholds → 70-90% confidence
4. **Manual review:** Confidence 70-89% → create curation task
5. **Auto-merge:** Confidence 90%+ → auto-merge (with curator review available)

**Implementation:**
```typescript
async function findDuplicateCandidates(newSong: Song) {
  // Step 1: Check ISRC
  if (newSong.isrc) {
    const exactMatch = await prisma.song.findUnique({
      where: { isrc: newSong.isrc }
    });
    if (exactMatch) return { song: exactMatch, confidence: 100 };
  }
  
  // Step 2: Exact normalized match
  const normalized = normalizeSongMetadata(newSong);
  const exactMatch = await prisma.song.findFirst({
    where: {
      titleNormalized: normalized.title,
      artistNormalized: normalized.artist
    }
  });
  if (exactMatch) return { song: exactMatch, confidence: 95 };
  
  // Step 3: Fuzzy matching within candidates
  const candidates = await prisma.song.findMany({
    where: {
      // Pre-filter by release year ±1, or first letter
      releaseYear: { gte: newSong.releaseYear - 1, lte: newSong.releaseYear + 1 }
    }
  });
  
  const fuzzyMatches = candidates.map(candidate => ({
    song: candidate,
    confidence: calculateSongSimilarity(newSong, candidate)
  })).filter(match => match.confidence >= 70)
    .sort((a, b) => b.confidence - a.confidence);
  
  return fuzzyMatches[0] || null; // Return best match or null
}
```

### Decision: Hybrid ISRC + Fuzzy Matching with Manual Review

**Rationale:**
- Leverages ISRC when available for perfect matching
- Falls back to fuzzy matching for robustness
- Manual curator review for medium-confidence matches ensures accuracy
- Balances automation with data quality

## 4. Hong Kong Song Classification

### Question
How to programmatically determine if a song is "Hong Kong music"?

### Criteria (from spec clarifications)

A song is classified as "Hong Kong music" if it meets ANY of:
1. **Artist Origin:** Primary artist is Hong Kong-based
2. **Language:** Sung in Cantonese
3. **Record Label:** Released by Hong Kong record label
4. **Song Origin:** Composed or first released in Hong Kong

### Implementation Strategy

**Database Fields:**
```typescript
model Song {
  // ... other fields
  isHongKongMusic Boolean @default(false)
  hkClassificationReason String? // "artist_origin" | "cantonese" | "hk_label" | "manual"
  classificationConfidence Int? // 0-100
}

model Artist {
  // ... other fields
  originCountry String?
  originCity String?
  isHongKongBased Boolean @default(false)
}
```

**Classification Logic:**
```typescript
function classifyAsHongKongMusic(song: Song, artists: Artist[]): Classification {
  const reasons = [];
  let confidence = 0;
  
  // Check 1: Artist origin
  if (artists.some(a => a.isHongKongBased)) {
    reasons.push('artist_origin');
    confidence += 40;
  }
  
  // Check 2: Language is Cantonese
  if (song.language === 'Cantonese') {
    reasons.push('cantonese');
    confidence += 35;
  }
  
  // Check 3: Record label (if available from API)
  if (song.recordLabel && HK_LABELS.includes(song.recordLabel)) {
    reasons.push('hk_label');
    confidence += 25;
  }
  
  // Classification: confidence >= 35 → likely HK music
  return {
    isHongKongMusic: confidence >= 35,
    reasons,
    confidence
  };
}

// Known HK labels (curated list)
const HK_LABELS = [
  'Universal Music Hong Kong',
  'Sony Music Hong Kong',
  'Warner Music Hong Kong',
  '英皇娛樂', // Emperor Entertainment Group
  '寰亞唱片', // Media Asia Music
  // ... expand with research
];
```

**Manual Override:** Curators can manually classify songs that don't meet automatic criteria but are culturally Hong Kong music

### Decision: Multi-criteria Automatic Classification + Manual Override

**Rationale:**
- Catches most HK music through artist origin and language
- Record label adds precision for edge cases
- Manual override allows curators to handle cultural nuances
- Confidence scores help prioritize curation tasks

## 5. Full-Text Search Implementation

### Question
How to implement fast, fuzzy search for song titles and artist names?

### PostgreSQL Full-Text Search Options

#### Option A: Built-in pg_trgm (Trigram) Extension ⭐ RECOMMENDED

**Approach:**
```sql
-- Enable extension
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- Create GIN index on search fields
CREATE INDEX song_search_idx ON songs USING GIN (
  (title || ' ' || artist) gin_trgm_ops
);

-- Query with similarity threshold
SELECT *, 
  similarity(title || ' ' || artist, 'search query') AS rank
FROM songs
WHERE (title || ' ' || artist) % 'search query'  -- % is similarity operator
ORDER BY rank DESC
LIMIT 10;
```

**Pros:**
- ✅ Built into PostgreSQL (Vercel Postgres supports extensions)
- ✅ Handles typos and partial matches
- ✅ Fast with GIN indexes
- ✅ Works well with Chinese characters

**Cons:**
- ⚠️ Requires PostgreSQL extension (check Vercel Postgres support)

**Prisma Integration:**
```typescript
// In Prisma raw query
const results = await prisma.$queryRaw`
  SELECT id, title, artist, 
    similarity(title || ' ' || artist, ${query}) as rank
  FROM "Song"
  WHERE (title || ' ' || artist) % ${query}
  ORDER BY rank DESC
  LIMIT 10
`;
```

#### Option B: PostgreSQL Built-in tsvector (Full-Text Search)

**Approach:**
```sql
-- Add tsvector column
ALTER TABLE songs ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(artist, ''))
  ) STORED;

-- Create GIN index
CREATE INDEX song_search_vector_idx ON songs USING GIN (search_vector);

-- Query
SELECT * FROM songs
WHERE search_vector @@ to_tsquery('english', 'search & query')
ORDER BY ts_rank(search_vector, to_tsquery('english', 'search & query')) DESC;
```

**Pros:**
- ✅ Native PostgreSQL feature
- ✅ Language-aware tokenization
- ✅ Ranking built-in

**Cons:**
- ⚠️ English-focused (less ideal for Chinese)
- ⚠️ Less fuzzy than trigrams (exact token matching)

### Decision: pg_trgm (Trigram) for Fuzzy Search

**Rationale:**
- Better handles Chinese characters (no tokenization issues)
- Fuzzy matching essential for typo tolerance
- Faster for autocomplete use cases
- Simpler implementation with Prisma raw queries

**Fallback:** If Vercel Postgres doesn't support pg_trgm extension, use client-side fuzzy search with fuse.js for autocomplete (less ideal but workable)

## 6. Cron Job Scheduling

### Question
How to schedule weekly API collection jobs on Vercel?

### Vercel Cron Configuration

**File:** `vercel.json`
```json
{
  "crons": [
    {
      "path": "/api/cron/collect-kkbox",
      "schedule": "0 2 * * 1"
    },
    {
      "path": "/api/cron/collect-spotify",
      "schedule": "0 2 * * 2"
    },
    {
      "path": "/api/cron/collect-moov",
      "schedule": "0 2 * * 3"
    },
    {
      "path": "/api/cron/collect-apple-music",
      "schedule": "0 2 * * 4"
    },
    {
      "path": "/api/cron/collect-youtube-music",
      "schedule": "0 2 * * 5"
    },
    {
      "path": "/api/cron/generate-snapshots",
      "schedule": "0 3 * * *"
    },
    {
      "path": "/api/cron/generate-tasks",
      "schedule": "0 4 * * *"
    }
  ]
}
```

**Cron Syntax:** `minute hour day-of-month month day-of-week`
- `0 2 * * 1` = Monday at 2:00 AM UTC
- `0 3 * * *` = Every day at 3:00 AM UTC

**Free Tier Limits:**
- 12 cron executions per day
- Current plan: 5 weekly + 2 daily = 7 per day ✅ Within limit

**Security:** Add verification token to prevent unauthorized cron execution:
```typescript
// /api/cron/collect-kkbox/route.ts
export async function POST(request: Request) {
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return new Response('Unauthorized', { status: 401 });
  }
  // ... collection logic
}
```

### Decision: Vercel Cron with staggered schedule

**Rationale:**
- Built-in, no external services needed
- Free tier sufficient for planned schedule
- Simple configuration in vercel.json
- Automatic retries on Vercel platform

## 7. Authentication for Curator Interface

### Question
How to implement authentication for the curator-only interface?

### NextAuth.js v5 (Auth.js) ⭐ RECOMMENDED

**Setup:**
```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from "next-auth";
import CredentialsProvider from "next-auth/providers/credentials";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { prisma } from "@/lib/prisma";

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    CredentialsProvider({
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" }
      },
      async authorize(credentials) {
        // Verify credentials against database
        const user = await prisma.user.findUnique({
          where: { email: credentials.email }
        });
        
        if (user && await verifyPassword(credentials.password, user.passwordHash)) {
          return { id: user.id, email: user.email, role: user.role };
        }
        return null;
      }
    })
  ],
  pages: {
    signIn: "/curator/login"
  },
  callbacks: {
    async session({ session, token }) {
      session.user.role = token.role;
      return session;
    }
  }
});

// Protect curator routes
export { auth as middleware } from "@/auth";
export const config = {
  matcher: ["/curator/:path*", "/api/curator/:path*"]
};
```

**Pros:**
- ✅ Industry standard for Next.js
- ✅ Prisma adapter for database sessions
- ✅ Flexible providers (credentials, Google, GitHub)
- ✅ Built-in CSRF protection
- ✅ TypeScript support

**Initial Curator Setup:**
```typescript
// scripts/create-curator.ts
async function createCurator(email: string, password: string) {
  const passwordHash = await bcrypt.hash(password, 10);
  await prisma.user.create({
    data: {
      email,
      passwordHash,
      role: 'CURATOR'
    }
  });
}

// Run: npx tsx scripts/create-curator.ts admin@example.com password123
```

### Decision: NextAuth.js with Credentials Provider

**Rationale:**
- Simple initial setup (email + password)
- Can add OAuth providers later (Google, GitHub) if needed
- Integrates seamlessly with Prisma
- Built-in session management

## Technology Stack Summary

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend** | Next.js 14 App Router | RSC, performance, Vercel optimization |
| **UI Components** | shadcn/ui + Tailwind | Accessible, customizable, modern |
| **Backend** | Next.js API Routes | Unified deployment, serverless scalability |
| **Database** | PostgreSQL (Vercel Postgres) | Complex queries, full-text search, proven at scale |
| **ORM** | Prisma 5 | Type safety, migrations, excellent DX |
| **Authentication** | NextAuth.js v5 | Standard for Next.js, flexible, secure |
| **Scheduling** | Vercel Cron | Built-in, simple config, free tier adequate |
| **Search** | PostgreSQL pg_trgm | Fuzzy matching, fast, handles Chinese |
| **Fuzzy Matching** | fuzzball.js | Levenshtein distance, adjustable thresholds |
| **Charts** | Recharts | React-native, customizable, responsive |
| **Error Tracking** | Sentry | Industry standard, great Next.js integration |
| **Testing** | Vitest + Playwright | Fast, modern, full coverage |

## Next Steps

1. ✅ Technology stack decisions complete
2. → Proceed to `data-model.md` for database schema design
3. → Generate API contracts in `/contracts/` directory
4. → Create `quickstart.md` for developer onboarding
5. → Begin Phase 1 implementation

---

**Research Status:** ✅ Complete  
**Blockers:** API access for KKBOX, MOOV, YouTube Music (investigate during Phase 1)  
**Risk Level:** Low (clear fallbacks and alternatives documented)

