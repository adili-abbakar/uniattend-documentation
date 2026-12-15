# UniAttend — Device Registration and Synchronization Readiness Audit

**Project:** UniAttend (Flutter client + Laravel backend + documentation)
**Workspace root:** `~/Projects/UniAttend/`
**Report location:** `uniattend-documentation/DEVICE_REGISTRATION_AND_SYNC_AUDIT.md`
**Date:** 2026-12-04
**Auditor:** Kilo
**Inspection stage:** Inspection-only — no source files, migrations, docs, or database records were created, modified, deleted, or formatted. No packages installed.

---

## 1. Executive summary

This audit evaluates the readiness of the UniAttend Flutter application and Laravel backend for Version 2 device registration and multi-device offline-first synchronization.

**Overall finding:** Neither side currently implements device registration or synchronization. The Flutter client is a fully offline SQLite app with no API client, no device identifier, no outbox, and no sync metadata. The Laravel backend has a domain schema (institutions, memberships, students, courses, attendance, etc.) but no `devices`, `sync_changes`, or `device_sync_states` tables; `User` lacks Sanctum's `HasApiTokens`; `routes/api/v1.php` is empty; and the mobile-facing API surface does not exist. The two schemas also diverge materially (attendance enrolment model, lecture session fields, timestamp conventions), so they must be reconciled before sync can work.

**Reuse potential:** High for foundational pieces — Flutter `DatabaseService` singleton, `shared_preferences` (token storage ready), `sqflite`/`sqflite_common_ffi`, provider-based services, and table/column constant classes; Laravel domain models with `$fillable` and relationships, Sanctum installed, `personal_access_tokens` table, JSON API error rendering in `bootstrap/app.php`. All of these can be reused without redesigning the established architecture.

**Critical gaps requiring approval/design before implementation:**
1. No persistent device identifier or device registration (Flutter + Laravel).
2. No local outbox / change-tracking columns on Flutter SQLite tables.
3. No server-side change feed (`sync_changes`) or per-device sync progress (`device_sync_states`).
4. Sanctum not usable for mobile: `User` lacks `HasApiTokens` (`app/Models/User.php`).
5. No `/api/v1` endpoints (`routes/api/v1.php` is empty).
6. Flutter–Laravel schema divergence on `attendance_records`, `lecture_sessions`, `courses`, `course_students`, and timestamps.
7. No conflict-handling, idempotency, tombstone, or resumable-sync strategy defined.

This is an audit report only. No migrations, models, or source changes are proposed as executed work; all schema proposals in Sections 10–11 require approval before implementation.

---

## 2. Verified current Flutter architecture

Source: `attendance_management_system/`. All facts below verified by direct source inspection (Dart files read in full). Flutter SDK is not installed in this environment, so `flutter analyze`/`flutter test` could not be executed; findings are static source observations.

### 2.1 Project roots and toolchain
- Project root: `attendance_management_system/` (Flutter mobile/desktop).
- `pubspec.yaml:1` package name `attendance_management_system`, version `1.0.0+1`, SDK constraint `sdk: ^3.9.2`.
- Dart SDK 3.14.0 stable available; **Flutter binary not on PATH** — `flutter pub get`, `flutter analyze`, `flutter test` not runnable (environment limitation, not a code defect).
- No `test/` directory exists — zero unit/widget/integration tests.

### 2.2 Dependencies (`pubspec.yaml`)
- State: `provider: ^6.1.5+1`.
- Local DB: `sqflite: ^2.4.2`, `sqflite_common_ffi: ^2.3.7+1`, `path: ^1.9.1`, `path_provider: ^2.1.6`.
- Local key/value: `shared_preferences: ^2.5.3` — suitable for Sanctum token storage; **currently unused for auth tokens**.
- Hashing: `crypto: ^3.0.6`, `bcrypt: ^1.2.0`.
- **No HTTP client** (`http`, `dio`, `chopper`, `retrofit` absent) — confirmed by grep of `lib/` returning no `http|dio|api|baseUrl|sanctum|token|Authorization` matches except UI text (`TextCapitalization.characters`) and `enableAudio`.

### 2.3 Database (SQLite) — verified schema
`lib/data/database/database_service.dart`:
- Singleton `DatabaseService` (`instance`), `openDatabase(path, version: 3, ...)`.
- `onConfigure` sets `PRAGMA foreign_keys = ON` (line 58-59) — good; re-applied on every open.
- `onCreate` order (lines 68-75): `levels`, `academic_sessions`, `courses`, `students`, `course_students`, `lecture_sessions`, `attendance_records` — respects FK parent-before-child.
- `onUpgrade` (lines 77-138): v1→v2 is data-preserving (temp tables created and rows restored for `students`, `course_students`, `attendance_records`). **ERRATA: the prior audit's data-loss claim is retracted.** Genuine concerns: migration is **not wrapped in a transaction** (each `db.execute()` autocommit; partial failure can leave a partially migrated state), `DROP TABLE IF EXISTS users` runs though `users` is never created (legacy artifact, line 79), and no `onDowngrade`.

Tables (`*_table.dart` classes, all `snake_case`, `INTEGER PRIMARY KEY AUTOINCREMENT`):
| File | Table | Columns | FKs | Notes |
|------|-------|---------|-----|-------|
| `features/levels/tables/level_table.dart` | `levels` | id, name, created_at, updated_at | none | name UNIQUE |
| `features/academic_session/tables/academic_session_table.dart` | `academic_sessions` | id, name, created_at, updated_at | none | name UNIQUE |
| `features/courses/tables/course_table.dart` | `courses` | id, code, title, level_id, semester, academic_session_id, is_active, created_at, updated_at | level_id→levels RESTRICT; academic_session_id→academic_sessions RESTRICT | UNIQUE(code, level_id, semester, academic_session_id) |
| `features/students/tables/student_table.dart` | `students` | id, admission_number, full_name, created_at, updated_at | none | admission_number UNIQUE |
| `features/courses/enrollments/tables/course_student_table.dart` | `course_students` | id, course_id, student_id, created_at | course_id→courses CASCADE; student_id→students CASCADE | UNIQUE(course_id, student_id); FK refs use **bare string literals** (inconsistent) |
| `features/attendance/lecture_session/tables/lecture_session_table.dart` | `lecture_sessions` | id, course_id, session_number, week_number, lecture_date, from_time, to_time, duration_minutes, status, created_at, updated_at, started_at | course_id→courses RESTRICT | UNIQUE(course_id, session_number); status DEFAULT 'scheduled' |
| `features/attendance/attendance/tables/attendance_record_table.dart` | `attendance_records` | id, course_student_id, lecture_session_id, status, created_at, deleted_at | lecture_session_id→lecture_sessions RESTRICT; course_student_id→course_students RESTRICT | UNIQUE(course_student_id, lecture_session_id); status 'present'; **immutable: created_at + deleted_at only** (aligned) |

