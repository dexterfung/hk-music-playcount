# Public API Specification

**Base URL:** `/api`  
**Authentication:** None (public read-only)  
**Rate Limiting:** 100 requests/minute per IP  
**Format:** JSON

## Endpoints

### GET /api/songs

Get top songs with optional filtering and pagination.

**Query Parameters:**
- `period` (string, optional): Time period filter
  - Values: `current-year` (default), `2024`, `2023`, `monthly-2024-12`, `all-time`
- `platform` (string, optional): Filter by specific platform
  - Values: `kkbox`, `spotify`, `moov`, `apple_music`, `youtube_music`, `all` (default)
- `genre` (string[], optional): Filter by genre (can specify multiple)
  - Example: `?genre=Cantopop&genre=HK%20Rock`
- `language` (string[], optional): Filter by language
  - Values: `Cantonese`, `Mandarin`, `English`, `Mixed`, `Instrumental`
- `year` (number, optional): Filter by release year
- `limit` (number, optional): Number of results (default: 50, max: 200)
- `offset` (number, optional): Pagination offset (default: 0)
- `sortBy` (string, optional): Sort field
  - Values: `playCount` (default), `title`, `releaseDate`
- `sortOrder` (string, optional): Sort direction
  - Values: `desc` (default), `asc`

**Response:** `200 OK`
```json
{
  "data": [
    {
      "id": "clx123abc",
      "title": "我的天",
      "titleEn": "My Sky",
      "artists": [
        {
          "id": "artist123",
          "name": "陳奕迅",
          "nameEn": "Eason Chan",
          "isPrimary": true
        }
      ],
      "album": "The Line-Up",
      "releaseDate": "2024-06-15T00:00:00.000Z",
      "language": "Cantonese",
      "genre": ["Cantopop"],
      "totalPlayCount": 15420000,
      "platformBreakdown": {
        "kkbox": { "playCount": 3500000, "lastUpdated": "2025-01-06T02:00:00.000Z", "status": "active" },
        "spotify": { "playCount": 6200000, "lastUpdated": "2025-01-07T02:00:00.000Z", "status": "active" },
        "moov": { "playCount": 2100000, "lastUpdated": "2025-01-08T02:00:00.000Z", "status": "active" },
        "apple_music": { "playCount": 2800000, "lastUpdated": "2025-01-02T02:00:00.000Z", "status": "stale" },
        "youtube_music": { "playCount": 820000, "lastUpdated": "2025-01-03T02:00:00.000Z", "status": "stale" }
      },
      "lastUpdated": "2025-01-08T02:15:30.000Z"
    }
  ],
  "pagination": {
    "total": 10523,
    "limit": 50,
    "offset": 0,
    "hasMore": true
  },
  "metadata": {
    "filters": {
      "period": "current-year",
      "platform": "all",
      "genre": null,
      "language": null
    },
    "generatedAt": "2025-01-09T10:30:00.000Z"
  }
}
```

**Error Responses:**
- `400 Bad Request`: Invalid query parameters
  ```json
  { "error": "Invalid period format", "code": "INVALID_PARAMETER" }
  ```
- `429 Too Many Requests`: Rate limit exceeded
  ```json
  { "error": "Rate limit exceeded", "retryAfter": 60 }
  ```

---

### GET /api/songs/[id]

Get detailed information for a specific song.

**Path Parameters:**
- `id` (string, required): Song ID

**Response:** `200 OK`
```json
{
  "id": "clx123abc",
  "title": "我的天",
  "titleEn": "My Sky",
  "titleCn": "我的天",
  "artists": [
    {
      "id": "artist123",
      "name": "陳奕迅",
      "nameEn": "Eason Chan",
      "isPrimary": true,
      "isHongKongBased": true
    }
  ],
  "album": "The Line-Up",
  "releaseDate": "2024-06-15T00:00:00.000Z",
  "releaseYear": 2024,
  "durationMs": 240000,
  "isrc": "HKUM72400001",
  "language": "Cantonese",
  "genre": ["Cantopop", "Pop"],
  "isHongKongMusic": true,
  "totalPlayCount": 15420000,
  "platforms": [
    {
      "platform": "kkbox",
      "playCount": 3500000,
      "playCountType": "absolute",
      "lastUpdated": "2025-01-06T02:00:00.000Z",
      "status": "active",
      "platformUrl": "https://www.kkbox.com/hk/tc/song/..."
    },
    {
      "platform": "spotify",
      "playCount": 62,
      "playCountType": "popularity_score",
      "lastUpdated": "2025-01-07T02:00:00.000Z",
      "status": "active",
      "platformUrl": "https://open.spotify.com/track/..."
    }
  ],
  "historicalTrend": {
    "dataPoints": [
      { "date": "2024-12-01", "totalPlayCount": 12000000 },
      { "date": "2024-12-15", "totalPlayCount": 13500000 },
      { "date": "2025-01-01", "totalPlayCount": 15200000 },
      { "date": "2025-01-08", "totalPlayCount": 15420000 }
    ]
  },
  "lastUpdated": "2025-01-08T02:15:30.000Z"
}
```

**Error Responses:**
- `404 Not Found`: Song not found
  ```json
  { "error": "Song not found", "code": "SONG_NOT_FOUND" }
  ```

---

### GET /api/artists

Get top artists with optional filtering.

