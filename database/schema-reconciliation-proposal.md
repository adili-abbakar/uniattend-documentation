# Schema Reconciliation Proposal — UniAttend

Design document for aligning the 14 shared domain database tables between Flutter SQLite and Laravel MySQL.

**Laravel is the authoritative source for shared domain schema definitions.**
**This is design and inspection only. No code, migrations, or schemas are modified.**

---

## 1. Discrepancy Classification

Every difference between Flutter and Laravel is classified into one of four categories:

| Classification | Definition | Action |
|---------------|------------|--------|
| **Required shared domain field** | Present in Laravel, needed for correct sync and data integrity | Add to Flutter |
| **Optional shared domain field** | Present in Laravel, useful but not blocking sync | Add to Flutter or mark as local-only |
| **Laravel-specific field** | Server-side only (auth, devices, sync state) | Do not add to Flutter |
| **Flutter-specific field** | Local-only concern (offline auth tokens, scanned timestamp) | Keep local-only or promote to shared |

---

## 2. Column-by-Column Reconciliation

### 2.1 institutions

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| name | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| type | enum NOT NULL | MISSING | Optional shared | Add to Flutter (TEXT) |
| email | string UK nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL, UK) |
| phone | string UK nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL, UK) |
| state | string nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| country | string nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter (TEXT NOT NULL default 'active') |
| address | text nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| created_at | timestamp | TEXT | Required shared | Keep TEXT (ISO8601) |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT (ISO8601) |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Migration required:** Yes — add 8 new columns to Flutter.
**Data backfill:** `status` default 'active'; other new columns NULL for existing records.
**Approval required:** Yes — adding `email`/`phone` unique constraints to Flutter.

---

### 2.2 users

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| name | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| email | string UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| email_verified_at | timestamp nullable | MISSING | Laravel-specific | Do not add to Flutter |
| password | string NOT NULL | MISSING | Laravel-specific | Do not add (secure storage instead) |
| remember_token | string nullable | MISSING | Laravel-specific | Do not add |
| is_super_user | boolean NOT NULL default false | INTEGER NOT NULL default 0 | Required shared | Keep INTEGER (0/1) — SQLite compatible |
| status | enum NOT NULL | MISSING | Optional shared | Add to Flutter (TEXT NOT NULL) |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Migration required:** Yes — add `status` column.
**Data backfill:** `status` default value needed (e.g., 'active').
**Approval required:** Yes — Flutter `is_super_user` as INTEGER vs Laravel boolean is acceptable for SQLite but should be documented.

---

### 2.3 institution_memberships

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| user_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| role | enum NOT NULL default 'lecturer' | TEXT NOT NULL | Required shared | Keep TEXT — SQLite compatible |
| status | enum NOT NULL default 'active' | TEXT NOT NULL | Required shared | Keep TEXT — SQLite compatible |
| joined_at | timestamp NOT NULL useCurrent | MISSING | Optional shared | Add to Flutter (TEXT NOT NULL) |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Unique constraints:**
- Laravel: `(user_id, institution_id)` composite
- Flutter: MISSING
- **Recommendation:** Add composite unique to Flutter.  
- **Migration required:** Yes.
- **Data backfill:** None needed (new constraint on existing data — must verify no duplicates exist before adding).

**Approval required:** Yes — composite unique on existing data requires verification.

---

### 2.4 faculties

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| name | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Unique constraints:**
- Laravel: `(institution_id, name)` composite
- Flutter: MISSING
- **Recommendation:** Add composite unique to Flutter.
- **Migration required:** Yes — add `status` column + composite unique.
- **Data backfill:** `status` default 'active'.

**Approval required:** Yes.

---

### 2.5 departments

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| faculty_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| name | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Unique constraints:**
- Laravel: `(faculty_id, name)` composite
- Flutter: MISSING
- **Recommendation:** Add composite unique to Flutter.
- **Migration required:** Yes — add `status` column + composite unique.
- **Data backfill:** `status` default 'active'.

