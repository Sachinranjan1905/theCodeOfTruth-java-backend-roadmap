<div align="center">

# ☕ Java Backend Mastery Roadmap
### Zero to Professional Standard

![theCodeOfTruth](https://img.shields.io/badge/theCodeOfTruth-000000?style=for-the-badge&logo=github&logoColor=white)

**A complete, no-fluff, project-driven roadmap from Java fundamentals to production-grade backend engineering.**

> **theCodeOfTruth** — Learn nothing you cannot explain. Ship nothing you have not tested.

*Documented, structured, and maintained under the `theCodeOfTruth` standard — every phase explains not just* **what** *to learn, but* **why** *it matters and what it unlocks for you as an engineer.*

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-Event--Driven-231F20?logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Caching-DC382D?logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Maintained](https://img.shields.io/badge/Maintained-Yes-brightgreen)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

</div>

---

## 📌 About

Most "roadmaps" are a list of buzzwords with no context — you're told *what* to learn but never *why*, so it's easy to memorize topics without building real understanding. This repository is different: **every phase includes a dedicated explanation of why it exists, what problem it solves, and what capability it unlocks for you as a backend engineer** — the same way a senior engineer would onboard someone onto a real codebase.

This isn't a tutorial list. It's a **structured curriculum with checkpoints, two flagship projects, and a professional-grade production skillset**, built to take you from "knows Java syntax" to "can be trusted to ship backend systems in production."

The standard throughout this roadmap is the standard expected of an experienced backend engineer: explicit API contracts, secure defaults, observable behavior, reliable tests, database correctness, operational readiness, and maintainable design.

> ⭐ **Star this repo** if it helps you — it keeps this roadmap alive and helps others find it.

---

## 🧭 Philosophy — `theCodeOfTruth`

> *Learn nothing you can't explain. Ship nothing you haven't tested. Understand the "why" before you trust the "how."*

Every phase in this roadmap is written against one standard: **would this survive a code review at a real company?** That's the bar.

---

## 📖 Table of Contents

- [Roadmap Overview](#-roadmap-overview)
- [Phases](#-phases--each-with-a-dedicated-explanation)
- [Flagship Projects](#-flagship-projects)
- [System Architecture](#-standard-spring-boot-backend-architecture)
- [Repository Structure](#-repository-structure)
- [Progress Tracker](#-progress-tracker)
- [How to Use This Repo](#-how-to-use-this-repo)
- [Tech Stack](#-tech-stack)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🗺 Roadmap Overview

```mermaid
graph LR
    A0[Phase 0<br/>Java Fundamentals] --> A1[Phase 1<br/>SQL + JDBC]
    A1 --> A2[Phase 2<br/>Spring Core]
    A2 --> A3[Phase 3<br/>Spring Boot]
    A3 --> A4[Phase 4<br/>REST API Project]
    A4 --> A5[Phase 5<br/>JPA + Hibernate]
    A5 --> A6[Phase 6<br/>Security + JWT]
    A6 --> A7[Phase 7<br/>Testing]
    A7 --> A8[Phase 8<br/>Production Skills]
    A8 --> A9[Phase 9<br/>Redis + Kafka]
    A9 --> A10[Phase 10<br/>Microservices]
    A10 --> A11[Phase 11<br/>Cloud + DevOps]

    style A0 fill:#f97316,color:#fff
    style A3 fill:#6DB33F,color:#fff
    style A6 fill:#dc2626,color:#fff
    style A9 fill:#dc2626,color:#fff
    style A11 fill:#FF9900,color:#fff
```

---

## 📚 Phases — Each With a Dedicated Explanation

Every phase below links to its **own markdown file**, which explains: *why the phase exists, what you'll learn, the real-world payoff of learning it, resources, and a completion checklist.*

| Phase | Topic | What It Unlocks |
|:---:|---|---|
| 00 | [Java Fundamentals](phases/00-java-fundamentals.md) | Think in Java before touching a framework |
| 01 | [SQL + JDBC](phases/01-sql-jdbc.md) | Understand what the ORM is doing underneath |
| 02 | [Spring Core](phases/02-spring-core.md) | Understand IoC/DI — the backbone of everything above it |
| 03 | [⭐ Spring Boot](phases/03-spring-boot.md) | Ship a running server in minutes, not hours |
| 04 | [REST API Project](phases/04-rest-api-employee-project.md) | Prove you can build a real, working API |
| 05 | [JPA + Hibernate](phases/05-jpa-hibernate.md) | Avoid the #1 cause of backend performance bugs (N+1) |
| 06 | [Spring Security + JWT](phases/06-spring-security-jwt.md) | Secure APIs the way real companies require |
| 07 | [Testing](phases/07-testing.md) | Refactor fearlessly, catch bugs before users do |
| 08 | [Production Skills](phases/08-production-skills.md) | Work like a team, not a solo hobbyist |
| 09 | [Redis + Kafka](phases/09-redis-kafka.md) | Build for scale, not just for a demo |
| 10 | [Microservices](phases/10-microservices.md) | Design distributed systems, not just one app |
| 11 | [Cloud + DevOps](phases/11-cloud-devops.md) | Ship a live product, not just local code |

---

## 💼 Flagship Projects

| Project | Description | Phase |
|---|---|:---:|
| **Employee Management API** | Full CRUD REST API — Spring Boot + JPA + MySQL, with DTOs, validation, and global exception handling | [Phase 4](phases/04-rest-api-employee-project.md) |
| **Authentication System** | JWT-based auth with access/refresh tokens, password hashing, and RBAC | [Phase 6](phases/06-spring-security-jwt.md) |
| **Microservices Demo** | Planned multi-service system with API Gateway, Service Discovery, Config Server, and Kafka | [Phase 10](phases/10-microservices.md) |

---

## 🏗 Standard Spring Boot Backend Architecture

```mermaid
flowchart TD
    Client[Client - Web / Mobile] -->|HTTPS/TLS| Gateway[API Gateway<br/>Spring Cloud Gateway]
    Gateway --> LB[Load Balancing]
    Gateway --> Auth[Auth / Authorization - JWT]
    Gateway --> RateLimit[Rate Limiting]
    Gateway --> Services[Microservices Layer<br/>Spring Boot]

    subgraph SL[Service Internals]
        Controller[REST Controller] --> Service[Service Layer<br/>Business Logic]
        Service --> DAL[Data Access Layer<br/>JPA / Hibernate]
    end

    Services --> SL
    DAL --> MySQL[(MySQL<br/>Relational Data)]
    DAL --> Redis[(Redis<br/>Cache / Session)]

    Services --> Kafka[Kafka - Message Broker]
    Kafka --> EventDriven[Event-Driven Communication]

    subgraph Infra[Infrastructure / DevOps]
        Docker[Docker]
        K8s[Kubernetes]
        CICD[CI/CD - GitHub Actions]
        Monitor[Monitoring - Prometheus / Grafana]
    end

    Services --> Infra
```

---

## 📁 Repository Structure

```
theCodeOfTruth-java-backend-roadmap/
├── phases/
│   ├── 00-java-fundamentals.md
│   ├── 01-sql-jdbc.md
│   ├── 02-spring-core.md
│   ├── 03-spring-boot.md
│   ├── 04-rest-api-employee-project.md
│   ├── 05-jpa-hibernate.md
│   ├── 06-spring-security-jwt.md
│   ├── 07-testing.md
│   ├── 08-production-skills.md
│   ├── 09-redis-kafka.md
│   ├── 10-microservices.md
│   └── 11-cloud-devops.md
├── projects/
│   ├── employee-management-api/
│   └── auth-system/
├── docs/
│   └── README.md                 # Documentation index and design notes
├── .gitignore
├── LICENSE
└── README.md
```

---

## ✅ Progress Tracker

- [ ] Phase 00 — Java Fundamentals
- [ ] Phase 01 — SQL + JDBC
- [ ] Phase 02 — Spring Core
- [ ] Phase 03 — Spring Boot
- [ ] Phase 04 — REST API Project *(Employee Management API)*
- [ ] Phase 05 — JPA + Hibernate
- [ ] Phase 06 — Spring Security + JWT *(Auth System)*
- [ ] Phase 07 — Testing
- [ ] Phase 08 — Production Skills
- [ ] Phase 09 — Redis + Kafka
- [ ] Phase 10 — Microservices
- [ ] Phase 11 — Cloud + DevOps

---

## 🧭 How to Use This Repo

1. **Go in order.** Each phase assumes the previous one is done — this isn't a buffet.
2. **Open each phase's `.md` file before starting it.** Read the "Why This Phase Exists" section first — it tells you what you're about to unlock, not just what to memorize.
3. **Build the two flagship projects for real.** Push actual code into `projects/` — don't just read about them.
4. **Check off the checklist at the bottom of each phase** before moving to the next.
5. **Deploy the final project (Phase 11)** so you have a live, shareable link — that's the real finish line.

---

## 🛠 Tech Stack

`Java 21 LTS` · `Spring Boot 3.x` · `Spring Security` · `Spring Data JPA` · `Hibernate` · `MySQL` · `Redis` · `Kafka` · `Docker` · `Maven` · `JUnit 5` · `Mockito` · `Testcontainers` · `AWS` · `GitHub Actions`

---

## 🤝 Contributing

This roadmap is a living document. Found an outdated resource, a missing checklist item, or a better explanation? Open a PR or an issue — contributions that improve clarity for the next learner are always welcome.

---

## 📄 License

Licensed under the [MIT License](LICENSE) — free to use, fork, and adapt.

---

<div align="center">

### `theCodeOfTruth`
*Learn nothing you can't explain. Ship nothing you haven't tested.*

</div>
