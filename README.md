![Stocky Animated Banner](image/stocky-banner.gif)

# Stocky

**Inventory & Sales Management System**

Stocky is an academic desktop application developed by Team Alpha for OOP 2. It uses C# Windows Forms and Microsoft SQL Server to manage inventory, employees and sales.

<p align="center"><img src="image/StockyLogo.png" alt="Stocky project logo" width="220"></p>

## Features

- Role-based login with administrator and employee dashboards
- Product and stock management
- Sales and cart workflow
- Employee account management
- Sales reporting
- SQL Server database integration

## Application Interfaces

The screenshots below show Stocky's Windows Forms interface using demonstration data. Click any screenshot to view it at full size.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Login Page</strong><br>
      <a href="image/interfaces/01_Login_Page.png"><img src="image/interfaces/01_Login_Page.png" width="460" alt="Stocky login page"></a><br>
      <sub>Role-based sign-in</sub>
    </td>
    <td align="center" width="50%">
      <strong>Admin Dashboard</strong><br>
      <a href="image/interfaces/02_Admin_Dashboard.png"><img src="image/interfaces/02_Admin_Dashboard.png" width="460" alt="Stocky administrator dashboard"></a><br>
      <sub>Access to stock, sales, employees and reports</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Employee Dashboard</strong><br>
      <a href="image/interfaces/03_Employee_Dashboard.png"><img src="image/interfaces/03_Employee_Dashboard.png" width="460" alt="Stocky employee dashboard"></a><br>
      <sub>Employee access to stock and sales</sub>
    </td>
    <td align="center" width="50%">
      <strong>Employee Management</strong><br>
      <a href="image/interfaces/04_Employee_Management.png"><img src="image/interfaces/04_Employee_Management.png" width="460" alt="Stocky employee management interface with demonstration data"></a><br>
      <sub>Manage example employee accounts</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Stock Management</strong><br>
      <a href="image/interfaces/05_Stock_Management.png"><img src="image/interfaces/05_Stock_Management.png" width="460" alt="Stocky inventory management screen"></a><br>
      <sub>Manage product details and quantities</sub>
    </td>
    <td align="center" width="50%">
      <strong>Sales</strong><br>
      <a href="image/interfaces/06_Sales.png"><img src="image/interfaces/06_Sales.png" width="460" alt="Stocky sales interface"></a><br>
      <sub>Record and manage sales transactions</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <strong>Sales Report</strong><br>
      <a href="image/interfaces/07_Sales_Report.png"><img src="image/interfaces/07_Sales_Report.png" width="660" alt="Stocky sales report showing example totals and date filters"></a><br>
      <sub>Transaction totals, units sold and revenue by date range</sub>
    </td>
  </tr>
</table>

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

The repository package was inspected and organized, but its Windows application was compiled or tested against a live database during preparation.

## Credits

This project was developed as part of the academic coursework at American International University-Bangladesh (AIUB).

### Course Information
- **Course:** CSC2210 – Object Oriented Programming 2
- **Institution:** American International University-Bangladesh (AIUB)

### Course Instructor
**Md. Hasibul Hasan**  
Assistant Professor  
Department of Computer Science  
American International University-Bangladesh (AIUB)

### Group Information
- **Group:** 07
- **Team Name:** Team Alpha

### Team Members
- Tahmin Mahmud Siam
- Ahanaf Apon
- Maisha Fahmida
