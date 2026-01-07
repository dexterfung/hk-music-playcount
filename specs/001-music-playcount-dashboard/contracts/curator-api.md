# Curator API Specification

**Base URL:** `/api/curator`  
**Authentication:** Required (NextAuth session cookie)  
**Authorization:** Role: `CURATOR` or `ADMIN`  
**Format:** JSON

## Authentication

All curator endpoints require authentication. Requests must include session cookie from NextAuth.

**If unauthenticated:**
```json
{
  "error": "Authentication required",
  "code": "UNAUTHENTICATED",
  "redirectTo": "/curator/login"
}
```
**Status:** `401 Unauthorized`

**If insufficient permissions:**
```json
{
  "error": "Insufficient permissions",
  "code": "UNAUTHORIZED"
}
```
**Status:** `403 Forbidden`

## Endpoints

### GET /api/curator/tasks

Get pending curation tasks with filtering and sorting.

**Query Parameters:**
- `status` (string, optional): Filter by status
  - Values: `pending` (default), `claimed`, `all`
- `type` (string[], optional): Filter by task type
  - Values: `deduplication`, `genre_review`, `language_review`, `new_song_verification`
- `priority` (string, optional): Filter by priority
  - Values: `high`, `medium`, `low`, `all` (default)
- `assignedToMe` (boolean, optional): Show only tasks claimed by current user
- `limit` (number, optional): Results per page (default: 20, max: 100)
- `offset` (number, optional): Pagination offset

**Response:** `200 OK`
```json
{
  "tasks": [
    {
      "id": "task123",
      "taskType": "deduplication",
      "priority": "high",
      "status": "pending",
      "createdAt": "2025-01-08T05:30:00.000Z",
      "relatedSongs": [
        {
          "id": "song1",
          "title": "我的天",
          "artist": "陳奕迅",
          "platform": "kkbox"
        },
        {
          "id": "song2",
          "title": "My Sky (我的天)",
          "artist": "Eason Chan",
          "platform": "spotify"
        }
      ],
      "autoSuggestion": {
        "action": "merge",
        "confidence": 87,
        "reasoning": "Title similarity: 92%, Artist match: 85%"
      }
    }
  ],
  "summary": {
    "pending": 45,
    "claimed": 12,
    "highPriority": 8
  },
  "pagination": {
    "total": 45,
    "limit": 20,
    "offset": 0
  }
}
```

---

### GET /api/curator/tasks/[id]

Get detailed information for a specific curation task.

**Path Parameters:**
- `id` (string, required): Task ID

**Response:** `200 OK`
```json
{
  "id": "task123",
  "taskType": "deduplication",
  "priority": "high",
  "status": "pending",
  "createdAt": "2025-01-08T05:30:00.000Z",
  "claimedAt": null,
  "assignedTo": null,
  "relatedSongs": [
    {
      "id": "song1",
      "title": "我的天",
      "titleNormalized": "我的天",
      "artist": "陳奕迅",
      "album": "The Line-Up",
      "releaseDate": "2024-06-15",
      "isrc": "HKUM72400001",
      "language": "Cantonese",
      "genre": ["Cantopop"],
      "platform": "kkbox",
      "platformSongId": "kkbox-abc123",
      "playCount": 3500000
    },
    {
      "id": "song2",
      "title": "My Sky (我的天)",
      "titleNormalized": "my sky 我的天",
      "artist": "Eason Chan",
      "album": "The Line-Up",
      "releaseDate": "2024-06-15",
      "isrc": null,
      "language": "Cantonese",
      "genre": ["Pop"],
      "platform": "spotify",
      "platformSongId": "spotify-xyz789",
      "playCount": 6200000
    }
  ],
  "autoSuggestions": {
    "titleSimilarity": 92,
    "artistSimilarity": 85,
    "albumMatch": true,
    "releaseDateMatch": true,
    "isrcMatch": false,
    "confidenceScore": 87,
    "recommendedAction": "merge",
    "reasoning": "High title/artist similarity, matching album and release date. ISRC only available on one platform."
  },
  "metadata": {
    "songPopularity": "high",
    "dataAge": "3 days"
  }
}
```

---

### POST /api/curator/tasks/[id]/claim

Claim a task to work on it (prevents other curators from claiming).

**Path Parameters:**
- `id` (string, required): Task ID

**Request Body:** None

**Response:** `200 OK`
```json
{
  "id": "task123",
  "status": "claimed",
  "assignedToId": "curator-abc",
  "assignedToName": "John Curator",
  "claimedAt": "2025-01-09T12:00:00.000Z",
  "message": "Task successfully claimed"
}
```

**Error Responses:**
- `409 Conflict`: Task already claimed by another curator
  ```json
  {
    "error": "Task already claimed",
    "code": "TASK_ALREADY_CLAIMED",
    "claimedBy": "Jane Curator",
    "claimedAt": "2025-01-09T11:00:00.000Z"
  }
  ```

---

### PUT /api/curator/tasks/[id]

Update a claimed task with curator's decision.

**Path Parameters:**
- `id` (string, required): Task ID

**Request Body:**
```json
{
  "status": "completed",
  "decision": "merge",
  "curatorNotes": "Songs are identical, ISRC missing from Spotify. Merged to canonical record.",
  "changesApplied": {
    "action": "merge",
    "primarySongId": "song1",
    "mergedSongId": "song2",
    "fieldsUpdated": ["platformPlayCounts", "totalPlayCount"]
  }
}
```

