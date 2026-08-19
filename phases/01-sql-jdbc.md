# Phase 1 — SQL + JDBC
### 🧩 `theCodeOfTruth` | Data Layer Foundation

---

## 🎯 Why This Phase Exists

Spring Data JPA will eventually write your SQL for you — but if you don't understand SQL first, you won't know when JPA is generating a terrible query, causing an N+1 problem, or silently killing your database under load. JDBC teaches you what's actually happening under every `@Repository` call. Every senior backend engineer can drop down to raw SQL when the ORM abstraction leaks — and it always leaks eventually.

## 📚 What You'll Learn

**SQL:** `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `JOIN`, Subqueries, Views, Indexes, Transactions, Normalization

**JDBC:** Connection, Statement, PreparedStatement, ResultSet, CRUD operations, Transactions

## 💡 Real-World Payoff

- You'll **write queries that actually use indexes** instead of full table scans.
- You'll understand **why JOINs slow down at scale** and how to optimize them.
- You'll be able to **debug a slow API endpoint** by looking at the query it generates — a skill most junior devs never develop.
- JDBC gives you the muscle memory to understand exactly what Hibernate abstracts away later — no more "magic."

## 🔗 Resources

- [CodeWithHarry — MySQL Tutorial (Hindi)](https://www.youtube.com/results?search_query=CodeWithHarry+MySQL+Hindi)
- [JDBC Complete Tutorial (Hindi)](https://www.youtube.com/results?search_query=JDBC+Java+Hindi+complete+tutorial)

## ✅ Checklist

- [ ] Can write multi-table JOIN queries confidently
- [ ] Understand `GROUP BY` + `HAVING` vs `WHERE`
- [ ] Can explain what an index does and when it helps vs hurts
- [ ] Understand normalization (1NF, 2NF, 3NF) and why it matters
- [ ] Can perform CRUD using raw JDBC with `PreparedStatement`
- [ ] Understand transaction basics: commit, rollback, ACID

---
**Previous ←** [Phase 0: Java Fundamentals](00-java-fundamentals.md) | **Next →** [Phase 2: Spring Core](02-spring-core.md)

*Powered by theCodeOfTruth*
