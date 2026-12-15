# Flutter–Laravel Schema Comparison — UniAttend

Detailed comparison of the Flutter/SQLite local database and the Laravel/MySQL backend database for all shared domain tables, plus platform-specific tables.

Laravel is the source of truth for shared domain data. This document records discrepancies without modifying either implementation.

## 1. Table Inventory

### Tables present on both platforms (14)

institutions, users, institution_memberships, faculties, departments, academic_programs, academic_sessions, semesters, levels, students, courses, course_students, lecture_sessions, attendance_records

### Laravel-only tables (2)

devices, device_sync_states

### Flutter-only tables (1)

auth_tokens

## 2. Column Type Conventions

| Aspect | Laravel/MySQL | Flutter/SQLite |
|--------|--------------|----------------|
| Primary key | bigint auto-increment | INTEGER PRIMARY KEY AUTOINCREMENT |
| UUID | varchar(36) NOT NULL UNIQUE | TEXT NOT NULL UNIQUE |
| created_at / updated_at | timestamp NOT NULL | TEXT NOT NULL (ISO8601 strings) |
| deleted_at | timestamp NULL | TEXT NULL |
| Boolean | boolean / tinyint(1) | INTEGER (0/1) |
| Enum | MySQL ENUM type | TEXT |
| Date | date | TEXT |
| DateTime | datetime | TEXT |
| String | varchar / string | TEXT |

**Note:** SQLite uses dynamic typing; TEXT columns can technically store any type at the SQLite level. Dart models enforce parsing at the application level.

---

## 3. Shared Table Comparison

### institutions

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| name | string NOT NULL | TEXT NOT NULL | Match |
| type | enum NOT NULL | MISSING | Flutter missing |
| email | string UK nullable | MISSING | Flutter missing |
| phone | string UK nullable | MISSING | Flutter missing |
| state | string nullable | MISSING | Flutter missing |
| country | string nullable | MISSING | Flutter missing |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| address | text nullable | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Differences:** Flutter missing `type`, `email`, `phone`, `state`, `country`, `status`, `address` columns and their unique constraints. Flutter `institution_id` nullability not applicable here (no institution_id on institutions).

---

### users

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| name | string NOT NULL | TEXT NOT NULL | Match |
| email | string UK NOT NULL | TEXT UK NOT NULL | Match |
| email_verified_at | timestamp nullable | MISSING | Flutter missing |
| password | string NOT NULL | MISSING | Flutter missing |
| remember_token | string nullable | MISSING | Flutter missing |
| is_super_user | boolean NOT NULL default false | INTEGER NOT NULL default 0 | Type differs |
| status | enum NOT NULL | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Differences:** Flutter missing `email_verified_at`, `password`, `remember_token`, `status`. Type difference on `is_super_user` (boolean vs INTEGER). Flutter does not store passwords locally by design.

---

### institution_memberships

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| user_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| role | enum NOT NULL default 'lecturer' | TEXT NOT NULL | Type differs (enum vs text) |
| status | enum NOT NULL default 'active' | TEXT NOT NULL | Type differs (enum vs text) |
| joined_at | timestamp NOT NULL useCurrent | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- Laravel: `uuid`, `(user_id, institution_id)` composite
- Flutter: `uuid` only; composite unique MISSING

**Differences:** Flutter missing `joined_at` column and composite unique on `(user_id, institution_id)`. Role/status stored as TEXT instead of enum.

---

