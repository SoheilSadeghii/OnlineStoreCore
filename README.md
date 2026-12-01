# OnlineStoreCore

A simple e-commerce web application built with **ASP.NET Core MVC** and **Entity Framework Core**.

OnlineStoreCore provides basic online shopping functionality, including product browsing, user authentication, shopping cart management, and an admin area for managing products and users.

## Tech Stack

- **Framework:** ASP.NET Core 9
- **Language:** C#
- **ORM:** Entity Framework Core 9
- **Database:** Microsoft SQL Server
- **Architecture:** MVC + Repository Pattern
- **Authentication:** Cookie-based Authentication
- **UI:** Razor Views & Razor Pages

## Features

- User registration and login
- Cookie-based authentication
- Role-based admin access
- Product listing and details
- Product categorization
- Shopping cart management
- Order and order detail management
- Admin dashboard for product management
- User management
- Dependency Injection

## Project Structure

```text
OnlineStoreCore/
├── Components/
├── Controllers/
├── Data/
│   └── Repositories/
├── Migrations/
├── Models/
├── Pages/
│   └── Admin/
├── Views/
├── wwwroot/
├── Program.cs
└── appsettings.json
```

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Microsoft SQL Server](https://www.microsoft.com/sql-server)
- Visual Studio 2022 or a compatible IDE

### Installation

1. Clone the repository:

```bash
git clone https://github.com/SoheilSadeghii/OnlineStoreCore.git
```

2. Navigate to the project directory:

```bash
cd OnlineStoreCore
```

3. Configure your SQL Server connection string in `Program.cs`.

4. Restore dependencies:

```bash
dotnet restore
```

5. Apply database migrations:

```bash
dotnet ef database update --project OnlineStoreCore
```

6. Run the application:

```bash
dotnet run --project OnlineStoreCore
```

The application will be available at the local URL displayed in your terminal.

## Project Status

This project is a learning-oriented implementation of an online store using ASP.NET Core MVC and Entity Framework Core.

## License

This project is available for educational and personal use.
