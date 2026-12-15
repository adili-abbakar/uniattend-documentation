# Security and Multi-Tenancy Architecture — UniAttend

## 1. Security Architecture and Trust Boundaries

### 1.1 System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            TRUST BOUNDARIES                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐         ┌────────────────────────────────────────────┐   │
│  │   Flutter    │         │                Laravel                      │   │
│  │  (Client)    │◄───────►│           (Server Authority)                │   │
│  │              │  HTTPS  │                                            │   │
│  │ • SQLite     │         │ • MySQL (Central DB)                       │   │
│  │ • AES-256    │         │ • Sanctum Tokens                           │   │
│  │   GCM Token  │         │ • Policy Authorization                     │   │
│  │   Storage    │         │ • Device Registry                          │   │
│  │ • Offline    │         │ • Sync Checkpoints                         │   │
│  │   Queue      │         │ • Rate Limiting                            │   │
│  └──────────────┘         └────────────────────────────────────────────┘   │
│         │                              ▲                                    │
│         │                              │                                    │
│         ▼                              │                                    │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                    NETWORK BOUNDARY (HTTPS/TLS)                    │    │
│  │  • All API communication over HTTPS                                │    │
│  │  • Sanctum Bearer tokens in Authorization header                   │    │
│  │  • No credentials transmitted in URL/query params                  │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Trust Assumptions

| Component | Trust Level | Rationale |
|-----------|-------------|-----------|
| Laravel Server | **Full Trust** | Central authority for authentication, authorization, data ownership, device management |
| Flutter Client | **Zero Trust** | Treated as untrusted; all authorization decisions made server-side; local data is cached copy only |
| Network | **Untrusted** | All communication over HTTPS; tokens never in URLs; TLS termination at load balancer |
| Local SQLite | **Untrusted Storage** | Encrypted token storage; data can be read by user; no sensitive credentials stored |
| Device Hardware | **Untrusted** | No hardware-backed keystore dependency; encryption key stored alongside ciphertext |

### 1.3 Security Principles

1. **Server-Side Authority**: Laravel is the single source of truth for authentication, permissions, and data ownership. Flutter never makes authorization decisions.
2. **Defense in Depth**: Policies at model level, middleware at route level, token validation at request level.
3. **Least Privilege**: Users access only their institution's data through active memberships.
4. **Audit Trail**: Device registration, revocation, and sync checkpoints provide operational visibility.
5. **Fail Secure**: Invalid/expired/revoked tokens deny access; offline mode restricts to already-authorized data.

---

## 2. Global Identity and Institution Memberships

### 2.1 User Account Model

```php
// Laravel: app/Models/User.php
class User extends Authenticatable
{
    use HasFactory, Notifiable, HasUuid, SoftDeletes;

    protected $fillable = [
        'name', 'email', 'password', 'is_super_user', 'status', 'uuid'
    ];

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
            'is_super_user' => 'boolean',
            'status' => AccountStatus::class,  // String-backed enum
        ];
    }

    public function memberships()
    {
        return $this->hasMany(InstitutionMembership::class);
    }
}
```

**AccountStatus Enum** (string-backed):
```php
enum AccountStatus: string {
    case ACTIVE = 'active';
    case INACTIVE = 'inactive';
    case SUSPENDED = 'suspended';
}
```

### 2.2 Institution Membership (The Tenancy Link)

```php
// Migration: 2026_12_02_175033_create_institution_memberships_table.php
Schema::create('institution_memberships', function (Blueprint $table) {
    $table->id();
    $table->string("uuid", 36)->unique()->after("id");
    $table->foreignId('user_id')->constrained('users')->restrictOnDelete();
    $table->foreignId('institution_id')->constrained('institutions')->restrictOnDelete();
    $table->enum('role', ['admin', 'lecturer'])->default('lecturer');
    $table->enum('status', ['active', 'inactive'])->default('active');
    $table->timestamp('joined_at')->useCurrent();
    $table->timestamps();
    $table->softDeletes();
    $table->unique(['user_id', 'institution_id']);
});
```

**MembershipStatus Enum**:
```php
enum MembershipStatus: string {
    case ACTIVE = 'active';
    case INACTIVE = 'inactive';
}
```

**InstitutionRole Enum**:
```php
enum InstitutionRole: string {
    case ADMIN = 'admin';
    case LECTURER = 'lecturer';
}
```

### 2.3 Key Properties

| Property | Description |
|----------|-------------|
| **Global User** | One `users` record per person; not institution-specific |
| **Multi-Institution** | One user → many `institution_memberships` |
| **Role per Institution** | `admin` or `lecturer` per membership |
| **Status per Membership** | `active` / `inactive` per membership |
| **Super User** | `is_super_user` boolean on global user; bypasses institution checks |
| **Account Status** | `active` / `inactive` / `suspended` on global user; affects all institutions |

### 2.4 Flutter Local Schema (Partial)

```dart
// lib/features/users/tables/user_table.dart - CURRENT (INCOMPLETE)
class UserTable {
    static const String createTable = '''
    CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        uuid TEXT NOT NULL UNIQUE,
        name TEXT NOT NULL,
        email TEXT NOT NULL UNIQUE,
        is_super_user INTEGER NOT NULL DEFAULT 0,
        created_at TEXT NOT NULL,
        updated_at TEXT NOT NULL,
        deleted_at TEXT
    )
    ''';
}
// MISSING: status column (AccountStatus)

/// lib/features/institution_memberships/tables/institution_membership_table.dart - CURRENT (INCOMPLETE)
class InstitutionMembershipTable {
    static const String createTable = '''
    CREATE TABLE institution_memberships (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        uuid TEXT NOT NULL UNIQUE,
        user_id INTEGER NOT NULL,
        institution_id INTEGER NOT NULL,
        role TEXT NOT NULL,
        status TEXT NOT NULL,
        created_at TEXT NOT NULL,
        updated_at TEXT NOT NULL,
        deleted_at TEXT,
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT,
        FOREIGN KEY (institution_id) REFERENCES institutions(id) ON DELETE RESTRICT
    )
    ''';
}
// MISSING: joined_at column
// MISSING: UNIQUE(user_id, institution_id) composite constraint
```

**Status**: Flutter schema missing `users.status`, `institution_memberships.joined_at`, and composite unique constraint. Documented in `FLUTTER_DIAGNOSTIC_AUDIT.md` HIGH-003, HIGH-005.

---

## 3. Multi-Tenancy and Institution Data Isolation

