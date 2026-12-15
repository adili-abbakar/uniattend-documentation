# Flutter Diagnostic Audit Report — UniAttend

## Executive Summary

This audit identifies **23 findings** across the Flutter codebase, including **4 Critical** issues that prevent compilation/correct operation, **5 High** issues with significant architectural inconsistencies, **8 Medium** incomplete implementations, and **6 Low** minor issues.

**Static Analysis (After Fixes):** 1 info (SecretBox naming convention)
**Previous Static Analysis:** 17 issues (8 errors, 1 warning, 8 info)
**Tests:** No test directory exists — no tests to run

**Four Critical Errors Fixed (2026-12-15):**
- CRIT-001: database_service.dart v6 migration moved inside _onUpgrade ✅
- CRIT-002: SecureTokenStorage.getToken() extracted as proper method ✅
- CRIT-003: attendance_record_tile.dart uses createdAt instead of scannedAt ✅
- CRIT-004: attendance_verification_dialog.dart uses createdAt instead of scannedAt ✅

---

## Critical Findings (Prevent Compilation or Risk Data Loss)

### CRIT-001: DatabaseService v6 Migration Code Outside Function ✅ CORRECTED
**File:** `lib/data/database/database_service.dart:176-181`
**Problem:** The `if (oldVersion < 6)` migration block was placed **outside** the `_onUpgrade` function body — after its closing brace but before `closeDatabase()`. This caused 8 static analysis errors (expected class member, undefined identifier `db`, await in wrong context).
**Impact:** Application would not compile. Database migration to v6 would never execute.
**Correction Applied:** Moved the v6 migration block inside the `_onUpgrade` function, before the closing brace. Verified: `flutter analyze` passes.
**Blocks:** All database operations; v6 migration never runs. **NOW RESOLVED.**

### CRIT-002: SecureTokenStorage.getToken() Defined Inside storeToken() ✅ CORRECTED
**File:** `lib/core/security/secure_token_storage.dart:37-55`
**Problem:** The `getToken()` method was nested inside `storeToken()` as a local function, making it inaccessible externally. Static analysis reported "unused_element" but the real issue was it was unreachable.
**Impact:** Token retrieval was broken — `hasToken()` worked but `getToken()` could not be called. Authentication flow could not complete.
**Correction Applied:** Moved `getToken()` to class level as a proper public method. Fixed typo "Retireves" → "Retrieves" in comment.
**Blocks:** First login, session restoration, all authenticated API calls. **NOW RESOLVED.**

### CRIT-003: AttendanceRecordTile Uses Removed scannedAt ✅ CORRECTED
**File:** `lib/features/attendance/attendance/widgets/attendance_record_tile.dart:68`
**Problem:** Widget referenced `record.scannedAt` which was removed from `AttendanceRecord` model. Static analysis error: "The getter 'scannedAt' isn't defined".
**Impact:** Attendance record display crashed.
**Correction Applied:** Changed to `record.createdAt` (approved design: `createdAt` represents when attendance was recorded).
**Blocks:** Attendance record UI. **NOW RESOLVED.**

### CRIT-004: AttendanceVerificationDialog Uses Removed scannedAt ✅ CORRECTED
**Files:** 
- `lib/features/attendance/attendance/dialogs/attendance_verification_dialog.dart:291,294`
- `lib/features/attendance/attendance/models/attendance_verification_session.dart:7,12`
- `lib/features/attendance/attendance/services/attendance_service.dart:544`
**Problem:** Dialog referenced `verificationSession.scannedAt` and `_formatScannedAt()` but `AttendanceVerificationSession.scannedAt` was removed.
**Impact:** Attendance verification dialog crashed.
**Correction Applied:** 
- Changed `AttendanceVerificationSession.scannedAt` → `createdAt`
- Updated dialog to use `createdAt` and display "Recorded:" instead of "Scanned:"
- Renamed helper `_formatScannedAt()` → `_formatCreatedAt()`
- Updated `attendance_service.dart` constructor call to use `createdAt:`
**Blocks:** Attendance verification UI. **NOW RESOLVED.**

