# Database Relationships — UniAttend

Detailed explanation of domain relationships, ownership structure, junction tables, and important relationship flows across both the Laravel/MySQL backend and Flutter/SQLite local database.

All relationships described here are verified against the actual migration foreign key definitions and Eloquent model relationship methods.

## 1. Relationship Reference Summary

| Parent | Child | FK Column | FK Delete Behavior | Relationship Type |
|--------|-------|-----------|-------------------|-------------------|
| institutions | institution_memberships | institution_id | restrict | 1→* |
| institutions | faculties | institution_id | restrict | 1→* |
| institutions | academic_sessions | institution_id | restrict | 1→* |
| institutions | students | institution_id | restrict | 1→* |
| users | institution_memberships | user_id | restrict | 1→* |
| institution_memberships | users | user_id | restrict | *→1 |
| institution_memberships | institutions | institution_id | restrict | *→1 |
| institution_memberships | lecture_sessions | institution_membership_id | restrict | 1→* |
| faculties | departments | faculty_id | restrict | 1→* |
| departments | academic_programs | department_id | restrict | 1→* |
| academic_programs | levels | academic_program_id | restrict | 1→* |
| academic_programs | students | academic_program_id | restrict | 1→* |
| academic_sessions | semesters | academic_session_id | restrict | 1→* |
| academic_sessions | students | admission_session_id | setNull | 1→* (nullable) |
| semesters | course_students | semester_id | restrict | 1→* |
| semesters | lecture_sessions | semester_id | restrict | 1→* |
| levels | courses | level_id | restrict | 1→* |
| courses | course_students | course_id | restrict | 1→* |
| courses | lecture_sessions | course_id | restrict | 1→* |
| students | course_students | student_id | restrict | 1→* |
| course_students | attendance_records | course_student_id | restrict | 1→* |
| lecture_sessions | attendance_records | lecture_session_id | restrict | 1→* |

**Total shared-domain foreign key relationships: 17**

### Laravel-only relationships

| Parent | Child | FK Column | Delete Behavior | Type |
|--------|-------|-----------|----------------|------|
| users | devices | user_id | cascade | 1→* |
| devices | device_sync_states | device_id | cascade | 1→* |
| institutions | device_sync_states | institution_id | restrict | 1→* |
| academic_sessions | device_sync_states | academic_session_id | restrict | 1→* (nullable) |

### Flutter-only relationships

None. The `auth_tokens` table has no foreign keys.

---

## 2. Ownership Structure

The domain ownership hierarchy flows from `institutions` downward:

```
Institution (root)
├── InstitutionMemberships (users linked to this institution)
│   └── Users (via membership, many-to-many through memberships)
├── Faculties
│   └── Departments
│       └── Academic Programs
│           ├── Levels
│           │   └── Courses
│           │       ├── Course Students (enrolments per semester)
│           │       │   └── Attendance Records
│           │       └── Lecture Sessions
│           │           ├── Semester
│           │           ├── Institution Membership (lecturer)
│           │           └── Attendance Records
│           └── Students
├── Academic Sessions
│   └── Semesters
│       ├── Course Students
│       └── Lecture Sessions
└── Students
    ├── Academic Program
    └── Admission Session
```

### Institution ownership derivation

Institution ownership is **not** stored on every table. Instead, it is derived through relationship chains:

- **Faculties:** `faculties.institution_id` → direct FK to institutions
- **Departments:** `departments.faculty_id` → `faculties.institution_id` → institutions
- **Academic Programs:** `academic_programs.department_id` → `departments.faculty_id` → `faculties.institution_id` → institutions
- **Levels:** `levels.academic_program_id` → `academic_programs.department_id` → ... → institutions
- **Courses:** `courses.level_id` → `levels.academic_program_id` → ... → institutions
- **Academic Sessions:** `academic_sessions.institution_id` → direct FK to institutions
- **Semesters:** `semesters.academic_session_id` → `academic_sessions.institution_id` → institutions
- **Students:** `students.institution_id` → direct FK to institutions
- **Course Students:** `course_students.course_id` → `courses.level_id` → ... → institutions
- **Lecture Sessions:** `lecture_sessions.course_id` → `courses.level_id` → ... → institutions
- **Attendance Records:** `attendance_records.course_student_id` → `course_students.course_id` → ... → institutions

### Key design principle

"Do not introduce unnecessary duplicate institution relationships into every table." Institution ID appears directly on `institutions` (self), `institution_memberships`, `faculties`, `academic_sessions`, and `students`. All other entities derive institution ownership through their parent chain.

---

