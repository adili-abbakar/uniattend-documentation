# Database Acceptance Failures — Verified Correction Plan

**Project:** UniAttend  
**Date:** 2026-12-15  
**Based on:** `relationship-constraint-ownership-acceptance-checklist.md` and `relationship-constraint-ownership-review-report.md`

---

## 1. Verified Findings Summary

### 1.1 Laravel Attendance Immutability — CONFIRMED FAIL

**Files:**
- `attendance_management_system_web/database/migrations/2026_12_03_152811_create_attendance_records_table.php:19`
- `attendance_management_system_web/app/Models/AttendanceRecord.php`

**Current Implementation:**
```php
// Migration line 19:
$table->timestamp('created_at')->useCurrent();
$table->softDeletes();
// MISSING: NO updated_at column in migration ✓
```

```php
// Model:
use SoftDeletes;
protected $fillable = ['uuid', 'course_student_id', 'lecture_session_id'];
// MISSING: const UPDATED_AT = null;
```

**Verification:**
- Migration does NOT create `updated_at` (uses explicit `created_at` + `softDeletes()`)
- Migration does NOT create `scanned_at`
- Model does NOT disable `updated_at` — **Eloquent will attempt to write `updated_at` on every save**, causing "column not found" errors or silent failures

**Status:** Migration is correct for immutability; Model is **defective** — missing `const UPDATED_AT = null;`

---

### 1.2 Flutter UNIQUE Constraints — CONFIRMED 9 MISSING

| # | Table | Expected Constraint | Flutter Status | Laravel Source |
|---|-------|---------------------|----------------|----------------|
| 1 | `institution_memberships` | `UNIQUE(user_id, institution_id)` | **MISSING** | `2026_12_02_175033:24` |
| 2 | `faculties` | `UNIQUE(institution_id, name)` | **MISSING** | `2026_12_03_144656:22` |
| 3 | `departments` | `UNIQUE(faculty_id, name)` | **MISSING** | `2026_12_03_145138:22` |
| 4 | `academic_programs` | `UNIQUE(department_id, name)` | **MISSING** | `2026_12_03_145456:25` |
| 5 | `academic_sessions` | `UNIQUE(institution_id, name)` | **MISSING** | `2026_12_03_150350:25` |
| 6 | `levels` | `UNIQUE(academic_program_id, name)` | **MISSING** | `2026_12_03_150821:22` |
| 7 | `students` | `UNIQUE(institution_id, admission_number)` | **MISSING** | `2026_12_03_151134:28` |
| 8 | `courses` | `UNIQUE(code)` (global) | **MISSING** | `2026_12_03_151503:19` |
| 9 | `semesters` | **No composite unique in Laravel** | N/A | Not in Laravel |

**Ninth Constraint:** The "ninth" reported was `semesters` — **Laravel has NO composite unique on semesters**. Only `uuid` unique. The report was incorrect. **8 actual missing constraints.**

**Why Required:**
- Prevent duplicate memberships, faculties, departments, programs, sessions, levels, student admissions, course codes
- Sync will fail with 409 conflicts if Flutter allows duplicates that Laravel rejects
- Data integrity at database level (not just application)

**Existing Data Risk:** New tables (no production data) — **no violation risk**. Migration safe.

**Migration Needed:** Yes — Flutter schema v7+ must add constraints via `ALTER TABLE` or table rebuild.

---

### 1.3 Ownership Foreign Keys — CONFIRMED PARTIAL

#### A. `academic_sessions.institution_id` — NULLABLE in Flutter, NOT NULL in Laravel

**Flutter:** `academic_session_table.dart:17` — `$institutionId INTEGER` (nullable)
**Laravel:** `2026_12_03_150350:17` — `$table->foreignId('institution_id')->constrained('institutions')->onDelete('restrict');` (NOT NULL)

**Approved Architecture:** Every academic session MUST belong to an institution. Nullable breaks ownership chain.

**Correction:** Make `NOT NULL` in Flutter.

#### B. `levels.academic_program_id` — NULLABLE in Flutter, NOT NULL in Laravel