### faculties

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| name | string NOT NULL | TEXT NOT NULL | Match |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- Laravel: `uuid`, `(institution_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Differences:** Flutter missing `status` column and composite unique on `(institution_id, name)`.

---

### departments

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| faculty_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| name | string NOT NULL | TEXT NOT NULL | Match |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- Laravel: `uuid`, `(faculty_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Differences:** Flutter missing `status` column and composite unique on `(faculty_id, name)`.

---

### academic_programs

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| department_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| name | string NOT NULL | TEXT NOT NULL | Match |
| duration | int NOT NULL default 4 | MISSING | Flutter missing |
| qualification_level | enum NOT NULL default 'undergraduate' | MISSING | Flutter missing |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- Laravel: `uuid`, `(department_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Differences:** Flutter missing `duration`, `qualification_level`, `status` columns and composite unique on `(department_id, name)`.

---

### academic_sessions

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NULLABLE restrict | Nullability differs |
| name | string NOT NULL | TEXT NOT NULL | Match |
| start_date | date nullable | MISSING | Flutter missing |
| end_date | date nullable | MISSING | Flutter missing |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- Laravel: `uuid`, `(institution_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Differences:** Flutter `institution_id` is nullable (Laravel NOT NULL). Flutter missing `start_date`, `end_date`, `status` columns and composite unique on `(institution_id, name)`.

---

### semesters

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| academic_session_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| name | string NOT NULL | MISSING | Flutter uses `value` instead |
| value | MISSING | INTEGER NOT NULL | Flutter uses integer sequence |
| start_date | date nullable | MISSING | Flutter missing |
| end_date | date nullable | MISSING | Flutter missing |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Differences:** Flutter uses `value` (INTEGER) instead of `name` (string). Flutter missing `start_date`, `end_date`, `status`. No composite unique on semesters in either platform.

---

### levels

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| academic_program_id | bigint FK NOT NULL restrict | INTEGER FK NULLABLE restrict | Nullability differs |
| name | string NOT NULL | TEXT NOT NULL | Match |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- Laravel: `uuid`, `(academic_program_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Differences:** Flutter `academic_program_id` is nullable (Laravel NOT NULL). Flutter missing `status` column and composite unique on `(academic_program_id, name)`.

---

### students

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| academic_program_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| admission_session_id | bigint FK NULLABLE setNull | INTEGER FK NULLABLE setNull | Match |
| name | string NOT NULL | MISSING | Flutter uses `full_name` |
| full_name | MISSING | TEXT NOT NULL | Flutter field name differs |
| admission_number | string nullable | TEXT NOT NULL | Nullability differs |
| email | string nullable | MISSING | Flutter missing |
| phone | string nullable | MISSING | Flutter missing |
| status | enum NOT NULL default 'active' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- Laravel: `uuid`, `(institution_id, admission_number)` composite
- Flutter: `uuid` only; composite unique MISSING

**Differences:** Field name differs (`name` vs `full_name`). Flutter `admission_number` is NOT NULL (Laravel nullable). Flutter missing `email`, `phone`, `status` columns and composite unique on `(institution_id, admission_number)`.

---

### courses

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| level_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| title | string NOT NULL | TEXT NOT NULL | Match |
| code | string UK NOT NULL | TEXT NOT NULL | Unique missing in Flutter |
| units | int NOT NULL default 3 | MISSING | Flutter missing |
| status | enum NOT NULL default 'active' | is_active INTEGER NOT NULL default 1 | Type/representation differs |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Removed from Flutter:** `academic_session_id` (was never on Laravel courses), `semester` integer (was never on Laravel courses).

**Unique constraints:**
- Laravel: `uuid`, `code` (global unique)
- Flutter: `uuid` only; `code` unique MISSING

**Differences:** Flutter missing `units` column and `code` unique constraint. Flutter uses `is_active` (INTEGER 0/1); Laravel uses `status` enum.

---

### course_students

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| course_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| student_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| semester_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| status | enum NOT NULL default 'enrolled' | MISSING | Flutter missing |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- `uuid` (both)
- `(course_id, student_id, semester_id)` composite (both)

**Differences:** Flutter missing `status` column (enrolment status: enrolled/completed/dropped). All FKs and composite unique match.

---

### lecture_sessions

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| course_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| semester_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| institution_membership_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| session_number | int NOT NULL | INTEGER NOT NULL | Match |
| start_at | dateTime nullable | MISSING | Flutter uses different model |
| end_at | dateTime nullable | MISSING | Flutter uses different model |
| lecture_date | MISSING | TEXT NOT NULL | Flutter field differs |
| from_time | MISSING | TEXT NOT NULL | Flutter field differs |
| to_time | MISSING | TEXT NOT NULL | Flutter field differs |
| duration_minutes | MISSING | INTEGER NOT NULL | Flutter field differs |
| week_number | MISSING | INTEGER NOT NULL | Flutter field differs |
| status | MISSING | TEXT NOT NULL | Flutter field differs |
| started_at | MISSING | TEXT NULLABLE | Flutter field differs |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- `uuid` (both)
- `(course_id, semester_id, session_number)` composite (both)

**Differences:** Time model differs significantly. Laravel uses `start_at`/`end_at` dateTimes. Flutter uses `lecture_date`/`from_time`/`to_time`/`duration_minutes`/`week_number`/`status`/`started_at`. Flutter adds 7 columns not in Laravel; Laravel has 2 columns not in Flutter.

---

### attendance_records

| Column | Laravel | Flutter | Status |
|--------|---------|---------|--------|
| id | bigint PK | INTEGER PK | Match |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Match |
| course_student_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| lecture_session_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Match |
| status | MISSING | TEXT NOT NULL | Flutter extra |
| created_at | timestamp NOT NULL | TEXT NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | REMOVED v6 | **Aligned** (removed) |
| deleted_at | timestamp NULL | TEXT NULL | Type differs |

**Unique constraints:**
- `uuid` (both)
- `(course_student_id, lecture_session_id)` composite (both)

**Differences:** Flutter adds `status` (TEXT, value 'present') column not in Laravel. **Both platforms now align on immutable attendance design:** `created_at` (recording time) + `deleted_at` (soft delete); no `scanned_at`, no `updated_at`.

---

## 4. Platform-Specific Table Comparison

### Laravel-only: devices

| Column | Type | Nullable | Default | FK |
|--------|------|----------|---------|----|
| id | bigint | NO | auto-increment | PK |
| uuid | uuid | NO | — | UK |
| installation_uuid | uuid | NO | — | UK |
| user_id | bigint | NO | — | FK → users.id (cascade) |
| device_name | string | NO | — | |
| platform | varchar(30) | NO | — | |
| app_version | varchar(30) | YES | — | |
| last_seen_at | dateTime | YES | — | |
| revoked_at | dateTime | YES | — | |
| created_at | timestamp | NO | — | |
| updated_at | timestamp | NO | — | |

**No Flutter equivalent.** No soft deletes.

### Laravel-only: device_sync_states

| Column | Type | Nullable | Default | FK |
|--------|------|----------|---------|----|
| id | bigint | NO | auto-increment | PK |
| uuid | uuid | NO | — | UK |
| device_id | bigint | NO | — | FK → devices.id (cascade) |
| institution_id | bigint | NO | — | FK → institutions.id (restrict) |
| scope_key | varchar(100) | NO | — | |
| academic_session_id | bigint | YES | — | FK → academic_sessions.id (restrict, nullable) |
| last_downloaded_at | dateTime | YES | — | |
| last_uploaded_at | dateTime | YES | — | |
| last_full_sync_at | dateTime | YES | — | |
| created_at | timestamp | NO | — | |
| updated_at | timestamp | NO | — | |

**Unique:** `(device_id, institution_id, scope_key)` composite named `device_sync_scope_unique`.

**No Flutter equivalent.** No soft deletes. No sync_changes table exists on either platform.

### Flutter-only: auth_tokens

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| id | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| encrypted_token | TEXT | NO | — | |
| encryption_key | TEXT | NO | — | |
| created_at | TEXT | NO | — | |
| updated_at | TEXT | NO | — | |

**No foreign keys, no unique constraints, no soft deletes, no UUID.**

**No Laravel equivalent.** Laravel handles authentication server-side via `personal_access_tokens` (Sanctum).

### Flutter-only: sync_outbox

**Not implemented.** No `sync_outbox` table exists in the Flutter codebase. Confirmed by inspecting all `*_table.dart` files.

---

## 5. UUID Implementation Comparison

| Aspect | Laravel | Flutter |
|--------|---------|---------|
| Column type | varchar(36) | TEXT |
| NOT NULL | Yes | Yes |
| UNIQUE | Yes | Yes |
| Auto-generation on create | `HasUuid` trait (`Str::uuid()`) | `UuidUtil.generate()` (`uuid` package v4) |
| UUID preservation on update | Trait prevents change if dirty | `copyWith()` preserves existing UUID |
| UUID read from DB | N/A | `fromMap()` reads stored UUID |
| Separate `server_id` column | No | No |

Both implementations generate UUID v4 and treat UUID as the stable cross-system identity. Neither uses a separate `server_id` column.

---

## 6. Soft-Delete Comparison

| Aspect | Laravel | Flutter |
|--------|---------|---------|
| Column | `deleted_at` timestamp NULL | `deleted_at` TEXT NULL |
| Tables with soft deletes | All 14 shared tables | All 14 shared tables |
| Laravel-only tables | devices: No; device_sync_states: No | N/A |
| Flutter-only tables | N/A | auth_tokens: No |
| Automatic query scope | Yes (GlobalScope via SoftDeletes trait) | No (manual filtering in Dart) |

Both platforms implement soft deletes on all 14 shared domain tables. Laravel automatically excludes soft-deleted records via Eloquent global scopes; Flutter requires manual filtering in Dart code.

---

## 7. Summary of All Discrepancies

### Missing columns in Flutter (by table)

| Table | Missing Columns |
|-------|----------------|
| institutions | type, email, phone, state, country, status, address |
| users | email_verified_at, password, remember_token, status |
| institution_memberships | joined_at |
| faculties | status |
| departments | status |
| academic_programs | duration, qualification_level, status |
| academic_sessions | start_date, end_date, status |
| semesters | name, start_date, end_date, status |
| levels | status |
| students | email, phone, status |
| courses | units |
| course_students | status |
| lecture_sessions | start_at, end_at |
| attendance_records | (none missing; Flutter has extras) |

### Extra columns in Flutter (not in Laravel)

| Table | Extra Columns |
|-------|--------------|
| students | full_name (replaces `name`) |
| semesters | value (replaces `name`) |
| lecture_sessions | lecture_date, from_time, to_time, duration_minutes, week_number, status, started_at |
| attendance_records | status, scanned_at |

### Nullability differences

| Table | Column | Laravel | Flutter |
|-------|--------|---------|---------|
| academic_sessions | institution_id | NOT NULL | NULLABLE |
| levels | academic_program_id | NOT NULL | NULLABLE |
| students | admission_number | NULLABLE | NOT NULL |

### Missing unique constraints in Flutter

| Table | Missing Constraint |
|-------|-------------------|
| institution_memberships | (user_id, institution_id) |
| faculties | (institution_id, name) |
| departments | (faculty_id, name) |
| academic_programs | (department_id, name) |
| academic_sessions | (institution_id, name) |
| levels | (academic_program_id, name) |
| students | (institution_id, admission_number) |
| courses | code |

### Type/representation differences

| Table | Column | Laravel | Flutter |
|-------|--------|---------|---------|
| users | is_super_user | boolean | INTEGER (0/1) |
| institution_memberships | role | enum | TEXT |
| institution_memberships | status | enum | TEXT |
| courses | status | enum | is_active INTEGER |
| All tables | created_at/updated_at/deleted_at | timestamp | TEXT (ISO8601) |

### Time model differences

| Table | Laravel | Flutter |
|-------|---------|---------|
| lecture_sessions | start_at, end_at (dateTime) | lecture_date, from_time, to_time, duration_minutes, week_number, status, started_at |

---

## 8. Alignment Status

### Structurally aligned (no action needed)

- All 14 shared domain tables exist on both platforms
- All 17 foreign key relationships match
- Primary key strategy (int auto-increment + uuid) matches
- UUIDs on all shared tables match
- Soft deletes on all shared tables match
- Composite unique constraints on `course_students`, `lecture_sessions`, `attendance_records` match

### Requires review before synchronization

- **9 missing unique constraints** in Flutter could allow duplicate data that would conflict with Laravel constraints during sync
- **2 nullability differences** could cause FK constraint violations when syncing
- **Time model divergence** on `lecture_sessions` requires mapping logic
- **Flutter-only columns** on `attendance_records` (`status`) has no Laravel equivalent — sync direction and conflict resolution need definition

### Intentional differences (by design)

- Flutter does not store passwords/auth tokens in SQLite (secure storage instead)
- Flutter does not have a `sync_changes` table or sync engine (out of scope)
- Flutter does not have `devices`/`device_sync_states` tables (server-side sync concern)
- Flutter does not store `email_verified_at`, `remember_token` (local app concerns)

No application code, migrations, models, or database schemas were modified during this documentation task.