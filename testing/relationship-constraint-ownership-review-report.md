# Relationship, Constraint and Ownership Rules — Detailed Review Report

**Project:** UniAttend  
**Date:** 2026-12-15  
**Scope:** Comprehensive inspection of 14 shared domain tables + platform-specific tables across Flutter SQLite and Laravel MySQL

---

## 1. Executive Summary

This report documents the findings from a systematic inspection of all database relationships, constraints, and ownership rules against the approved UniAttend architecture. The inspection covered:

- **Laravel:** 16 migration files (14 domain + 2 device tables)
- **Flutter:** 15 table definition files (14 domain + auth_tokens + sync_outbox)

**Overall Assessment:** The database implementations have **significant deviations** from the approved architecture. While the core relationship structure is correct, critical constraints are missing in Flutter, attendance immutability is not implemented in Laravel, and several semantic mismatches exist that will cause data loss or sync failures.

---

## 2. Relationship Verification Details

### 2.1 Core Academic Hierarchy (Institution → Faculty → Department → Program → Level → Course)

| Relationship | Laravel FK | Flutter FK | Status | Notes |
|--------------|------------|------------|--------|-------|
| Institution → Faculty | `institution_id` NOT NULL, RESTRICT | `institution_id` NOT NULL, RESTRICT | ✅ PASS | |
| Faculty → Department | `faculty_id` NOT NULL, RESTRICT | `faculty_id` NOT NULL, RESTRICT | ✅ PASS | |
| Department → Academic Program | `department_id` NOT NULL, RESTRICT | `department_id` NOT NULL, RESTRICT | ✅ PASS | |
| Academic Program → Level | `academic_program_id` NOT NULL, RESTRICT | `academic_program_id` **NULLABLE**, RESTRICT | ⚠️ PARTIAL | Flutter allows NULL - breaks chain |
| Level → Course | `level_id` NOT NULL, RESTRICT | `level_id` NOT NULL, RESTRICT | ✅ PASS | |

**Finding:** The `levels.academic_program_id` nullable in Flutter (P-001) breaks the ownership chain. A level without an academic program cannot be traced to an institution.

### 2.2 Academic Sessions and Semesters

| Relationship | Laravel FK | Flutter FK | Status | Notes |
|--------------|------------|------------|--------|-------|
| Institution → Academic Session | `institution_id` NOT NULL, RESTRICT | `institution_id` **NULLABLE**, RESTRICT | ⚠️ PARTIAL | Flutter allows NULL |
| Academic Session → Semester | `academic_session_id` NOT NULL, RESTRICT | `academic_session_id` NOT NULL, RESTRICT | ✅ PASS | |

**Finding:** `academic_sessions.institution_id` nullable in Flutter (P-002) allows sessions without institution ownership.

### 2.3 Student Relationships

| Relationship | Laravel FK | Flutter FK | Status | Notes |
|--------------|------------|------------|--------|-------|
| Student → Institution | `institution_id` NOT NULL, RESTRICT | `institution_id` NOT NULL, RESTRICT | ✅ PASS | |
| Student → Academic Program | `academic_program_id` NOT NULL, RESTRICT | `academic_program_id` NOT NULL, RESTRICT | ✅ PASS | |
| Student → Admission Session | `admission_session_id` NULLABLE, SET NULL | `admission_session_id` NULLABLE, SET NULL | ✅ PASS | Approved: SET NULL on delete |

**Note:** Student current level is calculated (not stored) - approved design verified in both.

### 2.4 Course Enrollment (Course Students)

| Relationship | Laravel FK | Flutter FK | Status | Notes |
|--------------|------------|------------|--------|-------|
| Course Student → Course | `course_id` NOT NULL, RESTRICT | `course_id` NOT NULL, **CASCADE** | ⚠️ PARTIAL | Flutter CASCADE vs Laravel RESTRICT |
| Course Student → Student | `student_id` NOT NULL, RESTRICT | `student_id` NOT NULL, **CASCADE** | ⚠️ PARTIAL | Flutter CASCADE vs Laravel RESTRICT |
| Course Student → Semester | `semester_id` NOT NULL, RESTRICT | `semester_id` NOT NULL, RESTRICT | ✅ PASS | |

**Finding:** Flutter uses CASCADE on both FKs (P-003). Deleting a course in Flutter silently removes enrollments; Laravel prevents deletion. This will cause data divergence.

### 2.5 Lecture Sessions

