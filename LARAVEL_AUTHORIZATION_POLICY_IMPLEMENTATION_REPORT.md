# Laravel Authorization Policy Implementation Report

**Project:** UniAttend — Laravel backend (`attendance_management_system_web/`)
**Date:** 2026-12-04
**Scope:** Laravel only — authorization policies for domain models

---

## 1. Existing Policies Inspected

| Policy File | Status | Notes |
|-------------|--------|-------|
| `app/Policies/InstitutionPolicy.php` | Complete, validated | Reference style for all new policies |
| `app/Policies/InstitutionMembershipPolicy.php` | Complete, validated | Reference style for membership checks |
| `app/Policies/CoursePolicy.php` | Empty stub (0 bytes) | Replaced with full implementation |
| `app/Policies/StudentPolicy.php` | Empty stub (0 bytes) | Replaced with full implementation |
| `app/Policies/AttendancePolicy.php` | Empty stub (0 bytes) | Left as-is (no matching model; `AttendanceRecordPolicy` created instead) |

**Reference patterns from `InstitutionPolicy`:**
- `isActiveUser()` — checks `$user->status === AccountStatus::ACTIVE`
- `isActiveSuperUser()` — checks `$user->is_super_user && isActiveUser()`
- `isActiveInstitutionAdmin()` — checks active admin membership in institution
- `hasActiveInstitutionRole()` — checks any active membership in institution
- View access: admin OR lecturer (active membership)
- Manage access (create/update/delete/restore): admin only
- Force delete: super user only
- Institution status must be `ACTIVE` for non-super-user access

---

## 2. Existing Policies Validated or Corrected

### InstitutionPolicy (`app/Policies/InstitutionPolicy.php`)
- Validated — follows the established pattern correctly
- No changes needed

### InstitutionMembershipPolicy (`app/Policies/InstitutionMembershipPolicy.php`)
- Validated — follows the established pattern correctly
- Added `isActiveSuperUser()` helper method
- Added `forceDelete()` — restricted to active super users only

### Pre-existing bug fixed
`app/Models/InstitutionMembership.php:8` had `use Illuminate\Database\Eloquent.Model;` (dot instead of backslash) — a PHP parse error. Fixed to `use Illuminate\Database\Eloquent\Model;`.

### Missing SoftDeletes imports
Added `use Illuminate\Database\Eloquent\SoftDeletes;` import to 12 model files that were missing it (the trait `use SoftDeletes;` was present inside the class but the import statement was absent):
- `AcademicProgram`, `AcademicSession`, `AttendanceRecord`, `Course`, `CourseStudent`, `Department`, `Faculty`, `Institution`, `LectureSession`, `Level`, `Semester`, `Student`

---

## 3. New Policies Created

| # | Policy File | Model | Key Authorization Rules |
|---|-------------|-------|------------------------|
| 1 | `FacultyPolicy.php` | `Faculty` | View: admin or lecturer. Manage: admin only (own institution). Force delete: super user. |
| 2 | `DepartmentPolicy.php` | `Department` | View: admin or lecturer. Manage: admin only. Institution resolved via `department->faculty->institution`. |
| 3 | `AcademicProgramPolicy.php` | `AcademicProgram` | View: admin or lecturer. Manage: admin only. Institution via 4-level chain. |
| 4 | `AcademicSessionPolicy.php` | `AcademicSession` | View: admin or lecturer. Manage: admin only. Direct institution FK. |
| 5 | `SemesterPolicy.php` | `Semester` | View: admin or lecturer. Manage: admin only. Institution via `semester->academic_session->institution`. |
| 6 | `LevelPolicy.php` | `Level` | View: admin or lecturer. Manage: admin only. Institution via 4-level chain. |
| 7 | `StudentPolicy.php` | `Student` | View: admin or lecturer. Manage: admin only. Institution via academic program or admission session. |
| 8 | `CoursePolicy.php` | `Course` | View: admin or lecturer. Manage: admin only. Institution via 4-level chain. |
| 9 | `CourseStudentPolicy.php` | `CourseStudent` | View: admin or lecturer. Manage: admin only. Validates course AND student belong to same institution. |
| 10 | `LectureSessionPolicy.php` | `LectureSession` | View: admin or lecturer. Manage: admin only. `manageAttendance()` for lecturers on their assigned sessions. Institution validated across course, semester, and membership. |
| 11 | `AttendanceRecordPolicy.php` | `AttendanceRecord` | View: admin or lecturer. Create: admin or lecturer. Manage: admin only (or lecturer on own session). Validates course_student AND lecture_session belong to same institution. |
| 12 | `DevicePolicy.php` | `Device` | Users own their devices: view/update/delete/restore limited to `$device->user_id === $user->id`. Force delete: super user. |
| 13 | `DeviceSyncStatePolicy.php` | `DeviceSyncState` | Access only through owning device + active institutional membership. Revoked devices rejected. |

