# Yalla: Flights and Hotels Booking System

Yalla is an online travel agency (OTA) that lets users search for flights and hotels, book them, pay online, and receive an e-ticket or reservation confirmation by email. It gets flight and hotel inventory from third-party supplier APIs and is built as a set of microservices that communicate through events.

> **Status:** requirements phase. The SRS is at version 0.2 (draft); implementation has not started.
> **Project type:** portfolio project.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [booking Lifecycle](#booking-lifecycle)
- [Tech Stack](#tech-stack)
- [Non-Functional Targets](#non-functional-targets)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Author](#author)

## Features

- **Search and filter** flights and hotels aggregated from several supplier APIs, with results cached in Redis.
- **Booking** of one flight or one hotel per booking, with price revalidation, a temporary hold, and cancellation.
- **Payments** by card and by digital and mobile wallets through a third-party provider (no card data is stored by Yalla).
- **Authentication** with Google or Facebook, or with email and password.
- **Authorization** with a User-Group-Role model.
- **Notifications** by email and SMS (Twilio) triggered by booking events.
- **Reviews and ratings** for hotels after a completed stay.
- **Administration, dashboard and reports** for system admins.

**Actors:** Guest (search and view only), Customer, System Admin.

## Architecture

Yalla follows a microservice architecture. Each service owns its data and communicates with other services through its API or through events on Apache Kafka.

| Service | Responsibility |
| --- | --- |
| API Gateway | Single entry point, routing, token validation |
| Identity and Access | Registration, login, social identity linking, users, groups, roles, permissions |
| Search | Search, filtering, normalization of supplier results, Redis caching |
| Supplier Integration | Adapters for each flight and hotel supplier API, timeouts and retries |
| Booking | bookings, flight reservations, hotel reservations, booking state machine, event publishing |
| Payment | Payment provider integration, payment history, refunds, receipts |
| Notification | Email and SMS delivery, triggered by events |
| Review | Ratings and reviews |
| Reporting | Dashboard metrics and reports, built from events |

Flight reservations and hotel reservations are stored in separate tables. An booking references exactly one reservation of either kind.

## Booking Lifecycle

Every change of an booking's state is published as an event (for example `BookingCreated`, `PaymentAuthorized`, `BookingConfirmed`, `BookingFailed`, `BookingCancelled`, `BookingExpired`). The Booking, Payment and Supplier Integration services coordinate the workflow by reacting to these events.

```
PENDING -> PAYMENT_AUTHORIZED -> CONFIRMED
   |               |
   +---------------+--> FAILED / EXPIRED
CONFIRMED -> CANCELLED
```

1. The customer creates an booking; the system revalidates price and availability and places a hold.
2. The payment is authorized.
3. The booking is requested from the supplier.
4. After the supplier confirms, the payment is captured and the booking becomes `CONFIRMED`.
5. If any step fails, completed steps are undone (for example the payment authorization is suspended) and the booking fails as a whole.

A confirmed booking cannot be modified; it can only be cancelled.

## Tech Stack

| Concern | Choice |
| --- | --- |
| Architecture | Microservices |
| Messaging | Apache Kafka |
| Cache | Redis (search results only) |
| Authentication | OAuth 2.0 / OIDC (Google, Facebook) and email/password |
| Payments | Third-party provider (see SRS section 1.7) |
| Notifications | Twilio (email and SMS) |
| Deployment | Containers on DigitalOcean |
| Language and framework | _To be decided_ |
| Database | _To be decided_ |

## Non-Functional Targets

| Area | Target |
| --- | --- |
| Scale | 1,000,000 registered users, 10,000 concurrent active users |
| Throughput | 300 to 500 requests per second at peak; bursts up to 1,000 for 5 minutes |
| Availability | 99.5% per month |
| Search latency (p95) | 1 s cached, 5 s uncached |
| Search cache hit ratio | At least 80% at peak |
| Retention | Audit logs 8 months; tax and financial data 1 year |

The numeric targets are initial proposals to be validated with load tests.

## Project Structure

_To be added once implementation starts._

```
yalla/
├── api-gateway/
├── identity-service/
├── search-service/
├── supplier-integration-service/
├── booking-service/
├── payment-service/
├── notification-service/
├── review-service/
├── reporting-service/
└── docs/
```

## Getting Started

_To be added once implementation starts: prerequisites, environment variables, running Kafka and Redis locally, starting the services, running the tests._

## Documentation

- Software Requirements Specification: `SRS 0.2 - Flights and Hotels Booking System (Yalla)` (functional requirements, non-functional requirements, business rules, data entities, interfaces, error handling, acceptance criteria).
- ER Diagram 
<img alt="ER Digaram" src="images/diagrams/Yalla ER Diagram-ER Diagram.drawio.png" />
- Book Flight Flowchart
  <img alt="ER Digaram" src="images/diagrams/Yalla ER Diagram-Flowchart_book_flight_updated.jpg" />
- Cancel Booking Flowchart
  <img alt="ER Digaram" src="images/diagrams/Yalla ER Diagram-Flowchart_cancel_booking.jpg" />
- Retrieve Booking Flowchart
  <img alt="ER Digaram" src="images/diagrams/Yalla ER Diagram-Flowchart_retrieve_booking_details.jpg" />
- Data Model
- https://dbdiagram.io/e/6b030afd03a79fafab2bb955/6b0b18a04af980b2fbb64d5e'> 

## Author
Zeinab Suliman Mohamed Osman
Last update: 28/11/2026