| Relationship | Laravel FK | Flutter FK | Status | Notes |
|--------------|------------|------------|--------|-------|
| Lecture Session → Course | `course_id` NOT NULL, RESTRICT | `course_id` NOT NULL, RESTRICT | ✅ PASS | |
| Lecture Session → Semester | `semester_id` NOT NULL, RESTRICT | `semester_id` NOT NULL, RESTRICT | ✅ PASS | |
| Lecture Session → Institution Membership | `institution_membership_id` NOT NULL, RESTRICT | `institution_membership_id` NOT NULL, RESTRICT | ✅ PASS | |

**Approved Design Verified:** Lecture sessions linked to semester AND institution membership (lecturer assignment).

### 2.6 Attendance Records

| Relationship | Laravel FK | Flutter FK | Status | Notes |
|--------------|------------|------------|--------|-------|
| Attendance → Course Student | `course_student_id` NOT NULL, RESTRICT | `course_student_id` NOT NULL, RESTRICT | ✅ PASS | |
| Attendance → Lecture Session | `lecture_session_id` NOT NULL, RESTRICT | `lecture_session_id` NOT NULL, RESTRICT | ✅ PASS | |

**Approved Design Verified:** Attendance references `course_student_id` (not `student_id` directly).

### 2.7 Institution Memberships

| Relationship | Laravel FK | Flutter FK | Status | Notes |
|--------------|------------|------------|--------|-------|
| Membership → User | `user_id` NOT NULL, RESTRICT | `user_id` NOT NULL, RESTRICT | ✅ PASS | |
| Membership → Institution | `institution_id` NOT NULL, RESTRICT | `institution_id` NOT NULL, RESTRICT | ✅ PASS | |

---

## 3. Constraint Verification Details

### 3.1 UUID Uniqueness

| Table | Laravel | Flutter | Status |
|-------|---------|---------|--------|
| All 14 shared tables | `uuid` VARCHAR(36) UNIQUE | `uuid` TEXT NOT NULL UNIQUE | ✅ PASS |
| devices | `uuid` UUID UNIQUE, `installation_uuid` UUID UNIQUE | N/A | ✅ PASS |
| device_sync_states | `uuid` UUID UNIQUE | N/A | ✅ PASS |
| auth_tokens | N/A | No UUID column | N/A (Flutter-only) |
| sync_outbox | N/A | No UUID column | N/A (Flutter-only) |

**Note:** Flutter `auth_tokens` and `sync_outbox` correctly lack UUID (local-only tables).

### 3.2 Composite Unique Constraints (Critical for Data Integrity)

| Table | Laravel Constraint | Flutter Constraint | Status |
|-------|-------------------|-------------------|--------|
| `institution_memberships` | `UNIQUE(user_id, institution_id)` | **MISSING** | ❌ FAIL |
| `faculties` | `UNIQUE(institution_id, name)` | **MISSING** | ❌ FAIL |
| `departments` | `UNIQUE(faculty_id, name)` | **MISSING** | ❌ FAIL |
| `academic_programs` | `UNIQUE(department_id, name)` | **MISSING** | ❌ FAIL |
| `academic_sessions` | `UNIQUE(institution_id, name)` | **MISSING** | ❌ FAIL |
| `levels` | `UNIQUE(academic_program_id, name)` | **MISSING** | ❌ FAIL |
| `students` | `UNIQUE(institution_id, admission_number)` | **MISSING** | ❌ FAIL |
| `courses` | `UNIQUE(code)` (global) | **MISSING** | ❌ FAIL |
| `course_students` | `UNIQUE(course_id, student_id, semester_id)` | `UNIQUE(course_id, student_id, semester_id)` | ✅ PASS |
| `lecture_sessions` | `UNIQUE(course_id, semester_id, session_number)` | `UNIQUE(course_id, semester_id, session_number)` | ✅ PASS |
| `attendance_records` | `UNIQUE(course_student_id, lecture_session_id)` | `UNIQUE(course_student_id, lecture_session_id)` | ✅ PASS |
| `device_sync_states` | `UNIQUE(device_id, institution_id, scope_key)` | N/A | ✅ PASS |

**Impact:** 9 missing unique constraints in Flutter will allow duplicate data that violates Laravel constraints during sync, causing 409 conflicts or data corruption.

### 3.3 Required vs Nullable Columns

| Table | Column | Laravel | Flutter | Status |
|-------|--------|---------|---------|--------|
| `academic_sessions` | `institution_id` | NOT NULL | **NULLABLE** | ⚠️ PARTIAL |
| `levels` | `academic_program_id` | NOT NULL | **NULLABLE** | ⚠️ PARTIAL |
| `students` | `admission_number` | NULLABLE | NOT NULL | ⚠️ PARTIAL |
| `semesters` | `name` | NOT NULL (string) | **MISSING** (uses `value` INT) | ⚠️ PARTIAL |
| `attendance_records` | `updated_at` | **EXISTS** | **REMOVED** (v6) | ❌ FAIL (Laravel) |

