# Architectural Decisions Review — ND-001 through ND-008

**Project:** UniAttend Attendance Management System  
**Review Date:** 2026-12-17  
**Scope:** 8 outstanding architectural decisions from `database-findings-reconciliation-report.md`  
**Status:** All decisions PENDING — no decisions approved or rejected  
**Constraint:** Audit only — no source code, schema, or documentation modifications  
**Approved architecture preserved:** UUID as cross-system identity; no `scanned_at`/`updated_at` introduced into `attendance_records`

---

## Decision Review Process

Each decision below includes:
1. The problem requiring a decision
2. Current Flutter implementation (verified against source)
3. Current Laravel implementation (verified against source)
4. Existing documented architectural expectations
5. Available options
6. Advantages and disadvantages of each option
7. Impact on database schemas and migrations
8. Impact on Flutter–Laravel synchronization
9. Recommended option with technical justification
10. Affected database corrections (from reconciliation report)

**All recommendations are advisory only. No decision is approved.**

---

## ND-001: attendance_records.status in Flutter

### 1. Decision ID and Title
**ND-001** — `attendance_records.status` in Flutter: sync direction and Laravel promotion

### 2. Problem Requiring Decision
Flutter's `attendance_records` table has a `status` TEXT NOT NULL column (value `'present'`, AttendanceRecordStatus enum has only `present`). Laravel's `attendance_records` has no `status` column — attendance is binary (existence of a record = present; absence = soft-deleted). The sync direction for this Flutter-only column is undefined. If participation monitoring (late/excused/absent) is ever introduced, Laravel needs a corresponding column.

### 3. Current Flutter Implementation
**File:** `lib/features/attendance/attendance/tables/attendance_record_table.dart`
```dart
static const String status = 'status';
// ...
$status TEXT NOT NULL,
```
- Column: `status` TEXT NOT NULL
- Model: `AttendanceRecordStatus` enum has only `present` value
- No CHECK constraint on database level
- Immutable design: `created_at` + `deleted_at` only (no `updated_at`, no `scanned_at`)

### 4. Current Laravel Implementation
**File:** `database/migrations/2026_12_03_152811_create_attendance_records_table.php`
```php
$table->timestamp('created_at')->useCurrent();
$table->softDeletes();
```
- No `status` column
- No `scanned_at` column
- No `updated_at` column (uses explicit `created_at` + `softDeletes()`, not `timestamps()`)
- Model `AttendanceRecord.php` missing `const UPDATED_AT = null;` (verified defect, separate P0 correction)

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `api-synchronization-contract.md` | §15 Decision 6 | "Keep Flutter-local (no participation monitoring)" — OPEN decision, not approved |
| `schema-reconciliation-proposal.md` | §2.14 | "Keep Flutter's `status` as Flutter-local... do not promote to shared unless participation tracking is agreed upon" |
| `identifier-and-data-type-consistency-audit.md` | §3.14 | Flutter `status` has no Laravel equivalent; Laravel treats existence = present |
| `database-acceptance-correction-plan.md` | §1.5E | "Architectural decision required" — recommend adding to Laravel |

### 6. Available Options

**Option A: Add `status` to Laravel + sync bidirectional**
- Add `status` TEXT column to Laravel `attendance_records` migration
- Flutter's `status` synced to/from Laravel
- Enables participation monitoring (late/excused/absent) in future

**Option B: Remove `status` from Flutter**
- Drop `status` column from Flutter `attendance_records`
- Attendance becomes binary on both platforms (presence = present)
- Simplest sync model, no transformation needed

**Option C: Keep Flutter-only, no sync**
- Flutter retains `status` as local-only column
- Column never sent to Laravel, never received from Laravel
- Laravel remains binary (existence = present)

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **A** | Future-proof for participation monitoring; single source of truth; enables rich attendance states | Requires Laravel migration; sync transformation logic; both platforms must agree on valid status values |
| **B** | Simplest sync; no data transformation; both platforms aligned on binary model | Loses Flutter's local status tracking; no path to participation monitoring without re-adding column |
| **C** | No changes to Laravel; Flutter keeps local UI state; zero sync complexity | Divergent schemas; Flutter status is unreliable (not source of truth); confusion about which platform owns attendance state |

