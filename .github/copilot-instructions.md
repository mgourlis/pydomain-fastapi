# `pydomain-fastapi` — FastAPI Marshaller Extension for pydomain

A Python 3.12+ FastAPI marshaller extension for the `pydomain` DDD/CQRS/ES library. It connects the pure domain core to the FastAPI web framework as a **Boundary Translator (Marshaller)** at Layer 02 (Presentation/Web). The core library is at `../pydomain/`; canonical DDD/CQRS/ES concept definitions live in `/home/mgourlis/knowledge/wiki-cqrs-ddd/wiki/`.

---

## Behavioral guidelines (Karpathy)

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

### 1. Think Before Coding
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so.
- If something is unclear, stop and ask.

### 2. Simplicity First
- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" that wasn't requested.
- If you write 200 lines and it could be 50, rewrite it.

### 3. Surgical Changes
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style.
- Remove only imports/variables/functions that **your** changes made unused.

### 4. Goal-Driven Execution
- Transform tasks into verifiable goals with a brief plan before starting.
- Weak criteria ("make it work") require clarification before proceeding.

---

## Project facts

| Item | Value |
|---|---|
| Python | ≥ 3.12 |
| Package name | `pydomain-fastapi` (PyPI) |
| Import name | `pydomain_fastapi` |
| Core dependency | `pydomain-lib` (≥ latest stable) |
| Install target | other Python projects (FastAPI extension library) |
| Validation | Pydantic v2 only (`pydantic>=2.7`) |
| FastAPI | ≥ 0.111.0 |
| Build backend | `hatchling` |
| Async | `async`/`await` throughout; use `anyio` for async tests |
| Linter | `ruff` (target `py312`) |
| Type checker | `mypy --strict` |

---

## Pydantic v2 rules

Always use Pydantic v2 APIs. Never use v1 compatibility shims.

| Need | v2 API |
|---|---|
| Immutable model | `model_config = ConfigDict(frozen=True)` |
| Mutable model | `model_config = ConfigDict(frozen=False)` |
| Private field (not serialised) | `PrivateAttr(default_factory=...)` |
| Copy with changes | `model.model_copy(update={...})` |
| Serialise to dict | `model.model_dump()` |
| Deserialise from dict | `MyModel.model_validate(data)` |
| Custom validators | `@field_validator` / `@model_validator` |
| Computed field | `@computed_field` |

`BaseModel` subclasses **must not** mix `frozen=True` fields with `PrivateAttr` mutation unless the private attribute itself is mutable (list, dict).

---

## Architectural constraints (non-negotiable)

These are the Hard Constraints from `CLAUDE.md`. Never violate them.

### C1. Archetype Purity
This extension is a **Marshaller** only. If functionality crosses into Adapter or Decorator territory, it must be split into a separate package.

### C2. Zero Infrastructure Imports in Domain
The core `pydomain` library must never import this extension. The domain stays zero-dependency on web frameworks.

### C3. No Horizontal Coupling
Never `import pydomain_sqlalchemy` or any sibling extension. All wiring flows through `typing.Protocol` contracts defined in the application layer.

### C4. Pydantic v2 Exclusivity
No v1 compatibility shim. Use `model_validate`, `model_dump`, `ConfigDict` exclusively.

### C5. Registration Pattern
Expose `register_extension(registry, **kwargs)`. Zero global state.

### C6. Operational Context via contextvars
`CorrelationId`, `TenantId`, `ActorId` propagate exclusively via `contextvars`. Never as explicit function arguments unless they are first-class domain primitives.

---

## Extension responsibilities (the 3 Marshaller roles)

This extension does exactly three things:

### 1. DI Resolution (`routing.py`)
Wire FastAPI's `Depends()` to provide `pydomain` infrastructure to route handlers:
- `CommandBus` — dispatch commands
- `QueryBus` — dispatch queries
- `UnitOfWork` — transactional boundary

Pattern: use FastAPI dependency callables that resolve these from the application's composition root (built via `pydomain`'s `bootstrap()`).

### 2. DTO Parsing (`marshalling.py`)
Validate incoming HTTP payloads into `pydomain` `Command` and `Query` models:
- Commands are `BaseModel` with `frozen=True`, `extra="forbid"`
- Queries are `BaseModel` with `frozen=True`, `extra="forbid"`
- Use `model_validate(request_body)` — never pass raw dicts to the domain
- Reject invalid payloads with 422 before they reach the domain

### 3. Fault Translation (`faults.py`)
Catch `pydomain` domain exceptions and translate to HTTP responses:
- `ConcurrencyError` → 409 Conflict
- `SpecificationError` → 422 Unprocessable Entity
- `DomainError` (generic) → 400 Bad Request or 422
- Use RFC 7807 problem details format
- Reference pattern: `../pydomain/docs/diataxis/how-to/ddd/handle-domain-errors.md`

