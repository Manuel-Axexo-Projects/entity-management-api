# entity-management-api

A backend service for managing entities, built with **Java 21** and **Spring Boot 3.3**.

This project provides a clean, scalable foundation for CRUD operations and future entity-related features exposed through a REST API.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Technologies Used](#technologies-used)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Environment Configuration](#environment-configuration)
- [Project Structure](#project-structure)
- [API Information](#api-information)
- [Future Improvements](#future-improvements)
- [Contribution Guidelines](#contribution-guidelines)

---

## Project Overview

`entity-management-api` is a Spring Boot REST API designed to manage entities in a structured, maintainable way. It serves as the base for upcoming features such as authentication, persistence layers, validation, and integration with other services in the Axexo ecosystem.

Goals:

- Provide a clean and scalable architecture from day one.
- Establish conventions for future contributors.
- Serve as a reference implementation for other Axexo backend projects.

---

## Technologies Used

- **Language:** Java 21
- **Framework:** Spring Boot 3.3
- **Build Tool:** Gradle (Gradle Wrapper included)
- **Testing:** JUnit 5, Spring Boot Test
- **Version Control:** Git / GitHub

---

## Requirements

Before running the project locally, make sure you have installed:

- [JDK 21](https://adoptium.net/) or higher
- [Git](https://git-scm.com/)
- A Gradle-compatible IDE (IntelliJ IDEA, VS Code, or Eclipse) — *optional but recommended*

> The Gradle Wrapper (`./gradlew`) is included, so a separate Gradle installation is **not** required.

---

## Installation

Clone the repository and move into the project directory:

```bash
git clone https://github.com/Manuel-Axexo-Projects/entity-management-api.git
cd entity-management-api
```

Build the project to download dependencies:

```bash
./gradlew build
```

On Windows:

```powershell
.\gradlew.bat build
```

---

## Running the Application

Start the application using the Gradle Wrapper:

```bash
./gradlew bootRun
```

By default, the application starts on:

```
http://localhost:8080
```

To run the packaged JAR:

```bash
./gradlew bootJar
java -jar build/libs/entity-management-api-0.0.1-SNAPSHOT.jar
```

To run the tests:

```bash
./gradlew test
```

---

## Environment Configuration

Application configuration lives in `src/main/resources/application.yml` (or `application.properties`).

Recommended approach for environment-specific settings:

- `application.yml` — shared defaults
- `application-dev.yml` — local development
- `application-prod.yml` — production

Activate a profile with:

```bash
./gradlew bootRun --args='--spring.profiles.active=dev'
```

Sensitive values (DB credentials, API keys, secrets) **must not** be committed. Use environment variables or a local `.env` / external secrets manager.

Example variables (placeholders for future use):

```bash
SPRING_PROFILES_ACTIVE=dev
SERVER_PORT=8080
DB_URL=jdbc:postgresql://localhost:5432/entity_management
DB_USERNAME=postgres
DB_PASSWORD=changeme
```

---

## Project Structure

Proposed initial structure (subject to evolve as features are added):

```
entity-management-api/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
├── README.md
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/axexo/entitymanagement/
    │   │       ├── EntityManagementApiApplication.java
    │   │       ├── config/        # Application configuration
    │   │       ├── controller/    # REST controllers
    │   │       ├── service/       # Business logic
    │   │       ├── repository/    # Data access layer
    │   │       ├── model/         # Domain entities
    │   │       └── dto/           # Data transfer objects
    │   └── resources/
    │       ├── application.yml
    │       └── static/
    └── test/
        └── java/
            └── com/axexo/entitymanagement/
```

---

## API Information

> Detailed API documentation will be added as endpoints are implemented.

Planned baseline:

- **Base URL (local):** `http://localhost:8080/api/v1`
- **Format:** JSON
- **Documentation:** OpenAPI / Swagger UI (planned at `/swagger-ui.html`)
- **Health check:** Spring Boot Actuator at `/actuator/health` (planned)

A full reference of endpoints, request/response schemas, and authentication will live here once implemented.

---

## Future Improvements

Tracked roadmap items for upcoming iterations:

- [ ] Persistence layer with Spring Data JPA + PostgreSQL
- [ ] Database migrations with Flyway or Liquibase
- [ ] DTO mapping with MapStruct
- [ ] Input validation with Jakarta Validation
- [ ] Authentication & authorization (Spring Security + JWT)
- [ ] OpenAPI / Swagger documentation
- [ ] Centralized exception handling
- [ ] Logging strategy (structured logs)
- [ ] CI/CD pipeline (GitHub Actions)
- [ ] Containerization with Docker
- [ ] Integration tests with Testcontainers

---

## Contribution Guidelines

Contributions are welcome. Please follow these conventions:

### Branching

- `main` — stable, deployable code.
- `feature/<short-description>` — new features.
- `fix/<short-description>` — bug fixes.
- `docs/<short-description>` — documentation-only changes.

### Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add entity creation endpoint
fix: handle null id in entity lookup
docs: update README with setup instructions
```

### Pull Requests

1. Fork the repo or create a feature branch.
2. Make sure `./gradlew build` passes locally.
3. Open a Pull Request against `main`.
4. Link any related issue (e.g., `Closes #2`).
5. Request at least one review before merging.

### Code Style

- Follow standard Java conventions.
- Keep methods small and focused.
- Add unit tests for new logic.
- Document public classes and methods with Javadoc when appropriate.

---

*Maintained by [Manuel-Axexo-Projects](https://github.com/Manuel-Axexo-Projects).*