### 8. Impact on Database Schemas and Migrations
- **Option A:** Laravel migration adds `status` TEXT column to `attendance_records`; Flutter keeps existing `status` column; sync maps Flutter `status` ↔ Laravel `status`
- **Option B:** Flutter migration drops `status` column from `attendance_records` (table rebuild required in SQLite); no Laravel change
- **Option C:** No schema changes on either platform; documentation must mark Flutter `status` as local-only

### 9. Impact on Flutter–Laravel Synchronization
- **Option A:** Sync must include `status` in attendance record payload; conflict resolution needed if both platforms modify status (though attendance is immutable, so conflicts unlikely)
- **Option B:** No sync impact for `status`; attendance record payload unchanged
- **Option C:** Flutter `status` excluded from sync payload; Laravel never receives or stores it

### 10. Recommended Option and Technical Justification
**Recommendation: Option A** — participation monitoring is a valid educational use case (late, excused, absent), and adding `status` to Laravel creates a single source of truth. Flutter's enum currently has only `present`, so adding the Laravel column with a CHECK constraint for valid values is forward-compatible.

### 11. Affected Database Corrections
- Correction #15: Add `status` to `attendance_records` (Laravel) and/or sync Flutter's `status` — **blocked by ND-001**
- Flutter `attendance_record_table.dart` decision (P1) — **blocked by ND-001**

---

## ND-002: Semester Model — `name` vs `value`

### 1. Decision ID and Title
**ND-002** — Semester model: Flutter `value` (INTEGER) vs Laravel `name` (STRING)

### 2. Problem Requiring Decision
Flutter stores semesters as `value` INTEGER NOT NULL (sequential sequence: 1, 2, 3). Laravel stores semesters as `name` string NOT NULL (descriptive: "Semester 1", "Spring 2026"). These represent the same concept with different semantics and types. Sync requires transformation or alignment.

### 3. Current Flutter Implementation
**File:** `lib/features/semesters/tables/semester_table.dart`
```dart
static const String value = 'value';
// ...
$value INTEGER NOT NULL,
```
- Column: `value` INTEGER NOT NULL
- No `name` column
- No `start_date`, `end_date`, `status` columns (all missing from Flutter)

### 4. Current Laravel Implementation
**File:** `database/migrations/2026_12_03_150552_create_semesters_table.php`
```php
$table->string('name');
$table->date('start_date')->nullable();
$table->date('end_date')->nullable();
$table->enum('status', ['active','inactive','upcoming','completed','cancelled'])->default('active');
```
- Column: `name` string NOT NULL
- `start_date`, `end_date` nullable
- `status` enum NOT NULL default 'active'
- No `value` column

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `schema-reconciliation-proposal.md` | §2.8 | "Option 2 — keep `value`, add nullable `name`" |
| `identifier-and-data-type-consistency-audit.md` | §3.8 | Flutter `value` (INTEGER sequence) vs Laravel `name` (string) — different representation of same concept |
| `database-acceptance-correction-plan.md` | §1.5A | "Add `name` TEXT to Flutter, keep `value` as computed" |

### 6. Available Options

**Option A: Add `name` TEXT to Flutter, keep `value`**
- Flutter adds `name` TEXT NULLABLE column
- Flutter keeps `value` INTEGER NOT NULL for backward compatibility
- Sync maps Laravel `name` → Flutter `name`; `value` computed locally or kept as display ordering

**Option B: Migrate Flutter to `name` only**
- Flutter drops `value`, adds `name` TEXT NOT NULL
- Breaks existing Flutter data and UI that depends on integer sequence
- Requires data migration (derive `name` from `value` or vice versa)

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **A** | Backward compatible; no data loss; Flutter can use `name` for sync and `value` for local ordering; gradual migration path | Flutter has two columns for same concept; UI may show both; slightly more complex schema |
| **B** | Clean single source of truth; matches Laravel exactly; no divergence | Breaking change; existing Flutter data must be migrated; UI rebuild needed for string-based semester display |

### 8. Impact on Database Schemas and Migrations
- **Option A:** Flutter migration adds `name` TEXT NULLABLE to `semesters`; no data backfill needed (nullable); existing `value` preserved
- **Option B:** Flutter migration drops `value` and adds `name` TEXT NOT NULL (table rebuild); data migration to populate `name` from `value` or external source

