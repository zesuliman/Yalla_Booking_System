```mermaid
flowchart LR
    subgraph CLIENT["Client Layer"]
        C["Web & Mobile Clients"]
        CDN["CDN"]
        C -->|"HTTPS (Static Assets)"| CDN
    end

    GW["API Gateway (Routing, Rate Limit, JWT Validation)"]
    C -->|"HTTPS (API Requests)"| GW

    subgraph SERVICES["Service Layer (Sync REST/HTTP)"]
        UM["User Management Service"]
        SF["Search and Filter Service"]
        SI["Supplier Integration Service"]
        PR["Price and Rate Calculation Service"]
        BK["Booking Service"]
        PM["Payment Service"]
        NT["Notification Service"]
        RR["Review and Recommendation Service"]
        RP["Reporting Service"]
    end

    GW --> UM
    GW --> SF
    GW --> BK
    GW --> RR
    GW --> RP

    SF --> SI
    SF --> PR
    BK --> PR
    BK --> SI
    BK --> PM
    BK --> NT

    subgraph EXTERNAL["External Integrations"]
        OAUTH["Google / Facebook (OAuth 2.0 / OIDC)"]
        SUP["External Flight & Hotel Supplier APIs"]
        PAY["External Payment Provider (Stripe, PayPal)"]
        TW["Twilio (Email & SMS)"]
    end

    UM --> OAUTH
    SI --> SUP
    PM --> PAY
    NT --> TW

    subgraph DATA["Data Store Layer"]
        REDIS[("Redis Cache (Search Results)")]

        subgraph DB1["Core Reservation DB"]
            C_PRIM[("PostgreSQL Primary (Bookings, Payments, Pricing)")]
            C_REP[("PostgreSQL Read Replica")]
            C_PRIM -.->|"Replication"| C_REP
        end

        subgraph DB2["User & Engagement DB"]
            U_PRIM[("PostgreSQL Primary (Users, Reviews, Notification Logs)")]
            U_REP[("PostgreSQL Read Replica")]
            U_PRIM -.->|"Replication"| U_REP
        end
    end

    SF --> REDIS

    BK --> C_PRIM
    PM --> C_PRIM
    PR --> C_PRIM
    BK --> C_REP
    RP --> C_REP

    UM --> U_PRIM
    UM --> U_REP
    RR --> U_PRIM
    RR --> U_REP
    NT --> U_PRIM
    RP --> U_REP
```
