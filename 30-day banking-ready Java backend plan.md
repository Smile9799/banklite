# 30-day banking-ready Java backend plan

Dec 14, 2026 · @Slime

One project, BankLite, built a piece at a time over 30 days, covering the Spring, Kafka, microservices and Kubernetes skills South African banks hire for. Claude reviews your work at the end of each week.

## How it works

Plan on about 1.5 hours on weekdays and 3 to 4 hours on weekend days. Day numbers aren't calendar dates, so if you miss a day, pick up where you stopped.

- **One repo.** Create a public GitHub repo called `banklite` on Day 1. Every day's work lands there as small commits with clear messages.
- **Weekly review (Days 7, 14, 21, 30).** Send me the repo link in this chat, or paste the code. I review it as a senior engineer at a bank would: what's solid, what would fail in production, and what to fix before moving on. Then I ask you 5 interview-style questions on that week's topics.
- **Fix before you move on.** Clear anything I mark as must-fix before you start the next week.
- **Stuck for more than 30 minutes?** Ask me. Explain what you tried, and I'll give you a hint before an answer.
- **Comment here.** Leave comments on any day in this doc and I'll answer them in the thread.

## The project: BankLite

BankLite is a small banking backend you build across the 30 days. Each week adds a layer, and by Day 30 it looks like the systems SA banks run.

&#32;

Requests come in through the gateway. The Accounts service records the transfer and an event goes to Kafka, which Ledger and Notifications consume independently.

## Week 1 — Modern Java and a production-grade Spring Boot service

By Day 7, the Accounts service runs on PostgreSQL and is secured, with clean REST endpoints for accounts and transfers.

- [ ] **Day 1 — Set up.** Create the `banklite` repo and a Spring Boot 3 project on Java 21 with Maven. Run PostgreSQL in Docker Compose. Write a README that says what BankLite is.
- [ ] **Day 2 — Modern Java.** Practise records, sealed interfaces, pattern matching for `switch`, text blocks and virtual threads. Model `Account`, `Money` and `TransactionType` with them.
- [ ] **Day 3 — Spring Data JPA and Hibernate.** Build `Account` and `Transaction` entities and repositories, with Flyway migrations. Use `BigDecimal` for money, never `double`.
- [ ] **Day 4 — REST API design.** Add endpoints to open an account, get a balance and list transactions. Use DTOs, Bean Validation, a global `@ControllerAdvice` error handler and OpenAPI docs.
- [ ] **Day 5 — Transfers done right.** Add `POST /transfers` with `@Transactional`, pessimistic or optimistic locking, and an `Idempotency-Key` header, so a retried request never moves money twice.
- [ ] **Day 6 — Spring Security.** Secure the API with OAuth2 resource server and JWT (Keycloak in Docker). Add role-based access so customers see only their own accounts.
- [ ] **Day 7 — Review 1.** Tidy the code, update the README, then send me the repo for review.

## Week 2 — Testing and Kafka

By Day 14, every transfer publishes an event to Kafka, a Notifications service consumes it reliably, and both services have real tests.

- [ ] **Day 8 — Testing properly.** Write JUnit 5 and Mockito unit tests for the transfer logic, plus `@WebMvcTest` slice tests for the controllers. Measure coverage with JaCoCo.
- [ ] **Day 9 — Testcontainers.** Write integration tests against real PostgreSQL in a container. Test the double-submit case for idempotent transfers.
- [ ] **Day 10 — Kafka fundamentals.** Run Kafka in Docker Compose (KRaft mode). Learn topics, partitions, offsets, consumer groups, keys and ordering with the CLI tools, before any Spring.
- [ ] **Day 11 — Spring Kafka producer.** Publish a `TransferCompleted` event on every transfer, keyed by account ID so events for one account stay in order.
- [ ] **Day 12 — Transactional outbox.** Write events to an outbox table in the same database transaction as the transfer, then relay them to Kafka. This is how banks avoid sending an event for money that never moved.
- [ ] **Day 13 — Reliable consumer.** Build the Notifications service: an idempotent consumer, retries with backoff, and a dead-letter topic. Test it with Testcontainers Kafka.
- [ ] **Day 14 — Review 2.** Send me the repo. Expect questions on delivery guarantees (at-least-once and exactly-once), ordering and the outbox.

## Week 3 — Microservice patterns, resilience and observability

By Day 21, BankLite is a set of services behind a gateway that survives failures, and you can trace any transfer end to end in Grafana. This week builds on the observability work you already do.

