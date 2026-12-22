---
name: frontend-quality-review
description: "Run a read-only, risk-focused review of a completed frontend change across behavior, accessibility, UX, and maintainability."
---

# Frontend Quality Review

Use this skill after `$frontend-implementation` or another completed frontend change when independent validation is needed. It coordinates focused review agents and returns prioritized findings; it does not edit code, tests, Jira, designs, or external data.

## Operating boundaries

- The agent running the session is the orchestrator for this workflow. It delegates the selected reviews directly and must not spawn a separate `orchestrator` subagent.
- Review the approved ticket, acceptance criteria, implementation handoff, diff, affected code, relevant tests, and available running UI or design references.
- Load `$frontend-standards` for frontend work and defer to repository-specific conventions.
- Prefer changed paths and credible regressions over an unbounded product sweep. Distinguish observed evidence, inference, and untested areas.
- Do not claim a test, browser flow, screen-reader check, performance measurement, or visual comparison ran unless it actually ran.
- Use non-destructive interactions and approved test data. Pause before any action that could create, delete, submit, publish, change permissions, or alter external data.
- Do not fix findings inside this workflow. Send accepted findings back through `$frontend-implementation` for remediation.

- Verify stylesheet imports (`*.module.scss`) are the final imports in component and route files.

## Review matrix

Always invoke the code reviewer for a completed code change. Select the remaining reviewers based on the change rather than invoking every specialist:

- **`code-reviewer`** — use for every completed code change. Ask for correctness, security/privacy, behavior-regression, interface/state-contract, error-handling, and missing-test risks, with concrete evidence and no style-only comments.

- **`manual-tester`** — use for every meaningful user-facing behaviour change. Ask for acceptance-criteria coverage, regression scenarios, error/recovery states, and evidence-based defect reports.
- **`accessibility-tester`** — use when the change affects interactive UI, forms, navigation, dynamic content, focus, semantics, or user-visible content.
- **`ui-ux-reviewer`** — use when the change affects visual layout, interaction design, content hierarchy, responsive behavior, or a supplied design/prototype.
- **`refactoring-reviewer`** — use when the diff touches legacy code, duplicated logic, complex components, unclear ownership, or structural changes.
- **`senior-architect`** — use only when the implementation changes interfaces, data/state contracts, cross-component boundaries, migrations, rollout, or other architectural risk.

Run the code review and all other applicable reviews in parallel after all reviewers have the same approved context. Do not invoke skipped specialists and state why they were not needed.

## Finding triage

Every reviewer must use stable sequential IDs with an agent prefix: `CR-*` for Code Reviewer, `MT-*` for Manual Tester, `AT-*` for Accessibility Tester, `UX-*` for UI/UX Reviewer, `RR-*` for Refactoring Reviewer, `SA-*` for Senior Architect, and `FD-*` for implementation handoff items. Preserve source IDs when deduplicating or reconciling findings; if multiple reports describe the same issue, retain all source IDs as references and assign one canonical finding only when needed.

The session agent reconciles reports directly:

1. Remove duplicates and style-only comments that do not affect user value, correctness, accessibility, or maintainability.
2. Preserve concrete evidence, affected users and flows, and reproduction steps.
3. Classify each finding as **blocker**, **fix now**, or **follow-up** based on user impact, regression risk, confidence, and scope.
4. Separate requirement or design ambiguity from an implementation defect.
5. Escalate disagreements that materially change acceptance criteria, product behaviour, architecture, or release risk.

## Quality handoff

Return one concise review report containing:

1. Scope and evidence reviewed.
2. Reviewers invoked and reviewers intentionally skipped.
3. Acceptance-criteria and user-journey coverage.
4. Prioritized findings with severity, confidence, affected users/flows, expected versus observed behaviour, reproduction steps, and file or visual evidence.
5. Untested areas and why they could not be assessed.
6. Recommended remediation direction and scope classification.
7. Release recommendation: ready, ready after fixes, or blocked.
8. The next action: send accepted findings to `$frontend-implementation`, request a product decision, or invoke `$release-readiness` when the required fixes and evidence are complete.

No code or external system changes are made by this skill.
