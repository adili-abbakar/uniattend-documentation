# API Endpoint Catalogue — UniAttend

## Conventions

- **Base URL:** `/api/v1/`
- **Authentication:** Bearer token via `Authorization: Bearer <token>` header
- **Response envelope:** `{ "status": "...", "message": "...", "data": ..., "errors": ... }`
- **Status values:** `success`, `failure`, `partial`
- **Error codes:** From `App\Support\Api\ErrorCode` class
- **Validation errors:** HTTP 422 with structured error array in `errors` field
- **Pagination:** Laravel paginator format (data, links, meta)

---

## 1. Authentication

### POST /api/v1/auth/login

**Purpose:** Authenticate user with email/password, issue Sanctum token.

**Auth:** None (public)

**Request body:**
```json
{
  "email": "lecturer@uni.edu",
  "password": "secret123",
  "device": {
    "installation_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "device_name": "Pixel 7",
    "platform": "android",
    "app_version": "1.0.0"
  }
}
```

**Validation rules:**
- `email`: required, email
- `password`: required, string, min:8
- `device.installation_uuid`: required, uuid
- `device.device_name`: required, string, max:255
- `device.platform`: required, string, in:android,ios,windows,macos,linux
- `device.app_version`: nullable, string, max:30

**Success (200):**
```json
{
  "status": "success",
  "message": "Login successful.",
  "data": {
    "token": "1|abc123def456...",
    "user": {
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "name": "John Doe",
      "email": "lecturer@uni.edu",
      "is_super_user": false,
      "status": "active"
    },
    "memberships": [
      {
        "uuid": "...",
        "institution": {
          "uuid": "...",
          "name": "University of Example",
          "type": "university",
          "status": "active"
        },
        "role": "lecturer",
        "status": "active",
        "joined_at": "2026-01-01T00:00:00.000000Z"
      }
    ],
    "device": {
      "uuid": "...",
      "installation_uuid": "550e8400-e29b-41d4-a716-446655440000",
      "device_name": "Pixel 7",
      "platform": "android"
    }
  },
  "errors": null
}
```

**Error responses:**
- 401: `INVALID_CREDENTIALS` — wrong email/password
- 403: `ACCOUNT_INACTIVE` — account is inactive
- 403: `ACCOUNT_SUSPENDED` — account is suspended
- 409: `DEVICE_ALREADY_REGISTERED` — installation_uuid already registered (returns existing device)

**Database entities:** users, institution_memberships, institutions, devices

**Flutter needs to implement:** Yes — login screen, token storage, device registration

---

### POST /api/v1/auth/logout

**Purpose:** Revoke current token, end session.

**Auth:** Bearer token required

**Request body:** None

**Success (200):**
```json
{
  "status": "success",
  "message": "Logged out successfully.",
  "data": null,
  "errors": null
}
```

**Error responses:**
- 401: `TOKEN_INVALID` / `TOKEN_EXPIRED`

**Database entities:** personal_access_tokens

**Flutter needs to implement:** Yes

---

### GET /api/v1/auth/me

**Purpose:** Retrieve authenticated user and membership info. Validates token.

**Auth:** Bearer token required

