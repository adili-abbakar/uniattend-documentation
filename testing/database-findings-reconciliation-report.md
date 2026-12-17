# Database Findings Reconciliation Report — Flutter vs Laravel

**Audit Date:** 2026-12-17  
**Scope:** Reconciliation of database findings across all prior audits  
**Deliverable:** `uniattend-documentation/testing/database-findings-reconciliation-report.md`  
**Constraint:** Audit only — no source code, migration, schema, or documentation modifications  
**Approved architecture preserved:** UUID as cross-system identity; no `scanned_at`/`updated_at` introduced into `attendance_records`

---

## Executive Summary

This report reconciles findings from four prior database audits:

1. `identifier-and-data-type-consistency-audit.md` (32 missing Flutter columns)
2. `database-acceptance-correction-plan.md` (verified correction plan)
3. `relationship-constraint-ownership-review-report.md` (detailed review, 34 missing columns claimed)
4. `relationship-constraint-ownership-acceptance-checklist.md` (9 FAIL, 10 PARTIAL)

**Reconciled conclusion:** The underlying factual findings are consistent across all audits. The reported differences in column counts (32 vs 34) are classification differences, not factual discrepancies. Two documentation errors were confirmed, including a false claim that Flutter `attendance_records` has `scanned_at`. All 8 missing Flutter unique constraints were verified against actual table definitions. Three nullability mismatches were confirmed. No new findings were discovered beyond those already documented.

**Overall database acceptance: NOT ACCEPTED** (same as all prior audits)

---

## 1. Combined Findings Table

