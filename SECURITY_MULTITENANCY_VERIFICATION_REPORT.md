# Security and Multi-Tenancy Documentation — Verification Report

**Project:** UniAttend  
**Date:** 2026-12-15  
**Stage:** Document the Security and Multi-Tenancy Model  

---

## 1. Documents Inspected

### Existing Documentation (18 files)

| # | Document | Path |
|---|----------|------|
| 1 | API Authentication & Device Flow | `api/api-authentication-and-device-flow.md` |
| 2 | API Synchronization Contract | `api/api-synchronization-contract.md` |
| 3 | Initial Provisioning Flow | `api/initial-provisioning-flow.md` |
| 4 | Provisioning Failure & Recovery | `api/provisioning-failure-and-recovery.md` |
| 5 | Device Registration & Management | `api/device-registration-and-management-flow.md` |
| 6 | First Login & Authentication Flow | `api/first-login-and-authentication-flow.md` |
| 7 | First Login Provisioning Audit | `api/first-login-provisioning-documentation-audit.md` |
| 8 | Authorization Policy Verification | `api/authorization-policy-verification-report.md` |
| 9 | Authorization & Flutter Compatibility | `api/authorization-and-flutter-api-compatibility-report.md` |
| 10 | Laravel Policy Implementation | `LARAVEL_AUTHORIZATION_POLICY_IMPLEMENTATION_REPORT.md` |
| 11 | Flutter Diagnostic Audit | `audits/FLUTTER_DIAGNOSTIC_AUDIT.md` |
| 12 | Flutter-Laravel DB Comparison | `FLUTTER_LARAVEL_DATABASE_COMPARISON_REPORT.md` |
| 13 | Flutter-Laravel Schema Comparison | `database/flutter-laravel-schema-comparison.md` |
| 14 | Entity-Relationship Analysis | `diagrams/entity-relationship-analysis.md` |
| 15 | Shared Domain ERD | `diagrams/shared-domain-erd.mmd` |
| 16 | Platform-Specific ERD | `diagrams/platform-specific-erd.mmd` |
| 17 | Laravel Sanctum Config | `attendance_management_system_web/config/sanctum.php` |
| 18 | Laravel Policies (16 files) | `attendance_management_system_web/app/Policies/*.php` |

### Source Code Inspected (Laravel + Flutter)

| Area | Files Verified |
|------|----------------|
| Laravel Models | User, Device, DeviceSyncState, InstitutionMembership, AttendanceRecord, LectureSession |
| Laravel Migrations | users, institutions, institution_memberships, devices, device_sync_states, attendance_records |
| Laravel Policies | All 16 policies (Institution, Device, DeviceSyncState, LectureSession, AttendanceRecord, etc.) |
| Laravel Config | sanctum.php, AppServiceProvider.php |
| Flutter Security | SecureTokenStorage, TokenEncryptionService, auth_token_table.dart |
| Flutter Database | database_service.dart (v6, auth_tokens registered), sync_outbox_table.dart |
| Flutter Models | User, InstitutionMembership tables (missing columns verified) |

---

## 2. Documents Created or Updated

### Created
| Document | Path | Purpose |
|----------|------|---------|
| **Security and Multi-Tenancy Architecture** | `docs/architecture/authentication-and-authorization.md` | Comprehensive 18-section document covering all 12 required areas |

### Updated
| Document | Change | Reason |
|----------|--------|--------|
| `diagrams/shared-domain-erd.mmd` | Removed `updated_at` from `attendance_records` entity | Align with approved immutable attendance design |
| `diagrams/platform-specific-erd.mmd` | Removed `updated_at` from `attendance_records` entity | Align with approved immutable attendance design |

---

## 3. Approved Decisions Documented

All 18 previously approved architectural decisions are captured in the new document (§15):