**Query parameters:** None

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "user": {
      "uuid": "...",
      "name": "John Doe",
      "email": "lecturer@uni.edu",
      "is_super_user": false,
      "status": "active"
    },
    "memberships": [
      {
        "uuid": "...",
        "institution": {
          "uuid": "...",
          "name": "University of Example",
          "type": "university",
          "status": "active"
        },
        "role": "lecturer",
        "status": "active",
        "joined_at": "2026-01-01T00:00:00.000000Z"
      }
    ]
  },
  "errors": null
}
```

**Error responses:**
- 401: `TOKEN_INVALID` / `TOKEN_EXPIRED`
- 403: `ACCOUNT_INACTIVE` / `ACCOUNT_SUSPENDED`

**Database entities:** users, institution_memberships, institutions

**Flutter needs to implement:** Yes — session validation on app start

---

## 2. Device Management

### POST /api/v1/devices/register

**Purpose:** Register a new device for the authenticated user. Can be called standalone (not just during login).

**Auth:** Bearer token required

**Request body:**
```json
{
  "installation_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "device_name": "Pixel 7",
  "platform": "android",
  "app_version": "1.0.0"
}
```

**Validation rules:**
- `installation_uuid`: required, uuid
- `device_name`: required, string, max:255
- `platform`: required, string, in:android,ios,windows,macos,linux
- `app_version`: nullable, string, max:30

**Success (201):**
```json
{
  "status": "success",
  "message": "Device registered successfully.",
  "data": {
    "device": {
      "uuid": "...",
      "installation_uuid": "550e8400-e29b-41d4-a716-446655440000",
      "device_name": "Pixel 7",
      "platform": "android",
      "app_version": "1.0.0",
      "last_seen_at": "2026-01-01T00:00:00.000000Z",
      "revoked_at": null
    }
  },
  "errors": null
}
```

**Error responses:**
- 409: `DEVICE_ALREADY_REGISTERED` — installation_uuid already exists
- 401: `TOKEN_INVALID`

**Database entities:** devices

**Flutter needs to implement:** Yes — device registration after login

---

### GET /api/v1/devices

**Purpose:** Retrieve all devices registered by the authenticated user.

**Auth:** Bearer token required

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "devices": [
      {
        "uuid": "...",
        "installation_uuid": "...",
        "device_name": "Pixel 7",
        "platform": "android",
        "app_version": "1.0.0",
        "last_seen_at": "2026-01-01T00:00:00.000000Z",
        "revoked_at": null
      }
    ]
  },
  "errors": null
}
```

**Database entities:** devices

**Flutter needs to implement:** No (admin/web feature)

---

### POST /api/v1/devices/{uuid}/revoke

**Purpose:** Revoke a device. Revoked devices cannot sync.

**Auth:** Bearer token required

**Path parameters:**
- `uuid`: Device UUID

**Success (200):**
```json
{
  "status": "success",
  "message": "Device revoked successfully.",
  "data": null,
  "errors": null
}
```

**Error responses:**
- 404: `DEVICE_NOT_FOUND`
- 403: `DEVICE_REVOKED` — already revoked

**Database entities:** devices

**Flutter needs to implement:** No (admin/web feature)

---

### GET /api/v1/devices/{uuid}/sync-state

**Purpose:** Retrieve sync state for a device.

**Auth:** Bearer token required

**Path parameters:**
- `uuid`: Device UUID

**Query parameters:**
- `institution_uuid`: Institution UUID (optional filter)
- `scope_key`: Scope key (optional filter)

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "sync_states": [
      {
        "uuid": "...",
        "institution_uuid": "...",
        "scope_key": "full",
        "academic_session_uuid": "...",
        "last_downloaded_at": "2026-01-01T00:00:00.000000Z",
        "last_uploaded_at": null,
        "last_full_sync_at": null
      }
    ]
  },
  "errors": null
}
```

**Database entities:** device_sync_states

**Flutter needs to implement:** Yes — sync checkpoint tracking

---

## 3. Initial Data Download

### GET /api/v1/me/institutions

**Purpose:** Retrieve authenticated user's institution and membership information.

**Auth:** Bearer token required

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "memberships": [
      {
        "uuid": "...",
        "institution": {
          "uuid": "...",
          "name": "University of Example",
          "type": "university",
          "status": "active",
          "email": "info@uni.edu",
          "phone": "+1234567890",
          "state": "Lagos",
          "country": "Nigeria",
          "address": "123 University Road"
        },
        "role": "lecturer",
        "status": "active",
        "joined_at": "2026-01-01T00:00:00.000000Z"
      }
    ]
  },
  "errors": null
}
```

**Database entities:** users, institution_memberships, institutions

**Flutter needs to implement:** Yes

---

### GET /api/v1/institutions/{uuid}/academic-sessions

**Purpose:** Retrieve authorized academic sessions for an institution.

**Auth:** Bearer token required

**Path parameters:**
- `uuid`: Institution UUID

