---
name: plan-with-me
description: "Turn a product or frontend idea into a clarified planning handoff through a grill-me interview and focused read-only Business Analyst and Architect reviews."
---

# Plan With Me

Use `/plan-with-me` (or `$plan-with-me`) when the user has an idea, requirement, or change they want to plan before implementation. This is a read-only planning workflow. It does not write code, modify files, create Jira or Confluence items, change designs, or make external commitments.

## Orchestration

The agent running the session is the orchestrator for this workflow. It must create a task contract before delegating; do not spawn a separate `orchestrator` subagent. Use the model and reasoning settings in each delegated specialist’s persona configuration.

The workflow has two distinct phases:

1. **Clarify with the user** using `$grill-me`.
2. **Review and synthesize** by delegating to the read-only `business-analyst` and `senior-architect` personas.

Do not start specialist reviews until the grill-me phase has produced a coherent problem, intended outcome, scope, and decision context.

## Phase 1: Grill-me clarification

Load and use `$grill-me` to interview the user directly. Ask one concise, high-leverage question at a time. Do not ask questions already answered by the user or supplied material.

Prioritise unknowns that could change:

- the user or business outcome;
- target users, roles, permissions, or primary journey;
- in-scope and out-of-scope behavior;
- release slice, constraints, dependencies, or non-goals;
- success criteria and measurable evidence;
- important edge, error, empty, loading, recovery, or compatibility states;
- architecture, data, security, accessibility, or operational risk;
- who owns unresolved decisions.

Continue until decision-critical ambiguity is resolved. If a material answer is still missing, ask rather than inventing an assumption. Stop when additional questions would not change the plan, or when the user asks to stop. Synthesize the clarified context before delegation, including facts, decisions, assumptions explicitly confirmed by the user, and open questions.

## Phase 2: Focused specialist reviews

Give both specialists the same clarified context and source material. Delegate these bounded, read-only tasks in parallel:

- **`business-analyst`** — validate the problem, users, business rules, scope, dependencies, traceability, and outcome-oriented requirements. It may draft proposed acceptance criteria, but these remain subject to user/product-owner approval and later QA review. Definition of done: a concise analysis with in/out scope, business rules, risks, assumptions, open questions, requirement gaps, and proposed observable requirements.
- **`senior-architect`** — propose the smallest compatible technical approach and identify affected components, state/data/API contracts, dependencies, non-functional needs, rollout or rollback concerns, and architectural risks. Definition of done: an architecture handoff with alternatives, decision points, implementation dependencies, and technical unknowns.

Require each report to prefix findings, risks, gaps, decisions, and recommendations with stable sequential IDs: `BA-001`, `BA-002`, and `SA-001`, `SA-002`. Preserve these IDs in the final handoff and never reuse an ID for a different item.

Invoke **`product-manager`** only when the request contains unresolved prioritisation, value, release-scope, success-measure, or product trade-off decisions. Do not invoke `manual-tester` during this planning workflow; test-case expansion and independent acceptance-criteria review happen in the implementation and quality-validation stages, with `$frontend-quality-review` invoking `manual-tester` for applicable user-facing changes.

Do not invoke implementation agents, manual testers, code reviewers, Jira/Confluence tools, deployment tools, or other specialists unless the user explicitly expands the request or the conditional Product Manager review is required. If a specialist reports material ambiguity, pause synthesis and ask the user the smallest focused question needed to resolve it.

## Delegation guardrails

- Each task must include objective, inputs, scope, expected output, evidence requirements, acceptance criteria, definition of done, and stop condition.
- Specialists must not edit code or tests, create or modify tickets, merge, deploy, publish, or alter external data.
- Wait for each delegated result once. If a required result is incomplete, send at most one focused follow-up naming the missing deliverable. If it remains incomplete, mark it blocked and report the reason; do not loop.
- Preserve disagreements and uncertainty. Do not merge conflicting recommendations into a false consensus.
- Do not turn an unconfirmed assumption into a requirement, architecture decision, acceptance criterion, or delivery commitment.

## Implementation handoff

Reconcile the two required reports, plus any conditional Product Manager report, and return one planning handoff containing:

1. **Planning summary** — clarified problem, intended outcome, target users, primary journey, and success signal.
2. **Scope** — in scope, out of scope, non-goals, release slice, dependencies, and constraints.
3. **Requirements** — functional requirements and business rules with traceability to the source context.
4. **Proposed acceptance criteria** — observable criteria derived from the confirmed requirements, including relevant negative, boundary, permission, loading, empty, error, recovery, and accessibility cases. Mark these as proposed until validated during implementation planning and QA review.
5. **Recommended approach** — affected components, data/state/API contracts, implementation sequence, and technical rationale.
6. **Validation plan** — focused test scenarios, required checks, evidence to collect, and untestable areas.
7. **Risks and decisions** — security, privacy, accessibility, performance, reliability, operational, rollout, and compatibility risks; alternatives; owners; and decisions still required.
   Preserve source IDs such as `BA-001` and `SA-001` for every finding or decision.
8. **Definition of done for implementation** — the conditions the implementation agent must satisfy before handoff to `$frontend-quality-review`; that later quality workflow invokes `manual-tester` for applicable user-facing behavior.
9. **Next action** — implement, resolve a named decision, gather missing evidence, or continue discovery.

The handoff must state which agents were invoked, which were intentionally skipped, what evidence each contributed, and whether the plan is ready for implementation. Do not produce implementation code or claim approval that the user has not given.