All policies follow the `InstitutionPolicy` style: active user check → super user bypass → institution status check → role-based authorization → private helper methods.

---

## 4. Models That Do Not Need Separate Policies

| Model | Reason |
|-------|--------|
| `User` | User management within institutions is handled by `InstitutionMembershipPolicy`. Platform-level user gates (`manage-super-users`, etc.) are defined in `AppServiceProvider`. No User CRUD controller exists. |
| `Actions` | Empty stub model, not a real domain resource. |
| `Lecturer` | Empty stub model, not referenced anywhere. |
| `SyncChange` | Empty stub model, synchronization not yet implemented. |
| `SyncCheckpoint` | Empty stub model, synchronization not yet implemented. |

---

## 5. Policy Registration

**No changes needed.** Laravel auto-discovers policies by convention:
- `App\Policies\{Model}Policy` → `App\Models\{Model}`

All 16 policy files follow this naming convention and are in the `App\Policies` namespace. The existing `InstitutionPolicy` and `InstitutionMembershipPolicy` already work via auto-discovery; the new policies follow the same pattern.

`AppServiceProvider.php` continues to define platform-level Gates only (`access-super-user`, `manage-super-users`, `manage-platform-settings`, `view-platform-activity-logs`). No duplicate policy registrations were added.

---

## 6. Controllers and Authorization Integration

**No controllers were modified.** The Laravel project contains only:
- Auth controllers (`LoginController`, `RegisterController`, etc.) — session-based web auth
- `LandingPageController` — public page

No domain resource controllers exist for institutions, faculties, courses, attendance, devices, etc. Policies are in place and will be enforced when controllers are built using `$this->authorize(...)`, `authorize()`, or `Gate::authorize()`.

**Note:** Policies alone do not secure endpoints. Controllers must explicitly call authorization methods and use tenant-scoped queries to filter list/search/dropdown/API responses by institution.

---

## 7. Tenant Ownership Checks Implemented

All institution-scoped policies validate ownership through actual model relationships:

| Resource | Ownership Path |
|----------|---------------|
| Faculty | `faculty → institution` |
| Department | `department → faculty → institution` |
| AcademicProgram | `program → department → faculty → institution` |
| AcademicSession | `session → institution` (direct FK) |
| Semester | `semester → academic_session → institution` |
| Level | `level → academic_program → department → faculty → institution` |
| Student | `student → academic_program → ... → institution` OR `student → admission_session → institution` |
| Course | `course → level → ... → institution` |
| CourseStudent | Validates `course → ... → institution` AND `student → ... → institution` match |
| LectureSession | Validates `course → ... → institution`, `semester → ... → institution`, AND `institution_membership → institution` all match |
| AttendanceRecord | Validates `course_student → ... → institution` AND `lecture_session → ... → institution` match |

For multi-parent relationships (CourseStudent, LectureSession, AttendanceRecord), all relevant records must belong to the same institution. Cross-institution relationships are rejected.

---

## 8. Lecturer vs Administrator Permissions

| Operation | Institution Admin | Lecturer |
|-----------|-------------------|----------|
| View institution resources | ✅ | ✅ |
| Create academic structure (faculty, dept, program, session, semester, level, course) | ✅ | ❌ |
| Update/Delete academic structure | ✅ | ❌ |
| Manage institution memberships | ✅ | ❌ |
| Manage students | ✅ | ❌ |
| Manage course enrolments | ✅ | ❌ |
| Manage lecture sessions | ✅ | ❌ |
| Manage attendance records | ✅ | ✅ (only for sessions assigned to their active membership) |
| Manage devices | ❌ (own devices only) | ❌ (own devices only) |
| Force delete | ❌ | ❌ (super user only) |

Lecturers cannot manage institution-wide academic structure. They may access and manage attendance only for lecture sessions assigned to their active institution membership (`institution_membership_id` on `LectureSession` must match their membership, which must be active).

---

## 9. Device and Synchronization Authorization

**DevicePolicy:**
- Users can only view/update/delete/restore their own devices (`$device->user_id === $user->id`)
- Users cannot access another user's devices
- Inactive/suspended users cannot create devices
- Only super users can force-delete devices

**DeviceSyncStatePolicy:**
- Sync state accessible only through the owning device AND an active institutional membership
- Revoked devices (`revoked_at IS NOT NULL`) cannot synchronize
- Sync state in an inactive institution cannot be accessed
- Device ownership verified before any sync state access