**Flutter:** `level_table.dart:17` — `$academicProgramId INTEGER` (nullable)
**Laravel:** `2026_12_03_150821:17` — `$table->foreignId('academic_program_id')->constrained('academic_programs')->onDelete('restrict');` (NOT NULL)

**Approved Architecture:** Every level MUST belong to an academic program. Nullable breaks ownership chain.

**Correction:** Make `NOT NULL` in Flutter.

#### C. `course_students` CASCADE vs RESTRICT — CONFIRMED MISMATCH

**Flutter:** `course_student_table.dart:23-25`
```dart
FOREIGN KEY ($courseId) REFERENCES courses(id) ON DELETE RESTRICT,
FOREIGN KEY ($studentId) REFERENCES students(id) ON DELETE RESTRICT,
```

**Laravel:** `2026_12_03_151959:17-19`
```php
$table->foreignId('course_id')->constrained('courses')->onDelete('restrict');
$table->foreignId('student_id')->constrained('students')->onDelete('restrict');
```

**Wait — Flutter shows RESTRICT on both!** Let me re-verify...

**Re-check:** The earlier review reported CASCADE. Let me check the actual file again.

**Actual Flutter Code (line 23-25):** Both show `ON DELETE RESTRICT`. The review report was **incorrect** — Flutter matches Laravel on RESTRICT.

**Conclusion:** No CASCADE vs RESTRICT mismatch on `course_students`. The FKs are correctly RESTRICT in both.

---

### 1.4 Flutter/Laravel Schema Alignment — 34 Missing Columns Classification

| Table | Laravel Column | Flutter Status | Classification | Flutter Needs? |
|-------|----------------|----------------|----------------|----------------|
| `institutions` | type (enum) | Missing | **Required shared** | Yes — provisioning, display |
| `institutions` | email (unique) | Missing | **Required shared** | Yes — contact, verification |
| `institutions` | phone (unique) | Missing | **Required shared** | Yes — contact |
| `institutions` | state | Missing | **Required shared** | Yes — address |
| `institutions` | country | Missing | **Required shared** | Yes — address |
| `institutions` | status (enum) | Missing | **Required shared** | Yes — authorization (active only) |
| `institutions` | address | Missing | **Required shared** | Yes — display |
| `users` | status (enum) | Missing | **Required shared** | Yes — offline auth check |
| `users` | email_verified_at | Missing | Intentional platform-specific | No — server-only |
| `users` | password | Missing | Intentional platform-specific | No — never stored locally |
| `users` | remember_token | Missing | Intentional platform-specific | No — server-only |
| `institution_memberships` | joined_at | Missing | **Required shared** | Yes — provisioning display |
| `faculties` | status (enum) | Missing | **Required shared** | Yes — authorization |
| `departments` | status (enum) | Missing | **Required shared** | Yes — authorization |
| `academic_programs` | duration | Missing | **Required shared** | Yes — display, validation |
| `academic_programs` | qualification_level | Missing | **Required shared** | Yes — display |
| `academic_programs` | status (enum) | Missing | **Required shared** | Yes — authorization |
| `academic_sessions` | start_date | Missing | **Required shared** | Yes — scheduling |
| `academic_sessions` | end_date | Missing | **Required shared** | Yes — scheduling |
| `academic_sessions` | status (enum) | Missing | **Required shared** | Yes — authorization |
| `semesters` | name (string) | Has `value` (int) | **Semantic mismatch** | Decision needed |
| `semesters` | start_date | Missing | **Required shared** | Yes — scheduling |
| `semesters` | end_date | Missing | **Required shared** | Yes — scheduling |
| `semesters` | status (enum) | Missing | **Required shared** | Yes — authorization |
| `levels` | status (enum) | Missing | **Required shared** | Yes — authorization |
| `students` | email | Missing | **Required shared** | Yes — contact |
| `students` | phone | Missing | **Required shared** | Yes — contact |
| `students` | status (enum) | Missing | **Required shared** | Yes — authorization |
| `courses` | units | Missing | **Required shared** | Yes — credit tracking |
| `courses` | status (enum) | Has `is_active` (int) | **Semantic mismatch** | Decision needed |
| `course_students` | status (enum) | Missing | **Required shared** | Yes — enrollment state |
| `lecture_sessions` | start_at (datetime) | Has split fields | **Semantic mismatch** | Decision needed |
| `lecture_sessions` | end_at (datetime) | Has split fields | **Semantic mismatch** | Decision needed |
| `attendance_records` | (none missing) | Has extra `status` | **Platform-specific** | Decision needed |

