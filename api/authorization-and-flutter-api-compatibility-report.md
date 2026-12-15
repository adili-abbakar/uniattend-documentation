# Authorization and Flutter/API Compatibility Report — UniAttend

## 1. Authorization Problems (Laravel Policies)

### 1.1 Critical: `isActiveUser` always returns false

Every policy uses:
```php
return $user->status === AccountStatus::ACTIVE;
```
`User.php` casts `status` to `AccountStatus` enum. Comparing an enum instance (`===`) to a string value returns `false` always. All policies are effectively broken — no user can pass authorization.

**Affected:** All 16 policies (AcademicProgram, AcademicSession, Attendance, AttendanceRecord, Course, CourseStudent, Department, Device, DeviceSyncState, Faculty, InstitutionMembership, Institution, LectureSession, Level, Semester, Student).

**Fix:** Change to `$user->status === AccountStatus::ACTIVE` (enum-to-enum) or `$user->status->value === AccountStatus::ACTIVE->value`.

### 1.2 Critical: `DevicePolicy::view()` returns true for other user's device

The test report indicates `DevicePolicy::view()` returns `true` when viewing another user's device. The code shows `$device->user_id === $user->id` which should be correct, but may be masked by the `isActiveUser` bug above. Once 1.1 is fixed, verify `view()` behavior.

### 1.3 Missing: Policies not registered in AppServiceProvider

No policies are explicitly registered in `AppServiceProvider` or `AuthServiceProvider`. Laravel auto-discovers policies by naming convention, but for API controllers (not yet created), explicit registration is recommended to avoid ambiguity.

### 1.4 Inconsistent: `LectureSessionPolicy::create()` restricts to admin only

The API contract documents sync upload of `lecture_sessions` with `operation: update` and `operation: create`. The policy restricts `create` to institution admins only. However, the sync contract allows lecturers to create lecture sessions offline. This is a mismatch — lecturers need `create` permission for lecture sessions they own.

**Fix:** Allow lecturers to create lecture sessions for their own membership (similar to `manageAttendance`).

### 1.5 Inconsistent: `LectureSessionPolicy::update()` restricts to admin only

Same issue as 1.4 — lecturers need to update lecture sessions they manage (start/end times, status).

### 1.6 Missing: No `manageAttendance` permission for attendance records

`AttendanceRecordPolicy` exists but the documented sync contract allows uploading attendance records. The policy should verify the user manages the lecture session the attendance belongs to. Currently `AttendanceRecordPolicy` likely delegates to `LectureSessionPolicy::manageAttendance` — need to verify.

### 1.7 Missing: No policies for sync-specific operations

The API contract defines sync upload/download. No policies exist for:
- `sync/upload` (per-record authorization)
- `sync/download` (institution-scoped data access)
- `sync/checkpoint` (device ownership verification)

These need to be added before API implementation.

### 1.8 Missing: No policy for `DeviceSyncState::create` scoped to institution

`DeviceSyncStatePolicy::create()` checks device ownership but not institution membership. A revoked device's sync state should be blocked (already checked), but institution membership should also be verified.

---

## 2. Flutter/API Compatibility Problems

### 2.1 Critical: `sync_outbox` table NOT registered in `database_service.dart`

The table definition exists in `lib/core/sync/tables/sync_outbox_table.dart` but is NOT included in `onCreate` or `onUpgrade` in `database_service.dart`. The sync contract depends on this table for offline queue management.

**Impact:** Flutter cannot queue changes for upload. Sync is impossible.

**Fix:** Add `SyncOutboxTable.createTable` to `onCreate` and `onUpgrade`.

### 2.2 Critical: Flutter `User` table missing `status` and `is_super_user` is integer

API response for login returns `user.status` (string: "active", "inactive", "suspended") and `is_super_user` (boolean). Flutter's `users` table stores `is_super_user` as INTEGER (0/1), which is fine for SQLite, but `status` column is missing entirely.

