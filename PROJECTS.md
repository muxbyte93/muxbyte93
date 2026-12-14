# Selected projects

A short technical guide to the portfolio. Diagrams describe the checked-in source layout, not a live production deployment.

## Go backend services

### Gophermart

[Repository](https://github.com/muxbyte93/gophermart) · [Specification](https://github.com/muxbyte93/gophermart/blob/master/SPECIFICATION.md)

Order handling, user accounts and loyalty point accounting. The implementation separates controllers, authorization, accrual services, storage and worker-pool logic.

~~~mermaid
flowchart LR
    Client --> HTTP[HTTP controllers]
    HTTP --> Auth[JWT authorization]
    HTTP --> Storage[Storage]
    HTTP --> Workers[Worker pool]
    Workers --> Accrual[Accrual service]
    Storage --> DB[(PostgreSQL)]
~~~

### TimeTracker

[Repository](https://github.com/muxbyte93/timetracker)

User and task management with a time-tracking API, PostgreSQL migrations, an external API adapter and an included Postman collection.

~~~mermaid
flowchart LR
    Client --> API[REST API]
    API --> Tasks[Task and user logic]
    Tasks --> Storage[Storage]
    Storage --> DB[(PostgreSQL)]
    Tasks --> External[External API adapter]
~~~

### Price Analyzer

[Repository](https://github.com/muxbyte93/priceanalyzer)

Price-data import/export service. The source includes REST controllers, archive utilities, database storage, sample data and SQL migrations.

~~~mermaid
flowchart LR
    Client --> API[REST API]
    API --> Archive[Archive utilities]
    API --> Store[Storage]
    Store --> DB[(PostgreSQL)]
~~~

## Delivery and infrastructure

### Momo Store

[Repository](https://github.com/muxbyte93/cloud-services-engineer-docker-project-sem2-main)

Go API and Vue frontend, container build definitions and an Nginx reverse proxy. The original deployment workflow is preserved.

~~~mermaid
flowchart LR
    Browser --> Nginx
    Nginx --> Frontend[Vue frontend]
    Nginx --> Backend[Go API]
~~~

### Database Operations

[Repository](https://github.com/muxbyte93/cloud-services-engineer-dbops-project-main)

Flyway migrations for schema changes, initial data and indexes, orchestrated with Docker Compose.

### Kittygram

[Repository](https://github.com/muxbyte93/kittygram)

Containerized application coursework with a Django backend, frontend, Nginx and automated test/deployment configuration.

## Go / Backend — additional projects

### GophKeeper

GophKeeper — [Client](https://github.com/muxbyte93/gophkeeper-client) / [Server](https://github.com/muxbyte93/gophkeeper-server)

Educational password-manager client and server: local storage, encryption and synchronization.

~~~mermaid
flowchart LR
    CLI[CLI client] --> Local[(SQLite)]
    CLI --> Crypt[Encryption]
    CLI --> Sync[HTTP synchronization]
    Sync --> Server[Go server]
    Server --> DB[(PostgreSQL)]
~~~

### TinyURL

[Repository](https://github.com/muxbyte93/tinyurl)

URL shortening service with HTTP and gRPC interfaces, storage and middleware.

~~~mermaid
flowchart LR
    Client --> HTTP[HTTP API]
    Client --> RPC[gRPC API]
    HTTP --> Store[Storage layer]
    RPC --> Store
    Store --> DB[(PostgreSQL)]
~~~


## DevOps / Delivery — additional projects

### Sausage Store / Helm

[Repository](https://github.com/muxbyte93/cloud-services-engineer-sausage-store-project-sem2)

Multi-service application with Helm charts, Kubernetes Secret references and CI/CD configuration.

~~~mermaid
flowchart LR
    Browser --> Frontend[Frontend]
    Frontend --> Backend[Java backend]
    Backend --> Report[Go reporting]
    Secrets[Kubernetes Secrets] --> Backend
    Secrets --> Report
    Secrets --> Databases[(Databases)]
~~~


## DevSecOps / Thesis research — additional projects

### Kubernetes Secret Management

[Repository](https://github.com/muxbyte93/vkr-secrets-stands)

Master’s thesis research: Vault, Sealed Secrets, SOPS and ESO + Lockbox; local/cloud pilots and reproducible measurements.

~~~mermaid
flowchart LR
    Research[Thesis experiments] --> SOPS[SOPS]
    Research --> Sealed[Sealed Secrets]
    Research --> ESO[External Secrets]
    Research --> Vault[Vault]
    Research --> Lockbox[Cloud Lockbox]
    SOPS --> Evidence[Recorded evidence and timing]
    Sealed --> Evidence
    ESO --> Evidence
    Vault --> Evidence
    Lockbox --> Evidence
~~~


## Frontend / Fullstack — additional projects

### Marvel frontend

[Repository](https://github.com/muxbyte93/petr_marvel_front)

React demo with local character and comic data, search, pagination and detail pages.

~~~mermaid
flowchart LR
    UI[React views] --> Service[Service hook]
    Service --> Local[Local JSON demo]
    Service -. optional .-> API[Historical API]
~~~

### Portfolio

Portfolio — [Client](https://github.com/muxbyte93/portfolio_client) / [Server](https://github.com/muxbyte93/portfolio_server)

Personal portfolio frontend and Go server, with MongoDB and reverse-proxy configuration.

~~~mermaid
flowchart LR
    Browser --> Nginx[Nginx]
    Nginx --> Go[Go server]
    Go --> Static[React static assets]
    Go --> Mongo[(MongoDB)]
~~~

## Verification record

| Project | Last reviewed status |
| --- | --- |
| GophKeeper | Client/server builds and selected client/server tests passed locally after correcting a test fixture. Educational implementation, not a production password vault. |
| TinyURL | Application build and selected tests passed; the old standalone static analyzer is incompatible with the reviewed Go version. |
| Gophermart | Local Go build passed; external course checks were not run. |
| TimeTracker | Build and both controller tests passed locally after supplying the missing test callback. |
| Price Analyzer | Application entrypoint builds; the empty root main package prevents a full go build ./... run. |
| Momo Store | Go backend build and in-memory API test passed locally. Legacy Vue/Webpack frontend build failed on modern Node/OpenSSL; CI covers backend only. |
| Database Operations | Four migration files reviewed; dedicated CI exercises the SQL on a disposable PostgreSQL 16 service. Local VM did not run PostgreSQL. |
| Kittygram | Python source syntax, frontend tests and production frontend build passed locally; full backend runtime and deployment not retested. |
| Sausage Store / Helm | Helm lint/template, Go report build and selected health test passed locally. Java/Angular and live deployment not covered. |
| Kubernetes Secret Management | Recorded thesis results and charts reproduced offline. Historical live experiments were not rerun. |
| Marvel frontend | Four automated demo tests, production build and four real browser UI states verified locally. Live API not tested. |
| Portfolio | Go server and Webpack client builds passed locally. The older backend version is not a running demo; current static portfolio is separate. |

## Automated checks

The new Portfolio CI workflows run on GitHub-hosted runners and check the reviewed scope above. Links to current runs are in each repository’s README. Local checks and GitHub Actions status are distinct; successful local tests do not guarantee a green hosted run.

## Notes on running projects

Review dependencies, local configuration and historical workflows before executing them. Keep real credentials out of Git. These checks cover specific reviewed versions, not production readiness or live deployment.
