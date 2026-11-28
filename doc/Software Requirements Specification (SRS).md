# Software Requirements Specification (SRS)

## Flights and Hotels Booking System (Yalla)

| Document metadata | Value |
| --- | --- |
| Author | Zeinab Suliman Mohamed Osman |
| Document version | **0.3** |
| Status | Draft |
| Project type | Portfolio project |
| Date | 25 November 2026 |

---

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements of Yalla, a flights and hotels booking system. It also defines the architectural constraints, the technology and deployment environment, the business rules, and the acceptance criteria. It is intended for developers, testers and reviewers of the project.

### 1.2 Project Description

Yalla is an online flights and hotels booking system. Users search for flights or hotels by specifying the destination, dates and other reservation details. Yalla retrieves offers from third-party flight and hotel supplier APIs and presents them in near real time. Customers can book, pay online, and receive an e-ticket (flights) or a reservation confirmation (hotels) by email.

### 1.3 Vision

To be a fast and reliable booking platform that offers travelers a wide choice of affordable flights and hotels. The measurable targets behind this vision are defined in section 4.

### 1.4 Goals

| ID | Goal |
| --- | --- |
| G1 | Allow users to find flights that match their preferred schedule and airline. |
| G2 | Allow users to explore accommodation options and refine them with filters. |
| G3 | Ensure every booking ends in a clear final state (confirmed, failed or cancelled), never an ambiguous one, and that customers are never charged for a booking that was not confirmed. |
| G4 | Provide secure online payment. |
| G5 | Give customers verifiable confirmation of their bookings. |
| G6 | Source options from several third-party supplier APIs to offer a wide choice. |
| G7 | Provide administrators with tools to manage users, access, bookings and the system’s health. |

### 1.5 Scope

**In scope:**

- User registration and authentication, including social media login
- Authorization based on the User–Group–Role model
- Flight and hotel search and filtering
- Flight and hotel booking and cancellation
- Payment through a third-party payment provider
- Notifications (email and SMS)
- Customer profile management
- Reviews and ratings
- Integration with third-party flight and hotel supplier APIs
- Administration, dashboard and reporting
- Customer support chat (could have)

**Out of scope:**

- Car rental
- Airport transfers
- Loyalty programs
- Supplier onboarding and management of Yalla’s own inventory (all inventory comes from supplier APIs)
- Modification of confirmed bookings other than cancellation

### 1.6 Definitions and Abbreviations

| Term | Definition |
| --- | --- |
| Guest | An unauthenticated visitor. |
| Customer | An authenticated user holding the Customer role. |
| System Admin | An authenticated user holding an administrative role. |
| Supplier | An external provider of flight or hotel inventory, accessed through its API. |
| Booking | A customer’s purchase transaction. A boooking contains exactly one flight or hotel Booking and is paid as a unit. |
| Hold | A temporary reservation of price and availability while payment is completed. |
| Group / Role / Permission | A Group is a set of users. A Role is a named set of permissions. A Permission allows one operation. |
| E-ticket | The electronic flight ticket document sent to the customer. |
| Segment | One flight leg: a single take-off and landing on one aircraft. A journey with connections consists of several segments. |
| TTL | Time to live: how long a cached item remains valid. |
| OIDC | OpenID Connect. |
| PCI DSS | Payment Card Industry Data Security Standard. |

### 1.7 References

- IEEE 29148:2018, Systems and software engineering: Life cycle processes: Requirements engineering
- OAuth 2.0 and OpenID Connect specifications
- PCI DSS (current version)
- API documentation of the selected flight, hotel and payment providers&#32;
  - <https://aviation-edge.com/>
  - <https://developers.skyscanner.net/>
  - <https://apilayer.com/products/>
  - <https://docs.stripe.com/api>
  - <https://developers.booking.com/demand/docs/open-api/demand-api/accommodations>
  - <https://nuitee.com/connect/stays>

---

## 2. Overall Description

### 2.1 Domain Problem

**Travelers** can be overwhelmed by thousands of hotels, many airlines and prices that change every minute. Comparing them manually across various supplier websites is slow,. Also, there is unfamiliar properties that come without reviews or standardized information.

