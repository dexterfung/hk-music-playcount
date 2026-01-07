# Data Model: HK Music Playcount Dashboard

**Purpose:** Define database schema and entity relationships  
**Created:** 2025-01-07  
**ORM:** Prisma 5  
**Database:** PostgreSQL (Vercel Postgres)

## Entity Relationship Diagram

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Artist    │◄────┐   │ SongArtist   │   ┌────►│    Song     │
│             │     └───│  (Join)      │───┘     │             │
│ - id        │         │              │         │ - id        │
│ - name      │         │ - songId     │         │ - title     │
│ - nameEn    │         │ - artistId   │         │ - isrc      │
│ - nameCn    │         │ - isPrimary  │         │ - language  │
│ - isHKBased │         └──────────────┘         │ - genre     │
└─────────────┘                                   │ - isHKMusic │
                                                   └─────────────┘
                                                         │
                                                         │ 1:N
                                                         ▼
                                              ┌──────────────────────┐
                                              │ PlatformPlayCount    │
                                              │                      │
                                              │ - id                 │
                                              │ - songId             │
                                              │ - platform           │
                                              │ - playCount          │
                                              │ - lastUpdated        │
                                              │ - status             │
                                              └──────────────────────┘

┌─────────────────────┐          ┌──────────────────┐
│ TimePeriodSnapshot  │          │  CurationTask    │
│                     │          │                  │
│ - id                │          │ - id             │
│ - periodType        │          │ - type           │
│ - periodLabel       │          │ - priority       │
│ - snapshotDate      │          │ - status         │
│ - songRankings      │          │ - relatedSongIds │
│ - artistRankings    │          │ - assignedTo     │
└─────────────────────┘          │ - completedAt    │
                                  └──────────────────┘
                                           │
                                           │ N:1
                                           ▼
                                    ┌─────────────┐
                                    │    User     │
                                    │             │
                                    │ - id        │
                                    │ - email     │
                                    │ - role      │
                                    └─────────────┘

