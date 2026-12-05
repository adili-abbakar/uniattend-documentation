# Laravel UUID Implementation Plan

**Project:** UniAttend — Laravel backend (`attendance_management_system_web/`)
**Scope:** Add UUID v4 identity to 13 domain tables for Flutter synchronization
**Date:** 2026-12-04
**Author:** Kilo
**Status:** Inspection and planning only — no source code, migrations, or database changes made.

---

## 1. Purpose

UniAttend Version 2 requires offline-first synchronization between the Flutter client (SQLite) and the Laravel backend (MySQL). The agreed identity strategy is:

- Every synchronization-capable record keeps its integer `id` as the local primary key.
- Every synchronization-capable record also receives a UUID v4.
- The UUID is the permanent shared identity between Laravel, Flutter, and multiple devices.
- Integer IDs are **never** used as cross-system identifiers.
- UUIDs are unique, immutable, and auto-generated when Laravel creates a record.

This plan covers adding UUID support to Laravel only. No Flutter changes, no sync tables, no device registration, no API endpoints, and no authentication changes are included.

---

## 2. Current source findings

### 2.1 Environment
- Laravel Framework 13.44.1, PHP 8.3+
- Database connection: MySQL (`uniattend`) per `.env`
- No existing UUID trait, no model boot methods, no observers, no concerns directory
- `composer.json` has no UUID-specific package; Laravel's `Illuminate\Support\Str::uuid()` (Ramsey UUID) is available by default
- The only existing `uuid` column is on `failed_jobs` (`database/migrations/0001_01_01_000002_create_jobs_table.php:39`) — unrelated to domain data

### 2.2 Migrations relevant to UUID (all 13 tables use `$table->id()` as PK)

| # | Migration file | Table | FK pattern |
|---|---|---|---|
| 1 | `2026_12_02_175020_create_institutions_table.php` | `institutions` | none (root) |
| 2 | `2026_12_02_175033_create_institution_memberships_table.php` | `institution_memberships` | `user_id→users`, `institution_id→institutions` |
| 3 | `2026_12_03_144656_create_faculties_table.php` | `faculties` | `institution_id→institutions` cascade |
| 4 | `2026_12_03_145138_create_departments_table.php` | `departments` | `faculty_id→faculties` cascade |
| 5 | `2026_12_03_145456_create_academic_programs_table.php` | `academic_programs` | `department_id→departments` cascade |
| 6 | `2026_12_03_150350_create_academic_sessions_table.php` | `academic_sessions` | `institution_id→institutions` cascade |
| 7 | `2026_12_03_150552_create_semesters_table.php` | `semesters` | `academic_session_id→academic_sessions` cascade |
| 8 | `2026_12_03_150821_create_levels_table.php` | `levels` | `academic_program_id→academic_programs` cascade |
| 9 | `2026_12_03_151134_create_students_table.php` | `students` | `academic_program_id→academic_programs`, `institution_id→institutions`, `admission_session_id→academic_sessions` (setNull) |
| 10 | `2026_12_03_151503_create_courses_table.php` | `courses` | `level_id→levels` cascade |
| 11 | `2026_12_03_151959_create_course_students_table.php` | `course_students` | `course_id→courses`, `student_id→students`, `semester_id→semesters` cascade |
| 12 | `2026_12_03_152346_create_lecture_sessions_table.php` | `lecture_sessions` | `course_id→courses`, `semester_id→semesters`, `institution_membership_id→institution_memberships` cascade |
| 13 | `2026_12_03_152811_create_attendance_records_table.php` | `attendance_records` | `course_student_id→course_students`, `lecture_session_id→lecture_sessions` cascade |

**Verification:** All 13 tables use `$table->id()` (bigInteger autoincrement PK). All FKs use `foreignId()->constrained()` with `onDelete('cascade')` / `cascadeOnDelete()` / `setNullOnDelete()`. None use soft deletes (`softDeletes()` not used anywhere). No model has `$uuid` or a `uuid` column currently.

### 2.3 Eloquent models (all 13 target models read in full)

