# Project Approach

## 1. Objective

Build a backend REST API for managing student records. The application uses Spring Boot, Spring Data JPA, and MySQL for persistence, with validation and centralized exception handling around the API.

## 2. Technology choices

- **Java 17 and Spring Boot 3:** application platform.
- **Spring Web:** REST controllers and HTTP request handling.
- **Spring Data JPA / Hibernate:** persistence and repository abstraction.
- **MySQL:** relational database.
- **Jakarta Validation:** request validation.
- **Spring Security and BCrypt:** password hashing support.
- **JJWT:** JWT creation for successful logins.
- **Springdoc OpenAPI:** interactive API documentation.
- **Maven:** dependency and build management.

## 3. Layered implementation

The codebase is organized into these responsibilities:

1. **Controller layer** — receives HTTP requests and returns responses.
2. **Service layer** — contains application operations and business logic.
3. **Repository layer** — communicates with the database through Spring Data JPA.
4. **Entity layer** — represents persisted Student and User records.
5. **DTO layer** — carries registration and login request data.
6. **Configuration layer** — configures password encoding, security and JWT token creation.
7. **Exception layer** — handles application errors centrally.

## 4. Student management workflow

1. A client sends a student-management request.
2. The controller receives the request.
3. The service performs the requested operation.
4. The repository reads or writes the student record in MySQL.
5. The API returns the result or a handled error response.

## 5. Authentication workflow currently implemented

1. A user submits registration details.
2. The service checks whether the username already exists.
3. The password is hashed using the configured PasswordEncoder (BCrypt).
4. The user record is saved.
5. During login, the submitted password is checked against the stored hash.
6. On successful login, the JWT service creates and returns a token.

**Implementation boundary:** the current SecurityConfig permits the authentication and Swagger routes. The project still needs a JWT request filter and explicit route authorization before student endpoints can be described as protected by JWT. Role-based access control also remains future work.

## 6. Configuration and secrets

Database credentials and the JWT signing key are read from environment variables. Keep real values out of source control. Use a newly generated JWT secret and rotate any database password or signing key that was previously committed publicly.

## 7. Validation and testing

The project includes a Spring Boot application context test. Add focused unit and integration tests for CRUD operations, search, pagination, validation failures, registration, login, invalid credentials, and token verification as the project grows.

## 8. Future improvements

- JWT authentication filter and protected student routes
- Role-based authorization
- More unit and integration tests
- Docker packaging
- Frontend integration
- Deployment and CI workflow
