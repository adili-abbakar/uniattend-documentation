# Flutter Database — UniAttend

**Database:** SQLite (via `sqflite` and `sqflite_common_ffi`)
**Database version:** 7
**Database file:** `attendance_management.db`
**Project root:** `attendance_management_system/`

---

## 1. Overview

The Flutter application uses SQLite as its local application database. SQLite is the sole local data store; Laravel is the central backend. The database is initialised on application startup and persists across sessions.

**Supported platforms:** Android, iOS, Windows, Linux, macOS  
**No Flutter Web support.**

---

## 2. Dependencies

| Package | Purpose | Version |
|---------|---------|---------|
| `sqflite` | SQLite plugin for Flutter (mobile) | ^2.4.2 |
| `sqflite_common_ffi` | SQLite FFI for desktop platforms | ^2.3.7+1 |
| `path` | Path manipulation utilities | ^1.9.1 |
| `path_provider` | Platform-specific directory locations | ^2.1.6 |

---

## 3. DatabaseService Responsibilities

**File:** `lib/data/database/database_service.dart`

`DatabaseService` is a singleton that owns the SQLite database lifecycle:

| Responsibility | Implementation |
|---------------|----------------|
| Singleton access | `static final DatabaseService instance` |
| Database connection caching | `static Database? _database` |
| Database name | `_databaseName = 'attendance_management.db'` |
| Database version | `version: 7` |
| Database path resolution | Platform-specific (`_getDatabasePath()`) |
| Database initialisation | `_initializeDatabase()` via `openDatabase()` |
| Foreign-key enforcement | `PRAGMA foreign_keys = ON` in `onConfigure` |
| Table creation | `_onCreate()` — creates all tables in FK-safe order |
| Versioned migrations | `_onUpgrade()` — handles upgrades from v2 through v7 |
| Database closure | `closeDatabase()` |
| Database deletion (testing/dev) | `deleteDatabaseFile()` |

### Database Path Resolution

| Platform | Directory | Method |
|----------|-----------|--------|
| Android | App databases directory | `getDatabasesPath()` |
| iOS | App databases directory | `getDatabasesPath()` |
| Windows | User application support folder | `getApplicationSupportDirectory()` |
| Linux | User application support folder | `getApplicationSupportDirectory()` |
| macOS | User application support folder | `getApplicationSupportDirectory()` |

Desktop platforms use `sqflite_common_ffi` (initialised in `main.dart` via `sqfliteFfiInit()` and `databaseFactory = databaseFactoryFfi`).

### Initialisation Sequence (in `main.dart`)

1. `WidgetsFlutterBinding.ensureInitialized()`
2. On desktop (non-web): `sqfliteFfiInit()` + `databaseFactory = databaseFactoryFfi`
3. `await DatabaseService.instance.database` — opens/creates/migrates the database
4. `runApp()` with `MultiProvider` wrapping the root widget

The database must be open before the app widget tree is built, because providers and services depend on it.

---

## 4. Table Definition Ownership

Each feature that owns a database table defines its schema in a `*_table.dart` file within that feature's `tables/` subdirectory. The `DatabaseService` imports all table definitions and executes their `CREATE TABLE` statements in `_onCreate()`.

### Table Definition Pattern

Each table class is a plain Dart class with `static const` members:

```dart
class StudentTable {
  static const String tableName = 'students';
  static const String id = 'id';
  static const String uuid = 'uuid';
  // ... other column names ...

  static const String createTable = '''
    CREATE TABLE $tableName (
      $id INTEGER PRIMARY KEY AUTOINCREMENT,
      $uuid TEXT NOT NULL UNIQUE,
      ...
      FOREIGN KEY (...) REFERENCES ... ON DELETE RESTRICT,
      UNIQUE (...)
    )
  ''';

  static const String dropTable = 'DROP TABLE IF EXISTS $tableName';
}
```

### Tables and Owning Features

