# Provisioning Failure and Recovery — UniAttend

## 1. Failure Scenarios

### Internet unavailable during first login
- Flutter shows "No internet connection" error.
- Login is not attempted.
- No token stored. App remains on login screen.
- **Recovery:** User retries when internet is available.

### Invalid login credentials
- Laravel returns 401 `INVALID_CREDENTIALS`.
- Flutter shows error message.
- No token stored. No provisioning started.
- **Recovery:** User corrects credentials and retries.

### Inactive or suspended account
- Laravel returns 403 `ACCOUNT_INACTIVE` or `ACCOUNT_SUSPENDED`.
- Flutter shows appropriate message.
- No token stored.
- **Recovery:** User contacts administrator.

### Device registration failure
- If login succeeds but device registration fails (e.g., network drop), token may be stored but provisioning incomplete.
- **Recovery:** On next launch, Flutter detects incomplete provisioning, retries device registration using stored token.

### No institution memberships
- Laravel returns empty memberships list.
- Flutter shows "No institution access" message.
- Token may be stored but no data to download.
- **Recovery:** User contacts administrator to be assigned to an institution.

### Institution access revoked
- During provisioning, Laravel returns 403 `TENANT_MISMATCH` or `MEMBERSHIP_NOT_FOUND`.
- Flutter clears token, redirects to login.
- **Recovery:** User re-authenticates (may get new memberships).

### Academic session unavailable
- No active academic sessions for selected institution.
- Flutter shows "No academic sessions available" message.
- **Recovery:** User contacts administrator.

### Download interrupted halfway
- Network drops during paginated download.
- Partial data may be in SQLite (if not transactional).
- **Recovery:** Flutter detects incomplete provisioning on next launch, restarts download from beginning. UUID-based upsert makes re-download idempotent. Partial data is overwritten.

### SQLite insertion failure
- Database error during insert.
- Transaction rolls back; no partial data committed.
- **Recovery:** Flutter shows error, retries provisioning. No checkpoint saved.

### Application closed during provisioning
- Provisioning incomplete flag not set.
- On next launch, Flutter detects incomplete state, restarts provisioning.
- **Recovery:** Idempotent re-download (UUID upsert). No duplicate data.

### Token becomes invalid during provisioning
- Laravel returns 401 during a download request.
- Flutter clears token, redirects to login.
- Partially downloaded data remains in SQLite (not committed as complete).
- **Recovery:** User re-authenticates, provisioning restarts.

### User retries after interrupted attempt
- Flutter checks `provisioning_complete` flag.
- If false: restarts provisioning, reusing existing valid token (APPROVED).
- Token validated with Laravel when internet available before continuing.
- Existing device registration reused where valid.
- New login required only when token invalid or revoked.
- All downloads are idempotent (UUID upsert).

## 2. Preventing Incomplete Provisioning

- `provisioning_complete` flag is **only** set after ALL of:
  1. All institution data pages received and committed.
  2. All session data pages received and committed.
  3. Checkpoint saved successfully.
- If any step fails, flag remains false.
- App checks flag on launch; if false, enters provisioning mode.

## 3. Checkpoint Safety

- Checkpoint (`POST /api/v1/sync/checkpoint`) is called **only** after:
  - All download pages received
  - All records committed to SQLite
  - No errors during insertion
- `last_downloaded_at` set to server's `server_timestamp` from the **last successful download response**.
- If download is interrupted, no checkpoint is saved; re-download starts from scratch (or from last saved checkpoint if partial).

## 4. Database Transactions

- Each download phase (institution data, session data) wrapped in a SQLite transaction.
- If any insert fails, entire phase rolls back.
- Checkpoint saved only after successful commit of both phases.

## 5. Safe Retry Behavior

- All downloads are idempotent (UUID-based upsert).
- Re-downloading does not create duplicates.
- Soft-deleted records from server are applied (deleted_uuids).
- Re-provisioning after failure is safe and does not corrupt data.

## 6. Approved Design Decisions

1. **Account isolation (APPROVED):** One active account per installation. Logging out deletes credentials but retains academic data. Cached data remains associated with its account/institution context. Switching accounts never exposes another account's data. Pending outbox records remain isolated.

2. **Token reuse during re-provisioning (APPROVED):** Reuse existing valid Sanctum token when retrying interrupted provisioning. Validate token with Laravel when internet available. Reuse existing device registration where valid. No unnecessary additional tokens. New login required when token invalid or revoked.

3. **Partial checkpoint saving (APPROVED):** Checkpoints may be saved for independently completed provisioning scopes. Never advance a checkpoint for an incomplete scope. Checkpoints saved only after all relevant pages received and committed to SQLite. Retries safe and idempotent.

4. **Offline access with partial data (APPROVED):** Allow restricted offline access to successfully downloaded data while provisioning incomplete. Clearly indicate provisioning incomplete. Operations requiring missing data unavailable. Attendance recording only when necessary course, student enrolment, and lecture-session data available. Incomplete provisioning never treated as successful.

## 6a. Remaining Unresolved Decisions

1. **Revoked device re-registration:** Whether a revoked installation can register again. Recommendation: allow re-registration with new Device record.
2. **Conflict resolution strategy:** Server-wins vs. user-prompted. Recommendation: server-wins (last-write-wins).
3. **`scanned_at` column on Laravel attendance_records:** Needed for sync accuracy. Requires migration if added.

## 7. Related Documents

- `initial-provisioning-flow.md`
- `api-synchronization-contract.md` §13 Partial Batch Failure Handling
- `first-login-and-authentication-flow.md`