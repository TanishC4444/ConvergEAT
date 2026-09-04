<p align="center">
  <img src="https://img.shields.io/badge/-1B1F21?style=for-the-badge&color=1B1F21" width="60" />
  <img src="https://img.shields.io/badge/-4C5A3A?style=for-the-badge&color=4C5A3A" width="60" />
  <img src="https://img.shields.io/badge/-C65A2E?style=for-the-badge&color=C65A2E" width="60" />
  <img src="https://img.shields.io/badge/-F2E6D8?style=for-the-badge&color=F2E6D8" width="60" />
  <img src="https://img.shields.io/badge/-6B665E?style=for-the-badge&color=6B665E" width="60" />
</p>

<h1 align="center">ConvergEat</h1>
<p align="center"><b>Slopbowl Kitchen</b></p>
<p align="center"><i>Fresh bowls. Bold flavor. Convergent quality.</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-1B1F21?style=flat-square&logo=react&logoColor=C65A2E" />
  <img src="https://img.shields.io/badge/Next.js-1B1F21?style=flat-square&logo=nextdotjs&logoColor=F2E6D8" />
  <img src="https://img.shields.io/badge/NestJS-1B1F21?style=flat-square&logo=nestjs&logoColor=C65A2E" />
  <img src="https://img.shields.io/badge/PostgreSQL-4C5A3A?style=flat-square&logo=postgresql&logoColor=F2E6D8" />
  <img src="https://img.shields.io/badge/Redis-C65A2E?style=flat-square&logo=redis&logoColor=1B1F21" />
  <img src="https://img.shields.io/badge/Stripe-6B665E?style=flat-square&logo=stripe&logoColor=F2E6D8" />
</p>

---

ConvergEat is a fast casual slopbowl restaurant chain. This repo covers the customer app and website, the internal store dashboard, and the shared backend behind both.

## Contents

