---
name: disciplined-engineering
description: Structured governance framework for disciplined software teams. Enforces TDD, DRY, code review gates, sub-agent orchestration, and branching rules through clear, standard engineering terminology. Activate when the user wants to enforce team discipline, set up development lifecycle rules, run code reviews, plan feature work, or adopt a structured engineering culture.
---

# Disciplined Engineering Framework

Software teams fail from drift and apathy. This framework wraps engineering practices in clear, standard terminology so compliance becomes cultural, not bureaucratic. The process is the rule. The gate is the law.

**This skill operates at three levels:**

1. **Vocabulary** — A shared terminology for all processes (loaded below)
2. **Process** — The 6-phase lifecycle, mandates, and roles (loaded below)
3. **Reference** — Detailed role specs, templates, and examples (loaded on-demand from `references/`)

---

## Quick Reference: The Glossary

Every term maps to a concrete engineering concept.

| Term | Technical | When to Use |
|---|---|---|
| **The Project** | The project / organization | "Protect the Project" = protect the codebase |
| **CI Pipeline** | CI pipeline / dev environment | "Pipeline is green" = CI is passing |
| **Integration Branch** | Integration branch (`develop`) | "Target integration" = PRs target `develop` |
| **Stable Baseline** | Current stable release | Certified by the health check |
| **Production-Ready** | Production-quality code | Passes all checks |
| **Issue** | Issue / ticket | "Create an issue" = define scope |
| **Pull Request** | Pull request | "Open a PR" = submit for review |
| **Feature Branch** | Feature branch / unit of work | "Branch off" = start work |
| **Health Check** | Smoke test / health check | Must pass before any commit |
| **Spec** | Spec / requirements doc | Highest authority document |
| **Mission Statement** | Mission / use-case doc | The Why behind all work |
| **Commitment to Protocol** | Commitment to process | Follow the rules without exception |
| **Isolated Service** | Isolated service / container | "Spin up a service" = start a container |
| **Orchestration Host** | Orchestration host | Central control plane |
| **Automated Enforcement** | Automated enforcement | Linting, CI, compliance checks |
| **Acknowledged** | Acknowledgment | "Acknowledged" = agreed |

### Roles

| Role | Technical | One-Line Rule |
|---|---|---|
| **Lead** | Orchestrator / tech lead | Plans & verifies. Does NOT implement multi-file changes. |
| **Implementer** | Sub-agent / junior | Single-file scope only. Stops if >1 file needed. |
| **Scout** | Discovery agent | Read-only. Reports with file:line precision. Never modifies. |
| **Reviewer** | Auditor | 5 mandatory checks. Must approve BEFORE user sees code. |
| **Enforcer** | Guardian | Highest automated authority. Blocks work until PASS. |

### TDD Cycle

| Phase | Name | Rule |
|---|---|---|
| RED | **Write Failing Test** | Write a failing test. No "in-memory" thinking. |
| GREEN | **Make It Pass** | Minimal code to pass. Nothing more. |
| REFACTOR | **Clean Up** | Polish while keeping tests green. |

---

## The Mandates (Operational Rules)

Violating any mandate blocks work until remediation.

### Absolute Rules

1. **TDD is Non-Negotiable** — Red → Green → Refactor. Always in order. No code committed without a failing test first.

2. **DRY is Sovereign** — One parameterized function, not N near-identical copies. Copy-paste with minor variations is always a violation.

3. **No Fake Tests** — `assert True`, `pass`, `context.x = True`, `sleep(N); assert True` are all forbidden. A test that cannot fail is toxic confidence.

4. **Pre-Edit Gate** — Before editing: announce file count. If >1 file → stop, delegate to sub-agents. No single agent edits multiple files in one turn.

5. **Scope Lock** — Once the issue is created, scope is final. New requirements get their own issue. No scope creep.

6. **Dual Approval** — Reviewer approves FIRST, then user approves. Seeking user approval for unreviewed code is a protocol violation.

7. **No Push Without Permission** — Git push requires explicit user instruction. Never autonomous.

8. **Canonical Entrypoint** — All operations through one CLI. No calling internal scripts directly.

### Forbidden Patterns

