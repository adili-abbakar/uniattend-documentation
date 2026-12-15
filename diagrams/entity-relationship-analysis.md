# Entity-Relationship Analysis: Laravel vs Flutter

This document compares the Laravel/MySQL and Flutter/SQLite database implementations
for the UniAttend system. Laravel is the source of truth for shared domain data.

## 1. Entities Included

### Shared Domain Entities (14 tables, present in both)

| Table | Laravel | Flutter |
|-------|---------|---------|
| institutions | Yes | Yes |
| users | Yes | Yes |
| institution_memberships | Yes | Yes |
| faculties | Yes | Yes |
| departments | Yes | Yes |
| academic_programs | Yes | Yes |
| academic_sessions | Yes | Yes |
| semesters | Yes | Yes |
| levels | Yes | Yes |
| students | Yes | Yes |
| courses | Yes | Yes |
| course_students | Yes | Yes |
| lecture_sessions | Yes | Yes |
| attendance_records | Yes | Yes |

### Laravel-Only Entities

| Table | Purpose |
|-------|---------|
| devices | Device registration and ownership for sync |
| device_sync_states | Per-device/institution/scope sync checkpoints |

### Flutter-Only Entities

| Table | Purpose |
|-------|---------|
| auth_tokens | Local encrypted authentication token storage |

---

## 2. Relationships Represented

All 14 shared domain tables implement the same relationship graph:

```
Institution
├── 1..* InstitutionMemberships (user_id, institution_id)
├── 1..* Faculties (institution_id)
├── 1..* AcademicSessions (institution_id)
└── 1..* Students (institution_id)

User 1..* InstitutionMemberships (user_id)

Faculty 1..* Departments (faculty_id)
Department 1..* AcademicPrograms (department_id)
AcademicProgram 1..* Levels (academic_program_id)
AcademicProgram 1..* Students (academic_program_id)

AcademicSession 1..* Semesters (academic_session_id)
AcademicSession 0..* Students (admission_session_id, nullable/setNull)

Level 1..* Courses (level_id)

Course 1..* CourseStudents (course_id)
Course 1..* LectureSessions (course_id)

Student 1..* CourseStudents (student_id)
Semester 1..* CourseStudents (semester_id)

CourseStudent 1..* AttendanceRecords (course_student_id)
LectureSession 1..* AttendanceRecords (lecture_session_id)
Semester 1..* LectureSessions (semester_id)
InstitutionMembership 1..* LectureSessions (institution_membership_id)
```

Total relationships in shared domain: **17 foreign key relationships**

---

## 3. Column-Level Differences

### institutions
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| name | string NOT NULL | string NOT NULL | Same |
| type | enum | **Missing** | Flutter lacks institution type |
| email | string UK nullable | **Missing** | Flutter lacks email |
| phone | string UK nullable | **Missing** | Flutter lacks phone |
| state | string nullable | **Missing** | Flutter lacks state |
| country | string nullable | **Missing** | Flutter lacks country |
| status | enum NOT NULL default 'active' | **Missing** | Flutter lacks status |
| address | text nullable | **Missing** | Flutter lacks address |
| created_at | timestamp NOT NULL | text NOT NULL | Type differs |
| updated_at | timestamp NOT NULL | text NOT NULL | Type differs |
| deleted_at | timestamp nullable | text nullable | Type differs |
| unique(name within institution) | unique(institution_id, name) | **Missing** | Flutter lacks uniqueness |

### users
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| name | string NOT NULL | string NOT NULL | Same |
| email | string UK NOT NULL | string UK NOT NULL | Same |
| email_verified_at | timestamp nullable | **Missing** | Flutter lacks email verification |
| password | string | **Missing** | Flutter does not store passwords locally |
| remember_token | string nullable | **Missing** | Flutter lacks remember token |
| is_super_user | boolean default false | integer default 0 | Type differs (boolean vs int) |
| status | enum (AccountStatus) | **Missing** | Flutter lacks user status |
| created_at/updated_at | timestamp NOT NULL | text NOT NULL | Type differs |
| deleted_at | timestamp nullable | text nullable | Type differs |

### institution_memberships
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| user_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| institution_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| role | enum (admin/lecturer) default 'lecturer' | text NOT NULL | Enum vs string |
| status | enum (active/inactive) default 'active' | text NOT NULL | Enum vs string |
| joined_at | timestamp useCurrent | **Missing** | Flutter lacks join timestamp |
| unique(user_id, institution_id) | Yes | **Missing** | Flutter allows duplicate memberships |

### faculties
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| institution_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| name | string NOT NULL | string NOT NULL | Same |
| status | enum default 'active' | **Missing** | Flutter lacks status |
| unique(institution_id, name) | Yes | **Missing** | Flutter allows duplicate faculty names |

### departments
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| faculty_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| name | string NOT NULL | string NOT NULL | Same |
| status | enum default 'active' | **Missing** | Flutter lacks status |
| unique(faculty_id, name) | Yes | **Missing** | Flutter allows duplicate department names |

