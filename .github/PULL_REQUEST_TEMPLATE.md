## Summary

<!-- 1-3 bullets describing what this PR does -->

-

## YouTrack Issue

Closes #

## Type of Change

- [ ] `feat` — New capability
- [ ] `fix` — Bug fix
- [ ] `refactor` — Code restructuring (no behavior change)
- [ ] `test` — Adding or updating tests
- [ ] `docs` — Documentation changes
- [ ] `chore` — Tooling, CI, config

## Extension Layer Check

- [ ] Changes are in the correct component (`routing/`, `marshalling/`, `faults/`, `context/`, `middleware/`)
- [ ] No FastAPI imports leak into core pydomain domain layer
- [ ] No horizontal coupling with other `pydomain-*` extensions
- [ ] Only Pydantic v2 APIs used (no v1 shims)
- [ ] Operational context propagated via `contextvars` only
- [ ] Extension exposes `register_extension(registry, **kwargs)` — no global state

## Test Plan

- [ ] New unit tests added for marshaller logic
- [ ] All existing tests pass (`make test`)
- [ ] Lint passes (`make lint`)
- [ ] Type check passes (`make type`)

## Checklist

- [ ] Commit messages include YouTrack issue ID (`feat(DCE-XX):`)
- [ ] Public API is backward-compatible (this is a library)
- [ ] `__init__.py` exports updated if new public symbols added
