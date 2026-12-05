# Soft Deletes and Safe FK Deletion — Implementation Report

**Project:** UniAttend — Laravel backend (`attendance_management_system_web/`)
**Date:** 2026-12-04
**Scope:** Laravel only — 14 domain tables + corresponding Eloquent models
**Status:** Implementation complete — migrations written but NOT executed against any database

---

## 1. Files Inspected

### Migrations (all read in full)
| # | File | Table |
|---|------|-------|
| 1 | `database/migrations/0001_01_01_000000_create_users_table.php` | `users` |
| 2 | `database/migrations/2026_12_02_175020_create_institutions_table.php` | `institutions` |
| 3 | `database/migrations/2026_12_02_175033_create_institution_memberships_table.php` | `institution_memberships` |
| 4 | `database/migrations/2026_12_03_144656_create_faculties_table.php` | `faculties` |
| 5 | `database/migrations/2026_12_03_145138_create_departments_table.php` | `departments` |
| 6 | `database/migrations/2026_12_03_145456_create_academic_programs_table.php` | `academic_programs` |
| 7 | `database/migrations/2026_12_03_150350_create_academic_sessions_table.php` | `academic_sessions` |
| 8 | `database/migrations/2026_12_03_150552_create_semesters_table.php` | `semesters` |
| 9 | `database/migrations/2026_12_03_150821_create_levels_table.php` | `levels` |
| 10 | `database/migrations/2026_12_03_151134_create_students_table.php` | `students` |
| 11 | `database/migrations/2026_12_03_151503_create_courses_table.php` | `courses` |
| 12 | `database/migrations/2026_12_03_151959_create_course_students_table.php` | `course_students` |
| 13 | `database/migrations/2026_12_03_152346_create_lecture_sessions_table.php` | `lecture_sessions` |
| 14 | `database/migrations/2026_12_03_152811_create_attendance_records_table.php` | `attendance_records` |

Also inspected (not modified): `devices`, `device_sync_states` migrations; `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, `password_reset_tokens`, `sessions`, `personal_access_tokens` migrations.

### Models (all read in full)
| # | File | Table |
|---|------|-------|
| 1 | `app/Models/User.php` | `users` |
| 2 | `app/Models/Institution.php` | `institutions` |
| 3 | `app/Models/InstitutionMembership.php` | `institution_memberships` |
| 4 | `app/Models/Faculty.php` | `faculties` |
| 5 | `app/Models/Department.php` | `departments` |
| 6 | `app/Models/AcademicProgram.php` | `academic_programs` |
| 7 | `app/Models/AcademicSession.php` | `academic_sessions` |
| 8 | `app/Models/Semester.php` | `semesters` |
| 9 | `app/Models/Level.php` | `levels` |
| 10 | `app/Models/Student.php` | `students` |
| 11 | `app/Models/Course.php` | `courses` |
| 12 | `app/Models/CourseStudent.php` | `course_students` |
| 13 | `app/Models/LectureSession.php` | `lecture_sessions` |
| 14 | `app/Models/AttendanceRecord.php` | `attendance_records` |

Also inspected (not modified): `Actions.php`, `Device.php`, `DeviceSyncState.php`, `Lecturer.php`, `SyncChange.php`, `SyncCheckpoint.php`, `app/Models/Concerns/HasUuid.php`.

### Pre-existing issue found and fixed
`app/Models/InstitutionMembership.php:8` had `use Illuminate\Database\Eloquent.Model;` (dot instead of backslash) — a pre-existing PHP parse error. Fixed to `use Illuminate\Database\Eloquent\Model;`.

---

## 2. Migrations Modified

All 14 domain table-creation migrations were modified directly (no new migration files created). **No migrations were executed against any database.**

### Change 1: Added `$table->softDeletes()` to all 14 tables
Added `$table->softDeletes();` after `$table->timestamps();` in each migration:

| Migration | Line |
|-----------|------|
| `create_users_table.php` | 25 |
| `create_institutions_table.php` | 26 |
| `create_institution_memberships_table.php` | 23 |
| `create_faculties_table.php` | 21 |
| `create_departments_table.php` | 21 |
| `create_academic_programs_table.php` | 23 |
| `create_academic_sessions_table.php` | 23 |
| `create_semesters_table.php` | 24 |
| `create_levels_table.php` | 21 |
| `create_students_table.php` | 26 |
| `create_courses_table.php` | 23 |
| `create_course_students_table.php` | 22 |
| `create_lecture_sessions_table.php` | 24 |
| `create_attendance_records_table.php` | 20 |

### Change 2: Corrected FK deletion behaviour from cascade to restrict

All foreign keys that used `cascadeOnDelete()` or `onDelete('cascade')` were changed to `restrictOnDelete()` or `onDelete('restrict')`:

| Migration | FK Column | Before | After |
|-----------|-----------|--------|-------|
| `institution_memberships` | `user_id` | `cascadeOnDelete()` | `restrictOnDelete()` |
| `institution_memberships` | `institution_id` | `cascadeOnDelete()` | `restrictOnDelete()` |
| `faculties` | `institution_id` | `cascadeOnDelete()` | `restrictOnDelete()` |
| `departments` | `faculty_id` | `cascadeOnDelete()` | `restrictOnDelete()` |
| `academic_programs` | `department_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `academic_sessions` | `institution_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `semesters` | `academic_session_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `levels` | `academic_program_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `students` | `academic_program_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `students` | `institution_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `courses` | `level_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `course_students` | `course_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `course_students` | `student_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `course_students` | `semester_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `lecture_sessions` | `course_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `lecture_sessions` | `semester_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `lecture_sessions` | `institution_membership_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `attendance_records` | `course_student_id` | `onDelete('cascade')` | `onDelete('restrict')` |
| `attendance_records` | `lecture_session_id` | `onDelete('cascade')` | `onDelete('restrict')` |