### academic_programs
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| department_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| name | string NOT NULL | string NOT NULL | Same |
| duration | int default 4 | **Missing** | Flutter lacks program duration |
| qualification_level | enum | **Missing** | Flutter lacks qualification level |
| status | enum default 'active' | **Missing** | Flutter lacks status |
| unique(department_id, name) | Yes | **Missing** | Flutter allows duplicate program names |

### academic_sessions
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| institution_id | int FK restrict NOT NULL | int FK restrict nullable | Nullability differs |
| name | string NOT NULL | string NOT NULL | Same |
| start_date | date nullable | **Missing** | Flutter lacks start date |
| end_date | date nullable | **Missing** | Flutter lacks end date |
| status | enum default 'active' | **Missing** | Flutter lacks session status |
| unique(institution_id, name) | Yes | **Missing** | Flutter allows duplicate session names |

### semesters
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| academic_session_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| name | string NOT NULL | **Missing** | Flutter uses `value` instead |
| value | **Missing** | int NOT NULL | Flutter uses integer sequence |
| start_date | date nullable | **Missing** | Flutter lacks start date |
| end_date | date nullable | **Missing** | Flutter lacks end date |
| status | enum | **Missing** | Flutter lacks semester status |

### levels
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| academic_program_id | int FK restrict NOT NULL | int FK restrict nullable | Nullability differs |
| name | string NOT NULL | string NOT NULL | Same |
| status | enum default 'active' | **Missing** | Flutter lacks level status |
| unique(academic_program_id, name) | Yes | **Missing** | Flutter allows duplicate level names |

### students
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| academic_program_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| institution_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| admission_session_id | int FK setNull nullable | int FK setNull nullable | Same |
| name | string NOT NULL | **Missing** | Flutter uses `full_name` |
| full_name | **Missing** | string NOT NULL | Flutter field name differs |
| admission_number | string nullable | string NOT NULL | Nullability differs |
| email | string nullable | **Missing** | Flutter lacks email |
| phone | string nullable | **Missing** | Flutter lacks phone |
| status | enum default 'active' | **Missing** | Flutter lacks student status |
| unique(institution_id, admission_number) | Yes | **Missing** | Flutter allows duplicate admission numbers |

### courses
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| level_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| title | string NOT NULL | string NOT NULL | Same |
| code | string UK NOT NULL | string NOT NULL | Unique constraint missing in Flutter |
| units | int default 3 | **Missing** | Flutter lacks course units |
| status | enum default 'active' | is_active integer default 1 | Enum vs boolean/int |
| created_at/updated_at | timestamp NOT NULL | text NOT NULL | Type differs |
| deleted_at | timestamp nullable | text nullable | Type differs |

### course_students
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| course_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| student_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| semester_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| status | enum (enrolled/completed/dropped) | **Missing** | Flutter lacks enrolment status |
| unique(course_id, student_id, semester_id) | Yes | Yes | Same |
| created_at/updated_at | timestamp NOT NULL | text NOT NULL | Type differs |
| deleted_at | timestamp nullable | text nullable | Type differs |

### lecture_sessions
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| course_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| semester_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| institution_membership_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| session_number | int NOT NULL | int NOT NULL | Same |
| start_at | dateTime nullable | **Missing** | Flutter uses different time model |
| end_at | dateTime nullable | **Missing** | Flutter uses different time model |
| lecture_date | **Missing** | date NOT NULL | Flutter field differs |
| from_time | **Missing** | string NOT NULL | Flutter field differs |
| to_time | **Missing** | string NOT NULL | Flutter field differs |
| duration_minutes | **Missing** | int NOT NULL | Flutter field differs |
| week_number | **Missing** | int NOT NULL | Flutter field differs |
| status | **Missing** | string NOT NULL | Flutter field differs |
| started_at | **Missing** | dateTime nullable | Flutter field differs |
| unique(course_id, semester_id, session_number) | Yes | Yes | Same |
| created_at/updated_at | timestamp NOT NULL | text NOT NULL | Type differs |
| deleted_at | timestamp nullable | text nullable | Type differs |

### attendance_records
| Column | Laravel | Flutter | Difference |
|--------|---------|---------|------------|
| id | bigint PK | int PK | Same concept |
| uuid | varchar(36) UK NOT NULL | text UK NOT NULL | Same |
| course_student_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| lecture_session_id | int FK restrict NOT NULL | int FK restrict NOT NULL | Same |
| status | **Missing** | string NOT NULL | Flutter adds status |
| created_at | **Present** | timestamp NOT NULL | Records when attendance was created (immutable) |
| unique(course_student_id, lecture_session_id) | Yes | Yes | Same |
| created_at/updated_at | timestamp NOT NULL | text NOT NULL | Type differs |
| deleted_at | timestamp nullable | text nullable | Type differs |

---

## 4. UUID Implementation Differences

