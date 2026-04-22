# BudgetTracker.Api Project Structure

This file documents the recommended folder structure for the standalone .NET 8 Web API project.

> Current target framework: **.NET 8**
> Reminder: upgrade later to **.NET 10** by changing `net8.0` to `net10.0` in the `.csproj` file when the environment is ready.

---

## Strong recommendation 

Build and verify the project in this exact order so you do not get lost:

1. **Create and run the API project first**
   - Confirm Swagger opens successfully.
   - Confirm dependency injection is working.

2. **Run the SQL Server database script**
   - Create the database.
   - Create all tables.
   - Insert sample seed data.

3. **Verify database connection**
   - Confirm the API can connect using the configured connection string.
   - Fix connection issues before writing more code.

4. **Implement the Dapper context**
   - Add `DapperContext.cs`.
   - Test opening a database connection.

5. **Implement models**
   - Add entities and DTOs first.
   - Keep them stable before writing repositories.

6. **Implement repository interfaces**
   - Define contracts before implementation.
   - This keeps your architecture clean and testable.

7. **Implement repository classes**
   - Start with `TransactionRepository`
   - Then `BudgetRepository`
   - Then `InsightsRepository`
   - Then recurring and rollover repositories

8. **Implement service interfaces and services**
   - Services should contain validation and orchestration logic.
   - Repositories should focus only on data access.

9. **Add controllers**
   - Start with `TransactionsController`
   - Then `BudgetsController`
   - Then `InsightsController`
   - Then recurring and rollover controllers

10. **Add request/response logging**
    - Add correlation ID middleware first
    - Then request/response logging middleware
    - Verify logs in console and file output

11. **Test all endpoints in Swagger**
    - GET all
    - GET by id
    - POST
    - PUT
    - DELETE
    - insights endpoint
    - recurring generation endpoint
    - rollover processing endpoint

12. **Only after the API is stable, start the frontend**
    - Connect the dashboard first
    - Then CRUD pages
    - Then dialogs/forms
    - Then filters and visual polish

13. **After frontend CRUD works, enable automation**
    - Turn on recurring transaction generation
    - Turn on monthly rollover processing
    - Verify logs for background jobs

14. **Only then prepare for deployment**
    - Update environment settings
    - Lock down logging
    - Configure production connection strings
    - Review CORS policy

---

## API folder structure

```text
BudgetTracker.Api
│
├── Background/
│   └── RecurringAndRolloverHostedService.cs
│
├── Controllers/
│   ├── TransactionsController.cs
│   ├── BudgetsController.cs
│   ├── InsightsController.cs
│   ├── RecurringTransactionsController.cs
│   └── BudgetRolloversController.cs
│
├── Data/
│   └── DapperContext.cs
│
├── Middleware/
│   ├── CorrelationIdMiddleware.cs
│   └── RequestResponseLoggingMiddleware.cs
│
├── Models/
│   ├── TransactionType.cs
│   ├── Transaction.cs
│   ├── Category.cs
│   ├── Budget.cs
│   ├── RecurringTransaction.cs
│   ├── BudgetRollover.cs
│   └── DTOs/
│       ├── CategorySpendingDto.cs
│       └── MonthlyInsightsDto.cs
│
├── Repositories/
│   ├── Interfaces/
│   │   ├── ITransactionRepository.cs
│   │   ├── IBudgetRepository.cs
│   │   ├── IInsightsRepository.cs
│   │   ├── IRecurringTransactionRepository.cs
│   │   └── IBudgetRolloverRepository.cs
│   │
│   ├── TransactionRepository.cs
│   ├── BudgetRepository.cs
│   ├── InsightsRepository.cs
│   ├── RecurringTransactionRepository.cs
│   └── BudgetRolloverRepository.cs
│
├── Services/
│   ├── ITransactionService.cs
│   ├── TransactionService.cs
│   ├── IBudgetService.cs
│   ├── BudgetService.cs
│   ├── IInsightsService.cs
│   ├── InsightsService.cs
│   ├── IRecurringTransactionService.cs
│   ├── RecurringTransactionService.cs
│   ├── IBudgetRolloverService.cs
│   └── BudgetRolloverService.cs
│
├── appsettings.json
├── appsettings.Development.json
├── Program.cs
├── BudgetTracker.Api.csproj
└── PROJECT_STRUCTURE.md