**Approval required:** Yes.

---

### 2.6 academic_programs

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| department_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| name | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| duration | int NOT NULL default 4 | MISSING | Optional shared | Add to Flutter (INTEGER NOT NULL default 4) |
| qualification_level | enum NOT NULL default 'undergraduate' | MISSING | Optional shared | Add to Flutter (TEXT NOT NULL default 'undergraduate') |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Unique constraints:**
- Laravel: `(department_id, name)` composite
- Flutter: MISSING
- **Recommendation:** Add composite unique to Flutter.
- **Migration required:** Yes — add 3 columns + composite unique.
- **Data backfill:** defaults apply.

**Approval required:** Yes.

---

### 2.7 academic_sessions

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NULLABLE restrict | Nullability differs | **Make NOT NULL in Flutter** |
| name | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| start_date | date nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| end_date | date nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Unique constraints:**
- Laravel: `(institution_id, name)` composite
- Flutter: MISSING
- **Recommendation:** Add composite unique to Flutter; make `institution_id` NOT NULL.
- **Migration required:** Yes — change nullability + add 3 columns + composite unique.
- **Data backfill:** Existing records with NULL `institution_id` must be updated or the migration will fail.

**Approval required:** Yes — nullability change on existing data is risky.

---

### 2.8 semesters

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| academic_session_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| name | string NOT NULL | MISSING (uses `value`) | Required shared | **Reconcile: keep `value`, add `name`** |
| value | MISSING | INTEGER NOT NULL | Flutter-specific | Keep `value` as local display ordering |
| start_date | date nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| end_date | date nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Design decision needed:** Flutter uses `value` (INTEGER) instead of `name` (string). Two options:
1. **Adopt Laravel's `name`** — drop `value`, use TEXT name. Breaks existing Flutter data.
2. **Keep Flutter's `value`** — add `name` as nullable TEXT, keep `value` for ordering. Less disruptive.

**Recommendation:** Option 2 — keep `value`, add nullable `name`.
- **Migration required:** Yes — add `name`, `start_date`, `end_date`, `status`.
- **Data backfill:** defaults apply.

**Approval required:** Yes — semester naming convention.

---

### 2.9 levels

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| academic_program_id | bigint FK NOT NULL restrict | INTEGER FK NULLABLE restrict | Nullability differs | **Make NOT NULL in Flutter** |
| name | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Unique constraints:**
- Laravel: `(academic_program_id, name)` composite
- Flutter: MISSING
- **Recommendation:** Add composite unique to Flutter; make `academic_program_id` NOT NULL.
- **Migration required:** Yes — change nullability + add `status` + composite unique.
- **Data backfill:** Existing records with NULL `academic_program_id` must be handled.

**Approval required:** Yes — nullability change on existing data.

---

### 2.10 students

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| academic_program_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| institution_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| admission_session_id | bigint FK NULLABLE setNull | INTEGER FK NULLABLE setNull | Required shared | Keep as-is |
| name | string NOT NULL | MISSING (uses `full_name`) | Required shared | **Reconcile field name** |
| full_name | MISSING | TEXT NOT NULL | Flutter-specific | Rename to `name` or keep as alias |
| admission_number | string nullable | TEXT NOT NULL | Nullability differs | **Make NULLABLE in Flutter** |
| email | string nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| phone | string nullable | MISSING | Optional shared | Add to Flutter (TEXT NULL) |
| status | enum NOT NULL default 'active' | MISSING | Required shared | Add to Flutter |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Field name reconciliation:** Laravel uses `name`; Flutter uses `full_name`.
- **Recommendation:** Rename Flutter column to `name` to match Laravel. This requires a table rebuild in SQLite (rename column is not directly supported).
- **Alternative:** Keep `full_name` in Flutter and map `name` ↔ `full_name` in sync layer. Less disruptive but adds mapping complexity.