---

## High Findings (Incorrect Behavior or Architectural Inconsistency)

### HIGH-001: SyncOutboxTable Not Registered in DatabaseService
**File:** `lib/data/database/database_service.dart`
**Problem:** `SyncOutboxTable.createTable` is never executed in `_onCreate` or `_onUpgrade`. The sync outbox table will not exist.
**Impact:** Synchronization engine cannot queue operations. All offline changes lost on app restart.
**Correction:** Add import and `await db.execute(SyncOutboxTable.createTable)` to `_onCreate` and `_onUpgrade` (v6).
**Blocks:** Full synchronization implementation.

### HIGH-002: SyncOutbox Model Has Typos Breaking Serialization
**File:** `lib/core/sync/models/sync_outbox.dart:42,47,48`
**Problem:** 
- `toMap()`: `'opertation'` should be `'operation'`
- `fromMap()`: `map['opertation']` should be `map['operation']`
- `fromMap()`: `map['createdAt']` should be `map['created_at']` (matches table column name)
**Impact:** SyncOutbox records cannot be correctly serialized/deserialized. Sync upload/download will fail.
**Correction:** Fix all three typos.

### HIGH-003: User Table Missing status Column
**Files:** `lib/features/users/tables/user_table.dart`, `lib/features/users/models/user.dart`
**Problem:** Laravel User model has `status` (AccountStatus enum: active/inactive/suspended). Flutter User table/model lacks this column. API login response includes `user.status`.
**Impact:** Cannot store account status locally. Cannot enforce offline access rules for suspended/inactive users.
**Correction:** Add `status` TEXT column to table; add `status` field to model; update `fromMap`/`toMap`.

### HIGH-004: Institution Table Missing API Contract Fields
**Files:** `lib/features/institutions/tables/institution_table.dart`, `lib/features/institutions/models/institution.dart`
**Problem:** API contract specifies institution fields: `type`, `status`, `email`, `phone`, `state`, `country`, `address`. Flutter table only has `name`.
**Impact:** Cannot display institution details offline. Institution selection UI incomplete.
**Correction:** Add all 7 missing columns to table and model.

### HIGH-005: InstitutionMembership Table Missing joinedAt
**Files:** `lib/features/institution_memberships/tables/institution_membership_table.dart`, `lib/features/institution_memberships/models/institution_membership.dart`
**Problem:** API contract includes `joined_at` in membership response. Flutter table/model lacks this.
**Impact:** Cannot display when user joined institution.
**Correction:** Add `joined_at` TEXT column and model field.

---

## Medium Findings (Incomplete Implementation or Maintainability)

### MED-001: AuthTokenTable Has updatedAt But SecureTokenStorage Doesn't Update It
**Files:** `lib/features/auth/tables/auth_token_table.dart`, `lib/core/security/secure_token_storage.dart`
**Problem:** Table has `updated_at` column. `storeToken()` sets it on insert, but `getToken()` won't update it on read.
**Impact:** Minor — `updated_at` becomes stale. No functional bug.
**Correction:** Either remove `updated_at` from table or update it in `getToken()`.

### MED-002: SecureTokenStorage Uses Hardcoded id=1
**File:** `lib/core/security/secure_token_storage.dart:45,59,71`
**Problem:** All operations use `where: '${AuthTokenTable.id} = ?', whereArgs: [1]`. Assumes single-token storage. No multi-account support.
**Impact:** Account switching (approved design) will require clearing token first — works but not elegant.
**Correction:** Consider adding `user_uuid` column to support multi-account; filter by current user.