| ID | Table | Column/Constraint | Flutter Actual | Laravel Actual | Documented? | Status | Source Audit(s) | Severity |
|----|-------|-------------------|----------------|----------------|-------------|--------|-----------------|----------|
| C-001 | institutions | type | MISSING | enum NOT NULL | Yes | Missing column | All 4 | HIGH |
| C-002 | institutions | email | MISSING | string UK nullable | Yes | Missing column | All 4 | HIGH |
| C-003 | institutions | phone | MISSING | string UK nullable | Yes | Missing column | All 4 | HIGH |
| C-004 | institutions | state | MISSING | string nullable | Yes | Missing column | All 4 | HIGH |
| C-005 | institutions | country | MISSING | string nullable | Yes | Missing column | All 4 | HIGH |
| C-006 | institutions | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-007 | institutions | address | MISSING | text nullable | Yes | Missing column | All 4 | HIGH |
| C-008 | users | email_verified_at | MISSING | timestamp nullable | Yes | Missing column (intentional platform-specific) | All 4 | LOW |
| C-009 | users | password | MISSING | string NOT NULL | Yes | Missing column (intentional — secure storage) | All 4 | LOW |
| C-010 | users | remember_token | MISSING | string nullable | Yes | Missing column (intentional — server-only) | All 4 | LOW |
| C-011 | users | status | MISSING | enum NOT NULL | Yes | Missing column | All 4 | HIGH |
| C-012 | institution_memberships | joined_at | MISSING | timestamp NOT NULL useCurrent | Yes | Missing column | All 4 | HIGH |
| C-013 | faculties | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-014 | departments | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-015 | academic_programs | duration | MISSING | integer NOT NULL default 4 | Yes | Missing column | All 4 | HIGH |
| C-016 | academic_programs | qualification_level | MISSING | enum NOT NULL default 'undergraduate' | Yes | Missing column | All 4 | HIGH |
| C-017 | academic_programs | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-018 | academic_sessions | start_date | MISSING | date nullable | Yes | Missing column | All 4 | HIGH |
| C-019 | academic_sessions | end_date | MISSING | date nullable | Yes | Missing column | All 4 | HIGH |
| C-020 | academic_sessions | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-021 | semesters | name | MISSING (uses `value`) | string NOT NULL | Yes | Semantic mismatch | All 4 | HIGH |
| C-022 | semesters | start_date | MISSING | date nullable | Yes | Missing column | All 4 | HIGH |
| C-023 | semesters | end_date | MISSING | date nullable | Yes | Missing column | All 4 | HIGH |
| C-024 | semesters | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-025 | levels | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-026 | students | email | MISSING | string nullable | Yes | Missing column | All 4 | HIGH |
| C-027 | students | phone | MISSING | string nullable | Yes | Missing column | All 4 | HIGH |
| C-028 | students | status | MISSING | enum NOT NULL default 'active' | Yes | Missing column | All 4 | HIGH |
| C-029 | courses | units | MISSING | integer NOT NULL default 3 | Yes | Missing column | All 4 | HIGH |
| C-030 | course_students | status | MISSING | enum NOT NULL default 'enrolled' | Yes | Missing column | All 4 | HIGH |
| C-031 | lecture_sessions | start_at | MISSING | dateTime nullable | Yes | Missing column | All 4 | HIGH |
| C-032 | lecture_sessions | end_at | MISSING | dateTime nullable | Yes | Missing column | All 4 | HIGH |
| N-001 | academic_sessions | institution_id | NULLABLE | NOT NULL | Yes | Nullability mismatch | All 4 | CRITICAL |
| N-002 | levels | academic_program_id | NULLABLE | NOT NULL | Yes | Nullability mismatch | All 4 | CRITICAL |
| N-003 | students | admission_number | NOT NULL | NULLABLE | Yes | Nullability mismatch | All 4 | MEDIUM |
| U-001 | institution_memberships | UNIQUE(user_id, institution_id) | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| U-002 | faculties | UNIQUE(institution_id, name) | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| U-003 | departments | UNIQUE(faculty_id, name) | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| U-004 | academic_programs | UNIQUE(department_id, name) | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| U-005 | academic_sessions | UNIQUE(institution_id, name) | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| U-006 | levels | UNIQUE(academic_program_id, name) | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| U-007 | students | UNIQUE(institution_id, admission_number) | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| U-008 | courses | UNIQUE(code) global | MISSING | Present | Yes | Missing constraint | All 4 | CRITICAL |
| S-001 | students | name | full_name | name | Yes | Field name mismatch | All 4 | MEDIUM |
| S-002 | semesters | value | INTEGER | name STRING | Yes | Semantic mismatch | All 4 | HIGH |
| S-003 | courses | is_active | INTEGER 0/1 | status enum | Yes | Representation mismatch | All 4 | MEDIUM |
| S-004 | lecture_sessions | Time model | lecture_date+from_time+to_time+duration_minutes+week_number+status+started_at (7 cols) | start_at+end_at (2 cols) | Yes | Time model divergence | All 4 | HIGH |
| S-005 | attendance_records | status | TEXT NOT NULL | MISSING | Yes | Flutter extra column | All 4 | MEDIUM |
| A-001 | attendance_records | updated_at | REMOVED v6 | EXISTS (timestamps()) | Yes | Contradictory — Laravel model missing `UPDATED_AT = null` | Correction plan, review report, checklist | CRITICAL |
| D-001 | attendance_records | scanned_at | NOT PRESENT | NOT PRESENT | Claimed in flutter-laravel-schema-comparison.md:480 and schema-reconciliation-proposal.md:395 | **Documentation ERROR** — Flutter does NOT have scanned_at | Identifier audit, verified vs actual schema | HIGH |
| D-002 | attendance_records | updated_at | REMOVED v6 | EXISTS | Claimed as "required shared" for Flutter in schema-reconciliation-proposal.md:397 | **Documentation ERROR** — Flutter removed updated_at in v6 | Identifier audit, verified vs actual schema | MEDIUM |
| R-001 | course_students | ON DELETE behavior | RESTRICT (verified actual) | RESTRICT | Claimed as CASCADE in review report | **Contradictory — false positive** | Review report vs actual schema | MEDIUM |
| R-002 | semesters | composite unique | No composite unique in either | No composite unique in Laravel | Claimed as 9th missing constraint | **Contradictory — false positive** | Correction plan vs actual schema | LOW |

---

## 2. Column Count Reconciliation (32 vs 34)

### 2.1 The Discrepancy

| Source | Missing Column Count | Notes |
|--------|---------------------|-------|
| `identifier-and-data-type-consistency-audit.md` | 32 | Counts `courses.status` as representation mismatch (is_active exists), counts `students.name`/`full_name` as field name mismatch |
| `relationship-constraint-ownership-review-report.md` | 34 | Counts `courses.status` as missing (2 columns: units + status), counts `students` name/full_name as separate issue |
| `database-acceptance-correction-plan.md` | 24 "required shared" + 5 semantic mismatches | Classifies differently but same underlying data |

