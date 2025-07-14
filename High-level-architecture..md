Welcome to the TaxCalculator wiki!

## 🔧 Architecture Overview

The user interface for this project is developed using **Angular 20+** and communicates with a **.NET 8 Web API**.

For ease of demonstration and accessibility during reviews, **authentication is currently not implemented**.

However, the project is **deployed to Azure App Service**, providing a scalable foundation for future enhancements.

> 💡 In a production-grade application:
> - The frontend and backend would typically be **deployed as separate services**
> - **Azure Role-Based Access Control (RBAC)** or other identity solutions would be implemented for **secure authentication and authorization**


<img width="1313" height="580" alt="image" src="https://github.com/user-attachments/assets/c655b568-0d58-4486-a710-1c1b48a9b5d0" />

Currently only the table for TaxRate is implemented by mocking through context. 
But here is a suggestion for future. 

+-------------+           +--------------------+           +----------------------+
|   TaxBands  |           |      Users         |           |  CalculationResults  |
+-------------+           +--------------------+           +----------------------+
| Id (PK)     |           | Id (PK)            |           | Id (PK)              |
| LowerLimit  |           | FirstName          |           | UserId (FK)          |
| UpperLimit  |           | LastName           |           | GrossAnnual          |
| TaxRate     |           | Email              |           | NetAnnual            |
| CreatedAt   |           | PasswordHash       |           | AnnualTax            |
| UpdatedAt   |           | CreatedAt          |           | MonthlyTax           |
+-------------+           | UpdatedAt          |           | NetMonthly           |
                          +--------------------+           | GrossMonthly         |
                                                           | CreatedAt            |
                                                           +----------------------+
