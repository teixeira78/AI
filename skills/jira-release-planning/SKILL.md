---
name: jira-release-planning
description: "Turn approved product discovery or requirements into a traceable Jira draft with releases, epics, stories, descriptions, acceptance criteria, and dependencies."
---

# Jira Release Planning

Use this skill when an approved product scope needs to be structured for Jira delivery planning. It produces a reviewable draft of releases, epics, stories, descriptions, acceptance criteria, dependencies, and board recommendations. Do not use it to discover an unvalidated product idea, implement code, execute tests, or silently create or modify Jira data.

## Safety and scope

- Start from an accepted Product Discovery handoff or an explicitly approved requirements document. If the scope is still ambiguous, stop and recommend `$product-discovery` first.
- Keep this workflow draft-first. Do not create, update, delete, transition, assign, comment on, or otherwise mutate Jira issues, boards, releases, or external documentation.
- If a Jira or Confluence MCP becomes available, use it only to read approved context and existing project conventions unless the user gives explicit, same-turn approval for a separate write step after reviewing the draft.
- Never invent a project key, board, issue type, release name, release date, owner, estimate, story points, label, workflow status, or Jira custom field. Ask for missing values or use an unmistakable `[Confirm ...]` placeholder.
- Preserve traceability to the source requirement or discovery item. Label facts, assumptions, recommendations, and unresolved decisions separately.
- Do not split work merely to produce more tickets. Each story must represent a valuable, testable slice with a clear owner boundary and a reason to exist.

## Delegated planning

The agent running the session is the orchestrator for this workflow. It delegates to the existing custom agents directly and must not spawn a separate `orchestrator` subagent. Pass each result forward in this order:

1. **`business-analyst`** — provide the approved discovery or requirements. Ask for requirement-to-story traceability, actors and journeys, business rules, edge cases, dependencies, non-functional considerations, and draft observable acceptance criteria. Ask it to identify missing or conflicting requirements without inventing answers.
2. **`product-manager`** — provide the source material and the Business Analyst report. Ask it to recommend release slices, epic boundaries, priority rationale, must-have versus later scope, non-goals, dependencies, and outcome-based release criteria. It must distinguish recommendations from commitments.
3. **`senior-architect`** — invoke conditionally when work crosses components, changes an interface or data contract, needs technical enablers, has migration or rollout risk, or has dependencies that could change release order. Ask it to validate sequencing and identify architectural or non-functional work items. Do not invoke it for a self-contained, low-risk story unless the user requests it.

Reconcile the reports in the session agent. Remove duplicates, resolve contradictory scope, and flag any disagreement that requires the user's decision. Do not let an agent's estimate, priority, or release recommendation become a commitment without user approval.

## Planning rules

### Releases

Define each release around a coherent user or business outcome, not an arbitrary ticket count. For each release, capture:

- release name or confirmed placeholder;
- intended outcome and measurable exit signal;
- included epics and must-have stories;
- dependencies and enabling work;
- known risks and rollout or rollback considerations;
- explicitly deferred scope.

Use `Release 1`, `Release 2`, and so on only when real release names are unavailable. Do not infer calendar dates.

### Epics

Each epic should have a concise outcome-oriented summary, goal, value, scope boundary, release association, dependencies, and a list of child stories. Keep an epic larger than one story but small enough to demonstrate a coherent capability. Mark technical enablers as technical work and connect them to the user-facing outcome they enable.

### Stories

Each story draft should include:

- a clear summary;
- user or system perspective and desired outcome;
- context and business rules;
- in scope and out of scope;
- observable acceptance criteria, preferably in Given/When/Then form;
- validation, error, empty, permission, loading, recovery, and boundary cases when relevant;
- dependencies and sequencing notes;
- source requirement or discovery trace;
- suggested priority and release, clearly labelled as recommendations;
- unresolved questions or decisions.

Do not prescribe implementation details in a product story unless they are an approved constraint or a necessary technical enabler. Avoid acceptance criteria that only say “works,” mention internal method names, or set arbitrary coverage or performance numbers without a source.

### Boards and fields

If the user asks for board planning, provide a draft configuration only: board purpose, project or filter placeholder, issue types, proposed columns mapped to known workflow statuses, and optional swimlane or quick-filter recommendations. Do not create a board or assume a company-specific Jira workflow. List any required project-admin decisions separately.

## Draft output

Return one reviewable planning document with:

1. Planning inputs and configuration assumptions.
2. Traceability summary from source requirements to releases, epics, and stories.
3. Release plan with outcomes, dependencies, exit signals, and deferred scope.
4. Epic drafts.
5. Story drafts with descriptions and acceptance criteria.
6. Dependency and enabling-work map.
7. Board and field recommendations, if requested.
8. Risks, conflicts, missing decisions, and placeholders.
9. A validation checklist for the user to review.

End with an explicit approval gate: state that no Jira changes have been made and ask the user to approve, revise, or reject the draft. A later Jira-publishing workflow should consume only an approved version of this output.