### 2.4 Database services and repositories (verified)
- **No repository layer exists.** `DatabaseService` is imported directly by every feature service (`data/database/database_service.dart` imported in `*Service.dart` files). Tight coupling to `sqflite`; no abstraction to support a future sync layer.
- One `*Service` singleton per feature: `StudentService`, `CourseService`, `LevelService`, `AcademicSessionService` (misspelled `AcademicSessionSerivce`), `LectureSessionService`, `AttendanceService`, `CourseEnrollmentService`, `ReportService`. Services perform raw `sqflite` queries and return model/domain objects.
- CRUD pattern (example `StudentService`, `lib/features/students/services/student_service.dart`): `getStudents`, `getStudent`, `createStudent` (duplicate admission_number check, `db.insert`), `updateStudent`, `deleteStudent`. `create` returns a `StudentResult` with success flag and error field; `update`/`delete` return bool/result.
- `AttendanceService` (`lib/features/attendance/attendance/services/attendance_service.dart`, 481 lines): `getRecordsByLectureSession`, `getAttendanceRecord`, `hasStudentAttended`, `isStudentEnrolledForLectureSession`, `enrollAndRecordAttendance` (student lookup + enrolment + attendance recording in one service; private `_AlreadyAttendedException` at line 481).
- `AttendanceRecordStatus` enum has **only `present`** (`lib/features/attendance/attendance/models/attendance_record.dart:3`) — no `absent`/`late`/`excused`; DB `status` is free text with no CHECK constraint.

### 2.5 Models
Plain Dart classes with `fromMap`/`toMap`/`copyWith`/`empty()` factories; keys map 1:1 to SQLite column names (`snake_case`). Timestamps stored as ISO8601 `TEXT` via `DateTime.toIso8601String()` / `DateTime.parse(...)`, **local time, no UTC normalization** (`DateTime.now()` in `empty()` factories). Example: `Student.toMap()` (`lib/features/students/models/student.dart`), `Course.toMap()` (`lib/features/courses/models/course.dart`), `AttendanceRecord.toMap()` (`lib/features/attendance/attendance/models/attendance_record.dart`).

### 2.6 API client and HTTP configuration
**None.** Verified absent:
- No `http`/`dio` dependency in `pubspec.yaml`.
- No `ApiClient`, `AuthClient`, `BaseUrl`, `AuthService`, `TokenStorage`, DTOs, or endpoint constants in `lib/`.
- No `Authorization` header handling, no interceptors.
- `main.dart` makes no API calls; `DatabaseService` is the only persistence layer.

### 2.7 Authentication token storage and authenticated requests
**None implemented.** `shared_preferences` is present (dependency) but unused for tokens. `WelcomeScreen` (`lib/features/welcome/welcome.dart`) shows a 2-second splash then navigates to `DashboardPage` — there is **no login screen, no login flow, and no offline/online auth distinction** in the current Flutter app. The app is 100% local and unauthenticated.

### 2.8 Device identification or registration
**None.** No device ID generation, storage, or registration code anywhere in `lib/`.

### 2.9 Synchronization / outbox / change tracking / conflict handling
**None.** No `sync_status`, `synced_at`, `server_id`, `deleted_at`, or `device_id` columns on any table. No outbox table. No change tracking. No conflict handling.

### 2.9 Application startup and login flow (offline)
`lib/main.dart:27-78`: initializes `sqflite_ffi` (desktop), awaits `DatabaseService.instance.database` (blocks startup until DB opens, line 35), registers 10 `ChangeNotifierProvider`s via `MultiProvider`, builds `MaterialApp` with `WelcomeScreen` home. No auth gate, no token check, no offline handling beyond "app always works locally."

---

## 3. Verified current Laravel architecture

Source: `attendance_management_system_web/`. Verified against actual files. **Note: the existing `LARAVEL_AUDIT_REPORT.md` (dated 2026-12-02) is outdated** — it claims only 4 migrations exist and that all 12 domain models are empty stubs. Actual inspection shows 18 migrations and domain models with `$fillable` and relationships. The stale report's claims about missing domain schema are incorrect; its claims about missing Sanctum token support, empty `api/v1.php`, and missing sync tables remain correct.

### 3.1 Project roots and environment
- Project root: `attendance_management_system_web/` (Laravel backend + admin website).
- Laravel Framework 13.44.1, PHP 8.5.13, `composer.json` constraints `php: ^8.3`, `laravel/framework: ^13.17`, `laravel/sanctum: ^4.0`.
- Active DB connection: MySQL (`uniattend`) per `.env` `DB_CONNECTION`; a vestigial `database/database.sqlite` exists but is unused.
- `.env` is **not tracked** in git (good); `.env.example` present.
- Node/npm not installed — Vite frontend build not runnable; UniAttend admin uses static assets under `public/uniattend/`.
- Git branch: `develop`; working tree clean at audit time.

