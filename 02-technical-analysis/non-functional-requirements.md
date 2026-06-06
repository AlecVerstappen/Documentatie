# Non-Functional Requirements

This document lists the testable non-functional requirements (NFRs) for the Upcore Nexus platform, covering both the Chrome extension and the Azure Functions backend. These requirements are reflected in the current system configurations.

### Performance
- **Scraper Timeouts:** The automated backend scraper must handle slow websites gracefully. It is configured to wait up to 90 seconds for a page to load (`Timeout = 90000`) and up to 120 seconds for specific DOM selectors to appear (`Timeout = 120000`) before logging a timeout warning and continuing.
- **Backend Execution:** The Azure Functions host is configured with a generous `functionTimeout` of 10 minutes (`00:10:00`) to accommodate long-running scraping tasks.
- **Database Query Performance:** Complex database queries and Entity Framework Core migrations are allowed a command timeout of 600 seconds to prevent query termination during heavy data ingestions.

### Scalability
- **Asynchronous Processing (Queues):** The system scales data ingestion using Azure Storage Queues. The queue host is configured to process messages in batches of 32 (`batchSize: 32`), retrieving a new batch when the current queue drops to 16 (`newBatchThreshold: 16`), ensuring steady throughput without overwhelming the database.
- **Extension Batching:** The Chrome Extension sends scraped jobs (from standard sites or LinkedIn) to the ingestion API as bulk JSON arrays rather than individual requests, minimizing HTTP overhead and API throttling.

### Reliability and Fault Tolerance
- **Database Resiliency:** The Entity Framework Core SQL Server connection is configured with `EnableRetryOnFailure`. It will automatically retry transient database connection errors up to 5 times, with a maximum delay of 30 seconds between attempts.
- **Message Retry Logic:** If a queue message (e.g., raw data validation or database writing) fails due to a crash or exception, the Azure Function will retry processing it up to 5 times (`maxDequeueCount: 5`) before moving it to a poison queue for manual inspection.
- **Scraper Error Handling:** The backend scraper is designed to continue operating even if specific elements fail. Exceptions like `NavigationException` and `WaitTaskTimeoutException` are caught, logged as warnings, and gracefully bypassed so the service does not crash.

### Security
- **Authentication:** All ingestion API calls from the extension must include a valid Entra ID OAuth2 token in the Authorization header (`Bearer <token>`). Unauthenticated requests are immediately rejected.
- *(See `security-model.md` for full security non-functional requirements).*

### Observability
- **Application Insights:** Telemetry and logging are enabled out-of-the-box via Azure Application Insights. Sampling is enabled to manage log volume (`isEnabled: true`), but `Request` types are explicitly excluded from sampling to ensure every incoming HTTP request is logged.
- **Structured Logging:** The backend heavily utilizes `ILogger` to output info and warnings at every step of the scraper flow (e.g., target start, page loads, and validation rejections), allowing easy tracing of scraping issues.