# owner-service

Manages pet owners, their pets, and medical visit records.

**Port:** 8081
**Base package:** `org.springframework.samples.petclinic.owner.service`

## Components
- Controllers: OwnerController, PetController, VisitController
- Services: None
- Entities: Owner, Pet, PetType, Visit
- Repositories: None

## Build & Run
```bash
mvn clean package -DskipTests
java -jar target/owner-service-1.0.0-SNAPSHOT.jar
```