| Model | File | Fillable | Relationships | UUID-ready? |
|---|---|---|---|---|
| `Institution` | `app/Models/Institution.php` | name, type, email, phone, state, country, status, address | memberships, faculties, academicSessions | No — no `uuid` |
| `Faculty` | `app/Models/Faculty.php` | institution_id, name, status | departments, institution | No |
| `Department` | `app/Models/Department.php` | faculty_id, name, status | faculty, academicPrograms | No |
| `AcademicProgram` | `app/Models/AcademicProgram.php` | department_id, name, duration, qualification_level, status | department, levels, students | No |
| `AcademicSession` | `app/Models/AcademicSession.php` | institution_id, name, start_date, end_date, status | institution, semesters, admittedStudents | No |
| `Semester` | `app/Models/Semester.php` | academic_session_id, name, start_date, end_date, status | academicSession, courseStudents, lectureSessions | No |
| `Level` | `app/Models/Level.php` | academic_program_id, name, status | academicProgram, courses | No |
| `Student` | `app/Models/Student.php` | academic_program_id, admission_session_id, admission_number, name, email, phone, status | academicProgram, admissionSession, courses, courseStudents | No |
| `Course` | `app/Models/Course.php` | level_id, title, code, units, status | level, courseStudents, students, lectureSessions | No |
| `CourseStudent` | `app/Models/CourseStudent.php` | course_id, student_id, semester_id, status | course, student, semester, attendanceRecords | No |
| `InstitutionMembership` | `app/Models/InstitutionMembership.php` | user_id, institution_id, role, status, joined_at | user, institution, lectureSessions | No |
| `LectureSession` | `app/Models/LectureSession.php` | course_id, semester_id, institution_membership_id, session_number, start_at, end_at | course, semester, institutionMembership, attendanceRecords | No |
| `AttendanceRecord` | `app/Models/AttendanceRecord.php` | course_student_id, lecture_session_id | courseStudent, lectureSession | No |

**No model boot methods, no traits, no observers exist.** All models extend `Illuminate\Database\Eloquent\Model` directly.

### 2.4 Factories and tests

- **Factories:** Only `database/factories/UserFactory.php` exists. No factories for any of the 13 target models.
- **Tests:** `tests/Feature/ExampleTest.php` (trivial GET `/` → 200) and `tests/Unit/ExampleTest.php` (`expect(true)->toBeTrue()`). Neither touches the 13 tables. `tests/Pest.php` does not enable `RefreshDatabase` by default (commented out).
- **Compatibility impact:** Adding UUID columns is backward-compatible for existing tests/factories since no factory or test references the 13 models directly. New factories for target models would need `uuid` handled (trait generates it automatically).

### 2.5 Relationships and FKs preserved
All existing `belongsTo` / `hasMany` / `belongsToMany` relationships use integer FK columns (`course_id`, `student_id`, `institution_id`, etc.). These remain unchanged. The UUID column is additive — it does not replace or alter any FK.

---

## 3. Tables requiring UUIDs and why

All 13 tables require UUIDs. Each either carries synchronized data or is a reference record Flutter must resolve via shared identity.

| # | Table | Role in sync | Why UUID needed |
|---|---|---|---|
| 1 | `institutions` | Reference record | Multi-tenancy root; Flutter needs stable ID to scope data per institution |
| 2 | `faculties` | Reference record | Belongs to institution; Flutter resolves faculty records via UUID |
| 3 | `departments` | Reference record | Belongs to faculty; Flutter resolves department records via UUID |
| 4 | `academic_programs` | Reference record | Belongs to department; Flutter resolves program records via UUID |
| 5 | `academic_sessions` | Reference + sync | Belongs to institution; Flutter syncs session data |
| 6 | `semesters` | Reference + sync | Belongs to academic_session; Flutter links courses/lectures to semesters |
| 7 | `levels` | Reference + sync | Belongs to academic_program; Flutter links courses to levels |
| 8 | `students` | Sync data | Attendance records relate to students; Flutter creates/reads students offline |
| 9 | `courses` | Sync data | Lecture sessions relate to courses; Flutter manages courses offline |
| 10 | `course_students` | Sync link | Enrolment pivot linking courses, students, semesters; attendance records reference it |
| 11 | `institution_memberships` | Auth + sync | Lecturer-institution linkage; needed to scope devices and sync data per lecturer |
| 12 | `lecture_sessions` | Sync data | Core attendance scope; Flutter creates sessions offline |
| 13 | `attendance_records` | Primary sync data | The main offline-created data; must be matched across devices via UUID |

**Excluded (per scope):** `users`, `personal_access_tokens`, `password_reset_tokens`, `sessions`, `cache`, `jobs`, and Laravel default tables are not in scope for UUID addition.

---

## 4. UUID trait design

### 4.1 File location
`app/Models/Concerns/HasUuid.php` (create `app/Models/Concerns/` directory)

### 4.2 Trait responsibilities
1. Auto-generate UUID v4 on model creation (`creating` event) if `uuid` is empty.
2. Prevent UUID changes on update (`updating` event reverts dirty `uuid`).
3. Expose a `getUuid()` accessor (optional, for consistency).
4. Make `uuid` non-fillable by default (set via event, not mass assignment) — models can add to `$fillable` if they want factory/seed control.

### 4.3 Trait code

