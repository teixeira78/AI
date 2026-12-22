# AI-assisted frontend development

A collection of the AI skills and workflows I use to support frontend engineering, from clarifying product requirements to reviewing code and assessing release readiness.

I use specialised agents rather than asking a single agent to deliver a feature from start to finish. The session agent acts as an orchestrator, consolidates the findings and presents them for my review. I decide whether to proceed, revise the plan or stop.

## Feature delivery workflow

```mermaid
flowchart TD
    A[Specification or product idea] --> B[Product discovery / clarification]
    B --> G1{Human approval}
    G1 -->|Clarify| B
    G1 -->|Approved| J[Jira release and story planning if needed]
    J --> C[Implementation planning]
    C --> G2{Human approves plan}
    G2 -->|Revise| C
    G2 -->|Approved| D[Frontend implementation]
    D --> G3{Human reviews implementation report}
    G3 -->|Revise| D
    G3 -->|Approved| E[Manual testing]
    E --> G4{Human reviews evidence}
    G4 -->|Fix required| D
    G4 -->|Approved| F[Independent quality review]
    F --> G5{Human reviews findings}
    G5 -->|Fix required| D
    G5 -->|Approved| R[Release readiness]
    R --> H[Final human decision]
```

The orchestrator passes the relevant context and previous findings between stages. The focused Code With Me workflow allows one bounded remediation pass; unresolved issues are reported for a human decision rather than triggering an unbounded retry loop. Broader quality review selects the applicable specialists and can run independent reviews in parallel.

## My skills

| Skill | Purpose |
| --- | --- |
| [Product Discovery](skills/product-discovery/SKILL.md) | Clarify user value, requirements, scope, priorities and open decisions. |
| [Plan With Me](skills/plan-with-me/SKILL.md) | Clarify requirements through an interactive interview and focused business analysis and architecture review. |
| [Jira Release Planning](skills/jira-release-planning/SKILL.md) | Turn agreed scope into traceable release, epic and story drafts. |
| [Implementation Planning](skills/implementation-planning/SKILL.md) | Create a reviewed implementation handoff covering technical approach, acceptance criteria and test scenarios. |
| [Frontend Standards](skills/frontend-standards/SKILL.md) | Maintain consistent engineering conventions across frontend development. |
| [Frontend Architecture](skills/frontend-architecture/SKILL.md) | Apply feature organisation, shared UI, localisation, component and testing conventions. |
| [Frontend Implementation](skills/frontend-implementation/SKILL.md) | Implement approved work, run focused checks and report evidence. |
| [Code With Me](skills/code-with-me/SKILL.md) | Coordinate implementation, manual validation and bounded remediation. |
| [Frontend Quality Review](skills/frontend-quality-review/SKILL.md) | Coordinate independent code, accessibility, UX and other risk-focused reviews. |
| [Release Readiness](skills/release-readiness/SKILL.md) | Assess readiness using acceptance criteria, findings, test evidence and release risks. |

### How I manage AI-assisted development

- **Human approval:** I review agent reports through the orchestrator before initiating the next stage. Agents do not independently approve risks, merge or deploy.
- **Traceability:** Findings receive stable IDs (for example, BA-001, FD-001 and MT-001). Those IDs are carried forward as work moves between agents.
- **Context management:** I use around 60% context utilisation as a working handoff threshold where usage is available. The outgoing agent records decisions, findings and remaining work so a fresh agent can continue. This is a precaution, not a guarantee against hallucinations.
- **Model selection:** I use stronger reasoning models for architecture and orchestration and more economical models for clearly scoped implementation tasks.
- **Quality:** Testing and code review are distinct responsibilities. Evidence, assumptions and untested areas are explicitly separated.

## Workflow documentation

- [Feature delivery](workflows/feature-delivery.md) — stages, approval points and feedback loops.
- [Agent handoff template](templates/agent-handoff.md) — an illustrative continuity document.

## Third-party skills

I also use Grill Me, Handoff and Teach from [Matt Pocock](https://github.com/mattpocock/skills), and Find Skills from [Vercel](https://github.com/vercel-labs/skills). Their local copies and attribution are kept [separately](third-party/README.md) from the skills I developed.

## About this portfolio

The personal skill files are public-safe versions of my existing skills, with commercial project identifiers, internal package references and project-specific model configuration removed. Their original workflow logic and guardrails are retained.

The skills reference named specialist personas configured in my development environment. Those persona definitions are not included in this archive, so this repository illustrates the workflow and skill instructions rather than providing a complete executable orchestration framework. It contains no commercial source code or client specifications.
