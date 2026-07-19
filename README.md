# JoinTeamHunt — Showcase

> 🔒 **Source is private** (client project). Happy to walk through the architecture in an interview.

Full-stack **rebuild** of a hunting-team-matching platform: hunter profiles, unit-tag team pairing across **11 US states**, real-time chat and forums, map-based discovery, and **Stripe** checkout — replacing the prior WordPress / BuddyBoss stack.

## Overview

Solo full-stack rebuild of a hunting-team-matching platform: profiles, unit-tag pairing across 11 US states, realtime chat/forums, Mapbox discovery, Stripe checkout.

## Links

- **Demo:** available on request (client deployment; not a public marketing URL)
- **This repo:** portfolio write-up only — no application source

## Role

**Full-stack, solo rebuild** — React client + NestJS/Fastify API, realtime, maps, and payments.

## Key Features

- Hunter profiles and unit-tag team pairing (11 US states)
- Real-time chat and forums (Socket.io)
- Map-based discovery (Mapbox GL)
- Stripe checkout
- Replaced WordPress/BuddyBoss stack

## Tech stack

| Layer | Stack |
| :--- | :--- |
| Frontend | React 19, TypeScript, Mapbox GL |
| Backend | NestJS, Fastify, Prisma, PostgreSQL |
| Realtime | Socket.io |
| Payments | Stripe |

## Dependencies

No installable source in this showcase. Product stack: React 19, TypeScript, NestJS, Fastify, Prisma, PostgreSQL, Socket.io, Mapbox GL, Stripe.

## How to run locally

Source is private (client). Demo available on request — there is nothing to run from this repo.

## Architecture (high level)

```mermaid
flowchart LR
  FE[React 19 + Mapbox] --> API[NestJS / Fastify]
  API --> DB[(PostgreSQL / Prisma)]
  FE <-->|Socket.io| RT[Realtime chat / forums]
  API --> Stripe[Stripe checkout]
```

## Screenshots

<!-- Add map/chat/profile screenshots under docs/screenshots/ when available -->

## Source

Client-owned. No source is published in this showcase repo.
