# Load Testing

## Scope
This document outlines the performance testing strategy to ensure the Azure Functions backend can handle data ingestion and processing under varying loads.

## Scenarios
- **Baseline Smoke Test:** Currently, the system is configured with a basic JMeter load test designed to verify endpoint availability. This test runs a single iteration with 1 Virtual User (Thread).
- **Future Stress Tests:** As the user base grows, scenarios will be introduced to simulate concurrent recruiters pushing large batches of job payloads simultaneously, ensuring the Azure Storage Queues and EF Core database context do not bottleneck.

## Tools
- **Apache JMeter:** Used to simulate HTTP traffic against the API endpoints.
- **Dockerized Execution:** The load tests are executed automatically within the Azure DevOps CI/CD pipeline using the `justb4/jmeter` Docker image, passing API keys securely via pipeline variables.