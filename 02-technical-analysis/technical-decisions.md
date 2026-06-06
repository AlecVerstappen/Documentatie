# Technical Decisions

## Decision Log

| Date | Decision | Reason |
|------|--------|--------|
|  | Use Azure Functions (Isolated Worker Model) | Provides highly scalable, serverless execution with native support for asynchronous queue-triggered workflows, decoupled from the .NET host process. |
|  | Entity Framework Core with Repository Pattern | Ensures a strict separation of concerns. Business logic is isolated from database operations, making the application easier to test and maintain. |
|  | Chrome Extension with SidePanel API | A SidePanel allows data operators to keep the scraping tool open persistently while navigating across multiple job boards, significantly improving UX compared to a standard disappearing popup. |
|  | Content Scripts for Client-Side Scraping | Allows the system to scrape data behind authenticated sessions (e.g., LinkedIn) directly from the user's browser, avoiding the need for complex server-side proxying or session-cookie stealing. |
|  | Azure AD (Entra ID) via `chrome.identity` | Leverages Microsoft's built-in OAuth flows to securely authenticate operators and protect the backend ingestion APIs without managing custom credentials. |
|  | Polymorphic `IngestEnvelope` for Queues | All ingested data (CSV, HTTP) is wrapped in a generic envelope with an `EntityType`. This allows a single validation and routing pipeline to dynamically process Companies, Persons, Vacancies, etc. |

## Notes