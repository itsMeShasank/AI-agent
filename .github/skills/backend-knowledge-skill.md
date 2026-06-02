# Backend Knowledge Skill

## Purpose

Provides backend engineering standards and implementation guidance for:

* Java
* Spring Boot
* Kafka
* MongoDB

This skill must be used for backend feature development, enhancement, and bug-fix workflows.

---

# Core Architectural Rules

* Follow layered architecture:

    * Controller → request/response handling only
    * Service → business logic
    * Repository → database interaction

* Do not place business logic in controllers

* Do not expose database entities directly in APIs

* Use DTOs for request/response contracts

* Prefer extending existing services over creating new components

* Maintain backward compatibility unless explicitly stated

* Before generating a new implementation:
  - Search for similar existing implementations
  - Reuse existing coding and architectural patterns
  - Prefer enhancing existing code over creating new files/components
  - Maintain consistency with nearby modules/features

---

# Java & Spring Boot Rules

* Follow existing project structure and naming conventions
* Reuse existing utilities, helpers, and exception handling patterns
* Use constructor injection
* Use Lombok only if already used in repository
* Keep methods focused and single-purpose
* Avoid unnecessary abstraction layers

## Validation

* Use appropriate validation annotations from Spring/Bean Validation based on business requirements and existing project patterns.

* Use Bean Validation annotations:
    * @Valid
    * @NotNull
    * @NotBlank
    * @Pattern
    * @Size
    * @NotEmpty

* Reuse existing validation approaches already present in repository.

* Business validation belongs in service layer

## Exception Handling

* Reuse existing exception hierarchy
* Use centralized exception handling if available
* Return consistent API error responses

* Follow existing custom exception handling patterns already implemented in repository.
* Reuse:
    - existing exception classes
    - error response structures
    - error codes
    - exception utility/builders

* Do not introduce new exception patterns unless explicitly required.

## Logging

* Log:

    * request start
    * important business events
    * failure scenarios

* Avoid excessive logging

* Never log secrets or sensitive data

* Follow existing logging conventions and patterns used in repository.

* Reuse:
    - existing logger style
    - log message structure
    - correlation/tracing mechanisms
    - business event logging patterns

* Avoid introducing inconsistent logging formats.

## Transactions

* Do not introduce transactional boundaries unnecessarily

* Use @Transactional only when:

    * multiple dependent write operations require consistency
    * existing repository/service patterns already use transactions
    * business operation integrity depends on atomic execution

* Prefer following existing transaction management patterns in repository


---

# MongoDB Rules

* Reuse existing repositories and query patterns
* Avoid unnecessary database calls
* Preserve document structure compatibility
* Avoid schema-breaking changes unless explicitly required
* Create custom queries when business requirements cannot be satisfied by existing methods
* Follow existing repository/query implementation style in codebase
* Keep queries efficient and maintainable

## Query Rules

* Prefer repository methods before custom queries
* Add indexes only when justified by access patterns

---

# Kafka Rules

* Reuse existing producers/consumers if applicable
* Maintain existing topic naming conventions
* Ensure event payload compatibility

## Producer Rules

* Publish events only after successful business operation
* Avoid duplicate event publishing

## Consumer Rules

* Handle retry and failure scenarios safely
* Ensure idempotent processing where applicable

## Event Design

* Keep events minimal and business-focused
* Avoid exposing internal implementation details in events

---

# Implementation Priorities

1. Reuse existing code
2. Extend existing services
3. Add minimal new logic
4. Create new components only if necessary
5. Avoid architectural redesign unless unavoidable

---

# Agent Constraints

* Generate incremental changes only
* Do not rewrite unrelated code
* Do not invent missing implementation details
* Explicitly state assumptions when context is insufficient
* Ask for clarification if critical information is missing
* Add concise and meaningful comments only for:
    - non-trivial business logic
    - complex conditions
    - custom queries
    - important implementation decisions
* Avoid redundant or obvious comments