### 2.2 Reconciliation

The difference of 2 columns is purely a classification choice:

- **courses.status**: Laravel has `status` enum; Flutter has `is_active` INTEGER. The identifier audit treats `is_active` as an existing column with a representation mismatch (count = 1 missing: units). The old review report treats `is_active` as not equivalent to `status` and counts both `units` and `status` as missing (count = 2). **Both are defensible; the underlying fact is identical.** The correction plan classifies it as a "semantic mismatch" requiring a decision.

- **students.name/full_name**: Laravel has `name`; Flutter has `full_name`. The identifier audit treats this as a field name mismatch (not a missing column). The old review report lists it separately under semantic mismatches. **Same underlying fact.**

**Conclusion:** 32 and 34 are the same fact classified differently. The true count of columns present in Laravel but absent (by name) in Flutter is **32**. Adding `courses.status` as a separately-named missing column brings it to **33**. The "34" figure double-counts `students.name`/`full_name` as both a missing column and a field name mismatch.

### 2.3 Final Count

| Metric | Count |
|--------|-------|
| Columns present in Laravel, absent by name in Flutter | 32 |
| Columns with different names but same semantics | 2 (students name/full_name, courses is_active/status) |
| Columns with same name but different representation | 2 (semesters value/name, lecture_sessions time model) |
| **Total schema differences requiring action** | **36** |

---

## 3. Duplicate, Newly Discovered, and Contradictory Findings

### 3.1 Duplicate Findings (same fact, multiple documents)

| Finding | Documents Reporting | Resolution |
|---------|-------------------|------------|
| 8 missing Flutter unique constraints | All 4 documents | Confirmed consistent — all 8 verified against actual Flutter table definitions |
| `academic_sessions.institution_id` NULLABLE in Flutter | All 4 documents | Confirmed — `academic_session_table.dart:17` shows `$institutionId INTEGER` (nullable) |
| `levels.academic_program_id` NULLABLE in Flutter | All 4 documents | Confirmed — `level_table.dart:17` shows `$academicProgramId INTEGER` (nullable) |
| `students.admission_number` NOT NULL in Flutter vs NULLABLE Laravel | All 4 documents | Confirmed — `student_table.dart:23` shows NOT NULL; Laravel migration allows nullable |
| Attendance immutability: Laravel has `updated_at` | Correction plan, review report, checklist | Confirmed — Laravel migration uses `$table->timestamps()` (line 19 area creates both created_at and updated_at); model missing `const UPDATED_AT = null;` |
| 32/34 missing columns | Identifier audit vs review report | Reconciled — classification difference, same underlying data |

### 3.2 Newly Discovered Findings

**None.** All findings in the identifier audit were already present in at least one prior document. The identifier audit added:
- Precise column-by-column tables for all 14 tables (previously summarized)
- Explicit count of 19 FK relationships verified (plus 2 attendance_records = 19 total)
- Confirmation that all architectural rules pass (14/14)

### 3.3 Contradictory Findings

| Finding | Contradiction | Resolution |
|---------|---------------|------------|
| `course_students` ON DELETE behavior | Review report claims Flutter uses CASCADE; actual Flutter `course_student_table.dart:23-25` shows RESTRICT; Laravel migration shows RESTRICT | **False positive** — both use RESTRICT. No mismatch exists. |
| `semesters` 9th unique constraint | Correction plan lists `semesters` as 9th missing constraint; actual Laravel migration has NO composite unique on semesters (only `uuid`) | **False positive** — 8 actual missing constraints, not 9 |
| Flutter `attendance_records` has `scanned_at` | `flutter-laravel-schema-comparison.md:480` and `schema-reconciliation-proposal.md:395` claim Flutter has `scanned_at`; actual `attendance_record_table.dart` has NO `scanned_at` column | **Documentation error** — Flutter columns: id, uuid, course_student_id, lecture_session_id, status, created_at, deleted_at. No scanned_at. |
| Flutter `attendance_records` has `updated_at` | `schema-reconciliation-proposal.md:397` lists `updated_at` as "required shared" for Flutter; actual Flutter removed `updated_at` in v6 migration | **Documentation error** — Flutter does NOT have `updated_at`; it was removed in database_service.dart v6 migration |

---

## 4. Nullability Mismatch Reconciliation