**Suppliers** hold perishable inventory (rooms and seats that expire unsold) and depend on intermediaries for distribution.

Yalla addresses this as an online travel agency (OTA). It connects travelers to supplier inventory obtained through third-party APIs, normalizes prices and conditions so that offers can be compared, and manages the booking lifecycle (reserve, pay, confirm, cancel, refund). The central difficulty is that the source of truth for price and availability lives in external systems that Yalla does not control, while Yalla must still take payment and promise a confirmed reservation.

### 2.2 Actors

| Actor | Type | Description |
| --- | --- | --- |
| Guest | Primary | Can search and view details. Cannot check out or book. |
| Customer | Primary | Registered user who can book, pay, cancel, review and manage a profile. |
| System Admin | Primary | Manages users, groups, roles, bookings, suppliers and reports. |
| Flight Supplier API | External system | Provides flight offers and accepts flight bookings and cancellations. |
| Hotel Supplier API | External system | Provides hotel offers and accepts hotel bookings and cancellations. |
| Payment Provider | External system | Authorizes, captures and refunds payments. |
| Social Identity Provider | External system | Authenticates users (for example through OIDC). |
| Email/SMS Provider | External system | Delivers notifications. |

### 2.3 Architecture and Module Boundaries

Yalla uses a **microservice architecture**. Each service owns its data and exposes its functions only through its API or through events; no service reads another service’s database.

| Service | Responsibility |
| --- | --- |
| API Gateway | Single entry point, routing, token validation. |
| Identity and Access Service | Registration, login, social identity linking, users, groups, roles, permissions. |
| Search Service | Search, filtering, result normalization and Redis caching. |
| Supplier Integration Service | Adapters for each supplier API; translates supplier formats to Yalla’s model; handles timeouts and retries. |
| Booking Service | bookings, flight reservations, hotel reservations, booking state machine, event publishing. |
| Payment Service | Integration with the payment provider, payment history, refunds, receipts. |
| Notification Service | Email and SMS delivery, triggered by events. |
| Review Service | Ratings and reviews. |
| Reporting Service | Dashboard metrics and reports, built from events. |

**Event-based booking lifecycle.** Every change of a Booking’s state is published by the Booking Service as an event to Apache Kafka (for example `BookingCreated`, `PaymentAuthorized`, `BookingConfirmed`, `BookingFailed`, `BookingCancelled` and `BookingExpired`). The Booking, Payment and Supplier Integration Services coordinate the booking workflow (section 3.4) by reacting to these events instead of calling each other directly, and the Notification and Reporting Services consume them independently. The supplier must accept a booking before the Booking can be confirmed, so supplier booking is a step of the workflow that precedes the `BookingConfirmed` event.

**Booking states.** PENDING → PAYMENT\_AUTHORIZED → CONFIRMED. Terminal states: FAILED, CANCELLED, EXPIRED.

### 2.4 Technology and Deployment Environment

| Concern | Choice |
| --- | --- |
| Architecture | Microservices, independently deployable |
| Caching | Redis (search results only) |
| Messaging | Apache Kafka |
| Authentication | OAuth 2.0 / OIDC social login (Google and Facebook) and email/password login |
| Packaging and hosting | Containers, hosted on DigitalOcean |
| API style | REST between client, gateway and services; asynchronous events between services |

### 2.5 Constraints

| ID | Constraint |
| --- | --- |
| C1 | The system shall follow a microservice architecture. |
| C2 | Flight and hotel information shall be obtained only through third-party supplier APIs. |
| C3 | Authentication shall support social login with Google and Facebook, alongside email and password login. |
| C4 | Authorization shall use the User–Group–Role model. |
| C5 | Redis shall be used to cache search results. |
| C6 | Booking lifecycle processing shall be event-based. |
| C7 | Flight reservations and hotel reservations shall be stored as separate entities (separate tables). |
| C8 | Card data shall not be stored or processed by Yalla. |

### 2.6 Assumptions

- Each selected supplier API supports search, price and availability checks, booking and cancellation, and offers a test (sandbox) environment.
- The payment provider supports authorization, capture, suspend, refund and signed callbacks (webhooks).
- Customers have an email address; a phone number is optional.
- Supplier prices and availability can change at any time and are guaranteed only at booking time.

