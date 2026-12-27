# KERINDO — Database Planning

**Status:** Conceptual starting point, not a finalized schema. Confirm relationships and MVP scope before implementing migrations.

## 1. Database direction

- PostgreSQL as the relational database.
- Prisma as the proposed ORM and migration workflow.
- Use UUIDs (or another team-agreed stable identifier) for externally referenced records.
- Store timestamps consistently in UTC.
- Use database constraints and indexes to enforce important invariants.
- Keep media files in object storage; persist metadata and object keys in the database.

## 2. Candidate domain entities

| Domain | Candidate entities | Notes |
|---|---|---|
| Identity | User, Profile, Session/RefreshToken | Separate authentication credentials from public profile data |
| Social | Post, PostMedia, Reaction, Comment | Confirm interaction types and visibility rules |
| Travel | Trip, Event, JoinRequest/Participation | Decide whether Trip and Event share a common model |
| Stays | AccommodationListing, ListingMedia | Booking/reservation model is open |
| Community | Follow, Block, Report | Define moderation and privacy behavior |
| Messaging | Conversation, Message | Defer unless messaging is confirmed in MVP |
| Notifications | Notification, NotificationPreference | Define channels and retention |

## 3. Relationship sketch

```text
User ──1:1── Profile
User ──1:N── Post ──1:N── Comment
Post ──1:N── PostMedia
User ──1:N── Reaction
User ──1:N── Trip/Event (organizer)
Trip/Event ──1:N── JoinRequest ──N:1── User (requester)
User ──1:N── AccommodationListing
AccommodationListing ──1:N── ListingMedia
User ──1:N── Report (reporter and/or reported subject)
User ──N:N── User (Follow / Block relationships)
```

This is a discussion aid; exact cardinalities, deletion rules, and ownership constraints need review.

## 4. Modeling guidance

- Use explicit status enums for lifecycle workflows such as trip publication and join requests.
- Record who created and last updated important records.
- Define soft-delete versus hard-delete behavior per domain and privacy requirement.
- Add unique constraints for normalized email/username fields as appropriate.
- Prevent duplicate join requests with a database-level uniqueness rule.
- Index common discovery fields such as status, created time, location/geospatial representation, and foreign keys.
- Use transactions for multi-record operations such as accepting a request while updating capacity.
- Store coordinates with an agreed representation and validate coordinate ranges.
- Never store raw passwords or long-lived secrets.

## 5. Questions to resolve before schema freeze

1. Are trips and events one entity with a type, or separate entities?
2. Can one user create posts as a group/organization?
3. What are the profile visibility and post visibility options?
4. Which reactions and comment behaviors are in the MVP?
5. What are the join-request statuses and capacity rules?
6. Is accommodation inquiry-only, or does it require booking/availability records?
7. Are follows, blocks, and reports required at initial launch?
8. What retention and deletion rules apply to accounts and user content?

## 6. Expected deliverables from database design

- Reviewed ERD with cardinalities.
- Prisma schema with enums and constraints.
- Initial migration and seed strategy.
- Index rationale for core queries.
- Notes covering deletion, privacy, and data-retention decisions.
