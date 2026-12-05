# Tech Debt & Engineering Health Dimensions

Use these 9 dimensions in Phase 2. Cite `path/to/file.ext:LINE` for every finding.

## 1. Architectural Decay
- Circular dependencies, layering violations (e.g., UI/routes importing DB internals directly).
- God files (`>500` LOC) and god functions handling multiple unrelated responsibilities.
- Duplicated logic across 3+ sites where a shared helper should exist.
- Unused abstractions (wrappers/factories with 1 caller) and dead code (unused exports, unreachable branches, stale commented-out blocks).

## 2. Consistency Rot
- Multiple ways of doing the same thing (HTTP clients, error shapes, logging, config loading, validation, date/timezone handling).
- Naming drift and folder structures that no longer reflect what the code does.

## 3. Type & Contract Debt
- `any`, `unknown` casts, `as any`, `# type: ignore`, unchecked assertions, loose dicts/maps.
- Untyped API boundaries or missing schema validation at trust boundaries.

## 4. Test Debt
- Run existing test/coverage commands if available; identify gaps on critical and high-churn paths.
- Tests asserting implementation details (mock call counts) instead of observable behavior.
- Skipped (`it.skip`, `@pytest.mark.skip`), flaky, or assertion-free tests.

## 5. Dependency & Config Debt
- Known CVEs (`npm audit`, `pip-audit`, `cargo audit`, `govulncheck`).
- Unused or duplicate dependencies doing the same job.
- Env var sprawl: referenced in code but undocumented, or inconsistent defaults across environments.

## 6. Performance & Resource Hygiene
- N+1 queries, unbounded queries (`SELECT` without `LIMIT`/streaming on large tables), sync/blocking I/O on async hot paths.
- Uncleaned listeners, timers, file handles, or DB connections; unnecessary serialization/cloning.

## 7. Error Handling & Observability
- Swallowed exceptions (`catch (e) {}`), blanket catches hiding bugs, fire-and-forget callbacks returning `200 OK` before async work is accepted.
- Errors logged without context or returned with inconsistent shapes; missing structured logs on critical paths.

## 8. Security Hygiene
- Hardcoded secrets, string-concatenated queries/commands, missing validation at trust boundaries, permissive CORS/auth, weak crypto. (Deepen with [vuln-patterns.md](vuln-patterns.md).)

## 9. Documentation Drift
- README/API docs claiming behavior that contradicts current code; comments contradicting adjacent logic; undocumented public APIs.

## Stack-Specific Tooling

Run relevant tools in parallel when already installed; note missing tools and continue:
- **TypeScript / JavaScript:** `npm audit`, `npx knip` (dead exports), `npx madge --circular` (cycles), `npx depcheck`, `tsc --noEmit`
- **Python:** `pip-audit`, `ruff check`, `vulture` (dead code), `pydeps --show-cycles`, `mypy --strict`
- **Rust:** `cargo audit`, `cargo udeps`, `cargo machete`, `cargo clippy -- -W clippy::pedantic`
- **Go:** `govulncheck`, `go vet`, `staticcheck`, `golangci-lint run`
