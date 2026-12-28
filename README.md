
# Azure DevOps CI/CD Pipeline — Java Application

## Project Overview

Implemented a two-stage CI/CD pipeline using Azure DevOps to automate building and deploying a Java application to Azure App Service.

The pipeline runs when changes are merged into the `main` branch of the Azure DevOps repository.

## Technology Stack

- **CI/CD:** Azure DevOps Pipelines (YAML)
- **Application:** Java 17, Jakarta REST
- **Build:** Apache Maven
- **Infrastructure:** Azure App Service (Linux)
- **Authentication:** Azure Resource Manager service connection using workload identity federation
- **Version Control:** Git, Azure Repos, GitHub
- **Build Artifacts:** Azure Pipeline Artifacts

## CI/CD Architecture

```text
Azure Repos (main)
        |
        v
Azure DevOps Pipeline
        |
        v
Build Stage (Ubuntu Agent)
  - Checkout source
  - Set up Java 17
  - Run Maven clean package
  - Publish JAR artifact
        |
        v
Deploy Stage (Ubuntu Agent)
  - Download JAR artifact
  - Authenticate to Azure
  - Deploy to Azure App Service
        |
        v
Azure App Service (Linux)
        |
        v
Java REST Application
```

## Pipeline Implementation

The pipeline is defined in [`azure-pipelines.yml`](azure-pipelines.yml).

**Build stage**

1. Checks out the application source.
2. Runs Maven using Java 17.
3. Builds the `booty-duke-app-service` module.
4. Publishes the generated JAR as a pipeline artifact.

**Deploy stage**

1. Downloads the published build artifact.
2. Uses the Azure service connection `quickstart-connect`.
3. Deploys the application to the Azure App Service `quickstart-app`.

The two stages run on separate Microsoft-hosted Ubuntu agents, so the artifact must be explicitly published and downloaded.

## Deployment Validation

Deployment was successfully tested using the application's REST endpoints:

- `/` — application health-check response.
- `/booty-duke/hello` — Jakarta REST greeting response.

## Troubleshooting and Lessons Learned

| Challenge | Resolution |
|---|---|
| Maven module source files missing | Restored module source files and POM configurations. |
| Generated build artifacts committed to Git | Updated `.gitignore` and removed generated files from tracking. |
| YAML branch merge conflicts | Resolved conflicts before merging into `main`. |
| Build artifacts unavailable in deployment stage | Used pipeline artifact publish/download tasks. |
| Pipeline service connection authorization | Authorized the pipeline to use the Azure Resource Manager service connection. |

## Repository Structure

```text
.
├── azure-pipelines.yml
├── pom.xml
├── booty-duke-app-service/
├── petstore-ee7/
├── README.md
└── .gitignore
```

The CI/CD pipeline deploys the Booty Duke application. The Petstore module is included as part of the original multi-module sample repository.

## Source Attribution

This project builds upon Microsoft's [Azure App Service Java Quickstart](https://learn.microsoft.com/en-us/azure/app-service/quickstart-java).

Original application sources:

- [Jakarta EE Duke](https://github.com/ivargrimstad/jakartaee-duke)
- [Petstore EE7](https://github.com/agoncal/agoncal-application-petstore-ee7)

The application source is adapted from these examples. The Azure DevOps pipeline configuration, deployment workflow, troubleshooting, and project documentation represent the DevOps implementation demonstrated in this portfolio.
