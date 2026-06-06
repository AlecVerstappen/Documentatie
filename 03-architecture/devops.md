# DevOps

## CI/CD (Backend)
- **Pipelines:** An Azure DevOps pipeline has been configured for the backend (`azure-pipeline-pr.yml`).
- **Build strategy:**
  - The pipeline uses an `ubuntu-latest` image and installs the .NET 8 SDK.
  - The build process executes a `dotnet restore`, `dotnet build`, and `dotnet test` with code coverage ("XPlat Code Coverage").
  - **Automated Integration Testing:** Following a successful build, the Azure Function is started locally in the background on the pipeline agent using Azure Functions Core Tools. Next, a performance/integration test is triggered via a JMeter Docker container, utilizing secrets from a secure Variable Group (`JMeter-Secrets`). The test results are automatically converted and published.

## CI/CD (Chrome Extension)
- Currently, there is no automated CI/CD pipeline (e.g., GitHub Actions or Azure DevOps) configured to publish the Chrome Extension directly to the Chrome Web Store. 
- Build and deployment for the extension are handled manually by packaging the directory into a `.zip` file or loading it as an "unpacked extension" in developer mode during testing.

## Environments
- dev / tst / acc / prd *(Specific environment rollout strategy to be defined per project phase).*

## Deployment Strategy
- **Backend - Containerized Strategy:** The application is primarily designed to be deployed via Docker containers on Azure infrastructure (App Services / Functions).
- **Backend - Dockerfile Specifications:** The base image is `mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated8.0`. Because Puppeteer is used for scraping, the Docker build includes explicit steps to install `google-chrome-stable` (along with required fonts) via `apt-get`. Furthermore, the environment variable `PUPPETEER_EXECUTABLE_PATH` is hardcoded so the scraper can locate the browser in the production environment.

- **Extension Deployment:** Handled manually via the Chrome Developer Dashboard for production, or via `chrome://extensions` for local testing.