**Unique constraints:**
- Laravel: `(institution_id, admission_number)` composite
- Flutter: MISSING
- **Recommendation:** Add composite unique to Flutter.
- **Migration required:** Yes — rename column (table rebuild), change nullability, add columns + composite unique.
- **Data backfill:** defaults apply.

**Approval required:** Yes — column rename and nullability change.

---

### 2.11 courses

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| level_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| title | string NOT NULL | TEXT NOT NULL | Required shared | Keep as-is |
| code | string UK NOT NULL | TEXT NOT NULL | Required shared | **Add unique to Flutter** |
| units | int NOT NULL default 3 | MISSING | Required shared | Add to Flutter (INTEGER NOT NULL default 3) |
| status | enum NOT NULL default 'active' | is_active INTEGER NOT NULL default 1 | Required shared | **Reconcile representation** |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Status representation:** Laravel uses `status` enum ('active'/'inactive'); Flutter uses `is_active` INTEGER (0/1).
- **Recommendation:** Rename Flutter `is_active` to `status` and use TEXT values ('active'/'inactive') to match Laravel. SQLite-compatible.
- **Migration required:** Yes — rename column (table rebuild), add `units`, add `code` unique.
- **Data backfill:** Map 1→'active', 0→'inactive'.

**Approval required:** Yes — column rename.

---

### 2.12 course_students

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| course_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| student_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| semester_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| status | enum NOT NULL default 'enrolled' | MISSING | Required shared | Add to Flutter (TEXT NOT NULL default 'enrolled') |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Unique constraints:** Both have `(course_id, student_id, semester_id)` composite — MATCH.
**Migration required:** Yes — add `status` column.
**Data backfill:** default 'enrolled'.

**Approval required:** Yes.

---

### 2.13 lecture_sessions (CRITICAL DESIGN DECISION)

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| course_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| semester_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| institution_membership_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| session_number | int NOT NULL | INTEGER NOT NULL | Required shared | Keep as-is |
| start_at | dateTime nullable | MISSING | Required shared | **Add to Flutter** |
| end_at | dateTime nullable | MISSING | Required shared | **Add to Flutter** |
| lecture_date | MISSING | TEXT NOT NULL | Flutter-specific | **Keep or drop?** |
| from_time | MISSING | TEXT NOT NULL | Flutter-specific | **Keep or drop?** |
| to_time | MISSING | TEXT NOT NULL | Flutter-specific | **Keep or drop?** |
| duration_minutes | MISSING | INTEGER NOT NULL | Flutter-specific | **Derivable from start_at/end_at** |
| week_number | MISSING | INTEGER NOT NULL | Flutter-specific | **Keep (local display)** |
| status | MISSING | TEXT NOT NULL | Flutter-specific | **Keep or drop?** |
| started_at | MISSING | TEXT NULLABLE | Flutter-specific | **Keep or drop?** |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Time model analysis:**

Laravel uses `start_at` / `end_at` (nullable dateTimes). This is the canonical representation — a lecture session has a start and end moment.

Flutter uses `lecture_date` (TEXT) + `from_time`/`to_time` (TEXT) + `duration_minutes` (INTEGER) + `week_number` + `status` + `started_at`. This is a decomposed representation optimized for mobile UI display.

**Reconciliation options:**

**Option A: Adopt Laravel's model entirely**
- Drop Flutter's 7 columns; add `start_at` and `end_at`.
- All Flutter UI must be rebuilt to compose date/time from dateTimes.
- Existing Flutter data cannot be directly mapped (no stored start_at/end_at).

**Option B: Adopt Laravel's model, keep Flutter's as derived**
- Add `start_at` and `end_at` to Flutter.
- Keep Flutter's `lecture_date`/`from_time`/`to_time`/`duration_minutes` as local display columns derivable from `start_at`/`end_at`.
- `start_at`/`end_at` are the source of truth for sync.
- `week_number` and `status` remain Flutter-local.
- Existing Flutter data: `start_at` = combine(lecture_date, from_time), `end_at` = combine(lecture_date, to_time). `duration_minutes` derivable.