**Summary:**
- **24 Required shared columns** — must add to Flutter
- **3 Intentional platform-specific** (password, email_verified_at, remember_token) — do NOT add
- **5 Semantic mismatches** — require architectural decisions
- **1 Platform-specific extra** (attendance.status) — requires decision

---

### 1.5 Semantic Mismatches — Detailed Analysis

#### A. Semester: `name` (string) vs `value` (integer)

**Laravel:** `name` VARCHAR — e.g., "Semester 1", "First Semester", "Spring 2026"
**Flutter:** `value` INTEGER — e.g., 1, 2, 3

**Problem:** Different semantics. Laravel allows descriptive names; Flutter assumes sequential integers.

**Safest Alignment:** 
- **Option 1:** Add `name` TEXT to Flutter, keep `value` as computed (derive from name or store both)
- **Option 2:** Migrate Flutter to `name` only, derive integer for UI
- **Recommendation:** Option 1 — add `name` column, keep `value` for backward compatibility during transition. Sync maps Laravel `name` → Flutter `name`; `value` computed locally.

#### B. Lecture Session: `start_at`/`end_at` (DATETIME) vs Split Fields

**Laravel:** `start_at` DATETIME, `end_at` DATETIME (nullable)
**Flutter:** `lecture_date` TEXT, `from_time` TEXT, `to_time` TEXT, `duration_minutes` INTEGER, `week_number` INTEGER, `status` TEXT, `started_at` TEXT

**Problem:** Flutter has 7 columns vs Laravel's 2. Different granularity and use cases.

**Safest Alignment:**
- **Option 1:** Add `start_at`/`end_at` to Flutter, keep split fields for UI convenience, sync maps Laravel → Flutter
- **Option 2:** Migrate Flutter to `start_at`/`end_at` only
- **Recommendation:** Option 1 — add Laravel columns, keep Flutter fields. Sync transformation: `start_at` = `lecture_date` + `from_time`; `end_at` = `lecture_date` + `to_time` (or `start_at` + `duration_minutes`). This preserves Flutter's richer UI model while maintaining sync compatibility.

#### C. Student: `full_name` vs `name`

**Laravel:** `name` VARCHAR
**Flutter:** `full_name` TEXT

**Problem:** Column name only; same semantics.

**Safest Alignment:** Rename Flutter column to `name` (or add `name` alias). Migration: `ALTER TABLE RENAME COLUMN full_name TO name;` — safe, no data loss.

#### D. Course: `is_active` (0/1) vs `status` (enum)

**Laravel:** `status` ENUM('active', 'inactive') DEFAULT 'active'
**Flutter:** `is_active` INTEGER DEFAULT 1

**Problem:** Different representation; enum allows future states (e.g., 'archived', 'pending').

**Safest Alignment:** Change Flutter to `status` TEXT with CHECK constraint `IN ('active', 'inactive')`. Migration: add `status` column, populate from `is_active` (1→'active', 0→'inactive'), drop `is_active`.

#### E. Attendance Record: Flutter `status` vs Laravel (no status)

**Laravel:** No status column (immutable: present by existence, absent by deletion)
**Flutter:** `status` TEXT DEFAULT 'present'

**Problem:** Flutter adds local-only state not in Laravel. Sync direction undefined.

**Safest Alignment:** **Architectural decision required.**
- If Laravel needs attendance status (late, excused, absent): add to Laravel migration
- If Flutter-only for UI: document as local-only, never sync, or map to soft-delete (absent = deleted)
- **Recommendation:** Add to Laravel (participation monitoring is a valid use case). Then sync bidirectional.

---

### 1.6 CASCADE vs RESTRICT — Corrected Finding

**Earlier report claimed:** Flutter `course_students` uses CASCADE on course_id and student_id.

