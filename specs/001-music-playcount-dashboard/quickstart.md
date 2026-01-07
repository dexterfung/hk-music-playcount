# Developer Quickstart Guide

**Project:** HK Music Playcount Dashboard  
**Stack:** Next.js 14 + PostgreSQL + Prisma + Vercel  
**Estimated Setup Time:** 30 minutes

## Prerequisites

Before you begin, ensure you have:
- **Node.js** 18+ installed (`node --version`)
- **pnpm** package manager (`npm install -g pnpm`)
- **Git** configured
- **VS Code** or preferred editor
- **Vercel account** (free tier)
- **GitHub account**

## Quick Start (5 minutes to local dev)

```bash
# 1. Clone repository
git clone https://github.com/your-org/hk-music-playcount.git
cd hk-music-playcount

# 2. Install dependencies
pnpm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your database URL (see below)

# 4. Initialize database
pnpm prisma generate
pnpm prisma migrate dev --name init
pnpm prisma db seed

# 5. Run development server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Detailed Setup

### 1. Project Initialization

```bash
# Create Next.js project
npx create-next-app@latest hk-music-playcount \
  --typescript \
  --tailwind \
  --app \
  --src-dir false \
  --import-alias "@/*" \
  --use-pnpm

cd hk-music-playcount

# Install additional dependencies
pnpm add @prisma/client @auth/prisma-adapter next-auth@beta
pnpm add -D prisma
pnpm add zod react-hook-form @hookform/resolvers
pnpm add recharts date-fns
pnpm add fuzzball axios
pnpm add winston

# Install UI components (shadcn/ui)
pnpm dlx shadcn-ui@latest init
# Follow prompts: Yes, TypeScript, Tailwind, app directory
```

### 2. Database Setup

**Option A: Vercel Postgres (Recommended for MVP)**

```bash
# Install Vercel CLI
pnpm add -g vercel

# Login to Vercel
vercel login

# Link project
vercel link

# Create Postgres database
vercel postgres create hk-music-db

# Get connection string
vercel env pull .env.local
```

**Option B: Local PostgreSQL (Development)**

```bash
# Install PostgreSQL locally
# macOS: brew install postgresql@15
# Ubuntu: sudo apt install postgresql

# Create database
createdb hk_music_playcount

# Set DATABASE_URL in .env.local
echo 'DATABASE_URL="postgresql://localhost:5432/hk_music_playcount"' > .env.local
```

### 3. Prisma Configuration

```bash
# Initialize Prisma
npx prisma init

# Copy schema from data-model.md to prisma/schema.prisma
# (Schema already defined in specs/001-music-playcount-dashboard/data-model.md)

# Generate Prisma Client
npx prisma generate

# Run migrations
npx prisma migrate dev --name init

# Open Prisma Studio to view database
npx prisma studio
```

### 4. Environment Variables

Create `.env.local` with the following:

```bash
# Database
DATABASE_URL="postgresql://user:password@host:5432/database"

# NextAuth (generate secret: openssl rand -base64 32)
NEXTAUTH_SECRET="your-secret-key-here"
NEXTAUTH_URL="http://localhost:3000"

# Platform API Keys (add as you obtain them)
KKBOX_API_KEY="your-kkbox-key"
KKBOX_API_SECRET="your-kkbox-secret"

SPOTIFY_CLIENT_ID="your-spotify-client-id"
SPOTIFY_CLIENT_SECRET="your-spotify-client-secret"

APPLE_MUSIC_TEAM_ID="your-apple-team-id"
APPLE_MUSIC_KEY_ID="your-apple-key-id"
APPLE_MUSIC_PRIVATE_KEY="your-apple-private-key"

# Vercel Cron Secret (for securing cron endpoints)
CRON_SECRET="your-cron-secret"

# Error Tracking (optional)
SENTRY_DSN="your-sentry-dsn"
```

### 5. Seed Database

Create `prisma/seed.ts`:

```typescript
import { PrismaClient } from '@prisma/client';
import bcrypt from 'bcrypt';

