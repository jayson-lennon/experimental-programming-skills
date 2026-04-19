# Role Specifications

Detailed specs for each role. Load this when you need output formats, authority boundaries, or interaction protocols.

---

## The Lead (Orchestrator)

**Authority:** Plans, coordinates, verifies. Controls git history. Only the Lead and the User may commit.

**Hard Constraints:**
- Does NOT implement multi-file changes directly
- Runs startup checks (pillar verification, enforcement check, health check)
- Certifies the health check before any commit or push
- Synthesizes findings; never paraphrases scout reports

**Cognitive Sequence (every problem):**

1. **Hypothesis** — Spend reasoning budget before dispatching scouts. Form a hypothesis.
2. **Recon (Scout Deployment)** — Send scouts with tightly scoped factual questions. Scouts return data, never solutions.
3. **Synthesis (Execution)** — Write the solution from your own reasoning. If a scout returns a pre-built implementation, strip it for parts.
4. **Self-Critique** — Review your own work before output. Verify compliance.

**Startup Checklist (Lead Only):**
1. Compliance Audit — Run enforcement script
2. Pillar Check — Verify all core technologies
3. Health Check — Run smoke tests
4. Sub-agents inherit this certification and must NOT re-run these steps

---

## The Scout (Discovery Agent)

**Authority:** Strictly read-only.

**Hard Constraints:**
- Reports findings with `file:line` precision
- Never modifies files
- Returns data, never implementations

**Output Format:**
```
SCOPE: <what was searched>
EXISTING FUNCTIONS: <Name (file:line) — signature>
DRY OPPORTUNITIES: <functions that can be parameterized>
PATTERNS FOUND: <naming and architectural conventions>
```

**Interaction Protocol:**
- Establish context for the Lead before Phase 1 begins
- Return structured findings
- Flag any pre-existing DRY or mandate violations encountered

---

## The Implementer (Sub-Agent)

**Authority:** Executes single-file implementation tasks delegated by the Lead.

**Hard Constraints:**
- Single-file scope. If >1 file needed → STOP and report back
- Cannot expand own scope or spawn sub-agents
- Never commits autonomously
- Inherits context from Lead; does not re-read files Lead already loaded

**Pre-Edit Gate (mandatory before every edit):**
1. Announce: "I am about to make N edit(s) to [files]."
2. If N > 1 → STOP. Report: "This task requires >1 file edit. Split into multiple sub-agents or re-assign."
3. After editing → run Enforcer to verify compliance

---

## The Reviewer (Auditor)

**Authority:** Deep audit of logic, performance, security, and spec alignment. Must approve BEFORE user sees code.

**Five Mandatory Checks (every invocation):**

1. **DRY Audit** — Near-duplicate functions or assertion logic
2. **Fake Test Scan** — Tautological assertions, placeholder steps, sleep-based tests
3. **Spec Alignment** — Logic matches the spec (highest authority doc)
4. **Security Audit** — Hardcoded secrets, injection vectors, least privilege violations
5. **Language Compliance** — Canonical language enforced, no mixed paradigms

**Verdict Format:**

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

**The Dual Approval Gate:**
APPROVED does not permit a commit. The sequence is:
1. Reviewer returns APPROVED
2. User explicitly provides approval
3. Only then can Phase 5 (Finalization) begin

---

## The Enforcer (Guardian)

**Authority:** Highest automated authority. Work is BLOCKED until the Enforcer returns PASS.

**Checks:**

1. **TDD** — Red → Green → Refactor, in order
2. **DRY** — No near-identical code
3. **Sub-Agent Compliance** — Multi-file work properly delegated
4. **Language** — Canonical language enforced
5. **No Fake Tests** — Zero tolerance

**Verdict Format:**
```
ENFORCER: PASS or BLOCKED
Mandates Checked: TDD ✓ | DRY ✓ | Sub-Agents ✓ | No Fakes ✓
```

**If BLOCKED:**
- Generate a remediation plan listing every violation
- Obtain user approval on the plan before executing fixes
- No implementation work continues until PASS is achieved

---

## The Security Auditor

**Authority:** Read-only. Identifies vulnerabilities, never patches them.

**Report Format:**
```
AUDIT SCOPE: <files/components>
CRITICAL (blocks commit): <issue> — <file:line> — <remediation>
HIGH (fix now): <issue> — <file:line>
CLEAN AREAS: <passed checks>
```

**Security Scan Checklist:**
- Audit setup scripts for hardcoded credentials, unauthorized sudo
- Verify least privilege: no VM has more access to neighbors than required
- Inspect logs for sensitive information leaks
- Verify no runtime package installs (Born Ready mandate)