### 3.2 Migrations and tables (verified)
18 migration files in `database/migrations/`. Default Laravel tables: `users`, `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, `personal_access_tokens`. Domain tables added by recent migrations (dates 2026-12-02 / 2026-12-03):

| Migration file | Table | Key columns / FKs |
|---|---|---|
| `0001_01_01_000000_create_users_table.php` | `users` | id, name, email(unique), email_verified_at, password, **is_super_user**, **status** enum(active/inactive/suspended), remember_token, timestamps |
| same | `password_reset_tokens`, `sessions` | Laravel defaults |
| `..._create_personal_access_tokens_table.php` | `personal_access_tokens` | id, morphs(tokenable), name, token(unique,64), abilities, last_used_at, expires_at, timestamps |
| `2026_12_02_175020_create_institutions_table.php` | `institutions` | id, name, type enum, email(unique), phone(unique), state, country, status, address, timestamps |
| `2026_12_02_175033_create_institution_memberships_table.php` | `institution_memberships` | id, user_id→users cascade, institution_id→institutions cascade, role enum(admin/lecturer), status, joined_at, timestamps, unique(user_id, institution_id) |
| `..._create_faculties_table.php` | `faculties` | id, institution_id→institutions cascade, name, status, timestamps, unique(institution_id, name) |
| `..._create_departments_table.php` | `departments` | id, faculty_id→faculties cascade, name, status, timestamps, unique(faculty_id, name); **`down()` drops `deparments` (typo)** |
| `..._create_academic_programs_table.php` | `academic_programs` | id, department_id→departments cascade, name, duration, qualification_level, status, timestamps |
| `..._create_academic_sessions_table.php` | `academic_sessions` | id, institution_id→institutions cascade, name, start_date, end_date, status, timestamps, unique(institution_id, name) |
| `..._create_semesters_table.php` | `semesters` | id, academic_session_id→academic_sessions cascade, name, dates, status, timestamps |
| `..._create_levels_table.php` | `levels` | id, academic_program_id→academic_programs cascade, name, status, timestamps, unique(academic_program_id, name) |
| `..._create_students_table.php` | `students` | id, academic_program_id, institution_id, admission_session_id→academic_sessions setNull, name, admission_number, email, phone, status, timestamps, unique(institution_id, admission_number) |
| `..._create_courses_table.php` | `courses` | id, level_id→levels cascade, title, code(unique), units, status, timestamps |
| `..._create_course_students_table.php` | `course_students` | id, course_id→courses cascade, student_id→students cascade, semester_id→semesters cascade, status enum(enrolled/completed/dropped), timestamps, unique(course_id, student_id, semester_id) |
| `..._create_lecture_sessions_table.php` | `lecture_sessions` | id, course_id→courses cascade, semester_id→semesters cascade, institution_membership_id→institution_memberships cascade, session_number, start_at, end_at, timestamps, unique(course_id, semester_id, session_number) |
| `..._create_attendance_records_table.php` | `attendance_records` | id, course_student_id→course_students cascade, lecture_session_id→lecture_sessions cascade, timestamps, unique(course_student_id, lecture_session_id) |

**Missing (not yet created):** `devices`, `sync_changes`, `device_sync_states` — none of the proposed sync tables exist.

### 3.3 Eloquent models and relationships (verified)
`app/Models/` — 19 models. Domain models have `$fillable` and relationships (contrary to the stale audit report):

- `User.php`: fillable `[name, email, password, is_super_user, status]`; casts `status`→`AccountStatus`, `password`→`hashed`; `memberships()` → `hasMany(InstitutionMembership)`. **Does NOT use `HasApiTokens`** — Sanctum `createToken()`/`tokens()` unavailable. No `institution_id` directly; institution scope via `memberships()`.
- `InstitutionMembership.php`: fillable `[user_id, institution_id, role, status, joined_at]`; casts `role`→`InstitutionRole` (enum), `status`→`MembershipStatus` (enum); `user()`, `institution()`, `lectureSessions()`.
- `Institution.php`, `Faculty.php`, `Department.php`, `AcademicProgram.php`, `AcademicSession.php`, `Semester.php`, `Level.php`, `Course.php`, `Student.php`, `LectureSession.php`, `CourseStudent.php`, `AttendanceRecord.php` — all have `$fillable` and `belongsTo`/`hasMany`/`belongsToMany` relationships.
- `AttendanceRecord.php`: fillable `[course_student_id, lecture_session_id]`; `courseStudent()`, `lectureSession()`.
- `Device.php`, `SyncChange.php`, `SyncCheckpoint.php`: **empty stubs** (`//` only), no fillable, no relationships.
- `Actions.php`: empty stub, ambiguous plural name.
- Enums (`app/Enums/AccountStatus`, `SyncOperationType`, `UserRole`) and Exceptions (`BusinessRuleException`, `SynchronizationException`) and Policies (`Attendance`, `Course`, `Institution`, `Student` Policy) are all **empty files** (0 bytes).

### 3.4 Authentication and Sanctum (verified)
- `config/sanctum.php` present with default stateful domains and guard config.
- `User` lacks `HasApiTokens` trait (`grep HasApiTokens app/` returned nothing) → `createToken()`/`tokens()` unavailable → **Flutter cannot obtain or revoke API tokens**.
- `routes/api.php`: only `GET /api/user` under `auth:sanctum`; then `require __DIR__.'/api/v1.php';`.
- `routes/api/v1.php`: **empty file** — no login/logout/refresh/domain/sync endpoints.
- Web auth controllers (`LoginController`, `RegisterController`, etc.) are view-only or session-based; `attemptLogin` validates with non-existent `password` rule, redirects to `route('dashboard')` = `/`, causing a **login redirect loop** (`DashboardController` redirects authenticated users back to login).
- `bootstrap/app.php`: no custom middleware aliases; JSON rendering configured for `api/*` requests (positive for API error responses).
- No role/institution middleware, no Form Requests, no rate limiting on login/API.

### 3.5 API routes, controllers, middleware, services
- **No `app/Http/Controllers/Api/`, `app/Http/Resources/`, `app/Services/`, `app/Repositories/`, `app/Http/Middleware/` (custom) directories.** Controllers are thin view-returning stubs for web.
- `routes/web.php` includes `web/auth.php`, `web/admin.php`, `web/super-admin.php`, `web/public.php`, `web/lecturer.php`.
- Admin/super-admin routes use only `auth,verified` — **no authorization/role enforcement**; any authenticated user reaches `/admin/*` and `/super-admin/*`.

