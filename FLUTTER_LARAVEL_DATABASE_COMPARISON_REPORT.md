# UNIATTEND — FLUTTER vs LARAVEL DATABASE COMPARISON REPORT

**Project:** UniAttend
**Flutter repo:** `/home/adili-abbakar/Projects/UniAttend/attendance_management_system`
**Laravel repo:** `/home/adili-abbakar/Projects/UniAttend/attendance_management_system_web`
**Date:** 2026-12-07
**Auditor:** Kilo
**Scope:** Inspection only — no application code, models, migrations, or schemas modified.

---

## 1. Flutter Database (SQLite)

### 1.1 Engine and Connection

- **Engine:** SQLite (embedded, file-based)
- **Plugin:** `sqflite: ^2.4.2` + `sqflite_common_ffi: ^2.3.7+1` (desktop FFI)
- **Database file:** `attendance_management.db`
- **Connection:** Singleton `DatabaseService` (private constructor, cached static `_database`)
- **Version:** 3 (hardcoded integer)
- **`onConfigure`:** `PRAGMA foreign_keys = ON`
- **`onCreate`:** 7 tables in dependency order
- **`onUpgrade`:** Two version blocks (`oldVersion < 3`, `oldVersion < 2`)
- **Startup:** `main.dart` blocks on `DatabaseService.instance.database` before `runApp()`

### 1.2 Table Inventory (7 tables)

| # | Table | DDL File | Purpose |
|---|-------|----------|---------|
| 1 | `levels` | `lib/features/levels/tables/level_table.dart` | Academic levels |
| 2 | `academic_sessions` | `lib/features/academic_session/tables/academic_session_table.dart` | Academic sessions |
| 3 | `courses` | `lib/features/courses/tables/course_table.dart` | Courses |
| 4 | `students` | `lib/features/students/tables/student_table.dart` | Student records |
| 5 | `course_students` | `lib/features/courses/enrollments/tables/course_student_table.dart` | Junction: enrolments |
| 6 | `lecture_sessions` | `lib/features/attendance/lecture_session/tables/lecture_session_table.dart` | Individual lectures |
| 7 | `attendance_records` | `lib/features/attendance/attendance/tables/attendance_record_table.dart` | Attendance marks |

### 1.3 Detailed Schemas

#### `levels`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | INTEGER | NO | AUTOINCREMENT | YES | — | — | (PK auto-index) |
| name | TEXT | NO | — | — | YES | — | — |
| created_at | TEXT | NO | — | — | — | — | — |
| updated_at | TEXT | NO | — | — | — | — | — |

- **UUID:** No
- **deleted_at:** No
- **Model:** `Level` (`lib/features/levels/models/level.dart`)

#### `academic_sessions`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | INTEGER | NO | AUTOINCREMENT | YES | — | — | (PK auto-index) |
| name | TEXT | NO | — | — | YES | — | — |
| created_at | TEXT | NO | — | — | — | — | — |
| updated_at | TEXT | NO | — | — | — | — | — |

- **UUID:** No
- **deleted_at:** No
- **Model:** `AcademicSession` (`lib/features/academic_session/models/academic_session.dart`)

#### `courses`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | INTEGER | NO | AUTOINCREMENT | YES | — | — | (PK auto-index) |
| code | TEXT | NO | — | — | YES (composite) | — | — |
| title | TEXT | NO | — | — | — | — | — |
| level_id | INTEGER | NO | — | — | — | `levels(id)` | — |
| semester | INTEGER | NO | — | — | — | — | — |
| academic_session_id | INTEGER | NO | — | — | — | `academic_sessions(id)` | — |
| is_active | INTEGER | NO | 1 | — | — | — | — |
| created_at | TEXT | NO | — | — | — | — | — |
| updated_at | TEXT | NO | — | — | — | — | — |

- **FKs:** `level_id → levels(id)` ON UPDATE CASCADE, ON DELETE RESTRICT; `academic_session_id → academic_sessions(id)` ON UPDATE CASCADE, ON DELETE RESTRICT
- **Unique:** `(code, level_id, semester, academic_session_id)`
- **UUID:** No
- **deleted_at:** No
- **Model:** `Course` (`lib/features/courses/models/course.dart`)

#### `students`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | INTEGER | NO | AUTOINCREMENT | YES | — | — | (PK auto-index) |
| admission_number | TEXT | NO | — | — | YES | — | — |
| full_name | TEXT | NO | — | — | — | — | — |
| created_at | TEXT | NO | — | — | — | — | — |
| updated_at | TEXT | NO | — | — | — | — | — |

- **UUID:** No
- **deleted_at:** No
- **Model:** `Student` (`lib/features/students/models/student.dart`)

#### `course_students` (junction)

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | INTEGER | NO | AUTOINCREMENT | YES | — | — | (PK auto-index) |
| course_id | INTEGER | NO | — | — | — | `courses(id)` | — |
| student_id | INTEGER | NO | — | — | — | `students(id)` | — |
| created_at | TEXT | NO | — | — | — | — | — |

- **FKs:** `course_id → courses(id)` ON DELETE CASCADE; `student_id → students(id)` ON DELETE CASCADE
- **Unique:** `(course_id, student_id)`
- **UUID:** No
- **deleted_at:** No
- **Model:** `CourseStudent` (`lib/features/courses/enrollments/models/course_student.dart`)

