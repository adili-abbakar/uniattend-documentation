# Authentication Token Expiration — Database Requirements Audit

**Project:** UniAttend  
**Date:** 2026-12-15  
**Scope:** Laravel Sanctum + Flutter SQLite token storage

---

## 1. Existing Laravel Token Implementation

### 1.1 Sanctum Installation Status

| Aspect | Status | Details |
|--------|--------|---------|
| Package | ✅ Installed | `laravel/sanctum: ^4.0` in composer.json |
| Configuration | ✅ Configured | `config/sanctum.php` exists |
| Migration | ✅ Exists | `2026_11_30_144535_create_personal_access_tokens_table.php` |
| Table Schema | ✅ Standard | Includes `expires_at` timestamp column |
| User Model | ❌ **Missing `HasApiTokens`** | Required for token functionality |
| API Controllers | ❌ None | `routes/api/v1.php` is empty |
| Expiration Config | ❌ Disabled | `expiration: null` (tokens never expire) |

### 1.2 `personal_access_tokens` Table Schema

```php
// 2026_11_30_144535_create_personal_access_tokens_table.php
Schema::create('personal_access_tokens', function (Blueprint $table) {
    $table->id();
    $table->morphs('tokenable');           // tokenable_id, tokenable_type
    $table->text('name');                   // e.g., "flutter-app"
    $table->string('token', 64)->unique();  // hashed token
    $table->text('abilities')->nullable();  // not used currently
    $table->timestamp('last_used_at')->nullable();
    $table->timestamp('expires_at')->nullable()->index();  // <-- KEY COLUMN
    $table->timestamps();
});
```

**Key Finding:** The `expires_at` column **already exists** and is indexed. No migration needed for Laravel database.

### 1.3 Sanctum Expiration Mechanism

| Mechanism | How It Works |
|-----------|--------------|
| Config `expiration` | Minutes until token expires. Overrides per-token `expires_at`. Applied globally. |
| Per-token `expires_at` | Set when creating token via `$user->createToken(name, abilities, expiresAt)`. |
| Middleware Check | `EnsureTokenIsValid` middleware compares `expires_at` (or config `expiration`) vs `now()`. |
| Expired Token Response | 401 Unauthorized with `token_expired` error. |

**Important:** Setting `config/sanctum.php` `expiration` to 43200 (30 days) enables expiration **without any database changes**. Sanctum handles it automatically.

### 1.4 Missing Laravel Implementation

| Component | Status | Required For Expiration? |
|-----------|--------|--------------------------|
| `HasApiTokens` trait on User | ❌ Missing | **YES** — enables `createToken()`, `tokens()`, `currentAccessToken()` |
| Login API endpoint | ❌ Missing | **YES** — issues token on credential validation |
| Logout API endpoint | ❌ Missing | **YES** — revokes current token |
| Token validation endpoint | ❌ Missing | **YES** — `GET /api/v1/auth/me` for session check |
| Device registration endpoint | ❌ Missing | No — separate from token expiration |

---

## 2. Existing Flutter Token Storage Implementation

### 2.1 `auth_tokens` SQLite Table

```dart
// lib/features/auth/tables/auth_token_table.dart
CREATE TABLE auth_tokens (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    encrypted_token TEXT NOT NULL,
    encryption_key TEXT NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
)
```

**Current Fields:**
| Column | Purpose |
|--------|---------|
| `id` | Single-row slot (hardcoded `id=1`) |
| `encrypted_token` | AES-256-GCM encrypted Sanctum token |
| `encryption_key` | Base64-encoded encryption key (stored with ciphertext) |
| `created_at` | Local timestamp when token stored |
| `updated_at` | Local timestamp when token updated |

**Missing Fields (for expiration handling):**
| Field | Required? | Reason |
|-------|-----------|--------|
| `expires_at` | **NO** | Laravel is authority; Flutter doesn't enforce expiration |
| `user_uuid` | **NO** | Single-account design; account isolation handled at app level |
| `device_uuid` | **NO** | Stored separately in local config |
| `token_type` | **NO** | Always Sanctum personal access token |

### 2.2 `SecureTokenStorage` Behavior

```dart
// Current implementation
Future<void> storeToken(String token) async {
    // Generates NEW encryption key each time
    // Stores encrypted_token + encryption_key + created_at/updated_at
}

Future<String?> getToken() async {
    // Decrypts and returns token — NO expiration check
}

Future<bool> hasToken() async {
    // Only checks row existence — NO expiration check
}
```

