# KERINDO

### A home for incessant wanderings.

**Discover places. Find your people. Create experiences.**

Kerindo is a social-first travel platform rooted in Africa, built to bring travelers, explorers, trip organizers, event communities, and accommodation hosts into one connected ecosystem.

Inspired by the Yoruba expression *ìrìnkèrindò* — incessant wanderings or travels — Kerindo is built around a simple belief: travel should be about more than reaching a destination. It should be about the people, stories, experiences, and connections along the way.

> Your next journey starts with a connection.

---

## Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [Our Vision](#our-vision)
- [Who Kerindo Is For](#who-kerindo-is-for)
- [Core Features](#core-features)
- [Product Principles](#product-principles)
- [Technology Direction](#technology-direction)
- [Proposed Architecture](#proposed-architecture)
- [Development Roadmap](#development-roadmap)
- [Security and Trust](#security-and-trust)
- [Design System](#design-system)
- [Getting Involved](#getting-involved)
- [Project Status](#project-status)

---

## Overview

Travel experiences are often scattered across social media posts, WhatsApp conversations, booking platforms, event flyers, and disconnected communities.

Kerindo aims to bring these experiences together.

It provides a shared environment where people can:

- Discover travel experiences and destinations.
- Share stories and document their journeys.
- Find and connect with other travelers.
- Create and organize trips, events, and vacations.
- Discover accommodation and connect with hosts.
- Build trust through identity verification and community reputation.
- Explore places through location-based discovery.

Kerindo is not intended to be another generic booking engine. It is being designed as a community-driven travel ecosystem where discovery, participation, trust, and experience work together.

**Initial market:** Nigeria  
**Long-term ambition:** Africa and the global African travel community  
**Platforms:** iOS, Android, and Web

---

## The Problem

Travel discovery and organization are fragmented.

Travelers often discover experiences through social media but must move elsewhere to organize or participate. Organizers manage attendees across multiple conversations. Accommodation hosts struggle to establish trust and reach the right audience.

This creates several challenges:

- Travel inspiration is disconnected from actual participation.
- Trip organizers lack centralized attendee management.
- Travelers struggle to discover trustworthy experiences and communities.
- Accommodation discovery and communication are fragmented.
- Trust and accountability are difficult to establish between strangers.
- Travel stories and experiences are distributed across disconnected platforms.

### The Kerindo approach

Bring the entire journey closer together:

**Discover → Connect → Organize → Participate → Experience → Share**

---

## Our Vision

To build a trusted, connected travel community that makes discovering, organizing, and experiencing journeys across Africa more accessible.

Kerindo aims to become a digital home for people who love exploring, creating experiences, hosting travelers, and connecting through shared journeys.

### Our values

| Value | Meaning |
|---|---|
| Wanderlust | Encouraging exploration and discovery. |
| Trust | Making travel connections safer and more reliable. |
| Belonging | Helping people find communities and shared experiences. |
| Rootedness | Celebrating African places, cultures, people, and stories. |

---

## Who Kerindo Is For

### 1. Travelers and Explorers

People who want to discover places, meet other travelers, join experiences, and share their journeys.

**They can:**
- Create personal profiles.
- Publish travel stories and photographs.
- Follow other travelers.
- Discover trips and events.
- Request to join experiences.
- Find accommodation.
- Build a record of places visited.

### 2. Trip and Event Organizers

Individuals, communities, and businesses that organize trips, vacations, and travel-related events.

**They can:**
- Create trip and event pages.
- Publish itineraries and important information.
- Set participation requirements and pricing information.
- Manage join requests and attendees.
- Communicate updates to participants.
- Build an organizer reputation.

### 3. Accommodation Hosts

Apartment owners, rental companies, resorts, and other accommodation providers.

**They can:**
- Create accommodation listings.
- Upload property photographs.
- Add amenities and house rules.
- Display property locations.
- Receive enquiries and booking requests.
- Build credibility through verification and reviews.

A person may participate in more than one role. Kerindo is designed around one connected identity rather than separate accounts for every activity.

---

## Core Features

The following describes the proposed MVP scope, based on the initial product brief.

### 1. Social Feed and Profiles

A community-driven feed where travel experiences become discoverable.

- User profiles.
- Photo and travel-story posts.
- Follow and unfollow.
- Likes and comments.
- Content sharing.
- Feed based on followed users and relevant nearby experiences.

**Future possibilities:** Short-form video, creator tools, personalized discovery, and curated travel collections.

### 2. Trips and Events

A central system for discovering and organizing experiences.

- Create trip and event pages.
- Publish dates and itineraries.
- Display organizer information.
- Include pricing information.
- Accept join requests and RSVPs.
- Manage attendee lists.
- Share updates with participants.

**Future possibilities:** Ticketing, in-app payments, waitlists, and organizer analytics.

### 3. Accommodation Listings

A discovery and enquiry experience for travelers and accommodation hosts.

- Create accommodation listings.
- Upload property photographs.
- Add descriptions and amenities.
- Display location information.
- Publish house rules.
- Receive enquiries and booking requests.

**Future possibilities:** Availability calendars, instant booking, and host payouts.

### 4. Trusted Traveler Verification

Trust is a foundational part of the Kerindo experience.

The proposed verification system will support:

- Identity verification workflows.
- Verification status management.
- Visible verified indicators.
- Verification for travelers, organizers, and hosts.
- Appropriate administrative review.

A submitted identity document must not automatically be treated as an approved verification.

### 5. Maps and Location Discovery

Location-aware discovery that connects people with places and experiences.

- Discover trips and events by location.
- Explore accommodation listings on a map.
- Save interesting places.
- Build a personal map of visited destinations.

**Future possibilities:** Route planning and offline maps.

### 6. Messaging and Community

Communication tools that help people coordinate experiences.

The proposed MVP includes group communication for confirmed trip or event attendees.

**Future possibilities:** Voice notes, group polls, and shared expense management.

### 7. Reviews and Reputation

A community feedback system that helps establish accountability.

- Reviews after completed trips or stays.
- Reputation signals for organizers and hosts.
- Feedback to help future travelers make informed decisions.

### 8. Safety and Moderation

- Secure registration and authentication.
- Privacy controls.
- Report and block functionality.
- Moderation workflows.
- Appropriate access restrictions.
- Secure handling of personal information.

---

## Product Principles

Kerindo's product development should follow these principles:

1. **Community before transactions:** Build meaningful connections and experiences rather than treating every interaction as a booking.
2. **Trust by design:** Identity, privacy, safety, and accountability must be considered from the beginning.
3. **Africa at the center:** Represent African destinations, communities, and travel experiences authentically.
4. **Mobile-first experience:** Deliver a natural experience on iOS and Android while maintaining a useful web presence.
5. **Simple participation:** Make discovering, organizing, joining, and sharing experiences intuitive.
6. **Scalable foundations:** Build systems that can grow without unnecessary architectural complexity.

---

## Technology Direction

The following is a proposed engineering direction, not a finalized technology decision. Final selections should be agreed upon by the engineering team.

| Layer | Proposed technology | Responsibility |
|---|---|---|
| Mobile applications | Flutter / Dart | iOS and Android |
| Web application | Next.js / JavaScript | Public pages and web experiences |
| Backend | Node.js / Express.js | API and business logic |
| Database | PostgreSQL | Relational application data |
| ORM | Prisma | Database access and schema management |
| Real-time communication | Socket.IO | Messaging and live updates |
| API documentation | OpenAPI / Swagger | API contracts and documentation |
| File storage | S3-compatible storage | Images and uploaded documents |
| Maps | Google Maps or Mapbox | Location and map experiences |
| Web hosting | Vercel | Web application deployment |
| Backend hosting | Suitable Node.js hosting | API deployment |

### Why a shared backend?

Flutter and the web application should consume the same central backend API.

This approach provides:

- Consistent business logic across platforms.
- Centralized authentication and authorization.
- Shared data models.
- Reduced duplication.
- Easier API maintenance.
- Independent frontend development.

The mobile applications and web platform should not implement separate versions of the same core business rules.

---

## Proposed Architecture

```text
                  KERINDO ECOSYSTEM
                          |
             +------------+------------+
             |                         |
       Flutter Apps               Next.js Web
        iOS / Android          Public + Dashboard
             |                         |
             +------------+------------+
                          |
                    HTTPS / REST API
                          |
                 Node.js + Express
                          |
          +---------------+---------------+
          |               |               |
       Auth &          Social &         Trips &
      Identity         Profiles         Events
          |               |               |
          +---------------+---------------+
                          |
          +---------------+---------------+
          |               |               |
       Listings        Messaging       Trust &
       & Hosts         & Realtime      Moderation
          |               |               |
          +---------------+---------------+
                          |
                  PostgreSQL Database
                          |
          +---------------+---------------+
          |               |               |
       File Storage    Maps Services    External
                                      Integrations
```

### Suggested backend modules

The backend can be organized around independent product domains:

```text
backend/
├── src/
│   ├── config/
│   ├── database/
│   ├── middleware/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── profiles/
│   │   ├── social/
│   │   ├── trips/
│   │   ├── events/
│   │   ├── attendees/
│   │   ├── listings/
│   │   ├── verification/
│   │   ├── messaging/
│   │   ├── maps/
│   │   ├── reviews/
│   │   └── moderation/
│   ├── services/
│   ├── utils/
│   └── app.js
├── tests/
├── docs/
└── README.md
```

This is an illustrative structure for implementation, not a description of an existing codebase.

---

## Development Roadmap

Development should be phased so the team can validate the product before committing resources to every planned feature.

### Phase 0 — Product and Engineering Foundation

- Confirm MVP scope.
- Finalize technical architecture.
- Establish repositories and development environments.
- Define database models.
- Establish API conventions.
- Configure authentication foundations.
- Set up deployment environments.

### Phase 1 — Identity and Social Experience

- Registration and login.
- User profiles.
- Profile permissions.
- Social posts.
- Following.
- Likes and comments.
- Initial feed experience.

### Phase 2 — Trips, Events and Accommodation

- Trip creation and discovery.
- Event creation and discovery.
- Join requests and attendee management.
- Accommodation listings.
- Host enquiries.
- Map integration.

### Phase 3 — Trust and Communication

- Identity verification integration.
- Verification administration.
- Group messaging.
- Reporting and blocking.
- Moderation workflows.
- Reviews and reputation.

### Phase 4 — Testing and Pilot Launch

- Mobile and web integration.
- API and integration testing.
- Security review.
- Performance testing.
- Bug resolution.
- Controlled launch.
- Feedback collection.

### Later Expansion

- In-app payments.
- Ticketing.
- Instant accommodation booking.
- Host payouts.
- Advanced discovery.
- Creator tools.
- Offline maps.
- Shared trip expenses.

---

## Security and Trust

Security is not an optional feature of Kerindo. It is part of the product foundation.

The engineering team should prioritize:

- Secure authentication and session management.
- Proper password hashing where passwords are used.
- Authorization at the resource level.
- Input validation and safe file uploads.
- Rate limiting and abuse prevention.
- Encryption in transit and appropriate encryption at rest.
- Privacy controls for profiles, posts, trips, and location information.
- Reporting and blocking across relevant product areas.
- Administrative audit logs.
- Responsible retention and handling of identity documents.
- Compliance with applicable Nigerian data protection requirements and relevant laws in future markets.

**Location privacy:** Exact live location must never be exposed without the user's consent.

**Verification:** Verification status must be controlled by an authorized verification process, not simply by the existence of an uploaded document.

---

## Design System

Kerindo should feel adventurous, warm, trustworthy, and unmistakably connected to African travel experiences.

### Brand palette

| Color | Hex | Intended use |
|---|---|---|
| Sunset Coral | `#E26B55` | Primary brand accent |
| Deep Indigo | `#1F2A63` | Primary dark brand color |
| Savanna Gold | `#D9A441` | Secondary accent |
| Warm Off-White | `#FFFBF4` | Light backgrounds |

### Brand identity

The proposed Path-K logo uses a coral winding route forming the letter K beside an indigo wordmark.

Adire-inspired patterns may be used as secondary visual textures, without competing with important content.

### Experience direction

- Clear visual hierarchy.
- High-quality travel photography.
- Accessible contrast and typography.
- Intuitive navigation.
- Consistent component behavior.
- Responsive layouts.
- Subtle motion and polished interactions.
- A strong balance between community content and functional travel tools.

The design should feel trustworthy and human, not like a generic booking template.

---

## Getting Involved

Kerindo is being developed with the ambition of building a strong, collaborative engineering and product team.

Areas of contribution include:

- Backend engineering.
- Flutter mobile development.
- Web frontend development.
- Product design and research.
- Quality assurance and testing.
- Security and infrastructure.
- Community and trust operations.

### Engineering expectations

- Keep changes focused and reviewable.
- Use clear branch and commit conventions.
- Document API changes.
- Validate inputs at system boundaries.
- Include tests for important business logic.
- Never commit secrets, credentials, or private identity documents.
- Review security and privacy implications before shipping features.

Contribution guidelines and repository-specific development instructions should be established as the codebase takes shape.

---

## Project Status

**Current stage:** Product definition and engineering planning.

Kerindo's initial product brief establishes the product vision and proposed MVP. Technical selections, implementation milestones, launch scope, funding, and commercial arrangements remain subject to agreement by the founding and engineering team.

Features described in this README represent the product direction and planned scope; they should not be interpreted as confirmation that those features have already been implemented.

---

## Important Product Decisions Still to Finalize

Before implementation, the team should agree on:

- Final backend and database technology.
- Cross-platform mobile and web architecture.
- Payment requirements for the first release.
- Identity verification provider and review process.
- Public website versus full web application scope.
- Initial launch cities and target communities.
- Moderation responsibilities and escalation process.
- Language support, including relevant Nigerian languages and Pidgin.
- Development ownership, responsibilities, and funding.

---

## The Bigger Picture

Kerindo is about making travel more connected.

A trip should not begin and end with a booking. It should begin with discovery, grow through meaningful connections, become an experience worth sharing, and create memories that bring people together again.

From local adventures in Nigeria to journeys across the African continent, Kerindo aims to give every explorer a place to discover, belong, and wander.

**KERINDO — A home for incessant wanderings.**