#### `lecture_sessions`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | INTEGER | NO | AUTOINCREMENT | YES | — | — | (PK auto-index) |
| course_id | INTEGER | NO | — | — | — | `courses(id)` | — |
| session_number | INTEGER | NO | — | — | — | — | — |
| week_number | INTEGER | NO | — | — | — | — | — |
| lecture_date | TEXT | NO | — | — | — | — | — |
| from_time | TEXT | NO | — | — | — | — | — |
| to_time | TEXT | NO | — | — | — | — | — |
| duration_minutes | INTEGER | NO | — | — | — | — | — |
| status | TEXT | NO | 'scheduled' | — | — | — | — |
| created_at | TEXT | NO | — | — | — | — | — |
| updated_at | TEXT | NO | — | — | — | — | — |
| started_at | TEXT | YES | — | — | — | — | — |

- **FKs:** `course_id → courses(id)` ON UPDATE CASCADE, ON DELETE RESTRICT
- **Unique:** `(course_id, session_number)`
- **UUID:** No
- **deleted_at:** No
- **Model:** `LectureSession` (`lib/features/attendance/lecture_session/models/lecture_session.dart`)

#### `attendance_records`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | INTEGER | NO | AUTOINCREMENT | YES | — | — | (PK auto-index) |
| lecture_session_id | INTEGER | NO | — | — | — | `lecture_sessions(id)` | — |
| student_id | INTEGER | NO | — | — | — | `students(id)` | — |
| status | TEXT | NO | 'present' | — | — | — | — |
| created_at | TEXT | NO | — | — | — | — | — |

- **FKs:** `lecture_session_id → lecture_sessions(id)` ON UPDATE CASCADE, ON DELETE CASCADE; `student_id → students(id)` ON UPDATE CASCADE, ON DELETE RESTRICT
- **Unique:** `(lecture_session_id, student_id)`
- **UUID:** No
- **created_at:** No
- **updated_at:** No
- **deleted_at:** No
- **Model:** `AttendanceRecord` (`lib/features/attendance/attendance/models/attention_record.dart`)

### 1.4 UUID / Timestamp / Soft-Delete Summary

| Table | UUID | created_at | updated_at | deleted_at |
|-------|------|------------|------------|------------|
| levels | No | Yes | Yes | No |
| academic_sessions | No | Yes | Yes | No |
| courses | No | Yes | Yes | No |
| students | No | Yes | Yes | No |
| course_students | No | Yes | No | No |
| lecture_sessions | No | Yes | Yes | Yes (started_at) |
| attendance_records | No | No | No | No |

### 1.5 Dart Models

| Table | Model File | Model Class |
|-------|-----------|-------------|
| levels | `lib/features/levels/models/level.dart` | `Level` |
| academic_sessions | `lib/features/academic_session/models/academic_session.dart` | `AcademicSession` |
| courses | `lib/features/courses/models/course.dart` | `Course` |
| students | `lib/features/students/models/student.dart` | `Student` |
| course_students | `lib/features/courses/enrollments/models/course_student.dart` | `CourseStudent` |
| lecture_sessions | `lib/features/attendance/lecture_session/models/lecture_session.dart` | `LectureSession` |
| attendance_records | `lib/features/attendance/attendance/models/attention_record.dart` | `AttendanceRecord` |

---

## 2. Laravel Database (MySQL)

### 2.1 Engine and Connection

- **Engine:** MySQL
- **Migration framework:** Laravel migrations (PHP)
- **Connection:** MySQL via Eloquent ORM
- **Versioning:** Migration files (timestamped, 19 total)
- **Database name:** `uniattend` (MySQL)

### 2.2 Table Inventory (14 domain + 2 device + 4 framework = 20 tables)

#### Domain tables (14)

| # | Table | Migration File | Purpose |
|---|-------|---------------|---------|
| 1 | `institutions` | 2026_12_02_175020 | Institution records |
| 2 | `users` | 0001_01_01_000000 | Platform users |
| 3 | `institution_memberships` | 2026_12_02_175033 | User↔institution junction |
| 4 | `faculties` | 2026_12_03_144656 | Academic faculties |
| 5 | `departments` | 2026_12_03_145138 | Academic departments |
| 6 | `academic_programs` | 2026_12_03_145456 | Academic programs |
| 7 | `academic_sessions` | 2026_12_03_150350 | Academic sessions |
| 8 | `semesters` | 2026_12_03_150552 | Semesters |
| 9 | `levels` | 2026_12_03_150821 | Academic levels |
| 10 | `students` | 2026_12_03_151134 | Student records |
| 11 | `courses` | 2026_12_03_151503 | Courses |
| 12 | `course_students` | 2026_12_03_151959 | Junction: enrolments |
| 13 | `lecture_sessions` | 2026_12_03_152346 | Lecture sessions |
| 14 | `attendance_records` | 2026_12_03_152811 | Attendance marks |

#### Device tables (2)

| # | Table | Migration File | Purpose |
|---|-------|---------------|---------|
| 15 | `devices` | 2026_12_04_115019 | Device registration |
| 16 | `device_sync_states` | 2026_12_04_115020 | Sync checkpoints |

#### Framework tables (4)

| # | Table | Purpose |
|---|-------|---------|
| 17 | `cache` | Laravel cache |
| 18 | `jobs` | Queue jobs |
| 19 | `personal_access_tokens` | Sanctum tokens |
| 20 | `password_reset_tokens` | Password reset |
| 21 | `sessions` | Session storage |

### 2.3 Detailed Schemas