**Key Finding:** Flutter **does not** and **should not** independently enforce token expiration. Laravel is the sole authority. Flutter only needs to:
1. Store/retrieve token securely
2. Handle 401 responses from Laravel
3. Clear local token on 401/403

---

## 3. Required Database Changes Evaluation

### A. Laravel-Only Changes

| Change | Classification | Reason |
|--------|----------------|--------|
| Add `HasApiTokens` to User model | **REQUIRED** | Enables token creation/revocation |
| Set `sanctum.expiration = 43200` (30 days) | **REQUIRED** | Activates expiration policy |
| Create login/logout/me API endpoints | **REQUIRED** | Core auth flow |
| Add `expires_at` to token creation | **OPTIONAL** | Config `expiration` overrides; per-token only needed for variable expiry |
| Add `abilities` to tokens | **UNNECESSARY** | Not used in current architecture |
| New migration for `personal_access_tokens` | **UNNECESSARY** | `expires_at` column already exists |

### B. Flutter-Only Changes

| Change | Classification | Reason |
|--------|----------------|--------|
| Add `expires_at` to `auth_tokens` table | **UNNECESSARY** | Laravel is authority; Flutter only reacts to 401 |
| Add `user_uuid` to `auth_tokens` | **UNNECESSARY** | Single-account design; isolation at app level |
| Store token creation time locally | **OPTIONAL** | Only for UI display (e.g., "token expires in X days") |
| Update `getToken()` to check local expiry | **UNNECESSARY** | Duplicates server authority; race conditions |
| New table for token metadata | **UNNECESSARY** | Over-engineering; single token slot sufficient |

### C. Shared Database Changes

| Change | Classification | Reason |
|--------|----------------|--------|
| Sync token expiration between platforms | **UNNECESSARY** | Laravel owns expiration; Flutter trusts 401 |
| Shared token blacklist table | **UNNECESSARY** | Sanctum handles revocation via `expires_at`/deletion |

### D. New Tables

| Proposed Table | Classification | Reason |
|----------------|----------------|--------|
| `token_sessions` | **UNNECESSARY** | `personal_access_tokens` + `devices` already track this |
| `refresh_tokens` | **UNNECESSARY** | Sanctum doesn't use refresh tokens; re-login issues new token |
| `device_sessions` | **UNNECESSARY** | `device_sync_states` + `devices` cover device tracking |

---

## 4. Expected 30-Day Expiration Behavior

### 4.1 Flow Diagram

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Flutter    │     │   Laravel   │     │  Flutter    │
│  (Client)   │     │  (Server)   │     │  (Client)   │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       │ POST /login       │                   │
       │ (email, pass,     │                   │
       │  device_info)     │                   │
       ├──────────────────►│                   │
       │                   │ Validate creds    │
       │                   │ Check account     │
       │                   │ status=ACTIVE     │
       │                   │                   │
       │                   │ createToken(name, │
       │                   │  abilities,       │
       │                   │  expiresAt=+30d)  │
       │                   │                   │
       │ ◄─────────────────│ {token, user,     │
       │                   │  memberships,     │
       │                   │  device}          │
       │                   │                   │
       │ SecureToken       │                   │
       │ Storage.store()   │                   │
       │                   │                   │
       │ GET /api/...      │                   │
       │ Authorization:    │                   │
       │ Bearer <token>    │                   │
       ├──────────────────►│                   │
       │                   │ Middleware checks │
       │                   │ token.expires_at  │
       │                   │ vs now()          │
       │                   │                   │
       │ ◄─────────────────│ 200 OK / 401      │
       │                   │ (if expired)      │
       │                   │                   │
       │ [On 401]          │                   │
       │ deleteToken()     │                   │
       │ Show login        │                   │
       │                   │                   │
