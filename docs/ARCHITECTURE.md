# KERINDO — SEND Architecture

**Stack:** SEND = Supabase + Express + Next.js + Drizzle  
**Status:** Chosen project direction; implementation details remain subject to the decisions listed below.

## 1. System shape
- **Mobile:** Flutter.
- **Web:** Next.js, including the public website and admin dashboard.
- **Backend API:** Node.js + Express, serving both Flutter and Next.js.
- **Supabase:** Managed PostgreSQL, Supabase Auth, Storage, and Realtime where appropriate.
- **Drizzle:** TypeScript schema, typed queries, and database migrations for the Express backend.

```text
Flutter App ───────────────┐
                           ├── HTTPS / JSON ── Express API ── Drizzle ── Supabase PostgreSQL
Next.js Web / Admin ───────┘                       │
                                                   ├── Supabase Auth (identity/token verification)
                                                   ├── Supabase Storage (media)
                                                   └── Supabase Realtime (approved realtime use cases)
```

## 2. Architectural ownership

### Supabase
- Host PostgreSQL and provide authentication, Storage, and Realtime services.
- Keep local, staging, and production projects/configuration separated.

### Express
- Own the versioned `/api/v1` application API.
- Enforce application authorization, role checks, ownership rules, validation, and business workflows.
- Coordinate database operations through Drizzle.
- Integrate with Supabase services where needed.
- Publish and maintain OpenAPI documentation.
- Keep privileged credentials server-side only.

### Drizzle
- Define the application's TypeScript database schema and relations.
- Provide typed database access for Express.
- Own the migration workflow; migrations must be reviewed and applied consistently.
- Do not introduce Prisma alongside Drizzle.

### Next.js and Flutter
- Consume the same documented backend contracts for application operations.
- Keep business rules and privileged operations out of clients.
- Handle presentation, navigation, client-side form feedback, and loading/error states.
- Do not connect to the database directly.

## 3. Authentication and authorization
- Supabase Auth is the chosen identity provider; do not build a competing password or session system in Express.
- Clients obtain Supabase access tokens through the approved Supabase Auth flow.
- Express validates incoming access tokens and derives the authenticated identity from verified claims. Never trust a client-supplied user ID as proof of identity.
- Express remains responsible for application-level permissions, role checks, resource ownership, moderation rules, and sensitive workflows.
- Define token refresh, logout, revocation behavior, and admin access rules before completing auth implementation.
- Decide and document how database access interacts with Supabase Row Level Security (RLS). Do not assume RLS protects queries made with a privileged server credential. Use explicit authorization in Express regardless, and keep privileged keys out of clients.

## 4. Data and migrations
- Supabase PostgreSQL is the source of truth for application records.
- Drizzle is the only selected ORM/schema and migration tool.
- Use foreign keys, unique constraints, indexes, transactions, and appropriate database types to protect important invariants.
- Keep schema changes in version-controlled Drizzle migrations. Do not make undocumented production schema edits.
- Store media bytes in Supabase Storage; store ownership, metadata, and object references in PostgreSQL.
- Confirm connection pooling and deployment connection settings for the selected Supabase environment before production.

See [DATABASE.md](./DATABASE.md).

## 5. Backend modules
Organize Express as a modular monolith by domain:
- Auth integration and sessions
- Users and profiles
- Posts, media, and feed
- Trips and events
- Participation and join requests
- Accommodation listings and enquiries
- Notifications
- Reports, blocks, and moderation
- Search and location
- Admin operations

Each module should separate routes/controllers, validation, services, and data access. Keep shared configuration, logging, errors, authentication middleware, and database setup in common infrastructure.

## 6. API conventions
- Prefix endpoints with `/api/v1`.
- Use resource-oriented paths and standard HTTP methods.
- Return consistent JSON success and error shapes.
- Validate body, query, and path input at the API boundary.
- Apply pagination to large collections.
- Enforce authorization in Express and domain operations.
- Publish OpenAPI documentation and keep it aligned with implementation.

See [API_GUIDELINES.md](./API_GUIDELINES.md).

## 7. Storage and realtime
- Use Supabase Storage for user-uploaded images and other approved media.
- Define bucket access policies, upload limits, allowed content types, ownership checks, and deletion/retention behavior.
- Prefer short-lived signed upload/download access where suitable.
- Use Supabase Realtime only for confirmed use cases such as approved live updates or messaging. Define channel access and authorization before enabling subscriptions.
- Do not add a second realtime infrastructure by default; revisit only if a concrete requirement cannot be met.

## 8. Environments and delivery
- Maintain separate local, staging, and production configuration.
- Keep Supabase project URLs, keys, database URLs, and Express secrets in environment/deployment secret management.
- Commit only safe example environment files.
- Run formatting, lint, type-check, tests, and build checks in CI.
- Apply Drizzle migrations through a documented, controlled workflow.
- Production deployments must be traceable to reviewed commits.

## 9. Security and operations checklist
- Verify Supabase Auth tokens on protected API routes.
- Apply role, ownership, and moderation checks for protected operations.
- Enable and review RLS policies for exposed Supabase resources; document any server-side privileged access.
- Never expose service-role keys, database credentials, or other secrets in Next.js client bundles or Flutter builds.
- Rate-limit authentication and abuse-prone endpoints.
- Validate uploads and restrict Storage access.
- Use secure transport, correct CORS rules, structured logs, and centralized error handling.
- Add health/readiness endpoints, monitoring, backups, and audit records for sensitive admin/moderation actions.

## 10. Decisions still to confirm
- Supabase Auth provider and email/phone verification configuration.
- Exact Express token-verification approach and refresh/logout contract.
- Drizzle database driver and Supabase connection/pooling approach.
- RLS policy model and whether Express uses user-scoped or privileged database access for each operation.
- Storage bucket structure, upload limits, and media processing.
- Which MVP features require Supabase Realtime.
- Hosting provider for Express and Next.js, and CI/CD workflow.
- Maps/geocoding provider.
