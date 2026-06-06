# Technical Analysis

## Purpose
This document describes the technical foundation of the Upcore Nexus backend. It provides insight into the chosen technologies, design patterns, and integration points that enable scalable scraping, validation, and storage of vacancy data.

## Technology Choices
- **Backend Framework:** .NET 8.0 using the Azure Functions Isolated Worker Model (v4). This ensures robust, serverless execution and a strict separation between the host process and the application code.
- **Data Access:** Entity Framework Core 8 combined with Azure SQL Server for reliable and relational data storage.
- **Web Scraping:** PuppeteerSharp is utilized for browser automation to fetch dynamic content from external job platforms.
- **Data Validation:** FluentValidation is integrated to apply strict data rules to all incoming payloads before they are processed.
- **Messaging/Storage:** Azure Storage Queues (via triggers `raw-data`, `validated-data`, `scrape-targets`) and Azure Blob Storage (for CSV uploads) streamline asynchronous processing.

## Design Patterns
- **N-Tier Architecture:** The architecture is strictly divided into logical layers: `Function` (Triggers), `Business` (Domain and Services), `DataAccess` (EF Core and Repositories), `DataContracts` (DTOs), and `External` (Integrations).
- **Repository Pattern:** All data access is handled via specialized repositories (e.g., `ICompanyRepository` and `IVacatureRepository`), completely decoupling business logic from the database.
- **Dependency Injection:** Fully configured in `Program.cs` via extension methods (`AddBusinessLayer`, `AddDataAccessLayer`), ensuring modular code and improved testability.

## Integration Points
- **External Job Platforms:** Interaction with public sites goes through the `ScraperService` to extract job cards and link structures from the DOM.
- **Asynchronous Data Pipeline:** Components are decoupled via queues. An HTTP or CSV ingest generates a queue message, which is then asynchronously picked up by the Validator and finally by the Data Writer.

## Code-Level Decisions
- **IngestEnvelope Wrapper:** Payloads are wrapped in an `IngestEnvelope` with an `EntityType` attribute. This allows the application to respond polymorphically and precisely determine the necessary deserialization, validation, and database storage operations.
- **Domain-Driven Validation:** Relational duplicates (such as company acquisitions or relationships) are handled directly within the entity logic (e.g., `Company.AddRelation`), guaranteeing data integrity before the EF Core `SaveChanges` is called.

## Subsections
For more specific technical details, refer to the following documents in this folder:
- [Data Model](./data-model.md)
- [Security Model](./security-model.md)
- [Non-Functional Requirements](./non-functional-requirements.md)
- [Technical Decisions](./technical-decisions.md)