### 3.6 Existing device registration / synchronization
**None.** `Device`, `SyncChange`, `SyncCheckpoint` models are empty stubs; no devices/sync_changes/device_sync_states tables; no push/pull endpoints; no idempotency, conflict handling, or tombstones; `SyncOperationType` enum empty.

### 3.7 Database transactions and validation patterns
- No domain transactions, services, or Form Requests exist yet (domain layer not built). Validation is inline in web controllers only.

### 3.8 Indexes, foreign keys, constraints
- Domain migrations use `foreignId()->constrained()` with `cascadeOnDelete()`/`onDelete('cascade')`/`setNullOnDelete()`, `unique()` multi-column constraints, `timestamps()`. No soft deletes (`softDeletes()` not used). `personal_access_tokens.token` unique(64) with `expires_at` index. No `devices`/`sync` indexes exist.

---

## 4. Relevant existing documentation and decisions

Source: `uniattend-documentation/`. Finding: **the majority of architecture documents are empty stubs (0 lines).**

Files inspected and their content status:
| File | Content status | Relevance |
|---|---|---|
| `docs/README.md` | Empty | — |
| `docs/architecture/system-architecture.md` | **Empty (0 lines)** | No system design to reference |
| `docs/architecture/database-architecture.md` | **Empty** | No DB design doc |
| `docs/architecture/offline-first-and-synchronization.md` | **Empty** | No offline-first design doc |
| `docs/architecture/authentication-and-authorization.md` | **Empty** | No auth design doc |
| `docs/architecture/technology-stack.md` | **Empty** | No stack decisions recorded |
| `docs/backend/api-conventions.md` | **Empty** | No API convention doc |
| `docs/backend/folder-structure.md` | Not read (assumed stub) | — |
| `docs/backend/setup.md` | **Empty** | — |
| `docs/database/data-dictionary.md` | **Empty** | — |
| `docs/database/schema.md` | **Empty** | — |
| `docs/deployment/*` | Not read in full | Deployment, out of scope |
| `docs/development/coding-standards.md`, `development-setup.md`, `git-workflow.md`, `testing.md` | Not read in full | Process docs, out of scope |
| `docs/flutter/database.md`, `folder-structure.md`, `platform-support.md`, `setup.md` | **Empty** | No Flutter DB design doc |
| `docs/project/objectives-and-scope.md`, `roadmap.md`, `overview.md` | **Empty** | No scope/roadmap doc |

Two **existing audit reports** (not in the documentation folder, but present in the project) were used as context and verified/corrected against source:
- `attendance_management_system/FLUTTER_AUDIT_REPORT.md` (2026-12-02) — largely accurate; its v1→v2 migration data-loss claim was **corrected/retracted** by direct source inspection (migration is data-preserving; its real defect is no transaction wrapper).
- `attendance_management_system_web/LARAVEL_AUDIT_REPORT.md` (2026-12-02) — **outdated**: claims only 4 migrations and empty stub models; actual repo has 18 migrations and implemented domain models. Its remaining findings (no `HasApiTokens`, empty `api/v1.php`, no sync tables, login loop, no authorization) remain valid.

**No existing documentation covers offline-first architecture, Flutter SQLite sync design, device registration, or synchronization.** There are no prior decisions to preserve on these topics. Nothing in documentation should be replaced or rewritten per audit restrictions.

---

## 5. Existing functionality that can be reused

All verified from source; none require redesign:

**Flutter (client):**
- `DatabaseService` singleton (`lib/data/database/database_service.dart`) — single SQLite connection, `PRAGMA foreign_keys = ON`, versioned (v3) with `onCreate`/`onUpgrade`. Reuse as the local DB connection; add sync schema via a version bump migration.
- `shared_preferences` dependency (`pubspec.yaml:25`) — ready for Sanctum access-token/refresh-token storage.
- `sqflite_common_ffi` (`pubspec.yaml:21`) — desktop SQLite support (Linux/Windows/macOS) already initialized in `main.dart:30-33`.
- Provider-based DI (`main.dart:39-74`, `provider: ^6.1.5+1`) — all services registered as `ChangeNotifierProvider`s; a sync service/provider can be added following the same pattern.
- `*Table` classes with `static const` column names (`*_table.dart`) — a single source of truth for column names; add sync columns here.
- Service-layer CRUD (`*Service.dart` singletons with `create`/`update`/`delete`/`get*`) — the write path that would feed the local outbox.
- Models with `fromMap`/`toMap` — reusable for JSON API mapping, though API keys may diverge from SQLite keys (snake_case matches Laravel convention already).

**Laravel (server):**
- Sanctum installed (`laravel/sanctum: ^4.0`, `personal_access_tokens` migration exists) — token issuance/revocation foundation; only needs `HasApiTokens` on `User` and token endpoints.
- Domain migrations and models for institutions, memberships, users, students, courses, academic_sessions, semesters, levels, course_students, lecture_sessions, attendance_records — the data that sync will expose.
- `bootstrap/app.js` JSON error rendering for `api/*` requests — consistent API error responses available.
- `institution_memberships` provides lecturer/institution scoping (role enum admin/lecturer) — basis for data ownership and authorization.
- `users.status` and `institution_memberships.status` — basis for activation/suspension and device revocation context.

---

## 6. Missing functionality