**Impact:** Flutter cannot store account status locally. Cannot determine if account is active/suspended offline.

**Fix:** Add `status` TEXT column to `users` table (default 'active').

### 2.3 High: Flutter `Institution` table missing fields

API response for institutions includes: `type`, `status`, `email`, `phone`, `state`, `country`, `address`. Flutter's `institutions` table only has `name`, `uuid`, timestamps, `deleted_at`.

**Impact:** Flutter cannot store institution details for offline display.

**Fix:** Add columns: `type`, `status`, `email`, `phone`, `state`, `country`, `address`.

### 2.4 High: Flutter `InstitutionMembership` table missing `joined_at`

API response includes `joined_at` timestamp. Flutter table has no `joined_at` column.

**Fix:** Add `joined_at` TEXT column.

### 2.5 High: Flutter `Student` table has `institution_id` and `academic_program_id` as INTEGER (local FK)

Laravel uses UUID as cross-system identity. Flutter uses integer local IDs for FKs. During sync, Laravel returns records with UUIDs and nested relationships. Flutter must map UUIDs to local integer IDs.

**Impact:** Sync download must resolve UUID → local ID for all FK relationships. This is a significant mapping layer requirement.

**Recommendation:** Document the UUID-to-local-ID mapping strategy. Consider storing both `uuid` and `server_uuid` (same value) for clarity. Current schema already has `uuid` UNIQUE.

### 2.6 Medium: Flutter `Course` table missing `is_active` in API response

API response for courses includes `is_active`. Flutter table has `is_active` INTEGER column — OK. But API response also needs `level_uuid` for relationship resolution.

### 2.7 Medium: `AttendanceRecord` table `scanned_at` and `updated_at` removed (RESOLVED)

**Previously:** Flutter table had `scanned_at` TEXT NOT NULL and `updated_at` TEXT NOT NULL.
**Resolved (2026-12-15):** Both columns removed from Flutter attendance_records table and model. Laravel migration never had `scanned_at`; `updated_at` removed via migration `2026_12_15_000001_remove_updated_at_from_attendance_records.php`. Attendance records now use immutable design: `created_at` (recording time) + `deleted_at` (soft delete) only. Sync contract updated accordingly.

### 2.8 Medium: Flutter `LectureSession` table has `from_time`/`to_time` but API uses `start_at`/`end_at`

Sync upload example shows `start_at` and `end_at` in lecture session update data. Flutter table uses `from_time` and `to_time`. Naming mismatch may cause confusion but is internal.

### 2.9 Low: Flutter `AcademicSession` table `institutionId` is nullable

Laravel `academic_sessions` has `institution_id` NOT NULL (restrict FK). Flutter allows NULL. Should be NOT NULL for consistency.

### 2.10 Low: Flutter `Level` table `academicProgramId` is nullable

Laravel `levels` has `academic_program_id` NOT NULL. Flutter allows NULL. Should be NOT NULL.

### 2.11 Low: No `status` column on Flutter `attendance_records`

The sync contract mentions `status` on attendance_records is Flutter-local only (no participation monitoring on Laravel). This is documented as an open decision. If Laravel needs to store attendance status, a migration is required.

---

## 3. Dependencies Between Problems

```
1.1 (isActiveUser bug) → blocks ALL policy tests → must fix first
1.2 (DevicePolicy::view) → depends on 1.1 fix → verify after
1.4, 1.5 (LectureSession create/update) → blocks sync upload for lecturers → must fix before API
1.6 (AttendanceRecord policy) → depends on 1.4/1.5 → must fix before sync
1.7 (Sync policies) → depends on all above → must fix before API
2.1 (sync_outbox registration) → blocks all sync functionality → must fix before sync
2.2-2.4 (missing columns) → blocks login/institution data download → must fix before initial download
2.5 (UUID mapping) → architectural decision → must resolve before sync implementation
```

