# KERINDO — API Guidelines (SEND)

**Chosen stack:** Supabase + Express + Next.js + Drizzle.  
**Status:** Initial conventions for team review.

## 1. Base conventions
- Express is the application API for both Flutter and Next.js.
- Base path: `/api/v1`.
- Use HTTPS outside local development.
- Use JSON for request and response bodies unless an endpoint explicitly handles file upload.
- Use plural resource names, lowercase kebab-case paths, and standard HTTP methods.
- Keep business rules and application authorization in Express.
- Use Supabase Auth for identity; Express verifies Supabase access tokens on protected routes.
- Use Drizzle for database access and migrations against Supabase PostgreSQL.
- Document endpoints in OpenAPI/Swagger.

## 2. Authentication
- Clients authenticate using the agreed Supabase Auth client flow.
- Protected API requests send the Supabase access token as a bearer token.
- Express verifies the token before trusting its identity claims.
- Express derives the current user from the verified token; never trust a client-supplied user ID for ownership.
- Document token refresh, logout, expiry, and invalid-token behavior for both web and Flutter.
- Never expose Supabase service-role keys or database credentials to clients.
- Supabase Auth establishes identity; Express still enforces KERINDO roles, ownership, and permissions.

## 3. HTTP methods
| Method | Intended use |
|---|---|
| GET | Read a resource or collection |
| POST | Create a resource or trigger a clearly modeled action |
| PATCH | Partially update a resource |
| PUT | Replace a resource when replacement semantics are intended |
| DELETE | Delete/archive according to the resource's documented lifecycle |

## 4. Response shape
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

## 5. Status codes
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

## 6. Validation and authorization
- Validate all untrusted input at the API boundary.
- Normalize fields such as email before lookup/storage.
- Check authentication and resource ownership/role for protected operations.
- Do not rely on client-supplied user IDs to establish ownership.
- Return field-level validation details without leaking sensitive data.
- Apply rate limits to login, registration, recovery, uploads, and abuse-prone actions.
- Define and test how Express database access interacts with Supabase RLS. A privileged database credential may bypass RLS; explicit Express authorization remains mandatory.

## 7. Pagination and filtering
Use a consistent pagination contract for feed and collection endpoints. The team should choose cursor-based or offset-based pagination and document:
- Parameter names and defaults.
- Maximum page size.
- Stable ordering.
- Next-page behavior.
- Supported filters and sort fields.

## 8. File uploads
Use Supabase Storage for media. Choose and document a controlled upload flow:
1. Client requests upload authorization or a signed upload path.
2. API or Storage policy validates identity, ownership, size, and allowed content type.
3. Client uploads to Supabase Storage using the approved access mechanism.
4. Client confirms completion if required.
5. Express persists/validates media metadata and associates it with the domain resource.

Never trust file extensions alone. Enforce size/type limits and define cleanup for abandoned uploads. Storage policies and bucket permissions must be reviewed before production.

## 9. Realtime
Use Supabase Realtime only for confirmed MVP use cases. Document which tables/channels are exposed, who can subscribe and under what authorization rules, how membership changes and blocks affect access, and which operations remain API-only. Realtime subscriptions do not replace server-side validation or authorization.

## 10. API documentation and tests
- Every endpoint should have an OpenAPI operation, request/response schema, auth requirement, and error cases.
- Add integration tests for authentication, authorization, validation, and critical state transitions.
- Keep examples free of real personal data and secrets.
- Treat breaking changes as versioning/release decisions, not silent contract changes.
- Keep API contracts usable by both Next.js and Flutter.