---

## 3. Functional Requirements

Priority: **M** = Must have, **S** = Should have, **C** = Could have. Actor: G = Guest, C = Customer, A = System Admin, S = System.

### 3.1 Registration and Authentication

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-AUTH-01 | The system shall allow a Guest to register a Customer account with email and password. | M | G |
| FR-AUTH-02 | The system shall allow a Guest to register or sign in with Google or Facebook and shall link the provider identity to a Yalla user record, creating it on first sign-in. | M | G |
| FR-AUTH-03 | The system shall allow a registered user to sign in with email and password. | M | C, A |
| FR-AUTH-04 | The system shall allow a signed-in user to sign out, which invalidates the session tokens. | M | C, A |
| FR-AUTH-05 | The system shall allow a user with a password to reset it through a single-use, time-limited link sent by email. | M | C |
| FR-AUTH-06 | The system shall verify the email address of a new account before the first booking. | M | S |
| FR-AUTH-07 | The system shall support phone number verification by SMS. | C | C |
| FR-AUTH-08 | The system shall link an account to at most one social identity and shall reject an attempt to link a second one. | M | C |
| FR-AUTH-09 | The system shall allow a System Admin to disable and re-enable an account. | M | A |
| FR-AUTH-10 | The system shall prevent a disabled account from signing in and shall revoke its active sessions. | M | S |

### 3.2 Authorization

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-AUTHZ-01 | The system shall authorize every protected operation using the User–Group–Role model: users belong to groups, groups are assigned roles, and roles grant permissions. | M | S |
| FR-AUTHZ-02 | A user’s effective permissions shall be the union of the permissions of all roles assigned to all of the user’s groups. Permissions are additive; there are no deny rules. | M | S |
| FR-AUTHZ-03 | The system shall add every new Customer to the Customers group, which holds the Customer role. | M | S |
| FR-AUTHZ-04 | The system shall allow a System Admin to create, edit and delete groups and roles and to assign users to groups and roles to groups. | M | A |
| FR-AUTHZ-05 | The system shall restrict a Guest to searching and viewing flight and hotel details. A Guest shall not be able to check out without signing in. | M | S |
| FR-AUTHZ-06 | The system shall reject unauthorized requests and record them in the audit log. | M | S |

### 3.3 Search and Filter

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-SRCH-01 | The system shall search flights by origin, destination, departure date, optional return date (one-way or round trip), number of passengers (adults, children, infants) and cabin class. | M | G, C |
| FR-SRCH-02 | The system shall search hotels by destination, check-in date, check-out date, number of rooms and number of guests. | M | G, C |
| FR-SRCH-03 | The system shall query all enabled suppliers and return the results in one normalized format. | M | S |
| FR-SRCH-04 | Each result shall show the total price including taxes and fees, the currency, and the cancellation terms provided by the supplier. | M | S |
| FR-SRCH-05 | The system shall filter flights by price range, number of stops, airline, departure and arrival time window, and duration. | M | G, C |
| FR-SRCH-06 | The system shall filter hotels by price range, star rating, guest review score, amenities and property type. | M | G, C |
| FR-SRCH-07 | The system shall sort results by price and by relevance, and shall paginate them. | S | G, C |
| FR-SRCH-08 | The system shall show flight details: segments, airports, times, baggage allowance and fare rules. | M | G, C |
| FR-SRCH-09 | The system shall show hotel details: description, photos, location, amenities, room types, policies, and average rating and reviews. | M | G, C |
| FR-SRCH-10 | The system shall cache search results in Redis, keyed by the normalized search parameters (see NFR-CACHE-01). | M | S |
| FR-SRCH-11 | If a supplier is slow or unavailable, the system shall return the results of the other suppliers and indicate that the results may be incomplete. | M | S |