### 9. Impact on Flutter–Laravel Synchronization
- **Option A:** Sync downloads Laravel `name` into Flutter `name`; Flutter `value` remains local-only; upload uses `name` as authoritative
- **Option B:** Sync maps `name` directly on both sides; no transformation needed; but existing Flutter records need `name` backfilled before sync

### 10. Recommended Option and Technical Justification
**Recommendation: Option A** — backward compatible, preserves existing Flutter data and UI, provides a clear sync path via `name`, and allows `value` to remain as a local display ordering aid. Adding `name` as nullable avoids breaking existing records.

### 11. Affected Database Corrections
- Correction #7: Add `name` to `semesters` (keep `value`) — **blocked by ND-002**

---

## ND-003: Lecture Session Time — `start_at`/`end_at` vs Split Fields

### 1. Decision ID and Title
**ND-003** — Lecture session time model: Laravel `start_at`/`end_at` (DATETIME) vs Flutter split fields

### 2. Problem Requiring Decision
Laravel represents lecture session timing as `start_at` DATETIME and `end_at` DATETIME (both nullable). Flutter uses 7 decomposed columns: `lecture_date` TEXT, `from_time` TEXT, `to_time` TEXT, `duration_minutes` INTEGER, `week_number` INTEGER, `status` TEXT, `started_at` TEXT. Flutter lacks `start_at`/`end_at` entirely. Sync requires complex transformation or schema alignment.

### 3. Current Flutter Implementation
**File:** `lib/features/attendance/lecture_session/tables/lecture_session_table.dart`
- Columns: `lecture_date` TEXT NOT NULL, `from_time` TEXT NOT NULL, `to_time` TEXT NOT NULL, `duration_minutes` INTEGER NOT NULL, `week_number` INTEGER NOT NULL, `status` TEXT NOT NULL, `started_at` TEXT NULL
- Missing: `start_at`, `end_at`
- Has `updated_at` TEXT NOT NULL (unlike attendance_records which removed it)

### 4. Current Laravel Implementation
**File:** `database/migrations/2026_12_03_152346_create_lecture_sessions_table.php`
- Columns: `start_at` dateTime nullable, `end_at` dateTime nullable
- No `lecture_date`, `from_time`, `to_time`, `duration_minutes`, `week_number`, `status`, `started_at`
- Has `timestamps()` (created_at + updated_at) and `softDeletes()`

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `schema-reconciliation-proposal.md` | §2.13 | "Option B — Add `start_at` and `end_at` to Flutter; keep Flutter's `lecture_date`/`from_time`/`to_time`/`duration_minutes` as local display columns derivable from `start_at`/`end_at`" |
| `identifier-and-data-type-consistency-audit.md` | §3.13 | Time model divergence; Flutter adds 7 columns not in Laravel; Laravel has 2 columns not in Flutter |
| `database-acceptance-correction-plan.md` | §1.5B | "Add `start_at`/`end_at` to Flutter, keep split fields for UI convenience" |

### 6. Available Options

**Option A: Add `start_at`/`end_at` to Flutter, keep split fields**
- Flutter adds `start_at` TEXT NULL and `end_at` TEXT NULL columns
- Flutter keeps all 7 existing split-field columns as local-only display columns
- `start_at`/`end_at` are source of truth for sync; split fields derivable

**Option B: Replace Flutter time model entirely with `start_at`/`end_at`**
- Flutter drops all 7 split-field columns; adds `start_at`/`end_at`
- Requires UI rebuild to compose date/time from dateTimes
- Existing Flutter data cannot be directly mapped (no stored start_at/end_at)

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **A** | Backward compatible; preserves Flutter UI richness; additive migration; `start_at`/`end_at` available for sync; split fields remain for local display | Flutter has redundant time representations; potential for inconsistency between split fields and `start_at`/`end_at` |
| **B** | Clean single time model; matches Laravel exactly; no transformation complexity | Breaking change; UI rebuild required; existing Flutter data lost or requires complex derivation; no local display columns |

### 8. Impact on Database Schemas and Migrations
- **Option A:** Flutter migration adds `start_at` TEXT NULL and `end_at` TEXT NULL to `lecture_sessions`; no data backfill required (nullable); existing 7 columns preserved
- **Option B:** Flutter migration drops 7 columns and adds 2 (table rebuild); data migration to derive `start_at` from `lecture_date`+`from_time`, `end_at` from `lecture_date`+`to_time`