**Query parameters:**
- `status`: Filter by status (active, inactive, upcoming, completed)
- `page`: Page number
- `per_page`: Records per page (default: 50)

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "academic_sessions": [
      {
        "uuid": "...",
        "name": "2024/2025",
        "start_date": "2024-09-01",
        "end_date": "2025-07-31",
        "status": "active"
      }
    ],
    "meta": {
      "current_page": 1,
      "last_page": 1,
      "per_page": 50,
      "total": 1
    }
  },
  "errors": null
}
```

**Database entities:** institutions, academic_sessions

**Flutter needs to implement:** Yes

---

### GET /api/v1/institutions/{uuid}/data

**Purpose:** Download shared institution data (faculties, departments, academic programs, levels, courses).

**Auth:** Bearer token required

**Path parameters:**
- `uuid`: Institution UUID

**Query parameters:**
- `since`: ISO 8601 timestamp (optional, for incremental download)
- `page`: Page number
- `per_page`: Records per page (default: 100)

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "faculties": [...],
    "departments": [...],
    "academic_programs": [...],
    "levels": [...],
    "courses": [...],
    "meta": {
      "current_page": 1,
      "last_page": 3,
      "per_page": 100,
      "total": 250
    }
  },
  "errors": null
}
```

**Database entities:** institutions, faculties, departments, academic_programs, levels, courses

**Flutter needs to implement:** Yes

---

### GET /api/v1/academic-sessions/{uuid}/data

**Purpose:** Download academic-session-specific data (students, semesters, lecture sessions, course students, attendance records).

**Auth:** Bearer token required

**Path parameters:**
- `uuid`: Academic Session UUID

**Query parameters:**
- `since`: ISO 8601 timestamp (optional, for incremental download)
- `page`: Page number
- `per_page`: Records per page (default: 100)

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "students": [...],
    "semesters": [...],
    "courses": [...],
    "course_students": [...],
    "lecture_sessions": [...],
    "attendance_records": [...],
    "meta": {
      "current_page": 1,
      "last_page": 5,
      "per_page": 100,
      "total": 480
    }
  },
  "errors": null
}
```

**Database entities:** academic_sessions, students, semesters, courses, course_students, lecture_sessions, attendance_records

**Flutter needs to implement:** Yes

---

## 4. Synchronization

### POST /api/v1/sync/upload

**Purpose:** Upload locally created/updated records to Laravel.

**Auth:** Bearer token required

**Request body:**
```json
{
  "device_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "institution_uuid": "...",
  "academic_session_uuid": "...",
  "records": [
    {
      "table": "attendance_records",
      "operation": "create",
      "uuid": "record-uuid-123",
      "data": {
        "course_student_uuid": "...",
        "lecture_session_uuid": "...",
        "scanned_at": "2026-01-01T10:30:00.000000Z",
        "created_at": "2026-01-01T10:30:00.000000Z",
        "updated_at": "2026-01-01T10:30:00.000000Z"
      }
    },
    {
      "table": "lecture_sessions",
      "operation": "update",
      "uuid": "session-uuid-456",
      "data": {
        "start_at": "2026-01-01T09:00:00.000000Z",
        "end_at": "2026-01-01T10:00:00.000000Z",
        "updated_at": "2026-01-01T09:00:00.000000Z"
      }
    }
  ]
}
```

**Validation rules:**
- `device_uuid`: required, uuid, exists in devices
- `institution_uuid`: required, uuid, exists in institutions
- `academic_session_uuid`: nullable, uuid, exists in academic_sessions
- `records`: required, array, min:1, max:100
- `records.*.table`: required, string, in:institutions,users,institution_memberships,faculties,departments,academic_programs,academic_sessions,semesters,levels,students,courses,course_students,lecture_sessions,attendance_records
- `records.*.operation`: required, in:create,update
- `records.*.uuid`: required, uuid
- `records.*.data`: required, object

**Success (200) — all records accepted:**
```json
{
  "status": "success",
  "message": "All records uploaded successfully.",
  "data": {
    "accepted": 2,
    "rejected": 0,
    "results": [
      { "uuid": "record-uuid-123", "status": "accepted" },
      { "uuid": "session-uuid-456", "status": "accepted" }
    ]
  },
  "errors": null
}
```

**Partial success (200):**
```json
{
  "status": "partial",
  "message": "Some records were not uploaded.",
  "data": {
    "accepted": 1,
    "rejected": 1,
    "results": [
      { "uuid": "record-uuid-123", "status": "accepted" },
      { "uuid": "session-uuid-456", "status": "rejected", "error_code": "SYNC_CONFLICT", "message": "Record was modified on server since last sync." }
    ]
  },
  "errors": {
    "session-uuid-456": "Record was modified on server since last sync."
  }
}
```

**Error responses:**
- 400: `SYNC_CHECKPOINT_INVALID` — invalid checkpoint
- 403: `DEVICE_REVOKED` — device has been revoked
- 403: `TENANT_MISMATCH` — institution mismatch
- 403: `INSUFFICIENT_ROLE` — user lacks role
- 409: `DUPLICATE_RECORD` — duplicate UUID (idempotent: returns success if data matches)
- 401: `TOKEN_INVALID` / `TOKEN_EXPIRED`

**Database entities:** All 14 shared tables, devices, device_sync_states

**Flutter needs to implement:** Yes — sync upload engine

---

### POST /api/v1/sync/download

**Purpose:** Download records changed since last synchronization checkpoint.

**Auth:** Bearer token required

**Request body:**
```json
{
  "device_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "institution_uuid": "...",
  "academic_session_uuid": "...",
  "scope_key": "full",
  "last_downloaded_at": "2026-01-01T00:00:00.000000Z",
  "tables": ["institutions", "users", "students", "courses"],
  "page": 1,
  "per_page": 100
}
```

**Validation rules:**
- `device_uuid`: required, uuid, exists in devices
- `institution_uuid`: required, uuid, exists in institutions
- `academic_session_uuid`: nullable, uuid, exists in academic_sessions
- `scope_key`: required, string, max:100
- `last_downloaded_at`: nullable, date
- `tables`: required, array, min:1
- `tables.*`: string, in:institutions,users,institution_memberships,faculties,departments,academic_programs,academic_sessions,semesters,levels,students,courses,course_students,lecture_sessions,attendance_records
- `page`: nullable, integer, min:1
- `per_page`: nullable, integer, min:1, max:500

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "records": {
      "institutions": [...],
      "students": [...],
      "courses": [...]
    },
    "deleted_uuids": {
      "students": ["uuid-1", "uuid-2"]
    },
    "meta": {
      "current_page": 1,
      "last_page": 3,
      "per_page": 100,
      "total": 250,
      "server_timestamp": "2026-01-02T00:00:00.000000Z"
    }
  },
  "errors": null
}
```

