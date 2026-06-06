# Entitlement Management

## Access Model
- Access to the Upcore Nexus backend is governed exclusively by **Microsoft Entra ID** (formerly Azure AD).
- The Chrome Extension acts as the authorized client, authenticating users against the registered Azure application named `UpcoreNexus Chrome Extension` (Client ID: `64abcefa-b960-4672-a587-2ad3b3538b0c`).

## Role Assignments & Governance
- Authentication is handled at the tenant level. Any user who successfully authenticates via the extension's OAuth2 flow and belongs to the authorized Entra ID tenant is granted a Bearer token.
- No granular App Roles (e.g., Reader, Contributor) are currently enforced at the API level; having a valid token from the specified tenant grants ingestion rights. Access is revoked centrally by disabling the user's account in Microsoft Entra ID.