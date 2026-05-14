# vet-service

Manages veterinarian profiles and their medical specialties.

**Port:** 8082
**Base package:** `org.springframework.samples.petclinic.vet.service`

## Components
- Controllers: VetController
- Services: None
- Entities: Specialty, Vet
- Repositories: None

## Build & Run
```bash
mvn clean package -DskipTests
java -jar target/vet-service-1.0.0-SNAPSHOT.jar
```