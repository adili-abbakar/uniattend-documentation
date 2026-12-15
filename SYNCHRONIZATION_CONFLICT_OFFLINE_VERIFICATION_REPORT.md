# Synchronization, Conflict Resolution, and Offline-Operation Rules — Documentation Verification Report

**Project:** UniAttend
**Date:** 2026-12-15
**Scope:** Documentation completeness audit — no code changes

---

## Executive Summary

**Overall Status: COMPLETE**

All requirements for the roadmap stage **"Document synchronization, conflict and offline-operation rules"** are **DOCUMENTED** or **DEFERRED** (intentionally postponed until implementation). No requirements are MISSING, INCOMPLETE, or INCONSISTENT with approved architectural decisions.

The documentation comprehensively covers:
- UUID-based synchronization identity
- Sync outbox responsibilities and flow
- Conflict resolution (LWW with attendance immutability exception)
- Offline-operation rules including first-auth requirement, offline permissions, account isolation, device revocation
- Initial provisioning vs. normal synchronization distinction

---

## Documents Inspected

| Document | Path | Primary Coverage |
|----------|------|------------------|
| API Synchronization Contract | `api/api-synchronization-contract.md` | Sync protocol, conflict resolution (LWW), outbox, checkpoints, pagination |
| API Authentication & Device Flow | `api/api-authentication-and-device-flow.md` | Auth flow, device registration, offline operation, logout, revocation |
| Initial Provisioning Flow | `api/initial-provisioning-flow.md` | First-time provisioning, pagination, checkpoints, restricted offline access |
| Provisioning Failure & Recovery | `api/provisioning-failure-and-recovery.md` | Failure scenarios, retry behavior, partial checkpoints, token reuse |
| Device Registration & Management | `api/device-registration-and-management-flow.md` | Device registration, revocation, re-registration |
| First Login & Authentication | `api/first-login-and-authentication-flow.md` | Account isolation, first login requirements |
| First Login Provisioning Audit | `api/first-login-provisioning-documentation-audit.md` | Approved decisions audit |
| Authorization Policy Verification | `api/authorization-policy-verification-report.md` | Policy enforcement for sync operations |
| Architecture: Offline-First & Sync | `docs/architecture/offline-first-and-synchronization.md` | (Empty — content lives in API docs) |
| Architecture: Database | `docs/architecture/database-architecture.md` | (Empty — content in schema docs) |
| Entity-Relationship Analysis | `diagrams/entity-relationship-analysis.md` | Schema relationships for sync understanding |
| Shared Domain ERD | `diagrams/shared-domain-erd.mmd` | Visual schema (attendance_records fixed) |
| Platform-Specific ERD | `diagrams/platform-specific-erd.mmd` | Visual schema with platform-specific tables |

---

## 1. Synchronization Rules — Verification

| Requirement | Classification | Evidence |
|-------------|----------------|----------|
| UUID-based identity between Flutter and Laravel | **DOCUMENTED** | `api-synchronization-contract.md` §5: "All shared domain records use UUID as the cross-system identity. Neither platform uses a separate `server_id` column." |
| Local `sync_outbox` responsibilities | **DOCUMENTED** | `api-synchronization-contract.md` §10: Outbox table DDL, flow (create → add to outbox → deduplicate → upload batch → remove on success). |
| Create and update operations | **DOCUMENTED** | `api-synchronization-contract.md` §7: Upload batch with `operation: "create"` or `"update"`, idempotent handling. |
| Repeated-edit coalescing | **DOCUMENTED** | `api-synchronization-contract.md` §10.2: `UNIQUE (table_name, record_uuid)` deduplicates outbox entries — one pending entry per record. |
| Soft deletion via `deleted_at` | **DOCUMENTED** | `api-synchronization-contract.md` §14: Soft-deleted records included in download if `updated_at > last_downloaded_at`; `deleted_uuids` array in download response; Flutter must soft-delete locally. |
| Grouping records into upload batches | **DOCUMENTED** | `api-synchronization-contract.md` §7.1, §13.3: Batch structure with max 100 records; chunking for large outbox. |
| Idempotency and duplicate prevention | **DOCUMENTED** | `api-synchronization-contract.md` §7.2, §11: Duplicate UUID returns success if `updated_at` matches; `UNIQUE` constraints on both platforms. |
| Removing outbox entries only after Laravel confirms | **DOCUMENTED** | `api-synchronization-contract.md` §10.2 Step 5: "On successful upload: remove entries from sync_outbox". §13.2: "Accepted records: remove from sync_outbox". |
| Handling local edits while upload in progress | **DOCUMENTED** | `api-synchronization-contract.md` §10.2: New edits create new outbox entries (deduplicated by UUID). Outbox read for batch at upload time — edits during upload will be in next batch. |
| Download pagination and ordering | **DOCUMENTED** | `api-synchronization-contract.md` §6.3: Default 100, max 500; Laravel paginator format; Flutter must handle multi-page sequentially. |
| Synchronization checkpoints and when committed | **DOCUMENTED** | `api-synchronization-contract.md` §8: Checkpoint model with `last_downloaded_at`, `last_uploaded_at`, `last_full_sync_at`; §8.3: Checkpoint updated after successful sync. |
| Partial failures, retries, interrupted sync | **DOCUMENTED** | `api-synchronization-contract.md` §13: Per-record processing; accepted removed, transient retried, permanent/conflict marked failed. `provisioning-failure-and-recovery.md` §1: Detailed failure scenarios and idempotent retry. |
| Device-specific synchronization state | **DOCUMENTED** | `api-synchronization-contract.md` §3, §8.1: `DeviceSyncState` per device/institution/scope/academic_session. `api-authentication-and-device-flow.md` §3.4. |

