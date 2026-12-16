# API Contract Consistency Audit — UniAttend

## Executive Summary

**Audit Date:** 2026-12-15  
**Scope:** Laravel API supporting classes vs. documented API contracts (`api-endpoint-catalogue.md`, `api-authentication-and-device-flow.md`, `api-synchronization-contract.md`) vs. Flutter implementation  
**Result:** **INCONSISTENT** — Laravel has supporting infrastructure (envelope, error codes, exception handling) but **zero API endpoints implemented**; Flutter has **zero networking layer**.

---

## 1. Response Envelope Consistency

| Aspect | Documented Contract | Laravel Implementation | Flutter Implementation | Status |
|--------|---------------------|------------------------|------------------------|--------|
| **Envelope fields** | `status`, `message`, `data`, `errors` | ✅ `ApiResponse` class implements exactly this | ❌ No networking code | ✅ Laravel |
| **Status values** | `success`, `failure`, `partial` | ✅ `ApiResponse::success()` (200), `::failure()` (400+), `::partial()` (200) | ❌ N/A | ✅ Laravel |
| **HTTP status mapping** | Documented per endpoint | ✅ Helper methods: `created` (201), `unauthenticated` (401), `forbidden` (403), `notFound` (404), `validationFailure` (422), `conflict` (409), `tooManyRequests` (429), `serverError` (500), `serviceUnavailable` (503) | ❌ N/A | ✅ Laravel |
| **Validation errors** | 422 with `errors` object keyed by field | ✅ `ApiRequest::failedValidation()` → `ApiResponse::validationFailure()` | ❌ N/A | ✅ Laravel |

**Finding:** Laravel envelope implementation is **fully consistent** with documented contract. No discrepancies found.

---

## 2. Error Code Consistency

### 2.1 ErrorCode Class vs. Documentation

| Error Code | In `ErrorCode.php` | In `api-authentication-and-device-flow.md` Table | In `api-synchronization-contract.md` Table | In Endpoint Specs |
|------------|-------------------|--------------------------------------------------|--------------------------------------------|-------------------|
| DEVICE_REVOKED | ✅ | ✅ | ✅ | ✅ |
| DEVICE_NOT_FOUND | ✅ | ✅ | ✅ | ✅ |
| DEVICE_ALREADY_REGISTERED | ✅ | ✅ | ✅ | ✅ |
| SYNC_CONFLICT | ✅ | ✅ | ✅ | ✅ |
| SYNC_CHECKPOINT_INVALID | ✅ | ✅ | ✅ | ✅ |
| SYNC_INTERRUPTED | ✅ | ✅ | ✅ | ✅ |
| DUPLICATE_RECORD | ✅ | ✅ | ✅ | ✅ |
| RECORD_NOT_FOUND | ✅ | ✅ | ✅ | ✅ |
| RECORD_ALREADY_EXISTS | ✅ | ✅ | ✅ | ✅ |
| INVALID_UUID | ✅ | ✅ | ✅ | ✅ |
| TENANT_MISMATCH | ✅ | ✅ | ✅ | ✅ |
| INSTITUTION_NOT_FOUND | ✅ | ✅ | ✅ | ✅ |
| MEMBERSHIP_NOT_FOUND | ✅ | ✅ | ✅ | ✅ |
| INSUFFICIENT_ROLE | ✅ | ✅ | ✅ | ✅ |
| INVALID_CREDENTIALS | ✅ | ✅ | ✅ | ✅ |
| TOKEN_EXPIRED | ✅ | ✅ | ✅ | ✅ |
| TOKEN_INVALID | ✅ | ✅ | ✅ | ✅ |
| ACCOUNT_INACTIVE | ✅ | ✅ | ✅ | ✅ |
| ACCOUNT_SUSPENDED | ✅ | ✅ | ✅ | ✅ |
| INVALID_REQUEST | ✅ | ✅ | ✅ | ✅ |
| OPERATION_NOT_ALLOWED | ✅ | ✅ | ✅ | ✅ |
| RESOURCE_LOCKED | ✅ | ✅ | ✅ | ✅ |