┌──────────────────────┐
│   CollectionLog      │
│                      │
│ - id                 │
│ - platform           │
│ - status             │
│ - recordsCollected   │
│ - errorMessage       │
│ - retryCount         │
│ - scheduledAt        │
│ - completedAt        │
└──────────────────────┘
```

## Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ============================================================================
// CORE ENTITIES
// ============================================================================

model Song {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // Basic metadata
  title             String
  titleNormalized   String  // Lowercase, trimmed, special chars removed for matching
  titleEn           String? // English title if available
  titleCn           String? // Chinese title (Traditional)
  album             String?
  releaseDate       DateTime?
  releaseYear       Int?
  durationMs        Int? // Duration in milliseconds
  isrc              String? @unique // International Standard Recording Code

  // Classification
  language                  String? // Cantonese, Mandarin, English, Mixed, Instrumental
  genre                     String[] // Can have multiple genres
  genreNormalized           String? // Primary genre from standard taxonomy
  isHongKongMusic           Boolean @default(false)
  hkClassificationReason    String? // artist_origin | cantonese | hk_label | manual
  hkClassificationConfidence Int? // 0-100

  // Platform metadata (preserved from APIs)
  platformGenres   Json? // {"spotify": ["Pop"], "kkbox": ["流行"]}
  platformLanguages Json? // {"spotify": "zh", "apple_music": "yue"}

  // Aggregated data
  totalPlayCount Int @default(0) // Sum of all platform play counts
  lastPlayCountUpdate DateTime? // When play counts were last refreshed

  // Deduplication
  deduplicationStatus String @default("pending") // pending | verified | flagged
  lastReviewedAt      DateTime?
  lastReviewedBy      String? // User ID of curator who last reviewed

  // Relationships
  artists          SongArtist[] // Many-to-many through join table
  platformPlayCounts PlatformPlayCount[]
  curationTasks    CurationTask[]

  // Indexes
  @@index([titleNormalized])
  @@index([isHongKongMusic])
  @@index([totalPlayCount(sort: Desc)])
  @@index([releaseYear])
  @@index([lastPlayCountUpdate])
}

model Artist {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // Names
  name           String // Display name (English or Chinese as appropriate)
  nameNormalized String // Normalized for matching
  nameEn         String? // English name
  nameCn         String? // Chinese name (Traditional)
  nameAltSpellings String[] // Alternative spellings for matching

  // Metadata
  originCountry    String? // e.g., "Hong Kong", "China", "Taiwan"
  originCity       String? // e.g., "Hong Kong", "Guangzhou"
  isHongKongBased  Boolean @default(false)
  activeYears      String? // e.g., "2010-present"
  biography        String? // Optional bio text
  imageUrl         String? // Profile image URL

  // Aggregated data
  totalPlayCount Int @default(0) // Sum of all songs by this artist
  songCount      Int @default(0) // Number of songs
  lastUpdated    DateTime?

  // Relationships
  songs SongArtist[] // Many-to-many through join table

  // Indexes
  @@index([nameNormalized])
  @@index([isHongKongBased])
  @@index([totalPlayCount(sort: Desc)])
}

model SongArtist {
  id String @id @default(cuid())

  songId   String
  artistId String

  isPrimary Boolean @default(false) // Is this the primary/lead artist?
  position  Int @default(0) // Order of artist credit (0 = first)

  song   Song   @relation(fields: [songId], references: [id], onDelete: Cascade)
  artist Artist @relation(fields: [artistId], references: [id], onDelete: Cascade)

  @@unique([songId, artistId])
  @@index([songId])
  @@index([artistId])
}

// ============================================================================
// PLATFORM PLAY COUNTS
// ============================================================================

model PlatformPlayCount {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  songId   String
  platform String // kkbox | spotify | moov | apple_music | youtube_music

  // Play count data
  playCount         Int // Actual play count or proxy metric (popularity score, chart position)
  playCountType     String @default("absolute") // absolute | popularity_score | chart_position
  lastUpdated       DateTime
  dataSourceStatus  String @default("active") // active | stale | error

  // Platform-specific IDs
  platformSongId String // Song ID on the platform (e.g., Spotify track ID)
  platformUrl    String? // Deep link to song on platform

  // Retry logic
  retryCount       Int @default(0)
  lastErrorMessage String?
  nextRetryAt      DateTime?

  // Relationships
  song Song @relation(fields: [songId], references: [id], onDelete: Cascade)

  @@unique([songId, platform]) // One play count record per song per platform
  @@index([platform])
  @@index([lastUpdated])
  @@index([dataSourceStatus])
}

// ============================================================================
// HISTORICAL SNAPSHOTS
// ============================================================================

model TimePeriodSnapshot {
  id           String   @id @default(cuid())
  createdAt    DateTime @default(now())
  snapshotDate DateTime @default(now())

  periodType  String // monthly | yearly | all_time
  periodLabel String // e.g., "2024", "2024-12", "all-time"

  // Rankings (stored as JSON for flexibility)
  songRankings   Json // [{ songId, rank, playCount }, ...]
  artistRankings Json // [{ artistId, rank, totalPlayCount }, ...]

  // Metadata
  totalSongs   Int
  totalArtists Int
  totalPlays   Int

  @@unique([periodType, periodLabel])
  @@index([periodType])
  @@index([snapshotDate(sort: Desc)])
}

// ============================================================================
// CURATION WORKFLOW
// ============================================================================

model CurationTask {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  taskType String // deduplication | genre_review | language_review | new_song_verification
  priority String @default("medium") // high | medium | low
  status   String @default("pending") // pending | claimed | in_progress | completed | rejected

  // Related data
  relatedSongIds       String[] // Songs involved in this task
  autoGeneratedSuggestions Json? // Fuzzy match results, classification conflicts, etc.

  // Assignment
  assignedToId String? // User ID of curator who claimed this task
  claimedAt    DateTime?
  completedAt  DateTime?

  // Decision
  decision     String? // merge | keep_separate | normalize | flag_for_senior
  curatorNotes String? // Curator's reasoning for the decision
  changesApplied Json? // Record of what was changed

  // Relationships
  assignedTo User? @relation(fields: [assignedToId], references: [id])

  @@index([status])
  @@index([taskType])
  @@index([priority])
  @@index([assignedToId])
  @@index([createdAt(sort: Desc)])
}

// ============================================================================
// DATA COLLECTION LOGS
// ============================================================================

model CollectionLog {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())

  platform String // kkbox | spotify | moov | apple_music | youtube_music
  status   String // success | partial | failure

  // Timing
  scheduledAt DateTime
  startedAt   DateTime?
  completedAt DateTime?
  durationMs  Int? // Duration in milliseconds

  // Results
  recordsCollected  Int @default(0) // Number of songs collected
  recordsUpdated    Int @default(0) // Existing songs updated
  recordsCreated    Int @default(0) // New songs created
  recordsSkipped    Int @default(0) // Songs skipped (errors, validation failures)

  // Error tracking
  errorMessage String?
  errorDetails Json? // Stack trace, API response, etc.
  retryCount   Int @default(0)

  // API metrics
  apiCallsMade      Int? // Number of API requests
  apiRateLimitHits  Int? @default(0)
  apiResponseTimeMs Int? // Average response time

  @@index([platform])
  @@index([status])
  @@index([scheduledAt(sort: Desc)])
  @@index([createdAt(sort: Desc)])
}

// ============================================================================
// AUTHENTICATION
// ============================================================================

model User {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  email        String  @unique
  passwordHash String
  role         String @default("CURATOR") // ADMIN | CURATOR

  // Profile
  name      String?
  avatarUrl String?

  // Authentication (NextAuth)
  emailVerified DateTime?
  sessions      Session[]
  accounts      Account[]

  // Relationships
  curationTasks CurationTask[]

  @@index([email])
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String?
  access_token      String?
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String?
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
}
```