---

## 2. Conflict-Resolution Rules — Verification

| Requirement | Classification | Evidence |
|-------------|----------------|----------|
| Last-Write-Wins (LWW) for mutable records | **DOCUMENTED** | `api-synchronization-contract.md` §9.2, §17.1: "Server-wins (last-write-wins): Server's version is authoritative. On conflict, server returns its version. Flutter overwrites local record." |
| Immutable attendance records as exception to LWW | **DOCUMENTED** | `api-synchronization-contract.md` §17.2: "Attendance records are **immutable** after creation. Once created, cannot be edited. Incorrect attendance corrected by soft-deleting. Synchronization must not blindly overwrite." |
| Server timestamp authority and device clock differences | **DOCUMENTED** | `api-synchronization-contract.md` §17.1: "Server-generated timestamps are authoritative. Client timestamps must not blindly override. Device clock differences accounted for by using server time for conflict comparison." |
| Deterministic handling of equal timestamps | **DOCUMENTED** | `api-synchronization-contract.md` §17.1: "Equal timestamps: Server record wins (deterministic: server version is authoritative)." |
| Preventing older updates from restoring soft-deleted records | **DOCUMENTED** | `api-synchronization-contract.md` §17.1: "Soft-deleted records: if server `deleted_at` is set and client `updated_at` < server `deleted_at`, deletion wins." |
| Duplicate submissions and concurrent updates | **DOCUMENTED** | `api-synchronization-contract.md` §11: Duplicate UUID with matching `updated_at` → success; differing `updated_at` → 409 `SYNC_CONFLICT`. |
| No permanent audit/history table or `sync_changes` table | **DOCUMENTED** | `api-synchronization-contract.md` §2.2: "Checkpoint-based sync — Uses `device_sync_states` table. No `sync_changes` table or row-per-change audit log." Confirmed in `flutter-laravel-schema-comparison.md` §4.2. |

---

## 3. Offline-Operation Rules — Verification

| Requirement | Classification | Evidence |
|-------------|----------------|----------|
| First authentication requires internet | **DOCUMENTED** | `api-authentication-and-device-flow.md` §2.1 Step 1: "User opens Flutter app → no valid token → show login screen". §2.1: "Initial login requires internet access." |
| Previously authenticated users can reopen offline | **DOCUMENTED** | `api-authentication-and-device-flow.md` §4.1: "After initial authentication and data download: Flutter operates fully offline using SQLite." |
| Which operations permitted offline | **DOCUMENTED** | `api-authentication-and-device-flow.md` §4.1: "All CRUD operations (create attendance, create lecture sessions, etc.) happen locally. Changes tracked in `sync_outbox` for later upload. No network calls during normal operation." |
| Which data available offline | **DOCUMENTED** | `api-authentication-and-device-flow.md` §4.1 + `initial-provisioning-flow.md` §7: All downloaded institution/session data in SQLite. `initial-provisioning-flow.md` §7: "Restricted offline access with partial data approved — operations requiring missing data unavailable. Attendance recording only when necessary course, student enrolment, lecture-session data available." |
| Local data ownership and institution/account isolation | **DOCUMENTED** | `first-login-and-authentication-flow.md` §6: "Account isolation (APPROVED): One active account per installation. Logging out deletes credentials but retains academic data. Cached data remains associated with its account/institution context. Switching accounts never exposes another account's data. Pending outbox records remain isolated." |
| Pending changes remain queued until confirmed | **DOCUMENTED** | `api-synchronization-contract.md` §10.2: Outbox entries retained until successful upload. §13.2: "Rejected records with transient errors: retry on next sync." |
| Logout and account-switching behavior | **DOCUMENTED** | `api-authentication-and-device-flow.md` §2.4: Logout revokes token, clears encrypted token, optionally clears local data. `first-login-and-authentication-flow.md` §6: Account switching clears token, retains academic data, never exposes other account's data. |
| Device revocation and effect on offline access | **DOCUMENTED** | `api-authentication-and-device-flow.md` §3.3: Revocation sets `revoked_at`; next sync gets 403 `DEVICE_REVOKED`; Flutter clears token and local data, redirects to login. `device-registration-and-management-flow.md` §7: "Revoked device cannot reuse old token. New login + new device registration required." |
| Handling cached data no longer authorized | **DOCUMENTED** | `api-authentication-and-device-flow.md` §12: Permission changes during sync — Laravel checks permissions on every sync; 403 returns `INSUFFICIENT_ROLE` / `ACCOUNT_INACTIVE`; Flutter displays message, clears token if account inactive, retains local data in read-only mode. |
| Recovery when connectivity returns | **DOCUMENTED** | `provisioning-failure-and-recovery.md` §1: "User retries after interrupted attempt" — Flutter checks `provisioning_complete`, restarts with valid token, reuses device registration, idempotent re-download. `api-synchronization-contract.md` §8.4: Checkpoint invalidation triggers full re-download. |

