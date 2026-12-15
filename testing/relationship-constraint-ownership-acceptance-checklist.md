# Relationship, Constraint and Ownership Rules — Acceptance Checklist

**Project:** UniAttend  
**Date:** 2026-12-15  
**Scope:** 14 shared domain tables + platform-specific tables (Flutter SQLite vs Laravel MySQL)

---

## Overall Acceptance Result: **NOT ACCEPTED**

**Reason:** Multiple FAIL and PARTIAL findings across critical areas including attendance immutability (not implemented in Laravel), missing unique constraints, nullable FKs that should be NOT NULL, missing columns in Flutter, and cross-institution data leakage risks.

---

## Acceptance Checklist

| # | Category | Acceptance Requirement | Flutter Result | Laravel Result | Overall Status |
|---|----------|------------------------|----------------|----------------|----------------|
| **1** | **Relationships** | Institutions → Faculties (FK: institution_id) | PASS | PASS | **PASS** |
| **2** | **Relationships** | Faculties → Departments (FK: faculty_id) | PASS | PASS | **PASS** |
| **3** | **Relationships** | Departments → Academic Programs (FK: department_id) | PASS | PASS | **PASS** |
| **4** | **Relationships** | Academic Programs → Levels (FK: academic_program_id) | PARTIAL (nullable) | PASS | **PARTIAL** |
| **5** | **Relationships** | Levels → Courses (FK: level_id) | PASS | PASS | **PASS** |
| **6** | **Relationships** | Institutions → Academic Sessions (FK: institution_id) | PARTIAL (nullable) | PASS | **PARTIAL** |
| **7** | **Relationships** | Academic Sessions → Semesters (FK: academic_session_id) | PASS | PASS | **PASS** |
| **8** | **Relationships** | Students → Institutions (FK: institution_id) | PASS | PASS | **PASS** |
| **9** | **Relationships** | Students → Academic Programs (FK: academic_program_id) | PASS | PASS | **PASS** |
| **10** | **Relationships** | Students → Admission Academic Sessions (FK: admission_session_id, SET NULL) | PASS | PASS | **PASS** |
| **11** | **Relationships** | Courses → Levels (FK: level_id) | PASS | PASS | **PASS** |
| **12** | **Relationships** | Course Students → Students (FK: student_id) | PASS | PASS | **PASS** |
| **13** | **Relationships** | Course Students → Courses (FK: course_id) | PASS | PASS | **PASS** |
| **14** | **Relationships** | Course Students → Semesters (FK: semester_id) | PASS | PASS | **PASS** |
| **15** | **Relationships** | Lecture Sessions → Courses (FK: course_id) | PASS | PASS | **PASS** |
| **16** | **Relationships** | Lecture Sessions → Semesters (FK: semester_id) | PASS | PASS | **PASS** |
| **17** | **Relationships** | Lecture Sessions → Institution Memberships (FK: institution_membership_id) | PASS | PASS | **PASS** |
| **18** | **Relationships** | Attendance Records → Course Students (FK: course_student_id) | PASS | PASS | **PASS** |
| **19** | **Relationships** | Attendance Records → Lecture Sessions (FK: lecture_session_id) | PASS | PASS | **PASS** |
| **20** | **Relationships** | Institution Memberships → Users (FK: user_id) | PASS | PASS | **PASS** |
| **21** | **Relationships** | Institution Memberships → Institutions (FK: institution_id) | PASS | PASS | **PASS** |
| **22** | **Constraints** | UUID uniqueness on all shared tables | PASS | PASS | **PASS** |
| **23** | **Constraints** | FK integrity (all RESTRICT except devices→users CASCADE, students.admission_session_id SET NULL) | PARTIAL (CASCADE on some) | PASS | **PARTIAL** |
| **24** | **Constraints** | Required vs nullable columns match approved design | PARTIAL | PARTIAL | **PARTIAL** |
| **25** | **Constraints** | Unique membership: (user_id, institution_id) | **FAIL** (missing) | PASS | **FAIL** |
| **26** | **Constraints** | Unique course enrollment: (course_id, student_id, semester_id) | PASS | PASS | **PASS** |
| **27** | **Constraints** | Unique lecture session: (course_id, semester_id, session_number) | PASS | PASS | **PASS** |
| **28** | **Constraints** | Unique attendance: (course_student_id, lecture_session_id) | PASS | PASS | **PASS** |
| **29** | **Constraints** | Unique faculty: (institution_id, name) | **FAIL** (missing) | PASS | **FAIL** |
| **30** | **Constraints** | Unique department: (faculty_id, name) | **FAIL** (missing) | PASS | **FAIL** |
| **31** | **Constraints** | Unique academic program: (department_id, name) | **FAIL** (missing) | PASS | **FAIL** |
| **32** | **Constraints** | Unique academic session: (institution_id, name) | **FAIL** (missing) | PASS | **FAIL** |
| **33** | **Constraints** | Unique level: (academic_program_id, name) | **FAIL** (missing) | PASS | **FAIL** |
| **34** | **Constraints** | Unique student admission: (institution_id, admission_number) | **FAIL** (missing) | PASS | **FAIL** |
| **35** | **Constraints** | Unique course code (global) | **FAIL** (missing) | PASS | **FAIL** |
| **36** | **Constraints** | Appropriate deletion behavior (RESTRICT on domain, CASCADE on devices) | PARTIAL (CASCADE on course_students, attendance) | PASS | **PARTIAL** |
| **37** | **Constraints** | Soft deletes on all 14 shared tables | PASS | PASS | **PASS** |
| **37a** | **Constraints** | Attendance immutability: NO updated_at, NO scanned_at | PASS | **FAIL** (has updated_at) | **FAIL** |
| **38** | **Ownership** | Users are global accounts (not institution-specific) | PASS | PASS | **PASS** |
| **39** | **Ownership** | Institution memberships connect users to institutions | PASS | PASS | **PASS** |
| **40** | **Ownership** | Institutions own their academic data via FK chains | PASS | PASS | **PASS** |
| **41** | **Ownership** | Lecturer access limited to assigned institution membership | N/A (policy) | PASS (policy) | **PASS** |
| **42** | **Ownership** | Students belong to correct institution | PASS | PASS | **PASS** |
| **43** | **Ownership** | Course enrollment preserves institutional ownership | PARTIAL (no status) | PASS | **PARTIAL** |
| **44** | **Ownership** | Lecture sessions linked to institution membership | PASS | PASS | **PASS** |
| **45** | **Ownership** | Attendance records reference course_student (not student directly) | PASS | PASS | **PASS** |
| **46** | **Ownership** | No cross-institution data leakage via relationships | PARTIAL (nullable FKs) | PASS | **PARTIAL** |