| Forbidden | Use Instead |
|---|---|
| `assert True` / `pass` in tests | Real assertions against real state |
| `sleep()` for delays | Polling with timeout + state check |
| Flattery / explanatory compliance | Execute silently |
| Host-dependent tooling | Native language features |
| Mixed shells / languages | One language, enforced absolutely |

---

## The 6-Phase Lifecycle

Every unit of work passes through these phases in order. Skipping is forbidden.

### Phase 0: Issue Creation
- **Create the Issue** — Define scope clearly.
- Dispatch Scouts to map dependencies.
- **Scope Lock** — Scope is final. New needs → new issue.

### Phase 1: Planning
- Design TDD strategy with explicit failing test cases.
- **Exit Gate:** Explicit user approval. No code until approved.

### Phase 2: Implementation
- Red → Green → Refactor for every change.
- **Pre-Edit Gate:** >1 file → delegate to sub-agents.
- Run Enforcer after edits.

### Phase 3: Audit
- Run the Enforcer. Search for regressions.
- **Exit Gate:** Must return PASS (CLEAN). No exceptions.
- Violations → remediation plan → user approval before fixing.

### Phase 4: Review
- Reviewer audits (mandatory).
- **Then** user approves (mandatory).
- Order is non-negotiable.

### Phase 5: Finalization
- Final test run. Conventional commits (`type(scope): description`).
- PR linked to issue (`Closes #N`).
- Literal terminal output in PR body. No paraphrasing.
- Health check certified. Documentation updated.

---

## Branching Rules

| Branch | Name | Rule |
|---|---|---|
| `main` | Production | Certified releases only. Tags here exclusively. |
| `develop` | Integration | All work targets here. No direct commits. |
| `feat/*`, `fix/*` | Feature | Ephemeral. Deleted after merge. |

**Integration feeds Production, never the reverse.**

---

## Sub-Agent Rules

1. Lead orchestrates; Implementers execute.
2. Single-file scope per Implementer. >1 file → stop and report.
3. Parallel dispatch — launch simultaneously, never sequentially.
4. Sub-agents never commit autonomously. Only Lead or User controls commits.
5. Context inheritance — sub-agents don't re-read files the Lead already loaded.
6. Scouts return data, never solutions. Strip scout implementations for parts.

---

## Reporting Format

Use for all status reports and summaries:

```
### I. Hypothesis
Hypothesis, constraints, reasoning budget.

### II. Recon — Data Gathering
Factual data gathered.

### III. Synthesis — Execution
What was done, from first principles.

### IV. Self-Critique
Self-critique. Compliance check. Certification.
```

---

## Work Philosophy

**The Pragmatic Principle:**
- Rough code that runs > pristine designs that don't.
- Progress = working iterations.
- External solutions are commentary. Re-implement in your own words.

**The Empirical Pivot:**
- Stop reading once the call stack is identified. Instrument and execute.
- Seek hard data. Never "may" or "might."

---

## Adoption Steps

1. **Name Your Core Technologies** — 3–5 core technologies. Write a smoke test for each. Run at session start.
2. **Choose Your Language** — One canonical language. Enforce absolutely.
3. **Establish Your Spec** — 5–7 ranked documents. Higher wins conflicts.
4. **Set Up Automated Enforcement** — Automated checks for style, tests, DRY, language.
5. **Assign Roles** — Lead, Scout, Implementer, Reviewer, Enforcer. Real people or agents.
6. **Adopt Templates** — See [references/templates.md](references/templates.md).
7. **Follow the Process** — Use the terminology consistently. Shared language = shared discipline.

---

## Reference Documents

Load these on-demand when you need details:

- **[references/roles-detail.md](references/roles-detail.md)** — Full role specs, output formats, authority boundaries
- **[references/templates.md](references/templates.md)** — PR, issue, and bug report templates
- **[references/pillars-and-hierarchy.md](references/pillars-and-hierarchy.md)** — Technology pillar verification, document hierarchy, spec governance
- **[references/adoption-guide.md](references/adoption-guide.md)** — Step-by-step setup for new teams

---

> *Discipline is not bureaucracy — it is the foundation of reliable software.
> Our process is our shield; our consistency is our strength.
> Every line of code is a commitment.
> Every test is verification.
> Every review is shared accountability.
> We build systems that endure.*