### 3.4 Booking

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-BOOK-01 | Before payment, the system shall revalidate price and availability with the supplier and, if either changed, ask the Customer to reconfirm. | M | S |
| FR-BOOK-02 | The system shall collect traveler details: for flights, full name as on the travel document, date of birth and contact details; for hotels, guest name and contact details. | M | C |
| FR-BOOK-03 | The system shall create a Booking in the PENDING state containing exactly one Booking (a flight reservation or a hotel reservation) and place a Hold with a configurable duration (default 15 minutes). | M | C |
| FR-BOOK-04 | The system shall not allow a Booking to contain both a flight reservation and a hotel reservation; a Customer who wants both shall place two separate Orders. | M | C |
| FR-BOOK-05 | The system shall authorize the payment first, then request the booking from the supplier, and capture the payment only after the supplier confirms. The Order then moves to CONFIRMED. | M | S |
| FR-BOOK-06 | If the supplier rejects the booking or does not respond within the timeout, the system shall suspend the payment authorization, set the Order to FAILED and notify the Customer. | M | S |
| FR-BOOK-07 | If any step of the order workflow fails after an earlier step has succeeded, the system shall undo the completed steps (for example, cancel the supplier reservation or suspend the payment authorization) so that the Order fails as a whole. | M | S |
| FR-BOOK-08 | The Booking Service shall publish an event for every change of a Booking’s state (such as `OrderCreated`, `PaymentAuthorized`, `OrderConfirmed`, `OrderFailed`, `OrderCancelled` and `OrderExpired`), containing the Order ID, customer ID, booking type, total amount, currency, new state and timestamp. | M | S |
| FR-BOOK-09 | The system shall allow a Customer to view the details of their Booking, including status and confirmation reference. | M | C |
| FR-BOOK-10 | The system shall allow a Customer to list their booking history, filterable by type and status. | M | C |
| FR-BOOK-11 | The system shall allow a Customer to cancel a Booking according to the supplier’s cancellation policy, showing the refund amount before the Customer confirms. | M | C |
| FR-BOOK-12 | The Booking, Payment and Supplier Integration Services shall coordinate the order workflow (FR-BOOK-05 to FR-BOOK-07) by publishing and consuming order events instead of calling each other directly. | M | S |
| FR-BOOK-13 | Submitting the same booking request more than once shall not create duplicate Orders or duplicate charges. | M | S |
| FR-BOOK-14 | The system shall move a Booking whose Hold expires to EXPIRED and release the payment authorization. | M | S |
| FR-BOOK-15 | The system shall not allow a confirmed Booking to be modified; the only permitted change is cancellation (FR-BOOK-11). | M | S |

### 3.5 Payment

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-PAY-01 | The system shall process payments through a third-party payment provider; card data shall be entered on the provider’s hosted page or fields and never reach Yalla’s servers. | M | C |
| FR-PAY-02 | The system shall support payment by card and by digital and mobile wallets. | M | C |
| FR-PAY-03 | The system shall support authorization, capture and suspend as separate steps. | M | S |
| FR-PAY-04 | The system shall change a Booking’s payment state only after verifying the provider’s signed callback or by querying the provider. | M | S |
| FR-PAY-05 | If a payment is declined or times out, the system shall show a clear message and allow a retry while the Hold is valid. | M | C |
| FR-PAY-06 | The system shall issue full and partial refunds according to the cancellation policy. | M | S |
| FR-PAY-07 | The system shall let a Customer view their payment history. | M | C |
| FR-PAY-08 | The system shall generate a receipt for each successful payment. | M | S |
| FR-PAY-09 | The system shall record every payment operation (time, amount, outcome, error code, actor) in an append-only table of the Payment Service’s database, including failed payment attempts. | M | S |

### 3.6 Notification

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-NOTF-01 | On receiving `OrderConfirmed`, the Notification Service shall email the Customer the e-ticket (flights) or reservation confirmation (hotels). | M | S |
| FR-NOTF-02 | On cancellation, refund, or booking or payment failure, the system shall notify the Customer by email. | M | S |
| FR-NOTF-03 | The system shall send an SMS confirmation if the Customer has a verified phone number. | S | S |
| FR-NOTF-04 | The system shall retry failed deliveries and, after the maximum number of retries, record the failure. | M | S |
| FR-NOTF-05 | The system shall let a Customer opt in or out of promotional messages; transactional messages cannot be disabled. | M | C |
| FR-NOTF-06 | The system shall send promotional offers by email only to opted-in Customers. | C | S |

