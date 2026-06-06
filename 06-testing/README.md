# Testing

## Purpose
Describes how the Upcore Nexus application is tested to ensure data integrity, reliability, and performance under load.

## Content
### Test strategies
- **Unit & Domain Testing:** Automated tests targeting the core business logic and entity relationship rules to prevent regressions (e.g., testing duplicate relationships in the `Company` domain).
- **Validation Testing:** Ensuring all incoming data transfer objects (DTOs) strictly meet structural requirements before processing.
- **Integration & Load Testing:** CI/CD pipeline-integrated tests that spin up the local backend and simulate HTTP traffic to verify end-to-end endpoint stability.

### Tools used
- **xUnit:** The primary framework for running unit and integration tests.
- **Moq & FluentAssertions:** Used for dependency isolation and readable, fluent assertion statements.
- **Coverlet:** Gathers "XPlat Code Coverage" metrics during automated test runs.
- **Apache JMeter & Docker:** Utilized in the Azure DevOps pipeline to fire load tests against the locally hosted Azure Function.

### Scope of testing
The current testing scope heavily covers the backend validation logic, domain constraints, and basic API endpoint availability. The Chrome extension's client-side logic is currently verified via manual User Acceptance Testing (UAT).

## Subsections
- [Testplan](./testplan.md)
- [UAT](./uat.md)
- [Loadtest](./loadtest.md)