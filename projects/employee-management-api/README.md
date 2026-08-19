# Employee Management API

> **theCodeOfTruth**
>
> Learn nothing you cannot explain. Ship nothing you have not tested.

Production-style CRUD REST API built with Spring Boot, JPA, and MySQL. This project is the implementation checkpoint for [Phase 4](../../phases/04-rest-api-employee-project.md).

## Objective

Build a maintainable API with explicit boundaries, predictable HTTP behavior, validated input, safe persistence, and tests that protect the contract.

## API Contract

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/v1/employees` | Create an employee |
| `GET` | `/api/v1/employees/{id}` | Get one employee |
| `GET` | `/api/v1/employees` | List employees with pagination and filtering |
| `PUT` | `/api/v1/employees/{id}` | Replace employee details |
| `PATCH` | `/api/v1/employees/{id}` | Update selected fields |
| `DELETE` | `/api/v1/employees/{id}` | Delete an employee |

The final implementation must document request and response schemas, status codes, validation failures, pagination metadata, and example curl commands.

## Engineering Requirements

- Use DTOs at the HTTP boundary; never expose JPA entities directly.
- Validate request payloads with Bean Validation.
- Return `201 Created` for successful creation and include a `Location` header.
- Return `404 Not Found` for missing employees.
- Use `409 Conflict` for domain conflicts such as duplicate email addresses.
- Centralize error handling with `@RestControllerAdvice`.
- Use database constraints as a second line of defense for uniqueness.
- Define transaction boundaries in the service layer.
- Add pagination, sorting, and validated filter parameters.
- Use Flyway or Liquibase for schema migrations instead of relying on automatic schema creation.

## Suggested Structure

```text
src/main/java/com/example/employee/
├── employee/
│   ├── EmployeeController.java
│   ├── EmployeeService.java
│   ├── EmployeeRepository.java
│   ├── Employee.java
│   └── dto/
├── common/
│   ├── ApiError.java
│   └── GlobalExceptionHandler.java
└── config/
```

Keep the controller responsible for transport concerns, the service responsible for business rules, and the repository responsible for persistence access.

## Definition Of Done

- [ ] CRUD endpoints work with documented HTTP status codes
- [ ] Create and update requests are validated
- [ ] DTOs are used for all external API models
- [ ] Missing resources and domain conflicts return the standard error schema
- [ ] Pagination, sorting, and filtering are implemented safely
- [ ] Database schema is managed through migrations
- [ ] Repository, service, controller, and integration tests pass
- [ ] Testcontainers verifies behavior against a real MySQL instance
- [ ] OpenAPI documentation and local setup instructions are complete
- [ ] Docker and environment-based configuration are documented

## Local Development

Document the required Java version, Maven commands, database setup, environment variables, migration commands, and test commands here when implementation begins.
