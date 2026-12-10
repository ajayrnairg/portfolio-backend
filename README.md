# Developer Portfolio — Backend API

A production-ready **Spring Boot 4** REST API powering the [Developer Portfolio Frontend](https://github.com/ajayrnairg/dev-portfolio). Built with **Java 25**, **PostgreSQL (NeonDB)**, **Flyway**, and **JWT** authentication, containerized with Docker and deployed on Render.

---

## Key Features

- **Public Portfolio API**: Serves hero profile data, about section (skills, experience, awards, certifications), and featured engineering projects.
- **JWT Stateless Authentication**: Spring Security filter chain with `BCryptPasswordEncoder` and HMAC-SHA256 JWT tokens (`jjwt`).
- **Protected Admin Endpoints**: Full CRUD management under `/api/v1/admin/**` restricted to `ROLE_ADMIN`.
- **Contact Form with Rate Limiting & Discord Alerts**: Persists inquiries to PostgreSQL, enforces per-IP rate limiting (`3` requests/day via Bucket4j), and dispatches async rich embed notifications to Discord (`@Async`).
- **Resume Download Tracking**: Logs download metadata (IP & user agent) before redirecting to the hosted Cloudinary PDF.
- **Schema Versioning**: Managed via Flyway SQL migrations (`V1`–`V8`) with Hibernate `ddl-auto: validate`.
- **Observability & API Docs**: Interactive OpenAPI / Swagger UI (`/swagger-ui.html`) plus Spring Boot Actuator health and Prometheus metrics (`/actuator/health`, `/actuator/prometheus`).
- **CI/CD & Keep-Alive**: Automated Gradle build/test and Render deploy hook via GitHub Actions, plus a scheduled keep-alive workflow.

---

## Tech Stack

| Category | Technology |
|---|---|
| **Language & Framework** | Java 25, Spring Boot `4.0.3` (Web MVC, Data JPA, Security, Validation, Actuator) |
| **Database & Migrations** | PostgreSQL (NeonDB), Flyway `11.14.1`, H2 (test scope) |
| **Mapping & Boilerplate** | MapStruct `1.6.3`, Lombok |
| **Auth & Security** | Spring Security, `jjwt` `0.12.5`, BCrypt |
| **Rate Limiting & Docs** | Bucket4j `8.10.1`, SpringDoc OpenAPI `2.8.5` |
| **Monitoring & Build** | Micrometer + Prometheus, Gradle, Docker (`eclipse-temurin:25-alpine`) |

---

## Architecture & Package Structure

```text
src/main/java/app/vercel/dev_portfolio/portfolio/
├── PortfolioApplication.java     # Entry point (@SpringBootApplication, @EnableAsync)
├── config/                       # SecurityConfig, JwtAuthenticationFilter, ApplicationConfig, WebConfig (CORS), CloudinaryHealthIndicator
├── controller/                   # REST controllers (Auth, Profile, About, Work, Contact, Admin)
├── dto/                          # Request & response DTOs
├── entity/                       # JPA entities (User, Profile, Project, Skill, Experience, ContactMessage, etc.)
├── exception/                    # Global exception handling
├── mapper/                       # MapStruct entity ↔ DTO mappers
├── repository/                   # Spring Data JPA repositories
└── service/                      # Business logic interfaces & implementations (`service/impl`)

src/main/resources/
├── application.yml               # Spring, Flyway, JWT, Actuator configuration
└── db/migration/                 # Flyway migrations (V1__Initial_Setup.sql .. V8__Add_Contact_Info_to_Profile.sql)
```

---

## API Endpoints Overview

| Group | Base Path | Auth | Purpose |
|---|---|---|---|
| **Auth** | `/api/v1/auth/login` | Public | Authenticate user and issue JWT |
| **Profile** | `/api/v1/profile/**` | Public | Fetch profile data, track & download resume, stats |
| **About** | `/api/v1/about` | Public | Fetch bio, metrics, skills, experience, awards, certifications |
| **Work** | `/api/v1/work` | Public | Fetch work section header & ordered projects |
| **Contact** | `/api/v1/contact` | Public | Submit contact message (rate-limited, Discord alert) |
| **Admin** | `/api/v1/admin/**` | Bearer JWT (`ROLE_ADMIN`) | Manage profile, about, skills, projects, awards, certifications, contact submissions |
| **Docs & Health** | `/swagger-ui.html`, `/actuator/health/**` | Public | OpenAPI docs & health probes (`/actuator/**` requires `ADMIN`) |

---

## Getting Started

### Prerequisites

- **Java 25** (or use Docker)
- **PostgreSQL** database (e.g., NeonDB or local PostgreSQL)

### 1. Clone the Repository

```bash
git clone https://github.com/ajayrnairg/portfolio-backend.git
cd portfolio-backend
```

### 2. Configure Environment Variables

Create a `.env` file in the project root (automatically loaded by the Gradle `bootRun` task; ignored by Git):

```env
DB_URL=jdbc:postgresql://<host>:<port>/<database>?sslmode=require
DB_USERNAME=<db_username>
DB_PASSWORD=<db_password>
APP_JWT_SECRET=<base64_encoded_hmac_secret>
APP_JWT_EXPIRATION=86400000
CLOUDINARY_URL=<resume_pdf_url>
DISCORD_WEBHOOK_URL=<discord_webhook_url>
```

### 3. Run Locally

```bash
./gradlew bootRun
```

The API will start on `http://localhost:8080`, and Flyway will automatically apply migrations on startup.

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Health Check: `http://localhost:8080/actuator/health`

### Run Tests

Tests use an in-memory **H2** database in PostgreSQL compatibility mode:

```bash
./gradlew test
```

### Build & Run with Docker

```bash
docker build -t portfolio-backend .
docker run -p 8080:8080 --env-file .env portfolio-backend
```

---

## CI/CD & Deployment

- **CI/CD (`.github/workflows/ci-cd.yml`)**: On pushes to `main`, runs `./gradlew build` (with H2 test DB) and triggers the Render deploy hook (`RENDER_DEPLOY_HOOK`).
- **Keep-Alive (`.github/workflows/keep-alive.yml`)**: Pings `/actuator/health` every 14 minutes to minimize cold starts on Render's free tier.
