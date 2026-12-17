# Centralized Exception Handling — UniAttend

**Location:** `attendance_management_system_web/bootstrap/app.php`
**Framework:** Laravel v13
**API base path:** `/api/v1/`
**Response envelope:** 4-field (`status`, `message`, `data`, `errors`)

---

## 1. Where Centralized Handling Lives

All API exception handling is configured in `bootstrap/app.php` via the `withExceptions()` closure. The closure registers:

1. `shouldRenderJsonWhen()` — determines when JSON responses are used (API requests or `Accept: application/json`)
2. `render()` — the central exception-to-response callback

Non-API/web requests return `null` from the render callback, allowing Laravel's default web exception handling to operate unchanged.

---

## 2. Supported Exception Types

| Exception | HTTP Status | ApiResponse Method | Error Code |
|-----------|-------------|-------------------|------------|
| `HttpResponseException` | Carried response | `$e->getResponse()` | N/A |
| `BusinessRuleException` | `$e->getCode()` (default 422) | `ApiResponse::failure()` | `$e->getErrorCode()` |
| `SynchronizationException` | `$e->getCode()` (default 422) | `ApiResponse::failure()` | `$e->getErrorCode()` |
| `ModelNotFoundException` | 404 | `ApiResponse::notFound()` | N/A |
| `NotFoundHttpException` | 404 | `ApiResponse::notFound()` | N/A |
| `AuthorizationException` → `HttpException(403)` | 403 | `ApiResponse::forbidden()` | N/A |
| `AuthenticationException` | 401 | `ApiResponse::unauthenticated()` | N/A |
| `ThrottleRequestsException` | 429 | `ApiResponse::tooManyRequests()` | N/A |
| `ValidationException` | 422 | `ApiResponse::validationFailure()` | N/A |
| Unexpected `Throwable` | 500 | `ApiResponse::serverError()` | N/A |

### Important: Laravel 13 `prepareException()` Behavior

Laravel 13's `Handler::prepareException()` converts certain exception types before render callbacks run:

- `ModelNotFoundException` → `NotFoundHttpException` (404)
- `AuthorizationException` → `HttpException(403)`

The render callback checks for both the original type (`AuthorizationException`) and the converted type (`HttpException` with status 403) to ensure correct handling regardless of conversion.

### Custom Exceptions

| Class | Namespace | Extends | Constructor |
|-------|-----------|---------|-------------|
| `BusinessRuleException` | `App\Exceptions` | `\Exception` | `($message, $errorCode, $httpStatus, ?Throwable $previous)` |
| `SynchronizationException` | `App\Exceptions` | `\Exception` | `($message, $errorCode, $httpStatus, ?Throwable $previous)` |

Both extend `\Exception` (not `Illuminate\Routing\Exceptions\*` which doesn't exist). Both accept `?Throwable $previous` for exception chaining.

---

## 3. Throwing Custom Exceptions

```php
use App\Exceptions\BusinessRuleException;
use App\Support\Api\ErrorCode;

// With custom message, error code, and HTTP status
throw new BusinessRuleException(
    'Device is revoked.',
    ErrorCode::DEVICE_REVOKED,
    403
);

// With chained previous exception
throw new SynchronizationException(
    'Sync conflict on record.',
    ErrorCode::SYNC_CONFLICT,
    409,
    $previousException
);

// With defaults
throw new BusinessRuleException(); // 422, INVALID_REQUEST
throw new SynchronizationException(); // 422, SYNC_CONFLICT
```

### Error Codes

Defined in `App\Support\Api\ErrorCode`. Common codes:

| Code | Meaning |
|------|---------|
| `INVALID_REQUEST` | General invalid request |
| `RECORD_NOT_FOUND` | Referenced record does not exist |
| `TENANT_MISMATCH` | User doesn't belong to the institution |
| `INSUFFICIENT_ROLE` | User lacks required role |
| `DEVICE_REVOKED` | Device access has been revoked |
| `SYNC_CONFLICT` | Synchronization conflict |
| `DUPLICATE_RECORD` | Record already exists |

---

## 4. API Response Format

All API exception responses use the standard four-field envelope:

```json
{
    "status": "failure",
    "message": "Human-readable error message.",
    "data": null,
    "errors": null
}
```

| Exception Type | `errors` Field |
|---------------|----------------|
| `BusinessRuleException` / `SynchronizationException` | `['code' => 'ERROR_CODE']` |
| `ValidationException` | `['field_name' => ['Error message.']]` |
| All others | `null` |

### Example: BusinessRuleException

```json
{
    "status": "failure",
    "message": "Device is revoked.",
    "data": null,
    "errors": {
        "code": "DEVICE_REVOKED"
    }
}
```

### Example: ValidationException

```json
{
    "status": "failure",
    "message": "The given data was invalid.",
    "data": null,
    "errors": {
        "email": ["The email field is required."],
        "device.installation_uuid": ["The device.installation_uuid must be a valid UUID."]
    }
}
```

### Example: Unexpected Exception (Production)

```json
{
    "status": "failure",
    "message": "Internal server error.",
    "data": null,
    "errors": null
}
```

No stack traces, SQL queries, file paths, or internal implementation details are exposed.

---

## 5. Validation vs Authorization

- **Validation** (`rules()` in Form Requests): Determines if request data is well-formed. Fails with HTTP 422.
- **Authorization** (`authorize()` in Form Requests or Gate/Policy checks): Determines if the user may perform the action. Fails with HTTP 403.

An `exists` rule alone does not establish permission. Authorization must be checked separately.

---

## 6. Production Behavior

- `APP_DEBUG` should be `false` in production
- Unexpected exceptions return HTTP 500 with no internal details
- All exceptions are logged by Laravel's default exception reporter before rendering
- Custom exceptions (`BusinessRuleException`, `SynchronizationException`) are not exposed as generic 500 errors — they retain their specific HTTP status and error code

---

## 7. Adding Future Custom Exception Handlers

1. Create the exception class extending `\Exception` (or `\Throwable`-compatible base)
2. Add a `use` import in `bootstrap/app.php`
3. Add a check in the `render()` callback, following the existing pattern
4. Use `ApiResponse` helpers for consistent response formatting
5. Add tests in `tests/Feature/Api/ExceptionHandlerTest.php`

Example pattern:

```php
use App\Exceptions\MyCustomException;

// In the render callback:
if ($e instanceof MyCustomException) {
    return ApiResponse::failure(
        $e->getMessage(),
        ['code' => $e->getErrorCode()],
        $e->getCode()
    );
}
```

---

## 8. Files

| File | Purpose |
|------|---------|
| `bootstrap/app.php` | Central exception handling configuration |
| `app/Exceptions/BusinessRuleException.php` | Custom business rule exception |
| `app/Exceptions/SynchronizationException.php` | Custom synchronization exception |
| `app/Support/Api/ApiResponse.php` | Standard API response helpers |
| `app/Support/Api/ErrorCode.php` | Application error code constants |
| `tests/Feature/Api/ExceptionHandlerTest.php` | Exception handler integration tests |

---

## 9. Test Results

| Test Suite | Result |
|------------|--------|
| `php artisan test` | 91 passed, 0 failed |
| Assertions | 239 |