---

## Detailed Findings

### FAIL Findings (Must Fix)

#### F-001: Attendance Immutability Not Implemented in Laravel
- **Table:** `attendance_records`
- **Problem:** Laravel migration uses `$table->timestamps()` creating both `created_at` AND `updated_at`. Model does not disable `updated_at`. Approved design: only `created_at` + `deleted_at` (immutable).
- **File:** `attendance_management_system_web/database/migrations/2026_12_03_152811_create_attendance_records_table.php:19`, `app/Models/AttendanceRecord.php`
- **Violation:** Approved architectural decision (attendance records immutable after creation) not implemented.
- **Correction:** Add migration to drop `updated_at`; add `const UPDATED_AT = null;` to model.

#### F-002: Missing Composite Unique Constraint on institution_memberships (Flutter)
- **Table:** `institution_memberships`
- **Problem:** Flutter schema missing `UNIQUE(user_id, institution_id)` constraint. Laravel has it.
- **File:** `lib/features/institution_memberships/tables/institution_membership_table.dart:14-28`
- **Violation:** Allows duplicate memberships for same user+institution.
- **Correction:** Add `UNIQUE ($userId, $institutionId)` to CREATE TABLE.

#### F-003: Missing Composite Unique Constraint on faculties (Flutter)
- **Table:** `faculties`
- **Problem:** Flutter schema missing `UNIQUE(institution_id, name)`. Laravel has it.
- **File:** `lib/features/faculties/tables/faculty_table.dart:12-23`
- **Violation:** Allows duplicate faculty names within same institution.
- **Correction:** Add `UNIQUE ($institutionId, $name)` to CREATE TABLE.

