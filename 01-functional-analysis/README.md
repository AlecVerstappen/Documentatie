## Figmalinks:

[Chrome Extension](https://www.figma.com/design/zY7WG51dqZ4VQNYgGYFC4T/Untitled?node-id=0-1&t=lKXdRpb1z5v1fj0T-1)

# Functional Analysis

## Purpose
Describe how the application should work, look, and feel. 

The **Upcore Nexus platform** is designed to collect public vacancy data, validate it, remove duplicates, and store it in a structured database. It consists of two main parts:
1. **Scraper Backend:** A scheduled ingestion engine that keeps scrape targets up to date and provides clean data via CSV and HTTP endpoints.
2. **Chrome Extension (SidePanel):** A recruiter-facing tool that allows users to manually scrape job listings and LinkedIn profiles from their active, trusted browser sessions, and securely forward that data to the backend.

## Content

### 1. Business Requirements & Stakeholders
- **Data Operator / Recruiter:** Reviews scrape results, manages scrape targets (CSS selectors), extracts data from LinkedIn or job boards, and submits payloads via the extension.
- **System Capabilities:** - Scheduled scraping of active targets from the database.
  - Prevent duplicate vacancies from being stored.
  - Support ingesting vacancy data through CSV blobs and HTTP endpoints.
  - Authenticate extension users via Azure AD (Entra ID) before allowing data ingestion.

### 2. UX/UI Expectations
- The Chrome Extension utilizes a **SidePanel UI**. This ensures the tool remains persistently open while the user navigates across different job boards and LinkedIn pages.
- The UI is divided into intuitive tabs: **Menu** (Main Scrape/Send actions), **Bron toevoegen** (Managing site-specific CSS selectors), **LinkedIn sessie** (Dedicated interface for extracting companies and people), and **Inloggen** (Entra ID Auth).
- The extension provides immediate visual feedback (success/error messages, payload previews, and status dots) to inform the operator of the current detection and ingestion status.

### 3. Functional Flows
**Flow A — Scheduled Backend Scrape**
1. A timer starts the scraping process.
2. The application reads all active scrape targets.
3. Each target is fetched and parsed.
4. Valid vacancies are saved to the database.
5. The scrape target metadata is updated with the latest scrape time.

**Flow B — Extension: Scrape and Send Jobs**
1. User navigates to a supported job listings page.
2. The SidePanel detects the supported site and shows the status.
3. The extension scrapes job cards and populates the JSON preview.
4. User clicks "Send" → background sends a POST request to the ingestion API with a Bearer token.
5. On success, the UI shows a success message and clears the scraped results.

**Flow C — Extension: Manage Scrape Targets**
1. User inspects a job board and opens the "Bron toevoegen" tab.
2. User fills in the HTML/CSS selectors for the job card, title, link, and company.
3. User saves the target, which persists the configuration locally so the extension knows how to scrape this specific domain in the future.

**Flow D — Extension: LinkedIn Session**
1. User navigates to a LinkedIn Company or Person profile.
2. The extension identifies the page type and allows the user to collect data (e.g., experience, education, company headquarters).
3. Data is temporarily stored in the session. The user can review the list and batch-send the gathered companies and persons to the backend API.

## Out of scope
- No technical implementation details.
- Frontend analytics dashboards or public user-facing web pages.
- Non-backend browser extension functionality (like automated crawling across multiple pages inside the browser).
- Supporting non-Chromium browsers (Firefox, Safari).