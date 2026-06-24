# pydomain-fastapi

**FastAPI Marshaller Extension for [pydomain](https://github.com/mgourlis/pydomain)**

> 🧪 **Status: Pre-implementation** — architectural constraints and design documented; no code yet.

## What It Is

`pydomain-fastapi` is a Boundary Translator (Marshaller) that connects the pure `pydomain` DDD/CQRS/ES domain core to the FastAPI web framework. It handles three responsibilities:

1. **DI resolution** — Wires FastAPI's `Depends()` to provide `CommandBus`, `QueryBus`, `UnitOfWork`, and `SagaManager`
2. **DTO parsing** — Validates HTTP payloads into `pydomain` `Command`/`Query` models
3. **Fault translation** — Catches `DomainError` subclasses → RFC 7807 problem details

## Installation

```bash
pip install pydomain-fastapi  # Not yet available
```

## Requirements

- Python ≥ 3.12
- [pydomain-lib](https://pypi.org/project/pydomain-lib/) ≥ 0.2.3
- FastAPI ≥ 0.138.0
- Pydantic ≥ 2.7

## License

MIT