### Preserved: `setNullOnDelete()` for optional relationship
`students.admission_session_id → academic_sessions` keeps `setNullOnDelete()` because this FK is nullable and the relationship is genuinely optional — losing the admission session reference is acceptable.

### Not modified (per requirements)
- `devices` migration — no soft deletes added; device revocation uses `revoked_at`
- `device_sync_states` migration — no soft deletes added
- All Laravel default tables (`cache`, `jobs`, `users` default auth tables, etc.) — not in scope

---

## 3. Models Modified

All 14 domain models now import and use `Illuminate\Database\Eloquent\SoftDeletes`:

| Model | File | Change |
|-------|------|--------|
| `User` | `app/Models/User.php` | Added `use Illuminate\Database\Eloquent\SoftDeletes;` import; added `SoftDeletes` to `use HasFactory, Notifiable, HasUuid, SoftDeletes;` |
| `Institution` | `app/Models/Institution.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `InstitutionMembership` | `app/Models/InstitutionMembership.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `Faculty` | `app/Models/Faculty.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `Department` | `app/Models/Department.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `AcademicProgram` | `app/Models/AcademicProgram.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `AcademicSession` | `app/Models/AcademicSession.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `Semester` | `app/Models/Semester.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `Level` | `app/Models/Level.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `Student` | `app/Models/Student.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `Course` | `app/Models/Course.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `CourseStudent` | `app/Models/CourseStudent.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `LectureSession` | `app/Models/LectureSession.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |
| `AttendanceRecord` | `app/Models/AttendanceRecord.php` | Added `use SoftDeletes;` after `use HasUuid;`; added `SoftDeletes` import |

**Preserved:** All existing `$fillable` fields, casts, relationships, scopes, `HasUuid` trait usage, and UUID immutability behaviour remain intact. No UUID was added to `$fillable` as part of this task (it was already present from the prior UUID implementation).

---

## 4. Soft-Delete Implementation Status

