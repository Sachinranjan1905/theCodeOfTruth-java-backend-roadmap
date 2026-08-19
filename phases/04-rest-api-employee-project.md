# Phase 4 — Build Your First Serious REST API
### 🧩 `theCodeOfTruth` | Project 1: Employee Management API

---

## 🎯 Why This Phase Exists

Reading about REST APIs and building one are completely different skills. This is your first real checkpoint — where Java + Spring Boot theory turns into something you can put on your resume, demo in an interview, and push to GitHub. If you can't build this, you're not ready for Phase 5. If you can, you've proven you understand the request/response cycle end-to-end.

## 📚 What You'll Build

**Employee Management API** — a full CRUD REST service:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/employees` | Create a new employee |
| `GET` | `/employees` | List all employees |
| `GET` | `/employees/{id}` | Get a single employee |
| `PUT` | `/employees/{id}` | Update an employee |
| `DELETE` | `/employees/{id}` | Delete an employee |

## 💡 Real-World Payoff

- You'll understand the **full request lifecycle**: Controller → Service → Repository → Database → Response.
- You'll practice **proper HTTP status codes** (`200`, `201`, `404`, `400`) instead of returning `200` for everything.
- You'll learn **DTO vs Entity separation** — a pattern every production codebase uses to avoid leaking database structure to clients.
- This becomes your **first portfolio project** — something you can actually show a recruiter.

## 🏗 Suggested Structure

```
employee-management-api/
├── controller/EmployeeController.java
├── service/EmployeeService.java
├── repository/EmployeeRepository.java
├── model/Employee.java
├── dto/EmployeeDTO.java
└── exception/GlobalExceptionHandler.java
```

## ✅ Checklist

- [ ] All 5 CRUD endpoints working and tested via Postman
- [ ] Proper HTTP status codes returned for each case (including errors)
- [ ] Input validation using `@Valid` / Bean Validation
- [ ] Global exception handling with `@ControllerAdvice`
- [ ] DTOs used instead of exposing entities directly
- [ ] Code pushed to GitHub with a clear README

---
**Previous ←** [Phase 3: Spring Boot](03-spring-boot.md) | **Next →** [Phase 5: JPA + Hibernate](05-jpa-hibernate.md)

*Powered by theCodeOfTruth*
