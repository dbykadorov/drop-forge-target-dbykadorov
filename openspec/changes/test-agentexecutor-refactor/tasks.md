## 1. Fixture Validation

- [ ] 1.1 Confirm the `test-agentexecutor-refactor` change contains proposal, design, spec, and task artifacts.
- [ ] 1.2 Run OpenSpec validation for the change and resolve any schema or formatting errors.
- [ ] 1.3 Verify the fixture capability is isolated to `agentexecutor-refactor-test-fixture` and does not modify existing capabilities.

## 2. AgentExecutor Refactor Check

- [ ] 2.1 Use the fixture in the AgentExecutor refactor test path or manual validation flow.
- [ ] 2.2 Confirm AgentExecutor can load and inspect all fixture artifacts from their expected OpenSpec locations.
- [ ] 2.3 Confirm the refactor treats the fixture as test-only content and does not require runtime application changes.