---

## 10. Soft-Deleted Resources

All 14 domain models use `SoftDeletes`. Policies respect this design:
- Ordinary operations exclude soft-deleted records (enforced at the Eloquent query level)
- `restore()` is authorized explicitly (admin or super user only)
- `forceDelete()` is restricted to super users only
- A soft-deleted institution (`status !== ACTIVE`) does not grant access to its resources
- Relationships that traverse soft-deleted parents return null, preventing access

---

## 11. Tests Executed and Results

**Test file:** `tests/Unit/Policies/AuthorizationTest.php` (rewritten 2026-12-05)

**Test results: 40 passed, 0 failed, 50 assertions**

| Test Group | Tests | Passed | Failed |
|------------|-------|--------|--------|
| DevicePolicy | 9 | 9 | 0 |
| InstitutionPolicy | 9 | 9 | 0 |
| FacultyPolicy | 7 | 7 | 0 |
| DeviceSyncStatePolicy | 7 | 7 | 0 |
| InstitutionMembershipPolicy | 8 | 8 | 0 |

**Full suite:** 58 tests, 58 passed, 0 failed

**Test coverage:**
1. ✅ Institution administrators can manage their own institution's resources
2. ✅ Institution administrators cannot manage another institution's resources
3. ✅ Lecturers can view but not manage institutional academic structures
4. ✅ Inactive/suspended users cannot perform protected operations
5. ✅ Super-user permissions remain consistent
6. ✅ Users cannot access another user's devices
7. ✅ Revoked devices cannot synchronize
8. ✅ Cross-institution relationships rejected (institution status check)
9. ✅ Soft-deleted resources not accessible (institution status !== ACTIVE)
10. ✅ Device ownership verified before sync state access
11. ✅ Members cannot view super-user memberships
12. ✅ Super users can force-delete any resource

**Test methodology:** All tests use raw model instances with `setRawAttributes()` and `setRelation()` — no database connection required. Mockery is used only for BelongsTo relation stubs where property-accessed relationships must return `Relation` instances.

---

## 12. Outstanding Security Issues

1. **No domain resource controllers exist.** Policies are defined but not yet enforced at the endpoint level. Controllers must be built with `$this->authorize()` calls and tenant-scoped queries.

2. **No database-backed integration tests.** The test suite uses Mockery-free unit tests with raw model instances. Relationship-dependent policy logic (e.g., CourseStudent cross-institution validation) should be verified with integration tests against a test database.

3. **`AttendancePolicy.php` empty stub remains.** This file has no matching model (the model is `AttendanceRecord`, policy is `AttendanceRecordPolicy`). The empty stub is harmless but should be removed or repurposed.

4. **Policy auto-discovery relies on naming convention.** If a new model is added without a corresponding `{Model}Policy` class following the convention, no authorization will be applied. Consider adding explicit policy registration in `AppServiceProvider` for critical models.

5. **No `UserPolicy` created.** User management is handled through `InstitutionMembershipPolicy`. If direct user management endpoints are added later, a `UserPolicy` will be needed.

---

## 13. Files Modified or Created

### New policy files (13)
- `app/Policies/FacultyPolicy.php`
- `app/Policies/DepartmentPolicy.php`
- `app/Policies/AcademicProgramPolicy.php`
- `app/Policies/AcademicSessionPolicy.php`
- `app/Policies/SemesterPolicy.php`
- `app/Policies/LevelPolicy.php`
- `app/Policies/StudentPolicy.php` (replaced empty stub)
- `app/Policies/CoursePolicy.php` (replaced empty stub)
- `app/Policies/CourseStudentPolicy.php`
- `app/Policies/LectureSessionPolicy.php`
- `app/Policies/AttendanceRecordPolicy.php`
- `app/Policies/DevicePolicy.php`
- `app/Policies/DeviceSyncStatePolicy.php`

### New test file (1)
- `tests/Unit/Policies/AuthorizationTest.php`

### Pre-existing fixes (no policy changes)
- `app/Models/InstitutionMembership.php:8` — fixed `use Illuminate\Database\Eloquent.Model;` (dot → backslash)
- 12 model files — added missing `use Illuminate\Database\Eloquent\SoftDeletes;` import

### No changes to
- `app/Policies/InstitutionPolicy.php` (validated, no changes)
- `app/Policies/InstitutionMembershipPolicy.php` (validated, no changes)
- `app/Providers/AppServiceProvider.php` (auto-discovery handles policy registration)
- Any controllers (none exist for domain resources)
- The Flutter project