### 9. Impact on Flutter–Laravel Synchronization
- **Option A:** Sync downloads Laravel `start_at`/`end_at` into Flutter; Flutter uploads `start_at`/`end_at`; split fields remain local-only
- **Option B:** Sync maps `start_at`/`end_at` directly; no transformation; but Flutter UI must recompose date/time from dateTimes for display

### 10. Recommended Option and Technical Justification
**Recommendation: Option A** — backward compatible, preserves Flutter's richer UI model, additive migration with no data loss, and `start_at`/`end_at` provides the canonical sync representation. Split fields can be marked as derivable/local-only in documentation.

### 11. Affected Database Corrections
- Correction #6: Add `start_at`/`end_at` to `lecture_sessions` (keep split fields) — **blocked by ND-003**

---

## ND-004: Course Status — `is_active` vs `status`

### 1. Decision ID and Title
**ND-004** — Course status representation: Flutter `is_active` (INTEGER 0/1) vs Laravel `status` (ENUM)

### 2. Problem Requiring Decision
Flutter stores course active state as `is_active` INTEGER NOT NULL DEFAULT 1 (0/1 boolean). Laravel stores it as `status` ENUM('active','inactive') NOT NULL DEFAULT 'active'. The enum allows future states (e.g., 'archived', 'pending') while the integer is strictly binary. Sync requires transformation or alignment.

### 3. Current Flutter Implementation
**File:** `lib/features/courses/tables/course_table.dart`
```dart
static const String isActive = 'is_active';
// ...
$isActive INTEGER NOT NULL DEFAULT 1,
```
- Column: `is_active` INTEGER NOT NULL DEFAULT 1
- No `status` column

### 4. Current Laravel Implementation
**File:** `database/migrations/2026_12_03_151503_create_courses_table.php`
```php
$table->enum('status', ['active', 'inactive'])->default('active');
```
- Column: `status` ENUM('active','inactive') NOT NULL DEFAULT 'active'
- No `is_active` column

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `schema-reconciliation-proposal.md` | §2.11 | "Rename Flutter `is_active` to `status` and use TEXT values ('active'/'inactive') to match Laravel" |
| `identifier-and-data-type-consistency-audit.md` | §3.11 | `is_active` (INTEGER 0/1) vs status (enum 'active'/'inactive') — representation mismatch |
| `database-acceptance-correction-plan.md` | §1.5D | "Change Flutter to `status` TEXT with CHECK constraint `IN ('active', 'inactive')`" |

### 6. Available Options

**Option A: Replace `is_active` with `status` enum (TEXT)**
- Flutter drops `is_active` INTEGER column
- Flutter adds `status` TEXT NOT NULL DEFAULT 'active' with CHECK constraint `IN ('active','inactive')`
- Data migration: map 1→'active', 0→'inactive'

**Option B: Keep both `is_active` and `status`**
- Flutter adds `status` TEXT column alongside existing `is_active` INTEGER
- Both columns maintained; `status` used for sync, `is_active` for local UI
- Redundant but backward compatible

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **A** | Single source of truth; matches Laravel exactly; enables future states via enum; clean schema | Breaking change; table rebuild required; data transformation needed; UI code referencing `is_active` must be updated |
| **B** | Backward compatible; no data loss; `status` available for sync; `is_active` remains for local UI | Redundant columns; potential for inconsistency between `is_active` and `status`; more complex migration |

### 8. Impact on Database Schemas and Migrations
- **Option A:** Flutter migration drops `is_active` and adds `status` TEXT NOT NULL DEFAULT 'active' (table rebuild); data migration maps 1→'active', 0→'inactive'
- **Option B:** Flutter migration adds `status` TEXT NOT NULL DEFAULT 'active'; no data loss; both columns coexist

### 9. Impact on Flutter–Laravel Synchronization
- **Option A:** Sync maps `status` directly; no transformation; Flutter sends 'active'/'inactive' to Laravel
- **Option B:** Sync uses `status` column; `is_active` excluded from sync; requires keeping both columns in sync on Flutter side

### 10. Recommended Option and Technical Justification
**Recommendation: Option A** — aligns with Laravel's enum model, enables future course states, and eliminates redundancy. The table rebuild is acceptable since Flutter database is at v6 with no production data at risk.

### 11. Affected Database Corrections
- Correction #9: Replace `courses.is_active` with `status` enum — **blocked by ND-004**

---

## ND-005: Student Name — `full_name` vs `name`

