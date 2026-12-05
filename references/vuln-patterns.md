# Source-Level Security & Bug-Hunting Patterns

Select only the classes relevant to the target's architecture from Phase 1. Always trace **source → boundary → sink → concrete impact**.

## 1. Access Control & Auth (IDOR / BOLA / BFLA / Auth Bypass)
- **Missing or mismatched checks:** Endpoints that check authentication (`requireAuth`) but omit resource-level authorization (`tenant_id` / `owner_id` scoping), or bulk/export/import endpoints that skip per-item checks.
- **Parameter/body override:** Can a request body field (`role`, `tenantId`, `userId`, `isAdmin`) override server-derived identity?
- **Inconsistent paths:** Alternative routes, GraphQL/gRPC/v1-legacy endpoints, or background jobs mutating the same resource with weaker checks.
- **Auth & token flaws:** JWT `alg:none` or `RS256→HS256` confusion, missing `exp`/`aud`/`iss` validation, OAuth `redirect_uri` / missing `state`, session fixation, password-reset token leakage or missing invalidation.

## 2. Injection & Unsafe Parsing
- **Direct & second-order sinks:** SQL/NoSQL (`$where`, `$regex`), OS commands (`exec`, `child_process`), SSTI, XXE, LDAP/XPath, DOM XSS, prototype pollution (`merge`/`assign` on untrusted keys).
- **Indirect / stored:** Data validated or escaped on write, then used unsafely in a later context (logs, exports, templates, dynamic `import()`, file paths).
- **Deserialization & archives:** `pickle`, `BinaryFormatter`, `yaml.load`, `ObjectInputStream`, zip-slip path traversal during archive extraction.

## 3. Resource, File & SSRF
- **Path traversal:** `path.join`/`resolve` with untrusted segments, symlinks, encoded sequences, null bytes.
- **SSRF:** Server-side fetches of user-supplied URLs (webhooks, avatars, previews, PDF renderers) without blocking private/link-local/IMDS IPs, or vulnerable to HTTP redirects and DNS rebinding.
- **TOCTOU & temp files:** Non-atomic check-then-act on files, permissions, or locks.

## 4. Business Logic, State Machines & Race Conditions
- **State machine skips:** Skipping steps, replaying completed flows, partial failure without rollback.
- **Race conditions:** Non-atomic check-then-act (coupons, balance/transfer, vote/redeem, quota enforcement) allowing double-spend or lost updates.
- **Numeric & type edge cases:** Negative/zero quantities, integer overflow, float precision loss in money math, `typeof null === 'object'` / array-vs-object coercion.

## 5. Feature Abuse & Data Leakage
- **Export/search/sort oracles:** Exports leaking cross-tenant/deleted/draft data; search/filter/sort revealing existence or values of hidden fields; error/timing differences enabling user enumeration.
- **Debug & internal exposure:** Unprotected `/debug`, `/metrics`, `/env`, `Actuator`, source maps, `.env`/`.git` exposure, stack traces in prod responses.

## 6. AI / LLM & Agentic Boundaries (when applicable)
- **Prompt & context injection:** Untrusted external content (docs, web pages, tool outputs, RAG corpus) concatenated into system/privileged instructions without isolation.
- **Tool & MCP capability creep:** Over-privileged tool schemas, missing confirmation on irreversible/external actions, path/command injection via model-controlled arguments.

## 7. Supply Chain, CI/CD & Secrets
- **CI/CD injection:** GitHub Actions `pull_request_target` + `${{ github.event... }}` interpolated into `run:` shells; unpinned third-party actions; overly broad OIDC/secret permissions.
- **Secrets & dependencies:** Hardcoded keys/tokens, secrets in git history or logs, unpinned lockfiles, namespace-squatting/dependency-confusion risks.

## 8. Regression & Diff Hunting (when reviewing changes)
- Did a refactor reorder middleware (e.g., moving validation/cors/rate-limit relative to auth)?
- Did a bug fix patch only one endpoint while leaving sibling routes or batch paths vulnerable?
- Were security checks, assertions, or error handlers weakened or removed?
