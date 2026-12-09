# System Architecture

## High-level component view

```mermaid
flowchart TD
    Client[API Client / Postman / Swagger UI]
    Auth[AuthController]
    Student[StudentController]
    AuthService[AuthService]
    StudentService[StudentService]
    Jwt[JwtService]
    Encoder[PasswordEncoder / BCrypt]
    UserRepo[UserRepository]
    StudentRepo[StudentRepository]
    DB[(MySQL Database)]

    Client --> Auth
    Client --> Student
    Auth --> AuthService
    AuthService --> Jwt
    AuthService --> Encoder
    AuthService --> UserRepo
    Student --> StudentService
    StudentService --> StudentRepo
    UserRepo --> DB
    StudentRepo --> DB
```

## Package responsibilities

| Package | Responsibility |
|---|---|
| `config` | Security, password encoder and JWT service configuration |
| `controller` | REST API endpoints |
| `dto` | Authentication request objects |
| `entity` | JPA entities |
| `exception` | Custom and global exception handling |
| `repository` | Spring Data JPA repositories |
| `service` | Application/business logic |

## Data model (conceptual)

- **Student** — student information managed by CRUD operations.
- **User** — username, encoded password and role used by the registration/login flow.

The exact columns, constraints and relationships should be taken from the current entity classes and database schema. No additional relationships are assumed here.

## Authentication sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant AC as AuthController
    participant AS as AuthService
    participant DB as UserRepository / MySQL
    participant PE as PasswordEncoder
    participant JWT as JwtService

    C->>AC: POST /auth/register or /auth/login
    AC->>AS: Forward request DTO
    alt Registration
        AS->>DB: Find username
        AS->>PE: Hash password
        AS->>DB: Save user
        AS-->>C: Registration result
    else Login
        AS->>DB: Find username
        AS->>PE: Verify password hash
        AS->>JWT: Generate token
        JWT-->>C: JWT string
    end
```

## Security status

JWT creation on successful login is implemented. A request filter that validates incoming bearer tokens and protects student routes is not yet implemented in the supplied source snapshot. Do not treat token generation alone as complete endpoint authorization.