### 1. Decision ID and Title
**ND-005** — Student name column: Flutter `full_name` vs Laravel `name`

### 2. Problem Requiring Decision
Flutter stores student name as `full_name` TEXT NOT NULL. Laravel stores it as `name` string NOT NULL. Same semantics, different column name. Sync requires field name mapping or alignment.

### 3. Current Flutter Implementation
**File:** `lib/features/students/tables/student_table.dart`
```dart
static const String fullName = 'full_name';
// ...
$fullName TEXT NOT NULL,
```
- Column: `full_name` TEXT NOT NULL
- No `name` column

### 4. Current Laravel Implementation
**File:** `database/migrations/2026_12_03_151134_create_students_table.php`
```php
$table->string('name');
```
- Column: `name` string NOT NULL
- No `full_name` column

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `schema-reconciliation-proposal.md` | §2.10 | "Rename Flutter column to `name` to match Laravel. This requires a table rebuild in SQLite." |
| `identifier-and-data-type-consistency-audit.md` | §3.10 | Field name mismatch: `name` vs `full_name` |
| `database-acceptance-correction-plan.md` | §1.5C | "Rename Flutter column to `name` (or add `name` alias)" |

### 6. Available Options

**Option A: Rename `full_name` → `name`**
- Flutter migration renames `full_name` column to `name` (SQLite `ALTER TABLE RENAME COLUMN`)
- Data preserved; no data loss
- All Flutter code referencing `full_name` must be updated to `name`

**Option B: Keep both with mapping**
- Flutter adds `name` TEXT column alongside `full_name`
- Sync uses `name`; `full_name` remains for local UI
- Redundant; requires keeping both in sync

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **A** | Clean single column; matches Laravel exactly; no redundancy; simple sync mapping | Table rebuild in SQLite; all Flutter model/UI code referencing `full_name` must be updated; migration required |
| **B** | Backward compatible; no code changes needed for `full_name`; `name` available for sync | Redundant storage; potential inconsistency between `full_name` and `name`; more complex migration |

### 8. Impact on Database Schemas and Migrations
- **Option A:** Flutter migration renames `full_name` → `name` via `ALTER TABLE RENAME COLUMN`; data preserved; Flutter model field `fullName` renamed to `name`
- **Option B:** Flutter migration adds `name` TEXT NOT NULL; data copied from `full_name`; both columns maintained

### 9. Impact on Flutter–Laravel Synchronization
- **Option A:** Sync maps `name` directly; no field name transformation needed
- **Option B:** Sync uses `name` column; Flutter code must keep `full_name` and `name` synchronized on writes

### 10. Recommended Option and Technical Justification
**Recommendation: Option A** — simple rename, matches Laravel exactly, eliminates redundancy. SQLite `ALTER TABLE RENAME COLUMN` is safe and preserves data. Flutter code references to `fullName` must be updated to `name`.

### 11. Affected Database Corrections
- Correction #8: Rename `students.full_name` → `name` — **blocked by ND-005**

---

## ND-006: Offline Lease/Expiry Period

### 1. Decision ID and Title
**ND-006** — Offline lease/expiry period: maximum duration Flutter can operate offline before forced re-authentication

### 2. Problem Requiring Decision
Flutter operates offline after initial authentication and data download. There is no defined maximum offline duration. A compromised or stale token could allow indefinite offline access. A lease period forces periodic re-authentication to verify account status and permissions.

### 3. Current Flutter Implementation
- `auth_tokens` table stores encrypted token with no expiration field
- `SecureTokenStorage.getToken()` returns token with no expiry check
- No offline lease tracking (no `last_authenticated_at` or similar)
- Token validity detected only via server 401 response on next network call

### 4. Current Laravel Implementation
**File:** `config/sanctum.php`
```php
'expiration' => null,
```
- Tokens never expire (null = no expiration)
- `personal_access_tokens` table has `expires_at` column but it is not populated by default config

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `authentication-and-authorization.md` | §730-736 | "No offline lease or expiry period approved. Documented as UNRESOLVED" |
| `SECURITY_MULTITENANCY_VERIFICATION_REPORT.md` | §151 | "Offline lease duration: No limit / 30 days / 90 days / configurable — UNRESOLVED" |
| `database-acceptance-correction-plan.md` | §6 Decision 6 | "Offline lease: No limit / 30 days / 90 days / configurable — Recommend B: 30 days with forced re-auth" |
| `token-expiration-database-requirements-audit.md` | §369 | "Expiration duration: 7 days / 30 days / 90 days / configurable — 30 days" |