## 3. Users and Institution Memberships

### Users

Users are global authentication entities. They are **not** directly tied to an institution. The `users` table has no `institution_id` column.

### Institution Memberships (junction)

`institution_memberships` is the junction table connecting users to institutions. It enables:

- A user to belong to multiple institutions
- Different roles (`admin`, `lecturer`) for the same user in different institutions
- Different statuses (`active`, `inactive`) per membership

No separate lecturers table exists. A lecturer is simply a user with an `institution_membership` where `role = 'lecturer'`.

### Relationship chain for lectures

```
User → InstitutionMembership (role='lecturer') → Institution
                                              ↓
                                      LectureSession (institution_membership_id)
```

A lecture session's lecturer is identified through `institution_membership_id`, which links back to both a specific user and a specific institution.

---

## 4. Academic Hierarchy

```
Institution
├── Academic Programs (department_id chain)
│   └── Departments (faculty_id chain)
│       └── Faculties (institution_id chain)
│
├── Levels (via academic_programs)
│   └── Courses (via level_id)
│       ├── Course Students (via course_id, per semester)
│       │   └── Attendance Records (via course_student_id)
│       └── Lecture Sessions (via course_id, per semester)
│           ├── Semester (via semester_id)
│           ├── Institution Membership / Lecturer (via institution_membership_id)
│           └── Attendance Records (via lecture_session_id)
│
├── Academic Sessions (direct)
│   └── Semesters (via academic_session_id)
│       ├── Course Students (via semester_id)
│       └── Lecture Sessions (via semester_id)
│
└── Students (direct institution_id)
    ├── Academic Program (via academic_program_id)
    └── Admission Session (via admission_session_id, nullable)
```

### Students and Levels

Students do **not** have a stored `current_level` field. A student's level is derivable from:
- `students.academic_program_id` → `academic_programs.id`
- `students.admission_session_id` → `academic_sessions.id`
- The institution's academic sessions and their semesters

This is an application-level derivation, not a database-enforced constraint.

---

## 5. Junction Tables

### course_students

**Responsibility:** Represents a student's enrolment in a particular course during a particular semester.

This is a true junction/resolution table for the many-to-many relationship between students and courses, scoped by semester.

| FK | References | Purpose |
|----|-----------|---------|
| course_id | courses.id | The course being enrolled in |
| student_id | students.id | The student enrolling |
| semester_id | semesters.id | The semester of enrolment |

**Composite unique:** `(course_id, student_id, semester_id)` — prevents duplicate enrolment of the same student in the same course for the same semester.

**Enrolment status:** Laravel tracks `status` (enrolled/completed/dropped); Flutter does not store this column.

### Attendance records and course_students

Attendance records do **not** reference students directly. They reference `course_student_id`, which is the enrolment record. This means:

- A student's attendance is always contextualized by a specific course enrolment in a specific semester.
- To find which student attended, traverse: `attendance_records → course_students → students`.

---

## 6. Attendance Flow

```
Course
├── CourseStudents (enrolments, per semester)
│   └── Students
│
└── LectureSessions (per semester, per lecturer membership)
    ├── Semester
    ├── InstitutionMembership (lecturer)
    └── AttendanceRecords
        └── CourseStudent → Student
```

### Key points

1. Attendance is recorded against a `course_student_id`, not a bare `student_id`.
2. The `lecture_session_id` ties the attendance to a specific scheduled session.
3. The composite unique `(course_student_id, lecture_session_id)` prevents double-recording attendance for the same enrolment in the same session.
4. Student identity (name, admission number) is obtained by joining through `course_students → students`.

---

## 7. Semester Default Creation (Business Rule)

**Laravel:** The business rule that "two default semester records should be created when a new academic session is created" is an **application-level rule**, not a database constraint. No migration, trigger, or default enforces this.

**Flutter:** Same — this is application-level logic, not a database constraint. No trigger or default enforces semester creation.

---

## 8. Relationship Verification Status

All 17 shared-domain foreign key relationships were verified against:
- Laravel migration `foreignId()->constrained()` calls
- Flutter SQLite `FOREIGN KEY` declarations in table definitions
- Eloquent model `belongsTo` / `hasMany` method definitions

No relationships were invented based on naming alone. Every FK column in the schema corresponds to an actual `constrained()` or `FOREIGN KEY` declaration.

### Relationships NOT present (confirmed absent)

- No `students.level_id` or `students.current_level_id` (level derivable, not stored)
- No `courses.academic_session_id` or `courses.semester` (removed in Flutter v4)
- No `attendance_records.student_id` (replaced by `course_student_id`)
- No `lecturers` table (lecturers are users with membership role)
- No `institution_id` on `course_students`, `courses`, `levels`, `lecture_sessions`, `attendance_records`, `semesters` (derived through parent chain)