### 3.4 Deletion Behavior

| Table | FK | Laravel | Flutter | Status |
|-------|-----|---------|---------|--------|
| `institution_memberships` | user_id, institution_id | RESTRICT | RESTRICT | ✅ PASS |
| `faculties` | institution_id | RESTRICT | RESTRICT | ✅ PASS |
| `departments` | faculty_id | RESTRICT | RESTRICT | ✅ PASS |
| `academic_programs` | department_id | RESTRICT | RESTRICT | ✅ PASS |
| `academic_sessions` | institution_id | RESTRICT | RESTRICT | ✅ PASS |
| `semesters` | academic_session_id | RESTRICT | RESTRICT | ✅ PASS |
| `levels` | academic_program_id | RESTRICT | RESTRICT | ✅ PASS |
| `students` | institution_id, academic_program_id | RESTRICT | RESTRICT | ✅ PASS |
| `students` | admission_session_id | SET NULL | SET NULL | ✅ PASS |
| `courses` | level_id | RESTRICT | RESTRICT | ✅ PASS |
| `course_students` | course_id, student_id | RESTRICT | **CASCADE** | ⚠️ PARTIAL |
| `course_students` | semester_id | RESTRICT | RESTRICT | ✅ PASS |
| `lecture_sessions` | course_id, semester_id, membership_id | RESTRICT | RESTRICT | ✅ PASS |
| `attendance_records` | course_student_id, lecture_session_id | RESTRICT | RESTRICT | ✅ PASS |
| `devices` | user_id | CASCADE | N/A | ✅ PASS |
| `device_sync_states` | device_id | CASCADE | N/A | ✅ PASS |
| `device_sync_states` | institution_id, academic_session_id | RESTRICT | N/A | ✅ PASS |

**Approved Design:** RESTRICT on all domain FKs (prevents orphaned data), CASCADE only on `devices.user_id` and `device_sync_states.device_id` (device owned by user). Flutter violates this on `course_students`.

### 3.5 Soft Delete Behavior

| Table | Laravel | Flutter | Status |
|-------|---------|---------|--------|
| All 14 shared tables | `softDeletes()` (deleted_at) | `deleted_at` TEXT NULL | ✅ PASS |
| `devices` | No soft delete | N/A | ✅ PASS |
| `device_sync_states` | No soft delete | N/A | ✅ PASS |
| `auth_tokens` | N/A | No soft delete | ✅ PASS |
| `sync_outbox` | N/A | No soft delete | ✅ PASS |

---

## 4. Attendance Immutability Verification

### Approved Design (from architecture decisions):
- Attendance records are **immutable** after creation
- `created_at` = original attendance creation time
- `deleted_at` = soft deletion timestamp
- **NO `updated_at` column**
- **NO `scanned_at` column**
- Corrections via soft delete + new record
- Duplicate prevention: `UNIQUE(course_student_id, lecture_session_id)`

### Actual Implementation:

| Platform | `created_at` | `updated_at` | `deleted_at` | `scanned_at` | Status |
|----------|-------------|-------------|-------------|-------------|--------|
| **Laravel** | ✅ (timestamp, useCurrent) | ❌ **EXISTS** (from timestamps()) | ✅ (softDeletes) | ✅ Not present | **FAIL** |
| **Flutter** | ✅ (TEXT NOT NULL) | ✅ **REMOVED** (v6 migration) | ✅ (TEXT NULL) | ✅ Not present | **PASS** |

**Laravel Migration Issue:** `2026_12_03_152811_create_attendance_records_table.php:19` uses `$table->timestamps()` which creates both `created_at` and `updated_at`. The model `AttendanceRecord.php` does not disable `updated_at` with `const UPDATED_AT = null;`.

**Flutter Migration:** v6 migration (in `database_service.dart:175-181`) correctly removes `updated_at` and `scanned_at`, preserving only `created_at` and `deleted_at`.

**Conclusion:** Flutter implements approved design; Laravel does not.

---

## 5. Flutter vs Laravel Schema Comparison

### 5.1 Missing Columns in Flutter (by Table)

| Table | Missing Columns (in Laravel, absent in Flutter) |
|-------|------------------------------------------------|
| `institutions` | type, email, phone, state, country, status, address (7) |
| `users` | status, email_verified_at, password, remember_token (4) |
| `institution_memberships` | joined_at (1) |
| `faculties` | status (1) |
| `departments` | status (1) |
| `academic_programs` | duration, qualification_level, status (3) |
| `academic_sessions` | start_date, end_date, status (3) |
| `semesters` | name, start_date, end_date, status (4) |
| `levels` | status (1) |
| `students` | email, phone, status (3) |
| `courses` | units, status (2) |
| `course_students` | status (1) |
| `lecture_sessions` | start_at, end_at (2) |
| `attendance_records` | (none missing; Flutter has extra `status`) |

