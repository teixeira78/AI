# AI-assisted frontend development

A personal portfolio of my approach to AI-assisted software development, with a focus on frontend architecture, specialised agents and maintaining human control over delivery.

The aim is not to have one agent implement an entire feature autonomously. Instead, each agent has a specific responsibility and reports its findings to an orchestrator. I review the outcome at each stage before deciding whether the next stage should begin.

## Feature delivery workflow

```mermaid
flowchart TD
    A[Specification and ticket] --> B[Investigator]
    B --> G1{Human approval via orchestrator}
    G1 -->|Clarification needed| A
    G1 -->|Approved| C[Frontend architect]
    C --> G2{Human reviews implementation plan}
    G2 -->|Revise| C
    G2 -->|Approved| D[Frontend developer agents]
    D --> G3{Human reviews implementation report}
    G3 -->|Revise| D
    G3 -->|Approved| E[Tester]
    E --> G4{Human reviews test findings}
    G4 -->|Failed| D
    G4 -->|Passed and approved| F[Code reviewer]
    F --> G5{Human reviews findings}
    G5 -->|Changes required| D
    G5 -->|Approved| H[Final human review and merge]
```

| Role | Responsibility |
| --- | --- |
| Investigator | Compare the specification and ticket, identify gaps and surface questions before implementation. |
| Frontend architect | Examine the existing architecture, determine an implementation approach and break work into scoped tasks. |
| Orchestrator | Coordinate agents, consolidate their reports and request approval before advancing the workflow. |
| Frontend developer | Implement assigned tasks using the agreed plan and frontend development standards. |
| Tester | Validate acceptance criteria, report failures and return findings for correction. |
| Code reviewer | Assess code quality, architectural consistency, maintainability and potential regressions. |

## How I manage AI-assisted development

- **Human approval:** agents report back to the orchestrator; I review the evidence and approve or revise the next step. Full automation is possible in principle, but I prefer explicit approval points.
- **Context management:** I use approximately 60% context utilisation as a working handoff threshold where usage is available. The outgoing agent records decisions, findings and remaining work so its replacement can continue. This is a precaution, not a guarantee against hallucinations.
- **Model selection:** stronger reasoning models support architecture and orchestration; more economical models handle scoped implementation tasks after the groundwork has been established.
- **Frontend standards:** reusable skills guide component organisation, architecture and consistent implementation.
- **Requirements clarification:** I also use an interactive questioning approach to expose decisions and edge cases before committing to an implementation.

## Repository contents

- [Feature delivery workflow](workflows/feature-delivery.md) — stage responsibilities and feedback loops.
- [Agent handoff template](templates/agent-handoff.md) — an illustrative continuity document.
- Personal skill definitions will be added separately.

The documentation describes my working approach; it is not an executable automation framework. This public portfolio excludes employer and client source code, internal specifications and confidential material.