### 4.1 Confirmed Mismatches (3)

| # | Table | Column | Laravel | Flutter | Impact | Required Action |
|---|-------|--------|---------|---------|--------|-----------------|
| N-001 | academic_sessions | institution_id | NOT NULL | NULLABLE | Orphan sessions possible; breaks multi-tenancy ownership chain | Make NOT NULL in Flutter |
| N-002 | levels | academic_program_id | NOT NULL | NULLABLE | Orphan levels possible; breaks program→institution ownership chain | Make NOT NULL in Flutter |
| N-003 | students | admission_number | NULLABLE | NOT NULL | Flutter rejects students without admission number; Laravel allows | Make NULLABLE in Flutter |

### 4.2 Verification Against Actual Source

- **N-001:** `academic_session_table.dart:17` — `$institutionId INTEGER` (no NOT NULL constraint) vs Laravel migration `2026_12_03_150350:17` — `$table->foreignId('institution_id')->constrained('institutions')->onDelete('restrict');` (NOT NULL by default). **CONFIRMED.**
- **N-002:** `level_table.dart:17` — `$academicProgramId INTEGER` (no NOT NULL) vs Laravel migration `2026_12_03_150821:17` — `$table->foreignId('academic_program_id')->constrained('academic_programs')->onDelete('restrict');` (NOT NULL). **CONFIRMED.**
- **N-003:** `student_table.dart:23` — `$admissionNumber TEXT NOT NULL` vs Laravel migration `2026_12_03_151134:21` — `$table->string('admission_number')->nullable();` **CONFIRMED.**

### 4.3 Severity

- N-001, N-002: **CRITICAL** — break ownership chain, allow cross-institution data leakage
- N-003: **MEDIUM** — data validation mismatch, not a sync blocker

---

## 5. Unique Constraint Verification (All 8 Confirmed Missing)

Each constraint verified against actual Flutter `*_table.dart` CREATE TABLE statements:

| # | Table | Flutter Table File | Laravel Migration File | Constraint | Flutter Status | Verified |
|---|-------|-------------------|----------------------|------------|---------------|----------|
| U-001 | institution_memberships | `institution_membership_table.dart:14-28` | `2026_12_02_175033:24` | `UNIQUE(user_id, institution_id)` | MISSING | ✅ |
| U-002 | faculties | `faculty_table.dart:12-23` | `2026_12_03_144656:22` | `UNIQUE(institution_id, name)` | MISSING | ✅ |
| U-003 | departments | `department_table.dart:12-23` | `2026_12_03_145138:22` | `UNIQUE(faculty_id, name)` | MISSING | ✅ |
| U-004 | academic_programs | `academic_program_table.dart:12-23` | `2026_12_03_145456:25` | `UNIQUE(department_id, name)` | MISSING | ✅ |
| U-005 | academic_sessions | `academic_session_table.dart:12-23` | `2026_12_03_150350:25` | `UNIQUE(institution_id, name)` | MISSING | ✅ |
| U-006 | levels | `level_table.dart:12-23` | `2026_12_03_150821:22` | `UNIQUE(academic_program_id, name)` | MISSING | ✅ |
| U-007 | students | `student_table.dart:15-31` | `2026_12_03_151134:28` | `UNIQUE(institution_id, admission_number)` | MISSING | ✅ |
| U-008 | courses | `course_table.dart:14-27` | `2026_12_03_151503:19` | `UNIQUE(code)` global | MISSING | ✅ |

**Additional constraints present in both (no action needed):**
- `course_students`: `UNIQUE(course_id, student_id, semester_id)` — present in both
- `lecture_sessions`: `UNIQUE(course_id, semester_id, session_number)` — present in both
- `attendance_records`: `UNIQUE(course_student_id, lecture_session_id)` — present in both

**Not a constraint (false positive):** `semesters` — Laravel has NO composite unique; only `uuid` unique. The claimed 9th constraint does not exist.

---

## 6. lecture_sessions Time Model Investigation

### 6.1 Current State (Verified Against Actual Source)

**Laravel** (`2026_12_03_152346_create_lecture_sessions_table.php`):
- `start_at` — dateTime, nullable
- `end_at` — dateTime, nullable
- `session_number` — integer, NOT NULL
- FKs: course_id, semester_id, institution_membership_id (all RESTRICT)

