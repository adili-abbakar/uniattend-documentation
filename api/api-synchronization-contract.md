# API Synchronization Contract — UniAttend

## 1. Overview

This document defines the synchronization protocol between Flutter (local SQLite) and Laravel (central MySQL). Laravel is the central authority for all shared domain data. Flutter operates offline after initial authentication and data download.

## 2. Design Principles

1. **UUID-based identification** — All records are identified by UUID across both platforms. No separate `server_id` column.
2. **Checkpoint-based sync** — Uses `device_sync_states` table for per-device/institution/scope checkpoints. No `sync_changes` table or row-per-change audit log.
3. **Idempotent uploads** — Uploading the same record twice with the same UUID is safe (no duplicate creation).
4. **Partial batch support** — Each record in a batch is processed independently; partial success is reported.
5. **Conflict detection** — Server detects conflicts via `updated_at` comparison (optimistic locking).
6. **Pagination** — Large datasets are paginated to avoid memory issues on mobile devices.

---

## 3. Device Identification

### 3.1 Installation UUID

- Generated on first app launch (UUID v4)
- Stored in Flutter local config (not in SQLite)
- Sent with every sync request as `device_uuid`
- Linked to a Laravel `devices` record via `installation_uuid`

### 3.2 Device Registration

```
POST /api/v1/devices/register
{
  "installation_uuid": "...",
  "device_name": "Pixel 7",
  "platform": "android",
  "app_version": "1.0.0"
}
```

- If `installation_uuid` already exists: returns existing device (idempotent)
- If device is revoked: returns 403 `DEVICE_REVOKED`
- Device is linked to the authenticated user

### 3.3 Device Revocation

- Admin revokes device via web dashboard or API
- Laravel sets `revoked_at` on Device record
- On next sync: Flutter receives 403 `DEVICE_REVOKED`
- Flutter must clear token and local data, redirect to login

---

## 4. Institution and Academic Session Scope

### 4.1 Scope Model

Each sync operation is scoped to:
- **Institution** — required; determines which domain data is accessible
- **Academic session** — optional; narrows scope to a specific academic session
- **Scope key** — string identifier for the sync scope (e.g., "full", "students", "courses")

### 4.2 Scope Validation

- Laravel verifies the user has an active membership in the requested institution
- Laravel verifies the device belongs to the authenticated user
- If institution mismatch: 403 `TENANT_MISMATCH`
- If membership not found: 404 `MEMBERSHIP_NOT_FOUND`

---

## 5. UUID-Based Record Identification

### 5.1 UUID as Primary Identity

- All shared domain records use UUID as the cross-system identity
- Laravel generates UUID via `HasUuid` trait on create
- Flutter generates UUID via `UuidUtil.generate()` (uuid package v4)
- Neither platform uses a separate `server_id` column
- Sync uses UUID to match records across platforms

### 5.2 UUID Validation

- Invalid UUID format: 400 `INVALID_UUID`
- Duplicate UUID on upload: 409 `DUPLICATE_RECORD` (idempotent — returns success if data matches)

---

## 6. Initial Data Download

### 6.1 Full Download (First Sync)

```
1. Flutter logs in → receives token + memberships
2. Flutter registers device
3. Flutter downloads institution data: GET /api/v1/institutions/{uuid}/data
4. Flutter downloads academic session data: GET /api/v1/academic-sessions/{uuid}/data
5. Flutter stores all data in SQLite
6. Flutter creates sync checkpoint (last_downloaded_at = server_timestamp)
7. Flutter is now offline-capable
```

### 6.2 Incremental Download (Subsequent Syncs)

```
1. Flutter sends POST /api/v1/sync/download with last_downloaded_at
2. Laravel returns records with updated_at > last_downloaded_at
3. Laravel also returns deleted_uuids (soft-deleted records since last sync)
4. Flutter upserts records (insert or update by UUID)
5. Flutter soft-deletes records in deleted_uuids
6. Flutter updates sync checkpoint
```

### 6.3 Pagination

- Default page size: 100 records
- Maximum page size: 500 records
- Laravel paginator format: `{ data, links, meta }`
- Flutter must handle multi-page downloads sequentially

### 6.4 Download Scope