### Supporting components

**Context Propagation** (`context.py`)
- Extract `CorrelationId`, `TenantId`, `ActorId` from inbound HTTP headers
- Set in `contextvars` before dispatch
- Propagate correlation context for Queries (which lack `correlation_id`/`causation_id` fields)

**Middleware** (`middleware.py`)
- Tracing header extraction (traceparent, tracestate)
- Request-scoped contextvar lifecycle management

---

## pydomain core concepts (relevant subset)

This extension does **not** implement DDD building blocks — it marshals them. Know these `pydomain` concepts because you'll wire them into FastAPI:

**Command** — Frozen Pydantic model, imperative mood (`PlaceOrder`). `Command[TResult]` generic. One handler per command type.

**Query** — Frozen Pydantic model, descriptive name (`GetOrder`). `Query[TResult]` generic. Read-only; no side effects.

**CommandBus** — Routes command → handler. `register(CommandType, handler)`, `dispatch(command)`.

**QueryBus** — Routes query → handler. Same pattern as CommandBus.

**UnitOfWork** — Context manager providing repository access + atomicity. `commit()` persists changes then publishes domain events.

**DomainError** — Catch-all base for business rule violations. Subclasses: `ConcurrencyError`, `SpecificationError`.

**Repository** — `typing.Protocol` (not ABC). `FakeRepository` for tests.

Full definitions: `/home/mgourlis/knowledge/wiki-cqrs-ddd/wiki/` and `../pydomain/docs/`.

---

## File & naming conventions

```
src/
  pydomain_fastapi/
    __init__.py          # Public API: register_extension(), exception handlers
    routing.py           # FastAPI Depends() wiring (CommandBus, QueryBus, UnitOfWork)
    marshalling.py       # HTTP payload → Command/Query DTO parsing
    faults.py            # DomainError → RFC 7807 problem details translation
    context.py           # contextvars propagation (CorrelationId, TenantId, ActorId)
    middleware.py         # Tracing header extraction, request context lifecycle
```

**Naming rules:**
- No `utils.py`, `helpers.py`, `common.py`.
- No `schemas.py` — Pydantic models go in their role-specific file.
- Use `pydomain` Ubiquitous Language for domain concepts (commands, queries, errors).
- Concrete FastAPI implementations use FastAPI-specific naming (`FastAPICommandBus`, `FastAPIExceptionHandler`).

---

## What NOT to do

- **Don't import FastAPI in domain code.** The domain layer must never see `Request`, `Response`, `HTTPException`, or `Depends`.
- **Don't import sibling pydomain extensions** (`pydomain-sqlalchemy`, `pydomain-eventstream`, etc.).
- **Don't pass raw dicts to the domain.** Always validate through `model_validate()` first.
- **Don't pass operational context as function arguments.** Use `contextvars`.
- **Don't use global state for extension registration.** Use `register_extension(registry, **kwargs)`.
- **Don't use Pydantic v1 APIs** (`__fields__`, `schema()`, `parse_obj()`, `validator`, `root_validator`).
- **Don't write implementation code before Discovery + Research phases complete** (see `CLAUDE.md` DRAFT pipeline).
- **Don't assume CQRS implies Event Sourcing.** They are independent patterns; this extension supports both.

---

## Testing conventions

- `tests/test_routing.py` — DI wiring tests using FastAPI `TestClient`
- `tests/test_marshalling.py` — DTO parsing and validation edge cases
- `tests/test_faults.py` — DomainError → HTTP status code mapping
- `tests/test_context.py` — contextvars propagation from headers to dispatch
- `tests/test_middleware.py` — tracing header extraction
- Use `pytest-anyio` + `anyio` for async tests (`asyncio_mode = "auto"`).
- Use FastAPI's `TestClient` for integration tests.
- Use `FakeRepository` and `FakeUnitOfWork` from `pydomain` for handler tests.
- Never mock what you don't own. Use fakes.

---

## References

- pydomain core docs: `../pydomain/docs/`
- pydomain-fastapi CLAUDE.md: `CLAUDE.md`
- pydomain-fastapi REFERENCE.md: `REFERENCE.md`
- Wiki (DDD/CQRS/ES theory): `/home/mgourlis/knowledge/wiki-cqrs-ddd/wiki/`
- FastAPI template (implementation patterns): `/home/mgourlis/Development/Microservice/Fast-api-rest-cqrs-ddd-event-sourcing-template/ddd-core/`
- Pydantic v2 docs (Context7 ID): `/pydantic/pydantic`
- FastAPI docs (Context7 ID): `/fastapi/fastapi`
