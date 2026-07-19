# 📦 api-solicitudes

> Request management microservice built with **Clean Architecture**, **Spring Boot 3**, and software engineering best practices.

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.2-brightgreen?logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-blue?logo=postgresql)
![Redis](https://img.shields.io/badge/Redis-7.x-red?logo=redis)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📐 Architectural Decisions (Clean Architecture)

| Layer / Component        | Pattern / Strategy                            | Technology / Framework                                |
|---------------------------|------------------------------------------------|---------------------------------------------------------|
| View / Controller          | REST Controller + OpenAPI                     | Spring MVC + Springdoc OpenAPI 3                        |
| Security                   | Delegated Perimeter Security + RBAC           | Spring Security + `GatewayHeaderAuthenticationFilter`   |
| Business Logic              | Use Cases / Service Layer                     | Pure Spring Services + `@Transactional`                 |
| Data Access                 | Repository Pattern + ORM                      | Spring Data JPA + Hibernate                              |
| Database Migrations         | Controlled Schema Evolution                   | Flyway Migrations                                        |
| Caching Layer                | Cache-Aside with Declarative TTL              | Redis (Spring Cache + `RedisCacheManager`)               |
| Resilience                  | Circuit Breaker & Time Limiter                | Resilience4j                                              |
| Integration Testing          | Isolated Ephemeral Environments               | JUnit 5 + Testcontainers (PostgreSQL / Redis)             |

> [!NOTE]
> **Security Design Note:** Following an *Internal Zero Trust* architecture model, the JWT's digital signature is validated exclusively by the API Gateway at the perimeter. This microservice trusts the sanitized headers propagated by the Gateway, abstracting the decryption logic through a custom claims-extraction filter.

---

## 🛠️ Documentation

You can find the extended project documentation, class diagrams, ERD, and the technical architecture document in our shared Google Drive repository:

📁 [Access the Project's Google Drive](https://drive.google.com/drive/u/0/folders/1D96ec5TUwWO3Y1StIQOz0mDU_mWvXsTZ)

---

## 💻 Technology Stack

### Software Components

| Technology       | Version              | Purpose                                                      |
|-------------------|-----------------------|----------------------------------------------------------------|
| Java              | 21 (Amazon Corretto)  | Main programming language (Modern Features)                    |
| Spring Boot       | 3.4.2                 | Core framework of the backend ecosystem                        |
| Flyway            | 9.x                   | Database version management and control                        |
| Resilience4j      | 2.2.0                 | Fault tolerance and resilient integration                      |
| Lombok            | —                     | Boilerplate code reduction in DTOs and Entities                |

### Infrastructure and Persistence

| Technology               | Version              | Purpose                                                       |
|----------------------------|-----------------------|-------------------------------------------------------------------|
| PostgreSQL (Supabase)      | 15+                    | Relational database for production environments                |
| Redis Cloud / Local        | 7.x                    | Distributed second-level cache storage                          |
| Docker / Compose           | 2.27+                  | Containers for local and production packaging                   |
| AWS EC2                    | t2.micro / Ubuntu      | Cloud compute server for functional deployment                  |
| Testcontainers              | 1.19+                  | Automatic orchestration of ephemeral Docker containers for testing |

---

## 🚀 Prerequisites

Before building or running the project on your local machine, make sure you have:

- ✅ **Docker & Docker Compose** actively running.
- ✅ **Java Development Kit (JDK) 21** configured in your environment variables.
- ✅ A configured **Git** client.

---

## 🏁 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/ServiPlus-S-A/api-solicitudes.git
cd api-solicitudes
```

### 2. Configure Environment Variables

Duplicate the example file at the project root to enable your local configuration:

```bash
cp .env.example .env
```

> Make sure the credentials in the `.env` file match your local Docker ports or your active Supabase / Redis cloud instances.

### 3. Deploy Local Infrastructure (PostgreSQL and Redis)

Use Docker Compose to spin up the required dependencies automatically:

```bash
docker compose up -d
```

### 4. Build and Run the Application

Run the Gradle wrapper to start the development server:

```bash
./gradlew bootRun
```

The microservice will start and be exposed on port **8085** under the base context `/api`.

| Resource              | URL                                                          |
|-------------------------|--------------------------------------------------------------|
| 📖 Swagger UI          | http://localhost:8085/api/swagger-ui/index.html              |
| 📊 Actuator Health     | http://localhost:8085/api/actuator/health                    |

---

## 🔧 Useful Development Commands

### Local Quality Control and Formatting

**Build and Validate Style (Checkstyle):**

```bash
./gradlew clean compileJava checkstyleMain checkstyleTest
```

**Run Local Static Code Analysis:**

> Install the **SonarLint** extension in your IDE to audit vulnerabilities and *Code Smells* in real time.

### Running Unit and Integration Tests

**Run Test Suite with Coverage Report:**

```bash
./gradlew test
```

> Integration tests will automatically spin up real database and Redis instances in ephemeral Docker containers thanks to **Testcontainers**, ensuring full isolation.

**View Local Coverage Report (JaCoCo):**

Open the generated file in your browser:

```
build/reports/jacoco/test/html/index.html
```

---

## 📂 Repository Structure

```
api-solicitudes/
├── .github/workflows/        # Automation Pipelines (CI/CD GitHub Actions)
├── config/checkstyle/        # Strict code quality and style rules
├── src/
│   ├── main/
│   │   ├── java/com/traceability/solicitudes/
│   │   │   ├── config/       # Configurations (Security, Cache, Async)
│   │   │   ├── controller/   # Exposed REST controllers
│   │   │   ├── integration/  # Resilient external clients (HTTP Clients)
│   │   │   ├── model/        # Domain Model Entities
│   │   │   ├── repository/   # JPA Repositories
│   │   │   └── service/      # Core Business Logic Layer
│   │   └── resources/
│   │       ├── db/migration/ # Evolutionary Database Scripts (Flyway)
│   │       └── application.yml
│   └── test/                 # Unit and Integration Tests (Testcontainers)
├── docker-compose.yml        # Local container orchestration
├── build.gradle              # Gradle dependency configuration
└── README.md                 # Main system documentation
```

---

## 📊 Project Status

| Sprint | Status          | Description                                                                            |
|---------|------------------|-------------------------------------------------------------------------------------------|
| S0      | ✅ Completed     | Base architecture setup, JPA Models, Flyway Migrations, and initial CI/CD Pipeline.       |
| S1      | ✅ Completed     | Implementation of Request Logic, Security Filters, and Unit Tests.                        |
| S2      | 🏃 In Progress   | Integration of Circuit Breakers (Resilience4j), Declarative Redis Cache, and Testcontainers. |
| S3      | 🔜 Pending       | Infrastructure optimization, SonarCloud audits, and final deployment to AWS EC2.          |

---

## 🔄 Workflow (Git Flow & Pipeline)

- Development branches are named using the format `feature/short-description` or `fix/detected-issue`.
- Before submitting any change, local tests must pass with `./gradlew test`.
- A **Pull Request (PR)** is created targeting the `develop` branch.
- The **GitHub Actions** pipeline is triggered automatically, running:
  - Strict validation with **Checkstyle**.
  - Automated integration tests with **Testcontainers**.
  - Code quality audit with **SonarCloud**.
  - Intelligent code review and automatic feedback via **Qodo (PR-Agent)**.
  - Mandatory minimum coverage check of **80%** with **JaCoCo**.
- After the *Quality Gates* are approved, the merge to `develop` is performed.

---

## 🔐 GitHub Actions Secrets

For the automation workflows to function correctly, configure the following variables under `Settings -> Secrets and variables -> Actions`:

| Variable / Secret       | Purpose                                                                        |
|----------------------------|------------------------------------------------------------------------------------|
| `SONAR_TOKEN`              | Private authentication token for reporting metrics to SonarCloud.                 |
| `OPENAI_API_KEY`           | API key powering the Qodo AI agent's automated reviews.                           |
| `DOCKERHUB_USERNAME`       | DockerHub username for storing built microservice images.                         |
| `DOCKERHUB_TOKEN`          | Secure access token with write scope for DockerHub.                               |
| `EC2_HOST`                 | Public IP address of the production AWS EC2 instance.                             |
| `EC2_USER`                 | Operating system user for SSH access (e.g., `ubuntu`).                            |
| `EC2_SSH_KEY`               | Complete private `.pem` key for secure connection to the server.                  |

---

## 👥 Credits

Developed by the **Systems Engineering** team of **Universidad del Valle** (Cali Campus), School of Systems and Computer Engineering:

- **Jhoan Sebastian Fernandez** — [GitHub Profile](https://github.com)
- **Andres Perea** — [GitHub Profile](https://github.com)
- **Nicolas Mosorongo** — [GitHub Profile](https://github.com)

---

## 📄 License

This project is distributed under the **MIT** license — see the [`LICENSE`](./LICENSE) file for more information.
