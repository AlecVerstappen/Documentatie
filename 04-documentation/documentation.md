# Documentation

## Purpose
The Upcore Nexus ecosystem consists of a .NET 8 Azure Functions backend and a Chromium-based browser extension. Together, they provide a platform for collecting, validating, and storing public data regarding job vacancies, companies, people, and scrape targets. 

It is used by data operators to:
- Scrape job listings from supported public sources (e.g., VDAB, Indeed, LinkedIn...).
- Authenticate securely via Azure AD (Entra ID).
- Manually extract and curate data via the browser extension while navigating sites.
- Automatically scrape recurring targets via backend timer triggers.
- Ingest, validate, deduplicate, and persist data in an Azure SQL Database.

## Main Features
- **Browser Extension Scraper:** A Chrome SidePanel extension that extracts DOM data (Jobs, LinkedIn Company pages, LinkedIn Profiles) using configurable CSS selectors.
- **Automated Backend Scraper:** Uses PuppeteerSharp to run headless browser sessions on a schedule.
- **Validation & Deduplication:** Ensures data integrity before saving it to the database (handling relation duplicates, missing required fields, etc.).
- **Multiple Ingest Methods:** Supports data ingestion via the Extension (HTTP API), CSV blob uploads, and automated workflows.
- **Entra ID Authentication:** Secure access to the ingestion APIs utilizing Microsoft Entra ID (`chrome.identity` in the extension).

## Main Modules

### 1. Extension (Client)
- **Background Worker:** Handles Entra ID authentication (`launchWebAuthFlow`), local storage management, and dispatches HTTP POST requests to the backend ingestion API.
- **Content Scripts:** Injected into the active tab to parse the DOM. Includes specialized logic for parsing LinkedIn (extracting experience, education, company details, and URLs).
- **Popup/SidePanel UI:** Provides the user interface to manage scrape targets, view a live preview of extracted payloads, manage LinkedIn sessions, and trigger data ingestion.

### 2. Backend - Function
Contains the Azure Functions host and workflows:
- Timer triggers for scheduled scraping (`ScrapeDispatcher`, `ScrapeProcessor`).
- Blob triggers for CSV ingestion (`CsvBlobIngestion`).
- HTTP triggers for REST API ingestion from the extension (`ApiIngestion`).
- Queue-triggered data validation and data writing flows.

### 3. Backend - Business & DataAccess
- **Business Layer:** Contains domain entities (`Company`, `Vacature`, `Person`, etc.), DTOs, Validation logic (FluentValidation), and the `ScraperService` (Puppeteer).
- **DataAccess Layer:** Entity Framework Core 8 implementation mapping the domain to Azure SQL, utilizing the Repository Pattern for decoupled database operations.

## Integrations
- **Azure Functions v4 (Isolated Worker):** Serverless backend execution.
- **Azure SQL Database & EF Core 8:** Relational data persistence.
- **Azure Storage (Queues & Blobs):** Asynchronous messaging and file ingestion.
- **Microsoft Entra ID:** OAuth2 token-based authentication.
- **Playwright/PuppeteerSharp:** Headless browser automation.
- **Manifest V3:** Modern Chrome Extension architecture utilizing SidePanels and Service Workers.