#### `institutions`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| name | VARCHAR | NO | — | — | — | — | — |
| type | ENUM | NO | — | — | — | — | — |
| email | VARCHAR | YES | — | — | YES | — | unique |
| phone | VARCHAR | YES | — | — | YES | — | unique |
| state | VARCHAR | YES | — | — | — | — | — |
| country | VARCHAR | YES | — | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| address | TEXT | YES | — | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **UUID:** Yes (`uuid` VARCHAR(36) unique)
- **Timestamps:** Yes (`created_at`, `updated_at`)
- **Soft delete:** Yes (`deleted_at`)
- **Model:** `Institution` (`app/Models/Institution.php`)

#### `users`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| name | VARCHAR | NO | — | — | — | — | — |
| email | VARCHAR | NO | — | — | YES | — | unique |
| email_verified_at | TIMESTAMP | YES | — | — | — | — | — |
| password | VARCHAR | NO | — | — | — | — | — |
| is_super_user | BOOLEAN | NO | false | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| remember_token | VARCHAR | YES | — | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `User` (`app/Models/User.php`)

#### `institution_memberships`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| user_id | BIGINT | NO | — | — | — | `users(id)` RESTRICT | — |
| institution_id | BIGINT | NO | — | — | — | `institutions(id)` RESTRICT | — |
| role | ENUM | NO | 'lecturer' | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| joined_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(user_id, institution_id)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `InstitutionMembership` (`app/Models/InstitutionMembership.php`)

#### `faculties`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| institution_id | BIGINT | NO | — | — | — | `institutions(id)` RESTRICT | — |
| name | VARCHAR | NO | — | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(institution_id, name)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `Faculty` (`app/Models/Faculty.php`)

#### `departments`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| faculty_id | BIGINT | NO | — | — | — | `faculties(id)` RESTRICT | — |
| name | VARCHAR | NO | — | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(faculty_id, name)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `Department` (`app/Models/Department.php`)

#### `academic_programs`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| department_id | BIGINT | NO | — | — | — | `departments(id)` RESTRICT | — |
| name | VARCHAR | NO | — | — | — | — | — |
| duration | INTEGER | NO | 4 | — | — | — | — |
| qualification_level | ENUM | NO | 'undergraduate' | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(department_id, name)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `AcademicProgram` (`app/Models/AcademicProgram.php`)

#### `academic_sessions`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| institution_id | BIGINT | NO | — | — | — | `institutions(id)` RESTRICT | — |
| name | VARCHAR | NO | — | — | — | — | — |
| start_date | DATE | YES | — | — | — | — | — |
| end_date | DATE | YES | — | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(institution_id, name)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `AcademicSession` (`app/Models/AcademicSession.php`)

#### `semesters`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| academic_session_id | BIGINT | NO | — | — | — | `academic_sessions(id)` RESTRICT | — |
| name | VARCHAR | NO | — | — | — | — | — |
| start_date | DATE | YES | — | — | — | — | — |
| end_date | DATE | YES | — | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `Semester` (`app/Models/Semester.php`)

#### `levels`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| academic_program_id | BIGINT | NO | — | — | — | `academic_programs(id)` RESTRICT | — |
| name | VARCHAR | NO | — | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(academic_program_id, name)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `Level` (`app/Models/Level.php`)

#### `students`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| academic_program_id | BIGINT | NO | — | — | — | `academic_programs(id)` RESTRICT | — |
| institution_id | BIGINT | NO | — | — | — | `institutions(id)` RESTRICT | — |
| admission_session_id | BIGINT | YES | — | — | — | `academic_sessions(id)` SET NULL | — |
| name | VARCHAR | NO | — | — | — | — | — |
| admission_number | VARCHAR | YES | — | — | — | — | — |
| email | VARCHAR | YES | — | — | — | — | — |
| phone | VARCHAR | YES | — | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(institution_id, admission_number)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `Student` (`app/Models/Student.php`)

#### `courses`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| level_id | BIGINT | NO | — | — | — | `levels(id)` RESTRICT | — |
| title | VARCHAR | NO | — | — | — | — | — |
| code | VARCHAR | NO | — | — | YES | — | unique |
| units | INTEGER | NO | 3 | — | — | — | — |
| status | ENUM | NO | 'active' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `Course` (`app/Models/Course.php`)

#### `course_students`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| course_id | BIGINT | NO | — | — | — | `courses(id)` RESTRICT | — |
| student_id | BIGINT | NO | — | — | — | `students(id)` RESTRICT | — |
| semester_id | BIGINT | NO | — | — | — | `semesters(id)` RESTRICT | — |
| status | ENUM | NO | 'enrolled' | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(course_id, student_id, semester_id)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `CourseStudent` (`app/Models/CourseStudent.php`)

#### `lecture_sessions`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| course_id | BIGINT | NO | — | — | — | `courses(id)` RESTRICT | — |
| semester_id | BIGINT | NO | — | — | — | `semesters(id)` RESTRICT | — |
| institution_membership_id | BIGINT | NO | — | — | — | `institution_memberships(id)` RESTRICT | — |
| session_number | INTEGER | NO | — | — | — | — | — |
| start_at | DATETIME | YES | — | — | — | — | — |
| end_at | DATETIME | YES | — | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(course_id, semester_id, session_number)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `LectureSession` (`app/Models/LectureSession.php`)