### 6. Available Options

**Option 1: No limit**
- Flutter can operate offline indefinitely
- Token valid until server explicitly rejects (401)
- Simplest implementation; no lease tracking needed

**Option 2: 30 days**
- Flutter forces re-authentication after 30 days offline
- Requires storing `last_authenticated_at` or token issue date locally
- Flutter checks local timestamp before allowing offline operation

**Option 3: 90 days**
- Flutter forces re-authentication after 90 days offline
- Longer window; less frequent re-auth burden

**Option 4: Configurable**
- Lease period configurable via server config or app settings
- Most flexible; most complex implementation

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **No limit** | Simplest; no local timestamp tracking; no forced re-auth friction | Security risk: compromised token valid indefinitely offline; no way to force re-auth for policy changes |
| **30 days** | Good security/usability balance; forces periodic account status check; aligns with recommended token expiration | Requires local timestamp storage; users must reconnect monthly |
| **90 days** | Less re-auth burden; still provides periodic security check | Longer window for compromised token abuse |
| **Configurable** | Maximum flexibility; adaptable to institutional policies | Most complex; requires config UI and server-side config storage |

### 8. Impact on Database Schemas and Migrations
- **No limit:** No schema changes
- **30/90 days:** Flutter `auth_tokens` table may need `last_authenticated_at` or `lease_expires_at` column; or track in app preferences
- **Configurable:** Flutter needs config storage; Laravel may need config table or environment variable

### 9. Impact on Flutter–Laravel Synchronization
- **No limit:** No sync impact
- **30/90 days:** Flutter checks lease before sync; if expired, blocks sync and redirects to login; re-authentication resets lease
- **Configurable:** Sync may need to communicate lease period from server to client

### 10. Recommended Option and Technical Justification
**Recommendation: Option 2 (30 days)** — balances security and usability; aligns with the recommended 30-day token expiration (ND-007); forces periodic account status verification without excessive user friction. Implementation: store token issue timestamp locally; Flutter compares against current date before allowing offline operation; if >30 days, require network re-authentication.

### 11. Affected Database Corrections
- Correction #16: Set offline lease / token expiration policy — **blocked by ND-006 and ND-007**

---

## ND-007: Sanctum Token Expiration

### 1. Decision ID and Title
**ND-007** — Sanctum token expiration: configure `sanctum.expiration` for token lifetime

### 2. Problem Requiring Decision
Laravel Sanctum `expiration` is currently `null`, meaning personal access tokens never expire unless explicitly revoked. Compromised tokens remain valid indefinitely. Flutter relies on server 401 responses to detect invalid tokens, with no server-enforced lifetime.

### 3. Current Flutter Implementation
- No local token expiration check
- `auth_tokens` table has no expiration fields
- Token validity detected only via server 401 on next network call
- `SecureTokenStorage.getToken()` returns token without expiry validation

### 4. Current Laravel Implementation
**File:** `config/sanctum.php:53`
```php
'expiration' => null,
```
- Tokens never expire by config
- `personal_access_tokens` migration has `expires_at` column (verified present)
- Sanctum's `expiration` config overrides per-token `expires_at` when set

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `api-authentication-and-device-flow.md` | §2.2 | "Expiration: Configurable via `sanctum.expiration` (currently `null` = no expiration)" |
| `api-contract-consistency-audit.md` | §7 | "`sanctum.expiration`: `null` (never expires) — should be `43200` (30 days)" |
| `token-expiration-database-requirements-audit.md` | §369-380 | "30-day fixed expiration... Zero database migrations required" |
| `SECURITY_MULTITENANCY_VERIFICATION_REPORT.md` | §193 | "P0: Configure `sanctum.expiration` (recommend 30 days)" |
| `authentication-and-authorization.md` | §1079 | "`sanctum.expiration: null` (tokens never expire) — HIGH risk" |

### 6. Available Options

**Option A: Never (current — `expiration: null`)**
- Tokens never expire unless explicitly revoked
- No config change needed
- Highest security risk

**Option B: 30 days fixed expiration (`expiration: 43200`)**
- Tokens expire 30 minutes after issue (43200 minutes = 30 days)
- Sanctum handles automatically; no per-token `expires_at` needed
- Zero database migrations required (`expires_at` column already exists)