---

## 9. Platform-Specific Relationship Notes

### Laravel: devices and device_sync_states

```
Users 1→* Devices (user_id, cascade on delete)
Devices 1→* DeviceSyncStates (device_id, cascade on delete)
Institutions 1→* DeviceSyncStates (institution_id, restrict)
AcademicSessions 1→* DeviceSyncStates (academic_session_id, restrict, nullable)
```

Device sync states track per-device/institution/scope synchronization checkpoints. The composite unique `(device_id, institution_id, scope_key)` ensures one checkpoint per device per institution per scope.

### Flutter: auth_tokens

No relationships. `auth_tokens` is a standalone local table with no foreign keys, used for storing encrypted authentication tokens on the device.

---

## 10. Delete Behavior Summary

| Relationship | Delete Behavior | Rationale |
|-------------|----------------|-----------|
| institutions → institution_memberships | restrict | Prevent orphaned memberships |
| institutions → faculties | restrict | Prevent orphaned faculties |
| institutions → academic_sessions | restrict | Prevent orphaned sessions |
| institutions → students | restrict | Prevent orphaned students |
| users → institution_memberships | restrict | Prevent orphaned memberships |
| institution_memberships → lecture_sessions | restrict | Prevent orphaned sessions |
| faculties → departments | restrict | Prevent orphaned departments |
| departments → academic_programs | restrict | Prevent orphaned programs |
| academic_programs → levels | restrict | Prevent orphaned levels |
| academic_programs → students | restrict | Prevent orphaned students |
| academic_sessions → semesters | restrict | Prevent orphaned semesters |
| academic_sessions → students | setNull | Student survives session deletion; admission link cleared |
| semesters → course_students | restrict | Prevent orphaned enrolments |
| semesters → lecture_sessions | restrict | Prevent orphaned sessions |
| levels → courses | restrict | Prevent orphaned courses |
| courses → course_students | restrict | Prevent orphaned enrolments |
| courses → lecture_sessions | restrict | Prevent orphaned sessions |
| students → course_students | restrict | Prevent orphaned enrolments |
| course_students → attendance_records | restrict | Prevent orphaned attendance |
| lecture_sessions → attendance_records | restrict | Prevent orphaned attendance |
| users → devices (Laravel) | cascade | Devices belong to user; delete user = delete devices |
| devices → device_sync_states (Laravel) | cascade | Sync states belong to device |

**Note:** `admission_session_id` on students is the only nullable FK with `setNull` behavior. All other FKs are non-nullable with `restrict` behavior.

---

## 11. Indexes and Unique Constraints

### Shared domain unique constraints

| Table | Unique Constraint | Laravel | Flutter |
|-------|------------------|---------|---------|
| institutions | uuid | Yes | Yes |
| institutions | email | Yes | No (column missing) |
| institutions | phone | Yes | No (column missing) |
| users | uuid | Yes | Yes |
| users | email | Yes | Yes |
| institution_memberships | uuid | Yes | Yes |
| institution_memberships | (user_id, institution_id) | Yes | No |
| faculties | uuid | Yes | Yes |
| faculties | (institution_id, name) | Yes | No |
| departments | uuid | Yes | Yes |
| departments | (faculty_id, name) | Yes | No |
| academic_programs | uuid | Yes | Yes |
| academic_programs | (department_id, name) | Yes | No |
| academic_sessions | uuid | Yes | Yes |
| academic_sessions | (institution_id, name) | Yes | No |
| semesters | uuid | Yes | Yes |
| levels | uuid | Yes | Yes |
| levels | (academic_program_id, name) | Yes | No |
| students | uuid | Yes | Yes |
| students | (institution_id, admission_number) | Yes | No |
| courses | uuid | Yes | Yes |
| courses | code | Yes | No |
| course_students | uuid | Yes | Yes |
| course_students | (course_id, student_id, semester_id) | Yes | Yes |
| lecture_sessions | uuid | Yes | Yes |
| lecture_sessions | (course_id, semester_id, session_number) | Yes | Yes |
| attendance_records | uuid | Yes | Yes |
| attendance_records | (course_student_id, lecture_session_id) | Yes | Yes |

### Additional indexes

No additional non-unique indexes were found in either Laravel migrations or Flutter table definitions beyond the primary keys and unique constraints listed above.

---

No application code, migrations, models, or database schemas were modified during this documentation task.