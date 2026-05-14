# system-service

Handles global error handling, health checks, and landing page routing.

**Port:** 8083
**Base package:** `org.springframework.samples.petclinic.system.service`

## Components
- Controllers: CrashController, WelcomeController
- Services: None
- Entities: None
- Repositories: None

## Build & Run
```bash
mvn clean package -DskipTests
java -jar target/system-service-1.0.0-SNAPSHOT.jar
```