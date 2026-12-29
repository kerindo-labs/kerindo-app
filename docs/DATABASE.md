# KERINDO — Database Planning (SEND)

**Chosen stack:** Supabase PostgreSQL + Drizzle ORM.  
**Status:** Domain planning draft; this is not a finalized schema. Confirm product rules and relationships before freezing migrations.

## 1. Database direction
- Supabase PostgreSQL is the relational database and source of truth.
- Drizzle is the selected TypeScript ORM, schema definition, typed query, and migration tool.
- Do not use Prisma; do not maintain two competing schema/migration systems.
- Use UUIDs (or another team-agreed stable identifier) for externally referenced records.
- Store timestamps consistently in UTC.
- Use foreign keys, database constraints, indexes, and transactions for important invariants.
- Keep media files in Supabase Storage; persist metadata and object references in PostgreSQL.
- Decide how Express database connections interact with RLS before implementing protected data access. Express must still enforce application authorization.

## 2. Candidate domain entities
| Domain | Candidate entities | Notes |
|---|---|---|
| Identity | Auth user reference, Profile, UserRole, VerificationRequest | Supabase Auth owns credentials; application profile/roles live in Postgres |
| Social | Post, PostMedia, Reaction, Comment, Follow | Confirm interaction types and visibility rules |
| Travel | Trip, Event, Itinerary, JoinRequest/Participation | Decide whether Trip and Event share a common model |
| Stays | AccommodationListing, ListingMedia, Enquiry | MVP is enquiry-led; instant booking/payment is deferred |
| Community | Block, Report, ModerationAction | Define moderation and privacy behavior |
| Messaging | Conversation, ConversationMember, Message | Confirm MVP scope and access rules |
| Notifications | Notification, NotificationPreference | Define channels and retention |
| Location | SavedPlace, location references | Store only the location data needed for agreed features |

Supabase Auth user IDs should be referenced by application records through a stable user identifier. Do not duplicate password hashes or authentication credentials in application tables.

## 3. Relationship sketch
```text
Auth User ──1:1── Profile
Auth User ──1:N── Post ──1:N── Comment
Post ──1:N── PostMedia
Auth User ──1:N── Reaction
Auth User ──1:N── Trip/Event (organizer)
Trip/Event ──1:N── JoinRequest ──N:1── Auth User (requester)
Auth User ──1:N── AccommodationListing
AccommodationListing ──1:N── ListingMedia
Auth User ──1:N── Report (reporter and/or reported subject)
Auth User ──N:N── Auth User (Follow / Block relationships)
```
This is a discussion aid; exact cardinalities, deletion rules, and ownership constraints need review.

## 4. Modeling guidance
- Define Drizzle tables, relations, indexes, and enums in the backend codebase.
- Generate and review version-controlled Drizzle migrations for every schema change.
- Use explicit status enums for lifecycle workflows such as trip publication, join requests, verification, and enquiries.
- Record creator and last-updated information for important records.
- Define soft-delete versus hard-delete behavior per domain and privacy requirement.
- Add unique constraints for normalized email/username fields as appropriate; authentication email remains managed by Supabase Auth.
- Prevent duplicate join requests with a database-level uniqueness rule.
- Index common discovery fields such as status, created time, location/geospatial representation, and foreign keys.
- Use transactions for multi-record operations such as accepting a request while updating capacity.
- Store coordinates using an agreed representation and validate coordinate ranges.
- Never store raw passwords, service-role keys, or long-lived secrets in application tables.
- Define RLS policies for resources exposed through Supabase client access. Document server-side access paths and their authorization assumptions.

## 5. Questions to resolve before schema freeze
1. Are trips and events one entity with a type, or separate entities?
2. Can one user create posts as a group/organization?
3. What are profile visibility and post visibility options?
4. Which reactions and comment behaviors are in the MVP?
5. What are the join-request statuses and capacity rules?
6. Is accommodation enquiry-only, or does it require booking/availability records?
7. Which follows, blocks, and reports are required at initial launch?
8. What retention and deletion rules apply to accounts and user content?
9. Which records need RLS policies for direct Supabase access, and which are API-only?
10. What is the approved migration and deployment process for Drizzle?

## 6. Expected deliverables from database design
- Reviewed ERD with cardinalities.
- Drizzle schema with relations, enums, constraints, and indexes.
- Initial Drizzle migration and seed strategy.
- Migration instructions for local, staging, and production environments.
- Index rationale for core queries.
- RLS/access-control notes, including any privileged server-side paths.
- Notes covering deletion, privacy, and data-retention decisions.