## Entity Descriptions

### Song
**Purpose:** Canonical representation of a unique song, aggregating data from multiple platforms.

**Key Fields:**
- `titleNormalized`: Lowercase, trimmed version for fuzzy matching
- `isrc`: International Standard Recording Code for perfect cross-platform matching
- `isHongKongMusic`: Boolean flag for filtering HK songs
- `deduplicationStatus`: Tracks manual review status (pending/verified/flagged)
- `platformGenres/platformLanguages`: Preserves original platform metadata in JSON

**Validation Rules:**
- `title` required, max 500 chars
- `titleNormalized` auto-generated on create/update
- `isHongKongMusic` set by classification algorithm or manual curator override
- `totalPlayCount` updated via aggregation from `PlatformPlayCount` records

### Artist
**Purpose:** Represents a music artist or band, supporting multiple name variants.

**Key Fields:**
- `nameNormalized`: For matching across platforms (handles case, spacing differences)
- `nameAltSpellings`: Array of alternative spellings (Traditional/Simplified Chinese, English variations)
- `isHongKongBased`: Primary flag for HK music classification
- `totalPlayCount`: Aggregated from all songs by this artist

**Many-to-Many with Song:**
- Songs can have multiple artists (collaborations, featured artists)
- `SongArtist` join table tracks `isPrimary` (lead vs. featured) and `position` (credit order)

### PlatformPlayCount
**Purpose:** Stores platform-specific play count data with staleness tracking.

**Key Fields:**
- `playCountType`: Distinguishes absolute counts from proxy metrics (popularity score, chart position)
- `dataSourceStatus`: active (fresh) | stale (> 7 days) | error (collection failed)
- `retryCount` & `nextRetryAt`: Exponential backoff retry logic
- `platformSongId`: Platform's internal ID for API queries

**Unique Constraint:** One record per `(songId, platform)` pair

### TimePeriodSnapshot
**Purpose:** Historical rankings for time-based queries (monthly, yearly, all-time).

**Key Fields:**
- `periodType` + `periodLabel`: Composite key (e.g., "monthly" + "2024-12")
- `songRankings` & `artistRankings`: JSON arrays of `[{ id, rank, playCount }]` for fast queries
- Generated daily at 3 AM UTC via cron job

**Why JSON instead of relations:**
- Snapshots are immutable historical records
- JSON is more performant for rank-ordered lists
- Avoids complex join queries for historical data

### CurationTask
**Purpose:** Work queue for manual data quality tasks.

**Key Fields:**
- `taskType`: deduplication | genre_review | language_review | new_song_verification
- `status`: pending → claimed → in_progress → completed (or rejected)
- `autoGeneratedSuggestions`: JSON with fuzzy match results, confidence scores, conflicts
- `assignedToId`: Locks task to specific curator (prevents duplicate work)

**Workflow:**
1. Auto-generated after data collection (e.g., new song detected)
2. Curator claims task (sets `assignedToId` + `claimedAt`)
3. Curator makes decision, records in `decision` + `curatorNotes`
4. Task marked `completed`, changes applied to Song/Artist records

### CollectionLog
**Purpose:** Audit trail for API data collection jobs.

**Key Fields:**
- `platform` + `scheduledAt`: Identifies which collection run
- `status`: success | partial | failure
- `recordsCollected/Updated/Created/Skipped`: Detailed metrics
- `errorMessage` + `errorDetails`: Debugging info for failures

**Used for:**
- Monitoring data freshness (alert if no successful collection > 24 hours)
- Debugging API integration issues
- Performance tracking (`durationMs`, `apiResponseTimeMs`)

### User
**Purpose:** Curator accounts for authentication.

**Key Fields:**
- `email` + `passwordHash`: Credentials authentication
- `role`: ADMIN (can create curators) | CURATOR (data quality only)
- Integrated with NextAuth via `Session` and `Account` tables

## Indexes