**Decision Values:**
- `merge`: Songs are duplicates, merge into one record
- `keep_separate`: Songs are different, keep separate
- `normalize`: Update classification (genre/language)
- `flag_for_senior`: Complex case, needs senior curator review

**Response:** `200 OK`
```json
{
  "id": "task123",
  "status": "completed",
  "completedAt": "2025-01-09T12:15:00.000Z",
  "decision": "merge",
  "message": "Task completed successfully"
}
```

**Error Responses:**
- `403 Forbidden`: Task not claimed by current user
  ```json
  {
    "error": "Task is claimed by another curator",
    "code": "NOT_YOUR_TASK"
  }
  ```
- `400 Bad Request`: Invalid decision or missing required fields
  ```json
  {
    "error": "Invalid decision value",
    "code": "INVALID_DECISION"
  }
  ```

---

### POST /api/curator/tasks/[id]/release

Release a claimed task back to the queue (if curator can't complete it).

**Path Parameters:**
- `id` (string, required): Task ID

**Request Body:**
```json
{
  "reason": "Need more information about artist origin"
}
```

**Response:** `200 OK`
```json
{
  "id": "task123",
  "status": "pending",
  "assignedToId": null,
  "releasedAt": "2025-01-09T12:30:00.000Z",
  "message": "Task released back to queue"
}
```

---

### GET /api/curator/audit

Get audit log of curation decisions.

**Query Parameters:**
- `curatorId` (string, optional): Filter by specific curator (admins only)
- `taskType` (string, optional): Filter by task type
- `startDate` (string, optional): ISO date (e.g., `2025-01-01`)
- `endDate` (string, optional): ISO date
- `limit` (number, optional): Results per page (default: 50, max: 200)
- `offset` (number, optional): Pagination offset

**Response:** `200 OK`
```json
{
  "auditEntries": [
    {
      "id": "audit123",
      "taskId": "task123",
      "taskType": "deduplication",
      "curatorId": "curator-abc",
      "curatorName": "John Curator",
      "decision": "merge",
      "curatorNotes": "Songs are identical...",
      "changesApplied": {
        "action": "merge",
        "primarySongId": "song1",
        "mergedSongId": "song2"
      },
      "completedAt": "2025-01-09T12:15:00.000Z",
      "reversible": true
    }
  ],
  "pagination": {
    "total": 523,
    "limit": 50,
    "offset": 0
  }
}
```

---

### POST /api/curator/audit/[id]/revert

Revert a curation decision (admin only).

**Path Parameters:**
- `id` (string, required): Audit entry ID

**Request Body:**
```json
{
  "reason": "Incorrect merge, songs are different remixes",
  "notifyCurator": true
}
```

**Response:** `200 OK`
```json
{
  "id": "audit123",
  "reverted": true,
  "revertedAt": "2025-01-09T15:00:00.000Z",
  "revertedBy": "admin-xyz",
  "message": "Decision reverted, songs un-merged"
}
```

**Authorization:** Requires `ADMIN` role

---

### GET /api/curator/stats

Get curator performance statistics.

**Query Parameters:**
- `period` (string, optional): `today`, `this-week`, `this-month`, `all-time` (default)
- `curatorId` (string, optional): Specific curator (admins only)

**Response:** `200 OK`
```json
{
  "curator": {
    "id": "curator-abc",
    "name": "John Curator",
    "role": "CURATOR"
  },
  "stats": {
    "tasksCompleted": 127,
    "tasksInProgress": 3,
    "averageCompletionTimeMinutes": 8.5,
    "byTaskType": {
      "deduplication": 85,
      "genre_review": 30,
      "language_review": 12
    },
    "byDecision": {
      "merge": 65,
      "keep_separate": 15,
      "normalize": 47
    },
    "accuracy": {
      "reverted": 2,
      "reversionRate": 0.016
    }
  },
  "period": {
    "startDate": "2024-01-01",
    "endDate": "2025-01-09"
  }
}
```

---

### POST /api/curator/songs/[id]/flag

Flag a song for manual review (curator finds issue not covered by existing task types).

**Path Parameters:**
- `id` (string, required): Song ID

**Request Body:**
```json
{
  "issueType": "data_quality",
  "description": "Play count seems unrealistically high, possible API data error",
  "priority": "medium"
}
```

**Response:** `201 Created`
```json
{
  "taskId": "task456",
  "message": "Review task created",
  "assignedTo": null,
  "priority": "medium"
}
```

---

## Request Headers

All curator API requests should include:
```
Authorization: Bearer <session-token>
Content-Type: application/json
```

## Response Headers

All responses include:
```
Content-Type: application/json
X-Request-ID: req-abc123
```

## Rate Limiting

Curator endpoints have higher rate limits than public API:
- **Rate Limit:** 300 requests/minute per curator
- **Headers:**
  - `X-RateLimit-Limit: 300`
  - `X-RateLimit-Remaining: 285`
  - `X-RateLimit-Reset: 1704801600`

---

**API Version:** 1.0  
**Last Updated:** 2025-01-07  
**Status:** Draft  
**Authorization:** Role-based (CURATOR, ADMIN)

