# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`getOrders` is the **read API** of the `cb4` system (see the parent `cb4/CLAUDE.md` for the cross-service picture). It is a Kotlin / Spring Boot 3.2 service on JVM 21 that serves `delivery_reports` and `affected_customers` data from the shared RDS MySQL `db_cb4cards`. The Lambda is the only writer of those tables; this service only reads them — except for flipping `whatsapp_sent` on a customer.

## Commands

```bash
# Build (skips tests)
./gradlew build -x test

# Run all tests / a single test class
./gradlew test
./gradlew test --tests "jaycesar.dev.SomeTest"

# Run locally — uses application-local.yml (points at the real RDS host, applies schema.sql)
DB_PASSWORD=yourpassword ./gradlew bootRun --args='--spring.profiles.active=local'

# Build the deployable image (multi-stage; gradle build runs inside the image)
docker build -t getorders-api .
```

There are no tests in the repo yet; the test wiring exists but no test sources.

## Architecture — hexagonal (ports & adapters)

```
core/domain/        pure Kotlin data classes, no framework imports
core/ports/         interfaces: ReportService, CustomerService, ReportRepository, CustomerRepository
application/        port impls: ReportServiceImpl, CustomerServiceImpl  (@Service)
adapters/inbound/   Spring REST controllers (Report, Customer, Health)
adapters/outbound/  *RepositoryImpl (@Component) implement the repo ports, delegating to
                    SpringData*Repository (JPA) + *Entity classes
```

Dependency rule flows inward: controllers → service ports → repository ports → JPA adapters implement those ports. Nothing in `core/` imports Spring or JPA. When adding a feature, add the method to the port interface first, then the impl, then wire the controller — don't let controllers touch JPA repositories directly.

## Database & driver

- Connects to an **existing** RDS MySQL — Terraform here does **not** create the instance. `ddl-auto: none` always; `schema.sql` is applied automatically **only** under the `local` profile.
- Uses the **AWS MySQL JDBC driver** (`software.aws.rds.jdbc.mysql.Driver`), so the URL is `jdbc:mysql:aws://…` not `jdbc:mysql://…` — in `application.yml` and `application-local.yml` both.
- `schema.sql` is the base `CREATE TABLE`s **plus appended `ALTER TABLE`s** (e.g. `affected_customers.carrier`, `delivery_attempted_at`, and `delivery_reports.delivery_date_from/to`). Read the whole file — the entities must match the post-ALTER columns, not just the creates.
- The many JSON columns on `delivery_reports` (`criticalRegions`, `criticalCarriers`, `topFailureReasons`, `operationalPatterns`, `customerRisks`, `fraudIndicators`, `recommendations`, `suggestedActions`) are stored as raw strings on the entity and parsed to `Any?` via Jackson in `ReportRepositoryImpl.parseJson()`. Bad/blank JSON parses to `null`, never throws.

## API surface (port 8080, JSON `snake_case` globally)

| Method | Path | Notes |
|--------|------|-------|
| GET | `/health` | `{"status":"ok"}` — used by the ECS/ALB health check |
| GET | `/reports` | `limit`, `offset`, or `from`+`to` (date-range mode) |
| GET | `/reports/trend` | `limit`, or `from`+`to`; oldest-first for the line chart |
| GET | `/reports/{id}` | full report incl. parsed JSON fields |
| GET | `/reports/{id}/regions` | **computed**: counts `affected_customers` grouped by region, % of `totalDeliveries` |
| GET | `/reports/{id}/carriers` | **computed**: same, grouped by carrier |
| GET | `/reports/{id}/reasons` | returns the report's stored `topFailureReasons` JSON |
| GET | `/reports/{id}/customers` | `page` (1-based), `per_page`, `search`, `region`, `whatsapp_sent` |
| PATCH | `/customers/{id}/whatsapp-sent` | sets `whatsapp_sent=true` + `whatsapp_sent_at=now`, returns `{success, sent_at}` |

Gotchas worth knowing:
- **`regions`/`carriers` are derived, not stored** — they come from grouping `affected_customers`, not from the `criticalRegions`/`criticalCarriers` JSON columns. When `totalDeliveries == 0` they return `[]`.
- **Date filtering**: `from`/`to` take effect only when **both** are present; otherwise `limit`/`offset` paging is used. `parseDateTime` accepts ISO offset (`…Z`/`+00:00`), plain `LocalDateTime`, or bare `LocalDate` (→ start of day) — in that order. It filters on `delivery_date_from`, falling back to `created_at` for trend points.
- `NoSuchElementException` from the service maps to HTTP 404 in the controllers.
- CORS is wide open (`allowedOrigins("*")`) in `CorsConfig`.

## Infrastructure (`infra/terraform/`)

Deploys to **ECS Fargate** behind **API Gateway v2** (HTTP API + VPC Link). The container gets `DB_HOST` and `DB_PASSWORD` as env vars. Variables (`db_host`, `db_password`, `ecr_account_id`) have defaults baked into `variables.tf`. `rds.tf` references the pre-existing DB — it does not provision RDS. Note `terraform.tfstate*` are present in this dir; treat them as local state, don't commit secrets through them.
