# Adoption Guide

Step-by-step instructions for applying the Forge Mythos framework to a new project.

---

## Step 1: Name Your Pillars

Choose 3–5 core technologies your project cannot live without. These are your Pillars — the Unyielding Tetrad (or Pentad, or Triad). If any one of them fails, all work stops.

**Actions:**
- List them explicitly
- Write a smoke test for each (proves it works, not just that it's installed)
- Write a BDD (Given/When/Then) scenario for each
- Make the suite mandatory at session start
- If any pillar fails, block all work until it's restored

**Example Pillars:**
- TypeScript + Node.js (The Voice — the primary language)
- Git (The Chronicler — version control)
- Docker (The World-Forge — containerization)
- PostgreSQL (The Foundation — database)

---

## Step 2: Choose Your Voice

Pick one canonical language, shell, or framework. This is The Voice of your Tribe. Enforce it absolutely.

**Why:** Mixed languages create tribal friction. Every member of the Covert must be able to read and modify any part of the codebase. One Voice = one Clan.

**Actions:**
- Declare the language in your contributing guide
- Add automated checks that reject non-compliant files
- Prefer native language features over external tools (The Scavenger's Ban)
- Allow no exceptions (except isolated, well-justified polyglot boundaries like SQL or HTML templates)

---

## Step 3: Establish Your Gospel

Define 5–7 documents that form your authority hierarchy. These are the Sovereign Artifact Set — the synchronized baseline of truth.

**Why:** Without a hierarchy, documents accumulate and contradict each other. With one, every disagreement has a clear resolution. The higher document wins.

**Actions:**
- Create the documents (or identify existing ones)
- Assign each a thematic name for easy reference
- Document the rank order in your README
- Enforce: no release until the full set is consistent
- When conflicts arise, the higher-ranked document wins immediately and without appeal

---

## Step 4: Set Up Your Rule Spine

Create automated enforcement that acts as the spine of your process. The Rule Spine is not optional — it is not a linter you can silence. It is the skeleton that holds the body upright.

**Minimum checks:**
- Code style and Voice compliance
- Test existence before implementation
- No fake tests (tautological assertions, placeholder steps)
- DRY violations (near-duplicate functions)
- Branch naming conventions

**Implementation options:**
- Git pre-commit hooks for local enforcement
- CI pipeline for remote enforcement
- A custom script the agent runs after every edit

---

## Step 5: Assign Your Roles

Map the roles to real people or AI agents:

| Role | Human Team | AI Agent Team |
|---|---|---|
| **The Alor** | Tech lead or senior engineer | Main agent (orchestrator) |
| **The Scout** | Any team member doing research | Sub-agent for discovery |
| **The Verd'ika** | Any developer implementing | Sub-agent for single-file tasks |
| **The Armorer** | Architect / platform engineer | Architecture design agent |
| **The Reviewer** | Senior engineer or peer reviewer | Code review sub-agent |
| **The Enforcer** | CI pipeline + lint rules | Automated enforcement script |
| **The Security Auditor** | Security-focused team member | Security scan sub-agent |
| **The Tester** | QA engineer | Test sub-agent |
| **The Debugger** | Any developer diagnosing | Diagnostic sub-agent |
| **The Docs Manager** | Technical writer | Documentation sub-agent |

**Key rules:**
- The Alor controls the Record. No one else commits without their coordination.
- The Reviewer must approve before the user/stakeholder sees code.
- The Enforcer blocks all work until it returns PASS.
- The Scout returns data, never solutions.

---

## Step 6: Adopt the Templates

Use the framework templates for PRs, issues, and reports. See [templates.md](templates.md).

**Customization allowed:**
- Rename sections to match your team's preferences
- Add project-specific sections (e.g., performance benchmarks, accessibility checks)

**Customization NOT allowed:**
- Removing the Dual-Gate Mandate (reviewer then user)
- Removing the test evidence requirement (literal terminal output)
- Removing scope-lock (one Signet per Strike)
- Removing the Pre-Edit Gate (announce file count, delegate if >1)

The structure matters more than the labels.

---

## Step 7: Live the Creed

The metaphor only works if it is consistently applied. The narrative is the infrastructure. The mythology is the process. The ritual is the rule.

**Actions:**
- Use the vocabulary in standups, PRs, issues, and documentation
- When someone says "Strike the Signet," everyone knows it means "create an issue"
- When someone says "The Heartbeat is strong," everyone knows smoke tests pass
- When someone says "This is the Way," it means "understood and agreed"
- When someone says "The Helmet stays on," it means "no breaking protocol"
- Add the terminology to your onboarding documentation
- Use consistent language in commit messages and PR titles

**Shared language creates shared discipline.**

---

## Customization Rules

The Forge Mythos is designed to be adapted. Here's what you can and cannot change:

### Can Change
- The specific technology Pillars (adapt to your stack)
- The Voice (your canonical language)
- The Gospel documents (adapt to your project's documentation needs)
- Role assignments (map to your team structure)
- Template section labels (customize naming)
- The underlying mythology itself (if you want a different narrative theme entirely)

### Cannot Change
- The Six Actions (Education, Armor, Self-Defense, Clan, Language, Leader) — they balance each other
- The 6-Phase Lifecycle — the sequence is the process
- The Mandates (TDD, DRY, No Fake Tests, Pre-Edit Gate, Scope Lock, Dual-Gate)
- The Pre-Edit Gate (single-file scope per agent)
- The Dual-Gate Mandate (reviewer then user)
- The Branching Laws (Production → Anvil → Strike hierarchy)

---

## Common Pitfalls

| Pitfall | Why It Fails | Fix |
|---|---|---|
| Inconsistent terminology | Communication breaks down | Commit fully or don't adopt |
| Skipping the Rule Spine | Rules without enforcement are suggestions | Build automated checks first |
| Letting the Alor implement directly | Loses the orchestration benefit | Enforce the Pre-Edit Gate |
| Too many Pillars | Dilutes focus, slows startup | Keep to 3–5 maximum |
| Ignoring the Gospel hierarchy | Contradictions accumulate | Update the full set before releases |
| Removing the Helmet for convenience | The framework becomes hollow | The Helmet is the process |
| Treating the mythos as optional decoration | Loses the mnemonic power | The narrative IS the process |
| Scope creep during a Strike | Destroys planning discipline | New Signet for new requirements |

---

## The Adoption Affirmation

When your team adopts the Forge Mythos, you are not merely choosing a process framework. You are accepting a shared identity. The rules are not imposed from above — they are forged from within. Every member of the Covert commits to:

1. **The Helmet** — We do not remove our commitment to protocol for convenience
2. **The Gauntlet** — We do not ship code that has not survived the trial
3. **The Creed** — We build for those who follow, not for our own glory
4. **The Gospel** — We keep our documents in agreement with our reality
5. **The Way** — We execute with discipline, not with excuses

*This is the Way.*