```

### 4.2 Step-by-Step Behavior

| Step | Action | Laravel Responsibility | Flutter Responsibility |
|------|--------|------------------------|------------------------|
| 1 | Login request | Validate credentials, account status | Send credentials + device info |
| 2 | Token creation | `createToken('flutter', [], now()->addDays(30))` | Receive token in response |
| 3 | Token storage | None | `SecureTokenStorage.storeToken()` — encrypt + store |
| 4 | API request | None | Attach `Authorization: Bearer <token>` |
| 5 | Token validation | **Check `expires_at` ≤ now() → 401 if expired** | Send request |
| 6 | On 401 `TOKEN_EXPIRED` | None | `deleteToken()`, clear session, show login |
| 7 | Re-login | Issue new token (new `expires_at`) | Repeat from step 1 |

### 4.3 Offline Token Expiration

**Scenario:** Token expires while device is offline.

| Phase | Behavior |
|-------|----------|
| **Offline** | Flutter allows full offline access using cached data. No token validation occurs. |
| **Online again** | First sync/API call → Laravel returns 401 `TOKEN_EXPIRED` |
| **Flutter response** | `SecureTokenStorage.deleteToken()`, clear session, redirect to login |
| **Local data** | **Retained** — academic data, pending outbox unchanged |
| **Account isolation** | New login = new token, new provisioning. Old outbox entries **never uploaded under new account** (app-level enforcement) |

**No automatic token refresh.** Sanctum personal access tokens are single-use; expired = re-authenticate.

---

## 5. Security Considerations

### 5.1 Token Expiration vs Revocation

| Aspect | Token Expiration | Token Revocation |
|--------|------------------|------------------|
| Trigger | Time-based (30 days) | Manual (admin/user action) |
| Mechanism | `expires_at` timestamp | `DELETE FROM personal_access_tokens` or `revoked_at` on Device |
| Effect | Token rejected on next use | Token rejected immediately |
| Flutter handling | 401 on next request | 401 on next sync (`DEVICE_REVOKED`) |
| Local data | Retained | Retained (per approved design) |

### 5.2 Logout Behavior

```
User initiates logout
       │
       ▼
Flutter: POST /api/v1/auth/logout (Bearer token)
       │
       ▼
Laravel: $request->user()->currentAccessToken()->delete()
       │
       ▼
Flutter: SecureTokenStorage.deleteToken()
       │
       ▼
Result: Token revoked server-side + removed locally
        Academic data RETAINED in SQLite
        Next login = new token, new provisioning
```

### 5.3 Device Revocation

```
Admin revokes device in Laravel
       │
       ▼
Laravel: device->revoked_at = now()
       │
       ▼
Next Flutter sync: 403 DEVICE_REVOKED
       │
       ▼
Flutter: deleteToken() + clear local session + redirect to login
       │
       ▼
Local academic data RETAINED (per approved design)
       │
       ▼