- [ ] **Day 15 — Split the services.** Add a Ledger service that keeps double-entry records from Kafka events. Read up on service boundaries, database-per-service and why shared databases hurt.
- [ ] **Day 16 — API gateway.** Put Spring Cloud Gateway in front, with routing, JWT checks at the edge and rate limiting.
- [ ] **Day 17 — Resilience.** Add Resilience4j circuit breakers, retries and timeouts on service-to-service calls. Make Ledger slow on purpose and watch the circuit open.
- [ ] **Day 18 — Sagas.** Model a transfer between two services as a saga with compensating steps. Compare choreography (events) with orchestration.
- [ ] **Day 19 — Observability, done Java-style.** Wire up Spring Boot Actuator, Micrometer and OpenTelemetry tracing. Send metrics to Prometheus and traces to Grafana Tempo, and build a dashboard for transfer rate, error rate and p95 latency.
- [ ] **Day 20 — RabbitMQ day.** Rebuild the notification flow on RabbitMQ with exchanges, queues and routing keys. Write half a page in the README on when you'd choose RabbitMQ over Kafka.
- [ ] **Day 21 — Review 3.** Send me the repo plus a screenshot of your Grafana dashboard. Expect system-design questions.

## Week 4 — Kubernetes, CI/CD, cloud and the banking domain (Days 22–30)

By Day 30, BankLite runs on Kubernetes, ships through a pipeline with quality gates, and you can explain it in an interview the way a bank expects.

- [ ] **Day 22 — Kubernetes basics.** Run a local cluster with kind or minikube. Learn Pods, Deployments, Services, ConfigMaps and Secrets. Deploy the Accounts service.
- [ ] **Day 23 — Kubernetes for real services.** Add liveness and readiness probes (backed by Actuator), resource requests and limits, and a HorizontalPodAutoscaler. Package everything with Helm or Kustomize.
- [ ] **Day 24 — CI/CD.** Set up GitHub Actions to build, test, run JaCoCo and SonarQube (or SonarCloud) quality gates, build images and push them to a registry.
- [ ] **Day 25 — One cloud.** Pick AWS or Azure. Learn the core services a Java team touches: compute (EKS/AKS), managed Postgres, Kafka (MSK/Event Hubs), secrets and IAM. Start the associate certification path.
- [ ] **Day 26 — Banking domain.** Study POPIA basics, PCI DSS at a high level, audit logging, data masking in logs, and why banks care about idempotency, reconciliation and immutable ledgers. Add audit logs and PII masking to BankLite.
- [ ] **Day 27 — Security hardening.** Run dependency scanning (OWASP Dependency-Check or Dependabot), keep secrets out of code, and review the OWASP API Security Top 10 against your endpoints.
- [ ] **Day 28 — Polish.** Write the final README with an architecture diagram, a "how to run it" section and the design decisions you made. Record a 3-minute demo.
- [ ] **Day 29 — Interview prep.** Do a mock interview with me: system design ("design a payments platform"), Kafka, Spring and a behavioural round using your Truworths production-support stories.
- [ ] **Day 30 — Final review.** Send me the repo. Then we add a Projects section to your resume and update LinkedIn with your new skills.

## Review checklist

Each weekly review scores the same six areas, so you can see yourself improve from week to week.

| Area | What I check |
| --- | --- |
| Correctness | Money never created or lost; transfers idempotent; transactions and locking right |
| Design | Clear layers, sensible service boundaries, no logic in controllers, DTOs at the edges |
| Tests | Meaningful unit and integration tests, edge cases covered, tests that would catch a real bug |
| Production readiness | Error handling, timeouts, retries, health checks, config outside code |
| Security | Auth on every endpoint, no secrets in the repo, no PII in logs, input validated |
| Communication | Commit messages, README, and how well you explain your choices in the questions round |

Each area gets a rating of must-fix, should-fix or solid. Clear the must-fix items before the next week starts.

## Resources

Start with official docs and guides. They're free and current.

- [Spring guides](https://spring.io/guides) and the [Spring Boot reference](https://docs.spring.io/spring-boot/index.html)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/) and the [Spring for Apache Kafka reference](https://docs.spring.io/spring-kafka/reference/)
- [Testcontainers guides](https://testcontainers.com/guides/)
- [Resilience4j documentation](https://resilience4j.readme.io/docs)
- [Kubernetes tutorials](https://kubernetes.io/docs/tutorials/)
- [RabbitMQ tutorials](https://www.rabbitmq.com/tutorials)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [Microservices patterns](https://microservices.io/patterns/) (outbox, saga, API gateway)