### MED-003: DatabaseService onUpgrade Has Dead Code for v3
**File:** `lib/data/database/database_service.dart:147-150`
**Problem:** `if (oldVersion < 3) { await db.execute('DROP TABLE IF EXISTS users'); }` — but users table is recreated in v4 block. Redundant.
**Impact:** Unnecessary operation; confusion.
**Correction:** Remove v3 block or consolidate logic.

### MED-004: DatabaseService onUpgrade v2 Block Uses Old Column Names
**File:** `lib/data/database/database_service.dart:152-180`
**Problem:** v2 migration references `StudentTable.id` etc. but StudentTable constants may have changed. Also recreates AttendanceRecordTable with old schema (may have had scanned_at/updated_at).
**Impact:** Migration from v2 could restore obsolete columns.
**Correction:** Verify v2 migration uses current table definitions; ensure attendance_records recreated without scanned_at/updated_at.

### MED-005: No Test Directory Exists
**Path:** `test/`
**Problem:** `flutter test` reports "Test directory not found". No unit/widget/integration tests.
**Impact:** No regression detection; cannot verify fixes.
**Correction:** Create `test/` directory; add unit tests for models, services, database.

### MED-006: TokenEncryptionService Variable Naming
**File:** `lib/core/security/token_encryption_service.dart:34`
**Problem:** Variable `SecretBox` (capitalized) violates lowerCamelCase convention. Static analysis info.
**Impact:** Style only.
**Correction:** Rename to `secretBox`.

### MED-007: LectureSessionFormDialog Has Unused semesterId Parameter
**File:** `lib/features/attendance/lecture_session/dialogs/lecture_session_form_dialog.dart:14`
**Problem:** `semesterId` parameter accepted but only used in `_save()` when not editing. For editing, uses `existing!.semesterId`. Parameter could be removed for editing case.
**Correction:** Minor cleanup.

### MED-008: Student Model Has Empty() Factory with Hardcoded IDs
**File:** `lib/features/students/models/student.dart:105-112`
**Problem:** `Student.empty()` uses `institutionId: 1, academicProgramId: 1` — will fail FK constraints if those don't exist.
**Correction:** Make optional or validate before use.

---

## Low Findings (Minor Issues)

### LOW-001: DatabaseService _database Field Unused Warning
**File:** `lib/data/database/database_service.dart:22`
**Problem:** Static analysis warns `_database` field unused — but it's the singleton cache. False positive due to lazy initialization pattern.
**Correction:** Add `// ignore: unused_field` or restructure.

### LOW-002: Multiple Providers Instantiate Services Directly
**Files:** Various providers (e.g., `AttendanceProvider`, `CourseProvider`)
**Problem:** Providers create service instances directly (`AttendanceService.instance`) instead of receiving via DI. Makes testing harder.
**Correction:** Pass services via constructor (already supported in some providers).

---

## Database Schema Audit Summary

| Table | UUID | FKs | Unique | Soft Delete | Created | Updated | Issues |
|-------|------|-----|--------|-------------|---------|---------|--------|
| institutions | ✅ | — | — | ✅ | ✅ | ✅ | Missing 7 API fields |
| users | ✅ | — | email | ✅ | ✅ | ✅ | Missing `status` |
| institution_memberships | ✅ | user, institution | — | ✅ | ✅ | ✅ | Missing `joined_at` |
| faculties | ✅ | institution | — | ✅ | ✅ | ✅ | OK |
| departments | ✅ | faculty | — | ✅ | ✅ | ✅ | OK |
| academic_programs | ✅ | department | — | ✅ | ✅ | ✅ | OK |
| academic_sessions | ✅ | institution | — | ✅ | ✅ | ✅ | OK |
| semesters | ✅ | academic_session | — | ✅ | ✅ | ✅ | OK |
| levels | ✅ | academic_program | — | ✅ | ✅ | ✅ | OK |
| students | ✅ | institution, program, session | — | ✅ | ✅ | ✅ | OK |
| courses | ✅ | level | — | ✅ | ✅ | ✅ | OK |
| course_students | ✅ | course, student, semester | (course,student,semester) | ✅ | ✅ | ✅ | OK |
| lecture_sessions | ✅ | course, semester, membership | (course,semester,session) | ✅ | ✅ | ✅ | OK |
| attendance_records | ✅ | course_student, lecture_session | (course_student,lecture_session) | ✅ | ✅ | ❌ | **Correct** — no updated_at |
| auth_tokens | — | — | — | — | ✅ | ✅ | OK |
| sync_outbox | — | — | (table,uuid) | — | ✅ | — | **Not registered in DB** |