| Table | Feature Directory | Model Class | Provider | Service |
|-------|-------------------|-------------|----------|---------|
| `institutions` | `features/institutions/tables/` | `features/institutions/models/` | — | — |
| `users` | `features/users/tables/` | `features/users/models/` | — | — |
| `institution_memberships` | `features/institution_memberships/tables/` | `features/institution_memberships/models/` | — | — |
| `faculties` | `features/faculties/tables/` | `features/faculties/models/` | — | — |
| `departments` | `features/departments/tables/` | `features/departments/models/` | — | — |
| `academic_programs` | `features/academic_programs/tables/` | `features/academic_programs/models/` | — | — |
| `academic_sessions` | `features/academic_session/tables/` | `features/academic_session/models/` | `providers/` | `services/` |
| `semesters` | `features/semesters/tables/` | `features/semesters/models/` | — | — |
| `courses` | `features/courses/tables/` | `features/courses/models/` | `providers/` | `services/` |
| `students` | `features/students/tables/` | `features/students/models/` | `providers/` | `services/` |
| `course_students` | `features/courses/enrollments/tables/` | `features/courses/enrollments/models/` | `providers/` | `services/` |
| `lecture_sessions` | `features/attendance/lecture_session/tables/` | `features/attendance/lecture_session/models/` | `providers/` | `services/` |
| `attendance_records` | `features/attendance/attendance/tables/` | `features/attendance/attendance/models/` | `providers/` | `services/` |
| `auth_tokens` | `features/auth/tables/` | — | — | — (via `SecureTokenStorage`) |
| `sync_outbox` | `core/sync/tables/` | `core/sync/models/sync_outbox.dart` | — | `core/sync/services/sync_outbox_services.dart` |

### Column Conventions

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| `id` | `INTEGER` | NO | Primary key, `AUTOINCREMENT` |
| `uuid` | `TEXT` | NO | Cross-system identifier, `UNIQUE` |
| `created_at` | `TEXT` | NO | ISO 8601 timestamp |
| `updated_at` | `TEXT` | NO | ISO 8601 timestamp |
| `deleted_at` | `TEXT` | YES | Soft-delete timestamp |
| Foreign keys | `INTEGER` | Varies | References `id` of parent table |

All timestamps are stored as ISO 8601 strings (`DateTime.toIso8601String()` / `DateTime.parse()`).

---

## 5. Foreign-Key Enforcement

Foreign keys are enabled globally in `DatabaseService._initializeDatabase()`:

```dart
onConfigure: (db) async {
  await db.execute('PRAGMA foreign_keys = ON');
},
```

### Referential Actions

| Action | Used On | Behaviour |
|--------|---------|-----------|
| `ON DELETE RESTRICT` | Most FKs | Prevents deleting a parent row if children exist |
| `ON DELETE SET NULL` | `students.admission_session_id` | Sets child FK to NULL when parent is deleted |

All FKs reference the `id` column of the parent table. No `ON DELETE CASCADE` is used anywhere in the schema.

---

## 6. Versioned Migrations

Database version is `7`. Migrations run in `DatabaseService._onUpgrade()` and are applied sequentially based on `oldVersion`. Each `if (oldVersion < N)` block is cumulative — older version blocks also run when upgrading from a very old version.

### Migration History

| Version | Changes |
|---------|---------|
| v2 | Student table rebuild (activity removal) |
| v3 | Drop `users` table |
| v4 | Create core tables (institutions, users, memberships, faculties, departments, academic_programs, semesters) |
| v5 | Create `auth_tokens` table |
| v6 | Rebuild `attendance_records` table |
| v7 | Rename `students.full_name` → `name`; make `admission_number` nullable; add unique constraints; replace `courses.is_active` with `status`; add `lecture_sessions.start_at`/`end_at`; remove `attendance_records.status`; make `academic_sessions.institution_id` NOT NULL; make `levels.academic_program_id` NOT NULL |

### Migration Pattern

For table schema changes that SQLite cannot perform via `ALTER TABLE` (e.g., renaming columns, changing nullability, adding constraints), the migration uses a **temp table copy pattern**:

1. Copy existing data to a temp table
2. Drop the old table
3. Create the new table with the desired schema
4. Copy data back from the temp table
5. Drop the temp table

For simple column additions, `ALTER TABLE ... ADD COLUMN` is used directly.

### Data Preservation

All migrations preserve existing data. No migration drops data without first copying it to a temp table and restoring it. UUIDs are preserved across rebuilds.

---

## 7. Feature Service Database Access

Feature services access the database through `DatabaseService.instance`:

```dart
class StudentService {
  StudentService._();
  static final StudentService instance = StudentService._();
  final DatabaseService _databaseService = DatabaseService.instance;

  Future<List<Student>> getStudents() async {
    final db = await _databaseService.database;
    final result = await db.query(StudentTable.tableName, ...);
    return result.map((e) => Student.fromMap(e)).toList();
  }
}
```

### Service Pattern

| Aspect | Convention |
|--------|-----------|
| Instantiation | Singleton (`static final instance`) |
| Constructor | Private (`ServiceName._()`) |
| Database access | Via `DatabaseService.instance.database` |
| SQL | `sqflite` API (`db.query`, `db.insert`, `db.update`, `db.delete`, `db.rawQuery`, `db.rawInsert`) |
| Model mapping | `Model.fromMap(Map)` and `Model.toMap()` |

