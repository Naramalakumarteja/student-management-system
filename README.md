# Student Management System

A Java 17 and Spring Boot REST API for managing student records with MySQL persistence, validation, centralized exception handling, API documentation, and a basic registration/login flow that issues JWTs.

## Features in the supplied codebase

- Student CRUD operations
- Search students by name and department
- Pagination and sorting
- Request validation
- Global exception handling
- Swagger / OpenAPI documentation
- User registration
- Password hashing using BCrypt
- Login with JWT token generation
- MySQL database integration

> **Security status:** JWT token generation is implemented, but a JWT request filter and protection of student endpoints are not yet implemented in this project snapshot. Do not treat the student endpoints as JWT-protected yet. Role-based authorization is also pending.

## Technology stack

- Java 17
- Spring Boot 3
- Spring Web
- Spring Data JPA / Hibernate
- Spring Security
- MySQL
- JJWT
- Jakarta Validation
- Springdoc OpenAPI / Swagger UI
- Maven

## Project structure

```text
src/main/java/com/teja/sms/
├── config/       # Security, password encoder, JWT service
├── controller/   # REST controllers
├── dto/          # Login and registration request DTOs
├── entity/       # Student and User entities
├── exception/    # Custom and global exception handling
├── repository/   # Spring Data JPA repositories
└── service/      # Application logic
```

Additional documentation:
- [Project approach](docs/PROJECT_APPROACH.md)
- [Architecture](docs/ARCHITECTURE.md)

## API endpoints

### Authentication
- `POST /auth/register`
- `POST /auth/login`

### Student management
- `GET /students`
- `GET /students/{id}`
- `POST /students`
- `PUT /students/{id}`
- `DELETE /students/{id}`

### Search and pagination
- `GET /students/search/name?name=Teja`
- `GET /students/search/department?department=CSE`
- `GET /students/search/department/paginated?department=CSE&page=0&size=5`
- `GET /students/paginated?page=0&size=5&sortBy=name`

Check the controller source for the exact request and response formats supported by each endpoint.

## Run locally

### Requirements
- JDK 17
- MySQL
- Maven, or the Maven wrapper included in the repository

### 1. Create the database

Create a MySQL database named `student_management`.

### 2. Configure environment variables

The application reads its database credentials and JWT signing key from environment variables. Set the following in your terminal or IntelliJ Run Configuration:

| Variable | Purpose |
|---|---|
| `DB_URL` | Optional JDBC URL; defaults to the local `student_management` database |
| `DB_USERNAME` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `JWT_SECRET` | Base64-encoded random signing key (at least 32 bytes) |

Generate a fresh JWT secret with:

```bash
openssl rand -base64 32
```

On Windows PowerShell:

```powershell
$b = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Fill($b)
[Convert]::ToBase64String($b)
```

An example variable file is available at [.env.example](.env.example). Spring Boot does not automatically load a plain `.env` file by default; set the values in your shell or IDE run configuration. Never commit real secrets.

### 3. Run the application

Windows:

```powershell
mvnw.cmd spring-boot:run
```

Linux / macOS:

```bash
./mvnw spring-boot:run
```

Or run `StudentManagementSystemApplication` from IntelliJ IDEA.

### 4. Open Swagger UI

`http://localhost:8080/swagger-ui/index.html`

## Database

The configured database name is `student_management`. Hibernate is configured with `ddl-auto=update` in the supplied application properties.

## Images and screenshots

The project archive supplied for this repository update did not contain screenshots, UI images, or architecture image files. Architecture diagrams are documented in Mermaid format under [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Add genuine project screenshots to a `docs/images/` folder when available.

## Roadmap

- JWT bearer-token request filter
- Protect student endpoints with authentication
- Role-based authorization (ADMIN / USER)
- Unit and integration tests
- Docker support
- Frontend integration
- Deployment

## Author

Naramala Kumarteja

[LinkedIn](https://www.linkedin.com/in/naramalakumarteja)