### 3.1 Institution-Scoped Tables

All 14 shared domain tables are institution-scoped either directly or through relationships:

**Direct Institution FK (1 table):**
- `academic_sessions` → `institution_id`

**Indirect Institution Scope (13 tables via relationship chains):**

| Table | Institution Path |
|-------|------------------|
| `faculties` | `faculty.institution_id` |
| `departments` | `department.faculty.institution_id` |
| `academic_programs` | `program.department.faculty.institution_id` |
| `levels` | `level.program.department.faculty.institution_id` |
| `courses` | `course.level.program.department.faculty.institution_id` |
| `students` | `student.institution_id` (direct) + `student.academic_program` chain |
| `semesters` | `semester.academic_session.institution_id` |
| `course_students` | `course_student.course` chain + `course_student.student.institution_id` (both must match) |
| `lecture_sessions` | `lecture_session.course` chain + `lecture_session.semester.academic_session.institution_id` + `lecture_session.institution_membership.institution_id` (all three must match) |
| `attendance_records` | `attendance_record.course_student` chain + `attendance_record.lecture_session` chain (both must match) |

### 3.2 Policy Enforcement Pattern

Every institution-scoped policy validates ownership through the relationship chain:

```php
// Example: LectureSessionPolicy::getInstitution()
private function getInstitution(LectureSession $lectureSession): ?Institution
{
    $course = $lectureSession->course;
    $semester = $lectureSession->semester;
    $membership = $lectureSession->institutionMembership;

    // All three paths must resolve to the SAME institution
    $programInstitution = $course->level->academicProgram->department->faculty->institution;
    $courseInstitution = $semester->academicSession->institution;
    $membershipInstitution = $membership->institution;

    if ($programInstitution->id !== $courseInstitution->id
        || $programInstitution->id !== $membershipInstitution->id) {
        return null;  // Cross-institution data corruption detected
    }

    return $courseInstitution;
}
```

### 3.3 Cross-Institution Protection

| Protection Layer | Implementation |
|------------------|----------------|
| **Database FKs** | `restrictOnDelete()` on all domain FKs; `setNullOnDelete()` only on `students.admission_session_id` |
| **Policy Checks** | Every policy method validates institution ownership before any operation |
| **Sync Scoping** | `DeviceSyncState` scoped to `device_id + institution_id + scope_key` |
| **API Responses** | Laravel controllers must filter by authenticated user's active memberships |
| **Flutter Isolation** | Account switching never exposes previous account's cached data |

### 3.4 Tables Without Institution Scope (Platform-Level)

| Table | Scope | Reason |
|-------|-------|--------|
| `users` | Platform | Global accounts |
| `institutions` | Platform | Tenancy roots |
| `devices` | User | Owned by user, not institution |
| `device_sync_states` | Device + Institution | Per-device per-institution checkpoints |
| `personal_access_tokens` | User | Sanctum tokens |
| `cache`, `jobs`, `sessions`, `password_reset_tokens` | Platform | Framework tables |

---

## 4. Roles, Permissions and Authorization Responsibilities

### 4.1 Role Hierarchy

```
SUPER USER (Platform)
    │
    ├── Full access to all institutions
    ├── Manage super users
    ├── Manage platform settings
    ├── View platform activity logs
    └── Force delete any resource
        │
        ▼
INSTITUTION ADMIN (Per Institution)
    │
    ├── View all institution resources
    ├── Create/update/delete academic structure (faculty, dept, program, session, semester, level, course)
    ├── Manage institution memberships
    ├── Manage students
    ├── Manage course enrolments
    ├── Manage lecture sessions
    ├── Manage attendance records (all)
    └── Cannot force delete (soft delete only)
        │
        ▼
LECTURER (Per Institution, Per Membership)
    │
    ├── View institution resources (read-only)
    ├── Create/update lecture sessions ASSIGNED TO THEIR MEMBERSHIP
    ├── Manage attendance records FOR THEIR ASSIGNED LECTURE SESSIONS
    ├── Cannot manage academic structure
    ├── Cannot manage memberships
    ├── Cannot manage students
    └── Cannot manage course enrolments
```

### 4.2 Permission Matrix (Verified from Policies)

| Operation | Super User | Institution Admin | Lecturer (Assigned) | Lecturer (Unassigned) |
|-----------|------------|-------------------|---------------------|----------------------|
| View Institution | ✅ | ✅ | ✅ | ✅ |
| Create Faculty/Dept/Program/Session/Semester/Level/Course | ✅ | ✅ | ❌ | ❌ |
| Update Academic Structure | ✅ | ✅ | ❌ | ❌ |
| Delete Academic Structure | ✅ | ✅ | ❌ | ❌ |
| Manage Memberships | ✅ | ✅ | ❌ | ❌ |
| Manage Students | ✅ | ✅ | ❌ | ❌ |
| Manage Course Enrolments | ✅ | ✅ | ❌ | ❌ |
| Create Lecture Sessions | ✅ | ✅ | ❌* | ❌ |
| Update Lecture Sessions | ✅ | ✅ | ✅** | ❌ |
| Delete Lecture Sessions | ✅ | ✅ | ❌ | ❌ |
| Manage Attendance (All) | ✅ | ✅ | ❌ | ❌ |
| Manage Attendance (Assigned Sessions) | ✅ | ✅ | ✅ | ❌ |
| Manage Own Devices | ✅ | ✅ | ✅ | ✅ |
| Force Delete Any Resource | ✅ | ❌ | ❌ | ❌ |

\* `LectureSessionPolicy::create()` currently restricts to admins only — **INCONSISTENT** with sync contract allowing lecturer offline creation. Documented in `authorization-and-flutter-api-compatibility-report.md` P1-6.

\** `LectureSessionPolicy::update()` allows assigned lecturers (fixed 2026-12-15).

### 4.3 Policy Coverage Status