**Error responses:**
- 400: `SYNC_CHECKPOINT_INVALID`
- 403: `DEVICE_REVOKED`
- 403: `TENANT_MISMATCH`
- 401: `TOKEN_INVALID`

**Database entities:** All 14 shared tables, device_sync_states

**Flutter needs to implement:** Yes — sync download engine

---

### GET /api/v1/sync/status

**Purpose:** Retrieve synchronization status for the current device.

**Auth:** Bearer token required

**Query parameters:**
- `device_uuid`: Device UUID (required)
- `institution_uuid`: Institution UUID (required)

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "device_uuid": "...",
    "institution_uuid": "...",
    "last_downloaded_at": "2026-01-01T00:00:00.000000Z",
    "last_uploaded_at": "2026-01-01T00:00:00.000000Z",
    "last_full_sync_at": "2026-01-01T00:00:00.000000Z",
    "pending_uploads": 5,
    "server_timestamp": "2026-01-02T00:00:00.000000Z"
  },
  "errors": null
}
```

**Database entities:** device_sync_states, devices

**Flutter needs to implement:** Yes

---

### POST /api/v1/sync/checkpoint

**Purpose:** Update synchronization checkpoint after successful sync.

**Auth:** Bearer token required

**Request body:**
```json
{
  "device_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "institution_uuid": "...",
  "scope_key": "full",
  "academic_session_uuid": "...",
  "last_downloaded_at": "2026-01-02T00:00:00.000000Z",
  "last_uploaded_at": "2026-01-02T00:00:00.000000Z",
  "last_full_sync_at": "2026-01-02T00:00:00.000000Z"
}
```

**Validation rules:**
- `device_uuid`: required, uuid, exists in devices
- `institution_uuid`: required, uuid, exists in institutions
- `scope_key`: required, string, max:100
- `academic_session_uuid`: nullable, uuid, exists in academic_sessions
- `last_downloaded_at`: nullable, date
- `last_uploaded_at`: nullable, date
- `last_full_sync_at`: nullable, date

**Success (200):**
```json
{
  "status": "success",
  "message": "Checkpoint updated successfully.",
  "data": {
    "uuid": "...",
    "last_downloaded_at": "2026-01-02T00:00:00.000000Z",
    "last_uploaded_at": "2026-01-02T00:00:00.000000Z",
    "last_full_sync_at": "2026-01-02T00:00:00.000000Z"
  },
  "errors": null
}
```

**Database entities:** device_sync_states

**Flutter needs to implement:** Yes

---

## 5. Account and Access

### GET /api/v1/account/status

**Purpose:** Retrieve current account status for the authenticated user.

**Auth:** Bearer token required

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "user_uuid": "...",
    "status": "active",
    "is_super_user": false,
    "memberships": [
      {
        "institution_uuid": "...",
        "institution_name": "University of Example",
        "role": "lecturer",
        "status": "active"
      }
    ]
  },
  "errors": null
}
```

