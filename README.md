# RavenWedding

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.1-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-0078D6?style=flat-square)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?style=flat-square)

**RavenWedding** is a desktop wedding and restaurant event management application built with **C# Windows Forms** (.NET Framework 4.7.1) and **SQL Server**. It provides end-to-end workflows for user onboarding, event planning, party design, task tracking, and profile management.

---

## Core Modules

- **Authentication & Onboarding**: `SplashScreen1`, `SignIn`, `SignUp`, `LoadingSignUp`, `VerifyEmail`, and `Authical` handle account registration, login, and email verification.
- **Event & Party Planning**: `Main`, `CreateParty`, `DesignForm`, `TaskForm`, `LastStep`, `Profill`, and `Info` support creating wedding celebrations, customizing layouts, and managing event tasks.
- **Data Access & Utilities (`DAO/` & `DTO/`)**: `DataProvider.cs`, `AccountDAO.cs`, `MainDAO.cs`, and `UpdatePe.cs` encapsulate SQL queries and ADO.NET datasets (`OnYourWeddingDayDataSet`), alongside helper classes in `DTO/` (`ClassImage.cs`, `ExitForm.cs`, `cameraControl.cs`).
- **Database & System Models**: `Database/SQLQuery1.sql` defines the relational schema, and `Model/` stores PowerDesigner object-oriented models (`Create_Wedding.oom`, `SignUp.oom`, `SignUp_Use_Case.oom`).

---

## Architecture

```mermaid
flowchart LR
    UI["WinForms UI (SignIn, SignUp, Main, CreateParty, DesignForm, TaskForm)"] --> DAO["DAO Layer (AccountDAO, MainDAO, UpdatePe, DataProvider)"]
    UI --> DTO["DTO & Helpers (ClassImage, ExitForm, cameraControl)"]
    DAO --> DS["Typed DataSets (OnYourWeddingDayDataSet)"]
    DS --> DB["SQL Server (Database/SQLQuery1.sql)"]
    DAO --> DB
```

---

## Repository Structure

```text
RavenWedding/
├── DAO/                        # Data access objects (DataProvider, AccountDAO, MainDAO, UpdatePe)
├── DTO/                        # Data transfer & UI helper classes
├── Database/                   # SQL schema scripts (SQLQuery1.sql, Used/)
├── Model/                      # System & use-case design models (.oom)
├── Package/                    # Bundled packages/assets
├── Test Case/                  # Project test cases
├── *.cs / *.Designer.cs / *.resx  # Windows Forms screens & resources
├── OnYourWeddingDayDataSet*.xsd   # Typed ADO.NET datasets
├── App.config                  # Application & database connection configuration
├── packages.config             # NuGet package references
├── Raven.sln                   # Visual Studio solution
└── Raven.csproj                # C# WinForms project (.NET Framework 4.7.1)
```

---

## Setup & Running Locally

1. **Prerequisites**: Windows with **Visual Studio** (with the *.NET desktop development* workload targeting **.NET Framework 4.7.1**) and **Microsoft SQL Server** (or SQL Server Express).
2. **Initialize the Database**:
   - Execute `Database/SQLQuery1.sql` in SQL Server Management Studio (SSMS) to create the database tables and seed objects.
   - Update the connection string in `App.config` to match your local SQL Server instance.
3. **Build & Run**:
   - Open `Raven.sln` in Visual Studio.
   - Restore NuGet packages if prompted (`packages.config`).
   - Build the solution and start debugging (**F5**) to launch `Program.cs` (`SplashScreen1` / `SignIn`).