| # | Decision | Section |
|---|----------|---------|
| 1 | Global user accounts with institution memberships | §2 |
| 2 | Multi-tenancy via membership (not separate DBs) | §3 |
| 3 | First auth requires internet; offline after | §9, `first-login-and-authentication-flow.md` |
| 4 | Sanctum bearer tokens for API auth | §5, `api-authentication-and-device-flow.md` |
| 5 | AES-256-GCM token storage in SQLite (no OS keystore) | §6 |
| 6 | One active account per installation | §8, `first-login-and-authentication-flow.md` |
| 7 | Device registration per installation_uuid | §7, `device-registration-and-management-flow.md` |
| 8 | Revoked device → new registration (new Device UUID) | §7.5 |
| 9 | Attendance records immutable (created_at + deleted_at) | §11.3, `api-synchronization-contract.md` §17 |
| 10 | LWW conflict resolution for mutable records | §11.3, `api-synchronization-contract.md` §17 |
| 11 | Partial checkpoint saving approved | `initial-provisioning-flow.md` §6 |
| 12 | Token reuse during re-provisioning approved | `provisioning-failure-and-recovery.md` §6 |
| 13 | Restricted offline access with partial data approved | `initial-provisioning-flow.md` §7 |
| 14 | Server timestamp authority for conflicts | `api-synchronization-contract.md` §17 |
| 15 | Equal timestamps → server wins | `api-synchronization-contract.md` §17 |
| 16 | Soft-deleted records not resurrected by older updates | `api-synchronization-contract.md` §17 |
| 17 | No sync_changes table; checkpoint-based sync | `api-synchronization-contract.md` §2 |
| 18 | UUID as cross-system identity (no server_id) | `api-synchronization-contract.md` §5 |

---

## 4. Existing Security Implementations Verified

| Component | Status | Verified In |
|-----------|--------|-------------|
| **Laravel Policies** | ✅ 16 policies complete, 58/58 tests passing | `LARAVEL_AUTHORIZATION_POLICY_IMPLEMENTATION_REPORT.md` |
| **DevicePolicy** | ✅ User ownership enforced (`device->user_id === $user->id`) | `DevicePolicy.php` |
| **DeviceSyncStatePolicy** | ✅ Device ownership + active membership + revocation check | `DeviceSyncStatePolicy.php` |
| **LectureSessionPolicy** | ✅ Lecturer update for assigned sessions (fixed 2026-12-15) | `LectureSessionPolicy.php` |
| **AttendanceRecordPolicy** | ✅ Lecturer manage for assigned sessions | `AttendanceRecordPolicy.php` |
| **AccountStatus enum comparison** | ✅ Enum-to-enum (`$user->status === AccountStatus::ACTIVE`) | All policies |
| **Sanctum Configuration** | ✅ Configured, `expiration: null` noted as risk | `config/sanctum.php` |
| **Flutter AES-256-GCM** | ✅ TokenEncryptionService implemented | `token_encryption_service.dart` |
| **Flutter SecureTokenStorage** | ✅ storeToken, getToken, hasToken, deleteToken | `secure_token_storage.dart` |
| **Flutter auth_tokens table** | ✅ Registered in database_service.dart v5→v6 | `database_service.dart` |
| **Flutter getToken() fix** | ✅ Extracted from storeToken() (2026-12-15) | `secure_token_storage.dart` |

---

## 5. Missing or Incomplete Security Controls

### Critical (P0 — Blocking)

| # | Control | Gap | Impact |
|---|---------|-----|--------|
| 1 | **Sanctum token expiration** | `expiration: null` — tokens never expire | Compromised tokens valid indefinitely |
| 2 | **Rate limiting** | Not implemented on any endpoint | Brute force / DoS vulnerable |
| 3 | **Sync-specific policies** | 3 policies don't exist (Upload, Download, Checkpoint) | Sync endpoints unprotected |
| 4 | **Flutter users.status column** | Missing from `user_table.dart` | Cannot store account status locally |
| 5 | **Flutter institutions fields** | 7 columns missing (type, status, email, phone, state, country, address) | Institution data incomplete |
| 6 | **Flutter memberships.joined_at** | Missing from `institution_membership_table.dart` | Membership data incomplete |
| 7 | **sync_outbox registration** | Defined but not in `onCreate`/`onUpgrade` | Sync impossible |