**Total:** 22 codes in `ErrorCode.php` — **ALL present in both documentation tables**.

### 2.2 Documentation Discrepancy

- **`api-authentication-and-device-flow.md` line 13:** States "`ErrorCode` class with **19 constants**" — **INCORRECT**, actual count is **22**.
- **`api-synchronization-contract.md` line 416:** States "`ErrorCode` class (**19 constants**)" — **INCORRECT**, actual count is **22**.
- **Error code tables in both docs** correctly list all 22 codes.

**Finding:** Error code **definitions are consistent**; documentation **metadata (count) is inconsistent** (says 19, actual 22).

---

## 3. Exception Handling Consistency

| Exception Type | Documented Behavior | Laravel `bootstrap/app.php` Handler | Status |
|----------------|---------------------|--------------------------------------|--------|
| `BusinessRuleException` / `SynchronizationException` | Return `failure` envelope with `errors.code` | ✅ Returns `ApiResponse::failure($msg, ['code' => $e->getErrorCode()], $e->getCode())` | ✅ |
| `ModelNotFoundException` | 404 Not Found | ✅ Returns `ApiResponse::notFound()` | ✅ |
| `AuthenticationException` | 401 Unauthenticated | ✅ Returns `ApiResponse::unauthenticated()` | ✅ |
| `AuthorizationException` | 403 Forbidden | ✅ Returns `ApiResponse::forbidden()` | ✅ |
| `ThrottleRequestsException` | 429 Too Many Requests | ✅ Returns `ApiResponse::tooManyRequests()` | ✅ |
| `ValidationException` | 422 Validation Failed | ✅ Returns `ApiResponse::validationFailure()` | ✅ |
| `HttpResponseException` | Pass through (from `ApiRequest::failedValidation()`) | ✅ Returns `$e->getResponse()` | ✅ |
| Default/Unknown | 500 Internal Server Error | ✅ Returns `ApiResponse::serverError()` | ✅ |

**Finding:** Exception rendering is **fully consistent** with documented contract. JSON rendering triggered for `api/*` routes or JSON-expecting requests.

---

## 4. API Endpoint Implementation Status

### 4.1 Documented Endpoints (from `api-endpoint-catalogue.md`)

| Category | Endpoint | Laravel Routes | Laravel Controllers | Flutter Client | Status |
|----------|----------|----------------|---------------------|----------------|--------|
| **Auth** | `POST /api/v1/auth/login` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `POST /api/v1/auth/logout` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `GET /api/v1/auth/me` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
| **Devices** | `POST /api/v1/devices/register` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `GET /api/v1/devices` | ❌ Empty | ❌ None | ❌ Not needed | **NOT IMPLEMENTED** |
|  | `POST /api/v1/devices/{uuid}/revoke` | ❌ Empty | ❌ None | ❌ Not needed | **NOT IMPLEMENTED** |
|  | `GET /api/v1/devices/{uuid}/sync-state` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
| **Institution Data** | `GET /api/v1/me/institutions` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `GET /api/v1/institutions/{uuid}/academic-sessions` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `GET /api/v1/institutions/{uuid}/data` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `GET /api/v1/academic-sessions/{uuid}/data` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
| **Sync** | `POST /api/v1/sync/upload` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `POST /api/v1/sync/download` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `GET /api/v1/sync/status` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `POST /api/v1/sync/checkpoint` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
| **Account** | `GET /api/v1/account/status` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |
|  | `GET /api/v1/memberships` | ❌ Empty | ❌ None | ❌ None | **NOT IMPLEMENTED** |

**Total:** 18 endpoints documented — **0 implemented** in Laravel, **0 implemented** in Flutter.

### 4.2 Route File State

```
attendance_management_system_web/routes/api/v1.php → EMPTY (1 line, whitespace only)
attendance_management_system_web/app/Http/Controllers/Api/V1/ → NO FILES EXIST
```

---

## 5. Request/Response Format Consistency

### 5.1 Login Endpoint Example