Re-login: New device registration (new Device record, old stays revoked)
```

### 5.4 Multiple Devices

| Scenario | Behavior |
|----------|----------|
| Lecturer has phone + tablet | Each device = separate `Device` record + separate Sanctum token |
| Token expires on phone | Only phone token expired; tablet token unaffected |
| Device revoked | Only that device revoked; other devices unaffected |
| Re-login on revoked device | New Device record created; old stays revoked |

### 5.5 Re-authentication & Account Isolation

| Protection | Implementation |
|------------|----------------|
| Old token never reused | Sanctum tokens are opaque; expired token deleted from DB |
| Account switch never exposes old data | `SecureTokenStorage.deleteToken()` on logout/switch; app-level enforcement |
| Pending outbox isolation | Outbox entries created under current account; app ensures never uploaded under different account |
| Local data retention | SQLite retains academic data; new provisioning overwrites/upserts by UUID |

---

## 6. Final Deliverable

### 6.1 Summary of Database Requirements

| Component | Current State | Changes Needed | Classification |
|-----------|---------------|----------------|----------------|
| Laravel `personal_access_tokens` | Has `expires_at` column | **None** | — |
| Laravel `config/sanctum.php` | `expiration: null` | Set `expiration: 43200` | **REQUIRED** |
| Laravel `User` model | Missing `HasApiTokens` | Add trait | **REQUIRED** |
| Flutter `auth_tokens` table | No expiration fields | **None needed** | **UNNECESSARY** |
| Flutter `SecureTokenStorage` | No local expiry check | **None needed** | **UNNECESSARY** |
| New tables | None exist | **None needed** | **UNNECESSARY** |

### 6.2 Migration Requirements

| Migration | Required? | Details |
|-----------|-----------|---------|
| Laravel: Add `expires_at` to `personal_access_tokens` | **NO** | Already exists in migration |
| Laravel: Add `HasApiTokens` to User | **YES** | Model change only (no DB migration) |
| Flutter: Add `expires_at` to `auth_tokens` | **NO** | Not needed; Laravel is authority |
| Flutter: New token metadata table | **NO** | Over-engineering |

### 6.3 Implementation Checklist (Laravel Only)

| # | Task | File | Status |
|---|------|------|--------|
| 1 | Add `HasApiTokens` trait to User | `app/Models/User.php` | **REQUIRED** |
| 2 | Set `expiration: 43200` in Sanctum config | `config/sanctum.php` | **REQUIRED** |
| 3 | Create `POST /api/v1/auth/login` endpoint | New controller | **REQUIRED** |
| 4 | Create `POST /api/v1/auth/logout` endpoint | New controller | **REQUIRED** |
| 5 | Create `GET /api/v1/auth/me` endpoint | New controller | **REQUIRED** |
| 6 | Token creation with `expiresAt` | In login controller | **REQUIRED** |
| 7 | Error code `TOKEN_EXPIRED` handling | In middleware/response | **REQUIRED** |

### 6.4 Flutter Responsibilities

| # | Task | Classification |
|---|------|----------------|
| Store/retrieve encrypted token | **EXISTING** (implemented) |
| Handle 401 `TOKEN_EXPIRED`/`TOKEN_INVALID` | **REQUIRED** (not yet implemented) |
| Handle 403 `DEVICE_REVOKED`/`ACCOUNT_INACTIVE` | **REQUIRED** (not yet implemented) |
| Clear token + redirect to login on auth failure | **REQUIRED** (not yet implemented) |
| Retain academic data on token expiry | **EXISTING** (by design) |
| Never upload outbox under different account | **REQUIRED** (app-level enforcement) |

---

## 7. Risks and Unresolved Decisions

| Risk | Impact | Mitigation |
|------|--------|------------|
| **No refresh token** | User must re-enter credentials every 30 days | Acceptable for security; lecturer workflow accommodates |
| **Offline expiry undetected** | Expired token used offline until next sync | Acceptable — server rejects on reconnect; local data safe |
| **Clock skew** | Device time ≠ server time | Sanctum uses server time for `expires_at`; Flutter doesn't validate locally |
| **Multiple simultaneous tokens** | `auth_tokens` only stores 1 token (id=1) | Single-account design; re-login replaces token |
| **Token prefix** | `SANCTUM_TOKEN_PREFIX` not set | Optional; set for secret scanning detection |

### Unresolved Decisions Requiring Approval

| # | Decision | Options | Recommendation |
|---|----------|---------|----------------|
| 1 | **Expiration duration** | 7 days / 30 days / 90 days / configurable | 30 days (balance security/usability) |
| 2 | **Sliding vs fixed expiration** | Fixed (30 days from issue) / Sliding (reset on use) | Fixed — simpler, predictable |
| 3 | **Grace period** | None / 24 hours / 7 days | None — clean boundary |
| 4 | **Remember me / extend expiry** | No / Yes (longer expiry option) | No — re-authentication is intentional |

---

## 8. Final Recommendation

### ✅ Proceed with 30-Day Expiration Using Sanctum Native Features

**No database migrations required** for token expiration. The `personal_access_tokens` table already has the `expires_at` column. Sanctum's config `expiration` setting handles the policy globally.

### Required Changes (Code Only, No DB)

| Platform | Changes |
|----------|---------|
| **Laravel** | 1. Add `HasApiTokens` to User model<br>2. Set `expiration: 43200` in `config/sanctum.php`<br>3. Implement login/logout/me API endpoints<br>4. Create tokens with `expiresAt: now()->addDays(30)` |
| **Flutter** | 1. Handle 401/403 responses in HTTP client<br>2. Clear token + redirect to login on auth failure<br>3. No database changes to `auth_tokens` |

### Database Changes Classification

| Proposed Change | Classification |
|-----------------|----------------|
| Laravel `personal_access_tokens` columns | **UNNECESSARY** (already exists) |
| Laravel `sanctum.expiration` config | **REQUIRED** (code config) |
| Laravel `HasApiTokens` trait | **REQUIRED** (model code) |
| Flutter `auth_tokens.expires_at` column | **UNNECESSARY** |
| Flutter `auth_tokens.user_uuid` column | **UNNECESSARY** |
| New `refresh_tokens` table | **UNNECESSARY** |
| New `token_sessions` table | **UNNECESSARY** |
| New `device_sessions` table | **UNNECESSARY** |

### Approval Needed

1. **30-day fixed expiration** (vs 7/90 days)
2. **No sliding window** (fixed from issue time)
3. **No grace period** (immediate expiry)
4. **No "remember me" extension** (full re-auth required)

**The 30-day token expiration policy can be implemented entirely within Sanctum's existing functionality with zero database schema changes.**