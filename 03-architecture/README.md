# Architecture

## Purpose
High-level explanation of the Upcore Nexus solution, detailing the structural design of the Azure Functions backend and the Chrome Extension client.

## Content
### System overview
The Upcore Nexus system is a distributed scraping and data ingestion platform. It utilizes a Chromium-based extension to extract data from protected job boards within a trusted user session, effectively bypassing aggressive bot-detection mechanisms. The extracted data is sent to a highly scalable, serverless backend hosted on Azure, which validates and stores the data in a relational SQL database.

### Components
- **Chrome Extension (Client):** Contains a Background Service Worker for Microsoft Entra ID authentication and API communication, Content Scripts for DOM parsing, and a SidePanel UI for user interaction.
- **Azure Functions (Backend):** A .NET 8 Isolated Worker application handling HTTP ingestions, CSV blob uploads, and automated timer-based scraping.
- **Azure SQL Database:** The primary relational data store, accessed and managed via Entity Framework Core.
- **Azure Storage:** Provides Blob storage for file ingestion and Storage Queues for asynchronous decoupling of the validation and writing processes.
- **Microsoft Entra ID:** The identity provider handling authentication and securing the backend APIs.

### Interactions
1. The Chrome Extension authenticates the user via Microsoft Entra ID and retrieves a Bearer token.
2. The Extension scrapes job or company data and POSTs it to the Azure Functions HTTP trigger, including the token in the Authorization header.
3. The Azure Function (via App Service Authentication) validates the token. Unauthenticated requests are immediately rejected (401 Unauthorized) before hitting the application code.
4. Valid payloads are wrapped in an `IngestEnvelope` and placed on an Azure Storage Queue (`raw-data`).
5. Queue-triggered functions sequentially validate the data using FluentValidation and write it to the Azure SQL Database using EF Core repositories.

## Diagrams
*(Architectural diagrams or flowcharts detailing the Azure infrastructure and Queue flows can be placed here)*