**Option C: 90 days fixed expiration (`expiration: 129600`)**
- Tokens expire 90 days after issue
- Longer window; less frequent re-auth

**Option D: Sliding expiration**
- Token expiry resets on each use
- More complex; requires tracking last_used_at
- Sanctum's `expiration` does not natively support sliding; custom middleware needed

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **Never** | No config change; no re-auth burden; simplest | Compromised tokens valid indefinitely; highest security risk |
| **30 days fixed** | Good security; zero DB migrations; Sanctum handles automatically; aligns with offline lease | Users must re-authenticate every 30 days |
| **90 days fixed** | Less re-auth burden; still provides periodic expiry | Longer abuse window; less secure than 30 days |
| **Sliding** | Active users never see expiry; inactive tokens expire | Custom implementation required; more complex |

### 8. Impact on Database Schemas and Migrations
- **All options:** Zero database migrations required. `personal_access_tokens` table already has `expires_at` column.
- Only config change in `config/sanctum.php` needed for options B and C.

### 9. Impact on Flutter–Laravel Synchronization
- **Never:** Flutter relies on 401; no proactive expiration
- **30/90 days:** Laravel returns 401 `TOKEN_EXPIRED` after expiry; Flutter clears token and redirects to login; sync blocked until re-auth
- **Sliding:** Same as fixed, but expiry resets on activity

### 10. Recommended Option and Technical Justification
**Recommendation: Option B (30 days fixed, `expiration: 43200`)** — zero database migrations required; Sanctum handles expiration automatically; aligns with multiple prior recommendations; balances security with acceptable user re-auth frequency. The `personal_access_tokens.expires_at` column already exists in the migration, so no schema change is needed.

### 11. Affected Database Corrections
- Correction #13: Set `sanctum.expiration` — **blocked by ND-007**
- Correction #16: Set offline lease / token expiration policy — **blocked by ND-006 and ND-007**

---

## ND-008: UUID-to-Local-ID Mapping Strategy

### 1. Decision ID and Title
**ND-008** — UUID-to-local-ID mapping: how Flutter maps local integer IDs to server UUIDs during sync

### 2. Problem Requiring Decision
Flutter uses local INTEGER PRIMARY KEY AUTOINCREMENT as its primary key and UUID TEXT NOT NULL UNIQUE as cross-system identity. Laravel uses bigint auto-increment PK and UUID varchar(36) UNIQUE. During sync, Flutter must identify which local record corresponds to which server record, and vice versa. The mapping strategy affects sync complexity and data integrity.

### 3. Current Flutter Implementation
- All 14 shared tables have both `id` INTEGER PK AUTOINCREMENT and `uuid` TEXT NOT NULL UNIQUE
- `sync_outbox` table (defined but not registered) uses `record_uuid` for identification
- No explicit server-side ID mapping stored locally
- UUID generated locally via `UuidUtil.generate()` (uuid package v4)

### 4. Current Laravel Implementation
- All 14 shared tables have both `id` bigint PK and `uuid` varchar(36) UNIQUE
- UUID generated via `HasUuid` trait / `Str::uuid()`
- No separate `server_id` column on any table

### 5. Existing Documented Architectural Expectations
| Document | Section | Position |
|----------|---------|----------|
| `api-synchronization-contract.md` | §5 | "UUID as Primary Identity — Neither platform uses a separate `server_id` column" |
| `identifier-and-data-type-consistency-audit.md` | §2 | "UUIDs are the cross-system identity, not Flutter's local integer IDs" |
| `schema-reconciliation-proposal.md` | §7 | "UUID generation — matches (v4); UUIDs on all shared tables match" |
| `database-acceptance-correction-plan.md` | §6 Decision 8 | "UUID mapping: Store `uuid` (same as server) + local `id`" |

### 6. Available Options

**Option A: Store both UUID + local ID**
- Flutter stores local `id` (INTEGER PK) and `uuid` (TEXT UK) on all shared tables
- Sync uses `uuid` as the matching key; local `id` used for Flutter-internal FKs
- No `server_id` column needed (uuid serves this role)

**Option B: Map on-the-fly**
- Flutter queries local database by UUID to find local `id` before sync
- No stored mapping; computed at sync time
- Simpler schema; potentially slower sync for large datasets

