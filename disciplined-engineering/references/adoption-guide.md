# Adoption Guide

Step-by-step instructions for applying the Disciplined Engineering Framework to a new project.

---

## Step 1: Name Your Core Technologies

Choose 3–5 core technologies your project cannot live without. These are your pillars — the technologies that, if any one failed, all work stops.

**Actions:**
- List them explicitly
- Write a smoke test for each (proves it works, not just that it's installed)
- Make the suite mandatory at session start
- If any technology fails, block all work until it's restored

**Example Core Technologies:**
- TypeScript + Node.js (the primary language)
- Git (version control)
- Docker (containerization)
- PostgreSQL (database)

---

## Step 2: Choose Your Language

Pick one canonical language, shell, or framework. Enforce it absolutely.

**Why:** Mixed languages create friction. Every developer must be able to read and modify any part of the codebase. One language = one team.

**Actions:**
- Declare the language in your contributing guide
- Add automated checks that reject non-compliant files
- Allow no exceptions (except isolated, well-justified polyglot boundaries like SQL or HTML templates)

---

## Step 3: Establish Your Spec Hierarchy

Define 5–7 documents that form your authority hierarchy. Rank them by precedence.

**Why:** Without a hierarchy, documents accumulate and contradict each other. With one, every disagreement has a clear resolution.

**Actions:**
- Create the documents (or identify existing ones)
- Assign each a clear name for easy reference
- Document the rank order in your README
- Enforce: no release until the full set is consistent

---

## Step 4: Set Up Automated Enforcement

Create automated checks that act as the spine of your process.

**Minimum checks:**
- Code style and language compliance
- Test existence before implementation
- No fake tests (tautological assertions, placeholder steps)
- DRY violations (near-duplicate functions)
- Branch naming conventions

**Implementation options:**
- Git pre-commit hooks for local enforcement
- CI pipeline for remote enforcement
- A custom script the agent runs after every edit

**Automated enforcement is not optional.** It is not a linter you can silence. It is the skeleton that holds the process upright.

---

## Step 5: Assign Your Roles

Map the roles to real people or AI agents:

| Role | Human Team | AI Agent Team |
|---|---|---|
| **Lead** | Tech lead or senior engineer | Main agent (orchestrator) |
| **Scout** | Any team member doing research | Sub-agent for discovery |
| **Implementer** | Any developer implementing | Sub-agent for single-file tasks |
| **Reviewer** | Senior engineer or peer reviewer | Code review sub-agent |
| **Enforcer** | CI pipeline + lint rules | Automated enforcement script |
| **Security Auditor** | Security-focused team member | Security scan sub-agent |

**Key rules:**
- The Lead controls git history. No one else commits without their coordination.
- The Reviewer must approve before the user/stakeholder sees code.
- The Enforcer blocks all work until it returns PASS.

---

## Step 6: Adopt the Templates

Use the framework templates for PRs, issues, and reports. See [templates.md](templates.md).

**Customization allowed:**
- Rename sections to match your team's preferences
- Add project-specific sections (e.g., performance benchmarks, accessibility checks)

**Customization NOT allowed:**
- Removing the dual approval gate
- Removing the test evidence requirement
- Removing scope-lock (one issue per feature branch)

The structure matters more than the labels.

---

## Step 7: Follow the Process

The framework only works if it is consistently applied.

**Actions:**
- Use the terminology in standups, PRs, issues, and documentation
- When someone says "scope lock," everyone knows scope is final
- When someone says "health check passes," everyone knows smoke tests pass
- When someone says "acknowledged," it means "understood and agreed"
- Add the terminology to your onboarding documentation
- Use consistent language in commit messages and PR titles

**Shared language creates shared discipline.** The process is the infrastructure. The rules are the foundation. Consistency is the goal.

---

## Common Pitfalls

| Pitfall | Why It Fails | Fix |
|---|---|---|
| Inconsistent terminology | Communication breaks down | Commit fully or don't adopt |
| Skipping automated enforcement | Rules without enforcement are suggestions | Build automated checks first |
| Letting the Lead implement directly | Loses the orchestration benefit | Enforce the pre-edit gate |
| Adding too many core technologies | Dilutes focus, slows startup | Keep to 3–5 maximum |
| Ignoring the document hierarchy | Contradictions accumulate | Update the full set before releases |
| Treating the process as optional | The framework becomes hollow | The process IS the discipline |