**Actual verification:** Flutter `course_student_table.dart:23-24` shows:
```dart
FOREIGN KEY ($courseId) REFERENCES courses(id) ON DELETE RESTRICT,
FOREIGN KEY ($studentId) REFERENCES students(id) ON DELETE RESTRICT,
```

**Laravel:** Both RESTRICT.

**Conclusion:** **NO MISMATCH.** The review report was incorrect. Both platforms use RESTRICT correctly.

---

## 2. Exact Files Requiring Changes

### Laravel (2 files)

| File | Change | Priority |
|------|--------|----------|
| `app/Models/AttendanceRecord.php` | Add `const UPDATED_AT = null;` | **P0 — Immediate** |
| `config/sanctum.php` | Set `expiration` (e.g., 30 days) | **P1 — Security** |

### Flutter Table Definitions (15 files)

| File | Changes | Priority |
|------|---------|----------|
| `lib/features/institution_memberships/tables/institution_membership_table.dart` | Add `joined_at` column; add `UNIQUE(userId, institutionId)` | **P0** |
| `lib/features/faculties/tables/faculty_table.dart` | Add `status` column; add `UNIQUE(institutionId, name)` | **P0** |
| `lib/features/departments/tables/department_table.dart` | Add `status` column; add `UNIQUE(facultyId, name)` | **P0** |
| `lib/features/academic_programs/tables/academic_program_table.dart` | Add `duration`, `qualification_level`, `status`; add `UNIQUE(departmentId, name)` | **P0** |
| `lib/features/academic_session/tables/academic_session_table.dart` | Make `institutionId` NOT NULL; add `start_date`, `end_date`, `status`; add `UNIQUE(institutionId, name)` | **P0** |
| `lib/features/semesters/tables/semester_table.dart` | Add `name` column; add `start_date`, `end_date`, `status`; consider keeping `value` | **P0** |
| `lib/features/levels/tables/level_table.dart` | Make `academicProgramId` NOT NULL; add `status`; add `UNIQUE(academicProgramId, name)` | **P0** |
| `lib/features/students/tables/student_table.dart` | Rename `fullName` → `name`; add `email`, `phone`, `status`; add `UNIQUE(institutionId, admissionNumber)` | **P0** |
| `lib/features/courses/tables/course_table.dart` | Add `units`, `status` (replace `isActive`); add `UNIQUE(code)` | **P0** |
| `lib/features/courses/enrollments/tables/course_student_table.dart` | Add `status` column | **P0** |
| `lib/features/attendance/lecture_session/tables/lecture_session_table.dart` | Add `start_at`, `end_at` columns (keep existing for UI) | **P1** |
| `lib/features/attendance/attendance/tables/attendance_record_table.dart` | Decision on `status` column | **P1** |
| `lib/features/institutions/tables/institution_table.dart` | Add `type`, `email`, `phone`, `state`, `country`, `status`, `address` | **P1** |
| `lib/features/users/tables/user_table.dart` | Add `status` column | **P1** |
| `lib/data/database/database_service.dart` | Register `sync_outbox` in `onCreate`/`onUpgrade` (deferred) | **P1** |

---

## 3. Recommended Corrections

### 3.1 Immediate Corrections (P0 — Block Acceptance)

| # | Correction | Files | Risk |
|---|------------|-------|------|
| 1 | Add `const UPDATED_AT = null;` to `AttendanceRecord` model | `app/Models/AttendanceRecord.php` | **None** — model-only |
| 2 | Add 8 missing UNIQUE constraints to Flutter tables | 8 table files | **Low** — new tables, no data |
| 3 | Make `academic_sessions.institution_id` NOT NULL | `academic_session_table.dart` | **Low** — new table |
| 4 | Make `levels.academic_program_id` NOT NULL | `level_table.dart` | **Low** — new table |
| 5 | Add 24 required shared columns to Flutter | 13 table files | **Low** — new tables |

### 3.2 Schema Alignment Corrections (P1 — Before Sync)

