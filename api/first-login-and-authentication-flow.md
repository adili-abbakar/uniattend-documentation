# First Login and Authentication Flow — UniAttend

## 1. Responsibilities

| Responsibility | Laravel | Flutter |
|----------------|---------|---------|
| Validate credentials | ✅ | ❌ |
| Check account status (active/inactive/suspended) | ✅ | ❌ |
| Issue Sanctum personal access token | ✅ | ❌ |
| Return user + memberships | ✅ | ❌ |
| Store encrypted token | ❌ | ✅ (SecureTokenStorage) |
| Establish local session | ❌ | ✅ |
| Offline access after login | ❌ | ✅ |

## 2. First Login Sequence

1. Lecturer opens UniAttend → Flutter shows login screen.
2. Lecturer enters email + password.
3. Flutter sends `POST /api/v1/auth/login` with credentials + device info.
4. Laravel validates credentials (email/password match, account status active).
5. Laravel creates Sanctum personal access token.
6. Laravel returns token + user info + institution memberships + device info.
7. Flutter stores encrypted token via `SecureTokenStorage.storeToken()` (generates AES key, encrypts token, stores in `auth_tokens` table).
8. Flutter establishes local authenticated session (in-memory + token presence check).

**Mermaid sequence diagram:**

```mermaid
sequenceDiagram
    participant U as Lecturer
    participant F as Flutter
    participant L as Laravel
    U->>F: Open app
    F->>U: Show login screen
    U->>F: Enter credentials
    F->>L: POST /api/v1/auth/login
    L->>L: Validate credentials + account status
    L->>L: Create Sanctum token
    L-->>F: 200 { token, user, memberships, device }
    F->>F: SecureTokenStorage.storeToken(token)
    F->>F: Establish local session
    F->>U: Show app (authenticated)
```

## 3. Subsequent Application Launches

- Flutter checks `SecureTokenStorage.hasToken()`.
- If token exists: app enters authenticated mode, allows offline access using cached SQLite data.
- If no token: show login screen.
- Token validation against Laravel happens only when:
  - A sync operation is attempted
  - An explicit session validation call is made (e.g., `GET /api/v1/auth/me`)
  - Account status check is needed
- **No offline token validation**: Flutter cannot verify token validity without contacting Laravel. An expired/revoked token is only detected on the next network call.

**No internet connection:**
- Flutter allows full offline access using cached data.
- Token is not validated.
- Sync operations are queued in `sync_outbox` (when implemented).
- User is not forced to re-login.

**Token invalid or revoked:**
- On next network call (sync, session validation), Laravel returns 401/403.
- Flutter clears token via `SecureTokenStorage.deleteToken()`.
- Flutter redirects to login screen.
- Local academic data remains (not deleted).

## 4. Logout

1. User initiates logout.
2. Flutter sends `POST /api/v1/auth/logout` (with bearer token) — if online.
3. Laravel revokes the current Sanctum token.
4. Flutter calls `SecureTokenStorage.deleteToken()`.
5. Flutter clears in-memory session state.
6. **Academic data remains in SQLite** (not deleted).
7. On next login by a different user, account isolation must ensure cached data from previous user is not displayed.

**Account isolation (APPROVED):** One active account per installation. Only one lecturer may be actively logged in at a time. Logging out deletes authentication credentials but retains academic data. Cached data must remain associated with its appropriate account and institution context. Switching accounts must never expose another account's private or unauthorized cached data. Pending outbox records must remain isolated and must never be uploaded under another account.

## 5. Error Responses

| Scenario | HTTP | Error Code |
|----------|------|------------|
| Wrong credentials | 401 | `INVALID_CREDENTIALS` |
| Account inactive | 403 | `ACCOUNT_INACTIVE` |
| Account suspended | 403 | `ACCOUNT_SUSPENDED` |
| Token invalid | 401 | `TOKEN_INVALID` |
| Token expired | 401 | `TOKEN_EXPIRED` |

## 6. Related Documents

- `api-endpoint-catalogue.md` §1 Authentication
- `api-authentication-and-device-flow.md` §2 Authentication Flow
- `api-synchronization-contract.md` §12 Permission Changes During Sync