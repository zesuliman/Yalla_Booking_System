## Yalla Booking System High-Level Design
```mermaid
flowchart LR
    subgraph CLIENT["Client Layer"]
        C["Web & Mobile Clients"]
        CDN["CDN"]
        OBJ[("Object Storage (Static Assets)")]
        C -->|"HTTPS (Static Assets)"| CDN
        CDN --> OBJ
    end

    LB["API Gateway (TLS, Rate Limiting, Routing)"]
    C -->|"HTTPS (API Requests)"| LB

    subgraph APP["Yalla System Modular Monolith"]
        API["API Layer (REST Controllers & JWT Auth)"]

        subgraph MODULES["Domain Services Modules"]
            UM["User Management"]
            SF["Search and Filter"]
            SI["Supplier Integration"]
            PR["Price and Rate Calculation"]
            BK["Booking (Orchestrator)"]
            PM["Payment"]
            NT["Notification"]
            RR["Review and Recommendation"]
            RP["Reporting"]
        end

        API --> UM
        API --> SF
        API --> BK
        API --> RR
        API --> RP

        SF --> SI
        SF --> PR
        BK --> PR
        BK --> SI
        BK --> PM
        BK --> NT
    end

    LB --> API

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

        subgraph PG["Single PostgreSQL Database"]
            PRIM[("PostgreSQL Primary")]
            REP[("PostgreSQL Read Replica")]
            PRIM -.->|"Replication"| REP
        end
    end

    SF --> REDIS

    UM --> PRIM
    PR --> PRIM
    BK --> PRIM
    PM --> PRIM
    NT --> PRIM
    RR --> PRIM

    UM --> REP
    BK --> REP
    RR --> REP
    RP --> REP

```
