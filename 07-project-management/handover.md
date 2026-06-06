# Handover

## Purpose
This document outlines the necessary steps, access rights, and secrets required to hand over the Upcore Nexus project to any new developer or operator within the Upcore organization.


## 1. Required Access Rights
To fully manage, build, and deploy the Upcore Nexus system, a team member needs the following permissions:

- **Source Control & CI/CD (Azure DevOps):** Access to the repository containing the Upcore Nexus codebase and the associated pipeline (`azure-pipeline-pr.yml`).
- **Azure Infrastructure (Azure Portal):** Contributor or Reader access to the Azure Resource Group hosting the Upcore Nexus infrastructure. This includes the Azure Function App, Azure SQL Database, and Azure Storage Accounts.
- **Microsoft Entra ID:** Access to manage the App Registration named **UpcoreNexus Chrome Extension** (Client ID: `64abcefa-b960-4672-a587-2ad3b3538b0c`) within the Upcore tenant (`fa8cef92-382d-476b-8e28-7289d325883b`). This is critical if new redirect URIs need to be added for local development or new production domains.

## 2. Important Secrets & Configurations
Certain sensitive configurations are deliberately kept out of source control. A new maintainer will need to locate or recreate these:

- **Local Developer Settings (`local.settings.json`):** To run the backend locally, the developer must create this file in the `Function/` folder. It must contain the `SqlConnectionString`, `AzureWebJobsStorage` (can use local Azurite emulator), and `ScraperSettings:Headless`. 
  *Note: The production database uses Managed Identities, but local development may require a specific SQL connection string.*

## 3. What is Handed Over
- The full .NET 8 Backend codebase (Azure Functions, EF Core DataAccess, Business Logic).
- The Chromium Extension codebase (Manifest V3, Content Scripts, Popup UI).
- Project Documentation.

## 4. First Steps for a New Developer
1. Clone the repository from Azure DevOps.
2. Read the [User Manual](../05-user-manual/README.md) to understand how the Chrome Extension operates from an end-user perspective.
3. Follow the instructions in the [Technical Analysis README](../02-technical-analysis/README.md) to set up the local `local.settings.json` and initialize the database using EF Core tools.
4. Add your local extension's redirect URI to the Entra ID App Registration to enable authentication during development.