**Total: 34 missing columns across 13 tables**

### 5.2 Extra Columns in Flutter (Not in Laravel)

| Table | Extra Columns |
|-------|---------------|
| `students` | `full_name` (vs Laravel `name`) |
| `semesters` | `value` (INTEGER, vs Laravel `name` STRING) |
| `lecture_sessions` | week_number, lecture_date, from_time, to_time, duration_minutes, status, started_at (7) |
| `attendance_records` | `status` (TEXT, Flutter-only) |
| `courses` | `is_active` INTEGER (vs Laravel `status` enum) |

### 5.3 Semantic Mismatches Requiring Transformation

| Table | Laravel | Flutter | Transformation Needed |
|-------|---------|---------|----------------------|
| `semesters` | `name` (string: "Semester 1") | `value` (int: 1) | Map int↔string |
| `lecture_sessions` | `start_at`, `end_at` (DATETIME) | `lecture_date` + `from_time` + `to_time` + `duration_minutes` | Combine/separate date/time |
| `students` | `name` | `full_name` | Rename column |
| `courses` | `status` (enum) | `is_active` (0/1) | Map enum↔bool |
| `attendance_records` | (no status) | `status` ('present') | Direction? |

---

## 6. Ownership and Multi-Tenancy Verification

### 6.1 Ownership Chain Validation

The approved architecture requires that **every domain record traces to an institution** through FK chains. Verification:

| Table | Institution Path | Laravel | Flutter | Risk |
|-------|------------------|---------|---------|------|
| `faculties` | direct `institution_id` | ✅ | ✅ | |
| `departments` | faculty → institution | ✅ | ✅ | |
| `academic_programs` | dept → faculty → institution | ✅ | ✅ | |
| `levels` | program → dept → faculty → institution | ✅ | ⚠️ `academic_program_id` nullable | Orphan levels |
| `courses` | level → program → dept → faculty → institution | ✅ | ✅ (if level valid) | |
| `students` | direct `institution_id` + program chain | ✅ | ✅ | |
| `academic_sessions` | direct `institution_id` | ✅ | ⚠️ `institution_id` nullable | Orphan sessions |
| `semesters` | session → institution | ✅ | ✅ (if session valid) | |
| `course_students` | course chain + student.institution_id (both must match) | ✅ | ✅ (if both valid) | |
| `lecture_sessions` | course chain + semester chain + membership.institution_id (all 3 match) | ✅ | ✅ (if all valid) | |
| `attendance_records` | course_student chain + lecture_session chain (both match) | ✅ | ✅ (if both valid) | |

**Critical Finding:** Two nullable FKs in Flutter (`levels.academic_program_id`, `academic_sessions.institution_id`) break the ownership chain, allowing records that cannot be traced to an institution. This violates multi-tenancy isolation.

### 6.2 Cross-Institution Leakage Risks

| Risk | Source | Mitigation |
|------|--------|------------|
| Orphan levels | `levels.academic_program_id` nullable (Flutter) | Make NOT NULL |
| Orphan academic sessions | `academic_sessions.institution_id` nullable (Flutter) | Make NOT NULL |
| Duplicate memberships | Missing `UNIQUE(user_id, institution_id)` (Flutter) | Add constraint |
| Duplicate faculties | Missing `UNIQUE(institution_id, name)` (Flutter) | Add constraint |
| Course code collision | Missing `UNIQUE(code)` (Flutter) | Add constraint |
| CASCADE delete | `course_students` CASCADE (Flutter) | Change to RESTRICT |

### 6.3 Policy Enforcement (Laravel)

Verified: All 15 domain policies + 2 device policies correctly enforce:
- Active user check (`isActiveUser`)
- Super user bypass
- Institution status = ACTIVE
- Role-based access (admin vs lecturer)
- Ownership via relationship chains
- Device ownership (`device.user_id === user.id`)
- Device revocation check (`revoked_at IS NULL`)

---

## 7. Platform-Specific Tables

### 7.1 Laravel: devices

| Aspect | Implementation | Status |
|--------|----------------|--------|
| UUID | `uuid` UUID, `installation_uuid` UUID (both UNIQUE) | ✅ |
| Ownership | `user_id` FK CASCADE | ✅ |
| Revocation | `revoked_at` DATETIME NULL | ✅ |
| Soft delete | No | ✅ (by design) |
| Timestamps | `created_at`, `updated_at` | ✅ |

