# `code-audit`

> **One source-first skill for full-spectrum code auditing** — unifying architectural tech-debt analysis, defensive trust-boundary security auditing, and bug-hunting triage discipline.

[![Agent Skills Standard](https://img.shields.io/badge/Agent%20Skills-SKILL.md-blue)](#install)
[![Harnesses](https://img.shields.io/badge/Harnesses-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20OpenCode-6f42c1)](#install)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](#credits--attribution)

---

## Why `code-audit`?

Most code-review prompts fail in one of three ways:
1. **Checklist noise** — flagging missing headers or style nits without tracing a real exploit or failure path.
2. **Inflated severity** — calling an unverified assumption (`"if this is multi-tenant..."`) a `High` or `Critical` bug.
3. **Blind refactoring** — recommending full rewrites without understanding git churn, load-bearing legacy code, or intentional trade-offs.

`code-audit` solves this by merging the strongest mechanisms from three specialized audit methodologies into a single, token-efficient skill:

| Upstream Inspiration | What `code-audit` Takes From It |
|---|---|
| **[`tech-debt-skill`](https://github.com/cooolbite/tech-debt-skill)** | Forced Phase 1 orientation (`git log` churn × largest files), 9 engineering-health dimensions, stack tooling, required *"Things That Look Bad But Are Actually Fine"*, repeat-run diffing, and no-rewrite discipline. |
| **[`cloudflare/security-audit-skill`](https://github.com/cloudflare/security-audit-skill)** | Focused vs. Full Repo operating modes, strict **Boundary & Result** rule, **Certainty vs. Severity** separation (`needs_validation` never gets a severity), and explicit coverage/skipped-scope accounting. |
| **[`Claude-BugHunter`](https://github.com/elementalsouls/Claude-BugHunter)** | Source-level `hunt-*` vulnerability patterns (IDOR/BOLA/BFLA, injection sinks, SSRF, race conditions, business logic, AI/LLM boundaries, CI/CD secrets), the **Layer-Ordering Trap** (`400` before auth ≠ auth bypass), and regression/diff hunting. |

---

## How It Works

```mermaid
flowchart LR
    M["Mode Selection<br/>Focused vs. Full Repo"] --> P1["Phase 1: Orient & Scope<br/>Mental model · Churn × LOC · Coverage"]
    P1 --> P2["Phase 2: Hunt<br/>9 Tech-Debt Dimensions + Security Classes"]
    P2 --> P3["Phase 3: Triage & Validate<br/>Boundary Check · Layer-Ordering · Intentionality"]
    P3 --> C{"Confirmed<br/>from source?"}
    C -- Yes --> CF["Confirmed Findings<br/>Calibrated Severity + file:line"]
    C -- No --> NV["Needs Validation<br/>No Severity + Safe Check Plan"]
    P3 -- Intentional --> OK["Looks Bad, Actually Fine<br/>+ Open Questions"]
```

### Two Operating Modes

| Mode | Trigger | Output |
|---|---|---|
| **Focused / Guidance Mode** *(default)* | Auditing a snippet, PR/diff, single module, or specific question | Concise inline report; no extra files written |
| **Full Repo Audit Mode** | Explicit request for a full, comprehensive, or end-to-end repo audit | Parallel module subagents (`>50k` LOC or `>5` modules) + `CODE_AUDIT.md` in repo root |

---

## Core Guarantees

- **No `file:line`, no finding.** Every claim cites exact locations and traces source → sink/effect.
- **Confirmed vs. Needs Validation.** Unverified runtime, schema, or deployment assumptions go to `Needs Validation` with **no severity** and a concrete verification plan.
- **Required *"Things That Look Bad But Are Actually Fine"*.** Prevents shallow nitpicking by forcing verification of comments, callers, and intentional constraints.
- **Smallest effective fix.** Scoped edits and diff sketches—never generic "rewrite this module" advice.
- **Repeat-run tracking.** Re-running on a repo with an existing `CODE_AUDIT.md` marks `RESOLVED` items and tags `NEW` findings.

---

## What's Inside

```text
code-audit/
├── SKILL.md                         # Core 4-phase protocol, operating modes, triage gates, deliverable format
├── references/
│   ├── audit-dimensions.md          # 9 tech-debt dimensions + TS/JS, Python, Rust, Go static tooling
│   └── vuln-patterns.md             # Source-level security & bug-hunting classes + regression checks
└── README.md
```

<details>
<summary><strong>Audit Coverage: 9 Tech-Debt Dimensions &amp; 8 Bug-Hunting Classes</strong></summary>

**Tech Debt & Engineering Health (`references/audit-dimensions.md`)**
1. Architectural Decay (cycles, layering violations, god files `>500` LOC, dead code)
2. Consistency Rot (divergent HTTP/error/logging/config patterns, naming drift)
3. Type & Contract Debt (`any`, unchecked casts, missing boundary schema validation)
4. Test Debt (critical-path & high-churn coverage gaps, skipped/flaky/mock-heavy tests)
5. Dependency & Config Debt (CVEs, unused/duplicate deps, undocumented env vars)
6. Performance & Resource Hygiene (N+1 queries, unbounded `SELECT`s, blocking I/O, leaked handles)
7. Error Handling & Observability (swallowed exceptions, premature `200 OK` on async queues)
8. Security Hygiene (secrets, raw query/command interpolation, weak crypto)
9. Documentation Drift (README/comment contradictions, undocumented public APIs)

**Security & Bug-Hunting (`references/vuln-patterns.md`)**
1. Access Control & Auth (IDOR/BOLA/BFLA, body overrides, JWT/OAuth/session flaws)
2. Injection & Unsafe Parsing (SQL/NoSQL, command, SSTI, XXE, prototype pollution, deserialization)
3. Resource, File & SSRF (path traversal, zip-slip, IMDS/DNS-rebinding SSRF, TOCTOU)
4. Business Logic & Race Conditions (state-machine skips, non-atomic check-then-act, numeric/type edge cases)
5. Feature Abuse & Data Leakage (cross-tenant exports, filter/sort oracles, exposed debug/source maps)
6. AI / LLM & Agentic Boundaries (prompt/context injection, over-privileged tools/MCP)
7. Supply Chain & CI/CD (`pull_request_target` injection, unpinned actions, secret leaks)
8. Regression & Diff Hunting (reordered middleware, unpatched sibling routes, weakened guards)

</details>

---

## Install

Clone directly into your agent harness's skills directory:

### Google Antigravity
```bash
git clone https://github.com/cooolbite/code-audit.git ~/.gemini/config/skills/code-audit
```

### Claude Code
```bash
git clone https://github.com/cooolbite/code-audit.git ~/.claude/skills/code-audit
```

### Cross-Runtime (Codex CLI / Gemini CLI / OpenCode)
```bash
git clone https://github.com/cooolbite/code-audit.git ~/.agents/skills/code-audit
```

<details>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
# Antigravity
git clone https://github.com/cooolbite/code-audit.git "$env:USERPROFILE\.gemini\config\skills\code-audit"

# Claude Code
git clone https://github.com/cooolbite/code-audit.git "$env:USERPROFILE\.claude\skills\code-audit"

# Cross-runtime (Codex / Gemini CLI / OpenCode)
git clone https://github.com/cooolbite/code-audit.git "$env:USERPROFILE\.agents\skills\code-audit"
```

</details>

---

## Usage

Describe what you want audited in plain language—or invoke `@code-audit` / `/code-audit` explicitly:

```text
# Full repository audit (runs all 4 phases & writes CODE_AUDIT.md)
Audit this entire repository for security vulnerabilities and tech debt.

# Focused diff / PR review (inline report, no artifacts created)
Use @code-audit to review the changes in my current branch for regressions and auth bypasses.

# Targeted module check
Audit src/payments/ for race conditions, error handling, and type debt.
```

---

## Credits & Attribution

Synthesized and rewritten using the TDD-for-skills workflow (`writing-skills`), combining ideas from:
- [cooolbite/tech-debt-skill](https://github.com/cooolbite/tech-debt-skill)
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
