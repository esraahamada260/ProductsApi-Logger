<div align="center">

# ⚡ ProductsApi-Logger

### A Clean Architecture REST API for Product Management

Built with **ASP.NET Core 10**, **Entity Framework Core**, **MediatR**, and **CQRS**.

<br/>

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Backend-239120?style=for-the-badge&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Clean-00A6A6?style=for-the-badge)
![CQRS](https://img.shields.io/badge/Pattern-CQRS-0078D4?style=for-the-badge)

<br/>

**A structured and maintainable Web API demonstrating modern .NET development practices.**

<br/>

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Validation](#-validation)
- [Request Lifecycle](#-request-lifecycle)
- [Database](#-database)
- [Getting Started](#-getting-started)
- [Error Handling](#-error-handling)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🚀 Overview

**ProductsApi-Logger** is a RESTful Web API developed using ASP.NET Core 10 to manage product data.

The project demonstrates how to build a maintainable backend application using **Clean Architecture**, **CQRS**, and the **Mediator Pattern**.

It provides essential product management operations, including creating products, retrieving all products, and retrieving a specific product by its ID.

The application uses Entity Framework Core to communicate with SQL Server and FluentValidation to ensure incoming requests satisfy defined business rules.

It also demonstrates centralized request validation through a custom MediatR pipeline behavior and exception handling.

### 🎯 Project Goals

- Apply Clean Architecture principles.
- Separate read and write operations using CQRS.
- Implement the Mediator Pattern with MediatR.
- Centralize request validation using FluentValidation.
- Separate business logic from infrastructure concerns.
- Build a structured and maintainable ASP.NET Core API.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📦 Product Management | Create and retrieve products. |
| 🏛️ Clean Architecture | Separation of concerns across four layers. |
| 🔀 CQRS | Separate Commands and Queries. |
| 📡 MediatR | Decoupled communication between controllers and handlers. |
| ✅ FluentValidation | Centralized request validation. |
| 🔄 Pipeline Behavior | Automatic validation before request execution. |
| 🗄️ EF Core | Database access using Entity Framework Core. |
| 🛢️ SQL Server | Persistent product storage. |
| ⚠️ Exception Handling | Centralized validation exception handling. |
| 📖 Swagger / OpenAPI | Interactive API documentation in development. |
| 💉 Dependency Injection | Loose coupling through dependency injection. |

---

## 🛠️ Tech Stack

### Backend
- **C#**
- **.NET 10**
- **ASP.NET Core Web API**
- **Entity Framework Core 10**

### Architecture & Design Patterns
- Clean Architecture
- CQRS
- Mediator Pattern
- Repository Pattern
- Dependency Injection
- DTO Pattern

### Libraries & Tools

| Technology | Purpose |
|---|---|
| MediatR 14.2 | Request/response mediation. |
| FluentValidation 12.2 | Request validation. |
| Entity Framework Core | ORM and database operations. |
| SQL Server | Relational database. |
| Swagger / OpenAPI | API documentation and testing. |
| Microsoft.Extensions.Logging | Built-in application logging abstraction. |

---

## 🏛️ Architecture

The project follows **Clean Architecture**, organizing the application into four independent layers.

<div align="center">

```mermaid
flowchart TB
    API["🌐 API Layer"]
    APP["⚙️ Application Layer"]
    DOMAIN["💎 Domain Layer"]
    INFRA["🗄️ Infrastructure Layer"]
    DB[("SQL Server")]

    API --> APP
    APP --> DOMAIN
    INFRA --> APP
    INFRA --> DOMAIN
    INFRA --> DB

    style API fill:#153B63,color:#fff,stroke:#38BDF8
    style APP fill:#164E63,color:#fff,stroke:#22D3EE
    style DOMAIN fill:#234B3B,color:#fff,stroke:#4ADE80
    style INFRA fill:#443568,color:#fff,stroke:#A78BFA
    style DB fill:#633B32,color:#fff,stroke:#FB923C
```

</div>

### 1. 🌐 API Layer

The entry point of the application.

Responsibilities:
- Exposes RESTful API endpoints through controllers.
- Receives HTTP requests and sends commands and queries through MediatR.
- Configures application services and dependency injection.
- Handles validation exceptions.

### 2. ⚙️ Application Layer

Contains the application's use cases and business workflows.

Responsibilities:
- Defines Commands and Queries.
- Implements request Handlers.
- Contains Data Transfer Objects (DTOs).
- Defines repository interfaces.
- Implements FluentValidation validators.
- Includes the custom Validation Pipeline Behavior.

### 3. 💎 Domain Layer

The core of the application.

Responsibilities:
- Contains the Product entity.
- Represents the core business model.
- Has no dependency on external infrastructure or application frameworks.

### 4. 🗄️ Infrastructure Layer

Responsible for external resources and persistence.

Responsibilities:
- Implements the repository interfaces.
- Configures Entity Framework Core.
- Contains the AppDbContext.
- Manages database migrations.
- Communicates with SQL Server.

---

## 📂 Project Structure

```text
ProductsApi-Logger/
│
├── ProductsApi.API/
│   ├── Controllers/
│   │   └── ProductsController.cs
│   │
│   ├── Middleware/
│   ├── Program.cs
│   ├── appsettings.json
│   └── ProductsApi.API.csproj
│
├── ProductsApi.Application/
│   ├── Commands/
│   ├── Queries/
│   ├── Handlers/
│   ├── DTOs/
│   ├── Validators/
│   ├── Behaviors/
│   └── Interfaces/
│
├── ProductsApi.Domain/
│   └── Entities/
│       └── Product.cs
│
├── ProductsApi.Infrastructure/
│   ├── Persistence/
│   │   ├── AppDbContext.cs
│   │   └── Migrations/
│   │
│   └── Repositories/
│
└── ProductsApi-Logger.sln
```

*Note: This structure highlights the main architectural components.*

---

## 🔌 API Endpoints

The API currently provides three product endpoints.

| HTTP Method | Endpoint | Description | Response |
|---|---|---|---|
| GET | `/api/products` | Retrieve all products | 200 OK |
| GET | `/api/products/{id}` | Retrieve a product by ID | 200 OK / 404 Not Found |
| POST | `/api/products` | Create a new product | 201 Created / 400 Bad Request |

### 📥 Create Product

**POST** `/api/products`

Request Body:

```json
{
  "name": "Keyboard",
  "price": 250.50
}
```

Successful Response:

```json
{
  "id": 1,
  "name": "Keyboard",
  "price": 250.50
}
```

**Response:** `201 Created`

### 📤 Get All Products

**GET** `/api/products`

Returns a collection of available products.

### 🔍 Get Product By ID

**GET** `/api/products/1`

Returns the requested product if it exists.

**Possible Responses:**
- `200 OK` — Product found.
- `404 Not Found` — Product does not exist.

---

## ✅ Validation

The project uses **FluentValidation** to validate incoming requests before they reach their respective handlers.

### Product Validation Rules

| Property | Validation Rule |
|---|---|
| Name | Required |
| Name | Maximum length: 100 characters |
| Price | Must be greater than zero |

### 🔄 Validation Pipeline

A custom `ValidationBehavior` is integrated into the MediatR pipeline.

This ensures that requests are validated automatically before their handlers execute.

```text
Incoming Request
       │
       ▼
MediatR Pipeline
       │
       ▼
ValidationBehavior
       │
       ├── Invalid Request
       │       │
       │       ▼
       │   ValidationException
       │       │
       │       ▼
       │   Exception Handling
       │       │
       │       ▼
       │   400 Bad Request
       │
       └── Valid Request
               │
               ▼
          Request Handler
               │
               ▼
          Repository
               │
               ▼
          SQL Server
```

---

## 🔁 Request Lifecycle

The project uses the Mediator Pattern to keep controllers independent of application handlers.

For example, when creating a product:

1. The client sends a POST request to `ProductsController`.
2. The controller creates a `CreateProductCommand`.
3. The command is dispatched through MediatR.
4. `ValidationBehavior` executes the registered validators.
5. If validation fails, an exception is raised and handled centrally.
6. If validation succeeds, the corresponding handler executes.
7. The handler creates the Product entity.
8. The repository persists the product using Entity Framework Core.
9. The API returns `201 Created` with the created product.

---

## 🗄️ Database

The application uses **Microsoft SQL Server** with Entity Framework Core.

### Database Information

| Property | Value |
|---|---|
| Database | ProductsDb |
| Table | Products |
| ORM | Entity Framework Core 10 |
| Primary Key | Id |
| Entity | Product |

### Product Entity

| Property | Type | Description |
|---|---|---|
| Id | int | Primary key |
| Name | string | Product name |
| Price | decimal | Product price |

Database schema changes are managed through Entity Framework Core Migrations.

---

## ⚙️ Getting Started

Follow these steps to run the project locally.

### 📋 Prerequisites

Make sure you have installed:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server)
- [Visual Studio](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/)
- Entity Framework Core CLI

Install the EF Core CLI if you haven't already:

```bash
dotnet tool install --global dotnet-ef
```

### 1. Clone the Repository

```bash
git clone https://github.com/esraahamada260/ProductsApi-Logger.git
```

### 2. Navigate to the Project Directory

```bash
cd ProductsApi-Logger
```

### 3. Configure the Database Connection

Open `ProductsApi.API/appsettings.json` and update the SQL Server connection string to match your local environment.

Make sure the database server name and authentication settings are correct.

### 4. Apply Database Migrations

Run the following command from the solution directory:

```bash
dotnet ef database update --project ProductsApi.Infrastructure --startup-project ProductsApi.API
```

This command applies the existing migrations and creates the required database objects.

### 5. Run the Application

```bash
dotnet run --project ProductsApi.API --launch-profile https
```

### 6. Explore the API

Once the application starts, open Swagger:

```text
https://localhost:7089/swagger
```

You can now explore and test the available API endpoints.

---

## ⚠️ Error Handling

The application handles validation exceptions centrally.

When an incoming request violates the defined validation rules:

- A `ValidationException` is raised.
- The exception handler processes the error.
- The validation failure is logged using the built-in `ILogger` abstraction.
- The API returns `400 Bad Request`.

The project uses the standard Microsoft logging abstraction rather than a dedicated logging framework such as Serilog.

---

## 🔮 Future Improvements

Potential enhancements to extend the project:

- [ ] Implement Update and Delete product operations.
- [ ] Add JWT Authentication and Authorization.
- [ ] Introduce Unit and Integration Tests.
- [ ] Add advanced filtering, searching, and pagination.
- [ ] Improve structured logging and introduce Serilog.
- [ ] Add more comprehensive API documentation.
- [ ] Strengthen database constraints and validation consistency.

---

## 👩‍💻 Author

<div align="center">

### Esraa Hamada

**Junior Full-Stack .NET Developer**

Building backend solutions with ASP.NET Core and modern software architecture practices.

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-esraahamada260-181717?style=for-the-badge&logo=github)](https://github.com/esraahamada260)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/esraa-hamada-3494b6245/)

[![Portfolio](https://img.shields.io/badge/Portfolio-Explore-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://esraahamada260.github.io/portfolio/)

<br/>

**Thanks for visiting! ⭐**

If you find this project useful, consider giving it a star.

</div>
