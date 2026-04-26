## ADDED Requirements

### Requirement: Fixture exposes complete proposal artifacts

The system SHALL provide a test-only OpenSpec change containing proposal, design, spec, and task artifacts for AgentExecutor refactor validation.

#### Scenario: AgentExecutor inspects fixture artifacts

- **WHEN** AgentExecutor loads the `test-agentexecutor-refactor` change
- **THEN** it can find proposal, design, spec, and task artifacts in the expected OpenSpec locations

### Requirement: Fixture remains isolated from production behavior

The fixture MUST NOT require runtime application changes, external services, new dependencies, or production API behavior.

#### Scenario: Fixture is validated as test-only content

- **WHEN** the fixture is reviewed or validated
- **THEN** its requirements and tasks identify the change as test-only OpenSpec content

### Requirement: Fixture supports apply-readiness validation

The fixture SHALL define concrete implementation tasks that allow OpenSpec status checks to report the change as ready for implementation.

#### Scenario: OpenSpec reports tasks as available

- **WHEN** OpenSpec evaluates the `test-agentexecutor-refactor` change after all artifacts are written
- **THEN** the required task artifact is present and the change is ready for implementation
