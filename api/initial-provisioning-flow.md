# Initial Provisioning Flow — UniAttend

## 1. Overview

Initial provisioning is the process by which a newly authenticated Flutter installation receives its first set of academic data from Laravel and becomes offline-capable.

## 2. Complete Sequence

```mermaid
sequenceDiagram
    participant F as Flutter
    participant L as Laravel
    F->>L: 1. POST /api/v1/auth/login
    L-->>F: token + user + memberships + device
    F->>F: 2. Store token (SecureTokenStorage)
    F->>L: 3. GET /api/v1/me/institutions
    L-->>F: memberships
    F->>F: 4. Institution selection (if >1)
    F->>L: 5. GET /api/v1/institutions/{uuid}/academic-sessions
    L-->>F: academic sessions
    F->>F: 6. Academic session selection (if >1)
    F->>L: 7. GET /api/v1/institutions/{uuid}/data
    L-->>F: faculties, departments, programs, levels, courses
    F->>F: Store in SQLite
    F->>L: 8. GET /api/v1/academic-sessions/{uuid}/data
    L-->>F: students, semesters, course_students, lecture_sessions, attendance_records
    F->>F: Store in SQLite
    F->>L: 9. POST /api/v1/sync/checkpoint
    L-->>F: checkpoint confirmed
    F->>F: 10. Mark provisioning complete
    F->>F: 11. Transition to offline mode
```

## 3. Step-by-Step

| Step | Action | Laravel | Flutter |
|------|--------|---------|---------|
| 1 | Authentication | Validate credentials, issue token | Send login request |
| 2 | Device registration | Create/retrieve device | Send device info (in login request) |
| 3 | Retrieve memberships | Return user's institution memberships | Call `GET /api/v1/me/institutions` |
| 4 | Institution selection | Verify authorization | Show picker if >1 membership; store selected |
| 5 | Retrieve academic sessions | Return sessions for institution | Call `GET /api/v1/institutions/{uuid}/academic-sessions` |
| 6 | Academic session selection | Verify access | Show picker if >1 session; store selected |
| 7 | Download institution data | Return paginated shared data | Call `GET /api/v1/institutions/{uuid}/data` (all pages) |
| 8 | Download session data | Return paginated session data | Call `GET /api/v1/academic-sessions/{uuid}/data` (all pages) |
| 9 | Store in SQLite | — | Insert/upsert all records in transaction |
| 10 | Establish checkpoints | Create DeviceSyncState | Call `POST /api/v1/sync/checkpoint` |
| 11 | Confirm complete | — | Set `provisioning_complete = true` flag |
| 12 | Transition to offline | — | Enable offline mode |

## 4. Pagination Handling

- Default page size: 100 records.
- Maximum: 500 records.
- Flutter must fetch all pages sequentially before marking download complete.
- Laravel returns paginator format: `{ data, links, meta }`.

## 5. SQLite Storage

- All downloaded records inserted via database transaction.
- If any insert fails, entire transaction rolls back.
- Flutter stores local integer IDs (auto-increment) with UUID as unique key.
- UUID-to-local-ID mapping handled during insert.

## 6. Checkpoint Establishment (APPROVED)

- Checkpoints may be saved for independently completed provisioning scopes (partial checkpoint saving approved).
- Never advance a checkpoint for an incomplete scope.
- If institution data and one academic session are successfully downloaded, their checkpoints may be saved even if another academic session fails.
- Checkpoints must only be saved after all relevant pages have been received and successfully committed to SQLite.
- Retries must be safe and idempotent.
- `last_downloaded_at` set to server's `server_timestamp` from the last successful download response.
- `last_full_sync_at` set only when the full scope completes.

## 7. Provisioning Complete Flag

- Flutter stores a `provisioning_complete` boolean in local config or a dedicated table.
- Only set to `true` after all required scopes downloaded, committed, and checkpointed.
- If app restarts before flag is set, provisioning restarts from beginning (idempotent due to UUID upsert).
- **Restricted offline access with partial data (APPROVED):** Allow restricted offline access to successfully downloaded data while provisioning remains incomplete. Clearly indicate that initial provisioning is incomplete. Operations requiring missing data remain unavailable. Attendance recording enabled only when necessary course, student enrolment, and lecture-session data are available. Incomplete provisioning is never treated as successful.

## 8. Related Documents

- `api-endpoint-catalogue.md` §3 Initial Data Download
- `api-synchronization-contract.md` §6 Initial Data Download
- `api-authentication-and-device-flow.md`