**Error responses:**
- 403: `ACCOUNT_INACTIVE` / `ACCOUNT_SUSPENDED`

**Database entities:** users, institution_memberships, institutions

**Flutter needs to implement:** Yes — periodic account validation

---

### GET /api/v1/memberships

**Purpose:** Retrieve current institution memberships for the authenticated user.

**Auth:** Bearer token required

**Success (200):**
```json
{
  "status": "success",
  "message": "Request completed successfully.",
  "data": {
    "memberships": [
      {
        "uuid": "...",
        "institution": {
          "uuid": "...",
          "name": "University of Example",
          "type": "university",
          "status": "active"
        },
        "role": "lecturer",
        "status": "active",
        "joined_at": "2026-01-01T00:00:00.000000Z"
      }
    ]
  },
  "errors": null
}
```

**Database entities:** institution_memberships, institutions

**Flutter needs to implement:** Yes

---

## 6. Implementation Status Summary

### Already Implemented (Laravel)
- ApiResponse helper (success/failure/partial/unauthenticated/forbidden/notFound/validationFailure/conflict/tooManyRequests/serverError/serviceUnavailable)
- ErrorCode class (22 constants)
- ApiRequest base FormRequest with 4-field envelope
- BusinessRuleException and SynchronizationException
- Device and DeviceSyncState models
- Sanctum configuration
- Personal access tokens migration
- Users table with UUID and status

### Planned (Not Yet Implemented)
- All API route definitions (routes/api/v1.php is empty)
- All API controllers (directories exist but empty)
- Token-based authentication endpoints
- Device registration endpoints
- Initial data download endpoints
- Synchronization endpoints (upload/download/status/checkpoint)
- Account/membership endpoints
- Flutter HTTP client
- Flutter device registration
- Flutter sync engine

### Requires Additional Backend Functionality
- Synchronization upload/download logic
- Conflict detection and resolution
- Pagination for initial data download
- Device revocation enforcement
- Tenant isolation middleware
- Rate limiting for sync endpoints

### Requires Additional Flutter Functionality
- HTTP client configuration
- Token storage and encryption
- Device registration flow
- Initial data download
- Sync engine (upload/download)
- Conflict handling UI
- Offline queue management (sync_outbox)

---

## 7. Error Response Format

All error responses use the 4-field envelope:

```json
{
  "status": "failure",
  "message": "Human-readable error message.",
  "data": null,
  "errors": {
    "field_name": ["Validation error message."]
  }
}
```

For validation errors (HTTP 422):
```json
{
  "status": "failure",
  "message": "The given data was invalid.",
  "data": null,
  "errors": {
    "email": ["The email field is required."],
    "password": ["The password must be at least 8 characters."]
  }
}
```

For conflict errors (HTTP 409):
```json
{
  "status": "failure",
  "message": "Record was modified on server since last sync.",
  "data": null,
  "errors": {
    "uuid": "record-uuid-123",
    "error_code": "SYNC_CONFLICT"
  }
}
```

---

No application code, migrations, models, or database schemas were modified during this documentation task. All endpoints are proposed/documented only. No controllers, routes, or implementations were created.