**Option C: Add `server_id` column**
- Flutter adds `server_id` TEXT column to mirror Laravel's `id`
- Redundant with `uuid` (which already serves as cross-system identity)
- Violates approved architecture ("No separate `server_id` column")

### 7. Advantages and Disadvantages

| Option | Advantages | Disadvantages |
|--------|------------|---------------|
| **A** | Aligns with approved architecture; `uuid` is canonical cross-system ID; local `id` for Flutter FKs; no schema changes needed | Sync must always use `uuid` for matching; Flutter FKs reference local `id`, not `uuid` |
| **B** | Simplest schema (no changes); computed mapping at sync time | Slower sync for large datasets; repeated UUID lookups during sync |
| **C** | Explicit server ID tracking | Redundant with `uuid`; violates approved architecture; adds unnecessary column |

### 8. Impact on Database Schemas and Migrations
- **Option A:** No schema changes needed; both `id` and `uuid` already exist on all 14 shared tables
- **Option B:** No schema changes needed
- **Option C:** Flutter migration adds `server_id` column to all 14 shared tables (not recommended)

### 9. Impact on Flutter–Laravel Synchronization
- **Option A:** Sync uses `uuid` to match records across platforms; local `id` used for Flutter-internal relationships (course_student_id, lecture_session_id, etc. reference local integer IDs)
- **Option B:** Same as A, but UUID-to-local-ID lookup performed at sync time
- **Option C:** `server_id` would mirror Laravel's bigint ID; `uuid` still needed for cross-platform identity

### 10. Recommended Option and Technical Justification
**Recommendation: Option A** — aligns with the approved architecture (UUID as cross-system identity, no `server_id` column), requires no schema changes, and correctly separates concerns: `uuid` for cross-system sync matching, local `id` for Flutter-internal FK relationships. The `sync_outbox` already uses `record_uuid` for identification, confirming this pattern.

### 11. Affected Database Corrections
- Correction #17: UUID mapping strategy — **blocked by ND-008**
- No schema changes required if Option A selected

---

## Summary Table — All Eight Decisions

| Decision ID | Title | Options Summary | Recommended | Blocking? | Approval Status |
|-------------|-------|-----------------|-------------|-----------|-----------------|
| ND-001 | `attendance_records.status` in Flutter | A) Add to Laravel + sync<br>B) Remove from Flutter<br>C) Keep Flutter-only | A | Yes — affects both platforms | **PENDING** |
| ND-002 | Semester model: `name` vs `value` | A) Add `name` TEXT, keep `value`<br>B) Migrate to `name` only | A | No | **PENDING** |
| ND-003 | Lecture session time model | A) Add `start_at`/`end_at`, keep split fields<br>B) Replace Flutter model | A | No | **PENDING** |
| ND-004 | Course status: `is_active` vs `status` | A) Replace `is_active` with `status` enum<br>B) Keep both | A | No | **PENDING** |
| ND-005 | Student name: `full_name` vs `name` | A) Rename `full_name` → `name`<br>B) Keep both with mapping | A | No | **PENDING** |
| ND-006 | Offline lease/expiry period | No limit / 30 days / 90 days / configurable | 30 days | Yes — security policy | **PENDING** |
| ND-007 | Sanctum token expiration | Never / 30 days / 90 days / sliding | 30 days fixed | Yes — security policy | **PENDING** |
| ND-008 | UUID-to-local-ID mapping | Store both / Map on-the-fly / server_id column | Store both (uuid + local id) | Yes — sync design | **PENDING** |

---

## Decisions Affecting Outstanding Database Corrections

The following corrections from the reconciliation report are **blocked** pending these architectural decisions:

| Correction | Description | Blocking Decision |
|------------|-------------|-------------------|
| #15 | Add `status` to `attendance_records` (Laravel) and/or sync Flutter's `status` | ND-001 |
| #16 | Set offline lease / token expiration policy | ND-006, ND-007 |
| #17 | UUID mapping strategy implementation | ND-008 |

The following corrections can proceed **independently** of these decisions:
- Corrections #1–#14: Attendance immutability model fix, 8 unique constraints, 2 nullability fixes, 32 missing columns, schema alignment columns, documentation corrections, `sanctum.expiration` config, `sync_outbox` registration

**All eight decisions remain PENDING awaiting individual review and approval.**