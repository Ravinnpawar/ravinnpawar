<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Ravindra%20Pawar&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Backend%20Engineer%20%C2%B7%20Java%20%7C%20Spring%20Boot%20%7C%20Microservices%20%7C%20AWS&descSize=16&descAlignY=58&descColor=a8d8ea" />

### 🧠 12+ Years Building Production Systems Where Correctness Is the Requirement

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ravindra-pawar-51522283/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ravinnpawar@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ravinnpawar)

> **Open to Java / Spring Boot backend roles — Pune**

---

## 👨‍💻 About

Twelve years across **Google Play Protect**, **JP Morgan Chase** and **Walmart** platforms — places where a design mistake isn't a bug ticket, it's a security incident or a payment that went out twice.

That shapes how I build services. Transaction boundaries reasoned about rather than annotated out of habit. Idempotency assumed, not bolted on after the first duplicate charge. The degraded path designed before the happy path is finished. Most production incidents I've watched weren't clever failures — they were the ordinary case nobody drew on the whiteboard.

My current focus is **backend**: designing and deploying Spring Boot microservices into production. Behind that sits a decade of Android at platform scale, which is where I learned lifecycle, state and layering the hard way.

---

## 🛠️ Stack

### Backend — where I work now

![Java](https://img.shields.io/badge/Java%2021-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%203-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/JPA%20%2F%20Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![JUnit5](https://img.shields.io/badge/JUnit%205-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A47?style=for-the-badge)

### Mobile — 12 years of it

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-00C853?style=for-the-badge)
![MVVM](https://img.shields.io/badge/MVVM%20%2F%20MVI-FF6F00?style=for-the-badge)

50+ apps shipped to the Play Store. Team lead on Foot Locker and Torrid. Platform security work at Google Play Protect.

### AI-assisted engineering — how I work day to day

![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Copilot](https://img.shields.io/badge/GitHub%20Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

I build with coding agents daily and I've shipped agent tooling into a team's workflow — automated PR review agents at JP Morgan Chase. The interesting part isn't the generation; it's knowing which output to throw away.

---

## 🏢 Experience

Employed by **Cognizant**, **SwiftWIN** and **Capgemini**; the household names below are the clients I delivered for.

| Employer | Client / Programme | Role |
|---|---|---|
| 🟠 **Cognizant** | **Walmart** — global retail platform | Senior Software Developer · backend services |
| 🟠 **Cognizant** | **JP Morgan Chase** | Senior Developer · enterprise banking under regulatory and audit constraints |
| 🟠 **Cognizant** | **Google — Play Protect** | Infra Technology Specialist / Team Lead · security infrastructure at Android-platform scale |
| 🔷 **SwiftWIN** | Foot Locker, Torrid | Android Team Lead |
| 🔷 **Capgemini** | — | Senior Consultant |

> **Recruiter note:** the through-line is *high-scale, heavily-governed systems* — banking, platform security, global retail. Same problem shape as most enterprise backend work.

---

## 📐 How I Build a Service

```
1. Define the failure mode first   → What does "wrong" cost? That sets the whole design.
2. Correctness at the boundary     → Validate at the edge; never let bad input reach the database.
3. One error contract              → Every failure the same shape. RFC 7807, not ad-hoc JSON.
4. Migrations own the schema       → Flyway writes it, Hibernate only validates it.
5. Design for the retry            → Idempotency keys and unique constraints, not hope.
6. Test against the real thing     → Testcontainers over mocks wherever the database has an opinion.
```

---

## 📌 Featured Work

### ☕ [spring-boot-order-service](https://github.com/Ravinnpawar/spring-boot-order-service)
> Order management microservice — **Spring Boot 3 · Java 21 · PostgreSQL**

- **Idempotent writes** — `Idempotency-Key` enforced by a unique constraint, with race recovery in a separate `REQUIRES_NEW` transaction so a constraint violation can't poison the recovery read
- **Domain-owned lifecycle** — legal status transitions live in the entity, so no service can move an order backwards
- **One error contract** — RFC 7807 problem documents everywhere, trace ids on the unexpected ones
- Flyway migrations · `ddl-auto: validate` · optimistic locking · `open-in-view: false` with `@EntityGraph`
- JUnit 5 + Mockito units, plus an integration suite against a live PostgreSQL container
- Multi-stage Docker · Compose · GitHub Actions CI

### 🤖 AI Knowledge Assistant
> Retrieval-augmented assistant over internal documentation — **FastAPI · pgvector · Docker · CI/CD**

- Retrieval pipeline over a pgvector store, containerised and deployed through CI
- Answer quality measured with a **Ragas** evaluation harness rather than eyeballed
- Built to a rule I'd keep: if you can't measure whether retrieval got better, you're guessing

### 📱 [JetNoteApp](https://github.com/Ravinnpawar/JetNoteApp)
> Notes app in **Jetpack Compose + Clean Architecture** — Room, Coroutines, Navigation, MVVM

### 📚 [AndroidTraining](https://github.com/Ravinnpawar/AndroidTraining)
> Structured Android curriculum I wrote and taught to engineering batches

---

## 📊 GitHub

<img src="https://github-readme-stats.vercel.app/api?username=Ravinnpawar&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ravinnpawar&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" height="165" />

---

## 🌱 Currently

- ☕ Building out the backend portfolio — an **event-driven service with Kafka**, then a microservices setup with gateway and service discovery
- ☁️ **AWS for Java workloads** — ECS, RDS, SQS, and the observability to run them
- 📖 Distributed-systems fundamentals: consistency, retries, the outbox pattern
- ✍️ **FutureProof Engineer** — writing and video on engineering careers; author of *FutureProof Android*

---

## 🤝 Open To

```
✅ Java / Spring Boot backend engineering — Pune
✅ Microservices and distributed systems
✅ Regulated or high-scale domains: banking, retail, platform
```

---

## 📫 Contact

📧 [Email](mailto:ravinnpawar@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/ravindra-pawar-51522283/)

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" />

![Profile Views](https://komarev.com/ghpvc/?username=Ravinnpawar&color=2c5364&style=for-the-badge&label=PROFILE+VIEWS)
