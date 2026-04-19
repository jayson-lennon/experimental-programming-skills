# Technology Pillars and Document Hierarchy

Detailed specifications for technology pillars and the document authority chain.

---

## Technology Pillars

Choose 3–5 core technologies that everything depends on. These are verified empirically before every work session. If one fails, all work stops.

Each pillar gets a BDD (Given/When/Then) scenario. Each scenario runs as part of the health check. The pillars are not aspirational — they are proven before work begins, every session.

### Example: A Project's Four Pillars

| Pillar | Role | Verification Command |
|---|---|---|
| Zsh | Scripting — all shell scripting | `zsh --version` returns valid |
| Git | Version control — all versioning | `git init` succeeds in temp workspace |
| Docker | Containerization — all containerization | `docker run --rm alpine echo 'Active'` |
| SSH | Connectivity — all remote access | `ssh-add -l` shows expected identity |

### BDD Scenarios for Pillar Verification

```gherkin
Feature: Pillar Verification

  Scenario: Shell
    Given the environment is active
    When I execute "<shell> --version"
    Then the output should contain the expected version string
    And the return code should be 0

  Scenario: Version Control
    Given a temporary workspace
    When I initialize a repository
    Then the VCS directory should exist
    And the return code should be 0

  Scenario: Container Runtime
    Given the container runtime is responsive
    When I run a diagnostic probe
    Then the output should confirm the runtime is active
    And the return code should be 0

  Scenario: Connectivity
    Given the required identity exists
    When I verify the connection agent
    Then the output should confirm the identity
    And the return code should be 0
```

### Adopting Your Own Pillars

1. List your 3–5 non-negotiable technologies
2. Write a smoke test for each (something that proves it works, not just exists)
3. Make the suite mandatory at session start
4. **No pillar verification = no work.** This is not optional.

---

## Document Hierarchy

All projects accumulate documents. Without a hierarchy, they contradict each other. Establish an explicit order of precedence. When documents conflict, the higher document wins.

### The Seven-Document Model

| Rank | Name | Content Role | Example Filename |
|---|---|---|---|
| 1 | **Spec** | Absolute authority: versioning, rules, schemas | `SPEC.md` |
| 2 | **Mission Statement** | The Why: filters all work by purpose | `USE_CASES.md` |
| 3 | **Architecture** | High-level design principles | `ARCHITECTURE.md` |
| 4 | **Deep Dive** | Granular component logic | `DEEP_DIVE.md` |
| 5 | **Analysis** | Research findings and evidence | `ANALYSIS.md` |
| 6 | **Project Status** | Current state, health, progress | `PROJECT_STATUS.md` |
| 7 | **Release Notes** | Historical record of releases | `RELEASE_NOTES.md` |

### Spec Governance

The document hierarchy is your synchronized baseline of truth. Two rules govern it:

1. **Agreement Law:** No release can be tagged until the full document set is updated and consistent. These documents move as a single artifact set.

2. **Correction Law:** If the system changes in a way the spec cannot describe, either the implementation must be corrected or the spec must be rewritten. The spec is never "wrong about reality" — if reality diverged, the gap must be closed before any release. Implementation and spec must be in perfect agreement.

### Adopting Your Own Hierarchy

1. Choose 5–7 documents that cover your project's needs
2. Rank them explicitly in order of authority
3. Enforce that no release is cut until the full set is updated
4. Make the rank order visible — put it in your README or contributing guide
5. When conflicts arise, the higher-ranked document wins immediately and without appeal

---

## Core Principles

These define team identity. Adapt them to your domain, but keep all six — they balance each other.

1. **Education** — Train newcomers. If they can't understand the system, the system is incomplete.
2. **Hardened Artifacts** — Ship immutable artifacts. Born Ready: no runtime installs, no host deps, no drift.
3. **Security** — Secure the perimeter. Trust is verified, not assumed. Every connection is a guarded gate.
4. **Team Review** — Code reviews are shared accountability. The Lead coordinates; the team executes. No lone wolves.
5. **Consistency** — One canonical language. Mixed paradigms create friction. Consistency is strength.
6. **Decisiveness** — Answer the call. Decisions are made, not deferred. Action over analysis paralysis.