| Policy | Model | Status | Tests |
|--------|-------|--------|-------|
| `InstitutionPolicy` | Institution | ✅ Complete | ✅ |
| `InstitutionMembershipPolicy` | InstitutionMembership | ✅ Complete | ✅ |
| `FacultyPolicy` | Faculty | ✅ Complete | ✅ |
| `DepartmentPolicy` | Department | ✅ Complete | ✅ |
| `AcademicProgramPolicy` | AcademicProgram | ✅ Complete | ✅ |
| `AcademicSessionPolicy` | AcademicSession | ✅ Complete | ✅ |
| `SemesterPolicy` | Semester | ✅ Complete | ✅ |
| `LevelPolicy` | Level | ✅ Complete | ✅ |
| `StudentPolicy` | Student | ✅ Complete | ✅ |
| `CoursePolicy` | Course | ✅ Complete | ✅ |
| `CourseStudentPolicy` | CourseStudent | ✅ Complete | ✅ |
| `LectureSessionPolicy` | LectureSession | ✅ Complete* | ✅ |
| `AttendanceRecordPolicy` | AttendanceRecord | ✅ Complete | ✅ |
| `DevicePolicy` | Device | ✅ Complete | ✅ |
| `DeviceSyncStatePolicy` | DeviceSyncState | ✅ Complete | ✅ |
| `AttendancePolicy` | (none) | ⚠️ Empty stub | N/A |

* `LectureSessionPolicy::create()` restricts to admin — needs review for lecturer sync upload.

**Total**: 15 domain policies + 2 device policies + 4 platform Gates = 17 authorization entry points.

### 4.4 Missing Sync-Specific Policies

The following policies **DO NOT EXIST** but are required before API implementation:

| Policy | Purpose |
|--------|---------|
| `SyncUploadPolicy` | Per-record authorization for `POST /api/v1/sync/upload` |
| `SyncDownloadPolicy` | Institution-scoped data access for `POST /api/v1/sync/download` |
| `SyncCheckpointPolicy` | Device ownership verification for `POST /api/v1/sync/checkpoint` |

Documented in `authorization-and-flutter-api-compatibility-report.md` P2-10.

### 4.5 Policy Registration

**Current**: No explicit policy registration in `AppServiceProvider`. Laravel auto-discovers via naming convention (`App\Policies\{Model}Policy` → `App\Models\{Model}`).

**Risk**: Auto-discovery may fail if convention broken. Explicit registration recommended before API implementation.

---

## 5. Authentication and Sanctum Token Security

### 5.1 Laravel Sanctum Configuration

```php
// config/sanctum.php - CURRENT
return [
    'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', 'localhost,localhost:3000,127.0.0.1,127.0.0.1:8000,::1,...')),
    'guard' => ['web'],
    'expiration' => null,  // TOKENS NEVER EXPIRE BY DEFAULT
    'token_prefix' => env('SANCTUM_TOKEN_PREFIX', ''),
    'middleware' => [
        'authenticate_session' => AuthenticateSession::class,
        'encrypt_cookies' => EncryptCookies::class,
        'validate_csrf_token' => ValidateCsrfToken::class,
    ],
];
```

**Critical Finding**: `expiration: null` means **personal access tokens never expire** unless explicitly revoked. This is a security risk for long-lived Flutter tokens.

### 5.2 Authentication Flow

```
1. Flutter: POST /api/v1/auth/login { email, password, device }
2. Laravel: Validate credentials → Check AccountStatus::ACTIVE
3. Laravel: Create Sanctum Personal Access Token
4. Laravel: Register/Retrieve Device by installation_uuid
5. Laravel: Return { token, user, memberships, device }
6. Flutter: Store encrypted token via SecureTokenStorage
7. Flutter: Local session established
```

### 5.3 Token Characteristics

| Property | Value | Security Implication |
|----------|-------|---------------------|
| Type | Sanctum Personal Access Token | Opaque bearer token |
| Prefix | Configurable (default empty) | `SANCTUM_TOKEN_PREFIX` env var |
| Expiration | **None (null)** | ⚠️ Tokens valid indefinitely until revoked |
| Storage | `personal_access_tokens` table | Hashed in DB (`token` = hash) |
| Revocation | `token->delete()` or `revoked_at` on Device | Immediate effect on next request |
| Scope | Not used (all-or-nothing) | No granular scopes implemented |

### 5.4 Token Validation

- **Every protected request**: `auth:sanctum` middleware validates Bearer token
- **Token hash lookup**: Sanctum hashes incoming token, compares to `personal_access_tokens.token`
- **User resolution**: Token's `tokenable` relation returns `User` model
- **Account status**: NOT automatically checked by Sanctum — policies enforce `isActiveUser()`

### 5.5 Session Validation Endpoint

```
GET /api/v1/auth/me
Auth: Bearer token required

Response:
{
  "user": { "uuid", "name", "email", "is_super_user", "status" },
  "memberships": [{ "uuid", "institution", "role", "status", "joined_at" }]
}
```

Flutter should call this periodically or on app foreground to detect account status changes.

---

## 6. Flutter Local Token Protection

### 6.1 Approved Design (Implemented)

**Encryption**: AES-256-GCM via Dart `cryptography` package (pure Dart, no native deps)

**Storage**: SQLite `auth_tokens` table

```dart
// lib/features/auth/tables/auth_token_table.dart
CREATE TABLE auth_tokens (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    encrypted_token TEXT NOT NULL,
    encryption_key TEXT NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
)
```

**Key Management**: 
- New random 256-bit key generated per `storeToken()` call
- Key exported to base64url, stored alongside ciphertext
- Same key used for decryption via `importKey()`

**Implementation** (`lib/core/security/secure_token_storage.dart`):
```dart
class SecureTokenStorage {
  static final SecureTokenStorage instance = SecureTokenStorage._();
  
  Future<void> storeToken(String token) async {
    final key = await TokenEncryptionService.generateKey();
    final encrypted = await TokenEncryptionService.encrypt(token, key);
    final encodedKey = await TokenEncryptionService.exportKey(key);
    await db.insert('auth_tokens', {
      'id': 1,
      'encrypted_token': encrypted,
      'encryption_key': encodedKey,
      'created_at': now,
      'updated_at': now,
    }, conflictAlgorithm: ConflictAlgorithm.replace);
  }

  Future<String?> getToken() async { /* decrypt and return */ }
  Future<bool> hasToken() async { /* check existence */ }
  Future<void> deleteToken() async { /* remove row */ }
}
```

### 6.2 Security Limitations (MUST BE DOCUMENTED)

| Limitation | Risk | Mitigation |
|------------|------|------------|
| **Key stored with ciphertext** | Anyone with DB access can decrypt | App sandbox isolation; no OS keystore dependency (by design) |
| **Single token slot (id=1)** | No multi-account token storage | Account switching deletes old token first |
| **No hardware backing** | Root/jailbreak exposes key | Accepted trade-off for cross-platform simplicity |
| **No token expiration enforcement** | Flutter cannot detect expiry offline | Relies on server 401 response |
| **AES-GCM nonce reuse risk** | New key per `storeToken()` prevents reuse | Each token storage uses fresh key |