| # | Table | Migration `$table->softDeletes()` | Model `SoftDeletes` trait | Status |
|---|-------|-----------------------------------|---------------------------|--------|
| 1 | `users` | Yes | Yes | Complete |
| 2 | `institutions` | Yes | Yes | Complete |
| 3 | `institution_memberships` | Yes | Yes | Complete |
| 4 | `faculties` | Yes | Yes | Complete |
| 5 | `departments` | Yes | Yes | Complete |
| 6 | `academic_programs` | Yes | Yes | Complete |
| 7 | `academic_sessions` | Yes | Yes | Complete |
| 8 | `semesters` | Yes | Yes | Complete |
| 9 | `levels` | Yes | Yes | Complete |
| 10 | `students` | Yes | Yes | Complete |
| 11 | `courses` | Yes | Yes | Complete |
| 12 | `course_students` | Yes | Yes | Complete |
| 13 | `lecture_sessions` | Yes | Yes | Complete |
| 14 | `attendance_records` | Yes | Yes | Complete |

**Excluded (correctly):** `devices`, `device_sync_states` — no soft deletes added. Device revocation uses `revoked_at` instead.

---

## 5. Foreign-Key Deletion Behaviour Changes

### Rationale
All domain FKs previously used `cascadeOnDelete()` / `onDelete('cascade')`, meaning a hard delete of a parent would physically delete all child records. This is incompatible with soft-delete-based synchronization because:
- Physical cascades bypass Laravel's soft-delete mechanism entirely
- Historical attendance and academic records would be lost when a parent is removed
- Sync queries that include soft-deleted records would find missing children

### Changes made
All 18 cascade FKs across the 13 child tables were changed to `restrictOnDelete()` / `onDelete('restrict')`. This means:
- At the database level, attempting to hard-delete a parent that has children will be blocked by the FK constraint
- Laravel's `delete()` (soft delete) sets `deleted_at` and does NOT trigger DB `ON DELETE` actions, so soft-deleting a parent leaves children intact with their FK references preserved
- Historical records remain queryable via `withTrashed()` on child models

### Exception: `students.admission_session_id`
Kept as `setNullOnDelete()` because:
- The column is nullable
- The admission session relationship is optional — a student can exist without an admission session
- Nulling the FK on hard delete is acceptable and does not destroy the student record

### FK behaviour summary table

| Parent → Child | FK on child | Behaviour | Reason |
|----------------|-------------|-----------|--------|
| users → institution_memberships | `user_id` | restrict | Memberships must survive user soft-delete |
| institutions → institution_memberships | `institution_id` | restrict | Memberships must survive institution soft-delete |
| institutions → faculties | `institution_id` | restrict | Faculties must survive institution soft-delete |
| faculties → departments | `faculty_id` | restrict | Departments must survive faculty soft-delete |
| departments → academic_programs | `department_id` | restrict | Programs must survive department soft-delete |
| institutions → academic_sessions | `institution_id` | restrict | Sessions must survive institution soft-delete |
| academic_sessions → semesters | `academic_session_id` | restrict | Semesters must survive session soft-delete |
| academic_programs → levels | `academic_program_id` | restrict | Levels must survive program soft-delete |
| academic_programs → students | `academic_program_id` | restrict | Students must survive program soft-delete |
| institutions → students | `institution_id` | restrict | Students must survive institution soft-delete |
| academic_sessions → students | `admission_session_id` | setNull | Optional relationship; nullable FK |
| levels → courses | `level_id` | restrict | Courses must survive level soft-delete |
| courses → course_students | `course_id` | restrict | Enrolments must survive course soft-delete |
| students → course_students | `student_id` | restrict | Enrolments must survive student soft-delete |
| semesters → course_students | `semester_id` | restrict | Enrolments must survive semester soft-delete |
| courses → lecture_sessions | `course_id` | restrict | Sessions must survive course soft-delete |
| semesters → lecture_sessions | `semester_id` | restrict | Sessions must survive semester soft-delete |
| institution_memberships → lecture_sessions | `institution_membership_id` | restrict | Sessions must survive membership soft-delete |
| course_students → attendance_records | `course_student_id` | restrict | Attendance must survive enrolment soft-delete |
| lecture_sessions → attendance_records | `lecture_session_id` | restrict | Attendance must survive session soft-delete |

---