### 3.7 Customer Profile

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-PROF-01 | The system shall let a Customer view their profile. | M | C |
| FR-PROF-02 | The system shall let a Customer update their name, phone number and notification preferences. | M | C |
| FR-PROF-03 | The system shall require a billing address for every payment and let a Customer save it in their profile. | M | C |
| FR-PROF-04 | The system shall let a Customer save payment methods as provider tokens, never as card numbers. | C | C |
| FR-PROF-05 | The system shall provide a customer support chat. | C | C |

### 3.8 Reviews and Ratings

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-REV-01 | The system shall let a Customer rate (1 to 5) and review a hotel only after the check-out date of a confirmed hotel Booking. | S | C |
| FR-REV-02 | The system shall allow one review per hotel Booking and let the Customer edit or delete it. | S | C |
| FR-REV-03 | The system shall display the average rating and the reviews on the hotel details. | S | G, C |
| FR-REV-04 | The system shall let a System Admin remove reviews that violate content rules. | S | A |

### 3.9 Administration

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-ADM-01 | The system shall let a System Admin find and view any Order and its Bookings, payments (including failed payment attempts) and status history. | M | A |
| FR-ADM-02 | The system shall show supplier integration health (availability, error rate, response time). | S | A |
| FR-ADM-03 | The system shall let a System Admin enable or disable a supplier and configure cache TTLs. | S | A |

User, group and role management is specified in FR-AUTH-09 and FR-AUTHZ-04.

### 3.10 Dashboard and Reports

| ID | Requirement | Priority | Actor |
| --- | --- | --- | --- |
| FR-RPT-01 | The system shall show, for a selectable date range (default: today and all time): registered customers, active customers, number of bookings by type, number of cancelled bookings by type, and total transaction amount. An active customer is one who signed in or booked in the last 30 days. | M | A |
| FR-RPT-02 | The system shall generate a transactions report for a selected day or month and export it as CSV or PDF. | M | A |
| FR-RPT-03 | Amounts shall be reported per currency and never summed across currencies. | M | A |

---

## 4. Non-Functional Requirements

The numeric targets are initial proposals to be validated.

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-PERF-01 | Performance | Search responses shall complete within 1 s (cached) and 5 s (uncached) at the 95th percentile. The per-supplier timeout shall be configurable (default 4 s). |
| NFR-PERF-02 | Performance | Other API operations, excluding supplier and payment provider calls, shall complete within 500 ms at the 95th percentile. |
| NFR-PERF-03 | Performance | The system shall sustain a throughput of 300 to 500 requests per second during peak hours, based on 10,000 active users each making one API request every 20 to 30 seconds on average, and shall meet the response-time targets of NFR-PERF-01 and NFR-PERF-02 at 500 requests per second. |
| NFR-PERF-04 | Performance | The system shall withstand bursts of up to 1,000 requests per second (twice the peak target) lasting at least 5 minutes without failing; it may degrade gracefully, for example by serving cached search results and delaying non-critical work, but bookings and payments shall not be lost or duplicated. |
| NFR-AVAIL-01 | Availability | Search and booking shall be available 99.5% of each month. |
| NFR-SCAL-01 | Scalability | Each service shall scale horizontally and independently. The initial targets are 1,000,000 registered users and 10,000 concurrent active users, with the performance targets in NFR-PERF-01 and NFR-PERF-02 met at that load. |
| NFR-CACHE-01 | Caching | Redis shall cache search results only, with a configurable TTL (default 10 minutes). Prices and availability at booking time, payment data and personal data shall never be served from the cache. If Redis is unavailable, search shall fall back to the suppliers without failing. |
| NFR-CACHE-02 | Caching | During peak hours, at least 80% of search requests shall be served from the Redis cache, and the system shall report the cache hit ratio as a metric. |
| NFR-SEC-01 | Security | All traffic shall use TLS 1.2 or higher. |
| NFR-SEC-02 | Security | Social login shall use OAuth 2.0 / OIDC; access tokens shall be short-lived. |
| NFR-SEC-03 | Security | Passwords shall be stored only as hashes produced by an adaptive algorithm (for example bcrypt or Argon2). |
| NFR-SEC-04 | Security | The system shall not store or process card data (PCI DSS scope reduction through the provider’s hosted fields). |
| NFR-SEC-05 | Security | Personal data shall be encrypted at rest, and the system shall follow the OWASP Top 10 guidance. |
| NFR-REL-01 | Reliability | Events shall be delivered at least once; consumers shall be idempotent. Failed events shall be retried with backoff and then moved to a dead-letter queue. |
| NFR-REL-02 | Reliability | Every Order shall reach a terminal state within the Hold duration plus a configurable processing limit; Orders stuck in an intermediate state shall raise an alert. |
| NFR-OBS-01 | Observability | Services shall write structured logs with a correlation ID that follows a request across services, and shall expose metrics and alerts for supplier errors, payment failures and dead-letter queue size. |
| NFR-DATA-01 | Data | Audit logs shall be retained for 8 months, tax and financial data (such as payments, refunds, receipts and payment audit records) for 1 year, and personal data shall be deletable on request, subject to financial record-keeping obligations. |
| NFR-I18N-01 | Localization | Timestamps shall be stored in UTC and displayed in the user’s local time; prices shall be displayed in the supplier or selected currency. The system shall be designed for translation of the user interface. |
| NFR-USAB-01 | Usability | The web interface shall be responsive and meet WCAG 2.1 level AA. |
| NFR-MAINT-01 | Maintainability | Every service API shall be documented with OpenAPI, and every service shall be deployable independently. |