```php
<?php

namespace App\Models\Concerns;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Str;

trait HasUuid
{
    /**
     * Boot the HasUuid trait for the model.
     */
    protected static function bootHasUuid(): void
    {
        static::creating(function (Model $model): void {
            if (empty($model->uuid)) {
                $model->uuid = (string) Str::uuid();
            }
        });

        static::updating(function (Model $model): void {
            if ($model->isDirty('uuid')) {
                $model->uuid = $model->getOriginal('uuid');
            }
        });
    }

    /**
     * Get the model's UUID.
     */
    public function getUuid(): string
    {
        return (string) $this->uuid;
    }
}
```

### 4.4 Model adoption
Each of the 13 models adds:
```php
use App\Models\Concerns\HasUuid;
use HasUuid; // inside class
```
and adds `'uuid'` to `$fillable` (to allow factories/seeders to set it explicitly when needed, though the trait auto-generates it).

---

## 5. Recommended migration sequence

### Principle
- Preserve integer PKs and all FKs — **no column drops or type changes**.
- Add `uuid` as `string(36)->nullable()->unique()` first.
- Backfill existing rows.
- Make `uuid` non-nullable.
- Add unique index (already done at add time).

### Migration order (parent-first for logical clarity; FKs are unchanged so order is not integrity-critical)

1. `2026_12_04_add_uuid_to_institutions_table.php`
2. `2026_12_04_add_uuid_to_faculties_table.php`
3. `2026_12_04_add_uuid_to_departments_table.php`
4. `2026_12_04_add_uuid_to_academic_programs_table.php`
5. `2026_12_04_add_uuid_to_academic_sessions_table.php`
6. `2026_12_04_add_uuid_to_semesters_table.php`
7. `2026_12_04_add_uuid_to_levels_table.php`
8. `2026_12_04_add_uuid_to_students_table.php`
9. `2026_12_04_add_uuid_to_courses_table.php`
10. `2026_12_04_add_uuid_to_course_students_table.php`
11. `2026_12_04_add_uuid_to_institution_memberships_table.php`
12. `2026_12_04_add_uuid_to_lecture_sessions_table.php`
13. `2026_12_04_add_uuid_to_attendance_records_table.php`

### Per-migration structure (three-phase within each migration or across three migrations)

**Option A — Single migration per table (recommended for clarity):**

```php
public function up(): void
{
    // Phase 1: Add nullable uuid column with unique index
    Schema::table('institutions', function (Blueprint $table) {
        $table->string('uuid', 36)->nullable()->unique()->after('id');
    });

    // Phase 2: Backfill existing records
    DB::table('institutions')->whereNull('uuid')->chunk(500, function ($rows) {
        foreach ($rows as $row) {
            DB::table('institutions')
                ->where('id', $row->id)
                ->update(['uuid' => (string) Str::uuid()]);
        }
    });

    // Phase 3: Make uuid non-nullable
    Schema::table('institutions', function (Blueprint $table) {
        $table->string('uuid', 36)->nullable(false)->unique()->change();
    });
}
```

**Note on MySQL column change:** MySQL 8.0+ supports `->change()` for modifying nullability. Verify MySQL version supports this before executing. If not, use `DB::statement('ALTER TABLE ... MODIFY ...')`.

**Option B — Three migrations (add nullable → backfill → make not-null):** Safer for very large tables but 39 migration files. Option A is preferred for this codebase size.

### Rollback (`down()`)
```php
public function down(): void
{
    Schema::table('institutions', function (Blueprint $table) {
        $table->dropUnique(['uuid']);
        $table->dropColumn('uuid');
    });
}
```

---

## 6. Existing-record backfill strategy

### Approach
- All 13 tables are expected to be small-to-medium (reference data + attendance). Row-by-row backfill in PHP within the migration is acceptable and guarantees UUID v4.
- Use `chunk(500)` to avoid memory issues on larger tables.
- Each backfill runs inside the same migration that adds the column, ensuring atomicity per table (one table at a time).

### Alternative (raw SQL, faster but MySQL UUID() is v1)
```php
DB::statement("UPDATE institutions SET uuid = UUID() WHERE uuid IS NULL");
```
**Not recommended** because MySQL `UUID()` generates v1 UUIDs, not v4. The requirement specifies UUID v4. Use PHP `Str::uuid()` for correctness.

### Empty tables
If a table has no rows, backfill is a no-op — safe.

### Downtime
Adding a nullable column and backfilling on small tables is near-instant. Making `uuid` not-null requires a table scan but no rewrite on MySQL 8.0+ for nullability-only changes.

---

## 7. Factory and test changes

### 7.1 Factories
No factories exist for the 13 target models. When factories are created later (out of scope for this plan), they should:
- Not set `uuid` manually (trait auto-generates on `creating`).
- Or set `uuid` explicitly if deterministic test data is needed — in which case the trait's `creating` check (`if (empty($model->uuid))`) preserves the explicit value.

### 7.2 Existing tests
- `tests/Feature/ExampleTest.php` and `tests/Unit/ExampleTest.php` do not touch the 13 models — no changes needed.
- `tests/Pest.php` does not enable `RefreshDatabase` — no migration interference.

