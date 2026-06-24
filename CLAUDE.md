# pydomain-fastapi — FastAPI Marshaller Extension

## About

**pydomain-fastapi** is a **Boundary Translator (Marshaller)** extension that connects the pure `pydomain` domain core to the FastAPI web framework. It is classified at **Layer 02: Presentation (Web)** and serves exactly one architectural archetype: translating external HTTP protocol concerns into domain primitives, and translating domain faults back into protocol-level responses.

> **Status:** Planned — no stable release yet. This document reflects architectural requirements and constraints, not a finalized API. See `purpose.md` for the full extension ecosystem blueprint.

The core `pydomain` library (sibling project at `../pydomain/`) provides the DDD/CQRS/ES building blocks. This extension wraps them for FastAPI without leaking a single framework detail into the domain. Built entirely on **Pydantic v2** — every domain concept is a `BaseModel`, giving validation, serialization, and type safety at the boundary.

| Item | Value |
|---|---|
| Archetype | Boundary Translator (Marshaller) |
| Layer | 02 — Presentation (Web) |
| Stability | Experimental (pre-implementation) |
| Python | ≥ 3.12 |
| Pydantic | ≥ 2.7 (v2 only; no v1 shim) |
| uuid-utils | ≥ 0.9 |
| FastAPI | ≥ 0.138.0 |
| Typing | PEP 484 strict; PEP 695 generics |
| Linter | `ruff` (target `py312`) + `mypy --strict` |
| Package | `pydomain-fastapi` (PyPI, independent from `pydomain-lib`) |

Full design details → `purpose.md` and `REFERENCE.md`.

---

## YouTrack Project

| Item | Value |
|---|---|
| Project | `DCE` (shortName) · `pydomain-fastapi` · `https://mgourlis.youtrack.cloud` |
| Timezone | `Europe/Athens` · User `admin` |

> Issue types, states, transitions, and KB access → use `youtrack-project` and `youtrack-issue-analyzer` skills.

## State-Driven Workflow

This project follows the **DRAFT pipeline** (Discovery → Research → Alignment → Frame → Tasks). Design precedes code; architectural decisions are captured as ADRs before implementation begins.

**Workflow rules:**
- Discovery and Research **must** complete before any code is written.
- After Alignment, architectural decisions are captured as ADRs via the `adr-writer` skill.
- Frame and Tasks produce structured output that feeds implementation.
- YouTrack state transitions via MCP tools — use `youtrack-state-propagation` for linked-issue consistency.

### DRAFT Pipeline Stages

| Stage | Skill(s) | Purpose |
|---|---|---|
| **D**iscovery | `discovery`, `question-map-generator`, `gap-analysis` | Define what to build. Produce a verified discovery brief. |
| **R**esearch | `research` | Investigate existing code, patterns, and constraints in `../pydomain/`. Blind to intent. |
| **A**lignment | `alignment` | Surface design opinions from research for human correction. Record decisions as ADRs. |
| **F**rame | `frame` | Vertical-slice implementation planning — phases that cross all layers end-to-end. |
| **T**asks | `tasks`, `task-creation` | Decompose phases into sized, dependency-mapped work items with acceptance criteria. |

### Key Skills

All 27 skills from `.claude/skills/` are available (identical set to `pydomain/.claude/skills/`). Most relevant to this extension:

| Skill | When to Use |
|---|---|
| `adr-writer` | Capture decisions this project makes (error-code mappings, DI patterns, FastAPI version lock) |
| `diataxis-writer` | Create/maintain this extension's docs in `docs/diataxis/` |
| `diagramming` | Architecture diagrams showing FastAPI → pydomain boundary flow |
| `documentation-writer` | Orchestrate ADR, diataxis, and diagram creation |
| `git-conventions` | Enforce branch naming, commit format, and merge strategy |
| `youtrack-project` | Manage DCE issues for this extension |

---

## Architectural Role & Constraints

### Role

This extension acts as a **Marshaller** at the system perimeter. Three responsibilities, exactly:

1. **DI resolution** — Wire FastAPI's `Depends()` to provide `CommandBus`, `QueryBus`, `UnitOfWork`, and `SagaManager` to route handlers.
2. **DTO parsing** — Validate HTTP payloads into `pydomain` `Command`/`Query` models (Pydantic v2 `BaseModel`, `frozen=True`, `extra="forbid"`).
3. **Fault translation** — Catch `DomainError` subclasses → RFC 7807 problem details.

#### Saga Accommodation

Sagas interact with the application layer through the same primitives this marshaller already handles — `Command` dispatch, `Query` dispatch, `DomainError` translation. The marshaller accommodates sagas transparently, without importing saga infrastructure:

| Transparently covered (same 3 roles) | Forbidden (orchestration belongs at Layer 11) |
|---|---|
| Saga commands (`StartOnboarding`) → DTO parsing + DI resolution of `CommandBus` | Orchestrating saga state machines |
| Saga status queries (`GetSagaState`) → DTO parsing + DI resolution of `QueryBus` | Implementing compensation logic |
| Saga errors (`SagaTimeoutError`) → fault translation to HTTP | Holding saga state |
| Suspend/resume endpoints → dispatch commands via `CommandBus` | Importing saga-specific infrastructure (`pydomain-saga-*`) |

