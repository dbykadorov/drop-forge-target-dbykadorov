## Context

This change is a test-only OpenSpec fixture for validating the AgentExecutor refactor. The current workspace does not define existing OpenSpec capabilities, so the fixture introduces one isolated capability under the change directory and avoids changes to production code or archived specs.

The fixture must be small enough for automated checks to create, inspect, and apply quickly while still covering the standard proposal lifecycle: proposal, design, spec, and tasks.

## Goals / Non-Goals

**Goals:**

- Provide a deterministic OpenSpec change that AgentExecutor refactor tests can use end to end.
- Cover the expected artifact structure for a spec-driven change.
- Keep the fixture independent from runtime application behavior.

**Non-Goals:**

- Do not define production AgentExecutor behavior.
- Do not add application code, dependencies, migrations, or external integrations.
- Do not modify existing capabilities.

## Decisions

- Use one new capability named `agentexecutor-refactor-test-fixture`.
  - Rationale: a single isolated capability gives the refactor a complete but minimal OpenSpec surface.
  - Alternative considered: modifying an existing capability. This was rejected because the workspace has no existing specs and a test fixture should avoid production semantics.

- Treat the fixture output as static OpenSpec artifacts.
  - Rationale: static artifacts are deterministic and easy to validate in automated tests.
  - Alternative considered: generating fixture content dynamically during tests. This was rejected because it would make the refactor test less transparent and harder to inspect.

- Keep implementation tasks limited to validation and optional wiring into tests.
  - Rationale: the proposal exists to exercise AgentExecutor workflow handling, not to ship runtime behavior.
  - Alternative considered: adding runtime code changes. This was rejected because it would broaden the fixture beyond the requested scope.

## Risks / Trade-offs

- Test fixture becomes mistaken for product functionality -> Mitigation: mark the capability and tasks as test-only and avoid production API claims.
- Fixture is too small to catch workflow regressions -> Mitigation: require all standard artifacts and scenarios for creation, validation, and apply-readiness checks.
- Future OpenSpec schema changes make the fixture stale -> Mitigation: keep the content minimal and validate it with the OpenSpec CLI as part of the task.