### Transaction Support

Services support optional `DatabaseExecutor` injection for transactional operations:

```dart
Future<StudentResult> createStudent(
  Student student, {
  DatabaseExecutor? executor,
}) async {
  final db = executor ?? await _databaseService.database;
  // ... use db for all operations ...
}
```

When an `executor` is provided, all operations within that call share the same database connection, enabling transactional behaviour. Callers can wrap multiple service calls in a `db.transaction()` block.

### When Transactions Are Necessary

Transactions should be used when:
1. Multiple related inserts/updates must succeed or fail together (e.g., creating a record and recording it in the sync outbox)
2. Data consistency across multiple tables must be guaranteed

The `SyncOutboxService` methods accept an optional `executor` parameter precisely so they can participate in transactions initiated by feature services.

---

## 8. Database vs Service vs Provider Responsibilities

| Layer | Responsibility | Example |
|-------|---------------|---------|
| `DatabaseService` | Connection management, schema creation, migrations, FK enforcement | `openDatabase()`, `_onCreate()`, `_onUpgrade()` |
| Feature `tables/*_table.dart` | SQL schema definitions (constants only) | `CREATE TABLE` statement strings |
| Feature `services/*_service.dart` | Feature-specific queries, CRUD, business rules | `getStudents()`, `createStudent()`, `deleteStudent()` |
| Feature `providers/*_provider.dart` | Presentation state, coordinates service calls, error/loading state | `loadStudents()`, `createStudent()` + `notifyListeners()` |
| Feature `models/*.dart` | Data objects with `fromMap`/`toMap`/`copyWith` | `Student.fromMap(dbRow)` |
| UI (`pages/`, `dialogs/`, `widgets/`) | Rendering and user interaction only | `StudentPage`, `StudentFormDialog` |

**Key rule:** UI components never access `DatabaseService` directly. They call providers, which call services, which access the database.

---

## 9. Synchronisation Outbox Relationship

**Table:** `sync_outbox`  
**Location:** `core/sync/tables/sync_outbox_table.dart`  
**Model:** `core/sync/models/sync_outbox.dart`  
**Service:** `core/sync/services/sync_outbox_services.dart`

The sync outbox records pending create/update operations for records that need to be synchronised with the Laravel backend.

### Schema

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| `id` | `INTEGER` | NO | Primary key, `AUTOINCREMENT` |
| `table_name` | `TEXT` | NO | Name of the source table |
| `record_uuid` | `TEXT` | NO | UUID of the record |
| `operation` | `TEXT` | NO | `'create'` or `'update'` (CHECK constraint) |
| `created_at` | `TEXT` | NO | ISO 8601 timestamp |
| `UNIQUE(table_name, record_uuid)` | | | Prevents duplicate pending entries |

### Operations

| Method | Purpose |
|--------|---------|
| `recordCreated()` | Records a new create operation (DO NOTHING on conflict) |
| `recordUpdated()` | Records an update (preserves 'create' if already present) |
| `getPendingEntries()` | Retrieves all pending entries, optionally filtered |
| `getPendingGrouped()` | Groups entries by table and operation |
| `removePendingEntry()` | Removes an entry after Laravel processes it |
| `cancelUnsyncedCreation()` | Removes a 'create' entry if the record was deleted locally before sync |

### Relationship to Local Database Operations

When a feature service creates or updates a record, it should also record the operation in the sync outbox. Because both the data change and the sync outbox entry can share a `DatabaseExecutor`, they can be committed atomically in a transaction.

No background synchronisation worker or Laravel API client has been implemented yet. The sync outbox infrastructure exists but is not yet connected to a remote synchronisation process.

---

## 10. Token Storage

**Table:** `auth_tokens`  
**Service:** `core/security/secure_token_storage.dart`  
**Encryption:** `core/security/token_encryption_service.dart` (AES-256-GCM)

Authentication tokens are stored encrypted in the `auth_tokens` table (single row, `id = 1`). The encryption key is also stored in the same table. Operations: `storeToken()`, `getToken()`, `hasToken()`, `deleteToken()`.

---

## 11. Unresolved Items

The following database-related items are not yet implemented:

1. **Synchronisation client** — No code connects the sync outbox to the Laravel backend API.
2. **Authentication API integration** — Token storage exists locally, but no login/token refresh flow against Laravel.
3. **Database seeding** — No seed data mechanism exists.
4. **Database backup/restore** — No backup or restore functionality beyond `deleteDatabaseFile()`.
5. **Index optimisation** — No additional indexes beyond those implied by `UNIQUE` and foreign key constraints.
