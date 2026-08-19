# Phase 2 — Spring Core
### 🧩 `theCodeOfTruth` | The Framework's Backbone

---

## 🎯 Why This Phase Exists

Spring Boot feels like magic until you understand Spring Core — then it feels like engineering. IoC and Dependency Injection are the single biggest reason Spring-based applications are testable, maintainable, and loosely coupled. If you skip this and jump straight to Spring Boot, you'll be able to *use* annotations without understanding *why* they exist — which falls apart the moment you hit a real bug like a circular dependency or a bean scope issue.

## 📚 What You'll Learn

- **IoC (Inversion of Control)** — Letting the framework manage object creation
- **Dependency Injection** — Constructor, setter, and field injection
- **Beans & ApplicationContext** — The container that holds your objects
- **`@Component`, `@Service`, `@Repository`** — Stereotype annotations
- **`@Autowired`, `@Configuration`** — Wiring dependencies
- **Bean Lifecycle** — Creation, initialization, destruction
- **Bean Scope** — Singleton, prototype, request, session

## 💡 Real-World Payoff

- You'll **write loosely coupled, testable services** instead of tightly bound spaghetti code.
- You'll be able to **debug "No qualifying bean" errors** in seconds instead of hours.
- You'll understand **why constructor injection is preferred** over field injection (hint: immutability + testability).
- This is the conceptual foundation every Spring interview question is built on.

## 🔗 Resources

- [Spring Core — IoC & DI (Hindi)](https://www.youtube.com/results?search_query=Spring+Core+Hindi+IoC+Dependency+Injection)

## ✅ Checklist

- [ ] Can explain IoC in your own words, without jargon
- [ ] Understand the 3 types of dependency injection and which one to prefer
- [ ] Know the difference between `@Component`, `@Service`, `@Repository` (semantically)
- [ ] Can explain the bean lifecycle (instantiate → populate → init → ready → destroy)
- [ ] Understand singleton vs prototype scope and when each is used

---
**Previous ←** [Phase 1: SQL + JDBC](01-sql-jdbc.md) | **Next →** [Phase 3: Spring Boot](03-spring-boot.md)

*Powered by theCodeOfTruth*
