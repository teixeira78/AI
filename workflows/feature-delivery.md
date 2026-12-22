# Feature delivery

## 1. Investigate the requirement

Provide the investigator with the specification and ticket. Ask it to compare the two, distinguish confirmed requirements from assumptions and identify missing acceptance criteria, dependencies and product decisions.

The investigator reports findings to the orchestrator. Review them and resolve gaps before approving architecture work. Use interactive clarification questions when there is more than one reasonable implementation or user journey.

## 2. Plan the implementation

The frontend architect examines the existing codebase and applicable frontend standards. The plan should explain component boundaries, state and data flow, reuse opportunities, dependencies, edge cases, testing and any proposed architectural changes.

Review the plan with the orchestrator. Challenge unnecessary complexity; resolve open decisions before moving on. Divide approved work into clearly bounded tasks so developer agents have enough context without having to rediscover every architectural decision.

## 3. Implement

The orchestrator delegates approved tasks to frontend developer agents, with the relevant standards, acceptance criteria and scope.

Agents return a summary of changes, relevant files, decisions, checks performed and remaining concerns. The orchestrator consolidates reports and requests human approval. Do not treat a completed agent response as evidence that requirements are satisfied.

## 4. Test

Dispatch a separate tester to validate the work against the acceptance criteria. Record the checks actually executed, their results and any coverage limitations.

If testing fails, review the findings through the orchestrator and return the failed work to the developer. Re-run the relevant tests after correction. If repeated failures indicate an unclear requirement or architectural issue, pause and revisit the earlier decision with the human reviewer.

## 5. Review

After testing passes and the results have been reviewed, dispatch a code reviewer. Evaluate correctness, architecture, React patterns, reuse, readability, error handling, accessibility where applicable and meaningful test coverage.

If changes are required, return them to the developer, followed by testing and another code review. The orchestrator presents each stage's evidence and requests approval before proceeding.

## 6. Final human review

Review the resulting changes against the original ticket and agreed plan. Check test and review evidence, unresolved issues, and any departures from the plan. The human remains accountable for the merge decision; agent approval and passing tests do not replace it.

## Context and model management

Use stronger reasoning models for planning and coordination; select more economical models for well-scoped tasks. Monitor available context usage and use a handoff around 60% as a working threshold, not a universal model limit. Record enough verified state to support a new agent, and avoid copying irrelevant history or confidential data into the handoff.

The [handoff template](../templates/agent-handoff.md) illustrates the information to retain. If context usage is not exposed, use task boundaries and documented checkpoints instead of inventing measurements.