**Query Parameters:**
- `period` (string, optional): Time period (same as `/api/songs`)
- `limit` (number, optional): Number of results (default: 50, max: 200)
- `offset` (number, optional): Pagination offset
- `sortBy` (string, optional): `totalPlayCount` (default), `name`, `songCount`

**Response:** `200 OK`
```json
{
  "data": [
    {
      "id": "artist123",
      "name": "陳奕迅",
      "nameEn": "Eason Chan",
      "nameCn": "陳奕迅",
      "originCountry": "Hong Kong",
      "isHongKongBased": true,
      "totalPlayCount": 250000000,
      "songCount": 48,
      "topSongs": [
        { "id": "song1", "title": "我的天", "playCount": 15420000 },
        { "id": "song2", "title": "浮誇", "playCount": 28000000 }
      ],
      "imageUrl": "https://example.com/artist-image.jpg"
    }
  ],
  "pagination": {
    "total": 523,
    "limit": 50,
    "offset": 0,
    "hasMore": true
  }
}
```

---

### GET /api/artists/[id]

Get detailed artist profile.

**Path Parameters:**
- `id` (string, required): Artist ID

**Response:** `200 OK`
```json
{
  "id": "artist123",
  "name": "陳奕迅",
  "nameEn": "Eason Chan",
  "nameCn": "陳奕迅",
  "originCountry": "Hong Kong",
  "originCity": "Hong Kong",
  "isHongKongBased": true,
  "activeYears": "1995-present",
  "biography": "Hong Kong singer-songwriter...",
  "imageUrl": "https://example.com/artist-image.jpg",
  "totalPlayCount": 250000000,
  "songCount": 48,
  "ranking": 1,
  "songs": [
    {
      "id": "song1",
      "title": "我的天",
      "album": "The Line-Up",
      "releaseYear": 2024,
      "playCount": 15420000,
      "isPrimary": true
    }
  ],
  "yearOverYearComparison": {
    "2023": { "totalPlayCount": 180000000, "ranking": 2 },
    "2024": { "totalPlayCount": 250000000, "ranking": 1 }
  },
  "lastUpdated": "2025-01-08T03:00:00.000Z"
}
```

---

### GET /api/search

Unified search across songs and artists.

**Query Parameters:**
- `q` (string, required): Search query (min 2 chars)
- `type` (string, optional): `all` (default), `songs`, `artists`
- `limit` (number, optional): Results per type (default: 10, max: 50)

**Response:** `200 OK`
```json
{
  "query": "陳奕迅",
  "songs": [
    {
      "id": "song1",
      "title": "我的天",
      "artists": [{ "id": "artist123", "name": "陳奕迅" }],
      "playCount": 15420000,
      "relevanceScore": 0.98
    }
  ],
  "artists": [
    {
      "id": "artist123",
      "name": "陳奕迅",
      "nameEn": "Eason Chan",
      "totalPlayCount": 250000000,
      "relevanceScore": 1.0
    }
  ],
  "totalResults": {
    "songs": 15,
    "artists": 1
  }
}
```

---

### GET /api/snapshots/[period]

Get historical snapshot for a specific time period.

**Path Parameters:**
- `period` (string, required): Period label
  - Format: `yearly-2024`, `monthly-2024-12`, `all-time`

**Response:** `200 OK`
```json
{
  "periodType": "yearly",
  "periodLabel": "2024",
  "snapshotDate": "2025-01-01T03:00:00.000Z",
  "songRankings": [
    { "songId": "song1", "rank": 1, "title": "我的天", "artist": "陳奕迅", "playCount": 15420000 }
  ],
  "artistRankings": [
    { "artistId": "artist123", "rank": 1, "name": "陳奕迅", "totalPlayCount": 250000000 }
  ],
  "metadata": {
    "totalSongs": 10523,
    "totalArtists": 523,
    "totalPlays": 5200000000
  }
}
```

---

### GET /api/platform-comparison

Compare top songs across platforms.

**Query Parameters:**
- `platforms` (string[], optional): Platforms to compare (default: all)
  - Example: `?platforms=kkbox&platforms=spotify`
- `limit` (number, optional): Results per platform (default: 20, max: 50)

**Response:** `200 OK`
```json
{
  "platforms": {
    "kkbox": {
      "topSongs": [
        { "id": "song1", "title": "我的天", "artist": "陳奕迅", "playCount": 3500000, "rank": 1 }
      ]
    },
    "spotify": {
      "topSongs": [
        { "id": "song2", "title": "另一首歌", "artist": "鄧紫棋", "playCount": 89, "rank": 1 }
      ]
    }
  },
  "overlap": {
    "allPlatforms": ["song5", "song12"],
    "kkboxAndSpotify": ["song1", "song3", "song7"]
  },
  "lastUpdated": "2025-01-08T03:00:00.000Z"
}
```

---

## Response Headers

All responses include:
```
Content-Type: application/json
Cache-Control: public, max-age=3600
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1704801600
```

## Error Format

All errors follow this structure:
```json
{
  "error": "Human-readable error message",
  "code": "ERROR_CODE",
  "details": {} // Optional additional context
}
```

**Common Error Codes:**
- `INVALID_PARAMETER`: Invalid query/path parameter
- `RESOURCE_NOT_FOUND`: Requested resource doesn't exist
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `INTERNAL_ERROR`: Server error

---

**API Version:** 1.0  
**Last Updated:** 2025-01-07  
**Status:** Draft

