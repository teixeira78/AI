---
name: frontend-implementation
description: "Implement an approved frontend handoff with the Senior Frontend Developer, focused validation, and evidence-based reporting."
---

# Frontend Implementation

Use this skill when an approved implementation handoff, Jira story, or acceptance-criteria set is ready to be implemented in a frontend repository. It owns the focused code change and developer validation. Do not use it to discover product scope, design architecture from scratch, create Jira items, or run the broader quality-review workflow.

## Operating boundaries

- Start from an approved implementation-planning handoff or clearly approved ticket. If the outcome, scope, acceptance criteria, or technical approach is materially unresolved, stop and recommend `$implementation-planning` first.
- Load and follow `$frontend-standards` along with repository-specific instructions. Repository conventions and the approved handoff take precedence over generic React preferences.
- When a repository explicitly requires the shared frontend architecture, load and follow `$frontend-architecture` before implementation. Its feature organisation, locale-message, shared-UI, Radix-composition, arrow-component, and Vitest requirements apply in addition to these guardrails.
- Before editing, read the repository README, package manifest, relevant configuration, nearby implementation, existing tests, and the current working-tree status. Preserve unrelated user changes.
- Make the smallest complete change that satisfies the approved acceptance criteria. Reuse established components, routing, state, styling, localisation, API, and test patterns. Do not introduce dependencies, migrate unrelated code, or perform broad refactors without approval.
- If an ambiguity materially changes user behaviour, architecture, data contracts, security, scope, or delivery risk, stop and ask one focused question. Otherwise make a reasonable evidence-based decision and record it.
- Do not create or modify Jira/Confluence items, merge, deploy, alter permissions, or change external data unless a separate explicit request authorizes that action.

## Delegation

Use **`senior-frontend-developer`** as the implementation owner. Give it the approved handoff, repository context, and any relevant design or API references. It should:

1. Confirm the acceptance criteria and affected code paths.
2. Implement the smallest compatible change using established repository patterns.
3. Add or update focused behaviour tests where the repository supports them.
4. Run the narrowest relevant formatting, linting, type-checking, test, and build commands.
5. Report files changed, acceptance-criteria evidence, checks and results, decisions, risks, and follow-up work.

Prefix every implementation finding, decision, risk, blocker, or unresolved item in the handoff with a stable sequential `FD-*` ID, such as `FD-001`. Preserve those IDs when the work is passed to `$frontend-quality-review` or `$release-readiness`.

Invoke **`product-manager`** only when implementation reveals a scope change, conflicting acceptance criteria, or a product decision that cannot be resolved from the approved handoff. Do not invoke review specialists here; use `$frontend-quality-review` after the implementation is complete.

- Keep stylesheet imports (`*.module.scss`) as the final import in each component or route file.

## React and frontend guardrails

- Assign state deliberately between local UI state, server state, URL state, and shared client state.
- Avoid effects for values that can be derived during render; handle dependencies, cleanup, cancellation, stale async results, loading, errors, and recovery when effects are necessary.
- Prefer composition and existing component boundaries over premature generalisation. Preserve stable list keys, controlled form behaviour, semantic elements, and established rendering conventions.
- Optimise rendering, network use, or bundle size only when repository evidence or a concrete user-facing issue justifies it. Do not add memoisation, lazy loading, virtualisation, transitions, Suspense, or a new state library by default.

## Completion handoff

Return a concise implementation report containing:

1. Summary of the change and files modified.
2. Acceptance-criteria mapping with evidence.
3. Tests and validation commands actually run, with results.
4. Decisions and assumptions made during implementation.
5. Remaining risks, untested areas, and follow-up tickets.
6. Recommendation to run `$frontend-quality-review` when the change is ready for independent review.

Never claim that a check passed unless it actually ran successfully.