| Endpoint | Data Downloaded |
|----------|----------------|
| GET /api/v1/institutions/{uuid}/data | faculties, departments, academic_programs, levels, courses |
| GET /api/v1/academic-sessions/{uuid}/data | students, semesters, course_students, lecture_sessions, attendance_records |

---

## 7. Upload Protocol

### 7.1 Upload Batch

```
POST /api/v1/sync/upload
{
  "device_uuid": "...",
  "institution_uuid": "...",
  "academic_session_uuid": "...",
  "records": [
    {
      "table": "attendance_records",
      "operation": "create",
      "uuid": "...",
      "data": { ... }
    }
  ]
}
```

### 7.2 Idempotent Uploads

- If a record with the same UUID already exists on the server:
  - If data matches (same updated_at): return success (no-op)
  - If data differs: return 409 `SYNC_CONFLICT`
- If operation is "create" and record doesn't exist: insert
- If operation is "update" and record exists: apply update (with conflict check)

### 7.3 Partial Batch Results

Each record in the batch is processed independently:

```json
{
  "status": "partial",
  "data": {
    "accepted": 1,
    "rejected": 1,
    "results": [
      { "uuid": "...", "status": "accepted" },
      { "uuid": "...", "status": "rejected", "error_code": "SYNC_CONFLICT", "message": "..." }
    ]
  },
  "errors": {
    "uuid-2": "Record was modified on server since last sync."
  }
}
```

- Flutter must handle partial success: remove accepted records from sync_outbox, retry rejected records
- Flutter must not abort the entire batch on a single failure

### 7.4 Conflict Detection

Conflict is detected when:
- Upload operation is "update" or "create"
- Server has a record with the same UUID
- Server's `updated_at` is newer than the client's `updated_at`

On conflict:
- Server returns 409 `SYNC_CONFLICT` with conflict details
- Flutter must resolve conflict (see Section 9)

---

## 8. Checkpoints and High-Watermark Sync

### 8.1 Checkpoint Model

Each device tracks sync state per institution and scope:

```
DeviceSyncState:
- device_id → devices.id
- institution_id → institutions.id
- scope_key → string (e.g., "full", "students", "courses")
- academic_session_id → academic_sessions.id (nullable, for session-scoped sync)
- last_downloaded_at → timestamp
- last_uploaded_at → timestamp
- last_full_sync_at → timestamp
```

### 8.2 High-Watermark Synchronization

- **Download:** `last_downloaded_at` is the high-watermark. Server returns records with `updated_at > last_downloaded_at`.
- **Upload:** `last_uploaded_at` tracks when uploads were last sent.
- **Full sync:** `last_full_sync_at` tracks when a complete download was last performed.

### 8.3 Checkpoint Update

After successful sync:
```
POST /api/v1/sync/checkpoint
{
  "device_uuid": "...",
  "institution_uuid": "...",
  "scope_key": "full",
  "academic_session_uuid": "...",
  "last_downloaded_at": "2026-01-02T00:00:00.000000Z",
  "last_uploaded_at": "2026-01-02T00:00:00.000000Z",
  "last_full_sync_at": "2026-01-02T00:00:00.000000Z"
}
```

### 8.4 Checkpoint Invalidation

- If checkpoint is invalid (server_timestamp changed, data corruption): 400 `SYNC_CHECKPOINT_INVALID`
- Flutter must perform full re-download if checkpoint is invalid
- Server may invalidate checkpoints if data schema changes

---

## 9. Conflict Handling

### 9.1 Conflict Types

| Type | Description | Resolution |
|------|-------------|------------|
| **Update conflict** | Record modified on both client and server since last sync | Server wins (last-write-wins) |
| **Delete conflict** | Record deleted on server but modified on client | Server deletion wins |
| **Create conflict** | Record with same UUID created on both platforms | Server wins; client record marked as duplicate |

### 9.2 Recommended Resolution Strategy

**Server-wins (last-write-wins):**
- Server's version of the record is authoritative
- On conflict, server returns its version of the record
- Flutter overwrites local record with server version
- Conflict is logged for user notification (optional)

### 9.3 Conflict Notification

- Flutter should notify the user when a conflict is resolved (e.g., "Your changes were overwritten by server updates")
- Critical conflicts (attendance records, lecture session changes) should require explicit user acknowledgment

### 9.4 Open Questions (Requires Approval)

