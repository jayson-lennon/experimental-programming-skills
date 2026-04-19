# The Gospel and the Pillars

Detailed specifications for the document hierarchy (The Gospel) and technology pillar verification.

---

## The Sovereign Artifact Set (The Gospel)

The Gospel is the synchronized baseline of truth for the project. It consists of documents ranked in strict order of authority. When documents conflict, the higher document wins immediately and without appeal.

### The Seven-Document Model

| Rank | Thematic Name | Technical Name | Content Role |
|---|---|---|---|
| 1 | **The Rule of One** | SPEC | Absolute authority: versioning, laws, schemas |
| 2 | **The Creed** | USE_CASES | The Why: filters all work by purpose and value |
| 3 | **The Skeleton** | ARCHITECTURE | High-level design and structural principles |
| 4 | **The Nervous System** | DEEP_DIVE | Granular component logic and workflows |
| 5 | **The Context** | ANALYSIS | Research findings and empirical evidence |
| 6 | **The Pulse** | PROJECT_STATUS | Health, progress, pass rates, identified gaps |
| 7 | **The Chronicle** | RELEASE_NOTES | Historical record of every release |

### Gospel Governance Laws

**The Agreement Law:** No release can be tagged until the full document set is updated and consistent. These documents move as a single artifact set. The Gospel is Seven.

**The Correction Law:** If the system changes in a way the spec (The Rule of One) cannot describe, either the implementation must be corrected or the spec must be rewritten. The spec is never "wrong about reality" — if reality diverged, the gap must be closed before any release. Implementation and Gospel must be in perfect agreement.

**The Authority Principle:** The documents are the limiting (or expanding) decision-makers on the WHAT and the HOW of all creation. They are not descriptive — they are prescriptive.

### Adopting Your Own Gospel

1. Choose 5–7 documents that cover your project's needs
2. Rank them explicitly in order of authority
3. Enforce that no release is cut until the full set is updated
4. Make the rank order visible — put it in your README or contributing guide
5. When conflicts arise, the higher-ranked document wins immediately and without appeal

---

## Technology Pillars

Choose 3–5 core technologies your project cannot live without. These are your **Pillars** — the Unyielding Tetrad (or Pentad, or Triad). They are verified empirically before every mission. If one falls, all work stops.

### Example: The Unyielding Tetrad

| Pillar | Thematic Role | Technical Role | Verification Command |
|---|---|---|---|
| Zsh | The Voice | Scripting — all shell scripting | `zsh --version` returns valid |
| Git | The Chronicler | Version control — all versioning | `git init` succeeds in temp workspace |
| Docker | The World-Forge | Containerization — all containers | `docker run --rm alpine echo 'Forge Active'` |
| SSH | The Transversal Bridge | Connectivity — all remote access | `ssh-add -l` shows expected identity |

### BDD Scenarios for Pillar Verification

Each pillar gets a BDD (Given/When/Then) scenario. Each scenario runs as part of the Heartbeat. The Pillars are not aspirational — they are *proven* before work begins, every session.

```gherkin
Feature: The Unyielding Pillar Verification

  Scenario: The Voice (Shell)
    Given the environment is active
    When I execute "<shell> --version"
    Then the output should contain the expected version string
    And the return code should be 0

  Scenario: The Chronicler (Version Control)
    Given a temporary workspace
    When I initialize a repository
    Then the VCS directory should exist
    And the return code should be 0

  Scenario: The World-Forge (Container Runtime)
    Given the container runtime is responsive
    When I run a diagnostic probe
    Then the output should confirm the runtime is active
    And the return code should be 0

  Scenario: The Transversal Bridge (Connectivity)
    Given the required identity exists
    When I verify the connection agent
    Then the output should confirm the identity
    And the return code should be 0
```

### The Scavenger's Ban (Zero-Host Dependency)

The Scavenger's Ban is the law that your Beskar must not depend on the tools of the host machine, save for the Pillars themselves. A script that requires scavenged remnants of a host machine is a script without honor. Build for portability. Forge for independence. The armor must be complete within itself.

**In practice:** Prefer native language features over external tools. If you need JSON parsing, use the language's built-in parser rather than shelling out to `jq`. If you need string manipulation, use native parameter expansion rather than calling `cut` or `sed`.

### Adopting Your Own Pillars

1. List your 3–5 non-negotiable technologies
2. Write a smoke test for each (something that proves it works, not just that it's installed)
3. Make the suite mandatory at session start
4. **No pillar verification = no work.** This is not optional
5. Each pillar should be tagged in your test suite so it can be verified independently

---

## The Hub-and-Spoke Model

The structural design pattern for service-oriented projects:

- **The Hub**: The host machine (or primary service) governing orchestration, security, and global configuration
- **The Spoke**: Isolated containers, microservices, or VMs where work occurs
- **The Transversal Bridge**: Secure connections between Hub and Spokes

**Hub-and-Spoke Rules:**
- Each Spoke is sovereign within its boundaries
- The Hub commands; the Spokes execute
- Bridges between Spokes are guarded gates, not open doors
- No Spoke has more access to another Spoke than is required (least privilege)
- Universal Script Parity: every Spoke entry point follows the same pattern