#### `attendance_records`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | VARCHAR(36) | NO | — | — | YES | — | unique |
| course_student_id | BIGINT | NO | — | — | — | `course_students(id)` RESTRICT | — |
| lecture_session_id | BIGINT | NO | — | — | — | `lecture_sessions(id)` RESTRICT | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |
| deleted_at | TIMESTAMP | YES | — | — | — | — | soft delete |

- **Unique:** `(course_student_id, lecture_session_id)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** Yes
- **Model:** `AttendanceRecord` (`app/Models/AttendanceRecord.php`)

#### `devices`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | UUID | NO | — | — | YES | — | unique |
| installation_uuid | UUID | NO | — | — | YES | — | unique |
| user_id | BIGINT | NO | — | — | — | `users(id)` CASCADE | — |
| device_name | VARCHAR | NO | — | — | — | — | — |
| platform | VARCHAR(30) | NO | — | — | — | — | — |
| app_version | VARCHAR(30) | YES | — | — | — | — | — |
| last_seen_at | DATETIME | YES | — | — | — | — | — |
| revoked_at | DATETIME | YES | — | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |

- **UUID:** Yes (`uuid`, `installation_uuid`)
- **Timestamps:** Yes
- **Soft delete:** No (not in migration)
- **Model:** `Device` (`app/Models/Device.php`)

#### `device_sync_states`

| Column | Type | Nullable | Default | PK | Unique | FK | Index |
|--------|------|----------|---------|----|--------|----|-------|
| id | BIGINT (autoincrement) | NO | — | YES | — | — | PK |
| uuid | UUID | NO | — | — | YES | — | unique |
| device_id | BIGINT | NO | — | — | — | `devices(id)` CASCADE | — |
| institution_id | BIGINT | NO | — | — | — | `institutions(id)` RESTRICT | — |
| scope_key | VARCHAR(100) | NO | — | — | — | — | — |
| academic_session_id | BIGINT | YES | — | — | — | `academic_sessions(id)` RESTRICT | — |
| last_downloaded_at | DATETIME | YES | — | — | — | — | — |
| last_uploaded_at | DATETIME | YES | — | — | — | — | — |
| last_full_sync_at | DATETIME | YES | — | — | — | — | — |
| created_at | TIMESTAMP | NO | — | — | — | — | — |
| updated_at | TIMESTAMP | NO | — | — | — | — | — |

- **Unique:** `(device_id, institution_id, scope_key)`
- **UUID:** Yes
- **Timestamps:** Yes
- **Soft delete:** No
- **Model:** `DeviceSyncState` (`app/Models/DeviceSyncState.php`)

### 2.4 UUID / Timestamp / Soft-Delete Summary (Laravel)

| Table | UUID | created_at | updated_at | deleted_at |
|-------|------|------------|------------|------------|
| institutions | Yes | Yes | Yes | Yes |
| users | Yes | Yes | Yes | Yes |
| institution_memberships | Yes | Yes | Yes | Yes |
| faculties | Yes | Yes | Yes | Yes |
| departments | Yes | Yes | Yes | Yes |
| academic_programs | Yes | Yes | Yes | Yes |
| academic_sessions | Yes | Yes | Yes | Yes |
| semesters | Yes | Yes | Yes | Yes |
| levels | Yes | Yes | Yes | Yes |
| students | Yes | Yes | Yes | Yes |
| courses | Yes | Yes | Yes | Yes |
| course_students | Yes | Yes | Yes | Yes |
| lecture_sessions | Yes | Yes | Yes | Yes |
| attendance_records | Yes | Yes | Yes | Yes |
| devices | Yes | Yes | Yes | No |
| device_sync_states | Yes | Yes | Yes | No |

### 2.5 Eloquent Models

| Table | Model File | Model Class | SoftDeletes | HasUuid |
|-------|-----------|-------------|-------------|---------|
| institutions | `app/Models/Institution.php` | `Institution` | Yes | Yes |
| users | `app/Models/User.php` | `User` | Yes | Yes |
| institution_memberships | `app/Models/InstitutionMembership.php` | `InstitutionMembership` | Yes | Yes |
| faculties | `app/Models/Faculty.php` | `Faculty` | Yes | Yes |
| departments | `app/Models/Department.php` | `Department` | Yes | Yes |
| academic_programs | `app/Models/AcademicProgram.php` | `AcademicProgram` | Yes | Yes |
| academic_sessions | `app/Models/AcademicSession.php` | `AcademicSession` | Yes | Yes |
| semesters | `app/Models/Semester.php` | `Semester` | Yes | Yes |
| levels | `app/Models/Level.php` | `Level` | Yes | Yes |
| students | `app/Models/Student.php` | `Student` | Yes | Yes |
| courses | `app/Models/Course.php` | `Course` | Yes | Yes |
| course_students | `app/Models/CourseStudent.php` | `CourseStudent` | Yes | Yes |
| lecture_sessions | `app/Models/LectureSession.php` | `LectureSession` | Yes | Yes |
| attendance_records | `app/Models/AttendanceRecord.php` | `AttendanceRecord` | Yes | Yes |
| devices | `app/Models/Device.php` | `Device` | No | Yes |
| device_sync_states | `app/Models/DeviceSyncState.php` | `DeviceSyncState` | No | Yes |

---

## 3. Table-by-Table Comparison

### 3.1 `levels`

| Aspect | Flutter | Laravel | Difference | Classification |
|--------|---------|---------|------------|----------------|
| Primary key | `id INTEGER AUTOINCREMENT` | `id BIGINT autoincrement` + `uuid VARCHAR(36)` | Laravel has UUID | **Requires attention** — Flutter needs UUID |
| Name | `name TEXT NOT NULL UNIQUE` | `name VARCHAR` (unique with `academic_program_id`) | Laravel scoped uniqueness | Intentional (Laravel multi-institution) |
| Institution scope | None | `academic_program_id → academic_programs → ... → institution` | Flutter missing institution chain | **Requires attention** |
| Status | None | `status ENUM` | Laravel has status | **Requires attention** |
| UUID | No | Yes | Missing in Flutter | **Requires attention** |
| Timestamps | `created_at`, `updated_at` | `created_at`, `updated_at` | Match | Intentional |
| Soft delete | No | `deleted_at` | Missing in Flutter | **Requires attention** |
| FKs | None | `academic_program_id → academic_programs` (RESTRICT) | Flutter missing FK | **Requires attention** |

### 3.2 `academic_sessions`

| Aspect | Flutter | Laravel | Difference | Classification |
|--------|---------|---------|------------|----------------|
| Primary key | `id INTEGER AUTOINCREMENT` | `id BIGINT autoincrement` + `uuid VARCHAR(36)` | Laravel has UUID | **Requires attention** |
| Name | `name TEXT NOT NULL UNIQUE` | `name VARCHAR` (unique with `institution_id`) | Laravel scoped uniqueness | Intentional |
| Institution scope | None | `institution_id → institutions` (RESTRICT) | Flutter missing | **Requires attention** |
| Start/end dates | None | `start_date DATE`, `end_date DATE` | Laravel has dates | **Requires attention** |
| Status | None | `status ENUM` | Laravel has status | **Requires attention** |
| UUID | No | Yes | Missing in Flutter | **Requires attention** |
| Timestamps | `created_at`, `updated_at` | `created_at`, `updated_at` | Match | Intentional |
| Soft delete | No | `deleted_at` | Missing in Flutter | **Requires attention** |

### 3.3 `courses`

| Aspect | Flutter | Laravel | Difference | Classification |
|--------|---------|---------|------------|----------------|
| Primary key | `id INTEGER AUTOINCREMENT` | `id BIGINT autoincrement` + `uuid VARCHAR(36)` | Laravel has UUID | **Requires attention** |
| Code | `code TEXT NOT NULL` (composite unique) | `code VARCHAR NOT NULL` (globally unique) | Laravel globally unique | Intentional (Laravel has institution scoping via level) |
| Title | `title TEXT NOT NULL` | `title VARCHAR NOT NULL` | Type difference only | Intentional |
| Level | `level_id → levels(id)` | `level_id → levels(id)` RESTRICT | Flutter has ON UPDATE CASCADE, ON DELETE RESTRICT | Intentional |
| Session | `academic_session_id → academic_sessions(id)` | Not direct — via `level → academic_program → department → faculty → institution` | Laravel uses program chain | **Requires attention** — Flutter's course→session FK differs from Laravel's course→level→program chain |
| Semester | `semester INTEGER NOT NULL` | `semester_id → semesters(id)` | Laravel uses separate `semesters` table | **Requires attention** — Flutter should use `semester_id` FK |
| Units | None | `units INTEGER DEFAULT 3` | Laravel has units | **Requires attention** |
| Status | `is_active INTEGER DEFAULT 1` | `status ENUM` | Different representation | **Requires attention** — align with enum |
| UUID | No | Yes | Missing in Flutter | **Requires attention** |
| Timestamps | `created_at`, `updated_at` | `created_at`, `updated_at` | Match | Intentional |
| Soft delete | No | `deleted_at` | Missing in Flutter | **Requires attention** |

### 3.4 `students`

| Aspect | Flutter | Laravel | Difference | Classification |
|--------|---------|---------|------------|----------------|
| Primary key | `id INTEGER AUTOINCREMENT` | `id BIGINT autoincrement` + `uuid VARCHAR(36)` | Laravel has UUID | **Requires attention** |
| Name | `full_name TEXT NOT NULL` | `name VARCHAR` | Different column name | **Requires attention** — align column name |
| Admission number | `admission_number TEXT NOT NULL` (UNIQUE) | `admission_number VARCHAR` (nullable, unique with institution) | Laravel nullable + scoped | **Requires attention** |
| Email | None | `email VARCHAR` (nullable) | Laravel has email | **Requires attention** |
| Phone | None | `phone VARCHAR` (nullable) | Laravel has phone | **Requires attention** |
| Academic program | None | `academic_program_id → academic_programs` (RESTRICT) | Flutter missing program chain | **Requires attention** |
| Institution | None | `institution_id → institutions` (RESTRICT) | Flutter missing institution | **Requires attention** |
| Admission session | None | `admission_session_id → academic_sessions` (SET NULL) | Flutter missing | **Requires attention** |
| Status | None | `status ENUM` | Laravel has status | **Requires attention** |
| UUID | No | Yes | Missing in Flutter | **Requires attention** |
| Timestamps | `created_at`, `updated_at` | `created_at`, `updated_at` | Match | Intentional |
| Soft delete | No | `deleted_at` | Missing in Flutter | **Requires attention** |

### 3.5 `course_students` (junction)

| Aspect | Flutter | Laravel | Difference | Classification |
|--------|---------|---------|------------|----------------|
| Primary key | `id INTEGER AUTOINCREMENT` | `id BIGINT autoincrement` + `uuid VARCHAR(36)` | Laravel has UUID | **Requires attention** |
| Course | `course_id → courses` CASCADE | `course_id → courses` RESTRICT | Flutter CASCADE, Laravel RESTRICT | **Requires attention** |
| Student | `student_id → students` CASCADE | `student_id → students` RESTRICT | Flutter CASCADE, Laravel RESTRICT | **Requires attention** |
| Semester | None (Flutter uses `semester` INT on courses) | `semester_id → semesters` RESTRICT | Laravel uses semester table | **Requires attention** |
| Status | None | `status ENUM` (enrolled/completed/dropped) | Laravel has status | **Requires attention** |
| Unique | `(course_id, student_id)` | `(course_id, student_id, semester_id)` | Laravel includes semester | **Requires attention** |
| UUID | No | Yes | Missing in Flutter | **Requires attention** |
| Timestamps | `created_at` only | `created_at`, `updated_at` | Flutter missing `updated_at` | **Requires attention** |
| Soft delete | No | `deleted_at` | Missing in Flutter | **Requires attention** |

### 3.6 `lecture_sessions`

| Aspect | Flutter | Laravel | Difference | Classification |
|--------|---------|---------|------------|----------------|
| Primary key | `id INTEGER AUTOINCREMENT` | `id BIGINT autoincrement` + `uuid VARCHAR(36)` | Laravel has UUID | **Requires attention** |
| Course | `course_id → courses` RESTRICT | `course_id → courses` RESTRICT | Match | Intentional |
| Semester | None (Flutter uses `semester` INT on courses) | `semester_id → semesters` RESTRICT | Laravel uses semester table | **Requires attention** |
| Institution membership | None | `institution_membership_id → institution_memberships` RESTRICT | Laravel tracks lecturer | **Requires attention** |
| Session number | `session_number INTEGER NOT NULL` | `session_number INTEGER` | Laravel nullable | Intentional |
| Week number | `week_number INTEGER NOT NULL` | None | Flutter has week_number | Intentional (extra Flutter field) |
| Lecture date | `lecture_date TEXT NOT NULL` | `start_at DATETIME` nullable | Laravel uses start_at/end_at | **Requires attention** — align field names |
| From time | `from_time TEXT NOT NULL` | `start_at DATETIME` | Laravel uses datetime | **Requires attention** |
| To time | `to_time TEXT NOT NULL` | `end_at DATETIME` | Laravel uses datetime | **Requires attention** |
| Duration | `duration_minutes INTEGER NOT NULL` | None | Flutter has duration | Intentional (extra Flutter field) |
| Status | `status TEXT DEFAULT 'scheduled'` | None (no status column) | Laravel has no status on lecture_sessions | **Requires attention** — Laravel may add this |
| Started at | `started_at TEXT` (nullable) | None | Flutter has started_at | Intentional (extra Flutter field) |
| UUID | No | Yes | Missing in Flutter | **Requires attention** |
| Timestamps | `created_at`, `updated_at` | `created_at`, `updated_at` | Match | Intentional |
| Soft delete | No | `deleted_at` | Missing in Flutter | **Requires attention** |

### 3.7 `attendance_records`

| Aspect | Flutter | Laravel | Difference | Classification |
|--------|---------|---------|------------|----------------|
| Primary key | `id INTEGER AUTOINCREMENT` | `id BIGINT autoincrement` + `uuid VARCHAR(36)` | Laravel has UUID | **Requires attention** |
| Student | `student_id → students` RESTRICT | `course_student_id → course_students` RESTRICT | Laravel links to course_student, not student | **Requires attention** — fundamental relationship change |
| Lecture session | `lecture_session_id → lecture_sessions` CASCADE | `lecture_session_id → lecture_sessions` RESTRICT | Flutter CASCADE, Laravel RESTRICT | **Requires attention** |
| Status | `status TEXT DEFAULT 'present'` | None (no status column) | Laravel has no status | **Requires attention** — Laravel may add this |
| Recorded at | `created_at TEXT NOT NULL` | None (no scanned_at) | Laravel has no scanned_at | **Aligned** — both use created_at for recording time |
| Timestamps | None (no `created_at`/`updated_at`) | `created_at`, `updated_at` | Flutter missing timestamps | **Requires attention** |
| UUID | No | Yes | Missing in Flutter | **Requires attention** |
| Soft delete | No | `deleted_at` | Missing in Flutter | **Requires attention** |

### 3.8 Flutter-Only Tables

None. All 7 Flutter tables have corresponding Laravel tables:
- `levels` → Laravel `levels` (with different FK chain)
- `academic_sessions` → Laravel `academic_sessions`
- `courses` → Laravel `courses`
- `students` → Laravel `students`
- `course_students` → Laravel `course_students`
- `lecture_sessions` → Laravel `lecture_sessions`
- `attendance_records` → Laravel `attendance_records`

### 3.9 Laravel-Only Tables

| Table | Purpose | Flutter equivalent |
|-------|---------|-------------------|
| `institutions` | Multi-tenancy root | None |
| `users` | Platform users | None |
| `institution_memberships` | User↔institution junction | None |
| `faculties` | Academic unit | None |
| `departments` | Academic unit | None |
| `academic_programs` | Academic program | None |
| `semesters` | Semester records | `semester` INTEGER column on `courses` |
| `devices` | Device registration | None |
| `device_sync_states` | Sync checkpoints | None |

---

## 4. Synchronization Readiness

### 4.1 UUIDs and Cross-Database Relationships

**Current state — Flutter:**
- All 7 tables use `INTEGER PRIMARY KEY AUTOINCREMENT` (local IDs only)
- No UUID or `server_id` column exists
- No cross-database relationship mapping

**Current state — Laravel:**
- All 14 domain models use `HasUuid` trait (UUID VARCHAR(36) column)
- `devices` and `device_sync_states` use `uuid()` column type
- UUIDs enable client-server record mapping

**Gap:** Flutter has no mechanism to map local records to server records. Local AUTOINCREMENT IDs will collide with MySQL IDs during sync.

### 4.2 Created and Updated Timestamps

**Current state — Flutter:**
- `created_at` and `updated_at` exist on 6 of 7 tables
- `attendance_records` has `created_at` and `deleted_at` only (immutable design; no `scanned_at`, no `updated_at`)
- Timestamps stored as local `DateTime.toIso8601String()` (no UTC normalization)
- No `deleted_at` on any table

**Current state — Laravel:**
- All 14 domain + 2 device tables have `created_at` and `updated_at`
- All 14 domain tables have `deleted_at` (soft deletes)
- Timestamps use MySQL `TIMESTAMP` (UTC by default)

**Gap:** `attendance_records` missing timestamps. No UTC normalization. No soft-delete tracking.

### 4.3 Soft Deletion

**Current state — Flutter:** None. All deletions are permanent. No `deleted_at` column on any table.

**Current state — Laravel:** All 14 domain models use `SoftDeletes` trait. `deleted_at` column on all domain tables. Policies enforce `restore()` and `forceDelete()`.

**Gap:** Flutter cannot track deleted records for sync propagation. No restore capability.

### 4.4 Foreign-Key Relationships

**Current state — Flutter:**
- FKs enforced via `PRAGMA foreign_keys = ON`
- Mixed behavior: `CASCADE` on `course_students` and `attendance_records.lecture_session_id`, `RESTRICT` elsewhere
- FK references in `course_student_table.dart` use bare string literals (`REFERENCES courses(id)`) instead of table constants

**Current state — Laravel:**
- `restrictOnDelete()` on ALL domain FKs
- `cascadeOnDelete()` only on `devices.user_id` and `device_sync_states.device_id`
- `setNullOnDelete()` on `students.admission_session_id`

**Gap:** Flutter uses CASCADE on some FKs where Laravel uses RESTRICT. Deleting a parent in Flutter silently removes children; Laravel prevents deletion.

### 4.5 Local Outbox Requirements

**Current state — Flutter:** No outbox table exists. No change-tracking mechanism.

**Required for sync:**
- An outbox table to queue local changes (CREATE/UPDATE/DELETE) for upload to Laravel
- Each outbox entry needs: entity type, local ID, server ID (after sync), operation type, payload, timestamp, status
- Flutter has `shared_preferences` (suitable for token storage) but no outbox implementation

### 4.6 Local Synchronization Checkpoints

**Current state — Flutter:** No checkpoint table exists. No sync tracking.

**Current state — Laravel:** `device_sync_states` table with `last_downloaded_at`, `last_uploaded_at`, `last_full_sync_at` per device+institution+scope.

**Gap:** Flutter has no mechanism to track sync progress. Cannot implement incremental sync without checkpoints.

### 4.7 Device Identity and Registration

**Current state — Flutter:** No device table. No device registration. No device identity.

**Current state — Laravel:** `devices` table with `uuid`, `installation_uuid`, `user_id`, `platform`, `device_name`, `app_version`, `last_seen_at`, `revoked_at`. `DevicePolicy` enforces user ownership.

**Gap:** Flutter has no device identity for multi-device sync.

### 4.8 Session-Scoped Synchronization

**Current state — Flutter:** No session-scoped sync. No concept of academic session filtering for sync.

**Current state — Laravel:** `device_sync_states` has `academic_session_id` (nullable) for scoping sync to a specific academic session.

**Gap:** Flutter cannot scope sync to a specific academic session.

---

## 5. Migration Strategy

### 5.1 Current Flutter Database Version

- **Version:** 3 (hardcoded in `DatabaseService`)
- **Migration handler:** `_onUpgrade(Database db, int oldVersion, int newVersion)` with two `if` blocks:
  - `oldVersion < 3`: `DROP TABLE IF EXISTS users`
  - `oldVersion < 2`: v1→v2 migration (restructure `students`, `course_students`, `attendance_records` using temp tables — data-preserving)

### 5.2 Existing Migration Sequence

| Version | Change | Data Impact |
|---------|--------|-------------|
| 1 → 2 | Restructure `students`, `course_students`, `attendance_records` (temp table backup/restore) | Data-preserving (verified by errata) |
| 2 → 3 | `DROP TABLE IF EXISTS users` | No-op (users never created in this schema) |

### 5.3 How New Columns and Tables Can Be Introduced

- Increment `version` in `DatabaseService` (e.g., to 4)
- Add new `if (oldVersion < 4)` block in `_onUpgrade`
- Use `ALTER TABLE ... ADD COLUMN` for new columns (nullable or with defaults)
- Use `CREATE TABLE IF NOT EXISTS` for new tables
- Wrap migration in `db.transaction()` for atomicity (currently NOT done — risk of partial migration)

### 5.4 How Existing Records Will Be Preserved

- Existing rows remain untouched for column additions (nullable columns get NULL)
- New tables are created empty; data must be backfilled by app logic
- `institution_id` backfill requires knowing which institution legacy data belongs to (business decision needed)

### 5.5 Migration Risks

1. **Not transaction-wrapped:** Each `db.execute()` autocommits independently. A failure mid-migration leaves a partially migrated database.
2. **No `onDowngrade`:** Downgrading the app version may leave an incompatible schema.
3. **Hardcoded version 3:** No migration framework — version must be manually incremented.
4. **Legacy `users` DROP:** `DROP TABLE IF EXISTS users` runs when `oldVersion < 3` but `users` is never created. Harmless but confusing.
5. **No production DB version data:** Cannot determine whether any installed database is on version < 2 (which triggers the v1→v2 migration).

---

## 6. Final Recommendations

### 6.1 Required Flutter Changes

1. **Add UUID/sync ID to all tables** — Add `server_id` (or `uuid`) column to all 7 tables for client-server record mapping.
2. **Add soft delete (`deleted_at`)** — Add to all 7 tables to track deletions for sync propagation.
3. **Change CASCADE → RESTRICT on FKs** — `course_students` and `attendance_records.lecture_session_id` should use RESTRICT (match Laravel).
4. **Add `created_at`/`updated_at` to `attendance_records`** — Currently missing; needed for sync.
5. **Add `institutions`, `users`, `lecturers`, `institution_memberships` tables** — Required for multi-tenancy and authentication.
6. **Add `institution_id` to all academic tables** — Required for data isolation.
7. **Implement authorization policies** — Mirror Laravel's 16 policies in Flutter (role-based access).
8. **Normalize timestamps to UTC** — Currently local time; must match MySQL UTC timestamps.

### 6.2 Recommended Improvements

1. **Fix `AcademicSessionSerivce` typo** — Rename to `AcademicSessionService`.
2. **Remove dead `AddCourseStudentsProvider`** — In `services/`, duplicate of `providers/` version.
3. **Fix `course_student_table.dart` bare-string FK references** — Use table constants.
4. **Fix `course_student_table.dart` missing `String` type** on constants.
5. **Fix `course_enrollment_service.dart:1` leading whitespace**.
6. **Add logging** — No `debugPrint` or logger currently; errors only stored as provider strings.
7. **Extend `AttendanceRecordStatus` enum** — Add `absent`, `late`, `excused` (confirm values with Laravel first).
8. **Wrap migrations in `db.transaction()`** — Prevents partial-state corruption.
9. **Add `onDowngrade` documentation/behavior**.
10. **Add indexes on FK columns** — `course_id`, `student_id`, `lecture_session_id` lack indexes.

### 6.3 Existing Structures That Should Remain Unchanged

1. **Feature-based directory structure** (`lib/features/<feature>/`) — well-organized, keep.
2. **Service singleton pattern** (`*Service.instance`) — consistent, keep.
3. **Provider state management** (`ChangeNotifier` + `provider` package) — working well.
4. **Model serialization** (`fromMap`/`toMap`/`copyWith`/`empty()`) — consistent pattern, keep.
5. **Table DDL constants** (`*Table` classes with `createTable`/`dropTable`) — good pattern.
6. **Foreign key enforcement** (`PRAGMA foreign_keys = ON`) — keep.
7. **Database file location strategy** (platform-specific) — keep.
8. **QR, reports, scanner features** — working, no DB changes needed.

### 6.4 Future Synchronization Implementation Tasks

1. **Outbox table** — Queue local changes (CREATE/UPDATE/DELETE) for upload to Laravel.
2. **Sync checkpoint table** — Track `last_downloaded_at`, `last_uploaded_at`, `last_full_sync_at` per device+institution+scope.
3. **Device registration** — Register device with Laravel `devices` table (UUID, installation_uuid, user_id, platform).
4. **API client** — Implement HTTP client (`dio`/`http`) with Sanctum token handling.
5. **Sync service** — Download changes from Laravel, upload outbox entries, resolve conflicts.
6. **Conflict resolution strategy** — Define (last-write-wins, client-wins, or merge) for concurrent edits.
7. **Session-scoped sync** — Filter sync by academic session (using `academic_session_id` on checkpoints).

### 6.5 Decisions Requiring Approval

1. **Institution scoping strategy:** Should `institution_id` be added directly to every table, or enforced transitively through parent FK chains?
2. **Lecturer model:** Should `lecturers` be a separate table, or a role on `users`?
3. **Super User handling:** How are platform-level Super Users represented in the Flutter app (local-only, no institution)?
4. **Semester domain:** Should `semester` remain an integer column on `courses`, or become a `semesters` table?
5. **Faculty/Department/Programme:** Are these in scope for the Flutter app, or purely Laravel-side?
6. **Sync identifier strategy:** UUIDs vs. `server_id` mapping vs. composite keys.
7. **Timestamp convention:** UTC storage in SQLite vs. local time, and how this maps to MySQL `TIMESTAMP`.
8. **Existing data migration:** If any production databases exist at version < 3, how should `institution_id` be backfilled for legacy rows?
9. **Attendance statuses:** What is the complete list of statuses Laravel expects (`present`, `absent`, `late`, `excused`, other)?
10. **Cascading delete policy:** Should Flutter keep CASCADE on junction tables (matching current behavior) or switch to RESTRICT (matching Laravel)?

---

## 7. Documentation

This report has been written to:
`uniattend-documentation/FLUTTER_LARAVEL_DATABASE_COMPARISON_REPORT.md`

---

**End of report. No application code, models, migrations, or database schemas were modified during this investigation.**
