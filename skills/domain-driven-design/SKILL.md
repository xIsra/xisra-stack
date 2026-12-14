---
name: domain-driven-design
description: Use when turning a PRD into code, modeling business domains, or refactoring anemic CRUD into rich domain models.
metadata:
  related_skills: prd-review, system-design, agentic-system-design
---

# Domain-Driven Design (DDD) Execution Guide

## 1. Viability & Complexity Gate
Before applying full DDD ceremony, evaluate whether the problem justifies it:
- **Use Full DDD** when business rules are complex, invariants must be strictly protected, or multiple subdomains interact.
- **Use Light DDD** (rich entities + clear module boundaries, skip event sourcing/CQRS) for moderately complex core features.
- **Use Plain CRUD** if the task is simple data entry, reporting, or generic utility logic. State clearly when DDD is overkill.

## 2. Strategic Design Principles (Model First, Code Second)
Never jump straight to database schemas or controllers. Establish these artifacts first:
- **Ubiquitous Language:** Extract exact domain nouns and verbs from the PRD or domain docs (`GLOSSARY.md`). Use these exact terms in class names, method signatures, events, and tests. Reject generic technical names like `DataManager`, `Processor`, or `Helper`.
- **Bounded Contexts:** Identify which domain owns the change. Never share domain models directly across contexts.
- **Context Mapping:** Define explicit integration boundaries between contexts using an **Anti-Corruption Layer (ACL)**, **Published Language (Events/DTOs)**, or **Customer-Supplier** contracts.

## 3. Tactical Design Practices
When writing or refactoring code, enforce these structural rules:

### Aggregates & Entities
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

### Architectural Boundaries (Hexagonal / Clean Separation)
- **Dependency Rule:** Dependencies point inward. The `domain/` layer must have **zero dependencies** on frameworks, ORMs, HTTP clients, or database drivers.
- **Repositories:** Define repository interfaces in the domain layer (one per Aggregate Root) using collection semantics (`findById`, `save`). Keep persistence implementations in `infrastructure/`.
- **Application Services (Use Cases):** Keep application services thin. Their only job is to load an aggregate, invoke a domain method, persist via repository, and dispatch events.

## 4. Workflow Execution Steps
When invoked on a feature, PRD, or codebase task:
1. **Align Language:** List the Ubiquitous Language terms, Commands, Invariants, and Domain Events for the task. Flag any ambiguities before writing code.
2. **Map Boundaries:** Identify the target Bounded Context and verify no cross-context leakage occurs.
3. **Design the Domain Model:** Implement Value Objects, Entities, and Aggregate Roots with unit tests verifying every invariant and edge case *without* a database.
4. **Wire Application & Infrastructure:** Implement thin Use Case handlers, Repository adapters, and API/UI entry points.

## 5. Anti-Patterns to Reject
- Putting business validation inside HTTP controllers, UI forms, or SQL triggers.
- Generating database migrations/tables before modeling aggregate behavior.
- Creating a "God Aggregate" that loads an entire object graph.
- Allowing an application service to read fields from an entity, compute logic externally, and call setters back on the entity.
