---
name: domain-driven-design
description: Use when turning a PRD into code, modeling business domains, or refactoring anemic CRUD into rich domain models.
metadata:
  related_skills: prd-review, system-design, agentic-system-design
  tags: "engineering, architecture, design"
---

# Domain-Driven Design (DDD) Execution Guide

**Produces (domain brief):** glossary (ubiquitous language), bounded contexts + context map, aggregates with invariants, commands and events. Consumers: [system-design](../system-design/SKILL.md), [agentic-system-design](../agentic-system-design/SKILL.md). Recommended input: approved PRD from [prd-review](../prd-review/SKILL.md).

Most software fails as a **modeling** problem (lost alignment with the business), not a tooling problem. Keep the business domain at the center of design decisions, not the database schema or the latest framework. Collaborate with domain experts across the lifecycle, not only at kickoff. DDD is not a silver bullet: it does not generate code and will not magically fix a legacy monolith. It is orthogonal to monolith vs microservices; what matters is that the model reflects real-world rules and language and can evolve safely.

Sources: ByteByteGo, [Domain-Driven Design (DDD) Demystified](https://blog.bytebytego.com/p/domain-driven-design-ddd-demystified) (public preview; full article paywalled at time of edit).

## 1. Viability & Complexity Gate
Before applying full DDD ceremony, evaluate whether the problem justifies it:
- **Use Full DDD** when business rules are complex, invariants must be strictly protected, or multiple subdomains interact. Especially when the domain is non-trivial and keeps evolving, multiple teams overlap on the same concepts, or code must reflect real-world behavior rather than technical constructs.
- **Use Light DDD** (rich entities + clear module boundaries, skip event sourcing/CQRS) for moderately complex core features.
- **Use Plain CRUD** if the task is simple data entry, reporting, or generic utility logic. State clearly when DDD is overkill.
- **Distill effort:** spend Full DDD on the **core** subdomain (competitive differentiator); keep **supporting** subdomains adequate; buy or wrap **generic** subdomains (auth, notifications, and similar) instead of modeling them deeply.

## 2. Strategic Design Principles (Model First, Code Second)
Never jump straight to database schemas or controllers. Establish these artifacts first:
- **Ubiquitous Language:** Extract exact domain nouns and verbs from the PRD or domain docs (`GLOSSARY.md`), with domain experts. Use these exact terms in class names, method signatures, events, and tests **inside one Bounded Context**. Reject generic technical names like `DataManager`, `Processor`, or `Helper`. The same word (for example `Customer` or `Order`) may mean different things in different contexts; do not force one global vocabulary.
- **Bounded Contexts:** Identify which domain owns the change. Inside a context, terms and rules have one meaning. Never share domain models directly across contexts.
- **Context Mapping:** Define explicit integration boundaries between contexts using an **Anti-Corruption Layer (ACL)**, **Published Language (Events/DTOs)**, or **Customer-Supplier** contracts. Prefer ACL when protecting a core model from a foreign or legacy shape; Conformist only when deliberately adopting an upstream model; Separate Ways when duplication beats a bad integration. A microservice boundary is not automatically a Bounded Context (and the reverse is also false).

## 3. Tactical Design Practices
When writing or refactoring code, enforce these structural rules:

### Aggregates & Entities
- **Entities** have identity and lifecycle; equality is by ID. **Value Objects** have no identity; equality is by value.
- **Protect Invariants:** Every business rule that must *always* hold true belongs inside the **Aggregate Root**, never in controllers or application services.
- **Keep Aggregates Small:** Group only the entities and value objects required to enforce immediate transactional consistency.
- **Reference by Identity:** Aggregates must reference other aggregates by ID only, never by direct object reference.
- **One Transaction = One Aggregate:** Modify a single aggregate per transaction. Propagate side effects across aggregates asynchronously via Domain Events.

### Value Objects
- **Eliminate Primitive Obsession:** Wrap domain concepts with validation or behavior (e.g., `Money`, `EmailAddress`, `DateRange`, `OrderId`) in immutable **Value Objects**.
- **Self-Validating:** Validate invariants inside the Value Object constructor/factory so invalid states cannot exist in memory.

### Intent-Driven Behavior (No Anemic Models)
- **Ban Public Setters:** Do not expose `setStatus(...)` or raw property mutations.
- **Express Business Intent:** Expose methods named after domain commands (e.g., `order.submit()`, `invoice.markAsPaid()`, `subscription.cancel(reason)`).

### Domain Events
- **Record Facts in Past Tense:** Emit immutable events when state changes (e.g., `OrderSubmitted`, `PaymentCaptured`).
- **Decouple Side Effects:** Use domain events to trigger notifications, read-model updates, or cross-context workflows.

### Domain Services & Factories
- **Domain Service:** Use only for domain logic that does not naturally belong to a single Aggregate (multi-aggregate rules expressed in ubiquitous language). Keep it pure of infrastructure.
- **Factory:** Use when creating an Aggregate needs multi-step invariant checks or policy; hide construction complexity behind a named factory or factory method on the Aggregate Root.

### Architectural Boundaries (Hexagonal / Clean Separation)
- **Dependency Rule:** Dependencies point inward. The `domain/` layer must have **zero dependencies** on frameworks, ORMs, HTTP clients, or database drivers.
- **Repositories:** Define repository interfaces in the domain layer (one per Aggregate Root) using collection semantics (`findById`, `save`). Keep persistence implementations in `infrastructure/`.
- **Application Services (Use Cases):** Keep application services thin. Their only job is to load an aggregate, invoke a domain method, persist via repository, and dispatch events.

## 4. Workflow Execution Steps
When invoked on a feature, PRD, or codebase task:
1. **Align Language:** List the Ubiquitous Language terms, Commands, Invariants, and Domain Events for the task with domain experts. Flag any ambiguities before writing code. Seed or update `GLOSSARY.md`.
2. **Map Boundaries:** Identify the target Bounded Context, classify core vs supporting vs generic, and record the context map (integrations and patterns). Verify no cross-context leakage occurs.
3. **Design the Domain Model:** Implement Value Objects, Entities, and Aggregate Roots with unit tests verifying every invariant and edge case *without* a database. Emit the **domain brief**: glossary, bounded contexts + context map, aggregates with invariants, commands and events.
4. **Wire Application & Infrastructure:** Implement thin Use Case handlers, Repository adapters, and API/UI entry points. (As a design phase, stop after step 3; run step 4 at implementation.)

## 5. Anti-Patterns to Reject
- Putting business validation inside HTTP controllers, UI forms, or SQL triggers.
- Generating database migrations/tables before modeling aggregate behavior.
- Creating a "God Aggregate" that loads an entire object graph.
- Allowing an application service to read fields from an entity, compute logic externally, and call setters back on the entity.
- Equating every microservice (or module) with a Bounded Context by default.
- Forcing one enterprise-wide model or glossary across contexts that disagree on meaning.
- Applying Full DDD ceremony to generic or plain-CRUD subdomains.
