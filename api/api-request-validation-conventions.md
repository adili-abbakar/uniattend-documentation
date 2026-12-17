# API Request Validation Conventions — UniAttend

**Stage:** Laravel API Foundation — Request Validation
**Path:** `attendance_management_system_web/app/Http/Requests/Api/V1/ApiRequest.php`
**Base path:** `/api/v1/`
**Validation failure status:** HTTP 422

---

## 1. Overview

All API request validation is handled by Laravel Form Request classes extending `App\Http\Requests\Api\V1\ApiRequest`. The base class provides:

- Standard HTTP 422 validation failure responses using the 4-field API envelope
- Common validation rule constants for consistency across endpoints
- Separation of validation (`rules()`) from authorization (`authorize()`)

## 2. Existing Infrastructure

### 2.1 ApiRequest Base Class

`App\Http\Requests\Api\V1\ApiRequest` is an abstract FormRequest with:

| Member | Type | Description |
|--------|------|-------------|
| `authorize()` | `bool` | Returns `true` by default; override for authorization |
| `rules()` | `array` | **Abstract** — must be implemented by subclasses |
| `failedValidation()` | `void` | Throws `HttpResponseException` with 4-field envelope (HTTP 422) |

### 2.2 Common Validation Rule Constants

Defined on `ApiRequest` for consistent rule strings across all Form Requests:

| Constant | Value | Use case |
|----------|-------|----------|
| `REQUIRED_EMAIL_MAX_255` | `required\|email\|max:255` | Required email fields |
| `REQUIRED_UUID` | `required\|uuid` | Required UUID fields |
| `NULLABLE_UUID` | `nullable\|uuid` | Optional UUID fields |
| `SOMETIMES_UUID` | `sometimes\|uuid` | Conditional UUID fields |
| `REQUIRED_STRING_MAX_255` | `required\|string\|max:255` | Required string, max 255 |
| `NULLABLE_STRING_MAX_255` | `nullable\|string\|max:255` | Optional string, max 255 |
| `SOMETIMES_STRING_MAX_100` | `sometimes\|string\|max:100` | Conditional string, max 100 |
| `REQUIRED_PAGE` | `nullable\|integer\|min:1` | Pagination page |
| `REQUIRED_PER_PAGE` | `nullable\|integer\|min:1\|max:500` | Pagination per_page |
| `REQUIRED_BOOLEAN` | `required\|boolean` | Required boolean |
| `NULLABLE_BOOLEAN` | `nullable\|boolean` | Optional boolean |
| `REQUIRED_ARRAY` | `required\|array` | Required array |
| `REQUIRED_ARRAY_MIN_1` | `required\|array\|min:1` | Required non-empty array |
| `SOMETIMES_ARRAY` | `sometimes\|array` | Conditional array |

### 2.3 ApiResponse

`App\Support\Api\ApiResponse::validationFailure()` returns HTTP 422 with:

```json
{
    "status": "failure",
    "message": "Validation failed.",
    "data": null,
    "errors": {
        "field_name": ["Validation error message."]
    }
}
```

### 2.4 Exception Handling

`bootstrap/app.php` catches `ValidationException` from controller `validate()` calls and `HttpResponseException` from FormRequest `failedValidation()`, both rendering the 4-field envelope.

## 3. Form Request Conventions

### 3.1 Class Naming and Organization

| Element | Convention | Example |
|---------|-----------|---------|
| Namespace | `App\Http\Requests\Api\V1` | `App\Http\Requests\Api\V1` |
| Class name | `{Entity}{Action}Request` | `LoginRequest`, `RegisterDeviceRequest` |
| File location | `app/Http/Requests/Api/V1/{ClassName}.php` | `app/Http/Requests/Api/V1/LoginRequest.php` |
| Base class | Extends `ApiRequest` | `class LoginRequest extends ApiRequest` |

### 3.2 authorize() vs rules()

**Authorization** (`authorize()`): Determines if the authenticated user may perform the action. Returns `true`/`false`. Throws 403 if false.

**Validation** (`rules()`): Determines if the request data is well-formed. Returns rule array. Throws 422 if invalid.

**Important:** An `exists` rule alone does not establish permission. Authorization must be checked separately in `authorize()` or the controller, typically by verifying the authenticated user's relationship to the resource (e.g., user owns the institution, user has the required role).

### 3.3 Field Modifiers

| Modifier | Meaning | When to use |
|----------|---------|-------------|
| `required` | Field must be present and non-empty | Mandatory input fields |
| `nullable` | Field may be `null` | Optional fields that can be explicitly null |
| `sometimes` | Field is validated only if present | Optional fields that may be omitted entirely |
| `required_with` | Required if another field is present | Conditional dependencies (e.g., `device.*` fields) |

### 3.4 Validation Rule Types

| Type | Laravel Rule | Example | Notes |
|------|-------------|---------|-------|
| String | `string` | `required\|string\|max:255` | Use `max:` for length limits |
| Numeric | `integer` | `required\|integer\|min:1` | For page, per_page, counts |
| Boolean | `boolean` | `required\|boolean` | Accepts `true`, `false`, `1`, `0`, `"1"`, `"0"` |
| UUID | `uuid` | `required\|uuid` | For all UUID identifiers |
| Date | `date` | `nullable\|date` | ISO 8601 format |
| Enum | `in:val1,val2` | `in:android,ios,windows` | Use project enums where available |
| Email | `email` | `required\|email\|max:255` | Standard email validation |
| Array | `array` | `required\|array\|min:1` | For collections, tags, tables |
| Nested | `dot notation` | `device.installation_uuid` | For nested request objects |
| Existence | `exists` | `exists:devices,uuid` | DB existence, not authorization |

### 3.5 Nested Request Objects

Nested data uses dot notation in rule keys:

```php
'device.installation_uuid' => 'sometimes|required_with:device|uuid',
'device.device_name' => 'sometimes|required_with:device|string|max:255',
'device.platform' => 'sometimes|required_with:device|string|in:android,ios,windows,macos,linux',
```

Nested errors are keyed with dot notation in the response:

```json
{
    "errors": {
        "device.installation_uuid": ["The device.installation_uuid must be a valid UUID."]
    }
}
```

### 3.6 Database Existence Checks

Use `exists:table,column` for validating that a referenced record exists:

```php
'device_uuid' => 'required|uuid|exists:devices,uuid',
'institution_uuid' => 'required|uuid|exists:institutions,uuid',
```

**Important:** `exists` validates database presence only. It does not check ownership or authorization. Separate authorization logic must verify the authenticated user can access the resource.

### 3.7 Maximum String Lengths and Collection Sizes

| Field | Max | Rule |
|-------|-----|------|
| Email | 255 | `max:255` |
| Device name | 255 | `max:255` |
| App version | 30 | `max:30` |
| Scope key | 100 | `max:100` |
| Tag value | 50 | `max:50` |
| Sync records per batch | 100 | `max:100` on array |
| Sync download per_page | 500 | `max:500` |
| Initial data per_page | 100 | default |

### 3.8 Handling Unexpected Input Fields

Unexpected fields are **silently ignored** when using `$request->validated()` in controllers. Only fields with defined rules are returned. This is the default Laravel behavior and is intentional — it prevents over-posting attacks.

Controllers must use `$request->validated()` (not `$request->all()` or `$request->input()`) to access validated data.

### 3.9 Using Validated Data in Controllers

```php
public function store(LoginRequest $request)
{
    $validated = $request->validated();
    // Use $validated['email'], $validated['password'], etc.
    // Never use $request->all() or $request->input() for input data
}
```

## 4. Response Format

All validation failures return HTTP 422 with the standard 4-field envelope:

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

The `errors` field is an associative array where keys are field names (using dot notation for nested fields) and values are arrays of error messages.

## 5. UUID and Enum Validation

### UUID Validation

All cross-system identifiers use UUID format. Validate with the `uuid` rule:

```php
'device_uuid' => 'required|uuid',
'institution_uuid' => 'nullable|uuid',
```

Project enums that use string-backed UUID-like values should still use `uuid` validation for identifier fields, with `in:` for status/enum fields.

### Enum Validation

Use `in:` for enum fields, referencing project enum values:

```php
'platform' => 'required|string|in:android,ios,windows,macos,linux',
'status' => 'sometimes|string|in:active,inactive,suspended',
'role' => 'sometimes|string|in:admin,lecturer',
```

Where project PHP enums exist (`App\Enums\AccountStatus`, `App\Enums\InstitutionRole`, `App\Enums\MembershipStatus`, `App\Enums\InstitutionStatus`), their values should match the `in:` rule values.

## 6. Error Codes

Validation errors use standard Laravel messages. Business-level errors use `App\Support\Api\ErrorCode` constants with `BusinessRuleException` or `SynchronizationException`. These are separate from validation errors and are thrown in controller logic, not in Form Request rules.

| Error Code | Use |
|------------|-----|
| `INVALID_UUID` | Invalid UUID format |
| `INVALID_REQUEST` | General invalid request |
| `RECORD_NOT_FOUND` | Referenced record does not exist |
| `TENANT_MISMATCH` | User doesn't belong to the institution |
| `INSUFFICIENT_ROLE` | User lacks required role |

## 7. Testing Requirements

### 7.1 Test Coverage

Every Form Request must have tests covering:

1. **Valid data passes** — All required fields present and valid → validation passes
2. **Missing required fields** → HTTP 422 with errors for each missing field
3. **Invalid UUID** → HTTP 422 with error on UUID field
4. **Invalid enum value** → HTTP 422 with error on enum field
5. **Nested field errors** → Correctly structured dot-notation error keys
6. **Nullable fields omitted** → Validation passes when nullable fields are absent
7. **Nullable fields null** → Validation passes when nullable fields are null
8. **Four-field envelope** → Response has exactly `status`, `message`, `data`, `errors`
9. **HTTP 422** → Status code is 422
10. **Unexpected fields ignored** → `$request->validated()` excludes undefined fields

### 7.2 Test File Location

`attendance_management_system_web/tests/Feature/Api/ValidationConventionTest.php`

### 7.3 Test Pattern

Use `Validator::make()` directly for rule-level testing, and reflection to test `ApiRequest::failedValidation()` (it is `protected`).

## 8. Deferred Decisions

The following items are documented here but deferred until endpoint implementation:

1. **Endpoint-specific Form Request classes** — No `LoginRequest`, `RegisterDeviceRequest`, etc. exist yet. These will be created when individual API endpoints are implemented.
2. **Custom validation rule classes** — No custom rules (e.g., `ValidUuid`, `BelongsToInstitution`) are needed yet. Laravel's built-in rules are sufficient.
3. **Tenant isolation middleware** — Institution/ownership scoping will be enforced in controllers or middleware during endpoint implementation.
4. **Rate limiting for sync endpoints** — Will be added when sync endpoints are implemented.

## 9. Files Modified/Created

| File | Action | Description |
|------|--------|-------------|
| `app/Http/Requests/Api/V1/ApiRequest.php` | Modified | Added common validation rule constants |
| `tests/Feature/Api/ValidationConventionTest.php` | Created | 17 tests covering all validation conventions |
| `uniattend-documentation/api/api-request-validation-conventions.md` | Created | This document |

## 10. Verification Results

| Test | Result |
|------|--------|
| `php artisan test` | 75 passed, 0 failed |
| Assertions | 156 |
| `php -l` on all modified files | No syntax errors |