- Should conflicts be resolved automatically (server-wins) or require user intervention?
- Should conflict history be stored locally for audit purposes?
- What happens when a lecturer's attendance record is overwritten by an admin's change?

---

## 10. Flutter Sync Outbox

### 10.1 Outbox Table (Flutter-only)

```sql
CREATE TABLE sync_outbox (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  table_name TEXT NOT NULL,
  record_uuid TEXT NOT NULL,
  operation TEXT NOT NULL CHECK (operation IN ('create', 'update')),
  created_at TEXT NOT NULL,
  UNIQUE (table_name, record_uuid)
)
```

### 10.2 Outbox Flow

```
1. Local CRUD operation creates/updates a record
2. Record's UUID is added to sync_outbox (if not already present)
3. sync_outbox deduplicates by (table_name, record_uuid) — one pending entry per record
4. On sync upload: read all outbox entries, build upload batch
5. On successful upload: remove entries from sync_outbox
6. On partial success: remove only accepted entries
7. On failure: retain entries for retry
```

### 10.3 Registration Status

**The `sync_outbox` table is defined in `lib/core/sync/tables/sync_outbox_table.dart` but is NOT registered in `database_service.dart` `onCreate` method.** This means the table is not created when the database is initialized. This must be fixed before synchronization is implemented.

---

## 11. Duplicate Record Handling

### 11.1 Duplicate UUID on Upload

- If Flutter uploads a record with a UUID that already exists on the server:
  - If `updated_at` matches: return success (idempotent, no-op)
  - If `updated_at` differs: return 409 `SYNC_CONFLICT`
  - If operation is "create" and record exists: return 409 `DUPLICATE_RECORD`

### 11.2 Duplicate Prevention

- Flutter's `sync_outbox` uses `UNIQUE (table_name, record_uuid)` to prevent duplicate outbox entries
- Laravel uses UUID unique constraints on all shared tables to prevent duplicate inserts
- Both platforms should handle duplicate gracefully (idempotent)

---

## 12. Permission Changes During Sync

### 12.1 Scenario

- User's role changes (e.g., lecturer → admin) while offline
- User's membership becomes inactive while offline
- User's account is suspended while offline

### 12.2 Handling

- Laravel checks current permissions on every sync request
- If insufficient: 403 `INSUFFICIENT_ROLE` or `ACCOUNT_INACTIVE`
- Flutter must handle 403 by:
  1. Displaying appropriate message to user
  2. Clearing token if account inactive/suspended
  3. Retaining local data (read-only mode if permissions reduced)

### 12.3 Open Questions (Requires Approval)

- Should Flutter block all sync operations if user loses lecturer role?
- Should Flutter allow read-only access to existing data after role change?
- How long should Flutter retain local data after account suspension?

---

## 13. Partial Batch Failure Handling

### 13.1 Per-Record Processing

Each record in an upload batch is processed independently:
- Valid records are applied
- Invalid records are rejected with specific error codes
- Batch continues processing after individual failures

### 13.2 Flutter Retry Strategy

- Accepted records: remove from sync_outbox
- Rejected records with transient errors (5xx, network): retry on next sync
- Rejected records with permanent errors (4xx, conflict): mark as failed, notify user
- Rejected records with conflicts: resolve per conflict strategy (Section 9)

### 13.3 Batch Size Limits

- Maximum batch size: 100 records per upload request
- Flutter should chunk large outbox into multiple requests
- Laravel should process each record in a transaction per record (not per batch)

---

## 14. Soft-Delete Synchronization

### 14.1 Soft-Delete Sync

- Soft-deleted records are included in download responses if `updated_at > last_downloaded_at`
- Laravel includes soft-deleted records in sync queries (not filtered by global scope)
- Flutter must handle soft-deleted records by setting `deleted_at` locally
- Hard deletes are never performed — both platforms use soft deletes

### 14.2 Deleted UUID Tracking

Download response includes `deleted_uuids` per table:
```json
{
  "deleted_uuids": {
    "students": ["uuid-1", "uuid-2"],
    "courses": ["uuid-3"]
  }
}
```

Flutter must soft-delete local records with these UUIDs.

---

## 15. Open Design Decisions (Requires Approval)