| # | Correction | Files | Risk |
|---|------------|-------|------|
| 6 | Add `start_at`/`end_at` to `lecture_sessions` (keep split fields) | `lecture_session_table.dart` | **Low** — additive |
| 7 | Add `name` to `semesters` (keep `value`) | `semester_table.dart` | **Low** — additive |
| 8 | Rename `students.full_name` → `name` | `student_table.dart` + migration | **Medium** — data rename |
| 9 | Replace `courses.is_active` with `status` enum | `course_table.dart` + migration | **Medium** — data transform |
| 10 | Decide `attendance_records.status` fate | `attendance_record_table.dart` + Laravel | **Depends** |

### 3.3 Security/Config (P1)

| # | Correction | Files | Risk |
|---|------------|-------|------|
| 11 | Set `sanctum.expiration` (e.g., 30 days) | `config/sanctum.php` | **Low** — config only |

---

## 4. Potential Data-Loss Risks

| Operation | Risk | Mitigation |
|-----------|------|------------|
| Add NOT NULL columns to existing tables | **High** if data exists | Tables are new (v4+) — no existing data at risk |
| Rename `full_name` → `name` | **Medium** — data preserved, column renamed | Use `ALTER TABLE RENAME COLUMN` — safe in SQLite |
| Replace `is_active` (0/1) with `status` ('active'/'inactive') | **Medium** — data transform needed | Migration: `UPDATE courses SET status = CASE WHEN is_active=1 THEN 'active' ELSE 'inactive' END` |
| Add UNIQUE constraints | **Low** — no duplicates in fresh install | If existing data: check for duplicates first |
| Add columns with defaults | **Low** — SQLite handles gracefully | Use `DEFAULT` values |

**Key Finding:** Flutter database is at version 6 with tables created in v4/v5. **No production data exists yet.** All migrations are forward-only on empty/new tables. Data-loss risk is minimal.

---

## 5. Migration Sequence

### Phase 1: Laravel Model Fix (Immediate)
```
1. Edit AttendanceRecord.php → add const UPDATED_AT = null
2. (Optional) config/sanctum.php → set expiration
```

### Phase 2: Flutter Schema v7 — Core Constraints & NOT NULL
```
Version 7 migration in database_service.dart _onUpgrade:
- Add 8 UNIQUE constraints (ALTER TABLE or rebuild)
- Make academic_sessions.institution_id NOT NULL
- Make levels.academic_program_id NOT NULL
- Add 24 required shared columns (ADD COLUMN with defaults)
- Add joined_at to institution_memberships
- Add status to faculties, departments, academic_programs, academic_sessions, semesters, levels, courses, course_students, students, users
- Add type, email, phone, state, country, status, address to institutions
- Add units to courses
- Add name to semesters (keep value)
- Add start_at, end_at to lecture_sessions (keep split fields)
- Add start_date, end_date to academic_sessions, semesters
- Add duration, qualification_level to academic_programs
- Add email, phone to students
- Rename students.full_name → name (ALTER TABLE RENAME COLUMN)
- Replace courses.is_active with status (ADD status, UPDATE, DROP is_active)
```

### Phase 3: Flutter Schema v8 — Semantic Alignments
```
Version 8 migration (if needed):
- Transform courses.is_active → status (data migration)
- Any remaining semantic alignments
```

### Phase 4: Architectural Decisions (Parallel)
```
- Decide attendance_records.status (add to Laravel + Flutter, or remove from Flutter)
- Decide sync_outbox registration
- Decide UUID-to-local-ID mapping
- Decide offline lease period
```

---

## 6. Decisions Requiring Approval

