# KERINDO — Product Requirements Document

> A home for incessant wanderings.

**Status:** Founder-brief-aligned working PRD  
**Product owner:** Founder / Project Lead  
**Primary product source:** KERINDO Product Brief, December 2026  
**MVP commitment:** All six founder-starred pillars are required for MVP 1.0. The previously proposed 60-day schedule is flexible and may be extended.

## 1. Product overview

Kerindo (keh-REEN-doh), from the Yoruba word *ìrìnkèrindò* (“incessant wanderings or travels”), is a social-first travel platform rooted in Africa, starting in Nigeria and welcoming the diaspora. It brings travel stories, people, plans, trusted connections, and places into one community.

Kerindo is not a generic booking engine. Its product journey is:

**Discover → Connect → Organize → Participate → Experience → Share**

## 2. Problem and opportunity

Travel experiences are fragmented across social feeds, group chats, booking services, and event flyers. Travelers need trusted company and inspiration; organizers need a better way to promote trips and manage attendees; hosts need visibility with travelers they can trust.

Kerindo brings these needs together in a social, trusted, map-aware travel community rooted in African places and people.

## 3. Audiences

- **Travelers and explorers:** build a social profile, share photos and trip stories, follow people, join trips/events, discover stays, and keep travel memories.
- **Trip, event and vacation organizers:** create and promote trips/events, gather and manage attendees, and share updates.
- **Hosts:** apartment owners, rental companies and resorts that list stays, appear on maps, welcome trusted guests, and build a reputation.

## 4. Committed MVP 1.0 scope — six founder pillars

All six starred pillars in the founder's Product Brief are non-negotiable for MVP 1.0. The team may phase delivery and simplify implementation, but must not silently remove a pillar to preserve the old 60-day estimate.

### 4.1 Social feed and profiles

- Traveler profiles with agreed identity, bio, interests and privacy fields.
- Photo and trip-story posts.
- Follow/unfollow.
- Feed of followed accounts, with nearby trips surfaced where location permission and product rules allow.
- Like, comment and share.
- Media upload, pagination, visibility controls, reporting and blocking.

### 4.2 Organizer trips and events

- Create, edit, publish and manage trip/event pages.
- Dates, itinerary, price information, location, organizer profile and attendee information.
- Discovery and shareable detail pages.
- RSVP or join-request workflow with clear statuses.
- Organizer attendee list and basic attendee management.
- Updates/announcements where confirmed in detailed requirements.

### 4.3 Host listings

- Host profiles and stay listings.
- Photos, location, amenities, house rules and listing details.
- Browse, map discovery and shareable detail pages.
- Enquiry or booking-request flow to the host; the exact MVP workflow remains an open product decision.
- Host enquiry management and listing status.
- Verification status and publishing eligibility rules.

### 4.4 Trusted-traveler verification

- Identity-verification flow for travelers, organizers and hosts.
- Visible verified badge only after approval.
- Verification status shown on relevant profiles, trips and listings.
- Authorized review process, including manual/exception handling.
- Consent, data minimization, secure document handling, retention, deletion and appeal rules.
- Organizer/host publishing gates according to the approved verification policy.
- Provider, accepted ID types and review operations must be selected before collecting identity documents.

### 4.5 Tight security and trust & safety

- Secure sign-up/login, session management and optional two-factor decision.
- Privacy controls for profiles, posts, trips and location.
- Report and block across profiles, posts, listings and any chat surfaces that exist.
- Moderation queue, response process, escalation and account/content restrictions.
- Server-side authentication, authorization, validation, rate limiting and secure error handling.
- Encryption in transit and at rest, secret management and safe logging.
- Data handling aligned with applicable Nigerian data-protection rules and the requirements of other launch markets.
- Never expose exact live location without explicit user consent.
- Security review of Supabase RLS, Storage policies, privileged backend access and admin operations.

### 4.6 Maps

- Trips, events and accommodation stays displayed on maps.
- Location-aware discovery with user permission.
- Saved places.
- Personal map of places a user has visited.
- User-controlled location permissions and privacy defaults.
- Provider/geocoding choice, launch-region coverage and cost must be evaluated before implementation.
- No exact live-location exposure without explicit consent.

## 5. Proposed features outside the committed six pillars

These are not currently non-negotiable MVP requirements and should not displace delivery of the six pillars:

- **Group trip chat:** proposed for a later phase; if introduced, access should be limited to confirmed attendees and protected by reporting/blocking and moderation controls.
- **Reviews and ratings:** proposed for a later phase, including post-trip or post-stay reviews.
- Short video, creator tools, curated/advanced discovery.
- Ticketing, in-app payments, waitlists, organizer analytics and payouts.
- Calendar availability and instant accommodation booking.
- Tiered trust levels and advanced verified-host programs.
- Route planning and offline maps.
- Voice notes, polls and shared expenses.
- Advanced review highlights and reputation features.

Payments and booking details remain subject to a separate product decision; do not assume payment processing is part of MVP 1.0.

## 6. Platforms and chosen technology

The chosen stack is **SEND: Supabase + Express + Next.js + Drizzle**.

- **Mobile:** Flutter for iOS and Android.
- **Web:** Next.js for the web presence. Minimum scope includes public pages and shareable trip, event and listing pages; whether a fuller web app/admin dashboard launches in MVP remains a product decision.
- **Backend:** Node.js + Express owns the versioned application API, business logic, validation and application authorization.
- **Database:** Supabase-hosted PostgreSQL.
- **ORM/schema/migrations:** Drizzle. Do not introduce Prisma alongside Drizzle.
- **Identity:** Supabase Auth; Express verifies access tokens and enforces application permissions.
- **Media:** Supabase Storage with reviewed access policies and upload controls.
- **Realtime:** Supabase Realtime only for approved requirements; it does not replace authorization.
- **API documentation:** OpenAPI/Swagger.
- **Maps:** Google Maps or Mapbox; selection open.
- **Verification:** third-party provider versus controlled manual review; selection open.
- **Hosting:** Next.js and Express hosting providers; selection open.