### High (P1 — Before API Implementation)

| # | Control | Gap |
|---|---------|-----|
| 8 | **LectureSessionPolicy::create()** | Restricts to admin; lecturers need create for sync upload |
| 9 | **Policy explicit registration** | Auto-discovery only; explicit in AppServiceProvider recommended |
| 10 | **UUID-to-local-ID mapping** | Architectural decision needed for sync download |
| 11 | **SyncOutbox model typos** | `opertation`→`operation`, `createdAt`→`created_at` |
| 12 | **Nullable FKs should be NOT NULL** | `academic_sessions.institution_id`, `levels.academic_program_id` |

---

## 6. Deferred Implementation Tasks

| Task | Reason for Deferral |
|------|---------------------|
| Multi-account token support | Single slot (id=1) by approved design |
| Hardware-backed keystore | Not required per approved design |
| Account_id on domain tables | Defense-in-depth; not required for MVP |
| Offline lease/expiry period | No approved duration (UNRESOLVED) |
| AttendanceRecord.status sync direction | UNRESOLVED — Flutter-only vs Laravel |
| LectureSession time field alignment | UNRESOLVED — Flutter from_time/to_time vs Laravel start_at/end_at |

---

## 7. Unresolved Architectural Decisions

| # | Decision | Options | Status |
|---|----------|---------|--------|
| 1 | **Offline lease duration** | No limit / 30 days / 90 days / configurable | UNRESOLVED |
| 2 | **Token expiration** | Never / 30 days / 90 days / sliding | UNRESOLVED |
| 3 | **AttendanceRecord.status** | Keep Flutter-only / Add to Laravel / Remove | UNRESOLVED |
| 4 | **UUID mapping strategy** | Store both / Map on-the-fly / server_id column | UNRESOLVED |
| 5 | **LectureSession time fields** | Migrate Flutter / Keep both / Transform in sync | UNRESOLVED |
| 6 | **Account switch outbox isolation** | Add account_id / Clear outbox / Logic only | UNRESOLVED |
| 7 | **Rate limit tiers** | Per IP / Per device / Per user / Per institution | UNRESOLVED |

---

## 8. Final Recommendation

### Documentation Completeness: **COMPLETE**

The security and multi-tenancy model is **comprehensively documented** in `docs/architecture/authentication-and-authorization.md`. All 12 required coverage areas are addressed:

1. ✅ Security architecture and trust boundaries
2. ✅ Global identity and institution memberships
3. ✅ Multi-tenancy and institution data isolation
4. ✅ Roles, permissions and authorization responsibilities
5. ✅ Authentication and Sanctum token security
6. ✅ Flutter local token protection
7. ✅ Device registration, authorization and revocation
8. ✅ Account switching and local data isolation
9. ✅ Offline security and authorization limitations
10. ✅ API security and protected resources
11. ✅ Data ownership and access restrictions
12. ✅ Security failure and recovery behavior

### Implementation Readiness: **INCOMPLETE**

**The roadmap stage "Document the Security and Multi-Tenancy Model" can be marked COMPLETE for documentation purposes.**

However, the **system is not secure for production** until the P0/P1 implementation gaps are resolved. The documentation explicitly identifies all gaps, classifies them, and distinguishes between:
- Documented but not implemented (expected)
- Implemented and verified
- Missing and blocking
- Unresolved decisions requiring clarification

### Next Steps (Implementation Phase)

1. **P0**: Fix Flutter schema gaps (users.status, institutions.*, memberships.joined_at, sync_outbox registration)
2. **P0**: Configure `sanctum.expiration` (recommend 30 days sliding)
3. **P0**: Implement rate limiting middleware
4. **P1**: Create sync-specific policies (Upload, Download, Checkpoint)
5. **P1**: Fix LectureSessionPolicy::create() for lecturer sync upload
6. **P1**: Explicitly register policies in AppServiceProvider
7. **P1**: Resolve UUID mapping, time field alignment, AttendanceRecord.status decisions
8. **Then**: Mark security implementation stage complete