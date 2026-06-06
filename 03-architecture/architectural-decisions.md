# Architectural Decisions

## Decision Records

| Date | Decision | Reason |
|------|--------|--------|
|  | Use a Chrome Extension for data scraping instead of a centralized server-side crawler. | Job platforms (especially LinkedIn) employ aggressive anti-scraping measures. They actively detect and block known datacenter IP ranges (like Azure IPs) and flag unnatural scrolling behaviors associated with headless bots. By using a Chrome Extension, the scraper operates within the context of a real user's trusted session and IP address, effectively bypassing these bot-detection mechanisms. |
| | Azure AD Managed Identities for SQL | Eliminates the need to store static database passwords in connection strings, preventing credential leakage. |