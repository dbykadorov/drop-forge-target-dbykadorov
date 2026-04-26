## Why

The AgentExecutor refactor needs a lightweight OpenSpec proposal that can be used as a predictable test fixture for proposal creation, validation, and apply-flow checks. Adding this proposal now gives the refactor a concrete end-to-end scenario without coupling the test to product behavior.

## What Changes

- Add a test-only OpenSpec change that describes how AgentExecutor should process a minimal proposal workflow.
- Define a small fixture capability for exercising proposal, design, spec, and task artifacts.
- Keep the fixture intentionally narrow so it can be used in automated and manual checks without implying production feature behavior.

## Capabilities

### New Capabilities

- `agentexecutor-refactor-test-fixture`: Covers a minimal OpenSpec proposal fixture used to verify AgentExecutor refactor behavior.

### Modified Capabilities

- None.

## Impact

- Affects OpenSpec proposal artifacts under `openspec/changes/test-agentexecutor-refactor/`.
- Provides a deterministic fixture for AgentExecutor refactor validation.
- Does not change runtime APIs, application behavior, dependencies, or production systems.
