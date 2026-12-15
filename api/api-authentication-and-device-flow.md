# API Authentication and Device Flow — UniAttend

## 1. Authentication Architecture

### Current Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Laravel Sanctum | Configured | `config/sanctum.php` exists; Bearer token support available |
| Token-based API auth | Not implemented | No API login endpoint exists; `routes/api/v1.php` is empty |
| Session-based auth | Implemented | Web routes use session guard (`auth:sanctum` middleware) |
| API response envelope | Implemented | `ApiResponse` helper with 4-field envelope |
| Error codes | Defined | `ErrorCode` class with 19 constants |
| API request validation | Implemented | `ApiRequest` base FormRequest with 4-field envelope |
| API controllers | Not implemented | `app/Http/Controllers/Api/V1/` directories are empty |
| API middleware | Not implemented | No API-specific middleware beyond Sanctum |
| Flutter auth token storage | Implemented | `auth_tokens` table in SQLite (encrypted token + key); `SecureTokenStorage.getToken()` available as separate method |
| Flutter API client | Not implemented | No HTTP client for API calls in Flutter |

### Authentication Model

- **Laravel is the central authority** for authentication and permissions.
- **Flutter must work offline** after successful authentication.
- **Initial login requires internet access.**
- **Flutter sends Laravel-issued bearer tokens** for protected requests.
- **Multiple devices per lecturer** must be supported.

---

## 2. Authentication Flow

### 2.1 Login Flow

```
1. User opens Flutter app → no valid token → show login screen
2. User enters email + password → Flutter sends POST /api/v1/auth/login
3. Laravel validates credentials → checks account status
4. On success: Laravel creates Sanctum personal access token
5. Laravel returns token + user info + institution memberships
6. Flutter stores encrypted token in auth_tokens table (secure storage)
7. Flutter performs initial data download (see Initial Data Download)
8. Flutter app is now fully offline-capable
```

### 2.2 Token Handling

- **Token type:** Laravel Sanctum personal access token
- **Storage:** Encrypted in Flutter SQLite `auth_tokens` table (encrypted_token + encryption_key)
- **Retrieval:** `SecureTokenStorage.getToken()` method decrypts and returns the token
- **Transmission:** `Authorization: Bearer <token>` header on all protected requests
- **Expiration:** Configurable via `sanctum.expiration` (currently `null` = no expiration)
- **Revocation:** Token can be revoked server-side; Flutter checks on next sync attempt

### 2.3 Session Validation

- Flutter calls `GET /api/v1/auth/me` to validate token and retrieve current user state
- If token is invalid/expired: `401 Unauthenticated` → Flutter clears token, redirects to login
- If account is inactive/suspended: `403 Forbidden` with `ACCOUNT_INACTIVE` / `ACCOUNT_SUSPENDED` error code

### 2.4 Logout Flow

```
1. User initiates logout
2. Flutter sends POST /api/v1/auth/logout (with bearer token)
3. Laravel revokes the current token
4. Flutter clears encrypted token from auth_tokens table
5. Flutter optionally clears local domain data (or retains for re-login)
6. Redirect to login screen
```

---

## 3. Device Registration Flow

### 3.1 Device Registration

Device registration is a prerequisite for synchronization. Each Flutter installation registers itself as a device.

```
1. After successful login, Flutter generates installation_uuid (stable per install)
2. Flutter sends POST /api/v1/devices/register with device info
3. Laravel creates Device record linked to user
4. Laravel returns device_id and device_uuid
5. Flutter stores device info locally (in-memory or local config)
6. Device is now authorized for sync operations
```

### 3.2 Device Information Collected

| Field | Source | Example |
|-------|--------|---------|
| installation_uuid | Generated on first app launch | UUID v4 |
| device_name | OS-provided | "Pixel 7" |
| platform | OS-detected | "android", "ios" |
| app_version | Build version | "1.0.0" |

### 3.3 Device Revocation

```
1. Admin revokes device (via web dashboard or API)
2. Laravel sets revoked_at on Device record
3. On next sync attempt, Flutter receives 403 DEVICE_REVOKED
4. Flutter clears token and local data, redirects to login
```

### 3.4 Device Sync State

Each device tracks sync checkpoints per institution and scope:

```
DeviceSyncState:
- device_id → devices.id
- institution_id → institutions.id
- scope_key → scope identifier (e.g., "full", "academic_session:123")
- academic_session_id → academic_sessions.id (nullable, for session-scoped sync)
- last_downloaded_at → timestamp
- last_uploaded_at → timestamp
- last_full_sync_at → timestamp
```

---

## 4. Session Lifecycle

### 4.1 Offline Operation

After initial authentication and data download:
- Flutter operates fully offline using SQLite
- All CRUD operations (create attendance, create lecture sessions, etc.) happen locally
- Changes are tracked in `sync_outbox` table for later upload
- No network calls are made during normal operation

### 4.2 Sync Trigger

Synchronization is triggered:
- Manually by user (pull-to-refresh, sync button)
- Automatically when network becomes available
- Periodically (configurable interval)

### 4.3 Token Expiry

- If `sanctum.expiration` is set, tokens expire after N minutes
- On expired token: `401 TOKEN_EXPIRED` → Flutter redirects to login
- User must re-authenticate (internet required)
- Local data is retained; re-download is not required if token is refreshed

### 4.4 Account Status Changes

- If account becomes `inactive` or `suspended`: `403 ACCOUNT_INACTIVE` / `ACCOUNT_SUSPENDED`
- Flutter must clear token and redirect to login
- Local data may be retained for re-login

---

## 5. Error Codes (from ErrorCode class)

| Code | Meaning | HTTP Status |
|------|---------|-------------|
| DEVICE_REVOKED | Device has been revoked | 403 |
| DEVICE_NOT_FOUND | Device not registered | 404 |
| DEVICE_ALREADY_REGISTERED | Installation already registered | 409 |
| SYNC_CONFLICT | Synchronization conflict detected | 409 |
| SYNC_CHECKPOINT_INVALID | Sync checkpoint is invalid or stale | 400 |
| SYNC_INTERRUPTED | Sync was interrupted | 500 |
| DUPLICATE_RECORD | Record already exists | 409 |
| RECORD_NOT_FOUND | Record not found | 404 |
| RECORD_ALREADY_EXISTS | Record already exists | 409 |
| INVALID_UUID | UUID format is invalid | 400 |
| TENANT_MISMATCH | Institution/tenant mismatch | 403 |
| INSTITUTION_NOT_FOUND | Institution not found | 404 |
| MEMBERSHIP_NOT_FOUND | Membership not found | 404 |
| INSUFFICIENT_ROLE | User lacks required role | 403 |
| INVALID_CREDENTIALS | Login credentials invalid | 401 |
| TOKEN_EXPIRED | Token has expired | 401 |
| TOKEN_INVALID | Token is invalid | 401 |
| ACCOUNT_INACTIVE | Account is inactive | 403 |
| ACCOUNT_SUSPENDED | Account is suspended | 403 |
| INVALID_REQUEST | General invalid request | 400 |
| OPERATION_NOT_ALLOWED | Operation not permitted | 403 |
| RESOURCE_LOCKED | Resource is locked | 423 |

---

## 6. Existing Implementation Status

### Implemented
- ApiResponse helper with 4-field envelope (status, message, data, errors)
- ErrorCode class with 19 constants
- ApiRequest base FormRequest with validation error formatting
- BusinessRuleException and SynchronizationException classes
- Device and DeviceSyncState Eloquent models
- Sanctum configuration
- Flutter auth_tokens table (encrypted storage)
- Flutter sync_outbox table (defined but not registered in DB service)

### Not Implemented
- API route definitions (routes/api/v1.php is empty)
- API controllers (all directories empty)
- Token-based authentication endpoints
- Device registration endpoints
- Initial data download endpoints
- Synchronization endpoints
- Flutter HTTP client for API calls
- Flutter device registration
- Flutter sync engine

---

## 7. Security Considerations

- All protected endpoints require `Authorization: Bearer <token>` header
- Tokens are issued by Laravel Sanctum and stored encrypted in Flutter
- Device revocation is enforced at sync time (not at every request)
- Account status is checked on token validation
- Institution/tenant isolation enforced via middleware (planned)
- No passwords stored in Flutter SQLite (secure storage only)
- CSRF protection not needed for Bearer token auth (stateless)

---

No application code, migrations, models, or database schemas were modified during this documentation task.