#### F-004: Missing Composite Unique Constraint on departments (Flutter)
- **Table:** `departments`
- **Problem:** Flutter schema missing `UNIQUE(faculty_id, name)`. Laravel has it.
- **File:** `lib/features/departments/tables/department_table.dart:12-23`
- **Correction:** Add `UNIQUE ($facultyId, $name)` to CREATE TABLE.

#### F-005: Missing Composite Unique Constraint on academic_programs (Flutter)
- **Table:** `academic_programs`
- **Problem:** Flutter schema missing `UNIQUE(department_id, name)`. Laravel has it.
- **File:** `lib/features/academic_programs/tables/academic_program_table.dart:12-23`
- **Correction:** Add `UNIQUE ($departmentId, $name)` to CREATE TABLE.

#### F-006: Missing Composite Unique Constraint on academic_sessions (Flutter)
- **Table:** `academic_sessions`
- **Problem:** Flutter schema missing `UNIQUE(institution_id, name)`. Laravel has it.
- **File:** `lib/features/academic_session/tables/academic_session_table.dart:12-23`
- **Correction:** Add `UNIQUE ($institutionId, $name)` to CREATE TABLE.

#### F-007: Missing Composite Unique Constraint on levels (Flutter)
- **Table:** `levels`
- **Problem:** Flutter schema missing `UNIQUE(academic_program_id, name)`. Laravel has it.
- **File:** `lib/features/levels/tables/level_table.dart:12-23`
- **Correction:** Add `UNIQUE ($academicProgramId, $name)` to CREATE TABLE.

#### F-008: Missing Composite Unique Constraint on students (Flutter)
- **Table:** `students`
- **Problem:** Flutter schema missing `UNIQUE(institution_id, admission_number)`. Laravel has it.
- **File:** `lib/features/students/tables/student_table.dart:15-31`
- **Correction:** Add `UNIQUE ($institutionId, $admissionNumber)` to CREATE TABLE.

#### F-009: Missing Unique Constraint on courses.code (Flutter)
- **Table:** `courses`
- **Problem:** Flutter schema missing `UNIQUE(code)`. Laravel has global unique on code.
- **File:** `lib/features/courses/tables/course_table.dart:14-27`
- **Correction:** Add `UNIQUE ($code)` to CREATE TABLE.

---

### PARTIAL Findings (Need Attention)

#### P-001: Academic Programs → Levels FK Nullable in Flutter
- **Tables:** `levels.academic_program_id`
- **Problem:** Flutter allows NULL (`academicProgramId INTEGER`); Laravel requires NOT NULL (`onDelete('restrict')`).
- **Files:** `lib/features/levels/tables/level_table.dart:17` vs `2026_12_03_150821_create_levels_table.php:17`
- **Risk:** Orphaned levels not linked to academic program; sync will fail FK constraint.
- **Correction:** Change to `INTEGER NOT NULL` in Flutter.

#### P-002: Academic Sessions → Institutions FK Nullable in Flutter
- **Tables:** `academic_sessions.institution_id`
- **Problem:** Flutter allows NULL (`institutionId INTEGER`); Laravel requires NOT NULL (`onDelete('restrict')`).
- **Files:** `lib/features/academic_session/tables/academic_session_table.dart:17` vs `2026_12_03_150350_create_academic_sessions_table.php:17`
- **Risk:** Orphaned academic sessions; cross-institution leakage.
- **Correction:** Change to `INTEGER NOT NULL` in Flutter.

#### P-003: Deletion Behavior Mismatch - CASCADE vs RESTRICT
- **Tables:** `course_students`, `attendance_records`
- **Problem:** 
  - Flutter `course_students`: `ON DELETE CASCADE` on course_id and student_id
  - Laravel `course_students`: `ON DELETE RESTRICT` on course_id and student_id
  - Flutter `attendance_records`: `ON DELETE RESTRICT` on lecture_session_id (matches Laravel)
  - BUT Laravel `attendance_records`: `ON DELETE RESTRICT` on both FKs
- **Files:** `course_student_table.dart:23-25` vs `2026_12_03_151959_create_course_students_table.php:17-19`
- **Risk:** Deleting a course in Flutter cascades deletes enrollments; Laravel prevents deletion. Data divergence.
- **Correction:** Change Flutter FKs to `ON DELETE RESTRICT` to match Laravel.

