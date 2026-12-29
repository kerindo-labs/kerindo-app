# KERINDO — Product Requirements Document

> A home for incessant wanderings.

**Status:** Initial working draft  
**Product owner:** Founder / Project Lead  
**Scope:** MVP planning; decisions marked *Open* require team agreement.

## 1. Product overview

Kerindo is a social-first travel platform rooted in Africa, beginning in Nigeria. It helps travelers and explorers discover places and experiences, connect with people, organize trips and events, find accommodation, participate in communities, and share what they experience.

The product journey is:

**Discover → Connect → Organize → Participate → Experience → Share**

## 2. Problem and opportunity

Travel discovery and coordination are fragmented across social feeds, messaging groups, event pages, and accommodation services. People can struggle to find trustworthy travel companions, discover relevant local experiences, coordinate plans, and keep trip-related conversations and information together.

Kerindo aims to bring these activities into one connected experience, with local relevance and community at its core.

## 3. Product goals

- Make it easy to discover travel content, destinations, trips, and events.
- Help people connect with other travelers and relevant communities.
- Support trip and event creation, discovery, and participation requests.
- Give hosts a way to publish accommodation listings.
- Encourage sharing and community participation after an experience.
- Establish a reliable, secure foundation that can scale beyond the initial Nigerian market.

## 4. Initial audiences

- **Travelers and explorers:** people seeking destinations, experiences, companions, and inspiration.
- **Trip organizers:** people planning group trips or activities and coordinating participants.
- **Event/community organizers:** people creating travel-adjacent events and gatherings.
- **Accommodation hosts:** people publishing places to stay.
- **Local explorers and creators:** people sharing useful local knowledge and experiences.

## 5. MVP scope

The MVP should validate the core discovery-to-participation loop. The exact release boundary is subject to product-owner approval.

### P0 — Foundation and core loop

- Account registration, login, logout, and basic account recovery.
- User profiles with basic travel interests and profile information.
- Social posts/feed with image support and basic engagement.
- Create, browse, view, and manage trips or events.
- Request to join a trip/event; organizers can review and respond.
- Basic accommodation listings with browse and detail views.
- Essential reporting/blocking and moderation entry points.
- Basic notifications for important account and participation events.

### P1 — Improve the experience

- Search, filters, and location-aware discovery.
- Maps and location presentation.
- Comments, richer post interactions, and improved notifications.
- Host/organizer management tools.
- Direct messaging, subject to privacy and abuse-prevention design.

### Later / not required to validate the first MVP

- Payments, ticketing, and host/organizer payouts.
- Identity verification and advanced trust/reputation features.
- Reviews and ratings.
- Offline maps and advanced itinerary tools.
- Creator monetization and advanced analytics.

## 6. Core user journeys

### 6.1 Join Kerindo
1. A visitor opens the web or mobile app.
2. They register or log in.
3. They complete a basic profile.
4. They reach the discovery experience.

### 6.2 Discover and connect
1. A user browses posts, trips, events, or accommodation.
2. They open an item to see its details and organizer/host.
3. They follow up through the supported interaction or participation action.

### 6.3 Organize a trip or event
1. An authenticated user creates a trip/event.
2. They provide title, description, dates, location, capacity, and relevant requirements.
3. The item becomes discoverable according to its visibility settings.
4. The organizer reviews join requests and accepts or declines them.

### 6.4 Publish accommodation
1. A host creates a listing with description, location, photos, and key details.
2. The listing is made available for discovery.
3. Interested users can view the listing and use the contact/booking path defined for the MVP.

*Open:* Whether accommodation booking, availability calendars, or payments are part of the first release.

### 6.5 Share an experience
1. A user creates a post and optionally attaches media and a location.
2. Other users discover and engage with the post.
3. Users can report content or block accounts where necessary.

## 7. Functional requirements

| Area | Initial requirement |
|---|---|
| Authentication | Secure registration, login, logout, and session handling |
| Profiles | View and edit basic profile details |
| Feed/posts | Create, view, and browse posts; attach supported media |
| Engagement | Basic reactions and/or comments (final MVP subset to confirm) |
| Trips/events | Create, edit, publish, browse, and view details |
| Participation | Submit, review, and respond to join requests |
| Accommodation | Create and browse host listings; view listing details |
| Notifications | Deliver key account and participation updates |
| Safety | Report content/users and block users |
| Discovery | Search/filter and location-aware results as scope permits |

## 8. Non-functional requirements

- **Security:** validate input, protect credentials and sessions, enforce authorization on the server, and avoid exposing private data.
- **Privacy:** collect only necessary user data and make visibility choices clear.
- **Reliability:** handle errors consistently and protect critical writes from partial failure.
- **Performance:** paginate feeds and search results; optimize media delivery.
- **Accessibility:** provide readable contrast, meaningful labels, and usable layouts.
- **Maintainability:** document APIs, keep modules cohesive, and include automated tests for critical flows.
- **Observability:** capture actionable server errors and operational health without logging secrets.

## 9. Platforms and chosen technology (SEND)

The project stack is **SEND: Supabase + Express + Next.js + Drizzle**.

- **Mobile:** Flutter; consumes the shared Express API.
- **Web:** Next.js for the public website and admin dashboard.
- **Backend:** Node.js with Express; owns the versioned application API, business logic, validation, and authorization.
- **Database:** Supabase-hosted PostgreSQL.
- **ORM and migrations:** Drizzle; the selected schema, typed-query, and migration tool. Do not introduce Prisma alongside Drizzle.
- **Authentication:** Supabase Auth for identity; Express verifies access tokens and enforces application permissions.
- **Media:** Supabase Storage, with access policies and upload rules defined before production.
- **Realtime:** Supabase Realtime only for approved MVP use cases; it does not replace API authorization.
- **API documentation:** OpenAPI/Swagger.
- **Maps:** Google Maps or Mapbox (*Open*).
- **Hosting:** Next.js hosting and Express backend hosting provider (*Open*).

Express is the application boundary for protected business operations. Next.js and Flutter must not connect directly to the application database or contain privileged Supabase credentials. See [ARCHITECTURE.md](./ARCHITECTURE.md), [DATABASE.md](./DATABASE.md), and [API_GUIDELINES.md](./API_GUIDELINES.md) for implementation conventions and decisions still to confirm.

## 10. Success measures

Agree baseline targets before launch. Candidate measures:
- Registration completion rate.
- Percentage of new users completing a profile.
- Discovery-to-detail-view and detail-view-to-join-request conversion.
- Number of trips/events created and participation requests received.
- Join-request response time.
- Weekly active users and repeat participation.
- Report volume and moderation response time.

## 11. Milestones

1. **Project foundation:** repository conventions, architecture, data model, API standards, and development environments.
2. **Core platform:** authentication, profiles, API integration, and base web/mobile navigation.
3. **Community and discovery:** posts/feed and browsing experiences.
4. **Organization:** trips/events and join-request workflow.
5. **Listings and safety:** accommodation listings, reporting/blocking, and notifications.
6. **Hardening and pilot:** tests, accessibility, performance, security review, and a limited user pilot.

## 12. Open product decisions

- Exact MVP boundary and launch success targets.
- Minimum age and account eligibility policy.
- Public/private profile and content visibility rules.
- Whether comments, likes, follows, and direct messaging are all in MVP.
- Trip/event cancellation, capacity, and participant-removal rules.
- Accommodation inquiry versus booking workflow.
- Map provider and geocoding approach.
- Notification channels and user preferences.
- Moderation operations, escalation, and appeals.
- Hosting, environments, backups, and monitoring choices.
