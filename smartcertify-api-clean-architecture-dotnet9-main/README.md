# SmartCertify – Online Course Certification Platform

SmartCertify is a full-stack online course certification platform built using **Angular 19, ASP.NET Core 9 Web API, and Microsoft Azure**.

The platform provides an interactive learning environment where users can browse courses, attempt assessments, track their progress, and receive certifications upon successful completion.

The application follows **Clean Architecture** principles to ensure scalability, maintainability, security, and separation of concerns.

## Features

### Course Management
- Browse and explore available courses.
- View course details and related content.
- Start, pause, and resume assessments.
- Complete tests and receive certifications.
- Access video references for additional learning.

### Backend API
- RESTful API development using ASP.NET Core 9.
- Complete CRUD operations (GET, POST, PUT, DELETE).
- Partial resource updates using PATCH.
- Input validation using FluentValidation.
- Database operations using Entity Framework Core.
- Clean Architecture-based project organization.

### Authentication & Authorization
- Secure authentication using Azure AD B2C.
- Integration with Angular using Microsoft Authentication Library (MSAL).
- JWT-based authentication and authorization.
- Role-based access control.
- Custom JWT claims for user identification and roles.
- Microsoft Graph API integration for retrieving user information.

### File & Image Management
- Secure image uploads from Angular to the .NET Web API.
- Private image storage using Azure Blob Storage.
- Image URLs stored in the UserProfile database table.
- Secure, time-limited file access using Shared Access Signatures (SAS Tokens).

### Background Processing & Notifications
- Background services for automated database tasks.
- Scheduled notification processing.
- Azure Functions with HTTP and Timer triggers.
- Automated email notifications.
- Integration between Azure Functions and database services.

### Monitoring & Error Handling
- API monitoring using Azure Application Insights.
- Request tracking and exception monitoring.
- Global exception handling in ASP.NET Core.
- Structured error responses.
- Angular HTTP Interceptors for global API error handling.
- Toast notifications for displaying errors.
- Alerts for detecting API failures.

### Cloud & Deployment
- Azure App Service deployment.
- Azure SQL Database integration.
- Azure DevOps CI/CD pipelines.
- Automated deployment of backend and frontend applications.
- Azure Functions deployment.
- Azure Key Vault integration.
- Managed Identity for secure access to Azure resources.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Angular 19, TypeScript |
| UI Architecture | Standalone Components, Angular Signals |
| Routing & API Integration | Angular Router, HttpClient |
| Backend | ASP.NET Core 9 Web API, C# |
| Architecture | Clean Architecture |
| ORM | Entity Framework Core |
| Validation | FluentValidation |
| API Documentation | OpenAPI, Scalar, NSwag |
| Database | Microsoft SQL Server, Azure SQL Database |
| Authentication | Azure AD B2C, MSAL |
| Authorization | JWT, Role-Based Access Control |
| Cloud Platform | Microsoft Azure |
| Storage | Azure Blob Storage |
| Serverless Computing | Azure Functions |
| Background Processing | .NET Background Services |
| Monitoring | Azure Application Insights |
| Security | Azure Key Vault, Managed Identity |
| User Management | Microsoft Graph API |
| CI/CD | Azure DevOps |
| Version Control | Git |

## Architecture

The backend follows **Clean Architecture** principles, separating core business logic from infrastructure and external dependencies.

The architecture focuses on:

- Separation of concerns.
- Maintainable and modular code.
- Independent business logic.
- Dependency management through abstractions.
- Scalable application development.
- Easier testing and future enhancements.

The application uses Entity Framework Core for database operations and follows a structured approach to API development.

## Azure Services Integration

The project integrates multiple Microsoft Azure services:

| Azure Service | Purpose |
|---|---|
| Azure App Service | Hosting Angular and .NET applications |
| Azure SQL Database | Relational database management |
| Azure Blob Storage | Secure image and file storage |
| Azure Functions | Serverless event-driven processing |
| Azure Key Vault | Secure secrets management |
| Azure Application Insights | Application monitoring and diagnostics |
| Managed Identity | Secure authentication between Azure services |
| Azure DevOps | CI/CD and deployment automation |

## Project Requirements

- .NET 9 SDK
- Visual Studio 2022 or higher
- Node.js and npm
- Angular CLI (Angular 19 compatible)
- Microsoft SQL Server or SQL Server Express
- SQL Server Management Studio (SSMS)
- Azure account for cloud-based integrations
- Azure DevOps account for CI/CD workflows

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Awash01/smartcertify-api-clean-architecture-dotnet.git
```

### 2. Navigate to the Project Directory

```bash
cd smartcertify-api-clean-architecture-dotnet9
```

### 3. Restore Backend Dependencies

```bash
dotnet restore
```

### 4. Configure Application Settings

Configure the following in the appropriate configuration files or environment variables:

- SQL Server connection string.
- Azure AD B2C configuration.
- Azure Storage connection details.
- Required Azure service credentials.
- Other external service configurations.

**Important:** Never commit passwords, API secrets, or sensitive connection strings to the repository.

### 5. Apply Entity Framework Core Migrations

If database migrations are configured:

```bash
dotnet ef database update
```

### 6. Run the Backend API

```bash
dotnet run
```

The API will run using the configured application URL and port.

### 7. Run the Angular Frontend

Navigate to the Angular frontend directory:

```bash
cd <frontend-project-directory>
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
ng serve
```

Open the local URL provided by Angular CLI in your browser.

## API Documentation

The backend API supports API documentation through:

- OpenAPI
- Scalar
- NSwag

These tools help developers explore API endpoints, understand request and response structures, and test API functionality.

## Live Demo

[SmartCertify – Online Course Certification Platform](https://smartcertify-web.azurewebsites.net/home)

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement and test your changes.
4. Submit a pull request with a clear description.
