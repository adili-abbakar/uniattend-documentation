# API Response, Validation, and Error-Handling Conventions

## Overview

UniAttend uses a consistent JSON response envelope for all API responses under the `/api/v1/` prefix. The envelope contains exactly four top-level fields: `status`, `message`, `data`, and `errors`.

## Response Envelope

Every API response follows this structure:

```json
{
    "status": "success",
    "message": "Request completed successfully.",
    "data": {},
    "errors": null
}
```

### Fields

| Field | Type | Always Present | Description |
|-------|------|----------------|-------------|
| `status` | string | Yes | `success`, `failure`, or `partial` |
| `message` | string | Yes | Human-readable explanation of the result |
| `data` | mixed | Yes | Successful response content, or `null` on failure |
| `errors` | mixed | Yes | Error details when applicable, or `null` on success |

## Response Types

### Success

```json
{
    "status": "success",
    "message": "Resource created successfully.",
    "data": {
        "uuid": "550e8400-e29b-41d4-a716-446655440000",
        "name": "Engineering"
    },
    "errors": null
}
```

- HTTP status: `200` or `201`
- `status` = `success`
- `data` = returned content
- `errors` = `null`

### Failure

```json
{
    "status": "failure",
    "message": "Validation failed.",
    "data": null,
    "errors": {
        "email": ["The email field is required."]
    }
}
```

- HTTP status: `400`, `401`, `403`, `404`, `409`, `422`, etc.
- `status` = `failure`
- `data` = `null`
- `errors` = structured error details or `null`

### Partial Success

Used for batch operations where some records succeed and others fail:

```json
{
    "status": "partial",
    "message": "8 of 10 attendance records were processed successfully.",
    "data": {
        "successful": [
            {
                "uuid": "record-uuid-1",
                "status": "created"
            }
        ],
        "summary": {
            "total": 10,
            "successful": 8,
            "failed": 2
        }
    },
    "errors": [
        {
            "uuid": "record-uuid-9",
            "code": "DUPLICATE_RECORD",
            "message": "This attendance record already exists."
        }
    ]
}
```

- HTTP status: `200` (recommended — the request itself succeeded; individual item failures are in `errors`)
- `status` = `partial`
- `data` = successfully processed records + summary
- `errors` = details of failed records

## HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful request (including partial success) |
| 201 | Created | Resource created successfully |
| 204 | No Content | Not used — conflicts with the four-field envelope requirement |
| 400 | Bad Request | Client error, malformed request |
| 401 | Unauthenticated | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Resource conflict (e.g., duplicate) |
| 422 | Unprocessable Entity | Validation failure |
| 429 | Too Many Requests | Rate limiting |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Temporary service unavailability |

**HTTP 204 is not used** because the four-field envelope requires a JSON body. All responses include the envelope even on success.

## Application-Specific Error Codes

Laravel handles HTTP status codes. Application-specific error codes are used only where the Flutter client needs to distinguish a particular domain condition:

| Code | Meaning |
|------|---------|
| `DEVICE_REVOKED` | A device has been revoked and cannot sync |
| `SYNC_CONFLICT` | Synchronization conflict detected |
| `DUPLICATE_RECORD` | A record already exists |
| `TENANT_MISMATCH` | Resource belongs to a different institution |
| `INVALID_UUID` | Provided UUID is invalid or malformed |
| `INSTITUTION_NOT_FOUND` | Institution does not exist |
| `MEMBERSHIP_NOT_FOUND` | Membership does not exist |
| `INSUFFICIENT_ROLE` | User role is insufficient for the operation |
| `ACCOUNT_INACTIVE` | User account is inactive |
| `ACCOUNT_SUSPENDED` | User account is suspended |
| `INVALID_REQUEST` | General invalid request |

Error codes appear in the `errors` array under a `code` field.

## Validation

Validation uses Laravel's built-in validation engine via Form Request classes.

### Base Form Request

`App\Http\Requests\Api\V1\ApiRequest` is the base class for all API form requests. It:

- Provides a default `authorize()` returning `true` (policies handle authorization separately)
- Overrides `failedValidation()` to format errors into the 4-field envelope with HTTP 422
- Requires subclasses to implement `rules()`

All API form requests should extend `ApiRequest`:

```php
namespace App\Http\Requests\Api\V1\Academic;

use App\Http\Requests\Api\V1\ApiRequest;

class StoreFacultyRequest extends ApiRequest
{
    public function rules(): array
    {
        return [
            'name' => 'required|string|max:255',
            'institution_id' => 'required|uuid',
        ];
    }
}
```

### Validation Error Format

Validation errors are returned in the `errors` field as an array keyed by field name:

```json
{
    "status": "failure",
    "message": "The given data was invalid.",
    "data": null,
    "errors": {
        "name": ["The name field is required."],
        "institution_id": ["The institution id must be a valid UUID."]
    }
}
```

## Exception Handling

All exceptions thrown during API requests (`/api/v1/` or JSON requests) are caught and rendered as the 4-field JSON envelope.

### Exception Mapping

| Exception | HTTP Status | Error Code |
|-----------|-------------|------------|
| `BusinessRuleException` | From exception (default 422) | From `getErrorCode()` |
| `SynchronizationException` | From exception (default 422) | From `getErrorCode()` |
| `ModelNotFoundException` | 404 | `null` |
| `AuthenticationException` | 401 | `null` |
| `AuthorizationException` | 403 | `null` |
| `ThrottleRequestsException` | 429 | `null` |
| `ValidationException` | 422 | `null` |
| `Throwable` (unexpected) | 500 | `null` |

Unexpected server errors return a generic message without stack traces or internal details.

## API Version Prefix

All API routes are under the `/api/v1/` prefix. The route file is `routes/api/v1.php`, included from `routes/api.php`.

## Usage in Controllers

```php
use App\Support\Api\ApiResponse;

// Success
return ApiResponse::success($data, 'Resource retrieved.');

// Created
return ApiResponse::created($resource, 'Resource created.');

// Failure
return ApiResponse::failure('Resource not found.', null, 404);

// Validation failure
return ApiResponse::validationFailure($errors);

// Partial success (batch operations)
return ApiResponse::partial($data, $errors, '8 of 10 processed.');

// Custom exception
throw new BusinessRuleException('Device is revoked.', ErrorCode::DEVICE_REVOKED, 403);
```

## What Is Not Covered

- Web page responses (Blade templates, redirects) — unaffected by these conventions
- API authentication implementation (Sanctum) — already configured
- Domain-specific business logic — handled by services and controllers
- Synchronization endpoints — planned for future implementation