- [Brand](#brand)
- [Business Structure](#business-structure)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Data Schema](#data-schema)
- [Build Order](#build-order)
- [Quick Reference](#quick-reference)

---

## Brand

| Swatch | Name | Hex | Use |
|---|---|---|---|
| 🟫 | Black | `#1B1F21` | Text, nav, backgrounds |
| 🟩 | Green | `#4C5A3A` | Secondary accents, ops UI |
| 🟧 | Orange | `#C65A2E` | Primary accent, CTAs |
| ⬜ | Cream | `#F2E6D8` | Light backgrounds |
| 🟨 | Taupe | `#6B665E` | Muted text, borders |

Headers run in **Montserrat Bold**, body text in **Inter Regular**. The logo is a triangle mark, black and orange stripes on cream. Tagline: *Fresh bowls. Bold flavor. Convergent quality.*

---

## Business Structure

Three tiers, each owning a different scope of the business.

```mermaid
flowchart TD
    HQ["🏢 HQ<br/>Finance / Treasury<br/>Data Management<br/>Partnerships"]
    REGIONAL["🌎 Regional<br/>Logistics<br/>Laws / Governance<br/>Expansion"]
    STORE["🍜 Individual Store<br/>Workers<br/>Operations<br/>Supply Chain Control"]

    HQ --> REGIONAL --> STORE

    style HQ fill:#1B1F21,stroke:#C65A2E,stroke-width:2px,color:#F2E6D8
    style REGIONAL fill:#4C5A3A,stroke:#C65A2E,stroke-width:2px,color:#F2E6D8
    style STORE fill:#C65A2E,stroke:#1B1F21,stroke-width:2px,color:#1B1F21
```

HQ owns money, data, and partnerships company wide. Regional turns that strategy into local execution: logistics, compliance, new store expansion. Individual Store is where the work happens day to day: staffing, operations, and keeping supply chain moving on the ground.

This hierarchy maps straight onto the role system in auth, see [Step 3](#step-3-auth).

---

## System Architecture

Two user facing sides, Store and Customer, sharing one backend and one database.

```mermaid
flowchart TD
    PLATFORM["ConvergEat Platform<br/>shared backend + database"]

    PLATFORM --> STORE_SIDE["Store"]
    PLATFORM --> CUST_SIDE["Customer"]

    STORE_SIDE --> RECRUIT["Recruit"]
    STORE_SIDE --> SUPPLY["Supply Chain"]
    RECRUIT --> EXT["External / Internal Systems"]
    EXT --> PAYROLL["Payroll"]
    SUPPLY --> COMMS["Comms + GPS Tracking"]

    CUST_SIDE --> APP["App"]
    CUST_SIDE --> WEB["Website"]
    APP --> UI["UI Layer<br/>Menu, Costs, Location/Distance"]
    WEB --> UI
    UI --> AUTH["Login / Auth"]
    AUTH --> POINTS["Points"]
    AUTH --> RES["Reservations"]
    AUTH --> HIST["Order History"]
    AUTH --> EVENTS["Events"]

    style PLATFORM fill:#1B1F21,stroke:#C65A2E,stroke-width:2px,color:#F2E6D8
    style STORE_SIDE fill:#4C5A3A,stroke:#1B1F21,color:#F2E6D8
    style CUST_SIDE fill:#C65A2E,stroke:#1B1F21,color:#1B1F21
    style RECRUIT fill:#F2E6D8,stroke:#4C5A3A,color:#1B1F21
    style SUPPLY fill:#F2E6D8,stroke:#4C5A3A,color:#1B1F21
    style EXT fill:#F2E6D8,stroke:#6B665E,color:#1B1F21
    style PAYROLL fill:#4C5A3A,stroke:#1B1F21,color:#F2E6D8
    style COMMS fill:#4C5A3A,stroke:#1B1F21,color:#F2E6D8
    style APP fill:#F2E6D8,stroke:#C65A2E,color:#1B1F21
    style WEB fill:#F2E6D8,stroke:#C65A2E,color:#1B1F21
    style UI fill:#C65A2E,stroke:#1B1F21,color:#1B1F21
    style AUTH fill:#C65A2E,stroke:#1B1F21,color:#1B1F21
    style POINTS fill:#6B665E,stroke:#1B1F21,color:#F2E6D8
    style RES fill:#6B665E,stroke:#1B1F21,color:#F2E6D8
    style HIST fill:#6B665E,stroke:#1B1F21,color:#F2E6D8
    style EVENTS fill:#6B665E,stroke:#1B1F21,color:#F2E6D8
```

**Store side:** Recruit feeds external and internal hiring systems into Payroll. Supply Chain runs comms and GPS tracking on shipments, shown live on the store dashboard.

**Customer side:** App (React Native) and Website (Next.js) both sit on one shared UI layer, menu, pricing, location and distance. That layer sits on Login/Auth, which opens up points, reservations, order history, and events.

Both sides hit the same backend API and PostgreSQL database. A price change or store closing shows up instantly across app, website, and internal dashboard.

---

## Tech Stack

| Layer | Tool | Why |
|---|---|---|
| Mobile app | ![React Native](https://img.shields.io/badge/React_Native-1B1F21?style=flat-square&logo=react&logoColor=C65A2E) | One codebase for iOS and Android |
| Website | ![Next.js](https://img.shields.io/badge/Next.js-1B1F21?style=flat-square&logo=nextdotjs&logoColor=F2E6D8) | SSR/SSG for fast menu pages and SEO |
| Internal dashboards | ![React](https://img.shields.io/badge/React-1B1F21?style=flat-square&logo=react&logoColor=C65A2E) | Store ops and HQ/Regional rollup views |
| Backend API | ![NestJS](https://img.shields.io/badge/NestJS-1B1F21?style=flat-square&logo=nestjs&logoColor=C65A2E) ![Django](https://img.shields.io/badge/Django_REST-1B1F21?style=flat-square&logo=django&logoColor=F2E6D8) | Domain organized API shared by app, site, dashboards |
| Primary database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4C5A3A?style=flat-square&logo=postgresql&logoColor=F2E6D8) | Relational integrity across store, order, employee data |
| Cache / sessions | ![Redis](https://img.shields.io/badge/Redis-C65A2E?style=flat-square&logo=redis&logoColor=1B1F21) | Sessions, rate limiting, hot path caching |
| Analytics warehouse | ![Snowflake](https://img.shields.io/badge/Snowflake-4C5A3A?style=flat-square&logo=snowflake&logoColor=F2E6D8) ![BigQuery](https://img.shields.io/badge/BigQuery-4C5A3A?style=flat-square&logo=googlebigquery&logoColor=F2E6D8) ![dbt](https://img.shields.io/badge/dbt-4C5A3A?style=flat-square&logo=dbt&logoColor=C65A2E) | Nightly transforms for reporting and forecasting |
| Payments | ![Stripe](https://img.shields.io/badge/Stripe-6B665E?style=flat-square&logo=stripe&logoColor=F2E6D8) | Checkout, saved cards, refunds |
| Maps / GPS | ![Mapbox](https://img.shields.io/badge/Mapbox-6B665E?style=flat-square&logo=mapbox&logoColor=F2E6D8) ![Google Maps](https://img.shields.io/badge/Google_Maps-6B665E?style=flat-square&logo=googlemaps&logoColor=F2E6D8) | Store locator, delivery tracking, distance |
| Infra | ![AWS](https://img.shields.io/badge/AWS-1B1F21?style=flat-square&logo=amazonaws&logoColor=C65A2E) ![Docker](https://img.shields.io/badge/Docker-1B1F21?style=flat-square&logo=docker&logoColor=C65A2E) ![Terraform](https://img.shields.io/badge/Terraform-1B1F21?style=flat-square&logo=terraform&logoColor=C65A2E) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1B1F21?style=flat-square&logo=githubactions&logoColor=C65A2E) ![Sentry](https://img.shields.io/badge/Sentry-1B1F21?style=flat-square&logo=sentry&logoColor=C65A2E) | Hosting, containers, IaC, CI/CD, error monitoring |

---

## Data Schema

Six core tables, each with a primary key and the foreign keys tying them together.

```mermaid
erDiagram
    REGION ||--o{ STORE : has
    STORE ||--o{ EMPLOYEE : employs
    STORE ||--o{ ORDER_TABLE : fulfills
    STORE ||--o{ RESERVATION : hosts
    STORE ||--o{ SUPPLY_SHIPMENT : receives
    CUSTOMER ||--o{ ORDER_TABLE : places
    CUSTOMER ||--o{ RESERVATION : books

    STORE {
        int store_id PK
        int region_id FK
        text name
        text address
        numeric latitude
        numeric longitude
        enum status
    }
    EMPLOYEE {
        int employee_id PK
        int store_id FK
        text name
        enum role
        date hire_date
        enum payroll_status
    }
    CUSTOMER {
        int customer_id PK
        text name
        text email
        int points_balance
        timestamp created_at
    }
    ORDER_TABLE {
        int order_id PK
        int customer_id FK
        int store_id FK
        jsonb items
        numeric total_cost
        enum status
        timestamp created_at
    }
    RESERVATION {
        int reservation_id PK
        int customer_id FK
        int store_id FK
        int party_size
        timestamp reserved_at
        enum status
    }
    SUPPLY_SHIPMENT {
        int shipment_id PK
        int store_id FK
        text supplier_name
        jsonb gps_status
        timestamp expected_at
        timestamp received_at
        enum status
    }
```

---

## Build Order

Build in this order. Each step depends on the one before it.

```mermaid
flowchart LR
    A["1. Database<br/>PostgreSQL + Redis"] --> B["2. Backend API<br/>orders, payroll, supply, customer"]
    B --> C["3. Auth<br/>JWT/OAuth2 + roles"]
    C --> D["4. Store Dashboard"]
    D --> E["5. App + Website<br/>+ Stripe"]
    E --> F["6. Analytics<br/>dbt into warehouse"]
    F --> G["7. Deployment<br/>AWS, Docker, CI/CD"]

    style A fill:#1B1F21,stroke:#C65A2E,color:#F2E6D8
    style B fill:#4C5A3A,stroke:#C65A2E,color:#F2E6D8
    style C fill:#C65A2E,stroke:#1B1F21,color:#1B1F21
    style D fill:#6B665E,stroke:#1B1F21,color:#F2E6D8
    style E fill:#4C5A3A,stroke:#C65A2E,color:#F2E6D8
    style F fill:#6B665E,stroke:#1B1F21,color:#F2E6D8
    style G fill:#1B1F21,stroke:#C65A2E,color:#F2E6D8
```

### 1. Database
PostgreSQL first, Redis alongside it. Every layer above reads or writes to these, so the schema and connection pooling have to exist before any endpoint gets written.

### 2. Backend API
NestJS or Django REST, organized by domain: orders, payroll, supply chain, customer. This needs the database from step 1, since every route is a query or mutation against it. Splitting by domain keeps store side logic separate from customer side logic.

### 3. Auth
JWT/OAuth2 with roles matching the business hierarchy: HQ, Regional, Store, Customer. This wraps the API from step 2, so it can't exist without it. Role based access is what lets an HQ user see company wide finance data while a store worker only sees their own store.

### 4. Store Dashboard
React dashboard for recruiting, GPS tracked supply chain, and payroll. This is a UI layer on top of the secured API from steps 2 and 3, so it needs both in place first.

### 5. App and Website
React Native app and Next.js site, sharing the UI layer and adding Stripe for payments. Same dependency: needs the secured API, plus a stable store and menu schema from step 1, since checkout needs accurate pricing and store data.

### 6. Analytics
Nightly dbt job into Snowflake or BigQuery. There's nothing to analyze until steps 1 through 5 are live and generating real order, payroll, and shipment rows.

### 7. Deployment
AWS, Docker, GitHub Actions, Terraform, Sentry, Datadog. Worth scaffolding early, but it wraps around everything else rather than sitting inside the flow, since every earlier layer needs somewhere to run and a way to catch failures.

---

## Quick Reference

| Layer | Tool |
|---|---|
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4C5A3A?style=flat-square&logo=postgresql&logoColor=F2E6D8) |
| Cache / sessions | ![Redis](https://img.shields.io/badge/Redis-C65A2E?style=flat-square&logo=redis&logoColor=1B1F21) |
| Backend API | ![NestJS](https://img.shields.io/badge/NestJS-1B1F21?style=flat-square&logo=nestjs&logoColor=C65A2E) ![Django](https://img.shields.io/badge/Django_REST-1B1F21?style=flat-square&logo=django&logoColor=F2E6D8) |
| Auth | ![JWT](https://img.shields.io/badge/JWT-1B1F21?style=flat-square&logo=jsonwebtokens&logoColor=C65A2E) OAuth2 |
| Store dashboard | ![React](https://img.shields.io/badge/React-1B1F21?style=flat-square&logo=react&logoColor=C65A2E) |
| Mobile app | ![React Native](https://img.shields.io/badge/React_Native-1B1F21?style=flat-square&logo=react&logoColor=C65A2E) |
| Website | ![Next.js](https://img.shields.io/badge/Next.js-1B1F21?style=flat-square&logo=nextdotjs&logoColor=F2E6D8) |
| Payments | ![Stripe](https://img.shields.io/badge/Stripe-6B665E?style=flat-square&logo=stripe&logoColor=F2E6D8) |
| Maps / GPS | ![Mapbox](https://img.shields.io/badge/Mapbox-6B665E?style=flat-square&logo=mapbox&logoColor=F2E6D8) ![Google Maps](https://img.shields.io/badge/Google_Maps-6B665E?style=flat-square&logo=googlemaps&logoColor=F2E6D8) |
| Analytics transform | ![dbt](https://img.shields.io/badge/dbt-4C5A3A?style=flat-square&logo=dbt&logoColor=C65A2E) |
| Analytics warehouse | ![Snowflake](https://img.shields.io/badge/Snowflake-4C5A3A?style=flat-square&logo=snowflake&logoColor=F2E6D8) ![BigQuery](https://img.shields.io/badge/BigQuery-4C5A3A?style=flat-square&logo=googlebigquery&logoColor=F2E6D8) |
| Hosting | ![AWS](https://img.shields.io/badge/AWS-1B1F21?style=flat-square&logo=amazonaws&logoColor=C65A2E) |
| Containers | ![Docker](https://img.shields.io/badge/Docker-1B1F21?style=flat-square&logo=docker&logoColor=C65A2E) |
| CI/CD | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1B1F21?style=flat-square&logo=githubactions&logoColor=C65A2E) |
| Infra as code | ![Terraform](https://img.shields.io/badge/Terraform-1B1F21?style=flat-square&logo=terraform&logoColor=C65A2E) |
| Error monitoring | ![Sentry](https://img.shields.io/badge/Sentry-1B1F21?style=flat-square&logo=sentry&logoColor=C65A2E) |
| Metrics | ![Datadog](https://img.shields.io/badge/Datadog-1B1F21?style=flat-square&logo=datadog&logoColor=C65A2E) |

---

<p align="center"><b>ConvergEat</b> · Fresh bowls. Bold flavor. Convergent quality.</p>
