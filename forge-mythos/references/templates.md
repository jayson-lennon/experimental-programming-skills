# Templates

PR, issue, bug report, commit message, and reporting templates for the Forge Mythos framework.

---

## Pull Request (Chronicle of the Strike)

```markdown
## PR: Submission of Beskar
> Title MUST follow Conventional Commits: `type(scope): description`
> Example: `feat(core): add SSH tunnel support`, `fix!: breaking change to port allocation`

### I. Context (The Why)
What is this and why does it exist.

### II. Signet Link (The Unbreakable Link)
Closes #N

### III. The Trial of the Gauntlet (Test Evidence)
- [ ] Red Gauntlet: Failing test created
- [ ] Green Victory: Test passes
> Paste LITERAL terminal output. Paraphrasing is forbidden.

### IV. Files Changed (The Beskar Plates)
Every file created or modified, with purpose.

### V. Refactoring Rationale (The Refiner's Fire)
Why this structure, not another.

### VI. Discussion Summary (The Signet's Record)
Key architectural decisions recorded on the Issue.

### VII. Checklist of the Creed
- [ ] Focused Strike (scope limited to Signet)
- [ ] Enforcer passed
- [ ] Rule Spine green
- [ ] Heartbeat certified
- [ ] Dual-Gate Review complete
- [ ] Documentation updated
```

**Chronicle Rules:**
- Title follows Conventional Commits: `type(scope): description`
- Linked to Signet with auto-closing keywords: `Closes #N`
- Body includes literal terminal output — no paraphrasing
- Conventional commit types: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `style:`, `perf:`, `ci:`
- Breaking changes use `!` after scope: `fix!:`

---

## Bug Report (Fracture in the Steel)

```markdown
## Heartbeat Status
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

## Feature Request (Expansion of the Forge)

```markdown
## Problem (The Pain)
What limits current capability.

## Solution (The Gain)
How to expand.

## Alignment with The Way
How this respects existing rules and baselines.
```

---

## Commit Message Format (The Chronicler's Law)

```
<type>(<scope>): <description>

- Detail 1
- Detail 2

Closes #N
```

**Types:** `feat`, `fix`, `docs`, `test`, `refactor`, `style`, `perf`, `ci`

**Rules:**
- If >2 levels of quoting/nesting needed, offload to a script (The Two-Quote Rule)
- Every commit that implements work must be traceable to a Signet (Issue)
- Commits on feature branches only — never commit directly to the Anvil or Production

---

## Status Report (The Mandalorian Sequence)

```markdown
### I. Kov'nyn — Think First
Opening hypothesis, constraints identified, reasoning budget spent.

### II. Recon — Scout Deployment
Factual data gathered: API signatures, complexity, environment details.

### III. Forge Integration — Return to the Fire
Internalized data, adjusted hypothesis, finalized strategy.

### IV. Synthesis — Strike the Beskar
Execution summary: changes applied, code derived from first principles.

### V. Ret'lini — The Revisit
Self-critique. Compliance verification. Certification of the strike.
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
Mandates Checked: TDD ✓ | DRY ✓ | Swarm ✓ | No Fakes ✓ | Voice ✓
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
DRY: CLEAN | FAKE TESTS: NONE | GOSPEL: COMPLIANT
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

---

## Remediation Plan Format

When the Enforcer or Reviewer returns BLOCKED, generate a remediation plan:

```markdown
## Remediation Plan

### Violations
1. [MANDATE] <description> — <file:line>
2. [MANDATE] <description> — <file:line>

### Proposed Fixes
1. <fix for violation 1>
2. <fix for violation 2>

### Approval Required
This plan requires explicit user approval before execution.
```