| Aspect | Laravel | Flutter |
|--------|---------|---------|
| Column type | varchar(36) | text |
| NOT NULL | Yes | Yes |
| UNIQUE | Yes | Yes |
| Auto-generation | `HasUuid` trait on `creating` event | `UuidUtil.generate()` in `create()` factory |
| UUID preservation on update | Trait prevents UUID change on `updating` | `copyWith()` preserves existing UUID |
| UUID from SQLite read | N/A | `fromMap()` reads stored UUID |

Both implementations generate UUID v4 values and treat UUID as the stable cross-system identity. Neither uses a separate `server_id` column.

---

## 5. Soft-Delete Handling

| Aspect | Laravel | Flutter |
|--------|---------|---------|
| Column | `deleted_at` timestamp nullable | `deleted_at` text nullable |
| Tables with soft deletes | All 14 shared tables | All 14 shared tables |
| Query scope | Global scope via `SoftDeletes` trait | Manual filtering in Dart code (no automatic scope) |
| Laravel-only tables (devices, device_sync_states) | No soft deletes | N/A |

---

## 6. Timestamp Handling

| Aspect | Laravel | Flutter |
|--------|---------|---------|
| created_at | timestamp NOT NULL | text NOT NULL (ISO8601) |
| updated_at | timestamp NOT NULL | text NOT NULL (ISO8601) |
| Storage format | Native datetime | ISO8601 string |
| UTC handling | Application config dependent | Stated as UTC in requirements |

---

## 7. Missing Relationships / Constraints

### Missing unique constraints in Flutter

The following unique constraints exist in Laravel but are **missing** from Flutter:

1. `institutions` — no unique on `name` (Laravel has none either, but has unique on email/phone which Flutter lacks entirely)
2. `faculties` — no unique on `(institution_id, name)`
3. `departments` — no unique on `(faculty_id, name)`
4. `academic_programs` — no unique on `(department_id, name)`
5. `academic_sessions` — no unique on `(institution_id, name)`
6. `levels` — no unique on `(academic_program_id, name)`
7. `courses` — no unique on `code`
8. `students` — no unique on `(institution_id, admission_number)`
9. `institution_memberships` — no unique on `(user_id, institution_id)`

### Missing foreign key nullability differences

- `academic_sessions.institution_id`: Laravel NOT NULL, Flutter nullable
- `levels.academic_program_id`: Laravel NOT NULL, Flutter nullable

### Platform-specific relationships

**Laravel-only:**
- `devices.user_id` → `users.id` (cascade on delete)
- `device_sync_states.device_id` → `devices.id` (cascade on delete)
- `device_sync_states.institution_id` → `institutions.id` (restrict)
- `device_sync_states.academic_session_id` → `academic_sessions.id` (restrict, nullable)
- Unique on `(device_id, institution_id, scope_key)` in device_sync_states

**Flutter-only:**
- No platform-specific relationships (auth_tokens has no foreign keys)

---

## 8. Alignment Status

### Aligned (structurally equivalent)

| Area | Status |
|------|--------|
| 14 shared domain tables exist in both | Aligned |
| Primary key strategy (int auto-increment + uuid) | Aligned |
| UUID on all shared tables | Aligned |
| Soft deletes on all shared tables | Aligned |
| Foreign key constraints on all shared relationships | Aligned |
| Core relationship graph (17 FK relationships) | Aligned |
| course_students unique constraint | Aligned |
| lecture_sessions unique constraint | Aligned |
| attendance_records unique constraint | Aligned |

### Not aligned (requires attention)

| Area | Severity | Description |
|------|----------|-------------|
| Missing unique constraints | Medium | 9 unique constraints from Laravel missing in Flutter |
| Missing columns (enum fields, timestamps, etc.) | Medium | Multiple columns absent from Flutter schema |
| Nullability differences | Low | 2 FK columns nullable in Flutter but NOT NULL in Laravel |
| Flutter-only attendance columns | Low | `status` exists in Flutter but not Laravel; `scanned_at` removed (immutable design) |
| Platform-specific tables | Informational | devices/device_sync_states (Laravel), auth_tokens (Flutter) |
| Enum vs string representation | Low | Laravel uses DB enums; Flutter uses TEXT |

### Overall

The two database implementations are **structurally aligned for the shared domain core** (all 14 tables, all 17 relationships, UUIDs, soft deletes, FK constraints). However, Flutter is missing several data integrity constraints (unique constraints) and optional columns that exist in Laravel. These differences are intentional in some cases (Flutter is a local offline database) but should be reviewed before synchronization is implemented, as UUID stability and data integrity are critical for sync correctness.

---

## 9. Files Created

| File | Description |
|------|-------------|
| `uniattend-documentation/diagrams/shared-domain-erd.mmd` | Mermaid ERD for all 14 shared domain entities and relationships |
| `uniattend-documentation/diagrams/platform-specific-erd.mmd` | Mermaid ERD showing shared + Laravel-only + Flutter-only entities |
| `uniattend-documentation/diagrams/entity-relationship-analysis.md` | This analysis document |

No application code, migrations, models, or schemas were modified during this task.