| # | Decision | Options | Recommendation |
|---|----------|---------|----------------|
| 1 | Conflict resolution | Server-wins vs. user-prompted | Server-wins (last-write-wins) for simplicity |
| 2 | Conflict notification | Silent vs. user notification | Notify user for critical records (attendance, lecture sessions) |
| 3 | Permission loss handling | Block sync vs. read-only mode | Read-only mode with notification |
| 4 | Data retention after revocation | Immediate wipe vs. retain | Retain for re-login; clear on explicit logout |
| 5 | `scanned_at` on Laravel | Add column vs. keep Flutter-only | Add to Laravel (needed for sync accuracy) |
| 6 | `status` on attendance_records | Promote to shared vs. keep local | Keep Flutter-local (no participation monitoring) |
| 7 | Sync batch size | 50 vs. 100 vs. 500 | 100 (balance between throughput and memory) |
| 8 | Retry strategy | Immediate vs. exponential backoff | Exponential backoff with max 5 retries |
| 9 | sync_outbox registration | Add to database_service.dart onCreate | Yes — must be fixed before sync implementation |

---

## 16. Implementation Status

### Implemented
- `ApiResponse` helper with 4-field envelope
- `ErrorCode` class (22 constants)
- `ApiRequest` base FormRequest
- `BusinessRuleException`, `SynchronizationException`
- Device and DeviceSyncState models
- Sanctum configuration
- Flutter `auth_tokens` table (registered in DB service)
- Flutter `sync_outbox` table (defined but NOT registered in DB service)

### Not Implemented
- All API route definitions (`routes/api/v1.php` is empty)
- All API controllers (directories exist but empty)
- Token-based authentication endpoints
- Device registration endpoints
- Initial data download endpoints
- Synchronization endpoints
- Account/membership endpoints
- Flutter HTTP client
- Flutter device registration
- Flutter sync engine

### Requires Additional Backend
- Synchronization upload/download logic
- Conflict detection and resolution
- Pagination for initial data download
- Device revocation enforcement
- Tenant isolation middleware
- Rate limiting for sync endpoints

### Requires Additional Flutter
- HTTP client configuration
- Token storage and encryption (partially done via auth_tokens table)
- Device registration flow
- Initial data download
- Sync engine (upload/download)
- Conflict handling UI
- Offline queue management (sync_outbox registration in DB service)

---

No application code, migrations, models, or database schemas were modified during this documentation task. All endpoints are proposed/documented only. No controllers, routes, or implementations were created.
---

## 17. Conflict Resolution: Last Write Wins (LWW)

### 17.1 General Strategy

- Most recent legitimate update wins for mutable records.
- UUIDs identify shared records across platforms.
- Idempotent uploads preserved (duplicate UUID returns success if data matches).
- Server-generated timestamps are authoritative for server-side changes.
- Client timestamps must not blindly override authoritative server timestamps.
- Device clock differences accounted for by using server time for conflict comparison.
- **Equal timestamps:** Server record wins (deterministic: server version is authoritative).
- **Soft-deleted records:** A soft-deleted record cannot be resurrected by an older update. If `deleted_at` is set on server and client sends an update with `updated_at` older than `deleted_at`, the deletion wins.

### 17.2 Attendance Record Exception

Attendance records are **immutable** after creation.

- Once created, an attendance record cannot be edited.
- Incorrect attendance is corrected by soft-deleting the incorrect record.
- A replacement record may be created if necessary.
- Duplicate attendance prevented by unique constraint on `(course_student_id, lecture_session_id)`.
- Synchronization must not blindly overwrite existing attendance records.
- Upload of an attendance record with an existing UUID returns success (idempotent) if data matches; otherwise 409 `SYNC_CONFLICT`.

### 17.3 Attendance Timestamp Design

- `created_at`: Original time attendance was recorded.
- `deleted_at`: Time the record was soft-deleted (if applicable).
- No `scanned_at` column.
- No `updated_at` column (attendance records are immutable).
- When offline records are synchronized later, `created_at` preserves the original recording time (client-provided, trusted for creation timestamp only).

### 17.4 LWW Implementation Notes

- Laravel: compare `updated_at` (server) vs client-provided `updated_at`. If client's is newer, apply update; otherwise return conflict.
- For equal timestamps: server wins.
- For soft-deleted records: if server `deleted_at` is set and client `updated_at` < server `deleted_at`, deletion wins.