**Performance-critical indexes:**
```sql
-- Song queries
CREATE INDEX idx_song_title_normalized ON "Song"(title_normalized);
CREATE INDEX idx_song_is_hk_music ON "Song"(is_hong_kong_music);
CREATE INDEX idx_song_total_play_count_desc ON "Song"(total_play_count DESC);
CREATE INDEX idx_song_release_year ON "Song"(release_year);

-- Artist queries
CREATE INDEX idx_artist_name_normalized ON "Artist"(name_normalized);
CREATE INDEX idx_artist_is_hk_based ON "Artist"(is_hong_kong_based);
CREATE INDEX idx_artist_total_play_count_desc ON "Artist"(total_play_count DESC);

-- PlatformPlayCount queries
CREATE INDEX idx_platform_play_count_platform ON "PlatformPlayCount"(platform);
CREATE INDEX idx_platform_play_count_last_updated ON "PlatformPlayCount"(last_updated);
CREATE INDEX idx_platform_play_count_status ON "PlatformPlayCount"(data_source_status);

-- Curation task queue
CREATE INDEX idx_curation_task_status ON "CurationTask"(status);
CREATE INDEX idx_curation_task_priority ON "CurationTask"(priority);
CREATE INDEX idx_curation_task_created_desc ON "CurationTask"(created_at DESC);

-- Full-text search (if using pg_trgm)
CREATE INDEX idx_song_search_trgm ON "Song" USING GIN (
  (title_normalized || ' ' || COALESCE(artist_names, '')) gin_trgm_ops
);
```

## Migrations

**Initial migration:**
```bash
npx prisma migrate dev --name init
```

**Migration workflow:**
1. Edit `schema.prisma`
2. Run `npx prisma migrate dev --name descriptive_name`
3. Prisma generates SQL migration in `prisma/migrations/`
4. Review migration SQL, test on local database
5. Commit migration files to git
6. Deploy: Vercel auto-runs migrations on deploy

**Seed data:**
```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();

async function main() {
  // Create admin user
  await prisma.user.create({
    data: {
      email: 'admin@hkmusicplaycount.com',
      passwordHash: await bcrypt.hash('changeme', 10),
      role: 'ADMIN',
      name: 'Admin User'
    }
  });

  // Seed known HK labels, genres, etc.
  // ...
}

main();
```

Run seed: `npx prisma db seed`

## Prisma Client Usage Examples

```typescript
// Get top 50 songs for current year
const topSongs = await prisma.song.findMany({
  where: {
    isHongKongMusic: true,
    releaseYear: new Date().getFullYear()
  },
  orderBy: { totalPlayCount: 'desc' },
  take: 50,
  include: {
    artists: {
      include: { artist: true }
    },
    platformPlayCounts: true
  }
});

// Claim curation task
const task = await prisma.curationTask.update({
  where: { id: taskId },
  data: {
    status: 'claimed',
    assignedToId: curatorId,
    claimedAt: new Date()
  }
});

// Update play count from API
await prisma.platformPlayCount.upsert({
  where: {
    songId_platform: {
      songId: song.id,
      platform: 'spotify'
    }
  },
  update: {
    playCount: newCount,
    lastUpdated: new Date(),
    dataSourceStatus: 'active'
  },
  create: {
    songId: song.id,
    platform: 'spotify',
    playCount: newCount,
    platformSongId: spotifyTrackId,
    playCountType: 'popularity_score'
  }
});

// Generate snapshot
await prisma.timePeriodSnapshot.create({
  data: {
    periodType: 'yearly',
    periodLabel: '2024',
    snapshotDate: new Date(),
    songRankings: topSongsData,
    artistRankings: topArtistsData,
    totalSongs: totalCount,
    totalArtists: artistCount,
    totalPlays: aggregateCount
  }
});
```

## Database Size Estimation

**MVP (Phase 1-2):**
- Songs: 10,000 records × 2KB ≈ 20MB
- Artists: 2,000 records × 1KB ≈ 2MB
- PlatformPlayCounts: 10,000 songs × 5 platforms = 50,000 records × 0.5KB ≈ 25MB
- Snapshots: 12 months × 2KB ≈ 0.024MB
- Logs: 365 days × 7 logs/day × 1KB ≈ 2.5MB
- **Total: ~50MB** ✅ Well within Vercel Postgres free tier (256MB)

**Production (1 year):**
- Songs: 50,000 × 2KB = 100MB
- PlatformPlayCounts: 50,000 × 5 × 0.5KB = 125MB
- Snapshots: 12 months × 10KB = 0.12MB
- Logs: 365 × 7 × 1KB = 2.5MB
- **Total: ~228MB** ✅ Still within free tier

**Scaling path:** If > 256MB, upgrade to Vercel Pro or migrate to Supabase (500MB free)

---

**Data Model Status:** ✅ Complete  
**Next Step:** Generate API contracts (`/contracts/` directory)  
**Prisma Version:** 5.x