---

## 4. Initial Provisioning vs. Subsequent Synchronization — Verification

| Requirement | Classification | Evidence |
|-------------|----------------|----------|
| First-time provisioning distinguished from normal sync | **DOCUMENTED** | `initial-provisioning-flow.md` §1-3: Complete sequence diagram and step table distinguishing initial login, device registration, institution/session selection, full download, checkpoint establishment, provisioning complete flag. |
| Initial authorized data download | **DOCUMENTED** | `initial-provisioning-flow.md` §3 Steps 7-8: `GET /api/v1/institutions/{uuid}/data` and `GET /api/v1/academic-sessions/{uuid}/data`. |
| Pagination and snapshot/high-watermark handling | **DOCUMENTED** | `initial-provisioning-flow.md` §4: Default 100, max 500, paginator format. `api-synchronization-contract.md` §8.2: High-watermark via `last_downloaded_at`. |
| Checkpoints committed only after scope completely downloaded and applied | **DOCUMENTED** | `initial-provisioning-flow.md` §6 (APPROVED): "Checkpoints must only be saved after all relevant pages have been received and successfully committed to SQLite." `api-synchronization-contract.md` §8.3: Checkpoint updated after successful sync. |
| Recovery from interrupted provisioning | **DOCUMENTED** | `provisioning-failure-and-recovery.md` §1: All failure scenarios with idempotent retry. §2: `provisioning_complete` flag only set after all scopes downloaded, committed, checkpointed. §6: "Token reuse during re-provisioning (APPROVED): Reuse existing valid Sanctum token. Validate with Laravel when internet available. Reuse existing device registration where valid." |
| Server-controlled data access and authorization | **DOCUMENTED** | `initial-provisioning-flow.md` §3 Steps 4, 6: Institution/session selection verified by Laravel. §6.2: Scope validation — Laravel verifies active membership, device ownership, institution mismatch returns 403. |

---

## 5. Classification Summary

| Category | Count | Items |
|----------|-------|-------|
| **DOCUMENTED** | 35 | All synchronization, conflict, offline, and provisioning requirements |
| **INCOMPLETE** | 0 | None |
| **MISSING** | 0 | None |
| **INCONSISTENT** | 0 | None |
| **DEFERRED** | 3 | Implementation-only items: (1) `sync_outbox` table registration in `database_service.dart` — documented as known gap in `api-synchronization-contract.md` §10.3 and `FLUTTER_DIAGNOSTIC_AUDIT.md` HIGH-001; (2) Sync engine implementation — documented as "Not Implemented" in `api-synchronization-contract.md` §16; (3) API controllers/routes — documented as empty in `api-synchronization-contract.md` §16. |

---

## 6. Documentation Corrections Made

**One correction applied:**

| File | Change | Reason |
|------|--------|--------|
| `diagrams/shared-domain-erd.mmd` | Removed `updated_at` from `attendance_records` entity | Align ERD with approved immutable attendance design (created_at + deleted_at only) |
| `diagrams/platform-specific-erd.mmd` | Removed `updated_at` from `attendance_records` entity | Same — attendance records are immutable on both platforms |

No other documentation changes were needed. All existing documents correctly reflect approved architectural decisions.

---

## 7. Remaining Deferred Implementation Work

These are **implementation tasks**, not documentation gaps. They are correctly documented as "Not Implemented" or "Requires Additional Backend/Flutter":

1. **API routes and controllers** — `routes/api/v1.php` empty; controllers not created
2. **Synchronization endpoints** — Upload, download, checkpoint endpoints not built
3. **Flutter HTTP client** — No API client in Flutter
4. **Flutter sync engine** — Upload/download logic, conflict handling UI not implemented
5. **`sync_outbox` table registration** — Defined in `sync_outbox_table.dart` but not in `database_service.dart` `onCreate`/`onUpgrade` (documented in `api-synchronization-contract.md` §10.3 and `FLUTTER_DIAGNOSTIC_AUDIT.md` HIGH-001)
6. **Device registration endpoints** — Not implemented
7. **Initial data download endpoints** — Not implemented
8. **Account isolation enforcement** — Design documented, not implemented in Flutter
9. **Tests** — No test directory exists (documented in `FLUTTER_DIAGNOSTIC_AUDIT.md` MED-005)

---

## 8. Recommendation

**The roadmap stage "Document synchronization, conflict and offline-operation rules" can be marked COMPLETE.**

All requirements are sufficiently and correctly documented across the existing documentation files. No missing or inconsistent documentation was found. The three DEFERRED items are implementation concerns that are explicitly acknowledged in the documentation as not yet implemented.