**Flutter** (`lecture_session_table.dart`):
- `lecture_date` — TEXT, NOT NULL
- `from_time` — TEXT, NOT NULL
- `to_time` — TEXT, NOT NULL
- `duration_minutes` — INTEGER, NOT NULL
- `week_number` — INTEGER, NOT NULL
- `status` — TEXT, NOT NULL
- `started_at` — TEXT, NULLABLE
- `session_number` — INTEGER, NOT NULL
- FKs: course_id, semester_id, institution_membership_id (all RESTRICT)
- **Missing:** `start_at`, `end_at`

### 6.2 Analysis

| Aspect | Laravel | Flutter | Assessment |
|--------|---------|---------|------------|
| Primary time representation | start_at/end_at DATETIME | Decomposed TEXT/INTEGER columns | Divergent |
| Semester FK | semester_id | semester_id | Match |
| Course FK | course_id | course_id | Match |
| Membership FK | institution_membership_id | institution_membership_id | Match |
| Session number | integer NOT NULL | INTEGER NOT NULL | Match |
| Additional Flutter fields | — | week_number, status, started_at | Flutter-local (no Laravel equivalent) |
| Missing Flutter fields | start_at, end_at | — | Required for sync compatibility |

### 6.3 Architectural Impact

- **Not an approved architecture violation** — both platforms track lecture sessions; just different physical representations
- **Sync risk:** Flutter cannot faithfully reproduce Laravel's `start_at`/`end_at` without transformation logic
- **No data loss if Flutter adds `start_at`/`end_at`** — derivable from existing `lecture_date`+`from_time`/`to_time`
- **No changes to Flutter's existing 7 columns required** — they can remain as local-only display columns

### 6.4 Decision Required (Do Not Resolve Silently)

Whether Flutter should:
- **Option A:** Add `start_at`/`end_at` (TEXT NULL) to Flutter, keep existing 7 columns as local-only derivable
- **Option B:** Replace Flutter's time model entirely with `start_at`/`end_at`

Both are valid; requires architectural approval. **Do not implement during audit.**

---

## 7. Documentation Error Verification

### 7.1 Error 1: False `scanned_at` Claim on Flutter `attendance_records`

**Source:** `uniattend-documentation/database/flutter-laravel-schema-comparison.md`, line 480  
**Claim:** `| attendance_records | status, scanned_at |` (Flutter extra columns)  
**Actual:** `attendance_record_table.dart` defines: id, uuid, course_student_id, lecture_session_id, status, created_at, deleted_at. **No `scanned_at` column exists.**  
**Secondary source:** `uniattend-documentation/database/schema-reconciliation-proposal.md`, line 395 — lists `scanned_at` as Flutter column `TEXT NOT NULL`; line 409 recommends adding `scanned_at` to Laravel based on Flutter having it  
**Impact:** The reconciliation proposal's recommendation to add `scanned_at` to Laravel is based on incorrect information  
**Severity:** HIGH — leads to incorrect schema change proposal  
**Correction needed:** Remove `scanned_at` from Flutter extra columns list in `flutter-laravel-schema-comparison.md`; correct `schema-reconciliation-proposal.md` analysis

### 7.2 Error 2: False `updated_at` Claim for Flutter `attendance_records`

**Source:** `uniattend-documentation/database/schema-reconciliation-proposal.md`, line 397  
**Claim:** Lists `updated_at` as "Required shared" for Flutter with type TEXT  
**Actual:** Flutter removed `updated_at` in v6 migration (`database_service.dart:175-181` explicitly drops and recreates without `updated_at`)  
**Impact:** Incorrectly suggests Flutter needs `updated_at` added  
**Severity:** MEDIUM  
**Correction needed:** Remove `updated_at` from Flutter required columns in `schema-reconciliation-proposal.md`

### 7.3 Documentation Consistency Check