**Documented Request:**
```json
{
  "email": "lecturer@uni.edu",
  "password": "secret123",
  "device": {
    "installation_uuid": "...",
    "device_name": "Pixel 7",
    "platform": "android",
    "app_version": "1.0.0"
  }
}
```

**Documented Validation Rules:**
- `email`: required, email
- `password`: required, string, min:8
- `device.installation_uuid`: required, uuid
- `device.device_name`: required, string, max:255
- `device.platform`: required, in:android,ios,windows,macos,linux
- `device.app_version`: nullable, string, max:30

**Laravel:** No `AuthController`, no `LoginRequest` — **cannot verify**.

**Flutter:** No HTTP client — **cannot verify**.

### 5.2 Sync Upload Endpoint Example

**Documented Request:**
```json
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

**Documented Validation Rules:**
- `device_uuid`: required, uuid, exists in devices
- `institution_uuid`: required, uuid, exists in institutions
- `academic_session_uuid`: nullable, uuid, exists in academic_sessions
- `records`: required, array, min:1, max:100
- `records.*.table`: required, in:14 allowed tables
- `records.*.operation`: required, in:create,update
- `records.*.uuid`: required, uuid
- `records.*.data`: required, object

**Laravel:** No `SyncController`, no `SyncUploadRequest` — **cannot verify**.

**Flutter:** No networking code — **cannot verify**.

---

## 6. Flutter Networking Layer — Complete Gap

### 6.1 Missing Components

| Component | Status | Notes |
|-----------|--------|-------|
| HTTP Client (Dio/http) | ❌ Not installed | No `dio` or `http` in `pubspec.yaml` |
| API Base URL Configuration | ❌ Missing | No config for `/api/v1/` |
| Token Storage/Retrieval | ❌ Partial | `auth_tokens` table exists in SQLite but `SecureTokenStorage.getToken()` is standalone method, not integrated with HTTP client |
| Request/Response Interceptors | ❌ Missing | No Bearer token injection, no envelope parsing |
| Error Handling/Mapping | ❌ Missing | No mapping of HTTP status + `errors.code` to app exceptions |
| Sync Engine | ❌ Missing | No upload/download/checkpoint logic |
| Device Registration Flow | ❌ Missing | No API call after login |

### 6.2 Flutter SQLite Tables (from documentation)

| Table | Registered in `database_service.dart` | Status |
|-------|----------------------------------------|--------|
| `auth_tokens` | ✅ Yes | Encrypted token storage |
| `sync_outbox` | ❌ **NOT REGISTERED** | Defined in `lib/core/sync/tables/sync_outbox_table.dart` but missing from `onCreate` |

**Critical:** `sync_outbox` table will not be created at runtime — sync cannot function.

---

## 7. Laravel Configuration Gaps

| Configuration | Current Value | Required for Contract | Status |
|---------------|---------------|----------------------|--------|
| `config/sanctum.php` → `expiration` | `null` (never expires) | Should be `43200` (30 days) per token expiration policy | ⚠️ **NEEDS UPDATE** |
| `User` model → `HasApiTokens` trait | **MISSING** | Required for `createToken()` | ⚠️ **MISSING TRAIT** |
| `personal_access_tokens` migration | Has `expires_at` column | ✅ Matches contract | ✅ |
| API Middleware (tenant isolation, device revocation) | Not created | Required per sync contract | ❌ **MISSING** |

---

## 8. Pagination Format Consistency

| Aspect | Documented | Laravel Paginator Default | Status |
|--------|------------|---------------------------|--------|
| Format | `{ data, links, meta }` | ✅ Laravel default matches | ✅ |
| Meta fields | `current_page`, `last_page`, `per_page`, `total` | ✅ Laravel default matches | ✅ |
| Sync download `server_timestamp` | Included in `meta` | Not implemented (no endpoint) | ⚠️ **PENDING** |

---

## 9. Synchronization Contract Specific Checks

| Contract Requirement | Documented | Laravel Support | Flutter Support | Status |
|---------------------|------------|-----------------|-----------------|--------|
| UUID-based identification | ✅ All endpoints | `HasUuid` trait on models | `UuidUtil.generate()` | ✅ Ready |
| Checkpoint-based sync | ✅ `device_sync_states` | Model exists | Not implemented | ⚠️ Laravel ready |
| Idempotent uploads | ✅ Specified | Not implemented | Not implemented | ❌ Pending |
| Partial batch success | ✅ `partial` status | `ApiResponse::partial()` exists | Not implemented | ✅ Laravel ready |
| Conflict detection (updated_at) | ✅ Optimistic locking | Not implemented | Not implemented | ❌ Pending |
| Soft-delete sync (`deleted_uuids`) | ✅ Specified | Not implemented | Not implemented | ❌ Pending |
| Pagination (100 default, 500 max) | ✅ Specified | Laravel paginator supports | Not implemented | ✅ Laravel ready |

---

## 10. Summary of Inconsistencies

| # | Category | Severity | Description |
|---|----------|----------|-------------|
| 1 | **Documentation** | Low | `ErrorCode` count stated as 19 in two docs; actual is 22 |
| 2 | **Laravel Routes** | Critical | `routes/api/v1.php` empty — **zero endpoints** |
| 3 | **Laravel Controllers** | Critical | `app/Http/Controllers/Api/V1/` empty — **zero controllers** |
| 4 | **Laravel User Model** | High | Missing `HasApiTokens` trait — token creation will fail |
| 5 | **Laravel Sanctum Config** | Medium | `expiration: null` — tokens never expire; should be 30 days (43200) |
| 6 | **Laravel Middleware** | High | No tenant isolation, device revocation, rate limiting middleware |
| 7 | **Flutter Networking** | Critical | **Zero HTTP client, zero API calls, zero envelope parsing** |
| 8 | **Flutter sync_outbox** | High | Table defined but **not registered in DB service** — won't be created |
| 9 | **Flutter Token Integration** | High | `SecureTokenStorage.getToken()` exists but not wired to HTTP client |
| 10 | **Request/Response Validation** | Medium | Cannot verify endpoint-specific validation rules (no controllers) |

---

## 11. Recommendations

### Immediate (Blockers)
1. **Add `HasApiTokens` trait to User model** — without this, `createToken()` fails.
2. **Set `sanctum.expiration = 43200`** in `config/sanctum.php` — aligns with documented 30-day policy.
3. **Register `sync_outbox` table** in Flutter `database_service.dart` `onCreate()`.
4. **Create Laravel API routes** in `routes/api/v1.php` for all 18 documented endpoints.
5. **Create Laravel API controllers** in `app/Http/Controllers/Api/V1/`.

### Short-Term
6. **Implement Flutter HTTP client** (Dio recommended) with:
   - Base URL configuration
   - Bearer token interceptor (using `SecureTokenStorage.getToken()`)
   - Response envelope parsing (`status`, `message`, `data`, `errors`)
   - Error code mapping to app exceptions
7. **Implement Laravel middleware** for:
   - Tenant isolation (institution membership check)
   - Device revocation enforcement
   - Rate limiting on sync endpoints
8. **Fix documentation** — update ErrorCode count from 19 to 22 in both docs.

### Verification
9. **Run `flutter analyze` and `flutter test`** in user environment to confirm zero errors.
10. **Run Laravel tests** (once `pdo_sqlite` or MySQL configured) to verify endpoint contracts.

---

## 12. Conclusion

**Laravel supporting infrastructure (envelope, error codes, exceptions) is CONSISTENT with documented contracts.**

**Laravel API endpoints are 0% IMPLEMENTED** — routes and controllers do not exist.

**Flutter networking layer is 0% IMPLEMENTED** — no HTTP client, no API integration, sync_outbox table unregistered.

**Critical gaps:** User model missing `HasApiTokens`, Sanctum expiration not configured, Flutter sync_outbox unregistered.

**Next step:** Implement Laravel API controllers and routes per `api-endpoint-catalogue.md`, then build Flutter HTTP client and sync engine to match.