### 6.3 What Is NOT Stored

- ❌ User passwords (never leave Laravel)
- ❌ Refresh tokens (Sanctum doesn't use them)
- ❌ Biometric/OS credential manager integration
- ❌ Multiple account tokens simultaneously

### 6.4 Current Implementation Status

| Component | Status |
|-----------|--------|
| `TokenEncryptionService` | ✅ Implemented (AES-256-GCM) |
| `SecureTokenStorage.storeToken()` | ✅ Implemented |
| `SecureTokenStorage.getToken()` | ✅ Implemented (fixed 2026-12-15) |
| `SecureTokenStorage.hasToken()` | ✅ Implemented |
| `SecureTokenStorage.deleteToken()` | ✅ Implemented |
| `auth_tokens` table registration | ✅ Registered in `database_service.dart` |
| Multi-account token support | ❌ Not implemented (single slot) |

---

## 7. Device Registration, Authorization and Revocation

### 7.1 Device Model (Laravel)

```php
// Migration: 2026_12_04_115019_create_devices_table.php
Schema::create('devices', function (Blueprint $table) {
    $table->id();
    $table->uuid('uuid')->unique();
    $table->uuid('installation_uuid')->unique();  // Stable per app install
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('device_name');
    $table->string('platform', 30);  // android, ios, windows, macos, linux
    $table->string('app_version', 30)->nullable();
    $table->dateTime('last_seen_at')->nullable();
    $table->dateTime('revoked_at')->nullable();  // NULL = active
    $table->timestamps();
});
```

**DevicePolicy**: Users can only access their own devices (`$device->user_id === $user->id`)

### 7.2 Device Registration Flow

```
1. Flutter generates installation_uuid (UUID v4) on first launch
2. Flutter sends login request with device info:
   { installation_uuid, device_name, platform, app_version }
3. Laravel: Find Device by installation_uuid
   - Found & not revoked: Update device_name/platform/app_version, link to user
   - Found & revoked: Return 403 DEVICE_REVOKED
   - Not found: Create new Device linked to user
4. Laravel returns device info in login response
5. Flutter stores device_uuid locally for sync requests
```

### 7.3 Device Sync State (Checkpoints)

```php
// Migration: 2026_12_04_115020_create_device_sync_states_table.php
Schema::create('device_sync_states', function (Blueprint $table) {
    $table->id();
    $table->uuid('uuid')->unique();
    $table->foreignId('device_id')->constrained()->cascadeOnDelete();
    $table->foreignId('institution_id')->constrained()->restrictOnDelete();
    $table->string('scope_key', 100);  // e.g., "full", "academic_session:123"
    $table->foreignId('academic_session_id')->nullable()->constrained()->restrictOnDelete();
    $table->dateTime('last_downloaded_at')->nullable();
    $table->dateTime('last_uploaded_at')->nullable();
    $table->dateTime('last_full_sync_at')->nullable();
    $table->timestamps();
    $table->unique(['device_id', 'institution_id', 'scope_key'], 'device_sync_scope_unique');
});
```

### 7.4 Device Revocation

| Trigger | Laravel Action | Flutter Response |
|---------|----------------|------------------|
| Admin revokes via dashboard | `device->revoked_at = now()` | Next sync: 403 `DEVICE_REVOKED` → clear token, redirect to login |
| Admin deletes device | `device->delete()` (cascades to sync_states) | Same as revocation |
| User logs out | Token revoked, device remains | Local token deleted, device stays registered |

### 7.5 Revoked Device Re-registration (APPROVED DECISION)

**Decision**: Allow re-registration with new Device record.

```
Revoked Device (installation_uuid = "abc-123")
    │
    ├─ Old Device record: revoked_at = 2026-12-01, uuid = "dev-old"
    │
    ▼
User re-installs app / logs in again
    │
    ├─ Flutter sends same installation_uuid "abc-123"
    │
    ▼
Laravel finds revoked Device → Returns 403 DEVICE_REVOKED
    │
    ▼
Flutter clears token, shows login screen
    │
    ▼
User logs in again → Laravel creates NEW Device record
    │
    ├─ New Device: installation_uuid = "abc-123", uuid = "dev-new", revoked_at = NULL
    │
    ▼
Full provisioning required (new checkpoints, new data download)
```

**Key Principle**: Old device UUID remains revoked permanently. New registration = new device UUID. No silent reactivation.

### 7.6 Device Authorization Summary

| Concept | Scope | Revocation Effect |
|---------|-------|-------------------|
| **Device Registration** | Per installation_uuid | Creates Device record linked to user |
| **Auth Token** | Per login session | Sanctum token; revoked on logout or device revocation |
| **Device Revocation** | Per Device record | Blocks sync; forces re-authentication; old device stays revoked |
| **Sync Checkpoints** | Per Device + Institution + Scope | Tied to Device; revoked device loses checkpoints |

---

## 8. Account Switching and Local Data Isolation

### 8.1 Approved Account Isolation Design

> **One active account per installation.** Only one lecturer may be actively logged in at a time. Logging out deletes authentication credentials but retains academic data. Cached data must remain associated with its appropriate account and institution context. Switching accounts must never expose another account's private or unauthorized cached data. Pending outbox records must remain isolated and must never be uploaded under another account.

### 8.2 Isolation Mechanisms

| Mechanism | Implementation |
|-----------|----------------|
| **Token Isolation** | Single `auth_tokens` row (id=1); `deleteToken()` on logout/switch |
| **Data Association** | All domain records linked to institution via FKs; user context via membership |
| **Outbox Isolation** | `sync_outbox` entries created under current account; never re-used after switch |
| **Provisioning Flag** | `provisioning_complete` per account; reset on new login |
| **Sync Checkpoints** | Tied to Device + Institution; new account = new membership = different institution scope |

### 8.3 Account Switch Sequence

```
1. User initiates logout / account switch
2. Flutter: POST /api/v1/auth/logout (if online) → Laravel revokes token
3. Flutter: SecureTokenStorage.deleteToken() → removes auth_tokens row
4. Flutter: Clears in-memory session, membership selection
5. Flutter: Shows login screen
6. New user logs in → New token stored, new provisioning starts
7. Old academic data REMAINS in SQLite but is NOT accessible
   - No UI shows previous user's data
   - Sync outbox is empty (cleared on logout or new account)
   - New provisioning downloads data for NEW user's memberships
```

### 8.4 Data Retention After Logout

| Data | Retained? | Accessible After Switch? |
|------|-----------|--------------------------|
| Auth token | ❌ Deleted | N/A |
| Institution data (faculties, courses, etc.) | ✅ Yes | ❌ No (different memberships) |
| Session data (students, enrolments, sessions) | ✅ Yes | ❌ No (different institution) |
| Attendance records | ✅ Yes | ❌ No (different lecture sessions) |
| Sync outbox | ✅ Yes* | ❌ No (never uploaded under new account) |
| Sync checkpoints | ✅ Yes (server-side) | ❌ No (different device/institution) |

*Outbox entries remain but `sync_outbox` has no account linkage — **implementation must ensure** they are never uploaded after account switch.

### 8.5 Flutter Schema Gap

Current Flutter schema has **no account identifier** on domain tables. Isolation relies on:
- App-level logic (only one account active)
- Full re-provisioning on new login (overwrites/upserts by UUID)
- No cross-account queries in Flutter code

**Risk**: If implementation bug allows cross-account query, data leaks. Recommendation: Add `account_id` or `user_uuid` column to all domain tables for defense-in-depth (DEFERRED).

---

## 9. Offline Security and Authorization Limitations

### 9.1 Offline Operation Model

```
┌─────────────────────────────────────────────────────────────────┐
│                    OFFLINE SECURITY MODEL                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  AUTHENTICATED + ONLINE          AUTHENTICATED + OFFLINE       │
│  ┌─────────────────────┐         ┌─────────────────────┐       │
│  │ • Full API access   │         │ • Read cached data  │       │
│  │ • Token validated   │         │ • Write to SQLite   │       │
│  │ • Permissions checked│        │ • Queue in outbox   │       │
│  │ • Fresh data sync   │         │ • NO token validation│       │
│  │ • Revocation checked│         │ • NO permission     │       │
│  └─────────────────────┘         │   re-verification   │       │
│                                  └─────────────────────┘       │
│                                                                 │
│  UNAUTHENTICATED (NO TOKEN)                                    │
│  ┌─────────────────────┐                                       │
│  │ • Login screen only │                                       │
│  │ • No cached data    │                                       │
│  │ • No offline access │                                       │
│  └─────────────────────┘                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 9.2 What Works Offline

| Operation | Allowed? | Notes |
|-----------|----------|-------|
| View cached institution data | ✅ | Faculties, departments, courses, etc. |
| View cached session data | ✅ | Students, enrolments, lecture sessions |
| Create attendance records | ✅ | Queued in `sync_outbox` |
| Create lecture sessions | ✅ | Queued in `sync_outbox` (if policy allows) |
| Update own lecture sessions | ✅ | Queued in `sync_outbox` |
| Delete attendance records | ✅ | Soft delete locally; queued in `sync_outbox` |

### 9.3 What Does NOT Work Offline

| Operation | Reason |
|-----------|--------|
| Initial login | Requires Laravel credential validation |
| Token validation | Requires Laravel |
| Device registration | Requires Laravel |
| Provisioning (first data download) | Requires Laravel |
| Sync upload/download | Requires network |
| Permission changes detection | Requires Laravel |
| Device revocation detection | Requires Laravel |
| Account status changes | Requires Laravel |

### 9.4 Offline Authorization Limitations (UNRESOLVED)

| Limitation | Status | Decision Needed |
|------------|--------|-----------------|
| **No offline token expiry** | Tokens valid until server rejects | Accept? Set `sanctum.expiration`? |
| **No offline lease period** | No max offline duration defined | Define max offline days before forced re-auth? |
| **Permission changes undetected** | User may lose role but still edit locally | Detect on next sync; reject conflicting uploads |
| **Device revocation undetected** | Revoked device works offline until sync | Accept? Local revocation check? |
| **Account suspension undetected** | Suspended account works offline until sync | Accept? |
| **Data no longer authorized** | Cached data from old membership accessible | Clear on membership change detection? |

**Current Decision**: No offline lease or expiry period approved. Documented as **UNRESOLVED** in `provisioning-failure-and-recovery.md` §6a and `api-synchronization-contract.md` §15.

### 9.5 Recovery When Connectivity Returns

| Scenario | Server Response | Flutter Action |
|----------|-----------------|----------------|
| Token valid, permissions unchanged | 200 + data | Normal sync |
| Token expired | 401 `TOKEN_EXPIRED` | Clear token, redirect to login |
| Token revoked | 401 `TOKEN_INVALID` | Clear token, redirect to login |
| Account inactive/suspended | 403 `ACCOUNT_INACTIVE`/`SUSPENDED` | Clear token, redirect to login |
| Device revoked | 403 `DEVICE_REVOKED` | Clear token + local data, redirect to login |
| Membership removed | 403 `MEMBERSHIP_NOT_FOUND` | Clear token, redirect to login |
| Institution mismatch | 403 `TENANT_MISMATCH` | Clear token, redirect to login |
| Sync conflict | 409 `SYNC_CONFLICT` | Resolve per LWW strategy, notify user |

---

## 10. API Security and Protected Resources

### 10.1 HTTPS Requirements

- **All API communication MUST use HTTPS** (TLS 1.2+)
- Laravel `APP_URL` must be HTTPS in production
- Flutter must validate TLS certificates (no pinning bypass)
- No mixed content; no HTTP endpoints for API

### 10.2 Authentication Header

```
Authorization: Bearer <sanctum_token>
```

- Token in header only (never query string, never body)
- `Accept: application/json` required
- `Content-Type: application/json` for requests with body

### 10.3 Protected Routes (Planned)

```
Route::middleware('auth:sanctum')->group(function () {
    // Authentication
    POST   /api/v1/auth/logout
    GET    /api/v1/auth/me
    
    // Device Management
    POST   /api/v1/devices/register
    GET    /api/v1/devices
    DELETE /api/v1/devices/{device}
    
    // Provisioning
    GET    /api/v1/me/institutions
    GET    /api/v1/institutions/{uuid}/academic-sessions
    GET    /api/v1/institutions/{uuid}/data
    GET    /api/v1/academic-sessions/{uuid}/data
    
    // Synchronization
    POST   /api/v1/sync/upload
    POST   /api/v1/sync/download
    POST   /api/v1/sync/checkpoint
    
    // Domain Resources (scoped by policy)
    GET    /api/v1/institutions/{institution}/faculties
    ... etc.
});
```

**Status**: `routes/api/v1.php` is **EMPTY** — no routes implemented.

### 10.4 Server-Side Authorization Layers

| Layer | Implementation | Scope |
|-------|----------------|-------|
| **Middleware** | `auth:sanctum` | All protected routes |
| **Policy** | `$this->authorize('view', $model)` | Controller methods |
| **Tenant Scoping** | `->where('institution_id', $user->currentMembership->institution_id)` | All queries |
| **Device Ownership** | `DeviceSyncStatePolicy` | Sync endpoints |
| **Rate Limiting** | Not implemented | RECOMMENDED: `throttle:60,1` on sync endpoints |

### 10.5 Error Codes (from `App\Support\Api\ErrorCode`)

| Code | HTTP | Trigger |
|------|------|---------|
| `INVALID_CREDENTIALS` | 401 | Wrong email/password |
| `ACCOUNT_INACTIVE` | 403 | User status = inactive |
| `ACCOUNT_SUSPENDED` | 403 | User status = suspended |
| `TOKEN_INVALID` | 401 | Token not found/hash mismatch |
| `TOKEN_EXPIRED` | 401 | Token past expiration (if configured) |
| `DEVICE_REVOKED` | 403 | Device.revoked_at set |
| `DEVICE_NOT_FOUND` | 404 | Device not registered |
| `DEVICE_ALREADY_REGISTERED` | 409 | Installation UUID exists (idempotent) |
| `SYNC_CONFLICT` | 409 | Version conflict on upload |
| `SYNC_CHECKPOINT_INVALID` | 400 | Checkpoint stale/corrupted |
| `DUPLICATE_RECORD` | 409 | UUID exists with different data |
| `TENANT_MISMATCH` | 403 | Institution not in user's memberships |
| `MEMBERSHIP_NOT_FOUND` | 404 | No active membership for institution |
| `INSUFFICIENT_ROLE` | 403 | User lacks required role |
| `INVALID_UUID` | 400 | Malformed UUID |
| `OPERATION_NOT_ALLOWED` | 403 | Policy denied |

### 10.6 Rate Limiting (NOT IMPLEMENTED — RECOMMENDATION)

| Endpoint | Recommended Limit |
|----------|-------------------|
| `POST /api/v1/auth/login` | 5/minute per IP |
| `POST /api/v1/sync/upload` | 30/minute per device |
| `POST /api/v1/sync/download` | 30/minute per device |
| `POST /api/v1/sync/checkpoint` | 60/minute per device |
| `GET /api/v1/institutions/{uuid}/data` | 10/minute per device |
| `GET /api/v1/academic-sessions/{uuid}/data` | 10/minute per device |

---

## 11. Data Ownership and Access Restrictions

### 11.1 Ownership Principles

| Principle | Enforcement |
|-----------|-------------|
| **Laravel owns all canonical data** | Flutter has cached copies only |
| **Local deletion ≠ Server deletion** | Soft deletes sync; force delete super-user only |
| **Attendance records immutable** | No `updated_at`; corrections via soft delete + new record |
| **UUID is cross-system identity** | No separate `server_id` column |
| **Provisioning downloads authorized subset** | Only data user's memberships permit |

### 11.2 Sync Data Flow Ownership

```
UPLOAD (Flutter → Laravel):
1. Flutter reads sync_outbox (local changes)
2. Flutter sends batch with device_uuid, institution_uuid, records[]
3. Laravel: Validate device ownership + active membership
4. Laravel: Per-record policy check (SyncUploadPolicy - NOT YET IMPLEMENTED)
5. Laravel: Conflict detection (updated_at comparison)
6. Laravel: Apply or reject each record independently
7. Laravel: Return partial results (accepted/rejected)
8. Flutter: Remove accepted from outbox; retry/reject others

DOWNLOAD (Laravel → Flutter):
1. Flutter sends last_downloaded_at per scope
2. Laravel: Verify device + membership + institution
3. Laravel: Query records with updated_at > last_downloaded_at
4. Laravel: Include deleted_uuids for soft-deleted records
5. Laravel: Return paginated data + server_timestamp
6. Flutter: Upsert by UUID; soft-delete deleted_uuids
7. Flutter: Update checkpoint (last_downloaded_at = server_timestamp)
```

### 11.3 Attendance Record Special Rules

| Rule | Implementation |
|------|----------------|
| Immutable after creation | No `updated_at` column; `AttendanceRecord::UPDATED_AT = null` |
| Correction = soft delete + new record | `delete()` → creates new record if needed |
| Duplicate prevention | Unique `(course_student_id, lecture_session_id)` |
| Upload idempotency | Existing UUID + matching data → success |
| Conflict on differing data | 409 `SYNC_CONFLICT` |

---

## 12. Security Failure and Recovery Behavior

### 12.1 Failure Scenarios and Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Token compromised** | Server: unusual activity; User: unknown device | Admin revokes device → forces re-auth |
| **Device stolen** | User reports | Admin revokes device → forces re-auth |
| **Database breach (Flutter)** | Local only | Encrypted token + key exposed; rotate token via re-login |
| **Database breach (Laravel)** | Server logs | Rotate `APP_KEY`; revoke all tokens; force password reset |
| **MITM attack** | TLS cert validation fails | Flutter cert validation blocks |
| **Replay attack** | Sanctum token hash + nonce | Tokens not replayable across requests |
| **Sync conflict** | 409 response | LWW resolution; user notification |
| **Checkpoint invalid** | 400 `SYNC_CHECKPOINT_INVALID` | Full re-download |
| **Provisioning interrupted** | Flag not set | Idempotent retry on next launch |

### 12.2 Data Recovery Guarantees

| Guarantee | Mechanism |
|-----------|-----------|
| **No data loss on sync failure** | Outbox entries retained until server confirms |
| **No duplicate records** | UUID unique constraints + idempotent upload |
| **No orphaned data** | FK restrictOnDelete + policy validation |
| **Audit trail for devices** | `devices.revoked_at`, `device_sync_states` timestamps |
| **Soft delete propagation** | `deleted_uuids` in download response |

---

## 13. Security Gap Analysis

### 13.1 Classification Legend

| Classification | Meaning |
|----------------|---------|
| **DOCUMENTED** | Correctly documented in architecture docs |
| **IMPLEMENTED** | Verified in source code |
| **INCOMPLETE** | Partially implemented or documented |
| **MISSING** | Not yet documented or implemented |
| **DEFERRED** | Intentionally postponed |
| **UNRESOLVED** | Requires architectural decision |

### 13.2 Gap Analysis Table

| # | Area | Requirement | Classification | Evidence / Notes |
|---|------|-------------|----------------|------------------|
| **1** | **Global Identity** | User.account_status stored in Flutter | **MISSING** | `users` table missing `status` column (HIGH-003) |
| **2** | **Global Identity** | User.is_super_user in Flutter | **IMPLEMENTED** | Stored as INTEGER 0/1 |
| **3** | **Memberships** | institution_memberships.joined_at in Flutter | **MISSING** | Missing column (HIGH-005) |
| **4** | **Memberships** | Composite unique(user_id, institution_id) | **MISSING** | Not in Flutter schema |
| **5** | **Institution Data** | All 7 missing institution fields in Flutter | **MISSING** | type, status, email, phone, state, country, address (HIGH-004) |
| **6** | **Auth** | Sanctum token expiration configured | **MISSING** | `expiration: null` in config (tokens never expire) |
| **7** | **Auth** | Rate limiting on auth/sync endpoints | **MISSING** | Not implemented |
| **8** | **Auth** | Sync-specific policies (upload/download/checkpoint) | **MISSING** | Policies don't exist (P2-10) |
| **9** | **Auth** | LectureSessionPolicy::create for lecturers | **INCONSISTENT** | Currently admin-only; sync needs lecturer create |
| **10** | **Auth** | Policies explicitly registered in AppServiceProvider | **MISSING** | Auto-discovery only |
| **11** | **Device** | Revoked device re-registration behavior | **DOCUMENTED** | Approved: allow new Device record |
| **12** | **Device** | Flutter device table for local device info | **MISSING** | No local device table |
| **13** | **Token Storage** | AES-256-GCM encryption | **IMPLEMENTED** | TokenEncryptionService ✅ |
| **14** | **Token Storage** | Encrypted token + key in SQLite | **IMPLEMENTED** | auth_tokens table ✅ |
| **15** | **Token Storage** | getToken() as separate public method | **IMPLEMENTED** | Fixed 2026-12-15 ✅ |
| **16** | **Token Storage** | Multi-account token support | **DEFERRED** | Single slot (id=1) by design |
| **17** | **Token Storage** | Hardware-backed keystore | **DEFERRED** | Not required per approved design |
| **18** | **Offline** | Offline lease/expiry period | **UNRESOLVED** | No approved duration |
| **19** | **Offline** | Permission change detection offline | **UNRESOLVED** | Detect on next sync only |
| **20** | **Offline** | Device revocation detection offline | **UNRESOLVED** | Detect on next sync only |
| **21** | **Offline** | Account suspension detection offline | **UNRESOLVED** | Detect on next sync only |
| **22** | **Sync** | sync_outbox table registered in Flutter | **MISSING** | Defined but not in onCreate/onUpgrade (HIGH-001) |
| **23** | **Sync** | SyncOutbox model typos fixed | **INCOMPLETE** | `opertation`→`operation`, `createdAt`→`created_at` (HIGH-002) |
| **24** | **Sync** | UUID-to-local-ID mapping strategy | **UNRESOLVED** | Architectural decision needed (P1-9) |
| **25** | **Sync** | Flutter nullable FKs should be NOT NULL | **INCOMPLETE** | academic_sessions.institution_id, levels.academic_program_id |
| **26** | **Data** | AttendanceRecord status column (Flutter-only) | **UNRESOLVED** | No Laravel equivalent; sync direction undefined |
| **27** | **Data** | LectureSession time field mapping | **INCOMPLETE** | Flutter: from_time/to_time; Laravel: start_at/end_at |
| **28** | **Provisioning** | Partial checkpoint saving | **DOCUMENTED** | Approved in initial-provisioning-flow.md |
| **29** | **Provisioning** | Token reuse during re-provisioning | **DOCUMENTED** | Approved in provisioning-failure-and-recovery.md |
| **30** | **Provisioning** | Restricted offline access with partial data | **DOCUMENTED** | Approved in initial-provisioning-flow.md |
| **31** | **Account Switch** | Outbox isolation on account switch | **INCOMPLETE** | No account_id on outbox; logic only |
| **32** | **Account Switch** | Cached data isolation on switch | **INCOMPLETE** | App logic only; no schema enforcement |

---

## 14. Documents Inspected and Created

### 14.1 Existing Documents Inspected

| Document | Path | Relevance |
|----------|------|-----------|
| API Authentication & Device Flow | `api/api-authentication-and-device-flow.md` | Auth flow, device registration, offline operation |
| API Synchronization Contract | `api/api-synchronization-contract.md` | Sync protocol, LWW, checkpoints, outbox |
| Initial Provisioning Flow | `api/initial-provisioning-flow.md` | First-time provisioning, pagination, checkpoints |
| Provisioning Failure & Recovery | `api/provisioning-failure-and-recovery.md` | Failure scenarios, token reuse, partial checkpoints |
| Device Registration & Management | `api/device-registration-and-management-flow.md` | Device registration, revocation, re-registration |
| First Login & Authentication | `api/first-login-and-authentication-flow.md` | Account isolation, login sequence |
| First Login Provisioning Audit | `api/first-login-provisioning-documentation-audit.md` | Approved decisions audit |
| Authorization Policy Verification | `api/authorization-policy-verification-report.md` | Policy fixes, test results |
| Authorization & Flutter Compatibility | `api/authorization-and-flutter-api-compatibility-report.md` | Policy bugs, Flutter schema gaps |
| Laravel Policy Implementation | `LARAVEL_AUTHORIZATION_POLICY_IMPLEMENTATION_REPORT.md` | All 15 policies documented |
| Flutter Diagnostic Audit | `audits/FLUTTER_DIAGNOSTIC_AUDIT.md` | 23 findings, 4 critical fixed |
| Flutter-Laravel DB Comparison | `FLUTTER_LARAVEL_DATABASE_COMPARISON_REPORT.md` | Detailed schema comparison |
| Flutter-Laravel Schema Comparison | `database/flutter-laravel-schema-comparison.md` | Column-by-column comparison |
| Entity-Relationship Analysis | `diagrams/entity-relationship-analysis.md` | Relationship mapping |
| Shared Domain ERD | `diagrams/shared-domain-erd.mmd` | Visual schema (attendance_records fixed) |
| Platform-Specific ERD | `diagrams/platform-specific-erd.mmd` | Visual schema with platform tables |

### 14.2 Documents Created/Updated

| Document | Action | Purpose |
|----------|--------|---------|
| `docs/architecture/authentication-and-authorization.md` | **CREATED** | This comprehensive security and multi-tenancy document |
| `diagrams/shared-domain-erd.mmd` | **UPDATED** | Removed `updated_at` from attendance_records |
| `diagrams/platform-specific-erd.mmd` | **UPDATED** | Removed `updated_at` from attendance_records |

---

## 15. Approved Architectical Decisions Summary

| # | Decision | Documented In |
|---|----------|---------------|
| 1 | Global user accounts with institution memberships | This document §2 |
| 2 | Multi-tenancy via institution membership (not separate DBs) | This document §3 |
| 3 | First auth requires internet; offline after | `first-login-and-authentication-flow.md` |
| 4 | Sanctum bearer tokens for API auth | `api-authentication-and-device-flow.md` |
| 5 | AES-256-GCM token storage in SQLite (no OS keystore) | This document §6 |
| 6 | One active account per installation | `first-login-and-authentication-flow.md` |
| 7 | Device registration per installation_uuid | `device-registration-and-management-flow.md` |
| 8 | Revoked device → new registration required (new Device UUID) | `device-registration-and-management-flow.md` §7 |
| 9 | Attendance records immutable (created_at + deleted_at only) | `api-synchronization-contract.md` §17 |
| 10 | LWW conflict resolution for mutable records | `api-synchronization-contract.md` §17 |
| 11 | Partial checkpoint saving approved | `initial-provisioning-flow.md` §6 |
| 12 | Token reuse during re-provisioning approved | `provisioning-failure-and-recovery.md` §6 |
| 13 | Restricted offline access with partial data approved | `initial-provisioning-flow.md` §7 |
| 14 | Server timestamp authority for conflicts | `api-synchronization-contract.md` §17 |
| 15 | Equal timestamps → server wins | `api-synchronization-contract.md` §17 |
| 16 | Soft-deleted records cannot be resurrected by older updates | `api-synchronization-contract.md` §17 |
| 17 | No sync_changes audit table; checkpoint-based sync | `api-synchronization-contract.md` §2 |
| 18 | UUID as cross-system identity (no server_id) | `api-synchronization-contract.md` §5 |

---

## 16. Remaining Deferred Implementation Tasks

| Task | Dependencies | Priority |
|------|--------------|----------|
| Add `status` to Flutter `users` table | Schema migration v7 | P0 |
| Add 7 missing fields to Flutter `institutions` table | Schema migration v7 | P0 |
| Add `joined_at` to Flutter `institution_memberships` | Schema migration v7 | P0 |
| Add composite unique to `institution_memberships` | Schema migration v7 | P0 |
| Register `sync_outbox` in `database_service.dart` | Sync implementation | P0 |
| Fix SyncOutbox model typos | Sync implementation | P0 |
| Configure `sanctum.expiration` (e.g., 30 days) | Security review | P1 |
| Implement rate limiting middleware | API implementation | P1 |
| Create `SyncUploadPolicy`, `SyncDownloadPolicy`, `SyncCheckpointPolicy` | API implementation | P1 |
| Fix `LectureSessionPolicy::create()` for lecturers | API implementation | P1 |
| Explicitly register policies in `AppServiceProvider` | API implementation | P1 |
| Define UUID-to-local-ID mapping strategy | Sync implementation | P1 |
| Make nullable FKs NOT NULL where required | Schema migration | P2 |
| Resolve AttendanceRecord `status` column (Flutter-only) | Sync implementation | P2 |
| Resolve LectureSession time field mapping | Sync implementation | P2 |
| Define offline lease/expiry period | Security review | P3 |
| Add account_id to domain tables for defense-in-depth | Schema migration | P3 |

---

## 17. Unresolved Architectural Decisions

| # | Decision | Options | Recommendation |
|---|----------|---------|----------------|
| 1 | **Offline lease duration** | No limit / 30 days / 90 days / configurable | 30 days with forced re-auth; configurable via server config |
| 2 | **Token expiration** | Never / 30 days / 90 days / sliding window | 30 days sliding; refresh on auth/me call |
| 3 | **AttendanceRecord.status sync** | Keep Flutter-only / Add to Laravel / Remove from Flutter | Add to Laravel (participation monitoring) |
| 4 | **UUID mapping strategy** | Store both UUID + local ID / Map on-the-fly / server_id column | Store `uuid` (same as server) + local `id`; map via uuid |
| 5 | **LectureSession time fields** | Migrate Flutter to start_at/end_at / Keep both / Transform in sync | Migrate Flutter to match Laravel (start_at/end_at) |
| 6 | **Account switch outbox isolation** | Add account_id to outbox / Clear outbox on switch / Logic only | Add `account_uuid` to sync_outbox; clear on switch |
| 7 | **Rate limit tiers** | Per IP / Per device / Per user / Per institution | Per device (using device_uuid) |

---

## 18. Final Recommendation

### Roadmap Stage Status: **INCOMPLETE**

**Reason**: While the security and multi-tenancy **architecture is comprehensively documented**, several critical **implementation gaps** remain that prevent the system from being secure in practice:

| Blocking Issue | Impact |
|----------------|--------|
| `sanctum.expiration: null` (tokens never expire) | **HIGH** — Compromised tokens valid indefinitely |
| No rate limiting on auth/sync endpoints | **HIGH** — Brute force / DoS vulnerable |
| Sync-specific policies don't exist | **HIGH** — Sync endpoints would be unprotected |
| Flutter missing `users.status`, `institutions.*`, `memberships.joined_at` | **HIGH** — Login/provisioning cannot store critical data |
| `sync_outbox` not registered in Flutter DB | **HIGH** — Sync impossible |
| `LectureSessionPolicy::create()` blocks lecturer sync upload | **MEDIUM** — Lecturers cannot create sessions offline |

**Recommendation**: 
1. **Complete P0 implementation tasks** (Flutter schema gaps, sync_outbox registration, token expiration config)
2. **Implement P1 security controls** (rate limiting, sync policies, policy registration)
3. **Resolve P1 architectural decisions** (UUID mapping, offline lease, time field alignment)
4. **Then mark this stage COMPLETE**

The documentation itself is **COMPLETE** — all approved decisions are captured, gaps are identified, and unresolved decisions are flagged. The remaining work is **implementation**, not documentation.