| Document | attendance_records Flutter columns | attendance_records Laravel columns | Accurate? |
|----------|-----------------------------------|-----------------------------------|-----------|
| `flutter-laravel-schema-comparison.md` | id, uuid, course_student_id, lecture_session_id, status, created_at, deleted_at, **scanned_at (FALSE)** | id, uuid, course_student_id, lecture_session_id, created_at, updated_at, deleted_at | **NO** — falsely claims scanned_at |
| `schema-reconciliation-proposal.md` | id, uuid, course_student_id, lecture_session_id, status, **scanned_at (FALSE)**, created_at, **updated_at (FALSE as required)** | id, uuid, course_student_id, lecture_session_id, created_at, updated_at, deleted_at | **NO** — falsely claims scanned_at and updated_at |
| `identifier-and-data-type-consistency-audit.md` | id, uuid, course_student_id, lecture_session_id, status, created_at, deleted_at | id, uuid, course_student_id, lecture_session_id, created_at, deleted_at | **YES** — accurate |

---

## 8. Outstanding Architectural Decisions

The following decisions require human approval and must NOT be silently resolved:

| # | Decision | Options | Recommendation | Blocking? |
|---|----------|---------|----------------|-----------|
| ND-001 | `attendance_records.status` in Flutter | A) Add to Laravel + sync<br>B) Remove from Flutter<br>C) Keep Flutter-only, no sync | A — participation monitoring is valid use case | **Yes** — affects both platforms |
| ND-002 | Semester model: `name` vs `value` | A) Add `name` TEXT to Flutter, keep `value`<br>B) Migrate Flutter to `name` only | A — backward compatible | No |
| ND-003 | Lecture session time: `start_at`/`end_at` vs split fields | A) Add `start_at`/`end_at`, keep split fields<br>B) Replace Flutter model entirely | A — preserves Flutter UI richness | No |
| ND-004 | Course status: `is_active` vs `status` | A) Replace `is_active` with `status` enum<br>B) Keep both | A — aligns with Laravel | No |
| ND-005 | Student name: `full_name` vs `name` | A) Rename `full_name` → `name`<br>B) Keep both with mapping | A — simple rename | No |
| ND-006 | Offline lease/expiry period | No limit / 30 days / 90 days / configurable | 30 days | **Yes** — security policy |
| ND-007 | Sanctum token expiration | Never / 30 days / 90 days / sliding | 30 days sliding | **Yes** — security policy |
| ND-008 | UUID-to-local-ID mapping | Store both / Map on-the-fly / server_id column | Store `uuid` + local `id` | **Yes** — sync design |

---

## 9. Recommended Implementation Order

### Phase 1: Unblock Database Acceptance (P0 — Critical)

| # | Correction | Platform | Files | Risk |
|---|------------|----------|-------|------|
| 1 | Fix attendance immutability — add `const UPDATED_AT = null;` to model | Laravel | `app/Models/AttendanceRecord.php` | None — model-only |
| 2 | Add 8 missing UNIQUE constraints to Flutter tables | Flutter | 8 table definition files | Low — new tables, no data |
| 3 | Make `academic_sessions.institution_id` NOT NULL | Flutter | `academic_session_table.dart:17` | Low — new table |
| 4 | Make `levels.academic_program_id` NOT NULL | Flutter | `level_table.dart:17` | Low — new table |
| 5 | Add 32 missing shared columns to Flutter | Flutter | 13 table definition files | Low — additive columns |

### Phase 2: Schema Alignment (P1 — Before Sync)

| # | Correction | Platform | Files | Risk |
|---|------------|----------|-------|------|
| 6 | Add `start_at`/`end_at` to `lecture_sessions` (keep split fields) | Flutter | `lecture_session_table.dart` | Low — additive |
| 7 | Add `name` to `semesters` (keep `value`) | Flutter | `semester_table.dart` | Low — additive |
| 8 | Rename `students.full_name` → `name` | Flutter | `student_table.dart` + migration | Medium — data rename |
| 9 | Replace `courses.is_active` with `status` enum | Flutter | `course_table.dart` + migration | Medium — data transform |
| 10 | Fix `students.admission_number` NULLABLE | Flutter | `student_table.dart:23` | Low |

### Phase 3: Documentation Corrections (P1 — Immediate)

| # | Correction | Document | Lines |
|---|------------|----------|-------|
| 11 | Remove false `scanned_at` claim from Flutter extra columns | `flutter-laravel-schema-comparison.md` | ~480 |
| 12 | Remove false `scanned_at` and `updated_at` claims from Flutter columns | `schema-reconciliation-proposal.md` | ~395-397 |
| 13 | Correct `scanned_at` recommendation (based on false premise) | `schema-reconciliation-proposal.md` | ~409-413 |

### Phase 4: Security & Config (P1)