### 7.2 Laravel: device_sync_states

| Aspect | Implementation | Status |
|--------|----------------|--------|
| UUID | `uuid` UUID UNIQUE | ✅ |
| Device FK | `device_id` CASCADE | ✅ |
| Institution FK | `institution_id` RESTRICT | ✅ |
| Scope | `scope_key` VARCHAR(100) | ✅ |
| Academic Session FK | `academic_session_id` NULLABLE RESTRICT | ✅ |
| Checkpoints | `last_downloaded_at`, `last_uploaded_at`, `last_full_sync_at` | ✅ |
| Unique | `UNIQUE(device_id, institution_id, scope_key)` | ✅ |
| Soft delete | No | ✅ |

### 7.3 Flutter: auth_tokens

| Aspect | Implementation | Status |
|--------|----------------|--------|
| Encryption | AES-256-GCM (cryptography package) | ✅ |
| Storage | `encrypted_token` + `encryption_key` in SQLite | ✅ |
| Key rotation | New key per `storeToken()` | ✅ |
| Single slot | `id=1` hardcoded | ⚠️ By design (no multi-account) |
| Soft delete | No | ✅ |

### 7.4 Flutter: sync_outbox

| Aspect | Implementation | Status |
|--------|----------------|--------|
| Deduplication | `UNIQUE(table_name, record_uuid)` | ✅ |
| Operations | CHECK `operation IN ('create', 'update')` | ✅ |
| Registration | **NOT in database_service.dart** | ⚠️ DEFERRED |
| Typos in model | `opertation`, `createdAt` (in model) | ⚠️ NEEDS FIX |

---

## 8. Detailed FAIL Findings with Evidence

### FAIL-001: Attendance Immutability - Laravel Has `updated_at`
**Evidence:**
- Migration: `2026_12_03_152811_create_attendance_records_table.php:19` — `$table->timestamps()` creates `updated_at`
- Model: `app/Models/AttendanceRecord.php` — No `const UPDATED_AT = null;`
- Flutter: `database_service.dart:175-181` — v6 migration explicitly removes `updated_at`

**Architecture Violation:** Approved decision: "Attendance records are immutable after creation. No `updated_at` column."

### FAIL-002 to FAIL-010: Missing Unique Constraints in Flutter
**Evidence:** Each Flutter table definition lacks the composite UNIQUE constraints present in Laravel migrations.

---

## 9. Recommendations by Priority

### P0 — Critical (Block Acceptance)
1. **Laravel:** Add migration to drop `updated_at` from `attendance_records`; add `const UPDATED_AT = null;` to model
2. **Flutter:** Add 9 missing composite UNIQUE constraints (institution_memberships, faculties, departments, academic_programs, academic_sessions, levels, students, courses)
3. **Flutter:** Make `academic_sessions.institution_id` NOT NULL
4. **Flutter:** Make `levels.academic_program_id` NOT NULL
5. **Flutter:** Change `course_students` FKs from CASCADE to RESTRICT

### P1 — High (Before Sync Implementation)
6. **Flutter:** Add 34 missing columns across 13 tables (schema migration v7)
7. **Flutter:** Align `semesters` to use `name` (TEXT) instead of `value` (INTEGER)
8. **Flutter:** Align `lecture_sessions` time model to `start_at`/`end_at` DATETIME
9. **Flutter:** Align `students.name` vs `full_name`
10. **Flutter:** Align `courses.status` enum vs `is_active` integer
11. **Laravel:** Configure `sanctum.expiration` (e.g., 30 days)

### P2 — Medium (Architectural Decisions)
12. **Decide:** `attendance_records.status` in Flutter — sync direction?
13. **Decide:** UUID-to-local-ID mapping strategy for sync
14. **Decide:** Offline lease/expiry period
15. **Decide:** Account switch outbox isolation strategy

---

## 10. Conclusion

The database implementations **do not satisfy** the approved architecture for acceptance testing. The core relationship structure is sound, but critical constraints are missing in Flutter, attendance immutability is not implemented in Laravel, and semantic mismatches will cause sync failures.

**Acceptance Result: NOT ACCEPTED**

**Required for ACCEPTED:**
- All P0 items resolved (5 critical fixes)
- P1 items planned with timeline
- P2 architectural decisions documented

**Estimated Migration Effort:**
- Laravel: 1 migration (attendance_records updated_at removal)
- Flutter: 2-3 schema versions (v7: missing columns + constraints + NOT NULL fixes; v8: semantic alignments)