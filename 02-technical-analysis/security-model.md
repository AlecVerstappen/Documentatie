# Security Model

This security model describes the implemented controls and boundaries for the Upcore Nexus extension and the Azure Functions backend.

## 1. Authentication & Authorization (Client to API)
- **Client Authentication:** The Chrome Extension uses Microsoft Entra ID (Azure AD) interactive OAuth2 flows via `chrome.identity.launchWebAuthFlow`. It requests an access token scoped to the backend API (`/.default`).
- **Backend Authorization ("Easy Auth"):** The Azure Functions backend uses built-in App Service Authentication. 
  - "Restrict access" is explicitly set to "Require authentication". 
  - Unauthenticated requests are immediately rejected by the Azure infrastructure with an `HTTP 401 Unauthorized` response before ever reaching the application code.
  - The Identity Provider is strictly linked to the UpcoreNexus Chrome Extension App Registration (Client ID: `64abcefa-b960-4672-a587-2ad3b3538b0c`).

## 2. Backend to Database Security
- **Azure Active Directory Managed Identity:** The backend connects to the Azure SQL Database using Active Directory Managed Identities rather than standard SQL Authentication (username/password). This eliminates the need to store static, highly privileged database credentials in application settings or source control, significantly reducing the risk of credential leakage.

## 3. CORS & Network Boundaries
- **Restricted CORS Policy:** The Azure Function App's CORS configuration is highly restrictive, only allowing traffic from `https://portal.azure.com`. This prevents malicious or unauthorized web applications from making cross-origin requests to the ingestion API.
- **Extension Bypass:** Standard web CORS policies do not block the Upcore Nexus ingestion process because the API calls are made from the Chrome Extension's background service worker (`background.js`). By defining the API URL within the `host_permissions` of the Manifest V3 configuration, the extension is granted explicit, secure bypass rights by the browser.

## 4. Token Storage & Handling
- **Local Storage:** Access tokens are temporarily stored in `chrome.storage.local`. 
- **Token Lifecycle:** The extension is programmed to remove the token immediately upon a user-initiated logout or upon receiving a 401/403 response from the backend, forcing a re-authentication flow.
- **Transport Security:** All network calls (both the token acquisition and data ingestion) enforce HTTPS/TLS 1.2+ encryption.

## 5. Threats & Mitigations (Summary)
- **Threat: Unauthorized API Access.** - *Mitigation:* Easy Auth blocks all requests without a valid Entra ID Bearer token at the infrastructure level.
- **Threat: Malicious Website XSS attacking the API.**
  - *Mitigation:* The API enforces strict CORS. Only the authorized Chrome extension (operating in its isolated background context) can successfully push data to the API.
- **Threat: Database Credential Theft.**
  - *Mitigation:* No static database passwords exist; Managed Identity handles seamless, rotated auth between Azure resources.
- **Threat: Malicious DOM Selectors.**
  - *Mitigation:* Selectors are executed within the context of the content script using safe DOM traversal APIs (e.g., `querySelector`, `innerText`), avoiding `eval()` or arbitrary script injection vulnerabilities.