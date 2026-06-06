# Infrastructure

## Azure Resources
- **App Services / Functions:** The core backend runs on Azure Functions (Isolated Worker Model) hosted on an App Service Plan.
- **Storage:** Azure Storage Accounts are used to host the Queues (for asynchronous scraping pipelines) and Blobs (for CSV file ingestion).
- **Database:** Azure SQL Database is used for relational data persistence.

## Networking
- **VNET & Firewalls:** The Azure Function App does not utilize Virtual Network (VNET) integration or private endpoints for outbound traffic. 
- **Public Access:** Inbound public network access is enabled with no IP-based access restrictions. The system relies entirely on Identity-based security (Microsoft Entra ID Easy Auth) and strict CORS policies to protect the endpoints from unauthorized access.