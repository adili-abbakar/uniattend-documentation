# Flutter Folder Structure — UniAttend

**Project root:** `attendance_management_system/`
**Source root:** `attendance_management_system/lib/`

---

## 1. Top-Level Directory Overview

The `lib/` directory is organised into five top-level directories:

| Directory | Purpose |
|-----------|---------|
| `app/` | Application-wide configuration (theming) |
| `core/` | Shared utilities, widgets, security, and services used across features |
| `data/` | Data layer — database service and related data access |
| `features/` | Feature-based organisation of domain-specific code |
| `main.dart` | Application entry point — initialisation, dependency injection, root widget |

```
lib/
├── main.dart
├── app/
│   └── theme/
│       └── app_theme.dart
├── core/
│   ├── buttons/
│   ├── constants/
│   ├── dialogs/
│   ├── responsive/
│   ├── security/
│   ├── services/
│   ├── sync/
│   ├── table/
│   ├── utils/
│   └── widgets/
├── data/
│   └── database/
│       └── database_service.dart
└── features/
    ├── academic_programs/
    ├── academic_session/
    ├── attendance/
    │   ├── attendance/
    │   ├── lecture_session/
    │   └── verification/
    ├── auth/
    ├── courses/
    │   └── enrollments/
    ├── dashboard/
    ├── departments/
    ├── faculties/
    ├── institution_memberships/
    ├── institutions/
    ├── levels/
    ├── qr/
    ├── reports/
    ├── scanner/
    ├── semesters/
    ├── students/
    │   └── import/
    ├── users/
    └── welcome/
```

---

## 2. `app/` — Application Configuration

**Purpose:** Application-wide cross-cutting configuration that is not feature-specific.

**Contents:**
- `app/theme/app_theme.dart` — `AppTheme` class defining `lightTheme` and `darkTheme` (Material3 color scheme, typography, component themes)

**Convention:** The `app/` directory holds only application-level configuration. It does not contain business logic, data access, or feature code. If it grows beyond theming, new subdirectories may be added only for genuinely application-wide concerns.

---

## 3. `core/` — Shared Infrastructure

**Purpose:** Code that is genuinely shared across multiple features. `core/` is not a catch-all; it contains only functionality used by two or more features, or infrastructure that has no single feature owner.

### Subdirectory Responsibilities

| Subdirectory | Contents | Responsibility |
|-------------|----------|----------------|
| `buttons/` | `app_icon_button.dart`, `app_outlined_button.dart`, `app_text_button.dart`, `buttons.dart`, `danger_button.dart`, `loading_button.dart`, `primary_button.dart`, `secondary_button.dart` | Reusable, themed button widgets used across feature UIs |
| `constants/` | `file_types.dart` | Application-wide constant values (file type groups for pickers) |
| `dialogs/` | `app_form_dialog.dart`, `delete_confirmation_dialog.dart` | Reusable dialog shells used by multiple features |
| `responsive/` | `app_responsive.dart` | Responsive layout helpers (spacing, radius, breakpoints) |
| `security/` | `secure_token_storage.dart`, `token_encryption_service.dart` | Encrypted authentication token storage (AES-256-GCM) in SQLite |
| `services/` | `file_save_service.dart` | Cross-platform file save dialogs (desktop + mobile) |
| `sync/` | `models/sync_outbox.dart`, `services/sync_outbox_services.dart`, `tables/sync_outbox_table.dart` | Offline-first synchronisation outbox — records pending create/update operations |
| `table/` | `app_data_table.dart`, `app_table_row.dart`, `table.dart` | Reusable data table widget and column/row abstractions |
| `utils/` | `uuid_util.dart`, `validators.dart` | UUID v4 generation and form field validation helpers |
| `widgets/` | `app_bar_widget.dart`, `app_drawer.dart`, `empty_state.dart`, `widgets.dart` (barrel export) | Reusable UI widgets (app bar, drawer, empty state) |

### When Code Belongs in `core/`

Code is placed in `core/` only when:
1. It is imported by two or more features, **and**
2. It has no domain-specific business logic tied to a single feature.

Examples already in `core/`:
- `UuidUtil.generate()` — used by multiple feature models for UUID creation
- `Validators.required()` — used by multiple feature forms
- `AppDataTable` — used by multiple feature list pages
- `SyncOutboxService` — used by the synchronisation layer across features

Code that is used by only one feature belongs in that feature's directory, not in `core/`.

### Barrel Exports

Some `core/` subdirectories use barrel exports (`library;` + `export '...'`):
- `core/widgets/widgets.dart` — exports all widget files
- `core/buttons/buttons.dart` — exports all button files

Barrel exports are used only when a directory contains multiple related files that are imported together frequently.

---

## 4. `data/` — Data Layer

**Purpose:** The data access layer. Contains the central database service that owns SQLite initialisation, migrations, and connection management.

**Contents:**
- `data/database/database_service.dart` — `DatabaseService` singleton that manages the SQLite database (version 7), table creation, versioned migrations, foreign-key enforcement (`PRAGMA foreign_keys = ON`), and database path resolution per platform.

**Convention:** The `data/` directory currently contains only the database service. Feature-specific table definitions live in their respective feature directories under `features/*/tables/`, not in `data/`. The database service imports all feature table definitions and is responsible for creating/migrating them in the correct order.

---

## 5. `features/` — Feature-Based Organisation

**Purpose:** Domain-specific code organised by feature. Each feature directory contains the models, providers, services, tables, pages, dialogs, widgets, and results for that feature.

### Feature Directory Convention

Features follow a consistent internal structure, but **not every feature contains every subdirectory**. Subdirectories are created only when the feature has code of that type:

| Subdirectory | Purpose | Example Features |
|-------------|---------|------------------|
| `models/` | Data model classes (Dart classes with `fromMap`, `toMap`, `copyWith`, `create`, `empty`) | All features with database tables |
| `providers/` | `ChangeNotifier`-based state management | `students`, `courses`, `levels`, `academic_session`, `attendance`, `qr`, `reports` |
| `services/` | Database access and business logic (singleton pattern) | `students`, `courses`, `levels`, `academic_session`, `attendance`, `reports` |
| `tables/` | SQLite `CREATE TABLE` schema definitions | All features with database tables |
| `pages/` | Full-screen route pages | `students`, `courses`, `levels`, `academic_session`, `attendance`, `qr`, `reports` |
| `dialogs/` | Modal dialog widgets | `students`, `courses`, `levels`, `academic_session`, `qr`, `reports` |
| `widgets/` | Reusable UI widgets scoped to the feature | `students`, `courses`, `levels`, `qr`, `reports` |
| `results/` | Result objects returned by service operations | `students`, `courses`, `academic_session`, `qr` |
| `helpers/` | Feature-specific helper classes/functions | `attendance/verification`, `dashboard` |
| `enums/` | Feature-specific enum types | `qr` |
| `constants/` | Feature-specific constants | `qr` |
| `pages/` + subfeatures | Nested pages for specialised subfeatures | `attendance/attendance/pages/`, `attendance/lecture_session/pages/` |
| `import/` | Import workflow (CSV/Excel) | `students/import/` |

### Nested Features and Subfeatures

Some features contain nested subfeatures when the domain naturally decomposes:

**`attendance/`** contains three subfeatures:
- `attendance/` — attendance record capture
- `lecture_session/` — lecture session management
- `verification/` — attendance verification

Each subfeature has its own `models/`, `providers/`, `services/`, `tables/`, `pages/`, `dialogs/`, `widgets/`, and `helpers/` as needed.

**`courses/`** contains:
- `enrollments/` — course student enrolment management with its own `models/`, `providers/`, `services/`, `tables/`, `dialogs/`, `widgets/`

**`students/`** contains:
- `import/` — student import from CSV/Excel with its own `models/`, `providers/`, `services/`, `results/`, `utils/`, `widgets/`, `dialogs/`

### When to Create a New Feature Directory

Create a new feature directory when:
1. A distinct domain concept emerges (e.g., `qr/`, `reports/`, `scanner/`)
2. The feature has its own database table(s)
3. The feature has its own UI pages and state management

### When to Add Subdirectories Within a Feature

Add a subdirectory within a feature only when:
1. The feature has 3+ files of that category (e.g., multiple models → `models/`)
2. A distinct subdomain exists within the feature (e.g., `courses/enrollments/`)
3. An import/export workflow needs isolation (e.g., `students/import/`)

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Directory names | `lowercase_with_underscores` | `academic_programs`, `institution_memberships` |
| File names | `lowercase_with_underscores.dart` | `student_table.dart`, `student_provider.dart` |
| Class names | `PascalCase` | `Student`, `StudentProvider`, `StudentService`, `StudentTable` |
| Model classes | Feature name + domain noun | `Student`, `Course`, `LectureSession` |
| Provider classes | Feature name + `Provider` | `StudentProvider`, `CourseProvider` |
| Service classes | Feature name + `Service` | `StudentService`, `CourseService` |
| Table classes | Feature name + `Table` | `StudentTable`, `CourseTable` |
| Result classes | Feature name + `Result` | `StudentResult`, `QrExportResult` |
| Dialog classes | Feature name + purpose + `Dialog` | `StudentFormDialog` |
| Page classes | Feature name + `Page` | `StudentPage`, `QrPreviewPage` |
| Widget classes | Feature name + purpose + `Widget` | `StudentTable` widget, `StudentSearchBar` |

---

## 6. Role Summary

| Layer | Responsibility | Direct DB Access? |
|-------|---------------|-------------------|
| `main.dart` | App entry point, DI, database initialisation, provider registration | No (via `DatabaseService`) |
| `app/` | Theming only | No |
| `core/` | Shared utilities, widgets, security, sync infrastructure | `SyncOutboxService` and `SecureTokenStorage` yes; UI utilities no |
| `data/database_service.dart` | SQLite connection, migrations, table creation | Yes (sole owner) |
| Feature `services/` | Feature-specific database queries and business logic | Yes (via `DatabaseService`) |
| Feature `providers/` | Presentation state, coordinates service calls, UI event handling | No (delegates to service) |
| Feature `models/` | Data transfer objects with serialization | No |
| Feature `tables/` | SQL schema definitions (constants only) | No |
| Feature `pages/`/`dialogs/`/`widgets/` | UI rendering and user interaction | No |

**Key constraint:** UI components (pages, dialogs, widgets) do not directly perform database operations. They call providers, which call services, which access the database through `DatabaseService`.

---

## 7. Unresolved Architectural Decisions

The following items are not yet resolved in the current implementation:

1. **Synchronisation implementation** — The `sync_outbox` table and `SyncOutboxService` exist, but no Laravel synchronisation client or background sync worker has been implemented.
2. **Authentication flow** — `AuthTokenTable` and `SecureTokenStorage` exist for local token storage, but no authentication API integration or login UI has been built.
3. **Repository/use-case layers** — Deliberately absent per architectural decision; may be reconsidered if feature complexity grows.
4. **Feature barrel exports** — Only `qr/` and `core/widgets/`/`core/buttons/` use barrel exports; other features import files directly.