| # | Decision | Options | Recommendation | Blocking? |
|---|----------|---------|----------------|-----------|
| 1 | **Attendance status** | A) Add to Laravel + sync<br>B) Remove from Flutter<br>C) Keep Flutter-only, no sync | A — participation monitoring is valid | **Yes** — affects both platforms |
| 2 | **Semester model** | A) Add `name` to Flutter, keep `value`<br>B) Migrate Flutter to `name` only | A — backward compatible | No — can proceed with A |
| 3 | **Lecture session time** | A) Add `start_at`/`end_at`, keep split fields<br>B) Migrate Flutter to `start_at`/`end_at` only | A — preserves Flutter UI richness | No — can proceed with A |
| 4 | **Course status** | A) Replace `is_active` with `status` enum<br>B) Keep both | A — aligns with Laravel | No — can proceed with A |
| 5 | **Student name** | A) Rename `full_name` → `name`<br>B) Keep both | A — simple rename | No — can proceed with A |
| 6 | **Offline lease** | A) No limit<br>B) 30 days<br>C) 90 days<br>D) Configurable | B — 30 days with forced re-auth | **Yes** — security policy |
| 7 | **Token expiration** | A) Never (current)<br>B) 30 days sliding<br>C) 90 days | B — 30 days sliding | **Yes** — security policy |
| 8 | **UUID mapping** | A) Store both UUID + local ID<br>B) Map on-the-fly<br>C) Add server_id column | A — store `uuid` (same as server) + local `id` | **Yes** — sync design |
| 9 | **Account switch outbox** | A) Add `account_uuid` to sync_outbox<br>B) Clear outbox on switch<br>C) Logic only | A — defense in depth | No — can proceed with A |

---

## 7. Recommended Implementation Order

### Week 1: Unblock Acceptance (P0)
1. ✅ Fix `AttendanceRecord` model (`UPDATED_AT = null`)
2. ✅ Add 8 UNIQUE constraints to Flutter tables
3. ✅ Fix 2 nullable FKs (NOT NULL)
4. ✅ Add 24 required columns to Flutter (schema v7)

### Week 2: Schema Alignment (P1)
5. ✅ Add semantic alignment columns (v7 continued)
6. ✅ Rename `full_name` → `name` (v7)
7. ✅ Replace `is_active` → `status` (v7)
8. ✅ Add `start_at`/`end_at` to lecture_sessions (v7)
9. ✅ Add `name` to semesters (v7)

### Week 3: Decisions & Security (P1)
10. ✅ Decide attendance status (architectural approval)
11. ✅ Decide offline lease / token expiration
12. ✅ Set `sanctum.expiration`
13. ✅ Register `sync_outbox` in database_service.dart

### Week 4: Sync Preparation
14. ✅ Fix SyncOutbox model typos (`opertation`→`operation`, `createdAt`→`created_at`)
15. ✅ UUID mapping strategy implementation
16. ✅ Sync-specific policies in Laravel

---

## 8. Files to Create/Modify Summary

### New Migration Files (Laravel)
- None needed if editing original `attendance_records` migration (not deployed)
- If deployed: 1 migration to drop `updated_at` (but migration shows it was never created!)

### Flutter Schema Migrations
- **v7:** Core constraints, NOT NULL, 24 columns, 8 UNIQUEs, renames, status columns
- **v8:** Semantic transformations (if any remaining)

### Model/Config Changes
- `app/Models/AttendanceRecord.php` — 1 line
- `config/sanctum.php` — 1 line
- 15 Flutter table definition files — column additions

---

## 9. Acceptance Criteria After Corrections

| Checklist Item | Target |
|----------------|--------|
| Attendance immutability (Laravel) | PASS |
| All 8 UNIQUE constraints (Flutter) | PASS |
| Ownership FKs NOT NULL | PASS |
| Required shared columns present | PASS |
| Semantic mismatches resolved | PASS |
| CASCADE/RESTRICT consistent | PASS (already) |
| Security config (token expiry) | PASS |
| Sync_outbox registered | PASS (when sync starts) |

**Expected Result After Phase 1-2:** **ACCEPTED WITH KNOWN GAPS** (architectural decisions pending)

**Expected Result After Phase 3-4:** **ACCEPTED**

---

## 10. Notes

- The original Laravel `attendance_records` migration **never created `updated_at`** — it uses explicit `created_at` + `softDeletes()`. Only the model is missing `UPDATED_AT = null`.
- The "9th missing constraint" (semesters) was a false positive — Laravel has no composite unique on semesters.
- The CASCADE vs RESTRICT mismatch on `course_students` was a false positive — both use RESTRICT.
- Flutter database is at v6 with tables from v4/v5 — **no production data at risk**.
- All missing columns are additive (new columns with defaults) — safe for forward migration.