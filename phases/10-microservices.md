# Phase 10 — Microservices
### 🧩 `theCodeOfTruth` | From App to Distributed System

---

## 🎯 Why This Phase Exists

Most large companies don't run one giant Spring Boot app — they run dozens of small, independent services talking to each other. This phase teaches you how those services find each other, communicate reliably, and keep working even when one part fails. It's the architecture behind almost every large-scale tech company's backend, and it's a common focus in senior-level system design interviews.

## 📚 What You'll Learn

- Service Discovery — how services find each other dynamically
- API Gateway — a single entry point routing to multiple services
- Config Server — centralized configuration across services
- Inter-service communication (synchronous & asynchronous)
- OpenFeign — declarative REST clients between services
- Resilience4j — circuit breakers, retries, fallback logic
- Distributed Tracing — following a request across multiple services
- Kafka — async communication between services
- Centralized Logging — aggregating logs from many services in one place

## 💡 Real-World Payoff

- You'll understand **how to break a monolith into services** without creating a distributed mess.
- You'll implement **circuit breakers** so one failing service doesn't cascade and take down your entire system.
- You'll be able to **trace a single request across 5 different services** to debug production issues — a critical skill at scale.
- This phase directly prepares you for **system design interviews**, which are standard at mid-to-senior level.

## 🔗 Resources

- [Spring Boot Microservices (Hindi)](https://www.youtube.com/results?search_query=Spring+Boot+Microservices+Hindi)

## ✅ Checklist

- [ ] Split the Employee/Auth projects into 2+ independent services
- [ ] Set up an API Gateway routing to both services
- [ ] Implemented service discovery (e.g., Eureka)
- [ ] Used OpenFeign for inter-service REST calls
- [ ] Added a circuit breaker with Resilience4j on at least one call
- [ ] Set up basic distributed tracing across services

---
**Previous ←** [Phase 9: Redis + Kafka](09-redis-kafka.md) | **Next →** [Phase 11: Cloud + DevOps](11-cloud-devops.md)

*Powered by theCodeOfTruth*