---

## 5. Data and Business Rules

### 5.1 Key Business Rules

| ID | Rule |
| --- | --- |
| BR-01 | A price shown in search results is indicative. A price is guaranteed only after revalidation at booking time. |
| BR-02 | Cancellation and refund terms are those of the supplier and shall be shown before the Customer confirms the booking. |
| BR-03 | A Hold expires after the configured duration; the Order then becomes EXPIRED. |
| BR-04 | A Booking contains exactly one Booking; the payment is captured only after the supplier confirms that Booking. |
| BR-05 | A hotel check-out date shall be after the check-in date, and a flight return date shall not be before the departure date. |
| BR-06 | A review is allowed only after the check-out date of a confirmed hotel Booking, and only once per Booking. |
| BR-07 | A disabled account cannot sign in or book. |
| BR-08 | Transactional notifications cannot be disabled; promotional messages require opt-in. |
| BR-09 | Flight reservations and hotel reservations are separate entities; a Booking references exactly one reservation, of either kind. |
| BR-10 | A flight reservation covers one departure and arrival date and has one or more passengers. A hotel reservation covers one stay (start and end date) and has one or more guests. |
| BR-11 | A payment has at most one refund. The refund is for the full amount or for a partial amount, according to the supplier’s cancellation policy shown before booking. |

### 5.2 Data Entities

Logical entities only. The physical schema belongs to the design document.

| Entity | Key attributes |
| --- | --- |
| User | ID, email, name, status, email verified |
| Customer | User ID (same as the user’s ID), phone, notification preferences |
| Billing\_Address | ID, customer ID, address lines, city, postal code, country |
| Social\_Identity | User ID, provider, provider subject ID |
| Group, Role, Permission | ID, name; relations User–Group, Group–Role, Role–Permission |
| Order | ID, customer ID, state, total amount, currency, created at, hold expires at |
| Order\_History | ID, order ID, state, timestamp, reason |
| Flight\_Reservation | ID, order ID, supplier, supplier reference, segments, price, status |
| Hotel\_Reservation | ID, order ID, supplier, supplier reference, hotel, room type, dates, price, status |
| Flight\_Passenger | ID, flight reservation ID, full name as on the travel document, date of birth, passenger type (adult, child, infant) |
| Hotel\_Guest | ID, hotel reservation ID, name, contact details (lead guest) |
| Payment | ID, order ID, provider reference, amount, currency, billing address ID, status |
| Refund | ID, payment ID, amount, reason, status |
| Payment\_Audit\_Record | ID, order ID, payment ID (if a payment exists), operation, amount, currency, outcome, error code, actor, timestamp; append-only |
| Notification | ID, recipient, type, channel, status, attempts |
| Review | ID, customer ID, hotel reservation ID, rating, text, status |
| Supplier | ID, type (flight or hotel), name, enabled, configuration |

---

## 6. External Interface Requirements

### 6.1 User Interface

