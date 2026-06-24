---
name: Feature Request
about: A new capability or enhancement to be added to the FastAPI marshaller extension
title: "[Feature] "
labels: ["enhancement"]
---

## Summary

A clear description of the proposed capability.

## Motivation

Why is this needed? What problem does it solve?

## Proposed Solution

Describe your proposed approach.

## Affected Component

Which part of the extension does this affect?

- [ ] `routing/` — FastAPI Depends() wiring, DI resolution for CommandBus/QueryBus/UnitOfWork
- [ ] `marshalling/` — HTTP payload → Command/Query DTO parsing and validation
- [ ] `faults/` — DomainError → RFC 7807 problem details translation
- [ ] `context/` — contextvars propagation (CorrelationId, TenantId, ActorId)
- [ ] `middleware/` — Tracing header extraction, request context setup

## Acceptance Criteria

-
-

## Additional Context

Any relevant wiki articles (`DCE-A-XX`), YouTrack issues (`DCE-XX`), or external references.
