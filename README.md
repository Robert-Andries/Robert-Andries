<h2 align="center">Hi, I'm Robert 👋</h2>

<p align="center">
  <strong>AI student · Full-stack projects with .NET and React</strong>
</p>

<p align="center">
  <a href="[[LINKEDIN_URL]](https://www.linkedin.com/in/robert-andries/)">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&amp;logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Robert-Andries/The-Golden-Table/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/The_Golden_Table-v1.0.0-2EA44F" alt="The Golden Table v1.0.0 release" />
  </a>
</p>

I study AI at **[Alexandru Ioan Cuza University](https://www.uaic.ro/)** and build full-stack projects with .NET and React, focusing on the problems that make backends hard: concurrency, idempotency, reliable messaging and observability.

- **Stack:** C#, .NET, React and TypeScript.
- **At university:** AI, Python, Java and databases.

**Open to internships and junior .NET / full-stack roles.**

### 🔨 Featured project

**[The Golden Table](https://github.com/Robert-Andries/The-Golden-Table)** is my full-stack restaurant ordering app. Customers browse the menu and place orders; staff manage dishes and orders.

It uses **.NET 10, React 19, TypeScript and PostgreSQL**, with Catalog and Orders modules in a modular monolith.

- **Safe retries on create.** For orders and dishes, the same `Idempotency-Key` and payload return the original result; changing the payload with that key returns `422`.
- **Conflicting order edits are rejected.** An outdated order version returns `409 Conflict` instead of silently overwriting a newer edit.
- **Events between modules survive processing failures.** They are saved in the same transaction as the change, retried by background jobs up to a limit, and skipped if already handled (Outbox/Inbox). Messages that exhaust retries are kept with their error.
- **Pricing rules live in the domain.** The `Dish` aggregate validates the base price and size adjustments together.
- **Requests are traceable end to end.** One request can be followed from the endpoint down to its SQL queries in Grafana (OpenTelemetry → Tempo), next to Loki logs and Prometheus metrics.

Keycloak permissions are enforced in the API and reflected in the UI.

### 📈 Earlier projects

- **[Hotel-Management](https://github.com/Robert-Andries/Hotel-Management)**: Clean Architecture and DDD, with
  five levels of tests.
- **[Quiz](https://github.com/Robert-Andries/Quiz)**: my first full application (WPF, MVC and Web API), started
  at 17.

### 🧭 Currently

**Focus:** study event-driven architecture through a course and console experiments, then build a microservices e-commerce project locally before moving it to Azure.

**Up next:** prepare for **AZ-204** (Azure Developer Associate) certification and study system design.

### 🧪 Project evidence

The Golden Table's **[v1.1.0 release](https://github.com/Robert-Andries/The-Golden-Table/releases/tag/v1.1.0)** was published on **06.12.2026**.


The Golden Table has **812 tests**:

- **230** backend unit tests.
- **223** backend integration tests using Testcontainers with PostgreSQL and Redis.
- **72** architecture tests, including module boundary checks.
- **287** frontend tests using Vitest and Testing Library.

Separate backend and frontend pipelines run in [GitHub Actions](https://github.com/Robert-Andries/The-Golden-Table/actions). CI includes SonarQube Cloud quality gates, Snyk and CodeQL, with required checks on `main` and `development`.


### 🌍 Find me online

[LinkedIn]([LINKEDIN_URL])
