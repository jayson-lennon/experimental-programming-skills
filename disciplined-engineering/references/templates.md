# Templates

PR, issue, and bug report templates.

---

## Pull Request

```markdown
## Context
What is this and why does it exist.

## Issue Link
Closes #N

## Test Evidence
- [ ] Red: Failing test created
- [ ] Green: Test passes
> Paste LITERAL terminal output. Paraphrasing is forbidden.

## Files Changed
Every file created or modified, with purpose.

## Refactoring Rationale
Why this structure, not another.

## Checklist
- [ ] Scope limited to the issue
- [ ] Enforcer passed
- [ ] Health check certified
- [ ] Dual-Gate Review complete
- [ ] Documentation updated
```

**PR Rules:**
- Title follows conventional commits: `type(scope): description`
- Linked to issue with auto-closing keywords: `Closes #N`
- Body includes literal terminal output — no paraphrasing
- Conventional commit types: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `style:`, `perf:`, `ci:`

---

## Bug Report

```markdown
## Health Check Status
Paste health check / smoke test output here.

## Steps to Reproduce
1. ...
2. ...
3. ...

## Expected vs. Actual
Expected: ...
Actual: ...

## Environment
OS, versions, relevant details.
```

---

## Feature Request

```markdown
## Problem
What limits current capability.

## Solution
How to expand.

## Alignment
How this respects existing rules and baselines.
```

---

## Commit Message Format

```
<type>(<scope>): <description>

- Detail 1
- Detail 2

Closes #N
```

**Types:** `feat`, `fix`, `docs`, `test`, `refactor`, `style`, `perf`, `ci`

---

## Status Report

```markdown
### I. Hypothesis
Opening hypothesis, constraints identified, reasoning budget spent.

### II. Recon — Data Gathering
Factual data gathered: API signatures, complexity, environment details.

### III. Synthesis — Execution
Execution summary: changes applied, code derived from first principles.

### IV. Self-Critique
Self-critique, compliance check, certification of the work.
```

---

## Scout Report Format

```
SCOPE: <what was searched>
EXISTING FUNCTIONS: <Name (file:line) — signature>
DRY OPPORTUNITIES: <functions that can be parameterized>
PATTERNS FOUND: <naming and architectural conventions>
```

---

## Enforcer Verdict Format

```
ENFORCER: PASS or BLOCKED
Mandates Checked: TDD ✓ | DRY ✓ | Sub-Agents ✓ | No Fakes ✓
```

If BLOCKED:
```
ENFORCER: BLOCKED
[VIOLATION] <mandate> — <file:line> — <expected vs actual>
```

---

## Reviewer Verdict Format

APPROVED:
```
REVIEWER: APPROVED
DRY: CLEAN | FAKE TESTS: NONE | SPEC: COMPLIANT
Ready for User Approval.
```

BLOCKED:
```
REVIEWER: BLOCKED
[CRITICAL] <Issue> — <File:Line> — <Fix>
[MAJOR] <Issue> — <File:Line> — <Fix>
```

---

## Security Audit Report Format

```
AUDIT SCOPE: <files/components>
CRITICAL (blocks commit): <issue> — <file:line> — <remediation>
HIGH (fix now): <issue> — <file:line>
CLEAN AREAS: <passed checks>
```
