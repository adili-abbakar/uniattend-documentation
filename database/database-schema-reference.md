# Database Schema Reference — UniAttend

Comprehensive reference for all database tables, columns, keys, constraints, indexes, and relationships across both the Laravel/MySQL backend and Flutter/SQLite local database.

## Table of Contents

1. [Shared Domain Tables](#shared-domain-tables)
   - [institutions](#institutions)
   - [users](#users)
   - [institution_memberships](#institution_memberships)
   - [faculties](#faculties)
   - [departments](#departments)
   - [academic_programs](#academic_programs)
   - [academic_sessions](#academic_sessions)
   - [semesters](#semesters)
   - [levels](#levels)
   - [students](#students)
   - [courses](#courses)
   - [course_students](#course_students)
   - [lecture_sessions](#lecture_sessions)
   - [attendance_records](#attendance_records)
2. [Laravel-Only Tables](#laravel-only-tables)
   - [devices](#devices)
   - [device_sync_states](#device_sync_states)
3. [Flutter-Only Tables](#flutter-only-tables)
   - [auth_tokens](#auth_tokens)
4. [Column Type Conventions](#column-type-conventions)

---

## Shared Domain Tables

### institutions

**Purpose:** Represents an educational institution using UniAttend. Root ownership entity for faculties, academic sessions, and students.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| name | string | NO | — | TEXT | NO | — | |
| type | enum(['university','polytechnic','college','other']) | NO | — | MISSING | — | — | |
| email | string | YES | — | MISSING | — | — | UK (Laravel) |
| phone | string | YES | — | MISSING | — | — | UK (Laravel) |
| state | string | YES | — | MISSING | — | — | |
| country | string | YES | — | MISSING | — | — | |
| status | enum(['active','inactive','suspended']) | NO | 'active' | MISSING | — | — | |
| address | text | YES | — | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** None.

**Unique constraints:**
- Laravel: `uuid` (unique), `email` (unique, nullable), `phone` (unique, nullable)
- Flutter: `uuid` (unique)

**Soft deletes:** Yes (both platforms).

**UUID behavior:** Auto-generated on create via `HasUuid` trait (Laravel); via `UuidUtil.generate()` in `create()` factory (Flutter). Preserved on update.

**Relationships:**
- `institutions` 1→* `institution_memberships` (institution_id)
- `institutions` 1→* `faculties` (institution_id)
- `institutions` 1→* `academic_sessions` (institution_id)
- `institutions` 1→* `students` (institution_id)

**Business rules:**
- An institution owns multiple faculties, academic sessions, students, and memberships.
- Institution email and phone are unique where provided (Laravel only).
- Institution type and status are enumerated (Laravel only).

---

### users

**Purpose:** Authenticated application users. Not tied to a single institution directly; connects via `institution_memberships`.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| name | string | NO | — | TEXT | NO | — | |
| email | string | NO | — | TEXT | NO | — | UK |
| email_verified_at | timestamp | YES | — | MISSING | — | — | |
| password | string | NO | — | MISSING | — | — | |
| remember_token | string | YES | — | MISSING | — | — | |
| is_super_user | boolean | NO | false | INTEGER | NO | 0 | |
| status | enum (AccountStatus) | NO | — | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** None.

**Unique constraints:** `uuid` (unique), `email` (unique, both platforms).

**Soft deletes:** Yes (both platforms).

**UUID behavior:** Same as institutions.

**Relationships:**
- `users` 1→* `institution_memberships` (user_id)

**Business rules:**
- Passwords and authentication tokens are not stored in Flutter SQLite (handled via secure storage).
- `is_super_user` is a global concept; true users have elevated access across all institutions.
- User status is an enum (Laravel only).
- A user can belong to multiple institutions via memberships.

---

### institution_memberships

**Purpose:** Junction table connecting users to institutions. Defines a user's role and status within a specific institution. A lecturer is a user with the `lecturer` role in a membership.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| user_id | bigint | NO | — | INTEGER | NO | — | FK → users(id) |
| institution_id | bigint | NO | — | INTEGER | NO | — | FK → institutions(id) |
| role | enum(['admin','lecturer']) | NO | 'lecturer' | TEXT | NO | — | |
| status | enum(['active','inactive']) | NO | 'active' | TEXT | NO | — | |
| joined_at | timestamp | NO | useCurrent() | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:**
- `user_id` → `users.id` (restrict on delete, both platforms)
- `institution_id` → `institutions.id` (restrict on delete, both platforms)

**Unique constraints:**
- Laravel: `uuid`, `(user_id, institution_id)` composite
- Flutter: `uuid` only; composite unique MISSING

**Soft deletes:** Yes (both platforms).

**UUID behavior:** Same as institutions.

**Relationships:**
- `institution_memberships` →1 `users` (user_id)
- `institution_memberships` →1 `institutions` (institution_id)
- `institution_memberships` 1→* `lecture_sessions` (institution_membership_id)

**Business rules:**
- Supports a user belonging to multiple institutions.
- Supports different roles for the same user in different institutions.
- No separate lecturers table; lecturer = membership with role='lecturer'.
- Laravel enforces one membership per user-institution pair (Flutter does not).

---

### faculties

**Purpose:** Represents faculties belonging to institutions.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| institution_id | bigint | NO | — | INTEGER | NO | — | FK → institutions(id) |
| name | string | NO | — | TEXT | NO | — | |
| status | enum(['active','inactive']) | NO | 'active' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** `institution_id` → `institutions.id` (restrict on delete, both platforms).

**Unique constraints:**
- Laravel: `uuid`, `(institution_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `faculties` →1 `institutions` (institution_id)
- `faculties` 1→* `departments` (faculty_id)

**Business rules:**
- Faculty name must be unique within an institution (Laravel only).

---

### departments

**Purpose:** Represents departments belonging to faculties.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| faculty_id | bigint | NO | — | INTEGER | NO | — | FK → faculties(id) |
| name | string | NO | — | TEXT | NO | — | |
| status | enum(['active','inactive']) | NO | 'active' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** `faculty_id` → `faculties.id` (restrict on delete, both platforms).

**Unique constraints:**
- Laravel: `uuid`, `(faculty_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `departments` →1 `faculties` (faculty_id)
- `departments` 1→* `academic_programs` (department_id)

**Business rules:**
- Department name must be unique within a faculty (Laravel only).

---

### academic_programs

**Purpose:** Represents academic programmes belonging to departments.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| department_id | bigint | NO | — | INTEGER | NO | — | FK → departments(id) |
| name | string | NO | — | TEXT | NO | — | |
| duration | integer | NO | 4 | MISSING | — | — | |
| qualification_level | enum(['undergraduate','postgraduate']) | NO | 'undergraduate' | MISSING | — | — | |
| status | enum(['active','inactive']) | NO | 'active' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** `department_id` → `departments.id` (restrict on delete, both platforms).

**Unique constraints:**
- Laravel: `uuid`, `(department_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `academic_programs` →1 `departments` (department_id)
- `academic_programs` 1→* `levels` (academic_program_id)
- `academic_programs` 1→* `students` (academic_program_id)

**Business rules:**
- Program name must be unique within a department (Laravel only).

---

### academic_sessions

**Purpose:** Represents academic sessions (e.g., 2024/2025) belonging to institutions.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| institution_id | bigint | NO | — | INTEGER | YES | — | FK → institutions(id) |
| name | string | NO | — | TEXT | NO | — | |
| start_date | date | YES | — | MISSING | — | — | |
| end_date | date | YES | — | MISSING | — | — | |
| status | enum(['active','inactive','upcoming','completed']) | NO | 'active' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** `institution_id` → `institutions.id` (restrict on delete, both platforms).

**Unique constraints:**
- Laravel: `uuid`, `(institution_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `academic_sessions` →1 `institutions` (institution_id)
- `academic_sessions` 1→* `semesters` (academic_session_id)
- `academic_sessions` 0→* `students` (admission_session_id, nullable/setNull)

**Business rules:**
- Session name must be unique within an institution (Laravel only).
- Flutter allows institution_id to be nullable; Laravel requires it.

---

### semesters

**Purpose:** Represents semesters belonging to academic sessions.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| academic_session_id | bigint | NO | — | INTEGER | NO | — | FK → academic_sessions(id) |
| name | string | NO | — | MISSING | — | — | |
| value | MISSING | — | — | INTEGER | NO | — | |
| start_date | date | YES | — | MISSING | — | — | |
| end_date | date | YES | — | MISSING | — | — | |
| status | enum(['active','inactive','upcoming','completed','cancelled']) | NO | 'active' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** `academic_session_id` → `academic_sessions.id` (restrict on delete, both platforms).

**Unique constraints:** `uuid` (both platforms). Laravel has no composite unique on semesters.

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `semesters` →1 `academic_sessions` (academic_session_id)
- `semesters` 1→* `course_students` (semester_id)
- `semesters` 1→* `lecture_sessions` (semester_id)

**Business rules:**
- Flutter uses integer `value` for semester sequence instead of string `name`.
- Laravel uses string `name` for semester name; Flutter does not store semester names.

---

### levels

**Purpose:** Represents academic levels belonging to academic programs.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| academic_program_id | bigint | NO | — | INTEGER | YES | — | FK → academic_programs(id) |
| name | string | NO | — | TEXT | NO | — | |
| status | enum(['active','inactive']) | NO | 'active' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** `academic_program_id` → `academic_programs.id` (restrict on delete, both platforms).

**Unique constraints:**
- Laravel: `uuid`, `(academic_program_id, name)` composite
- Flutter: `uuid` only; composite unique MISSING

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `levels` →1 `academic_programs` (academic_program_id)
- `levels` 1→* `courses` (level_id)

**Business rules:**
- Level name must be unique within an academic program (Laravel only).
- Flutter allows academic_program_id to be nullable; Laravel requires it.

---

### students

**Purpose:** Represents enrolled students. A student belongs to an academic program, an institution, and an admission session.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| academic_program_id | bigint | NO | — | INTEGER | NO | — | FK → academic_programs(id) |
| institution_id | bigint | NO | — | INTEGER | NO | — | FK → institutions(id) |
| admission_session_id | bigint | YES | setNullOnDelete | INTEGER | YES | setNull | FK → academic_sessions(id) |
| name | string | NO | — | MISSING | — | — | |
| full_name | MISSING | — | — | TEXT | NO | — | |
| admission_number | string | YES | — | TEXT | NO | — | |
| email | string | YES | — | MISSING | — | — | |
| phone | string | YES | — | MISSING | — | — | |
| status | enum(['active','inactive']) | NO | 'active' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:**
- `academic_program_id` → `academic_programs.id` (restrict, both)
- `institution_id` → `institutions.id` (restrict, both)
- `admission_session_id` → `academic_sessions.id` (setNull on delete, both)

**Unique constraints:**
- Laravel: `uuid`, `(institution_id, admission_number)` composite
- Flutter: `uuid` only; composite unique MISSING

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `students` →1 `academic_programs` (academic_program_id)
- `students` →1 `institutions` (institution_id)
- `students` →1 `academic_sessions` (admission_session_id, nullable)
- `students` 1→* `course_students` (student_id)

**Business rules:**
- Admission number must be unique within an institution (Laravel only).
- Flutter uses `full_name`; Laravel uses `name`.
- Flutter requires admission_number NOT NULL; Laravel allows nullable.
- Student level is derivable from admission session + institution's academic sessions (no stored current-level field).
- Admission session deletion sets the student's admission_session_id to NULL.

---

### courses

**Purpose:** Catalogue entity representing a course belonging to a level. Semester-specific offerings are represented through course_students and lecture_sessions, not the course itself.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| level_id | bigint | NO | — | INTEGER | NO | — | FK → levels(id) |
| title | string | NO | — | TEXT | NO | — | |
| code | string | NO | — | TEXT | NO | — | UK (Laravel) |
| units | integer | NO | 3 | MISSING | — | — | |
| status | enum(['active','inactive']) | NO | 'active' | is_active INTEGER | NO | 1 | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:** `level_id` → `levels.id` (restrict on delete, both platforms).

**Unique constraints:**
- Laravel: `uuid`, `code` (global unique)
- Flutter: `uuid` only; `code` unique MISSING

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `courses` →1 `levels` (level_id)
- `courses` 1→* `course_students` (course_id)
- `courses` 1→* `lecture_sessions` (course_id)

**Business rules:**
- A course belongs to a level, not directly to an academic program or semester.
- Course code is globally unique (Laravel only).
- Flutter uses `is_active` (integer 0/1); Laravel uses `status` enum.
- No `academic_session_id` or `semester` column on courses (removed from Flutter v4).

---

### course_students

**Purpose:** Junction table representing a student's enrolment in a particular course during a particular semester.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| course_id | bigint | NO | — | INTEGER | NO | — | FK → courses(id) |
| student_id | bigint | NO | — | INTEGER | NO | — | FK → students(id) |
| semester_id | bigint | NO | — | INTEGER | NO | — | FK → semesters(id) |
| status | enum(['enrolled','completed','dropped']) | NO | 'enrolled' | MISSING | — | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:**
- `course_id` → `courses.id` (restrict, both)
- `student_id` → `students.id` (restrict, both)
- `semester_id` → `semesters.id` (restrict, both)

**Unique constraints:**
- `uuid` (both)
- `(course_id, student_id, semester_id)` composite (both)

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `course_students` →1 `courses` (course_id)
- `course_students` →1 `students` (student_id)
- `course_students` →1 `semesters` (semester_id)
- `course_students` 1→* `attendance_records` (course_student_id)

**Business rules:**
- A student can enrol in the same course only once per semester (composite unique).
- Laravel tracks enrolment status (enrolled/completed/dropped); Flutter does not.
- The student's identity in attendance is obtained through the related course_student record.

---

### lecture_sessions

**Purpose:** Represents a scheduled lecture session for a course, in a specific semester, taught by a specific institution membership (lecturer).

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| course_id | bigint | NO | — | INTEGER | NO | — | FK → courses(id) |
| semester_id | bigint | NO | — | INTEGER | NO | — | FK → semesters(id) |
| institution_membership_id | bigint | NO | — | INTEGER | NO | — | FK → institution_memberships(id) |
| session_number | integer | NO | — | INTEGER | NO | — | |
| start_at | dateTime | YES | — | MISSING | — | — | |
| end_at | dateTime | YES | — | MISSING | — | — | |
| lecture_date | MISSING | — | — | TEXT | NO | — | |
| from_time | MISSING | — | — | TEXT | NO | — | |
| to_time | MISSING | — | — | TEXT | NO | — | |
| duration_minutes | MISSING | — | — | INTEGER | NO | — | |
| week_number | MISSING | — | — | INTEGER | NO | — | |
| status | MISSING | — | — | TEXT | NO | — | |
| started_at | MISSING | — | — | TEXT | YES | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:**
- `course_id` → `courses.id` (restrict, both)
- `semester_id` → `semesters.id` (restrict, both)
- `institution_membership_id` → `institution_memberships.id` (restrict, both)

**Unique constraints:**
- `uuid` (both)
- `(course_id, semester_id, session_number)` composite (both)

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `lecture_sessions` →1 `courses` (course_id)
- `lecture_sessions` →1 `semesters` (semester_id)
- `lecture_sessions` →1 `institution_memberships` (institution_membership_id)
- `lecture_sessions` 1→* `attendance_records` (lecture_session_id)

**Business rules:**
- Session number must be unique per course per semester (composite unique).
- Flutter stores lecture date/time as separate string/integer columns; Laravel uses start_at/end_at dateTimes.
- Flutter adds `week_number`, `duration_minutes`, `status`, `started_at` columns not in Laravel.
- The lecturer is identified via institution_membership, not a separate lecturers table.

---

### attendance_records

**Purpose:** Records successful attendance presence for a course enrolment (course_student) at a lecture session.

| Column | Laravel Type | Nullable | Default | Flutter Type | Nullable | Default | PK/FK/UK |
|--------|-------------|----------|---------|-------------|----------|---------|----------|
| id | bigint | NO | auto-increment | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| uuid | varchar(36) | NO | — | TEXT | NO | — | UK |
| course_student_id | bigint | NO | — | INTEGER | NO | — | FK → course_students(id) |
| lecture_session_id | bigint | NO | — | INTEGER | NO | — | FK → lecture_sessions(id) |
| status | MISSING | — | — | TEXT | NO | — | |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | TEXT | NO | — | |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | REMOVED v6 | — | — | |
| deleted_at | timestamp | YES | — | TEXT | YES | — | |

**Foreign keys:**
- `course_student_id` → `course_students.id` (restrict, both)
- `lecture_session_id` → `lecture_sessions.id` (restrict, both)

**Unique constraints:**
- `uuid` (both)
- `(course_student_id, lecture_session_id)` composite (both)

**Soft deletes:** Yes (both platforms).

**Relationships:**
- `attendance_records` →1 `course_students` (course_student_id)
- `attendance_records` →1 `lecture_sessions` (lecture_session_id)

**Business rules:**
- Attendance represents successful presence only (no participation tracking).
- A student can have at most one attendance record per lecture session (composite unique).
- **Attendance records are immutable after creation.** Once created, an attendance record cannot be edited.
- Incorrect attendance is corrected by soft-deleting the incorrect record (`deleted_at` set).
- A replacement record may be created if necessary.
- Duplicate attendance is prevented by unique constraint on `(course_student_id, lecture_session_id)`.
- **Timestamp design:** `created_at` represents when attendance was recorded (original recording time). `deleted_at` represents soft deletion. No `scanned_at`. No `updated_at` for attendance records.
- Student identity is obtained through course_student → student relationship.

---

## Laravel-Only Tables

### devices

**Purpose:** Device registration and ownership for synchronization. Tracks physical devices that install the Flutter app and link them to users.

**Source:** `attendance_management_system_web/database/migrations/2026_12_04_115019_create_devices_table.php`

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| id | bigint | NO | auto-increment | PK |
| uuid | uuid | NO | — | UK |
| installation_uuid | uuid | NO | — | UK |
| user_id | bigint | NO | — | FK → users.id (cascade on delete) |
| device_name | string | NO | — | |
| platform | varchar(30) | NO | — | |
| app_version | varchar(30) | YES | — | |
| last_seen_at | dateTime | YES | — | |
| revoked_at | dateTime | YES | — | |
| created_at | timestamp | NO | — | |
| updated_at | timestamp | NO | — | |

**Foreign keys:** `user_id` → `users.id` (cascade on delete).

**Unique constraints:** `uuid`, `installation_uuid`.

**Soft deletes:** No.

**Relationships:**
- `devices` →1 `users` (user_id)
- `devices` 1→* `device_sync_states` (device_id)

**Why Laravel-only:** Device registration is a server-side concern for sync authorization. Flutter stores devices locally only as needed for offline operation; no corresponding local table exists.

---

### device_sync_states

**Purpose:** Per-device/institution/scope synchronization checkpoints. Tracks when a device last downloaded/uploaded data for a given scope.

**Source:** `attendance_management_system_web/database/migrations/2026_12_04_115020_create_device_sync_states_table.php`

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| id | bigint | NO | auto-increment | PK |
| uuid | uuid | NO | — | UK |
| device_id | bigint | NO | — | FK → devices.id (cascade on delete) |
| institution_id | bigint | NO | — | FK → institutions.id (restrict) |
| scope_key | varchar(100) | NO | — | |
| academic_session_id | bigint | YES | — | FK → academic_sessions.id (restrict, nullable) |
| last_downloaded_at | dateTime | YES | — | |
| last_uploaded_at | dateTime | YES | — | |
| last_full_sync_at | dateTime | YES | — | |
| created_at | timestamp | NO | — | |
| updated_at | timestamp | NO | — | |

**Foreign keys:**
- `device_id` → `devices.id` (cascade on delete)
- `institution_id` → `institutions.id` (restrict)
- `academic_session_id` → `academic_sessions.id` (restrict, nullable)

**Unique constraints:** `uuid`, `(device_id, institution_id, scope_key)` composite named `device_sync_scope_unique`.

**Soft deletes:** No.

**Relationships:**
- `device_sync_states` →1 `devices` (device_id)
- `device_sync_states` →1 `institutions` (institution_id)
- `device_sync_states` →1 `academic_sessions` (academic_session_id, nullable)

**Why Laravel-only:** Sync state tracking is a server-side concern. Flutter does not implement a sync engine or sync_changes table in the current scope.

---

## Flutter-Only Tables

### auth_tokens

**Purpose:** Local encrypted authentication token storage for offline operation. Stores encrypted tokens and encryption keys securely on the device.

**Source:** `attendance_management_system/lib/features/auth/tables/auth_token_table.dart`

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| id | INTEGER | NO | PRIMARY KEY AUTOINCREMENT | PK |
| encrypted_token | TEXT | NO | — | |
| encryption_key | TEXT | NO | — | |
| created_at | TEXT | NO | — | |
| updated_at | TEXT | NO | — | |

**Foreign keys:** None.

**Unique constraints:** None.

**Soft deletes:** No.

**UUID:** No UUID column.

**Relationships:** None (no foreign keys).

**Why Flutter-only:** Authentication token storage is a local client concern. Laravel handles authentication server-side via personal access tokens (`personal_access_tokens` table, part of Laravel's Sanctum). Flutter stores encrypted tokens locally for offline operation.

---

## Column Type Conventions

| Aspect | Laravel/MySQL | Flutter/SQLite |
|--------|--------------|----------------|
| Primary key | bigint auto-increment | INTEGER PRIMARY KEY AUTOINCREMENT |
| UUID | varchar(36) NOT NULL UNIQUE | TEXT NOT NULL UNIQUE |
| Timestamps | timestamp NOT NULL | TEXT NOT NULL (ISO8601 strings) |
| Soft delete | timestamp NULL | TEXT NULL |
| Boolean | boolean / tinyint(1) | INTEGER (0/1) |
| Enum | MySQL ENUM type | TEXT (string values) |
| Date | date | TEXT (ISO8601) |
| DateTime | datetime | TEXT (ISO8601) |
| Integer | integer | INTEGER |
| String/varchar | varchar / string | TEXT |
| Text | text | TEXT |

**Note:** SQLite uses dynamic typing; column type declarations are affinity hints. All TEXT columns in Flutter can technically store any type, but the Dart models enforce string/date parsing at the application level.

---

## Summary of All Tables

### Shared domain (14 tables, both platforms)
institutions, users, institution_memberships, faculties, departments, academic_programs, academic_sessions, semesters, levels, students, courses, course_students, lecture_sessions, attendance_records

### Laravel-only (2 tables)
devices, device_sync_states

### Flutter-only (1 table)
auth_tokens

### Total discovered: 17 tables

No application code, migrations, models, or database schemas were modified during this documentation task.