| # | Capability | Flutter | Laravel | Evidence |
|---|---|---|---|---|
| 1 | Persistent device ID | Missing | Missing | No device ID code in `lib/`; no `devices` table |
| 2 | Device registration | Missing | Missing | No registration endpoints; `Device.php` empty stub |
| 3 | Device revocation (lost device) | Missing | Missing | No token/device revocation logic; `User` lacks `HasApiTokens` |
| 4 | Local outbox / pending changes | Missing | N/A | No `sync_status`/`synced_at`/`deleted_at` columns; no outbox table |
| 5 | Stable/server record IDs | Missing | Partial | Flutter uses local autoincrement `id`s; Laravel has `id`s but no client-mapping column |
| 6 | Server-side change feed | N/A | Missing | `SyncChange.php` empty stub; no `sync_changes` table |
| 7 | Per-device sync progress | N/A | Missing | `SyncCheckpoint.php` empty stub; no `device_sync_states` table |
| 8 | Push/pull sync endpoints | Missing | Missing | `routes/api/v1.php` empty; no API controllers |
| 9 | Idempotent / duplicate upload prevention | Missing | Missing | No idempotency keys or handling anywhere |
| 10 | Resumable / interrupted upload | Missing | Missing | No checkpoint/resume mechanism |
| 11 | Tombstone / deletion propagation | Missing | Missing | No `deleted_at` soft deletes on domain tables; no deletion tracking |
| 12 | Conflict handling (last-write-wins etc.) | Missing | Missing | Not defined |
| 13 | Sanctum mobile token auth | N/A | Missing | `User` lacks `HasApiTokens`; no login/refresh/logout API endpoints |
| 14 | Login flow in Flutter | Missing | N/A | `WelcomeScreen` → dashboard directly, no auth gate |
| 15 | Timestamp UTC normalization | Missing | Partial | Flutter local ISO8601; Laravel `timestamps()` (no explicit UTC convention) |

---

## 7. Potential architectural conflicts

### 7.1 Flutter–Laravel schema divergence (verified, significant)

The local SQLite schema and the Laravel MySQL schema model attendance and sessions differently. Sync cannot map records 1:1 without reconciliation:

| Aspect | Flutter (local SQLite) | Laravel (MySQL) | Conflict |
|---|---|---|---|
| `attendance_records` FK | `student_id` → `students` directly (`attendance_record_table.dart`) | `course_student_id` → `course_students` (pivot/enrolment) | Different granularity; Flutter records a student directly, Laravel records via a course_student enrolment row |
| `lecture_sessions` fields | `week_number`, `lecture_date`, `from_time`, `to_time`, `duration_minutes`, `started_at`, `status` | `semester_id`, `institution_membership_id`, `start_at`, `end_at`, `session_number` | Different field sets; Flutter lacks semester/lecturer linkage; Laravel lacks time-of-day/duration fields |
| `courses` | `semester` (int), `academic_session_id`, `level_id`, UNIQUE(code, level_id, semester, session) | `code` UNIQUE globally, `level_id`, `units`, `status`; no semester/session | Uniqueness scope differs; code globally unique in Laravel vs per-level/semester in Flutter |
| `course_students` | `course_id`, `student_id`, UNIQUE(course_id, student_id) | adds `semester_id`, UNIQUE(course_id, student_id, semester_id), status enum | Flutter enrolment is course-scoped; Laravel is semester-scoped |
| Timestamps | ISO8601 local `DateTime`, `toIso8601String()` | Laravel `timestamps()` (server timezone, typically UTC) | No timezone convention; cross-device comparison will mismatch |
| IDs | Local autoincrement `INTEGER` PKs | Autoincrement `BIGINT`/`id()` PKs | Local IDs are not globally unique; cannot be sent as authoritative server IDs |

### 7.2 No authentication boundary in Flutter
The Flutter app currently opens straight to a dashboard with no login (`WelcomeScreen` → `DashboardPage`). Adding device registration + sync requires introducing lecturer authentication, token storage, login/logout, and offline-gated behavior — a change to the established startup flow (`main.dart:35`, `welcome.dart`).

### 7.3 Multiple devices per user
`users` has no device relationship; `institution_memberships.role` (`lecturer`) exists but is not tied to devices. A lecturer using multiple devices has no server-side representation today.

### 7.4 Device revocation vs. token revocation
Revoking a lost device requires revoking that device's Sanctum token(s) without affecting the user's other devices. `personal_access_tokens` supports per-token revocation (`tokens()->where('id', ...)->delete()`), but only once `HasApiTokens` is added and device↔token mapping exists.

### 7.5 Offline-first vs. session-based web auth
The Laravel web app uses session auth (`Auth::login`). The Flutter mobile app needs token auth (Sanctum). Both must coexist; `stateful` domains in `config/sanctum.php` are SPA-oriented and may need adjustment for mobile clients.

### 7.6 Version 2 scope boundary
Participation monitoring is Version 4, out of scope. The sync design must not evolve into participation tracking (no engagement analytics, no session-attendance-derived participation metrics in V2).

### 7.7 Prohibited technologies
No Firebase, Supabase, Cloudflare, or peer-to-peer sync. The design must use HTTPS authenticated API + Laravel + MySQL only. (No such tech is present in the codebase; nothing to remove.)

### 7.8 Stale documentation risk
`LARAVEL_AUDIT_REPORT.md` is outdated (claims 4 migrations, empty models). Any design based on it would be wrong. This audit verifies against source, not reports.

---

## 8. Recommended device registration design

**Status: [RECOMMENDATION — requires approval.]** Not implemented; no files changed.

### 8.1 Device identity vs. user authentication (distinct concepts)
- **Device identity** = an app installation, uniquely identified by a client-generated device ID (UUID) stored locally. A device exists independently of whether a user is logged in.
- **User authentication** = Sanctum bearer token for a lecturer, obtained via login. A device can hold at most one active lecturer token at a time (single-user app installation), but a lecturer may register many devices.

### 8.2 Flutter side
1. Generate a random UUID on first app launch (`lib/main.dart` or a new `DeviceService`), store it persistently in `shared_preferences` (already a dependency). Key: e.g. `device_id`. Reuse across app restarts and across offline sessions.
2. The device ID is sent with registration and included (as a header or body field) on sync requests so the server attributes changes to a device.
3. On login, exchange credentials for a Sanctum access token; store token in `shared_preferences`; attach `Authorization: Bearer <token>` to all API requests (needs a new API client layer — none exists today).
4. On logout, delete the local token and clear local user state; optionally call a logout endpoint to revoke the current device's token.