## 6. Relationships Requiring Special Treatment

### Default query scope
All `SoftDeletes`-enabled models automatically exclude soft-deleted records from normal queries (`get()`, `find()`, relationship queries, etc.). Soft-deleted records are accessible via `withTrashed()`, and only soft-deleted records via `onlyTrashed()`.

### `belongsToMany` relationships
- `Student::courses()` and `Course::students()` use the `course_students` pivot table with `withTimestamps()`. Since `course_students` now soft-deletes, pivot records that are soft-deleted will be excluded from `belongsToMany` results by default. This is correct for sync — soft-deleted enrolments should not appear as active.

### Restoration
No automatic parent/child restore behaviour was added. Restoring a parent via `restore()` does not restore children, and vice versa. This matches the requirement that restoration should not silently produce inconsistent parent/child states.

### `HasUuid` coexistence
The `HasUuid` trait and `SoftDeletes` trait coexist without conflict:
- `HasUuid` hooks `creating` (generates UUID if empty) and `updating` (prevents UUID changes)
- `SoftDeletes` hooks `deleting` (sets `deleted_at` instead of hard delete) and `restored` (clears `deleted_at`)
- No overlapping event handlers

---

## 7. Tests and Checks Performed

| Check | Result |
|-------|--------|
| PHP syntax check on all 28 modified files | All passed — no syntax errors |
| Pre-existing parse error in `InstitutionMembership.php:8` | Fixed (`.` → `\` in namespace) |
| `php artisan test` | 2 tests, 2 passed, 0 failed |
| SoftDeletes column present in all 14 migrations | Verified via grep |
| SoftDeletes trait in all 14 models | Verified via grep |
| No SoftDeletes on `devices` / `device_sync_states` | Verified |
| `setNullOnDelete()` preserved for `admission_session_id` | Verified |
| No cascade FKs remaining on domain tables | Verified |

**Note:** Migrations were NOT executed against any database (MySQL or SQLite). The `database.sqlite` file in `database/` is vestigial — the active connection is MySQL per `.env`. Running `php artisan migrate` against MySQL requires database credentials and was not performed per safety requirements.

---

## 8. Outstanding Issues and Required Migration Commands

### Migration execution required
The migration files have been modified but **not executed**. To apply these changes:

```bash
# Fresh install (no existing data):
php artisan migrate

# Existing database with data — softDeletes() on existing tables:
# Adding a nullable softDeletes() column to existing tables is safe.
# However, if migrations have already been run, you must either:
#   a) Roll back and re-migrate (NOT recommended if data exists), or
#   b) Create a new additive migration: php artisan make:migration add_soft_deletes_to_domain_tables
```

**Important:** If any of these migrations have already been deployed against a database containing data, you must **not** simply re-run them. Instead, create a new additive migration that adds `$table->softDeletes()` to each existing table. Modifying an already-deployed migration's `up()` method will not apply changes to existing databases.

### FK constraint changes on existing databases
If migrations have already been deployed, changing `onDelete('cascade')` to `onDelete('restrict')` in a migration file will not affect existing database constraints. You would need a separate migration to drop and recreate foreign keys with the new `ON DELETE RESTRICT` behaviour.

### No destructive commands were run
- No `migrate:fresh`, `migrate:refresh`, or `migrate:rollback` was executed
- No database records were deleted or modified
- No Flutter files were modified
- No authentication behaviour was changed
- No academic business rules were changed

---

## 9. Summary

All 14 domain tables now support soft deletes with `$table->softDeletes()` in their migrations and `SoftDeletes` trait in their models. All foreign keys that previously cascaded deletes now restrict them, protecting historical attendance and academic data from physical deletion when a parent is soft-deleted. The `devices` and `device_sync_states` tables were intentionally excluded. UUID functionality remains intact across all models. All 28 modified files pass PHP syntax checks, and the Laravel test suite passes (2/2 tests).

**Next step:** Execute the migrations against the target database (or create additive migrations if already deployed), then proceed with synchronization API implementation that queries soft-deleted records via `withTrashed()`.
