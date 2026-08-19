# Authentication System

> **theCodeOfTruth**
>
> Learn nothing you cannot explain. Ship nothing you have not tested.

Production-oriented JWT authentication service built with Spring Boot. This project is the implementation checkpoint for [Phase 6](../../phases/06-spring-security-jwt.md).

## Objective

Build an authentication boundary that is secure by default, testable, observable, and explicit about token lifecycle and authorization decisions.

## Scope

- User registration with input validation
- Password hashing with BCrypt or Argon2
- Short-lived JWT access tokens
- Refresh-token rotation and revocation
- Role-based access control for `USER` and `ADMIN`
- Authenticated user profile endpoint
- Consistent error responses without leaking security-sensitive details
- Audit-friendly login and refresh failure logging

## API Contract

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Create a user account | Public |
| `POST` | `/api/v1/auth/login` | Issue access and refresh tokens | Public |
| `POST` | `/api/v1/auth/refresh` | Rotate a refresh token | Public |
| `POST` | `/api/v1/auth/logout` | Revoke the active refresh token | Authenticated |
| `GET` | `/api/v1/users/me` | Return the current user profile | Authenticated |
| `GET` | `/api/v1/admin/users` | List users | `ADMIN` |

The final implementation must document request and response schemas, status codes, validation failures, and example curl commands.

## Security Requirements

- Never store plaintext passwords or raw refresh tokens.
- Keep secrets outside source control and inject them through environment variables.
- Use separate signing configuration for each environment.
- Validate token issuer, audience, expiry, and signature.
- Revoke or rotate refresh tokens on every successful refresh.
- Return generic authentication errors to avoid account enumeration.
- Add rate limiting or account lockout protection for repeated login failures.
- Do not log passwords, tokens, or authorization headers.

## Suggested Structure

```text
src/main/java/com/example/auth/
├── auth/          # registration, login, refresh, logout
├── user/          # user entity, repository, profile use cases
├── security/      # JWT filter, token service, security configuration
├── common/        # errors, validation, API response types
└── config/        # application and infrastructure configuration
```

Keep controllers thin. Put business rules in application services and keep persistence concerns behind repositories.

## Definition Of Done

- [ ] Registration and login work with validated input
- [ ] Passwords are hashed and never exposed in responses
- [ ] Access and refresh token lifecycle is tested
- [ ] Protected routes reject missing, expired, malformed, and revoked tokens
- [ ] `USER` and `ADMIN` authorization is enforced server-side
- [ ] Global error handling returns a documented error schema
- [ ] Unit, security, and integration tests pass
- [ ] Secrets are supplied through environment variables
- [ ] OpenAPI documentation and local setup instructions are complete

## Local Development

Document the required Java version, Maven commands, database setup, environment variables, and test commands here when implementation begins.
