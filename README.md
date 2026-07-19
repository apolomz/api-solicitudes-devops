# 📦 api-solicitudes

> Requests management microservice developed using **Clean Architecture**, **Spring Boot 3**, and software engineering best practices.

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.2-brightgreen?logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-blue?logo=postgresql)
![Redis](https://img.shields.io/badge/Redis-7.x-red?logo=redis)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📐 Architectural Decisions (Clean Architecture)

| Layer / Component | Pattern / Strategy | Technology / Framework |
|-------------------|--------------------|------------------------|
| View / Controller | REST Controller + OpenAPI | Spring MVC + Springdoc OpenAPI 3 |
| Security | Delegated Perimeter Security + RBAC | Spring Security + `GatewayHeaderAuthenticationFilter` |
| Business Logic | Use Cases / Service Layer | Pure Spring Services + `@Transactional` |
| Data Access | Repository Pattern + ORM | Spring Data JPA + Hibernate |
| Database Migrations | Controlled Schema Evolution | Flyway Migrations |
| Caching Layer | Cache-Aside with Declarative TTL | Redis (Spring Cache + `RedisCacheManager`) |
| Resilience | Circuit Breaker & Time Limiter | Resilience4j |
| Integration Testing | Isolated Ephemeral Environments | JUnit 5 + Testcontainers (PostgreSQL / Redis) |

> [!NOTE]
> **Security Design Note:** Following an *Internal Zero Trust* architecture model, the JWT digital signature is validated exclusively by the API Gateway at the boundary. This microservice trusts the sanitized headers propagated by the Gateway, abstracting the decryption logic through a custom claims extraction filter.

---

## 🛠️ Documentation

You can find the extended project documentation, class diagrams, Entity-Relationship Diagrams (ERD), and the technical architecture document in our shared Google Drive repository:

📁 [Access Project Google Drive](https://drive.google.com/drive/u/0/folders/1D96ec5TUwWO3Y1StIQOz0mDU_mWvXsTZ)

---

## 💻 Tech Stack

### Software Components

| Technology | Version | Usage |
|------------|---------|-------|
| Java | 21 (Amazon Corretto) | Core programming language (Modern Features) |
| Spring Boot | 3.4.2 | Base framework for the backend ecosystem |
| Flyway | 9.x | Database versioning and migration management |
| Resilience4j | 2.2.0 | Fault tolerance and resilient integration |
| Lombok | — | Boilerplate code reduction in DTOs and Entities |

### Infrastructure and Persistence

| Technology | Version | Usage |
|------------|---------|-------|
| PostgreSQL (Supabase) | 15+ | Relational database for production environments |
| Redis Cloud / Local | 7.x | Distributed second-level caching |
| Docker / Compose | 2.27+ | Containerization for local packaging and production |
| AWS EC2 | t2.micro / Ubuntu | Cloud compute server for functional deployment |
| Testcontainers | 1.19+ | Automatic orchestration of ephemeral Docker containers for Testing |

---

## 🚀 Prerequisites

Before compiling or running the project on your local machine, make sure you have:

- ✅ **Docker & Docker Compose** actively running.
- ✅ **Java Development Kit (JDK) 21** configured in your environment variables.
- ✅ A configured **Git** client.

---

## 🏁 Quick Start

### 1. Clone the repository

```bash
git clone [https://github.com/ServiPlus-S-A/api-solicitudes.git](https://github.com/ServiPlus-S-A/api-solicitudes.git)
cd api-solicitudes
2. Configure Environment VariablesDuplicate the template file at the root of the project to enable your local configurations:Bashcp .env.example .env
Ensure that the credentials in the .env file match your local Docker ports or your active cloud instances of Supabase / Redis.3. Deploy Local Infrastructure (PostgreSQL and Redis)Use Docker Compose to spin up the required dependencies automatically:Bashdocker compose up -d
Execute the Gradle wrapper to start the development server:Bash./gradlew bootRun
The microservice will start and be exposed on port 8085 under the /api base context.ResourceURL📖 Swagger UIhttp://localhost:8085/api/swagger-ui/index.html📊 Actuator Healthhttp://localhost:8085/api/actuator/health🔧 Useful Development CommandsLocal Quality Control and FormattingCompile and Validate Code Style (Checkstyle):Bash./gradlew clean compileJava checkstyleMain checkstyleTest
Run Local Static Code Analysis:Install the SonarLint extension in your IDE to audit vulnerabilities and Code Smells in real time.Running Unit and Integration TestsRun Test Suite with Coverage Report:Bash./gradlew test
Integration tests will automatically spin up real database and Redis instances in ephemeral Docker containers using Testcontainers, guaranteeing total isolation.View Local Coverage Report (JaCoCo):Open the generated file in your browser:build/reports/jacoco/test/html/index.html
📂 Repository Structureapi-solicitudes/
├── .github/workflows/        # Automation Pipelines (CI/CD GitHub Actions)
├── config/checkstyle/        # Strict code quality and style rules
├── src/
│   ├── main/
│   │   ├── java/com/traceability/solicitudes/
│   │   │   ├── config/       # Configurations (Security, Cache, Async)
│   │   │   ├── controller/   # Exposed REST Controllers
│   │   │   ├── integration/  # Resilient external clients (HTTP Clients)
│   │   │   ├── model/        # Domain Model Entities
│   │   │   ├── repository/   # JPA Repositories
│   │   │   └── service/      # Core Business Logic Layer
│   │   └── resources/
│   │       ├── db/migration/ # Database Evolutionary Scripts (Flyway)
│   │       └── application.yml
│   └── test/                 # Unit and Integration Tests (Testcontainers)
├── docker-compose.yml        # Local container orchestration
├── build.gradle              # Gradle Dependency Configuration
└── README.md                 # Main system documentation
📊 Project StatusSprintStatusDescriptionS0✅ CompletedBase architecture setup, JPA Models, Flyway Migrations, and initial CI/CD Pipeline.S1✅ CompletedRequests Logic Implementation, Security Filters, and Unit Testing.S2🏃 In ProgressCircuit Breaker Integration (Resilience4j), Declarative Redis Cache, and Testcontainers.S3🔜 PendingInfrastructure optimization, SonarCloud audits, and final deployment on AWS EC2.🔄 Workflow (Git Flow & Pipeline)Development branches are named using the format feature/short-description or fix/detected-issue.Before submitting any changes, local tests must pass using ./gradlew test.A Pull Request (PR) is created targeting the develop branch.The GitHub Actions pipeline triggers automatically, executing:Strict code style validation with Checkstyle.Automated integration tests with Testcontainers.Code quality auditing with SonarCloud.Intelligent code review and automatic feedback via Qodo (PR-Agent).Mandatory minimum 80% code coverage verification with JaCoCo.Upon approval of the Quality Gates, the branch is merged into develop.🔐 GitHub Actions SecretsFor the automation workflows to function correctly, configure the following variables under Settings -> Secrets and variables -> Actions:Variable / SecretPurposeSONAR_TOKENPrivate authentication token to report metrics to SonarCloud.OPENAI_API_KEYAPI Key to power automated code reviews by the Qodo AI agent.DOCKERHUB_USERNAMEDockerHub username to store built microservice images.DOCKERHUB_TOKENSecure access token with write scope for DockerHub.EC2_HOSTPublic IP address of the production AWS EC2 instance.EC2_USEROperating system user for SSH access (e.g., ubuntu).EC2_SSH_KEYFull .pem private key for secure connection to the server.👥 CreditsDeveloped by the Systems Engineering team from the Universidad del Valle (Cali Campus), School of Systems and Computing Engineering:Jhoan Sebastian Fernandez — GitHub ProfileAndres Perea — GitHub ProfileNicolas Mosorongo — GitHub Profile📄 LicenseThis project is distributed under the MIT License — see the LICENSE file for details.
