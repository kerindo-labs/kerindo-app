# KERINDO — API Guidelines

**Status:** Initial conventions for team review.

## 1. Base conventions

- Base path: `/api/v1`.
- Use HTTPS outside local development.
- Use JSON for request and response bodies unless an endpoint explicitly handles file upload.
- Use plural resource names, lowercase kebab-case paths, and standard HTTP methods.
- Keep business rules and authorization in the backend.
- Document endpoints in OpenAPI/Swagger.

## 2. HTTP methods

| Method | Intended use |
|---|---|
| GET | Read a resource or collection |
| POST | Create a resource or trigger a clearly modeled action |
| PATCH | Partially update a resource |
| PUT | Replace a resource when replacement semantics are intended |
| DELETE | Delete/archive according to the resource's documented lifecycle |

## 3. Response shape

Agree one response envelope and apply it consistently. Suggested success shape:

```json
{
  "data": {},
  "meta": {}
}
```

Suggested error shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "details": []
  }
}
```

Do not expose stack traces, database errors, secrets, or internal implementation details to clients.

## 4. Status codes

Use standard HTTP status codes, including:
- `200` successful read/update.
- `201` resource created.
- `204` successful operation with no response body.
- `400` malformed or invalid request.
- `401` missing/invalid authentication.
- `403` authenticated but not permitted.
- `404` resource not found or intentionally undisclosed.
- `409` conflicting state or duplicate operation.
- `422` semantically invalid input, if the team adopts it.
- `429` rate limit exceeded.
- `500` unexpected server failure.

## 5. Validation and authorization

- Validate all untrusted input at the API boundary.
- Normalize fields such as email before lookup/storage.
- Check authentication and resource ownership/role for protected operations.
- Do not rely on client-supplied user IDs to establish ownership.
- Return field-level validation details without leaking sensitive data.
- Apply rate limits to login, registration, recovery, uploads, and abuse-prone actions.

## 6. Pagination and filtering

Use a consistent pagination contract for feed and collection endpoints. The team should choose cursor-based or offset-based pagination and document:
- Parameter names and defaults.
- Maximum page size.
- Stable ordering.
- Next-page behavior.
- Supported filters and sort fields.

## 7. File uploads

Prefer a controlled upload flow using signed object-storage URLs where suitable:
1. Client requests an upload authorization.
2. API validates ownership, size, and allowed content type.
3. Client uploads to object storage.
4. Client confirms completion if required.
5. API persists media metadata and associates it with the domain resource.

Never trust file extensions alone. Enforce size/type limits and define cleanup for abandoned uploads.

## 8. API documentation and tests

- Every endpoint should have an OpenAPI operation, request/response schema, auth requirement, and error cases.
- Add integration tests for authentication, authorization, validation, and critical state transitions.
- Keep examples free of real personal data and secrets.
- Treat breaking changes as versioning/release decisions, not silent contract changes.