A responsive web interface with these main screens: search, results with filters, details, checkout and payment, my bookings, profile, and administration (users, groups and roles, bookings, suppliers, dashboard and reports).

### 6.2 Software Interfaces

| Interface | Purpose | Notes |
| --- | --- | --- |
| Flight supplier API | Search, price check, booking, cancellation | Providers listed in section 1.7 |
| Hotel supplier API | Search, price check, booking, cancellation | Providers listed in section 1.7 |
| Payment provider API | Authorize, capture, suspend, refund; signed callbacks | Providers listed in section 1.7 |
| Social identity provider | OIDC authentication | Google and Facebook |
| Email/SMS provider | Notification delivery | Twilio |
| Message broker | Event publishing and consumption | Apache Kafka |
| Redis | Search result cache | Cache only; not a system of record |

---

## 7. Error Handling

| Situation | Required behavior |
| --- | --- |
| Supplier timeout or unavailable during search | Return results from other suppliers and mark the result set as incomplete (FR-SRCH-11). |
| Price or availability changed at booking | Show the new price or inform the Customer that the offer is no longer available; require reconfirmation (FR-BOOK-01). |
| Payment declined | Show a clear message and allow a retry within the Hold (FR-PAY-05). |
| Payment status unknown (timeout) | Query the provider before any retry; never charge twice. |
| Supplier rejects booking after payment authorization | Suspend the authorization, set the Order to FAILED and notify the Customer (FR-BOOK-06). |
| Event consumer fails | Retry with backoff, then dead-letter queue and alert (NFR-REL-01). |
| Redis unavailable | Fall back to the suppliers (NFR-CACHE-01). |
| Social identity provider unavailable | Show a clear message and offer email and password sign-in. |
| Invalid input | Reject with a field-level validation message. |
| Unauthenticated or unauthorized request | Return 401 or 403 respectively and log the attempt (FR-AUTHZ-06). |
| Duplicate submission | Return the result of the original request (FR-BOOK-13). |

---

## 8. Acceptance Criteria

| ID | Criterion |
| --- | --- |
| AC-01 | Given a valid flight search, when two suppliers respond, then a single normalized, paginated list with total prices is returned (FR-SRCH-01, 03, 04). |
| AC-02 | Given an identical search within the TTL, when it is repeated, then the result comes from Redis and the suppliers are not called (FR-SRCH-10). |
| AC-03 | Given Redis is down, when a search is made, then results are returned from the suppliers (NFR-CACHE-01). |
| AC-04 | Given a price change before payment, when the Customer proceeds, then the new price is shown and must be reconfirmed (FR-BOOK-01). |
| AC-05 | Given a successful payment authorization and supplier confirmation, then the payment is captured, the Order is CONFIRMED, `OrderConfirmed` is published once, and the confirmation email is sent (FR-BOOK-05, 08; FR-NOTF-01). |
| AC-06 | Given the supplier rejects the booking, then the authorization is suspended, the Order is FAILED and the Customer is notified (FR-BOOK-06). |
| AC-07 | Given the same booking request is submitted twice, then only one Order and one charge exist (FR-BOOK-13). |
| AC-08 | Given a Guest, when attempting to book, then the request is rejected and the Guest is asked to sign in (FR-AUTHZ-05). |
| AC-09 | Given a user in a group that holds a role, then the user can perform exactly the permissions of that role and no others (FR-AUTHZ-01, 02). |
| AC-10 | Given a cancellation within the supplier’s policy, then the refund amount is shown first and the refund is issued after confirmation (FR-BOOK-11; FR-PAY-06). |

---

## 9. Open Decisions

No open decisions remain in this version.

---

## Appendix A. Implementation Status

Implementation status describes the current code, not the target requirements, and changes frequently. It is best maintained in a separate traceability matrix or README and linked from here. Suggested statuses: **Implemented**, **Partially implemented**, **Not implemented**.

| Requirement group | Status |
| --- | --- |
| FR-AUTH, FR-AUTHZ |  |
| FR-SRCH |  |
| FR-BOOK |  |
| FR-PAY |  |
| FR-NOTF |  |
| FR-PROF, FR-REV |  |
| FR-ADM, FR-RPT |  |