**Recommendation: Option B.**
- Add `start_at` (TEXT NULL) and `end_at` (TEXT NULL) to Flutter.
- Keep Flutter's existing time columns as local-only display columns (derivable, not synced).
- Keep `week_number` and `status` as Flutter-local.
- `started_at` remains Flutter-local (tracks when lecturer started the session).

**Migration required:** Yes — add 2 columns (table rebuild in SQLite).
**Data backfill:** `start_at` = datetime(lecture_date, from_time); `end_at` = datetime(lecture_date, to_time).

**Approval required: YES — this is the highest-priority decision.**

---

### 2.14 attendance_records

| Column | Laravel | Flutter | Classification | Recommendation |
|--------|---------|---------|----------------|----------------|
| id | bigint PK | INTEGER PK | Required shared | Keep as-is |
| uuid | varchar(36) UK NOT NULL | TEXT UK NOT NULL | Required shared | Keep as-is |
| course_student_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| lecture_session_id | bigint FK NOT NULL restrict | INTEGER FK NOT NULL restrict | Required shared | Keep as-is |
| status | MISSING | TEXT NOT NULL | Flutter-specific | **Promote to shared or keep local?** |
| scanned_at | MISSING | TEXT NOT NULL | Flutter-specific | **Promote to shared or keep local?** |
| created_at | timestamp | TEXT | Required shared | Keep TEXT |
| updated_at | timestamp | TEXT | Required shared | Keep TEXT |
| deleted_at | timestamp NULL | TEXT NULL | Required shared | Keep TEXT NULL |

**Analysis:**

Laravel's `attendance_records` has only FKs and timestamps — no `status` or `scanned_at`. This means Laravel records attendance as a binary presence/absence (existence of a record = present).

Flutter adds:
- `status` — currently hardcoded to 'present' (AttendanceRecordStatus enum has only one value)
- `scanned_at` — timestamp of when attendance was scanned

**Classification:**
- `scanned_at`: **Required shared** — needed for accurate sync (when was attendance recorded). Should be added to Laravel.
- `status`: **Flutter-specific** — currently only 'present'. If participation monitoring is not introduced (per restrictions), this should remain Flutter-local or be promoted with a fixed value.

**Recommendation:**
1. Add `scanned_at` (TEXT NULL) to Laravel's `attendance_records` migration — this is a shared domain field needed for sync accuracy.
2. Keep Flutter's `status` as Flutter-local (value 'present') — do not promote to shared unless participation tracking is agreed upon (it is not, per restrictions).
3. Flutter's `scanned_at` should be synced to Laravel's `scanned_at` once added.

**Migration required:** Yes — Laravel migration needs `scanned_at` column; Flutter keeps existing columns.
**Data backfill:** Laravel existing records get NULL `scanned_at`.

**Approval required: YES — whether to add `scanned_at` to Laravel, and whether Flutter's `status` remains local-only.**

---

## 3. Nullability and Unique Constraint Reconciliation

### Nullability rules (recommended)

| Table | Column | Laravel | Flutter (recommended) | Rationale |
|-------|--------|---------|----------------------|-----------|
| academic_sessions | institution_id | NOT NULL | NOT NULL | Session must belong to an institution |
| levels | academic_program_id | NOT NULL | NOT NULL | Level must belong to a program |
| students | admission_number | NULLABLE | NULLABLE | Match Laravel (admission number may not be assigned yet) |

**Rationale for making Flutter NOT NULL where Laravel is NOT NULL:** Prevents orphaned/inconsistent data that would violate sync constraints.

**Rationale for making Flutter `admission_number` NULLABLE:** Match Laravel. Existing Flutter data has NOT NULL values; migration must allow NULLs going forward.

---

### Unique constraints (recommended additions to Flutter)

