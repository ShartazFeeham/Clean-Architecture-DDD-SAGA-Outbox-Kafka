# Clean Architecture: DDD, SAGA, Outbox, Kafka, CQRS & K8s

A multi-service Java 21 / Spring Boot project demonstrating enterprise backend patterns in a food-ordering style domain: **Clean Architecture**, **Domain-Driven Design**, the **SAGA** orchestration pattern for distributed transactions, the **Transactional Outbox** pattern with **Kafka** for reliable event publishing, **CQRS**-style service separation, and **Kubernetes** deployment.

## Services
| Service | Responsibility |
|---------|---------------|
| `order-service` | Order lifecycle: creation, saga initiation, JPA persistence, Kafka event publishing via outbox |
| `restaurant-service` | Restaurant-side saga participant handling order events |
| `payment-service` | Payment processing leg of the saga |
| `common-module` | Shared domain/build contracts used by all services |
| `infra` | Docker Compose environment (Kafka, databases), design diagrams, and sample requests |

## Architecture Highlights
- **Clean Architecture** layering per service (domain / application / infrastructure)
- **SAGA** choreography across order → restaurant → payment with compensating flows
- **Transactional Outbox** to guarantee atomicity between state changes and Kafka publishes
- **CQRS** separation between command and query paths
- **Kubernetes** (K8s) deployment manifests/infrastructure under `infra`

## Tech Stack
- Java 21, Spring Boot 3.5 (Web, Data JPA, AOP, Validation)
- Spring Kafka, Lombok
- Gradle multi-module build
- Docker Compose, Kubernetes

## Getting Started
Prerequisites: Java 21, Docker.

```bash
# Start infrastructure (Kafka, databases, etc.)
docker compose -f infra/docker-compose.yml up -d

# Build all modules
./gradlew build

# Run a service
./gradlew :order-service:bootRun
```

Sample API requests live in `infra/request`, and design diagrams in `infra/design`.

<!-- sync-marker-1 -->