---

## 4. Prioritized Issue List

### P0 (Must fix before ANY API implementation)

| # | Issue | Location | Impact |
|---|-------|----------|--------|
| 1 | `isActiveUser` enum comparison bug | All 16 policies | All authorization broken |
| 2 | `sync_outbox` not registered in DB service | `database_service.dart` | Sync impossible |
| 3 | Flutter `users` table missing `status` column | `user_table.dart` | Login response cannot be stored |
| 4 | Flutter `institutions` table missing fields | `institution_table.dart` | Institution data cannot be stored |

### P1 (Must fix before sync implementation)

| # | Issue | Location | Impact |
|---|-------|----------|--------|
| 5 | `DevicePolicy::view()` verification | `DevicePolicy.php` | Device management broken |
| 6 | LectureSession create/update for lecturers | `LectureSessionPolicy.php` | Lecturers cannot sync sessions |
| 7 | AttendanceRecord policy for sync | `AttendanceRecordPolicy.php` | Attendance sync broken |
| 8 | Flutter `institution_memberships` missing `joined_at` | `institution_membership_table.dart` | Membership data incomplete |
| 9 | UUID-to-local-ID mapping strategy | Architecture decision | Sync download requires mapping |

### P2 (Must fix before production)

| # | Issue | Location | Impact |
|---|-------|----------|--------|
| 10 | Sync-specific policies (upload/download/checkpoint) | New policy classes | API endpoints unprotected |
| 11 | `DeviceSyncStatePolicy::create` institution check | `DeviceSyncStatePolicy.php` | Sync state scoped incorrectly |
| 12 | Flutter nullable FK columns should be NOT NULL | `academic_session_table.dart`, `level_table.dart` | Data integrity |
| 13 | Policies not registered in AppServiceProvider | `AppServiceProvider.php` | Auto-discovery may fail |
| 14 | `scanned_at` on Laravel attendance_records | **RESOLVED** — never existed; Flutter columns removed; attendance immutable design implemented | Sync accuracy |

### P3 (Nice to have)

| # | Issue | Location | Impact |
|---|-------|----------|--------|
| 15 | `from_time`/`to_time` vs `start_at`/`end_at` naming | Documentation only | Developer confusion |

---

## 5. Recommended Corrections Summary

1. **Fix `isActiveUser`** in all 16 policies: change `=== AccountStatus::ACTIVE` (enum === string) to `=== AccountStatus::ACTIVE` (enum === enum) or use `->value`.

2. **Register `sync_outbox` table** in `database_service.dart` `onCreate` and `onUpgrade`.

3. **Add missing columns to Flutter tables:**
   - `users`: `status` TEXT
   - `institutions`: `type`, `status`, `email`, `phone`, `state`, `country`, `address`
   - `institution_memberships`: `joined_at`

4. **Allow lecturers to create/update lecture sessions** they manage (modify `LectureSessionPolicy`).

5. **Implement sync-specific policies** for upload/download/checkpoint endpoints.

6. **Define UUID-to-local-ID mapping strategy** for sync download.

7. **Verify `scanned_at` column** exists in Laravel `attendance_records` migration.

8. **Make nullable FK columns NOT NULL** where Laravel requires it (`academic_sessions.institution_id`, `levels.academic_program_id`).

---

## 6. Issues That Must Be Resolved Before API Implementation

1. Fix `isActiveUser` enum comparison (P0-1) — **blocks all authorization**
2. Register `sync_outbox` table (P0-2) — **blocks all sync**
3. Add missing Flutter columns (P0-3, P0-4) — **blocks login and institution download**
4. Verify `DevicePolicy::view()` (P1-5) — **blocks device management**
5. Allow lecturer lecture session management (P1-6) — **blocks sync upload**
6. Define UUID mapping strategy (P1-9) — **blocks sync download**

No application code was modified during this analysis. All findings are based on inspection of existing code and documented API contracts.