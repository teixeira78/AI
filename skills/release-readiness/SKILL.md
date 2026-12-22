---
name: release-readiness
description: "Make a read-only go/no-go assessment for a completed frontend change using implementation evidence, quality findings, acceptance criteria, and release-risk checks."
---

# Release Readiness

Use this skill after `$frontend-quality-review` has completed and a change is being considered for release. It produces a decision-ready release assessment; it does not edit code, tests, Jira, deployment configuration, release notes, or external systems.

## Operating boundaries

- Review the approved ticket, acceptance criteria, implementation handoff, change diff, quality-review report, relevant test and build results, affected code, and available design or runtime evidence.
- Preserve and reference the finding IDs from planning and implementation reports, such as `BA-*`, `SA-*`, `FD-*`, `MT-*`, `CR-*`, `AT-*`, `UX-*`, and `RR-*`. Do not create a new ID for an existing finding unless explicitly marking a canonical duplicate or a new release risk.
- Load `$frontend-standards` for frontend work and defer to repository-specific release conventions.
- Treat missing evidence as unknown, not as passing. Distinguish observed results, reported results, inference, and untested areas.
- Do not rerun destructive, mutating, production, or external-system actions. Non-destructive local checks are allowed when available and in scope.
- Do not silently waive blockers. Record who or what decision is required when acceptance criteria, risk tolerance, or evidence is ambiguous.

## Assessment

Build a traceable release matrix covering:

1. **Scope and acceptance** — every acceptance criterion is implemented, tested, and supported by evidence; unresolved product or design decisions are explicit.
2. **Correctness and regression** — code-review findings, manual-test results, changed paths, error and recovery states, and relevant regression coverage.
3. **Accessibility and UX** — include accessibility and visual/interaction findings when those reviewers were applicable; do not infer passing results when they were skipped.
4. **Technical health** — build/type/lint/test status, dependency or API contract risk, performance concerns, observability, rollback or feature-flag readiness, and migration compatibility when relevant.
5. **Operational and security risk** — privacy or authorization concerns, data-loss potential, environment/configuration assumptions, and known monitoring or support gaps.

For each item record status (`pass`, `fail`, `unknown`, or `not applicable`), evidence, confidence, and owner or next action where unresolved.

## Decision rules

- **Blocked**: any unresolved blocker, failed critical acceptance criterion, credible security/privacy or data-loss risk, broken build/test gate, or missing evidence for a risk that cannot safely be deferred.
- **Ready after fixes**: no blocker remains, but fix-now findings or required validation are outstanding before release.
- **Ready**: acceptance criteria and required quality gates pass, no material blocker or fix-now finding remains, and residual risks have an owner and documented follow-up.
- Do not convert an `unknown` into `pass` because a check was not run. If release policy is unavailable, state that the recommendation is conditional on the team's normal release gates.

## Output

Return one concise release-readiness report containing:

1. Release candidate and scope reviewed.
2. Evidence and checks performed, with timestamps or source references when available.
3. A compact status matrix for acceptance, correctness, tests/build, accessibility, UX, security, performance, operations, and rollback.
4. Blocking issues and fix-now items, with severity, confidence, affected users or flows, evidence, owner, and required next action.
5. Explicit unknowns, skipped checks, and residual follow-up risks.
6. Final recommendation: **ready**, **ready after fixes**, or **blocked**, with the reason.
7. The next authorized action: remediate through `$frontend-implementation`, request a product/architecture decision, complete validation, or proceed to the team's release process.

No code or external system changes are made by this skill.