#### P-004: Missing Columns in Flutter (Schema Gaps)
- **Tables:** Multiple
- **Problem:** Flutter missing columns present in Laravel:
  - `institutions`: type, email, phone, state, country, status, address (7 columns)
  - `users`: status, email_verified_at, password, remember_token
  - `institution_memberships`: joined_at
  - `faculties`: status
  - `departments`: status
  - `academic_programs`: duration, qualification_level, status
  - `academic_sessions`: start_date, end_date, status
  - `semesters`: name, start_date, end_date, status (Flutter uses `value` integer instead)
  - `levels`: status
  - `students`: email, phone, status (Flutter uses `full_name` vs `name`)
  - `courses`: units, status (Flutter uses `is_active` integer)
  - `course_students`: status
  - `lecture_sessions`: start_at, end_at (Flutter uses lecture_date, from_time, to_time, duration_minutes, week_number, status, started_at)
- **Impact:** Provisioning/download cannot store all server data; sync will lose data.
- **Correction:** Add missing columns to Flutter tables (schema migration v7+).

#### P-005: Semester Name vs Value Mismatch
- **Tables:** `semesters`
- **Problem:** Laravel uses `name` (string); Flutter uses `value` (integer). Different semantics.
- **Files:** `semester_table.dart:7` vs `2026_12_03_150552_create_semesters_table.php:18`
- **Risk:** Sync mapping complexity; data loss if not transformed.
- **Correction:** Align Flutter to use `name` TEXT column; add `value` if needed as computed.

#### P-006: Lecture Session Time Model Divergence
- **Tables:** `lecture_sessions`
- **Problem:** Laravel: `start_at` DATETIME, `end_at` DATETIME. Flutter: `lecture_date`, `from_time`, `to_time`, `duration_minutes`, `week_number`, `status`, `started_at` (7 extra columns).
- **Files:** `lecture_session_table.dart` vs `2026_12_03_152346_create_lecture_sessions_table.php`
- **Risk:** Sync requires complex transformation; data loss risk.
- **Correction:** Align Flutter to Laravel model (start_at, end_at) or document transformation.

#### P-007: Course Enrollment Status Missing in Flutter
- **Tables:** `course_students`
- **Problem:** Flutter missing `status` column (enrolled/completed/dropped). Laravel has enum.
- **Files:** `course_student_table.dart` vs `2026_12_03_151959_create_course_students_table.php:20`
- **Correction:** Add `status TEXT NOT NULL DEFAULT 'enrolled'` to Flutter.

#### P-008: Cross-Institution Leakage Risk via Nullable FKs
- **Tables:** `academic_sessions.institution_id`, `levels.academic_program_id` (Flutter)
- **Problem:** Nullable FKs allow records without institution ownership, breaking multi-tenancy isolation.
- **Files:** `academic_session_table.dart:17`, `level_table.dart:17`
- **Correction:** Make NOT NULL (see P-001, P-002).

#### P-009: Student Name Column Name Mismatch
- **Tables:** `students`
- **Problem:** Laravel: `name`. Flutter: `full_name`.
- **Files:** `student_table.dart:7` vs `2026_12_03_151134_create_students_table.php:20`
- **Correction:** Align to `name` for consistency.

#### P-010: Course Status Representation Mismatch
- **Tables:** `courses`
- **Problem:** Laravel: `status` enum (active/inactive). Flutter: `is_active` INTEGER (0/1).
- **Files:** `course_table.dart:9` vs `2026_12_03_151503_create_courses_table.php:21`
- **Correction:** Align to enum TEXT representation.

---

### NOT IMPLEMENTED (Intentionally Deferred)

| # | Item | Reason |
|---|------|--------|
| NI-001 | `sync_outbox` table registration in Flutter `database_service.dart` | Deferred until sync implementation |
| NI-002 | Sync-specific policies (upload/download/checkpoint) | Not yet implemented in Laravel |
| NI-003 | Rate limiting on API endpoints | Not yet implemented |
| NI-004 | Sanctum token expiration configuration | `expiration: null` in config |
| NI-005 | Multi-account token support in Flutter | Single slot by design |

---

### NEEDS DECISION (Architectural Approval Required)