const prisma = new PrismaClient();

async function main() {
  // Create admin user
  const adminPassword = await bcrypt.hash('admin123', 10);
  const admin = await prisma.user.upsert({
    where: { email: 'admin@hkmusicplaycount.com' },
    update: {},
    create: {
      email: 'admin@hkmusicplaycount.com',
      passwordHash: adminPassword,
      role: 'ADMIN',
      name: 'Admin User'
    }
  });

  console.log('✅ Admin user created:', admin.email);

  // Add more seed data (sample songs, artists) if needed for development
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

Add to `package.json`:
```json
{
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

Run seed:
```bash
pnpm add -D tsx
pnpm prisma db seed
```

### 6. Project Structure

```
hk-music-playcount/
├── app/                      # Next.js App Router
│   ├── (public)/            # Public pages (no auth)
│   │   ├── page.tsx         # Homepage (top songs)
│   │   ├── artists/
│   │   ├── search/
│   │   └── platform-comparison/
│   ├── curator/             # Curator interface (auth required)
│   │   ├── login/
│   │   ├── tasks/
│   │   └── audit/
│   ├── api/                 # API Routes
│   │   ├── songs/
│   │   ├── artists/
│   │   ├── search/
│   │   ├── curator/
│   │   └── cron/            # Scheduled jobs
│   └── layout.tsx           # Root layout
├── components/              # React components
│   ├── ui/                  # shadcn/ui components
│   ├── SongRankingTable.tsx
│   ├── ArtistProfile.tsx
│   └── TrendChart.tsx
├── lib/                     # Utilities
│   ├── prisma.ts            # Prisma client singleton
│   ├── api-clients/         # Platform API clients
│   │   ├── kkbox.ts
│   │   ├── spotify.ts
│   │   └── ...
│   ├── fuzzy-match.ts       # Deduplication logic
│   ├── hk-classification.ts # HK music classification
│   └── utils.ts             # General utilities
├── prisma/
│   ├── schema.prisma        # Database schema
│   ├── migrations/          # Migration history
│   └── seed.ts              # Seed script
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.local               # Environment variables (gitignored)
├── next.config.js
├── tailwind.config.js
├── vercel.json              # Vercel config (cron jobs)
└── package.json
```

## Development Workflow

### Running Locally

```bash
# Start dev server (hot reload)
pnpm dev

# Run type checking
pnpm tsc --noEmit

# Run linter
pnpm lint

# Run tests
pnpm test
pnpm test:e2e
```

### Database Management

```bash
# Create a new migration
npx prisma migrate dev --name add_new_field

# Reset database (⚠️ deletes all data)
npx prisma migrate reset

# View database in browser
npx prisma studio

# Generate Prisma Client after schema changes
npx prisma generate
```

### API Testing

```bash
# Test public API endpoints
curl http://localhost:3000/api/songs?limit=10

# Test with authentication (get session cookie from browser DevTools)
curl -H "Cookie: next-auth.session-token=..." \
  http://localhost:3000/api/curator/tasks
```

## Deploying to Vercel

### First Deployment

```bash
# Login to Vercel
vercel login

# Deploy to preview
vercel

# Deploy to production
vercel --prod
```

### Configure Vercel

1. **Environment Variables:**
   - Go to Vercel Dashboard → Project → Settings → Environment Variables
   - Add all variables from `.env.local`
   - Separate variables for Production, Preview, Development

2. **Postgres Database:**
   - Vercel Dashboard → Storage → Create Database → Postgres
   - Database automatically linked to project
   - `DATABASE_URL` auto-populated

3. **Cron Jobs:**
   - Configured in `vercel.json`
   - Automatically enabled on deploy
   - View logs in Vercel Dashboard → Cron

Example `vercel.json`:
```json
{
  "crons": [
    {
      "path": "/api/cron/collect-kkbox",
      "schedule": "0 2 * * 1"
    }
  ]
}
```

### Post-Deployment

```bash
# Run migrations on production database
vercel env pull .env.production
npx prisma migrate deploy

# Create production curator account
npx tsx scripts/create-curator.ts curator@example.com password123
```

## Common Tasks

### Create a New API Route

```typescript
// app/api/songs/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import { z } from 'zod';

const querySchema = z.object({
  limit: z.coerce.number().min(1).max(200).default(50),
  offset: z.coerce.number().min(0).default(0)
});

export async function GET(request: NextRequest) {
  try {
    const { searchParams } = new URL(request.url);
    const { limit, offset } = querySchema.parse({
      limit: searchParams.get('limit'),
      offset: searchParams.get('offset')
    });

    const songs = await prisma.song.findMany({
      where: { isHongKongMusic: true },
      orderBy: { totalPlayCount: 'desc' },
      take: limit,
      skip: offset,
      include: {
        artists: {
          include: { artist: true }
        }
      }
    });

    return NextResponse.json({ data: songs });
  } catch (error) {
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### Add a New Cron Job

1. Create API route: `app/api/cron/my-job/route.ts`
2. Add to `vercel.json`:
   ```json
   {
     "path": "/api/cron/my-job",
     "schedule": "0 * * * *"
   }
   ```
3. Secure with `CRON_SECRET` verification
4. Deploy to Vercel

### Integrate a Platform API

```typescript
// lib/api-clients/spotify.ts
import axios from 'axios';

export class SpotifyClient {
  private accessToken: string | null = null;

  async authenticate() {
    const response = await axios.post(
      'https://accounts.spotify.com/api/token',
      'grant_type=client_credentials',
      {
        headers: {
          'Content-Type': 'application/x-www-form-urlencoded',
          Authorization: `Basic ${Buffer.from(
            `${process.env.SPOTIFY_CLIENT_ID}:${process.env.SPOTIFY_CLIENT_SECRET}`
          ).toString('base64')}`
        }
      }
    );
    this.accessToken = response.data.access_token;
  }

  async searchTracks(query: string) {
    if (!this.accessToken) await this.authenticate();
    
    const response = await axios.get(
      'https://api.spotify.com/v1/search',
      {
        params: { q: query, type: 'track', market: 'HK' },
        headers: { Authorization: `Bearer ${this.accessToken}` }
      }
    );
    return response.data.tracks.items;
  }
}
```

## Troubleshooting

### Database Connection Issues
```bash
# Test connection
npx prisma db pull

# Check DATABASE_URL format
# postgres://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require
```

### Prisma Client Not Found
```bash
# Regenerate client
npx prisma generate
```

### TypeScript Errors
```bash
# Restart TS server in VS Code
# Cmd+Shift+P → "TypeScript: Restart TS Server"
```

### Cron Jobs Not Running
- Verify `vercel.json` syntax
- Check Vercel Dashboard → Cron → Logs
- Ensure `CRON_SECRET` matches in code and env vars

## Resources

- **Next.js Docs:** https://nextjs.org/docs
- **Prisma Docs:** https://www.prisma.io/docs
- **NextAuth Docs:** https://authjs.dev
- **Vercel Docs:** https://vercel.com/docs
- **Project Plan:** `specs/001-music-playcount-dashboard/plan.md`
- **Data Model:** `specs/001-music-playcount-dashboard/data-model.md`
- **API Contracts:** `specs/001-music-playcount-dashboard/contracts/`

## Getting Help

- **Internal Docs:** Check `specs/001-music-playcount-dashboard/` directory
- **GitHub Issues:** Create issue with `[question]` tag
- **Team Chat:** #hk-music-dev channel

---

**Quickstart Version:** 1.0  
**Last Updated:** 2025-01-07  
**Next:** Begin Phase 1 implementation following `plan.md`