### 7.3 Future tests
When tests are written for the 13 models, use `RefreshDatabase` and assert:
- `uuid` is present after `Model::factory()->create()`.
- `uuid` matches `/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/` (UUID v4).
- `uuid` is unique within the table.
- Attempting to update `uuid` does not change the stored value.

---

## 8. Risks and safeguards

| Risk | Safeguard |
|---|---|
| **Migration partially fails** (column added but backfill incomplete) | Each migration is self-contained: add column → backfill → make not-null. If it fails mid-way, rerun after manual cleanup or fix the offending rows. |
| **MySQL `->change()` not supported** | Verify MySQL 8.0+ before running. Fallback: `DB::statement('ALTER TABLE ... MODIFY uuid VARCHAR(36) NOT NULL')`. |
| **Duplicate UUID during backfill** | UUID v4 collision probability is negligible. Unique constraint enforces database-level safety. |
| **UUID accidentally mass-assigned and overwritten** | `updating` event reverts dirty `uuid`. Do not include `uuid` in user-facing request validation. |
| **Existing integer FKs break** | No FK columns are modified. Integer PKs and FKs remain untouched. |
| **Flutter integer ID collision** | By design, Flutter never uses Laravel integer IDs as identifiers — UUID is the cross-system key. |
| **Large table backfill timeouts** | Use `chunk(500)`. Tables are expected to be small (reference data). |

### Data safety checklist (verify before executing migrations)
1. MySQL version ≥ 8.0 (for `->change()` support).
2. No application code references `$model->uuid` yet (it doesn't — new feature).
3. No existing data depends on a `uuid` column (none exists).
4. Backups available before running migrations on production.

---

## 9. Exact implementation steps

### Step 1 — Create the UUID trait
Create `app/Models/Concerns/HasUuid.php` with the trait code from Section 4.3. Register the `Concerns` namespace if autoloading needs it (PSR-4 `App\Models\Concerns\` maps to `app/Models/Concerns/` — Laravel's default autoload covers `App\` → `app/`, so subdirectories work automatically).

### Step 2 — Adopt trait in 13 models
For each model file, add:
```php
use App\Models\Concerns\HasUuid;
```
inside the class, and add `'uuid'` to `$fillable`:
```php
protected $fillable = [
    'uuid',
    // ... existing fields
];
```

### Step 3 — Create 13 migration files
Create one migration per table (Section 5), following Option A structure. Name them sequentially with the same date prefix so they run together:
- `2026_12_04_add_uuid_to_*_table.php`

### Step 4 — Review migrations
- Verify each `Schema::table()` targets the correct table name.
- Verify `->after('id')` placement (optional, cosmetic).
- Verify `down()` drops the unique index and column.

### Step 5 — Do NOT execute migrations
Per scope restrictions, migrations are written but not run against any database. The user must execute them manually when ready, after verifying MySQL version and backups.

### Step 6 — Future (out of scope)
- Device registration, `sync_changes`, `device_sync_states` tables.
- API endpoints for sync push/pull.
- Flutter UUID storage and sync client.

---

## 10. Decisions requiring your approval

1. **Migration strategy:** Single migration per table with add→backfill→make-not-null (Option A) vs. three separate migration phases (add nullable → backfill → make not-null across 39 files). Option A is recommended.

2. **MySQL nullability change:** Use Laravel `->change()` (requires MySQL 8.0+) vs. raw `DB::statement('ALTER TABLE ... MODIFY ...')` fallback. Please confirm your MySQL version.

3. **`uuid` in `$fillable`:** Add `'uuid'` to each model's `$fillable` (allows factories/seeders to set it; trait still auto-generates if empty) vs. keep it guarded (trait-only, no mass assignment). Recommended: add to `$fillable`.

4. **Column placement:** `->after('id')` for readability vs. append at end. Cosmetic only; recommended `after('id')`.

5. **Backfill method:** PHP `Str::uuid()` via `chunk()` (UUID v4, guaranteed correct) vs. MySQL `UUID()` raw SQL (faster but v1). Recommended: PHP `Str::uuid()` per the UUID v4 requirement.

---

## 11. Verification performed

All findings verified by direct read of source:
- 17 migration files read in full (`database/migrations/`)
- 19 model files read in full (`app/Models/`)
- 1 factory file read (`database/factories/UserFactory.php`)
- 2 test files read (`tests/Feature/ExampleTest.php`, `tests/Unit/ExampleTest.php`)
- `composer.json` read — Laravel 13.44.1, no UUID package installed
- Grep for `boot|creating|updating|uuid|Str::uuid` in `app/` and `database/` — no existing UUID trait, no model boot methods, no observers

No source code, migrations, factories, tests, or database records were modified. No migrations were executed against any database.
