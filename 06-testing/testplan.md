# Test Plan

## Scope
This test plan outlines the approach for verifying the functionality, integrity, and performance of the Upcore Nexus platform. The scope includes strict data ingestion validation rules on the backend, the stability of asynchronous queue processing under load, and manual verification of the Chrome Extension's scraping capabilities.

**Note: Current Status**
The automated test suite is currently focused on the backend and serves as a solid starting point. The Chrome Extension is tested manually for now, though automated UI testing may be introduced in the future. The existing testing infrastructure (xUnit, CI pipelines, and JMeter) provides a strong foundation that can be easily expanded.

## Test Cases

### 1. Functional / Unit Tests (Backend)
Business and validation logic is automatically tested in the `UpcoreNexus.Tests` project.
- **Domain Logic:** Verifies that business rules hold up within entities. An example is the test (`CompanyTests.cs`) ensuring that `AddRelation` correctly ignores duplicates in company relationships.
- **Payload Validation:** Tests whether incoming DTOs are correctly approved or rejected. Tests (`PayloadValidatorTests.cs`) catch invalid email addresses or empty required fields like company names.

### 2. Integration & Load Tests (Backend)
- **Queue & Ingest Flow:** Verifies if data from an HTTP or CSV ingest successfully reaches the `raw-data` queue, is processed by the validation function, and is ultimately persisted in the SQL database.
- **Automated CI Load Tests:** As part of the Azure DevOps pipeline, a Dockerized JMeter container fires a baseline load test (`JMeterTest.jmx`) at the locally hosted Azure Function endpoint to ensure the ingestion APIs remain stable and place messages in the storage queue without performance degradation.

### 3. Manual / User Acceptance Testing (Chrome Extension)
Testing for the Chrome Extension is currently conducted manually via exploratory testing. Standardized test scenarios (e.g., verifying Entra ID login flows, DOM parsing accuracy) are yet to be formally documented but are verified during the development cycle.
- **LinkedIn Scraping & Stealth:** Testing LinkedIn scraping relies on the extension's ability to operate within a real user session. Previous attempts at centralized backend scraping resulted in banned dummy accounts due to aggressive bot detection. The Chrome Extension mitigates this risk by operating naturally within the browser, making the scraping activity virtually undetectable. Testers can use their active sessions or dedicated dummy accounts without the immediate risk of automated bans.

## Tools
- **Unit Testing Framework:** xUnit is used across all test projects.
- **Assertions & Mocking:** FluentAssertions is used for readable assertions, while Moq is utilized for isolating dependencies.
- **Code Coverage:** The `coverlet.collector` package gathers "XPlat Code Coverage" data during automated test runs.
- **Load Testing:** Apache JMeter runs in an automated Docker environment (`justb4/jmeter`), and raw CSV data is converted into XML reports for the DevOps dashboard.