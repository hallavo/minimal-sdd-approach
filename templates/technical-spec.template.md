# Technical Spec — <Feature name>

## Business requirements

> **When to include:** Include this section for new features, significant behavior changes, and cross-service work. Skip it for bug fixes, dependency updates, minor config changes, and documentation-only updates.

### Background

- Why does this work exist? What business problem or customer need drives it?

### Who this is for

- Describe the end users or customer segments affected, in plain language.
- If there are distinct groups with different needs, describe each separately.

### What users can do

- Describe the new or changed capability from the user's perspective, without technical implementation detail.

### Why now

- What is the cost of not doing this? What pain does it solve or opportunity does it unlock?

---

## Table of contents

- [1. Purpose and scope](#1-purpose-and-scope)
- [2. Non-goals](#2-non-goals)
- [3. Current state](#3-current-state)
- [4. Proposed solution](#4-proposed-solution)
- [5. Architecture](#5-architecture)
- [6. Data model](#6-data-model)
- [7. APIs and contracts](#7-apis-and-contracts)
- [8. Integrations](#8-integrations)
- [9. Security and privacy](#9-security-and-privacy)
- [10. Observability](#10-observability)
- [11. Migration and rollout](#11-migration-and-rollout)
- [12. Testing strategy](#12-testing-strategy)
- [13. Risks and mitigations](#13-risks-and-mitigations)
- [14. Acceptance criteria](#14-acceptance-criteria)

## 1. Purpose and scope

- What are we building?
- Who is it for?
- What is in scope for this iteration?

## 2. Non-goals

- Explicitly list what is not being built now.

## 3. Current state

- What exists today?
- Pain points / constraints.
- Relevant files/modules/services (link if helpful).

## 4. Proposed solution

- High-level approach.
- Key design decisions and why.
- Alternatives considered.

## 5. Architecture

Describe the system boundaries and data flow. Include diagrams if useful.

```mermaid
flowchart TD
  User[User] --> EntryPoint[EntryPoint]
  EntryPoint --> ServiceA[ServiceA]
  ServiceA --> DataStore[DataStore]
```

## 6. Data model

- Entities/tables/topics/events.
- Schema changes.
- Backward/forward compatibility.

## 7. APIs and contracts

- Public/internal APIs.
- Request/response payloads.
- Versioning strategy.

## 8. Integrations

- External systems involved.
- What is sent/received.
- Failure modes and retries.

## 9. Security and privacy

- AuthN/AuthZ.
- Data classification.
- Secret handling (no secrets in repo).
- Threat model highlights.

## 10. Observability

- Logging, metrics, tracing.
- SLOs/alerts if relevant.

## 11. Migration and rollout

- Feature flags.
- Backfill/migration steps.
- Deployment sequencing.
- Rollback plan.

## 12. Testing strategy

- Unit tests.
- Integration tests.
- Contract tests.
- How to validate in feature environment.

## 13. Risks and mitigations

- Performance, cost, complexity, security, operational risks.
- Mitigations and fallbacks.

## 14. Acceptance criteria

- Concrete, testable bullet points.
