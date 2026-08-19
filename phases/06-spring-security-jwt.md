# Phase 6 — Spring Security 🔐
### 🧩 `theCodeOfTruth` | Project 2: Authentication System

---

## 🎯 Why This Phase Exists

No company will let an unauthenticated, unauthorized API anywhere near real users. Security isn't optional polish — it's a core requirement of every professional backend role. This phase teaches you how real applications verify *who* someone is (authentication) and *what* they're allowed to do (authorization), using the exact JWT-based pattern used across the industry.

## 📚 What You'll Learn

- Authentication vs Authorization (the distinction interviewers love to ask)
- Password Hashing (BCrypt)
- Spring Security filter chain basics
- JWT — Access Tokens & Refresh Tokens
- Roles & Permissions (RBAC — Role-Based Access Control)

## 🏗 What You'll Build

**Authentication System**

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/login` | Authenticate & issue tokens |
| `POST` | `/auth/refresh` | Refresh an expired access token |
| `GET` | `/users/me` | Get the currently authenticated user |

## 💡 Real-World Payoff

- You'll be able to **secure any API you build from this point on** — a non-negotiable for production systems.
- You'll understand **why passwords are hashed, never encrypted or stored in plaintext**.
- You'll grasp **access token vs refresh token strategy** — used in virtually every modern web/mobile app.
- RBAC knowledge lets you **design permission systems** (admin vs user vs moderator) that scale with a growing app.

## 🔗 Resources

- [Spring Security + JWT (Hindi)](https://www.youtube.com/results?search_query=Spring+Security+JWT+Hindi+Spring+Boot)

## ✅ Checklist

- [ ] Passwords hashed with BCrypt, never stored in plaintext
- [ ] JWT access + refresh token flow fully working
- [ ] Protected endpoints reject requests without a valid token
- [ ] Role-based access control implemented (e.g., ADMIN vs USER)
- [ ] `/users/me` correctly returns the authenticated user's data

---
**Previous ←** [Phase 5: JPA + Hibernate](05-jpa-hibernate.md) | **Next →** [Phase 7: Testing](07-testing.md)

*Powered by theCodeOfTruth*