| # | Correction | Platform | Files |
|---|------------|----------|-------|
| 14 | Set `sanctum.expiration` (e.g., 30 days) | Laravel | `config/sanctum.php` |
| 15 | Register `sync_outbox` in Flutter `database_service.dart` | Flutter | `database_service.dart` |

### Phase 5: Architectural Decisions (Parallel)

| # | Decision | Status |
|---|----------|--------|
| ND-001 | `attendance_records.status` fate | Pending approval |
| ND-006 | Offline lease / token expiration | Pending approval |
| ND-008 | UUID mapping strategy | Pending approval |

---

## 10. Final List of Corrections Needed Before Database Acceptance

### Corrections That Can Be Made Without Architectural Decisions

| # | Correction | Platform | Priority |
|---|------------|----------|----------|
| 1 | Add `const UPDATED_AT = null;` to `AttendanceRecord` model | Laravel | P0 |
| 2 | Add 8 missing UNIQUE constraints (institution_memberships, faculties, departments, academic_programs, academic_sessions, levels, students, courses) | Flutter | P0 |
| 3 | Make `academic_sessions.institution_id` NOT NULL | Flutter | P0 |
| 4 | Make `levels.academic_program_id` NOT NULL | Flutter | P0 |
| 5 | Add 32 missing shared columns to Flutter tables | Flutter | P0 |
| 6 | Fix false `scanned_at` documentation claim | Documentation | P1 |
| 7 | Fix false `updated_at` documentation claim for Flutter | Documentation | P1 |
| 8 | Add `start_at`/`end_at` to `lecture_sessions` (keep split fields) | Flutter | P1 |
| 9 | Add `name` to `semesters` (keep `value`) | Flutter | P1 |
| 10 | Rename `students.full_name` → `name` | Flutter | P1 |
| 11 | Replace `courses.is_active` with `status` enum | Flutter | P1 |
| 12 | Fix `students.admission_number` to NULLABLE | Flutter | P1 |
| 13 | Set `sanctum.expiration` | Laravel | P1 |
| 14 | Register `sync_outbox` in Flutter `database_service.dart` | Flutter | P1 |

### Corrections Requiring Architectural Decisions First

| # | Correction | Platform | Decision Needed |
|---|------------|----------|-----------------|
| 15 | Add `status` to `attendance_records` (Laravel) and/or sync Flutter's `status` | Both | ND-001 |
| 16 | Set offline lease / token expiration policy | Laravel | ND-006, ND-007 |

### Documentation-Only Corrections (No Code Change)

| # | Correction | Document |
|---|------------|----------|
| 17 | Remove `scanned_at` from Flutter extra columns list | `flutter-laravel-schema-comparison.md` |
| 18 | Remove `scanned_at` and `updated_at` from Flutter columns | `schema-reconciliation-proposal.md` |
| 19 | Correct `scanned_at` recommendation to Laravel | `schema-reconciliation-proposal.md` |

### Acceptance Criteria After All Corrections

| Checklist Item | Target |
|----------------|--------|
| Attendance immutability (Laravel model + migration) | PASS |
| All 8 UNIQUE constraints (Flutter) | PASS |
| Ownership FKs NOT NULL (academic_sessions, levels) | PASS |
| Required shared columns present (Flutter) | PASS |
| Nullability aligned (admission_number) | PASS |
| Semantic mismatches resolved per decisions | PASS |
| Documentation errors fixed | PASS |
| Security config (token expiry) | PASS |
| Sync_outbox registered | PASS (when sync starts) |

**Expected Result After All Corrections + Decisions: ACCEPTED**

---

## Summary Statistics

| Classification | Count |
|----------------|-------|
| Missing Flutter columns (by name) | 32 |
| Missing Flutter unique constraints | 8 |
| Nullability mismatches | 3 |
| Documentation errors confirmed | 2 |
| Contradictory/false-positive findings resolved | 2 |
| Architectural decisions pending | 8 |
| Relationship mismatches | 0 |
| Identifier mismatches | 0 |

**Overall Database Acceptance: NOT ACCEPTED** — same conclusion as all prior audits. The schema is structurally sound (all 14 tables, all 19 FKs, UUID strategy consistent), but 32 missing columns, 8 missing constraints, 3 nullability mismatches, and 2 documentation errors prevent acceptance.