---
name: code-with-me
description: "Implement an approved frontend handoff with the Senior Frontend Developer, then validate the result with the Manual Tester using traceable finding IDs."
---

# Code With Me

Use `$code-with-me` when an approved frontend handoff or ticket is ready for implementation. This workflow coordinates the implementation owner and a focused manual test pass. It may change code in the repository through the `senior-frontend-developer`; the Manual Tester remains read-only. It does not create or modify Jira/Confluence items, merge, deploy, publish, or alter external data.

## Orchestration

The agent running the session is the orchestrator for this workflow. It must create a task contract with a definition of done, validation evidence, and a stop condition before delegation; do not spawn a separate `orchestrator` subagent. Use the `senior-frontend-developer` first, then the `manual-tester` after the implementation handoff is complete. Do not run the tester in parallel with implementation.

Load `$frontend-standards` and follow the repository's instructions and the approved handoff. If the handoff, acceptance criteria, expected behavior, permissions, design, API contract, or repository context is materially unclear, ask the user before editing code. Do not invent missing context.

## Phase 1: Implementation

Delegate a bounded implementation task to **`senior-frontend-developer`** with:

- the approved handoff and source ticket;
- repository status, relevant files, designs, and API references;
- in-scope and out-of-scope behavior;
- acceptance criteria and required validation;
- definition of done: the smallest complete change is implemented, focused tests/checks run, and a concise handoff reports files changed, evidence, risks, and untested areas;
- stop condition: stop when the contract is satisfied or ask one focused question when a material decision is missing.

Require the implementation handoff to prefix each implementation finding, decision, risk, blocker, or unresolved item with a stable sequential ID such as `FD-001`, `FD-002`, and so on. Do not reuse IDs for different items during the workflow.

The developer may add or update focused behavior tests supported by the repository, but must not expand scope, introduce unrelated refactors, or claim checks passed unless they actually ran.

## Local implementation memory

When the repository has an ignored `ai-memory/<module>/README.md` convention, update the relevant module record after a completed implementation or remediation pass. Treat a change as persisted when the agreed code is present in the working tree and its required focused validation has completed; it does not need to be committed. Record the modification date, completed changes, validation evidence, and unresolved or intentionally deferred work.

Do not update implementation memory for planning, exploration, read-only testing, blocked attempts, partial work, or changes that are discarded. The session agent owns this update after reconciling the developer handoff; the implementation subagent must not change the memory directly.

## Phase 2: Manual validation

After the implementation handoff, delegate a read-only review to **`manual-tester`** with the original acceptance criteria, implementation report, changed paths, and available running UI or test evidence.

The tester must cover the changed journey and credible regressions, including relevant happy paths, validation, loading, empty, permission, error, recovery, interruption, responsive, keyboard, and feedback states. It must distinguish observed evidence from inference and untested areas, and must not modify code or external data.

Require each tester defect, coverage gap, ambiguity, or risk to use a stable sequential ID such as `MT-001`, `MT-002`, and so on. Each item must include severity, confidence, affected user or flow, expected versus observed behavior, reproduction steps, evidence, and recommended next action.

## Reconciliation and remediation

The session agent reconciles the reports without losing IDs:

1. Map `FD-*` implementation decisions and risks to the acceptance criteria and `MT-*` test findings.
2. Remove duplicate descriptions while retaining all source IDs as references.
3. Classify each item as **blocker**, **fix now**, **follow-up**, or **accepted risk**. Do not mark an item accepted without an explicit decision from the user or responsible owner.
4. If a `MT-*` finding requires code changes, send one bounded remediation request to the `senior-frontend-developer`, referencing the exact IDs and acceptance criteria. The developer must return new `FD-*` IDs for the remediation and validation evidence.
5. Run at most one remediation pass. If findings remain, stop and report them as unresolved; do not loop or silently weaken the acceptance criteria.

Do not invoke the full `$frontend-quality-review` automatically unless the user requests it or broader accessibility, UX, architecture, refactoring, or code-review coverage is needed. If it is run afterward, pass through the existing `FD-*` and `MT-*` IDs and avoid repeating a manual check that remains valid for the unchanged scope.

## Completion handoff

Return one concise implementation-and-validation report containing:

1. Scope, source handoff, and definition of done.
2. Files changed and implementation checks actually run.
3. Acceptance-criteria mapping with evidence.
4. Frontend Developer decisions, risks, blockers, and follow-ups using `FD-*` IDs.
5. Manual Tester coverage and findings using `MT-*` IDs.
6. Remediation pass and changed IDs, if applicable.
7. Untested areas and why they remain untested.
8. Release status: ready for independent quality review, ready after fixes, or blocked.
9. Next authorized action.

Never claim that a test, build, browser flow, or remediation passed unless the evidence was actually produced. Stop when the definition of done is met or a clearly stated blocker requires user input.
