# jparym — Payment Processing Microservices (Spring Boot 4)

This workspace contains a simple **payment processing architecture** built with **Spring Boot 4**, showing:

- API Gateway (authentication, logging, tracing)
- Circuit breaker pattern (Resilience4j via Spring Cloud CircuitBreaker)
- Retry pattern (Spring Retry)
- Saga pattern (Order → Payment → Order state updates)
- Kafka for eventing + notifications
- H2 DB per service with `script.sql` (tables + dummy data)

## Services (5)

- `api-gateway` (port **8080**)
- `auth-service` (port **8081**)
- `order-service` (port **8082**)
- `payment-service` (port **8083**)
- `notification-service` (port **8085**)

Shared module:

- `common` (shared Kafka topic names + event DTOs)

## Kafka Topics

- `order-events`
- `payment-succeeded-events`
- `payment-failed-events`

## How to run (Windows)

### 1) Start Kafka (+ Zipkin optional)

If you have Docker:

```bash
docker compose up -d
```

Kafka will be available at `localhost:9092`. Zipkin UI: `http://localhost:9411`.

### 2) Build

```bash
./mvnw -DskipTests package
```

### 3) Start services

```bash
java -jar auth-service/target/auth-service-0.0.1-SNAPSHOT.jar
java -jar order-service/target/order-service-0.0.1-SNAPSHOT.jar
java -jar payment-service/target/payment-service-0.0.1-SNAPSHOT.jar
java -jar notification-service/target/notification-service-0.0.1-SNAPSHOT.jar
java -jar api-gateway/target/api-gateway-0.0.1-SNAPSHOT.jar
```

## Quick test flow

### 1) Login (via gateway)

`POST http://localhost:8080/auth/login`

Body:

```json
{ "username": "alice", "password": "password" }
```

### 2) Create an order (via gateway)

`POST http://localhost:8080/orders`

Body:

```json
{ "customerId": 1001, "amount": 12.34, "currency": "USD" }
```

This emits an `order-events` Kafka message. `payment-service` consumes it and publishes either
`payment-succeeded-events` or `payment-failed-events`. `order-service` consumes those events to set order status to
`CONFIRMED` or `CANCELLED`. `notification-service` consumes the events and stores a notification record.

## Databases

Each service uses an in-memory H2 database initialized from `src/main/resources/script.sql`.

