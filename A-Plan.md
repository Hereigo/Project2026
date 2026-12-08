I want to be prepared to pass a matrix test to establish myself as a senior software developer in the development of dotnet web-based enterprise applications. How to quickly check my gaps and quickly prepare for the test?
---

A "skill matrix" test for a senior .NET web/enterprise developer usually rates you per area on a scale like **Aware → Can use → Can explain trade-offs → Can design and teach**. Seniors are expected to be at level 3–4 in the core areas. Here's a fast way to find your gaps and close them.

## Step 1: Rate yourself honestly (about 1 hour)

Score each row 0–4, where 0 means "never used" and 4 means "I could design it, defend it and mentor others". Any row below 3 is a gap.

| Area | What a senior is expected to answer |
|---|---|
| **C# / runtime** | async/await internals (state machine, `SynchronizationContext`, `ConfigureAwait`, deadlocks), `Task` vs `ValueTask`, GC generations and LOH, `IDisposable`/`IAsyncDisposable`, `Span<T>`/`Memory<T>`, records, pattern matching, generics variance, LINQ deferred execution |
| **ASP.NET Core** | Middleware pipeline order, DI lifetimes and captive dependencies, Minimal APIs vs Controllers, filters, model binding/validation, options pattern, configuration sources, hosted/background services, `IHttpClientFactory` |
| **Data / EF Core** | Change tracking, `AsNoTracking`, N+1 problems and fixes, migrations in CI/CD, concurrency tokens, transactions, raw SQL vs Dapper, indexes, isolation levels, reading query plans |
| **Architecture** | SOLID used pragmatically, Clean/Onion/Vertical Slice, DDD basics (aggregates, bounded contexts), CQRS and when not to use it, MediatR trade-offs, modular monolith vs microservices |
| **Distributed systems** | Messaging (RabbitMQ, Azure Service Bus, MassTransit), idempotency, outbox pattern, sagas, retries with Polly, circuit breakers, eventual consistency, caching (`IMemoryCache`, Redis, HybridCache) |
| **Security** | AuthN vs AuthZ, JWT/OAuth2/OIDC flows, policy-based authorization, OWASP Top 10 in .NET, secrets management (Key Vault), CORS, CSRF, Data Protection API |
| **Performance and observability** | Profiling (dotnet-trace, dotnet-counters), BenchmarkDotNet, structured logging (Serilog), OpenTelemetry, health checks, response caching, rate limiting |
| **Testing** | Unit vs integration tests, `WebApplicationFactory`, Testcontainers, mocking trade-offs, test pyramid, contract tests |
| **DevOps and cloud** | Docker multi-stage builds, CI/CD pipelines, Azure App Service/AKS basics, IaC awareness, blue-green and canary deployments, feature flags |
| **Frontend (if in scope)** | Blazor or a SPA framework (Angular/React), REST vs gRPC vs SignalR, API versioning |
| **Soft and senior skills** | Code review, estimation, mentoring, writing ADRs, dealing with tech debt, incident handling |

**Faster calibration:** for each row, try to explain the topic out loud for 2 minutes without notes, including a trade-off and a failure you've seen. If you can't, it's a gap.

## Step 2: Ask what the test looks like

Ask HR or the assessor for the **matrix itself or the competency list**. Most companies share it. Find out whether it is a quiz, a live coding task, a system-design interview or a code review exercise. Focus on the format they'll use.

## Step 3: A 10–14 day sprint (1.5–2 h/day)

1. **Days 1–3: your lowest core gaps.** These are usually async internals, DI lifetimes, the middleware pipeline and EF Core performance. Read the official Microsoft Learn docs on each, then write a 20-line repro for each tricky behaviour, for example a captive dependency or a sync-over-async deadlock.
2. **Days 4–6: build one small reference project.** A .NET 9/10 Web API with Clean or Vertical Slice architecture, EF Core with PostgreSQL, JWT auth, Polly, the outbox pattern with a message bus, OpenTelemetry, and integration tests using Testcontainers. One project covers about 70% of the matrix and gives you concrete stories to tell.
3. **Days 7–9: system design.** Practise 3–4 classic designs on paper, such as an order processing system, a multi-tenant SaaS or a notification service. Always cover scaling, consistency, failure modes and observability.
4. **Days 10–12: mock interviews.** Answer questions out loud and time yourself. Prepare 5 STAR stories from your own experience: a hard bug, a design decision, a disagreement, mentoring someone, a production incident.
5. **Days 13–14: review only the weak spots.** Don't learn new topics at this point.

## Senior-level answering pattern

Assessors grade on **trade-offs**, not definitions. Structure every answer as:

**what it is → when I'd use it → when I wouldn't → what goes wrong in production.**

For example: "CQRS separates reads from writes. I'd use it when read models diverge heavily from the write model. I'd skip it in plain CRUD apps. The pitfalls are eventual-consistency bugs and accidental complexity."

## How I can help right now

- **Diagnostic quiz:** I ask you about 25 graded questions across the matrix, score your answers and give you a gap list.
- **An interactive self-assessment page** with sliders per area and an auto-generated study plan.
- **Scaffolding the reference project** from Step 3 in this repo, so you learn by building it.

Which one would you like? Starting with the diagnostic quiz is the quickest way to find your real gaps.