---

## Migration Audit Summary

| Version | Description | Status |
|---------|-------------|--------|
| v1 | Initial schema | Baseline |
| v2 | Remove activity columns; rebuild students, course_students, attendance_records | ⚠️ Recreates attendance_records with old schema? |
| v3 | Drop users table | ⚠️ Redundant (recreated in v4) |
| v4 | Add 7 new tables (institutions, users, memberships, faculties, departments, programs, semesters) | ✅ |
| v5 | Add auth_tokens table | ✅ |
| v6 | Remove scanned_at/updated_at from attendance_records | ✅ **Fixed — now inside _onUpgrade** |

---

## Incomplete Implementation List

1. **Authentication System** — Login screen, auth service, HTTP client, token refresh — **Not started**
2. **Device Registration** — Installation UUID generation, device registration API call — **Not started**
3. **Initial Provisioning** — Institution selection, academic session selection, data download — **Not started**
4. **Sync Engine** — Upload/download/checkpoint logic — **Not started** (outbox table not even created)
5. **Account Isolation** — Multi-account data separation — **Design approved, not implemented**
6. **Tests** — No test directory — **Not started**

---

## Recommended Correction Order

1. **HIGH-001** — Register SyncOutboxTable in database_service.dart — **Enables sync**
2. **HIGH-002** — Fix SyncOutbox model typos — **Breaks sync serialization**
3. **HIGH-003** — Add status column to User table/model — **Required for auth**
4. **HIGH-004** — Add missing Institution fields — **Required for provisioning**
5. **HIGH-005** — Add joined_at to InstitutionMembership — **Required for API**
6. **MED-005** — Create test directory and add basic tests
7. Remaining MED/LOW items

---

## Static Analysis Results (After Fixes)

```
Analyzing attendance_management_system...

   info • The variable name 'SecretBox' isn't a lowerCamelCase identifier. Try changing the name to follow the lowerCamelCase style • lib/core/security/token_encryption_service.dart:34:11 • non_constant_identifier_names

1 issue found (1 info).
```

**Previously Fixed Critical Errors (2026-12-15):**
- 8 compilation errors in database_service.dart (v6 migration outside function) ✅
- getToken() unreachable in secure_token_storage.dart ✅
- scannedAt references in attendance_record_tile.dart ✅
- scannedAt references in attendance_verification_dialog.dart ✅

**Previous Static Analysis (17 issues):** 8 errors, 1 warning, 8 info

---

## Test Results

```
Test directory "test" not found.
```

---

## Conclusion

**Four Critical Errors Fixed (2026-12-15):**
- CRIT-001: database_service.dart v6 migration moved inside _onUpgrade ✅
- CRIT-002: SecureTokenStorage.getToken() extracted as proper method ✅
- CRIT-003: attendance_record_tile.dart uses createdAt instead of scannedAt ✅
- CRIT-004: attendance_verification_dialog.dart uses createdAt instead of scannedAt ✅

**Static Analysis Now:** 1 info (SecretBox naming convention)

**Remaining High/Medium/Low Issues Unchanged** (see audit for details).

**Recommendation:** Address HIGH-001 through HIGH-005 next (SyncOutboxTable registration, SyncOutbox model typos, User.status, Institution fields, InstitutionMembership.joined_at), then MED items. Create test infrastructure. Then proceed with authentication/synchronization implementation.

---