`SagaManager` is provided through DI like any other application-layer dependency — it is the same mechanism applied to one more `pydomain` infrastructure component. No new responsibility, no horizontal coupling.

### Non-Negotiable Constraints

1. **Archetype Purity** — Marshaller only. If functionality crosses into Adapter or Decorator territory, split into a separate package.
2. **Zero Infrastructure Imports in Domain** — The core `pydomain` library must never import this extension.
3. **No Horizontal Coupling** — Forbidden: `import pydomain_sqlalchemy` or any sibling extension. All wiring flows through `typing.Protocol` contracts.
4. **Pydantic v2 Exclusivity** — No v1 compatibility shim. Use `model_validate`, `model_dump`, `ConfigDict` exclusively.
5. **Registration Pattern** — Expose `register_extension(registry, **kwargs)`. Zero global state.
6. **contextvars Propagation** — `CorrelationId`, `TenantId`, `ActorId` propagate exclusively via `contextvars`. Extract tracing headers from inbound HTTP requests → set in `contextvars` before dispatch.

Sources: `purpose.md`; `../pydomain/docs/adr/ADR-001-*`, `ADR-002-*`, `ADR-021-*`, `ADR-047-*`.

### Extension Litmus Test (7-Point Gate)

Before any release, all 7 criteria must pass:

1. Domain layer does not import FastAPI
2. Application layer interaction via `typing.Protocol` only
3. FastAPI request/response objects never leak into domain
4. Works correctly with `Command`, `Query`, `DomainEvent`, `CommandResult`, `QueryResult`
5. Async route handlers throughout (`Repository` port is async)
6. Testable with `FakeRepository`
7. `mypy --strict` does not hang on type annotations

### Known Architectural Tensions

Open design questions. Resolve before stable release; capture each as an ADR.

- **DomainError → HTTP Status Mapping:** `ConcurrencyError` → 409, `SpecificationError` → 422, `DomainError` → 400/422. Reference: `../pydomain/docs/diataxis/how-to/ddd/handle-domain-errors.md`. Finalize → capture as ADR.
- **Query Tracing ID Propagation:** `Queries` lack `correlation_id`/`causation_id`. Tracing for read path relies on `contextvars`. This extension sets context from inbound HTTP headers.
- **MessageContext contextvars:** Pending resolution in core `pydomain`. Do not assume either outcome.

### Pre-Ship Checklist

- [ ] `mypy --strict` passes with zero errors
- [ ] All inputs crossing the boundary are validated before reaching the domain
- [ ] No credential leakage in logs or error messages
- [ ] Structured logs emitted with correlation IDs
- [ ] Failures caught, logged, and surfaced gracefully (never silently swallowed)
- [ ] Cross-environment rendering (Python ≥ 3.12, all supported OS platforms)
- [ ] Protocol conformance: every method in claimed `Protocol` is satisfied

---

## Git Conventions

### Branching Model

`feature/*` → `dev` → `staging` → `main` (GITFlow variant)

| Branch | Purpose | Merges into |
|---|---|---|
| `feature/DCE-XX-*` | Per-issue development | `dev` via PR (squash and merge) |
| `hotfix/*` | Emergency fix from `main` | `main` via PR (squash and merge) |
| `release/v*` | Major release with breaking changes | `main` via PR (merge commit) |
| `dev` | Integration (default) | `staging` via PR (merge commit) |
| `staging` | Pre-release verification | `main` via PR (merge commit) |
| `main` | Release branch | — (tagged only, auto-publishes to PyPI) |

### Commit Format

Every commit **must** start with `DCE-NN:` for YouTrack auto-linking and follow Conventional Commits:

```
DCE-NN: <type>(<optional-scope>): <description>

<optional body — what and why>

Co-Authored-By: Claude <noreply@anthropic.com>
```

**Types:** `feat`, `fix`, `perf`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `build`, `revert`
  - `feat`/`fix`/`perf` appear in the changelog; all others are filtered out.
  - Add `!` after type/scope for breaking changes (e.g. `DCE-NN: feat(api)!: change error response format`).

**Merge strategy:**
  - `feature/*` → `dev`: **Squash and merge**
  - `dev` → `staging` / `staging` → `main`: **Create a merge commit**
  - `hotfix/*` → `main`: **Squash and merge**
  - `release/v*` → `main`: **Create a merge commit**

**Rules:** Always start with `DCE-NN:`. One logical change per commit. Imperative mood.

> PR creation, GitHub templates, pre-commit hooks → `@.claude/skills/git-conventions/SKILL.md`

---

## On-Demand Reference

For version pins, core doc lookup paths, skill quick-reference, and documentation conventions, read `REFERENCE.md` in this directory. Load it when a task needs specifics — don't keep it in context otherwise.