| Table | Constraint | Laravel | Flutter (recommended) |
|-------|-----------|---------|----------------------|
| institution_memberships | (user_id, institution_id) | Yes | Add |
| faculties | (institution_id, name) | Yes | Add |
| departments | (faculty_id, name) | Yes | Add |
| academic_programs | (department_id, name) | Yes | Add |
| academic_sessions | (institution_id, name) | Yes | Add |
| levels | (academic_program_id, name) | Yes | Add |
| students | (institution_id, admission_number) | Yes | Add |
| courses | code | Yes | Add |

**Data-preservation warning:** Before adding any composite unique constraint, existing Flutter data must be scanned for duplicates. If duplicates exist, the migration will fail. A data-cleanup step is required.

---

## 4. Final Proposed Shared Schema Decisions

### Columns present on both platforms (all 14 tables)

| Column | Type (Flutter) | Nullable | Notes |
|--------|---------------|----------|-------|
| id | INTEGER | NO | PK AUTOINCREMENT |
| uuid | TEXT | NO | UK |
| created_at | TEXT | NO | ISO8601 |
| updated_at | TEXT | NO | ISO8601 |
| deleted_at | TEXT | YES | Soft delete |

### Table-specific recommended columns

**institutions:** uuid, name, type, email(UK, null), phone(UK, null), state, country, status(default 'active'), address

**users:** uuid, name, email(UK), is_super_user(default 0), status

**institution_memberships:** uuid, user_id(FK), institution_id(FK), role(default 'lecturer'), status(default 'active'), joined_at, UK(user_id, institution_id)

**faculties:** uuid, institution_id(FK), name, status(default 'active'), UK(institution_id, name)

**departments:** uuid, faculty_id(FK), name, status(default 'active'), UK(faculty_id, name)

**academic_programs:** uuid, department_id(FK), name, duration(default 4), qualification_level(default 'undergraduate'), status(default 'active'), UK(department_id, name)

**academic_sessions:** uuid, institution_id(FK, NOT NULL), name, start_date(null), end_date(null), status(default 'active'), UK(institution_id, name)

**semesters:** uuid, academic_session_id(FK), name(null), value(NOT NULL), start_date(null), end_date(null), status(default 'active')

**levels:** uuid, academic_program_id(FK, NOT NULL), name, status(default 'active'), UK(academic_program_id, name)

**students:** uuid, academic_program_id(FK), institution_id(FK), admission_session_id(FK, null), name(not null), admission_number(null), email(null), phone(null), status(default 'active'), UK(institution_id, admission_number)

**courses:** uuid, level_id(FK), title, code(UK), units(default 3), status(default 'active')

**course_students:** uuid, course_id(FK), student_id(FK), semester_id(FK), status(default 'enrolled'), UK(course_id, student_id, semester_id)

**lecture_sessions:** uuid, course_id(FK), semester_id(FK), institution_membership_id(FK), session_number, start_at(null), end_at(null), week_number(local), status(local), started_at(local), UK(course_id, semester_id, session_number)

**attendance_records:** uuid, course_student_id(FK), lecture_session_id(FK), scanned_at(null), UK(course_student_id, lecture_session_id)

---

## 5. Migration and Data-Preservation Considerations

### Flutter migration strategy (SQLite)

SQLite does not support `ALTER COLUMN` or `DROP COLUMN` directly. All column type changes, nullability changes, and renames require **table rebuild**:

1. Create new table with desired schema.
2. Copy data from old table with transformations.
3. Drop old table.
4. Rename new table to original name.
5. Recreate indexes and triggers.

**Table rebuilds required for:**
- `students` — rename `full_name` → `name`, change `admission_number` nullable
- `courses` — rename `is_active` → `status`, add `units`, add `code` unique
- `lecture_sessions` — add `start_at`, `end_at`
- `academic_sessions` — change `institution_id` NOT NULL
- `levels` — change `academic_program_id` NOT NULL
- All tables with new unique constraints — recreate indexes