Express is the application boundary for protected business operations. Flutter and Next.js consume shared API contracts and must not connect directly to the application database or contain privileged Supabase credentials. See [ARCHITECTURE.md](./ARCHITECTURE.md), [DATABASE.md](./DATABASE.md) and [API_GUIDELINES.md](./API_GUIDELINES.md).

## 7. Core user journeys

### 7.1 Join and build trust
1. A visitor registers or signs in.
2. They complete a traveler, organizer or host profile.
3. They review privacy controls and begin verification where required.
4. Verification status is shown accurately; badges appear only after approval.

### 7.2 Share and connect
1. A traveler creates a profile and posts a photo or trip story.
2. Other users discover the post, follow the author, and like, comment or share.
3. Users can report content or block accounts.

### 7.3 Organize a trip or event
1. An eligible organizer creates a trip/event with dates, itinerary, price information and location.
2. The page becomes discoverable and shareable under its visibility settings.
3. Travelers RSVP or request to join.
4. The organizer reviews and manages attendees and shares updates.

### 7.4 Publish a stay
1. An eligible host creates a listing with photos, location, amenities and house rules.
2. The listing appears in browse and map experiences.
3. A traveler submits an enquiry or booking request using the approved MVP flow.
4. The host reviews and responds.

### 7.5 Explore places
1. Users browse trips, events and stays on a map.
2. They save places and can build a personal map of places visited.
3. Location permission and visibility remain under user control.

## 8. Cross-cutting functional requirements

| Area | MVP requirement |
|---|---|
| Identity | Secure account creation, sign-in, session handling and recovery |
| Profiles | Traveler/organizer/host profiles with privacy controls |
| Social | Photo/trip-story posts, follow, like, comment, share and feed |
| Trips/events | Publish, discover, share, RSVP/join request and attendee management |
| Stays | Host listings, map discovery, detail pages and enquiries/requests |
| Verification | ID submission/review, approved badge and role-based publishing rules |
| Safety | Report/block, moderation workflow, privacy controls and auditability |
| Maps | Map display, location-aware discovery, saved places and personal travel map |
| Notifications | Essential account, verification and participation updates; channel details to confirm |

## 9. Non-functional requirements

- **Security:** validate untrusted input, verify identity, enforce server-side authorization and protect secrets.
- **Privacy:** data minimization, clear visibility controls, consent-based location use and documented retention/deletion.
- **Reliability:** consistent errors, transactional handling of critical state changes and recoverable workflows.
- **Performance:** paginate feeds and collections; optimize media and map loading.
- **Accessibility:** readable contrast, meaningful labels, keyboard/focus support on web and accessible mobile controls.
- **Maintainability:** cohesive modules, documented APIs and automated tests for critical flows.
- **Observability:** actionable operational logs and audit trails without leaking secrets or sensitive identity data.
- **Compliance:** assess applicable data-protection and consumer requirements for Nigeria and each future launch market.

## 10. Delivery approach and release principles

The earlier 60-day plan is a planning estimate, not a hard launch deadline. Deliver the six pillars in coordinated increments, with backend/API contracts shared across Flutter and Next.js. Keep security, privacy, verification and location controls in the design from the beginning rather than adding them at the end.

A pillar is not complete merely because its screens exist. Completion requires working user flows, server-side rules, relevant tests, cross-platform integration, documentation and an agreed operational process.

## 11. Success measures

Agree numeric targets before pilot. Candidate measures:
- Registration and profile-completion rates.
- Verification submission, completion and review turnaround.
- Active travelers and repeat engagement with posts.
- Trips/events published, join requests and organizer response time.
- Host listings published and enquiry response time.
- Map discovery usage and saved places.
- Report volume, moderation response time and security incidents.
- User-reported trust and successful participation.

## 12. Open product decisions and owners

| Decision | Needed outcome | Suggested owner |
|---|---|---|
| Launch focus | First Nigerian cities/routes and first user segment | Founder |
| Web scope | Public/shareable pages only or full web app/admin at launch | Founder + Joseph |
| Verification | ID types, provider/manual review, reviewer roles, appeals and publishing gates | Founder + Faith |
| Privacy | Profile/post/trip visibility and location consent defaults | Founder + Faith |
| Accommodation | Enquiry versus booking request; no payment assumed | Founder |
| Trips/events | Lifecycle, RSVP/join rules, capacity, cancellations and attendee visibility | Founder + Faith |
| Maps | Provider, geocoding, coverage, cost and personal-map rules | Faith + client leads |
| Moderation | Ownership, response times, escalation and appeals | Founder |
| Languages | English only at launch or early Yoruba/Pidgin support | Founder |
| Notifications | Channels, preferences and essential event triggers | Founder + team |
| Hosting/operations | Providers, environments, backups, monitoring and release process | Faith |

## 13. Source and change control

The founder's *KERINDO Product Brief* is the primary source for product direction. This PRD translates it into working requirements. Where this PRD and the founder brief differ, the founder brief and explicit later founder decisions take precedence. Architecture documents define technical implementation; GitHub issues define assigned delivery work. Any change to the six committed pillars requires explicit founder approval.
