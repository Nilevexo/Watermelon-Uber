# Watermelon-Uber
# 21-Watermelon-Seed-Uber

Sign in

Sign in screen: the Watermelon Ride logo, the heading "Where are you going today?", a phone number field, a Continue button, a Continue with email option and a terms note, on a cream background

Phone number or email login. Calls user-service through api-gateway.

<img width="217" height="467" alt="image" src="https://github.com/user-attachments/assets/d24aa453-0e14-4b9e-b4ec-2f1c9ae9cca8" />





Request a ride

Request a ride screen: a map with a dotted route from pickup to destination, a search bar showing Praterstern 3, and a bottom sheet with Watermelon Go (€9.40) selected, Watermelon XL (€14.80), a Visa card and a Request Watermelon Go button

A map with pickup and destination, a choice between Watermelon Go and Watermelon XL with prices, and the payment method. Pickup comes from location-service, ride creation goes to ride-service, and payment-service holds the fare.

<img width="217" height="467" alt="image" src="https://github.com/user-attachments/assets/21551e9d-20ad-4a6f-8845-a45c0e654b6e" />





Ride tracking

Ride tracking screen: a map with the driver's car and a dotted route, a banner reading "Trip to Praterstern 3", and a bottom sheet showing "Arriving in 3 min", driver Sami A. in a Toyota Aygo, Call, Message and Share buttons, and the fare

Driver ETA, driver and car details, and call, message and share buttons. Driver position comes from location-service, and status changes come from ride-service.

<img width="217" height="467" alt="image" src="https://github.com/user-attachments/assets/0e33f125-ebea-4169-99a2-28ecbcf3be9c" />





Driver app

Driver app screen: a map with an Online status, today's earnings of €48.20 over 6 trips, and a new ride offer from Stephansplatz 1 to Praterstern 3 for €9.40 with Decline and Accept buttons

An online toggle, today's earnings, and an incoming ride request with accept and decline. driver-service holds availability and profile, and ride-service sends the ride offers.

The service links are inferred from docker-compose.yaml, not from the service code, so check them before building against them.
A microservices-based ride-hailing backend inspired by Uber. The system is split into independent services for users, drivers, rides, location tracking, and payments, fronted by an API gateway, and run together with Docker Compose.

> **Note:** This README was written from the repository's `docker-compose.yaml` and top-level file listing. Details about individual services' source code, build tooling, and the VPS test guide should be checked against those files before relying on them.

<img width="217" height="467" alt="image" src="https://github.com/user-attachments/assets/afe2681d-133a-4f79-b5af-dc5ea8c22e8c" />






<img width="1200" height="657" alt="image" src="https://github.com/user-attachments/assets/c4e41439-3d89-4f7e-b2fc-fb3423741db8" />




## Architecture

All client traffic enters through the **API gateway**, which routes requests to the backend services and validates JWTs.

| Component | Host port | Purpose |
|---|---|---|
| `api-gateway` | 8080 | Single entry point; routes to backend services |
| `user-service` | 8081 | User accounts and authentication |
| `driver-service` | 8082 | Driver profiles and status |
| `ride-service` | 8083 | Ride requests and lifecycle |
| `location-service` | 8084 | Location tracking |
| `payment-service` | 8085 | Payments for rides |

Services communicate over HTTP (Feign clients in `ride-service`) and asynchronously over RabbitMQ, which is used for an event-driven saga between services.

### Data stores

| Store | Host port | Used by |
|---|---|---|
| PostgreSQL (`postgres`) | 5432 | Shared legacy database for several services |
| PostgreSQL (`user-postgres`) | 5433 | `user-service` |
| PostgreSQL (`ride-postgres`) | 5436 | `ride-service` (isolated) |
| PostgreSQL (`payment-postgres`) | 5437 | `payment-service` (isolated) |
| MongoDB | 27017 | Shared by user, driver, ride, and payment services |
| Redis | 6379 | Caching in several services (`maxmemory 256mb`, LRU eviction) |
| Elasticsearch 9.0.3 | 9200 | Used by `driver-service` for search |
| Neo4j | 7474, 7687 | Graph data used by `ride-service` |
| Cassandra 4.1 | 9042 | Location data used by `location-service` |
| RabbitMQ 3.13 | 5672, 15672 | Messaging; management UI on 15672 |

## Repository layout

```
.
├── api-gateway/          # Entry point and routing
├── user-service/         # Users and auth
├── driver-service/       # Drivers
├── ride-service/         # Rides
├── location-service/     # Location tracking
├── payment-service/      # Payments
├── mock-ride-service/    # Mock ride service (used by a commented-out compose entry)
├── contracts/            # Shared API contracts
├── k8s/                  # Kubernetes manifests
├── docker/               # Docker-related files
├── m2-tests-repo/        # Test repository (also provided as m2-tests-repo.zip)
├── docker-compose.yaml   # Runs the full stack locally
├── pom.xml               # Maven project file
├── team.json             # Team information
└── VPS-TEST-GUIDE.md     # Guide for testing on a VPS
```

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- Enough memory to run all containers at once. Elasticsearch, Neo4j, Cassandra, and the Java services each reserve a sizeable heap.

## Getting started

Clone the repository and start the stack:

```bash
git clone https://github.com/Seif-waell/21-Watermelon-Seed-Uber.git
cd 21-Watermelon-Seed-Uber
docker compose up --build
```

Services can take a few minutes to become healthy. Several containers have long `start_period` values in their health checks, and services wait for their dependencies to report healthy before starting.

To stop the stack:

```bash
docker compose down
```

To also remove stored data volumes:

```bash
docker compose down -v
```

## Accessing the services

- API gateway: `http://localhost:8080`
- RabbitMQ management UI: `http://localhost:15672` (login `guest` / `guest`)
- Neo4j browser: `http://localhost:7474` (login `neo4j` / `neo4jpass`)
- Elasticsearch: `http://localhost:9200`

## Configuration

Configuration is currently set directly in `docker-compose.yaml` through environment variables. The main ones are:

- `JWT_SECRET`: shared secret used to sign and verify tokens across services
- `JWT_EXPIRATION`: token lifetime in milliseconds (`86400000`, i.e. 24 hours)
- `SPRING_DATASOURCE_URL`, `SPRING_DATA_MONGODB_URI`, `SPRING_DATA_REDIS_HOST`, and similar: connection settings for each service's data stores
- `FEIGN_*_SERVICE_URL`: internal service URLs used by `ride-service`

> **Security warning:** The compose file contains hardcoded credentials and a JWT secret. These are fine for local development but must not be used in any shared or production environment. Move them to a `.env` file or a secrets manager before deploying anywhere.

## Testing

See [`VPS-TEST-GUIDE.md`](VPS-TEST-GUIDE.md) for the testing steps used on the VPS. The `m2-tests-repo` directory holds the test suite for this milestone.

## Known issues and notes

- The compose file has a mix of shared and isolated databases. `user-service`, `driver-service`, `location-service`, and `payment-service` point to different PostgreSQL instances in some places, and several comments mark these as in-progress migrations.
- `ride-service` has a commented-out entry for `mock-ride-service`. Uncomment it to run the mock instead of the real service.
- The `rabbitmq` service is defined further down in the file than the services that depend on it. Compose handles this, but it is worth knowing when editing the file.