**Data backfill needed:**
- `status` columns: default 'active' (or 'enrolled' for course_students)
- `units` on courses: default 3
- `joined_at` on memberships: use `created_at` as fallback
- `start_at`/`end_at` on lecture_sessions: derive from existing `lecture_date`/`from_time`/`to_time`
- `name` on students: copy from `full_name`
- `status` on courses: map `is_active` 1→'active', 0→'inactive'

**Critical:** Existing Flutter data must be scanned for duplicate values before adding any unique constraint (especially `(user_id, institution_id)`, `(institution_id, admission_number)`, `code`).

### Laravel migration strategy

Only one change proposed: add `scanned_at` (TEXT NULL) to `attendance_records`. This is a standard `ALTER TABLE ... ADD COLUMN` in MySQL — no data loss.

---

## 6. Decisions Requiring Human Approval

### Priority 1: Lecture session time representation (HIGHEST)

**Question:** Should Flutter adopt Laravel's `start_at`/`end_at` dateTime model as the source of truth, keeping Flutter's `lecture_date`/`from_time`/`to_time`/`duration_minutes` as local-only derivable columns?

- **Option A (Recommended):** Add `start_at`/`end_at` to Flutter; keep Flutter's time columns as local-only.
- **Option B:** Replace Flutter's time model entirely with `start_at`/`end_at` — requires UI rebuild and data migration.

### Priority 2: Attendance record structure

**Question:** Should `scanned_at` be added to Laravel's `attendance_records` as a shared field? Should Flutter's `status` (currently only 'present') remain Flutter-local or be promoted to shared?

- **Recommendation:** Add `scanned_at` to Laravel; keep `status` Flutter-local.
- **Alternative:** Add both `scanned_at` and `status` to Laravel.

### Priority 3: Students field name (`name` vs `full_name`)

**Question:** Should Flutter rename `full_name` to `name` to match Laravel, or keep `full_name` and map in sync layer?

- **Recommendation:** Rename to `name` (requires SQLite table rebuild).
- **Alternative:** Keep `full_name` with sync mapping.

### Priority 4: Nullability changes on existing Flutter data

**Question:** How to handle existing Flutter records with NULL `institution_id` (academic_sessions) or NULL `academic_program_id` (levels) when making these NOT NULL?

- **Recommendation:** Data cleanup required before migration; or keep nullable in Flutter with sync validation.

### Priority 5: Unique constraint backfill

**Question:** If duplicate data exists in Flutter for any of the 8 proposed unique constraints, what is the resolution strategy?

- **Recommendation:** Fail migration with clear error; require manual data cleanup.
- **Alternative:** Automatically deduplicate (risky — could lose data).

### Priority 6: Semesters naming convention

**Question:** Keep Flutter's `value` (INTEGER) and add nullable `name`, or replace `value` with Laravel's `name` (TEXT)?

- **Recommendation:** Keep `value`, add nullable `name`.
- **Alternative:** Replace `value` with `name` — breaks existing Flutter data.

---

## 7. Summary of Changes by Platform

### Flutter changes (schema + migration)

| Change | Count |
|--------|-------|
| Add missing shared columns | ~25 columns across 12 tables |
| Add missing unique constraints | 8 constraints |
| Change nullability | 3 columns |
| Rename columns | 2 columns (`full_name`→`name`, `is_active`→`status`) |
| Add `start_at`/`end_at` | 2 columns on lecture_sessions |
| Table rebuilds | ~8 tables (SQLite limitation) |

### Laravel changes (schema + migration)

| Change | Count |
|--------|-------|
| Add `scanned_at` to attendance_records | 1 column |
| Add unique constraints | Already present (no changes needed) |

### No changes needed

- Primary key strategy (int + uuid) — matches
- UUID generation — matches (v4)
- Soft deletes — matches (all 14 tables)
- FK relationships — matches (17 relationships)
- Composite unique on course_students, lecture_sessions, attendance_records — matches

---

**No application code, migrations, models, or database schemas were modified during this proposal task.**