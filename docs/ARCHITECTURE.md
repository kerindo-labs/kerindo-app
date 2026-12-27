# KERINDO — Proposed Architecture

**Status:** Initial proposal; review and revise as implementation decisions are made.

## 1. System shape

Kerindo is planned as three primary applications:

- **Web client:** Next.js.
- **Mobile client:** Flutter.
- **API/backend:** Node.js + Express, backed by PostgreSQL and Prisma.

Supporting services may include S3-compatible object storage for media, Socket.IO for realtime features, and Google Maps or Mapbox for maps/geocoding.

```text
Next.js Web ─────┐
                 ├── HTTPS / JSON API ── Express API ── Prisma ── PostgreSQL
Flutter App ─────┘                           │
                                             ├── Object storage (media)
                                             ├── Socket.IO (realtime, when needed)
                                             └── Maps/geocoding provider
```

## 2. Architectural principles

- Keep business rules and authorization in the backend; clients are not trusted.
- Use a documented, versionable API contract shared by web and mobile.
- Organize backend code by domain/module rather than a single large controller.
- Keep media bytes in object storage and metadata/references in PostgreSQL.
- Introduce realtime functionality only for use cases that need it.
- Make security, privacy, moderation, and observability cross-cutting concerns.
- Avoid premature microservices; begin with a modular monolith unless scale or team needs justify separation.

## 3. Suggested backend modules

- Auth and sessions
- Users and profiles
- Posts and feed
- Trips and events
- Participation/join requests
- Accommodation listings
- Media
- Notifications
- Reports and blocks
- Search and location

Each module should own its routes/controllers, validation, application/service logic, and data access boundaries. Shared infrastructure should cover configuration, logging, errors, authentication middleware, and database access.

## 4. API conventions

- Prefix HTTP endpoints with `/api/v1`.
- Use resource-oriented paths and standard HTTP methods.
- Return consistent JSON response and error shapes.
- Validate request bodies, query parameters, and path parameters.
- Apply pagination to potentially large collections.
- Enforce authorization at the API boundary and again in domain operations where needed.
- Publish OpenAPI documentation and keep it aligned with implementation.

See [API_GUIDELINES.md](./API_GUIDELINES.md).

## 5. Data and media

PostgreSQL is the source of truth for application records. Prisma is the proposed ORM and migration tool. Use foreign keys and database constraints for important invariants. Store uploaded files in S3-compatible storage; store metadata, ownership, and object keys in PostgreSQL. Use signed upload/download URLs where appropriate.

See [DATABASE.md](./DATABASE.md).

## 6. Client responsibilities

**Next.js**
- Render responsive web experiences.
- Handle client-side navigation and forms.
- Call the API through a shared typed API layer where practical.
- Keep secrets and privileged operations on the server.

**Flutter**
- Provide mobile navigation, screens, form validation for usability, and API integration.
- Treat backend validation and authorization as authoritative.
- Handle loading, empty, offline, and error states consistently.

Both clients should follow the same product rules and API contract.

## 7. Environments and delivery

Recommended environments:
- Local development with documented environment variables.
- Shared development/staging environment for integration.
- Production environment with separate credentials and data.

Use automated checks for formatting, linting, tests, and build validation. Production deployments should be traceable to reviewed commits. Secrets must be stored in deployment secret managers, never committed.

## 8. Security and operations checklist

- Password hashing using a suitable password-hashing algorithm.
- Secure session/token lifecycle and revocation strategy.
- Rate limits for authentication and abuse-prone endpoints.
- Input validation and output minimization.
- Role/ownership checks for every protected operation.
- Upload type/size limits and safe media handling.
- CORS and transport security configuration.
- Centralized error handling and structured logs.
- Health/readiness endpoints, monitoring, and database backups.
- Audit trail for sensitive moderation/admin actions.

## 9. Decisions to confirm

- Authentication/session strategy.
- API response envelope and pagination standard.
- Hosting provider for the Express API and PostgreSQL.
- Maps provider.
- Realtime scope and Socket.IO deployment strategy.
- Media upload limits, transformations, and retention.
- CI/CD provider and deployment workflow.
