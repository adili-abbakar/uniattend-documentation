# First-Login and Provisioning Documentation Audit — UniAttend

## 1. Documents Created

| File | Purpose |
|------|---------|
| `first-login-and-authentication-flow.md` | First login, subsequent launches, logout |
| `device-registration-and-management-flow.md` | Device registration, revocation, sync state |
| `initial-provisioning-flow.md` | Complete initial data download sequence |
| `provisioning-failure-and-recovery.md` | Failure scenarios, recovery, checkpoints |

## 2. Source Files Inspected

### Laravel
- `app/Models/User.php` — status cast to AccountStatus enum
- `app/Models/Institution.php` — status cast to InstitutionStatus enum
- `app/Models/Device.php`, `DeviceSyncState.php`
- `config/sanctum.php` — expiration null, guard web
- `routes/api.php`, `routes/api/v1.php` — v1 empty
- `app/Http/Controllers/Api/` — all empty
- `app/Support/Api/ApiResponse.php`, `ErrorCode.php`
- `app/Policies/*.php` — 16 policies

### Flutter
- `lib/features/auth/tables/auth_token_table.dart` — encrypted token storage
- `lib/core/security/secure_token_storage.dart` — AES encryption, single-row storage
- `lib/data/database/database_service.dart` — schema v5, 14+ tables
- `lib/core/sync/tables/sync_outbox_table.dart` — defined but not registered
- `lib/features/*/tables/*_table.dart` — 14 domain tables

### Documentation
- `api/api-endpoint-catalogue.md`
- `api/api-authentication-and-device-flow.md`
- `api/api-synchronization-contract.md`
- `api/authorization-policy-verification-report.md`

## 3. Documentation Stage Complete

**Yes.** All four requested documents created. Consistent with existing API catalogue and sync contract. No contradictions found.

## 4. Approved Decisions (2026-12-15)

1. **Account isolation** — One active account per installation; data retained on logout; cached data associated with account/institution context; switching never exposes other account's data; pending outbox records isolated.
2. **Token reuse during re-provisioning** — Reuse existing valid token; validate with Laravel when online; reuse device registration; no unnecessary tokens; new login when invalid.
3. **Partial checkpoint saving** — Checkpoints saved per completed scope; never for incomplete scope; only after all pages committed; retries idempotent.
4. **Offline access with partial data** — Restricted offline access to downloaded data; clearly indicate incomplete; attendance only when necessary data available; incomplete never treated as successful.

## 4a. Remaining Unresolved Decisions

1. Revoked device re-registration (allow vs. block).
2. Conflict resolution strategy (server-wins vs. user-prompted).
3. `scanned_at` column on Laravel attendance_records (needed for sync).

## 5. Future Laravel Implementation Tasks

- Implement auth endpoints (login, logout, me)
- Implement device registration endpoints
- Implement initial data download endpoints (institution data, session data)
- Implement sync endpoints (upload, download, checkpoint, status)
- Add `scanned_at` to attendance_records migration (if needed)
- Register policies in AppServiceProvider
- Implement tenant isolation middleware

## 6. Future Flutter Implementation Tasks

- Create login screen and auth service
- Implement HTTP client with bearer token
- Implement device registration flow
- Implement initial provisioning service
- Register `sync_outbox` in database_service.dart
- Add missing columns to users/institutions/institution_memberships tables
- Implement sync engine (upload/download)
- Implement account isolation strategy

## 7. Confirmation

No application code, routes, controllers, migrations, or database structures were changed. This was a documentation-only task. All changes are under `uniattend-documentation/api/`.