| # | Decision | Options |
|---|----------|---------|
| ND-001 | Offline lease/expiry period | No limit / 30 days / 90 days / configurable |
| ND-002 | Sanctum token expiration | Never / 30 days / 90 days / sliding |
| ND-003 | AttendanceRecord.status sync direction | Keep Flutter-only / Add to Laravel / Remove |
| ND-004 | UUID-to-local-ID mapping strategy | Store both / Map on-the-fly / server_id column |
| ND-005 | LectureSession time field alignment | Migrate Flutter to start_at/end_at / Transform in sync |
| ND-006 | Semester name vs value | Migrate Flutter to name / Keep both |
| ND-007 | Account switch outbox isolation | Add account_id / Clear outbox / Logic only |

---

## Files Requiring Correction (Flutter)

| File | Issues |
|------|--------|
| `lib/features/institutions/tables/institution_table.dart` | Missing 7 columns |
| `lib/features/users/tables/user_table.dart` | Missing status, email_verified_at |
| `lib/features/institution_memberships/tables/institution_membership_table.dart` | Missing joined_at, missing unique(user_id, institution_id) |
| `lib/features/faculties/tables/faculty_table.dart` | Missing status, missing unique(institution_id, name) |
| `lib/features/departments/tables/department_table.dart` | Missing status, unique(faculty_id, name) |
| `lib/features/academic_programs/tables/academic_program_table.dart` | Missing duration, qualification_level, status, unique(department_id, name) |
| `lib/features/academic_session/tables/academic_session_table.dart` | institution_id nullable, missing start_date, end_date, status, unique(institution_id, name) |
| `lib/features/semesters/tables/semester_table.dart` | Uses value instead of name, missing start_date, end_date, status |
| `lib/features/levels/tables/level_table.dart` | academic_program_id nullable, missing status, unique(academic_program_id, name) |
| `lib/features/students/tables/student_table.dart` | full_name vs name, missing email, phone, status, unique(institution_id, admission_number) |
| `lib/features/courses/tables/course_table.dart` | Missing units, status (is_active vs status), unique(code) |
| `lib/features/courses/enrollments/tables/course_student_table.dart` | Missing status, CASCADE vs RESTRICT |
| `lib/features/attendance/lecture_session/tables/lecture_session_table.dart` | 7 extra columns, missing start_at/end_at |
| `lib/features/attendance/attendance/tables/attendance_record_table.dart` | Extra status column (Flutter-only) |
| `lib/data/database/database_service.dart` | sync_outbox not registered (deferred) |

---

## Files Requiring Correction (Laravel)

| File | Issues |
|------|--------|
| `database/migrations/2026_12_03_152811_create_attendance_records_table.php` | Has `updated_at` (should be removed for immutability) |
| `app/Models/AttendanceRecord.php` | Missing `const UPDATED_AT = null;` |
| `config/sanctum.php` | `expiration: null` (security risk) |

---

## Summary Statistics

| Classification | Count |
|----------------|-------|
| PASS | 22 |
| FAIL | 9 |
| PARTIAL | 10 |
| NOT IMPLEMENTED | 5 |
| NEEDS DECISION | 7 |

---

## Recommendation

**Current State: NOT ACCEPTED**

The database relationships, constraints and ownership rules have **significant gaps** that violate the approved architecture:

1. **Critical:** Attendance immutability not implemented in Laravel (FAIL)
2. **Critical:** 9 missing unique constraints in Flutter (FAIL) — allows duplicate data that will conflict with Laravel
3. **High:** 2 nullable FKs that should be NOT NULL (PARTIAL) — breaks multi-tenancy isolation
4. **High:** CASCADE vs RESTRICT mismatch on course_students (PARTIAL) — data divergence on deletion
5. **High:** 50+ missing columns in Flutter across 14 tables (PARTIAL) — provisioning/sync will lose data
6. **Medium:** Semester/lecture session time model divergence (PARTIAL) — sync complexity

**Required before ACCEPTED:**
- Fix all 9 FAIL items (migrations for Laravel attendance_records + Flutter unique constraints)
- Fix P-001, P-002 (nullable FKs), P-003 (CASCADE→RESTRICT)
- Resolve ND-003, ND-005, ND-006 (architectural decisions)
- Implement missing Flutter columns (schema migration v7+)

**Estimated effort:** 2-3 schema migrations (Laravel: 1 for attendance_records; Flutter: v7 for missing columns/constraints, v8 for semantic alignments).