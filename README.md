# Stocky

**Inventory & Sales Management System**

Stocky is an academic desktop application developed by Group 07 for OOP 2. It uses C# Windows Forms and Microsoft SQL Server to manage inventory, employees and sales.

<p align="center"><img src="image/StockyLogo.png" alt="Stocky project logo" width="220"></p>

## Features

- Role-based login with administrator and employee dashboards
- Product and stock management
- Sales and cart workflow
- Employee account management
- Sales reporting
- SQL Server database integration

## Technologies

| Technology | Purpose |
| --- | --- |
| C# | Application programming |
| Windows Forms | Desktop graphical interface |
| .NET 10 (Windows) | Application runtime |
| Microsoft SQL Server | Database |
| ADO.NET / SqlClient | Database access |
| Visual Studio | Windows desktop development |

## Repository structure

```text
Stocky/
├── README.md
├── .gitignore
├── Stocky.slnx
├── image/
└── Stocky/
    ├── Stocky.csproj
    ├── Program.cs
    ├── DataAccess.cs
    ├── LoginPage.cs
    ├── Admin.cs
    ├── EmployeeDashboard.cs
    ├── AddEmployee.cs
    ├── UploadStock.cs
    ├── Sales.cs
    ├── SalesReport.cs
    ├── Resources/
    └── Properties/
```

Designer files, form resources and image assets are included alongside the source.

## Running the project

1. On Windows, install a compatible Visual Studio version with the .NET desktop development workload and .NET 10 SDK.
2. Open `Stocky.slnx`, then restore the NuGet dependencies.
3. Configure a separate SQL Server database. The supplied archive does not include a database schema export or backup; the existing code refers to the `StockyLogin`, `Stock` and `Sales` tables. Obtain the matching schema from the project team.
4. Set the environment variable `STOCKY_DB_CONNECTION_STRING` on your development computer to your own database connection string. Do not commit its value. Restart Visual Studio after setting it so the application can inherit the variable.
5. Build and launch the project on Windows. If the variable is missing, the app reports that it must be configured.

This is a Windows desktop app. Git and GitHub management can be done on a Mac, but the original Windows Forms UI cannot run natively on macOS.

## Security and limitations

This is a classroom prototype, not production software. The original hardcoded SQL Server connection string has been removed from the repository copy; local database access now uses the environment variable described above. Rotate any credential that was previously shared.

The original application interpolates user input into SQL queries and compares passwords without a secure hashing scheme apparent in the supplied source. Before real-world use, the team should implement parameterized commands, secure password hashing, appropriate database access controls and security testing. Use a test database, not production or real personal data.

The repository package was inspected and organized, but its Windows application was not compiled or tested against a live database during preparation.

## Credits

OOP 2 — Group 07. The original team developed this project. Add verified team member credits before public publication. No open-source license is automatically granted; agree with all rights holders before licensing or publishing publicly.

The group project report is not included in this source distribution. Review it for private information and obtain the team's permission before adding it.
