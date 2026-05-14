# 61eac925-6a81-4eb5-ab8d-460733e55421 — Microservices

This project was automatically decomposed from a monolithic application into independent microservices.

## Architecture

| Service | Port | Database | Description |
|---------|------|----------|-------------|
| api-gateway | 8080 | — | Spring Cloud Gateway with Eureka discovery |
| owner-service | 8081 | PostgreSQL | Manages pet owners, their pets, and medical visit records. |
| vet-service | 8082 | PostgreSQL | Manages veterinarian profiles and their medical specialties. |
| system-service | 8083 | — | Handles global error handling, health checks, and landing page routing. |

## Quick Start

```bash
# Start all services with Docker Compose
docker-compose up --build

# Or build individually
cd <service-name>
mvn clean package -DskipTests
java -jar target/<service-name>-1.0.0-SNAPSHOT.jar
```

## Service Discovery

Eureka dashboard: http://localhost:8761

## API Gateway

All services are accessible through the API Gateway at http://localhost:8080
