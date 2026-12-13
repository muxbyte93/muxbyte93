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

## Notes on running projects

Read the original repository instructions and review its dependencies, local configuration and historical workflows before executing them. No live deployment, production readiness or test coverage is asserted here.