### 8.3 Laravel side
1. Register a device: `POST /api/v1/devices/register` accepting `device_id` (unique string), `device_name`, `platform`, `app_version`, `fcm_token` (optional, not pushed), `user_id` (authenticated lecturer). Returns device record. Enforce one device record per `device_id`; allow multiple `device_id`s per `user_id`.
2. Link device to the authenticated user via `user_id` (or via the token's `tokenable_id`). A device row belongs to one user.
3. Revoke device: `POST /api/v1/devices/{id}/revoke` — deletes the device row and revokes all its Sanctum personal access tokens (`personal_access_tokens` where `tokenable_type`/`tokenable_id` maps to the device, or by a stored `token_id`). Lecturer or admin can revoke any of the lecturer's devices; super-user can revoke any.
4. On each authenticated sync request, resolve the device from the `device_id` header + the authenticated user; reject if device not registered or not owned by the user.

### 8.4 Reuse
- `shared_preferences` for local device ID + token storage.
- `personal_access_tokens` table + Sanctum for token lifecycle once `HasApiTokens` is added to `User`.
- Existing `users` and `institution_memberships` for ownership and lecturer scoping.

---

## 9. Recommended synchronization architecture

**Status: [RECOMMENDATION — requires approval.]** Not implemented; no sync engine built in this audit.

### 9.1 Core principles (simplest reliable design)
- Do **not** add separate outbox/inbox tables if avoidable. Track pending changes inline on the existing domain tables using columns (`sync_status`, `synced_at`, `server_id`, `updated_at`, `deleted_at`) — one table per entity, no extra tables.
- The server is authoritative for IDs and for the canonical state. Clients generate local UUIDs for new records until the server assigns/confirms a server ID.
- Sync is **pull-first**: on launch/login and periodically, the client downloads changes newer than its last checkpoint, then uploads its pending changes. This handles interrupted uploads naturally (retry on next sync).
- Full record replacement per entity version (last-write-wins by `updated_at`) is the simplest conflict policy for V2; field-level merge is deferred.

### 9.2 Five distinct concerns (kept separate)
| Concern | Where it lives | Implementation hint |
|---|---|---|
| Device identity | Flutter local `shared_preferences` + Laravel `devices` table | UUID per install |
| User authentication | Laravel Sanctum bearer token + Flutter `shared_preferences` | `Authorization: Bearer` header |
| Server-side change tracking | Laravel `sync_changes` table | One row per insert/update/delete per entity |
| Local pending changes | Flutter SQLite columns per table (`sync_status`, etc.) | No separate outbox table |
| Per-device sync progress | Laravel `device_sync_states` table | `last_synced_at`/`last_change_id` per device |

### 9.3 Sync flow (outline, not implemented)
1. Client opens app offline → works fully against local SQLite (existing behavior preserved).
2. When online and authenticated: client sends `GET /api/v1/sync/changes?since=<last checkpoint>` → server returns changes from `sync_changes` newer than the device's checkpoint, scoped to the lecturer's institutions/courses (ownership filter).
3. Client applies inserts/updates/deletes, updates local `synced_at`/`server_id`, advances its checkpoint.
4. Client scans local tables for rows where `sync_status != 'synced'` or `deleted_at IS NOT NULL` → POSTs them to `POST /api/v1/sync/changes` in batches with idempotency keys.
5. Server applies changes idempotently (by idempotency key + server_id), writes to `sync_changes` for *other* devices of the same user, acknowledges.
6. Both sides advance checkpoints; interrupted batches resume from last acknowledged checkpoint.

### 9.4 Data ownership and institution isolation
- Every sync response is filtered by the authenticated lecturer's `institution_memberships` (role lecturer) → institutions → faculties/departments/programs/levels/courses → lecture sessions → attendance. A lecturer never receives data outside their memberships.
- `institutions` → `institution_memberships` is the isolation boundary. Flutter local data currently has no institution concept; sync must either attach `institution_id` to synced records or scope by course/lecture_session which transitively belong to an institution.

---

## 10. Proposed Laravel tables, columns, foreign keys, indexes, relationships

**Status: [RECOMMENDATION — requires approval.]** Table/column names are proposed, not finalized. Verify against existing tables (`devices`, `sync_changes`, `device_sync_states` do not exist) before adopting.

### 10.1 `devices` (registered app installations)
| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | bigInteger PK | no | |
| `user_id` | unsignedBigInteger FK → `users(id)` | no | owner lecturer |
| `device_id` | string(64), **unique** | no | client-generated UUID, stable per install |
| `name` | string | yes | user-friendly device name |
| `platform` | string | yes | android/ios/linux/windows/macos |
| `app_version` | string | yes | |
| `last_seen_at` | timestamp | yes | |
| `revoked_at` | timestamp | yes | soft revocation |
| `timestamps` | | yes | created_at, updated_at |

Indexes: `unique device_id`, index `user_id`. FK: `user_id → users(id) ON DELETE CASCADE`.
Relationship: `Device belongsTo User`; `User hasMany Device` (add to `User.php`).

### 10.2 `sync_changes` (server-side change feed)
| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | bigInteger PK | no | monotonic change cursor |
| `device_id` | string(64) FK → `devices(device_id)` | yes | originating device (nullable for server-admin changes) |
| `user_id` | unsignedBigInteger FK → `users(id)` | no | owning lecturer |
| `entity_type` | string | no | e.g. `attendance_records`, `lecture_sessions`, `students`, `courses` |
| `entity_id` | string/bigInteger | no | server-side record ID (or client UUID pre-assignment) |
| `operation` | enum(insert,update,delete) | no | reuse/intend `SyncOperationType` enum |
| `payload` | longText/json | yes | changed attributes |
| `idempotency_key` | string(64), unique | no | client-supplied, prevents duplicate application |
| `created_at` | timestamp | no | |

Indexes: `unique idempotency_key`, index `(user_id, created_at)`, index `(entity_type, entity_id)`. FKs cascade.
Relationship: `SyncChange belongsTo User`; `SyncChange belongsTo Device` (optional).

### 10.3 `device_sync_states` (per-device progress)
| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | bigInteger PK | no | |
| `device_id` | string(64), **unique** | no | FK → `devices(device_id)` |
| `user_id` | unsignedBigInteger FK → `users(id)` | no | |
| `last_synced_at` | timestamp | yes | |
| `last_change_id` | bigInteger | yes | cursor into `sync_changes` |
| `timestamps` | | yes | |

Indexes: `unique device_id`, index `user_id`. One row per device; updated after each successful sync batch.

### 10.4 Existing tables to extend (optional, for ownership)
- `users`: consider adding no new columns (institution scope already via `institution_memberships`).
- Consider soft deletes (`deleted_at`) on domain tables that lecturers own (attendance_records, lecture_sessions, courses, students) to support deletion propagation — **requires approval; currently no soft deletes anywhere**.

Relationships to add (Laravel): `User::devices()`, `Device::syncChanges()`, `Device::syncState()`. `SyncChange` and `SyncCheckpoint` models already exist as empty stubs — populate `$fillable` and relationships rather than creating new models.

---

## 11. Proposed Flutter SQLite changes

**Status: [RECOMMENDATION — requires approval.]** Schema changes require a database version bump (current v3 → v4) and an `onUpgrade` path; existing local data preserved by adding nullable columns.

### 11.1 Columns to add to each sync-relevant table
| Table | New columns |
|---|---|
| `levels`, `academic_sessions`, `courses`, `students`, `course_students`, `lecture_sessions`, `attendance_records` | `server_id TEXT` (nullable, unique), `sync_status TEXT DEFAULT 'synced'` (synced/pending/deleted), `synced_at TEXT` (nullable), `updated_at` already exists; `deleted_at TEXT` (nullable) for soft-delete propagation |
| `attendance_records` additionally | `created_at TEXT NOT NULL` (missing today; add with default for existing rows) |

### 11.2 Local device/sync metadata
- Persist device ID in `shared_preferences` (no new table needed).
- A single local `sync_meta` table is optional; simplest alternative: store `last_synced_at` and `last_change_id` as key/value in `shared_preferences` per device, avoiding a new table. **Decision required: shared_preferences vs. `sync_meta` table.**

### 11.3 Migration approach
- Bump `database_version` from 3 to 4 in `database_service.dart:56`.
- Add an `oldVersion < 4` block in `_onUpgrade` that `ALTER TABLE ... ADD COLUMN` for each new column (SQLite `ALTER TABLE ADD COLUMN`), with defaults so existing rows stay valid.
- Do **not** drop/recreate tables (avoids repeating the v1→v2 complexity).
- Keep `PRAGMA foreign_keys = ON` in `onConfigure`.

### 11.4 Model updates
- Add `serverId`, `syncStatus`, `syncedAt`, `deletedAt` fields to each model; update `fromMap`/`toMap`/`copyWith`/`empty()`.
- `toMap` keys remain SQLite `snake_case`; introduce a separate API JSON mapping (or reuse with snake_case, which matches Laravel) in a new API client layer.

### 11.5 Service updates
- Every `create`/`update`/`delete` in `*Service.dart` sets `sync_status = 'pending'` (and `deleted_at` for deletes) so the sync outbox can scan for pending rows.
- Hard deletes become soft-delete marks (`deleted_at`, `sync_status='pending'`) for records that already have a `server_id`; local-only records can be hard-deleted.

---

## 12. Recommended synchronization and conflict-handling strategy

**Status: [RECOMMENDATION — requires approval.]**

### 12.1 Identifier strategy
- Client generates a UUID for every new record locally; stores it until the server acknowledges and returns a server ID (`server_id` column). Local autoincrement `id` is **never** sent to the server as authoritative.
- Sync requests carry `device_id` + idempotency key per change batch/record.

### 12.2 Duplicate upload prevention / idempotency
- Each upload change includes a client-generated idempotency key (`device_id` + local record UUID + operation). Server stores it in `sync_changes.idempotency_key` (unique) and ignores re-sends of the same key.
- Retries after network failure are safe because re-sending the same idempotency key is a no-op on the server.

### 12.3 Interrupted uploads / resumable sync
- Checkpoint per device (`device_sync_states.last_change_id` + `last_synced_at`). Download resumes from the last acknowledged change; upload resends only unacknowledged pending rows (scanned by `sync_status='pending'`).
- Sync is batched; a partial batch leaves `sync_status='pending'` for the remainder, retried next sync.

### 12.4 Deletion propagation
- Deletes are soft-marked locally (`deleted_at`, `sync_status='pending'`) and uploaded as `operation=delete` with the record's `server_id`.
- Server soft-deletes the canonical row (`deleted_at`) and writes a `sync_changes` delete row so other devices of the same user can apply the deletion.
- Records not yet synced to the server (no `server_id`) can be hard-deleted locally without a sync row.

### 12.5 Conflict handling (same record changed on two devices)
- V2 policy: **last-write-wins by `updated_at`** (server timestamp wins if provided; otherwise client `updated_at`). The server applies the newest update and writes a `sync_changes` row so the losing device converges on next pull.
- Field-level merge / manual conflict resolution is **out of scope for V2**; flag as a future enhancement. Records changed concurrently on two devices of the same lecturer are rare (single lecturer, sequential use) and acceptable to resolve with LWW.

### 12.6 Download scoping
- Server returns only changes for entities the authenticated lecturer is authorized to see, filtered through `institution_memberships` → institutions → courses/lecture_sessions/attendance. No sync of data outside the lecturer's memberships.

### 12.7 Authentication expiry and offline operation
- Access tokens have expiry; Flutter stores token + expiry in `shared_preferences`. On expiry, the client must re-authenticate (login) or use a refresh endpoint (to be designed). Offline, the app continues using local SQLite without a token; sync is simply deferred until online and re-authenticated.

---

## 13. Security and data ownership considerations

- **Device identity ≠ authentication.** A device ID alone does not grant access; a valid Sanctum bearer token for a lecturer is required for all mutating sync endpoints.
- **Device revocation:** revoking a device deletes its `devices` row and its Sanctum token(s), cutting off that installation without affecting the lecturer's other devices. `personal_access_tokens` supports per-token revocation once `HasApiTokens` is added to `User`.
- **Institution isolation:** all sync responses filtered by lecturer's memberships; `students` already unique on `(institution_id, admission_number)`, `academic_sessions` on `(institution_id, name)`, etc. — existing unique constraints support multi-institution isolation.
- **Token storage:** `shared_preferences` is not encrypted at rest on all platforms; for V2 this is acceptable but should be noted. Do not log tokens or `Authorization` headers (Flutter currently has no logging at all).
- **Input validation:** Laravel domain models have `$fillable`; use Form Requests (none exist yet) for API validation. No mass-assignment protection issues beyond adding `$fillable` to `Device`, `SyncChange`, `SyncCheckpoint` when populated.
- **No secrets in code:** `.env` untracked; no keys observed in source.
- **Do not reintroduce Firebase/Supabase/Cloudflare/P2P.** None present; design stays within HTTPS + Laravel + MySQL.

---

## 14. Phased implementation plan

**Status: [RECOMMENDATION — requires approval.]** Sequencing only; no code changes made.

### Phase 0 — Decisions and setup (approval gate)
- Approve schema proposals (Sections 10–11), conflict policy (last-write-wins), identifier strategy, and download-scoping rules.
- Add `HasApiTokens` to `User` (`app/Models/User.php`); add device/sync migrations and models (`Device`, `SyncChange`, `SyncCheckpoint`).
- Install Flutter SDK in the environment so `flutter analyze`/`flutter test` can run; add a `test/` directory.

### Phase 1 — Device registration
- Flutter: generate + store device ID in `shared_preferences`; add API client layer (`lib/core/api/`), `Authorization: Bearer` interceptor, login endpoint consumption, token storage/clear.
- Laravel: `POST /api/v1/devices/register`, device revocation, link device to authenticated user; protect `/api/v1/*` with `auth:sanctum`; fix `User` for Sanctum.

### Phase 2 — Baseline sync schema
- Flutter: add sync columns (`server_id`, `sync_status`, `synced_at`, `deleted_at`, `created_at` on `attendance_records`) via v4 migration; update models/services to set `sync_status='pending'` on writes.
- Laravel: `sync_changes` and `device_sync_states` tables; `User::devices()` relationship.

### Phase 3 — Pull sync (download)
- Laravel: `GET /api/v1/sync/changes` scoped by memberships, since cursor.
- Flutter: apply incoming changes, update `server_id`/`synced_at`, advance local checkpoint.

### Phase 4 — Push sync (upload)
- Flutter: scan `sync_status='pending'` rows, POST to `POST /api/v1/sync/changes` with idempotency keys, in batches.
- Laravel: apply idempotently, write `sync_changes` for peer devices, acknowledge.

### Phase 5 — Conflict handling, revocation, hardening
- LWW conflict convergence, tombstone propagation, refresh-token / re-auth flow, rate limiting on API, logging.

Participation monitoring (Version 4) is explicitly excluded from all phases.

---

## 15. Outstanding design decisions requiring approval

The following are **not decided** and must be settled before implementation:

1. **Schema naming:** Adopt `devices`, `sync_changes`, `device_sync_states` (proposed) or alternative names.
2. **Flutter sync metadata storage:** `shared_preferences` key/value for checkpoint vs. a new local `sync_meta` SQLite table.
3. **Flutter–Laravel field reconciliation:** how to map `attendance_records.student_id` (Flutter) ↔ `course_student_id` (Laravel), and the differing `lecture_sessions`/`courses`/`course_students` field sets (Section 7.1).
4. **Timestamp convention:** enforce UTC on both sides; Flutter currently stores local ISO8601 (`database_service.dart`, models' `toMap`/`empty()`).
5. **Conflict policy:** confirm last-write-wins by `updated_at` for V2; defer field-level merge.
6. **Soft deletes:** add `deleted_at` to domain tables for deletion propagation, or handle deletion another way.
7. **Device token model:** map `devices` to `personal_access_tokens` directly (via `tokenable` morph) or store `token_id` on `Device` for revocation.
8. **Authentication flow:** introduce login screen and auth gating in Flutter (currently no login); define refresh/token-expiry behavior.
9. **Attendance statuses:** extend `AttendanceRecordStatus` beyond `present` (`absent`, `late`, `excused`) and align with Laravel status domain.
10. **Encryption at rest for stored tokens:** decide whether `shared_preferences` token storage needs platform encryption.

---

## Verification summary

- All file paths, classes, methods, migrations, and tables cited above were verified by direct read of source files in `attendance_management_system/`, `attendance_management_system_web/`, and `uniattend-documentation/`.
- Existing audit reports were treated as context only; the Flutter report was corroborated (with one migration finding corrected), and the Laravel report was found outdated on migration/model counts but correct on the sync/auth gaps that matter to this audit.
- No source file, migration, model, documentation, or database record was created, modified, deleted, or formatted during this inspection. No packages were installed. No commands that change project state were run.

---

## Summary of findings and first decisions needed

**State of play:** The Flutter app is a complete offline SQLite attendance system (v3 schema, 7 tables, provider services, no API, no auth, no device ID, no sync). The Laravel backend has a populated domain schema (18 migrations, implemented models with relationships) but no mobile API surface: `api/v1.php` is empty, `User` lacks `HasApiTokens` (Sanctum unusable for mobile), and no `devices`/`sync_changes`/`device_sync_states` tables exist. Documentation is almost entirely empty stubs; the two prior audit reports are partially stale. The two schemas diverge on attendance enrolment, lecture-session fields, course uniqueness, and timestamp conventions.

**First design decisions to settle before implementation:**
1. Approve the proposed `devices` / `sync_changes` / `device_sync_states` Laravel tables and Flutter sync columns (or choose alternatives).
2. Decide Flutter checkpoint storage (`shared_preferences` vs. local `sync_meta` table).
3. Reconcile the Flutter–Laravel schema divergence on `attendance_records`, `lecture_sessions`, `courses`, and `course_students`.
4. Confirm last-write-wins conflict policy and UTC timestamp convention for V2.
5. Decide whether to add soft deletes (`deleted_at`) for deletion propagation.
6. Agree on the Flutter login/auth-gating flow and token-expiry behaviour.

Once these are approved, implementation can begin with Phase 0 (add `HasApiTokens`, sync migrations/models, Flutter SDK setup, test suite) followed by device registration (Phase 1).
